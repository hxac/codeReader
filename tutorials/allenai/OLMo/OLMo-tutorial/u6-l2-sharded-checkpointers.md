# 分片检查点的多种实现

> 所属单元：u6 检查点与容错：保存、分片与续训（第 2 讲，前置：u6-l1 Checkpointer 抽象与 FullCheckpointer）

## 1. 本讲目标

学完本讲，你应该能够：

1. 解释为什么大模型训练**必须**用分片方式保存检查点，并说出 OLMo 的四种分片实现（`torch_new` / `torch_legacy` / `local` / `olmo_core`）各自的产物文件布局、是否要求 world size 一致、能否跨 world size 恢复。
2. 精读 `TorchNewStyleShardedCheckpointer` 的存储层：它如何借助 `torch.distributed.checkpoint`（dist_cp）的「规划—执行」模型写出 `.metadata` + `.distcp` 文件，`RemoteFileSystemWriter/Reader` 如何支持 S3 直传与远端字节级读取，以及为什么这套格式天然支持「换个 world size 恢复」（resharding）。
3. 理解 `LocalShardedCheckpointer` 的独特设计：完全绕过 FSDP 的 state_dict 协议，直接把每个 rank 的 `FlatParameter` 分片数据连同元数据落盘，从而让**单进程、无需分布式初始化**就能把分片检查点合并成完整模型。
4. 会用 `build_sharded_checkpointer` 工厂函数和 `TrainConfig` 的 `sharded_checkpointer` / `load_path_sharded_checkpointer` 两个字段，分别为「保存」和「恢复」选择合适的实现。

## 2. 前置知识

### 2.1 为什么要「分片」保存：算一笔内存账

u6-l1 的 `FullCheckpointer` 把完整模型与优化器状态聚合到 rank 0 再写盘。这条路对 20M 的 tiny 模型毫无压力，但对真正的预训练模型行不通。设参数量为 \(P\)（fp32 存储，每元素 4 字节），AdamW 为每个参数额外维护两个动量（`exp_avg` 与 `exp_avg_sq`），优化器状态是参数量的 2 倍。于是「完整保存」需要单个进程持有的内存为：

\[ M_{\text{full}} = 4P \times (1 + 2) = 12P \ \text{字节} \]

对 7B 模型（\(P = 7\times 10^9\)），\(M_{\text{full}} \approx 84\) GB——这还没算聚合过程中的临时副本。而分片保存让每个 rank 只把自己分到的那一片写盘，\(W\) 个 rank 时每进程内存约为：

\[ M_{\text{shard}} \approx 12P / W \]

这就是「分片检查点」存在的根本理由。代价是：磁盘上的产物是「拼图」，任何想用它的进程都得知道每片拼在图的哪个位置——四种分片实现的一切差异，本质上都是「怎么描述和重组这张拼图」的差异。

### 2.2 FSDP flat param 与 ShardedTensor（回顾 u5-l4）

- FSDP 把每个 FSDP 单元内的所有参数**拼接成一维的 `FlatParameter`**，第 \(r\) 个 rank 只持有其中连续的一片（shard）。
- 在 `FSDP.state_dict_type(..., StateDictType.SHARDED_STATE_DICT)` 上下文中，`state_dict()` 的值不再是普通张量，而是 `ShardedTensor`：它带着「完整张量的形状 + 我这一片的偏移量」等元数据。本讲会看到两类截然不同的处理思路：交给 dist_cp 规划落盘（torch_new），或直接 pickle 整个对象（torch_legacy）。

### 2.3 torch.distributed.checkpoint（dist_cp）是什么

