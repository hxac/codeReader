# Molmo2 训练配方：epoch 感知的混合加载与 stage-2 SFT

## 1. 本讲目标

本讲是「高级主题」单元多模态部分的第三讲（加载与配方层）。学完后你应该能够：

1. 解释 `MixtureDataLoader` 的两种工作模式（默认 epoch 参考序 vs `continuous_stream`），以及「逐源 epoch（per-source epoch）」如何让 `get(index, epoch)` 协议支撑可复现、可断点续训的混合数据加载。
2. 画出混合加载的断点续训路径：cursor 状态（`refs_consumed` / `buffer_refs` / `packs_emitted`）、版本化的身份校验（v5 数据集内容指纹）、以及「重放已消费 pack」的旧路径。
3. 用 `mixture_weights.py` 的两条换算路线——按目标损失质量校准（`sampling_weights_from_loss_mass`）与 mm_olmo 的 SubMixture 展平（`compute_flat_mixture_weights`）——从混合配方算出每个源的采样概率。
4. 说明 `fs_cache.maybe_cache_env` 这种「环境变量开关的验证缓存」解决什么问题。
5. 说清 `MultimodalMixtureConfig.tokenizer_json_split` 的语义：为什么「同一词表、同一 ID」仍可能分词不同；`load_tokenizer_losslessly` 如何保证按 `tokenizer.json` 精确加载；`saved_tokenizer_json_split()` 如何让续训旧 run 时读回它当年用的分词方式。
6. 对照 `Molmo2-Stage1.py` 与 `Molmo2-Stage2.py`，列出 SFT 阶段在数据混合（image-only-v9、多图数据集、`sft_demo` 模式）、优化器分组、学习率、精度与激活检查点上的差异，并用内部脚本 CLI（`dry_run` / `launch` / `train`）驱动它们。

## 2. 前置知识

阅读本讲前，建议先回忆以下内容（本讲直接承接，不再重复展开）：

- **u10-l3（视觉组件）与 u10-l4（多模态数据管线）**：多模态样本是「图像张量 + token 序列」逐实例产生的；`encode_sft_example` 装配样本、`truncate_example` 截断、打包（packing）与 `MultimodalCollator` 拼装 batch；消息布局有 `qwen3`（chat 模板）与 `document`（EOS 文档边界）两种。本讲的 loader 正是站在这些组件之上的「多源混合 + 断点续训」层。
- **u9-l2（内部脚本 CLI）**：`src/scripts/train/` 下的脚本用子命令切换身份——`dry_run` 打印最终配置、`launch` 提交 Beaker、`train` 由 torchrun 拉起训练；环境准备分 `prepare_cli_environment` 与 `prepare_training_environment` 两层。
- **u6-l4（Checkpoint）**：`state_dict` / `load_state_dict` 是可恢复组件的统一接口；数据加载器作为 `Stateful` 组件随 checkpoint 一起保存恢复。
- **u2-l1 / u2-l2（Config 体系）**：`@dataclass` + `Config` 基类、`Registrable` 注册（`DataLoaderConfig.register("multimodal_mixture")`）。

几个本讲反复用到的术语：

- **map-style dataset**：像字典一样可随机访问的数据集（`__getitem__(index)` → 一个样本 dict）。多模态数据集额外实现 `get(index, epoch)`——同一行在不同 epoch 可以有不同的增广结果。
- **mm_olmo**：Molmo2 模型最初的训练代码库。OLMo-core 的多模态加载层多处强调与它 **parity（对齐复现）**——即同一 seed 下产生完全相同的样本流。
- **token 批次**：Trainer 按 token 计数；一个 batch 是 `instances × pad_sequence_length` 个位置。
- **Weka**：AI2 内部文件系统，PixMo 等数据集与 checkpoint 都在其上；本讲的多数真实数据源外部读者拿不到，因此代码实践会区分「纯 CPU 可跑」与「需要内部数据/凭证」。

## 3. 本讲源码地图

| 文件 | 作用 |
| --- | --- |
| [src/olmo_core/data/multimodal/mixture_data_loader.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixture_data_loader.py) | 按权重混合多源的 `MixtureDataLoader` / `MixtureDataLoaderConfig`：逐源 epoch、打包、断点续训、数据错误容忍、分组配额 |
| [src/olmo_core/data/multimodal/alignment.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/alignment.py) | `MultimodalMixtureConfig` / `MultimodalSourceConfig` / `MultimodalDatasetMixture`：命名源 + 行选择 + 损失质量校准 + 分词器加载（含 `tokenizer_json_split`） |
| [src/olmo_core/data/multimodal/mixture_weights.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixture_weights.py) | 采样权重换算：`sampling_weights_from_loss_mass`（损失质量校准）与 `SubMixture` 展平（mm_olmo 配方数学） |
| [src/olmo_core/data/multimodal/fs_cache.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/fs_cache.py) | `maybe_cache_env`：环境变量指定缓存目录的函数结果缓存装饰器 |
| [src/olmo_core/data/multimodal/mixtures/image_only_v9.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixtures/image_only_v9.py) | stage-2 的 image-only-v9 混合注册表：4 个子混合、32 个源、渐进验证梯度、惰性构建 |
| [src/scripts/train/Molmo2-Stage1.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/train/Molmo2-Stage1.py) | stage-1 caption 预训练配方（caption + pointing + NLP [+ OCR/academic/clocks]） |
| [src/scripts/train/Molmo2-Stage2.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/train/Molmo2-Stage2.py) | stage-2 SFT 配方（image-only-v9，16k 打包，从 stage-1 checkpoint 取权重） |
| [src/olmo_core/nn/hf/tokenizer.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/tokenizer.py) | `load_tokenizer_losslessly`：按 `tokenizer.json` 精确加载分词器并验证后端语义不变 |
| 辅助阅读 | [src/olmo_core/data/multimodal/rng.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/rng.py)（`make_random_state`）、[src/olmo_core/data/multimodal/sft_common.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/sft_common.py)（`EpochSeededExamples`）、[src/olmo_core/data/multimodal/pixmo_cap.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/pixmo_cap.py)（`sft_demo` 模式）、[src/olmo_core/data/multimodal/multi_image_datasets.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/multi_image_datasets.py)（多图数据集） |

## 4. 核心概念与源码讲解

### 4.1 mixture_data_loader：按权重混合多源、逐源 epoch 的可恢复加载

#### 4.1.1 概念说明

`MixtureDataLoader` 是 Molmo2 stage-1/stage-2 与视觉对齐训练共用的混合数据加载器：把若干个 map-style 多模态数据集按权重交织成一条样本流，交给打包器（u10-l4）装成定长序列，再由 `MultimodalCollator` 拼成 batch。它要解决四个问题：

1. **加权混合**：每个 epoch 按权重多项式抽取「下一个样本来自哪个源」，各源贡献约等于其权重的样本比例。
2. **逐源 epoch**：小源会比大源先「用完」。与其全局统一 epoch，不如让**每个源拥有自己的 epoch 计数**——源 \(s\) 被抽中 \(c_s\) 次后，它的 epoch 就是 \(\lfloor c_s / N_s \rfloor\)（\(N_s\) 是该源行数）。这既是 mm_olmo 的行为，也让 `get(index, epoch)` 的「样本内抽样随 epoch 轮换」（u10-l4 的 `EpochSeededExamples`）有了确定的轮换坐标。
3. **可复现 + 可断点续训**：同 seed 下样本流逐位确定；训练中断后能从 checkpoint 恢复到「正在消费的那一条样本」，而不是从 epoch 头重开。
4. **抗坏数据**：个别行解码失败时跳过并计数，超过容忍度才报错终止。

它有两种模式（构造参数 `continuous_stream`）：

- **默认模式（epoch 参考序）**：`reshuffle(epoch)` 预先生成整个 epoch 的引用（`ExampleRef`）列表 `_order`，迭代时按 DP rank 切片消费。Molmo2-Stage1/Stage2 脚本用的就是这种模式。
- **`continuous_stream=True`（Molmo2 连续流模式）**：不设人为 epoch 边界，样本引用由 RNG 流即时推导，配合**可精确续训的缓冲打包器**（cursor + buffer 全量入 checkpoint）。视觉对齐流水线（u11）用这种模式，且要求 `pack=True`、正的 `pack_buffer_size` 和 `pack_max_crops`。

#### 4.1.2 核心流程

**初始化（两条路线都走）**：

