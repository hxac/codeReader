# 仓库结构导航：目录、入口与模块依赖

## 1. 本讲目标

上一讲（u1-l1）我们把 Longformer 当作「黑盒产品」认识了它的定位：一个改造 RoBERTa 的长文档编码器、一个基于 BART 的 LED、以及分叉版 transformers / pytorch-lightning 和 TVM 运行时这些外部依赖。这一讲我们打开引擎盖，把整个仓库装进一张「地图」。读完本讲你应当能：

1. 说出 `longformer/`、`scripts/`、`tests/`、`tvm/` 四个目录各自的职责，以及根目录下每个散件是干什么的。
2. 只凭各文件的 `import` 语句，亲手画出核心源码的依赖图——特别是 `longformer.py → sliding_chunks.py + diagonaled_mm_tvm.py` 与 `longformer_encoder_decoder.py → longformer.py` 这两条关键边。
3. 读懂 `setup.py`，说清 `pip install` 之后哪些文件进入 `site-packages`、哪些不会，尤其是两个二进制算子 `longformer/lib/*.so` 与 `tvm/libtvm_runtime.so` 各自落在哪。
4. 分清「pip 装的库」和「git clone 才能用的训练脚本」，并知道 `tests/` 里四个测试各自引用了哪些核心模块、运行各需要什么条件。

## 2. 前置知识

### 2.1 Python 的 import 与包（package）

- Python 把一个含 `__init__.py` 的目录当作**包（package）**，目录里的 `.py` 文件是**模块（module）**。
- `from longformer.longformer import Longformer` 的意思是：加载 `longformer` 包里的 `longformer` 模块（即 `longformer/longformer.py`），取出其中的 `Longformer` 类。
- `__init__.py` 是包的「门面」：当你 `import longformer` 时，它会被执行。很多项目把最重要的导出集中写在这里，用户就不必记住类到底住在哪个文件里。

### 2.2 setup.py：一个包是如何被安装的

`setuptools` 的 `setup()` 用两个参数告诉 pip「装什么」：

- `packages`：要安装的 **Python 包**列表（只有列在这里的目录才会被拷进 `site-packages`）。
- `package_data`：包里**非 Python 的数据文件**（比如二进制 `.so`），必须显式声明，否则 pip 会忽略它们。

安装后所有文件都进入 Python 的 `site-packages` 目录（可以用 `import 某包; 某包.__file__` 找到它的位置）。

### 2.3 `.so` 文件：共享库（shared object）

`.so` 是 Linux 上的动态链接库（类似 Windows 的 `.dll`）。本仓库有两类 `.so`：

- `longformer/lib/lib_diagonaled_mm_float32_cuda.so`：用 **TVM** 编译出的 CUDA 算子（滑动窗口矩阵乘法），只能在 GPU + Linux 上运行。
- `tvm/libtvm_runtime.so`：TVM 的 C++ **运行时**库，负责加载上面的算子文件并把调用转发给 CUDA。

为什么要预编译成二进制？因为滑窗注意力本质是「每个 token 只和左右各 \( w \) 个邻居做乘法」，即 \( O(n \cdot w) \) 的计算量；但如果用普通 PyTorch 算子硬凑，会产生大量零填充浪费。用 TVM 生成专门的 CUDA 核可以精确地只算非零部分，代价就是仓库里多了一坨二进制和一个加载它的运行时。

### 2.4 与前两讲的衔接

- u1-l1 已确认：`longformer` 包只有 4 个源文件，导出 5 个类；支持 4 种 `attention_mode`（`n2` / `tvm` / `sliding_chunks` / `sliding_chunks_no_overlap`）。本讲回答的是：**这 4 个文件怎么组织、谁依赖谁、装到哪去**。
- u1-l2 已建立注意力设计直觉：滑动窗口 + 少量全局注意力。本讲你会在目录结构里看到这个设计的直接映射——两条独立的注意力实现（纯 PyTorch 的 `sliding_chunks.py` 与 TVM 核 `diagonaled_mm_tvm.py`）。

## 3. 本讲源码地图

本讲涉及的关键文件（★ 表示四个主角目录）：

| 路径 | 行数 | 作用 |
|---|---|---|
| `README.md` | — | 项目说明书：安装方式、推理示例、各任务脚本入口 |
| `requirements.txt` | 7 | 依赖清单（分叉版 transformers / pytorch-lightning） |
| `setup.py` | 17 | 打包配置：谁进 pip 包、`.so` 怎么带上 |
| ★ `longformer/__init__.py` | 3 | 包门面，导出 5 个类 |
| ★ `longformer/longformer.py` | 269 | Longformer 模型主体（继承 RoBERTa） |
| ★ `longformer/sliding_chunks.py` | 176 | 纯 PyTorch 滑窗注意力实现 |
| ★ `longformer/diagonaled_mm_tvm.py` | 330 | TVM 核的加载/编译/封装 + 越界掩码函数 |
| ★ `longformer/longformer_encoder_decoder.py` | 76 | LED（BART 换 Longformer 编码器） |
| ★ `longformer/lib/lib_diagonaled_mm_float32_cuda.so` | 二进制 | 预编译 CUDA 滑窗乘法核 |
| ★ `scripts/` 各脚本 | 44–804 | 训练、转换、评测、显存测量 |
| ★ `scripts/cheatsheet.txt` | 91 | 编译 TVM 核与训练命令的速查表 |
| ★ `tests/` 四个测试 | 54–85 | 守护不同不变量的测试 |
| ★ `tvm/` | — | 精简 TVM 运行时（Python 绑定 + `libtvm_runtime.so`） |

整个仓库的目录树（行数为 `wc -l` 实测值）：

