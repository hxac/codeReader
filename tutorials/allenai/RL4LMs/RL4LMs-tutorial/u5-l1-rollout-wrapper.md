# Rollout 主链路：wrap_onpolicy_alg 精读

## 1. 本讲目标

前面四个单元里，我们已经分别造好了所有零件：数据池给出 prompt（u2-l1）、环境把生成封装成 MDP（u2-l2、u2-l3）、奖励函数给生成打分（u3-l1）、策略提供三路前向与整批生成（u4-l2、u4-l3），HF generate 也被改造成能返回每步 logits（u4-l4）。**本讲把这些零件装到一条流水线上**——rollout（采样回放）主链路。

学完本讲，你应该能够：

1. **按顺序复述一次 rollout 的十个关键步骤**，并说出每一步对应的代码位置。
2. **解释为什么 rollout buffer 是 1-D 扁平的**（`n_envs=1` 的扁平 buffer），以及 **GAE 在什么精确时刻触发**。
3. **定位两个关键的"回填"位置**：批式奖励在哪里被回填（`_add_to_buffer` 的开头）、KL 奖励在哪里被在线计算并叠加进总奖励（`generate_batch` 的逐步循环内）。
4. 亲手给 rollout 过程加上按 episode 的统计打印，并通过合成任务观察"任务奖励 vs KL 代价"的此消彼长。

## 2. 前置知识

本讲假设你已读过 u2-l2（TextGenEnv）、u3-l1（奖励契约）、u4-l2（causal 策略）与 u4-l4（HF generate 补丁）。以下概念用通俗语言再过一遍：

- **rollout（采样回放）**：on-policy 算法（PPO/A2C/TRPO/NLPO 共同的祖先）的工作方式是"先用**当前**策略与环境交互收集一批数据，再用这批数据更新一次参数，然后**丢弃**这批数据"。这一"收集"阶段就叫 rollout。与 off-policy 的 replay buffer 不同，on-policy 的数据是"一次性"的——因为下一轮参数变了，旧数据的采样分布就过期了。
- **转移（transition）**：一次交互的基本单位，四元组 \((s_t, a_t, r_t, s_{t+1})\)，外加一个 `done` 标记表示回合是否结束。在 RL4LMs 里：状态 \(s\) 是"prompt + 已生成前缀"（Observation，u2-l3），动作 \(a\) 是一个 token id，一个 episode 就是完整生成一段文本。
- **GAE（Generalized Advantage Estimation，广义优势估计）**：策略梯度算法需要"优势" \(A_t\)——衡量这个动作比该状态下的平均水平好多少。直觉上 \(A_t \approx r_t + V(s_{t+1}) - V(s_t)\)（TD 误差），GAE 再用 \(\lambda\) 在多步 TD 之间做指数加权平均，平衡偏差与方差。计算 GAE 需要：每个转移的**奖励**、**价值估计** \(V\)、以及**回合边界**（不能把两个回合的信号串起来）。
- **KL 惩罚**：u4-l1 讲过"同源三网络"——policy、value、ref 三份模型来自同一预训练权重，其中 ref 永久冻结。rollout 时逐 token 计算 \(\log\pi_\theta(a|s) - \log\pi_{\text{ref}}(a|s)\)，乘上系数 \(-c_{kl}\) 后作为**负奖励**叠加，防止策略为刷分跑得离参考模型太远。
- **SB3 的 OnPolicyAlgorithm 骨架**：RL4LMs 的算法类继承自 stable-baselines3 的 `OnPolicyAlgorithm`，其 `learn()` 外层循环是"`collect_rollouts()` → `train()` → 重复，直到 `num_timesteps` 达到预算"。本讲精读的正是被重写的 `collect_rollouts`；`train()` 留给 u5-l3。
- **VecEnv 自动重置**：向量化环境（多个 `TextGenEnv` 并行）在某个 env 的 episode 结束后会**自动 reset** 开始新回合，这是 SB3 VecEnv 的约定行为，本讲会看到它带来的一个有趣现象。
- **MRO（Method Resolution Order，方法解析顺序）**：Python 多重继承时决定"先找哪个类的方法"的线性顺序。本讲的包装器用动态继承改写方法，会碰到它。

## 3. 本讲源码地图

本讲涉及的关键文件（永久链接 base 为 `https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/`）：

| 文件 | 作用 | 本讲视角 |
| --- | --- | --- |
| [rl4lms/envs/text_generation/alg_wrappers.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py) | **本讲主角**：`wrap_onpolicy_alg` 类工厂，重写 rollout 全链路 | 逐行精读 |
| [rl4lms/envs/text_generation/policy/base_policy.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py) | 策略契约：三路前向 + 整批 `generate`（u4-l1 已讲） | 只看被 rollout 调用的方法 |
| [rl4lms/envs/text_generation/env.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py) | `TextGenEnv` 的 `step`/`reset`（u2-l2 已讲） | 只看 rollout 视角的调用点 |
| [rl4lms/algorithms/common/maskable/buffers.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/maskable/buffers.py) | `MaskableDictRolloutBuffer` 扁平 buffer | 精读形状与掩码存储 |
| [rl4lms/envs/text_generation/kl_controllers.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/kl_controllers.py) | KL 系数自适应控制器 | 本讲只看调用点，u5-l2 精读 |
| [rl4lms/envs/text_generation/training_utils.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py) | `build_alg` 装配函数（u6-l1 精读） | 看包装器如何被装配 |
| [rl4lms/envs/text_generation/logging_utils.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py) | Tracker 落盘 | 看 rollout 统计写到哪 |
| [rl4lms/envs/text_generation/warm_start.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py) | 断点续训 mixin | 看包装器多继承的一支 |

## 4. 核心概念与源码讲解

### 4.1 wrap_onpolicy_alg：用「类工厂」给所有算法换上同一套 rollout

#### 4.1.1 概念说明

SB3 的 `OnPolicyAlgorithm` 里，`collect_rollouts` 是**唯一与环境打交道的核心方法**——PPO/A2C/TRPO/NLPO 四种算法的差异全部体现在 `train()`（怎么用数据更新参数），而"怎么收集数据"在 SB3 原版中只有一种实现：逐时间步地 `predict → env.step → buffer.add`。

这套原版流程对 LM 文本生成水土不服，原因有三：

1. **动作不是逐步问策略要的，而是一次性整批生成的**。HF 的 `generate` 一次前向流水就能产出所有 n_envs 个环境的完整生成序列（GPU 批量效率高，KV 缓存由 HF 内部管理），如果每个 token 都走一遍"predict→step"接口，效率会差一个量级。
2. **收集转移时不止要 log-prob，还要 value 与参考模型的 log-prob**。PPO 的 ratio 需要 policy 的 log-prob，GAE 需要 value，KL 奖励需要 ref 的 log-prob——这三样 HF `generate` 都不给（u4-l4：`generate` 的 `step_wise_logprobs` 甚至会被本讲的回放循环直接丢弃）。
3. **episode 长短不齐**。原版 buffer 按 `(n_steps, n_envs)` 的整齐网格组织，假设所有 env 同步推进；但这里有的 env 提前 EOS 结束，有的跑满步数上限，网格对不上。

