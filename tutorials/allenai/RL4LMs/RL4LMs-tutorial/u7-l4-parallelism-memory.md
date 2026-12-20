# 并行与显存优化

> 所属单元：u7 高级实践与二次开发 · 依赖讲义：u6-l1（装配一切：OnPolicyTrainer 精读）
> 建议先完成 u6-l1，再阅读本讲。

## 1. 本讲目标

学完本讲后，你应该能够：

1. 准确说出 `n_envs` 在 RL4LMs 里到底并行了什么（提示：**不是**模型前向），以及它如何同时影响「吞吐」与「每次策略更新的数据量」这两个看似矛盾的量。
2. 画出一次 rollout 的「批量生成 + 逐步回放」双拍结构，并能手算：一次迭代消耗多少环境步、调用多少次 `generate_batch`、包含多少个 episode、执行多少次优化器更新。
3. 解释 `apply_model_parallel` 开关的三种分支（模型并行 / `DataParallel` / 纯 CPU），各自的适用场景与代价，并知道为什么 `DataParallel` 帮不上 HF `generate` 阶段。
4. 掌握 PPO 对 `n_steps × n_envs` 与 `batch_size` 的整除检查，能按公式预估一套配置的显存与内存账本——尤其是几乎人人都会忽略的**词表级掩码缓冲区**——并据此调整 `max_prompt_length`、`max_new_tokens`、`n_envs`、`batch_size` 与 `apply_model_parallel`。

## 2. 前置知识

本讲是「性能视角」的复盘，需要以下概念。如果你对「流程」本身已经熟悉（学过 u5-l1 与 u6-l1），只需关注每节里「并行/批量/内存」的那条线。

**向量化环境（VecEnv）**：强化学习库通常把 N 份相同环境包成一个对象，对外表现为一个「批式环境」——`reset()` 一次返回 N 份观测，`step(actions)` 一次推进 N 份环境。stable-baselines3（下称 SB3）提供了多种实现，其中 `SubprocVecEnv` 用**多进程**实现：每个环境副本跑在一个独立的工作进程里，主进程通过管道把动作发过去、把观测/奖励收回来。

**模型并行 vs 数据并行**：这是 PyTorch 生态里两条完全不同的「多 GPU 路线」。

| 维度 | 模型并行（model parallel） | 数据并行（`torch.nn.DataParallel`） |
| --- | --- | --- |
| 切什么 | 把**一个模型**的层沿纵深切到多张卡 | 把**一个小批（minibatch）**沿 batch 维切到多张卡 |
| 前提 | 模型单卡放不下 | 模型每张卡都放得下 |
| 吞吐 | 不升反降（层间激活要跨卡搬运） | 可升（受复制开销与 GIL 限制） |
| 对批大小的要求 | 无 | 批大小 ≥ 卡数才能真正吃满卡 |

**KV 缓存**：解码器逐 token 生成时，会把历史 token 的 Key/Value 中间结果缓存起来避免重复计算，缓存形状随 `批大小 × 序列长度` 线性增长——这是 rollout 期显存的主要「流量项」之一。

**回顾 u6-l1 的两个结论**（本讲直接使用）：

- `OnPolicyTrainer._setup` 按依赖序调用六个 `build_*` 工厂，把 YAML 六个配置块翻译成运行时对象；`build_env` 产出向量化环境，`build_alg` 实例化算法。
- 一次迭代 = `alg.learn(n_envs × n_steps)` 个环境步 = 一轮 rollout 加一次 `train()`；循环变量 `epoch` 实为迭代号。

## 3. 本讲源码地图

| 文件 | 在本讲中的角色 |
| --- | --- |
| `rl4lms/envs/text_generation/training_utils.py` | `build_env` 工厂：把 `env` 配置块变成 `SubprocVecEnv`；`_n_steps_per_iter` 的步数语义 |
| `rl4lms/envs/text_generation/alg_wrappers.py` | 向量化环境的**消费方**：`generate_batch` 双拍流水线、buffer 尺寸、批式奖励结算位置 |
| `rl4lms/envs/text_generation/policy/causal_policy.py` | 模型并行 / `DataParallel` 的三分支；输入搬到 `first_device`；`to()` 覆写 |
| `rl4lms/envs/text_generation/policy/base_policy.py` | `apply_model_parallel` 参数定义；`generate()` 的设备放置与 `unwrap_model` |
| `rl4lms/envs/text_generation/policy/seq2seq_policy.py` | 同款并行分支的 seq2seq 版本（对照用） |
| `rl4lms/algorithms/ppo/ppo.py` | `batch_size` 与 `n_steps × n_envs` 的整除检查、minibatch 迭代 |
| `rl4lms/algorithms/common/maskable/buffers.py` | 词表级掩码缓冲区的内存分配（内存账本的隐藏大头） |
| `rl4lms/envs/text_generation/env.py` | 观测张量形状（内存公式中的 \( L_p \)、\( L_c \)）与词表大小 |
| `scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml` | 全讲示例配置与实验基准 |

## 4. 核心概念与源码讲解

### 4.1 向量化环境采样：n_envs 到底并行了什么

#### 4.1.1 概念说明

初学者的常见想象是：「`n_envs: 10` 意味着 10 个进程各跑一份 GPT-2，速度 ×10」。**这是错的。**GPT-2（policy/value/ref 三份模型）全部住在主进程里；`SubprocVecEnv` 的每个工作进程里只有一个轻量的 `TextGenEnv`——它的全部工作是：编码 prompt、更新观测、调用奖励函数打分。

那么 `n_envs` 到底改变了什么？三件事：

1. **批量维度**。rollout 的每个生成步，三路前向（policy/value/ref）与 HF `generate` 的批大小都等于 `n_envs`。GPU 前向处理批 2 与批 32 的耗时差距远小于 16 倍——批越大，单个 token 摊到的固定开销（kernel 启动、Python 循环）越低。
2. **环境侧并行**。奖励计算、tokenizer 操作发生在 `n_envs` 个工作进程里，主进程 `env.step()` 发出动作后**等所有工作进程都返回**（同步栅栏）。奖励越贵（例如基于神经网络的指标奖励），这项并行越值钱。
3. **更新规模**。rollout buffer 的容量是 \( n_{\text{envs}} \times n_{\text{steps}} \)——加大 `n_envs` 而 `n_steps` 不动，意味着每次策略更新消费更多转移。

