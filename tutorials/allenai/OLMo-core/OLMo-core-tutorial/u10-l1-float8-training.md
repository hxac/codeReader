# 低精度训练：float8 与 mxfp8

## 1. 本讲目标

学完本讲，你应该能够：

1. 区分 OLMo-core 里**两条**互不相同的低精度训练路线：
   - **路线 A（float8）**：通过 `TransformerTrainModuleConfig.float8_config` 入口，把模型里的 `nn.Linear` 原地换成 torchao 的 `Float8Linear` / `MXLinear`；
   - **路线 B（mxfp8_linear）**：OLMo-core 自研的 `MXFP8Linear` 线性层 + `FP8WeightStore` 权重仓，权重由 OLMoDDP 融合优化器持有，主要服务 MoE-v2 与 `fused_v2` 注意力的长上下文训练。
2. 理解 float8/e4m3 数据格式与 e8m0 缩放因子的数值含义，以及 `floor` 与 `rceil` 两种块缩放模式的数学差异与风险。
3. 掌握 `float8/ao.py` 的「Config 镜像层」设计：为什么 OLMo-core 要为 torchao 的配置类再造一层可序列化的 dataclass。
4. 能跟踪 `MXFP8Linear` 一次 forward/backward 的完整张量与梯度流转，理解「优化器拥有逻辑权重、模块只留锚点」这一设计。
5. 会评估低精度对 loss 稳定性的影响，并能回答「什么时候值得启用 float8」。

## 2. 前置知识

### 2.1 浮点格式速览

一个浮点数由**符号位 + 指数位 + 尾数位**组成。本讲涉及四种格式：

| 格式 | 指数位 | 尾数位 | 每元素字节 | 最大值 | 相对舍入误差上限（半 ulp） |
|---|---|---|---|---|---|
| fp32 | 8 | 23 | 4 | ~3.4e38 | \( 2^{-24} \)，约 6e-8 |
| bf16 | 8 | 7 | 2 | ~3.4e38 | \( 2^{-8} \)，约 0.39% |
| **e4m3**（float8 数据） | 4 | 3 | 1 | 448 | \( 2^{-4} \)，即 6.25% |
| **e8m0**（MX 缩放因子） | 8 | 0 | 1 | \( 2^{127} \) | 无（纯 2 的幂，精确） |

- **e4m3** 是「4 位指数 + 3 位尾数」的 8 位浮点（PyTorch 中为 `torch.float8_e4m3fn`），可表示范围约 ±448，精度极低——单个元素的相对舍入误差最高可达 6.25%。
- **e8m0**（`torch.float8_e8m0fnu`）没有尾数，只能表示 \( 2^{e-127} \)（\( e \) 为 8 位偏置指数），因此**精确**，专门用来当缩放因子。

### 2.2 为什么低精度训练能省资源

大模型训练显存的三大块：**权重**、**激活**（反向传播要保存的中间结果）、**优化器状态 + 梯度**。线性层（GEMM，矩阵乘）贡献了 Transformer 几乎全部计算量，也占据了激活显存的大头。把线性层的数据从 bf16（2 字节/元素）压到 MXFP8（约 1.03 字节/元素）能同时收获：

- 权重/激活显存近似减半；
- 显存带宽与卡间通信量近似减半（FSDP 的 all-gather 传的是权重，MoE 的 dispatch 传的是激活）；
- 在支持 FP8 Tensor Core 的硬件上获得数倍 GEMM 吞吐。

代价是数值误差：每次量化引入最高约 6% 的元素级相对误差，且误差会在前向/反向的多次量化中累积，极端时表现为 loss 毛刺甚至 loss spike（第 u5-l3 讲的 `SkipStepOptimizer` 就是为这类情况准备的防线）。

### 2.3 MX 分块缩放（microscaling）直觉

e4m3 的动态范围只有约 ±448，直接装下权重/激活会大量溢出。**MX 格式**的做法：把矩阵按行切成若干 **32 元素的块**，每个块记录一个 e8m0 缩放因子 \( s \)（块内数值量级的 2 的幂），块内元素存为 \( x/s \) 的 e4m3。这样每个块的数值都落在 e4m3 的舒适区，而缩放因子只摊薄到每元素 \( 1/32 \) 字节。张量被拆成两份存储：

- 数据 `qdata`：e4m3，形状 `[M, K]`；
- 缩放 `scales`：e8m0，形状 `[M, K/32]`。

每元素存储成本为 \( 1 + 1/32 = 33/32 \approx 1.03 \) 字节，约为 bf16 的一半、fp32 的四分之一。

### 2.4 三份 GEMM：低精度训练的共同骨架

无论哪条路线，一个线性层 \( Y = X W^T + b \) 的训练都拆成三个 GEMM，每个 GEMM 的操作数都要单独决定量化策略：

1. **前向**：\( Y = X \cdot W^T \)——量化激活 \( X \) 与权重 \( W \)；
2. **dgrad**（对输入的梯度）：\( \partial X = \partial Y \cdot W \)——量化 \( \partial Y \)，权重可直接复用；
3. **wgrad**（对权重的梯度）：\( \partial W = \partial Y^T \cdot X \)——量化 \( \partial Y \) 与保存下来的前向输入 \( X \)。

本讲会反复回到这「三 GEMM」结构：路线 A 里它是 torchao `Float8LinearConfig` 的六个 `cast_config_*` 字段，路线 B 里它是 `_ScaledMMMXFP8FP8WeightFunction` 的显式实现。

### 2.5 其他需要的基础

- **GPU compute capability（SM 版本）**：NVIDIA 每代架构一个编号，H100 是 SM90（9.0）、B200/Blackwell 是 SM100（10.0）。MX 块级（1x32）scaled_mm 在 cuBLAS 中只有 SM100 起才支持。
- **自定义 `torch.autograd.Function`**：第 u3-l5 讲 MoE 辅助损失时已见过——forward 手动 `save_for_backward`，backward 手写梯度。
- **FSDP**（第 u7-l1 讲）：参数分片、前向时 all-gather 聚合——理解「为什么 all-gather 直接传 FP8 权重能省一半通信」需要它。
- **Config / Registrable**（第 u2 单）：本讲大量出现「嵌套 dataclass 配置」。
- **parallelize_model 的固定顺序**（第 u6-l2 讲）：PP → FP8 → CP → TP → EP → 激活检查点 → compile → DP → init_weights。本讲只放大其中的 **FP8 槽位**，不重复讲整体流程。

## 3. 本讲源码地图

