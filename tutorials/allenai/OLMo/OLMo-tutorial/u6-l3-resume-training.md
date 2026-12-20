# 断点续训与 trainer state 恢复

## 1. 本讲目标

学完本讲，你应该能够：

1. 说清一次 checkpoint 保存的**完整编排**：Trainer 负责何时存、存到哪个目录、记到哪份清单、保留几份、`latest` 链接指向谁；Checkpointer 只负责按格式落盘（承接 u6-l1/u6-l2 的结论）。
2. 逐项列举 `trainer_state_dict` 保存的七组内容（进度、数据位置、三类检查点清单、world_size、五份 RNG 状态），并解释为什么这七样缺一不可。
3. 走读 `load_trainer_state_dict` 的八步恢复流水线：清单过滤 → 进度恢复 → `restore_dataloader` 分支 → epoch 协商与重洗 → `fast_forward_batches` 跳数据 → 学习率按当前 config 重算 → RNG 恢复。
4. 解释 `scripts/train.py` 的自动续训**三级回退**（本地 latest → 远端 latest → `load_path`）与三个「好心纠偏」警告。
5. 掌握 loss spike 应急组合：`reset_optimizer_state` + `BoltOnWarmupScheduler` 的二次热身曲线。

## 2. 前置知识

本讲建立在 u6-l1（Checkpointer 抽象与 FullCheckpointer）之上，动手部分还会用到 u2-l4（IterableDataset 的确定性重启）。开始前请先理解下面三个概念。

**「续训」需要恢复三层状态，而不是一层。**

| 层 | 内容 | 由哪个文件承载 |
|---|---|---|
| 1. 模型参数 | 权重 | `model.pt`（或分片等价物） |
| 2. 优化器状态 | AdamW 的动量、二阶矩、步数 | `optim.pt`（或分片等价物） |
| 3. 训练进度 | 步数、epoch、**dataloader 位置**、**RNG 状态** | `train.pt`（或分片等价物） |

只恢复前两层是不够的。想象训练在第 4000 步被节点故障打断：如果只恢复权重和优化器、不恢复数据位置，重启后 dataloader 会从 epoch 开头重新喂数据；如果不恢复 RNG 状态，dropout 掩码的序列会和中断前分道扬镳。两者都会让「第 4001 步」与假想中不中断的训练**不再等价**——loss 曲线出现台阶，科学复现也就无从谈起。

**RNG 状态是什么？** 计算机的随机数是伪随机：随机数发生器内部维护一个状态 \( x \)，每调用一次就做一次 \( x \leftarrow f(x) \) 并输出一个数。给定相同的初始状态和相同的调用序列，输出序列完全相同。所以「恢复 RNG」就是把每个发生器的 \( x \) 写回中断瞬间的值。OLMo 保存了**五份**：Python `random`、NumPy、PyTorch CPU、PyTorch CUDA、PyTorch MPS——不同库、不同设备各有一套发生器，缺一不可。

**为什么数据位置不用存「顺序」？** 呼应 u2-l4 的结论：训练数据的全局打乱顺序是 \( \pi_{seed, epoch} \)——一个以 `(seed, epoch)` 为参数的**纯函数排列**，只需存这两个参数（它们本来就在 config 和 trainer state 里），重启后重算即可逐字节复现。真正需要显式保存的只有「本 epoch 已经走过了多少个实例」这一个整数，它会被换算成 `IterableDataset.start_index`。

**与 u6-l1 的衔接**：Checkpointer 的抽象方法 `save_checkpoint` / `restore_checkpoint` 只约定「怎么写、怎么读」；本讲讲的是 Trainer 一侧的「什么时候写、写什么、怎么用回来」。

## 3. 本讲源码地图

| 文件 | 在本讲中的角色 |
|---|---|
| `olmo/train.py` | 保存/恢复的全部编排：`_save_checkpoint`、`save_checkpoint`/`restore_checkpoint` 分发、`trainer_state_dict`、`load_trainer_state_dict`、`restore_rng_state`，以及 `fit()` 里的保存触发点 |
| `olmo/checkpoint.py` | Checkpointer 接口如何把 trainer state 落盘、再原样交回（各实现的存放位置不同） |
| `scripts/train.py` | `try_load_latest_save` 自动回退、`load_path` 恢复分支、`BoltOnWarmupScheduler` 装配、训练前自检 |
| `olmo/config.py` | 本讲相关配置字段的定义与官方注释 |
| `olmo/optim.py` | `BoltOnWarmupScheduler` 的二次热身公式 |
| `olmo/util.py` | `find_latest_checkpoint`：解析 `step*` 目录名找最新检查点（支持本地与 S3/GCS） |
| `olmo/data/iterable_dataset.py` | `start_index` 切片与 `reshuffle`——数据位置恢复的落点 |
| `test_fixtures/train_tiny.yaml` | 实践用的 CPU 小配置（模型 4 层、序列长 512、词表 50257） |

## 4. 核心概念与源码讲解

### 4.1 保存编排：Trainer 如何调度 Checkpointer

#### 4.1.1 概念说明

u6-l1 讲过 Checkpointer 的抽象契约，u6-l2 讲过四种分片实现的取舍。但「什么时候保存、保存到哪、保留几份」这些问题，**任何一个 Checkpointer 都不回答**——它们属于 Trainer。这就是「保存编排」模块要讲的内容：Trainer 是调度者，Checkpointer 是格式化写手。

Trainer 为三种检查点各维护一份清单（dataclass 字段）：

- `checkpoints`：普通分片检查点（断点续训的主力，仅 FSDP 下保存）；
- `unsharded_checkpoints`：非分片检查点（DDP 下唯一可用的类型，也用于发布）；
- `ephemeral_checkpoints`：临时分片检查点（崩溃保护用，最多只留最近一份）。

每次保存要完成五件事：选目录名 → 调 Checkpointer 写文件 → 把目录追加进对应清单 → 更新 `latest`/`latest-unsharded` 符号链接 → 按保留策略删旧检查点。这五件事与「用哪种 Checkpointer」正交，所以都收在 Trainer 层。

#### 4.1.2 核心流程

一次训练中，保存动作的触发点全景如下：

```text
scripts/train.py main()
 ├─ 训练前自检保存（load_path 为空时）：先存一份再读回来，提前暴露磁盘/权限问题
 └─ trainer.fit()
     └─ 每个 batch 结束后依次检查：
         ├─ FSDP 且 save_interval 到点            → 存分片（save_num_checkpoints_to_keep != 0）
         │    └─ 顺手清空 ephemeral 清单
         ├─ FSDP 且 save_interval_ephemeral 到点   → 存临时分片（最多留 1 份）
         ├─ save_interval_unsharded 到点            → 存非分片（DDP 唯一路径）
         └─ 循环退出后（fit 结尾）：final checkpoint
              └─ 仅当「这一步还没存过」（用 last_*_checkpoint_step 去重）
```

