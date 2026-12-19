# Longformer 项目总览：它是什么、为什么存在

> 学习阶段：入门 · 本讲是整本手册的第 1 讲，不要求你预先了解这个项目，只需要对 Transformer 有最基本的印象。

## 1. 本讲目标

读完本讲，你应该能够：

1. 用自己的话说出 **Longformer** 和 **LongformerEncoderDecoder（LED）** 分别是什么、各自解决什么问题、分别基于哪个 HuggingFace 预训练模型改造而来。
2. 看懂本项目的依赖生态：为什么 `requirements.txt` 指向 `ibeltagy` 的 transformers / pytorch-lightning **分叉（fork）** 而不是官方发布版，`torch>=1.6.0` 意味着什么，以及 TVM 运行时和预编译的 `.so` 算子在本项目中扮演什么角色。
3. 说出 `longformer` 包通过 `__init__.py` 导出的 5 个核心类，以及 4 种 `attention_mode` 各自的用途与限制。

本讲刻意**不深入**注意力算法的数学细节（那是第 2 讲和整个第二单元的事），先把项目当成一个「黑盒产品」来认识：它是什么、依赖谁、对外提供什么接口。

## 2. 前置知识

本讲只需要以下几块基础，不熟悉的术语都在这里解释：

- **Transformer 与自注意力（self-attention）**：现代预训练语言模型的核心构件。自注意力让序列中每个 token 都能「看到」序列里所有其他 token，从而建立起长距离依赖。代价是计算量和显存开销随序列长度 \( n \) 呈平方增长：注意力矩阵本身就是一个 \( n \times n \) 的表。当 \( n = 4096 \)（Longformer 的典型输入长度）时，仅一层的注意力矩阵就有 1600 多万个元素——这正是本项目要解决的问题。
- **预训练模型（pretrained model）**：先在海量无标注文本上训练一个通用模型（如 BERT、RoBERTa、BART），再在具体任务上微调。Longformer 的策略不是从零训练，而是**改造现成的 RoBERTa**，这叫「模型手术」，我们在本讲只了解结论，细节在第 3 单元展开。
- **fork（分叉）**：把别人的 Git 仓库复制一份，在自己的副本上打补丁。本项目为了实现 Longformer 所需的功能， forks 了 HuggingFace 的 `transformers` 库和 `pytorch-lightning` 库，并要求通过 Git 直接安装这些分叉版本。
- **TVM**：一个深度学习编译器框架，可以把用 Python 描述的算子编译成高效的 CUDA（GPU）代码。本项目用它编译了一个滑动窗口注意力的自定义 CUDA 核，产物是 `.so` 动态链接库（Linux 下的编译产物，可以理解为「可被 Python 直接加载的二进制插件」）。
- **pip + Git 依赖**：`pip install git+https://...` 表示直接从某个 Git 仓库（甚至某个分支）安装 Python 包，而不是从 PyPI 官方仓库安装发布版。

## 3. 本讲源码地图

本讲涉及的关键文件如下（全部位于仓库根目录下）：

| 文件 | 作用 |
| --- | --- |
| [README.md](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md) | 项目门面：定位说明、安装方法、推理示例、预训练模型下载、已知问题与论文引用 |
| [requirements.txt](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/requirements.txt) | 依赖清单：两个 Git 分叉、torch 版本约束、训练脚本用到的工具库 |
| [setup.py](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/setup.py) | 打包配置：声明安装哪些 Python 包、把哪些 `.so` 二进制打进包里 |
| [longformer/__init__.py](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/__init__.py) | 包的导出入口：`import longformer` 时能拿到哪些名字 |
| [longformer/longformer.py](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py) | 核心模型文件：`Longformer`、`LongformerForMaskedLM`、`LongformerConfig` 与滑动窗口注意力的 PyTorch 实现（本讲只看类定义部分） |
| [longformer/longformer_encoder_decoder.py](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer_encoder_decoder.py) | LED 模型文件：把 Longformer 编码器装进 BART（本讲只看类定义部分） |

辅助阅读（不精读，仅用于实践环节交叉验证）：

- [scripts/cheatsheet.txt](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/scripts/cheatsheet.txt)：TVM CUDA 核的编译说明。
- [scripts/summarization.py](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/scripts/summarization.py)：LED 的使用示例脚本（验证 `nlp`、`rouge_score` 两个依赖的用途）。

## 4. 核心概念与源码讲解

本讲拆成 3 个最小模块：

1. 项目定位与论文背景——Longformer 和 LED 是什么。
2. 依赖与环境——分叉的 transformers / pytorch-lightning、torch 版本与 TVM 运行时。
3. `longformer` 包的导出接口——5 个核心类与 4 种 `attention_mode`。

### 4.1 项目定位与论文背景

#### 4.1.1 概念说明

