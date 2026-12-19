# 跑通第一个训练：tiny 配置实战

## 1. 本讲目标

学完本讲，你应该能够：

1. 用两种方式启动 OLMo 训练：多 GPU 集群上的 `torchrun`，以及 Mac（MPS）/纯 CPU 单机上的 `python` 直启。
2. 说清楚一条命令行参数（如 `--model.n_layers=2`）从「字符串」变成「配置对象字段」的完整链路。
3. 对照 `configs/tiny/OLMo-20M.yaml` 说出 `model` / `optimizer` / `scheduler` / `data` / `evaluators` 等每个配置段的作用，并指出它们在 `scripts/train.py` 的 `main()` 中被哪一步代码消费。
4. 理解 `--dry_run=true` 的价值：不真正训练，也能把整条「装配流水线」走一遍。

## 2. 前置知识

本讲需要一点分布式训练的基本概念，我们用最通俗的方式先补齐。

- **多卡训练 = 多个进程**。用 8 张 GPU 训练时，PyTorch 会启动 8 个独立的 Python 进程，每个进程负责一张卡。这 8 个进程需要互相通信（比如同步梯度），这套通信机制叫做**进程组**（process group）。
- **rank / world_size / local rank**：
  - `rank`：进程的全局编号（0 到 world_size-1）。习惯上 rank 0 是「主进程」，负责写文件、打日志。
  - `world_size`：进程总数（通常等于 GPU 总数）。
  - `local_rank`：进程在单台机器内的编号（一台 8 卡机器上，local_rank 是 0~7）。
- **通信后端 NCCL 与 gloo**：NCCL 是 NVIDIA GPU 专用的通信库，速度快但只支持 NVIDIA 卡；gloo 是通用后端，CPU 和 Apple 芯片也能用。OLMo 会根据硬件自动选择。
- **torchrun**：PyTorch 官方的分布式启动器。它负责在每张卡上拉起一个进程，并自动注入 `RANK`、`WORLD_SIZE`、`MASTER_ADDR`、`MASTER_PORT` 等环境变量，让各进程能互相找到彼此。
- **MPS**：Metal Performance Shaders，Apple 芯片上的 GPU 加速后端。PyTorch 2.5 起，OLMo 在 Mac 上可以用 MPS 训练。
- **dotlist**：OmegaConf 库（一个配置管理库）的一种参数格式，形如 `model.n_layers=2` 的字符串列表，用「点」表达嵌套层级，用来在加载 YAML 之后追加覆盖。
- **dry run（演练）**：来自航天术语——不点火，但把发射流程从头到尾走一遍。OLMo 的 `dry_run` 配置项就是这个含义：完成所有组件的构建与自检，只跳过真正的训练循环。

## 3. 本讲源码地图

| 文件 | 作用 |
| --- | --- |
| [scripts/train.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py) | 训练总入口：初始化进程组、加载配置、按顺序装配所有组件，最后调用 `trainer.fit()` |
| [configs/tiny/OLMo-20M.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml) | 20M 参数小模型的官方完整训练配置，本讲的解剖样本 |
| [README.md](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/README.md) | 官方复现说明，给出 `torchrun` 与 Mac 两种启动命令 |
| [olmo/config.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py) | `BaseConfig.load`：YAML 加载与 dotlist 覆盖合并的实现 |
| [olmo/util.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py) | `clean_opt`（命令行参数清洗）、`prepare_cli_environment`（日志环境准备） |
| [olmo/train.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py) | `Trainer` 类，本讲只看它在入口中的组装与调用点，主循环留到单元 4 |
| [olmo/data/memmap_dataset.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/memmap_dataset.py) | 内存映射数据集，理解「S3 数据什么时候被访问」的关键 |

## 4. 核心概念与源码讲解

### 4.1 训练入口：main(cfg) 是一条装配流水线

#### 4.1.1 概念说明

`scripts/train.py` 只做一件事：**把一份配置（`TrainConfig`）变成一次训练**。

把 `main(cfg)` 想象成一条装配流水线：配置文件是「物料清单」，流水线按固定顺序把数据加载器、模型、优化器、调度器、评估器一个个装配到位，最后交给 `Trainer` 这个「总装车间」去跑。

为什么顺序是固定的？因为组件之间有严格的依赖关系：

- dataloader 需要知道每个进程分到多少 batch（由 world_size 推导）；
- 优化器需要模型参数已经初始化完成；
- `Trainer` 需要前面所有组件。

另外别忘了（前置知识里讲的）：多卡训练时这条流水线在**每个进程里各跑一遍**，所以关键节点上有 `barrier()`（内部调用 `torch.distributed.barrier()`）让所有进程等齐再走下一步，避免竞态——比如 rank 0 还在写配置文件时，其他进程已经开始读它了。

#### 4.1.2 核心流程

`main(cfg)` 的执行步骤总览（后续实践要用日志对照这些编号）：

