# 装配一切：OnPolicyTrainer 精读

## 1. 本讲目标

学完本讲，你应该能够：

1. **复述装配顺序**：从 YAML 的六个配置块，到 tokenizer、奖励函数、指标、三个数据池、向量化环境、最终 `alg` 实例，每一步由哪个 `build_*` 工厂完成、为什么是这个顺序。
2. **计算步数**：给任意一份 YAML，算出一次迭代消耗多少个环境步（`n_envs × n_steps`）、整个训练消耗多少步、每迭代做多少次 minibatch 更新。
3. **定位三类评估与两类存档**：在 `train_and_eval` 的源码中指出训练前评估、周期评估、最终评估的确切位置，以及周期存档（checkpoint）与最终模型保存的区别。

一句话概括本讲：**OnPolicyTrainer 自己不含任何训练数学，它是「总装配车间 + 编排循环」——装配交给六个 `build_*` 工厂，训练交给 `alg.learn`，评估交给 `evaluate_on_samples`，落盘交给 Tracker。**

## 2. 前置知识

本讲承接三处已建立认知，不再重复展开，只引用结论：

- **u1-l2（入口与分派）**：`train_text_generation.py` 是唯一入口，它解析 CLI 参数、用 `yaml.safe_load` 读配置、构建 Tracker，然后按 `config["alg"]["id"]` 是否含 `"supervised"` 子串分派到 `SupervisedTrainer` 或 `OnPolicyTrainer`。本讲精读后者。
- **u1-l3（配置块）**：YAML 顶层六个键 `tokenizer` / `reward_fn` / `datapool` / `env` / `alg` / `train_evaluation` 与 `OnPolicyTrainer.__init__` 的形参按名对应；可插拔组件一律走「id 查注册表、args 实例化」。
- **u5-l1（rollout 主链路）**：`alg.learn` 的内部是 `collect_rollouts → generate_batch → _add_to_buffer` 的双拍流水线，转移最终进入 1 维扁平的 `MaskableDictRolloutBuffer`。本讲只关心它的**调用时机与步数账本**，不再深入内部。

还需要两个通俗概念：

- **工厂函数（factory function）**：输入配置 dict、输出运行时对象的普通函数。它把「字符串 id → Python 类 → 实例」的翻译工作集中到一处，配置文件因此可以只写 id 和参数。
- **迭代（iteration） vs epoch vs 环境步（env step）**：在本框架里，一次 `alg.learn()` 调用称为一次「迭代」；PPO 内部对同一批数据重复训练的遍数叫 `n_epochs`（这是深度学习意义上的 epoch）；而「环境步」指 `env.step()` 被调用的次数——`n_envs` 个环境并行时，一轮 rollout 每个「循环拍」产生 `n_envs` 个环境步。这三个量纲经常被混淆，第 4.4 节专门算账。

## 3. 本讲源码地图

| 文件 | 作用 | 本讲使用方式 |
| --- | --- | --- |
| [rl4lms/envs/text_generation/training_utils.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py) | 六个 `build_*` 工厂 + `OnPolicyTrainer`/`SupervisedTrainer` | **主战场**，逐行精读 |
| [scripts/training/train_text_generation.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py) | 唯一入口：YAML 加载、Tracker、Trainer 分派 | 回顾分派条件，确认 Trainer 的六个实参来源 |
| [scripts/training/task_configs/summarization/t5_ppo.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_ppo.yml) | 摘要任务配置 | 逐块对应到工厂函数的输入 |
| [rl4lms/envs/text_generation/warm_start.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py) | checkpoint 读写 mixin | 只看 `load_trainer_state`/`save_trainer_state` 的调用时机 |
| [rl4lms/envs/text_generation/registry.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py) | 七大注册表 | 看 `build_alg` 一次查询的三个注册表 |
| [rl4lms/envs/text_generation/alg_wrappers.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py) | `wrap_onpolicy_alg` 类工厂 | 看 `build_alg` 产出的对象内部装了什么 |
| [rl4lms/envs/text_generation/evaluation_utils.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/evaluation_utils.py) | `evaluate_on_samples` 评估管线 | 只看签名与参数映射，细节在 u3-l3 |
| [rl4lms/envs/text_generation/logging_utils.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py) | Tracker 落盘 | 看产物清单与 `checkpoint_base_path` |

## 4. 核心概念与源码讲解

### 4.1 总装配车间：OnPolicyTrainer 的构造与 _setup

#### 4.1.1 概念说明

`OnPolicyTrainer` 是 RL 微调路径的「总装配车间 + 主循环」。它继承 `TrainerWarmStartMixin`（为了复用 checkpoint 读写方法），自己不实现任何训练数学。它的构造函数只做两件事：把六个配置 dict 存成属性，然后调用 `_setup()` 完成全部装配。

`_setup` 的装配顺序不是随意的——后面每一步都依赖前面的产物：

| 步骤 | 产物 | 被谁依赖 |
| --- | --- | --- |
| 1. `load_trainer_state` | `_policy_state_dict` / `_alg_state_dict` / `_trainer_state`（可能为 None） | 第 7 步 `build_alg`（决定是否恢复旧权重与 KL 状态） |
| 2. `build_tokenizer` | tokenizer | 第 6 步 `build_env`、评估 |
| 3. `build_reward_fn` | 奖励函数实例 | 第 6 步 `build_env` |
| 4. `build_metrics` | 指标实例列表 | 仅评估 |
| 5. `build_datapool` | train/val/test 三组样本 | 第 6 步 `build_env`（只要 train）、评估 |
| 6. `build_env` | `n_envs` 进程的向量化环境 | 第 7 步 `build_alg` |
| 7. `build_alg` | 包装后的算法实例 | 主循环 |

注意第 1 步必须最先：**checkpoint 恢复与否决定了第 7 步 `build_alg` 收到的初始状态**，这是 u6-l3 断点续训的入口。

#### 4.1.2 核心流程

```
OnPolicyTrainer(六个配置块, tracker)
 └─ __init__: 只存配置 dict → 调 _setup()
     └─ _setup():
         ① load_trainer_state(tracker)     # 在 tracker 的 checkpoints/ 下找最近 checkpoint
         ② build_tokenizer(...)            # ← tokenizer 块
         ③ build_reward_fn(...)            # ← reward_fn 块
         ④ build_metrics(...)              # ← train_evaluation.metrics
         ⑤ build_datapool(...)             # ← datapool 块（三个 split 各装配一次）
         ⑥ build_env(...)                  # ← env 块（+②③⑤的产物）
         ⑦ build_alg(...)                  # ← alg 块（+⑥ 的 env、① 的状态、tracker）
         ⑧ 抽取训练参数：max_prompt_length、n_iters、
            n_steps_per_iter = env.num_envs × alg.n_steps 等
```

