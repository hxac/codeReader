# 实验管理：Tracker 日志与 Warm Start 断点续训

## 1. 本讲目标

上一讲（u6-l1）我们精读了 `OnPolicyTrainer` 的装配与编排循环，留下了两个没展开的黑盒：`Tracker` 到底往实验目录里写了什么、`save_trainer_state` / `load_trainer_state` 是如何支撑断点续训的。本讲把这两个黑盒全部打开。学完本讲，你应该能够：

1. 列出一次 RL4LMs 实验目录中的 **8 类工件**（配置、日志、四类 jsonl、预测 json、checkpoint、最终模型），并说出每一类的**写入者**（哪个类的哪个方法、被谁调用）。
2. 跟踪从 `save_trainer_state` 到 `load_trainer_state` 的完整恢复流程：checkpoint 里存了哪几份 state、三层 mixin（policy / alg / trainer）各负责什么、重启后训练从哪个迭代号继续。
3. 会用 CLI 参数 `--log_to_wandb` / `--entity_name` 把训练指标接入 wandb，并知道各通道的指标键名前缀。

## 2. 前置知识

本讲默认你已读过 u6-l1（`OnPolicyTrainer` 的装配链与 `train_and_eval` 循环）。在此之外，只需要补充四个通俗概念：

- **jsonl 与 json 的区别**：`.json` 文件存一个完整的 JSON 值（对象或数组）；`.jsonl`（JSON Lines）文件每行是一个独立的 JSON 对象。jsonl 天然适合"追加写"——训练每轮往文件末尾加一行，就得到了一条随时间增长的日志流；而覆盖写的 json 适合"快照"——每次写都代表当前时刻的完整状态。
- **state_dict**：PyTorch 中模型的可学习参数被组织成一个字典（层名 → 张量），`model.state_dict()` 取出、`model.load_state_dict(sd)` 灌回。优化器（如 AdamW）也有自己的 `state_dict()`（动量、步数等）。checkpoint 的本质就是把这些字典连同少量元信息用 `torch.save` 序列化到磁盘。
- **mixin（混入类）**：一种 Python 组合技巧——把一组功能写在小类里，通过多继承"混入"宿主类。RL4LMs 的 warm start 能力不写在策略类和算法类的主体里，而是拆成一组只含 `get_state_dict` / `load_from_dict` 两个方法的小 mixin，谁需要就继承谁。好处是：状态存取逻辑与算法逻辑解耦，换算法不用重写存取代码。
- **wandb**：一个实验跟踪 SaaS 服务。`wandb.init()` 创建一次实验运行，`wandb.log(dict)` 把指标上传到云端画曲线。它只是 Tracker 的"可选第二通道"，不开也能完整训练。

## 3. 本讲源码地图

| 文件 | 作用 | 本讲关注点 |
|---|---|---|
| [rl4lms/envs/text_generation/logging_utils.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py) | `Tracker` 类：所有实验工件的唯一落盘出口 | 8 个写文件的方法 |
| [rl4lms/envs/text_generation/warm_start.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py) | 三层 warm start mixin：策略层、算法层、训练器层 | checkpoint 的内容与存取 |
| [rl4lms/envs/text_generation/training_utils.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py) | `OnPolicyTrainer` 与 `build_*` 工厂 | 存取调用点的时机 |
| [rl4lms/envs/text_generation/alg_wrappers.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py) | rollout 包装器 | `rollout_info.jsonl` 的写入时机 |
| [rl4lms/algorithms/ppo/ppo.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py)（同类还有 a2c.py / nlpo.py） | 各算法的 `train()` | `training_info.jsonl` 的写入时机 |
| [rl4lms/envs/text_generation/kl_controllers.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/kl_controllers.py) | KL 控制器 | 自适应系数随 checkpoint 存取 |
| [scripts/training/train_text_generation.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py) | 训练入口 | CLI 参数如何喂给 Tracker 与 wandb |

## 4. 核心概念与源码讲解

### 4.1 Tracker 工件清单：一次实验目录里的 8 类文件

#### 4.1.1 概念说明

训练一个 RL 实验会产生两类信息：**指标流**（随时间变化的数字：奖励、损失、KL……）和**模型状态**（某一时刻的全部可学习参数）。前者要"按时间序列追加"，后者要"原子快照"。`Tracker` 就是这两类信息的统一落盘出口——它自己没有任何训练逻辑，只是一个"知道往哪写、怎么写"的簿记员。

回顾 u1-l2：入口脚本把 `base_path/project_name/experiment_name` 三个 CLI 参数传给 Tracker，由此拼出唯一的实验目录。因此**同一次实验的所有工件都聚在一个目录里**，重启（断点续训）时用相同的三个参数就能找到上次的家。

#### 4.1.2 核心流程

Tracker 的写入方法可以按"文件模式"分成三组：

1. **构造时一次性写入**：`_init()` 创建实验目录、写 `config.json`（整个 YAML 配置的存档，让目录自描述）、初始化 `log.txt`（把全局 `logging` 同时接到文件和终端）。
2. **追加写（jsonl 流）**：`log_rollout_infos`（每轮 rollout 一行）、`log_training_infos`（每次 `train()` 一行）、`log_metrics`（每次评估、每个 split 一行）。文件按"流"命名：`rollout_info.jsonl`、`training_info.jsonl`、`{split}_split_metrics.jsonl`。
3. **覆盖写（快照）**：`log_predictions`（每个 epoch × 每个覆盖一个新文件 `epoch_{N}_{split}_split_predictions.json`）、`save_auto_model`（训练结束后存最终语言模型到 `model/`）。另外 `checkpoint_base_path` 属性为 warm start 提供 `checkpoints/` 目录挂载点。