```
main(cfg):                                     # scripts/train.py:54
    ①  校验 run_name 必填                        :56-57
    ②  barrier()，各进程对齐                     :67
    ③  选择设备：cuda / mps / cpu                :69-77
    ④  补全配置：每卡 batch、梯度累积数           :79-83
    ⑤  rank 0 把配置保存到 save_folder/config.yaml
       （dry_run 时跳过；已存在则需 save_overwrite）:94-108
    ⑥  初始化 W&B 监控（如配置）                 :112-124
    ⑦  设置随机种子                              :128-129
    ⑧  构建训练 dataloader                       :131-132
    ⑨  构建评估器 evaluators                     :134-135
    ⑩  构建模型 OLMo(cfg.model) → 可选 torch.compile
       → 激活检查点                              :138-152
    ⑪  按分布式策略包装：DDP / FSDP / Single      :154-226
    ⑫  构建优化器与学习率调度器                   :236-238
    ⑬  组装 Trainer（含全部组件）                 :249-261
    ⑭  （可选）try_load_latest_save 自动续训      :262-298
    ⑮  训练前 checkpoint 自检：先存一次再读一次
       （dry_run 时跳过）                        :300-344
    ⑯  （可选）从 load_path 恢复                 :351-367
    ⑰  dry_run=false → trainer.fit() 开始训练
       dry_run=true  → 只打印 "Dry run complete"  :374-379
```

#### 4.1.3 源码精读

**(1) 入口签名与 run_name 校验。** `run_name` 是这次运行的唯一标识，checkpoint、日志、W&B 记录都会挂在它名下，所以必须是第一道检查：

[scripts/train.py:54-57](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L54-L57) —— `main(cfg)` 的开头：若 `cfg.run_name` 为空立即抛出 `OLMoConfigurationError("--run_name is required")`。

**(2) 设备选择。** 优先 CUDA，其次 Apple MPS，最后退回 CPU：

[scripts/train.py:69-77](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L69-L77) —— 按硬件可用性把 `device` 设为 `cuda` / `mps` / `cpu`。注意 CUDA 分支还会调用 `torch.cuda.set_device(f"cuda:{get_local_rank()}")`，把当前进程绑定到对应的卡。

**(3) 配置补全——本段是「YAML 数字」变成「每卡实际数字」的地方。** YAML 里写的是**全局** batch（`global_train_batch_size`），而单卡程序只知道自己的份额，这里做换算：

[scripts/train.py:79-83](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L79-L83) —— 做两件事：把 `cfg.precision` 同步进 `cfg.model.precision`；计算

\[ \text{device\_train\_batch\_size} = \frac{\text{global\_train\_batch\_size}}{\text{world\_size}} \]

再由每卡 batch 除以**微批次**大小得到梯度累积步数：

\[ \text{device\_train\_grad\_accum} = \frac{\text{device\_train\_batch\_size}}{\text{device\_train\_microbatch\_size}} \]

以 tiny 配置为例：`global_train_batch_size=1024`，8 卡时每卡 \(1024 / 8 = 128\)，微批次 16，则梯度累积 \(128 / 16 = 8\)——即一个完整 step 由 8 次小 batch 的前后向叠加而成（细节在单元 4 展开）。而在单机 CPU 上运行时，每卡 batch 会变成 \(1024 / 1 = 1024\)，累积 64 次。

**(4) 保存配置文件（rank 0 专属）。** 把生效的完整配置写进 `save_folder/config.yaml`，让每次训练可以被精确复现：

[scripts/train.py:94-108](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L94-L108) —— 只在 rank 0 执行：`dry_run` 时跳过保存；目标文件已存在且未开 `save_overwrite` 时抛错并提示 `use --save_overwrite to overwrite`。另一个细节在 [scripts/train.py:95-98](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L95-L98)：只有当 `data.paths` 少于 50 个时才把配置全文打印到日志——tiny 配置有上千个数据路径，所以你**不会**在日志里看到配置全文。

**(5) W&B 监控。** [scripts/train.py:112-124](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L112-L124) —— 若 `cfg.wandb` 非空就调用 `wandb.init`，把配置（排除 wandb 段自身）作为初始参数上传。tiny 配置指定了 `project: olmo-tiny`。

**(6) 种子、dataloader 与评估器。**

[scripts/train.py:128-135](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L128-L135) —— `seed_all(cfg.seed)` 固定所有随机源保证可复现；接着 `build_train_dataloader(cfg)` 用 `cfg.data` 构建训练数据流，`build_evaluators(cfg, device)` 用 `cfg.evaluators` 构建评估器。**这是远端 S3 数据第一次被实际访问的地方**（见模块 4.2 的 data 段）。

**(7) 模型构建。**

[scripts/train.py:138-152](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L138-L152) —— `OLMo(cfg.model)` 按 `model` 配置段构建模型，随后打印总参数量与非嵌入参数量（tiny 约 2000 万）；若 `cfg.compile` 非空则逐 block 调用 `torch.compile`（要求 `block_group_size=1`）；再调用 `set_activation_checkpointing` 设置激活检查点策略（显存换计算）。

