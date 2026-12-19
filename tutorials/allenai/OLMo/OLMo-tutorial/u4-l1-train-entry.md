# u4-l1 训练入口 scripts/train.py 全景

> 承接：[u1-l3 跑通第一个训练：tiny 配置实战](u1-l3-run-tiny-training.md)（入口的整体感知、torchrun/python 启动方式）、[u2-l4 IterableDataset 与分布式数据加载](u2-l4-iterable-dataloader.md)（dataloader 装配线）、[u3-l1 OLMo 模型总体解剖](u3-l1-olmo-model-anatomy.md)（OLMo 构建与 `init_device`）。本讲不再重复这些内容，而是把 `scripts/train.py` 从第 1 行读到第 436 行，把入口的**装配流水线**逐段吃透。

## 1. 本讲目标

学完本讲，你应该能够：

1. 说出 `__main__` 启动段如何按 CUDA / MPS / CPU 三种环境选择通信后端（nccl / gloo）并初始化进程组，以及 MPS 分支为什么要手工补齐 `RANK`、`WORLD_SIZE` 等环境变量。
2. 手工推导 `device_train_batch_size` 与 `device_train_grad_accum`，理解「全局批大小 → 每卡批大小 → 微批次」的两级换算发生在源码的哪两行。
3. 画出「构建 OLMo → 逐 block `torch.compile` → 设置激活检查点 → DDP/FSDP/Single 三选一包装 → `reset_parameters` → 构建优化器与调度器」这条装配线的先后顺序，并能解释为什么顺序不能乱。
4. 说明 `Trainer` 是如何被组装起来的、训练前的 checkpoint 预保存自检解决什么工程问题，以及 `try_load_latest_save` 的三级回退逻辑。

## 2. 前置知识

本讲只要求如下概念有直觉层面的理解（细节均已在前置讲义展开）：

- **进程组（process group）与后端（backend）**：分布式训练中，多个进程通过一个通信后端互联。`nccl` 是 NVIDIA 的高性能 GPU 通信库（只支持 CUDA 张量），`gloo` 支持 CPU 张量，也能用于 MPS。`torchrun` 启动器会为每个进程注入 `RANK`（全局编号）、`LOCAL_RANK`（节点内编号）、`WORLD_SIZE`（总进程数）、`MASTER_ADDR`/`MASTER_PORT`（会合地址）等环境变量（见 u1-l3）。
- **DDP / FSDP / Single 三种包装**：
  - **DDP**（DistributedDataParallel）：每个进程持有**完整**模型副本，反向传播后同步梯度；
  - **FSDP**（FullyShardedDataParallel）：每个进程只持有模型参数的**分片**，计算时临时聚合，显存占用随进程数线性下降——这是 OLMo 官方配置的默认策略；
  - **Single**：单进程「无分布式」模式，用一个几乎什么都不做的包装类统一接口。
- **微批次与梯度累积**：受显存限制，每卡一次前向只装得下 `device_train_microbatch_size` 个样本，需要把每卡的批再切成若干微批次，各自前向/反向、梯度累加，最后一次性更新参数（细节在 u1-l5 已讲，公式本讲复述）。
- **激活检查点（activation checkpointing）**：训练时丢弃中间激活、反向时按需重算，用时间换显存；策略（每几层重算一次等）在 u3-l6 已讲，本讲只关心它在装配线上的位置。
- **`init_device: meta`**：模型先在「meta 设备」上搭空壳（不分配真实显存），参数稍后再物化——这是 FSDP 大模型训练省显存的关键（u3-l1 已讲）。
- **dotlist 覆盖**：命令行 `--setting.sub=value` 经 `clean_opt` 清洗后合并进 YAML 配置（u1-l4 已讲）。

一个贯穿全讲的视角：**`main(cfg)` 是一条固定顺序的装配流水线**——配置校验 → 环境适配 → 数据 → 评估器 → 模型 → 分布式包装 → 优化器 → Trainer。你不需要记住每一行，但顺序本身（尤其是「谁在谁之前」）就是本讲的知识主体。

## 3. 本讲源码地图

| 文件 | 作用 | 本讲关注点 |
| --- | --- | --- |
| [scripts/train.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py) | 训练总入口（全文件共 436 行） | 逐段精读 |
| [olmo/torch_util.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py) | 分布式小工具箱 | `seed_all`、`barrier`、rank 读取函数、`peak_gpu_memory`、`SingleAccelerator` |
| [olmo/util.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py) | CLI 环境与存储工具 | `clean_opt`、`prepare_cli_environment`、`find_latest_checkpoint`、`add_cached_path_clients` |
| [olmo/config.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py) | 配置 schema | `DistributedStrategy` 枚举、批大小三字段的「自动计算」约定 |
| [olmo/train.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py) | Trainer 类 | 类字段、上下文管理器、`fit`/`save_checkpoint`/`restore_checkpoint` 的位置 |
| [olmo/optim.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py) | 优化器/调度器 | `build_optimizer`、`build_scheduler` 两个工厂的调用位置 |
| [olmo/model.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py) | OLMo 模型 | `set_activation_checkpointing`、`get_fsdp_wrap_policy` |
| [olmo/data/__init__.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py) | dataloader 装配线 | `build_train_dataloader` 的副作用（创建 work_dir） |
| [olmo/eval/__init__.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/eval/__init__.py) | evaluator 装配线 | `build_evaluators` 在流水线上的位置 |
| [configs/tiny/OLMo-20M.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml) | 约 2000 万参数的官方小配置 | 批大小、precision、distributed_strategy 等字段的取值 |

## 4. 核心概念与源码讲解

### 4.1 模块一：`__main__` 启动段——后端选择与进程组初始化

#### 4.1.1 概念说明

`scripts/train.py` 既是「配置文件到训练」的唯一官方入口，也是一份**环境自适应脚本**：同一份代码要能在 8 卡 GPU 集群（`torchrun` + NCCL）、Mac Apple Silicon（MPS 后端、`python` 直启）和纯 CPU 机器上跑起来。环境差异全部集中消化在 `__main__` 段（第 382-436 行）里，`main(cfg)` 看到的已经是一份「按当前机器改写过的」配置。

这个模块解决三个问题：