所以「`n_envs` 影响吞吐还是更新」的完整答案是：**两者都影响，且后者常被忽略**。想让吞吐受益而保持更新规模不变，必须按比例调小 `n_steps`（见第 5 节综合实践的公平实验设计）。

#### 4.1.2 核心流程

承接 u5-l1 的「双拍流水线」，这里聚焦并行/批量视角：

```text
collect_rollouts:                        # 一轮 rollout = 填满一个 buffer
  rollout_buffer.reset()                 # 重新分配掩码数组（见 4.3）
  while buffer 未满:
      generate_batch():
          第一拍（主进程，GPU）:
              obs = env.reset()           # 唤醒 n_envs 个子进程 → n_envs 个 prompt
              gen  = policy.generate(obs) # 一次 HF generate，批 = n_envs
          第二拍（逐步回放，每步批 = n_envs）:
              for 每个生成步 t:
                  policy / value / ref 三路批量前向   # 主进程，no_grad
                  env.step(action_t)                 # 子进程并行算奖励
                  按 env 组装 TransitionInfo
          摊平进 1-D 扁平 buffer
  train()                                 # buffer 填满后立即触发
```

以 `gpt2_ppo.yml` 为例做一遍算术（`n_envs=10`、`n_steps=128`、`batch_size=64`、`n_epochs=5`、每回合最长 20 步）：

- buffer 容量 \( = 128 \times 10 = 1280 \) 个转移；
- 一次迭代 = `learn(1280)` = 恰好一轮 rollout + 一次 `train()`；
- `generate_batch` 调用次数 \( \approx \lceil 1280 / (10 \times 20) \rceil = 7 \) 次（若 episode 提前 EOS 结束，则单次产出更少、调用次数更多）；
- 每次调用 reset 全部 10 个环境 → 每次产生 10 个 episode → 每迭代约 70 个 episode；
- minibatch 数 \( = 1280 / 64 = 20 \) 个/epoch → 优化器步数 \( = 5 \times 20 = 100 \) 次/迭代。

一个容易忽略的细节：**最后一轮 `generate_batch` 会「溢出」buffer**。它为全部 `n_envs` 个环境生成完整 episode，多余的转移不进 buffer（有 `full` 守卫），但仍会进 `rollout_info` 统计。因此实际消耗的环境步可以略超 \( n_{\text{envs}} \times n_{\text{steps}} \)（上例中在 \( [1280, 1400) \) 区间内）。

#### 4.1.3 源码精读

**（1）`build_env`：把 `env` 配置块装配成 `SubprocVecEnv`。**

[rl4lms/envs/text_generation/training_utils.py:79-95](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L79-L95) 是 `build_env` 的全部实现：把 `reward_function`、`tokenizer`、`samples` 与 `env.args` 合并成 `env_kwargs`，交给 SB3 的 `make_vec_env`。关键调用在 [training_utils.py:90-94](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L90-L94)：

```python
env = make_vec_env(TextGenEnv,
                   n_envs=env_config.get("n_envs", 1),
                   vec_env_cls=SubprocVecEnv,
                   env_kwargs=env_kwargs)
```

`make_vec_env` / `SubprocVecEnv` 的 import 见 [training_utils.py:17-18](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L17-L18)。两个配置要点：

- `n_envs` 从 **`env` 块顶层**读取（[gpt2_ppo.yml:18-20](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L18-L20) 中 `n_envs: 10` 与 `args` 平级）。若误写进 `args`，它会经 [training_utils.py:84-89](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L84-L89) 一路传给 `TextGenEnv.__init__`，触发 `TypeError`（`TextGenEnv` 没有这个形参，签名见 [env.py:16-27](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L16-L27)）。
- `SubprocVecEnv` 为**每个环境副本启动一个独立工作进程**，环境对象（连同 `env_kwargs` 里捕获的整个训练样本列表与奖励函数实例）经多进程机制进入各个工作进程，各持一份。这带来一条内存代价：**若奖励函数在构造时就加载了指标模型，RAM 占用会随 `n_envs` 成倍复制**。例如 [reward.py:251-254](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L251-L254) 中 `BERTScoreRewardFunction.__init__` 立即创建 `BERTScoreMetric`。这正是 u3-l2 介绍的批式奖励的优势之一：`BatchedRewardFunction` 的实际打分由 rollout 包装器**在主进程**统一结算（[alg_wrappers.py:290-295](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L290-L295) 调用 `compute_batched_rewards`），子进程只做 `-inf` 占位，不需要复制重指标模型。

**（2）`generate_batch`：批量维度在哪里出现。**

[alg_wrappers.py:141-163](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L141-L163) 是第一拍：`self.env.reset()` 一次唤醒全部子进程；`policy.generate(input_ids, attention_mask, ...)` 把 `n_envs` 个 prompt 打包成一次 HF generate——**生成批 = `n_envs`**。

第二拍的循环头在 [alg_wrappers.py:177-183](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L177-L183)：`zip` 遍历逐步动作张量（每张形状为 `(n_envs,)`）。[alg_wrappers.py:185-239](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L185-L239) 在 `no_grad` 下做三路批量前向——注意三条 KV 缓存链 `policy_past_state` / `value_past_state` / `ref_past_state` **同时存活**（声明于 [alg_wrappers.py:168-170](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L168-L170)），这是 4.3 节显存公式里「×3」的来源。

[alg_wrappers.py:241-248](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L241-L248) 是环境侧：`self.env.step(actions)` 把 `(n_envs,)` 动作发给子进程并行打分，随后 `self.num_timesteps += self.env.num_envs` 记账。之后 [alg_wrappers.py:250-275](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L250-L275) 用 `unpack_observations` 把批式观测拆回逐环境的 dict。

**（3）buffer 守卫与「溢出」语义。**

外层 `while not rollout_buffer.full` 循环见 [alg_wrappers.py:382-386](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L382-L386)。摊平写入时，统计追加（[alg_wrappers.py:302-310](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L302-L310)）是**无条件**的，而 `rollout_buffer.add` 被 `if not rollout_buffer.full` 守卫（[alg_wrappers.py:312-321](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L312-L321)）——这就是 4.1.2 中「溢出转移只进统计不进训练」的代码依据。

