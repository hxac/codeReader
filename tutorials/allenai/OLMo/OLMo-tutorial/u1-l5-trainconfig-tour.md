# TrainConfig 全字段导览

> 本讲是「入门：认识 OLMo 并跑起来」单元的第 5 讲。前四讲我们搞清楚了 OLMo 是什么、仓库怎么组织、怎么用 tiny 配置启动训练、以及 BaseConfig/OmegaConf 配置系统怎么工作。本讲我们把 `TrainConfig` 这个「训练总控制台」的字段从头到尾过一遍，并对照官方 OLMo2-1B/7B 配置，看清楚一份真正的大模型训练配置长什么样。

## 1. 本讲目标

学完本讲，你应该能够：

1. 说出 `TrainConfig` 的每个子配置（`model` / `optimizer` / `scheduler` / `data` / `evaluators` / `tokenizer` / `wandb` / `fsdp` / `ddp`……）分别流向哪个训练组件，并能指出对应的消费代码位置。
2. 理解保存与恢复相关字段（`save_interval`、`save_interval_unsharded`、`save_interval_ephemeral`、`try_load_latest_save`、`load_path`、`reset_optimizer_state` 等）的确切语义与触发条件。
3. 读懂官方 OLMo2-1B/7B 配置中为大规模训练设置的工程选项，并解释它们为什么在大规模场景下必不可少、在 tiny 配置里为什么可以省略。

## 2. 前置知识

本讲默认你已经读过前四讲。需要用到的概念，用两三句话温习一下：

- **dataclass schema**：`TrainConfig` 是一个 Python dataclass，它的字段就是 YAML 配置文件的合法键。加载时 OmegaConf 先用 dataclass 立骨架，再合并 YAML 和命令行覆盖（u1-l4）。
- **装配流水线**：`scripts/train.py` 的 `main(cfg)` 是一条固定顺序的流水线：校验配置 → 选择设备 → 构建 dataloader / 评估器 / 模型 → 分布式包装 → 优化器与调度器 → 组装 `Trainer` → `trainer.fit()`（u1-l3）。
- **分片 / 非分片检查点**：FSDP 下模型参数被切到多张卡上，直接保存叫「分片检查点」（sharded）；把所有分片拼成完整模型再保存叫「非分片检查点」（unsharded）。DDP 下每张卡本来就有完整参数，通常直接保存非分片检查点。第 6 单元会深入细节，本讲只需建立直觉。
- **rank / world_size**：rank 是分布式训练中进程的编号，world_size 是进程总数（u1-l3）。

一个贯穿本讲的阅读方法：**拿到任何一个配置字段，先问「这段代码被谁读走」**。`TrainConfig` 的每个字段最终都会在某处源码里被 `cfg.xxx` 访问——找到那一行，字段的意义就清楚了。

## 3. 本讲源码地图

| 文件 | 角色 |
| --- | --- |
| [olmo/config.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py) | 所有配置类的 schema 定义。`TrainConfig` 与全部子配置类都住在这里 |
| [scripts/train.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py) | 训练入口。`main(cfg)` 消费大部分顶层字段，把它们装配成组件 |
| [olmo/train.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py) | `Trainer`。训练主循环在这里，保存/恢复检查点的执行逻辑也在这里 |
| [configs/tiny/OLMo-20M.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml) | tiny 最小配置，本讲的「参照组」 |
| [configs/official-0425/OLMo2-1B-stage1.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml) | OLMo2-1B 官方两阶段训练的第一阶段配置 |
| [configs/official-1124/OLMo2-7B-stage1.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-1124/OLMo2-7B-stage1.yaml) | OLMo2-7B 官方两阶段训练的第一阶段配置 |

另外会零星引用 [olmo/model.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py)（验证 MLP 尺寸公式）和 [olmo/eval/__init__.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/eval/__init__.py)（tokenizer 字段的消费点）。

## 4. 核心概念与源码讲解

### 4.1 TrainConfig：训练的总控制台

#### 4.1.1 概念说明

`TrainConfig` 是「一份训练任务的完整描述」。它继承自 u1-l4 讲过的 `BaseConfig`，本身也是一个 dataclass，定义在 [olmo/config.py:L947-L948](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L947-L948)：

```python
@dataclass
class TrainConfig(BaseConfig):
    """
    OLMo training configuration.
    """
```

它有三层结构：

- **顶层标量字段**：如 `run_name`、`seed`、`max_duration`，直接是一个数字/字符串/布尔值；
- **子配置对象**：如 `model: ModelConfig`、`data: DataConfig`，每个又是独立的 dataclass，对应 YAML 里的一段嵌套键；
- **子配置列表**：如 `evaluators: List[EvaluatorConfig]`，对应 YAML 里的列表。

YAML 配置文件的**每个顶层键，必然是 `TrainConfig` 的某个字段**——写错的键在加载瞬间就会被 OmegaConf 拦下（u1-l4 讲过的 schema 校验）。反过来说：**想知道一份配置能改什么，把 `TrainConfig` 的字段定义读一遍就知道了**。这正是本讲做的事。

#### 4.1.2 核心流程

一个字段从 YAML 到生效，路径固定是：

```text
YAML 文件
  → TrainConfig.load() 合并 schema 默认值（u1-l4）
  → main(cfg) 装配流水线按顺序消费字段（u1-l3）
  → 组件持有 cfg（或其切片）在训练过程中继续消费
```

按「被谁消费」分组，`TrainConfig` 的字段可以归为六类：

