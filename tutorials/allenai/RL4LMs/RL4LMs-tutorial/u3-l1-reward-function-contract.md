# 奖励函数契约：从逐步打分到稀疏奖励

## 1. 本讲目标

学完本讲，你应该能够：

1. **默写奖励函数的五个输入**：`prev_obs`、`action`、`current_obs`、`done`、`meta_info`，并说出每一项在 `TextGenEnv.step()` 里的来源。
2. **分清两件事**：「环境每一步都会调用奖励函数」是环境的行为；「中间步返回 0、只在回合结束时打分」是奖励函数自己的选择——后者就是本讲标题里的"稀疏奖励"。
3. **精读两个合成奖励**：`RewardIncreasingNumbers` 与 `RewardSentencesWithDates` 的完整算法，包括那个防止"短序列作弊"的归一化分母。
4. **独立实现并注册一个自定义奖励**：实现一个"数字字符占比"奖励，通过 `RewardFunctionRegistry.add()` 注册为 `my_digit_ratio`，并接入你在 u2-l2 构造过的环境里单测它。

本讲是第 3 单元（奖励函数与评估指标）的地基：第 1 单元说过，RL4LMs 的四大可插拔构建块里，**奖励函数是唯一直接决定"优化方向"的那一块**——指标只用来监控，而奖励决定梯度往哪里走。

## 2. 前置知识

### 2.1 强化学习中的奖励：一个"考试官"的比喻

在强化学习里，奖励（reward）是环境对动作的即时打分。你可以把奖励函数想象成一位考试官：

- 每当你（策略）做完一道小题（一个动作），考试官立刻给出一个分数；
- 整场考试（一个 episode，即一次完整文本生成）的得分会被累计起来；
- 算法（PPO/A2C/TRPO/NLPO）的目标就是调整做题策略，让长期总分最高。

对应到 RL4LMs（u1-l1 已建立的认知）：状态 = prompt + 已生成前缀，动作 = 一个 token id，一次完整生成 = 一个 episode。**考试官评什么，模型就学什么**——这就是为什么奖励函数的设计如此重要，也是为什么本讲要花一整讲把它的"契约"（contract，即调用方与实现方约定好的接口）彻底搞清楚。

### 2.2 稀疏奖励 vs 逐步（密集）奖励

- **逐步奖励（dense / step reward）**：每一步都有非零反馈。比如"每生成一个 token 都检查它是不是数字，是就 +0.1"。反馈密集，学习信号多。
- **稀疏奖励（sparse reward）**：绝大部分步的奖励是 0，只在 episode 结束（`done=True`）时对整段生成打一次分。反馈稀疏，学习信号集中但"晚"。

文本生成任务天然适合稀疏奖励：ROUGE、BLEU、METEOR 这些 NLG 指标都需要**一段完整的句子**才有意义——一个孤零零的 token 是算不出 BLEU 的。所以你会看到本仓库几乎所有内置奖励都是稀疏的。但要记住：**契约本身完全支持逐步奖励**，只是内置实现没有这么做（唯一的例外是 KL 惩罚，它由算法层逐一步计算，见 4.2.1 末尾的预告）。

### 2.3 Python 侧的三个基础概念

本讲源码大量依赖这三个 Python 机制，不熟悉的读者先补课：

1. **可调用对象**：定义了 `__call__` 方法的类，实例可以像函数一样调用：`reward_fn(prev, action, cur, done, meta)`。RL4LMs 的奖励函数全部走这条路，而不是传函数本身——类还能带构造参数（如 `min_tokens`)。
2. **抽象基类（ABC）**：`class RewardFunction(ABC)` 内用 `@abstractclassmethod` 标记 `__call__`，意思是"子类必须实现它"。直接实例化会触发 `TypeError`。
3. **鸭子类型（duck typing）**：Python 不在运行时检查"你到底是不是 `RewardFunction` 的子类"，只关心"你能不能按那个样子被调用"。本讲末尾你会发现一个内置奖励根本没继承基类却照常工作——这是理解本仓库工程风格的关键一课。

### 2.4 与前两讲的衔接

- u2-l2 讲过 `TextGenEnv.step()` 的整体流程（观测更新 → done 判定 → 打分 → 组装 info）；本讲聚焦其中"打分"这一步。
- u2-l3 讲过 `Observation` 的字段与增量更新；本讲你要记住奖励函数最常用的三个字段：`context_text`（已生成的文本）、`target_or_reference_texts`（参考答案）、`meta_info`（样本附加信息）。

## 3. 本讲源码地图

| 文件 | 本讲中的角色 |
| --- | --- |
| `rl4lms/envs/text_generation/reward.py` | 奖励基类 `RewardFunction` / `BatchedRewardFunction` 与全部内置奖励函数 |
| `rl4lms/envs/text_generation/test_reward.py` | 两个合成奖励（本讲精读主体），虽叫 test 却是注册在案的正式组件 |
| `rl4lms/envs/text_generation/env.py` | 奖励函数的唯一调用点 `step()`；本讲读它的打分分支 |
| `rl4lms/envs/text_generation/observation.py` | 奖励函数读取的状态快照 `Observation` |
| `rl4lms/envs/text_generation/registry.py` | `RewardFunctionRegistry`：字符串 id → 奖励类的注册表 |
| `rl4lms/envs/text_generation/training_utils.py` | `build_reward_fn()`：YAML 配置 → 奖励实例的装配入口 |
| `scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml` | 合成任务「生成递增数字」的奖励配置 |
| `scripts/training/task_configs/synthetic_generate_dates/gpt2_ppo.yml` | 合成任务「生成日期」的奖励配置 |
| `rl4lms/envs/text_generation/test_datapool.py` | `dummy_pool`（实践任务要用来构造环境） |

