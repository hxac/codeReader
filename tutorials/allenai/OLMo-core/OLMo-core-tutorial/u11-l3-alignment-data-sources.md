# 对齐数据源：PretrainingReplay、感知数据与 provenance

## 1. 本讲目标

本讲是 OLMo 3.5 视觉对齐训练系列的第三篇，专门回答一个问题：**bridge → perception → joint 三个阶段喂给模型的每一份数据，到底从哪里来、怎么组装、怎么保证不泄漏？**

学完本讲，你应该能够：

1. 说出 `PretrainingReplayConfig` / `PretrainingReplayDataset` 如何只凭一个预训练 checkpoint，就解析出 joint 阶段回放用的文本数据集，并理解「不重新分词、直接回放原生 token 窗口」的设计。
2. 说明 perception 阶段两类感知数据源（OCR 文档、audited alignment）的构造流程，包括共识答案清洗与基于 `_canonical_sha256` 的内容指纹。
3. 理解 image-disjoint provenance 选择：为什么训练/验证必须按「图像」而不是按「行」不相交，`MultimodalSourceConfig` / `_SelectedDataset` 如何用一份索引文件落地这个约束。
4. 掌握逐阶段源注册机制：bridge 只有两路 caption 源、不导入任何感知数据适配器；perception/joint 的源由 phases 层注册扩展；多标注源在 document mode 下用 `annotation_sampling="one"` 做确定性采样。
5. 了解 `nemotron_image.py` 的 Nemotron-Image-Training 数据家族在 stage-1 v7（混合中训）版图中的位置。

## 2. 前置知识

### 2.1 回顾：三阶段对齐与 document mode（u11-l1）

