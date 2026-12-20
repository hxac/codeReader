# 让 LM 别跑偏：KL 奖励与自适应控制器

## 1. 本讲目标

上一讲（u5-l1）我们沿着 `collect_rollouts → generate_batch → _add_to_buffer` 走完了 rollout 主链路，并在结尾留了一个悬念：每轮 rollout 结束后会"步进 KLController"。本讲就补上这条 KL 线索的全部细节。学完本讲，你应该能够：

1. 写出总奖励公式 \( r_t = r^{task}_t - \beta_t \cdot (\log \pi_\theta(a_t\mid s_t) - \log \pi_{ref}(a_t\mid s_t)) \)，并在源码中精确指出实现它的三行核心代码。
2. 复述自适应控制器的更新规则：相对偏差、clip ±0.2、步长 0.1、每轮最多 ±2% 的乘性调节。
3. 分清系统里的三个"KL"和两个同名的 `target_kl`，不再混淆配置字段。
4. 说清 `kl_coeff` 如何随 checkpoint 保存与恢复，断点续训时为什么不会退回 YAML 里的初始值。

## 2. 前置知识

### 2.1 为什么强化学习微调 LM 需要一根"缰绳"

u1-l1 讲过 RL 与监督微调的根本区别：RL 只对**整段输出**打一个总分。这带来一个隐患——奖励函数（比如 ROUGE、METEOR）只是"好文本"的代理指标，策略完全可能找到**分数很高但语言已经崩坏**的输出：无限复读、堆砌关键词、复读 prompt。这类现象通常称为 reward hacking（奖励作弊）。

通用解法是给策略拴一根缰绳：**在奖励里减去一项"偏离初始模型的惩罚"**。初始预训练模型被冻结为参考模型 \(\pi_{ref}\)，策略 \(\pi_\theta\) 离它越远，惩罚越重。这样模型必须"用挣到的任务奖励去支付偏离的代价"，只有真正变好才划算。RLHF 的早期工作（如 Ziegler 等人 2019 年的 *Fine-Tuning Language Models from Human Preferences*）提出把 KL 惩罚逐 token 加进奖励、并用自适应控制器调节其强度，RL4LMs 的这一实现与之一脉相承。

### 2.2 KL 散度的三分钟直觉

KL 散度度量两个分布的差异，定义：

\[ KL(P \,\|\, Q) = \sum_x P(x)\log\frac{P(x)}{Q(x)} = \mathbb{E}_{x \sim P}\big[\log P(x) - \log Q(x)\big] \]

注意第二个等式：**期望的采样来自 P**。训练时动作 \(a_t\) 恰好从当前策略 \(\pi_\theta\) 采样，所以

\[ \log \pi_\theta(a_t\mid s_t) - \log \pi_{ref}(a_t\mid s_t) \]

就是 \( KL(\pi_\theta \,\|\, \pi_{ref}) \) 在状态 \(s_t\) 处的**单样本无偏估计**——不需要遍历整个词表，拿实际采到的那一个 token 的对数概率差即可。方向也有讲究：\( KL(\pi\,\|\,\pi_{ref}) \) 主要惩罚"\(\pi\) 在 \(\pi_{ref}\) 不看好的地方下重注"，即策略跑进参考模型的低概率区域。这正是我们想阻止的"语言崩坏"方向。

### 2.3 承接前面几讲

- **u4-l1 / u4-l2**：策略内部有同源三网络（policy / value+value head / 冻结 ref）；rollout 期靠 `past_model_kwargs` 做三路增量前向；log_prob 有 raw / processed 双通道，**raw 与 ref 相减算 KL，processed 进 buffer 作 PPO ratio 的旧 log-prob**。
- **u4-l4**：HF generate 的改造让 rollout 期可以逐步拿到 logits，才使得"逐 token 算 KL"成为可能。
- **u5-l1**：rollout 是"先整批 generate、再逐步回放"的双拍流水线；转移先暂存 `TransitionInfo`，再摊平进一维 buffer；顺序是"批式奖励回填 → 统计 → 进 buffer → GAE"。

本讲要回答的三个问题：KL 奖励**在哪算、怎么算**（4.1）；系数 \(\beta\) **怎么自适应**（4.2）；它**怎么配置、怎么存档**（4.3）。

## 3. 本讲源码地图

| 文件 | 作用 | 本讲关注点 |
| --- | --- | --- |
| [rl4lms/envs/text_generation/kl_controllers.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/kl_controllers.py) | KLController 的全部实现（仅 55 行） | step 的更新规则、状态存取、`__main__` 演示 |
| [rl4lms/envs/text_generation/alg_wrappers.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py) | rollout 主链路（u5-l1 已精读） | KL 奖励的三行核心代码、控制器的构造与调用点 |
| [rl4lms/envs/text_generation/warm_start.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py) | 三层 warm start mixin | `OnPolicyWarmStartMixin`：KL 系数如何进 checkpoint、如何恢复 |
| [rl4lms/envs/text_generation/training_utils.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py) | Trainer 与 build_* 工厂 | `build_alg`：YAML 的 `kl_div` 块如何流入控制器 |
| [scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml) | 合成任务 PPO 配置 | `alg.kl_div` 的 coeff / target_kl 实际取值 |
| [rl4lms/algorithms/ppo/ppo.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py) | PPO 训练循环 | 另一个同名 `target_kl`：训练早停，勿与控制器混淆 |