```text
allenai-longformer/            仓库根
├── README.md / LICENSE / .gitignore / requirements.txt / setup.py
├── experiment.yml             AI2 内部 Beaker 集群实验配置（普通读者可忽略）
├── longformer_on_beaker.sh    把仓库提交到 Beaker 集群运行的内部脚本（可忽略）
├── tvm_docker                 编译 TVM CUDA 核用的 Dockerfile
│
├── longformer/                ★ 核心包 —— pip 安装的就是它
│   ├── __init__.py           门面：3 行导出 5 个类
│   ├── longformer.py         Longformer / LongformerForMaskedLM / LongformerConfig / LongformerSelfAttention
│   ├── sliding_chunks.py     _chunk/_skew 等 8 个函数（纯 PyTorch 窗口乘法 + pad_to_window_size）
│   ├── diagonaled_mm_tvm.py  DiagonaledMM（手写 autograd）+ mask_invalid_locations
│   ├── longformer_encoder_decoder.py   LED 的 3 个类
│   └── lib/
│       └── lib_diagonaled_mm_float32_cuda.so   预编译 CUDA 核（命名 = dtype_device）
│
├── scripts/                   ★ 训练/转换/评测脚本 —— 不进 pip 包，需 git clone
│   ├── __init__.py           内容只有两个换行符，作用仅是把 scripts/ 变成包
│   ├── triviaqa.py           TriviaQA 阅读理解微调（804 行，最大脚本）
│   ├── summarization.py      LED 摘要微调（354 行）
│   ├── pretrain.py           MLM 预训练（461 行）
│   ├── convert_bart_to_longformerencoderdecoder.py   BART → LED 转换手术
│   ├── convert_model_to_long.ipynb                  RoBERTa → Longformer 转换手术（notebook）
│   ├── mem_profiler.py       显存测量小工具（69 行）
│   ├── test_tpu.py           TPU 冒烟测试（44 行）
│   ├── hp_preprocess.py + hp-splits.json   Hyperpartisan 数据集预处理
│   ├── cheatsheet.txt        编译核 / 训练命令速查表
│   └── triviaqa_utils/       TriviaQA 官方工具拷贝（数据转换 + 评测）
│
├── tests/                    ★ 四个测试 —— 也不进 pip 包
│   ├── test_readme.py           README 推理示例可用性（需联网下载权重）
│   ├── test_integration.py     端到端期望输出（权重路径硬编码在 AI2 内部）
│   ├── test_sliding_chunks.py   tvm 与 sliding_chunks 两种实现的等价性（需 GPU）
│   └── test_var_global_attn.py  变长全局注意力的批一致性（CPU、离线可跑）
│
└── tvm/                      ★ 精简 TVM 运行时 —— Apache TVM v0.6.0 的「只读版」子集
    ├── libtvm_runtime.so     C++ 运行时库（真正干活的部分）
    ├── __init__.py / module.py / ndarray.py
    ├── _ffi/                 Python ↔ C++ 的 FFI 绑定（libinfo.py 负责 find .so）
    └── contrib/dlpack.py     TVM 函数 ↔ PyTorch 张量的桥（DLPack 协议）
```

## 4. 核心概念与源码讲解

### 4.1 longformer/ 核心包与 lib/ 预编译算子

#### 4.1.1 概念说明

`longformer/` 是唯一会被 `pip install` 的包，它把上一讲认识过的内容组织成 4 个源文件 + 1 个二进制目录。理解它的组织原则只需要一句话：

> **模型外壳、注意力实现、注意力实现之间的共用工具，三者分文件存放。**

- `longformer.py` 是「外壳」：继承 transformers 分叉里的 RoBERTa 类，只替换注意力子层；
- 注意力有两条独立实现：`sliding_chunks.py`（纯 PyTorch，能跑 CPU/TPU/fp16）与 `diagonaled_mm_tvm.py`（封装 TVM 编译的 CUDA 核，最快但只能 GPU）；
- `longformer_encoder_decoder.py` 是 LED「外壳」，复用 `longformer.py` 里写好的注意力类去替换 BART 的编码器；
- `lib/` 存放 TVM 编译产物，`tvm` 模式运行时才会被加载。

这个划分让「换注意力实现」不惊动模型代码——`LongformerSelfAttention.forward` 里按 `config.attention_mode` 分派到不同实现（u2-l6 会精读）。

#### 4.1.2 核心流程：包内依赖图

用 import 语句画出的依赖图（箭头 = 「import 了谁」）：

```text
                    transformers（ibeltagy 分叉）
                    modeling_roberta        modeling_bart
                         ▲                        ▲
                         │                        │
        ┌────────────────┴─────────┐   ┌─────────┴──────────────────┐
        │ longformer/longformer.py │◄──│ longformer/                │
        │  Longformer              │   │ longformer_encoder_       │
        │  LongformerForMaskedLM   │   │ decoder.py（LED 3 个类）   │
        │  LongformerConfig        │   └────────────────────────────┘
        │  LongformerSelfAttention │
        └───────┬──────────┬───────┘
                │          │
     ┌──────────┘          └───────────────┐
     ▼                                     ▼
┌───────────────────────┐      ┌───────────────────────────┐
│ longformer/           │      │ longformer/               │
│ sliding_chunks.py     │─────►│ diagonaled_mm_tvm.py       │
│ （纯 PyTorch 窗口乘法， │ mask │ （TVM 核加载/编译/封装 +     │
│  4 个 matmul + pad）   │_inv_ │  mask_invalid_locations）  │
└───────────────────────┘ loc  └──────────────┬────────────┘
                                          （惰性）│
                                                 ▼
                              tvm/ 精简运行时 + lib/*.so 二进制
```

要点解读：

1. **门面**：`longformer/__init__.py` 只有 3 行导入，把 5 个类摆到包的顶层。
2. **两条实现边**：`longformer.py` 同时依赖两种注意力实现（第 6–8 行），运行时只走其一。
3. **一条隐藏边**：`sliding_chunks.py` 也要 import `diagonaled_mm_tvm.py`——但只用其中的 `mask_invalid_locations`（序列首尾窗口越界位置的掩码处理），与 TVM 核无关。
4. **惰性边界**：`diagonaled_mm_tvm.py` 只在真正调用 `tvm` 模式的核时才加载 `tvm` 运行时和 `.so`，导入模块本身不触发。

#### 4.1.3 源码精读

**门面文件**只有 3 行，导出 Longformer 3 个类与 LED 2 个类：

