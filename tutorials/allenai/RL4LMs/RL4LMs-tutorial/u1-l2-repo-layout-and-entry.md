# 源码地图：从 train_text_generation.py 进入

## 1. 本讲目标

上一讲（u1-l1）我们回答了 RL4LMs "是什么"：一个把文本生成建模为强化学习（RL）问题、用任意奖励函数微调语言模型的模块化库。本讲回答"在哪里"和"从哪进"：

- **画出仓库职责地图**：`rl4lms` 包里 `algorithms`、`data_pools`、`envs`、`core_components` 各管什么，`scripts/` 里有哪些可执行入口；
- **读懂唯一训练入口** `scripts/training/train_text_generation.py`：它只有 92 行，却串起了整个系统的启动过程；
- **掌握 6 个命令行参数**（`config_path`、`project_name`、`experiment_name`、`entity_name`、`base_path_to_store_results`、`log_to_wandb`）各自的作用与默认值；
- **理解分派逻辑**：一个 YAML 配置文件如何根据 `alg.id` 是否含 `supervised` 这个词，被交给 `OnPolicyTrainer` 或 `SupervisedTrainer`。

学完本讲，你应该能独立回答两个问题："我想改训练配置，该动哪个文件？"、"我想读训练代码，该从哪一行读起？"

## 2. 前置知识

本讲不要求你懂 RL 算法细节，但以下四个概念需要先建立：

- **YAML 配置文件**：一种用缩进表示嵌套的键值对格式。RL4LMs 用一个 YAML 文件描述一次训练的全部设置（用什么数据、什么奖励、什么模型、训练多少步）。顶层一个键叫一个"配置块"（block），例如 `tokenizer:` 下面缩进的内容都属于这个块。Python 里 `yaml.safe_load(fp)` 会把它读成一个嵌套的 `dict`。
- **argparse 命令行解析**：Python 标准库中定义 CLI 参数的工具。`parser.add_argument("--xxx", type=str, default="yyy")` 声明一个参数，`parser.parse_args()` 把终端里敲的 `--xxx abc` 变成对象属性 `args.xxx`。
- **"薄入口 + 厚库"**：一种常见的工程约定——命令行脚本只做"读配置、建对象、调方法"三件事，真正的逻辑全部放在可安装的 Python 包里。RL4LMs 严格遵守这一约定，好处是同一套逻辑既能从命令行用，也能在 Notebook 里 `import` 进来用。
- **注册表（Registry）**：一个"字符串 id → Python 类"的对照表。YAML 里只能写字符串（如 `id: ppo`），代码靠注册表把 `ppo` 这个字符串翻译成真正的 PPO 算法类。本讲只需知道"有这么张表"，它的内部结构在第 6 单元（u6-l2）精讲。

另外，请确认你已完成上一讲的安装实践（`pip install -e .`），因为本讲的代码实践要运行入口脚本的 `--help`，而脚本第 6 行起就 `import rl4lms`——包没装好，连帮助信息都打不出来。

## 3. 本讲源码地图

本讲涉及的关键文件如下（均可点击行号链接跳转到当前 HEAD 的永久快照）：

| 文件 | 作用 |
|---|---|
| [scripts/training/train_text_generation.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py) | **全仓库唯一的训练入口脚本**：解析命令行 → 加载 YAML → 构建 Tracker → 分派 Trainer |
| [rl4lms/envs/text_generation/training_utils.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py) | 两个 Trainer 类（`OnPolicyTrainer`/`SupervisedTrainer`）与六个 `build_*` 工厂函数，是入口脚本的"下一站" |
| [rl4lms/envs/text_generation/logging_utils.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py) | `Tracker` 类：创建结果目录、保存 config、初始化日志与 wandb |
| [scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml) | 合成任务的 PPO 配置样例（六个顶层键的完整实例） |
| [scripts/training/task_configs/summarization/t5_supervised.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_supervised.yml) | 监督训练配置样例（注意它只有四个顶层键） |
| [setup.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/setup.py) | 包定义：什么目录会被安装、依赖什么 |
| [README.md](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md) | Quick Start 命令与 YAML 各配置块的官方说明 |

## 4. 核心概念与源码讲解

