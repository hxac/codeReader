# Checkpointer 抽象与 FullCheckpointer

> 所属单元：u6 检查点与容错：保存、分片与续训（第 1 讲，前置：u4-l2 Trainer 状态机与 fit 主循环）

## 1. 本讲目标

学完本讲，你应该能够：

1. 说出 `Checkpointer` 基类定义的接口契约：两个抽象方法（`save_checkpoint`、`restore_checkpoint`）与一个可选方法（`unshard_checkpoint`），以及 Trainer 如何按 `CheckpointType` 选择具体实现。
2. 逐行理解 `_temporary_wd` 上下文管理器：为什么保存检查点必须「先写临时目录、最后原子替换」，以及 `wait_for` 如何对付 NFS 共享存储的可见性延迟。
3. 掌握 `FullCheckpointer` 的完整工作方式：一次非分片保存会产出哪些文件（`model.pt` / `optim.pt` / `train.pt` / `config.yaml`），恢复时如何校验「每个参数都真的被恢复了」，以及 `trainer_state_dict()` 里到底装了哪些状态。
4. 在单机 CPU 上亲手完成一次「保存 → 恢复 → 逐张量对比」的闭环，并触发一次 `FileExistsError` 防止误覆盖的报错路径。

## 2. 前置知识

### 2.1 state_dict：PyTorch 的「快照」协议

`torch.nn.Module.state_dict()` 返回一个「参数名 → 张量」的字典，`load_state_dict()` 则按名字把张量拷回参数。优化器也有 `state_dict()`，包含两部分：`state`（每个参数的动量、二阶矩、step 计数等）与 `param_groups`（学习率、weight decay 等分组超参）。所谓保存检查点，本质上就是把这几份字典序列化到磁盘。

### 2.2 训练为什么必须认真对待检查点

大模型训练动辄持续数天到数周，期间节点崩溃、被集群抢占、loss 异常需要回滚，都是**常态**而非例外。检查点体系的三个硬需求：

- **原子性**：保存过程一旦中途死亡，不能留下一个「看起来存在、实际是半成品」的目录，否则断点续训会加载到损坏数据。
- **完整性**：光有模型权重不够。优化器状态（AdamW 的动量约占模型参数的 2 倍内存）、训练进度（第几步、第几个 epoch）、随机数发生器状态，任何一项丢失都无法精确续训。
- **不误覆盖**：人写的配置脚本跑两遍很常见，重复保存到同一目录应当报错而非静默覆盖掉唯一的好快照。

### 2.3 三个回顾性概念（来自前面各讲）