1. 权重归一化为 float64 后，再 cast 成 float32 作为采样权重——这不是随手写的：mm_olmo 的 `IterableDatasetMixture` 正是用 float32 归一化率做多项式抽源，dtype 不同会改变抽源边界，破坏 parity（见 [mixture_data_loader.py:L410-L418](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixture_data_loader.py#L410-L418)，中文注释里写明了原因）。
2. 若 `continuous_stream`，为每个源计算**内容指纹**（`content_fingerprint` 或旧名 `fingerprint`），供续训时校验「数据没变」。

**每 epoch 的 `reshuffle(epoch)`**（[L610-L654](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixture_data_loader.py#L610-L654)）：

1. 先对每个数据集调用 `set_epoch(epoch)`——源内部「每例抽一个子集」式的增广必须随 epoch 轮换，否则每个 epoch 重抽同一批、池子里其余部分永远训不到。
2. 默认模式：`RandomState(seed + epoch)` 一次性抽出 `n` 个槽位的源选择 `rng.choice(n_sources, size=n, p=weights)`；每个源维护自己的洗牌置换，抽空即重新洗牌（覆盖被抽次数多于自身行数的源）；产出的 `_order` 是 `(src_idx, example_idx, 0)` 三元组列表——注意默认模式的引用 source_epoch 恒为 0。
3. `continuous_stream` 模式：`self._order = None`，引用流改为迭代时推导。

**迭代与加载**（`_iter_example_batches`，[L696-L738](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixture_data_loader.py#L696-L738)）：

- **默认 + 打包**：`_order` 按 `dp_rank::dp_world_size` 切出本 rank 的引用，`_pack_stream` 送入 `iter_dynamic_packs`（2D 背包：token + image crops 双约束）或 `iter_packs`（next-fit，无 crop 预算时）。**续训 = 重放**：先 `next()` 掉 `batches_processed × rank_instances` 个已消费 pack（[L727-L728](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixture_data_loader.py#L727-L728)）。
- **默认 + 不打包**：直接按 batch 切全局顺序，续训从 `batches_processed` 处继续切片。
- **连续流**：`_rank_refs_from_cursor(refs_consumed)` 推导引用（见下），`_BufferedPackingIterator` 打包；若 checkpoint 里没有 cursor 状态（旧版本），打警告后重放 `batches_processed × rank_instances` 个 pack。

**连续流的引用推导**（`_rank_refs_from_cursor`，[L756-L806](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixture_data_loader.py#L756-L806)）——这是「逐源 epoch」的心脏：

1. `RandomState(self.seed)` **只播种一次**（整个 run 一条 RNG 流，不设 epoch 边界）。
2. 续训时以 100 万一批的向量化 `rng.choice` **快进**到全局游标 `dp_rank + refs_consumed × dp_world_size`（本 rank 只消费每个全局窗口的第 0 个槽位，其余槽位属于其他 rank 但必须同样推进 RNG）。批量 choice 与逐次 choice 对 MT19937 逐位等价，所以快进不改变后续流。
3. 对每个被选中的源 \(s\)：累计被选中次数 \(c_s\)，则

\[ e_s = \left\lfloor \frac{c_s}{N_s} \right\rfloor \quad(\text{源 epoch}), \qquad j_s = c_s \bmod N_s \quad(\text{epoch 内位置}) \]

   该源第 \(e_s\) 个 epoch 的行序是 `make_random_state(seed, e_s, 1)` 洗牌的 `arange(N_s)`（用 `SeedSequence` 的 spawn_key 派生独立 RNG 流），取 `shuffled_order[j_s]`。置换按源 epoch 惰性重建并缓存。
4. 加载：`dataset.get(example_idx, source_epoch)`；数据集没有 `get` 时退回 `dataset[example_idx]`（[L740-L747](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixture_data_loader.py#L740-L747)）。

**断点续训的状态**（`state_dict` / `load_state_dict`，[L1071-L1095](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixture_data_loader.py#L1071-L1095) 与 [L1117-L1152](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixture_data_loader.py#L1117-L1152)）：保存 `batches_processed` / `epoch` / `seed` / 两个错误计数，连续流模式下还保存打包器的完整 cursor 状态 `{refs_consumed, buffer_refs, packs_emitted}`。恢复时 `_build_buffered_packer`（[L897-L994](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixture_data_loader.py#L897-L994)）做三重校验：

- **身份校验**：状态里记录的 seed、dp 维度、序列长度、打包参数、数据集大小/名字/权重必须与当前配置完全一致，版本 5 起还要校验**数据集内容指纹**（源内容变了就拒绝续训，[L933-L949](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixture_data_loader.py#L933-L949)）。
- **一致性校验**：`packs_emitted` 必须等于 `batches_processed × rank_instances`，防止状态与游标错位。
- **buffer 可重载**：保存的每个缓冲引用必须仍能加载成功，否则报错——精确续训要求「正在打包窗口里的样本」原样回来。

**数据错误容忍**（`_handle_data_error`，[L808-L835](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixture_data_loader.py#L808-L835)）：连续 `max_consecutive_data_errors`（默认 10）次或累计 `max_total_data_errors`（默认 1000）次失败即终止；单次失败跳过并在引用序上计数（预取线程不改计数，保证续训确定性）。注意视觉对齐配方把这两个容忍度都设成了 0（见 4.5.3）。

**分组配额**（`source_groups` + `group_sequence_quotas`，[L107-L115](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixture_data_loader.py#L107-L115)）：把源划成若干组、每组在每个优化步 batch 里占固定数量的「padded 序列槽位」，collate 出的 batch 附带 `loss_group_names`。这是「曝光配额」而非损失权重——它是 u11-l1 文本/视觉分组损失（joint 阶段 16 条文本 + 112 条视觉序列）的载具，本讲先知道它是 loader 的一个可组合维度即可。

#### 4.1.3 源码精读

**配置注册与字段**——`MixtureDataLoaderConfig` 以注册名 `multimodal_mixture` 挂进 `DataLoaderConfig` 的多态体系（u2-l2），一个配置类同时表达两种模式：

- [mixture_data_loader.py:L70-L115](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixture_data_loader.py#L70-L115)：`@DataLoaderConfig.register("multimodal_mixture")` 装饰的 dataclass；`global_batch_size`/`sequence_length` 以 token 计；`continuous_stream` 字段的 docstring 写明它需要打包器配合并支持精确续训。
- [mixture_data_loader.py:L117-L178](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixture_data_loader.py#L117-L178)：`build()` 接收 `MultimodalDatasetMixture`（由 4.4 的 `MultimodalMixtureConfig.build()` 产出）和 DP 进程组，校验 `global_batch_size` 必须是 `sequence_length × dp_world_size` 的正倍数，并从数据集侧取 pad token 与 `<im_patch>` token ID 组装 collator。

**可续训的打包器状态**——`_BufferedPackingIterator` 是「有状态版」2D 背包打包器：缓冲未选中的样本、按 buffer 顺序发出 pack（与 mm_olmo 的 DynamicSolver 一致）：

- [mixture_data_loader.py:L224-L294](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixture_data_loader.py#L224-L294)：`__next__` 里先判断「单样本已到 token 容量或超过 crop 上限」则独占一个 pack（[L251-L262](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixture_data_loader.py#L251-L262)）；缓冲满后用 `_select_buffered_pack_indices` 选出一组样本打包并从缓冲移除（[L267-L284](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixture_data_loader.py#L267-L284)）。
- [mixture_data_loader.py:L286-L291](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixture_data_loader.py#L286-L291)：`state_dict()` 只存三个数——`refs_consumed`（样本流游标）、`buffer_refs`（缓冲里还留着的引用）、`packs_emitted`。恢复时引用对应的样本**重新加载**而不是缓存样本本身，所以状态极小且跨进程有效。

**引用流的消费顺序**——`_OrderedExampleStream` 保证「按引用顺序计数」：

- [mixture_data_loader.py:L181-L221](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixture_data_loader.py#L181-L221)：线程池预取是有意**排除**在游标之外的——只在结果被按序消费时 `refs_consumed += 1`，这样 checkpoint 恢复到的正是「这条样本」而不是「预取窗口里的某条」。

**逐源 epoch 的样本侧配合**——`EpochSeededExamples` mixin（u10-l4 已见）定义了 `get(index, epoch)` 契约：

- [sft_common.py:L120-L162](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/sft_common.py#L120-L162)：`set_epoch` 由 loader 在 `reshuffle` 时调用；`get` 则「按调用接收 epoch」——连续流 loader 给每个源传它自己的 epoch，多线程不会在共享 epoch 上竞争；行内 RNG 由 `make_random_state` 派生（[rng.py:L10-L19](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/rng.py#L10-L19)：`SeedSequence(seed, spawn_key=seeds)` 哈希出独立流）。

**一个纯 CPU 的行为证据**——测试用 2 行的假数据集直接观察逐源 epoch 的推进（每抽中 2 次进位一个 epoch）：

- [multimodal_data_test.py:L184-L205](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/multimodal_data_test.py#L184-L205)：`N=2` 的单源 loader，`_rank_refs_from_cursor` 产出的 source_epoch 序列恰为 `[0, 0, 1, 1, 2, 2]`，且数据集收到的 `get(i, epoch)` 请求与之逐一对应。
- [multimodal_data_test.py:L413-L450](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/multimodal_data_test.py#L413-L450)：中途保存 `state_dict()`，恢复到新 loader（甚至换预取线程数 0↔4）后，下一个 batch 的 `input_ids`/`example_ids`/`loss_masks`/`position_ids` 与不中断时**逐位相等**。
- [multimodal_data_test.py:L452-L499](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/multimodal_data_test.py#L452-L499)：把某源的内容指纹从 `content-a` 改成 `content-b` 后加载旧状态，恢复迭代即抛出 `dataset content fingerprint changed`——v5 指纹校验是硬性的。

#### 4.1.4 代码实践

**实践目标**：在纯 CPU 上亲手验证「epoch 中途保存、恢复后样本流逐位一致」与「逐源 epoch 的推进」。

**操作步骤**（示例代码，仿照 [multimodal_data_test.py:L413-L450](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/multimodal_data_test.py#L413-L450) 的写法，只需 numpy/torch + 已安装的 olmo_core）：

```python
# resume_probe.py —— 示例代码（非项目文件）：验证 MixtureDataLoader 的精确续训
import tempfile
import numpy as np
from olmo_core.data.multimodal import MixtureDataLoader, MultimodalCollatorConfig

SEQ = 8  # 与仓库测试一致的迷你序列长度

class FakeDataset:
    """文本-only 假数据集：实现 get(index, epoch)，行内容随 epoch 变化。"""
    def __init__(self, n, tag):
        self.n, self.tag = n, tag
    def __len__(self):
        return self.n
    def get(self, i, epoch=0):
        L = 6
        ids = np.full(L, self.tag + i + 1000 * epoch, dtype=np.int64)
        return dict(
            input_ids=ids, labels=ids.copy(),
            loss_masks=np.ones(L, dtype=np.float32),
            position_ids=np.arange(L, dtype=np.int64),
            token_type_ids=np.zeros(L, dtype=np.int64),
            images=np.zeros((0, 729, 14 * 14 * 3), dtype=np.float32),
            pooled_patches_idx=np.full((0, 4), -1, dtype=np.int64),
        )

datasets = [FakeDataset(200, 10), FakeDataset(100, 20)]
collator = MultimodalCollatorConfig(pad_token_id=0, pad_sequence_length=SEQ).build()

def build_loader(work_dir):
    return MixtureDataLoader(
        datasets, [0.5, 0.5], collator,
        work_dir=str(work_dir), global_batch_size=2 * SEQ, seed=17,
        pack=True, pack_max_crops=1, pack_buffer_size=4,
        continuous_stream=True,   # 连续流模式：走 cursor 精确续训路径
    )

with tempfile.TemporaryDirectory() as tmp:
    original = build_loader(tmp + "/original")
    original.reshuffle(epoch=3)
    it = iter(original)
    next(it)                      # 消费 1 个 batch（训练在这里“被打断”）
    state = original.state_dict()  # epoch 中途保存
    print("cursor:", state["packing_state"]["refs_consumed"],
          "packs:", state["packing_state"]["packs_emitted"])
    expected = next(it)           # 不中断时的下一个 batch
    it.close()

    restored = build_loader(tmp + "/restored")
    restored.load_state_dict(state)
    restored.reshuffle()
    actual = next(iter(restored))

    for key in ("input_ids", "example_ids", "loss_masks", "position_ids"):
        np.testing.assert_array_equal(actual[key], expected[key])
print("resume exact: OK")
```

**需要观察的现象**：

1. `state["packing_state"]` 里有 `refs_consumed`、`buffer_refs`、`packs_emitted` 三个键，且 `packs_emitted == batches_processed × rank_instances`。
2. 恢复后的 batch 与不中断时的 batch 完全一致（断言通过）。
3. 把 `continuous_stream=True` 改成 `False`（其余参数不动，`pack=True` 保留），重新运行：此时 `state["packing_state"]` 键消失（非连续流模式不保存打包器 cursor），续训改走「重放已消费 pack」路径——行为仍正确，但机制不同（见 4.1.2 的两条续训路径）。

**预期结果**：打印 `resume exact: OK`。若把某个数据集换成内容不同的实例再加载旧 state（模拟数据集被改动），迭代时应抛出 `OLMoConfigurationError`（指纹校验失败）。本实践在无 GPU 机器上可完整运行；如果你改动了参数导致无法运行，请对照源码逐项排查后再试，结果**待本地验证**。

#### 4.1.5 小练习与答案

**练习 1**：为什么默认（epoch 参考序）模式的 `ExampleRef` 里 source_epoch 恒为 0，而连续流模式会增长？这会导致两种模式在样本增广上有什么差别？

**参考答案**：默认模式用 `dataset[index]` 加载（`_try_load_example` 中 `continuous_stream=False` 时不查 `get`），样本内增广由 `set_epoch(epoch)` 设置的「共享 epoch」驱动，每个 OLMo-core epoch 轮换一次；连续流模式没有全局 epoch 边界（`total_batches` 为 `None`，[L588-L601](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixture_data_loader.py#L588-L601)），每个源按自己被抽中的次数独立进位 epoch，并通过 `get(index, source_epoch)` 显式传入——小源轮换得快、大源轮换得慢，各源互不干扰。

**练习 2**：续训时为什么 `packs_emitted` 必须严格等于 `batches_processed × rank_instances`，而不是只校验 `refs_consumed`？

**参考答案**：`refs_consumed` 只记录「打包器吞了多少样本」，`packs_emitted` 记录「吐出了多少个 pack」；一个 batch 恰好消费 `rank_instances` 个 pack。两者由打包决策（数据相关）连接而非固定比例，若 checkpoint 只存其一，另一者无法推导。校验相等能发现「状态来自另一个 batch 节奏不同的 run」这类配置错位（[L962-L968](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixture_data_loader.py#L962-L968)）。

**练习 3**：`group_sequence_quotas` 的注释说它是「exposure quotas, not supervised-token or loss-weight fractions」。这两者为什么必须区分？

**参考答案**：序列槽位配额只控制「每个 batch 里各组占几条 16k 序列」，而每条序列里有多少受监督 token、每个 token 的 loss 权重是多少，由数据侧的 `loss_masks` 决定，两组完全不可通约。分组损失的加权归一化（u11-l1 的 text 0.35 / vision 0.65）发生在训练模块的损失计算里，靠 batch 里的 `loss_group_names` 找到每条序列的组别——loader 只负责把曝光比例钉死。

### 4.2 mixture_weights：从混合配方到采样概率的两条换算路线

#### 4.2.1 概念说明

「混合配方的权重」有两种完全不同的写法，`mixture_weights.py` 各提供一条换算路线：

1. **目标损失质量（loss mass）路线**：配方写的是「我希望每个源贡献多少比例的**受监督 loss**」，但 loader 抽的是**样本**。每例的受监督 token 数因源而异（长答案的 QA 源远多于简短指向源），所以需要一个校准换算。这条路线服务于 `MultimodalMixtureConfig`（对齐训练的混合，u11-l3）。
2. **SubMixture 展平路线**：mm_olmo 的配方写法——源分属若干「子混合组」，每组一个组率，组内再按「规模因子」分摊。stage-2 的 image-only-v9 正是这种表。

#### 4.2.2 核心流程

**路线一：损失质量校准**。设源 \(i\) 的目标损失质量为 \(t_i\)、每例平均 loss 权重和为 \(m_i\)（即 `sum(loss_masks)` 的期望）。若以概率 \(p_i\) 抽样，源 \(i\) 贡献的期望损失质量是 \(p_i m_i\)。要让它正比于 \(t_i\)：

\[ p_i \;\propto\; \frac{t_i}{m_i}, \qquad p_i = \frac{t_i / m_i}{\sum_j t_j / m_j} \]

直觉：一个「每例监督 token 特别多」的源（\(m_i\) 大），少抽几例也能贡献同样的损失质量。\(m_i\) 用 `estimate_mean_loss_weights` 从每个源有界抽样（默认每源 128 例、seed 固定、epoch 0 格式化）来测量。

**路线二：SubMixture 展平**。组 \(g\) 的率为 \(r_g\)，组内源 \(s\) 的规模因子 \(f_s\) 由 `_dataset_size_factor` 给出（[L84-L92](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixture_weights.py#L84-L92)）：

- `root_size_factor=0` → \(f_s = 1\)（组内均分）；
- `None`（默认）→ \(f_s = \sqrt{N_s}\)（sqrt(size)，mm_olmo 默认）；
- \(0 < \rho < 1\) → \(f_s = \sqrt{N_s \rho}\)；
- \(\rho \ge 1\) → \(f_s = \sqrt{\rho}\)（**固定上限**：不管源多大都按「假装它有 \(\rho\) 行」计权——image-only-v9 用它压制巨型源，如 `pixmo_cap` 的 `root_size_factor=100_000`）。

若源还带 `sampling_rate`，先乘上。源的全局率为

\[ w_s \;=\; r_g \cdot \frac{f_s}{\sum_{s' \in g} f_{s'}}, \qquad \text{最后归一化 } p_s = \frac{w_s}{\sum_{s'} w_{s'}} \]

一个精妙的性质（stage-2 依赖它）：某源的率只依赖「本组内各源的相对规模因子」，其他组的规模在归一化中**相互抵消**——所以取子集（只启用部分源）后重归一化，幸存组内部的相对比例不变。这允许 `build_image_only_v9_mixture` 只打开包含目标源的组就能算出正确权重（见 4.5.2）。

#### 4.2.3 源码精读

- [mixture_weights.py:L20-L65](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixture_weights.py#L20-L65)：`sampling_weights_from_loss_mass`。先校验两个映射非空、同键集、全部有限且严格正（对 NaN/Inf/负数一律拒绝）；分别归一化后按 \(t_i/m_i\) 再归一化。docstring 用数学记号写明了公式，并声明返回「按 target 映射的键序」。
- [alignment.py:L288-L291](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/alignment.py#L288-L291)：`MultimodalMixtureConfig.sampling_weights()` 就是它的一行委托——`target_loss_mass`（想要的目标）+ `mean_loss_weight`（测量到的均值）→ 采样概率。
- [alignment.py:L293-L328](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/alignment.py#L293-L328)：`estimate_mean_loss_weights`——每个源用 `default_rng(seed).choice(..., replace=False)` 抽不重复行，逐例 `get(index, 0)` 后累加 `loss_masks` 求均值；任何一例非有限或非正立即报错（说明该源数据有问题，不该静默校准）。
- [mixture_weights.py:L68-L81](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixture_weights.py#L68-L81)：`DatasetSource`（名字 + 四个可选调节项）与 `SubMixture`（组名 + 组率 + 成员）——纯数据类，是 mm_olmo 配方表的直接移植。
- [mixture_weights.py:L95-L114](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixture_weights.py#L95-L114)：`compute_flat_mixture_weights` 按上面的两级公式展平，返回 `(name, 全局率)` 对，最后整体归一化。
- 校准正确性的测试证据：[alignment_test.py:L63-L76](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/alignment_test.py#L63-L76)——`target {z:0.75, a:0.25}`、`means {z:3.0, a:1.0}` 换算出的采样概率恰为 `[0.5, 0.5]`（\(0.75/3 = 0.25\) 与 \(0.25/1 = 0.25\) 相等）；[mixture_weights_test.py:L1-L14](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/mixture_weights_test.py#L1-L14) 验证键序保持、输入不被修改、和为 1。

#### 4.2.4 代码实践

**实践目标**：不碰任何真实数据，在纯 Python 里把两条换算路线各算一遍，建立对公式的手感。

**操作步骤**（示例代码）：

```python
from olmo_core.data.multimodal.mixture_weights import (
    SubMixture, DatasetSource, compute_flat_mixture_weights,
    sampling_weights_from_loss_mass,
)

# 路线一：损失质量校准
targets = {"text": 7.0, "caption": 2.0, "count": 1.0}
means = {"count": 5.0, "text": 10.0, "caption": 4.0}
print(sampling_weights_from_loss_mass(targets, means))
# 期望 {'text': 0.5, 'caption': 5/14, 'count': 1/7}

# 路线二：SubMixture 展平（模拟 image-only-v9 的结构）
groups = [
    SubMixture("demo", 0.25, [DatasetSource("a"), DatasetSource("b", root_size_factor=100_000)]),
    SubMixture("nlp", 0.166, [DatasetSource("tulu")]),
]
lengths = {"a": 10_000, "b": 40_000, "tulu": 900_000}
flat = compute_flat_mixture_weights(groups, lengths)
for name, w in flat:
    print(f"{name}: {w:.4f}")
```

**需要观察的现象**：路线一里 text 的概率最高（目标 7.0 但每例很「贵」，除以 10 后仍是最大项）；路线二里 `b` 虽有 40k 行，但因 `root_size_factor=100_000` 被按 \(\sqrt{10^5}\) 计权，与 \(\sqrt{10^4}\) 的 `a` 在组内约为 \( \sqrt{10} : 1 \) 之比。

**预期结果**：与上面注释/手算一致。也可直接运行仓库测试对照：`pytest -v src/test/data/multimodal/mixture_weights_test.py`（纯 CPU，无数据依赖）。运行结果**待本地验证**。

#### 4.2.5 小练习与答案

**练习 1**：如果直接把 `target_loss_mass` 当采样概率用（不做 \(t_i/m_i\) 换算），长答案源与短答案源的实际损失贡献会怎样偏斜？

**参考答案**：每例监督 token 多的源（\(m_i\) 大）会在同样样本数下贡献更多 loss token，实际损失质量被放大 \(m_i\) 倍——配方写的 30% 可能实际占 60%+。校准换算正是为了抵消这个放大。

**练习 2**：`root_size_factor` 为什么设计成「`None` 与数值语义不同」而不是「默认 1」？

**参考答案**：`None` 表示「跟随真实规模 \(\sqrt{N_s}\)」（mm_olmo 默认行为）；而显式数值是「钉住」计权规模：\(\rho \ge 1\) 时因子恒为 \(\sqrt{\rho}\) 与 \(N_s\) 无关。若默认是 1（均分），既有配方里所有不带该字段的源的行为都会变——`None` 与 `0`/数值三档语义分别是「sqrt(size)」「均分」「固定规模」，互不覆盖（[L84-L92](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixture_weights.py#L84-L92)）。

### 4.3 fs_cache：环境变量开关的验证缓存

#### 4.3.1 概念说明

多模态数据源在打开时要做昂贵的**验证**工作——例如对 weka 上的 parquet 分片逐文件计算 SHA-256、比对清单。这类验证满足三个特征：参数（路径 + 期望摘要）确定、结果只依赖文件内容、失败代价大（整轮启动重来）。`maybe_cache_env` 把这类「函数调用 → 结果」缓存在磁盘上，但缓存的**总开关交给环境变量**：变量未设置就完全不缓存，函数照常执行。

为什么不用全库已有的 `olmo_core.fs_cache.maybe_cache`？因为后者读的是全局 `OLMO_CORE_FS_CACHE_DIR`——如果数据源的验证缓存挂在那里，开全局缓存会连带缓存其它所有 `maybe_cache` 调用。独立环境变量让「只缓存验证结果」成为可能（[fs_cache.py:L1-L6](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/fs_cache.py#L1-L6) 的模块 docstring 正是这么解释的）。

#### 4.3.2 核心流程

装饰后的函数每次被调用时：

1. 读环境变量；未设置（或 `condition` 谓词否决）→ 直接执行原函数，零开销旁路。
2. 以 `函数限定名 + (args, kwargs) 的确定性哈希` 构造缓存键。
3. `FileLock` 加锁后查缓存文件；命中则 `pickle.load` 返回。
4. 未命中则执行原函数，结果写入同目录临时文件、`fdatasync` 落盘、原子 `replace` 到目标路径——崩溃中途不会留下半截缓存被当成有效结果读走。

#### 4.3.3 源码精读

- [fs_cache.py:L28-L76](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/fs_cache.py#L28-L76)：`maybe_cache_env` 全文。注意几个工程细节：锁文件与结果文件同键（[L52](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/fs_cache.py#L52) 的 `FileLock`）；Linux 上 `fdatasync` 后才 `replace`（[L65-L68](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/fs_cache.py#L65-L68)）；`finally` 里清理残留临时文件。
- 真实用户：[finevision.py:L106-L116](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/finevision.py#L106-L116)——FineVision 源的 `_verify_file` 被 `@maybe_cache_env("OLMO_CORE_DATA_VERIFICATION_CACHE_DIR")` 装饰：对每个文件做两次 stat（校验前后文件身份未变）+ SHA-256 比对。第一次运行慢、之后命中缓存秒过。
- 参数与结果的可序列化要求写在 docstring 里（参数须 JSON 可序列化、结果须可 pickle），因为缓存键和值都依赖它。

#### 4.3.4 代码实践

**实践目标**：观察「环境变量开关缓存」的行为差异。

**操作步骤**（示例代码）：

```python
# cache_probe.py —— 示例代码（非项目文件）
import os, time, tempfile
from olmo_core.data.multimodal.fs_cache import maybe_cache_env

@maybe_cache_env("MY_PROBE_CACHE_DIR")
def slow_verify(path: str, digest: str) -> str:
    time.sleep(0.3)                      # 模拟一次昂贵的校验
    return f"verified {path} as {digest}"

tmp = tempfile.mkdtemp()
os.environ["MY_PROBE_CACHE_DIR"] = tmp
t0 = time.time(); slow_verify("a.parquet", "deadbeef"); t1 = time.time()
t2 = time.time(); slow_verify("a.parquet", "deadbeef"); t3 = time.time()
print(f"first={t1-t0:.2f}s second={t3-t2:.2f}s")
del os.environ["MY_PROBE_CACHE_DIR"]    # 关掉开关
t4 = time.time(); slow_verify("a.parquet", "deadbeef"); t5 = time.time()
print(f"cache-off={t5-t4:.2f}s")
```

**需要观察的现象**：第一次约 0.3s；第二次命中缓存接近 0s；删掉环境变量后又回到约 0.3s（旁路执行）；缓存目录里出现 `*.pkl` 与 `*.lock` 文件。

**预期结果**：如上。这是一个纯本地实验，不依赖任何项目数据；运行结果**待本地验证**。

#### 4.3.5 小练习与答案

**练习**：为什么缓存写入要「临时文件 + fdatasync + 原子 replace」，而不是直接 `pickle.dump` 到目标路径？

**参考答案**：多进程（例如 8 个 DataLoader worker）会并发调用同一函数，直接写目标文件可能读到半截 pickle；先写同目录临时文件、刷盘、再 `replace`（同文件系统的原子 rename）保证其他进程要么看到完整旧值、要么看到完整新值；`FileLock` 串行化「查 miss → 计算 → 写入」整个过程，临时文件残留也由 `finally` 清理。

### 4.4 tokenizer_json_split：分词器的「精确加载」与旧 run 兼容

#### 4.4.1 概念说明

一个容易被忽视的陷阱：**两个分词器可以拥有完全相同的词表和 token ID，但对同一段文本产出不同的 token 序列**。Dolma2 这类仓库声明 `GPT2Tokenizer` 类，`AutoTokenizer` 会按模型类**重建**一个慢速分词器，用 GPT-2 的正则切分文本，而忽略 `tokenizer.json` 里实际序列化的切分规则——结果是 `".\n\n"` 变成三个 token 而非一个、`" 2024"` 变成 `" 20" "24"` 而非 `" 202" "4"`（[alignment.py:L198-L208](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/alignment.py#L198-L208) 的字段 docstring 给了这两个例子）。训练语料（文本 mixture）是按 `tokenizer.json` 的切分预先分词的——训练时若用不同的切分，等于给模型喂了分布不同的 token。

`MultimodalMixtureConfig.tokenizer_json_split`（默认 `True`）就是开关：

- `True`：经 `load_tokenizer_losslessly` 按 `tokenizer.json` **精确加载**——不经过 `AutoTokenizer` 的按类分发（模型专属类可能悄悄替换 pre-tokenizer），加载后还要对照「直接 `Tokenizer.from_file` 出来的后端」逐探测串验证编码、解码、pair 行为完全一致。
- `False`：走修复前的旧加载（`_legacy_auto_tokenizer`，`AutoTokenizer` + `use_fast=False`）。**只用于复现/续训修复之前用旧分词跑的 run**。
- 续训时不能自己猜：`saved_tokenizer_json_split()` 从 checkpoint 保存的配置里读回该 run 当年用的值——修复之前的配置没有这个字段，按 `False` 处理（[alignment.py:L168-L176](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/alignment.py#L168-L176)）。

#### 4.4.2 核心流程

`MultimodalMixtureConfig.build_tokenizer()`（[L226-L244](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/alignment.py#L226-L244)）：

1. 按 `tokenizer_json_split` 分派到 `load_tokenizer_losslessly` 或 `_legacy_auto_tokenizer`；
2. 校验加载出的 `eos_token_id` / `pad_token_id` 与配置声明一致（不一致即报错——防止「加载的身份」与「配置假设的身份」分叉）；
3. `prepare_molmo2_tokenizer` 在词表内注入图像特殊 token，产出 `Molmo2TokenIds`（u10-l3 讲过的模型侧 token 契约）。

`load_tokenizer_losslessly`（[nn/hf/tokenizer.py:L73-L90](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/tokenizer.py#L73-L90)）：

1. 必须存在 `tokenizer.json`（没有就报错——不允许慢速分词器重建）；
2. 用 `PreTrainedTokenizerFast.from_pretrained` 加载（保留 chat 模板等元数据），但**不用 AutoTokenizer 分发**；
3. `validate_tokenizer_backend` 对比加载结果与「裸 `Tokenizer.from_file`」的**后端语义 JSON**（model/normalizer/pre-tokenizer/decoder 等，[L33-L48](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/tokenizer.py#L33-L48) 里做了两类「非语义」归一化后比较），再用 9 个探测串（数字串、代码、多语种、特殊 token 等，[L11-L19](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/tokenizer.py#L11-L19)）逐一验证 encode/decode/pair 完全一致（[L51-L70](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/tokenizer.py#L51-L70)）。

这套「精确加载 + 读回旧值」的组合在视觉对齐流水线里被系统性使用：u11-l4 的 `internal/vision_alignment.py` 在恢复 checkpoint 时用 `saved_tokenizer_json_split` 决定按哪种分词继续训练/评测，保证续训 run 与它当初的分布一致。

#### 4.4.3 源码精读

- [alignment.py:L188-L208](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/alignment.py#L188-L208)：`MultimodalMixtureConfig` 的字段区——`tokenizer`（`TokenizerConfig`，只带词表元信息，u4-l1）、`sources`（命名源配置，插入顺序即 loader 源顺序，续训时不得改变）、`target_loss_mass`/`mean_loss_weight`（4.2 的校准对）、`model_vocab_size`（含图像 token 保留行的嵌入表大小）、`tokenizer_json_split`（默认 `True`，docstring 给出分词差异的两个例子与适用边界）。
- [alignment.py:L246-L265](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/alignment.py#L246-L265)：`_legacy_auto_tokenizer`——先 `get_tokenizer_config` 探测仓库是否自述 tokenizer 类（自述仓库可以没有 model config.json），再 `AutoTokenizer.from_pretrained(..., use_fast=False)`。这是修复前所有多模态 run 的加载方式。
- [alignment.py:L267-L291](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/alignment.py#L267-L291)：`build_sources`（对每个源 `copy()` 后注入 `token_ids` 再 build——注意它**不改动已保存的配置**，测试 [alignment_test.py:L63-L76](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/alignment_test.py#L63-L76) 验证了这一点）与 `sampling_weights`。
- [alignment.py:L111-L154](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/alignment.py#L111-L154)：`MultimodalSourceConfig`——任意「实现了 `build(tokenizer)`」的数据集配置外面套一层**行选择**：`selection_path`（换行分隔整数或一维 `.npy`）、`excluded_selection_paths`（互斥校验，防同一批行被两个源重复采样）、`selection_repeat`。`_SelectedDataset` 包装器把选中的逻辑行转发给底层数据集并保留其 epoch 相关格式化；内容指纹 = sha256(配置 + 底层指纹 + 选中索引)，喂给 4.1 的 v5 续训校验。
- 测试：[alignment_test.py:L97-L160](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/alignment_test.py#L97-L160) 参数化验证两种开关分别路由到 lossless/legacy 加载器；`saved_tokenizer_json_split` 对 `True`/`False`/缺字段/`None` 四种保存配置的读取；以及「默认值就是 True 且会随 `as_config_dict` 一起序列化」。

#### 4.4.4 代码实践

**实践目标**：在纯 CPU 上验证两种加载路径的切换与保存值的读回。

**操作步骤**：

```bash
# 这些测试不需要 GPU、不需要 weka 数据（分词器 monkeypatch 掉了）
pytest -v src/test/data/multimodal/alignment_test.py -k "tokenizer_json_split or configured_identity"
```

然后阅读其中 `test_build_tokenizer_uses_configured_identity`（[alignment_test.py:L97-L139](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/alignment_test.py#L97-L139)）：它把两种加载器都换成记录调用的假实现，断言 `tokenizer_json_split=True` 时调用的是 `load_tokenizer_losslessly`、`False` 时是 `AutoTokenizer.from_pretrained` 且带 `use_fast=False`。

**需要观察的现象**：`True`/`False` 两个参数化用例都通过；把配置里 `pad_token_id` 改成与假分词器不同的值后，`build_tokenizer` 抛出 `ValueError`（身份一致性校验）。

**预期结果**：全部通过。另有 `test_build_tokenizer_encodes_as_tokenizer_json`（[alignment_test.py:L163 起](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/data/multimodal/alignment_test.py#L163)）需要一个声明 `GPT2Tokenizer` 但在 `tokenizer.json` 中按三位一组切数字的仓库——若该测试因需要网络下载被跳过，属正常。运行结果**待本地验证**。

#### 4.4.5 小练习与答案

**练习 1**：为什么 `tokenizer_json_split=False` 不能直接删掉，尽管它是「错误的行为」？

**参考答案**：已经用它训练过的 checkpoint，其模型见到的 token 分布就是旧分词的。续训或评测这些 run 时必须用同样的切分，否则等于突然更换数据分布；`saved_tokenizer_json_split` 从 checkpoint 配置读回该值正是为了让「续训跟当初一致」成为默认、而不是让修复破坏旧 run 的可复现性。

**练习 2**：`load_tokenizer_losslessly` 为什么坚持不用 `AutoTokenizer` 分发，哪怕仓库里有现成的 `tokenizer.json`？

**参考答案**：AutoTokenizer 按声明的模型类加载，模型专属类可能在加载 `tokenizer.json` 时**替换 pre-tokenizer**——词表和 ID 都不变，但切分变了，而这正是要修的 bug。用 `PreTrainedTokenizerFast` 直接加载并对照裸后端做逐探测串验证，把「后端语义漂移」变成显式错误（[tokenizer.py:L84-L89](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/tokenizer.py#L84-L89) 的注释原话：**不允许模型专属的正则重写**）。

### 4.5 Molmo2-Stage2 配方：image-only-v9 混合与两阶段对比

#### 4.5.1 概念说明

Molmo2 的后训练分两个阶段，本仓库各有一个配方脚本：

- **stage-1（caption 预训练）**：`Molmo2-Stage1.py`。从「基础 LM（Qwen3 backbone）+ 基础 SigLIP2 ViT + 随机 connector」的 scratch 初始化（或续训已发布的 Molmo2 checkpoint），在 caption + pointing/counting + NLP（可选 OCR / academic QA / clocks）混合上训练三个组件。
- **stage-2（SFT）**：`Molmo2-Stage2.py`。从 stage-1 的产物（**只取模型权重**，优化器与训练状态全新）出发，在 image-only-v9 混合上做监督微调，序列长度从 2,560 跃升到 16,384 并打包。

stage-2 的混合不是随手列的清单，而是一张 **mm_olmo 的 SubMixture 表**（4.2 路线二）加一套**渐进验证梯度**（`VALIDATION_MIXTURES`）：默认 `--mixture=debug` 只启用 3 个源做冒烟，`image-only-v9` 是全量混合（四个子混合、注册表共 43 个命名源——脚本内注释称之为「the 43 official sources」；[image_only_v9.py:L333](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixtures/image_only_v9.py#L333) 的 docstring 沿用了 mm_olmo 口径的「32」），中间还有 demo / pointing / academic / multi-image 等梯子，逐级验证直到全绿。

stage-2 的数据侧还有三个新面孔（相对 stage-1）：

- **多图数据集**（`multi_image_datasets.py`）：一个样本携带 2~5 张图（Mantis-Instruct 多选题、CorrectionQa 图组问答、CoSyn 多文档、PixMo multi-points 跨图指向）。
- **`sft_demo` 模式**：stage-1 的 `pixmo_cap` 用风格标签做 user turn（`long_caption 82:` 这类）；stage-2 里同一个 PixMoCap 数据集改以 **SFT chat 格式**出现——`_getitem_sft_demo` 走 `SftFormatter` + `encode_sft_example`，把 caption 包进对话模板。
- **额外 SFT 源**：`MMFineReason`（多模态推理，只保留 `<answer>` 内容、丢弃思维链）与 FineVision 五个配置，默认关闭，开启时按「官方源等比例稀释 + 追加」的规则并入。

#### 4.5.2 核心流程

stage-2 从配置到 batch 的路径：

1. `_build_model_config()`：从 HF `allenai/Molmo2-4B` 的 config 反推 `MultimodalLMConfig`，并把 `lm.block.dropout` 设为 0.1（SFT 的残差 dropout 设定）。
2. `_build_mixture(tokenizer, config)`：`--mixture` 选择梯层 → `build_image_only_v9_mixture(tokenizer, seed, dataset_names=..., max_sequence_length=16384)` 展平出 `(datasets, weights)` → `_append_extra_sft_sources` 追加可选源。关键细节：**builder 返回的顺序是注册表顺序**，所以 `names` 必须按同一顺序从 `_full_image_only_v9_names()` 过滤得出，否则每个源都会被标成别人的名字。
3. `build_image_only_v9_mixture` 内部：只打开「包含目标源的组」惰性构建数据集（`_LazyDatasetMap` 首次访问才 build）；`compute_flat_mixture_weights` 展平；取子集后对幸存权重重归一化。
4. `train()`：build 模型（meta 设备）→ `load_path` 有值则推迟到 checkpoint 加载（先 `retie_word_embeddings` 恢复被 `to_empty` 打断的权重共享），无值则从 HF 加载 → build train module（FSDP、优化器分组、调度器）→ 从 train module 取 DP 进程组 → 直接构造 `MixtureDataLoader`（默认 epoch 参考序 + 打包，不走 `continuous_stream`）→ `trainer.fit()`。

模型尺寸的选择只在 **stage-1** 有意义（stage-2 固定 Molmo2-4B）：`--model_size` 在 `Config.merge` **之前**用 `_read_override` 从原始 overrides 里读（因为模型配置要先于 merge 构建，且连字符拼写 `--model-size` 也要归一匹配）；`0.6b`/`1.7b` 对应 `MultimodalLMConfig.molmo2_0_6B()` / `molmo2_1_7B()`（u10-l3 讲过的 Qwen3 小尺寸工厂），骨架是 `Qwen/Qwen3-0.6B` / `Qwen3-1.7B`、RoPE base 1e6、无发布 checkpoint——所以这两个尺寸**只允许 `init_from=scratch`**。

#### 4.5.3 源码精读

**混合注册表**——image-only-v9 的四个子混合（组率之和 1.0）：

- [image_only_v9.py:L64-L148](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixtures/image_only_v9.py#L64-L148)：`IMAGE_ONLY_V9_SUBMIXTURES`：
  - `demo`（0.25）：`pixmo_ask_model_anything`、`pixmo_cap`（`root_size_factor=100_000` 压制巨型 caption 源）、`pixmo_cap_qa_as_user_qa`、`correction_qa_multi_only_max5`（多图）。
  - `image_academic`（0.418）：13 个单图学术 QA 源 + 6 个 Mantis/CoSyn 多图源 + `pixmo_clocks`（250k 固定规模）与三个带 10k~20k 固定规模的图表源 + 7 个 CoSyn 单图类别。
  - `image_pointing`（0.166）：五个指向/计数源，全部带 `message_weight=0.2` 与 `override_p_high_res=0.30`（低分辨率为主，控制 crop 数）。
  - `nlp`（0.166）：`tulu4`（纯文本 SFT）。
- [image_only_v9.py:L155-L170](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixtures/image_only_v9.py#L155-L170)：`VALIDATION_MIXTURES` 渐进梯子，`"image-only-v9"` 对应 `None`（全量）。
- [image_only_v9.py:L295-L334](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixtures/image_only_v9.py#L295-L334)：`_LazyDatasetMap` —— 首次访问才构建，让单源冒烟测试只需要该源的组在磁盘上。
- [image_only_v9.py:L337-L379](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixtures/image_only_v9.py#L337-L379)：`build_image_only_v9_mixture` —— 「只开包含目标源的组」注释里解释了为什么子集重归一化不破坏组内比例（4.2.2 的抵消性质）。
- [image_only_v9.py:L199-L215](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixtures/image_only_v9.py#L199-L215)：stage-2 里 `pixmo_cap` 的构建——`mode="sft_demo"`。对照 [pixmo_cap.py:L78](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/pixmo_cap.py#L78)（四种模式）与 [pixmo_cap.py:L534-L569](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/pixmo_cap.py#L534-L569)：`_getitem_sft_demo` 把 caption 行交给 SFT formatter 走 chat 模板，而 stage-1 的默认模式是风格标签 + 长度前缀（[pixmo_cap.py:L358-L398](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/pixmo_cap.py#L358-L398) 的 `_select_branches` 与 `_style_length_prefix`）。
- [multi_image_datasets.py:L1-L13](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/multi_image_datasets.py#L1-L13)：四个多图源家族的 docstring；它们都汇入 `SftFormatter` + `encode_sft_example`（`Image {i+1}` 前缀、crop 拼接、pooled 索引偏移由后者统一处理，u10-l4）。

**Stage-2 配方本体**：

- [Molmo2-Stage2.py:L81-L111](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/train/Molmo2-Stage2.py#L81-L111)：常量区——`SEQUENCE_LENGTH=16384`、`PACK_MAX_CROPS=5*(1+24)=125`（多图下最坏 crop 数：5 图 × 25 crop；注释解释 token 预算通常先绑定、crop 上限主要兜底 ViT/collator 显存）、`EST_TOKENS_PER_EXAMPLE=1500`（供 `total_batches` 估算）。
- [Molmo2-Stage2.py:L98-L109](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/train/Molmo2-Stage2.py#L98-L109)：批次（128 实例 × 16k；每 GPU microbatch 2）与三组件 LR：connector 5e-6 / vision 5e-6 / LM 1e-5，统一 warmup 200。
- [Molmo2-Stage2.py:L144-L151](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/train/Molmo2-Stage2.py#L144-L151)：`DEFAULT_LOAD_PATH` 默认指向一个 stage-1 run；`--trainer.load_path=null` 改为从 HF `allenai/Molmo2-4B` 初始化。
- [Molmo2-Stage2.py:L285-L295](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/train/Molmo2-Stage2.py#L285-L295)：Trainer 配置——`load_path=DEFAULT_LOAD_PATH`、`load_trainer_state=False`、`load_optim_state=False`：**只取权重、优化器与训练进度全新**（u6-l4 的「load_path 是初始化语义」）。
- [Molmo2-Stage2.py:L243-L283](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/train/Molmo2-Stage2.py#L243-L283)：train module——`AdamWConfig` 用两个 `OptimGroupOverride` 把 `connector.*` 与 `vision.*` 拉出独立参数组（u5-l1 的通配符机制）+ `PerGroupScheduler` 给每组挂 `CosWithWarmup`（u5-l2）；FSDP **bf16 参数 + fp32 归约**（对比 stage-1 的全 fp32）；激活检查点 `selected_blocks` 每 2 层一个（对比 stage-1 的 `full` 每层）；`response_logits_only=True`（只对 response 位置回传 logits 所需计算）。
- [Molmo2-Stage2.py:L379-L400](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/train/Molmo2-Stage2.py#L379-L400)：`_build_mixture`——按 `VALIDATION_MIXTURES` 过滤、按注册表序取名字、追加额外源、打日志列出「源/权重」清单（这正是画混合树的官方出口）。
- [Molmo2-Stage2.py:L403-L448](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/train/Molmo2-Stage2.py#L403-L448)：`_append_extra_sft_sources`——额外源率之和必须 < 1；官方 43 源整体乘 `(1 - extra_total)` 等比稀释后追加（注释还提醒：MMFineReason 约 13% 行是 visualwebinstruct 图片的重标注，两者同开会双采同图不同答案）。
- [Molmo2-Stage2.py:L451-L503](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/train/Molmo2-Stage2.py#L451-L503)：`train()` 与 loader 组装——`MixtureDataLoader(datasets, weights, collator, ..., pack=True, pack_max_crops=..., est_tokens_per_example=1500, prefetch_workers=4, dp_world_size/dp_rank 从 train module 的 DP 组取)`；注意**没有** `continuous_stream`：stage-2 走默认 epoch 参考序 + `iter_dynamic_packs` 打包，续训靠「重放已消费 pack」。
- [Molmo2-Stage2.py:L510-L565](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/train/Molmo2-Stage2.py#L510-L565)：CLI——与 u9-l2 的内部脚本模式一致：`dry_run` 只打印配置、`launch` 提交 Beaker、`train` 给 torchrun。文档字符串给出 1-GPU 冒烟命令。

**Stage-1 对照**：

- [Molmo2-Stage1.py:L197-L237](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/train/Molmo2-Stage1.py#L197-L237)：`MODEL_SIZES` 表——每档记录架构工厂、发布 checkpoint ID、scratch 用的 Qwen3 backbone 与两套 RoPE base。`0.6b`（[L223-L229](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/train/Molmo2-Stage1.py#L223-L229)）与 `1.7b`（[L230-L236](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/train/Molmo2-Stage1.py#L230-L236)）的 `molmo2_id=None`：没有发布版，`--init_from=molmo2` 会被 `_resolve_model_spec` 拒绝（[L683-L687](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/train/Molmo2-Stage1.py#L683-L687)）。
- [Molmo2-Stage1.py:L603-L619](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/train/Molmo2-Stage1.py#L603-L619)：`_build_model_config` 把 `rope_theta` 跟随权重来源（scratch 的 Qwen3 用 1e6，发布 4B 用 5e6——用错 rotary base 会把预训练权重放错位置）。
- [Molmo2-Stage1.py:L1326-L1424](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/train/Molmo2-Stage1.py#L1326-L1424)：`_build_mixture_sources`——caption 拿剩余率（\(1-\)各辅助率之和），pointing/NLP/OCR/academic/clocks 各按组率并入，组内再按 sqrt/linear 规模分摊（`_size_fractions`，[L1220-L1248](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/train/Molmo2-Stage1.py#L1220-L1248)），空源直接报错而非静默丢弃。
- [Molmo2-Stage1.py:L1459-L1474](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/train/Molmo2-Stage1.py#L1459-L1474)：同样直接构造 `MixtureDataLoader`（默认模式 + 打包）。
- [Molmo2-Stage1.py:L1527-L1529](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/train/Molmo2-Stage1.py#L1527-L1529)：官方合成数据冒烟命令（`--dataset.dataset_path=synthetic`，`PixMoCapDatasetConfig` 支持 `synthetic` 路径生成假数据，[pixmo_cap.py:L102-L103](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/pixmo_cap.py#L102-L103)）。

**两阶段差异速览**：

| 维度 | Stage-1（caption 预训练） | Stage-2（SFT） |
| --- | --- | --- |
| 混合 | caption(剩余) + pointing 0.30 + NLP 0.10（+ 可选 OCR/academic/clocks，`--recipe`） | image-only-v9 四组：demo 0.25 / academic 0.418 / pointing 0.166 / nlp 0.166 |
| 序列长度 / 打包 | 2,560；`PACK_MAX_CROPS=27`（3×(1+8)） | 16,384；`PACK_MAX_CROPS=125`（5×(1+24)，多图） |
| 批次 | 128 实例 × 2,560；microbatch 4 | 128 实例 × 16,384；microbatch 2 |
| 三组件 LR | connector 2e-4（w200）/ ViT 6e-6（w2000）/ LM 2e-5（w2000） | connector 5e-6 / vision 5e-6 / LM 1e-5（统一 w200） |
| 初始化 | scratch：Qwen3 base + SigLIP2 + 随机 connector（`--init_from=molmo2` 可选） | 从 stage-1 checkpoint 只取权重（`load_trainer_state=False, load_optim_state=False`）；或 `--trainer.load_path=null` 从 HF |
| FSDP 精度 | 参数 fp32 / 归约 fp32（mm_olmo `fsdp.precision: float`） | 参数 bf16 / 归约 fp32 |
| 激活检查点 | `full`（每层） | `selected_blocks`，`block_interval=2` |
| dropout | `response_residual_dropout=0.1`（仅 response token） | `lm.block.dropout=0.1` + `response_residual_dropout=0.0` |
| 模型尺寸 | `--model_size=4b|8b|0.6b|1.7b` | 固定 Molmo2-4B（从 HF config 反推） |
| 特有 | `FREEZE_BASE_EMBEDDINGS`（只训 128 个图像 token 行）、caption `message_weight=1.25` | `response_logits_only=True`、多图源、`sft_demo` 模式、额外 FineVision/MMFineReason 源 |

#### 4.5.4 代码实践

**实践目标**：画出 stage-2 的混合配置树；解释 loader 中途保存/恢复的机制；跑通（或尽可能接近跑通）`dry_run`；说明 stage-1 的尺寸切换。

**操作步骤**：

1. **画混合配置树**。通读 [Molmo2-Stage2.py:L379-L400](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/train/Molmo2-Stage2.py#L379-L400) 与 [image_only_v9.py:L64-L170](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixtures/image_only_v9.py#L64-L170)，为默认 `--mixture=debug`（3 源：`tulu4`、`text_vqa`、`chart_qa_weighted`）与全量 `image-only-v9` 各画一棵树：节点 = 子混合组（组率）→ 叶子 = 源名（规模因子调节项）。再标注每个源的消息布局：全部 SFT 源走默认 `message_format="qwen3"` chat 模板（[pixmo_cap.py:L125](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/pixmo_cap.py#L125)），`pixmo_cap` 以 `sft_demo` 模式入场。
2. **解释中途保存/恢复**。结合 4.1：stage-2 的 loader 没开 `continuous_stream`，所以「epoch 中途保存」走的是 `state_dict()` 里的 `batches_processed` + 恢复时**重放已消费 pack**（[mixture_data_loader.py:L725-L730](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixture_data_loader.py#L725-L730)）；同时 `reshuffle` 时 `set_epoch` 被下发，epoch 计数也随状态恢复。对照视觉对齐流水线（u11-l4 将详述）开启 `continuous_stream` 后的 cursor 精确续训（[internal/vision_alignment.py:L998-L1017](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L998-L1017)）——两行对比写进你的笔记。
3. **尝试 dry_run**：

   ```bash
   python src/scripts/train/Molmo2-Stage2.py dry_run molmo2-stage2-debug
   ```

   注意一个诚实的前提：`dry_run` 不需要 GPU 和数据，但这两个 stage 脚本的 `build_config` 会调用 `get_root_dir()` / `get_beaker_username()` 访问 Beaker 服务（[internal/common.py:L26-L44](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/common.py#L26-L44)），且 [Molmo2-Stage2.py:L230-L234](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/train/Molmo2-Stage2.py#L230-L234) 有 `assert beaker_user is not None`——**没有 Beaker 凭证会在 assert 处失败**（这正是 u9-l2 说的「模板式脚本需要适配」）。有 AI2 凭证时它会打印完整合并配置；没有凭证时，替代做法是阅读 `build_config` 的返回结构（`ExperimentConfig` 的六个字段）+ 运行 4.1/4.4 的纯 CPU 测试。此步**待本地验证**。
4. **对照 stage-1 的尺寸切换**。读 [Molmo2-Stage1.py:L622-L638](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/train/Molmo2-Stage1.py#L622-L638)（`_read_override`：为什么必须在 merge 前读、为什么连字符要归一）与 [Molmo2-Stage1.py:L673-L687](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/train/Molmo2-Stage1.py#L673-L687)（`_resolve_model_spec`：0.6b/1.7b 只许 scratch），然后回答：`--model_size=0.6b` 分别改变了哪三件事？（架构工厂 `MultimodalLMConfig.molmo2_0_6B`、scratch 骨架 `Qwen/Qwen3-0.6B`、RoPE base 1e6；并禁用 `--init_from=molmo2`。）

**需要观察的现象**：混合树上，debug 梯层的权重是**三个幸存源重归一化**后的值（不再是子组原率）；`nlp` 组的 `tulu4` 在 debug 梯层里与两个 academic 源共存。

**预期结果**：一棵标注完整的配置树 + 一段「重放续训 vs cursor 续训」的对比笔记；`dry_run` 的输出（或无凭证时的替代阅读记录）。

#### 4.5.5 小练习与答案

**练习 1**：stage-2 为什么把 FSDP 参数精度从 stage-1 的 fp32 改成 bf16？两个阶段的风险窗口有何不同？

**参考答案**：stage-1 从随机 connector + 预训练 backbone 开始，长训练（32k 步）+ 大梯度下用 fp32 参数避免累积舍入误差（mm_olmo 的 `fsdp.precision: float`）；stage-2 是短程 fine-tune、学习率低一个量级（1e-5 上下），优化器状态全新、步数少，bf16 参数的舍入风险窗口小得多，而 16k 序列的显存压力让 bf16 收益巨大（归约仍 fp32 保梯度精度）。这和 u10-l9 讲的「BF16 半 ULP vs 学习率步长」是同一个权衡的不同决策。

**练习 2**：`_build_mixture` 里为什么必须用 `_full_image_only_v9_names()` 过滤出 names，而不是直接用用户传入的 `dataset_names` 顺序？

**参考答案**：`build_image_only_v9_mixture` 返回的 datasets 顺序是**注册表（子混合表）顺序**，与过滤名单的书写顺序无关；names 若不按同一顺序生成，`dataset_names[i]` 会张冠李戴——错误会传导到 loader 的源命名、错误日志、指纹校验与续训身份比对（[Molmo2-Stage2.py:L387-L391](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/train/Molmo2-Stage2.py#L387-L391) 的注释原话）。

**练习 3**：stage-1 的 caption 组拿的是「剩余率」\(1 - \sum\) 辅助率，而 stage-2 的组率加起来恰好是 1.0。如果给 stage-2 追加 `--finevision_rate=0.1`，官方源的权重会怎么变？

**参考答案**：`_append_extra_sft_sources` 把全部官方源整体乘 \((1 - 0.1)\) 等比稀释后追加 FineVision 源——组内相对比例不变，总配比守恒（[Molmo2-Stage2.py:L427](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/train/Molmo2-Stage2.py#L427) 的 `weights = [w * (1.0 - extra_total) for w in weights]`）；额外率之和 ≥ 1 会被拒绝。

## 5. 综合实践

把本讲内容串成一个小任务——**「读配方、验加载」**：

1. **读配方**：打开 [Molmo2-Stage2.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/train/Molmo2-Stage2.py)，从 `build_config` 出发手工摘录一次完整实验的五个要素：模型（`molmo2_config_from_hf_config(Molmo2-4B)` + dropout 0.1）、数据（`--mixture` 选择的源集 + 16k 打包参数）、优化（三组 `OptimGroupOverride` + `PerGroupScheduler` 的 warmup 200 / alpha_f 0.1）、初始化（`DEFAULT_LOAD_PATH` 只取权重）、并行（FSDP bf16/fp32 + selected_blocks AC）。把摘录结果与 4.5.3 的对照表互相印证。
2. **验加载**：跑 4.1.4 的 `resume_probe.py`（纯 CPU），确认连续流模式的中途保存/恢复逐位一致；再把同样的状态加载到一个 `seed` 不同的 loader 上，观察身份校验如何拒绝（预期 `OLMoConfigurationError`，对应 [mixture_data_loader.py:L950-L955](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixture_data_loader.py#L950-L955)）。
3. **验换算**：跑 4.2.4 的权重换算片段，用 4.2.2 的公式手算 image-only-v9 `demo` 组内 `pixmo_cap`（`root_size_factor=100_000`）与 `pixmo_ask_model_anything`（跟随真实规模）的相对比例，与 `compute_flat_mixture_weights` 的输出对数。
4. **验分词开关**：跑 `pytest -v src/test/data/multimodal/alignment_test.py -k tokenizer_json_split`，并在源码里找到「`".\n\n"` 变三个 token」这个例子写在哪个字段的 docstring 里。

完成后，你应该能不查资料回答：stage-2 一个 batch 里的每条 16k 序列由哪些源、按什么概率、以哪种消息布局拼出来；训练中断后它如何精确接续。

## 6. 本讲小结

- **`MixtureDataLoader`** 按权重混合 map-style 多模态数据集，两种模式：默认 epoch 参考序（Molmo2 stage-1/2 脚本用，续训靠重放已消费 pack）与 `continuous_stream`（Molmo2 连续流 parity，逐源 epoch + cursor/buffer/packs 三元组入 checkpoint，精确续训，v5 状态还校验每个源的内容指纹）。
- **逐源 epoch** \(e_s = \lfloor c_s / N_s \rfloor\) 配合 `get(index, epoch)` 协议，让小源轮换增广快、大源轮换慢，互不干扰；引用流由一次性播种的 MT19937 推导，向量化快进使续训无需重放样本。
- **权重换算两条路线**：`sampling_weights_from_loss_mass`（\(p_i \propto t_i/m_i\)，校准「每例监督 token 数」差异，服务对齐混合）与 `compute_flat_mixture_weights`（mm_olmo SubMixture 组率 × 规模因子，`root_size_factor` 可钉住巨型源的计权规模，服务 image-only-v9）。
- **`maybe_cache_env`** 用独立环境变量开关「验证结果」磁盘缓存，与全局 `OLMO_CORE_FS_CACHE_DIR` 解耦；写盘走 FileLock + 临时文件 + fdatasync + 原子 replace。
- **`tokenizer_json_split`** 默认按 `tokenizer.json` 精确加载分词器（`load_tokenizer_losslessly` + 后端语义与探测串双重验证），`False` 仅为复现旧 `GPT2Tokenizer` 分词的 run；`saved_tokenizer_json_split()` 从 checkpoint 配置读回当年用的值。
- **stage-1 → stage-2** 的配方差异是系统性的：混合从 caption 主导换成四组 QA/SFT 主导、序列 2,560→16,384、LR 降一个量级并统一 warmup、FSDP 参数 fp32→bf16、AC full→selected_blocks、初始化从 scratch 三件套换成「stage-1 checkpoint 只取权重」；`--model_size=0.6b|1.7b` 只在 stage-1 有效且只许 scratch。

## 7. 下一步学习建议

- **u11-l3（对齐数据源）**：本讲 loader 的「真实源」实战——`PretrainingReplay` 如何从预训练 checkpoint 解析出文本回放源（它实现了 `get(index, epoch)` 与内容指纹，正是 4.1 协议的真实用户），以及感知数据源如何注册进逐阶段混合。
- **u11-l1（MultimodalOLMoDDPModel 与多模态训练模块）**：`loss_group_names` 与 `group_sequence_quotas`（本讲 4.1 提到的曝光配额）如何被训练模块消费为 text 0.35 / vision 0.65 的分组损失。
- **u11-l4（Vision-Align 流水线）**：`internal/vision_alignment.py` 如何用 `MixtureDataLoaderConfig(continuous_stream=True, batch_metadata=True, group_sequence_quotas={"text":16,"vision":112})` 组装三阶段训练，以及 `saved_tokenizer_json_split` 在 checkpoint handoff 中的续训决策（本讲 4.4 的落点）。
- 源码延伸阅读：[src/olmo_core/data/multimodal/prefetch.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/prefetch.py)（`prefetch_map` 线程池如何做到「保序 + 游标无关」）、[src/olmo_core/data/multimodal/mixtures/ocr.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/mixtures/ocr.py)（stage-1 的 OCR 组表——另一张 SubMixture 式配方）。
