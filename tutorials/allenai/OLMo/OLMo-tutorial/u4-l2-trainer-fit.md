# u4-l2 Trainer 状态机与 fit 主循环

## 1. 本讲目标

上一讲（u4-l1）我们看到 `scripts/train.py` 把模型、优化器、调度器、dataloader、评估器组装成一个 `Trainer`，然后调用 `trainer.fit()`。本讲就钻进 `fit()` 内部，读完本讲你应该能：

1. 说出 `Trainer` 这个 dataclass 里每个**状态字段**（`global_step`、`global_train_tokens_seen`、`epoch`、三个 checkpoint 列表、loss 跟踪等）各自的用途，以及它们如何被 `fit()` 循环一步步推进、如何被序列化进 checkpoint。
2. 掌握 `max_duration` 三种写法——整数（步数）、`"1ep"`（epoch）、`"1000T"`（token）——分别如何换算成 `max_steps` 与 `max_tokens`，以及 `stop_at` 的 `+10` 缓冲约定。
3. 理清 `fit()` 循环中日志、评估、checkpoint 保存、取消检查这四类动作的**触发条件**，能独立画出主循环流程图。

## 2. 前置知识

- **`Trainer` 是什么**：一个 Python `@dataclass`，同时充当「组件容器」（持有 model、optim、dataloader 等引用）和「状态机」（记录训练进行到哪了）。dataclass 的字段带默认值，所以「状态字段」在构造时不需要显式传入。
- **`@property`（属性）**：Python 里被 `@property` 装饰的方法可以像字段一样读（`trainer.max_steps`），但每次读都会重新计算。本讲的 `max_steps`、`max_tokens`、`max_epochs` 都是属性——这一点对理解「T 型时长是动态的」至关重要。
- **三种计数单位**：一个 *step* 消费一个全局批；一个全局批 = `global_train_batch_size` 个样本（*example*）；预训练时每个样本固定长 `max_sequence_length`，所以每个 step 消费 `global_train_batch_size × max_sequence_length` 个 *token*。
- **Python 的 `for-else` 语法**：`for` 循环可以带 `else` 子句——循环**没有被 `break`、自然耗尽**时才执行 `else`。`fit()` 用它区分「一个 epoch 正常跑完」和「中途被叫停」。
- **分布式术语回顾**（u4-l1）：`rank` / `world_size`、rank 0 常负责打印日志和对外请求；`synchronize_flag` 把一个布尔值广播到所有 rank，保证大家「同时知道」训练被取消了。
- **`IterableDataset.total_size`**（u2-l4）：训练数据集被 `IterableDataset` 包裹后暴露的全局实例总数，本讲 `batches_per_epoch` 就由它推导。

## 3. 本讲源码地图

