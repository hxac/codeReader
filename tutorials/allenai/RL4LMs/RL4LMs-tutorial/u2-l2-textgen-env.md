# 把文本生成变成 gym 环境：TextGenEnv

## 1. 本讲目标

学完本讲，你应该能够：

1. 说出 `TextGenEnv` 观测空间六个键各自的形状、类型和含义，并解释它们为什么必须定长；
2. 解释「动作 = 一个 token id」如何落地成 `Discrete` 动作空间，以及 t5/mt5 为什么要特判成 32128/250112；
3. 复述 `reset` 与 `step` 的完整流程：reset 按权重抽样本并初始化观测，step 追加 token、按「EOS 或步数上限」判定 done、调用奖励函数并组装 `info` 字典；
4. 掌握 `PrioritySampler` 的采样公式 \( p_i \propto w_i^{\alpha} \)，说清 `priority_scale` 为 0、介于 0 与 1 之间、为 1 时各是什么行为；
5. 绕开训练器，只凭 tokenizer + 数据池 + 奖励函数手动驱动一个 `TextGenEnv`，并分别观察到「EOS 终止」与「步数终止」两种结局。

## 2. 前置知识

本讲要打开的，是上一讲（u2-l1）留下的两个黑盒之一：train split 那些带权重的 `(sample, weight)` 元组被 `TextGenEnv` 装进了采样器之后，到底经历了什么。先补齐三个概念。