**(8) 分布式包装。** [scripts/train.py:154-226](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L154-L226) —— 按 `cfg.distributed_strategy` 三选一：DDP（[154-169 行](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L154-L169)，数据并行、梯度全量同步）、FSDP（[170-220 行](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L170-L220)，参数也切片到各卡）、`SingleAccelerator`（[221-226 行](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L221-L226)，单机训练的极简包装）。本讲只需知道「模型在这里被包了一层」，三种策略的取舍留给单元 5。

**(9) 优化器与调度器。** [scripts/train.py:236-238](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L236-L238) —— `build_optimizer(cfg, dist_model)` 读 `cfg.optimizer` 段，`build_scheduler(cfg)` 读 `cfg.scheduler` 段。

**(10) 组装 Trainer。**

[scripts/train.py:249-261](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L249-L261) —— 前面所有组件在这里汇聚成一个 `Trainer` 对象（`with` 语法保证结束时清理资源）。此后入口只负责「什么时候开始训练、从哪恢复训练」。

**(11) 训练前 checkpoint 自检。**

[scripts/train.py:300-344](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L300-L344) —— 非 dry_run 且没有 load_path 时，先保存一个「训练前 checkpoint」再立即恢复一次，提前验证保存链路（磁盘空间、权限）没问题——跑了几周训练却在保存时崩溃，是最不能接受的失败方式。

**(12) 收尾：fit 还是 dry run。**

[scripts/train.py:374-379](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L374-L379) —— `dry_run=false` 时调用 `trainer.fit()` 进入训练主循环（`Trainer.fit` 定义在 [olmo/train.py:1109](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1109)）；`dry_run=true` 时打印 `"Dry run complete"` 后直接结束。

#### 4.1.4 代码实践

**实践目标**：不真正训练，用 `--dry_run=true` 把整条装配线在本地走一遍，并把每条日志对应到 4.1.2 的步骤编号。

**操作步骤**：

1. 进入仓库根目录，确认已完成 u1-l1 的安装（`pip install -e .[all]`）。
2. 执行：

   ```bash
   python scripts/train.py configs/tiny/OLMo-20M.yaml --dry_run=true --save_overwrite=true
   ```

   （若本机没有配置 W&B 账号，可在命令末尾追加 ` --wandb=null` 跳过第 ⑥ 步的监控初始化。）

3. 把终端里出现的每一条日志（`log.info` 输出）抄下来，标注它对应 4.1.2 的第几步。

**需要观察的现象**：日志应大致按以下顺序出现（CPU 机器上）：

- `Multiprocessing start method set to 'spawn'`
- `Process group initialized`、`CLI environment prepared`（这两条在 `main()` 之前打印，见 4.3）
- `Device is CPU. Updating config...`（配置被自动改写，见 4.3）
- `Building model...`、`Total number of parameters: ...`
- 模型结构打印（`log.info(dist_model)`）
- `Dry run complete`

**预期结果**：能列出 5 条以上日志与步骤编号的对应关系。注意 `dry_run=true` 时**不会**出现 `Saving config to ...`、`Saving pre-train checkpoint...`、`Starting training...`——因为第 ⑤ ⑮ ⑰ 步都被跳过了；但第 ⑧ ⑨ ⑩ ⑪ ⑫ ⑬ 步仍然会真实执行。

**待本地验证**：你的机器上流程能走多远取决于环境。典型情况见 5. 综合实践中的「三种结局」分析。

#### 4.1.5 小练习与答案

**练习 1**：`main()` 为什么要多次调用 `barrier()`？去掉会怎样？