> 提示：`test_reward.py` 和 `test_datapool.py` 的文件名带 "test"，但它们**不是单元测试**，而是注册在 `RewardFunctionRegistry` 与 `DataPoolRegistry` 里的正式组件（详见 4.3.3）。判断"什么能用于训练"，请以 `registry.py` 为准，不要以文件名为准。

## 4. 核心概念与源码讲解

### 4.1 奖励基类与调用契约

#### 4.1.1 概念说明

奖励函数是 RL4LMs 四大可插拔构建块之一（数据池、奖励函数、指标、策略）。它要回答的唯一问题是：**"刚发生的这一步转移有多好？"**

所谓"契约"，就是调用方（`TextGenEnv`）与实现方（你的奖励类）之间的接口约定：

- 调用方承诺：每执行一步 `step()`，就恰好调用你一次，并按固定顺序传给你五个参数；
- 实现方承诺：返回一个 `float` 标量分数。

这个契约由一个抽象基类"书面"固定下来。之所以要专门讲契约，是因为**你以后写的每一个奖励（包括本讲实践里的 `my_digit_ratio`）都只需要对齐这一个接口**，完全不用关心是谁在调用你、训练循环长什么样——这正是 RL4LMs 可插拔设计的收益。

#### 4.1.2 核心流程

一次 `step()` 中奖励函数被调用的时序：

```text
TextGenEnv.step(action)
    │
    ├─ 1. time_step += 1
    ├─ 2. 记下 previous_obs（step 之前的 Observation 快照）
    ├─ 3. current_obs = previous_obs.update(action, tokenizer)   ← 追加 token，得到新观测
    ├─ 4. done = (动作是 EOS 且 terminate_on_eos) or (到达步数上限)
    ├─ 5. 【调用点】reward = reward_fn(previous_obs, action,
    │                                   current_obs, done,
    │                                   current_obs.meta_info)
    └─ 6. 组装 info 字典，返回 (obs_dict, reward, done, info)
```

五个参数的完整对照表：

| 位置 | 参数 | 类型 | 来自哪里 | 典型用途 |
| --- | --- | --- | --- | --- |
| 1 | `prev_obs` | `Observation` | 执行动作前的状态快照 | 计算转移型奖励：对比前后文本的变化 |
| 2 | `action` | `int` | 本步选出的 token id | 检查"这个 token 本身"的性质（逐步奖励常用） |
| 3 | `current_obs`（基类文档里叫 `next_observation`） | `Observation` | 执行动作后的新状态 | **done 时从这里拿整段生成文本和参考答案** |
| 4 | `done` | `bool` | EOS 或步数上限触发 | 决定"现在打分还是返回 0"（稀疏奖励的关键开关） |
| 5 | `meta_info` | `Dict[str, Any]` | 当前样本的 `meta_data` 字段 | 携带任务附加信息（如 ToTTo 的表格数据） |

三个容易踩的坑，先打预防针：

- **参数名不一致**：基类文档把第 1、3 个参数叫 `current_observation` / `next_observation`，而 `test_reward.py` 里叫 `prev_observation` / `current_observation`。这没有问题——`env.step()` 按位置传参，名字只是文档。
- **奖励函数看不到 info**：`info` 字典是环境返回给上层训练器的，奖励函数的输入里没有它；但 `Observation` 的字段是 info 的超集，所以奖励并不缺信息。
- **每一步都会被调用**：即使 `done=False`，你的函数也会被调用一次。返回 0 是你自己的选择，不是环境替你跳过。

#### 4.1.3 源码精读

先看契约的"书面文件"——奖励基类：

