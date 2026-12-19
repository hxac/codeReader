# 内部训练脚本模板：launch/train/dry_run 工作流

## 1. 本讲目标

上一讲（u9-l1）我们精读了 `src/scripts/official/` 下的官方训练脚本，它们面向公众，用 `--dry-run` 标志 + `torchrun` 启动。本讲进入同一仓库里的**第二套脚本体系**：`src/scripts/train/` 下的 Ai2 内部脚本，以及它背后的工作流。

学完本讲，你应该能：

1. 说清 `launch`、`train`、`train_single`、`prep`、`dry_run` 等子命令各自做什么、在什么场景下使用。
2. 理解 `prepare_cli_environment()` 与 `prepare_training_environment()` 的分工，以及内部脚本「子命令切换身份」与官方脚本「标志切换身份」的差异。
3. 从 `template.py` 出发，复制并定制一个属于你自己的训练脚本，并在**没有真实集群**的条件下用 `dry_run` 审阅它的完整配置。

## 2. 前置知识

### 2.1 子命令式 CLI vs 标志式 CLI

- **标志式 CLI**：一个脚本只有一种行为，用 `--flag` 微调，例如 `python train.py --dry-run --save-folder=...`。u9-l1 的官方脚本就是这种。
- **子命令式 CLI**：像 `git` 一样，第一个位置参数决定「做哪件事」，例如 `python train.py dry_run my-run`。内部脚本就是这种——同一份脚本文件，既是「本地打印配置的工具」（dry_run）、又是「提交集群任务的客户端」（launch）、又是「真正的训练进程」（train，由集群上的 torchrun 拉起）。

### 2.2 Beaker 与 Gantry 是什么

- **Beaker**：AI2 内部的实验调度平台（可以理解为 AI2 版的「云上任务队列」），你把一个命令提交给它，它在 GPU 集群的容器里运行这个命令。
- **Gantry**：构建 Beaker 任务「配方」（recipe）的库——它负责「克隆你的仓库 → 安装你的包 → 用 torchrun 运行你的命令」这套固定的容器启动流程。
- **Weka**：AI2 的高性能并行文件系统，训练数据与 checkpoint 常放在上面（路径形如 `/weka/...`）。

外部读者**不需要**有 Beaker 账号也能学完本讲——`dry_run` 路径加上一点本地适配就能跑通（见第 5 节综合实践）。Beaker 启动流程的深入剖析留给下一讲（u9-l3）。

### 2.3 回顾：官方脚本模式（u9-l1）

官方脚本的模式是：`build_config()` 组装 `ExperimentConfig`（model / dataset / data_loader / train_module / trainer 五块积木 + `init_seed` + `load_path`），`main()` 执行。`main()` 里 `--dry-run` 时只准备 CLI 环境、打印配置就返回；否则准备训练环境、构建组件、`trainer.fit()`。内部脚本沿用了同样的五块积木，但把「入口协议」改造成了子命令式。这是本讲的主线。

## 3. 本讲源码地图

| 文件 | 作用 |
| --- | --- |
| [src/scripts/train/README.md](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/README.md) | 内部脚本目录的公告：依赖 `olmo_core.internal` 内部模块、数据路径仅 Ai2 员工可用 |
| [src/scripts/train/template.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/template.py) | **本讲主角**：教学模板，自包含的三子命令脚本，官方推荐的起点 |
| [src/scripts/train/OLMo2/OLMo2-1B.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/OLMo2/OLMo2-1B.py) | 现代内部脚本实例：不写 `__main__` 分发逻辑，改用 `main(config_builder=...)` 组合 |
| [src/olmo_core/utils.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/utils.py) | `prepare_cli_environment()`（CLI 环境准备）与 `seed_all()` |
| [src/olmo_core/train/\_\_init\_\_.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/train/__init__.py) | `prepare_training_environment()` / `teardown_training_environment()`（训练环境准备与收尾） |
| [src/olmo_core/internal/common.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/common.py) | 内部脚本的公共底座：`get_root_dir` / `get_work_dir` / `get_beaker_username` / `build_launch_config` |
| [src/olmo_core/internal/experiment.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/experiment.py) | 完整子命令集 `SubCmd`、`CliContext`、builder 组合式 `build_config()` 与 `main()` 框架 |
| [src/olmo_core/launch/beaker.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py) | `BeakerLaunchConfig.launch()`：`launch` 子命令的终点（深入在 u9-l3） |
| [src/olmo_core/script_utils.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/script_utils.py) | 对照组：官方脚本 `main()` 如何做同样的事 |

提示：`src/scripts/train/` 下还有 40 多个真实脚本（OLMo2/OLMo3/OLMoE 系列、Molmo2-Stage1/Stage2、SFT 脚本等），它们几乎都是本讲两种模式的实例。本讲教会你读 `template.py` 与 `OLMo2-1B.py` 之后，其余脚本就可以举一反三了。

## 4. 核心概念与源码讲解

### 4.1 内部脚本模式：同一仓库里的第二套脚本体系

#### 4.1.1 概念说明

`src/scripts/official/` 与 `src/scripts/train/` 解决的是两类不同的问题：

- **官方脚本**：面向外部世界复现已发表的模型。数据路径公开、启动方式统一（torchrun）、只有一种行为（训练），用 `--dry-run` 标志预览。
- **内部脚本**：面向 AI2 员工的日常实验迭代。数据在内部文件系统（Weka/GCS）、要方便地提交到 Beaker 集群、checkpoint 目录按用户名自动隔离、配置基线写在代码常量里而不是命令行。

因此内部脚本进化出了**子命令工作流**：你在本地改代码/常量 → `dry_run` 审阅最终配置 → `launch` 提交到 Beaker（远端克隆当前 commit、现场安装、用 torchrun 跑 `train` 子命令）→ 本地 follow 日志。