还有一个隐藏触发点：取消训练时（时间限制、W&B 打标签、early stopping——见 u4-l2），如果 `cancel_initiated` 为真，下一个保存间隔到点时**会立即保存**一份分片检查点作为最终成果，然后把 `save_checkpoints` 置为 `False`，防止后续再存。

#### 4.1.3 源码精读

**（1）保存编排的核心 `_save_checkpoint`。** 先按检查点类型决定三件事：目录名后缀、记入哪份清单、谁负责建立 `latest` 链接——[olmo/train.py:449-465](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L449-L465)。注意分片类（sharded / ephemeral）用 `get_fs_local_rank()==0`（每台机器的本地 0 号进程）建链接，非分片用 `get_global_rank()==0`——因为非分片文件只有全局 0 号进程写，而分片文件每台机器都在写。

```python
# Zero-gradients to avoid gathering them.
self.optim.zero_grad(set_to_none=True)
```

这是 [olmo/train.py:467-473](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L467-L473)：保存前先把梯度置空。FSDP 导出 state_dict 时会把各 rank 的张量聚合起来，带着没用的梯度只会白白多占一份内存。

**（2）目录名与防误覆盖。** 目录名固定为 `save_folder/step{全局步数}{后缀}`，例如 `step4000`（分片）或 `step5000-unsharded`——[olmo/train.py:475-479](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L475-L479)。如果配置了 `remote_save_folder`，还会拼出对应的远端目录，作为 `upload_to` 参数传给 Checkpointer（谁负责上传由 Checkpointer 决定，见 u6-l2 的 `RemoteFileSystemWriter`）。真正写文件在 [olmo/train.py:481-493](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L481-L493)：注意它把 `self.trainer_state_dict()` 整个传了进去——**trainer state 是由 Checkpointer 顺手落盘的，Trainer 不管格式**；目录已存在时 Checkpointer 抛出的 `FileExistsError` 被转译成一条更有指导性的 `OLMoConfigurationError`（提示加 `--save_overwrite`）。

**（3）`latest` 符号链接与 NFS 竞态。** [olmo/train.py:495-506](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L495-L506) 先 `unlink` 再 `symlink_to`。多机共用 NFS 时，另一台机器的本地 0 号进程可能已经建好了同名链接，此时 `symlink_to` 会抛 `FileExistsError`——代码检查「如果它指向的正是我这次的检查点就忽略」：

```python
except FileExistsError:
    # Same as above, caught when another (file-system) local rank 0 has already made the 'latest' symlink.
    if latest_path.resolve().name != checkpoint_dir.name:
        raise
```

**（4）保留策略。** [olmo/train.py:508-512](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L508-L512)：`save_num_checkpoints_to_keep > 0` 时从清单头部（最旧的）开始删，直到不超限；`-1` 表示全保留，`0` 表示不按间隔保存（但取消时的最终保存仍会执行）。临时检查点固定 `num_checkpoints_to_keep = 1`，天然实现「只留最近一份」。

**（5）分发与触发点。** `save_checkpoint` 是对外的统一入口，按 `CheckpointType` 分发到三个私有方法并做 `gc_cuda()`——[olmo/train.py:610-624](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L610-L624)。`fit()` 里的触发条件在 [olmo/train.py:1262-1294](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1262-L1294)（分片与临时）和 [olmo/train.py:1296-1309](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1296-L1309)（非分片，注意源码注释 `# This code snippet should always execute when running DDP.`）。结尾的 final checkpoint 在 [olmo/train.py:1360-1376](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1360-L1376)，用 `last_unsharded_checkpoint_step` / `last_sharded_checkpoint_step` 两个字段（[olmo/train.py:234-235](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L234-L235)）避免「最后一步刚存过、结尾再存一次」的重复劳动。

**（6）trainer state 落盘在哪？各实现不一样。** FullCheckpointer 只让全局 0 号进程把 trainer state 写进独立的 `train.pt`，随后写 `config.yaml`——[olmo/checkpoint.py:667-679](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L667-L679)。而 `TorchLegacyShardedCheckpointer` 则把 trainer state **混进**每个 rank 的 `rankN.pt` 里（与模型、优化器状态同一个文件），恢复时再把 `model`/`optim` 两键 pop 掉、把剩余部分当作 trainer state 返回——见 [olmo/checkpoint.py:1000-1014](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1000-L1014) 与 [olmo/checkpoint.py:1034-1049](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1034-L1049)。`torch_new` / `local` / `olmo_core` 则各写一份 `train/rankN.pt`（如 [olmo/checkpoint.py:1618-1626](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1618-L1626)）。这就是 u6-l2 强调的：**Trainer 交给每个 Checkpointer 的东西完全相同，产物布局由实现决定**。

#### 4.1.4 代码实践：观察一次真实保存的产物

本实践也是综合实践（第 5 节）的第一阶段：先跑一次 4 步的微型训练，看清保存编排到底产出了什么。

**实践目标**：亲眼确认 `step0-unsharded`（训练前自检）、`step4-unsharded`（final checkpoint）、`latest-unsharded` 符号链接这三样东西的存在与指向关系。

**操作步骤**：