> [rl4lms/envs/text_generation/reward.py:23-45](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L23-L45)
> `RewardFunction(ABC)` 定义了唯一的抽象方法 `__call__`：五个输入（前观测、动作、新观测、done、meta_info），返回一个 float。docstring 里 \( s \xrightarrow{a} s' \) 的记法正是 MDP 的转移三元组。

再看调用方——环境的打分分支：

> [rl4lms/envs/text_generation/env.py:119-132](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L119-L132)
> `step()` 的奖励分支：普通 `RewardFunction` 在这里按位置传入五个实参被调用；若它是 `BatchedRewardFunction`，则本步先占位 `-inf`（批式奖励要等 rollout 阶段整批计算后回填，预告见 4.2.3 与 u3-l2）。另注意 `reward_function is None` 时返回 `None`——一个留给手工测试的逃生口。

reward 计算依赖的前置条件在同函数更早处敲定：

> [rl4lms/envs/text_generation/env.py:104-116](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L104-L116)
> `step()` 先备份 `previous_obs`，再调 `Observation.update()` 生成新观测，最后判定 `done`：动作是 EOS（且 `terminate_on_eos` 开启）或步数到达 `max_episode_length`。这一段决定了奖励函数收到的三个观测参数分别是什么。

奖励函数读什么？关键是 `Observation` 的几个文本字段：

> [rl4lms/envs/text_generation/observation.py:13-35](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py#L13-L35)
> `Observation` 数据类的全部字段。奖励函数最常用的是三个文本字段：`context_text`（L23，已生成的文本，done 时即整段输出）、`target_or_reference_texts`（L25，参考答案列表）、`meta_info`（L35，样本附加信息）。

`meta_info` 的源头可以一路追到数据层（这回答了"第五个参数从哪来"）：

> [rl4lms/data_pools/text_generation_pool.py:8-12](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/text_generation_pool.py#L8-L12)
> `Sample` 数据类的第 4 个字段 `meta_data`，默认 `None`。

> [rl4lms/envs/text_generation/observation.py:120-177](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py#L120-L177)
> `init_from_sample()` 把 `sample.meta_data` 存进观测的 `meta_info` 字段（u2-l3 精读过此函数）。此后 `env.step()` 每次都把它原样传给奖励函数。

最后是从 YAML 到实例的装配链（u1-l3 讲过"id 查注册表、args 实例化"模式，这里看到它在奖励上的具体形态）：

> [rl4lms/envs/text_generation/training_utils.py:46-49](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L46-L49)
> `build_reward_fn()`：拿配置里的 `reward_fn.id` 查 `RewardFunctionRegistry`，把 `reward_fn.args` 原样作为关键字参数传给类的构造函数。

> [rl4lms/envs/text_generation/registry.py:138-146](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L138-L146)
> `RewardFunctionRegistry.get()` 完成实例化（`reward_cls(**kwargs)`）；`add()` 则是注册一个新类的入口——**本讲实践任务正是靠这个 `add` 把你的自定义奖励接入体系**。

#### 4.1.4 代码实践：20 行脚本体验契约

**实践目标**：不启动任何训练、不构造环境，直接以"手工 Observation"的方式调用奖励函数，亲眼确认契约的五个输入怎么用。这种"绕过中间层直连组件"的测试手法，作者自己在 `reward.py` 的 `__main__` 演示里就在用（见下面的引用）。

> [rl4lms/envs/text_generation/reward.py:662-694](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L662-L694)
> `reward.py` 自带的 `__main__` 演示：手工构造一个只填了 `context_text`（第 6 个位置参数）和 `references`（第 7 个）的 `Observation`，然后逐个实例化奖励类并调用。注意它依赖 `load_metric` 下载指标脚本，首次运行需要网络。

下面的示例代码改用两个合成奖励（零外部依赖），核心手法与作者的演示完全一致：

```python
# 示例代码：probe_contract.py —— 手工构造 Observation，直接调用奖励函数
from rl4lms.envs.text_generation.observation import Observation
from rl4lms.envs.text_generation.test_reward import (
    RewardIncreasingNumbers,
    RewardSentencesWithDates,
)

# Observation 有 11 个字段；这里只填奖励关心的两个：
# 第 6 个位置参数是 context_text（"生成文本"），第 7 个是 target_or_reference_texts
obs = Observation(
    None, None, "some prompt",      # prompt 侧的三个字段（本实践用不到）
    None, None,                      # context 张量与 attention mask（用不到）
    "1 2 3 4 5",                     # context_text：假装模型生成了这句
    ["1 2 3 4 5 6 7 8 9 10 11"],     # target_or_reference_texts
    None, None, None, None,          # input 张量、action_history、meta_info
)

r1 = RewardIncreasingNumbers(min_tokens=20)
print("done=True  ->", r1(None, None, obs, True, None))   # 前两个观测参数本实践用不到，传 None
print("done=False ->", r1(None, None, obs, False, None))

r2 = RewardSentencesWithDates()
print("date hit?  ->", r2(None, None, obs, True, None))
```

**操作步骤**：

1. 确认已按 u1-l1 的方式 `pip install -e .` 安装好环境；
2. 把上面的示例代码保存为 `probe_contract.py`（放在仓库外你自己的练习目录均可，能 `import rl4lms` 即可）；
3. 运行 `python probe_contract.py`。

**需要观察的现象**：同一个 `obs`、同一个奖励实例，`done=True` 与 `done=False` 的返回值不同；前三个观测参数传 `None` 也没报错。

**预期结果**（基于源码逻辑推演，请以本地输出为准，**待本地验证**）：

- `done=True -> 0.5`（5 个数字全递增，归一化分母取 `min_tokens/2 = 10`，即 \( 5/10 \)，4.3 节会算清楚）；
- `done=False -> 0`（稀疏奖励：没结束时一律 0 分）；
- `date hit? -> 0`（"1 2 3 4 5" 里没有 `YYYY-MM-DD` 形式的日期）。

#### 4.1.5 小练习与答案

**练习 1**：直接执行 `RewardFunction()` 会发生什么？执行 `RewardSentencesWithDates()` 呢？

**答案**：前者抛 `TypeError`——`RewardFunction` 继承自 `ABC` 且 `__call__` 被标记为抽象方法，抽象类不能实例化。后者正常实例化——因为 `RewardSentencesWithDates` 压根没有继承 `RewardFunction`（见 4.3.3），Python 的鸭子类型让注册表照收不误。这一对比说明：**基类是文档性契约，不是运行时的警察**。

**练习 2**：第五个参数 `meta_info` 里的数据，最早可以追溯到哪个类？

**答案**：`Sample.meta_data`（`text_generation_pool.py:12`，默认 `None`）。路径是：`Sample.meta_data` →（`env.reset()` 调 `Observation.init_from_sample`）→ `Observation.meta_info` →（`env.step()` 调用奖励时）→ 奖励函数的第 5 个参数。

**练习 3**：奖励函数想同时拿到"生成文本"和"参考答案"，分别读观测的哪个字段？

**答案**：读第 3 个参数（`current_observation`，即 done 时的新观测）：生成文本 = `current_observation.context_text`，参考答案 = `current_observation.target_or_reference_texts`。`prev_obs` 主要用于转移型/逐步奖励，见 4.2。

### 4.2 稀疏 vs 逐步奖励

#### 4.2.1 概念说明

把 2.2 节的直觉落地成代码形态。本仓库里**每个稀疏奖励都是同一个模板**：

```python
# 伪代码：稀疏奖励模板
def __call__(self, prev, action, current, done, meta_info):
    if done:                          # 回合结束才打分
        score = 对整段文本打分(current.context_text, current.target_or_reference_texts)
        return score
    return 0                          # 中间步一律 0
```

为什么 LM 微调几乎全用稀疏奖励？三个原因：

1. **指标需要完整句子**：BLEU/ROUGE/METEOR 对一个 token 无从下手；
2. **逐步打"质量分"很难定义**：中间任何一个 token 都谈不上"这段翻译好不好"；
3. **稀疏并不妨碍学习**：PPO/A2C 的优势估计会沿着 episode 把 done 步的大额奖励"往回传"（第 5 单元会看到 GAE 的具体实现），所以只有终局分数也足够产生梯度。

但契约完全支持逐步奖励——你的函数**每一步都会被调用**，只要不写 `if done`，每一步就都能返回非零分数。什么时候值得这么做？比如：

- **长度惩罚**：每步 `-0.01`，抑制废话；
- **重复惩罚**：每步检查新 token 是否与历史重复；
- **过程引导**：合成任务里教模型"每写一个数字就有小奖"。

最后是两个重要的"例外预告"，帮你建立全局感（本讲不展开，但不希望读者形成"所有奖励都稀疏"的错误印象）：

- **KL 惩罚是逐步的**：训练时每一步的总奖励 = 任务奖励 + \(-\text{kl\_coeff} \cdot (\log \pi - \log \pi_{\text{ref}})\)。这一项不在 `reward.py` 里，而是由 rollout 主链路（`alg_wrappers.py`）在每步计算的，属于算法层——第 5 单元（u5-l1、u5-l2）精读。
- **批式奖励是稀疏的"批量版"**：`BatchedRewardFunction` 同样只对 done 的样本打分，只是攒够一批一起算（为了用 GPU 批量推理），机制见 4.2.3。

#### 4.2.2 核心流程

稀疏奖励在环境与训练器之间的完整数据流：

```text
episode 内每一步:
    env.step(action)
        └─ reward_fn(prev, action, cur, done=False, meta) → 0
                ↓
    rollout buffer 收到 (obs, action, reward=0, done=False)

episode 最后一步 (EOS 或步数上限):
    env.step(action)
        └─ reward_fn(prev, action, cur, done=True, meta) → 整段文本的质量分
                ↓
    rollout buffer 收到 (obs, action, reward=质量分, done=True)

之后:
    GAE / 优势估计把终局大分沿时间往回折算 → 每一步都间接获得学习信号
    （ep_rew 的含义：一次 episode 的任务奖励总和——对稀疏奖励来说
      就等于终局那一次打分，这正是 u1-l3 里你观察的曲线）
```

辨别口诀：**"中间步返回 0"是奖励函数写的，不是环境跳过了调用。**环境永远每步调用一次。

#### 4.2.3 源码精读

先看最标准的稀疏指标奖励 `MeteorRewardFunction`——它就是 4.2.1 模板的一个直接实例：

> [rl4lms/envs/text_generation/reward.py:126-160](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L126-L160)
> 构造时建好 METEOR 指标并可选地加载一个"塑形函数"；`__call__` 里 L148 `if done:` 之后，从**新观测**取 `target_or_reference_texts` 与 `context_text` 算 METEOR，取出句子级分数（`metric_dict["lexical/meteor"][1]`），若有塑形函数则叠加其分数，最后 L160 对所有非 done 步统一 `return 0`。

这里必须澄清一个容易望文生义的术语——`shaping_fn`（塑形函数）：

> [rl4lms/envs/text_generation/reward.py:71-95](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L71-L95)
> `CommonGenPenaltyShapingFunction`：虽然名字带"shaping"（教科书里 reward shaping 常指给中间步加密集信号），但它的实现**同样只在 `done` 时生效**（L80 `if done:`，L95 `return 0`）——检查生成文本是否"抄了 prompt 的概念词或任务措辞"，是则 `-1`。在本仓库语境里，塑形函数的含义是"在主奖励上叠加的辅助惩罚项"，而不是"逐 步引导"。真正的逐步奖励目前只能自己动手写（本讲综合实践就是例子）。

塑形函数怎么挂进主奖励？答案藏在构造函数里：`shaping_fn` 参数传的是**注册表 id 字符串**（如 `common_gen_repeat_penalty`），构造时用 `RewardFunctionRegistry.get(shaping_fn, {})` 现查现实例化（[reward.py:130-136](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L130-L136)）。这个"奖励组合奖励"的套路属于下一讲（u3-l2）的主题，此处先记住模式即可。

再看稀疏奖励的"批量版"契约：

> [rl4lms/envs/text_generation/reward.py:48-65](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L48-L65)
> `BatchedRewardFunction` 也是抽象基类，但签名换成批式：`prompt_texts`、`gen_texts`、`ref_texts`、`dones`、`meta_infos` 五个**列表**，返回分数列表。同样只对 done 的样本真正打分——稀疏本质不变，变的是"一批一起算"。

批式奖励在环境一侧的表现是个值得玩味的细节：

> [rl4lms/envs/text_generation/env.py:131-132](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L131-L132)
> 环境遇到批式奖励时不打分，直接占位 `reward = -inf`，注释写明"稍后会被覆盖"。真正的分数由 rollout 主链路在收集完一批生成文本后调用批式奖励统一回填（u5-l1 精读回填位置）。顺带一提：文件顶部 `from cmath import inf` 用的是复数库的 `inf`——行为等同 `math.inf`，纯属源码的小怪癖，不影响运行。

#### 4.2.4 代码实践：亲眼看"中间步恒为 0"

**实践目标**：把稀疏奖励接进真实环境，打印整条奖励序列，验证"除了 done 那一步，其余全为 0"。

**操作步骤**：

1. 在你能 `import rl4lms` 的目录创建 `probe_sparse.py`，内容如下（示例代码）：

```python
# 示例代码：probe_sparse.py —— 在真实环境里观察稀疏奖励序列
from transformers import AutoTokenizer
from rl4lms.data_pools.text_generation_pool import Sample
from rl4lms.envs.text_generation.env import TextGenEnv
from rl4lms.envs.text_generation.test_reward import RewardIncreasingNumbers

tokenizer = AutoTokenizer.from_pretrained("gpt2")  # pad 借用 EOS：env 构造时自动处理（env.py:94-97）

samples = [(Sample(id="0", prompt_or_input_text="1", references=[]), 1.0)]
env = TextGenEnv(
    tokenizer,
    RewardIncreasingNumbers(min_tokens=20),   # 内置稀疏奖励
    samples,
    max_episode_length=11,    # 故意设成与动作数一致：最后一步靠步数上限终止
    max_prompt_length=5,
    terminate_on_eos=True,
)
env.reset()

# 固定喂入 11 个严格递增的数字 token（u2-l2 的手工 step 手法）
actions = tokenizer.encode("2 3 4 5 6 7 8 9 10 11 12")
for step, action in enumerate(actions, start=1):
    obs, reward, done, info = env.step(action)
    print(f"step={step:2d}  reward={reward}  done={done}  output={info['output']!r}")
    if done:
        break
```

2. 运行 `python probe_sparse.py`。

**需要观察的现象**：前 10 行的 `reward` 应全为 `0` 且 `done=False`；`output` 逐步变长（这就是 u2-l3 讲的"动作即 token"）；最后一行 `done=True` 时 `reward` 一次跳到非零。

**预期结果**（基于源码逻辑推演，**待本地验证**）：第 11 步因 `time_step == max_episode_length` 触发 done（u2-l2 讲过的两种终止条件之一）；此时 `context_text = "2 3 4 5 6 7 8 9 10 11 12"`，11 个 token 全是数字且严格递增，`min_tokens=20`，按 4.3 节的公式 reward = \( 11 / \max(11, 10) = 1.0 \)。

3. （选做）把 `RewardIncreasingNumbers(min_tokens=20)` 换成 `RewardSentencesWithDates()`，把动作序列换成 `tokenizer.encode("today is 2023-05-14 and tomorrow")`，观察 done 步 reward 是否变成 1。

#### 4.2.5 小练习与答案

**练习 1**：「中间步 reward=0」是环境决定的还是奖励函数决定的？用一句话+一处源码证明。

**答案**：奖励函数决定的。环境每步都调用奖励函数（[env.py:119-130](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L119-L130) 没有任何 `if done` 的跳过逻辑），是 `MeteorRewardFunction.__call__` 末尾的 `return 0`（[reward.py:160](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L160)）让中间步归零。

**练习 2**：想实现"每生成一个 token 就扣 0.01"的长度惩罚，最小实现是什么？

**答案**：写一个不判断 `done` 的 `__call__`，无条件 `return -0.01`（示例代码）：

```python
class LengthPenalty(RewardFunction):
    def __call__(self, prev, action, current, done, meta_info=None):
        return -0.01   # 每步都打分：这就是逐步（密集）奖励
```

它天然与前两个观测参数无关；若想"EOS 之后不再扣分"，可以加 `if done: return 0.0`。

**练习 3**：`env.step()` 遇到 `BatchedRewardFunction` 时为什么返回 `-inf` 而不是 `0`？

**答案**：占位。批式奖励必须攒齐一批生成文本才能整批打分（为了 GPU 批量推理的效率），所以环境先用 `-inf` 占位，等 rollout 阶段拿到批式分数后统一回填——用 `-inf` 而非 `0` 是为了让占位值与合法分数明显区分开。回填机制的完整追踪在 u3-l2 与 u5-l1。

### 4.3 两个合成奖励精读

#### 4.3.1 概念说明

合成任务（synthetic task）是 RL4LMs 专门准备的"零数据成本教学案例"：不需要下载任何数据集（`dummy_pool` 凭空造样本），奖励逻辑一眼能看懂。u1-l3 你已经用 `increasing_numbers` 跑通过第一次训练，本讲把这两个奖励的源码彻底读透：

- **`RewardIncreasingNumbers`**（id: `increasing_numbers`）：奖励模型生成"一串递增的数字"。核心是"最长严格递增前缀计数 + 一个防作弊的归一化分母"，是学习"如何把一个任务目标翻译成分数"的绝佳范例。
- **`RewardSentencesWithDates`**（id: `sentences_with_dates`）：奖励模型生成包含 ISO 日期（`YYYY-MM-DD`）的句子。二值奖励（0/1），一个正则就完事，顺便暴露了本仓库三个有意思的工程细节（见 4.3.3 末尾）。

为什么先读合成奖励而不是 ROUGE 奖励？因为它们**没有外部依赖、逻辑自包含**，能把注意力全部留给"契约如何被实现"这件事本身。

#### 4.3.2 核心流程

`RewardIncreasingNumbers` 的打分算法分四步：

```text
输入: gen_text（done 时的整段生成文本）, min_tokens（构造参数）
 1. gen_tokens = gen_text.split()            —— 按空白切词
 2. 从中筛出"能被 float() 解析"的 token → number_tokens
 3. 从 number_tokens[0] 开始数"最长严格递增链长度"sorted_count：
      遇到第一个 不大于 前一个数字的 token 就 break（贪心、不回头）
 4. reward = sorted_count / max(len(gen_tokens), min_tokens/2)
```

写成公式：

\[ r = \frac{\text{sorted\_count}}{\max\left(\text{len(gen\_tokens)},\ \text{min\_tokens}/2\right)} \]

**分母为什么这么设计？** 如果直接用 \(\text{len}\)，那么模型生成"1 2 3"这样 3 个递增数字就满分了——学到的最优策略是"生成最短的递增序列"，明显作弊。把分母抬到至少 \(\text{min\_tokens}/2\)（`gpt2_ppo.yml` 里 `min_tokens: 20`，即至少 10），短文本即使数字全递增也拿不满：生成长度不足门槛一半时，分数被压低。`min_tokens` 因此同时承担了"满分长度门槛"的角色。

几个具体算例（`min_tokens=20`，分母下限 10）：

| gen_text | len(gen_tokens) | sorted_count | 分母 max(len, 10) | reward |
| --- | --- | --- | --- | --- |
| `"1 2 3 4 5 6 7 8 9 10 11"` | 11 | 11（全递增） | 11 | 1.0 |
| `"1 2 3 4 5"` | 5 | 5 | 10 | 0.5 |
| `"5 3 9 1"` | 4 | 1（5→3 即断） | 10 | 0.1 |
| `"hello world"` | 2 | —（无数字，直接 0） | — | 0 |

注意第 3 行：即使后面还有"3 9"这样递增的片段也不回头统计——算法只看**从第一个数字开始的**递增链。

`RewardSentencesWithDates` 则简单得多：

```text
输入: gen_text
 若 gen_text 匹配正则 \d{4}-\d{2}-\d{2}（形如 2023-05-14）→ reward = 1
 否则 → reward = 0
（同样只在 done 时执行；中间步 0）
```

#### 4.3.3 源码精读

**第一段：类定义与数字判定**

> [rl4lms/envs/text_generation/test_reward.py:8-20](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_reward.py#L8-L20)
> `RewardIncreasingNumbers` 继承 `RewardFunction`（注意与 4.3.3 末尾的 `RewardSentencesWithDates` 对比），构造参数 `min_tokens` 存为实例属性；静态方法 `is_number` 用"试着 `float()` 一下"来判定数字——这个判定相当宽松：`"1e5"`、`"3.14"`、`"007"` 都算数字。

**第二段：核心算法**

> [rl4lms/envs/text_generation/test_reward.py:22-39](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_reward.py#L22-L39)
> `reward_increasing_numbers_in_text`：切词 → 过滤出数字 → L30-37 从第一个数字起数严格递增链（`token > previous_token` 才累计，否则 `break`）→ L38 按公式归一化。L28 的判空保证无数字文本直接得 0 分。

**第三段：契约实现（与 4.1 的五个参数对上）**

> [rl4lms/envs/text_generation/test_reward.py:41-51](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_reward.py#L41-L51)
> `__call__` 只用了五个参数中的一个：`done`（L46）做稀疏开关，`current_observation`（L47）取 `context_text`。前两个观测参数与 `meta_info` 在此实现中不需要——签名里保留它们是为了对齐契约。

**第四段：日期奖励**

> [rl4lms/envs/text_generation/test_reward.py:54-71](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_reward.py#L54-L71)
> `RewardSentencesWithDates.date_in_text` 用正则 `\d{4}-\d{2}-\d{2}` 匹配 ISO 日期，命中得 1 否则 0；`__call__`（L64-71）依旧是标准稀疏模板。**注意这个类没有继承 `RewardFunction`**，且 `date_in_text` 没有加 `@staticmethod` 装饰器——它之所以能跑，是因为 L70 通过**类名**调用 `RewardSentencesWithDates.date_in_text(...)`；若哪天有人写成 `self.date_in_text(...)`，`self` 会被当成 `text` 参数而报 `TypeError`。这是典型的"能用但脆弱"的源码，读源码时值得圈出来。

**第五段：注册与配置——合成奖励如何进入正式训练**

> [rl4lms/envs/text_generation/registry.py:81-84](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L81-L84)
> 注册表从 `test_reward` 导入这两个类——正式入口引用了 test 文件名下的模块，可见"文件名 ≠ 职责"，注册表才是组件可用性的权威清单。

> [rl4lms/envs/text_generation/registry.py:115-146](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L115-L146)
> `RewardFunctionRegistry._registry` 里 L117 `increasing_numbers` 与 L118 `sentences_with_dates` 就是这两个合成奖励的 id。顺带可以看到 id 与类名的对应是松散的（`increasing_numbers` → `RewardIncreasingNumbers`），靠的是维护者手工约定。

> [scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml:7-10](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L7-L10)
> 你在 u1-l3 跑过的配置里，`reward_fn.id: increasing_numbers`、`args.min_tokens: 20`——`args` 的每个键都会原样传给 `RewardIncreasingNumbers.__init__`（见 4.1.3 的装配链）。把 `min_tokens` 调大调小，满分的"最低长度门槛"就随之变化。

> [scripts/training/task_configs/synthetic_generate_dates/gpt2_ppo.yml:7-9](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_dates/gpt2_ppo.yml#L7-L9)
> 日期任务的奖励配置：`id: sentences_with_dates`、`args: {}`——该类构造函数不收参数，所以 args 为空字典。

最后把三个"工程冷知识"集中列一下（都出自上文引用，值得内化成读源码的肌肉记忆）：

1. **契约靠自觉**：`RewardSentencesWithDates` 没继承基类也能注册、训练——ABC 是文档，鸭子类型是现实；注册表的 `add()` 同样不校验继承关系（[registry.py:144-146](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L144-L146) 的类型注解只是提示）。
2. **文件名 ≠ 职责**：`test_reward.py` / `test_datapool.py` 是正式组件；找组件认 `registry.py`。
3. **没有 `@staticmethod` 的静态用法**：`date_in_text` 目前只经类名调用才正确——改代码前先确认调用方式。

#### 4.3.4 代码实践：实现并注册 `my_digit_ratio`（本讲主实践）

**实践目标**：独立实现一个自定义稀疏奖励——done 时按"生成文本中数字字符的占比"打分，中间步为 0；把它注册为 `my_digit_ratio`；从注册表按 id 取回，接入你在 u2-l2 手工构造过的 `TextGenEnv` 单测它。完成后，你就走通了"实现 → 注册 → 装配 → 验证"的完整闭环，这也是第 7 单元接入真实任务时的同一条路径。

**操作步骤**：

1. 创建 `my_rewards.py`（示例代码），实现奖励并注册：

```python
# 示例代码：my_rewards.py —— 自定义奖励 + 注册
from typing import Any, Dict

from rl4lms.envs.text_generation.observation import Observation
from rl4lms.envs.text_generation.reward import RewardFunction
from rl4lms.envs.text_generation.registry import RewardFunctionRegistry


class MyDigitRatioRewardFunction(RewardFunction):
    """稀疏奖励：done 时返回生成文本中数字字符的占比，否则 0。"""

    def __call__(
        self,
        prev_observation: Observation,
        action: int,
        current_observation: Observation,
        done: bool,
        meta_info: Dict[str, Any] = None,
    ) -> float:
        if done:
            gen_text = current_observation.context_text
            n_digits = sum(ch.isdigit() for ch in gen_text)
            return n_digits / len(gen_text) if len(gen_text) else 0.0
        return 0.0


# 关键一步：注册之后，"my_digit_ratio" 才是体系内的合法 id
RewardFunctionRegistry.add("my_digit_ratio", MyDigitRatioRewardFunction)
```

2. 创建单测脚本 `test_my_reward.py`（示例代码）——从注册表取回奖励（模拟 YAML 装配路径），接进环境：

```python
# 示例代码：test_my_reward.py —— 从注册表装配自定义奖励并接入环境
from transformers import AutoTokenizer

import my_rewards  # noqa: F401  ← 必须先 import：注册只发生在这一行执行之后

from rl4lms.data_pools.text_generation_pool import Sample
from rl4lms.envs.text_generation.env import TextGenEnv
from rl4lms.envs.text_generation.registry import RewardFunctionRegistry

tokenizer = AutoTokenizer.from_pretrained("gpt2")
reward_fn = RewardFunctionRegistry.get("my_digit_ratio", {})   # 走与 YAML 相同的装配路径

samples = [(Sample(id="0", prompt_or_input_text="1", references=[]), 1.0)]
env = TextGenEnv(tokenizer, reward_fn, samples,
                 max_episode_length=11, max_prompt_length=5, terminate_on_eos=True)
env.reset()

for step, action in enumerate(tokenizer.encode("2 3 4 5 6 7 8 9 10 11 12"), start=1):
    obs, reward, done, info = env.step(action)
    print(f"step={step:2d}  reward={reward}  done={done}  output={info['output']!r}")
    if done:
        break
```

3. 运行 `python test_my_reward.py`。

**需要观察的现象**：

- 与 4.2.4 一样，前 10 步 reward 恒为 0（你的稀疏开关生效）；
- done 步的 reward 不再是 1.0，而是 0 到 1 之间的一个小数——因为你打的是"字符级占比"而不是"递增性"。

**预期结果**（基于源码逻辑推演，**待本地验证**）：done 时 `context_text = "2 3 4 5 6 7 8 9 10 11 12"`，共 24 个字符（其中数字字符 14 个：`2`…`9` 各 1 个，`10`/`11`/`12` 各 2 个；空格 10 个），reward ≈ \( 14/24 \approx 0.58 \)。你的具体输出可能因 tokenizer 的空格处理略有出入，以本地运行结果为准。

4. （验证注册的必要性）把 `import my_rewards` 那行注释掉再运行：`RewardFunctionRegistry.get("my_digit_ratio", {})` 应抛出 `KeyError`——**注册表不会扫描你的文件，`add` 不执行就等于不存在**。这一现象在第 5 节的综合实践里还会用到。

#### 4.3.5 小练习与答案

**练习 1**：`gen_text = "1e5 3 2"`，`min_tokens=20`，reward 是多少？

**答案**：`split()` 得 3 个 token，`is_number` 全部通过（`float("1e5")=100000.0`），`number_tokens = [100000.0, 3.0, 2.0]`。递增链：前一个数是 100000，`3 > 100000` 不成立，`break`，`sorted_count = 1`。reward = \( 1/\max(3, 10) = 0.1 \)。这个练习同时考了"宽松的数字判定"（`1e5` 也算数）与"遇到不递增立刻断链"两个细节。

**练习 2**：如果想让 `RewardSentencesWithDates` 同时接受 `2023/05/14` 这种斜杠格式，最小改动是什么？

**答案**：改 `date_in_text` 的正则并加一条分支，例如匹配 `r'\d{4}[-/]\d{2}[-/]\d{2}'`（示例代码）。改动只在这一处函数内，`__call__`、注册表、YAML 配置全都无需动——这正是"奖励即插即用"设计带来的好处：**打分逻辑与装配体系解耦**。

**练习 3**：两个合成奖励都不读 `meta_info`。请从 `registry.py` 里找一个**必须**读 `meta_info` 的奖励，并说明它读什么。

**答案**：`parent`（`PARENTRewardFunction`，[registry.py:129](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L129)）。它服务于 ToTTo 表格到文本任务，PARENT 指标需要表格数据才能计算，而表格正是通过 `Sample.meta_data` → `Observation.meta_info` 一路传进来的（见 4.1.3 的追踪）。其实现见 [reward.py:510-533](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L510-L533)，它把 `meta_info` 包成列表传给指标的 `compute`。

## 5. 综合实践

### 贯穿任务：让"稀疏"与"逐步"在同一条轨迹上对账

本讲三个最小模块——契约、稀疏 vs 逐步、合成奖励——在下面的任务里合而为一：**给同一份生成轨迹，接上三种奖励函数，把三份奖励序列摆在同一张表里对账**。

**任务设计**：

1. **准备两个奖励**（示例代码）：

```python
# 示例代码：在 my_rewards.py 里追加一个逐步奖励
class MyDigitStepRewardFunction(RewardFunction):
    """逐步（密集）奖励：每步看新 token 是否是纯数字，是给 0.1。"""

    def __init__(self, tokenizer):
        self._tokenizer = tokenizer

    def __call__(self, prev_observation, action, current_observation,
                 done, meta_info=None) -> float:
        token_str = self._tokenizer.decode([action]).strip()
        return 0.1 if token_str.isdigit() else 0.0
```

2. **跑三条轨迹**：用 4.3.4 的环境构造手法，对同一条动作序列 `tokenizer.encode("2 3 4 5 6 7 8 9 10 11 12")` 分别接上：
   - 内置稀疏奖励 `RewardIncreasingNumbers(min_tokens=20)`（4.2.4 已跑通）；
   - 自定义稀疏奖励 `my_digit_ratio`（4.3.4 已跑通，从注册表取回）；
   - 自定义逐步奖励 `MyDigitStepRewardFunction(tokenizer)`（直接构造，不注册——原因见第 3 步的思考题）。

3. **对账表**：按步记录三列 reward，完成类似下表的对照（数值请以本地为准）：

   | step | increasing（稀疏） | digit_ratio（稀疏） | digit_step（逐步） |
   | --- | --- | --- | --- |
   | 1~10 | 0.0 | 0.0 | 0.1 |
   | 11（done） | 1.0 | ≈0.58 | 0.1 |

   并回答思考题：**为什么 `MyDigitStepRewardFunction` 不适合走 YAML 装配？** 提示：`build_reward_fn` 会把 YAML 的 `args` 原样 `**kwargs` 传给构造函数（4.1.3），而 YAML 表达不了"一个 tokenizer 对象"；`min_tokens: 20` 这类标量才能写进 YAML。需要 tokenizer 的奖励，要么在 `__call__` 内部自行加载（参考 `LearnedRewardFunction` 在构造函数里加载模型的做法），要么只用于代码内手工构造。

4. **（进阶，可选）把 `my_digit_ratio` 写进 YAML 跑 2 个 iter**，闭环验证注册链路：
   - 复制 `scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml` 为你自己的 `u3l1_my_reward.yml`（建议放在仓库外的实验目录），把 `reward_fn` 块改为 `id: my_digit_ratio`、`args: {}`，并把 `train_evaluation.n_iters` 调小到 2~3；
   - 由于入口脚本不会自动 import 你的模块，写一个小包装（示例代码）：

```python
# 示例代码：run_my_reward.py —— 先注册，再复用正常训练入口
import sys
sys.path.append("scripts/training")

import my_rewards  # noqa: F401  ← 先执行注册

from train_text_generation import main

main(
    config_path="u3l1_my_reward.yml",
    project_name="rl4lm_exps",
    experiment_name="u3l1_my_reward",
    base_path_to_store_results=".",
    entity_name=None,
    log_to_wandb=False,
)
```

   `train_text_generation.main` 的六个形参含义见 u1-l2（[scripts/training/train_text_generation.py:13-20](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py#L13-L20)，配置里不含 `supervised` 时走 `OnPolicyTrainer`）。**预期结果**：训练能正常启动并在 `base_path` 下产出结果目录；`rollout_info.jsonl` 的 `ep_rew` 现在统计的是"数字字符占比"而不是"递增性"——同样的训练曲线字段，换了奖励函数后含义完全不同，这正是 u1-l3 强调"ep_rew 只含任务奖励"的意义所在。路径与 import 细节可能需要按你的本地布局调整，**待本地验证**。

**验收标准**：能提交（a）三列对照表；（b）对"稀疏 vs 逐步奖励序列形态差异"的一句话总结；（c）若做了进阶部分，贴出 2~3 个 iter 的 `rollout_info.jsonl` 首行。

## 6. 本讲小结

- **契约**：奖励函数是一个可调用对象，`__call__(prev_obs, action, current_obs, done, meta_info) -> float`；五个参数由 `TextGenEnv.step()` 每步按位置传入，`meta_info` 一路追溯到 `Sample.meta_data`。
- **调用时机**：环境**每一步**都调用奖励函数；"中间步得 0"是奖励函数自己 `return 0` 的选择——这正是稀疏奖励的实现方式（`if done: 打分; return 0` 模板）。
- **稀疏是主流**：内置奖励几乎全部稀疏（NLG 指标需要完整句子），KL 惩罚是逐步的但由算法层（rollout 主链路）计算；批式奖励是稀疏的批量版，先以 `-inf` 占位、由 rollout 阶段回填。
- **合成奖励**：`RewardIncreasingNumbers` 用"最长递增链 / max(长度, min_tokens/2)"防短文本作弊；`RewardSentencesWithDates` 用正则二值打分。两者都注册在 `RewardFunctionRegistry`（`increasing_numbers` / `sentences_with_dates`）。
- **工程冷知识**：基类是文档性契约（有类没继承它也能用）；`test_*.py` 文件名不代表是测试；注册表 `add` 不做类型检查、也不扫描文件——注册代码不执行，id 就不存在。
- **闭环路径**：实现子类 → `RewardFunctionRegistry.add(id, 类)` → YAML `reward_fn.id` → `build_reward_fn` 装配。本讲你已用 `my_digit_ratio` 走通全链。

## 7. 下一步学习建议

1. **下一讲 u3-l2（用 NLG 指标当奖励）**：本讲已见过的 `MeteorRewardFunction` 只是冰山一角——下一讲系统梳理 `reward.py` 里十余个指标奖励（ROUGE/BLEU/BERTScore/BLEURT/TER/chrF…）、塑形函数的组合套路，并深入 `BatchedRewardFunction` 的 `-inf` 占位与回填机制。
2. **u3-l3（评估指标与验证管线）**：弄清"奖励用的指标"与"评估用的指标"共享的 `BaseMetric` 契约，以及 `evaluate_on_samples` 如何在验证集上批量算分。你会看到 `increasing_numbers` 在 `MetricRegistry` 里的同名孪生指标（`IncreasingNumbersinText`）——奖励与指标在合成任务上是同一套逻辑的两个入口。
3. **源码延伸阅读**（为 u3-l4 预习）：`rl4lms/envs/text_generation/preference_reward.py` 里的 `CommonGenPrefRM`——当"手工规则"升级为"学出来的分数"时，奖励函数的骨架（done 时打分、返回 0）依然不变，变的是打分器。
4. **第 5 单元预告**：本讲留下的两处伏笔——KL 惩罚如何逐 步混入任务奖励（u5-l2）、`-inf` 占位如何被回填（u5-l1）——都将在 `alg_wrappers.py` 的 rollout 主链路里得到答案。届时回看本讲的"奖励序列"表，你会看到表中每一格在训练器里的最终去向。
