# 自定义 CUDA 内核：kernels 与 _csrc

## 1. 本讲目标

学完本讲后，你应该能够：

1. 说清 MoE 前向中「permute → grouped GEMM → unpermute」三段式数据搬运要解决什么问题，以及容量型（binned）与无丢弃型（packed）两种 token 布局分别配合哪种矩阵乘形态。
2. 区分 OLMo-core 里四条内核构建路线：Triton JIT、`torch.utils.cpp_extension` 惰性 JIT（`LazyCudaExtension`）、`load_inline`（`nn/_csrc`）与 CMake/setuptools 显式构建，并理解它们共同遵守的「import 安全」原则。
3. 读懂 `kernels/moe.py` 中 gather / scatter / binned_gather / binned_scatter 四对 Triton 内核的布局契约，以及 wgrad 内核为何单独存在。
4. 解释 grouped GEMM 的三个来源：`torch.bmm`（等长填充）、第三方 `grouped_gemm` 包（变长紧排）、`torch.nn.functional.grouped_mm`（torch ≥ 2.10），以及 `kernels/grouped_mm.py` 在第三个来源之上补的 `out=` / `input_grad_out=` 显式缓冲能力。
5. 掌握判断「一个算子何时值得下沉到自定义内核」的工程准则，并会用朴素 PyTorch 参照（naive reference）验证内核正确性——这也是仓库测试自己的做法。

本讲是 u3-l5（混合专家：路由、专家与负载均衡）的下篇：u3-l5 讲了 MoE **是什么**，本讲打开 `experts(x, weights, indices, counts)` 这个黑盒，讲它**怎么跑得快**。

## 2. 前置知识

本讲默认你已读过 u3-l5，知道 MoE = 路由器 + N 个专家 MLP + 负载均衡损失，且完整 MoE 前向依赖 GPU 内核。以下概念用一句话解释：

- **GPU 内核（kernel）与 launch**：GPU 上一段被所有线程并行执行的函数。每次调用一个内核叫一次 launch，有固定开销（微秒级）；把几千个 token 的搬运拆成几百次小 launch，开销就会淹没收益。
- **program / threadblock**：Triton 里一次内核启动的基本单位，可以理解为「一个程序实例处理一块数据」。本讲会看到两类映射：`kernels/moe.py` 的 `_padded_copy` 让**一个 program 搬一行数据**；`_binned_copy` 用**二维 grid（专家 × 槽位）**覆盖定长桶。
- **Triton**：用 Python 语法写 GPU 内核的语言，首次调用时 JIT 编译成机器码；`@triton.autotune` 能对同一内核自动尝试多组 tile/warp 配置并选最快的。
- **`torch.utils.cpp_extension`**：PyTorch 官方的 C++/CUDA 扩展机制，把 `.cpp`/`.cu` 源文件在运行时编译成可 import 的 Python 模块（靠 pybind11 绑定）。`load_inline` 是它的变体：源码直接读入再编译，不经过 setuptools 的源文件列表。
- **`torch.autograd.Function`**：自定义可微算子的基类。前向里 `save_for_backward` 存中间量，`backward` 里手写梯度。包装 CUDA 内核时必须补这一层，否则内核在训练里不可微。
- **朴素参照（naive reference）**：用最直白的循环写出的正确实现。工程惯例是：内核只负责快，朴素参照负责「什么是对的」，两者逐位对照。
- **JIT 与 AOT**：JIT（Just-In-Time）首次调用才编译、之后命中磁盘缓存；AOT（Ahead-Of-Time）提前编译。仓库内扩展走 JIT，官方 Docker 镜像（见 u9-l3）把难编译的依赖走 AOT 冻结进镜像。

形状记号约定（贯穿全讲）：展平后的 token 数 \( N \)、隐藏维 \( d \)、专家数 \( E \)、top-k 为 \( K \)、每专家容量 \( C \)。路由器输出三件套：

- `expert_weights`：\( (N, K) \)，每个 token 分给每个所选专家的权重；
- `expert_indices`：\( (N, K) \)，每个 token 选中的专家编号；
- `batch_size_per_expert`：\( (E,) \)，每个专家分到的 token 数（含 top-k 复制）。

MoE 层的理想输出是

\[ y_t \;=\; \sum_{k=1}^{K} w_{t,k}\, \mathrm{MLP}_{e_k(t)}(x_t), \]

本讲的全部数据搬运代码，都是在为这一行公式里隐含的「分组计算」服务。

## 3. 本讲源码地图

