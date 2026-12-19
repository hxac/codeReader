# Beaker 启动与 Docker 镜像

## 1. 本讲目标

上一讲（u9-l2）我们学习了内部训练脚本的子命令体系，知道 `launch` 子命令会「把任务提交到 Beaker」。本讲要打开这最后一层黑盒。读完本讲，你应该能够：

1. **理解 Gantry recipe 的四步启动流程**：容器从镜像启动 → 克隆仓库 → 安装包 → 运行命令，以及 `pre_setup` / `post_setup` 两个钩子插在哪里。
2. **掌握 `OLMoCoreBeakerImage` 与 torch/CUDA 版本的对应关系**：看到 `olmo-core-tch2130cu130-fa4-rma-2026-09-11` 这样的镜像名，能立刻拆出它的 torch 版本、CUDA 版本和功能层。
3. **用 `BeakerLaunchConfig` 定制多节点任务**：会用 `num_nodes`、Weka 挂载、`torchrun` 包装、`pre_setup`/`post_setup` 组装一次 2 节点训练的启动配置，并能解释 dirty 工作树为何会被拒绝。

## 2. 前置知识

本讲假设你已读过 u9-l2（内部脚本模板）与 u2-l1（Config 基类）。以下几个名词需要先建立直觉：

- **Beaker**：AI2 的实验调度平台。你可以把它理解成「AI2 内部的 Kubernetes Job + 队列系统」——你提交一个任务描述（要用几台机器、几张卡、跑什么命令），它负责在集群里找到空闲机器、把容器拉起来、把日志收回来。任务可以随时被高优先级任务**抢占**（preempt），所以训练代码必须支持断点续训（见 u6-l4 的 checkpoint 体系）。
- **Gantry**：构建 Beaker 启动配方的 Python 库（PyPI 包 `beaker-gantry`）。它不执行训练，只负责把「镜像 + 源码 + 命令 + 资源需求」打包成一份声明式描述（`Recipe`），然后提交给 Beaker。OLMo-core 不重写这套逻辑，只是把 `BeakerLaunchConfig` 翻译成 `GantryRecipe`。
- **Weka**：AI2 内部的高性能共享文件系统（不是那个机器学习库 Weka，名字撞车），挂载点形如 `/weka/<bucket名>`。OLMo 系列的训练数据与 checkpoint 大多存放在 Weka 或对象存储（GCS/S3/R2）上。
- **两阶段 Docker 构建**：一份 `Dockerfile` 里写两个 `FROM`。第一阶段（build）基于重型 CUDA devel 镜像编译 GPU 依赖；第二阶段（release）基于轻量镜像，只把第一阶段装好的 conda 环境整体拷过来。这样发布镜像不携带编译工具链产生的中间垃圾。
- **torchrun**：PyTorch 的多进程启动器。多 GPU/多节点训练时，每个 GPU 对应一个进程，`torchrun` 负责拉起这些进程并设置 `RANK`、`WORLD_SIZE` 等环境变量（回顾 u1-l4）。

一个贯穿本讲的核心事实：**官方镜像里装了所有重依赖（PyTorch、flash-attn 等），但唯独不装 OLMo-core 自己**——源码是启动时才克隆进容器并以 `pip install -e .` 安装的。这是保证「镜像慢变、代码快变」的解耦设计。

## 3. 本讲源码地图

| 文件 | 作用 |
| --- | --- |
| [src/olmo_core/launch/beaker.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py) | 本讲主文件：`OLMoCoreBeakerImage` 镜像枚举、`BeakerLaunchConfig` 启动配置、`launch()`/`dry_run()` 翻译成 Gantry recipe、`GantryMonitorCallback` 运行期监控，以及通用启动 CLI `python -m olmo_core.launch.beaker` |
| [src/olmo_core/launch/beaker_presets.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker_presets.py) | 命名启动预设（`LaunchPreset`）：把「某类任务常一起出现的环境变量 + setup 步骤 + 镜像」打包成一个名字 |
| [src/olmo_core/internal/common.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/common.py) | AI2 内部脚本共用的 `build_launch_config()` 工厂：自动补 Weka 挂载、Beaker 密钥、云端凭证等 |
| [src/Dockerfile](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/Dockerfile) | 两阶段镜像定义：build 阶段编译 GPU 依赖，release 阶段装配运行时 |
| [Makefile](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/Makefile) | 镜像构建矩阵：`make docker-image` / `make beaker-image` 及各 CUDA/功能层变体目标 |
| [src/scripts/train/template.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/template.py) | u9-l2 的内部脚本模板，其 `launch` 字段类型就是 `BeakerLaunchConfig` |
| [src/scripts/train/Molmo2-Stage2.py](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/Molmo2-Stage2.py) | 真实配方对 `build_launch_config()` 的使用范例（含 `post_setup` 钩子） |
| [src/scripts/beaker/create_beaker_image.sh](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/beaker/create_beaker_image.sh) | 把本地 Docker 镜像登记为 Beaker 镜像的小脚本 |
| [.github/workflows/main.yml](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/.github/workflows/main.yml) | CI 里使用的测试镜像，与 `stable` 默认镜像保持联动 |

## 4. 核心概念与源码讲解

### 4.1 Gantry 启动流程：四步 recipe 是如何落地的

#### 4.1.1 概念说明