OLMo 3.5 视觉对齐分三个阶段：**bridge**（只训连接器，冻结 LM 与视觉塔）→ **perception**（解冻视觉塔，教模型「看懂图」）→ **joint**（全部解冻，文本与视觉混训）。joint 阶段每个全局更新分配 **16 条文本序列 + 112 条视觉序列**，CE 目标是文本/视觉 **0.35/0.65** 加权的全局均值损失（不是按 token 或梯度范数切分），见 [docs/source/guides/vision_alignment.md:L39-L41](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/docs/source/guides/vision_alignment.md#L39-L41)。

当 LM 混有 KDA（Kimi Delta Attention）循环层时，模型无法施加注意力掩码，只能靠**文档边界**（`example_ids`）隔离打包样本——这就是 document mode。sibling-branch 打包（`subsegment_ids`）需要掩码、会被 fail-fast 拒绝，因此多标注源必须改成「每例只采一条标注」，见 [docs/source/guides/vision_alignment.md:L74-L88](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/docs/source/guides/vision_alignment.md#L74-L88)。本讲会讲清数据侧如何配合这一约束。

### 2.2 回顾：逐实例多模态数据管线（u10-l4）

每个多模态样本由 `encode_sft_example` 装配（图像多裁剪、消息布局展开、分支装配），再经 `truncate_example` 右截断、`pack_examples` 装箱、`MultimodalCollator` 拼成稠密 batch。一图多标注默认做成**共享前缀下的隔离分支**（sibling branches），labels/loss_masks 数据侧预移位、仅回答计损。`loss_masks` 是逐 token 的浮点损失权重向量——本讲的损失校准处处要用到「每例 `sum(loss_masks)`」这个量。

### 2.3 回顾：混合加载与校准（u10-l10）

`MultimodalMixtureConfig` 把若干「实现了 `build(tokenizer)` 的数据集 Config」按名字组织成混合；`MixtureDataLoader` 按 `get(index, epoch)` 协议逐源消费、可断点续训。**采样概率不等于目标配比**：源 \(i\) 的采样概率 \(p_i \propto t_i / m_i\)，其中 \(t_i\) 是该源的目标监督损失质量（`target_loss_mass`）、\(m_i\) 是该源平均每例损失权重（`mean_loss_weight`，即 `sum(loss_masks)` 的均值）。每例只有短短一个答案的源（joint 里的 `ocr_document`、`count_numeric`）\(m_i\) 很小、相对其目标要多采例子；每例满窗口计损的回放源（\(m_i = 8191\)）则一个样本顶几千个短答案——这就是校准的意义。

### 2.4 本讲新术语

| 术语 | 含义 |
| --- | --- |
| **replay（回放）** | 不重新分词，直接把 LM 预训练用的原生定长 token 窗口当作一路多模态源混入 joint 训练 |
| **provenance（数据出处）** | 每份准备好的数据集与「行选择」的构建档案；本讲的 provenance manifest 记录每个源的物理 split 与选择索引文件 |
| **image-disjoint** | 训练/验证切分以**图像**为不相交单位：同一图像的任何标注都不许同时出现在两个 split 里 |
| **content fingerprint** | 数据集内容身份的哈希摘要，供 loader 断点续训时校验「数据没变」 |
| **物理 split / 逻辑 split** | 数据集文件自带的 split（train/validation）是物理的；配方请求的 split 是逻辑的，两者可以不同（靠行选择实现） |

## 3. 本讲源码地图

| 文件 | 角色 |
| --- | --- |
| [src/olmo_core/data/multimodal/pretraining_replay.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/pretraining_replay.py) | 文本回放：从 checkpoint 解析预训练数据集配置并适配为多模态源 |
| [src/olmo_core/data/multimodal/vision_alignment_perception.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/vision_alignment_perception.py) | 感知数据源：OCR 文档数据集与质量过滤的 audited alignment 数据集 |
| [src/olmo_core/data/multimodal/alignment.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/alignment.py) | 混合骨架：`MultimodalSourceConfig`（行选择）、`MultimodalMixtureConfig`（混合与校准） |
| [src/olmo_core/internal/vision_alignment_data.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment_data.py) | 阶段数据层：各阶段损失目标与校准表、`build_visual_sources`、阶段源注册表 |
| [src/olmo_core/internal/vision_alignment_phases.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment_phases.py) | perception/joint 源扩展：`extend_visual_sources`，import 即注册 |
| [src/olmo_core/internal/vision_alignment.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py) | 配方层：`_build_datasets` 把上面所有源接进混合（本讲引用） |
| [src/olmo_core/data/multimodal/nemotron_image.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/nemotron_image.py) | stage-1 v7 视觉数据：Nemotron-Image-Training caption/reasoning 源的准备与读取 |
| [docs/source/guides/vision_alignment.md](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/docs/source/guides/vision_alignment.md) | 官方对齐训练指南（数据部分的权威说明） |
| [src/test/internal/vision_alignment_phases_test.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/internal/vision_alignment_phases_test.py) | phases 层源注册的回归测试（本讲实践会用） |

## 4. 核心概念与源码讲解

### 4.1 PretrainingReplay：joint 阶段的文本回放

#### 4.1.1 概念说明

joint 阶段同时训 LM、视觉塔和连接器。如果这个阶段只喂视觉数据，LM 的纯文本能力会迅速漂移退化（catastrophic forgetting）。对策是**文本回放**：把 LM 预训练时用过的语料（定长 numpy token 窗口，见 u4-l1 的 NumpyFSLDataset）原样混进 joint 的每个 batch——对齐配方给文本的配额就是「每个全局更新 16 条文本序列」。

关键设计决策有三个：

1. **不重新分词**。预训练语料已经是 token 窗口（`.npy` 内存映射），回放直接读原生窗口，逐 token 的 label 做一次左移即可。重新分词既浪费算力，又可能因为分词器版本差异引入训练目标漂移。
2. **从 checkpoint 反推数据集，而不是手工配置**。checkpoint 的 `config.json` 里保存着当初训练的完整 `dataset` 配置；对齐 checkpoint 还会通过 `pretraining_checkpoint` 字段指向原始语言模型。这样 joint 阶段只要拿到一个 checkpoint 路径，就能精确复现预训练数据的全部设置（保存的文件顺序、存储 dtype、加权混合、重复过滤与 label-mask 边车——见 [docs/source/guides/vision_alignment.md:L222-L227](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/docs/source/guides/vision_alignment.md#L222-L227)）。
3. **回放源在多模态世界里「没有图像」**。它输出零长度的图像数组，让同一个 collator、同一个训练模块无差别地消费文本行与视觉行。

#### 4.1.2 核心流程

`PretrainingReplayConfig.build()` 的推断链路（伪代码）：

```
PretrainingReplayConfig.build(tokenizer?)
 ├─ _resolve_dataset()
 │    ├─ 显式给 dataset 字段？→ copy 一份（优先级最高）
 │    ├─ 否则必须给 checkpoint：
 │    │    循环读 <checkpoint>/config.json
 │    │      ├─ 若记录了 pretraining_checkpoint → 沿祖链上溯（visited 集合防环）
 │    │      └─ 取其中的 dataset 字典；缺失即报错
 │    ├─ 校验 dataset 的 _CLASS_ 是 NumpyFSLDatasetConfig
 │    │    （Composable 数据集、document-isolated attention 不做推断，须显式指定）
 │    ├─ 若存在 <checkpoint>/data_paths.txt：
 │    │    用保存的展开+置换后的固定路径列表；对 metadata/label_mask_paths
 │    │    边车应用同样的置换；清掉 mix、关闭 expand_glob 与二次洗牌
 │    ├─ 拒绝 generate_doc_lengths=True（回放不支持 document-isolated attention）
 │    ├─ 可选覆盖 sequence_length（旧的 max_target_sequence_length
 │    │    不被新长度整除时一并重设）与 work_dir
 │    └─ validate()；split != all 时拒绝加权混合（混合会重复物理窗口，切分会泄漏）
 ├─ 校验运行时分词器与预训练分词器的 eos_token_id / pad_token_id 一致
 ├─ _align_metadata_with_selected_paths：加权混合丢掉零分配路径时同步裁剪 metadata 边车
 ├─ config.build() → dataset.prepare()
 ├─ （data_paths.txt 与重建混合对不上时 fail-fast 报错）
 └─ split != all 时：用 split_seed 从全量窗口采样 validation_size 个索引
     → PretrainingReplayDataset(dataset, config, split, validation_indices)
```

`PretrainingReplayDataset.get(index, epoch)` 的适配逻辑（把一个 NumpyFSL 窗口翻译成多模态行）：

```
item = 底层数据集[index]                       # 原生 token 窗口，无特殊 token 注入
labels  = 全 -100；labels[:-1] = tokens[1:]     # 逐 token 下一词预测标签
loss_masks = 全 1；最后一位置 0                  # 最后一个 token 没有下一个目标
若有 label_mask 边车：loss_masks 按边车覆写，被遮蔽处置 -100
若 instance_filter 判该行无效：labels 全 -100，但保留 L-1 的分母权重
返回 {input_ids, labels, loss_masks, position_ids=0..L-1,
      token_type_ids=全 0,                      # 没有 image token，无双向注意力
      images=(0, N_PATCHES_SQ, PATCH_DIM) 零数组,  # 空图像
      pooled_patches_idx=(0, POOL_H*POOL_W) 全 -1,
      metadata={..., instance_filter_valid}}
```

一个值得注意的数学细节：**无 label mask 的回放源，平均每例损失权重恰好是 \(L-1\)**（`loss_masks` 只把最后一个位置置 0）。joint 配方因此把 `native_text_replay` 的 `mean_loss_weight` 钉为 `float(sequence_length - 1)`——8K 序列即 8191，无需采样校准；有 label mask 的回放则必须重新校准。

#### 4.1.3 源码精读

**① 沿 checkpoint 祖链找数据集配置。** [src/olmo_core/data/multimodal/pretraining_replay.py:L30-L50](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/pretraining_replay.py#L30-L50) 定义 `_checkpoint_dataset`：打开 `config.json`（L39-L40），若记录了 `pretraining_checkpoint` 就继续上溯（L41-L43，对齐 checkpoint 指向原始 LM），`visited` 集合检测引用环（L36-L38）；最终要求配置里必须有 `dataset` 字典，否则提示显式设置（L44-L49）。URL 与本地路径都支持（L33-L35）。

**② Config 字段。** [src/olmo_core/data/multimodal/pretraining_replay.py:L76-L109](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/pretraining_replay.py#L76-L109)：`checkpoint`（LM checkpoint 或记录祖链的对齐 checkpoint）、`dataset`（显式数据集，优先于 checkpoint 元数据）、`sequence_length`（可选回放窗口长，默认沿用预训练窗口长）、`work_dir`（准备缓存）、`split`（all/train/validation）、`validation_size`（默认 1024）、`split_seed`（默认 6198）。类 docstring 明确：推断只读 `config.json` 与 `data_paths.txt`；Composable 数据集与 document-isolated attention 不做推断。

**③ 保存路径的固定。** [src/olmo_core/data/multimodal/pretraining_replay.py:L137-L162](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/pretraining_replay.py#L137-L162)：若 checkpoint 存了 `data_paths.txt`（L137-L140 校验非空），说明保存的是**已展开、已置换**的路径列表。代码对 `metadata` / `label_mask_paths` 边车应用与当年相同的置换（L144-L157，长度不符即 fail-fast），然后把 `dataset.paths` 钉为保存列表，并关闭 `mix`、`expand_glob` 与第二次路径洗牌（L158-L162）——保证回放的文件顺序与预训练逐字节一致。

**④ 两条硬性拒绝。** [src/olmo_core/data/multimodal/pretraining_replay.py:L164-L170](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/pretraining_replay.py#L164-L170)：回放必须是 `NumpyFSLDatasetConfig`；`generate_doc_lengths=True`（document-isolated attention 的文档长度生成）被拒绝——回放窗口是定长切块，不携带文档边界。

**⑤ build 与 fail-closed 校验。** [src/olmo_core/data/multimodal/pretraining_replay.py:L191-L247](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/pretraining_replay.py#L191-L247)：运行时分词器的 `eos_token_id` / `pad_token_id` 必须与预训练一致（L198-L203）；`_align_metadata_with_selected_paths`（L204，定义于 [L53-L73](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/pretraining_replay.py#L53-L73)，加权混合丢零分配路径时同步裁剪 metadata）；`prepare()` 后若重建混合的路径与 `data_paths.txt` 不一致直接报错（L209-L222）——想换语料必须显式配置。切分逻辑（L225-L246）：要求物理路径唯一（识别 s3/gs 存储别名，L228-L240）、验证集留有余地（L241-L242），最后 `random.Random(split_seed).sample(range(len(dataset)), validation_size)` 只保存被扣留的索引而非全量置换（L243-L246）。

**⑥ 逐行适配。** [src/olmo_core/data/multimodal/pretraining_replay.py:L290-L331](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/pretraining_replay.py#L290-L331)：`get(index, epoch)` 中 `epoch` 被显式丢弃（L297，源排序由 loader 负责）；train split 用 `bisect_right` 跳过被扣留的验证窗口（L305-L306 与 [L265-L267](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/pretraining_replay.py#L265-L267) 的偏移表）；labels 左移、`loss_masks` 末位置零（L308-L312）；被过滤行保持 \(L-1\) 分母权重但零监督（L316-L321，注释明言这匹配 OLMoDDP 训练与多模态加权损失约定）；输出携带零形状图像数组与全 -1 的池化索引（L328-L329）——下游视觉编码器对零图像不产生任何注入。`fingerprint` 把底层指纹与回放设置（含切分索引）一起哈希（[L269-L278](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/pretraining_replay.py#L269-L278)），供 loader 断点续训校验。

**⑦ 配方层的接线。** [src/olmo_core/internal/vision_alignment.py:L898-L901](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L898-L901) 构造 `PretrainingReplayConfig(checkpoint=..., sequence_length=..., work_dir=...)` 并 `resolve_dataset()`；joint 阶段把它以 `native_text_replay` 之名挂进 `dataset.sources` 并按名排序（[L929-L937](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L929-L937)）；无 label mask 时其 `mean_loss_weight` 钉为 `sequence_length - 1`（[L947-L951](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L947-L951)）。配置检查阶段还会复核回放序列长与 loader 一致、分词器一致、无 mask 回放必须用精确均值（[L1342-L1356](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L1342-L1356)）。评测器的 `native_text_holdout` 就是同一份配置复制成 `split="validation"` 得到的（[L1427-L1440](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L1427-L1440)）。

#### 4.1.4 代码实践

**实践目标**：不看答案，先从源码写出「从 checkpoint config 到可迭代数据集」的依赖清单，再对照参考清单查漏。

**操作步骤**：

1. 通读 [pretraining_replay.py:L76-L247](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/pretraining_replay.py#L76-L247)，列出 `build()` 走到 `PretrainingReplayDataset` 需要的每一项输入与检查。
2. 对照 [docs/source/guides/vision_alignment.md:L222-L238](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/docs/source/guides/vision_alignment.md#L222-L238)（Native text replay 一节）核对你的清单。
3. 在有真实 checkpoint 的环境里试运行（推断路径不读 token 数组，`resolve_dataset()` 是零数据开销的）：

   ```bash
   # 示例命令：需要指向一个保存过 config.json 的 OLMo 预训练 checkpoint
   python -c "
   from olmo_core.data.multimodal.pretraining_replay import PretrainingReplayConfig
   cfg = PretrainingReplayConfig(checkpoint='/path/to/pretraining/stepN')
   ds = cfg.resolve_dataset()
   print(type(ds).__name__, ds.sequence_length, len(ds.paths) if hasattr(ds, 'paths') else 'n/a')
   "
   ```

**需要观察的现象**：`resolve_dataset()` 打印出的数据集类型是 `NumpyFSLDatasetConfig`、序列长度等于预训练窗口长；路径数为当年 `data_paths.txt` 的行数。

**预期结果**：依赖清单应包含——① checkpoint 的 `config.json`（含 `dataset` 字段，或经 `pretraining_checkpoint` 祖链可达）；② 可选 `data_paths.txt`（固定路径顺序）；③ `.npy` token 数组本身（`build()` 阶段才访问）；④ 可选 metadata / label_mask 边车；⑤ 分词器（仅校验 eos/pad 一致，不重新分词）；⑥ `work_dir` 准备缓存。缺 ① 或显式 `dataset` 时 `resolve_dataset()` 直接抛 `OLMoConfigurationError`。第 3 步需要真实 checkpoint 与已安装环境，**待本地验证**。

#### 4.1.5 小练习与答案

**练习 1**：为什么回放源拒绝 `generate_doc_lengths=True`，而视觉源恰恰要求 document 布局？两者矛盾吗？

<details><summary>参考答案</summary>

不矛盾。`generate_doc_lengths` 是**文本侧 NumpyFSL 数据集**的文档边界生成选项，服务于 document-isolated attention（按原始文档切分注意力）；回放窗口是预训练时的定长切块，早已丢失文档边界，强行生成等于伪造。视觉源的 document mode 是另一回事：`example_ids` 标记的「文档」就是打包后的**每个样本自身**（一个样本 = 一个文档，padding 独立成文档），边界由 loader 打包时产生，不需要数据集携带。前者是「语料内文档边界」，后者是「打包后样本边界」。

</details>

**练习 2**：一个 8192 token 的无 mask 回放窗口，`mean_loss_weight` 是多少？joint 配方为什么可以「钉死」这个值而不用采样校准？

<details><summary>参考答案</summary>

是 \(8192 - 1 = 8191\)。因为 `loss_masks` 只把最后一个位置置 0，其余全 1，`sum(loss_masks) = L - 1` 对**每一行都精确成立**（不是统计均值），所以是恒等式而非估计值；配方据此直接写入 `float(sequence_length - 1)`。一旦回放带 label mask（部分 token 被遮蔽），每行的权重不再恒定，就必须用 `estimate_mean_loss_weights` 校准——代码在 [vision_alignment.py:L947-L951](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L947-L951) 对这两种情况分别处理。

</details>

**练习 3**：被 `instance_filter` 判为无效的回放行，为什么 `labels` 全 -100 却仍保留 `loss_masks` 的 \(L-1\) 分母权重？

<details><summary>参考答案</summary>

见 [pretraining_replay.py:L316-L321](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/pretraining_replay.py#L316-L321) 的注释：匹配 OLMoDDP 训练与多模态加权损失约定。直觉是：损失除数（u11-l1 讲过的 `loss_weight_div_factor`）按权重和计算，被过滤行占着序列配额（joint 的 16 条文本里有一行），如果它的权重也归零，这一行就会把有效行的损失整体放大——「占坑不计分」反而扭曲归一化。保留分母权重让无效行贡献零损失但占零分母，与「直接少喂一行」在全局均值上不等价时选择前者，保持与文本预训练过滤行为一致。

</details>

### 4.2 感知数据源：OCR 文档与 audited alignment

#### 4.2.1 概念说明

perception 阶段的目标是把视觉塔「教会看图」。这个阶段引入两类精心构造的数据源（模块 docstring 见 [vision_alignment_perception.py:L1-L6](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/vision_alignment_perception.py#L1-L6)）：

1. **OCR 文档源（`VisionAlignmentOcrDocumentDataset`）**：把四个「直接给答案」的学术数据源（TextVQA、DocQA、InfoQA、加权 ChartQA，见 [L43-L49](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/vision_alignment_perception.py#L43-L49) 的 `VISION_ALIGNMENT_OCR_SOURCES`）拼接成一个 map-style 数据集，每行渲染成 `Question: ...\nAnswer:` 格式的**原生文档**（`message_format="document"`），教模型 OCR、文档、信息图与图表的感知。一个合理的解读是：document 布局没有 chat 轮次结构，不适合注入长链推理，而短问答每例的监督信号干净、密度高。
2. **audited alignment 源（`VisionAlignmentAuditedAlignmentDataset`）**：把两个经过质量审计的数据集——`visualwebinstruct(filtered)` 与 `geo170k(align)`——在「格式、视觉依赖、相关性三项评分均 ≥ 4」的门槛下过滤后拼接（配置见 [L352-L380](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/vision_alignment_perception.py#L352-L380)），提供单轮、真正需要看图的对齐样本。

两个源都要解决同一个问题：**学术行往往带一串候选答案**（人工标注的 `answers` 列表），训练时只用一个确定性的「共识答案」。

#### 4.2.2 核心流程

OCR 源的逐行构造（`_build`）：

```
定位行 index → (source_index, local_index)     # searchsorted 在拼接偏移表里二分
question = 清洗后的 row["question"]
answer   = _consensus_answer(row)               # 共识答案（见下）
prompt   = "Question: " + question + "\nAnswer:"
rng      = sft_example_rng(seed, index, epoch, "document")   # 每行独立确定性的增强流
sequence = encode_sft_example(tokenizer, 图像, [(prompt, answer)],
                              max_crops=8, loss_token_weighting="root_subsegments_root_tokens",
                              message_format="document", shuffle_rng=rng, ...)
example  = truncate_example(sequence, max_sequence_length, image_token_ids=...)
metadata += {original_length, truncated}
```

共识答案的清洗规则（`_consensus_answer`）：

```
candidates = row["answers"]（列表）或 row["answer"]；Mapping 候选取其 answer/raw_answer 字段
normalized = [c.casefold() for c in 候选]          # 大小写归一
counts     = Counter(normalized)
winner     = normalized 中第一个达到 max(counts) 的值   # 平局按首见顺序
返回       = 首个归一化等于 winner 的原始候选          # 保留原大小写
```

内容指纹（`_build_content_fingerprint`）：对**每一行**计算 `(index, source, image_identity, question, consensus_answer)` 的规范 JSON 摘要并顺序累加，再把「行摘要 + 全部编码配置」塞进一个 identity 字典，经 `_canonical_sha256`（`json.dumps(sort_keys=True, separators=(",", ":"), ensure_ascii=False, allow_nan=False)` 的 SHA-256，见 [L55-L65](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/vision_alignment_perception.py#L55-L65)）得到 `content_fingerprint`。注意：指纹覆盖**有序标注与编码配置**，不哈希外部图像文件内容（模块 docstring L4-L5 明言）——图像字节属于准备期资产，由 manifest 的 SHA-256 负责把守（见 4.3）。

`_image_identity`（[L108-L119](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/vision_alignment_perception.py#L108-L119)）：字符串路径取 `realpath`；内嵌字节取其 SHA-256；内存对象退化为类型名——保证同一行无论图像以何种形式持有，指纹稳定。

audited alignment 源的构造：初始化时为两个子数据集各建一个 `FineVisionDatasetConfig`，强制 `require_quality_columns=True`、`strict_annotations=True`、`skip_bad_rows=False`（[L416-L435](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/vision_alignment_perception.py#L416-L435)），子集为空即报错；拼接后 `content_fingerprint` 由两个孩子的指纹与长度组合而成（[L443-L455](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/vision_alignment_perception.py#L443-L455)）——父指纹无需重扫语料，孩子指纹变了父指纹就变。

#### 4.2.3 源码精读

**① 候选与共识。** [vision_alignment_perception.py:L71-L93](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/vision_alignment_perception.py#L71-L93) 的 `_answer_candidates` 把 `answers`/`answer`、字符串/列表/Mapping 各种形态统一成非空字符串列表；[L96-L105](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/vision_alignment_perception.py#L96-L105) 的 `_consensus_answer` 用 `casefold` 归一、`Counter` 计数、**首见平局顺序**选出确定性众数答案——同一行永远得到同一答案，这是指纹与训练可复现的前提。

**② OCR 配置与校验。** [vision_alignment_perception.py:L122-L161](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/vision_alignment_perception.py#L122-L161)：`source_names`（默认四源全开）、`max_crops=8`、`max_sequence_length=2560`、`loss_token_weighting="root_subsegments_root_tokens"`（response token 按分支加权）、`message_format` 必须是 `"document"`（[L170-L172](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/vision_alignment_perception.py#L170-L172) 构造期强制）、`prompt_prefix="Question: "` 与 `answer_prefix="\nAnswer:"`（L148-L149）。数据集初始化（[L169-L206](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/vision_alignment_perception.py#L169-L206)）经 `build_academic_data` 逐源构建并累计偏移表，空数据集报错；`_locate` 用 `np.searchsorted` 二分定位（[L211-L217](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/vision_alignment_perception.py#L211-L217)）。

**③ 逐行构造与截断。** [vision_alignment_perception.py:L308-L339](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/vision_alignment_perception.py#L308-L339)：prompt 拼接（L314）、`sft_example_rng` 按行生成独立增强流（L315，定义于 [sft_common.py:L180](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/sft_common.py#L180)）、`encode_sft_example` 装配（L316-L327）、`truncate_example` 截断并保护图像结构 token（L329-L333，u10-l4 讲过）。`skip_bad_rows=True` 时经 `get_example_with_skip` 用后续行替换坏行（[L345-L349](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/vision_alignment_perception.py#L345-L349)，helper 定义于 [sft_common.py:L414](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/sft_common.py#L414)）。`validate_required_annotations`（[L276-L306](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/vision_alignment_perception.py#L276-L306)）在不解码图像的前提下扫描空问题/空答案/缺图/路径不存在，首 8 个坏行随异常报告。

**④ audited 配置与子集拼接。** [vision_alignment_perception.py:L352-L380](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/vision_alignment_perception.py#L352-L380)：三个质量门槛 `min_formatting` / `min_visual_dependency` / `min_relevance` 默认都是 4；`visualweb_path` / `geo170k_path` 与期望指纹字段由 provenance manifest 注入（4.3 详述）。[L383-L455](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/vision_alignment_perception.py#L383-L455) 的初始化里，`FineVisionDatasetConfig` 逐字段复刻公共参数（max_crops、截断长、加权、布局、seed），严格单图单轮标注。docstring（L354-L360）还区分了两种物理形态：Arrow `DatasetDict` 可有 validation split，本地裸 parquet 只有 train、请求 validation 会报错。

#### 4.2.4 代码实践

**实践目标**：用两个纯函数验证你对共识答案规则的理解——它们不依赖任何数据文件。

**操作步骤**（以下脚本为**示例代码**，可直接粘贴运行；需要已按 u1-l2 安装 `olmo_core`）：

```python
# 示例代码：推演 _consensus_answer 的确定性
from olmo_core.data.multimodal.vision_alignment_perception import (
    _answer_candidates,
    _consensus_answer,
)

rows = [
    {"answers": ["Paris", "paris", "Lyon"]},        # 大小写不一致的众数
    {"answers": [{"answer": " 42 "}, {"raw_answer": "41"}]},  # Mapping 候选
    {"answer": "single"},                            # 单字符串
    {"question": "no answers here"},                 # 无答案 → 空串
]
for row in rows:
    print(_answer_candidates(row), "->", repr(_consensus_answer(row)))
```

**需要观察的现象**：第 1 行候选被清洗为 `['Paris', 'paris', 'Lyon']`，归一化后 `paris` 计 2 票胜出，返回**首个**原始候选 `'Paris'`（保留原大小写）；第 2 行 Mapping 候选取 `answer`/`raw_answer` 字段并 strip；第 4 行返回 `''`。

**预期结果**：输出依次为 `['Paris', 'paris', 'Lyon'] -> 'Paris'`、`['42', '41'] -> '42'`、`['single'] -> 'single'`、`[] -> ''`。这是依据 [L71-L105](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/vision_alignment_perception.py#L71-L105) 逐行推演的结论，**待本地验证**。

#### 4.2.5 小练习与答案

**练习 1**：为什么 `_consensus_answer` 平局时按「首见顺序」而不是字典序取答案？这对训练有什么影响？

<details><summary>参考答案</summary>

见 [L96-L105](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/vision_alignment_perception.py#L96-L105)：`next(...)` 惰性取第一个达到最大计数的值。首见顺序只依赖行内标注顺序（数据的一部分），字典序则引入与数据无关的外部规则；两者都确定性，但前者让「答案选择」完全由数据决定，指纹对数据变更的响应更精确。对训练的影响：监督信号稳定且可复现——同一行在任何机器、任何 epoch 都产生同一个目标答案，不会因为平局裁决规则不同而漂移。

</details>

**练习 2**：OCR 源的内容指纹为什么不把图像文件内容哈希进去？少了图像哈希，怎么保证「图换了模型不知道」？

<details><summary>参考答案</summary>

图像字节可能以路径、内嵌 bytes、内存对象三种形态出现（`_image_identity`），把文件内容哈希进指纹意味着每次建指纹都要解码全部图像，代价是全量数据扫描；路径/字节身份已足以标识「哪张图」，语义内容的变化不属于这个数据集层的职责。「图换了」的防线在上一层：准备好的资产（FineVision 物化文件、perception 选择）带有构建 manifest，`ALIGNMENT_ARTIFACT_MANIFESTS` 用 SHA-256 校验这些 manifest 是否与校准测量时逐字节一致（4.3 详述）；指南也说明字节校验由 launcher 缓存执行，不解码图像。

</details>

**练习 3**：`ocr_document` 的 `max_sequence_length=2560` 与 joint 阶段的 8192 序列长是什么关系？

<details><summary>参考答案</summary>

二者不冲突：`max_sequence_length` 是**单样本截断上限**，joint 阶段的 8192 是**打包后的序列长度**。OCR 样本在 2560 处截断（并在 metadata 记录 `original_length` 与 `truncated`，[L334-L338](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/vision_alignment_perception.py#L334-L338)），随后由 loader 把多个短样本**装箱**进 8192 的窗口（perception/joint 阶段 policy 的序列长不同：指南记录 perception 在 8192 序列上执行 2560 上限的源，joint 直接用 8K 源）。单样本上限保证 OCR 问答不会独占整个窗口，装箱密度更高。

</details>

### 4.3 provenance 选择：image-disjoint 切分与 content fingerprint

#### 4.3.1 概念说明

对齐训练在每 500 步就用 held-out 数据测一次 CE 与图像依赖（u11-l2 的评测器）。如果验证图像出现在训练数据里，验证指标就是自欺欺人。难点在于：**同一图像的多条标注往往是数据集的不同行**（一个图 5 个问题 = 5 行），按「行」切分_train/val 无法保证图像不重叠。因此数据准备期就产出一份 **provenance manifest**，把每个源切成 image-disjoint 的「行选择」：

- manifest 位于准备产物根目录的 `perception-provenance-v2/vision-alignment-perception-provenance.json`（根目录默认是 Weka 路径，[vision_alignment_data.py:L12-L14](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment_data.py#L12-L14)）；
- 结构为 `{"source_spec": {...OCR 源名、FineVision 根与指纹...}, "sources": {源名: {train/validation: {physical_split, selection: {path}}}}}`（测试夹具 [vision_alignment_phases_test.py:L19-L45](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/internal/vision_alignment_phases_test.py#L19-L45) 完整展示了这个结构）；
- `physical_split` 是底层数据集自带的 split，`selection.path` 指向一份「行索引」文件（`.npy` 或行分隔整数）。

运行时由 `MultimodalSourceConfig` 消费：它给任意 map-style 数据集 Config 包一层「只保留被选中的行」。指南把这件事总结为：**train/validation 的图像不相交性属于数据准备职责，使用默认源时应保留准备好的选择**（[docs/source/guides/vision_alignment.md:L193-L199](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/docs/source/guides/vision_alignment.md#L193-L199)）。

#### 4.3.2 核心流程

`MultimodalSourceConfig.build(tokenizer)` 的流程：

```
selection_path 为空？→ 直接返回 dataset.build(tokenizer)（不包选择）
_load_indices(selection_path)：
    .npy → np.load；否则按行读整数
    校验：一维、非空、非负、无重复
逐个检查 excluded_selection_paths：与主选择相交即 ValueError（fail-fast）
dataset = dataset.build(tokenizer)
selection_repeat > 1 时把索引 i 展开为物理行 [i*repeat, ..., i*repeat+repeat-1]
返回 _SelectedDataset(dataset, indices, dataset_config)
```

`_SelectedDataset` 是一个薄包装：

- `get(index, epoch)` → `dataset.get(indices[index], epoch)`：**epoch 原样透传**，底层源的逐 epoch 格式化（负样本重采样、annotation 采样）不受选择影响（[alignment.py:L100-L104](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/alignment.py#L100-L104)）；loader 调 `set_epoch` 时也向底层传递（L90-L95）。
- `content_fingerprint` = SHA-256(规范 JSON{子配置, 底层指纹} + 索引的小端字节)（[alignment.py:L59-L76](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/alignment.py#L59-L76)）：身份 = 「怎么配置的 + 底层是什么 + 选了哪些行」。若底层没有指纹，包装层**宁可不上指纹**也不伪造一个看似内容校验过的摘要——断点续训的诚实性优先（L66-L67 的注释）。

phases 层把 manifest 落到每个源上（`extend_visual_sources` 的收尾段）：

```
对排序后的每个源名：
  selection     = manifest["sources"][源名][本逻辑 split]
  config.split  = selection["physical_split"]        # 覆盖物理 split
  other         = 对侧逻辑 split 的选择
  若两侧 physical_split 相同 → 把对侧选择文件加入 excluded（永不重叠）
  包成 MultimodalSourceConfig(dataset=config, selection_path=..., excluded_selection_paths=...)
```

一个具体例子（来自测试夹具）：`audited_alignment` 的 train/validation 两个逻辑 split 都落在**同一个物理 train split** 上，因此 validation 包装会把 train 的选择文件列为 excluded——两份选择在准备期已被保证按图像不相交，运行期再验一次交集。

#### 4.3.3 源码精读

**① 索引加载与校验。** [alignment.py:L27-L40](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/alignment.py#L27-L40) 的 `_load_indices` 支持 `.npy` 与行分隔整数两种格式，强制一维、非空、非负、**无重复**——重复索引会让同一行在一个 epoch 里出现两次、破坏损失配比。

**② 选择的包装与交集防线。** [alignment.py:L111-L154](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/alignment.py#L111-L154)：`MultimodalSourceConfig` 只要求嵌套配置实现 `build(tokenizer)`；`excluded_selection_paths` 与 `selection_repeat` 各自的前置校验（L129-L134）；交集检查用 `np.intersect1d(..., assume_unique=True)`，命中即抛（L140-L146）。`selection_repeat` 允许「一个准备期索引代表连续若干物理行」——准备期按图像分组编号、物理行按组展开时，一份选择可以同时覆盖一个图像组的所有行（L148-L153）。

**③ 选择如何被消费。** [vision_alignment_phases.py:L77-L93](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment_phases.py#L77-L93)：按源名排序（保证配置序列化的源顺序稳定）、覆盖 `physical_split`、按需挂 excluded、统一包 `MultimodalSourceConfig`。joint 阶段 count 源改名为 `count_numeric`，但 manifest 里的键仍是 `scalar_count`（L80 的名字映射）——manifest 的键是准备期的命名契约，不随配方改名。

**④ 校准资产的对账。** [vision_alignment_data.py:L93-L132](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment_data.py#L93-L132)：`ALIGNMENT_ARTIFACT_MANIFESTS` 记录准备产物各 build manifest 的 SHA-256；`has_calibrated_artifacts` 逐一比对（bridge 只查 caption 资产）。`_build_datasets` 在「分词器不是 dolma2、修订不匹配、资产 manifest 不一致、序列长不是阶段默认值」任一成立时**清空 mean_loss_weight 强制重校准**（[vision_alignment.py:L938-L946](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L938-L946)）——校准值只在测量它的那份资产上有效，换任何输入都要重测，宁可拒绝也不沿用旧数。

**⑤ 混合骨架对源的一视同仁。** [alignment.py:L267-L291](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/alignment.py#L267-L291)：`build_sources` 对每个源 `copy()` 一份（不改保存的配置）、递归 `assign_token_ids` 注入图像 token ID、逐源 `build(tokenizer)`、空源报错；`sampling_weights()` 把 target 与均值交给 [mixture_weights.py:L20-L34](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixture_weights.py#L20-L34) 的 `sampling_weights_from_loss_mass`（\(p_i \propto t_i/m_i\)）。校准均值本身由 `estimate_mean_loss_weights`（[alignment.py:L293-L328](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/alignment.py#L293-L328)）有界采样估计：每源最多 128 行、`np.random.default_rng(seed)` 重新播种（每源独立同种子流，增删别的源不改本源探针）、统计 `sum(loss_masks)`，非正/非有限即报错。指南给出等价的用户侧配方（[vision_alignment.md:L181-L191](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/docs/source/guides/vision_alignment.md#L181-L191)）。

#### 4.3.4 代码实践

**实践目标**：不下载任何数据，用仓库自带的回归测试观察「源注册 + 选择包装」全链路。

**操作步骤**：

```bash
pytest -v src/test/internal/vision_alignment_phases_test.py
```

**需要观察的现象**：夹具（[L19-L45](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/internal/vision_alignment_phases_test.py#L19-L45)）在 `tmp_path` 里写一份**假 manifest**（含 `source_spec` 与每源两 split 的选择路径），然后 `build_visual_sources` 在三个参数化用例（bridge@2560 / perception@2560 / joint@8192）下只构造配置、不 build 数据集。断言包括：源名集合 = `ALIGNMENT_LOSS_TARGETS[phase]`（joint 去掉 `native_text_replay`，因为视觉源构建器不挂回放）、源名字典序、每个源 `message_format=="document"` 且截断长正确；perception/joint 用例还检查 points/count 的具体配置与 `selection_path` 后缀。第二个测试专门验证 validation split：`audited_alignment` 的物理 split 保持 train 且 excluded 指向 train 选择，其余源物理 split 换成 validation 且无 excluded。

**预期结果**：4 个用例全部通过（3 个参数化 + 1 个 validation 用例）。测试只触碰假 manifest 与配置对象，CPU 即可运行、无需 GPU 与数据。**待本地验证**（本讲义撰写环境未执行）。

#### 4.3.5 小练习与答案

**练习 1**：如果准备期已经保证 image-disjoint，运行期的 `excluded_selection_paths` 交集检查是不是多余的？

<details><summary>参考答案</summary>

不多余，它是 fail-closed 的第二道防线。准备期的保证写在资产里，但配方允许换 `artifact_root`、允许手工编辑选择文件；交集检查（[alignment.py:L140-L146](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/alignment.py#L140-L146)）在每次 build 时用几毫秒的 `np.intersect1d` 把「同物理 split 的两个逻辑 split 必须不相交」升格为运行时硬约束——错配的资产会在训练开始前爆炸，而不是在 500 步后交出一份被污染的验证曲线。

</details>

**练习 2**：`_SelectedDataset` 在底层没有 `content_fingerprint` 时选择「不上指纹」而不是「用配置+索引造一个」，为什么？

<details><summary>参考答案</summary>

见 [alignment.py:L60-L67](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/alignment.py#L60-L67) 的注释：只用配置和索引造出的摘要**看起来**像内容校验，但底层语料原地更换后摘要不变——断点续训会把「换过数据的源」误判为「没变」，这正是指纹要防的事故。没有可靠的底层身份，宁可让这路源不参与指纹校验（loader 视其为未钉内容），也不伪造确定性假象。这是「校验要么诚实、要么缺席」的原则。

</details>

**练习 3**：perception 的 `scalar_count` 到 joint 改名为 `count_numeric`，manifest 与代码如何避免这个改名叫裂配置？

<details><summary>参考答案</summary>

[vision_alignment_phases.py:L80](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment_phases.py#L80) 在查 manifest 时做了名字回映射（`count_numeric` → `scalar_count`）：manifest 的键保持准备期命名不变，改名只发生在配方层的源名字典里。这样同一份准备资产同时服务两个阶段，joint 的目标配比表（`ALIGNMENT_LOSS_TARGETS["joint"]` 用 `count_numeric` 键）与 manifest（`scalar_count` 键）各守各的命名空间，互不强制同步。

</details>

### 4.4 阶段源注册：三阶段源表、annotation_sampling="one" 与 Nemotron 前瞻

#### 4.4.1 概念说明

三个阶段需要的数据复杂度天差地别：bridge 只要两路 caption、perception 要八路感知源、joint 再加文本回放共十路。如果把全部数据适配器的 import 都放在一个模块里，bridge（只训连接器的轻量阶段）就得背上 FineVision、PixMo points、学术数据全部的导入与依赖。`vision_alignment_data.py` 的解法是**注册表模式**：

- `build_visual_sources(phase, ...)` 内置 bridge 的两路源，直接返回；
- perception/joint 的扩展构造器通过 `register_phase_sources(phase, builder)` 注册进 `_PHASE_SOURCE_EXTENSIONS` 字典；
- 注册发生在 `vision_alignment_phases.py` **被 import 时**（模块底部两句 `register_phase_sources` 调用）；
- 配方层只在「阶段 ≠ bridge」时才 import phases 模块（[vision_alignment.py:L878-L882](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L878-L882)）——bridge 路径永远不加载感知数据适配器。

阶段差异还体现在 document mode 上：`_build_datasets` 用 checkpoint 的 LM 配置检测 KDA 层（[vision_alignment.py:L453-L459](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L453-L459)），命中即对多标注源施加 `annotation_sampling="one"`（[L462-L468](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L462-L468)）——`getattr(source, "dataset", source)` 先解开 `MultimodalSourceConfig` 包装，再对带 `annotation_sampling` 字段的配置置 `"one"`。这些源的校准均值同时切换到 `ALIGNMENT_ONE_ANNOTATION_MEAN_LOSS_WEIGHTS`（少了一条分支，每例损失权重自然更小）。

最后，`nemotron_image.py` 属于**另一条战线**：CHANGELOG 的 Unreleased 段把它记为「stage-1 v7 视觉数据，为混合中训（mixed mid-training）而加」（[CHANGELOG.md:L12](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/CHANGELOG.md#L12)）——它尚未接入 Vision-Align 配方，是为后续「文本+视觉混合中训」准备的数据底座。

#### 4.4.2 核心流程

`_build_datasets` 的完整接线（[vision_alignment.py:L885-L970](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L885-L970)）：

```
replay = PretrainingReplayConfig(checkpoint, sequence_length, work_dir)
text   = replay.resolve_dataset()                  # 注意：混合的分词器配置来自这里
document_mode = checkpoint 的 LM 配置含 KDA 混合器？

分支 A（recipe.data=stage1_v3）:
  sources = build_stage1_v3_sources(phase, ...)    # Molmo2-Stage1 v3 全家桶（28 源）
  target_loss_mass = STAGE1_V3_LOSS_TARGETS（joint 把它们缩进 0.65 视觉份额）
  mean_loss_weight = STAGE1_V3_MEAN_LOSS_WEIGHTS（document mode 下）否则空（待校准）

分支 B（默认对齐数据）:
  sources = _visual_sources(phase, ...)            # bridge 内置 / perception,joint 注册扩展
  target_loss_mass = ALIGNMENT_LOSS_TARGETS[phase]
  mean_loss_weight = ALIGNMENT_MEAN_LOSS_WEIGHTS[phase]
  document_mode 时用 ALIGNMENT_ONE_ANNOTATION_MEAN_LOSS_WEIGHTS 覆盖多标注源

dataset = MultimodalMixtureConfig(
    tokenizer=text.tokenizer,                      # 预训练数据集配置里的分词器！
    tokenizer_revision=..., model_vocab_size=checkpoint["model"]["vocab_size"],
    sources=..., target_loss_mass=..., mean_loss_weight=...)

document_mode → _sample_one_annotation(dataset.sources)   # 多标注源每例只采一条
joint → text_validation_size 非零（默认 1024）时 replay.split="train"
        （扣留 validation_size 个窗口做 holdout，评测器用同配置的 validation split）
        dataset.sources["native_text_replay"] = replay；按源名排序
资产/分词器/序列长任一不符 → mean_loss_weight = {}（强制重校准）
joint 无 label mask → mean_loss_weight["native_text_replay"] = sequence_length - 1
validation = dataset.copy()；源换成 split="validation" 的视觉源；target 全 1.0、mean 清空
```

数据加载器层面（[vision_alignment.py:L989-L1017](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L989-L1017)）：`global_batch_size = 128 * sequence_length`，joint 期 `group_sequence_quotas={"text": 16, "vision": 112}`（L1014）；`source_groups` 由配置检查阶段自动推导——回放源归 `text`、其余归 `vision`（[L1379-L1385](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L1379-L1385)）。字段定义见 [mixture_data_loader.py:L107-L114](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixture_data_loader.py#L107-L114)。要特别区分两个**独立的旋钮**：配额 `{"text": 16, "vision": 112}` 数的是每个全局更新的 padded 序列条数（须为 DP size 的正倍数，DP=16 时每 rank 恰好 1 条文本 + 7 条视觉），而 `loss_group_weights = {"text": 0.35, "vision": 0.65}` 加权的是两组的**组内均值损失**（u11-l1 的 `_normalize_loss_groups` 负责兑现）。两组独立装箱、组内保留校准过的源采样；每个更新里两组都必须有正的监督质量，改动分组/配额/DP size 会使保存的 loader 状态失效（[docs/source/guides/vision_alignment.md:L240-L255](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/docs/source/guides/vision_alignment.md#L240-L255)）。

`annotation_sampling="one"` 的确定性采样（[pixmo_points.py:L88-L109](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/pixmo_points.py#L88-L109)）：`select_annotation(seed, index, epoch, count)` 用专属盐 `0x0A11` 派生独立随机流，`count==1` 直接返回 0，否则 `randint(count)`——**同一 (seed, row, epoch) 永远选中同一条标注**，不同 epoch 可以选中不同标注（等价于对多标注做无放回的多轮覆盖），且不干扰该行图像增强的随机流。PixMo points 在组装分支前应用（[L873-L876](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/pixmo_points.py#L873-L876)），CoSyn pointing 同理（[L1341-L1342](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/pixmo_points.py#L1341-L1342)）。字段语义见 [L633-L639](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/pixmo_points.py#L633-L639)：`"all"` 把每条标注打包成 sibling 分支（需要注意力掩码），`"one"` 只留一条（KDA 类只能隔离整文档的模型必需）。

Nemotron 数据的准备流程（`prepare_nemotron_subset`）：从 HF 拉取**钉定修订版**的子集 JSONL → `parse_conversation` 只收「单图、user/assistant 严格交替、图在首个 user 轮」的行 → 按 subset 类型清洗（caption 去客套开场白；reasoning 要求思维链标记恰好一对且收尾、答案非空）→ 按 `NEMOTRON_IMAGE_SOURCES` 声明的九种图像来源（S3 URL、tar、目录、sha256-parquet、远程 zip 内 PDF 渲染、RAVEN 拼图合成等）抓图 → 归一化到最长边 ≤1536 重编码 JPEG → 多进程写 parquet 分片 → `save_to_disk` + 去重 → 写 `BATCH_INDEX` 旁车。读取侧 `NemotronImageDataset` 优先走 `_IndexedArrow`（内存映射 + 只解码本行所在 record batch），无索引则退回 HF loader。

#### 4.4.3 源码精读

**① 注册表。** [vision_alignment_data.py:L200-L207](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment_data.py#L200-L207)：`_PHASE_SOURCE_EXTENSIONS` 是「阶段名 → 构造器」字典，`register_phase_sources` 一行写入；docstring 点明设计意图——bridge 路径永不导入感知数据适配器。[vision_alignment_phases.py:L96-L97](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment_phases.py#L96-L97) 在模块底部把 perception 与 joint 都注册到同一个 `extend_visual_sources`。

**② bridge 内置源与公共参数。** [vision_alignment_data.py:L160-L190](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment_data.py#L160-L190)：`common` dict 统一 `max_crops=8`、截断长、`loss_token_weighting="root_subsegments_root_tokens"`、`message_format="document"`、`seed=0`；两路 `PixMoCapDatasetConfig` 分别是 caption（`fixed_prompt="Description:"`）与 transcript（`require_transcript=True`，`fixed_prompt="Transcript:"`），都读同一份准备好的 caption 数据集（`pixmo-cap-content-disjoint-v1/dataset`），split 直接用物理 split、不包行选择——内容不相交的 train/validation 划分在数据准备期完成；bridge 到此直接返回。

**③ perception/joint 扩展。** [vision_alignment_phases.py:L42-L76](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment_phases.py#L42-L76)：在 bridge 两源之上 `sources.update` 加入——`pixmo_points_basic` / `pixmo_points_high_frequency`（`PixMoPointsDatasetConfig`，`both_mode="per_annotation"`、不开计数）、`cosyn_point`（`CoSynPointDatasetConfig`）、count 源（`PixMoCountDatasetConfig(mode="scalar_count", counting="both")`，perception 名 `scalar_count`、joint 名 `count_numeric`）、`ocr_document`（OCR 源名取自 manifest 的 `source_spec`）、`audited_alignment`（FineVision 物化路径与期望指纹全部取自 manifest 的 `source_spec`——准备期资产身份与运行期配置在此对接）。

**④ 三阶段源注册总表**（依据 [ALIGNMENT_LOSS_TARGETS](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment_data.py#L16-L39)、[build_visual_sources](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment_data.py#L135-L197) 与 [extend_visual_sources](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment_phases.py#L29-L93) 整理）：

| 阶段 | 源名 | 配置类（关键参数） | annotation 采样 | 行选择 | 目标损失质量 |
| --- | --- | --- | --- | --- | --- |
| bridge | `pixmo_caption` | `PixMoCapDatasetConfig(mode="caption")` | — | 无（裸配置） | 0.70 |
| bridge | `pixmo_transcript` | `PixMoCapDatasetConfig(mode="transcript", require_transcript=True)` | — | 无 | 0.30 |
| perception+joint | `pixmo_caption` | `PixMoCapDatasetConfig(mode="caption")` | — | 有（manifest 选择） | 0.45（perception）/ 0.28（joint） |
| perception+joint | `pixmo_transcript` | `PixMoCapDatasetConfig(mode="transcript", require_transcript=True)` | — | 有 | 0.20（perception）/ 0.12（joint） |
| perception+joint | `pixmo_points_basic` | `PixMoPointsDatasetConfig(kind="basic", counting=False)` | 默认 `all`；document mode 下 `one` | 有 | 0.10 / 0.05 |
| perception+joint | `pixmo_points_high_frequency` | `PixMoPointsDatasetConfig(kind="high_frequency", ...)` | 同上 | 有 | 0.02 / 0.01 |
| perception+joint | `cosyn_point` | `CoSynPointDatasetConfig` | 同上 | 有 | 0.03 / 0.02 |
| perception | `scalar_count`（joint 改名 `count_numeric`） | `PixMoCountDatasetConfig(mode="scalar_count", counting="both")` | 无此字段（单分支） | 有 | 0.05 / 0.04 |
| perception+joint | `ocr_document` | `VisionAlignmentOcrDocumentDatasetConfig(source_names=manifest 注入)` | —（每行单问单答） | 有 | 0.10 / 0.08 |
| perception+joint | `audited_alignment` | `VisionAlignmentAuditedAlignmentDatasetConfig(root/fingerprints=manifest 注入)` | —（单轮） | 有（物理 split 同为 train，靠 excluded 隔离） | 0.05 / 0.05 |
| joint | `native_text_replay` | `PretrainingReplayConfig(checkpoint=...)` | — | 无（split=train 自带扣留） | 0.35 |

（目标值取自 [ALIGNMENT_LOSS_TARGETS](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment_data.py#L16-L39)；「x / y」分别对应 perception 与 joint。）

**⑤ document mode 的数据侧配合。** [vision_alignment.py:L904-L928](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L904-L928)：检测 KDA → 换用单标注校准表 → `_sample_one_annotation` 改写源配置。指南 [L81-L85](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/docs/source/guides/vision_alignment.md#L81-L85) 明确点名受影响源：PixMo points 与 CoSyn pointing（其余源每例本就单分支）。

**⑥ stage-1 v3 备选数据。** [vision_alignment_data.py:L254-L382](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment_data.py#L254-L382) 的 `build_stage1_v3_sources` 复刻 Molmo2-Stage1 v3 配方的 28 个源（caption/pointing/ocr/academic/clocks 五组，分组表 [L214-L246](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment_data.py#L214-L246)），差异有三：document 布局、`loss_token_weighting="none"`（损失份额改由 `STAGE1_V3_LOSS_TARGETS` 承担）、caption/transcript 两条源共享同一份 image-disjoint 选择。joint 用它时把 28 源目标整体缩进 0.65 的视觉份额（[vision_alignment.py:L973-L986](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L973-L986)）。指南 [L201-L214](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/docs/source/guides/vision_alignment.md#L201-L214) 给出各源目标占比（caption 39.2% / pointing 12.6% / OCR 39.3% / academic 8.8% / clocks 0.08%）。

**⑦ Nemotron 家族。** [nemotron_image.py:L103-L133](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/nemotron_image.py#L103-L133) 的 `NEMOTRON_SUBSETS` 登记 10 个源：4 个 caption（openimages_1/2、cc3m、textcaps，`detailed_caption` / `text_caption` 标签）+ 6 个 reasoning（ecd 图表、deepvision 视觉逻辑、babyvision 早期感知、fintabnet/hopchain 多跳、raven 矩阵拼图），注释还列出**有意排除**的子集及原因（L129-L133）。发布版只带文本 JSONL，图像须从上游数据集抓取——`NEMOTRON_IMAGE_SOURCES`（[L652-L664](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/nemotron_image.py#L652-L664)）为每个子集声明取图途径。`NemotronImageDatasetConfig`（[L956-L990](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/nemotron_image.py#L956-L990)）默认 `message_format="qwen3"`、`loss_token_weighting="none"`——它面向 stage-1/混合中训的 chat 布局，而非对齐路径的 document 布局；prompt 前缀 `"{style}: "`（[L1026-L1045](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/nemotron_image.py#L1026-L1045)）。`BATCH_INDEX`（[L843-L849](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/nemotron_image.py#L843-L849)）解决 Weka 上逐消息扫描 Arrow 流文件的开销（无索引时 Open Images 一开要 21 分钟），CLI 支持 `--index-only` 为旧产物补索引（[L1048-L1077](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/nemotron_image.py#L1048-L1077)）。

#### 4.4.4 代码实践

**实践目标**：亲手产出「三阶段源注册表」并把混合加载的通路串起来（本讲综合实践的预热）。

**操作步骤**：

1. 打开 [vision_alignment_data.py:L16-L39](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment_data.py#L16-L39)，为三个阶段各列一份「源名 → 目标损失质量」表。
2. 对照 [build_visual_sources](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment_data.py#L135-L197) 与 [extend_visual_sources](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment_phases.py#L29-L93)，为每个源补全「配置类、关键参数、annotation 采样方式、有无行选择」四列，与上文 ④ 的总表互相校验。
3. 跟踪一个源从注册到被 loader 消费的完整路径，写成一串函数调用：`build_visual_sources` → `MultimodalMixtureConfig(sources=...)` → `build()` → `build_tokenizer()` → `build_sources()`（copy + 注入 token_ids + 逐源 build）→ `sampling_weights()`（\(p_i \propto t_i/m_i\)）→ `MultimodalDatasetMixture` → `MixtureDataLoader`。

**需要观察的现象**：第 3 步的调用链中，`PretrainingReplayConfig` 与视觉源配置在 `build_sources` 里被**完全同构地**处理（都只要求实现 `build(tokenizer)`）；`native_text_replay` 的 `build(tokenizer)` 会额外校验 eos/pad 一致（[pretraining_replay.py:L198-L203](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/pretraining_replay.py#L198-L203)）。

**预期结果**：一张三行阶段 ×（源名、配置类、annotation 采样、选择）的注册表 + 一条六步调用链。全部为源码阅读任务，不依赖运行环境；若想验证注册行为，可重跑 4.3.4 的 pytest 并在夹具里 print `sources` 的键序（**待本地验证**）。

#### 4.4.5 小练习与答案

**练习 1**：`register_phase_sources` 用「import 副作用」注册，为什么不让 `build_visual_sources` 直接 `from olmo_core.internal import vision_alignment_phases`？

<details><summary>参考答案</summary>

直接 import 会让 bridge 也背上 perception/joint 全部数据适配器的依赖——注册的意义就是**依赖隔离**：`vision_alignment_data.py` 的 docstring（[vision_alignment_phases.py:L1-L6](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment_phases.py#L1-L6)）明说 bridge 阶段用不到这里的任何适配器。配方层 `_visual_sources`（[vision_alignment.py:L878-L882](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L878-L882)）只在阶段非 bridge 时才 import，让轻量阶段（几百步、只训连接器）的启动路径干净。代价是「谁注册」不那么显式，所以有专门的回归测试锁住注册结果。

</details>

**练习 2**：`annotation_sampling="one"` 之后，为什么校准表也要跟着换（`ALIGNMENT_ONE_ANNOTATION_MEAN_LOSS_WEIGHTS`）？如果不换会怎样？

<details><summary>参考答案</summary>

`mean_loss_weight` 是「平均每例 `sum(loss_masks)`」。`"all"` 模式下一张图的 N 条标注打包成 N 个分支、每例损失权重 ≈ N 条答案的 token 数之和；`"one"` 只留一条，每例权重骤降（对照 [vision_alignment_data.py:L76-L91](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment_data.py#L76-L91)：如 `pixmo_points_basic` 从 33.5 降到 9.4）。采样概率 \(p_i \propto t_i/m_i\)：若沿用旧均值，\(m_i\) 虚高 → \(p_i\) 偏小 → 该源实际损失质量低于目标——多标注源会在 joint 配比里被系统性稀释。配方在 document mode 下同步换表（[vision_alignment.py:L916-L917](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L916-L917)），就是为了让「采多少例」与「每例多重」这对分子分母始终描述同一个数据形态。

</details>

**练习 3**：Nemotron 源的默认 `message_format="qwen3"` 与对齐源的 `"document"` 不同，这说明它服务的是哪条路径？如果将来混合中训要用 KDA 类 document-mode 模型，需要动哪里？

<details><summary>参考答案</summary>

`"qwen3"`（chat 模板布局）表明 Nemotron 源面向 stage-1 式的 chat 布局训练（Molmo2-Stage1 的消息形态），不是本次视觉对齐（document 布局）的一部分；CHANGELOG（[CHANGELOG.md:L12](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/CHANGELOG.md#L12)）也把它归入「stage-1 v7 混合中训数据」。`message_format` 是 `NemotronImageDatasetConfig` 的普通字段（[nemotron_image.py:L974-L976](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/nemotron_image.py#L974-L976)），说明它支持 `"document"` 取值；届时配方层只需在源配置上覆盖该字段（并处理多轮对话在 document 布局下的截断语义），数据集本身无需改写。

</details>

## 5. 综合实践

**任务**：为 OLMo 3.5 视觉对齐写一页「数据供给说明」，交付三份产出。

**产出 ①：PretrainingReplay 依赖清单。** 从 [pretraining_replay.py:L76-L247](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/pretraining_replay.py#L76-L247) 出发，写出从 checkpoint config 到可迭代 `PretrainingReplayDataset` 的全部依赖与失败模式。参考骨架：

| 依赖 | 用途 | 缺失/不符时的行为 |
| --- | --- | --- |
| `<checkpoint>/config.json` 的 `dataset` 段（或经 `pretraining_checkpoint` 祖链可达） | 还原预训练数据集配置 | `OLMoConfigurationError`，提示显式设置 |
| `<checkpoint>/data_paths.txt` | 固定展开后的路径顺序 | 不存在则按配置里的 mix/glob 重建（须与混合自洽） |
| `.npy` token 数组 | `build()` 后实际读取的数据 | prepare 阶段失败 |
| metadata / label_mask_paths 边车 | 逐路径元信息、损失遮蔽 | 与保存路径数不符 → fail-fast |
| 分词器 | 仅校验 eos/pad 一致 | 不一致 → `OLMoConfigurationError` |
| `work_dir` | prepare 缓存 | 可选 |

**产出 ②：三阶段源注册表。** 用 4.4.4 的方法独立整理 bridge/perception/joint 三张源表（源名、配置类、annotation 采样方式、行选择、目标损失质量），再与 4.4.3 ④ 的总表对答案，重点核对三个易错点：joint 的 count 源叫 `count_numeric` 而 manifest 键是 `scalar_count`；`native_text_replay` 只在 joint 出现且由 checkpoint 推断；bridge 两源不包 `MultimodalSourceConfig`（无行选择）。

**产出 ③：混合加载通路说明。** 对照 [alignment.py:L179-L350](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/alignment.py#L179-L350) 与 [vision_alignment.py:L885-L970](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L885-L970)，用 5-8 句话说明：源 Config 如何进入 `MultimodalMixtureConfig`、分词器与词表大小从哪里来（回放数据集配置与 checkpoint 的 model 段）、`target_loss_mass` 与 `mean_loss_weight` 如何经 \(p_i \propto t_i/m_i\) 变成采样概率、document mode 如何改写源与校准、joint 如何挂回放并推导 `text`/`vision` 两组的 `source_groups` 与 16/112 配额。

**验证方式**：产出 ①③ 为纯源码阅读；产出 ② 可用 `pytest -v src/test/internal/vision_alignment_phases_test.py`（CPU、无需数据）佐证注册行为，断言内容与你的表逐项对照。涉及运行的部分**待本地验证**。

## 6. 本讲小结

- **PretrainingReplay** 只凭一个 checkpoint 就能精确还原 joint 阶段的文本回放：沿 `pretraining_checkpoint` 祖链读 `config.json`、用 `data_paths.txt` 钉死路径顺序、不重新分词；无 mask 回放的 `mean_loss_weight` 恒为 \(L-1\)（8K 即 8191），可免校准。
- **感知数据源**把四个直接答案学术源拼成 `Question:/Answer:` 文档（OCR），把两个质量审计数据集按三重 ≥4 分过滤后拼接（audited alignment）；共识答案用 casefold 归一 + 首见平局顺序保证逐行确定。
- **provenance 选择**以图像为不相交单位：manifest 声明每个源的物理 split 与行选择文件，`MultimodalSourceConfig` 加载索引并与 excluded 选择做交集检查，`_SelectedDataset` 透传 epoch 并以「配置+底层指纹+索引字节」构造内容指纹——校验要么诚实、要么缺席。
- **阶段源注册**是依赖隔离的注册表模式：bridge 内置两路 caption 直接返回，perception/joint 由 phases 模块 import 时注册；配方层只在需要时 import，bridge 路径永不加载感知适配器。
- **document mode 的数据侧配合**是 `annotation_sampling="one"`：按 (seed, row, epoch) 从独立随机流确定性采一条标注，使 sibling 分支不存在；校准均值同步换表，配比才不失真。
- **Nemotron-Image-Training 家族**（10 源、qwen3 布局、带 BATCH_INDEX 直读旁车）是 stage-1 v7 为**混合中训**准备的数据底座，当前尚未接入对齐配方。

## 7. 下一步学习建议

下一讲（u11-l4）把本讲的所有数据源装进**流水线与配方**：`internal/vision_alignment.py` 的 `VisionAlignmentExperimentConfig` / `MULTIMODAL_OVERRIDES` 如何让对齐阶段只改差异、`vision_alignment_pipeline.py` 如何在 bridge→perception→joint 间做 checkpoint handoff、`src/scripts/train/Vision-Align.py` 的 `dry_run`/`launch` 子命令如何驱动一切。届时本讲的「源注册表」会变成配方文件的 `dataset.sources` 字段。

若想继续深挖数据层源码，建议按此顺序阅读：

1. [src/olmo_core/data/multimodal/mixture_data_loader.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixture_data_loader.py) —— `source_groups` / `group_sequence_quotas` 的完整实现（本讲只讲了配置面）。
2. [src/olmo_core/data/multimodal/finevision.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/finevision.py) —— audited alignment 背后的子数据集（质量列、严格标注扫描）。
3. [src/test/data/multimodal/annotation_sampling_test.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/annotation_sampling_test.py) —— `annotation_sampling="one"` 确定性的直接测试证据。
