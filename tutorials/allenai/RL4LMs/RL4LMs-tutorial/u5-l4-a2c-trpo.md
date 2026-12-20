# A2C 与 TRPO：另两条更新路线

> 所属：第 5 单元「在线策略算法与 Rollout 机制」，编号 u5-l4，依赖 u5-l3（PPO 训练循环），并延续 u5-l1（rollout 主链路）与 u5-l2（KL 奖励）的结论。

## 1. 本讲目标

学完本讲，你应该能够：

1. **说出 A2C 与 PPO 在损失与 buffer 使用上的差异**：A2C 没有 ratio、没有 clip，一次 `train()` 只把 buffer **整批消费一遍、走一步梯度**；并解释配置里的三个细节（RMSprop 覆盖、`ppo/` 日志前缀、优势归一化默认关闭）从哪几行代码来。
2. **解释 TRPO 的策略更新如何满足 KL 约束**：把「自然梯度方向 → KL 预算内最大步长 → 回溯线搜索 → 失败回滚」四步对应到 `trpo.py` 的具体代码行，并区分 TRPO 场景下**三个互不相干的 KL 旋钮**。
3. **读懂共轭梯度求解器在解什么方程**：`conjugate_gradient_solver` 近似解 \(Fx = g\)（\(F\) 是带阻尼的 KL 黑塞矩阵，即 Fisher 信息矩阵），且只通过「矩阵-向量积」访问 \(F\)、从不显式构造它；顺带认清 `algo_utils.py` 里另外两个**当前无人调用**的工具函数。

## 2. 前置知识

**（1）四个算法只差一个 `train()`。** u5-l1 已确立：PPO/A2C/TRPO/NLPO 四个算法 id 在 [rl4lms/envs/text_generation/registry.py:228-234](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L228-L234) 全部绑定到同一个 `wrap_onpolicy_alg` 类工厂。rollout 采样、KL 奖励、GAE、日志全部由包装器代劳；每个算法类自己要写的**只有 `train()`**。所以本讲实际在比较的是三份「buffer 消费方案」。

**（2）训练器如何驱动。** 每个迭代调用一次 `alg.learn(n_envs × n_steps)`（[rl4lms/envs/text_generation/training_utils.py:173-174](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L173-L174)、[training_utils.py:200-205](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L200-L205)），SB3 的 `learn()` 内部是「collect_rollouts 填满 buffer → 调一次 `train()`」；buffer 是包装器建的 1 维扁平 `MaskableDictRolloutBuffer`，容量 `n_steps × n_envs`（[rl4lms/envs/text_generation/alg_wrappers.py:112-121](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L112-L121)），GAE 在 buffer 翻满瞬间算好 `advantages/returns`（[alg_wrappers.py:324-345](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L324-L345)）。`train()` 只是消费端——这条结论对 A2C 和 TRPO 同样成立。

**（3）PPO 回顾（u5-l3）。** PPO 的策略损失是 \(\min+\operatorname{clip}\) 的 clipped surrogate，靠 ratio 修正「buffer 复用 `n_epochs` 遍」带来的 off-policy 漂移。关键对比点：**如果只把 buffer 用一遍，ratio 恒为 1，PPO 的损失就退化成最朴素的策略梯度**——这正是 A2C 的写法。

**（4）「信任域」的三种实现姿态。** 单步更新到底允许策略走多远？三种答案：

| 算法 | 约束姿态 | 代价 |
| --- | --- | --- |
| A2C | 不设防：靠小 buffer、小学习率保证"更新完数据就丢"的纯净性 | 数据利用率极低 |
| PPO | 一阶近似：给 ratio 套 \([1-\epsilon, 1+\epsilon]\) 的夹子 | 实现简单，几乎免费 |
| TRPO | 显式 KL 约束：在 \(D_{\mathrm{KL}}(\pi_{\text{old}} \| \pi_{\text{new}}) \le \delta\) 内最大化目标，用二阶信息（自然梯度） | 每次更新贵得多 |

**（5）KL 词汇表再次扩容（u5-l2 的坑延续）。** 本讲会撞到**第三个** `target_kl`：

- `kl_div.coeff / kl_div.target_kl`（YAML）：rollout 期每 token 的 **KL 奖励**，由 KLController 自适应调节（u5-l2）——四个算法共享；
- `alg.args.target_kl`（PPO）：更新内 approx_kl **早停**阈值（u5-l3）；
- `alg.args.target_kl`（TRPO）：**信任域半径** \(\delta\)，约束一次更新中新旧策略的 KL，默认 0.01（[rl4lms/algorithms/trpo/trpo.py:95](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L95)）。同名不同义，务必分清。

## 3. 本讲源码地图

