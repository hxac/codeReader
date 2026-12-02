# 低精度训练：float8 与 mxfp8

## 1. 本讲目标

学完本讲，你应该能够：

1. 说清 OLMo-core 里**两条**互不相同的低精度训练路线：
   - **路线 A（float8）**：通过 `TransformerTrainModuleConfig.float8_config` 配置入口，把模型里的 `nn.Linear` 原地换成 torchao 的 `Float8Linear` / `MXLinear`；
   - **路线 B（mxfp8_linear）**：OLMo-core 自研的 `MXFP8Linear` 线性层 + `FP8WeightStore` 权重仓，权重由 OLMoDDP 融合优化器持有，主要服务 MoE-v2 与 `fused_v2` 注意力的长上下文训练。
2. 理解 float8/e4m3、e8m0 缩放因子的数值格式，以及 `floor` 与 `rceil` 两种块缩放模式的数学差异与风险。
3. 掌握 `float8/ao.py` 的「Config 镜像」设计：为什么 OLMo-core 要为 torchao 的配置类再造一层可序列化的 dataclass。
4. 能跟踪 `MXFP8Linear` 一次 forward/backward 的完整张量与梯度流转，理解「优化器拥有逻辑权重、模块只留锚点」这一设计。
5. 会评估低精度对 loss 稳定性的影响，并能回答「什么时候值得启用 float8」。

## 2. 前置知识

### 2.1 浮点格式速览

一个浮点数由**符号位 + 指数位 + 尾数位**组成。本讲涉及四种格式：

| 格式 | 指数位 | 尾数位 | 每元素字节 | 最大值 | 相对舍入误差上限（半 ulp） |
|---|---|---|---|---|---|
| fp32 | 8 | 23 | 4 | ~3.4e38 | \(2^{-24}\approx 6\text{e-}8\) |
| bf16 | 8 | 7 | 2 | ~3.4e38 | \(2^{-8}\approx 0.39\%\) |
| **e4m3**（float8 数据） | 4 | 3 | 1 | 448 | \(2^{-4}=6.25\%\) |
| **e8m0**（MX 缩放因子） | 8 | 0 | 1 | \(2^{127}\) | 无（纯 2 的幂，精确） |

- **e4m3** 是「4 位指数 + 3 位尾数」的 8 位浮点（PyTorch 中为 `torch.float8_e4m3fn`），可表示范围约 ±448，精度极低——单个元素的相对误差可达 6.25%。
- **e8m0**（`torch.float8_e8m0fnu`）没有尾数，只能表示 \(2^{e-127}\)（e 为 8 位偏置指数），因此**精确**，专门用来当缩放因子。

### 2.2 为什么低精度训练能省资源

大模型训练显存的三大块：**权重**、**激活**（反向传播需要保存的中间结果）、**优化器状态 + 梯度**。线性层（GEMM，矩阵乘）贡献了 Transformer 几乎全部计算量，也占据了激活显存的大头。把线性层的数据从 bf16（2 字节）压到 MXFP8（约 1.03 字节/元素）能同时收获：

- 权重/激活显存近似减半；
- 显存带宽与卡间通信量近似减半（FSDP 的 all-gather 传的是权重，MoE 的 dispatch 传的是激活）；
- 在支持 FP8 Tensor Core 的硬件上获得数倍 GEMM 吞吐。

代价是数值误差：每次量化引入最高约 6% 的元素级相对误差。误差会在前向/反向中累积，极端时表现为 loss 毛刺甚至 loss spike（第 u5-l3 讲的 `SkipStepOptimizer` 就是为这类情况准备的防线）。

### 2.3 MX 分块缩放（microscaling）直觉

e4m3 的动态范围只有约 ±448，直接装下权重/激活会大量溢出。**MX（microscaling）格式**的做法：把矩阵按行切成若干 **32 元素的块**，每个块记录一个 e8m0 缩放因子 \(s\)（即块内最大绝对值的量级），块内元素存为 \(x/s\) 的 e4m3。这样每个块的数值都落在 e4m3 的舒适区，同时缩放因子本身只占每元素 \(1/32\) 字节。张量被拆成两份存储：数据 `qdata`（e4m3，形状 `[M, K]`）+ 缩放 `scales`（e8m0，形状 `[M, K/32]`）。

### 2.4 其他需要的基础

- **GPU compute capability（SM 版本）**：NVIDIA 每代架构一个编号，如 H100 是 SM90（9.0）、B200/Blackwell 是 SM100（10.0）。块级 FP8 GEMM（blockwise scaled_mm）只有 SM100 起才在 cuBLAS 中支持。
- **自定义 `torch.autograd.Function`**：第 u3-l5 讲 MoE 辅助损失时已见过——forward 里手动 `save_for_backward`，backward 里手写梯度。
- **FSDP**（第 u7-l1 讲）：参数分片、前向时 all-gather 聚合。
- **Config / Registrable**（第 u2 单）：本讲大量出现「嵌套 dataclass 配置」。

## 3. 本讲源码地图

