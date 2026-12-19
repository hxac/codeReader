# u2-l2 · MemMapDataset：内存映射训练数据

## 1. 本讲目标

学完本讲，你应该能够：

1. 说清楚 `MemMapDataset` 是什么：一个 PyTorch `Dataset`，把一个或多个「装满 token id 的二进制文件」按 `chunk_size` 切成一个个训练实例，供 DataLoader 按索引取样。
2. 解释类名里「内存映射」的真实机制：它并不依赖 `np.memmap`，而是**按字节区间按需读取**（`get_bytes_range`），因此同一份代码可以无差别地吃本地文件与 `s3://`、`gs://`、`http(s)://` 远端路径。
3. 独立推导核心数量关系：一个 \( N \) 个 token 的文件在 `chunk_size = C` 下产出 \( \lfloor N/C \rfloor \) 个实例，余数 \( N \bmod C \) 个 token 被丢弃；每个实例在文件中的字节起点是 \( i \cdot s \cdot C \)（\( s \) 为每个 token 的字节数）。
4. 掌握 `label_mask`、`generate_attention_mask`、`generate_doc_lengths`、`metadata`、`instance_filter` 五个可选功能的配置方式（全部经由 `DataConfig` 接线）。
5. 理解实例过滤（`InstanceFilterConfig`）的周期重复检测算法，并说出 `instance_mask=False` 的样本最终的命运：不删除、而是把 label 置 `-100` 让损失忽略。

## 2. 前置知识

### 2.1 从 token 列表到 token 数组