| 文件 | 作用 |
|---|---|
| [src/olmo_core/float8/ao.py:L27-L238](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/ao.py#L27-L238) | torchao 配置类的「镜像层」：`AOFloat8LinearConfig`、`AOMXLinearConfig` 等可序列化 Config，经 `to_ao_type()` 惰性转换成 torchao 对象 |
| [src/olmo_core/float8/__init__.py:L22-L163](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/__init__.py#L22-L163) | `Float8Config`：路线 A 总开关与三选一（`ao` / `ao_recipe` / `ao_mx`）校验，以及 `apply_float8_linear()` 模型原地换层 |
| [src/olmo_core/train/train_module/transformer/config.py:L408-L415](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/train/train_module/transformer/config.py#L408-L415) | `TransformerTrainModuleConfig.float8_config` 字段：路线 A 的配置入口（pipeline 变体在 [L510](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/train/train_module/transformer/config.py#L510) 同名） |
| [src/olmo_core/train/train_module/transformer/common.py:L53-L63](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/train/train_module/transformer/common.py#L53-L63) | `parallelize_model` 中应用 FP8 的固定槽位（PP 之后、其余并行之前） |
| [src/olmo_core/nn/transformer/model.py:L886-L904](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/transformer/model.py#L886-L904) | `Transformer.apply_fp8`：组装忽略名单（默认排除 `lm_head.w_out`）并调用换层 |
| [src/olmo_core/nn/mxfp8_linear.py:L33-L228](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/mxfp8_linear.py#L33-L228) | 自研 `MXFP8Linear` 线性层（路线 B）：权重只是「锚点」，真实计算走预量化的 MXFP8 缓存 |
| [src/olmo_core/kernels/mxfp8_linear.py:L21-L411](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/mxfp8_linear.py#L21-L411) | 路线 B 的内核层：`ScaledMMPrequantizedRHS` 权重缓存结构、`prequantize_scaled_mm_rhs` 预量化、三 GEMM 的自定义 autograd Function |
| [src/olmo_core/nn/fp8_weight.py:L21-L304](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/fp8_weight.py#L21-L304) | `FP8WeightStore`：fp32 主权重 → FP8 模型权重训练范式的通用「逻辑权重仓」 |
| [src/olmo_core/mxfp8_config.py:L6-L49](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/mxfp8_config.py#L6-L49) | 全局 MXFP8 缩放模式（`floor`/`rceil`）的常量、归一化函数与 `OLMO_MXFP8_SCALE_MODE` 环境变量默认值 |
| [src/olmo_core/kernels/mxfp8_utils.py:L1230-L1265](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/mxfp8_utils.py#L1230-L1265) | MXFP8 行量化的纯 PyTorch 参考实现（含 floor/rceil 公式与 clamp 行为），CPU 可跑 |
| [src/olmo_core/nn/attention/__init__.py:L356-L417](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/attention/__init__.py#L356-L417) | `AttentionConfig` 的 `mxfp8_projections` 等字段：`fused_v2` 注意力用 `MXFP8Linear` 做 QKV/输出投影的配置入口 |
| [src/olmo_core/nn/moe/v2/fp8.py:L21-L53](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/v2/fp8.py#L21-L53) | MoE 行级 FP8 的缩放模式枚举与校验（消费 `mxfp8_config.py` 的全局默认） |
| [src/test/nn/mxfp8_linear_test.py:L9-L96](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/nn/mxfp8_linear_test.py#L9-L96) | 路线 B 的 GPU（SM100）回归测试：前向/反向与 fp32 参照的容差断言 |
| [src/test/nn/fp8_weight_test.py:L1-L103](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/nn/fp8_weight_test.py#L1-L103) | **CPU 可跑**的权重仓接线与「所有权守卫」测试 |
| [src/test/float8/ao_test.py:L14-L47](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/float8/ao_test.py#L14-L47) | 镜像层 Config → torchao 类型往返的单元测试 |

## 4. 核心概念与源码讲解

### 4.1 路线 A 的地基：float8/ao.py——torchao 配置的「镜像层」

#### 4.1.1 概念说明

路线 A 的全部计算都委托给外部库 **torchao**（PyTorch 的量化/低精度训练库）。但 torchao 的配置类不是 dataclass，也谈不上 OLMo-core 的序列化与命令行覆盖体系（第 u2 单）。于是 OLMo-core 在 `float8/ao.py` 里为 torchao 的每个配置类型造了一个「镜像」：

- 镜像是普通 `Config` dataclass 或 `StrEnum`，**不 import torchao 也能构造、序列化、被 dotlist 覆盖**——torchao 在本仓库是可选依赖（第 u1-l1 讲的 `has_*()` 探测模式）；
- 每个镜像通过 `to_ao_type()` 在**使用前一刻**才惰性 import torchao，把自己转换成真正的 torchao 配置对象。

这解决了「可复现配置（要可序列化）」与「重依赖（装不上也不能拦住配置审阅）」之间的矛盾。

#### 4.1.2 核心流程

`to_ao_type()` 的转换流程：

1. `Config` 子类：调 `as_dict(exclude_none=True, recurse=False)` 拿到扁平字段字典；
2. 逐字段清洗：嵌套的 `_AOTypePlaceholder` 递归转换，`DType` 转成 `torch.dtype`；
3. 用清洗后的 kwargs 构造 `self.ao_type(**kwargs)`——即镜像类 `ao_type` property 返回的 torchao 类型；
4. `StrEnum` 子类：按 value 在 torchao 枚举里找到同名成员返回，找不到抛 `ValueError`。

#### 4.1.3 源码精读

镜像层的公共基类 `_AOTypePlaceholder` 声明抽象属性 `ao_type` 并实现 `to_ao_type()`：

- [src/olmo_core/float8/ao.py:L27-L51](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/ao.py#L27-L51) —— `_AOTypePlaceholder`：`ao_type` 是抽象属性（子类告诉它对应的 torchao 类型），`to_ao_type()` 负责把「OLMo 配置」翻译成「torchao 对象」。
- [src/olmo_core/float8/ao.py:L33-L43](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/ao.py#L33-L43) —— `to_ao_type()` 主体：`as_dict(exclude_none=True, recurse=False)` 收集字段，嵌套镜像递归转换、`DType` 转 `torch.dtype`，最后 `self.ao_type(**kwargs)` 构造 torchao 对象。torchao 的 import 只发生在各子类的 `ao_type` property 里（如 [L59-L62](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/ao.py#L59-L62)），这就是「惰性」的全部秘密。

枚举镜像以缩放类型为例：

- [src/olmo_core/float8/ao.py:L54-L62](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/ao.py#L54-L62) —— `AOScalingType`：只有 `dynamic`（按步动态 amax 缩放）和 `disabled` 两个成员，`to_ao_type()` 按值映射到 torchao 的 `ScalingType`。同类的还有 [L65-L73](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/ao.py#L65-L73) 的缩放粒度（tensorwise/axiswise）与 [L100-L109](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/ao.py#L100-L109) 的预置配方名（tensorwise/rowwise/rowwise_with_gw_hp）。

两个最重要的 dataclass 镜像：

- [src/olmo_core/float8/ao.py:L153-L171](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/ao.py#L153-L171) —— `AOFloat8LinearConfig`：字段与 torchao `Float8LinearConfig` 一一对应。六个 `cast_config_*`/`cast_config_*_for_grad_*` 字段正是 2.4 节三 GEMM 的六个操作数（前向输入、前向权重、dgrad 的 grad_out、wgrad 的 grad_out 与输入、以及各自的转置布局）各自的量化策略；三个 `gemm_config_*` 只有一个开关 `use_fast_accum`（FP8 累加是否走快速路径）。另有 `enable_fsdp_float8_all_gather`（FSDP all-gather 直接传 FP8 权重）、`emulate`（无 FP8 硬件时用高精度模拟 FP8 语义）与 `round_scales_to_power_of_2`。
- [src/olmo_core/float8/ao.py:L173-L179](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/ao.py#L173-L179) —— `recommended()` 静态工厂：官方推荐配方，打开 `enable_fsdp_float8_all_gather=True` 与 `round_scales_to_power_of_2=True`，其余参数留给 kwargs。
- [src/olmo_core/float8/ao.py:L189-L223](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/ao.py#L189-L223) —— `AOMXLinearConfig`：MX 格式（MXFP8/MXFP4）线性层的镜像。注意 [L216-L223](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/ao.py#L216-L223) 的 `scale_calculation_mode` 文档：torchao 默认 `floor`（最直观但最容易溢出、对梯度计算不友好，注释原文直说 "dont use"），`rceil` 是 NVIDIA 论文推荐的紧上界，`ceil` 避免溢出但易下溢，`even` 数学上最优但暂不兼容 `torch.compile`。**这是路线 A 的缩放模式旋钮，与路线 B 的 `mxfp8_config.py`（见 4.5）是两套互不相干的机制**。
- [src/olmo_core/float8/ao.py:L225-L232](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/ao.py#L225-L232) —— `mxfp8_cublas_rceil()`：官方 MXFP8 预设，选 `cuda` cast 内核 + `rceil` 缩放——即路线 A 想用 MXFP8 时的推荐起点。

#### 4.1.4 代码实践

**实践目标**：验证镜像层「无 torchao 也能配置、有序列化往返、三选一互斥」三个性质。

**操作步骤**（CPU 即可，前提是已完成第 u1-l2 讲的开发安装）：

```python
# save as /tmp/ao_mirror_lab.py, run: python /tmp/ao_mirror_lab.py
from olmo_core.float8 import Float8Config
from olmo_core.float8.ao import AOFloat8LinearConfig, AOFloat8LinearRecipe

# 1) 构造官方推荐配方并序列化
cfg = AOFloat8LinearConfig.recommended()
d = cfg.as_config_dict()
print(d)

# 2) 往返：从字典重建，验证类型与字段不丢
cfg2 = AOFloat8LinearConfig.from_dict(d)
assert cfg2.enable_fsdp_float8_all_gather is True
assert cfg2.round_scales_to_power_of_2 is True

# 3) 三选一互斥校验
try:
    Float8Config(ao=cfg, ao_recipe=AOFloat8LinearRecipe.rowwise)
    print("ERROR: should have raised")
except Exception as e:
    print("OK, raised:", type(e).__name__)

# 4)（可选，需安装 torchao）惰性转换
try:
    from torchao.float8.config import Float8LinearConfig  # noqa
    print("torchao type:", type(cfg.to_ao_type()).__name__)
except ImportError:
    print("torchao 未安装，但上面的构造/序列化/校验依然全部成功")
```

**需要观察的现象**：

- 步骤 1 打出的字典里有 `_CLASS_` 与各字段值；
- 步骤 3 抛出 `OLMoConfigurationError`，报错信息为 `'ao', 'ao_recipe', and 'ao_mx' configs are mutually exclusive`（来自 4.2 节讲到的 `validate()`）；
- 若装了 torchao，步骤 4 打印 `torchao type: Float8LinearConfig`。

**预期结果**：以上断言全部通过。镜像层的设计意义由此可直接验证——配置工作流不依赖 torchao 的存在。

**待本地验证**：若你的环境装了旧版 torchao，个别字段（如 `round_scales_to_power_of_2`）可能不被识别，以本地实际输出为准。

#### 4.1.5 小练习与答案

**练习 1**：为什么 `AOFloat8LinearConfig` 不直接继承 torchao 的 `Float8LinearConfig`？

**参考答案**：torchao 是可选依赖，若直接继承，没装 torchao 的环境连 import 这个配置模块都会失败；而 OLMo-core 的设计要求配置在任何环境都能构造、序列化（`--dry-run` 审阅配方）、被命令行 dotlist 覆盖。所以镜像层只复刻字段，torchao 类型在 `to_ao_type()` 调用时才惰性 import。

**练习 2**：`AOFloat8LinearConfig` 有六个 `cast_config_*` 字段，它们分别对应什么？

**参考答案**：对应 2.4 节三 GEMM 的六个低精度操作数——前向 GEMM 的输入与权重、dgrad GEMM 的 grad_output、wgrad GEMM 的 grad_output 与前向输入，再加上「为另一个方向的梯度准备」的转置变体（如 `cast_config_input_for_grad_weight`）。每个操作数可以独立设置缩放类型/粒度/目标 dtype。

**练习 3**：`AOMXLinearConfig` 的文档说 `floor` 是 torchao 默认但 "dont use"，那官方建议怎么配 MXFP8？

**参考答案**：用 [AOMXLinearConfig.mxfp8_cublas_rceil()](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/ao.py#L225-L232)——`mxfp8_cast_kernel_choice=cuda` + `scale_calculation_mode=rceil`，即 4.5 节详细分析的「紧上界」缩放模式。

### 4.2 路线 A 的入口：Float8Config 与 parallelize_model 的换层流程

#### 4.2.1 概念说明

路线 A 的用户界面只有一行配置：`TransformerTrainModuleConfig(float8_config=...)`。`Float8Config` 是路线 A 的总开关，它内部三选一地指向三种 torchao 玩法：

- `ao`：完整的 `AOFloat8LinearConfig`（tensorwise/rowwise 动态缩放的 Float8Linear）；
- `ao_recipe`：直接用 torchao 预置配方名（如 `rowwise`）；
- `ao_mx`：MX 格式（`AOMXLinearConfig`，MXFP8/MXFP4）。

三者互斥，`enabled=False` 时整体为 no-op。模型构建后、并行化流程中，`parallelize_model` 会在**固定槽位**上调用 `Transformer.apply_fp8`，把模型里符合条件的 `nn.Linear` **原地替换**成 torchao 的量化线性层。

#### 4.2.2 核心流程

换层的完整调用链与时机：

1. **配置挂载**：`float8_config` 是 `TransformerTrainModuleConfig` 的可选字段（pipeline 变体 `TransformerPipelineTrainModuleConfig` 同样有）。
2. **时机契约**：第 u6-l2 讲已确立 `parallelize_model` 的固定顺序 PP → **FP8** → CP → TP → EP → 激活检查点 → compile → DP → init_weights。FP8 排在除 PP 外的一切之前——因为激活检查点、`torch.compile`、FSDP2 包装都按模块类型与参数工作，必须让它们看到的是**已经换好**的量化层；torchao 官方同样要求换层先于这些操作。
3. **换层**：`Transformer.apply_fp8` 组装忽略名单（默认把 `lm_head.w_out` 加进去——LM head 输出直接决定 logits 与 loss），再调用 `Float8Config.apply_float8_linear`。
4. **替换逻辑**：`ao_mx` 走 torchao 的 `quantize_`，其余走 `convert_to_float8_training`；过滤条件是「`nn.Linear` 且两个维度都能被 16 整除」；显式列出的 `modules_to_ignore` 若一个都没匹配到会直接报错（防拼写错误静默失效）。
5. **善后**：换层可能意外解冻本来冻结的参数（torchao 的已知 bug），结尾按换层前收集的名单恢复 `requires_grad=False`；若开了 `enable_fsdp_float8_all_gather`，每个优化器步之后调用 torchao 的 `precompute_float8_dynamic_scale_for_fsdp`，为下一步 FSDP all-gather 预计算动态缩放因子（all-gather 直接传 FP8 权重，通信量减半）。

#### 4.2.3 源码精读

- [src/olmo_core/train/train_module/transformer/config.py:L408-L415](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/train/train_module/transformer/config.py#L408-L415) —— `TransformerTrainModuleConfig` 的模型设置区：`compile_model`、`float8_config` 与五套并行配置并列。这就是第 u6-l2 讲说的「并行与低精度配置都挂在 train module 上」的原因：它们都发生在「模型 build 之后、优化器 build 之前」。
- [src/olmo_core/train/train_module/transformer/common.py:L53-L63](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/train/train_module/transformer/common.py#L53-L63) —— `parallelize_model` 中的 FP8 槽位：紧跟在 `apply_pp` 之后、CP/TP/EP 之前，逐 model part 调 `m.apply_fp8(float8_config)` 并打日志 `Swapped linear layers to Float8 linear layers`。顺序是硬编码的，不是配置项。
- [src/olmo_core/float8/__init__.py:L22-L52](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/__init__.py#L22-L52) —— `Float8Config` 本体：三个互斥字段 `ao` / `ao_recipe` / `ao_mx`、`modules_to_ignore`、`enabled`；`validate()` 用「非空计数 ≤ 1」实现互斥。
- [src/olmo_core/float8/__init__.py:L54-L62](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/__init__.py#L54-L62) —— `should_precompute_float8_dynamic_scale_for_fsdp`：只有显式 `ao` 配置才检查 `enable_fsdp_float8_all_gather`；`ao_recipe`/`ao_mx` 直接返回 False。
- [src/olmo_core/float8/__init__.py:L64-L76](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/__init__.py#L64-L76) —— `apply_float8_linear` 签名与两条警告：会原地修改模型；**必须在 compile、激活检查点、FSDP(2) 包装之前调用**——与 `parallelize_model` 的槽位顺序互为印证。
- [src/olmo_core/float8/__init__.py:L86-L98](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/__init__.py#L86-L98) —— 换层过滤函数：`module_filter_fn` 要求 `nn.Linear` 的每个维度都能被 16 整除才参与转换（FP8 GEMM 的对齐要求），并顺手记录命中的忽略名单。
- [src/olmo_core/float8/__init__.py:L109-L115](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/__init__.py#L109-L115) —— 冻结参数保护：换层前收集所有 `requires_grad=False` 的参数名——因为 torchao `Float8Linear.from_float()` 在 `enable_fsdp_float8_all_gather=True` 时会覆盖 `requires_grad`（代码注释链接了 torchao issue #1871）。
- [src/olmo_core/float8/__init__.py:L118-L130](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/__init__.py#L118-L130) —— MX 分支：`ao_mx` 路线要求 **SM100 及以上**（`has_compute_capability(10, 0)` 检查），否则 `RuntimeError`；然后调 torchao 的 `quantize_` 完成换层。
- [src/olmo_core/float8/__init__.py:L132-L150](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/__init__.py#L132-L150) —— Float8 分支：`ao_recipe` 走 `Float8LinearConfig.from_recipe_name`，否则用 `ao`（或默认配置）经 `to_ao_type()` 交给 `convert_to_float8_training` 原地换层。
- [src/olmo_core/float8/__init__.py:L152-L162](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/__init__.py#L152-L162) —— 两道保险：`modules_to_ignore` 里有从未命中的名字就抛错（拼写错误不至于静默）；最后恢复冻结参数的 `requires_grad=False`。
- [src/olmo_core/nn/transformer/model.py:L886-L904](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/transformer/model.py#L886-L904) —— `Transformer.apply_fp8`：把 `lm_head.w_out` 默认加入忽略名单（logits 直接进 loss，量化噪声代价过高），调用 `apply_float8_linear`，然后置 `_fp8_enabled = True` 并记录是否需要为 FSDP 预计算动态缩放。
- [src/olmo_core/nn/transformer/model.py:L1316-L1323](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/transformer/model.py#L1316-L1323) —— `post_optim_step`：优化器步之后，若启用了 FSDP 的 FP8 all-gather，调用 torchao 的 `precompute_float8_dynamic_scale_for_fsdp(self)` 预计算动态缩放因子，让下一次 all-gather 能直接以 FP8 粒度聚合权重。
- [src/scripts/official/OLMo3/OLMo-3-1025-7B-long-context.py:L91](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/official/OLMo3/OLMo-3-1025-7B-long-context.py#L91) —— 官方用法实证：OLMo-3 7B **长上下文阶段**启用 `Float8Config(enabled=True, ao=AOFloat8LinearConfig.recommended())`。对照第 u9-l1 讲的分阶段训练：预训练阶段不开、长上下文阶段才开——因为长上下文阶段激活显存与通信压力最大，正是低精度收益最高的时刻。

#### 4.2.4 代码实践

**实践目标**：确认路线 A 的配置能从命令行到达 `parallelize_model`，并用 `--dry-run` 零成本审阅。

**操作步骤**：

1. 通读 [src/scripts/official/OLMo3/OLMo-3-1025-7B-long-context.py:L91](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/official/OLMo3/OLMo-3-1025-7B-long-context.py#L91) 所在的 `build_config()`，找到 float8 挂在 `train_module` 哪个字段上。
2. 用第 u2-l3 讲的 dry-run 机制审阅完整配置：

   ```bash
   python src/scripts/official/OLMo3/OLMo-3-1025-7B-long-context.py \
       --dry-run --save-folder=/tmp/fp8-lab
   ```

3. 用 dotlist 覆盖关掉 float8，再 dry-run 一次并对比两份输出的 `train_module.float8_config` 段：

   ```bash
   python src/scripts/official/OLMo3/OLMo-3-1025-7B-long-context.py \
       --dry-run --save-folder=/tmp/fp8-lab \
       --train_module.float8_config.enabled=False
   ```

**需要观察的现象**：第一次输出里 `train_module.float8_config` 显示 `enabled: true` 与 `ao` 镜像的完整字段（`enable_fsdp_float8_all_gather: true`、`round_scales_to_power_of_2: true`）；第二次显示 `enabled: false`。

**预期结果**：dotlist 覆盖生效，证明 float8 完全服从第 u2 单的配置体系。注意 `--dry-run` 在 build 之前返回，所以你**看不到** `parallelize_model` 的 `Swapped linear layers to Float8 linear layers` 日志——那条日志只在真实训练启动时出现。

**待本地验证**：dry-run 是否有其他环境前提（如数据路径解析）以本地实际运行为准；若报错，可改用 `src/examples/llm/train.py` 加同样的 dotlist 覆盖来观察。

#### 4.2.5 小练习与答案

**练习 1**：为什么 FP8 换层必须发生在激活检查点 / compile / FSDP 之前？请从 `parallelize_model` 的顺序与 torchao 的限制两方面回答。

**参考答案**：激活检查点按模块类型包装子层、FSDP2 按参数组织分片与 all-gather、`torch.compile` 追踪模块——如果先包装再换层，这些机制持有/追踪的就是旧的 `nn.Linear`；而且 `enable_fsdp_float8_all_gather` 要求参数已经是 torchao 的 Float8 参数才能直接以 FP8 聚合。源码层面，[common.py 的槽位顺序](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/train/train_module/transformer/common.py#L53-L63)（PP 之后立刻 FP8）与 [apply_float8_linear 的 docstring 警告](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/__init__.py#L73-L75)互相印证。

**练习 2**：`apply_fp8` 默认排除哪个子模块，为什么？

**参考答案**：`lm_head.w_out`（[model.py:L893-L897](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/transformer/model.py#L893-L897)）。LM head 的输出就是词表 logits，直接进入交叉熵；量化噪声在这里没有任何中间层可以稀释，直接污染 loss 读数。

**练习 3**：`should_precompute_float8_dynamic_scale_for_fsdp` 为什么在 `ao_recipe` 或 `ao_mx` 设置时直接返回 False？

**参考答案**：见 [float8/__init__.py:L54-L62](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/float8/__init__.py#L54-L62)——预计算动态缩放的前提是显式配置了 `enable_fsdp_float8_all_gather`，而这个开关只存在于完整的 `AOFloat8LinearConfig`（`ao` 字段）里；recipe 与 MX 配置没有这个语义，所以一律不预计算。

### 4.3 路线 B：自研 MXFP8Linear——前向、反向与 CUDA 内核

#### 4.3.1 概念说明

路线 B 不依赖 torchao，是 OLMo-core 为 **OLMoDDP 融合训练路径**（MoE-v2 + `fused_v2` 注意力，详见 u10-l9）自研的 MXFP8 线性层。它与路线 A 的本质区别在**权重的所有权**：

- 路线 A：模块自己持有（被替换后的）量化权重，普通优化器照常工作；
- 路线 B：`MXFP8Linear` 继承 `nn.Linear`，但 `weight` 被冻结（`requires_grad_(False)`），只充当**初始化/checkpoint/缓存锚点**；真正的 fp32 主参数由 OLMoDDP 融合优化器持有，模型侧只保留两份**预量化的 FP8 权重缓存**（RHS）和 BF16 逻辑梯度。

这样设计的好处：fp32 主权重只存在优化器一处（不重复占显存）、前向每次不用重新量化权重（缓存按版本号失效）、权重在 all-gather 前就可以是 FP8。代价是它**必须**搭配 OLMoDDPTrainModule（见 4.4 的所有权守卫）。两个类都标注了 `@beta_feature`——API 可能变动。

#### 4.3.2 核心流程

一次 `MXFP8Linear.forward(x)` 的流程（均为 CUDA + bf16 激活）：

1. **条件门**：`_use_mxfp8(x)` 检查 `enabled`、设备是 CUDA、输入是 bf16——任一不满足直接抛错（不做静默降级，避免「以为在用 FP8 其实没有」）；
2. **形状断言**：`in_features`/`out_features` 必须能被 32 整除（块大小对齐）；训练模式下展平后的行数也必须被 32 整除（wgrad 归约维对齐）；
3. **缓存版本检查**：比较缓存的 `weight_versions` 与 `weight._version`（PyTorch 张量的就地修改计数器），不一致则从锚点权重量化刷新；若锚点存储已被优化器释放，则模块拒绝刷新（只能由优化器从 fp32 主参数刷新）；
4. **前向 GEMM**：`mat_a`（激活）现场按行量化成 e4m3+e8m0，权重用缓存的预量化 RHS，调 `F.scaled_mm`（块级 1x32 缩放）输出 bf16；
5. **反向**（自定义 autograd Function）：
   - **dgrad**：量化 `grad_out`，与「权重的另一份缓存」（未转置布局）做 scaled_mm；
   - **wgrad**：量化 `grad_out` 的转置，与前向保存的（可选拟 MXFP8 化的）输入做 scaled_mm，结果**不写回 `weight.grad`**，而是累加进 `FP8WeightStore`（wgrad sink）；对 `weight` 本身的梯度恒为 None；
   - forward 时若传入了 `wgrad_sink` 且 `mat_a` 不需要梯度，则人为加一个 `requires_grad` 的 0 维张量把 Function 强行拉进计算图——否则 backward 根本不会执行，wgrad 会静默丢失。

#### 4.3.3 源码精读

- [src/olmo_core/nn/mxfp8_linear.py:L19-L30](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/mxfp8_linear.py#L19-L30) —— 两份缓存规格：`rhs` 存 `weight.transpose(0,1)`（前向 GEMM 的 RHS，[K,N] 列主序），`rhs_for_dgrad` 存 `weight` 本身（dgrad GEMM \( \partial Y \cdot W \) 的 RHS，[N,K]）。两个 GEMM 对权重矩阵的布局要求互为转置，所以预量化两份。
- [src/olmo_core/nn/mxfp8_linear.py:L33-L42](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/mxfp8_linear.py#L33-L42) —— 类 docstring 直白说明设计：「模块只是把 `weight` 当初始化/checkpoint/缓存锚点；`named_fp8_weight_stores()` 把逻辑权重暴露给融合优化器，由它持有 fp32 主参数并刷新本层的 MXFP8 RHS 缓存」。
- [src/olmo_core/nn/mxfp8_linear.py:L44-L77](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/mxfp8_linear.py#L44-L77) —— `__init__`：`save_wgrad_input` 只接受 `"mxfp8"`/`"bf16"`（反向保存前向输入的格式，[L63-L68](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/mxfp8_linear.py#L63-L68) 校验）；构造 `FP8WeightStore`（注入 scaled-mm 预量化器）；最后 `self.weight.requires_grad_(False)` 冻结锚点。
- [src/olmo_core/nn/mxfp8_linear.py:L140-L162](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/mxfp8_linear.py#L140-L162) —— `refresh_mxfp8_cache`：非 CUDA 或未启用就使缓存失效；**锚点存储已释放**且缓存缺失时抛 `RuntimeError`——「优化器必须直接从 fp32 主参数刷新 MXFP8 store」，这是所有权契约在模块侧的体现。
- [src/olmo_core/nn/mxfp8_linear.py:L164-L188](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/mxfp8_linear.py#L164-L188) —— `_use_mxfp8` 三条件（enabled/CUDA/bf16）与 `_assert_supported_mxfp8_shape`：in/out 维度 %32、训练时展平行数 %32（[L184-L188](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/mxfp8_linear.py#L184-L188) 的 wgrad 归约维断言，33 行输入会在这里被拦下）。
- [src/olmo_core/nn/mxfp8_linear.py:L190-L228](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/mxfp8_linear.py#L190-L228) —— `_cache_is_current`（用 `weight._version` 判断缓存是否过期）与 `forward` 主体：条件门 → reshape 成 2D → 断言 → 缓存刷新 → 调 `scaled_mm_mxfp8_fp8_weight` → reshape 回原形状 → bias 在 FP8 GEMM 之外以输出 dtype 相加。
- [src/olmo_core/kernels/mxfp8_linear.py:L21-L26](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/mxfp8_linear.py#L21-L26) —— `ScaledMMPrequantizedRHS`：一份预量化权重的全部元数据——`mat_b_q`（e4m3 数据）、`scale_b`（blocked 布局的 e8m0 缩放）、逻辑形状与量化时的张量版本号（用于缓存失效判断）。
- [src/olmo_core/kernels/mxfp8_linear.py:L75-L101](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/mxfp8_linear.py#L75-L101) —— `prequantize_scaled_mm_rhs`：把 [K,N] 权重转成 [N,K] 后按行量化（e4m3 + e8m0），再转回 [K,N]——`mat_b_q` 即 cuBLAS scaled_mm 期望的列主序 RHS。K%32、N%16 是对齐前提。
- [src/olmo_core/kernels/mxfp8_linear.py:L104-L130](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/mxfp8_linear.py#L104-L130) —— `_scaled_mm_cuda`：优先用 `torch.nn.functional.scaled_mm`（块级 `BlockWise1x32` 缩放配方），旧版 PyTorch 回落 `torch._scaled_mm`；输出 dtype 固定 bf16。块级 scaled_mm 只有 SM100 的 cuBLAS 才支持（H100 会报 `CUBLAS_STATUS_NOT_SUPPORTED`）。
- [src/olmo_core/kernels/mxfp8_linear.py:L278-L336](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/mxfp8_linear.py#L278-L336) —— `_ScaledMMMXFP8FP8WeightFunction.forward`：若提供了 `wgrad_sink`，按 `save_wgrad_input_as_mxfp8` 决定把前向输入**预先量化成 RHS 布局**保存（省激活显存）还是原样存 bf16；然后做真正的前向 GEMM，把 sink、两份权重缓存、保存的输入全部挂到 `ctx` 上。
- [src/olmo_core/kernels/mxfp8_linear.py:L338-L380](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/mxfp8_linear.py#L338-L380) —— `backward`：dgrad 用 `prequantized_rhs_for_dgrad`（权重的另一份布局）做 scaled_mm，保持 bf16；wgrad 量化 `grad_out` 的转置后与（量化的）输入做 scaled_mm，结果交给 `ctx.wgrad_sink.accumulate_wgrad(...)` 累加——**`weight.grad` 全程为 None**。
- [src/olmo_core/kernels/mxfp8_linear.py:L383-L411](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/mxfp8_linear.py#L383-L411) —— 公开入口 `scaled_mm_mxfp8_fp8_weight` 与 `grad_anchor` 技巧：当 `mat_a` 不需要梯度时（比如模块前面是冻结的 embedding），autograd 图里没有这个 Function、backward 不会跑、wgrad 会静默丢失——所以造一个 `requires_grad=True` 的标量 0 张量当额外输入（[L397-L403](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/mxfp8_linear.py#L397-L403) 的注释解释了这一点），保证 backward 必然执行。
- [src/test/nn/mxfp8_linear_test.py:L9-L19](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/nn/mxfp8_linear_test.py#L9-L19) —— 测试文件头注释直说硬件要求：块级 1x32 scaled_mm 的 cuBLAS 支持从 SM100/Blackwell 开始，H100（SM90）会抛 `CUBLAS_STATUS_NOT_SUPPORTED`，所以整个测试模块在 `compute_capability < 10` 时跳过。
- [src/test/nn/mxfp8_linear_test.py:L22-L57](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/nn/mxfp8_linear_test.py#L22-L57) —— 核心回归：MXFP8 层与 fp32 参照的前向/反向「宽松一致」——输出 `atol=2e-3`、输入梯度 `atol=3e-3`、**权重梯度 `atol=2e-2`**、bias 梯度 `atol=5e-3`；并断言 `layer.weight.grad is None`、梯度在 `fp8_weight_store.grad_bf16` 里。注意 wgrad 容差比前向松一个数量级——两次量化误差沿归约维累积的代价。

路线 B 的接线位置（谁在用 `MXFP8Linear`）：

- [src/olmo_core/nn/attention/__init__.py:L390-L402](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/attention/__init__.py#L390-L402) —— `AttentionConfig` 的三个字段：`mxfp8_projections`（同时开 QKV 与输出投影的简写）、`mxfp8_qkv_projection`、`mxfp8_out_projection`。
- [src/olmo_core/nn/attention/__init__.py:L554-L564](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/attention/__init__.py#L554-L564) —— 这些选项**只对 `fused_v2` 注意力合法**，其他实现启用即抛 `OLMoConfigurationError`。
- [src/olmo_core/nn/attention/__init__.py:L1601-L1607](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/attention/__init__.py#L1601-L1607) —— `FusedAttentionV2` 把 `w_qkv` 换成 `MXFP8Linear`（`save_wgrad_input="mxfp8"`）；输出投影同理在 [L1618-L1620](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/attention/__init__.py#L1618-L1620)。
- [src/olmo_core/nn/attention/__init__.py:L408-L417](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/attention/__init__.py#L408-L417) —— `mxfp8_save_qkv_for_backward`：把反向要用的 Q/K/V 以 MXFP8 保存（省激活显存），`default` 与 `fused_v2` 两种实现都支持；配套的打包/解包工具在 [L156-L175](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/attention/__init__.py#L156-L175)。

#### 4.3.4 代码实践

**实践目标**：不依赖 GPU 验证路线 B 的「接线契约」；有 Blackwell GPU 时再验证数值。

**操作步骤**：

1. **CPU 可跑**——运行项目自带的 CPU 测试（文件 docstring 明说这些测试不需要 GPU）：

   ```bash
   pytest -v src/test/nn/fp8_weight_test.py
   ```

2. **CPU 可跑**——用一个小脚本观察守卫行为（示例代码）：

   ```python
   # /tmp/mxfp8_lab.py — 示例代码，仅用于观察行为
   import torch
   from olmo_core.nn.mxfp8_linear import MXFP8Linear

   layer = MXFP8Linear(64, 96, bias=True)   # CPU 上构造没问题
   assert layer.weight.requires_grad is False  # 锚点被冻结
   print(layer.extra_repr())                # 显示 enabled / save_wgrad_input

   # wgrad 归约维断言：33 行（不能被 32 整除）
   try:
       layer._assert_supported_mxfp8_shape(torch.randn(33, 64, dtype=torch.bfloat16))
   except AssertionError as e:
       print("OK, shape guard:", str(e)[:60])

   # CPU 上前向会被条件门拦下（不做静默降级）
   try:
       layer(torch.randn(4, 64, dtype=torch.bfloat16))
   except RuntimeError as e:
       print("OK, device gate:", str(e)[:60])
   ```

3. **需要 SM100 GPU**（待本地验证）——运行真实数值回归：

   ```bash
   pytest -v src/test/nn/mxfp8_linear_test.py
   ```

**需要观察的现象**：步骤 1 的 5 个测试全部通过（包括「普通 train module 拒绝 MXFP8 模型」的所有权守卫测试）；步骤 2 打印出两个守卫信息与锚点冻结状态；步骤 3（如有 Blackwell）前向/反向容差断言通过。

**预期结果**：CPU 部分「全绿」证明换层契约与显式失败设计符合预期；GPU 部分的误差读数记录到 5 节的综合实践中。

#### 4.3.5 小练习与答案

**练习 1**：为什么需要 `rhs` 和 `rhs_for_dgrad` **两份**缓存，而不是一份？

**参考答案**：前向 GEMM \( X \cdot W^T \) 的 RHS 是转置后的权重 [K,N]，而 dgrad GEMM \( \partial Y \cdot W \) 的 RHS 是权重本身 [N,K]——两个 GEMM 对权重矩阵要求的布局互为转置。与其每次前向反复转置重量化，不如按各自布局预量化两份（[mxfp8_linear.py:L19-L30](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/mxfp8_linear.py#L19-L30)）。

**练习 2**：`save_wgrad_input="mxfp8"` 与 `"bf16"` 各牺牲什么、换来什么？

**参考答案**：wgrad 需要前向输入。存 bf16 是 2 字节/元素、无额外量化误差；存 mxfp8 约 1.03 字节/元素、激活显存近似减半，但给 wgrad 引入一次额外量化误差（测试对两种模式用同一组容差断言覆盖，wgrad `atol=2e-2`）。

**练习 3**：测试断言里 `layer.weight.grad is None` 而 `layer.fp8_weight_store.grad_bf16 is not None`，这说明了什么？

**参考答案**：wgrad 不走 PyTorch 的 `param.grad` 通道，而是经 `accumulate_wgrad` 累加进 `FP8WeightStore`。锚点参数不参与梯度（`requires_grad_(False)`），真正的 fp32 主参数与梯度都在优化器/权重仓一侧——这是路线 B「优化器拥有权重」设计的直接证据（见 4.4）。

### 4.4 路线 B 的账本：FP8WeightStore——「优化器拥有逻辑权重」

#### 4.4.1 概念说明

`FP8WeightStore` 是路线 B 的核心数据结构：一个「逻辑权重的账本」。它对外假装自己是一个参数（暴露 `requires_grad`/`shape`/`dtype`/`data`/`grad` 等 tensor 接口），内部实际保存：

- 若干**具名的 FP8 RHS 缓存**（按 `cache_specs` 声明的布局预量化）；
- BF16 逻辑梯度 `grad_bf16`（可选 FP32 累加 `main_grad_fp32`）；
- 一个**锚点参数**：优化器初始化 fp32 主参数之前，真实的权重张量；之后锚点存储可被释放、换成零步长占位张量。

这样 OLMoDDP 融合优化器（u10-l9）可以把 store 当成「参数」统一处理：优化器持有唯一的 fp32 主参数，每个优化器步之后直接从主参数刷新各 store 的 FP8 缓存——模型侧永远不需要存完整的 BF16 权重。

#### 4.4.2 核心流程

一个 store 的生命周期：

1. **构造**：`MXFP8Linear.__init__`（或 MoE 专家路径）声明 `logical_name`、`logical_shape`、`cache_specs`（每种布局一个变换函数）并挂上锚点参数；
2. **缓存刷新**：权重变化时（`weight._version` 不匹配）从锚点按各 spec 变换后预量化；
3. **梯度累加**：backward 的 wgrad 经 `accumulate_wgrad` 累加（BF16 或按需 FP32）；
4. **锚点释放**：优化器建好 fp32 主参数后调 `release_anchor_storage()`——锚点换成一个共享单元素的零步长张量，BF16 权重显存归零；此后刷新缓存只能由优化器从 fp32 主参数发起；
5. **所有权守卫**：`TransformerTrainModule` 构建时强制检查——发现「optimizer_enabled」的 store 却不在 OLMoDDP 路径上，立即报错。

#### 4.4.3 源码精读

- [src/olmo_core/nn/fp8_weight.py:L21-L32](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/fp8_weight.py#L21-L32) —— `FP8WeightCacheSpec`：一个缓存条目 = 名字 + 显式变换函数。注释点明设计意图：MoE 路由专家、共享专家、注意力投影各需各的布局，**不靠参数名猜测**。
- [src/olmo_core/nn/fp8_weight.py:L35-L45](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/fp8_weight.py#L35-L45) —— 类 docstring：「fp32 主权重 → FP8 模型权重」训练范式的通用存储；「普通参数可以作为形状/设备锚点挂到优化器初始化 fp32 主参数之前，之后其底层存储可以释放」。
- [src/olmo_core/nn/fp8_weight.py:L47-L80](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/fp8_weight.py#L47-L80) —— `__init__`：`prequantizer` 默认是 grouped-mm 量化器（MoE 专家用），`MXFP8Linear` 注入 scaled-mm 量化器（[L64-L70](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/fp8_weight.py#L64-L70) 注释解释了默认值的解析方式）；`weight_versions` 记录量化时的张量版本号用于失效判断。
- [src/olmo_core/nn/fp8_weight.py:L82-L146](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/fp8_weight.py#L82-L146) —— tensor 接口表面：`requires_grad` 恒为 True（优化器视角它是可训练参数）、`shape`/`dtype`/`device` 从锚点或梯度推断、`data` 直通锚点、`grad` 返回 `grad_bf16`。这让优化器把 store 当参数处理而不需要特判。
- [src/olmo_core/nn/fp8_weight.py:L190-L196](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/fp8_weight.py#L190-L196) —— `replace_wgrad`：按 `accumulate_wgrad_in_fp32` 把 wgrad 存成 FP32 主梯度或 BF16。
- [src/olmo_core/nn/fp8_weight.py:L198-L223](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/fp8_weight.py#L198-L223) —— `release_anchor_storage`：先检查所有缓存都已初始化（否则拒绝释放，[L202-L207](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/fp8_weight.py#L202-L207)），然后造一个共享单元素的零步长张量（`torch.as_strided(base, size=logical_shape, stride=(0,)*ndim)`）顶替 `anchor_param.data`——形状/设备信息保留，真实权重显存释放。
- [src/olmo_core/nn/fp8_weight.py:L225-L270](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/fp8_weight.py#L225-L270) —— 两种刷新入口：`refresh_from_logical_weight` 按各 `cache_spec.transform` 变换后逐条预量化并记录版本号；`refresh_from_tensors` 允许直接给量化结果。优化器步后走的就是前者（传入 fp32 主参数换算出的逻辑权重）。
- [src/olmo_core/nn/fp8_weight.py:L289-L304](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/fp8_weight.py#L289-L304) —— `accumulate_wgrad`：wgrad sink 的累加端，BF16 累加或 FP32 累加两分支。
- [src/olmo_core/train/train_module/transformer/train_module.py:L66-L91](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/train/train_module/transformer/train_module.py#L66-L91) —— **所有权守卫** `_assert_no_unowned_fp8_weight_stores`：docstring 讲清了问题——`TransformerTrainModule` 的普通优化器**永远发现不了这些侧挂的 store**，冻结的锚点权重会「静默地永不更新」；所以模型里存在 `optimizer_enabled` 的 store 时必须改用 `OLMoDDPTrainModule`。守卫在 build 流程中的调用点见 [L239](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/train/train_module/transformer/train_module.py#L239)。
- [src/test/nn/fp8_weight_test.py:L1-L5](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/nn/fp8_weight_test.py#L1-L5) —— 文件 docstring 声明这块是 **CPU 可跑**的覆盖：「MXFP8/grouped-mm GEMM 本身是 GPU-only（见 mxfp8_linear_test.py）；这些测试覆盖的是可注入的预量化器被正确接线」。
- [src/test/nn/fp8_weight_test.py:L17-L39](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/nn/fp8_weight_test.py#L17-L39) —— 三条接线断言：默认预量化器是 grouped-mm（MoE）、`MXFP8Linear` 注入的是 scaled-mm、`named_fp8_weight_stores()` 暴露 `["weight"]` 且锚点被冻结（注释：「优化器拥有 fp32 主参数」）。
- [src/test/nn/fp8_weight_test.py:L42-L69](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/nn/fp8_weight_test.py#L42-L69) —— 守卫测试：含 `fused_v2 + mxfp8_projections` 的模型交给 `_assert_no_unowned_fp8_weight_stores` 会抛 `OLMoConfigurationError`，报错提到 `OLMoDDPTrainModule`。

#### 4.4.4 代码实践

**实践目标**：在 CPU 上完整走一遍「构造 → 锚点冻结 → 释放被拒 → 守卫拦截」的生命周期。

**操作步骤**（示例代码，CPU 可跑）：

```python
# /tmp/store_lab.py — 示例代码
import torch
from olmo_core.nn.mxfp8_linear import MXFP8Linear
from olmo_core.kernels import prequantize_scaled_mm_rhs

layer = MXFP8Linear(64, 96, bias=False)
store = layer.fp8_weight_store

# 1) 接线契约（与项目测试一致）
assert store.prequantizer is prequantize_scaled_mm_rhs
assert layer.weight.requires_grad is False
assert [n for n, _ in layer.named_fp8_weight_stores()] == ["weight"]

# 2) 缓存未初始化时，释放锚点存储会被拒绝
try:
    layer.release_mxfp8_anchor_storage()
except RuntimeError as e:
    print("OK, release guard:", str(e)[:80])

# 3) CPU 上无法刷新缓存（量化内核的 CUDA 门），缓存仍为空
layer.refresh_mxfp8_cache()
assert store.prequantized_rhs is None
print("OK, cache invalidated on CPU")
```

**需要观察的现象**：步骤 2 抛出的 `RuntimeError` 提到「before its FP8 caches are initialized: missing ['rhs', 'rhs_for_dgrad']」；步骤 3 后缓存为空——CPU 上 `refresh_mxfp8_cache` 会走「非 CUDA → 使缓存失效」的分支。

**预期结果**：三条断言全过、两个守卫如预期触发。这验证了 4.4.2 生命周期里「释放必须先有缓存」「CPU 不能刷新」两条规则。

**待本地验证**：若未来版本允许 CPU 刷新（例如加纯 torch 路径），第 3 步行为可能变化，以本地运行结果为准。

#### 4.4.5 小练习与答案

**练习 1**：`MXFP8Linear` 为什么把 `weight.requires_grad_` 设为 False？训练岂不是没法更新权重了？

**参考答案**：锚点只是形状/设备/checkpoint 占位，真正的 fp32 主参数由 OLMoDDP 融合优化器持有并更新，每个优化器步后由优化器刷新 store 的 FP8 缓存。若锚点也参与 autograd，普通优化器会去更新一个「没人消费」的张量，既浪费显存又与主参数失去同步。wgrad 通过 `accumulate_wgrad` 进入 store，由优化器读取。

**练习 2**：`release_anchor_storage` 造的零步长占位张量有什么性质？为什么用 `torch.as_strided`？

**参考答案**：占位张量逻辑形状与原权重相同、但所有维度步长为 0、底层只有一个元素——形状/设备元信息保留（FSDP、checkpoint 等按形状处理参数的逻辑不炸），真实权重显存（每元素 2 字节起）全部释放。`as_strided` 是唯一能造出「共享单元素存储 + 任意形状」的常规手段。

**练习 3**：如果你在普通 `TransformerTrainModuleConfig` 下配置了 `AttentionConfig(name="fused_v2", mxfp8_projections=True)`，构建时会发生什么？这是谁在保护你？

**参考答案**：build 时 `TransformerTrainModule` 会调用 [`_assert_no_unowned_fp8_weight_stores`](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/train/train_module/transformer/train_module.py#L66-L91) 并抛 `OLMoConfigurationError`，提示改用 `OLMoDDPTrainModule`。它在保护你避开「锚点冻结 + 优化器发现不了 store → 权重静默永不更新」的静默失败。

### 4.5 全局旋钮：mxfp8_config.py 与 floor/rceil 缩放模式

#### 4.5.1 概念说明

块缩放因子的计算方式直接决定量化误差的分布。OLMo-core 自研内核（路线 B 及 MoE 行级 FP8）支持两种模式：

- **floor**（OCP 规范风格）：\( s = 2^{⌊log_2 m⌋ - 8} \)，其中 \( m \) 是块内最大绝对值——块最大值被映射进 \( [2^8, 2^9) = [256, 512) \)，**可能超过 e4m3 上限 448 而被截断**；
- **rceil**（NVIDIA MXFP8 论文的进位缩放）：\( s = 2^{⌈log_2 (m/448)⌉} \)——块最大值被映射进 \( (224, 448] \)，**永不截断**。

这个选择不是 Config 字段而是**进程级环境变量 `OLMO_MXFP8_SCALE_MODE`**，且在 `import olmo_core` 时解析一次、默认 `rceil`。原因：缩放模式要被编译进 Triton/CUDA 量化内核与 cuBLAS 调用路径，这些内核不经过 Python Config 系统；进程级一次解析还保证多 rank 一致。

注意与 4.1 的对照：路线 A（torchao）的缩放模式是 `AOMXLinearConfig.scale_calculation_mode` 字段（torchao 默认 floor，注释直言对梯度不友好）；路线 B 的缩放模式是这个环境变量（默认 rceil）。**两套机制各管各的路线**。

#### 4.5.2 核心流程

- `import olmo_core` → 根 `__init__` 调一次 `get_mxfp8_default_scale_mode()`，把 `OLMO_MXFP8_SCALE_MODE` 解析成常量（非法值当场报错，而不是等到内核启动）；
- 之后所有内核调用 `normalize_mxfp8_scale_mode(scale_mode)`：显式传参就校验传参，传 None 就用 import 时的默认；
- MoE 行级 FP8 的 `MoERowwiseFP8Config.validate()` 额外强制：字段值必须等于 import 时默认，防止「配置说 floor、内核跑 rceil」的漂移。

#### 4.5.3 源码精读

- [src/olmo_core/mxfp8_config.py:L6-L10](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/mxfp8_config.py#L6-L10) —— 类型与常量：`MXFP8ScaleMode` 只有 `"floor"`/`"rceil"` 两个合法值，环境变量名 `OLMO_MXFP8_SCALE_MODE`。
- [src/olmo_core/mxfp8_config.py:L13-L29](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/mxfp8_config.py#L13-L29) —— `normalize_mxfp8_scale_mode_value`：容错处理（枚举对象取 `.value`、字符串 trim/lower），非法值抛 `ValueError`。
- [src/olmo_core/mxfp8_config.py:L32-L49](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/mxfp8_config.py#L32-L49) —— **import 时刻**解析环境变量得到 `_MXFP8_DEFAULT_SCALE_MODE`（默认 `rceil`）；`normalize_mxfp8_scale_mode(None)` 回落到它。
- [src/olmo_core/__init__.py:L7-L9](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/__init__.py#L7-L9) —— 根包 import 时就调一次 `get_mxfp8_default_scale_mode()`——注释写明「Resolves OLMO_MXFP8_SCALE_MODE once」，把解析时机钉死在 import。
- [src/olmo_core/kernels/mxfp8_utils.py:L27-L29](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/mxfp8_utils.py#L27-L29) —— 三个数值常量：`_F8E4M3_MAX`（= 448，取自 `torch.finfo`）、`_F8E4M3_LARGEST_POW2`（= 8.0，即 e4m3 能精确表示的最大 2 的幂是 256）、`_F8E8M0_EXP_BIAS`（= 127）。
- [src/olmo_core/kernels/mxfp8_utils.py:L1230-L1265](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/mxfp8_utils.py#L1230-L1265) —— 纯 PyTorch 参考量化 `_quantize_to_mxfp8_torch`：reshape 成块后取 `amax`；[L1243-L1248](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/mxfp8_utils.py#L1243-L1248) 就是 floor 与 rceil 的分岔——rceil 是 `ceil(log2(max_abs / 448))`，floor 是 `floor(log2(max_abs)) - 8`；随后 clamp 指数、加偏置存成 uint8 再 `view(torch.float8_e8m0fnu)`（[L1250-L1251](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/mxfp8_utils.py#L1250-L1251)）；最后除以缩放、`nan_to_num` 并 **clamp 到 ±448**（[L1255-L1261](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/mxfp8_utils.py#L1255-L1261)）——floor 模式溢出的元素就是在这里被截断的。
- [src/olmo_core/kernels/mxfp8_utils.py:L1733-L1756](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/mxfp8_utils.py#L1733-L1756) —— `quantize_to_mxfp8` 的调度：CUDA 走 Triton fused 内核，**CPU 走上面的 torch 参考实现**——这是第 5 节 CPU 实践能跑的原因。
- [src/olmo_core/kernels/mxfp8_utils.py:L2772-L2787](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/mxfp8_utils.py#L2772-L2787) —— `quantize_rows_to_mxfp8`：行量化的公开入口（`MXFP8Linear` 的预量化器底层就是它）。
- [src/olmo_core/nn/moe/v2/fp8.py:L21-L28](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/v2/fp8.py#L21-L28) —— `MoERowwiseFP8ScaleMode`：floor 标注为「当前/OCP 风格」，rceil 标注为「NVIDIA MXFP8 论文的进位缩放配方」（链接 arXiv:2506.08027），默认值取自 `get_mxfp8_default_scale_mode()`。
- [src/olmo_core/nn/moe/v2/fp8.py:L41-L53](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/v2/fp8.py#L41-L53) —— `validate()`：字段值若与 import 时默认不一致直接报错，并提示「要在 import olmo_core 之前设置 OLMO_MXFP8_SCALE_MODE」——把「环境变量改晚了」这类配置漂移扼杀在启动时。

#### 4.5.4 代码实践

**实践目标**：在 CPU 上直接量化→反量化，实测 floor 与 rceil 的误差差异，亲眼看到 floor 的截断行为。

**操作步骤**（示例代码，CPU 可跑）：

```python
# /tmp/scale_mode_lab.py — 示例代码
import torch
from olmo_core.kernels.mxfp8_utils import (
    quantize_rows_to_mxfp8,
    dequantize_rows_from_mxfp8,
)

torch.manual_seed(0)
x = torch.randn(256, 128) * 0.05   # 模拟一层小线性层的激活

for mode in ("floor", "rceil"):
    q, s = quantize_rows_to_mxfp8(x, block_size=32, scale_mode=mode)
    x_hat = dequantize_rows_from_mxfp8(q, s, block_size=32, out_dtype=torch.float32)
    err = (x_hat - x).abs()
    rel = err / x.abs().clamp_min(1e-8)
    clamped = (q.to(torch.float32).abs() == 448).sum().item()
    print(f"{mode:6s} max_abs_err={err.max():.3e} "
          f"mean_rel_err={rel.mean():.3e} 至448截断元素数={clamped}")
```

**需要观察的现象**：

- 两种模式的平均相对误差都在 e4m3 舍入量级（\( 2^{-4} \) 附近，约几个百分点）；
- **floor** 会有一部分元素恰好等于 ±448（被 clamp 截断的块最大值），**rceil** 的截断计数应为 0；
- rceil 的平均误差通常略优（块最大值被映射到 (224, 448]，充分利用了 e4m3 范围且不溢出）。

**预期结果**：一张「mode → 误差/截断」对照表，成为 5 节结论「为什么 OLMo-core 默认 rceil」的实验依据。

**待本地验证**：具体数值随 torch 版本与随机种子变化，以本地输出为准。

#### 4.5.5 小练习与答案

**练习 1**：e8m0 为什么适合当缩放因子？

**参考答案**：它没有尾数、只能表示 2 的幂，所以缩放因子本身**没有舍入误差**（除法退化为指数加减）；且在 GPU 上可以用整数指数运算低成本处理。代价是缩放只能按 2 的幂跳变，量化误差由 e4m3 的 3 位尾数承担。

**练习 2**：把 floor 与 rceil 的映射区间算出来，解释「floor 更容易溢出」。

**参考答案**：floor：\( s = 2^{⌊log_2 m⌋ - 8} \)，块最大值除以 \( s \) 后落在 \( [2^8, 2^9) = [256, 512) \)，而 e4m3 上限是 448，于是落在 [448, 512) 的块最大值被 clamp，产生最高约 12% 的额外偏差。rceil：\( s = 2^{⌈log_2 (m/448)⌉} \)，块最大值落在 \( (448/2, 448] = (224, 448] \)，恰好不超上限。

**练习 3**：为什么缩放模式用环境变量而不是 Config 字段？`MoERowwiseFP8Config.validate` 为什么还要强制字段与默认一致？

**参考答案**：缩放模式被编译进 Triton/CUDA 内核与 MoE 行级 FP8 的启动路径，内核不经过 Python Config 系统；进程级在 import 时解析一次，保证所有 rank 与所有内核一致。`validate`（[fp8.py:L41-L53](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/v2/fp8.py#L41-L53)）强制字段等于 import 时默认，是防「配置写 floor、环境/内核实际跑 rceil」这类漂移的双保险，报错信息还提示了正确做法——在 import olmo_core 之前设置环境变量。

## 5. 综合实践

**任务：fp32 vs mxfp8——数值误差与显存收益的量化评估，最终回答「何时值得启用 float8」。**

分三档完成，按你的硬件条件选择：

### 5.1 第一档：CPU——量化误差与纸面显存

1. 运行 4.5.4 的 `scale_mode_lab.py`，记录 floor/rceil 的 `max_abs_err`、`mean_rel_err`、截断元素数。
2. 用同一个思路评估「整层」误差：取一个 [4096, 4096] 的权重，比较 `F.linear(x, W)`（fp32）与「量化 W、量化 x、反量化后再 fp32 相乘」的输出误差（示例代码）：

   ```python
   # /tmp/layer_err_lab.py — 示例代码
   import torch
   import torch.nn.functional as F
   from olmo_core.kernels.mxfp8_utils import (
       quantize_rows_to_mxfp8, dequantize_rows_from_mxfp8,
   )

   torch.manual_seed(1)
   x = torch.randn(512, 4096) * 0.05
   W = torch.randn(4096, 4096) * 0.02
   ref = F.linear(x, W)

   def q(t):
       qd, s = quantize_rows_to_mxfp8(t, block_size=32, scale_mode="rceil")
       return dequantize_rows_from_mxfp8(qd, s, block_size=32, out_dtype=torch.float32)

   out = F.linear(q(x), q(W).T)
   print("max_abs_err:", (out - ref).abs().max().item())
   print("mean_rel_err:", ((out - ref).abs() / ref.abs().clamp_min(1e-8)).mean().item())
   ```

   注意真实的 MXFP8 GEMM 是「量化后直接做 FP8 块缩放矩阵乘」，这里用反量化+fp32 相乘只是**误差量级的近似**——好处是 CPU 可跑。
3. 纸面显存：对 [4096, 4096] 权重分别算 bf16（2 B/元素）与 MXFP8（\( 1 + 1/32 \) B/元素）的占用，得出缩减比例（预期约 48%）。

### 5.2 第二档：SM100 GPU——真实前向/反向（待本地验证）

有 Blackwell 卡时：

```bash
pytest -v src/test/nn/mxfp8_linear_test.py
```

再仿照测试写一个小脚本：同一层分别用 fp32 `F.linear` 与 `MXFP8Linear` 前向+反向，记录四个误差（输出/输入梯度/权重梯度/bias 梯度）并与测试断言的容差（2e-3 / 3e-3 / 2e-2 / 5e-3）对照；用 `torch.cuda.max_memory_allocated()` 对比两种实现的峰值显存。预期权重显存接近减半、误差在容差内。

### 5.3 第三档：无 GPU——从测试断言读结论

对照 [mxfp8_linear_test.py:L44-L57](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/nn/mxfp8_linear_test.py#L44-L57) 的容差排序：输出（2e-3）< 输入梯度（3e-3）< bias 梯度（5e-3）< **权重梯度（2e-2）**。解释：wgrad 是「两个各自带量化误差的矩阵」沿 batch 维做长归约，误差相乘叠加，所以最松；而训练对 wgrad 的容忍度本来就更高（梯度只是优化方向的一阶信息）。

### 5.4 结论清单：何时值得启用 float8

完成上面任意一档后，按这个清单决策（结合第 u5-l3 讲的稳定性防线）：

- **值得开**：模型大到线性层计算/显存占比高；训练处于激活显存或权重通信的瓶颈阶段（典型如长上下文阶段——OLMo-3 7B/32B 正是只在 long-context 阶段启用，见 4.2.3 最后一条）；硬件支持（FP8 GEMM 需 SM89+，MX 块级 scaled_mm 需 SM100）；有梯度裁剪 + loss spike 检测（`SkipStepOptimizer`）兜底。
- **不值得开**：小模型（量化开销与误差不划算）、消融/复现/调试实验（先排除变量）、对 loss 读数敏感的评估微调。
- **通用保险**：保持 `lm_head` 排除在量化外（默认行为）；路线 A 优先用 `AOFloat8LinearConfig.recommended()` 或 `AOMXLinearConfig.mxfp8_cublas_rceil()`；启用后头几百步密切观察 loss 曲线与 grad norm，必要时配 `grad_debug`（u5-l3）诊断。

## 6. 本讲小结

- OLMo-core 有**两条**低精度路线：路线 A 是 `TransformerTrainModuleConfig.float8_config` → `parallelize_model` 固定槽位 → torchao 换层（`Float8Linear`/`MXLinear`），普通优化器即可训练；路线 B 是自研 `MXFP8Linear` + `FP8WeightStore`，权重由 OLMoDDP 融合优化器持有，模型侧只留 FP8 缓存与冻结锚点。
- `float8/ao.py` 是「Config 镜像层」：不依赖 torchao 即可构造、序列化、命令行覆盖，`to_ao_type()` 使用前一刻才惰性转换——可选重依赖与可复现配置兼得。
- 路线 B 的三 GEMM（前向/dgrad/wgrad）在 `_ScaledMMMXFP8FP8WeightFunction` 中显式实现：权重预量化成两份转置布局的 RHS 缓存、按 `weight._version` 失效；wgrad 不走 `weight.grad` 而是累加进 `FP8WeightStore`；`grad_anchor` 技巧保证 backward 必然执行。
- 「优化器拥有权重」由守卫强制：普通 `TransformerTrainModule` 遇到 MXFP8 模型会构建失败并指向 `OLMoDDPTrainModule`，避免权重静默不更新的失败模式。
- MXFP8 数据 = e4m3（1 B，相对误差 ≤ \( 2^{-4} \)）+ e8m0 块缩放（精确的 2 的幂，每 32 元素摊 1 B）；缩放模式 floor（块最大值映射 [256,512)，可能截断到 448）vs rceil（映射 (224,448]，永不截断），自研内核默认 rceil，由 `OLMO_MXFP8_SCALE_MODE` 在 import 时一次解析。
- 误差排序的实测/断言依据：前向 2e-3 < dgrad 3e-3 < wgrad 2e-2——量化误差沿归约维累积，wgrad 最松；启用低精度时应保留 loss spike 防线并优先在显存/通信瓶颈阶段使用。

## 7. 下一步学习建议

- **u10-l9（OLMoDDP 融合训练路径）**：本讲反复出现的「优化器持有 fp32 主参数、直接刷新 FP8 store」在那一讲完整展开——`OLMoDDPOptimizer` 的混合精度同步、梯度钩子与进程组生命周期，是路线 B 的下半场。
- **u10-l6（测试体系）**：本讲的两个测试文件正是最新测试范例的一部分：`fp8_weight_test.py` 示范了「GPU-only 的 GEMM 拆出 CPU 可跑的接线测试」，`mxfp8_linear_test.py` 示范了 compute capability 门控。
- **u3-l5 + u10-l2（MoE 与自定义内核）**：`FP8WeightStore` 的默认预量化器是 grouped-mm（MoE 专家路径），`kernels/mxfp8_utils.py` 里还有 SwiGLU 融合量化等针对 MoE 的变体，可与 grouped GEMM 一起读。
- **延伸阅读**：NVIDIA MXFP8 论文（arXiv:2506.08027，rceil 缩放配方的出处）与 torchao 的 float8/mx_formats 文档——路线 A 的深处都在那边。