- **rank / world_size / barrier**：分布式训练中每个进程是一个 rank；`barrier()` 让所有 rank 互相等待到齐。OLMo 的 `barrier()` 在未初始化进程组时是**空操作**（[olmo/torch_util.py:101-103](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py#L101-L103)），这让单机代码与分布式代码可以共用一套逻辑。
- **dist_model 的三种形态**（u4-l1、u5-l4）：训练入口把模型包装成 FSDP、DDP 或 `SingleAccelerator`（单机的转发壳，见 [olmo/torch_util.py:163-171](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py#L163-L171)）之一。本讲大量代码按这三个类型分支。
- **三类检查点**（u1-l5 首次引入，u4-l2 在 fit 循环中见过触发点）：`sharded`（分片、用于续训）、`unsharded`（非分片、用于发布与评估）、`sharded_ephemeral`（只保留最近一份的崩溃保护）。枚举定义在 [olmo/config.py:892-895](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L892-L895)。

### 2.4 NFS：共享文件系统与「可见性延迟」

多机训练通常把检查点写到一块所有节点共享的 NFS（网络文件系统）磁盘上。NFS 的目录元数据在各节点间有**短暂不一致窗口**：rank 0 刚创建的目录，其他 rank 立刻 `exists()` 可能返回 `False`。这不是 bug，是缓存一致性问题。OLMo 用一个小工具函数显式轮询等待，见后文 `wait_for`。

## 3. 本讲源码地图

| 文件 | 角色 |
| --- | --- |
| [olmo/checkpoint.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py) | 本讲主战场：`Checkpointer` 基类、`FullCheckpointer`，以及模块级 `save_state_dict` / `load_state_dict` 工具函数。分片实现（`TorchNewStyleShardedCheckpointer` 等）留待 u6-l2 |
| [olmo/train.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py) | Trainer 侧编排：`trainer_state_dict()` 装什么、`_save_checkpoint()` 公共流程、`save/restore_unsharded_checkpoint()` |
| [olmo/util.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py) | `wait_for`（轮询等待）、`dir_is_empty`（空目录判定） |
| [olmo/torch_util.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py) | `barrier`、rank 工具函数、`SingleAccelerator` |
| [olmo/config.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py) | `CheckpointType`、`save_overwrite`、`sharded_checkpointer` 等配置字段 |
| [tests/checkpoint_test.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/checkpoint_test.py) | 官方测试参照（GPU 专用，本讲实践会把它改造成 CPU 版本） |

## 4. 核心概念与源码讲解

### 4.1 Checkpointer 接口：统一的保存/恢复契约

#### 4.1.1 概念说明

Trainer 在 fit 主循环里只问一个问题：「到点了没？到点了就存」（u4-l2 见过 `save_interval` 触发点）。至于**怎么存**——是每个 rank 各写自己那一片，还是 rank 0 聚合出完整模型——Trainer 不想关心。于是 OLMo 把「怎么存」抽象成 `Checkpointer` 基类：

- 分片存（`sharded` / `sharded_ephemeral`）：由 `build_sharded_checkpointer` 工厂按配置选择 4 种分片实现之一（u6-l2 的主题）。
- 非分片存（`unsharded`）：**不走工厂**，固定用本讲的 `FullCheckpointer`（见 [olmo/train.py:572-576](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L572-L576) 中 `Trainer.save_unsharded_checkpoint` 直接 `FullCheckpointer(self.cfg)`）。

另一个重要澄清：规格里常说「三个抽象方法」，但看源码会发现**真正标记为 `@abstractmethod` 的只有两个**（保存与恢复）；第三个 `unshard_checkpoint`（把分片检查点合并为完整 state dict）是**普通方法，默认抛 `NotImplementedError`**，子类按需实现。作者在 docstring 里写明了原因："child classes are not required to implemented this"——不是每个 Checkpointer 都有可合并的分片产物。

#### 4.1.2 核心流程

从 fit 循环到磁盘文件的完整调用链（非分片路径）：

```text
fit() 主循环（每 batch 检查）
  └─ global_step % save_interval_unsharded == 0 ?        [olmo/train.py:1299-1305]
      └─ Trainer.save_checkpoint(CheckpointType.unsharded)
          └─ Trainer.save_unsharded_checkpoint()          直接 new FullCheckpointer(self.cfg)
              └─ Trainer._save_checkpoint(checkpointer, type)   公共编排层
                  ├─ 计算 checkpoint_dir = save_folder / f"step{N}-unsharded"
                  ├─ checkpointer.save_checkpoint(...)     ← 契约方法（本讲的实现细节）
                  ├─ 更新 latest-unsharded 符号链接
                  └─ 按保留数量删除旧检查点
```

公共编排层 `_save_checkpoint`（[olmo/train.py:446-519](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L446-L519)）负责目录命名、`latest` 链接、滚动删除；而模型/优化器/状态的具体序列化则完全委托给 checkpointer。这种分层意味着：**换一种 checkpointer，不会影响目录管理逻辑，反之亦然**。

CheckpointType 与实现的关系一览：

| CheckpointType | Checkpointer 实现 | 选择方式 | 典型用途 |
| --- | --- | --- | --- |
| `sharded` | `TorchNewStyleShardedCheckpointer` 等 4 种 | 工厂 `build_sharded_checkpointer`（[olmo/checkpoint.py:2017-2030](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L2017-L2030)） | 断点续训 |
| `sharded_ephemeral` | 同上（工厂） | 仅保留 1 份（[olmo/train.py:459-463](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L459-L463)） | 崩溃保护 |
| `unsharded` | `FullCheckpointer` | 硬编码 `FullCheckpointer(self.cfg)`（[olmo/train.py:573](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L573)） | 发布、评估、转 HF 格式 |

#### 4.1.3 源码精读

**基类定义与两个抽象方法**（[olmo/checkpoint.py:502-532](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L502-L532)）：

```python
class Checkpointer(metaclass=ABCMeta):
    def __init__(self, cfg: TrainConfig, thread_count: Optional[int] = None):
        self.cfg = cfg
        self.thread_count = thread_count or default_thread_count()

    @abstractmethod
    def save_checkpoint(self, dir, dist_model, optim, train_state, *, upload_to=None) -> None: ...

    @abstractmethod
    def restore_checkpoint(self, load_path, dist_model, optim, *, local_cache=None,
                            load_optimizer_state=True) -> Dict[str, Any]:
        """Restores a checkpoint to the model and optimizer. Returns the remaining trainer state."""
```

要点：

- 构造函数只持有 `TrainConfig`，因此每个 checkpointer 都能读到 `save_overwrite`、`save_folder` 等全局策略；`thread_count` 默认取机器核数（`default_thread_count()`）。
- `save_checkpoint` 的入参是「四件套」：目标目录、包装后的 `dist_model`、`optim`、以及一个自由字典 `train_state`（训练进度）。`restore_checkpoint` 的返回值恰是保存进去的 `train_state`——**模型与优化器状态被就地写入对象，只有 trainer state 以返回值形式交还**，这个分工贯穿所有实现。
- `restore_checkpoint` 的 `load_optimizer_state=True/False` 开关，对应配置里的 `reset_optimizer_state`（u6-l3 会看到它配合 BoltOnWarmupScheduler 处理 loss spike）。

**可选的 `unshard_checkpoint`**（[olmo/checkpoint.py:534-548](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L534-L548)）：

```python
def unshard_checkpoint(self, load_path, *, local_cache=None, load_optimizer_state=True,
                       load_trainer_state=True, device=None):
    """
    Unshard a checkpoint.
    Note this is not marked abstract because child classes are not required to implemented this.
    """
    raise NotImplementedError
```

它返回三元组 `(model_state_dict, optim_state_dict, trainer_state)`，服务于 `scripts/unshard.py` 工具链（u6-l4 主题）。

#### 4.1.4 代码实践（源码阅读型）

1. **实践目标**：把「CheckpointType → Trainer 方法 → Checkpointer 实现」的映射亲手梳理一遍，确认你理解了接口与实现的分工。
2. **操作步骤**：
   - 打开 [olmo/train.py:610-624](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L610-L624)，阅读 `Trainer.save_checkpoint` 的三分支分发。
   - 追进 [olmo/train.py:572-576](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L572-L576)（unsharded）与 [olmo/train.py:521-525](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L521-L525)（sharded），对比两者获取 checkpointer 实例的方式有何不同（提示：一个硬编码，一个走工厂）。
   - 再看恢复侧 [olmo/train.py:626-656](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L626-L656)，注意 `checkpoint_type is None` 时如何仅凭路径后缀 `-unsharded` 推断类型。
3. **需要观察的现象**：`restore_checkpoint` 里没有 if-else 判断 `load_path` 是否存在——类型推断只看名字后缀。
4. **预期结果**：你应能不看讲义写出 3 行结论：unsharded 保存固定用 FullCheckpointer；sharded 保存由配置 `sharded_checkpointer`（默认 `torch_legacy`，[olmo/config.py:1127](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1127)）决定；恢复时路径以 `-unsharded` 结尾即走非分片恢复。

#### 4.1.5 小练习与答案

**练习 1**：为什么 `unshard_checkpoint` 不设计成抽象方法？如果把它改成抽象方法，哪些类会受害？

**参考答案**：并非所有 Checkpointer 的产物都需要（或能够）「合并出完整 state dict」。`FullCheckpointer` 本身保存的就是完整非分片状态，直接读文件即可（它另行提供了 `load_checkpoint` 辅助方法），把它强制成抽象会逼着每个子类写无意义的实现；而 `save_state_dict`/`load_state_dict` 这类模块级函数根本没有 Checkpointer 实例。用普通方法 + 默认抛 `NotImplementedError`，等于声明「这是可选能力，调用方自负其责」。

**练习 2**：`save_checkpoint` 的 `train_state` 参数和 `restore_checkpoint` 的返回值是什么关系？

**参考答案**：同一个字典的「存进去 / 拿出来」。模型与优化器状态通过 `dist_model`、`optim` 对象就地写入，无需返回；trainer state（进度、RNG 等）是普通字典，保存时作为入参序列化，恢复时作为返回值交还，由 Trainer 的 `load_trainer_state_dict()` 解析。

### 4.2 原子写入：_temporary_wd 与 NFS 竞态

#### 4.2.1 概念说明

朴素的做法是「打开目标目录直接往里写文件」。致命场景：写到一半进程被杀（集群抢占最常见），留下一个只写了一半的 `step3000/` 目录。恢复逻辑「找最新检查点」时会被这个残缺目录骗到，加载失败甚至加载到半份权重。

`_temporary_wd`（wd = working directory）的解法是经典的**写时复制 + 原子替换**：

1. 所有文件先写进 `<目标目录名>-tmp`；
2. 全部写完且各 rank 确认成功后，把 `-tmp` 目录一次性 rename 成正式目录。

文件系统保证：同一文件系统内的 rename 是**原子**的——任何观察者要么看到旧状态（目录不存在），要么看到完整的 `step3000/`，不存在中间态。中途崩溃时，残骸只可能是 `-tmp` 目录（下次保存会先删掉它），正式目录永远完整。

而 `save_overwrite` 开关则回答「目录已存在怎么办」：默认 `False`（[olmo/config.py:1070](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1070)）直接抛 `FileExistsError` 拒绝覆盖；`True` 时先整目录删除。

#### 4.2.2 核心流程

把 `_temporary_wd`（[olmo/checkpoint.py:550-603](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L550-L603)）翻译成伪代码：

```text
进入 with 块前：
  1. 正式目录非空？
       ├─ save_overwrite=True → fs_local_rank 0 删除整个正式目录
       └─ save_overwrite=False → raise FileExistsError        # 防误覆盖
  2. barrier()（各 rank 对齐「目录已清理」这一事实）
  3. fs_local_rank 0 删除残留的 -tmp 目录，并新建空 -tmp
  4. wait_for(-tmp 目录在我这台机器的文件系统上可见)           # 对付 NFS 延迟
  5. barrier()

yield -tmp 目录          ← 子类在这一段里尽情写文件

with 块正常退出后：
  6. barrier()（确保所有 rank 都写完了）
  7. fs_local_rank 0 执行 tmp.replace(正式目录)               # 原子替换
       └─ 捕获 FileNotFoundError：别的节点的 fs_local_rank 0 已替换过
  8. wait_for(正式目录在我这台机器的文件系统上可见)            # 再次对付 NFS
  9. barrier()
（with 块中抛异常则跳过 6-9，正式目录保持原样）
```

#### 4.2.3 源码精读

**防覆盖检查**（[olmo/checkpoint.py:552-559](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L552-L559)）：

```python
checkpoint_dir = Path(dir)
if not dir_is_empty(checkpoint_dir):
    if self.cfg.save_overwrite:
        if get_fs_local_rank() == 0:
            shutil.rmtree(checkpoint_dir, ignore_errors=True)
    else:
        raise FileExistsError(checkpoint)
```

`dir_is_empty`（[olmo/util.py:302-310](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L302-L310)）把「目录不存在」也视为空，所以首次保存不报错。注意删除动作只由 `get_fs_local_rank() == 0` 执行——这里的精妙之处见下文 fs_local_rank 与 global rank 的辨析。

**NFS 可见性等待**（[olmo/checkpoint.py:571-575](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L571-L575)）：

```python
# In the cases where we're using a shared NFS drive between ranks to save checkpoints,
# creating the temp directory from rank 0 might not be immediately
# realized in the file systems of the other ranks.
# So we wait here across all ranks until that tmp checkpoint directory is visible.
wait_for(lambda: checkpoint_dir_tmp.exists(), "Waiting for checkpoint directory", timeout=10.0)
```

`wait_for`（[olmo/util.py:289-295](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L289-L295)）就是「每 0.5 秒问一次，超过 10 秒抛 `TimeoutError`」的朴素轮询。工程上它把一个飘忽的竞态转化成一个确定的、可报错的等待。

**原子替换与双重竞态兜底**（[olmo/checkpoint.py:584-601](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L584-L601)）：

```python
if get_fs_local_rank() == 0:
    try:
        checkpoint_dir_tmp.replace(checkpoint_dir)
    except FileNotFoundError:
        # Caught when another (file-system) local rank 0 has already replaced the tmp directory.
        if not checkpoint_dir.exists():
            raise
...
wait_for(lambda: checkpoint_dir.exists(), "Waiting for checkpoint directory", timeout=10.0)
```

两个值得咀嚼的细节：

- **fs_local_rank ≠ global rank**（[olmo/torch_util.py:57-65](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py#L57-L65)）：多机训练时，如果各节点写的是**同一块** NFS 盘，目录操作应由全局 rank 0 做一次；如果各节点各有各的本地盘，则应由每个节点的 local rank 0 各做一次。`get_fs_local_rank()` 按环境变量 `OLMO_SHARED_FS` 与 `FS_LOCAL_RANK` 恰好返回「每块文件系统一个 0」。
- **`FileNotFoundError` 的双重含义**：`Path.replace` 抛 `FileNotFoundError` 可能是「真的出错了」，也可能是「另一个节点的 rank 0 已经抢先替换过了」（多节点各写各的本地盘、但路径恰好相同的情形）。代码用 `if not checkpoint_dir.exists(): raise` 来区分——目录最终存在就当作成功。

**Trainer 侧的报错转译**（[olmo/train.py:490-493](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L490-L493)）：

```python
except FileExistsError:
    raise OLMoConfigurationError(
        f"Checkpoint for step {self.global_step} already exists, use --save_overwrite to overwrite it"
    )
```

checkpointer 抛的裸 `FileExistsError` 到了 Trainer 这层被翻译成带操作指引的 `OLMoConfigurationError`——用户一看就知道该加 `--save_overwrite=true`。

#### 4.2.4 代码实践

1. **实践目标**：肉眼见证「临时目录 → 原子替换」的全过程，以及 with 块中途失败时正式目录毫发无损。
2. **操作步骤**：把下面这段保存为 `/tmp/twd_demo.py` 并运行（示例代码，仅依赖 olmo 与 torch）：

   ```python
   from pathlib import Path
   from olmo.checkpoint import FullCheckpointer
   from olmo.config import TrainConfig

   cfg = TrainConfig()          # save_overwrite 默认 False
   cp = FullCheckpointer(cfg)
   target = Path("/tmp/twd-demo/step1")

   # 场景一：正常流程，观察 -tmp 目录如何变成正式目录
   with cp._temporary_wd(target) as tmp:
       print("with 块内，写入临时目录:", tmp)          # /tmp/twd-demo/step1-tmp
       (tmp / "model.pt").write_bytes(b"fake weights")
       print("此时正式目录存在吗?", target.exists())     # False
   print("退出 with 后正式目录:", target, "内容:", list(target.iterdir()))

   # 场景二：中途失败，正式目录不应被创建
   target2 = Path("/tmp/twd-demo/step2")
   try:
       with cp._temporary_wd(target2) as tmp:
           (tmp / "model.pt").write_bytes(b"half-written")
           raise RuntimeError("模拟进程被杀死")
   except RuntimeError as e:
       print("捕获:", e)
   print("step2 正式目录存在吗?", target2.exists())     # False（半成品只在 -tmp 里）

   # 场景三：目录已存在且非空，save_overwrite=False → FileExistsError
   try:
       with cp._temporary_wd(target) as tmp:
           pass
   except FileExistsError as e:
       print("按预期抛出 FileExistsError:", e)
   ```

3. **需要观察的现象**：场景一中 `with` 块内正式目录不存在、退出后存在；场景二中 step2 始终不存在但可以检查 `/tmp/twd-demo/` 里是否残留 `step2-tmp`；场景三的报错信息就是目录路径。
4. **预期结果**：三次输出分别验证原子替换生效、失败回滚生效、防误覆盖生效。残留的 `step2-tmp` 目录正是「残骸只可能是 -tmp」论断的直接证据。若你在共享文件系统上运行，`wait_for` 的轮询通常瞬间通过，无法观察到延迟本身——这是正常的（本地文件系统没有可见性延迟）。

#### 4.2.5 小练习与答案

**练习 1**：为什么不把 `wait_for` 的 timeout 设得很大（比如 1 小时），一劳永逸？

**参考答案**：`wait_for` 是**故障检测器**而不是重试器。NFS 正常时可见性延迟是毫秒级；若 10 秒还看不到，说明大概率是挂载或权限出了真问题，此时快速失败并让训练框架的容错机制接管，远好于无声地卡住一小时、拖垮整个训练。

**练习 2**：`checkpoint_dir_tmp.replace(checkpoint_dir)` 换成「先 rmtree 正式目录、再把 tmp 改名」两步操作，会失去什么性质？

**参考答案**：失去原子性。rmtree 和 rename 之间存在窗口：若此刻进程死亡，正式目录没了、tmp 也还没改名，检查点彻底丢失。单次 `Path.replace` 在同一文件系统内由内核保证原子性，观察者永远不会看到「两边都没有」的状态。

**练习 3**：`_temporary_wd` 中一共出现了几次 `barrier()`？各 guarding 什么不变量？

**参考答案**：4 次（[550-603](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L550-L603) 行内可数）。依次保证：(a) 清理/检查正式目录的动作在所有 rank 看来已完成再创建 tmp；(b) tmp 目录对全部 rank 可见后再开始写；(c) 所有 rank 都写完自己的文件后才允许替换；(d) 替换对全部 rank 可见后 with 块才算真正结束。单机训练时 `barrier()` 是空操作（见 2.3 节），所以本讲实践完全不受影响。

### 4.3 FullCheckpointer：一次完整的非分片保存与恢复

#### 4.3.1 概念说明

`FullCheckpointer` 是「把完整（unsharded / 非分片）模型与优化器状态写进一个目录」的实现。一次成功保存后，目录里是**四个文件**：

| 文件 | 内容 | 写入者 |
| --- | --- | --- |
| `model.pt` | 完整模型 state dict（`torch.save` 格式） | global rank 0 |
| `optim.pt` | 优化器 state dict | global rank 0 |
| `train.pt` | trainer state：进度 + 5 份 RNG 状态 + 检查点清单 | global rank 0 |
| `config.yaml` | 完整 `TrainConfig`（配置随 checkpoint 走，u1-l4 讲过 `BaseConfig.save`） | global rank 0 |

为什么这么贵还要存非分片版？三个用途：发布/评估时可直接 `torch.load` 单文件加载（HF 转换脚本的输入就是它，u7-l4）；产物与 world_size 解耦（分片检查点的可用性依赖当时的世界大小）；以及本仓库每 1000 步公开 checkpoint 的发布形态。代价是内存峰值：rank 0 要完整持有一份 fp32 state dict，约 \( N_{\text{params}} \times 4 \) 字节——13B 参数即约 52 GB，所以官方配置里 `save_interval_unsharded` 远比 `save_interval` 稀疏。

#### 4.3.2 核心流程

**保存**（对 `dist_model` 类型三分支）：

```text
_temporary_wd 进入（拿到 -tmp 目录，保证安全）
  ├─ dist_model 是 FSDP：
  │    以 FULL_STATE_DICT 模式 gather 完整 state dict 到 rank 0（offload 到 CPU）
  │    先写 model.pt → 释放 → 再写 optim.pt        # 分两次写，降低内存峰值
  ├─ dist_model 是 DDP / SingleAccelerator：
  │    直接取 dist_model.module.state_dict()（本来就有全量权重）
  │    写 model.pt → 写 optim.pt
  └─ 其他类型：只打一条日志（不写文件）
  global rank 0 写 train.pt（trainer state）
  global rank 0 写 config.yaml
_temporary_wd 退出（原子替换）
```

**恢复**（对称地三分支，之后统一加载 `train.pt`）：

```text
  ├─ FSDP 分支：先把所有 flat param 填成 NaN → 逐分片拷贝权重 → 断言无残留 NaN
  │             （任何没被 checkpoint 覆盖到的参数都会以 NaN 形式暴露）
  ├─ DDP / Single 分支：module.load_state_dict(strict=True)（按名字精确匹配）
  └─ 其他类型：raise NotImplementedError
  加载 optim.pt（可用 load_optimizer_state=False 跳过）
  加载 train.pt → 作为返回值交给 Trainer 解析
```

#### 4.3.3 源码精读

**保存的主干**（[olmo/checkpoint.py:620-679](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L620-L679)）：

```python
with self._temporary_wd(dir) as checkpoint_dir:
    if isinstance(dist_model, FSDP):
        with FSDP.state_dict_type(
            dist_model,
            state_dict_type=StateDictType.FULL_STATE_DICT,
            state_dict_config=FullStateDictConfig(rank0_only=True, offload_to_cpu=True),
            optim_state_dict_config=FullOptimStateDictConfig(rank0_only=True, offload_to_cpu=True),
        ):
            # We'll write the model and optim state dicts individually to reduce (CPU) memory consumption.
            model_state_dict = dist_model.state_dict()
            self._write_model_dict(model_state_dict, checkpoint_dir, upload_to, ...)
            optim_state_dict = FSDP.optim_state_dict(dist_model, optim)
            self._write_optim_dict(optim_state_dict, checkpoint_dir, upload_to, ...)
    elif isinstance(dist_model, (DDP, SingleAccelerator)):
        model_state_dict = dist_model.module.state_dict()
        self._write_model_dict(model_state_dict, checkpoint_dir, upload_to, ...)
        optim_state_dict = optim.state_dict()
        self._write_optim_dict(optim_state_dict, checkpoint_dir, upload_to, ...)
```

三个关键点：

- FSDP 平时把参数**分片**在各 rank 上，`FULL_STATE_DICT + rank0_only=True + offload_to_cpu=True` 让 FSDP 在内部做一次 gather，只在 rank 0 上拼出完整字典并直接放到 CPU 内存（不占显存）。DDP 与 Single 则人手一份全量权重，无需 gather。
- 注释里写明「分别写 model 与 optim 是为了降低 CPU 内存峰值」：写完 model.pt 即可 `del` 掉字典再构造 optim 字典，两者不必同时存活。这与 `_write_model_dict` 末尾的 `del model_state_dict`（[olmo/checkpoint.py:806](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L806)）配合。
- `_write_model_dict` / `_write_optim_dict`（[olmo/checkpoint.py:794-822](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L794-L822)）内部都先判断 `get_global_rank() == 0`——**只有 rank 0 真正落盘**，其余 rank 只参加 `_temporary_wd` 里的 barrier。

**trainer state 与 config 的收尾**（[olmo/checkpoint.py:667-679](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L667-L679)）：

```python
# Save trainer state.
if get_global_rank() == 0:
    log.info("Saving trainer state...")
    save_state_dict(checkpoint_dir, "train.pt", trainer_state, upload_to=upload_to,
                    save_overwrite=self.cfg.save_overwrite, synchronize=False)
# Save config.
self._save_config(checkpoint_dir, upload_to=upload_to)
```

`synchronize=False` 是因为 `_temporary_wd` 已经做过 barrier，`save_state_dict` 内部无需再来一次（该函数在分布式保存其它文件时默认会 barrier，见 [olmo/checkpoint.py:276-280](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L276-L280)）。

**那 `train.pt` 里到底装了什么？** 看 Trainer 侧的 `trainer_state_dict()`（[olmo/train.py:322-339](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L322-L339)）：

```python
return {
    "epoch": self.epoch or 0,
    "global_step": self.global_step,
    "global_train_examples_seen_this_epoch": self.global_train_examples_seen_this_epoch,
    "global_train_tokens_seen": self.global_train_tokens_seen,
    "world_size": get_world_size(),
    "checkpoints": self.checkpoints,
    "unsharded_checkpoints": self.unsharded_checkpoints,
    "ephemeral_checkpoints": self.ephemeral_checkpoints,
    "rng": {
        "python": random.getstate(),
        "numpy": np.random.get_state(),
        "torch": torch.random.get_rng_state(),
        "cuda": torch.cuda.get_rng_state() if torch.cuda.is_available() else None,
        "mps": torch.mps.get_rng_state() if torch.backends.mps.is_available() else None,
    },
}
```

三类内容：**进度**（epoch / global_step / 两个 seen 计数，供 dataloader 定位与调度器推进，u4-l2 讲过这些状态字段）、**簿记**（三份检查点路径列表与 `world_size`——恢复时 `load_trainer_state_dict` 用 world_size 是否匹配来决定 RNG 状态可否安全恢复，详见 [olmo/train.py:420-429](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L420-L429) 的分支）、**随机性**（Python / NumPy / torch CPU / CUDA / MPS 五份 RNG 状态——没有它们，续训后 dropout、数据打乱、初始化都不再可复现；恢复函数在 [olmo/train.py:431-444](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L431-L444)）。

**恢复时的 NaN 校验**（FSDP 分支，[olmo/checkpoint.py:697-703](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L697-L703) 与 [731-739](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L731-L739)）：

```python
# fill everything with NaN, so we can check afterwards that every parameter has been restored
for module_name, module in dist_model.named_modules():
    if not isinstance(module, FSDP):
        continue
    for param in module.params:
        param.fill_(torch.nan)
...
# make sure that every parameter has been restored
for module_name, module in dist_model.named_modules():
    ...
    if torch.isnan(param).any():
        raise ValueError(f"Module '{module_name}' contains NaNs, "
                         f"this is likely a bug restoring from full checkpoints")
```

这是一个**用哨兵值做完备性证明**的技巧：先全量污染成 NaN，再从 checkpoint 拷贝覆盖；拷完若仍有 NaN，说明恢复代码有遗漏路径。FSDP 分支需要这种手工防御，因为它绕过 `load_state_dict`、直接向 flat param 的分片区间 `copy_`（[olmo/checkpoint.py:714-729](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L714-L729)，键名还要经 `_make_state_dict_compatible` 适配，这是 u3-l5 提过的 block group 重排）。DDP / Single 分支则简单直接——`dist_model.module.load_state_dict(state_dict_to_load, strict=True)`（[olmo/checkpoint.py:763-767](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L763-L767)），`strict=True` 本身就是完备性校验：多键少键都当场报错。

**`train.pt` 的向后兼容**（[olmo/checkpoint.py:785-792](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L785-L792)）：

```python
try:
    trainer_state = load_state_dict(load_path, "train.pt", local_cache=local_cache)
except FileNotFoundError:
    # for backwards compatibility
    trainer_state = load_state_dict(load_path, "other.pt", local_cache=local_cache)
```

旧版 OLMo 的这个文件叫 `other.pt`，改名后对旧 checkpoint 依然可读——开源项目对历史产物的兼容承诺。

**加载辅助方法**（[olmo/checkpoint.py:876-889](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L876-L889)）：`FullCheckpointer.load_checkpoint()` 直接把 `model.pt`（可选 `optim.pt`）读成字典返回，不碰任何模型对象。这是给外部工具链（如 unshard 后加载、权重转换）准备的低门槛入口，也呼应了 tests 里的用法。

**官方测试参照**（[tests/checkpoint_test.py:61-69](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/checkpoint_test.py#L61-L69)）：

```python
full_checkpointer = FullCheckpointer(train_config)
checkpoint_dir_full = tmp_path / "checkpoint-unsharded"
full_checkpointer.save_checkpoint(checkpoint_dir_full, fsdp_model1, optim1, {})

full_model_state_dict, full_optim_state_dict = full_checkpointer.load_checkpoint(
    checkpoint_dir_full, device=torch.device("cuda")
)
```

注意该测试是 `@pytest.mark.gpu` 且要求 ≥2 张 CUDA 卡（[tests/checkpoint_test.py:118-119](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/checkpoint_test.py#L118-L119)），走的是 FSDP 分支；下面的实践把它改造成 CPU 单进程 + `SingleAccelerator` 分支。

#### 4.3.4 代码实践（主实践：单进程保存→恢复闭环）

1. **实践目标**：在单机 CPU 上用 `FullCheckpointer` 完成一次完整的「训练 → 保存 → 恢复 → 逐张量对账」，并触发 `FileExistsError` 防覆盖路径。全程不需要 GPU 与分布式环境。
2. **操作步骤**：把以下内容保存为 `/tmp/full_cp_practice.py` 并运行（示例代码，参照 [tests/checkpoint_test.py:20-25](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/checkpoint_test.py#L20-L25) 的模型+优化器构造方式，但以 OLMo 小模型替代 `nn.Linear`、以 `SingleAccelerator` 替代 FSDP）：

   ```python
   import torch
   from pathlib import Path
   from olmo.checkpoint import FullCheckpointer
   from olmo.config import ModelConfig, OptimizerConfig, OptimizerType, TrainConfig
   from olmo.model import OLMo
   from olmo.optim import build_optimizer
   from olmo.torch_util import SingleAccelerator

   torch.manual_seed(0)

   # 1. 构建小模型 + 优化器，包一层 SingleAccelerator（FullCheckpointer 只认 FSDP/DDP/Single）
   model_cfg = ModelConfig(d_model=64, n_heads=4, n_layers=2, vocab_size=256,
                           embedding_size=256, init_device="cpu")
   train_cfg = TrainConfig(optimizer=OptimizerConfig(name=OptimizerType.adamw,
                                                     learning_rate=1e-3))
   model1 = OLMo(model_cfg)
   dist_model1 = SingleAccelerator(model1)
   optim1 = build_optimizer(train_cfg, model1)

   # 2. 跑几步“伪训练”，让参数与优化器状态偏离初始值
   for step in range(3):
       ids = torch.randint(0, 256, (2, 32))
       loss = model1(input_ids=ids).logits.sum()
       optim1.zero_grad(set_to_none=True)
       loss.backward()
       optim1.step()

   # 3. 非分片保存
   cp = FullCheckpointer(train_cfg)                 # save_overwrite 默认 False
   ckpt_dir = Path("/tmp/full-cp/step3-unsharded")
   trainer_state = {"global_step": 3, "epoch": 0, "world_size": 1}
   cp.save_checkpoint(ckpt_dir, dist_model1, optim1, trainer_state)
   print("产物文件:", sorted(p.name for p in ckpt_dir.iterdir()))

   # 4. 构建第二个模型（随机初始化必然不同），从 checkpoint 恢复
   torch.manual_seed(123)
   model2 = OLMo(model_cfg)
   optim2 = build_optimizer(TrainConfig(optimizer=train_cfg.optimizer), model2)
   restored_state = cp.restore_checkpoint(ckpt_dir, SingleAccelerator(model2), optim2)

   # 5. 逐张量对账：参数与优化器状态都应完全一致
   for (n1, p1), (n2, p2) in zip(model1.state_dict().items(), model2.state_dict().items()):
       assert n1 == n2 and torch.equal(p1, p2), f"参数不一致: {n1}"
   s1, s2 = list(optim1.state.values()), list(optim2.state.values())
   assert len(s1) == len(s2)
   for d1, d2 in zip(s1, s2):
       for k in d1:
           assert torch.equal(d1[k], d2[k]), f"优化器状态不一致: {k}"
   print("参数与优化器状态逐张量一致 ✓  trainer_state =", restored_state)

   # 6. 防误覆盖：同一目录再存一次 → FileExistsError
   try:
       cp.save_checkpoint(ckpt_dir, dist_model1, optim1, trainer_state)
   except FileExistsError as e:
       print("按预期抛出 FileExistsError:", e)

   # 7. 加上 save_overwrite=True 后覆盖成功
   train_cfg.save_overwrite = True
   FullCheckpointer(train_cfg).save_checkpoint(ckpt_dir, dist_model1, optim1, trainer_state)
   print("save_overwrite=True 覆盖保存成功 ✓")
   ```

3. **需要观察的现象**：
   - 第 3 步打印的产物清单应为 `['config.yaml', 'model.pt', 'optim.pt', 'train.pt']` 四个文件；保存过程中若你用 `ls /tmp/full-cp/` 快照观察，可能瞥见 `step3-unsharded-tmp` 目录（4.2 的原子替换在起作用）。
   - 第 5 步两组断言全部通过，且 `restored_state` 就是你存进去的 `trainer_state` 字典（`global_step=3`）。
   - 第 6 步抛出 `FileExistsError`，异常消息体就是目录路径；注意直接调用 checkpointer 拿到的是裸异常，只有经 Trainer（[olmo/train.py:490-493](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L490-L493)）才会转译成带 `--save_overwrite` 指引的 `OLMoConfigurationError`。
   - 第 7 步不报错。
4. **预期结果**：全部按上述现象输出。两个易踩的坑：(a) 忘了用 `SingleAccelerator` 包装模型时，`save_checkpoint` 会落入 else 分支、只打一条日志不写任何文件（[olmo/checkpoint.py:662-665](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L662-L665)），而 `restore_checkpoint` 则直接 `NotImplementedError`（[olmo/checkpoint.py:780-783](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L780-L783)）；(b) 恢复用的 `model2` 必须与 `model1` 结构（config）完全一致，否则 `strict=True` 当场报键不匹配。本实践预期结果基于源码逻辑推演，具体输出待本地验证。

#### 4.3.5 小练习与答案

**练习 1**：`FullCheckpointer` 保存 FSDP 模型时为什么 `rank0_only=True`，恢复时却是 `rank0_only=False`？

**参考答案**：保存是「多合一」：完整字典只需要一份，让它只落在 rank 0 即可落盘，其余 rank 免去拼装与内存开销。恢复是「一分多」：每个 rank 都要拿到属于自己的那部分权重去填充本地参数（配合 NaN 哨兵校验），因此 gather 的产物必须对每个 rank 都可见（[olmo/checkpoint.py:690-696](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L690-L696) 两个 `rank0_only=False`）。

**练习 2**：`train.pt` 里为什么要存 `world_size`？

**参考答案**：RNG 状态与 world_size 强耦合：多 rank 下各进程的随机流不同，单 rank 的快照对多 rank 恢复没有意义甚至有害。所以 `load_trainer_state_dict` 只有在 `state_dict["world_size"] == get_world_size()` 时才恢复 RNG（[olmo/train.py:420-429](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L420-L429)），否则打 warning 并跳过——典型场景是从非分片 checkpoint（`world_size=1`）恢复到多卡训练。

**练习 3**：如果你只想从 checkpoint 里把模型权重拿出来做评估（不关心优化器与训练进度），用哪个入口最省事？

**参考答案**：`FullCheckpointer.load_checkpoint(load_path, load_optimizer_state=False)`（[olmo/checkpoint.py:876-889](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L876-L889)），或直接 `load_state_dict(load_path, "model.pt")`。它们不要求构造结构一致的模型对象，返回的是纯字典，适合转换/分析工具链。

## 5. 综合实践

**任务：为一次「迷你灾难恢复」编写剧本并验证。** 目标是把本讲三个模块串成一条线：接口层决定「谁」来存（4.1），原子层保证「存得安全」（4.2），FullCheckpointer 决定「存什么、怎么恢复」（4.3）。

**步骤**：

1. 取 4.3.4 的脚本为底子，做三处升级：
   - **升级 A（对应 4.1）**：不再直接调用 `cp.save_checkpoint`，而是完整复刻 Trainer 的调用顺序：`ckpt_dir = Path("save-folder") / f"step{n}-unsharded"` → 保存 → 手动创建 `latest-unsharded` 符号链接指向该目录（对照 [olmo/train.py:495-506](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L495-L506) 的逻辑），体验 CheckpointType 这层编排。
   - **升级 B（对应 4.2）**：在保存后、恢复前，故意往 `ckpt_dir` 里放一个 `.partial` 文件模拟「半成品」，再写一个小的「找最新检查点」函数（按 `stepN-unsharded` 的 N 排序取最大），确认它不会把 `-tmp` 残骸当成候选；再以 `save_overwrite=False` 对同一目录二次保存，确认 `FileExistsError` 挡住了误覆盖。
   - **升级 C（对应 4.3）**：恢复后除了逐张量对比参数，再额外验证 (a) 用 `FullCheckpointer.load_checkpoint` 读取同一目录的 `model.pt`，与你恢复出的 `model2.state_dict()` 对比一致；(b) 把 `trainer_state` 里加一项 `"rng": {"python": __import__("random").getstate()}`，确认恢复返回值里它原样往返。
2. **验收标准**：脚本从零跑到尾无异常；`latest-unsharded` 链接指向的目录与恢复校验通过的目录是同一个；`FileExistsError` 的触发与 `save_overwrite=True` 的放行都被打印输出。

**预期结果**：一条完整的证据链，证明「非分片检查点从决定保存、安全落盘、到精确恢复」的每一环都可独立观察、可独立验证。具体输出待本地验证。

## 6. 本讲小结

- `Checkpointer` 基类定义了保存/恢复契约：两个 `@abstractmethod`（`save_checkpoint` / `restore_checkpoint`）加一个可选的 `unshard_checkpoint`；Trainer 按 `CheckpointType` 分发——sharded 走工厂，unsharded 固定 `FullCheckpointer`。
- `_temporary_wd` 用「先写 `-tmp` 目录、最后原子 rename」保证检查点目录永远完整；`save_overwrite=False` 时对已存在目录抛 `FileExistsError` 防误覆盖，Trainer 层把它转译成带操作指引的报错。
- NFS 共享盘上「rank 0 建好的目录其他 rank 可能暂时看不见」，`wait_for`（0.5s 轮询、10s 超时）把可见性竞态转化为确定等待；目录操作只由 `get_fs_local_rank() == 0` 执行，天然兼容「共享盘」与「各节点独立盘」两种拓扑。
- `FullCheckpointer.save_checkpoint` 按 dist_model 三分支（FSDP 用 `FULL_STATE_DICT` gather 到 rank 0；DDP/Single 直接取 `module.state_dict()`），产出 `model.pt`、`optim.pt`、`train.pt`、`config.yaml` 四件套，且 model 与 optim 分开写以压低内存峰值。
- 恢复侧的完备性校验各有招数：FSDP 分支先把参数全部污染成 NaN、恢复后断言无残留 NaN；DDP/Single 分支靠 `load_state_dict(strict=True)`。`train.pt` 的解释权在 Trainer 的 `load_trainer_state_dict`（深入展开见 u6-l3）。
- 一次完整保存 = 模型 + 优化器 + 训练进度 + 五份 RNG 状态 + 配置，五者齐备才叫可复现续训——这正是 OLMo「为科学家设计」理念在工程上的落点。

## 7. 下一步学习建议

本讲只覆盖了非分片路径。顺着两个方向继续：

1. **u6-l2 分片检查点的多种实现**：`TorchNewStyleShardedCheckpointer`（`torch.distributed.checkpoint` + 自研 `RemoteFileSystemWriter/Reader` 直传 S3）、`LocalShardedCheckpointer`（按 flat param 分片）等四种实现的设计取舍，以及 `build_sharded_checkpointer` 工厂的配置选择（`ShardedCheckpointerType`，[olmo/config.py:898-902](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L898-L902)）。建议先读 [olmo/checkpoint.py:892-967](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L892-L967) 的 `TorchNewStyleShardedCheckpointer.save_checkpoint`，对比它与 FullCheckpointer 对 `_temporary_wd` 的不同用法。
2. **u6-l3 断点续训**：`Trainer.load_trainer_state_dict` 如何消费本讲保存的 `train.pt`（`restore_dataloader=False`、`fast_forward_batches`、RNG 按 world_size 匹配才恢复），以及 `scripts/train.py` 的 `try_load_latest_save` 三级回退。本讲的 `trainer_state_dict()`（[olmo/train.py:322-339](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L322-L339)）是那讲的直接前置。
