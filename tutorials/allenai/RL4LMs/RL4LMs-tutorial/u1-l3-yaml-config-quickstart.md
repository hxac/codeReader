# 跑通第一次训练：YAML 配置与合成任务

## 1. 本讲目标

学完本讲，你应该能够：

1. 逐块说出 YAML 配置的六大配置块（`tokenizer`、`reward_fn`、`datapool`、`env`、`alg`、`train_evaluation`）分别被装配成哪个 Python 类；
2. 理解 `env` 与 `alg` 两块参数之间的联动关系，例如为什么 `max_new_tokens` 必须与 `max_episode_length` 对齐、一次迭代到底消耗多少环境步数；
3. 不下载任何真实数据集，只用合成任务（生成递增数字）跑通一次完整的 RL 微调训练；
4. 训练结束后，在结果目录里找到 `rollout_info.jsonl` 等产物文件，读懂 `ep_rew` 曲线的含义；
5. 会浏览 `scripts/training/task_configs/` 目录，为你将来想做的任务挑选一份起点配置。

## 2. 前置知识

本讲默认你已读过前两讲（RL4LMs 的定位、目录地图与入口脚本）。再用三段话补齐本讲需要的概念。

**YAML 与「id + args」模式。** YAML 是一种用缩进表达嵌套结构的配置格式。RL4LMs 的配置里反复出现同一个模式：

```yaml
某组件:
  id: 组件在注册表里的字符串名字
  args:
    传给该组件构造函数的关键字参数
```

第 1 讲提过「注册表」：它本质是一张 `字符串 id → Python 类` 的对照表。框架拿到 `id` 后去表里查出类，再把 `args` 里的键值对作为构造参数实例化它。所以**改配置 = 换类 + 换构造参数**，不需要写任何装配代码。

**episode 与稀疏奖励。** 在 RL4LMs 的建模里（第 1 讲已介绍），语言模型每生成一个 token 就是一个「动作」，从 prompt 开始到生成长度用尽或吐出 EOS 为止是一个「episode」。奖励函数有两种打分方式：逐步打分（每生成一个 token 给一次分），或稀疏打分（只在 episode 结束的瞬间给一次总分）。本讲的合成任务用的是后者。

**词表、EOS 与 pad。** token 是模型词表里的编号；EOS（end-of-sentence）是「句子结束」特殊 token；pad 是「填充」特殊 token，用来把长短不一的序列补齐成定长张量。GPT-2 没有专门的 pad token，RL4LMs 的处理方式是让 pad 借用 EOS——这一点会体现在 YAML 的 `tokenizer` 块里，并与环境的 `terminate_on_eos` 开关联动。

## 3. 本讲源码地图

| 文件 | 作用 |
| --- | --- |
| [scripts/training/train_text_generation.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py) | 唯一训练入口：加载 YAML、构建 Tracker、分派给 Trainer（第 2 讲已精读） |
| [scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml) | 本讲主角：合成任务「生成递增数字」的 GPT-2 + PPO 配置 |
| [scripts/training/task_configs/summarization/t5_ppo.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_ppo.yml) | 对照样本：真实任务（CNN/DM 摘要）的 T5 + PPO 配置 |
| [rl4lms/envs/text_generation/training_utils.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py) | `build_*` 工厂函数把六个配置块装配成运行时对象；`OnPolicyTrainer` 的训练-评估循环 |
| [rl4lms/envs/text_generation/registry.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py) | 七大注册表：`id → 类` 的对照表 |
| [rl4lms/envs/text_generation/test_datapool.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_datapool.py) | `dummy_pool`：合成任务的数据池，凭空造 N 条相同样本 |
| [rl4lms/envs/text_generation/test_reward.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_reward.py) | `increasing_numbers` 奖励函数的实现 |
| [rl4lms/envs/text_generation/test_metric.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_metric.py) | `increasing_numbers` 评估指标的实现 |
| [rl4lms/envs/text_generation/env.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py) | `TextGenEnv`：环境构造参数与 done 判定（只看与本讲相关部分） |
| [rl4lms/envs/text_generation/alg_wrappers.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py) | rollout 主链路与 `ep_rew` 统计的产生位置（只看与本讲相关部分） |
| [rl4lms/envs/text_generation/logging_utils.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py) | `Tracker`：所有产物文件的写入者 |
| [README.md](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md) | Quick Start 命令与官方 YAML schema 文档 |

## 4. 核心概念与源码讲解

### 4.1 六大配置块详解

#### 4.1.1 概念说明

第 2 讲我们已经知道：入口脚本把 YAML 读成嵌套 dict，然后原样传给 `OnPolicyTrainer` 的六个形参。本小节回答的问题是：**这六个 dict 在 Trainer 内部分别变成了什么？**

一句话概括：每个配置块都由一个 `build_*` 工厂函数消费；凡是「可插拔组件」（数据池、奖励、指标、策略、算法），工厂函数都会拿着配置里的 `id` 去对应注册表查类，再用 `args` 实例化它。这一层「配置 → 对象」的翻译是理解整个框架的钥匙。

#### 4.1.2 核心流程

从 YAML 到可训练对象的全流程：

```text
YAML 文件
  └─ yaml.safe_load → 嵌套 dict（六个顶层键）
       └─ OnPolicyTrainer.__init__（保存六个 dict，调用 _setup）
            └─ _setup 依次调用：
                 build_tokenizer  → AutoTokenizer 实例
                 build_reward_fn  → RewardFunction 实例（查 RewardFunctionRegistry）
                 build_metrics    → BaseMetric 实例列表（查 MetricRegistry）
                 build_datapool   → {train/val/test: 样本列表}（查 DataPoolRegistry）
                 build_env        → n_envs 个 TextGenEnv 的向量化环境
                 build_alg        → PPO 算法对象（查 PolicyRegistry + AlgorithmRegistry
                                    + WrapperRegistry，并装配 KL 控制器）
```