[olmo/checkpoint.py:20](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L20) 引入的 `torch.distributed.checkpoint` 是 PyTorch 官方分布式检查点库（仓库要求 `torch>=2.1`，见 [pyproject.toml:15-28](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/pyproject.toml#L15-L28)）。它的核心思想与 `torch.save` 完全不同，是「**规划—执行**」两阶段：

1. **规划（plan）**：`SavePlanner` 先集体商定每个张量由哪个 rank 写、写到哪个文件的哪个字节区间；
2. **执行**：各 rank 把自己负责的字节区间并行写出，最后由协调者把全局索引写入一个 `.metadata` 文件。

加载时 `LoadPlanner` 按 `.metadata` 反查：「我要的这片的字节在哪个文件的哪个偏移上」，按需精确读取。这个设计带来两个关键能力，本讲会反复用到：

- **resharding**：保存时 8 个 rank 分 8 片，加载时 4 个 rank 各取 2 片拼成自己那片——world size 可以变；
- **张量按原始字节落盘**，而非 pickle 整个 Python 对象树。

### 2.4 检查点目录从哪来（回顾 u4-l2、u6-l1）

Trainer 的公共编排层 `_save_checkpoint`（[olmo/train.py:446-489](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L446-L489)）负责目录命名：分片检查点存到 `save_folder/step{N}`，非分片存到 `step{N}-unsharded`（[olmo/train.py:475](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L475)），并维护 `latest` 符号链接与滚动删除。每个检查点目录里还有一份 `config.yaml`（u6-l1 的 `_save_config`），**它记录着 `sharded_checkpointer` 字段——即「这个目录是谁写的」**。恢复时若不显式指定类型，就要靠它回答「用哪种 reader 读」。

## 3. 本讲源码地图

| 文件 | 角色 |
| --- | --- |
| [olmo/checkpoint.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py) | 本讲主战场：模块级函数 `save_fsdp_model_and_optim_state` / `load_fsdp_model_and_optim_state` / `load_model_state`，存储层 `RemoteFileSystemWriter` / `RemoteFileSystemReader`，四种分片实现与 `build_sharded_checkpointer` 工厂 |
| [olmo/config.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py) | `ShardedCheckpointerType` 枚举；`TrainConfig.sharded_checkpointer`（保存用）与 `load_path_sharded_checkpointer`（恢复用） |
| [olmo/train.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py) | Trainer 侧编排：`save_sharded_checkpoint` / `save_ephemeral_checkpoint` / `restore_sharded_checkpoint` |
| [olmo/model.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py) | `OLMo.from_checkpoint` 如何按检查点类型把分片权重加载进裸模型 |
| [scripts/unshard.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/unshard.py) | `unshard_checkpoint` 的命令行封装（u6-l4 展开，本讲顺带认识） |
| [tests/checkpoint_test.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/checkpoint_test.py) | 官方 GPU 测试：FSDP 小模型 + `LocalShardedCheckpointer` 保存/恢复/合并全流程，本讲综合实践的参照 |

## 4. 核心概念与源码讲解

### 4.1 分片保存全景与工厂函数

#### 4.1.1 概念说明

u6-l1 留下的接口契约是：分片保存（`sharded` / `sharded_ephemeral`）**不走**非分片那条固定 `FullCheckpointer` 的路，而是交给工厂 `build_sharded_checkpointer` 按配置选择实现。枚举 `ShardedCheckpointerType` 定义了四种实现：

```python
class ShardedCheckpointerType(StrEnum):
    torch_new = "torch_new"
    torch_legacy = "torch_legacy"
    local = "local"
    olmo_core = "olmo_core"
```

见 [olmo/config.py:898-902](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L898-L902)。这是一张「按名取实现」的注册表，四种实现的设计取舍一览：

| 维度 | `torch_new` | `torch_legacy` | `local` | `olmo_core` |
| --- | --- | --- | --- | --- |
| 实现类 | `TorchNewStyleShardedCheckpointer` | `TorchLegacyShardedCheckpointer` | `LocalShardedCheckpointer` | `OlmoCoreCheckpointer` |
| 底层机制 | `torch.distributed.checkpoint`（规划—执行） | `torch.save` 直接 pickle `ShardedTensor` | 直接落盘 `FlatParameter` 分片 + 元数据 | 委托 `olmo_core` 库 |
| 产物（模型/优化器） | `model_and_optim/.metadata` + 每个 rank 一个 `.distcp` 数据文件 | 每个 rank 一个 `rank{N}.pt`（模型+优化器+trainer state 混装） | `model/rank{N}.pt`、`optim/rank{N}.pt`、`train/rank{N}.pt`、`metadata.yaml` | 由 olmo-core 决定（`model/`、`optim/`、`train/` 子目录） |
| trainer state | `train/rank{N}.pt`（按 rank 分文件） | 混在 `rank{N}.pt` 里 | `train/rank{N}.pt` | `train/rank{N}.pt`（olmo 侧自己存） |
| world size 必须一致？ | **否**（resharding） | **是**（docstring 明说） | **是**（metadata.yaml 校验） | 取决于 olmo-core 实现 |
| `unshard_checkpoint` 单进程合并 | 否（但 `load_model_state` 可单进程加载进裸模型） | 是（两种实现） | 是（这正是它的设计目标） | 委托 olmo-core 的 `unshard_model_state` |
| `OLMo.from_checkpoint` 直接加载 | 支持 | 不支持（须先 unshard） | 不支持（须先 unshard） | 支持 |

两个容易踩的「默认值陷阱」：

1. `TrainConfig.sharded_checkpointer` 的默认值是 **`torch_legacy`** 而不是 `torch_new`（[olmo/config.py:1127-1130](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1127-L1130)）——「legacy」是仓库内历史检查点的兼容底线。
2. 但仓库里**所有官方配置**（含 OLMo2-1B/7B/13B 预训练与退火配置）实际都写的是 `sharded_checkpointer: olmo_core`，例如 [configs/official-1124/OLMo2-7B-stage1.yaml:73](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-1124/OLMo2-7B-stage1.yaml#L73)。这印证了 u1-l1 说的迁移路线：最新的训练主力已经搬到 olmo-core，本仓库的 torch_new/torch_legacy/local 是「自有实现 + 历史格式兼容」的角色。

#### 4.1.2 核心流程

Trainer 侧的编排链（保存与恢复各一条）：

```text
【保存】fit 主循环到点（u4-l2）
  └─ Trainer.save_checkpoint(CheckpointType.sharded)        [olmo/train.py:610-621]
      └─ Trainer.save_sharded_checkpoint()                  [olmo/train.py:521-525]
          ├─ checkpointer = build_sharded_checkpointer(self.cfg)   ← 按 cfg.sharded_checkpointer 取实现
          └─ Trainer._save_checkpoint(checkpointer, "sharded")     公共编排：目录名 step{N}、latest 链接、滚动删除
              └─ checkpointer.save_checkpoint(dir, dist_model, optim, trainer_state, upload_to=远端目录)

【恢复】scripts/train.py 启动时
  └─ trainer.restore_checkpoint(cfg.load_path, sharded_checkpointer=cfg.load_path_sharded_checkpointer)
      └─ Trainer.restore_checkpoint()                        [olmo/train.py:626-656] 按路径后缀/类型分发
          └─ Trainer.restore_sharded_checkpoint()            [olmo/train.py:549-570]
              ├─ optim.zero_grad(set_to_none=True)           ← 先清梯度，避免把梯度也聚合
              ├─ checkpointer = build_sharded_checkpointer(self.cfg, name=sharded_checkpointer)
              │                                              ← 恢复可以用与保存时不同的实现！
              ├─ trainer_state = checkpointer.restore_checkpoint(load_path, dist_model, optim, ...)
              └─ self.load_trainer_state_dict(trainer_state) ← 进度、RNG 状态回填
```

注意一个关键分工：`_save_checkpoint` 管目录与生命周期，`build_sharded_checkpointer` 管字节格式。**换一种 checkpointer 不影响目录管理，反之亦然**——这是 u6-l1 分层设计的延续。

#### 4.1.3 源码精读

**（1）工厂函数**——[olmo/checkpoint.py:2017-2030](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L2017-L2030)：

```python
def build_sharded_checkpointer(
    cfg: TrainConfig, *, name: Optional[ShardedCheckpointerType] = None, use_shared_mem_impl: bool = False
) -> Checkpointer:
    name = name or cfg.sharded_checkpointer
    if name == ShardedCheckpointerType.torch_new:
        return TorchNewStyleShardedCheckpointer(cfg)
    elif name == ShardedCheckpointerType.torch_legacy:
        return TorchLegacyShardedCheckpointer(cfg, use_shared_mem_impl=use_shared_mem_impl)
    elif name == ShardedCheckpointerType.local:
        return LocalShardedCheckpointer(cfg)
    elif name == ShardedCheckpointerType.olmo_core:
        return OlmoCoreCheckpointer(cfg)
    else:
        raise NotImplementedError(name)
```

这段代码做了三件事：`name` 缺省时回退到配置字段 `cfg.sharded_checkpointer`；`use_shared_mem_impl` 只对 `torch_legacy` 有意义（4.3 讲它的一种特殊 unshard 实现）；未知类型 fail-loudly 抛 `NotImplementedError`。

**（2）两个配置字段各管一头**。「保存用哪种」由 [olmo/config.py:1127-1130](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1127-L1130) 的 `sharded_checkpointer` 决定；「恢复 `load_path` 时用哪种 reader」由 [olmo/config.py:1103-1106](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1103-L1106) 的 `load_path_sharded_checkpointer` 决定，默认 `None`（沿用保存类型）。它的消费点在训练入口：

[scripts/train.py:351-358](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L351-L358) 在加载 `cfg.load_path` 时把该字段透传给 `trainer.restore_checkpoint(..., sharded_checkpointer=cfg.load_path_sharded_checkpointer)`，最终落到 [olmo/train.py:560](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L560) 的 `build_sharded_checkpointer(self.cfg, name=sharded_checkpointer)`。**为什么要允许「保存者」和「读取者」不同**？典型场景：拿到一份 2023 年用 `local` 存的历史检查点，但新训练想用 `olmo_core` 继续存——读取时指定 `load_path_sharded_checkpointer=local` 即可，不必转换整个数据集。

另外，[olmo/config.py:1132-1135](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1132-L1135) 还有一个已弃用的布尔字段 `new_style_checkpoints`（"Deprecated. Use `sharded_checkpointer` instead."），它只在字段声明处出现、仓库内已无其他消费点，是 `sharded_checkpointer` 枚举化之前的旧开关——在旧 checkpoint 的 `config.yaml` 里可能见到它。

**（3）Trainer 侧的三个入口**。[olmo/train.py:521-531](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L521-L531) 中 `save_sharded_checkpoint` 与 `save_ephemeral_checkpoint` 都走工厂，唯一区别是 `_save_checkpoint` 里的类型标签（后者只保留最近一份，见 u4-l2）；[olmo/train.py:549-570](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L549-L570) 的 `restore_sharded_checkpoint` 先 `zero_grad(set_to_none=True)` 再恢复——注释写明原因是 "Zero-gradients to avoid gathering them"（FSDP 恢复参数时若梯度仍挂着会触发不必要的全量聚合）。

#### 4.1.4 代码实践

1. **实践目标**：不依赖任何 GPU 与分布式环境，遍历工厂函数，验证「枚举 → 实现」的映射关系，并亲眼看一次非法类型的报错路径。
2. **操作步骤**：新建 `explore_factory.py`（示例代码，放在仓库外任意目录均可），写入：

```python
from olmo.config import OptimizerConfig, OptimizerType, ShardedCheckpointerType, TrainConfig
from olmo.checkpoint import (
    LocalShardedCheckpointer,
    OlmoCoreCheckpointer,
    TorchLegacyShardedCheckpointer,
    TorchNewStyleShardedCheckpointer,
    build_sharded_checkpointer,
)

# TrainConfig 的所有字段都有默认值，可像官方测试 tests/checkpoint_test.py:40-42 一样直接构造
cfg = TrainConfig(optimizer=OptimizerConfig(name=OptimizerType.adamw, learning_rate=0.1))
print("默认分片 checkpointer =", cfg.sharded_checkpointer)

for t in ShardedCheckpointerType:
    cp = build_sharded_checkpointer(cfg, name=t)
    print(f"{t:12s} -> {type(cp).__name__}")

try:
    build_sharded_checkpointer(cfg, name="nonsense")  # type: ignore[arg-type]
except NotImplementedError as e:
    print("非法类型被拦截, NotImplementedError:", e)
```

   运行 `python explore_factory.py`。
3. **需要观察的现象**：第一行打印的默认值；四种类型各自映射到的类名；最后一行的异常信息。
4. **预期结果**：默认值应为 `torch_legacy`（对应 [olmo/config.py:1127](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1127)）；四行映射依次为 `TorchNewStyleShardedCheckpointer`、`TorchLegacyShardedCheckpointer`、`LocalShardedCheckpointer`、`OlmoCoreCheckpointer`；非法字符串触发 `NotImplementedError: nonsense`。本讲未替你运行此脚本，**待本地验证**。

#### 4.1.5 小练习与答案

**练习 1**：为什么 `build_sharded_checkpointer` 的 `name` 参数类型是 `Optional[ShardedCheckpointerType]`，而 `Trainer.restore_sharded_checkpoint`（[olmo/train.py:556](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L556)）也把它声明为 `Optional`？

**答案**：`None` 是「不指定，沿用配置默认」的语义：工厂内 `name = name or cfg.sharded_checkpointer`（[olmo/checkpoint.py:2020](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L2020)）会让 `None` 回退到保存类型。恢复入口把它透传自 `cfg.load_path_sharded_checkpointer`，该字段默认就是 `None`——即「用保存时的同款 reader 读」。

**练习 2**：训练中途想从 `local` 格式的旧检查点续训，但新检查点想继续用 `local` 存。`load_path_sharded_checkpointer` 应该设成什么？如果什么都不设会发生什么？

**答案**：设成 `local`（或保持 `None`——因为恢复的检查点目录里的 `config.yaml` 也是从旧配置拷贝来的，其 `sharded_checkpointer` 字段本身就是 `local`；但要注意 Trainer 用的 `self.cfg` 是**当前**训练配置而非检查点里的 config）。若什么都不设且当前配置是默认 `torch_legacy`，恢复时就会用 `TorchLegacyShardedCheckpointer` 去读 `local` 格式的目录，找 `rank{N}.pt` 文件会失败——这正是该字段存在的意义：**读与写各自声明格式**。

**练习 3**：`save_ephemeral_checkpoint`（[olmo/train.py:527-531](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L527-L531)）与普通分片保存用的 checkpointer 相同吗？

**答案**：相同。两者都调用 `build_sharded_checkpointer(self.cfg)`，字节格式完全一致；差别只在 Trainer 的目录管理上（ephemeral 类型在 `_save_checkpoint` 里只保留最近一份，见 [olmo/train.py:459-463](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L459-L463)）。所以 ephemeral 检查点用普通分片恢复路径即可加载。

### 4.2 TorchNewStyleShardedCheckpointer 与 dist_cp 存储

#### 4.2.1 概念说明

`TorchNewStyleShardedCheckpointer`（[olmo/checkpoint.py:892-966](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L892-L966)）是「新式」实现：把序列化完全交给 `torch.distributed.checkpoint`，自己只做两件 OLMo 特有的事——

1. **FSDP 桥接**：用 `SHARDED_STATE_DICT` 模式让 `state_dict()` / `optim_state_dict()` 产出带分片元数据的 `ShardedTensor`，交由 dist_cp 规划落盘；
2. **云存储桥接**：不用 torch 自带的 `FileSystemWriter`，而是子类化出 `RemoteFileSystemWriter`，让每个 rank 写完本地文件后**直接上传 S3**；读取侧则实现了一个能在**远端目录上按字节区间读取**的 `RemoteFileSystemReader`。

「新」带来的核心收益是 **resharding**：恢复时 world size 可以和保存时不同。dist_cp 的 `.metadata` 记录的是「张量 → 各文件的字节区间」的全局索引，与 rank 数无强绑定；LoadPlanner 会按当前进程组的分片方式重新计算每个 rank 需要哪些字节区间。代码里直接的证据是恢复 trainer state 时的回退逻辑（详见 4.2.3 第（4）点）。

#### 4.2.2 核心流程

保存流程（每个 rank 并发执行，调用链：`TorchNewStyleShardedCheckpointer.save_checkpoint` → `save_fsdp_model_and_optim_state`）：

```text
save_checkpoint(dir, dist_model, optim, trainer_state, upload_to)
 ├─ assert isinstance(dist_model, FSDP)               ← 只支持 FSDP！
 ├─ _temporary_wd(dir)                                ← u6-l1 的原子目录替换
 ├─ save_fsdp_model_and_optim_state(...)               [olmo/checkpoint.py:99-147]
 │   ├─ FSDP.state_dict_type(SHARDED_STATE_DICT, offload_to_cpu=True)
 │   ├─ state = {"model": fsdp.state_dict(), "optim": FSDP.optim_state_dict(...)}
 │   └─ dist_cp.save_state_dict(state, RemoteFileSystemWriter(model_and_optim/, upload_to=...))
 │        ├─ 各 rank 规划并写 __{rank}_*.distcp 数据文件（本地）
 │        ├─ 若 upload_to 指定：把数据文件逐个上传远端
 │        └─ 协调者写 .metadata 索引并上传
 ├─ save_state_dict(dir, "train/rank{global_rank}.pt", trainer_state)   ← 每 rank 一份
 └─ _save_config(dir)                                 ← rank0 写 config.yaml
```

产物目录布局（`step1000/`，假设 2 个 rank）：

```text
step1000/
├── config.yaml
├── train/
│   ├── rank0.pt
│   └── rank1.pt
└── model_and_optim/              ← 常量 MODEL_AND_OPTIM_FOLDER，[olmo/checkpoint.py:96]
    ├── .metadata                 ← dist_cp 全局索引（pickle 的 Metadata 对象）
    ├── __0_0.distcp              ← rank0 写的数据文件（文件名由 torch FileSystemWriter 生成）
    └── __1_0.distcp              ← rank1 写的数据文件
```

（`.distcp` 的具体命名模式由 torch 的 `FileSystemWriter` 决定，随 torch 版本可能略有差异；关键是 `.metadata` 与数据文件的对应关系由索引维护。）

#### 4.2.3 源码精读

**（1）保存函数 `save_fsdp_model_and_optim_state`**（[olmo/checkpoint.py:99-147](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L99-L147)）：

```python
with FSDP.state_dict_type(
    fsdp_model,
    state_dict_type=StateDictType.SHARDED_STATE_DICT,
    state_dict_config=ShardedStateDictConfig(offload_to_cpu=True),
    optim_state_dict_config=ShardedOptimStateDictConfig(offload_to_cpu=True),
):
    model_and_optim_state = {
        "model": fsdp_model.state_dict(),
        "optim": FSDP.optim_state_dict(fsdp_model, optim),
    }
    dist_cp.save_state_dict(
        model_and_optim_state,
        RemoteFileSystemWriter(target_dir, upload_to=...),
    )
```

[olmo/checkpoint.py:130-147](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L130-L147)。三个要点：`offload_to_cpu=True` 让分片先搬到 CPU 再序列化，避免与 GPU 计算抢显存；模型与优化器放进**同一个 state dict**（`"model"` / `"optim"` 两个键），共享一次规划写盘；函数开头还有与 `_temporary_wd` 同风格的空目录检查（[olmo/checkpoint.py:119-129](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L119-L129)，`save_overwrite` 决定是否清空）。

**（2）`RemoteFileSystemWriter`**（[olmo/checkpoint.py:334-407](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L334-L407)）：子类化 `dist_cp.FileSystemWriter`，构造时把上传线程数钉死为 1——注释解释了原因："uploading big checkpoint files with multiple threads causes boto3 to fail in weird ways"（[olmo/checkpoint.py:352-361](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L352-L361)）。核心是重写的 `write_data`（[olmo/checkpoint.py:365-399](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L365-L399)）：先调 `super().write_data()` 把字节写到本地目录，然后收集本 rank 写出的所有文件名（`write_result.storage_data.relative_path`），逐个 `upload()` 到远端。上传前还针对 `s3://`、`r2://`、`weka://` 前缀提前初始化 boto3 客户端，绕开 boto 的线程问题（[olmo/checkpoint.py:376-382](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L376-L382)）。上传失败时抛的是 `OLMoCheckpointError` 而非原始异常——注释说明有些 boto 异常**无法 pickle**，跨 rank 传播会二次失败，所以包一层可序列化的异常（[olmo/checkpoint.py:391-398](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L391-L398)）。最后 `finish`（[olmo/checkpoint.py:401-407](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L401-L407)）负责写 `.metadata` 并单独上传它。

**（3）`RemoteFileSystemReader`**（[olmo/checkpoint.py:410-499](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L410-L499)）：这不是 `FileSystemReader` 的子类，而是**直接实现** `dist_cp.StorageReader` 协议的独立类。读取逻辑是「字节区间」级的：

- `read_metadata`（[olmo/checkpoint.py:484-488](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L484-L488)）用 `resource_path` 定位 `.metadata`（本地或远端均可）并 `pickle.load`；
- `_get_bytes`（[olmo/checkpoint.py:428-432](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L428-L432)）优先读本地缓存，否则对远端路径调用 `get_bytes_range`——就是 u2-l2 讲过的那个支持 s3/gs/http 的按字节读取工具；
- `read_data`（[olmo/checkpoint.py:439-482](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L439-L482)）用线程池并发拉取每个 read item 对应的字节区间，然后 `torch.load` 反序列化、`narrow_tensor_by_index` 按目标张量所需的窗口裁剪、`copy_` 进目标张量。

也就是说：**加载 torch_new 检查点不需要把任何文件完整下载下来**，只取所需字节段。

**（4）恢复函数与 trainer state 回退**。`load_fsdp_model_and_optim_state`（[olmo/checkpoint.py:150-216](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L150-L216)）分两步：先 `dist_cp.load_state_dict({"model": fsdp_model.state_dict()}, reader)` **就地**填充模型分片（[olmo/checkpoint.py:179-189](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L179-L189)）；再调 `load_sharded_optimizer_state_dict` 重组分片优化器状态，逐张量 `.cpu()`（[olmo/checkpoint.py:196-214](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L196-L214)，注释吐槽 "PyTorch puts them on GPU even though we have `offload_to_cpu=True`"），最后交给 `load_fsdp_optim_state`（[olmo/checkpoint.py:219-243](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L219-L243)）做扁平化与 u5-l2 讲过的 `fix_optim_state_dict` 键名修复。恢复入口（[olmo/checkpoint.py:932-966](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L932-L966)）里最能体现 resharding 的细节是：

```python
try:
    trainer_state = load_state_dict(load_path, f"train/rank{get_global_rank()}.pt", ...)
except FileNotFoundError:
    # Fall back to rank 0 train state.
    # This can happen when we're restoring a checkpoint with a different world size.
    trainer_state = load_state_dict(load_path, "train/rank0.pt", ...)
```

见 [olmo/checkpoint.py:955-964](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L955-L964)。注意其内在取舍：模型/优化器分片可以重新划分（resharding），但 trainer state（含各 rank 的 RNG 状态）在新 world size 下没有一一对应关系，只能退回 rank 0 的那份。

**（5）`load_model_state`：单进程恢复**（[olmo/checkpoint.py:320-331](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L320-L331)）：

```python
def load_model_state(checkpoint_dir: PathOrStr, model: torch.nn.Module):
    state_dict = {"model": model.state_dict()}
    dist_cp.load_state_dict(
        state_dict,
        RemoteFileSystemReader(f"{str(checkpoint_dir).rstrip('/')}/{MODEL_AND_OPTIM_FOLDER}"),
        no_dist=True,
    )
    model.load_state_dict(state_dict["model"])
```

关键在 `no_dist=True`：**不初始化进程组也能加载**，且 `model` 不需要 FSDP 包装（docstring 明说，[olmo/checkpoint.py:322-324](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L322-L324)）。它就是 `OLMo.from_checkpoint` 加载 torch_new 分片检查点的路径（[olmo/model.py:1773-1783](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1773-L1783)）。一个普通 Python 进程（比如做评估的脚本）凭这一个函数就能消费分片检查点，这是 torch_new 格式最实用的一点。

#### 4.2.4 代码实践

1. **实践目标**：亲手解析一份 torch_new 分片检查点的 `.metadata` 索引，弄清「张量 → 文件 + 字节区间」的映射长什么样；再用 `load_model_state` 在**单进程**里恢复模型。
2. **操作步骤**：
   - 前置：需要一份 torch_new 格式的分片检查点。最快获得方式是先完成本讲综合实践（第 5 节，GPU 路线）；若你手头已有（例如历史下载的 AI2 检查点目录中含 `model_and_optim/.metadata`），可直接用。
   - 写 `inspect_distcp.py`（示例代码）：

```python
import pickle
from pathlib import Path

ckpt = Path("step1000/model_and_optim")          # 换成你的实际路径
with (ckpt / ".metadata").open("rb") as f:
    metadata = pickle.load(f)

print("state_dict 里的键:", list(metadata.state_dict_metadata.keys())[:5], "...")
print("storage_data 条数:", len(metadata.storage_data))
for idx, info in list(metadata.storage_data.items())[:3]:
    print(idx, "->", info.relative_path, "offset:", info.offset, "length:", info.length)
```

   - 然后用与该检查点 `config.yaml` 匹配的模型配置构建一个裸 `OLMo` 模型（参照 u3-l1），调用：

```python
from olmo.checkpoint import load_model_state
load_model_state("step1000", model)   # 单进程, 无需 torchrun / dist.init_process_group
```

3. **需要观察的现象**：`.metadata` 中每个键对应一个张量条目；`storage_data` 记录了「相对文件名 + 字节偏移 + 字节长度」三元组；`load_model_state` 不需要任何分布式初始化即可完成加载。
4. **预期结果**：能打印出张量名清单与字节区间记录；`load_model_state` 正常返回且模型参数非随机值。**待本地验证**（具体打印格式随 torch 版本的 `Metadata` 结构可能略有差异；若某字段名报 `AttributeError`，可先 `print(type(metadata))`、`print(dir(metadata))` 探查）。

#### 4.2.5 小练习与答案

**练习 1**：`RemoteFileSystemReader._get_bytes` 为什么先查 `self.cache`、查不到才去远端？这个 cache 从哪来？

**答案**：训练中断续训时，`local_cache` 通常就是本地 `save_folder`（u4-l1 的 `try_load_latest_save` 流程会先找本地最新检查点）。同一个张量的字节若本地已有一模一样的副本，就没必要再走网络。cache 的值由 `restore_checkpoint(..., local_cache=...)` 参数传入，一路透传到 Reader 构造（[olmo/checkpoint.py:416-427](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L416-L427)）。

**练习 2**：为什么 writer 上传文件成功后还要单独在 `finish` 里上传 `.metadata`？如果 `.metadata` 上传失败会怎样？

**答案**：`.metadata` 是整份检查点的全局索引，必须**最后**写。索引在而数据缺，会加载失败；数据在而索引缺，整份检查点同样不可用——所以真正的顺序保证来自 u6-l1 讲过的 `_temporary_wd` 原子目录替换与远端上传的 `upload(save_overwrite=...)`：远端目录只有全部文件上传完毕后才被认为有效。类似思路在 `LocalShardedCheckpointer.save_checkpoint` 里也有体现——config 最后写（见 4.4.3）。

**练习 3**：`load_model_state` 与 `load_fsdp_model_and_optim_state` 都是「`dist_cp.load_state_dict` 就地填充」，两者填充的目标有何不同？

**答案**：前者填充的是**裸模型的普通 state_dict**（`no_dist=True`，单进程，只加载模型权重，不碰优化器）；后者填充的是 **FSDP 包装模型的 SHARDED_STATE_DICT**（需要分布式环境与所有 rank 参与，模型和优化器都恢复）。同一个 `.metadata` 索引，因为 dist_cp 的 planner 不同，可以服务两种完全不同的读取方式。

### 4.3 TorchLegacyShardedCheckpointer：旧式 torch.save 与 ShardedTensor

#### 4.3.1 概念说明

`TorchLegacyShardedCheckpointer`（[olmo/checkpoint.py:969-1453](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L969-L1453)）是 dist_cp 出现之前的做法，docstring 一句话定性："just uses `torch.save()` with extra logic for handling FSDP model and optim state. **The world size must be kept consistent when using this checkpointer.**"（[olmo/checkpoint.py:969-975](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L969-L975)）。

它的产物极简：每个 rank 一个 `rank{N}.pt`，里面 pickle 了三样东西——`model`（值为 `ShardedTensor` 的 state dict）、`optim`（分片优化器状态）、以及 trainer state 的所有键值（直接 `**trainer_state` 展平进同一个文件）。pickle `ShardedTensor` 意味着磁盘格式与「rank r 持有第 r 片」的布局**锁死**——这是它不能 resharding 的根本原因。

既然「新」的 dist_cp 全面更优，为什么还留着 legacy？两个理由：一是**历史检查点兼容**（大量 2023 年前的 OLMo 检查点是这个格式，`sharded_checkpointer` 的默认值至今仍是它）；二是它有一套针对**超大 world size** 优化的 unshard 实现（4.3.3 第（3）点）。

#### 4.3.2 核心流程

保存与恢复（每个 rank 各自读写自己的文件，天然并行、无协调者）：

```text
save_checkpoint(dir, ...)                          [olmo/checkpoint.py:981-1014]
 ├─ assert isinstance(dist_model, FSDP)
 ├─ _temporary_wd(dir)
 ├─ FSDP.state_dict_type(SHARDED_STATE_DICT, offload_to_cpu=True)
 ├─ state_dict = {"model": ..., "optim": ..., **trainer_state}
 └─ save_state_dict(dir, f"rank{get_global_rank()}.pt", state_dict)

restore_checkpoint(load_path, ...)                 [olmo/checkpoint.py:1016-1049]
 ├─ state_dict = load_state_dict(f"rank{get_global_rank()}.pt")
 ├─ dist_model.load_state_dict(state_dict["model"])
 ├─ load_fsdp_optim_state(dist_model, optim, state_dict["optim"])
 └─ return state_dict   ← 剩下的就是 trainer state
```

产物布局：

```text
step1000/
├── config.yaml
├── rank0.pt          ← model + optim + trainer state 混装
└── rank1.pt
```

#### 4.3.3 源码精读

**（1）保存**（[olmo/checkpoint.py:981-1014](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L981-L1014)）：与 torch_new 的关键差异是**没有规划阶段**——`dist_model.state_dict()` 产出的 `ShardedTensor` 直接被 `torch.save` pickle。`ShardedTensor` 自带 shards metadata（哪一片在哪个 offset），这就是它能被后续 unshard 的全部信息。

**（2）unshard 的第一道坎：monkeypatch**。要在**没有分布式环境**的单进程里 unpickle 一个 `ShardedTensor`，得先骗过 pickle。`_patch_sharded_tensor_load`（[olmo/checkpoint.py:1226-1258](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1226-L1258)）临时替换 `torch._tensor._rebuild_from_type_v2`，遇到 `ShardedTensor` 时直接把 pickle 里的 `_local_shards`、`_metadata` 等状态**手工塞回对象**而绕开其正常构造函数（正常构造要求初始化进程组）。代码注释毫不掩饰："This is in the top 5 of my worst hacks."——读源码时可以会心一笑，更要意识到：**跨版本 unpickle 内部对象本身就是脆弱操作**，这类 hack 是 legacy 格式维护成本的缩影。

**（3）两种 unshard 实现**。`unshard_checkpoint`（[olmo/checkpoint.py:1051-1068](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1051-L1068)）先 pop 出 `model` / `optim`，剩下的就是 trainer state。合并算法由 `use_shared_mem_impl` 开关二选一（`_unshard`，[olmo/checkpoint.py:1329-1361](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1329-L1361)）：

- **线程实现**（默认）：`ThreadPoolExecutor` 把所有 `rank{N}.pt` 并行 `torch.load` 进内存，再递归遍历对象树（`_unshard_object`，[olmo/checkpoint.py:1363-1379](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1363-L1379)），遇到 `ShardedTensor` 就调 `_gather`（[olmo/checkpoint.py:1381-1443](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1381-L1443)）按各片的 `shard_offsets` 逐维 `narrow` + `copy_` 拼出完整张量。缺点在 [olmo/checkpoint.py:1358](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1358) 的注释里："At this point in time we need 2x memory"——所有分片同时驻留内存。
- **共享内存实现**（`--use-legacy-shared-mem-impl`，[olmo/checkpoint.py:1260-1327](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1260-L1327)）：docstring 交代了动机——线程实现在 world size 达到 1024 时"extremely slow (e.g. 6+ hours)"，共享内存版改成**每个分片一个独立子进程**加载并拷进 shared memory，主进程只加载一个分片作骨架再从共享内存拼装，"e.g. 30 minutes"。代价是高 RAM 与共享内存需求且不够可靠。注意 [olmo/checkpoint.py:1290-1294](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1290-L1294) 还会打印一条 RAM 估算日志：`min_ram_required_estimate_gb = shard_size_gb * world_size`——1024 个 6GB 分片意味着单机至少 6TB RAM，这就是为什么该路径只适合集群上的专职 unshard 作业。

**（4）`scripts/unshard.py` 的接线**（[scripts/unshard.py:29-40](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/unshard.py#L29-L40)）：加载检查点里的 `config.yaml` → `sharded_checkpoint_type = sharded_checkpoint_type or config.sharded_checkpointer` → `build_sharded_checkpointer(config, name=..., use_shared_mem_impl=...)` → `unshard_checkpoint(input_dir, ...)`，最后把合并结果写成 `model.pt` / `optim.pt` / `train.pt`（u6-l4 的主角）。命令行的 `--use-legacy-shared-mem-impl` 开关（[scripts/unshard.py:97-104](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/unshard.py#L97-L104)）就是一路传给 `TorchLegacyShardedCheckpointer` 的那个构造参数。

#### 4.3.4 代码实践（源码阅读型）

1. **实践目标**：不运行任何代码，沿调用链完成三笔「预算推演」，检验对 legacy 格式的理解。
2. **操作步骤**：
   - 读 `_run...` 不需要——读 [olmo/checkpoint.py:1329-1361](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1329-L1361)（`_unshard`），画出从 `unshard_checkpoint` 到 `_gather` 的完整调用链（标注每一步是线程、进程还是主进程执行）。
   - 假设 world size = 256、每个 `rank{N}.pt` 为 4 GB、合并目标模型为 256 GB：分别推演两种 unshard 实现各自的内存峰值。
   - 读 [olmo/checkpoint.py:1016-1049](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1016-L1049)，回答：用 world size = 4 的进程组去恢复 world size = 2 时存的检查点，会死在哪一行？
3. **需要观察的现象**：无（纯阅读）；建议把三个答案写在笔记里，与下面的参考答案核对。
4. **预期结果**（参考答案）：
   - 调用链：`unshard_checkpoint` → `_unshard`（分支）→ 线程路径 `_patch_sharded_tensor_load` + `ThreadPoolExecutor(torch.load)` → `_unshard_object` 递归 → `_gather`；共享内存路径 → `ProcessPoolExecutor` 逐分片子进程 `_copy_sharded_data_to_shared_mem` → 主进程 `_unshard_using_sharded_mem`。
   - 线程实现峰值 ≈ 全部分片驻留（256×4 GB = 1 TB）+ 正在拼装的完整张量，即文档说的 2x memory；共享内存实现峰值取决于共享内存上限与主进程骨架，子进程各自只需单分片 + 对应共享内存段。
   - world size 不匹配时死在 `load_state_dict(load_path, f"rank{get_global_rank()}.pt")`：rank 2/3 会去读不存在的 `rank2.pt` / `rank3.pt`，抛 `FileNotFoundError`。

#### 4.3.5 小练习与答案

**练习 1**：为什么 legacy 格式敢把 trainer state 直接 `**trainer_state` 展平混进 `rank{N}.pt`，而 torch_new 要单独放 `train/rank{N}.pt`？

**答案**：legacy 的每个 rank 文件本来就是「该 rank 的全部状态」的自然容器，展平只是顺手；torch_new 的 `model_and_optim/` 目录属于 dist_cp，内容必须交给 planner 规划，塞不进非张量的 trainer state，所以各放各的目录、各自序列化。恢复时 legacy 从 `state_dict` 里 pop 掉 `model`/`optim` 后剩下的就是 trainer state（[olmo/checkpoint.py:1049](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1049)）。

**练习 2**：`_patch_sharded_tensor_load` 里那行 `if isinstance(ret, ShardedTensor)` 判断是在绕过什么？

**答案**：绕过 `ShardedTensor` 的正常重建路径。pickle 一个 `ShardedTensor` 实际保存的是「重建函数 + 参数 + 状态」三元组，正常重建会要求分布式进程组存在；monkeypatch 检测到正在重建的对象是 `ShardedTensor` 时，直接从 pickle 状态里恢复 `_local_shards` 等字段并短路返回，让单进程无 PG 也能得到「哑」的 ShardedTensor（只当元数据容器用）。

**练习 3**：综合 4.2 与 4.3：两种格式在同一台机器上加载同一个 1GB 的张量（只读它），各需要下载多少字节？

**答案**：torch_new 只下载该张量对应的字节区间（`RemoteFileSystemReader._get_bytes` 按 offset/length 精确取）；legacy 必须把整个 `rank{N}.pt` 文件下载完才能 unpickle（`torch.load` 需要完整文件流）。这也是「规划—执行」模型对「整体 pickle」在 IO 效率上的直观优势。

### 4.4 LocalShardedCheckpointer：直接落盘 flat param

#### 4.4.1 概念说明

`LocalShardedCheckpointer`（[olmo/checkpoint.py:1474-1906](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1474-L1906)）走第三条路：**连 FSDP 的 state_dict 协议都不用**，直接伸手进 FSDP 内部，把每个 rank 的 `FlatParameter` 分片数据（`flat_param.data`）连同它的「拼接元数据」（哪些参数、各在 flat param 的哪一段）一起 `torch.save`。docstring 给出它的两个个性（[olmo/checkpoint.py:1476-1482](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1476-L1482)）：world size 仍然必须一致，**但可以在单个 Python 进程里、不做分布式初始化就重建出完整模型/优化器 state dict**——因为元数据（`_fqns`、`_shard_param_infos` 等）完整记录了每片在全参数中的位置。

它还保存 `optim` 为**原生 `optim.state_dict()`**（不经过 FSDP 的 Sharded 优化器转换，[olmo/checkpoint.py:1608-1616](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1608-L1616)），恢复时也直接 `optim.load_state_dict`（[olmo/checkpoint.py:1662-1680](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1662-L1680)）——比 torch_new 少了 `load_sharded_optimizer_state_dict` / `optim_state_dict_to_load` 的整套转换。

代价是**深度依赖 FSDP 私有内部结构**（`FlatParamHandle`），见 4.4.3 第（1）点的版本断崖。

#### 4.4.2 核心流程

```text
save_checkpoint(dir, ...)                          [olmo/checkpoint.py:1581-1634]
 ├─ _get_flat_param_state_to_save(dist_model)      ← 遍历 FSDP 模块和 handles，收 flat_param.data + 元数据
 ├─ save_state_dict(dir, "model/rank{N}.pt", ...)
 ├─ save_state_dict(dir, "optim/rank{N}.pt", optim.state_dict())
 ├─ save_state_dict(dir, "train/rank{N}.pt", trainer_state)
 ├─ _save_metadata(dir)                            ← metadata.yaml（world_size）
 └─ _save_config(dir)                              ← 最后写 config（远端目录的"完整性"标志）

unshard_checkpoint(load_path, ...)                 [olmo/checkpoint.py:1743-1865]
 ├─ 读 metadata.yaml 校验
 ├─ 按 rank 逐个 torch.load("model/rank{N}.pt")
 ├─ 对每个参数：先建全形状的空张量并填 NaN，再把各 rank 的分片 copy 进对应区间
 ├─ 校验无 NaN（证明每个参数都被完整填充）
 └─ 同法重组优化器状态（用分片元数据把 exp_avg/exp_avg_sq 拼回全参数形状）
```

产物布局：

```text
step1000/
├── config.yaml          ← 最后写：远端目录"有效"的标志
├── metadata.yaml        ← world_size 等（_LocalShardedCheckpointerMetadata）
├── model/rank0.pt       ← flat param 分片 + 拼接元数据
├── model/rank1.pt
├── optim/rank0.pt       ← 原生优化器分片状态
├── optim/rank1.pt
├── train/rank0.pt
└── train/rank1.pt
```

#### 4.4.3 源码精读

**（1）版本断崖：`_fsdp_handles`**（[olmo/checkpoint.py:1515-1526](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1515-L1526)）：

```python
if version.parse(torch.__version__) < version.parse("2.1.0"):
    return fsdp_model._handles
elif version.parse(torch.__version__) < version.parse("2.3.0"):
    ... return [fsdp_model._handle] ...
else:
    # Need to verify FSDP internals with newer versions.
    raise NotImplementedError
```

这个实现直接读取 FSDP 的私有属性（`_handles` / `_handle`），torch 2.1 改了属性名、2.3 之后干脆放弃适配。**结论：在 torch >= 2.3 的环境里，`LocalShardedCheckpointer` 的 save/restore 会抛 `NotImplementedError`**（`pyproject.toml` 只约束 `torch>=2.1`，没有上界），只有 `unshard_checkpoint`（纯读旧文件）仍可用。这是「依赖私有 API」这一设计取舍的真实账单，也解释了官方测试 `tests/checkpoint_test.py` 为什么标注了 `@pytest.mark.gpu` 且固定按当时 torch 版本验证。

**（2）保存什么元数据**。`_FLAT_PARAM_METADATA_TO_SAVE`（[olmo/checkpoint.py:1485-1494](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1485-L1494)）列出 8 个 `FlatParameter` 私有属性：`_fqns`（参数全名）、`_shard_param_offsets`、`_shard_indices`、`_numels`、`_numels_with_padding`、`_shapes`、`_shard_numel_padded`、`_shard_param_infos`。`_get_flat_param_state_to_save`（[olmo/checkpoint.py:1528-1545](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1528-L1545)）把它们和 `flat_param.data` 一起收集；恢复时 `_load_flat_param_state`（[olmo/checkpoint.py:1547-1563](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1547-L1563)）先**逐项断言元数据一致**（确认分片方式没变）再 `flat_param.copy_(...)`。

**（3）恢复的守门逻辑**。`restore_checkpoint`（[olmo/checkpoint.py:1636-1687](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1636-L1687)）开头先读 `metadata.yaml` 并断言 `metadata.world_size == get_world_size()`（[olmo/checkpoint.py:1646-1647](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1646-L1647)）——world size 不符当场失败。`metadata.yaml` 的内容由一个两行的 dataclass `_LocalShardedCheckpointerMetadata` 定义，`world_size` 的默认值工厂是 `get_world_size()`（[olmo/checkpoint.py:1456-1458](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1456-L1458)，单机时 `get_world_size()` 返回 1，见 [olmo/torch_util.py:35-39](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py#L35-L39)）。另一个细节：恢复优化器时会删掉每参数的 `grad_norm_exp_avg`（u4-l4 讲过的自适应梯度裁剪 EMA），因为 FSDP 分片会让某些「本应为空」的参数带上这一项、造成状态错位，干脆整体重置（[olmo/checkpoint.py:1667-1679](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1667-L1679)，注释里自己标注了 HACK/TODO）。

**（4）单进程 unshard 的实现**。`_iter_flat_param_shards`（[olmo/checkpoint.py:1689-1741](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1689-L1741)）是元数据的「翻译器」：torch <= 2.0.1 的文件用 `_shard_indices` + `_shard_param_offsets` 解码，torch >= 2.1 的用 `_shard_param_infos`（`in_shard` / `offset_in_shard` / `intra_param_start_idx`），产出 `(参数全名, _FlatParamShard)` 流。`_FlatParamShard.copy_into`（[olmo/checkpoint.py:1461-1471](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1461-L1471)）把分片拷进完整张量的对应扁平区间。`unshard_checkpoint`（[olmo/checkpoint.py:1743-1865](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1743-L1865)）逐 rank 加载、逐参数物化，**新参数先整块填 NaN，最后统一扫描**——有 NaN 说明某个区间没被任何分片覆盖，即拼图缺块，直接抛错（[olmo/checkpoint.py:1788-1791](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1788-L1791)）。这与 u6-l1 FullCheckpointer 恢复时「先填 NaN 再校验」的手法如出一辙，是 OLMo 检查点代码里反复出现的**完整性哨兵**模式。

**（5）config 最后写**。保存顺序的注释点明动机："We do this last b/c the presence of a config in a remote checkpoint 'directory' indicates that the folder is valid, as a opposed to a partially uploaded checkpoint directory that failed before completing."（[olmo/checkpoint.py:1630-1634](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1630-L1634)）。远端目录把 `config.yaml` 当作「上传完毕」的封印。

#### 4.4.4 代码实践（源码阅读型 + 版本自查）

1. **实践目标**：判定你当前环境里 `LocalShardedCheckpointer` 还能不能存/恢复，并从源码读出旧格式文件的双版本解码规则。
2. **操作步骤**：
   - 运行 `python -c "import torch; print(torch.__version__)"` 记下你的 torch 版本；
   - 对照 [olmo/checkpoint.py:1515-1526](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1515-L1526) 的三个分支，预测你环境下的行为；
   - 阅读 [olmo/checkpoint.py:1699-1741](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1699-L1741)，填写下表：torch <= 2.0.1 与 torch >= 2.1 各用哪些字段定位「一个参数在某 rank 分片内的区间」。
3. **需要观察的现象**：无运行输出；产出你自己的预测表与双版本字段对照表。
4. **预期结果**（参考答案）：

| 问题 | torch <= 2.0.1 保存的文件 | torch >= 2.1 保存的文件 |
| --- | --- | --- |
| 判断分支 | 检查 `handle` 字典里是否有 `flat_param._shard_indices` | 走 `else` 分支 |
| 参数从哪开始 | `_shard_indices[0]` 作为 `_fqns` 列表的起始下标 | 遍历全部 `_fqns`，用 `shard_param_info.in_shard` 过滤 |
| 区间怎么算 | `_shard_param_offsets` 的 (offset_start, offset_end) | `shard_param_info` 的 `offset_in_shard` + `numel_in_shard`（数据）、`intra_param_start_idx/end_idx`（全参数内区间） |

   版本预测：torch >= 2.3 → `NotImplementedError`；2.1 <= torch < 2.3 → 可用但只认 `_handle` 属性；< 2.1 → `_handles`。**待本地验证**（如果你想实测，可在 GPU 环境按 `tests/checkpoint_test.py` 的方式触发）。

#### 4.4.5 小练习与答案

**练习 1**：`LocalShardedCheckpointer` 与 `TorchLegacyShardedCheckpointer` 都要求 world size 一致，但「检查」的时机和方式不同。分别是什么？

**答案**：legacy 只在 docstring 里警告，没有运行时校验——world size 不符时会在读 `rank{N}.pt` 时以 `FileNotFoundError` 暴露；local 把 `world_size` 显式存进 `metadata.yaml`，恢复第一步就断言相等（[olmo/checkpoint.py:1646-1647](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1646-L1647)），报错更早、信息更准。

**练习 2**：unshard 时为什么敢用「填 NaN 再扫描」来验证完整性？有没有它查不出来的错误？

**答案**：每个参数的全形状张量先 `fill_(torch.nan)`（[olmo/checkpoint.py:1781](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1781)），每个分片按元数据 `copy_into` 各自的区间；若所有区间都被正确覆盖，NaN 必然清零。它查不出「数据本身错了但覆盖完整」的问题（比如某分片存的是别的 step 的权重）——这类错误要靠 `torch.testing.assert_close` 对拍（综合实践里做）或 num_tokens 等进度交叉校验。

**练习 3**：如果把 `_FLAT_PARAM_METADATA_TO_SAVE` 里的 `_shapes` 漏存了，unshard 会坏在哪个环节？

**答案**：坏在物化第一步——`unshard_checkpoint` 需要用 `flat_param_shard.full_shape`（来自 `_shapes`）`torch.empty(...)` 建目标张量（[olmo/checkpoint.py:1776-1777](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1776-L1777)），没有形状就无从建块；而 `_iter_flat_param_shards` 的 zip 序列也会因缺 `_shapes` 直接 KeyError。这正是「元数据与数据同等重要」的具体注脚。

### 4.5 OlmoCoreCheckpointer：委托给 olmo-core

#### 4.5.1 概念说明

第四种实现 `OlmoCoreCheckpointer`（[olmo/checkpoint.py:1909-2014](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1909-L2014)）自己**不实现任何序列化逻辑**，把模型与优化器的存取全部委托给独立库 `ai2-olmo-core`（本仓库的硬依赖，[pyproject.toml:15-28](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/pyproject.toml#L15-L28) 要求 `ai2-olmo-core>=1.8.0`）。这是 u1-l1 说的「32B 训练迁移到 OLMo-core 仓库」在检查点层面的落点：**格式跟着训练主力代码走**，本仓库只保留一个薄薄的适配器，让 `scripts/train.py` 的装配线无需感知迁移。

它仍然遵守 OLMo 的 `Checkpointer` 契约：模型/优化器交给 olmo-core，trainer state 依旧由本仓库用 `train/rank{N}.pt` 自存（[olmo/checkpoint.py:1953-1960](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1953-L1960)），`unshard_checkpoint` 也委托 olmo-core 的 `unshard_model_state` / `unshard_optim_state`（[olmo/checkpoint.py:1993-2014](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1993-L2014)）。

#### 4.5.2 核心流程

```text
save_checkpoint(dir, ...)                          [olmo/checkpoint.py:1910-1962]
 ├─ _temporary_wd(dir)
 ├─ fs_local_rank==0 建目录 model/ optim/ train/ + 三次 wait_for（NFS 可见性）
 ├─ save_model_and_optim_state(checkpoint_dir, dist_model, optim, ...)   ← olmo_core
 ├─ 逐个上传 local_files_created 到 upload_to
 ├─ save_state_dict(dir, "train/rank{N}.pt", trainer_state)
 └─ _save_config(dir)

restore_checkpoint(load_path, ...)                 [olmo/checkpoint.py:1964-1991]
 ├─ load_model_and_optim_state(load_path, dist_model, optim or None)     ← olmo_core
 └─ 读 train/rank{N}.pt（回退 rank0，兼容跨 world size）
```

#### 4.5.3 源码精读

**（1）延迟导入**。三个方法体内才 `from olmo_core.distributed.checkpoint import ...`（[olmo/checkpoint.py:1919-1921](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1919-L1921)、[olmo/checkpoint.py:1973-1975](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1973-L1975)、[olmo/checkpoint.py:2002-2005](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L2002-L2005)），而不是模块顶部——保证只在使用这种 checkpointer 时才真正加载 olmo-core 的检查点子模块。

**（2）NFS 三连等**。建完 `model/`、`optim/`、`train/` 三个子目录后各跟一次 `wait_for(lambda: (checkpoint_dir / "model").exists(), ...)`（[olmo/checkpoint.py:1923-1941](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1923-L1941)）——u6-l1 讲过的共享文件系统可见性延迟问题，这里又一次出现，而且因为后面 olmo-core 的写入不再经过 `_temporary_wd` 的 yield 逻辑，必须自己显式等。

**（3）上传清单由被委托方返回**。`save_model_and_optim_state(...)` 返回 `local_files_created`，本仓库再逐个 `upload()`（[olmo/checkpoint.py:1943-1951](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1943-L1951)）——适配器模式的好处：字节格式归 olmo-core，远端同步仍归本仓库的 `upload` 工具链。

**（4）`OLMo.from_checkpoint` 的分派**（[olmo/model.py:1763-1783](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1763-L1783)）：分片检查点先读 `config.yaml` 里的 `TrainConfig`，按 `sharded_checkpointer` 字段二分：`olmo_core` → 走 olmo-core 的 `load_model_and_optim_state`；**否则一律按 torch_new 处理**，走 `load_model_state`。注意 else 分支上面的注释（"train_config.sharded_checkpointer == ShardedCheckpointerType.torch_new"）——这隐含一个重要事实：**legacy 与 local 格式的分片检查点无法被 `from_checkpoint` 直接加载**，必须先用 `scripts/unshard.py` 合并成非分片目录。

#### 4.5.4 代码实践

1. **实践目标**：确认当前环境的 olmo-core 可用性，并盘点官方配置对 `olmo_core` 的真实采用情况。
2. **操作步骤**：

```bash
# (a) 硬依赖可用性自检（ai2-olmo-core 是本仓库的必装依赖，CPU 即可）
python -c "from olmo_core.distributed.checkpoint import save_model_and_optim_state; print('olmo-core ok')"

# (b) 盘点官方配置
grep -rn "sharded_checkpointer" configs/ | sort | uniq -c | sort -rn | head
```

3. **需要观察的现象**：(a) 无异常即说明 `OlmoCoreCheckpointer` 的委托链可导入；(b) 观察官方配置中各类型出现的分布。
4. **预期结果**：(a) 打印 `olmo-core ok`（若报 `ModuleNotFoundError`，说明安装残缺，重装 `pip install -e .[all]`）；(b) 官方配置（`official-*`、`peteish*`、`annealing` 等）**全部**使用 `sharded_checkpointer: olmo_core`，没有任何一份用 `local`，示例见 [configs/official-1124/OLMo2-7B-stage1.yaml:73](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-1124/OLMo2-7B-stage1.yaml#L73)。**待本地验证**。

#### 4.5.5 小练习与答案

**练习 1**：`OlmoCoreCheckpointer` 的 `save_checkpoint` 里，`_temporary_wd` 之后为什么还要自己 `mkdir` + `wait_for`，而 torch_new 不用？

**答案**：`_temporary_wd` 只负责「临时目录创建与最终原子替换」这一层；`model/`、`optim/`、`train/` 三个**子目录**是 olmo-core 写入所要求的布局，由本适配器在把控制权交给 olmo-core 前手工建好；由于各 rank 上的 olmo-core 写入会立即使用这些目录，NFS 可见性必须先用 `wait_for` 确认。torch_new 的子目录（`model_and_optim/`）由模块级函数 `save_fsdp_model_and_optim_state` 自己建（[olmo/checkpoint.py:127-129](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L127-L129)），并自带 barrier 同步。

**练习 2**：从 `OLMo.from_checkpoint` 的分派逻辑（[olmo/model.py:1763-1783](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1763-L1783)）看，拿到一份 `local` 格式的分片检查点后想直接推理，正确操作是什么？

**答案**：先 `python scripts/unshard.py <ckpt_dir> <out_dir> --type local` 合并出 `model.pt`（u6-l4 详细展开），得到 `-unsharded` 风格的完整目录后，`from_checkpoint` 才能走非分片分支直接加载；`--type` 显式指定 local 是因为检查点目录里的 config.yaml 通常已经写明，但显式传参更稳。

## 5. 综合实践

把本讲四个模块串起来，完成规格里的核心任务：**用工厂构建两种以上分片 checkpointer 各保存一次，对比产物文件清单，再各自恢复并验证参数一致**。以下提供 GPU 完整路线与纯 CPU 替代路线。本讲没有替你运行过这些命令，所有运行结论均**待本地验证**。

### 5.1 GPU 路线（推荐，≥2 张卡）

以 [tests/checkpoint_test.py:28-115](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/checkpoint_test.py#L28-L115) 的官方测试为骨架（它示范了进程组初始化、`FSDP(torch.nn.Linear(4,4).cuda(rank), use_orig_params=True)`、`build_optimizer`、一步 forward/backward/step 让优化器状态非空、`FSDP.summon_full_params` 对拍）。新建 `compare_checkpointers.py`（示例代码）：

```python
import os
from pathlib import Path

import torch
import torch.distributed as dist
import torch.multiprocessing as mp
from torch.distributed.fsdp import FullyShardedDataParallel as FSDP

from olmo.checkpoint import (
    TorchNewStyleShardedCheckpointer,
    TorchLegacyShardedCheckpointer,
    load_model_state,
)
from olmo.config import OptimizerConfig, OptimizerType, TrainConfig
from olmo.optim import build_optimizer


def init_model_and_optim(cfg):
    model = FSDP(torch.nn.Linear(4, 4).cuda(dist.get_rank()), use_orig_params=True)
    optim = build_optimizer(cfg, model)
    model(torch.rand(4, 4).cuda(dist.get_rank())).sum().backward()
    optim.step()
    return model, optim


def list_tree(root: Path):
    for p in sorted(root.rglob("*")):
        print("   ", p.relative_to(root), "(dir)" if p.is_dir() else f"({p.stat().st_size} B)")


def worker(rank, world_size, tmp_path):
    os.environ.update(MASTER_ADDR="localhost", MASTER_PORT="12355", RANK=str(rank), LOCAL_RANK=str(rank))
    dist.init_process_group("cpu:gloo,cuda:nccl", rank=rank, world_size=world_size)
    torch.cuda.set_device(rank)

    cfg = TrainConfig(optimizer=OptimizerConfig(name=OptimizerType.adamw, learning_rate=0.1))
    model1, optim1 = init_model_and_optim(cfg)

    # ---- ① torch_new ----
    dir_new = tmp_path / "step1000-newstyle"
    TorchNewStyleShardedCheckpointer(cfg).save_checkpoint(dir_new, model1, optim1, {})
    if rank == 0:
        print("== torch_new 产物 =="); list_tree(dir_new)

    # ---- ② torch_legacy ----
    dir_legacy = tmp_path / "step1000-legacy"
    TorchLegacyShardedCheckpointer(cfg).save_checkpoint(dir_legacy, model1, optim1, {})
    if rank == 0:
        print("== torch_legacy 产物 =="); list_tree(dir_legacy)

    # ---- ③ 各自恢复到新模型并对拍 ----
    model2, optim2 = init_model_and_optim(cfg)
    TorchNewStyleShardedCheckpointer(cfg).restore_checkpoint(dir_new, model2, optim2)
    model3, optim3 = init_model_and_optim(cfg)
    TorchLegacyShardedCheckpointer(cfg).restore_checkpoint(dir_legacy, model3, optim3)
    with FSDP.summon_full_params(model1), FSDP.summon_full_params(model2), FSDP.summon_full_params(model3):
        torch.testing.assert_close(model2.weight, model1.weight)
        torch.testing.assert_close(model3.weight, model1.weight)
        torch.testing.assert_close(model2.bias, model1.bias)
        torch.testing.assert_close(model3.bias, model1.bias)
    if rank == 0:
        print("两种 checkpointer 均恢复一致 ✔")

    # ---- ④ torch_new 独有：单进程 load_model_state ----
    dist.destroy_process_group()
    if rank == 0:
        plain = torch.nn.Linear(4, 4)          # 裸模型, 不需要 FSDP / dist
        load_model_state(dir_new, plain)        # no_dist=True, 见 4.2.3(5)
        with FSDP.summon_full_params(model1):
            pass
        torch.testing.assert_close(plain.weight, model1.weight.cpu())
        torch.testing.assert_close(plain.bias, model1.bias.cpu())
        print("load_model_state 单进程恢复一致 ✔")


if __name__ == "__main__":
    world_size = torch.cuda.device_count()
    assert world_size >= 2, "需要至少 2 张 GPU"
    mp.spawn(worker, args=(world_size, Path("/tmp/ckpt-cmp")), nprocs=world_size, join=True)
```

**预期观察与结果**（待本地验证）：

1. `torch_new` 目录：`config.yaml`、`train/rank{0,1}.pt`、`model_and_optim/` 下一个 `.metadata` 加每个 rank 一个 `.distcp` 数据文件（文件名遵循 torch `FileSystemWriter` 的命名）；
2. `torch_legacy` 目录：`config.yaml`、`rank0.pt`、`rank1.pt`，仅此而已——模型、优化器、trainer state 全部混在两个文件里；
3. 两次 `assert_close` 全部通过：分片保存再恢复不改变参数值；
4. 第 ④ 步证明 torch_new 的独门能力：销毁进程组后，单进程裸模型仍能从分片检查点恢复权重。

想再对比 `local` 类型：在 torch < 2.3 的环境里把 ① 段替换为 `LocalShardedCheckpointer(cfg).save_checkpoint(...)`，恢复走 `restore_checkpoint`、合并走 `checkpointer.unshard_checkpoint(dir, load_optimizer_state=False)`（官方测试 [tests/checkpoint_test.py:70-72](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/checkpoint_test.py#L70-L72) 正是这么用的）；torch >= 2.3 会命中 `_fsdp_handles` 的 `NotImplementedError`（4.4.3 第（1）点），这本身就是一次有价值的观察。合并出的 state dict 还可以与 `FullCheckpointer` 的 `model.pt` 对拍——官方测试 [tests/checkpoint_test.py:61-112](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/checkpoint_test.py#L61-L112) 已写好现成断言可抄。

### 5.2 纯 CPU 替代路线（无 GPU 时）

1. **完成 4.1.4 的工厂实践**，确认四种实现的映射与默认值。
2. **做一张「格式速查卡」**：不看本讲，凭源码分别写出 torch_new / torch_legacy / local 三种格式在 `step1000/` 下的产物文件清单，并与 4.1.1 的表格核对。判断依据只有一个：「`rank{N}.pt` 出现在哪一层、`.metadata` 有没有」。
3. **逆向一次 `scripts/unshard.py`**（[scripts/unshard.py:29-40](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/unshard.py#L29-L40)）：它不指定 `--type` 时靠什么知道用哪种 checkpointer？（答案：检查点目录里的 `config.yaml` → `config.sharded_checkpointer`。）这一步是 u6-l4 的热身。

## 6. 本讲小结

- 分片保存把单进程内存压力从 \(12P\) 降到 \(12P/W\)，四种实现的一切差异都在「如何描述与重组拼图」：`torch_new` 用 dist_cp 的 `.metadata` 字节索引，`torch_legacy` pickle `ShardedTensor`，`local` 直接落盘 flat param 分片加私有元数据，`olmo_core` 干脆委托给独立库。
- `torch_new` 是唯一支持 resharding（跨 world size 恢复）的仓库内格式；trainer state 在 world size 变化时回退读 rank 0 的那份（[olmo/checkpoint.py:955-964](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L955-L964)）。它的 `load_model_state(no_dist=True)` 让单进程、裸模型也能加载分片权重。
- `local` 的杀手锏是**单进程 unshard**（无需分布式初始化），代价是深度依赖 FSDP 私有 API——torch >= 2.3 上其 save/restore 直接 `NotImplementedError`；`torch_legacy` 则是历史格式底线，配有一套针对 world size 1024 的共享内存 unshard 特化。
- `build_sharded_checkpointer` 工厂按 `ShardedCheckpointerType` 四选一，`cfg.sharded_checkpointer` 决定保存格式（默认 `torch_legacy`），`cfg.load_path_sharded_checkpointer` 允许「用与保存时不同的 reader 恢复」。
- `config.yaml` 在远端目录里承担「上传完毕」的封印角色（local 实现里显式最后写）；恢复参数前先 `zero_grad(set_to_none=True)` 是所有分片恢复的公共前置。
- 官方 OLMo2 系列配置已全部改用 `olmo_core`：字节格式随训练主力迁往 olmo-core，本仓库的三个自研实现转为兼容角色——读代码时「谁在演主角」要以配置为准，别只看默认值。

## 7. 下一步学习建议

下一讲 **u6-l3 断点续训与 trainer state 恢复** 把镜头拉回 Trainer：本讲的 checkpointer 只是「字节搬运工」，`trainer_state_dict()` 里的 global_step、dataloader 位置、RNG 状态如何在 `save_checkpoint` / `restore_checkpoint` 之间流转、`try_load_latest_save` 的三级回退与 `reset_optimizer_state` 的组合拳，才是续训正确性的主戏。之后 **u6-l4 工具链：unshard、safetensors 与远端存储** 会把本讲的 `unshard_checkpoint` 与 `scripts/unshard.py`、`docs/Safetensors.md` 的产物约定连成一条发布流水线。建议在进入下一讲前，先确保自己能默写 4.1.1 那张对比表——它是单元 6 剩余内容的地图。
