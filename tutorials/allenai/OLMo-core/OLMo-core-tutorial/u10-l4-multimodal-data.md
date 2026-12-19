# 多模态数据管线：sequence builder、packing 与 collator

## 1. 本讲目标

学完本讲后，你应该能够：

1. 跟踪「一行原始数据 → 消息序列 → 布局展开 → 加权截断 → 打包 → 稠密 batch」的**逐实例（per-instance）多模态数据流**，并说明它与 u4 文本管线（composable 的 token 流打包）的根本区别：图像张量必须与 token 序列**随样本同行**，不能只靠一维 token 数组描述。
2. 手推 `build_branched_sequence` 的输出：给定共享前缀与 N 个「标注分支」，写出 `input_ids` / `position_ids` / `subsegment_ids` / `loss_masks` / `labels` 的期望值，并解释「分支隔离 + 位置重叠 + response-only 损失 + \(1/\sqrt{n}\) 加权」四件事如何共存于同一个序列。
3. 说明 **qwen3 与 document 两种消息布局**的取舍：发布版 Molmo2 走 Qwen3 chat 模板，而 s002 阶段-1 的 LM 在 Dolma2 纯文档上预训练（无 BOS、EOS 即文档边界、无角色标签）——同一份对话在两种序列化器下产生不同的 token 序列，连**截断时保护的范围**也不同（只保护 `<im_patch>`，还是保护全部图像结构 token）。
4. 掌握 `truncate_example` 的**图像结构 token 保护**与 `recompute_root_subsegments` 的**分支权重重算**：为什么 `#<im_patch> == #pooled-features` 不变式绝对不允许被截断破坏，什么时候才需要把 \(1/\sqrt{n}\) 重算成 \(1/\sqrt{n'}\)。
5. 使用 **packing**（next-fit 与 2D 背包两种策略）与 `MultimodalCollator` 组装 batch，解释 `example_ids` 跨样本隔离、文本/图像不混包、全文本 batch 的 dummy crop、`router_token_mask` 各自解决什么问题。
6. 模仿现有数据集模块的标准骨架（`Config` + `__getitem__` → `encode_sft_example` → `truncate_for_format`），为一个假设的「图像 + 文本」数据源写出接入代码，并验证两道截断防线确实会拒绝切断图像 token。

本讲依赖 u10-l3 建立的视觉侧契约（`preprocess_image_molmo2`、`build_image_token_ids`、`Molmo2TokenIds`）；混合加载与训练配方（`MixtureDataLoader`、Molmo2 stage-1/2 脚本）在 u10-l10 讲，对齐训练阶段的专用数据源（文本回放、感知数据）在 u11-l3 讲。

## 2. 前置知识

本讲默认你已读过 u10-l3（视觉编码器与多模态模型组件）与 u4-l1/u4-l2（文本侧数据加载）。以下概念用一段话解释：

- **逐实例（per-instance）数据路径**：文本侧的 `NumpyDataset`/composable 管线处理的是一维 token 流，样本 = 从流上切下来的一段整数。多模态不行：每个样本除了 token 序列，还携带形状可变的图像裁剪张量 `images` 与池化索引 `pooled_patches_idx`，它们必须与该样本的 token 序列一一对应。因此本讲的管线是 map-style 数据集：`__getitem__(index)` 返回一个完整的 dict，五个 1-D 数组描述 token 侧、两个变维数组描述图像侧。
- **标注（annotation）**：一张图片可以配多条监督文本（比如 caption 与 transcript 各一条，或同一问题的多个答案）。Molmo2 的做法不是随机抽一条，而是把多条标注作为**隔离的分支**全部装进一个序列（分支即 branch，见 4.1）。
- **response-only 损失**：只在「助手回答」的 token 上计损失；前缀（图像块、用户问题、assistant 头）位置的损失权重为 0。`loss_masks` 是一个**浮点**逐 token 权重——不是 0/1 掩码——权重可以承载 \(1/\sqrt{n}\) 与逐分支缩放。
- **shift（移位对齐）**：语言模型做的是 next-token 预测，位置 \(t\) 的输入要预测位置 \(t+1\) 的 token。装配器预先把 `labels` 与 `loss_masks` 左移一位，使模型侧可以直接按位置对齐消费（u6-l2 的 `Transformer` 默认路径是自己移位的，而这里在数据侧提前完成）。
- **打包（packing）**：把多个短样本拼接进一个长序列以消除 padding。文本侧（u4-l2 的 `Packing`）靠文档边界隔离；多模态侧靠 `example_ids` + `subsegment_ids` + `position_ids` 三个逐 token 向量（见 4.5）。
- **右填充（right-pad）**：batch 内样本长短不一，collator 在序列**尾部**补 pad token。尾部正是「只有回答文本」的方向——这是「图像块在前部、截断只许发生在尾部」这条铁律的几何基础。
- **`#<im_patch> == #pooled-features` 不变式**（u10-l3）：序列里每个 `<im_patch>` 占位 token 恰好对应 `pooled_patches_idx` 的一行池化特征，连接器按它 gather。多一个少一个，模型直接报错。**截断绝不允许破坏它**——这是本讲反复出现的主题。

形状记号：序列长 \(L\)、批大小 \(B\)、每样本裁剪数 \(C\)、每裁剪 patch 数 \(P = 729 = 27^2\)、patch 向量维 \(588 = 3 \times 14^2\)、池化组大小 \(4 = 2 \times 2\)、分支数 \(n\)。

## 3. 本讲源码地图

| 文件 | 作用 |
| --- | --- |
| [src/olmo_core/data/multimodal/sequence_builder.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/sequence_builder.py#L1-L349) | 序列装配核心：`build_packed_sequence`（共享前缀 + 纯回答分支、carry-over）与 `build_branched_sequence`（每个分支自带用户轮）；以及逐样本 RNG 流 `example_rng` |
| [src/olmo_core/data/multimodal/message_sequence.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/message_sequence.py#L1-L213) | `encode_sft_example`：把（PIL 图像、对话轮）端到端装配成训练样本 dict 的 MessageSequence 入口 |
| [src/olmo_core/data/multimodal/qwen3_layout.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/qwen3_layout.py#L1-L116) | qwen3（发布版）消息布局：chat 模板展开、`<\|im_start\|>user\n` 前缀、多图前缀 |
| [src/olmo_core/data/multimodal/document_layout.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/document_layout.py#L1-L90) | document（s002 原生）消息布局：EOS 文档边界 + 无角色纯文本、Molmo `message_format=none` 的空格分隔约定 |
| [src/olmo_core/data/multimodal/sft_common.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/sft_common.py#L1-L459) | 共享构件：`truncate_example` / `truncate_for_format` 加权截断、`get_example_with_skip` 坏行跳过、`EpochSeededExamples` epoch 感知 RNG、`load_hf_dataset` parquet 读取 |
| [src/olmo_core/data/multimodal/packing.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/packing.py#L1-L575) | 跨样本装箱：`pack_examples` 拼接、`iter_packs`（next-fit / 缓冲 2D 背包）、`DynamicPacker`（mm_olmo SFT 奇偶一致） |
| [src/olmo_core/data/multimodal/collator.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/collator.py#L1-L203) | `MultimodalCollator`：右填充、定长截断守卫、dummy crop、`router_token_mask` |
| [src/olmo_core/data/multimodal/message_weight.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/message_weight.py#L1-L90) | `MessageWeight`：损失权重的「字符串档位 + 运行期覆盖」组合（对标 mm_olmo 同名类） |
| [src/olmo_core/nn/vision/molmo2_tokens.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_tokens.py#L23-L40) | token 契约（u10-l3 详讲）：`IM_PATCH_ID = 151938`、`IMAGE_TOKEN_IDS`、`build_image_token_ids` 展开图像块 |
| [src/test/data/multimodal/multimodal_data_test.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/multimodal_data_test.py#L61-L893) | 本讲组件的 CPU 回归测试：装配、截断重缩放、collator 守卫、packer 行为 |
| [src/test/data/multimodal/sft_datasets_test.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/sft_datasets_test.py#L115-L299) | 离线可跑的端到端模式：`_FakeTokenizer`、`_tiny_image`、合成 parquet → 数据集 → 样本 |

阅读顺序建议：先 4.1（装配核心）再 4.2（端到端入口），因为 `encode_sft_example` 的每一步都是对 `build_branched_sequence` 输入的构造。

## 4. 核心概念与源码讲解

本讲的管线可以画成一条单向流水线：

```text
原始行 (parquet/Arrow: 图像 + 问题 + 回答[, …多标注])
   │  数据集模块 _build(index, epoch)          ← 你要仿写的骨架（4.2/综合实践）
   ▼
encode_sft_example ──► 布局展开 (qwen3 | document)      (4.2, 4.3)
   │   图像: preprocess_image_molmo2 → crops/pooled/grid
   │   token: 前缀 + 分支 → build_branched_sequence       (4.1)
   ▼
truncate_for_format ──► 右截断到 max_sequence_length       (4.4)
   ▼
iter_packs / pack_examples ──► 跨样本装箱 + example_ids    (4.5)
   ▼
MultimodalCollator ──► 稠密 batch 张量                     (4.6)
   ▼
MultimodalLM.forward（u10-l3）/ MultimodalOLMoDDPModel（u11-l1）
```

### 4.1 分支序列装配：build_branched_sequence

#### 4.1.1 概念说明

一条「图像 + 问题 + 回答」样本的监督信号只覆盖回答；但一张图往往有**多条标注**（多种问法、多个答案、caption + transcript）。两种朴素做法都有缺陷：随机抽一条标注（丢信息、需要多次 epoch 才能见全）或者拼成多轮对话（让不同标注互看，答案之间没有因果先后，训练分布失真）。Molmo2 的方案是把它们做成**同前缀、互相隔离的平行分支**：共享前缀（BOS/文档边界 + 图像块）只算一次，每条标注是一个独立的分支段，各分支**重叠同一片 RoPE 位置**（都从前缀末尾继续），注意力上互相看不见，损失上各自计权。这样一个序列装下了「这图的所有监督」，而训练效果在期望上等价于每次随机抽一条标注。

`build_branched_sequence` 是这个方案的纯函数实现，它是整个多模态数据管线的核心。模块 docstring 直说这是 mm_olmo `RefactoredExamplePreprocessor`（`flatten_tree` + `build_sequence`）的去依赖移植。

#### 4.1.2 核心流程

输入：`prefix_ids`（共享前缀 token，通常是「文档边界/用户头 + 图像块」）、`branches`（每条标注一组 `(context_ids, response_ids)` 段；一条标注也可以是**多轮**对话——一列段）、`eos_id`、`loss_token_weighting`。

```text
1. 校验：weighting 必须是三种之一；branches 非空；prefix 非空
2. 把每条分支归一化成「(context, response) 段列表」(_as_segments：
   兼容「单 pair」与「pair 列表」两种传参形状)
3. 每条分支 → 一个 part：
   - tokens = ctx₀ + resp₀ + ctx₁ + resp₁ + …（多轮顺序拼接）
   - loss 权重只写在 response 区间上；权重 w = 1.0，
     若 root_length 档则 w = 2/√(该分支回答 token 总数；单标注样本再 +1 计 EOS)
   - 只有分支最后一个 token 是 seg_end（段末 → 预测 EOS）
4. 单分支：prefix + 分支拼成完全因果的序列，位置 0..L-1 连续，无 subsegment_ids
5. 多分支：
   - prefix 成为一个 part：subsegment_id = 10000 (ATTEND_ALL)，位置 0..len(prefix)-1
   - 每条分支成为一个 part：subsegment_id = 0,1,2,…，
     位置从 len(prefix) 起各自编号（重叠！）
6. 全部 part 沿 token 轴 concat → input_ids / position_ids / seg_ends / loss
7. labels 左移一位；seg_end 位置改成 eos_id
8. loss_masks 左移一位对齐 labels；seg_end 位置保留未移位的权重
9. 多分支且 root_* 档：loss_masks 整体 × 1/√n
10. token_type_ids = isin(input_ids, IMAGE_TOKEN_IDS)（图像 token 标 1）
```

注意力隔离的规则在模型侧（u10-l3 的 `MultimodalLM.forward`）是：

\[ \text{mask}(q,k) = \text{causal}(q,k) \wedge \big(\text{subseg}[q] \le \text{subseg}[k]\big) \wedge \big(\text{example}[q] = \text{example}[k]\big) \]

把前缀的 id 设成 10000（大于任何分支 id）之后：前缀 query 只满足 `subseg[q] ≤ subseg[k]` 当 \(k\) 也是前缀（10000 ≤ 10000）——前缀只看前缀；分支 \(i\) 的 query 可以看前缀（\(i \le 10000\)）与自己（\(i \le i\)），但看不了兄弟分支（\(i \le j\) 不成立当 \(j<i\)，而 \(j>i\) 的分支又排在序列更后面被因果掩码挡住）——恰好实现「分支只见前缀与自己」。

\(1/\sqrt{n}\) 加权的意义：若不缩放，\(n\) 条分支的损失平方质量是单标注样本的 \(n\) 倍，样本有效权重随标注数量膨胀；缩放后每个监督 token 的权重为 \(1/\sqrt{n}\)，\(n\) 条分支合计的平方质量

\[ \sum_{i=1}^{n} \sum_{t \in \text{resp}_i} \left(\frac{1}{\sqrt{n}}\right)^{2} = \frac{1}{n} \sum_{i=1}^{n} \sum_{t \in \text{resp}_i} 1 = \sum_{t} 1 \]

恰与单标注样本相同——所以 docstring 说「打包序列在期望上等价于采样一条标注」。

#### 4.1.3 源码精读

先看两个全局常量——10000 的语义与三档权重枚举：

- [src/olmo_core/data/multimodal/sequence_builder.py:L28-L33](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/sequence_builder.py#L28-L33)：`ATTEND_ALL_SUBSEGMENT_ID = 10000` 是共享前缀的子段 id，注释说明「大于任何分支 id，使 `subseg[q] <= subseg[k]` 规则下前缀只注意前缀、每个分支都能注意前缀」，对标 mm_olmo 的 `ATTEND_ALL_SUBSEGMENT_ID`；`LOSS_TOKEN_WEIGHTINGS = ("none", "root_subsegments", "root_subsegments_root_tokens")` 是三档损失权重。

多分支装配的关键代码（分支 part 的构造）：

- [src/olmo_core/data/multimodal/sequence_builder.py:L259-L279](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/sequence_builder.py#L259-L279)：`_branch_part` 把一条分支展开成 part——上下文与回答交替拼进 `tokens`，`loss_spans` 记录每段回答的区间，权重只写进这些区间；`seg_end[-1] = True` 只把分支最后一个 token 标为段末（多轮对话中间的回答结尾**不会**产生 EOS 损失）。

- [src/olmo_core/data/multimodal/sequence_builder.py:L296-L318](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/sequence_builder.py#L296-L318)：多分支路径——前缀 part 拿 `ATTEND_ALL_SUBSEGMENT_ID`、位置从 0 连续编号；每条分支 part 拿自己的 `branch_idx`、位置从 `start_position = len(prefix_ids)` 起编号。注释明确「branches continue from end of prefix (no carry-over)」。

```python
start_position = len(prefix_ids)  # branches continue from end of prefix (no carry-over)
...
    position=np.arange(start_position, start_position + n, dtype=np.int64),
    subsegment_id=branch_idx,
```

拼接与移位（本模块最值得逐行读的 20 行）：

- [src/olmo_core/data/multimodal/sequence_builder.py:L320-L337](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/sequence_builder.py#L320-L337)：所有 part 沿轴拼接；`labels[:-1] = input_ids[1:]` 完成移位、`labels[seg_ends] = eos_id` 让每个分支末尾预测 EOS；`loss_masks` 做同样的移位对齐，段末位置保留原权重；最后多分支时整体 `÷ np.sqrt(n_branches)`。

```python
labels = np.zeros_like(input_ids)
labels[:-1] = input_ids[1:]
labels[seg_ends] = eos_id

loss_mask_shifted = np.zeros_like(loss_mask)
loss_mask_shifted[:-1] = loss_mask[1:]
loss_mask_shifted[seg_ends] = loss_mask[seg_ends]
if multi and loss_token_weighting in ("root_subsegments", "root_subsegments_root_tokens"):
    loss_mask_shifted = loss_mask_shifted / np.sqrt(n_branches)
```

- [src/olmo_core/data/multimodal/sequence_builder.py:L338-L349](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/sequence_builder.py#L338-L349)：返回 dict——`input_ids`/`labels`/`loss_masks`/`position_ids`/`token_type_ids` 五个等长 1-D 数组；`subsegment_ids` **只在多分支时**出现（单分支序列完全因果，无需子段）。

姊妹函数 `build_packed_sequence` 的差异值得对比记忆：

- [src/olmo_core/data/multimodal/sequence_builder.py:L129-L168](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/sequence_builder.py#L129-L168)：caption 型布局——前缀以 assistant 头结尾，**末 token carry-over** 进每条「纯回答」分支（`branch_tokens = [carry_over] + response_ids`，carry-over 位置不计损失），各分支位置从 `len(prefix) - 1` 起。`build_branched_sequence` 则面向 pointing/counting 型布局——每条分支自带完整用户轮，无需 carry-over。

另外注意 `encode_sft_example` 之前的逐样本 RNG：

- [src/olmo_core/data/multimodal/sequence_builder.py:L36-L54](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/sequence_builder.py#L36-L54)：`example_rng(seed, index, epoch, dataset_len)` 用 mm_olmo 的派生式 \((\text{seed} \times 195172 + \text{index} + \text{len} \times \text{epoch}) \bmod (2^{32}-1)\) 生成每个样本独立的随机流——每个样本的增广选择（transcript 抽哪条、pointing 风格）跨进程、跨断点续训可复现。

仓库的回归测试是这个模块最好的「可执行文档」：

- [src/test/data/multimodal/multimodal_data_test.py:L61-L78](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/multimodal_data_test.py#L61-L78)：双分支样例断言——`input_ids` 是前缀 + 分支 0 + 分支 1 的直排；`position_ids` 为 `[0,1,2, 3,4,5,6, 3,4,5,6]`（重叠）；`subsegment_ids` 为 `[10000,10000,10000, 0,0,0,0, 1,1,1,1]`；非零 loss 权重恰为 \(1/\sqrt{2}\)；分支末位 `labels` 为 EOS。
- [src/test/data/multimodal/multimodal_data_test.py:L80-L86](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/multimodal_data_test.py#L80-L86)：单分支样例断言无 `subsegment_ids`、位置连续、回答段权重为 1。

#### 4.1.4 代码实践

**实践目标**：不经任何图像/分词器，用裸 token id 手动验证你对 `build_branched_sequence` 输出的推演。

**操作步骤**（示例代码，完全照搬测试里的输入形状）：

```python
# 示例代码：模仿 test_build_branched_sequence_two_branches
import numpy as np
from olmo_core.data.multimodal import build_branched_sequence

out = build_branched_sequence(
    [100, 151938, 151937],                       # 前缀：BOS + 2 个图像 token
    [([10, 11], [20, 21]), ([12, 13], [30, 31])], # 2 条分支：各 2 token 上下文 + 2 token 回答
    eos_id=1,
)
for k, v in out.items():
    print(k, v.tolist())
```

**需要观察的现象**：`position_ids` 两段分支重叠；`subsegment_ids` 前缀为 10000；`loss_masks` 只在回答预测位非零且值为 \(1/\sqrt{2} \approx 0.707\)；两个分支的最后一个位置 `labels` 都是 1（EOS）。

**预期结果**：与 [multimodal_data_test.py:L61-L78](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/multimodal_data_test.py#L61-L78) 的断言逐项一致。具体打印值待本地验证（本讲义生成环境未运行 Python）。

#### 4.1.5 小练习与答案

**练习 1**：把上面样例的分支改成 3 条（权重档位保持默认 `root_subsegments`），回答 token 的 loss 权重变成多少？总平方质量是多少？

**答案**：每条分支的每个回答 token 权重变为 \(1/\sqrt{3} \approx 0.577\)。按每条分支 2 个回答 token 计：3 条分支共 6 个监督 token，平方质量 \(6 \times \left(\frac{1}{\sqrt{3}}\right)^2 = 6 \times \frac{1}{3} = 2\)，与「单分支样本（2 个监督 token、权重 1，平方质量 \(2 \times 1 = 2\)）」相同——这就是「等价于抽一条标注」的数值含义。

**练习 2**：为什么 `labels[seg_ends] = eos_id` 要在移位**之后**执行？如果先设段末再整体移位会怎样？

**答案**：移位让位置 \(t\) 的 label 变成 `input_ids[t+1]`——分支末尾的下一个 token 本是**下一分支的开头**，移位后段末会错误地预测「下一条分支的首 token」。移位后重写 `labels[seg_end] = eos_id`，把每个分支的终止监督修正为 EOS（也匹配推理时「模型说完就该停」的行为）。多轮对话分支中间轮的末位不是 seg_end，因此中间轮不学 EOS、只有分支真正结尾学。

**练习 3**：前缀的 subsegment id 为什么必须**大于**所有分支 id，而不是取 0？

**答案**：规则是 query 只看 `subseg[k] >= subseg[q]` 的 key。若前缀 id 取 0，任何分支 query（id ≥ 0）都能满足 `subseg[q] <= subseg[k]` 指向前缀，但前缀 query（id 0）也能看到一切 `subseg >= 0` 的 key——包括所有分支，前缀就不再只注意前缀。取 10000 后前缀 query 只能匹配同为 10000 的前缀 key，分支 query 仍能匹配 10000（前缀）与自己。

### 4.2 MessageSequence 端到端：encode_sft_example

#### 4.2.1 概念说明

`encode_sft_example` 是数据集模块与装配核心之间的「总装车间」：输入一个（或一组）PIL 图像与若干对话轮，输出一个完整的训练样本 dict。它把四件事串在一起：图像的多裁剪预处理（u10-l3 的 `preprocess_image_molmo2`）、对话轮到分支的归一化、按 `message_format` 选择布局序列化器（4.3）、以及调用 `build_branched_sequence`（4.1）。多图样本（最多 `max_images=5` 张）遵循 mm_olmo 的 `MultiImagePreprocessor` + `build_sequence` 约定：每张图独立裁剪预算、多图时每块前加 `Image {i+1}` 文本、裁剪沿 crop 轴拼接、每张图的池化索引按运行中的 crop-patch 计数偏移。

#### 4.2.2 核心流程

```text
1. 校验 message_format ∈ {"qwen3", "document"}；token_ids 缺省用 DEFAULT_MOLMO2_TOKEN_IDS
2. 图像侧：逐图 preprocess_image_molmo2
     → crops (n_crops, 729, 588)，pooled (n_pool, 4)（本图局部索引）
     → pooled 整体加上累计偏移 pooled_offset（指向拼接后的总 crop×patch 轴）
     → grid (resized_h, resized_w, h, w)
3. turns 归一化为「分支列表」：
     - 扁平 [(q,a),...] → 每对是一条独立分支（单轮多标注）
     - 嵌套 [[(q,a),...],...] → 每个内层列表是一条多轮分支
     - 丢弃空回答；无有效分支则报错；多分支时用样本 RNG 洗牌分支顺序
4. 前缀：_multi_image_prefix_ids
     - qwen3: [<|im_start|>user\n] ；document: [EOS]
     - 每张图：多图时 "Image {i+1}" 文本 + build_image_token_ids(grid 展开)
5. 分支 token 化（按 message_format 分派，见 4.3）
6. build_branched_sequence(prefix, branches, eos_id, …) → 序列 dict
7. MessageWeight.from_string(loss_token_weighting).with_overrides(message_weight)
   → apply_message_weight_to_loss_masks：只再乘标量 weight（分支缩放已做过）
8. 附着图像侧：images = 各图 crops 沿 crop 轴 concat；pooled_patches_idx 同理
   纯文本样本：images (0,729,588)、pooled (0,4) 全 -1 —— 形状约定与文本样本一致
```

形状变化链（本讲综合实践要你亲手梳理的那条链）：

```text
PIL Image (H, W, 3)
  → preprocess_image_molmo2 → crops (n_crops, 729, 588)、pooled (n_pool, 4)、grid (4,)
  → 前缀 ids：[头部] + "Image i+1"… + [low_res_im_start] + resized_h×resized_w 个 <im_patch>
              + <im_end><im_start> + h×(w×<im_patch> + <im_col>) + <im_end>
  → build_branched_sequence → input_ids (L,) 等五个 1-D 数组 [+ subsegment_ids (L,)]
  → 附着 images (n_crops, 729, 588) 与 pooled_patches_idx (n_pool, 4)
```

#### 4.2.3 源码精读

- [src/olmo_core/data/multimodal/message_sequence.py:L61-L85](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/message_sequence.py#L61-L85)：`encode_sft_example` 的签名与多图约定——`max_crops`（默认 8）/`max_images`（默认 5）/`p_high_res`/`high_res_max_crops` 传给预处理器；`loss_token_weighting`、`token_ids`、`message_format`、`message_weight`、`seed`/`shuffle_rng` 控制装配。docstring 说明多图遵循 mm_olmo `MultiImagePreprocessor` + `build_sequence`。

- [src/olmo_core/data/multimodal/message_sequence.py:L96-L119](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/message_sequence.py#L96-L119)：图像侧循环——每张图过 `preprocess_image_molmo2`，`pooled` 里的非 -1 索引整体加 `pooled_offset` 后再累加 `prod(crops.shape[:2])`。这与 packing（4.5）、多图拼接用的是**同一条偏移公式**：池化索引始终指向「全部裁剪摊平后的 patch 轴」。

- [src/olmo_core/data/multimodal/message_sequence.py:L121-L138](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/message_sequence.py#L121-L138)：对话轮归一化——`_is_turn` 判别「扁平 pair」还是「分支列表」；空回答的轮被丢弃；多分支时 `rng.shuffle(order)` 洗牌分支顺序（哪个分支排前面不影响训练语义，但影响拼接布局，用样本 RNG 保持确定性）。

- [src/olmo_core/data/multimodal/message_sequence.py:L27-L58](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/message_sequence.py#L27-L58)：`_multi_image_prefix_ids`——qwen3 布局用 `user_header_ids`（`<|im_start|>user\n`）开头；document 布局要求分词器有 EOS 并用单个 EOS 开头；随后逐图展开 `build_image_token_ids`（多图时每块前加 `Image {i+1}` 文本）。

- [src/olmo_core/data/multimodal/message_sequence.py:L148-L177](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/message_sequence.py#L148-L177)：`_branch_segments` 按布局分派——qwen3：首轮用 `branch_context_ids`（问题 + `<|im_end|>\n<|im_start|>assistant\n`）、后续轮用 `followup_turn_context_ids`，回答用 `tokenizer.encode(a)`；document：首轮 `branch_context_ids`（原样文本）、后续轮 `message_ids(first=False)`（前导空格），回答用 `response_ids`。

- [src/olmo_core/data/multimodal/message_sequence.py:L182-L196](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/message_sequence.py#L182-L196)：调用 `build_branched_sequence`，随后 `MessageWeight.from_string(loss_token_weighting).with_overrides(message_weight)` 把 `message_weight`（标量倍率或完整覆盖）套到 loss_masks 上。注意传了 `branch_scaling_already_applied=True`——分支 \(1/\sqrt{n}\) 缩放已在 builder 内做过，这里只乘标量。

- [src/olmo_core/data/multimodal/message_sequence.py:L197-L212](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/message_sequence.py#L197-L212)：纯文本样本的形状约定——`images` 为 `(0, 729, 588)`、`pooled_patches_idx` 为 `(0, 4)` 全 -1，与 Tulu 等文本源的约定一致（注释：same shape convention as Tulu）；有图样本则把各图的 crops 与 pooled 沿轴拼接。

`MessageWeight` 的组合语义在：

- [src/olmo_core/data/multimodal/message_weight.py:L20-L51](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/message_weight.py#L20-L51)：字符串档位（`none`/`root_subsegments`/`root_subsegments_root_tokens`）先转成 `MessageWeight(root_subsegments=…, root_length=…)`，`with_overrides` 再允许调用方覆盖标量 `weight` 或开关两个布尔位——对标 mm_olmo `DatasetWithArgs.message_weight` 的「档位 + 覆盖」两层设计。
- [src/olmo_core/data/multimodal/message_weight.py:L63-L90](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/message_weight.py#L63-L90)：`apply_message_weight_to_loss_masks`——docstring 说明分支缩放与标量缩放的分工（builder 内做 per-branch，这里做 per-example 标量）。

#### 4.2.4 代码实践

**实践目标**：亲手跑一遍「PIL 图像 + 两轮对话 → 样本 dict」，验证 4.2.2 的形状链。

**操作步骤**：仓库测试提供了一个完全离线的驱动模式——假分词器 + 随机小图（[src/test/data/multimodal/sft_datasets_test.py:L115-L119](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/sft_datasets_test.py#L115-L119) 的 `_tiny_image` 与 [L226-L236](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/sft_datasets_test.py#L226-L236) 的 `_FakeTokenizer`，后者用 CRC32 把每个词编成一个稳定 id）。模仿它写（示例代码）：

```python
import numpy as np
from PIL import Image
from olmo_core.data.multimodal.message_sequence import encode_sft_example

rng = np.random.RandomState(0)
img = Image.fromarray(rng.randint(0, 255, (30, 40, 3), dtype=np.uint8))

class FakeTok:  # 示例代码：最小分词器替身（同 sft_datasets_test._FakeTokenizer）
    eos_token_id = 151643
    def encode(self, text, add_special_tokens=True):
        import zlib
        return [(zlib.crc32(w.encode()) % 10000) + 100 for w in text.split()]
    def apply_chat_template(self, messages, tokenize=False, add_generation_prompt=False):
        return f"<|im_start|>user\n{messages[0]['content']}<|im_end|>\n<|im_start|>assistant\n"

ex = encode_sft_example(FakeTok(), img, [("What is this?", "A cat.")])
for k, v in ex.items():
    print(k, getattr(v, "shape", v))
```

**需要观察的现象**：`images` 形如 `(n_crops, 729, 588)`；`pooled_patches_idx` 形如 `(n_pool, 4)`；序列里 `IM_PATCH_ID`（151938）出现次数 == `pooled_patches_idx` 的行数；`loss_masks` 非零只出现在回答预测位。

**预期结果**：`#<im_patch> == #pooled-features` 不变式成立（这正是 [sft_datasets_test.py:L292-L299](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/sft_datasets_test.py#L292-L299) 端到端测试断言的内容）。具体 n_crops/n_pool 数值取决于 `preprocess_image_molmo2` 对 40×30 小图的裁剪决策，待本地验证。

#### 4.2.5 小练习与答案

**练习 1**：`turns=[("q1","a1"), ("q2","a2")]` 与 `turns=[[("q1","a1"), ("q2","a2")]]` 各产生什么结构？

**答案**：前者是扁平 pair 列表——`_is_turn` 判定每个元素是 `(str, str)` 元组，于是**每对各自成为一条独立分支**（两分支共享前缀、互相隔离、损失各按 \(1/\sqrt{2}\)）。后者是分支的列表——一个内层列表构成**一条多轮分支**：q2 的问题作为上下文排在 a1 之后、能看见 a1，两段回答都计损失，但只有分支末尾学 EOS。语义完全不同：前 = 「两个独立问答」，后 = 「一场连续对话」。

**练习 2**：为什么多图时每张图的 `pooled` 索引要加 `pooled_offset`？偏移量如何累计？

**答案**：所有图的 crops 最终沿 crop 轴拼成一个 `(总 crops, 729, 588)` 数组，连接器按全局 patch 轴 gather；每张图的池化索引最初只在本图内编号，必须加上「前面所有图的 crop×patch 总数」才能指向拼接后的正确位置。代码按 `pooled_offset += prod(crops.shape[:2])` 累计（n_crops × 729）。4.5 的 `pack_examples` 对跨样本拼接做完全相同的事——同一条公式在三个地方复用。

**练习 3**：纯文本样本为什么也要发 `(0, 729, 588)` 的空 `images`，而不是 `images=None`？

**答案**：让所有样本 dict 的键集一致，collator（4.6）可以统一按形状处理；更关键的是 collator 对全文本 batch 也要**总是**发一个 dummy crop 张量，保证视觉塔与连接器在所有 rank 上每步都前向、FSDP 的集合通信保持锁步（4.6.3 详述）。数据侧的 `(0, …)` 约定是这个机制的地基。

### 4.3 两种消息布局：qwen3 与 document

#### 4.3.1 概念说明

同一份对话轮，可以序列化成不同的 token 串。OLMo-core 的多模态数据源用 `message_format` 字段二选一：

- **`"qwen3"`**（默认）：发布版 Molmo2 的 chat 布局。第一轮用户消息以 `<|im_start|>user\n` 开头（**没有前置 BOS**），图像块在用户消息内部，随后是问题、`<|im_end|>\n<|im_start|>assistant\n`。回答按标准 chat 模板编码。它与推理 API 的模板完全一致——训练与部署所见即所得。
- **`"document"`**：s002 多模态 stage-1 的「预训练原生」布局。s002 的 LM 是在 Dolma2 **文档**上预训练的，分词器**没有独立 BOS**、也不认识角色标签；它的 EOS token 就是文档边界。于是样本以一个 EOS 开头标记「新文档」，消息之间没有任何角色标记——沿用 Molmo `message_format=none` 的约定：第一条消息原样、之后每条消息前加**一个前导空格**（这是预训练分词分布里最自然的「继续这一文档」的方式）。

取舍的核心：**训练分布必须与该模型预训练时见过的分布对齐**。对发布版模型，chat 模板就是它的分布；对 s002 续训，纯文档流才是。布局不同还**牵动截断保护范围**（4.4）：qwen3 源只保护 `<im_patch>`（stage-1 既有行为），document 源保护**全部**图像结构 token——与 mm_olmo 的 vendor collator 一致。

#### 4.3.2 核心流程

两种布局对同一输入各产生什么 token 串（示意，`▣` 为图像块展开）：

```text
输入：图像 I、问题 Q、回答 A（单分支）

qwen3:
  prefix  = <|im_start|>user\n  ▣(I)
  context = Q <|im_end|>\n<|im_start|>assistant\n
  response= A

document:
  prefix  = EOS  ▣(I)
  context = Q                       (first=True，原样)
  response= " " + A                 (前导空格, first=False)

多轮（一条分支内的第 2 轮）:
  qwen3:    context = <|im_end|>\n + <|im_start|>user\n Q <|im_end|>\n<|im_start|>assistant\n
  document: context = " " + Q       (消息级分隔就只有一个空格)
```

qwen3 的 assistant 头从哪来？不是手写字符串，而是真的调分词器的 `apply_chat_template(..., add_generation_prompt=True)` 再裁剪——保证与真实模板逐 token 一致。document 的「空格规则」则完全是纯文本操作，不依赖模板。

#### 4.3.3 源码精读

document 布局（全文只有 90 行，值得整读）：

- [src/olmo_core/data/multimodal/document_layout.py:L1-L7](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/document_layout.py#L1-L7)：模块 docstring 点明动机——「s002 was pretrained on Dolma2 documents, not role-tagged conversations. Its tokenizer has no separate BOS token, so the EOS token marks the document boundary」。

- [src/olmo_core/data/multimodal/document_layout.py:L26-L45](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/document_layout.py#L26-L45)：核心就一个函数 `message_ids(tokenizer, text, *, first)`——`first=True` 原样编码，否则 `" " + text`；`response_ids` 与 `branch_context_ids` 都是它的薄包装（回答永远是「第二条消息」，天然带空格）。

```python
def message_ids(tokenizer, text: str, *, first: bool) -> List[int]:
    return tokenizer.encode(text if first else " " + text, add_special_tokens=False)
```

- [src/olmo_core/data/multimodal/document_layout.py:L67-L90](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/document_layout.py#L67-L90)：`image_prefix_ids`——`[EOS] + build_image_token_ids(grid)`，构成共享非损失前缀；`document_prompt_ids`（[L48-L64](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/document_layout.py#L48-L64)）是推理侧对应的 `[EOS] + 图像块 + prompt` 提示串。没有 EOS token 的分词器直接报错。

qwen3 布局：

- [src/olmo_core/data/multimodal/qwen3_layout.py:L29-L49](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/qwen3_layout.py#L29-L49)：`user_turn_ids` 用 `apply_chat_template(add_generation_prompt=True)` 得到完整用户轮 + assistant 头；`user_header_ids` 用「空 content 的模板」截到 `<|im_end|>` 之前，取出纯头部 `<|im_start|>user\n`——不硬编码 token 串，模板变了头也跟着变。

- [src/olmo_core/data/multimodal/qwen3_layout.py:L52-L58](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/qwen3_layout.py#L52-L58)：`user_turn_suffix_ids`——先校验完整用户轮确实以头部开头（模板变更时 fail fast），再剥掉头部得到「问题 + `<|im_end|>\n<|im_start|>assistant\n`」。这就是 4.2 里分支 context 的来源。

- [src/olmo_core/data/multimodal/qwen3_layout.py:L74-L89](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/qwen3_layout.py#L74-L89)：`multi_image_prefix_ids`——头部后逐图加 `Image {i+1}` 文本 + 图像块；`followup_turn_context_ids`（[L98-L108](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/qwen3_layout.py#L98-L108)）给多轮分支的第 2+ 轮补 `<|im_end|>\n`（闭合上一条 assistant 轮，注释引 mm_olmo `preprocessor_utils.py:267`）再接完整用户轮。

布局差异如何**牵动截断保护**——这是两种布局最容易忽略的联动：

- [src/olmo_core/data/multimodal/sft_common.py:L320-L343](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/sft_common.py#L320-L343)：`truncate_for_format` 对 qwen3 只传 `image_token_ids=None`（只保护 `<im_patch>`），对 document 传 `token_ids.image_token_ids`（保护全部结构 token）。docstring 直说这是「stage-1 既有行为 vs vendor collator 行为」的对应。

布局合法值的定义与逐样本随机流的分派：

- [src/olmo_core/data/multimodal/sft_common.py:L52-L53](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/sft_common.py#L52-L53) 与 [L171-L177](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/sft_common.py#L171-L177)：`SftMessageFormat = Literal["qwen3", "document"]` 与校验函数。
- [src/olmo_core/data/multimodal/sft_common.py:L180-L211](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/sft_common.py#L180-L211)：`sft_example_rng`——qwen3 用 mm_olmo 派生流（`example_rng`），document 用自己的 `make_random_state(seed + index, epoch)`（[src/olmo_core/data/multimodal/rng.py:L11-L19](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/rng.py#L11-L19)，`SeedSequence` 的 `spawn_key` 把 epoch 折进流）。

#### 4.3.4 代码实践

**实践目标**：用同一个假分词器跑两种布局，直观对比前缀与分支 context 的 token 差异。

**操作步骤**（示例代码，复用 4.2.4 的 `FakeTok`；document 模式只需 `encode` 与 `eos_token_id`）：

```python
# 示例代码
from olmo_core.data.multimodal.qwen3_layout import user_turn_suffix_ids, user_header_ids
from olmo_core.data.multimodal.document_layout import branch_context_ids, response_ids

tok = FakeTok()
print("qwen3 header :", user_header_ids(tok))
print("qwen3 suffix :", user_turn_suffix_ids(tok, "What is this?"))
print("doc ctx      :", branch_context_ids(tok, "What is this?"))
print("doc resp     :", response_ids(tok, "A cat."))
# 再解码回文本对照（tok 需提供 id_to_token / decode 时可打印 ids 长度）
```

**需要观察的现象**：qwen3 的 suffix 长于 doc ctx（多了 `<|im_end|>\n<|im_start|>assistant\n` 的 token）；doc 的 `response_ids` 比 qwen3 的裸 `encode(a)` 多出前导空格引入的 token。

**预期结果**：与 4.3.2 的示意一致。具体 token 数值依赖假分词器实现，待本地验证。

#### 4.3.5 小练习与答案

**练习 1**：为什么 document 布局的回答前要加空格，而 qwen3 布局不用？

**答案**：document 布局把「问题 + 回答」当作同一篇文档里相邻的两条消息，用 Molmo `message_format=none` 的分隔约定——后续消息前加一个空格；这是纯文本层面的分隔，回答作为第二条消息自然带空格。qwen3 布局里回答之前是 assistant 头 `<|im_start|>assistant\n`，头已经以换行结尾，回答直接接上即可，模板本身承担了分隔职责。

**练习 2**：`user_header_ids` 为什么要用「空 content + add_generation_prompt」再截到 `<|im_end|>`，而不是直接 `encode("<|im_start|>user\n")`？

**答案**：让**真实模板**决定头部的确切 token 化。`<|im_start|>user\n` 在不同分词器里可能切成不同数目/组合的 token（特殊 token 是否合并、`\n` 是否单独成 token）；先跑模板再截断，训练数据与推理模板逐 token 一致，模板升级时不需要改数据代码。这也是 `user_turn_suffix_ids` 先校验 `full[:len(header)] == header` 的原因——模板一旦变样尽早报错，而不是静默产出错误布局。

**练习 3**：一个 stage-1 数据源从 `qwen3` 切到 `document`，除了 token 串本身，还要同步检查什么？

**答案**：至少三件事——① 分词器必须有 EOS（document 前缀以 EOS 开头，没有就 `ValueError`）；② 逐样本随机流换了派生式（`sft_example_rng` 分派），断点续训的对齐语义随之变化；③ 截断保护范围变大（`truncate_for_format` 从只保护 `<im_patch>` 变为保护全部 `image_token_ids`），原本「恰好不裁到 `<im_patch>` 但裁到 `<im_col>`/`<im_end>`」的边界样本现在会直接报错而不是静默通过。

### 4.4 加权截断与健壮读取：truncate_example

#### 4.4.1 概念说明

样本装配完可能超过训练的 `max_sequence_length`，需要右截断。但多模态样本的**前部是图像块**——截掉任何一个图像结构 token，序列里的 `<im_patch>` 数与 `pooled_patches_idx` 行数就不再相等，连接器 gather 时直接越界/错位。所以截断的第一铁律：**被丢弃的后缀里不允许出现受保护的图像 token**；第二铁律：**保留的前缀里必须还有 loss token**（全截掉监督信号，这个样本对训练毫无意义，不如报错让人发现配置问题）。第三件事是分支权重的**重算**：若截断恰好把最后一条分支的回答整段裁掉（只留下它的「问题」），样本语义变成「有前缀没答案」——正确做法是把截断线回退到该分支起点、把它整个丢掉，然后按新的分支数重算 \(1/\sqrt{n}\) 权重。

`sft_common.py` 同时收纳了几件让 `__getitem__` **绝不抛异常**的健壮性设施：一行坏数据（图打不开、文本解析为空）若直接从 `__getitem__` 抛出，会杀死 DataLoader worker，而分布式训练里其它 rank 的集合通信会一直等到 NCCL watchdog 超时中止——`get_example_with_skip` 用确定性的「向后跳行」避免这一点。

#### 4.4.2 核心流程

`truncate_example(seq, max_len, *, image_patch_token_id, image_token_ids, recompute_root_subsegments)`：

```text
0. len(input_ids) <= max_len → 原样返回
1. recompute_root_subsegments 且有 subsegment_ids：
   a. 统计原分支数 n_orig（subsegment_ids 里 ≠ 10000 的不同 id）
   b. 依分支 id 升序检查每个分支：
      - 分支整体在截断线之后 → 正常丢弃，continue
      - 分支起点在截断线前，但保留部分没有任何 loss token
        → 截断线回退到该分支起点，break（整条分支连同其后内容一起丢）
2. 被丢弃后缀 input_ids[max_len:] 中含保护 token
   → ValueError（提示 max_sequence_length 太小）
3. 保留前缀 input_ids[:max_len] 没有任何 loss token → ValueError
4. 截断所有与 input_ids 等长的一维字段（labels/loss_masks/position_ids/…），
   其他字段（images/pooled_patches_idx）不动
5. n_orig > 1 且幸存分支数 0 < n_surv < n_orig
   → loss_masks × √(n_orig / n_surv)
```

第 5 步的数学：builder 给每个监督 token 的权重是 \(1/\sqrt{n_{\text{orig}}}\)；丢掉部分分支后，「等价于抽一条标注」要求权重变成 \(1/\sqrt{n_{\text{surv}}}\)。两者之比恰为

\[ \frac{1}{\sqrt{n_{\text{surv}}}} = \frac{1}{\sqrt{n_{\text{orig}}}} \times \sqrt{\frac{n_{\text{orig}}}{n_{\text{surv}}}} \]

注意这个重算**只在开启 root 加权时**进行——数据集调用方传的是 `recompute_root_subsegments=loss_token_weighting != "none"`（见 [src/olmo_core/data/multimodal/pixmo_cap.py:L525-L528](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/pixmo_cap.py#L525-L528) 与 [src/olmo_core/data/multimodal/pixmo_points.py:L409-L413](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/pixmo_points.py#L409-L413)）：权重档位为 `none` 的样本权重本来就是 1，无分支缩放可重算。

#### 4.4.3 源码精读

- [src/olmo_core/data/multimodal/sft_common.py:L346-L367](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/sft_common.py#L346-L367)：`truncate_example` 签名与 docstring——`image_patch_token_id` 默认 `IM_PATCH_ID`；`image_token_ids` 给定时「truncation rejects any image structure in the discarded suffix, matching the vendor collator」；`recompute_root_subsegments` 控制尾部分支回退。

- [src/olmo_core/data/multimodal/sft_common.py:L370-L388](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/sft_common.py#L370-L388)：分支回退逻辑——注释引 mm_olmo：「Vendor preprocessing stops before a branch whose first supervised token would fall outside the context」，避免「保留了一条分支的问题却丢了它的答案」：

```python
for branch_id in original_branch_ids:
    branch_positions = np.flatnonzero(subsegment_ids == branch_id)
    if branch_positions.size == 0 or branch_positions[0] >= max_len:
        continue
    retained_positions = branch_positions[branch_positions < max_len]
    if not np.any(seq["loss_masks"][retained_positions] > 0):
        max_len = min(max_len, int(branch_positions[0]))
        break
```

- [src/olmo_core/data/multimodal/sft_common.py:L389-L401](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/sft_common.py#L389-L401)：两道断言与字段截断——`protected_ids = image_token_ids or (image_patch_token_id,)`；丢弃后缀命中保护集直接 `ValueError`（报错信息点名 `<im_patch>` 与 image-structural）；随后按「一维且与 input_ids 等长」的规则截断每个 per-token 字段、放过 `images` 等其他键。

- [src/olmo_core/data/multimodal/sft_common.py:L402-L411](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/sft_common.py#L402-L411)：幸存分支重缩放——`out["loss_masks"] * np.sqrt(original_branch_count / len(surviving_branch_ids))`。

- [src/olmo_core/data/multimodal/sft_common.py:L414-L459](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/sft_common.py#L414-L459)：`get_example_with_skip`——最多 `MAX_ROW_SKIP = 32`（[L75-L76](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/sft_common.py#L75-L76)）次依次尝试 `(index+step) % size` 的后续行；docstring 解释了为什么不能让异常冒出来（「kills the data worker and, under distributed packing, hangs the other ranks' collectives into a NCCL watchdog abort」）；每个数据集实例前 5 次失败记 warning（坏源可见但不刷屏）；32 连败才 `RuntimeError`。

- [src/olmo_core/data/multimodal/sft_common.py:L119-L162](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/sft_common.py#L119-L162)：`EpochSeededExamples`——凡是 `__getitem__` 里**做抽样**的数据源（抽一条 transcript、抽一种指向风格）必须让随机流随 epoch 轮转，否则每个 epoch 重抽同一批、剩余池永远训练不到；`set_epoch` 由 loader 的 `reshuffle` 调用，epoch 随 loader 状态一起保存/恢复。

测试锚点（三条防线各有回归）：

- [src/test/data/multimodal/sft_datasets_test.py:L122-L133](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/sft_datasets_test.py#L122-L133)：正常截断——文本字段截到 max_len，`images` 原样不动；已够短时 no-op。
- [src/test/data/multimodal/sft_datasets_test.py:L136-L146](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/sft_datasets_test.py#L136-L146)：拒绝切断 `<im_patch>`（报错文案含 `im_patch`）；换用 `Molmo2TokenIds().im_end_id` 且传全量 `image_token_ids` 时按 `image-structural` 拒绝。
- [src/test/data/multimodal/multimodal_data_test.py:L841-L852](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/multimodal_data_test.py#L841-L852)：参数化验证「只有开启加权才重算」——`none` 档截断后权重仍 1.0；`root_subsegments` 档丢一条分支后权重变为 \(1.0 \times \sqrt{2/1} = \sqrt{2}\)。

#### 4.4.4 代码实践

**实践目标**：亲手触发截断的两道防线与一次分支权重重算。

**操作步骤**（示例代码，输入形状照搬 [_two_branch_example](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/multimodal_data_test.py#L823-L836)）：

```python
# 示例代码
import numpy as np
from olmo_core.nn.vision.molmo2_tokens import IM_PATCH_ID
from olmo_core.data.multimodal.sft_common import truncate_example

seq = {   # 2 个图像 token + 两条分支（子段 0/1）各 4 个监督 token
    "input_ids":      np.array([IM_PATCH_ID]*2 + [5]*8, dtype=np.int64),
    "labels":         np.full(10, 7, dtype=np.int64),
    "loss_masks":     np.array([0.,0.] + [1.]*8, dtype=np.float32),
    "position_ids":   np.arange(10, dtype=np.int64),
    "token_type_ids": np.array([1,1] + [0]*8, dtype=np.int64),
    "subsegment_ids": np.array([10000,10000] + [0]*4 + [1]*4, dtype=np.int64),
}

# ① 防线 1：截断线切进图像块 → ValueError
try:
    truncate_example(seq, 1)
    print("没有报错——不应发生")
except ValueError as e:
    print("防线 1 触发:", e)

# ② 正常截断 + 分支重算：max_len=6 丢掉分支 1，分支 0 权重 1→√2
out = truncate_example(seq, 2 + 4, recompute_root_subsegments=True)
print("长度:", len(out["input_ids"]),
      "权重:", out["loss_masks"][out["loss_masks"] > 0])
```

**需要观察的现象**：① 抛 `ValueError`，报错文案含 `<im_patch>`；② 长度 6，4 个非零权重全为 \(1.414\ldots\)（\(\sqrt{2}\)）。

**预期结果**：与 [multimodal_data_test.py:L841-L852](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/multimodal_data_test.py#L841-L852) 与 [sft_datasets_test.py:L136-L146](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/sft_datasets_test.py#L136-L146) 的断言一致。具体打印值待本地验证。

#### 4.4.5 小练习与答案

**练习 1**：`recompute_root_subsegments=False` 时把 `max_len` 设在两条分支中间，输出会有什么问题？为什么调用方选择「默认不重算」而是按权重档位显式传参？

**答案**：分支 1 的问题部分被保留、回答被全部裁掉——样本带着一段「无监督尾巴」训练，且分支 0 的权重还是 \(1/\sqrt{2}\) 而非正确的 1。调用方按 `loss_token_weighting != "none"` 传参是因为：`none` 档的权重本来就是 1、没有 \(1/\sqrt{n}\) 可重算，此时重算分支表反而是多余行为；开启 root 加权的样本必须重算才能维持「等价于抽一条标注」的期望语义。

**练习 2**：`truncate_example` 检查「丢弃后缀含保护 token」用 `np.isin(seq["input_ids"][max_len:], protected_ids)`。为什么不检查「保留前缀」而只检查后缀？

**答案**：图像块永远在**前缀**（`_multi_image_prefix_ids` 把展开的图像 token 放在序列最前面），右截断只动尾部——尾部本应只有回答文本。所以「尾部出现图像 token」这一事件本身就说明 `max_sequence_length` 小到连图像块都装不下；而前缀只要样本装配正确必然含完整图像块，无需重复校验。

**练习 3**：`get_example_with_skip` 为什么用 `(index + step) % size` 顺序向后跳，而不是 `rng` 随机挑一行？

**答案**：跳行必须**跨 rank、跨断点续训完全一致**。分布式下各 rank 独立执行 `__getitem__`，随机挑行会让不同 rank 对同一 index 拿到不同替代样本；顺序跳行是 index 的纯函数，只依赖数据集内容——只要数据集内容一致（loader 用指纹校验保证这一点），替换结果处处相同，集合通信不会因为样本不一致而失配。

### 4.5 跨样本装箱：pack_examples 与 iter_packs

#### 4.5.1 概念说明

stage-1 的 caption/pointing 样本实际长度约 1.1k–1.5k token，而训练序列长度是 4096——逐样本 padding 会浪费约 65% 的算力在 pad token 上。packing 把多个**完整**样本拼进一个序列，回收这部分算力。文本侧（u4-l2）靠「文档边界」解决样本隔离，多模态侧因为要保护 `#<im_patch> == #pooled-features` 不变式，采用另一套三向量方案：

1. **`example_ids`**：逐 token 标记「属于打包里第几个样本」，模型把它 AND 进注意力 keep-mask——token 永不跨样本注意；
2. **`position_ids` 原样保留**：每个样本仍从自己的 0 开始（分支重叠也保留），RoPE 对打包完全无感；
3. **`subsegment_ids` 直接拼接**：无分支样本填常数 0（在样本内不构成限制），原有的 `subseg[q] <= subseg[k]` 规则被 example-id 相等**门控**后仅在样本内生效。

样本**从不被切开**，所以不变式逐样本（从而逐 pack）成立。图像侧则把所有样本的 crops 沿 crop 轴拼接、每个样本的 `pooled_patches_idx` 加上运行中的 crop-patch 偏移——又是 4.2 里那条偏移公式。

装箱策略有两代：**next-fit**（顺序贪心，确定性，保证行为向后兼容）与**缓冲 2D 背包**（mm_olmo 的 dynamic packer 移植：在 buffer 里的候选样本中选「有用 token 数 + 图像裁剪加权价值」最大且同时满足 token 容量与 crop 容量的子集）。

#### 4.5.2 核心流程

`pack_examples`（把已选好的一组样本拼成一个 pack）：

```text
1. 五个 token 字段沿 token 轴 concat
2. subsegment_ids：有分支的样本用自己的；无分支样本填全 0
   （值无需全局唯一——example-id 相等已把跨样本注意力挡住）
3. example_ids：每样本一段常数 0,1,2,…
4. 任一样本带 _source_name → pack_source_names 记录来源名列表
5. 图像：crops 沿 crop 轴 concat；每个样本的 pooled 行加
   crop_offset × 729（运行中的 crop-patch 数）
6. defer_image_copy=True 且全部为 float32 图像时，
   保留 _PackedImageParts（引用原数组，由 collator 直接拷进最终 batch）
```

`iter_packs`（决定**哪些**样本进同一个 pack）的两条路线：

```text
buffer_size=0（next-fit，默认）：
  顺序累积；触发 flush 的三个条件任一满足：
  a. token 超长；b. crop 超预算；c. 「有图样本 ↔ 纯文本样本」切换
  —— c 保证一个 pack 内要么全有图、要么全文本
  单样本本身超长 → 单独成 pack（collator 尾部截断，前部图像块保住）

buffer_size>0（2D 背包，需给 max_crops_per_pack）：
  样本入 buffer；buffer 满时解一次背包：
    - token 值按粒度 seq_len//512 向上取整（保守，不会选出真实超长的组合）
    - 目标函数 = Σ token 数 + image_weight × Σ crop 数
      （stage-1 用 image_weight=1，stage-2 用 30）
    - select_subset_2d_knapsack 解「Σt ≤ max_t 且 Σi ≤ max_i 下最大化目标」
  选中者按 buffer 顺序成 pack、移出；结尾 flush 清空 buffer
  —— 背包选出的 pack 保证不超长，因此可以放心混合文本与图像样本
```

2D 背包的 DP：把「量化后的 token 数」与「crop 数」当两个资源维度，逐项决定放/不放，状态转移为

\[ dp[i][t][c] = \max\big(dp[i-1][t][c],\; dp[i-1][t-t_i][c-c_i] + v_i\big) \]

`select_subset_2d_knapsack` 是它的向量化实现（对可放区域整块 `np.maximum`），最后回溯读出选中项。

#### 4.5.3 源码精读

- [src/olmo_core/data/multimodal/packing.py:L1-L25](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/packing.py#L1-L25)：模块 docstring——开篇给出装箱动机（「~65% of every sequence is padding, i.e. wasted compute」），随后列跨样本隔离的四条机制与「Examples are never split, so the `#<im_patch> == #pooled-features` invariant is preserved」的承诺。

- [src/olmo_core/data/multimodal/packing.py:L163-L205](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/packing.py#L163-L205)：`pack_examples` 主体——token 字段拼接、subsegment 拼接（无分支填 0）、`example_ids` 生成、`pack_source_names`：

```python
out["subsegment_ids"] = np.concatenate(subseg_parts, axis=0)
out["example_ids"] = np.concatenate(
    [np.full(len(ex["input_ids"]), i, dtype=np.int64) for i, ex in enumerate(examples)],
    axis=0,
)
```

- [src/olmo_core/data/multimodal/packing.py:L210-L249](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/packing.py#L210-L249)：图像拼接与偏移——`pp[valid] = pp[valid] + crop_offset * n_patches`，`n_patches = 729`；`defer_image_copy` 分支把 float32 图像保留为 `_PackedImageParts` 元组供 collator 免中间拷贝。

- [src/olmo_core/data/multimodal/packing.py:L324-L349](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/packing.py#L324-L349)：next-fit 主循环——flush 条件里最值得注意的是**模态切换**也触发换 pack，注释给出理由：

```python
# Do not mix text-only NLP (e.g. Tulu4) with image-bearing examples in one pack:
# head-truncating a cross-modal pack can orphan <im_patch> tokens from their
# pooled rows (mm_olmo uses separate packing constraints when NLP is enabled).
```

- [src/olmo_core/data/multimodal/packing.py:L106-L138](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/packing.py#L106-L138)：`_select_buffered_pack_indices`——量化粒度 `seq_len // 512`、目标函数「useful text tokens plus weighted image crops. Stage 1 uses image_weight=1 while Stage 2 uses 30」。

- [src/olmo_core/data/multimodal/packing.py:L357-L403](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/packing.py#L357-L403)：`select_subset_2d_knapsack`——mm_olmo 的逐字移植：DP 表 `(M+1, max_t+1, max_i+1)`，逐项 `np.maximum` 更新，回溯选中的索引（降序返回）。

- [src/olmo_core/data/multimodal/packing.py:L434-L475](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/packing.py#L434-L475)：`DynamicPacker`——以「两个 `PackingConstraint`（任意 example-dict 键上的容量）」为参数的通用缓冲装箱器；docstring 记录了与 mm_olmo 的一处**有意偏离**：单个就超容量的样本直接单独成 pack（mm_olmo 会把它永远留在 buffer 里饿死）。

- [src/olmo_core/data/multimodal/packing.py:L538-L575](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/packing.py#L538-L575)：`iter_dynamic_packs`——mm_olmo stage-2 的 SFT 奇偶一致封装：`buffer_size=48`、`image_weight=30`、量化 `(seq_len//512, 1)`，docstring 引用其 `PackingConfig(buffer_size=48, image_weight=30, shortcut_max_len_images=False)`。

测试锚点：

- [src/test/data/multimodal/multimodal_data_test.py:L283-L292](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/multimodal_data_test.py#L283-L292)：next-fit 不混模态——图像/文本/图像三个输入产出 3 个 pack。
- [src/test/data/multimodal/multimodal_data_test.py:L293-L311](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/multimodal_data_test.py#L293-L311)：缓冲背包提高填充率且 flush 干净——4 个样本装出两个恰好 10 token 的 pack，token 无损。
- [src/test/data/multimodal/multimodal_data_test.py:L334-L363](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/multimodal_data_test.py#L334-L363)：`pack_examples` 的拼接与偏移（含 pooled 索引平移断言）。

#### 4.5.4 代码实践

**实践目标**：对比 next-fit 与缓冲背包的填充行为，验证模态隔离。

**操作步骤**（示例代码，输入照搬 [_img_example / _text_example](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/multimodal_data_test.py#L237-L257) 的构造）：

```python
# 示例代码
import numpy as np
from olmo_core.data.multimodal.packing import iter_packs

def text_ex(n, tag):
    return dict(input_ids=np.full(n, tag, dtype=np.int64),
                labels=np.full(n, tag, dtype=np.int64),
                loss_masks=np.ones(n, dtype=np.float32),
                position_ids=np.arange(n, dtype=np.int64),
                token_type_ids=np.zeros(n, dtype=np.int64),
                images=np.zeros((0, 729, 588), dtype=np.float32),
                pooled_patches_idx=np.full((0, 4), -1, dtype=np.int64))

def img_ex(n, tag):                       # 1 个 crop 的有图样本（各字段等长，同 _img_example）
    L = n + 1                              # 1 个图像 token + n 个文本 token
    return dict(input_ids=np.array([1] + [tag] * n, dtype=np.int64),
                labels=np.full(L, tag, dtype=np.int64),
                loss_masks=np.ones(L, dtype=np.float32),
                position_ids=np.arange(L, dtype=np.int64),
                token_type_ids=np.array([1] + [0] * n, dtype=np.int64),
                images=np.zeros((1, 729, 588), dtype=np.float32),
                pooled_patches_idx=np.arange(4).reshape(1, 4).astype(np.int64))

# next-fit：文本与图像不混包
packs = list(iter_packs([img_ex(2, 5), text_ex(3, 7), img_ex(2, 9)], seq_len=32))
print("pack 数:", len(packs), "各 pack crop 数:", [p["images"].shape[0] for p in packs])

# 缓冲背包：同样输入允许混包、追求填满
packs2 = list(iter_packs([text_ex(6, i) for i in range(4)], seq_len=10,
                         max_crops_per_pack=1, buffer_size=4))
print("背包 pack 长度:", [len(p["input_ids"]) for p in packs2])
```

**需要观察的现象**：next-fit 产出 3 个 pack（1 crop / 0 crop / 1 crop），文本样本独占一个 pack；缓冲背包把 4 个长度 6,6,4,4 的样本装成两个恰好 10 token 的 pack。

**预期结果**：与 [multimodal_data_test.py:L283-L311](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/multimodal_data_test.py#L283-L311) 的断言一致。具体打印值待本地验证。

#### 4.5.5 小练习与答案

**练习 1**：为什么 next-fit 禁止「文本 + 图像」混包，而缓冲背包允许？

**答案**：next-fit 产出的 pack 可能超过 seq_len（下一节 collator 会尾部截断）。若混包，尾部截断发生在图像样本段内时会把 `<im_patch>` 从它的 pooled 行上「孤立」掉（pooled 行还在，占位 token 没了），破坏不变式。缓冲背包解出的 pack **保证**不超长（量化时向上取整 + floor 除保守化），永不触发 collator 截断，因此可以放心混包、还能让文本样本填补图像样本留下的空隙。

**练习 2**：打包后每个样本的 `position_ids` 保留了自己的 0 起点，两个样本的 RoPE 位置区间完全重叠。这为什么不是 bug？

**答案**：注意力已经按 `example_ids` 相等做了门控——不同样本的 token 互相看不见，位置重叠的两组 token 从不交互；对每个样本自己而言，它的位置区间与未打包时完全一致。这正是「packing is invisible to RoPE」的设计（docstring原话），也意味着打包不改变任何单个样本内的相对位置关系。

**练习 3**：stage-1 用 `image_weight=1`、stage-2 用 `image_weight=30`，这个差异表达什么意图？

**答案**：背包的目标函数是「文本 token 数 + image_weight × crop 数」。stage-1（caption 预训练）文本多、图像密度高，裁剪的边际价值与 token 相当；stage-2（SFT）每个图像裁剪承载的监督信号密度高、且必须保证每批里有足量图像参与训练，把 crop 的目标权重拉到 30 让求解器**优先**把带图样本装进 pack，宁可少塞文本也要塞满图像预算——用目标函数编码「这一阶段什么才是有用算力」。

### 4.6 拼装成 batch：MultimodalCollator

#### 4.6.1 概念说明

pack（或单个样本）仍是变长的、未 padding 的 dict 列表；`MultimodalCollator` 把它们变成 `MultimodalLM.forward` 可直接消费的稠密 torch batch：token 字段右填充到批内最大长度（或配置的固定长度）、图像沿 crop 轴填充、池化索引用 -1 填充（连接器把 -1 当 padding 跳过）。它还处理三件「看似小事、实际是分布式正确性」的事：

1. **定长截断守卫**：`pad_sequence_length` 固定时超长样本要被截断——截断线若切到 `<im_patch>` 直接拒绝（理由与 4.4 相同，且这里查的是 collator 自己的 `image_patch_token_id`，支持非发布版 token 表）；
2. **dummy crop**：全文本 batch 也**总是**发一个 1-crop 的零图像张量——让视觉塔与连接器在每个 rank 每步都前向、FSDP 的 all-gather/reduce-scatter 保持锁步；某个 rank 整个 microbatch 都是文本时，若跳过视觉前向，它的集合通信就缺席，NCCL 会死锁；
3. **`router_token_mask`**：MoE 路由需要显式知道哪些槽是真实 token——pad 槽不能消耗 routed-expert 容量、不能参与 router 损失。

#### 4.6.2 核心流程

```text
1. max_len = 批内最长；若 pad_sequence_length 给定 → max_len 固定，
   且逐样本检查 input_ids[max_len:] 中是否含 image_patch_token_id
   → 含则 ValueError（"would truncate <im_patch> tokens"）
2. 五个 token 字段右填充：input_ids←pad_token_id、labels←-100、
   loss_masks←0.0、position_ids←0、token_type_ids←0
3. batch_metadata=True 时额外发：
   - router_token_mask：真实保留 token 为 True、pad 为 False
   - image_crop_counts / pooled_token_counts：每行诊断元数据
     （train module 记录后即从模型 kwargs 移除，不进 forward 签名）
4. images：(B, max_crops, 729, 588) 零填充；
   crops = max(max_crops, 1) —— 全文本 batch 也占一个 dummy crop；
   pooled：(B, max_pool, 4) 以 -1 填充
   （_PackedImageParts 的 pack 免中间拷贝直写最终分配）
5. 任一样本带 subsegment_ids / example_ids → 整 batch 发对应字段，
   缺失的样本补常数（subseg←0；example_ids←-1 哨兵：pad 与任何真实样本隔离）
6. 任一样本带 pack_source_names → 附上来源名列表
```

#### 4.6.3 源码精读

- [src/olmo_core/data/multimodal/collator.py:L24-L54](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/collator.py#L24-L54)：`MultimodalCollatorConfig`——`pad_token_id` 必填（通常用 EOS）；`pad_sequence_length`「给每个 batch 一个恒定 token 数（token 计数的 Trainer batching 需要）」；`batch_metadata` 控制 router 掩码与计数元数据；`image_patch_token_id` 默认 `IM_PATCH_ID`，「Set it from the tokenizer's `Molmo2TokenIds` when it is not the released one」。

- [src/olmo_core/data/multimodal/collator.py:L97-L108](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/collator.py#L97-L108)：定长守卫——注释给出因果链：「cutting an <im_patch> token would leave more pooled features than image tokens, which the model rejects, so refuse early」：

```python
if self.pad_sequence_length is not None:
    max_len = self.pad_sequence_length
    for ex in examples:
        if np.any(ex["input_ids"][max_len:] == self.image_patch_token_id):
            raise ValueError(
                f"pad_sequence_length={max_len} would truncate <im_patch> tokens "
                "(the image block must fit entirely within the sequence)"
            )
```

- [src/olmo_core/data/multimodal/collator.py:L132-L150](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/collator.py#L132-L150)：`batch_metadata` 的三件输出——注释说明 `router_token_mask` 的动机（「padded tensor slots do not consume routed-expert capacity or contribute to router losses」）与两个计数「Diagnostic-only metadata … cannot change the forward signature」。

- [src/olmo_core/data/multimodal/collator.py:L152-L179](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/collator.py#L152-L179)：dummy crop 机制——注释值得整段读：全文本 batch 也发一个零 crop、pooled 全 -1，保证「vision + connector forward running on every rank every step, so their FSDP all-gather / reduce-scatter collectives stay in lockstep … (a mismatch there deadlocks NCCL)」；`MultimodalLM.forward` 会为这些 dummy crop 加一个 0 权重的 tie，让连接器也参与反向。

- [src/olmo_core/data/multimodal/collator.py:L183-L201](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/collator.py#L183-L201)：`subsegment_ids`（缺失样本补 0）与 `example_ids`（**pad 位置与缺失样本都补 -1 哨兵**——pad 与任何真实 example id 都不相等，注意力上彻底隔离）的按需发射。

测试锚点：

- [src/test/data/multimodal/multimodal_data_test.py:L854-L867](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/multimodal_data_test.py#L854-L867)：collator 拒绝 `pad_sequence_length=1` 切到 `<im_patch>`；`pad_sequence_length=6` 只切尾部文本则正常。
- [src/test/data/multimodal/multimodal_data_test.py:L869-L893](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/multimodal_data_test.py#L869-L893)：守卫必须查**配置里**的 `image_patch_token_id` 而非写死的发布版常量——自定义 token id 时，默认 collator 会放行、配置过的 collator 拒绝。
- [src/test/data/multimodal/multimodal_data_test.py:L262-L275](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/multimodal_data_test.py#L262-L275)：`router_token_mask` 只标真实保留 token（被截断的尾部也标 False）。

#### 4.6.4 代码实践

**实践目标**：验证 collator 的定长守卫与 `router_token_mask` 行为。

**操作步骤**（示例代码，样本用 4.4.4 的 `seq` 加上图像字段）：

```python
# 示例代码
import numpy as np
from olmo_core.data.multimodal.collator import MultimodalCollator, MultimodalCollatorConfig

ex = {   # 2 个 <im_patch> 在最前，后面 8 个文本 token
    "input_ids":      np.array([151938]*2 + [5]*8, dtype=np.int64),
    "labels":         np.full(10, 7, dtype=np.int64),
    "loss_masks":     np.array([0.,0.] + [1.]*8, dtype=np.float32),
    "position_ids":   np.arange(10, dtype=np.int64),
    "token_type_ids": np.array([1,1] + [0]*8, dtype=np.int64),
    "images":         np.zeros((1, 4, 8), dtype=np.float32),
    "pooled_patches_idx": np.zeros((1, 4), dtype=np.int64),
}
try:
    MultimodalCollator(pad_token_id=0, pad_sequence_length=1)([ex])
except ValueError as e:
    print("守卫触发:", e)

batch = MultimodalCollatorConfig(pad_token_id=0, pad_sequence_length=8,
                                 batch_metadata=True).build()([ex])
print(batch["input_ids"].shape, batch["images"].shape,
      batch["router_token_mask"].tolist())
```

**需要观察的现象**：`pad_sequence_length=1` 抛 `ValueError`（文案含 `<im_patch>`）；定长 8 的 batch 中 `input_ids` 形状 `(1, 8)`、`router_token_mask` 为 `[True×8]`（该样本 10 token 被截到 8，保留的 8 个全是真实 token）。

**预期结果**：与 [multimodal_data_test.py:L854-L875](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/multimodal_data_test.py#L854-L875) 的断言一致。若把 `batch_metadata` 关掉，batch 里就没有 `router_token_mask` 键。具体打印值待本地验证。

#### 4.6.5 小练习与答案

**练习 1**：全文本 batch 的 dummy crop 是 `(B, 1, 729, 588)` 的全零张量。它会被视觉塔编码出一组「假特征」——为什么不会污染训练？

**答案**：这些假 crop 的 pooled 索引全是 -1，连接器对 -1 行**不向序列注入任何特征**（注释：text-only rows are entirely -1 → contribute no spliced features）；同时 `MultimodalLM.forward` 给连接器输出加一个 0 权重的 tie，使其参与反向但梯度为 0。dummy 的唯一作用是让前向/反向的**形状与集合通信**发生，而不是贡献监督信号。

**练习 2**：`example_ids` 的 pad 值为什么用 -1 而不是 0？

**答案**：0 是合法的 example id（pack 里第一个样本）。若 pad 也用 0，pack[0] 的尾部 pad 位置会被视为「属于样本 0」，注意力上门控 `example[q] == example[k]` 无法把它们与真实 token 区分——样本 0 的 token 会注意到自己的 pad。 -1 不与任何真实 id 相等，pad 与所有真实样本（包括样本 0）在注意力上彻底隔离。对比 `subsegment_ids` 的 pad 用 0 就够了，因为子段规则只在「example id 相等」的门控内生效。

**练习 3**：`batch_metadata=True` 时 `image_crop_counts` 是「诊断用」的，为什么训练模块要在 forward 前把它从 kwargs 里拿掉，而不是让模型忽略它？

**答案**：模型的 `forward` 签名是固定契约——多出来的 kwargs 会进入 `**kwargs`、可能与真实前向参数冲突或改变可序列化性。数据侧加「随行元数据」的正确做法是：collator 发出 → train module 读完即从模型 kwargs 移除（注释：so they cannot change the forward signature）——这样 batch 字段对模型不可见，batch 的形状契约不被破坏。这也是 `MultimodalOLMoDDPTrainModule`（u11-l1）记录 crop 统计的方式。

## 5. 综合实践

把整条管线串起来：为一个假设的「图像 + 问答」数据源写接入骨架，装箱成 batch，并触发两道防线。这个实践覆盖本讲全部六个最小模块。

### 5.1 实践目标

1. 仿写一个符合仓库惯例的数据集模块（Config + `__getitem__` → `encode_sft_example` → `truncate_for_format`，epoch 感知 + 坏行跳过）。
2. 用 packing + collator 组装出一个真实 batch，检查形状与不变式。
3. 构造超长样本，验证 `truncate_example` 与 collator 都拒绝切断图像结构 token。

### 5.2 操作步骤

把下面的脚本存为 `my_mm_skeleton.py`（示例代码；分词器与图像的替身沿用仓库测试的离线模式，CPU 即可运行、无需网络与真实数据）：

```python
# 示例代码：多模态数据源接入骨架
import zlib
from dataclasses import dataclass
from typing import Dict, List, Optional, Tuple

import numpy as np
from PIL import Image

from olmo_core.config import Config
from olmo_core.nn.vision.molmo2_tokens import Molmo2TokenIds
from olmo_core.data.multimodal.message_sequence import encode_sft_example
from olmo_core.data.multimodal.packing import iter_packs
from olmo_core.data.multimodal.sft_common import (
    EpochSeededExamples, SftMessageFormat, truncate_for_format,
)
from olmo_core.data.multimodal.collator import MultimodalCollatorConfig


class FakeTok:                      # 同 sft_datasets_test._FakeTokenizer
    eos_token_id = 151643
    bos_token_id = None
    def encode(self, text, add_special_tokens=True):
        return [(zlib.crc32(w.encode()) % 10000) + 100 for w in text.split()]
    def apply_chat_template(self, messages, tokenize=False, add_generation_prompt=False):
        return f"<|im_start|>user\n{messages[0]['content']}<|im_end|>\n<|im_start|>assistant\n"


def tiny_image(seed=0):             # 同 sft_datasets_test._tiny_image
    rng = np.random.RandomState(seed)
    return Image.fromarray(rng.randint(0, 255, (30, 40, 3), dtype=np.uint8))


@dataclass
class MyImageTextDatasetConfig(Config):
    seed: int = 0
    max_crops: int = 2
    loss_token_weighting: str = "root_subsegments_root_tokens"
    message_format: SftMessageFormat = "qwen3"
    max_sequence_length: Optional[int] = 2048

    def build(self, tokenizer) -> "MyImageTextDataset":
        return MyImageTextDataset(self, tokenizer)


class MyImageTextDataset(EpochSeededExamples):
    """仿 pixmo_ama / academic_dataset 的标准骨架。"""

    def __init__(self, config: MyImageTextDatasetConfig, tokenizer):
        self.config = config
        self.tokenizer = tokenizer
        self._warned = 0
        # 假数据：真实模块里这里是 load_hf_dataset(...) 的结果
        self._rows: List[Tuple[str, str]] = [
            ("What is in this image?", "A small cat on a sofa."),
            ("Count the objects.", "There are three cups."),
        ]

    def __len__(self) -> int:
        return len(self._rows)

    def __getitem__(self, index: int) -> Dict:
        return self.get(index, self.resolve_epoch())   # get_example_with_skip 内建

    def _build(self, index: int, epoch: int = 0) -> Dict:
        rng = self.epoch_rng(index, epoch)              # epoch 感知的逐样本随机流
        q, a = self._rows[index]
        seq = encode_sft_example(
            self.tokenizer, tiny_image(index), [(q, a)],
            max_crops=self.config.max_crops,
            loss_token_weighting=self.config.loss_token_weighting,
            message_format=self.config.message_format,
            shuffle_rng=rng,
        )
        return truncate_for_format(                     # 截断保护按布局分派
            seq, self.config.max_sequence_length,
            Molmo2TokenIds(), self.config.message_format,
        )


if __name__ == "__main__":
    tok = FakeTok()
    ds = MyImageTextDatasetConfig().build(tok)

    # ① 形状链与不变式
    ex = ds[0]
    print("keys:", sorted(ex.keys()))
    print("images", ex["images"].shape, "pooled", ex["pooled_patches_idx"].shape)
    n_patch = int((ex["input_ids"] == Molmo2TokenIds().im_patch_id).sum())
    print(f"#im_patch={n_patch}  #pooled_rows={ex['pooled_patches_idx'].shape[0]}")

    # ② 打包 + 拼装
    examples = [ds[i] for i in range(len(ds))]
    packs = list(iter_packs(examples, seq_len=256))
    collator = MultimodalCollatorConfig(pad_token_id=tok.eos_token_id).build()
    batch = collator(packs)
    print("batch:", batch["input_ids"].shape, batch["images"].shape,
          batch["pooled_patches_idx"].shape)
    print("example_ids (第一个 pack):", batch["example_ids"].tolist()
          if "example_ids" in batch else "（未打包时无此键）")

    # ③ 两道防线：超长样本 + 过小的 max_sequence_length
    from olmo_core.nn.vision.molmo2_tokens import IM_PATCH_ID
    from olmo_core.data.multimodal.sft_common import truncate_example

    long = {   # 前缀 2 个图像 token + 200 个监督 token 的裸 id 样本
        "input_ids": np.array([IM_PATCH_ID, IM_PATCH_ID] + [5] * 200, dtype=np.int64),
        "labels": np.full(202, 7, dtype=np.int64),
        "loss_masks": np.array([0., 0.] + [1.] * 200, dtype=np.float32),
        "position_ids": np.arange(202, dtype=np.int64),
        "token_type_ids": np.array([1, 1] + [0] * 200, dtype=np.int64),
        "images": np.zeros((1, 729, 588), dtype=np.float32),
        "pooled_patches_idx": np.zeros((2, 4), dtype=np.int64),
    }
    ok = truncate_example(long, 100)                 # 只切文本 → 正常
    print("正常截断长度:", len(ok["input_ids"]))
    try:
        truncate_example(long, 1)                    # 切进图像块 → 拒绝
    except ValueError as e:
        print("truncate 防线:", e)
    try:
        MultimodalCollatorConfig(pad_token_id=0, pad_sequence_length=1).build()([long])
    except ValueError as e:
        print("collator 防线:", e)
```

### 5.3 需要观察的现象

1. `ds[0]` 的键集包含 `input_ids/labels/loss_masks/position_ids/token_type_ids/images/pooled_patches_idx`（单标注、无兄弟分支，所以**没有** `subsegment_ids`）。
2. `#im_patch` 与 `pooled_patches_idx.shape[0]` 相等（不变式）。
3. `iter_packs` 产出至少一个 pack，pack 带 `example_ids`；collator 后 `input_ids` 是 `(pack 数, 批内最长)` 的 int64 张量、`images` 是 `(pack 数, 总 crops, 729, 588)`。
4. `truncate_example(long, 100)` 成功且长度 100；`truncate_example(long, 1)` 与定长 1 的 collator 都抛 `ValueError`，文案分别含 `<im_patch>` / `image-structural` 与 `would truncate <im_patch> tokens`。

### 5.4 预期结果

以上四条与仓库回归测试的断言一致（[multimodal_data_test.py:L61-L86](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/multimodal_data_test.py#L61-L86)、[L334-L363](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/multimodal_data_test.py#L334-L363)、[L841-L893](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/multimodal_data_test.py#L841-L893)、[sft_datasets_test.py:L122-L146](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/sft_datasets_test.py#L122-L146)）。具体打印数值（n_crops、pack 数、batch 形状）取决于 `preprocess_image_molmo2` 对 40×30 小图的裁剪决策与两个样本的实际 token 长度，**待本地验证**。

### 5.5 进阶变化（选做）

- 把 `message_format` 改成 `"document"` 重跑：观察 `ds[0]["input_ids"][0]` 变成 EOS、`token_type_ids`/前缀布局变化；注意 `FakeTok` 无需 `apply_chat_template`（document 布局不走模板）。
- 把两行假数据改成同一张图的两个问答、扁平传入（`[(q1,a1),(q2,a2)]` → 两条分支）：观察 `subsegment_ids` 出现；此时若把 `loss_token_weighting` 换成 `"root_subsegments"`，回答 token 权重恰为 \(1/\sqrt{2}\)；保持默认的 `root_subsegments_root_tokens` 则会再叠一层 \(2/\sqrt{n_{\text{resp}}}\) 长度缩放。
- 给 `iter_packs` 加 `max_crops_per_pack=8, buffer_size=48` 切到缓冲背包，对比 pack 的填充率（token 数更接近 `seq_len`）。

## 6. 本讲小结

- **一条流水线**：原始行 → `encode_sft_example`（图像多裁剪 + 布局展开 + 分支装配）→ `truncate_for_format`（右截断）→ `iter_packs`（跨样本装箱）→ `MultimodalCollator`（右填充成稠密 batch）→ `MultimodalLM`。它是 map-style 的**逐实例**管线——图像张量与 token 序列随样本同行，这是它与 u4 文本管线（一维 token 流）的根本区别。
- **分支装配**（`build_branched_sequence`）：一图多标注 = 共享前缀 + N 个隔离分支；前缀子段 id 10000 使注意力规则 `subseg[q] ≤ subseg[k]`（再 ∧ 因果 ∧ example 相等）实现「分支只见前缀与自己」；分支位置从前缀末尾**重叠**起步；`labels`/`loss_masks` 在数据侧预移位、分支末尾学 EOS；\(1/\sqrt{n}\) 加权让多标注样本与「抽一条标注」在期望上等价。
- **两种布局**：qwen3（发布版 chat 模板，头部来自真实 `apply_chat_template`）与 document（s002 的 Dolma2 文档原生风格——EOS 文档边界、无角色标签、消息间一个前导空格）。布局不仅决定 token 串，还**牵动截断保护范围**（qwen3 只保护 `<im_patch>`，document 保护全部图像结构 token）与逐样本随机流的派生式。
- **截断三铁律**（`truncate_example`）：丢弃后缀不得含保护 token（`#<im_patch> == #pooled-features` 不变式）；保留前缀必须有 loss token；开了 root 加权时整段被裁的尾部分支要回退丢弃并按 \(\sqrt{n_{\text{orig}}/n_{\text{surv}}}\) 重算权重。`get_example_with_skip` 保证 `__getitem__` 绝不抛异常（坏行会挂死分布式集体通信）。
- **装箱两策略**：next-fit（默认，禁止文本/图像混包——pack 可能被 collator 截尾，混包会孤立 `<im_patch>`）与缓冲 2D 背包（保证不超长故可混包；目标 = token 数 + image_weight×crop 数，stage-1/2 的权重 1/30 表达各阶段「什么是有用算力」）。跨样本隔离靠 `example_ids` + 各自保留的 `position_ids` + 拼接的 `subsegment_ids`，样本从不被切开。
- **collator 的分布式细节**：定长截断守卫按**配置的** `image_patch_token_id` 检查；全文本 batch 也发 dummy crop 让视觉塔/连接器的 FSDP 集合通信每 rank 每步锁步（否则 NCCL 死锁）；`example_ids` 的 pad 用 -1 哨兵与一切真实样本隔离；`router_token_mask` 防止 pad 槽消耗 MoE 专家容量。

## 7. 下一步学习建议

1. **u10-l10（Molmo2 训练配方与混合加载）**：本讲的样本级管线在 `MixtureDataLoader` 里被多源混合、按 epoch 调度并断点续训；`Molmo2-Stage1/Stage2.py` 展示 stage-1（`image_weight=1`）与 stage-2（`image_weight=30`、SFT 混合）如何在真实配方里选择装箱参数。
2. **u11-l3（对齐数据源）**：`PretrainingReplayDataset`（文本回放）、感知数据源与 provenance 选择——它们都是本讲骨架（`EpochSeededExamples` + `_build` + `truncate_for_format`）的具体化，可当作更复杂的仿写范本。
3. **u11-l1（MultimodalOLMoDDPModel 与多模态训练模块）**：本讲产出的 batch 在训练侧如何被消费——加权 CE/z-loss、损失分组（text/vision 0.35/0.65）、document mode（KDA 循环混合器下 `subsegment_ids` 的 sibling-branch 拒绝正是 [multimodal.py:L701-L710](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L701-L710) 的防线）。
4. **u10-l6（测试体系与贡献流程）**：本讲引用的 `src/test/data/multimodal/` 测试是「CPU 离线驱动多模态数据组件」的范本——`_FakeTokenizer`/`_tiny_image`/裸 id 样本三个工具值得在你自己的实践中复用。
5. 想深入装箱的来历，可对照 mm_olmo 的 `dynamic_packer.py`（`DynamicPacker` docstring 记录了与它的差异），以及在 [src/test/data/multimodal/dynamic_packing_test.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/dynamic_packing_test.py) 里看 2D 背包的边界条件回归。