**（4）迭代步数账本。**

[training_utils.py:174](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L174) 定义 `self._n_steps_per_iter = self._env.num_envs * self._alg.n_steps`；[training_utils.py:200-205](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L200-L205) 每个迭代调用 `self._alg.learn(self._n_steps_per_iter)`。buffer 容量与此严格一致（[alg_wrappers.py:113-121](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L113-L121)，注意固定 `n_envs=1` 的 1-D 扁平化，回顾 u5-l1）。

#### 4.1.4 代码实践

**实践目标**：不启动训练，亲眼确认「1 个主进程 + `n_envs` 个工作进程」的结构，并观察批式观测的形状。

**操作步骤**：

1. 在仓库根目录写一个临时脚本（示例代码，不属于项目源码）：

```python
# 示例代码：观察向量化环境的进程结构与观测形状
from transformers import AutoTokenizer
from stable_baselines3.common.env_util import make_vec_env
from stable_baselines3.common.vec_env import SubprocVecEnv
from rl4lms.envs.text_generation.env import TextGenEnv
from rl4lms.envs.text_generation.registry import RewardFunctionRegistry
from rl4lms.data_pools.text_generation_pool import Sample

tokenizer = AutoTokenizer.from_pretrained("gpt2")
tokenizer.pad_token = tokenizer.eos_token            # 与 build_tokenizer 的做法一致
reward_fn = RewardFunctionRegistry.get("increasing_numbers", {"min_tokens": 20})
samples = [(Sample(str(i), f"prompt {i}", [str(i + 1)], {}), 1.0) for i in range(10)]

env = make_vec_env(TextGenEnv, n_envs=3, vec_env_cls=SubprocVecEnv, env_kwargs={
    "reward_function": reward_fn, "tokenizer": tokenizer, "samples": samples,
    "max_episode_length": 8, "max_prompt_length": 5, "terminate_on_eos": True,
})
print("num_envs =", env.num_envs)
obs = env.reset()
print({k: v.shape for k, v in obs.items()})
```

2. 运行脚本前先记下主进程 PID（或直接在脚本里 `import os; print(os.getpid())`）。
3. 在 `env.reset()` 之后、脚本退出之前加一句 `input("回车前查看子进程...")`，然后另开一个终端执行 `ps -o pid,ppid,cmd --ppid <主进程PID>`。

**需要观察的现象**：

- `num_envs = 3`；`obs` 是一个 dict，六个键的形状分别是 `(3, 5)`、`(3, 5)`、`(3, 8)`、`(3, 8)`、`(3, 13)`、`(3, 13)`——批维度 3 出现在第一维（对照 u2-l2 的单环境形状 `(1, L)`）。
- `ps` 输出中出现 3 个以同一父进程为 `ppid` 的 Python 工作进程；多进程启动器（SB3 默认走 forkserver/spawn 一系）自身还会有少量辅助进程。

**预期结果**：工作进程数量随 `n_envs` 变化；把 `n_envs` 改成 1 与 8 各跑一次，进程数随之变化。`ps` 的具体进程清单因平台与 Python 版本而异，**待本地验证**。

**思考题（可选）**：把 `n_envs` 加到 50，用 `ps` 观察 RSS（常驻内存）总量如何变化，体会 4.1.3 中「环境对象随子进程复制」的代价。

#### 4.1.5 小练习与答案

**练习 1**：把 `gpt2_ppo.yml` 的 `n_envs` 从 10 改成 40、其余不动，每迭代的优化器步数变成多少？

**答案**：buffer 容量 \( = 128 \times 40 = 5120 \)，minibatch 数 \( = 5120/64 = 80 \) 个/epoch，优化器步数 \( = 5 \times 80 = 400 \) 次/迭代（原来 100 次）。同时每迭代环境步从 1280 涨到 5120、每迭代 episode 数约从 70 涨到 280——**更新规模与日志颗粒度都变了**，这正是「`n_envs` 影响更新」的含义。

**练习 2**：在保持 `n_envs × n_steps = 640` 不变的前提下（`n_envs=2, n_steps=320` vs `n_envs=8, n_steps=80`），加大 `n_envs` 改善了什么？不改变什么？

**答案**：改善——生成批从 2 到 8（GPU 前向批维度更大）、奖励计算与编码的子进程并行度从 2 到 8、每迭代 `generate_batch` 调用次数从约 16 次降到 4 次。不改变——每迭代转移总数 640、minibatch 数（640/64=10）、优化器步数（50）、episode 总数（32）。两组实验的 `ep_rew` 曲线因此可直接对比。

**练习 3**：为什么用 BERTScore / BLEURT 这类重指标当奖励时要小心加大 `n_envs`？

**答案**：子进程中的 `TextGenEnv` 各持一份奖励函数及其内部指标模型，RAM 随 `n_envs` 线性复制；改用批式奖励（继承 `BatchedRewardFunction`）可以把打分挪回主进程统一结算，避开复制（见 4.1.3 第（1）点）。

### 4.2 模型并行与数据并行：apply_model_parallel 的三分支

#### 4.2.1 概念说明

`LMActorCriticPolicy` 构造函数里有 `apply_model_parallel: bool = True`（[base_policy.py:108-116](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L108-L116)，默认 True；causal 子类的同名参数见 [causal_policy.py:37-52](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L37-L52)，YAML 里对应 [gpt2_ppo.yml:40-41](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L40-L41)）。但这个开关并不只有「开/关」两种结果，实际是三分支：

1. **模型并行**：CUDA 可用、`apply_model_parallel=True`、且模型 `is_parallelizable`（HuggingFace 属性，GPT-2 与 T5 族在 transformers 4.18 中都实现了 `parallelize()`）→ 对 policy/ref/value 三份模型调用 HF 的 `parallelize()`，把层沿纵深铺到可见的多张卡上。**适用场景：单卡放不下的大模型**（例如论文里用 T5-3B/11B 做实验）。代价：每个层间激活都要跨卡搬运，单 token 延迟上升、吞吐不升。
2. **数据并行**：CUDA 可用，但上面两个条件任一不满足 → 三份模型连同 value head 包进 `torch.nn.DataParallel`。**适用场景：模型单卡放得下、想提升吞吐**。代价：每次前向要把模型复制（broadcast）到各卡、输出 gather 回 0 号卡，且要求批大小 ≥ 卡数。
3. **纯 CPU**：`torch.cuda.is_available()` 为假 → 整个分支跳过，什么都不做。合成任务在无 GPU 机器上就落在这里。