**Longformer** 是一个面向长文档的预训练 Transformer 模型。普通 Transformer 的自注意力让每个 token 看全序列，复杂度是 \( O(n^2 \cdot d) \)（\( n \) 是序列长度，\( d \) 是隐向量维度），所以 BERT/RoBERTa 这类模型通常只能处理 512 个 token 左右；而论文、合同、代码库这类真实文档动辄几千上万个 token，只能靠截断或滑窗切片来勉强塞进模型，信息损失严重。

Longformer 的解法是把「全注意力」替换成两种注意力的组合：

- **滑动窗口注意力（sliding window attention）**：每个 token 只关注左右两侧各 \( w \) 个邻居，复杂度降为 \( O(n \cdot w \cdot d) \)，\( w \) 是常数，所以对 \( n \) 是线性的。
- **全局注意力（global attention）**：少数关键 token（比如分类任务的 `<s>`、问答任务的问题词）额外与全序列双向互相关注，负责汇总和广播全局信息。

这两者的具体数学形式和实现技巧是后续几讲的主角，这里只需要记住口诀：**「局部滑窗 + 少量全局」**。

**LongformerEncoderDecoder（LED）** 则是 Longformer 的 seq2seq 版本：编码器一侧用 Longformer 的长文本注意力，解码器一侧保持 BART 原样。它面向摘要这类「长输入、短输出」的生成任务，配合梯度检查点与 fp16，在 48GB 显存的 GPU 上输入最长可达 16K token。

项目对应的论文是 *Longformer: The Long-Document Transformer*（Beltagy、Peters、Cohan，arXiv:2004.05150）。

#### 4.1.2 核心流程

从「问题 → 方案 → 产品形态」的角度，本项目的演进逻辑是：

```text
问题：n² 自注意力撑不起长文档（4096+ token）
  ↓
方案：滑动窗口 O(n·w) + 少量全局注意力 token
  ↓
实现：三种滑动窗口注意力实现
      · tvm 自定义 CUDA 核（最快，仅 GPU/Linux）
      · sliding_chunks 纯 PyTorch（CPU/TPU/fp16 可用，方便微调）
      · sliding_chunks_no_overlap（更快的变体）
  ↓
产品：longformer-base/large-4096（RoBERTa 改造）
      + led-base/large-16384（BART 改造）
```

注意力复杂度对比（直观感受即可）：

\[ \text{全注意力} = O(n^2), \quad \text{Longformer} = O(n \cdot w), \quad w \ll n \]

例如 \( n = 4096 \)、每侧窗口 \( w = 512 \) 时，注意力连接数从约 \( 4096^2 \approx 1.7 \times 10^7 \) 降到 \( 4096 \times 1024 \approx 4.2 \times 10^6 \)，差了 4 倍多；序列越长差距越大。

#### 4.1.3 源码精读

项目的自我定位写在 README 的第一、二行：