## 4. 核心概念与源码讲解

### 4.1 KL 奖励计算：rollout 中的逐 token 惩罚

#### 4.1.1 概念说明

在 RL4LMs 中，真正进 buffer、参与优势计算的"总奖励"是两部分之和：

\[ r_t \;=\; \underbrace{r^{task}_t}_{\text{任务奖励（通常稀疏）}} \;-\; \underbrace{\beta_t \cdot \big(\log \pi_\theta(a_t\mid s_t) - \log \pi_{ref}(a_t\mid s_t)\big)}_{\text{KL 奖励（恒密集）}} \]

其中 \(\beta_t\) 就是 `KLController.kl_coeff` 在第 t 步时的当前值。理解这个公式要抓住三点：

1. **任务奖励与 KL 奖励的时间粒度不同**。u3-l1 讲过，内置奖励几乎全是稀疏的——episode 不结束时返回 0。而 KL 奖励**每个生成 token 都有一份**：只要策略与参考模型有偏离，每一步都会被记账。于是总奖励在 episode 中段也通常非零，这给 value 网络的学习提供了密集信号。
2. **KL 奖励是"环境奖励"，不是 loss 里的可微项**。它在 rollout 期于 `torch.no_grad()` 之下计算，然后走"buffer → GAE → 优势"的普通 RL 通道影响策略。它不直接出现在任何梯度公式里——梯度层面策略只会"间接"感受到它（通过 advantage）。这与很多 RLHF 实现把 KL 写进损失函数的做法不同，是 RL4LMs 的一个显著设计选择。
3. **符号约定**：\(\log\pi - \log\pi_{ref}\) 大于 0 意味着策略比参考模型更"偏爱"这个 token，此时奖励为负（惩罚）；反之奖励为正。单步可正可负，但按 \(\pi\) 加权的期望是 \(-\beta\cdot KL(\pi\|\pi_{ref}) \le 0\)（见 4.1.5 练习 1）。

#### 4.1.2 核心流程

KL 奖励诞生在 u5-l1 所讲"双拍流水线"的**第二拍**（逐步回放）里，每个生成步执行一遍：

1. 三路前向拿到三个量：`forward_policy` 给出 `raw_log_probs`（策略在完整词表分布上、对实际动作的对数概率）；`forward_value` 给出 values；`get_log_probs_ref_model` 给出冻结参考模型的 `ref_log_probs`。
2. 相减得逐 token 的 KL 估计：`kl_div = raw_log_probs - ref_log_probs`。
3. 乘以负的当前系数得 KL 奖励：`kl_rewards = -1 * kl_coeff * kl_div`。
4. 环境执行 `env.step` 得到任务奖励 `rewards`（稀疏时多为 0）。
5. 相加得总奖励：`total_rewards = rewards + kl_rewards`。
6. 三个量（task / kl / total）连同 `kl_div` 一起写进 `TransitionInfo`。
7. flush 阶段：若奖励函数是批式的，先回填任务奖励并**重算 total = task + kl**（kl 部分不变）；随后统计 `ep_rew`、`ep_kl_rew`，把 `total_reward` 写进 buffer；buffer 翻满时 GAE 在总奖励上展开。

注意第 7 步隐含一个恒等关系：进 GAE 的是总奖励，但日志里 `ep_rew` 只计任务奖励——所以 u1-l3 说"ep_rew 上升即模型在进步"时，看的恰好是**扣掉 KL 代价之前**的原始任务得分。

#### 4.1.3 源码精读

先看核心三行。这段代码在逐步回放循环内、`torch.no_grad()` 之下执行：

[rl4lms/envs/text_generation/alg_wrappers.py:L222-L239](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L222-L239)
——先调用 `self.policy.get_log_probs_ref_model(obs_tensor, actions_tensor, ref_past_state)` 拿到参考模型的对数概率 `ref_log_probs`，随后两行完成本讲的核心计算：`kl_div = raw_log_probs - ref_log_probs`（逐 token 的单样本 KL 估计），`kl_rewards = -1 * self._kl_controller.kl_coeff * kl_div`（乘以负的当前系数得到惩罚项）。`raw_log_probs` 来自同一循环里更早的 `self.policy.forward_policy(...)` 调用。

[rl4lms/envs/text_generation/alg_wrappers.py:L243-L248](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L243-L248)
——`self.env.step(actions)` 返回任务奖励 `rewards`（稀疏奖励在非终止步为 0），紧接着 `total_rewards = rewards + kl_rewards.cpu().numpy()` 把两路奖励合成一个总奖励。这两行就是 4.1.1 公式的落地。

接着看这三个量如何被记录与消费：

[rl4lms/envs/text_generation/alg_wrappers.py:L257-L273](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L257-L273)
——构造 `TransitionInfo` 时，`kl_div`（第 262 行）与 `kl_reward`（第 268 行）与 `task_reward`、`total_reward` 并列各存一份。转移对象因此同时携带"任务得分"与"偏离代价"两条账目，供后续统计与回填使用。

[rl4lms/envs/text_generation/alg_wrappers.py:L83-L87](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L83-L87)
——批式奖励回填时（`compute_batched_rewards`），任务奖励被一次性覆盖，但 total 的重算方式是 `reward + transition.kl_reward`：KL 奖励在 rollout 时已经逐 token 算好，回填阶段只是重新拼装，不重算 KL。这印证了 u3-l2 说的"回填严格先于进 buffer 与统计"。