还有一个**关键隐蔽事实**：`DataParallel` 模式下，rollout 的批量生成阶段根本用不上多卡。原因在 4.2.3 第（3）点——`generate()` 通过 `unwrap_model` 拆掉 `DataParallel` 再调用 HF `generate`，整个过程只在 0 号卡上跑。`DataParallel` 只对第二拍的逐步三路前向和训练期的 `evaluate_actions`（批大小分别是 `n_envs` 与 `batch_size`）起作用。

#### 4.2.2 核心流程

三分支的判定与后续数据流：

```text
_build_model_heads(model_name):
    载入 policy / value 两份预训练模型，ref = deepcopy(policy) 并冻结
    if CUDA 可用:
        if apply_model_parallel 且 policy.is_parallelizable:
            三份模型 .parallelize()      # 层切到多卡；value_head 单独 .to(device)
        else:
            三份模型 + value_head 包进 DataParallel
    else:
        什么都不做（纯 CPU）

每次前向（_prepare_inputs_for_model）:
    if 模型并行生效:
        把输入张量搬到 model.transformer.first_device   # 第一层所在的卡
    else:
        输入留在原地（DataParallel 在 forward 时自动 scatter）

generate()（第一拍整批生成）:
    输入搬到 get_policy_first_device()
    unwrap_model(policy_model).generate(...)            # DataParallel 在这里被绕开
```

设备语义上的一个不对称：模型并行下模型不能整体 `.to(device)`——层被钉死在各自的卡上，所以策略覆写了 `to()`，只搬 value head。

#### 4.2.3 源码精读

**（1）三分支本体。**

[causal_policy.py:81-94](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L81-L94)：

```python
# apply model parallel
if torch.cuda.is_available():
    if self._apply_model_parallel and self._policy_model.is_parallelizable:
        self._policy_model.parallelize()
        self._ref_model.parallelize()
        self._value_model.parallelize()
        self._value_head = self._value_head.to(self.device)
    else:  # else defaults to data parallel
        self._policy_model = torch.nn.DataParallel(self._policy_model)
        ...
```

