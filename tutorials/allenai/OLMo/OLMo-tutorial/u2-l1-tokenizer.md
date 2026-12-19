# u2-l1 · Tokenizer 封装与内置词表

## 1. 本讲目标

学完本讲，你应该能够：

1. 说清楚 `olmo.tokenizer.Tokenizer` 与 HuggingFace `tokenizers` 库的分工：OLMo 不重写分词算法，只在外面包一层「OLMo 约定」。
2. 独立使用三种加载方式：`Tokenizer.from_file`（本地/包内词表文件）、`Tokenizer.from_pretrained`（HF Hub）、`Tokenizer.from_checkpoint`（从训练 checkpoint 恢复），并理解训练入口里 `Tokenizer.from_train_config` 的三分支路径选择逻辑。
3. 解释 EOS/PAD 两个特殊 token 的语义为什么由 `ModelConfig`（而不是词表文件）说了算，以及 `vocab_size` 一致性校验的作用。
4. 画出 `encode` 的完整流程：基础分词 → 截断（含为 EOS 预留位置）→ 追加 EOS，并能预测 `truncate_direction` 为 `right` / `left` 时的输出差异。
5. 说清楚 `olmo_data` 包如何通过 `importlib_resources` 把三个内置词表 JSON（共约 7MB）随 pip 包分发、按需释放成真实文件路径。

## 2. 前置知识

### 2.1 语言模型吃什么：token id

语言模型从不直接「读文字」。在进入模型之前，文本会先被**分词器（tokenizer）**切成一个个**词元（token）**，再把每个词元映射成一个整数**词表编号（token id）**。模型看到的输入就是一个整数序列，比如：

```text
"The quick brown fox"  ──tokenizer──▶  [464, 2068, 7586, 21831]
```

本讲要读的 `olmo/tokenizer.py` 就站在「文本世界」和「id 世界」的边界上。

### 2.2 BPE 与词表文件

OLMo 用的分词算法是 **BPE（Byte-Pair Encoding，字节对编码）**：高频词整体进词表，低频词被拆成子词片段。词表本身被序列化成一个 JSON 文件（HuggingFace `tokenizers` 库的标准格式），里面包含四类信息：

- `added_tokens`：手工添加的特殊 token 及其 id；
- `normalizer` / `pre_tokenizer` / `decoder`：文本的规范化、切分与还原规则；
- `model.vocab`：「字符串 → id」的完整映射表；
- `model.merges`：BPE 的合并规则表（按顺序应用）。

后面读内置词表文件时我们会逐项对照这四类信息。

### 2.3 两个关键特殊 token：EOS 与 PAD

- **EOS（end-of-sentence，句末符）**：预训练语料里用它标记「一篇文档到此结束」，模型由此学会文档边界；生成时遇到它就停止。OLMo 在每次 `encode` 的结尾自动追加一个 EOS（详见 4.3）。
- **PAD（填充符）**：把一批不等长的样本补齐到同一长度时用的占位符。注意一个细节：OLMo 的 `Tokenizer` 在不指定 `pad_token_id` 时**直接复用 EOS**，这是 GPT-2 家族词表的常见做法（词表里本来没有专门的 pad token）。

### 2.4 本讲在整条流水线中的位置

回顾 u1-l3：训练入口构建的 dataloader 读的是**已经分好词**的 memmap 数组（`.npy` 文件），训练主循环并不现场分词。所以 `Tokenizer` 在 OLMo 仓库里主要出现在三处「离线/外围」环节：