[rl4lms/envs/text_generation/alg_wrappers.py:L303-L310](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L303-L310)
——flush 阶段逐转移累计 `total_reward`（只含任务奖励，第 303 行）与 `total_kl_reward`（第 304 行），并把每个 `transition.kl_div` 追加进 `rollout_info["rollout_info/kl_div_mean"]` 列表（第 305 行）。注意：这个键名里带 "mean"，但此刻存的是**逐转移的单个值**，"mean" 指的是稍后聚合时的语义。

[rl4lms/envs/text_generation/alg_wrappers.py:L312-L321](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L312-L321)
——`rollout_buffer.add(...)` 写入的奖励是 `transition.total_reward`（第 316 行）：**进 buffer 的是总奖励**，GAE 与优势都建立在"任务奖励 + KL 惩罚"之上。

[rl4lms/envs/text_generation/alg_wrappers.py:L347-L349](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L347-L349)
——每个 episode 结束后，`ep_rew`（任务奖励回合和）与 `ep_kl_rew`（KL 奖励回合和）分别落盘进 `rollout_info.jsonl`。于是你可以同时观察"挣了多少分"与"偏离付出了多少代价"，两条曲线通常此消彼长：任务奖励上升的早期，KL 代价往往也在上升，直到控制器把偏离压回目标附近。

#### 4.1.4 代码实践：手工复现 KL 奖励公式

**实践目标**：不依赖任何模型，用两个假想的 log-prob 向量复现 `alg_wrappers.py` 第 238、239、248 行的算术，确认你对公式与符号的理解。

**操作步骤**：新建一个脚本（放在仓库外的任意目录均可，例如 `/tmp/kl_reward_demo.py`），内容如下（示例代码，非项目原有代码）：

```python
# 示例代码：手工复现 KL 奖励计算
import torch

kl_coeff = 0.02                                  # 对应 gpt2_ppo.yml 的 kl_div.coeff
raw_log_probs = torch.tensor([-1.0, -2.0])       # 两个 env 中策略对所选 token 的 log π
ref_log_probs = torch.tensor([-1.2, -1.1])       # 参考模型对同一 token 的 log π_ref
task_rewards = torch.tensor([0.0, 0.0])          # 稀疏奖励：非终止步恒为 0

kl_div = raw_log_probs - ref_log_probs          # 对应 alg_wrappers.py:238
kl_rewards = -1 * kl_coeff * kl_div             # 对应 alg_wrappers.py:239
total_rewards = task_rewards + kl_rewards       # 对应 alg_wrappers.py:248

print("kl_div    =", kl_div)
print("kl_reward =", kl_rewards)
print("total     =", total_rewards)
```

**需要观察的现象**：env 1 的策略概率高于参考模型（\(-1.0 > -1.2\)），kl_div 为正、KL 奖励为负——被惩罚；env 2 相反（\(-2.0 < -1.1\)），KL 奖励竟然为正。

**预期结果**（浮点可能有极小尾差）：

```text
kl_div    = tensor([ 0.2000, -0.9000])
kl_reward = tensor([-0.0040,  0.0180])
total     = tensor([-0.0040,  0.0180])
```

**思考**：单步 KL 奖励为正是否与"惩罚偏离"矛盾？不矛盾——期望意义下它等于 \(-\beta\cdot KL \le 0\)（见练习 1）。

#### 4.1.5 小练习与答案

**练习 1**：单步 KL 奖励可以为正吗？它的期望符号由什么决定？

> **答案**：可以。当策略在所选动作上的概率**低于**参考模型时（\(\log\pi < \log\pi_{ref}\)），kl_div < 0，KL 奖励为正。但动作是按 \(\pi\) 采样的，取期望得 \(\mathbb{E}_\pi[\log\pi - \log\pi_{ref}] = KL(\pi\|\pi_{ref}) \ge 0\)，故期望 KL 奖励 \(= -\beta\cdot KL \le 0\)：单个样本可正可负，长期统计必然是净惩罚。

**练习 2**：KL 奖励为什么用 `raw_log_probs` 而不是 `processed_log_probs`？

> **答案**：未加动作掩码时两者数值相同（u4-l1 的结论），PPO/A2C/TRPO 下无差别。但 NLPO 会用掩码裁剪动作空间，`processed` 反映的是被裁剪后的子空间分布；而 KL 正则的语义是"策略与参考模型在**完整分布**上的距离"，不应被算法层的动作掩码整形，所以代码一律用 raw 通道与 ref 相减。这也正是 raw/processed 双通道设计存在的理由之一。

**练习 3**：KL 奖励会体现在 `rollout_info.jsonl` 的 `ep_rew` 里吗？

> **答案**：不会。`ep_rew` 只累计 `task_reward`（第 303 行），KL 部分单独累计进 `ep_kl_rew`（第 304、349 行）；但进 buffer 参与 GAE 与优势计算的是 `total_reward`（第 316 行）。所以判断"任务能力是否进步"看 `ep_rew`，判断"模型是否在跑偏"看 `ep_kl_rew`，两者互不污染。

### 4.2 自适应系数规则：KLController 的更新逻辑

#### 4.2.1 概念说明

公式里的 \(\beta\)（`kl_coeff`）选多大合适？固定值有个两难：

