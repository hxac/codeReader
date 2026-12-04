# 自定义 CUDA 内核：kernels 与 _csrc

## 1. 本讲目标

学完本讲后，你应该能够：

1. 说清 MoE 前向中「permute → grouped GEMM → unpermute」三段式数据搬运要解决什么问题，以及为什么纯 PyTorch 组合算子在这里会成为性能瓶颈。
2. 区分 OLMo-core 的三条内核构建路线：Triton JIT（`kernels/moe.py`、`kernels/swiglu.py`）、`torch.utils.cpp_extension` 惰性 JIT（`LazyCudaExtension`）、以及 CMake/setuptools 预构建（`cuda_build_utils.py` 服务于 symm-mem 扩展）。
3. 读懂 `kernels/moe.py` 中 gather/scatter/binned_gather/binned_scatter 四对 Triton 内核的布局契约（packed 布局 vs binned 布局），以及 wgrad 内核为何单独存在。
4. 解释 grouped GEMM 的两个来源：第三方 `grouped_gemm` 包与 `torch.nn.functional.grouped_mm`，以及 `kernels/grouped_mm.py` 在后者之上补的 `out=` / `input_grad_out=` 缓冲能力。
5. 掌握判断「一个算子何时值得下沉到自定义内核」的工程准则，并会用朴素 PyTorch 参照（naive reference）验证内核正确性。

本讲是 u3-l5（混合专家：路由、专家与负载均衡）的下篇：u3-l5 讲了 MoE **是什么**，本讲打开 `experts(x, weights, indices, counts)` 这个黑盒，讲它**怎么跑得快**。

## 2. 前置知识

本讲默认你已读过 u3-l5，知道 MoE = 路由器 + N 个专家 MLP + 负载均衡损失。以下是还需要补充的概念，都用一句话解释：

- **GEMM**（General Matrix-Matrix Multiplication）：通用矩阵乘，\( C = A \times B \)。GPU 上 GEMM 是被高度优化的"原子操作"，自定义内核的常见目标就是把一串零碎算子融合到 GEMM 前后。
- **grouped GEMM（分组矩阵乘）**：一串形状各异的 GEMM \( C_i = A_i \times B_i \)，希望在**一次** GPU 调用里做完，而不是循环 N 次 launch。MoE 中每个专家分到的 token 数不同，正是典型场景。
- **Triton**：OpenAI 出品的 GPU 内核语言。用 Python 语法写内核，按"块"（block）编程，运行时 JIT 编译成 GPU 机器码；`@triton.autotune` 能对同一内核自动尝试多组 tile/warp 配置选最快的。
- **`torch.utils.cpp_extension`**：PyTorch 官方的 C++/CUDA 扩展机制。把 `.cpp`/`.cu` 源文件在运行时用 `load()` 编译成可 import 的 Python 模块（靠 pybind11 绑定），适合需要精细控制（向量化宽度、shared memory、CUB 库）的场景。
- **threadblock / program**：GPU 内核的执行单位。本讲会看到两类映射：`kernels/moe.py` 的 `_padded_copy` 让**一个 program 搬一行数据**；`_binned_copy` 用**二维 grid（专家 × 槽位）**覆盖定长桶。
- **内存布局与 contiguous**：一个张量的"行"在显存里是否连续存放。MoE 重排的目的就是让"同一专家要处理的 token"在内存中连续，这样后面的 GEMM 才能一次成型。
- **朴素参照（naive reference）**：用最直白的循环/小算子写的正确实现。工程惯例是：内核只负责快，朴素参照负责"什么是对的"，两者逐位对照（本讲的实践正是复刻仓库里 `src/test/ops/moe_test.py` 的做法）。
- **JIT（Just-In-Time）编译**：首次调用时才编译，之后命中磁盘缓存。与 AOT（ahead-of-time，提前编译）相对。

一个贯穿本讲的形状记号约定：设展平后的 token 数为 \( N \)、隐藏维 \( d \)、专家数 \( E \)、top-k 为 \( K \)、每个专家的容量 \( C \)（capacity）。路由器输出三个张量：

- `expert_weights`：\( (N, K) \)，每个 token 分给每个所选专家的权重；
- `expert_indices`：\( (N, K) \)，每个 token 选中的专家编号；
- `batch_size_per_expert`：\( (E,) \)，每个专家分到的 token 数。

## 3. 本讲源码地图

| 文件 | 角色 |
| --- | --- |
| [src/olmo_core/kernels/__init__.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/__init__.py) | kernels 包门面，只再导出惰性构建的 CUDA 扩展封装，import 安全 |
| [src/olmo_core/kernels/moe.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py) | **本讲主角**：permute/unpermute 的 Triton 内核族（改编自 MegaBlocks） |
| [src/olmo_core/kernels/grouped_mm.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/grouped_mm.py) | grouped GEMM 封装：`F.grouped_mm` + 自定义 `out=`/`input_grad_out=` 缓冲扩展 |
| [src/olmo_core/kernels/cuda_build_utils.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda_build_utils.py) | CMake 系构建的辅助：NVSHMEM 发现、CUDA 架构推断 |
| [src/olmo_core/kernels/cuda_extension_utils.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda_extension_utils.py) | `LazyCudaExtension` / `load_cuda_extension`：惰性 JIT 构建基础设施 |
| [src/olmo_core/kernels/cuda/](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda) | C++/CUDA 源文件（`.cpp` 绑定层 + `.cu` 内核），JIT 编译的输入 |
| [src/olmo_core/kernels/moe_permute_drop.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe_permute_drop.py) 与 [moe_unpermute_bwd.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe_unpermute_bwd.py) | MoE v2 路径的 cpp_extension 内核：融合"置换+丢弃"、unpermute 反向 |
| [src/olmo_core/kernels/swiglu.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/swiglu.py) | 融合 SwiGLU 的 Triton 内核，带 CPU 回退（观察"双路线+回退"设计的好样本） |
| [src/olmo_core/ops/moe.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/ops/moe.py) | autograd `Function` 封装层：把 Triton 内核接进反向图 |
| [src/olmo_core/nn/moe/moe.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/moe.py) | 模型层 `MoE`/`DroplessMoE`（u3-l5 已讲，本讲看它怎么调用 experts） |
| [src/olmo_core/nn/moe/parallel_mlp.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/parallel_mlp.py) | 调用链中枢：路由簿记（sort/cumsum）+ permute/compute/unpermute 编排 |
| [src/olmo_core/nn/moe/mlp.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/mlp.py) | 专家 MLP：容量型用 `torch.bmm`，dropless 型用 grouped GEMM |
| [src/olmo_core/nn/_csrc/share_storage.cpp](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/_csrc/share_storage.cpp) | 全库最小的 C++ 扩展样板（storage 重绑定），29 行 |
| [src/test/ops/moe_test.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/ops/moe_test.py) | `binned_gather`/`binned_scatter` vs numpy 朴素参照的对照测试（本讲实践的范本） |
| [src/test/kernels/grouped_mm_test.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/kernels/grouped_mm_test.py) | grouped_mm 封装 vs `F.grouped_mm` 的前向/反向/缓冲一致性测试 |
| [src/test/kernels/cuda_extension_utils_test.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/kernels/cuda_extension_utils_test.py) | 构建基础设施的 CPU 可跑单元测试 |

**命名辨析**：仓库里有三个"moe"模块，容易混淆——

- `olmo_core.kernels.moe`：**内核层**（Triton），只管搬数据；
- `olmo_core.ops.moe`：**算子封装层**（autograd `Function`），把内核接进反向传播；
- `olmo_core.nn.moe.moe`：**模型层**（`nn.Module`），u3-l5 的主角。

数据自上而下流过这三层。另外注意 `src/olmo_core/kernels/cuda/` 是 JIT 编译的源文件目录，与标题里的 `nn/_csrc/` 是两个不同的扩展存放处，后者只有一个小文件。

## 4. 核心概念与源码讲解

### 4.1 kernels 包地图：三条构建路线与 import 安全

#### 4.1.1 概念说明

`kernels/` 是 OLMo-core 的"低veau 低层"弹药库：Python 侧封装 + 旁边的 C++/CUDA 源文件。它要解决两件事：

1. **让热点算子跑得快**：把多个小算子融合成一个内核、减少 kernel launch 次数、让 GEMM 吃到连续内存。
2. **让库在任何环境都能 import**：CI 里没有 GPU、甚至没有编译器，`import olmo_core` 也不许炸。所以所有重活都必须**惰性**——导入时零成本，首次调用时才构建。

本讲涉及三条构建路线，先给一张对比表：