| 使用场景 | 调用点 | 用的加载方式 |
| --- | --- | --- |
| 把原始文本制成训练数据 | [scripts/prepare_memmap_dataset.py:244](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L244) | `from_pretrained` |
| 训练时构建评估器 | [olmo/eval/__init__.py:109-114](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/eval/__init__.py#L109-L114) | `from_train_config` |
| 把 checkpoint 转成 HF 格式 | [hf_olmo/convert_olmo_to_hf.py:90-102](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/hf_olmo/convert_olmo_to_hf.py#L90-L102) | `from_checkpoint` |

理解了「谁在什么时候调用它」，下面的源码就不再是孤立的函数列表。

### 2.5 什么是「包内数据资产」（package data）

Python 包里除了 `.py` 代码，还可以带上数据文件（本仓库的词表 JSON 就是），这叫 package data。难点在于：包可能被安装成普通目录，也可能被打成 zip，代码必须不依赖「文件一定在磁盘某个固定位置」这一假设。Python 标准库的 `importlib.resources`（OLMo 用了它的后移植版本 `importlib_resources`）就是为解决这个问题设计的。记住这条伏笔，4.2 会展开。

## 3. 本讲源码地图

| 文件 | 角色 | 本讲关注点 |
| --- | --- | --- |
| [olmo/tokenizer.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/tokenizer.py) | `Tokenizer` 类，全文约 200 行 | 构造逻辑、三个加载入口、encode/decode |
| [olmo_data/data.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo_data/data.py) | 包内资产定位工具，全文 28 行 | `is_data_file` / `get_data_path` |
| [olmo_data/tokenizers/allenai_gpt-neox-olmo-dolma-v1_5.json](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo_data/tokenizers/allenai_gpt-neox-olmo-dolma-v1_5.json) | 内置词表（约 2.1MB） | JSON 结构、特殊 token 表 |
| [olmo/config.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py) | 配置 schema | `TokenizerConfig`、`TruncationDirection`、`ModelConfig.eos_token_id/pad_token_id` |
| [conftest.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/conftest.py) | pytest 全局夹具 | `tokenizer` 夹具如何构造 |
| [tests/tokenizer_test.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/tokenizer_test.py) | Tokenizer 单元测试 | 截断行为的官方断言 |
| [pyproject.toml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/pyproject.toml) | 打包配置 | 词表 JSON 如何进 wheel |

## 4. 核心概念与源码讲解

### 4.1 Tokenizer 类：给 Rust 分词器包一层 OLMo 约定

#### 4.1.1 概念说明

HuggingFace 的 `tokenizers` 库（Rust 实现，速度快）已经解决了「怎么切词」的问题。OLMo 完全不碰这部分，`Tokenizer` 只是一个**薄包装（light-weight wrapper）**，它的价值在于把 OLMo 训练体系的几条约定固化下来：

1. **EOS/PAD 的 id 由使用方（模型配置）显式给出**，而不是从词表文件里猜；
2. **截断由包装层自己做**，这样可以实现「截断时给 EOS 预留一个位置」这种定制语义；
3. **加载词表的路径可以被配置文件里的一个字符串驱动**，同一个字符串既能指本地文件、包内资产，也能指 HF Hub 上的名字。

这个类通过 `from olmo import Tokenizer` 就能导入，因为 [olmo/__init__.py:1-3](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/__init__.py#L1-L3) 对 config、model、tokenizer 三个模块做了 star 导入，而 [olmo/tokenizer.py:15](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/tokenizer.py#L15) 声明 `__all__ = ["Tokenizer"]`。

#### 4.1.2 核心流程

构造一个 `Tokenizer` 实例时发生四件事：

```text
Tokenizer.__init__(base_tokenizer, eos_token_id, pad_token_id?, truncate_to?, truncate_direction?)
   1. 持有 Rust 的 base_tokenizer，并立刻调用 no_truncation()   ← 关闭其内置截断
   2. 记录 eos_token_id（必填）
   3. pad_token_id 未提供时 → 复用 eos_token_id
   4. truncate_to 可为 None；truncate_direction 规范化为枚举（默认 right）
```

之后常用的查询属性只有三个：`vocab_size`（委托给 base）、`eos_token` / `pad_token`（把 id 反解成字符串，注意它们用 `skip_special_tokens=False` 才能显示出来）。

#### 4.1.3 源码精读

先看导入部分，它交代了这个类的全部外部依赖：[olmo/tokenizer.py:7-15](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/tokenizer.py#L7-L15) —— 第 7 行从 HF `tokenizers` 库引入底层的 `Tokenizer as BaseTokenizer`；第 9 行从 `olmo_data` 引入 `get_data_path` / `is_data_file`（4.2 讲）。

构造函数：[olmo/tokenizer.py:30-43](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/tokenizer.py#L30-L43)

```python
def __init__(self, base_tokenizer, eos_token_id, pad_token_id=None,
             truncate_to=None, truncate_direction=TruncationDirection.right):
    self.base_tokenizer = base_tokenizer
    self.base_tokenizer.no_truncation()      # L39：截断收归包装层
    self.eos_token_id = eos_token_id
    self.pad_token_id = pad_token_id if pad_token_id is not None else eos_token_id  # L41
    self.truncate_to = truncate_to
    self.truncate_direction = TruncationDirection(truncate_direction)              # L43
```

- L39 显式关闭 base tokenizer 自己的截断功能——JSON 里 `"truncation": null` 时本来就等于没有，这一行是把「截断只由我来做」写成硬保证；
- L41 是本讲第一条重要约定：**PAD 缺省即 EOS**；
- L43 把字符串转成枚举，所以调用方传 `"left"` 或 `TruncationDirection.left` 都可以。

三个只读属性：[olmo/tokenizer.py:45-55](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/tokenizer.py#L45-L55) —— `vocab_size` 直接调用 base 的 `get_vocab_size()`；`eos_token` / `pad_token` 各自把对应 id 传给 `decode(..., skip_special_tokens=False)`，把特殊 token「原样显示」出来。

对应的配置默认值在 ModelConfig 里：[olmo/config.py:423-431](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L423-L431) —— `eos_token_id: int = 50256`、`pad_token_id: int = 50256`，注释明确写着 pad 默认取 EOS 的 id。这两个默认值等价于 GPT-2 的约定（50256 正是 GPT-2 词表的最后一个 id，也是它的 ``）。

测试夹具是最小的使用样例：[conftest.py:57-59](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/conftest.py#L57-L59) 用 `Tokenizer.from_pretrained("gpt2")` 造夹具；[conftest.py:76](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/conftest.py#L76) 则在 `TrainConfig` 里写 `TokenizerConfig(identifier="gpt2")`，这正是训练配置里词表的声明方式。

#### 4.1.4 代码实践

**目标**：亲手构造一个 `Tokenizer`，验证「PAD 缺省复用 EOS」和「EOS 默认取词表最后一个 id」两条规则。

**操作步骤**（示例代码，需先按 u1-l1 安装好 `ai2-olmo`；加载原理见 4.2，此处先会用即可）：

```python
# 示例代码：practice_41.py
from olmo_data import get_data_path
from olmo.tokenizer import Tokenizer

with get_data_path("tokenizers/allenai_gpt-neox-olmo-dolma-v1_5.json") as path:
    tok = Tokenizer.from_file(path)   # 故意不传 eos_token_id / pad_token_id

print("vocab_size  =", tok.vocab_size)
print("eos_token_id =", tok.eos_token_id)
print("pad_token_id =", tok.pad_token_id)
print("eos_token   =", repr(tok.eos_token))
```

**需要观察的现象**：`eos_token_id` 与 `pad_token_id` 两个数字完全相同；`eos_token` 是一个尖括号包裹的特殊字符串。

**预期结果**：`vocab_size = 50280`；`eos_token_id = pad_token_id = 50279`；`eos_token = ''`（即 ``）。推理依据：[olmo/tokenizer.py:108](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/tokenizer.py#L108) 在不传 EOS 时取 `vocab_size - 1`，而该词表共 50280 个 id、最后一个 id（50279）对应 ``（已直接从词表 JSON 第 50568 行确认）。若与你的运行结果不符，请回贴输出对照排查。**待本地验证**（本讲作者未代跑）。

#### 4.1.5 小练习与答案

**练习 1**：既然 HF `tokenizers` 自带截断功能，为什么 `__init__` 还要调用 `no_truncation()`？

**答案**：因为包装层要实现「截断时为 EOS 预留一个位置」的定制语义（见 4.3 的 `truncate_to -= 1`），base 的截断做不到这一点。关闭它并自己实现，可以保证截断行为只有一处定义，避免两套逻辑叠加出不可预期的结果。

**练习 2**：`Tokenizer.from_pretrained("gpt2")` 不传 `eos_token_id` 会得到多少？这个默认值对任何词表都成立吗？

**答案**：GPT-2 词表大小 50257，默认取 `50257 - 1 = 50256`，恰好是 GPT-2 的 ``。但对其他词表，「最后一个 id」未必是 EOS——这只是对 GPT-2 家族的巧合性合理默认。所以训练配置里总是从 `ModelConfig` 显式传入（见 4.2）。

**练习 3**：`tok.pad_token` 为什么可能打印出空字符串或者和 `eos_token` 相同的内容？

**答案**：`pad_token_id` 缺省等于 `eos_token_id`（L41），所以 `pad_token` 自然就是 EOS 的字符串。若词表里的 pad/EOS 解码后视觉上「不可见」（比如是空白串），`repr()` 能帮助你看清实际字符。

---

### 4.2 数据资产加载：三条加载路径与 olmo_data 内置词表

#### 4.2.1 概念说明

配置文件里声明词表的只有一个字符串（`tokenizer.identifier`）。OLMo 允许这个字符串有三种「身份」，按优先级依次尝试：

| 优先级 | 判定条件 | identifier 举例 | 加载方式 |
| --- | --- | --- | --- |
| 1 | 本地文件系统里存在该路径 | `/home/me/my-tokenizer.json` | `from_file` |
| 2 | `olmo_data` 包内存在该**相对**路径 | `tokenizers/allenai_gpt-neox-olmo-dolma-v1_5.json` | 释放临时路径后 `from_file` |
| 3 | 其他一切情况 | `gpt2`、`allenai/gpt-neox-olmo-dolma-v1_5` | `from_pretrained`（HF Hub） |

例如 tiny 配置 [configs/tiny/OLMo-20M.yaml:65-67](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L65-L67) 写的 `identifier: tokenizers/allenai_gpt-neox-olmo-dolma-v1_5.json` 就命中第 2 行：它不是仓库根目录下的路径，而是 **`olmo_data` 包内的相对路径**。这个设计的价值：

- **离线可复现**：词表随 `pip install ai2-olmo` 一起装进本地，训练不依赖 Hub 的可用性；
- **版本锁定**：词表和代码同版本发布，杜绝「Hub 上词表悄悄更新导致复现失败」；
- **同一字符串可在本地覆盖**：优先级 1 允许你放一个同名本地文件来做实验。

仓库内置的三个词表文件（`olmo_data/tokenizers/` 目录）：`allenai_dolma2.json`（OLMo2 系列，约 2.7MB）、`allenai_eleuther-ai-gpt-neox-20b-pii-special.json`（OLMo-1B/7B 官方配置）、`allenai_gpt-neox-olmo-dolma-v1_5.json`（tiny 系列）。对应的配置事实：[configs/official-0724/OLMo-1B.yaml:54-56](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0724/OLMo-1B.yaml#L54-L56) 用 pii-special 词表、[configs/official-0425/OLMo2-1B-stage1.yaml:69-71](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L69-L71) 用 dolma2 词表。

#### 4.2.2 核心流程

训练场景下的加载决策（`from_train_config`）：

```text
输入: TrainConfig（含 tokenizer.identifier 与 model.eos_token_id / pad_token_id / vocab_size）
 ── identifier 是本地文件？ ──是──▶ from_file(该路径)
 │                              否
 ├── identifier 是 olmo_data 包内文件？ ──是──▶ with get_data_path(相对路径):
 │                                             from_file(释放出的真实路径)
 │                              否
 └── from_pretrained(identifier)            # 走 HF Hub
之后（无论哪条路径）:
   if model.vocab_size != tokenizer.vocab_size:
       raise OLMoConfigurationError("vocab size mismatch between config and tokenizer")
```

从 checkpoint 恢复（`from_checkpoint`）则是同一套三分支，只是配置来源不同：先 `cached_path` 拿到 checkpoint 目录里的 `config.yaml`，再用 u1-l4 讲过的 `BaseConfig.load(..., key=...)` 分别取出 `tokenizer` 段和 `model` 段，然后走同样的三分支和同样的 vocab 校验。这样保证「评估/转换时用的词表」和「训练时用的词表」来自同一份落盘配置。

`olmo_data` 侧的机制只有两个函数：

```text
is_data_file(rel)   →  importlib_resources.files("olmo_data").joinpath(rel).is_file()
get_data_path(rel)  →  上下文管理器：as_file(...) 把 Traversable 释放成真实文件路径，
                       离开 with 块时清理临时文件（zip 安装场景）
```

#### 4.2.3 源码精读

**加载入口一：`from_train_config`**（训练入口最常用）：[olmo/tokenizer.py:57-82](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/tokenizer.py#L57-L82)。这段代码把 4.2.2 的伪代码逐行落地：

- L60 用 `Path(tokenizer_identifier).is_file()` 判定本地文件分支；
- L67-L73 判定包内资产分支，注意 `with get_data_path(...) as tokenizer_path` 的写法——真实路径只在 with 块内有效；
- L74-L79 兜底走 Hub；三个分支都把 `config.model.eos_token_id` / `pad_token_id` 传下去；
- L80-L81 做词表大小一致性校验，不一致抛 `OLMoConfigurationError`。

**加载入口二：`from_pretrained`（Hub）**：[olmo/tokenizer.py:84-95](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/tokenizer.py#L84-L95) —— `BaseTokenizer.from_pretrained(identifier)` 从 Hub 拉取 `tokenizer.json`；L94 在调用方没给 EOS 时默认取 `get_vocab_size() - 1`。

**加载入口三：`from_file`（本地/包内文件）**：[olmo/tokenizer.py:97-109](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/tokenizer.py#L97-L109) —— 与 `from_pretrained` 完全对称，只是数据源换成磁盘文件；docstring 顺带告诉你这种文件可以用 `BaseTokenizer.save()` 生成。

**加载入口四：`from_checkpoint`**：[olmo/tokenizer.py:111-146](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/tokenizer.py#L111-L146) —— L116 惰性导入 `cached_path`（支持本地与 S3 等远端 checkpoint）；L119-L121 加载 `config.yaml` 并分别用 `key="tokenizer"` / `key="model"` 取出两段配置；L124-L143 是与 `from_train_config` 一模一样的三分支；L144-L145 同样的 vocab 校验。HF 转换脚本正是用它来恢复词表：[hf_olmo/convert_olmo_to_hf.py:91](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/hf_olmo/convert_olmo_to_hf.py#L91)。

**包内资产的实现**（本讲读的第二个源码文件，全文 28 行）：[olmo_data/data.py:9-10](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo_data/data.py#L9-L10) 定义核心：`importlib_resources.files("olmo_data").joinpath(rel)` 返回一个 `Traversable`（可遍历资源对象，不保证是磁盘文件）；[olmo_data/data.py:17-18](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo_data/data.py#L17-L18) 的 `is_data_file` 只是在它上面调 `is_file()`；[olmo_data/data.py:21-27](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo_data/data.py#L21-L27) 的 `get_data_path` 是个上下文管理器，用 `importlib_resources.as_file(...)` 把 `Traversable` **释放成真实文件路径**再 yield 出来——普通目录安装时它直接就是包内那个文件的路径；zip 安装时 `as_file` 会先解压到临时目录，with 块结束后自动清理。末尾的 `finally: pass` 不做任何事，真正的清理都由 `as_file` 完成。

**打包配置**：这些 JSON 能进 pip 包靠两行配置——[pyproject.toml:65-70](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/pyproject.toml#L65-L70) 里 `include-package-data = true` 加上 `olmo_data = ["**"]`（把 olmo_data 目录下所有文件都标记为包数据），依赖 `importlib_resources` 声明在 [pyproject.toml:27](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/pyproject.toml#L27)。

**内置词表文件长什么样**（以 dolma-v1_5 词表为例，你可以直接点开 permalink 阅读）：开头是版本与两个空配置——[olmo_data/tokenizers/allenai_gpt-neox-olmo-dolma-v1_5.json:1-10](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo_data/tokenizers/allenai_gpt-neox-olmo-dolma-v1_5.json#L1-L10)，注意 `"truncation": null`——词表本身不声明截断，印证了 4.1 里「截断由包装层负责」的说法。第 5 行起是 `added_tokens`，其中第一个特殊 token 是 `<|padding|>`（id 1）；EOS 的登记项在 [olmo_data/tokenizers/allenai_gpt-neox-olmo-dolma-v1_5.json:249-256](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo_data/tokenizers/allenai_gpt-neox-olmo-dolma-v1_5.json#L249-L256)：id 50279、内容 ``、`"special": true`。处理管线在 [olmo_data/tokenizers/allenai_gpt-neox-olmo-dolma-v1_5.json:259-287](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo_data/tokenizers/allenai_gpt-neox-olmo-dolma-v1_5.json#L259-L287)：normalizer 是 NFC（Unicode 规范化），pre_tokenizer / post_processor / decoder 都是 ByteLevel，BPE 模型从第 288 行的 `vocab` 与第 50570 行的 `merges` 开始。把关键 id 整理成表：

| token id | 字符串 | 词表中的 `special` 标记 |
| --- | --- | --- |
| 0 | `|||IP_ADDRESS|||` | false |
| 1 | `<|padding|>` | true |
| 50277 | `|||EMAIL_ADDRESS|||` | false |
| 50278 | `|||PHONE_NUMBER|||` | false |
| 50279 | `` | true |

（这些占位符是 Dolma 数据清洗的痕迹：语料制作阶段把 IP/邮箱/电话替换成占位符，模型不会学到真实隐私数据。）

**一个值得注意的配置事实**：tiny 配置 [configs/tiny/OLMo-20M.yaml:32-35](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L32-L35) 声明 `vocab_size: 50280`、`eos_token_id: 0`、`pad_token_id: 1`——pad 恰好对应 `<|padding|>`；而官方 0724 配置（OLMo-1B/7B）用 `eos_token_id: 50279`（[configs/official-0724/OLMo-1B.yaml:33](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0724/OLMo-1B.yaml#L33)），OLMo2 系列用 `eos_token_id: 100257`（[configs/official-0425/OLMo2-1B-stage1.yaml:36](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L36)）。这印证了本讲的核心观点：**「谁是 EOS」是模型配置层的约定，词表 JSON 只登记 id 和字符串，并不携带角色语义**。tiny 系列选择 `eos_token_id: 0` 的动机仓库文档中没有说明（待确认）；框架层面它完全合法，因为 from_train_config 只校验 vocab_size，不校验 EOS 的合理性。它的实际影响发生在数据侧——构建数据集时这两个 id 会被传给 `MemMapDataset` 用于生成 attention mask 和文档边界（[olmo/data/__init__.py:47-48](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L47-L48)，细节在 u2-l2 展开）。

#### 4.2.4 代码实践

**目标**：亲手验证三分支路径选择与 vocab 校验。

**操作步骤**（示例代码）：

```python
# 示例代码：practice_42.py
from olmo.config import ModelConfig, TokenizerConfig, TrainConfig
from olmo_data import is_data_file
from olmo.tokenizer import Tokenizer

# 1) 包内资产判定
print(is_data_file("tokenizers/allenai_gpt-neox-olmo-dolma-v1_5.json"))  # 预期 True
print(is_data_file("tokenizers/does-not-exist.json"))                     # 预期 False

# 2) 走 from_train_config：包内分支
cfg = TrainConfig(
    model=ModelConfig(vocab_size=50280, eos_token_id=50279, pad_token_id=1),
    tokenizer=TokenizerConfig(identifier="tokenizers/allenai_gpt-neox-olmo-dolma-v1_5.json"),
)
tok = Tokenizer.from_train_config(cfg)
print("eos/pad =", tok.eos_token_id, tok.pad_token_id)  # 预期 50279 1

# 3) 故意制造 vocab 不匹配
bad = TrainConfig(
    model=ModelConfig(vocab_size=4096),   # 词表明明有 50280 个 id
    tokenizer=TokenizerConfig(identifier="tokenizers/allenai_gpt-neox-olmo-dolma-v1_5.json"),
)
try:
    Tokenizer.from_train_config(bad)
except Exception as e:
    print(type(e).__name__, "->", e)      # 预期 OLMoConfigurationError: vocab size mismatch ...
```

**需要观察的现象**：第 2 步正常返回且 EOS/PAD 来自 `ModelConfig` 而非词表；第 3 步抛出异常，异常消息正是源码 L81 的字符串。

**预期结果**：`True` / `False` / `50279 1` / `OLMoConfigurationError -> vocab size mismatch between config and tokenizer`。第 1、4 行由 [olmo_data/data.py:17-18](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo_data/data.py#L17-L18) 与 [olmo/tokenizer.py:80-81](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/tokenizer.py#L80-L81) 直接保证。**待本地验证**。

**延伸（可选）**：用 `tokenizers.Tokenizer.from_pretrained("gpt2").save("my-gpt2.json")` 在当前目录生成一个词表文件，再把 `identifier` 换成 `"my-gpt2.json"`，观察第 60 行的本地文件分支被命中（此时必须把 `model.vocab_size` 设为 50257 才能通过校验）。

#### 4.2.5 小练习与答案

**练习 1**：`identifier: "tokenizers/allenai_dolma2.json"` 会走哪个分支？为什么它不是「本地文件」分支？

**答案**：走包内资产分支。`Path("tokenizers/allenai_dolma2.json").is_file()` 以**当前工作目录**为基准，通常不存在这个相对路径，于是落到 `is_data_file` 判定——它以 `olmo_data` 包根为基准，命中内置的 dolma2 词表。

**练习 2**：把词表打进 pip 包、而不是训练时再从 HF Hub 下载，除了离线可用还有什么好处？

**答案**：版本锁定——词表与代码同版本发布（[pyproject.toml:68-70](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/pyproject.toml#L68-L70)），复现训练时不会因为 Hub 上的词表被更新而失效；同时 checkpoint 里的 `config.yaml` 记录的 identifier 在任何装了同版本 ai2-olmo 的机器上都能解析，契合 OLMo「可复现」的核心理念。

**练习 3**：`from_checkpoint` 里为什么要同时加载 `TokenizerConfig` 和 `ModelConfig` 两段配置？

**答案**：identifier 来自 `TokenizerConfig`（L120），而 `eos_token_id` / `pad_token_id` / `vocab_size` 来自 `ModelConfig`（L121）。EOS/PAD 的语义在模型侧，词表文件本身不携带，所以恢复词表必须两段都读——这也是 u1-l4「配置随 checkpoint 走」的落点。

---

### 4.3 编码与解码：EOS 追加与截断方向

#### 4.3.1 概念说明

`encode` 是本讲最常被调用也最容易踩坑的方法。它做的不只是「查表切词」，而是一条三段式流水线：

1. **基础分词**：交给 Rust 的 `base_tokenizer.encode_batch`，得到每句的 id 序列；
2. **截断**：如果设置了 `truncate_to`，先截断——且当要追加特殊 token 时，**截断目标会先减 1，给 EOS 留出位置**；
3. **追加 EOS**：`add_special_tokens=True`（默认）时在结尾补一个 EOS（若结尾已经是 EOS 则不重复补）。

截断方向由 `TruncationDirection` 枚举控制：`right`（默认）砍掉右边的 token（保留开头），`left` 砍掉左边的（保留结尾）。对一句 \( n \) 个 token 的话截到 \( k \) 个：`right` 保留 \( x_1,\dots,x_k \)，`left` 保留 \( x_{n-k+1},\dots,x_n \)。LLM 的常见选择是 `right`（保留开头，符合人的阅读习惯）；想保留「最近发生的内容」时用 `left`。

#### 4.3.2 核心流程

```text
encode(input) = encode_batch([input])[0]

encode_batch(inputs, add_special_tokens=True):
    k = self.truncate_to
    if k is not None and add_special_tokens:
        k -= 1                                  # 给 EOS 预留一个位置
    encodings = base_tokenizer.encode_batch(inputs)   # 不做任何截断/添加
    for enc in encodings:
        ids = _truncate(enc.ids, k, self.truncate_direction)
        if add_special_tokens:
            ids = add_special_tokens(ids)       # 末尾无 EOS 时追加一个
        输出 ids

decode(ids, skip_special_tokens=True):
    → base_tokenizer.decode(ids, skip_special_tokens=...)
```

注意两个默认值的配合：`decode` 默认**跳过**特殊 token，所以你平时 decode 看不到 EOS 尾巴；`Tokenizer.eos_token` 属性专门用 `skip_special_tokens=False` 把它显出来。

#### 4.3.3 源码精读

**追加 EOS**：[olmo/tokenizer.py:148-154](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/tokenizer.py#L148-L154) —— 只有当序列为空或末尾不是 EOS 时才 append，幂等设计：重复 encode 已带 EOS 的文本不会堆出两个 EOS。紧随其后的 [olmo/tokenizer.py:156-157](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/tokenizer.py#L156-L157) 声明单个序列会追加 1 个特殊 token（句子对是 2，OLMo 是纯语言模型用不到）。

**截断本体**：[olmo/tokenizer.py:159-167](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/tokenizer.py#L159-L167) —— `len(input_ids) <= truncate_to` 时原样返回；`left` 分支取切片 `input_ids[len-k:]`（保留末尾 k 个）；否则（right）取 `input_ids[:-(len-k)]`（保留开头 k 个）。

**encode 与 encode_batch**：[olmo/tokenizer.py:169-192](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/tokenizer.py#L169-L192) —— L179-L181 是「给 EOS 留位」的减法；L183 调用 base 分词（此时 base 已被 `no_truncation()` 禁止截断）；L186-L190 对每个结果先截断、再按需补 EOS。

**decode**：[olmo/tokenizer.py:194-198](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/tokenizer.py#L194-L198) —— 一行委托，`skip_special_tokens` 默认 True。

**配置层**：[olmo/config.py:680-682](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L680-L682) 定义 `TruncationDirection`（`right` / `left` 两个成员的 StrEnum）；[olmo/config.py:685-688](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L685-L688) 定义 `TokenizerConfig`：`identifier` 默认 `"gpt2"`、`truncate_direction` 默认 `right`。

**官方测试怎么断言这套行为**（本讲实践的直接依据）：[tests/tokenizer_test.py:8-24](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/tokenizer_test.py#L8-L24) 的 `test_encode`：把 `truncate_to` 设为 16 后编码一段长文本，断言 `len(input_ids) == 16`；`add_special_tokens=True` 时**最后一位必须是 EOS 且前 15 位等于完整序列的前 15 位**；`add_special_tokens=False` 时则直接是完整序列的前 16 位、末尾不是 EOS。[tests/tokenizer_test.py:27-44](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/tokenizer_test.py#L27-L44) 的 `test_encode_batch` 对批量接口做同样断言。这套断言就是 4.3.2 伪代码的精确版本。

**在数据准备中的真实用法**：[scripts/prepare_memmap_dataset.py:73-104](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L73-L104) 的 `tokenize_file` 逐行读 json.gz 文档流，L100 用 `tokenizer.encode(text, add_special_tokens=True)` 产出 id 序列——每篇文档都以一个 EOS 结尾，这正是后续 memmap 数据能按 EOS 切分文档边界的原因（u2-l2 详细展开）。

**一个源码阅读发现**：`TokenizerConfig.truncate_direction` 字段在**当前 HEAD** 并没有被 `from_train_config` / `from_checkpoint` 传给 `Tokenizer`——两个入口只透传 `eos_token_id` / `pad_token_id`（见 4.2.3 的 L57-L82 / L111-L146），因此经这两条路径得到的 `Tokenizer`，其 `truncate_direction` 永远是类默认值 `right`，恰好与配置字段的默认值一致，日常行为看不出差异。仓库内对该属性可见的消费点是 HF 转换脚本读实例属性（[hf_olmo/convert_olmo_to_hf.py:94](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/hf_olmo/convert_olmo_to_hf.py#L94)），而实例上的值同样来自类默认。教学价值：**「配置里有这个字段」和「这个字段真的被消费」是两回事**——这正是 u1-l5「沿消费点读配置」方法论的用武之地。

#### 4.3.4 代码实践

**目标**：复现官方测试 `test_encode` 的断言，并对比两种截断方向。

**操作步骤**（示例代码，思路完全对齐 [tests/tokenizer_test.py:8-24](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/tokenizer_test.py#L8-L24)）：

```python
# 示例代码：practice_43.py
from olmo_data import get_data_path
from olmo.tokenizer import Tokenizer

TEXT = ("Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod "
        "tempor incididunt ut labore et dolore magna aliqua.")

with get_data_path("tokenizers/allenai_gpt-neox-olmo-dolma-v1_5.json") as path:
    tok = Tokenizer.from_file(path, eos_token_id=50279)

full = tok.encode(TEXT)                     # 不截断
print("完整长度:", len(full), "末尾是 EOS:", full[-1] == tok.eos_token_id)

tok.truncate_to = 16                        # 测试里也是这样直接改属性
for direction in ("right", "left"):
    tok.truncate_direction = direction
    ids = tok.encode(TEXT)
    print(f"{direction:>5}: len={len(ids)}  前3={ids[:3]}  后3={ids[-3:]}")
    print("      最后一位是 EOS:", ids[-1] == tok.eos_token_id)
    print("      前15位 == 完整序列前15位:", ids[:-1] == full[:15])

tok.truncate_to = None                      # 复位
print("decode 跳过特殊token:", repr(tok.decode(full)))
print("decode 保留特殊token:", repr(tok.decode(full, skip_special_tokens=False)))
```

**需要观察的现象**：两个方向的输出长度都是 16；`right` 时前 15 位等于完整序列的前 15 位（末位是 EOS）；`left` 时保留的是完整序列**靠后**的 15 个 token 再补 EOS；默认 decode 看不到结尾的 ``，`skip_special_tokens=False` 时能看到。

**预期结果**：`right` 分支的三行断言应当全部为 True——这由 [tests/tokenizer_test.py:18-21](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/tokenizer_test.py#L18-L21) 官方断言背书；`left` 分支的「前 15 位 == 完整序列前 15 位」应当为 False（它取的是后段）。具体的 token 数值与 True/False 组合**待本地验证**。也可以直接跑仓库的官方测试来对照：`CUDA_VISIBLE_DEVICES='' pytest -v tests/tokenizer_test.py`。

#### 4.3.5 小练习与答案

**练习 1**：`truncate_to=16`、`add_special_tokens=True`、方向 `right`：最终序列多长？由哪几部分组成？

**答案**：16 个 = 完整序列**前 15 个**正文 token + 1 个 EOS。截断目标先 `16 - 1 = 15`（[olmo/tokenizer.py:179-181](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/tokenizer.py#L179-L181) 留位），right 取前 15 个（L167），再补 EOS（L188-L189）。

**练习 2**：同一句话、同样 `truncate_to=16`，把方向换成 `left`，输出与 `right` 有何不同？

**答案**：`left` 保留原序列**最后** 15 个 token（L165 的切片 `input_ids[len-15:]`）再补 EOS；适合「必须保留结尾信息」的场景，但注意它把句子开头丢了。

**练习 3**：为什么 `tok.decode(tok.encode(s))` 通常看不到结尾的 ``，而 `tok.eos_token` 属性却显示得出来？

**答案**：`decode` 默认 `skip_special_tokens=True`，`` 在词表里登记为 `special: true`（[olmo_data/tokenizers/allenai_gpt-neox-olmo-dolma-v1_5.json:249-256](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo_data/tokenizers/allenai_gpt-neox-olmo-dolma-v1_5.json#L249-L256)）会被过滤；`eos_token` 属性（L50-L51）显式用了 `skip_special_tokens=False`。

---

## 5. 综合实践

**任务**：写一个「词表体检」小脚本，把本讲三个最小模块（Tokenizer 类、数据资产加载、编码与解码）串成一条完整链路：**取出内置词表 → 加载 → 编码两句英文 → 解码回去 → 打印 vocab_size 与 EOS 信息**。

**前置条件**：按 u1-l1 完成安装（`pip install -e .[all]` 或 `pip install ai2-olmo`），无需 GPU、无需网络（词表来自包内资产）。

**操作步骤**：

```python
# 示例代码：tokenizer_tour.py
from olmo_data import get_data_path, is_data_file
from olmo.tokenizer import Tokenizer

REL = "tokenizers/allenai_gpt-neox-olmo-dolma-v1_5.json"
SENTENCES = [
    "The quick brown fox jumps over the lazy dog.",
    "OLMo is a fully open language model developed by AI2.",
]

# 第 1 步：数据资产加载——确认包内有这个词表，并释放出真实路径
assert is_data_file(REL), f"{REL} 不在 olmo_data 包内，请检查安装"
with get_data_path(REL) as path:
    print("词表释放出的路径:", path)
    # 第 2 步：加载（EOS/PAD 显式来自模型侧的约定，模拟 official-0724 的取值）
    tok = Tokenizer.from_file(path, eos_token_id=50279, pad_token_id=1)

# 第 3 步：打印基本信息
print("vocab_size  =", tok.vocab_size)
print("eos_token_id =", tok.eos_token_id, "| eos_token =", repr(tok.eos_token))
print("pad_token_id =", tok.pad_token_id, "| pad_token =", repr(tok.pad_token))

# 第 4 步：编码两句英文再解码回来
for s in SENTENCES:
    ids = tok.encode(s)                       # 默认 add_special_tokens=True
    print(f"\n原文: {s}")
    print("ids   =", ids)
    print("长度   =", len(ids), "| 结尾是 EOS:", ids[-1] == tok.eos_token_id)
    print("解码(默认跳过特殊token) =", repr(tok.decode(ids)))
    print("解码(保留特殊token)     =", repr(tok.decode(ids, skip_special_tokens=False)))
```

运行：`python tokenizer_tour.py`。

**需要观察的现象**：

1. `get_data_path` 打印的路径指向你 site-packages 里 `olmo_data/tokenizers/` 下的那个 JSON（普通安装时并非临时文件）；
2. 两句话的 `decode(默认)` 结果与原文一致、肉眼看不到 EOS；`decode(保留)` 末尾多出 ``；
3. 每句 ids 的最后一个数字都是 50279；
4. `pad_token` 是 `<|padding|>`，说明 PAD 与 EOS 这次是**分开**的两个 id。

**预期结果**：`vocab_size = 50280`、`eos_token_id = 50279`、`eos_token = ''`、`pad_token = '<|padding|>'` 这四项由词表 JSON 内容与 [olmo/tokenizer.py:97-109](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/tokenizer.py#L97-L109)、L41 的逻辑直接确定；每句的具体 token 数量与 id 序列**待本地验证**（取决于 BPE 切分结果）。若第 4 步现象与上述不符，回头对照 4.3.2 的流程图定位是哪一环出了问题。

**延伸任务（选做）**：把 `eos_token_id=50279, pad_token_id=1` 删掉（恢复默认「pad 复用 eos」），重跑一次并对比 `pad_token` 的输出变化；再给 `Tokenizer.from_file` 传 `truncate_to=16` 和两种 `truncate_direction`，把 4.3 的截断实验融进同一个脚本。

## 6. 本讲小结

- `olmo.tokenizer.Tokenizer` 是 HF `tokenizers` 的薄包装：分词算法交给 Rust，OLMo 只固化「EOS 追加、PAD 复用、截断预留 EOS 位、vocab 校验」四条约定，构造时用 `no_truncation()` 把截断职责收归包装层。
- 一个 `tokenizer.identifier` 字符串按「本地文件 → `olmo_data` 包内相对路径 → HF Hub」的优先级解析（`from_train_config` / `from_checkpoint` 共用该逻辑），加载后强制校验 `model.vocab_size == tokenizer.vocab_size`，不一致直接抛 `OLMoConfigurationError`。
- EOS/PAD 的语义由 `ModelConfig` 声明（官方配置分别是 50279 / 100257，tiny 系列是 0 / 1），词表 JSON 只登记 id 与字符串——「谁是 EOS」是配置层约定，不是词表属性。
- `olmo_data` 靠 `importlib_resources.files().joinpath()` 定位包内资产、`as_file()` 上下文管理器释放真实路径，配合 `pyproject.toml` 的 `olmo_data = ["**"]` 打包配置，实现三个内置词表 JSON 随 pip 包离线分发。
- `encode` 三段式：base 分词 → 截断（`truncate_to` 先减 1 给 EOS 留位；`right` 保开头、`left` 保结尾）→ 末尾无 EOS 则追加；`decode` 默认跳过特殊 token。
- 源码阅读方法：配置字段要沿消费点验证——`TokenizerConfig.truncate_direction` 在当前 HEAD 并未真正流入 `Tokenizer`，只是默认值恰好一致。

## 7. 下一步学习建议

- **下一讲 u2-l2（MemMapDataset）**：本讲的 `encode` 产出的是 Python 列表，而训练吃的是 numpy 内存映射数组。下一讲看 `MemMapDataset` 如何把 4.2 提到的 `eos_token_id` / `pad_token_id` 用于生成文档边界（`doc_lens`）与 attention mask，把「token id 世界」变成「训练实例」。
- **u2-l3（数据准备）**：看 [scripts/prepare_memmap_dataset.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py) 如何用本讲的 `Tokenizer.encode` 多进程地把 json.gz 文档流变成 memmap 数组——`tokenize_file`（L73-L104）你已经在 4.3.3 见过一半了。
- **顺带复习**：回头再看 [conftest.py:57-59](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/conftest.py#L57-L59) 和 [tests/tokenizer_test.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/tokenizer_test.py)，确认你现在能不假思索地说出每个断言对应哪一行实现。
- **远期伏笔**：HF 生态那侧还有一个「带角色语义」的 tokenizer 封装（`hf_olmo/tokenization_olmo_fast.py` 的 `OLMoTokenizerFast`），它显式携带 `pad_token`/`eos_token` 属性，与本讲的极简风格形成对照，u7-l3 讲 HuggingFace 集成时会展开。