- \(\beta\) 太大：奖励被 KL 惩罚淹没，模型学不到任务，训练退化成"什么都不改"；
- \(\beta\) 太小：缰绳形同虚设，模型照样 reward hacking。

合适的 \(\beta\) 还随训练阶段漂移——偏离小时可以松一点，偏离大时必须勒紧。于是 RL4LMs 实现了一个只有二十多行的**负反馈控制器** `KLController`：给定期望的 KL 水平 `target_kl`，每轮 rollout 结束后根据**实测 KL 与目标的相对偏差**微调 \(\beta\)，把实测 KL 稳定在目标附近。控制论里这是标准的比例控制器思想；RLHF 文献中"adaptive KL coefficient"即指此物。

#### 4.2.2 核心流程

控制器每轮只被调用一次（4.2.3 详述调用点），更新规则分三步：

1. **算相对偏差**：\( d_t = \dfrac{\widehat{KL}_t - \kappa}{\kappa} \)，其中 \(\widehat{KL}_t\) 是本轮实测 KL（所有转移的逐 token 值取平均），\(\kappa\) 是 `target_kl`。
2. **裁剪**：\( e_t = \mathrm{clip}(d_t,\,-0.2,\,+0.2) \)。无论实测 KL 超出目标多少，单次更新只保留 ±20% 以内的相对偏差。
3. **乘性更新**：\( \beta \leftarrow \beta \cdot (1 + 0.1\, e_t) \)。

两个数字组合的几何含义：单轮调整幅度被限制在 **±2%**（\(0.1 \times 0.2 = 0.02\)），且是乘性的——系数永远保持正数，变化速度与当前值成正比。反馈环是负反馈：

```text
实测 KL 高于目标 ──> β 上调 ──> 惩罚变重 ──> 策略被拉回参考模型
                                                      │
实测 KL 低于目标 <── β 下调 <── 偏离被抑制后惩罚变轻 <──┘
```

两个边界行为值得记住：`target_kl` 为 `None` 时 `step` 什么都不做（固定系数模式）；实测 KL 超出目标 2 倍还是 20 倍，更新结果**完全一样**（都被 clip 到 +0.2）。

#### 4.2.3 源码精读