**答案**：`barrier()` 内部调用 `torch.distributed.barrier()`（见 [olmo/torch_util.py:101-103](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py#L101-L103)），让所有进程在此等待，直到全部到齐。去掉后可能出现竞态：rank 0 还在写 `config.yaml`，别的进程已经越过后面的步骤去读它，读到半截文件。

**练习 2**：`dry_run=true` 时，以下哪些步骤会被跳过？A. 保存 config.yaml；B. 构建 dataloader；C. 训练前 checkpoint 自检；D. 调用 trainer.fit()。

**答案**：A、C、D 被跳过（分别由 [train.py:99](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L99)、[train.py:300](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L300)、[train.py:374](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L374) 的 `if not cfg.dry_run` 守卫控制）；B 照常执行——这正是 dry run 的意义，用最小的代价验证「所有组件能否构建成功」。

**练习 3**：tiny 配置 `global_train_batch_size=1024`、`device_train_microbatch_size=16`，在 4 卡机器上每卡 batch 和梯度累积分别是多少？

**答案**：每卡 batch \(= 1024 / 4 = 256\)；梯度累积 \(= 256 / 16 = 16\)。换算发生在 [scripts/train.py:81-83](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L81-L83)。

### 4.2 tiny 配置：解剖一份完整的训练配置

#### 4.2.1 概念说明

[configs/tiny/OLMo-20M.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml) 是官方用来训练 OLMo-20M 小模型的**真实**配置，不是玩具示例。它麻雀虽小五脏俱全：一份训练需要的每个段落都在这里，结构与官方 1B/7B 大模型配置完全同构，只是模型尺寸缩小到 `d_model=256`、`n_layers=8`（约 2000 万参数），单机就能跑。

学习它的价值在于建立一条心智映射：**配置文件的每个顶层段 = 流水线上的一个组件**。读配置就是在读这次训练的「物料清单」。

#### 4.2.2 核心流程

配置段 → `main()` 中的消费点 → 最终组件 的映射总表（这是本讲最值得记住的一张表）：

| YAML 配置段 | main() 中的消费点 | 装配出的组件 |
| --- | --- | --- |
| `run_name` / `seed` / `dry_run`（1-3 行） | [train.py:56-57](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L56-L57) / [128](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L128) / [99, 374](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L374-L379) | 运行标识、随机种子、是否真训练 |
| `wandb`（5-7 行） | [train.py:112-124](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L112-L124) | 实验监控 |
| `model`（9-39 行） | [train.py:140](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L138-L143) 的 `OLMo(cfg.model)` | 模型结构 |
| `ddp`（41-43 行） | [train.py:154-169](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L154-L169) | DDP 包装参数 |
| `compile`（45 行） | [train.py:146-150](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L146-L150) | torch.compile 编译选项 |
| `optimizer`（47-57 行） | [train.py:237](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L236-L238) 的 `build_optimizer` | AdamW 优化器及参数分组 |
| `scheduler`（59-63 行） | [train.py:238](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L236-L238) 的 `build_scheduler` | cosine 预热学习率调度 |
| `tokenizer`（65-67 行） | dataloader/评估器构建内部（`Tokenizer.from_train_config`） | 分词器 |
| `save_folder` / `remote_save_folder` / `save_overwrite` / `save_interval_unsharded`（69-75 行） | [train.py:99-108](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L94-L108) 与 Trainer 保存逻辑 | checkpoint 保存位置与频率 |
| `load_path`（77 行） | [train.py:351-359](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L351-L359) | 断点续训入口 |
| `max_duration` / `stop_at` / `global_train_batch_size` / `device_train_microbatch_size`（79-82 行） | 批次换算 [train.py:81-83](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L81-L83)；时长控制进 `Trainer.fit` | 训练时长与批次形状 |
| `precision` / `distributed_strategy`（84-85 行） | [train.py:80](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L80) / [154-226](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L154-L226) | 混合精度、并行策略 |
| `max_grad_norm`（89 行） | Trainer 的 train_step（单元 4） | 梯度裁剪 |
| `speed_monitor` / `gen1_gc_interval`（87、92-93 行） | Trainer 内部 | 吞吐监控、周期性垃圾回收 |
| `eval_interval` / `eval_subset_num_batches` / `device_eval_batch_size` / `evaluators`（95-205 行） | [train.py:134-135](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L131-L135) 的 `build_evaluators` + Trainer 评估循环 | 困惑度与下游任务评估 |
| `data`（206 行起） | [train.py:132](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L131-L132) 的 `build_train_dataloader` | 训练数据 |

#### 4.2.3 源码精读

**(1) 元信息。** [configs/tiny/OLMo-20M.yaml:1-7](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L1-L7) —— `run_name: OLMo-20M`、`seed: 6198`、`dry_run: false`，以及 wandb 段（`name: ${run_name}` 是 YAML 插值，加载时自动替换成运行名）。

**(2) model 段。** [configs/tiny/OLMo-20M.yaml:9-39](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L9-L39) —— 定义模型结构：`d_model: 256`（隐藏维度）、`n_heads: 8`、`n_layers: 8`、`mlp_ratio: 8`、`rope: true`（旋转位置编码）、`flash_attention: true`、`block_type: sequential`、`layer_norm_type: rms`、`activation_type: swiglu`、`vocab_size: 50280`（词表 50280，嵌入矩阵 50304——略大于词表是有意为之的硬件对齐设计，单元 3 详讲）。注意 `init_device: cuda`（36 行）——在 Mac/CPU 上运行时它会被入口自动改写，见模块 4.3。

**(3) optimizer / scheduler / tokenizer 段。**

- [configs/tiny/OLMo-20M.yaml:47-57](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L47-L57) —— AdamW：`learning_rate: 6.0e-4`、`weight_decay: 0.1`、`betas: [0.9, 0.95]`，以及两个权重衰减分组开关。
- [configs/tiny/OLMo-20M.yaml:59-63](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L59-L63) —— `cosine_with_warmup` 调度：前 5000 步从 `warmup_min_lr` 线性升到 `learning_rate`，之后按余弦曲线衰减到 `learning_rate * alpha_f`（即 10%）。
- [configs/tiny/OLMo-20M.yaml:65-67](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L65-L67) —— 分词器标识：指向 `olmo_data` 包内置的词表文件（u1-l2 介绍过它的分发机制），`truncate_direction: right` 表示超长时从右侧截断。

**(4) 保存与恢复段。** [configs/tiny/OLMo-20M.yaml:69-77](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L69-L77) —— `save_folder` 是本地保存目录；`remote_save_folder` 是 S3 上的备份目录；`save_overwrite: false` 表示不允许覆盖旧运行；`save_interval_unsharded: 5000` 每 5000 步存一份**完整**（非分片）checkpoint；`load_path: null` 本次不从任何 checkpoint 恢复。

**(5) 时长与批次段。** [configs/tiny/OLMo-20M.yaml:79-85](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L79-L85) —— `max_duration: 1ep` 表示训练一个 epoch（`max_duration` 也接受纯数字「步数」或 `"4001T"` 式的「token 数」，换算逻辑在 [olmo/train.py:261-279](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L261-L279) 的 `max_steps` 属性，单元 4 展开）；`stop_at: 406_934` 是硬性停止步数（字段含义见 [olmo/config.py:1284-1286](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1284-L1286)，`fit()` 里若未设置会默认取 `max_steps + 10`，见 [olmo/train.py:1115-1116](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1115-L1116)）；`precision: amp_bf16` 用 bfloat16 自动混合精度；`distributed_strategy: ddp`。

**(6) evaluators 段。** [configs/tiny/OLMo-20M.yaml:98-125](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L98-L125) —— 评估器列表，第一个 `all-small-ppl-validation` 不写 `type` 即默认困惑度（lm）评估，`data.datasets` 里挂了 11 个已 tokenize 好的 `.npy` 验证集；之后是一长串 `type: downstream` 的下游多选题任务（piqa、hellaswag、mmlu 系列等，单元 8 详讲）。配合 [configs/tiny/OLMo-20M.yaml:95-97](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L95-L97) 的 `eval_interval: 5000`——每 5000 步跑一轮评估。

**(7) data 段。** [configs/tiny/OLMo-20M.yaml:206-218](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L206-L218) —— `num_workers: 32`、`drop_last: true`、`instance_filter`（按 n-gram 重复度过滤实例），`paths` 从 218 行起列了**约一千个** `.npy` 文件（整个文件 1269 行中大部分是这些路径），全部是 `s3://ai2-llm/...` 形式的远端地址——这正是单机 dry run 会在第 ⑧ 步（`build_train_dataloader`）碰到网络问题的根源。README 也特别提醒大尺度复现时应把数据下载到本地并改写路径（[README.md:83-85](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/README.md#L83-L85)）。

#### 4.2.4 代码实践

**实践目标**：验证 4.2.2 映射表中三行「main() 中找不到直接消费点」的配置（`gen1_gc_interval`、`speed_monitor`、`data.instance_filter`），用 Grep 找到它们真正的消费者。

**操作步骤**：

1. 在仓库根目录执行 `grep -rn "gen1_gc_interval" olmo/`（或用编辑器全局搜索），找到它在 `olmo/` 里被读取的位置。
2. 同样搜索 `speed_monitor` 与 `instance_filter`。

**需要观察的现象**：`gen1_gc_interval` 在训练主循环里被读取（每个 step 按周期触发一次特殊的垃圾回收，缓解显存碎片）；`speed_monitor` 被 `Trainer` 用于统计吞吐；`instance_filter` 在数据集构建时用来按 n-gram 重复度丢弃实例。

**预期结果**：你会得到一个结论——映射表中「main() 消费点」一列只覆盖入口直接读到的字段，其余字段会**原封不动地随 `cfg` 传入下层组件**（`Trainer`、dataloader、数据集），由各组件自行读取。这正是「一份配置贯穿全链路」的设计。

**待本地验证**：若你愿意进一步，可把 `gen1_gc_interval` 临时改成 `null` 对比一次 dry run 的日志差异（该配置只影响训练循环中的 GC 行为，dry run 下差异应当极小）。

#### 4.2.5 小练习与答案

**练习 1**：tiny 配置里 `max_duration: 1ep` 和 `stop_at: 406_934` 都与「何时停」有关，它们是什么关系？

**答案**：`max_duration` 决定「计划训练多久」——`1ep` 会被换算成 `1 × 每个 epoch 的批次数`（见 [olmo/train.py:272-274](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L272-L274)），同时它是学习率调度器的时间轴；`stop_at` 是循环里 `global_step >= stop_at` 的硬性退出条件（[olmo/train.py:1332-1333](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1332-L1333)）。两者相当于「课表」和「下课铃」。

**练习 2**：为什么 `device_eval_batch_size` 写成 `${device_train_microbatch_size}` 而不是直接写 16？

**答案**：这是 YAML 插值——引用同一文件中前面定义过的字段值（[configs/tiny/OLMo-20M.yaml:97](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L82-L97)）。好处是改一处（训练微批次）评估批次自动跟随，不会出现两边不一致。

**练习 3**：`save_folder` 与 `remote_save_folder` 有什么区别？哪个在 dry run 中完全用不到？

**答案**：`save_folder` 是本地磁盘目录（config.yaml、checkpoint 先写到这里），`remote_save_folder` 是远端 S3 备份目录（[configs/tiny/OLMo-20M.yaml:69-70](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L69-L70)）。dry run 既不保存 config 也不保存 checkpoint，所以两个都用不到；但注意 wandb 目录会建在 `save_folder` 下面（[scripts/train.py:114-115](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L112-L115)）。

### 4.3 启动方式：torchrun、python 与平台自适应

#### 4.3.1 概念说明

同一份 `scripts/train.py`，两种启动姿势，对应两种硬件场景：

| 启动方式 | 命令 | 适用场景 | 通信后端 | 进程模型 |
| --- | --- | --- | --- | --- |
| `torchrun` | `torchrun --nproc_per_node=8 scripts/train.py <config>` | 多 GPU 服务器（NVIDIA） | NCCL | 每卡一个进程，由 torchrun 拉起并注入分布式环境变量 |
| `python` 直启 | `python scripts/train.py <config>` | Mac（MPS）/ 纯 CPU 单机 | gloo | 单进程，脚本自己补默认环境变量 |

关键设计：**配置文件不需要为不同硬件改一个字**。`__main__` 块里的设备探测会在加载配置后自动改写两个关键字段——Mac 上把 `model.init_device` 改成 `mps`、`distributed_strategy` 改成 `single`；CPU 上同理改成 `cpu` / `single`。这就是为什么 tiny 配置里明明写着 `init_device: cuda` 和 `distributed_strategy: ddp`，在 Mac 上照样能跑。

#### 4.3.2 核心流程

`__main__` 块（配置加载之前的部分）的决策流程：

```
__main__:                                        # scripts/train.py:382
    设多进程启动方式为 spawn                        :384
    if 有 CUDA:                                    :388-399
        set_device(cuda:{local_rank})
        init_process_group(backend="nccl")        ← torchrun 场景
    elif 有 MPS:                                   :400-409
        若缺 RANK/WORLD_SIZE/MASTER_ADDR/MASTER_PORT 则补默认值（单进程）
        init_process_group(backend="gloo")          ← python 直启场景
    else（CPU）:                                    :411-412
        init_process_group(backend="gloo")
    prepare_cli_environment()                      # 日志/异常钩子环境
    add_cached_path_clients()                      # 注册 weka 等远端存储协议
    解析 argv: 第 1 个参数 = YAML 路径，其余 = 覆盖项 :421-426
    cfg = TrainConfig.load(yaml, [clean_opt(s) for s in 覆盖项])
    if MPS: cfg.model.init_device="mps"; cfg.distributed_strategy="single" :427-430
    if CPU: cfg.model.init_device="cpu"; cfg.distributed_strategy="single" :432-435
    main(cfg)                                      :436
```

#### 4.3.3 源码精读

**(1) 三个后端分支。**

[scripts/train.py:388-412](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L388-L412) —— CUDA 分支用 NCCL 初始化进程组（`torchrun` 已注入环境变量）；MPS 分支用 `os.getenv("RANK")` 检查环境变量是否存在、不存在则补上 `RANK=0`、`WORLD_SIZE=1`、`MASTER_ADDR=0.0.0.0`、`MASTER_PORT=24501`，用 gloo 初始化**单进程**进程组；CPU 分支直接 gloo。这解释了「为什么 Mac 上用 `python` 就够」——脚本自己把单进程分布式环境搭好了，不需要外部启动器。

**(2) 环境准备与参数解析。**

[scripts/train.py:416-426](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L416-L426) —— `prepare_cli_environment()` 配置日志（默认只让 rank 0 打日志）与异常钩子（实现在 [olmo/util.py:204-211](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L204-L211)）；`sys.argv[1]` 必须是 YAML 路径否则抛 `OLMoCliError` 并打印用法；每个覆盖参数先经 `clean_opt` 清洗再交给 `TrainConfig.load`。

**(3) 平台自适应的配置改写。**

[scripts/train.py:427-435](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L427-L435) —— MPS 可用时打印 `Device is MPS. Updating config...` 并改写 `init_device` 与 `distributed_strategy`；CPU 同理。日志里的这两行就是你观察「配置被自动改写」的直接证据。

**(4) 命令行覆盖的两站式链路。**

第一站，参数清洗：[olmo/util.py:214-219](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L214-L219) ——

```python
def clean_opt(arg: str) -> str:
    if "=" not in arg:
        arg = f"{arg}=True"
    name, val = arg.split("=", 1)
    name = name.strip("-").replace("-", "_")
    return f"{name}={val}"
```

它做三件事：裸开关（如 `--save_overwrite`）补成 `save_overwrite=True`；剥掉前导 `--`；把名字里的连字符换成下划线（**只动名字，不动值**）。

第二站，dotlist 合并：[olmo/config.py:128-148](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L128-L148) —— `BaseConfig.load` 先把 YAML 与结构化 schema 合并（获得类型校验与默认值），再执行 `conf = om.merge(conf, om.from_dotlist(overrides))`，把命令行覆盖逐字段盖上去，最后转回 Python 对象。所以三种写法：`--setting=value`（顶层）、`--setting.subsetting=value`（嵌套）、`--flag`（布尔开关）统一在这一条链路上生效。

**(5) README 中的官方命令。**

- [README.md:65-69](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/README.md#L65-L69) —— 集群复现命令：`torchrun --nproc_per_node=8 scripts/train.py {path_to_train_config}`。
- [README.md:76-81](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/README.md#L76-L81) —— 覆盖示例：`--setting1=value --setting2=value --setting3.subsetting1=value`。
- [README.md:87-95](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/README.md#L87-L95) —— Mac 直启示例 `python scripts/train.py configs/tiny/OLMo-20M.yaml --save_overwrite`，并注明需要 PyTorch 2.5.x。

#### 4.3.4 代码实践

**实践目标**：不启动训练，只用纯 Python 验证「命令行覆盖 → 配置对象」链路的每一站。

**操作步骤**：

1. 在仓库根目录新建临时脚本（**示例代码**，非项目自带，建议放在 `/tmp` 下）：

   ```python
   # /tmp/override_demo.py —— 示例代码
   from olmo.util import clean_opt

   # 第一站：模拟命令行参数的清洗
   print(clean_opt("--save_overwrite"))        # 裸开关
   print(clean_opt("--model.n-layers=2"))      # 带连字符的嵌套设置
   print(clean_opt("--wandb=null"))            # null 值

   # 第二站：模拟 train.py:426 的加载调用
   from olmo.config import TrainConfig
   cfg = TrainConfig.load(
       "configs/tiny/OLMo-20M.yaml",
       ["model.n_layers=2", "dry_run=true"],
   )
   print(cfg.model.n_layers)   # 应为 2（被覆盖）
   print(cfg.model.d_model)    # 应保持 YAML 中的 256
   print(cfg.dry_run)          # 应为 True
   ```

2. 运行：`python /tmp/override_demo.py`。

**需要观察的现象**：前三行输出 `save_overwrite=True`、`model.n_layers=2`、`wandb=null`——注意连字符被替换成了下划线，而值里的 `null` 原样保留，之后由 OmegaConf 解析为 Python `None`；后三行验证覆盖生效且未覆盖字段保持 YAML 原值。

**预期结果**：依次输出 `save_overwrite=True` / `model.n_layers=2` / `wandb=null` / `2` / `256` / `True`。此实验全程不访问网络（tiny 配置中的 S3 路径只是普通字符串字段，加载阶段不校验其存在性）。

**待本地验证**：`--wandb=null` 这种写法在 `train.py` 实跑中能否如预期关闭 W&B 初始化，请在综合实践中一并验证。

#### 4.3.5 小练习与答案

**练习 1**：README 让 Mac 用户用 `python` 而不是 `torchrun`，脚本是怎么做到「不依赖启动器也能初始化进程组」的？

**答案**：见 [scripts/train.py:400-409](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L400-L409)：MPS 分支检测到 `RANK` 等环境变量缺失时，自动补上单进程默认值（`RANK=0`、`WORLD_SIZE=1`、`MASTER_ADDR=0.0.0.0`、`MASTER_PORT=24501`），再用 gloo 后端初始化进程组。`torchrun` 的本职工作（注入这些环境变量）由脚本自己完成了。

**练习 2**：`--dry_run` 和 `--dry_run=true` 有区别吗？

**答案**：没有。前者没有 `=`，`clean_opt` 把它补成 `dry_run=True`（[olmo/util.py:215-216](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L214-L219)），与后者最终合并结果一致。README 的 Mac 示例用裸开关 `--save_overwrite` 就是这个机制。

**练习 3**：如果在 Mac 上运行 tiny 配置，`distributed_strategy: ddp`（YAML 中写死）会不会导致报错？

**答案**：不会。[scripts/train.py:427-430](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L427-L430) 在配置加载后、`main()` 之前把 `cfg.distributed_strategy` 改写为 `single`（同时 `init_device` 改为 `mps`），随后 `main()` 走 [221-226 行](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L221-L226)的 `SingleAccelerator` 分支。所以 YAML 的 `ddp` 在 Mac 上实际不生效。

## 5. 综合实践

本讲的综合实践就是规格中的主任务，分两部分完成。

**任务：把 tiny 配置「钉」在 main() 流水线上，再实跑一次 dry run。**

**Part A（源码标注）**：打开 `scripts/train.py` 与 `configs/tiny/OLMo-20M.yaml` 两个窗口，对照 4.1.2 的步骤清单与 4.2.2 的映射表，亲手为每个配置段标注消费行号；重点确认三处：`model` 段（第 ⑩ 步）、`optimizer`/`scheduler` 段（第 ⑫ 步）、`data` 段（第 ⑧ 步）。

**Part B（实跑 dry run）**：执行

```bash
python scripts/train.py configs/tiny/OLMo-20M.yaml --dry_run=true --save_overwrite=true
```

**需要观察与记录的现象**——你的运行会以三种结局之一收场，每种都对应流水线上的一个确定位置：

1. **卡在/报错于 W&B**（日志停在 `wandb` 相关输出，出现在 `Building model...` 之前）：发生在第 ⑥ 步 [scripts/train.py:112-124](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L112-L124)。追加 ` --wandb=null` 重试。
2. **报错涉及 S3/网络/凭证**（栈信息里出现 `s3`、`boto` 或 `cached_path`，且发生在 `Building model...` 之前）：发生在第 ⑧ 步 `build_train_dataloader(cfg)`（[scripts/train.py:131-132](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L131-L132)）——`MemMapDataset` 需要访问 S3 上的 `.npy` 文件以读取数据布局（其 `offsets` 属性会创建 S3 客户端，见 [olmo/data/memmap_dataset.py:101-116](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/memmap_dataset.py#L101-L116)），本机无法访问 `ai2-llm` 桶时即在此失败。这**不是 bug**，是数据在远端的必然结果；单元 2 会教你用 `scripts/prepare_memmap_dataset.py` 造本地数据来替换这些路径。
3. **看到 `Dry run complete`**：第 ⑩~⑬ 步全部走通。请记录日志中的 `Total number of parameters`（tiny 模型约 2000 万），并对照模型结构打印认识 `wte`（词嵌入）、`blocks`（8 个 transformer block）、`ln_f`、`ff_out`（输出层）这几个模块名——单元 3 将逐个解剖它们。

**预期成果**：无论哪种结局，你都应该交出两样东西——(1) 一份「日志行 → 步骤编号」对照记录；(2) 一句话结论说明这次运行停在了流水线的第几步、为什么。这正是排查任何 OLMo 训练问题的基本功：先定位「入口流程的哪一步」，再谈具体错误。

**待本地验证**：具体结局取决于本机的 wandb 登录状态、网络与 AWS 凭证，无法在讲义中预判，请以实际运行结果为准。

## 6. 本讲小结

- `scripts/train.py` 的 `main(cfg)` 是一条**固定顺序的装配流水线**：校验配置 → 选设备 → 补全批次参数 → 保存配置 → W&B → 种子 → dataloader → 评估器 → 模型 → 分布式包装 → 优化器/调度器 → Trainer →（checkpoint 自检）→ `fit()`。
- 配置段与组件一一对应：`model` 段喂给 `OLMo(cfg.model)`，`optimizer`/`scheduler` 段喂给 `build_optimizer`/`build_scheduler`，`data` 段喂给 `build_train_dataloader`，`evaluators` 段喂给 `build_evaluators`；部分段（如 `max_grad_norm`）不在入口消费而是随 `cfg` 深入下层组件。
- YAML 里写的是**全局** batch：每卡 batch \(= \text{global batch} / \text{world\_size}\)，梯度累积 \(= \text{每卡 batch} / \text{microbatch}\)，换算在 [scripts/train.py:81-83](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L81-L83)。
- 两种启动方式：多卡 `torchrun`（NCCL），Mac/CPU 单机 `python` 直启（gloo，脚本自动补单进程环境变量并改写 `init_device` 与 `distributed_strategy`）。
- 命令行覆盖链路：`clean_opt` 清洗（裸开关补 `=True`、连字符转下划线）→ `om.from_dotlist` → 与 YAML 合并，因此 `--setting.sub=value` 可以盖掉任意嵌套字段。
- `--dry_run=true` 是免费的体检：跳过配置保存、checkpoint 自检与 `fit()`，但完整执行 dataloader/评估器/模型/优化器构建，任何组件问题都会提前暴露。

## 7. 下一步学习建议

- **下一讲（u1-l4）**：配置系统 `BaseConfig` 与 OmegaConf。本讲你只看到了 `om.merge` 一行，下一讲将展开 `TrainConfig.load` 背后的结构化 schema 校验、`path.glob` 等 resolver，以及 `scripts/init_config.py` 这个生成配置的脚手架。
- **补一个本地可跑的数据集**：如果你想在单机真正跑几步训练（而不是 dry run），先预读 [scripts/prepare_memmap_dataset.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py) 的脚本文档，单元 2（u2-l3）会用它把 `test_fixtures/` 里的样例文本变成本地 `.npy`，替换 tiny 配置的 S3 路径。
- **带着问题读单元 3**：综合实践中打印出的模型结构（`wte`、`blocks`、`ln_f`、`ff_out`）就是单元 3 的解剖对象，届时回看那份日志会更有感觉。
