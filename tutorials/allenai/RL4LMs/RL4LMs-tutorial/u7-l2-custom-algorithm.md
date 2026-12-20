# 二次开发：实现你自己的在线策略算法

## 1. 本讲目标

学完本讲，你应该能够：

1. 说清楚「在 RL4LMs 里实现一个新算法，只需要写一个 `train()`」这句话背后的三层原因——rollout 由包装类代劳、`learn()` 循环直接复用 stable-baselines3、评估与日志和算法完全解耦。
2. 动手实现 `MyPPO`：一个让 `clip_range` 随训练进度线性衰减到 0.05 的 PPO 变体，并理解为什么 RL4LMs 的调用方式让「进度衰减」不能依赖现成的 schedule 机制。
3. 走完从「类实现 → `AlgorithmRegistry` + `WrapperRegistry` 双注册 → YAML `alg.id` 指向 → 跑通训练」的完整闭环，并能定位每个环节失败时的报错位置。

本讲是第 7 单元「高级实践」的第二篇。第 5 单元里我们以读者视角逐行读过 PPO 的 `train()`（u5-l3）和 rollout 主链路（u5-l1），第 6 单元拆过七大注册表（u6-l2）；本讲把视角翻转过来：**如果你是算法作者，这个框架替你做了什么、留给你的是什么**。

## 2. 前置知识

### 2.1 已经建立的认知（承上）

以下结论本讲直接使用，不再展开推导：

- `wrap_onpolicy_alg` 是一个类工厂，运行时动态组合出 `OnPolicyAlgText(alg_class, OnPolicyWarmStartMixin)`，让四个算法共用同一套 LM 专用 rollout（u5-l1）。
- PPO 的 `train()` 消费 buffer 里的 `old_log_prob`、`advantages`、`returns`，算 clipped surrogate 损失；KL 惩罚不在损失里，它在 rollout 期已折成 KL 奖励进 buffer（u5-l2、u5-l3）。
- 注册表是「类属性字典 + `get`/`add` 类方法」，`get` 语义是「id → 类或函数」，`build_alg` 是三个注册表协作的枢纽（u6-l2）。
- 一次迭代 = `n_envs × n_steps` 个环境步 = 一轮 rollout 加一次 `train()`（u6-l1）。

### 2.2 新概念一：SB3 `OnPolicyAlgorithm` 的三件套骨架