| 文件 | 角色 | 本讲关注点 |
| --- | --- | --- |
| `rl4lms/algorithms/a2c/a2c.py` | A2C 算法本体（fork 自 SB3） | `train()` 的单步损失；RMSprop 覆盖；日志前缀彩蛋 |
| `rl4lms/algorithms/trpo/trpo.py` | TRPO 算法本体（fork 自 SB3 contrib） | 信任域四步：自然梯度、步长、线搜索、回滚；独立 critic 更新 |
| `rl4lms/algorithms/common/algo_utils.py` | 算法工具箱 | `conjugate_gradient_solver`、`flat_grad`，以及两个无调用点的函数 |
| `rl4lms/algorithms/trpo/policies.py` | 7 行的别名文件 | `MlpPolicy = ActorCriticPolicy` 等占位（[policies.py:1-7](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/policies.py#L1-L7)） |
| `rl4lms/algorithms/trpo/__init__.py` | 包入口 | 转出口 TRPO 供注册表 import（[__init__.py:1-2](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/__init__.py#L1-L2)） |
| `rl4lms/envs/text_generation/policy/causal_policy.py` | 因果 LM 策略 | `get_distribution`/`predict_values`——TRPO 依赖的「编外方法」，**只有 causal 实现** |
| `rl4lms/envs/text_generation/policy/base_policy.py` | 策略公共契约 | `_setup_optimizer` 如何消费被 A2C 篡改的 `policy_kwargs` |
| `rl4lms/envs/text_generation/registry.py` | 七大注册表 | `"a2c"`/`"trpo"` 的 id 解析（[registry.py:203-209](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L203-L209)） |
| `scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_a2c.yml` | A2C 合成任务配置 | 所有数字实例来源 |
| `scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_trpo.yml` | TRPO 合成任务配置 | 同上 |
| `scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml` | PPO 合成任务配置 | 三方对比的参照（u5-l3 已精读） |

## 4. 核心概念与源码讲解

### 4.1 A2C 损失：最朴素的策略梯度一步

#### 4.1.1 概念说明

A2C（Advantage Actor-Critic）就是「REINFORCE + 价值基线」的标准形态：以优势 \(A_t\) 加权的对数概率做策略梯度，critic 用 TD(\(\lambda\)) 目标做回归。它和 PPO 在**数学上是同族**——区别全在「buffer 复用策略」：

- A2C：数据采完立刻**整批消费一遍、走一步梯度，然后丢弃**。因为更新时分布就是采样分布，新算的 `log_prob` 天然属于当前策略，**不需要 ratio 修正，也就不需要 clip**。
- PPO：把同一份 buffer 复用 `n_epochs` 遍（[rl4lms/algorithms/ppo/ppo.py:201-204](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L201-L204)），第二遍起分布已漂移，必须用 ratio + clip 兜底。

第一遍第一个 minibatch 的 PPO（ratio=1、无截断生效时）与 A2C 完全等价——所以 u5-l3 结尾说「A2C 就是去掉 clip、单 epoch 的 PPO」，本讲给出代码级证明。

#### 4.1.2 核心流程

`train()` 的全部逻辑（[rl4lms/algorithms/a2c/a2c.py:127-196](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/a2c/a2c.py#L127-L196)）：

```text
train():
    按 lr_schedule 更新学习率
    for rollout_data in buffer.get(batch_size=None):   # 只会循环一次：一批全量
        actions 转 long（token id 从 float 还原）
        (values, log_prob, entropy) = policy.evaluate_actions(obs, actions)
        advantages = rollout_data.advantages          # 默认不归一化
        policy_loss  = -(advantages * log_prob).mean()      # 纯策略梯度
        value_loss   = MSE(returns, values)
        entropy_loss = -mean(entropy)
        loss = policy_loss + ent_coef * entropy_loss + vf_coef * value_loss
        zero_grad → backward → 梯度裁剪 → optimizer.step()   # 唯一一步
    写 SB3 logger + Tracker 日志
```

用 `gpt2_a2c.yml` 的数字代入（[gpt2_a2c.yml:18-46](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_a2c.yml#L18-L46)）：`n_envs=10 × n_steps=20` → buffer 容量 200 个转移；**每个迭代恰好一次梯度步**。对照 PPO 配置（`n_steps=128`、`batch_size=64`、`n_epochs=5` → 每迭代 100 步），A2C 每迭代的更新量只有 PPO 的 1%——这就是它把学习率配大 10 倍（`1e-5` vs PPO 的 `1e-6`）、`n_iters` 配 500（PPO 是 100）的原因。

#### 4.1.3 源码精读

**（a）整批消费。** [rl4lms/algorithms/a2c/a2c.py:139](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/a2c/a2c.py#L139)：`self.rollout_buffer.get(batch_size=None)`——SB3 约定 `batch_size=None` 表示「不分 minibatch、一次性返回全量」，源码注释也点明 "This will only loop once (get all data in one go)"。对照 PPO 的 `get(self.batch_size)` minibatch 循环（[ppo.py:204](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L204)）。

**（b）三件损失。** 策略梯度损失在 [a2c.py:157](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/a2c/a2c.py#L157)：

\[ \mathcal{L}^{\text{PG}} = -\,\mathbb{E}_t\big[A_t \log \pi_\theta(a_t \mid s_t)\big] \]

没有 `th.exp(log_prob - old_log_prob)`，没有 `min + clamp`——对照 PPO 的 [ppo.py:233-237](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L233-L237)。值损失（[a2c.py:160](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/a2c/a2c.py#L160)）与熵损失（[a2c.py:163-167](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/a2c/a2c.py#L163-L167)）与 PPO 逐字相同，也都消费 LM 策略契约的 `EvaluateActionsOutput`（[a2c.py:146-148](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/a2c/a2c.py#L146-L148)）。三件加权求和后走唯一一次 `zero_grad → backward → clip_grad_norm → step`（[a2c.py:169-177](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/a2c/a2c.py#L169-L177)）。

**（c）细节一：优势归一化默认关闭。** A2C 构造器默认 `normalize_advantage=False`（[a2c.py:78](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/a2c/a2c.py#L78)），`gpt2_a2c.yml` 也没配 → [a2c.py:151-154](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/a2c/a2c.py#L151-L154) 的归一化分支不触发，优势以 GAE 原始量纲进损失。PPO 默认开且按 minibatch 归一化（u5-l3）。

**（d）细节二：A2C 默认把 LM 策略的优化器换成 RMSprop。** 这是一条由三段代码拼出的隐藏行为。第一段：构造器默认 `use_rms_prop=True`（[a2c.py:75](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/a2c/a2c.py#L75)），于是 [a2c.py:119-121](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/a2c/a2c.py#L119-L121) 把 `optimizer_class=RMSprop(alpha=0.99, eps=1e-5, weight_decay=0)` 注进 `policy_kwargs`。第二段：`build_alg` 把 YAML 的 `alg.policy.args`（含 `model_name`、`generation_kwargs` 等）原样作为 `policy_kwargs` 传给算法（[rl4lms/envs/text_generation/training_utils.py:109-115](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L109-L115)），YAML 里没写 `optimizer_class`，所以覆盖生效。第三段：LM 策略基类自己的默认本是 AdamW（[rl4lms/envs/text_generation/policy/base_policy.py:113](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L113)），但 `_setup_optimizer` 无条件消费传入的类（[base_policy.py:141-162](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L141-L162)）。结论：**跑 `gpt2_a2c.yml` 时，GPT-2 由 RMSprop 优化，而 PPO/NLPO 跑同一策略用 AdamW**。想在 A2C 下保住 AdamW，就在 YAML 的 `alg.policy.args` 里显式加 `optimizer_class`。

**（e）细节三：日志前缀彩蛋。** A2C 写给 Tracker 的训练指标键名是 `ppo/entropy_loss`、`ppo/policy_gradient_loss`、`ppo/value_loss`（[a2c.py:190-194](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/a2c/a2c.py#L190-L194)）——fork PPO 时忘了改前缀。读 `training_info.jsonl` 时别被键名骗了：前缀是 `ppo/`，内容是 A2C 的。

三算法同台对比（数字均取自三份 yml）：

| 维度 | A2C | PPO | TRPO |
| --- | --- | --- | --- |
| buffer 消费 | 全量一批，1 遍 | minibatch × `n_epochs`=5 遍 | 全量一批（actor）+ minibatch ×10 遍（仅 critic） |
| 每迭代更新次数 | 1 | 100 | actor ≤1（可能回滚）+ critic 10 |
| ratio/clip | 无 | ratio + clip ±0.2 | ratio、无 clip（约束改由 KL 管） |
| 优势归一化 | 默认关 | 默认开 | 默认开 |
| 优化器 | RMSprop（被覆盖） | AdamW | AdamW（lr 只作用于 critic） |
| 熵正则 | `ent_coef=0.001` | `ent_coef=0.001` | 恒 0（[trpo.py:113](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L113)） |
| 单步约束 | 无 | clip | KL 信任域 + 线搜索 |
| buffer 容量（对应 yml） | 200 | 1280 | 40 |
| `n_iters` | 500 | 100 | 1000 |

#### 4.1.4 代码实践

**实践目标**：跑通 A2C，验证「每迭代恰好一次梯度步」，并与 u5-l3 的 PPO 结果对比收敛速度。

**操作步骤**：

1. 复制 [gpt2_a2c.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_a2c.yml#L1-L51) 为 `my_gpt2_a2c.yml`，把 [gpt2_a2c.yml:46](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_a2c.yml#L46) 的 `n_iters: 500` 改成 `40`（省时间），其余保持不动。
2. 运行（CLI 参数含义见 u1-l2；结果目录为 `{base_path}/{project_name}/{experiment_name}/`，`project_name` 默认 `rl4lm_exps`）：

   ```bash
   python scripts/training/train_text_generation.py \
       --config_path scripts/training/task_configs/synthetic_generate_increasing_numbers/my_gpt2_a2c.yml \
       --experiment_name a2c_base
   ```

3. 读取两个日志文件（示例代码，用于对比读取，非项目自带）：

   ```python
   # 示例代码：核对 A2C 的训练侧日志键与前缀
   import json, pandas as pd
   def load(p):
       with open(p) as f:
           return pd.DataFrame([json.loads(l) for l in f])
   base = "./rl4lm_exps/a2c_base"
   rl = load(f"{base}/rollout_info.jsonl")
   ti = load(f"{base}/training_info.jsonl")
   print(ti.columns.tolist())                        # 预期看到 ppo/* 前缀的三个键
   print(len(rl), "个迭代, ep_rew:", rl["rollout_info/ep_rew"].round(2).tolist())
   ```

**需要观察的现象**：

1. `training_info.jsonl` 的列名带 `ppo/` 前缀（4.1.3(e) 的直接证据）；
2. `rollout_info.jsonl` 与 `training_info.jsonl` 行数相同——每迭代一行，对应「一次 collect_rollouts + 一次 train()」；
3. `rollout_info/ep_rew` 的上升速度与抖动程度，与 u5-l3 已跑的 PPO 结果并排比较。

**预期结果**：同样 40 个迭代内，A2C 的 ep_rew 上升应明显慢于 PPO（每迭代 1 步 vs 100 步更新），且曲线更抖（无 clip 保护 + 无优势归一化）。具体数值待本地验证——不同随机种子下可能需要更多迭代才拉开差距。

**退化路径**：若无法运行完整训练，退化为源码阅读型实践——在 [a2c.py:139](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/a2c/a2c.py#L139) 与 [ppo.py:201-204](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L201-L204) 各加一处断点/打印，数一数单次 `train()` 内循环体执行的次数（预期 A2C=1，PPO=100）。

#### 4.1.5 小练习与答案

1. **为什么 A2C 的 `train()` 里完全没出现 `old_log_prob` 和 ratio？**
   答：A2C 在采样分布被更新之前就消费数据——`train()` 执行时策略与采样时逐位相同，新算的 `log_prob` 就是当前策略的，ratio 恒为 1，写不写等价；ratio 与 clip 是「数据复用」才需要的修正（u5-l3）。
2. **`gpt2_a2c.yml` 跑起来时 GPT-2 的优化器是什么？为什么和 PPO 跑同一策略时不一样？**
   答：RMSprop。A2C 构造器默认 `use_rms_prop=True`，且 YAML 的 `alg.policy.args` 未显式给 `optimizer_class`，于是 [a2c.py:119-121](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/a2c/a2c.py#L119-L121) 覆盖了 LM 策略默认的 AdamW；PPO 没有这段覆盖逻辑。
3. **把 `n_iters` 同样设为 40，A2C 与 PPO 各完成多少次参数更新？**
   答：A2C 40 次（每迭代 1 步）；PPO 4000 次（每迭代 `n_epochs=5 × 20` 个 minibatch = 100 步，见 u5-l3 的代入计算）。

### 4.2 TRPO 自然梯度与线搜索

#### 4.2.1 概念说明

TRPO 把「单步更新走多远」写成一个**显式约束优化问题**：

\[ \max_{\theta}\; \mathbb{E}_t\big[r_t(\theta)\, A_t\big] \quad \text{s.t.} \quad D_{\mathrm{KL}}\big(\pi_{\theta_{\text{old}}} \,\|\, \pi_\theta\big) \le \delta \]

其中 \(r_t\) 就是 PPO 那个 ratio，\(\delta\) 即 `target_kl`（默认 0.01）。求解分四步：

1. **局部近似**。在 \(\theta_{\text{old}}\) 处，KL 对 \(\Delta\theta\) 做二阶泰勒展开，一阶项为 0（新旧分布重合时 KL=0）：

   \[ D_{\mathrm{KL}}(\theta_{\text{old}}+\Delta\theta) \approx \tfrac{1}{2}\,\Delta\theta^{\top} F\, \Delta\theta, \qquad F = \nabla^2_\theta\, D_{\mathrm{KL}}\big(\pi_{\theta_{\text{old}}}\|\pi_\theta\big)\Big|_{\theta=\theta_{\text{old}}} \]

   \(F\) 是 KL 的黑塞矩阵，在分布相等的点上恰为策略的 **Fisher 信息矩阵**——它给出参数空间的局部「分布尺度」：沿 \(F\) 大的特征方向走，分布变化快，步子要小。

2. **自然梯度方向**。带线性化目标的等式约束解是

   \[ s = F^{-1} g, \qquad g = \nabla_\theta\, \mathbb{E}_t[r_t A_t] \]

   即「自然梯度」——普通梯度被 \(F^{-1}\) 重新度量，自动兼顾曲率。
3. **KL 预算内的最大步长**。把 \(\Delta\theta = \alpha s\) 代回 KL 近似并令其等于 \(\delta\)：

   \[ \alpha_{\max} = \sqrt{\frac{2\delta}{s^{\top} F s}} \]

4. **回溯线搜索**。二阶近似只在局部可信；代码里用因子 \(\beta \in \{1, 0.8, 0.8^2, \dots\}\) 逐次缩小步子（\(\beta\) 即 `line_search_shrinking_factor`），每步**真的**重算一遍新旧分布的 KL 与代理目标，直到同时满足「KL < \(\delta\)」且「目标有改进」；全部失败就回滚参数——这次更新等于没发生。

对比 PPO：PPO 用 clip 在一阶层面"廉价地"模拟了同一个信任域思想（u5-l3 的 approx_kl 早停是其监控版），TRPO 用二阶信息精确执行它，代价是每次更新要做**双反向传播**与**多次全量前向**。

#### 4.2.2 核心流程

`train()`（[rl4lms/algorithms/trpo/trpo.py:231-413](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L231-L413)）伪代码：

```text
train():
    更新学习率（只影响 critic）
    for rollout_data in buffer.get(None):                # 全量一批
        （可选）按 sub_sampling_factor 子采样
        old_dist  = policy.get_distribution(obs, detach=True)   # 冻结参照
        dist      = policy.get_distribution(obs)                # 带梯度
        adv 归一化；ratio = exp(log_prob − old_log_prob)
        objective = mean(adv * ratio)                    # 无 clip 的代理目标
        kl_div    = KL(dist ‖ old_dist).mean()           # 数值≈0，但黑塞有用
        (actor_params, g, ∇kl, shapes) = _compute_actor_grad(objective, kl_div)
        hvp(v)   = flat_grad((∇kl · v).sum()) + cg_damping·v
        s        = conjugate_gradient_solver(hvp, g, max_iter=15)   # 解 F·s = g
        α_max    = sqrt(2·target_kl / (sᵀ·hvp(s)))        # KL 预算步长
        保存 original params
        for i in range(line_search_max_iter=10):         # 回溯线搜索
            参数 = original + 0.8^i · α_max · s
            重算 dist → 新 objective、新 kl_div
            if kl_div < target_kl 且 新 objective > 旧 objective: 接受, break
        若全部失败 → 参数回滚到 original
    # critic 独立更新：10 轮 minibatch MSE（只动 value 侧参数）
    写 SB3 logger（注意：不写 Tracker）
```

用 `gpt2_trpo.yml` 代入（[gpt2_trpo.yml:18-34](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_trpo.yml#L18-L34)）：`n_envs=2 × n_steps=20` → buffer 仅 **40** 个转移；YAML 没配 `batch_size`、`target_kl`、`cg_max_steps` 等 → 全取默认（128、0.01、15）。四个算法里 TRPO 的 buffer 最小，不是偶然——见 4.2.3(g) 的成本账。

#### 4.2.3 源码精读

**（a）依赖的「编外方法」：`get_distribution`。** TRPO 是四算法中唯一绕开 `evaluate_actions`、直接向策略索要**完整分布对象**的。冻结参照在 [trpo.py:274-276](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L274-L276)（`no_grad` + `copy.copy` 浅拷贝，后续参数变动不影响它），当前分布在 [trpo.py:278-280](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L278-L280)。这两个方法**不在** `LMActorCriticPolicy` 的抽象契约里（u4-l1 说过契约只是最小公倍数），且**只有 causal 策略实现了它们**：[rl4lms/envs/text_generation/policy/causal_policy.py:281-309](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L281-L309) 的 `get_distribution` 对整批观测做**完整前向**（不走 KV 缓存增量路线，u4-l2 的三路前向在这里不适用），取最后一位 logits 建 categorical 分布；critic 更新用的 `predict_values` 同样只有 causal 有（[causal_policy.py:311-312](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L311-L312)）。仓库里唯一的 TRPO 配置也确实配的是 `causal_lm_actor_critic_policy`（[gpt2_trpo.yml:34-36](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_trpo.yml#L34-L36)）。**结论：当前源码状态下 TRPO 只能搭配 causal 策略**——配 `seq2seq_lm_actor_critic_policy` 会在第一次 `train()` 时抛 `AttributeError`（推断自代码结构，待本地验证）。

**（b）代理目标与那个 ≈0 的 KL。** ratio 与无 clip 的代理目标在 [trpo.py:288-291](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L288-L291)，与 PPO 唯一的区别是没有 `min + clamp`（对照 [ppo.py:233-237](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L233-L237)）。KL 在 [trpo.py:294-295](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L294-L295)：此刻两个分布来自同一份参数，**数值上 ≈ 0**——要的不是它的值，而是它的**梯度与黑塞**（4.2.1 的 \(g\) 与 \(F\)）。

**（c）`_compute_actor_grad`：谁才是 actor。** [trpo.py:172-229](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L172-L229) 遍历策略的全部参数，对每个参数单独求 KL 的梯度（[trpo.py:202-209](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L202-L209)，`create_graph=True` 是**双反向传播**的关键：先反传一次得 ∇KL，之后还要对 ∇KL 再反传得黑塞-向量积）。两道过滤把 actor 圈出来：

- **名字过滤**：`"value" in name` 直接跳过（[trpo.py:195-199](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L195-L199)）——LM 策略的四个子模块属性名是 `_policy_model`/`_value_model`/`_value_head`/`_ref_model`（[causal_policy.py:69-77](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L69-L77)），`named_parameters` 的键会带这些前缀，于是 value 模型与 value head 被滤掉；
- **梯度过滤**：ref 模型不在 KL 的计算图里，`allow_unused=True` 下其梯度为 `None`，被 [trpo.py:212-224](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L212-L224) 的判空二次滤掉。

最后剩 `_policy_model.*`——正是 actor。两组梯度展平拼接保序（[trpo.py:227-228](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L227-L228)），`grad_shape` 记录原形供线搜索回填。

**（d）黑塞-向量积。** [trpo.py:415-428](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L415-L428)：

\[ \text{hvp}(v) = \nabla_\theta\big[(\nabla_\theta \mathrm{KL})^\top v\big] + \lambda v \]

第一项由 [trpo.py:427](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L427) 构造标量 \((\nabla\mathrm{KL} \cdot v)\)，再借 `flat_grad` 反传一次得到——这正是黑塞矩阵与 \(v\) 的乘积 \(Fv\)，全程**不显式构造 \(F\)**。`+ cg_damping·v`（\(\lambda=0.1\)）把 \(F\) 正则成正定矩阵，保证 CG 可解、步长公式分母为正。`flat_grad` 的实现见 4.3.3(b)。

**（e）三步约束的落地。** 共轭梯度解 \(Fs=g\) 得搜索方向（[trpo.py:304-312](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L304-L312)）；KL 预算步长按 \(\sqrt{2\delta/(s^\top F s)}\) 计算（[trpo.py:315-320](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L315-L320)，与 4.2.1 的公式逐字对应）；回溯线搜索在 [trpo.py:326-364](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L326-L364)——每轮把扁平 `search_direction` 按 `grad_shape` 切片回各参数形状、直接写 `param.data`（[trpo.py:333-341](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L333-L341)），然后**重跑一次完整前向**算新分布、新目标与新 KL（[trpo.py:344-354](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L344-L354)），双判据「KL < target_kl 且目标改进」在 [trpo.py:359-361](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L359-L361)，失败则步长 ×0.8（[trpo.py:363-364](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L363-L364)）。**10 轮全败则回滚**：[trpo.py:368-371](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L368-L371) 把参数恢复为 `original_actor_params` 的克隆——本轮策略更新量为零，这是 TRPO「宁可不学也不冒进」的体现。

**（f）critic 独立更新。** TRPO 传给父类的 `vf_coef=0`、`ent_coef=0`（[trpo.py:113-115](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L113-L115)）——**不代表不训 critic**，而是不把它混进策略损失：actor 更新完后，另起 `n_critic_updates=10` 轮、按 `batch_size` minibatch 用 MSE 拟合 `returns`（[trpo.py:379-394](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L379-L394)，经 `predict_values` 调 value 模型 + value head）。更新前把 actor 参数的梯度显式置 `None`（[trpo.py:391-393](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L391-L393)）——注释写明是为「与 actor 共享的参数」兜底；在 RL4LMs 的分离式三网络里（u4-l2），value_loss 的反传本来就到不了 `_policy_model`，这行是随 SB3 contrib 迁移来的保险，无害。

**（g）成本账与 CUDA 假设。** 一次 `train()` 的固定开销：CG 最多 15 次 HVP（每次 ≈ 两次反向传播）+ 线搜索最多 10 次全量前向 + critic 10 轮 minibatch 前向反向。这解释了 `gpt2_trpo.yml` 为何把 `n_envs` 压到 2、`n_steps` 压到 20——TRPO 吃的是更新侧算力，采样侧必须省。另有两处代码假定 CUDA 可用：构造器默认 `device="cuda"`（[trpo.py:102](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L102)），且 `hessian_vector_product` 调 `flat_grad` 时未传 device、落到硬编码的 `'cuda:0'` 默认值（见 4.3.3(b)）。纯 CPU 机器上跑 `gpt2_trpo.yml` 预期会在第一次 HVP 处报错——待本地验证。

**（h）两个诚实的日志事实。** 其一：TRPO 的 `train()` 只写 SB3 logger、**从不调用 Tracker**（[trpo.py:400-413](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L400-L413)；对照 A2C 的 [a2c.py:190-196](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/a2c/a2c.py#L190-L196)）——**`training_info.jsonl` 不会有 TRPO 更新侧的行**，更新侧指标只进控制台。其二：TRPO 的 `learn()` 默认 `log_interval=1`（[trpo.py:434](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L434)，配合配置里的 `verbose: 1`），每个迭代都会把 `train/policy_objective`、`train/is_line_search_success` 等打印到 stdout；而 A2C 的 `learn()` 默认 `log_interval=100`（[a2c.py:202](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/a2c/a2c.py#L202)），在「每迭代重启 `learn()`」的调用方式下迭代计数永远从 1 开始、永远除不尽 100，几乎不会打印。

#### 4.2.4 代码实践

**实践目标**：跑通 TRPO，捕捉三个独有信号（启动警告、控制台更新指标、线搜索成功率），并与 A2C/PPO 对比收敛速度。

**操作步骤**：

1. 复制 [gpt2_trpo.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_trpo.yml#L1-L51) 为 `my_gpt2_trpo.yml`，把 [gpt2_trpo.yml:45](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_trpo.yml#L45) 的 `n_iters: 1000` 改成 `30`。**建议在 GPU 环境跑**（理由见 4.2.3(g)）。
2. 运行：

   ```bash
   python scripts/training/train_text_generation.py \
       --config_path scripts/training/task_configs/synthetic_generate_increasing_numbers/my_gpt2_trpo.yml \
       --experiment_name trpo_base
   ```

3. 观察启动阶段的 `UserWarning`：构造器检查 buffer 与 minibatch 的整除关系（[trpo.py:146-155](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L146-L155)），而本配置 `buffer_size = 2×20 = 40 < 默认 batch_size 128`，`40 % 128 > 0` 必然触发「truncated mini-batch」警告。
4. 逐迭代盯控制台的 `train/is_line_search_success`（0/1）与 `train/kl_divergence_loss`；再打开 `training_info.jsonl` 确认它**没有** TRPO 更新侧的行（4.2.3(h)），`rollout_info.jsonl` 的 `ep_rew` 仍是唯一的效果曲线。

**需要观察的现象**：

1. 启动时的 minibatch 截断警告（数学代入见上）；
2. `is_line_search_success` 出现 0 的频率——0 意味着该迭代 actor 更新被整体回滚；
3. `rollout_info/ep_rew` 与 A2C（4.1.4）、PPO（u5-l3）三方并排的上升速度；
4. `rollout_info/kl_coeff`：三份 yml 的 `kl_div.target_kl` 都是 2，若实测 KL 超标，u5-l2 的负反馈会让 `kl_coeff` 逐迭代上浮——这一机制与算法 id 无关。

**预期结果**：TRPO 每迭代只做一次「可能被回滚」的 actor 更新，30 个迭代内 ep_rew 上升应最保守；但一旦上升，曲线应比 A2C 更稳（每步都被 KL 预算与「目标必须改进」双闸门过滤）。具体数值待本地验证。

**退化路径**：无 GPU 时改为源码阅读型实践——在 [trpo.py:333-341](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L333-L341) 与 [trpo.py:368-371](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L368-L371) 之间画一张参数状态转移图（original → +β^i·α·s → 接受/回滚），并回答：若 `line_search_max_iter=1` 且首检失败，本轮策略是否等于完全没更新？

#### 4.2.5 小练习与答案

1. **TRPO 构造器里 `ent_coef=0`、`vf_coef=0`，是不是既不做熵正则也不训 critic？**
   答：一半对：熵正则确实恒为 0（TRPO 论文本就不用）；critic 却**照样训**，只是被挪出总损失、在 actor 更新后独立做 10 轮 minibatch MSE（[trpo.py:379-394](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L379-L394)）。
2. **`train()` 开头算出的 `kl_div` 数值上约等于 0，这段代码的意义是什么？**
   答：新旧分布此刻来自同一份参数，KL 值必然 ≈ 0；意义在于后续对它做**双反向传播**——它的一阶梯度与（阻尼后的）黑塞构成信任域的几何 \(F\)，供 `_compute_actor_grad` 与 HVP 使用。值无用，曲率有用。
3. **`gpt2_trpo.yml` 里把 policy id 换成 `seq2seq_lm_actor_critic_policy` 会发生什么？**
   答：装配阶段不会报错（PolicyRegistry 里存在该 id），但第一次 `train()` 调 `self.policy.get_distribution` 时会抛 `AttributeError`——`get_distribution`/`predict_values` 只在 [causal_policy.py:281-312](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L281-L312) 有实现，seq2seq 策略没有（推断自代码结构，待本地验证）。
4. **线搜索 10 轮全失败后，TRPO 这个迭代的净效果是什么？**
   答：actor 参数回滚到更新前（[trpo.py:368-371](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L368-L371)），策略不变；但 critic 的 10 轮更新仍会执行，`is_line_search_success` 记 0。

### 4.3 algo_utils 工具函数：共轭梯度、flat_grad 与两位「编外人员」

#### 4.3.1 概念说明

4.2 留下的核心问题是：\(Fs=g\) 是一个 **\(n\) 元线性方程组**，而 GPT-2 small 有约 1.24 亿个参数——\(F\) 是 1.24 亿阶方阵，仅存储就要约 \(1.5\times 10^{16}\) 个元素，任何机器都装不下，更别说求逆。TRPO 能落地的全部秘密在两条：

1. **\(F\) 永远只以「乘向量」的形态出现**：HVP（4.2.3(d)）每次花两次反向传播的代价算出 \(Fv\)，从不需要看矩阵本身；
2. **共轭梯度（CG）不需要矩阵就能解 \(Ax=b\)**：它只用 \(A\cdot v\) 这种黑盒接口，在 \(\le 15\) 次迭代内给出**近似解**——对「本来就基于二阶近似的信任域」来说，近似解足够。

`algo_utils.py` 里另有两个函数——`quantile_huber_loss` 与 `tokenize_rewards`——在当前仓库中**没有任何调用点**（对 `rl4lms/` 与 `scripts/` 全量 grep 只命中定义处），属于随 SB3 contrib 一并迁来的「编外人员」，本讲一并交代，免得读者在死代码上浪费时间。

#### 4.3.2 核心流程

CG 解 \(Ax=b\) 的迭代直觉：维护残差 \(r = b - Ax\) 与搜索方向 \(p\)，每轮沿 \(p\) 走一步使 \(\|r\|^2\) 下降最快，再拼接出一条与旧方向「\(A\)-共轭」的新方向。核心两个系数：

\[ \alpha = \frac{r^\top r}{p^\top A p}, \qquad \beta = \frac{r_{\text{new}}^\top r_{\text{new}}}{r^\top r} \]

数学上，\(k\) 轮后的 \(x_k\) 是 \(f(x) = \tfrac{1}{2}x^\top Ax - b^\top x\) 在 Krylov 子空间 \(\text{span}\{b, Ab, \dots, A^{k-1}b\}\) 上的最优近似解——维数高达上亿也没关系，因为子空间维度只随迭代数增长。TRPO 把 \(A\) 换成 `hessian_vector_product_fn`、\(b\) 换成 \(g\)，就是 4.2 的第 2 步。

#### 4.3.3 源码精读

**（a）`conjugate_gradient_solver` 逐段读**（[rl4lms/algorithms/common/algo_utils.py:74-136](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/algo_utils.py#L74-L136)，docstring 注明借鉴 OpenAI `modular_rl` 与 ICLR 教材）：

- **非零初始化**：[algo_utils.py:103-105](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/algo_utils.py#L103-L105) 用 `1e-4 * randn_like(b)` 而非全零启动。源码注释解释：\(b\)（策略梯度）极小时分母会趋 0、数值不稳，一点噪声可以避开退化路径。
- **首残差与早退**：[algo_utils.py:106-114](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/algo_utils.py#L106-L114) 算 \(\|r\|^2\)，若已小于 `residual_tol=1e-10` 直接返回——防「除零」的保险。
- **主循环**（[algo_utils.py:118-136](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/algo_utils.py#L118-L136)）：`A_dot_p = matrix_vector_dot_fn(p)`（每个循环体一次 HVP，**这是 CG 唯一访问 \(A\) 的地方**）→ \(\alpha = r^\top r / p^\top Ap\) → \(x \mathrel{+}= \alpha p\)；[algo_utils.py:125-126](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/algo_utils.py#L125-L126) 在最后一轮强制 `return x` → 更新残差并再查一次容差早退（[algo_utils.py:128-132](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/algo_utils.py#L128-L132)）→ \(\beta\) 与新方向 \(p = r + \beta p\)（[algo_utils.py:134-136](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/algo_utils.py#L134-L136)）。
- **边界行为**：`max_iter=0` 时 for 循环体不执行，函数走到末尾**隐式返回 `None`**——TRPO 传的 `cg_max_steps=15` 不会踩到，但这是读者值得知道的边界。返回的 \(x\) 是「15 轮 Krylov 近似解」，不保证 \(Fx=g\) 精确成立——TRPO 靠后面的线搜索兜住近似误差。

**（b）`flat_grad`**（[algo_utils.py:139-165](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/algo_utils.py#L139-L165)）：对一组参数求 `output` 的梯度并**保序展平拼接**成一维张量——`th.autograd.grad` 带 `allow_unused=True`、过滤 `None`（[algo_utils.py:158-164](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/algo_utils.py#L158-L164)），`th.cat + ravel` 保证参数顺序（[algo_utils.py:165](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/algo_utils.py#L165)）——顺序是生命线：`grad_shape` 切片回填全靠它（4.2.3(e)）。两个调用点：`_compute_actor_grad` 的思路（直接逐参数 `autograd.grad` + 手动 cat，[trpo.py:202-228](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L202-L228)）与 HVP 里的这次（[trpo.py:428](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L428)）。注意签名里 `device: str = 'cuda:0'` 是**硬编码默认值**（[algo_utils.py:144](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/algo_utils.py#L144)），HVP 调用未传该参——即 TRPO 的 HVP 结果张量被强制搬到 `cuda:0`，是 4.2.3(g)「CUDA 假设」的出处。

**（c）`quantile_huber_loss`（无人调用）**：[algo_utils.py:8-71](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/algo_utils.py#L8-L71)，docstring 写明来自 QR-DQN/TQC 论文与 `tqc_pytorch`——分布强化学习的分位数回归损失。对 `rl4lms/` 与 `scripts/` 全量检索只命中定义处：**当前仓库没有任何算法 import 它**，属于随 SB3 contrib 代码搬运进来的「行李」。读源码时请直接跳过，除非你想做分布 RL 的二次开发（u7-l2）。

**（d）`tokenize_rewards`（无人调用）**：[algo_utils.py:168-175](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/algo_utils.py#L168-L175)。行为：把奖励四舍五入到 `round` 位小数、逐个转成字符串、用某个 tokenizer 编码成定长 5 的 token 序列、pad 位置替换为 `'0'` 的 token。看起来是「把标量奖励离散化成 token 序列」的实验残留（注释自述 "implicitly quantizing to one of round^10 buckets"，注释写法也有笔误之嫌），仓库内同样没有调用点，用途待确认。

#### 4.3.4 代码实践

**实践目标**：给 `conjugate_gradient_solver` 逐行写注释，说明它如何近似解 \(Hx=g\)；并用一个独立小实验验证「只靠矩阵-向量积也能解方程」。

**操作步骤**：

1. **注释实践（在你自己的克隆里做，不要改动仓库源码）**：把 [algo_utils.py:103-136](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/algo_utils.py#L103-L136) 复制到一个独立脚本中，为每行补中文注释。参考模板（示例代码，注释供对照）：

   ```python
   # 示例代码：CG 逐行注释模板（复制自 algo_utils.py:105-136，逻辑未改）
   x = 1e-4 * th.randn_like(b)          # 非零启动：b 极小时避免分母退化
   residual = b - matrix_vector_dot_fn(x)   # r0 = b − A·x0，首次（唯一一次）额外 HVP
   residual_squared_norm = th.matmul(residual, residual)   # rᵀr：走多远由它决定
   if residual_squared_norm < residual_tol: # 已经够近
       return x
   p = residual.clone()                # 首个搜索方向 = 残差
   for i in range(max_iter):
       A_dot_p = matrix_vector_dot_fn(p)        # 本轮唯一一次 HVP：A·p
       alpha = residual_squared_norm / p.dot(A_dot_p)  # 沿 p 的精确步长（精确最小化 rᵀr）
       x += alpha * p                  # 解前进 α·p
       if i == max_iter - 1:
           return x                    # 末轮强制返回（近似解）
       residual -= alpha * A_dot_p     # 残差同向缩水
       new_residual_squared_norm = th.matmul(residual, residual)
       if new_residual_squared_norm < residual_tol:
           return x                    # 中途收敛早退
       beta = new_residual_squared_norm / residual_squared_norm
       residual_squared_norm = new_residual_squared_norm
       p = residual + beta * p         # 拼接 A-共轭的新方向
   ```

2. **独立验证实验**（示例代码，非项目自带；只需 PyTorch，无需 GPU）：构造一个 200 维对称正定矩阵 \(A\)，分别用 CG 与 `torch.linalg.solve` 解同一个 \(Ax=b\)，比较误差与 HVP 调用次数：

   ```python
   # 示例代码：验证 conjugate_gradient_solver 近似解 Ax=b
   import torch as th
   from rl4lms.algorithms.common.algo_utils import conjugate_gradient_solver

   th.manual_seed(0)
   n, lam = 200, 0.1
   M = th.randn(n, n)
   A = M.T @ M + lam * th.eye(n)          # SPD：MᵀM + λI，λ 起 damping 作用
   x_true = th.randn(n)
   b = A @ x_true
   calls = [0]
   def hvp(v):                            # 模拟 TRPO 的 HVP：只暴露 A·v
       calls[0] += 1
       return A @ v
   for max_iter in [5, 15, 40]:
       calls[0] = 0
       x_cg = conjugate_gradient_solver(hvp, b, max_iter=max_iter)
       err = (A @ x_cg - b).norm() / b.norm()
       print(f"max_iter={max_iter:2d}  相对残差={err:.2e}  HVP 次数={calls[0]}")
   print("torch.linalg.solve 参考解的残差:",
         ((A @ th.linalg.solve(A, b) - b).norm() / b.norm()).item())
   ```

**需要观察的现象**：残差随 `max_iter` 增大而下降；HVP 调用次数 ≈ `max_iter + 1`（初始化一次 + 每轮一次）；`max_iter=15`（TRPO 默认档）下残差已远小于 1——「近似解」对 TRPO 够用的直观感受。

**预期结果**：SPP 矩阵上 15 轮内相对残差应降到很小的量级（具体值依赖条件数与 `residual_tol`，待本地验证）；若把 λ 调大（更强的 damping，对应 `cg_damping`），收敛更慢但解更「保守」——这正是 TRPO 用 damping 换稳定性的缩影。

#### 4.3.5 小练习与答案

1. **CG 从头到尾没构造过 Fisher 矩阵，凭什么能解 \(Fx=g\)？**
   答：CG 的每步只需要 \(A\) 以「乘一个向量」的形式出现（`matrix_vector_dot_fn`），而 HVP 用双反向传播恰好只提供 \(Fv\) 这种服务；\(k\) 轮后它给出 Krylov 子空间内的最优近似解，不需要看见矩阵本身。
2. **为什么 `x` 不初始化为零向量？**
   答：源码注释说明：\(b\)（梯度）非常小时，后续 \(\alpha\) 的分母 \(p^\top Ap\) 会趋近 0 引发数值不稳（甚至除零），小随机噪声可避开退化路径（[algo_utils.py:103-105](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/algo_utils.py#L103-L105)）。
3. **`flat_grad` 与直接调用 `th.autograd.grad` 有什么差别？**
   答：三点——面向一组参数批量求导并按参数顺序展平拼接成一维张量（顺序是线搜索切片回填的前提）；过滤 `None`（`allow_unused=True`，ref 模型参数因此被自然剔除）；可保留计算图支持二阶求导（HVP 依赖这一点）。另注意它的 device 参数硬编码 `'cuda:0'`。

## 5. 综合实践

把三个更新路线放到同一块跑道上对比。

**步骤 1：准备三份配置。** 分别复制 `gpt2_ppo.yml`、`gpt2_a2c.yml`、`gpt2_trpo.yml`，统一把 `n_iters` 设为 40（或你机器能承受的值），其余超参保持仓库默认不动。三份配置的每迭代采样步数不同（1280 / 200 / 40），对比时明确口径：**按迭代数对比**（对齐「更新轮数」）还是**按环境步数对比**（对齐「数据预算」）——两种口径会得出不同结论，这正是写结论时要讨论的点。

**步骤 2：依次训练，用 experiment_name 隔离。**

```bash
for alg in ppo a2c trpo; do
  python scripts/training/train_text_generation.py \
      --config_path scripts/training/task_configs/synthetic_generate_increasing_numbers/my_gpt2_${alg}.yml \
      --experiment_name cmp_${alg}
done
```

（TRPO 建议 GPU 环境，理由见 4.2.3(g)。）

**步骤 3：读取曲线与更新侧信号**（示例代码，非项目自带）：

```python
# 示例代码：三算法 ep_rew 并排 + 各自的更新侧证据
import json, pandas as pd
def load(p):
    with open(p) as f:
        return pd.DataFrame([json.loads(l) for l in f])
for alg in ["cmp_ppo", "cmp_a2c", "cmp_trpo"]:
    rl = load(f"./rl4lm_exps/{alg}/rollout_info.jsonl")
    ep = rl["rollout_info/ep_rew"].round(3).tolist()
    print(alg, "ep_rew:", ep[:10], "... 末值:", ep[-1])
```

**步骤 4：填写对比表并写结论。** 依据 4.1.3 的表格骨架，填入实测列：达到 ep_rew 某阈值（比如 0.5）所需的最少迭代数、曲线方差、`rollout_info/kl_coeff` 的漂移速度、TRPO 的线搜索失败率（控制台 `train/is_line_search_success`）。用 200~300 字回答：**在「每迭代更新次数」相差两个数量级的前提下，三个算法的收敛速度差异主要来自哪里？**——候选因素：更新次数（A2C 每迭代 1 步 vs PPO 100 步）、单步质量（TRPO 的双闸门 vs PPO 的 clip）、学习率（1e-5/1e-6/1e-5）、优化器（RMSprop/AdamW）。无运行条件时退化为源码阅读型对比：只依据 4.1.3 的表格与 u5-l3 的 PPO 结论作书面推演，并明确标注哪些是推断、待本地验证。

## 6. 本讲小结

- **A2C = 单遍单步的纯策略梯度**：损失 \(-\mathbb{E}[A\log\pi]\) + 熵 + 值回归（[a2c.py:157-169](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/a2c/a2c.py#L157-L169)），buffer 用 `get(None)` 整批消费一次（[a2c.py:139](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/a2c/a2c.py#L139)）——无 ratio、无 clip、优势不归一化、每迭代仅 1 次梯度步；细节三连：RMSprop 覆盖 AdamW（[a2c.py:119-121](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/a2c/a2c.py#L119-L121)）、日志键前缀是 `ppo/`（[a2c.py:190-194](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/a2c/a2c.py#L190-L194)）、`n_iters` 配 500 补偿更新稀疏。
- **TRPO 用显式 KL 约束换稳定**：四步 = CG 解 \(Fs=g\) 得自然梯度 → \(\sqrt{2\delta/s^\top Fs}\) 定步长 → 回溯线搜索双判据（KL 与目标改进）→ 全败回滚（[trpo.py:304-371](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L304-L371)）；critic 与熵正则被移出总损失、critic 独立更新 10 轮（[trpo.py:379-394](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L379-L394)）。
- **TRPO 依赖的编外契约决定了它的适用面**：`get_distribution`/`predict_values` 只有 causal 策略实现（[causal_policy.py:281-312](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L281-L312)）；actor 参数靠「名字含 value 跳过 + autograd None 过滤 ref」两道闸圈定（[trpo.py:195-224](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L195-L224)）。
- **CG 解的是 \(Fx=g\) 的近似解**：\(F\) 只以 HVP 形式被访问（[trpo.py:427-428](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L427-L428)），`conjugate_gradient_solver` 在 15 轮 Krylov 子空间内给出近似解（[algo_utils.py:118-136](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/algo_utils.py#L118-L136)），噪声初始化防退化、阻尼保证正定可解。
- **诚实清单**：`quantile_huber_loss` 与 `tokenize_rewards` 在仓库内无任何调用点；TRPO 不写 Tracker（`training_info.jsonl` 缺更新侧行）；TRPO 代码两处假定 CUDA（[trpo.py:102](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L102)、[algo_utils.py:144](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/algo_utils.py#L144)）。
- **三个 `target_kl` 的语义必须分清**：`kl_div.target_kl`（KLController，u5-l2）、PPO 的 `alg.args.target_kl`（早停，u5-l3）、TRPO 的 `alg.args.target_kl`（信任域半径 \(\delta\)）——本讲引入的是第三个。

## 7. 下一步学习建议

- **u5-l5（NLPO）**：看动作掩码如何经 `MaskableDictRolloutBuffer` 流进训练——你将再次见到 1 维扁平 buffer 与 `wrap_onpolicy_alg`，而 NLPO 的 `train()` 是 PPO 的近亲；届时对照本讲 4.1 的「三算法只差一个 `train()`」会有新的体会。
- **u7-l2（自定义算法）**：本讲再次验证了「算法作者只需写 `train()`，rollout/奖励/日志全部由包装器代劳」——想实现自己的更新规则（比如给 A2C 加 advantage 归一化、给 TRPO 换线搜索判据），改动的面积极小。
- **回看 u4-l1**：`LMActorCriticPolicy` 契约是最小公倍数，TRPO 的 `get_distribution`/`predict_values` 是「编外方法」最典型的例子——这解释了为什么换算法可能间接限制可选的策略族。
- **延伸阅读**：TRPO 论文 <https://arxiv.org/abs/1502.05477>；Schulman 论文关于 `sub_sampling_factor` 的出处（[trpo.py:58-59](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L58-L59) 引用了页码）；A2C 论文 <https://arxiv.org/abs/1602.01783>（类 docstring 中标注，[a2c.py:19](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/a2c/a2c.py#L19)）。