| 分组 | 代表字段（定义行） | 消费组件 | 消费位置 |
| --- | --- | --- | --- |
| 身份与全局 | `run_name`(L953)、`seed`(L958)、`epoch`(L963)、`dry_run`(L968) | 入口 `main(cfg)` | `scripts/train.py:L56-L57`、`L129`、`L374-L379` |
| 模型与编译 | `model`(L973)、`activation_checkpointing`(L1294)、`compile`(L1219)、`precision`(L1193) | `OLMo` 模型、编译器 | `scripts/train.py:L80`、`L140`、`L146-L152` |
| 优化 | `optimizer`(L978)、`scheduler`(L983)、`max_grad_norm`(L1182)、`softmax_auxiliary_loss`(L1244)、`fused_loss`(L1299) | 优化器、调度器、损失函数 | `scripts/train.py:L237-L238` |
| 数据与评估 | `data`(L988)、`evaluators`(L1006)、`eval_interval`(L1011)、`tokenizer`(L1016)、`device_eval_batch_size`(L1162) | dataloader、评估器 | 构建：`scripts/train.py:L132`、`L135`；tokenizer 在评估器构建内部经 `Tokenizer.from_train_config(cfg)` 消费（[olmo/eval/__init__.py:L111](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/eval/__init__.py#L111)）；评估触发：[olmo/train.py:L1311-L1315](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1311-L1315) |
| 批大小与时长 | `global_train_batch_size`(L1146)、`device_train_microbatch_size`(L1156)、`max_duration`(L1137)、`stop_at`(L1284)、`time_limit`(L1255) | 入口换算 + `Trainer.fit` 终止条件 | `scripts/train.py:L81-L83`、`olmo/train.py:L263-L302`、`L1062`、`L1110-L1116` |
| 保存与恢复 | `save_interval`(L1036) 系列、`load_path`(L1087)、`try_load_latest_save`(L1108) 等 | `Trainer` 与入口编排 | 本讲 4.3 详解 |
| 监控与运维 | `wandb`(L1198)、`speed_monitor`(L1203)、`console_log_interval`(L1208)、`gen1_gc_interval`(L1213)、`canceled_check_interval`(L1031) | W&B、日志、GC、取消检查 | `scripts/train.py:L113-L124`、`olmo/train.py:L1004`、`L1122`、`L1256` |

（表中的 L 均指 `olmo/config.py` 中字段定义的行号。）

这张表的用处是**双向查证**：从配置文件出发，顺着字段找到消费代码；从代码里看到 `cfg.xxx`，回到 schema 查类型与默认值。

#### 4.1.3 源码精读

**(a) 三个「不要手动设置」的字段。** 在 [olmo/config.py:L1146-L1180](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1146-L1180) 定义了批大小四兄弟：

- `global_train_batch_size`：全局有效 batch 大小，**用户设置**；
- `device_train_batch_size`：每卡 batch，注释明确写着 "Don't set this manually"；
- `device_train_microbatch_size`：单次 forward/backward 的微批大小，**用户按显存上限设置**；
- `device_train_grad_accum`：梯度累积步数，同样 "Don't set this manually"。

后两个「派生字段」的换算发生在入口处，[scripts/train.py:L81-L83](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L81-L83)：

```python
cfg.device_train_batch_size = cfg.global_train_batch_size // get_world_size()
cfg.device_train_grad_accum = cfg.device_train_batch_size // cfg.device_train_microbatch_size
```

也就是说：**你只需保证 `global_train_batch_size`（语义）和 `device_train_microbatch_size`（显存）两个值正确，跨机器数量、跨集群规模的适配是自动完成的**。换 4 卡还是 64 卡跑同一份配置，有效 batch 不变。

**(b) `precision` 的两条消费路径。** `precision`（[olmo/config.py:L1193-L1196](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1193-L1196)，取值如 `"amp_bf16"`）在入口被复制给模型配置：[scripts/train.py:L80](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L80) `cfg.model.precision = cfg.precision`。同时 `TrainConfig` 还提供了两个属性把它翻译成 torch 对象：

- [olmo/config.py:L1317-L1326](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1317-L1326) `autocast_precision`：`amp_bf16 → torch.bfloat16`，供混合精度 autocast 使用；
- [olmo/config.py:L1328-L1348](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1328-L1348) `fsdp_precision`：把 `fsdp.precision`（`pure`/`mixed`，定义见 [L829-L839](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L829-L839)）翻译成 FSDP 的 `MixedPrecision`。`mixed` 模式下梯度规约（reduce）用 fp32，防低精度累加误差。

**(c) 训练时长的三种写法。** `max_duration`（[olmo/config.py:L1137-L1144](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1137-L1144)）支持三种形式：

1. 纯数字（默认 `10000`）→ 按步数；
2. `"...T"` 结尾（如 `4e12T`）→ 按 token 数；
3. `"...ep"` 结尾（如 `1ep`）→ 按 epoch 数。

`Trainer` 在 [olmo/train.py:L263-L279](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L263-L279) 把它们统一换算成 `max_steps`，在 [olmo/train.py:L283-L302](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L283-L302) 换算成 `max_tokens`。与它配合的是提前停止字段：`stop_at`（L1284，停在第几步）、`stop_after`（L1289，再训多少步）、`time_limit`（L1255，按秒限时）。`Trainer` 在 [olmo/train.py:L1110-L1116](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1110-L1116) 把 `stop_after` 换算进 `stop_at`；若都没设置，`stop_at = max_steps + 10`。`time_limit` 的检查在 [olmo/train.py:L1062](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1062)。

**(d) 监控字段的消费点。** `wandb`（[olmo/config.py:L691-L700](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L691-L700)）在 [scripts/train.py:L113-L124](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L113-L124) 被用来初始化 W&B，注意它默认 `rank_zero_only=True`——只有 0 号进程记录，避免每个 rank 重复上报。`console_log_interval` 控制 fit 循环内的日志频率（[olmo/train.py:L1004](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1004)、[L1238](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1238)）；`gen1_gc_interval` 让训练循环周期性做一代垃圾回收（[olmo/train.py:L1122](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1122)）；`canceled_check_interval` 决定每隔多少批检查一次「运行是否被取消/超时」（[olmo/train.py:L1256](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1256)）。

**(e) 一个容易被忽略的默认值。** `distributed_strategy` 的默认值是 `fsdp`（[olmo/config.py:L1224-L1227](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1224-L1227)），不是 DDP。所以 tiny 配置必须显式写 `distributed_strategy: ddp`（[configs/tiny/OLMo-20M.yaml:L85](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L85)），而官方 FSDP 配置反而不用写这一行。读配置时「没写的字段」和「写了的字段」同样重要。

#### 4.1.4 代码实践

**实践目标**：亲眼验证「YAML 里没写的字段，加载后取 schema 默认值」，并找出 tiny 配置显式覆盖了哪些默认值。

**操作步骤**：

1. 按 u1-l1 安装项目（`pip install -e .[all]`），在仓库根目录创建 `diff_defaults.py`（示例代码，非项目自带文件）：

   ```python
   from olmo.config import TrainConfig

   default_cfg = TrainConfig.new()   # 纯 schema 默认值，不读任何 YAML
   cfg = TrainConfig.load("configs/tiny/OLMo-20M.yaml")

   def diff(a, b, path=""):
       if isinstance(a, dict) and isinstance(b, dict):
           for k in sorted(set(a) | set(b)):
               diff(a.get(k), b.get(k), f"{path}.{k}" if path else k)
       elif a != b:
           print(f"{path}\n  默认值: {a!r}\n  tiny : {b!r}")

   diff(default_cfg.asdict(), cfg.asdict())
   ```

2. 运行 `python diff_defaults.py`。

**需要观察的现象**：

- YAML 中出现的键，输出值与文件一致，例如 `save_folder` 应为 `workspace/OLMo-20M`（YAML 里的 `workspace/${run_name}` 插值已被解析）；
- YAML 中没出现的键输出默认值，例如 `save_interval` 为 `1000`、`save_num_checkpoints_to_keep` 为 `-1`、`distributed_strategy` 为 `fsdp` 被覆盖成 `ddp`；
- 嵌套子配置被逐层展开，`model.d_model` 等差异逐项列出。

**预期结果**：终端打印几十行差异清单；`distributed_strategy`、`save_interval`、`wandb.entity` 三项差异一定出现。差异总条数取决于安装的 olmo 版本，只要不抛 `OLMoConfigurationError` 即算成功。该脚本纯本地运行、不访问网络。

#### 4.1.5 小练习与答案

**练习 1**：`device_train_batch_size` 的注释为什么说 "Don't set this manually"？如果 world_size 从 4 变成 64，谁负责保证训练语义不变？

**答案**：因为它由入口从 `global_train_batch_size // world_size` 推导（[scripts/train.py:L81](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L81)）。配置只声明全局 batch（语义），入口按实际进程数换算每卡 batch 与梯度累积步数（[scripts/train.py:L83](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L83)），所以改机器数量不需要改配置。

**练习 2**：`precision: amp_bf16` 会影响哪两个组件？

**答案**：(1) 模型——入口把它赋给 `cfg.model.precision`（[scripts/train.py:L80](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L80)），模型内部据此处理数值精度；(2) FSDP——`fsdp_precision` 属性（[olmo/config.py:L1328-L1348](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1328-L1348)）把它翻译成 `MixedPrecision`，决定参数/缓冲区/规约各自用什么 dtype。

**练习 3**：`max_duration="1ep"` 和 `max_duration=1000` 分别以什么单位结束训练？换算代码在哪里？

**答案**：前者按 epoch 数（数据集完整过一遍的次数），后者按优化器步数；换算逻辑在 [olmo/train.py:L263-L279](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L263-L279)（`ep` 后缀按 epoch 换算成步数），`4e12T` 这种 token 形式则在 [olmo/train.py:L283-L302](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L283-L302) 处理成 `max_tokens`。

### 4.2 官方配置：OLMo2-1B/7B 是怎么写的

#### 4.2.1 概念说明

OLMo 的核心理念之一是「配置即论文」：官方发布的每个模型都附带当时真实使用的训练配置（`configs/official-*`），并且训练时入口会把 `config.yaml` 随 checkpoint 落盘（[scripts/train.py:L99-L107](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L99-L107)），保证任何人可以用同一份配置 + 公开的中间 checkpoint 复现或续做实验。

tiny 配置是官方配置的「同构缩小版」——结构、字段布局完全一样，只是模型小、数据少。但正因为小，一批**只为大规模训练存在的工程选项**在 tiny 里被省略了。本模块带你逐段读官方配置，重点是这些工程选项。

OLMo-2 采用两阶段预训练：Stage 1 用 OLMo-mix-1124 大规模数据，Stage 2 用 Dolmino-mix-1124 高质量数据做退火（annealing）。本讲以两个 Stage 1 配置为主角：[configs/official-0425/OLMo2-1B-stage1.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml) 与 [configs/official-1124/OLMo2-7B-stage1.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-1124/OLMo2-7B-stage1.yaml)。

#### 4.2.2 核心流程

读一份官方配置，推荐按这个顺序（也是 `main(cfg)` 的消费顺序）：

```text
1. 身份段    run_name / seed / dry_run          → 日志、可复现性
2. 模型段    model: {...}                        → OLMo(cfg.model) 构建模型
3. 稳定与效率 softmax_auxiliary_loss / fused_loss → 损失函数
4. 优化段    optimizer / scheduler                → 优化器与学习率曲线
5. 保存段    save_* / sharded_checkpointer       → 检查点策略（本讲 4.3）
6. 时长与批  max_duration / global_train_batch_*  → fit 循环终止条件
7. 精度与分布式 precision / fsdp                  → autocast 与模型包装
8. 评估与数据 evaluators / data                   → 评估器与训练数据
```

#### 4.2.3 源码精读

**(a) 模型段。** 1B 配置的模型段在 [configs/official-0425/OLMo2-1B-stage1.yaml:L10-L41](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L10-L41)：`d_model: 2048`、`n_heads: 16`、`n_layers: 16`、`mlp_ratio: 8`，RoPE 位置编码（`rope: true`）+ FlashAttention（`flash_attention: true`）+ RMSNorm（`layer_norm_type: rms`）+ SwiGLU（`activation_type: swiglu`），无 dropout、无 bias（`include_bias: false`）、不绑定输出头（`weight_tying: false`）。7B 配置（[configs/official-1124/OLMo2-7B-stage1.yaml:L5-L36](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-1124/OLMo2-7B-stage1.yaml#L5-L36)）结构相同，尺寸放大为 `d_model: 4096`、`n_layers: 32`，并且**不用比例而直接指定 FFN 尺寸**：`mlp_hidden_size: 22016`（[L9](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-1124/OLMo2-7B-stage1.yaml#L9)）。

一个值得注意的工程细节是 `init_device: meta`（1B [L38](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L38)，7B [L33](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-1124/OLMo2-7B-stage1.yaml#L33)）：参数先在「meta 设备」上创建——只登记形状、不占显存；等 FSDP 包装按分片物化参数时再真正分配内存并调用 `reset_parameters()` 初始化。tiny 用的则是 `init_device: cuda`（[configs/tiny/OLMo-20M.yaml:L36](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L36)），因为 DDP 要求先把完整模型放进显存。入口的对应逻辑在 [scripts/train.py:L228-L230](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L228-L230)。

**(b) 稳定性与效率选项。** 紧跟模型段的三个顶层字段是 tiny 配置里没有的：

- `softmax_auxiliary_loss: true` + `auxiliary_loss_multiplier: 1e-5`（1B [L43-L44](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L43-L44)）：启用 PaLM 式辅助 z-loss，把 softmax 归一化项往 0 拉，缓解长训练里 logits 漂移导致的 loss spike（schema 见 [olmo/config.py:L1244-L1253](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1244-L1253)）；
- `fused_loss: true`（1B [L45](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L45)）：用 flash-attn 提供的融合交叉熵损失核（schema 见 [olmo/config.py:L1299-L1302](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1299-L1302)），大 batch 下省显存、提吞吐。

**(c) 以 token 为单位的优化段。** 1B 的调度器段（[L61-L67](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L61-L67)）写了 `units: tokens`、`t_warmup: 8388608000`（约 8.4e9 token）、`t_max: 5e12`——学习率曲线的自变量是「见过的 token 数」而不是「步数」。tiny 则用默认的 steps 单位、`t_warmup: 5000` 步（[configs/tiny/OLMo-20M.yaml:L59-L63](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L59-L63)）。单位机制定义在 [olmo/config.py:L564-L575](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L564-L575)。同理，1B 的训练时长是 `max_duration: 4e12T`——训到 4 万亿 token（[L86](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L86)）。

**(d) 7B 与 1B 的差异。** 对比两份官方配置能看出「规模压力」如何改变工程选择：

| 设置 | 1B（official-0425） | 7B（official-1124） | 规模动机 |
| --- | --- | --- | --- |
| FFN 尺寸 | `mlp_ratio: 8`（L14） | `mlp_hidden_size: 22016`（L9） | 显式锁定与 OLMo2-7B 发布模型一致的 FFN 尺寸 |
| ephemeral 保存间隔 | `save_interval_ephemeral: 1000`（L77） | `250`（L71） | 模型越大单步成本越高，崩溃保护更密 |
| microbatch | `device_train_microbatch_size: 4`（L88） | `2`（L82） | 显存压力 |
| 学习率 | `4.0e-4`（L51） | `3.0e-4`（L46） | 大模型用更小 LR 更稳 |
| FSDP 包装 | `wrapping_strategy: null`（L93） | `by_block_and_size`（L87） | 7B 需按块+按尺寸分层分片才能放进显存 |
| 训练时长 | `4e12T`（L86） | `1ep`（L80） | 7B 按数据过一遍的节奏规划 |

另外注意 7B 配置**没有** `save_folder` 和 `wandb` 段——加载后分别取默认值 `"./"`（[olmo/config.py:L1021-L1024](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1021-L1024)）和 `None`（不记录 W&B）；实际集群启动时可用 u1-l4 讲过的命令行 dotlist 覆盖注入（如 `--save_folder=... --wandb.project=...`）。这也再次提醒我们：**读官方配置要同时读 schema 默认值**。

**(e) 数据段的一个关键细节。** 官方配置 `data.memmap_dtype: uint32`（1B [L240](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L240)，7B [L224](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-1124/OLMo2-7B-stage1.yaml#L224)）：dolma2 词表大小是 100278（模型段 `vocab_size: 100278`），超过了 `uint16` 能表示的上限 65535，所以 token id 必须用 32 位存储。tiny 用的 GPT-NeoX 词表只有 50280 个 token，默认 `uint16`（[olmo/config.py:L611](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L611)）就够。这是一个「不匹配就直接出错」的强约束字段。

#### 4.2.4 代码实践

**实践目标**：用参数量公式验证「1B/7B」名字的由来，体会模型段字段与参数量的关系。

**背景**：`OLMo` 的 FFN 结构是 `ff_proj: Linear(d_model → hidden_size)`（[olmo/model.py:L699-L701](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L699-L701)），其中 `hidden_size = mlp_hidden_size or mlp_ratio * d_model`（[olmo/model.py:L419-L422](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L419-L422)）；SwiGLU 激活把 `ff_proj` 输出 chunk 成两半（[olmo/model.py:L365-L372](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L365-L372)，`output_multiplier = 0.5`），`ff_out: Linear(0.5 * hidden_size → d_model)`（[olmo/model.py:L457-L462](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L457-L462)）。于是每个 block 的参数量约为：

\[
\text{block 参数} \approx \underbrace{4 d^2}_{\text{注意力 } QKV+O} + \underbrace{d \cdot h + 0.5 \cdot h \cdot d}_{\text{FFN} = 1.5\, d\, h}
\]

**操作步骤**：

1. 对 1B 配置代入 \(d=2048\)、\(n_{layers}=16\)、\(h=8 \times 2048 = 16384\)、`embedding_size = 100352`、`weight_tying = false`，计算：\(16 \times (4d^2 + 1.5\,d\,h) + 2 \times d \times 100352\)；
2. 对 7B 配置代入 \(d=4096\)、\(n_{layers}=32\)、\(h=22016\)，计算同样的式子；
3. （可选，需环境）任一训练入口 dry run 时，[scripts/train.py:L141-L142](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L141-L142) 会打印 `Total number of parameters` 与 `Number of non-embedding parameters`，可与你的计算对照。

**需要观察的现象**：手算值与模型发布名（1B/7B）同一量级。

**预期结果**：

- 1B：每 block ≈ \(4 \times 2048^2 + 1.5 \times 2048 \times 16384 \approx 6.7\text{M} + 50.3\text{M} \approx 67\text{M}\)；16 层 ≈ 1.07B；嵌入 + 输出头 ≈ \(2 \times 2048 \times 100352 \approx 0.41\text{B}\)；总计 ≈ **1.48B**——「OLMo2-1B」实际约 1.5B 参数。
- 7B：每 block ≈ \(67.1\text{M} + 135.3\text{M} \approx 202\text{M}\)；32 层 ≈ 6.48B；嵌入两头 ≈ 0.82B；总计 ≈ **7.3B**。

第 3 步的本地数值打印为「待本地验证」（tiny 配置的 dry run 还会尝试访问 S3 上的训练数据，无网络环境会在 dataloader 构建一步报错，这本身也是 u1-l3 分析过的定位练习）。

#### 4.2.5 小练习与答案

**练习 1**：为什么官方配置 `init_device: meta` 而 tiny 用 `init_device: cuda`？

**答案**：官方用 FSDP，参数在 meta 设备上只登记形状不占显存，等 FSDP 按分片物化参数时才分配内存（入口 [scripts/train.py:L228-L230](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L228-L230) 的注释说明 FSDP 会在包装时自动调用 `reset_parameters()`）；tiny 用 DDP，[scripts/train.py:L158-L159](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L158-L159) 明确要求 `init_device` 必须是 `cuda`，因为 DDP 包装前需要每卡持有完整模型。

**练习 2**：7B 的 `save_interval_ephemeral` 为什么比 1B 更密（250 vs 1000）？

**答案**：ephemeral 检查点只保留最近一份（见 4.3），存储代价恒定；模型越大，每一步的算力成本越高，崩溃后重放同样步数的损失越大，所以把崩溃保护间隔调密。这是从配置数值差异反推工程动机的合理解释（源码并无这句原话，属于解读）。

**练习 3**：7B stage1 没写 `distributed_strategy`，加载后它是什么？`fsdp.sharding_strategy: SHARD_GRAD_OP` 又是什么？

**答案**：`fsdp`（默认值，[olmo/config.py:L1224-L1227](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1224-L1227)）。`SHARD_GRAD_OP` 是 PyTorch FSDP 的分片策略：切分优化器状态和梯度，但不切分模型参数；1B 用它换更高的通信效率。这个字段如何被消费见 [scripts/train.py:L170-L220](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L170-L220)，详细机制在第 5 单元展开。

### 4.3 保存策略：save/load 字段全解

#### 4.3.1 概念说明

大规模训练以「天/周」为单位，节点故障、集群抢占、loss spike 重启都是常态，所以**保存/恢复策略在 `TrainConfig` 里占了最大的字段块**。OLMo 把检查点分三种类型（[olmo/config.py:L892-L895](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L892-L895) 的 `CheckpointType`）：

| 类型 | 目录名后缀 | 内容 | 典型用途 |
| --- | --- | --- | --- |
| `sharded` | `step{N}` | 各 rank 只存自己的分片（模型+优化器+trainer 状态+RNG） | FSDP 断点续训 |
| `sharded_ephemeral` | `step{N}` | 同上，但**只保留最近一份** | 廉价的频繁崩溃保护 |
| `unsharded` | `step{N}-unsharded` | 合并后的完整模型 | 发布、评估、转 HF 格式 |

对应的字段群（定义行）：`save_folder`（L1021）、`remote_save_folder`（L1026）、`save_interval`（L1036）、`save_interval_unsharded`（L1041）、`save_interval_ephemeral`（L1048）、`save_num_checkpoints_to_keep`（L1060）、`save_num_unsharded_checkpoints_to_keep`（L1065）、`save_overwrite`（L1070）、`force_save_unsharded`（L1075）、`no_pre_train_checkpoint`（L1082）、`load_path`（L1087）、`load_path_sharded_checkpointer`（L1103）、`try_load_latest_save`（L1108）、`reset_optimizer_state`（L1115）、`reset_trainer_state`（L1122）、`sharded_checkpointer`（L1127），以及恢复行为相关的 `restore_dataloader`（L993）、`fast_forward_batches`（L999）。

#### 4.3.2 核心流程

**保存**（训练中每个 step 末尾，[olmo/train.py:L1261-L1306](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1261-L1306)）：

```text
if 策略 == FSDP:
    if 已被取消 或 (save_interval 到期 且 save_num_checkpoints_to_keep != 0):
        保存普通分片检查点；顺手清掉所有 ephemeral
    elif save_interval_ephemeral 到期:
        保存 ephemeral 分片检查点（自动只留最近一份）
if save_interval_unsharded 到期 且 save_num_unsharded_checkpoints_to_keep != 0:
    保存非分片检查点          # DDP 训练走的就是这一支
```

**恢复**（训练开始前，[scripts/train.py:L262-L372](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L262-L372)）：

```text
try_load_latest_save=true?
  ├─ 本地 save_folder 有 latest → 用它作为 load_path
  ├─ 否则 remote_save_folder 有 latest → 用它
  └─ 都没有 → 退回配置里的 load_path
load_path 非空 → trainer.restore_checkpoint(
    load_optimizer_state = not reset_optimizer_state,
    load_trainer_state    = not reset_trainer_state)
reset_optimizer_state 且未 reset_trainer_state
  → 用 BoltOnWarmupScheduler 重新做一段 warmup
```

#### 4.3.3 源码精读

**(a) 一次保存到底发生了什么。** `Trainer._save_checkpoint`（[olmo/train.py:L446-L519](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L446-L519)）先按检查点类型决定目录后缀、保留数量与「谁负责建 latest 链接」（[L449-L463](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L449-L463)）；目录名是 `save_folder/step{全局步数}{后缀}`（[L475](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L475)）；若设置了 `remote_save_folder` 则同时上传远端（[L477-L478](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L477-L478)）——1B 官方配置的 `save_folder` 直接就是一个 `http://olmo-data.org/...` 地址（[OLMo2-1B-stage1.yaml:L73](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L73)）。目标已存在而 `save_overwrite=false` 时抛 `OLMoConfigurationError`（[L490-L493](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L490-L493)）；`*_to_keep > 0` 时删除最旧的超出部分（[L510-L512](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L510-L512)）。

**(b) 触发条件里藏着的策略。** 精读 [olmo/train.py:L1262-L1268](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1262-L1268) 有两个关键事实：

1. **分片检查点只在 FSDP 策略下保存**（L1262 的 `if self.cfg.distributed_strategy == DistributedStrategy.fsdp:`）。tiny 是 DDP，所以它 YAML 里那个 `# Unsharded checkpoints (for ddp)` 注释（[configs/tiny/OLMo-20M.yaml:L73](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L73)）是准确的——DDP 只走 L1296-L1306 的非分片分支；
2. `save_num_checkpoints_to_keep == 0` 会**关闭**周期性普通分片保存（L1268）——官方 1B 配置正是这么用的：`save_interval: 1000` + `save_num_checkpoints_to_keep: 0`（[OLMo2-1B-stage1.yaml:L76-L78](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L76-L78)）。组合起来的实际行为是：正常运行时每 1000 步保存一份 ephemeral 分片检查点（只留最近一份，[L1285-L1291](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1285-L1291)）+ 一份非分片检查点（全部保留，[L1296-L1306](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1296-L1306)）；被抢占/取消时才额外立即保存一份普通分片检查点（L1264 的 `cancel_initiated` 分支）。fit 结束后还会按配置做最终保存（[olmo/train.py:L1361-L1375](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1361-L1375)）。

**(c) 训练前的「预保存自检」。** 从头训练（`load_path` 为空）时，入口会在正式训练前先保存一次再加载一次，提前暴露磁盘空间/权限问题：[scripts/train.py:L300-L344](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L300-L344)。这里还能看到策略与检查点类型的对应：DDP 与 single 用非分片（[L301-L314](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L301-L314)），FSDP 按保留数量选分片或非分片（[L315-L318](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L315-L318)）；DDP/single 若没设置 `save_interval_unsharded`，会回退借用 `save_interval` 的值并打警告（[L304-L308](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L304-L308)）。

**(d) 恢复的三级回退与保护性纠错。** `try_load_latest_save`（schema [olmo/config.py:L1108-L1113](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1108-L1113)）的优先级是：本地 `save_folder` 的最新检查点 > 远端 `remote_save_folder` 的最新 > 配置的 `load_path`（[scripts/train.py:L262-L275](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L262-L275)）。找到检查点后，入口还会**强行纠正**三种自相矛盾的设置：`restore_dataloader` 强制回 `True`（否则会覆盖旧 checkpoint，[L276-L282](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L276-L282)）、`reset_trainer_state` 强制回 `False`（[L283-L290](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L283-L290)）、`reset_optimizer_state` 强制回 `False`（[L291-L298](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L291-L298)）。

**(e) 重置类字段的用途。** `load_path` 恢复时（[scripts/train.py:L351-L359](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L351-L359)），`reset_optimizer_state` / `reset_trainer_state` 决定是否跳过优化器/trainer 状态。`reset_optimizer_state=true` 的经典场景是 loss spike 后重启：只保留权重、丢弃优化器状态，并配一个 `BoltOnWarmupScheduler` 重新 warmup 一段再接回原学习率曲线（[L362-L367](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L362-L367)）；配合 `fast_forward_batches`（schema [olmo/config.py:L999-L1004](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L999-L1004)）可以跳过疑似坏数据。`force_save_unsharded` 则用于「把一份分片 checkpoint 转成非分片」的一次性任务（[L369-L372](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L369-L372)，配合 `--dry_run` 使用，见 schema注释 [olmo/config.py:L1075-L1080](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1075-L1080)）。这些机制的完整闭环在第 6 单元展开。

#### 4.3.4 代码实践

**实践目标**：仅凭源码推理，预测 tiny 配置（DDP）训练时「什么时候、保存什么、留几份」，再用一次本地配置加载验证数值。

**操作步骤**：

1. 写三行脚本（示例代码）加载 tiny 配置，打印四个保存字段的实际值：

   ```python
   from olmo.config import TrainConfig
   cfg = TrainConfig.load("configs/tiny/OLMo-20M.yaml")
   for k in ("save_interval", "save_interval_unsharded",
             "save_interval_ephemeral", "save_num_checkpoints_to_keep",
             "save_num_unsharded_checkpoints_to_keep"):
       print(k, "=", getattr(cfg, k))
   ```

2. 对照 [olmo/train.py:L1261-L1306](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1261-L1306) 的触发条件，回答三个问题：
   - tiny（DDP）会周期性保存**分片**检查点吗？依据是哪一行？
   - tiny 训练前的「预保存自检」保存的是哪种类型？依据是哪一段？
   - tiny 的非分片检查点每多少步保存一次、保留几份？

**需要观察的现象**：打印出的 4 个值中，只有 `save_interval_unsharded` 来自 YAML（5000），其余是 schema 默认值。

**预期结果**：`save_interval=1000`（默认）、`save_interval_unsharded=5000`（YAML）、`save_interval_ephemeral=None`（默认）、`save_num_checkpoints_to_keep=-1`（默认）、`save_num_unsharded_checkpoints_to_keep=-1`（YAML）。三个问题的答案：

1. **不会**。分片保存整段逻辑包在 `if self.cfg.distributed_strategy == DistributedStrategy.fsdp:` 里（[olmo/train.py:L1262](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1262)），tiny 是 DDP。
2. **非分片**。DDP 分支在 [scripts/train.py:L301-L302](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L301-L302) `checkpoint_type = CheckpointType.unsharded`。
3. 每 5000 步一份，`-1` 表示**全部保留**（删除逻辑只在 `> 0` 时生效，[olmo/train.py:L510-L512](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L510-L512)）。

#### 4.3.5 小练习与答案

**练习 1**：`save_overwrite=false` 时，往同一个 `save_folder` 重复跑同一配置会发生什么？

**答案**：两处拦截：保存 `config.yaml` 时发现文件已存在直接报错（[scripts/train.py:L102-L103](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L102-L103)）；保存检查点时 `FileExistsError` 被转成 `OLMoConfigurationError` 并提示使用 `--save_overwrite`（[olmo/train.py:L490-L493](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L490-L493)）。

**练习 2**：`try_load_latest_save` 和 `load_path` 谁优先？找到本地检查点后，`reset_optimizer_state=true` 还会生效吗？

**答案**：`try_load_latest_save` 优先——本地最新 > 远端最新 > `load_path`（[scripts/train.py:L262-L275](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L262-L275)）。找到检查点后 `reset_optimizer_state` 会被入口强制改回 `False`（[L291-L298](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L291-L298)），因为「自动续训 + 重置优化器」的组合会静默破坏正在进行的训练。

**练习 3**：`sharded_checkpointer` 字段与 `CheckpointType` 是一回事吗？

**答案**：不是。`CheckpointType`（sharded/unsharded/sharded_ephemeral，[olmo/config.py:L892-L895](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L892-L895)）描述「存成什么形态」；`sharded_checkpointer`（默认 `torch_legacy`，[L1127-L1130](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1127-L1130)）描述「用哪个实现来存分片检查点」，取值 `torch_new`/`torch_legacy`/`local`/`olmo_core`（[L898-L902](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L898-L902)）。官方 1B/7B 用的是 `olmo_core`。

## 5. 综合实践

**任务**：对比 [configs/official-0425/OLMo2-1B-stage1.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml) 与 [configs/tiny/OLMo-20M.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml)，列出**至少 8 个「官方大模型配置中显式设置、而 tiny 中没有出现（只取默认值）」的设置**，并为每一项写一句话：它控制什么 + 为什么大规模训练离不开它。

**操作步骤**：

1. 用 `diff <(grep -v '^\s*-' configs/official-0425/OLMo2-1B-stage1.yaml) <(grep -v '^\s*-' configs/tiny/OLMo-20M.yaml)` 或直接并排打开两个文件，忽略数据路径列表，只看设置键；
2. 对每个差异键，回到 [olmo/config.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py) 找到字段定义和注释，确认它的语义与默认值；
3. 用本讲 4.1 的「字段 → 消费组件」方法，给每项补上消费代码位置；
4. **做一次「源码校对」**：本讲义的规格说明里提示的示例字段是 `fsdp`、`activation_checkpointing`、`save_interval_unsharded`、`stop_at`。逐一核实它们到底出现在哪些文件里——这一步非常重要，它训练的是「对文档/直觉保持怀疑、只信源码」的习惯。

**参考结果**（差异清单，行号均可在源码中核对）：

| # | 设置（1B 行号） | 控制什么 | 大规模必要性 |
| --- | --- | --- | --- |
| 1 | `fsdp` 段：`sharding_strategy: SHARD_GRAD_OP`、`precision: mixed`（[L92-L95](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L92-L95)） | FSDP 分片策略与混合精度 | 1B 模型+优化器状态单卡放不下；梯度规约用 fp32 保数值稳定。tiny 用 DDP（[L41-L43](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L41-L43)） |
| 2 | `model.init_device: meta`（[L38](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L38)） | 参数在哪个设备上初始化 | FSDP 包装前不把整份参数物化进显存，见 4.2.3(a) |
| 3 | `sharded_checkpointer: olmo_core`（[L79](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L79)） | 分片检查点的实现选型 | 官方训练用的 olmo-core 检查点器；tiny 取默认 `torch_legacy` |
| 4 | `save_num_checkpoints_to_keep: 0`（[L78](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L78)） | 周期性普通分片检查点开关 | 关掉周期分片保存、只靠 ephemeral + unsharded，见 4.3.3(b) |
| 5 | `save_interval_ephemeral: 1000`（[L77](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L77)） | 临时分片检查点间隔 | 崩溃后最多损失 1000 步；只留最近一份，存储代价恒定 |
| 6 | `softmax_auxiliary_loss: true` + `auxiliary_loss_multiplier: 1e-5`（[L43-L44](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L43-L44)） | softmax z-loss | 数万亿 token 的长训练里抑制 logits 漂移、减少 loss spike |
| 7 | `fused_loss: true`（[L45](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L45)） | 融合交叉熵损失核 | 大 batch 下 logits 物化是显存大头，融合核直接省掉 |
| 8 | `scheduler.units: tokens`（含 `t_max: 5e12`，[L63-L65](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L63-L65)） | 学习率曲线以 token 为自变量 | 训练配方按 token 定义；步数会随集群规模/全局 batch 变化，token 数才能跨环境复现 |
| 9 | `max_duration: 4e12T`（[L86](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L86)） | 按 token 数结束训练 | tiny 是 `1ep`（[L79](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L79)）；token 数是预训练的「真实预算单位」 |
| 10 | `data.memmap_dtype: uint32`（[L240](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L240)） | token id 存储位宽 | dolma2 词表 100278 > uint16 上限 65535，不匹配直接坏数据 |
| 11 | `model.rope_theta: 500000`（[L18](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L18)） | RoPE 基频 | 4096 长上下文下的常用设置（tiny 取默认 10000） |
| 12 | `wandb.group: ${run_name}`（[L8](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L8)） | W&B 分组 | 多 seed/多阶段的实验归组管理 |

**步骤 4 的源码校对结论**（重要）：

- `fsdp`：✅ 确实在 1B/7B stage1 中（上表第 1 项），tiny 没有；
- `activation_checkpointing`：❌ **不在** 1B/7B stage1 配置中。它出现在退火/续训类配置里，例如 [configs/annealing/peteish7-anneal-from-477000-100B-moremath-dclm07-fw2-se-flan-google.yaml:L97](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/annealing/peteish7-anneal-from-477000-100B-moremath-dclm07-fw2-se-flan-google.yaml#L97)（`activation_checkpointing: one_in_four`），在 1B stage2 中则是被注释掉的选项（[configs/official-0425/OLMo2-1B-stage2-seed42.yaml:L98](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage2-seed42.yaml#L98)）。该字段用「以重算换显存」的方式让大模型能塞进显存（schema 见 [olmo/config.py:L1294-L1297](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1294-L1297)）；
- `save_interval_unsharded`：❌ 不是差异项——tiny 也有（[L74](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L74)，值为 5000）；
- `stop_at`：❌ 方向反了——tiny 反而有（[L80](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L80)，`406_934`），stage1 没有；官方 stage2 退火配置有（例如 [configs/official-1124/OLMo2-7B-stage2-seed42.yaml:L81](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-1124/OLMo2-7B-stage2-seed42.yaml#L81)，按「补多少 token」换算出步数）。

如果你在自己的对比中还发现了 `model.norm_after: true`（OLMo2 的归一化位置差异，属架构选择而非工程选项）或 7B 的 `mlp_hidden_size` 等，都是有效的额外发现，值得记进你的笔记。

## 6. 本讲小结

- `TrainConfig` 是「字段 → 组件」的合同：每个顶层键都是 [olmo/config.py:L948-L1315](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L948-L1315) 中的 dataclass 字段，加载即校验；读配置的方法是顺着字段找到 `cfg.xxx` 的消费代码。
- 批大小体系只需设置 `global_train_batch_size`（语义）和 `device_train_microbatch_size`（显存），`device_train_batch_size` 与 `device_train_grad_accum` 由入口自动推导（[scripts/train.py:L81-L83](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L81-L83)）。
- 官方 1B/7B 配置相对 tiny 多出的是**大规模工程选项**：FSDP 分片（`fsdp` + `init_device: meta`）、三层保存策略（`save_interval` / `save_interval_ephemeral` / `save_interval_unsharded` + `sharded_checkpointer`）、稳定性与效率（`softmax_auxiliary_loss`、`fused_loss`）、以 token 为单位的调度与时长（`scheduler.units: tokens`、`max_duration: ...T`）、数据位宽（`memmap_dtype: uint32`）。
- 保存体系有三个角色：普通分片（续训）、ephemeral 分片（只留最近一份的崩溃保护）、非分片（发布/评估）；**分片保存只在 FSDP 下生效**，DDP 只保存非分片（[olmo/train.py:L1262](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1262)、[L1296-L1306](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1296-L1306)）。
- 恢复体系是三级回退（本地 latest > 远端 latest > `load_path`）加保护性纠错；`reset_optimizer_state` 配合 `BoltOnWarmupScheduler` 支撑「loss spike 后重启」这类实战操作。
- **没写的字段和写了的字段同样重要**：`distributed_strategy` 默认是 `fsdp`，`save_interval` 默认是 1000——读配置必须同时读 schema 默认值。

## 7. 下一步学习建议

入门单元到这里就完成了。接下来三条路，按你的兴趣选：

1. **顺数据字段往下挖（第 2 单元）**：本讲只把 `data`、`tokenizer`、`evaluators` 当作「被 build_train_dataloader / build_evaluators 消费的黑盒」，第 2 单元会拆开它们——MemMapDataset 如何按 `chunk_size` 切分 token 数组、IterableDataset 如何做可复现的打乱与分片。
2. **顺模型字段往下挖（第 3 单元）**：`model` 段里的 `rope`、`layer_norm_type: rms`、`block_type`、`norm_after` 等字段如何在 `OLMo` 类里逐个变成子模块，参数量公式（4.2.4）中的每一项对应哪些权重。
3. **顺保存字段往下挖（第 6 单元）**：本讲看到了保存的「编排层」，第 6 单元深入 `Checkpointer` 的实现——分片检查点如何在多进程间协调写出、`unshard` 工具如何把分片合并成完整权重。

在此之前，建议做一件事巩固本讲：打开 [configs/official-1124/OLMo2-7B-stage2-seed42.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-1124/OLMo2-7B-stage2-seed42.yaml)，不看任何资料，逐段说出每个键的作用和消费位置，然后对照本讲检查——能全说对，就说明 `TrainConfig` 已经真正装进你的脑子了。