#### 4.1.3 源码精读

**入口分派**——不含 `"supervised"` 的 alg id 走本讲路径：

[scripts/training/train_text_generation.py:37-54](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py#L37-L54) 判断 `"supervised" in config["alg"]["id"]`，否则把 YAML 六个顶层块按名传给 `OnPolicyTrainer`；第 55 行调用 `trainer.train_and_eval()`。Tracker 在此之前已由 [scripts/training/train_text_generation.py:27-34](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py#L27-L34) 构建。

**类定义与构造函数**：

[rl4lms/envs/text_generation/training_utils.py:126-149](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L126-L149) 定义 `class OnPolicyTrainer(TrainerWarmStartMixin)`，`__init__` 收 8 个形参（六个配置块 + `tracker` + `experiment_name`），全部只做 `self._xxx = xxx` 赋值，最后第 149 行调用 `self._setup()`。注意：配置到运行时对象的一切翻译都推迟到 `_setup`，构造函数本身零逻辑。

**`_setup` 的七步装配**：

[rl4lms/envs/text_generation/training_utils.py:151-178](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L151-L178) 依序完成上文流程图的八步。其中第 152-153 行先调 `self.load_trainer_state(self._tracker)`（定义在 [rl4lms/envs/text_generation/warm_start.py:113-141](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py#L113-L141)），它去 `tracker.checkpoint_base_path`（即结果目录下 `checkpoints/`，见 [rl4lms/envs/text_generation/logging_utils.py:154-156](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L154-L156)）找编号最大的 `checkpoint_N`，有则读出策略状态、算法状态（KL 控制器）与 `current_iter`，无则三样全置空/零。

第 164-167 行把 `build_alg` 的收尾两参接上 warm start 的产物：

```python
self._alg = build_alg(self._on_policy_alg_config,
                      self._env, self._tracker,
                      self._policy_state_dict,   # ← 来自 load_trainer_state
                      self._alg_state_dict)      # ← 来自 load_trainer_state
```

第 170-174 行抽取训练参数——注意第 174 行：

```python
self._n_steps_per_iter = self._env.num_envs * self._alg.n_steps
```

这一行是本讲步数语义的源头（第 4.4 节展开）。第 177-178 行取 `train_evaluation.generation_kwargs`（可缺省为 `None`，届时评估用策略自带的生成参数）。

**两个「存而不用」的死赋值**（源码阅读彩蛋，也是练习素材）：

- [rl4lms/envs/text_generation/training_utils.py:170](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L170) 的 `_max_episode_length` 提取后再未被 `OnPolicyTrainer` 使用——`max_episode_length` 的真正消费者是环境（u2-l2）。
- 第 148 行的 `_experiment_name` 同样只存不用；实验名真正起作用的位置在 Tracker 拼结果目录时（[rl4lms/envs/text_generation/logging_utils.py:36-39](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L36-L39)），且入口脚本根本没传这个形参。

#### 4.1.4 代码实践

**实践目标**：不动手跑任何重代码，仅靠阅读 `_setup` 完成「依赖关系表」，验证你理解装配顺序及其原因。

**操作步骤**：

1. 打开 [rl4lms/envs/text_generation/training_utils.py:151-178](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L151-L178)。
2. 为七步装配各找到「产出哪一行、被谁消费」的行号证据。例如：`build_tokenizer` 产出在第 156 行，消费在第 162 行（作为 `build_env` 的第三个实参）。
3. 画一张 7 节点的依赖图（箭头 = 「产出 → 消费」）。

**需要观察的现象**：`build_metrics`（第 158-159 行）与 `build_datapool`（第 160-161 行）之间没有箭头——指标不依赖样本格式，二者装配顺序可以互换；而 `load_trainer_state` 指向 `build_alg` 有一条长箭头，穿过整个函数。

**预期结果**：得到的依赖图是一个「漏斗」——前五步几乎互相独立，第六步 `build_env` 汇聚 ②③⑤ 的产物，第七步 `build_alg` 汇聚 ①⑥ 与 tracker，是唯一同时依赖配置块、运行时对象与历史状态的步骤。

#### 4.1.5 小练习与答案

**练习 1**：为什么 `load_trainer_state` 必须放在 `_setup` 的最前面，而不是 `build_alg` 内部自行查找 checkpoint？

<details><summary>参考答案</summary>

`build_alg` 的接口只接收「已经读出来的状态 dict」（第 164-167 行传入 `self._policy_state_dict`、`self._alg_state_dict`）。把「找不找 checkpoint、读不读得动」这个与算法无关的 I/O 决策留给 Trainer 的 mixin，`build_alg` 就保持纯函数式的装配语义。顺序颠倒（先 `build_alg` 再 `load_trainer_state`）会把 `None` 传给 `build_alg`，warm start 静默失效。
</details>

**练习 2**：如果绕过入口脚本、直接写 `OnPolicyTrainer(..., tracker=None)`，会发生什么？

<details><summary>参考答案</summary>

构造会在 `_setup` 第一步崩溃。追踪链：`load_trainer_state(None)` → `_get_recent_ckpt_path(None)`（[rl4lms/envs/text_generation/warm_start.py:94-99](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py#L94-L99)）先对 `None` 取 `.checkpoint_base_path` 属性触发 `AttributeError`，被裸 `except:` 捕获后转而执行 `os.makedirs(None...)`，再次抛出未被捕获的 `AttributeError`。所以 `tracker` 是事实必填参数——形参默认值 `None` 只是签名装饰。
</details>

**练习 3**：`OnPolicyTrainer.__init__` 的 `experiment_name` 形参最终影响什么？

<details><summary>参考答案</summary>

不影响任何东西。它只被赋值到 `self._experiment_name`（第 148 行）后不再被引用；入口脚本也没有传它。实验名的真正落点是 Tracker 构造时的目录拼接（`{base_path}/{project_name}/{experiment_name}`），而那是 CLI 参数 `--experiment_name` 的职责。这是「形参存在 ≠ 形参有用」的一个典型样本。
</details>

### 4.2 五个基础工厂：把配置 dict 变成运行时对象

#### 4.2.1 概念说明

六个 `build_*` 工厂中，五个是「简单工厂」：查一次注册表（或不查）、实例化、做一点小加工。它们解决的问题是：**YAML 只能表达字符串和数字，而运行时需要活的对象**（tokenizer、奖励函数、指标、样本、环境）。每个工厂都很短，但藏着几条对排错极有用的暗规则：

- `build_tokenizer`：不是所有 tokenizer 都有 pad token（GPT-2 没有），而左 padding 必须要有合法 pad id（u2-l3），所以有「借 EOS 当 PAD」的补丁。
- `build_datapool`：三个 split 各自独立装配，train 保留采样权重，val/test 丢弃。
- `build_env`：`env` 块的 `args` 会与内置三件套（奖励函数/tokenizer/样本）**字典合并**，`args` 一方会覆盖内置键——这是一个隐式契约。

#### 4.2.2 核心流程

```
build_tokenizer(tokenizer块)
   └─ AutoTokenizer.from_pretrained(model_name)
   └─ pad 缺失且 pad_token_as_eos_token=True → pad_token = eos_token
   └─ padding_side / truncation_side 默认都为 left

build_reward_fn(reward_fn块)
   └─ RewardFunctionRegistry.get(id, args) → 实例

build_metrics(train_evaluation.metrics)
   └─ 逐个 MetricRegistry.get(id, args) → List[BaseMetric]（缺省为空列表）

build_datapool(datapool块)
   └─ 对 train/val/test 各调一次 DataPoolRegistry.get(id, args∪{split})
   └─ train: [(sample, weight), ...]   val/test: [sample, ...]

build_env(env块, reward_fn, tokenizer, train样本)
   └─ env_kwargs = {reward_function, tokenizer, samples} ∪ env.args
   └─ make_vec_env(TextGenEnv, n_envs, SubprocVecEnv, env_kwargs)
        → n_envs 个子进程，各自实例化一个 TextGenEnv
```

#### 4.2.3 源码精读

**build_tokenizer**：

[rl4lms/envs/text_generation/training_utils.py:34-43](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L34-L43) 用 `AutoTokenizer.from_pretrained` 加载；若 `pad_token is None` 且 `pad_token_as_eos_token`（默认 True）则借 EOS 充当 PAD——合成任务 `gpt2_ppo.yml` 里该开关为 True，摘要任务 `t5_ppo.yml` 里为 False（T5 自带 pad id，见 [scripts/training/task_configs/summarization/t5_ppo.yml:1-5](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_ppo.yml#L1-L5)）。`padding_side`/`truncation_side` 默认均为 left，与 Observation 的左 padding 布局（u2-l3）呼应。

**build_reward_fn 与 build_metrics**：

[rl4lms/envs/text_generation/training_utils.py:46-55](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L46-L55) 两个工厂都是「`Registry.get(id, args)` 一行流」。区别在于指标配置是列表（一个任务可挂多个指标），且 `_setup` 调用时用 `train_eval_config.get("metrics", [])` 允许缺省——**奖励必填、指标可空**，再次印证「奖励驱动训练、指标只监控」的分工（u3-l3）。

**build_datapool**：

[rl4lms/envs/text_generation/training_utils.py:58-76](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L58-L76) 的内部函数 `_get_datapool_by_split` 每次把 `split` 注入 kwargs 再查 `DataPoolRegistry`——这就是 u2-l1 说过的「三个 split 各调用一次 `prepare`」。返回的 dict 中，train split 保留 `(sample, weight)` 元组（第 71-72 行），val/test 只要样本（第 73-74 行）。**权重只有训练侧的 PrioritySampler 消费**（u2-l2），评估侧按批顺序全量遍历、权重无用。

**build_env**：

[rl4lms/envs/text_generation/training_utils.py:79-95](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L79-L95) 先把内置三件套放进 `env_kwargs`（第 84-88 行），再与 `env_config.get("args", {})` **字典合并**（第 89 行，`{**env_kwargs, **args}`——args 一方覆盖同名键），最后 `make_vec_env(TextGenEnv, n_envs, vec_env_cls=SubprocVecEnv, env_kwargs)`（第 90-94 行）。注意 `n_envs` 是 `env` 块的**顶层键**（与 `args` 平级），不进 `args`。合并后的 kwargs 就是 `TextGenEnv.__init__` 的形参表——对照 [rl4lms/envs/text_generation/env.py:16-27](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L16-L27)，`t5_ppo.yml` 的 `env.args`（[scripts/training/task_configs/summarization/t5_ppo.yml:18-25](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_ppo.yml#L18-L25)）里每个键都应能在形参表找到位置。`SubprocVecEnv` 表示每个环境跑在独立子进程里——这是 u7-l4 并行话题的伏笔。

#### 4.2.4 代码实践

**实践目标**：不加载任何模型，「干跑」`build_env` 的参数拼装，验证你清楚 YAML `env` 块的每个键最终落到 `TextGenEnv` 构造函数的哪个形参上。

**操作步骤**：新建 `inspect_env_kwargs.py`（**示例代码**，只需 PyYAML，CPU 秒级完成）：

```python
# inspect_env_kwargs.py（示例代码：干跑 build_env 的参数拼装）
import yaml

CONFIG = "scripts/training/task_configs/summarization/t5_ppo.yml"
with open(CONFIG) as fp:
    config = yaml.safe_load(fp)

env_config = config["env"]
env_kwargs = {
    "reward_function": "<RewardFunctionRegistry 实例>",
    "tokenizer": "<AutoTokenizer 实例>",
    "samples": "<train split 样本列表>",
}
env_kwargs = {**env_kwargs, **env_config.get("args", {})}  # 与 training_utils.py L89 同款合并

print("n_envs =", env_config.get("n_envs", 1))
for k, v in env_kwargs.items():
    print(f"  {k} = {v!r}")
```

在仓库根目录运行 `python inspect_env_kwargs.py`。

**需要观察的现象**：打印出的 `env_kwargs` 键集合。

**预期结果**：

```text
n_envs = 10
  reward_function = '<RewardFunctionRegistry 实例>'
  tokenizer = '<AutoTokenizer 实例>'
  samples = '<train split 样本列表>'
  max_prompt_length = 512
  max_episode_length = 100
  terminate_on_eos = True
  prompt_truncation_side = 'right'
  context_start_token = 0
```

随后对照 [rl4lms/envs/text_generation/env.py:16-27](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L16-L27) 的 `TextGenEnv.__init__` 形参表，确认八个键一一对应。再自问：`datapool.args` 里的 `prompt_prefix`（[scripts/training/task_configs/summarization/t5_ppo.yml:12-15](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_ppo.yml#L12-L15)）会出现在这里吗？——不会，它属于 datapool 块，由 `CNNDailyMail.prepare` 消费（u2-l1）。

#### 4.2.5 小练习与答案

**练习 1**：为什么 train split 保留权重元组、val/test 丢弃？

<details><summary>参考答案</summary>

权重（`TextGenPool.__getitem__` 返回的第二个元素，u2-l1）唯一的消费者是训练环境里的 `PrioritySampler`——按权重的 `priority_scale` 次幂抽样（u2-l2）。评估管线 `evaluate_on_samples` 用 `get_batch` 按顺序切批全量遍历（[rl4lms/envs/text_generation/evaluation_utils.py:12-18](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/evaluation_utils.py#L12-L18)），不需要权重，留着只会碍事。
</details>

**练习 2**：如果在 `env.args` 里误写了 `tokenizer: 123`，会发生什么？

<details><summary>参考答案</summary>

不会在装配期报错。第 89 行的合并 `{**env_kwargs, **args}` 让 `args` 的键覆盖内置三件套，`TextGenEnv` 会收到一个整数充当 tokenizer，故障会在很久之后的环境交互（编码 prompt）处爆发。教训：**`env.args` 的键名集合 = `TextGenEnv.__init__` 的形参名集合**，多写的不认识的键才会以 `TypeError: unexpected keyword argument` 在装配期暴露，而「同名覆盖」类错误是静默的。
</details>

**练习 3**：`build_tokenizer` 的 `pad_token_as_eos_token` 补丁为什么必须存在？

<details><summary>参考答案</summary>

GPT-2 没有 pad token，但观测空间是定长左 padding（u2-l2/u2-l3），没有合法 pad id 就无法构造 `prompt_or_input_attention_mask_pt` 与 padding 后的输入。该开关默认 True，恰好覆盖 GPT-2 场景；T5 自带 `pad_token_id` 所以 `t5_ppo.yml` 显式写了 False。另注意它还与 `terminate_on_eos` 联动：pad=EOS 意味着解码时要靠 `skip_special_tokens` 避免把 pad 打进文本（u1-l3）。
</details>

### 4.3 build_alg：一次查询、三个注册表、一个动态类

#### 4.3.1 概念说明

`build_alg` 是六个工厂里唯一做「组合」的：它不直接 `new` 任何东西，而是**查三个注册表、拼一份构造参数、交给 wrapper 生成一个运行时组合类**。理解它需要三个认知（部分已在 u4-l1、u5-l1 建立）：

1. **策略类不在这一步实例化**。`build_alg` 只把策略类放进 `policy_kwargs` 的骨架，真正的实例化由 SB3 的 `OnPolicyAlgorithm._setup_model` 完成——所以 `PolicyRegistry.get` 不接收 args，策略参数走 `policy_kwargs` 整体下传。
2. **`alg.args` 身兼两职**：`n_steps`/`batch_size`/`learning_rate`/`n_epochs`/`ent_coef` 等既是 SB3 算法的超参，也随构造链进入 wrapper。
3. **同一个 id（如 `ppo`）要查两次注册表**：`AlgorithmRegistry` 给出「fork 自 SB3 的算法类」（只负责 `train()` 更新规则），`WrapperRegistry` 给出「rollout 包装器工厂」（负责 LM 专用的采样与 KL 奖励，u5-l1）。二者组合才是完整算法。

#### 4.3.2 核心流程

```
build_alg(alg_config, env, tracker, policy_state, alg_state)
 ├─ ① PolicyRegistry.get(alg_config["policy"]["id"])  → 策略类（不实例化）
 ├─ ② AlgorithmRegistry.get(alg_config["id"])        → 算法类（不实例化）
 ├─ ③ policy_args["state_dict"] = policy_state        ← warm start 注入点
 ├─ ④ alg_kwargs = {policy: ①, env, policy_kwargs: policy_args}
 │                  ∪ alg_config["args"]               ← SB3 超参从这进来
 ├─ ⑤ WrapperRegistry.get(alg_config["id"])           → wrap_onpolicy_alg
 ├─ ⑥ alg = wrapper(②, alg_kwargs, kl_div.coeff, tracker, kl_div.target_kl, kl_div.norm_reward)
 │      └─ wrap_onpolicy_alg 内部：
 │           class OnPolicyAlgText(alg_class, OnPolicyWarmStartMixin)
 │             super().__init__(**alg_kwargs)   → 构建 SB3 骨架（含策略实例）
 │             KLController(kl_coeff, target_kl)
 │             MaskableDictRolloutBuffer(n_steps×num_envs, n_envs=1)  ← 替换 SB3 默认 buffer
 └─ ⑦ alg.load_from_dict(alg_state)                    ← KL 控制器状态恢复
```

#### 4.3.3 源码精读

**build_alg 本体**：

[rl4lms/envs/text_generation/training_utils.py:98-123](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L98-L123) 依次完成流程图的七步。几个关键行：

- 第 106-107 行查策略类与算法类——都是**类**，不是实例。
- 第 109-110 行把 `policy_state` 塞进 `policy_args["state_dict"]`——这是 warm start 权重进入策略构造链的唯一通道。
- 第 116 行 `alg_kwargs = {**alg_kwargs, **alg_config.get("args")}`——YAML `alg.args` 与骨架合并，于是 `n_steps`、`batch_size` 等成为 SB3 构造参数。
- 第 118-121 行调用 wrapper，`kl_div` 三个键中 **`coeff` 用方括号硬取**（缺失即 `KeyError`，fail-fast），`target_kl`/`norm_reward` 用 `.get` 各有默认 `None`/`False`。对照 [scripts/training/task_configs/summarization/t5_ppo.yml:36-38](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_ppo.yml#L36-L38)：`coeff: 0.001`、`target_kl: 0.2` 就是这两行的直接来源（语义见 u5-l2）。
- 第 122 行 `alg.load_from_dict(alg_state)` 恢复 KL 控制器系数（u5-l2、u6-l3）。

**wrapper 内部装了什么**：

[rl4lms/envs/text_generation/alg_wrappers.py:90-97](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L90-L97) 是 `wrap_onpolicy_alg` 的签名；第 98 行在函数体内定义动态类 `OnPolicyAlgText(alg_class, OnPolicyWarmStartMixin)`。其 `__init__`（[rl4lms/envs/text_generation/alg_wrappers.py:99-122](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L99-L122)）做四件事：

1. 第 107 行 `alg_kwargs["tracker"] = tracker`——**tracker 是 wrapper 注入的隐藏参数**。RL4LMs fork 的算法类构造函数显式收 `tracker` 形参（见 [rl4lms/algorithms/ppo/ppo.py:76-103](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L76-L103) 第 80 行，第 163 行存为 `self._tracker` 供 `train()` 落盘用），所以 YAML 的 `alg.args` 里不需要（也不必）写它。
2. 第 108 行 `super().__init__(**alg_kwargs)` 构建 SB3 骨架——`_init_setup_model` 默认开启，**策略实例在这里诞生**。
3. 第 113-121 行用 `MaskableDictRolloutBuffer(self.n_steps * self.env.num_envs, ..., n_envs=1)` **顶替** SB3 默认的 rollout buffer——这就是 u5-l1 的「1 维扁平 buffer」：容量恰为 `n_steps × n_envs` 个转移、按 `n_envs=1` 铺平。
4. 第 122 行从环境取出奖励函数引用，供 rollout 时给批式奖励回填（u3-l2）。

工厂末尾 [rl4lms/envs/text_generation/alg_wrappers.py:407-408](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L407-L408) 实例化动态类并返回——所以 `build_alg` 返回的是**实例**（不是类）。

**三个注册表的查询入口**：

- 算法类：[rl4lms/envs/text_generation/registry.py:203-219](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L203-L219)（`get` 查不到抛 `NotImplementedError`）。
- 包装器：[rl4lms/envs/text_generation/registry.py:228-246](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L228-L246)——注意两个注册表的 `_registry` 用的是**同一组 id**（`nlpo`/`trpo`/`ppo`/`a2c`，第 204-209 行与第 229-234 行）。
- 策略类：[rl4lms/envs/text_generation/registry.py:185-200](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L185-L200)。

#### 4.3.4 代码实践

**实践目标**：验证「一个 id、三个注册表、两类产物」的分工，直观感受 `build_alg` 查表时拿到的是什么。

**操作步骤**：在完成 `pip install -e .` 的环境（u1-l1）里运行（**示例代码**；首次 import 会加载奖励/指标相关依赖库，耗时较长）：

```python
# inspect_registries.py（示例代码）
from rl4lms.envs.text_generation.registry import (
    AlgorithmRegistry, WrapperRegistry, PolicyRegistry)

print("alg cls  :", AlgorithmRegistry.get("ppo"))
print("wrapper   :", WrapperRegistry.get("ppo"))
print("policy cls:", PolicyRegistry.get("causal_lm_actor_critic_policy"))
```

**需要观察的现象**：三个打印值的类型。

**预期结果**：第一行是类 `<class 'rl4lms.algorithms.ppo.ppo.PPO'>`，第二行是函数 `<function wrap_onpolicy_alg ...>`，第三行是类 `<class 'rl4lms.envs.text_generation.policy.causal_policy.CausalLMActorCriticPolicy'>`。对照 4.3.3：`build_alg` 正是把这三样（策略类经 `policy` 参数、算法类与 wrapper 经第 106-117 行）拼成完整算法。若因个别依赖（如 BLEURT、gem-metrics）未装而在 import 期报错，属环境问题而非本讲逻辑，可先跳过、以源码阅读代替（**待本地验证**：具体报错取决于本机安装完整性）。

#### 4.3.5 小练习与答案

**练习 1**：如果 YAML 的 `alg` 块漏写 `kl_div`，会怎样？为什么设计成必填？

<details><summary>参考答案</summary>

第 118-121 行用 `alg_config["kl_div"]["coeff"]` 方括号硬取，缺失直接 `KeyError`，装配期立刻失败——fail-fast 好过训练到一半才静默走样。设计动机：RL4LMs 的方法论是「任务奖励 + KL 惩罚」的总奖励（u5-l2），KL 项被视为所有 on-policy 算法的默认组成部分；不想用 KL 的用户也必须显式写 `coeff: 0.0` 表态。
</details>

**练习 2**：`build_alg` 返回的是类还是实例？依据是哪两行？

<details><summary>参考答案</summary>

实例。`build_alg` 第 118 行调用 `wrapper(...)`，而 `wrap_onpolicy_alg` 末尾第 407 行 `alg = OnPolicyAlgText(alg_kwargs, kl_coeff, tracker, target_kl, norm_reward)`、第 408 行 `return alg`——动态类在函数内定义、随用随实例化。这个实例的类型名永远叫 `OnPolicyAlgText`，但 MRO 因 `alg_class` 不同而不同（u5-l1 的类工厂手法）。
</details>

**练习 3**：`build_alg` 对传入的配置 dict 做了什么副作用？什么场景下会踩到？

<details><summary>参考答案</summary>

第 110 行 `policy_args["state_dict"] = policy_state` 原地变异了 `alg_config["policy"]["args"]`。单次装配无碍；但如果复用同一个 `config` dict 再 build 一次（比如一次进程里装配多个算法共享配置），第二次数一进来就带着旧的 `state_dict` 键——虽然随后会被新值覆盖、最终无害，但「工厂悄悄改输入」是排错时容易忽略的暗桩。第 5 节综合实践会实际碰到这一点。
</details>

### 4.4 train_and_eval：训练-评估-存档的外层循环与步数语义

#### 4.4.1 概念说明

`train_and_eval` 是 OnPolicyTrainer 唯一的公开方法，它定义了「迭代」的语义。先澄清三个易混量纲：

- **循环变量 `epoch`**：名字叫 epoch，实际是 **RL 迭代号**（第 0 到第 `n_iters-1` 次调用 `alg.learn`）。深度学习意义上的 epoch 是 PPO `train()` 内部对同一 buffer 的 `n_epochs` 遍数（u5-l3）。
- **环境步**：`env.step()` 被执行的次数。`n_envs` 个环境并行，一轮 rollout 里每个「循环拍」产生 `n_envs` 个环境步。
- **`num_timesteps`**：SB3 的内部计数器，**每次 `learn()` 调用默认清零**（`reset_num_timesteps=True`，见 [rl4lms/algorithms/ppo/ppo.py:329-340](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L329-L340) 第 339 行的默认值），所以它不能跨迭代累计——迭代账本由 Trainer 的 `current_iter` 自己记。

#### 4.4.2 核心流程

```
train_and_eval():
  iter_start = trainer_state["current_iter"]        # 新实验为 0；续训为 checkpoint 恢复值
  评估① 训练前: _evaluate_on_datapools(epoch=iter_start)      # val + test
  for epoch in range(iter_start, n_iters):
      trainer_state["current_iter"] = epoch                   # 先记账，再训练
      alg.learn(n_envs × alg.n_steps)                         # 恰好一轮 rollout + 一次 train()
      if (epoch+1) % save_every == 0: save_trainer_state(...) # 周期存档
      if (epoch+1) % eval_every == 0: 评估② 周期: _evaluate_on_datapools(epoch, ["val"])
  评估③ 最终: _evaluate_on_datapools(epoch=最后迭代)          # val + test
  tracker.save_auto_model(alg.policy.get_language_model())    # 只存语言模型
```

步数公式（对任意配置成立）：

\[ \text{每迭代环境步数} = n_{\text{envs}} \times n_{\text{steps}} \]

\[ \text{总环境步数} = n_{\text{iters}} \times n_{\text{envs}} \times n_{\text{steps}} \]

\[ \text{每迭代更新次数} = \frac{n_{\text{envs}} \times n_{\text{steps}}}{\text{batch\_size}} \times n_{\text{epochs}} \quad (\text{要求整除，否则 minibatch 被截断}) \]

为什么 `alg.learn(n_envs × n_steps)` **恰好等于一轮 rollout + 一次 train()**？三个事实拼起来：

1. SB3 的 `learn` 循环以 `num_timesteps < total_timesteps` 为进度条件，每轮调用一次 `collect_rollouts`（攒满整个 buffer）再调用一次 `train()`；
2. wrapper 的 rollout 以 buffer 为准：[rl4lms/envs/text_generation/alg_wrappers.py:382](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L382) 的 `while not rollout_buffer.full`，buffer 容量 = `n_steps × num_envs`（第 113-121 行）；
3. 每个循环拍 `num_timesteps += self.env.num_envs`（[rl4lms/envs/text_generation/alg_wrappers.py:245](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L245)），攒满恰等于 `n_steps × n_envs`。

于是 `total_timesteps = n_envs × n_steps` 意味着**第一轮就把进度跑满**：一次 `learn()` 精确等于「一轮 rollout（含 GAE 与 KL 奖励）+ 一次 `train()`」。反过来说，就算你调用 `alg.learn(1)`，它也会照样跑满一整轮 buffer——**on-policy 训练的最小粒度是整轮，不是单个环境步**。这也是 `n_steps × n_envs` 必须能被 `batch_size` 整除的原因：buffer 按 `batch_size` 切 minibatch，除不尽会得到一个截断批（[rl4lms/algorithms/ppo/ppo.py:142-156](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L142-L156) 只警告不报错）。

**代入两份真实配置**：

| 量纲 | t5_ppo.yml（摘要） | gpt2_ppo.yml（合成） |
| --- | --- | --- |
| 每迭代环境步 | 10 × 512 = **5120** | 10 × 128 = **1280** |
| 每迭代 minibatch 更新 | 5120/64 × 5 = **400** | 1280/64 × 5 = **100** |
| 总环境步（n_iters=100） | **512 000** | **128 000** |

#### 4.4.3 源码精读

**train_and_eval 本体**：

[rl4lms/envs/text_generation/training_utils.py:194-222](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L194-L222) 对应上面流程图的每一行：

- 第 196-197 行：**训练前评估**。`epoch=iter_start`（新实验为 0）——注意它发生在循环之前，意味着新实验会先对 val+test 各烧一轮完整生成，才开始任何训练；`t5_ppo.yml` 的 `eval_batch_size: 100`、约 11 000 条样本的 CNN/DailyMail val/test 集合，这次评估并不便宜。
- 第 200-205 行：循环体。先记 `current_iter`（第 202 行，**在 `learn` 之前**），再调 `self._alg.learn(self._n_steps_per_iter)`（第 205 行）——`_n_steps_per_iter` 即 `_setup` 第 174 行的 `n_envs × alg.n_steps`。
- 第 208-210 行：**周期存档**。`(epoch + 1) % save_every == 0`——判断的是「已完成迭代数」，所以 `save_every: 1`（t5_ppo.yml）表示**每个迭代都存**，合成任务的 `save_every: 20` 表示第 20/40/… 个迭代结束时存。`save_trainer_state` 的写入逻辑（[rl4lms/envs/text_generation/warm_start.py:143-157](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py#L143-L157)）把算法状态（KL 控制器）、策略状态与 `trainer_state` 打包成递增编号的 `checkpoint_N`，u6-l3 展开。
- 第 213-214 行：**周期评估**，注意 `splits=["val"]`——训练中途只看 val。
- 第 217 行：**最终评估**，回到默认的 `["val", "test"]`。
- 第 220-222 行：**最终模型保存**。`tracker.save_auto_model(self._alg.policy.get_language_model())`——只存策略的语言模型主干（[rl4lms/envs/text_generation/logging_utils.py:150-152](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L150-L152)），**不含** value head、ref 模型与优化器——推理时只需要 actor。

**评估的分发方法**：

[rl4lms/envs/text_generation/training_utils.py:180-192](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L180-L192) 的 `_evaluate_on_datapools` 对每个 split 调 `evaluate_on_samples`（[rl4lms/envs/text_generation/evaluation_utils.py:21-33](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/evaluation_utils.py#L21-L33)），参数映射值得逐个对上：`policy=self._alg.policy`（策略实例，注意评估用 `generate` 而非采样环境，与奖励/KL 彻底解耦，u3-l3）、`samples=self._samples_by_split[split]`、`max_prompt_length` 取自 **env 块**而非 tokenizer 块、`gen_kwargs=self._eval_gen_kwargs`（`train_evaluation.generation_kwargs`，缺省 `None` 时回落到策略自带的生成参数——合成任务就没有这一块，于是评估与 rollout 用同一套 `do_sample/max_new_tokens`）。

**落盘双通道**：每迭代一条 `rollout_info.jsonl`（rollout 末聚合并写入，[rl4lms/envs/text_generation/alg_wrappers.py:388-398](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L388-L398)）与一条 `training_info.jsonl`（`train()` 末写入，[rl4lms/algorithms/ppo/ppo.py:319-327](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L319-L327)，键名以 `ppo/` 前缀开头——A2C 沿用同前缀，u5-l4）。

#### 4.4.4 代码实践

**实践目标**：写一个「日程推算器」，对任意配置算出步数账本与评估/存档日程，与源码条件式逐一核对。

**操作步骤**：新建 `steps_and_epochs.py`（**示例代码**，只需 PyYAML）：

```python
# steps_and_epochs.py（示例代码：从配置推算训练与评估日程）
import yaml

CONFIG = "scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml"
with open(CONFIG) as fp:
    config = yaml.safe_load(fp)

n_envs = config["env"]["n_envs"]
n_steps = config["alg"]["args"]["n_steps"]
batch_size = config["alg"]["args"]["batch_size"]
n_epochs = config["alg"]["args"]["n_epochs"]
te = config["train_evaluation"]

per_iter = n_envs * n_steps
print(f"每迭代环境步数: {n_envs} x {n_steps} = {per_iter}")
print(f"总环境步数: {te['n_iters']} x {per_iter} = {te['n_iters'] * per_iter}")
print(f"每迭代更新数: {per_iter}/{batch_size} x {n_epochs} = "
      f"{per_iter // batch_size * n_epochs} (整除余数 {per_iter % batch_size})")
print(f"周期评估 epoch(仅 val): {[e for e in range(te['n_iters']) if (e+1) % te['eval_every'] == 0]}")
print(f"存档 epoch: {[e for e in range(te['n_iters']) if (e+1) % te['save_every'] == 0]}")
print(f"训练前评估: epoch 0 (val+test); 最终评估: epoch {te['n_iters']-1} (val+test)")
```

运行并核对输出。

**需要观察的现象**：合成任务（`n_iters: 100`、`eval_every: 5`、`save_every: 20`）的日程。

**预期结果**：

```text
每迭代环境步数: 10 x 128 = 1280
总环境步数: 100 x 1280 = 128000
每迭代更新数: 1280/64 x 5 = 100 (整除余数 0)
周期评估 epoch(仅 val): [4, 9, 14, ..., 94, 99]
存档 epoch: [19, 39, 59, 79, 99]
训练前评估: epoch 0 (val+test); 最终评估: epoch 99 (val+test)
```

如果你在 u1-l3 跑过该配置，可以再数一数结果目录里 `rollout_info.jsonl` 的行数：应恰为 `n_iters` 行（每迭代一行）。**待本地验证**：行数核对依赖你本地的历史实验产物。

#### 4.4.5 小练习与答案

**练习 1**：新实验把 `n_iters` 误写成 `0`，`train_and_eval` 会发生什么？

<details><summary>参考答案</summary>

`range(0, 0)` 为空，循环体一次不执行，循环变量 `epoch` 从未被赋值；于是第 217 行 `_evaluate_on_datapools(epoch=epoch)` 引用未定义名字，抛 `NameError`。同一条路径也坑住另一种情形：续训时 `current_iter` 已等于 `n_iters`（比如 checkpoint 在 99、又把 `n_iters` 改小），`range(iter_start, n_iters)` 同样为空。要安全「只评估不训练」，目前没有现成开关——这是训练器的一个边界缺陷。
</details>

**练习 2**：合成任务跑满 100 迭代后，`val_split_metrics.jsonl` 与 `test_split_metrics.jsonl` 各有多少行、`epoch` 字段是什么？

<details><summary>参考答案</summary>

val 侧：训练前 1 行（epoch 0）+ 周期 20 行（epoch 4, 9, …, 99）+ 最终 1 行（epoch 99）= **22 行**，其中 epoch 99 出现两次——最后一次周期评估与最终评估重复了。test 侧：只有训练前（epoch 0）与最终（epoch 99）= **2 行**。这也解释了为什么周期评估只查 val：test 集只在首尾露面，避免对着测试集反复「偷看」导致选型过拟合。
</details>

**练习 3**：从 `current_iter=19` 的 checkpoint 续训后，第 19 号迭代的训练会被执行吗？

<details><summary>参考答案</summary>

会。第 202 行在 `learn` **之前**把 `current_iter` 记为 19，第 208-210 行的存档发生在 `learn` 之后——所以 checkpoint_19 存的已是「完成 20 次训练」的策略。但第 200 行 `range(iter_start, n_iters)` 从 19 重新开始，第 205 行会对这份已含第 19 迭代更新的策略**再跑一次**第 19 号迭代，之后的编号整体前移一位。这是一个 off-by-one 的恢复语义：跨中断点续训会多算一轮训练。想亲手验证请做 u6-l3 的断点续训实验。
</details>

## 5. 综合实践

**任务**：不经过入口脚本、也不实例化 `OnPolicyTrainer`，亲手把六个 `build_*` 工厂串起来，跑「一轮 rollout + 一次 train + 一次 val 评估」，证明你已经理解装配链与训练循环的边界。

**前置条件**：

- 已按 u1-l1 完成安装（`pip install -e .`），并在 u1-l3 用合成任务跑通过训练（本实践复用同一份配置，硬件前提相同）。
- 首次运行会从 HuggingFace Hub 下载 gpt2（约 500 MB）。

**操作步骤**：

1. 在仓库根目录新建 `my_first_assembly.py`（**示例代码**，约 35 行）：

```python
# my_first_assembly.py（示例代码：绕过入口脚本，手动完成装配 + 一次训练 + 一次评估）
import yaml
from rl4lms.envs.text_generation.logging_utils import Tracker
from rl4lms.envs.text_generation.training_utils import (
    build_tokenizer, build_reward_fn, build_metrics,
    build_datapool, build_env, build_alg)
from rl4lms.envs.text_generation.evaluation_utils import evaluate_on_samples

CONFIG = "scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml"
with open(CONFIG) as fp:
    config = yaml.safe_load(fp)

# 缩小规模：一次 learn() 只消耗 2*24=48 个环境步（>max_episode_length=20，保证回合能完成）
config["env"]["n_envs"] = 2
config["alg"]["args"]["n_steps"] = 24
config["alg"]["args"]["batch_size"] = 16   # 48 % 16 == 0，避免截断 minibatch 警告
config["alg"]["policy"]["args"]["apply_model_parallel"] = False  # 单卡场景走 DataParallel 分支，见注意事项

tracker = Tracker("my_assembly_test", config, "proj", "exp", None, False)

tokenizer = build_tokenizer(config["tokenizer"])                # ①
reward_fn = build_reward_fn(config["reward_fn"])                 # ②
metrics = build_metrics(config["train_evaluation"]["metrics"])   # ③
samples_by_split = build_datapool(config["datapool"])            # ④
env = build_env(config["env"], reward_fn, tokenizer,
                samples_by_split["train"])                       # ⑤
alg = build_alg(config["alg"], env, tracker, None, None)         # ⑥（不接 warm start）

alg.learn(env.num_envs * alg.n_steps)   # 恰好一轮 rollout + 一次 train()（见 4.4.2）

evaluate_on_samples(                   # 手动做一次“训练前风格”的 val 评估
    policy=alg.policy, tokenizer=tokenizer,
    samples=samples_by_split["val"], batch_size=16,
    max_prompt_length=config["env"]["args"]["max_prompt_length"],
    metrics=metrics, epoch=0, split_name="val", tracker=tracker,
    gen_kwargs=config["train_evaluation"].get("generation_kwargs"))
print("产物目录: my_assembly_test/proj/exp")
```

2. 运行 `python my_first_assembly.py`（首次运行会下载 gpt2；合成任务无数据集下载）。
3. 检查产物目录 `my_assembly_test/proj/exp/`。

**需要观察的现象**：

- 终端/log.txt 里出现的 `Rollout Info: {...}` 与 `val metrics: {...}` 日志行；
- `rollout_info.jsonl` 的行数与 `ep_rew` 数值（回合任务奖励的均值，u5-l1）；
- `epoch_0_val_split_predictions.json` 中 50 条预测记录的字段（dummy_pool 的 `n_samples: 50`，prompt 为空串，references 为空列表——`IncreasingNumbersinText` 指标只看生成文本本身，见 [rl4lms/envs/text_generation/test_metric.py:16-32](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_metric.py#L16-L32)）。

**预期结果**：

| 文件 | 预期内容 |
| --- | --- |
| `config.json` | 你修改过的小规模配置（Tracker 构造时写入） |
| `log.txt` | 全程日志（RichHandler 同时输出到终端） |
| `rollout_info.jsonl` | **1 行**：`ep_rew`/`ep_kl_rew`/`kl_coeff` 等聚合值（一次 learn = 一轮 rollout） |
| `training_info.jsonl` | **1 行**：`ppo/entropy_loss`、`ppo/value_loss`、`ppo/approx_kl` 等（`train()` 末写入，[rl4lms/algorithms/ppo/ppo.py:319-327](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L319-L327)） |
| `epoch_0_val_split_predictions.json` | 50 条记录：`sample_id`、`prompt_text`（空）、`generated_text`、`ref_text`、逐样本 `synthetic/increasing_numbers_in_text` 分数 |
| `val_split_metrics.jsonl` | **1 行**：`{"epoch": 0, "metrics": {"synthetic/increasing_numbers_in_text": <float>}}` |

同时注意**不该出现**的东西：没有 `checkpoints/` 目录、没有 `model/` 目录——因为脚本没调 `save_trainer_state`/`save_auto_model`。这个「缺失」本身就是答案：**Trainer 的职责边界就是「装配 + 编排 + 存档」，存档逻辑完全住在 Trainer/WarmStartMixin 里，装配链本身不带**。

**注意事项与待本地验证**：

- `apply_model_parallel` 的二选一分支（[rl4lms/envs/text_generation/policy/causal_policy.py:83-94](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L83-L94)）依赖本机硬件：多卡走模型并行、否则包装 `DataParallel`。纯 CPU 机器上两个分支的可行性请以本地运行结果为准（**待本地验证**）；若在 CPU 上报设备相关错误，说明你撞见了策略构建期的设备分配逻辑，这正是 u7-l4 讨论的话题。
- `ep_rew` 只统计**已完成回合**（u5-l1）；`n_steps=24 > max_episode_length=20` 保证了每个环境至少完成一个回合，若你把 `n_steps` 调到小于 20，`ep_rew` 列表可能为空、聚合值呈 NaN（rollout 末 `np.mean` 空列表，**待本地验证**）。
- 本讲义的脚本均未在撰写环境中实际运行（撰写环境未安装该项目的依赖），产物清单基于源码逐行推得；如遇报错，请对照第 4 节相应小节定位装配环节。

## 6. 本讲小结

- **OnPolicyTrainer 是薄壳**：构造函数只存配置，`_setup` 按「warm start → tokenizer → 奖励 → 指标 → 数据池 → 环境 → 算法」的依赖顺序完成装配；`max_episode_length`、`experiment_name` 等是「存而不用」的死赋值，真正的消费者在环境与 Tracker 里。
- **五个基础工厂的模式统一**：查注册表 → 实例化 → 小加工；其中 `build_env` 的字典合并让 `env.args` 拥有覆盖内置键的隐式权力，`build_datapool` 只给 train split 保留采样权重。
- **`build_alg` 是组合艺术**：一个 id（`ppo`）查三个注册表，策略类由 SB3 骨架在 `super().__init__` 内实例化，wrapper 顶替 rollout buffer 并注入 tracker 与 KL 控制器，`kl_div.coeff` 是唯一 fail-fast 的必填键。
- **步数语义**：一次迭代 = `n_envs × n_steps` 个环境步 = 一轮 rollout + 一次 `train()`；`total_timesteps` 恰好设为该值且 `reset_num_timesteps` 默认清零，使 `learn()` 的调用粒度精确为整轮；minibatch 数 = `n_envs×n_steps / batch_size × n_epochs`（须整除）。
- **三类评估、两类存档**：训练前（val+test，epoch=起点）、每 `eval_every` 迭代（仅 val）、最终（val+test，可能与最后一次周期评估重复）；周期存档存完整训练状态（含 KL 控制器）到 `checkpoint_N`，最终存档只导出语言模型主干。
- **循环变量 `epoch` 实为迭代号**，且 `current_iter` 在 `learn` 前记录，带来续训 off-by-one 的边界行为与 `n_iters=0` 时的 `NameError`。

## 7. 下一步学习建议

- **u6-l2（七大注册表）**：本讲反复出现「id 查表」，下一讲系统梳理七个注册表的 `get/add` 模式与自定义组件的接入标准姿势。
- **u6-l3（Tracker 与 Warm Start）**：本讲只用了 `checkpoint_base_path` 与两条落盘通道，下一讲展开 `load/save_trainer_state` 的完整恢复流程与三层 mixin，并做断点续训实验（顺带验证 4.4.5 练习 3 的 off-by-one）。
- **u6-l4（SupervisedTrainer）**：入口脚本的另一条分派路径——没有环境与奖励、包装 HuggingFace Trainer 的监督基线，以及「先监督再 RL」配置的衔接方式。
- **向回看**：若对 `alg.learn` 内部的 KL 奖励与 GAE 时机仍有模糊，重读 u5-l1/u5-l2；对 `evaluate_on_samples` 的逐指标打分与双通道落盘不熟，重读 u3-l3。
- **向前看**：u7-l4 将把本讲的 `n_envs`、`apply_model_parallel`、`batch_size` 整除关系放进并行与显存优化的取舍表中——本讲的步数公式是那讲的定量基础。