> [README.md:L1-L2](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md#L1-L2) — README 开篇即声明：`Longformer` 与 `LongformerEncoderDecoder (LED)` 都是面向长文档的预训练 Transformer 模型。这句话就是全项目的「一句话说明书」。

LED 的发布说明（2020 年 12 月加入）：

> [README.md:L4-L6](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md#L4-L6) — 介绍 LED 支持长输入的 seq2seq 任务；配合梯度检查点、fp16 和 48GB GPU，输入可达 16K token。注意这里出现了两个后面反复出现的关键词：**gradient checkpointing（梯度检查点，一种用时间换显存的技术）** 和 **fp16（半精度浮点，显存减半）**。

> [README.md:L8-L12](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md#L8-L12) — 给出两个 LED 预训练权重（`led-base-16384`、`led-large-16384`）的下载地址，并指明 `scripts/summarization.py` 是 LED 的用法示例。

Longformer 本体（编码器模型）的下载地址：

> [README.md:L57-L59](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md#L57-L59) — `longformer-base-4096` 与 `longformer-large-4096` 两个预训练模型；名字后缀 `4096` 表示位置嵌入支持的最大序列长度。

「从 RoBERTa 改造而来」的官方出处：

> [README.md:L109-L111](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md#L109-L111) — 说明 `scripts/convert_model_to_long.ipynb` 演示了从 RoBERTa checkpoint 出发训练 Longformer 的完整流程，同样的流程可以把其他预训练模型改造成「long 版本」。这解释了为什么本项目代码大量继承 HuggingFace 的 RoBERTa 实现（下文 4.3.3 会看到）。

论文引用：

> [README.md:L132-L142](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md#L132-L142) — BibTeX 引用 *Longformer: The Long-Document Transformer*（arXiv:2004.05150）。想深入了解设计动机的读者可以直接读这篇论文，但本手册会带你把论文里的思想逐行落到源码上。

#### 4.1.4 代码实践

**实践 1：为项目写一张「产品名片」**

1. **实践目标**：不依赖别人转述，直接从 README 提取项目的定位信息。
2. **操作步骤**：
   - 通读 [README.md](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md) 全文，重点看开头的新闻公告（New December 1st / New July 23rd / New June 29th / New June 2nd / New April 27th 五段）。
   - 用三行话写下：① Longformer 是什么、基于什么模型改造；② LED 是什么、和 Longformer 的区别；③ 项目一共发布了几个预训练权重。
3. **需要观察的现象**：README 是按「时间倒序的新闻公告 + How to use」组织的，越靠前的公告越新（LED 是 2020 年 12 月才加入的）。
4. **预期结果**：你应该能填出下表（参考答案已给出）：

   | 模型 | 基座模型 | 任务形态 | 预训练权重 | 最大长度 |
   | --- | --- | --- | --- | --- |
   | Longformer | RoBERTa | 纯编码器 | longformer-base/large-4096 | 4096 |
   | LED | BART | 编码器-解码器 | led-base/large-16384 | 16384 |

5. 无需运行任何代码，纯阅读即可完成。

#### 4.1.5 小练习与答案

**练习 1**：RoBERTa/BERT 这类模型通常只支持 512 token 的输入，根本原因是什么？

**答案**：自注意力矩阵的大小是 \( n \times n \)，复杂度 \( O(n^2) \)；同时位置嵌入表也只训练到最大长度。序列一长，显存和计算量都平方级爆炸。Longformer 用滑动窗口把复杂度降到 \( O(n \cdot w) \)，并用位置嵌入扩容解决后者。

**练习 2**：LED 的解码器为什么不需要换成滑动窗口注意力？

**答案**：LED 面向的任务（如摘要）输入很长但**输出较短**（几百到一两千 token），解码器的自注意力作用在输出序列上，\( n^2 \) 开销可以接受；此外解码器注意力是因果（autoregressive）的，换成滑动窗口反而不自然。所以 LED 只动了编码器（见 4.3.3 的源码佐证）。

**练习 3**：README 里提到的「gradient checkpointing」解决的是速度问题还是显存问题？

**答案**：显存问题。参见 [README.md:L20-L27](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md#L20-L27)「Gradient checkpointing reduces memory by 5x」——它通过在反向传播时重算中间激活来省显存，代价是额外的计算时间。

### 4.2 依赖与环境：transformers / pytorch-lightning 分叉与 TVM 运行时

#### 4.2.1 概念说明

打开 [requirements.txt](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/requirements.txt) 会发现它和普通项目很不一样：**两个核心依赖都直接指向 GitHub 上某个人（ibeltagy，即 Longformer 的第一作者 Iz Beltagy）的仓库分支**，而不是 PyPI 官方发布版。

这是理解本项目的第一道门槛。HuggingFace `transformers` 是一个快速迭代的库，2020 年 Longformer 发布时，Longformer 所需的两个关键能力还没进入（或未按所需方式进入）官方版：

1. **gradient checkpointing**（配合上面提到的 5 倍显存优化）；
2. **允许输入和输出使用不同的最大序列长度**——这对 LED 至关重要：编码器要吃 16K token，解码器输出的位置嵌入只需 1K。

于是作者 forks 了 `transformers` 和 `pytorch-lightning`，把补丁打在自己的分支里，并让 `requirements.txt` 固定指向这两个分支。这也解释了为什么**这个 2020 年的仓库不能简单地用现代版本的 transformers 跑起来**——学习时建议按 requirements 装一套独立环境。

其余依赖各司其职：`torch>=1.6.0` 是 PyTorch 版本下限（`v1.6` 引入了本项目用到的 fp16/AMP 等能力）；`tensorboardX`、`test-tube==0.7.5` 是 pytorch-lightning 0.8.x 生态的日志后端（`scripts/pretrain.py` 中 `TestTubeLogger` 依赖它）；`nlp` 是早期 HuggingFace 数据集库（`summarization.py` 用它加载 arXiv/ PubMed 摘要数据）；`rouge_score` 用于摘要任务的 ROUGE 评测。

另外，本项目还内置了两类二进制产物：

- `longformer/lib/lib_diagonaled_mm_float32_cuda.so`：TVM 编译出的滑动窗口注意力 CUDA 核（`tvm` 模式的发动机）；
- `tvm/` 目录下的 `libtvm_runtime.so` 及少量 Python 包装：一个**精简版 TVM 运行时**，让用户不必安装完整的 TVM 也能加载上面的 CUDA 核。

#### 4.2.2 核心流程

`pip install git+https://github.com/allenai/longformer.git`（README 的推荐安装方式）之后发生的事：

```text
pip 从 GitHub 拉取 allenai/longformer 仓库
  ↓
执行 setup.py：
  · packages 打进：longformer、longformer.lib、tvm、tvm._ffi、tvm._ffi._ctypes、tvm.contrib
  · package_data 打进：longformer/lib/*.so 与 tvm/*.so（二进制算子）
  · install_requires 逐条安装 requirements.txt 里的依赖
       ├─ transformers   → 指向 ibeltagy 分叉的 longformer_encoder_decoder 分支
       ├─ pytorch-lightning → 指向 ibeltagy 分叉的 v0.8.5_fixes 分支
       └─ torch>=1.6.0、tensorboardX、test-tube、nlp、rouge_score → 走 PyPI
  ↓
此后 `import longformer` 即可直接使用（tvm 模式需 GPU + Linux）
```

#### 4.2.3 源码精读

依赖清单全文只有 7 行，信息密度很高：

> [requirements.txt:L1-L7](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/requirements.txt#L1-L7) — 两条 Git 直装依赖（第 1、2 行指定了「仓库 URL @ 分支名」），加上 `torch>=1.6.0` 与四个工具库。注意 `@longformer_encoder_decoder` 和 `@v0.8.5_fixes` 都是分支名。

作者在 README 中明确解释了为什么必须用这个 transformers 分叉：

> [README.md:L10](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md#L10) — 原文说明：requirements.txt 指定的 fork **增加了梯度检查点支持，并允许输入与输出使用不同的最大序列长度**。这正是官方版当时做不到的两点。

> [README.md:L15-L17](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md#L15-L17) — 补充背景：2020 年 7 月官方 transformers 被发现存在严重的性能退化问题（后由 PR #5811 修复），当时要么用不支持梯度检查点的旧 release v2.11.0，要么用 master/分叉版。这段历史进一步解释了「为什么不装官方版」。

安装步骤与环境要求：

> [README.md:L61-L68](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md#L61-L68) — 官方推荐：conda 建 Python 3.7 环境 + cudatoolkit 10.0，再 `pip install git+https://github.com/allenai/longformer.git`。

`setup.py` 揭示了包里藏着的二进制：

> [setup.py:L10-L17](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/setup.py#L10-L17) — 打包 `longformer`、`longformer.lib`（放 `.so` CUDA 核）、以及精简 TVM 运行时的几个子包；`package_data` 声明 `longformer/lib/*.so` 和 `tvm/*.so` 随包分发。也就是说，**装完这个包，你本机就带着一个预编译好的自定义 CUDA 算子**，不需要自己编译（除非环境特殊，见下一条）。

TVM CUDA 核的平台限制与重新编译入口：

> [README.md:L120-L124](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md#L120-L124) — 说明该核只在 GPU + Linux 上可用（测试环境：Ubuntu、Python 3.7、CUDA10、PyTorch ≥ 1.2.0）；仓库已内置编译好的二进制，多数用户无需编译。

> [scripts/cheatsheet.txt:L1-L21](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/scripts/cheatsheet.txt#L1-L21) — 需要自己编译时的完整步骤：clone apache/incubator-tvm 的 v0.6.0，用 `tvm_docker` 构建编译镜像，在容器内触发编译并生成新的 `.so`。第 17 行还提醒：编译前要把本仓库自带的精简 `tvm` 运行时目录改名，避免与完整 TVM 库冲突——这个小细节证明了 `tvm/` 目录确实是「自家魔改的精简运行时」。

四个「小众」依赖的真实用适数据（供交叉验证）：

> [scripts/pretrain.py:L17](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/scripts/pretrain.py#L17) — `from pytorch_lightning.logging.test_tube import TestTubeLogger`：`test-tube==0.7.5` 服务于预训练脚本的日志。

> [scripts/summarization.py:L10-L11](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/scripts/summarization.py#L10-L11) — `import nlp` 与 `from rouge_score import rouge_scorer`：摘要脚本的数据加载与评测依赖。requirements.txt 里每个包都能在源码里找到消费方，没有「僵尸依赖」。

#### 4.2.4 代码实践

**实践 2：依赖考古——给 requirements.txt 的每一行找到「消费者」**

1. **实践目标**：证明 requirements.txt 里的每个依赖都被项目真实使用，并理解两条 Git 分叉依赖的含义。
2. **操作步骤**：
   - 逐行阅读 [requirements.txt](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/requirements.txt)。
   - 在仓库中搜索每个包的 `import` 位置（用 IDE 全局搜索或 `grep -rn`），确认「谁在用它」。`nlp`、`rouge_score`、`test_tube` 的消费方上文已给出，请自己再搜一遍验证。
   - 把结果整理成一张「依赖 → 消费文件」对照表。
3. **需要观察的现象**：两条 Git 分叉依赖（`ibeltagy/transformers@longformer_encoder_decoder`、`ibeltagy/pytorch-lightning@v0.8.5_fixes`）在仓库内的 `import` 语句里看不出任何异常——代码里就是普通的 `from transformers...`、`import pytorch_lightning`。**分叉的痕迹只存在于安装来源，不存在于调用方式**，这是 fork 类项目的典型特征。
4. **预期结果**：你的对照表大致如下（参考答案）：

   | 依赖 | 消费文件 | 用途一句话 |
   | --- | --- | --- |
   | transformers（分叉） | longformer/*.py（`from transformers.modeling_roberta import ...`） | 提供被改造的 RoBERTa/BART 基类与梯度检查点 |
   | pytorch-lightning（分叉） | scripts/pretrain.py、scripts/triviaqa.py、scripts/summarization.py | 训练循环框架 |
   | torch>=1.6.0 | 所有模型代码 | 深度学习框架 |
   | tensorboardX / test-tube | scripts/pretrain.py | 训练日志后端 |
   | nlp | scripts/summarization.py | 加载 arxiv/pubmed 数据集 |
   | rouge_score | scripts/summarization.py | 摘要质量评测 |
5. 关于「`v0.8.5_fixes` 分支相对官方 v0.8.5 具体改了什么」，仓库内没有文档说明，**待确认**（如需深究，可以对比 `ibeltagy/pytorch-lightning` 的 `v0.8.5_fixes` 分支与官方 `v0.8.5` tag 的 diff）。

#### 4.2.5 小练习与答案

**练习 1**：`pip install git+https://github.com/allenai/longformer.git` 安装的是哪个包？setup.py 会额外帮你装什么？

**答案**：安装 `longformer` 包本身（见 [setup.py:L10-L17](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/setup.py#L10-L17) 的 `name='longformer'`），同时把 `requirements.txt` 作为 `install_requires` 逐条安装，其中 transformers 和 pytorch-lightning 会从 ibeltagy 的分叉拉取。

**练习 2**：为什么本仓库要自带一个精简的 `tvm/` Python 目录和几个 `.so` 文件？

**答案**：`tvm` 模式依赖 TVM 编译的 CUDA 核（`longformer/lib/*.so`），但让所有用户安装完整的 TVM 太重了；所以仓库内置了一个只含运行时（runtime）功能的精简 `tvm` 包加预编译 `.so`，让普通用户 `pip install` 后开箱即用。这也解释了 `setup.py` 里为什么把 `tvm._ffi`、`tvm.contrib` 列进 packages（TVM 运行时的包装层）。

**练习 3**：如果你只有一台 CPU 机器，还能使用本项目吗？

**答案**：能。README 明确提供了纯 PyTorch 的 `sliding_chunks` 注意力实现（2020 年 4 月加入，[README.md:L43-L51](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md#L43-L51)），它支持 CPU、TPU 和 fp16；只有 `tvm` 模式（自定义 CUDA 核）被限制在 GPU + Linux。

### 4.3 longformer 包的导出接口与四种 attention_mode

#### 4.3.1 概念说明

`longformer` 包对外的全部门面只由 `__init__.py` 的 3 行 import 构成，导出 5 个核心类：

| 类名 | 基类 | 一句话用途 |
| --- | --- | --- |
| `Longformer` | `RobertaModel` | 长文档**编码器**：RoBERTa 的编码器换上滑动窗口注意力，是所有下游任务的主干 |
| `LongformerForMaskedLM` | `RobertaForMaskedLM` | 带 MLM（掩码语言建模）头的版本，用于**继续预训练/领域预训练**长模型 |
| `LongformerConfig` | `RobertaConfig` | Longformer 的配置对象：在 RoBERTa 配置上新增窗口/膨胀/模式等 4 个字段 |
| `LongformerEncoderDecoderForConditionalGeneration` | `BartForConditionalGeneration` | LED 本体：BART 的编码器换上滑动窗口注意力，做长输入 seq2seq（如摘要） |
| `LongformerEncoderDecoderConfig` | `BartConfig` | LED 的配置对象：BART 配置 + 同样的长文档字段 + `gradient_checkpointing` 开关 |

而贯穿整个项目的第一个关键参数就是 `attention_mode`——同一个 Longformer 有**四种可切换的注意力实现**：

| attention_mode | 一句话说明 |
| --- | --- |
| `n2` | 普通 \( n^2 \) 全注意力；模型不做任何改造，用作**基线对照与调试回退** |
| `tvm` | 用 TVM 编译的自定义 CUDA 核实现滑动窗口注意力；**最快**，支持 dilation（膨胀窗口）与 autoregressive（自回归）两种进阶模式，但只能在 GPU + Linux 上跑 |
| `sliding_chunks` | 纯 PyTorch 实现的滑动窗口注意力；支持 CPU、TPU 和 fp16（方便微调），但内存约为 tvm 的 2 倍，且**不支持** dilation 与 autoregressive |
| `sliding_chunks_no_overlap` | 基于「不重叠分块」的更快变体；速度约提升 30%、显存约为 95%，代价是首尾 token 的窗口覆盖不对称 |

一个容易忽略的细节：**LED 不支持 `sliding_chunks_no_overlap`**，它的配置断言只允许 `['tvm', 'sliding_chunks', 'n2']` 三种（源码证据见 4.3.3）。

#### 4.3.2 核心流程

执行 `import longformer`（或 `from longformer import Longformer`）时的链路：

```text
import longformer
  ↓
执行 longformer/__init__.py（3 行）
  ├─ from longformer.longformer import Longformer, LongformerForMaskedLM, LongformerConfig
  │     └─ longformer.py 顶部又 import：
  │          · longformer.diagonaled_mm_tvm   （tvm 模式的核封装与手写 autograd）
  │          · longformer.sliding_chunks      （两种纯 PyTorch 模式的实现）
  │          · transformers.modeling_roberta  （RoBERTa 基类；这就是分叉依赖的入口）
  └─ from longformer.longformer_encoder_decoder import LED 的两个类
        └─ longformer_encoder_decoder.py 顶部 import：
             · longformer.longformer        （复用 LongformerSelfAttention）
             · transformers.modeling_bart   （BART 基类）
```

也就是说，`longformer` 包自身只有 4 个 Python 源文件 + 1 个二进制目录，非常小巧；大量行为（编码器、嵌入、位置编码、MLM 头、生成式解码器）都直接继承 transformers 的现成实现，自己只写「注意力」这一小块——这是典型的**「模型嫁接」**式代码组织，也是它易读易改的原因。

#### 4.3.3 源码精读

包导出的全部内容，3 行就写完了：

> [longformer/__init__.py:L1-L3](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/__init__.py#L1-L3) — 从 `longformer.longformer` 导入 `Longformer`、`LongformerForMaskedLM`、`LongformerConfig`；从 `longformer.longformer_encoder_decoder` 导入 LED 的两个类。**这个文件就是包的完整 API 面**——没有版本号、没有 __all__、没有其他导出，读源码读到一个项目的 `__init__.py` 是快速摸清 API 的捷径。

「继承 + 逐层换注意力」的嫁接手法：

> [longformer/longformer.py:L12-L19](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L12-L19) — `class Longformer(RobertaModel)`：先调用父类构造把整个 RoBERTa 建出来，再遍历 `self.encoder.layer`，把每一层的 `attention.self` 换成 `LongformerSelfAttention`。若 `attention_mode == 'n2'` 则什么都不换——这正是 `n2` 模式的含义：**退化为普通 RoBERTa 作对照**。

> [longformer/longformer.py:L22-L29](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L22-L29) — `LongformerForMaskedLM` 同理，只是基座换成 `RobertaForMaskedLM`（带 MLM 预测头），逐层替换的位置是 `self.roberta.encoder.layer`。

`attention_mode` 的定义与合法取值：

> [longformer/longformer.py:L32-L52](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L32-L52) — `LongformerConfig` 在 `RobertaConfig` 之上新增 4 个字段：`attention_window`（每层**单侧**窗口大小列表，注意 docstring 明确「window size = number of attention locations on each side」，想要有效窗口 512 就写 `[256]*num_layers`）、`attention_dilation`（膨胀率，1 表示不膨胀）、`autoregressive`（是否自回归注意力）、`attention_mode`（默认 `'sliding_chunks'`）；第 52 行断言了 4 种合法模式。

各模式的能力限制（读源码比读文档更可靠）：

> [longformer/longformer.py:L79-L86](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L79-L86) — `LongformerSelfAttention.__init__` 中：第 83 行断言自己只接受 `tvm / sliding_chunks / sliding_chunks_no_overlap` 三种（`n2` 根本走不到这里，因为在类构造阶段就没被替换）；第 84–86 行断言两种纯 PyTorch 模式**不支持 autoregressive 和 dilation**——想要这两个进阶能力，只能用 `tvm` 模式。

README 推理示例中的模式选择注释：

> [README.md:L78-L83](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md#L78-L83) — 示例代码把三种可选模式都列了出来：`'n2'`（常规 n² 注意力）、`'tvm'`（自定义 CUDA 核）、`'sliding_chunks'`（纯 PyTorch），并选择 `sliding_chunks` 作为示例（因为 CPU 也能跑）。

LED 的类结构：

> [longformer/longformer_encoder_decoder.py:L7-L14](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer_encoder_decoder.py#L7-L14) — `LongformerEncoderDecoderForConditionalGeneration(BartForConditionalGeneration)`：同样「先建好 BART、再逐层替换」的思路，但只替换 `self.model.encoder.layers` 的 `self_attn`；**decoder 完全不动**（源码佐证了练习 2 的答案：长输入靠编码器扛，解码器保持 BART 原生的因果注意力）。

> [longformer/longformer_encoder_decoder.py:L17-L39](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer_encoder_decoder.py#L17-L39) — `LongformerEncoderDecoderConfig(BartConfig)`：字段与 LongformerConfig 对应，额外多一个 `gradient_checkpointing` 开关；第 39 行断言只允许 `['tvm', 'sliding_chunks', 'n2']`——**比 Longformer 少了 `sliding_chunks_no_overlap`**。

> [longformer/longformer_encoder_decoder.py:L42-L47](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer_encoder_decoder.py#L42-L47) — `LongformerSelfAttentionForBart` 是一个适配器：内部持有一个真正的 `LongformerSelfAttention`（第 46 行），负责把 BART 的张量布局/掩码约定翻译成 Longformer 的约定。细节留到第 3 单元第 1 讲，本讲只需知道「LED 的编码器注意力 = Longformer 注意力 + 一个接口转换适配器」。

#### 4.3.4 代码实践

**实践 3（本讲主实践）：亲手制作「API 速查卡」并回答分叉问题**

1. **实践目标**：不看本讲正文的情况下，仅通过阅读 `README.md`、`requirements.txt`、`longformer/__init__.py` 与 `longformer/longformer.py` 的类定义，产出两份速查表，并回答一个理解性问题。
2. **操作步骤**：
   1. 通读 [README.md](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md)，标出所有出现模型类名和 `attention_mode` 的段落。
   2. 通读 [requirements.txt](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/requirements.txt)，注意前两行的 `@分支名`。
   3. 打开 [longformer/__init__.py](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/__init__.py)，数一数导出了几个类。
   4. 打开 [longformer/longformer.py](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py) 的第 32–52 行（`LongformerConfig`）和第 55–86 行（`LongformerSelfAttention` 的断言），弄清 4 种 `attention_mode` 的定义位置与限制。
   5. 制作「导出类速查表」和「attention_mode 速查表」，每项各用一句话说明用途。
3. **需要观察的现象**：`__init__.py` 只有 3 行；`LongformerConfig` 的断言里有 4 种模式而 `LongformerSelfAttention` 的断言里只有 3 种；LED 的配置断言里又只有 3 种（且组合不同）。请把这三个断言的行号抄下来。
4. **预期结果**：两张速查表应与 4.3.1 中的表格一致（5 个类 + 4 种模式），并能够回答：**为什么 requirements.txt 指向 ibeltagy 的 transformers/pytorch-lightning 分叉而不是官方发布版？** 参考答案要点：
   - transformers 分叉：为 Longformer 加入当时官方版还没有的**梯度检查点**支持，并**允许输入与输出的最大序列长度不同**（LED 的 16K 输入 / 1K 输出必需，见 [README.md:L10](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md#L10)）；此外当时官方版还处于速度退化 bug 未修复的窗口期（[README.md:L15-L17](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md#L15-L17)）。
   - pytorch-lightning 分叉：训练脚本基于 pytorch-lightning 0.8.x，分叉分支名 `v0.8.5_fixes` 表明是在官方 v0.8.5 上打了修复补丁；具体补丁内容仓库内未文档化，待确认（可对比该分支与官方 v0.8.5 tag 的 diff）。
   - 共同原因：依赖官方发布版的迭代速度不可控，fork 让作者可以立刻打上项目所需的补丁。
5. **可选验证（需安装环境，待本地验证）**：如果你已经按 [README.md:L61-L68](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md#L61-L68) 建好了环境，运行下面的脚本确认导出关系（CPU 即可）：

   ```python
   # 示例代码：验证 longformer 包的导出面（对应本讲内容）
   import longformer
   print(dir(longformer))  # 应能看到 Longformer, LongformerForMaskedLM, LongformerConfig,
                           # LongformerEncoderDecoderConfig, LongformerEncoderDecoderForConditionalGeneration
   ```

   如果没装环境，跳过不影响本讲学习（后续第 4 讲会有完整的运行实践）。

#### 4.3.5 小练习与答案

**练习 1**：`LongformerConfig` 和 `RobertaConfig` 是什么关系？新增了哪些字段？

**答案**：子类关系（`class LongformerConfig(RobertaConfig)`，见 [longformer/longformer.py:L32-L34](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L32-L34)）。新增 `attention_window`（每层单侧窗口大小）、`attention_dilation`（膨胀率）、`autoregressive`（是否自回归）、`attention_mode`（4 种实现模式之一）。

**练习 2**：同样是 4 种 `attention_mode` 的断言，`LongformerConfig`（第 52 行）与 `LongformerSelfAttention`（第 83 行）、`LongformerEncoderDecoderConfig`（LED，第 39 行）允许的取值为什么不一样？

**答案**：`LongformerConfig` 允许 `['tvm', 'sliding_chunks', 'n2', 'sliding_chunks_no_overlap']` 全部 4 种，因为 `n2` 在模型构造阶段被用来决定「不替换注意力层」，所以配置层必须放行；但 `LongformerSelfAttention` 是替换后的滑动窗口注意力模块，`n2` 模式下根本不会被创建，因此断言只允许其余 3 种。LED 的配置只允许 `['tvm', 'sliding_chunks', 'n2']`，即不支持 `sliding_chunks_no_overlap`（源码中并未解释原因，可能与该模式对 BART 布局适配的取舍有关，待确认）。

**练习 3**：`attention_window=[256]*num_layers` 对应的「有效窗口」是多少？

**答案**：512。docstring（[longformer/longformer.py:L37-L39](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L37-L39)）明确 `window size` 指**每一侧**的注意位置数，256 × 2（左右两侧）= 512。这是初学者最常见的误解点。

## 5. 综合实践

**「三分钟向同事介绍 Longformer」综合任务**——把本讲三个模块的产出拼成一份可留存的入门笔记 `longformer-tutorial/notes-u1-l1.md`（你自己维护的笔记文件，不属于本手册正文），必须包含：

1. **产品名片**（模块 4.1）：Longformer 与 LED 的定位、基座模型、任务形态、预训练权重、最大长度；
2. **依赖考古表**（模块 4.2）：requirements.txt 每一行 → 消费文件 → 一句话用途，并附上「为什么用分叉」的三句话解释；
3. **API 速查卡**（模块 4.3）：5 个导出类 + 4 种 `attention_mode` 的表格，以及三处断言的行号；
4. **一个追问**：写下你读完 README 后最想搞懂的一个技术问题（比如「`attention_mask` 的 0/1/2 是怎么起作用的？」「滑动窗口到底怎么不写 \( n^2 \) 循环？」），并把它登记为你继续读第 2 讲的目标。

**验收标准**：不看本手册，只看自己的笔记，能回答出上述三张表的任意抽查问题。这个笔记还会在第 3 讲（仓库结构导航）被再次用到——届时你会把每张表里的条目对应到仓库目录树和 import 依赖图上。

> 注：综合实践与练习均不需要运行代码；如果要做可选的 `import longformer` 验证，需先完成环境安装（依赖下载自外部网络，且涉及大型预训练权重时还需较多磁盘/网络资源），**待本地验证**。

## 6. 本讲小结

- **Longformer** = RoBERTa 换上「滑动窗口 + 全局」注意力，把长文档注意力的复杂度从 \( O(n^2) \) 降到 \( O(n \cdot w) \)；**LED** = BART 只把编码器换成 Longformer，面向长输入的 seq2seq 任务（如摘要），输入可达 16K token。
- 本项目代码量很小：`longformer` 包仅 4 个源文件，大量行为继承自 HuggingFace transformers——因此它**必须**搭配特定版本的 transformers 分叉使用（`ibeltagy/transformers@longformer_encoder_decoder`），该分叉补上了梯度检查点与「输入/输出最大长度不同」两项官方版缺失的能力。
- `pip install git+https://github.com/allenai/longformer.git` 会把预编译的 TVM CUDA 核（`longformer/lib/*.so`）和一个精简 TVM 运行时（`tvm/`）一起装进环境，所以 `tvm` 模式无需用户编译。
- 包的 API 面由 `longformer/__init__.py` 全部给出：`Longformer`、`LongformerForMaskedLM`、`LongformerConfig`、`LongformerEncoderDecoderForConditionalGeneration`、`LongformerEncoderDecoderConfig`。
- `attention_mode` 四选一：`n2`（基线对照）、`tvm`（最快、GPU 专用、支持 dilation/自回归）、`sliding_chunks`（纯 PyTorch、CPU/TPU/fp16 可用、微调首选）、`sliding_chunks_no_overlap`（更快更省显存、窗口不对称、LED 不支持）。
- 阅读技巧沉淀：**读 `__init__.py` 摸 API、读 `requirements.txt` 摸依赖生态、读断言摸参数合法域**——这三招对任何陌生项目都适用。

## 7. 下一步学习建议

- **第 2 讲（u1-l2）长文档注意力问题与滑动窗口 + 全局注意力的设计思想**：本讲我们只从 README 层面「听说」了 Longformer 的设计，下一讲会用 numpy 亲手构造注意力连接矩阵，把「局部滑窗 + 少量全局」变成你能画出来的图。
- 如果你更想先建立整仓库的文件地图，可以先跳到**第 3 讲（u1-l3）仓库结构导航**，再回头读第 2 讲；之后**第 4 讲（u1-l4）**会把 README 的推理示例逐行跑通。
- 想直接对照论文的读者，可以配合阅读 arXiv:2004.05150 的第 2–3 节（复杂度分析与注意力模式），并留意论文中的记号 \( w \)（窗口）与 \( d \)（膨胀率）是如何落在本讲引用的 `LongformerConfig` 字段上的。