- [longformer/__init__.py:1-3](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/__init__.py#L1-L3) —— 第 1 行从 `longformer.longformer` 导出 `Longformer`、`LongformerForMaskedLM`、`LongformerConfig`；第 2–3 行从 `longformer_encoder_decoder` 导出 LED 的两个类。所以 `from longformer import Longformer` 和 `from longformer.longformer import Longformer` 都能工作（README 示例用的是后者）。

**外壳文件的 import 区**是全图信息量最大的 9 行：

- [longformer/longformer.py:6-9](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L6-L9) —— 第 6 行从 `diagonaled_mm_tvm` 导入 `diagonaled_mm`（别名 `diagonaled_mm_tvm`）和 `mask_invalid_locations`，这是 TVM 核路径；第 7–8 行从 `sliding_chunks` 导入 4 个窗口乘法函数（`sliding_chunks_matmul_qk/pv` 与 `sliding_chunks_no_overlap_matmul_qk/pv`），这是纯 PyTorch 路径；第 9 行从分叉版 transformers 导入 `RobertaConfig`、`RobertaModel`、`RobertaForMaskedLM`——**继承关系就来自这里**。
- 文件内 4 个类的位置：`Longformer`（[longformer.py:12](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L12)，继承 `RobertaModel`）、`LongformerForMaskedLM`（[longformer.py:22](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L22)）、`LongformerConfig`（[longformer.py:32](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L32)）、`LongformerSelfAttention`（[longformer.py:55](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L55)）。本讲只需记住「谁在哪」，类的内部逻辑留给 u2 单元。

**纯 PyTorch 实现文件的 import** 证实了那条「隐藏边」：

- [longformer/sliding_chunks.py:1-3](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/sliding_chunks.py#L1-L3) —— 只 import 了 torch 与 `diagonaled_mm_tvm` 的 `mask_invalid_locations`。该文件提供 8 个函数：`sliding_chunks_matmul_qk`（[sliding_chunks.py:40](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/sliding_chunks.py#L40)）、`sliding_chunks_matmul_pv`（[sliding_chunks.py:88](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/sliding_chunks.py#L88)）、`pad_to_window_size`（[sliding_chunks.py:117](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/sliding_chunks.py#L117)），以及 no_overlap 变体（[sliding_chunks.py:150](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/sliding_chunks.py#L150)、[sliding_chunks.py:166](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/sliding_chunks.py#L166)）。

**LED 文件**是典型的「适配器」，只多 4 行 import：

- [longformer/longformer_encoder_decoder.py:1-4](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer_encoder_decoder.py#L1-L4) —— 第 3 行从 `longformer.longformer` 导入 `LongformerSelfAttention`（复用而非重写注意力）；第 4 行从 transformers 导入 `BartConfig`、`BartForConditionalGeneration`。文件里 3 个类：`LongformerEncoderDecoderForConditionalGeneration`（[longformer_encoder_decoder.py:7](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer_encoder_decoder.py#L7)）、`LongformerEncoderDecoderConfig`（[longformer_encoder_decoder.py:17](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer_encoder_decoder.py#L17)）、`LongformerSelfAttentionForBart`（[longformer_encoder_decoder.py:42](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer_encoder_decoder.py#L42)）。

**TVM 封装文件**的骨架（本讲只看「它如何管理二进制」，算法细节留给 u2-l10/l11）：

- [longformer/diagonaled_mm_tvm.py:8](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/diagonaled_mm_tvm.py#L8) —— `class DiagonaledMM(torch.autograd.Function)`，一个手写前向/反向的算子类。
- [longformer/diagonaled_mm_tvm.py:114-116](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/diagonaled_mm_tvm.py#L114-L116) —— `_get_lib_filename` 生成二进制文件名：`longformer/lib/lib_diagonaled_mm_{dtype}_{device}.so`。仓库里现成的一个就是 `lib_diagonaled_mm_float32_cuda.so`（float32、cuda）。
- [longformer/diagonaled_mm_tvm.py:327](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/diagonaled_mm_tvm.py#L327) —— `diagonaled_mm = DiagonaledMM.apply`：模块级别名。`longformer.py` 第 6 行导入的 `diagonaled_mm` 就是它。注意 `apply` 只有在真正前向时才会触发核加载，**导入这个模块不会加载 `.so`**。
- 该文件同时打包了与 TVM 无关的共用工具：`mask_invalid_locations`（[diagonaled_mm_tvm.py:315](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/diagonaled_mm_tvm.py#L315)），这正是 `sliding_chunks.py` 依赖它的原因——两个实现都要处理首尾越界。

#### 4.1.4 代码实践：用 grep 亲手验证依赖图

1. **实践目标**：不靠背讲义，用一条命令把 4.1.2 的依赖图从源码里「挖」出来。
2. **操作步骤**：在仓库根目录执行（只读命令，安全）：

   ```bash
   # 1) 核心包内部的依赖边
   grep -n "^from longformer\|^import longformer" longformer/*.py

   # 2) 核心包暴露给外面的类（门面）
   cat longformer/__init__.py
   ```

3. **需要观察的现象**：命令 1 会输出 `longformer.py` 第 6–8 行（依赖两种注意力实现）、`sliding_chunks.py` 第 3 行（只依赖 `mask_invalid_locations`）、`longformer_encoder_decoder.py` 第 3 行（依赖 `LongformerSelfAttention`）这几条 import；`__init__.py` 的输出正好是 3 行 5 个类。
4. **预期结果**：输出与 4.1.2 的依赖图逐边对应，没有任何一条边是讲义里没画的（也没有讲义画了而 grep 不出来的边）。`diagonaled_mm_tvm.py` 不会出现在命令 1 的结果里——它不依赖包内任何其他文件，这正是它位于依赖图最底层的原因。
5. 本实践的 grep 命令在任何类 Unix 环境都可直接运行；若在 Windows 上可用 `findstr` 或 VS Code 全局搜索代替。

#### 4.1.5 小练习与答案

**练习 1**：不看上文，说出 `longformer.py` 从 `sliding_chunks.py` 导入的 4 个函数名。

<details>
<summary>参考答案</summary>

`sliding_chunks_matmul_qk`、`sliding_chunks_matmul_pv`、`sliding_chunks_no_overlap_matmul_qk`、`sliding_chunks_no_overlap_matmul_pv`（见 [longformer/longformer.py:7-8](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L7-L8)）。`qk` 是 query×key 得注意力分数，`pv` 是概率×value 得输出。
</details>

**练习 2**：`sliding_chunks.py` 是纯 PyTorch 实现，为什么还要 import `diagonaled_mm_tvm.py`？这样不会把 TVM 的 GPU 依赖拖进来吗？

<details>
<summary>参考答案</summary>

它只导入 `mask_invalid_locations`（[longformer/sliding_chunks.py:3](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/sliding_chunks.py#L3)）。这个函数用纯 PyTorch 张量运算把窗口越界位置填成 `-inf`，跟 TVM 核没有关系，只是「恰好」住在 `diagonaled_mm_tvm.py` 这个文件里。而且该文件对 `tvm` 的导入是惰性的（见 4.4.3），所以在 CPU 上用 `sliding_chunks` 模式完全不受影响。
</details>

**练习 3**：`longformer/lib/` 下的二进制为什么叫 `lib_diagonaled_mm_float32_cuda.so`？

<details>
<summary>参考答案</summary>

文件名由 [diagonaled_mm_tvm.py:114-116](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/diagonaled_mm_tvm.py#L114-L116) 的 `_get_lib_filename` 按 `lib_diagonaled_mm_{dtype}_{device}.so` 模式拼出：`float32` 是数据精度、`cuda` 是目标设备。编译 float16 版或 cpu 版会生成不同文件名（`_get_function` 按 `(dtype, device)` 缓存对应函数）。
</details>

### 4.2 scripts/ 训练与转换脚本

#### 4.2.1 概念说明

`scripts/` 不是库，而是**「如何使用这个库」的全量示范**：四个下游任务的训练/微调脚本、两个模型转换手术工具、若干辅助工具。关键事实是：

> **`setup.py` 的 `packages` 列表里没有 `scripts`**（见 4.4.3），所以 `pip install` 之后你拿不到这些脚本；它们必须 git clone 仓库后在仓库根目录运行（`python -m scripts.triviaqa ...`）。

`scripts/__init__.py` 的内容只有两个换行符（2 字节），它的唯一价值是把 `scripts/` 标记成包——没有它，`from scripts.triviaqa_utils import evaluation_utils`（[scripts/triviaqa.py:13](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/scripts/triviaqa.py#L13)）和 `python -m scripts.triviaqa` 都无法工作。

#### 4.2.2 核心流程：脚本分类

按「模型从哪来」把脚本分三类：

| 类别 | 脚本 | 引用的核心模块 |
|---|---|---|
| **用本仓库的 longformer 包** | `triviaqa.py`（QA 微调） | `longformer.longformer` + `longformer.sliding_chunks` |
| | `summarization.py`（LED 摘要微调） | `longformer` 包门面 + `longformer.sliding_chunks` |
| | `convert_bart_to_longformerencoderdecoder.py`（BART→LED） | `longformer.longformer_encoder_decoder` |
| | `mem_profiler.py`（显存测量） | LED 两类 + Longformer 两类 |
| **用 HF 集成版 Longformer** | `pretrain.py`（MLM 预训练） | 只用 `transformers`，不导入本地 longformer 包 |
| | `test_tpu.py`（TPU 冒烟） | 只用 `transformers` |
| **不碰模型** | `hp_preprocess.py`、`triviaqa_utils/*` | 无模型导入（纯数据预处理/评测） |

`scripts/cheatsheet.txt` 是这些脚本的「说明书」，值得通读一遍：第 1–21 行是编译 TVM 核的完整命令（4.4 会回来细讲），第 24 行起声明了 TriviaQA 的相关文件，第 45–52 行是训练命令。

#### 4.2.3 源码精读

**TriviaQA 微调脚本**直接从模块路径导入（不走门面）：

- [scripts/triviaqa.py:20-21](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/scripts/triviaqa.py#L20-L21) —— `from longformer.longformer import Longformer` 与 `from longformer.sliding_chunks import pad_to_window_size`。前者是完整模型（QA 任务在 `Longformer` 上加输出层），后者用于把输入补齐到窗口大小的整数倍。

**摘要微调脚本**则走包门面，两种写法在这里形成对照：

- [scripts/summarization.py:19-20](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/scripts/summarization.py#L19-L20) —— `from longformer import LongformerEncoderDecoderForConditionalGeneration, LongformerEncoderDecoderConfig`（经 `__init__.py` 门面）加上 `from longformer.sliding_chunks import pad_to_window_size`（门面没导出这个函数，必须走模块路径）。

**预训练脚本是地图上的「反直觉点」**——全仓库最重要的训练脚本之一，居然完全不导入本地 `longformer` 包：

- [scripts/pretrain.py:11-12](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/scripts/pretrain.py#L11-L12) —— 只从 `transformers` 导入 `AutoTokenizer`、`AutoModelForMaskedLM`。
- [scripts/pretrain.py:187](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/scripts/pretrain.py#L187) —— `self.model = AutoModelForMaskedLM.from_pretrained(args.model)`。因为 Longformer 已被合并进 huggingface/transformers（v2.11.0 起，README [README.md:31-36](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md#L31-L36) 有说明），`from_pretrained('allenai/longformer-base-4096')` 加载的就是 HF 那份实现。**本仓库的 `longformer` 包主要服务于微调与模型转换**，预训练流水线是在 HF 集成版上跑的。

**模型转换脚本**（BART→LED 手术刀）：

- [scripts/convert_bart_to_longformerencoderdecoder.py:10-11](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/scripts/convert_bart_to_longformerencoderdecoder.py#L10-L11) —— 从 `longformer.longformer_encoder_decoder` 导入 `LongformerSelfAttentionForBart`、`LongformerEncoderDecoderConfig`、`LongformerEncoderDecoderForConditionalGeneration` 三个名字。RoBERTa 版的对应物是 notebook `scripts/convert_model_to_long.ipynb`（无 import 可 grep，需用 Jupyter 打开阅读）。

**显存测量工具**同时用到两套模型，是依赖图上「扇出最大」的脚本：

- [scripts/mem_profiler.py:1-5](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/scripts/mem_profiler.py#L1-L5) —— 前两行导入 LED 两类，第 4–5 行导入 Longformer 两类。

**速查表**声明了 TriviaQA 的文件组织与训练命令：

- [scripts/cheatsheet.txt:24-27](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/scripts/cheatsheet.txt#L24-L27) —— 注明 `triviaqa.py` 是训练代码、`triviaqa_utils` 来自官方 TriviaQA 仓库的拷贝（保留全部答案以支持多答案评测）。
- [scripts/cheatsheet.txt:45-52](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/scripts/cheatsheet.txt#L45-L52) —— 完整训练命令：`python -m scripts.triviaqa --train_dataset ... --gpus 0,1,2,3 ... --max_seq_len 4096 ...`。注意 `python -m` 的写法——这要求你站在仓库根目录。

#### 4.2.4 代码实践：给 scripts/ 做分类审计

1. **实践目标**：独立验证 4.2.2 的分类表，特别是确认 `pretrain.py` 是「例外」。
2. **操作步骤**：在仓库根目录执行：

   ```bash
   # 列出 scripts/ 下所有脚本对 longformer 包的引用
   grep -rn "^from longformer\|^import longformer" scripts/ --include="*.py"

   # 再看 pretrain.py 与 test_tpu.py 的模型来源
   grep -n "from transformers import" scripts/pretrain.py scripts/test_tpu.py
   ```

3. **需要观察的现象**：命令 1 的输出只应覆盖 `triviaqa.py`、`summarization.py`、`convert_bart_to_longformerencoderdecoder.py`、`mem_profiler.py` 四个文件；`pretrain.py`、`test_tpu.py`、`hp_preprocess.py`、`triviaqa_utils/*` 全部缺席。命令 2 会显示这两个脚本只从 `transformers` 拿模型类。
4. **预期结果**：与 4.2.2 的表格完全一致。你可以在笔记里为每个脚本标注「本地包 / HF 集成版 / 无模型」三选一。
5. **进阶（待本地验证）**：装好依赖后运行 `python -m scripts.triviaqa --help`，观察参数列表（`--train_dataset`、`--max_seq_len`、`--doc_stride` 等），体会「这些脚本假设你站在仓库根目录、并且已经有 SQuAD 格式数据」。

#### 4.2.5 小练习与答案

**练习 1**：为什么 `scripts/` 不打进 pip 包？这样设计合理吗？

<details>
<summary>参考答案</summary>

`setup.py` 的 `packages` 只列了库本身（见 4.4.3）。脚本面向「复现论文的人」，需要 git clone 整个仓库、准备数据集、常配合多 GPU 集群；而 pip 包面向「使用模型的人」，只需要 `import longformer`。两类受众分开，安装体积也小。这是研究代码的常见做法（把可复用部分抽成包，把实验留在仓库里）。
</details>

**练习 2**：`python -m scripts.triviaqa` 为什么必须在仓库根目录执行？换个目录行不行？

<details>
<summary>参考答案</summary>

`triviaqa.py` 内部有 `from scripts.triviaqa_utils import evaluation_utils`（[scripts/triviaqa.py:13](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/scripts/triviaqa.py#L13)），用的是以 `scripts` 为顶层的绝对包名。`python -m` 会把当前目录加入 `sys.path`，只有在仓库根目录才能解析到 `scripts` 包。换目录会报 `ModuleNotFoundError: No module named 'scripts'`。（`import longformer` 同理也需要仓库根目录在 `sys.path` 里，除非你已 `pip install`。）
</details>

**练习 3**：如果你想把 `summarization.py` 挪到自己项目里改，import 需要注意什么？

<details>
<summary>参考答案</summary>

它导入两类东西：`from longformer import ...`（门面，`pip install` 后随处可用）和 `from longformer.sliding_chunks import pad_to_window_size`（同样来自已安装的包）。此外它还依赖 `nlp`、`rouge_score`、`pytorch_lightning` 等第三方库（见 [scripts/summarization.py:8-16](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/scripts/summarization.py#L8-L16)），这些都在 `requirements.txt` 里。也就是说只要环境装齐，`summarization.py` 对仓库根目录的依赖其实只来自 `python -m` 的启动方式与数据路径约定，import 本身不绑死仓库。
</details>

### 4.3 tests/ 测试

#### 4.3.1 概念说明

`tests/` 只有 4 个文件、不到 300 行，但它们是**依赖图上的叶子节点**——测试引用核心模块的方式直接告诉你「每个模块最值得信任的用法」是什么。本讲只看「谁测什么、要什么条件」；四个测试守护的具体不变量（数值等价、批一致性等）在 u3-l8 深入。

一个重要的环境事实：四个测试的**运行门槛天差地别**——一个完全离线可跑，一个要联网下载权重，一个的权重路径硬编码在 AI2 内部机器上，还有一个必须有 GPU。

#### 4.3.2 核心流程：测试 × 依赖 × 运行条件

| 测试 | 引用的核心模块 | 运行条件 |
|---|---|---|
| `test_var_global_attn.py` | `longformer.longformer`（仅 `LongformerSelfAttention` + `LongformerConfig`） | **最低**：CPU、离线、小配置随机权重 |
| `test_readme.py` | `longformer.longformer` + `longformer.sliding_chunks`（`pad_to_window_size`） | 需联网下载 `longformer-base-4096` 权重到 `/tmp` |
| `test_integration.py` | 同上 | 权重路径硬编码为 AI2 内部路径，机构外默认不可跑 |
| `test_sliding_chunks.py` | `longformer.diagonaled_mm_tvm` + `longformer.sliding_chunks` | 需要 GPU（对比 TVM 核与纯 PyTorch 实现） |

#### 4.3.3 源码精读

**最轻的测试**只 import 两个名字，也因此可以离线跑：

- [tests/test_var_global_attn.py:5](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/tests/test_var_global_attn.py#L5) —— `from longformer.longformer import LongformerSelfAttention, LongformerConfig`。它在 [tests/test_var_global_attn.py:29-38](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/tests/test_var_global_attn.py#L29-L38) 用 `LongformerConfig()` 现场构造一个小配置（`hidden_size=60`、3 头、`attention_window=[256]`、`sliding_chunks` 模式），再 `LongformerSelfAttention(config, layer_id=0)` 直接实例化注意力层——没有 tokenizer、没有预训练权重、没有网络。**这也是本手册大量实践任务的样板做法**。

**README 可用性测试**要下载 500MB 级的权重：

- [tests/test_readme.py:9-10](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/tests/test_readme.py#L9-L10) —— 导入 `Longformer`、`LongformerConfig` 与 `pad_to_window_size`。
- [tests/test_readme.py:15-24](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/tests/test_readme.py#L15-L24) —— `setUp` 从 S3 下载 `longformer-base-4096.tar.gz` 并解压到 `/tmp`，已存在则跳过。之后按 README 示例做推理。

**端到端测试**带着 AI2 内网的「胎记」：

- [tests/test_integration.py:3-4](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/tests/test_integration.py#L3-L4) —— 导入与 `test_readme.py` 相同的三样。
- [tests/test_integration.py:12-17](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/tests/test_integration.py#L12-L17) —— `from_pretrained` 的参数是硬编码路径 `/net/s3/s2-research/beltagy/longformer/model_release/...`。机构外复现需要先把权重放到这个路径，或自行改成下载逻辑。

**等价性测试**是唯一同时引用两种实现的测试：

- [tests/test_sliding_chunks.py:6-7](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/tests/test_sliding_chunks.py#L6-L7) —— 同时导入 `diagonaled_mm`（TVM 核，别名 `diagonaled_mm_tvm`）与 `sliding_chunks_matmul_qk/pv`。
- [tests/test_sliding_chunks.py:31](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/tests/test_sliding_chunks.py#L31) —— `device = 'cuda'`，直接宣判了它必须 GPU；第 47–50 行用 TVM 核算一遍、第 63–65 行用纯 PyTorch 算一遍，再 `allclose` 对比并计时。

#### 4.3.4 代码实践：跑通那个不需要任何下载的测试

1. **实践目标**：亲手运行门槛最低的 `test_var_global_attn.py`，并理解为什么其余三个测试在你机器上可能跑不起来。
2. **操作步骤**：
   - 先按 `requirements.txt` 准备环境（至少 `torch>=1.6.0` 和能提供 `transformers.modeling_roberta` 模块的 transformers 版本，官方推荐用 requirements 里指定的 ibeltagy 分叉）。
   - 在仓库根目录执行：

   ```bash
   python -m unittest tests.test_var_global_attn -v
   ```

   - 若提示找不到 `longformer` 包，说明你既没 `pip install .` 也没站在仓库根目录——`python -m` 会把当前目录放进 `sys.path`，两种解法任选其一。
3. **需要观察的现象**：测试会打印若干 `-inf` 相关的警告（fp16/掩码填充的正常提示），最后输出 `test_selfattention ... ok` 与 `Ran 1 test`。整个过程中**没有**任何网络请求、没有 tokenizer 下载、没有 `.so` 加载打印（因为 `sliding_chunks` 模式不需要 TVM 核）。
4. **预期结果**：`OK (1 test)`。这验证了：只依赖 `longformer.longformer` 一个模块的最小用法在 CPU 上是自洽的。
5. **待本地验证**：本实践依赖读者机器上已装好兼容的 torch/transformers，无法在讲义中断言一次通过；若 `unittest` 报 `ModuleNotFoundError: No module named 'tests'`，可改用 `PYTHONPATH=. python tests/test_var_global_attn.py`（利用文件末尾的 `unittest.main()`）。

#### 4.3.5 小练习与答案

**练习 1**：为什么 `test_var_global_attn.py` 敢完全不联网？

<details>
<summary>参考答案</summary>

因为它测的是 `LongformerSelfAttention` 这个**子层的数学性质**（batch 拆开算与合并算结果一致），不需要语言能力，也就不需要预训练权重——随机初始化的小配置即可（[tests/test_var_global_attn.py:29-38](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/tests/test_var_global_attn.py#L29-L38)）。这提示我们：**验证实现正确性 ≠ 验证模型效果**，前者永远可以用小配置离线做。
</details>

**练习 2**：`test_readme.py` 和 `test_integration.py` 的 import 一模一样，它们的区别在哪？

<details>
<summary>参考答案</summary>

模型与权重的获取方式：`test_readme.py` 在 `setUp` 里从 S3 自动下载（[tests/test_readme.py:15-24](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/tests/test_readme.py#L15-L24)）；`test_integration.py` 直接写死 AI2 内部文件系统路径（[tests/test_integration.py:12-17](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/tests/test_integration.py#L12-L17)），断言的是固定的输出总和 `76193.671875`。前者守「示例可用」，后者守「端到端数值不变」。
</details>

**练习 3**：如果机器没有 GPU，`test_sliding_chunks.py` 里的哪一半代码注定跑不了？你还能利用它做什么？

<details>
<summary>参考答案</summary>

TVM 那一半（[tests/test_sliding_chunks.py:47-50](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/tests/test_sliding_chunks.py#L47-L50)）——`device='cuda'` 在第 31 行写死，TVM 核也只支持 GPU。没 GPU 时它仍是一份高质量的**阅读材料**：告诉你滑窗注意力的标准三步流水线（`qk 乘法 → mask_invalid_locations → softmax → pv 乘法`）与等价断言的写法，u2-l12 会以它为蓝本写一个 CPU 版等价测试。
</details>

### 4.4 tvm/ 精简运行时与 setup.py 的打包清单

#### 4.4.1 概念说明

`tvm/` 目录最容易让初学者迷惑：它**不是** Longformer 的一部分，而是 [Apache TVM](https://tvm.apache.org/)（一个张量计算编译器）v0.6.0 运行时的**精简拷贝**——只保留「加载并调用一个已编译核」所需的最小 Python 绑定和一个 C++ 库，删掉了整套编译器。作者把它直接 vendored（第三方源码随仓库分发）进来的动机很朴素：

> TVM 正式版安装包巨大且版本迭代快；Longformer 用户只需要「跑」这个核，不需要「编」它。所以仓库带着一份 400KB 级的运行时，让 `pip install` 一步到位。

与之配套，根目录的 `tvm_docker` 是一个 Dockerfile（CUDA 10 + LLVM 的编译环境），**只有**想重新编译核的人才需要它（见 [scripts/cheatsheet.txt:1-21](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/scripts/cheatsheet.txt#L1-L21) 的流程）。

本模块同时回答本讲的第三个学习目标：`setup.py` 到底打包了什么、`.so` 落到哪。

#### 4.4.2 核心流程：一个 `.so` 的完整生命周期

```text
【编译期】（可选，大多数用户跳过）
  tvm_docker 环境 + 完整版 TVM v0.6.0
        │  DiagonaledMM._get_function('float32', 'cuda') 触发
        ▼
  _compile_function: tvm.compute/schedule/build 生成 CUDA 核
        │  _save_compiled_function
        ▼
  longformer/lib/lib_diagonaled_mm_float32_cuda.so   ←—— 提交进 git 仓库

【安装期】
  pip install . （setup.py）
        │  packages + package_data
        ▼
  site-packages/longformer/lib/lib_diagonaled_mm_float32_cuda.so
  site-packages/tvm/libtvm_runtime.so

【运行期】（config.attention_mode == 'tvm' 时才走到）
  LongformerSelfAttention.forward
        ▼
  diagonaled_mm = DiagonaledMM.apply → forward → _diagonaled_mm
        ▼
  _get_function(dtype, device)      # 按 (dtype, device) 查缓存字典
        ▼  未命中
  _load_compiled_function            # 在 5 个候选目录里找 .so
        ▼  命中
  tvm.module.load(.so)               # 经 FFI 调 libtvm_runtime.so 完成 dlopen
        ▼
  dlpack.to_pytorch_func             # 包装成可直接吃 torch.Tensor 的函数
        ▼
  存入 DiagonaledMM.function_dict    # 下次调用直接复用
```

注意惰性边界：**`import longformer` 什么都不加载**；只有当前向真的走到 `tvm` 模式、且首次调用 `diagonaled_mm` 时，上面的加载链才会执行。这就是 CPU 用户（`sliding_chunks` 模式）完全无感的原因。

#### 4.4.3 源码精读

**setup.py 是整个分发策略的锚点**：

- [setup.py:6-7](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/setup.py#L6-L7) —— 直接读 `requirements.txt` 拼出 `install_requires`，所以依赖清单只有一份真相来源。
- [setup.py:13](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/setup.py#L13) —— `packages=['longformer', 'longformer.lib', 'tvm', 'tvm._ffi', 'tvm._ffi._ctypes', 'tvm.contrib']`：核心包、它的二进制目录、以及精简 TVM 运行时的四个子包。**`scripts` 与 `tests` 都不在列表里**——它们不随 pip 分发。
- [setup.py:14](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/setup.py#L14) —— `package_data={'tvm': ['*.so'], 'longformer': ['lib/*.so']}`：声明两个包里的二进制。安装后的落点因此唯一确定：

  | 仓库里的路径 | pip install 后的路径 |
  |---|---|
  | `longformer/lib/lib_diagonaled_mm_float32_cuda.so` | `<site-packages>/longformer/lib/lib_diagonaled_mm_float32_cuda.so` |
  | `tvm/libtvm_runtime.so` | `<site-packages>/tvm/libtvm_runtime.so` |

- [setup.py:16](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/setup.py#L16) —— `install_requires=required`。结合 [requirements.txt:1-3](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/requirements.txt#L1-L3)：分叉版 transformers（`longformer_encoder_decoder` 分支）、分叉版 pytorch-lightning（`v0.8.5_fixes`）、`torch>=1.6.0`，以及 `nlp`、`rouge_score` 等任务侧依赖。README 的安装方式正是从 GitHub 直接 pip 安装本仓库（[README.md:61-68](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md#L61-L68)）。

**加载链的第一站：找文件**。核的查找逻辑在 `_load_compiled_function`：

- [longformer/diagonaled_mm_tvm.py:125-135](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/diagonaled_mm_tvm.py#L125-L135) —— `current_dir` 取 `diagonaled_mm_tvm.py` 所在目录，然后按 `['../../', '../', './', f'{current_dir}/', f'{current_dir}/../']` 的顺序拼上 `longformer/lib/lib_diagonaled_mm_{dtype}_{device}.so` 找第一个存在的。注意文件名本身含 `longformer/lib/` 前缀，所以候选目录其实是「`longformer/lib/` 的父目录」。两个典型场景：
  - **在仓库根目录跑**：`./` + `longformer/lib/...` 命中源码树里的二进制；
  - **pip 安装后随处跑**：`current_dir` = `<site-packages>/longformer`，于是 `{current_dir}/../` = `<site-packages>/`，拼上 `longformer/lib/...` 正好命中安装好的二进制。
- [longformer/diagonaled_mm_tvm.py:126](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/diagonaled_mm_tvm.py#L126) —— `from tvm.module import load`。注释明说：这里用的可以是仓库自带的**小运行时**，不需要完整 TVM。这是 `tvm/` 目录存在的意义。

**找不到就现场编译**（编译路径，供读者对照 cheatsheet）：

- [longformer/diagonaled_mm_tvm.py:24-25](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/diagonaled_mm_tvm.py#L24-L25) —— `import tvm` 与 `from tvm.contrib import nvcc` 都写在函数体内部，注释解释了原因：**万一用户不需要编译，就不要在模块顶部背上完整 TVM 这个大依赖**。这也是 `tvm/`（精简运行时）与完整 TVM 库可以同名共存的技术基础。
- [longformer/diagonaled_mm_tvm.py:119-122](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/diagonaled_mm_tvm.py#L119-L122) —— `_save_compiled_function` 把新核 `export_library` 到（相对当前目录的）`longformer/lib/`——所以编译时必须站在仓库根目录，cheatsheet 的流程也是这么设计的。

**加载与缓存**：

- [longformer/diagonaled_mm_tvm.py:138-153](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/diagonaled_mm_tvm.py#L138-L153) —— `_get_function` 是总调度：先查 `function_dict` 缓存（第 142 行，按 `(dtype, device)` 为键）；未命中则 `_load_compiled_function` 从磁盘找；找不到才编译并保存；第 149–150 行用 `tvm.contrib.dlpack` 的 `to_pytorch_func` 把 TVM 函数包成接受 `torch.Tensor` 的普通函数，最后塞回缓存。整个进程只会加载一次。
- [longformer/diagonaled_mm_tvm.py:191](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/diagonaled_mm_tvm.py#L191) —— 真正的调用点在 `_diagonaled_mm` 内部——前向执行到这里才触发 `_get_function`，这就是 4.4.2 说的惰性边界。而模块级的 `diagonaled_mm = DiagonaledMM.apply`（[diagonaled_mm_tvm.py:327](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/diagonaled_mm_tvm.py#L327)）只是个转发别名。

**精简运行时内部的三站**：

- [tvm/_ffi/libinfo.py:106-116](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/tvm/_ffi/libinfo.py#L106-L116) —— `libinfo` 按平台拼出候选文件名，Linux 下找 `libtvm.so`（完整库）或 `libtvm_runtime.so`（运行时库，[第 116 行](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/tvm/_ffi/libinfo.py#L116)）。仓库只带了后者，`import tvm` 时由 FFI 自动 dlopen 它。
- [tvm/module.py:229-263](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/tvm/module.py#L229-L263) —— `load(path)` 把 `.so` 加载为 TVM Module（内部经 `_LoadFromFile` 调 C++ 运行时）。`_load_compiled_function` 用的就是它。
- [tvm/contrib/dlpack.py:44-59](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/tvm/contrib/dlpack.py#L44-L59) —— `to_pytorch_func` 通过 DLPack 协议（张量的零拷贝跨框架交换标准）把 `torch.Tensor` 直接喂给 TVM 函数，省掉任何数据拷贝。

**重新编译的官方姿势**（选读）：

- [scripts/cheatsheet.txt:17-21](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/scripts/cheatsheet.txt#L17-L21) —— 流程五步：克隆完整 TVM v0.6.0 → 起编译环境 → `mv tvm tvm_runtime`（**把精简运行时改名让位，避免与完整 TVM 包同名冲突**——这是整个仓库最「黑客」的一步）→ `rm longformer/lib/*` 清掉旧核 → `python3 -c "from longformer.diagonaled_mm_tvm import *; DiagonaledMM._get_function('float32', 'cuda')"` 触发编译并落盘 → 改名改回来。README 也明确说明：核只支持 GPU + Linux（[README.md:122-124](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md#L122-L124)），普通用户无需编译。

#### 4.4.4 代码实践：追踪 `.so` 的查找路径与惰性加载

1. **实践目标**：亲手推演「两种运行场景下二进制从哪里被找到」，并验证「导入不加载」。
2. **操作步骤**：
   - 看两个二进制的实际大小（仓库根目录，只读命令）：

   ```bash
   ls -lh longformer/lib/ tvm/libtvm_runtime.so
   ```

   - 对照 [diagonaled_mm_tvm.py:129](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/diagonaled_mm_tvm.py#L129) 的候选目录列表，在纸上填表：设 `current_dir` 分别为 `<仓库根>/longformer`（源码运行）与 `<site-packages>/longformer`（pip 安装后），把 5 个候选目录逐一展开成绝对路径，标出哪个候选会命中、其余为什么落空。
   - 验证惰性加载（需已装 torch + transformers）：

   ```bash
   python -c "from longformer.diagonaled_mm_tvm import mask_invalid_locations; print('import done, no .so loaded')"
   ```

3. **需要观察的现象**：
   - `ls` 会看到 `lib_diagonaled_mm_float32_cuda.so` 与 `libtvm_runtime.so`，两者都是几百 KB 量级；
   - python 命令**不会**打印 `Loading tvm binary from: ...`（这行打印只在 `_load_compiled_function` 找到文件时出现，见 [diagonaled_mm_tvm.py:133](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/diagonaled_mm_tvm.py#L133)）。
4. **预期结果**：候选目录展开后，源码场景由 `'./'` 命中、pip 场景由 `f'{current_dir}/../'` 命中；惰性加载验证输出 `import done, no .so loaded`，证明 import 与核加载解耦。
5. **待本地验证**：python 命令依赖读者的环境（torch/transformers 可导入）；`ls` 与填表部分在任何环境都能完成。

#### 4.4.5 小练习与答案

**练习 1**：`setup.py` 的 `package_data` 如果漏写 `'longformer': ['lib/*.so']`，会发生什么？

<details>
<summary>参考答案</summary>

pip 安装后的 `site-packages/longformer/lib/` 里将没有二进制。此时用 `tvm` 模式的用户在 `_load_compiled_function` 的 5 个候选目录都找不到文件，代码会走「未找到 → 打印 `Tvm binary not found. Compiling ...` → 现场编译」的兜底路径（[diagonaled_mm_tvm.py:143-147](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/diagonaled_mm_tvm.py#L143-L147)），而这要求装了完整版 TVM——普通用户大概率失败。声明 `package_data` 是「二进制随包分发」的关键一步。
</details>

**练习 2**：为什么 `tvm/` 必须出现在 `setup.py` 的 `packages` 里？它又不是 Longformer 的代码。

<details>
<summary>参考答案</summary>

因为 `diagonaled_mm_tvm.py` 的加载链写的是 `from tvm.module import load`（[diagonaled_mm_tvm.py:126](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/diagonaled_mm_tvm.py#L126)）——它需要一个叫 `tvm` 的 Python 包。要么用户自己装完整 TVM（巨大且版本敏感），要么仓库自带精简运行时并把它装进 `site-packages`。作者选了后者，`tvm/` 目录因此既是仓库源码的一部分，也是被分发的「运行时依赖」。
</details>

**练习 3**：cheatsheet 里为什么要先 `mv tvm tvm_runtime` 再编译，编译完再改回来？

<details>
<summary>参考答案</summary>

编译需要**完整版** TVM（`import tvm` 要拿到编译器），而仓库自带的精简 `tvm/` 包与它同名。Python 的包查找按 `sys.path` 顺序解析，仓库根目录的 `tvm/` 会遮蔽（shadow）完整 TVM。改名让位、编译完恢复，是一种朴素但有效的 vendor 包冲突 workaround（[scripts/cheatsheet.txt:17-21](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/scripts/cheatsheet.txt#L17-L21)）。
</details>

## 5. 综合实践

**任务：产出一份属于你自己的「Longformer 仓库地图」笔记**（本讲实践任务的总装，建议存到你自己的笔记目录，不要写进仓库）。

笔记需要包含三份产出：

**产出 A：模块依赖图**。用 4.1.2 的图为底稿，但要求每条边都附上你亲手运行下述命令得到的证据行号（文件:行号）：

```bash
grep -rn "^from longformer\|^import longformer" longformer/ scripts/ tests/ --include="*.py"
```

在图上额外标注：`diagonaled_mm_tvm.py → tvm/` 这条边是**惰性**的（用 4.4.4 的实验结果作为证据）。

**产出 B：「脚本/测试 × 核心模块」引用表**。对 `scripts/` 与 `tests/` 下每个 Python 文件，列出它引用了 `longformer` 包的哪些模块、哪些名字（一个都没引用的也要列出来并注明原因，例如 `pretrain.py` 用的是 HF 集成版、`triviaqa_utils/` 是纯数据工具）。

**产出 C：`.so` 安装位置说明**。回答两个问题，要求引用 `setup.py` 的具体行号作为依据：

1. `longformer/lib/*.so` 与 `tvm/libtvm_runtime.so` 在 `pip install .` 之后分别落在 `site-packages` 下的什么路径？
2. 安装后的运行时，`_load_compiled_function` 的 5 个候选目录中**哪一个**负责命中二进制？为什么源码树运行时命中的是另一个？

**自查清单**（先遮住讲义正文再核对）：

- [ ] 图上有 `__init__.py → longformer.py / longformer_encoder_decoder.py` 两条门面边；
- [ ] 图上有 `longformer.py → sliding_chunks.py / diagonaled_mm_tvm.py` 两条实现边；
- [ ] 图上有 `sliding_chunks.py → diagonaled_mm_tvm.py`（仅 `mask_invalid_locations`）这条容易漏的边；
- [ ] 图上有 `longformer_encoder_decoder.py → longformer.py`（仅 `LongformerSelfAttention`）边；
- [ ] `scripts`、`tests` 两个目录被标注「不进 pip 包」；
- [ ] 两个 `.so` 的安装路径都写对了；
- [ ] 你能口头说出 `pretrain.py` 为什么是例外。

**可选加分项（待本地验证）**：在有 GPU 的机器上按 [scripts/cheatsheet.txt:1-21](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/scripts/cheatsheet.txt#L1-L21) 用 `tvm_docker` 重新编译一次 float32 核，观察 `longformer/lib/` 下文件的时间戳与（可能的）大小变化——这会让你对「编译期 → 安装期 → 运行期」三段式有肌肉记忆。

## 6. 本讲小结

- 仓库四个主角目录分工明确：`longformer/` 是**会被 pip 安装的库**（4 个源文件 + 预编译核），`scripts/` 是**训练与转换脚本**（要 git clone），`tests/` 是**四道不同门槛的防线**，`tvm/` 是**为了分发而 vendored 的精简 TVM 运行时**。
- 核心依赖链只四条边：`longformer.py → sliding_chunks.py + diagonaled_mm_tvm.py`、`sliding_chunks.py → diagonaled_mm_tvm.py`（只为 `mask_invalid_locations`）、`longformer_encoder_decoder.py → longformer.py`（复用 `LongformerSelfAttention`），全部可由一条 grep 命令验证。
- `setup.py` 用 `packages` 装 Python 包、用 `package_data` 携带两个二进制：核装到 `<site-packages>/longformer/lib/`，TVM 运行时装到 `<site-packages>/tvm/`；`scripts/` 与 `tests/` 一律不装。
- 二进制核的查找靠 5 个候选目录兜底：源码运行命中 `'./'`，pip 安装后命中 `'{current_dir}/../'`；找到后经 `tvm.module.load` + DLPack 包装成 PyTorch 函数并按 `(dtype, device)` 缓存。
- TVM 相关的一切都是**惰性**的：import 不加载、只有 `tvm` 模式首次前向才触发加载链，找不到核才会要求完整 TVM 现场编译（`tvm_docker` 环境按 cheatsheet 操作）。
- 地图上有个重要例外：`scripts/pretrain.py` 不导入本地包，预训练用的是 HF transformers 里集成版的 Longformer。

## 7. 下一步学习建议

下一讲（u1-l4「第一次推理」）将把你在本讲建立的地图用起来：在 CPU 上跑通 README 的推理示例，逐行理解 `attention_mask` 的 0/1/2 语义与 `pad_to_window_size` 的必要性。在那之前，建议你：

1. 通读一遍 [README.md:55-107](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md#L55-L107) 的 How to use 部分，把示例代码里出现的每个名字（`LongformerConfig`、`pad_to_window_size`、`attention_mask`…）对照本讲的地图找到它的家。
2. 花十分钟浏览 [longformer/longformer.py:55-86](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L55-L86) 的 `LongformerSelfAttention.__init__`——只看它创建了哪些子模块（六组 `nn.Linear` 投影：本地三组 + 全局三组），不求看懂，为 u2 单元的精读混个眼熟。
3. 完成第 5 节的仓库地图笔记——u2 单元开始后，这张图会成为你每次迷路时的救生索。