| 文件 | 作用 |
|---|---|
| [olmo/train.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py) | 本讲主战场：`Trainer` dataclass（状态字段、`max_*` 属性、`trainer_state_dict`）、`SpeedMonitor`/`LRMonitor`、`check_if_cancelled`、`fit()` 主循环 |
| [olmo/config.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py) | `TrainConfig` 中所有「时长与间隔」字段：`max_duration`、`stop_at`/`stop_after`、`eval_interval`、`save_interval*`、`console_log_interval`、`canceled_check_interval`，以及 `SchedulerUnits` |
| [scripts/train.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py) | `Trainer` 的组装点（上一讲已通读，本讲只引用组装处与开训前 checkpoint 补丁） |
| [tests/grad_norm_test.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/grad_norm_test.py) | 仓库里真正「加载 tiny 夹具配置跑短训练」的测试，本讲实践任务以它的用法为模板 |
| [test_fixtures/train_tiny.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/test_fixtures/train_tiny.yaml) | 单机可跑的迷你训练配置（`max_duration: 4`），实践的配置底座 |
| [olmo/data/__init__.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py) 与 [olmo/data/iterable_dataset.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py) | `build_train_dataloader` 如何把 `IterableDataset` 塞进 DataLoader；`total_size` 的推导（`batches_per_epoch` 的数据来源） |
| [tests/train_test.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/train_test.py) | 说明：这个文件**只包含一个 GPU 上的 fused loss 数值一致性测试**（`test_fused_loss`，[tests/train_test.py:14](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/train_test.py#L14)），并不涉及 `fit()` 或 `max_duration`；真正加载 `train_tiny.yaml` 的短训练测试是 `tests/grad_norm_test.py` 和 `tests/eval/downstream_test.py` |
| [configs/official-1124/OLMo2-7B-stage1.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-1124/OLMo2-7B-stage1.yaml) 等官方配置 | 三种 `max_duration` 写法与显式 `stop_at` 的真实生产用例 |

## 4. 核心概念与源码讲解

### 4.1 Trainer 状态机：一个 dataclass 装下全部训练进度

#### 4.1.1 概念说明

把 `fit()` 想成一台长跑计圈器：它每处理一个 batch 就要回答三个问题——「跑了几步？」「这圈跑到哪了？」「总共喂了多少 token？」。这三个答案就存在 `Trainer` 的字段里。之所以称之为「状态机」，是因为：

1. 这些字段**只随训练事件改变**（每个 batch +1、每个 epoch 归零一次、从 checkpoint 恢复时被整体覆盖）；
2. 循环里所有"到点了吗"的判断（要不要评估、要不要存盘、要不要停）都**只读这些字段**，不依赖任何外部状态；
3. 整组字段可以被 `trainer_state_dict()` 一次性快照、也可以从 checkpoint 一次性恢复——这正是断点续训的基础（细节在 u6 展开）。

#### 4.1.2 核心流程

`Trainer` 的字段分两类。**组件字段**（构造时必填）：`cfg`、`model`、`dist_model`、`optim`、`scheduler`、`train_loader`、`device`、`evaluators`；**状态字段**（带默认值）：

| 字段 | 含义 | 谁改它 |
|---|---|---|
| `epoch` | 当前第几个 epoch（从 0 数），`None` 表示还没开始 | `fit()` 的 epoch 循环；checkpoint 恢复 |
| `global_step` | 全局已完成的全局批数 | 每个 batch `+= 1` |
| `global_train_examples_seen_this_epoch` | 本 epoch 内已见的全局样本数，用于重启时恢复 dataloader 位置 | 每个 batch `+= 全局批大小`；epoch 末归零 |
| `global_train_tokens_seen` | 训练至今累计喂过的 token 总数 | 每个 batch `+= 全局批大小 × 序列长` |
| `checkpoints` / `unsharded_checkpoints` / `ephemeral_checkpoints` | 三类已保存 checkpoint 的目录列表 | `save_checkpoint()` |
| `min_train_loss` / `cur_train_loss` | 历史最小训练 loss / 最近一步 loss，供 early stopping 用 | `train_step()` |
| `last_sharded_checkpoint_step` / `last_unsharded_checkpoint_step` | 上次分片/非分片保存发生在哪一步，用于避免重复保存 | `save_checkpoint()` |

每个 batch 的状态演化（伪代码）：

```text
global_step                        += 1
global_train_examples_seen_this_epoch += batch_size × world_size
global_train_tokens_seen           += batch_size × world_size × seq_len
```

由于 `fit()` 内有断言保证每个 batch 的 `seq_len`、`batch_size` 恒定（见 4.2.3），累计 token 数恒等于 `global_step × tokens_per_batch`——这是后面 `max_duration` 换算成立的前提。

#### 4.1.3 源码精读

**状态字段的定义**。[olmo/train.py:208-235](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L208-L235) 声明了 `@dataclass class Trainer`：前 8 个无默认值的字段是组件引用，其后全部是带默认值的状态字段。注意 `global_train_examples_seen_this_epoch` 与 `global_train_tokens_seen` 各自带 docstring 说明用途（前缀计数器服务于 dataloader 恢复，token 计数器服务于真实训练量统计）：

```python
@dataclass
class Trainer:
    cfg: TrainConfig
    model: OLMo
    ...
    epoch: Optional[int] = None
    global_step: int = 0
    global_train_examples_seen_this_epoch: int = 0
    global_train_tokens_seen: int = 0
    checkpoints: List[Path] = field(default_factory=list)
    ...
```

**两个基础换算属性**。[olmo/train.py:249-255](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L249-L255) 定义 `tokens_per_batch`（每步 token 数）与 `batches_per_epoch`（每 epoch 全局批数）。后者用 `dataset.total_size`（即 `IterableDataset` 的全局实例数）整除全局批大小——u2-l4 讲过的确定性重排数据集在这里被拿来当「epoch 容量」用：

```python
@property
def tokens_per_batch(self) -> int:
    return self.cfg.global_train_batch_size * self.cfg.model.max_sequence_length

@property
def batches_per_epoch(self) -> int:
    return self.dataset.total_size // self.cfg.global_train_batch_size
```

而 `total_size` 本身在 [olmo/data/iterable_dataset.py:57-65](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L57-L65) 推导：单进程时就是底层数据集长度乘以 world_size。

**状态快照**。[olmo/train.py:322-339](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L322-L339) 的 `trainer_state_dict()` 把上表所有字段加上 **5 份 RNG 随机数状态**（Python / NumPy / torch / CUDA / MPS）打包成字典。它在 [olmo/train.py:481-489](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L481-L489) 被 `save_checkpoint` 原样传给 checkpointer——也就是说，**checkpoint 里的训练进度 = 这一个字典**。

**状态恢复**。[olmo/train.py:341-401](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L341-L401) 的 `load_trainer_state_dict()` 有三个值得注意的分支：

- 恢复 checkpoint 列表时只保留仍存在于 `save_folder` 下的目录（343-357 行）；
- `cfg.restore_dataloader=False` 时（376-380 行）**四个进度计数器全部清零**——这是「换数据集重训但复用模型权重」的开关；
- `cfg.fast_forward_batches=N` 时（393-401 行）只把 `N × 全局批大小` 加到 `global_train_examples_seen_this_epoch`（用于跳过引发 loss spike 的那批数据），而**刻意不加** `global_train_tokens_seen`——源码注释明说：token 计数器只统计真正训练过的 token。

**loss 跟踪**。[olmo/train.py:897-900](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L897-L900) 在每个 `train_step` 末尾更新 `cur_train_loss` 与 `min_train_loss`，并产出 `train/CrossEntropyLoss`、`train/Perplexity` 两个指标。`min_train_loss` 稍后会被取消检查的 early stopping 分支消费（见 4.2.3）。

**组装点**。[scripts/train.py:249-261](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L249-L261) 用 `with Trainer(...) as trainer:` 构造并进入训练，注意 `epoch=cfg.epoch` 这个参数——新起跑时是 `None`，从配置里也可以显式指定从第几圈开始（[TrainConfig.epoch](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L963-L966)）。

#### 4.1.4 代码实践

1. **实践目标**：亲眼看到「状态机快照」长什么样，确认它包含哪些字段。
2. **操作步骤**：先完成 4.3.4 的准备步骤（生成 `/tmp/fake-tokens.npy`、`build_train_dataloader`），得到最小 `Trainer` 后，**手动模拟 3 个 batch 的记账**，再打印 `trainer_state_dict()`（示例代码）：

   ```python
   # 在 4.3.4 脚本末尾追加（示例代码）
   trainer.cfg.max_duration = 4
   # 模拟 fit() 循环 3 个 batch 的记账（对应 train.py:1210-1212）
   trainer.global_step = 3
   trainer.global_train_examples_seen_this_epoch = 3 * 8
   trainer.global_train_tokens_seen = 3 * 4096
   state = trainer.trainer_state_dict()
   print({k: v for k, v in state.items() if k != "rng"})
   print("rng keys:", list(state["rng"].keys()))
   ```

3. **需要观察的现象**：字典里出现 4.1.2 表格中的全部字段名，且数值等于你手动设置的值；`rng` 下有 `python`、`numpy`、`torch`、`cuda`、`mps` 五个键（无 GPU 的机器上 `cuda` 为 `None`）。
4. **预期结果**：`global_step=3`、`global_train_examples_seen_this_epoch=24`、`global_train_tokens_seen=12288`、三个 checkpoint 列表为空、`world_size=1`。RNG 状态部分为待本地验证（不同环境可见性略有差异，无 CUDA/MPS 时对应项为 `None`）。

#### 4.1.5 小练习与答案

**练习 1**：以 `restore_dataloader=False` 从 checkpoint 重启时，哪四个字段被清零？为什么这样做不会丢模型？
答案：见 [olmo/train.py:376-380](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L376-L380)：`epoch`、`global_step`、`global_train_tokens_seen`、`global_train_examples_seen_this_epoch` 全部归零。模型权重由 checkpointer 从 checkpoint 单独恢复，不受此开关影响；该开关只是「进度从零重新计」，典型用途是换一份数据继续训。

**练习 2**：`fast_forward_batches=5` 会加到哪个计数器？刻意不加哪个，为什么？
答案：加 `global_train_examples_seen_this_epoch`（[olmo/train.py:397-399](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L397-L399)），因为它的职责就是挪动 dataloader 位置；不加 `global_train_tokens_seen`（400-401 行注释），因为这些数据被跳过、没有真正参与训练，不应计入真实训练量。

**练习 3**：`min_train_loss` 在哪里被消费？
答案：在取消检查的 early stopping 分支——[olmo/train.py:1067-1074](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1067-L1074)：当 `cur_train_loss > early_stopping_factor × min_train_loss`（且已过 warmup）时请求取消训练。

### 4.2 fit() 主循环：一个 batch 要过的八道关卡

#### 4.2.1 概念说明

`fit()` 是一个**双层 for 循环 + 一个收尾块**：外层迭代 epoch，内层迭代 dataloader 产出的 batch。每个 batch 在内层循环里按固定顺序通过八道关卡：记账 → 训练一步 → 控制台日志 → wandb 日志 → 取消检查 → 存分片 checkpoint → 存非分片 checkpoint → 评估。每道关卡都是「到点了吗？」式的条件判断，判断依据全部来自 4.1 的状态字段与 `TrainConfig` 里的各 `*_interval` 字段。

两个配套监视器让每条日志更有信息量：`SpeedMonitor` 用滑动窗口统计吞吐（tokens/s、GFLOPs），`LRMonitor` 读出各参数组的当前学习率。

#### 4.2.2 核心流程

`fit()` 的骨架（文字流程图，完整版见 4.2.4 实践答案）：

```text
fit()
 ├─ ⓪ 初始化：定格 stop_at；记开始时间；按需关自动 GC；
 │     （load_path 且已有进度且 eval_on_load → 先评估一次）
 │     dist_model.train()；初始化 SpeedMonitor / LRMonitor
 └─ for epoch in range(self.epoch or 0, self.max_epochs):   ← 外层
     └─ for batch in train_loader:                          ← 内层
          ① 记账（三计数器 +=）
          ② speed_monitor.batch_start(...)
          ③ train_step(batch)   ← 真正的前向/反向/更新（u4-l3/u4-l4 展开）
          ④ console 日志 ⑤ wandb 日志
          ⑥ 取消检查（每 canceled_check_interval 步，rank 0 查 + 广播）
          ⑦ 存分片 checkpoint（FSDP；save_interval 或已取消）
             └─ 未命中则试 ephemeral 分片（save_interval_ephemeral）
          ⑧ 存非分片 checkpoint（save_interval_unsharded）
          ⑨ 评估（eval_interval 到点，或 global_step ≥ stop_at）
          ⑩ global_step ≥ stop_at？→ break
          ⑪ gen1 GC（gen1_gc_interval）
     else:  ← 内层自然耗尽（epoch 正常跑完）
          epoch+1；本 epoch 样本计数清零；start_index=0；
          未到 max_epochs 则 dataset.reshuffle(新 epoch)
     （若内层被 break，则再 break 外层）
 └─ 收尾：按需保存最终 checkpoint
```

各关卡的触发条件一览（默认值见 `TrainConfig`）：

| 关卡 | 触发条件 | 默认间隔 |
|---|---|---|
| console 日志 | `global_step % console_log_interval == 0`（rank 0 打全量指标，其余 rank 只打一行步号） | 1（[config.py:1208-1211](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1208-L1211)） |
| wandb 日志 | wandb 已启用且 `step % wandb.log_interval == 0` | 1（[config.py:700](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L700)） |
| 取消检查 | `step % canceled_check_interval == 0` 且尚未发起取消 | 50（[config.py:1031-1034](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1031-L1034)） |
| 分片保存 | FSDP 且（已取消 或 `step % save_interval == 0`）且 `save_num_checkpoints_to_keep != 0` | 1000（[config.py:1036-1039](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1036-L1039)） |
| ephemeral 保存 | 未命中上一条且 `step % save_interval_ephemeral == 0` | `None`（关闭，[config.py:1048-1058](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1048-L1058)） |
| 非分片保存 | `step % save_interval_unsharded == 0` 且 `save_num_unsharded_checkpoints_to_keep != 0` | `None`（关闭，[config.py:1041-1046](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1041-L1046)） |
| 评估 | 未取消 且（`step % eval_interval == 0` 或 `step ≥ stop_at`） | 1000（[config.py:1011-1014](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1011-L1014)） |
| 停机 | `global_step ≥ stop_at` → break | —— |

#### 4.2.3 源码精读

**⓪ 开场：定格停机步**。[olmo/train.py:1109-1116](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1109-L1116)：`stop_after`（「再训 N 步」）会折算进 `cfg.stop_at`；若两者都没设，则 **`cfg.stop_at = self.max_steps + 10`**。这个 `+10` 是刻意约定——官方 stage2 退火配置把同一个数显式写了出来并附注释，例如 [configs/official-0425/OLMo2-1B-stage2-seed42.yaml:86-87](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage2-seed42.yaml#L86-L87)：`max_duration: 50e9T` 配 `stop_at: 23852  # round(50e9 / (512 * 4096)) + 10`——即 token 预算换算成整数步后多留 10 步收尾缓冲；缓冲还保证停机前最后一步必然满足 `global_step ≥ stop_at`、从而触发一次收尾评估。

接着 [olmo/train.py:1118-1143](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1118-L1143) 完成初始化：记录 `_start_time`（取消检查里的 `time_limit` 以它为起点）；当 `gen1_gc_interval` 非空时先 `gc.disable()` 关闭 Python 自动垃圾回收（FSDP 与自动 GC 配合不佳，配置说明见 [config.py:1213-1217](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1213-L1217)），之后每步手动 `gc.collect(1)` 只回收第一代；若从 checkpoint 恢复且 `eval_on_load`，先跑一轮评估对齐基线；最后 `dist_model.train()` 并初始化两个监视器：

```python
speed_monitor = SpeedMonitor(self.cfg.speed_monitor)
lr_monitor = LRMonitor(self.optim)
```

**①②③ 记账与训练**。[olmo/train.py:1197-1226](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1197-L1226)：内层循环先做两道断言——`seq_len == max_sequence_length`、`batch_size == device_train_batch_size`——源码注释解释：统计 token 数时假定每个 batch 大小相同，与其每步做一次跨 rank 通信，不如用断言在假设被破坏时立刻报错。然后三计数器自增（1210-1212 行，即 4.1.2 的伪代码），喂给 `speed_monitor.batch_start`（首个 batch `record=False`，排除编译等一次性开销对吞吐的污染），再调用 `self.train_step(batch, reduce_global_loss=should_log_this_step)`——注意 `reduce_global_loss` 参数：**只有需要打日志的步才跨 rank 聚合 loss**，省下其余步的通信（细节 u4-l4 展开）。

**④⑤ 日志**。[olmo/train.py:1237-1253](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1237-L1253)：console 日志按 `console_log_interval` 打印 `[step=N/max_steps,epoch=E]` 前缀加全量指标（rank 0），wandb 按 `wandb.log_interval` 上报。是否值得为此步收集额外指标由 [should_log_this_step（train.py:1003-1009）](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1003-L1009)判断——console 或 wandb 任一到点即为真；为真时才把 SpeedMonitor、系统指标（[train.py:956-962](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L956-L962)，每 10 步读一次峰值显存）、LRMonitor 的结果并入 metrics（[train.py:1229-1235](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1229-L1235)）。

**⑥ 取消检查**。[olmo/train.py:1255-1259](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1255-L1259) 每 `canceled_check_interval` 步调用一次 `check_if_cancelled`。其实现见 [olmo/train.py:1057-1107](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1057-L1107)，**只有 rank 0** 做三类真检查：

1. `time_limit`：训练耗时（秒）超限（[config.py:1255-1258](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1255-L1258)）；
2. early stopping：`cur_train_loss > early_stopping_factor × min_train_loss` 且已过 `t_warmup`；
3. W&B 标签：有人给 run 打了 `cancel` / `canceled` / `cancelled` 标签——这是「在网页上一键优雅停机」的通道。

结论经 `synchronize_flag` 广播给所有 rank（1093 行）；命中取消后 `stop_at` 收紧为 `min(stop_at, 当前步 + extra_steps)`，`extra_steps` 默认取 `extra_steps_after_cancel=10`（[config.py:1260-1265](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1260-L1265)，其文档说明用途：取消后多走几步，让重启后的指标有一段重叠）。取消检查每步都做的代价不小，所以才有 `canceled_check_interval` 这个默认 50 的节流阀。

**⑦ 分片保存与 ephemeral 保存**。[olmo/train.py:1261-1294](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1261-L1294)：分片 checkpoint 只在 FSDP 策略下保存（DDP 的梯度不分片，存分片无意义）；命中 `save_interval` 或已取消时保存正式分片，并**清空全部 ephemeral checkpoint**（1276-1277 行）；否则若 `save_interval_ephemeral` 到点则存一份临时分片（只留最近一份，崩溃保护用，语义见 [config.py:1048-1058](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1048-L1058)）。每次保存后都 `speed_monitor.reset()`（1279-1280 行）——存盘耗时不许污染吞吐统计。取消后的那次保存是「最终 checkpoint」，之后 `save_checkpoints=False`（1283-1284 行）封死后续保存。

**⑧ 非分片保存**。[olmo/train.py:1296-1309](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1296-L1309)：源码注释点明「DDP 下走的就是这段」——大模型存非分片代价高，所以默认 `save_interval_unsharded=None` 关闭；但注意 [scripts/train.py:300-326](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L300-L326) 在 DDP/single 策略下会自动把 `save_interval_unsharded` 补成 `save_interval`，保证这两种策略也有周期性可恢复的 checkpoint。

**⑨ 评估**。[olmo/train.py:1311-1325](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1311-L1325)：两个触发条件是「到 `eval_interval`」或「到达 `stop_at`」（后者保证停机前必有最后一次评估）。`self.eval()` 会把模型切到 eval 模式、逐评估器跑 `eval_loader` 并 `compute_metrics`（流程见 [olmo/train.py:1011-1055](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1011-L1055)，`eval_subset_num_batches` 在此限制每个评估器最多跑多少批）；评估后同样重置 SpeedMonitor 并把模型切回 `train()` 模式。

**⑩⑪ 停机判定与 epoch 切换**。[olmo/train.py:1327-1358](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1327-L1358) 是本讲最精巧的一段：

```python
if self.global_step >= stop_at:
    break                 # 跳出内层 → 外层的 break 紧随其后
...
else:                     # 内层 for 自然耗尽（epoch 跑完）才执行
    log.info("Training epoch complete")
    self.epoch = epoch + 1
    self.global_train_examples_seen_this_epoch = 0
    self.dataset.start_index = 0
    if self.epoch < self.max_epochs:
        self.dataset.reshuffle(self.epoch)   # 换 seed 重新洗牌（u2-l4）
    continue
break                      # 外层 break：内层是被 stop_at 叫停的
```

`for-else` 在这里承担语义分岔：epoch 自然跑完 → 状态推进到下一圈（epoch+1、本圈样本计数清零、`start_index` 归零、按新 epoch 重洗数据，衔接 u2-l4 的可复现重排）；被 `stop_at` 叫停 → 直接双层跳出。

**收尾**。[olmo/train.py:1360-1376](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1360-L1376)：若 `save_interval_unsharded` 已设置且这一步还没存过非分片，就补存一份 `step{N}-unsharded`（目录命名见 [train.py:449-475](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L449-L475)，非分片后缀 `-unsharded`、分片无后缀）；否则在 FSDP 且允许保留时补存分片。`last_*_checkpoint_step` 字段在这里防止重复保存同一步。

**两个监视器**。[olmo/train.py:67-112](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L67-L112) 的 `SpeedMonitor` 维护两个双端队列（时间戳、本设备区间 token 数），窗口大小由 `SpeedMonitorConfig.window_size`（默认 100，[config.py:703-706](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L703-L706)）控制；`check()` 产出 `throughput/device/tokens_per_second`、`throughput/total_training_Gflops` 等指标（GFLOPs 由模型每 token 前向/反向 FLOPs 乘累计 token 数换算，见 [train.py:84-86](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L84-L86)）。[olmo/train.py:115-121](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L115-L121) 的 `LRMonitor` 极简：直接把每个参数组当前的 `lr` 读成 `optim/learning_rate_group{i}` 指标。

#### 4.2.4 代码实践

1. **实践目标**：合上讲义，凭源码画出 `fit()` 主循环流程图（epoch → batch → log → eval → save → canceled check 的完整顺序与嵌套关系）。
2. **操作步骤**：只允许打开 [olmo/train.py:1109-1376](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1109-L1376) 一段源码，在纸上或文档里画出流程图；标注每个判断框使用的配置字段名。
3. **需要观察的现象**：画完后对照 4.2.2 的骨架图，重点自查三处容易画错的顺序——取消检查在保存**之前**；分片保存在非分片保存**之前**；停机 break 在评估**之后**（所以最后一步能先评估再退出）。
4. **预期结果**：与 4.2.2 的文字流程图一致；并能回答「为什么保存和评估之后都要 `speed_monitor.reset()`」。

#### 4.2.5 小练习与答案

**练习 1**：评估的两个触发条件是什么？第二个条件解决什么问题？
答案：`global_step % eval_interval == 0` 或 `global_step >= stop_at`（[olmo/train.py:1312-1313](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1312-L1313)）。后者保证停机步不在 `eval_interval` 整数倍上时，收尾前也能拿到一次评估结果（配合 4.2.3 讲的 `stop_at = max_steps + 10` 缓冲约定）。

**练习 2**：为什么取消检查只在 rank 0 上做真实检查、再广播？
答案：三类检查（时间限制、early stopping、W&B 标签）都是全局信息，rank 0 查一次就够；`synchronize_flag` / `synchronize_value`（[olmo/train.py:1093-1095](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1093-L1095)）保证所有 rank 得到一致的结论并同时进入取消流程，避免有的 rank 继续训练、有的停下的分裂状态。

**练习 3**：取消被确认后，后续 batch 还会发生什么？
答案：`stop_at` 被收紧到 `当前步 + extra_steps`（默认 10，[train.py:1256-1259](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1256-L1259)）；到达收紧后的 `stop_at` 前不会再发起取消检查（`not cancel_initiated` 条件）；FSDP 下会立刻保存一份「最终分片 checkpoint」并把 `save_checkpoints` 置 `False`（[train.py:1283-1284](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1283-L1284)）；评估也不再触发（[train.py:1312](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1312) 的 `not cancel_initiated`）。

### 4.3 训练时长控制：max_duration 的三种写法

#### 4.3.1 概念说明

`TrainConfig.max_duration` 的类型是 `Union[int, str]`（[config.py:1137-1144](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1137-L1144)），三种写法在官方配置里都有真实用例：

| 写法 | 语义 | 官方用例 |
|---|---|---|
| `739_328`（整数） | 训练这么多**步** | [configs/official-0724/OLMo-1B.yaml:69](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0724/OLMo-1B.yaml#L69)（注释换算成 3.1T token） |
| `"1ep"` / `"2ep"` | 训练这么多 **epoch** | [configs/official-1124/OLMo2-7B-stage1.yaml:80](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-1124/OLMo2-7B-stage1.yaml#L80)、tiny 配置 [configs/tiny/OLMo-20M.yaml:79](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L79) |
| `"4e12T"` / `"50e9T"` | 训练这么多 **token** | [configs/official-0425/OLMo2-1B-stage1.yaml:86](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L86)、退火配置 |

为什么要有三种？**论文和模型卡都以 token 计量训练量**（"我们在 4T token 上训练"），所以退火/续训阶段用 `T` 写法最贴近配方；从头跑一个已知大小的语料库（如 OLMo-mix）时 `ep` 最自然；而步数写法调度器换算最直接。三种写法最终都被换算成 `max_steps`（停机以步为单位）和 `max_tokens`（供 token 单位的调度器使用）。

#### 4.3.2 核心流程

设全局批大小为 \( B \)、最大序列长为 \( L \)、数据集全局实例数为 \( S \)，则：

\[ \text{tokens\_per\_batch} = B \times L, \qquad \text{batches\_per\_epoch} = \lfloor S / B \rfloor \]

`max_steps` 的换算（`cur_step`、`cur_tokens` 为当前进度）：

| max_duration | max_steps | max_tokens |
|---|---|---|
| 整数 \( n \) | \( n \) | \( \text{cur\_tokens} + \max(n - \text{cur\_step}, 0) \times \text{tokens\_per\_batch} \) |
| `"...T"`（预算 \( T \)） | \( \text{cur\_step} + \lceil \max(T - \text{cur\_tokens}, 0) / \text{tokens\_per\_batch} \rceil \) | \( T \) |
| `"...ep"`（\( E \) 圈） | \( E \times \text{batches\_per\_epoch} \) | \( E \times \text{batches\_per\_epoch} \times \text{tokens\_per\_batch} \) |

四个关键性质：

1. **T 型是「剩余量」语义且动态重算**：`max_steps` 是 `@property`，每次读都用当前进度扣减预算再向上取整。从 checkpoint 续训时无需改配置——预算 \( T \) 不变，剩余步数自动收缩。
2. **token 预算向上取整到整数个全局批**：步数取 `ceil` 而非 `floor`（源码注释见 4.3.3），因此实际训练 token 量可能略超预算（差不足一个全局批）。
3. **epoch 上界由步数导出**：\[ \text{max\_epochs} = \lceil \text{max\_steps} / \text{batches\_per\_epoch} \rceil \] 即至少跑满一个 epoch。当 `max_duration` 恰与 epoch 容量对齐时，外层 `range` 自然结束、训练正好停在 `max_steps`；当单个 epoch 容量超出剩余步数时，靠 `stop_at`（默认 `max_steps + 10`）的 break 兜底，此时训练会进行到 `max_steps + 10` 才断——缓冲的代价。
4. **调度器单位联动**：`SchedulerUnits` 有 `steps` / `tokens` 两档（[config.py:564-566](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L564-L566)）。`scheduler_current` / `scheduler_max` 分别取 `global_step` / `max_steps`（steps 档）或 `global_train_tokens_seen` / `max_tokens`（tokens 档），见 [train.py:304-320](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L304-L320)——这正是官方 OLMo-2 配置用 token 单位调度器的前提。

#### 4.3.3 源码精读

**max_steps**。[olmo/train.py:261-279](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L261-L279)：

```python
if self.cfg.max_duration.endswith("T"):
    max_tokens = int(float(self.cfg.max_duration[:-1].strip()))  # 先转 float 再转 int，支持科学计数法
    tokens_remaining = max(max_tokens - self.global_train_tokens_seen, 0)
    steps_remaining = math.ceil(tokens_remaining / self.tokens_per_batch)  # 向上取整
    return self.global_step + steps_remaining
elif self.cfg.max_duration.endswith("ep"):
    max_epochs = int(self.cfg.max_duration[:-2].strip())
    return max_epochs * self.batches_per_epoch
```

两处细节：先 `float()` 再 `int()` 是为了解析 `"2e12T"` 这类科学计数法；`ceil` 保证 token 预算不会因取整而少训一个批。

**max_tokens**。[olmo/train.py:281-302](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L281-L302) 与 `max_steps` 同构但有一处语义差异：**T 型直接返回预算本身**（不做任何取整补齐）——它是「目标线」，而实际训练量由 `max_steps` 决定；步数型则按「已见 + 剩余步 × 每步 token」推算。

**max_epochs 与两个换算属性**。[olmo/train.py:253-259](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L253-L259)：

```python
@property
def batches_per_epoch(self) -> int:
    return self.dataset.total_size // self.cfg.global_train_batch_size

@property
def max_epochs(self) -> int:
    return math.ceil(self.max_steps / self.batches_per_epoch)
```

**调度器联动**。[olmo/train.py:304-320](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L304-L320) 按 `cfg.scheduler.units` 分发；`SchedulerConfig` 的定义见 [config.py:569-576](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L569-L576)。

**相关配置字段**：`max_duration`（[config.py:1137-1144](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1137-L1144)）、`global_train_batch_size` 与自动推导的 `device_train_batch_size`（[config.py:1146-1154](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1146-L1154)）、`stop_at` / `stop_after`（[config.py:1284-1292](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1284-L1292)）。tiny 配置同时给了两者（[configs/tiny/OLMo-20M.yaml:79-81](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L79-L81)：`max_duration: 1ep` + `stop_at: 406_934`），语义是「最多一个 epoch，且 40 万步内必停」。

#### 4.3.4 代码实践

这是本讲的主实践：先**手工推演**，再用脚本验证。

1. **实践目标**：对同一份数据与批配置，推演并验证 `max_duration` 为 `1000`、`"1000T"`、`"1ep"`（及夹具默认的 `4`）时的 `max_steps` 与 `max_tokens`。

2. **操作步骤**：

   ① 生成一份大小确定的假 token 数据（沿用 u2-l2 的经验：用 `np.memmap` 而非 `np.save` 写裸数组）：

   ```python
   # gen_fake_data.py（示例代码，在仓库根目录运行）
   import numpy as np
   N_TOKENS = 16384                      # 16384 // 512 = 32 个训练实例
   m = np.memmap("/tmp/fake-tokens.npy", dtype=np.uint16, mode="w+", shape=(N_TOKENS,))
   m[:] = np.random.randint(0, 50257, size=N_TOKENS)
   m.flush()
   ```

   ② 编写验证脚本。思路仿照 [tests/grad_norm_test.py:231](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/grad_norm_test.py#L231) 的做法——`TrainConfig.load("test_fixtures/train_tiny.yaml")` 后按需替换 `data.paths`（该测试用 [grad_norm_test.py:85-93](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/grad_norm_test.py#L85-L93) 的 `_patch_config` 做同样的事）。利用 `max_steps` 等属性只依赖 `cfg`、两个计数器和 `train_loader.dataset` 这一事实，用「最小 Trainer」直接读属性：

   ```python
   # verify_max_duration.py（示例代码，在仓库根目录运行）
   from olmo.config import TrainConfig
   from olmo.data import build_train_dataloader
   from olmo.train import Trainer

   cfg = TrainConfig.load("test_fixtures/train_tiny.yaml")
   cfg.data.paths = ["/tmp/fake-tokens.npy"]                 # 指向我们的假数据
   cfg.device_train_batch_size = cfg.global_train_batch_size  # 单进程：8（真实运行时由入口推导）

   train_loader = build_train_dataloader(cfg)

   trainer = Trainer(  # 最小 Trainer：只为读取 max_* 属性，不训练
       cfg=cfg, model=None, dist_model=None, optim=None, scheduler=None,
       train_loader=train_loader, device=None, evaluators=[],
   )

   def report(md):
       trainer.cfg.max_duration = md
       trainer.global_step = 0            # 模拟「从头训」
       trainer.global_train_tokens_seen = 0
       print(f"max_duration={md!r:>9} | bpe={trainer.batches_per_epoch} "
             f"| tokens/batch={trainer.tokens_per_batch} "
             f"| max_steps={trainer.max_steps} max_tokens={trainer.max_tokens} "
             f"| max_epochs={trainer.max_epochs}")

   for md in (4, 1000, "1000T", "1ep", "4001T"):
       report(md)
   ```

   说明：`train_tiny.yaml` 的关键参数是 `max_sequence_length: 512`、`global_train_batch_size: 8`、`max_duration: 4`（[test_fixtures/train_tiny.yaml:13](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/test_fixtures/train_tiny.yaml#L13)、[33-34](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/test_fixtures/train_tiny.yaml#L33-L34)），其数据路径 `/tmp/c4-sample.npy`（[第 26 行](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/test_fixtures/train_tiny.yaml#L26)）由 CI 的 Data pipeline 任务用 prepare 脚本生成（[.github/workflows/main.yml:69-73](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/.github/workflows/main.yml#L69-L73)）；我们不必真去 tokenize，直接换成自己生成的小文件即可。

3. **需要观察的现象**：16384 个 token、`chunk_size=512` → `MemMapDataset` 长度 32；单进程下 `IterableDataset.total_size=32`（[iterable_dataset.py:57-65](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L57-L65)），于是 `batches_per_epoch = 32 // 8 = 4`、`tokens_per_batch = 8 × 512 = 4096`。

4. **预期结果**（先自己算，再跑脚本对照）：

   | max_duration | max_steps | max_tokens | max_epochs |
   |---|---|---|---|
   | `4`（夹具默认） | 4 | \( 0 + \max(4-0,0) \times 4096 = 16384 \) | \( \lceil 4/4 \rceil = 1 \) |
   | `1000` | 1000 | \( 4\,096\,000 \) | \( \lceil 1000/4 \rceil = 250 \) |
   | `"1000T"` | \( 0 + \lceil 1000/4096 \rceil = 1 \) | 1000（预算原值） | \( \lceil 1/4 \rceil = 1 \) |
   | `"1ep"` | \( 1 \times 4 = 4 \) | \( 1 \times 4 \times 4096 = 16384 \) | 1 |
   | `"4001T"` | \( \lceil 4001/4096 \rceil = 1 \) | 4001 | 1 |

   注意 `"1000T"` 行揭示的两个性质：token 预算被向上取整到**至少一整个全局批**（1 步），而 `max_tokens` 仍返回预算本身；`max_epochs=1` 意味着停机由「至少跑满一个 epoch」的外层循环决定（本例一个 epoch 有 4 步，`stop_at=1+10=11` 反而不会先触发）。脚本输出若与此表一致即验证通过；完整运行依赖本地环境（olmo 已 `pip install -e .[all]`），具体打印格式待本地验证。

#### 4.3.5 小练习与答案

**练习 1**：`configs/tiny/OLMo-20M.yaml` 里 `global_train_batch_size: 1024`、`max_sequence_length: 4096`。若把 `max_duration` 设为 `"4001T"`，`max_steps` 是多少？
答案：`tokens_per_batch = 1024 × 4096 = 4\,194\,304`；\( \lceil 4001 / 4\,194\,304 \rceil = 1 \)，所以 `max_steps = 1`。任何小于一个全局批的 token 预算都会被取整成 1 步。

**练习 2**：退火配置 `max_duration: 100e9T` 从某 checkpoint 续训（该 checkpoint 记录 `global_train_tokens_seen = 10e9`），`max_steps` 怎么算？
答案：按 [train.py:266-271](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L266-L271)：剩余 \( 100e9 - 10e9 = 90e9 \) token，除以 `tokens_per_batch` 向上取整，再加上 checkpoint 里的 `global_step`。即预算是「本阶段总共 100B token」，续训时自动只剩未完成的部分。

**练习 3**：把 `scheduler.units` 从默认 `steps` 改成 `tokens` 后，调度器看到的"当前进度"和"总长"分别变成什么？
答案：`scheduler_current = global_train_tokens_seen`、`scheduler_max = max_tokens`（[train.py:304-320](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L304-L320)）。配合 T 型 `max_duration` 时，余弦调度曲线恰好铺满整个 token 预算——这就是官方 OLMo-2 配置的做法。

## 5. 综合实践

**任务：推演一次 `"2ep"` 训练的全程状态转移，并验证。**

沿用 4.3.4 的假数据（16384 token，`batches_per_epoch=4`）与最小 Trainer 脚本：

1. **换算**：把 `max_duration` 设为 `"2ep"`，手工算出 `max_steps`（应为 \( 2 \times 4 = 8 \)）、`max_tokens`（\( 32768 \)）、`max_epochs`（\( \lceil 8/4 \rceil = 2 \)），用脚本核对。
2. **逐 step 推演**：列出 8 个 step 的 `global_step`、`global_train_examples_seen_this_epoch`、`global_train_tokens_seen` 三列数值表；并按 `fit()` 的关卡顺序标注每步触发什么——`console_log_interval=1` 每步打印；`eval_interval` 默认 1000、`save_interval` 默认 1000，8 步内都不会命中；`stop_at = 8 + 10 = 18` 也不会命中，因此训练由外层 `range(0, 2)` 在第 2 个 epoch 自然耗尽后结束，日志中应出现两次 `Training epoch complete`（[train.py:1348-1356](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1348-L1356)）。
3. **收尾预测**：单机（single 策略）下 `scripts/train.py` 会自动把 `save_interval_unsharded` 补成 `save_interval`（[scripts/train.py:319-326](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L319-L326)），于是收尾块（[train.py:1360-1368](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1360-L1368)）会在第 8 步存出一份 `step8-unsharded` 目录。
4. **（可选，待本地验证）真跑一次**：把改好 `data.paths` 与 `max_duration: 2ep` 的配置用 `cfg.save()` 存成新 YAML，在 CPU 上执行 `python scripts/train.py <你的配置>.yaml`（入口会自动切换到 single/CPU 策略，见 u4-l1），对照日志验证第 2、3 步的预测。该 fixture 未配置 evaluators，构建评估器时不会联网下载 tokenizer；若 CPU 上混合精度报错，可加 `--precision=fp32`。完整运行结果待本地验证。

## 6. 本讲小结

- `Trainer` 是「组件容器 + 状态机」二合一的 dataclass：三个进度计数器（step / 本 epoch 样本 / 累计 token）、三个 checkpoint 列表、两个 loss 跟踪字段构成全部训练进度，`trainer_state_dict()` 一次快照即可随 checkpoint 落盘。
- `fit()` 是双层 for 循环：每个 batch 按固定顺序通过记账 → `train_step` → console/wandb 日志 → 取消检查 → 分片保存（FSDP）→ 非分片保存 → 评估 → 停机判定；`for-else` 区分「epoch 自然跑完（推进 epoch、重洗数据）」与「被 stop_at 叫停（双层跳出）」。
- `max_duration` 三种写法最终都归一为 `max_steps` / `max_tokens`：整数直接当步数；`ep` 型乘 `batches_per_epoch`；`T` 型按「剩余预算 ÷ 每步 token」向上取整、随进度动态收缩，天然支持断点续训。
- 停机有双保险：`max_epochs = ceil(max_steps / batches_per_epoch)` 的外层范围 + `stop_at`（默认 `max_steps + 10`，与官方配置中 `round(50e9/(512*4096))+10` 的注释同源）的 break 兜底；取消（时间限制 / early stopping / W&B 标签）会再收紧 `stop_at` 并多留约 10 步重叠。
- 日志与监控成体系：`SpeedMonitor` 滑窗吞吐 + `LRMonitor` 分组学习率，且保存、评估后都会重置速度统计，避免把「不训练的时间」算进吞吐。

## 7. 下一步学习建议

`fit()` 的每一圈都会调用 `self.train_step(batch)`——下一讲 **u4-l3（微批次切分、梯度累积与损失计算）** 拆开这个黑盒：`split_batch` 如何按 `device_train_microbatch_size` 把全局批切成微批、梯度如何在微批间累积、loss 如何按 token 数归一化。之后再进入 **u4-l4（train_step 内部）** 看 `reduce_global_loss`、梯度裁剪与调度器更新。若你更关心「状态如何随 checkpoint 生死」，可跳到 **单元 6**（Checkpointer 与断点续训）——本讲的 `trainer_state_dict` / `load_trainer_state_dict` 正是那两讲的主角。建议同步阅读的源码：`olmo/train.py` 的 `train_batch`（下一讲的入口）与 `olmo/config.py` 中 `OptimizerConfig`、`SchedulerConfig` 两段。