### 4.1 仓库目录地图

#### 4.1.1 概念说明

读一个陌生代码库，最忌讳的就是打开编辑器从第一个文件顺着看。正确姿势是先画一张"职责地图"：每个目录负责什么、谁被谁调用。RL4LMs 的结构对初学者非常友好——它是"一个包（`rl4lms`）加一堆脚本（`scripts/`）"的典型布局：

- `rl4lms/` 是可安装、可 `import` 的核心库，按"算法 / 数据 / 环境 / 组件"分层；
- `scripts/` 是薄薄的入口与配置集合，本身几乎不含逻辑。

理解了这张地图，后面每一讲都是在地图上"点亮"一个格子。

#### 4.1.2 核心流程

一次训练从命令行到产出，在目录层面走过这样一条路径：

```text
你敲下命令
    │
    ▼
scripts/training/train_text_generation.py     ← 入口：解析 CLI、加载 YAML
    │
    ▼
rl4lms/envs/text_generation/logging_utils.py  ← Tracker：建结果目录、写 config.json / log.txt
    │
    ▼
rl4lms/envs/text_generation/training_utils.py ← Trainer 装配：经 registry.py 把字符串 id 解析成类
    │
    ├──► rl4lms/data_pools/                    （数据池：样本从哪来）
    ├──► rl4lms/envs/text_generation/          （环境 / 奖励 / 指标 / 策略 / rollout 包装）
    ├──► rl4lms/algorithms/                     （PPO / A2C / TRPO / NLPO 的更新规则）
    └──► rl4lms/core_components/                （采样器等通用组件）
    │
    ▼
{base_path}/{project_name}/{experiment_name}/  ← 所有产出文件落在 CLI 指定的目录下
```

#### 4.1.3 源码精读

先看根目录与包定义。整个仓库的根目录只有少量文件：`README.md`、`setup.py`、`requirements.txt`、`Dockerfile`、`LICENSE`，再加上两个顶级目录 `rl4lms/` 和 `scripts/`。

