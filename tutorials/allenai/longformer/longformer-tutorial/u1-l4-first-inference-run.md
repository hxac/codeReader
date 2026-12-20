# 第一次推理：逐行跑通 README 示例

## 1. 本讲目标

前两讲我们认识了 Longformer 的定位与「滑动窗口 + 全局注意力」的设计思想，但还没有真正让它跑起来。本讲把 README 里的推理示例逐行拆开，学完后你将能够：

1. 独立运行 README 中的 Longformer 推理示例；没有预训练权重和网络时，也能仿照 `tests/test_var_global_attn.py` 用小配置在 CPU 上离线复现。
2. 说清 `attention_mask` 三值语义（0 屏蔽 / 1 本地 / 2 全局）以及它在模型内部如何被变换成三个派生掩码。
3. 解释 `pad_to_window_size` 为什么必要、把序列对齐到什么长度。
4. 知道模型前向返回什么、每个输出的形状与用途，以及 padding 位置的结果该怎么处理。

## 2. 前置知识

本讲假设你已读过前两讲：u1-l1 告诉我们项目提供 4 种 `attention_mode`（`n2` / `tvm` / `sliding_chunks` / `sliding_chunks_no_overlap`），其中 `sliding_chunks` 是纯 PyTorch 实现，支持 CPU；u1-l2 告诉我们每个 token 只看左右各 \(w\) 个邻居（本地注意力），少数被标记为「全局」的 token 与整个序列双向互通。本讲再补充几个运行示例必需的基础概念：

