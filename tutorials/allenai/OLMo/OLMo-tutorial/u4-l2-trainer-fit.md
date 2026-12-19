# u4-l2 Trainer 状态机与 fit 主循环

> 承接：[u4-l1 训练入口 scripts/train.py 全景](u4-l1-train-entry.md)（入口装配线最终产出 `Trainer` 并调用 `fit()`）、[u2-l4 IterableDataset 与分布式数据加载](u2-l4-iterable-dataloader.md)（`start_index`/`reshuffle` 契约）、[u1-l5 TrainConfig 全字段导览](u1-l5-trainconfig-tour.md)（三类检查点与保存策略）。本讲不再重复装配线内容，而是钻进 [olmo/train.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py) 的 `Trainer` 本体：它记录哪些状态、`fit()` 主循环每个迭代按什么固定工序运转、以及 `max_duration` 的三种单位如何被换算成真实的停止条件。

## 1. 本讲目标

学完本讲，你应该能够：

- 说出 `Trainer` dataclass 的状态字段分哪三类（进度、检查点账本、损失跟踪），各自在 `fit()` 的哪里被更新、如何进 checkpoint、恢复时如何回填；
- 独立画出 `fit()` 主循环的流程图（epoch → batch → 记账 → train_step → 日志 → 取消检查 → 存检查点 → 评估 → 停止判断），并指出每个动作的触发间隔由哪个配置字段控制；
- 手工推演 `max_duration` 为 `1000`（步）、`"1ep"`（epoch）、`"1000T"`（token）三种写法时 `max_steps` 与 `max_tokens` 的计算结果，并理解代码里「两道停止闸门」（`stop_at` 与 epoch 穷尽）如何把它变成真实的循环退出点；
- 解释 `SpeedMonitor`/`LRMonitor` 在主循环中的角色，以及为什么存检查点和跑评估之后都要重置速度监控。

## 2. 前置知识

**三条进度轴。** 训练进度同时用三个量来记账：走了多少个优化器步（`global_step`）、这个 epoch 内消费了多少训练实例（`global_train_examples_seen_this_epoch`）、累计吃了多少 token（`global_train_tokens_seen`）。它们分别服务三个不同目的：步数驱动日志/评估/保存的节拍（本讲）、实例数驱动 dataloader 断点恢复（[u2-l4](u2-l4-iterable-dataloader.md)）、token 数驱动「按 token 计量」的调度器与训练时长。

**dataclass 与 property。** `Trainer` 是 Python `@dataclass`：字段即状态。但它同时用一组 `@property`（`max_steps`、`max_tokens`、`batches_per_epoch` 等）把「派生量」表达成每次访问都重新计算的纯函数——这保证了从 checkpoint 恢复后（`global_step`、`tokens_seen` 被回填），所有派生量自动跟上，不需要额外同步。

**批的均匀性假设。** 语言模型预训练中每个批的 token 数固定为「全局批大小 × 最大序列长度」。`fit()` 在每个批开头用两条 `assert` 强制这个假设（见 4.2.3 第 1 项），因为它要靠 `step × tokens_per_batch` 这种乘法记账，而不是每步做一次跨 rank 的 all-reduce 去数 token。

**`for...else` 语法。** `fit()` 的双层循环用了 Python 较冷门的 `for...else`：`else` 分支只在循环**没有被 `break`、自然耗尽**时执行。它是「epoch 正常跑完」与「中途刹车」两条退出路径的分岔点（见 4.2.3 第 8 项）。

## 3. 本讲源码地图

| 文件 | 角色 | 本讲涉及 |
| --- | --- | --- |
| [olmo/train.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py) | Trainer 本体 | `Trainer` 字段与派生属性、`trainer_state_dict`、`fit()`、`check_if_cancelled`、`SpeedMonitor`/`LRMonitor` |
| [olmo/config.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py) | TrainConfig 定义 | `max_duration`、`eval_interval`、`save_interval*`、`stop_at`/`stop_after`、`time_limit` 等间隔字段 |
| [configs/tiny/OLMo-20M.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml) | tiny 配置 | `max_duration: 1ep` + `stop_at` 的组合实例 |
| [configs/official-0425/OLMo2-1B-stage1.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml)、[configs/official-0425/OLMo2-1B-stage2-seed42.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage2-seed42.yaml) | 官方配置 | token 型 `max_duration`、`stop_at` 的官方换算注释、按 token 计量的调度器 |
| [tests/train_test.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/train_test.py)、[tests/grad_norm_test.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/grad_norm_test.py)、[test_fixtures/train_tiny.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/test_fixtures/train_tiny.yaml) | 测试与夹具 | 可真实跑通 `fit()` 的最小训练配置（综合实践使用） |