这段先建好「同源三网络」（回顾 u4-l2），再按条件二选一。seq2seq 有一份逐行同构的分支：[seq2seq_policy.py:79-92](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/seq2seq_policy.py#L79-L92)。NLPO 的 masked 策略给第四份模型（mask 模型）做了同样的分支：[causal_policy.py:367-374](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L367-L374)——注意 NLPO 下显存还要再加一份模型副本。

**（2）输入放置：`first_device`。**

模型并行下，第一层可能在 1 号卡，输入必须送到它手上。[causal_policy.py:96-114](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L96-L114) 的 `_prepare_inputs_for_model` 把所有张量输入搬到 `model.transformer.first_device`。这个「首卡」由 [causal_policy.py:257-263](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L257-L263) 暴露：

```python
def get_policy_first_device(self):
    return (
        self._policy_model.transformer.first_device
        if self._apply_model_parallel
        and unwrap_model(self._policy_model).is_parallelizable
        else "cuda"
    )
```

seq2seq 的对应版本在 [seq2seq_policy.py:327-332](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/seq2seq_policy.py#L327-L332)，走编码器的 `first_device`。两族的 else 分支有个微妙差别：causal 硬编码返回字符串 `"cuda"`，seq2seq 返回 `self.device`——这暗示 causal 版默认「有 GPU 才有意义」。

**（3）generate 为什么绕开 DataParallel。**

[base_policy.py:229-235](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L229-L235)：

```python
gen_output = unwrap_model(self._policy_model).generate(
    inputs=input_ids.to(self.get_policy_first_device()),
    attention_mask=attention_mask.to(self.get_policy_first_device()),
    return_dict_in_generate=True, ...
```

`unwrap_model`（来自 transformers）会把 `DataParallel` 拆回内层模型，于是整批 HF `generate` 只在 0 号卡上执行；同时输入按 `get_policy_first_device()` 放置——模型并行时送到首卡，让数据顺着层的分布流过所有卡。这条就是 4.2.1「关键隐蔽事实」的代码出处。`get_language_model` 同样 unwrap（[base_policy.py:265-266](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L265-L266)），最终保存的也是拆包后的语言模型。

**（4）`to()` 覆写：模型并行下模型不可整体搬移。**

[causal_policy.py:274-279](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L274-L279)（seq2seq 版本 [seq2seq_policy.py:252-257](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/seq2seq_policy.py#L252-L257)）：

```python
def to(self, device: str):
    if self._apply_model_parallel:
        self._value_head = self._value_head.to(device)
        return self
    else:
        return super().to(device)
```

SB3 的 `OnPolicyAlgorithm._setup_model` 构造策略后会调用 `policy.to(self.device)`，这里的覆写保证模型并行布局不被破坏。

**（5）一个换新模型时的移植陷阱。**

对比两处条件：`_build_model_heads` 的判定是 `self._apply_model_parallel **且** is_parallelizable`，而 `to()` 的判定只看 `self._apply_model_parallel`（causal/seq2seq 两族相同）。如果换用一个 `is_parallelizable=False` 的模型且保持 `apply_model_parallel: True`，`_build_model_heads` 会走 `DataParallel` 分支，`to()` 却仍按模型并行路径只搬 value head——被包裹的模型不会被移到 GPU，`DataParallel` 前向时可能报「参数不在 device_ids[0]」之类的错误。RL4LMs 支持的 GPT-2 / T5 两族都带 `parallelize()` 实现，正常使用踩不到；但给框架接入新模型族时（u7-l3 的定制策略场景）要警惕这个条件错位。该错误的具体表现**待本地验证**。

#### 4.2.4 代码实践

**实践目标**：亲手看清三种分支给 `_policy_model` 留下的「类型指纹」。

**操作步骤**：

1. 写如下脚本（示例代码，沿用了 u4-l2 实践的构造方式，把六个观测键按 u2-l2 的形状建好）：

```python
# 示例代码：观察 apply_model_parallel 分支的类型指纹
import torch
from gym.spaces.dict import Dict as DictSpace
from gym.spaces import Discrete, Box
from rl4lms.envs.text_generation.policy.causal_policy import CausalLMActorCriticPolicy
from transformers.modeling_utils import unwrap_model

Lp, Lc, V = 5, 8, 50257
obs_space = DictSpace({
    "prompt_or_input_encoded_pt": Box(0, V, (Lp,)),
    "prompt_or_input_attention_mask_pt": Box(0, 1, (Lp,)),
    "context_encoded_pt": Box(0, V, (Lc,)),
    "context_attention_mask_pt": Box(0, 1, (Lc,)),
    "input_encoded_pt": Box(0, V, (Lp + Lc,)),
    "input_attention_mask_pt": Box(0, 1, (Lp + Lc,)),
})
for flag in (True, False):
    policy = CausalLMActorCriticPolicy(
        obs_space, Discrete(V), lambda _: 1e-5,   # lr_schedule
        model_name="gpt2", apply_model_parallel=flag)
    print("apply_model_parallel =", flag,
          "| cuda:", torch.cuda.is_available(),
          "| type(_policy_model):", type(policy._policy_model).__name__,
          "| type(_value_head):", type(policy._value_head).__name__,
          "| unwrap:", type(unwrap_model(policy._policy_model)).__name__)
```

2. 在**无 GPU** 的机器上运行并记录输出；若**有 GPU**（理想是多卡），再运行一次记录输出。

**需要观察的现象与预期结果**：

- 无 GPU：`torch.cuda.is_available()` 为 False，两个 flag 下 `_policy_model` 都是 `GPT2LMHeadModel`、`_value_head` 都是 `Linear`——分支整体被跳过，模型留在 CPU。
- 有 GPU 且 `apply_model_parallel=True`：`_policy_model` 仍是 `GPT2LMHeadModel`（`parallelize()` 原地改布局、不换类型），多卡时可用 `nvidia-smi` 观察各卡都分到了层；单卡时所有层都落在 `cuda:0`。
- 有 GPU 且 `apply_model_parallel=False`：`_policy_model` 变为 `DataParallel`，`unwrap` 后仍是 `GPT2LMHeadModel`。
- GPU 侧的具体显存分布**待本地验证**。
- 进阶观察（无 GPU 也值得做）：调用 `policy.get_policy_first_device()` 并记录返回值。当 CUDA 不可用时，causal 版可能返回 `"cuda"` 字符串（else 分支）或取决于 transformers 内部 `first_device` 属性是否存在于未并行化的模型——两种结果分别对应什么后果（`.to("cuda")` 报错 / 访问缺失属性报错）？**待本地验证**。这个小实验能帮你理解：4.2.1 的三分支本质上是「为 GPU 设计」的，纯 CPU 下相关路径只是恰好无害。

#### 4.2.5 小练习与答案

**练习 1**：4 张卡、单卡放得下 GPT-2，目标是提高训练吞吐，选哪种并行？怎么配？

**答案**：数据并行——`apply_model_parallel: False`。模型并行不提升吞吐（层间跨卡搬运），只解决「单卡放不下」。同时注意 rollout 第二拍的批是 `n_envs`、训练期 minibatch 是 `batch_size`，两者都应 ≥ 卡数，否则有卡分不到数据。

**练习 2**：想用 T5-11B 做实验但单卡只有 24 GB，怎么选？代价是什么？

**答案**：`apply_model_parallel: True` 走模型并行，把三份模型（policy/value/ref，NLPO 还有 mask 模型）的层铺到多张卡上。代价是每个生成步的激活都要跨卡流动，单 token 延迟显著上升；且「generate 单卡限制」在模型并行下不存在（unwrap 不影响已并行化的模型，数据从首卡流入、逐卡流过）。

**练习 3**：为什么说「DataParallel 模式下把 `n_envs` 从 2 提到 8」对 generate 阶段的多卡利用没有帮助？

**答案**：`generate()` 经 `unwrap_model` 拆掉 `DataParallel` 后在 0 号卡单卡执行（[base_policy.py:229-235](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L229-L235)）；加大 `n_envs` 只加大了单卡 generate 的批维度。`DataParallel` 仅在第二拍三路前向（批 = `n_envs`）与训练期 `evaluate_actions`（批 = `batch_size`）生效。

### 4.3 批量、整除关系与显存取舍

#### 4.3.1 概念说明

一次迭代里同时存在**四个不同的「批量」**，它们互相独立、各管一件事：

| 名称 | 取值来源 | 控制什么 | 增大时的主要代价 |
| --- | --- | --- | --- |
| 生成批 | `env.n_envs` | rollout 每个 GPU 前向的批维度 | KV 缓存与激活显存线性增长 |
| buffer 容量 | \( n_{\text{steps}} \times n_{\text{envs}} \) | 每次策略更新消费的转移数 | 主机内存（观测 + 掩码缓冲）、每迭代耗时 |
| 训练 minibatch | `alg.args.batch_size` | 每步优化器更新的稳定性 | 训练期激活显存 |
| 评估批 | `train_evaluation.eval_batch_size` | 评估期 generate 的批维度 | 评估时的显存尖峰（可能 OOM） |

同时还要区分**主机内存（RAM，rollout buffer 所在地）**与**显存（VRAM，模型与激活所在地）**——很多人调参时只盯着后者，而 RL4LMs 恰好有一个藏得很深的 RAM 大户（见 4.3.2）。

#### 4.3.2 核心流程

**整除算术。**记 \( B = n_{\text{steps}} \times n_{\text{envs}} \)（buffer 容量），则：

\[ \text{minibatch 数/epoch} = \frac{B}{\text{batch\_size}}, \qquad \text{优化器步数/迭代} = n_{\text{epochs}} \times \frac{B}{\text{batch\_size}} \]

PPO 要求：`batch_size > 1`（`normalize_advantage=True` 时的硬断言）、\( B > 1 \)（硬断言）、`batch_size` 整除 \( B \)（仅警告，不阻断）。不能整除时每 epoch 会出现一个大小为 \( B \bmod \text{batch\_size} \) 的「尾批」；若尾批恰好只有 1 个样本，优势归一化 \( (a - a)/(0 + \varepsilon) = 0 \) 会让该 minibatch 的策略梯度项退化为 0（值损失仍会更新）——不致命，但浪费。**建议始终让 `batch_size` 整除 \( B \)。**

**主机内存公式。**记 \( L_p \) = `max_prompt_length`、\( L_c \) = `max_episode_length`、\( V \) = 词表大小：

\[ \text{观测内存} \approx B \times 4(L_p + L_c) \times 4\,\text{B（float32 六键合计）} \]

\[ \text{掩码内存} = B \times V \times 8\,\text{B} \quad (\texttt{np.ones} 默认 float64) \]

第二条是最反直觉的发现：rollout 包装器对**所有**算法统一使用可掩码 buffer（u5-l1 已见过 `n_envs=1` 的扁平化），它为每个转移预留一整行**词表大小**的掩码——即使 PPO 从不使用掩码（恒为全 1）。以 `gpt2_ppo.yml` 为例（\( B = 1280 \)，GPT-2 词表 50257）：

\[ 1280 \times 50257 \times 8\,\text{B} \approx 515\,\text{MB} \]

而观测内存只有 \( 1280 \times 4 \times 25 \times 4\,\text{B} \approx 0.5\,\text{MB} \)——**掩码缓冲区比观测大一千倍**，且每次 rollout 开始都会重新分配一遍。换更大的 `n_envs × n_steps` 或更大的词表（T5 约 3.2 万；mT5 在 [env.py:81-85](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L81-L85) 中取整到 250112）时，这一项会迅速膨胀到 GB 级。

**显存公式（causal 族）。**静态部分是三份 fp32 模型权重 + policy/value 两份的 Adam 状态；动态部分是 KV 缓存与激活，rollout 第二拍有三条缓存链同时存活：

\[ \text{KV 显存} \approx 3 \times n_{\text{envs}} \times (L_p + L_c) \times 2 \times n_{\text{layers}} \times d_{\text{hidden}} \times 4\,\text{B} \]

（GPT-2：12 层、hidden 768，上例约几十 MB；随模型规模线性放大，注意力计算量还随 \( (L_p + L_c)^2 \) 平方增长。）因此显存的三个主要旋钮是：模型规模（换小模型）、\( n_{\text{envs}} \)（生成批）、\( L_p + L_c \)（即 `max_prompt_length` 与 `max_new_tokens`——后者必须与 `max_episode_length` 对齐，见 [gpt2_ppo.yml:43-44](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L43-L44) 的注释与 [gpt2_ppo.yml:21-22](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L21-L22) 的 `max_episode_length`）。

#### 4.3.3 源码精读

**（1）PPO 的三条检查。**

[ppo.py:132-157](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L132-L157) 集中了全部三检查。[ppo.py:134-137](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L134-L137) 是 `batch_size > 1` 断言（引用 SB3 issue #440：优势归一化在单样本 minibatch 上会产生数值问题）；[ppo.py:142-156](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L142-L156) 是 \( B > 1 \) 断言加整除警告，警告原文给出了「每 `untruncated_batches` 个完整 minibatch 后跟一个大小 `buffer_size % batch_size` 的尾批」并**建议** `batch_size` 取 \( B \) 的因子。类 docstring 对 `n_steps` 的解释（buffer 尺寸公式）见 [ppo.py:32-35](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L32-L35)。

由于这些检查写在 `__init__` 里，它们在 `OnPolicyTrainer` 构造阶段就会执行：`build_alg`（[training_utils.py:98-123](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L98-L123)）→ `wrap_onpolicy_alg` 的动态类 `__init__` → `super().__init__(**alg_kwargs)`（[alg_wrappers.py:107-108](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L107-L108)）→ PPO 构造器。**fail-fast**：断言失败时训练还没开始。

minibatch 的实际消费点在 [ppo.py:200-204](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L200-L204)：外层 `n_epochs` 循环、内层 `rollout_buffer.get(self.batch_size)`。

同类检查的分布：TRPO 有一份逐行几乎相同的警告逻辑（[trpo.py:142-153](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L142-L153)）；`a2c.py` 与 `nlpo.py` 中没有这段代码（可用 grep 自行核实——A2C 整批消费 buffer，不切 minibatch，见 u5-l4）。

**（2）掩码缓冲区的分配。**

[alg_wrappers.py:113-121](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L113-L121) 以 `self.n_steps * self.env.num_envs` 为容量构造 `MaskableDictRolloutBuffer`。分配发生在每次 `collect_rollouts` 开头的 `rollout_buffer.reset()`（[alg_wrappers.py:366-370](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L366-L370)），它触发 [buffers.py:161-174](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/maskable/buffers.py#L161-L174)：

```python
if isinstance(self.action_space, spaces.Discrete):
    mask_dims = self.action_space.n          # 词表大小！
...
self.action_masks = np.ones(
    (self.buffer_size, self.n_envs, self.mask_dims))  # 默认 float64
```

这就是 4.3.2 公式的出处——`mask_dims` 对离散动作空间就是词表大小，且 `np.ones` 不指定 dtype 时默认 float64。这是「一套 rollout 包装器服务四个算法」的内存代价：只有 NLPO 真正往里写掩码，其余算法存的全是默认全 1。

**（3）观测形状的源头与「忘配 max_prompt_length」陷阱。**

[env.py:42-47](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L42-L47)：`max_steps = max_episode_length`；而 `max_prompt_length` 为 None 时回落到 `tokenizer.model_max_length`——GPT-2 是 **1024**。六键空间形状（\( L_p \)、\( L_c \)、\( L_p + L_c \) 各两条）见 [env.py:55-80](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L55-L80)。注意：在 `OnPolicyTrainer` 的配置路径上，[training_utils.py:170-171](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L170-L171) 用直接下标读取这两个键，所以 YAML 里**必须**显式写 `max_prompt_length` 与 `max_episode_length`；回落到 1024 的场景出现在直接手工构造 `TextGenEnv` 时（如 4.1.4 的脚本）。若真回落到 1024，每步三路前向的序列长度从 \( L_p + L_c \) 变成 \( 1024 + L_c \)，显存与计算量（注意力平方项）都会爆炸式增长。

**（4）评估批的显存尖峰。**

评估走 `evaluate_on_samples`，`batch_size` 来自 [train_evaluation.eval_batch_size](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L46-L48)（合成任务里是 256），传入点见 [training_utils.py:180-192](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L180-L192)。评估用完整 `generate`、批又大，是训练之外的另一个 OOM 高发点；显存紧张时应把它与 `alg.args.batch_size` 区分开来单独调小。

#### 4.3.4 代码实践

**实践目标 1：亲手触发整除警告并核对文案里的数字。**

1. 复制 `gpt2_ppo.yml` 为 `gpt2_ppo_bad_batch.yml`，把 `batch_size: 64` 改成 `batch_size: 60`（[gpt2_ppo.yml:27-33](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L27-L33) 的 `alg.args`），并给 `train_evaluation` 换一个新的 `eval_batch_size` 无关紧要——但务必换一个不同的实验目录/实验名，避免与后续实验互相覆盖或误触发 warm start（回顾 u6-l3）。
2. 启动训练：`python scripts/training/train_text_generation.py --config_path <你的配置>`，注意**还没开始训练**就会打印一条 `UserWarning`。
3. 核对数字：\( 1280 \bmod 60 = 20 \)，\( 1280 // 60 = 21 \)，所以警告应说「after every 21 untruncated mini-batches, there will be a truncated mini-batch of size 20」。

**预期结果**：构造 `OnPolicyTrainer` 时即打印警告，训练照常进行（警告不阻断）。文案数字**待本地验证**（以此检验你自己的整除心算）。

**实践目标 2：给你的配置算一份内存账本（无需 GPU 与模型）。**

```python
# 示例代码：按公式预估 rollout buffer 的主机内存账本
def ledger(n_envs, n_steps, Lp, Lc, vocab):
    B = n_envs * n_steps
    obs_bytes = B * 4 * (Lp + Lc) * 4          # 六键合计，float32
    mask_bytes = B * vocab * 8                 # np.ones 默认 float64
    return B, obs_bytes, mask_bytes

for n_envs, n_steps in [(10, 128), (2, 320), (8, 80)]:
    B, ob, mb = ledger(n_envs, n_steps, Lp=5, Lc=20, vocab=50257)
    print(f"n_envs={n_envs:>2} n_steps={n_steps:>3} buffer={B:>5} "
          f"obs≈{ob/1e6:6.2f}MB masks≈{mb/1e6:7.2f}MB")
```

**预期结果**：`(10,128)` 一行约 `masks≈514.63MB`；`(2,320)` 与 `(8,80)` 两行 buffer 都是 640，掩码内存都减半到约 257 MB——这会直接写进第 5 节的取舍表。请把这套公式套到你正在用的真实任务配置（更大的 \( L_p, L_c \)、更大的词表）上算一遍。

**实践目标 3（选做）：观察「忘配 max_prompt_length」的形状后果。**

在 4.1.4 的脚本里把 `max_prompt_length` 从 `env_kwargs` 中删掉再运行，打印观测形状。预期：`prompt_or_input_*` 两个键从 `(3, 5)` 变成 `(3, 1024)`（GPT-2 的 `model_max_length`），`input_*` 变成 `(3, 1032)`——用肉眼感受「序列长度直接决定每步前向开销」。

#### 4.3.5 小练习与答案

**练习 1**：T5（词表约 32100）、`n_envs=8`、`n_steps=80`，掩码缓冲区多大？

**答案**：\( 640 \times 32100 \times 8\,\text{B} \approx 164\,\text{MB} \)。若换 mT5（动作空间被 [env.py:81-85](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L81-L85) 取整到 250112），同样配置约 \( 640 \times 250112 \times 8 \approx 1.2\,\text{GB} \)——词表选择对 RAM 的影响远超直觉。

**练习 2**：为什么 `batch_size: 1` 会被硬断言拒绝？

**答案**：`normalize_advantage=True`（PPO 默认）时，单样本 minibatch 的优势归一化存在数值问题，[ppo.py:134-137](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L134-L137) 直接断言 `batch_size > 1`（注释引用了 SB3 issue #440）。

**练习 3**：明明 PPO 不用动作掩码，为什么它的 rollout 还分配词表级的掩码内存？

**答案**：`wrap_onpolicy_alg` 对四个算法统一用 `MaskableDictRolloutBuffer`（[alg_wrappers.py:113-121](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L113-L121)），掩码维度按离散动作空间取词表大小（[buffers.py:161-174](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/maskable/buffers.py#L161-L174)）。这是「一套 rollout 包装器服务四个算法」的统一性代价；PPO/A2C/TRPO 只是白白占着这块全 1 数组。

## 5. 综合实践

**任务**：在合成任务上对比 `n_envs=2` 与 `n_envs=8` 的每迭代耗时与 `ep_rew` 曲线；有条件再对比 `apply_model_parallel` 开关的显存占用，最后把所有发现整理成一张「取舍表」。

**公平性设计**（这是本实验的核心，直接套用 4.1.5 练习 2 的结论）：

| 配置项 | 配置 A | 配置 B | 理由 |
| --- | --- | --- | --- |
| `env.n_envs` | 2 | 8 | 实验变量 |
| `alg.args.n_steps` | 320 | 80 | 反比调整，使 buffer 恒为 640 |
| `alg.args.batch_size` | 64 | 64 | 640/64=10，整除、两组相同 |
| `alg.args.n_epochs` | 5 | 5 | 两组每迭代都是 50 次优化器步 |
| `train_evaluation.n_iters` | 10 | 10 | 控制实验时长 |
| `train_evaluation.eval_every` | 100 | 100 | 关掉周期评估，只保留训练前后各一次（两组的评估开销相同，对比仍公平） |
| 实验名 | `..._a` | `..._b` | **必须不同**，否则后跑的实验会从先跑实验的 checkpoint 触发 warm start（回顾 u6-l3 的断点续训） |

其余（tokenizer / reward_fn / datapool / policy / metrics）照抄 `gpt2_ppo.yml`。

**操作步骤**：

1. 写出 A、B 两份 YAML（在 `env` 块顶层改 `n_envs`，在 `alg.args` 改 `n_steps`）。
2. 分别计时运行：

   ```bash
   time python scripts/training/train_text_generation.py --config_path <A 的路径>
   time python scripts/training/train_text_generation.py --config_path <B 的路径>
   ```

3. 每迭代耗时 ≈ 总耗时 ÷ `n_iters`（两组含相同的固定评估开销，直接比较即可；更精细的做法是给每个迭代单独打点，属于可选进阶）。
4. 解析两组结果目录下的 `rollout_info.jsonl`（每迭代一行），对比 `rollout_info/ep_rew` 随迭代的变化，以及 `rollout_info/ep_lens` 的均值。
5. 把 4.3.4 的内存账本脚本分别套在 A、B 上（预期两者掩码内存相同，都是 640 转移那一档）。
6. **（可选，需要多 GPU）**固定用配置 B，做 `apply_model_parallel: True` 与 `False` 各一次；训练期间另开终端用 `nvidia-smi --query-gpu=index,memory.used --format=csv -l 1` 记录各卡显存；也可在脚本里对比 `type(policy._policy_model)`（4.2.4 的指纹法）。

**需要观察的现象与预期结果**（具体数字均**待本地验证**）：

- 耗时：B（`n_envs=8`）每迭代通常不慢于 A——它的 `generate_batch` 调用次数只有 A 的 1/4（4 次 vs 16 次），生成批更大、进程间往返更少；但 A 的子进程更少、单次 IPC 更小，在很小的模型上两者差距可能不明显。
- 曲线：两组每迭代消耗相同环境步、执行相同次数与规模的更新，`ep_rew` 走势应大体一致；B 的逐迭代均值理论上更平滑（单次 rollout 覆盖 8 个并行 episode 而非 2 个）。
- 显存（可选）：`True` 时三份模型的层分布在多卡；`False` 时 0 号卡常驻完整副本、其余卡只有每次前向的临时复制，且 generate 阶段始终单卡（4.2 的结论在此得到实证）。

**最后交付一张取舍表**（模板，请用你的实测数据填空）：

| 旋钮 | 所在配置块 | 控制的量（本讲公式） | 实测影响（A→B） | 建议起点 |
| --- | --- | --- | --- | --- |
| `n_envs` | `env` | 生成批；buffer 容量；子进程数 | 待填 | 显存允许内取大，同时反比调小 `n_steps` |
| `n_steps` | `alg.args` | buffer 容量（与 n_envs 相乘） | 待填 | 与 `n_envs` 配对调整 |
| `batch_size` | `alg.args` | minibatch；必须整除 buffer | — | buffer 容量的因子；>1 |
| `max_prompt_length` / `max_episode_length` / `max_new_tokens` | `env.args` / `policy.generation_kwargs` | 每步序列长度 \( L_p + L_c \)（显存与计算平方项） | — | 任务实际需要的最小值；后两者对齐 |
| `apply_model_parallel` | `policy.args` | 模型并行 / DataParallel / CPU 三分支 | 待填（GPU） | 大模型 True；单卡放得下求吞吐可 False |
| `eval_batch_size` | `train_evaluation` | 评估期显存尖峰 | — | 独立于训练 `batch_size` 调小以避免 OOM |

## 6. 本讲小结

- **`n_envs` 并行的是环境侧（奖励、编码），不是模型前向**：模型三份权重全在主进程；`n_envs` 的真正作用是给所有 rollout 前向定下批量维度、把环境侧工作分发到子进程、并把 buffer 容量放大到 \( n_{\text{steps}} \times n_{\text{envs}} \)——所以它同时改变吞吐与每次更新的规模，想只动吞吐须反比调整 `n_steps`。
- **`apply_model_parallel` 是三分支而非开关**：CUDA + 可并行化模型 → HF 模型并行（解决「放不下」，牺牲延迟）；否则 → `DataParallel`（解决「吞吐」，但 generate 阶段被 `unwrap_model` 绕开、始终单卡）；无 CUDA → 什么都不做。注意 `_build_model_heads` 与 `to()` 两处判定条件不一致的移植陷阱。
- **PPO 的批量检查在 Trainer 构造期 fail-fast**：`batch_size > 1` 与 buffer 容量 > 1 是断言，`batch_size` 整除 \( B \) 只是警告——尾批会让该 minibatch 的策略梯度退化，建议永远保持整除。
- **内存账本要分主机与设备两本**：主机侧的大头是按词表大小 × float64 分配、每次 rollout 重分配一遍的掩码缓冲区（`gpt2_ppo` 配置即约 515 MB，所有算法共付）；显存侧的大头是三份模型权重 + Adam 状态 + 随 `n_envs × (L_p + L_c)` 线性增长的 KV 缓存（三条链并存）。
- **评估是独立的显存尖峰源**：`eval_batch_size` 与训练 `batch_size` 互不相干，OOM 排查时应分别处理。

## 7. 下一步学习建议

- **进入 u7-l6（架构复盘与进阶路线）**：本讲的「三层并行/批量机制」正是全手册数据流图上的三条性能轴——在那里你将把 YAML→装配→rollout→训练→评估的完整链路连成一张图，并思考「若加一个 DPO 类算法，哪些层要动」这类问题（本讲的 buffer/掩码内存账本是答案的一部分）。
- **顺读两个方向的原码**：SB3 的 `OnPolicyAlgorithm.learn`（`num_timesteps` 与 `_current_progress_remaining` 的记账方式，呼应 u7-l2 的「进度恒为 0」陷阱）与 `SubprocVecEnv`（工作进程与管道通信的具体实现）；transformers 4.18 的 `GPT2Model.parallelize()`（层到卡的分布逻辑）。
- **回看两处衔接**：u7-l1 接入新任务时，「奖励选型 + `n_envs`」决定了 RAM 翻倍还是省下（4.1.3 的批式奖励结论）；u7-l3 定制策略时，`_build_model_heads` / `to()` 的并行分支是必须保留语义的钩子（value head 输出形状、属性名 `_value_head` 等约束与本讲的设备布局直接相关）。