| 文件 | 作用 |
|---|---|
| [src/olmo_core/mxfp8_config.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/mxfp8_config.py#L1-L49) | 全局 MXFP8 缩放模式（`floor`/`rceil`）的常量、归一化函数与 `OLMO_MXFP8_SCALE_MODE` 环境变量默认值 |
| [src/olmo_core/float8/ao.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/ao.py#L1-L238) | torchao 配置类的「镜像层」：`AOFloat8LinearConfig`、`AOMXLinearConfig` 等可序列化 Config，经 `to_ao_type()` 惰性转换成 torchao 对象 |
| [src/olmo_core/float8/__init__.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/__init__.py#L1-L163) | `Float8Config`：float8 总开关与三选一（`ao` / `ao_recipe` / `ao_mx`）校验，以及 `apply_float8_linear()` 模型原地换层 |
| [src/olmo_core/nn/mxfp8_linear.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/mxfp8_linear.py#L1-L235) | 自研 `MXFP8Linear` 线性层：权重只是「锚点」，真实计算走预量化的 MXFP8 缓存 |
| [src/olmo_core/nn/fp8_weight.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/fp8_weight.py#L1-L307) | `FP8WeightStore`：fp32 主权重 → FP8 模型权重训练范式的通用「逻辑权重仓」 |
| [src/olmo_core/kernels/mxfp8_linear.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/mxfp8_linear.py#L1-L418) | `prequantize_scaled_mm_rhs()`、`scaled_mm_mxfp8_fp8_weight()` 与配套 autograd Function |
| [src/olmo_core/kernels/mxfp8_utils.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/mxfp8_utils.py#L1-L2865) | MXFP8 量化/反量化的 Triton / TransformerEngine / 纯 torch 三套后端与数学参考实现 |
| [src/olmo_core/nn/transformer/model.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/transformer/model.py#L886-L904) | `Transformer.apply_fp8()`：应用 float8 配置的模型侧入口 |
| [src/olmo_core/train/train_module/transformer/common.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/train/train_module/transformer/common.py#L34-L158) | `parallelize_model()`：float8 在整个并行化流程中的位置 |
| [src/olmo_core/train/train_module/transformer/config.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/train/train_module/transformer/config.py#L386-L472) | `TransformerTrainModuleConfig.float8_config`（路线 A 的配置入口） |
| [src/olmo_core/train/train_module/transformer/train_module.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/train/train_module/transformer/train_module.py#L66-L95) | `_assert_no_unowned_fp8_weight_stores()`：普通训练模块对路线 B 的守门断言 |
| [src/scripts/official/OLMo3/OLMo-3-1025-7B-long-context.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/official/OLMo3/OLMo-3-1025-7B-long-context.py#L85-L94) | 官方脚本中 float8 的实际用法（唯一开启的例子） |
| [src/test/float8/ao_test.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/float8/ao_test.py#L1-L48) | 配置镜像层的测试 |
| [src/test/nn/mxfp8_linear_test.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/nn/mxfp8_linear_test.py#L1-L96) | `MXFP8Linear` 前向/反向的数值与行为测试（含 SM100 硬件门槛） |

## 4. 核心概念与源码讲解

### 4.1 模块一：MXFP8 数值格式与缩放模式（mxfp8_config）

#### 4.1.1 概念说明

MXFP8 的完整编码是「**e4m3 数据 + e8m0 块缩放**」：矩阵按行切成 32 元素一块，每块一个缩放因子。每元素平均字节数为

\[ 1 + \frac{1}{32} = 1.03125 \text{ 字节} \]

相比 bf16 的 2 字节省约 48%，相比 fp32 的 4 字节省约 74%。

缩放因子的取法不止一种，OLMo-core 同时支持两种**缩放模式（scale mode）**，由 `src/olmo_core/mxfp8_config.py` 统一定义：

- **`floor`**：先取块内最大绝对值的 2 的幂下界，再减去 e4m3 的最大 2 的幂（\(2^3=8\)）：

  \[ s_{\text{floor}} = 2^{\lfloor \log_2 \max|x| \rfloor - 8} \]

  问题：块内最大元素被映射到 \([256, 512)\) 区间，一旦超过 448 就会被**截断（饱和）**，最大元素直接损失精度；对梯度计算尤其不友好。

- **`rceil`**（ratio ceil，NVIDIA MXFP8 论文的 round-up 配方）：取「能保证所有元素都不溢出」的**最紧 2 的幂上界**：

  \[ s_{\text{rceil}} = 2^{\lceil \log_2(\max|x| / 448) \rceil} \]

  这样 \(\max|x| / s \le 448\) 恒成立，永不饱和；代价是缩放因子平均略大，小元素的相对分辨率略降。

量化与反量化过程为

\[ q = \mathrm{clamp}(x/s,\ -448,\ 448) \to \text{e4m3}, \qquad \hat{x} = q \cdot s \]

`mxfp8_config.py` 还规定了这个模式的**默认值解析规则**：import 时读取环境变量 `OLMO_MXFP8_SCALE_MODE`，未设置则默认 `rceil`，且在整个进程内只解析一次（模块级常量）。

#### 4.1.2 核心流程

一次 `quantize_to_mxfp8(x)` 的流程：

1. 校验：输入必须秩为 2、最后一维能被 `block_size=32` 整除；
2. 归一化缩放模式（`None` → 读 import 时的默认值）；
3. 按后端优先级分派：
   - 若 `OLMO_MXFP8_Q_BACKEND` 请求了 TransformerEngine → 走 TE（只支持 rceil、block_size=32、紧凑布局）；
   - 否则若在 CUDA 上且有 Triton → 走自研 Triton kernel（ fused、最快）；
   - 否则（CPU）→ 走纯 torch 参考实现；
4. 返回 `(qdata: e4m3 [M, K], scales: e8m0 [M, K/32])`。

`dequantize_from_mxfp8` 则做逆运算 \(\hat{x} = q \cdot s\)，同样三后端分派。

#### 4.1.3 源码精读

**缩放模式的归一化与默认值**（[src/olmo_core/mxfp8_config.py:L13-L29](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/mxfp8_config.py#L13-L29)）：`normalize_mxfp8_scale_mode_value()` 把字符串或枚举统一成 `"floor"`/`"rceil"` 小写字面量，其他值抛 `ValueError`。

**import 时一次性解析环境变量**（[src/olmo_core/mxfp8_config.py:L32-L49](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/mxfp8_config.py#L32-L49)）：`_MXFP8_DEFAULT_SCALE_MODE` 在模块加载时从 `OLMO_MXFP8_SCALE_MODE` 解析（默认 `rceil`）；`normalize_mxfp8_scale_mode(None)` 会返回这个模块级常量，`get_mxfp8_default_scale_mode()` 供 MoE-v2 等模块读取。注意「import 时求值」意味着**改环境变量要在进程启动前**，训练中途改不生效。

**两种模式的纯 torch 参考实现**（[src/olmo_core/kernels/mxfp8_utils.py:L1230-L1265](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/mxfp8_utils.py#L1230-L1265)）：这段代码是两种缩放模式的数学定义所在——rceil 分支 `torch.ceil(torch.log2(max_abs / 448))`，floor 分支 `torch.floor(torch.log2(max_abs)) - 8`，随后 clamp 到 ±127 偏置指数、把块内元素除以缩放并 clamp 到 ±448 转成 e4m3。它同时是 CPU 路径与理解 Triton kernel 的黄金参考。

**量化入口的三后端分派**（[src/olmo_core/kernels/mxfp8_utils.py:L1658-L1756](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/mxfp8_utils.py#L1658-L1756)）：`quantize_to_mxfp8()` 做完形状/预分配校验后，先看 `OLMO_MXFP8_Q_BACKEND` 是否点名 TE（L1711-L1731，不满足条件直接抛带原因的错误），再看 CUDA + Triton 快路径（L1733-L1743），最后落回纯 torch（L1745-L1756）。同文件里 `quantize_rows_to_mxfp8`（[L2772-L2787](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/mxfp8_utils.py#L2772-L2787)）与 `dequantize_rows_from_mxfp8`（[L2849-L2865](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/mxfp8_utils.py#L2849-L2865)）是通信路径使用的便捷别名。

**反量化的 CPU 回退**（[src/olmo_core/kernels/mxfp8_utils.py:L2129-L2133](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/mxfp8_utils.py#L2129-L2133)）：把 `qdata` 重排成 `[M, K/32, 32]` 后乘以每块缩放，即完成 \(\hat{x}=q\cdot s\)——没有 GPU 也能完整仿真 MXFP8 的数值行为，这是本讲实践的 CPU 基础。

#### 4.1.4 代码实践：在 CPU 上对比 floor 与 rceil

**实践目标**：直观感受两种缩放模式的饱和差异，验证「rceil 永不饱和、floor 可能截断块内最大元素」。

**操作步骤**（CPU 即可，无需 GPU/Triton）：

```python
# save as: /tmp/mxfp8_scale_mode_demo.py  (示例代码，可放任意目录)
import torch
from olmo_core.kernels.mxfp8_utils import quantize_to_mxfp8, dequantize_from_mxfp8
from olmo_core.mxfp8_config import get_mxfp8_default_scale_mode

torch.manual_seed(0)
print("default scale mode:", get_mxfp8_default_scale_mode())

x = (torch.randn(128, 128) * 0.05).to(torch.bfloat16)  # 最后一维须被 32 整除
ref = x.float()

for mode in ("floor", "rceil"):
    q, s = quantize_to_mxfp8(x, block_size=32, scale_mode=mode)
    xq = dequantize_from_mxfp8(q, s, out_dtype=torch.bfloat16)
    err = (xq.float() - ref).abs()
    rel = (err / ref.abs().clamp_min(1e-6))
    # 「饱和」= 量化前 |x|/s 超过 448，被 clamp 修改的元素
    scale_f32 = s.float().repeat_interleave(32, dim=1)
    n_clamped = int((x.float().abs() / scale_f32 > 448.0).sum())
    print(f"[{mode}] max rel err={rel.max():.4f}  mean rel err={rel.mean():.5f}  "
          f"clamped elems={n_clamped}  scale bytes/elem={q.numel()*1 + s.numel()*1}/{x.numel()}")
```

**需要观察的现象**：两种模式的平均相对误差都应在百分之几的量级（e4m3 只有 3 位尾数）；`floor` 模式应出现数量不为 0 的 `clamped elems`（约四分之一的块可能饱和，因为最大元素映射到 [256,512) 区间，超过 1.75×2^8 即被截断），而 `rceil` 模式的 `clamped elems` 恒为 0。

**预期结果**：rceil 的平均相对误差与 floor 接近，但无饱和元素；两种模式的存储都约为 1.03 字节/元素。具体数值**待本地验证**（本讲不假定你已运行）。

#### 4.1.5 小练习与答案

**练习 1**：为什么 e8m0 缩放因子不会给 \(\hat{x}=q\cdot s\) 引入额外舍入误差？

<details><summary>参考答案</summary>

e8m0 没有尾数位，只能精确表示 \(2^{e-127}\) 这种 2 的幂。乘以 2 的幂只改变浮点指数、不动尾数，因此反量化本身是精确的；全部量化误差都来自「除以 s 后用 3 位尾数表示」这一步。
</details>

**练习 2**：一个形状 `[4096, 4096]` 的 bf16 权重矩阵，转为 MXFP8 后数据 + 缩放各占多少字节？相比 bf16 省多少？

<details><summary>参考答案</summary>

元素数 \(4096^2 = 16777216\)。数据占 \(16777216 \times 1 \approx 16\text{ MiB}\)；缩放占 \(16777216/32 \times 1 = 0.5\text{ MiB}\)。合计约 16.5 MiB，而 bf16 是 32 MiB——省约 48.4%（比例 \(1.03125/2\)）。
</details>

**练习 3**：把 `OLMO_MXFP8_SCALE_MODE=floor` 写进运行中的 Python 会话的 `os.environ`，再调用 `quantize_to_mxfp8`，缩放模式会变吗？

<details><summary>参考答案</summary>

不会。默认值在 `mxfp8_config.py` **import 时**就已经解析并冻结成模块级常量 `_MXFP8_DEFAULT_SCALE_MODE`（[mxfp8_config.py:L32-L34](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/mxfp8_config.py#L32-L34)），之后改 `os.environ` 不影响它。必须**在启动进程前**设置环境变量，或者显式给 `quantize_to_mxfp8(scale_mode="floor")` 传参。
</details>

### 4.2 模块二：float8 路线——Float8Config 与 torchao 配置镜像

#### 4.2.1 概念说明

路线 A 把低精度实现完全外包给 [torchao](https://github.com/pytorch/ao)：torchao 的 `convert_to_float8_training()` 会把模型里的 `nn.Linear` 原地替换成 `Float8Linear`（经典 FP8：tensorwise/rowwise 动态缩放，延迟/history 缩放因子），或用 `quantize_()` 换成 MX 格式的 `MXLinear`。

但 torchao 的配置类不是 OLMo-core 的 `Config` dataclass，不能直接 YAML 序列化、不能嵌进 `TrainerConfig` 参加第 u2-l3 讲的 dotlist 命令行覆盖。于是 `float8/ao.py` 做了一层**「Config 镜像」**：每个 `AO*` 前缀类逐字段复刻 torchao 对应配置（字段名甚至顺序都一致），需要真实 torchao 对象时再经 `to_ao_type()` 惰性转换。这样带来三个好处：

1. float8 配置可以随实验配置一起存进 checkpoint 的 `config.json`，形成可复现闭环；
2. torchao 变成真正的可选依赖——没有 torchao 时这些 Config 照样能 import、序列化、进 dotlist 覆盖；
3. torchao 升级改字段时，编译期就能在镜像层发现不匹配。

注意区别：`AOFloat8LinearConfig` 镜像的是 torchao 的**经典 float8** 线性层；`AOMXLinearConfig` 镜像的是 torchao 的 **MX（MXFP8/MXFP4）原型**线性层。两者都挂在 `Float8Config` 下。

#### 4.2.2 核心流程

路线 A 的完整启用链路：

```
TransformerTrainModuleConfig.float8_config = Float8Config(...)   # 配置入口（config.py L409）
        │
        ▼
TransformerTrainModuleConfig.build(model)
        │  调 parallelize_model(..., float8_config=...)          # common.py
        ▼
parallelize_model: 按「PP → FP8 → CP → TP → EP → AC → compile → DP」顺序
        │  FP8 必须在 CP/TP/AC/compile/FSDP 之前、init_weights 之前
        ▼
Transformer.apply_fp8(float8_config)                             # model.py L886
        │  默认把 lm_head.w_out 加进忽略名单
        ▼
Float8Config.apply_float8_linear(model, modules_to_ignore)       # float8/__init__.py L64
        ├─ ao_mx 分支: ao_quantize_(model, MXLinearConfig)       # 需 SM100，quantize_filter_fn 正选
        └─ ao/ao_recipe 分支: convert_to_float8_training(model)  # module_filter_fn 反选（16 整除门槛）
        ▼
训练中每个 optimizer step 之后:
Transformer.post_optim_step() → precompute_float8_dynamic_scale_for_fsdp(model)
        # 若 enable_fsdp_float8_all_gather=True：权重被优化器更新后，
        # 在下次 FSDP all-gather 前重算 float8 动态缩放
```

关键约束（也是面试常见坑）：

- **顺序契约**：float8 转换必须发生在编译、激活检查点、FSDP 包装**之前**（`apply_float8_linear` 的 docstring 警告），`parallelize_model` 已按此排列；
- **维度门槛**：经典 float8 路线要求线性层每个维度能被 16 整除，否则跳过该层；
- **硬件门槛**：`ao_mx`（MX 格式）只在 SM100+ 允许启用；
- **冻结参数保护**：torchao 的 `Float8Linear.from_float()` 有一个会覆盖 `requires_grad=False` 的已知 bug（代码注释链接了 pytorch/ao#1871），OLMo-core 在转换前快照冻结参数名单、转换后逐一恢复。

#### 4.2.3 源码精读

**镜像层的核心：`_AOTypePlaceholder.to_ao_type()`**（[src/olmo_core/float8/ao.py:L27-L51](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/ao.py#L27-L51)）：这个抽象基类是「Config 世界 → torchao 世界」的翻译器。对 dataclass：取 `as_dict(exclude_none=True, recurse=False)`，逐字段递归转换嵌套的 placeholder 与 `DType`，最后用 `self.ao_type(**kwargs)` 构造 torchao 对象；对 StrEnum：按 value 匹配 torchao 枚举成员。所有 torchao import 都发生在属性访问时（如 [L59-L62](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/ao.py#L59-L62)），保证无 torchao 环境可安全 import。

**经典 float8 配置与推荐工厂**（[src/olmo_core/float8/ao.py:L152-L185](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/ao.py#L152-L185)）：`AOFloat8LinearConfig` 逐字段复刻 torchao 的 `Float8LinearConfig`——6 个 cast 配置（输入、权重、输出梯度以及为反向再准备的变体）、3 个 gemm 配置（`use_fast_accum` 等）、`enable_fsdp_float8_all_gather`、`emulate` 等。`recommended()` 静态方法（[L173-L179](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/ao.py#L173-L179)）返回官方推荐组合：`enable_fsdp_float8_all_gather=True`（FSDP 直接 all-gather float8 权重，通信量减半）+ `round_scales_to_power_of_2=True`（缩放取整到 2 的幂，数值更稳）。三种命名配方 `tensorwise / rowwise / rowwise_with_gw_hp` 见 [L100-L109](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/ao.py#L100-L109)。

**MX 格式配置镜像**（[src/olmo_core/float8/ao.py:L188-L238](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/ao.py#L188-L238)）：`AOMXLinearConfig` 复刻 torchao 的 `MXLinearConfig`：`block_size`（默认 32）、`elem_dtype`（默认 e4m3）、权重/梯度 dtype 覆盖、kernel 偏好与 `scale_calculation_mode`。docstring 明确记录了四种缩放计算模式的取舍（[L216-L223](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/ao.py#L216-L223)）：`floor` 直白但易溢出、**不建议用于梯度**；`rceil` 是 NVIDIA 支持的最紧合法上界；`ceil` 避免溢出但易下溢；`even` 数学上最优但暂不兼容 torch.compile。`mxfp8_cublas_rceil()` 工厂（[L225-L232](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/ao.py#L225-L232)）返回「CUDA kernel + rceil」的标准配方——与 4.1 节 OLMo 自研内核的默认选择一致。

**总开关 `Float8Config`**（[src/olmo_core/float8/__init__.py:L22-L52](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/__init__.py#L22-L52)）：三个互斥字段 `ao`（完整配置）、`ao_recipe`（torchao 命名配方）、`ao_mx`（MX 格式），`validate()` 保证三选一，否则抛 `OLMoConfigurationError`；`enabled=False` 时整体变 no-op。`should_precompute_float8_dynamic_scale_for_fsdp`（[L54-L62](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/__init__.py#L54-L62)）读取 `enable_fsdp_float8_all_gather` 决定是否需要每步重算动态缩放。

**换层执行器 `apply_float8_linear()`**（[src/olmo_core/float8/__init__.py:L64-L162](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/__init__.py#L64-L162)）分四步：

1. **过滤函数**：经典路线的 `module_filter_fn` 要求 `nn.Linear` 所有维度被 16 整除才转换（[L86-L98](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/__init__.py#L86-L98)）；MX 路线的 `quantize_filter_fn` 语义相反（**正选**要量化的层，注释特意标了 `!!! Opposite semantics`，[L100-L107](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/__init__.py#L100-L107)）；
2. **冻结参数快照**：记录所有 `requires_grad=False` 的参数（[L109-L115](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/__init__.py#L109-L115)），规避 torchao 的已知 bug；
3. **分支执行**：MX 分支先检查 `has_compute_capability(10, 0)` 否则直接 `RuntimeError`（[L117-L130](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/__init__.py#L117-L130)）；经典分支解析 `ao_recipe` 或 `ao` 后调用 `convert_to_float8_training()`（[L132-L150](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/__init__.py#L132-L150)）；
4. **收尾**：校验 `modules_to_ignore` 名单必须全部命中（拼错名字立即报错，[L152-L158](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/__init__.py#L152-L158)），恢复冻结参数（[L160-L162](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/__init__.py#L160-L162)）。

**模型侧入口 `Transformer.apply_fp8()`**（[src/olmo_core/nn/transformer/model.py:L886-L904](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/transformer/model.py#L886-L904)）：无条件把 `lm_head.w_out`（logits 投影）加入忽略名单——输出 logits 的最后一层投影保持高精度，是常见的工程折中；随后置 `_fp8_enabled=True` 并记录是否需要 FSDP 缩放预计算。

**每步后的缩放刷新**（[src/olmo_core/nn/transformer/model.py:L1316-L1323](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/transformer/model.py#L1316-L1323)）：`post_optim_step()` 在启用 `enable_fsdp_float8_all_gather` 时调用 torchao 的 `precompute_float8_dynamic_scale_for_fsdp`。原因：FSDP 下每个 rank 只持有参数分片，而 float8 动态缩放需要看到**完整**权重才能算——必须在参数更新后、下次 all-gather 前集中重算一次。

**并行化顺序中的位置**（[src/olmo_core/train/train_module/transformer/common.py:L59-L63](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/train/train_module/transformer/common.py#L59-L63) 与 [L147-L156](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/train/train_module/transformer/common.py#L147-L156)）：`parallelize_model` 中 FP8 紧跟在 PP 之后、在 CP/TP/EP/激活检查点/compile/DP 之前应用，最后才 `init_weights`——这正是第 u6-l2 讲讲过的固定顺序契约中「FP8」那一环。

**配置字段**（[src/olmo_core/train/train_module/transformer/config.py:L406-L415](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/train/train_module/transformer/config.py#L406-L415)）：`TransformerTrainModuleConfig.float8_config: Optional[Float8Config] = None`（默认关闭）。`TransformerPipelineTrainModuleConfig` 继承同一字段；融合路径的 `OLMoDDPTrainModuleConfig` 也有自己的 `float8_config`（[L509-L516](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/train/train_module/transformer/config.py#L509-L516)）。

**官方实际用法**（[src/scripts/official/OLMo3/OLMo-3-1025-7B-long-context.py:L91](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/official/OLMo3/OLMo-3-1025-7B-long-context.py#L85-L94)）：OLMo-3 7B 的 long-context（长上下文）阶段开启 `Float8Config(enabled=True, ao=AOFloat8LinearConfig.recommended())`，同时配备 `z_loss_multiplier=1e-5` 与 `max_grad_norm=1.0` 两道数值护栏；而 pretrain/midtrain 阶段（如 [OLMo-3-1025-7B-pretrain-1.py:L88](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/official/OLMo3/OLMo-3-1025-7B-pretrain-1.py#L88)、[OLMo-3-1025-7B-midtrain.py:L92](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/official/OLMo3/OLMo-3-1025-7B-midtrain.py#L92)）都是 `Float8Config(enabled=False)`。官方只在他家算力/显存压力最大（序列 32k+ 的长上下文阶段）的地方承担 float8 的精度风险。

#### 4.2.4 代码实践：配置链路验证（无需 GPU、无需 torchao）

**实践目标**：验证「float8 配置是可序列化 Config 的一等公民」——不装 torchao、不用 GPU，就能把 float8 配置组装进实验、存成 YAML、读回来、并用命令行 dotlist 覆盖。

**操作步骤**：

```python
# save as: /tmp/float8_config_demo.py  (示例代码)
from dataclasses import dataclass
import yaml

from olmo_core.config import Config
from olmo_core.float8 import AOFloat8LinearConfig, AOFloat8LinearRecipe, Float8Config
from olmo_core.nn.transformer import TransformerConfig
from olmo_core.optim import AdamWConfig
from olmo_core.train.train_module import TransformerTrainModuleConfig


@dataclass
class MyExp(Config):
    """模仿 script_utils.ExperimentConfig 的两块积木（model + train_module）。"""
    model: TransformerConfig
    train_module: TransformerTrainModuleConfig


exp = MyExp(
    model=TransformerConfig.olmo2_14M(),
    train_module=TransformerTrainModuleConfig(
        optim=AdamWConfig(lr=1e-3),
        rank_microbatch_size=8192,
        max_sequence_length=2048,
        float8_config=Float8Config(enabled=True, ao=AOFloat8LinearConfig.recommended()),
    ),
)

# 1) 序列化往返
d = exp.as_config_dict()
text = yaml.safe_dump(d, sort_keys=False)
exp2 = MyExp.from_dict(yaml.safe_load(text))
assert exp2.train_module.float8_config.ao.enable_fsdp_float8_all_gather is True
print("round-trip OK, _CLASS_ =", d["train_module"]["float8_config"]["_CLASS_"])

# 2) dotlist 覆盖（第 u2-l3 讲的命令行机制）
exp3 = exp.merge(["train_module.float8_config.ao.emulate=True"])
assert exp3.train_module.float8_config.ao.emulate is True

# 3) 三选一互斥校验
try:
    Float8Config(ao=AOFloat8LinearConfig(), ao_recipe=AOFloat8LinearRecipe.tensorwise)
except Exception as e:
    print("mutually exclusive check:", type(e).__name__)
```

**需要观察的现象**：第 1 步 YAML 中 `float8_config` 节点带 `_CLASS_` 指向 `olmo_core.float8.__init__.Float8Config`、`ao` 节点带 `_CLASS_` 指向镜像类；第 3 步抛出 `OLMoConfigurationError`。

**预期结果**：三步全部通过；全程没有触发任何 `import torchao`。具体输出**待本地验证**。

#### 4.2.5 小练习与答案

**练习 1**：为什么 `apply_float8_linear` 必须在 FSDP 包装之前调用？

<details><summary>参考答案</summary>

`convert_to_float8_training()` 要把 `nn.Linear` **替换**成 `Float8Linear` 模块；FSDP 包装是按模块树切分与包装的，如果先包装再换层，新模块不在 FSDP 的分片计划里（参数不被管理），且换层会破坏已建立的包装结构。同理它也要在 `torch.compile` 与激活检查点之前——编译后的图无法再接受模块替换。`parallelize_model` 中 FP8 位于 CP/TP/EP/AC/compile/DP 之前正是为此（[common.py:L59-L63](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/train/train_module/transformer/common.py#L59-L63)）。
</details>

**练习 2**：`enable_fsdp_float8_all_gather=True` 省了什么、又额外引入了什么工作？

<details><summary>参考答案</summary>

省的是通信：FSDP 前向 all-gather 的对象从 bf16 参数（2 字节/元素）变成 float8 参数（1 字节/元素），通信量近似减半。额外引入的工作是：float8 动态缩放需要基于**完整**权重计算，而 FSDP 下每个 rank 只有分片，所以每个 optimizer step 后要调用 `precompute_float8_dynamic_scale_for_fsdp`（[model.py:L1316-L1323](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/transformer/model.py#L1316-L1323)）集中重算缩放。
</details>

**练习 3**：`Float8Config(ao_recipe=AOFloat8LinearRecipe.rowwise)` 与 `Float8Config(ao=AOFloat8LinearConfig(...))` 有什么本质区别？

<details><summary>参考答案</summary>

`ao` 给出**完整显式配置**（6 个 cast + 3 个 gemm 字段全部可调）；`ao_recipe` 只是 torchao 的一个**命名配方**（`Float8LinearConfig.from_recipe_name()`），等价于「用官方预设好的字段组合」。两者互斥，`ao_recipe`/`ao_mx` 都设置时 `should_precompute_float8_dynamic_scale_for_fsdp` 直接返回 `False`（不走 FSDP float8 all-gather）。
</details>

### 4.3 模块三：mxfp8_linear 路线——MXFP8Linear 与 FP8WeightStore

#### 4.3.1 概念说明

路线 B 是 OLMo-core 为「fp32 主权重 → FP8 模型权重」训练范式自研的落地实现（标记为 `@beta_feature`），不经过 `Float8Config`——它由模型组件直接构造，例如 `AttentionConfig(name="fused_v2", mxfp8_projections=True)` 会把 fused_v2 注意力的打包 QKV 投影与输出投影换成 `MXFP8Linear`，MoE-v2 的通信路径也全程用 MXFP8 传输 token。它解决的是长上下文 + MoE 场景下**激活与通信显存**这个最大瓶颈。

其核心设计反转了「模块拥有权重」的惯例：

- **模块里的 `self.weight` 只是锚点（anchor）**：用于初始化、checkpoint 存取与形状/设备/ dtype 标记，`requires_grad_(False)`，从不参与前向计算；
- **真正的权重**由 `FP8WeightStore` 持有：它保存按内核所需布局**预量化**好的 FP8 缓存（RHS = 矩阵乘的右操作数），以及 BF16（或可选 FP32）的逻辑梯度；
- **梯度的去向**：`nn.Linear` 的梯度通常落在 `weight.grad` 上，而 `MXFP8Linear` 的权重梯度被 autograd Function 直接写入 `wgrad_sink`（即 store 的 `accumulate_wgrad`），由 **OLMoDDP 融合优化器**（第 u10-l9 讲主角）消费——优化器持有 FP32 主权重，更新后直接从主权重刷新每层的 FP8 缓存；
- **锚点存储可以释放**：优化器建好 FP32 主权重后，`release_anchor_storage()` 把 bf16 锚点替换成一个 0 步长的 `as_strided` 占位张量（只占 1 个元素），进一步省显存。

#### 4.3.2 核心流程

**前向**（输入 `x: bf16`，CUDA）：

```
x.reshape(-1, K)                        # 摊平成 2D，要求行数、K、N 均被 32 整除
   │
   ├─ _cache_is_current()?              # 比较 store 记录的 weight._version 与当前值
   │      否 → refresh_mxfp8_cache()     # 用锚点权重重新预量化两个 RHS 缓存
   │
   ▼
scaled_mm_mxfp8_fp8_weight(             # 自定义 autograd Function
    x, rhs, rhs_for_dgrad, wgrad_sink, save_wgrad_input)
   │
   ├─ 量化激活: quantize_rows_to_mxfp8(x)          # 每行 32 列一块
   ├─ out = F.scaled_mm(x_q, W_q, scale_a, scale_b) # 块级 FP8 GEMM，fp32 累加，bf16 输出
   └─ 为 backward 保存 wgrad 输入（MXFP8 或 bf16）
   │
   ▼
out.reshape(..., N) + bias              # bias 用 bf16 广播相加
```

**反向**：

- **dgrad**（对输入的梯度）：\(\mathrm{grad\_a} = \mathrm{grad\_out} \cdot W\)——用 `prequantized_rhs_for_dgrad` 这份**不转置**布局的权重缓存再做一次 MXFP8 scaled_mm；
- **wgrad**（对权重的梯度）：\(\mathrm{grad\_W} = \mathrm{grad\_out}^\top \cdot x\)——用 forward 保存的（MXFP8 或 bf16）输入，写入 `wgrad_sink.accumulate_wgrad()`，**不会**出现在 `weight.grad` 上；
- `weight.requires_grad_(False)` 意味着 autograd 唯一的追踪入口是输入 `x`；若 `x` 不需要梯度（如该层是第一层），输出会没有 `grad_fn`、backward 根本不会执行——于是 `scaled_mm_mxfp8_fp8_weight` 会注入一个 0 形状、`requires_grad=True` 的 **`grad_anchor`** 张量把 Function 强行挂进计算图，backward 时丢弃其梯度。

**权重缓存的生命周期**：

```
构造（锚点 = 真实权重）
  → refresh_from_logical_weight(anchor)     # 预量化出 rhs / rhs_for_dgrad 两份缓存
  → 优化器接管（FP32 主权重）
  → release_anchor_storage()               # 锚点换成 0 步长占位
  → 每个 optim step 后: 优化器从 FP32 主权重直接 refresh 缓存
```

#### 4.3.3 源码精读

**类定位与缓存规格**（[src/olmo_core/nn/mxfp8_linear.py:L19-L42](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/mxfp8_linear.py#L19-L42)）：`_MXFP8_LINEAR_CACHE_SPECS` 声明两份缓存——`rhs`（权重转置，喂给输出方向的 GEMM）与 `rhs_for_dgrad`（不转置，喂给 dgrad），由 `FP8WeightCacheSpec(name, transform)` 显式描述。类 docstring 明确了「`weight` 只是初始化/checkpoint/缓存锚点；`named_fp8_weight_stores()` 把逻辑权重暴露给融合优化器」。

**构造与 from_linear**（[src/olmo_core/nn/mxfp8_linear.py:L44-L100](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/mxfp8_linear.py#L44-L100)）：`__init__` 创建 `FP8WeightStore`（`optimizer_enabled=True`、prequantizer 指向 `prequantize_scaled_mm_rhs`），随后立即 `weight.requires_grad_(False)`；`save_wgrad_input` 只允许 `"mxfp8"`（省激活显存，默认）或 `"bf16"`。`from_linear()` 可从现成 `nn.Linear` 改装并继承其权重与 bias。

**缓存刷新的门控**（[src/olmo_core/nn/mxfp8_linear.py:L140-L171](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/mxfp8_linear.py#L140-L171)）：`refresh_mxfp8_cache()` 在 `enabled=False`、非 CUDA 设备时直接作废缓存；锚点存储已释放且缓存缺失时抛 `RuntimeError`（此时只能由优化器从 FP32 主权重刷新）。`_cache_is_current()`（[L190-L198](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/mxfp8_linear.py#L190-L198)）用 PyTorch 张量的 `_version` 计数器检测权重是否被动过——原地更新会让版本号 +1，缓存据此失效。`_use_mxfp8()`（[L164-L171](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/mxfp8_linear.py#L164-L171)）要求 CUDA + bf16 激活，其余情况 forward 直接报错（不同于路线 A 的「自动跳过」语义）。

**形状断言**（[src/olmo_core/nn/mxfp8_linear.py:L173-L188](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/mxfp8_linear.py#L173-L188)）：`in_features`、`out_features` 必须被 32 整除；训练态下摊平后的**行数**（即 token 数 × 头内展平等）也必须被 32 整除——因为 wgrad 的归约维要按 32 分块对齐。

**前向**（[src/olmo_core/nn/mxfp8_linear.py:L200-L228](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/mxfp8_linear.py#L200-L228)）：摊平 → 断言 → 同步 store → 缓存过期则刷新 → 调 `scaled_mm_mxfp8_fp8_weight`（把 store 作为 `wgrad_sink` 传入，仅训练态）→ 还原形状 → bf16 bias 相加。

**预量化 RHS**（[src/olmo_core/kernels/mxfp8_linear.py:L75-L101](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/mxfp8_linear.py#L75-L101)）：`prequantize_scaled_mm_rhs(mat_b)` 把 `[K, N]` 权重转置成 `[N, K]` 后**按行**量化（每 32 列一块），再转置回去得到 cuBLAS 期望的列主序布局，连同块缩放（经 `to_blocked` 转成 cuBLAS 的 swizzle 排列）打包成不可变的 `ScaledMMPrequantizedRHS`（[L21-L26](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/mxfp8_linear.py#L21-L26)）。

**块级 FP8 GEMM**（[src/olmo_core/kernels/mxfp8_linear.py:L104-L130](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/mxfp8_linear.py#L104-L130)）：`_scaled_mm_cuda` 优先用 `F.scaled_mm` 并指定 `ScalingType.BlockWise1x32` recipe（两侧缩放都按 1×32 块），输出 bf16——**累加在硬件内以高精度进行**，这是「单元素误差大但 GEMM 仍可用」的关键；旧 API `torch._scaled_mm` 作为回退。

**自定义 autograd Function**（[src/olmo_core/kernels/mxfp8_linear.py:L278-L380](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/mxfp8_linear.py#L278-L380)）：forward（[L279-L336](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/mxfp8_linear.py#L279-L336)）校验 `prequantized_rhs_for_dgrad` 形状与 rhs 互为转置，按 `save_wgrad_input` 决定把 wgrad 输入存成 MXFP8（同时预量化成 RHS 布局）还是 bf16；backward（[L338-L380](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/mxfp8_linear.py#L338-L380)）算 dgrad（`grad_out @ W`，校验保持 bf16）与 wgrad（`grad_out^T @ x`），并调用 `wgrad_sink.accumulate_wgrad(grad_weight)`——梯度从此离开 autograd 的 `param.grad` 世界。

**入口与 grad_anchor 技巧**（[src/olmo_core/kernels/mxfp8_linear.py:L383-L411](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/mxfp8_linear.py#L383-L411)）：`scaled_mm_mxfp8_fp8_weight` 在「sink 存在但 `mat_a` 不需要梯度」时注入 `grad_anchor`——一个 0 形状、`requires_grad=True` 的张量，保证输出有 `grad_fn`、backward（从而 wgrad 路由）一定会跑；backward 返回时它对应位置返回 `None`。

**逻辑权重仓 `FP8WeightStore`**（[src/olmo_core/nn/fp8_weight.py:L36-L80](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/fp8_weight.py#L36-L80)）：它给自己装了一个「够用的张量表面」——`shape/ndim/dtype/device/data/grad/requires_grad` 等属性（让优化器把它当参数看待），内部却只有命名 FP8 缓存 + `grad_bf16`/`main_grad_fp32` 两套梯度。默认 prequantizer 是 MoE 分组 GEMM 的量化器，`MXFP8Linear` 注入线性版量化器——一个 store 同时服务 MoE 专家与线性投影（[L16-L18](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/fp8_weight.py#L16-L18) 的注释点明了这一点）。

**三个关键生命周期方法**（[src/olmo_core/nn/fp8_weight.py:L190-L245](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/fp8_weight.py#L190-L245) 与 [L289-L304](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/fp8_weight.py#L289-L304)）：

- `replace_wgrad()`：按 `accumulate_wgrad_in_fp32` 决定梯度以 FP32 主梯度还是 BF16 形式落地；
- `release_anchor_storage()`（[L198-L223](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/fp8_weight.py#L198-L223)）：释放前强制要求所有缓存规格已初始化，然后把锚点参数的 `data` 指向一个从 1 元素基础张量 `as_strided` 出来的 0 步长占位——形状信息保留、显存几乎归零；
- `refresh_from_logical_weight()`：按 `cache_specs` 里每个 transform 加工逻辑权重后逐份重新预量化，并记录 `version_tensors` 的 `_version` 供 `_cache_is_current` 比对；
- `accumulate_wgrad()`：FP32 模式逐次 `add_` 累加到 `main_grad_fp32`，BF16 模式累加到 `grad_bf16`——这就是优化器读取的「权重梯度」。

#### 4.3.4 代码实践：跟踪一次 forward/backward 的数据流（GPU 部分待本地验证）

**实践目标**：把 4.3.2 的流程图落到源码与真实执行上，验证「权重梯度不在 `weight.grad`、而在 store 里」。

**操作步骤**：

1. **源码阅读（CPU 即可）**：对照下面的表格，从 [mxfp8_linear.py:L200](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/mxfp8_linear.py#L200) 的 `forward` 出发，逐行标注每个张量的形状与 dtype：

   | 时刻 | 张量 | 形状 | dtype |
   |---|---|---|---|
   | 输入 | `x` | `[B, S, K]` | bf16 |
   | 摊平后 | `x_2d` | `[B*S, K]`，行数须被 32 整除 | bf16 |
   | 权重缓存 | `prequantized_rhs.mat_b_q` | `[K, N]`（列主序） | e4m3 |
   | 权重缩放 | `prequantized_rhs.scale_b` | swizzle 后的 e8m0 块 | e8m0 |
   | 输出 | `out` | `[B, S, N]` | bf16 |
   | 反向 wgrad | `store.grad_bf16` | `[N, K]` | bf16 |

2. **阅读测试对照容差**：[src/test/nn/mxfp8_linear_test.py:L22-L57](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/nn/mxfp8_linear_test.py#L22-L57) 的 `test_mxfp8_linear_forward_backward_matches_reference_loosely` 用 fp32 参照层做「宽松对比」：前向 `atol=2e-3`、输入梯度 `atol=3e-3`、**权重梯度 `atol=2e-2`**——注意权重梯度的容差是前向的 10 倍（wgrad 链路量化次数更多），并断言 `layer.weight.grad is None` 而 `layer.fp8_weight_store.grad_bf16 is not None`。

3. **（有 SM100 GPU 时）运行测试**：

   ```bash
   pytest -v src/test/nn/mxfp8_linear_test.py
   ```

**需要观察的现象**：源码表中每个形状都能在断言/校验代码里找到出处；GPU 上运行时三个测试中「未对齐断言」那个（[L85-L96](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/nn/mxfp8_linear_test.py#L85-L96)）用 33 行输入触发 `AssertionError: wgrad reduction dim`。

**预期结果**：表格与源码一致；GPU 运行结果**待本地验证**（需要 SM100/Blackwell，H100 上 cuBLAS 会报 `CUBLAS_STATUS_NOT_SUPPORTED`，见该文件 [L9-L19](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/nn/mxfp8_linear_test.py#L9-L19) 的模块级 skip 标记）。

#### 4.3.5 小练习与答案

**练习 1**：`MXFP8Linear` 为什么要保存**两份**权重缓存（`rhs` 与 `rhs_for_dgrad`）？

<details><summary>参考答案</summary>

前向输出 `out = x @ W` 需要 `[K, N]` 布局的权重；反向 dgrad `grad_x = grad_out @ W` 需要 `grad_out [M, N]` 与 `[N, ...]` 维度对齐的另一侧布局。MXFP8 的块缩放依附于**行**（32 列一块），转置后行变成了列，块结构完全不同，不能靠 `transpose()` 视图免费得到另一份——所以两份缓存是在各自布局下**分别按行量化**的结果（见 [mxfp8_linear.py:L19-L30](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/mxfp8_linear.py#L19-L30) 的两个 transform：`transpose(0,1)` 与恒等）。
</details>

**练习 2**：既然 `weight.requires_grad_(False)`，为什么 backward 还能产生「权重梯度」？

<details><summary>参考答案</summary>

梯度不走 autograd 的 `weight.grad` 通道。自定义 Function 在 backward 里手工计算 wgrad 并直接调用 `wgrad_sink.accumulate_wgrad()` 写进 `FP8WeightStore`（[kernels/mxfp8_linear.py:L364-L377](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/mxfp8_linear.py#L364-L377)）。autograd 只负责「让 backward 被调用」——这正是 `grad_anchor` 存在的原因。
</details>

**练习 3**：`_cache_is_current()` 依赖的 `weight._version` 是什么？什么时候会失效？

<details><summary>参考答案</summary>

`_version` 是 PyTorch 给每个张量维护的原地修改计数器，任何 in-place 操作都会让它 +1。缓存刷新时把当时锚点权重的版本号存进 `weight_versions`；下次 forward 比对当前版本——优化器更新权重（in-place copy）后版本变化，缓存判定过期并刷新。若锚点存储已释放（优化器接管），则视为永远「当前」（由优化器负责刷新，[mxfp8_linear.py:L190-L198](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/mxfp8_linear.py#L190-L198)）。
</details>

### 4.4 模块四：两条路线的边界与启用决策

#### 4.4.1 概念说明

把两条路线并排放在一起：

| 维度 | 路线 A：float8（torchao） | 路线 B：mxfp8_linear（自研） |
|---|---|---|
| 启用方式 | `TransformerTrainModuleConfig.float8_config`（一行配置） | 模型组件内建（`fused_v2` 注意力的 `mxfp8_projections`、MoE-v2），无总开关 |
| 替换对象 | 模型里所有可转换的 `nn.Linear` | 显式构造 `MXFP8Linear` 的投影层 |
| 权重归属 | 模块自身（`Float8Linear` 包装权重，FSDP 正常分片） | `FP8WeightStore` + OLMoDDP 融合优化器的 FP32 主权重 |
| 权重梯度 | autograd 正常的 `param.grad` | 写入 store，优化器直取 |
| 训练模块 | 普通 `TransformerTrainModule`（FSDP/HSDP） | 必须 `OLMoDDPTrainModule` + `OLMoDDPOptimizer` |
| 数值配方 | tensorwise/rowwise 动态缩放（经典 FP8）或 torchao MX 原型 | 1×32 块缩放，`rceil`（默认）或 `floor` |
| 硬件门槛 | 经典 FP8 较宽（`emulate` 甚至可 CPU）；`ao_mx` 需 SM100 | 块级 scaled_mm 需 SM100（Blackwell） |
| 主要收益 | 线性层权重/激活显存与 GEMM 吞吐 | 权重缓存减半 + 激活/通信全程 MXFP8（长上下文 + MoE） |

两条路线**不能混用**在同一个权重上，而且路线 B 有一个强守门断言：普通 `TransformerTrainModule` 用的是普通优化器，只会遍历 `model.parameters()`——它永远发现不了 `FP8WeightStore` 里的逻辑权重，锚点权重又被 `requires_grad_(False)` 冻结，结果是**这些层的权重悄悄永远不更新**。为此 `TransformerTrainModule.build()` 会先调用 `_assert_no_unowned_fp8_weight_stores()` 扫描模型，发现带 `optimizer_enabled=True` 的 store 就直接抛 `OLMoConfigurationError`，提示改用 `OLMoDDPTrainModule`——把「静默错误」提前变成「响亮失败」。

#### 4.4.2 核心流程：启用决策树

```
你的模型含 FP8WeightStore 吗（fused_v2 attention / MoE-v2）？
├─ 是 → 只能走 OLMoDDPTrainModule + OLMoDDPOptimizer（路线 B，SM100 硬件）
│        MXFP8 的缩放模式用 OLMO_MXFP8_SCALE_MODE 控制（默认 rceil）
└─ 否 → 想给普通 Transformer 加低精度（路线 A）：
         ├─ 硬件 < SM89（无 FP8 Tensor Core）→ 放弃，或仅研究用 emulate=True
         ├─ 想要块缩放（ao_mx）→ 需要 SM100，AOMXLinearConfig.mxfp8_cublas_rceil()
         └─ 经典 FP8 → Float8Config(ao=AOFloat8LinearConfig.recommended())
                        （FSDP 场景通信减半；每步后自动重算动态缩放）
数值护栏（两条路线通用）：max_grad_norm、z_loss、必要时 SkipStepOptimizer 监控 loss spike
```

#### 4.4.3 源码精读

**守门断言**（[src/olmo_core/train/train_module/transformer/train_module.py:L66-L95](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/train/train_module/transformer/train_module.py#L66-L95)）：`_assert_no_unowned_fp8_weight_stores()` 遍历所有模块，找 `named_fp8_weight_stores` 属性，收集 `optimizer_enabled=True` 的 store（用 `id()` 去重），非空即抛错。docstring 明确点名了触发来源：`AttentionConfig(name="fused_v2", mxfp8_projections=True)`。

**路线 B 的模型侧入口**（[src/olmo_core/nn/attention/__init__.py:L390-L411](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/attention/__init__.py#L390-L411)）：`AttentionConfig` 的 `mxfp8_projections`（同时换 QKV 与输出投影的简写）、`mxfp8_qkv_projection`、`mxfp8_out_projection`、`mxfp8_save_qkv_for_backward`（把反向要保存的 Q/K/V 也存成 MXFP8，进一步砍激活显存）四个字段。

**路线 B 的硬件门槛注释**（[src/test/nn/mxfp8_linear_test.py:L9-L19](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/nn/mxfp8_linear_test.py#L9-L19)）：模块级 `pytestmark` 把所有测试打上 GPU 标记并要求 compute capability ≥ 10，注释解释了原因——块级（1x32）mxfp8 scaled_mm 只有 SM100/Blackwell 的 cuBLAS 支持，SM90（H100）会报 `CUBLAS_STATUS_NOT_SUPPORTED`。

**路线 A 的测试**（[src/test/float8/ao_test.py:L13-L47](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/float8/ao_test.py#L13-L47)）：`test_ao_float8_linear_config`（无 GPU 要求，装了 torchao 即可）验证 `to_ao_type()` 的往返与 `recommended()` 的两个字段；`test_ao_mx_linear_config`（[L31-L47](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/float8/ao_test.py#L31-L47)）验证 MX 镜像与 `mxfp8_cublas_rceil` 工厂。

**官方脚本对照**（[src/scripts/official/OLMo3/OLMo-3-1025-7B-long-context.py:L85-L94](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/official/OLMo3/OLMo-3-1025-7B-long-context.py#L85-L94)）：长上下文阶段 `float8_config=Float8Config(enabled=True, ao=AOFloat8LinearConfig.recommended())` + `z_loss_multiplier=1e-5` + `max_grad_norm=1.0`；同一模型的 pretrain（[OLMo-3-1025-7B-pretrain-1.py:L88](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/official/OLMo3/OLMo-3-1025-7B-pretrain-1.py#L88)）与 midtrain（[OLMo-3-1025-7B-midtrain.py:L92](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/official/OLMo3/OLMo-3-1025-7B-midtrain.py#L92)）阶段均为 `enabled=False`。这个「只在长上下文开」的选择本身就是本讲最重要的工程结论之一。

**可选依赖探测**（[src/olmo_core/utils.py:L202](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/utils.py#L202)）：`has_compute_capability(10, 0)` 是 `apply_float8_linear` MX 分支与多处代码共用的硬件探测函数（第 u1-l1 讲讲过的可选依赖哲学在 GPU 代次上的翻版）。

#### 4.4.4 代码实践：评估低精度对 loss 稳定性的影响

**实践目标**：建立一套「要不要开 float8」的评估方法——先算收益上限，再评估误差预算，最后设计小规模实验验证 loss 稳定性。

**操作步骤**：

1. **收益侧（纸面计算）**：对你自己的模型，用第 u3-l2 讲的 `num_params` 得到参数量 \(P\)，估算各部分显存：

   \[ \text{权重(bf16)} = 2P, \quad \text{AdamW 状态} \approx 8P, \quad \text{激活} \approx \text{与序列长度成正比} \]

   逐一回答：瓶颈是激活/通信（长上下文、MoE）还是优化器状态（不受益于 float8 线性层）？后者开 float8 收益有限。
2. **误差预算（CPU 仿真）**：用第 5 节综合实践的脚本测出单层 MXFP8 前向相对误差量级，再乘以「深度方向的层数敏感度」作保守估计；与 bf16 基线对比。
3. **稳定性实验设计**（有小 GPU 时）：仿照官方脚本的安全三件套，跑一个几百步的对照实验：

   ```bash
   # 基线（不开 float8）与实验（开 float8）各跑一次，固定 init_seed
   torchrun --nproc-per-node=1 src/scripts/train/OLMo2/OLMo-2-7B.py dry_run my-run \
       --train_module.max_grad_norm=1.0
   # 开启 float8 的 dotlist 覆盖（以你的脚本字段为准）：
   #   --train_module.float8_config.ao=_CLASS_:olmo_core.float8.ao.AOFloat8LinearConfig ...
   # 或直接在 build_config() 里写 Float8Config(enabled=True, ao=AOFloat8LinearConfig.recommended())
   ```

   观察：train/CE loss 曲线是否贴合、是否出现毛刺/spike、grad norm 分布是否异常。

**需要观察的现象**：两条 loss 曲线在前几百步内应基本重合（误差被归一化与梯度裁剪吸收）；若实验组出现周期性尖峰或发散，说明误差预算超了——优先回退到更高精度配方（tensorwise→rowwise→不开）而不是调大学习率。

**预期结果**：CPU 侧纸面计算与仿真可完成；GPU 侧 loss 曲线对比**待本地验证**。

#### 4.4.5 小练习与答案

**练习 1**：为什么普通 `TransformerTrainModule` 遇到含 `FP8WeightStore` 的模型要直接报错，而不是静默忽略？

<details><summary>参考答案</summary>

因为后果是「**静默不训练**」：锚点权重 `requires_grad_(False)` 且梯度走 store，普通优化器只遍历 `model.parameters()`，永远看不到 store 里的逻辑权重与梯度——模型能跑、loss 看起来正常、但这些层的权重永远停在初始值，属于最难发现的隐性 bug。守门断言（[train_module.py:L66-L95](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/train/train_module/transformer/train_module.py#L66-L95)）把它在 build 阶段变成显式错误。
</details>

**练习 2**：官方为什么只在 OLMo-3 7B 的 long-context 阶段开 float8，而在 pretrain/midtrain 阶段关掉？

<details><summary>参考答案</summary>

低精度不是免费的：每层引入百分之几量级的数值误差，训练越长、误差累积风险越大。长上下文阶段序列达 32k+，**激活显存与通信**成为首要瓶颈，float8 的收益最大、且该阶段训练步数相对短；pretrain 阶段步数极长、数值稳定性最珍贵，收益却不如长上下文明显。加上长上下文阶段同时挂了 `z_loss` 与 `max_grad_norm` 护栏（[OLMo-3-1025-7B-long-context.py:L85-L94](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/official/OLMo3/OLMo-3-1025-7B-long-context.py#L85-L94)），这是「在收益最大、风险可控的窗口集中使用低精度」的典型决策。
</details>

**练习 3**：你在 H100（SM90）集群上，能走哪条路线？

<details><summary>参考答案</summary>

只能走路线 A 的**经典 float8**（tensorwise/rowwise 配方，`Float8Config(ao=AOFloat8LinearConfig.recommended())`），H100 的 FP8 Tensor Core 支持 tensorwise/rowwise 缩放的 FP8 GEMM。路线 B（块级 scaled_mm）与路线 A 的 `ao_mx` 分支都要求 SM100（`apply_float8_linear` 的 [L118-L120](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/__init__.py#L118-L120) 会直接 `RuntimeError`）。若 torchao 支持，`emulate=True` 可在无 FP8 硬件上用软件仿真做正确性研究，但没有性能收益。
</details>

## 5. 综合实践

**任务：fp32 vs bf16 vs MXFP8 线性层——前向误差与显存占用对比（CPU 可完成主体，GPU 部分待本地验证）**

这个实践把本讲三条主线（数值格式、两条路线、启用决策）串起来：用 4.1 节的纯 torch 量化回退，在 CPU 上**精确仿真** `MXFP8Linear` 前向的数学过程（与真实内核同一套公式），对比三种精度的输出误差，并核算显存收益；有 SM100 硬件时再跑真实 `MXFP8Linear` 验证。

```python
# save as: /tmp/fp32_vs_mxfp8.py  (示例代码)
import torch
import torch.nn.functional as F
from olmo_core.kernels.mxfp8_utils import quantize_to_mxfp8, dequantize_from_mxfp8

torch.manual_seed(1256)  # 与 src/test/nn/mxfp8_linear_test.py 同 seed，方便对照

M, K, N = 64, 64, 96          # K、N 均被 32 整除，满足 MXFP8Linear 的形状契约
w_fp32 = torch.randn(N, K) * 0.05
b_fp32 = torch.randn(N) * 0.05
x_fp32 = torch.randn(M, K) * 0.05

# ── 1) fp32 参照 ───────────────────────────────────────────────
out_fp32 = F.linear(x_fp32, w_fp32, b_fp32)

# ── 2) bf16 基线（现代训练的默认精度）──────────────────────────
w_bf16, b_bf16, x_bf16 = (t.to(torch.bfloat16) for t in (w_fp32, b_fp32, x_fp32))
out_bf16 = F.linear(x_bf16, w_bf16, b_bf16)

# ── 3) MXFP8 仿真：权重与激活都按 1x32 块量化（rceil，进程默认）──
#   与真实内核一致的顺序：权重按 [N, K] 行量化、激活按 [M, K] 行量化，
#   然后在高精度里做乘加（真实硬件在 Tensor Core 内以 fp32 累加）。
w_q, w_s = quantize_to_mxfp8(w_bf16)          # e4m3 [N,K] + e8m0 [N,K/32]
x_q, x_s = quantize_to_mxfp8(x_bf16)          # e4m3 [M,K] + e8m0 [M,K/32]
w_dq = dequantize_from_mxfp8(w_q, w_s, out_dtype=torch.bfloat16)
x_dq = dequantize_from_mxfp8(x_q, x_s, out_dtype=torch.bfloat16)
out_mxfp8 = F.linear(x_dq, w_dq, b_bf16)

# ── 4) 误差统计（相对 L2 范数误差）──────────────────────────────
def rel_l2(a, ref):
    return (a.float() - ref).norm() / ref.norm()

print(f"bf16   rel-L2 err = {rel_l2(out_bf16, out_fp32):.6f}")
print(f"mxfp8  rel-L2 err = {rel_l2(out_mxfp8, out_fp32):.6f}")

# ── 5) 显存核算（每元素字节）────────────────────────────────────
elems = w_fp32.numel()
bytes_fp32  = elems * 4
bytes_bf16  = elems * 2
bytes_mxfp8 = w_q.numel() * 1 + w_s.numel() * 1          # 1.03125 B/elem
bytes_mxfp8_dual_cache = 2 * bytes_mxfp8                  # MXFP8Linear 实际存两份转置布局缓存
print(f"weight bytes: fp32={bytes_fp32}  bf16={bytes_bf16}  "
      f"mxfp8(cache x1)={bytes_mxfp8} ({bytes_mxfp8/bytes_bf16:.1%} of bf16)  "
      f"mxfp8(cache x2)={bytes_mxfp8_dual_cache}")
```

**需要观察并记录的现象**：

1. `mxfp8` 的相对误差应明显大于 `bf16`（粗略预期高一个数量级左右，因为 e4m3 的尾数比 bf16 少 4 位）；两者都应远小于 1。
2. 对照真实测试的容差：官方在 [mxfp8_linear_test.py:L50](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/nn/mxfp8_linear_test.py#L50) 用 `atol=2e-3` 验证同规模、同量级的输入（权重缩到 0.05），你的仿真误差量级应与之相容。
3. 显存：单份 MXFP8 权重缓存约为 bf16 的 51.6%、fp32 的 25.8%；`MXFP8Linear` 因存两份转置布局缓存约为 bf16 的 103%——但它换来的是**激活与 wgrad 输入**也能存成 MXFP8（`save_wgrad_input="mxfp8"`），这才是长上下文场景的大头收益；优化器接管后锚点 bf16 权重还能 `release_anchor_storage()` 释放。

**预期结果与结论**（具体数值待本地验证）：

- 单层 MXFP8 前向相对误差在 \(10^{-2}\) 量级、bf16 在 \(10^{-3}\) 量级是正常现象——这正是测试用「loosely matches」命名的原因；
- **何时值得启用 float8**：瓶颈在激活/通信（长上下文、MoE 大 EP）、线性层维度能被 16/32 整除、硬件支持（经典 FP8 需 SM89+，块缩放需 SM100）、且配有梯度裁剪/z_loss 等 loss spike 护栏时；反之，短序列、训练步数极长、数值敏感的退火阶段，官方选择保持 bf16（pretrain/midtrain 全部 `enabled=False`）。

**（可选，SM100 GPU）**：把仿真换成真实路径验证——`MXFP8Linear(64, 96, bias=True, device="cuda", dtype=torch.bfloat16)` 直接前向反向，对照 `mxfp8_linear_test.py` 的三个测试跑 `pytest -v src/test/nn/mxfp8_linear_test.py`，并打印 `layer.fp8_weight_store.grad_bf16` 确认权重梯度落在 store 而非 `weight.grad`。

## 6. 本讲小结

- OLMo-core 有**两条**低精度路线：配置驱动的 torchao 路线（`Float8Config` → `apply_float8_linear` 换层）与自研 `MXFP8Linear` + `FP8WeightStore`（权重归 OLMoDDP 融合优化器所有），前者服务普通 FSDP 训练，后者服务 MoE-v2/`fused_v2` 长上下文训练。
- MXFP8 = e4m3 数据 + e8m0 块缩放（32 元素一块，约 1.03 字节/元素）；`rceil` 缩放模式保证永不饱和、是 OLMo 内核默认（`OLMO_MXFP8_SCALE_MODE`，import 时解析），`floor` 会截断块内最大元素。
- `float8/ao.py` 的「Config 镜像」让 torchao 配置获得可序列化/可 dotlist 覆盖/惰性导入三重能力，`to_ao_type()` 是两个世界的翻译器。
- float8 换层有严格的**顺序契约**：PP 之后、CP/TP/EP/AC/compile/DP 之前、`init_weights` 之前；`lm_head.w_out` 默认豁免；FSDP float8 all-gather（`recommended()` 开启）把每步后的缩放重算挂进 `post_optim_step`。
- `MXFP8Linear` 反转了权重归属：`self.weight` 只是锚点（`requires_grad_(False)`、可释放存储），计算走两份按行预量化的 FP8 缓存，wgrad 经 autograd Function 直接写入 store；普通 `TransformerTrainModule` 遇到这种模型会**响亮报错**而不是静默漏训。
- 单层 MXFP8 前向误差在 \(10^{-2}\) 量级是预期行为（e4m3 尾数仅 3 位），官方只在长上下文阶段开启 float8 并配合 `z_loss`/`max_grad_norm` 护栏——「在收益最大、风险可控的窗口集中使用低精度」。

## 7. 下一步学习建议

- **第 u10-l9 讲（OLMoDDP 融合训练路径）**：本讲反复出现的「FP32 主权重 → FP8 缓存刷新」的另一半在优化器里——`OLMoDDPOptimizer` 如何持有主权重、按 `(进程组, dtype)` 分组回写缓冲、以及如何调用各层的 `FP8WeightStore` 完成刷新。这是路线 B 的必读续集。
- **第 u7-l1 讲（数据并行）**：回头再看 FSDP 的 all-gather 流程，理解 `enable_fsdp_float8_all_gather` 把通信对象换成 float8 后通信量减半的细节。
- **第 u5-l3 讲（SkipStepOptimizer）**：低精度训练最容易撞上的就是 loss spike，那一讲的滚动窗口检测与跳步逻辑是低精度训练的标准护栏。
- **第 u10-l2 讲（自定义 CUDA 内核）**：本讲的 Triton 量化 kernel（`kernels/mxfp8_utils.py`）与 grouped GEMM 属于同一套 `kernels/` 基建，想深入块缩放的 swizzle 布局（`to_blocked`）与 kernel 编写可以从那里入门。
- **延伸阅读**：torchao 的 [float8 训练文档](https://github.com/pytorch/ao/tree/main/torchao/float8) 与 NVIDIA 的 FP8 primer（`ao.py` docstring 中给出的链接），以及块缩放 round-up 配方的 NVIDIA MXFP8 论文（`mxfp8_utils.py` 注释中引用的 arXiv:2506.08027）。