一点诚实的说明：讲义规格中提到「结合 tests/train_test.py 中的用法验证思路」。在当前 HEAD 下，[tests/train_test.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/train_test.py) 仅包含一个 GPU 标记的 fused loss 对比测试（共 23 行），**并不**演练 `fit()` 或 `max_duration`。真正能支撑小规模真实训练的测试资产是：`tests/grad_norm_test.py` 加载的 [test_fixtures/train_tiny.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/test_fixtures/train_tiny.yaml)（[tests/grad_norm_test.py:L230-L237](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/grad_norm_test.py#L230-L237)）、[tests/eval/downstream_test.py:L6-L8](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/eval/downstream_test.py#L6-L8) 加载的 `train_tiny_with_evaluator.yaml`，以及 CI 中生成其数据的命令（见第 5 节）。本讲的验证思路将基于这些真实资产展开。

## 4. 核心概念与源码讲解

### 4.1 Trainer 的状态字段：一次训练的全部账本

#### 4.1.1 概念说明

[scripts/train.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py) 的装配线把模型、优化器、dataloader 等零件交给 `Trainer` 之后，训练过程的一切「动态信息」都记在 `Trainer` 的 dataclass 字段里。可以把这些字段按用途分成三类：

1. **进度状态**——`epoch`、`global_step`、`global_train_examples_seen_this_epoch`、`global_train_tokens_seen`：回答「训练到哪了」。它们既是日志里的 `[step=N/M,epoch=E]` 的来源，也是断点续训时恢复 dataloader 位置的依据（与 [u2-l4](u2-l4-iterable-dataloader.md) 的 `start_index` 契约对接）。
2. **检查点账本**——`checkpoints`、`unsharded_checkpoints`、`ephemeral_checkpoints` 三个路径列表，加上 `last_sharded_checkpoint_step` / `last_unsharded_checkpoint_step`：回答「存过哪些检查点、最后一份在哪一步」。列表用于滚动清理旧检查点（只保留最近 N 份），`last_*_step` 用于避免收尾时在同一步重复保存。
3. **损失跟踪**——`cur_train_loss` 与 `min_train_loss`：为 `early_stopping_factor` 的早停判断服务（当前损失持续劣于历史最优的若干倍就取消，见 4.2.3 第 5 项）。

此外还有几个「边角」字段：`indices_file`（训练数据索引的 TSV 句柄，由入口按 `save_data_indices` 打开，见 [scripts/train.py:L241-L247](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L241-L247)）、`_start_time`（供 `time_limit` 取消判断计时）、`_gc_init_state`（记住进入 `fit()` 前 GC 是否开启，退出时还原）、`loss_fn`（默认 `cross_entropy_loss`，`fused_loss` 开启时换成 flash-attn 的融合实现）。

**状态机的意义**：这些字段在每次保存检查点时被打包成 `trainer_state_dict` 随 checkpoint 落盘；重启时由 `load_trainer_state_dict` 回填。于是「训练进度」这个易失的内存状态被固化成了可恢复的磁盘状态——这正是 OLMo 官方能在云端滚动重启几百次仍续出平滑训练曲线的工程基础。

#### 4.1.2 核心流程

一个字段的生命周期是固定的四段：

```text
定义（dataclass 字段，构造时给定初值）
   │
   ▼
更新（fit() 主循环内，每个 batch 按固定规则推进）
   │  global_step += 1
   │  global_train_examples_seen_this_epoch += global_batch_size
   │  global_train_tokens_seen += global_batch_size × seq_len
   │  cur_train_loss / min_train_loss ← train_step 内更新
   ▼
落盘（save_checkpoint 时经 trainer_state_dict() 序列化进 checkpoint）
   │
   ▼
恢复（restore_checkpoint 时经 load_trainer_state_dict() 回填；
      restore_dataloader=False 或 reset_trainer_state 可选择「只取模型不取进度」）
```

#### 4.1.3 源码精读

**（1）字段定义。** [olmo/train.py:L208-L235](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L208-L235) 是完整的 `Trainer` dataclass。先看构造参数（依赖注入的零件）与状态字段的分界：

[olmo/train.py:L210-L219](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L210-L219) 定义了零件槽位（`cfg`、`model`、`dist_model`、`optim`、`scheduler`、`train_loader`、`device`、`evaluators`）与第一个状态字段 `epoch`——注意 `epoch` 默认是 `None` 而不是 0，`fit()` 用 `self.epoch or 0` 兜底（新训练从 0 开始，恢复训练取回 checkpoint 里的值）。

[olmo/train.py:L219-L224](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L219-L224) 定义了三个进度轴，其中两个带 docstring 说明用途：`global_train_examples_seen_this_epoch`「为重启时恢复 dataloader 位置而跟踪」，`global_train_tokens_seen`「跟踪累计训练 token 总数」。

[olmo/train.py:L225-L235](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L225-L235) 定义了检查点账本（三个列表、两个 `last_*_step`）、损失跟踪（`min_train_loss` / `cur_train_loss` 初值均为 `inf`）与边角字段。

**（2）更新点。** 进度字段唯一的更新位置是 `fit()` 每个 batch 开头的记账段 [olmo/train.py:L1206-L1212](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1206-L1212)：先 `assert` 批的均匀性，再 \(S \leftarrow S+1\)、\(E \leftarrow E + B_{\text{global}}\)、\(T \leftarrow T + B_{\text{global}} \cdot C\)（\(C\) 为 `max_sequence_length`）。损失跟踪的更新在 `train_step()` 末尾 [olmo/train.py:L897-L898](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L897-L898)：`cur_train_loss` 取本步交叉熵，`min_train_loss` 取历史最小值。

**（3）落盘。** [olmo/train.py:L322-L339](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L322-L339) 的 `trainer_state_dict()` 把进度、账本、`world_size` 和**五个随机源的 RNG 状态**（python / numpy / torch / cuda / mps，后两者按设备可用性可为 None）打包成字典，由 checkpointer 随模型、优化器状态一起写入。注意哪些字段**没有**进这份字典：`cur_train_loss`、`min_train_loss`、`last_*_checkpoint_step`、`indices_file`——早停基准与「最后保存步」都是易失的，恢复后各取初值。

**（4）恢复。** [olmo/train.py:L341-L429](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L341-L429) 的 `load_trainer_state_dict()` 是反向流程，几个关键分支值得精读：

- [olmo/train.py:L343-L357](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L343-L357)：三个检查点列表在回填时会**过滤**——只保留仍然存在于 `save_folder` 下的路径（换目录、换机器重启后，旧账本自动清空）。
- [olmo/train.py:L376-L385](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L376-L385)：`restore_dataloader=False` 时进度状态全部归零——官方 stage2（退火阶段）配置正是用它实现「加载 stage1 模型权重、但进度从零重新计」（[configs/official-0425/OLMo2-1B-stage2-seed42.yaml:L83](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage2-seed42.yaml#L83)）。
- [olmo/train.py:L388-L391](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L388-L391)：若恢复的 epoch 与数据集当前 epoch 不一致则重新打乱（对接 [u2-l4](u2-l4-iterable-dataloader.md) 的 PCG64(seed+epoch) 确定性重排）。
- [olmo/train.py:L393-L406](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L393-L406)：`fast_forward_batches` 在恢复后把 dataloader 起点再往前推 N 个全局批——loss spike 后跳过嫌疑数据的工程手段（注意注释：推进量只加进 `examples_seen_this_epoch` 用于定位 dataloader，**不加**进 `tokens_seen`，因为那些数据并没有真正训练）。
- [olmo/train.py:L408-L417](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L408-L417)：恢复后学习率按「当前配置」重算（而非沿用 checkpoint 里的旧值），`initial_lr` 与 `weight_decay` 一并重置——配合 `reset_optimizer_state` 实现 BoltOn 式重新 warmup（详见 [u5-l3](u5-l3-schedulers.md) 与 [u6-l3](u6-l3-resume-training.md)）。

#### 4.1.4 代码实践：状态字段生命周期审计

**实践目标**：不看讲义答案，亲手为每个状态字段找到「定义点 → 更新点 → 落盘点 → 恢复点」四类位置，建立对状态机的肌肉记忆。

**操作步骤**：

1. 打开 [olmo/train.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py)，用编辑器搜索（或 `grep -n`）以下字段名：`global_step`、`global_train_examples_seen_this_epoch`、`global_train_tokens_seen`、`epoch`、`min_train_loss`、`cur_train_loss`、`checkpoints`。
2. 对每个字段，把命中的行号分成四类：L208-L235（定义）、`fit()`/`train_step()` 内的赋值行（更新）、L322-L339（落盘）、L341-L429（恢复）。
3. 回答两个附加问题：(a) 哪些字段在恢复时**不会**回填？(b) `epoch` 字段除了恢复，还在 `fit()` 的哪里被写入？

**需要观察的现象**：搜索 `global_train_tokens_seen` 时你会发现它出现在三种位置——字段定义、`fit()` 记账行、`trainer_state_dict`/`load_trainer_state_dict`、以及派生属性 `max_steps`/`max_tokens`/`scheduler_current`。同一个量被多条派生逻辑读取，这正是把它做成「单一事实来源」字段的原因。

**预期结果**（参考答案）：

| 字段 | 定义 | 更新点 | 落盘 | 恢复 |
| --- | --- | --- | --- | --- |
| `global_step` | [L219](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L219) | [L1210](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1210) | [L325](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L325) | [L361](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L361) |
| `global_train_examples_seen_this_epoch` | [L220](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L220) | [L1211](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1211)；epoch 结束归零 [L1351](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1351)；fast-forward [L397](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L397) | [L326](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L326) | [L362-L368](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L362-L368) |
| `global_train_tokens_seen` | [L223](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L223) | [L1212](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1212) | [L327](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L327) | [L369-L374](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L369-L374) |
| `epoch` | [L218](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L218) | epoch 结束写入 [L1350](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1350)；restore_dataloader=False 归零 [L377](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L377) | [L324](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L324) | [L360-L385](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L360-L385) |
| `cur_train_loss` / `min_train_loss` | [L228-L229](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L228-L229) | [L897-L898](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L897-L898) | **不落盘** | **不恢复**（早停基准重启后重置） |
| `checkpoints` 等三个列表 | [L225-L227](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L225-L227) | 保存时 append（[L479](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L479)）、清理时 pop（[L534](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L534)） | [L329-L331](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L329-L331) | [L343-L357](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L343-L357)（带存在性过滤） |

(a) `cur_train_loss`、`min_train_loss`、`last_sharded_checkpoint_step`、`last_unsharded_checkpoint_step` 不进 `trainer_state_dict`；(b) `epoch` 在 `fit()` 的 for-else 分支（epoch 自然耗尽时）写入 `self.epoch = epoch + 1`，见 [L1350](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1350)。

#### 4.1.5 小练习与答案

**练习 1**：为什么 `global_train_examples_seen_this_epoch` 要带 `this_epoch` 后缀，而 `global_train_tokens_seen` 不用？

**参考答案**：实例计数的用途是**恢复 dataloader 在本 epoch 内的位置**——epoch 切换时数据顺序重新打乱（[L1353-L1355](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1353-L1355) reshuffle），旧 epoch 的位置失去意义，所以必须清零（[L1351](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1351)）。token 计数的用途是**累计量**：驱动 token 型调度器与「按 token 计量」的训练时长（`max_duration="4e12T"`），跨越 epoch 也必须连续累计。

**练习 2**：一个 loss spike 后用 `fast_forward_batches=100` 重启的训练，`global_train_tokens_seen` 与 `global_step` 分别会怎样？这会怎样影响 token 型调度器？

**参考答案**：`fast_forward_batches` 只推进 `global_train_examples_seen_this_epoch`（[L393-L399](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L393-L399)），`global_step` 与 `global_train_tokens_seen` 都从 checkpoint 原值继续——跳过的数据不算训练过。对 token 型调度器（`scheduler_current = global_train_tokens_seen`，见 [L304-L311](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L304-L311)），学习率曲线完全不受跳过的影响，仿佛那 100 批数据不存在。

**练习 3**：`load_trainer_state_dict` 里恢复检查点列表时为什么要按 `save_folder` 过滤？

**参考答案**：[L343-L357](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L343-L357) 只保留「仍然真实存在且父目录是当前 `save_folder`」的路径。换目录或换机器重启时，checkpoint 里记录的旧路径多半已不存在或不在新目录下；不过滤的话，滚动清理逻辑（`remove_checkpoint`）会对幽灵路径执行 `rmtree`，而 `latest` 符号链接的维护也会错乱。

### 4.2 fit() 主循环：一次 batch 迭代里的固定工序

#### 4.2.1 概念说明

`fit()` 不是「一个 while 循环加个计数器」那么简单。它是一个**双层循环 + 固定顺序的检查点动作序列**：外层按 epoch 迭代（epoch 数由 `max_duration` 推导），内层按 batch 迭代；每个 batch 迭代内部按**写死的顺序**依次执行：记账 → 训练一步 → （可能）日志 → （可能）取消检查 → （可能）存分片检查点 → （可能）存非分片检查点 → （可能）评估 → 停止判断 → GC。每个「可能」都由一个 `global_step % interval == 0` 型的节拍器控制，而所有节拍器的间隔都来自 `TrainConfig`。

这个设计的动机是**可观测、可恢复、可取消的长时任务**：预训练一跑几周，主循环必须周期性地把状态固化（检查点）、测量自己（日志/速度监控）、响应外部信号（wandb 标签取消、时间限制），并且每个动作都发生在确定性的步数节拍上——这样即使第 100 次重启，行为也和第 1 次一致。

两个监控组件是主循环的「仪表盘」：

- **SpeedMonitor**（[olmo/train.py:L67-L112](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L67-L112)）：维护一个最近 `window_size` 个 batch 的滑动窗口（时间戳 + 本设备 token 数双端队列），`batch_start()` 记录每个 batch 的起点，`check()` 算出窗口内的 tokens/s、batches/s，并把累计训练 GFLOPs（\((\text{fwd}+\text{bck}) \times T / 10^9\)，其中前向/反向每 token FLOPs 由 `OLMo.num_fwd_flops/num_bck_flops` 提供）一并输出；
- **LRMonitor**（[olmo/train.py:L115-L121](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L115-L121)）：直接读优化器每个参数组的 `lr`，产出 `optim/learning_rate_group{i}` 指标。

#### 4.2.2 核心流程

`fit()` 的整体骨架（省略 profiler 细节）：

```text
fit() 入口
 │ ① stop_after / stop_at 归一：未显式设置时 stop_at ← max_steps + 10
 │ ② 记 _start_time、缓存 GC 状态并关闭自动 GC（gen1_gc_interval 非 None 时）
 │ ③ 若 load_path 恢复且 eval_on_load：先跑一次 eval
 │ ④ dist_model.train()；装配 SpeedMonitor + LRMonitor；打印系统指标
 ▼
 ┌─ for epoch in range(epoch or 0, max_epochs)          ← 外层：epoch
 │   ┌─ for batch in train_loader                       ← 内层：batch
 │   │  1. 记账：断言均匀批 → step/examples/tokens 推进 → speed_monitor.batch_start
 │   │  2. should_log_this_step? → train_step(batch, reduce_global_loss=是否日志步)
 │   │  3. 日志步：合并 speed / system / LR 指标
 │   │  4. 控制台日志（console_log_interval）与 wandb 日志（wandb.log_interval）
 │   │  5. 取消检查（canceled_check_interval，只触发一次）→ 可能收紧 stop_at
 │   │  6. FSDP：存分片检查点（save_interval）或临时检查点（save_interval_ephemeral）
 │   │  7. 存非分片检查点（save_interval_unsharded；DDP/single 走这条）
 │   │  8. 评估（eval_interval 整除步 或 逼近 stop_at）→ 完成后切回 train 模式
 │   │  9. step ≥ stop_at? → break 内层
 │   │ 10. gen1 GC；python profiler 窗口
 │   └─ else（内层自然耗尽）："Training epoch complete"
 │        epoch+1；examples_seen 清零；start_index=0；若还有 epoch 则 reshuffle；continue
 │  break（内层被 break 时连带跳出外层）
 ▼
收尾：若未曾在本步保存过，补存最后一份非分片（或分片）检查点
```

#### 4.2.3 源码精读

**（1）入口三件事与停止目标。** [olmo/train.py:L1109-L1116](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1109-L1116) 先归一化停止目标：`stop_after`（「从现在起再跑 N 步」）折算进 `stop_at`；若 `stop_at` 仍为 None，则默认 `stop_at = max_steps + 10`——给目标步数加 10 步缓冲，这是**内层循环唯一的步数刹车**（第 9 项），其含义在 4.3 节展开。随后 [L1118-L1123](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1118-L1123) 记录 `_start_time`、缓存并关闭自动 GC（FSDP 与自动 GC 不合，改为手动周期 GC）。[L1125-L1128](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1125-L1128) 处理「恢复即评估」：`eval_on_load=True` 时先跑一轮 eval 再开训。[L1130-L1143](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1130-L1143) 切训练模式、装配两个监控、开训前打一次系统指标。

**（2）循环变量。** [olmo/train.py:L1191-L1198](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1191-L1198) 初始化四个循环级开关：`first_batch`（第一个 batch 不计入速度窗口，避免编译/初始化开销污染吞吐，见 [L1216-L1221](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1216-L1221) 的 `record=not first_batch`）、`cancel_initiated`（取消只允许发起一次）、`stop_at`（从 cfg 取冻结值）、`save_checkpoints`（取消流程存完最后一份后置 False）。随后进入 `for epoch in range(self.epoch or 0, self.max_epochs)` 与 `for batch in self.train_loader` 双层循环。

**（3）工序 1——记账与断言。** [olmo/train.py:L1199-L1221](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1199-L1221)。源码注释明说：为避免每步做跨 rank all-reduce 数 token，这里**假设每个批的 token 数相同**，并用两条 assert 兜底——`seq_len == max_sequence_length`、`batch_size == device_train_batch_size`（[L1207-L1208](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1207-L1208)）。违反该假设的典型场景：数据集实例数不是全局批大小的整数倍且 `drop_last=false`，epoch 末尾出现残批——第 5 节的综合实践会故意制造它。随后推进三轴计数并喂给 `speed_monitor.batch_start()`。

**（4）工序 2-4——训练一步，然后按节拍日志。** [olmo/train.py:L1223-L1235](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1223-L1235)：`should_log_this_step()`（[L1003-L1009](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1003-L1009)，控制台间隔或 wandb 间隔任一命中）决定两件事：本步是否做跨 rank loss all-reduce（`reduce_global_loss=should_log_this_step` 传入 `train_step`，见 [u4-l4](u4-l4-train-step.md)）以及是否补充 speed/system/LR 指标。日志步把三类监控指标合并进 `metrics`。随后 [L1238-L1245](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1238-L1245) 按控制台节打 `[step=N/M,epoch=E]` 指标块（rank 0 才打详细内容），[L1248-L1253](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1248-L1253) 按 wandb 节打 `wandb.log(metrics, step=global_step)`。注意控制台过滤器（[L985-L987](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L985-L987)）会隐藏除 `optim/total_grad_norm` 外的所有 `optim/*` 指标——所以 **LRMonitor 的学习率指标只在 wandb 可见**。

**（5）工序 5——取消检查。** [olmo/train.py:L1256-L1259](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1256-L1259)：每 `canceled_check_interval`（默认 50）步问一次 `check_if_cancelled()`，且全程只允许发起一次；命中则把 `stop_at` 收紧为 `当前步 + extra_steps`。`check_if_cancelled`（[L1057-L1107](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1057-L1107)）按优先级检查三个取消源：

| 优先级 | 取消源 | 源码 | 触发条件 | extra_steps |
| --- | --- | --- | --- | --- |
| 1 | 时间限制 | [L1062-L1066](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1062-L1066) | `time.time() - _start_time >= time_limit` | `extra_steps_after_cancel`（默认 10） |
| 2 | 早停 | [L1067-L1074](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1067-L1074) | warmup 已过且 `cur_train_loss > early_stopping_factor × min_train_loss` | 0 |
| 3 | wandb 标签 | [L1075-L1091](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1075-L1091) | 有人在 wandb run 上打了 `cancel`/`canceled`/`cancelled` 标签 | `extra_steps_after_cancel` |

只有 rank 0 执行检查，结论经 `synchronize_flag` 广播给所有进程（[L1093-L1095](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1093-L1095)）。`extra_steps_after_cancel` 的设计意图见 [olmo/config.py:L1260-L1265](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1260-L1265)：取消后多跑几步，让重启前后的指标曲线有一段重叠，便于对账。

**（6）工序 6-7——存检查点。** FSDP 分支 [olmo/train.py:L1262-L1294](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1262-L1294)：常规分片检查点按 `save_interval` 节拍存（`save_num_checkpoints_to_keep=0` 可整体关闭）；取消已发起时**无条件**再存一份作为最终检查点，然后清掉所有临时检查点、置 `save_checkpoints=False`。没轮到常规保存时，若配置了 `save_interval_ephemeral` 则存「临时检查点」——与常规分片检查点同构但**只保留最近一份**（`_save_checkpoint` 中 [L459-L463](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L459-L463) 把它的保留数硬编码为 1），用于频繁崩溃保护（官方 1B stage2 设 `save_interval: 1000` + `save_interval_ephemeral: 250`，见 [configs/official-0425/OLMo2-1B-stage2-seed42.yaml:L73-L74](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage2-seed42.yaml#L73-L74)）。非分片分支 [L1296-L1309](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1296-L1309) 按 `save_interval_unsharded` 节拍存完整权重——DDP 与单机策略下这是**唯一**的保存通道（分片分支被 `distributed_strategy == fsdp` 挡住）。两段保存完成后都会 `speed_monitor.reset()`：存检查点耗时不该算进吞吐。

**（7）工序 8——评估。** [olmo/train.py:L1311-L1325](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1311-L1325)：触发条件是「`eval_interval` 整除步 **或** 已到 `stop_at`」——后者保证临近终点时即使不在整除点也会做最后一次评估。`eval()`（[L1011-L1055](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1011-L1055)）逐评估器重置指标、跑子集批次、汇总并打日志（其内部机制是 [u4-l5](u4-l5-eval-loop.md) 的主题）。评估后同样重置 SpeedMonitor，并把模型切回 `train()` 模式——评估期间的 dropout 等行为不能泄漏进训练。注意工序顺序：**同一迭代内保存发生在评估之前**，所以第 N 步的检查点并不包含第 N 步的评估结果。

**（8）工序 9-10 与 epoch 切换。** [olmo/train.py:L1327-L1358](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1327-L1358)：`first_batch` 置 False（ profiler 计步、`stop_at` 刹车判断）。命中刹车则 `break` 内层。gen1 GC 按 `gen1_gc_interval` 手动回收第一代对象（[L1336-L1337](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1336-L1337)）。**for-else 分岔**（[L1348-L1356](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1348-L1356)）：内层自然耗尽才会进 `else`——打印 "Training epoch complete"、`epoch += 1`、epoch 内计数清零、`dataset.start_index = 0`、若 `epoch < max_epochs` 则按新 epoch 重新打乱数据（对接 [u2-l4](u2-l4-iterable-dataloader.md)），`continue` 回到外层取下一个 epoch；内层若是被 `break` 的，则跳过 `else` 落到 [L1358](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1358) 的 `break`，连外层一起退出。

**（9）收尾保存。** [olmo/train.py:L1360-L1376](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1360-L1376)：退出循环后，若 `save_checkpoints` 仍为 True 且本步尚未保存过，按配置补存最后一份非分片检查点（`save_interval_unsharded` 配置时）或分片检查点（FSDP 且 `save_num_checkpoints_to_keep != 0` 时）。判断「本步是否保存过」靠的正是状态字段 `last_unsharded_checkpoint_step` / `last_sharded_checkpoint_step`——这就是它们存在的意义。

#### 4.2.4 代码实践：画出主循环流程图 + 触发矩阵推演

**实践目标**：不看 4.2.2 的图，仅凭源码 [olmo/train.py:L1190-L1376](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1190-L1376) 自己画出 `fit()` 主循环流程图；再用 tiny 配置的节拍参数推演「哪些步会触发哪些动作」。

**操作步骤**：

1. 通读 [olmo/train.py:L1190-L1376](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1190-L1376)，把每个 `if self.global_step % ...` 记为一个节拍器，标注它的配置键与默认值（对照 [olmo/config.py:L1011-L1014](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1011-L1014) 的 `eval_interval`、[L1031-L1034](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1031-L1034) 的 `canceled_check_interval`、[L1208-L1211](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1208-L1211) 的 `console_log_interval`）。
2. 画图（纸上或 mermaid 均可），要求体现：双层循环、for-else 分岔、每个动作的触发条件、`stop_at` 刹车的位置、收尾保存。
3. 触发矩阵推演：取 tiny 配置的节拍（`distributed_strategy: ddp`、`console_log_interval` 默认 1、wandb 未配置运行时为 None、`canceled_check_interval` 默认 50、`save_interval_unsharded: 5000`、`save_interval` 未设即 None、`eval_interval: 5000`，见 [configs/tiny/OLMo-20M.yaml:L74-L95](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L74-L95)），填写下表并在每格写「触发原因/不触发原因」。

**需要观察的现象**：画图时最容易漏掉的三个细节——(a) 取消检查有 `not cancel_initiated` 前置条件，第二次命中节拍不会重复发起；(b) 常规分片保存与临时分片保存是 `if/elif` 互斥，同一步不会两个都存；(c) 评估触发条件里除了整除还有 `global_step >= stop_at`。

**预期结果**（参考答案）：

触发矩阵（tiny 节拍，DDP 策略，wandb=None）：

| 步数 | 控制台日志 | 取消检查 | 分片保存 | 非分片保存 | 评估 |
| --- | --- | --- | --- | --- | --- |
| 1 | ✅（1 整除） | ❌（1 % 50 ≠ 0） | ❌（DDP 不走分片分支） | ❌ | ❌ |
| 50 | ✅ | ✅（50 % 50 == 0） | ❌ | ❌ | ❌ |
| 1000 | ✅ | ✅ | ❌ | ❌（1000 % 5000 ≠ 0） | ❌ |
| 5000 | ✅ | ✅ | ❌ | ✅（5000 % 5000 == 0） | ✅（5000 % 5000 == 0） |
| stop_at（终点步） | ✅ | 视 50 节拍而定 | ❌ | 视 5000 节拍而定 | ✅（`global_step >= stop_at` 的兜底分支点亮；前提是未处于取消流程——源码条件为 `not cancel_initiated and (...)`。评估完成后本迭代末尾即 break） |

上表前四行是常规节拍。**自查题**：第 5001 步（设 `stop_at=5005`）会不会触发评估？——不会：`5001 % 5000 ≠ 0` 且 `5001 < 5005`，两个条件都不满足；兜底分支要等到第 5005 步（= stop_at）才点亮。另请注意第 5000 步的动作顺序（对照源码）：日志 → 取消检查 → 非分片保存 → 评估，即该步的检查点先落盘、评估结果后产生。

流程图参考答案即 4.2.2 的骨架图，重点自查三处：`stop_at` 刹车在工序 9、for-else 在内层循环正下方、收尾保存在双层循环之外。

#### 4.2.5 小练习与答案

**练习 1**：`should_log_this_step()` 为 False 的步，`train_step` 里的跨 rank loss all-reduce 也不会执行（`reduce_global_loss=False`）。这会不会让 NaN 检测漏报？

**参考答案**：`train_step` 末尾的 NaN 检测（[L891-L894](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L891-L894)）检查的是**本 rank 本地**的 batch loss，不依赖 all-reduce。不做 reduce 只是意味着非日志步上各 rank 的损失只在本地可见（这省掉了每次迭代的通信开销），任何 rank 本地出现 NaN 都会立刻抛 `ValueError("nan loss encountered")` 终止训练，不会漏报。

**练习 2**：为什么临时（ephemeral）检查点的保留数量在 `_save_checkpoint` 里硬编码为 1（[L459-L463](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L459-L463)），而常规分片检查点用 `save_num_checkpoints_to_keep`？

**参考答案**：两类检查点的用途不同。常规分片检查点是**断点续训资产**，要按策略滚动保留多份（`save_num_checkpoints_to_keep=-1` 全保）；临时检查点只为**崩溃保护**——最近一份就够恢复用，多存只会浪费存储（大模型的分片检查点每份可达 TB 级）。官方 1B stage2 用 `save_interval_ephemeral: 250` 把崩溃损失控制在 250 步以内，同时 `save_interval: 1000` 保证每 1000 步留一份可长期保留的资产（[configs/official-0425/OLMo2-1B-stage2-seed42.yaml:L76-L78](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage2-seed42.yaml#L76-L78)）。取消流程存完最终分片检查点后会清空全部临时检查点（[L1276-L1277](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1276-L1277)），也印证了它们的临时性。

**练习 3**：评估之后为什么必须 `dist_model.train()`（[L1324-L1325](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1324-L1325)），而 `fit()` 开头也调用过一次（[L1131](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1131)）？

**参考答案**：`eval()` 的第一件事就是 `self.dist_model.eval()`（[L1014](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1014)），这会改变 dropout 等层的行为。若评估后不切回，训练就会在「推理模式」下继续——dropout 失效、且某些依赖 train 模式的正则化失效，损失曲线会静悄悄地变形。`fit()` 开头的那次调用是防御性的：保证无论入口经历过什么（例如 `eval_on_load` 刚跑过一轮 eval），进入主循环时模型一定处于 train 模式。

### 4.3 训练时长控制：max_duration 三种单位与两道停止闸门

#### 4.3.1 概念说明

`max_duration` 是 `TrainConfig` 中表达「训练多久」的**语义单位**字段：[olmo/config.py:L1137-L1144](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1137-L1144)，`Union[int, str]`，支持三种写法：

| 写法 | 含义 | 官方实例 |
| --- | --- | --- |
| `1000`（int，或字符串数字） | 优化器步数 | 默认值 `10000`（[L1137](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1137)） |
| `"1ep"` | epoch 数 | [configs/official-1124/OLMo2-7B-stage1.yaml:L80](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-1124/OLMo2-7B-stage1.yaml#L80)、[configs/tiny/OLMo-20M.yaml:L79](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L79) |
| `"4e12T"` | 累计 token 数（T 前面的部分先转 float 再转 int，故支持科学计数法） | [configs/official-0425/OLMo2-1B-stage1.yaml:L86](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L86) |

但「语义时长」不直接停止循环。真正的停止由**两道闸门**实现，谁先到谁生效：

- **闸门 A：`stop_at` 刹车**——内层循环唯一的显式 `break`（[olmo/train.py:L1332-L1333](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1332-L1333)），默认取 `max_steps + 10` 并在 `fit()` 入口冻结一次（[L1115-L1116](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1115-L1116)）；
- **闸门 B：epoch 穷尽**——外层循环 `range(epoch, max_epochs)` 自然结束，数据集被完整消费 `max_epochs` 遍。

因此实际停止步数是

\[
S_{\text{stop}}=\min\left(S_{\max}+10,\ \lceil S_{\max}/B_{ep}\rceil\cdot B_{ep}\right)
\]

其中 \(S_{\max}\) 是 `max_steps`，\(B_{ep}\) 是 `batches_per_epoch`。对 `"1ep"` 型，\(S_{\max} = B_{ep}\)，闸门 B 恰好在 \(B_{ep}\) 步处精确闭合（\(B_{ep}+10\) 永远晚到），所以 **ep 型是精确停止**；对步数与 token 型，闸门 A 落在 \(S_{\max}+10\)——比语义目标多出的 10 步缓冲，源码未附注释说明动机（其数值恰与 `extra_steps_after_cancel` 的默认 10 相同）；官方 stage2 配置干脆把 `stop_at` 显式写成同一公式（见下文证据），可视为该约定的文档化。

另一组派生量把「训练时长」输送给**学习率调度器**：`scheduler_current` / `scheduler_max`（[olmo/train.py:L304-L320](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L304-L320)）按 `scheduler.units`（[olmo/config.py:L564-L566](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L564-L566) 的 `SchedulerUnits.steps` / `tokens`）选择用步数轴还是 token 轴喂给 `scheduler.get_lr(initial_lr, current, max)`（在 `train_step` 内每步调用，[L871-L884](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L871-L884)）。官方大模型配置一律按 token 计量（[configs/official-0425/OLMo2-1B-stage1.yaml:L61-L67](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L61-L67)：`units: tokens`、`t_warmup: 8388608000`、`t_max: 5e12`）。

#### 4.3.2 核心流程

记 \(B\) 为 `global_train_batch_size`、\(C\) 为 `model.max_sequence_length`、\(N\) 为数据集实例数、\(S\) 为当前 `global_step`、\(T_{\text{seen}}\) 为当前 `global_train_tokens_seen`。先算两个基础量（[olmo/train.py:L249-L255](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L249-L255)）：

\[
T_{\text{batch}} = B \times C, \qquad B_{ep} = \lfloor N_{\text{total}} / B \rfloor
\]

其中 \(N_{\text{total}}\) 是 `dataset.total_size`（[u2-l4](u2-l4-iterable-dataloader.md) 讲过它在 `drop_last=False` 时被补齐为 world_size 的整数倍）。于是（[L257-L302](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L257-L302)）：

\[
E_{\max}=\left\lceil S_{\max}/B_{ep}\right\rceil,\qquad
S_{\max}=
\begin{cases}
D & \text{步数型（}D\text{ 为 max_duration）}\\[2pt]
N_{ep}\cdot B_{ep} & \text{ep 型}\\[2pt]
S+\left\lceil\dfrac{\max(T_{\text{target}}-T_{\text{seen}},0)}{T_{\text{batch}}}\right\rceil & \text{token 型}
\end{cases}
\]

\[
T_{\max}=
\begin{cases}
T_{\text{seen}}+\max(D-S,0)\cdot T_{\text{batch}} & \text{步数型}\\[2pt]
N_{ep}\cdot B_{ep}\cdot T_{\text{batch}} & \text{ep 型}\\[2pt]
T_{\text{target}} & \text{token 型}
\end{cases}
\]

注意 token 型的 \(S_{\max}\) 是**动态属性**——每次访问都从当前 \(S, T_{\text{seen}}\) 重算，恢复训练后自动对齐；而 `fit()` 入口只取一次快照来定 `stop_at`。两个易错点：`max()` 保证 token 型在目标已达成时 \(S_{\max}=S\)（不再追加步数）；除法用 `math.ceil` 而非整除（提交 dc7bbab2 「Makes stopping work the way we think it does」把 `//` 改成了 `ceil`，保证不足整批的余量也换算成一整步）。

#### 4.3.3 源码精读

**（1）派生属性五连。** [olmo/train.py:L249-L251](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L249-L251) 定义 \(T_{\text{batch}}\)（`tokens_per_batch`）；[L253-L255](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L253-L255) 定义 \(B_{ep}\)（`batches_per_epoch`，整除）；[L257-L259](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L257-L259) 定义 \(E_{\max}\)（`max_epochs`）。

**（2）max_steps 的三分支。** [olmo/train.py:L261-L279](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L261-L279)：int 直接返回（[L262-L264](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L262-L264)）；`"…T"` 先 `float()` 再 `int()` 解析出 \(T_{\text{target}}\)（注释明说是为处理科学计数法，[L266-L271](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L266-L271)）；`"…ep"` 剥掉末尾两个字符取 epoch 数乘 \(B_{ep}\)（[L272-L274](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L272-L274)）；不带单位的字符串按步数处理（[L275-L277](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L275-L277)）；其他类型抛 `TypeError`。

**（3）max_tokens 的三分支。** [olmo/train.py:L281-L302](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L281-L302)：注意步数型不是 \(D\cdot T_{\text{batch}}\)，而是 \(T_{\text{seen}}+\max(D-S,0)\cdot T_{\text{batch}}\)——**从当前进度折算剩余 token**，恢复训练后语义仍正确（「再训练 D−S 步对应的 token」）；ep 型是整段 epoch 的 token 总量；token 型直接返回目标值。

**（4）调度器联动。** [olmo/train.py:L304-L320](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L304-L320)：`units==steps` 时 `scheduler_max = max_steps`；`units==tokens` 时 `= max_tokens`。官方 1B stage1 的 `t_warmup: 8388608000` 换算成步数恰好是 \(8{,}388{,}608{,}000 / (512\times4096) = 4000\) 步——按 token 计量的调度器参数总可以用 \(T_{\text{batch}}\) 折算回步数来 sanity check。

**（5）官方配置的「文档化证据」。** token 型与 `stop_at` 的换算关系，官方配置里直接写成了注释。[configs/official-0425/OLMo2-1B-stage2-seed42.yaml:L86-L87](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage2-seed42.yaml#L86-L87)：

```yaml
max_duration: 50e9T
stop_at: 23852                  # round(50e9 / (512 * 4096)) + 10
```

验算：\(512\times4096 = 2{,}097{,}152\)，\(50\times10^9 / 2{,}097{,}152 \approx 23{,}841.86\)，四舍五入 23,842，加 10 得 23,852——与注释一致，也正等于 `fit()` 默认公式 `max_steps + 10` 的取值（stage2 因 `restore_dataloader: false`（[L83](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage2-seed42.yaml#L83)）进度从零起算，所以从零公式成立）。13B 的 stage2 配置用同一公式但 batch 不同：`stop_at: 11931  # round(100e9 / (2048 * 4096)) + 10`（[configs/official-1124/OLMo2-13B-stage2-seed1110-100B.yaml:L76-L77](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-1124/OLMo2-13B-stage2-seed1110-100B.yaml#L76-L77)）。tiny 配置则是「ep 型 + 显式 stop_at 封顶」的组合：[configs/tiny/OLMo-20M.yaml:L79-L80](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L79-L80) 同时给了 `max_duration: 1ep` 与 `stop_at: 406_934`，两道闸门谁先到谁生效。

**（6）stop_at / stop_after 配置。** [olmo/config.py:L1284-L1292](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1284-L1292)：`stop_at`「停在某步」、`stop_after`「从现在起再跑 N 步」；`fit()` 入口把后者折算进前者并取 min（[L1110-L1114](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1110-L1114)）。

#### 4.3.4 代码实践：手工推演三种 max_duration

**实践目标**：给定一组具体参数，手工推演 `max_duration` 为 `1000`、`"1ep"`、`"1000T"` 三种写法时 `max_steps`、`max_tokens`、默认 `stop_at` 的值，再用一个独立脚本核对你的算术。

**场景设定**（示例数值，形状模仿 tiny 配置的 \(B=1024\)、\(C=4096\)；数据集实例总数 \(N = 100{,}000{,}000\)；从零开始训练，\(S=0\)、\(T_{\text{seen}}=0\)）：

1. 先算基础量：\(T_{\text{batch}} = 1024\times4096 = 4{,}194{,}304\)；\(B_{ep} = \lfloor 10^8/1024\rfloor = 97{,}656\)（余 256 个实例——`batches_per_epoch` 属性直接整除丢弃它们，而这 256 个实例在 `drop_last=false` 时的真实去向见第 5 节的残批断言实验）。
2. 对三种 `max_duration` 各自套用 4.3.2 的公式，手算 \(S_{\max}\)、\(T_{\max}\)、默认 `stop_at = S_{\max}+10`，并预测实际停止步数（套用两道闸门公式 \(S_{\text{stop}}=\min(S_{\max}+10, \lceil S_{\max}/B_{ep}\rceil\cdot B_{ep})\)）。
3. 运行下面的核对脚本（**示例代码**：不依赖 torch，逐行复刻 [olmo/train.py:L261-L302](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L261-L302) 的分支逻辑，仅供本地推演核对，不是项目源码）：

```python
# max_duration_calc.py —— 复刻 Trainer.max_steps / max_tokens 的换算逻辑（示例代码）
import math

def tokens_per_batch(B, C):        # 对应 train.py L249-L251
    return B * C

def batches_per_epoch(N, B):       # 对应 train.py L253-L255
    return N // B

def max_steps(duration, S, T_seen, T_batch, B_ep):   # 对应 train.py L261-L279
    if isinstance(duration, int):
        return duration
    if duration.endswith("T"):
        target = int(float(duration[:-1].strip()))
        remaining = max(target - T_seen, 0)
        return S + math.ceil(remaining / T_batch)
    if duration.endswith("ep"):
        return int(duration[:-2].strip()) * B_ep
    return int(float(duration))

def max_tokens(duration, S, T_seen, T_batch, B_ep):  # 对应 train.py L281-L302
    if isinstance(duration, int):
        return T_seen + max(duration - S, 0) * T_batch
    if duration.endswith("T"):
        return int(float(duration[:-1].strip()))
    if duration.endswith("ep"):
        return int(duration[:-2].strip()) * B_ep * T_batch
    return T_seen + max(int(float(duration)) - S, 0) * T_batch

B, C, N = 1024, 4096, 100_000_000
T_batch, B_ep = tokens_per_batch(B, C), batches_per_epoch(N, B)
print(f"T_batch={T_batch}, B_ep={B_ep}")
for d in (1000, "1ep", "1000T"):
    s_max, t_max = max_steps(d, 0, 0, T_batch, B_ep), max_tokens(d, 0, 0, T_batch, B_ep)
    stop_at = s_max + 10                      # fit() L1115-L1116 的默认
    s_stop = min(stop_at, math.ceil(s_max / B_ep) * B_ep)   # 两道闸门谁先到
    print(f"max_duration={d!r:8} -> max_steps={s_max}, max_tokens={t_max}, "
          f"stop_at={stop_at}, 预计停止步数={s_stop}")

# 官方配置对账（configs/official-0425/OLMo2-1B-stage2-seed42.yaml L86-L87 的注释公式）
print("stage2 stop_at 注释验算:", round(50e9 / (512 * 4096)) + 10)
# 官方 1B stage1 的 t_warmup token→step 换算（scheduler.units=tokens）
print("t_warmup 折算步数:", 8_388_608_000 // (512 * 4096))
```

**需要观察的现象**：`"1000T"` 一行的 `max_steps`——token 预算不足一个全局批时，`ceil` 把它向上取整为 1 步；这一步实际会消费 \(T_{\text{batch}}=4{,}194{,}304\) 个 token 的记账（远超 1000），但损失计算按批内实际 token 归一化，记账超调只影响「计数」，不影响优化本身。同时注意它的默认 `stop_at=11`：两道闸门下预计停止步数是 \(\min(11, 1\times97{,}656)=11\)——token 型目标在当前 HEAD 下天然带 +10 步缓冲。

**预期结果**（参考答案，可与脚本输出逐项核对）：

| `max_duration` | \(S_{\max}\)（max_steps） | \(T_{\max}\)（max_tokens） | 默认 stop_at | 预计停止步数（两道闸门） |
| --- | --- | --- | --- | --- |
| `1000` | 1000 | 0 + 1000 × 4,194,304 = **4,194,304,000** | 1010 | \(\min(1010, \lceil1000/97656\rceil\times97656)=\min(1010, 97{,}656)=\mathbf{1010}\) |
| `"1ep"` | 1 × 97,656 = **97,656** | 97,656 × 4,194,304 = **409,598,951,424** | 97,666 | \(\min(97{,}666, 1\times97{,}656)=\mathbf{97{,}656}\)（ep 型由 epoch 穷尽精确截断） |
| `"1000T"` | 0 + ceil(1000/4,194,304) = **1** | **1000** | 11 | \(\min(11, 97{,}656)=\mathbf{11}\) |

附加对账输出：`stage2 stop_at 注释验算: 23852`（与官方注释一致）；`t_warmup 折算步数: 4000`（验证 token 计量的调度器参数换算）。

**结论性观察**：ep 型是三种写法中唯一「语义即精确」的；步数型与 token 型的实际停止点都落在 `stop_at = S_{\max}+10`（闸门 A 公式）。若需要一道比默认更紧（或更松）的独立封顶，可显式设置 `stop_at`——tiny 配置正是这么用的：在 `max_duration: 1ep` 之上再设 `stop_at: 406_934`，两道闸门谁先到谁生效（[configs/tiny/OLMo-20M.yaml:L79-L80](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L79-L80)）。

#### 4.3.5 小练习与答案

**练习 1**：官方 1B stage1 用 `max_duration: 4e12T`、`global_train_batch_size: 512`、`max_sequence_length: 4096`（[configs/official-0425/OLMo2-1B-stage1.yaml:L33](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L33)、[L86-L87](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L86-L87)）。从零训练时 `max_steps` 是多少？

**参考答案**：\(T_{\text{batch}}=512\times4096=2{,}097{,}152\)，\(S_{\max}=\lceil 4\times10^{12}/2{,}097{,}152\rceil=\lceil1{,}907{,}348.63\rceil=1{,}907{,}349\)。默认 `stop_at` 为 1,907,359。若用 4.3.4 的脚本核验：`max_steps("4e12T", 0, 0, 2_097_152, bpe)` 应输出 1907349。

**练习 2**：一次 token 型训练在第 \(S=100\) 步、\(T_{\text{seen}}=209{,}715{,}200\)（即 100 × 2,097,152）处中断，`max_duration="50e9T"`。重启后 `max_steps` 是多少？这体现了 token 型的什么性质？

**参考答案**：剩余 token 为 \(50\times10^9-209{,}715{,}200=49{,}790{,}284{,}800\)，除以 \(T_{\text{batch}}=2{,}097{,}152\) 得 23,741 余 1,799,168，向上取整 23,742 步，\(S_{\max}=100+23{,}742=23{,}842\)。注意这个终点与从零起算的 \(\lceil 50\times10^9/2{,}097{,}152\rceil=23{,}842\) 完全一致——因为中断点恰好在批的整数倍上（100 步 × 每步 token 数），两套算法殊途同归。体现 token 型的**动态性**：`max_steps` 每次访问都从当前进度重算（[L265-L271](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L265-L271)），恢复后目标自动对齐剩余 token，不需要人工换算「已经训了多少、还剩多少」。

**练习 3**：为什么 `max_tokens` 对步数型的定义是 \(T_{\text{seen}}+\max(D-S,0)\cdot T_{\text{batch}}\) 而不是简单的 \(D\cdot T_{\text{batch}}\)？

**参考答案**：`max_tokens` 的唯一消费者是 token 计量调度器的 `scheduler_max`（[L314-L320](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L314-L320)），它必须是**绝对坐标**（累计 token 轴上的终点）。恢复训练时 \(T_{\text{seen}}>0\)，若按 \(D\cdot T_{\text{batch}}\) 计算会把终点定在历史进度之内，cosine 曲线瞬间「过终点」直接落到衰减终值。从当前进度折算「剩余步数 × 每步 token」才是正确的绝对终点；`max(…,0)` 防御的是已超训（\(S>D\)）时不产生负数终点。

## 5. 综合实践：在本地 CPU 上真实跑一次 fit()

前面所有实践都是读代码与纸面推演，本节的综合实践把整讲内容串成一次**真实可运行**的最小 `fit()`：用仓库自带的 [test_fixtures/train_tiny.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/test_fixtures/train_tiny.yaml)（一个 d_model=128、4 层、`max_duration: 4` 的迷你配置，被 [tests/grad_norm_test.py:L230-L237](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/grad_norm_test.py#L230-L237) 使用），在 CPU 上完整跑一遍主循环，先预测、后验证。

**实践目标**：亲眼看到 `fit()` 主循环的每个组成部分——`[step=N/4,epoch=0]` 控制台输出、`max_duration` 与 `stop_at` 两道闸门的实际行为、入口的预保存自检、收尾保存——并解释观察到的每一个现象。

**操作步骤**：

1. **准备数据**（CI 同款命令，见 [.github/workflows/main.yml:L69-L73](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/.github/workflows/main.yml#L69-L73)）：

   ```bash
   python scripts/prepare_memmap_dataset.py test_fixtures/*.json.gz -o /tmp/c4-sample.npy --validate --ack-deprecated
   ```

   该脚本在 [u2-l3](u2-l3-prepare-dataset.md) 已精读，产出的是裸 token 数组。可用 `ls -l /tmp/c4-sample.npy` 查看字节数并除以 2（uint16）得到 token 总数 \(T_{\text{all}}\)。

2. **先做预测**（纸面）：实例数 \(N=\lfloor T_{\text{all}}/512\rfloor\)（chunk_size = `max_sequence_length: 512`，见 [test_fixtures/train_tiny.yaml:L13](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/test_fixtures/train_tiny.yaml#L13)）。单进程下 \(B_{ep}=\lfloor N/8\rfloor\)（`global_train_batch_size: 8`，[L34](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/test_fixtures/train_tiny.yaml#L34)）。`max_duration: 4`（[L33](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/test_fixtures/train_tiny.yaml#L33)）→ 默认 `stop_at = 14`，`max_epochs = \lceil4/B_{ep}\rceil`。用 4.3.2 的两道闸门公式预测实际停止步数，并预测：控制台最后一行的 `[step=N/4,...]` 中 N 会不会大于 4？
3. **第一跑（故意不加 drop_last）**：

   ```bash
   python scripts/train.py test_fixtures/train_tiny.yaml --run_name=fit-demo
   ```

   （`--run_name` 必须给：[scripts/train.py:L56-L58](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L56-L58) 强制要求；CPU 机器上入口会自动切换到 single/CPU 策略，见 [u4-l1](u4-l1-train-entry.md)。）

4. **第二跑（补上 drop_last）**：

   ```bash
   python scripts/train.py test_fixtures/train_tiny.yaml --run_name=fit-demo --data.drop_last=true
   ```

5. **逐项核对**下面「需要观察的现象」清单，并把每项现象对应回 4.2 的工序编号。

**需要观察的现象**：

- 入口日志按序出现 `Saving pre-train checkpoint...` → `Checkpoint saved to ...` → `Attempting to load pre-train checkpoint...` → `Checkpoint successfully loaded`（[scripts/train.py:L331-L341](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L331-L341)；single 策略的检查点类型是 unsharded，且入口会把未设置的 `save_interval_unsharded` 补成 `save_interval` 的默认值 1000，[L318-L325](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L318-L325)），随后 `/tmp/olmo-train-tiny/` 下出现 `step0-unsharded/`；
- 每步一行 `[step=k/4,epoch=0]` 指标块（`console_log_interval` 未设置，默认 1，[olmo/config.py:L1208-L1211](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1208-L1211)），含 `train/CrossEntropyLoss`、`train/Perplexity`、`throughput/*`；**第 1 步没有** `throughput/device/tokens_per_second` 与 `batches_per_second` 两个键——首个 batch 被排除在计时窗口外（`record=not first_batch`，[L1216-L1221](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1216-L1221)）；
- 控制台看不到任何 `optim/learning_rate_group*`（LRMonitor 指标被控制台过滤器隐藏，[L985-L987](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L985-L987)）；
- 第一跑的两种可能结局，取决于 \(N\bmod 8\) 是否为 0：若非 0，epoch 末尾的残批触发记账断言 `assert batch_size == self.cfg.device_train_batch_size`（[L1207-L1208](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1207-L1208)）报 `AssertionError`——这正是 4.2.3 工序 1 讲的「批均匀性假设」的守卫线，源码注释也点明该假设「at least when drop_last=True」才成立；若恰为 0，第一跑与第二跑同样干净结束；
- 第二跑干净结束。停止步数取决于两道闸门谁先到：若 \(B_{ep}\ge 14\)，最后一步是 `[step=14/4,...]`（闸门 A，`stop_at=14`）；若 \(B_{ep}<14\)，日志出现 `Training epoch complete`（闸门 B，epoch 穷尽，[L1348-L1356](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1348-L1356)）且停止步数为 \(\lceil4/B_{ep}\rceil\cdot B_{ep}\)。**两种情况下停止步数都可能大于 4**——这就是 +10 缓冲与 epoch 粒度的直观呈现；
- 结束前的收尾保存 `Saving final unsharded model checkpoint...`（[L1360-L1368](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1360-L1368)）：`last_unsharded_checkpoint_step` 还是预保存时的 0，不等于当前步，因此补存 `step{N}-unsharded/`。

**预期结果**：

- 你在第 2 步写下的预测（停止步数、最后一步日志、是否出现 "Training epoch complete"）与实际运行逐项吻合；若不吻合，回到 4.3.2 检查是公式套错还是 \(B_{ep}\) 算错；
- 第一跑（若报 AssertionError）与第二跑的对照，让你亲眼确认「`fit()` 的记账假设依赖 `drop_last`」这一工程约束；
- `/tmp/olmo-train-tiny/` 最终含：`config.yaml`、`data-indices/rank0.tsv.gz`（每步喂进模型的数据实例索引，对应 4.1.3 的 `indices_file`）、`train_data/`、`step0-unsharded/`、`step{N}-unsharded/` 与 `latest-unsharded` 符号链接——检查点账本与数据审计线索都在。

**待本地验证**：本实践依赖 (a) 已按 [u1-l1](u1-l1-project-overview.md) 安装 `pip install -e .[all]`；(b) `tokenizer.identifier: "gpt2"`（[test_fixtures/train_tiny.yaml:L30-L31](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/test_fixtures/train_tiny.yaml#L30-L31)）首次需联网从 HF Hub 拉取词表（或已有本地缓存）；(c) 真实的停止步数取决于 `/tmp/c4-sample.npy` 的 token 总量，作者无法在此环境代跑，具体数值以你的预测-验证对照为准。

## 6. 本讲小结

- **Trainer 是账本**：状态字段分三类——进度三轴（`global_step` / `global_train_examples_seen_this_epoch` / `global_train_tokens_seen`，分别服务节拍、dataloader 恢复、token 计量）、检查点账本（三个路径列表 + 两个 `last_*_step`）、损失跟踪（`cur/min_train_loss` 服务早停）；它们经 `trainer_state_dict` 进 checkpoint、经 `load_trainer_state_dict` 回填，损失跟踪与 `last_*_step` 不落盘。
- **恢复策略是细粒度的**：`restore_dataloader=false` 让进度归零（官方 stage2 退火的标准姿势）、`fast_forward_batches` 跳过嫌疑数据但不计入 token 轴、恢复后学习率按当前配置重算——这些开关共同支撑「loss spike 后重启」的工程实践。
- **fit() 是固定工序序列**：每个 batch 按记账（带均匀批断言）→ train_step → 日志 → 取消检查 → 存分片/临时检查点 → 存非分片检查点 → 评估 → 刹车判断的顺序执行；所有「可能」动作都挂在 `global_step % interval` 节拍器上，间隔全部来自 TrainConfig；取消检查只在 rank 0 执行、经 `synchronize_flag` 广播，全程只发起一次。
- **双层循环用 for-else 分岔**：内层自然耗尽 → epoch+1、计数清零、按新 epoch reshuffle；内层被 break → 连带跳出外层进收尾保存。ep 型时长正是靠 epoch 穷尽实现**精确停止**。
- **max_duration 三种单位换算成派生属性**：步数 \(S_{\max}=D\)、ep 型 \(S_{\max}=N_{ep}\cdot B_{ep}\)、token 型 \(S_{\max}=S+\lceil\max(T_{\text{target}}-T_{\text{seen}},0)/T_{\text{batch}}\rceil\)（动态属性，恢复自动对齐）；token 型与步数型的实际停止点由 `stop_at = S_{\max}+10` 这道闸门兜底，官方 stage2 配置的 `stop_at` 注释就是该公式的文档化。
- **监控与停止协作**：SpeedMonitor 用滑动窗口算吞吐、存检查点和评估后都 `reset()` 防污染；LRMonitor 的学习率指标只进 wandb；`time_limit`/早停/wandb 标签三种取消源可把 `stop_at` 收紧到 `当前步 + extra_steps`。

## 7. 下一步学习建议

本讲把主循环的「骨架」走完了，但刻意把两个深层留给后续讲义：

1. **[u4-l3 微批次切分、梯度累积与损失计算](u4-l3-microbatch-loss.md)**——工序 2 里 `train_step(batch)` 内部的第一层：`split_batch` 如何按 `device_train_microbatch_size` 切微批次、DDP `no_sync` 为何只加在非最后微批次、损失如何按 token 数归一化（可先读 [olmo/train.py:L759-L830](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L759-L830)）。
2. **[u4-l4 train_step：梯度裁剪、学习率更新与指标收集](u4-l4-train-step.md)**——更深一层：`clip_grads_and_collect_metrics` 的两种裁剪模式、`scheduler.get_lr` 如何消费本讲的 `scheduler_current/scheduler_max`（建议先读 [olmo/optim.py:L659-L676](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L659-L676) 的接口）。

若你更关心检查点侧，[u6-l1 Checkpointer 抽象与 FullCheckpointer](u6-l1-checkpointer-base.md) 将拆开本讲只当黑盒调用的 `save_checkpoint`/`restore_checkpoint`；若想扩展评估侧，[u4-l5 训练中的评估循环](u4-l5-eval-loop.md) 精读 `eval()` 与 `build_evaluators`。无论走哪条线，建议带着本讲综合实践留下的观察点去读：`/tmp/olmo-train-tiny/step0-unsharded/` 里那份真实产物，就是下一讲的活教材。