RL4LMs 的解法不是写一个新基类，而是**类工厂（用一个函数在运行时动态生成类）**：`wrap_onpolicy_alg(alg_class, ...)` 在函数体内定义 `class OnPolicyAlgText(alg_class, OnPolicyWarmStartMixin)`，重写 `collect_rollouts` 等方法，然后实例化返回。这样**任意**一个继承 SB3 `OnPolicyAlgorithm` 的算法类（PPO、A2C、TRPO、NLPO）都能在不动自身一行代码的前提下，换上 LM 专用的 rollout。这也是 u7-l2 "算法作者只需写 `train()`" 的物质基础。

#### 4.1.2 核心流程

装配链（从 YAML 到可运行算法）：

```text
YAML 的 alg 块
    │  (u6-l2: build_alg)
    ├── alg.id ──► AlgorithmRegistry ──► 算法类（如 PPO）          ┐
    ├── alg.id ──► WrapperRegistry ──► 包装函数（本讲的函数）      ├─► wrapper(alg_cls, alg_kwargs,
    └── alg.policy.id ──► PolicyRegistry ──► 策略类（如 GPT-2）   ┘       kl_coeff, tracker, target_kl, norm_reward)
                                                                            │
                                                                    实例化 OnPolicyAlgText
                                                                    ├── super().__init__(**alg_kwargs)
                                                                    │      （SB3 侧：建策略、建默认 buffer）
                                                                    ├── 覆盖 rollout_buffer（1-D 扁平版）
                                                                    ├── 建 KLController
                                                                    └── 从 env 取出 reward_fn
                                                                            │
                                                                    alg.load_from_dict(alg_state)
                                                                    （断点续训：恢复 KL 系数）
```

注意同一个 `alg_config["id"]`（如 `ppo`）在装配时被查了**两次注册表**：一次取算法类、一次取包装器。算法与包装器的对应关系就藏在注册表里。

#### 4.1.3 源码精读

**装配入口**：[training_utils.py:98-123](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L98-L123) 的 `build_alg`：这一段先按 id 从三个注册表取出算法类、包装器、策略类，把策略类与 env 塞进 `alg_kwargs`，然后调用包装器拿到最终实例。[training_utils.py:117-122](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L117-L122) 是关键调用：`wrapper(alg_cls, alg_kwargs, kl_div 的 coeff, tracker, target_kl, norm_reward)`，随后 `alg.load_from_dict(alg_state)` 恢复断点状态。

**类工厂本体**：[alg_wrappers.py:90-98](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L90-L98)。函数签名接收 `alg_class`（任意 on-policy 算法类）与 `alg_kwargs`，函数体内定义 `OnPolicyAlgText(alg_class, OnPolicyWarmStartMixin)`——这是"闭包类工厂"：`OnPolicyAlgText` 的父类在**调用时**才确定。

**构造函数**：[alg_wrappers.py:99-122](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L99-L122)，做了五件事：

1. 把 `tracker` 注入 `alg_kwargs` 后调用 `super().__init__(**alg_kwargs)`——走 SB3 的初始化，会建好策略、优化器、以及一个**默认的** rollout buffer；
2. 建 `KLController`（[L109](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L109)，详见 u5-l2）；
3. **覆盖** `self.rollout_buffer`：换成 `MaskableDictRolloutBuffer`，容量 `n_steps * n_envs`、**`n_envs=1`**（[L112-121](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L112-L121)）——这个 `n_envs=1` 是 4.3 节的主角；
4. 从环境取出 `reward_function` 存到 `self.reward_fn`（[L122](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L122)）——为的是之后判断它是不是 `BatchedRewardFunction`。