1. 生成训练数据。`test_fixtures/train_tiny.yaml` 期望数据在 `/tmp/c4-sample.npy`。为了让后续断点观察的效果稳定可控，这里直接生成一段确定规模的合成 token 流（20 000 个 token → 39 个长度 512 的实例；token id 全部落在词表 50257 以内）：

   ```python
   # 示例代码：生成 /tmp/c4-sample.npy（裸二进制 token 数组，无文件头）
   import numpy as np

   rng = np.random.default_rng(6198)
   ids = rng.integers(0, 50257, size=20_000, dtype=np.uint16)
   with open("/tmp/c4-sample.npy", "wb") as f:
       f.write(ids.tobytes())
   print("tokens:", ids.size, "-> instances:", ids.size // 512)  # 39 个实例
   ```

   如果想用真实文本，可改用 CI 同款命令（见 [.github/workflows/main.yml:73](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/.github/workflows/main.yml#L73)），但要加 `--tokenizer gpt2` 保证 token id 与该配置 50257 的词表兼容，且需要联网下载 HF 分词器：

   ```bash
   python scripts/prepare_memmap_dataset.py test_fixtures/c4-sample.01.json.gz \
     test_fixtures/c4-sample.02.json.gz test_fixtures/c4-sample.03.json.gz \
     -o /tmp/c4-sample.npy --tokenizer gpt2 --validate --ack-deprecated
   ```

2. 跑第一次训练（Run 1，4 步后停）。在 CPU 上入口会自动切到 `single` 策略与 CPU 设备（见 u4-l1）；`--precision=fp32` 沿用 u4-l5 的经验（混合精度默认 bf16，CPU 上显式指定 fp32 最稳）；`--stop_after=4` 表示「从当前步再训 4 步」：

   ```bash
   python scripts/train.py test_fixtures/train_tiny.yaml \
     --run_name=resume-demo --precision=fp32 --stop_after=4
   ```

3. 检查产物：

   ```bash
   ls -la /tmp/olmo-train-tiny/
   ls /tmp/olmo-train-tiny/step4-unsharded/
   ```

**需要观察的现象**：

- 训练日志里依次出现 `Saving pre-train checkpoint...` / `Attempting to load pre-train checkpoint...` / `Checkpoint successfully loaded`（训练前自检），随后是 `[step=1/4,...]` 到 `[step=4/4,...]` 的逐步日志，最后 `Saving final unsharded model checkpoint...`。
- `save_folder`（配置写死为 `/tmp/olmo-train-tiny`，见 [test_fixtures/train_tiny.yaml:1](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/test_fixtures/train_tiny.yaml#L1)）下出现 `step0-unsharded`、`step4-unsharded`、`latest-unsharded`（指向 `step4-unsharded`）、`config.yaml` 和 `train_data/`（dataloader 的 work_dir，见 [olmo/data/__init__.py:148](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L148)）。
- `step4-unsharded/` 内有 `model.pt`、`optim.pt`、`train.pt`、`config.yaml` 四件套（u6-l1 的结论在此兑现）。

**预期结果**：`latest-unsharded` 是一个指向 `step4-unsharded` 的符号链接；`step0-unsharded` 是训练前自检留下的（源码注释明确说故意不删，见 [scripts/train.py:346-349](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L346-L349)）。注意本实践的具体运行输出为待本地验证——以上现象清单是从源码逐行推出的。

#### 4.1.5 小练习与答案

**练习 1**：`_save_checkpoint` 开头为什么要 `self.optim.zero_grad(set_to_none=True)`？

**答案**：源码注释写明「Zero-gradients to avoid gathering them」——保存检查点时（尤其 FSDP 导出 state_dict）会聚合大量张量，残留的梯度张量只会白白占用内存，先把它们置空（`set_to_none=True` 释放底层存储而不是清零）。同理，`restore_checkpoint` 系列方法的第一行也做了 zero_grad（[olmo/train.py:559](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L559)）。

**练习 2**：把 `save_num_checkpoints_to_keep` 设为 `0` 会怎样？训练还会保存任何检查点吗？

**答案**：`0` 表示「不按 `save_interval` 周期保存分片检查点」——触发条件里显式要求 `save_num_checkpoints_to_keep != 0`（[olmo/train.py:1262-1270](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1262-L1270)）。但取消训练时的那一次保存不受此限制（`cancel_initiated` 分支），非分片保存走的是另一套 `save_num_unsharded_checkpoints_to_keep` 配额。默认值 `-1` 才是「全部保留」。

**练习 3**：为什么分片检查点的 `latest` 链接由 `get_fs_local_rank()==0` 建立，而非分片却由 `get_global_rank()==0` 建立？

**答案**：分片检查点每个进程都写自己的分片文件，每台机器（每个 file-system local 组）都需要自己的 `latest` 链接，所以由每台机器的本地 0 号进程负责；非分片检查点只有全局 0 号进程写文件（`FullCheckpointer._write_model_dict` 里 `if get_global_rank() == 0`），链接自然也由它建立。NFS 共享目录下多个「本地 0 号」竞态建链接的场景，靠 `FileExistsError` 检查目标一致来容忍（见 4.1.3 第 3 点）。

### 4.2 状态恢复：trainer_state_dict 与逐项恢复

#### 4.2.1 概念说明

`trainer_state_dict()` 是「训练进度」这一层的完整快照。它保存七组内容：

| 键 | 含义 | 如果丢了/错了会怎样 |
|---|---|---|
| `epoch` | 当前轮数 | 重洗种子错位：\(\pi_{seed,epoch}\) 变成另一条数据顺序 |
| `global_step` | 全局步数 | 学习率调度、`max_duration` 换算、停机判定全部错位 |
| `global_train_examples_seen_this_epoch` | 本 epoch 已见的全局样本数 | dataloader 从 epoch 头重放，等于偷偷复读数据 |
| `global_train_tokens_seen` | 累计训练 token 数 | `"NT"` 型训练预算（u4-l2）会重复扣除已训 token |
| `world_size` | 保存时的进程数 | RNG 恢复的校验凭据（见下） |
| `checkpoints` / `unsharded_checkpoints` / `ephemeral_checkpoints` | 三类检查点目录清单 | 保留策略失去记账依据，重启后可能误删旧检查点 |
| `rng` | 五份 RNG 状态（python / numpy / torch / cuda / mps） | dropout 等一切随机行为与中断前分道扬镳 |

**为什么 RNG 恢复前要校验 `world_size`？** 分片格式的 trainer state 是**按 rank 存储**的（每 rank 一份 `train/rankN.pt`）。world size 变了（例如 torch_new 的 resharding 特性允许跨规模恢复），rank 与 RNG 状态的对应关系就断了，宁可跳过恢复并打警告。这也是为什么警告文案说「这通常发生在从非分片检查点恢复或 world size 不同的检查点恢复时，可以放心忽略」——[olmo/train.py:419-429](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L419-L429)。另一个值得知道的事实：FullCheckpointer 只写**全局 rank 0 的一份** `train.pt`，所以从非分片检查点恢复时，所有 rank 拿到的是同一份（rank 0 的）RNG 状态——这是非分片恢复的固有近似。

#### 4.2.2 核心流程

`load_trainer_state_dict(state_dict)` 的八步流水线：

```text
输入: Checkpointer.restore_checkpoint() 返回的 trainer state 字典
 1. 清单过滤: 只保留「目录存在 且 父目录 == 当前 save_folder」的检查点
 2. 读进度: global_step / examples_seen / tokens_seen（含旧版字段名的兼容回退）
 3. restore_dataloader=False? → 进度全部清零（步数/token/epoch/examples）
    否则进入 4
 4. epoch 协商: Trainer 构造时的 epoch(cfg.epoch) 与 checkpoint 的 epoch 比较
    - Trainer.epoch 为 None → 采纳 checkpoint 的 epoch
    - 两者不同 → 视为「开新 epoch」，位置计数清零
 5. dataset.epoch != epoch? → dataset.reshuffle(epoch)（纯函数重排，无需存顺序）
 6. fast_forward_batches=N? → 位置计数 += N × global_train_batch_size（不加 token 计数）
 7. 位置计数 > 0? → dataset.start_index = 位置计数（日志: "Data loader will start at instance index N"）
 8. 学习率/weight decay 按当前 config 重算写回；RNG 存在且 world_size 匹配 → restore_rng_state
```

两个容易忽略的设计：

- **第 6 步**：`fast_forward_batches` 挪动的是「数据位置」而不是「训练进度」。源码注释特别说明：这些被跳过的 batch 不计入 `global_train_tokens_seen`，因为那个变量统计的是**真实训练过的** token（[olmo/train.py:393-401](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L393-L401)）。它的用途写在配置注释里：loss spike 后重启时**跳过疑似坏数据**（[olmo/config.py:999-1004](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L999-L1004)）。
- **第 8 步**：学习率**永远按当前 config 重算**，而不是从 checkpoint 里读——事实上 `trainer_state_dict` 根本不保存学习率。这依赖 u5-l3 的结论「OLMo 的调度器是无状态纯函数」：`get_lr(initial_lr, current, max)` 随时可以从 config 重算出来，于是换学习率、换调度器形状后续训都是合法操作。恢复时日志会打印 `Resetting learning rate...`。

#### 4.2.3 源码精读

**（1）快照的构造**——[olmo/train.py:322-339](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L322-L339)：

```python
return {
    "epoch": self.epoch or 0,
    "global_step": self.global_step,
    "global_train_examples_seen_this_epoch": self.global_train_examples_seen_this_epoch,
    "global_train_tokens_seen": self.global_train_tokens_seen,
    "world_size": get_world_size(),
    "checkpoints": self.checkpoints,
    ...
    "rng": {
        "python": random.getstate(),
        "numpy": np.random.get_state(),
        "torch": torch.random.get_rng_state(),
        "cuda": torch.cuda.get_rng_state() if torch.cuda.is_available() else None,
        "mps": torch.mps.get_rng_state() if torch.backends.mps.is_available() else None,
    },
}
```

`epoch or 0` 值得留意：epoch 是 `Optional[int]`，训练进行中（还没跑完第一轮）它一直是 `None`，存盘时折叠成 0。CUDA/MPS 不可用时对应槽位存 `None`，恢复时也要处理这种情况。

**（2）五份 RNG 的恢复**——[olmo/train.py:431-444](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L431-L444)。逐个库调用 `setstate` / `set_rng_state`；CUDA/MPS 可用但 checkpoint 里是 `None` 时打警告而不是崩溃——你不能因为换了个设备就拒绝别人续训。

**（3）八步流水线的主体**——[olmo/train.py:341-429](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L341-L429)。分段看：

- 清单过滤（[341-357 行](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L341-L357)）：`path.is_dir() and path.resolve().parent == Path(self.cfg.save_folder).resolve()`。清单里存的是绝对路径——换了机器、换了目录后，旧清单里的路径就成了幽灵，必须过滤掉，否则保留策略会把不存在的路径当真去删。`ephemeral_checkpoints` 用 `state_dict.get(...)` 读取，对老版本 checkpoint 向后兼容。
- 进度读取（[359-374 行](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L359-L374)）：三层 `get` 回退，兼容历史上两个旧字段名（`global_train_examples_seen`、`global_data_step`）——老 checkpoint 照样能读。
- `restore_dataloader=False` 分支（[376-380 行](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L376-L380)）：注意它清零的**不只是 dataloader 位置**——`epoch`、`global_step`、`global_train_tokens_seen` 全部归零。配置注释解释了用途：「换一个数据集重启时设为 False」（[olmo/config.py:993-997](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L993-L997)）——即「恢复模型权重，但从第 0 步、新数据重新开始」。
- epoch 协商（[381-391 行](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L381-L391)）：`cfg.epoch`（[olmo/config.py:963-966](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L963-L966)，注释「Increment this when starting a new epoch」）给了人工干预的入口：显式指定一个与 checkpoint 不同的 epoch，就强制「开新 epoch」。若 dataset 内部的 epoch 与目标不一致，调用 `reshuffle`——打乱顺序由 `PCG64(seed + epoch)` 重算（[olmo/data/iterable_dataset.py:91-99](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L91-L99)、[122-126 行](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L122-L126)）。
- 位置注入（[403-406 行](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L403-L406)）：`self.dataset.start_index = self.global_train_examples_seen_this_epoch`。落到 `IterableDataset.__iter__` 里就是一句切片——[olmo/data/iterable_dataset.py:136-141](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L136-L141)：`indices = indices[self.start_index :]`，随后的 rank 切片、worker 切分逻辑照常工作（u2-l4 的四级切分）。

**（4）Checkpointer 怎么把 state 交回来？** 抽象方法 `restore_checkpoint` 的返回值就是「剩余的 trainer state」——[olmo/checkpoint.py:519-532](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L519-L532)。各实现的取回方式：

- FullCheckpointer：读 `train.pt`，找不到就回退读老版本的 `other.pt`——[olmo/checkpoint.py:785-792](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L785-L792)；
- torch_new / olmo_core：读 `train/rankN.pt`，**失败时回退 `train/rank0.pt`**——[olmo/checkpoint.py:955-966](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L955-L966)、[olmo/checkpoint.py:1980-1991](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1980-L1991)。源码注释说明这是为了「用不同 world size 恢复检查点」的场景；
- torch_legacy：从 `rankN.pt` 里 pop 掉 `model`、`optim` 两键，剩余字典直接作为 trainer state 返回——[olmo/checkpoint.py:1034-1049](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1034-L1049)。

Trainer 一侧的 `restore_sharded_checkpoint` / `restore_unsharded_checkpoint` 拿到返回值后，仅在 `load_trainer_state=True` 时调用 `load_trainer_state_dict`——[olmo/train.py:549-570](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L549-L570)（分片）、[olmo/train.py:588-608](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L588-L608)（非分片）。`restore_checkpoint` 对外则按「显式类型」或「路径后缀 `-unsharded`」二选一分发——[olmo/train.py:626-656](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L626-L656)。

#### 4.2.4 代码实践：打开 train.pt 看看里面到底是什么

**实践目标**：用最直接的方式验证 4.2.1 的表格——`torch.load` 上一讲（4.1.4）Run 1 存下的 trainer state，把七组内容逐个打出来。

**操作步骤**（示例代码，直接在装好 ai2-olmo 的环境里运行）：

```python
# 示例代码：检视 trainer state 的内容
import torch

state = torch.load("/tmp/olmo-train-tiny/step4-unsharded/train.pt", weights_only=False)
print("keys:", sorted(state.keys()))
print("epoch =", state["epoch"])
print("global_step =", state["global_step"])
print("examples_seen_this_epoch =", state["global_train_examples_seen_this_epoch"])
print("global_train_tokens_seen =", state["global_train_tokens_seen"])
print("world_size =", state["world_size"])
print("unsharded_checkpoints =", state["unsharded_checkpoints"])
print("rng keys:", sorted(state["rng"].keys()))
```

**需要观察的现象**：`keys` 恰好是七组内容；`rng` 字典里有 `python / numpy / torch / cuda / mps` 五个键，CPU 机器上 `cuda` 与 `mps` 的值应为 `None`。

**预期结果**（接 4.1.4 的 Run 1，数据为 20 000 token 的合成集）：

- `global_step = 4`；`global_train_examples_seen_this_epoch = 32`（4 步 × 全局批大小 8；epoch 0 共 5 个 batch，第 4 步结束时尚在 epoch 中途）；
- `global_train_tokens_seen = 4 × 8 × 512 = 16384`；
- `epoch = 0`（训练中 `self.epoch` 为 `None`，存盘时 `or 0` 折叠）；
- `world_size = 1`；`unsharded_checkpoints` 列表包含 `step0-unsharded` 与 `step4-unsharded` 两个绝对路径。

具体数值为待本地验证——请以你机器上的实际输出为准，重点核对「步数 × 批大小 = 位置计数」这层换算关系。

#### 4.2.5 小练习与答案

**练习 1**：为什么 `trainer_state_dict` 里不保存学习率，恢复时却要「按当前 config 重算」？

**答案**：因为 OLMo 的调度器是无状态纯函数（u5-l3）：`get_lr(initial_lr, scheduler_current, scheduler_max)` 只依赖 config 和当前进度，不持有任何隐藏状态，自然无需入 checkpoint。这也带来一个工程红利——续训时可以合法地换学习率峰值、换调度器形状甚至换计量单位，`load_trainer_state_dict` 会用当前 config 重算并写回每个参数组（[olmo/train.py:408-417](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L408-L417)）。权重衰减同理被重置为当前 config 的值。

**练习 2**：`fast_forward_batches=10` 之后，`global_train_tokens_seen` 会增加吗？`global_train_examples_seen_this_epoch` 呢？

**答案**：后者增加 `10 × global_train_batch_size`（用于挪动数据位置），前者**不变**。源码注释明确写了：位置变量被挪动只是为了更新 dataset 的起点，而这些被跳过的数据并没有真正「训练过」，token 计数只统计真实训练（[olmo/train.py:393-401](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L393-L401)）。同理别忘了：step 计数也不动。

**练习 3**：三份检查点清单在恢复时为什么要过滤「父目录必须是当前 save_folder」？

**答案**：清单里存的是绝对路径。如果换了一台机器或换了 `save_folder` 续训，checkpoint 里的旧路径要么不存在、要么不属于本次运行的目录。不过滤的话，`remove_checkpoint` 的保留策略会基于幽灵路径操作；过滤后清单为空，相当于从零开始记账，不会误删磁盘上任意位置的旧文件（[olmo/train.py:342-357](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L342-L357)）。

### 4.3 自动续训：三级回退、reset 组合与二次热身

#### 4.3.1 概念说明

真实集群里，训练作业经常被**抢占**：节点被更高优先级的任务收走，几小时后在另一批节点上重新拉起。如果每次重启都要人工指认「该从哪个 checkpoint 继续」，既容易出错也难以自动化。`try_load_latest_save=True` 就是为此设计的自动续训开关：**本地 save_folder 里找最新 → 远端 remote_save_folder 里找最新 → 都没有就回落到 load_path**。

但自动续训与几个手工恢复选项存在**自毁组合**，入口代码为此准备了三个「好心纠偏」：

| 你设置的选项 | 与 try_load_latest_save 冲突时被改成 | 理由（源码日志原文意译） |
|---|---|---|
| `restore_dataloader=False` | `True` | 续训却不恢复数据位置，会从头重放数据并**覆盖你之前的检查点** |
| `reset_trainer_state=True` | `False` | 训练进行到一半却要求重置进度，显然不是本意 |
| `reset_optimizer_state=True` | `False` | 同上，优化器状态会被丢掉 |

另一组完全不同的选项服务于 **loss spike 应急**。大模型训练偶尔会遇到 loss 突然飙升，常见处置是：回到 spike 前的权重，**丢弃可疑的优化器状态**（动量可能已经被坏梯度污染），但**保留训练进度**，然后从低学习率重新热身爬回原曲线。这由两个开关和一个调度器组成：

- `reset_optimizer_state=True`：恢复时跳过 `optim.pt`（`load_optimizer_state=False`），优化器从零开始；
- `reset_trainer_state=False`（默认）：进度照常恢复，`global_step` 不回退；
- `BoltOnWarmupScheduler`：被自动「焊」在原调度器前面，从 0 学习率线性爬升，在 `warmup_end` 处无缝接回原曲线。

它的公式（[olmo/optim.py:770-777](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L770-L777)）：

\[
\text{lr}(s) = \begin{cases}
0 & s < \text{start} \\
\text{inner}(\text{end}) \cdot \dfrac{s - \text{start}}{\text{end} - \text{start}} & \text{start} \le s < \text{end} \\
\text{inner}(s) & s \ge \text{end}
\end{cases}
\]

其中 `inner` 是原调度器，`start` 是恢复时的 `global_step`，`end = start + t_warmup`。在 \( s = \text{end} \) 处两个分支都给出 \( \text{inner}(\text{end}) \)，曲线连续。梯度裁剪阈值等系数则直接透传给 inner 调度器（[olmo/optim.py:779-782](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L779-L782)）。

最后补两个相关开关：`load_path_sharded_checkpointer` 允许「保存用 A 格式、恢复用 B 格式」（例如保存时是 `local`，恢复时用 `torch_new`）；`eval_on_load=True` 则在续训开跑前先执行一轮评估——校验恢复质量最直接的办法就是看 eval 指标有没有接上。

#### 4.3.2 核心流程

自动续训的决策流程（`main()` 内，Trainer 组装完成后立即执行）：

```text
try_load_latest_save == True?
 ├─ find_latest_checkpoint(save_folder) 命中 → load_path = 本地最新（日志 "Setting load path to local checkpoint ..."）
 ├─ 否则 find_latest_checkpoint(remote_save_folder) 命中 → load_path = 远端最新
 ├─ 否则 → 沿用显式 load_path（可能为 None，即从头训练）
 └─ 命中后执行三个纠偏: restore_dataloader↗True, reset_trainer_state↘False, reset_optimizer_state↘False

随后（load_path 非空时）:
 trainer.restore_checkpoint(load_path,
   load_optimizer_state = not reset_optimizer_state,
   load_trainer_state   = not reset_trainer_state,
   sharded_checkpointer = load_path_sharded_checkpointer)
 若 reset_optimizer_state 且未 reset_trainer_state:
   scheduler = BoltOnWarmupScheduler.wrap(inner, 当前 global_step, 当前 global_step + t_warmup)
```

`find_latest_checkpoint` 的挑选规则（[olmo/util.py:393-419](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L393-L419)）：glob `step*` 目录、把目录名里的 `step` 与 `-unsharded` 剥掉解析出步数，取最大步数；**步数相同时分片优先于非分片**（源码注释 `# We prioritize sharded checkpoints over unsharded checkpoints.`——合理解释是分片检查点是训练的「工作副本」，与被中断的进程状态直接对应）。远端路径（`gs://`、`s3://` 等）走各自协议的列举实现，`file://` 与本地路径走同一实现。

#### 4.3.3 源码精读

**（1）入口的防呆检查**。`main()` 一开始就警告「设了 reset 却没设 load_path」的无效组合——[scripts/train.py:61-65](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L61-L65)。

**（2）`try_load_latest_save` 块**——[scripts/train.py:262-298](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L262-L298)。先本地（264-269 行），再远端（270-275 行）；随后三段纠偏，每段都是「改配置 + 日志说明理由」的固定句式，例如 restore_dataloader 段（[scripts/train.py:276-282](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L276-L282)）：

```python
if checkpoint_dir is not None and not cfg.restore_dataloader:
    log.info(
        "You set restore_dataloader=False, but try_load_latest_save=True. If we were to run like "
        "this, it would overwrite your previous checkpoints. I will assume you didn't mean that, "
        "and set restore_dataloader=True."
    )
    cfg.restore_dataloader = True
```

**（3）训练前自检与 pre-train checkpoint**——[scripts/train.py:300-349](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L300-L349)。仅在 `load_path is None`（从头训练）时执行：按策略选好检查点类型（single 策略会被自动补上 `save_interval_unsharded` 等默认值，304-332 行），先存一份再读回来（336-344 行）——磁盘满、权限错等问题会在训练开始前就暴露，而不是在训练 1000 步之后的第一次保存时。注释里还留着一个历史教训的链接，说明为什么不删掉这份 step0 检查点（[scripts/train.py:346-349](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L346-L349)）。

**（4）恢复分支与 BoltOn 装配**——[scripts/train.py:351-367](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L351-L367)：

```python
trainer.restore_checkpoint(
    cfg.load_path,
    load_optimizer_state=not cfg.reset_optimizer_state,
    load_trainer_state=not cfg.reset_trainer_state,
    sharded_checkpointer=cfg.load_path_sharded_checkpointer,
)
...
# If we have to, set a new scheduler:
if cfg.reset_optimizer_state and not cfg.reset_trainer_state:
    trainer.scheduler = BoltOnWarmupScheduler.wrap(
        trainer.scheduler,
        trainer.global_step,
        int(trainer.global_step + cfg.scheduler.t_warmup),
    )
```

三个细节：`wrap` 是个 classmethod 工厂（[olmo/optim.py:759-768](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L759-L768)）；`warmup_start` 用的是**恢复后的** `trainer.global_step`（进度没重置，所以它非零）；二次热身长度直接复用配置里的 `t_warmup`。注意这个 `if` 的条件——如果连 trainer state 也一起重置了（`global_step=0`），原调度器自己就会从 warmup 开始，根本不需要 BoltOn。

**（5）配套小机制**：`force_save_unsharded=True` 可在 dry run 下把分片 checkpoint 转存为非分片（[scripts/train.py:369-372](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L369-L372)，配置注释 [olmo/config.py:1075-1080](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1075-L1080)）；`eval_on_load` 在 `fit()` 开头、`global_step > 0` 且设置了 `load_path` 时先跑一轮评估（[olmo/train.py:1125-1128](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1125-L1128)，字段定义 [olmo/config.py:1172-1175](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1172-L1175)）；而 `max_duration="NT"`（token 预算）型的停机换算在恢复后天然只算**剩余**预算（[olmo/train.py:266-271](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L266-L271)），断点续训不需要人工扣减。

**（6）相关配置字段速查**（定义与官方注释）：

| 字段 | 默认 | 出处 |
|---|---|---|
| `restore_dataloader` | `True` | [olmo/config.py:993-997](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L993-L997) |
| `fast_forward_batches` | `None` | [olmo/config.py:999-1004](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L999-L1004) |
| `save_interval` / `save_interval_unsharded` / `save_interval_ephemeral` | `1000` / `None` / `None` | [olmo/config.py:1036-1058](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1036-L1058) |
| `force_save_unsharded` / `no_pre_train_checkpoint` | `False` / `False` | [olmo/config.py:1075-1085](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1075-L1085) |
| `load_path` / `load_path_sharded_checkpointer` | `None` / `None` | [olmo/config.py:1087-1106](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1087-L1106) |
| `try_load_latest_save` | `False` | [olmo/config.py:1108-1113](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1108-L1113) |
| `reset_optimizer_state` / `reset_trainer_state` | `False` / `False` | [olmo/config.py:1115-1125](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1115-L1125) |
| `eval_on_load` | `False` | [olmo/config.py:1172-1175](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1172-L1175) |
| `stop_at` / `stop_after` | `None` / `None` | [olmo/config.py:1284-1292](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1284-L1292) |

#### 4.3.4 代码实践：纯函数推演二次热身曲线

**实践目标**：不跑训练，直接实例化 `BoltOnWarmupScheduler`，用数值验证 4.3.1 的公式——二次热身从 0 爬升、在 `warmup_end` 处与原曲线无缝衔接。

**操作步骤**（示例代码，仅需 ai2-olmo 已安装，纯 CPU 计算）：

```python
# 示例代码：推演 BoltOnWarmupScheduler 的二次热身
from olmo.config import SchedulerConfig, SchedulerType, TrainConfig
from olmo.optim import BoltOnWarmupScheduler, build_scheduler

cfg = TrainConfig(
    scheduler=SchedulerConfig(name=SchedulerType.cosine_with_warmup, t_warmup=10, alpha_f=0.1)
)
inner = build_scheduler(cfg)                                # 原曲线：cosine + 10 步线性热身
sched = BoltOnWarmupScheduler.wrap(inner, warmup_start=40, warmup_end=50)

for step in (35, 40, 42, 45, 48, 50, 55):
    print(f"step {step:>3}: lr = {sched.get_lr(1.0, step, max_steps=100):.4f}")
```

**需要观察的现象**：`warmup_start`（40）之前 lr 为 0；从 40 到 50 线性爬升；50 之后完全交给原调度器。

**预期结果**（按公式手算，待本地验证）：

| step | lr |
|---|---|
| 35 | 0.0（未到二次热身起点） |
| 40 | 0.0（起点，分子为零） |
| 42 | ≈0.1256 |
| 45 | ≈0.3141 |
| 48 | ≈0.5025 |
| 50 | ≈0.6281（= `inner.get_lr(1.0, 50, 100)`，两分支在此重合） |
| 55 | ≈0.55（完全等于原曲线） |

其中二次热身段的目标值 `inner.get_lr(1.0, 50, 100) ≈ 0.6281` 由 cosine 公式 \( 0.1 + 0.9 \times \frac{1+\cos(\pi \cdot 40/90)}{2} \) 算出。如果你跑出的 50 与 55 两行分别等于 `inner.get_lr(1.0, 50, 100)` 与 `inner.get_lr(1.0, 55, 100)`，就证明了「焊上去的这段与原曲线无缝衔接」。

#### 4.3.5 小练习与答案

**练习 1**：如果同时设置 `reset_optimizer_state=True` 和 `reset_trainer_state=True` 会发生什么？

**答案**：`load_optimizer_state=False` 且 `load_trainer_state=False`——只有**模型权重**从 checkpoint 恢复，步数、数据位置、优化器状态全部丢弃，等效于「拿着别人的权重从头训练」。且 [scripts/train.py:362](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L362) 的 `if cfg.reset_optimizer_state and not cfg.reset_trainer_state` 不成立，**不会**包装 BoltOn 调度器——`global_step` 为 0 时原调度器自己就会从 warmup 开始，二次热身没有存在的必要。

**练习 2**：`try_load_latest_save=True` 找到的是一个远端（`s3://`）目录，这个目录随后是怎么被读进来的？

**答案**：`cfg.load_path` 被赋值为远端目录字符串后，走的就是普通恢复分支 `trainer.restore_checkpoint(cfg.load_path, ...)`；Checkpointer 内部经 `resource_path` / `get_bytes_range` 按路径协议（s3/gs/http）直接读取，torch_new 风格则通过 `RemoteFileSystemReader` 下载（u6-l2 已讲）。注意入口这一步没有传 `local_cache`，本地缓存加速只在 pre-train 自检那一次用到（[scripts/train.py:336-343](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L336-L343)）。

**练习 3**：`find_latest_checkpoint` 目录里同时存在 `step4000` 和 `step4000-unsharded` 时会选哪个？为什么这是合理的设计？

**答案**：选 `step4000`（分片）——代码在步数并列时优先非 `-unsharded` 后缀的目录（[olmo/util.py:415-418](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L415-L418)）。源码只注释了「优先分片」；一个合理的解读是：分片检查点是训练进程的「工作副本」（含优化器状态且通常保存得更频繁），续训应当接续它；非分片版本多用于发布/评估。注意若两者步数不同则直接选步数大的那个，不分类型。

## 5. 综合实践

**任务：完整模拟一次「中断 → 续训 → loss spike 应急重启」的三段式实验。** 全程 CPU 可完成，串联本讲三个模块：4.1 的保存编排、4.2 的状态恢复、4.3 的自动续训与二次热身。

**准备**：按 4.1.4 的步骤 1 生成 `/tmp/c4-sample.npy`（合成数据，20 000 token）。下述所有数值预期都基于这个规模：39 个实例 → 打乱补齐到 40 → 每个 epoch 5 个全局批（批大小 8）。

**阶段一（Run 1）：训练 4 步后「中断」。** 即 4.1.4 的 Run 1：

```bash
python scripts/train.py test_fixtures/train_tiny.yaml \
  --run_name=resume-demo --precision=fp32 --stop_after=4
```

`--stop_after=4` 相对当前步计算停点（`stop_at = global_step + 4`，见 [olmo/train.py:1110-1114](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1110-L1114)），中途停在第 4 步、epoch 0 的第 4/5 个批——恰好制造出一个**epoch 中途**的检查点 `step4-unsharded`。

**阶段二（Run 0 + Run 2）：验证「续训等价于没断过」。**

1. 先跑一份不中断的 8 步基线（注意换一个全新的 `save_folder`，别覆盖阶段一的检查点）：

   ```bash
   python scripts/train.py test_fixtures/train_tiny.yaml \
     --run_name=baseline-8 --precision=fp32 --max_duration=8 --stop_after=8 \
     --save_folder=/tmp/olmo-train-tiny-run0
   ```

2. 再从 `step4-unsharded` 续训 4 步（`--max_duration=8` 让 `max_epochs` 覆盖两轮，`--stop_after=4` 让它从恢复点再走 4 步）：

   ```bash
   python scripts/train.py test_fixtures/train_tiny.yaml \
     --run_name=resume-demo --precision=fp32 --max_duration=8 --stop_after=4 \
     --load_path=/tmp/olmo-train-tiny/step4-unsharded
   ```

3. **观察与验证**（预期结果，待本地验证）：
   - 日志出现 `Loading checkpoint from ...`、`Resetting learning rate...`、`Restoring RNG states...` 与 **`Data loader will start at instance index 32`**（第 2 步的 `global_train_examples_seen_this_epoch = 4×8` 被换算成 `start_index`）；
   - 步数从 **`[step=5/8,epoch=0]`** 继续而不是从 1 重新开始——`global_step` 恢复了；
   - 第 5 步跑完 epoch 0 自然结束，日志出现 `Training epoch complete` 与 `Reshuffling data loader for epoch 1`，随后 6-8 步进入 epoch 1——epoch 记账也接上了；
   - **对照两条 loss 曲线**：把 Run 2 的 step 5-8 的 `train/CrossEntropyLoss` 与 Run 0 的 step 5-8 逐行对比。由于数据顺序（同 seed 的纯函数排列）、模型权重、优化器状态、RNG 状态全部恢复，两条曲线理论上应当一致或极其接近（合成随机数据下 loss 会徘徊在随机基线 ln(50257)≈10.82 附近，这正常——我们验证的是**连续性**而非收敛性）。若有明显偏差，先检查日志里有没有 `Trainer will not restore RNG states ...` 警告（本实验 world_size 恒为 1，不应出现）。
   - 附加实验：把 Run 2 命令里的 `--load_path=...` 换成 `--try_load_latest_save=true`，应看到日志 `Setting load path to local checkpoint /tmp/olmo-train-tiny/step4-unsharded`——自动回退生效。

**阶段三（Run 3）：loss spike 应急重启，观察二次热身。**

```bash
python scripts/train.py test_fixtures/train_tiny.yaml \
  --run_name=spike-restart --precision=fp32 --max_duration=8 --stop_after=4 \
  --load_path=/tmp/olmo-train-tiny/step4-unsharded --reset_optimizer_state=true
```

**观察与验证**（预期结果，待本地验证）：

- 日志出现 `Restoring RNG states...` 与进度恢复（`reset_trainer_state` 未开，trainer state 照常恢复），但**没有**优化器状态加载的日志；
- 每步的 `optim/learning_rate_group0`（`console_log_interval` 默认 1，见 [olmo/config.py:1208-1211](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1208-L1211)）从接近 0 开始**逐爬回升**。按公式推演：本例 `t_warmup=10`、恢复点 `global_step=4`，故二次热身区间为 [4, 14)；而 `max_steps=8` 已小于 14，`inner(warmup_end)` 落在 cosine 的终值 `eta_min = 0.001 × 0.1 = 1e-4`，于是 step 5-8 的 lr 约为 1e-5、2e-5、3e-5、4e-5（对比 Run 2 的对应步约 5.5e-4、6.4e-4、7.3e-4、8.2e-4，原热身曲线的延续）——lr 被二次热身按了「重启键」；
- 这个演示里二次热身没爬完就到停点了；真实场景中 `warmup_end = 恢复步 + t_warmup` 通常落在训练预算内，热身结束后曲线无缝接回原 cosine（可用 4.3.4 的纯函数实验补看完整形状）。

**结果记录表**（建议填完后与自己机器上的实际输出对照）：

| 运行 | 命令关键参数 | global_step 起点 | 数据位置日志 | lr 行为 | 与基线 loss 对比 |
|---|---|---|---|---|---|
| Run 0 基线 | `--max_duration=8 --stop_after=8` | 1 | 无（从头） | 原热身曲线 | — |
| Run 1 中断 | `--stop_after=4` | 1 | 无 | 原热身曲线 | — |
| Run 2 续训 | `--load_path=step4 --max_duration=8 --stop_after=4` | 5 | index 32 | 原曲线延续 | 应与 Run 0 一致 |
| Run 3 应急 | `--load_path=step4 --reset_optimizer_state=true ...` | 5 | index 32 | 从 ≈0 重新爬升 | 前几步偏高后回落 |

若三段实验全部符合预期，你就完整走通了一次「科学级」的断点续训：**恢复后的训练与从未中断的训练不可区分，且在有需要时可以定向丢弃部分状态**。

## 6. 本讲小结

- **保存是编排**：Trainer 决定何时存（`fit()` 里的五类触发点 + 训练前自检）、目录名（`step{N}` / `step{N}-unsharded`）、记入哪份清单、保留几份、`latest` 链接指向谁；Checkpointer 只负责按格式落盘并把 trainer state 顺手写进去（不同实现的存放位置各异，甚至混在 `rankN.pt` 里）。
- **trainer state 有七组内容**：epoch、global_step、epoch 内样本位置、累计 token、world_size、三份检查点清单、五份 RNG 状态——前两层（模型、优化器）之外，「进度 + 数据位置 + 随机数」共同构成第三层状态，缺一样续训都不再等价。
- **恢复是一条八步流水线**：清单过滤 → 进度读取（含旧字段兼容）→ `restore_dataloader=False` 时整体清零 → epoch 协商 → 必要时重洗（打乱是 `(seed, epoch)` 的纯函数）→ `fast_forward_batches` 挪位置不挪进度 → 学习率按**当前 config** 重算 → 校验 world_size 后恢复五份 RNG。
- **自动续训三级回退**：本地 latest → 远端 latest → `load_path`；`find_latest_checkpoint` 解析 `step*` 目录名取最大步数、并列时分片优先。三个「好心纠偏」防止自动续训与手工 reset 选项组合出自毁操作。
- **loss spike 应急组合**：`reset_optimizer_state=true` 丢动量、保进度，`BoltOnWarmupScheduler` 把一段从 0 到 `inner(warmup_end)` 的线性热身焊在原曲线上，衔接处严格连续；若连进度也重置，则原调度器自带的 warmup 直接生效，无需 BoltOn。
- **配置优先于 checkpoint**：学习率、weight decay 永远从当前 config 重算——调度器无状态，所以换超参续训是受支持的操作，这也是「配置随 checkpoint 走」（u1-l4）之外的另一半可复现设计。

## 7. 下一步学习建议

本讲存下的检查点还只是「训练格式」。下一讲 **u6-l4（工具链：unshard、safetensors 与远端存储）** 将解决它的「发布化」：用 `scripts/unshard.py` 把分片 checkpoint 合并成完整模型、落成 safetensors 格式，并理解 `olmo/util.py` 对 S3/GCS/HTTP 多协议的统一抽象。建议提前阅读：

- [scripts/unshard.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/unshard.py) 与 `docs/Safetensors.md`——对照本讲 `step4-unsharded` 的手工实验，思考「unshard 脚本做的正是 FullCheckpointer 已经做过的事，为什么还需要它」（提示：分片格式、world size 约束）；
- `Checkpointpointer.unshard_checkpoint` 的三种实现差异（u6-l2 提过 local 实现可单进程 unshard）；
- 若想更进一步，对比 [olmo-core 仓库](https://github.com/allenai/OLMo-core) 的 checkpoint 模块与本仓库 `OlmoCoreCheckpointer` 的委托关系，理解官方 OLMo2 训练把检查点体系整体迁移到 olmo-core 的动机。
