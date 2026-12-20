# PPO 训练循环精读

> 所属：第 5 单元「在线策略算法与 Rollout 机制」，编号 u5-l3，依赖 u5-l1（rollout 主链路）与 u5-l2（KL 奖励）。

## 1. 本讲目标

学完本讲，你应该能够：

1. **写出 PPO 的总损失**，并把每一项（clipped surrogate 策略损失、熵正则、值损失）对应到 `rl4lms/algorithms/ppo/ppo.py` 中的具体代码行。
2. **理解 ratio、clip_range 与优势（advantage）三者如何配合**：为什么 `min + clamp` 的组合能限制单步更新幅度，以及 clip 是"单边"的。
3. **说出 `alg.args.target_kl` 早停触发的确切行为**（触发时当前 minibatch 不更新、跳过本轮剩余 epoch、只影响本轮迭代），并把它与 `kl_div.target_kl`（KL 控制器）清晰区分。
4. **对照 SB3 原版**，指出 RL4LMs 的 `ppo.py` 为适配 LM 策略改了哪几处、为什么这样改。

## 2. 前置知识

在进入源码前，先用通俗语言补齐几个概念。

**（1）PPO 在更新什么。** 第 4 单元我们知道了：策略（policy 模型）在每个状态下对整个词表输出一个分布，动作就是从中选一个 token。PPO 的目标是让"好动作"的概率变大、"坏动作"的概率变小，好坏由优势 \(A_t\) 衡量。\(A_t>0\) 表示这个动作比该状态下策略的平均水平更好。

**（2）为什么需要 importance ratio。** PPO 不是采一条学一条：它先把一整轮 rollout 数据（u5-l1 产出的扁平 buffer）**复用** `n_epochs` 遍。第一次更新之后，模型参数已经变了，但 buffer 里的样本还是老策略采的。于是要用重要性采样修正：

\[ r_t = \frac{\pi_\theta(a_t\mid s_t)}{\pi_{\theta_{\text{old}}}(a_t\mid s_t)} = \exp\big(\log\pi_\theta - \log\pi_{\theta_{\text{old}}}\big) \]

代码里就是新算出的 `log_prob` 减去 buffer 里的 `old_log_prob` 再取指数。第一轮第一个 minibatch 时两者逐位相同，所以 \(r_t = 1\)。

**（3）为什么需要 clip。** ratio 会随更新漂移；漂太多，重要性采样的估计就不可信了。PPO 的做法是给 ratio 套一个"信任域"：把 \(r_t\) 截断在 \([1-\epsilon,\ 1+\epsilon]\)（\(\epsilon\) 即 `clip_range`，默认 0.2）。截断是**单边**的：它只挡住"朝有利方向走得太远"的梯度，不阻止策略变差方向上的修正——这是 PPO 保持简洁又能稳定收敛的关键设计。

**（4）熵正则。** 语言模型的动作空间有 5 万多个 token，策略很容易"坍缩"成反复输出同一串低风险 token（比如复读 prompt）。在损失里加一项 \(-\alpha \cdot H(\pi)\)（\(\alpha\) 即 `ent_coef`）奖励分布的熵，就是给探索上保险。对文本生成任务这一项往往比在 Atari/MuJoCo 里更重要。

**（5）KL 在 RL4LMs 里有两副面孔**（u5-l2 已讲，这里只列结论）：
- rollout 期算的 `kl_div = raw_log_prob − ref_log_prob`（策略 vs **冻结参考模型**）被折算成 KL **奖励**进 buffer——PPO 的损失里**根本没有 ref 模型**；
- 本讲的 `approx_kl` 是更新前后**新旧策略**之间的 KL，只用于**早停与监控**。

**（6）buffer 里已经备好的原料**（u5-l1）：`observations`（六键 Dict）、`actions`（token id）、`old_log_prob`、`old_values`（rollout 时的 critic 输出）、`advantages` 与 `returns`（GAE 在 buffer 翻满瞬间算好）。`train()` 只是个"消费端"。

## 3. 本讲源码地图