**多继承的另一支**：`OnPolicyWarmStartMixin` 见 [warm_start.py:64-75](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py#L64-L75)。它只提供 `get_state_dict`/`load_from_dict` 两个方法，内容是保存/恢复 **KL 控制器的系数**——因为策略与算法本身的权重走的是另一套 checkpoint 机制（u6-l3 会讲三层 warm start）。这就是 `build_alg` 末尾 `alg.load_from_dict(alg_state)` 能工作的原因。

**实例化并返回**：[alg_wrappers.py:406-408](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L406-L408)。

**外层循环**：[alg_wrappers.py:352-404](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L352-L404) 的 `collect_rollouts` 与 SB3 基类**同签名**（`env, callback, rollout_buffer, n_rollout_steps`），所以 `learn()` 的机器可以原封不动地调用它。注意两处细节：`callback` 与 `n_rollout_steps` 形参被收下但未使用（纯粹为了签名兼容）；它做的事依次是：

- 从环境取 `max_steps` 与 `tokenizer`（[L359-364](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L359-L364)）；
- 策略切 eval 模式、`rollout_buffer.reset()`（[L366-370](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L366-L370)）；
- 初始化 7 个统计队列（`ep_rew`、`kl_div_mean`、`ep_lens`、`ep_kl_rew`、`log_prob`、`ref_log_prob`、`values`，[L372-381](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L372-L381)）；
- **`while not rollout_buffer.full`** 循环调 `generate_batch`（[L382-386](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L382-L386)）；
- 聚合：对**每个**统计键自动算 `mean` 与 `std`，并额外记录当前 `kl_coeff`（[L388-395](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L388-L395)）——注意这个聚合循环遍历 `rollout_info.items()`，**你以后加自定义统计键不需要改聚合代码**（综合实践会用到这一点）；
- 交给 Tracker 落盘到 `rollout_info.jsonl`（[L397-398](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L397-L398)，落盘实现见 [logging_utils.py:124-133](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L124-L133)）；
- 用本次平均 KL 步进 KL 控制器（[L400-403](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L400-L403)，控制器的自适应规则见 [kl_controllers.py:10-17](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/kl_controllers.py#L10-L17)，u5-l2 精读）。

#### 4.1.4 代码实践

**实践目标**：不动一行代码，通过纸面计算确认你对"buffer 容量如何由配置决定"的理解（这是后面所有 rollout 步数语义的基础）。

**操作步骤**：

1. 打开合成任务配置 [gpt2_ppo.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml)，记下三个数：`n_envs: 10`（env 块）、`n_steps: 128`、`batch_size: 64`（alg 块）。
2. 阅读 [alg_wrappers.py:113-121](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L113-L121)，算出 buffer 的 `buffer_size`。
3. 阅读配置中 `max_episode_length: 20` 与 `max_new_tokens: 20`，估算**一次** `collect_rollouts` 需要调用几次 `generate_batch` 才能填满 buffer。
4. 用 `--help` 确认入口脚本的 CLI 参数（只读操作）：`python scripts/training/train_text_generation.py --help`。

**需要观察的现象**：纸上推出来的 buffer 容量、generate_batch 次数。

**预期结果**：

- `buffer_size = n_steps × n_envs = 128 × 10 = 1280` 个转移（SB3 按"一次 rollout 采 n_steps × n_envs 步"的语义组织训练）。
- 一次 `generate_batch` 最多产出 `10 env × 20 步 = 200` 个转移（episode 提前 EOS 时更少），所以填满 1280 大约需要 6.4~7 次 `generate_batch`——这正是外层 `while not rollout_buffer.full` 循环存在的意义：**一次 collect_rollouts 通常跨多次整批生成**。
- PPO 训练时 `1280 / 64 = 20` 个 minibatch，整除——u1-l3 强调的"n_steps×n_envs 须被 batch_size 整除"在这里落地。
- `--help` 应列出 `--config_path`、`--project_name`、`--experiment_name`、`--entity_name`、`--base_path_to_store_results`、`--log_to_wandb` 六个参数（入口见 [train_text_generation.py:58-82](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py#L58-L82)）。

#### 4.1.5 小练习与答案

**练习 1**：为什么用"类工厂"而不是直接写一个 `LMOnPolicyAlgorithm` 基类让四种算法继承？

**参考答案**：因为要包装的 `alg_class` 是**运行时**才确定的——YAML 里 `alg.id` 是 `ppo` 还是 `nlpo`，要到 `build_alg` 查注册表才知道。类工厂把 `alg_class` 作为参数动态组合出 `class OnPolicyAlgText(alg_class, ...)`，一份 rollout 代码就能服务所有（现在与将来的）on-policy 算法；若写成静态继承，每种算法都要复制一份 rollout 逻辑。副产品是算法作者完全不用关心 rollout（u7-l2 的扩展模式正依赖于此）。

**练习 2**：`super().__init__(**alg_kwargs)` 已经让 SB3 建好了一个 rollout buffer，为什么紧接着又要覆盖它？

**参考答案**：SB3 默认按 `(buffer_size=n_steps, n_envs)` 的网格建 buffer，假设所有 env 严格同步推进。LM 生成的 episode 长短不齐（EOS 提前终止），网格放不下，所以换成容量 `n_steps*n_envs`、`n_envs=1` 的**扁平** buffer，把所有 env 的转移首尾相接排成一维序列（4.3 节展开）。

**练习 3**：`collect_rollouts` 里统计聚合的键名 `rollout_info/kl_coeff` 并不在初始化的 7 个队列里，它是怎么进入落盘文件的？

**参考答案**：聚合完成后显式塞进 `aggregated_rollout_info["rollout_info/kl_coeff"] = self._kl_controller.kl_coeff`（[L393-395](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L393-L395)），这样每轮 rollout 日志都带上当时的 KL 系数，方便复盘自适应控制器的轨迹（u5-l2 实践要用它）。

### 4.2 generate_batch：先整批生成，再逐步回放（十个关键步骤）

#### 4.2.1 概念说明

`generate_batch` 是 rollout 的心脏，它的一次执行 = "生成一批 episode + 把它们全部登记进 buffer"。整体分成两拍：

- **第一拍：整批生成**。用 HF `generate`（u4-l4 打过补丁的版本）一次性为所有 n_envs 个环境产出完整的 token 序列、逐步动作、逐步 logits。这一拍只问 policy 模型要"动作"。
- **第二拍：逐步回放**。拿到动作序列后，按时间步循环：每步把所有 env 的该步动作喂给**三路前向**（policy / value / ref），算出这一步的 log-prob、value、ref log-prob 与 KL 奖励；再喂给 `env.step` 换回任务奖励与新观测。这一拍才生产训练需要的全部统计量。

为什么要"回放"而不是直接用 `generate` 的输出？呼应 u4-l4 的结论：HF `generate` 只把每步的 logits 存进 `scores`，RL 训练需要的 **value**（价值网络前向）与 **ref log-prob**（参考模型前向）它根本没有，而 policy 的 log-prob 也要按策略类自己的增量前向方式重算（`step_wise_logprobs` 在回放循环里被 `_` 丢弃，见 [alg_wrappers.py:177-179](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L177-L179)）。所以"生成"与"计量"分离：生成走 HF 的高效路径，计量走策略契约的三路前向（u4-l1 的抽象方法在 rollout 期的实现）。

还有一个关键机制要在此说明：**KL 奖励是在这里"在线"算出来的**，逐 token 叠加进总奖励。而任务奖励（`env.step` 的返回）通常是稀疏的（u3-l1：中间步 0、done 时打分）。于是每个转移的**总奖励**：

\[ r_t^{\text{total}} = r_t^{\text{task}} - c_{kl} \cdot \left( \log\pi_\theta(a_t|s_t) - \log\pi_{\text{ref}}(a_t|s_t) \right) \]

注意变量名叫 `kl_div`，但它其实是**单样本的对数概率差**——对策略分布求期望之后才是真正意义的 KL 散度。这是 RLHF 里常用的逐 token KL 惩罚形式：它逐步给信号（比稀疏任务奖励密集得多），是 rollout 期间最重要的"连续反馈"。

#### 4.2.2 核心流程

一次完整 rollout 的**十个关键步骤**（本讲的第一个学习目标，建议背下来）：

| # | 步骤 | 代码位置 |
| --- | --- | --- |
| 1 | `collect_rollouts` 入口：取 `max_steps` 与 `tokenizer`，策略切 eval，`rollout_buffer.reset()`，初始化 7 个统计队列 | [alg_wrappers.py:359-381](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L359-L381) |
| 2 | `while not rollout_buffer.full`：进入 `generate_batch` | [alg_wrappers.py:382-386](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L382-L386) |
| 3 | `generate_batch` 前置守卫（buffer 已满直接返回）；`env.reset()` 整批开新 episode，`episode_starts` 全置 True | [alg_wrappers.py:148-154](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L148-L154) |
| 4 | **整批生成**：观测转张量 → `get_inputs_for_generation` 抽 prompt → `policy.generate` 产出逐步动作/logits/掩码 | [alg_wrappers.py:156-163](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L156-L163) |
| 5 | 初始化按 env 暂存的转移列表、三路 KV 缓存（None）、动作掩码列表；进入逐步回放循环，全部 env 已终止则 break | [alg_wrappers.py:165-182](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L165-L182) |
| 6 | **三路前向**（`torch.no_grad`）：`forward_policy` → raw/processed log-prob；`forward_value` → value；`get_log_probs_ref_model` → ref log-prob；各带 isfinite 断言 | [alg_wrappers.py:185-235](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L185-L235) |
| 7 | **KL 奖励在线计算**：`kl_div = raw − ref`，`kl_rewards = −kl_coeff × kl_div` | [alg_wrappers.py:237-239](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L237-L239) |
| 8 | `env.step(actions)`：环境更新 context、调用奖励函数、判 done；`total = task + kl`；步数计数 +n_envs | [alg_wrappers.py:241-248](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L241-L248) |
| 9 | 解包观测，逐 env 组装 `TransitionInfo` 暂存进 `episode_wise_transitions`；一旦 done 即标记 `ep_terminated`，该 env 后续步不再记录 | [alg_wrappers.py:250-282](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L250-L282) |
| 10 | `_add_to_buffer`：批式奖励回填 → 逐转移进 1-D buffer → buffer 满的瞬间算 GAE → 统计聚合、Tracker 落盘、KL 控制器步进 | [alg_wrappers.py:284-287](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L284-L287)、[alg_wrappers.py:388-403](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L388-L403) |

简化成伪代码：

```text
collect_rollouts:
    reset buffer; 初始化统计
    while not buffer.full:
        generate_batch:
            obs = env.reset()                        # 每个 env 抽新样本
            gen = policy.generate(prompt)            # 一次性整批生成
            for 每个时间步 t 的动作批:
                if 所有 env 都已终止: break
                (raw_lp, lp, cache_p) = forward_policy(obs, a_t, cache_p)
                (v,      cache_v)       = forward_value(obs, cache_v)
                (ref_lp, cache_r)       = forward_ref(obs, a_t, cache_r)
                kl_reward_t = -coeff * (raw_lp - ref_lp)
                obs_new, task_r, done, info = env.step(a_t)
                total_r = task_r + kl_reward_t
                按 env 暂存 TransitionInfo; done 的 env 标记终止
                obs = obs_new
            _add_to_buffer(暂存的转移)               # 回填+进 buffer+GAE
    聚合统计 → 落盘 → kl_controller.step
```

#### 4.2.3 源码精读

**整批生成一拍**：[alg_wrappers.py:148-163](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L148-L163)。守卫（L148-150）防止在 buffer 已满时重复采样；`env.reset()`（L153）让每个 env 经 PrioritySampler 抽出新样本并编码 prompt（u2-l2）；`episode_starts` 全 True（L154）意味着**本批每个 env 的第一个转移都是新回合的起点**——这个标记之后会被写进 buffer，成为 GAE 的回合边界。接着 `obs_as_tensor` 把 dict 观测搬上设备，`get_inputs_for_generation` 从 6 键观测中抽出 prompt 输入与 attention mask（causal 策略的实现见 [causal_policy.py:265](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L265)），喂给 `policy.generate`。`generate` 的实现在 [base_policy.py:178-263](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L178-L263)：u4-l4 已精读，这里只需记住两点——HF `generate` 用 `output_scores=True` 拿到逐步 logits（[base_policy.py:229-235](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L229-L235)），补丁版把每步 scores 解包为 `(raw_logits, processed_logits)`（[base_policy.py:250-258](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L250-L258)），并组装出 `GenerationOutputs`（[base_policy.py:260-262](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L260-L262)）。**注意**：基础版的 `generate` 不传 `action_masks`（默认 None，[base_policy.py:88-99](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L88-L99)），只有 NLPO 的掩码策略覆写了 `generate` 才逐步产出掩码（覆写起点见 [causal_policy.py:493](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L493)，细节在 u5-l5）。

**回放循环的准备**：[alg_wrappers.py:165-175](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L165-L175)。每个 env 一个转移列表（`episode_wise_transitions`）、一个终止标记（`ep_terminated`）；三路 KV 缓存初始为 None；`masks` 在没有掩码时补成等长的 None 列表。

**逐步循环头**：[alg_wrappers.py:177-182](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L177-L182)。`zip` 同时遍历逐步动作、逐步 log-prob（**用 `_` 丢弃**，训练用的 log-prob 由三路前向重算——u4-l4 的伏笔在此兑现）与逐步掩码；一旦所有 env 都终止过至少一次，跳出循环。

**三路前向**：[alg_wrappers.py:185-235](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L185-L235)。全程 `torch.no_grad()`（rollout 不需要梯度）。三路分别是：

- `forward_policy(obs, actions, past_state, action_mask)` → `PolicyOutput`：取出 `raw_log_probs`、`log_probs`（processed，未掩码时与 raw 相等，u4-l1）与新的 policy 缓存（[L188-200](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L188-L200)）。`get_policy_kwargs`（[L124-139](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L124-L139)）在 `action_mask` 非 None 时才把它放进 kwargs——这是 NLPO 掩码进入前向的唯一通道；
- `forward_value(obs, past_state)` → `ValueOutput`：状态价值与 value 缓存（[L212-219](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L212-L219)）；
- `get_log_probs_ref_model(obs, actions, past_state)` → `RefPolicyOutput`：冻结参考模型的 log-prob 与 ref 缓存（[L221-230](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L221-L230)）。

三路各带一个 `torch.isfinite` 断言（[L202-210](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L202-L210)、[L232-235](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L232-L235)）——log-prob 出现 NaN/inf 通常意味着配置或输入有硬伤（比如掩码把整个词表都禁了），快速失败比静默训练出垃圾强。三路缓存（`policy_past_state`/`value_past_state`/`ref_past_state`）每步更新、逐步传递，就是 u4-l2 讲的 KV 缓存增量前向——每步只前向新增 token，而不是重算整段。

**KL 奖励在线计算**：[alg_wrappers.py:237-239](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L237-L239) 两行是本讲公式 \(-c_{kl}(\log\pi_\theta - \log\pi_{\text{ref}})\) 的落地。**这是 KL 奖励的回填位置之一**：它不在奖励函数里、不在环境里，而在 rollout 包装器里逐 token 现算，与任务奖励相加成总奖励。

**环境步与总奖励**：[alg_wrappers.py:241-248](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L241-L248)。`env.step(actions)`（L243）内部就是 u2-l2 精读过的 [env.py:104-144](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L104-L144)：Observation 增量更新、done 判定（EOS 或步数上限，[env.py:114-116](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L114-L116)）、调用奖励函数（[env.py:119-130](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L119-L130)）。若奖励函数是批式的，`env.step` 先返回 `-inf` 占位（[env.py:131-132](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L131-L132)）——占位值会在 4.4 讲的回填点被真值覆盖。L245 把 `num_timesteps` 加上 n_envs（**注意：即便某些 env 已终止、其转移不再被记录，环境步照样计数**）；L248 算总奖励。

**暂存转移**：[alg_wrappers.py:250-282](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L250-L282)。`unpack_observations` 把 `(n_envs, L)` 的批量观测拆成每个 env 的 `(1, L)` dict 观测；随后逐 env 组装 `TransitionInfo`（L257-273）追加进该 env 的暂存列表；`dones[env_ix]` 一旦为 True 就把 `ep_terminated[env_ix]` 置 True（L277-279），**该 env 在本批剩余时间步不再记录转移**——但 VecEnv 仍会继续 step 它（auto-reset 后的新 episode 采样被丢弃）。最后 `episode_starts` 清零（L281）、观测前移（L282）。

**交给 buffer**：[alg_wrappers.py:284-287](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L284-L287) 调 `_add_to_buffer`，返回携带最新统计的 `rollout_info`。

#### 4.2.4 代码实践（本讲主实践）

**实践目标**：亲眼看到每个 episode 的任务奖励与 KL 奖励，并解释两条曲线的此消彼长。

**操作步骤**：

1. **在你的自己克隆里操作**（本教程仓库是只读的）。先按 u1-l1 完成 `pip install -e .`，确认合成任务配置可用。
2. 打开你克隆中的 `rl4lms/envs/text_generation/alg_wrappers.py`，定位 `_add_to_buffer`。你会发现"按 episode 累计"这件事**框架已经做了**：[alg_wrappers.py:299-304](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L299-L304) 里 `total_reward` 逐转移累加 `transition.task_reward`、`total_kl_reward` 累加 `transition.kl_reward`。所以本实践要做的是把每回合的结果**打印**出来（以及验证你理解了这段代码）。
3. 在 [alg_wrappers.py:347-349](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L347-L349)（`rollout_info["rollout_info/ep_rew"].append(total_reward)` 三行）之后插入一行（示例代码，非项目原有代码）：

   ```python
   print(f"[episode] len={ep_length} task_rew={float(total_reward):.4f} kl_rew={float(total_kl_reward):.4f}")
   ```

4. 把配置里的 `n_iters: 100` 改小（如 10），运行（README 的标准命令格式）：

   ```bash
   python scripts/training/train_text_generation.py --config_path scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml
   ```

5. 观察控制台逐 episode 打印，以及训练结束后结果目录下的 `rollout_info.jsonl`（每轮 rollout 一行，含 `rollout_info/ep_rew`、`rollout_info/ep_kl_rew`、`rollout_info/kl_div_mean`、`rollout_info/kl_coeff` 等键，写入逻辑见 [logging_utils.py:124-133](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L124-L133)）。

**需要观察的现象**：逐 episode 的 `task_rew` 与 `kl_rew`；多轮 rollout 之间两个量的整体走势（建议把 `rollout_info.jsonl` 每行的 `rollout_info/ep_rew` 与 `rollout_info/ep_kl_rew` 画成两条曲线）。

**预期结果**（定性描述，具体数值**待本地验证**）：

- 训练初期：`task_rew` 接近 0（GPT-2 还不会输出递增数字），`kl_rew` 接近 0（policy 与 ref 几乎相同，对数概率差≈0——u4-l2 说过初始 KL 恰为 0）。
- 随着训练：`task_rew` 上升；policy 为拿任务奖励偏离参考模型，`|kl_div|` 变大，`kl_rew` 变得更负。
- 两条曲线的**此消彼长**用 2~3 句话总结，示例如下（你应以本地实际曲线为准修正措辞）：任务奖励的上升以偏离参考模型为代价，因此 KL 奖励持续走负；总奖励 `ep_rew + ep_kl_rew` 是否仍在上升，取决于任务增益是否盖过 KL 代价。由于该配置设置了 `target_kl: 2`，KLController 会在实测 KL 偏离目标时调节 `kl_coeff`（[alg_wrappers.py:400-403](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L400-L403)），可以在 `rollout_info.jsonl` 的 `rollout_info/kl_coeff` 字段里看到系数的动态变化。

#### 4.2.5 小练习与答案

**练习 1**：`generate_batch` 的形参 `max_steps` 在函数体内被用到了吗？生成步数实际由什么决定？

**参考答案**：通读 [alg_wrappers.py:141-288](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L141-L288) 可以发现 `max_steps` 只出现在签名里，函数体内从未使用。实际生成步数由**策略的** `generation_kwargs`（如 `max_new_tokens: 20`）决定，而 episode 的步数上限由**环境的** `max_episode_length` 决定——两者必须对齐正是 u1-l3 强调的纪律；若 `max_new_tokens < max_episode_length`，episode 会在没有 done 的情况下"悬空"结束（4.4 节会讲这对 GAE 的影响）。

**练习 2**：某个 env 第 5 步就发出了 EOS，后续时间步它的动作仍被 `env.step` 执行。这些"多余"的步为什么必须执行、又为什么不被记录？

**参考答案**：必须执行：`env.step` 是 VecEnv 的向量化接口，一步要喂所有 env 的动作，只要还有别的 env 没终止，循环就得继续走（只有 `np.all(ep_terminated)` 才 break）。不被记录：VecEnv 在 done 后 auto-reset 开新回合，而本批的动作序列是针对**旧回合**的 prompt 生成的，喂给新回合毫无意义，所以 `ep_terminated` 标记后这些转移直接丢弃（[alg_wrappers.py:277-279](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L277-279)）。代价是浪费一点算力与 `num_timesteps` 计数。

**练习 3**：`forward_policy` 返回的 `raw_log_probs` 与 `log_probs`（processed）各有什么用途？KL 用的是哪个？

**参考答案**：`raw` 通道专供 KL：`kl_div = raw_log_probs − ref_log_probs`（[L237-239](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L237-L239)），语义是"未经动作掩码整形的原始分布与 ref 的差"；`processed` 通道进入 buffer 作为 PPO ratio 的旧 log-prob（NLPO 掩码时两者不同，u4-l1/u5-l5）。未启用掩码时两值相同，所以 PPO 配置下看不出区别。

### 4.3 TransitionInfo 与 1-D 扁平 MaskableDictRolloutBuffer

#### 4.3.1 概念说明

回放循环结束后，所有转移先以 `TransitionInfo` 的形式**按 env 暂存**在 `episode_wise_transitions`（二维结构：env × 该 env 的转移序列），随后才在 `_add_to_buffer` 里"摊平"进 buffer。为什么要多这一跳、而不是在循环里直接 `buffer.add`？三个理由都指向后续步骤的需要：

1. **批式奖励回填**：`BatchedRewardFunction`（u3-l2）要拿到整段生成文本统一打分，逐转移直接进 buffer 的话，占位的 `-inf` 就再也没机会被覆盖了；
2. **GAE 的 bootstrap**：算优势需要"下一步的价值 \(V(s_{t+1})\)"，而下一步的 value 要等下一个时间步才算出来——只有完整的 episode 序列在手，才能取到；
3. **episode 级统计**：`ep_rew`、`ep_lens`、`ep_kl_rew` 这些按回合聚合的量（写进 `rollout_info.jsonl` 的主角）需要按 episode 分组累加。

那 buffer 为什么是**1-D 扁平**的？SB3 原生 buffer 的形状假设是 `(n_steps, n_envs)`：时间维 × 环境维的整齐网格，每个 env 恰好贡献 n_steps 个转移。可这里每个 env 的 episode 长度由 EOS 或步数上限决定、彼此不同，一批 10 个 env 可能一个 5 步、一个 20 步——根本没有整齐网格可言。解法：把所有 env 的转移**首尾相接**排成一维序列，buffer 用 `buffer_size = n_steps × n_envs`、`n_envs=1` 构造。回合边界信息不靠形状、靠**每条转移自带的 `episode_start` 标记**表达：GAE 递推时遇到下一转移的 `episode_start=True` 就切断，不让优势信号跨越回合。

**术语解释**：这种"把不同环境的经验连成一条流水"的 buffer，本文称 1-D 扁平 buffer；它的本质是把 SB3 的"批结构"（每条槽位一个 env 的一步）换成"流结构"（每条槽位一步，不区分来自哪个 env）。

#### 4.3.2 核心流程

数据形状的流转（以 gpt2_ppo.yml：n_envs=10、n_steps=128、max_episode_length=20 为例）：

```text
env.reset()                 每个env: 6键 dict 观测，各键形状 (Lp,) 或 (Lc,) 或 (Lp+Lc,)
   │  VecEnv 自动堆叠
   ▼
current_obs                 6键 dict，各键形状 (10, L)
   │  obs_as_tensor + get_inputs_for_generation
   ▼
policy.generate             输入 (10, Lp) 的 prompt → 输出 step_wise_actions[t]: (10,)
   │  逐步回放
   ▼
unpack_observations         (10, L) → 10 个 (1, L) 的 dict 观测（TransitionInfo.observation）
   │  按 env 暂存
   ▼
episode_wise_transitions    10 个列表，每个 ≤ 20 条 TransitionInfo（标量奖励/价值/log-prob 都已按 env 切好）
   │  _add_to_buffer 摊平
   ▼
MaskableDictRolloutBuffer   buffer_size=1280, n_envs=1
   内部数组形状:  observations 各键 (1280, 1, L)
                actions (1280, 1)  |  values/log_probs/rewards/advantages/returns (1280, 1)
                episode_starts (1280, 1)  |  action_masks (1280, 1, vocab_size)
   │  训练期 get(batch_size) → swap_and_flatten → (1280, L) 等
   ▼
PPO train() 的小批量（u5-l3）
```

摊平顺序的要点：`_add_to_buffer` 按外层 env、内层时间步的顺序遍历，所以 buffer 里依次是 env0 的完整 episode、env1 的完整 episode、…… episode 的**第一条**转移带 `episode_start=True`，其余为 False。

#### 4.3.3 源码精读

**TransitionInfo 数据类**：[alg_wrappers.py:26-40](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L26-L40)。13 个字段是"一条转移的训练档案"：

| 字段 | 内容 | 去向 |
| --- | --- | --- |
| `observation` | 该 env 的 (1, L) dict 观测 | 进 buffer → 训练时重放前向 |
| `action` | 该步 token id | 进 buffer → PPO ratio |
| `task_reward` / `kl_reward` | 环境奖励 / KL 负奖励 | 统计；`total_reward` 进 buffer |
| `total_reward` | task + kl | 进 buffer → GAE 的 \(r_t\) |
| `kl_div` / `ref_log_prob` / `log_prob` / `value` | 计量四件套 | 统计（`value` 另供 GAE bootstrap） |
| `episode_start` | 是否回合首步 | 进 buffer → GAE 回合边界 |
| `done` | 是否回合终止 | GAE 触发点用 |
| `action_mask` | NLPO 的动作掩码行 | 进 buffer（None 时存全 1） |
| `info` | 环境的 info 字典（文本、参考等） | 只喂批式奖励回填，不进 buffer |

**观测解包**：[alg_wrappers.py:43-54](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L43-L54) 的 `unpack_observations`：对每个 env、每个观测键，取第 `env_ix` 行 `reshape(1, -1)`——这就是"把批拆回单 env"的形状手术。

**buffer 的构造与覆盖**：[alg_wrappers.py:112-121](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L112-L121)。`buffer_size = n_steps * n_envs`、`n_envs=1`——扁平化的全部秘密就在这两个实参上。

**MaskableDictRolloutBuffer**：[buffers.py:122-159](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/maskable/buffers.py#L122-L159) 继承 SB3 的 `DictRolloutBuffer`，额外管理 `action_masks` 数组。`reset()` 时按动作空间大小建全 1 掩码（[buffers.py:161-176](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/maskable/buffers.py#L161-L176)，注意 `Discrete(vocab)` → 掩码宽度=词表大小，如 GPT-2 的 50257）；`add()` 时若传了掩码就写入本槽位，没传则跳过（保留全 1，等效"不掩"）（[buffers.py:178-186](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/maskable/buffers.py#L178-L186)）。所以 PPO 虽然用"可掩码"buffer，实际存的全是合法掩码，行为与普通 buffer 无异——一个 buffer 服务掩码与非掩码两种算法，这也是第 5 单元所有算法共用它的原因。`get()`（[buffers.py:188-212](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/maskable/buffers.py#L188-L212)）在训练期把 `(buffer_size, 1, ...)` 的数组 `swap_and_flatten` 成 `(buffer_size, ...)` 并随机打散产出小批量（u5-l3 精读）。

#### 4.3.4 代码实践

**实践目标**：用"形状计算"检验你对扁平 buffer 的理解（纯纸面，无需运行环境）。

**操作步骤**：

1. 以 gpt2_ppo.yml 为例（n_envs=10、n_steps=128、`max_prompt_length: 5`、`max_episode_length: 20`、GPT-2 词表 50257），写出 buffer 内每个数组的形状。
2. 追问自己三个问题：`episode_starts` 数组里最多有多少个 True？`action_masks` 数组的内存开销是多少？`buffer_size × n_envs` 与 `get(batch_size=64)` 的关系？
3. 对照 [buffers.py:161-176](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/maskable/buffers.py#L161-L176) 与 [buffers.py:188-212](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/maskable/buffers.py#L188-L212) 验证。

**预期结果**：

- `observations` 六个键各 `(1280, 1, L)`，L 分别为 5、5、20、20、25、25（prompt/context/input 三组各带 attention mask）；
- `actions (1280, 1)`；`values / log_probs / rewards / advantages / returns / episode_starts` 各 `(1280, 1)`；`action_masks (1280, 1, 50257)`；
- `episode_starts` 最多 1280 个 True 的上界是"每条转移都是新回合"，实际约为转移总数 ÷ 平均回合长（1280/20 = 64 个左右，每个 generate_batch 的每个 env 贡献一个）；
- 掩码开销：`np.ones` 未指定 dtype 时默认 float64，故 1280 × 1 × 50257 个 float64 ≈ 5.15×10⁸ 字节（约 0.5 GB）——这是 NLPO 用大词表时不可忽视的内存项（PPO 虽也分配它，但语义上是全 1 占位）。

#### 4.3.5 小练习与答案

**练习 1**：把 buffer 换成 SB3 原生 `(n_steps, n_envs)` 网格会坏在哪里？

**参考答案**：三处会坏：(a) episode 长短不齐，网格里会出现"空洞"（某 env 第 k 步已终止，槽位没有意义）；(b) GAE 的 bootstrap 需要"下一时间步同 env 的 value"，终止后取不到；(c) SB3 的 `get()` 假设网格整齐、按维度打散，与"回合完整地被采样"的语义冲突。扁平化后这三个问题都化为"一维序列 + episode_start 标记"。

**练习 2**：`TransitionInfo.info` 字段会进 buffer 吗？它被谁消费？

**参考答案**：不进。`buffer.add` 的实参里没有 info（[alg_wrappers.py:313-321](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L313-L321)）。它只在批式奖励回填时被 `compute_batched_rewards` 消费——从中取出 `prompt_text`、`reference_text`、`output`、`meta_info` 打包喂给奖励函数（[alg_wrappers.py:67-76](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L67-L76)）。这是"文本与元信息不进训练数据、只进奖励计算"原则的体现（u2-l3）。

**练习 3**：PPO 不用动作掩码，为什么也用 `Maskable`DictRolloutBuffer 而不是普通 `DictRolloutBuffer`？

**参考答案**：为了让**同一套 rollout 代码**（`_add_to_buffer` 里唯一的 `rollout_buffer.add(..., action_masks=...)` 调用点）同时服务 PPO/A2C/TRPO 与 NLPO：非掩码时 `action_mask=None`，`add` 跳过掩码写入、槽位保持全 1（[buffers.py:182-186](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/maskable/buffers.py#L182-L186)），行为退化为普通 buffer。这是"一个 buffer 服务多种算法"的设计取舍——代价是 PPO 白白多存一份全 1 掩码数组。

### 4.4 GAE 触发时机与批式奖励回填

#### 4.4.1 概念说明

**GAE 的数学**。记转移 \(t\) 的奖励 \(r_t\)、价值 \(V(s_t)\)、\(\delta_t\) 为 TD 误差、\(\gamma\) 为折扣、\(\lambda\) 为 GAE 系数、\(\mathbb{1}_t\) 指示"下一转移不属于新回合"（即 `episode_starts[t+1]=False`）：

\[ \delta_t = r_t + \gamma V(s_{t+1}) \mathbb{1}_t - V(s_t) \]

\[ A_t = \delta_t + \gamma \lambda \mathbb{1}_t A_{t+1}, \qquad R_t = A_t + V(s_t) \]

从回合末位向回合首位倒序递推。`compute_returns_and_advantage`（SB3 `RolloutBuffer` 的方法，版本锁定见 [requirements.txt:12](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/requirements.txt#L12)）从 buffer 末位向前扫：除末位外，每一步用**下一条转移的 value** 与**下一条转移的 episode_start**（切断跨回合传播）；末位则用调用方传入的 `last_values` 与 `dones`——这解释了 RL4LMs 为什么在调用时精心准备这两个实参。

**触发时机的不变式**：`_add_to_buffer` 内的 GAE 触发条件是 `rollout_buffer.full and not advantages_computed`（[L323-324](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L323-L324)）。也就是说：

- GAE **只在 buffer 由"未满"翻转为"满"的那一个瞬间**计算——恰好此时 `pos == buffer_size`，与 SB3 "整段扫一遍"的实现前提吻合；
- `advantages_computed` 是 `_add_to_buffer` 的局部变量，每次 flush 至多算一次；外层 `while not rollout_buffer.full` 随即退出，所以**每次 `collect_rollouts` 恰好算一次 GAE**；
- buffer 满后同批剩余的转移**不再进 buffer**（但统计照记，见练习 3）。

**末位 bootstrap 的取值**：触发时"当前转移"是让 buffer 恰好满的那条，`next_values` 取**同一 env、下一时间步转移的 value**（这条转移可能因 buffer 已满而丢弃，但它的 value 在回放时已经算出、还在暂存列表里，照样可用——被丢弃的尾部转移依然贡献 bootstrap 值，这是个精巧的细节）；若当前转移已是其 episode 的最后一条（`(transition_ix + 1) == ep_length`），则 \(V(s_{t+1}) := 0\)（回合终止无需 bootstrap）。

**批式奖励回填**：u3-l2 讲过 `env.step` 对批式奖励返回 `-inf` 占位；本讲终于到了回填点——`_add_to_buffer` 的**第一件事**就是判断 `reward_fn` 是否为 `BatchedRewardFunction`，是则调 `compute_batched_rewards` 把整批 episode 的文本统一打分、覆盖 `task_reward` 并重算 `total_reward = task + kl`（KL 奖励是逐步算好的、不受回填影响）。执行顺序形成一条铁律：**回填 → 统计 → 进 buffer → GAE**，保证了进 buffer 的奖励一定是真值。

**奖励归一化**：`norm_reward` 为 True 时，在 GAE 前对整个 buffer 的 `rewards` 做 z-score 标准化（减均值除标准差加 1e-8 护栏）。配置里默认 False（`build_alg` 传的是 `kl_div.get("norm_reward", False)`，见 [training_utils.py:118-121](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L118-L121)）。

#### 4.4.2 核心流程

`_add_to_buffer` 的执行顺序（伪代码）：

```text
_add_to_buffer(buffer, episode_wise_transitions, rollout_info):
    if reward_fn 是批式的:
        compute_batched_rewards(...)        # ① 回填真值（含 -inf 占位的覆盖）
    advantages_computed = False
    for 每个 env 的 episode:
        for episode 中的每条转移:
            累计统计 → rollout_info            # ② kl_div_mean / log_prob / values...
            if not buffer.full:
                buffer.add(观测,动作,total_reward,episode_start,value,log_prob,掩码)   # ③
            if buffer.full and not advantages_computed:   # ④ 恰好满的一瞬间
                if norm_reward: 对 buffer.rewards 做 z-score
                next_values = 同episode下一条转移.value（无则为 0）
                buffer.compute_returns_and_advantage(next_values, dones=当前转移.done)
                advantages_computed = True
        记录 ep_rew / ep_lens / ep_kl_rew     # ⑤ episode 级统计
```

`compute_batched_rewards` 的内部（[alg_wrappers.py:57-87](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L57-L87)）：先按"所有 env 的所有转移"平铺收集 `prompt_text / output / reference_text / is_done / meta_info`（顺序由 `indices` 记忆），一次调用 `reward_fn(prompts, generated_texts, reference_texts, is_dones, meta_infos)` 拿到等长奖励列表（u3-l2 的长度对齐契约），再按 `indices` 写回每条转移的 `task_reward` 并重算 `total_reward`。

#### 4.4.3 源码精读

**回填判断与调用**：[alg_wrappers.py:293-295](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L293-L295)。`self.reward_fn` 是构造时从环境取出的同一个奖励实例（[alg_wrappers.py:122](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L122)），`isinstance` 判定后整批打分。**批式奖励的回填位置就在这两行**——比统计、比 `buffer.add` 都早。

**回填实现**：[alg_wrappers.py:57-87](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L57-L87)。收集阶段（L60-76）逐转移从 `info` 字典提取文本四件套；打分（L79）一次完成；写回（L83-87）同时覆盖 `task_reward` 与 `total_reward`——注意 `total_reward` 的重算把**逐步累加好的 KL 奖励**原样保留，任务奖励与 KL 奖励两条管线在这里合流。

**统计与进 buffer**：[alg_wrappers.py:298-321](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L298-L321)。`kl_div_mean`、`log_prob`、`ref_log_prob`、`values` 四个逐转移统计先 append（L302-310），随后 `if not rollout_buffer.full` 才 `add`（L312-321）——`add` 的实参顺序 `(observation, action, total_reward, episode_start, value, log_prob, action_masks=...)` 就是 SB3 buffer 的标准签名。

**GAE 触发块**：[alg_wrappers.py:323-345](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L323-L345)。逐行看：`norm_reward` 分支（L326-332）先归一化 buffer 全体奖励；`next_values` 三元表达式（L334-340）——**这就是 GAE 何时用"下一条转移的 value"、何时用 0 的决策点**；`compute_returns_and_advantage(last_values=next_values, dones=transition.done)`（L342-344）把两个关键实参交给 SB3 的 GAE 实现；`advantages_computed = True`（L345）保证本次 flush 不再重复。

**episode 级统计**：[alg_wrappers.py:347-349](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L347-L349)。`ep_rew` 是**纯任务奖励**的回合和（u1-l3 已强调），`ep_kl_rew` 是回合 KL 代价，`ep_lens` 是回合长度——`rollout_info.jsonl` 里画曲线的三个原始来源。

**-inf 占位的源头**：[env.py:119-132](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L119-L132)——普通奖励函数当场打分；批式奖励返回 `-inf` 等待本节的回填。

#### 4.4.4 代码实践

**实践目标**：用一张手工表格，精确推演"哪些转移进 buffer、GAE 在哪条转移触发、next_values 取谁"（纸面实践，训练你的时序推演能力）。

**操作步骤**：

1. 设想一个极小场景：`buffer_size = 5`、n_envs = 2，一次 `generate_batch` 产出 env0 的 3 步 episode（第 3 步 done=True）与 env1 的 4 步 episode（第 4 步 done=True）。暂存顺序为 env0: t0,t1,t2；env1: t0,t1,t2,t3。
2. 按 [alg_wrappers.py:298-349](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L298-L349) 的循环逐步填表：每条转移记"是否进 buffer""是否是 GAE 触发点""next_values 取什么""dones 传什么"。
3. 追问：GAE 触发后，env1 剩余的转移去哪了？它们的 value 浪费了吗？
4. 再推演一个变体：env1 的 episode 只有 3 步且第 3 步 done=False（对应 `max_new_tokens < max_episode_length` 的错误配置），GAE 的 `next_values` 与 `dones` 各是什么？对 bootstrap 意味着什么？

**预期结果**（答案表）：

| 转移（访问顺序） | 进 buffer？ | GAE 触发？ | next_values | dones |
| --- | --- | --- | --- | --- |
| env0-t0 | 是（槽 0，episode_start=True） | 否 | — | — |
| env0-t1 | 是（槽 1） | 否 | — | — |
| env0-t2 | 是（槽 2） | 否 | — | — |
| env1-t0 | 是（槽 3，episode_start=True） | 否 | — | — |
| env1-t1 | 是（槽 4） | **是**（buffer 恰好满） | env1-t2 的 value（虽不进 buffer 但已算出） | False |
| env1-t2 / t3 | 否（buffer 已满） | 否（已置 flag） | — | — |

- 变体（env1 只有 3 步且末步 done=False）：若 GAE 恰在 env1-t2 触发，则 `(transition_ix+1) == ep_length` 成立，`next_values = 0`、`dones = False`——末位被视为"无需 bootstrap 的终止"，但这其实是**截断**而非终止，价值信号被低估。这就是 `max_new_tokens` 与 `max_episode_length` 必须对齐（u1-l3）在 GAE 层面的后果。
- 上述推演为纸面结果；如要在运行中核实，可在你自己的克隆里于 GAE 触发块加一行打印（示例代码）：

  ```python
  print(f"[GAE] at ep={ep_ix} t={transition_ix} next_values={float(next_values)} dones={transition.done}")
  ```

  具体打印数值**待本地验证**。

#### 4.4.5 小练习与答案

**练习 1**：用一句话说出 GAE 的触发条件，并解释为什么每次 `collect_rollouts` 恰好只算一次。

**参考答案**：触发条件是"在 flush 转移进 buffer 的过程中，buffer 第一次变满"（`rollout_buffer.full and not advantages_computed`）。只算一次的原因有两层：局部旗标 `advantages_computed` 阻止同一次 flush 内重复计算；外层 `while not rollout_buffer.full` 在变满后立刻退出循环，下一轮 `collect_rollouts` 开头会 `reset()` 清空 buffer，重新开始。

**练习 2**：`compute_batched_rewards` 为什么必须发生在 `buffer.add` 之前？如果挪到之后会怎样？

**参考答案**：因为进 buffer 的是 `total_reward`（标量），而批式奖励需要的信息（prompt/生成文本/参考文本）在 `info` 字典里、不进 buffer；一旦先 `add`，`-inf` 占位值就成了 buffer 里的最终奖励，GAE 与 PPO 损失都会被污染，且文本已无处可取。所以顺序是硬约束：回填 → 统计 → 进 buffer → GAE。同时注意 KL 奖励不受回填影响——它是逐步算好存进 `kl_reward` 的，回填只重算 `task_reward` 与 `total_reward`。

**练习 3**：buffer 满之后，同批剩余转移的 `ep_rew`/`ep_kl_rew` 还会计入统计吗？这带来什么口径差异？

**参考答案**：会。统计累加（[L302-310](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L302-L310)）在 `if not rollout_buffer.full` 的 add 判断（[L312](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L312)）之外，episode 级的 `total_reward`/`total_kl_reward` 也累加整段 episode。于是 `rollout_info.jsonl` 的统计口径**略大于**实际参与训练的 buffer 口径（差值最多是一次 generate_batch 的尾部）。做精细实验对比时需要知道这一点。

## 5. 综合实践

**任务**：给 rollout 日志增加一个自定义统计键 `ep_kl_div_total`——每个 episode 的 `kl_div` 之和。这个约 10 分钟的小改动会逼你把本讲的主链路完整走一遍：TransitionInfo 的字段 → episode 暂存 → episode 级累加 → 聚合 → 落盘。

**步骤**（在你自己的克隆里操作）：

1. 在 `collect_rollouts` 初始化统计字典处（[alg_wrappers.py:372-381](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L372-L381)）增加一行：`"rollout_info/ep_kl_div_total": []`。
2. 在 `_add_to_buffer` 的 episode 循环里（[alg_wrappers.py:299-304](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L299-L304) 附近）仿照 `total_kl_reward` 增加累加变量，并在 episode 末尾（[L347-349](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L347-L349) 旁）`rollout_info["rollout_info/ep_kl_div_total"].append(...)`。
3. **不需要**改聚合代码——[alg_wrappers.py:388-392](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L388-L392) 的聚合循环遍历所有键，自动为新键生成均值与标准差。
4. 用合成任务配置跑几轮训练，打开结果目录的 `rollout_info.jsonl`，确认每行出现了 `rollout_info/ep_kl_div_total` 与 `rollout_info/ep_kl_div_total_std`。
5. 思考题（写进你的笔记）：`ep_kl_div_total` 与已有的 `ep_kl_rew` 是什么定量关系？（提示：`kl_reward = −coeff × kl_div`，而 `coeff` 每轮 rollout 之后会变——所以两条曲线的比值应该追随 `rollout_info/kl_coeff` 的轨迹。）

**验收标准**：`rollout_info.jsonl` 中新键的数值 ≈ `ep_kl_rew` 的 \(-1/\text{kl\_coeff}\) 倍（每轮用当轮的 `kl_coeff` 换算）。具体数值**待本地验证**。

## 6. 本讲小结

- **rollout 是一条双拍流水线**：`collect_rollouts` 外层循环驱动，`generate_batch` 先整批 HF `generate` 拿动作，再逐步回放做三路前向（policy/value/ref）——十个关键步骤串起"生成 → 计量 → 环境交互 → 登记"。
- **KL 奖励在回放循环内在线计算**（`kl_div = raw − ref`，`kl_reward = −coeff × kl_div`），逐 token 叠加进 `total_reward`；这是策略偏离参考模型的"逐刻度账单"，与稀疏的任务奖励互补。
- **转移先按 env 暂存成 `TransitionInfo`，再摊平进 1-D 扁平 buffer**：暂存服务于批式奖励回填、GAE bootstrap 与 episode 统计；扁平（`n_envs=1`）是因为 episode 长短不齐，回合边界改由 `episode_start` 标记表达。
- **GAE 恰在 buffer 翻满的瞬间触发一次**，末位 bootstrap 用"同 episode 下一条转移的 value（哪怕它没进 buffer）或 0"；**批式奖励的回填发生在 `_add_to_buffer` 的最前面**，顺序铁律为"回填 → 统计 → 进 buffer → GAE"。
- **`ep_rew` 统计的是纯任务奖励的回合和**，`ep_kl_rew` 是回合 KL 代价，两者都在 `rollout_info.jsonl` 里，是观察"奖励 vs 偏离"权衡的第一手数据。

## 7. 下一步学习建议

- **下一讲 u5-l2**：精读 `KLController`。本讲只看到了 `kl_controller.step(mean_kl)` 的调用点与 `kl_coeff` 的消费方式，下一讲拆解它的自适应规则（clip ±0.2、步长 0.1）、`target_kl` 的意义，以及 KL 系数如何随 warm start 保存恢复。
- **u5-l3 之前的热身**：本讲到 `rollout_buffer.get()` 之前为止。建议先自己打开 [rl4lms/algorithms/ppo/ppo.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py) 的 `train()`，找到 `rollout_buffer.get(self.batch_size)` 的调用位置，看 buffer 里本讲登记的 `old_log_prob`、`values`、`advantages` 如何变成 PPO 的三类损失——把"rollout → 训练"的闭环先自己读完整。
- **源码延伸阅读**：对照 SB3 原版 `OnPolicyAlgorithm.collect_rollouts`（stable-baselines3 1.5.1a5，[requirements.txt:12](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/requirements.txt#L12)），逐行比较它与本讲重写版的差异，能最直观地理解"为什么 LM 生成需要专门的 rollout"。