回顾 u9-l2 的内部脚本：`launch` 子命令最终执行的就是 `config.launch.launch(follow=True)`，见 [src/scripts/train/template.py:220-221](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/template.py#L220-L221)（`launch` 子命令直接把 launch 配置交给 `launch()` 方法）。

`BeakerLaunchConfig.launch()` 做的事情可以概括为：**把一份 Python 配置翻译成一份 Gantry recipe，再让 Gantry 提交给 Beaker**。recipe 描述的任务在容器里按固定四步展开：

1. 从预构建的 Beaker 镜像启动容器（默认用 `OLMoCoreBeakerImage.stable`）；
2. 在容器内**以你当前的 commit 克隆 git 仓库**（因此要求干净工作树，详见 4.2 的 `allow_dirty`）；
3. 从源码安装包（`pip install -e .`）；
4. 运行你给的 `cmd`；多 GPU/多节点时被 `torchrun` 包装。

两个钩子插在这条流水线上：`pre_setup` 在「克隆 + 安装」之前执行（此时 `olmo_core` 还没装上，只能动镜像里的系统环境）；`post_setup` 在安装之后、运行命令之前执行（可以 import `olmo_core`，典型用途是编译运行期 CUDA 扩展）。这两个钩子的时序说明直接写在预设文件的 docstring 里：[src/olmo_core/launch/beaker_presets.py:34-37](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker_presets.py#L34-L37)（`pre_setup` 在 repo clone + 包安装之前、`post_setup` 在包安装之后）。

为什么这样设计？把「环境」（镜像，编译一次要用很久）与「代码」（每次启动都克隆最新 commit）分离：改一行训练脚本不需要重编几十分钟的 flash-attn，而升级 PyTorch 也只需要重建一次镜像。

#### 4.1.2 核心流程

`launch()` 的调用链与四步 recipe 的对应关系：

```
BeakerLaunchConfig.launch()                    # beaker.py L513
  └─ get_beaker_client(workspace)               # 拿 Beaker 客户端（线程本地缓存）
  └─ _build_recipe()                            # beaker.py L558：配置 → GantryRecipe
       ├─ 解析 torchrun 默认值                   # L586-L590
       ├─ dirty 工作树守卫                        # L592-L595
       ├─ cmd[0] 以 .py 结尾时补 "python" 前缀    # L629-L631
       └─ GantryRecipe(...)                      # L633-L689：组装完整 recipe
  └─ recipe.launch(client=beaker, ...)           # 交给 Gantry 提交到 Beaker
```

recipe 被提交后，容器内的执行顺序：

```
pre_setup（可选）
   ↓
① 从 beaker_image 指定的镜像启动容器
   ↓
② 按 git 字段记录的 commit 克隆 OLMo-core 仓库
   ↓
③ pip install -e .（从克隆的源码安装）
   ↓
post_setup（可选）
   ↓
④ 运行 cmd（torchrun=True 时被包装成 torchrun ... cmd）
```

多节点时，Gantry 会把任务复制成多份副本（replicas）并选举 leader，见 4.2.3 的多节点字段。

#### 4.1.3 源码精读

先看 `launch()` 本体，[src/olmo_core/launch/beaker.py:513-556](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L513-L556)：`launch()` 先通过 `get_beaker_client()` 取客户端，再调 `_build_recipe()` 得到 recipe，最后 `recipe.launch()` 提交，失败时把 Gantry 的 `ExperimentFailedError` 包装成 OLMo 自己的异常类型。

关键翻译逻辑都在 `_build_recipe()` 里。三个值得精读的片段：

**片段一：torchrun 的自动判定**，[src/olmo_core/launch/beaker.py:586-590](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L586-L590)——`torchrun` 字段为 `None` 时按 GPU/节点数自动决定是否用 torchrun 包装命令：

```python
if torchrun is None:
    if self.num_gpus > 1 or (self.num_gpus >= 1 and self.num_nodes > 1):
        torchrun = True
    else:
        torchrun = False
```

也就是说：8 卡单节点或多节点训练默认走 torchrun；单卡单节点不需要。

**片段二：dirty 守卫**，[src/olmo_core/launch/beaker.py:592-595](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L592-L595)——工作树不干净且未显式允许时，在任何 Beaker 提交发生之前抛出 `RuntimeError`：

```python
if self.git.is_dirty and not self.allow_dirty:
    raise RuntimeError(
        "You have uncommitted changes! Set 'allow_dirty=True' in your launch config to force."
    )
```

为什么拒绝？因为步骤②克隆的是**当前 commit** 的仓库，你本地未提交的改动**不会**进容器——你以为在测新代码，实际跑的是上一次提交，产生「静默偏差」；而且 checkpoint 里的 `config.json`（u9-l1 的 ConfigSaverCallback）记录了 commit 号，未提交的代码任何人（包括明天的你）都无法复现。这个守卫的位置（在 `recipe.launch()` 之前）保证了它零成本失败。

**片段三：recipe 的组装**，[src/olmo_core/launch/beaker.py:633-689](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L633-L689)：`_build_recipe()` 把几十个字段一一填进 `GantryRecipe(...)` 构造器。其中直接体现四步流程的参数有：`beaker_image=`（第①步的镜像）、`git_repo=self.git` + `allow_dirty=`（第②步的克隆来源）、`pre_setup=`/`post_setup=`（两个钩子）、`torchrun=`（第④步的包装）。另外注意 [src/olmo_core/launch/beaker.py:629-631](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L629-L631)：如果 `cmd[0]` 以 `.py` 结尾会自动补 `python` 前缀，所以 `cmd=["src/scripts/train/template.py", "train", "run01"]` 是合法写法。

recipe 提交后并不是「launch 完就不管了」。`BeakerLaunchConfig` 还有一个运行期保镖：`GantryMonitorCallback`（[src/olmo_core/launch/beaker.py:698-700](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L698-L700) 处注册），它挂在 recipe 的 callbacks 上，用正则 `_STEP_REGEX`（[src/olmo_core/launch/beaker.py:695](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L695)，匹配形如 `[olmo_core....]...[...step=N...]` 的日志行）在 [on_log 钩子](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L732-L738) 里检测训练是否在正常出步；一旦超过 `step_timeout` 秒没有新步，就在 [_check_timeouts()](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L744-L779) 里主动中断任务并发 Slack 通知——把「静默卡死的训练」变成「快速失败」。

顺带一提，代码里还有判断「自己是否正跑在 Beaker 任务里」的工具函数：[src/olmo_core/launch/beaker.py:67-81](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L67-L81) 通过 `BEAKER_JOB_ID`/`BEAKER_NODE_ID`/`BEAKER_JOB_KIND` 环境变量探测，后续讲义的 `_get_env_secrets` 会用到它。

#### 4.1.4 代码实践

**实践目标**：亲手触发一次 dirty 拒绝路径（在不需要任何 Beaker 凭证的情况下），并追踪 `launch()` 调用链中守卫的位置。

**操作步骤**：

1. 安装带 Beaker/Gantry 依赖的环境（依赖归属见 [pyproject.toml:61](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/pyproject.toml#L61)，`beaker-py`、`beaker-gantry`、`GitPython` 都在 `beaker` extras 里）：

   ```bash
   pip install -e '.[beaker]'
   ```

2. 在仓库根目录用 Python 检查工作树状态（这就是 launch 守卫读取的同一个对象）：

   ```python
   from gantry.api import GitRepoState
   state = GitRepoState.from_env()   # BeakerLaunchConfig.git 字段的默认值就是这么来的
   print("commit:", state.commit)
   print("is_dirty:", state.is_dirty)
   ```

3. 人为弄脏工作树（修改一个受版本控制的文件），再查一次，然后还原：

   ```bash
   echo "# dirty probe" >> README.md
   # 重复步骤 2，观察 is_dirty 的变化
   git checkout -- README.md    # 还原
   ```

4. 对照源码 [src/olmo_core/launch/beaker.py:592-595](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L592-L595)，确认：若此时调用 `launch()`，程序会在这行抛 `RuntimeError`，且发生在 `recipe.launch()`（真正的 Beaker 提交）之前。

**需要观察的现象**：干净工作树时 `is_dirty` 为 `False`；追加未提交修改后变为 `True`。

**预期结果**：`GitRepoState.from_env()` 能读出当前 commit；is_dirty 随工作树状态翻转。真正执行 `config.launch()` 需要 AI2 内部 Beaker 凭证（`BEAKER_TOKEN`），本实践只验证守卫逻辑，不实际提交任务。

#### 4.1.5 小练习与答案

**练习 1**：四步流程中，`post_setup` 钩子为什么不能依赖「容器里有 OLMo-core 源码克隆好且已安装」之外的另一半——即为什么 `pre_setup` 里不能 `import olmo_core`？

**答案**：`pre_setup` 在「克隆仓库 + pip install」**之前**运行，此时容器里只有镜像自带的系统环境和 Python 包，`olmo_core` 尚未安装，`import` 必然失败。这一时序契约写在 [src/olmo_core/launch/beaker_presets.py:34-37](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker_presets.py#L34-L37) 的参数说明里。需要 import `olmo_core` 的步骤（例如编译运行期 CUDA 扩展）应放到 `post_setup`。

**练习 2**：`launch()` 和 `dry_run()` 都会构建 recipe，两者有什么区别？

**答案**：[dry_run()](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L488-L511) 同样调用 `_build_recipe()`（因此会经历 dirty 守卫、镜像解析等完整校验），但最后调用的是 `recipe.dry_run()`——只打印 recipe 不提交；[launch()](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L513-L556) 则调用 `recipe.launch()` 真正提交。注意：`dry_run()` 走到 `_build_recipe` 需要先 `get_beaker_client()`，因此仍需要 Beaker 凭证；完全离线的打印方式见 4.2.4 的通用 CLI `--dry-run`。

**练习 3**：为什么 `GantryMonitorCallback` 要用正则去日志里「数步数」，而不是直接读训练进程的内存状态？

**答案**：回调运行在**提交任务的本地进程**里，而训练跑在远端容器里，两者唯一的通信渠道是 Beaker 收集回来的日志流。所以它只能用 `_STEP_REGEX`（[src/olmo_core/launch/beaker.py:695](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L695)）匹配 OLMo-core 日志行中的 `step=N` 标记来判断训练是否推进（[on_log](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L732-L738)），并在超时后用 `interrupt_workload()` 主动杀任务。

### 4.2 BeakerLaunchConfig：把一次多节点训练写成配置

#### 4.2.1 概念说明

`BeakerLaunchConfig` 是本讲的主角，定义在 [src/olmo_core/launch/beaker.py:209-210](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L209-L210)。它继承 `Config`，这意味着 u2-l1 学过的全套能力都适用：可序列化、可嵌套、**可用 dotlist 覆盖**。这正是 u9-l2 里 `--launch.num_nodes=2` 这类覆盖的来源——`launch` 本身只是 `ExperimentConfig` 的第六块积木，见 [src/scripts/train/template.py:86-93](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/template.py#L86-L93)（`launch: BeakerLaunchConfig` 与 model/dataset 等五块并列）。

三个辅助小配置类支撑它（[src/olmo_core/launch/beaker.py:190-206](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L190-L206)）：

- `BeakerEnvVar`：普通环境变量（name + value）；
- `BeakerEnvSecret`：从 Beaker 平台的 secret 存储注入的环境变量（name + secret 名，可选 `required`）；
- `BeakerWekaBucket`：Weka 桶挂载（bucket 名 + 容器内挂载点）。

字段可以分成七组来记：**身份**（`name`/`description`/`workspace`/`budget`）、**命令**（`cmd`/`torchrun`/`pre_setup`/`post_setup`）、**资源**（`num_nodes`/`num_gpus`/`shared_memory`/`num_execution_units`/`priority`/`preemptible`）、**放置**（`clusters`/`hostnames`/`gpu_types`/`tags`）、**环境**（`env_vars`/`env_secrets`/云端凭证 secret）、**存储**（`weka_buckets`/`shared_filesystem`/`result_dir`）、**Git**（`git`/`allow_dirty`）。

#### 4.2.2 核心流程

**多节点是怎么表达的？** 关键在 `_build_recipe()` 里这一段，[src/olmo_core/launch/beaker.py:671-678](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L671-L678)：

```python
# Multi-node settings.
replicas=self.num_nodes if self.num_nodes > 1 else None,
leader_selection=self.num_nodes > 1,
host_networking=... else self.num_nodes > 1,
propagate_failure=True if self.num_nodes > 1 else None,
propagate_preemption=True if self.num_nodes > 1 else None,
synchronized_start_timeout="90m" if self.num_nodes > 1 else None,
```

`num_nodes=2` 时，Gantry 会创建 **2 个任务副本（replicas）**，并选举一个 leader；启用 host networking（多节点 NCCL/RDMA 通信需要）；任一副本失败或被抢占都会终止整个 workload；所有副本必须在 90 分钟内同步启动成功，否则整体失败。注意 `replicas` 与 `num_execution_units`（[src/olmo_core/launch/beaker.py:358-366](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L358-L366)）是两个不同的抽象：前者是「整份任务的拷贝数」，后者是「单个任务内部希望拿到同置（colocated）硬件的执行单元数」，例如 HSDP 训练时可设为 device mesh 的副本度。

**环境变量是叠加的**：`_get_env_vars()`（[src/olmo_core/launch/beaker.py:429-438](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L429-L438)）把用户 `env_vars` 排在前、内置 `default_env_vars` 补在后（同名不覆盖）。内置默认值见 [src/olmo_core/launch/beaker.py:407-427](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L407-L427)：`NCCL_DEBUG=INFO`、`NUM_NODES`、`OLMO_CORE_VERSION`、`OMP_NUM_THREADS=8`、日志过滤为只看 local rank0 等；当 `shared_filesystem=True` 时额外注入 `OLMO_SHARED_FS_ENV_VAR=1`，告诉训练代码「save folder 在全局共享文件系统上」。

**Weka 挂载**：`weka_buckets` 列表被翻译成 `weka=[(bucket, mount), ...]` 传给 recipe（[src/olmo_core/launch/beaker.py:650](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L650)），容器里就会出现在对应路径。

**预设（preset）的叠加次序**：显式 `--env`/`--pre-setup` > 命名 preset > 内置默认。这套合并逻辑在通用 CLI 的 `_build_config()` 里（[src/olmo_core/launch/beaker.py:996-1066](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L996-L1066)），镜像优先级同理（[src/olmo_core/launch/beaker.py:1031-1038](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L1031-L1038)）。

#### 4.2.3 源码精读

**（a）关键字段**。逐一浏览 [src/olmo_core/launch/beaker.py:215-402](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L215-L402)，与多节点实践最相关的几个：

| 字段 | 位置 | 说明 |
| --- | --- | --- |
| `cmd` | [L220-223](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L220-L223) | 容器内要跑的命令（`python xxx.py ...` 形式，`.py` 结尾会自动补 `python`） |
| `torchrun` | [L225-228](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L225-L228) | `None` 时按 GPU/节点数自动判定 |
| `beaker_image` | [L250-255](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L250-L255) | 默认 `OLMoCoreBeakerImage.stable` |
| `num_nodes` / `num_gpus` | [L257-265](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L257-L265) | 默认 1 节点、每节点 8 卡 |
| `shared_filesystem` | [L288-292](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L288-L292) | save folder 是否在全局共享文件系统（weka/NFS）上 |
| `weka_buckets` | [L331-334](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L331-L334) | 要挂载的 Weka 桶及挂载点 |
| `allow_dirty` | [L336-339](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L336-L339) | 默认 `False`：dirty 树直接拒绝启动 |
| `git` | [L344-348](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L344-L348) | 从哪个仓库克隆、checkout 哪个 commit；默认从当前工作目录自动初始化 |
| `pre_setup` / `post_setup` | [L395-402](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L395-L402) | setup 前后的 shell 钩子 |

另外两个细节：`beaker_image` 填了名字但不是完整路径时，[_resolve_beaker_image()](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L472-L486) 会自动尝试加 `petew/` 前缀（官方镜像常用账号）；`env_secrets` 里 `required=True` 的 secret 若在 workspace 不存在会直接报 `OLMoConfigurationError`（[_get_env_secrets()](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L440-L455)），而已经跑在 Beaker 批任务里时则跳过检查以免高频查询拖垮 Beaker。

**（b）内部脚本的工厂函数**。AI2 内部脚本不手写这些字段，而是走 [src/olmo_core/internal/common.py:56-163](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/common.py#L56-L163) 的 `build_launch_config()`，它自动做了三件事：① 若集群带 `storage:weka` 标签（[get_root_dir()](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/common.py#L34-L44)，默认返回 `/weka/oe-training-default/ai2-llm`），自动挂载 `oe-training-default` 桶到 `/weka/oe-training-default`（[L83-84](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/common.py#L83-L84)）；② 自动注入 `BEAKER_TOKEN`、`WANDB_API_KEY` 等按用户名命名的 secrets（[L93-124](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/common.py#L93-L124)）；③ 组装最终的 `BeakerLaunchConfig`（[L140-161](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/common.py#L140-L161)），默认 `num_gpus=8`、`allow_dirty=False`。

真实使用范例见 Molmo2 stage-2 配方：[src/scripts/train/Molmo2-Stage2.py:319-338](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/Molmo2-Stage2.py#L319-L338)——先用 `build_launch_config(name=..., cmd=[script, "train", run_name, *overrides], cluster=..., num_nodes=NUM_NODES)` 生成基础配置，再按需瘦身（去掉 AWS/GCloud secret）、追加 `post_setup="pip install -U 'datasets>=4,<6'"` 和自定义环境变量。这是「先工厂、再微调」的典型写法。

**（c）命名预设**。[src/olmo_core/launch/beaker_presets.py:22-46](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker_presets.py#L22-L46) 的 `LaunchPreset` 把「镜像 + 环境变量 + pre/post_setup 步骤」捆成一个可复用名字。目前内置一个预设 `olmo-ddp`（[L63-72](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker_presets.py#L63-L72)）：为 OLMoDDP/MoE-v2 路线指定 B300 fa4-rma 镜像、注入 `PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True`（缓解融合栈的显存碎片），并在 `post_setup` 里预编译 `symm_mem_vdev2d` 扩展——因为源码是启动时才克隆的，这类扩展没法预烧进镜像，只能在每个副本起跑前编译一次（[L56-59](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker_presets.py#L56-L59) 的注释解释了这一点）。这正好示范了 `post_setup` 钩子存在的意义。

#### 4.2.4 代码实践

**实践目标**：写出一次 **2 节点训练**所需的 launch 配置（含 Weka 挂载与 torchrun 包装），并用两种零凭证方式验证它。

**操作步骤**：

1. **用通用启动 CLI 离线打印配置**。`beaker.py` 自带一个通用启动器 `python -m olmo_core.launch.beaker`，其 `--dry-run` 只打印配置、不联系 Beaker（[src/olmo_core/launch/beaker.py:1069-1076](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L1069-L1076)）。在干净的仓库工作树里执行：

   ```bash
   python -m olmo_core.launch.beaker --dry-run \
     --name olmo2-1b-2node \
     --nodes 2 --gpus 8 \
     --cluster ai2/jupiter \
     --weka oe-training-default \
     -- src/scripts/train/template.py train run01
   ```

   注意两点：`--` 之后的整段是要跑的**训练命令本身**（不要手写 `torchrun` 前缀——包装由 recipe 的 `torchrun=` 参数负责，见片段一）；`--weka` 的挂载规则：[src/olmo_core/launch/beaker.py:1060-1062](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L1060-L1062) 会把每个桶挂到 `/weka/{桶名}`。

2. **用 Python 直接构造同一份配置**（便于精确控制每个字段）：

   ```python
   # 示例代码：只构造配置，不真正提交
   from olmo_core.launch.beaker import (
       BeakerLaunchConfig, BeakerWekaBucket, OLMoCoreBeakerImage,
   )

   launch_config = BeakerLaunchConfig(
       name="olmo2-1b-2node",
       # 第④步要跑的命令：内部脚本的 train 子命令
       cmd=["src/scripts/train/template.py", "train", "run01"],
       num_nodes=2,          # 多节点：recipe 侧变成 2 个 replicas + leader 选举
       num_gpus=8,           # 每节点 8 卡
       torchrun=True,        # 显式要求 torchrun 包装（其实 2 节点×8 卡默认也会是 True）
       beaker_image=OLMoCoreBeakerImage.stable,
       weka_buckets=[         # Weka 挂载：数据与 checkpoint 都在共享文件系统上
           BeakerWekaBucket(bucket="oe-training-default", mount="/weka/oe-training-default")
       ],
       workspace="ai2/OLMo-core",
       clusters=["ai2/jupiter"],
       shared_filesystem=True,  # save folder 在共享 FS 上 → 注入 OLMO_SHARED_FS_ENV_VAR=1
   )

   print("commit:", launch_config.git.commit)     # 会被克隆进容器的 commit
   print("is_dirty:", launch_config.git.is_dirty)  # 必须为 False 才能通过守卫
   print("weka:", [(b.bucket, b.mount) for b in launch_config.weka_buckets])
   ```

3. **对照多节点字段**：阅读 [src/olmo_core/launch/beaker.py:671-678](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L671-L678)，确认 `num_nodes=2` 会令 recipe 启用 `replicas=2`、leader 选举、host networking、失败/抢占传播和 90 分钟同步启动窗口。

4. **（对照）内部脚本路径**：`python src/scripts/train/template.py dry_run run01 --launch.num_nodes=2` 是 template 自带的 2 节点覆盖示例（[src/scripts/train/template.py:239-242](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/train/template.py#L239-L242)），但注意这条路径会调用 `build_launch_config()`，其中 `get_root_dir()`/`get_beaker_username()` 需要查询 Beaker，**没有 `BEAKER_TOKEN` 会直接报错**（[src/olmo_core/internal/common.py:86-90](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/internal/common.py#L86-L90)）。所以外部读者请用步骤 1/2 的方式验证。

**需要观察的现象**：CLI `--dry-run` 打印出的配置对象中 `num_nodes=2`、`weka_buckets` 含 `oe-training-default → /weka/oe-training-default`、`torchrun=None`（None 表示提交时自动判定为 True）；Python 构造版则 `torchrun=True`。

**预期结果**：两种方式得到的都是一份合法 `BeakerLaunchConfig`；`git.is_dirty` 在干净树上为 `False`。真正执行 `launch_config.launch()` 需要 AI2 内部 Beaker 凭证与集群访问权——**该步骤待本地验证**（若你有 AI2 环境，可先 `dry_run()` 再真启动）。

#### 4.2.5 小练习与答案

**练习 1**：`replicas` 和 `num_execution_units` 有什么区别？

**答案**：`replicas`（来自 `num_nodes > 1`）是把**整份任务**复制成 N 份，每份是独立的一组节点，用于多节点数据并行训练；`num_execution_units` 是单个任务内部的抽象——「希望拿到同置硬件的执行单元数」，例如 HSDP 训练中设为 device mesh 的副本度，让 Beaker 感知哪些节点必须放在同一机柜。见 [src/olmo_core/launch/beaker.py:358-366](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L358-L366) 与 [L671-672](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L671-L672)。

**练习 2**：为什么 `olmo-ddp` 预设把 `python -m olmo_core.kernels.build_symm_mem_vdev2d_ext` 放在 `post_setup` 而不是烧进 Docker 镜像？

**答案**：因为该扩展属于 OLMo-core 源码，而镜像**不含** OLMo-core 源码（源码是启动时克隆的，见 4.4）。镜像里只能预置它的**编译前提**（nvcc、NVSHMEM，即 fa4-rma 镜像）；扩展的 `.so` 必须在克隆+安装之后、torchrun 拉起各 rank 之前编译，这正是 `post_setup` 的时序（[src/olmo_core/launch/beaker_presets.py:56-62](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker_presets.py#L56-L62)）。

**练习 3**：`shared_filesystem=True` 会改变什么？

**答案**：除了在 recipe 上声明 save folder 位于全局共享文件系统（weka/NFS）之外，它还会向容器注入 `OLMO_SHARED_FS_ENV_VAR=1`（[src/olmo_core/launch/beaker.py:425-427](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L425-L427)），训练/评测代码据此调整并发写文件系统的策略（如避免每 rank 重复写同一缓存）。

### 4.3 OLMoCoreBeakerImage：镜像选择与命名规则

#### 4.3.1 概念说明

`OLMoCoreBeakerImage` 是一个 `StrEnum`（[src/olmo_core/launch/beaker.py:132-187](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L132-L187)），成员就是镜像名字符串。它解决的问题是：**镜像名本身就是版本说明**——你不点开镜像详情，光看名字就该知道里面装了什么。

命名公式（与 Makefile 的构建变量一一对应，见 4.4.3）：

```
olmo-core-tch{torch版本去点}cu{cuda主次版本}{变体}{-fa4?}{-rma?}-{构建日期}
```

例如 `olmo-core-tch2130cu130-fa4-rma-2026-09-11` = torch **2.13.0** + CUDA **13.0** + flash-attn 4 + symm-mem/RMA 栈，2026-09-11 构建。

#### 4.3.2 核心流程

选择镜像的决策路径：

1. 默认值：`beaker_image=OLMoCoreBeakerImage.stable`（[src/olmo_core/launch/beaker.py:250-255](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L250-L255)），其中 `stable` 由两个常量拼出：[src/olmo_core/launch/beaker.py:63-64](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L63-L64)（`_DEFAULT_TORCH="2.13.0"`、`_DEFAULT_CUDA="12.9"` 去点后拼进名字）——即 stable 跟随「当前默认 torch/CUDA 组合」。
2. 需要特殊硬件/功能时手动换：B300 或需要 flash_4/RMA 栈时用 `stable_cu130`；复现老模型时用历史镜像（如 OLMo-3 7B/32B 训练时的 `tch270_cu128`）。
3. 维护约束：更新这里的默认镜像时，必须同步更新 CI 测试镜像——枚举上方的注释明确写了这一点（[src/olmo_core/launch/beaker.py:141](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L141)），CI 里的三个镜像可在 [.github/workflows/main.yml:171](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/.github/workflows/main.yml#L171)、[L218](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/.github/workflows/main.yml#L218)、[L269](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/.github/workflows/main.yml#L269) 对照验证（分别是 cu129-sm80、cu130-fa4-rma、cu129-rma）。

#### 4.3.3 源码精读

枚举成员全表（结合各成员 docstring 整理）：

| 成员 | 镜像名 | torch | CUDA | 备注 |
| --- | --- | --- | --- | --- |
| `stable` | `akshitab/olmo-core-tch2130cu129-sm80-2026-09-11` | 2.13 | 12.9 | **默认**；sm80 变体（额外支持 A100），由 `_DEFAULT_TORCH`/`_DEFAULT_CUDA` 拼出（[L142](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L142)） |
| `stable_cu130` | `akshitab/olmo-core-tch2130cu130-fa4-rma-2026-09-11` | 2.13 | 13.0 | 一份镜像服务 H100+B200+B300；含 flash_4 注意力后端与 symm-mem/RMA 栈（[L146-150](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L146-L150)） |
| `tch291_cu129` | `petew/olmo-core-tch291cu129-2026-01-24` | 2.9.1 | 12.9 | 带 flash-attn 4 与 Quack 内核；docstring 里给了重建命令 `make beaker-image TORCH_VERSION=2.9.1 ...`（[L155-160](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L155-L160)） |
| `tch291_cu128` | `petew/olmo-core-tch291cu128-FA4` | 2.9.1 | 12.8 | flash-attn 4（[L161-164](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L161-L164)） |
| `tch2100_cu128` | `akshitab/olmo-core-tch2100cu128-sm80-2026-08-25` | 2.10.0 | 12.8 | （[L165-168](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L165-L168)） |
| `tch280_cu128` | `tylerr/olmo-core-tch280cu128-2025-11-25` | 2.8.0 | 12.8 | （[L170-173](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L170-L173)） |
| `tch271_cu128` | `tylerr/olmo-core-tch271cu128-2025-11-25` | 2.7.1 | 12.8 | （[L174-177](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L174-L177)） |
| `tch270_cu128` | `petew/olmo-core-tch270cu128-2025-05-16` | 2.7.0 | 12.8 | OLMo-3 7B/32B 实战验证；**无** TransformerEngine 与 flash-attention-3（[L179-183](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L179-L183)） |
| `tch271_cu126` | `petew/olmo-core-tch271cu126-2025-09-15` | 2.7.1 | 12.6 | 无 TE/FA3（[L184-187](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L184-L187)） |

代码里还有两条「代际分界线」注释：[L169](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L169)（此行以上镜像含 AWS CLI 与 Google Cloud SDK）与 [L178](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L178)（此行以上含 TransformerEngine 与 flash-attention-3）——选历史镜像时要留意这些功能差异。

命名的推导规则来自 Makefile：`IMAGE_TAG = tch$(TORCH_VERSION_SHORT)$(CUDA_VERSION_PATH)$(IMAGE_VARIANT)$(FA4_TAG)$(RMA_TAG)-$(IMAGE_SUFFIX)`，见 [Makefile:114-126](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/Makefile#L114-L126)，其中 `TORCH_VERSION_SHORT` 是去点的 torch 版本（[L56](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/Makefile#L56)）、`CUDA_VERSION_PATH` 是 `cu` + 去点的主次版本（[L52](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/Makefile#L52)）、日期后缀 `IMAGE_SUFFIX` 取构建当天（[L116](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/Makefile#L116)）。

#### 4.3.4 代码实践

**实践目标**：掌握「镜像名 ↔ torch/CUDA/功能」的双向解码。

**操作步骤**：

1. 在 Python 里枚举全部成员并打印其值（值就是镜像名字符串）：

   ```python
   from olmo_core.launch.beaker import OLMoCoreBeakerImage
   for image in OLMoCoreBeakerImage:
       print(image.name, "→", image.value)
   ```

2. 对下面 5 个镜像名逐个拆解出 torch 版本、CUDA 版本、功能层与构建日期，并回答「该镜像能否在 B300 上用」：

   ```
   akshitab/olmo-core-tch2130cu129-sm80-2026-09-11
   akshitab/olmo-core-tch2130cu130-fa4-rma-2026-09-11
   petew/olmo-core-tch270cu128-2025-05-16
   tylerr/olmo-core-tch271cu128-2025-11-25
   petew/olmo-core-tch291cu129-2026-01-24
   ```

3. 反向选择题：你要复现一篇用 torch 2.7.0 训练 OLMo-3 7B 的论文，该选哪个成员？

4. 打开 [.github/workflows/main.yml:171](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/.github/workflows/main.yml#L171)，确认 GPU 测试用的镜像与 `stable` 属同一家族（只差 sm80 变体后缀），验证 [beaker.py:141](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L141) 的联动注释所言不虚。

**需要观察的现象**：枚举打印出的 9 个成员名与镜像名的对应关系；拆解结果与 4.3.3 表格一致。

**预期结果**：第 2 步中只有 `tch2130cu130`（CUDA 13，编译目标含 sm_103）能在 B300 上跑；第 3 步答案是 `tch270_cu128`（其 docstring 明确写了「Battle tested when training Olmo3 7B and 32B」）。

#### 4.3.5 小练习与答案

**练习 1**：为什么 `stable` 的值要用 `_DEFAULT_TORCH`/`_DEFAULT_CUDA` 常量拼出来，而不是写死一个字符串？

**答案**：这两个常量（[src/olmo_core/launch/beaker.py:63-64](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L63-L64)）是「当前默认 torch/CUDA 组合」的唯一出处，拼接保证 `stable` 的名字与其语义永远一致——升级默认依赖时只改这一处，名字随之更新。

**练习 2**：`tch2130cu130-fa4-rma` 一份镜像怎么做到同时服务 H100、B200、B300？

**答案**：构建时把 CUDA compute capability 列表扩成 `9.0 10.0 10.3`（见 [Makefile:222-228](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/Makefile#L222-L228) 的 `CUDA13_ARGS`），覆盖 Hopper（sm_90）、Blackwell（sm_100）与 Blackwell Ultra（sm_103）三代架构；因此镜像标签刻意不带 GPU 代号（[Makefile:124-125](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/Makefile#L124-L125) 的注释）。

**练习 3**：你的任务需要 `flash_4` 注意力后端但不用 RMA 扩展，能直接用 `stable` 吗？

**答案**：不能。`stable`（cu129-sm80）不含 flash-attn 4；`stable_cu130` 同时含 fa4 与 rma 层。要么接受多余的 rma 层（无害），要么自建一个 `cu130-fa4`（不带 rma）镜像：Makefile 提供了对应目标 `beaker-image-cu130-fa4`（[Makefile:279-281](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/Makefile#L279-L281)）。

### 4.4 Dockerfile 两阶段构建与 make 目标

#### 4.4.1 概念说明

前面三节都在「消费」镜像，本节看镜像怎么「生产」。[src/Dockerfile](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/Dockerfile) 是两阶段构建：

- **build 阶段**（[L13](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/Dockerfile#L13)，`FROM nvidia/cuda:...-devel-... AS build`）：基于 CUDA **devel** 镜像（带 nvcc 与编译头文件），把所有需要从源码编译的 GPU 依赖装进一个 conda 环境。
- **release 阶段**（[L187](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/Dockerfile#L187)，`FROM ${BASE_IMAGE} AS release`）：换到干净的基础镜像，安装运行时系统组件（云 CLI、InfiniBand 驱动等），然后把 build 阶段的 conda 环境**整体拷贝**过来（[L235](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/Dockerfile#L235)）。

两个阶段各自的理由：devel 基础镜像很大，但编译期必须有；release 阶段虽然默认也落在 CUDA devel 基础上（因为 TE ≥ 2.18 导入时要加载系统 libcudart、RMA 扩展要运行期 JIT 编译，见 [Makefile:98-103](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/Makefile#L98-L103) 的注释），但把「编译期的中间产物」与「运行时环境」分开仍是标准做法。

**最重要的一段**是 build 阶段结尾，[src/Dockerfile:163-171](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/Dockerfile#L163-L171)：注释写着「Install direct dependencies, but not source code」。它只 `COPY pyproject.toml`、`__init__.py`、`version.py` 三个文件（这是 `pip install '.[all]'` 解析依赖所需的最小集合），装完依赖后立刻 `pip uninstall -y ai2-olmo-core` 并 `rm -rf *`——**镜像里有所有依赖，唯独没有 OLMo-core 自己**。训练代码由 4.1 的步骤②运行时克隆进 `/app/olmo-core`（release 阶段预设的工作目录，[src/Dockerfile:269](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/Dockerfile#L269)）。

#### 4.4.2 核心流程

build 阶段的编译清单（每步都有明确动机，注释写得非常细）：

1. apt 装编译工具链（build-essential、cmake、git 等），[src/Dockerfile:18-29](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/Dockerfile#L18-L29)；
2. Miniforge3 + 指定 Python 版本，[L35-42](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/Dockerfile#L35-L42)；
3. 按指定 CUDA 通道装 torch/torchvision，[L46-49](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/Dockerfile#L46-L49)；
4. 单独装 nvcc 的 `ptxas` 并暴露到稳定路径（Triton 编译需要），[L52-56](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/Dockerfile#L52-L56)；
5. 可选装 NVSHMEM（RMA 变体镜像才开，[L58-66](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/Dockerfile#L58-L66)）；
6. **grouped_gemm**（MoE 的分组 GEMM，须带 CUTLASS 构建，[L74-78](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/Dockerfile#L74-L78)）；
7. **flash-attn 2**（[L80-85](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/Dockerfile#L80-L85)，注意它读 `FLASH_ATTN_CUDA_ARCHS` 而非 `TORCH_CUDA_ARCH_LIST`）、**flash-attn 3**（[L87-103](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/Dockerfile#L87-L103)，B300 构建时跳过）、**flash-attn 4**（[L118-140](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/Dockerfile#L118-L140)，预编译 wheel，可选）；
8. **TransformerEngine**（float8 训练，`NVTE_WITH_NCCL_EP=0` 禁掉 TE 自带的 EP 扩展，[L142-148](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/Dockerfile#L142-L148)）；
9. ring-flash-attn（上下文并行）、liger-kernel、可选 quack-kernel（[L150-161](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/Dockerfile#L150-L161)）；
10. 装 OLMo-core 的依赖但卸载 OLMo-core 本身（[L163-171](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/Dockerfile#L163-L171)）；
11. 可选把 NCCL 钉到带 RMA 能力的版本（必须最后安装，否则会被后续 pip 步骤重新降级，[L173-181](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/Dockerfile#L173-L181)）。

release 阶段的装配清单：

1. apt 运行时工具 + AWS CLI + Google Cloud SDK + GitHub CLI + uv（[L189-221](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/Dockerfile#L189-L221)）——容器里要能直接读写 S3/GCS；
2. **MLNX OFED 用户态驱动**（InfiniBand/RDMA，多节点 NCCL 的前提，[L223-232](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/Dockerfile#L223-L232)）；
3. 拷贝 build 阶段的 `/opt/conda`（[L235](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/Dockerfile#L235)）；
4. B300 变体的两处修复（注册 nvrtc 路径、给 Triton 指一个认识 sm_103a 的 ptxas，[L237-253](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/Dockerfile#L237-L253)）；
5. 设置 `NVIDIA_VISIBLE_DEVICES=all` 等 env（[L261-266](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/Dockerfile#L261-L266)），`WORKDIR /app/olmo-core`（[L269](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/Dockerfile#L269)）。

构建与发布的 Makefile 链路：`make docker-image`（本地构建并冒烟验证，[Makefile:132-174](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/Makefile#L132-L174)）→ `make ghcr-image`（推到 GHCR，[L182-187](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/Makefile#L182-L187)）→ `make beaker-image`（把本地镜像登记为 Beaker 平台镜像，[L189-195](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/Makefile#L189-L195)，实际动作在 [create_beaker_image.sh:10-13](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/scripts/beaker/create_beaker_image.sh#L10-L13)：`beaker image create` 新镜像、旧镜像按时间戳改名保留）。

注意 `docker-image` 目标构建完会立即跑导入冒烟测试 `docker run --rm --gpus all ... python -c '$(DOCKER_VALIDATE_IMPORTS)'`（[Makefile:165-170](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/Makefile#L165-L170)），且要 `--gpus all`——因为 TE ≥ 2.18 在 import 时就要 dlopen `libcuda`，验证必须在有 GPU 驱动的宿主机上做。

#### 4.4.3 源码精读

**构建矩阵**。[Makefile:197-291](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/Makefile#L197-L291) 用「叠加构建参数」的方式组织两个 CUDA 家族 × 可选功能层：

- CUDA 12.9 家族（默认变量，torch 2.13，编译目标 sm_90/100，覆盖 H100/B200）：`beaker-image-cu129`（[L253-255](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/Makefile#L253-L255)）、加 RMA 层的 `beaker-image-cu129-rma`（[L258-260](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/Makefile#L258-L260)）、加 A100 支持的 `beaker-image-cu129-sm80`（[L265-270](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/Makefile#L265-L270)）；
- CUDA 13.0 家族（sm_90/100/103，一份镜像通吃 H100+B200+B300）：`beaker-image-cu130`、`-fa4`、`-rma`、`-fa4-rma`（[L274-291](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/Makefile#L274-L291)），参数块 `CUDA13_ARGS`（[L222-228](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/Makefile#L222-L228)）把 CUDA 版本换成 13.0.1、架构列表加上 10.3、开启 B300 修复、替换冒烟导入清单（CUDA 13 不构建 FA3）。

**版本变量的单一来源**：[Makefile:51-56](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/Makefile#L51-L56)——当前默认 `CUDA_VERSION=12.9.1`、`TORCH_VERSION=2.13.0`，与 `stable` 镜像名里的 `cu129`/`tch2130` 严格对应；升级 torch 时这两个变量、Dockerfile 里的默认 ARG（[src/Dockerfile:3-46](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/Dockerfile#L3-L46)）、`OLMoCoreBeakerImage` 枚举、CI 镜像四处需要联动更新（[Makefile:47-49](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/Makefile#L47-L49) 的注释列出了检查清单）。

#### 4.4.4 代码实践

**实践目标**：建立「什么进镜像、什么不进、何时进」的清晰地图。

**操作步骤**：

1. 纯源码阅读：对照 [src/Dockerfile:13](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/Dockerfile#L13) 与 [L187](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/Dockerfile#L187)，填写下表（答案在 4.4.2 中都有出处）：

   | 内容 | 进镜像？ | 哪个阶段/哪一步 |
   | --- | --- | --- |
   | PyTorch（torch/torchvision） | ? | ? |
   | flash-attn / TE / grouped_gemm | ? | ? |
   | OLMo-core 源码 | ? | ? |
   | AWS CLI / Google Cloud SDK | ? | ? |
   | InfiniBand OFED 用户态驱动 | ? | ? |
   | 你的训练脚本改动 | ? | ? |

2. 在 Makefile 里找到你当前默认组合对应的构建目标并预测产物镜像名：

   ```bash
   grep -n "IMAGE_TAG = " Makefile
   ```

   结合 `TORCH_VERSION`/`CUDA_VERSION` 变量手工推导，再与 `OLMoCoreBeakerImage.stable` 的实际值比对。

3. （可选，需 Docker 且耗时数十分钟以上）在联网的 GPU 宿主机上执行 `make docker-image-sm80`，观察构建日志里 grouped_gemm、flash-attn 的源码编译过程，以及结尾的导入冒烟验证。**待本地验证**（本环境无 Docker/GPU，无法替你确认构建结果）。

**需要观察的现象**：第 1 步表格能全部对照源码位置填出；第 2 步推导出的镜像名（`tch2130cu129-sm80-<当天日期>`）与枚举 `stable` 的值除日期外一致。

**预期结果**：OLMo-core 源码与你的脚本改动**都不进镜像**（前者被显式卸载，后者是运行时克隆的仓库内容）；训练命令跑起来时用的是「步骤③ pip install -e .」装上的最新代码。

#### 4.4.5 小练习与答案

**练习 1**：为什么 build 阶段最后要 `pip uninstall -y ai2-olmo-core`，而不是干脆不装？

**答案**：`pip install '.[all]'` 需要 pyproject.toml 来解析依赖组，安装过程中会把包本身也装上；先用最小文件集（pyproject.toml + `__init__.py` + `version.py`）完成依赖安装，再卸掉包并清空工作目录（`rm -rf *`），就得到了「依赖齐全、本体缺席」的环境（[src/Dockerfile:163-171](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/Dockerfile#L163-L171)）。

**练习 2**：为什么 NCCL 的 RMA 钉版（[src/Dockerfile:173-181](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/Dockerfile#L173-L181)）必须是 build 阶段的**最后一步**安装？

**答案**：torch 的 wheel 和 NVSHMEM 都依赖 `nvidia-nccl-cu*`，任何在它之后的 `pip install` 都可能把 NCCL 重新解析回默认版本，丢掉 RMA 符号（`ncclPutSignal`/`ncclWaitSignal`）。Dockerfile 注释明确要求「MUST be the last install」。

**练习 3**：CI 的 GPU 测试镜像为什么用 `-sm80` 变体的 `stable`？

**答案**：CI 集群里还有 A100（sm_80）机器，而默认 `stable` 只编译了 sm_90/100 内核；`beaker-image-cu129-sm80` 目标把架构列表扩成 `8.0 9.0 10.0`（[Makefile:175-180](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/Makefile#L175-L180)），使同一镜像能在 A100 上跑测试（[.github/workflows/main.yml:171](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/.github/workflows/main.yml#L171) 正是这一镜像）。

## 5. 综合实践

**任务：为一次 2 节点 H100 训练写一份完整的「启动审计表」。**

以「在 ai2/jupiter 集群（H100）上用 2 节点 × 8 卡跑 template.py 的训练」为题，完成以下四件事，把本讲全部内容串起来：

1. **配置**：用 4.2.4 的两种方式（通用 CLI `--dry-run` 与 Python 构造）产出 launch 配置，必须包含：Weka 挂载 `oe-training-default → /weka/oe-training-default`、`torchrun=True`、`num_nodes=2`、`shared_filesystem=True`、`beaker_image=OLMoCoreBeakerImage.stable`。
2. **流程标注**：对照 4.1 的四步流程图，为你的每个配置字段标注它在哪一步生效。例如：`beaker_image` → 第①步（选容器）；`git`/`allow_dirty` → 第②步（决定克隆哪个 commit）；`pre_setup`/`post_setup` → 第②③步之间/之后；`cmd`/`torchrun` → 第④步；`weka_buckets`/`env_vars`/`env_secrets` → 容器启动环境（第①步即生效）。
3. **守卫验证**：弄脏工作树（`echo "# probe" >> README.md`），确认 `GitRepoState.from_env().is_dirty` 变 `True`，再写一段三句话的解释：为什么 OLMo-core 要在这里抛 `RuntimeError` 而不是默默继续（提示：容器克隆的是 commit，你的未提交改动进不去；checkpoint 里的 config.json 只记录 commit）。完成后 `git checkout -- README.md` 还原。
4. **镜像决策**：假设这轮训练需要换到 B300 集群并启用 rowwise EP（RMA 扩展），指出要改的两个配置项（`beaker_image` 换成 `stable_cu130`；如走内部脚本可加 `--preset olmo-ddp`，它会顺带设好镜像与 `post_setup` 预编译），以及对应镜像要用哪个 make 目标构建（`make beaker-image-cu130-fa4-rma`）。

**预期产出**：一页审计表，任何人拿到它都能不看源码回答：这个实验跑在什么镜像上、克隆了哪个 commit、每个节点做什么、数据从哪读、checkpoint 写到哪、为什么这份配置是可复现的。真正提交（`config.launch()`）需要 AI2 Beaker 凭证——**待本地验证**。

## 6. 本讲小结

- **四步 recipe**：Beaker 任务 = ①从预构建镜像起容器 → ②按当前 commit 克隆仓库（要求干净工作树）→ ③`pip install -e .` → ④运行 cmd（多 GPU/多节点默认被 torchrun 包装）；`pre_setup`/`post_setup` 分别插在克隆前与安装后。
- **镜像不含 OLMo-core 本体**：Dockerfile build 阶段装齐 torch、flash-attn、TE、grouped_gemm 等重依赖后显式卸载包本身；代码永远走「启动时克隆」的快车道，镜像只承担慢变的环境。
- **`BeakerLaunchConfig` 就是一块普通 Config 积木**：可 dotlist 覆盖（`--launch.num_nodes=2`）、可被 `build_launch_config()` 工厂批量组装；`num_nodes>1` 自动启用 replicas + leader 选举 + host networking + 失败传播 + 90 分钟同步启动窗口。
- **镜像名即版本说明**：`tch{torch}cu{cuda}{变体}{-fa4?}{-rma?}-{日期}`；`stable` 由 `_DEFAULT_TORCH`/`_DEFAULT_CUDA` 常量拼出，更新默认镜像须联动 CI（main.yml）。
- **dirty 守卫保护可复现性**：容器只会克隆 commit，本地未提交改动进不去；`allow_dirty=True` 是显式承认偏差的逃生阀。
- **构建矩阵解耦硬件代际**：CUDA 12.9（H100/B200）与 CUDA 13.0（+B300/sm_103）两个家族，FA4/RMA 功能层按需叠加，一份 cu130 镜像可通吃三代硬件。

## 7. 下一步学习建议

至此单元九（训练脚本与部署）全部完成，你已具备「从配置到集群」的完整链路视角。建议：

1. **动手验证**：若有 AI2 Beaker 环境，把 4.2.4 的 2 节点配置真实 `dry_run()`（会做全部校验但不提交）并观察 Gantry 打印的 recipe；再对比一次真实 `launch()` 后 Beaker 页面上各副本的状态与 `synchronized_start` 行为。
2. **回读监控闭环**：结合 [src/olmo_core/launch/beaker.py:698-841](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/src/olmo_core/launch/beaker.py#L698-L841) 的 `GantryMonitorCallback` 与 u6-l3 的回调系统，体会「训练内回调（WandB/Comet）」与「平台侧回调（Gantry）」如何互补。
3. **衔接高级单元**：u10-l1（float8 训练）会用到本讲镜像里的 TransformerEngine；u10-l2（自定义 CUDA 内核）解释了 grouped_gemm 与运行期编译扩展（`post_setup` 预编译 `symm_mem_vdev2d` 的场景）为何存在；u10-l9（OLMoDDP 融合路径）正是 `olmo-ddp` 预设与 fa4-rma 镜像服务的对象。
4. **若你要发布镜像**：通读 [Makefile:47-49](https://github.com/allenai/OLMo-core/blob/2510b6347c09f4ee93790427deb6aeadf22566c8/Makefile#L47-L49) 的升级检查清单，练习一次「升级 torch 版本需要改哪四处」的桌面推演。