wandb 是并行的第二通道：以上每个方法里 `if self._wandb_log:` 分支把同样的数据同步上传云端。

#### 4.1.3 源码精读

**构造与一次性工件。** `Tracker.__init__` 只存参数并调 `_init()`：

- [rl4lms/envs/text_generation/logging_utils.py:34-45](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L34-L45)：`_init` 把 `base_path/project_name/experiment_name` 三段拼成 `_run_path` 并 `os.makedirs(..., exist_ok=True)`；随后把整个 `run_config`（就是 YAML 加载出来的 dict）原样 dump 成 `config.json`。这一行让每个实验目录"自描述"——事后只看目录就能复原当时的全部超参。
- [rl4lms/envs/text_generation/logging_utils.py:47-56](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L47-L56)：用 `logging.basicConfig` 给根 logger 挂两个 handler——`FileHandler(log_path)` 写 `log.txt`，`RichHandler()` 美化终端输出。注意这是**进程级全局配置**：此后整个进程里任何模块用 `logging.info(...)` 打的内容（包括 warm start 的提示、评估的抽样预测）都会进 `log.txt`。
- [rl4lms/envs/text_generation/logging_utils.py:58-65](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L58-L65)：若 `wandb_log=True` 则 `wandb.init`，项目名/实验名/配置全部带过去。CLI 侧的接线在 [scripts/training/train_text_generation.py:59-82](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py#L59-L82)：`--log_to_wandb` 是 `store_true` 开关，`--entity_name` 指定 wandb 团队，`--project_name` / `--experiment_name` 一鱼两吃——既决定本地实验目录名，也决定 wandb 上的运行名。

**两条 jsonl 训练流。**

- [rl4lms/envs/text_generation/logging_utils.py:124-133](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L124-L133)：`log_rollout_infos` 把 dict 以 `"a"` 追加模式写进 `rollout_info.jsonl`。它的唯一调用方是 rollout 包装器在每轮 rollout 聚合完指标之后——[rl4lms/envs/text_generation/alg_wrappers.py:388-398](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L388-L398)：对 `ep_rew`、`kl_div_mean`、`ep_kl_rew` 等 7 个键计算均值与标准差（`_std` 后缀），再附上当前 `kl_coeff`，一次性交给 Tracker。所以 `rollout_info.jsonl` 的**每个键都自带 `rollout_info/` 前缀**，一行对应一次迭代。
- [rl4lms/envs/text_generation/logging_utils.py:135-144](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L135-L144)：`log_training_infos` 同样追加写 `training_info.jsonl`，调用方是**各算法自己的 `train()` 末尾**：[rl4lms/algorithms/ppo/ppo.py:319-327](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L319-L327)（键前缀 `ppo/`）、[rl4lms/algorithms/a2c/a2c.py:190-196](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/a2c/a2c.py#L190-L196)（前缀**仍是 `ppo/`**，u5-l4 提过的历史痕迹）、[rl4lms/algorithms/nlpo/nlpo.py:445-452](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/nlpo/nlpo.py#L445-L452)。注意：**trpo.py 从不调用这个方法**——用 TRPO 训练的实验目录里不会有 `training_info.jsonl`，只有 `rollout_info.jsonl`。

**两条评估流。**

- [rl4lms/envs/text_generation/logging_utils.py:67-74](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L67-L74)：`log_predictions` 用 `"w"` 覆盖模式写 `epoch_{epoch}_{split_name}_split_predictions.json`——文件名里含 epoch，所以正常训练中每次评估得到一个新文件；只有重跑同一迭代（比如断点续训的 off-by-one 重复，见 4.3）时才会真正覆盖旧文件。函数后半段 [L76-81](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L76-L81) 会随机抽 10 条预测打进 `log.txt` 方便肉眼检查。
- [rl4lms/envs/text_generation/logging_utils.py:101-122](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L101-L122)：`log_metrics` 给指标包上 `{"epoch": N, "metrics": {...}}` 外壳后追加进 `{split}_split_metrics.jsonl`；wandb 通道把键改写成 `{split}/{metric_key}` 前缀（如 `val/ep_rew`）。两方法的调用方都是评估管线 [rl4lms/envs/text_generation/evaluation_utils.py:93-97](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/evaluation_utils.py#L93-L97)，时机由 u6-l1 讲过的三类评估触发。

**两个模型工件。**

- [rl4lms/envs/text_generation/logging_utils.py:150-156](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L150-L156)：`save_auto_model` 把模型 `save_pretrained` 到 `model/`；`checkpoint_base_path` 属性把 `checkpoints/` 目录提供给 warm start 使用。`save_auto_model` 的调用在训练循环末尾 [rl4lms/envs/text_generation/training_utils.py:219-222](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L219-L222)——只存 `self._alg.policy.get_language_model()`，即**语言模型主干**，不含 value head 和 ref 模型。附带一提：监督训练器把 HF Trainer 的 `output_dir` 也指到同一个 `checkpoint_base_path`（[rl4lms/envs/text_generation/training_utils.py:296](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L296)），让两种训练器的产物住进同一种目录结构（u6-l4 展开）。
- 还有一个小尾巴：[rl4lms/envs/text_generation/logging_utils.py:146-148](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L146-L148) 的 `done()` 会调 `wandb.finish()`，但全仓库搜索它的调用方只有文件底部的 `__main__` 演示——**真实训练路径从不调用它**，wandb run 是靠进程退出来收尾的。

汇总成一张"8 类工件 ↔ 写入者"对照表（本讲的第一个核心交付物，综合实践中你要亲自验证它）：

| # | 文件 | 写入方法（logging_utils.py） | 调用方 | 模式 |
|---|---|---|---|---|
| 1 | `config.json` | `Tracker._init`（L43-45） | 入口脚本构建 Tracker 时 | 覆盖，仅一次 |
| 2 | `log.txt` | `logging.basicConfig`（L48-56） | 全进程的 `logging.*` | 追加 |
| 3 | `rollout_info.jsonl` | `log_rollout_infos`（L124-133） | alg_wrappers.py:398，每轮 rollout | 追加 |
| 4 | `training_info.jsonl` | `log_training_infos`（L135-144） | ppo.py:327 / a2c.py:196 / nlpo.py:452（TRPO 无） | 追加 |
| 5 | `epoch_N_{split}_split_predictions.json` | `log_predictions`（L67-74） | evaluation_utils.py:95 / utils_supervised.py:41 | 覆盖（每 epoch×split 一个文件） |
| 6 | `{split}_split_metrics.jsonl` | `log_metrics`（L101-112） | evaluation_utils.py:97 / utils_supervised.py:43 | 追加 |
| 7 | `checkpoints/checkpoint_N` | `save_trainer_state`（warm_start.py:157 的 `torch.save`） | training_utils.py:208-210，每 `save_every` 迭代 | 递增新文件 |
| 8 | `model/` | `save_auto_model`（L150-152） | training_utils.py:221，训练结束 | 一次性 |

#### 4.1.4 代码实践

**实践目标**：不训练任何模型，仅用几行代码把 Tracker "驱动"起来，亲眼确认 8 类工件中的前 6 类如何产生、两种文件模式的区别。

**操作步骤**（以下为示例代码，可直接存成脚本运行）：

```python
# 示例代码：离线驱动 Tracker
from rl4lms.envs.text_generation.logging_utils import Tracker

tracker = Tracker(
    base_path_to_store_results="./demo_logs",   # CLI 的 base_path
    run_config={"alg": {"id": "ppo"}},           # 真实场景这里是整个 YAML dict
    project_name="demo_project",
    experiment_name="demo_exp",
)
tracker.log_predictions(0, "val", [
    {"sample_id": "1", "prompt_text": "'", "generated_text": "1 2 3"},
])
tracker.log_metrics(0, "val", {"ep_rew": 0.42})
tracker.log_metrics(1, "val", {"ep_rew": 0.55})   # 再写一行，验证追加
tracker.log_rollout_infos({"rollout_info/ep_rew": 0.5})
tracker.log_training_infos({"ppo/value_loss": 0.1})
tracker.log_predictions(0, "val", [
    {"sample_id": "1", "prompt_text": "'", "generated_text": "9 9 9"},
])   # 同一 epoch 重写，验证覆盖
```

**需要观察的现象**：

1. `demo_logs/demo_project/demo_exp/` 下出现 `config.json`、`log.txt`、`epoch_0_val_split_predictions.json`、`val_split_metrics.jsonl`、`rollout_info.jsonl`、`training_info.jsonl`。
2. 打开 `val_split_metrics.jsonl`：应有**两行**（各含 `epoch` 与 `metrics` 外壳）。
3. 打开 `epoch_0_val_split_predictions.json`：生成文本应是 `"9 9 9"`——第二次调用覆盖了第一次的 `"1 2 3"`。
4. 终端同时出现彩色日志（RichHandler），且 `log.txt` 里有相同内容。

**预期结果**：追加流（jsonl）越写越长，快照（json）永远只反映最后一次写入。这正是"时间序列"与"快照"两种工件模式的可感差异。

（本实践不依赖 GPU 与模型权重；`import wandb` 只在模块顶部发生，`wandb_log` 默认关闭时不会联网。运行结果待本地验证。）

另外留意：logging_utils.py 自带的 `__main__` 演示（[L162-199](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L162-L199)）有一处位置参数错位——`Tracker(base_path, run_config, "Test run", True)` 把 `True` 传给了第 4 个参数 `experiment_name`，`os.path.join` 遇到 bool 会直接抛 `TypeError`。这个演示照跑是会崩的，上面的示例代码就是它的修正版。

#### 4.1.5 小练习与答案

**练习 1**：为什么预测文件用覆盖写、指标文件用追加写？如果反过来会发生什么？

**答案**：预测记录每个迭代可能上千条、体积大，且通常只关心"最新一次"，文件名含 epoch 让每次评估各得一个文件，`"w"` 模式只在重跑同一迭代时防止旧数据混淆；指标是稀疏数字、体积小，按 split 命名一个文件追加行、以 `epoch` 字段区分时间，天然形成可画曲线的时间序列。若反过来：指标覆盖写会丢失全部历史曲线；预测追加进单文件则体积爆炸且旧预测无意义。

**练习 2**：你用 TRPO 跑完一次实验，打开实验目录发现没有 `training_info.jsonl`，是坏了吗？

**答案**：没坏。`log_training_infos` 只被 ppo.py / a2c.py / nlpo.py 调用，trpo.py 的 `train()` 从不调用它，所以 TRPO 实验只有 `rollout_info.jsonl` 一条训练侧日志流。

**练习 3**：想在 wandb 上看到 `val` 的指标曲线，最少需要做什么？指标在 wandb 里的键名长什么样？

**答案**：训练命令加 `--log_to_wandb`（必要时加 `--entity_name` 指定团队空间）。键名会被 [logging_utils.py:115-118](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L115-L118) 改写成 `val/指标名`，另附 `epoch`；rollout 指标则原样使用 `rollout_info/...` 前缀，训练指标使用 `ppo/...` 前缀。

### 4.2 三层 Warm Start Mixin：checkpoint 里装了什么

#### 4.2.1 概念说明

"断点续训"要求把某一时刻的训练现场完整冻结下来。RL4LMs 的训练现场分布在三个层次，每层各有一个 mixin 负责自己的存取：

1. **策略层（policy mixin）**：语言模型本体。要存 actor（policy 模型）、critic（value 模型 + value head）和优化器状态——不存优化器的话，AdamW 的动量清零，重启后前几步更新方向会抖。
2. **算法层（alg mixin）**：在线策略算法几乎不需要存 rollout buffer（下一轮就重新采样），唯一有"演化状态"的是自适应 KL 控制器的系数 \(\beta\)。
3. **训练器层（trainer mixin）**：迭代号 `current_iter`——重启后要知道从哪继续；以及 checkpoint 的定位与落盘动作本身。

一个 checkpoint 的内容可以形式化写成：

\[ \text{checkpoint}_k = \{\; S_{\text{policy}} \;,\; S_{\text{alg}} \;,\; S_{\text{trainer}} \;\} \]

其中策略层给出 \(S_{\text{policy}} = \{\theta_{\text{actor}}, \theta_{\text{value}}, \theta_{\text{head}}, \Omega_{\text{opt}}\}\)（NLPO 还多一份 \(\theta_{\text{mask}}\)），算法层给出 \(S_{\text{alg}} = \{\beta, \text{target\_kl}\}\)，训练器层给出 \(S_{\text{trainer}} = \{\text{current\_iter}\}\)。

注意一个显眼的**不在场者**：ref 参考模型不存。因为 u4-l2 讲过它自始至终冻结、等于预训练初始权重——重启时从 `model_name` 重新加载预训练权重再 `deepcopy` 就能复原，存它纯属浪费磁盘。

#### 4.2.2 核心流程

保存（每次 `save_every` 迭代结束时）：

```
train_and_eval 循环 → save_trainer_state(tracker, policy, trainer_state)
    ├─ self._alg.get_state_dict()      → OnPolicyWarmStartMixin → KLController.get_state_dict()
    ├─ policy.get_state_dict()         → ActorCriticWarmStartMixin → 4 份 state_dict
    └─ trainer_state                   → {"current_iter": 刚完成的迭代号}
    → torch.save 合并成 checkpoints/checkpoint_N（N = 已有最大编号 + 1）
```

恢复（进程重启后，`OnPolicyTrainer._setup` 的**第一步**）：

```
load_trainer_state(tracker)
    ├─ _get_recent_ckpt_path → 列出 checkpoints/，按编号取最大
    ├─ torch.load → 拆出 _policy_state_dict / _alg_state_dict / _trainer_state
    └─ 三份 dict 随后流入装配链：
        ├─ build_alg: policy_args["state_dict"] → 策略 __init__ 末尾 load_from_dict
        ├─ build_alg: alg.load_from_dict(alg_state) → KLController.load_from_state_dict
        └─ train_and_eval: iter_start = _trainer_state["current_iter"]
```

三层在恢复链上的注入点不同：策略层在**构造期**（模型搭好骨架后立即灌权重），算法层在**装配期**（`build_alg` 的最后一行），训练器层在**循环开始前**。u6-l1 强调过 `load_trainer_state` 必须是 `_setup` 第一步，原因就在这里——后面所有 build 都要消费它拆出来的三份 dict。

#### 4.2.3 源码精读

**策略层三个 mixin。**

- [rl4lms/envs/text_generation/warm_start.py:12-23](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py#L12-L23)：`ActorOnlyWarmStartMixin` 只存 policy 模型 + 优化器，是给"没有 critic"的策略用的——当前注册的策略都用不到它（主训练路径无使用者）。
- [rl4lms/envs/text_generation/warm_start.py:26-41](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py#L26-L41)：`ActorCriticWarmStartMixin` 是主力，`get_state_dict` 收齐 policy 模型、value 模型、value head、优化器四份；`load_from_dict` 逐份灌回。谁在用它？——[rl4lms/envs/text_generation/policy/causal_policy.py:37](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L37) 的 `class CausalLMActorCriticPolicy(LMActorCriticPolicy, ActorCriticWarmStartMixin)` 和 [rl4lms/envs/text_generation/policy/seq2seq_policy.py:35](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/seq2seq_policy.py#L35) 的 Seq2Seq 版，两族策略同一份存取代码——这正是 mixin 的价值。
- [rl4lms/envs/text_generation/warm_start.py:44-60](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py#L44-L60)：`MaskableActorCriticWarmStartMixin` 在四份之外多存一份 `mask_model`——u5-l5 讲过 NLPO 的掩码模型要周期性同步，所以它也是可学习状态。使用者是两个 Masked 策略类：[rl4lms/envs/text_generation/policy/causal_policy.py:315](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L315) 与 [rl4lms/envs/text_generation/policy/seq2seq_policy.py:346](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/seq2seq_policy.py#L346)。

策略层如何被"喂"checkpoint？装配时 [rl4lms/envs/text_generation/training_utils.py:109-110](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L109-L110) 把 `policy_state` 塞进 `policy_args["state_dict"]`，策略构造函数把它收作形参（[rl4lms/envs/text_generation/policy/causal_policy.py:51](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L51)），在搭完三份模型骨架后调用 [L66](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L66) 的 `self.load_from_dict(state_dict)` 完成覆写。顺序很重要：先从 `model_name` 加载预训练骨架（ref 也在此刻 deepcopy 出来），再用 checkpoint 覆写 policy/value——这样 ref 自然保持预训练初始权重。

**算法层 mixin。**

- [rl4lms/envs/text_generation/warm_start.py:64-75](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py#L64-L75)：`OnPolicyWarmStartMixin` 注释直说"只存 KL 控制器就够了"——在线策略算法没有跨 rollout 的状态（buffer 每轮重建）。底层存取由 [rl4lms/envs/text_generation/kl_controllers.py:23-32](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/kl_controllers.py#L23-L32) 实现：`{"target_kl", "current_kl_coeff"}`。u5-l2 讲过 \(\beta\) 会按实测 KL 自适应漂移，所以它是**唯一必须跨重启存下来的算法状态**，否则重启后 \(\beta\) 回到 YAML 初始值，缰绳松紧凭空跳变。
- 它如何进入算法类？答案在 u5-l1 的动态组合：[rl4lms/envs/text_generation/alg_wrappers.py:98](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L98) `class OnPolicyAlgText(alg_class, OnPolicyWarmStartMixin)`——运行时把 PPO/A2C/TRPO/NLPO 类和这个 mixin 拼成新类。恢复动作发生在装配链末尾：[rl4lms/envs/text_generation/training_utils.py:122](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L122) `alg.load_from_dict(alg_state)`。
- [rl4lms/envs/text_generation/warm_start.py:78-89](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py#L78-L89)：`OffPolicyWarmStartMixin` 存 replay buffer，注释还留着 `# TBD` 的疑问——仓库目前没有任何 off-policy 算法，它是为未来预留的死代码。

**训练器层 mixin。** [rl4lms/envs/text_generation/warm_start.py:93-157](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py#L93-L157) 的 `TrainerWarmStartMixin` 承担 checkpoint 的"定位、装载、落盘"三件事，4.3 节结合续训流程精读。

#### 4.2.4 代码实践

**实践目标**：不加载任何大模型，用两个 `torch.nn.Linear` 冒充语言模型，验证策略层与算法层 mixin 的存取语义（键集合、覆写、恢复）。

**操作步骤**（示例代码）：

```python
# 示例代码：离线验证 warm start mixin
import torch
from rl4lms.envs.text_generation.warm_start import (
    ActorCriticWarmStartMixin, OnPolicyWarmStartMixin)
from rl4lms.envs.text_generation.kl_controllers import KLController

class FakeLM(ActorCriticWarmStartMixin):   # 只混入存取能力
    def __init__(self):
        self._policy_model = torch.nn.Linear(4, 4)
        self._value_model = torch.nn.Linear(4, 4)
        self._value_head  = torch.nn.Linear(4, 1)
        self.optimizer = torch.optim.AdamW(self._policy_model.parameters())

lm = FakeLM()
sd = lm.get_state_dict()
print(sorted(sd.keys()))          # 期望 4 个键

with torch.no_grad():              # 模拟训练把权重改掉
    lm._policy_model.weight.zero_()
lm.load_from_dict(sd)              # 恢复
assert torch.equal(lm._policy_model.weight, sd["policy_model"]["weight"])

class FakeAlg(OnPolicyWarmStartMixin):
    def __init__(self):
        self._kl_controller = KLController(kl_coeff=0.02, target_kl=2)

alg = FakeAlg()
alg._kl_controller.step(torch.tensor(3.0))   # 让 beta 漂移一下
print("漂移后的 beta =", alg._kl_controller.kl_coeff)
saved = alg.get_state_dict()
alg._kl_controller._kl_coeff = 0.02          # 伪装重启回初始值
alg.load_from_dict(saved)
print("恢复后的 beta =", alg._kl_controller.kl_coeff)
```

**需要观察的现象**：`sd` 的键恰为 `['optimizer', 'policy_model', 'value_head', 'value_model']`；恢复断言通过；`FakeAlg` 的 \(\beta\) 在 step 后偏离 0.02，`load_from_dict` 后变回漂移后的值。

**预期结果**：三层 mixin 的存取就是纯字典搬运，没有隐藏逻辑；checkpoint 恢复 = 逐份 `load_state_dict`。运行结果待本地验证。

#### 4.2.5 小练习与答案

**练习 1**：checkpoint 里存了哪几份 state？为什么 ref 模型不用存？

**答案**：策略层存 policy 模型、value 模型、value head、优化器（NLPO 再加 mask 模型）；算法层存 KL 控制器的 `target_kl` 与 `current_kl_coeff`；训练器层存 `current_iter`。ref 模型全程冻结、恒等于预训练初始权重，重启时由 `model_name` 重新加载并 `deepcopy` 即可复原，存储纯属浪费。

**练习 2**：由此推出一个续训的隐式契约——如果重启时把 YAML 里的 `model_name` 换成另一个模型，会发生什么？

**答案**：policy/value 会被 checkpoint 覆写成原实验的权重，但 ref 模型是新 `model_name` 的预训练权重——KL 奖励的基准凭空变了，训练动力学与原实验不再连续。所以续训配置必须与原实验保持相同的 `model_name`（框架不校验这一点）。

**练习 3**：为什么 `OnPolicyWarmStartMixin` 只存 KL 控制器、连 rollout buffer 都不存？

**答案**：在线策略算法的 buffer 每轮 rollout 重建、用完即弃（u5-l1），没有跨迭代的"经验记忆"；唯一的演化状态是自适应 KL 系数 \(\beta\)。off-policy 算法才需要存 replay buffer——`OffPolicyWarmStartMixin` 就是为那个未来预留的，目前无人使用。

### 4.3 断点续训实验：从 save_trainer_state 到 load_trainer_state

#### 4.3.1 概念说明

把 4.1（工件）与 4.2（mixin）拼起来，就得到完整的断点续训机制：**训练器层 mixin 是导演**——它决定"什么时候存"（循环里）、"存到哪"（`checkpoints/`）、"重启后读哪个"（编号最大的）；策略层与算法层 mixin 只是提供"内容物"的供应商。

这套机制是**递增式**的：每次保存生成编号 +1 的新文件 `checkpoint_0`、`checkpoint_1`、……全部留在磁盘上（源码里"只留最后一个、覆盖"的注释与实际行为不符，见下），重启时挑编号最大的一个装载。

#### 4.3.2 核心流程

保存时机（承接 u6-l1 的循环语义，0 基迭代号）：

```
for epoch in range(iter_start, n_iters):      # epoch 实为迭代号
    trainer_state["current_iter"] = epoch     # 先记账
    alg.learn(n_envs × n_steps)               # 后训练
    if (epoch + 1) % save_every == 0:
        save_trainer_state(...)               # checkpoint 内容物见 4.2
    if (epoch + 1) % eval_every == 0:
        evaluate_on_datapools(splits=["val"])
```

恢复流程（进程重启后）：

```
OnPolicyTrainer._setup()
  ① load_trainer_state(tracker)          ← 必须最先执行（u6-l1）
       _get_recent_ckpt_path → checkpoints/ 里编号最大者
       torch.load → {policy_state, alg_state, trainer_state}
  ② build_tokenizer / reward / metrics / datapool / env   ← 与有无 checkpoint 无关，照常重建
  ③ build_alg(..., policy_state, alg_state)
       策略 __init__ 末尾 load_from_dict(policy_state)    ← 恢复 4 份权重
       alg.load_from_dict(alg_state)                     ← 恢复 β
train_and_eval()
  iter_start = trainer_state["current_iter"]
  预训练前评估（epoch=iter_start）→ for epoch in range(iter_start, n_iters) → 继续
```

**Off-by-one 边界行为**（u6-l1 提过，这里把账算清）：`save_every=20` 时第一个 checkpoint 在 `epoch=19` 训练**完成后**保存，其中 `current_iter=19`。重启后 `iter_start=19`，循环 `range(19, n_iters)` 又从 `epoch=19` 开始——**上一个 checkpoint 对应的那次迭代被重复训练一遍**。若保存时记录的是 `epoch+1`（即"已完成到第 20 个迭代"）语义才严格正确；当前实现等价于"最多重训一个 `save_every` 分之一的进度"，通常无害，但意味着 checkpoint 并非精确断点。

#### 4.3.3 源码精读

**定位最新 checkpoint。** [rl4lms/envs/text_generation/warm_start.py:94-111](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py#L94-L111)：`os.listdir` 列出 `checkpoints/`（目录不存在则现场创建并视为无 checkpoint），按 `int(ckpt.split("_")[1])` **降序**排序取第一个——即编号最大的 `checkpoint_N`。没有 checkpoint 时返回 `(None, None)`，走冷启动。

**装载。** [rl4lms/envs/text_generation/warm_start.py:113-141](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py#L113-L141)：

- [L117-123](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py#L117-L123)：`torch.load(recent_ckpt_path, map_location=torch.device("cuda"))`——**硬编码 CUDA**！随后拆出三份 dict 存到实例属性上。日志打出两句话：`"Model checkpoint found - Warm starting"`（L120）和 `"Loaded the current trainer state from: {trainer_state}"`（L125-126）——这正是实践任务要找的两行。
- [L128-141](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py#L128-L141)：整个装载包在 `try/except Exception` 里——**任何异常**（checkpoint 损坏、或者 CPU-only 机器上 `map_location="cuda"` 直接抛 `RuntimeError`）都被吞掉并降级为冷启动，`log.txt` 里留下 `Exception while doing warm start ...` 与 `Checkpoint may be corrupted...skipping warm start`。这个设计健壮（坏 checkpoint 不至于让实验起不来），但也意味着**无 GPU 的机器上断点续训会静默失效**，只能从日志里发现。

**保存。** [rl4lms/envs/text_generation/warm_start.py:143-157](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py#L143-L157)：把三层 mixin 的产出合并成 `{"alg_state", "policy_state", "trainer_state"}`；[L153-157](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py#L153-L157) 计算新编号——首次保存（`recent_ckpt_id is None`）编号 0，此后每次 +1，`torch.save(..., pickle_protocol=4)` 落盘。**注意**：L153 的注释写着 *"hot fix - just to save only the last checkpoint (overwrite)"*（只留最后一个、覆盖），但代码实际做的是编号递增、**保留全部** checkpoint——注释与行为不符，以代码为准。每个 checkpoint 都包含两份模型权重加 AdamW 动量，磁盘占用会随训练稳定增长，长实验要留意空间。

**调用点的时机。** [rl4lms/envs/text_generation/training_utils.py:194-214](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L194-L214)：`iter_start = self._trainer_state["current_iter"]`（L196）——冷启动时它是 0（[warm_start.py:130-132](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py#L130-L132) 初始化的），warm start 时是断点值；先做训练前评估（L197），再进入 `range(iter_start, n_iters)` 主循环；每迭代**先记账后训练**（L202-205），`save_every`（默认 20，L208）与 `eval_every`（L213）都按 `(epoch + 1)` 取模判定。`_setup` 中 [L151-153](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L151-L153) 的 `load_trainer_state` 是第一条语句——它产出的三份 dict 随后在 [L164-167](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L164-L167) 流入 `build_alg`。

#### 4.3.4 代码实践（本讲主实践）

**实践目标**：亲历一次真实的断点续训——中断、重启、确认从断点继续，并整理"文件 ↔ 写入代码"对照表。

**操作步骤**：

1. **改配置**：复制 [scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml) 为一个自用副本，改三处：`n_iters: 10`；`save_every: 1`（默认 20——第 10 个迭代中断时可能一个 checkpoint 都没有，续训无从谈起）；`eval_every: 5` 保持或调小均可。
2. **第一次运行**：`python scripts/training/train_text_generation.py --config_path <你的配置>`，记下默认实验目录 `{当前目录}/rl4lm_exps/rl4lm_experiment/`。看到至少 3 行 `Rollout Info: {...}`（即至少 3 个迭代完成、`checkpoints/` 里已有 `checkpoint_0/1/2`）后按 **Ctrl-C**。
3. **重启**：完全相同的命令再跑一次（三个定位参数都走默认值即可命中同一目录）。
4. **验证恢复**：打开实验目录下的 `log.txt`，从后往前找两行日志：
   - `Model checkpoint found - Warm starting`（来自 [warm_start.py:120](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py#L120)）；
   - `Loaded the current trainer state from: {'current_iter': N}`（来自 [warm_start.py:125-126](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py#L125-L126)）。
5. **交叉验证迭代号**：N 应等于你中断前完成的最后一个迭代号；随后 `rollout_info.jsonl` 的行数在中断点基础上继续增长（而不是清零），`kl_coeff` 也不应跳回 YAML 初始值 0.02（\(\beta\) 已随 checkpoint 恢复）。若做对照实验（改 `base_path` 从零跑），可发现续训会多出一次重复迭代——off-by-one 的实证。
6. **对照表**：训练自然结束后，`tree`（或 `ls -R`）整个实验目录，对照 4.1 的 8 行表格逐项打勾，把每行的"写入方法行号"在文件里肉眼确认一遍。

**需要观察的现象**：重启后终端先是正常装配流程的日志，随后出现 "Warm starting" 与恢复的 `current_iter`；训练不重新从迭代 0 的效果开始（`ep_rew` 延续中断前的水平继续爬升）。

**预期结果**：8 类工件齐全；`checkpoints/` 里有 10 个递增编号的文件；最终 `model/` 目录里是训练完的语言模型。

**重要前提**：`load_trainer_state` 硬编码 `map_location=torch.device("cuda")`，**断点续训只在有 GPU 的机器上生效**；CPU-only 机器上会走异常分支降级为冷启动，`log.txt` 里可见 `Exception while doing warm start ... skipping warm start`。本实践需要一块 GPU，且首次运行要联网下载 gpt2 权重。运行结果待本地验证。

#### 4.3.5 小练习与答案

**练习 1**：保持默认 `save_every: 20`，在第 10 个迭代时 Ctrl-C，重启后会发生什么？

**答案**：第一个 checkpoint 要到 `epoch=19` 训练完成后才产生，此时 `checkpoints/` 是空的，`_get_recent_ckpt_path` 返回 `None`，重启等于从零开始——前 10 个迭代白跑。这正是实践中把 `save_every` 调小的原因。

**练习 2**：`save_every: 20`、正常跑到第 40 个迭代后重启，`log.txt` 里 `current_iter` 是多少？哪次迭代会被重复训练？

**答案**：最后一个 checkpoint 在 `epoch=39` 完成后保存，`current_iter=39`；重启后 `range(39, n_iters)` 从 `epoch=39` 开始，第 40 个迭代（0 基的 39）被重复训练一次——"先记账后训练"的 off-by-one。

**练习 3**：你在无 GPU 的服务器上完成练习 1 的主实践，重启后日志里没有 "Warm starting"，训练还从零开始了。读源码解释原因。

**答案**：[warm_start.py:117-119](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py#L117-L119) 的 `torch.load(..., map_location=torch.device("cuda"))` 在无 CUDA 的机器上抛 `RuntimeError`，被 [L133-141](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py#L133-L141) 的 `except` 捕获后降级为冷启动，日志里应有 `Exception while doing warm start` 字样。修复方式是把 `map_location` 改成自适应设备（如 `"cuda" if torch.cuda.is_available() else "cpu"`）——作为练习改动可以，但注意别提交对源码的修改。

## 5. 综合实践

把本讲三块知识串成一个完整的"实验管理"小课题：

1. **端到端跑通并管理一次实验**：按 4.3.4 的配置（`n_iters: 10`、`save_every: 1`）跑完整训练（不中断），得到一个"8 类工件全家福"目录。
2. **中途断点续训**：另起一个 `experiment_name`，重跑一次但中途 Ctrl-C 后重启，对比两次实验的 `rollout_info.jsonl`：
   - 用 10 行 pandas 把两个文件的 `rollout_info/ep_rew` 各画成一条曲线（或直接打印逐行数值）；
   - 确认续训曲线从中断点水平继续，并定位到那个"重复迭代"造成的多一行。
3. **产出交付物**：写一份 `experiment-inventory.md`（放在你自己的笔记目录，不要写进仓库源码），内容是：
   - 一张完整的目录树（`tree <实验目录>`）；
   - 4.1 对照表的验证版：每行补上"实际观测"（文件是否存在、追加/覆盖行为是否与预期一致、`checkpoints/` 文件数是否等于迭代数）；
   - 三行日志摘录：`Warm starting`、`Loaded the current trainer state from: ...`、以及 wandb 开关对比（`--log_to_wandb` 前后各跑一次小迭代数实验，截图或抄录 wandb 面板上 `rollout_info/ep_rew` 与 `val/...` 两条曲线）。
4. **（可选进阶）**：不修改仓库源码，写一个独立脚本加载 `checkpoints/checkpoint_N`，用 `torch.load(..., map_location="cpu")` 打印它的顶层键与 `policy_state` 的子键，验证 4.2 的"内容物清单"与真实文件一致。

## 6. 本讲小结

- **Tracker 是唯一落盘出口**：一次实验产出 8 类工件——`config.json`（自描述配置）、`log.txt`（全局日志）、`rollout_info.jsonl`（每轮 rollout，写入者 alg_wrappers.py:398）、`training_info.jsonl`（每次 train()，写入者 ppo/a2c/nlpo，**TRPO 不写**）、`epoch_N_{split}_split_predictions.json`（覆盖式预测快照）、`{split}_split_metrics.jsonl`（追加式指标流）、`checkpoints/checkpoint_N`（warm start 存档）、`model/`（最终语言模型主干）。
- **三层 mixin 分工**：策略层存 actor/critic/优化器（NLPO 加 mask 模型）、算法层只存 KL 控制器状态、训练器层存迭代号并负责 checkpoint 的定位与落盘；ref 模型因冻结而不存。
- **恢复链**：`load_trainer_state` 必须是 `_setup` 第一步，拆出的三份 dict 分别在策略构造期、`build_alg` 末尾、`train_and_eval` 开头注入。
- **递增式 + off-by-one**：checkpoint 编号只增不减（源码"覆盖"注释与行为不符），`current_iter` 记的是"刚完成的迭代号"，重启会把该迭代再训一遍。
- **两个实践坑**：`torch.load` 硬编码 CUDA——无 GPU 时 warm start 静默降级冷启动；`save_every` 默认 20——过早中断会没有任何 checkpoint 可续。
- **wandb 是并行第二通道**：CLI 加 `--log_to_wandb`（可选 `--entity_name`）即可把三股流同步上云，键前缀分别是 `rollout_info/`、`ppo/`、`{split}/`；`wandb.finish()` 在真实训练路径中从不被调用。

## 7. 下一步学习建议

本讲补完了 u6-l1 留下的两个黑盒，第 6 单元到此只剩最后一条主线：**u6-l4 监督训练基线（SupervisedTrainer）**——它复用了本讲的 Tracker 与 `checkpoint_base_path`（HF Trainer 的 `output_dir` 也指到 `checkpoints/`），建议读时对照本讲的工件清单，观察监督路径产出哪些相同/不同的文件。之后即可进入第 7 单元的高级实践：u7-l1 的"从零接入新任务"会同时用到本讲的目录管理知识（用 Tracker 判断实验产物是否齐全），而 u7-l6 架构复盘要求你把 warm start 三层 mixin 纳入整张数据流图。如果想深挖本讲的两个遗留点，可以思考：`map_location` 硬编码 CUDA 的修复会怎样改变无 GPU 机器的续训行为；以及"先记账后训练"若改为"完成后记账"，`save_trainer_state` 与 `load_trainer_state` 各需要动哪一行才能消除 off-by-one。