| 路线 | 代表文件 | 编译方式 | 适用场景 |
| --- | --- | --- | --- |
| Triton JIT | `kernels/moe.py`、`kernels/swiglu.py` | Python 源码在首次调用时由 Triton 编译 | 内存搬运、融合 elementwise；开发迭代最快 |
| cpp_extension 惰性 JIT | `kernels/grouped_mm.py`、`moe_permute_drop.py`、`nn/_csrc/share_storage.cpp` | `torch.utils.cpp_extension.load()` 运行时编译 `.cpp`/`.cu` | 需要精细控制、CUB/TE 语义对齐、out 缓冲 |
| CMake/setuptools 预构建 | `build_symm_mem_vdev2d_ext.py` + `cuda_build_utils.py` | 显式跑构建脚本，链接 NVSHMEM 设备库 | 依赖外部库（NVSHMEM）和 device link 的复杂扩展 |

#### 4.1.2 核心流程

import 安全的设计分两级：

- **第一级：包门面只挂"惰性封装"**。`kernels/__init__.py` 只导入 `grouped_mm`、`mxfp8_*` 等用 `LazyCudaExtension` 包装的模块——这些模块顶层只创建一个"描述符对象"，不触发任何编译。
- **第二级：重模块由消费者防御性导入**。`kernels/moe.py` 顶层裸 `import triton`（没有 try/except），如果环境里没有 triton 就会 import 失败；它的唯一消费者 `ops/moe.py` 用 `try/except (ImportError, RuntimeError)` 兜住，失败时置 `kernels = None`。

Triton 从哪来？它不是 OLMo-core 的直接依赖，而是 **PyTorch 捆绑**的：`pyproject.toml` 的注释明确记录了各 torch 版本自带的 triton 版本。所以 CUDA 环境一般天然可用，纯 CPU 环境则可能缺失——这正是 `ops/moe.py` 要防御的原因。

#### 4.1.3 源码精读

