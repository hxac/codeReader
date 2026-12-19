# 把文本生成变成 gym 环境：TextGenEnv

## 1. 本讲目标

学完本讲，你应该能够：

- 准确说出 TextGenEnv 观测空间六个键各自的形状、值域与含义，并解释「为什么必须定长 padding」。
- 理解「动作 = 一个 token id」这一核心设计，以及 done 的两种判定逻辑：EOS 触发终止与步数上限终止（含 t5/mt5 词表补齐到 128 整数倍的动作空间特殊处理）。
- 独立读懂 `reset()` 与 `step()` 的完整流程：观测如何被增量更新、奖励函数在什么时机被调用、`info` 字典里装了什么。
- 掌握 PrioritySampler 的 `priority_scale` 加权采样公式，并追踪样本权重「从哪里来、到哪里去」。
- 不依赖任何训练器，仅用 tokenizer + 奖励函数 + 数据池手动构造一个 `TextGenEnv` 并跑完若干 episode——这是日后调试自定义奖励函数最快的途径。

## 2. 前置知识

### 2.1 gym 的环境契约

[gym](https://github.com/openai/gym) 是强化学习领域的标准环境接口库。任何继承 `gym.Env` 的环境只需实现四个方法，RL 算法就能与它交互：

- `reset()`：开始一个新 episode，返回初始观测。
- `step(action)`：执行一个动作，返回四元组 `(观测, 奖励, done, info)`。
- `render()` / `close()`：渲染与清理（`TextGenEnv` 中是空实现）。

stable-baselines3（SB3，RL4LMs 的算法引擎）要求环境在构造时声明两件东西：

- **观测空间（observation_space）**：观测长什么样——形状、取值范围。
- **动作空间（action_space）**：动作集合是什么——连续向量还是离散整数。

SB3 会按这两个声明来分配 rollout buffer（经验缓冲区）的内存，这也是本讲观测空间「必须定长」的直接原因。

### 2.2 复习：文本生成即序列决策（来自 u1-l1）

RL4LMs 把一次文本生成建模成一个 MDP：

- 状态 \( s_t \)：prompt 的编码 + 已生成前缀 \( (a_1, \dots, a_{t-1}) \)；
- 动作 \( a_t \)：从词表里选一个 token id；
- 一次完整生成 = 一个 episode；
- 奖励：通常在 episode 结束时按 NLG 指标打一次稀疏分。

本讲的 `TextGenEnv` 就是这个 MDP 的工程化身。

### 2.3 复习：Sample 与权重元组（来自 u2-l1）

数据池的 `__getitem__` 返回的不是裸 `Sample`，而是 `(sample, weight)` 元组。本讲会看到这个 weight 的最终去向——环境里的优先级采样器。

### 2.4 两个张量小知识

- **padding（填充）**：把短序列补到固定长度，GPT-2 没有 pad token，RL4LMs 让 pad 借用 EOS。
- **attention mask（注意力掩码）**：与序列等长的 0/1 向量，1 表示真实 token，0 表示填充位，模型靠它忽略填充。

## 3. 本讲源码地图

| 文件 | 角色 | 本讲关注点 |
|---|---|---|
| `rl4lms/envs/text_generation/env.py` ⭐ | **本讲主角**：`TextGenEnv` 全部逻辑 | 空间定义、reset/step、采样器接线 |
| `rl4lms/core_components/sampler.py` ⭐ | `PrioritySampler` | 加权采样的实现 |
| `rl4lms/data_pools/text_generation_pool.py` ⭐ | `Sample` / `TextGenPool` | 样本权重的来源（恒为 1.0） |
| `rl4lms/envs/text_generation/observation.py` | `Observation` 数据类 | reset/step 内部如何构造观测（**下一讲 u2-l3 的主角**，本讲只看接口） |
| `rl4lms/envs/text_generation/reward.py` | 奖励函数基类 | `step()` 调用奖励时的契约 |
| `rl4lms/envs/text_generation/test_reward.py` | 合成任务奖励 | 实践用的 `RewardIncreasingNumbers` |
| `rl4lms/envs/text_generation/test_datapool.py` | `dummy_pool` 的实现 | 实践用的数据池 |
| `rl4lms/envs/text_generation/registry.py` | 注册表 | 按 id 取数据池 / 奖励函数 |
| `rl4lms/envs/text_generation/training_utils.py` | 装配工厂 | `build_datapool` / `build_env` 如何把参数喂给环境 |

⭐ = 规格中指定的本讲核心源码。

## 4. 核心概念与源码讲解

### 4.1 观测与动作空间

#### 4.1.1 概念说明

任何 gym 环境的「自我介绍」就是它的空间声明：观测空间告诉算法「你会看到什么形状的数据」，动作空间告诉算法「你能出什么招」。

`TextGenEnv` 的特别之处在于：它的动作空间就是**语言模型词表本身**——每一步从词表里挑一个 token id。这意味着：

- 动作空间大小 = 词表大小（GPT-2 是 50257，T5 约 32100，mT5 约 250100）；
- 一局（episode）= 逐 token 生成一段文本；
- 「生成第 t 个 token」这个自由度被完全交给了 RL 算法。

观测空间则是一个 **Dict 空间**：六个键，每个键是一个 1-D 定长 Box。为什么是六键、为什么必须定长？因为 SB3 对 Dict 观测的支持有限——创建 rollout buffer 时会按键拼接观测，变长张量无法预分配内存。源码里的注释原话是「sb3 support for DictObservation is limited」，所以环境必须输出**固定尺寸的 padding 后张量**。

#### 4.1.2 核心流程

六个键其实是**三组张量 × （token ids + attention mask）**：

| 组 | 键 | 形状（以 `gpt2_ppo.yml` 的 env 参数为例） | 值域 | 含义 |
|---|---|---|---|---|
| prompt 组 | `prompt_or_input_encoded_pt` | `(max_prompt_length,)` = `(5,)` | 0 ~ vocab_size | 编码后的 prompt token id 序列，左侧 pad 补齐 |
| | `prompt_or_input_attention_mask_pt` | `(5,)` | 0 ~ 1 | prompt 掩码，1=真实 token |
| context 组 | `context_encoded_pt` | `(max_episode_length,)` = `(20,)` | 0 ~ vocab_size | **已生成前缀**的 token id（动作历史的编码） |
| | `context_attention_mask_pt` | `(20,)` | 0 ~ 1 | context 掩码 |
| 拼接组 | `input_encoded_pt` | `(max_prompt_length + max_episode_length,)` = `(25,)` | 0 ~ vocab_size | prompt ⊕ context 拼接后的**完整模型输入** |
| | `input_attention_mask_pt` | `(25,)` | 0 ~ 1 | 完整输入的掩码 |

三个长度参数的来源：

- `max_steps` = YAML 里的 `max_episode_length`（本例 20）；
- `_max_text_length` = YAML 里的 `max_prompt_length`（本例 5）；若未提供则**退回 `tokenizer.model_max_length`**（GPT-2 是 1024，会让观测张量骤然变大——构造环境时务必显式传 `max_prompt_length`）；
- 拼接组长度 = 两者之和（5 + 20 = 25）。

动作空间是 `Discrete(n)`（0 ~ n-1 的整数）。**t5/mt5 有特殊处理**：代码在按 tokenizer 名称判断后，把 n 硬编码为补齐值——`mt5` → 250112，`t5` → 32128。源码注释解释这是「向上取整以提升 GPU 效率」（引用 [transformers issue #4875](https://github.com/huggingface/transformers/issues/4875)）：t5 词表 32100、mt5 词表 250100，补成 128 的整数倍（注意：注释说的是 "power of 2"，实际取值是 128 的整数倍，阅读时以代码为准）。两个细节值得注意：

1. `mt5` 的判断必须写在 `t5` 之前——因为字符串 `'mt5'` 包含子串 `'t5'`，顺序反了 mT5 会被 t5 分支抢先命中；
2. 这个补齐**只作用于动作空间**，六个观测 Box 仍用 `tokenizer.vocab_size`。

#### 4.1.3 源码精读

**构造函数签名与三个长度/开关参数**。[rl4lms/envs/text_generation/env.py:16-27](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L16-L27) 定义了全部可调参数：`max_episode_length`（默认 512）、`priority_scale`（默认 0，即均匀采样）、`max_prompt_length`、`terminate_on_eos`、`context_start_token`（编码器-解码器模型专用）、`prompt_truncation_side`（默认 "left"）。

**长度参数的赋值与回退**。[rl4lms/envs/text_generation/env.py:42-50](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L42-L50) 把 `max_episode_length` 存为公开属性 `self.max_steps`；`_max_text_length` 在未传 `max_prompt_length` 时回退到 `tokenizer.model_max_length`。`terminate_on_eos`、`context_start_token`、`prompt_truncation_side` 存为私有开关，供 `step`/`reset` 使用。

**六键观测空间**。[rl4lms/envs/text_generation/env.py:54-80](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L54-L80) 用 `DictSpace` 逐键声明六个 Box：prompt 组形状 `(_max_text_length,)`，context 组形状 `(max_steps,)`，拼接组形状 `(_max_text_length + max_steps,)`；ids 键的值域上界是 `tokenizer.vocab_size`，mask 键的值域是 0~1。第 57-58 行注释说明了定长的原因（SB3 的 Dict 观测支持有限、rollout buffer 按键拼接）。

**动作空间与 t5/mt5 特殊处理**。[rl4lms/envs/text_generation/env.py:81-88](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L81-L88) 先按 `tokenizer.vocab_size` 建 `Discrete` 动作空间，再按 tokenizer 名称补齐：`'mt5' in name_or_path` 时改为 `Discrete(250112)`，否则 `'t5' in name_or_path` 时改为 `Discrete(32128)`。注意 if/elif 的顺序保证了 mT5 优先命中。

**pad token 兜底与左 padding**。[rl4lms/envs/text_generation/env.py:94-97](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L94-L97) 在 tokenizer 没有 pad token 时（GPT-2 正是如此）让 pad 借用 EOS，并硬编码 `padding_side="left"`、`truncation_side="left"`——源码在这两行旁留有 `TBD: configure this` 注释，说明作者也认为这里未来应可配置。这与 u1-l3 讲过的 YAML `pad_token_as_eos_token: True` 语义一致。

#### 4.1.4 代码实践：亲手检查空间声明

1. **实践目标**：不训练、不采样，只构造环境并打印空间，验证你对六键形状与动作空间的理解。
2. **操作步骤**（示例代码，非项目自带文件；需按 u1-l1 完成 `pip install -e .`，首次运行需联网下载 gpt2 tokenizer）：

   ```python
   # inspect_env_spaces.py —— 示例代码
   from transformers import AutoTokenizer
   from rl4lms.envs.text_generation.env import TextGenEnv
   from rl4lms.envs.text_generation.registry import DataPoolRegistry, RewardFunctionRegistry

   tokenizer = AutoTokenizer.from_pretrained("gpt2")
   reward_fn = RewardFunctionRegistry.get("increasing_numbers", {"min_tokens": 20})
   pool = DataPoolRegistry.get("dummy_pool",
                               {"split": "train", "n_samples": 5, "prompt": "hi"})
   samples = [(sample, weight) for sample, weight in pool]  # [(Sample, 1.0), ...]

   env = TextGenEnv(tokenizer, reward_fn, samples,
                    max_prompt_length=5, max_episode_length=20)
   print(env.observation_space)                        # 六键 Dict 空间
   print(env.observation_space["input_encoded_pt"])    # Box(0, 50257, (25,), int32)
   print(env.action_space)                            # Discrete(50257)

   obs = env.reset()
   for key, value in obs.items():
       print(f"{key:38s} shape={value.shape}")
   ```

3. **需要观察的现象**：
   - `input_encoded_pt` 的 Box 形状是 `(25,)` —— 5（prompt）+ 20（context）；
   - `action_space` 打印 `Discrete(50257)`，即 GPT-2 的词表大小；
   - `reset()` 返回的 dict 恰好六个键，每个都是 1-D 整型 numpy 数组（`Observation.to_dict()` 会把内部 torch 张量 `.numpy().flatten()`，见 [rl4lms/envs/text_generation/observation.py:37-50](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py#L37-L50)——torch 张量转 numpy 并展平，正是为了匹配 Box 的 1-D 形状）。
4. **预期结果**：六个键的形状依次为 `(5,) (5,) (20,) (20,) (25,) (25,)`。具体打印格式以本地输出为准（待本地验证）。

#### 4.1.5 小练习与答案

**练习 1**：为什么观测空间必须用 padding 定长，而不能每步返回「恰好那么长」的张量？
**答案**：SB3 创建 rollout buffer 时要按观测空间的形状按键预分配并拼接内存，变长张量无法完成预分配。源码注释（[env.py:57-58](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L57-L58)）明确写了 "sb3 support for DictObserseation is limited, while creating rollout buffers, observations are concatenated for each key"。

**练习 2**：用 gpt2 和 t5-base 各构造一个 `TextGenEnv`，`action_space.n` 分别是多少？为什么 t5 的值不是它的词表大小 32100？
**答案**：gpt2 → 50257（`tokenizer.vocab_size`）；t5-base → 32128。因为 [env.py:86-88](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L86-L88) 对名称含 `'t5'` 的 tokenizer 硬编码补齐到 32128（注释称为了 GPU 效率，引用 HF issue #4875）。

**练习 3**：如果未来某天有人把 `elif 't5' ...` 分支挪到 `if 'mt5' ...` 之前，会发生什么 bug？
**答案**：`'mt5' in "mt5-base"` 为真，但 `'t5' in "mt5-base"` 同样为真且会先命中，导致 mT5 模型被错误地分到 32128 的动作空间，掩码/采样时可能越界。这解释了现有代码 if/elif 的排列顺序（[env.py:83-88](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L83-L88)）。

### 4.2 reset/step 流程

#### 4.2.1 概念说明

`reset` 与 `step` 是环境的心跳。一次 episode 的生命周期是：

```text
reset() ──► step(a₁) ──► step(a₂) ──► ... ──► step(a_T, done=True) ──► reset() ──► ...
```

对 `TextGenEnv` 而言：

- `reset()`：从采样器抽一个 `Sample`，把它的 prompt 编码成初始观测，动作计数清零；
- `step(action)`：把 action（一个 token id）追加进 context，判断是否终止，调用奖励函数，打包 `info`。

理解本模块的关键直觉有三个：

1. **动作即 token**：`step(1234)` 的含义是「这一步生成 token 1234」。
2. **观测是纯函数式更新的**：`Observation.update` 不修改旧对象，而是返回一个新 `Observation`（把 context 张量左移一位、末尾写入新动作）。这样 `step` 才能同时持有「前一个观测」和「新观测」交给奖励函数。
3. **奖励在转移上打分**：奖励函数拿到的是四元组 `(prev_obs, action, next_obs, done)`；像 `RewardIncreasingNumbers` 这类指标奖励只在 `done=True` 时按整段生成文本打分，中间步骤一律返回 0——这就是 u1-l1 说的「稀疏奖励」的代码形态。

#### 4.2.2 核心流程

**step 的伪代码**（对应 [env.py:104-144](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L104-L144)）：

```text
step(action):
    time_step += 1
    prev_obs  = current_obs
    current_obs = current_obs.update(action, tokenizer)      # context 左移 1 位，末尾追加 action
    done = (action == eos_token_id 且 terminate_on_eos) 或 (time_step == max_steps)
    if 奖励是普通 RewardFunction:
        reward = R(prev_obs, action, current_obs, done, meta_info)
    else:  # BatchedRewardFunction
        reward = -inf        # 占位，稍后由 rollout 阶段整批回填
    info = {output, action_history, reference_text,
            prompt_text, prev_output, meta_info}
    return current_obs.to_dict(), reward, done, info
```

done 的判定值得逐字读：

\[
\text{done} \;=\; \big(\,a_t = \text{EOS} \;\wedge\; \text{terminate\_on\_eos}\,\big) \;\vee\; \big(\,t = \text{max\_steps}\,\big)
\]

即只有当 `terminate_on_eos=True` 且这一步的动作恰好是 EOS token 时，才提前终止；否则一律走满 `max_steps` 步。注意一个坑：**done 之后必须立刻 `reset()`**——如果继续 step，`time_step` 会变成 21、22……永远不再等于 `max_steps`，环境将不再返回 `done=True`（`while not done` 会变成死循环）。

**reset 的伪代码**（对应 [env.py:146-170](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L146-L170)）：

```text
reset(sample=None):
    sample = sample 或 sampler_for_replaying.sample(size=1)[0]   # 按权重抽样
    current_obs = Observation.init_from_sample(sample, tokenizer,
                                                max_text_length, max_steps, ...)
    time_step = 0
    return current_obs.to_dict()
```

`reset(sample=...)` 允许显式指定样本——调试奖励函数时用它固定输入非常方便。

**奖励函数的契约**（[reward.py:23-32](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L23-L32)）：

\[
r_t = R(s_t,\; a_t,\; s_{t+1},\; \text{done}_t,\; \text{meta\_info})
\]

以本讲实践用的 `RewardIncreasingNumbers` 为例，它只在 done 时对 `context_text`（生成的整段文本）打分：

\[
r = \frac{s}{\max\big(m,\; n/2\big)}
\]

其中 \(s\) 是文本中数字 token 构成的**最长递增前缀长度**，\(m\) 是生成文本按空格切分的 token 总数，\(n\) 是构造参数 `min_tokens`（详见 [test_reward.py:23-39](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_reward.py#L23-L39)）。非终止步骤直接返回 0（见 [test_reward.py:41-51](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_reward.py#L41-L51)）。

**info 字典**——step 额外携带的调试/回填信息：

| 键 | 内容 | 用途 |
|---|---|---|
| `output` | 当前 `context_text`（已生成文本，随步数增长） | 观察生成过程、批式奖励回填 |
| `action_history` | 动作 token 字符串列表 | 追踪动作序列 |
| `reference_text` | 该样本的 `references` | 指标奖励/评估打分依据 |
| `prompt_text` | 该样本的 prompt | 落盘与日志 |
| `prev_output` | 前一步的 `context_text` | 奖励函数需要的前一状态文本 |
| `meta_info` | 前一观测的 meta 信息 | 任务附加信息 |

#### 4.2.3 源码精读

**step 主体：时间步、观测更新与 done 判定**。[rl4lms/envs/text_generation/env.py:104-116](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L104-L116) 这段代码先把时间步加一，保存 `previous_obs`，随后调用 `Observation.update(action, tokenizer)` 得到新观测（第 111 行）；done 的判定在第 114-116 行，正是上面的逻辑式。观测的左移/追加细节由 [observation.py:87-93](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py#L87-L93) 完成（context 与掩码整体左移一位、末尾写入动作并置掩码为 1），文本解码在第 96-97 行（`skip_special_tokens=True`，所以 pad/EOS 不会出现在 `context_text` 里）——张量级的逐行拆解留给下一讲 u2-l3。

**奖励计算：普通奖励 vs 批式奖励**。[rl4lms/envs/text_generation/env.py:119-132](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L119-L132) 这段代码用 `isinstance` 判断奖励类型：普通 `RewardFunction` 当场调用，参数依次是 `previous_obs、action、current_obs、done、current_obs.meta_info`；若是 `BatchedRewardFunction` 则返回 `-inf` 占位（`cmath.inf`，见文件第 1 行 `from cmath import inf`），真正的奖励由第 5 单元的 rollout 阶段对整个 batch 统一计算后回填。奖励函数的抽象契约定义在 [rl4lms/envs/text_generation/reward.py:23-45](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L23-L45)（五个参数的 docstring 逐一注明了 s、a、s'、done 与 meta_info）。

**实践所用奖励的实现**。[rl4lms/envs/text_generation/test_reward.py:41-51](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_reward.py#L41-L51) 这段代码展示 `RewardIncreasingNumbers.__call__`：只在 `done=True` 时调用静态方法 `reward_increasing_numbers_in_text(context_text, min_tokens)` 打分，否则 `return 0`——一个标准的「稀疏奖励」实现。打分公式在 [test_reward.py:23-39](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_reward.py#L23-L39)。

**info 字典与返回值**。[rl4lms/envs/text_generation/env.py:135-144](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L135-L144) 这段代码打包六个 info 键并返回 `(obs_dict, reward, done, info)` 四元组。注意函数签名上的类型注解写的是 `-> Tuple[Dict[str, torch.tensor], int, bool, dict]`，但实际 reward 是 float、obs 是 **numpy** 数组——阅读 RL4LMs 时要以实现为准，注解偶有不准（下一个精读点同理）。

**reset 主体**。[rl4lms/envs/text_generation/env.py:146-170](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L146-L170) 这段代码在未显式传样本时从 `sampler_for_replaying.sample(size=1)[0]` 取一个样本（第 151-152 行），随后调用 [observation.py:120-177](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py#L120-L177) 的 `Observation.init_from_sample` 编码 prompt、初始化空的 context（编码器-解码器模型可放一个 `context_start_token` 在 context 末尾），最后时间步清零并返回 `to_dict()`。

**训练时环境如何被并行创建**。[rl4lms/envs/text_generation/training_utils.py:79-95](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L79-L95) 这段代码是 `build_env`：把 `reward_function、tokenizer、samples` 与 YAML `env.args` 合并成 `env_kwargs`，再用 SB3 的 `make_vec_env` 以 `SubprocVecEnv`（子进程向量化）启动 `n_envs` 个**彼此独立**的 `TextGenEnv`——每个子进程都持有自己的采样器和样本列表，抽样本互不影响。

**阅读提示**：`__init__` 里 `samples` 的类型注解写的是 `Tuple[List[Sample], float]`，但第 90-91 行的实际用法 `for sample, weight in samples` 以及 `build_datapool` 产出的数据结构都表明真实类型是 `List[Tuple[Sample, float]]`（见 [training_utils.py:70-76](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L70-L76)）。类型注解不可尽信，以调用处为准——这也是读开源代码的基本功。

#### 4.2.4 代码实践：手动驱动环境跑 episode（本讲主实践）

> **背景**：训练器会替你管理环境，但当你要调试一个新奖励函数时，最快的方法就是像本实践这样「裸用」环境。我们用 `dummy_pool`（凭空造样本，零数据成本）+ `increasing_numbers` 奖励 + gpt2 tokenizer 构造环境，分别观察**步数终止**与 **EOS 终止**两种情况。

1. **实践目标**：
   - 不经过任何 Trainer/算法，手动构造 `TextGenEnv` 并跑完整个 episode；
   - 亲眼看到：中间步奖励恒为 0（稀疏）、done 的两种触发方式、`info['output']` 如何逐 token 增长；
   - 理解为什么「均匀随机策略几乎不可能触发 EOS 终止」。

2. **操作步骤**：新建 `play_textgen_env.py`（示例代码，非项目自带文件）：

   ```python
   # play_textgen_env.py —— 手动驱动 TextGenEnv（示例代码）
   import numpy as np
   from transformers import AutoTokenizer
   from rl4lms.envs.text_generation.env import TextGenEnv
   from rl4lms.envs.text_generation.registry import (
       DataPoolRegistry, RewardFunctionRegistry)

   # ── 1. 三件套：tokenizer / 奖励函数 / 数据池（全部走注册表，与训练装配同路）──
   tokenizer = AutoTokenizer.from_pretrained("gpt2")
   reward_fn = RewardFunctionRegistry.get("increasing_numbers", {"min_tokens": 20})
   train_pool = DataPoolRegistry.get(
       "dummy_pool", {"split": "train", "n_samples": 50, "prompt": "1 2 3"})
   samples = [(sample, weight) for sample, weight in train_pool]  # [(Sample, 1.0), ...]

   # ── 2. 两个环境：允许 EOS 终止 vs 只允许步数终止 ─────────────────────────
   common = dict(max_episode_length=20, max_prompt_length=5)
   env_eos = TextGenEnv(tokenizer, reward_fn, samples,
                        terminate_on_eos=True, **common)
   env_cnt = TextGenEnv(tokenizer, reward_fn, samples,
                        terminate_on_eos=False, **common)

   rng = np.random.default_rng(seed=42)

   def play(env, tag, actions=None):
       """actions=None 时用均匀随机策略；否则按给定 token id 列表执行（剧本策略）。"""
       obs, done, total, t = env.reset(), False, 0, 0
       print(f"—— [{tag}] ——")
       while not done:
           action = (int(rng.integers(env.action_space.n))
                     if actions is None else actions[t])
           obs, reward, done, info = env.step(action)
           t += 1
           total += reward
           print(f"step={t:2d}  reward={reward}  done={done}  "
                 f"output={info['output']!r}")
       print(f"[{tag}] 终止：步数={t}，累计奖励={total}\n")

   # ── 3. 三组实验 ──────────────────────────────────────────────────────────
   play(env_cnt, "实验一：随机策略 / 只许步数终止")
   play(env_eos, "实验二：随机策略 / 允许EOS终止")
   # 实验三：剧本策略——手动喂递增数字，最后强制 EOS → 提前终止 + 非零稀疏奖励
   scripted = tokenizer.encode("1 2 3 4 5 6 7 8 9 10") + [tokenizer.eos_token_id]
   play(env_eos, "实验三：剧本策略 / 递增数字", actions=scripted)
   ```

   运行：`python play_textgen_env.py`。

3. **需要观察的现象**：
   - 每一步 `info['output']` 比上一步多出刚生成的那个 token 对应的文本；
   - **实验一**：前 19 步 `reward=0`，第 20 步 `done=True`（步数终止）；
   - **实验二**：即便 `terminate_on_eos=True`，随机策略下 EOS 几乎采不到——均匀随机策略在 20 步内至少采到一次 EOS 的概率是

     \[
     1-\Big(1-\frac{1}{50257}\Big)^{20} \approx 0.04\%
     \]

     所以它同样会走满 20 步才终止。这正说明：**不靠模型学出来，EOS 终止这条路基本走不通**，也解释了为什么必须用实验三的「剧本策略」才能亲眼看到 EOS 终止；
   - **实验三**：喂完 10 个数字 token 后再喂 EOS，会在第 11 步左右提前 `done=True`，且这一步的奖励非零。

4. **预期结果**：
   - 实验一/二：终止步数 = 20；终止步 reward 通常为 0（随机文本几乎不可能构成「递增数字」；偶发单个数字 token 时会得到一个 ≤ 0.1 的小分数）；
   - 实验三：`context_text` 解码为 `"1 2 3 4 5 6 7 8 9 10"`，代入 4.2.2 的公式：\(s=10\)，分母 \(\max(10, 20/2)=10\)，故终止步奖励应为 **1.0**（该值只取决于解码后的文本，可手工验证；请以本地输出为准——待本地验证）。
   - 一个已知注意点：若你的脚本在 `done=True` 后没有 `reset` 就继续 step，环境会永远不再返回 done（见 4.2.2 的坑说明）。本实践的 `play()` 用 `while not done` 天然规避了这一点。

#### 4.2.5 小练习与答案

**练习 1**：`terminate_on_eos=False` 时，模型生成了 EOS 会发生什么？
**答案**：EOS 被当作普通 token 追加进 context（`Observation.update` 一视同仁），由于解码用 `skip_special_tokens=True`（[observation.py:96-97](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py#L96-L97)），它不会出现在 `context_text` 里；episode 继续直到步数上限（done 条件在 [env.py:114-116](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L114-L116)）。

**练习 2**：奖励函数一次被调用能拿到哪些信息？`RewardIncreasingNumbers` 用到了其中哪些？
**答案**：能拿到 `prev_obs（s）、action（a）、next_obs（s'）、done、meta_info`（契约在 [reward.py:23-32](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L23-L32)）。`RewardIncreasingNumbers` 只用到 `done` 与 `next_obs.context_text`（[test_reward.py:46-49](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_reward.py#L46-L49)），其余参数忽略——这体现了契约的「按需取用」。

**练习 3**：如果奖励函数是 `BatchedRewardFunction` 的子类，`step` 返回的 reward 是多少？为什么这样设计？
**答案**：返回 `-inf`（[env.py:131-132](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L131-L132)）。因为有些指标（如 BERTScore、BLEURT）逐条算非常慢，rollout 阶段会对整个 batch 的 `(prompt, 生成文本, 参考文本)` 一次性算完再回填到 buffer；`-inf` 只是「待覆盖」的占位。完整机制在第 5 单元（u5-l1）展开。

**练习 4**（进阶）：`step` 的返回值类型注解声称 reward 是 `int`、观测是 `torch.tensor`，实际是什么？
**答案**：reward 实际是 float（或 None/-inf），观测实际是 numpy 数组——`Observation.to_dict()` 做了 `.numpy().flatten()` 转换（[observation.py:42-47](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py#L42-L47)）。教训：RL4LMs 的类型注解偶有不准，读实现优先于读注解。

### 4.3 优先级采样器

#### 4.3.1 概念说明

`reset()` 要回答一个问题：**下一个 episode 用哪条样本？** RL4LMs 把这个决定交给 `PrioritySampler`——一个带权重的抽样器：

- 每个样本入队时携带一个权重 \(w_i\)；
- 抽样时按 \(w_i\) 的幂次归一化成概率分布；
- `priority_scale`（记作 \(\alpha\)）控制「权重影响多重」。

为什么要加权？直观理解：监督学习里每条样本出现频率一样，但 RL 里你可能想让「更难/更重要」的样本更常被抽到（例如错误分类的意图更该多练），权重采样给了这样一个旋钮。此外它还提供 `update`（改权重）与 `add`（中途加样本），名字里的 "replaying"（回放）暗示了这类用法。

#### 4.3.2 核心流程

抽样公式（对应 [sampler.py:24-31](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/core_components/sampler.py#L24-L31)）：

\[
p_i \;=\; \frac{w_i^{\alpha}}{\sum_{j=1}^{N} w_j^{\alpha}}, \qquad \alpha = \text{priority\_scale}
\]

两个极端：

- \(\alpha = 0\)（默认）：所有 \(w_i^0 = 1\)，\(p_i = 1/N\)，**纯均匀采样**；
- \(\alpha = 1\)：\(p_i \propto w_i\)，**完全按权重比例采样**；
- \(0 < \alpha < 1\)：介于两者之间，权重的差距被「压平」。

环境侧的接线（对应 [env.py:89-91](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L89-L91)）：

```text
构造环境:
    sampler_for_replaying = PrioritySampler(priority_scale)
    for (sample, weight) in samples:      # samples 来自 build_datapool
        sampler_for_replaying.add(sample, weight)
reset:
    sample = sampler_for_replaying.sample(size=1)[0]
```

权重的完整旅程：`TextGenPool.__getitem__` 返回 `(sample, 1.0)` → `build_datapool` 收集成 `List[(Sample, weight)]` → 环境构造时逐条 `add` 进采样器 → `reset` 时按概率抽出。**目前所有内置数据池的权重恒为 1.0**（见 [text_generation_pool.py:22-26](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/text_generation_pool.py#L22-L26)），所以默认情况下采样器就是均匀的——加权是一个「接口已备好、默认未启用」的扩展点。

三个实现细节：

1. 底层容器是 `deque`，`max_size=None` 即无界；
2. `np.random.choice` 默认**有放回**（replace=True），同一样本可能连续被抽中（对 `size=1` 的环境用法无影响）；
3. `sample(size)` 里 `min_sample_size = min(len(items), size)`，请求量超过库存时只返回全部库存数量的样本。

#### 4.3.3 源码精读

**PrioritySampler 的定义与初始化**。[rl4lms/core_components/sampler.py:6-18](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/core_components/sampler.py#L6-L18) 这段代码定义了采样器：两条 `deque`（物品与权重并排入队）加一个 `priority_scale`。docstring 注明 `0.0 是纯均匀采样、1.0 是完全按优先级采样`。

**核心 sample 方法**。[rl4lms/core_components/sampler.py:24-31](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/core_components/sampler.py#L24-L31) 这段代码就是公式本身：先把权重数组整体取 \(\alpha\) 次幂（第 26-27 行），归一化成概率（第 28 行），再交给 `np.random.choice` 抽样（第 29-30 行）。

**update 与 get_all_samples**。[rl4lms/core_components/sampler.py:33-40](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/core_components/sampler.py#L33-L40) 这段代码提供按对象改权重的 `update`（`Sample` 是 dataclass，自动生成 `__eq__`，`items.index` 能按值定位）与查看全部样本的 `get_all_samples`——为未来「按训练表现动态调权重」的回放策略预留。

**环境中的接线**。[rl4lms/envs/text_generation/env.py:89-91](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L89-L91) 这段代码在构造环境时创建采样器并把 `(sample, weight)` 逐条入队——u2-l1 里「样本权重最终流向环境的优先级采样器」这句话，在这里兑现。

**训练装配中权重的收集**。[rl4lms/envs/text_generation/training_utils.py:70-76](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L70-L76) 这段代码显示 `build_datapool` 用列表推导 `[(sample, weight) for sample, weight in train_datapool]` 把数据池逐条迭代成 `(Sample, weight)` 元组列表——`TextGenPool` 靠旧式迭代协议（`__getitem__` + `StopIteration`）支持 `for` 循环，权重就来自 `__getitem__` 里写死的 `1.0`（[text_generation_pool.py:22-26](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/text_generation_pool.py#L22-L26)）。

**运行中途加样本的入口**。[rl4lms/envs/text_generation/env.py:178-179](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L178-L179) 这段代码是 `add_sample(sample, weight)`：直接透传给采样器 `add`。想在训练中途把新样本（比如把模型犯错的地方重新投喂）塞进环境，走这里。

#### 4.3.4 代码实践：感受 priority_scale 的作用

1. **实践目标**：脱离环境，直接对 `PrioritySampler` 做统计实验，验证 \(\alpha=0\) 与 \(\alpha=1\) 两种采样分布。
2. **操作步骤**（示例代码，纯 CPU、无需模型）：

   ```python
   # sampler_experiment.py —— 示例代码
   from collections import Counter
   from rl4lms.core_components.sampler import PrioritySampler

   def make(scale):
       s = PrioritySampler(priority_scale=scale)
       for item, w in [("A", 1.0), ("B", 1.0), ("C", 8.0)]:
           s.add(item, w)
       return s

   for scale in (0.0, 1.0):
       s = make(scale)
       counts = Counter(s.sample(size=1)[0] for _ in range(3000))
       print(f"priority_scale={scale}: {dict(counts)}")
   ```

3. **需要观察的现象**：3000 次抽样中三个物品的频次分布。
4. **预期结果**：
   - `priority_scale=0.0`：三者各约 1000 次（均匀，理论 1/3）；
   - `priority_scale=1.0`：C 约 2400 次（理论 8/10 = 80%），A、B 各约 300 次（理论 10%）。
   - 由于是随机抽样，频次有正常波动，以本地输出为准（待本地验证）。

#### 4.3.5 小练习与答案

**练习 1**：把权重改成 `(A=1, B=2, C=3)`、`priority_scale=1`，三个样本的抽样概率各是多少？`priority_scale=0` 呢？
**答案**：\(\alpha=1\) 时 \(p = (1, 2, 3)/6 = (16.7\%, 33.3\%, 50\%)\)；\(\alpha=0\) 时全部 \(1/3\)。代入公式 \(p_i = w_i^\alpha / \sum_j w_j^\alpha\) 即可。

**练习 2**：既然有 `priority_scale` 这个旋钮，为什么在 `dummy_pool` 合成任务上调它看不到任何效果？
**答案**：因为 `TextGenPool.__getitem__` 恒返回权重 1.0（[text_generation_pool.py:22-26](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/text_generation_pool.py#L22-L26)），所有权重相等时任何 \(\alpha\) 都退化为均匀分布。想看到效果需通过 `env.add_sample(sample, weight)` 注入差异化权重（[env.py:178-179](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L178-L179)）——综合实践（第 5 节）会做这件事。

**练习 3**：`PrioritySampler.sample(size=5)` 在只有 3 个样本时会发生什么？
**答案**：`min_sample_size = min(3, 5) = 3`（[sampler.py:25](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/core_components/sampler.py#L25)），只返回 3 个样本；且 `np.random.choice` 有放回，3 个里可能有重复。环境 `reset` 只调用 `sample(size=1)`，不受此影响。

## 5. 综合实践：给环境做一次「行为体检」

**任务**：写一个体检脚本 `env_checkup.py`，把本讲三个模块串起来，产出一份「环境行为报告」。要求：

1. **空间体检**（对应 4.1）：构造 `TextGenEnv`（`max_prompt_length=5`、`max_episode_length=20`），断言六个观测键的形状恰为 `(5,) (5,) (20,) (20,) (25,) (25,)`，`action_space.n == 50257`。
2. **episode 体检**（对应 4.2）：复用 4.2.4 的 `play()`，跑「随机策略」与「剧本策略（递增数字 + EOS）」两种 episode，记录：终止方式、终止步数、终止步奖励、`info['output']` 的最终文本，填成一张四列表格。
3. **采样体检**（对应 4.3）：先用 4.3.4 的方法验证采样器本身；然后向环境注入一个高权重样本，观察 reset 的抽签变化：

   ```python
   # 示例代码：注入一个高权重样本后统计 reset 抽中它的频率
   from collections import Counter
   from rl4lms.data_pools.text_generation_pool import Sample

   env.add_sample(Sample(id="hot", prompt_or_input_text="hot sample",
                          references=[]), weight=100.0)   # 50 个 1.0 + 1 个 100.0
   drawn = Counter()
   for _ in range(200):
       obs = env.reset()
       mask = obs["prompt_or_input_attention_mask_pt"].astype(bool)
       prompt = tokenizer.decode(obs["prompt_or_input_encoded_pt"][mask],
                                 skip_special_tokens=True)
       drawn[prompt] += 1
   print(drawn)
   ```

   技巧说明：`reset()` 的观测里没有样本 id，但可以从 `prompt_or_input_encoded_pt` 里按掩码取出真实 token 解码回 prompt 文本——这一步同时复用了你对六键观测和 padding 掩码的理解。

**预期结果**（以本地输出为准，待本地验证）：

- `priority_scale=0` 的环境：`"hot sample"` 被抽中的比例约 1/51 ≈ 2%；
- `priority_scale=1` 的环境：约 100/150 ≈ 67%；
- 两种 episode 的表格里，「随机策略」行终止步数 = 20、终止步奖励通常为 0；「剧本策略」行终止方式 = EOS、终止步奖励 ≈ 1.0。

**验收标准**：脚本能一条命令跑完；报告表格中每一项你都能指着本讲某段源码解释「为什么是这个值」。

## 6. 本讲小结

- `TextGenEnv` 把「生成一段文本」翻译成了标准 gym 契约：观测空间是六键 Dict（prompt 组 / context 组 / 拼接组，各含 ids + mask，形状由 `max_prompt_length` 与 `max_episode_length` 决定），动作空间是词表大小的 `Discrete`——**动作就是一个 token id**；t5/mt5 的动作空间被硬编码补齐为 32128 / 250112（仅动作空间，观测 Box 不受影响）。
- 观测必须定长 padding，根因是 SB3 的 rollout buffer 需要按观测空间形状预分配内存。
- `reset()` 用 `PrioritySampler` 按权重抽样并编码 prompt；`step()` 把动作追加进 context（`Observation.update` 左移 + 追加）、按「EOS 且 terminate_on_eos」或「步数到 `max_steps`」判定 done、当场调用奖励函数（批式奖励则先返回 `-inf` 占位），并在 `info` 里打包生成文本、动作历史与参考文本。
- 稀疏奖励的代码形态就是：中间步 `return 0`，done 时对整段 `context_text` 打一次分。
- `PrioritySampler` 的采样公式是 \(p_i \propto w_i^{\alpha}\)（\(\alpha\) = `priority_scale`）；权重源自 `TextGenPool.__getitem__` 的 `(sample, 1.0)`，当前所有内置池恒为 1.0，加权采样是一个接口已备好、默认未启用的扩展点（`env.add_sample` 可中途注入带权重样本）。
- 阅读技巧：RL4LMs 的类型注解偶有不准（`samples` 参数、`step` 返回值），以调用处实现为准。

## 7. 下一步学习建议

观测的六键张量在 `reset`/`step` 里如何**逐元素**变化——prompt 如何被编码、context 为何左移一位、拼接为何保持左 padding、`context_start_token` 对 T5 意味着什么——这些张量级细节正是下一讲 **u2-l3《状态的数据结构：Observation 的增量更新》** 的主题，请带着 4.2.4 实践中打印的 `output` 逐步增长的现象去读 `Observation.update`。

再往后（u3-l1）会正式进入奖励函数契约：本讲你已经在 `RewardIncreasingNumbers` 上见过它的调用形态，届时可以把 `reward.py` 里的十几种指标奖励一口气读完。若你想提前看环境被算法「整体消费」的样子，可以翻阅 [rl4lms/envs/text_generation/alg_wrappers.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py)，留意它在哪里读取 `info['output']` 与回填批式奖励——那是第 5 单元的伏笔。
