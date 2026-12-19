# Collator 与自定义数据集扩展点

## 1. 本讲目标

学完本讲，你应该能够：

1. 说出 `DataCollator` 如何把「一批长度不一的样本」组装成「一个整齐的训练批」，并解释左右两种填充方向、attention mask / bias / label mask / doc_lens 等字段各自的填充值为什么这样选。
2. 理解 OLMo 的「批字典」是数据流水线与训练循环之间的契约：`Trainer` 从批字典的哪些键取数、`split_batch` 对批字典的值有什么硬性约束。
3. 掌握 `CustomDatasetConfig` 用字符串路径动态导入自定义 Dataset 类与 collate 函数的完整机制（`extract_module_and_class` + `importlib`），并能为微调场景接入自己的数据格式——这是本讲最重要的扩展点。
4. 完成一个可运行的代码实践：实现一个自定义 collate 函数，为每个训练批额外注入「token 数统计」字段，并验证它能穿过 `build_collator` / `build_train_dataloader` / `split_batch` 整条链路。

## 2. 前置知识

### 2.1 collate_fn 是什么

PyTorch 的 `DataLoader` 每次产出的是一个「批」（batch），但底层 `Dataset` 的 `__getitem__` 一次只返回一个「样本」。把若干样本拼成一个批的工作由 `collate_fn`（collate 意为「整理、装订」）完成：

```
Dataset.__getitem__(i)  ──┐
Dataset.__getitem__(j)  ──┼──►  collate_fn(样本列表)  ──►  一个批（通常是 dict[str, Tensor]）
Dataset.__getitem__(k)  ──┘
```

如果不传 `collate_fn`，`DataLoader` 用默认的 `default_collate`（要求样本形状一致）。语言模型的数据长度天然不一，所以 OLMo 实现了自己的 `DataCollator`。

### 2.2 与上一讲的衔接

上一讲（u2-l4）我们看到：`build_train_dataloader` 用 `IterableDataset` 包装底层 dataset，产出**打乱后按序逐个取出**的样本。本讲补上这条流水线的最后两站：

- `IterableDataset` 每产出一个样本，`DataLoader` 就把它攒进一个列表，攒够 `batch_size` 个后**调用一次 collate_fn**；
- collate_fn 的返回值（批字典）直接进入 `Trainer` 的 `train_batch` / `eval_batch`。

另外回顾几个本讲要用的接口事实：