1. **选通信后端**：GPU 用 `nccl`，MPS/CPU 用 `gloo`；
2. **补环境变量**：`torchrun` 会注入 `RANK`/`WORLD_SIZE` 等，但 Mac 上官方建议 `python` 直启（见 [README.md:L87-L95](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/README.md#L87-L95)），此时没人帮你注入，MPS 分支就自己补；
3. **配置适配**：MPS/CPU 环境下把 `init_device` 与 `distributed_strategy` 强制改写为 `cpu`/`mps` + `single`，让后面的包装分支自动落到 `SingleAccelerator`。

#### 4.1.2 核心流程

`__main__` 段的执行流程（行号为 [scripts/train.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py) 中的实际行号）：

```text
__main__ 启动段（L382-436）
├─ 1. mp.set_start_method("spawn")            # L383-387
├─ 2. 按 CUDA / MPS / CPU 三选一：
│    ├─ 有 CUDA → set_device(cuda:LOCAL_RANK) → init_process_group("nccl", device_id=...)   # L388-399
│    ├─ 有 MPS  → 补 RANK/WORLD_SIZE/MASTER_ADDR/MASTER_PORT → init_process_group("gloo")  # L400-409
│    └─ 都没有  → init_process_group("gloo")                                                 # L411-412
├─ 3. prepare_cli_environment()               # L416：配置日志系统、异常钩子、警告过滤
├─ 4. add_cached_path_clients()               # L419：给 cached_path 注册 weka:// 支持
├─ 5. 解析 argv → TrainConfig.load(yaml, 命令行 dotlist)   # L421-426
├─ 6. 设备适配改写配置：
│    ├─ MPS → init_device="mps"、distributed_strategy="single"   # L427-430
│    └─ CPU → init_device="cpu"、distributed_strategy="single"   # L432-435
└─ 7. main(cfg)                               # L436
```

#### 4.1.3 源码精读

**(1) spawn 启动方法。** 文件开头就把多进程启动方法设为 `spawn`（重新起干净进程，而不是 `fork` 复制父进程），因为 CUDA 不支持 `fork` 后在子进程里再用 CUDA 上下文：

- [scripts/train.py:L382-L387](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L382-L387)：尝试 `mp.set_start_method("spawn", force=True)` 并打印启动方法。注意文件第一行的文档字符串 [scripts/train.py:L1](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L1)「Run this script with 'torchrun'.」——这是给多 GPU 用户的第一条指引。

**(2) CUDA 分支：nccl 后端。** 先按 `LOCAL_RANK` 把当前进程绑定到对应 GPU（防止所有进程都挤到 0 号卡上占显存），再初始化进程组：

- [scripts/train.py:L388-L399](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L388-L399)：`torch.cuda.set_device(f"cuda:{get_local_rank()}")` 后调用 `dist.init_process_group(backend="nccl", timeout=timedelta(minutes=30), device_id=torch.device(device_as_string))`。行内注释点明了提前 set_device 的原因：防止 0 号 GPU 被别的进程创建的张量占满。`device_id` 参数把进程组绑定到当前 GPU，使 NCCL 通信器可以提前在该设备上完成初始化，而不必等第一次集合通信才懒初始化。这两个环境变量 `RANK`/`LOCAL_RANK` 由 `torchrun` 注入。

**(3) MPS 分支：gloo 后端 + 手工补环境变量。** Mac 上没有 `torchrun` 也能跑（README 推荐直接 `python`），但 `env://` 会合方式依赖环境变量，于是这个分支逐个补上缺省值：

- [scripts/train.py:L400-L409](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L400-L409)：仅当 `RANK`、`WORLD_SIZE`、`MASTER_ADDR`、`MASTER_PORT` 不存在时分别补 `"0"`、`"1"`、`"0.0.0.0"`、`"24501"`（用 `os.getenv` 判空而不是覆盖，说明它也兼容 `torchrun` 启动的情况），然后 `dist.init_process_group(backend="gloo", ...)`。gloo 支持 CPU/MPS 张量，nccl 不支持 MPS，这就是后端三选一的根本原因。

**(4) CPU 分支。** 两者皆不可用时直接用 gloo：

- [scripts/train.py:L411-L412](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L411-L412)：`dist.init_process_group(backend="gloo", timeout=timedelta(minutes=30))`。注意：**CPU 分支没有像 MPS 分支那样补环境变量**。README 的「python 直启」示例针对的是 Mac（走 MPS 分支）；在纯 CPU 的 Linux 机器上用 `python` 裸启时，若报缺少 `MASTER_ADDR`/`RANK` 等环境变量，改用 `torchrun --nproc_per_node=1 scripts/train.py ...` 即可（torchrun 会注入全部所需变量）。该差异的具体报错行为依赖 PyTorch 版本，**待本地验证**（见 4.1.4 实践的第二步）。

**(5) 日志系统初始化的时机——一个容易踩的坑。**

- [scripts/train.py:L414-L417](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L414-L417)：先 `log.info("Process group initialized")`，**然后**才调用 `prepare_cli_environment()`。而日志系统正是在 `prepare_cli_environment` → `setup_logging`（[olmo/util.py:L84-L155](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L84-L155)）里才配置的：`logging.basicConfig` 在 [olmo/util.py:L151](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L151) 才装上 handler。按 Python logging 的默认行为（无 handler 时仅有 WARNING 以上级别的 lastResort 输出），L387 与 L414 这两条 INFO 日志**不会出现在终端里**。实践中你会看到的**第一条**入口日志是 L417 的 `CLI environment prepared`。

`prepare_cli_environment`（[olmo/util.py:L204-L211](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L204-L211)）依次做四件事：rich 终端宽度重配、`setup_logging`（含 rank 过滤）、`install_excepthook`（未捕获异常走日志而非裸栈，[olmo/util.py:L157-L172](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L157-L172)）、过滤 torch 的已知噪音警告并设 `TOKENIZERS_PARALLELISM=false`。其中 rank 过滤逻辑（[olmo/util.py:L124-L131](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L124-L131)）：**WARNING 及以上所有 rank 都输出，INFO 及以下只有 rank 0 输出**——所以多卡训练日志不会重复刷屏，而错误信息一条不漏。

**(6) 配置加载与设备适配。**

- [scripts/train.py:L419-L426](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L419-L426)：`add_cached_path_clients()`（[olmo/util.py:L856-L857](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L856-L857)，为 `cached_path` 库注册 `weka://` 协议客户端，让 S3/GCS 之外的 AI2 内部存储也可被下载）之后，解析命令行：第一个参数是 YAML 路径，其余全部经 `clean_opt`（[olmo/util.py:L214-L219](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L214-L219)）转成 dotlist——裸旗标补 `=True`、去掉前导横线、连字符转下划线，然后交给 `TrainConfig.load`。缺参数时抛出带用法的 `OLMoCliError`。
- [scripts/train.py:L427-L435](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L427-L435)：MPS 环境把 `cfg.model.init_device` 改为 `"mps"`、`cfg.distributed_strategy` 改为 `"single"`；CPU 环境同理改为 `"cpu"` + `"single"`。一个容易被忽略的细节：这里赋的是**字符串**而不是枚举值，但 `DistributedStrategy` 是 `StrEnum`（[olmo/config.py:L741-L749](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L741-L749)），它继承自 `str`，所以后面 `cfg.distributed_strategy == DistributedStrategy.single` 的比较照样成立——`StrEnum` 的字符串值与成员等价，这正是它能被 OmegaConf 从 YAML 字符串直接反序列化的原因。

**(7) rank 工具函数。** 入口反复调用的 rank 读取函数都在 `torch_util` 里，它们的共同特点是「**进程组未初始化时返回单进程默认值**」：

- [olmo/torch_util.py:L27-L54](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py#L27-L54)：`is_distributed()` 检查 `dist.is_available() and dist.is_initialized()`；`get_world_size()`/`get_global_rank()` 未初始化时返回 1/0；`get_local_rank()` 直接读 `LOCAL_RANK` 环境变量（缺省 0）。`barrier()`（[olmo/torch_util.py:L101-L103](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py#L101-L103)）只在分布式状态下才真正同步——单进程直启时它是不折不扣的空操作。

#### 4.1.4 代码实践：亲手初始化一个进程组

**实践目标**：用 10 行示例脚本复现 train.py 启动段的两个关键行为——(a) `torchrun` 注入的环境变量长什么样；(b) 不用 torchrun、环境变量全空时 `init_process_group("gloo")` 能否成功（对应 4.1.3 第 (4) 点的「待验证」问题）。

**操作步骤**：

1. 新建 `/tmp/pg_probe.py`（**示例代码**，不属于 OLMo 仓库）：

   ```python
   import os
   import torch.distributed as dist

   print(
       f"RANK={os.environ.get('RANK')} "
       f"LOCAL_RANK={os.environ.get('LOCAL_RANK')} "
       f"WORLD_SIZE={os.environ.get('WORLD_SIZE')} "
       f"MASTER_ADDR={os.environ.get('MASTER_ADDR')}"
   )
   dist.init_process_group(backend="gloo", timeout=__import__("datetime").timedelta(minutes=1))
   dist.barrier()
   print(f"rank {dist.get_rank()} of {dist.get_world_size()} passed the barrier")
   dist.destroy_process_group()
   ```

2. 在无 GPU 的机器上分别执行：

   ```bash
   torchrun --standalone --nproc_per_node=2 /tmp/pg_probe.py   # 步骤 A
   python /tmp/pg_probe.py                                      # 步骤 B
   ```

3. 对照 train.py 的 MPS 分支（[scripts/train.py:L401-L408](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L401-L408)）检查：步骤 B 报的错（如果有）缺的正是哪几个环境变量？

**需要观察的现象**：

- 步骤 A：两行输出，`RANK`/`LOCAL_RANK` 分别为 0 和 1，`WORLD_SIZE=2`；两个 rank 都打印 "passed the barrier"。
- 步骤 B：三种可能——正常以单进程跑通（说明你本机 PyTorch 的 `env://` 会合对缺失变量有缺省处理）、报缺环境变量（说明 train.py 的 CPU 分支需要 torchrun 启动或手工 export）、或其他报错。把结果记下来。

**预期结果**：步骤 A 的输出印证 `torchrun` 就是「环境变量注入器」——train.py 里 `get_local_rank()` 等函数读的就是这些值。步骤 B 的结论决定了你在纯 CPU 机器上应该用 `torchrun --nproc_per_node=1` 还是 `python` 直启 OLMo：如果 B 报缺 `MASTER_ADDR`/`RANK`，这就解释了 MPS 分支为什么要手工补环境变量，也说明 CPU 分支（不补）依赖 torchrun。**步骤 B 的具体行为待本地验证**，这正是本实践要你回答的问题。

#### 4.1.5 小练习与答案

**练习 1**：为什么 MPS/CPU 分支用 `gloo`，CUDA 分支用 `nccl`？换成反过来行不行？

**答案**：`nccl` 只支持 CUDA 设备上的张量集合通信，性能最优，是 GPU 训练标配；`gloo` 支持 CPU 张量（也可用于 MPS）。反过来不行：MPS/CPU 上没有 CUDA 设备，`nccl` 无法初始化；而在 GPU 上用 `gloo` 虽然能跑但梯度同步明显慢于 `nccl`，OLMo 在 CUDA 分支选 `nccl` 是性能取向。

**练习 2**：单机 `torchrun --nproc_per_node=2` 下，`get_global_rank()` 和 `get_local_rank()` 返回值有何异同？跨两台机器（每台 2 进程）呢？

**答案**：单机时二者相等（0 和 1）。跨两机共 4 进程时，`get_global_rank()` 读 `RANK`，是 0-3 的全局编号；`get_local_rank()` 读 `LOCAL_RANK`，每台机器上都是 0-1。train.py 的 CUDA 分支用 `get_local_rank()` 绑定 GPU（每台机器的进程各绑本机 GPU 0/1），用 `get_global_rank() == 0` 判断「主进程」（如保存配置只由 rank 0 做）。

**练习 3**：为什么 `prepare_cli_environment()` 必须在 `TrainConfig.load` 之前调用？

**答案**：它配置了日志系统（`setup_logging`）与异常钩子。配置加载是入口中最容易抛 `OLMoConfigurationError`（字段拼错、类型不符、路径校验失败）的阶段，[olmo/util.py:L157-L168](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L157-L168) 的 excepthook 会把 `OLMoError` 系列渲染成干净的红字而不是一整屏 traceback；日志的 rank 过滤也让多进程下的配置报错不重复出现。（代价是 L387/L414 两条更早的 INFO 日志没有 handler 接收，见 4.1.3 第 (5) 点。）

### 4.2 模块二：配置补全与批大小推导

#### 4.2.1 概念说明

`main(cfg)` 开头做的不是「训练」，而是**配置补全**：把 YAML 里写不了的（依赖运行时 world_size 的量）、以及历史遗留写法（废弃选项迁移），统一在入口处算好/改好，让后续每个组件都拿到一份自洽的配置。

其中最重要的是**两级批大小换算**。用户在配置里只声明两个量：

- `global_train_batch_size`：全局批大小，即「一次参数更新消耗多少个样本」——决定优化行为（学习率、收敛），与硬件无关；
- `device_train_microbatch_size`：每卡一次前向能塞进显存的样本数——由显存决定，与优化无关。

每卡批大小与梯度累积步数由入口自动推导，配置 schema 里对这两个字段明确写着「Don't set this manually / calculated automatically」：

- [olmo/config.py:L1146-L1179](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1146-L1179)：`global_train_batch_size: int = 512`（L1146）、`device_train_batch_size`（L1151，注释「This will be set to `global_train_batch_size // world_size`」）、`device_train_microbatch_size: int = 16`（L1156）、`device_train_grad_accum`（L1177，注释「This will be set to `device_train_batch_size // device_train_microbatch_size`」）。

#### 4.2.2 核心流程

换算公式（`//` 为 Python 整除，即向下取整）：

\[
\text{device\_train\_batch\_size} = \left\lfloor \frac{\text{global\_train\_batch\_size}}{\text{world\_size}} \right\rfloor,
\qquad
\text{device\_train\_grad\_accum} = \left\lfloor \frac{\text{device\_train\_batch\_size}}{\text{device\_train\_microbatch\_size}} \right\rfloor
\]

当两次除法都整除时，三个量满足恒等式：

\[
\text{global\_train\_batch\_size} = \text{world\_size} \times \text{device\_train\_grad\_accum} \times \text{device\_train\_microbatch\_size}
\]

含义：每个进程做 `device_train_grad_accum` 次微批次前向/反向（梯度累加），所有 `world_size` 个进程的梯度同步后做一次参数更新。**若不整除，向下取整会静默丢掉余数**——例如 `global_train_batch_size=1000`、`world_size=3` 时每卡批为 333，实际全局批变成 999（再除 microbatch 还会继续丢），配置批大小时应保证两级都整除（官方配置如 tiny 的 1024 = 1 × 64 × 16 都是精心选的 2 的幂）。

配置补全段的其他动作：`cfg.model.precision = cfg.precision`（precision 在 YAML 顶层声明，运行时拷进模型配置）、废弃选项 `no_decay_norm_and_bias` 向 `decay_norm_and_bias`/`decay_embeddings` 迁移、rank 0 保存 `config.yaml`。

#### 4.2.3 源码精读

**(1) 两行推导。**

- [scripts/train.py:L79-L83](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L79-L83)：

  ```python
  cfg.model.precision = cfg.precision
  cfg.device_train_batch_size = cfg.global_train_batch_size // get_world_size()
  assert cfg.device_train_batch_size is not None  # for mypy
  cfg.device_train_grad_accum = cfg.device_train_batch_size // cfg.device_train_microbatch_size
  ```

  这就是全部推导逻辑——两行整除。以 tiny 配置单机单进程为例：`global_train_batch_size: 1024`（[configs/tiny/OLMo-20M.yaml:L81](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L81)）÷ `world_size=1` 得每卡批 1024；`device_train_microbatch_size: 16`（[L82](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L82)）→ 梯度累积 \( 1024 / 16 = 64 \) 步。8 卡集群上则变为每卡 128、累积 8 步。

**(2) 废弃选项迁移。**

- [scripts/train.py:L84-L92](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L84-L92)：若用户仍设置旧的 `no_decay_norm_and_bias`，打告警日志，把语义翻译到新的 `decay_norm_and_bias`/`decay_embeddings`（取反），然后把旧字段置 `None`「防止误用」。这是配置系统向后兼容（u1-l4 讲过 `update_legacy_settings`）在入口侧的呼应。

**(3) 配置的展示与保存——注意 dry run 与路径数量的两个条件。**

- [scripts/train.py:L94-L110](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L94-L110)：只有 rank 0 打印/保存配置。两个值得记住的条件：
  - 打印完整配置要求 `len(cfg.data.paths) < 50`（L96）——**tiny 配置的数据路径远超 50 条**（[configs/tiny/OLMo-20M.yaml:L218 起](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L218)列了两百多个 S3 路径），所以跑 tiny 时**看不到** "Configuration:" 日志，这不是 bug；
  - 保存 `config.yaml` 要求 `not cfg.dry_run`（L99）且目标文件不存在或允许覆盖（L102-103，否则抛 `OLMoConfigurationError` 提示加 `--save_overwrite`）。配置随 checkpoint 落盘是 OLMo「可复现」理念的落点（u1-l4）。

**(4) 一个隐藏副作用：work_dir 在 dry run 时也会被创建。** `main` 里构建 dataloader 的那一行（L132）内部会创建 `<save_folder>/train_data` 目录——它**不看 `dry_run`**：

- [olmo/data/__init__.py:L148-L155](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L148-L155)：rank 0 检查 `save_folder/train_data` 是否已存在，存在且未设 `save_overwrite` 就抛错，否则 `mkdir`。这解释了两件事：综合实践里 dry run 后 `workspace/OLMo-20M/` 下会多出 `train_data/` 目录；以及官方所有单机示例命令都带 `--save_overwrite`。

#### 4.2.4 代码实践：手工复现批大小推导

**实践目标**：脱离训练，单用 Python 验证 L81-83 的推导逻辑，并亲手体会非整除时的「余数丢失」。

**操作步骤**：

1. 在仓库根目录新建 `/tmp/batch_math.py`（**示例代码**）：

   ```python
   from olmo.config import TrainConfig
   from olmo.torch_util import get_world_size

   # tiny 配置未使用 path.* resolver，加载不触网；如遇问题可加 validate_paths=False
   cfg = TrainConfig.load("configs/tiny/OLMo-20M.yaml")

   ws = get_world_size()  # 未初始化进程组 → 1（torch_util.py L35-39）
   cfg.device_train_batch_size = cfg.global_train_batch_size // ws
   cfg.device_train_grad_accum = cfg.device_train_batch_size // cfg.device_train_microbatch_size
   print("device_train_batch_size =", cfg.device_train_batch_size)
   print("device_train_grad_accum =", cfg.device_train_grad_accum)

   # 非整除实验：模拟 3 进程
   dtbs = 1000 // 3
   accum = dtbs // 16
   print("3 ranks: device_batch =", dtbs, "grad_accum =", accum,
         "effective global batch =", 3 * accum * 16)
   ```

2. 运行 `python /tmp/batch_math.py`。

**需要观察的现象**：前两行输出；以及非整除实验里「有效全局批」与 1000 的差值。

**预期结果**（单机未初始化进程组，`get_world_size()` 返回 1）：输出 `device_train_batch_size = 1024`、`device_train_grad_accum = 64`，与 4.2.2 公式手算一致；非整除实验输出 `device_batch = 333`、`grad_accum = 20`、`effective global batch = 960`——两级整除共丢掉 40 个样本/步。若在第 5 行报导入或加载错误，请确认按 [u1-l1](u1-l1-project-overview.md) 的方式安装了 `pip install -e .[all]`。

#### 4.2.5 小练习与答案

**练习 1**：某配置 `global_train_batch_size=512`、`device_train_microbatch_size=32`，在 2 台各 4 卡的机器上（8 进程）跑，每卡批大小与梯度累积步数各是多少？

**答案**：`device_train_batch_size = 512 // 8 = 64`；`device_train_grad_accum = 64 // 32 = 2`。验证恒等式：\( 8 \times 2 \times 32 = 512 \)，无余数损失。

**练习 2**：为什么 `device_train_batch_size` 的字段注释要写「Don't set this manually」？

**答案**：因为 [scripts/train.py:L81](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L81) 会**无条件用 `global_train_batch_size // world_size` 覆盖**它——你在 YAML 里写的值活不过入口第一分钟；world_size 只有启动时才知道，所以这个字段天生只能运行时推导。

**练习 3**：`--dry_run=true` 时，`config.yaml` 还会写进 `save_folder` 吗？为什么？

**答案**：不会。[scripts/train.py:L99](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L99) 的条件是 `if not cfg.dry_run and (...)`，dry run 明确跳过保存（但 `train_data` work_dir 仍会创建，见 4.2.3 第 (4) 点——dry run 不是完全无副作用）。

### 4.3 模块三：模型构建、编译与三种分布式包装

#### 4.3.1 概念说明

这一段是入口的「心脏」：把一个裸的 `OLMo` 实例变成一个**可在当前硬件拓扑上训练的** `dist_model`。三个关键角色：

- **`torch.compile`**：把 block 的 forward 编译成优化过的内核（算子融合等），减少 Python 与 kernel 启动开销。OLMo 的做法是**逐 block 编译**而不是编译整个模型——大模型整体编译的图太大、重编译代价高，按 block 切可以让编译产物复用、内存可控。
- **激活检查点**：入口只需调用一次 `set_activation_checkpointing` 把策略挂到每个 block 上（重算发生在 block 内部 forward 时，u3-l6）。
- **分布式包装**：按 `cfg.distributed_strategy` 三选一（DDP / FSDP / Single），产出统一的 `dist_model` 句柄。优化器随后**基于包装后的模型**构建——这一点在 FSDP 下尤其重要（参数已被换成扁平化分片，`use_orig_params=True` 才保得住原始参数引用）。

顺序为什么是「构建 → 编译 → 检查点 → 包装」？因为**包装会改变模块结构**（FSDP 会把参数换成 flat parameter，DDP 会包住模块层级），`compile` 与激活检查点都必须在结构改变之前落到每个 block 上；而编译和检查点设置又都要求模型已经建好。这条顺序是刚性的。

#### 4.3.2 核心流程

```text
模型装配段（L138-238）
构建 OLMo（cfg.model，可能建在 meta 设备上）          # L140
→ 打印参数量、包装前显存峰值                        # L141-143
→ （可选）逐 block torch.compile                    # L146-150，要求 block_group_size == 1
→ 设置激活检查点策略                                # L152
→ 三选一包装：
   ├─ DDP：校验 cfg.ddp / init_device==cuda → .to(device) → DDP(...)          # L154-169
   ├─ FSDP：wrap policy → 可选 hybrid-shard device_mesh → FSDP(...)           # L170-220
   └─ Single：.to(device) → SingleAccelerator(...)                           # L221-226
→ 按分支条件调用 reset_parameters()                  # L228-230
→ 打印包装后显存峰值与模型结构                      # L232-234
→ build_optimizer(cfg, dist_model) / build_scheduler(cfg)   # L236-238
```

#### 4.3.3 源码精读

**(1) 构建与观测。**

- [scripts/train.py:L138-L143](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L138-L143)：`OLMo(cfg.model)` 构建（tiny 配置 `init_device: cuda`，官方 OLMo2 配置用 `meta` 延迟物化——见 u3-l1）；随后打印总参数量与非嵌入参数量（`num_params(include_embedding=False)`，嵌入只查表不计 FLOPs，见 u3-l1），以及「包装前显存峰值」。`peak_gpu_memory`（[olmo/torch_util.py:L106-L125](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py#L106-L125)）在无 CUDA 时返回 `None`，经 `int(peak_gpu_memory() or 0)` 变成 0——所以 CPU 上日志永远打 `Peak GPU Memory (MB) before ...: 0`。

**(2) 逐 block 编译。**

- [scripts/train.py:L145-L150](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L145-L150)：若 `cfg.compile` 非空，先检查 `block_group_size == 1`（否则直接抛错），再遍历 `transformer.blocks` 逐个调用 `block.compile(**cfg.compile.asdict())`。`cfg.compile` 的字段就是 `torch.compile` 的 kwargs（如 `mode`、`backend`）。为什么限制 `block_group_size == 1`？源码只给了限制本身；结合 u3-l5 可以读出原因：`block_group_size > 1` 时 block 装在 `transformer.block_groups` 里（对照 [olmo/model.py:L1158-L1160](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1158-L1160) 的同款分支——那种情况下走 `block_groups` 而不是 `blocks`），逐 block 编译的循环就失去了编译对象。tiny 配置里 `compile: null`（[configs/tiny/OLMo-20M.yaml:L45](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L45)），此段被跳过。

**(3) 激活检查点。**

- [scripts/train.py:L152](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L152)：一行 `olmo_model.set_activation_checkpointing(cfg.activation_checkpointing)`，把策略下发到每个 block。实现在 [olmo/model.py:L1154-L1163](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1154-L1163)：按 `block_group_size` 分两种情况，把 strategy 记到每个 block/block group 上（重算逻辑在 block 的 forward 里消费，策略语义见 u3-l6）。它排在 compile 之后、包装之前——属于装配线中段。

**(4) DDP 分支。**

- [scripts/train.py:L154-L169](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L154-L169)：三个前置校验——`cfg.ddp` 必须设置；`cfg.model.init_device` 必须是 `cuda`（DDP 要求参数在包装前就已真实物化在 GPU 上，meta 空壳直接包 DDP 行不通，所以 meta + DDP 的组合在入口被显式拒绝）；`find_unused_params=True` 时必须把 `grad_sync_mode` 设为 `micro_batch`（否则梯度同步与参数使用不一致会出错，细节见 u5-l4）。然后按注释「move to cuda before calling ddp」先 `olmo_model.to(device)` 再包 `DDP(..., find_unused_parameters=...)`。tiny 配置顶层声明了 `distributed_strategy: ddp`（[configs/tiny/OLMo-20M.yaml:L85](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L85)）与 `ddp:` 段（[L41-L43](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L41-L43)），8 卡 GPU 集群上走的就是这一支。

**(5) FSDP 分支（默认策略，最复杂的一支）。**

- [scripts/train.py:L170-L183](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L170-L183)：从模型拿 wrap policy——`olmo_model.get_fsdp_wrap_policy(cfg.fsdp.wrapping_strategy)`（实现在 [olmo/model.py:L1467](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1467)，各 wrapping 策略的取舍见 u5-l4）。torch ≥ 2.1 时定义 `dummy_init_fn`：`module.to_empty(device=get_default_device())`——把参数变成目标设备上的「空壳」，配合 L177 的注释「This prevents any parameters from being initialized twice」理解：不同版本 FSDP 对参数物化/初始化的默认行为不同，入口用 `param_init_fn` 的有无来统一「恰好初始化一次」的时机。
- [scripts/train.py:L185-L208](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L185-L208)：HYBRID_SHARD（混合分片）支持——介于「每进程全量副本（DDP）」与「全局单副本（FULL_SHARD）」之间：若干进程组成一个模型副本，副本内分片。副本数默认取 `world_size // local_world_size`（即每台节点一个副本，L197-199），要求它必须整除 world_size（L204-205）；然后用 `init_device_mesh("cuda", (num_model_replicas, get_world_size() // num_model_replicas))` 建二维设备网格传给 FSDP。torch < 2.2 直接报错不支持（device_mesh 是 2.2 才加入 PyTorch 的）。
- [scripts/train.py:L210-L220](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L210-L220)：`FSDP(...)` 本体。几个参数值得注意：`mixed_precision=cfg.fsdp_precision`（分片后的混合精度策略，tiny 配置的 `precision: amp_bf16` 即在此生效）；`use_orig_params=cfg.fsdp.use_orig_params`（L215 行内注释：为 compile 与优化器/参数指标保留原始参数引用）；`limit_all_gathers=True`（限制预取聚合的显存峰值）；`device_id=get_local_rank()`；`param_init_fn`。
- 对照官方配置：OLMo2-1B/7B 均为 `distributed_strategy: fsdp` + `init_device: meta`（见 [u1-l5](u1-l5-trainconfig-tour.md) 对官方配置的导览）——大模型参数先以 meta 空壳存在，FSDP 包装时才按分片物化，单卡显存里从头到尾没有出现过完整模型。

**(6) Single 分支。**

- [scripts/train.py:L221-L226](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L221-L226)：`.to(device)` 后包 `SingleAccelerator(olmo_model)`。看它的实现——[olmo/torch_util.py:L163-L171](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py#L163-L171)，一个仅持有 `self.module` 并在 `forward` 里原样转发的 `nn.Module`。它存在的意义是让下游代码（Trainer、优化器）面对统一的 `dist_model` 接口形态，而不必到处写 if-else。MPS/CPU 直启时配置已被改写为 `single`（4.1 模块），自然落到这一支。

**(7) 参数初始化的收尾。**

- [scripts/train.py:L228-L230](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L228-L230)：注释「when param_init_fn is None, FSDP will call reset_parameters() automatically」——即条件不满足时 FSDP 会在包装内部自动初始化；否则入口在包装后**显式**调用 `olmo_model.reset_parameters()`。整理成一张表：

| 分支 | `param_init_fn` | 谁负责调用 `reset_parameters()` |
| --- | --- | --- |
| DDP | `None`（但 L229 的条件含 `== ddp`） | 入口显式调用（L229-230） |
| FSDP，torch ≥ 2.1 | `dummy_init_fn`（非 None） | 入口显式调用（L229-230） |
| FSDP，torch < 2.1 | `None` | FSDP 包装时自动调用 |
| Single | `None` | 无人调用 |

  Single 分支不调 `reset_parameters` 的前提是模型在构建时就已在真实设备上初始化（MPS/CPU 适配已把 `init_device` 改写为 `mps`/`cpu`）。由分支条件可以得出一个**推论**（源码无显式校验）：若强行配 `init_device: meta` + `single`，参数将保持未初始化状态——这是一个应当避免的组合。

**(8) 构建优化器与调度器——注意对象是 `dist_model`。**

- [scripts/train.py:L236-L238](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L236-L238)：`optim = build_optimizer(cfg, dist_model)`（[olmo/optim.py:L942](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L942)）——传的是**包装后**的模型；`scheduler = build_scheduler(cfg)`（[olmo/optim.py:L968](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L968)）。优化器的参数分组、调度器曲线分别是 u5-l1 与 u5-l3 的主题，本讲只需记住「它们在包装之后构建」这一顺序事实。

- 顺带一提：[scripts/train.py:L240-L247](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L240-L247) 在 `cfg.save_data_indices` 开启时会按 rank 打开一个 gzip TSV 文件，训练时逐批记录数据索引（配合 u2-l4 讲过的样本 `index` 字段做数据审计）。

#### 4.3.4 代码实践：体验激活检查点开关的前后向行为

**实践目标**：亲手执行装配线上的 L152 那一行，验证「设置激活检查点策略不改变前向结果、不影响输出形状」。

**操作步骤**：

1. 新建 `/tmp/act_ckpt.py`（**示例代码**）：

   ```python
   import torch
   from olmo.config import ModelConfig
   from olmo.model import OLMo, ActivationCheckpointingStrategy

   torch.manual_seed(0)
   cfg = ModelConfig(d_model=64, n_heads=4, n_layers=2, vocab_size=256,
                      embedding_size=256, init_device="cpu")
   model = OLMo(cfg)

   tokens = torch.randint(0, 256, (2, 32))
   out_before = model(input_ids=tokens).logits          # 未设策略
   model.set_activation_checkpointing(ActivationCheckpointingStrategy.whole_layer)
   out_after = model(input_ids=tokens).logits           # 已设策略
   print("logits shape:", tuple(out_after.shape))
   print("max diff:", (out_before - out_after).abs().max().item())
   ```

   > 名称说明：`ActivationCheckpointingStrategy` 定义在 [olmo/config.py:L905](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L905)（成员有 `whole_layer`、`one_in_two`、`one_in_three`、`one_in_four` 等），并由 [olmo/model.py:L37](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L37) re-export，因此从 `olmo.model` 导入即可。策略的消费点在 [olmo/model.py:L91-L97](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L91-L97) 的 `should_checkpoint_block`（按层号取模判断哪些层重算）。另注意 `set_activation_checkpointing` 在 model.py 有三处同名定义：`OLMoBlock` 的（L508）、`OLMoBlockGroup` 的（L1062）、`OLMo` 类自己的（L1154）——入口 L152 调用的是最后这个，由它再下发给各 block。

2. 在 CPU 上运行 `python /tmp/act_ckpt.py`。

**需要观察的现象**：输出形状、以及设置策略前后 logits 的最大差值。

**预期结果**：`logits shape = (2, 32, 256)`（batch, seq, embedding_size——注意末维是 `embedding_size` 而非 `vocab_size`，见 u3-l1）；`max diff = 0.0`——因为激活检查点只改反向的重算路径，前向计算完全一致（训练里它省显存、在反向时重算激活）。本实践在 CPU 可完成，无需 GPU。

#### 4.3.5 小练习与答案

**练习 1**：把 `torch.compile` 挪到 FSDP 包装之后会发生什么？为什么入口把编译放在包装之前？

**答案**：FSDP 包装会改写模块结构（参数变为扁平分片、模块树被 `auto_wrap_policy` 重组），之后逐 block 编译的对象已经不是原来那些「干净」的 block；且 FSDP 的 flat 参数操作与编译图交互复杂。入口的顺序（[scripts/train.py:L146-L150](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L146-L150) 在 L210 的 FSDP 之前）保证编译发生在模块结构确定、尚未被包装改写的阶段。同一逻辑也解释了激活检查点设置（L152）的位置。

**练习 2**：tiny 配置在 8 卡 GPU 上以默认的 `ddp` 策略启动时，`init_device` 必须是什么？为什么 `meta` 不行？

**答案**：`cuda`（tiny 配置写的就是 [configs/tiny/OLMo-20M.yaml:L36](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L36)）。因为 DDP 分支在 [scripts/train.py:L158-L159](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L158-L159) 显式校验并拒绝其他取值——DDP 要求每进程持完整参数副本，包装前必须真实物化，而 meta 壳的参数没有实际存储。`meta` 延迟物化是给 FSDP 用的组合。

**练习 3**：`SingleAccelerator` 的 `forward` 做了什么？为什么不直接把 `olmo_model` 当 `dist_model` 用？

**答案**：[olmo/torch_util.py:L170-L171](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py#L170-L171) 只有一行 `return self.module(*args, **kwargs)`——纯转发。包装成 `nn.Module` 后，`dist_model` 在 DDP/FSDP/Single 三种情况下形态一致（Trainer 的类型标注 `Union[DDP, FSDP, SingleAccelerator]`，[olmo/train.py:L212](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L212)），下游代码不必为单进程写特判。

### 4.4 模块四：Trainer 组装与训练前 checkpoint 预保存

#### 4.4.1 概念说明

流水线的最后一段把所有零件**组装**成一个 `Trainer`，并处理三件「训练开始前」的事：

1. **断点续训的入口逻辑**（`try_load_latest_save`）：自动寻找本地/远端最新的 checkpoint 并挂到 `load_path`，同时对一组语义上互相冲突的选项做「替用户纠偏」；
2. **预保存自检**：全新训练开始前先保存一个 checkpoint、再马上恢复它——把「磁盘写不下」「恢复链路有 bug」这类故障在**训练前**暴露，而不是几小时后；
3. **正式装载/开跑**：`load_path` 恢复（或全新训练）、可选的 `force_save_unsharded`，最后 `dry_run` 决定是走完 `trainer.fit()` 还是直接退出。

#### 4.4.2 核心流程

```text
with Trainer(cfg=..., model=..., dist_model=..., optim=..., scheduler=..., ...) as trainer:   # L249-261
├─ try_load_latest_save？
│    ├─ find_latest_checkpoint(save_folder)      # 本地最新    # L265-269
│    ├─ find_latest_checkpoint(remote_save_folder)  # 远端最新 # L270-275
│    └─ 纠偏：restore_dataloader→True；reset_trainer_state→False；reset_optimizer_state→False
│                                                            # L276-298
├─ 非 dry_run 且无 load_path？
│    ├─ 按策略决定 checkpoint_type（ddp/single→unsharded；fsdp→sharded）   # L300-332
│    ├─ save_checkpoint(...)                    # L335-337
│    └─ restore_checkpoint(...)  # 自检：确认能写也能读  # L340-344
├─ load_path？→ restore_checkpoint(...)（→ 可选 BoltOnWarmupScheduler）      # L351-367
├─ force_save_unsharded？→ 保存非分片            # L369-372
└─ dry_run ? log("Dry run complete") : trainer.fit()                        # L374-379
```

#### 4.4.3 源码精读

**(1) Trainer 的组装。**

- [scripts/train.py:L249-L261](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L249-L261)：`with Trainer(cfg=..., epoch=cfg.epoch, model=olmo_model, dist_model=dist_model, optim=optim, scheduler=scheduler, train_loader=train_loader, device=device, evaluators=evaluators, indices_file=indices_file) as trainer:`——注意**同时**传了 `model`（裸模型，用于保存/恢复非分片 checkpoint）和 `dist_model`（包装后模型，用于前向反向），二者在 FSDP 下是不同的对象。`Trainer` 是 dataclass（[olmo/train.py:L209-L235](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L209-L235)），除了这些装配参数，还持有 `global_step`、`global_train_tokens_seen`、`global_train_examples_seen_this_epoch` 等训练状态字段（u4-l2 的主角）。上下文管理器（[olmo/train.py:L1391-L1396](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1391-L1396)）：`__enter__` 返回自身，`__exit__` 调 `close(...)`——无论训练正常结束还是抛异常都走统一的清理（关 indices 文件、收尾日志等）。

**(2) try_load_latest_save 的三级回退与选项纠偏。**

- [scripts/train.py:L262-L298](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L262-L298)：先在 `save_folder` 本地找最新 checkpoint，找不到再去 `remote_save_folder` 远端找（tiny 配置两者都设了：[configs/tiny/OLMo-20M.yaml:L69-L70](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L69-L70)），找到就把 `cfg.load_path` 指过去。随后三段「替用户纠偏」（每段都先解释再改值）：`restore_dataloader=False` 会被改回 `True`（L276-282，跳过数据位置直接往下开会**覆盖**你已有的 checkpoint，默认不允许）；`reset_trainer_state` / `reset_optimizer_state` 与 `try_load_latest_save` 组合时被改回 `False`（L283-298，避免在续训中途回退状态）。`find_latest_checkpoint`（[olmo/util.py:L393-L419](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L393-L419)）本地分支用 `glob("step*")` 扫描目录、解析目录名中的步数，**同一 step 下优先 sharded**（L415-416，`step100` 与 `step100-unsharded` 并存时选前者）；URL 分支（`gs://`/`s3://`/`r2://`/`weka://`/`file://`）分别路由到对应的远端实现（u6-l4 展开）。

**(3) 训练前 checkpoint 预保存自检。**

- [scripts/train.py:L300-L349](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L300-L349)：条件是 `not cfg.dry_run and not cfg.no_pre_train_checkpoint and cfg.load_path is None`——dry run 跳过、续训跳过、可用 `no_pre_train_checkpoint` 显式关闭。动机写在 L334 的注释里：**"We save a checkpoint up-front to make sure this won't fail (due to disk space or whatever)."**——训练数小时后才发现磁盘写不下 checkpoint 是最贵的失败方式，不如开跑前就演练一次。接着 L340-344 马上 `restore_checkpoint` 把刚存的读回来验证恢复链路。checkpoint 类型的选择（L301-332）延续 u1-l5 讲过的三类体系：DDP 与 Single 只有**非分片**一种（Single 分支还会把未设置的 `save_interval_unsharded`/保留数量从分片字段迁移过来并打告警）；FSDP 默认用**分片**（除非 `save_num_checkpoints_to_keep == 0`）。保存/恢复的内部机制（分片格式、RNG state 等）是 u6 单元的主角，本讲止步于入口如何调用它们（`trainer.save_checkpoint`/`restore_checkpoint` 分别定义在 [olmo/train.py:L610](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L610) 与 [olmo/train.py:L626](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L626)）。

**(4) 指定 load_path 的恢复与 BoltOnWarmupScheduler。**

- [scripts/train.py:L351-L367](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L351-L367)：`load_path` 存在时按 `load_optimizer_state=not reset_optimizer_state`、`load_trainer_state=not reset_trainer_state` 恢复；**只重置优化器、不重置 trainer 状态**的组合（典型的 loss spike 抢救场景，见 u1-l5）会用 `BoltOnWarmupScheduler.wrap` 给现有调度器**再包一层 warmup**——从当前 `global_step` 爬升 `t_warmup` 步，避免新优化器状态吃满学习率把模型打飞（u5-l3 展开）。

**(5) 收尾：force_save_unsharded 与 dry_run 分岔。**

- [scripts/train.py:L369-L379](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L369-L379)：`force_save_unsharded` 用于「从某个分片 checkpoint 直接产出一份可发布的非分片权重」（DDP 策略下不需要，条件里排除了）；最后 `if not cfg.dry_run: trainer.fit()`（`fit` 定义在 [olmo/train.py:L1109](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1109)）——**dry run 的语义到此完全清楚：完整走完从配置校验到 Trainer 组装的整条装配线（含 dataloader、评估器、模型、包装、优化器），只在最后一步不进训练循环**，因此它是验证「配置与硬件环境能否装配成功」的低成本手段。

#### 4.4.4 代码实践：验证 `find_latest_checkpoint` 的挑选规则

**实践目标**：用纯本地目录复现 L265-275 的「找最新 checkpoint」逻辑，验证「步数优先、同 step 优先 sharded」的规则。

**操作步骤**：

1. 新建 `/tmp/find_latest.py`（**示例代码**）：

   ```python
   import tempfile
   from pathlib import Path
   from olmo.util import find_latest_checkpoint

   with tempfile.TemporaryDirectory() as d:
       for name in ("step5", "step10", "step10-unsharded", "step999", "not_a_step"):
           Path(d, name).mkdir()
       print("case 1:", find_latest_checkpoint(d))

   with tempfile.TemporaryDirectory() as d:
       Path(d, "step10").mkdir()                 # 只有非分片
       print("case 2:", find_latest_checkpoint(d))

   print("case 3:", find_latest_checkpoint("/tmp/definitely-not-exist-xyz"))
   ```

2. 运行 `python /tmp/find_latest.py`。

**需要观察的现象**：三个 case 的返回值。

**预期结果**：case 1 返回 `step999`（步数最大者胜出，`not_a_step` 解析失败被跳过）；把 `step999` 删掉再跑的话，`step10` 会赢过 `step10-unsharded`——同 step 优先 sharded（[olmo/util.py:L415-L416](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L415-L416) 的 `(step == latest_step and not path.name.endswith("-unsharded"))` 条件）；case 3 目录不存在时 `glob` 不到任何东西，返回 `None`——对应入口里 `checkpoint_dir := find_latest_checkpoint(...)` 为 None 时三级回退继续往下找的分支。本实践不触网、CPU 即可完成。

#### 4.4.5 小练习与答案

**练习 1**：预保存自检保存的 checkpoint 会占用大量磁盘，为什么 L346-349 的注释显示官方**没有**在自检后删除它？

**答案**：代码注释指向内部 issue [LLM#233](https://github.com/allenai/LLM/issues/233)，删除逻辑被注释掉了。效果是这份 step0 的 checkpoint 保留下来——它正好是「训练前的初始模型」，可用于发布初始权重、或对比训练前后漂移；代价只是磁盘占用（官方集群存储便宜，取舍如此）。

**练习 2**：`try_load_latest_save=True` 且本地找到了 `step100`，但用户又设置了 `reset_optimizer_state=True`——最终优化器状态会重置吗？

**答案**：不会。[scripts/train.py:L291-L298](https://github.com/allenai/OLMo/blob/090253dac668f2532509daa7aa2eb5fae50e956/scripts/train.py#L291-L298) 检测到这一组合后会打日志解释「这会在续训途中重置优化器状态，我假设你不是这个意思」并强制改回 `False`。想重置优化器状态应当用显式 `load_path` + `reset_optimizer_state=true` 的组合（此时 L362-367 的 `BoltOnWarmupScheduler` 生效）。

**练习 3**：dry run 模式下，以下哪些动作**不会**发生：保存 `config.yaml`、创建 `train_data` 目录、构建优化器、调用 `trainer.fit`？

**答案**：不会发生的两个：保存 `config.yaml`（L99 有 `not cfg.dry_run` 条件）、调用 `trainer.fit()`（L374 只在非 dry run 时调用）。会发生：创建 `train_data` 目录（`build_train_dataloader` 无 dry run 判断，见 4.2.3 第 (4) 点）、构建优化器（L237 在 dry run 也执行——dry run 的意义就是装配线全走通）。

## 5. 综合实践：把 main() 写成检查单，再用 dry run 逐条对照

**实践目标**：不看讲义，把 `main()`（[scripts/train.py:L54-L379](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L54-L379)）按执行顺序整理成 **10 个以上的关键步骤清单**（每步一行说明 + 行号），然后跑一次官方 dry run，用真实日志逐条验证你的清单。

**操作步骤**：

1. 先独立整理清单（参考答案见下方表格，先别看）。
2. 在仓库根目录执行（官方 tiny 配置，数据在 S3）：

   ```bash
   python scripts/train.py configs/tiny/OLMo-20M.yaml --dry_run=true --save_overwrite=true
   ```

   两个实用提示：
   - tiny 配置设置了 `wandb:` 段（[configs/tiny/OLMo-20M.yaml:L5-L7](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L5-L7)），而 dry run **不会跳过 wandb 初始化**（[scripts/train.py:L112-L124](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L112-L124) 没有 dry_run 条件）。若未登录 wandb，先 `export WANDB_MODE=offline`。
   - 若在纯 CPU 的 Linux 机器上、且 `python` 直启在进程组初始化处报缺环境变量，改用 `torchrun --nproc_per_node=1 scripts/train.py ...`（原因见 4.1.3 第 (4) 点，README 的直启示例针对 Mac）。**该替代路径待本地验证**。
3. 把终端日志按顺序编号，与你的清单逐条对照：每条清单项在日志中找到对应证据（一条日志、一个被创建的目录、或一次报错的位置）。
4. 若日志中某步「缺失」，判断它属于三种情况中的哪种：被条件跳过（如 dry run 跳过 config 保存）、被静默（如 4.1.3 第 (5) 点的日志时机问题）、还是执行失败中断（如 S3 不可达）。

**参考步骤清单**（答案）：

| # | 步骤 | 行号 | 一句话说明 |
| --- | --- | --- | --- |
| 1 | 校验 `run_name` | [L56-L58](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L56-L58) | 缺 `run_name` 直接抛 `OLMoConfigurationError`，并把 run_name 注入日志额外字段 |
| 2 | 一致性告警 | [L61-L65](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L61-L65) | 设置了 reset_* 却没配 `load_path` 时打告警（该设置无效） |
| 3 | 全体 barrier | [L67](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L67) | 所有进程在此对齐后才继续 |
| 4 | 选择设备 | [L69-L77](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L69-L77) | CUDA（绑卡+清缓存）/ MPS / CPU 三选一 |
| 5 | 配置补全 | [L79-L92](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L79-L92) | precision 下发、批大小两级推导、废弃选项迁移 |
| 6 | 打印/保存配置 | [L94-L110](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L94-L110) | rank 0 落盘 `config.yaml`（dry run 跳过保存） |
| 7 | 初始化 W&B | [L112-L124](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L112-L124) | 按 `cfg.wandb` 启动监控（dry run 也会执行） |
| 8 | 固定随机种子 | [L128-L129](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L128-L129) | `seed_all` 同时种下 random/numpy/torch/cuda 四个随机源 |
| 9 | 构建训练 dataloader | [L131-L132](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L131-L132) | **流水线首次真实触网的位置**（IterableDataset 需要各数据文件的字节数，触发对 S3 的 HEAD 请求） |
| 10 | 构建评估器 | [L134-L136](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L134-L136) | 先建 tokenizer 再逐个建 lm/downstream 评估器（下游任务数据可能需联网拉取） |
| 11 | 构建模型 | [L138-L143](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L138-L143) | `OLMo(cfg.model)` + 参数量与包装前显存峰值日志 |
| 12 | （可选）逐 block 编译 | [L145-L150](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L145-L150) | `cfg.compile` 非空才执行，且要求 `block_group_size == 1` |
| 13 | 设置激活检查点 | [L152](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L152) | 把策略下发到每个 block/block group |
| 14 | 三选一分布式包装 | [L154-L226](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L154-L226) | DDP / FSDP / Single，产出 `dist_model` |
| 15 | 参数初始化收尾 | [L228-L230](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L228-L230) | 按分支条件显式调用 `reset_parameters()`（见 4.3.3 表） |
| 16 | 构建优化器与调度器 | [L236-L238](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L236-L238) | 基于包装后的 `dist_model` 构建 |
| 17 | 组装 Trainer | [L249-L261](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L249-L261) | `with Trainer(...) as trainer:` 聚合全部零件 |
| 18 | 自动续训回退 | [L262-L298](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L262-L298) | `try_load_latest_save`：本地→远端找最新 checkpoint 并纠偏恢复选项 |
| 19 | 预保存自检 | [L300-L349](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L300-L349) | 非 dry run 且全新训练时：先存一个 checkpoint 再读回来验证 |
| 20 | 恢复 / 开跑 | [L351-L379](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L351-L379) | `load_path` 恢复（可选 BoltOn warmup），最后 `trainer.fit()` 或 "Dry run complete" |

**需要观察的现象**：

- 终端**第一条**入口日志是 `CLI environment prepared`（L417）——L387/L414 两条更早的 INFO 因日志系统尚未配置而不显示（见 4.1.3 第 (5) 点）；
- CPU 机器上紧接着出现 `Device is CPU. Updating config...`（L433），Mac 上则是 `Device is MPS. Updating config...`（L428）；
- 不会出现 `Configuration:` 完整配置打印（tiny 的 `data.paths` 超过 50 条，L96 条件不满足）；
- dry run 结束后 `workspace/OLMo-20M/train_data/` 目录存在（4.2.3 第 (4) 点）——这也是命令必须带 `--save_overwrite=true` 的原因之一（第二次运行时该目录已存在）；
- **如果**在无 S3 凭证/网络的机器上运行：报错会发生在步骤 9（构建 dataloader）——日志停在 wandb 输出之后、`Building model...` 之前。这正是 u1-l3 留下的观察点，报错位置本身就是对你清单中步骤 8/9/10 顺序的验证。

**预期结果**：

- 顺利走完时，日志序列应为：`CLI environment prepared` →（设备适配一行）→ wandb 输出 → `Building model...` → `Total number of parameters: ...`（约 2000 万量级）→ `Peak GPU Memory (MB) before single: 0` → （single 分支无 "Wrapping..." 日志）→ `Peak GPU Memory (MB) after single: 0` → `Model:`（模型结构 repr）→ `Dry run complete`。
- 网络不可达时：你能根据最后一条日志精确定位中断在哪一步，并解释该步为什么需要网络。
- 若想在自己的机器上离线跑通完整 dry run，可把 tiny 配置复制一份，将 `data.paths` 指向你在 [u2-l3](u2-l3-prepare-dataset.md) 实践中生成的本地 `.npy`（`python scripts/prepare_memmap_dataset.py test_fixtures/*.json.gz -o /tmp/out.npy`），并精简 `evaluators:` 段——改的是 YAML 本体，不依赖命令行技巧，机制上必然生效。**完整离线路径待本地验证**。

## 6. 本讲小结

- 入口 = **环境自适应 + 装配流水线**：`__main__` 段消化 CUDA/MPS/CPU 差异（nccl/gloo 后端、MPS 分支手工补 `RANK`/`WORLD_SIZE`/`MASTER_ADDR`/`MASTER_PORT`、设备适配把配置改写为 `single`+`cpu`/`mps`），`main()` 则按固定顺序装配组件；日志系统在 `prepare_cli_environment()` 才就绪，所以有两条早期 INFO 日志不可见。
- **批大小只需写两个量**：`global_train_batch_size`（优化语义）与 `device_train_microbatch_size`（显存约束），每卡批与梯度累积步数由 [L81-L83](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L81-L83) 两行整除自动推导，不整除时余数被静默丢弃。
- **装配顺序是刚性的**：构建 OLMo → 逐 block `torch.compile`（要求 `block_group_size==1`）→ 设置激活检查点 → DDP/FSDP/Single 三选一包装 → `reset_parameters` 收尾 → 基于包装后的 `dist_model` 构建优化器——包装会改写模块结构，所以编译与检查点必须在其之前。
- **三种包装各司其职**：DDP 校验 `init_device==cuda` 后先 `.to(device)` 再包；FSDP 用 wrap policy + meta 空壳延迟物化（混合分片可指定每副本节点数）；`SingleAccelerator` 是纯转发壳，只为统一 `dist_model` 接口。
- **训练前的三件实事**：`try_load_latest_save` 本地→远端两级回退并自动纠偏恢复选项；预保存自检把磁盘/恢复故障暴露在训练前（dry run 跳过）；`dry_run` 的语义是「装配线全走通、只差临门一脚不进 `fit()`」，但并非零副作用（`train_data` 目录仍会创建）。

## 7. 下一步学习建议

入口把模型、数据、优化器都交给了 `Trainer`，下一讲 [u4-l2 Trainer 状态机与 fit 主循环](u4-l2-trainer-fit.md) 将深入 [olmo/train.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py)：`fit()` 主循环（epoch/batch 迭代、日志与评估间隔、checkpoint 触发）、`global_step` 等状态字段的维护，以及 `max_duration` 三种单位到 `max_steps` 的换算（可以先自己读一眼 [olmo/train.py:L261-L280](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L261-L280) 的 `max_steps` 属性热身）。若你更关心「每一步训练内部」发生了什么，可按 u4-l3（微批次与梯度累积）→ u4-l4（train_step 与梯度裁剪）→ u4-l5（评估循环）顺序推进；对分布式包装细节意犹未尽则可先跳 [u5-l4 分布式策略：DDP、FSDP 与混合分片](u5-l4-distributed.md)。另外推荐阅读官方集群上的训练命令与 `scripts/train.py` 的同构性（[README.md:L63-L96](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/README.md#L63-L96)），体会「入口即文档」的项目风格。