上一讲（u2-l1）我们看到，`Tokenizer.encode` 产出的是 Python 列表 `[464, 2068, ...]`，并且每次编码都会在结尾追加 EOS。训练时真正被消费的，是把成千上万篇文档的 token 列表**首尾相接拼成的一维整数数组**。本讲的 `MemMapDataset` 就站在「token 数组」这一侧，它有一条重要约定写在类文档里：**它不会往数据里添加任何特殊 token**——如果你需要文档之间的 EOS 分隔符，它们必须已经在数组里（这正是上一讲 `encode` 自动补 EOS 的原因）。见 [olmo/data/memmap_dataset.py:L29-L30](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/memmap_dataset.py#L29-L30)。

### 2.2 「内存映射」解决什么问题

官方 OLMo-2 7B 模型的训练数据是数万亿 token，折算成二进制数组是几 TB 到几十 TB——任何一台机器的内存都装不下。**内存映射（memory map）**的思路是：不在启动时把数据读进内存，而是「需要哪一段就只读哪一段」，其余留在磁盘上。操作系统层面的 `np.memmap` 靠虚拟内存机制实现这一点，但它**只能作用于本地文件**。OLMo 的数据放在 S3/GCS 对象存储上，没有「mmap 系统调用」可用，所以仓库自己实现了一层等价物：按**字节区间**读取（S3 的 Range 请求、HTTP 的 Range 头都能表达「只要第 a 到 b 字节」）。这是本讲最重要的设计洞察：`MemMapDataset` 名字里的 memmap 是历史叫法，实体是一套「按需字节读取」抽象。

### 2.3 PyTorch Dataset 协议

PyTorch 的 `torch.utils.data.Dataset` 只要求实现两个方法：`__len__()`（数据集有多少个实例）和 `__getitem__(index)`（取第 index 个实例，返回一个字典）。DataLoader 负责反复调用它们来组装 batch，并支持负索引（`ds[-1]` 表示最后一个）。理解这个协议，你就知道源码里每个方法「为谁而写」。

### 2.4 一个必须现在就记住的坑：`.npy` 后缀 ≠ `np.save` 格式

仓库里训练数据文件都以 `.npy` 结尾，但它们是**不带任何文件头的裸二进制数组**——没有 `np.save` 那种约 128 字节的格式头。证据有两处：官方测试用 `np.memmap(mode="w+")` 写文件（[tests/data/memmap_dataset_test.py:L11-L13](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/data/memmap_dataset_test.py#L11-L13)），官方数据生产脚本同样用 `np.memmap(mode="w+", ...)` 创建输出（[scripts/prepare_memmap_dataset.py:L181](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L181)）。`MemMapDataset` 完全按 `文件字节数 ÷ 单元素字节数` 来推算 token 数，**如果你用 `np.save()` 生成数据，格式头会被当成正文 token，所有偏移全部错位**。本讲所有实践因此统一用 `np.memmap(mode="w+")`（或 `ndarray.tofile`）写文件。

## 3. 本讲源码地图

| 文件 | 角色 | 本讲关注点 |
| --- | --- | --- |
| [olmo/data/memmap_dataset.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/memmap_dataset.py) | 本讲主角，`MemMapDataset` 全部实现（约 250 行） | 全文件 |
| [olmo/data/util.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/util.py) | 数据工具：周期重复检测、文档长度计算 | `find_periodic_sequences`、`get_document_lengths` |
| [olmo/config.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py) | 配置 schema | `InstanceFilterConfig`、`DataConfig` |
| [olmo/data/__init__.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py) | 配置 → 数据集的接线 | `build_memmap_dataset` |
| [olmo/util.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py) | 本地/远端文件读取后端 | `file_size`、`get_bytes_range` |
| [olmo/train.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py) | `instance_mask` 的最终消费者 | `Trainer.get_labels` |
| [olmo/data/collator.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/collator.py) | 把各实例的可选字段拼进 batch | `instance_mask`/`doc_lens` 的收集 |
| [tests/data/memmap_dataset_test.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/data/memmap_dataset_test.py) | 官方测试，实践任务的参照物 | 全文件 |
| [configs/annealing/peteish1-anneal-from-1907359-50B-nowup-moremath-dclm07-fw2-se-flan-google.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/annealing/peteish1-anneal-from-1907359-50B-nowup-moremath-dclm07-fw2-se-flan-google.yaml) | 官方退火训练配置实例 | `data:` 段的真实写法 |

## 4. 核心概念与源码讲解

### 4.1 MemMapDataset：类骨架、按需读取与输出字典

#### 4.1.1 概念说明

`MemMapDataset` 是 OLMo 数据流水线的**静态底座**：给定若干「token 数组文件」和一个 `chunk_size`，它把每个文件切成连续的、互不重叠的 `chunk_size` 长小段，每段就是一个训练实例（实例 = 模型一次前向看到的 token 序列）。它解决三个问题：

1. **规模**：数据远超内存，必须按需读取——每个实例只读 \( s \cdot C \) 字节，与文件总大小无关；
2. **远端**：数据可以直接放在 S3/GCS/HTTP 上训练，不用先下载到本地（官方 tiny 配置的 `data.paths` 就指向 S3）；
3. **可选增强**：按需生成 `label_mask`（哪些位置算损失）、`attention_mask`（哪些位置是填充）、`doc_lens`（chunk 内每篇文档的长度）、`metadata`（数据来源标记）、`instance_mask`（这个实例要不要被过滤）。

注意一个精确的时点：**构造 `MemMapDataset(...)` 时对数据文件零 IO**，所有读取都推迟到第一次求 `len()` 或取样本时。所以上一讲（u1-l3）说「构建 dataloader 时 S3 数据首次被实际访问」，落到源码上就是首次访问 `.offsets` 属性的那一刻。

#### 4.1.2 核心流程

```text
MemMapDataset(paths, chunk_size, memmap_dtype, ...)
  ├─ 纯校验，不碰文件：
  │    至少 1 个路径 | attention_mask 需要 pad_token_id
  │    doc_lens 需要 eos_token_id | label_mask 数量 = 路径数 | metadata 数量对齐
  └─ 只保存参数
首次访问 .offsets / len(ds)
  └─ 并发获取每个文件的字节数 → 换算成整 chunk 数 → 前缀和
       → 得到每个文件占用的全局索引区间 [(start, end), ...]，并缓存
__getitem__(index)
  ├─ 负索引归一化为正索引
  ├─ 在 offsets 区间里定位：(第几个文件, 文件内第几个 chunk)
  ├─ 从本地/远端按字节区间读 s·C 字节 → np.frombuffer → torch.Tensor(int64)
  └─ 按构造参数逐项附加：
       instance_mask / label_mask / metadata / attention_mask / doc_lens
```

配置系统如何把它接起来：`build_memmap_dataset` 从 `TrainConfig`/`DataConfig` 取出全部参数实例化本类，对应关系见下表。

| 来源字段 | 流入的构造参数 | 说明 |
| --- | --- | --- |
| `model.max_sequence_length`（TrainConfig） | `chunk_size` | chunk 长度 = 模型最大输入长度 |
| `data.memmap_dtype`（默认 `"uint16"`） | `memmap_dtype` | 经 `effective_memmap_dtype` 校验并转成 numpy 类型 |
| `data.paths` 或 `data.datasets` | `*paths` | 二选一，同时给出会报错 |
| 由 paths/datasets 自动推导 | `metadata` | `{"path": ...}` 或 `{"label": ...}` |
| `model.pad_token_id` / `model.eos_token_id` | `pad_token_id` / `eos_token_id` | 承接 u2-l1：特殊 token 语义由 ModelConfig 声明 |
| `data.generate_attention_mask` | `generate_attention_mask` | 生成填充掩码 |
| `data.generate_doc_lengths` | `generate_doc_lengths` | 生成文档长度 |
| `data.label_mask_paths` | `label_mask_paths` | 逐文件对齐 |
| `data.instance_filter`（`InstanceFilterConfig`） | `instance_filter_config` | 4.3 展开 |

接线源码见 [olmo/data/__init__.py:L22-L53](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L22-L53)（`paths` 与 `datasets` 互斥、metadata 推导、参数透传都在这 32 行里）。

#### 4.1.3 源码精读

**类文档与构造校验。** 类文档声明了三条核心约定：按 `chunk_size` 切分；长度不是 `chunk_size` 整数倍时余数丢弃；不添加任何特殊 token（[olmo/data/memmap_dataset.py:L20-L44](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/memmap_dataset.py#L20-L44)）。构造函数只做参数校验和保存：`generate_attention_mask=True` 却没有 `pad_token_id`、`generate_doc_lengths=True` 却没有 `eos_token_id`、`label_mask_paths` 数量与 `paths` 不一致、`metadata` 列表长度不匹配，都会在构造瞬间抛 `ValueError`——错误前置到装配期而不是训练期（[olmo/data/memmap_dataset.py:L46-L90](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/memmap_dataset.py#L46-L90)）。单个 dict 型 `metadata` 会被复制成与路径数相同的列表，让每个文件都有一份（L72-76）。

**按需读取的实现。** 这是理解「为什么支持远端」的钥匙：

```python
def _read_chunk_from_memmap(self, path, index, dtype=None):
    dtype = dtype or self.dtype
    item_size = dtype(0).itemsize
    bytes_start = index * item_size * self._chunk_size
    num_bytes = item_size * self._chunk_size
    buffer = get_bytes_range(path, bytes_start, num_bytes)
    array = np.frombuffer(buffer, dtype=dtype)
    ...
    return torch.tensor(array.astype(np.int_), dtype=torch.long)
```

见 [olmo/data/memmap_dataset.py:L157-L167](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/memmap_dataset.py#L157-L167)。注意它**没有用 `np.memmap`**，而是 `get_bytes_range` 读字节区间 + `np.frombuffer` 还原数组。`get_bytes_range` 按路径前缀分发：本地文件用 `open + seek + read`；`gs://` 走 GCS；`s3://`、`r2://`、`weka://` 走 boto3 的 Range 请求；`http(s)://` 用 Range 请求头；`file://` 剥前缀后当本地处理（[olmo/util.py:L368-L390](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L368-L390)）。配套的 `file_size` 同样按 scheme 分发（[olmo/util.py:L331-L350](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L331-L350)）。token 数组被转成 **int64 的 torch 张量**（u2-l1 的词表 id 因此能无损进入模型）；`label_mask` 则以 `dtype=np.bool_` 走同一函数，得到布尔张量。

**`__getitem__` 的输出字典。** 每个实例是一个字典，基础键是 `input_ids`，其余键按构造参数有条件出现（[olmo/data/memmap_dataset.py:L179-L221](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/memmap_dataset.py#L179-L221)）：

| 键 | 产生条件 | 内容 |
| --- | --- | --- |
| `input_ids` | 恒有 | 形状 `(chunk_size,)` 的 int64 张量 |
| `instance_mask` | 配了 `instance_filter_config` | bool，`True` = 实例通过过滤（4.3） |
| `label_mask` | 配了 `label_mask_paths` | 与 `input_ids` 等长的 bool 张量，`False` 处不算损失 |
| `metadata` | `include_instance_metadata=True` | 来源信息的**深拷贝**（L207-209） |
| `attention_mask` | `generate_attention_mask=True` | 全 1，再把等于 `pad_token_id` 的位置置 0（L211-215） |
| `doc_lens` | `generate_doc_lengths=True` | chunk 内每篇文档的长度，由 EOS 位置切分（L217-219） |

`doc_lens` 的计算在 [olmo/data/util.py:L122-L130](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/util.py#L122-L130)：边界点取 `[-1, 各 EOS 位置, (末位若非 EOS 则补末位下标)]`，相邻边界相减即各文档长度（EOS 计入所属文档）。实例以 EOS 开头、以 EOS 结尾两种边界情形的预期结果，官方测试 [tests/data/util_test.py:L6-L17](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/data/util_test.py#L6-L17) 各给了一条断言。

**两个细节。** 其一，`chunk_size` 属性旁还有一个 `max_seq_len` 属性直接返回 `chunk_size`，注释写明是为了兼容 SpeedMonitor 回调（[olmo/data/memmap_dataset.py:L92-L99](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/memmap_dataset.py#L92-L99)），呼应 u1-l5 见过的监控体系。其二，`build_train_dataloader` 默认 `include_instance_metadata=False`（省去每个样本的深拷贝与批传输开销），而 `build_eval_dataloader` 显式传 `True`——评估要靠 `label` 区分数据来源（[olmo/data/__init__.py:L127-L133](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L127-L133)、[olmo/data/__init__.py:L92-L98](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L92-L98)）。

#### 4.1.4 代码实践

**目标**：亲手构造一个带 `label_mask` 和 `metadata` 的最小数据集，确认 `__getitem__` 返回的字典与上表完全一致。

1. 实践目标：验证输出字典的键、值类型，以及 `label_mask` 与 `input_ids` 的对位关系。
2. 操作步骤：把下面脚本存为 `memmap_lab1.py` 并运行（需要已按 u1-l1 安装本项目）。

```python
# 示例代码：memmap_lab1.py
import numpy as np
from pathlib import Path
from olmo.data.memmap_dataset import MemMapDataset

work = Path("/tmp/memmap-lab1"); work.mkdir(exist_ok=True)

tokens = np.arange(16, dtype=np.uint16)            # 0..15
mask = np.ones(16, dtype=np.bool_); mask[1] = False  # 第 2 个 token 不算损失

def write_raw(path, arr):
    mm = np.memmap(path, mode="w+", dtype=arr.dtype, shape=arr.shape)
    mm[:] = arr; mm.flush(); del mm

tok_f, mask_f = work / "tokens.npy", work / "mask.npy"
write_raw(tok_f, tokens)
write_raw(mask_f, mask)

ds = MemMapDataset(tok_f, chunk_size=4,
                   label_mask_paths=[mask_f],
                   metadata={"label": "demo"})
x = ds[0]
print("字段列表:", sorted(x.keys()))
print("input_ids :", x["input_ids"].tolist(), "| dtype =", x["input_ids"].dtype)
print("label_mask:", x["label_mask"].tolist(), "| dtype =", x["label_mask"].dtype)
print("metadata  :", x["metadata"])
```

3. 需要观察的现象：字典里恰好有 `input_ids`、`label_mask`、`metadata` 三个键；`input_ids` 是 int64 张量、`label_mask` 是 bool 张量。
4. 预期结果：`input_ids = [0, 1, 2, 3]`，`label_mask = [True, False, True, True]`，`metadata = {'label': 'demo'}`。这与官方测试 [tests/data/memmap_dataset_test.py:L25-L56](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/data/memmap_dataset_test.py#L25-L56) 的断言一致（本实践即该测试的最小化复刻），可先运行 `CUDA_VISIBLE_DEVICES='' pytest tests/data/memmap_dataset_test.py -v` 交叉确认四条官方测试均通过。
5. 另外两个构造期报错路径值得各试一次：`generate_attention_mask=True` 且不给 `pad_token_id` 应抛 `ValueError`；`label_mask_paths` 数量与 `paths` 不一致同样应抛 `ValueError`。

#### 4.1.5 小练习与答案

**练习 1**：用 `ds1 + ds2` 把两个带 `label_mask_paths` 的数据集拼接后，新数据集还有 `label_mask` 吗？

**答案**：没有。`__add__` 只复制 `paths`、`chunk_size`、`memmap_dtype` 和 `metadata` 四样东西（[olmo/data/memmap_dataset.py:L223-L234](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/memmap_dataset.py#L223-L234)），`label_mask_paths`、`instance_filter_config`、`generate_attention_mask`、`generate_doc_lengths` 等可选功能全部丢失；需要这些功能时应重新传参构造。官方测试 [tests/data/memmap_dataset_test.py:L84-L108](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/data/memmap_dataset_test.py#L84-L108) 拼接时也只验证了 `input_ids` 和 `metadata`。

**练习 2**：`MemMapDataset` 构造之后、第一次调用 `len(ds)` 之前，有没有任何网络请求发生（假设路径是 `s3://`）？

**答案**：构造时零 IO；第一次 `len(ds)`（内部访问 `self.offsets`）才并发请求每个文件的远端大小。所以「数据下载失败」的报错不会出现在构造行，而是出现在第一次求长度或取样本时——排查问题时不要被构造成功误导。

**练习 3**：为什么 `input_ids` 要转成 int64，而不是保持 uint16？

**答案**：模型嵌入层索引（`embedding[input_ids]`）和交叉熵的 target 都要求 PyTorch 的长整型；u2-l1 里词表 id 最大到 50279 也超出 uint16 上限的情况（大词表官方配置用 uint32），统一升到 int64 是最安全的公共出口，代价只是每实例 `chunk_size × 8` 字节的临时内存。

### 4.2 chunk 切分：从字节偏移到全局索引

#### 4.2.1 概念说明

「切分」要回答三个问题：每个文件能切出多少个实例？全局样本索引如何路由到正确的文件和字节位置？切不完的余数怎么办？前两个由 `offsets` 机制解决，第三个的答案很干脆：**丢弃**。这不是偷懒——训练数据以万亿 token 计，丢掉每个文件末尾不足一个 chunk 的几个 token，对数据分布的影响可以忽略，却让「实例 ↔ 字节区间」的映射变成纯乘法，配合按需读取做到 O(1) 定位。`chunk_size` 的取值在训练入口被固定为 `model.max_sequence_length`（[olmo/data/__init__.py:L43](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L43)），类文档也建议它对应模型最大输入长度（[olmo/data/memmap_dataset.py:L33-L34](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/memmap_dataset.py#L33-L34)）。

#### 4.2.2 核心流程

设某文件有 \( N \) 个 token，`chunk_size` 为 \( C \)，每个 token 占 \( s \) 字节（uint16 → \( s=2 \)，uint32 → \( s=4 \)）。三个核心公式：

\[
\text{该文件的实例数} = \left\lfloor \frac{\text{文件字节数}}{s \cdot C} \right\rfloor = \left\lfloor \frac{N}{C} \right\rfloor,
\qquad
\text{丢弃的 token 数} = N \bmod C
\]

\[
\text{第 } i \text{ 个实例的字节起点} = i \cdot s \cdot C,
\qquad
\text{读取字节数} = s \cdot C
\]

多文件时对实例数做前缀和，得到每个文件占用的全局索引区间 \( [(0, n_1), (n_1, n_1+n_2), \dots] \)。取全局索引 \( g \) 时线性扫描这些区间，落进哪个区间就换成「该文件 + 局部索引 \( g - \text{start} \)」：

```text
len(ds) 首次计算
  └─ 对每个 path 并发执行 _get_file_length(path)
        = file_size(path) // (itemsize × chunk_size)     ← 整除即丢弃余数
  └─ 前缀和 → offsets = [(start₀, end₀), (start₁, end₁), ...]  ← 惰性缓存
__getitem__(g)
  ├─ g < 0 → g + len(ds)
  ├─ 找到唯一满足 start ≤ g < end 的区间 → (memmap_index, local_index)
  └─ 读 local_index 的 s·C 字节 → 还原成长度 C 的张量
```

#### 4.2.3 源码精读

**单个文件的实例数。** `_get_file_length` 一行完成换算：`file_size(path) // (item_size * chunk_size)`（[olmo/data/memmap_dataset.py:L169-L172](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/memmap_dataset.py#L169-L172)）。除法用整除 `//`，余数对应的字节从此再也不会被读到——这就是「余数丢弃」的全部实现。

**offsets 的惰性构建。** `offsets` 属性首次访问时（[olmo/data/memmap_dataset.py:L101-L155](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/memmap_dataset.py#L101-L155)）做了四件事，都值得注意：

1. 先主动创建 S3/R2/Weka 客户端（L103-116）。注释说明这是为了绕开 boto 的一个线程问题——后面并发查询时再临时建客户端可能出错；
2. 用 `ThreadPoolExecutor` 并发提交每个文件的 `_get_file_length`（L127-135）：远端取文件大小是一次网络往返，文件很多时串行会显著拖慢启动；
3. 若配了 `label_mask_paths`，校验掩码文件与数据文件字节数一致，不一致抛 `ValueError`（L148-151）；
4. 按路径顺序做前缀和，把每个文件的实例数累加成全局区间并缓存（L145-154）。

之后 `__len__` 只是取最后一个区间的右端点（[olmo/data/memmap_dataset.py:L174-L177](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/memmap_dataset.py#L174-L177)），`__getitem__` 用「负索引归一化 → 区间扫描定位 → 字节区间读取」三步取数（[olmo/data/memmap_dataset.py:L179-L197](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/memmap_dataset.py#L179-L197)）。扫描是对**文件数**（不是实例数）的线性遍历，通常只有几十到几百个数据文件，开销可忽略；越界索引抛 `IndexError`（L192-193）。

**官方测试的对照。** [tests/data/memmap_dataset_test.py:L10-L23](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/data/memmap_dataset_test.py#L10-L23) 用两个各 16 token 的文件、`chunk_size=4` 验证全局索引 0、1、7 分别映射到两个文件的内容；[tests/data/memmap_dataset_test.py:L59-L81](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/data/memmap_dataset_test.py#L59-L81) 验证 `len(dataset) == len(all_token_ids) // chunk_size`——正是余数丢弃公式的直接断言。

#### 4.2.4 代码实践

**目标**：用 100 个随机 token、`chunk_size=16` 复现本讲的核心公式，亲眼确认余数被忽略。

1. 实践目标：验证 `len(dataset) == 100 // 16 == 6`、每个实例长度恒为 16、实例内容与文件字节严格对位。
2. 操作步骤：

```python
# 示例代码：memmap_lab2.py
import numpy as np
from pathlib import Path
from olmo.data.memmap_dataset import MemMapDataset

rng = np.random.default_rng(42)
work = Path("/tmp/memmap-lab2"); work.mkdir(exist_ok=True)

# 1. 生成 100 个随机 token id，写成「裸」uint16 二进制文件
tokens = rng.integers(0, 50280, size=100).astype(np.uint16)
f = work / "tokens_100.npy"
mm = np.memmap(f, mode="w+", dtype=np.uint16, shape=(100,))
mm[:] = tokens; mm.flush(); del mm

# 2. chunk_size=16 实例化
ds = MemMapDataset(f, chunk_size=16)

print("len(dataset) =", len(ds), "| 100 // 16 =", 100 // 16)
print("文件字节数   =", f.stat().st_size, "(= 100 × 2 字节)")

# 3. 前 3 个样本
for i in range(3):
    print(f"ds[{i}] input_ids 长度 = {tuple(ds[i]['input_ids'].shape)}",
          f"| 前 5 个 id = {ds[i]['input_ids'][:5].tolist()}")

# 4. 对位验证 + 负索引
print("ds[0] == 文件前 16 个 token :",
      ds[0]["input_ids"].tolist() == tokens[:16].astype(np.int64).tolist())
print("ds[-1] == ds[5]             :",
      ds[-1]["input_ids"].tolist() == ds[5]["input_ids"].tolist())

# 5.（坑复现）用 np.save 再写一份,看看会发生什么
import numpy as _np
_np.save(work / "with_header.npy", tokens)
ds2 = MemMapDataset(work / "with_header.npy", chunk_size=16)
print("带 .npy 格式头的 len        =", len(ds2))
```

3. 需要观察的现象：`len(dataset)` 等于 6 而不是 7；三个样本长度都是 16；第 4 步两个验证都为 `True`；第 5 步 `len` 不再是 6。
4. 预期结果：`len(ds) = 6`（100 = 6×16 + 4，末尾 4 个 token 被丢弃）；`ds[0]` 与文件前 16 个 token 逐位相等；`np.save` 版因为多了约 128 字节格式头，`len(ds2)` 不等于 6（头部的精确字节数与由此推出的 len 值**待本地验证**），且第一个实例的内容是错位的乱码——这正是 2.4 节那个坑的现场复现。
5. 延伸（选做）：把 `chunk_size` 改成 20，先手算 `len` 应为 5（丢弃 0 个），再运行验证；把写入 dtype 换成 `np.uint32`，确认 `len` 仍是 6——字节数和 `itemsize` 同时翻倍，商不变。

#### 4.2.5 小练习与答案

**练习 1**：两个文件分别有 100 和 29 个 token（uint16），`chunk_size=16`。求 `len(ds)`、`offsets`、被丢弃的 token 总数。

**答案**：实例数分别为 \( \lfloor 100/16 \rfloor = 6 \)、\( \lfloor 29/16 \rfloor = 1 \)，故 `len = 7`，`offsets = [(0, 6), (6, 7)]`；丢弃 \( 100 \bmod 16 = 4 \) 个加 \( 29 \bmod 16 = 13 \) 个，共 17 个 token。全局索引 6 会落到第二个文件的局部索引 0。

**练习 2**：同一份 token 用 uint16 写和用 uint32 写，`len` 会不同吗？

**答案**：不会。`_get_file_length` 的除数里含 `itemsize`：字节数翻倍、除数也翻倍，商不变。`memmap_dtype` 的选择只影响「词表上限」——uint16 最多 65535，装不下 OLMo-2 的 50280 词表吗？装得下，但官方大模型配置直接用 `uint32` 留出余量（见 [configs/annealing/peteish1-anneal-from-1907359-50B-nowup-moremath-dclm07-fw2-se-flan-google.yaml:L242](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/annealing/peteish1-anneal-from-1907359-50B-nowup-moremath-dclm07-fw2-se-flan-google.yaml#L242) 的 `memmap_dtype: uint32`），也让同一批文件未来能容纳更大的特殊 token 区段。

**练习 3**：为什么 offsets 用「每个文件一个区间」而不是把所有文件在逻辑上首尾相接成一个大数组后用整除直接定位？

**答案**：等价但逐文件区间更省钱：相接成大数组需要知道每个文件的**token 数**（远端取字节数后还要换算），并维护「全局实例 → 文件」的二次整除查找；而区间扫描把两层映射（哪个文件、文件内第几个 chunk）合成一次线性扫描，且天然支持每个文件独立校验（比如掩码文件大小对齐检查），文件数远小于实例数，扫描成本可忽略。

### 4.3 实例过滤：InstanceFilterConfig 与周期重复检测

#### 4.3.1 概念说明

大规模网络语料里混着大量「机械重复」文本：SEO 垃圾页、目录页、无限滚动的占位内容。这类 chunk 对语言模型是有毒的——模型会花大量梯度去拟合无意义的周期序列。`InstanceFilterConfig` 就是防线：对每个实例检查其中是否存在「以周期 \( p \) 重复了很多次的子序列」，重复次数超过阈值的实例打上 `instance_mask = False`。关键设计是它**不删除数据**：被标记的实例照常进入 batch（batch 形状、数据顺序、确定性重启的索引都不受影响），只是训练时它的全部 label 被置成 `-100`，交叉熵对这些位置视而不见。「标记而非删除」让过滤动作可以随时开关而不破坏可复现性。

#### 4.3.2 核心流程

数据流全貌：

```text
MemMapDataset.__getitem__
  └─ _validate_instance(input_ids)                     ← 配了 instance_filter 才执行
        └─ find_periodic_sequences(ids, min_period, max_period)
              逐个周期 p 检测:找到重复 times 次的周期段就 yield
        └─ 任一段的 times >= repetition_max_count → 返回 False
  └─ out["instance_mask"] = True/False
DataCollator                                           ← 逐实例收集后 torch.stack 进 batch
Trainer.get_labels(batch)
  └─ instance_mask 为 False 的整行 label 置 -100      ← loss 忽略该实例
  └─ 指标 train/masked_instances_local_rank 记录被过滤数
```

检测算法的直觉：如果一个长度为 \( p \) 的模式不断重复，那么把数组按每行 \( p \) 个元素 reshape 成矩阵后，**相邻行会完全相同**。所以对每个候选周期 \( p \)：reshape 成矩阵 → 逐行与前一行比较（`np.roll` 实现）→ 找出连续相等的行块 → 还原出周期段的起点、终点，重复次数为

\[
\text{times} = \frac{\text{end} - \text{start}}{\text{period}}
\]

三个固有局限（都写在 docstring 与代码注释里）：只有对齐到行边界才能被看见，因此**只能可靠检测重复至少 3 次的序列**；`max_period` 会被钳制到 \( \min(\text{max\_period}, \lfloor L/3 \rfloor) \)（\( L \) 为 chunk 长度），因为更长的周期物理上凑不满 3 次重复；段的起点终点靠检查相邻行的部分相等来修正，因此是近似值。

#### 4.3.3 源码精读

**配置。** [olmo/config.py:L601-L605](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L601-L605) 定义了三个阈值：`repetition_max_period=13`（检测的最大周期）、`repetition_min_period=1`（最小周期，1 表示连「同一个 token 连续重复」也算）、`repetition_max_count=32`（重复多少次算违规）。它在 `DataConfig` 里的挂载点是 `data.instance_filter`（[olmo/config.py:L608-L625](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L608-L625)），并由 `build_memmap_dataset` 透传（[olmo/data/__init__.py:L52](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L52)）。官方退火配置的真实用法（注意 `generate_doc_lengths` 被注释、`instance_filter` 显式开启）：

```yaml
data:
  ...
  memmap_dtype: uint32
  instance_filter:
    repetition_max_period: 13
    repetition_min_period: 1
    repetition_max_count: 32
  paths:
    # - gs://ai2-llm/preprocessed/... .npy
```

见 [configs/annealing/peteish1-anneal-from-1907359-50B-nowup-moremath-dclm07-fw2-se-flan-google.yaml:L234-L255](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/annealing/peteish1-anneal-from-1907359-50B-nowup-moremath-dclm07-fw2-se-flan-google.yaml#L234-L255)。

**判定。** `_validate_instance` 对输入实例调用 `find_periodic_sequences`，只要有任何周期段的 `times >= repetition_max_count` 就返回 `False`（[olmo/data/memmap_dataset.py:L236-L247](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/memmap_dataset.py#L236-L247)）；结果作为 `instance_mask` 写进实例字典（[olmo/data/memmap_dataset.py:L198-L199](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/memmap_dataset.py#L198-L199)）。

**检测算法本体。** [olmo/data/util.py:L41-L119](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/util.py#L41-L119)。逐段读：先确认填充值 `-1` 不在数组里（token id 非负，天然安全，L66-67）；把 `max_period` 钳到 \( \lfloor L/3 \rfloor \)（L71）；对每个周期补齐到 \( p \) 的倍数、reshape 成矩阵、用 `np.roll` 让每行与前一行比较（L73-80）；连续相等的行块即候选周期段，再借相邻行的部分相等修正起止位置（L89-111）；最后 `times = (end - start) // period`，仅当 `times > 2` 才 yield（L113-119）。产出记录在 `RepetitionTuple(start, end, period, times)`（[olmo/data/util.py:L32-L38](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/util.py#L32-L38)）。

**下游消费。** `DataCollator` 逐实例收集 `instance_mask` 并 `torch.stack` 进 batch（[olmo/data/collator.py:L105-L108](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/collator.py#L105-L108)、[olmo/data/collator.py:L131-L132](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/collator.py#L131-L132)）。`Trainer.get_labels` 里 `instance_mask` 为 `False` 的整行 label 被置 `-100`（[olmo/train.py:L715-L729](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L715-L729)），与 `label_mask`、`attention_mask` 的掩蔽汇合在同一处；被过滤的实例数则进入指标 `train/masked_instances_local_rank`（[olmo/train.py:L841-L842](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L841-L842)）。`scripts/inspect_train_data.py`（L113-116）就是把 batch 里的 `instance_mask` 打印出来的人工检查工具，可作为现成的观察入口。

#### 4.3.4 代码实践

**目标**：构造一个「含长重复段」的实例和一个「随机」实例，亲眼看到前者的 `instance_mask=False`、后者为 `True`。

1. 实践目标：验证 `_validate_instance` 的阈值语义（`times >= repetition_max_count` 判违规），并体会 `instance_mask` 只在配了过滤时才出现在字典里。
2. 操作步骤：

```python
# 示例代码：memmap_lab3.py
import numpy as np
from pathlib import Path
from olmo.config import InstanceFilterConfig
from olmo.data.memmap_dataset import MemMapDataset

work = Path("/tmp/memmap-lab3"); work.mkdir(exist_ok=True)

# chunk A:首尾各放 2 个「锚点」token,中间是 [7,9] 重复 30 次
repeat_chunk = np.array([1, 2] + [7, 9] * 30 + [3, 4], dtype=np.uint16)
# chunk B:随机 token
rng = np.random.default_rng(0)
random_chunk = rng.integers(0, 1000, size=64).astype(np.uint16)

f = work / "tokens.npy"
mm = np.memmap(f, mode="w+", dtype=np.uint16, shape=(128,))
mm[:] = np.concatenate([repeat_chunk, random_chunk]); mm.flush(); del mm

ds = MemMapDataset(f, chunk_size=64,
                   instance_filter_config=InstanceFilterConfig(repetition_max_count=16))
print("字段列表      :", sorted(ds[0].keys()))
print("ds[0] 含重复段 :", ds[0]["instance_mask"])
print("ds[1] 随机     :", ds[1]["instance_mask"])

# 对照:同一份数据,不配过滤时字典里没有 instance_mask
ds_plain = MemMapDataset(f, chunk_size=64)
print("不配过滤时字段 :", sorted(ds_plain[0].keys()))
```

3. 需要观察的现象：`instance_mask` 只在配了 `instance_filter_config` 的数据集里出现；两个实例的掩码值一个 `False` 一个 `True`。
4. 预期结果：`ds[0]["instance_mask"] = False`（周期 2 的检测会得到约 31 次重复，\( 31 \ge 16 \)），`ds[1]["instance_mask"] = True`。精确的 `times` 数值**待本地验证**（可直接 `from olmo.data.util import find_periodic_sequences` 后对 `repeat_chunk` 调用观察）。两个设计说明：一是中间的重复段**不能完美铺满整个 chunk**——若去掉首尾锚点让 64 个 token 全是 `[7,9]`，按代码逻辑 `np.roll` 的环绕比较会让矩阵所有行（含首行对末行）都相等，`end_row + 1` 将访问越界行（可在本地复现验证）；二是把 `repetition_max_count` 改回默认 32 时，约 31 次的重复将不再被判违规，`ds[0]` 变回 `True`——官方默认值 32 相当保守，只拦截最严重的机械重复。
5. 延伸（选做）：运行 `CUDA_VISIBLE_DEVICES='' pytest tests/data/memmap_dataset_test.py -v` 后补读 [tests/data/util_test.py:L6-L17](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/data/util_test.py#L6-L17)，确认你能解释两条 `get_document_lengths` 断言对应的边界情形。

#### 4.3.5 小练习与答案

**练习 1**：手算 `list(find_periodic_sequences(np.array([1,2,3]*4 + [9]), max_period=13))` 的输出。

**答案**：数组长 13，`max_period` 先被钳到 \( \lfloor 13/3 \rfloor = 4 \)。周期 3 时补齐成 15 个元素、reshape 成 5 行，第 2~4 行与前行相同（行块 `[1,2,3]`），修正后得到 `start=0, end=12, period=3, times=4`；周期 1、2、4 都检不出连续相等行。最终输出 `[RepetitionTuple(start=0, end=12, period=3, times=4)]`。

**练习 2**：官方默认 `repetition_max_count=32`，为什么这么保守？调低到 4 会发生什么？

**答案**：正常语言里合法的短重复很常见（诗的叠句、代码的重复结构、列表符号），阈值太低会把正常文本整段过滤掉，造成有效数据损失；32 次重复几乎只出现在机器生成的垃圾页上。调到 4 的后果是：任何重复 4 次以上的短模式（比如 Markdown 表格的 `| --- | --- |`）都可能让整个 chunk 被置 `-100`，`train/masked_instances_local_rank` 指标会显著上升，有效 token 数下降——调参时应盯住这个指标。

**练习 3**：`instance_mask=False` 的实例会从训练数据里被删除吗？追踪它到 loss 的完整路径。

**答案**：不会删除。路径：`MemMapDataset.__getitem__` 产出 `instance_mask`（[olmo/data/memmap_dataset.py:L198-L199](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/memmap_dataset.py#L198-L199)）→ `DataCollator` stack 进 batch（[olmo/data/collator.py:L131-L132](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/collator.py#L131-L132)）→ `Trainer.get_labels` 把该行 label 全部置 `-100`（[olmo/train.py:L727-L728](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L727-L728)），交叉熵忽略 `-100` 位置 → 同时计入指标（[olmo/train.py:L841-L842](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L841-L842)）。好处：batch 形状和数据顺序稳定，断点续训的确定性（u2-l4 的可复现打乱依赖固定索引）不受影响。

## 5. 综合实践

**任务**：模拟官方配置的真实场景——两个数据源、一个干净一个被污染，把本讲三个模块（类骨架与输出字典、chunk 切分数学、实例过滤）串在一个脚本里验证。

1. 实践目标：构造 `clean`（随机文档流，token 间有 EOS）与 `polluted`（含周期重复）两个 `.npy` 文件，用 `MemMapDataset` 一次验证：全局 `len` 与 `offsets` 的手算值、`doc_lens` 的求和性质、`instance_mask` 的分布、负索引与 metadata 的对应关系。
2. 操作步骤：

```python
# 示例代码：memmap_final.py
import numpy as np
from pathlib import Path
from olmo.config import InstanceFilterConfig
from olmo.data.memmap_dataset import MemMapDataset

rng = np.random.default_rng(2024)
work = Path("/tmp/memmap-final"); work.mkdir(exist_ok=True)
EOS = 100  # 假装的 eos id,不与 0..99 的随机词表冲突

# 文件 A:随机文档流,每篇 2~6 个正文 token + 1 个 EOS,共 48 个 token
clean_tokens = []
while len(clean_tokens) < 48:
    clean_tokens.extend(rng.integers(0, 100, size=int(rng.integers(2, 7))).tolist())
    clean_tokens.append(EOS)
clean_tokens = clean_tokens[:48]                      # 3 个 chunk(可能切在文档中间)

# 文件 B:16-token 污染单元 × 3(中间 [7,9] 重复 6 次,首尾有锚点)
polluted_tokens = ([1, 2] + [7, 9] * 6 + [3, 4]) * 3

def write_raw(path, tokens):
    arr = np.array(tokens, dtype=np.uint16)
    mm = np.memmap(path, mode="w+", dtype=np.uint16, shape=(len(tokens),))
    mm[:] = arr; mm.flush(); del mm

fa, fb = work / "clean.npy", work / "polluted.npy"
write_raw(fa, clean_tokens)
write_raw(fb, polluted_tokens)

ds = MemMapDataset(
    fa, fb,
    chunk_size=16,
    generate_doc_lengths=True,
    eos_token_id=EOS,
    metadata=[{"label": "clean"}, {"label": "polluted"}],
    instance_filter_config=InstanceFilterConfig(repetition_max_count=5),
)

print("len(ds) =", len(ds), "| offsets =", ds.offsets)
for i in range(len(ds)):
    x = ds[i]
    print(f"[{i}] {x['metadata']['label']:>8} | doc_lens={x['doc_lens'].tolist()}"
          f" (sum={int(x['doc_lens'].sum())}) | instance_mask={x['instance_mask']}")
print("ds[-1] 的来源 =", ds[-1]["metadata"]["label"])
```

3. 需要观察的现象：`len` 与 `offsets` 和手算一致；`clean` 的三个实例各自被 EOS 切成若干篇文档、`polluted` 的三个实例被标记过滤；最后一个负索引样本来自污染文件。
4. 预期结果：
   - `len(ds) = 6`，`offsets = [(0, 3), (3, 6)]`（\( 48/16=3 \) + \( 48/16=3 \)，两文件都没有余数）；
   - 每个实例 `doc_lens` 之和都等于 16（边界取 `[-1, EOS 们, 末位]` 相邻作差的必然性质）；`clean` 各实例的文档数与切分位置由随机种子决定，具体数值**待本地验证**——若某实例恰好以 EOS 开头，`doc_lens[0]` 为 1，对应 [tests/data/util_test.py:L9-L12](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/data/util_test.py#L9-L12) 验证过的边界情形；
   - `polluted` 实例 `doc_lens = [16]`（chunk 内没有 EOS，整段算一篇文档）且 `instance_mask = False`（约 7 次重复 \( \ge 5 \)）；
   - `clean` 实例 `instance_mask = True`；
   - `ds[-1]["metadata"]["label"] = "polluted"`。
5. 复盘检查单：如果你能不看讲义回答以下问题，本讲就通关了——为什么两个文件都要写成 16 的倍数个 token？`polluted` 单元首尾的 `[1,2]`、`[3,4]` 锚点各防住了什么？把 `metadata` 换成 `build_train_dataloader` 的默认行为后哪个键会消失？

## 6. 本讲小结

- `MemMapDataset` 把一或多个裸二进制 token 数组按 `chunk_size`（= `model.max_sequence_length`）切成训练实例，构造期零 IO，首次 `len()`/取样时才并发获取各文件大小并缓存全局索引区间 `offsets`。
- 「内存映射」的真实机制不是 `np.memmap` 而是 `get_bytes_range` 按需字节读取（第 \( i \) 个实例即第 \( i \cdot s \cdot C \) 字节起的 \( s \cdot C \) 字节），因此本地、`s3://`、`gs://`、`http(s)://` 路径在同一套代码下等价可用。
- 核心数学：每文件实例数 \( \lfloor N/C \rfloor \)，余数 \( N \bmod C \) 个 token 静默丢弃；多文件用前缀和区间做「全局索引 → (文件, 局部 chunk)」的路由。
- 可选功能全部由 `DataConfig` 接线：`label_mask_paths`（逐文件对齐、大小强校验）、`generate_attention_mask`（按 `pad_token_id` 置 0）、`generate_doc_lengths`（按 EOS 边界作差）、`metadata`（训练路径默认关闭、评估路径保留）。
- 实例过滤 `InstanceFilterConfig`（周期 1~13、重复 ≥32 次判违规）用「reshape 成周期矩阵 + 相邻行比较」检测机械重复；被标记的实例不删除，而是 label 置 `-100` 由损失忽略，同时计入 `train/masked_instances_local_rank` 指标。
- 最大的坑：`.npy` 后缀的文件是**无格式头**的裸数组，必须用 `np.memmap(mode="w+")` 或 `tofile` 生产；用 `np.save` 会插入格式头，导致长度计算与所有实例内容全部错位。

## 7. 下一步学习建议

- **下一讲 u2-l3（数据准备）**：本讲的 `.npy` 文件从哪来？看 [scripts/prepare_memmap_dataset.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py) 如何用上一讲的 `Tokenizer.encode` 把 json.gz 文档流多进程 tokenize、写入 `np.memmap`（你已经见过它 L181 的裸文件创建），以及 `olmo/data/named_data_mixes.py` 里官方数据配方的组织方式。
- **u2-l4（IterableDataset 与分布式加载）**：本讲的 `MemMapDataset` 是「按索引取」的静态底座，还没有打乱、分片和断点续训；下一讲看 `IterableDataset` 如何把它包装成「种子 + epoch 决定、跨重启可复现」的数据流，以及 `build_train_dataloader` 里那些本讲略过的 DataLoader 参数（`num_workers`、`prefetch_factor` 等）各自的作用。
- **远期伏笔**：`doc_lens` 沿数据流最终流入模型的 `flash_attn_varlen` 文档级注意力掩码（u3-l4 讲注意力时会展开）；`instance_mask` 的 `-100` 标记术会在 u4-l3 损失计算里再次出现。