- `IterableDataset._get_dataset_item` 会在每个样本字典里注入 `index` 字段（样本在底层 dataset 中的索引），方便审计与断点续训对账（上一讲讲过，本讲会看到 collator 如何批处理它）。
- OLMo 的训练侧在单进程下不需要 `torchrun`：`get_global_rank()` / `get_world_size()` / `barrier()` 在未初始化进程组时分别退化为 0 / 1 / 空操作（见 [olmo/torch_util.py:35-54](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py#L35-L54)、[olmo/torch_util.py:101-103](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py#L101-L103)）。本讲的实践脚本可以 `python` 直接跑。

### 2.3 填充（padding）与 F.pad

把变长序列补齐到统一长度叫填充。`torch.nn.functional.pad`（简称 `F.pad`）对一维张量的第二个参数是 `(左补多少, 右补多少)`：

```python
F.pad(torch.tensor([5, 6]), (2, 0), value=1)  # → tensor([1, 1, 5, 6])  左填充 2 个
F.pad(torch.tensor([5, 6]), (0, 2), value=1)  # → tensor([5, 6, 1, 1])  右填充 2 个
```

### 2.4 术语表

| 术语 | 含义 |
|---|---|
| 批字典（batch dict） | collate_fn 返回的 `Dict[str, Any]`，是 OLMo 训练循环的「通用语言」 |
| collate_fn | 把样本列表组装成批的可调用对象 |
| 填充方向（pad direction） | 补齐时把 padding token 放在序列开头（left）还是结尾（right） |
| 动态导入 | 在运行时用字符串 `"模块.对象名"` 定位并取得 Python 对象的机制 |
| label mask | 与 input_ids 等长的布尔向量，`False` 位置的 token 不参与损失计算 |
| EOS | 文档结束符，也是文档边界标记 |

## 3. 本讲源码地图

| 文件 | 职责 |
|---|---|
| [olmo/data/collator.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/collator.py) | 本讲主角：`DataCollator`（默认批组装器）与 `CustomDatasetDataCollator`（字段重命名的子类） |
| [olmo/data/custom_datasets.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/custom_datasets.py) | `build_custom_dataset`：从配置字符串动态导入并实例化自定义 Dataset 类 |
| [olmo/data/__init__.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py) | 装配线：`build_collator`、`build_train_dataloader` |
| [olmo/config.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py) | `CustomDatasetConfig` / `CustomDatasetCollatorConfig` / `PaddingDirection` / `DataConfig` 的定义 |
| [olmo/data/iterable_dataset.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py) | 上一讲的 `IterableDataset`：本讲只看它把样本交给 collator 前的最后一步 |
| [olmo/train.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py) | 批字典的消费方：`get_labels` / `model_forward` / `split_batch` |
| [olmo/data/util.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/util.py) | `get_document_lengths`：`doc_lens` 字段的生成来源 |
| [tests/data/collator_test.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/data/collator_test.py) | collator 的单元测试，本讲实践的重要参照 |
| [tests/data/custom_dataset_test.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/data/custom_dataset_test.py) | 自定义 dataset 动态导入的单元测试 |

## 4. 核心概念与源码讲解

### 4.1 DataCollator：把一批样本组装成一个训练批

#### 4.1.1 概念说明

预训练数据（`MemMapDataset`）产出的每个实例都是等长的 `chunk_size` 切片，理论上不需要填充；但一旦涉及变长样本——比如你自己的微调数据——collator 就必须把 \( B \) 个长度各异的序列补齐成形状 \( B \times L_{\max} \) 的矩形张量。`DataCollator` 就是 OLMo 对这道工序的实现。

它有两个要点值得先记住：

1. **它是一个 dataclass 实现的可调用对象**。`@dataclass` 加上 `__call__`，让 collator 既携带配置（填充方向、pad token id），又像函数一样被 `DataLoader` 调用。
2. **批字典是「按需出现」的**。collator 不产出固定 schema，而是「哪个字段在样本里出现过，批里才有哪个键」。这既是灵活性的来源，也是后面自定义 collate 函数必须遵守的隐性契约。

配置来源只有一个入口 `from_train_config`：填充方向取自 `data.pad_direction`，pad token id 取自 `model.pad_token_id`——数据和模型配置各出一半，见 [olmo/data/collator.py:19-21](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/collator.py#L19-L21)。

#### 4.1.2 核心流程

`DataCollator.__call__(items)` 的整体流程：

```
输入: items = [样本0, 样本1, ...]     # 样本可以是 dict，也可以直接是 token 张量
  │
  ├─ 1. max_len   = 批内最长 input_ids 长度
  ├─ 2. max_docs  = 批内最长 doc_lens 列表长度（用于 doc_lens 对齐）
  │
  ├─ 3. 逐样本处理（循环）:
  │     ├─ input_ids       → 统一转 long，按 pad_shape 填 pad_token_id
  │     ├─ attention_mask  → 统一转 float，填充 0.0（仅当样本带该字段）
  │     ├─ attention_bias  → 升维到 (1, L, L)，bool 填 False / float 填 -inf（仅当样本带该字段）
  │     ├─ label_mask      → 统一转 bool，填充 False（仅当样本带该字段）
  │     ├─ index           → 转 tensor 收集（仅当样本带该字段）
  │     ├─ instance_mask   → 转 tensor 收集（仅当样本带该字段）
  │     ├─ doc_lens       → 右侧补 0 对齐到 max_docs，同时记录 max(doc_lens)（仅当样本带该字段）
  │     └─ metadata        → 原样收集（仅当样本带该字段）
  │
  └─ 4. 输出批字典: 每类字段只有收集列表非空才生成对应键
        input_ids 永远存在; 其余键按需出现
```

其中 `pad_shape` 由填充方向决定（右填充是在结尾补，左填充是在开头补）。

#### 4.1.3 源码精读

**① 类定义与配置来源。** `pad_direction` 与 `pad_token_id` 是仅有的两个构造参数；`PaddingDirection` 是一个只有 `right` / `left` 两个成员的枚举，`DataConfig.pad_direction` 默认 `right`：

- [olmo/data/collator.py:14-21](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/collator.py#L14-L21)——`DataCollator` dataclass 与 `from_train_config` 工厂：填充方向来自数据配置，pad token id 来自模型配置。
- [olmo/config.py:596-598](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L596-L598)——`PaddingDirection` 枚举定义。
- [olmo/config.py:614](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L614)——`DataConfig.pad_direction` 默认值是右填充。

**② 输入形态的宽容处理。** collator 同时接受两种输入：dict 样本（`x["input_ids"]`）或裸张量样本（`x` 本身）。这一行用 `isinstance(x, dict)` 分流，两种形态都能算出 `max_len`：[olmo/data/collator.py:23-25](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/collator.py#L23-L25)——接受样本列表并计算批内最大长度。裸张量形态的用例见测试 [tests/data/collator_test.py:14-24](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/data/collator_test.py#L14-L24)。

**③ 填充方向的核心三行。** `F.pad` 一维填充参数是 `(左边补几个, 右边补几个)`，所以 `left` 对应 `(差值, 0)`（开头补齐），`right` 对应 `(0, 差值)`（结尾补齐）：[olmo/data/collator.py:42-46](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/collator.py#L42-L46)——根据 `pad_direction` 计算 `pad_shape`，是全类唯一用到填充方向的地方。也就是说，**左填充和右填充是同一个函数的两种参数化**，后面所有字段共用这份 `pad_shape`。

**④ input_ids：填充 pad token。** 统一转成 `torch.long` 后用 `pad_token_id` 补齐：[olmo/data/collator.py:48-55](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/collator.py#L48-L55)。注意 `pad_token_id` 的语义（和 eos 是否复用同一个 id）由 `ModelConfig` 声明，u2-l1 已讲过。

**⑤ attention_mask：填充 0.0。** 转成 `float` 后补 `0.0`，表示「补出来的位置不是真实 token」：[olmo/data/collator.py:57-68](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/collator.py#L57-L68)。注意它只处理**样本自带**的 mask；`MemMapDataset` 默认不生成 attention_mask（需 `generate_attention_mask=true`，见 [olmo/data/memmap_dataset.py:211-215](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/memmap_dataset.py#L211-L215)），因为等长 chunk 加右填充时 pad 位置对因果注意力的污染可以在损失层面被忽略。

**⑥ attention_bias：唯一一个二维填充的字段。** bias 是形状 `(L, L)` 的注意力偏置矩阵，collator 先把它升维到至少 `(1, L, L)`，然后在**行和列两个维度**同时填充（`pad_shape + pad_shape`）。填充值按 dtype 二选一：布尔矩阵补 `False`（允许注意），浮点矩阵补 `-inf`（softmax 后概率恰好为 0，彻底屏蔽）：[olmo/data/collator.py:70-85](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/collator.py#L70-L85)。测试 [tests/data/collator_test.py:55-97](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/data/collator_test.py#L55-L97) 展示了因果掩码矩阵在左右填充下分别长什么样。

**⑦ label_mask：填充 False。** 布尔向量，填充位补 `False`，与「pad 位置不算损失」的语义天然一致：[olmo/data/collator.py:87-98](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/collator.py#L87-L98)。

**⑧ index / instance_mask。** 这两个是标量字段，转成张量收集即可。`index` 由 `IterableDataset` 注入（见 [olmo/data/iterable_dataset.py:184-191](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L184-L191)，dict 样本直接追加 `index=idx`）；`instance_mask` 来自 u2-l2 讲过的实例过滤机制（被标记为「重复违规」的样本 `instance_mask=False`，训练时其损失会被置 -100 忽略）：[olmo/data/collator.py:100-108](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/collator.py#L100-L108)。

**⑨ doc_lens：补 0 对齐 + 每样本最大值。** `doc_lens` 是「批内每个样本切成几段文档、每段多长」的列表（由 `get_document_lengths` 按 EOS 边界生成，见 [olmo/data/util.py:122-130](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/util.py#L122-L130)；`MemMapDataset` 在 `generate_doc_lengths=true` 时于 `__getitem__` 中生成，见 [olmo/data/memmap_dataset.py:219](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/memmap_dataset.py#L219)）。因为批内样本的文档数不同，先算出批内最大文档数 `max_docs`（[olmo/data/collator.py:35](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/collator.py#L35)），再给文档数少的样本在**列表右侧补 0** 对齐；同时为每个样本记录 `int(doc_lens.max())` 存进 `all_max_doc_lens`：[olmo/data/collator.py:110-115](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/collator.py#L110-L115)。

**⑩ metadata：原样收集。** 不做任何加工，直接把每个样本的 metadata（如 `{"path": ...}`）收集成列表：[olmo/data/collator.py:117-120](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/collator.py#L117-L120)。

**⑪ 输出组装：「按需出现」规则。** `input_ids` 无条件出现；其余 8 个键只有对应的收集列表非空才写入批字典。特别注意两个非张量字段：`max_doc_lens` 是 Python `int` 列表，`metadata` 是原对象列表：[olmo/data/collator.py:122-138](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/collator.py#L122-L138)。

**⑫ 批字典的消费方——理解 collator 的输出契约。** 知道「谁在读这些键」能帮你判断自定义字段是否安全：

- [olmo/train.py:715-729](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L715-L729)——`get_labels`：以 `input_ids` 为底克隆出 labels，再用 `label_mask` / `attention_mask` / `instance_mask` 三种掩码把不该算损失的位置填成 `-100`。
- [olmo/train.py:731-741](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L731-L741)——`model_forward`：把 `input_ids` / `attention_mask` / `attention_bias` / `doc_lens` / `max_doc_lens` 喂给模型。
- [olmo/train.py:934-954](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L934-L954)——`split_batch`：当设备批大于微批时，把批字典沿第 0 维切微批。**它要求批里每个值要么是张量（`value.split(...)`）要么是列表（按切片切），否则直接抛 `ValueError: unexpected item in batch`**。这是自定义 collate 函数最重要的隐性约束，4.3 节实践会用到。

由于 `get_labels` 和 `model_forward` 都只按需取键，**你往批字典里加新键对训练是安全的**——前提是它能通过 `split_batch` 的检查。

#### 4.1.4 代码实践

**实践目标**：直观看到左右填充的差异，并确认「按需出现」规则。

**操作步骤**：

1. 运行官方测试，确认你理解的填充行为与断言一致：

   ```bash
   CUDA_VISIBLE_DEVICES='' pytest -v tests/data/collator_test.py
   ```

   对照阅读 [tests/data/collator_test.py:31-48](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/data/collator_test.py#L31-L48)：两个长度为 4 和 3 的样本，批形状应为 `(2, 4)`，且短样本的 pad 位恰好在 `pad_token_id` 上。

2. 再写一个五行小脚本（示例代码）直接调用 collator：

   ```python
   # pad_demo.py —— 示例代码（非项目源码）
   import torch
   from olmo.config import PaddingDirection
   from olmo.data.collator import DataCollator

   items = [{"input_ids": torch.tensor([5, 6, 7, 8])}, {"input_ids": torch.tensor([9, 10])}]
   for direction in (PaddingDirection.right, PaddingDirection.left):
       collator = DataCollator(pad_direction=direction, pad_token_id=0)
       batch = collator(items)
       print(direction, batch["input_ids"], list(batch.keys()))
   ```

**需要观察的现象**：

- 右填充时短样本变 `[9, 10, 0, 0]`（pad 在结尾）；左填充时变 `[0, 0, 9, 10]`（pad 在开头）。
- 两次输出的批字典都**只有** `input_ids` 一个键——因为样本里没带 attention_mask 等字段，「按需出现」。

**预期结果**：

```
right tensor([[5, 6, 7, 8], [9, 10, 0, 0]]) ['input_ids']
left  tensor([[5, 6, 7, 8], [0, 0, 9, 10]]) ['input_ids']
```

第 1 步的 pytest 应全绿（其中 doc_lens 断言见 [tests/data/collator_test.py:137-155](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/data/collator_test.py#L137-L155)）。

#### 4.1.5 小练习与答案

**练习 1**：`attention_mask` 填 `0.0`、浮点 `attention_bias` 填 `-inf`、布尔 `attention_bias` 填 `False`——为什么三个填充值不一样？

**参考答案**：三个字段的语义层级不同。`attention_mask` 是「这个位置是不是真实 token」的 0/1 记录，模型 forward 内部会把它换算成最终偏置（mask 为 0 的位置变 `-inf`），所以 collator 层面填 0.0 只需表达「不是真实 token」。`attention_bias` 则已经是最终的注意力偏置矩阵，会被直接加到注意力分数上：浮点形态用 `-inf` 才能在 softmax 后把该位置概率压成 0；布尔形态里 `False` 的语义就是「允许注意」，`True` 才是屏蔽，所以补 `False` 等于「pad 出来的行列不屏蔽任何真实位置」——屏蔽交给 mask 去做。

**练习 2**：如果一个批里有 3 个样本，其中只有 1 个样本携带 `attention_mask` 字段，会发生什么？

**参考答案**：collator 不报错，但产物是坏的：`all_attention_mask` 只收集到 1 个张量，`out["attention_mask"]` 的形状是 `(1, L)` 而不是 `(3, L)`。随后 `get_labels` 里 `labels.masked_fill_(attention_mask == 0.0, -100)` 会因第 0 维不匹配而失败（或产生语义错乱的广播）。结论：**掩码类字段要么所有样本都带，要么都不带**——这正是 `MemMapDataset` 用统一开关（如 `generate_attention_mask`）控制整批字段的原因。

**练习 3**：为什么 `max_doc_lens` 输出的是 Python 列表而不是张量？

**参考答案**：它的下游消费者是模型的 `forward(doc_lens=..., max_doc_lens=...)` 接口（[olmo/train.py:739-740](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L739-L740) 传入），模型侧按「每个样本一个最大文档长度」的序列处理；同时 `split_batch` 对列表值有专门的按批切片逻辑（[olmo/train.py:944-948](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L944-L948)），微批切分时它能被正确地切开。事实上张量也能被 split，这里更多是接口约定：`max_doc_lens` 是逐样本的标量序列，模型内部直接按 Python 序列消费。

### 4.2 自定义数据集：CustomDatasetConfig 全链路

#### 4.2.1 概念说明

`MemMapDataset` 服务于预训练的「海量等长 token 流」，但微调场景的数据千奇百怪：JSONL 指令对、CSV 文本、数据库查询结果……OLMo 的选择很克制：**不定义你的数据格式，只定义批字典契约**。你只要写一个满足 PyTorch `Dataset` 接口（`__len__` + `__getitem__`）的类，然后在配置里用字符串指出「它在哪个模块、叫什么名字、构造参数是什么」，框架就会动态导入并实例化它，再套上一模一样的 `IterableDataset` 打乱/分片/断点续训机制（u2-l4 的全部能力自动继承）。

这就是 `CustomDatasetConfig` 的职责——它是数据流水线上唯一的「用户代码入口」。

#### 4.2.2 核心流程

从配置到数据批的全链路：

```
YAML / Python 配置
  data.custom_dataset = CustomDatasetConfig(
      name       = "my_pkg.my_data.MyDataset"   # 类的全路径（或 name + module 分开写）
      args       = {...}                        # 传给构造函数的关键字参数
      collate_fn = "my_pkg.my_data.my_collate"  # 可选：完全自定义批组装
      collate_config = CustomDatasetCollatorConfig(...)  # 可选：字段重命名
  )
  │
  ├─ build_train_dataloader (olmo/data/__init__.py:127)
  │    ├─ collator = build_collator(cfg)        # 决定批组装方式（4.3 节详讲）
  │    ├─ 校验: custom_dataset 与 paths/datasets 互斥
  │    ├─ dataset = build_custom_dataset(cfg)   # 动态导入 + 实例化你的类
  │    └─ IterableDataset(dataset, ...)         # 套上确定性打乱/分片（u2-l4）
  │         └─ DataLoader(dataset, collate_fn=collator, ...)
  │
  └─ 训练循环取批: 你的 __getitem__ 产样本 → DataLoader 攒批 → collator 组装 → Trainer
```

#### 4.2.3 源码精读

**① 配置类：五个字段一个现状提醒。** [olmo/config.py:650-663](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L650-L663) 定义了 `CustomDatasetConfig`：

- `name`（必填）：类或函数名，可以写全路径 `"foo.bar.Baz"`，也可以只写类名 `"Baz"` 并用 `module` 字段单独指定模块；
- `module`：模块路径，缺省时从 `name` 的点号切分推断；
- `args`：字典，会被 `**` 解包传给构造函数；
- `collate_fn`：可选字符串，指向完全自定义的批组装函数（4.3 节主角）；
- `collate_config`：`CustomDatasetCollatorConfig`，控制字段重命名（下面 ④）；
- `token_field`：**注意**——这个字段在当前代码中只有声明、没有任何消费点（在 olmo 及其子包、scripts、hf_olmo 等源码中检索 `token_field`，仅命中 [olmo/config.py:660](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L660) 这一处定义），配置它不会有任何效果，字段重命名请使用 `collate_config`。

**② 动态导入并实例化：build_custom_dataset。** [olmo/data/custom_datasets.py:15-43](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/custom_datasets.py#L15-L43)：

- [olmo/data/custom_datasets.py:26-32](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/custom_datasets.py#L26-L32)——`name` 为空抛 `OLMoConfigurationError`；同时打 warning「**Using custom dataset class, deterministic training is not guaranteed**」。
- [olmo/data/custom_datasets.py:33-42](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/custom_datasets.py#L33-L42)——`module` 未单独指定时调 `extract_module_and_class(name)` 推断；推断不出模块（`name` 不带点）则抛配置错误；最后 `importlib.import_module(module)` + `getattr(module, class_name)` 拿到类。
- [olmo/data/custom_datasets.py:43](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/custom_datasets.py#L43)——用 `dataset_class(**args)` 实例化。

关于那条 warning 的准确理解：`IterableDataset` 的索引打乱仍是确定性的（种子 + epoch，u2-l4 讲过），框架**无法保证的是你的自定义类本身**——如果你的 `__getitem__` 内部有不受框架 RNG 管理的随机性（比如自己 `random.sample`、动态下载数据），同一索引两次重启返回的内容就可能不同，断点续训的对账也就失效了。如果你的类是纯函数式的（同一索引永远同一结果），确定性实际上仍然成立。

还要注意 docstring 的免责声明（[olmo/data/custom_datasets.py:16-19](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/custom_datasets.py#L16-L19)）：**接口合规性由你负责**——框架只管「能不能 import 到、能不能实例化」，至于返回的类是不是真的实现了 `__len__` / `__getitem__`，要等到训练时才见分晓。官方测试甚至用 `collections.Counter` 来验证这一点（见下方实践）。

**③ 装配线：build_train_dataloader。** [olmo/data/__init__.py:127-180](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L127-L180)：

- [olmo/data/__init__.py:135-137](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L135-L137)——开头断言 `device_train_batch_size` 非 None（正常训练时由 `scripts/train.py` 按 `global_train_batch_size // world_size` 推导，u4-l1 会讲；本讲实践中手动设置），然后 `collator = build_collator(train_config)`。
- [olmo/data/__init__.py:138-143](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L138-L143)——**互斥校验**：配置了 `custom_dataset` 就不能再配 `data.paths` 或 `data.datasets`（数据源只能有一个：要么框架替你读 memmap，要么你全权负责）；随后 `dataset = build_custom_dataset(train_config)`。
- [olmo/data/__init__.py:148-155](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L148-L155)——在 `save_folder/train_data` 下建工作目录（存 u2-l4 讲过的 `global_indices.npy`），已存在且未开 `save_overwrite` 会报错。**这是实践时的一个坑：`save_folder` 必须指向干净目录**。
- [olmo/data/__init__.py:156-167](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L156-L167)——把你的 dataset 包进 `IterableDataset`，`shuffle=True` 恒定。注意 `IterableDataset` 只要求底层是「可用 `dataset[i]` 取、可用 `len()` 量的序列」（见 [olmo/data/iterable_dataset.py:184-191](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L184-L191)），所以你的类实现这两个方法即可，**不必继承 `torch.utils.data.Dataset`**（当然继承它是更规范的做法）。
- [olmo/data/__init__.py:169-179](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L169-L179)——最终 `DataLoader(..., collate_fn=collator, batch_size=train_config.device_train_batch_size, ...)`。

**④ 字段重命名：CustomDatasetDataCollator。** 你的数据集样本里的键可能不叫 `input_ids`（比如叫 `tokens`）。`CustomDatasetDataCollator` 是 `DataCollator` 的子类，在调用父类组装**之前**把样本的键重命名成标准名，配置通过 `CustomDatasetCollatorConfig` 提供：

- [olmo/config.py:638-647](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L638-L647)——`CustomDatasetCollatorConfig` 的 8 个字段（`input_id_field` 默认 `"input_ids"`，其余 7 个可选）与 collator 子类的字段一一对应。
- [olmo/data/collator.py:143-169](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/collator.py#L143-L169)——子类定义与 `_relabel_item`：把 `item[input_id_field]` 映射成 `"input_ids"`、`item[attention_mask_field]` 映射成 `"attention_mask"`……未配置的字段一律映射成 `None`（父类用 `x.get(...)` 取值，`None` 会被跳过，所以「没配置的字段」等价于「样本里没有」）。`doc_lens_field` 单独处理（[olmo/data/collator.py:167-168](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/collator.py#L167-L168)）。
- [olmo/data/collator.py:171-174](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/collator.py#L171-L174)——`__call__`：只有当输入不是裸张量时才做重命名，然后委托父类完成全部填充与组装逻辑。

一句话：**字段重命名 = 先换键名，再用标准 collator**。官方测试 [tests/data/collator_test.py:173-194](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/data/collator_test.py#L173-L194) 用 `input_id_field="foo"`、`doc_lens_field="bar"` 完整演示了这条路径。

**⑤ 一个必须知道的边界**：评估侧的 `build_eval_dataloader` **不走** `build_collator`，而是固定使用默认 `DataCollator`（[olmo/data/__init__.py:99](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L99)）。也就是说自定义 collate_fn 只作用于训练 dataloader；评估数据仍要求是 memmap 路径。这不是缺陷而是分工：评估需要确定性重放，memmap 是最可靠的载体。

#### 4.2.4 代码实践

**实践目标**：通过官方测试确认动态导入机制「不挑对象」的本质，再用字段重命名方式接入一个键名不标准的数据集。

**操作步骤**：

1. 运行并阅读自定义 dataset 的测试：

   ```bash
   CUDA_VISIBLE_DEVICES='' pytest -v tests/data/custom_dataset_test.py
   ```

   对照 [tests/data/custom_dataset_test.py:12-31](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/data/custom_dataset_test.py#L12-L31)：两个用例分别用 `name="collections.Counter"`（全路径）和 `name="Counter", module="collections"`（分开指定）构建出同一个 `Counter` 实例，断言 `**args` 正确传成了 `{"x": 9, "y": 4}`。`Counter` 根本不是 Dataset——这证明了 ② 中「接口合规性由你负责」的含义。

2. 写一个字段重命名的验证脚本（示例代码）：

   ```python
   # relabel_demo.py —— 示例代码（非项目源码）
   from olmo.config import CustomDatasetCollatorConfig, CustomDatasetConfig, DataConfig, TrainConfig
   from olmo.data import build_collator

   cfg = TrainConfig()
   cfg.data = DataConfig(custom_dataset=CustomDatasetConfig(
       name="foo",  # 只影响 collator 分支判断，本例不真正实例化 dataset
       collate_config=CustomDatasetCollatorConfig(input_id_field="tokens"),
   ))
   collator = build_collator(cfg)
   items = [{"tokens": [5, 6, 7, 8]}, {"tokens": [9, 10]}]
   batch = collator(items)
   print(batch["input_ids"])
   ```

**需要观察的现象**：样本里只有 `tokens` 键，批输出里却出现了标准键 `input_ids`，且短样本被 pad 到长度 4。

**预期结果**：`build_collator` 返回 `CustomDatasetDataCollator` 实例（而不是普通 `DataCollator`），批中 `input_ids` 形状 `(2, 4)`，输出形如 `tensor([[5, 6, 7, 8], [9, 10, <pad>, <pad>]])`，`<pad>` 为你 `TrainConfig.model.pad_token_id` 的默认值（若打印出的 pad 值与 `cfg.model.pad_token_id` 不同，检查一下你对默认值的理解）。

**待本地验证**：第 2 步的具体 pad 数值取决于 `ModelConfig` 默认 `pad_token_id`，请以本地实际输出为准。

#### 4.2.5 小练习与答案

**练习 1**：为什么 `custom_dataset` 与 `data.paths` / `data.datasets` 互斥？从装配线代码找出依据。

**参考答案**：[olmo/data/__init__.py:138-143](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L138-L143) 显式抛出 `OLMoConfigurationError`。语义上，`build_train_dataloader` 内部是 if/else 二选一：配了 `custom_dataset` 就调 `build_custom_dataset`（数据获取逻辑全在你的类里），否则调 `build_memmap_dataset`（框架从 paths 读 memmap 文件）。两个都配会让「数据从哪来」出现二义性，所以入口处直接拒绝。

**练习 2**：自定义 Dataset 类必须继承 `torch.utils.data.Dataset` 吗？必须实现哪些方法？

**参考答案**：不是必须继承。装配线上真正消费它的 `IterableDataset` 只依赖两个操作：`len(self.dataset)`（[olmo/data/iterable_dataset.py:57-64](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L57-L64)）和 `self.dataset[idx]`（[olmo/data/iterable_dataset.py:185](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L185)）。任何满足这两点的对象（包括一个普通 list——`IterableDataset` 的类型签名就写着 `Sequence`）都能用；继承 `Dataset` 只是获得 PyTorch 生态的规范性。返回值形态上支持 dict、dataclass、裸 token 序列三种（见 [olmo/data/iterable_dataset.py:184-191](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L184-L191)）。

**练习 3**：`args` 里的参数如果与你的构造函数签名不匹配，错误会在哪一步暴露？

**参考答案**：在 `build_custom_dataset` 的最后一行 `dataset_class(**args)`（[olmo/data/custom_datasets.py:43](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/custom_datasets.py#L43)）抛出 Python 原生 `TypeError`。注意它不会被转成 `OLMoConfigurationError`——动态导入只兜住了「找不到模块/类」这类错误（`importlib.import_module` 抛 `ModuleNotFoundError`、`getattr` 抛 `AttributeError`），构造参数错误属于你的代码 bug。

### 4.3 动态导入与 collate_fn 完全接管

#### 4.3.1 概念说明

4.2 节的 `CustomDatasetDataCollator` 解决了「键名不标准」的问题，但批组装逻辑本身还是框架的。当你需要**改变批的内容**——加统计字段、动态采样、拼多个来源、按样本长度分组（length grouping）——就需要用自己的 collate 函数整体替换掉 `DataCollator`。

配置入口就是 `CustomDatasetConfig.collate_fn`：一个字符串，指向某个可导入模块里的函数。支撑它的是 OLMo 中最小也最通用的一段机制——**字符串 → Python 对象**的解析器 `extract_module_and_class`。理解这段三十行的代码，你同时就理解了 `name` 字段的解析规则，一举两得。

#### 4.3.2 核心流程

`build_collator(train_config)` 的三分支决策（[olmo/data/__init__.py:56-89](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L56-L89)）：

```
build_collator(cfg)
  │
  ├─ cfg.data.custom_dataset 为空?
  │     └─ 是 ──► 默认 DataCollator(pad_direction, pad_token_id)          # 预训练路径
  │
  ├─ custom_dataset.collate_fn 配置了字符串?
  │     └─ 是 ──► 解析字符串拿到 (module, function):
  │               ├─ collate_fn 自带路径 ("pkg.fn")? ──► 直接用
  │               ├─ 否则回退: custom_dataset.module
  │               ├─ 再回退: 从 custom_dataset.name 推断
  │               └─ importlib.import_module(module) + getattr(...)
  │                    └─ 成功 ──► 原样返回这个函数对象          # 完全接管路径
  │                    └─ AttributeError ──► OLMoConfigurationError
  │
  └─ 都没配 ──► CustomDatasetDataCollator(pad_direction, pad_token_id,
                                            **collate_config.asdict())   # 字段重命名路径
```

关键认知：**`collate_fn` 分支返回的是你的函数本身**，不包任何壳。这意味着你的函数将独自面对 `DataLoader` 的调用约定——入参是样本列表，出参必须是能通过 `split_batch` 检查的批字典。

#### 4.3.3 源码精读

**① 字符串解析器：extract_module_and_class。** [olmo/data/custom_datasets.py:46-55](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/custom_datasets.py#L46-L55)——按最后一个 `.` 切分：左边是模块、右边是对象名。`"foo.bar.Baz"` → `("foo.bar", "Baz")`；`"foo"`（不带点）→ `(None, "foo")`。官方测试 [tests/data/custom_dataset_test.py:5-9](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/data/custom_dataset_test.py#L5-L9) 把四种形态都断言了一遍。

**② collate_fn 分支的三级回退。** [olmo/data/__init__.py:64-79](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L64-L79)：

- 先 `extract_module_and_class(collate_fn)`——如果字符串自带模块路径（如 `"my_pkg.my_collate_fn"`），一步到位；
- 若 `collate_fn` 只是个光秃秃的函数名（解析出 module 为 `None`），依次回退到 `custom_dataset.module`、再回退到从 `custom_dataset.name` 推断模块——所以「dataset 和 collate 函数写在同一个模块里」时，`collate_fn` 只写函数名就够了；
- 最后 `getattr(importlib.import_module(module), function)` 取函数；找不到时把 `AttributeError` 转译成人话 `OLMoConfigurationError`，提示你「请写函数的全路径」（[olmo/data/__init__.py:72-78](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L72-L78)）；
- [olmo/data/__init__.py:79](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L79)——`return collator`：返回的就是你的函数对象，测试 [tests/data/collator_test.py:165-170](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/data/collator_test.py#L165-L170) 断言 `build_collator` 后 `collator is random.uniform`。注意这个测试只验证解析机制，`random.uniform` 接受 `(a, b)` 两个参数、真当 collate 用会立刻崩——它是个「展示机制」的最小用例，不是可用配置。

**③ 你的函数必须遵守的两条隐性契约**：

1. **入参是样本列表**（DataLoader 攒好的一批），且此时样本尚未填充——collator 是看到原始长度的唯一环节（这正好方便统计 token 数）。
2. **出参批字典的每个值要么是第 0 维等于批大小的张量，要么是长度等于批大小的列表**——这是 `split_batch` 的硬性要求：[olmo/train.py:941-950](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L941-L950) 遍历批字典的**每一个键**，张量走 `value.split(microbatch_size, dim=0)`、列表走切片，其他类型直接 `ValueError: unexpected item in batch`。而 `input_ids` 键必须存在（[olmo/train.py:936](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L936) 读取它）。只要满足这两条，多余的新键训练循环会视而不见（`get_labels` / `model_forward` 都只按键取数），完全安全。

顺带一提：最常见的「偷懒」做法是让自定义 collate 函数内部先构造一个 `DataCollator` 完成填充，再往结果字典里追加新字段——框架对 collator 的返回值不做类型检查，你甚至可以返回 `CustomDatasetDataCollator` 处理后的批再加工。下面实践就用这个思路。

#### 4.3.4 代码实践

**实践目标**（对应本讲实践任务）：实现一个自定义 collate 函数，为每个训练批额外注入「每个样本的真实 token 数」字段 `num_tokens`，保存为可导入模块，通过 `CustomDatasetConfig.collate_fn` 接入，并验证它贯穿 `build_collator` → `build_train_dataloader` 整条链路。

**操作步骤**：

1. 在一个空的工作目录（例如 `/tmp/olmo_ext_practice/`）里创建你的扩展模块 `my_olmo_ext.py`（示例代码，非项目源码）。它包含一个最小 Dataset 和目标 collate 函数：

   ```python
   # my_olmo_ext.py —— 示例代码（非项目源码）
   from typing import Any, Dict, List

   import torch
   from torch.utils.data import Dataset

   from olmo.config import PaddingDirection
   from olmo.data.collator import DataCollator

   PAD_TOKEN_ID = 50256  # 与下方 ModelConfig 的 pad_token_id 保持一致


   class MyTinyDataset(Dataset):
       """极简自定义数据集：返回变长的 input_ids 列表，模拟微调数据。"""

       def __init__(self, num_items: int = 16, seed: int = 42):
           g = torch.Generator().manual_seed(seed)
           self.items = [
               {"input_ids": torch.randint(10, 100, (int(torch.randint(3, 10, (1,), generator=g)),), generator=g).tolist()}
               for _ in range(num_items)
           ]

       def __len__(self) -> int:
           return len(self.items)

       def __getitem__(self, index: int) -> Dict[str, Any]:
           return self.items[index]


   def collate_with_token_counts(items: List[Dict[str, Any]]) -> Dict[str, Any]:
       """自定义 collate 函数：先复用框架填充，再注入 num_tokens 统计字段。"""
       # 此时 items 尚未填充——这是统计原始长度的唯一时机
       counts = [len(x["input_ids"]) for x in items]
       # 复用 DataCollator 完成左右填充与批组装
       batch = DataCollator(pad_direction=PaddingDirection.right, pad_token_id=PAD_TOKEN_ID)(items)
       # 契约: 新字段必须是第 0 维 == 批大小的张量（或等长列表），否则 split_batch 会抛 ValueError
       batch["num_tokens"] = torch.tensor(counts, dtype=torch.long)
       return batch
   ```

2. 同目录创建驱动脚本 `run_my_collator.py`（示例代码，非项目源码）：

   ```python
   # run_my_collator.py —— 示例代码（非项目源码）
   import tempfile
   from pathlib import Path

   import my_olmo_ext
   from olmo.config import CustomDatasetConfig, DataConfig, ModelConfig, TrainConfig
   from olmo.data import build_collator, build_train_dataloader

   cfg = TrainConfig(
       model=ModelConfig(pad_token_id=my_olmo_ext.PAD_TOKEN_ID),
       save_folder=str(Path(tempfile.mkdtemp()) / "checkpoints"),  # 必须是不存在的干净目录
       global_train_batch_size=8,     # IterableDataset 的全局批大小（单进程 world_size=1）
       device_train_batch_size=4,    # 正常由 scripts/train.py 推导，实践中手动设置
       device_train_microbatch_size=4,
       data=DataConfig(custom_dataset=CustomDatasetConfig(
           name="my_olmo_ext.MyTinyDataset",
           args={"num_items": 16},
           collate_fn="my_olmo_ext.collate_with_token_counts",
       )),
   )

   # 验证 1: build_collator 原样返回我们配置的函数
   collator = build_collator(cfg)
   assert collator is my_olmo_ext.collate_with_token_counts, "collate_fn 未被正确解析!"

   # 验证 2: build_train_dataloader 装配完整数据管线并产出带新字段的批
   dataloader = build_train_dataloader(cfg)
   batch = next(iter(dataloader))
   print("批的键:", sorted(batch.keys()))
   print("input_ids 形状:", batch["input_ids"].shape)
   print("index(IterableDataset 注入):", batch["index"].tolist())
   print("num_tokens(我们的新字段):", batch["num_tokens"].tolist())

   assert "num_tokens" in batch
   assert batch["num_tokens"].shape[0] == batch["input_ids"].shape[0] == 4
   assert batch["num_tokens"].sum() == (batch["input_ids"] != my_olmo_ext.PAD_TOKEN_ID).sum(), \
       "num_tokens 应等于批内非 pad token 总数"
   print("全部断言通过 ✔")
   ```

3. 在该目录下运行（让 Python 能找到你的模块）：

   ```bash
   cd /tmp/olmo_ext_practice && python run_my_collator.py
   ```

   没装 OLMo 时先回到仓库根目录执行 `pip install -e .[all]`（见 u1-l1）。

**需要观察的现象**：

- `collator is my_olmo_ext.collate_with_token_counts` 通过——`collate_fn` 字符串被 `importlib` 解析成了函数对象本身；
- 批字典里同时出现 `input_ids`、`index`（`IterableDataset` 注入、`DataCollator` 顺手批处理）、`num_tokens`（我们的新字段）；
- `num_tokens` 记录的是填充**前**的原始长度（值在 3–9 之间），而 `input_ids` 的第 1 维等于批内最长样本（右填充生效）；
- 最后的 sum 断言通过：右填充时「非 pad 的 token 数」恰好等于原始 token 总数。

**预期结果**：脚本末尾打印 `全部断言通过 ✔`，批形状形如 `torch.Size([4, 9])`（4 个样本、最长 9 个 token）。若报 `ModuleNotFoundError: No module named 'my_olmo_ext'`，说明你没在模块所在目录运行；若报 `train data working directory already exists`，说明 `save_folder` 不干净，换一个 `tempfile.mkdtemp()` 目录即可。

**待本地验证**：由于 `MyTinyDataset` 的序列长度由随机种子决定，具体数值以本地输出为准；`num_tokens` 中每个值都应小于或等于 `input_ids.shape[1]`。

#### 4.3.5 小练习与答案

**练习 1**：把配置写成 `collate_fn="collate_with_token_counts"`（不带模块路径），同时 `name="my_olmo_ext.MyTinyDataset"`——能工作吗？依据是什么？

**参考答案**：能。回退链条是：`extract_module_and_class("collate_with_token_counts")` 解析出 module 为 `None` → 回退检查 `custom_dataset.module`（本例未设）→ 再回退从 `name` 推断出模块 `"my_olmo_ext"`（[olmo/data/__init__.py:66-71](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L66-L71)），最终 `importlib.import_module("my_olmo_ext")` + `getattr(..., "collate_with_token_counts")` 成功。这正是配置字段注释里「假设 collate 函数与 dataset 类同模块，除非用全路径另行指定」的含义（[olmo/config.py:657-659](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L657-L659)）。

**练习 2**：如果把实践中的 `batch["num_tokens"] = torch.tensor(counts, ...)` 改成 `batch["num_tokens"] = sum(counts)`（一个标量 int），什么时候会出问题？

**参考答案**：构建 dataloader、取批、打印都不会报错——问题潜伏到训练循环里。当 `device_train_microbatch_size < device_train_batch_size` 时，`split_batch` 遍历批字典发现 `num_tokens` 既不是张量也不是列表，抛 `ValueError: unexpected item in batch: 'num_tokens=...'`（[olmo/train.py:949-950](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L949-L950)）；而当微批等于批大小时 `split_batch` 走 `return [batch]` 的快捷路径（[olmo/train.py:937-938](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L937-L938)），标量会被静默放过。这类「只在特定配置下引爆」的错误正是要牢记两条隐性契约的原因。

**练习 3**：为什么统计 token 数要在调用 `DataCollator` **之前**数 `len(x["input_ids"])`，而不能在填充后的批上数？

**参考答案**：填充后 `input_ids` 每行都等于 \( L_{\max} \)，长度信息已经丢失。要恢复它得数「不等于 pad_token_id 的个数」——但这有一个陷阱：如果真实数据里恰好出现 pad token（例如用 eos 当 pad、而文本里本来就有 eos），填充后统计就会出错。collator 输入侧（样本尚未填充）是拿到精确原始长度的唯一可靠时机。

## 5. 综合实践

**任务**：把本讲三个模块串成一次完整的「微调数据接入」演练——同一个自定义数据集，先后用**字段重命名**（框架 collator）与 **collate_fn 完全接管**（自己的 collator）两种方式接入，并验证新字段能穿过微批次切分。

**步骤**：

1. **准备数据集**：沿用 4.3.4 的 `MyTinyDataset`，但把样本键从 `input_ids` 改名为 `tokens`（模拟你自己的数据格式），每个样本再带上 `attention_mask`（全 1 列表，与 `tokens` 等长）。
2. **方式 A：字段重命名**。配置 `CustomDatasetConfig(name="my_olmo_ext.MyTinyDataset", collate_config=CustomDatasetCollatorConfig(input_id_field="tokens", attention_mask_field="masks"), args={...})`，不配 `collate_fn`。用 `build_collator(cfg)` 确认返回 `CustomDatasetDataCollator`，手动调用一批，断言输出批里出现 `input_ids` 与 `attention_mask` 键（重命名生效），且 `attention_mask` 的 pad 位是 0.0。
3. **方式 B：collate_fn 完全接管**。在 `my_olmo_ext.py` 中把 4.3.4 的 `collate_with_token_counts` 扩展为同时处理 `tokens`/`masks` 键名（或先用 `CustomDatasetDataCollator` 做重命名再加工），保持输出契约：`num_tokens` 为第 0 维等于批大小的张量。配置 `collate_fn="my_olmo_ext.collate_with_token_counts"` 重新装配。
4. **微批次切分验证**：把 `device_train_batch_size` 设为 4、`device_train_microbatch_size` 设为 2，取一个批后手动模拟 `Trainer.split_batch` 的切分（或直接阅读 [olmo/train.py:934-954](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L934-L954) 推演）：`batch["num_tokens"].split(2, dim=0)` 应得到两个各含 2 个元素的张量，与两个微批的 `input_ids` 第 0 维一一对应。

**预期结果**：两种方式都能从 `build_train_dataloader` 拿到形状一致的批；方式 B 的批额外带 `num_tokens`；第 4 步的切分结果证明新字段在梯度累积场景下语义正确（每个微批的 token 统计与它自己的样本对应）。

**待本地验证**：第 2 步中 `CustomDatasetDataCollator` 对 `masks` 字段重命名后的具体输出，建议直接与 [tests/data/collator_test.py:173-194](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/data/collator_test.py#L173-L194) 的断言方式对照确认。

## 6. 本讲小结

- `DataCollator` 是 OLMo 的批组装器：按 `pad_direction`（默认右填充，`DataConfig` 可配）把变长样本补齐成 \( B \times L_{\max} \)，input_ids 补 pad token、attention_mask 补 0.0、浮点 attention_bias 补 `-inf`、label_mask 补 `False`、doc_lens 补 0 对齐。
- 批字典的键「按需出现」：样本里有什么字段批里才有什么键；`input_ids` 是唯一必需键，`index` 由 `IterableDataset` 自动注入。
- 批字典是数据流水线与训练循环的契约：`get_labels` 消费三类掩码生成 labels，`model_forward` 消费五个键喂模型，`split_batch` 要求批中所有值是「第 0 维等于批大小的张量」或「等长列表」。
- 自定义数据集的接入点只有一个配置类 `CustomDatasetConfig`：`name`/`module`/`args` 经 `build_custom_dataset` 动态导入实例化你的类（接口合规性由你负责），随后仍会套上 `IterableDataset` 的确定性打乱与分片。
- 三种 collator 路径按优先级：`collate_fn` 字符串（完全接管，函数原样返回）> `collate_config` 字段重命名（`CustomDatasetDataCollator`）> 默认 `DataCollator`；`extract_module_and_class` 的「最后一个点」切分规则 + 三级 module 回退是动态导入的核心。
- 两个如实提醒：`CustomDatasetConfig.token_field` 在当前代码中声明但无消费点，不要指望它生效；评估侧 `build_eval_dataloader` 固定用默认 `DataCollator`，自定义 collate 只作用于训练。

## 7. 下一步学习建议

- **下一讲 u3-l1（OLMo 模型总体解剖）**：本讲结尾的批字典即将成为模型的输入——`model_forward` 传入的 `input_ids` / `attention_mask` / `attention_bias` / `doc_lens` / `max_doc_lens` 在模型内部如何被消费，正是下一讲的起点。
- **回看 u4-l3（微批次切分与损失计算）**：当你真正跑训练时，`split_batch` 的约束会从「纸面契约」变成必须处理的现实，建议届时回头验证本讲综合实践的第 4 步。
- **延伸阅读**：想看「官方如何测试一个数据组件」的完整范式，通读 [tests/data/collator_test.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/data/collator_test.py)（9 个测试覆盖了 collator 的全部字段与三种构建路径），以及 [tests/conftest.py:63-78](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/conftest.py#L63-L78) 的 `train_config` 夹具——本讲实践脚本的配置方式与它一脉相承。
- 如果你打算真的微调 OLMo：先用 u2-l3 的 `prepare_memmap_dataset.py` 把数据 token 化，再决定用 memmap 路径（预训练式）还是本讲的自定义 Dataset（微调式）接入。