这个目录有两条重要公告，见 [src/scripts/train/README.md:3-7](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/README.md#L3-L7)：

> The scripts in this folder use an internal module (`olmo_core.internal`), which is subject to breaking changes without notice, and reference data paths that are only accessible to Ai2 employees, so they won't work out-of-the-box for external users.

翻译成三个事实：

1. `olmo_core.internal` 是随包发布的内部模块（在 `src/olmo_core/internal/` 里，`pip install` 后就能 import），但它**不承诺 API 稳定性**。
2. 内部脚本引用的数据路径只有 Ai2 员工能访问——外部用户跑不通训练本身是预期行为。
3. README 的用法约定（[src/scripts/train/README.md:9-12](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/README.md#L9-L12)）：大部分脚本命令行 API 一致但不保证；**不带参数运行脚本会打印 usage**。

#### 4.1.2 核心流程

以 `template.py` 为例，一次完整的内部脚本生命周期：

```text
本地（你的笔记本电脑）
  python my-train.py dry_run run01 --launch.num_nodes=2
      └─ prepare_cli_environment() → build_config() → 打印配置 → 退出（不碰 GPU/数据）
  python my-train.py launch run01 --launch.num_nodes=2
      └─ prepare_cli_environment() → build_config() → config.launch.launch(follow=True)
          └─ 提交 Beaker 任务，远端命令 = "python my-train.py train run01 --launch.num_nodes=2"

远端（Beaker 集群容器，由 Gantry recipe 驱动）
  ① 从预构建镜像启动容器（镜像只含 CUDA 依赖，不含源码）
  ② git clone 你的仓库（当前 commit；工作树必须干净）
  ③ pip install -e .
  ④ torchrun --nproc-per-node=8 python my-train.py train run01 ...
      └─ 每个 rank：prepare_training_environment() → build_config() → train(config)
```

注意关键设计：**`launch` 提交的远端命令就是「同一份脚本 + `train` 子命令 + 原样的 overrides」**。训练逻辑只写一遍，`launch` 只是把它的执行位置搬到集群上。

#### 4.1.3 源码精读

模板文件开头的 docstring 就说明了它的用途——复制并改造成你自己的脚本：

[src/scripts/train/template.py:1-4](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/template.py#L1-L4) ——「Template training script. Please copy and modify and for your own needs. Run this script without any arguments to see its usage.」

它的 import 揭示了内部脚本与官方脚本唯一的结构性差别——多了 `launch` 这块积木和 `internal.common` 的路径工具：

[src/scripts/train/template.py:15-29](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/template.py#L15-L29)

```python
from olmo_core.internal.common import (
    build_launch_config,      # 组装 BeakerLaunchConfig
    get_beaker_username,     # 从 Beaker 客户端取当前用户名
    get_root_dir,            # 按集群决定 checkpoint 根目录（Weka 或 GCS）
    get_work_dir,            # 决定数据集缓存的 work_dir
)
from olmo_core.train import (
    TrainerConfig,
    prepare_cli_environment,        # 本讲主角之一
    prepare_training_environment,   # 本讲主角之二
    teardown_training_environment,
)
```

`__main__` 块是整个模式的骨架——先解析子命令，再按子命令决定环境准备方式，最后分发：

[src/scripts/train/template.py:224-271](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/template.py#L224-L271)

```python
script, cmd, run_name, *overrides = sys.argv

if cmd == "train":
    prepare_training_environment()   # 训练身份：初始化进程组 + CLI 环境
else:
    prepare_cli_environment()        # 本地身份：只准备 CLI 环境

config = build_config(script, run_name, overrides)
log.info(config)

if cmd == "train":
    train(config)
    teardown_training_environment()
elif cmd == "launch":
    launch(config)
elif cmd == "dry_run":
    pass                      # 配置已经打印过了，直接退出
else:
    print(usage)
    sys.exit(1)
```

usage 文本（[src/scripts/train/template.py:225-246](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/template.py#L225-L246)）给出了三个典型命令：

```bash
# 打印最终配置
python src/scripts/train/template.py dry_run run01 --launch.num_nodes=2
# 提交 Beaker 批处理任务
python src/scripts/train/template.py launch run01 --launch.num_nodes=2
# 本地直接训练（例如在 Beaker 交互式会话里）
torchrun --nproc-per-node=8 src/scripts/train/template.py train run01 --launch.num_nodes=2
```

注意：`train` 的说明是「This should usually not be called directly」——正常迭代中它总是由 `launch` 在远端间接触发，或由你在已经配好 GPU 的交互式会话里手动运行。

`launch` 复用 `train` 的证据在 `build_config` 内部——`cmd=[script, "train", run_name, *overrides]`：

[src/scripts/train/template.py:185-194](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/template.py#L185-L194)

```python
return ExperimentConfig(
    ...,
    launch=build_launch_config(
        name=run_name,
        root_dir=root_dir,
        cmd=[script, "train", run_name, *overrides],   # 远端要执行的命令
        cluster=BEAKER_CLUSTER,
        ...
    ),
).merge(overrides)
```

#### 4.1.4 代码实践

**实践目标**：亲眼确认「不带参数 = 打印 usage」这条约定，并对比两代脚本的命令行签名。

**操作步骤**：

1. 确认你按 u1-l2 做过 `pip install -e '.[all]'`——`beaker`/`gantry` 是可选依赖组（[pyproject.toml:61](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/pyproject.toml#L61) 定义 `beaker` extra，`all` 是并集，见 [pyproject.toml:91](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/pyproject.toml#L91)），而 `template.py` 顶部 import 的 `olmo_core.internal.common` 会在模块加载时连带 import `beaker` 与 `gantry`（见 [src/olmo_core/launch/beaker.py:21-28](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L21-L28)）。没装这个 extra，连 usage 都打不出来（import 直接失败）。
2. 运行 `python src/scripts/train/template.py`（不带任何参数）。
3. 再看一个现代内部脚本的 usage：阅读 [src/olmo_core/internal/experiment.py:510-524](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/experiment.py#L510-L524) 中 `main()` 的 usage 文本，对比命令行签名差异。

**需要观察的现象**：

- 第 2 步应打印 usage 并以退出码 1 结束（`len(sys.argv) < 3` 分支，[src/scripts/train/template.py:248-251](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/template.py#L248-L251)）。输出形如 `python template.py [dry_run|launch|train] RUN_NAME [OVERRIDES...]`。
- 模板签名是 `子命令 RUN_NAME`，而现代脚本是 `子命令 RUN_NAME CLUSTER`（usage 里写作 `python {sys.argv[0]} {SubCmd.launch} run01 ai2/neptune --launch.num_nodes=2`；参数检查为 `len(sys.argv) < 4`，见 [src/olmo_core/internal/experiment.py:526-532](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/experiment.py#L526-L532)）。模板把集群写死在模块常量 `BEAKER_CLUSTER` 里，现代脚本把它提成了位置参数。

**预期结果**：两份 usage 输出（命令本身无法在讲义生成环境中验证，**待本地验证**）。

#### 4.1.5 小练习与答案

**练习 1**：`launch` 子命令为什么不需要重新实现任何训练逻辑？

**答案**：因为 `build_config()` 在组装 `BeakerLaunchConfig` 时，把远端命令写成了 `[script, "train", run_name, *overrides]`（[template.py:188](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/template.py#L188)）——也就是「同一份脚本、`train` 子命令、同一组 overrides」。集群容器里跑的就是那条命令，训练逻辑自然复用。

**练习 2**：`dry_run` 分支的函数体只有一句 `pass`（[template.py:267-268](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/template.py#L267-L268)），那配置是在哪里打印的？

**答案**：在分发之前——`config = build_config(...)` 之后立刻 `log.info(config)`（[template.py:259-260](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/template.py#L259-L260)）。三个子命令都会先经过这两行，所以 `dry_run` 只需什么都不做、自然退出。

**练习 3**：为什么内部脚本被明确告知「外部用户开箱跑不通」，却仍然值得学习？

**答案**：三点：(a) 它是 OLMo/OLMoE/Molmo 系列模型真实训练配方的所在地，读懂它才能对照论文理解超参；(b) 它的子命令工作流（dry_run/launch/prep 分离）与「把可复现性做进配置」的工程思想可以搬到任何集群环境；(c) `dry_run` 路径经少量适配后外部用户也能跑通（第 5 节实践）。

### 4.2 环境准备的三层设计：prepare_cli_environment 与 prepare_training_environment

#### 4.2.1 概念说明

「环境准备」是训练脚本里最容易被忽视、却最容易出事的部分：日志格式、异常钩子、分布式进程组、随机种子……OLMo-core 把它拆成了清晰的两层加一个收尾：

| 函数 | 位置 | 职责 | 谁调用 |
| --- | --- | --- | --- |
| `prepare_cli_environment()` | `olmo_core.utils` | 只做「脚本该有的素质」：日志、异常、警告、环境变量、补丁——**不碰分布式** | dry_run / launch / prep / 官方脚本的 `--dry-run` |
| `prepare_training_environment()` | `olmo_core.train` | 在 CLI 环境之上叠加：多进程 spawn 设置、**进程组初始化**、可选播种 | train（torchrun 的每个 rank） |
| `teardown_training_environment()` | `olmo_core.train` | 训练结束后销毁进程组 | train 收尾 |

为什么 `dry_run` 不能用 `prepare_training_environment()`？因为它会调用 `init_distributed()` 初始化进程组——你没有在 torchrun 下、没有 GPU，进程组初始化既没必要也可能失败。反过来，`train` 为什么不能只用 `prepare_cli_environment()`？因为没有进程组，FSDP/DDP 都无法工作。

#### 4.2.2 核心流程

```text
prepare_training_environment(backend="cpu:gloo,cuda:nccl", timeout=15min)
 ├─ mp.set_start_method("spawn")          # 规避数据加载器段错误
 ├─ init_distributed(backend, timeout)    # 创建进程组 + set_device
 │    （backend=None 时退化为 torch.set_default_device()）
 ├─ prepare_cli_environment()             # ← 内部复用 CLI 层！
 │    ├─ setup_logging()                  # LOG_FILTER_TYPE 默认 rank0_only
 │    ├─ install_excepthook()
 │    ├─ filter_warnings()
 │    ├─ set_env_variables()
 │    ├─ patch_torch_stream_custom_ops()
 │    └─ add_cached_path_clients()
 ├─ add_cached_path_clients()             # cached-path 客户端（S3/GCS 等）
 └─ seed? → seed_all(seed)
```

重要：训练环境准备**内部调用**了 CLI 环境准备——两层不是并列而是叠加。

#### 4.2.3 源码精读

CLI 层的定义在 `olmo_core.utils`：

[src/olmo_core/utils.py:608-644](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/utils.py#L608-L644)

```python
def prepare_cli_environment(log_filter_type: Optional[LogFilterType] = None):
    ...
    rich.reconfigure(width=max(rich.get_console().width, 180), soft_wrap=True)
    setup_logging(log_filter_type=log_filter_type)
    install_excepthook()
    filter_warnings()
    set_env_variables()
    patch_torch_stream_custom_ops()
    add_cached_path_clients()
```

逐项说明（docstring 在 [utils.py:609-633](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/utils.py#L609-L633)）：

- `setup_logging`：初始化 rich 日志；`log_filter_type` 默认取环境变量 `LOG_FILTER_TYPE`，未设置则 `rank0_only`——**多 rank 下只有 rank0 打 INFO 级日志，但所有 rank 都会打 WARNING 及以上**（这是排查分布式问题时的重要约定）。
- `install_excepthook`：未捕获异常时打印完整堆栈（而不是静默死掉）。
- `filter_warnings`：过滤已知噪音警告。
- `set_env_variables` / `patch_torch_stream_custom_ops`：设置/修补 torch 运行时行为（后者修补 torch 自定义算子流查找的兼容性问题）。
- `add_cached_path_clients`：注册 cached-path 的远程文件系统客户端，让 `gs://...`、`weka://...` 路径可用。

训练层的定义在 `olmo_core.train` 包门面里：

[src/olmo_core/train/\_\_init\_\_.py:85-148](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/train/__init__.py#L85-L148)

```python
def prepare_training_environment(*, seed=None, backend="cpu:gloo,cuda:nccl",
                                timeout=timedelta(minutes=15), ...):
    ...
    mp.set_start_method("spawn", force=True)        # 规避 LUMI 上的 dataloader 段错误
    if backend is not None:
        init_distributed(backend=backend, timeout=timeout, ...)   # ← 进程组在这里
    else:
        torch.set_default_device(get_default_device())             # 非分布式退化
    prepare_cli_environment(log_filter_type=log_filter_type)      # ← 复用 CLI 层
    ...
    if seed is not None:
        seed_all(seed)
```

backend 默认 `"cpu:gloo,cuda:nccl"` 是个实用细节（[train/\_\_init\_\_.py:110-115](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/train/__init__.py#L110-L115)）：GPU 集合通信走 NCCL 的同时保留一个 CPU 的 Gloo 后端，让异步 checkpoint、簿记等低频集合通信不阻塞训练。`init_distributed` 的加固细节在 u7-l3 已讲过，此处只记「set_device 先于建组」的时机契约即可。

收尾函数很薄：

[src/olmo_core/train/\_\_init\_\_.py:151-156](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/train/__init__.py#L151-L156) —— 只在 `is_distributed()` 时 `dist.destroy_process_group()`。

播种子函数：

[src/olmo_core/utils.py:209-224](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/utils.py#L209-L224) —— `seed_all` 同时播种 `random`、`numpy`、`torch`（含 `torch.cuda.manual_seed_all`），并校验 seed 在 \([0, 2^{32}-1]\) 区间。注意 `prepare_training_environment` 的 `seed` 参数与脚本里显式调用 `seed_all(config.init_seed)` 是两条独立的播种路径；template 的 `train()` 选择后者（见 4.4 节）。

**与官方脚本的对照**（u9-l1 的 `script_utils.main()`）：

- [src/olmo_core/script_utils.py:112-119](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/script_utils.py#L112-L119)：`--dry-run` → `prepare_cli_environment()` → 打印配置 → `return`。
- [src/olmo_core/script_utils.py:135-139](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/script_utils.py#L135-L139)：非 dry-run → 按 CUDA 可用性选 backend → `prepare_training_environment(...)`。

结构完全同构：官方脚本用**标志**（`--dry-run` 与否）切换身份，内部脚本用**子命令**（`train` 与否）切换身份，切换的都是同一件事——要不要初始化进程组。

#### 4.2.4 代码实践

**实践目标**：源码阅读型实践——画出两条路径的环境准备时序，确认「叠加」关系。

**操作步骤**：

1. 从 [src/scripts/train/template.py:254-257](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/template.py#L254-L257) 出发，分别追踪 `dry_run` 与 `train` 两个子命令进入的环境准备函数。
2. 在 [src/olmo_core/train/\_\_init\_\_.py:131-145](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/train/__init__.py#L131-L145) 中找到 `prepare_cli_environment` 的调用点，确认它在进程组初始化之后。
3. 查一下你当前 shell 有没有设置 `LOG_FILTER_TYPE`：`echo $LOG_FILTER_TYPE`（多半为空）——据此判断：若你跑 8 卡训练，rank 3 上的 `log.info` 会出现在控制台吗？

**需要观察的现象**：

- 第 3 步的答案：环境变量为空时默认 `rank0_only`，rank 3 的 INFO 日志不会出现；但 rank 3 的 `log.warning` 会（[utils.py:627-633](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/utils.py#L627-L633) 的 docstring 明确写了这条规则）。

**预期结果**：一张两栏时序图——左栏 `dry_run`：`prepare_cli_environment` 的 6 个子步骤；右栏 `train`：spawn → init_distributed → 同样的 6 个子步骤 → 可选播种。第 3 步的实际输出**待本地验证**。

#### 4.2.5 小练习与答案

**练习 1**：如果 `train` 子命令误用了 `prepare_cli_environment()`，会发生什么？

**答案**：进程组不会被创建。`train_module.build(model)` 里的 FSDP/HSDP 并行化（u6-l2）与 `data_loader.build(..., dp_process_group=...)` 都需要 DP 进程组，构建时就会失败或退化为单进程；即使侥幸跑起来，多 rank 之间也没有任何同步原语可用。

**练习 2**：`teardown_training_environment()` 为什么只在 `is_distributed()` 为真时做事？

**答案**：因为 `train_single` 这类路径用 `prepare_training_environment(backend=None)`，从未创建进程组（退化为 `torch.set_default_device`，见 [train/\_\_init\_\_.py:134-135](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/train/__init__.py#L134-L135)）；对不存在的进程组调 `destroy_process_group()` 无意义甚至报错。收尾函数与准备路径严格对称。

**练习 3**：为什么官方脚本与内部脚本「切换身份」的方式不同，但调用的环境准备函数却一样？

**答案**：因为两种模式的需求本质相同——要么「只看配置」（无进程组），要么「真训练」（有进程组）。差异只在交互习惯：官方脚本面向公众，单一行为 + 标志足够；内部脚本面向高频迭代，子命令天然支持 `launch`/`prep` 这类新行为扩展（见 4.5 节），且 argparse 无需为每个行为定义标志。

### 4.3 template.py 骨架：常量区、ExperimentConfig 与 build_config

#### 4.3.1 概念说明

`template.py` 的设计哲学是**把「你的实验」与「框架接线」分离**：文件顶部 35 行常量区是留给你的画板，下面 180 行是「大多数情况下不需要动」的脚手架（[template.py:83](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/template.py#L83) 明确写着 `# NOTE: in most cases you shouldn't need to edit below this line.`）。

`ExperimentConfig` 依然是熟悉的五块积木 + `init_seed`，但比官方版多了一块 `launch`：

[src/scripts/train/template.py:86-94](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/template.py#L86-L94)

```python
@dataclass
class ExperimentConfig(Config):
    launch: BeakerLaunchConfig          # ← 内部脚本独有的第六块积木
    model: TransformerConfig
    dataset: NumpyDatasetConfig
    data_loader: NumpyDataLoaderConfig
    train_module: TransformerTrainModuleConfig
    trainer: TrainerConfig
    init_seed: int = 12536
```

`launch` 进配置树意味着它也享受 u2-l3 的 dotlist 覆盖：`--launch.num_nodes=2` 就是在改这块积木的字段。

#### 4.3.2 核心流程

`build_config(script, run_name, overrides)` 的装配顺序：

```text
1. 解析存储三件套（internal/common.py）
   get_root_dir(BEAKER_CLUSTER) → Weka 集群给 /weka/oe-training-default/ai2-llm，
                                  其他（含 GCS）给 gs://ai2-llm
   get_work_dir(root_dir)      → URL 根目录给 ./dataset-cache，
                                  Weka 根目录给 {root}/checkpoints/{user}/dataset-cache
   get_beaker_username()       → None（无凭证时）或你的 Beaker 用户名
2. dataset   = NumpyFSLDatasetConfig（FSL 定长切块，u4-l1）
3. data_loader = NumpyDataLoaderConfig（token 计的 global_batch_size，u4-l1）
4. train_module = TransformerTrainModuleConfig（optim + scheduler + HSDP dp_config，u6-l2）
5. trainer   = TrainerConfig（save_folder 按 beaker_user 命名空间隔离 + 回调链，u6-l3）
6. launch    = build_launch_config(cmd=[script, "train", run_name, *overrides])
7. ExperimentConfig(...).merge(overrides)   ← dotlist 覆盖最后统一生效
```

第 7 步的顺序很关键：**先按代码基线组装，再用命令行 overrides 统一 merge**，所以命令行永远赢——这正是 u2-l3「代码定基线、命令行微调」模式。

#### 4.3.3 源码精读

常量区一览：

[src/scripts/train/template.py:53-77](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/template.py#L53-L77)

```python
CHECKPOINT: Optional[str] = None   # 从已有 checkpoint 初始化新 run（如 anneal）
SEQUENCE_LENGTH = 4096
TOKENIZER_CONFIG = TokenizerConfig.dolma2()
DATA_PATHS: List[str] = []        # 你的 .npy 预分词数据路径
GLOBAL_BATCH_SIZE = 1024 * SEQUENCE_LENGTH
RANK_MICROBATCH_SIZE = 8 * SEQUENCE_LENGTH
MODEL_CONFIG = TransformerConfig.olmo2_1B(vocab_size=TOKENIZER_CONFIG.padded_vocab_size())
LEARNING_RATE = 4e-4
BEAKER_CLUSTER = "ai2/jupiter"
NUM_NODES = 1
COMET_PROJECT: Optional[str] = None   # 设置后启用 Comet 日志
WANDB_PROJECT: Optional[str] = None   # 设置后启用 W&B 日志
```

`build_config` 的开头是三条内部路径规则：

[src/scripts/train/template.py:97-101](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/template.py#L97-L101)

```python
root_dir = get_root_dir(BEAKER_CLUSTER)
work_dir = get_work_dir(BEAKER_CLUSTER)
beaker_user = get_beaker_username()
assert beaker_user is not None      # ← 外部用户的第一个拦路虎（第 5 节实践处理它）
```

三条规则的实现在 `internal/common.py`。`get_root_dir` 按集群标签选存储后端：

[src/olmo_core/internal/common.py:34-44](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/common.py#L34-L44) —— 集群带 `storage:weka` 标签 → 返回 `/weka/oe-training-default/ai2-llm`；**任何不以 `ai2/` 开头的集群名**直接返回 `gs://ai2-llm`，不触碰 Beaker API（这是第 5 节本地适配的依据）。

[src/olmo_core/internal/common.py:26-31](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/common.py#L26-L31) —— `get_beaker_username()` 用 `@lru_cache` 缓存结果，`except BeakerError: return None`：没有 Beaker 凭证时**不抛错、返回 None**，失败被推迟到调用方的 assert。

`get_work_dir` 给数据集缓存（doc lengths、索引等，见 u4-l1 的 `prepare()`）找位置：

[src/olmo_core/internal/common.py:47-53](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/common.py#L47-L53) —— 根目录是 URL（如 `gs://...`）就退化到本地 `./dataset-cache`；Weka 根目录则落在按用户名隔离的子目录里。

trainer 配置链是「回调系统」的现场应用（u6-l3）：

[src/scripts/train/template.py:137-177](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/template.py#L137-L177)

```python
trainer_config = (
    TrainerConfig(
        save_folder=f"{root_dir}/checkpoints/{beaker_user.lower()}/{run_name}",  # 按用户名隔离
        save_overwrite=True,
        ...
    )
    .with_callback("gpu_monitor", GPUMemoryMonitorCallback())
    .with_callback("checkpointer", CheckpointerCallback(save_interval=1000, ...))
    .with_callback("comet", CometCallback(..., enabled=COMET_PROJECT is not None))  # 常量区开关
    .with_callback("wandb", WandBCallback(..., enabled=WANDB_PROJECT is not None))
    .with_callback("config_saver", ConfigSaverCallback())
    .with_callback("garbage_collector", GarbageCollectorCallback())
    .with_callback("beaker", BeakerCallback())
    .with_recommended_evals(TOKENIZER_CONFIG, SEQUENCE_LENGTH, BEAKER_CLUSTER)
)
```

两个值得注意的设计：

1. **save_folder 自动按用户名命名空间隔离**——多人共享同一集群时不会互相覆盖 checkpoint。
2. **日志回调的 enabled 由常量区的 `None`/非 `None` 驱动**——回调对象始终挂载（保住配置序列化），只是开关不同（u6-l3 的 CallbackConfig 双层模式）。

`build_launch_config` 组装 Beaker 提交所需的全部信息：

[src/olmo_core/internal/common.py:56-72](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/common.py#L56-L72) 是签名（集群、工作区、预算、节点数、镜像默认 `OLMoCoreBeakerImage.stable`）；

[src/olmo_core/internal/common.py:86-91](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/common.py#L86-L91) —— `beaker_user is None` 时直接 `raise RuntimeError("Environment not configured correctly for Beaker, you may be missing the BEAKER_TOKEN env var.")`——这是外部用户的**第二个**拦路虎；

[src/olmo_core/internal/common.py:140-161](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/common.py#L140-L161) —— 最终的 `BeakerLaunchConfig`：`num_gpus=8`（每节点 8 卡）、`allow_dirty=False`（工作树必须干净）、`shared_filesystem=not is_url(root_dir)`（Weka 是共享文件系统、GCS 不是——这会影响 checkpoint 路径语义，呼应 u6-l4）。

#### 4.3.4 代码实践

**实践目标**：审计 `build_config`，发现模板里的一个「装饰性常量」。

**操作步骤**：

1. 阅读 [src/scripts/train/template.py:117-135](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/template.py#L117-L135)，找到 `rank_microbatch_size` 的取值。
2. 对比常量区 [template.py:62](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/template.py#L62) 的 `RANK_MICROBATCH_SIZE = 8 * SEQUENCE_LENGTH`。
3. 回答：改常量区的 `RANK_MICROBATCH_SIZE` 会影响实际训练吗？

**需要观察的现象与预期结果**：

- 不会。`build_config` 里硬编码了 `rank_microbatch_size=16 * SEQUENCE_LENGTH`（[template.py:118](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/template.py#L118)），常量区定义的 `RANK_MICROBATCH_SIZE` 根本没有被引用。这是模板自身的小瑕疵——**复制模板后请把这一处接线检查一遍**，否则你会在常量区改了个寂寞。顺带一提，现代脚本 `OLMo2-1B.py` 用 `rank_microbatch_size = 8 * common.max_sequence_length` 并按 GPU 型号翻倍（[OLMo2-1B.py:31-35](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/OLMo2/OLMo2-1B.py#L31-L35)），接线是干净的。

#### 4.3.5 小练习与答案

**练习 1**：`--launch.num_nodes=2` 这个覆盖会改几处地方？

**答案**：一处生效、两处可见。merge 发生在 `ExperimentConfig(...).merge(overrides)`（[template.py:194](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/template.py#L194)）——只改配置树里 `launch.num_nodes` 这一个值。但它在两个场合被消费：dry_run 时你会在打印出的配置里看到它；launch 时它会随 `BeakerLaunchConfig` 一起决定集群申请几个节点。另注意 overrides 同时被塞进了远端命令 `cmd=[script, "train", run_name, *overrides]`，所以远端的 `train` 子命令会再次 merge 它——同一份覆盖本地远端各执行一次，结果一致。

**练习 2**：`get_root_dir` 为什么要把「集群是否有 weka 标签」翻译成「本地路径还是 URL」？

**答案**：因为下游大量逻辑按 `is_url(root_dir)` 分叉：`get_work_dir` 决定数据集缓存落在哪里（共享文件系统 vs 本地临时目录）；`build_launch_config` 据此设置 `shared_filesystem`（决定 checkpoint 是直写共享盘还是要上传，见 u6-l4）；官方脚本的 `main()` 也按 `is_url(save_folder)` 决定 work_dir 与进程组的 shared_filesystem 参数。把「物理存储形态」集中在一处解析，下游全部拿语义化结果，避免每个脚本重复写 if/else。

**练习 3**：如果两个员工用同一个 `run_name` 各自 `launch`，会互相覆盖 checkpoint 吗？

**答案**：不会。save_folder 是 `f"{root_dir}/checkpoints/{beaker_user.lower()}/{run_name}"`（[template.py:139](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/template.py#L139)），用户名这一层天然隔离了两个人的目录。

### 4.4 train 与 launch：本地训练与远程提交的两条路径

#### 4.4.1 概念说明

分发之后，`train` 与 `launch` 是两条完全不同的执行路径：

- **`train(config)`**：真正的训练入口，在 torchrun 拉起的每个 rank 进程里执行一遍。内容与 u1-l4 的示例 `train.py` 高度同构：播种 → 构建组件 → 注入配置存档 → 恢复 checkpoint → `trainer.fit()`。
- **`launch(config)`**：一行代码的「集群客户端」——把配置提交给 Beaker 然后盯日志。它自己不训练。

还有一个容易混淆的模块常量 `CHECKPOINT`（[template.py:53-55](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/template.py#L53-L55)）：它对应官方脚本 `ExperimentConfig.load_path` 的语义（从已有权重**初始化新 run**，如 anneal），而**重启同一个 run 不需要它**——只要 `save_folder` 没变，续训自动发生。

#### 4.4.2 核心流程

`train` 子命令的一次完整执行：

```text
（每个 rank 各自执行）
prepare_training_environment()
build_config() → log.info(config)
train(config):
  ① seed_all(config.init_seed)          # 全局播种（Python/NumPy/PyTorch RNG）
  ② model = config.model.build(init_device="meta")   # 先在 meta 设备占位
  ③ train_module = config.train_module.build(model)  # 并行化 + 优化器在此构建
  ④ dataset = config.dataset.build()
  ⑤ data_loader = config.data_loader.build(dataset, dp_process_group=train_module.dp_process_group)
  ⑥ trainer = config.trainer.build(train_module, data_loader)
  ⑦ config_dict → ConfigSaverCallback.config      # 配置随 checkpoint 落盘
  ⑧ 若 CHECKPOINT 设了且 save_folder 里没有 checkpoint：trainer.load_checkpoint(CHECKPOINT)
  ⑨ trainer.fit()                        # 内部自带 save_folder 恢复逻辑
teardown_training_environment()
```

`launch` 子命令：

```text
launch(config):
  config.launch.launch(follow=True)
    → get_beaker_client → 构建 Gantry recipe（clone + install + torchrun 包装）
    → recipe.launch(...)：提交 Beaker，follow=True 时流式打印远端日志直到结束
```

#### 4.4.3 源码精读

`train()` 全文（[src/scripts/train/template.py:197-217](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/template.py#L197-L217)）：

```python
def train(config: ExperimentConfig):
    seed_all(config.init_seed)

    model = config.model.build(init_device="meta")
    train_module = config.train_module.build(model)
    dataset = config.dataset.build()
    data_loader = config.data_loader.build(dataset, dp_process_group=train_module.dp_process_group)
    trainer = config.trainer.build(train_module, data_loader)

    config_dict = config.as_config_dict()
    cast(ConfigSaverCallback, trainer.callbacks["config_saver"]).config = config_dict

    if CHECKPOINT is not None and not trainer.maybe_load_checkpoint(trainer.save_folder):
        trainer.load_checkpoint(CHECKPOINT)

    trainer.fit()
```

要点逐条对应：

- 构建顺序「模型（meta 占位）→ train_module → dataset → data_loader → trainer」与 u1-l4 完全一致：train_module 的 `build` 必须夹在模型与优化器之间，因为并行化要改造模型（u6-l2）；data_loader 需要 DP 进程组，而进程组在 train_module 里初始化。
- `ConfigSaverCallback` 拿到 `as_config_dict()`（带 `_CLASS_`/`type` 双线索的存档格式，u2-l1/u2-l2）——配置会写进每个 checkpoint 目录，形成 u9-l1 讲过的可复现审计闭环。
- 第 ⑧ 步的注释（[template.py:53-54](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/template.py#L53-L54)）写明了双路径语义：`maybe_load_checkpoint(save_folder)` 命中 → 这是同一 run 的重启，跳过；没命中且设了 `CHECKPOINT` → 从旧 checkpoint 初始化新 run。注意 `trainer.fit()` **内部也有同样的恢复逻辑**（[src/olmo_core/train/trainer.py:696-728](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/train/trainer.py#L696-L728)：先试 save_folder——恢复 trainer 与优化器状态；再退回 load_path——不恢复 trainer 状态），且被 `self.checkpoint_loaded` 闩住不会重复加载。

`launch()` 全文只有一行：

[src/scripts/train/template.py:220-221](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/template.py#L220-L221)

```python
def launch(config: ExperimentConfig):
    config.launch.launch(follow=True)
```

`follow=True` 的含义见 [src/olmo_core/launch/beaker.py:513-538](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L513-L538) 的 docstring：「Stream the logs and follow the experiment until completion」。不 follow 的话，命令提交完就返回，你之后自己去 Beaker 面板看日志。

两个防御性检查值得记住（深入在 u9-l3，此处先点名）：

- [src/olmo_core/launch/beaker.py:592-595](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L592-L595) —— **dirty 工作树直接拒绝提交**（`allow_dirty=False` 时）：因为远端是「克隆当前 commit」，你本地未提交的改动不会被带上去，训练的将不是你眼前看到的代码——与其静默不一致，不如报错。想强行提交需显式 `allow_dirty=True`。
- [src/olmo_core/launch/beaker.py:586-590](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L586-L590) —— **torchrun 自动包装规则**：`num_gpus > 1` 或（`num_gpus >= 1` 且 `num_nodes > 1`）时自动用 torchrun 包一层；单进程任务裸跑 Python。这就是为什么模板 usage 里本地训练示例写着 `torchrun --nproc-per-node=8 ... train ...`，而 `prep` 这类单进程任务不需要。

#### 4.4.4 代码实践

**实践目标**：源码对照——把 `template.train()` 与官方 `script_utils.main()` 的训练路径并排读，找出三处差异。

**操作步骤**：

1. 左边打开 [src/scripts/train/template.py:197-217](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/template.py#L197-L217)，右边打开 [src/olmo_core/script_utils.py:139-169](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/script_utils.py#L139-L169)。
2. 逐行对照：播种、组件构建顺序、ConfigSaver 注入方式、checkpoint 恢复逻辑、`trainer.fit()`、teardown。

**需要观察的现象与预期结果**（答案型实践，读源码即可完成）：

- 差异 1：**播种时点**——模板在 `train()` 内显式 `seed_all(config.init_seed)`；官方版在 `main()` 里 `prepare_training_environment` 之后 `seed_all`。
- 差异 2：**ConfigSaver 注入**——模板按回调名直取 `trainer.callbacks["config_saver"]`；官方版遍历回调找 `ConfigSaverCallback` 实例取第一个。
- 差异 3：**checkpoint 双路径的来源**——模板用模块常量 `CHECKPOINT` + 显式 `maybe_load_checkpoint(save_folder)`；官方版用 `config.load_path` + `trainer.no_checkpoints` 判断（[script_utils.py:159-163](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/script_utils.py#L159-L163)），且把恢复兜底交给了 `fit()` 自身。
- 其余（构建顺序、fit、teardown）两者完全一致——再次印证「一次实验 = 一份 ExperimentConfig」的稳定性。

#### 4.4.5 小练习与答案

**练习 1**：一个 Beaker 任务被抢占（preemption）后重启，远端会发生什么？需要人工干预吗？

**答案**：不需要（前提是 `save_folder` 未变）。重启后 Gantry 重新跑 `train` 子命令，`trainer.fit()` 内部发现 save_folder 里有 ephemeral/永久 checkpoint 就自动恢复（u6-l4 的 LoadStrategy.if_available 默认语义；模板没改 `load_strategy`）。这正是 [template.py:54](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/template.py#L54) 注释「You do NOT need to set this（CHECKPOINT）on a restart of the same run」的含义。

**练习 2**：为什么 `launch` 明明在本地执行，却要用 `prepare_cli_environment()` 而不是什么都不调用？

**答案**：三个理由：(a) launch 后要 follow 远端日志，`setup_logging` 决定日志的呈现与过滤；(b) `install_excepthook` 保证 Ctrl-C 或异常时能看到完整堆栈而不是卡死；(c) launch 前要打印配置（`log.info(config)`），没有日志系统这条就看不见。此外它还统一了 `LOG_FILTER_TYPE` 等环境变量语义。

**练习 3**：`follow=True` 与 `follow=False` 各适合什么场景？

**答案**：`follow=True`（模板默认）：交互式开发，盯着日志看到底，任务失败立刻知道；缺点是占着终端、网络断了会话中断（Beaker 任务本身继续跑）。`follow=False`：提交一批实验后关电脑走人，事后在 Beaker 面板或用 Slack 通知看结果——正式的长时间训练更常用这种。

### 4.5 完整子命令集：SubCmd、prep 与 builder 组合模式

#### 4.5.1 概念说明

`template.py` 只有 3 个子命令，但 AGENTS.md 里介绍的内部脚本工作流是 5 个子命令（`launch` / `train` / `train_single` / `prep` / `dry_run`）。多出来的子命令来自哪里？来自 `olmo_core.internal.experiment` 框架——仓库里真实的内部脚本大多**不自己写 `__main__` 分发逻辑**，而是把配置拆成几个「builder 函数」，交给框架的 `main(config_builder=...)` 统一处理，从而免费获得全部 7 个子命令：

| 子命令 | 在哪里执行 | 做什么 |
| --- | --- | --- |
| `dry_run` | 本地 | 打印最终配置（含参数量统计）后退出 |
| `launch` | 本地 | 提交 `train` 到 Beaker 并 follow 日志 |
| `train` | 集群（torchrun） | 完整训练（与模板的 train 相同） |
| `train_single` | 本地单设备 | 单 GPU/CPU/MPS 训练：自动禁用 DP/TP，不开进程组 |
| `prep` | 本地或集群 | 只构建数据加载器并预热缓存，不训练——省下 GPU 上的等待时间 |
| `launch_prep` | 本地 | 提交一个 **0 GPU** 的 Beaker 任务去远端跑 `prep`（冷缓存时尤其有用） |
| `eval_checkpoints` | 本地/集群 | 对一组已有 checkpoint 做评测（本讲不展开） |

`prep` 为什么值得单独存在？回顾 u4-l1：`NumpyDataset.prepare()` 要为 `generate_doc_lengths` 等功能扫描全部数据文件生成索引缓存；对 TB 级数据这可能耗时数小时。如果放任它发生在训练任务里，8 张 H100 就在干等着 rank0 读数据——GPU 时间被浪费在 IO 上。`prep` 把这一步从训练时间线里剥离出去。

#### 4.5.2 核心流程

框架版 `main()` 的骨架（与模板手写的 `__main__` 逐行对应）：

```text
main(config_builder=...)
  ① script, cmd, run_name, cluster, *overrides = sys.argv
  ② cmd = SubCmd(cmd)；cli_context = CliContext(script, cmd, run_name, cluster, overrides)
  ③ config = config_builder(cli_context)        # 你的 builder 组合出 ExperimentConfig
  ④ cmd.prepare_environment(config)             # 子命令自解释环境准备
  ⑤ cmd.run(config)                             # 子命令自解释执行体
```

`SubCmd.prepare_environment` 的分发表（注意与模板的两分支对比）：

```text
launch / dry_run / prep / launch_prep → prepare_cli_environment()          # 本地身份
train                                  → prepare_training_environment(backend=config.backend,
                                                          timeout=process_group_timeout_seconds)
train_single                           → prepare_training_environment(backend=None)   # 单设备身份
```

`SubCmd.run` 的分发表：`dry_run` 打印配置+参数量后结束；`launch` 提交；`train`/`train_single` 训练（train_single 先把 `dp_config`/`tp_config` 置 None 并警告）；`prep` 只跑数据预热；`launch_prep` 把 launch 配置改成 0 GPU/1 节点、不用 torchrun 再提交。

#### 4.5.3 源码精读

子命令枚举与「远端要跑什么」的推导：

[src/olmo_core/internal/experiment.py:110-123](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/experiment.py#L110-L123)

```python
class SubCmd(StrEnum):
    launch = "launch"
    train = "train"
    train_single = "train_single"
    prep = "prep"
    launch_prep = "launch_prep"
    dry_run = "dry_run"
    eval_checkpoints = "eval_checkpoints"

    def post_launch_subcmd(self) -> "SubCmd":
        if self in (SubCmd.launch_prep, SubCmd.prep):
            return SubCmd.prep
        else:
            return SubCmd.train
```

`post_launch_subcmd()` 是模板里 `cmd=[script, "train", ...]` 的泛化：`launch` 的远端命令跑 `train`，`launch_prep` 的远端命令跑 `prep`。对应的 `CliContext.remote_cmd` 把它拼成完整命令行（[experiment.py:64-72](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/experiment.py#L64-L72)）。

环境准备分发表：

[src/olmo_core/internal/experiment.py:125-141](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/experiment.py#L125-L141)

```python
def prepare_environment(self, config: ExperimentConfig):
    if self in (SubCmd.launch, SubCmd.dry_run, SubCmd.prep, SubCmd.launch_prep):
        prepare_cli_environment()
    elif self == SubCmd.train:
        prepare_training_environment(
            backend=config.backend,                        # 默认 "cpu:gloo,cuda:nccl"
            timeout=timedelta(seconds=config.process_group_timeout_seconds),
        )
    elif self == SubCmd.train_single:
        prepare_training_environment(backend=None)         # 不建进程组
    ...
```

两个细节：`train` 的 backend 与超时从配置里来（框架版 `ExperimentConfig` 比 template 版多了 `run_name`、`backend`、`process_group_timeout_seconds` 三个字段，见 [experiment.py:97-107](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/experiment.py#L97-L107)）；而 `process_group_timeout_seconds` 的 docstring 直接点明了 `prep` 的用途——「Increase this for cold caches or **run prep first**」（[experiment.py:356-357](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/experiment.py#L356-L357)）：不 prep 的话，其他 rank 要在进程组超时窗口内等 rank0 准备数据集，冷缓存下可能超时。

执行体分发与 `train_single` 的自动降级：

[src/olmo_core/internal/experiment.py:143-182](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/experiment.py#L143-L182)

```python
def run(self, config: ExperimentConfig):
    if get_local_rank() == 0:
        print(config)                                    # dry_run 的输出比模板更丰富
        print(f"Total parameters: {config.model.num_params:,d} ...")   # 免实例化的参数量预算（u3-l2）
    if self == SubCmd.launch:
        launch(config)
    elif self == SubCmd.dry_run:
        pass
    elif self == SubCmd.train:
        train(config); teardown_training_environment()
    elif self == SubCmd.train_single:
        # dp_config / tp_config 单设备不可用，自动置 None 并打 warning
        train(config); teardown_training_environment()
    elif self == SubCmd.prep:
        prep(config)
    ...
```

`prep` 与 `launch_prep` 的实现都很短：

[src/olmo_core/internal/experiment.py:440-442](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/experiment.py#L440-L442)

```python
def prep(config: ExperimentConfig):
    data_loader = _build_data_loader(config)
    data_loader.reshuffle(epoch=1)     # 触发数据集 prepare() / 索引落盘（u4-l1）
```

[src/olmo_core/internal/experiment.py:433-437](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/experiment.py#L433-L437) —— `launch_prep` 把 launch 配置改成 `num_gpus=0`、`num_nodes=1`、`launch(torchrun=False)` 再提交：一个只花 CPU 时间钱的「预热」任务。

框架的 `build_config` 用**builder 函数组合**取代模板的「一个大函数」：

[src/olmo_core/internal/experiment.py:307-328](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/experiment.py#L307-L328)（签名：`common_config_builder` / `data_config_builder` / `model_config_builder` / `train_module_config_builder` / `trainer_config_builder` / `finalize_config`）——每个 builder 负责一块积木，`build_config` 负责拼装与最终 `merge(cli_context.overrides)`（[experiment.py:401](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/experiment.py#L401)）。

真实脚本 `OLMo2-1B.py` 就是四个小函数 + `functools.partial`：

[src/scripts/train/OLMo2/OLMo2-1B.py:108-119](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/OLMo2/OLMo2-1B.py#L108-L119)

```python
if __name__ == "__main__":
    config_builder = partial(
        build_config,                     # 框架的 build_config
        global_batch_size=GLOBAL_BATCH_SIZE,
        max_sequence_length=SEQUENCE_LENGTH,
        model_config_builder=build_model_config,                  # 本文件的 4 行函数
        train_module_config_builder=build_train_module_config,    # 本文件的 27 行函数
        trainer_config_builder=build_trainer_config,              # 本文件的 47 行函数
        include_default_evals=False,
    )
    main(config_builder=config_builder)
```

对照 template.py 的 100 行 `build_config`：数据/公共部分上收到框架（`build_common_components` + `build_default_data_components`，[experiment.py:191-269](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/experiment.py#L191-L269)），每个实验脚本只写「它与众不同的部分」。另注意 `build_common_components` 对 Beaker 缺失的处理——**这正是模板没做、而框架做了的防御**：

[src/olmo_core/internal/experiment.py:206-226](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/experiment.py#L206-L226)

```python
launch_config: Optional[BeakerLaunchConfig] = None
if beaker_user is not None:                    # ← 凭证缺失时 launch=None，而不是 assert 失败
    launch_config = build_launch_config(...)
...
if beaker_user is not None:
    save_folder = f"{root_dir}/checkpoints/{beaker_user.lower()}/{cli_context.run_name}"
else:
    save_folder = f"{root_dir}/checkpoints/{cli_context.run_name}"   # 无用户名兜底
```

（框架版 `ExperimentConfig.launch` 的类型也因此是 `Optional[BeakerLaunchConfig]`，[experiment.py:99](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/experiment.py#L99)。）这意味着**框架版脚本在没有 Beaker 凭证的机器上 dry_run 是可以跑通的**——第 5 节综合实践将利用这一点。

#### 4.5.4 代码实践

**实践目标**：把 `OLMo2-1B.py` 的 4 个部件与五块积木对上号，学会「读任何一个现代内部脚本」的方法。

**操作步骤**：

1. 打开 [src/scripts/train/OLMo2/OLMo2-1B.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/OLMo2/OLMo2-1B.py)，列出它定义的函数：`build_model_config`（[L26-L27](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/OLMo2/OLMo2-1B.py#L26-L27)）、`build_train_module_config`（[L30-L56](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/OLMo2/OLMo2-1B.py#L30-L56)）、`build_trainer_config`（[L59-L105](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/OLMo2/OLMo2-1B.py#L59-L105)）。
2. 回答：这个脚本的 `dataset` 与 `data_loader` 积木在哪里定义的？
3. 找出它相对 template.py 的三个配置差异（优化器、微批、训练总长）。

**需要观察的现象与预期结果**（阅读型，可当场完成）：

- 第 2 步答案：不在脚本里——`build_config` 的默认 `data_config_builder=build_default_data_components` 会给出 FSL 数据集 + 数据加载器的默认组合（[experiment.py:240-269](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/experiment.py#L240-L269)），基于 `DataMix.OLMoE_mix_0824` 预设配方（u4-l3）。「不传 builder = 用框架默认」是 partial 组合的省略艺术。
- 第 3 步参考答案：优化器从 `AdamWConfig` 换成了带 loss-spike 防护的 `SkipStepAdamWConfig`（u5-l3，[OLMo2-1B.py:40-47](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/OLMo2/OLMo2-1B.py#L40-L47)）；`rank_microbatch_size` 按 GPU 型号（B200 显存更大）翻倍（[OLMo2-1B.py:32-35](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/OLMo2/OLMo2-1B.py#L32-L35)）；trainer 的 `max_duration=Duration.tokens(4e12)` 显式给了训练总长（u6-l1）。

#### 4.5.5 小练习与答案

**练习 1**：`train_single` 与 `train` 的区别仅仅是「节点数=1」吗？

**答案**：不是。`train_single` 做了三件更彻底的事：(a) 环境准备用 `backend=None`，完全不创建进程组（[experiment.py:133-134](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/experiment.py#L133-L134)）；(b) 自动把 `dp_config`、`tp_config` 置 None 并打警告（[experiment.py:159-171](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/experiment.py#L159-L171)）——单设备上数据/张量并行没有意义，留着只会报错；(c) 语义上面向「单 GPU/CPU/MPS 快速冒烟」的场景。而 `train` 在 1 节点 8 卡下仍然有 8 个 rank 的进程组。

**练习 2**：`prep` 与 `launch_prep` 分别适合什么时候用？

**答案**：`prep` 在本地跑，适合你的工作站也能访问数据文件系统的场合，缺点是占用你本地带宽与 CPU；`launch_prep` 提交一个 `num_gpus=0`、单节点、不用 torchrun 的 Beaker 任务（[experiment.py:433-437](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/experiment.py#L433-L437)），在离数据最近的机器上预热缓存，特别适合第一次跑某个数据混合（冷缓存）的时候——否则训练任务的其余 rank 可能等 rank0 准备数据等到进程组超时（[experiment.py:356-357](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/experiment.py#L356-L357)）。

**练习 3**：框架版脚本（如 `OLMo2-1B.py`）为什么把 `global_batch_size`、`max_sequence_length` 作为 `partial` 的关键字参数，而不是写成模块常量？

**答案**：两者效果类似（都是代码里的基线值，仍可被 dotlist 覆盖），但 builder 组合把「参数」与「构造逻辑」的边界划得更清楚：partial 绑定的是框架 `build_config` 需要的具名输入，脚本文件里不再有「常量被引用/被忽略」的歧义（回忆 4.3 节发现的 `RANK_MICROBATCH_SIZE` 死常量——大函数模式容易养出这种瑕疵）。同时它让「换一块积木」=「换一个函数」，而不是「在 100 行函数里找到第 47 行改掉」。

## 5. 综合实践

**任务**：复制 `template.py` 为你自己的脚本 `my-train.py`，做最小适配让 `dry_run` 在**没有 Beaker 集群、没有 BEAKER_TOKEN** 的机器上跑通，并用 dotlist 覆盖验证配置合并。这个实践贯穿本讲全部知识点：子命令分发（4.1）、环境准备（4.2）、build_config 装配（4.3）、以及「外部用户跑不通」的根因定位（4.5）。

### 步骤 1：复制并原样观察

```bash
cp src/scripts/train/template.py /tmp/my-train.py
python /tmp/my-train.py                       # 不带参数 → 应打印 usage
python /tmp/my-train.py dry_run run01         # 大概率失败 —— 去看失败点
```

**预期现象**：第 1 条命令打印 usage（`[dry_run|launch|train] RUN_NAME [OVERRIDES...]`）并退出码 1；第 2 条命令应当失败在 `build_config` 的 Beaker 相关调用上。根因链（源码推导，**待本地验证**）：

1. `get_beaker_username()` 在没有 `BEAKER_TOKEN` 时捕获 `BeakerError` 返回 `None`（[internal/common.py:26-31](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/common.py#L26-L31)）；
2. 随后 [template.py:101](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/template.py#L101) 的 `assert beaker_user is not None` 以 `AssertionError` 失败。

这正是 README 公告的「外部用户开箱跑不通」的第一个具体障碍。如果你连 usage 都没打出来、在 import 阶段就报 `ModuleNotFoundError: beaker`，说明没装 beaker extra——回到 u1-l2 执行 `pip install -e '.[all]'`。

### 步骤 2：最小适配（4 处改动）

目标不是「绕过」而是**把 Beaker 依赖变成可选**——并且你会发现，这正是框架自己在 `experiment.py` 里已经做过的那件事（4.5.3 末尾）。用编辑器打开 `/tmp/my-train.py`：

1. **`BEAKER_CLUSTER = "local"`**（原 [template.py:70](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/template.py#L70)）。任何不以 `ai2/` 开头的名字都会让 `get_root_dir` 走「返回 `gs://ai2-llm`」的分支（[internal/common.py:34-44](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/common.py#L34-L44)），完全不触碰 Beaker API。
2. **删掉 `assert beaker_user is not None`**（原 L101）。
3. **`launch: Optional[BeakerLaunchConfig]`**（原 [template.py:88](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/template.py#L88)）——类型放宽为可选。
4. **`build_config` 里两处兜底**，照抄 [experiment.py:206-226](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/experiment.py#L206-L226) 的做法：

```python
# 示例代码：对 template.py 的 build_config 做的适配（非项目原有代码）
launch_config = (
    build_launch_config(name=run_name, root_dir=root_dir,
                        cmd=[script, "train", run_name, *overrides],
                        cluster=BEAKER_CLUSTER, workspace=BEAKER_WORKSPACE,
                        budget=BEAKER_BUDGET, num_nodes=NUM_NODES)
    if beaker_user is not None
    else None
)
save_folder = (
    f"{root_dir}/checkpoints/{beaker_user.lower()}/{run_name}"
    if beaker_user is not None
    else f"{root_dir}/checkpoints/{run_name}"
)
```

（`save_folder` 是第三处拦路虎：无用户名时 `beaker_user.lower()` 会以 `AttributeError` 崩掉，[template.py:139](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/template.py#L139)。）

### 步骤 3：跑通 dry_run

```bash
python /tmp/my-train.py dry_run run01
```

**预期现象**（**待本地验证**）：

- 终端先出现 rich 格式的 INFO 日志，随后打印完整配置树：`model`（olmo2_1B 的 d_model/n_layers/…）、`dataset`（FSL、4096 序列长）、`data_loader`（`global_batch_size=4194304`）、`train_module`（HSDP、AdamW、CosWithWarmup）、`trainer`（7 个回调 + save_folder）、`launch=None`、`init_seed=12536`。
- 之后进程正常退出——`dry_run` 分支只有一句 `pass`。
- 如果你在 `train_module_config` 里看到 dp_config 是 HSDP 而疑惑「单机 dry_run 为什么能过」——因为 dry_run 只 build 配置对象、不 build 组件，dp_config 只是个配置值，真正初始化进程组要等到 `train`。

### 步骤 4：验证 dotlist 覆盖

```bash
python /tmp/my-train.py dry_run run01 --train_module.optim.lr=6e-4 --trainer.save_interval=500
python /tmp/my-train.py dry_run run01 --launch.num_nodes=2
```

**预期现象**：

- 第 1 条：打印的配置里 lr 变成 `0.0006`、`save_interval` 变成 500——证明 merge 只改目标字段（u2-l3 的 `_set_nested` 行为）。
- 第 2 条：适配后 `launch=None`，对 `None` 下钻的覆盖**预期会失败**（`as_dict()` 出来 `launch` 是 `None`，`_set_nested` 无法在 `None` 上继续下钻，[config.py:222-225](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/config.py#L222-L225)）。具体报错形式（抛异常还是别的方式）**待本地验证**——这正好让你体会「launch 存在时 `--launch.num_nodes=2` 是合法覆盖；launch 为 None 时它失去意义」的语义边界。

### 步骤 5（可选，加深理解）：用框架版脚本免适配 dry_run

对照 4.5 的结论——框架版脚本在无凭证机器上本来就能 dry_run（`launch` 会被自动置 None）：

```bash
python src/scripts/train/OLMo2/OLMo2-1B.py dry_run my-run local
```

**预期现象**（**待本地验证**）：打印配置与「Total parameters / Non-embedding parameters」两行参数量统计（[experiment.py:144-150](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/experiment.py#L144-L150)），其中第二个位置参数 `local` 是集群名（`get_root_dir("local")` 同样返回 `gs://ai2-llm`）。注意数据集默认用 `OLMoE_mix_0824` 预置配方——**dry_run 不 build 数据集，所以不会真的去下载**；但如果你手痒跑 `train_single`，它会在数据路径上失败（内部数据外部不可达，README 已公告）。若失败，观察报错发生在 `dataset.build()` 的哪一步即可，这正是「配置可 dry_run、数据不可 dry_run」的边界。

**完成标准**：你能不看讲义说出——`dry_run` 与 `train` 各自触发的环境准备函数；`launch` 提交的远端命令长什么样；`prep` 解决什么问题；以及你的 4 处适配各自对应框架里的哪段代码。

## 6. 本讲小结

- **内部脚本 = 子命令工作流**：同一份脚本以 `dry_run`（本地打印配置）、`launch`（提交 Beaker）、`train`（集群上真正训练）三种身份运行；`launch` 提交的远端命令就是「同一脚本 + train 子命令 + 原样 overrides」，训练逻辑只写一遍。
- **环境准备是叠加式三层**：`prepare_cli_environment()`（日志/异常/警告/补丁，不碰分布式）⊂ `prepare_training_environment()`（+ spawn、进程组、播种），收尾用 `teardown_training_environment()`。子命令的本质差异就是「要不要初始化进程组」。
- **template.py 的结构**：常量区（你的画板）+ `ExperimentConfig`（五块积木 + 第六块 `launch`）+ `build_config`（internal/common 解析存储路径 → 组装 → 统一 merge overrides）；`launch` 进配置树意味着它可被 dotlist 覆盖。
- **`prep`/`launch_prep` 把数据预热从 GPU 时间线剥离**：前者本地构建 data_loader 并 `reshuffle(epoch=1)` 落盘缓存，后者用 0 GPU 的 Beaker 任务在数据侧完成同样的事——冷缓存时不跑 prep，其余 rank 可能等 rank0 等到进程组超时。
- **框架版脚本用 builder 组合取代大函数**：`main(config_builder=partial(build_config, model_config_builder=..., ...))` 免费获得 7 个子命令（含 `train_single` 的单设备自动降级），并且对 Beaker 凭证缺失做了 None 兜底——这是模板没有的防御，也是外部用户能 dry_run 框架版脚本的根因。
- **诚实边界**：内部脚本的数据路径仅 Ai2 员工可用，`launch`/`train` 开箱跑不通是预期行为；外部读者的可行路径是 `dry_run`（模板需 4 处适配，框架版脚本原生支持）。

## 7. 下一步学习建议

1. **下一讲（u9-l3）**深入 `launch` 的终点：`BeakerLaunchConfig.launch()` 如何构建 Gantry recipe（预构建镜像 → clone 当前 commit → `pip install -e .` → torchrun 包装）、`OLMoCoreBeakerImage` 与 torch/CUDA 版本的对应、以及 `allow_dirty=False` 背后的可复现性设计。本讲留下的「dirty 工作树为何被拒绝」「torchrun 何时自动包装」两个钩子都会在那里收线。
2. **横向阅读真实脚本**：用本讲的方法读 `src/scripts/train/OLMo3/OLMo3-7B.py`（builder 模式 + 长上下文配置）与 `src/scripts/train/Molmo2-Stage2.py`（多模态 SFT 配方，u10-l10 会精读），验证「四类 builder 对四块积木」的读法是否通用。
3. **回看配置主线**：如果你对 `merge()` 在 `None` 字段上的行为（综合实践步骤 4）感到意外，重读 u2-l3 的 `_set_nested` 实现并动手实验，把 dotlist 覆盖的边界条件弄扎实。