- [src/olmo_core/kernels/__init__.py:L1-L7](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/__init__.py#L1-L7)：包 docstring 直接写明设计承诺——"封装对 CPU 是 import 安全的：CUDA/C++ 扩展在首次使用时才惰性构建，导入本包不需要 GPU 或编译器"。
- [src/olmo_core/kernels/__init__.py:L9-L23](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/__init__.py#L9-L23)：门面导入清单。注意 `grouped_mm`、`mxfp8_*` 都在，而 Triton 系的 `moe`、`swiglu` **不在**门面里——它们由 `ops/moe.py`、`nn/moe/v2/` 按需导入。
- [src/olmo_core/kernels/moe.py:L1-L7](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L1-L7)：文件头注明改编自 Databricks 的 MegaBlocks；`import triton` 是裸导入，无保护。
- [src/olmo_core/ops/moe.py:L6-L9](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/ops/moe.py#L6-L9)：防御性导入，`from olmo_core.kernels import moe as kernels` 试图导入子模块，失败则 `kernels = None`，后面的 autograd `Function` 在用到时 `assert kernels is not None` 给出明确报错。
- [pyproject.toml:L15-L29](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/pyproject.toml#L15-L29)：核心依赖列表只有 13 个包，**没有 triton、没有 CUDA 编译器要求**——"核心轻、重活可选"的依赖哲学在内核层同样成立。
- [pyproject.toml:L75-L80](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/pyproject.toml#L75-L80)：注释记录各 torch 版本捆绑的 triton 版本（torch 2.13 捆绑 triton 3.7.1 等）。

#### 4.1.4 代码实践

**实践目标**：验证 kernels 包的 import 安全承诺，并亲手确认防御性导入的行为。

操作步骤（纯 CPU 环境即可）：

1. 在装好 OLMo-core（开发安装 `pip install -e '.[all]'` 或仅核心依赖）的环境里运行：

```bash
# 示例命令（未在本讲环境运行过，待本地验证）
python -c "import olmo_core.kernels; print(olmo_core.kernels.__all__)"
python -c "from olmo_core.ops import moe; print(moe.kernels)"
```

2. 第二条命令在你的环境会打印两种结果之一：一个模块对象（环境里有 triton），或 `None`（没有 triton，防御性导入生效）。
3. 对照 [kernels/__init__.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/__init__.py) 的导入清单，检查 `__all__` 里是否如课程所说没有 `moe`（Triton 系）。
4. 跑一次 CPU 可跑的构建基础设施测试：

```bash
# 示例命令（待本地验证）
pytest -v src/test/kernels/cuda_extension_utils_test.py
```

**需要观察的现象**：第 1 步两条命令都不报错——即使这台机器没有 GPU、没有 nvcc；第 4 步测试全绿（这些测试专门设计为不触碰 CUDA）。

**预期结果**：你获得了"导入 OLMo-core 永远安全，重活一律惰性"的直接证据。若 `moe.kernels` 为 `None`，说明 Triton 不可用，后续 4.2 的内核实验需要先安装带 CUDA 的 PyTorch。

#### 4.1.5 小练习与答案

**练习 1**：`kernels/__init__.py` 为什么不把 `moe`（Triton 模块）放进门面导入？

**答案**：门面导入在 `import olmo_core.kernels` 时同步执行。`kernels/moe.py` 顶层裸 `import triton`，放进门面会让所有没有 triton 的环境连 `import olmo_core` 都失败。把它留给消费者 `ops/moe.py` 防御性导入，代价被隔离在真正需要 MoE 内核的路径上。

**练习 2**：`ops/moe.py` 的兜底把 `kernels` 置为 `None`，后续 `GatherOp.forward` 里的 `assert kernels is not None` 会在什么时候触发？

**答案**：只有在真正调用 `gather()` 等 MoE 算子时才触发——即"导入便宜、使用才检查"。这保证了 `import olmo_core.nn`（其内部间接 import ops）在无 triton 环境依然成功，错误被推迟到 MoE 前向那一刻，且信息明确。

**练习 3**：Triton 属于哪种构建产物？为什么 OLMo-core 选它来实现 gather/scatter 而不是手写 CUDA？

**答案**：Triton 是运行时 JIT。gather/scatter 本质是"带索引的内存搬运 + 少量乘法"，没有复杂数学库需求，Triton 的块编程 + autotune 足够且开发/调试远快于 CUDA C++；需要 CUB 排序、精细 workspace 或与 TransformerEngine 内核语义对齐时（如 4.5 的 `moe_permute_drop`）才值得上 cpp_extension。

### 4.2 permute/unpermute：kernels/moe.py 的 Triton 搬运内核

#### 4.2.1 概念说明

专家计算要求"同一专家的 token 在内存中连续"，但路由器给的是每 token 的专家编号。所以 MoE 前向必须做一次**置换（permute）**：把 token 按 expert 分桶搬进连续内存；算完再**逆置换（unpermute）**搬回去、按路由权重加权合并。`kernels/moe.py` 提供两套布局的搬运内核：

- **binned（定长桶）布局**，配合容量型 `MoE`：输出形状 \( (E, C, d) \)——每个专家一个固定容量 \( C \) 的"桶"，分不满的槽位补零，超容量 token 被丢弃（drop）。因为桶定长，专家计算可以用普通的 `torch.bmm`。
- **packed（变长紧排）布局**，配合 `DroplessMoE`：输出形状 \( (N \times K, d) \)——每个 token 被复制 \( K \) 份（top-k 各一份），按专家排序后**紧排**，不 padding 不丢弃。因为每段长度可变，专家计算必须用 grouped GEMM。

为什么不用 `index_select` + `scatter_add` 凑合？三个原因：朴素组合会为每步 launch 一个内核（几十次 launch）；变长桶带来的动态形状让内存池失效；反向的加权归约用原子加会产生非确定性且慢（内核注释直言 "Using atomics is slow, so we do the reduce step in a second kernel"）。Triton 内核把"查前缀和定位 → 拷贝/加权 → 补零"融进单个 launch。

#### 4.2.2 核心流程

四个内核共享同一套"前缀和索引"协议。调用方先用 `torch.sort` + `torch.cumsum` 准备三个整数向量：

- `bin_ids`：每个槽位属于哪个专家（排序后的专家编号）；
- `indices`：排序后每个槽位在**展平的 (N·K) 数组**里的原始下标——注意 packed 路径下内核用 `indices[i] // top_k` 反推源 token 行；
- `bins`：每个专家的结束边界（`batch_size_per_expert` 的前缀和），即第 \( e \) 个专家占据 `[bins[e-1], bins[e])` 区间。

`_padded_copy`（packed 路径，一个 program 搬一行）：

```
program_id(0) = i                       # 处理第 i 个槽位
bin_idx   ← bin_ids[i]                  # 我属于哪个桶
offset_in_bin ← i - bins[bin_idx-1]      # 减前缀和得到桶内偏移
index_b   ← padded_bins[bin_idx-1] + offset_in_bin   # 目标行
若 A_TO_B：源行 = indices[i] // K（复制），目标行 = index_b
否则     ：源行 = index_b，目标行 = indices[i]（回原位，稍后 sum 归约）
按 BLOCK_X 分块把整行 d 个元素拷完；SCALE 开启时乘上路由权重
```

`_binned_copy`（binned 路径，二维 grid `(E, C)`）：

```
expert_idx, entry_idx ← program_id(0), program_id(1)
num_tokens ← bins[expert_idx] - bins[expert_idx-1]
若 entry_idx ≥ num_tokens：直接 return   # 这个槽位没有真 token
index_a ← indices[start + entry_idx]
其余与 _padded_copy 相同，只是输出行号 = expert_idx * C + entry_idx
```

wgrad 内核（`*_copy_wgrad`）解决另一个问题：反向传播时要对路由**权重**求梯度，数学上是每行一个内积：

\[ \text{wgrad}[i] = \sum_{j=1}^{d} x_{\text{expert}}[i,j] \cdot \text{grad}_{\text{out}}[\text{token}(i), j] \]

每个 program 累加一行内积（FP32 累加器），一次 `tl.sum` 归约后写出一个标量，输出形状 \( (N \times K,) \)。

#### 4.2.3 源码精读

- [src/olmo_core/kernels/moe.py:L31-L40](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L31-L40)：`@triton.autotune` 配置清单：5 组 `BLOCK_X`×`num_warps`，以 `NUM_COLUMNS`（隐藏维）为缓存 key——不同宽度各自调参、同一宽度只调一次。
- [src/olmo_core/kernels/moe.py:L56-L99](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L56-L99)：`_padded_copy` 主体。L66-L73 用前缀和算桶内偏移与目标行号；L81 `offset = index_a // TOP_K if A_TO_B else index_a` 是"去程复制、回程归位"的双向技巧；L90-L91 用 `A_TO_B` 常量交换输入输出指针——**同一个内核服务 gather 和 scatter 两个方向**。
- [src/olmo_core/kernels/moe.py:L104-L140](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L104-L140)：`gather`——packed 置换入口，输出 \( (N \cdot K, d) \)，去程不做加权（`weights=None`）。
- [src/olmo_core/kernels/moe.py:L143-L181](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L143-L181)：`padded_scatter`——逆置换。L165 先把输出开成 \( (N, K, d) \)，让 \( K \) 份回写**各落各位**（避免原子加），L181 `out.sum(dim=1)` 再把 top-k 加权贡献合并成 \( (N, d) \)。
- [src/olmo_core/kernels/moe.py:L184-L192](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L184-L192)：`scatter` = `padded_scatter` 传 `padded_bins=bins` 的无 padding 特化，dropless 主路径用的就是它。
- [src/olmo_core/kernels/moe.py:L344-L345](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L344-L345)：`_binned_copy` 的提前返回——`entry_idx >= num_tokens` 的槽位直接退出，配合 L397 / L432 的 `torch.zeros` 输出实现"空槽补零"。
- [src/olmo_core/kernels/moe.py:L379-L411](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L379-L411)：`binned_gather`——容量型置换入口，输出 \( (E, C, d) \)。
- [src/olmo_core/kernels/moe.py:L414-L447](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L414-L447)：`binned_scatter`——从 \( (E, C, d) \) 搬回 \( (N, d) \)；超出容量的 token 在去程就没进来，所以输出天然"丢弃"了溢出 token。
- [src/olmo_core/kernels/moe.py:L461-L510](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L461-L510)：`_binned_copy_wgrad`——L499-L509 每行 FP32 累加内积、`tl.sum` 归约写单个标量，即路由权重的梯度。
- [src/olmo_core/kernels/moe.py:L513-L537](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L513-L537)：`binned_scatter_wgrad`——把 \( (E, C, d) \) 的专家输出与 \( (N, d) \) 的上游梯度做逐行内积，产出 \( (N \cdot K,) \)。

#### 4.2.4 代码实践

**实践目标**：用小规模张量验证 `kernels/moe.py` 的工具函数与朴素 PyTorch 实现输出一致——这正是仓库测试 `src/test/ops/moe_test.py` 的做法，我们复刻它。

**第一部分（纯 CPU 可跑）：路由簿记**。`indices_and_bins` 是纯 PyTorch，先在 CPU 上把索引协议吃透：

```python
# 示例代码：路由簿记（纯 PyTorch，CPU 可跑）
import torch

N, E, K = 4, 2, 2
expert_indices = torch.randint(0, E, (N, K))            # (N, K) 每个token的top-k专家
batch_size_per_expert = torch.bincount(
    expert_indices.flatten(), minlength=E
)                                                       # (E,) 每个专家的token数

flat = expert_indices.flatten()                         # (N*K,)
bin_ids, indices = torch.sort(flat)                      # 排序：bin_ids=专家号, indices=原下标
bins = torch.cumsum(batch_size_per_expert, 0)           # (E,) 前缀和边界

print("expert_indices =", expert_indices)
print("bin_ids =", bin_ids)        # 每个槽位属于哪个专家（有序）
print("indices =", indices)        # 每个槽位来自展平数组的哪个位置
print("bins    =", bins)            # 各专家的结束边界
```

对照 [src/olmo_core/nn/moe/parallel_mlp.py:L102-L125](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/parallel_mlp.py#L102-L125)（`indices_and_bins`，L118 `torch.sort`、L122-L123 `cumsum`），确认你打印的三个张量与模型层产出的语义一致。

**第二部分（需 GPU + Triton，待本地验证）：内核 vs 朴素参照**。仿照 [src/test/ops/moe_test.py:L41-L76](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/ops/moe_test.py#L41-L76) 的 `test_binned_gather`：

```python
# 示例代码：binned_gather 内核 vs 朴素参照（需 GPU，待本地验证）
import numpy as np
import torch
from olmo_core.ops import moe as ops

sl, hs, ne, top_k = 4, 2, 2, 2
ec = (sl * top_k) // ne                      # 容量因子 = 1

torch.manual_seed(0)
x = torch.randn((sl, hs)).cuda().half()
top_expert = torch.randint(0, ne, (sl * top_k,)).cuda().int()
_, indices = torch.sort(top_expert)
indices = indices.int()
bins = torch.cumsum(torch.histc(top_expert, ne, min=0, max=ne - 1), 0).int()

# 朴素参照（改编自 src/test/ops/moe_test.py，逐桶填充）
def naive_binned_gather(x, indices, bins, ec, top_k):
    x_np, indices_np, bins_np = x.cpu().numpy(), indices.cpu().numpy(), bins.cpu().numpy()
    out = np.zeros((ne, ec, hs))
    start = 0
    for i in range(ne):
        end = bins_np[i]
        for j in range(min(ec, end - start)):
            out[i, j, :] = x_np[indices_np[start + j] // top_k, :]
        start = end
    return torch.from_numpy(out).cuda().half()

out = ops.binned_gather(x, indices, bins, ec, top_k)
expected = naive_binned_gather(x, indices, bins, ec, top_k)
assert torch.all(torch.eq(out, expected))     # 逐位相等
print("binned_gather 与朴素参照一致 ✓")
```

**需要观察的现象**：`out` 形状为 `(2, 4, 2)`（`(E, C, d)`）；若某专家分到的 token 少于 `ec`，它桶的尾部行全为 0（提前返回 + `torch.zeros` 的效果）。

**第三部分（需 GPU，待本地验证）**：往返一致性——`top_k=1`、容量充足时，`binned_scatter(binned_gather(x))` 应精确还原 `x`：

```python
# 示例代码：round-trip 验证（续上，待本地验证）
back = ops.binned_scatter(out, indices, None, bins, top_k=1)  # top_k=1 需重新构造单份路由
# 更简单的做法：直接用第一部分的 K=1 数据重建
# 预期：back == x 逐位相等（无丢弃、无加权）
```

若无法确定运行结果（比如你手上只有 CPU），明确写：**待本地验证**；朴素参照本身就是 CPU 可跑的事实来源，可先在 CPU 上运行 `naive_binned_gather` 理解布局，到 GPU 环境再换真内核对照。

**预期结果**：内核与朴素参照逐位相等（gather 是纯拷贝、无浮点运算）；`test_binned_scatter` 的对照因为原子/归约顺序只能用 `rtol=5e-3` 的近似相等（见 [src/test/ops/moe_test.py:L151-L160](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/ops/moe_test.py#L151-L160) 的注释）。

#### 4.2.5 小练习与答案

**练习 1**：`_padded_copy` 里 `A_TO_B` 是 `tl.constexpr`（编译期常量）而不是运行时参数，为什么？

**答案**：`constexpr` 在编译期分支，两个方向生成两份特化代码，GPU 上没有"运行时 if 交换指针"的开销；同时让 `if`/`else` 两侧的类型检查在编译期完成。这是 Triton 的常规手法：把**方向、规模这类一次确定**的量做成 constexpr，把随数据变化的量（指针、indices）留作运行时参数。

**练习 2**：dropless 的 `padded_scatter` 为什么先写到 \( (N, K, d) \) 再 `sum(dim=1)`，而不是直接原子加到 \( (N, d) \)？

**答案**：见 [src/olmo_core/kernels/moe.py:L77-L80](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe.py#L77-L80) 的注释：原子加慢且结果顺序不确定；写成 \( (N,K,d) \) 让每份贡献各落各位（无竞争），随后用一个独立的确定性归约（`sum`）合并——"避免 atomics，把归约放到第二个内核"是这组内核的明确设计决策。

**练习 3**：容量型 MoE 中一个 token 被丢弃（drop）发生在哪一步？为什么说"输出天然丢弃了溢出 token"？

**答案**：发生在 `binned_gather`：桶容量 \( C \) 固定，`entry_idx >= num_tokens` 的真实溢出 token 根本没有槽位可进（测试朴素参照里 `min(ec, end-start)` 就是容量截断）。`binned_scatter` 只会搬运桶里存在的行，溢出 token 在输出里保持零，无需显式的 drop 掩码。

### 4.3 grouped GEMM：让变长专家计算一次成型

#### 4.3.1 概念说明

置换之后，专家计算是对 \( E \) 组"不同行数"的矩阵乘。两条路线对应两种布局：

- **binned 布局 + `torch.bmm`**（`MoEMLP`）：桶定长 \( C \)，直接把 \( (E, C, d) \) 与 \( (E, d, h) \) 的批量矩阵乘交给 `torch.bmm`——但代价是 padding 行也在做无用的乘法，且溢出 token 被丢弃。
- **packed 布局 + grouped GEMM**（`DroplessMoEMLP`）：不 padding、不丢弃，需要按 `batch_size_per_expert` 把 \( (N \cdot K, d) \) 的行切成 \( E \) 段，每段与对应专家权重做 GEMM。grouped GEMM 把这 \( E \) 次乘法合成**一次** GPU 调用。

grouped GEMM 有两个实现来源：

1. 第三方包 [`grouped_gemm`](https://github.com/tgale96/grouped_gemm)（MegaBlocks 作者的作品），`DroplessMoEMLP.gmm` 优先用它——但它**只接受 BF16**；
2. PyTorch 自带的 `torch.nn.functional.grouped_mm`（torch ≥ 2.10），OLMo-core 在 [kernels/grouped_mm.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/grouped_mm.py) 上做了增强封装：支持 `out=`（前向原地写缓冲）与 `input_grad_out=`（反向把输入梯度写进指定缓冲）。

为什么需要缓冲？训练框架（尤其融合优化器路径）会维护**稳定内存池**：每次前向/反向都新分配 tensor 会让内存池碎片化。把输出写进调用方预先分配的缓冲，是 MoE v2 融合路径（u10-l9）的硬需求。注意这个封装的 `out=` 能力靠一个自研 CUDA 扩展 `olmo_grouped_mm_out_ext` 实现（PyTorch 的 `F.grouped_mm` 没有 out 参数），不传缓冲时则原样落到 `F.grouped_mm`。

#### 4.3.2 核心流程

`DroplessMoEMLP.forward` 三次 GEMM 完成 SwiGLU：

\[ y = \big(\text{silu}(x W_1^\top) \odot (x W_3^\top)\big) W_2 \]

其中每次 GEMM 都按 `batch_size_per_expert` 分组。`gmm` 方法的降级路径是一个朴素循环（也是本讲的朴素参照）。`kernels/grouped_mm.py` 的封装则围绕 `torch.autograd.Function`：

```
forward(mat_a, mat_b, offs, bias, out_dtype, out, input_grad_out):
    若 out 给出：校验形状/dtype/设备 → 调 CUDA 扩展原地写 out → mark_dirty(out)
    否则：直接 F.grouped_mm(...)
    记录 mat_a/mat_b（按需）、offs、各自的列主序标记、input_grad_out
backward(grad_out):
    先算 wgrad：grad_mat_b —— mat2 的反向（列主序时转置一回来）
    再算 dgrad：grad_mat_a —— 可写进 input_grad_out 缓冲
    顺序不能反：input_grad_out 可能与 mat_a 的存储别名（L199 注释），
    先做 wgrad 保存的 mat_a 才不会被覆盖
```

列主序（`_is_col_major_last2`：`strides[-2] == 1`）之所以要记录，是因为 grouped GEMM 的最快路径要求激活按特定布局存放，反向转置回去比让内核支持任意布局更划算。

#### 4.3.3 源码精读

- [src/olmo_core/nn/moe/mlp.py:L19-L24](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/mlp.py#L19-L24)：`grouped_gemm` 的 try/except 导入，`gmm = grouped_gemm.ops.gmm`——可选依赖挂载的又一例（u1-l1 讲过的模式）。
- [src/olmo_core/nn/moe/mlp.py:L240-L246](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/mlp.py#L240-L246)：`DroplessMoEMLP.__init__` 里 `gmm` 缺失时发出警告 "the MoE will be substantially slower"——官方对 grouped GEMM 价值的直白背书。
- [src/olmo_core/nn/moe/mlp.py:L256-L270](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/mlp.py#L256-L270)：`gmm` 方法。L260-L262 真内核路径（cast 到 BF16）；**L263-L270 的朴素循环就是我们的朴素参照**：按 `batch_sizes` 切行、逐专家 `x @ rhs`、拼接。
- [src/olmo_core/nn/moe/mlp.py:L272-L292](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/mlp.py#L272-L292)：`DroplessMoEMLP.forward` 的三次 `gmm` 调用（L289-L292），`trans_b=True` 对应权重按 \( (h, d) \) 存放。
- [src/olmo_core/nn/moe/mlp.py:L176-L195](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/mlp.py#L176-L195)：容量型 `MoEMLP.forward`——整段就是 `torch.bmm` 组合的 SwiGLU，binned 布局"定长"的红利。
- [src/olmo_core/kernels/grouped_mm.py:L10-L20](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/grouped_mm.py#L10-L20)：`LazyCudaExtension` 描述符——源文件 `grouped_mm_out.cpp`、verbose/强制重建的环境变量开关。注意这里**只创建对象**，编译发生在首次 `.load()`。
- [src/olmo_core/kernels/grouped_mm.py:L27-L37](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/grouped_mm.py#L27-L37)：`_grouped_mm_out_cuda`，`@torch.compiler.disable` 标记让它对 `torch.compile` 透明（自定义 op 不参与图跟踪），内部调扩展的 `grouped_mm_out_cuda`。
- [src/olmo_core/kernels/grouped_mm.py:L40-L61](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/grouped_mm.py#L40-L61)：`_expected_grouped_mm_output_shape`——按 2D/3D 组合推导输出形状，`offs` 在混合维度时必填。这是缓冲校验的"契约文档"。
- [src/olmo_core/kernels/grouped_mm.py:L110-L115](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/grouped_mm.py#L110-L115)：`_is_col_major_last2`——通过 stride 判定列主序，反向据此决定是否转置。
- [src/olmo_core/kernels/grouped_mm.py:L150-L179](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/grouped_mm.py#L150-L179)：`_GroupedMMWithBuffersFunction.forward`。L162-L168：给了 `out` 就校验（`_check_out_buffer`）并原地写、`mark_dirty` 告知 autograd 该张量被污染；L173-L177 按是否需要对应梯度决定保存哪个输入、记录列主序标记。
- [src/olmo_core/kernels/grouped_mm.py:L181-L215](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/grouped_mm.py#L181-L215)：`backward`。L198-L196 区块先算 wgrad；L199 注释点明关键顺序约束——"input_grad_out 可能与 mat_a 存储别名，必须先算 wgrad"；L210-L213 校验 dgrad 确实写进了调用方的缓冲。
- [src/olmo_core/kernels/grouped_mm.py:L218-L246](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/grouped_mm.py#L218-L246)：公开入口 `grouped_mm`。docstring 写明它等价于 `F.grouped_mm` 外加两个缓冲；L235-L237：使用显式缓冲要求 CUDA 张量。

#### 4.3.4 代码实践

**实践目标**：验证 grouped GEMM 的三种实现（朴素循环 / `grouped_gemm` 包 / `F.grouped_mm` 封装）彼此一致。

**第一部分（纯 CPU 可跑）：朴素参照即事实来源**。[src/test/kernels/grouped_mm_test.py:L8-L17](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/kernels/grouped_mm_test.py#L8-L17) 给了标准输入构造法（`group_sizes=[3,2,3]` + `offs=cumsum`），我们用 CPU 复刻它并跑朴素循环：

```python
# 示例代码：grouped GEMM 朴素参照（纯 CPU 可跑）
import torch

torch.manual_seed(41)
group_sizes = torch.tensor([3, 2, 3], dtype=torch.int32)
offs = torch.cumsum(group_sizes, dim=0, dtype=torch.int32)      # [3, 5, 8]
a = torch.randn(int(offs[-1].item()), 512)                      # (8, 512) 行分 3 组
b = torch.randn(group_sizes.numel(), 512, 512)                  # 3 组权重

# 朴素 grouped GEMM：与 mlp.py L263-L270 的降级路径同构
out = []
start = 0
for i, size in enumerate(group_sizes.tolist()):
    out.append(a[start : start + size, :] @ b[i, :, :])
    start += size
out = torch.cat(out)
print(out.shape)   # torch.Size([8, 512])
```

**第二部分（需 GPU + torch≥2.10，待本地验证）**：把朴素参照换成库实现并对照。跑仓库现成测试即可（无 GPU 时自动跳过，`requires_torch_grouped_mm` 标记见 [src/olmo_core/testing/utils.py:L209-L222](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/testing/utils.py#L209-L222)）：

```bash
# 示例命令（需 GPU，无 GPU 时自动 skip；待本地验证）
pytest -v src/test/kernels/grouped_mm_test.py
```

再亲手做缓冲实验（对应 [src/test/kernels/grouped_mm_test.py:L31-L41](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/kernels/grouped_mm_test.py#L31-L41)）：

```python
# 示例代码：out 缓冲验证（需 GPU，待本地验证）
import torch
import torch.nn.functional as F
from olmo_core.kernels.grouped_mm import grouped_mm

group_sizes = torch.tensor([3, 2, 3], device="cuda", dtype=torch.int32)
offs = torch.cumsum(group_sizes, dim=0, dtype=torch.int32)
a = torch.randn(int(offs[-1].item()), 512, device="cuda")
b = torch.randn(3, 512, 512, device="cuda")

out_buffer = torch.empty((a.shape[0], b.shape[-1]), device="cuda")
out = grouped_mm(a, b, offs=offs, out=out_buffer)
ref = F.grouped_mm(a, b, offs=offs)
# 预期：out 与 out_buffer 共享同一存储，且 out ≈ ref
assert out.untyped_storage().data_ptr() == out_buffer.untyped_storage().data_ptr()
torch.testing.assert_close(out, ref)
```

**需要观察的现象**：`out` 的 `data_ptr` 与 `out_buffer` 相同（原地写生效）；数值与 `F.grouped_mm` 完全一致。

**预期结果**：第一部分打印 `torch.Size([8, 512])`——你已经在 CPU 上亲手做了一次 grouped GEMM；第二部分在 GPU 上验证三处一致性（无缓冲前向、`out=` 前向、`input_grad_out=` 反向，见 [src/test/kernels/grouped_mm_test.py:L44-L63](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/kernels/grouped_mm_test.py#L44-L63)）。

#### 4.3.5 小练习与答案

**练习 1**：为什么 `DroplessMoEMLP` 不像 `MoEMLP` 那样用 `torch.bmm`？

**答案**：dropless 布局是变长紧排（`gather` 不 padding），各组行数由 `batch_size_per_expert` 动态决定，`bmm` 要求批量内所有矩阵同形，无法直接用；若为了 bmm 而 padding，就回到了"容量丢弃"语义。grouped GEMM 是唯一能对变长分组一次成乘的原语。

**练习 2**：`kernels/grouped_mm.py` 的 `backward` 里 wgrad 一定要在 dgrad **之前**算，注释说是因为 "input_grad_out can alias mat_a storage"。请解释"别名"（alias）指什么、会出什么错。

**答案**：调用方（MoE v2 融合路径）为了省显存，让反向梯度缓冲 `input_grad_out` 与前向输入 `mat_a` 指向**同一块存储**。若先算 dgrad（写 input_grad_out），mat_a 的内容就被覆盖，随后用 mat_a 算 wgrad 会拿到错误数据。先 wgrad 后 dgrad 的顺序保证了读取发生在覆盖之前——这正是 [src/olmo_core/kernels/grouped_mm.py:L199](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/grouped_mm.py#L199) 注释的含义。

**练习 3**：`DroplessMoEMLP.gmm` 里 `self._gmm(x.to(torch.bfloat16), ...)` 强制转 BF16。结合 [src/olmo_core/nn/moe/moe.py:L339-L341](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/moe.py#L339-L341) 的注释，说明模型层做了什么补救。

**答案**：第三方 `grouped_gemm` 包只支持 BF16，所以专家输出总是 BF16，无论参数/输入原本是什么 dtype。模型层 `restore_routed_output` 在 latent MoE 的 up 投影前把 routed 输出 cast 回配置的投影 dtype（注释原文"grouped-gemm experts return BF16 regardless of their parameter/input dtype"），避免后续 dense 投影意外被降精度。

### 4.4 从模型到内核：一条完整调用链

#### 4.4.1 概念说明

现在把三层串起来。u3-l5 讲过 `MoEBase.forward`：路由器产出 `(expert_weights, expert_indices, batch_size_per_expert, aux_loss)`，然后 `out = self.experts(routed_x, expert_weights, expert_indices, batch_size_per_expert)`。本讲要打开 `experts`（`ParallelMLP`/`ParallelDroplessMLP`）这个黑盒，并顺带认识 MoE v2 的另一条内核路线（TE 风格的 `moe_permute_drop`，它服务 u10-l9 的融合路径，本讲只做导览）。

反向传播的配对关系是本模块的另一个重点：置换是"复制/搬运"，它的反向是"归约/搬运回来"。autograd 层 `ops/moe.py` 把这些配对显式写出来——`GatherOp.backward` 用 `scatter`，`ScatterOp.backward` 用 `gather` 外加 `scatter_wgrad`（对路由权重求导）。

#### 4.4.2 核心流程

单卡（无 EP）容量型前向的完整链路：

```
MoEBase.forward(x)                            # nn/moe/moe.py
 ├─ router(x) → weights/indices/counts/aux
 ├─ prepare_routed_input(x)                   # 无 latent_moe 时原样返回
 └─ experts(x, weights, indices, counts)      # ParallelMLPBase.forward
     ├─ 展平: x→(N,d), weights/indices→(N·K,)
     ├─ indices_and_bins: sort + cumsum       # 簿记（torch.no_grad）
     └─ forward_once → permute_and_compute
         ├─ binned_gather  → (E, C, d)        # Triton 内核（经 ops 封装）
         ├─ mlp(x) → bmm×3（SwiGLU）          # 容量型专家计算
         └─ binned_scatter → (N, d)           # Triton 内核，超容量 token 已丢
```

dropless 版把 `binned_gather/bmm/binned_scatter` 换成 `gather/grouped-GEMM/scatter`（见 [parallel_mlp.py:L851-L871](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/parallel_mlp.py#L851-L871)）。开启专家并行（EP）后走 `parallel_forward_once`：本地置换 → all-to-all 跨卡 → 再本地置换 → 专家计算 → 反向 all-to-all → 本地逆置换（u7-l2 讲过 EP 的网格视角，此处只看数据面）。

容量公式（所有 rank 必须一致，见 L389-L392 的 NOTE）：

\[ C = \text{ep\_world\_size} \times \text{ensure\_multiple\_of}\Big(\big\lfloor \text{cf} \cdot \tfrac{K \cdot B}{E} \big\rfloor,\ 8\Big) \]

其中 cf 是 `capacity_factor`、\( B \) 为本卡 token 数；`ensure_multiple_of(..., 8)` 把容量对齐到 8 的倍数——GEMM tile 对齐的要求，也是内核工程"算子形状为硬件服务"的一个小注脚。

#### 4.4.3 源码精读

- [src/olmo_core/nn/moe/moe.py:L294-L327](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/moe.py#L294-L327)：`MoEBase.forward`——L308-L310 路由；L311-L314 准备路由输入并挂辅助损失（u3-l5 讲过的 `attach_auxiliary_loss`）；L320-L321 `experts(...)` + `restore_routed_output(...)`；L323-L325 共享专家按 \( \frac{1}{K+1} \) 缩放合并。
- [src/olmo_core/nn/moe/parallel_mlp.py:L102-L125](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/parallel_mlp.py#L102-L125)：`indices_and_bins`——整条链路的"簿记心脏"：`torch.sort(expert_indices)` 得到排位，`cumsum` 得到桶边界。L116-L117 的 TODO 提示：容量型丢弃目前按排序位置截断，理想做法是按专家权重二级排序（先丢低权重 token）。
- [src/olmo_core/nn/moe/parallel_mlp.py:L127-L183](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/parallel_mlp.py#L127-L183)：`ParallelMLPBase.forward`。L149-L156 形状规范化（任意 `(*, d)` 展平成 `(N, d)`，`get_local_tensor` 兼容 DTensor）；L158-L159 簿记在 `torch.no_grad()` 下进行——索引不参与梯度。
- [src/olmo_core/nn/moe/parallel_mlp.py:L223-L241](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/parallel_mlp.py#L223-L241)：`parallel_forward_once` 的注释块——EP 版三步置换的经典说明（本地聚拢 → 跨卡 → 本地重排），值得整段精读。
- [src/olmo_core/nn/moe/parallel_mlp.py:L608-L631](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/parallel_mlp.py#L608-L631)：容量型 `permute_and_compute`——L622 `ops.binned_gather`、L626 `self.mlp(x)`、L630 `ops.binned_scatter`，注释标明每步形状。这就是"permute → 专家计算 → unpermute"三段式的落地处。
- [src/olmo_core/nn/moe/parallel_mlp.py:L851-L871](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/parallel_mlp.py#L851-L871)：dropless 版 `permute_and_compute`——`ops.gather` → `self.mlp(x, batch_size_per_expert)`（三次 grouped GEMM）→ `ops.scatter`。
- [src/olmo_core/ops/moe.py:L26-L49](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/ops/moe.py#L26-L49)：`GatherOp`——`@torch.amp.custom_fwd/bwd` 走混合精度路径；backward 直接调 `kernels.scatter`。置换的梯度就是逆置换。
- [src/olmo_core/ops/moe.py:L62-L112](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/ops/moe.py#L62-L112)：`ScatterOp`——L75-L76 只在需要对 weights 求导时才保存 `x`（省显存）；L91-L99 dgrad 用 `kernels.gather`（带权重，因为前向 scatter 时乘过）；L102-L111 wgrad 用 `kernels.scatter_wgrad`——4.2 那个内积内核的用武之地。
- [src/olmo_core/ops/moe.py:L126-L149](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/ops/moe.py#L126-L149) 与 [L158-L205](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/ops/moe.py#L158-L205)：`BinnedGatherOp`/`BinnedScatterOp` 同样的配对模式。
- [src/olmo_core/nn/moe/utils.py:L165-L206](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/utils.py#L165-L206)：MoE v2 导览——`_MoePermuteDropIndexMapAutograd` 用 [src/olmo_core/kernels/moe_permute_drop.py:L73-L145](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe_permute_drop.py#L73-L145) 的 `moe_permute_drop_fwd`：把"按专家置换"与"超容量丢弃"**融合成一个内核**（TE 风格 `row_id_map`），反向则交给 TransformerEngine 的 `moe_permute_bwd`（u10-l9 深入）。

#### 4.4.4 代码实践

**实践目标**：用一个 4 token、2 专家的小例子，手工走完"路由簿记 → 容量型专家计算（CPU）"的调用链，把本讲的内核位置在地图上钉死。

操作步骤：

1. **CPU 部分（可跑）**：用 4.2 第一部分的簿记输出，手工构造 binned 布局，再用 `MoEMLP`（纯 `torch.bmm`，CPU 可跑）做专家计算：

```python
# 示例代码：容量型专家计算（纯 CPU 可跑）
import torch
from olmo_core.nn.moe.mlp import MoEMLP

N, d, h, E = 4, 2, 8, 2
torch.manual_seed(0)
mlp = MoEMLP(d_model=d, hidden_size=h, num_experts=E)   # CPU 上的专家权重

# 用 4.2 簿记 + 朴素参照构造 binned 布局（这里手写一个最小版本）
x = torch.randn(N, d)
expert_indices = torch.randint(0, E, (N,))               # top_k=1
counts = torch.bincount(expert_indices, minlength=E)
C = int(counts.max())                                    # 容量取最大桶
binned = torch.zeros(E, C, d)
for e in range(E):
    rows = (expert_indices == e).nonzero().flatten()[:C]
    binned[e, : rows.numel()] = x[rows]

out = mlp(binned)                                        # (E, C, d) → bmm×3 SwiGLU
print(out.shape)   # torch.Size([2, C, 2])
```

2. 对照 [parallel_mlp.py:L608-L631](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/parallel_mlp.py#L608-L631)：你在 CPU 上手工做的 `binned = ...` 就是 `ops.binned_gather` 的朴素参照，`mlp(binned)` 就是 `self.mlp(x)`，只差最后一步 `ops.binned_scatter`（GPU 内核）。
3. **GPU 部分（待本地验证）**：若手上有 GPU，构建一个完整 `MoEConfig`（`MoEType.default`，`num_experts=2`）并 forward 一个 `(2, 2, d)` 的输入，用 `torch.autograd.grad` 对 `expert_weights` 反传，观察 `ScatterOp` 的 wgrad 分支（可用断点或 `TORCH_SHOW_CPP_STACKTRACES` 观察）。

**需要观察的现象**：CPU 部分输出 `(E, C, d)` 的专家结果；把 `binned` 手工 scatter 回 `(N, d)` 后，对照同配置 GPU 完整前向的输出（若在 GPU 上复现了 4.2/4.3 的对照）应数值一致。

**预期结果**：你能在调用链上指认每一层的职责：`moe.py`（模型编排）→ `parallel_mlp.py`（簿记+三段式）→ `ops/moe.py`（autograd 配对）→ `kernels/moe.py`（搬运）+ `mlp.py`（GEMM）。若数值或形状对不上，回到 4.2 的朴素参照逐段排查——这正是朴素参照存在的意义。

#### 4.4.5 小练习与答案

**练习 1**：`indices_and_bins` 为什么包在 `torch.no_grad()` 里（[parallel_mlp.py:L158-L159](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/parallel_mlp.py#L158-L159)）？

**答案**：排序索引和桶边界是离散簿记，不可导也不需要导；不加 no_grad 会让这些整数操作进入 autograd 图（浪费内存与追踪开销），且整数张量本身也不参与梯度。路由"可导"的部分由 router 的 softmax 权重与 4.2 的 `scatter_wgrad` 显式处理。

**练习 2**：`ScatterOp.backward` 里 dgrad 调 `kernels.gather` 时传了 `weights`，而 `GatherOp.forward` 调 `kernels.gather` 时传 `None`。为什么不对称？

**答案**：前向 gather 只是复制（权重在 scatter 时才乘上）；而 scatter 的反向要把上游梯度先"乘回"权重再拉回 \( (N \cdot K, d) \) 形状——因为前向 scatter 对每个 top-k 槽位乘了 \( w_k \)，链式法则要求反向 gather 乘同一个 \( w_k \)。看 [ops/moe.py:L91-L99](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/ops/moe.py#L91-L99) 的 `kernels.gather(grad, indices, bin_ids, weights, bins, ctx.top_k)`。

**练习 3**：MoE v2 的 `moe_permute_drop_fwd` 与本讲 Triton 路线的 `binned_gather` 都做"置换"，本质差别是什么？

**答案**：`binned_gather` 只置换，丢弃靠"桶容量截断"隐式发生（溢出 token 进不来）；`moe_permute_drop_fwd` 把**置换与按容量丢弃**融合进一个内核（产出 TE 风格的紧凑 `row_id_map`），省掉一次独立扫描，并且输出是无 padding 的紧凑布局，供后续 grouped GEMM 消费——布局选择（binned vs packed）决定了它上游、下游一整串算子的形态。

### 4.5 构建方式与工程化：LazyCudaExtension 与 _csrc

#### 4.5.1 概念说明

JIT 构建说起来简单（"首次调用编译"），工程上却有一堆坑，`cuda_extension_utils.py` 逐个解决：

- **并发竞态**：8 个 rank 同时启动，同时 JIT 编译同一扩展会互相踩构建目录——torch 用 lock 文件保护，但 rank 崩溃会留下**陈锁**，后来者永远等不到；
- **缓存污染**：换了 torch/CUDA/显卡架构后，旧缓存不能复用——构建目录必须按"工具链 + 架构"打标签；
- **失败风暴**：构建失败若不缓存错误，每个调用点都会重试编译，训练循环里等于反复烧 CPU；
- **构建目录定位**：pytest 从源码 checkout 跑、Gantry 装的是 wheel 时，源码目录的定位要能"向上找仓库根"。

`LazyCudaExtension` 是把这些策略封装成的一格"描述符"：声明源文件与编译选项，`load()` 时才干活、结果（含失败）被记忆化。而 [src/olmo_core/nn/_csrc/share_storage.cpp](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/_csrc/share_storage.cpp) 给出了 cpp_extension 路线的**最小样板**：一个 29 行的 C++ 文件把 `dst` 张量的 storage 指针重绑到 `src`（OutputDiscardCheckpoint 需要"丢弃激活但保住 autograd 视图"），带 Python 回退。`cuda_build_utils.py` 则服务第三条路线（CMake + NVSHMEM 的 symm-mem 扩展）：发现 NVSHMEM 头文件/库、把 torch 的架构列表翻译成 CMake 格式。

**何时值得下沉自定义内核？** 从本讲的代码可以归纳出一份检查清单：

1. 算子是**纯内存搬运/elementwise 的组合**且出现在每层前向 → 融合成一个 launch（gather/scatter、swiglu_valid_prefix）；
2. 需要**消除 host-device 同步**（如 `swiglu_valid_prefix` 的 `num_elements` 是 GPU 标量，避免把有效行数拷回 CPU）；
3. 需要**稳定内存缓冲**（grouped_mm 的 `out=`/`input_grad_out=`）或与外部内核的**语义对齐**（TE 风格 row_id_map）；
4. 朴素组合的动态形状/原子加/多次 launch 已经在 profile 里可见（mlp.py 警告"substantially slower"）；
5. 反之——已有库覆盖（`F.grouped_mm`、grouped_gemm、TE）就**包装不重写**；不确定收益就先写朴素参照 + 对照测试，拿数据说话。

#### 4.5.2 核心流程

`LazyCudaExtension.load()` 的三态记忆化：

```
若 _extension 已加载 → 直接返回
若 _attempted=True（之前失败过）→ 用缓存的原始错误抛 RuntimeError（不重试编译）
否则：_attempted=True → 现场调用 load_cuda_extension(...) → 成功则缓存模块，失败则缓存异常再抛
```

`load_cuda_extension` 的步骤：

```
1. 拼扩展名: base_name + ABI 标签(torch版本+cuda版本+cxx11abi) + 架构标签(sm90 等)
2. 处理强制重建: 环境变量开启时由 fs_local_rank==0 的进程整目录清空（每个文件系统只清一次）
3. 重试循环（默认最多 8 次）:
   a. os.makedirs(构建目录)
   b. 清理陈锁（/proc 探测锁文件是否仍被某进程持有；无 /proc 用 mtime 年龄兜底）
   c. torch.utils.cpp_extension.load(...)
   d. 失败且是"锁文件暂时消失"的瞬态错误 → 退避重试；否则直接抛
```

#### 4.5.3 源码精读

- [src/olmo_core/kernels/cuda_extension_utils.py:L1-L8](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda_extension_utils.py#L1-L8)：模块 docstring 概括全部设计目标——跨进程构建锁、按 arch/ABI 标签的构建目录。
- [src/olmo_core/kernels/cuda_extension_utils.py:L55-L74](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda_extension_utils.py#L55-L74)：`_cuda_arch_tag`（如 `sm90`，无 CUDA 返回 `cpu`）与 `_torch_extension_abi_tag`（torch 版本 + CUDA 版本 + C++11 ABI 位）——缓存隔离的两把钥匙。
- [src/olmo_core/kernels/cuda_extension_utils.py:L77-L112](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda_extension_utils.py#L77-L112)：`_lock_file_is_open_by_another_process`——遍历 `/proc/<pid>/fd` 查锁文件是否仍被打开，返回三值（True/None/False）。
- [src/olmo_core/kernels/cuda_extension_utils.py:L115-L147](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda_extension_utils.py#L115-L147)：`_maybe_remove_stale_build_lock`——`/proc` 可用则按"是否仍被持有"判断；不可用退回 mtime 年龄（默认阈值 600 秒）。
- [src/olmo_core/kernels/cuda_extension_utils.py:L150-L166](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda_extension_utils.py#L150-L166)：`_force_rebuild_build_directory`——用 `get_fs_local_rank()` 保证共享文件系统上只清一次（u7-l3 讲过的 rank 体系在此复用），随后 `dist.barrier()` 对齐各进程。
- [src/olmo_core/kernels/cuda_extension_utils.py:L215-L231](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda_extension_utils.py#L215-L231)：扩展命名与环境变量解析（重试次数、重试间隔都可配）。
- [src/olmo_core/kernels/cuda_extension_utils.py:L233-L254](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda_extension_utils.py#L233-L254)：重试循环本体——L249-L254 只对"锁文件暂时消失"（`_is_transient_missing_lock_error`）的瞬态错误退避重试。
- [src/olmo_core/kernels/cuda_extension_utils.py:L316-L347](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda_extension_utils.py#L316-L347)：`LazyCudaExtension.load`——L322-L325 三态记忆化（成功缓存模块、失败缓存异常），L328 用 `Path(__file__).parent / "cuda"` 定位源文件目录。
- [src/olmo_core/kernels/moe_permute_drop.py:L11-L19](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe_permute_drop.py#L11-L19) 与 [L46-L70](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/moe_permute_drop.py#L46-L70)：一个完整的 `LazyCudaExtension` 用例——C++/CUDA 双源文件、`-O3`、verbose/force_rebuild 环境变量；`_PermuteDropWorkspace` 按 device 缓存排序 workspace（CUB 排序需要的临时区），避免每次前向分配。
- [src/olmo_core/kernels/cuda/moe_permute_drop.cpp:L20-L74](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda/moe_permute_drop.cpp#L20-L74)：C++ 绑定层的样貌——几十条 `TORCH_CHECK` 把"Python 侧校验"提前到"进入内核前"，这是 cpp_extension 路线区别于 Triton 的纪律：类型/形状/连续性全部显式断言。
- [src/olmo_core/nn/_csrc/share_storage.cpp:L1-L29](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/_csrc/share_storage.cpp#L1-L29)：最小扩展样板。头注释 L1-L8 说明用途（OutputDiscardCheckpoint 的 storage 重绑定）、JIT 方式和 Python 回退的存在；L12-L29 的 `share_storage` 直接操作 `StorageImpl` 换数据指针——这类"绕过 Python API 的指针级手术"正是必须下沉 C++ 的典型场景。
- [src/olmo_core/kernels/cuda_build_utils.py:L17-L69](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda_build_utils.py#L17-L69)：`_find_nvshmem_paths`——环境变量 → site-packages 逐层搜索 NVSHMEM 的头文件与库（`nvshmem.h` / `libnvshmem_device.a` + `libnvshmem_host.so.3`），找不到给出可操作的报错。
- [src/olmo_core/kernels/cuda_build_utils.py:L118-L145](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda_build_utils.py#L118-L145)：`_infer_cmake_cuda_architectures`——CMAKE 变量 → TORCH_CUDA_ARCH_LIST → 枚举可见设备三级回退；报错信息直接给出 H100/B200/B300 的示例值。

#### 4.5.4 代码实践

**实践目标**：体验构建基础设施的行为开关，并跑通它的 CPU 测试。

操作步骤：

1. 跑 CPU 可跑的单元测试（不触发任何编译）：

```bash
# 示例命令（待本地验证）
pytest -v src/test/kernels/cuda_extension_utils_test.py
```

对照三个测试：[L13-L20](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/kernels/cuda_extension_utils_test.py#L13-L20)（环境变量解析回退）、[L23-L32](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/kernels/cuda_extension_utils_test.py#L23-L32)（标签格式）、[L35-L47](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/kernels/cuda_extension_utils_test.py#L35-L47)（陈锁清理——它 backdate 锁文件的 mtime 来模拟陈锁，`timeout_seconds=1.0` 触发删除）。
2. 在 Python 里看一眼本机的标签（CPU 安全）：

```python
# 示例代码（CPU 可跑）
from olmo_core.kernels.cuda_extension_utils import _cuda_arch_tag, _torch_extension_abi_tag
print(_cuda_arch_tag())            # 'cpu'（无 GPU）或 'sm90' 等
print(_torch_extension_abi_tag())  # 'torch2_x_x_cuXX.Y_cxxabi0' 之类
```

3. （需 CUDA + 编译器，待本地验证）设 verbose 开关观察一次真实的惰性构建：

```bash
# 示例命令（需 GPU；首次调用 grouped_mm(out=...) 时才编译，待本地验证）
OLMO_GROUPED_MM_VERBOSE=1 python -c "
import torch
from olmo_core.kernels.grouped_mm import grouped_mm
gs = torch.tensor([2], device='cuda', dtype=torch.int32)
offs = torch.cumsum(gs, 0, dtype=torch.int32)
a = torch.randn(2, 4, device='cuda'); b = torch.randn(1, 4, 4, device='cuda')
out = torch.empty(2, 4, device='cuda')
grouped_mm(a, b, offs=offs, out=out)
print('built and ran')
"
```

**需要观察的现象**：第 3 步会打印 nvcc 编译日志（`-O3` 编译 `grouped_mm_out.cpp`），构建产物落在 `TORCH_EXTENSIONS_DIR` 下一个名字带 ABI + 架构标签的目录；**再次运行**时不出现编译日志（缓存命中）。把 `OLMO_GROUPED_MM_VERBOSE=1` 换成 `OLMO_GROUPED_MM_FORCE_REBUILD=1` 则重新编译。

**预期结果**：你亲眼看到"惰性、带标签、可观测、可强制重建"四个特性各自对应的证据；若没有 GPU，第 1、2 步仍能完成，构建观察标注「待本地验证」。

#### 4.5.5 小练习与答案

**练习 1**：为什么 `load_cuda_extension` 要对"锁文件暂时消失"的错误做最多 8 次重试，而不是直接报错？

**答案**：多 rank 同时 JIT 构建时，torch 的 `cpp_extension.load` 各自持有 `build_directory/lock`；清理陈锁、并发创建/删除锁文件的窗口里，另一个 rank 可能恰好把锁移走，触发 `FileNotFoundError`——这是**瞬态**竞态而非真错误。重试 + 退避（[L233-L254](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/cuda_extension_utils.py#L233-L254)）能让所有 rank 最终都拿到构建结果；真错误（编译失败）不在白名单里，第一次就抛。

**练习 2**：`LazyCudaExtension` 把**失败也缓存**（`_attempted`/`_error`），而不是每次调用重试构建，收益是什么？代价是什么？

**答案**：收益：训练循环里每个 step 都会调用内核封装，如果每次都重试一个注定失败的编译，等于每步烧几十秒 CPU，训练直接不可用；缓存失败让错误**快速、一致地**复现，且 `raise ... from self._error` 保留首次失败的完整现场。代价：一次性的环境问题（比如装了一半的编译器）修好后，必须新开进程或设 `FORCE_REBUILD` 才能恢复——所以失败缓存的粒度是进程级。

**练习 3**：`_csrc/share_storage.cpp` 这种"指针手术"为什么不可能用 Triton 实现、也不适合纯 Python？

**答案**：它要修改 PyTorch 张量的 `StorageImpl`（换 data_ptr、重设 nbytes），这是 **host 侧的 C++ 对象操作**而非 GPU 计算——Triton 只能写 GPU 内核，无从下手；Python API 层面 `tensor.set_()` 会替换整个 TensorImpl，无法保证"已有的 autograd 保存视图仍指向同一 StorageImpl"这一关键约束（头注释 L3-L7 的目的）。凡是"操作宿主对象/内存生命周期"的扩展，cpp_extension 都是唯一路线。

## 5. 综合实践

**任务**：在 CPU 上用「朴素参照内核」跑通 permute → grouped GEMM → unpermute 全链路，并设计一个到 GPU 环境的逐段替换验收方案。这个任务把 4.2 的布局、4.3 的 grouped GEMM、4.4 的调用链串成一体的。

**步骤**：

1. **构造一个 dropless MoE 的最小前向**（纯 CPU 可跑）。4 个 token、\( d=2 \)、\( E=2 \)、\( K=2 \)、hidden \( h=8 \)：

```python
# 示例代码：dropless 三段式的朴素实现（纯 CPU 可跑）
import torch
import torch.nn.functional as F
from olmo_core.nn.moe.mlp import DroplessMoEMLP

torch.manual_seed(0)
N, d, h, E, K = 4, 2, 8, 2, 2
mlp = DroplessMoEMLP(d_model=d, hidden_size=h, num_experts=E)
mlp._gmm = None                      # 强制走朴素循环（=朴素 grouped GEMM 参照）

x = torch.randn(N, d)
expert_weights = torch.rand(N, K)            # 路由权重
expert_indices = torch.randint(0, E, (N, K))  # 路由目标
flat_idx = expert_indices.flatten()           # (N*K,)
counts = torch.bincount(flat_idx, minlength=E)

# ── 第 1 段：permute（ops.gather 的朴素参照，见 kernels/moe.py gather 语义）──
bin_ids, order = torch.sort(flat_idx)
permuted = torch.empty(N * K, d)
for slot, src in enumerate(order.tolist()):
    permuted[slot] = x[src // K]             # 每个token复制K份、按专家排好

# ── 第 2 段：grouped GEMM（mlp.gmm 的朴素循环路径）──
expert_out = mlp(permuted, counts)            # 三次分组 GEMM 的 SwiGLU

# ── 第 3 段：unpermute（ops.scatter 的朴素参照：加权 + 归并 top-k）──
back = torch.zeros(N, K, d)
for slot, src in enumerate(order.tolist()):
    back[src // K, src % K] = expert_weights.flatten()[src] * expert_out[slot]
out = back.sum(dim=1)                         # (N, K, d) → (N, d)

print(out.shape)  # torch.Size([4, 2])
```

2. **核对每一段的"内核对应物"**，填写一张三行表：朴素段 → 真内核（`kernels.gather` / `mlp._gmm` 或 `F.grouped_mm` / `kernels.scatter`）→ 触发条件（CUDA 张量）。
3. **验收方案（GPU 环境，待本地验证）**：逐段替换并 diff——先把第 1 段换成 `ops.gather`（需把 `indices/bin_ids/bins` 换成 `indices_and_bins` 的产出），比对 `permuted`；再把第 2 段换成真 `gmm`/`grouped_mm`，比对 `expert_out`；最后第 3 段换成 `ops.scatter`，比对 `out`。任何一段不一致，都说明你对布局契约的理解有偏差——回到该段的朴素参照逐行核对。
4. **（可选）** 跑仓库的对照测试收尾：`pytest -v src/test/ops/moe_test.py src/test/kernels/grouped_mm_test.py`（GPU 测试无 GPU 自动跳过，但 `grouped_mm_test.py` 值得通读——它展示了如何用 `untyped_storage().data_ptr()` 断言"原地写"）。

**预期结果**：CPU 上拿到形状正确的三段式输出；GPU 上完成逐段替换后，每段与朴素参照在容差内一致。完成后，你对 `kernels/moe.py` 顶部那句"Adapted from megablocks"的理解就不再只是注释，而是一整套布局契约 + autograd 配对 + 构建策略的工程组合。

## 6. 本讲小结

- **三段式是 MoE 性能的主骨架**：permute（按专家聚拢 token）→ grouped GEMM（变长分组一次成型）→ unpermute（加权合并回原位）。两种数据布局（binned 定长桶 / packed 变长紧排）决定了两条子路径：容量型 `MoE` 用 `binned_gather`+`bmm`+`binned_scatter`，dropless 用 `gather`+grouped GEMM+`scatter`。
- **`kernels/moe.py` 是 Triton 路线的样本**：`_padded_copy`/`_binned_copy` 各用一个内核双向服务 gather/scatter，靠前缀和索引定位、靠"写 \( (N,K,d) \) 再 sum"避开原子加；wgrad 内核专门做逐行内积求路由权重的梯度。
- **grouped GEMM 有两个来源**：第三方 `grouped_gemm` 包（BF16-only）与 torch 的 `F.grouped_mm`；`kernels/grouped_mm.py` 在后者之上用自研 CUDA 扩展补 `out=`/`input_grad_out=` 稳定缓冲，反向中"wgrad 先于 dgrad"的顺序是缓冲别名决定的硬约束。
- **三层职责清晰**：`nn/moe/moe.py`（模型编排）→ `parallel_mlp.py`（sort/cumsum 簿记 + 三段式）→ `ops/moe.py`（autograd 配对：gather↔scatter、wgrad 内核）→ `kernels/`（搬运与 GEMM）。
- **三条构建路线**：Triton JIT（开发最快）、`LazyCudaExtension` 惰性 JIT（arch/ABI 标签缓存 + 陈锁清理 + 失败记忆化 + 瞬态重试）、CMake/NVSHMEM 预构建（`cuda_build_utils.py`）；一切以 **import 安全**为前提——无 GPU、无编译器的环境也必须能 `import olmo_core`。
- **下沉内核的判据**：融合零碎算子、消除 host-device 同步、稳定内存缓冲、与外部内核语义对齐；且必须先有朴素参照与对照测试（`moe_test.py` 的 numpy 参照、`grouped_mm_test.py` 的 storage 指针断言都是范本）。

## 7. 下一步学习建议

- **u10-l9（OLMoDDP 融合训练路径）**是本讲的自然续篇：MoE v2 用 `moe_permute_drop_fwd`/`moe_unpermute_bwd`/`moe_chunk_reorder` 这些 cpp_extension 内核重写了整条专家路径（TE 风格 row_id_map、no-sync EP、`grouped_mm` 的 `input_grad_out` 缓冲正是为融合优化器准备的）。读它之前务必先消化本讲 4.3 与 4.5。
- 想看 Triton 融合 elementwise 的另一个样本，读 [src/olmo_core/kernels/swiglu.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/kernels/swiglu.py)（`swiglu_valid_prefix`：GPU 标量 `num_elements` 避免同步、CPU 回退函数与内核并列）及其测试 [src/test/kernels/swiglu_eager_dispatch_test.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/test/kernels/swiglu_eager_dispatch_test.py)。
- 想系统了解专家并行的数据面（all-to-all 的三步置换），回到 [src/olmo_core/nn/moe/parallel_mlp.py:L223-L241](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/nn/moe/parallel_mlp.py#L223-L241) 的注释块，配合 u7-l2 的 EP 网格视角复读 `parallel_forward_once`。
- 延伸阅读：MegaBlocks 仓库（`kernels/moe.py` 的出处）的 README 对 dropless MoE 的布局动机有原始论述；Triton 官方教程的"vector addition / fused softmax"两章足以覆盖读本讲内核所需的全部 Triton 语法。