[setup.py:L6-L15](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/setup.py#L6-L15) 定义了包名 `rl4lms`、版本 `0.2.2`，并用 `find_packages()` 自动发现所有子包——这意味着**只有 `rl4lms/` 会被安装**，`scripts/` 只是仓库里的普通文件。这正是"薄入口"的证据：入口脚本依赖 `pip install -e .` 把 `rl4lms` 装进环境后才能 `import`。

`rl4lms` 包内部的职责划分（用 `git ls-files` 即可完整列出）：

| 目录 | 职责 | 代表文件 |
|---|---|---|
| `rl4lms/algorithms/` | 四种在线策略算法的**更新规则**（怎么用采样到的数据改模型） | `ppo/ppo.py`、`a2c/a2c.py`、`trpo/trpo.py`、`nlpo/nlpo.py`；共享工具在 `common/algo_utils.py`，NLPO 专用的可掩码组件在 `common/maskable/` |
| `rl4lms/core_components/` | 跨任务复用的小组件 | `sampler.py`（按权重抽样本的优先级采样器）、`sweep.py` |
| `rl4lms/data_pools/` | **数据层**：统一的 `Sample` 抽象和各 NLP 任务的数据加载 | `text_generation_pool.py`（抽象基类）、`custom_text_generation_pools.py`（13 个内置任务池）、`task_utils/`（任务专属评估工具，如 totto） |
| `rl4lms/envs/common/` | 环境的通用接口定义 | `base_env.py`、`observation.py`、`reward.py`、`action_space.py` |
| `rl4lms/envs/text_generation/` | **主战场**：文本生成环境的全部实现 | 见下表 |

`rl4lms/envs/text_generation/` 内部再分一层（这是后续所有讲义的主战场）：

| 文件 | 职责 |
|---|---|
| `env.py` / `observation.py` | gym 式文本生成环境与状态编码 |
| `reward.py` / `metric.py` / `post_processors.py` | 奖励函数与评估指标 |
| `registry.py` | 七大注册表（`DataPoolRegistry` 等，[registry.py:L87-L249](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L87-L249) 依次定义） |
| `policy/`（`base_policy.py`、`causal_policy.py`、`seq2seq_policy.py`）与旧版单文件 `policy.py` | LM actor-critic 策略两族 |
| `alg_wrappers.py` / `kl_controllers.py` / `hf_generation_utils.py` | rollout 主链路、KL 控制器、对 HuggingFace `generate` 的改造 |
| `training_utils.py` / `logging_utils.py` / `warm_start.py` | 训练器、日志、断点续训 |
| `test_datapool.py` / `test_reward.py` / `test_metric.py` | **不依赖下载数据**的合成任务单元测试（初学者最好的实验田） |

最后是 `scripts/` 的三个子目录：

| 目录 | 内容 |
|---|---|
| `scripts/training/` | 唯一入口 `train_text_generation.py` + `task_configs/`（9 个任务目录、50+ 份现成 YAML 配置，从 `common_gen` 到 `synthetic_generate_increasing_numbers`） |
| `scripts/reward-modeling/` | 训练/评估"意图分类器"（用作学习型奖励）的独立脚本 |
| `scripts/crowdworking_templates/` | 众包标注用的 HTML 模板与示例 CSV（likert 量表 + pairwise 对比两种） |

官方文档也印证了这条入口路径：[README.md:L66-L75](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L66-L75) 给出的 Quick Start 命令就是"一个脚本 + 一份 YAML"：

```bash
python scripts/training/train_text_generation.py --config_path scripts/training/task_configs/summarization/t5_ppo.yml
```

#### 4.1.4 代码实践

**实践目标**：不看任何讲义结论，自己用 git 命令验证上面这张地图。

**操作步骤**：

1. 在仓库根目录运行 `git ls-files`，观察输出的文件清单（它只列出被 git 跟踪的文件，天然过滤了缓存和临时文件）；
2. 运行 `git ls-files rl4lms/envs/text_generation/`，数一数这个目录下有多少个 `.py` 文件、哪些是 `test_` 开头的；
3. 运行 `git ls-files scripts/training/task_configs/`，列出全部任务目录名，找到两个 `synthetic_` 开头的目录（它们是零数据依赖的合成任务，下一讲的主角）。

**需要观察的现象**：

- `rl4lms/envs/text_generation/` 同时存在一个文件 `policy.py` 和一个目录 `policy/`——这是 v0.2.0 重构的痕迹（README 的更新日志提到 "Refactored policy classes"）；
- `task_configs/` 下每个任务目录里的 YAML 命名有规律：`{模型}_{算法}.yml`，例如 `gpt2_ppo.yml`、`t5_nlpo_on_supervised.yml`。

**预期结果**：你将得到一份与 4.1.3 表格一致的目录清单；`task_configs` 下应有 9 个任务目录（`common_gen`、`dialog`、`imdb_text_continuation`、`iwslt2017`、`narrative_qa`、`summarization`、`synthetic_generate_dates`、`synthetic_generate_increasing_numbers`、`totto`）。

#### 4.1.5 小练习与答案

**练习 1**：`scripts/` 目录会被 `pip install -e .` 安装进 Python 环境吗？入口脚本又是怎么找到 `rl4lms` 包的？

**参考答案**：不会。`setup.py` 用 `find_packages()` 只发现并安装 `rl4lms/` 包。入口脚本靠第 6-10 行的 `from rl4lms...` 导入语句使用这个包，前提是 `pip install -e .` 已经把包以"可编辑"方式注册进了当前 Python 环境。

**练习 2**：如果你只想看"算法怎么更新模型参数"，应该打开哪个文件？如果想看"每步奖励怎么算"，应该打开哪个？

**参考答案**：算法更新规则在 `rl4lms/algorithms/` 下（如 `ppo/ppo.py` 的 `train()` 方法）；每步奖励的计算在 `rl4lms/envs/text_generation/reward.py`（由环境 `env.py` 的 `step` 调用）。这两层通过 rollout 包装 `alg_wrappers.py` 衔接，第 5 单元会展开。

**练习 3**：为什么 `test_datapool.py`、`test_reward.py`、`test_metric.py` 对初学者特别有价值？

**参考答案**：因为它们基于 `dummy_pool`（程序内合成的假数据）运行，不需要下载任何真实数据集，也没有 GPU 要求，是最小成本的"可运行示例代码"——既当测试用，也当学习样本用。

### 4.2 入口脚本与参数解析

#### 4.2.1 概念说明

[scripts/training/train_text_generation.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py) 全文只有 92 行，是官方 README 中"simple training API"的实现。它体现了"薄入口"的极致：**没有一行训练逻辑**，只做四件事——解析命令行、读 YAML、建 Tracker、把配置分派给 Trainer。

为什么这样设计？因为配置的"组装"比看起来复杂：一份 YAML 要变成 tokenizer、数据池、奖励函数、gym 环境、算法对象……如果把这些写进脚本，Notebook 用户就没法复用。放在库里（`training_utils.py` 的 Trainer 类），命令行和 Python 两条路就共享同一套代码。

#### 4.2.2 核心流程

入口脚本的执行流程（自上而下）：

1. **导入期**（脚本一被 Python 加载就执行）：`import rl4lms` 下的 Tracker 与两个 Trainer——所以装好依赖是运行任何子命令的前提；
2. **解析期**：`ArgumentParser` 定义 6 个 CLI 参数并解析终端输入；
3. **执行期**（`main()` 内）：
   - `open(config_path)` + `yaml.safe_load` 把 YAML 文件读成嵌套 dict；
   - 用 CLI 参数实例化 `Tracker`（创建结果目录、写 config.json、初始化日志）；
   - 看 `config["alg"]["id"]` 里有没有 `supervised` 这个子串，决定构造哪个 Trainer；
   - 把 YAML 各配置块作为关键字参数传给 Trainer，最后调用 `trainer.train_and_eval()` 开始训练。

伪代码总结：

```text
args = parse_cli()
config = yaml.safe_load(open(args.config_path))
tracker = Tracker(base_path, config, project_name, experiment_name, entity_name, log_to_wandb)
trainer = SupervisedTrainer(...)   if "supervised" in config.alg.id
         OnPolicyTrainer(...)       otherwise
trainer.train_and_eval()
```

#### 4.2.3 源码精读

**第一段：导入与 main 签名。** 脚本顶部一共只导入 4 样东西：argparse、yaml、`Tracker`、两个 Trainer（[train_text_generation.py:L1-L10](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py#L1-L10)）：

```python
import os
from argparse import ArgumentParser
import yaml
from rl4lms.envs.text_generation.logging_utils import Tracker
from rl4lms.envs.text_generation.training_utils import (
    OnPolicyTrainer,
    SupervisedTrainer,
)
```

`main()` 接收 6 个参数（[train_text_generation.py:L13-L20](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py#L13-L20)），与 CLI 参数一一对应。

**第二段：加载 YAML 并构建 Tracker。** YAML 在这里被读成普通的 Python dict（[train_text_generation.py:L22-L34](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py#L22-L34)）：

```python
with open(config_path, "r") as fp:
    config = yaml.safe_load(fp)

tracker = Tracker(
    base_path_to_store_results,
    config,
    project_name,
    experiment_name,
    entity_name,
    log_to_wandb,
)
```

注意一个容易被忽略的细节：**`project_name` 和 `experiment_name` 不只是 wandb 的名字**。Tracker 的构造函数（[logging_utils.py:L15-L24](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L15-L24)）接收它们后，`_init` 会立刻在本地创建目录（[logging_utils.py:L34-L45](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L34-L45)）：

```python
self._run_path = os.path.join(
    self._base_path_to_store_results,
    self._project_name,
    self._experiment_name)
os.makedirs(self._run_path, exist_ok=True)
# 并把整份 config 原样存成 config.json，方便实验追溯
```

所以一次实验的本地产出路径是 `{base_path}/{project_name}/{experiment_name}/`，`config.json` 和 `log.txt` 就写在这里；wandb 只在 `--log_to_wandb` 打开时才初始化（[logging_utils.py:L58-L65](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L58-L65)）。**即使完全不用 wandb，这两个参数也决定你的结果存哪**。

**第三段：CLI 参数定义。** 完整的 argparse 块在 [train_text_generation.py:L58-L82](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py#L58-L82)，汇总成下表：

| CLI 参数 | help 文案（源码原文） | 默认值 | 实际去向 |
|---|---|---|---|
| `--config_path` | path to the config file | **无**（事实上的必填项） | `yaml.safe_load` 的输入 |
| `--project_name` | WANDB project name | `rl4lm_exps` | Tracker → 结果目录的第 2 层 + wandb project |
| `--experiment_name` | WANDB experiment name | `rl4lm_experiment` | Tracker → 结果目录的第 3 层 + wandb run 名 |
| `--entity_name` | WANDB entity name | `None` | Tracker → wandb entity（不用 wandb 时无效） |
| `--base_path_to_store_results` | Base path to store experiment results | 当前工作目录 `os.getcwd()` | Tracker → 结果目录的根 |
| `--log_to_wandb` | Whether to use wandb logging | `False`（`store_true` 开关） | Tracker → 是否启用 wandb |

两个值得注意的细节：

- `--config_path` 没有标 `required=True`，但省略它时 `config_path` 为 `None`，`open(config_path)` 会立刻报错——所以它是**事实上的必填参数**；
- `--log_to_wandb` 用 `action="store_true"`，即"写了这个 flag 就是 True，不写就是 False"，这是布尔开关的标准写法。

最后，[train_text_generation.py:L84-L91](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py#L84-L91) 把解析结果按 main 的形参顺序传入并启动一切：

```python
main(
    args.config_path,
    args.project_name,
    args.experiment_name,
    args.base_path_to_store_results,
    args.entity_name,
    args.log_to_wandb,
)
```

#### 4.2.4 代码实践

**实践目标**：运行入口脚本的 `--help`，把 6 个 CLI 参数与上表逐一核对。

**操作步骤**：

1. 确认依赖已装好（上一讲的 `pip install -e .`）；
2. 在仓库根目录运行：

   ```bash
   python scripts/training/train_text_generation.py --help
   ```

3. 把终端输出的 usage 与参数列表抄录下来，与 4.2.3 的表格逐行核对。

**需要观察的现象**：

- 脚本会先执行顶部的 `import rl4lms...`，所以**在打印帮助信息之前就要能成功导入 torch / transformers / stable_baselines3 等全部依赖**——如果这一步报 ImportError，说明安装没完成，请先回到 u1-l1 的安装实践；
- 帮助信息的第一行应为 `usage: train_text_generation.py [-h] [--config_path CONFIG_PATH] ...`，描述为 `Fine-tune LM to generate controlled text`（定义在 [train_text_generation.py:L59](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py#L59)）。

**预期结果**：6 个参数的名称、help 文案与默认值和 4.2.3 表格完全一致。argparse 的具体排版格式（如中括号折行方式）因版本略有差异，**待本地验证**。

#### 4.2.5 小练习与答案

**练习 1**：同事告诉你"我跑完训练但找不到结果文件"。他用的命令是默认参数。他的结果最可能存在哪里？

**参考答案**：在**他敲命令时所在的目录**下的 `rl4lm_exps/rl4lm_experiment/` 里——因为 `--base_path_to_store_results` 默认 `os.getcwd()`，`--project_name` 默认 `rl4lm_exps`，`--experiment_name` 默认 `rl4lm_experiment`，三者拼接即为结果目录。

**练习 2**：如果不小心漏掉 `--config_path` 会发生什么？

**参考答案**：argparse 不会拦截（该参数未设 `required=True`），`args.config_path` 为 `None`；进入 `main()` 后执行 `open(config_path, "r")` 会因收到 `None` 抛出 TypeError。具体报错文本**待本地验证**，但"必然失败"这个结论是源码保证的。

**练习 3**：`--entity_name` 在什么情况下完全不起作用？

**参考答案**：不开 `--log_to_wandb` 时。它只被传给 Tracker 的 `entity_name`，而该值仅在 `wandb.init(entity=...)`（[logging_utils.py:L58-L65](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L58-L65)）中使用，这段代码被 `if self._wandb_log:` 包住。

### 4.3 配置到 Trainer 的分派逻辑

#### 4.3.1 概念说明

入口脚本最核心的 19 行是分派（dispatch）逻辑：**根据 `config["alg"]["id"]` 这个字符串里是否包含 `supervised` 子串，决定走哪条训练路径**。

- **不含 `supervised`**（如 `ppo`、`nlpo`、`a2c`、`trpo`）→ `OnPolicyTrainer`：强化学习路径，需要奖励函数和 gym 环境；
- **含 `supervised`** → `SupervisedTrainer`：监督微调路径，包装 HuggingFace 的 `Trainer`，不需要奖励函数和环境。

这个设计解决的问题是：同一份配置 schema 要同时服务两种截然不同的训练范式。监督训练没有"奖励"和"环境"的概念，所以它的构造函数只收 4 个配置块，而 RL 训练收 6 个。

#### 4.3.2 核心流程

分派与装配的完整流程：

```text
config = yaml.safe_load(YAML 文件)
        │
        ├─ 检查 config["alg"]["id"] 是否包含子串 "supervised"
        │
        ├─ 是 ──► SupervisedTrainer(
        │            tokenizer_config   = config["tokenizer"]
        │            datapool_config    = config["datapool"]
        │            alg_config         = config["alg"]
        │            train_eval_config  = config["train_evaluation"]
        │            tracker            = tracker)          # 4 个配置块
        │
        └─ 否 ──► OnPolicyTrainer(
                     tokenizer_config       = config["tokenizer"]
                     datapool_config        = config["datapool"]
                     reward_config          = config["reward_fn"]
                     env_config             = config["env"]
                     on_policy_alg_config   = config["alg"]
                     train_eval_config      = config["train_evaluation"]
                     tracker                = tracker)      # 6 个配置块
        │
        ▼
trainer.train_and_eval()
```

#### 4.3.3 源码精读

**分派代码原文**（[train_text_generation.py:L36-L55](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py#L36-L55)）：

```python
if "supervised" in config["alg"]["id"]:
    trainer = SupervisedTrainer(
        tokenizer_config=config["tokenizer"],
        datapool_config=config["datapool"],
        alg_config=config["alg"],
        train_eval_config=config["train_evaluation"],
        tracker=tracker,
    )
else:
    trainer = OnPolicyTrainer(
        tokenizer_config=config["tokenizer"],
        datapool_config=config["datapool"],
        reward_config=config["reward_fn"],
        env_config=config["env"],
        on_policy_alg_config=config["alg"],
        train_eval_config=config["train_evaluation"],
        tracker=tracker,
    )
trainer.train_and_eval()
```

逐行对照两个 Trainer 的构造函数签名，可以验证关键字参数的对应关系：

- `OnPolicyTrainer.__init__`（[training_utils.py:L131-L140](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L131-L140)）声明了 `tokenizer_config / datapool_config / reward_config / env_config / on_policy_alg_config / train_eval_config / tracker`，外加一个入口脚本**没有传**的可选参数 `experiment_name`（默认空串）；
- `SupervisedTrainer.__init__`（[training_utils.py:L230-L242](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L230-L242)）只声明 `tokenizer_config / datapool_config / train_eval_config / alg_config / tracker`——**没有 `reward_config` 和 `env_config`**。

配置块在 Trainer 内部的去向（以 OnPolicyTrainer 为例）：构造函数只是把 6 个 dict 存成成员变量，真正的装配发生在 `_setup()`（[training_utils.py:L151-L178](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L151-L178)）：每个 dict 被喂给一个对应的 `build_*` 工厂函数——`build_tokenizer`、`build_reward_fn`、`build_metrics`、`build_datapool`、`build_env`、`build_alg`（这些工厂定义在 [training_utils.py:L34-L98](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L34-L98)），它们内部再通过注册表把 `id: ppo` 这样的字符串解析成真正的类。`_setup` 还计算了一个重要数值（[training_utils.py:L174](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L174)）：

```python
self._n_steps_per_iter = self._env.num_envs * self._alg.n_steps
```

即"一次迭代 = n_envs 个并行环境各走 n_steps 步"。

随后 `train_and_eval()`（[training_utils.py:L194-L222](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L194-L222)）驱动整个训练-评估循环：先在原始模型上做一次 val/test 评估，然后循环 `n_iters` 次，每次调用 `self._alg.learn(self._n_steps_per_iter)`，按 `save_every` 存档、按 `eval_every` 在 val 上评估，最后做一次完整评估并保存语言模型。这个循环的内部细节留给 u6-l1，本讲只需要知道"`trainer.train_and_eval()` 就是训练的起点"。

再看一个佐证分派设计的事实——两种 YAML 的顶层键数量确实不同：

- RL 配置 [gpt2_ppo.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml) 有**六个**顶层键：`tokenizer`（[L1](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L1)）、`reward_fn`（[L7](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L7)）、`datapool`（[L12](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L12)）、`env`（[L18](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L18)）、`alg`（[L25](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L25)）、`train_evaluation`（[L46](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L46)）；
- 监督配置 [t5_supervised.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_supervised.yml) 只有**四个**：`tokenizer`（[L1](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_supervised.yml#L1)）、`datapool`（[L7](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_supervised.yml#L7)）、`alg`（[L12](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_supervised.yml#L12)，其中 `id: supervised` 在 [L13](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_supervised.yml#L13)）、`train_evaluation`（[L32](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_supervised.yml#L32)）——根本没有 `reward_fn` 和 `env`。

#### 4.3.4 代码实践

**实践目标**：不看 4.3.3 的结论，只读源码，独立完成"YAML 顶层键 → Trainer 构造参数"映射表。

**操作步骤**：

1. 打开 [gpt2_ppo.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml)，数出并写下全部顶层键（提示：顶格不缩进的就是顶层键）；
2. 打开 [t5_supervised.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_supervised.yml)，同样数出顶层键，比较与上一步的差异；
3. 精读 [train_text_generation.py:L36-L55](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py#L36-L55) 的两个 `Trainer(...)` 调用；
4. 打开 [training_utils.py:L131-L140](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L131-L140) 与 [training_utils.py:L230-L242](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L230-L242)，核对两个 `__init__` 的形参名；
5. 填写下面这张表（先自己填，再对答案）：

| YAML 顶层键 | OnPolicyTrainer 形参 | SupervisedTrainer 形参 |
|---|---|---|
| `tokenizer` | ？ | ？ |
| `datapool` | ？ | ？ |
| `reward_fn` | ？ | ？ |
| `env` | ？ | ？ |
| `alg` | ？ | ？ |
| `train_evaluation` | ？ | ？ |

**需要观察的现象**：两个 YAML 顶层键数量的差异（6 vs 4）；`OnPolicyTrainer` 的形参 `experiment_name` 没有出现在入口脚本的调用里。

**预期结果**：与下一小节练习 1 的参考答案一致。此实践为纯源码阅读，不需要运行训练，无"待本地验证"项。

#### 4.3.5 小练习与答案

**练习 1**：给出上面映射表的完整答案。

**参考答案**：

| YAML 顶层键 | OnPolicyTrainer 形参（[L131-L140](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L131-L140)） | SupervisedTrainer 形参（[L230-L242](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L230-L242)） |
|---|---|---|
| `tokenizer` | `tokenizer_config` | `tokenizer_config` |
| `datapool` | `datapool_config` | `datapool_config` |
| `reward_fn` | `reward_config` | **不接收**（监督路径无奖励） |
| `env` | `env_config` | **不接收**（监督路径无 gym 环境） |
| `alg` | `on_policy_alg_config` | `alg_config` |
| `train_evaluation` | `train_eval_config` | `train_eval_config` |
| （CLI 构造，非 YAML） | `tracker` | `tracker` |

补充：`OnPolicyTrainer` 还有一个 `experiment_name` 形参（默认空串），入口脚本没有传它。

**练习 2**：如果故意把 `gpt2_ppo.yml` 的 `alg.id` 从 `ppo` 改成 `supervised_ppo`，会发生什么？

**参考答案**：会走进 `SupervisedTrainer` 分支——因为分派条件是**子串匹配**（`"supervised" in config["alg"]["id"]`，[train_text_generation.py:L37](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py#L37)），`"supervised_ppo"` 含该子串。但随后 `SupervisedTrainer._setup` 会访问 `self._alg_config["model_type"]`（[training_utils.py:L264-L266](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L264-L266)），而 PPO 风格的 YAML 在 `alg` 下没有 `model_type` 键，于是抛 KeyError。这个练习说明：分派只看字符串，**配置键与 Trainer 的匹配最终靠的是 `_setup` 里实际访问了哪些键**。

**练习 3**：入口脚本把 `tracker` 传给了 Trainer，但 YAML 里并没有 `tracker` 这个键。为什么 Tracker 的信息（比如 wandb 开关）不能写进 YAML，而要从命令行传？

**参考答案**：Tracker 描述的是"这次实验往哪里记录、记不记 wandb"这类**运行环境信息**，与"训练什么、怎么训练"的实验内容正交。同一个 YAML（实验内容）应当可以在不同机器、不同输出目录、开/不开 wandb 的情况下复用，所以作者把它设计为 CLI 参数在装配 YAML 之前构造，再作为普通对象注入 Trainer。

## 5. 综合实践

**任务：给入口脚本做一次"全身检查"，产出三张速查卡。**

1. **CLI 速查卡**：运行 `python scripts/training/train_text_generation.py --help`，抄录输出，整理成"参数 / 含义 / 默认值 / 去向"四列表（可直接以 4.2.3 的表格为底稿校对）；
2. **映射速查卡**：完成 4.3.4 的映射表，并在每个 Trainer 形参后面追加一列"内部由哪个 build_* 函数消费"（OnPolicy 路径参考 [training_utils.py:L151-L178](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L151-L178)，监督路径参考 [training_utils.py:L259-L306](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L259-L306)）；
3. **路径速查卡**：假设你在目录 `/home/me/exp1` 下运行

   ```bash
   python scripts/training/train_text_generation.py \
       --config_path scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml \
       --project_name demo --experiment_name run1
   ```

   先**笔算**出 config.json 与 log.txt 的绝对路径，再核对 [logging_utils.py:L34-L56](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L34-L56)。

预期答案：两份文件都应在 `/home/me/exp1/demo/run1/` 下。本实践只读代码与笔算，不启动训练；若想真跑一次训练验证产物，那是下一讲（u1-l3）的实践任务。

## 6. 本讲小结

- 仓库是"薄入口 + 厚库"结构：`scripts/training/train_text_generation.py` 是唯一训练入口，全部逻辑在可安装的 `rl4lms` 包里；
- `rl4lms` 包按职责分四层：`algorithms/`（更新规则）、`data_pools/`（数据）、`envs/text_generation/`（环境/奖励/策略/训练器，主战场）、`core_components/`（通用组件）；
- 入口脚本只做四件事：解析 6 个 CLI 参数 → `yaml.safe_load` 读配置 → 构建 `Tracker`（结果目录为 `{base_path}/{project_name}/{experiment_name}/`，**与是否用 wandb 无关**）→ 按条件分派 Trainer；
- 分派规则是一行子串匹配：`alg.id` 含 `supervised` 走 `SupervisedTrainer`（4 个配置块），否则走 `OnPolicyTrainer`（6 个配置块，多了 `reward_fn` 和 `env`）；
- YAML 顶层键与 Trainer 形参的对应关系是理解后续所有配置的基础：`tokenizer→tokenizer_config`、`datapool→datapool_config`、`reward_fn→reward_config`、`env→env_config`、`alg→on_policy_alg_config/alg_config`、`train_evaluation→train_eval_config`；
- 真正把 dict 变成运行时对象的是 Trainer 内部的 `build_*` 工厂函数与注册表，这为第 2、6 单元的深入阅读埋下伏笔。

## 7. 下一步学习建议

下一讲 **u1-l3「跑通第一次训练：YAML 配置与合成任务」**将把本讲的地图"动"起来：逐块精读 YAML 六个配置块的内部字段，并运行合成任务 `synthetic_generate_increasing_numbers/gpt2_ppo.yml` 完成你的首次 RL 训练。

在继续之前，推荐做一件 5 分钟的小事：打开 [rl4lms/envs/text_generation/registry.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py) 浏览七个 Registry 类的名字和 `get/add` 方法签名（不需要读懂实现），这样下一讲看到 YAML 里的 `id: dummy_pool`、`id: ppo` 时，你已经知道它们在代码里的"翻译处"在哪里。