[rl4lms/envs/text_generation/kl_controllers.py:L5-L8](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/kl_controllers.py#L5-L8)
——`KLController` 的构造函数只存两个值：初始系数 `kl_coeff` 与可选的 `target_kl`。没有优化器、没有梯度——它是纯 Python 数值逻辑，不参与反向传播。

[rl4lms/envs/text_generation/kl_controllers.py:L10-L17](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/kl_controllers.py#L10-L17)
——`step(kl_div)` 的全部逻辑：先判 `target_kl` 是否为 None（第 14 行，None 则直接返回，固定系数模式）；第 15 行计算相对偏差 `diff_to_target`；第 16 行 `torch.clip(..., -0.2, 0.2).item()` 把偏差裁到 ±0.2 并转成 Python 标量；第 17 行乘性更新 `self._kl_coeff = self._kl_coeff * (1 + 0.1 * e_t)`。4.2.2 的三条公式分别对应这三行。

[rl4lms/envs/text_generation/alg_wrappers.py:L109-L110](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L109-L110)
——控制器的构造点：包装类 `OnPolicyAlgText.__init__` 里 `self._kl_controller = KLController(kl_coeff, target_kl)`。两个参数从 `wrap_onpolicy_alg(alg_class, alg_kwargs, kl_coeff, tracker, target_kl, ...)` 一路传进来（[L90-L97](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L90-L97)），源头是 YAML 的 `alg.kl_div` 块（4.3 详述）。注意它挂在**算法对象**上，而不是策略或环境上——四个算法共用同一控制器实现。

[rl4lms/envs/text_generation/alg_wrappers.py:L389-L395](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L389-L395)
——每轮 rollout 聚合阶段：对 `rollout_info` 里每个键取 `np.mean` 与 `np.std`（第 391-392 行），其中 `rollout_info/kl_div_mean` 从"逐转移值列表"变成"本轮平均实测 KL"；随后把**当前**的 `self._kl_controller.kl_coeff` 记进 `aggregated_rollout_info["rollout_info/kl_coeff"]`（第 393-395 行）准备落盘。

[rl4lms/envs/text_generation/alg_wrappers.py:L400-L403](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L400-L403)
——控制器的调用点：`self._kl_controller.step(torch.tensor(aggregated_rollout_info["rollout_info/kl_div_mean"]))`。它位于 `collect_rollouts` 的末尾、日志落盘之后，即**每轮 rollout（buffer 从空到满）只步进一次**，且用于步进的是本轮全体的平均实测 KL。

一个读日志时很关键的细节：第 393-395 行记录 `kl_coeff` 发生在第 400-403 行步进**之前**，所以 `rollout_info.jsonl` 里的 `rollout_info/kl_coeff` 是**本轮 rollout 实际使用的系数**；步进后的新系数要到下一轮日志才会出现。如果你在日志里看到某轮 `kl_div_mean` 超标、同一行的 `kl_coeff` 还没变，不要误以为控制器失灵——变的是下一轮。

#### 4.2.4 代码实践：运行 `__main__` 演示

**实践目标**：亲手运行控制器自带的演示代码，验证你对更新规则的心算与实际输出一致。

**操作步骤**：`kl_controllers.py` 只 import 了 `typing` 和 `torch`，不依赖 rl4lms 的其他模块，可以在仓库根目录直接运行：

```bash
python rl4lms/envs/text_generation/kl_controllers.py
```

对应源码：

[rl4lms/envs/text_generation/kl_controllers.py:L35-L55](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/kl_controllers.py#L35-L55)
——`__main__` 演示：以 `kl_coeff=0.1, target_kl=0.1` 构造控制器，依次喂入三个 KL 值（-0.2、0.3、0.4），每步打印系数；随后 `get_state_dict()` 存状态、手工清空两个字段、再 `load_from_state_dict` 恢复并用断言验证。

**需要观察的现象**：每次 step 后系数只变化 2%左右，方向由实测值与 0.1 的相对位置决定；保存/恢复后断言通过（无输出即成功）。

**预期结果**（按 4.2.2 公式手算；float32 运算会带尾差，精确小数位以实际运行为准，待本地验证）：

```text
0.098        # (−0.2−0.1)/0.1=−3 → clip −0.2 → 0.1×0.98
0.09996      # (0.3−0.1)/0.1=+2  → clip +0.2 → 0.098×1.02
0.1019592    # (0.4−0.1)/0.1=+3  → clip +0.2 → 0.09996×1.02
{'target_kl': 0.1, 'current_kl_coeff': 0.1019592...}
```

注意第一个输入 -0.2 是**负的 KL**——真实训练中 KL 不会为负（期望意义非负），演示只是拿任意数演示数值规则。若你手算的结果与实际输出在小数第三位以后不同，多半是 float32 精度所致。

#### 4.2.5 小练习与答案

**练习 1**：clip ±0.2 与步长 0.1 组合下，\(\beta\) 一轮最多变化多少？为什么设计成乘性而不是加性？

> **答案**：\(e_t \in [-0.2, 0.2]\)，因子 \(1+0.1 e_t \in [0.98, 1.02]\)，即每轮最多 ±2%。乘性更新保证系数恒为正、且变化量与当前值成比例（小系数小步、大系数大步）；加性更新可能一步把小系数推成负数或对大系数调整不足。源码没有注释解释动机，这是从控制论角度的合理解读。

**练习 2**：实测 KL 分别是目标的 2 倍和 20 倍，下一轮 \(\beta\) 的更新有何不同？

> **答案**：完全相同——相对偏差分别被 clip 到 +0.2（2−1=100%>20%；20−1=1900%>20%），因子同为 1.02。clip 的作用是"只保留偏离方向与有限幅度"，无论偏离多离谱，单轮都只勒紧 2%，靠多轮累积应对大偏离，避免一次过冲把奖励全部淹没。

**练习 3**：`target_kl` 设为 None 时控制器行为如何？什么场景下该这么配？

> **答案**：`step` 在第 14 行的 `if self._target_kl is not None` 处直接跳过，\(\beta\) 恒等于 YAML 的 `coeff`——固定系数模式。适合任务奖励与 KL 尺度已经调平、或想严格复现某篇论文固定系数设置的场景；代价是失去自动纠偏能力。

### 4.3 配置字段与状态保存：从 YAML 到 checkpoint 再回来

#### 4.3.1 概念说明

先解决一个最容易踩的混淆：系统里存在**两个同名的 `target_kl`**，语义完全不同；顺带还有**三个不同的"KL"**。用一张表彻底分清：

| 名称 | 比较对象 | 代码位置 | 用途 | 作用频率 |
| --- | --- | --- | --- | --- |
| **KL 奖励**（rollout 实测 KL） | 当前策略 vs 冻结参考模型 | [alg_wrappers.py:L238](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L238) | 逐 token 奖励惩罚，进 buffer 参与 GAE | 每个生成 token |
| **控制器输入 KL** | 上一行的 rollout 均值 | [alg_wrappers.py:L401-L403](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L401-L403) | 自适应调节 \(\beta\) | 每轮 rollout 一次 |
| **PPO approx_kl**（早停） | 更新前 vs 更新后的策略（同一次梯度更新前后） | [ppo.py:L269-L284](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L269-L284) | 单次更新步子太大时提前 break | 每个 minibatch |

两个 `target_kl`：

- `alg.kl_div.target_kl`（YAML）→ **KLController 的锚点**，管奖励里的系数 \(\beta\)；
- `alg.args.target_kl`（YAML 可选，混在 PPO 超参里）→ **PPO 训练早停阈值**：当 `approx_kl > 1.5 × target_kl` 时终止本轮 epoch（[ppo.py:L279-L284](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L279-L284)）。合成任务配置 [gpt2_ppo.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml) 的 `alg.args` 里没有配它，所以早停是关闭的（`self.target_kl` 为 None）。

其次是"coeff 是初始值而非常数"这个认知：只要配了 `target_kl`，YAML 里的 `coeff` 只是第 0 轮的起点，之后每轮都可能漂移 ±2%。这直接引出本模块第二个主题——**漂移后的系数必须随 checkpoint 保存**，否则断点续训会退回初始值，等于悄悄放松了缰绳。

`kl_div` 块实际有三个键：`coeff`（必填）、`target_kl`（可选）、`norm_reward`（可选）。三者都在 `build_alg` 里被读取（见下）。`norm_reward` 的作用不是管 KL，而是在 buffer 翻满时对**全部奖励**做整体标准化（[alg_wrappers.py:L327-L332](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L327-L332)），注意它虽然语义独立，却是从 `kl_div` 块里读出来的；所有已发布的任务配置都没有用过它。

#### 4.3.2 核心流程

**装配链**（训练启动时）：

```text
YAML alg.kl_div.{coeff, target_kl, norm_reward}
  → build_alg()（training_utils.py:117-121）
      wrapper = WrapperRegistry.get(alg.id)
      wrapper(alg_cls, alg_kwargs, coeff, tracker, target_kl, norm_reward)
  → wrap_onpolicy_alg(...) → OnPolicyAlgText.__init__
  → KLController(coeff, target_kl)          # alg_wrappers.py:109
```

**保存链**（每 save_every 轮）：

```text
TrainerWarmStartMixin.save_trainer_state()          # warm_start.py:143-157
  → self._alg.get_state_dict()                      # MRO 解析到 OnPolicyWarmStartMixin
      → {"kl_controller_state": controller.get_state_dict()}
          → {"target_kl": κ, "current_kl_coeff": β}  # kl_controllers.py:23-28
  → full_state = {alg_state, policy_state, trainer_state}
  → torch.save 到 checkpoint_base_path/checkpoint_N
```

**恢复链**（断点续训时）：

```text
TrainerWarmStartMixin.load_trainer_state()           # warm_start.py:113-141
  → state_dict["alg_state"]
  → build_alg(..., alg_state) 里 alg.load_from_dict(alg_state)   # training_utils.py:122
  → OnPolicyWarmStartMixin.load_from_dict            # warm_start.py:72-75
  → controller.load_from_state_dict                   # kl_controllers.py:30-32
      β ← "current_kl_coeff"，κ ← "target_kl"
```

一个此前未展开的 MRO 细节：包装类声明为 `class OnPolicyAlgText(alg_class, OnPolicyWarmStartMixin)`（[alg_wrappers.py:L98](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L98)）。四个算法类（ppo/a2c/trpo/nlpo）都没有定义 `get_state_dict` / `load_from_dict`，所以这两个方法沿 MRO 解析到 `OnPolicyWarmStartMixin`——**在线策略算法的"算法状态"就只有 KL 控制器状态这一项**（warm_start.py 第 66 行的注释明说了这一点）。

#### 4.3.3 源码精读

先看三份真实配置里 `kl_div` 的取值差异：

[scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml:L34-L36](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L34-L36)
——合成任务用 `coeff: 0.02, target_kl: 2`：目标是逐 token 平均对数概率差不超过 2，非常宽松（合成任务不太怕跑偏，缰绳放松）。

[scripts/training/task_configs/summarization/t5_ppo.yml:L36-L38](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_ppo.yml#L36-L38)
——摘要任务用 `coeff: 0.001, target_kl: 0.2`：真实文本任务对语言质量敏感得多，目标收紧到 0.2，但初始系数更小，避免一开始就压死学习信号。

[scripts/training/task_configs/dialog/gpt2_ppo.yml:L35-L37](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/dialog/gpt2_ppo.yml#L35-L37)
——对话任务用 `coeff: 0.2, target_kl: 0.5`，介于两者之间。三份配置印证了 4.2.1 的判断：没有万能常数，初始系数与目标的组合要按任务的"跑偏代价"来调。

再看装配点：

[rl4lms/envs/text_generation/training_utils.py:L117-L122](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L117-L122)
——`build_alg` 的结尾：从 `WrapperRegistry` 按 alg id 取出包装工厂（就是 `wrap_onpolicy_alg`），随后一行调用把三个 KL 相关配置全部传入——`alg_config["kl_div"]["coeff"]` 是硬索引（**块缺失或没写 coeff 会直接 KeyError**），`target_kl` 与 `norm_reward` 用 `.get` 提供 None/False 默认值。最后 `alg.load_from_dict(alg_state)`：断点续训时 KL 状态在这里被灌回。

然后是状态的两端：

[rl4lms/envs/text_generation/warm_start.py:L64-L75](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py#L64-L75)
——`OnPolicyWarmStartMixin` 的全部逻辑：`get_state_dict` 返回 `{"kl_controller_state": self._kl_controller.get_state_dict()}`（第 66 行注释直言"对在线策略算法，KL 控制器状态就足够了"）；`load_from_dict` 反向恢复。注意它不保存 rollout buffer、不保存优化器——那些要么可重建、要么在 policy_state 里。

[rl4lms/envs/text_generation/kl_controllers.py:L23-L32](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/kl_controllers.py#L23-L32)
——控制器自己的状态存取：`get_state_dict` 导出 `{"target_kl", "current_kl_coeff"}` 两个标量；`load_from_state_dict` 原样读回。状态轻到只有两个数，却决定了续训后缰绳的松紧。

[rl4lms/envs/text_generation/warm_start.py:L113-L141](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py#L113-L141)
——`load_trainer_state`：在 checkpoint 目录找最近存档、`torch.load` 读出三个子状态（policy/alg/trainer），日志打印 "Model checkpoint found - Warm starting"（第 120 行）。第 133-141 行的 `except Exception` 值得注意：**读档失败（包括 checkpoint 损坏）不会崩溃，而是跳过 warm start、从第 0 轮重来**。

[rl4lms/envs/text_generation/warm_start.py:L143-L157](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py#L143-L157)
——`save_trainer_state`：把 `self._alg.get_state_dict()`（即 KL 控制器状态）、policy 状态、trainer 状态打包成 `full_state`，以递增编号 `checkpoint_N` 写入 checkpoint 目录。

最后补齐 PPO 早停那一半，防止你在配置时张冠李戴：

[rl4lms/algorithms/ppo/ppo.py:L269-L284](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L269-L284)
——训练循环内的 approx_kl：用 `log_ratio = log_prob - old_log_prob`（同一批数据在**更新前后**策略下的对数概率差）构造 k3 估计 \(\mathbb{E}[(e^{r}-1)-r]\)，若超过 `1.5 × self.target_kl` 则 break 本轮 epoch。它的 `target_kl` 来自 PPO 构造参数（[ppo.py:L95](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L95)、[L162](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L162)），经 YAML 的 `alg.args` 传入——与 `kl_div.target_kl` 毫无关系。u5-l3 将精读这整段。

#### 4.3.4 代码实践：追踪"β 从 YAML 到 checkpoint 再回来"的键名链

**实践目标**：不看讲义，仅凭源码追踪 `kl_coeff` 的完整生命周期，确认你能独立定位每一跳。

**操作步骤**：

1. 打开 [training_utils.py:L117-L122](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L117-L122)，抄下 YAML 键名到函数实参的映射。
2. 沿调用链打开 [alg_wrappers.py:L109](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L109) 与 [kl_controllers.py:L23-L32](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/kl_controllers.py#L23-L32)，填出保存链与恢复链中每一步的 dict 键名。
3. 整理成一张"键名接力表"，格式参考：`kl_div.coeff` → `wrap_onpolicy_alg(kl_coeff=...)` → `KLController._kl_coeff` → `current_kl_coeff` → `alg_state["kl_controller_state"]["current_kl_coeff"]` → ...（由你补全到恢复端终点）。

**需要观察的现象**：保存端与恢复端的键名**不是镜像对称**的——字段在控制器内部叫 `_kl_coeff`，序列化时改名为 `current_kl_coeff`。这正是读档代码必须与存档代码逐字对齐的隐式契约。

**预期结果**：一条从 `gpt2_ppo.yml` 的 `kl_div.coeff` 出发、经过 6 次改名/搬运、最终回到 `_kl_coeff` 的完整链条。

**可选延伸（需跑训练，待本地验证）**：把合成任务配置的 `save_every` 调小（如 2）跑约 10 轮后 Ctrl-C 中断，再用相同 `base_path` 重启，日志应出现 "Model checkpoint found - Warm starting" 且 `current_iter` 接续。**注意一个已知的本地复现陷阱**：[warm_start.py:L118-L119](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py#L118-L119) 的 `torch.load(..., map_location=torch.device("cuda"))` 在纯 CPU 环境会抛异常，而它会被第 133 行的 `except` 捕获、**静默跳过 warm start**（日志显示 "Exception while doing warm start"）——在无 GPU 机器上做这个实验前，先确认这一行为是否发生在你的环境里。

#### 4.3.5 小练习与答案

**练习 1**：有人把 `target_kl: 0.2` 误写进 `alg.args`（而不是 `kl_div` 块），会发生什么？

> **答案**：它随 `alg_kwargs` 进入 PPO 构造函数，成为**早停阈值**（ppo.py:L95、L162、L279）；与此同时 `kl_div.target_kl` 缺省为 None，KLController 进入固定系数模式。两个同名参数作用完全不同：写错位置不会报错，但语义从"缰绳松紧的锚点"变成了"单轮训练步长上限"，非常隐蔽。

**练习 2**：YAML 里删掉整个 `kl_div` 块行不行？删掉 `target_kl` 呢？

> **答案**：删 `kl_div` 块不行——`build_alg` 用硬索引 `alg_config["kl_div"]["coeff"]`（training_utils.py:119），缺失直接 KeyError；`coeff` 是唯一必填键。只删 `target_kl` 可以：`.get("target_kl", None)` 提供默认值 None，控制器退化为固定系数模式。

**练习 3**：以 `coeff: 0.02, target_kl: 2` 跑了 60 轮后中断重启，续训时 β 是 0.02 吗？

> **答案**：不是。恢复链 `load_trainer_state → state_dict["alg_state"] → alg.load_from_dict(alg_state)（training_utils.py:122）→ OnPolicyWarmStartMixin.load_from_dict（warm_start.py:72-75）→ load_from_state_dict（kl_controllers.py:30-32）` 把最近 checkpoint 里的 `current_kl_coeff`——被控制器演化了 60 轮的值——灌回控制器。只有从未保存过 checkpoint（或读档失败被 except 吞掉）时才会退回 YAML 的 0.02。

## 5. 综合实践

本讲的贯穿任务是**开环模拟控制器**，把 4.2 的更新规则变成看得见的数字轨迹。这正是讲义规格中要求的实践：直接运行 `__main__` 演示（4.2.4 已完成），再构造一段 `kl_div` 序列模拟 `controller.step` 的收敛过程，画出 `kl_coeff` 的变化轨迹。

**实践目标**：用一个"实测 KL 从 0.5 线性递减到 0.05"的固定序列喂给控制器，观察 β 的轨迹，并解释为什么轨迹长那样。

**操作步骤**：

1. 确认 rl4lms 已按 u1-l1 的方式 `pip install -e .` 安装；在仓库根目录新建脚本 `kl_sim.py`（建议放仓库外，避免污染工作区）：

```python
# 示例代码：开环模拟 KLController 的系数轨迹
import torch
from rl4lms.envs.text_generation.kl_controllers import KLController

controller = KLController(kl_coeff=0.1, target_kl=0.1)
coeffs = []
N = 40
for i in range(N):
    kl_div = 0.5 - i * (0.5 - 0.05) / (N - 1)   # 0.5 线性递减到 0.05
    controller.step(torch.tensor(kl_div))
    coeffs.append(controller.kl_coeff)
    print(f"step {i:2d}  kl_div={kl_div:.4f}  kl_coeff={controller.kl_coeff:.6f}")

# 可选：用 matplotlib 画轨迹（没有 matplotlib 就只看上面的打印）
try:
    import matplotlib.pyplot as plt
    plt.plot(range(N), coeffs, marker="o")
    plt.xlabel("rollout round"); plt.ylabel("kl_coeff")
    plt.title("kl_coeff trajectory (open-loop)")
    plt.savefig("kl_coeff_trajectory.png", dpi=150)
    print("saved kl_coeff_trajectory.png")
except ImportError:
    pass
```

2. 运行 `python kl_sim.py`。
3. 观察打印（或生成的 `kl_coeff_trajectory.png`）中 β 的形状。

**需要观察的现象**（预期行为分析，精确数值待本地验证）：

- **前 30 多步**：虽然实测 KL 一直在**下降**，但只要它还高于 target 0.1，β 就每步 ×1.02 单调爬升——控制器不看趋势，只看"当前是否超标"。按手算，约第 33 步 KL 跌破 0.12 后 clip 不再触发，更新幅度开始随真实偏差缩小；β 在 KL 越过 0.1 前后达到峰值（约 0.19~0.20）。
- **最后几步**：KL 低于 0.1 后 e_t 变负，β 开始温和回落（每步 −2% 或更小），40 步终点约 0.18。
- 全程 β 始终为正、无跳变——乘性 ±2% 的"慢"是有意为之。

**为什么和直觉相反？**这是**开环**模拟：我们喂的是预设的 KL 序列，β 的变化不会反作用于实测 KL。真实训练是**闭环**——β 升高会真的把下一轮实测 KL 压低，所以真实轨迹会在 target 附近收敛震荡，而不是像开环这样长期停在"超标→继续加码"的单边状态。做实验报告时务必注明这个区别，这是本实践最重要的收获。

**预期结果**：一条"先单调爬升、越过目标后温和回落"的曲线，峰值约 0.19~0.20、终点约 0.18（随 N 与浮点略有差异，待本地验证）。

**延伸实验（各 5 行代码即可）**：① `target_kl=None`：曲线变成水平线，验证固定系数模式；② 喂常数 `kl_div=0.5`（远超 0.1）：β 每步恒 ×1.02，约 35 步翻倍——纯指数增长，直观展示 clip 只封顶单步幅度、不封顶累积幅度。

## 6. 本讲小结

- **总奖励 = 任务奖励 + KL 奖励**，后者每 token 一份 \(-\beta\cdot(\log\pi - \log\pi_{ref})\)，是 `alg_wrappers.py` 第 238、239、248 三行的产物；进 buffer 与 GAE 的是总奖励，而 `ep_rew` 只计任务奖励、`ep_kl_rew` 单独记账。
- **KLController 是个二十行的负反馈控制器**：相对偏差 \((\widehat{KL}-\kappa)/\kappa\) → clip ±0.2 → 乘性更新 \(\beta \leftarrow \beta(1+0.1 e_t)\)，每轮 rollout 末尾步进一次、单轮最多 ±2%，`target_kl=None` 时退化为固定系数。
- **日志里的 `rollout_info/kl_coeff` 是步进前的值**，即本轮实际使用的系数；`kl_div_mean` 列表存逐转移值、聚合时才取均值。
- **两个 `target_kl` 勿混**：`kl_div.target_kl` 管奖励缰绳的松紧，`alg.args.target_kl` 管 PPO 单轮更新步长上限（1.5×早停）；系统里另有 PPO 的 approx_kl，比较的是更新前后策略。
- **β 随 checkpoint 存取**：`OnPolicyWarmStartMixin` 保存的算法状态只有 `{"target_kl", "current_kl_coeff"}` 两个标量；断点续训恢复的是演化后的 β，不是 YAML 的初始 coeff——但读档异常会被静默吞掉并退回从零训练。
- 实操心法：调任务先看 `ep_rew` 与 `ep_kl_rew` 两条曲线是否此消彼长，再决定动 `coeff` 还是 `target_kl`。

## 7. 下一步学习建议

- **u5-l3（PPO 训练循环精读）**：补齐 4.3.1 表格的第三行——PPO 的 approx_kl 早停与 ratio/clip 的配合；届时你会看到训练期的"KL 约束"与奖励期的"KL 缰绳"如何在同一轮迭代里各司其职。
- **u6-l3（Tracker 日志与 Warm Start 断点续训）**：把本讲 4.3 的保存/恢复链放进完整的实验管理图景（三层 mixin、checkpoint 编号、8 类产物文件），并实际做一次中断重启实验。
- 想加深控制器直觉的读者，可以回头对比 `rollout_info.jsonl` 里 `kl_div_mean` 与 `kl_coeff` 两列随迭代的联动——把真实训练数据画出来，与第 5 节的开环模拟对照，体会闭环收敛与开环爬升的差别。