| 文件 | 作用 |
| --- | --- |
| [src/olmo_core/kernels/__init__.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/__init__.py#L1-L37) | kernels 包门面，声明「import 安全」原则并再导出各包装模块 |
| [src/olmo_core/kernels/moe.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L1-L537) | Triton 内核族：permute / unpermute / wgrad（改编自 megablocks） |
| [src/olmo_core/ops/moe.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/ops/moe.py#L1-L215) | 给上述 Triton 内核套 autograd + AMP 的包装层 |
| [src/olmo_core/nn/moe/moe.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/moe.py#L294-L327) | MoE 模块本体：router → experts → 残差混合的编排 |
| [src/olmo_core/nn/moe/parallel_mlp.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/parallel_mlp.py#L102-L183) | permute → 专家计算 → unpermute 的完整编排（本讲主线） |
| [src/olmo_core/nn/moe/mlp.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/mlp.py#L123-L292) | 专家 MLP：容量型用 `torch.bmm`，dropless 型用 grouped GEMM |
| [src/olmo_core/kernels/grouped_mm.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/grouped_mm.py#L10-L249) | `F.grouped_mm` 的带显式缓冲包装（MoE v2 消费） |
| [src/olmo_core/kernels/cuda/grouped_mm_out.cpp](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda/grouped_mm_out.cpp#L121-L188) | 上者的 C++/CUDA 源码（原地写 `out` 缓冲） |
| [src/olmo_core/kernels/moe_permute_drop.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe_permute_drop.py#L23-L148) | 「permute + 超容量丢弃」融合 CUDA 扩展的包装（MoE v2） |
| [src/olmo_core/kernels/cuda_extension_utils.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda_extension_utils.py#L183-L347) | JIT 构建基建：`load_cuda_extension` 与 `LazyCudaExtension` |
| [src/olmo_core/kernels/cuda_build_utils.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda_build_utils.py#L17-L158) | CMake 构建辅助：NVSHMEM 探测、GPU 架构映射 |
| [src/olmo_core/nn/_csrc/share_storage.cpp](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/_csrc/share_storage.cpp#L1-L29) | `load_inline` 路线的极小 C++ 扩展（StorageImpl 原地重绑） |
| [src/olmo_core/nn/output_discard_checkpoint.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/output_discard_checkpoint.py#L21-L106) | `_csrc` 的加载方，含无编译器环境的 Python fallback |
| [src/test/ops/moe_test.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/ops/moe_test.py#L41-L160) | 用 NumPy 朴素参照对拍 binned 内核的官方测试 |
| [src/test/kernels/grouped_mm_test.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/kernels/grouped_mm_test.py#L1-L87) | 用 `F.grouped_mm` 对拍带缓冲 grouped_mm 的官方测试 |

## 4. 核心概念与源码讲解

### 4.1 模块一：kernels 包全景——四条内核路线与「import 安全」

#### 4.1.1 概念说明

MoE 前向的核心矛盾：路由器把每个 token 交给 \( K \) 个专家，但「同一个专家要处理的 token」在 batch 里**不连续**。直接用朴素算子（`index_select` + 每专家一次 `matmul`）意味着 \( E \) 次 launch、不连续访存，外加 host-device 同步；这正是自定义内核要消灭的开销。OLMo-core 的解法是把计算重排成两段式布局之一，再让矩阵乘「一次成型」：

- **binned（容量布局）**：形状 \( (E, C, d) \) 的定长三维张量，专家 \( e \) 的输入就是 `x[e]`。因为每片等长，可以用一次 `torch.bmm` 完成全部专家计算；代价是容量外的槽位是纯浪费，超出容量的 token 被**丢弃**（置零）。
- **packed（紧排布局）**：形状 \( (N \cdot K, d) \) 的二维张量，按「专家 0 的所有 token、专家 1 的所有 token……」连续排列，但每段长度不定。这就要求 **grouped GEMM**（分组矩阵乘）：\( G \) 个尺寸各异的乘法 \( C_i = A_i B_i \) 在一次 GPU 调用里完成。容量型 MoE（`MoE`）用前者，无丢弃型（`DroplessMoE`）用后者。

除了「让 GEMM 一次成型」，下沉到自定义内核还有两个动机，本讲都会遇到实例：**算子融合**（把 permute 和超容量丢弃融合成一次内核：`moe_permute_drop`）与**显式缓冲复用**（把输出直接写进调用方给的缓冲：`grouped_mm` 的 `out=`）。

#### 4.1.2 核心流程

仓库里共四条构建路线，外加一个「借用外部包」，一张表看清：

| 路线 | 代表文件 | 编译时机 | 适合场景 |
| --- | --- | --- | --- |
| Triton JIT | `kernels/moe.py` | 首次调用按 GPU 架构编译 + autotune | 数据搬运、逐元素融合 |
| `cpp_extension` JIT（`LazyCudaExtension`） | `kernels/grouped_mm.py`、`kernels/moe_permute_drop.py`（源码在 `kernels/cuda/`） | 首次 `load()` 编译，磁盘缓存 | 需要 C++ 生态（CUB、ATen 内部 API）、显式缓冲 |
| `load_inline` | `nn/_csrc/share_storage.cpp` + `output_discard_checkpoint.py` | 首次调用编译 | 极小的纯 C++ 工具函数 |
| CMake/setuptools 显式构建 | `kernels/build_symm_mem_vdev2d_ext.py` + `cuda_build_utils.py` + `kernels/cuda/CMakeLists.txt` | 显式执行构建命令 | 复杂外部依赖（NVSHMEM）、多源文件 |
| 外部预编译包 | `grouped_gemm`（`nn/moe/mlp.py` 导入） | `pip install` 时 | 社区已有成熟优化 |

所有仓库内路线遵守同一条纪律：**import 安全**——`import olmo_core.kernels` 在无 GPU、无编译器的机器上也必须成功，真正的编译推迟到第一次调用。

#### 4.1.3 源码精读

先看包门面的承诺：[src/olmo_core/kernels/__init__.py:1-7](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/__init__.py#L1-L7) 明确写着「wrappers are import-safe on CPU: the CUDA/C++ extensions are built lazily on first use」。注意它的再导出清单（[L9-L23](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/__init__.py#L9-L23)）里有 `grouped_mm`、`scaled_grouped_mm`、`mxfp8_*`，但**没有** `moe`——Triton 内核模块是由 `ops/moe.py` 直接按 `olmo_core.kernels.moe` 导入的，因为它依赖 `import triton`，在部分 CPU 环境导入会失败，所以被单独隔离开。

`LazyCudaExtension` 的声明方式以 grouped_mm 为例（[src/olmo_core/kernels/grouped_mm.py:10-20](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/grouped_mm.py#L10-L20)）：

```python
_EXTENSION = LazyCudaExtension(
    name="grouped_mm",
    base_name="olmo_grouped_mm_out_ext",
    sources=("grouped_mm_out.cpp",),
    extra_cflags=["-O3"],
    verbose_env_names=("OLMO_GROUPED_MM_VERBOSE", "OLMO_MOE_CUDA_EXT_VERBOSE"),
    force_rebuild_env_names=(
        "OLMO_GROUPED_MM_FORCE_REBUILD",
        "OLMO_MOE_CUDA_EXT_FORCE_REBUILD",
    ),
)
```

这段代码声明扩展名、源文件（相对 `kernels/cuda/` 目录解析）、编译选项，以及两个环境变量：设 `OLMO_GROUPED_MM_VERBOSE=1` 打印编译日志、`OLMO_GROUPED_MM_FORCE_REBUILD=1` 清空缓存重建。此时**什么都没编译**。`moe_permute_drop` 的声明完全同构（[src/olmo_core/kernels/moe_permute_drop.py:23-34](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe_permute_drop.py#L23-L34)），只是源文件多了 `.cu` 内核文件。

第三条路线 `load_inline` 的例子只有 29 行 C++：[src/olmo_core/nn/_csrc/share_storage.cpp:12-29](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/_csrc/share_storage.cpp#L12-L29) 把 `dst` 的 `StorageImpl` 里的数据指针**原地**换成 `src` 的存储，让 autograd 保存的旧视图透过同一个 `StorageImpl` 看到新数据。它的加载方在 [src/olmo_core/nn/output_discard_checkpoint.py:43-64](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/output_discard_checkpoint.py#L43-L64)：

```python
self._ext = load_inline(
    name="olmo_share_storage_ext",
    cpp_sources=_SHARE_STORAGE_CPP_PATH.read_text(),
    functions=["share_storage"],
    verbose=False,
)
```

若编译失败（无工具链），不是抛错而是**记住失败并退回纯 Python 实现**（[L66-L106](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/output_discard_checkpoint.py#L66-L106)）——`load_inline` 路线同样贯彻「环境不能编译也不崩」。

#### 4.1.4 代码实践

**实践目标**：验证「import 安全」承诺。

1. 在你自己的环境（无论有无 GPU）运行：

```bash
python -c "import olmo_core.kernels as k; print(sorted(k.__all__))"
```

2. 再尝试导入两个更「重」的模块：

```bash
python -c "from olmo_core.kernels.moe_permute_drop import moe_permute_drop_fwd; print('import ok')"
python -c "from olmo_core.ops import moe; print(moe.kernels is not None)"
```

**需要观察的现象**：

- 第 1 条应始终成功——`LazyCudaExtension` 只是记录参数，未触发任何编译。
- 第 2 条里 `moe_permute_drop_fwd` 的导入也应成功（构建发生在第一次调用时）；而 `ops.moe.kernels` 在无 Triton 的环境可能是 `None`——这正是 [src/olmo_core/ops/moe.py:6-9](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/ops/moe.py#L6-L9) 用 `except (ImportError, RuntimeError)` 兜底的原因。
- 无 GPU 环境下**调用** `moe_permute_drop_fwd` 会在 [L125-L126](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe_permute_drop.py#L125-L126) 的 `if not inp.is_cuda: raise ValueError` 处报错，或触发一次注定失败的编译。

**预期结果**：导入零成本、调用才付出构建代价。本手册写作环境无法执行 Python，以上均为**待本地验证**。

#### 4.1.5 小练习与答案

**练习 1**：`kernels/moe.py`、`kernels/moe_permute_drop.py`、`nn/_csrc/share_storage.cpp`、symm-mem 扩展分别属于哪条构建路线？

**答案**：依次是 Triton JIT；`cpp_extension` JIT（`LazyCudaExtension`，源码 `kernels/cuda/moe_permute_drop.cpp` + `_kernel.cu`）；`load_inline`；CMake/setuptools 显式构建（`build_symm_mem_vdev2d_ext.py` 调用 `cuda_build_utils.py` 的 NVSHMEM/架构探测）。

**练习 2**：为什么 `load_cuda_extension` 把 `from torch.utils.cpp_extension import ...` 放在函数体内，而不是模块顶部？

**答案**：见 [src/olmo_core/kernels/cuda_extension_utils.py:203-204](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda_extension_utils.py#L203-L204) 的说明——这样「导入这个模块」永远不会触发扩展构建，CI、文档构建、无编译器的笔记本都能安全 `import olmo_core`。

**练习 3**：`share_storage` 的 Python fallback 为什么不能简单 `dst.set_(src)`？

**答案**：`set_()` 会把 `dst` 换成**新的** `StorageImpl`，而 autograd 已保存的 `dst` 视图仍指着旧的空存储。fallback 只能 `resize_` 原有存储再 `copy_` 进来，保住 `StorageImpl` 身份，代价是多一次分配与拷贝——见 [src/olmo_core/nn/output_discard_checkpoint.py:69-77](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/output_discard_checkpoint.py#L69-L77) 的文档字符串。

### 4.2 模块二：Triton 内核族——permute 与 unpermute 的布局契约

#### 4.2.1 概念说明

`kernels/moe.py` 开头注明改编自 megablocks（[L1](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L1)），提供 8 个内核包装函数，按「布局 × 方向 × 是否求权重梯度」分成四对：

| 布局 | gather（进专家布局） | scatter（回 token 布局） | 权重梯度内核 |
| --- | --- | --- | --- |
| packed（无填充，dropless 用） | `gather` → \( (N{\cdot}K, d) \) | `scatter`（乘路由权重后沿 \( K \) 求和） | `scatter_wgrad` |
| binned（容量填充，容量型用） | `binned_gather` → \( (E, C, d) \) | `binned_scatter` | `binned_scatter_wgrad` |

先约定簿记量（由路由结果排序得到，见模块三）：`indices` 是 `torch.sort` 给出的**位置映射**（排序后第 \( i \) 行来自原扁平序列的哪个位置），`bin_ids` 是排序后的专家 id，`bins` 是每个专家的**结束边界**（累积计数）。于是两个方向的语义可以写成两行公式：

- gather：`out[i] = x[indices[i] // K]`（top-k 复制：一个 token 的行被搬到 \( K \) 个位置）；
- scatter：`out_flat[indices[i]] = weights[indices[i]] * permuted[i]`，再对 \( K \) 求和。

wgrad 内核单独存在是因为路由权重 `expert_weights` 本身也是可训练量，其梯度是逐 \( (t,k) \) 的点积：

\[ \frac{\partial L}{\partial w_{t,k}} \;=\; \sum_{h=1}^{d} z_{t,k,h}\, g_{t,h}, \]

其中 \( z \) 是专家输出行、\( g \) 是流回的梯度行。把这类逐行点积留给朴素 PyTorch 会再产生两次 gather + 一次归约；专门的 `*_wgrad` 内核一次算完。

#### 4.2.2 核心流程

核心是**一个**参数化 Triton 内核 `_padded_copy` 同时服务 gather 与 scatter，方向由编译期常量 `A_TO_B` 切换。一次 gather 的执行流程：

1. grid 大小 = `indices.shape[0]` = \( N{\cdot}K \)，**每个 program 搬一行**。
2. 读取 `index_a = indices[pid]`（原始扁平位置）、`bin_idx = bin_ids[pid]`（该行属于哪个专家桶）。
3. 计算 `offset_in_bin = pid - bins[bin_idx - 1]`（本桶内第几个），再查 `padded_bins` 得到目的行 `index_b`。
4. 依 `A_TO_B` 决定源/目的指针：A→B 时源行是 `x[index_a // K]`；B→A 时源行是 `x[index_b]`、目的行是 `out[index_a]`。
5. 若 `SCALE` 为真，读路由权重作为乘子；按 `BLOCK_X` 分块循环把整行拷完。

`_binned_copy` 是二维 grid 版本：`(expert_idx, entry_idx)`，对超过本桶实际 token 数的槽位**直接 return**——配合输出张量的 zero-init，这正是「容量丢弃」的实现位置。`@triton.autotune`（[L31-L40](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L31-L40)）按 `NUM_COLUMNS`（即 \( d \)）为 key 缓存 5 组 `BLOCK_X × num_warps` 配置，首次遇到新宽度时自动选最快的。

#### 4.2.3 源码精读

`_padded_copy` 的索引计算（[src/olmo_core/kernels/moe.py:56-83](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L56-L83)）——这段是全模块的灵魂，两行决定布局契约：

```python
    # If we're going from A to B, divide the input index to copy
    # the same input repeatedly. If we're going from B to A we
    # need to reduce the result. Using atomics is slow, so we
    # do the reduce step in a second kernel.
    offset = index_a // TOP_K if A_TO_B else index_a
    a += tl.multiple_of(offset * NUM_COLUMNS, NUM_COLUMNS)
    b += tl.multiple_of(index_b * NUM_COLUMNS, NUM_COLUMNS)
```

注释说明了设计取舍：gather 方向用 `index_a // TOP_K` 实现一行复制 \( K \) 份；scatter 方向需要把 \( K \) 份结果加起来，但原子加很慢，所以内核只把每份写到**独占**的目的行，求和交给后面（见下）。拷贝循环与可选的权重缩放在 [L84-L101](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L84-L101)。

`gather` 包装（[L104-L140](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L104-L140)）：先做形状断言（[L112-L121](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L112-L121) 校验 `indices`、`bin_ids` 长度恰为 \( N \cdot K \)），然后分配 \( (N{\cdot}K, d) \) 输出并启动内核；[L123-L126](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L123-L126) 的注释强调 packed 布局**无填充**。`padded_scatter`（[L143-L181](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L143-L181)）分配 \( (N, K, d) \) 输出、以 `A_TO_B=False` 启动同一内核，最后在 [L181](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L181) 完成「第二个内核」——`out.sum(dim=1)` 沿 \( K \) 归约；`top_k == 1` 时直接 `view` 零开销。`scatter`（[L184-L192](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L184-L192)）是不带填充的特例：把 `bins` 同时当 `padded_bins` 用。

`_binned_copy`（[L314-L376](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L314-L376)）换成二维 grid：`index_b = expert_idx * expert_capacity + entry_idx`（[L332](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L332)），从 `bins` 读出本桶边界并算 `num_tokens`（[L336-L340](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L336-L340)），**超出容量的槽位在 [L344-L346](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L344-L346) 提前返回**——于是 `binned_gather`（[L379-L411](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L379-L411)）里 [L397](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L397) 的 `torch.zeros` 初始化至关重要：没被写的槽位保持 0，这些 0 行经专家 MLP 后仍是 0，在 scatter 求和里等于「该 (token, k) 被丢弃」。`binned_scatter`（[L414-L447](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L414-L447)）同样 zero-init（[L432](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L432)）、同样在 [L447](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L447) 沿 \( K \) 求和。

wgrad 内核 `_padded_copy_wgrad`（[L206-L254](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L206-L254)）不再搬运整行，而是算行内点积：指针摆好「专家行 × 梯度行」后，[L243-L253](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L243-L253) 在 FP32 累加器里逐块乘加，最后 `tl.sum` 存到 `wgrad[index_a]`。

最后看 autograd 包装层 [src/olmo_core/ops/moe.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/ops/moe.py#L26-L215)。Triton 内核本身不懂 autograd，四个 `torch.autograd.Function` 补上可微性：`GatherOp`（[L26-L59](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/ops/moe.py#L26-L59)）前向调 `kernels.gather`、反向调 `kernels.scatter`——gather 的反义恰是 scatter；`ScatterOp`（[L62-L123](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/ops/moe.py#L62-L123)）反向有两条边：输入梯度走 `kernels.gather`（[L91-L99](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/ops/moe.py#L91-L99)，注意这次**带权重**——链式法则里 \( \partial y_t / \partial z_{t,k} = w_{t,k} \)），权重梯度走 `kernels.scatter_wgrad`（[L101-L111](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/ops/moe.py#L101-L111)）。`BinnedGatherOp` / `BinnedScatterOp`（[L126-L215](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/ops/moe.py#L126-L215)）是 binned 布局的对应物。所有前向都挂了 `@torch.amp.custom_fwd`、反向挂 `custom_bwd`，保证 AMP autocast 下行为正确。

#### 4.2.4 代码实践

**实践目标**：把上面两行「布局契约公式」写成朴素 PyTorch 参照，先用 CPU 手工验证参照自身，再（有 GPU 时）与真实 Triton 内核对拍——完全复刻官方测试 [src/test/ops/moe_test.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/ops/moe_test.py#L41-L160) 的方法论。

**操作步骤**：

1. 写参照（示例代码，非项目源码；纯 PyTorch，CPU 可跑）：

```python
import torch

def naive_indices_and_bins(expert_indices, batch_size_per_expert):
    """复刻 ParallelMLPBase.indices_and_bins 的路由簿记。"""
    bin_ids, indices = torch.sort(expert_indices)          # 排序后的专家 id + 位置映射
    bins = torch.cumsum(batch_size_per_expert, 0).to(torch.int32)  # 每专家结束边界
    return indices.to(torch.int32), bin_ids, bins

def naive_binned_gather(x, indices, bins, expert_capacity, top_k):
    """out[e, j] = x[indices[start_e + j] // top_k]；超容量槽位保持 0（丢弃语义）。"""
    E, d = bins.shape[0], x.shape[1]
    out = torch.zeros(E, expert_capacity, d, dtype=x.dtype)
    start = 0
    for e in range(E):
        end = int(bins[e])
        for j in range(min(expert_capacity, end - start)):
            out[e, j] = x[int(indices[start + j]) // top_k]
        start = end
    return out

def naive_binned_scatter(x, indices, weights, bins, top_k):
    """out_flat[indices[start_e+j]] = weights[该扁平索引] * x[e, j]，再沿 top-k 求和。"""
    E, C, d = x.shape
    N = indices.shape[0] // top_k
    out = torch.zeros(N, top_k, d, dtype=x.dtype)
    start = 0
    for e in range(E):
        end = int(bins[e])
        for j in range(min(C, end - start)):
            dst = int(indices[start + j])
            out.view(-1, d)[dst] = weights[dst] * x[e, j]
        start = end
    return out.sum(dim=1) if top_k > 1 else out.view(N, d)
```

2. 用一个手工小例子自检（示例代码，CPU 可跑）：4 个 token、2 个专家、top-2、容量 4（不发生丢弃）：

```python
N, d, E, K, C = 4, 3, 2, 2, 4
x = torch.randn(N, d)
expert_indices = torch.tensor([0, 1,  0, 0,  1, 1,  0, 1], dtype=torch.int32)  # (N*K,)
expert_weights = torch.tensor([.6, .4, .5, .5, .9, .1, .2, .8])
sizes = torch.bincount(expert_indices.long(), minlength=E)          # -> (4, 4)
indices, bin_ids, bins = naive_indices_and_bins(expert_indices, sizes)
permuted = naive_binned_gather(x, indices, bins, C, K)              # (E, C, d)
restored = naive_binned_scatter(permuted, indices, expert_weights, bins, K)
print(permuted.shape, restored.shape)                                # (2,4,3) (4,3)
```

3. 把容量改成 `C = 2` 重跑，找出哪些 `dst`（扁平 (token, k) 位置）没被写——它们就是被丢弃的槽位，`restored` 中对应贡献为 0。

4. 有 GPU（且 Triton 可用）时与真实内核对拍（示例代码；对照 [src/test/ops/moe_test.py:41-76](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/ops/moe_test.py#L41-L76) 的做法）：

```python
from olmo_core.ops import moe as ops

device = "cuda"
sl, hs, ne, top_k, ec = 4, 2, 2, 2, 4
x = torch.randn((sl, hs)).to(device).half()
top_expert = torch.randint(0, ne, (sl * top_k,)).to(device).int()
_, indices = torch.sort(top_expert)
indices = indices.int()
bins = torch.cumsum(torch.histc(top_expert, ne, min=0, max=ne - 1), 0).int()
out = ops.binned_gather(x, indices, bins, ec, top_k)
# 与 naive_binned_gather(out 之前先 .float().cpu()) 逐位对照
```

**需要观察的现象**：步骤 2 中 `permuted` 的每个非零行都能在 `x` 里找到来源（行号 = `indices // K`）；步骤 3 中每专家恰有 2 个 `dst` 缺失；步骤 4 中两侧逐位一致。

**预期结果**：朴素参照与内核输出在容差内一致。一个诚实提醒：`indices_and_bins` 里的 `torch.sort` 未指定 `stable`，并列（同一 token 的两个专家相同等）时先后由实现决定——**对拍时必须复用同一次调用产生的 `indices`，不要两边各自排序**。本手册写作环境无 GPU，步骤 4 的对拍结果待本地验证；步骤 1-3 在任意 CPU 机器可跑。

#### 4.2.5 小练习与答案

**练习 1**：`top_k == 1` 时 `padded_scatter` 为什么走 `out.view(tokens, hs)` 而不是 `sum(dim=1)`？

**答案**：`sum` 对长度为 1 的维度是恒等但多一次归约；`view`（[L181](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L181)）零开销地 reshape。对应地 `gather` 里的 `indices // 1` 也是恒等，两条特判把 top-1 退化为纯重排。

**练习 2**：`binned_gather` 为什么必须 `torch.zeros` 初始化输出，而 `gather` 可以 `torch.empty`？

**答案**：binned 布局里超容量槽位被内核提前返回跳过（[L344-L346](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L344-L346)），只有 zero-init 才能让「没写的槽位」表现为 0 贡献，即丢弃语义；packed 布局的每个输出行都必然被某个 program 写满，`empty` 即可（[L126](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L126)）。

**练习 3**：`ScatterOp.backward` 里给 `kernels.gather` 传了 `weights`，而前向的 `GatherOp` 传的是 `None`，为什么？

**答案**：前向 gather 只是复制，无需缩放；但反向链式法则里 \( \partial y_t / \partial z_{t,k} = w_{t,k} \)，所以从输出梯度回到专家输入的 gather 必须乘路由权重（[src/olmo_core/ops/moe.py:91-99](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/ops/moe.py#L91-L99)）。`SCALE` 这个编译期开关就是为两种用法准备的（[src/olmo_core/kernels/moe.py:87](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L87)）。

### 4.3 模块三：MoE 前向的完整数据搬运链（permute → grouped GEMM → unpermute）

#### 4.3.1 概念说明

模块二只看了「搬运器」，本模块把它们串成 MoE 前向的完整链路。上游是 [src/olmo_core/nn/moe/moe.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/moe.py#L294-L327) 的 `MoEBase.forward`：路由器给出三件套，`prepare_routed_input`（可选的 latent 降维投影，见 [L329-L334](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/moe.py#L329-L334)）之后，把一切交给 `self.experts(routed_x, expert_weights, expert_indices, batch_size_per_expert)`（[L320](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/moe.py#L320)）。`experts` 是 `ParallelMLP` 或 `ParallelDroplessMLP`，两种实现的选择由 `MoEConfig.name`（`MoEType.default` / `MoEType.dropless`，[L94](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/moe.py#L94)）在 `build()`（[L131-L164](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/moe.py#L131-L164)）里分发。若配置了共享专家，输出再按 \( \frac{1}{K+1} : \frac{K}{K+1} \) 混合（[L323-L325](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/moe.py#L323-L325)）。

两种实现共享同一个编排骨架 `ParallelMLPBase.forward`，差异只在 `permute_and_compute` 内部的三个填空：**用什么布局重排、用什么形态做矩阵乘、用什么内核搬回来**。

#### 4.3.2 核心流程

容量型 `MoE`（binned 布局 + `torch.bmm`）：

```text
router → expert_weights/indices/counts        # (N,K), (N,K), (E,)
flatten 到 (N·K 摊平) → indices_and_bins      # sort + cumsum，no_grad
→ ops.binned_gather  x:(N,d) → (E,C,d)       # 超容量槽位 = 0（丢弃）
→ MoEMLP.forward     torch.bmm ×3            # (E,C,d)·(E,d,h) 等，等长所以 bmm
→ ops.binned_scatter (E,C,d) → (N,d)         # 乘路由权重、沿 K 求和
```

无丢弃型 `DroplessMoE`（packed 布局 + grouped GEMM）：

```text
→ ops.gather         x:(N,d) → (N·K,d)       # 按专家分组连续排列，组长不定
→ DroplessMoEMLP.forward → gmm ×3            # grouped GEMM：按 batch_size_per_expert 分组
→ ops.scatter        (N·K,d) → (N,d)         # 乘路由权重、沿 K 求和
```

若开启专家并行（EP），两条路径都会在 gather 之后插入 all-to-all，把 token 搬到专家所在设备再算、再搬回（[parallel_forward_once](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/parallel_mlp.py#L206-L285) 的注释写得很清楚），EP 细节留到 u7 的并行单元，本讲只聚焦单进程数据搬运。

#### 4.3.3 源码精读

**第一步：路由簿记。** [src/olmo_core/nn/moe/parallel_mlp.py:102-125](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/parallel_mlp.py#L102-L125) 的 `indices_and_bins` 用两行核心代码生成全部索引：

```python
        # Sort the expert ids to produce the scatter/gather
        # indices for the permutation.
        bin_ids, indices = torch.sort(expert_indices)
        # Calculate the bin bounds for the sorted items/tokens.
        bins = torch.empty_like(batch_size_per_expert, dtype=torch.int32)
        torch.cumsum(batch_size_per_expert, 0, out=bins)
```

`bin_ids`（排序后的专家 id）与 `bins`（每专家结束边界）正是模块二所有内核的输入；[L116-L117](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/parallel_mlp.py#L116-L117) 的 TODO 注释还指出一个已知不完美：丢弃时没有按专家权重二次排序（即丢的不是权重最低的）。

**第二步：编排骨架。** [src/olmo_core/nn/moe/parallel_mlp.py:127-183](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/parallel_mlp.py#L127-L183) 的 `forward` 先取本地张量、flatten 成 \( (N, d) \)，然后在 `torch.no_grad()` 里做排序簿记（[L158-L159](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/parallel_mlp.py#L158-L159)——排序与计数是离散决策，不应进计算图），最后按是否开启 EP 分派到 `forward_once` 或 `parallel_forward_once`。

**第三步 a：容量型三段。** `ParallelMLP.forward_once`（[L461-L485](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/parallel_mlp.py#L461-L485)）先按容量公式算 \( C \)（`expert_capacity`，[L388-L407](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/parallel_mlp.py#L388-L407)）：

\[ C \;=\; W_{\mathrm{ep}} \cdot \mathrm{mult}_8\!\left(\left\lfloor \mathrm{cf} \cdot \frac{K \cdot N_{\mathrm{local}}}{E} \right\rfloor\right), \]

即「理想每专家 token 数 × 容量因子 cf（`MoE` 默认 1.2，见 [moe.py:460](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/moe.py#L460)）再向上凑成 8 的倍数」；凑 8 是为了让每片对 GPU 友好。`permute_and_compute`（[L608-L631](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/parallel_mlp.py#L608-L631)）就是三段式的落地：

```python
        # Route the tokens for MoE computation.
        x = ops.binned_gather(x, indices, bins, expert_capacity, top_k)
        # Perform the expert computation.
        x = self.mlp(x)
        # Un-route the data for the MoE output. Items that were dropped will be zeroed out.
        x = ops.binned_scatter(x, indices, expert_weights, bins, top_k)
```

专家侧 [src/olmo_core/nn/moe/mlp.py:176-195](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/mlp.py#L176-L195) 因为输入已是等长 \( (E, C, d) \)，一次 `torch.bmm` 就完成一个投影（SwiGLU：\( z = (\mathrm{silu}(x W_1) \odot x W_3) W_2 \)）：

```python
        return torch.bmm(F.silu(torch.bmm(x, w1)) * torch.bmm(x, w3), w2).to(dtype=og_dtype)
```

注意 [L186-L190](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/mlp.py#L186-L190)：三个专家权重张量以 `(E·d, h)` 扁平存储、用时 `view` 回三维——构造处的注释（[L138-L139](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/mlp.py#L138-L139)）解释这是为了 FSDP 能在大 world size 下按专家维分片。

**第三步 b：dropless 三段。** `ParallelDroplessMLP.permute_and_compute`（[L851-L871](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/parallel_mlp.py#L851-L871)）把三个填空换成 `ops.gather` / `self.mlp(x, batch_size_per_expert)` / `ops.scatter`；返回时 `unpermute`（[L830-L849](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/parallel_mlp.py#L830-L849)）在 EP 场景做收尾。专家侧 `DroplessMoEMLP`（[mlp.py:198-292](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/mlp.py#L198-L292)）依赖 grouped GEMM：

```python
try:
    import grouped_gemm  # type: ignore
    gmm = grouped_gemm.ops.gmm
except ImportError:
    gmm = None
```

（[mlp.py:19-24](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/mlp.py#L19-L24)——这是 u1-l1 讲过的可选依赖探测模式的又一实例。）没有它时构造函数直接发出警告「MoE will be substantially slower」（[L240-L246](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/mlp.py#L240-L246)），`gmm` 方法退化成按 `batch_sizes` 循环的朴素实现（[L256-L270](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/mlp.py#L256-L270)）——注意循环里有 `.cpu().numpy()`，一次 host-device 同步，正是模块五「何时下沉」清单的反面教材。grouped-gemm 只接受 BF16（[L261-L262](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/mlp.py#L261-L262)），所以 [moe.py:339-341](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/moe.py#L339-L341) 在 latent-MoE 路径里要先把结果 cast 回配置的 dtype 再上投影。

一个值得记住的诚实代价：`ParallelDroplessMLP` 的类文档（[L638-L640](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/parallel_mlp.py#L638-L640)）明确警告开启 EP 后前向存在 host-device 同步（[L716-L718](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/parallel_mlp.py#L716-L718) 的 `.cpu().tolist()`），因为 all-to-all 的收发数量必须由 host 知道。

#### 4.3.4 代码实践

**实践目标**：端到端复刻容量型 MoE 的一条前向，追踪「token → 专家 → token」的完整数据搬运，与暴力逐 token 参照对拍；这一步不依赖 GPU。

**操作步骤**（示例代码，非项目源码；承接 4.2.4 的 `naive_*` 函数，CPU 可跑）：

1. 加上专家计算与暴力参照：

```python
import torch.nn.functional as F

def moe_expert_mlp(permuted, w1, w2, w3):
    """复刻 MoEMLP.forward 的 bmm 三连（binned 等长布局）。"""
    hidden = F.silu(permuted @ w1) * (permuted @ w3)   # (E, C, h)
    return hidden @ w2                                  # (E, C, d)

def brute_force_moe(x, expert_indices, expert_weights, kept, w1, w2, w3, K):
    """逐 token 逐专家直接算；kept 是被容量保留下来的扁平 (token,k) 集合。"""
    N = x.shape[0]
    out = torch.zeros_like(x)
    for dst in sorted(kept):
        t, k = dst // K, dst % K
        e = int(expert_indices[dst])
        hh = F.silu(x[t] @ w1[e]) * (x[t] @ w3[e])
        out[t] += expert_weights[dst] * (hh @ w2[e])
    return out

E, h = 2, 5
w1 = torch.randn(E, d, h); w3 = torch.randn(E, d, h); w2 = torch.randn(E, h, d)

# (a) 容量充足：C=4，全部保留
expert_out = moe_expert_mlp(permuted, w1, w2, w3)
out = naive_binned_scatter(expert_out, indices, expert_weights, bins, K)
kept_all = set(range(N * K))
torch.testing.assert_close(out, brute_force_moe(x, expert_indices, expert_weights, kept_all, w1, w2, w3, K))

# (b) 容量不足：C=2，每专家只保排序后前 2 个槽位
C2 = 2
permuted2 = naive_binned_gather(x, indices, bins, C2, K)
expert_out2 = moe_expert_mlp(permuted2, w1, w2, w3)
out2 = naive_binned_scatter(expert_out2, indices, expert_weights, bins, K)
kept2 = set()
start = 0
for e in range(E):
    end = int(bins[e])
    kept2 |= {int(indices[start + j]) for j in range(min(C2, end - start))}
    start = end
torch.testing.assert_close(out2, brute_force_moe(x, expert_indices, expert_weights, kept2, w1, w2, w3, K))
print("capacity MoE mini-repro OK")
```

2. 再复刻 dropless 的 packed 三段并验证两种布局在不丢弃时数值等价：

```python
def naive_gather(x, indices, top_k):
    return x[indices // top_k]                          # (N*K, d)

def naive_scatter(x, indices, weights, top_k):
    N2 = indices.shape[0] // top_k
    out = torch.zeros(N2, top_k, x.shape[1], dtype=x.dtype)
    out.view(-1, x.shape[1])[indices] = weights[indices].unsqueeze(-1) * x
    return out.sum(dim=1) if top_k > 1 else out.view(N2, x.shape[1])

packed = naive_gather(x, indices, K)
hidden = F.silu(naive_seg_mm(packed, w1, bins)) * naive_seg_mm(packed, w3, bins)
expert_out_p = naive_seg_mm(hidden, w2, bins)           # 变长分组 GEMM，见 4.4.4
out_p = naive_scatter(expert_out_p, indices, expert_weights, K)
torch.testing.assert_close(out_p, out)                  # 与容量充足路径对照
```

（`naive_seg_mm` 是 4.4.4 里按段循环的朴素 grouped GEMM，与本步的 `bins` 结束边界约定一致。）

3. 源码追踪任务：对照上面的脚本，在 [parallel_mlp.py:608-631](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/parallel_mlp.py#L608-L631) 与 [mlp.py:176-195](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/mlp.py#L176-L195) 里给你的每一行找到对应的真实调用，画出数据形状变化图：\( (N,d) \to (E,C,d) \to (E,C,h) \to (E,C,d) \to (N,d) \)。

**需要观察的现象**：(a) 与 (b) 两步 `assert_close` 均通过；步骤 2 中 packed 路径与容量充足路径输出一致。

**预期结果**：端到端 mini 复刻与暴力参照逐位一致——这说明你已能独立重建内核背后的语义。想在真实栈上验证：GPU 机器上运行 `pytest -v src/test/ops/moe_test.py`（Triton 内核对拍）与 `pytest -v src/test/nn/moe/moe_test.py`（MoE 模块级测试）。本手册写作环境无 GPU，上述 pytest 结果待本地验证。

#### 4.3.5 小练习与答案

**练习 1**：为什么 `indices_and_bins` 要放在 `torch.no_grad()` 里调用？

**答案**：`torch.sort` 与 `cumsum`（对计数）是离散路由簿记，不是可微计算；放进 no_grad 防止任何梯度试图流过它们（[parallel_mlp.py:158-159](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/parallel_mlp.py#L158-L159)）。可微的部分（路由权重本身）由 `ScatterOp`/`BinnedScatterOp` 的 wgrad 内核单独处理。

**练习 2**：容量因子 1.2、\( N=8 \)、\( K=2 \)、\( E=4 \) 时容量是多少？

**答案**：理想每专家 \( = K N / E = 4 \)，乘 1.2 得 4.8、取整 4、凑 8 的倍数得 8。公式见 [parallel_mlp.py:403-407](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/parallel_mlp.py#L403-L407)；`ensure_multiple_of` 向上凑整。

**练习 3**：一个 token 的全部 top-k 槽位都被容量丢弃时，它的 MoE 输出是什么？训练会怎么「察觉」这件事？

**答案**：输出为全零行（scatter 求和时所有贡献都是 0）。训练侧的察觉来自路由器的负载均衡损失（u3-l5）：被丢弃的 token 不会压低该专家的「实际负载」，路由分布继续被推向均衡；这也是容量型 MoE 需要 cf 留余量的原因。

**练习 4**：dropless 为什么不能像容量型那样用 `torch.bmm`？

**答案**：bmm 要求各片**等长**（\( (E, C, d) \) 的 \( C \) 固定）；packed 布局里每个专家的 token 数是运行时才确定的变长 \( m_e \)，只能用 grouped GEMM（按 `batch_size_per_expert` 或 `offs` 分组）或退化成逐专家循环。

### 4.4 模块四：grouped GEMM 的三个来源与带缓冲的 grouped_mm

#### 4.4.1 概念说明

grouped GEMM 的数学定义：\( G \) 组尺寸各异的矩阵乘

\[ C_i = A_i B_i,\qquad A_i \in \mathbb{R}^{m_i \times d},\ B_i \in \mathbb{R}^{d \times n},\ i = 0,\dots,G-1, \]

要求一次 GPU 调用完成，而不是 \( G \) 次 launch。本仓库里它有三个来源：

| 来源 | 布局要求 | 输入形式 | 使用方 |
| --- | --- | --- | --- |
| `torch.bmm` | 等长填充（binned） | \( (E, C, d) \cdot (E, d, h) \) | `MoEMLP.forward`（容量型） |
| `grouped_gemm` 包（第三方） | 变长紧排（packed） | `gmm(x, w, batch_sizes, trans_b=...)` | `DroplessMoEMLP` |
| `torch.nn.functional.grouped_mm`（torch ≥ 2.10） | 变长紧排 + `offs` 偏移 | `F.grouped_mm(a, b, offs=...)` | `kernels/grouped_mm.py` 包装、MoE v2（u10-l9） |

`kernels/grouped_mm.py` 的存在价值是给第三个来源补上 PyTorch 原生没有的两个能力：`out=`（前向把结果**原地**写进调用方给的缓冲）与 `input_grad_out=`（反向把 \( \partial L/\partial A \) 写进指定缓冲）。这不是为了好看——MoE v2 的融合路径（u10-l9）要做显存规划：permuted 激活、专家输出、梯度都复用预分配缓冲，省掉每步的分配与碎片。它的 docstring 一句话讲清（[src/olmo_core/kernels/grouped_mm.py:228-234](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/grouped_mm.py#L228-L234)）：等价于 `F.grouped_mm` 加两个显式缓冲。

#### 4.4.2 核心流程

`grouped_mm()` 是一个 `torch.autograd.Function`（`_GroupedMMWithBuffersFunction`）的入口，前向流程：

1. 调用方给了 `out` 或 `input_grad_out` 但输入不是 CUDA 张量 → 直接报错（[L235-L237](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/grouped_mm.py#L235-L237)）——显式缓冲路径只在 CUDA 上有实现。
2. 前向：有 `out` 则校验（形状、dtype、device，[L64-L85](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/grouped_mm.py#L64-L85)）后调 CUDA 扩展原地写、`mark_dirty`；无 `out` 则直接 `F.grouped_mm`。
3. 反向：**先算 wgrad（\( \partial L/\partial B \)）再算 dgrad（\( \partial L/\partial A \)）**——因为 `input_grad_out` 允许与 `mat_a` 共享存储，先写别的输出再覆写输入别名才安全（[L199](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/grouped_mm.py#L199) 的注释）；dgrad 用 `input_grad_out` 时还要断言结果真的写进了缓冲（[L210-L213](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/grouped_mm.py#L210-L213)）。
4. col-major（转置布局）输入用两次 `transpose` + 复用正向 GEMM 实现（[L118-L147](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/grouped_mm.py#L118-L147)）。

输出形状按四种输入组合推断（[L40-L61](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/grouped_mm.py#L40-L61)）：2D×2D 时 `offs` 必填且输出堆叠成 \( (G, M, N) \) 三维；2D×3D 与 3D×2D 输出 \( (M, N) \)；3D×3D 输出 \( (G, M, N) \)。`offs` 的语义是**每组的结束行偏移**（累积和），与 `kernels/moe.py` 的 `bins` 同一约定。

#### 4.4.3 源码精读

前向的双路径（[src/olmo_core/kernels/grouped_mm.py:150-179](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/grouped_mm.py#L150-L179)）：

```python
        if out is not None:
            _check_out_buffer(out=out, mat_a=mat_a, mat_b=mat_b, offs=offs, out_dtype=out_dtype)
            result = _grouped_mm_out_cuda(mat_a, mat_b, out=out, offs=offs, bias=bias)
            if result is out:
                ctx.mark_dirty(result)
        else:
            result = F.grouped_mm(mat_a, mat_b, offs=offs, bias=bias, out_dtype=out_dtype)
```

`_grouped_mm_out_cuda` 被整个标了 `@torch.compiler.disable`（[L27-L37](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/grouped_mm.py#L27-L37)）——torch.compile 无法追踪 JIT 扩展调用，主动豁免避免编译报错。它调用的 `ext.grouped_mm_out_cuda` 来自 C++ 源码 [src/olmo_core/kernels/cuda/grouped_mm_out.cpp:121-176](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda/grouped_mm_out.cpp#L121-L176)，其核心是复用 PyTorch **内部**的 grouped GEMM 实现，把结果写进 `out` 而不是新分配：

```cpp
  if (use_fast_path) {
    try {
      at::cuda::detail::bf16bf16_grouped_mm(mat_a, mat_b, offs, bias, out);
      return out;
    } catch (const c10::Error&) {
      // Fall back if the fast kernel is unavailable for the current build/device.
    }
  }
  at::native::_grouped_mm_fallback(mat_a, mat_b, offs, bias, out_dtype, out);
```

fast path 的准入条件在 [L99-L117](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda/grouped_mm_out.cpp#L99-L117)：三个张量都得是 BF16、`out` 的布局要满足 16 字节对齐的 padded stride（[L78-L97](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda/grouped_mm_out.cpp#L78-L97)），ROCm 直接排除。这段「fast path 与 fallback」的行为在消费方 [src/olmo_core/nn/moe/v2/routed_experts.py:1-25](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/v2/routed_experts.py#L1-L25) 的模块文档里有完整笔记： aten 的 `_grouped_mm` 在 CUDA 上优先走 `bf16bf16_grouped_mm`（sm90/sm100），否则 fallback 会 `offs.cpu()` 引入 D2H 同步——这正是包装层存在的另一个理由：自己控制路径、自己给出可预测的缓冲。MoE v2 以 `grouped_mm as grouped_mm_with_buffers` 导入它（[L50](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/v2/routed_experts.py#L50)）。

`offs` 约定的对比值得单独记：`grouped_mm` 的 `offs` 是**结束**偏移（`cumsum` 结果，见测试 [L13-L14](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/kernels/grouped_mm_test.py#L13-L14)）；而 4.5 将看到的 `moe_permute_drop` 用的是**起始**偏移（`cumsum - splits`，[utils.py:180-181](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/utils.py#L180-L181)）。同一仓库里两种约定并存，读内核前先确认偏移语义。

#### 4.4.4 代码实践

**实践目标**：用官方测试的方法验证 `kernels/grouped_mm` 与 `F.grouped_mm` 等价，并写出朴素 grouped GEMM 参照。

**操作步骤**：

1. 精读 [src/test/kernels/grouped_mm_test.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/kernels/grouped_mm_test.py#L1-L87) 的四个测试：`test_grouped_mm_wrapper_matches_torch_grouped_mm`（[L20-L28](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/kernels/grouped_mm_test.py#L20-L28)）对拍默认路径；`..._writes_forward_out_buffer`（[L31-L41](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/kernels/grouped_mm_test.py#L31-L41)）用 `untyped_storage().data_ptr()` 断言**真的写进了缓冲**而不是返回新张量；`..._writes_input_grad_out_buffer`（[L44-L63](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/kernels/grouped_mm_test.py#L44-L63)）对 `torch.autograd.grad` 的梯度做同样断言；最后（[L66-L87](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/kernels/grouped_mm_test.py#L66-L87)）验证前向与两个梯度都和 `F.grouped_mm` 一致。注意这些测试都挂 `@requires_torch_grouped_mm`（定义在 [src/olmo_core/testing/utils.py:219-224](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/testing/utils.py#L219-L224)），无 GPU 或 torch < 2.10 会自动跳过——这是 u1-l2 讲过的跳过机制。

2. 写朴素参照（示例代码，CPU 可跑；与 `DroplessMoEMLP.gmm` 的 fallback 循环 [mlp.py:264-270](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/mlp.py#L264-L270) 同构）：

```python
def naive_seg_mm(a, b, ends):
    """按组循环的朴素 grouped GEMM；ends[g] 是第 g 组的结束行偏移。"""
    out, start = [], 0
    for g in range(b.shape[0]):
        end = int(ends[g])
        out.append(a[start:end] @ b[g])
        start = end
    return torch.cat(out)

group_sizes = torch.tensor([3, 2, 3])
offs = torch.cumsum(group_sizes, dim=0)
a = torch.randn(int(offs[-1]), 512)
b = torch.randn(group_sizes.numel(), 512, 512)
ref = torch.cat([a[:3] @ b[0], a[3:5] @ b[1], a[5:] @ b[2]])
torch.testing.assert_close(naive_seg_mm(a, b, offs), ref)
```

3. 有 GPU 时把朴素参照与真实实现对拍（示例代码，待本地验证）：

```python
from olmo_core.kernels import grouped_mm
out = grouped_mm(a.cuda(), b.cuda(), offs=offs.to(torch.int32).cuda())
torch.testing.assert_close(out.cpu(), ref)
```

并在 GPU 机器上运行：`pytest -v src/test/kernels/grouped_mm_test.py`。

**需要观察的现象**：步骤 2 中 `assert_close` 通过（朴素参照自证）；步骤 3 中带缓冲版本返回张量的 `data_ptr` 与传入缓冲一致、数值与 `F.grouped_mm` 逐位一致。

**预期结果**：`grouped_mm` 是 `F.grouped_mm` 的严格超集——不带缓冲时行为逐位一致（官方测试已锁定），带缓冲时多出原地写入。无 GPU 环境下步骤 3 与 pytest 结果**待本地验证**。

#### 4.4.5 小练习与答案

**练习 1**：`out=` 缓冲给 MoE v2 带来的具体收益是什么？

**答案**：前向输出与输入梯度都写入预分配缓冲（[L162-L166](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/grouped_mm.py#L162-L166)、[L208-L213](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/grouped_mm.py#L208-L213)），让 MoE v2（u10-l9 的融合路径）能在多个 micro-batch / 多层之间复用同一块显存，消除分配器抖动与碎片；测试用 `data_ptr` 断言「真写进去了」。

**练习 2**：为什么 backward 必须先算 \( \partial L/\partial B \) 再算 \( \partial L/\partial A \)？

**答案**：[L199](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/grouped_mm.py#L199) 的注释：`input_grad_out`（\( \partial L/\partial A \) 的目的地）允许与 `mat_a` 共享存储；若先写 dgrad，随后的 wgrad 计算再读 `mat_a` 时就读到被覆写的值。先 wgrad 后 dgrad 则互不干扰。

**练习 3**：`offs` 传了 GPU 张量就一定没有 host 同步吗？

**答案**：不一定。fast path（BF16、布局对齐、sm90/sm100）下没有；否则走 `_grouped_mm_fallback`，它会 `offs.cpu()`——[routed_experts.py:18-20](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/v2/routed_experts.py#L18-L20) 的笔记明确记录了这个坑，这也是仓库自己包一层的原因之一。

### 4.5 模块五：构建基建与「何时下沉到自定义内核」

#### 4.5.1 概念说明

JIT 构建看起来美好，但分布式训练把三个工程问题摆上台面：

1. **并发构建**：`torchrun` 拉起的 8 个 rank 同时首次调用同一个扩展，会同时在同一目录里编译、互相覆盖产物。解法是跨进程构建锁 + 陈锁清理 + 瞬态错误重试。
2. **缓存误复用**：缓存目录里躺着为 torch 2.9 / CUDA 12.6 / sm80 编译的产物，换 torch 版本或换 GPU 后直接加载会崩溃或静默出错。解法是把 torch 版本、CUDA 版本、C++11 ABI、GPU 架构全部编进**构建目录名**。
3. **难依赖发现**：像 NVSHMEM 这类需要链接 `.a`/`.so` 的库，路径因安装方式而异，必须在运行时探测（CMake/setuptools 路线）。

`LazyCudaExtension`（[src/olmo_core/kernels/cuda_extension_utils.py:259-347](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda_extension_utils.py#L259-L347)）+ `load_cuda_extension`（[L183-L256](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda_extension_utils.py#L183-L256)）就是前两个问题的统一答案；[src/olmo_core/kernels/cuda_build_utils.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda_build_utils.py#L17-L158) 服务第三个。构建正确之后，运行时还有一层小基建：`moe_permute_drop` 把排序工作区按设备缓存复用（[src/olmo_core/kernels/moe_permute_drop.py:46-70](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe_permute_drop.py#L46-L70)），避免每次前向重新分配——「内核之外」的工程同样在为省微秒服务。

最后是本讲的判断力目标：**一个算子何时值得下沉**。清单（按优先级）：

1. 是否在每步训练的关键路径且可测量地慢（profile 显示 launch 风暴或搬运占比高）；
2. 朴素实现是否引入 host-device 同步（`.cpu()` / `.item()` / `.tolist()`）；
3. 是否可以把多个小算子**融合**成一次内核（少一次读写显存往返）；
4. 是否需要 PyTorch 原语没有的能力（显式 `out=` 缓冲、跨进程通信原语）；
5. 是否已经有了可靠的对拍测试（朴素参照先行）。

#### 4.5.2 核心流程

一次 `_EXTENSION.load()` 的完整生命周期：

1. **memo 命中**：已加载直接返回；**失败也缓存**——第一次构建失败后，后续调用立即抛 `RuntimeError("CUDA ... extension is unavailable")` 并把原始异常链上，不会陷入反复重试的循环（[L322-L325](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda_extension_utils.py#L322-L325)）。
2. `dynamic_build_kwargs()`（可选钩子）在**此时**才做文件系统探测——依赖发现留在 load 时，保证 import 安全（[L328-L329](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda_extension_utils.py#L328-L329)）。
3. 进入 `load_cuda_extension`：组装名字 `base_name + ABI 标签 + arch 标签`，例如 `olmo_grouped_mm_out_ext_torch2_10_0_cu12_8_cxxabi1_sm90`；取 `TORCH_EXTENSIONS_DIR` 下的构建目录。
4. 若设置了 force rebuild 环境变量：只有 `get_fs_local_rank() == 0` 的进程擦目录（共享文件系统上恰好擦一次），再 barrier 同步（[L150-L166](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda_extension_utils.py#L150-L166)）。
5. 重试循环（默认最多 8 次）：建目录 → 检查并清理**陈锁**（锁文件不再被任何进程持有时可删，靠扫描 `/proc` 的 fd 判断；探测不可用时退化为按 10 分钟 mtime 判断，[L115-L147](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda_extension_utils.py#L115-L147)）→ 调 `torch.utils.cpp_extension.load`；只有「lock 消失」这类瞬态错误才按 attempt 递增退避重试，其余异常立即抛（[L233-L254](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda_extension_utils.py#L233-L254)）。

CMake 路线（symm-mem / NVSHMEM 扩展）则由 [src/olmo_core/kernels/build_symm_mem_vdev2d_ext.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/build_symm_mem_vdev2d_ext.py#L9-L14) 显式调用：`_find_nvshmem_paths` 从环境变量与 `nvidia/nvshmem` 包目录里找到 `nvshmem.h`、`libnvshmem_device.a`、`libnvshmem_host.so.3`（[cuda_build_utils.py:17-69](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda_build_utils.py#L17-L69)）；`_infer_cmake_cuda_architectures` 按 `CMAKE_CUDA_ARCHITECTURES` > `TORCH_CUDA_ARCH_LIST` > 可见设备 capability 的优先级推断架构，Blackwell（10.x）还按 `OLMO_SYMM_VDEV2D_BLACKWELL_FEATURE_ARCH` 决定是否加 `a` 特性后缀（[L118-L145](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda_build_utils.py#L118-L145)）；`_extension_source_directory` 处理「Gantry 装了 wheel、pytest 却把 checkout 的 `src/` 挂在最前」时必须就地编译 checkout 源码的坑（[L148-L158](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda_build_utils.py#L148-L158)）。

#### 4.5.3 源码精读

构建目录命名的两块拼图（[src/olmo_core/kernels/cuda_extension_utils.py:55-74](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda_extension_utils.py#L55-L74)）：`_cuda_arch_tag` 返回 `sm90` 这类短标签（无 CUDA 时返回 `cpu`），`_torch_extension_abi_tag` 把 torch 版本、CUDA 版本、CXX11 ABI 标志拼成一个标签；名字组装在 [L217-L221](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda_extension_utils.py#L217-L221)：

```python
    ext_name_parts = [base_name, _torch_extension_abi_tag()]
    if with_arch_suffix:
        ext_name_parts.append(_cuda_arch_tag())
    ext_name = "_".join(ext_name_parts)
    build_directory = _get_build_directory(ext_name, verbose=False)
```

`LazyCudaExtension.load` 的失败记忆（[L316-L347](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda_extension_utils.py#L316-L347)）：

```python
        if self._extension is not None:
            return self._extension
        if self._attempted:
            raise RuntimeError(f"CUDA {self.name} extension is unavailable") from self._error
        self._attempted = True
```

「何时下沉」清单的最佳正面案例是 `moe_permute_drop`。朴素做法是「排序 → index_select 搬运 → 按容量 mask 再搬一次」，三次显存往返；它的 docstring（[src/olmo_core/kernels/moe_permute_drop.py:83-99](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe_permute_drop.py#L83-L99)）一句话给出融合后的语义：把路由重排与超容量丢弃**一次内核**做完——`requested_offsets` 与 `keep_offsets` 之间的差值就是被丢的部分。它的消费方是 MoE v2（[src/olmo_core/nn/moe/utils.py:165-223](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/utils.py#L165-L223)），autograd 包装里能看到 `offs` 的「起始偏移」约定：

```python
        requested_offsets = torch.cumsum(requested_i64, dim=0) - requested_i64
        keep_offsets = torch.cumsum(keep_i64, dim=0) - keep_i64
```

反向则委托给 TransformerEngine 的 `tex.moe_permute_bwd`（[L208-L223](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/utils.py#L208-L223)）——一个坦诚的工程信号：有些反向内核自己写不如复用生态（TE 已有 TE 兼容的 `row_id_map` 打包格式）。反面案例则是 4.3 已读过的 `DroplessMoEMLP.gmm` fallback：逐专家循环 + `.cpu().numpy()` 同步，官方警告「substantially slower」（[mlp.py:240-246](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/mlp.py#L240-L246)）。

#### 4.5.4 代码实践

**实践目标**：亲手搞清 JIT 扩展会缓存在哪里、名字怎么来——这决定你排查「扩展构建失败」问题时该删哪个目录、该设哪个环境变量。

**操作步骤**：

1. 无 GPU 也能算出缓存目录名（示例代码）：

```python
from olmo_core.kernels.cuda_extension_utils import _torch_extension_abi_tag, _cuda_arch_tag
print(_torch_extension_abi_tag())   # 例: torch2_10_0_cu12_8_cxxabi1（随环境而异）
print(_cuda_arch_tag())             # 无 GPU 时输出 "cpu"，有 GPU 时如 "sm90"
# 组装规则见 load_cuda_extension：base_name + '_' + abi + '_' + arch
```

2. 对照 [L217-L221](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda_extension_utils.py#L217-L221) 写出 `grouped_mm` 扩展在你机器上的完整名字，然后去 `TORCH_EXTENSIONS_DIR`（默认 `~/.cache/torch_extensions/`）下找它。

3. 有 GPU + 编译工具链的机器上，依次体验构建控制环境变量（示例命令，待本地验证）：

```bash
OLMO_GROUPED_MM_VERBOSE=1 python -c "import torch; \
  from olmo_core.kernels.grouped_mm import grouped_mm; \
  a = torch.randn(8, 512, device='cuda', dtype=torch.bfloat16); \
  b = torch.randn(3, 512, 512, device='cuda', dtype=torch.bfloat16); \
  offs = torch.tensor([3, 5, 8], device='cuda', dtype=torch.int32); \
  print(grouped_mm(a, b, offs=offs).shape)"
OLMO_GROUPED_MM_FORCE_REBUILD=1 <同上命令>   # 观察它清空缓存重建
```

**需要观察的现象**：步骤 2 中目录名与推断一致且内含 `lock` 文件与编译产物；步骤 3 第一次运行打印编译日志（ninja 输出），第二次直接命中缓存无日志，`FORCE_REBUILD` 后日志再次出现。

**预期结果**：你能仅凭环境推断出扩展缓存位置与名字，并能故意让某个扩展重建。步骤 1-2 依赖运行环境（本手册写作环境无法执行 Python），步骤 3 需要 GPU——全部**待本地验证**。

#### 4.5.5 小练习与答案

**练习 1**：为什么构建目录名必须带 ABI 与 arch 标签？

**答案**：扩展二进制只对「同一 torch 版本 + 同一 CUDA 版本 + 同一 C++11 ABI 设置 + 同一 GPU 架构」兼容；标签（[L55-L74](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda_extension_utils.py#L55-L74)）保证换掉其中任何一项时落到**不同的**目录，避免缓存被跨工具链误复用——模块文档（[L1-L8](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda_extension_utils.py#L1-L8)）把这一点列为设计目标。

**练习 2**：force rebuild 为什么用 `get_fs_local_rank() == 0` 守卫，而不是「rank 0」？

**答案**：多节点共享文件系统上，每节点 local rank 0 一起擦会互相破坏；`get_fs_local_rank()` 在共享 FS 下解析为全局 rank 0（只擦一次）、节点本地 FS 下解析为每节点的 local rank 0（每台机器擦自己的缓存一次）——[L156-L159](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda_extension_utils.py#L156-L159) 的注释原文写了「each distinct build cache is wiped exactly once」。

**练习 3**：用「何时下沉」清单评估：把 `torch.sort` + `index_select` + 容量 mask 三步换成 `moe_permute_drop` 值得吗？

**答案**：值得。三条全中：位于 MoE 每层每步的关键路径；朴素方案多出一次完整显存往返；permute 与 drop 可融合为一次内核（[moe_permute_drop.py:83-99](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe_permute_drop.py#L83-L99)）。配套条件（第 5 条）仓库也满足：`src/test/kernels/` 下有对应对拍测试。反向部分则选择了复用 TE——清单之外还要会算「自写 vs 复用生态」的成本账。

## 5. 综合实践

把本讲全部内容串成一个**可以在纯 CPU 上跑通的端到端 mini-MoE 复刻**，然后（有条件时）升级到真实内核对拍。

**任务**：不使用任何 `olmo_core.kernels` 代码，仅凭本讲学到的布局契约，从零实现容量型与 dropless 型两条 MoE 前向，并与逐 token 暴力参照互验；最后回答一个思考题。

1. **搭建**：用 4.2.4 的 `naive_indices_and_bins` / `naive_binned_gather` / `naive_binned_scatter`、4.3.4 的 `moe_expert_mlp` / `brute_force_moe` / `naive_gather` / `naive_scatter`、4.4.4 的 `naive_seg_mm`，把两条路径各自跑通：

```python
# 容量型：binned 布局 + bmm 三连
expert_out = moe_expert_mlp(naive_binned_gather(x, indices, bins, C, K), w1, w2, w3)
out_capacity = naive_binned_scatter(expert_out, indices, expert_weights, bins, K)

# dropless 型：packed 布局 + 按段循环的 grouped GEMM
packed = naive_gather(x, indices, K)
hidden = F.silu(naive_seg_mm(packed, w1, bins)) * naive_seg_mm(packed, w3, bins)
out_dropless = naive_scatter(naive_seg_mm(hidden, w2, bins), indices, expert_weights, K)
```

2. **验证三个性质**（`torch.testing.assert_close` 全通过才算完成）：
   - 容量充足（\( C \ge \max_e m_e \)）时，两条路径输出一致（布局不影响数学）；
   - 容量不足时，容量型输出等于「只累加被保留 \( (t,k) \)」的暴力参照（丢弃语义正确）；
   - dropless 路径与容量充足路径一致（它从不丢弃）。

3. **升级**（有 GPU 时）：把 `naive_*` 逐个替换成 `olmo_core.ops.moe` 的 `binned_gather` / `binned_scatter` / `gather` / `scatter`，张量搬到 CUDA，重跑三个断言——替换顺序一次换一个，哪一步开始失配就能立刻定位是哪个内核契约理解错了。无 GPU 则改为运行 `pytest -v src/test/ops/moe_test.py src/test/kernels/grouped_mm_test.py src/test/nn/moe/moe_test.py` 读官方对拍。

4. **思考题**：把 mini 复刻里的 `naive_binned_scatter`（Python 双重循环）换成向量化写法（一次 `index_add_` 或高级索引），再想象 \( N=16384 \)、\( E=128 \)、\( K=4 \) 的真实规模——为什么 Triton 内核仍然必要？提示：向量化 PyTorch 至少要 3-4 个内核 launch + 临时张量，而 `_binned_copy` 一次 launch 完成，且 autotune 按 \( d \) 选好了块大小。

**预期结果**：三个性质断言全部通过；你获得了一份可运行的「MoE 内核语义说明书」。GPU 部分与 pytest 结果待本地验证。

## 6. 本讲小结

- MoE 前向 = **permute → grouped GEMM → unpermute**：容量型走 binned 布局（\( (E,C,d) \)，`torch.bmm`，超容量丢弃），dropless 型走 packed 布局（\( (N{\cdot}K,d) \)，grouped GEMM，不丢弃）；路由簿记只有 `torch.sort` + `cumsum` 两行（`indices_and_bins`）。
- `kernels/moe.py` 用**一个**参数化 Triton 内核 `_padded_copy`（`A_TO_B` 切方向、`SCALE` 切权重）服务 packed 布局的 gather/scatter，`_binned_copy` 用二维 grid 与 zero-init 实现容量丢弃；wgrad 内核单独存在以高效计算路由权重的逐行点积梯度；autograd 与 AMP 由 `ops/moe.py` 的四个 `autograd.Function` 补齐。
- grouped GEMM 有三个来源：等长 `torch.bmm`、第三方 `grouped_gemm` 包、torch ≥ 2.10 的 `F.grouped_mm`；仓库自研的 `kernels/grouped_mm.py` 在第三个来源上补了 `out=` / `input_grad_out=` 显式缓冲（原地写 + `mark_dirty`，反向先 wgrad 后 dgrad 以安全处理存储别名），供 MoE v2 做显存规划。
- 仓库有四条内核构建路线（Triton JIT / `LazyCudaExtension` / `load_inline` / CMake+NVSHMEM），共同纪律是 **import 安全**：构建基建解决了并发 rank 的锁、跨工具链的缓存隔离（ABI+arch 标签）、失败记忆（不重试循环）。
- **何时下沉**的判断清单：关键路径可测、避免 host 同步、可融合、需要原生没有的能力，并且先有朴素参照对拍——仓库自己的测试（`moe_test.py` 的 NumPy 参照、`grouped_mm_test.py` 的 `F.grouped_mm` 对拍 + `data_ptr` 断言）就是这套纪律的范本。

## 7. 下一步学习建议

- **u10-l9（OLMoDDP 融合训练路径）**：本讲的 `moe_permute_drop`、`grouped_mm`（带缓冲版）、`scaled_grouped_mm`、`moe_unpermute_bwd` 的真正消费者是 MoE v2 融合路径——那篇讲义会把 `nn/moe/v2/` 的 dispatch/compute/grad 三段式与这些内核接起来。
- **u10-l1（低精度训练）**：`kernels/mxfp8_linear.py` 与 `scaled_grouped_mm.py` 是本讲 grouped GEMM 的低精度亲戚（FP8 权重 + 块缩放），读完本讲再读它会非常顺。
- 想拓宽视野，浏览 `kernels/` 目录的其余成员：`moe_chunk_reorder.py`、`nccl_rma_p2p.py`（NCCL 单边通信原语）、`swiglu.py`，并对照 `src/test/kernels/` 下每个内核的测试。
- 上游项目：`kernels/moe.py` 改编自 [megablocks](https://github.com/databricks/megablocks)，`grouped_gemm` 来自 [tgale96/grouped_gemm](https://github.com/tgale96/grouped_gemm)（[mlp.py:244-246](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/mlp.py#L244-L246) 的警告信息里就带着链接）——读原实现能加深对布局契约的理解。