| 文件 | 角色 | 本讲关注点 |
| --- | --- | --- |
| `rl4lms/algorithms/ppo/ppo.py` | PPO 算法本体（fork 自 SB3） | `train()` 全流程：损失、早停、日志 |
| `rl4lms/envs/text_generation/alg_wrappers.py` | `wrap_onpolicy_alg` 类工厂 | buffer 数据的来源（`add`/GAE）、KL 奖励、rollout 日志 |
| `rl4lms/envs/text_generation/training_utils.py` | OnPolicyTrainer | 每个迭代如何调用 `alg.learn()` |
| `rl4lms/envs/text_generation/logging_utils.py` | Tracker | `training_info.jsonl` 的落盘 |
| `rl4lms/envs/text_generation/policy/base_policy.py` | 策略公共契约 | `EvaluateActionsOutput`、优化器覆盖哪些参数 |
| `rl4lms/envs/text_generation/policy/causal_policy.py` | 因果 LM 策略实现 | `evaluate_actions` 的组合方式（值/熵从哪来） |
| `rl4lms/envs/text_generation/registry.py` | 七大注册表 | `"ppo"` 如何解析成类与包装器 |
| `scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml` | 合成任务配置 | 超参数实例（本讲所有数字都取自它） |
| SB3 [`ppo.py`（v1.5.0 tag）](https://github.com/DLR-RM/stable-baselines3/blob/v1.5.0/stable_baselines3/ppo/ppo.py) | 对照原版 | 差异比对 |

> 说明：`requirements.txt` 锁定的版本是 `stable-baselines3==1.5.1a5`，但 GitHub 上并没有 `v1.5.1a5` 这个 tag（对 `raw.githubusercontent.com` 请求该 tag 返回 404），所以本讲用最接近的公开 tag `v1.5.0` 作对照；`rl4lms` 副本中出现的 `policy_aliases` 字段在 v1.5.0 里尚不存在，可佐证它确实 fork 自 1.5.1a 系列。

## 4. 核心概念与源码讲解

### 4.1 损失函数拆解

#### 4.1.1 概念说明

PPO 的总损失由三项组成，代码位置在 [rl4lms/algorithms/ppo/ppo.py:267](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L267)：

\[ \mathcal{L} = \underbrace{L^{\text{CLIP}}}_{\text{策略损失}} \;+\; \underbrace{\alpha \cdot L^{\text{ENT}}}_{\text{熵正则}} \;+\; \underbrace{\beta \cdot L^{\text{VF}}}_{\text{值损失}} \]

**策略损失（clipped surrogate）**，代码 [rl4lms/algorithms/ppo/ppo.py:233-237](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L233-L237)：

\[ L^{\text{CLIP}} = -\,\mathbb{E}_t\Big[\min\big(r_t A_t,\ \operatorname{clip}(r_t,\,1-\epsilon,\,1+\epsilon)\,A_t\big)\Big] \]

三项的配合关系可以这样理解（取 \(\epsilon=0.2\)）：

- 当 \(A_t>0\)（动作好）：目标是把 \(r_t\) 推大；可一旦 \(r_t>1.2\)，min 里取到的就是被 clip 截断的第二项——**梯度为零**，"已经充分强化过的动作"不再继续加分。
- 当 \(A_t<0\)（动作差）：目标是把 \(r_t\) 压小；当 \(r_t<0.8\) 时同样梯度归零，避免在已经很差的动作上反复踩踏导致采样分布失真。
- 当 \(A_t\) 接近 0：无论 \(r_t\) 多大，两个分支都接近 0，几乎不更新——无信息量的样本不产生大梯度。

**优势归一化**：每个 minibatch 内做 \(\hat{A}_t = (A_t - \mu)/(\sigma + 10^{-8})\)（[ppo.py:219-223](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L219-L223)）。它把不同 minibatch 的"好/坏"统一到可比较的尺度上，也顺带把学习率对奖励量纲的敏感性消掉了；代价是单个 minibatch 只有 1 个样本时 \(\sigma=0\)，这正是构造器里 `batch_size > 1` 断言存在的原因（[ppo.py:132-137](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L132-L137)）。

**熵正则**：LM 策略会返回解析熵（对词表 logits 建 categorical 分布算出的 \(H(\pi_\theta)\)，见 [rl4lms/envs/text_generation/policy/causal_policy.py:208-220](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L208-L220)），所以代码走 `else` 分支 \(L^{\text{ENT}} = -\mathbb{E}[H]\)（[ppo.py:258-263](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L258-L263)）：最小化损失 = 最大化熵。`entropy is None` 的兜底分支（用 \(-\log\pi\) 近似熵）是为没有解析分布的 SB3 策略准备的，LM 场景不会走到。

**值损失**（[ppo.py:245-256](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L245-L256)）：\(L^{\text{VF}} = \mathbb{E}\big[(R_t - V_\theta(s_t))^2\big]\)，其中 \(R_t\) 是 GAE 的 TD(\(\lambda\)) 目标（u5-l1 里 `compute_returns_and_advantage` 算出的 `returns`），\(V_\theta(s_t)\) 是 critic（value 模型 + value head，见 u4-l2）在新参数下对观测的重估值。`clip_range_vf` 默认 `None`，不做值裁剪。

**容易混淆的一点**：KL 惩罚**不在**这个损失里。它早在 rollout 阶段就以 KL 奖励的形式混进了 `total_reward`（[rl4lms/envs/text_generation/alg_wrappers.py:238-248](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L238-L248)），经过 GAE 变成 `advantages`/`returns` 的一部分——PPO 对此一无所知，`train()` 从头到尾不碰 ref 模型。

#### 4.1.2 核心流程

先定位 `train()` 何时被调用。训练器每个迭代执行一次 `alg.learn(n_envs × n_steps)`（[rl4lms/envs/text_generation/training_utils.py:173-174](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L173-L174)、[training_utils.py:200-205](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L200-L205)）。SB3 的 `OnPolicyAlgorithm.learn()` 主循环是"收集一轮 → 更新一次"（对照 [SB3 v1.5.0 on_policy_algorithm.py](https://github.com/DLR-RM/stable-baselines3/blob/v1.5.0/stable_baselines3/common/on_policy_algorithm.py) 的 `learn()`：`while self.num_timesteps < total_timesteps: collect_rollouts(...); ...; self.train()`）。由于 `learn()` 的 `total_timesteps` 恰好等于 buffer 容量，**一个迭代 = 恰好一次 collect_rollouts + 一次 train()**。

`train()` 本身的流程（伪代码）：

```text
train():
    按 lr_schedule 更新学习率；按进度算 clip_range
    初始化各损失统计列表
    for epoch in range(n_epochs):            # 对同一份 buffer 重复 n_epochs 遍
        for minibatch in buffer.get(batch_size):   # 顺序切成 minibatch
            actions 转 long                    # Discrete 动作是 token id
            (values, log_prob, entropy) = policy.evaluate_actions(obs, actions)
            优势 minibatch 内标准化
            ratio = exp(log_prob − old_log_prob)
            计算三项损失，总损失 = 策略 + ent_coef×熵 + vf_coef×值
            估计 approx_kl；若超 1.5×target_kl → break（早停）
            zero_grad → backward → 梯度裁剪 → optimizer.step()
    汇总日志（SB3 logger + RL4LMs Tracker）
```

用 `gpt2_ppo.yml` 的真实数字代入（[gpt2_ppo.yml:25-33](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L25-L33)）：

- `n_envs=10`，`n_steps=128` → buffer 容量 = 1280 个转移（每个转移 = 一次 token 选择）；
- `batch_size=64` → 1280 ÷ 64 = 20 个 minibatch，整除，不会触发构造器里的截断警告（[ppo.py:146-156](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L146-L156)）；
- `n_epochs=5` → 一轮 `train()` 最多 5 × 20 = **100 次参数更新**；
- `ent_coef=0.001`、`learning_rate=1e-6`，`clip_range` 未配置 → 取默认 0.2，`vf_coef=0.5`，`normalize_advantage=True`。

> **读源码彩蛋（调度失效）**：由于每个迭代都以默认 `reset_num_timesteps=True` 重新调用 `learn()`（[ppo.py:329-340](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L329-L340)），而 rollout 结束时计数 `num_timesteps` 已经达到（甚至因 episode 提前终止、批量生成多跑几步而超过）本轮 `total_timesteps`，所以 `train()` 里读到的 `_current_progress_remaining` 恒约等于 0（可能为负）。结论：**任何"随训练进度衰减"的 lr/clip_range schedule 在 RL4LMs 的这种调用方式下都会退化为恒取终点值**——实践中请像 `gpt2_ppo.yml` 一样直接配常数。

#### 4.1.3 源码精读

**（a）minibatch 循环与动作整形。**

[rl4lms/algorithms/ppo/ppo.py:201-217](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L201-L217)：外层 `n_epochs` 遍、内层遍历 `self.rollout_buffer.get(self.batch_size)`（[ppo.py:204](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L204)）；`Discrete` 动作从 float 转 long（buffer 以浮点存 token id，[ppo.py:206-209](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L206-L209)）。随后调用 `policy.evaluate_actions(observations, actions)`——注意返回值是 LM 策略契约定义的 **`EvaluateActionsOutput` dataclass**（字段 `values`/`log_prob`/`entropy`，[rl4lms/envs/text_generation/policy/base_policy.py:23-35](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L23-L35)），而不是 SB3 的三元组：

```python
evaluation_output: EvaluateActionsOutput = self.policy.evaluate_actions(
    rollout_data.observations, actions)
values, log_prob, entropy = evaluation_output.values, evaluation_output.log_prob, evaluation_output.entropy
```

这是本讲最重要的"数据来源"：minibatch 里的每个转移，都会在**新参数下整段重算**一次前向（不用 KV 缓存，见 u4-l2 的 `evaluate_actions` 实现），从而拿到当前的 \(\log\pi_\theta\)、\(V_\theta(s)\) 与熵。而 `old_log_prob`、`old_values`、`advantages`、`returns` 全部来自 rollout 阶段的 buffer 写入（[rl4lms/envs/text_generation/alg_wrappers.py:312-321](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L312-L321)）与 GAE 计算（[alg_wrappers.py:324-345](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L324-L345)）。

**（b）优势归一化。**

[rl4lms/algorithms/ppo/ppo.py:219-223](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L219-L223)：`normalize_advantage=True`（默认）时对**当前 minibatch** 的优势做零均值、单位方差标准化，`+1e-8` 防 0 方差。注意它在 minibatch 循环内，所以每个 minibatch 用各自的 \(\mu,\sigma\)。

**（c）ratio 与 clipped surrogate。**

[rl4lms/algorithms/ppo/ppo.py:225-226](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L225-L226) 先算 ratio；[ppo.py:233-237](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L233-L237) 是 4.1.1 公式的逐字实现：

```python
policy_loss_1 = advantages * ratio
policy_loss_2 = advantages * th.clamp(ratio, 1 - clip_range, 1 + clip_range)
policy_loss = -th.min(policy_loss_1, policy_loss_2).mean()
```

**（d）clip_fraction（只用于日志）。**

[rl4lms/algorithms/ppo/ppo.py:241-243](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L241-L243)：统计 minibatch 里 \(|r_t - 1| > \epsilon\) 的 token 占比。它是观察"更新有多激进"的第一指标：持续接近 0 说明策略几乎没动（可能学习率太小），长期偏大说明每轮更新都在信任域边缘反复横跳。

**（e）值损失。**

[rl4lms/algorithms/ppo/ppo.py:245-256](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L245-L256)：`clip_range_vf=None` 时直接用新值 `values_pred = values`，对 `rollout_data.returns` 做 MSE。若配了 `clip_range_vf`，则把"新值相对旧值的偏移"截断在 ±`clip_range_vf` 内——注释特别提醒这依赖奖励量纲，文本任务的奖励尺度差异很大，故默认关闭。

**（f）熵损失与总损失。**

[rl4lms/algorithms/ppo/ppo.py:258-267](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L258-L267)：

```python
if entropy is None:
    entropy_loss = -th.mean(-log_prob)     # 近似熵（LM 策略不会走这支）
else:
    entropy_loss = -th.mean(entropy)        # 解析熵：越大（负得越多）探索越强
loss = policy_loss + self.ent_coef * entropy_loss + self.vf_coef * value_loss
```

注意日志里的 `entropy_loss` 是 **\(-\mathbb{E}[H]\)**：**越负 = 熵越大 = 探索越强**；逐渐趋近 0 意味着策略在坍缩。

**（g）优化器与梯度裁剪。**

[rl4lms/algorithms/ppo/ppo.py:286-292](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L286-L292)：标准四步 `zero_grad → backward → clip_grad_norm_(max_grad_norm=0.5) → step`。两点值得注意：

- 优化器早在策略构造时就建好了（[rl4lms/envs/text_generation/policy/base_policy.py:141-162](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L141-L162)）：以 `policy.named_parameters()` 分两组配 AdamW 权重衰减（bias/LayerNorm 不衰减）。由于 policy 模型（actor）、value 模型 + value head（critic）都是策略对象的子模块，**优化器同时管 actor 和 critic**；ref 模型虽然也出现在 `named_parameters()` 里，但它的输出从不参与损失反传、梯度恒为 `None`，PyTorch 优化器会自动跳过它——"冻结"不是显式排除，而是"永远没有梯度"。
- `clip_grad_norm_` 作用在**全部参数的联合范数**上（[ppo.py:290-291](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L290-L291)）：actor（GPT-2 主体）与 critic（value head）共享 0.5 的总预算，critic 的梯度大时 actor 的有效步长会被挤占。

#### 4.1.4 代码实践

**实践：验证"训练前向能精确重建 rollout 时的 log_prob"（ratio ≈ 1）。**

作者在 fork 里留了一组被注释掉的断言（[rl4lms/algorithms/ppo/ppo.py:227-231](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L227-L231)），意图是：第一个 epoch 的第一个 minibatch 上，新算出的 `log_prob`/`values` 应与 buffer 里的旧值一致。我们在自己的克隆里（不要提交、不要改动上游）把它解开跑一次。

1. **实践目标**：亲眼验证"rollout 用 KV 缓存增量前向"与"训练整段重算前向"在数值上一致——这是 PPO 的 ratio 初值为 1、整个算法成立的前提。
2. **操作步骤**：
   - 复制 `scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml` 到任意目录，把 `train_evaluation.n_iters` 改成 `2`；
   - 在自己的克隆中把 `rl4lms/algorithms/ppo/ppo.py` 第 227-229 行的注释解开（只解开 **ratio 断言**那一段，第二个 values 断言先留着）；
   - 若在 GPU 上遇到设备不匹配报错，把 `th.tensor(1.0)` 换成 `th.ones_like(th.mean(ratio))`；
   - 运行 `python scripts/training/train_text_generation.py --config_path <你的配置> --base_path_to_store_results <结果目录>`。
3. **需要观察的现象**：第一个迭代的 `train()` 进入时不抛 `AssertionError`，说明 ratio 均值在 \(1 \pm 10^{-3}\) 内。
4. **预期结果**：断言应当通过（dropout 全程关闭、两次前向确定性，见 u4-l2）。若**不通过**，说明策略的两种前向路径不一致（典型原因：误开了 dropout/训练模式、观测 padding 不一致），这正是这组断言的用途——它是排查"训练不收敛但 rollout 指标正常"类问题的第一现场。具体数值表现：**待本地验证**。
5. **进阶（可选）**：再解开 values 断言，你大概率会遇到形状/广播问题（`values` 已被 flatten 成 `(batch,)`，而 `old_values` 是 `(batch,1)`），需要把两边都 flatten 成同形后再比。修好它本身就是一次很好的张量形状调试练习。

#### 4.1.5 小练习与答案

**练习 1**：按 `gpt2_ppo.yml` 的配置，一轮 `train()` 最多发生多少次参数更新？若把 `batch_size` 改成 96 会发生什么？

**参考答案**：最多 5 epochs × 20 minibatches = 100 次。改成 96 后 1280 ÷ 96 = 13 余 32，构造器会发出警告（[ppo.py:146-156](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L146-L156)）：每轮出现 13 个完整 minibatch 后再拼一个 32 条的"截断尾批"，且 `batch_size > 1` 仍满足、断言不拦截；尾批小，优势归一化的方差估计更抖。

**练习 2**：`ent_coef=0` 时熵损失项还在 loss 里吗？为什么还说它"关闭"了？

**参考答案**：在。`loss = policy_loss + 0 * entropy_loss + vf_coef * value_loss`，熵项以系数 0 相乘，梯度也为 0——数学上等于不存在，但 `entropy_loss` 仍会被计算并记入日志，因此 `ppo/entropy_loss` 曲线仍可用来监控坍缩。

**练习 3**：为什么优势归一化必须放在 minibatch 循环内，而不是在进 buffer 前对整个 buffer 做一次？

**参考答案**：代码位置决定语义：`rollout_data.advantages` 在 [ppo.py:219-223](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L219-L223) 是按当前 minibatch 标准化的。按 minibatch 归一化让每个批次的梯度尺度与该批优势的绝对量纲无关（不同 iter 的 KL 奖励尺度会漂移，u5-l2 讲过 kl_coeff 会自适应），训练更稳；代价是若 minibatch 内样本高度相关（文本任务里相邻 token 就是如此），\(\mu,\sigma\) 的估计有偏。这是 PPO 原论文之后的工程实践选择，RL4LMs 完整继承了 SB3 的做法。

### 4.2 早停与日志

#### 4.2.1 概念说明

**为什么要 KL 早停。** clip 只约束"每个 token 的 ratio"，但一个 minibatch 里要对全部 LM 参数走一次完整的 AdamW 步；`n_epochs` 遍反复回放后，策略的整体漂移仍可能过大。PPO 因此在**每个 minibatch 更新前**先估计一次新旧策略的 KL，超过阈值就提前收工——这是对"clipping 不够"的兜底（PPO 注释引用了 SB3 issue #213，见 [ppo.py:55-58](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L55-L58)）。

**approx KL 的 k3 估计器**（[ppo.py:269-277](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L269-L277)）。令 \(r = \log\pi_\theta - \log\pi_{\theta_{\text{old}}}\)（log-ratio），代码计算：

\[ \widehat{D_{KL}} = \mathbb{E}_{a\sim\pi_{\text{old}}}\big[(e^{r} - 1) - r\big] \]

它是对 \(D_{KL}(\pi_{\text{old}} \,\|\, \pi_\theta)\) 的无偏估计（把期望展开：\(\mathbb{E}[e^r] = 1\)，\(\mathbb{E}[r] = -D_{KL}\)），而且**逐点非负**（\(e^r \ge 1 + r\) 恒成立）。相比早期 SB3 用的二阶近似 \(\tfrac{1}{2}\mathbb{E}[r^2]\)（可能估出负值），k3 更稳健——代码注释里给了完整出处（issue #417、PR #419 与 Schulman 的博客）。

**三个容易混淆的"KL"**，务必分清：

| 名称 | 比较对象 | 计算位置 | 用途 | 阈值参数 |
| --- | --- | --- | --- | --- |
| `kl_div`（rollout 期） | 策略 vs **冻结 ref 模型** | [alg_wrappers.py:238-239](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L238-L239) | 折成 KL 奖励进 buffer；日志 `rollout_info/kl_div_mean` | `kl_div.target_kl`（KLController 自适应 `kl_coeff`，u5-l2） |
| `approx_kl_div`（训练期） | 更新后策略 vs **rollout 时策略** | [ppo.py:273-277](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L273-L277) | 早停判断；日志 `ppo/approx_kl` | `alg.args.target_kl`（触发线 = 1.5 × 该值） |
| `ep_kl_rew` | 第一项的回合和 | [alg_wrappers.py:347-349](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L347-L349) | 观察每回合为"不跑偏"付出的奖励代价 | — |

#### 4.2.2 核心流程

**早停的触发行为**（学习目标 3 的答案），逐条对应 [ppo.py:279-295](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L279-L295)：

1. 条件：`self.target_kl is not None and approx_kl_div > 1.5 * self.target_kl`——注意是**整个 buffer 的策略级 KL**（按 minibatch 采样估计），且阈值放宽 1.5 倍；
2. 触发时**当前 minibatch 不更新参数**：`break` 发生在 optimizer 步骤（[ppo.py:286-292](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L286-L292)）之前；
3. `continue_training=False` 使内层 minibatch 循环退出后，外层 epoch 循环也在 [ppo.py:294-295](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L294-L295) 立刻退出——**本轮迭代剩余的 minibatch 与 epoch 全部跳过**；
4. `verbose >= 1` 时向 stdout 打印 `Early stopping at step {epoch} due to reaching max kl: ...`（注意 `{epoch}` 其实是 epoch 序号，措辞有点误导）；
5. 早停**只影响本轮 `train()`**：下个迭代 `learn()` 重来，`continue_training` 重新初始化为 True；`self._n_updates += self.n_epochs`（[ppo.py:297](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L297)）也照加满 `n_epochs`，不因早停打折；
6. 默认配置里**早停是关闭的**：`gpt2_ppo.yml` 的 `alg.args` 没写 `target_kl`（对照 [gpt2_ppo.yml:27-33](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L27-L33)），构造器默认 `None`（[ppo.py:95](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L95)）；YAML 里那个 `target_kl: 2` 长在 `kl_div` 子块下（[gpt2_ppo.yml:34-36](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L34-L36)），是 **KLController** 的目标，与早停无关。

**日志的双通道**。`train()` 末尾把统计写往两个完全不同的地方：

- SB3 自带通道（[ppo.py:302-317](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L302-L317)）：`self.logger.record(...)` 记录 `train/entropy_loss`、`train/policy_gradient_loss`、`train/value_loss`、`train/approx_kl`、`train/clip_fraction`、`train/loss`、`train/explained_variance` 等。RL4LMs 默认不配 `tensorboard_log`，这些最多随 `verbose: 1` 打到控制台（且由 SB3 `learn()` 循环里的 `logger.dump` 刷出，会**晚一个迭代**才显示），**不落盘**；
- RL4LMs 新增通道（[ppo.py:319-327](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L319-L33)）：组装 `train_info` 字典（键名带 `ppo/` 前缀，共五项：`entropy_loss`、`policy_gradient_loss`、`value_loss`、`approx_kl`、`explained_variance`），交给 `self._tracker.log_training_infos()`，追加写入结果目录的 **`training_info.jsonl`**（[rl4lms/envs/text_generation/logging_utils.py:135-144](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L135-L144)）。每个迭代一行，`clip_fraction`/`clip_range`/总 `loss` 不在其中（只在 SB3 通道）。

**统计口径的三个细节**（读 `train()` 循环结构即可发现）：

- `pg_losses`/`value_losses`/`entropy_losses`/`clip_fractions` 在 epoch 循环**外**初始化（[ppo.py:194-196](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L194-L196)），均值跨所有已处理的 minibatch；
- `approx_kl_divs` 却在 epoch 循环**内**每轮重置（[ppo.py:202](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L202)），所以日志里的 `approx_kl` 只是**最后一个 epoch** 的均值（若中途早停则只含到 break 为止的样本）；
- `train/loss`（[ppo.py:307](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L307)）只保留**最后一个 minibatch** 的标量，不要拿它当整轮损失。

**`explained_variance`**（[ppo.py:298-299](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L298-L299)）：\(1 - \operatorname{Var}(R_t - V(s_t)) / \operatorname{Var}(R_t)\)。接近 1 说明 critic 很好地预测了回报；接近 0 甚至为负说明 value head 在"瞎猜"，优势信号噪声大。

#### 4.2.3 源码精读

**（a）approx KL 与早停判断。**

[rl4lms/algorithms/ppo/ppo.py:269-284](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L269-L284)：

```python
with th.no_grad():
    log_ratio = log_prob - rollout_data.old_log_prob
    approx_kl_div = th.mean((th.exp(log_ratio) - 1) - log_ratio).cpu().numpy()
    approx_kl_divs.append(approx_kl_div)

if self.target_kl is not None and approx_kl_div > 1.5 * self.target_kl:
    continue_training = False
    if self.verbose >= 1:
        print(f"Early stopping at step {epoch} due to reaching max kl: {approx_kl_div:.2f}")
    break
```

这段在 `no_grad` 下算（不参与梯度），并且**先判断后更新**——保证了触发 minibatch 的零副作用。

**（b）SB3 logger 与 RL4LMs train_info。**

SB3 记录块：[rl4lms/algorithms/ppo/ppo.py:302-317](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L302-L317)；RL4LMs 落盘块：[rl4lms/algorithms/ppo/ppo.py:319-327](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L319-L327)：

```python
train_info = {
    "ppo/entropy_loss":  np.mean(entropy_losses).item(),
    "ppo/policy_gradient_loss": np.mean(pg_losses).item(),
    "ppo/value_loss": np.mean(value_losses).item(),
    "ppo/approx_kl": np.mean(approx_kl_divs).item(),
    "ppo/explained_variance": explained_var
}
self._tracker.log_training_infos(train_info)
```

`log_training_infos` 把字典追加写入 `training_info.jsonl`（[rl4lms/envs/text_generation/logging_utils.py:135-144](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L135-L144)），与 rollout 侧的 `rollout_info.jsonl`（[logging_utils.py:124-133](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L124-L133)，由 `collect_rollouts` 末尾写入，[alg_wrappers.py:397-398](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L397-L398)）并列。**前者描述"更新"，后者描述"采样"**，对照读这两份文件是诊断训练的标准姿势。

**（c）KLController 在 rollout 末尾的步进（对照记忆点）。**

[rl4lms/envs/text_generation/alg_wrappers.py:400-403](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L400-L403) 在每轮 rollout 结束后用 `kl_div_mean` 步进 KLController——这发生在 `train()` **之前**。整条时间线：`collect_rollouts`（KL 奖励→buffer→GAE→rollout 日志→步进 KLController）→ `train()`（PPO 更新→train 日志）。

#### 4.2.4 代码实践

**实践：让早停真正触发一次。**

1. **实践目标**：亲眼看到早停打印，并验证它"只影响本轮、不影响下轮"。
2. **操作步骤**：
   - 复制 `gpt2_ppo.yml`，在 `alg.args` 中新增 `target_kl: 0.05`，并把 `learning_rate` 临时调大到 `0.0005`（默认 1e-6 时每步策略漂移极小，早停可能永远不触发），`n_iters` 设为 3，`train_evaluation.eval_every` 设为 3 以省时间；
   - 运行入口脚本（同 4.1.4 的命令形式），盯住 stdout；
   - 结束后打开结果目录的 `training_info.jsonl`，逐行查看 `ppo/approx_kl`。
3. **需要观察的现象**：控制台出现 `Early stopping at step 0/1/... due to reaching max kl: 0.xx`；`ppo/approx_kl` 在配置了 `target_kl: 0.05` 的那几轮明显大于不配时的数值；早停轮的下一个迭代训练照常进行（没有连锁停机）。
4. **预期结果**：学习率调大后，若干迭代内应当能看到至少一次早停打印；把 `learning_rate` 恢复 `0.000001` 后 `ppo/approx_kl` 会回落到接近 0 的量级、早停消失。具体在第几个迭代触发取决于随机性：**待本地验证**。

#### 4.2.5 小练习与答案

**练习 1**：早停触发时，本轮已经完成和尚未执行的更新各是什么状态？

**参考答案**：已经完成的 minibatch 更新（含梯度裁剪与 optimizer.step）全部生效；**触发早停的那个 minibatch 及其后的一切都不更新**（break 在 optimizer 步之前），下个迭代从头再来。所以早停的粒度是"本轮 train() 提前收工"，不是"全局停机"。

**练习 2**：`rollout_info.jsonl` 与 `training_info.jsonl` 各自由谁写入、各写什么、各在什么时机？

**参考答案**：`rollout_info.jsonl` 由 `Tracker.log_rollout_infos` 写（[logging_utils.py:124-133](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L124-L133)），在每轮 `collect_rollouts` 末尾调用（[alg_wrappers.py:397-398](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L397-L398)），记录采样侧统计（`ep_rew`、`ep_kl_rew`、`kl_div_mean`、`kl_coeff`、`ep_lens` 及各自标准差）。`training_info.jsonl` 由 `Tracker.log_training_infos` 写（[logging_utils.py:135-144](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L135-L144)），在每次 `train()` 末尾由 PPO 调用（[ppo.py:319-327](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L319-L327)），记录更新侧统计（五项 `ppo/*`）。两份文件每迭代各追加一行，可按行号对齐。

**练习 3**：为什么 `ppo/approx_kl` 用 `E[(e^r − 1) − r]` 而不是更简单的 `E[r]`（平均 log-ratio）或 `E[r²]/2`？

**参考答案**：`E[r]` 在样本数有限时是 \(D_{KL}\) 的有偏估计（期望上等于 \(-D_{KL}\) 的相反数方向还不稳）；`E[r²]/2` 是二阶泰勒近似，小漂移时尚可、大漂移时低估严重且可能为负。k3 估计器无偏（对从 \(\pi_{old}\) 采出的样本求期望恰好等于 \(D_{KL}(\pi_{old}\|\pi_{\text{new}})\)）且**逐点非负**，天然适合做"超过阈值就停"的判断。PPO 文件里的注释（[ppo.py:269-272](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L269-L272)）直接给出了 issue/PR/博客三处出处。

### 4.3 与 SB3 原版的差异

#### 4.3.1 概念说明

RL4LMs 的 `ppo.py` 不是从零写的：`requirements.txt` 锁定 `stable-baselines3==1.5.1a5`（[requirements.txt:12](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/requirements.txt#L12)），这个文件就是从 SB3 的 `ppo.py` fork 而来（docstring 中保留的 "This implementation borrows code from OpenAI Spinning Up..." 字样原封未动）。对照可公开访问的 [SB3 v1.5.0 ppo.py](https://github.com/DLR-RM/stable-baselines3/blob/v1.5.0/stable_baselines3/ppo/ppo.py) 逐行比对可以确认一个重要判断：

> **核心数学一行未改**——ratio、clipped surrogate、优势归一化、值损失、熵正则、approx KL、早停、梯度裁剪全部与 SB3 原版一致。RL4LMs 改的只是"胶水"：策略接口、训练模式、日志落盘、构造器参数。

这个设计直接支撑了第 7 单元将讲的扩展哲学：**算法层只负责更新规则，rollout/奖励/日志全部由 `wrap_onpolicy_alg` 代劳**——所以算法作者只需写一个 `train()`（u7-l2）。而每一处"胶水"改动背后都有一个 LM 特有的理由，下面逐一拆解。

#### 4.3.2 核心流程

差异总表（fork 副本 vs SB3 原版）：

| # | 差异 | 位置 | 为什么改 |
| --- | --- | --- | --- |
| 1 | 构造器新增必填参数 `tracker: Tracker`，保存为 `self._tracker` | [ppo.py:80](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L80)、[ppo.py:163](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L163) | 把训练指标接入 RL4LMs 的实验工件体系 |
| 2 | `self.policy.set_training_mode(True)` 被注释掉 | [ppo.py:183-184](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L183-L184) | LM 策略必须全程 eval：训练前向要精确重建 rollout 前向（ratio 初值=1），开了 GPT-2 的 dropout 两次前向就不一致 |
| 3 | `evaluate_actions` 返回 `EvaluateActionsOutput` dataclass 而非三元组 | [ppo.py:215-217](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L215-L217)（SB3 原版是 `values, log_prob, entropy = ...`） | 对齐 `LMActorCriticPolicy` 契约（u4-l1）：显式命名字段，防止多个输出类位置错乱 |
| 4 | 新增 `train_info` 字典并经 `self._tracker.log_training_infos` 落盘 | [ppo.py:319-327](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L319-L327) | SB3 的 `self.logger` 默认不落盘；RL4LMs 需要 jsonl 工件做曲线对比 |
| 5 | 调试痕迹：`enumerate(list(...))` + `batch_ix`、`# self.verify_rollout_data(...)`、被注释的 ratio/values 重建断言 | [ppo.py:204-205](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L204-L205)、[ppo.py:227-231](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L227-L231) | 作者开发时校验过"训练前向能重建 rollout 前向"，留下了给后人的路标（4.1.4 的实践就用它） |

另有两个"考古"细节：副本里出现了 `policy_aliases` 字典（[ppo.py:70-74](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L70-L74)），v1.5.0 里还没有——它是 1.5.1a 系列加的，佐证 fork 基点是 `1.5.1a5` 而非 `1.5.0`；`tracker` 参数也没有补进 docstring 的参数说明（[ppo.py:28-68](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L28-L68) 里查无此项）——文档没跟上代码，读源码时别被 docstring 骗了。

还有两处**不是** `ppo.py` 里改的、但同样为 LM 服务的关键差异，发生在装配层：

- **buffer 被整体替换**：`wrap_onpolicy_alg` 用 1 维扁平的 `MaskableDictRolloutBuffer(n_envs=1)` 覆盖了 SB3 默认 buffer（[alg_wrappers.py:112-121](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L112-L121)），以容纳长短不一的文本 episode（u5-l1）；`train()` 只把它当普通 `DictRolloutBuffer` 用，无感知。
- **`collect_rollouts` 被完全重写**：SB3 的版本是逐步"观测→forward→step"，RL4LMs 的版本是"整批 HF generate→逐步回放三路前向"（u5-l1）。`train()` 能原样复用，恰恰因为 SB3 把"采样"与"更新"分开了。

#### 4.3.3 源码精读

**（a）训练模式被刻意冻结。**

[rl4lms/algorithms/ppo/ppo.py:183-184](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L183-L184)：

```python
# Switch to train mode (this affects batch norm / dropout)
# self.policy.set_training_mode(True)
```

SB3 原版这里是启用的 `self.policy.set_training_mode(True)`。注释掉它并不是疏忽：GPT-2/T5 都带 dropout，一旦切到 train mode，`evaluate_actions` 重算出的 `log_prob` 与 rollout 时（eval mode、no_grad）记录的 `old_log_prob` 就会不同，ratio 初值不再精确为 1，整个 clipped surrogate 的前提被破坏。u4-l2 讲过 LM 策略"dropout 全程关闭"，这里就是配套的算法侧改动。

**（b）策略接口换成 dataclass。**

[rl4lms/algorithms/ppo/ppo.py:215-217](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L215-L217) 用 `.values/.log_prob/.entropy` 逐名取值，对应契约 [rl4lms/envs/text_generation/policy/base_policy.py:23-35](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L23-L35)。dataclass 输出让 causal/seq2seq/后续自定义策略都能以同一形状满足算法层，也为 NLPO（u5-l5）在不动 PPO 家族代码的情况下扩展输出字段留了余地。

**（c）tracker 注入链。**

`tracker` 从 YAML 走不到 PPO——它是包装器在运行时注入的：`alg_kwargs["tracker"] = tracker` 后再 `super().__init__(**alg_kwargs)`（[alg_wrappers.py:106-108](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L106-L108)）。而 `alg_kwargs` 的其余键（`n_steps`、`ent_coef`……）来自 YAML 的 `alg.args` 展平（[rl4lms/envs/text_generation/training_utils.py:111-116](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L111-L116)），`kl_div` 子块被单独摘出来传给包装器（[training_utils.py:118-121](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L118-L121)）。`"ppo"` 这个 id 则经注册表解析成 PPO 类与包装函数（[rl4lms/envs/text_generation/registry.py:203-209](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L203-L209)、[registry.py:228-234](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L228-L234)）。

**（d）对照原版的方法。**

最可靠的对照不是背 GitHub，而是 diff 你自己环境里的两份文件——见下面的实践。

#### 4.3.4 代码实践

**实践：亲手 diff 出全部差异。**

1. **实践目标**：用工具而不是记忆，列出 fork 副本与锁版原版的全部差异行。
2. **操作步骤**（在你的 RL4LMs 克隆根目录下）：

   ```bash
   # 第一步：找到本环境安装的 stable-baselines3（u1-l1 已按 requirements 装好，版本应为 1.5.1a5）
   python -c "import stable_baselines3, os; print(os.path.dirname(stable_baselines3.__file__))"

   # 第二步：对照（把 <上一步的输出> 替换为实际路径）
   diff <上一步的输出>/ppo/ppo.py rl4lms/algorithms/ppo/ppo.py
   ```

3. **需要观察的现象**：diff 输出的差异块应当**恰好**落在 4.3.2 表格的五类位置上（import 与 docstring 的小差异除外）：`tracker` 参数与 `self._tracker`、被注释的 `set_training_mode`、`evaluate_actions` 的解包方式、`train_info` 落盘块、`batch_ix/list()/verify_rollout_data/注释断言` 调试痕迹。
4. **预期结果**：除此之外（尤其是 [ppo.py:219-292](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L219-L292) 的损失计算与优化段）应当零差异或仅空白差异。若你的环境装了别的 SB3 版本，diff 会多出无关噪音——先用 `pip show stable-baselines3` 核对版本。具体输出：**待本地验证**。

#### 4.3.5 小练习与答案

**练习 1**：如果把 `set_training_mode(True)` 那行注释解开（恢复 SB3 原状），在 GPT-2 上会发生什么？哪项指标会最先出卖你？

**参考答案**：`train()` 期间开启 dropout，`evaluate_actions` 重算的 `log_prob` 与 rollout 时记录的 `old_log_prob` 不再一致，首个 minibatch 的 ratio 就偏离 1；同时 value 的重建也带噪。最先出卖你的指标是 4.1.4 实践里解开的 ratio 断言（若开启）或日志里的 `ppo/approx_kl`——第一轮迭代它就不再是接近 0 的量级。

**练习 2**：RL4LMs 想让 PPO 支持 `seq2seq` 策略（u4-l3），需要改 `ppo.py` 吗？

**参考答案**：不需要。`train()` 只依赖 `evaluate_actions` 契约与 buffer 形状，causal 与 seq2seq 策略都以 `EvaluateActionsOutput` 返回同形数据；模型差异全部封装在策略层。这正是 u4-l1"dataclass 定死接口返回形状"设计的回报。

## 5. 综合实践

**三组熵系数对照实验：`ent_coef = 0 / 0.001 / 0.01`。**

PPO 对语言模型最大的"性格旋钮"就是熵系数：太小会过早坍缩（复读、不敢试新 token 组合），太大则策略迟迟不定型、收敛慢。本任务用合成任务把它量化。

**步骤 1：准备三份配置。**

从 [scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml) 复制出 `ent0.yml`、`ent001.yml`、`ent01.yml`（放在你自己的目录，不要覆盖仓库文件），每份做相同的三处修改：

- `alg.args.ent_coef`：分别设 `0`、`0.001`、`0.01`；
- `train_evaluation.n_iters`：`100 → 20`（约 20 iter 即可看到趋势），`eval_every` 改成 `10`、`save_every` 改成 `20` 以省时间；
- 其余保持原样（`n_envs=10`、`n_steps=128`、`batch_size=64`、`learning_rate=0.000001`）。

算力紧张时可整体缩小：如 `n_envs: 4`、`n_steps: 64`、`batch_size: 32`（保持 `n_envs × n_steps` 能被 `batch_size` 整除，参见 [ppo.py:146-156](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L146-L156) 的警告与 `batch_size > 1` 断言）。

**步骤 2：分别跑三次，注意用不同的 `experiment_name` 隔离结果目录。**

```bash
python scripts/training/train_text_generation.py \
    --config_path <ent0.yml的路径> \
    --experiment_name ppo_ent0 \
    --base_path_to_store_results ./ent_experiments
```

（`ent001`/`ent01` 同理换 config 与名字。CLI 参数含义见 [scripts/training/train_text_generation.py:60-81](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py#L60-L81)；结果目录为 `{base_path}/{project_name}/{experiment_name}/`。）

**步骤 3：读取并对照曲线。**

每个结果目录下的 `rollout_info.jsonl` 每个迭代追加一行（`collect_rollouts` 末尾写入，[alg_wrappers.py:397-398](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L397-L398)），`training_info.jsonl` 同节奏（每个 `train()` 一行）。示例代码（用于对比读取，非项目自带）：

```python
# 示例代码：并排打印三组实验的 ep_rew 与熵
import json, pandas as pd

def load(path):
    with open(path) as f:
        return pd.DataFrame([json.loads(l) for l in f])

for name in ["ppo_ent0", "ppo_ent001", "ppo_ent01"]:
    rl = load(f"./ent_experiments/rl4lm_exps/{name}/rollout_info.jsonl")
    ti = load(f"./ent_experiments/rl4lm_exps/{name}/training_info.jsonl")
    print(name,
          "ep_rew:", rl["rollout_info/ep_rew"].round(3).tolist(),
          "| entropy_loss:", ti["ppo/entropy_loss"].round(3).tolist())
```

**需要观察的现象（对照四个通道）：**

1. `rollout_info/ep_rew`：三组的上升速度与最终水平差异——这是主结论来源；
2. `ppo/entropy_loss`（`training_info.jsonl`）：`ent0` 应该单调向 0 爬（坍缩最快），`ent01` 最负且维持更久（记住：越负 = 熵越大）；
3. `rollout_info/kl_div_mean` 与 `rollout_info/ep_kl_rew`：探索越强，策略离冻结 ref 越远、KL 奖励的"税"越重；同时观察 `rollout_info/kl_coeff` 是否因超出 `target_kl: 2` 而被 KLController 抬升（u5-l2 的负反馈在真实数据里的样子）；
4. `ppo/explained_variance`：三组 critic 拟合质量的差别。

**预期结果（供对照，具体数值待本地验证）**：`ent_coef=0` 收敛快但后期 ep_rew 可能停滞、熵早早触底（有概率出现复读式输出）；`0.001`（默认）在速度与探索间折中；`0.01` 探索充分、熵高，但 ep_rew 上升更慢且波动更大、`ep_kl_rew` 更负。也完全可能观察到 0.01 反而最终奖励更高的现象——这正是要你写结论而不是抄结论的原因。

**步骤 4：写 200 字总结。**

用实验数据回答两个问题：① 熵系数如何影响"探索广度"（用 `ppo/entropy_loss` 作证）与"收敛速度/上限"（用 `rollout_info/ep_rew` 作证）？② 三组里你会为"生成递增数字"这个任务选哪个 `ent_coef`，依据是什么？

## 6. 本讲小结

- **PPO 总损失**（[ppo.py:267](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L267)）= clipped surrogate 策略损失（[ppo.py:233-237](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L233-L237)）+ `ent_coef` × 熵损失 + `vf_coef` × 值损失；ratio 由"训练前向重算的 log_prob − buffer 里的 old_log_prob"得到，min + clamp 的组合把每个 token 的概率更新约束在 \([1-\epsilon, 1+\epsilon]\) 的信任域内。
- **KL 惩罚不在损失里**：它在 rollout 期已折成 KL 奖励混进 `total_reward`（[alg_wrappers.py:238-248](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L238-L248)）；`train()` 全程不碰 ref 模型。
- **早停行为**：`alg.args.target_kl` 非空且 minibatch 的 approx_kl（k3 估计器，逐点非负）超过 `1.5 × target_kl` 时，当前 minibatch 不更新、本轮剩余 epoch 全跳过、只影响本轮迭代；默认配置未开早停，YAML 里的 `kl_div.target_kl: 2` 是 KLController 的目标，别混。
- **日志双通道**：rollout 侧 `rollout_info.jsonl`（每迭代一行，采样指标）与训练侧 `training_info.jsonl`（每 `train()` 一行，五项 `ppo/*`，由 [ppo.py:319-327](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L319-L327) 落盘）；统计口径有讲究——`approx_kl` 只算最后一个 epoch，`train/loss` 只算最后一个 minibatch。
- **相对 SB3 原版**：核心数学零改动，改的四处"胶水"（tracker 落盘、冻结 train mode、`EvaluateActionsOutput` 接口、调试痕迹）全部为 LM 策略服务；"算法只写 `train()`、其余交给包装器"是 RL4LMs 的扩展哲学。
- **两个易踩的坑**：进度型 lr/clip_range 调度在"每迭代一次 `learn()`"的调用方式下恒取终点值，请配常数；`batch_size` 要整除 `n_envs × n_steps`，否则尾批会带来抖动。

## 7. 下一步学习建议

- **u5-l4（A2C 与 TRPO）**：A2C 就是"去掉 clip、单 epoch"的 PPO，读 `a2c.py` 时你会立刻认出本讲的损失骨架；TRPO 则把"信任域"从 clip 升级成显式 KL 约束 + 共轭梯度——本讲的 approx_kl 早停正是它的精神前身。
- **u5-l5（NLPO）**：看动作掩码如何流经 buffer（`MaskableDictRolloutBuffer`）直达 `evaluate_actions`，你会再次体会到 `EvaluateActionsOutput` 契约与 raw/processed 双通道（u4-l4）在这里的用途。
- **回看 u4-l2**：`evaluate_actions` 为什么"整段重算、不用 KV 缓存"、dropout 为什么必须关——本讲 4.1.4 的断言实践给了它们一个可运行的证据。
- **预告 u6-l1**：本讲只看了 `train()` 的内部；下一单元把镜头拉远，看 `build_*` 工厂如何从 YAML 六大配置块装配出完整训练器。