**gym 的 `Env` 契约。** [gym](https://gym.openai.com/)（本仓库锁版 `gym==0.21.0`，见 [requirements.txt:L7](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/requirements.txt#L7)）是事实上的强化学习环境标准库。它规定每个环境类继承 `gym.Env` 并实现四个方法：

- `reset()`：开始一个新回合（episode），返回初始观测；
- `step(action)`：执行一个动作，返回 `(观测, 奖励, done, info)` 四元组；
- `render()` / `close()`：展示与清理（可以只写 `pass`）。

同时环境要声明两个「说明书」属性：`observation_space`（观测长什么样）和 `action_space`（合法动作集合）。**声明空间不是为了在运行时校验数据**，而是为了让强化学习算法库（这里是 stable-baselines3）知道该分配多大的缓冲区、动作有几维。

**强化学习术语 30 秒回顾。** 第 1 讲我们说过 RL4LMs 把文本生成建模成 MDP：状态 = prompt + 已生成前缀，动作 = 从词表选一个 token，一次完整生成 = 一个 episode，奖励通常在 episode 结束时按 NLG 指标稀疏打分。本讲会把这套对应关系逐字落到代码上。

**向量化环境（一句话版）。** `build_env` 并不直接返回一个 `TextGenEnv`，而是用 SB3 的 `make_vec_env` + `SubprocVecEnv` 把 **n_envs 份互相独立的 `TextGenEnv` 拷贝**装进多个子进程，对外呈现统一的批量接口：`vec_env.step(一批动作)` 同时推进所有副本。每个副本内部各有**自己的一份采样器和样本列表**。向量化是并行机制，不影响本讲的逐步逻辑，细节在第 7 单元 u7-l4 展开。

## 3. 本讲源码地图

| 文件 | 作用 |
| --- | --- |
| [rl4lms/envs/text_generation/env.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py) | 本讲核心：`TextGenEnv` 全文仅 180 行，观测/动作空间、`reset`、`step` 全在这 |
| [rl4lms/core_components/sampler.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/core_components/sampler.py) | `PrioritySampler`：样本按权重采样器，仅 41 行，纯 Python + numpy |
| [rl4lms/data_pools/text_generation_pool.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/text_generation_pool.py) | `Sample` 与 `TextGenPool`：环境吃进去的原料（上一讲主角，本讲只复用结论） |
| [rl4lms/envs/text_generation/observation.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py) | `Observation`：观测的真正载体，`reset`/`step` 都在调用它（下一讲 u2-l3 的主角，本讲只看接口） |
| [rl4lms/envs/text_generation/reward.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py) | `RewardFunction` / `BatchedRewardFunction` 两个抽象基类：`step` 调奖励函数的依据（第 3 单元深挖） |
| [rl4lms/envs/text_generation/test_reward.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_reward.py) | `RewardIncreasingNumbers`：合成任务的稀疏奖励，本讲实践任务用 |
| [rl4lms/envs/text_generation/test_datapool.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_datapool.py) | `TestTextGenPool`（注册名 `dummy_pool`）：合成任务的数据池 |
| [rl4lms/envs/text_generation/training_utils.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py) | `build_env`：YAML 的 `env` 配置块如何变成向量化环境 |
| [rl4lms/envs/text_generation/alg_wrappers.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py) | 环境的真正调用方：rollout 循环里逐 token 调 `env.step`（第 5 单元 u5-l1 精读） |
| [scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml) | 合成任务配置：`env` 块的参数实例 |
| [rl4lms/envs/common/base_env.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/common/base_env.py) | 另一个 `BaseEnv` 抽象基类——**注意：`TextGenEnv` 并不继承它**（见 4.1.3 的辨析） |

## 4. 核心概念与源码讲解

### 4.1 观测与动作空间：把「状态/动作」翻译成 gym 语言

#### 4.1.1 概念说明

强化学习算法库不认识「文本」。要让 PPO/A2C/TRPO/NLPO 能训练一个语言模型，必须先把文本生成的每一步翻译成 gym 能理解的两个说明书：**观测空间**（状态长什么样）和**动作空间**（每步能做什么）。

`TextGenEnv` 的答案是：

- **观测空间**是一个六键的 `Dict` 空间。每个键都是一个 `Box`（定长整数向量），三个描述 prompt，两个描述「已生成前缀」（代码里叫 context），两个描述两者拼接后的完整模型输入。
- **动作空间**是一个 `Discrete(n)`，即「从 0 到 n-1 里选一个整数」——这正好就是「从词表里选一个 token id」。

为什么观测必须是**固定长度**的六个键？源码注释说得很直白：SB3 对 `Dict` 观测的支持有限，往 rollout buffer 里存数据时要**按每个键分别拼接**，形状必须完全一致。而文本天然变长，所以 `TextGenEnv` 的做法是：一开始就声明满尺寸（prompt 按 `max_prompt_length` 补齐、生成前缀按 `max_episode_length` 补齐），用 **attention mask** 区分真实 token 和填充位。

#### 4.1.2 核心流程

先把 MDP 术语和代码实体一一对上：

| MDP/文本生成概念 | 代码里的实体 | 形状或类型 |
| --- | --- | --- |
| 状态 s：prompt + 已生成前缀 | `Observation` 对象（六键观测是它的张量化） | 见下表 |
| 动作 a：一个 token | `action_space = Discrete(n)` 里的整数 | 标量 int |
| 状态转移：前缀追加一个 token | `Observation.update(action, tokenizer)` | （下一讲精读） |
| 回合 episode：一次完整生成 | `reset()` → 若干次 `step()` → `done=True` | 最多 `max_episode_length` 步 |
| 奖励 r：NLG 指标打分 | `reward_function(...)` 的返回值 | float，稀疏时非结束步为 0 |

六个观测键的形状与含义（记 `P = max_prompt_length`、`T = max_episode_length`，均为构造参数）：

| 键 | 形状 | 含义 |
| --- | --- | --- |
| `prompt_or_input_encoded_pt` | `(P,)` | prompt 的 token id 序列（定长、补齐） |
| `prompt_or_input_attention_mask_pt` | `(P,)` | prompt 掩码：真实 token 位为 1、填充位为 0 |
| `context_encoded_pt` | `(T,)` | 已生成前缀的 token id 序列（生成侧缓冲区） |
| `context_attention_mask_pt` | `(T,)` | 生成前缀掩码 |
| `input_encoded_pt` | `(P+T,)` | prompt 与已生成前缀**拼接后的完整模型输入** |
| `input_attention_mask_pt` | `(P+T,)` | 拼接输入的掩码 |

以合成任务配置 `gpt2_ppo.yml` 的 `env` 块为例（`P=5`、`T=20`）：prompt 相关键形状 `(5,)`，context 相关键 `(20,)`，拼接键 `(25,)`。gpt2 的动作空间则是 `Discrete(50257)`。

#### 4.1.3 源码精读

先看类头与构造函数签名：

[rl4lms/envs/text_generation/env.py:L15-L27](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L15-L27) —— `class TextGenEnv(Env)`：直接继承 `gym.Env`（不是 `rl4lms/envs/common/base_env.py` 里那个 `BaseEnv`——那是给「特征化观测」环境预留的另一套抽象，`TextGenEnv` 没有用它，属于「存在但未被这条链路使用」的代码）。构造参数共 8 个：`tokenizer`、`reward_function`、`samples`（上一讲的 `(sample, weight)` 元组列表）、`max_episode_length=512`、`priority_scale=0.0`、`max_prompt_length=None`、`terminate_on_eos=False`、`context_start_token=None`、`prompt_truncation_side="left"`。

[rl4lms/envs/text_generation/env.py:L42-L50](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L42-L50) —— 参数落位：`max_episode_length` 存为 `self.max_steps`（每回合最多走几步）；`max_prompt_length` 若未传则退回 `tokenizer.model_max_length`（gpt2 为 1024，所以配置里显式传小值很必要）；`terminate_on_eos`、`context_start_token`（编码器-解码器模型专用，u2-l3 详讲）、截断方向都存成私有属性。

接着是两个空间的声明：

[rl4lms/envs/text_generation/env.py:L53-L80](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L53-L80) —— L54 取 `self._vocab_size = tokenizer.vocab_size`；L55-L80 用 `DictSpace` 声明六键观测。L57-L58 的注释解释了定长的原因（「sb3 support for DictObservation is limited，rollout buffer 按键拼接」）。注意 token id 类的 `Box` 上界写的是 `high=self._vocab_size`（真实 id 最大是 `vocab_size-1`，上界只是个宽松声明，SB3 不会据此做运行时校验）。

[rl4lms/envs/text_generation/env.py:L81-L88](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L81-L88) —— 动作空间默认 `Discrete(n=self._vocab_size)`；随后对模型名做**子串匹配**特判：`name_or_path` 含 `'mt5'` 则 n=250112，含 `'t5'` 则 n=32128。两个细节值得咀嚼：

1. **匹配顺序是有讲究的**：`'mt5'` 必须先判——字符串 `"mt5"` 本身包含 `"t5"`，若先判 `'t5'`，mT5 会被错误地套用 32128。
2. **注释与数值对不上**：注释说「rounding up to nearest power of 2」，但 32128 与 250112 都不是 2 的幂（\(2^{15}=32768 \neq 32128\)），它们实际是 128 的倍数（32128=128×251，250112=128×1954），且恰好等于 T5/mT5 模型 `config.vocab_size`（即 embedding 矩阵的真实行数，比 tokenizer 能表示的 token 数大，注释里链接的 HF issue #4875 讨论的正是 T5 分词器词表与模型词表尺寸不一致的问题）。**为什么动作空间必须按模型侧词表建**：策略从模型 logits 里采 token（第 4 单元会看到），若动作空间仍按较小的 `tokenizer.vocab_size` 建，模型就可能采样出落在 `Discrete` 范围之外的合法 token id。一个副作用：即便走到特判分支，观测空间 `Box` 的上界仍是 `tokenizer.vocab_size`（L54 只赋值一次），两处尺寸并不强行一致——再次说明空间声明只服务于缓冲区形状。

[rl4lms/envs/text_generation/env.py:L94-L97](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L94-L97) —— tokenizer 兜底与「副作用」：gpt2 没有 pad token，就借 EOS 充当（50256），随后把 `padding_side` 与 `truncation_side` 硬编码为 `"left"`（两行都带着 `TBD: configure this` 的注释——**左 padding 是本框架的既定假设**，不是可配置项；原因在下一讲 `_concat` 里自见分晓）。

[rl4lms/envs/text_generation/env.py:L99-L102](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L99-L102) —— 三个回合级状态变量全部置 `None`：`__current_sample`、`__current_obs`、`__time_step`。注意 Python 的**名字改写（name mangling）**：类内双下划线属性实际存成 `_TextGenEnv__current_obs`，你在类外写 `env.__current_obs` 会直接报属性不存在——这是刻意的私有化。

观测的「张量化」入口在 `Observation.to_dict()`：

[rl4lms/envs/text_generation/observation.py:L37-L50](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py#L37-L50) —— `reset`/`step` 返回给调用方的观测，就是这六个键：把 `Observation` 里的 torch 张量逐个 `.numpy().flatten()`，形状与 4.1.2 表格严格一致。`Observation` 本体还带文本字段（`context_text`、`target_or_reference_texts`、`action_history`、`meta_info`），但**不进观测字典**——它们只通过 `info` 字典和奖励函数流通（见 4.2）。

最后看配置如何变成环境：

[rl4lms/envs/text_generation/training_utils.py:L79-L95](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L79-L95) —— `build_env`：固定注入 `reward_function`、`tokenizer`、`samples` 三个参数，再把 YAML `env.args` 原样并入（`{**env_kwargs, **env_config.get("args", {})}`），最后 `make_vec_env(TextGenEnv, n_envs=..., vec_env_cls=SubprocVecEnv, env_kwargs=...)`。YAML 键 → 构造参数的完整对照：

| YAML（`env` 块） | 构造参数 | 默认值 |
| --- | --- | --- |
| （`n_envs`，`build_env` 自己消费，不传给环境） | — | 1 |
| `args.max_prompt_length` | `max_prompt_length` | `None` → `tokenizer.model_max_length` |
| `args.max_episode_length` | `max_episode_length` | 512 |
| `args.priority_scale` | `priority_scale` | 0.0 |
| `args.terminate_on_eos` | `terminate_on_eos` | `False` |
| `args.context_start_token` | `context_start_token` | `None` |
| `args.prompt_truncation_side` | `prompt_truncation_side` | `"left"` |

[scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml:L18-L23](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L18-L23) —— 合成任务只用了其中四个：`n_envs: 10`、`max_prompt_length: 5`、`max_episode_length: 20`、`terminate_on_eos: True`。第 1 单元强调过的纪律在这里再次显形：`max_episode_length: 20` 必须与 `alg.policy.args.generation_kwargs.max_new_tokens: 20` 对齐，否则环境先于模型结束回合，稀疏奖励就会算在半截文本上。

#### 4.1.4 代码实践

**实践目标**：亲手构造一个 `TextGenEnv`（不经过任何训练器），把六键观测空间的形状与构造参数逐一核对。

**操作步骤**：

1. 确认已完成第 1 单元的 `pip install -e .` 安装；
2. 新建脚本 `inspect_env_spaces.py`（**示例代码**，非仓库自带文件）：

```python
from transformers import AutoTokenizer
from rl4lms.envs.text_generation.env import TextGenEnv
from rl4lms.envs.text_generation.test_datapool import TestTextGenPool
from rl4lms.envs.text_generation.test_reward import RewardIncreasingNumbers

tokenizer = AutoTokenizer.from_pretrained("gpt2")   # 首次运行需联网下载分词器（几 MB，此后走本地缓存）
pool = TestTextGenPool.prepare(split="train", prompt="one two three", n_samples=5)
samples = [(sample, weight) for sample, weight in pool]   # 复刻 build_datapool 的拆包方式（u2-l1）
reward_fn = RewardIncreasingNumbers(min_tokens=20)

env = TextGenEnv(
    tokenizer=tokenizer,
    reward_function=reward_fn,
    samples=samples,
    max_episode_length=8,     # 故意调小，方便快速走完一个 episode
    max_prompt_length=6,
    terminate_on_eos=True,
)

print(env.observation_space)                 # 六键 Dict 空间
print(env.action_space)                      # Discrete(50257)
for key, space in env.observation_space.spaces.items():
    print(f"{key}: shape={space.shape}")

obs = env.reset()
for key, val in obs.items():
    print(f"实际观测 {key}: shape={val.shape}, dtype={val.dtype}")
```

3. 运行 `python inspect_env_spaces.py`。

**需要观察的现象**：

- `observation_space` 打印出一个 `Dict`，六键齐全；
- `context_encoded_pt` 的形状是 `(8,)`（等于 `max_episode_length`）、`prompt_or_input_encoded_pt` 是 `(6,)`、`input_encoded_pt` 是 `(14,)`（= 6 + 8）；
- `action_space` 为 `Discrete(50257)`。

**预期结果**：声明的空间形状与 `reset()` 返回的实际数组形状一一吻合（因为 `to_dict` 就是按这两个尺寸 pad 出来的）。gpt2 分词器下载需联网，若离线请先在有网环境跑一次以建立缓存。若把 `model_name` 换成 `t5-base`（`AutoTokenizer.from_pretrained("t5-base")`），`action_space` 应变为 `Discrete(32128)`——正好验证 4.1.3 的特判分支（需另下载 t5 分词器；具体数值**待本地验证**）。

#### 4.1.5 小练习与答案

**练习 1**：为什么六个键必须是定长？变长观测行不行？

**答案**：不行（在 SB3 这套管线里）。`Dict` 观测在 rollout buffer 里按每个键分别堆叠存储，形状必须恒定。`TextGenEnv` 的办法是按 `max_prompt_length` / `max_episode_length` 一次 pad 到满尺寸，用 attention mask 标出有效位。见 [rl4lms/envs/text_generation/env.py:L57-L58](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L57-L58) 的注释。

**练习 2**：gpt2 与 t5-base 的 `action_space` 分别是什么？为什么 t5 不直接用 `tokenizer.vocab_size`？

**答案**：gpt2 是 `Discrete(50257)`；t5-base 走特判分支得到 `Discrete(32128)`。因为 T5 模型的 embedding 表（`config.vocab_size`）大于分词器能表示的 token 数，策略采样出的部分合法 token id 会超出按 `tokenizer.vocab_size` 建立的动作空间。见 [rl4lms/envs/text_generation/env.py:L82-L88](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L82-L88)。

**练习 3**：如果 YAML 的 `env.args` 里**不写** `max_prompt_length`，观测空间会怎样？

**答案**：`max_prompt_length=None` 为假值，`_max_text_length` 退回 `tokenizer.model_max_length`（gpt2 为 1024），于是 prompt 键形状变成 `(1024,)`、拼接键 `(1024+T,)`。buffer 内存开销随之暴涨——这就是合成任务显式写 `max_prompt_length: 5` 的原因。见 [rl4lms/envs/text_generation/env.py:L45-L47](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L45-L47)。

### 4.2 reset 与 step：一个 episode 的完整生命周期

#### 4.2.1 概念说明

环境声明完「长什么样」，接下来是「怎么动」。gym 的回合模型是：

- `reset()`：开一个新 episode。对文本生成来说，就是**抽一条 `Sample`，把它的 prompt 编码成初始观测，把生成前缀清空、步数归零**；
- `step(action)`：生成一个 token。就是「把该 token 追加进已生成前缀 → 判断回合是否结束 → 调奖励函数打分 → 打包 info」。

两个容易忽略的设计点：

1. **奖励函数拿到的是 `Observation` 对象而不是六键字典**。文本、参考答案、动作历史都还在，所以奖励函数可以在 episode 结束时读到完整生成文本；
2. **`info` 字典不是可有可无的附件**。训练时 rollout 包装层要靠它里面的 `output` / `reference_text` / `prompt_text` / `meta_info` 给批式奖励回填、给日志统计供料。

#### 4.2.2 核心流程

`reset` 的流程：

```text
reset(sample=None):
    1. 若未显式传入 sample：从 PrioritySampler 按权重抽 1 条
    2. 当前观测 ← Observation.init_from_sample(
           sample, tokenizer, max_prompt_length, max_episode_length,
           prompt_truncation_side, context_start_token, sample.meta_data)
       （编码 prompt、初始化空的生成前缀、拼接出完整输入）
    3. time_step ← 0
    4. return 当前观测.to_dict()   # 六键 numpy 字典
```

`step` 的流程：

```text
step(action):                      # action = 一个 token id
    1. time_step += 1
    2. previous_obs ← 当前观测（动作前的状态 s）
    3. 当前观测 ← previous_obs.update(action, tokenizer)
       （生成前缀追加一个 token；具体张量操作是下一讲的内容）
    4. done ← (action == EOS 且 terminate_on_eos) 或 (time_step == max_steps)
    5. 奖励分两路：
       - 普通奖励函数：reward ← reward_function(previous_obs, action, 新观测, done, meta_info)
       - 批式奖励函数（BatchedRewardFunction）：reward ← -inf 占位
         （episode 结束后由 rollout 阶段统一批量计算并回填，见 u3-l2/u5-l1）
    6. info ← {output, action_history, reference_text, prompt_text,
              prev_output, meta_info}
    7. return (新观测.to_dict(), reward, done, info)
```

一个 episode 的完整生命周期：

```text
reset() ─┬─ step(a1) → (obs, r=0, done=False, info)      # 稀疏奖励：非结束步恒 0
         ├─ step(a2) → (obs, r=0, done=False, info)
         ├─ ……
         └─ done=True（EOS 终止 或 走满 max_steps）
                │
                ▼
      训练时：SB3 的 VecEnv 自动调用 reset，开始下一个 episode
      手动实验时：必须自己再调 reset()（环境不会自动重置）
```

`done` 的判定只有两个条件：**「动作是 EOS 且 `terminate_on_eos=True`」**，或**「步数走到 `max_steps`」**。注意第二个条件是 `==` 而不是 `>=`——若 done 之后不 reset 继续 step，`time_step` 会越过 `max_steps`，等值条件从此再也不成立（除非碰巧采到 EOS），回合会变成「僵尸回合」。这是一个值得亲手踩一次的坑（综合实践里安排了）。

#### 4.2.3 源码精读

先读 `reset`：

[rl4lms/envs/text_generation/env.py:L146-L170](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L146-L170) —— `reset` 全流程：L151-L152 若 `sample is None` 则 `self.sampler_for_replaying.sample(size=1)[0]` 按权重抽一条（机制见 4.3）；`sample` 参数其实还允许**显式指定样本**——但全仓库没有任何调用方传这个参数（rollout 走的是 VecEnv 的无参 reset），又一个「预留 API」；L156-L164 调 `Observation.init_from_sample` 把 `Sample` 变成观测，第 4、5 个实参正是 `self._max_text_length`（prompt 侧尺寸）与 `self.max_steps`（生成前缀侧尺寸）——**观测空间六键的形状就是在这里被坐实的**；L167 `time_step = 0`；L169-L170 返回 `to_dict()`。

[rl4lms/envs/text_generation/observation.py:L120-L177](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py#L120-L177) —— `init_from_sample` 一瞥（细节留给 u2-l3）：临时切换截断方向后把 prompt 编码 pad 到 `max_input_length`；生成前缀按 `max_context_length` 补空（seq2seq 模型若给了 `context_start_token` 则在末位放一个起始 token）；最后 `_concat` 拼出完整输入并组装 `Observation`。

再读 `step`，按四段走：

[rl4lms/envs/text_generation/env.py:L104-L111](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L104-L111) —— 步数计数；`previous_obs` 暂存动作前观测；真正的「状态转移」只有一行：`self.__current_obs.update(action, self.tokenizer)`。

[rl4lms/envs/text_generation/observation.py:L72-L118](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py#L72-L118) —— `Observation.update` 一瞥：把新动作写进 `action_history`；把 context 张量整体左移一位、末位写入新 token（L86-L93，**这就是「左 padding」假设的用武之地**——新 token 永远落在固定下标 `-1`）；L96-L97 用 `skip_special_tokens=True` 解码出新的 `context_text`；L100-L103 重新拼接完整输入；L106-L116 组装并返回**新的** `Observation`（不可变风格：旧观测不动）。

[rl4lms/envs/text_generation/env.py:L114-L116](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L114-L116) —— done 判定：`(action == self.tokenizer.eos_token_id and self._terminate_on_eos) or (self.__time_step == self.max_steps)`。两个要点：EOS 是否终止由配置说了算（`terminate_on_eos=False` 时 EOS 只是普通 token，照样被追加进前缀）；步数终止用等值比较（见 4.2.2 的坑）。

[rl4lms/envs/text_generation/env.py:L119-L132](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L119-L132) —— 奖励分两路。普通路：`isinstance(self.reward_function, BatchedRewardFunction)` 为假时，把 `(previous_obs, action, 新观测, done, 新观测.meta_info)` 喂给奖励函数——注意 `RewardFunction` 契约里第一个参数名叫 `current_observation`，docstring 却写「previous observation (s)」（[rl4lms/envs/text_generation/reward.py:L23-L45](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L23-L45)），**参数名有误导性，以 docstring 和 env 的传参顺序为准：奖励函数视角的「当前状态」是动作前的状态**。批式路：奖励直接置 `-inf` 占位（`inf` 来自 `from cmath import inf`，是个普通正无穷 float），真正的打分推迟到 episode 结束后由 [rl4lms/envs/text_generation/alg_wrappers.py:L57-L75](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L57-L75) 的 `compute_batched_rewards` 批量补上。另外这里还藏着一个分支：`reward_function is None` 时 reward 为 `None`——环境允许不挂奖励（评估等场景可能用得上），训练链路不会走到。

[rl4lms/envs/text_generation/env.py:L135-L144](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L135-L144) —— `info` 字典的六个键：`output`（当前完整生成文本）、`action_history`（逐 token 记录）、`reference_text`（参考答案）、`prompt_text`（原始 prompt）、`prev_output`（动作前文本，第一步恒为空串）、`meta_info`（任务附加信息）。它们不出现在观测空间里，却是批式奖励回填与 rollout 日志的数据源。

稀疏奖励长什么样？以合成任务为例：

[rl4lms/envs/text_generation/test_reward.py:L41-L51](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_reward.py#L41-L51) —— `RewardIncreasingNumbers.__call__`：`if done:` 才对 `current_observation.context_text`（episode 结束时的完整生成）打分，其余每一步都返回 0。这就是「非结束步 reward 恒 0」的出处。

最后看环境在训练时的真正调用方（只看两行，细节留给 u5-l1）：

[rl4lms/envs/text_generation/alg_wrappers.py:L152-L154](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L152-L154) 和 [rl4lms/envs/text_generation/alg_wrappers.py:L241-L248](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L241-L248) —— rollout 循环先 `self.env.reset()`（注意 `self.env` 是向量化环境，这里返回的是 n_envs 份堆叠观测），模型整批生成后**逐 token** 调 `self.env.step(actions)`，把环境给的任务奖励与 KL 奖励相加成总奖励。你在本讲手动驱动环境的体验，与训练循环里发生的事情在环境侧完全一致，只是动作来源不同：训练时来自策略模型，实践里来自随机数。

#### 4.2.4 代码实践（本讲主实践）

**实践目标**：绕开训练器，用 `dummy_pool` + `increasing_numbers` 奖励 + gpt2 分词器手动驱动 `TextGenEnv`，在**同一个环境**里分别触发「EOS 终止」与「步数终止」，看清 reward 与 `info['output']` 的逐步变化。

**操作步骤**：

1. 在 4.1.4 的脚本目录下新建 `drive_env.py`（**示例代码**）：

```python
from transformers import AutoTokenizer
from rl4lms.envs.text_generation.env import TextGenEnv
from rl4lms.envs.text_generation.test_datapool import TestTextGenPool
from rl4lms.envs.text_generation.test_reward import RewardIncreasingNumbers

tokenizer = AutoTokenizer.from_pretrained("gpt2")
pool = TestTextGenPool.prepare(split="train", prompt="one two three", n_samples=5)
samples = [(sample, weight) for sample, weight in pool]
reward_fn = RewardIncreasingNumbers(min_tokens=20)

env = TextGenEnv(tokenizer=tokenizer, reward_function=reward_fn,
                 samples=samples, max_episode_length=8,
                 max_prompt_length=6, terminate_on_eos=True)

def run_episode(forced_eos_at=None):
    obs = env.reset()
    done, t, rewards = False, 0, []
    while not done:
        # 动作 = 一个 token id：从动作空间里随机采样
        action = int(env.action_space.sample())
        if forced_eos_at is not None and t == forced_eos_at:
            action = tokenizer.eos_token_id          # 人为制造 EOS
        obs, reward, done, info = env.step(action)
        t += 1
        rewards.append(reward)
        print(f"t={t} action={action} reward={reward} done={done} output={info['output']!r}")
    print(f"  → 回合结束：步数={t}，最终奖励={rewards[-1]}，"
          f"终止动作={'EOS' if rewards and t == (forced_eos_at or 0) + 1 else '步数上限/其他'}")

print("=== 实验一：纯随机动作，等待「步数终止」 ===")
run_episode()                       # 8 步后 done=True（EOS 被随机采到的概率仅约 8/50257）

print("=== 实验二：第 3 步强制 EOS，观察「EOS 终止」 ===")
run_episode(forced_eos_at=2)        # t=3 时 action=EOS → 立即 done=True

print("=== 实验三：terminate_on_eos=False 时 EOS 只是普通 token ===")
env2 = TextGenEnv(tokenizer=tokenizer, reward_function=reward_fn,
                  samples=samples, max_episode_length=8,
                  max_prompt_length=6, terminate_on_eos=False)
obs = env2.reset()
done, t = False, 0
while not done:
    action = tokenizer.eos_token_id if t == 2 else int(env2.action_space.sample())
    obs, reward, done, info = env2.step(action)
    t += 1
    print(f"t={t} action={action} done={done} output={info['output']!r} "
          f"action_history 尾部={info['action_history'][-2:]}")
```

2. 运行 `python drive_env.py`。

**需要观察的现象**：

- 实验一：前 7 步 `reward` 全为 `0`（稀疏奖励），第 8 步 `done=True` 且 `reward` 变成非零分数（随机 token 几乎不可能构成递增数字序列，所以大概率仍是 0.0——这本身就是「随机策略拿不到分」的直观证据）；
- 实验二：`t=3` 这一步 `action=50256`（gpt2 的 EOS id），`done` 直接变 `True`，回合提前结束；`info['output']` 里看不到 EOS 本身（解码用了 `skip_special_tokens=True`），但 `info['action_history']` 里会有它；
- 实验三：`t=3` 采出 EOS 后 `done` 仍是 `False`，回合一路走到 `t=8` 才结束——EOS 被当作普通 token 追加进了前缀。

**预期结果**：三个实验分别对应 `done` 判定式的两个分支与其反面。随机数带来的具体生成文本因运行而异（可在 `env.reset()` 前加 `env.action_space.seed(0)` 固定），以上现象层面的结论**待本地验证**。首次运行需联网下载 gpt2 分词器。

#### 4.2.5 小练习与答案

**练习 1**：`max_episode_length=8` 且始终不采到 EOS，`reset` 之后要调用几次 `step` 才会 `done=True`？

**答案**：8 次。`time_step` 每步先自增再判定，第 8 步时 `time_step == max_steps` 成立。若第 k 步（k<8）采到 EOS 且 `terminate_on_eos=True`，则提前在第 k 步结束。

**练习 2**：`terminate_on_eos=False` 时模型生成了 EOS，这一步的观测和动作历史分别是什么样？

**答案**：EOS 被当作普通动作追加进 context 末位（`Observation.update` 一视同仁）；解码 `context_text` 时因 `skip_special_tokens=True` 而不可见，但 `action_history` 里能看到对应的 token 字符串（gpt2 为 `'<|endoftext|>'`）。见 [rl4lms/envs/text_generation/observation.py:L78-L97](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py#L78-L97)。

**练习 3**：done 之后忘了 reset、继续 step，会发生什么？

**答案**：环境不会自动重置。`time_step` 越过 `max_steps` 后，等值条件 `time_step == max_steps` 永远为假，回合进入「僵尸状态」——除非恰好采到 EOS（且 `terminate_on_eos=True`）否则永远不再 done；期间奖励函数还会以 `done=False` 被反复调用。训练时不会踩到这个坑，因为 SB3 的 VecEnv 在 done 后会自动调 reset；手动实验必须自己遵守「done → reset」的纪律。

### 4.3 优先级采样器：样本权重如何决定 reset 抽到谁

#### 4.3.1 概念说明

回忆上一讲的结尾：`build_datapool` 只给 **train split** 保留了 `(sample, weight)` 权重元组，环境构造时把它们逐条喂给 `PrioritySampler`。这个采样器回答的问题只有一个：**每次 `reset()` 该从训练集里抽哪条样本来生成？**

为什么需要权重？均匀抽每条样本等概率，是最常见的默认；但有些场景想让「更难/更重要/更易出错的样本」被更频繁地采样（类似 prioritized experience replay 的课程思想）。`PrioritySampler` 用一个参数 `priority_scale`（记作 \( \alpha \)）在「完全均匀」与「完全按权重」之间连续调节。

还有一个工程细节值得先知道：`np.random.choice` 默认**有放回**——同一 `Sample` 完全可能被连续多个 episode 重复抽中。

#### 4.3.2 核心流程

设样本 \( i \) 的权重为 \( w_i \)，被抽中的概率为：

\[ p_i = \frac{w_i^{\alpha}}{\sum_{j=1}^{N} w_j^{\alpha}}, \qquad \alpha = \texttt{priority\_scale} \]

- \( \alpha = 0 \)：所有 \( w_i^0 = 1 \)，退化为均匀采样，**权重完全失效**——这正是环境默认值（`priority_scale=0.0`）；
- \( 0 < \alpha < 1 \)：权重被「压缩」后仍生效（如 \( \alpha = 0.5 \) 相当于按 \( \sqrt{w} \) 采样），曲线介于两者之间；
- \( \alpha = 1 \)：完全按权重比例采样。

数据流一图流：

```text
TextGenPool.__getitem__ → (sample, weight=1.0)      # 权重的唯一来源（u2-l1）
        │  build_datapool 只对 train split 保留权重
        ▼
TextGenEnv.__init__ → sampler_for_replaying.add(sample, weight)   # 逐条入队
        │
        ▼
TextGenEnv.reset() → sampler.sample(size=1)[0]      # 按上式概率抽 1 条
```

#### 4.3.3 源码精读

[rl4lms/core_components/sampler.py:L6-L18](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/core_components/sampler.py#L6-L18) —— `PrioritySampler.__init__`：两条 `deque`（一条存样本、一条存权重，`maxlen` 默认无限）加一个 `priority_scale`。docstring 明说：0.0 是纯均匀、1.0 是纯优先级。

[rl4lms/core_components/sampler.py:L20-L22](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/core_components/sampler.py#L20-L22) —— `add(item, priority)`：样本与权重成对入队，顺序天然对齐。

[rl4lms/core_components/sampler.py:L24-L31](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/core_components/sampler.py#L24-L31) —— `sample(size)` 的四步：L25 实际抽样数取 `min(池大小, size)`（要 1 条而池为空也不崩，只是返回更少）；L26-L28 就是上面的公式——`np.array(权重) ** priority_scale` 再归一化；L29-L30 `np.random.choice(a=self.items, p=sample_probs, size=...)`，**没有传 `replace=False`，所以有放回**。

[rl4lms/core_components/sampler.py:L33-L37](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/core_components/sampler.py#L33-L37) 和 [rl4lms/core_components/sampler.py:L39-L40](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/core_components/sampler.py#L39-L40) —— `update`（按值找到样本、删除旧项、以新权重重新入队）和 `get_all_samples`：**全仓库没有任何调用方**（可用 `grep` 验证）。它们是留给「训练中途调权重」这类扩展的接口，与上一讲 `TextGenPool.split` 一样属于「存在的 API」而非「被使用的 API」。

回到环境侧把数据流闭环：

[rl4lms/envs/text_generation/env.py:L89-L91](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L89-L91) —— 构造函数末尾：`PrioritySampler(priority_scale=priority_scale)` 建采样器，随后 `for sample, weight in samples: add(...)` 逐条入队。注意 `samples` 参数的类型注解写的是 `Tuple[List[Sample], float]`，实际收到的是 `List[Tuple[Sample, float]]`——注解写反了，又一个「注解仅供参考」的实例。

[rl4lms/envs/text_generation/env.py:L151-L152](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L151-L152) —— `reset` 中唯一的使用点：`sample = self.sampler_for_replaying.sample(size=1)[0]`。

[rl4lms/envs/text_generation/env.py:L178-L179](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L178-L179) —— `add_sample`：运行时往采样器补样本的公开方法，训练链路同样无人调用（预留）。

权重到底从哪来、为什么现在「看不出来效果」？

[rl4lms/data_pools/text_generation_pool.py:L22-L26](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/text_generation_pool.py#L22-L26) —— 基类 `TextGenPool.__getitem__` 把权重**硬编码为 1.0**。既然所有内置数据池的权重都是 1，那么无论 `priority_scale` 设多少，采样概率都相等（\( 1^{\alpha} = 1 \)）——这套优先级机制当前在仓库里**没有实际生效的调用路径**，它的完整打开方式是：自定义数据池覆写 `__getitem__` 返回非 1 权重 + 在 `env.args` 里设 `priority_scale`。这是框架预留给「课程学习/难例加权」的扩展点。

[rl4lms/envs/text_generation/training_utils.py:L70-L76](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L70-L76) 和 [rl4lms/envs/text_generation/training_utils.py:L90-L94](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L90-L94) —— train 保留权重元组、val/test 丢弃权重的出处（上一讲已读），以及 `make_vec_env` 的 `n_envs`：向量化环境里**每个子进程副本各有一份完整的采样器与独立随机序列**，不同副本可能抽中同一条样本（有放回 + 各自独立）。

#### 4.3.4 代码实践

**实践目标**：不看环境、只用 `PrioritySampler` 本体，用频率统计验证 4.3.2 的概率公式，并体会 `priority_scale` 的调节效果。本实践**不需要联网、不需要下载模型**。

**操作步骤**：

1. 新建 `sampler_lab.py`（**示例代码**）：

```python
from collections import Counter
from rl4lms.core_components.sampler import PrioritySampler

# 四个"样本"，D 的权重明显更大
sampler = PrioritySampler(priority_scale=1.0)
for item, weight in zip(list("ABCD"), [1.0, 1.0, 1.0, 7.0]):
    sampler.add(item, weight)

N = 10000
for scale in [0.0, 0.5, 1.0]:
    sampler.priority_scale = scale
    draws = Counter(sampler.sample(size=N))    # 有放回抽 N 次
    freqs = {k: round(v / N, 3) for k, v in sorted(draws.items())}
    print(f"priority_scale={scale}: {freqs}")
```

2. 运行 `python sampler_lab.py`。

**需要观察的现象**：

- `priority_scale=0.0`：A/B/C/D 频率都在 0.25 附近——权重 7 完全被抹平；
- `priority_scale=0.5`：D 的频率约 0.47（理论值 \( \sqrt{7}/(3+\sqrt{7}) \approx 0.469 \)），其余三个各约 0.177；
- `priority_scale=1.0`：D 的频率约 0.70（理论值 \( 7/10 \)），其余三个各约 0.10。

**预期结果**：万次抽样下各频率与理论值的偏差应在 ±1% 量级（大数定律）。另一件事：把 `sample(size=N)` 里的 N 换成大于池大小的数（比如 100000），程序不会报错——因为 L25 先做了 `min(len(items), size)` 截断；但注意它**截断的是返回条数**，不影响有放回语义。具体数字**待本地验证**。

#### 4.3.5 小练习与答案

**练习 1**：把 `env.args.priority_scale` 配成 1.0，合成任务（`dummy_pool`）的采样行为会有变化吗？

**答案**：不会有任何变化。`TestTextGenPool` 继承基类 `__getitem__`，权重恒为 1.0，于是 \( p_i = 1^{\alpha}/4\cdot 1^{\alpha} = 1/N \)，任何 \( \alpha \) 下都是均匀采样。要让 priority_scale 生效，两件事缺一不可：非 1 权重（覆写 `__getitem__`）+ 非零 scale。见 [rl4lms/data_pools/text_generation_pool.py:L22-L26](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/text_generation_pool.py#L22-L26)。

**练习 2**：同一个样本可能连续两个 episode 被抽中吗？

**答案**：可能。`np.random.choice` 未设 `replace=False`，是有放回抽样（[rl4lms/core_components/sampler.py:L29-L30](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/core_components/sampler.py#L29-L30)）；且向量化环境下各子进程副本的采样器彼此独立，同一个样本完全可能在同一时刻被多个副本同时抽中。

**练习 3**：`PrioritySampler.update` 与 `env.add_sample` 在当前仓库里有调用方吗？这说明什么？

**答案**：都没有（`grep` 可证）。它们与 `TextGenPool.split`、`reset(sample)` 一样是「预留 API」：接口先于用例存在。读源码时把「定义了」和「被使用了」分开记，能避免误以为训练循环会动态调整样本权重。

## 5. 综合实践

**任务：给 `TextGenEnv` 写一份「episode 体检」脚本。** 要求把本讲三个模块串起来——观测空间的形状核对、reset/step 生命周期的两种终止、（可选）采样器的权重行为。

参考实现（**示例代码**）：

```python
# episode_checkup.py
from transformers import AutoTokenizer
from rl4lms.envs.text_generation.env import TextGenEnv
from rl4lms.envs.text_generation.test_datapool import TestTextGenPool
from rl4lms.envs.text_generation.test_reward import RewardIncreasingNumbers

tokenizer = AutoTokenizer.from_pretrained("gpt2")
pool = TestTextGenPool.prepare(split="train", prompt="", n_samples=50)   # 与 gpt2_ppo.yml 同款参数
samples = [(s, w) for s, w in pool]
reward_fn = RewardIncreasingNumbers(min_tokens=20)

env = TextGenEnv(tokenizer=tokenizer, reward_function=reward_fn,
                 samples=samples, max_episode_length=20,
                 max_prompt_length=5, terminate_on_eos=True)

records = []
for ep in range(5):
    obs = env.reset()
    done, t, last_reward, last_info = False, 0, None, None
    while not done:
        action = int(env.action_space.sample())
        obs, reward, done, info = env.step(action)
        t += 1
        if done:
            last_reward, last_info = reward, info
            # 注意：t==max_episode_length 且动作恰为 EOS 时两种原因同时成立，记作 eos
            reason = "eos" if action == tokenizer.eos_token_id else "steps"
    records.append((ep, t, reason, last_reward, last_info["output"]))

print(f"{'ep':<4}{'steps':<7}{'reason':<8}{'final_reward':<13}output")
for ep, t, reason, r, text in records:
    print(f"{ep:<4}{t:<7}{reason:<8}{r:<13}{text!r}")

# 附加实验：踩一次「僵尸回合」坑
obs = env.reset()
for i in range(25):                      # max_episode_length=20，故意多走 5 步
    obs, reward, done, info = env.step(int(env.action_space.sample()))
    if i < 22:
        continue
    print(f"超限第 {i-19} 步：done={done}")   # done 大概率一直是 False
```

**交付物**：

1. 脚本运行输出（5 条 episode 记录：步数、终止原因、最终奖励、生成文本）；
2. 一张手写或文本版的「YAML → 构造参数 → 空间形状」对照表（对照 4.1.3 的两个表格）；
3. 用三句话回答：
   - 为什么前 N-1 步的 reward 全是 0，只有最后一步可能有非零分？（提示：`RewardIncreasingNumbers` 的 `if done` 分支）
   - 附加实验里 done 为什么大概率一直是 False？训练时为什么不必担心？
   - `dummy_pool` 的权重恒为 1，这意味着 `priority_scale` 在本任务里是「无效旋钮」——要让一个数据池按「长度越长权重越高」采样，你会改哪个方法？

**验收标准**：episode 记录中 5 条几乎全是 `steps` 终止（随机采中 EOS 概率约 20/50257 ≈ 0.04%）；「僵尸回合」打印出至少 3 个 `done=False`；对照表能对上 `input_encoded_pt` 形状 = (5,) + (20,) = (25,)。以上**待本地验证**。

## 6. 本讲小结

- `TextGenEnv` 把文本生成翻译成 gym 语言：**六键定长 Dict 观测**（prompt 侧 `max_prompt_length`、生成侧 `max_episode_length`、拼接侧两者之和，配三对 attention mask）+ **`Discrete` 动作空间**（一个动作 = 一个 token id）；定长是 SB3 rollout buffer 按键拼接的硬要求。
- t5/mt5 的动作空间特判为 32128/250112（模型 embedding 表的真实行数，按子串匹配且 `mt5` 必须先判），否则模型采样出的部分合法 token id 会落在动作空间之外。
- `reset` = 按权重抽一条 `Sample` + `Observation.init_from_sample` 编码出满尺寸观测；`step` = 前缀追加一个 token（`Observation.update` 左移末位写入）→ 按「EOS 且开关打开，或步数走满」判 done → 调奖励函数（普通函数即时打分、批式函数先置 `-inf` 占位）→ 组装六键 `info`。
- 稀疏奖励的实现位置在奖励函数自己（`if done:` 才打分），环境对稀疏/逐步一视同仁；奖励函数拿到的「当前观测」其实是动作前的状态，参数名有误导。
- `PrioritySampler` 以 \( p_i = w_i^{\alpha}/\sum_j w_j^{\alpha} \) 采样：\( \alpha=0 \) 均匀、\( \alpha=1 \) 全按权重、中间连续插值；有放回采样。当前仓库所有内置池权重恒为 1，机制处于「预留未激活」状态。
- 环境有一批**存在但未被训练链路使用**的 API：`reset(sample=...)`、`add_sample`、`PrioritySampler.update`/`get_all_samples`、`reward_function=None` 分支——读源码时把「定义了」和「被用了」分开记账。

## 7. 下一步学习建议

本讲刻意只把 `Observation` 当黑盒用了三次（`init_from_sample`、`update`、`to_dict`），它的内部张量布局——prompt 如何被编码与左截断、context 为什么能「左移一位末位写入」、`_concat` 如何保持左 padding 拼接、seq2seq 的 `context_start_token` 到底改变了什么——正是下一讲 **u2-l3「状态的数据结构：Observation 的增量更新」** 的全部内容。学完那一讲，你就能画出每一步 `step` 前后六个张量的逐位变化图。

再往后（第 3 单元）我们会回到 `step` 里那条「`-inf` 占位」的支路：奖励函数与指标体系如何按 `RewardFunction` / `BaseMetric` 契约组织，批式奖励如何被回填。而 `step` 的调用方——rollout 循环的十个关键步骤——要到第 5 单元 u5-l1 才完整展开，届时本讲的 `info` 字典会再次登场。