#### 4.1.3 源码精读

**（1）入口：六个顶层键原样进入 Trainer。**

[scripts/training/train_text_generation.py:L23-L24](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py#L23-L24) 把 YAML 读成 dict；[scripts/training/train_text_generation.py:L46-L54](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py#L46-L54) 把六个配置块按名传给 `OnPolicyTrainer`：`tokenizer_config`、`datapool_config`、`reward_config`、`env_config`、`on_policy_alg_config`、`train_eval_config`。注意 YAML 顶层键叫 `reward_fn`/`alg`/`train_evaluation`，形参名叫 `reward_config`/`on_policy_alg_config`/`train_eval_config`——名字不逐字相同，但一一对应。

**（2）`tokenizer` 块 → `AutoTokenizer`。**

[rl4lms/envs/text_generation/training_utils.py:L34-L43](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L34-L43) 用 `AutoTokenizer.from_pretrained(model_name)` 加载分词器，然后处理三件事：若模型本身没有 pad token 且配置允许（`pad_token_as_eos_token`，默认 True），就让 pad 借用 EOS（[L37-L38](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L37-L38)）；再设置 `padding_side` 与 `truncation_side`（[L39-L42](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L39-L42)），两者默认都是 `left`（左侧填充/截断）。

**（3）`reward_fn` 块 → 奖励函数实例。**

[rl4lms/envs/text_generation/training_utils.py:L46-L49](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L46-L49) 拿 `reward_fn.id` 去 `RewardFunctionRegistry` 查类、用 `args` 构造。注册表本体是一张普通字典，见 [rl4lms/envs/text_generation/registry.py:L115-L142](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L115-L142)——例如 `"increasing_numbers"` 对应 `RewardIncreasingNumbers`（[L117](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L117)）。

**（4）`datapool` 块 → 三个 split 的样本列表。**

[rl4lms/envs/text_generation/training_utils.py:L58-L76](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L58-L76) 内部定义了一个按 split 取数的小工厂：把 `split` 追加进 `args` 后调 `DataPoolRegistry.get`（[L60-L64](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L60-L64)），接着分别取 `train`/`val`/`test` 三份（[L66-L68](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L66-L68)），最后展平成 `{split: [(sample, weight), ...]}` 的字典（[L70-L76](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L70-L76)）。注意 train split 保留了每条样本的采样权重（给优先级采样器用），val/test 只留样本本身。

**（5）`env` 块 → n_envs 个并行环境。**

[rl4lms/envs/text_generation/training_utils.py:L79-L95](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L79-L95) 是理解 `env` 块结构的关键：它先把 `reward_function`、`tokenizer`、`samples` 三个必填参数装进 `env_kwargs`（[L84-L88](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L84-L88)），再把 YAML `env.args` 下的所有键值合并进去（[L89](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L89)），最后用 stable-baselines3 的 `make_vec_env` 创建 `n_envs` 份 `TextGenEnv`，包进 `SubprocVecEnv` 多进程执行（[L90-L94](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L90-L94)）。

**这里有个容易踩的坑：`n_envs` 写在 `env` 块顶层，而不是 `env.args` 里**——因为它是「复制几份环境」的参数，不是单个环境的构造参数。`env.args` 里的每个键则必须与 `TextGenEnv.__init__` 的形参对得上，构造签名见 [rl4lms/envs/text_generation/env.py:L16-L27](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L16-L27)。

**（6）`alg` 块 → 算法对象（最复杂的一块）。**

[rl4lms/envs/text_generation/training_utils.py:L98-L123](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L98-L123) 一次装配了三个注册表：

- `alg.policy.id` → `PolicyRegistry.get` 查出**策略类**（如 `CausalLMActorCriticPolicy`，映射见 [registry.py:L185-L191](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L185-L191)），`alg.policy.args` 作为策略构造参数（[L105-L109](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L105-L109)）；
- `alg.id` → `AlgorithmRegistry.get` 查出**算法类**（`"ppo"` 对应 `PPO`，见 [registry.py:L203-L209](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L203-L209)）；
- `alg.args` 与策略类、向量化环境一起打包成构造参数（[L111-L116](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L111-L116)）；
- 同一个 `alg.id` 再查 `WrapperRegistry` 得到**包装函数** `wrap_onpolicy_alg`（[L117](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L117)，映射见 [registry.py:L228-L234](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L228-L234)）——它把「SB3 算法类」包装成「会用 LM 做 rollout 的算法类」；
- `alg.kl_div` 的三个键 `coeff`、`target_kl`、`norm_reward` 不进注册表，而是直接传给包装函数（[L118-L121](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L118-L121)），用于构造 KL 控制器（[alg_wrappers.py:L109](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L109)）。直觉上：`coeff` 是「别偏离初始模型太远」的惩罚起手强度，`target_kl` 是允许的偏离目标，控制器会围绕它自适应调节系数（第 5 单元精讲）。

**（7）`train_evaluation` 块 → 指标列表 + 训练循环参数。**

`train_evaluation.metrics` 是一个**列表**，每一项也走 `id + args` 模式，由 [training_utils.py:L52-L55](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L52-L55) 的 `build_metrics` 查 `MetricRegistry`（`"increasing_numbers"` 在指标注册表里对应的是 `IncreasingNumbersinText` 类，见 [registry.py:L149-L172](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L149-L172)——注意它与奖励注册表里的同名 id 是**两个不同的类**，一个管训练打分，一个管验证监控）。其余字段在 `_setup` 里被抽成训练循环参数：[training_utils.py:L170-L178](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L170-L178) 取出 `n_iters`、`eval_every`、`save_every`、`eval_batch_size` 与评估专用的 `generation_kwargs`。

把上面的结论压成一张总表（本讲最重要的表）：

| YAML 配置块 | 消费它的工厂/代码 | 查哪个注册表 | 最终产物 |
| --- | --- | --- | --- |
| `tokenizer` | `build_tokenizer` | 无（直接 `AutoTokenizer.from_pretrained`） | `transformers.AutoTokenizer` 实例 |
| `reward_fn` | `build_reward_fn` | `RewardFunctionRegistry` | `RewardFunction` 子类实例（如 `RewardIncreasingNumbers`） |
| `datapool` | `build_datapool` | `DataPoolRegistry` | `{"train": [(sample, weight)], "val": [...], "test": [...]}` |
| `env` | `build_env` | 无（环境类固定为 `TextGenEnv`） | `n_envs` 份环境的 `SubprocVecEnv` 向量化环境 |
| `alg` | `build_alg` | `PolicyRegistry` + `AlgorithmRegistry` + `WrapperRegistry` | 被 `wrap_onpolicy_alg` 包装的算法对象（内含 KL 控制器） |
| `train_evaluation` | `build_metrics` + `_setup` 抽参 | `MetricRegistry`（只管 `metrics` 列表） | 指标实例列表 + 外层训练循环的超参数 |

#### 4.1.4 代码实践

**实践目标：** 亲眼看到「配置 dict → 对象」的翻译过程，并理解注册表报错的样子。

**操作步骤：**

1. 打印入口脚本读到的配置 dict。在你的克隆根目录运行（示例命令）：

   ```bash
   python -c "
   import yaml
   config = yaml.safe_load(open('scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml'))
   for key in ['tokenizer', 'reward_fn', 'datapool', 'env', 'alg', 'train_evaluation']:
       print(key, '->', config[key])
   "
   ```

2. 把打印结果与 `OnPolicyTrainer` 的六个形参名逐一对照，再对照上面那张总表，确认每个 dict 的去向。

3. 体验注册表的解析失败：把配置复制一份到任意路径（示例命令 `cp`），把 `reward_fn.id` 改成 `not_a_real_reward` 再运行训练命令。`build_reward_fn` 会执行字典查找 `cls._registry[reward_fn_id]`（[registry.py:L139-L142](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L139-L142)），查不到会直接抛 `KeyError`。作为对比，把 `alg.id` 改成不存在的值时，`AlgorithmRegistry.get` 会把 `KeyError` 转成 `NotImplementedError`（[registry.py:L212-L218](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L212-L218)）。

**需要观察的现象：**

- 步骤 1 打印出六个嵌套 dict，`env` 块里 `n_envs: 10` 在顶层、其余参数在 `args` 下；
- 步骤 3 训练在装配阶段（还没开始 rollout）就中断，栈顶落在 `registry.py` 的 `get` 方法里。

**预期结果：** 报错发生在「查表」这一步而不是训练中，证明 id 的解析发生在 Trainer 的 `_setup` 装配阶段。确切的报错文案与中断时机待本地验证。

#### 4.1.5 小练习与答案

**练习 1：** 配置里的字符串 `id` 是在哪一步、通过什么机制变成 Python 对象的？

**参考答案：** 在 `OnPolicyTrainer._setup()` 调用各 `build_*` 工厂函数时，工厂拿 `id` 去对应注册表（本质是 `id → 类` 的字典）做查找，找到类后用 `args` 作为构造参数实例化。因此 id 拼错会在装配阶段立刻报错，而不是等到训练时。

**练习 2：** 如果把 `datapool.id` 从 `dummy_pool` 改成 `cnn_daily_mail`，至少还要检查哪些配置块？

**参考答案：** 至少要改 `env` 和 `reward_fn`（以及 `train_evaluation.metrics`）：摘要任务的 prompt 长达数百 token，`max_prompt_length: 5` 与 `max_episode_length: 20` 完全不够用（对照真实摘要配置的 512/100）；同时 `increasing_numbers` 奖励对摘要任务毫无意义，应换成 `rouge` 之类的指标型奖励。`tokenizer` 与 `alg.policy.args` 的 `model_name` 也可能要按任务换模型。这正是 4.3 节对比两份 YAML 时会看到的差异。

**练习 3：** 配置为 `n_envs=2`、`n_steps=128`、`batch_size=64` 时，一次迭代采样多少个环境步？更新时切分出几个 minibatch？

**参考答案：** 一次迭代 \(2 \times 128 = 256\) 个环境步；更新时 \(256 / 64 = 4\) 个 minibatch。注意 `n_steps × n_envs` 需要能被 `batch_size` 整除，调参时要保持这个整除关系。

### 4.2 合成任务配置解读

#### 4.2.1 概念说明

「合成任务」= 数据和奖励都是凭空生成的任务，RL4LMs 为此准备了两个：

- **生成递增数字**（`synthetic_generate_increasing_numbers`）：奖励模型生成一段"数字从小到大排列"的文本；
- **生成日期**（`synthetic_generate_dates`）：奖励文本里出现形如 `YYYY-MM-DD` 的日期。

它们是新手最好的起点，原因有三：**第一，零数据成本**——数据池 `dummy_pool` 不需要下载任何数据集（对比之下 `cnn_daily_mail` 第一次运行要下载数百 MB 语料）；**第二，零外部依赖**——奖励是纯字符串规则，不需要装 ROUGE/BERTScore 等评估库；**第三，结果直观**——训练有没有进步，看一眼生成文本是不是越来越像 `1 2 3 4 ...` 就知道，不需要理解任何 NLG 指标。

#### 4.2.2 核心流程

先看懂任务本身，再看配置。生成递增数字的奖励只在 episode 结束（`done=True`）时打一次分，规则在 [rl4lms/envs/text_generation/test_reward.py:L22-L39](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_reward.py#L22-L39)：把生成文本按空格切成 token，挑出所有能解析成数字的 token，数出**从第一个数字开始连续严格递增**的个数 \(c\)，然后：

\[
r = \begin{cases} \dfrac{c}{\max\left(T,\ m/2\right)}, & \text{文本中至少含一个数字} \\[2mm] 0, & \text{否则} \end{cases}
\]

其中 \(T\) 是生成文本按空格切分的 token 总数，\(m\) 是配置项 `min_tokens`（本配置为 20）。分母取 `max(T, m/2)` 有两个作用：\(T\) 很小时分母被 \(m/2\) 托底，防止"只生成一两个数字"就刷到高分；\(T\) 很大时分母就是 \(T\) 本身，惩罚注水。奖励上限是接近 1（数字占比高且全部递增）。

一次训练迭代的步数消耗：

\[ N_{\text{steps/iter}} = n_{\text{envs}} \times n_{\text{steps}} \]

本配置即 \(10 \times 128 = 1280\) 个环境步。这段计算在 [training_utils.py:L174](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L174)，训练循环里每次调用 `self._alg.learn(self._n_steps_per_iter)`（[L205](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L205)）。

#### 4.2.3 源码精读

**（1）`gpt2_ppo.yml` 全文逐块解读。**

**`tokenizer` 块**（[gpt2_ppo.yml:L1-L5](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L1-L5)）：加载 gpt2 分词器；`pad_token_as_eos_token: True` 表示 GPT-2 缺 pad token，用 EOS 兼任；左侧填充、左侧截断（保留文本最右侧内容）。

**`reward_fn` 块**（[gpt2_ppo.yml:L7-L10](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L7-L10)）：查表得到 `RewardIncreasingNumbers`，构造参数 `min_tokens: 20`。它的 `__call__` 见 [test_reward.py:L41-L51](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_reward.py#L41-L51)：`done` 为假时一律返回 0（稀疏），`done` 为真时对 `current_observation.context_text`（已生成的完整文本）打分。

**`datapool` 块**（[gpt2_ppo.yml:L12-L16](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L12-L16)）：`dummy_pool` 对应 [test_datapool.py:L4-L12](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_datapool.py#L4-L12) 的 `TestTextGenPool.prepare`：循环生成 `n_samples` 条 prompt 相同、`references` 为空的 `Sample`。YAML 里 `prompt: '''` 用单引号转义表示 prompt 就是一个 `'` 字符——合成任务不关心 prompt 内容是什么，模型要凭空开始生成数字序列。

**`env` 块**（[gpt2_ppo.yml:L18-L23](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L18-L23)）：`n_envs: 10` 开 10 个并行环境；`max_prompt_length: 5`（prompt 只有 1 个字符，5 绰绰有余，同时注意它决定了观测张量的固定宽度）；`max_episode_length: 20`（每个 episode 最多 20 步，即最多生成 20 个 token）；`terminate_on_eos: True`（一旦生成 EOS 立即结束 episode）。这些键全部对应 [env.py:L16-L27](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L16-L27) 的构造形参，其中 `max_episode_length` 被存为环境的 `max_steps` 属性（[env.py:L44](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L44)）。

**`alg` 块**（[gpt2_ppo.yml:L25-L44](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L25-L44)）：

- `id: ppo`（[L26](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L26)）→ `AlgorithmRegistry` 的 `PPO` 类；
- `args`（[L27-L33](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L27-L33)）是 stable-baselines3 算法的标准超参：`n_steps`（每个环境每轮 rollout 采样的步数）、`batch_size`（minibatch 大小，须整除 `n_steps × n_envs`）、`n_epochs`（同一批数据重复更新几遍）、`learning_rate`、`ent_coef`（熵正则系数，鼓励探索）、`verbose`；
- `kl_div`（[L34-L36](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L34-L36)）：KL 惩罚初始系数 0.02、目标 KL 为 2（合成任务允许模型偏离得比真实任务更远，所以 target_kl 比摘要任务宽松一个量级）；
- `policy`（[L37-L44](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L37-L44)）：`id` 为 `causal_lm_actor_critic_policy`（GPT-2 是解码器-only 的 causal LM），`args` 里的 `model_name: gpt2`、`apply_model_parallel: True`、`generation_kwargs` 都是策略构造参数（对照 [causal_policy.py:L38-L52](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L38-L52) 的形参表）。

**`train_evaluation` 块**（[gpt2_ppo.yml:L46-L54](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L46-L54)）：`n_iters: 100` 共 100 次迭代；每 `eval_every: 5` 次迭代在 val split 上评估一次；每 `save_every: 20` 次迭代存一个 checkpoint；评估时指标用 `increasing_numbers`（注意它在指标注册表里对应 `IncreasingNumbersinText`，实现见 [test_metric.py:L11-L32](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_metric.py#L11-L32)——它直接复用奖励的打分函数，返回"每句分数列表 + 语料均值"二元组）。本配置没有写 `generation_kwargs`，评估时将沿用 rollout 的生成参数。

**（2）`env` 与 `alg` 的三处联动。**

**联动一：`max_new_tokens` 必须对齐 `max_episode_length`。** 这是配置里唯一一条写在注释里的纪律（[gpt2_ppo.yml:L44](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L44)：`max_new_tokens: 20  #this must align with env's max steps`）。机制如下：rollout 时策略用 `generation_kwargs` 里的 `max_new_tokens` **一次性整批生成**一段 token 序列（[alg_wrappers.py:L156-L163](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L156-L163)），然后把这些 token **逐个喂给环境**的 `step`；环境的 done 判定是「动作是 EOS 且 `terminate_on_eos`，或步数达到 `max_steps`」（[env.py:L113-L116](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L113-L116)），而 `max_steps` 正是 rollout 开始时从环境属性里现取的 `max_episode_length`（[alg_wrappers.py:L352-L360](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L352-L360)）。两个后果：

- 若 `max_new_tokens > max_episode_length`：环境先宣布 done，策略多生成的那部分 token 被直接丢弃（逐 token 循环检测到所有 episode 结束就 `break`，[alg_wrappers.py:L177-L182](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L177-L182)）——行为正确但白费算力；
- 若 `max_new_tokens < max_episode_length`：token 用完时 episode 还没到 `max_steps`，又没生成 EOS，`done` 永远不为真——而本任务的奖励**只在 done 时打分**，结果是整轮 rollout 颗粒无收。

**联动二：`n_envs × n_steps` 定义一次迭代。** 4.2.2 已给出公式。这解释了为什么调小 `n_iters` 是缩短实验最直接的旋钮，而调小 `n_steps`/`n_envs` 还要兼顾 `batch_size` 整除关系。

**联动三：`pad_token_as_eos_token` 与 `terminate_on_eos` 互相配合。** GPT-2 没有 pad token，`build_tokenizer` 让 pad 借用 EOS（[training_utils.py:L37-L38](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L37-L38)）；同时环境开着 `terminate_on_eos: True`，一旦模型采样到 EOS（此刻它兼任着 pad），episode 立即结束。两者合起来把「序列结束」这件事在分词器和环境两层打通。

**（3）`ep_rew` 从哪里来。**

rollout 结束时，每个 episode 的纯任务奖励被累加成 `rollout_info/ep_rew`（[alg_wrappers.py:L347-L349](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L347-L349)，同行的 `ep_lens` 是实际生成长度、`ep_kl_rew` 是 KL 惩罚项的累计——注意 `ep_rew` 只统计任务奖励，不含 KL 奖励）。整批 rollout 的这些逐 episode 数值会被聚合成「均值 + `_std` 标准差」两组键（[alg_wrappers.py:L389-L394](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L389-L394)），最终由 Tracker 追加写进 `rollout_info.jsonl`（[logging_utils.py:L124-L133](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L124-L133)）。**所以观察 `rollout_info/ep_rew` 的均值是否随行数上升，就是在观察模型是否真的在进步。**

#### 4.2.4 代码实践：跑通第一次训练

**实践目标：** 用合成任务完成一次端到端训练（不下载任何数据集、不开 wandb），并在结果目录里找到 `rollout_info.jsonl`。

**操作步骤：**

1. **复制一份自己的配置**（不要直接改原文件，示例命令）：

   ```bash
   mkdir -p my_experiments
   cp scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml \
      my_experiments/my_gpt2_ppo.yml
   ```

2. **调小训练规模。** 编辑 `my_experiments/my_gpt2_ppo.yml`：

   - `train_evaluation.n_iters`: `100` → `2`（想看奖励上升趋势可后续加到 10~20）；
   - 可选：`env.n_envs`: `10` → `2`（注意 `n_envs × n_steps = 2 × 128 = 256` 仍能被 `batch_size: 64` 整除，满足整除约束）。

3. **运行训练**（示例命令，在仓库根目录执行）：

   ```bash
   python scripts/training/train_text_generation.py \
     --config_path my_experiments/my_gpt2_ppo.yml \
     --base_path_to_store_results my_experiments/results \
     --project_name tutorial \
     --experiment_name gpt2_ppo_synthetic_run1
   ```

   不传 `--log_to_wandb`，所有结果只写本地，不联网上传。

4. **等待训练结束。** 首次运行会从 HuggingFace Hub 下载 gpt2 的分词器与权重；训练过程中控制台会周期性打印 `Rollout Info: {...}`（[logging_utils.py:L125](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L125)），与 `log.txt` 中的内容一致。

5. **找到产物目录。** 所有文件都在 `{base_path}/{project_name}/{experiment_name}/` 下（[logging_utils.py:L36-L40](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L36-L40)），本例即 `my_experiments/results/tutorial/gpt2_ppo_synthetic_run1/`。你至少应该看到：

   | 文件 | 写入者 | 内容 |
   | --- | --- | --- |
   | `config.json` | `Tracker._init`（[logging_utils.py:L43-L45](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L43-L45)） | 本次实验的完整配置快照 |
   | `log.txt` | `Tracker._init`（[L48-L56](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L48-L56)） | 全量运行日志 |
   | `rollout_info.jsonl` | `log_rollout_infos`（[L124-L133](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L124-L133)） | 每次 rollout 的聚合统计，一行一个 JSON |
   | `training_info.jsonl` | `log_training_infos`（[L135-L144](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L135-L144)） | 训练损失等统计 |
   | `val_split_metrics.jsonl` / `test_split_metrics.jsonl` | `log_metrics`（[L101-L122](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L101-L122)） | 各次评估的指标分数 |
   | `epoch_N_val_split_predictions.json` 等 | `log_predictions`（[L67-L74](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L67-L74)） | 每次评估的逐条生成文本 |
   | `model/` | `save_auto_model`（[L150-L152](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L150-L152)） | 训练结束保存的最终 LM |

   训练流程本身会**先评估一次再训练**（[training_utils.py:L196-L197](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L196-L197)），最后再做一次 val+test 终评（[L216-L217](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L216-L217)）并存最终模型（[L220-L222](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L220-L222)）——所以即使 `n_iters=2` 也会产生训练前后各一次的预测文件，正好可以对比。

6. **观察 `ep_rew`。** 用一行命令解析（示例代码）：

   ```bash
   python -c "
   import json
   path = 'my_experiments/results/tutorial/gpt2_ppo_synthetic_run1/rollout_info.jsonl'
   for i, line in enumerate(open(path)):
       row = json.loads(line)
       print(i, 'ep_rew =', row['rollout_info/ep_rew'], '+/-', row['rollout_info/ep_rew_std'])
   "
   ```

**需要观察的现象：**

- `rollout_info.jsonl` 中每行都含 `rollout_info/ep_rew`（episode 任务奖励均值）、`rollout_info/ep_rew_std`、`rollout_info/kl_div_mean`、`rollout_info/ep_lens`、`rollout_info/ep_kl_rew`、`rollout_info/kl_coeff` 等键；
- 打开 `epoch_0_val_split_predictions.json`（训练前）和最后一个 epoch 的预测文件，肉眼对比生成文本的变化。

**预期结果：**

- 训练正常走完，`model/` 下有最终模型，两种预测文件都存在；
- `n_iters=2` 的极短跑通常看不出奖励上升；若把 `n_iters` 加大到 10~20（或直接跑原配置 100 迭代），应能观察到 `rollout_info/ep_rew` 均值整体上升、生成文本中出现越来越长的递增数字序列，且 `kl_div_mean` 被控制在 `target_kl` 附近——具体数值与耗时受硬件影响较大，**待本地验证**；
- 在纯 CPU 机器上即使调小参数也可能需要较长时间，**待本地验证**。

#### 4.2.5 小练习与答案

**练习 1：** 本配置一次迭代消耗多少个环境步？跑满 `n_iters: 100` 共多少步？

**参考答案：** \(10 \times 128 = 1280\) 步/迭代；100 次迭代共 128,000 步（每个 episode 最多 20 步，约 6,400 个 episode）。

**练习 2：** 在哪些情况下 `RewardIncreasingNumbers` 返回 0？

**参考答案：** 两种情况：episode 没结束（`done=False`，稀疏奖励的中间步一律 0，见 [test_reward.py:L41-L45](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_reward.py#L41-L45)）；或 episode 结束时生成文本里一个数字都没有（[test_reward.py:L28-L29](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_reward.py#L28-L29)）。

**练习 3：** 若把 `max_new_tokens` 改成 10、保持 `max_episode_length: 20` 不变，训练会发生什么？

**参考答案：** 策略每轮只生成 10 个 token 就停，环境的步数上限 20 永远达不到，模型又未必恰好在这 10 步内采样到 EOS，于是 `done` 大概率恒为 False——而奖励只在 `done=True` 时打分，等于几乎永远拿不到非零奖励，`ep_rew` 将贴地。这就是配置注释强调两者必须对齐的原因。

### 4.3 任务配置目录速览

#### 4.3.1 概念说明

`scripts/training/task_configs/` 是整个仓库的「实验菜单」：9 个任务目录、44 份 YAML。每份文件的命名规律是 `{模型}_{算法}.yml`，一眼可见三件事：

- **模型族**：`gpt2`（causal）、`t5`（seq2seq）、`bart`、`blendorbot`；
- **训练方式**：`ppo`/`nlpo`/`a2c`/`trpo`（RL 算法）、`supervised`（监督基线）、`xxx_on_supervised`（先监督热启再 RL）；
- **任务**：目录名即任务名。

9 个任务目录一览：

| 目录 | 任务 | 数据池 id | 模型族 |
| --- | --- | --- | --- |
| `synthetic_generate_increasing_numbers` | 合成：生成递增数字（8 份配置，覆盖全部 4 种算法） | `dummy_pool` | gpt2/t5/bart/blendorbot |
| `synthetic_generate_dates` | 合成：生成日期 | `dummy_pool` | gpt2 |
| `imdb_text_continuation` | IMDB 评论续写（情感控制） | `imdb` | gpt2 |
| `dialog` | DailyDialog 对话生成 | `daily_dialog` | gpt2 |
| `summarization` | CNN/DM 摘要 | `cnn_daily_mail` | t5 |
| `common_gen` | CommonGen 受限生成 | `commongen` | t5 |
| `totto` | ToTTo 表格描述生成 | `totto` | t5 |
| `narrative_qa` | NarrativeQA 阅读理解问答 | `narrative_qa` | t5 |
| `iwslt2017` | IWSLT2017 机器翻译（英→德） | `iwslt2017en_de` | t5 |

新手的最佳路径就是从 `synthetic_generate_increasing_numbers` 开始（本讲 4.2 的实践），再挑一个你感兴趣的真实任务目录精读。

#### 4.3.2 核心流程

为自己的任务挑一份起点配置的决策步骤：

```text
1. 确定任务类型 → 找到最接近的目录（有没有现成的 datapool id 可用？）
2. 确定模型族 → causal（gpt2 系配置）还是 seq2seq（t5 系配置）
3. 确定算法   → ppo 通常是默认起点；nlpo/a2c/trpo 用于对比实验
4. 是否需要监督热启 → 有 `*_supervised` 与 `*_on_supervised` 变体
5. 复制配置 → 只改与任务相关的块（datapool / reward_fn / env / metrics）
```

README 也给出了所有任务配置的索引位置（[README.md:L75](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L75)）。

#### 4.3.3 源码精读：两份配置的对比

拿真实任务 `summarization/t5_ppo.yml`（[全文](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_ppo.yml)）对照合成任务的 `gpt2_ppo.yml`，六个块处处体现「同一套 schema，不同的任务语义」：

| 配置点 | 合成任务（gpt2_ppo.yml） | 摘要任务（t5_ppo.yml） | 差异原因 |
| --- | --- | --- | --- |
| `tokenizer.model_name` | gpt2 | t5-base（[t5_ppo.yml:L2](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_ppo.yml#L2)） | 模型族不同 |
| `pad_token_as_eos_token` | `True`（[L5](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L5)） | `False`（[t5_ppo.yml:L5](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_ppo.yml#L5)） | GPT-2 缺 pad 需借 EOS；T5 自带专用 pad token |
| `reward_fn` | `increasing_numbers`（规则打分） | `rouge`（`rouge_type: "rouge1"`，[t5_ppo.yml:L7-L10](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_ppo.yml#L7-L10)） | 奖励要匹配任务目标 |
| `datapool` | `dummy_pool` | `cnn_daily_mail` + `prompt_prefix: "Summarize: "`（[t5_ppo.yml:L12-L15](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_ppo.yml#L12-L15)） | 真实数据 + T5 风格指令前缀 |
| `env.args` | prompt 5 / episode 20 | prompt 512 / episode 100，另加 `prompt_truncation_side: "right"` 与 `context_start_token: 0`（[t5_ppo.yml:L18-L25](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_ppo.yml#L18-L25)） | 长文章要保住**结尾**信息（right 截断）；seq2seq 解码器需要一个起始 token（`context_start_token`，README 对该字段的说明见 [README.md:L114](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L114)，细节在第 4 单元讲 seq2seq 策略时展开） |
| `alg.args` | `n_steps: 128`、`ent_coef: 0.001` | `n_steps: 512`、`ent_coef: 0.0`（[t5_ppo.yml:L27-L35](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_ppo.yml#L27-L35)） | 更大的模型与更长的 episode 需要更大的批 |
| `alg.kl_div` | `coeff: 0.02`、`target_kl: 2` | `coeff: 0.001`、`target_kl: 0.2`（[t5_ppo.yml:L36-L38](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_ppo.yml#L36-L38)） | 真实任务奖励更密集、更怕模型跑偏，KL 约束收紧一个量级 |
| `alg.policy` | `causal_lm_actor_critic_policy` | `seq2seq_lm_actor_critic_policy`（[t5_ppo.yml:L39-L49](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_ppo.yml#L39-L49)），生成参数更多（`top_k: 50`、`min_length: 50`） | 两族策略的输入构造完全不同 |
| `train_evaluation.metrics` | 1 个指标 | 5 个指标（meteor/rouge/bleu/bert_score/diversity，[t5_ppo.yml:L56-L70](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_ppo.yml#L56-L70)） | 真实任务需要多维度监控选优 |
| `train_evaluation.generation_kwargs` | 未配置 | 单独配置（[t5_ppo.yml:L78-L83](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_ppo.yml#L78-L83)） | 评估采样可与 rollout 采样不同（`top_k: 0`、`temperature: 0.7`），只影响推理不影响训练 |

README 在 [L77-L187](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L77-L187) 逐块给出了官方 schema 文档，可作为查阅手册。

#### 4.3.4 代码实践

**实践目标：** 建立对「同一 schema、不同任务语义」的手感，为你的第一个真实任务选定起点配置。

**操作步骤：**

1. 用 `diff` 并排对比两份配置（示例命令）：

   ```bash
   diff -y scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml \
           scripts/training/task_configs/summarization/t5_ppo.yml
   ```

2. 对照 4.3.3 的表格，逐行确认每个差异都对应一个任务语义原因（而不是抄漏或抄错）。
3. 列出合成任务目录下的全部 8 份配置（示例命令）：

   ```bash
   ls scripts/training/task_configs/synthetic_generate_increasing_numbers/
   ```

4. 从 9 个任务目录里挑一个你最感兴趣的，打开它的目录，用一句话写下：这份配置的 `reward_fn` 为什么适合这个任务、`metrics` 又为什么不同。

**需要观察的现象：** `diff` 输出里六个块的差异一目了然；`ls` 会列出 `bart_ppo.yml`、`blendorbot_ppo.yml`、`gpt2_a2c.yml`、`gpt2_nlpo.yml`、`gpt2_ppo.yml`、`gpt2_trpo.yml`、`t5_nlpo.yml`、`t5_ppo.yml` 共 8 份文件。

**预期结果：** 你能独立说出「换任务 = 换 datapool + 换 reward/metrics + 调 env 长度参数」这句话对应到 diff 里的哪些行。

#### 4.3.5 小练习与答案

**练习 1：** 为什么摘要任务把 `prompt_truncation_side` 设为 `"right"`，而 gpt2 合成任务用默认的 `"left"`？

**参考答案：** 新闻文章的关键信息常集中在开头（导语），但截断要保留的是「送进模型的左侧窗口」——`left` 截断会丢弃文章**开头**保住结尾，`right` 截断则保住开头丢结尾；摘要任务选择 `right` 是为了保留文章导语。合成任务的 prompt 只有 1 个字符，截断方向无关紧要，所以用默认值。

**练习 2：** `*_on_supervised` 后缀的配置和普通 RL 配置有什么区别？

**参考答案：** 它们是「先监督热身、再做 RL」的两段式实验：监督阶段用 `*_supervised.yml` 训出基线模型（`alg.id` 含 `supervised`，走入口脚本的 `SupervisedTrainer` 分支），RL 阶段的 `*_on_supervised.yml` 则把 `alg.policy.args.model_name` 指向监督产出的 warm start 模型（README L128 说明了这些热启模型已上传 HuggingFace Hub）。具体衔接方式第 6 单元讲监督训练器时精读。

**练习 3：** `synthetic_generate_increasing_numbers` 目录下有 8 份配置但 `synthetic_generate_dates` 只有 1 份，为什么合成递增数字被选为算法对照的主战场？

**参考答案：** 它是全仓库唯一同时覆盖 4 种 RL 算法（ppo/a2c/nlpo/trpo）和 4 种模型（gpt2/t5/bart/blendorbot）的任务，且零数据成本、奖励直观——适合做受控对比实验（第 5 单元逐个精读这些算法时还会反复用到它）。

## 5. 综合实践

**任务：从配置到产物，做一次受控对比实验并完成「实验记录卡」。**

1. **基线跑**：按 4.2.4 的步骤复制一份配置，`n_iters` 设为 10（其余不动），`experiment_name` 用 `run_baseline`。
2. **变体跑**：再复制一份，只改**一个**超参（三选一：`ent_coef: 0.001 → 0.01`、`min_tokens: 20 → 10`、`alg.kl_div.coeff: 0.02 → 0.2`），`experiment_name` 用 `run_variant`。改之前用一句话写下你预测的效果。
3. **解析对比**：写一个 10 行以内的脚本（示例代码），把两次实验 `rollout_info.jsonl` 的 `rollout_info/ep_rew` 序列并排打印：

   ```python
   import json

   def read_ep_rew(path):
       return [json.loads(line)["rollout_info/ep_rew"]
               for line in open(path)]

   base = read_ep_rew("my_experiments/results/tutorial/run_baseline/rollout_info.jsonl")
   variant = read_ep_rew("my_experiments/results/tutorial/run_variant/rollout_info.jsonl")
   print("baseline:", [round(x, 3) for x in base])
   print("variant :", [round(x, 3) for x in variant])
   ```

4. **打开预测文件**：分别查看两次实验训练前（`epoch_0_val_split_predictions.json`）与训练后最后一个 epoch 的预测文件，肉眼检查生成文本是否出现递增数字、两次实验的文本风格有何差异。
5. **写实验记录卡**（一个 markdown 文件即可），回答三个问题：
   - 变体相对基线，`ep_rew` 是变好、变差还是不变？与你改配置前的预测一致吗？
   - `rollout_info/kl_div_mean` 两次实验各在什么水平？`kl_coeff` 是否随训练发生了自适应变化？
   - 如果你改的是 `min_tokens`，奖励公式的分母托底值 \(m/2\) 变了，这对"只生成很少 token 就结束"的行为有什么影响？

**验收标准：** 你能拿着这张记录卡，向别人解释清 YAML 六个块分别控制了实验的哪个部分、产物文件各自记录了什么。若 10 个迭代下对比仍不明显，如实记录"差异不显著"，并说明你会把哪个参数调大再试——这本身就是做 RL 实验的日常。具体对比结果**待本地验证**。

## 6. 本讲小结

- **六大配置块各司其职**：`tokenizer` 直接 `from_pretrained`；`reward_fn`/`datapool`/`metrics`/`policy`/`alg` 都是「id 查注册表 + args 构造实例」；`env.args` 展开成 `TextGenEnv` 构造参数、`n_envs` 决定并行份数；`train_evaluation` 只管指标与训练循环节奏。
- **配置即装配图**：入口脚本把六个 dict 原样交给 `OnPolicyTrainer`，`_setup` 里的 `build_*` 工厂完成全部对象创建——拼错 id 会在装配阶段立刻报 `KeyError`/`NotImplementedError`。
- **env 与 alg 强联动**：`max_new_tokens` 必须对齐 `max_episode_length`（否则稀疏奖励收不到分或算力浪费）；一次迭代 \(= n_{\text{envs}} \times n_{\text{steps}}\) 个环境步，且须能被 `batch_size` 整除。
- **合成任务是零成本起点**：`dummy_pool` 凭空造样本、`increasing_numbers` 纯规则打分，第一次训练不需要下载任何数据集。
- **看产物学训练**：`rollout_info.jsonl` 的 `ep_rew`（纯任务奖励均值）上升 = 模型在进步；预测 json 让你肉眼验证；`config.json` 保证实验可复现。

## 7. 下一步学习建议

到这里你已经跑通了一次完整训练，但配置里出现的 `Sample`、`TextGenEnv`、`PrioritySampler`、`Observation` 对你来说还是黑盒。下一讲进入第 2 单元：

- **u2-l1（统一数据抽象：Sample 与 TextGenPool）**：弄清 `dummy_pool` 那 50 条 `Sample` 到底长什么样、`prepare` 工厂如何接入你自己的数据集；
- **u2-l2（TextGenEnv）**：拆开环境这个黑盒——观测空间、动作空间、`reset`/`step` 的完整执行过程，以及 `terminate_on_eos` 具体在哪一行生效。

建议在继续之前，重跑一次 4.2.4 的实践并亲眼确认 `ep_rew` 的变化，带着「这些数字到底是怎么算出来的」这个问题进入第 2 单元。注册表的完整机制（七大注册表与自定义组件接入）将在第 6 单元 u6-l2 集中精讲。