RL4LMs 的算法类全部继承自 stable-baselines3（下文简称 SB3，仓库锁定的版本是 [requirements.txt:12](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/requirements.txt#L12) 中的 `stable-baselines3==1.5.1a5`，外部依赖）的 `OnPolicyAlgorithm`。这个基类约定了在线策略算法的三件套：

- **`learn()`**：外层循环。反复执行「收集一批数据 → 调一次 `train()`」，直到凑满 `total_timesteps`。
- **`collect_rollouts()`**：收集一批 on-policy 数据进 rollout buffer。
- **`train()`**：用 buffer 里刚收集的数据更新策略参数。

关键事实：在这三件套里，**`train()` 是 SB3 基类上唯一的抽象方法**——不实现它，类都无法实例化；而 `learn()` 和 `collect_rollouts()` 都有默认实现。RL4LMs 恰好把 `collect_rollouts()` 整个换成自己的 LM 专用版本，于是留给算法作者的只剩 `train()`。这一点我们会在 4.1 的实践中亲手验证。

### 2.3 新概念二：动态类组合与方法解析顺序（MRO）

`wrap_onpolicy_alg` 不是「包装一个对象」，而是**在运行时制造一个新类**：

```python
class OnPolicyAlgText(alg_class, OnPolicyWarmStartMixin):
    ...
```

Python 会为这个新类计算一条「方法解析顺序」（MRO）：查找一个方法时，先看 `OnPolicyAlgText` 自己的类体，再沿 `alg_class`（你的算法类）一路找到 SB3 基类，最后是 `OnPolicyWarmStartMixin`。谁先出现，谁的定义生效；**后出现的同名定义被「遮蔽」**。理解这条查找顺序，就理解了「框架代码」和「你的代码」在运行时是如何拼接成一个对象的——这是本讲最重要的思维模型。

### 2.4 新概念三：Schedule（进度回调）

SB3 的很多超参（`learning_rate`、`clip_range`）既可以是常数，也可以是一个「进度 → 参数值」的函数，内部用 `get_schedule_fn` 统一包装：传 float 就包成「不管进度是多少都返回这个常数」的函数。RL4LMs 的 `PPO._setup_model` 就是这样处理 `clip_range` 的（见 4.2.3）。本讲的实践任务恰恰要绕开这个机制，原因见 4.2.1 末尾的「关键坑」。

## 3. 本讲源码地图

| 文件 | 本讲中的角色 |
|---|---|
| `rl4lms/algorithms/ppo/ppo.py` | 算法侧样板：`train()` 全貌与 `learn()` 转发；`MyPPO` 的直接父类 |
| `rl4lms/algorithms/a2c/a2c.py` | 最简 `train()` 的对照样板（70 行写完一个算法） |
| `rl4lms/algorithms/nlpo/nlpo.py` | 带动作掩码的 `train()` 扩展示例 |
| `rl4lms/envs/text_generation/alg_wrappers.py` | `wrap_onpolicy_alg` 类工厂：组合类 + 覆写 rollout 主链路 |
| `rl4lms/envs/text_generation/registry.py` | `AlgorithmRegistry` 与 `WrapperRegistry`（本讲的注册闭环主角） |
| `rl4lms/envs/text_generation/training_utils.py` | `build_alg` 装配枢纽与训练循环（`learn()` 的调用方） |
| `rl4lms/envs/text_generation/warm_start.py` | 算法层 checkpoint 的状态边界（自定义状态不自动保存） |
| `scripts/training/train_text_generation.py` | 官方入口（`supervised` 子串分派的陷阱在这里） |
| `scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml` | 实践配置的底稿 |

## 4. 核心概念与源码讲解

### 4.1 算法扩展点与契约：为什么只需写 train()

#### 4.1.1 概念说明

RL4LMs 把一次 RL 微调拆成两种职责：

- **采样**（rollout）：和 gym 化的文本生成环境交互，产出「观测、动作、旧 log-prob、价值、优势」等训练素材。这一步与「用什么算法更新参数」无关——PPO、A2C、TRPO 采出来的数据格式完全一样。
- **更新**（train）：拿着 buffer 里这批素材，按你自己的数学规则改策略参数。

框架把第一种职责整体做掉了：采样用 HF `generate` 批量生成、逐步回放做三路前向、在线算 KL 奖励、批式奖励回填、GAE、buffer 管理、rollout 日志（u5-l1 已精读过整条链）。所以「实现一个新算法」=「只写更新规则」。这就是扩展点的全部含义：**算法 = 更新规则**。

#### 4.1.2 核心流程

从 YAML 里的一行 `id: my_ppo` 到你的 `train()` 被调用，完整链路如下：

```
YAML: alg.id = my_ppo
   │
   ▼
OnPolicyTrainer._setup ──► build_alg()              （training_utils.py:98）
   ├─ PolicyRegistry.get("causal_lm_...")           → 策略类
   ├─ AlgorithmRegistry.get("my_ppo")              → 你的算法类 MyPPO
   ├─ WrapperRegistry.get("my_ppo")                 → 工厂函数 wrap_onpolicy_alg
   └─ wrap_onpolicy_alg(MyPPO, kwargs, ...)         → 运行时组合出
        OnPolicyAlgText(MyPPO, OnPolicyWarmStartMixin) 并实例化
   │
   ▼
train_and_eval 每个迭代调用 alg.learn(n_envs × n_steps)   （training_utils.py:205）
   │   SB3 的 learn 循环内部：
   ├─ collect_rollouts(...)   → wrapper 类体里的实现（采样/KL/回填/GAE/日志）
   └─ self.train()            → MRO 落到 MyPPO.train()（你写的更新规则）
```

组合类上的方法解析结果（MRO 顺序决定）：

| 方法 | 定义处 | 组合类上实际执行 |
|---|---|---|
| `learn()` | SB3（经 `PPO.learn` 转发） | 复用，无需你操心 |
| `collect_rollouts()` / `generate_batch()` / `_add_to_buffer()` | wrapper 类体 | **覆写一切**，算法作者不碰 |
| `train()` | 你的算法类 | 你写什么就执行什么 |
| `get_state_dict()` / `load_from_dict()` | `OnPolicyWarmStartMixin` | checkpoint 存取 |

#### 4.1.3 源码精读

**① 两个注册表：算法表存「类」，包装表存「函数」。**

[rl4lms/envs/text_generation/registry.py:203-225](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L203-L225) 是 `AlgorithmRegistry`：内置字典登记 `nlpo`、`trpo`、`ppo`、`a2c` 四个算法类；`get` 查不到时把 `KeyError` 转成 `NotImplementedError` 抛出，`add` 则是运行时注册的自定义入口。

[rl4lms/envs/text_generation/registry.py:228-246](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L228-L246) 是 `WrapperRegistry`：注意它的四条记录**全部指向同一个函数 `wrap_onpolicy_alg`**——包装表回答的问题是「这个 alg id 用哪个工厂函数组装」，而不是「组装成什么」。差异由传给工厂的第一个参数 `alg_class` 决定。

**② `build_alg`：三表协作的装配点。**

[rl4lms/envs/text_generation/training_utils.py:98-123](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L98-L123) 中，[第 107 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L107) 按算法 id 查算法表得到 `alg_cls`；[第 111-116 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L111-L116) 把策略类、向量化环境和 YAML `alg.args` 里的全部键值合并成构造参数——**你在 YAML `alg.args` 里写的任何键，都会原样变成算法类 `__init__` 的关键字实参**；[第 117-121 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L117-L121) 按同一个 id 查包装表并调用工厂，`kl_div.coeff` 在这里被直接下标访问（缺失即 `KeyError`，第 6 单元讲过的 fail-fast 必填键）。

**③ 类工厂：一行类定义就是整个「插件协议」。**

[rl4lms/envs/text_generation/alg_wrappers.py:90-98](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L90-L98) 中 `wrap_onpolicy_alg` 接收任意 `alg_class`，在函数体内定义 [第 98 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L98) 的动态类，随后 [第 107 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L107) 把 `tracker` 注入构造参数、[第 113-121 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L113-L121) 把 rollout buffer 顶替为 `n_envs=1` 的一维扁平 `MaskableDictRolloutBuffer`（episode 长短不齐的解决办法，u5-l1），最后 [第 407-408 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L407-L408) 实例化并返回——**注意 `build_alg` 拿到的是实例而不是类**。

**④ wrapper 类体代劳了什么？**

[alg_wrappers.py:352-404](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L352-L404) 的 `collect_rollouts` 是被覆写的采样入口，它串起：批量生成（`generate_batch`，[第 141-288 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L141-L288)）、三路前向与逐 token KL 奖励（[第 237-239 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L237-L239)）、批式奖励回填与进 buffer、GAE（`_add_to_buffer`，[第 290-350 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L290-L350)）、`while not rollout_buffer.full` 的采样循环（[第 382 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L382)）、rollout 日志落盘（[第 397-398 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L397-L398)）以及 KL 控制器步进（[第 401-403 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L401-L403)）。这份清单里没有任何一项需要算法作者操心。

**⑤ 算法类本身薄到什么程度？**

[rl4lms/algorithms/ppo/ppo.py:17](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L17) 声明 `class PPO(OnPolicyAlgorithm)`；[第 76-103 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L76-L103) 的构造函数只是把超参存起来（`tracker` 是第 80 行的第三个形参，由 wrapper 注入，见上）；[第 329-352 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L329-L352) 的 `learn()` 纯粹把参数转发给 SB3 的 `super().learn()`。真正有内容的方法只有一个 `train()`（[第 179 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L179) 起），下一模块精读。

**⑥ 评估和日志怎么解耦？**

评估由训练器在 `learn()` 之外触发：[training_utils.py:180-192](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L180-L192) 只借用 `self._alg.policy` 这个策略对象去走 `evaluate_on_samples` 管线（u3-l3），算法类完全不参与。日志分双通道：rollout 信息由 wrapper 写 `rollout_info.jsonl`，训练信息由算法在 `train()` 末尾自己写 `training_info.jsonl`——所以你在 `train()` 里算的每个中间量都可以自己决定要不要落盘。

#### 4.1.4 代码实践：勘探「只需写 train()」这个契约

**实践目标**：动手验证两件事——(a) `train()` 是 `OnPolicyAlgorithm` 体系里唯一的抽象方法；(b) wrapper 类体覆写了采样链路但确实不管 `train()`。

**操作步骤**：

1. 确认 RL4LMs 已按第 1 单元方式安装（`pip install -e .`），然后执行：

   ```bash
   python -c "from stable_baselines3.common.on_policy_algorithm import OnPolicyAlgorithm; print(sorted(OnPolicyAlgorithm.__abstractmethods__))"
   ```

2. 打开 [alg_wrappers.py:98-122](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L98-L122)，数一数动态类 `OnPolicyAlgText` 的类体里定义了哪些方法名（提示：共 5 个，`__init__`、`get_policy_kwargs`、`generate_batch`、`_add_to_buffer`、`collect_rollouts`）。
3. 对照 [ppo.py:17-179](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L17-L179)：确认 PPO 类体里定义了 `train()` 与 `learn()`，但没有 `collect_rollouts()`。

**需要观察的现象**：步骤 1 的输出内容；步骤 2、3 的方法名清单。

**预期结果**：步骤 1 输出形如 `['train']` 的列表——即唯一抽象方法是 `train`（预期结果待本地验证；若输出还含其他名字，说明你所装 SB3 版本与仓库锁定的 [1.5.1a5](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/requirements.txt#L12) 不一致，先核对版本）。步骤 2 的方法名里没有 `train`，步骤 3 的方法名里没有 `collect_rollouts`——两者合起来正是「分工」的代码证据。

#### 4.1.5 小练习与答案

**练习 1**：如果 `MyPPO` 继承 PPO 但根本不写 `train()`，训练还能跑吗？

<details><summary>参考答案</summary>

能跑。MRO 查找 `train()` 时会落到父类 `PPO.train()`（[ppo.py:179](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L179)），效果等同于普通 PPO。「继承即默认实现」意味着二次开发的全部工作就是**按需覆写**你想改的那一小块。
</details>

**练习 2**：`WrapperRegistry` 的四条记录为什么都指向同一个 `wrap_onpolicy_alg`？换成自定义包装函数可以吗？

<details><summary>参考答案</summary>

`wrap_onpolicy_alg` 是类工厂，组合出什么算法由第一个参数 `alg_class` 决定，所以一个工厂就能服务所有算法；包装表回答的只是「每个 alg id 用哪个工厂」。可以换：包装表存的是任意可调用对象，只要签名与 [alg_wrappers.py:90-97](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L90-L97) 一致并返回一个实例即可。但除非你要改采样协议本身（例如实现 off-policy 回放），否则没有理由不复用它。
</details>

**练习 3**：把自定义算法 id 起名为 `my_supervised_ppo`，并复制官方入口脚本的结构，会发生什么？

<details><summary>参考答案</summary>

官方入口 [train_text_generation.py:37](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py#L37) 用 `"supervised" in config["alg"]["id"]` 做分派，这个 id 会被误路由到 `SupervisedTrainer`——它只消费四个配置块，随后在访问 `config["reward_fn"]`、`config["env"]` 等处报 `KeyError`。自定义 id 应避开 `supervised` 子串（或者像本讲实践那样，用只构造 `OnPolicyTrainer` 的自有 runner，绕开分派）。
</details>

### 4.2 train() 实现模板：手边的素材与最小骨架

#### 4.2.1 概念说明

`train()` 的输入是「刚收集满的 rollout buffer + 你的超参」，输出是「更新后的策略参数 + 一段 training_info 日志」。写 `train()` 之前，先盘点算法作者手边的素材（全部通过 `self` 可得）：

| 素材 | 出处 | 说明 |
|---|---|---|
| `self.rollout_buffer` | wrapper 顶替的 1-D 扁平 `MaskableDictRolloutBuffer` | `get(batch_size)` 逐个产出 minibatch，字段含 `observations`、`actions`、`old_log_prob`、`old_values`、`advantages`、`returns`（掩码算法另有 `action_masks`） |
| `self.policy.evaluate_actions(obs, actions)` | LM 策略契约（u4-l1） | 新参数下重算 `values`/`log_prob`/`entropy`，返回 `EvaluateActionsOutput` |
| `self.policy.optimizer` | 策略自带的优化器 | LM 策略默认 AdamW |
| `self._update_learning_rate(...)` | SB3 | 按 lr schedule 更新学习率 |
| 超参 `self.n_epochs` / `self.batch_size` / `self.ent_coef` / `self.vf_coef` / `self.max_grad_norm` / `self.target_kl` | 构造函数存下的 YAML `alg.args` | 全部可从 YAML 传入 |
| `self._tracker.log_training_infos(dict)` | [logging_utils.py:135-140](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L135-L140) | 追加写一行到 `training_info.jsonl`（每调用一次写一行） |
| `self._current_progress_remaining` | SB3 | 名义上的「训练进度余量」——**关键坑见下** |

**关键坑：`_current_progress_remaining` 在 RL4LMs 里恒为 0。**

这个值名义上从 1 线性降到 0，是 SB3 schedule 机制的进度输入。但 RL4LMs 的训练器每个迭代都调用一次 `alg.learn(n_envs × n_steps)`（[training_utils.py:205](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L205)，步数由 [第 174 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L174) 计算），而默认 `reset_num_timesteps=True` 会把内部计数清零——一轮 rollout 恰好凑满这次的 `total_timesteps`，SB3 在调用 `train()` 前把进度余量更新为 \(1 - \text{完成}/\text{目标} = 0\)。推论有两层：

1. PPO 里 [第 188 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L188) 的 `self.clip_range(self._current_progress_remaining)` 实际上永远以 0 求值——传常数时无所谓，但如果想在 Python 侧传一个「随进度衰减」的 schedule，它会退化成常数。
2. 因此「随**训练**进度衰减」必须自己记账。`train()` 在 RL4LMs 的用法下每个迭代恰好被调用一次（一轮 rollout + 一次 `train()`，u6-l1），所以 `train()` 自己的调用次数就是可靠的迭代计数。这个论断的验证被编进了下面的实践（打印该值）。

#### 4.2.2 核心流程

一个通用 `train()` 的六步骨架（伪代码）：

```text
1. 准备：更新学习率；把 schedule 型超参求值成常数
2. 循环 n_epochs 遍：
     3. 循环 buffer.get(batch_size) 产出的每个 minibatch：
          a. evaluate_actions(观测, 动作) → 新 values / log_prob / entropy
          b. 按"新 log_prob / 旧 log_prob"构造更新量（ratio、纯梯度、自然梯度……随算法）
          c. 组合策略损失 + 值损失 + 熵正则，backward，梯度裁剪，optimizer.step()
          d. （可选）approx KL 早停
4. 汇总本轮统计
5. 写 SB3 logger（控制台）与 tracker（training_info.jsonl）
```

#### 4.2.3 源码精读

**① PPO 的 `train()`：三段式标准样板。**

[ppo.py:179-327](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L179-L327) 可分三段读：

- **准备段（[186-192 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L186-L192)）**：更新学习率，把 `clip_range` 以 `self._current_progress_remaining` 求值成常数。
- **更新段（[201-295 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L201-L295)）**：外层 `n_epochs`、内层 `rollout_buffer.get(self.batch_size)`（[第 204 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L204)）；[第 215-217 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L215-L217) 调用 `evaluate_actions` 拿到三元组；随后是第 5 单元已逐项拆过的数学——ratio（[226 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L226)）、clipped surrogate（[234-237 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L234-L237)）、值损失与熵正则合成总损失（[267 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L267)）、approx KL 早停（[279-284 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L279-L284)）、优化与梯度裁剪（[287-292 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L287-L292)）。本讲只强调模板结构，不重复损失推导。
- **日志段（[297-327 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L297-L327)）**：[第 315 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L315) 的 `train/clip_range` 只进 SB3 logger（控制台）；真正落盘的是 [第 319-325 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L319-L325) 的 `train_info` 字典（注意键前缀写死为 `"ppo/"`），经 [第 327 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L327) 的 `log_training_infos` 追加进 `training_info.jsonl`。

**② A2C：最简 `train()` 长什么样。**

[a2c.py:127-196](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/a2c/a2c.py#L127-L196) 展示了同一模板的最小实现：buffer 整批消费一遍（[第 139 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/a2c/a2c.py#L139) 的 `get(batch_size=None)`，无外层 epoch 循环），策略损失就是一行纯策略梯度 \( -(A \cdot \log \pi) \) 的均值（[第 157 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/a2c/a2c.py#L157)），没有 ratio、没有 clip、没有早停。**它证明「接入这个框架的算法」下限确实只有一个方法**；顺带注意一个反面教材：它的 `train_info` 键前缀仍写死 `"ppo/"`（[第 190-196 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/a2c/a2c.py#L190-L196)）——Tracker 对键名不做任何解析，纯字符串，所以你的自定义算法应该用自己 的前缀（如 `"my_ppo/"`）避免多算法对比时混叠。

**③ NLPO：往 `train()` 里加一个参数就是掩码扩展。**

NLPO 与 PPO 的 `train()` 几乎逐行相同，核心差异只有一处——[nlpo.py:344-345](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/nlpo/nlpo.py#L344-L345) 给 `evaluate_actions` 多传了 `action_masks=rollout_data.action_masks`，让重算分布时把非法动作概率置零（u5-l5 的掩码语义）。这说明模板的可扩展点很清晰：** minibatch 数据怎么喂给策略、损失怎么算，都是你说了算**。另外 NLPO 还示范了「连 `learn()` 都可以换」的极端情况——它自带 `learn()` 以便按 `target_update_iterations` 周期同步掩码模型（[第 493-494 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/nlpo/nlpo.py#L493-L494)），但那是它要改变「rollout 之后、train 之前」的节奏才需要的，常规变体不必如此。

#### 4.2.4 代码实践：实现 MyPPO（clip_range 随进度线性衰减到 0.05）

**实践目标**：写出 `MyPPO`——clip 衰减规则为

\[
\epsilon_t \;=\; \epsilon_{\min} \;+\; \left(\epsilon_0-\epsilon_{\min}\right)\cdot\left(1-\min\!\left(1,\tfrac{t}{T}\right)\right)
\]

其中 \(t\) 是已完成的 `train()` 次数、\(T\) 是总迭代数、\(\epsilon_0\) 是衰减起点（沿用 YAML `clip_range`）、\(\epsilon_{\min}=0.05\)。在 \(t\) 从 1 增长到 \(T\) 的过程中，clip 从 \(\epsilon_0\) 线性滑落到 0.05。

**操作步骤**：

1. 在仓库根目录新建自己的实验目录 `my_experiments/`（不要改 `rl4lms/` 里的任何源码），在其中新建 `my_ppo.py`：

   ```python
   # my_ppo.py —— 示例代码：PPO 的 clip 衰减变体
   from stable_baselines3.common.utils import get_schedule_fn

   from rl4lms.algorithms.ppo.ppo import PPO


   class MyPPO(PPO):
       """clip_range 随训练进度从 clip_range 线性衰减到 clip_range_min。"""

       def __init__(self, *args, clip_range_min: float = 0.05,
                    total_iterations: int = 100, **kwargs):
           # 衰减起点沿用 PPO 原生的 clip_range 参数。
           # 必须在 super().__init__ 之前捕获：
           # PPO 的 _setup_model 会把 self.clip_range 包装成 schedule
           self._clip_start = kwargs.get("clip_range", 0.2)
           super().__init__(*args, **kwargs)
           self._clip_min = clip_range_min
           self._total_iterations = total_iterations
           self._train_round = 0  # train() 调用计数 ≈ 已完成迭代数

       def train(self) -> None:
           self._train_round += 1
           progress = min(1.0, self._train_round / float(self._total_iterations))
           current_clip = self._clip_min + \
               (self._clip_start - self._clip_min) * (1.0 - progress)
           # 覆写为常量 schedule：PPO.train() 内部会以
           # self.clip_range(self._current_progress_remaining) 求值
           self.clip_range = get_schedule_fn(current_clip)
           print(f"[MyPPO] round={self._train_round}/{self._total_iterations} "
                 f"clip={current_clip:.4f} "
                 f"sb3_progress={self._current_progress_remaining:.2f}")
           super().train()
   ```

2. 三个设计决策对照源码自检：
   - **为什么自己计数而不只用 `_current_progress_remaining`**：见 4.2.1 的关键坑——该值恒为 0，`print` 里顺手把它打出来当场验证。
   - **为什么覆写 `self.clip_range` 用 `get_schedule_fn(常数)`**：让父类 [ppo.py:188](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L188) 的求值逻辑原样生效，我们只改「求出来的值是多少」。
   - **为什么新超参 `clip_range_min`、`total_iterations` 只要在 `__init__` 里声明形参即可**：`build_alg` 把 YAML `alg.args` 的所有键合并进构造参数（[training_utils.py:111-116](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L111-L116)）。
3. 暂不运行——注册与配置在 4.3 的实践中完成后一起跑。

**需要观察的现象**（运行后）：每个迭代控制台多出一行 `[MyPPO] round=…/… clip=… sb3_progress=…`；`clip` 数值逐迭代线性变小。

**预期结果**：以 \(T=20\)、\(\epsilon_0=0.2\) 为例，`round=1` 时 \(\text{clip}=0.05+0.15\times0.95=0.1925\)；`round=10` 时 0.125；`round=20` 时恰为 0.05；同时每行的 `sb3_progress` 应恒为 `0.00`（这正是 4.2.1 关键坑的直接证据，预期值待本地验证）。

#### 4.2.5 小练习与答案

**练习 1**：能不能不改类、直接在 YAML 里把 `clip_range` 写成「随进度衰减」？

<details><summary>参考答案</summary>

不能，两层原因：其一，配置经 `yaml.safe_load` 解析（[train_text_generation.py:24](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py#L24)），YAML 只能表达数据，产生不了 Python 可调用对象；其二，即使绕过 YAML 在 Python 侧传 callable，`_current_progress_remaining` 恒为 0，schedule 求值也退化为常数。所以「跨迭代衰减」必须在 `train()` 里自己记账。
</details>

**练习 2**：把 `self._clip_start = kwargs.get("clip_range", 0.2)` 移到 `super().__init__` 之后，会发生什么？

<details><summary>参考答案</summary>

拿到的 `self.clip_range` 已经不是 float 了——`PPO._setup_model`（构造期间触发）会把 `self.clip_range` 换成 schedule 包装（[ppo.py:172](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L172)），起点值就丢了。本例中若把那行移到后面，`self._clip_start` 会被赋成一个函数对象，后续算术运算直接报 `TypeError`。
</details>

**练习 3**：PPO 明明 `record` 了 `train/clip_range`（[ppo.py:315](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L315)），为什么 `training_info.jsonl` 里看不到它？

<details><summary>参考答案</summary>

SB3 logger 与 RL4LMs Tracker 是两条独立通道：`self.logger.record(...)` 走 SB3 自己的输出（默认只在控制台/持久化到 SB3 的格式），而 `training_info.jsonl` 只由 `train_info` 字典经 `self._tracker.log_training_infos` 写入（[ppo.py:319-327](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L319-L327)；Tracker 的追加写在 [logging_utils.py:135-140](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L135-L140)）。想让衰减曲线进 jsonl，需要自己在 `train()` 里调一次 tracker（注意每次调用追加一行）。
</details>

### 4.3 注册与配置闭环：让 YAML 认识你的算法

#### 4.3.1 概念说明

写好类只是完成了一半，还差「让装配链找到它」。对照 u6-l2 的注册表全景，本模块聚焦其中两张的协作：

- **`AlgorithmRegistry`** 存你的**算法类**——`build_alg` 用它决定 `train()` 用谁的实现。
- **`WrapperRegistry`** 存**工厂函数**——`build_alg` 用它决定采样链路怎么组装。

两张表按**同一个 alg id** 各查一次（[training_utils.py:107](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L107) 与 [第 117 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L117)），所以自定义算法要**两行 `add` 都写**。注册的本质只是往类属性字典里塞一项（[registry.py:221-225](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L221-L225)、[第 244-246 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L244-L246)），同名覆盖不报警。

**时序是唯一纪律**：查表发生在 `OnPolicyTrainer` 构造函数内的 `_setup()`（[training_utils.py:149](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L149) 触发、[第 164 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L164) 调用 `build_alg`）——所以注册必须发生在构造 Trainer **之前**。官方入口脚本没有给用户留注册钩子，这就是我们需要一个自有 runner 的原因（不改源码原则下的标准做法）。

#### 4.3.2 核心流程

完整闭环与失败模式：

```
你自己的 runner 脚本
  ├─ ① AlgorithmRegistry.add("my_ppo", MyPPO)      ← 必须在 ③ 之前
  ├─ ② WrapperRegistry.add("my_ppo", wrap_onpolicy_alg)
  ├─ ③ OnPolicyTrainer(configs...)  → _setup → build_alg 双查表
  └─ ④ trainer.train_and_eval() → alg.learn(...) → MyPPO.train()
```

| 失败模式 | 触发位置 | 现象 |
|---|---|---|
| 忘了 ①（算法表） | [training_utils.py:107](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L107) | `NotImplementedError`（`KeyError` 被转抛，[registry.py:215-218](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L215-L218)） |
| 忘了 ②（包装表） | [training_utils.py:117](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L117) | 同样 `NotImplementedError`（[registry.py:238-241](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L238-L241)） |
| YAML 缺 `kl_div.coeff` | [training_utils.py:118-119](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L118-L119) | `KeyError: 'kl_div'` 或 `KeyError: 'coeff'` |
| alg id 含 `supervised` 子串且走官方入口分派 | [train_text_generation.py:37](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py#L37) | 误路由到 `SupervisedTrainer`，后续配置块缺失报 `KeyError` |
| 新超参名与 `__init__` 形参不一致 | [training_utils.py:111-116](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L111-L116) | `TypeError: __init__() got an unexpected keyword argument` |

#### 4.3.3 源码精读

**① 注册时机为什么卡得这么死。**

`OnPolicyTrainer.__init__` 的最后一行就是 `self._setup()`（[training_utils.py:149](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L149)），`_setup` 里 `build_alg` 在构造 `env` 之后立刻执行（[第 164-167 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L164-L167)）。注册放晚一步，异常就出现在 Trainer 构造那一行——fail-fast，好事，但要知道去哪补注册。

**② warm start 的边界：你的自定义状态不进 checkpoint。**

算法层的存取由 `OnPolicyWarmStartMixin` 负责，它只保存 KL 控制器状态（[warm_start.py:64-75](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py#L64-L75)）；存档时 `save_trainer_state` 调 `self._alg.get_state_dict()`（[第 147 行](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py#L147)），恢复时 `build_alg` 调 `alg.load_from_dict(alg_state)`（[training_utils.py:122](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L122)）。对 `MyPPO` 的直接推论：`_train_round` 不在保存范围里，**断点续训后衰减会从 round=1 重播**。修复办法见综合实践的进阶部分——这里有一个精妙的 MRO 细节：在 `MyPPO` 里写 `super().get_state_dict()` 时，查找会沿组合类的 MRO 继续走，`PPO` 和 SB3 基类都没定义这个方法，于是恰好命中 `OnPolicyWarmStartMixin`——也就是说这个 `super()` 调用只在被 `wrap_onpolicy_alg` 组合后才成立，而这正是 RL4LMs 使用它的唯一方式。

#### 4.3.4 代码实践：注册 + 配置 + 跑通

**实践目标**：把 4.2.4 的 `MyPPO` 接入装配链，用一份 `alg.id: my_ppo` 的合成任务 YAML 完整训练一次。

**操作步骤**：

1. 在 `my_experiments/` 下新建 runner 脚本 `run_my_ppo.py`：

   ```python
   # run_my_ppo.py —— 示例代码：注册自定义算法后走官方训练流程
   import os
   from argparse import ArgumentParser

   import yaml

   # ①② 注册必须发生在 OnPolicyTrainer 构造之前
   from my_ppo import MyPPO
   from rl4lms.envs.text_generation.alg_wrappers import wrap_onpolicy_alg
   from rl4lms.envs.text_generation.registry import (
       AlgorithmRegistry,
       WrapperRegistry,
   )

   AlgorithmRegistry.add("my_ppo", MyPPO)
   WrapperRegistry.add("my_ppo", wrap_onpolicy_alg)

   # ③④ 以下与官方入口 scripts/training/train_text_generation.py 等价
   from rl4lms.envs.text_generation.logging_utils import Tracker
   from rl4lms.envs.text_generation.training_utils import OnPolicyTrainer


   def main(config_path, project_name, experiment_name,
            base_path, entity_name, log_to_wandb):
       with open(config_path, "r") as fp:
           config = yaml.safe_load(fp)
       tracker = Tracker(base_path, config, project_name, experiment_name,
                         entity_name, log_to_wandb)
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


   if __name__ == "__main__":
       parser = ArgumentParser()
       parser.add_argument("--config_path", type=str)
       parser.add_argument("--project_name", type=str, default="rl4lm_exps")
       parser.add_argument("--experiment_name", type=str, default="my_ppo_exp")
       parser.add_argument("--entity_name", type=str, default=None)
       parser.add_argument("--base_path_to_store_results",
                           type=str, default=os.getcwd())
       parser.add_argument("--log_to_wandb", action="store_true")
       args = parser.parse_args()
       main(args.config_path, args.project_name, args.experiment_name,
            args.base_path_to_store_results, args.entity_name, args.log_to_wandb)
   ```

   说明：脚本目录会自动加入 `sys.path`，所以 `from my_ppo import MyPPO` 要求两个文件同目录；本 runner 直接构造 `OnPolicyTrainer`，没有 `supervised` 分派逻辑，天然避开 4.3.2 表中的路由陷阱。

2. 在 `my_experiments/` 下新建配置 `gpt2_myppo.yml`（以 [gpt2_ppo.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml) 为底稿，标注了所有改动）：

   ```yaml
   # gpt2_myppo.yml —— 示例配置：基于 gpt2_ppo.yml 修改
   tokenizer:
     model_name: gpt2
     padding_side: left
     truncation_side: left
     pad_token_as_eos_token: True

   reward_fn:
     id: increasing_numbers
     args:
       min_tokens: 20

   datapool:
     id: dummy_pool
     args:
       n_samples: 50
       prompt: ''

   env:
     n_envs: 4            # 练习用小配置（原配置为 10）
     args:
       max_prompt_length: 5
       max_episode_length: 20
       terminate_on_eos: True

   alg:
     id: my_ppo           # ← 指向你注册的 id
     args:
       n_steps: 64        # 一次迭代 = n_envs × n_steps = 256 个环境步
       batch_size: 32     # 必须整除 n_steps × n_envs
       verbose: 1
       learning_rate: 0.000001
       n_epochs: 5
       ent_coef: 0.001
       clip_range: 0.2        # 衰减起点（PPO 原生参数）
       clip_range_min: 0.05   # 衰减终点（MyPPO 新增）
       total_iterations: 20   # 与 train_evaluation.n_iters 对齐（MyPPO 新增）
     kl_div:
       coeff: 0.02
       target_kl: 2
     policy:
       id: causal_lm_actor_critic_policy
       args:
         model_name: gpt2
         apply_model_parallel: True
         generation_kwargs:
           do_sample: True
           max_new_tokens: 20  # 必须与 env 的 max_episode_length 对齐（u1-l3 纪律）

   train_evaluation:
     eval_batch_size: 256
     n_iters: 20          # 训练迭代数，与 total_iterations 一致
     eval_every: 5
     save_every: 20
     metrics:
       - id: increasing_numbers
         args:
           min_tokens: 20
   ```

   两个一致性约束务必自查：`total_iterations` 与 `n_iters` 对齐（否则衰减终点对不上）；`max_new_tokens` 与 `max_episode_length` 对齐（否则稀疏奖励收不到分）。CPU 机器无需改 `apply_model_parallel`——模型并行的整个分支被 `torch.cuda.is_available()` 守卫（[causal_policy.py:82-94](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L82-L94)），无 GPU 时自动跳过。

3. 从仓库根目录启动训练：

   ```bash
   python my_experiments/run_my_ppo.py \
     --config_path my_experiments/gpt2_myppo.yml \
     --base_path_to_store_results my_experiments/results
   ```

4. 训练结束后到 `my_experiments/results/rl4lm_exps/my_ppo_exp/` 检查产物（目录结构见 u6-l3）：打开 `rollout_info.jsonl` 看 `rollout_info/ep_rew`；回看控制台里每个迭代的 `[MyPPO] round=… clip=…` 行。

**需要观察的现象**：

- 训练前是否顺利通过装配（没有 `NotImplementedError`、`KeyError`、`TypeError`）。
- 每个迭代的 `[MyPPO]` 行：`clip` 是否从约 0.19 逐迭代线性降到 0.05；`sb3_progress` 是否恒为 0.00。
- `rollout_info.jsonl` 中 `rollout_info/ep_rew` 的走势；`training_info.jsonl` 中 `ppo/` 前缀键（来自父类 PPO）是否正常写入。

**预期结果**：装配一次通过；\(T=20\) 时 clip 依次约为 0.1925、0.1850、…、0.0500（首尾与中间几个值即可核对线性）；`ep_rew` 在 20 个迭代内整体上升（合成任务奖励较容易涨，具体数值待本地验证）。若把 `total_iterations` 故意改成 200 再跑 3 个迭代，可观察到 clip 几乎不动——用它反向确认公式的 `t/T` 在起作用。

#### 4.3.5 小练习与答案

**练习 1**：注册代码放在 `trainer.train_and_eval()` 之前、`OnPolicyTrainer(...)` 之后，行不行？

<details><summary>参考答案</summary>

不行。查表发生在 `OnPolicyTrainer` 构造函数触发的 `_setup()` → `build_alg()`（[training_utils.py:149](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L149)），构造完 Trainer 再注册已经晚了，会当场抛 `NotImplementedError`。
</details>

**练习 2**：如果你想让 `training_info.jsonl` 里也留下衰减轨迹，最小改动是什么？有什么副作用？

<details><summary>参考答案</summary>

在 `MyPPO.train()` 里调 `self._tracker.log_training_infos({"my_ppo/clip_range": current_clip})`。副作用：`log_training_infos` 每调用一次就追加一行（[logging_utils.py:135-140](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L135-L140)），而父类 `PPO.train()` 已经写过一行，于是每个迭代会有两行 jsonl——画曲线前需要按行结构区分。
</details>

**练习 3**：断点续训（u6-l3 的流程）后，`MyPPO` 的衰减从哪里继续？为什么？

<details><summary>参考答案</summary>

默认从 round=1 重新开始衰减。因为算法层 checkpoint 只保存 `kl_controller_state`（[warm_start.py:64-70](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py#L64-L70)），`_train_round` 是你的私有状态、不在其中；重启进程后它从 0 重新计数，衰减曲线会「重播」。修复方案见综合实践的进阶任务。
</details>

## 5. 综合实践

**任务**：把本讲三块内容串成一个可复现的小实验——「MyPPO 全链路」，并完成一次进阶改造。

**基础部分**（若你已按 4.2.4、4.3.4 建好三个文件，这里只是收口）：

1. 自查清单（全部打勾才算闭环）：
   - [ ] `MyPPO` 只覆写了 `__init__` 与 `train()`，没有碰任何采样代码；
   - [ ] 两行 `Registry.add` 在 runner 里位于 `OnPolicyTrainer(...)` 之前；
   - [ ] YAML 里 `alg.id: my_ppo`、`total_iterations` = `n_iters`、`max_new_tokens` = `max_episode_length`；
   - [ ] 训练跑完，结果目录里有 `rollout_info.jsonl`、`training_info.jsonl`、指标文件与最终模型（八类工件清单见 u6-l3）。
2. 用一张表记录 `round → clip` 的实测值，与公式 \(\epsilon_t=\epsilon_{\min}+(\epsilon_0-\epsilon_{\min})(1-t/T)\) 的理论值逐行对照。
3. 可选对比实验：把 `alg.id` 换回 `ppo`（其余不动）再跑一次相同迭代数，对比两份 `rollout_info.jsonl` 的 `ep_rew` 曲线，用两三句话说明「训练后期收紧信任域」对这条合成任务曲线的影响（结果待本地验证，不预设结论）。

**进阶部分：让衰减进度随断点续训恢复。**

给 `MyPPO` 追加两个方法（示例代码）：

```python
    def get_state_dict(self):
        # super() 沿组合类的 MRO 命中 OnPolicyWarmStartMixin（保存 KL 控制器）
        state = super().get_state_dict()
        state["my_ppo_state"] = {"train_round": self._train_round}
        return state

    def load_from_dict(self, state_dict=None):
        super().load_from_dict(state_dict)  # 先恢复 KL 控制器
        if state_dict is not None and "my_ppo_state" in state_dict:
            self._train_round = state_dict["my_ppo_state"]["train_round"]
```

验证方式：把 `save_every` 调小（如 3），跑到中途中断，再用同一 `base_path`/`experiment_name` 重启，观察 `[MyPPO]` 行的 `round` 是否从断点附近继续而非从 1 重来（断点续训本身存在 off-by-one 重复训练边界，见 u6-l3，预期现象待本地验证）。同时提醒自己：这两个 override 之所以能工作，是因为 `wrap_onpolicy_alg` 组合出的类里 MRO 把 `OnPolicyWarmStartMixin` 排在你的类之后——`super()` 的语义取决于「组合之后的类」，而不是 `MyPPO` 单独存在时的继承链。

## 6. 本讲小结

- RL4LMs 的算法扩展契约极小：**只需继承 `OnPolicyAlgorithm`（最省事的做法是继承现成的 PPO/A2C/TRPO）并实现 `train()`**——SB3 基类唯一的抽象方法就是 `train()`，而采样链路被 `wrap_onpolicy_alg` 组合类的类体整体覆写，评估与 rollout 日志也都不归算法管。
- `build_alg` 以同一个 alg id 协作查询 `AlgorithmRegistry`（存算法类）与 `WrapperRegistry`（存工厂函数），并把 YAML `alg.args` 的全部键值原样合并为算法构造参数——这既是「新超参只需声明形参」的便利，也是「参数名拼错立刻 `TypeError`」的来源。
- 一个必须记住的坑：RL4LMs 每个迭代调用一次 `learn(n_envs×n_steps)` 且进度计数随之清零，`train()` 里读到的 `_current_progress_remaining` 恒为 0——**跨迭代的进度类逻辑要在 `train()` 里自己记账**，官方 schedule 机制在这里会退化为常数。
- 闭环的时序纪律：注册必须发生在 `OnPolicyTrainer` 构造之前；官方入口没有注册钩子，自有 runner（≈30 行）是「不改源码」约束下的标准接入方式。
- 算法层 checkpoint 只保存 KL 控制器状态，你的私有训练状态默认会丢——要跨断点续训就覆写 `get_state_dict`/`load_from_dict`，并理解 `super()` 在动态组合类 MRO 下的解析去向。

## 7. 下一步学习建议

- **u7-l3（定制 LM Actor-Critic 策略）**：本改动只动了「怎么用数据更新」；下一讲换一层——在不动 rollout 契约的前提下替换 critic 架构（value head），你会看到策略层的扩展点与算法层的扩展点如何正交组合。
- **u7-l6（架构复盘）**：拿本讲的 MyPPO 当素材，画出「YAML → 组件装配 → rollout → train → 评估 → 保存」全图，并思考若要加入 DPO 这类「不用 rollout 采样、只用偏好对」的算法，`wrap_onpolicy_alg` 代劳的哪些环节会失效、哪些层可以直接复用。
- 若想系统理解 SB3 侧的约定，建议对照阅读 SB3 1.5.1a5 的 `OnPolicyAlgorithm.learn`（`while self.num_timesteps < total_timesteps` 循环里 `collect_rollouts` 与 `train` 的衔接），以及 `get_schedule_fn` 的实现——本讲的「进度恒为 0」结论就是从这两处加上 [training_utils.py:205](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L205) 的调用方式推导出来的。