- **tokenizer 与 token id**：模型不直接吃字符串。分词器（这里是 `RobertaTokenizer`）把文本切成子词，每个子词对应词表里的一个整数下标，称为 token id。模型的输入就是这些下标组成的张量。
- **特殊 token**：RoBERTa 的惯例是在句首加 `<s>`、句尾加 `</s>`（词表中 `<s>` 的 id 是 0、`<pad>` 的 id 是 1、`</s>` 的 id 是 2），padding 用 `<pad>` 填充。
- **batch 维**：模型输入约定形状为 `(bsz, seqlen)`，即「第 1 维是批大小、第 2 维是序列长度」。分词器编码出的只是长度为 `seqlen` 的一维列表，所以要用 `unsqueeze(0)` 在最前面补一个大小为 1 的 batch 维。
- **`from_pretrained`**：Hugging Face 惯用的类方法，从磁盘目录加载 `config.json`（结构超参）和 `pytorch_model.bin`（权重），返回实例化好的模型。
- **`torch.no_grad()`**：推理时用它可以停用梯度记录，省显存、提速度。本讲示例只做前向，建议养成这个习惯。
- **运行环境**：依赖装的是 ibeltagy 的 transformers / pytorch-lightning 分叉（见 [requirements.txt:L1-L3](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/requirements.txt#L1-L3)，原因见 u1-l1）。本讲全程使用 `sliding_chunks` 模式，因此**不需要 GPU、不需要 TVM CUDA 核**，一台普通 CPU 机器即可完成实践。

## 3. 本讲源码地图

| 文件 | 作用 | 本讲关注点 |
| --- | --- | --- |
| [README.md](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md) | 项目文档 | 第 70–107 行的推理示例，本讲的主线 |
| [tests/test_readme.py](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/tests/test_readme.py) | README 示例的测试化复刻 | 与 README 逐行对照；下载权重的流程 |
| [longformer/longformer.py](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py) | 模型外壳与注意力实现 | `LongformerConfig`、前向中的掩码推导与输出组装 |
| [longformer/sliding_chunks.py](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/sliding_chunks.py) | 纯 PyTorch 窗口注意力 | `pad_to_window_size` 与整除断言 |
| [longformer/diagonaled_mm_tvm.py](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/diagonaled_mm_tvm.py) | TVM 核封装（本讲仅借用其工具函数） | `mask_invalid_locations` 的边界 -inf 处理 |
| [tests/test_var_global_attn.py](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/tests/test_var_global_attn.py) | 离线 CPU 测试 | 小配置构造模式，是本讲离线实践的模板 |

## 4. 核心概念与源码讲解

先看全景。README 的示例代码（[README.md:L70-L107](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md#L70-L107)）整条流水线是：

```
文本 SAMPLE_TEXT
   │ tokenizer.encode（自动加 <s> … </s>）
   ▼
token id 一维列表 ──torch.tensor(...).unsqueeze(0)──▶ input_ids (1, L)
                                                      │
attention_mask = torch.ones(...)  ◀── 手工把若干位置改成 0 或 2 ──┘
                                                      │
                          pad_to_window_size(单侧窗口 w)
                                                      ▼
                          input_ids / attention_mask (1, L')，L' 为 2w 的倍数
                                                      │
                                        model(input_ids, attention_mask=...)
                                                      ▼
                  输出元组，[0] 是 (1, L', hidden_size) 的隐藏状态序列
```

下面按 5 个最小模块逐段拆解。

### 4.1 加载 LongformerConfig 与模型

#### 4.1.1 概念说明

跑一个模型需要两样东西：**结构**（多少层、多大隐藏维、什么注意力模式）和**权重**。在 Hugging Face 生态里，结构由 config 对象描述，`from_pretrained` 同时把两者准备好。Longformer 的特殊之处在于：它的 config 在 RoBERTa 之上多了 4 个字段，其中 `attention_mode` 决定运行时走哪条注意力实现路径，**必须在加载时显式指定**——README 采取的做法是「先从权重目录加载 config，改一个字段，再连同权重一起传回 `from_pretrained`」。

#### 4.1.2 核心流程

1. `LongformerConfig.from_pretrained('longformer-base-4096/')`：从权重目录的 `config.json` 读出结构超参。
2. 覆盖 `config.attention_mode = 'sliding_chunks'`。
3. `Longformer.from_pretrained('longformer-base-4096/', config=config)`：用修改后的 config + 目录里的权重构建模型；构造过程中每一层的注意力子模块被替换成 `LongformerSelfAttention`。

#### 4.1.3 源码精读

加载与设置模式的三行在 [README.md:L78-L83](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md#L78-L83)：

- 第 78 行：`config = LongformerConfig.from_pretrained('longformer-base-4096/')`，从预训练模型目录读配置；
- 第 79–82 行：注释列出了三种可选模式（`n2` / `tvm` / `sliding_chunks`）；
- 第 83 行：`config.attention_mode = 'sliding_chunks'`，选纯 PyTorch 实现。

`LongformerConfig` 的定义在 [longformer/longformer.py:L32-L52](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L32-L52)：它继承分叉版 transformers 的 `RobertaConfig`，新增 4 个字段并在 [longformer/longformer.py:L47-L52](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L47-L52) 完成赋值。四个字段的含义（docstring 见 L35–L46）：

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `attention_window` | 每层一个元素的列表 | 单侧窗口大小；例如 `[256]*12` 表示每侧 256，有效窗口 512 |
| `attention_dilation` | 每层一个元素的列表 | 膨胀系数，1 表示不膨胀 |
| `autoregressive` | 布尔 | 是否只看左侧（因果注意力） |
| `attention_mode` | 字符串 | 四选一，[L52](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L52) 用 `assert` 强校验 |

模型类 `Longformer` 在 [longformer/longformer.py:L12-L19](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L12-L19)：继承 `RobertaModel` 后，除非是 `n2` 模式，否则循环 `encoder.layer` 把每层的 `attention.self` 换成 `LongformerSelfAttention(config, layer_id=i)`（L18–L19）。注意替换发生在 `__init__` 里，所以 `from_pretrained` 加载权重时模型已经是「长文档版」结构了（嫁接细节在 u2-l2 精读）。

有两个容易踩的坑，都在 `LongformerSelfAttention.__init__` 里：

- [longformer/longformer.py:L77](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L77)：`self.attention_window = config.attention_window[self.layer_id]` 按**层号**索引列表。所以构建完整模型时，`attention_window` 的长度必须 ≥ 层数（`tests/test_var_global_attn.py` 之所以能写 `[256]`，是因为它只直接构造**单个**注意力层）。
- [longformer/longformer.py:L84-L86](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L84-L86)：`sliding_chunks` 与 `sliding_chunks_no_overlap` 模式断言不支持自回归、不支持 dilation>1（这两项只有 `tvm` 模式支持）。

另外每层注意力里有 6 组投影，其中 [longformer/longformer.py:L70-L72](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L70-L72) 的 `query_global / key_global / value_global` 是专供全局 token 重算注意力用的独立参数——这呼应 u1-l2 讲的「全局注意力有自己的 QKV 投影」。

#### 4.1.4 代码实践

**实践目标**：不下载任何权重，确认 config 的字段约定与断言行为。

操作步骤（示例代码，非仓库原有）：

```python
from longformer.longformer import LongformerConfig

config = LongformerConfig()
print(config.attention_mode)        # 观察默认值
print(config.attention_window)      # 默认是 None，必须自己填

config.attention_window = [16, 16]  # 给 2 层模型每层配单侧窗口 16
config.attention_dilation = [1, 1]

# 再试试把模式名写错（预期触发 L52 的断言）：
# bad = LongformerConfig(attention_mode='foo')
```

需要观察的现象与预期结果：`attention_mode` 默认打印 `sliding_chunks`（默认值见 [longformer/longformer.py:L34](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L34)）；`attention_window` 默认为 `None`，说明这是个必须显式提供的字段；写错模式名会在构造 config 时立刻 `AssertionError`（断言在 [longformer/longformer.py:L52](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L52)）。报错的具体形式待本地验证。

#### 4.1.5 小练习与答案

1. **问**：为什么 `Longformer.from_pretrained('longformer-base-4096/', config=config)` 要把改过的 config 再传回去？
   **答**：`from_pretrained` 传了 `config` 参数时会以你手里这份配置为准构建模型。README 先从目录读出 config，再改 `attention_mode`，传回去才能让加载出来的模型走 `sliding_chunks` 路径，而不是目录里存档的默认行为。
2. **问**：如果 `config.attention_window = [16]` 却要构建一个 2 层的 `Longformer`，会发生什么？
   **答**：构造第 2 层的 `LongformerSelfAttention` 时，[longformer/longformer.py:L77](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L77) 执行 `config.attention_window[1]` 会抛 `IndexError`。窗口列表长度必须覆盖所有层。
3. **问**：`sliding_chunks` 模式下把 `attention_dilation` 设成 `[2, 2]` 会怎样？
   **答**：[longformer/longformer.py:L84-L86](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L84-L86) 的断言失败——膨胀与自回归只有 `tvm` 模式支持（见 u1-l2）。

### 4.2 RobertaTokenizer 编码长文本

#### 4.2.1 概念说明

模型只认 token id，所以推理第一步永远是分词。Longformer 直接复用 RoBERTa 的分词器（BPE 子词分词），本仓库自己不实现分词——这就是示例里 `from transformers import RobertaTokenizer` 的由来。示例文本是把 `'Hello world! '` 重复 1000 次拼成的长文档，粗略估算约 3000 个 token（每重复约 3 个子词，外加首尾特殊 token；确切数字待本地验证），远超普通模型 512 的舒适区，正好演示「长文档」场景。

#### 4.2.2 核心流程

1. `RobertaTokenizer.from_pretrained('roberta-base')` 加载词表（RoBERTa 的词表与 Longformer 兼容，因为 Longformer 就是从 RoBERTa 嫁接来的）。
2. 把 `tokenizer.model_max_length` 调成模型真实支持的位置数，防止编码长文本时被按 `roberta-base` 的默认最大长度截断。
3. `tokenizer.encode(SAMPLE_TEXT)` 得到一维 token id 列表（RoBERTa 惯例：句首 `<s>`、句尾 `</s>`）。
4. `torch.tensor(...).unsqueeze(0)` 变成 `(1, seqlen)` 的批输入。

#### 4.2.3 源码精读

[README.md:L85-L91](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md#L85-L91) 这几行做了上面全部 4 步：

- 第 85 行加载模型；第 86 行加载分词器；第 87 行 `tokenizer.model_max_length = model.config.max_position_embeddings`——把「允许的最大长度」抬到模型位置嵌入的真实容量；
- 第 89 行构造长文本；
- 第 91 行 `input_ids = torch.tensor(tokenizer.encode(SAMPLE_TEXT)).unsqueeze(0)`，注释明确写着「batch of size 1」。

`encode` 返回的 id 序列里，**位置 0 是 `<s>`**。这一点和后面掩码的设计直接相关：分类任务通常把 `<s>` 设为全局 token，取它的输出作为整篇文档的表示。

如果选了 `tvm` 模式，则必须把模型和输入都搬到 GPU——[README.md:L93-L94](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md#L93-L94) 的注释专门提醒「TVM code doesn't work on CPU」。本讲用 `sliding_chunks`，无需这一步。

#### 4.2.4 代码实践

**实践目标**：亲眼看一次「长文本 → token id 张量」的转换，并确认形状变化。

操作步骤（示例代码；分词器需要联网下载词表）：

```python
# 有网络时：
from transformers import RobertaTokenizer
tokenizer = RobertaTokenizer.from_pretrained('roberta-base')
SAMPLE_TEXT = ' '.join(['Hello world! '] * 1000)
ids = tokenizer.encode(SAMPLE_TEXT)
print(len(ids))                          # 观察 token 总数（估算约 3000 上下）
print(ids[:3], tokenizer.convert_ids_to_tokens(ids[:3]))  # 首部应含 <s>
print(ids[-1], tokenizer.convert_ids_to_tokens([ids[-1]]))  # 尾部应是 </s>
```

需要观察的现象与预期结果：`len(ids)` 是一个 3000 左右的数（待本地验证确切值）；首部 token 是 `<s>`（id 0），尾部是 `</s>`（id 2）。若你的环境无法联网，可跳过分词器，用 `torch.randint(2, 1000, (1, 64))` 造一份假 `input_ids`——模型只把 id 当词表下标查嵌入表，数值上前向完全合法（这也是第 5 节离线实践的做法），只是没有语言语义。

#### 4.2.5 小练习与答案

1. **问**：为什么 `input_ids` 要 `unsqueeze(0)`？
   **答**：`encode` 给出的是长度为 `seqlen` 的一维列表，而模型输入约定第 1 维是 batch、第 2 维是序列。`unsqueeze(0)` 补出大小为 1 的 batch 维，得到 `(1, seqlen)`。
2. **问**：示例为什么要把 `tokenizer.model_max_length` 改成 `model.config.max_position_embeddings`？
   **答**：分词器如果带着 `roberta-base` 默认的最大长度，长文档可能在编码阶段就被截断；显式抬到长模型位置嵌入的真实容量，保证 4096 级别的输入完整进入模型。
3. **问**：示例文本约 3000 个 token，输出端为什么还要讨论 4096？
   **答**：`longformer-base-4096` 的位置嵌入按 4096 长度训练，模型能处理的最大长度由它决定；示例文本只是恰好没有顶满。位置数与权重的对应关系属于 u3-l2「模型手术」的内容。

### 4.3 attention_mask 的 0/1/2：三值语义与内部变换

#### 4.3.1 概念说明

这是本讲最重要的模块。普通 Transformer 的 attention_mask 只有 0/1（屏蔽/保留）两种值；Longformer 在用户接口上扩展为三值：

| 用户值 | 语义 | 典型用途 |
| --- | --- | --- |
| 0 | 屏蔽：谁都不许注意它 | padding 位置 |
| 1 | 本地注意力：只走滑动窗口 | 普通正文 token |
| 2 | 全局注意力：与全序列双向互通 | 分类取 `<s>`；QA 取问题 token |

（含义以 [README.md:L96](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md#L96) 的注释为准：`0: no attention, 1: local attention, 2: global attention`。）

关键在于：**这个 0/1/2 掩码不是直接传给注意力计算的**。它先在分叉版 transformers 的 `BertModel.forward` 里被扩展成形状 `(bsz, 1, 1, seqlen)` 的张量，并经过经典的一行变换：

\[ e = (1 - m) \times (-10000) \]

于是 \(m=0 \to e=-10000\)（负）、\(m=1 \to e=0\)（零）、\(m=2 \to e=+10000\)（正）。注意力层拿到的已经是「负 / 零 / 正」三段语义。这一变换的确切代码位于分叉版 transformers 内部（本仓库不可见，行号待确认），但其语义在本仓库有权威背书——[longformer/longformer.py:L97-L102](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L97-L102) 的 docstring 写明：`attention_mask` 在 `BertModel.forward` 中从 0/1/2 变为「负 = 无注意力、零 = 本地、正 = 全局」。选择 0/1/2 作为用户接口还有个好处：它对 0/1 的取值与 HF 生态「0 = padding 屏蔽、1 = 有效」的既有惯例完全兼容，`2` 是纯粹的扩展位。

#### 4.3.2 核心流程

`LongformerSelfAttention.forward` 开头（[longformer/longformer.py:L106-L115](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L106-L115)）从扩展掩码推导出三个布尔掩码：

```
扩展掩码 e (bsz, 1, 1, seqlen)          ← 由 BertModel.forward 从 0/1/2 变换并扩维而来
        │ squeeze 掉两个长度为 1 的维 → (bsz, seqlen)
        ├── key_padding_mask              = (e < 0)   屏蔽位置（原值 0）
        ├── extra_attention_mask          = (e > 0)   全局位置（原值 2）
        └── remove_from_windowed_attention_mask = (e != 0)  屏蔽 ∪ 全局
        │
        └── 若全 batch 都没有全局 token（max ≤ 0），把 extra_attention_mask 置 None（L114-L115）
```

三者分工：

- `key_padding_mask`：这些位置作为 **key**（被看的一方）必须被忽略；此外 softmax 之后它们自己作为 query 的注意力概率行会被整体置零（见 4.5）。
- `extra_attention_mask`：全局 token 集合，进入「收集 + 拼接 + 重算」的全局注意力流程（细节在 u2-l7）。
- `remove_from_windowed_attention_mask`：从**本地窗口路径**里剔除的位置——屏蔽位置（不该被看）与全局位置（不看本地路径、改走全局）都要剔除。

若调用方根本不传掩码（`attention_mask=None`），走 [longformer/longformer.py:L130-L133](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L130-L133)：三个掩码全部为 `None`，即**所有 token 默认本地注意力**。

#### 4.3.3 源码精读

用户侧构造掩码的代码在 [README.md:L96-L100](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md#L96-L100)：先用 `torch.ones(input_ids.shape, dtype=torch.long)` 初始化为「全部本地」（L97），再把第 1、4、21 位改成 2 作为演示（L98–L100）。注释给出的真实任务用法是：分类把 `<s>` 设全局、QA 把问题 token 设全局。注意这里故意没选位置 0（`<s>`），说明全局位置完全由任务决定，模型不挑。

内部推导的三个掩码在 [longformer/longformer.py:L107-L110](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L107-L110)：

```python
attention_mask = attention_mask.squeeze(dim=2).squeeze(dim=1)   # (bsz,1,1,L) → (bsz,L)
key_padding_mask = attention_mask < 0
extra_attention_mask = attention_mask > 0
remove_from_windowed_attention_mask = attention_mask != 0
```

这三行解释了 `squeeze` 的由来：扩展掩码带两个长度为 1 的维，先压回 `(bsz, seqlen)` 才好逐 token 比较。全局 token 的计数与「没有全局 token 就提前退出全局流程」的判断在 [longformer/longformer.py:L112-L115](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L112-L115)。

一个**极易混淆**的对照：[tests/test_var_global_attn.py:L41](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/tests/test_var_global_attn.py#L41) 里 `attention_mask = torch.zeros((bsz, 1, 1, seqlen), dtype=torch.int)`——0 表示**本地**！因为该测试绕过 `BertModel` 直接调用 `LongformerSelfAttention`，手工构造的是**变换之后**的内部扩展掩码（后面 L49 用 `-1` 表示屏蔽、L53 用 `1` 表示全局，全在 L41–L69 的用例里）。同一张表总结两套语义：

| 入口 | 掩码处于哪一层 | 0 | 1 | 2 / -1 |
| --- | --- | --- | --- | --- |
| `model(input_ids, attention_mask=...)`（README 路径） | 用户语义 | 屏蔽 | 本地 | 2 = 全局 |
| 直接调用 `LongformerSelfAttention`（测试路径） | 内部扩展语义 | 本地 | 全局 | -1 = 屏蔽 |

从完整模型入口进来时，`BertModel.forward` 传给注意力层的永远是一个具体的扩展张量（不传掩码时它也会用全 1 生成），所以 [longformer/longformer.py:L130-L133](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L130-L133) 的 `None` 分支主要服务于测试这种「裸调注意力层」的写法。

#### 4.3.4 代码实践

**实践目标**：用几行张量运算复现「用户 0/1/2 → 内部 负/零/正 → 三个派生掩码」的推导，不依赖模型。

操作步骤（示例代码，非仓库原有）：

```python
import torch

# 用户语义掩码：0 屏蔽 / 1 本地 / 2 全局
user_mask = torch.tensor([[1, 1, 2, 1, 0]])

# BertModel.forward 中的经典变换（语义由 longformer.py L97-L102 的注释背书）：
ext = (1.0 - user_mask) * -10000.0

key_padding = ext < 0      # 对应 longformer.py L108
extra       = ext > 0      # 对应 L109
remove      = ext != 0     # 对应 L110
print(ext)
print(key_padding, extra, remove, sep='\n')
```

需要观察的现象与预期结果：`ext` 应为 `[[0, 0, 10000, 0, -10000]]`；三个布尔掩码分别是 `[..., F, T]`（key_padding 只在原值 0 处为真）、`[..., T, F]`（extra 只在原值 2 处为真）、`[..., T, F]`（remove 在原值 0 和 2 处都为真）。这是纯算术，结果确定；唯一待确认的是分叉版内部那行变换代码的原文位置。

#### 4.3.5 小练习与答案

1. **问**：用户掩码把位置 5 设为 2，模型内部该位置的扩展值是多少？三个派生掩码在该位置各是什么？
   **答**：\(e = (1-2)\times(-10000) = +10000\)。`key_padding_mask=False`，`extra_attention_mask=True`，`remove_from_windowed_attention_mask=True`——全局 token 既被识别出来，又被从本地窗口路径剔除。
2. **问**：为什么 `remove_from_windowed_attention_mask` 用 `!= 0` 而不是 `< 0`？
   **答**：它要同时剔除两类位置——屏蔽位置（原值 0，变换后为负）不该被任何人注意；全局位置（原值 2，变换后为正）不参与本地窗口路径、改走全局重算。只有纯本地（变换后恰好为 0）的位置留在窗口注意力里。
3. **问**：README 里 1 表示本地，`tests/test_var_global_attn.py` 里 1 却表示全局，为什么？
   **答**：README 走完整模型入口，掩码是**用户语义**（0/1/2），先经 `BertModel.forward` 变换；测试绕过模型直接调 `LongformerSelfAttention`，构造的是**变换后的内部扩展掩码**（负/零/正）。读代码时必须先分清掩码处在哪一层。

### 4.4 pad_to_window_size：把序列对齐到窗口的整数倍

#### 4.4.1 概念说明

`sliding_chunks` 实现把序列切成大小 \(2w\) 的重叠分块（\(w\) 是单侧窗口，细节在 u2-l8 精读），**要求序列长度能被 \(2w\) 整除**。真实文本长度是任意的，所以在喂给模型前要补 padding，把长度抬到最近的 \(2w\) 倍数。对预训练模型 `w=256`，也就是 README 注释里说的「nearest multiple of 512」。这个函数只属于 `sliding_chunks` 系列；`tvm` 核没有整除要求（README 第 102 行注释也写明「Needed for the 'sliding_chunks' attention」）。

#### 4.4.2 核心流程

设单侧窗口为 \(w\)，序列长 \(L\)，目标模数 \(W = 2w\)：

\[ \text{padding\_len} = (W - L \bmod W) \bmod W \]

- 补 `padding_len` 个 `pad_token_id` 到 `input_ids` 尾部；
- 补同样长度的 **0** 到 `attention_mask` 尾部——0 恰好就是「屏蔽」的用户语义，padding 自动对所有人不可见；
- 返回新的 `(input_ids, attention_mask)` 对（`F.pad` 不是原地操作）。

#### 4.4.3 源码精读

完整实现只有十几行，见 [longformer/sliding_chunks.py:L117-L133](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/sliding_chunks.py#L117-L133)：

- [L128](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/sliding_chunks.py#L128)：`w = int(2 * one_sided_window_size)`——**命名陷阱**：这个函数内部的局部变量 `w` 是「整块宽度 2×单侧窗口」，别与注意力代码里表示单侧窗口的参数 `w` 混淆；
- [L130](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/sliding_chunks.py#L130)：`padding_len = (w - seqlen % w) % w`，就是上面的公式（已整除时结果为 0，原样返回）；
- [L131-L132](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/sliding_chunks.py#L131-L132)：`input_ids` 用 `pad_token_id` 填充、`attention_mask` 用 `False` 填充（长整型张量里就是 0，即屏蔽）。

为什么必须整除？看两个断言：`sliding_chunks_matmul_qk` 在 [longformer/sliding_chunks.py:L40-L46](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/sliding_chunks.py#L40-L46) 的 L45 写着 `assert seqlen % (w * 2) == 0`（此处 `w` 是单侧窗口），`sliding_chunks_matmul_pv` 在 [L88-L95](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/sliding_chunks.py#L88-L95) 的 L92 有同样的断言。根源在分块函数 `_chunk`（[L25-L37](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/sliding_chunks.py#L25-L37)）：L29 用 `view` 把序列维重排成 `seqlen // (w*2)` 个大小 `w*2` 的块，`view` 要求维度严格整除，不整除直接抛错。

README 的调用在 [README.md:L102-L104](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md#L102-L104)：传入的是 `config.attention_window[0]`（第一层的窗口）和 `tokenizer.pad_token_id`。两点提醒：

- 对齐模数取决于**第一层**的窗口。预训练模型的各层窗口一致，所以没问题；如果你自定义了逐层不同的窗口，需要自行保证所有层都整除（此时官方工具函数就不够用了）。
- 补进去的 padding 位置掩码为 0，前向时被完全屏蔽，因此**不影响**真实 token 的输出；代价是输出序列也变长了，取结果时记得切回真实长度（见 4.5）。

#### 4.4.4 代码实践

**实践目标**：亲手调用 `pad_to_window_size`，核对形状、掩码填充值与手算公式。

操作步骤（示例代码，非仓库原有）：

```python
import torch
from longformer.sliding_chunks import pad_to_window_size

ids  = torch.randint(2, 1000, (1, 50))
mask = torch.ones((1, 50), dtype=torch.long)

p_ids, p_mask = pad_to_window_size(ids, mask, 16, 1)  # 单侧窗口 16 → 对齐到 32 的倍数
print(p_ids.shape, p_mask.shape)   # 预期 (1, 64) (1, 64)
print(p_mask[0, 50:].tolist())     # 预期全 0
```

需要观察的现象与预期结果：手算 \(50 \bmod 32 = 18\)，\((32-18)\bmod 32 = 14\)，\(50+14=64\)，所以两个张量都变成 `(1, 64)`；新增的 14 个掩码位置全是 0（`pad_token_id` 这里传 1，即 RoBERTa 的 `<pad>`）。再试试把长度换成 64（已整除），应当原样返回、不添加任何 padding。这些都是确定性张量运算，若环境装好依赖即可复现；若报导入错误，请先按 [README.md:L63-L68](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md#L63-L68) 安装仓库与分叉依赖。

#### 4.4.5 小练习与答案

1. **问**：`attention_window=256`、序列长 3000，要补多少？
   **答**：模数 \(W=512\)；\(3000 \bmod 512 = 440\)；\(\text{padding\_len} = (512-440)\bmod 512 = 72\)，补到 3072。
2. **问**：为什么 `sliding_chunks` 路径强制整除断言，而不像 `tvm` 那样自适应长度？
   **答**：分块实现的第一步就是 `view` 重排成固定大小的块（[sliding_chunks.py:L29](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/sliding_chunks.py#L29)），`view` 语义上要求整除；`tvm` 核按位置逐元素计算、自带越界判断，不需要整除。
3. **问**：padding 部分的 `attention_mask` 是什么值？意味着什么？
   **答**：0（[sliding_chunks.py:L132](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/sliding_chunks.py#L132) 用 `False` 填充，长整型下即 0）。0 是用户语义里的「屏蔽」，所以 padding 对所有真实 token 不可见；同时它们的输出没有意义，使用时要按真实长度切片。

### 4.5 模型前向与输出

#### 4.5.1 概念说明

万事俱备后只剩一行前向调用：`output = model(input_ids, attention_mask=attention_mask)[0]`。两个新手必备的认知：

1. **返回值是元组不是张量**。老版 transformers 的模型 `forward` 一律返回元组，第 0 个元素是最后一层的隐藏状态序列（sequence output），形状 `(bsz, seqlen, hidden_size)`——每个输入 token 对应一个 `hidden_size` 维向量。习惯上第 1 个元素是 pooler 输出（整句向量，分类头常用），其后是否还跟各层隐藏状态/注意力概率，取决于 config 的输出开关。
2. **输出长度是 padding 之后的长度**。真实结果要自己切：`output[:, :真实长度]`。padding 位置的向量虽然存在，但前向中已被掩码屏蔽，不可直接使用。

#### 4.5.2 核心流程

完整前向（`RobertaModel.forward`，位于分叉版 transformers 内部）大致是：嵌入（词 + 位置）→ 逐层编码 → 输出组装。每层里的 `LongformerSelfAttention.forward`（[longformer/longformer.py:L88-L269](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L88-L269)）主链路五步，本讲先建立骨架、u2-l6 再逐张量精读：

```
hidden_states (bsz, L, hidden)
  │ ① q/k/v 投影、按头拆分，transpose 成 (L, bsz, hidden) 中间布局（L135-L141）
  │ ② 按 attention_mode 分派窗口乘法：q·k → 每行 2w+1 个邻居得分（L146-L156）
  │ ③ 掩码叠加：越界位置 -inf（L156，见下）；
  │    屏蔽/全局位置经 d_mask 加 -10000（L157-L174）；全局 key 拼接进得分（L179-L187）
  │ ④ fp32 softmax（L188）+ 被屏蔽 query 行置零防 NaN（L189-L191）+ dropout
  │ ⑤ probs·v 窗口乘法（L205-L213）→ 重排回 (bsz, L, hidden)（L215-L217）；
  │    全局 token 用独立投影整体重算并覆写自己的行（L221-L251）
  ▼
context_layer → 拼回 outputs 元组（L253-L268）
```

其中第 ③ 步的 `-inf` 处理来自 [longformer/diagonaled_mm_tvm.py:L315-L324](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/diagonaled_mm_tvm.py#L315-L324) 的 `mask_invalid_locations`：序列**首尾** token 的窗口会「伸出去」够到不存在的位置，该函数把这些越界得分填成 `-inf`，softmax 后概率为 0（机制细节在 u2-l5）。注意 `sliding_chunks` 实现虽然不用 TVM 核，却从 [sliding_chunks.py:L3](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/sliding_chunks.py#L3) 借来了这个工具函数。

#### 4.5.3 源码精读

前向调用与取输出在 [README.md:L106](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md#L106)：

```python
output = model(input_ids, attention_mask=attention_mask)[0]
```

`tests/test_readme.py` 是这段代码的测试化复刻：[tests/test_readme.py:L31-L64](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/tests/test_readme.py#L31-L64) 与 README 逐行同构，最后在 [L64-L67](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/tests/test_readme.py#L64-L67) 执行前向后只断言了 `assertIsNotNone(output)`——L66 的注释也自嘲「could have done more here....」。这是个**冒烟测试**：只验证示例能跑通、输出非空。真正的强断言在 `tests/test_integration.py`：[L37-L42](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/tests/test_integration.py#L37-L42) 固定随机性与分词器后，断言全部输出之和等于常量 `76193.671875`（该测试同时是 `tvm` 与 `sliding_chunks` 数值一致性的对照，见 u2-l12）。两个测试都要下载预训练权重，所以本讲的离线实践模板取自第三个测试 `tests/test_var_global_attn.py`（见第 5 节）。

关于输出本身，值得引用的最后一段是 [longformer/longformer.py:L253-L268](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L253-L268)：L253 把中间布局 `(L, bsz, ...)` 转回 `(bsz, L, hidden)` 得到 `context_layer`；L254–L267 说明 `output_attentions=True` 时返回什么（有全局注意力时只返回全局概率，形状 `(bsz, num_heads, 全局token数, seqlen)`；没有时返回本地窗口概率 `(bsz, num_heads, seqlen, 2w+1)`）；L268 组装成 `(context_layer, attn_weights)` 元组。模型级输出元组则由分叉版 transformers 组装：`[0]` 序列输出、`[1]` pooler 输出、其后视 config 开关追加隐藏状态或注意力。

#### 4.5.4 代码实践

**实践目标**：跑一次前向，把输出元组拆开看形状。

操作步骤（在第 5 节综合实践建好小模型之后执行，示例代码）：

```python
outputs = model(input_ids, attention_mask=mask_all_local)
print(type(outputs))          # 预期 tuple
seq = outputs[0]
print(seq.shape)             # 预期 (1, 64, 64)：bsz × seqlen × hidden_size
if len(outputs) > 1:
    print(outputs[1].shape)   # 预期 (1, 64)：pooler 输出（bsz × hidden_size）
print(seq[:, :50].shape)      # 切回真实长度（此处以真实长度 50 为例）
```

需要观察的现象与预期结果：`outputs[0]` 形状 `(1, seqlen, hidden_size)`；元组的总长度与 config 输出开关有关，待本地验证确切个数。取分类表示时记得用全局 token 所在位置（如 `seq[:, 0]`），而不是 padding 位置。

#### 4.5.5 小练习与答案

1. **问**：`model(...)[0]` 是什么？形状是什么？
   **答**：最后一层的隐藏状态序列（sequence output），形状 `(bsz, padded_seqlen, hidden_size)`——注意 `seqlen` 是 padding 之后的长度。
2. **问**：padding 位置的输出能直接用吗？
   **答**：不能。前向中掩码已把它们屏蔽（其注意力概率行还会被置零，见 [longformer/longformer.py:L189-L191](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L189-L191) 的处理），正确做法是 `output[:, :真实长度]` 切片后再用。
3. **问**：`test_readme.py` 只断言「输出非空」，这靠谱吗？
   **答**：它是冒烟级别的测试，只保证示例代码路径能走通。数值正确性由 `test_integration.py` 的固定期望值断言（[tests/test_integration.py:L37-L42](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/tests/test_integration.py#L37-L42)）与 `test_var_global_attn.py`、`test_sliding_chunks.py` 的等价性断言共同守护（u3-l8 展开）。

## 5. 综合实践

**任务**：不下载预训练权重，在纯 CPU 上用小配置复现 README 示例的完整流程，并对比三种 `attention_mask` 下前向结果的差异。

设计依据：README 示例需要联网下载 `longformer-base-4096` 权重（[README.md:L57-L59](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md#L57-L59)，`test_readme.py` 的 `setUp` 在 [L13-L29](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/tests/test_readme.py#L13-L29) 做的就是这件事）。仓库里唯一离线可跑的测试 `tests/test_var_global_attn.py` 示范了替代方案：小 `LongformerConfig` + 随机初始化（config 构造见 [L29-L36](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/tests/test_var_global_attn.py#L29-L36)）。注意该测试只构造**单个** `LongformerSelfAttention`（[L38](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/tests/test_var_global_attn.py#L38)），所以 `attention_window=[256]` 一个元素就够；我们这次要构建**完整的** `Longformer`，因此 `attention_window`、`attention_dilation` 的列表长度必须等于层数（原因见 4.1 的 L77）。

**操作步骤**（以下为示例代码，非仓库原有；保存为 `u1_l4_practice.py`，在仓库根目录运行）：

```python
import torch
from longformer.longformer import Longformer, LongformerConfig
from longformer.sliding_chunks import pad_to_window_size

torch.manual_seed(0)

# ── 第 1 步：小配置（仿照 tests/test_var_global_attn.py 的字段设置）──
config = LongformerConfig()
config.num_hidden_layers = 2                 # 只建 2 层
config.hidden_size = 64                      # 必须能被 num_attention_heads 整除
config.num_attention_heads = 4
config.attention_probs_dropout_prob = 0.0   # 关 dropout，保证可比较
config.hidden_dropout_prob = 0.0
config.attention_window = [16, 16]           # 每层单侧窗口 16 → 序列长须为 32 的倍数
config.attention_dilation = [1, 1]           # sliding_chunks 只支持 1
config.attention_mode = 'sliding_chunks'
config.autoregressive = False

model = Longformer(config).eval()            # 直接实例化，随机初始化权重（不需要 from_pretrained）

# ── 第 2 步：造输入（无分词器；token id 只被当作词表下标，随机 id 数值上完全合法）──
seqlen = 64                                  # 恰为 32 的倍数，先不体验 padding
input_ids = torch.randint(low=2, high=1000, size=(1, seqlen))

# ── 第 3 步：三种 attention_mask 各跑一次前向 ──
mask_all_local = torch.ones((1, seqlen), dtype=torch.long)      # 情形 A：全 1（全本地）
mask_with_global = mask_all_local.clone()
mask_with_global[:, [0, 7]] = 2                                 # 情形 B：两个全局 token
mask_with_masked = mask_all_local.clone()
mask_with_masked[:, 40:] = 0                                    # 情形 C：末尾 24 个位置屏蔽

with torch.no_grad():
    out_a = model(input_ids, attention_mask=mask_all_local)[0]
    out_b = model(input_ids, attention_mask=mask_with_global)[0]
    out_c = model(input_ids, attention_mask=mask_with_masked)[0]
    out_none = model(input_ids)[0]                             # 不传掩码 → 默认全本地

print('形状：', out_a.shape, out_b.shape, out_c.shape)        # 预期都是 (1, 64, 64)
diff_ab = (out_a - out_b).abs().sum(dim=-1).gt(0).sum().item()
diff_ac = (out_a - out_c).abs().sum(dim=-1).gt(0).sum().item()
print('A vs B 不同位置数：', diff_ab)
print('A vs C 不同位置数：', diff_ac)
print('A vs 不传掩码 allclose：', torch.allclose(out_a, out_none))
print('C 中被屏蔽位置自身仍有输出：', out_c[:, 40:].abs().sum().item() > 0)

# ── 第 4 步：体验 pad_to_window_size 与「不 padding 会怎样」 ──
short_ids = torch.randint(low=2, high=1000, size=(1, 50))
short_mask = torch.ones((1, 50), dtype=torch.long)
p_ids, p_mask = pad_to_window_size(short_ids, short_mask, config.attention_window[0], 1)
print('padding 后：', p_ids.shape, p_mask.shape)               # 预期 (1, 64) (1, 64)

with torch.no_grad():
    model(short_ids, attention_mask=short_mask)               # 预期 AssertionError（50 不是 32 的倍数）
```

**需要观察的现象与预期结果**（结合 4.3、4.5 的源码推理；具体数字待本地验证）：

| 检查项 | 预期 | 依据 |
| --- | --- | --- |
| 三次前向的输出形状 | 全部 `(1, 64, 64)` | `[0]` 是 `(bsz, seqlen, hidden)` 序列输出 |
| A vs B 差异 | 几乎所有位置都不同：全局 token 自己的行被独立投影重算覆写（[longformer.py:L221-L251](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L221-L251)），而所有普通 token 的注意力也额外多出了对全局 key 的列（[L179-L187](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L179-L187)） | 4.3 的掩码分工 |
| A vs C 差异 | 位置 0–39 的输出改变（它们不再注意 40–63）；位置 40–63 自己的输出也存在但只反映「无注意力」的残差-前馈变换 | 屏蔽位置经 d_mask 从所有窗口剔除（[L157-L174](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L157-L174)） |
| A vs 不传掩码 | `allclose` 为 True | 两者都等价于「全本地」；同构对照见 [tests/test_var_global_attn.py:L43-L46](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/tests/test_var_global_attn.py#L43-L46)（掩码全 0 的内部语义 vs None，断言 allclose） |
| 不 padding 直接前向 | `AssertionError`，来自 `seqlen % (w*2) == 0` | [sliding_chunks.py:L45](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/sliding_chunks.py#L45) |

**结果记录**：把上表打印的实际数值填进去，特别记下 A vs B、A vs C 的「不同位置数」和 `allclose` 的布尔值，用一句话写下三种掩码各改变了什么。若某项与预期不符，回到 4.3 的三个派生掩码逐项核对。

**进阶（有网络与预训练权重时）**：直接运行 `python -m unittest tests.test_readme`，对照 [tests/test_readme.py:L31-L64](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/tests/test_readme.py#L31-L64) 体会它与 README 的逐行对应关系；再把本实践的三种掩码换到 README 的真实权重示例上重跑（此时需要 `RobertaTokenizer` 与 `pad_token_id=tokenizer.pad_token_id`）。

## 6. 本讲小结

- README 示例的流水线是：加载 config 并指定 `attention_mode` → 分词编码长文本成 `(1, L)` 的 id 张量 → 构造 0/1/2 三值 `attention_mask` → `pad_to_window_size` 对齐到 \(2w\) 的倍数 → 前向取 `[0]`。
- 用户掩码语义 0/1/2 在 `BertModel.forward` 中被变换成「负/零/正」的扩展掩码，注意力层再派生出 `key_padding`（屏蔽）、`extra_attention`（全局）、`remove_from_windowed`（屏蔽∪全局）三个布尔掩码；不传掩码默认全本地。
- `sliding_chunks` 用重叠分块实现窗口注意力，长度必须被 \(2w\) 整除（`view` 重排 + 两个 `assert`），`pad_to_window_size` 负责补齐，padding 位掩码为 0、自动被屏蔽。
- 模型返回元组：`[0]` 是 `(bsz, padded_seqlen, hidden_size)` 的序列输出，用前要切回真实长度；`test_readme.py` 只做冒烟断言，数值正确性由另外三个测试守护。
- 没有预训练权重也能学：仿照 `tests/test_var_global_attn.py` 用小 config 随机初始化，纯 CPU 即可复现全部现象。

## 7. 下一步学习建议

本讲只把前向当黑盒跑通，掩码变换之后发生的一切都还没有展开。下一讲建议进入 u2 单元：

1. **u2-l1（LongformerConfig 与四种 attention_mode）**：把本讲一笔带过的 config 字段、各模式的能力边界系统化。
2. **u2-l3（注意力掩码语义）**：深入三个派生掩码在窗口乘法中的具体叠加方式（d_mask 的生成技巧是重点）。
3. **u2-l6（本地注意力主链路）**：跟着张量形状走完 `LongformerSelfAttention.forward`，把本讲 4.5 的五步骨架填充成逐行精读。
4. 若你更关心「怎么训练自己的长模型」，可以先跳读 `scripts/` 目录（结构见 u1-l3），但建议至少完成 u2-l1 之后再动手。
