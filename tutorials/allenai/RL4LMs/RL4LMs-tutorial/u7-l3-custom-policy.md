# 二次开发：定制 LM Actor-Critic 策略

## 1. 本讲目标

学完本讲，你应该能够：

1. 说出策略层的全部扩展点——哪些方法可以在子类里安全覆盖、每个方法分别被谁在什么阶段调用。
2. 在**不破坏 rollout 契约**的前提下，把单层线性 value head 替换成自定义 critic 架构（如带 tanh 的两层 MLP），并理解 `PolicyOutput` / `EvaluateActionsOutput` 各字段对训练的意义。
3. 掌握「子类实现 → `PolicyRegistry.add` 注册 → YAML 指向新 id → 跑通训练」的完整闭环。
4. 了解 masked 策略变体（NLPO 使用）的扩展方式：改掩码语义、观测掩码模型同步，以及 causal 与 seq2seq 两族定制时的差异陷阱。

## 2. 前置知识

本讲是高级实践讲，建立在前几讲的认知之上，先快速回顾：

- **同源三网络**（u4-l2）：策略内部持有 policy（actor）、value + value head（critic）、冻结的 ref 三份独立模型。本讲要动手术的正是其中的 value head。
- **契约与数据类**（u4-l1）：`LMActorCriticPolicy` 用 8 个 `@abstractmethod` 规定必须实现的方法；`PolicyOutput`、`ValueOutput`、`RefPolicyOutput`、`EvaluateActionsOutput` 等 dataclass 定死了各方法的返回形状。算法层（PPO/A2C/TRPO/NLPO）只依赖这些签名，从不 import 具体模型类——这就是「换策略不动算法」的前提。
- **注册表**（u6-l2）：`PolicyRegistry` 是「字符串 id → 策略类」的字典，`build_alg` 用 `alg.policy.id` 查表拿类，把类连同 `policy_kwargs` 交给 SB3 算法构造器去实例化。自定义组件必须在 `OnPolicyTrainer` 构造**之前**注册。
- **两阶段调用**（u5-l1、u5-l3）：rollout 期在 `no_grad` 下逐步调用 `forward_policy` / `forward_value` / `get_log_probs_ref_model`（靠 KV 缓存增量前向）；train 期对每个 minibatch 调用 `evaluate_actions`（整段重算）。改策略时必须同时照顾这两个阶段。

本讲的新关键词：**钩子方法（hook）**——子类化时不必从零实现契约，只需覆盖具体族类中「先调父类、再替换局部」的扩展点。

## 3. 本讲源码地图

| 文件 | 本讲中的角色 |
| --- | --- |
| `rl4lms/envs/text_generation/policy/base_policy.py` | 抽象契约 + 输出数据类 + 基类 `__init__` 装配顺序 |
| `rl4lms/envs/text_generation/policy/causal_policy.py` | causal 族策略与其 masked 变体（主战场） |
| `rl4lms/envs/text_generation/policy/seq2seq_policy.py` | seq2seq 族策略与其 masked 变体（对比用） |
| `rl4lms/envs/text_generation/registry.py` | `PolicyRegistry`：注册自定义策略的入口 |
| `rl4lms/envs/text_generation/warm_start.py` | 存档 mixin——按属性名存取 `_value_head`，换头时的隐形契约 |
| `rl4lms/envs/text_generation/alg_wrappers.py` | rollout 期调用方（读侧视角） |
| `rl4lms/algorithms/ppo/ppo.py`、`rl4lms/algorithms/nlpo/nlpo.py` | train 期调用方（读侧视角） |
| `rl4lms/envs/text_generation/training_utils.py` | `build_alg` 如何把策略类交给算法 |
| `scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml`、`gpt2_nlpo.yml` | 实践用的合成任务配置 |

## 4. 核心概念与源码讲解

### 4.1 策略扩展点：先看清「谁在什么时候调用什么」

#### 4.1.1 概念说明

定制策略前必须回答一个问题：**我改的这个方法，运行时到底被谁调用？** RL4LMs 的策略层有两种扩展深度：

- **浅定制（本讲主线）**：子类化某个具体族类（如 `CausalLMActorCriticPolicy`），只覆盖需要的钩子——典型如 `_build_model_heads`（换 critic）或 `evaluate_actions`（改训练前向）。父类的其余逻辑原样复用。
- **深定制**：从 `LMActorCriticPolicy` 直接继承，实现全部 8 个抽象方法，接入一个全新模型族。除非引入新架构（如新的解码方式），否则不需要走到这一步。

浅定制的安全性完全来自「方法 → 调用方」的固定映射：只要覆盖后的方法**签名不变、返回的数据类不变**，调用方（rollout 包装器、算法 `train()`、存档 mixin）都察觉不到策略被换过。

#### 4.1.2 核心流程

策略方法按生命周期分四个阶段，每个阶段有固定的调用方：

| 阶段 | 方法 | 调用方 | 时机 |
| --- | --- | --- | --- |
| 构造期 | `_build_model_heads` | 基类 `__init__` | 策略实例化时（SB3 算法构造器内部） |
| rollout 期 | `get_inputs_for_generation`、`generate` | `alg_wrappers.py` 的 `generate_batch` | 每轮 rollout 开头整批生成 |
| rollout 期 | `forward_policy` / `forward_value` / `get_log_probs_ref_model` | `alg_wrappers.py` 的逐步回放 | 每个生成步，`no_grad`，靠 `past_model_kwargs` 链式传 KV 缓存 |
| train 期 | `evaluate_actions` | 各算法 `train()`（如 `ppo.py`） | 每个 minibatch、每个 epoch，重算 log-prob/value/entropy |
| train 期（编外） | `get_distribution` / `predict_values` | 仅 TRPO | causal 策略独有，契约之外的补丁方法 |
| 存档期 | `get_state_dict` / `load_from_dict` | warm start mixin + 训练器 | checkpoint 保存 / 断点续训 |
| 收尾期 | `get_language_model` | 训练器最终存模型 | 训练结束 |

还有一条**装配链**决定了你的子类如何被实例化：

```
YAML alg.policy.id
  → PolicyRegistry.get(id)            # 拿到类，不实例化
  → SB3 算法构造器(policy=cls, policy_kwargs=args)
  → cls(observation_space, action_space, lr_schedule, **policy_kwargs)
  → 基类 __init__：_build_model_heads → _setup_optimizer → _action_dist
```

#### 4.1.3 源码精读

**（1）基类 `__init__` 的装配顺序——换头之所以「免费」的原因。**

[base_policy.py:132-139](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L132-L139)：先调 `_build_model_heads(model_name)`（L135），再调 `_setup_optimizer`（L136），最后建动作分布（L137）。

[base_policy.py:141-162](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L141-L162)：`_setup_optimizer` 用 `list(self.named_parameters())`（L147）收集**当时已存在的全部参数**，按 `no_decay` 名单分组后建优化器。

这条顺序是本讲的命脉：**只要你在 `_build_model_heads` 里替换了某个头，新头的参数会在下一步被优化器自动收编**——不需要手动注册参数、不需要改任何算法代码。同理，masked 子类在 `super().__init__()` 之后把 `_action_dist` 换成 `MaskableCategoricalDistribution`（见 4.3.3），也依赖「`_action_dist` 在 heads 之后才创建」这一顺序。

**（2）8 个抽象方法构成的契约。**

[base_policy.py:268-367](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L268-L367)：`_build_model_heads`、`forward_policy`、`forward_value`、`evaluate_actions`、`get_log_probs_ref_model`、`get_policy_first_device`、`get_policy_type`、`get_inputs_for_generation`。每个方法的 docstring 都写明了调用阶段（如 `evaluate_actions` 的注释：「invoked for each mini-batch in rollout buffer during training iteration」）。浅定制时你覆盖的是**具体族类已实现的方法**，契约本身不用碰。

**（3）rollout 期的三个调用点。**

[alg_wrappers.py:158-159](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L158-L159)：`get_inputs_for_generation` 取生成种子、`policy.generate` 整批生成动作。

[alg_wrappers.py:193-230](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L193-L230)：在 `torch.no_grad()` 下依次调用 `forward_policy`（L193）、`forward_value`（L213）、`get_log_probs_ref_model`（L223），各自的 `past_model_kwargs` 由返回值带出、下一步再喂回去——这是 KV 缓存的链式传递。随后 [alg_wrappers.py:238-248](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L238-L248) 用 raw 与 ref 的 log-prob 之差算 KL 奖励并叠加进总奖励。**注意：这条链完全绕过 value head 与 ref 无关的部分，换 critic 不影响 KL。**

**（4）train 期的调用点与字段消费。**

[ppo.py:215-217](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L215-L217)：`evaluate_actions` 返回的 `EvaluateActionsOutput` 被拆成 `values, log_prob, entropy` 三个张量。它们在损失里的去向见 4.2.3。

**（5）`action_masks` 的按需传参——两族 forward 签名差异的调和器。**

[alg_wrappers.py:124-139](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L124-L139)：`get_policy_kwargs` 默认只组装 `obs/actions/past_model_kwargs`，**仅当 `action_mask is not None` 时才追加 `action_masks`**（L137-138）。PPO 等普通算法的 buffer 里没有掩码（恒为 None），masked 的 NLPO 才有。因此：非 masked 策略的 `forward_policy` **不能**把 `action_masks` 设为必填参数；masked 策略则把它设为默认 None 的可选参数，两处调用都兼容。这是你给 masked 策略改签名时的红线。

**（6）装配链上「类如何变成实例」。**

[training_utils.py:105-114](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L105-L114)：`PolicyRegistry.get(policy_config["id"])` 取类（L106），`policy_args` 注入 warm start 的 `state_dict`（L110），然后 `"policy": policy_cls` + `"policy_kwargs": policy_args`（L112-114）交给 SB3 算法构造器。所以如果你覆盖 `__init__`，签名必须继续接受 SB3 位置参数 `(observation_space, action_space, lr_schedule)` 加 kwargs。

#### 4.1.4 代码实践（源码阅读型：亲手建一张调用地图）

1. **实践目标**：用检索工具验证上表的「方法 → 调用方」映射，建立改任何钩子前的第一反应——先问「谁调用我」。
2. **操作步骤**：

   ```bash
   # 在仓库根目录执行（示例命令，需本地执行）
   grep -rn "evaluate_actions(" rl4lms/ --include="*.py"
   grep -rn "forward_value(\|forward_policy(\|get_log_probs_ref_model(" rl4lms/ --include="*.py"
   grep -rn "update_mask_model()" rl4lms/ --include="*.py"
   ```

3. **需要观察的现象**：`evaluate_actions` 的调用只出现在算法文件（`ppo.py`、`a2c.py`、`trpo.py`、`nlpo.py`）的 `train()` 里；三个前向方法的调用集中在 `alg_wrappers.py`；`update_mask_model()` 只被 `nlpo.py` 调用。
4. **预期结果**：你会得到与 4.1.2 表格一致的映射，且发现除 `get_distribution` / `predict_values`（TRPO 专用，仅 causal 实现）外，没有任何方法存在两处以上业务调用——这正是「覆盖钩子不炸全局」的结构性保证。
5. 以上结论基于静态检索，**已核对当前 HEAD 源码**；你本地的输出行号可能因版本而异。

#### 4.1.5 小练习与答案

**练习 1**：为什么 `_setup_optimizer` 必须在 `_build_model_heads` **之后**调用？如果顺序反过来，子类换头后会发生什么？

**答案**：优化器在 L147 用 `named_parameters()` 收集「当时已注册」的参数。若先建优化器，子类在 `_build_model_heads` 里替换的新头参数将不在优化器参数组里——critic 永远不会被训练，`value_loss` 不下降，且没有任何报错。当前顺序保证新头参数自动进优化器。

**练习 2**：如果给非 masked 的 `CausalLMActorCriticPolicy.forward_policy` 增加一个**必填**的 `action_masks` 参数，用 `gpt2_ppo.yml` 跑 PPO 会发生什么？

**答案**：rollout 时 `get_policy_kwargs` 只在 `action_mask is not None` 才传 `action_masks`（[alg_wrappers.py:137-138](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L137-L138)），PPO 路径下恒为 None，因此 `forward_policy` 收不到该参数，直接 `TypeError`。正确做法是像 masked 变体一样设默认值 `action_masks: torch.Tensor = None`。

**练习 3**：`get_distribution` 和 `predict_values` 不在 8 个抽象方法里，却存在于 causal 策略中，这说明什么？

**答案**：契约只是「最小公倍数」。TRPO 需要 `get_distribution`（构造完整分布做自然梯度）与 `predict_values`，但只有 causal 策略实现了它们（[causal_policy.py:281-312](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L281-L312)），所以 TRPO 当前只能搭配因果 LM（u5-l4 已述）。给自定义策略补充这类「编外方法」时，要意识到可用算法范围会随之收窄。

### 4.2 critic 架构定制：把 value head 换成两层 MLP

#### 4.2.1 概念说明

当前 critic 的结构极其简单：取 value 模型**最后位置**的隐藏状态（\( (B, H) \)，\( H \) 为隐藏维度，如 GPT-2 的 768），过一个**无偏置的单层线性映射**到 \( (B, 1) \)，得到状态价值估计 \( V(s) \)。

为什么要换头？线性头假设「隐藏状态与回报之间是线性关系」，而 GAE 目标（returns）是打折奖励和，映射可能非线性。一个带 `tanh` 的两层 MLP 给 critic 更多拟合容量，预期能降 `value_loss`、提高 `explained_variance`——**这是待本地验证的假设**，本讲的实践任务就是检验它。

定制 critic 属于最安全的扩展：value head 只被 `forward_value`（rollout 期）与 `evaluate_actions`（train 期）触碰，KL 通道（ref 模型）与采样通道（policy 模型）都不经过它。

#### 4.2.2 核心流程

value 的两条消费路径：

```
rollout 期：forward_value → values → 进 buffer（参与 GAE 计算 returns，并作为 old_values 留档）
train 期：  evaluate_actions → values'（新参数下重算）
            → value_loss = MSE(returns, values')
            → loss = policy_loss + ent_coef×entropy_loss + vf_coef×value_loss
```

替换 value head 的标准动作（伪代码）：

```
子类._build_model_heads(model_name):
    super()._build_model_heads(model_name)     # 建三份模型 + 原线性头
    self._value_head = MLP(hidden_size → hidden_size/2 → 1)   # 原地替换
    （有 CUDA 时把新头 .to(self.device)）
```

关键约束清单（后面源码精读逐一解释）：

1. **保留属性名 `_value_head`**——warm start mixin 与 `to()` 都按名字访问它。
2. **输出形状必须是 \( (B, 1) \)**——PPO 会 flatten 后与 returns 做 MSE。
3. 在 `super()._build_model_heads` **之后**替换——保证新参数进优化器（见 4.1.3）。
4. **不要碰** `_policy_model` / `_ref_model` / `generate` / `forward_policy`。

#### 4.2.3 源码精读

**（1）线性头的出生地。**

[causal_policy.py:68-79](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L68-L79)：`_build_model_heads` 依序构建 policy 模型（L69）、打 generate 补丁（L70-72）、value 模型（L74）、ref 深拷贝（L75），最后 `self._value_head = nn.Linear(config.hidden_size, 1, bias=False)`（L77-79）。这是我们要替换的唯一一行。[causal_policy.py:82-94](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L82-L94) 的并行分支包在 `torch.cuda.is_available()` 里——CPU 环境整段跳过，value head 保持普通 `nn.Module`，这让 CPU 实践完全不受 DataParallel 干扰（GPU 上的设备问题见实践步骤的注意事项）。

**（2）头的消费地：rollout 期。**

[causal_policy.py:168-206](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L168-L206)：`forward_value` 前向 value 模型后，取最后隐藏层最后位置 `output.hidden_states[-1][:, -1, :]`（L190），送入 `self._value_head.forward(...)`（L191）。注意 L190 有 `.to(self.device)`——**隐藏张量已被搬到策略设备，若你的新头还在 CPU 上，GPU 环境会直接设备不匹配报错**。

**（3）头的消费地：train 期与 `EvaluateActionsOutput` 的字段意义。**

[causal_policy.py:208-220](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L208-L220)：`evaluate_actions` = `forward_policy` + `forward_value` 的组合，产出 `EvaluateActionsOutput`。三个字段在 PPO 中的意义（对照 [ppo.py:215-267](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L215-L267)）：

| 字段 | 训练中的用途 | 损失项 |
| --- | --- | --- |
| `log_prob` | 与 buffer 里的 `old_log_prob` 相减得 `ratio`（L226），进 clipped surrogate | 策略损失 |
| `values` | flatten（L218）后与 GAE returns 做 MSE（L255） | 值损失 ×`vf_coef` |
| `entropy` | 取均值鼓励探索（L259-263） | 熵正则 ×`ent_coef` |

**换 critic 只影响第二行**。`value_loss` 与 `explained_variance`（[ppo.py:298-299](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L298-L299)）就是你观察换头效果的两个仪表盘，日志键为 `ppo/value_loss`、`ppo/explained_variance`（[ppo.py:319-324](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L319-L324)），写入 `training_info.jsonl`。

**（4）隐形契约一：warm start mixin 按属性名存取。**

[warm_start.py:26-41](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py#L26-L41)：`ActorCriticWarmStartMixin` 的 `get_state_dict` / `load_from_dict` 通过 `self._value_head.state_dict()` 与 `self._value_head.load_state_dict(...)` 存取 critic（L31、L40）。只要新头仍叫 `_value_head` 且是 `nn.Module`，`nn.Sequential` 的 state_dict 照样工作，断点续训零改动。反之，若你改名为 `_critic`，checkpoint 里将永远缺失 critic 状态且不报错——静默丢失。

**（5）隐形契约二：`to()` 按属性名搬设备。**

[causal_policy.py:274-279](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L274-L279)：model parallel 模式下 `to()` 只搬运 `_value_head`。同样依赖属性名。

**（6）`PolicyOutput` 双通道回顾（换头时不能误伤的东西）。**

[causal_policy.py:158-164](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L158-L164)：非 masked 的 `forward_policy` 里 `raw_log_probs` 与 `log_probs` 填同一个值。KL 奖励用 raw 通道、PPO ratio 用 processed 通道（u4-l4、u5-l1 已述）——换 critic 与这条通道无关，但如果你顺手改了 `forward_policy`，必须维持两个通道的语义。

#### 4.2.4 代码实践（本讲核心任务：MLP value head + 注册 + 跑 5 个 iter）

1. **实践目标**：把 GPT-2 策略的线性 value head 换成 `Linear → tanh → Linear` 的两层 MLP，走完注册闭环，跑通 5 个迭代并对比 `value_loss`。

2. **操作步骤**：

   **步骤 A：写策略子类与注册模块**（示例代码，非项目原有代码）。在仓库根目录新建 `my_policies.py`：

   ```python
   # my_policies.py —— 示例代码：自定义 critic 架构并注册
   import torch
   import torch.nn as nn
   from rl4lms.envs.text_generation.policy.causal_policy import (
       CausalLMActorCriticPolicy,
   )
   from rl4lms.envs.text_generation.registry import PolicyRegistry


   class MLPCausalLMActorCriticPolicy(CausalLMActorCriticPolicy):
       """把单层线性 value head 换成带 tanh 的两层 MLP。"""

       def _build_model_heads(self, model_name: str):
           # 1. 父类逻辑：建 policy/value/ref 三份模型 + 原线性头 + 并行处理
           super()._build_model_heads(model_name)
           # 2. 原地替换 value head（属性名必须保持 _value_head）
           hidden_size = self._value_model.config.hidden_size
           self._value_head = nn.Sequential(
               nn.Linear(hidden_size, hidden_size // 2),
               nn.Tanh(),
               nn.Linear(hidden_size // 2, 1, bias=False),
           )
           # 3. 与父类保持设备一致（CPU 上这一步是幂等的）
           if torch.cuda.is_available():
               self._value_head = self._value_head.to(self.device)


   # 注册必须发生在 OnPolicyTrainer 构造之前（u6-l2 的纪律）
   PolicyRegistry.add("mlp_causal_policy", MLPCausalLMActorCriticPolicy)
   ```

   为什么这样写是安全的，逐条对照 4.2.2 的约束清单：`super()` 先行→原三份模型与 generate 补丁全部保留；替换发生在 `_setup_optimizer` 之前→MLP 参数自动进优化器；属性名不变→warm start 与 `to()` 正常；输出 `..., 1)`→形状契约满足。

   **步骤 B：写自定义 runner**（示例代码）。注册发生在 import 时，所以不能再用原生入口脚本，需要一个先 import 再装配的 runner `run_my_policy.py`：

   ```python
   # run_my_policy.py —— 示例代码
   import yaml
   from rl4lms.envs.text_generation.logging_utils import Tracker
   from rl4lms.envs.text_generation.training_utils import OnPolicyTrainer

   import my_policies  # 关键：import 即注册，必须先于 Trainer 构造


   def main(config_path: str, base_path: str):
       with open(config_path) as fp:
           config = yaml.safe_load(fp)
       # 快速验证：5 个迭代 + 指向自定义策略
       config["train_evaluation"]["n_iters"] = 5
       config["alg"]["policy"]["id"] = "mlp_causal_policy"
       tracker = Tracker(base_path, config, "rl4lms_tutorial",
                         "mlp_value_head", None, False)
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
       import sys
       main(sys.argv[1], sys.argv[2])
   ```

   装配参数名与原生入口 [train_text_generation.py:46-54](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py#L46-L54) 完全一致，只是把 `alg.policy.id` 换成了自定义 id。

   **步骤 C：运行**（示例命令，需本地执行）：

   ```bash
   python run_my_policy.py \
     scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml \
     ./rl_exps
   ```

   配置无需改动：`gpt2_ppo.yml` 的 policy 块（[gpt2_ppo.yml:37-44](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L37-L44)）里 `model_name: gpt2`、`generation_kwargs` 等 args 会原样传给你的子类 `__init__`（继承自父类，签名不变）。

3. **需要观察的现象**：

   - 训练正常跑完 5 个迭代，无 shape / device 报错——这是「契约未破坏」的直接证据。
   - 打开结果目录 `./rl_exps/rl4lms_tutorial/mlp_value_head/` 下的 `training_info.jsonl`，找到键 `ppo/value_loss` 与 `ppo/explained_variance`。
   - `rollout_info.jsonl` 的 `ep_rew` 曲线应与基线量级相当（换 critic 不应改变任务奖励的上升形态）。

4. **预期结果**：

   - `value_loss` 正常数值化（不是 NaN/inf），且逐迭代有波动——MLP 头在真实参与训练。
   - 与基线（不改 policy id、其余相同、换一个 experiment_name 再跑 5 iter）相比，MLP 版的 `value_loss` 是否更低、`explained_variance` 是否更高，属于**待本地验证**的实验结论：合成任务的回报分布简单，线性头可能已经够用，差距未必显著。请如实记录你观察到的数值，而不是预期中的数值。

5. **GPU 注意事项**：`apply_model_parallel: True` 写在配置里，但整个并行分支包在 `torch.cuda.is_available()` 中（[causal_policy.py:82](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L82)），CPU 上会被跳过；单 GPU 上若想完全复刻父类的 DataParallel 行为，可照 [causal_policy.py:88-94](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L88-L94) 包装新头，本实践在单卡/CPU 下不需要。

#### 4.2.5 小练习与答案

**练习 1**：把新头命名为 `self._critic_mlp` 会造成什么后果？

**答案**：训练一切正常——这正是危险之处。但 [warm_start.py:31](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py#L31) 保存的是 `self._value_head.state_dict()`，断点续训时 checkpoint 将不含 MLP 参数，恢复后 critic 回到随机初始化，`value_loss` 突然飙升。属于「静默丢档」类 bug。

**练习 2**：如果 MLP 最后一层输出 `(B, 2)`（比如误写 `nn.Linear(hidden // 2, 2)`），在哪一行炸、怎么炸？

**答案**：rollout 期不炸——`forward_value` 只是把 `(B, 2)` 存进 buffer。到 [ppo.py:218](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L218) flatten 成 `(2B,)`，在 L255 与 returns（`(B,)`）做 MSE 时张量形状不匹配报错（或广播出错误梯度的形状错误）。结论：形状契约靠调用方消费时才暴露，验证必须在真实训练里做。

**练习 3**：上一实验（线性头）的 checkpoint，能直接 warm start 到 MLP 头的新实验里吗？

**答案**：不能。线性头 state_dict 的键是 `weight`，`nn.Sequential` 的键是 `0.weight`、`2.weight`，`load_state_dict` 会因键不匹配直接抛错。warm start 是按实验目录（base_path/project/experiment）寻址的，新实验请用新 experiment_name 从零开始；同一实验内部续训（同一种头）才兼容。

### 4.3 masked 策略扩展：在 NLPO 变体上动手术

#### 4.3.1 概念说明

NLPO 用的 masked 策略（[registry.py:189-190](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L189-L190) 的两个 `maskable_*` id）在普通策略之上多了三样东西（u5-l5 已建立全景）：

- 一份**只读 mask 模型** + `MaskLogitsProcessor`（采样期把非法 logits 置 `-inf`）；
- `MaskableCategoricalDistribution`（训练期把非法概率置 0 重建分布）；
- 一个**周期性同步机制** `update_mask_model`（把 mask 模型刷新为当前策略的拷贝）。

本讲关心的是它的**扩展面**：换掩码语义（覆盖 `_get_action_masks`）、观测/干预掩码同步（覆盖 `update_mask_model`），以及保持双通道 log-prob 语义（改 `forward_policy` 时的红线）。

#### 4.3.2 核心流程

masked 策略的一次 rollout 中，掩码的产生与消费路径：

```
generate(): logits_processor 用 mask 模型把 processed logits 置 -inf
        → 从 processed logits 反推 action_masks（~isneginf）随 GenerationOutputs 返回
rollout:  action_masks 随转移进 MaskableDictRolloutBuffer
train():  evaluate_actions(obs, actions, action_masks)
        → forward_policy 里先算 raw_log_probs（掩码前）→ apply_masking → 再算 log_probs/entropy（掩码后）
```

两条扩展红线：

1. **raw 通道必须在 `apply_masking` 之前计算**——KL 奖励走 raw 与 ref 相减，必须与掩码解耦；
2. **`action_masks` 参数必须有默认值 None**——兼容 4.1.3（5）的按需传参。

掩码模型同步由算法层驱动：NLPO 每轮 `learn()` 内部计数，`iteration % target_update_iterations == 0` 时调用 `policy.update_mask_model()`。

#### 4.3.3 源码精读

**（1）masked 子类的构造：参数在 `super()` 之前落位。**

[causal_policy.py:317-358](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L317-L358)：`MaskedCausalLMActorCriticPolicy.__init__` 先把 `min_tokens_to_keep`、`mask_type`、`top_mask`（`-1` 退化为全词表，L338）、`target_update_iterations` 存到 `self`（L336-339），**再调 `super().__init__`**——因为父类构造链里的 `_build_model_heads` 会读取 `self.mask_type` 决定 mask 模型来源。随后 L355-357 把 `_action_dist` 换成 `MaskableCategoricalDistribution`，并另建 `_ref_action_dist` / `_mask_action_dist`。你若给 masked 策略加新的构造参数，必须遵守同样的「先落位、后 super」顺序。

**（2）masked 版 `_build_model_heads`：在父类之上加挂件。**

[causal_policy.py:360-384](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L360-L384)：先 `super()._build_model_heads(model_name)`（L361，三份模型照旧），再按 `mask_type` 是否含 `"learned"` 决定 mask 模型是 policy 的深拷贝还是直接复用 ref（L362-365），最后建 `MaskLogitsProcessorCasualLM`（L376-384）。注意 4.2 的换头手术在这里同样适用——`super()._build_model_heads` 之后替换 `_value_head` 即可，masked 逻辑不受影响。

**（3）掩码语义的核心：`_get_action_masks`。**

[causal_policy.py:386-417](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L386-L417)：用 mask 模型前向取 next-token 概率（L398-404），`torch.topk` 取前 `top_mask` 个（L405-407），scatter 成 0/1 掩码（L408），特殊 token 恒置合法（L410-413）。**想换掩码语义（如取 mask 模型与 policy 模型 top-k 的并集、加任务特定的禁用词表），覆盖这个方法即可**——调用方只有两处且都是「掩码缺失时兜底」：masked `forward_policy` 的 L451 与采样期 logits 处理器内部。

**（4）双通道红线在代码里的位置。**

[causal_policy.py:419-475](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L419-L475)：masked `forward_policy` 先构造分布、算 `raw_logprobs = dist.log_prob(actions)`（L448，**掩码前**），然后 `dist.apply_masking(action_masks)`（L453），再算掩码后的 `entropy`（L454）与 `log_prob`（L457）。覆盖此方法时若把 L448 挪到 L453 之后，KL 奖励就被掩码污染，`ep_kl_rew` 会异常。`action_masks` 默认 None（L423）保证了非 NLPO 路径不会传参炸裂。

**（5）masked 版 `evaluate_actions`：多一个入参。**

[causal_policy.py:477-491](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L477-L491)：签名比非 masked 版多 `action_masks`（[causal_policy.py:208](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L208) 对比），NLPO 的 `train()` 从 buffer 取掩码传入。这是「masked 与非 masked 不能混配算法」的根源：NLPO 的 `train()` 按 masked 签名调用。

**（6）掩码同步：`update_mask_model` 与它的调用方。**

[causal_policy.py:604-605](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L604-L605)：`update_mask_model` 只有一行——`deepcopy(self._policy_model).eval()`。调用方在 [nlpo.py:489-494](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/nlpo/nlpo.py#L489-L494)：每次 `learn()` 自增 `iteration`，整除 `target_update_iterations` 时同步。想观测或干预同步（打印日志、加 EMA 平滑、同步前评估掩码质量），覆盖 `update_mask_model` 是唯一挂点。

**（7）seq2seq masked 变体的两处差异陷阱。**

- **`_get_action_masks` 签名不同**：causal 版收 `(input_ids, attention_mask)`（[causal_policy.py:386-388](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L386-L388)），seq2seq 版收 `(model_inputs, decoder_attn_mask)`（[seq2seq_policy.py:511-517](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/seq2seq_policy.py#L511-L517)）。原因：seq2seq 的掩码模型需要编码器输出，调用前必须先经 `prepare_inputs_for_generation` 组装好输入（[seq2seq_policy.py:463-464](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/seq2seq_policy.py#L463-L464)）。**把 causal 的掩码逻辑移植到 seq2seq（或反向）时，这是最容易踩的坑。**
- **masked `_build_model_heads` 的并行分支不对称**：causal 版对 mask 模型有 model parallel 与 DataParallel 两条路（[causal_policy.py:367-374](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L367-L374)），seq2seq 版只处理 model parallel（[seq2seq_policy.py:398-403](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/seq2seq_policy.py#L398-L403)）。多卡环境自定义 seq2seq masked 策略时要留意这个差异。

两族共用的扩展套路不变：`update_mask_model` 在 seq2seq 变体里同样是单行 deepcopy（[seq2seq_policy.py:647-648](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/seq2seq_policy.py#L647-L648)）。

#### 4.3.4 代码实践（观测掩码同步：给 `update_mask_model` 加探针）

1. **实践目标**：确认掩码模型的同步时机真的受 `target_update_iterations` 控制，并掌握「覆盖钩子加日志」这一最常用的二次开发手法。

2. **操作步骤**（示例代码与命令，需本地执行）：

   在 `my_policies.py` 中追加：

   ```python
   from rl4lms.envs.text_generation.policy.causal_policy import (
       MaskedCausalLMActorCriticPolicy,
   )


   class ProbedMaskedCausalLMActorCriticPolicy(MaskedCausalLMActorCriticPolicy):
       """在掩码同步时打印探针日志（示例代码）。"""

       def update_mask_model(self):
           print(f"[probe] 同步 mask model：policy 参数将被深拷贝")
           super().update_mask_model()


   PolicyRegistry.add("probed_maskable_causal_policy",
                      ProbedMaskedCausalLMActorCriticPolicy)
   ```

   复制 `gpt2_nlpo.yml` 为 `gpt2_nlpo_probe.yml`，修改三处：`policy.id` 改为 `probed_maskable_causal_policy`；`target_update_iterations: 100`（[gpt2_nlpo.yml:46](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_nlpo.yml#L46)）改为 `1`；`n_iters: 200` 改为 `2`。CPU 太慢可再把 `n_envs` 降到 2、`n_steps` 降到 32（保持 `n_envs × n_steps = 64` 能被 `batch_size: 64` 整除）。用与 4.2.4 相同的 runner 方式（import `my_policies` 后装配）运行。

3. **需要观察的现象**：stdout 中每轮 `learn()` 出现一次 `[probe] 同步 mask model`；`rollout_info.jsonl` 正常产出。
4. **预期结果**：`target_update_iterations: 1` 时每个训练迭代同步一次（共 2 条探针日志）；改回 `100` 再跑则一次都不出现——因为 2 个迭代走不到第 100 轮。这验证了 [nlpo.py:493-494](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/nlpo/nlpo.py#L493-L494) 的整除触发逻辑与策略钩子的挂点位置。具体打印条数**待本地验证**。
5. 注意：探针用 `print` 即可；若想进 wandb/jsonl，需要走 tracker，本实践不展开。

#### 4.3.5 小练习与答案

**练习 1**：把 causal 版 `_get_action_masks` 的自定义实现直接复制到 seq2seq masked 子类里，第一行就会出什么问题？

**答案**：签名不匹配。causal 版期望 `(input_ids, attention_mask)` 并在内部自行组装模型输入，seq2seq 调用方传的是 `(model_inputs, decoder_attn_mask)`（[seq2seq_policy.py:463-464](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/seq2seq_policy.py#L463-L464)）——mask 模型需要编码器输出，输入必须已完成编码器侧准备。移植时要以调用方传参为准重写。

**练习 2**：masked 策略里，为什么 `raw_log_probs`（KL 通道）不允许受掩码影响，而 `log_probs`（ratio 通道）必须受掩码影响？

**答案**：KL 奖衡量的是「当前策略与冻结 ref 在同一动作上的概率比」，掩码是训练时的动作空间收缩技巧；若 raw 通道被掩码污染，`ep_kl_rew` 反映的不再是真实的策略漂移。而 PPO ratio 若不用掩码后的分布重算，首轮 ratio 就不等于 1（采样来自掩码分布，log-prob 却来自全分布），会立刻产生错误的策略梯度。

**练习 3**：`update_mask_model` 为什么是 `deepcopy(self._policy_model)` 而不是直接 `self._mask_model = self._policy_model`？

**答案**：直接赋引用会让 mask 模型与 policy 模型共享参数——策略每次梯度更新都即时改变掩码边界，`target_update_iterations` 的「周期同步」语义失效，且 mask 模型应处于 `eval()`、不被训练图污染。deepcopy 制造快照，把「掩码边界刷新」变成离散、可控的事件（u5-l5 的设计动机）。

## 5. 综合实践

把 4.2 的换头手术做成一个完整、可交付的小实验，并补上两个 4.2 未覆盖的验证维度：**基线对比**与**断点续训兼容性**。

**任务：MLP critic 的完整验收实验。**

1. **基线跑**：用原生 `gpt2_ppo.yml`（policy id 保持 `causal_lm_actor_critic_policy`，`n_iters` 改 5）以 experiment_name `linear_value_head` 跑一次。
2. **实验跑**：按 4.2.4 跑 `mlp_value_head`，除 policy id 外配置完全一致。
3. **对比曲线**：从两个实验目录的 `training_info.jsonl` 提取 `ppo/value_loss` 与 `ppo/explained_variance`，逐迭代并列成表。验收标准（按优先级）：
   - 无 shape/device/NaN 错误（契约层面通过）；
   - 两个实验的 `ep_rew` 量级相当（换 critic 未破坏训练主线）;
   - `value_loss` / `explained_variance` 的相对优劣——如实记录，允许结论是「无显著差异」。
4. **断点续训验证**（检验 4.2.3 的隐形契约一）：把实验配置的 `save_every` 改为 2 再跑；然后在 `my_policies.py` 的子类里覆盖两个存档钩子打印指纹（示例代码）：

   ```python
   def get_state_dict(self):
       state_dict = super().get_state_dict()
       head = state_dict["value_head"]
       first_key = sorted(head.keys())[0]
       print(f"[probe] 保存 value_head，首键 {first_key}，"
             f"参数量和 {sum(v.sum().item() for v in head.values()):.4f}")
       return state_dict

   def load_from_dict(self, state_dict=None):
       super().load_from_dict(state_dict)
       if state_dict is not None:
           head = state_dict["value_head"]
           print(f"[probe] 恢复 value_head，"
                 f"参数量和 {sum(v.sum().item() for v in head.values()):.4f}")
   ```

   训练中途 `Ctrl-C`，同 experiment_name 重启：日志应出现 `Model checkpoint found - Warm starting`（[warm_start.py:120](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py#L120)），且「恢复」指纹与最后一次「保存」指纹一致——证明 MLP 头的参数被完整存取，而非静默丢失。注意 u6-l3 的已知行为：重启会重复训练断点迭代（off-by-one），且 `torch.load` 硬编码 CUDA（[warm_start.py:118-119](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py#L118-L119)），无 GPU 时会静默降级为冷启动，此步需在有 CUDA 的环境验证。
5. **产出**：一张三列表（iter、linear 头 value_loss、MLP 头 value_loss）+ 一段 200 字结论 + 探针日志截图/摘录。整组实验约 10 个迭代的训练量，CPU 可完成（慢），GPU 更佳。

## 6. 本讲小结

- **策略层的扩展点是一张「方法 → 调用方」固定映射**：rollout 期三路前向由 `alg_wrappers.py` 在 `no_grad` 下调用，train 期 `evaluate_actions` 由各算法 `train()` 调用，存档由 mixin 按属性名存取；覆盖任何钩子前先确认调用方与签名。
- **基类 `__init__` 的顺序（heads → optimizer → dist）是换头「免费」的根源**：在 `_build_model_heads` 里替换的头，其参数自动被 `_setup_optimizer` 收编，无需改算法代码。
- **换 critic 的契约清单**：保留属性名 `_value_head`（warm start 与 `to()` 按名访问）、输出形状 `(B, 1)`（PPO flatten 后与 returns 做 MSE）、只动 `forward_value` / `evaluate_actions` 触碰的那一份，KL 与采样通道零影响。
- **注册闭环**：子类 + `PolicyRegistry.add`（先于 Trainer 构造）+ 自定义 runner（import 即注册）+ YAML/配置指向新 id——四步走完，算法层对策略的替换毫无感知。
- **masked 变体的扩展面**：`_get_action_masks` 换掩码语义、`update_mask_model` 观测/干预同步、`forward_policy` 里「raw 先于掩码」的双通道顺序是红线；causal 与 seq2seq 在掩码函数签名、并行分支上的不对称是跨族移植的主要陷阱。
- **验证习惯**：契约是否破坏要在真实训练里验证（shape 错误在消费端才暴露），断点续训兼容性要用指纹对比验证（静默丢档不报错）。

## 7. 下一步学习建议

- **下一讲 u7-l4（并行与显存优化）**：本讲刻意绕开了 `_build_model_heads` 里的 model parallel / DataParallel 分支，下一讲正面拆解 `is_parallelizable` 判断、`parallelize()` 与 DataParallel 的取舍——你的自定义策略在多卡环境必须补上这一课。
- **若走算法方向**：结合 u7-l2 的 MyPPO，把「换 critic（本讲）」与「换更新规则（u7-l2）」叠加，体会两层扩展点互不干扰的设计；也可阅读 [ppo.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py) 中 `explained_variance` 的计算，思考更强 critic 对 GAE 的反哺路径。
- **收官预演 u7-l6**：本讲结束後，你已经动过「策略层」这一框架的第三层（此前动过算法层与组件层），可以在架构复盘时默画「YAML → 注册表 → build_alg → 策略/算法 → rollout → train → 存档」全链路，并评估你的每个二次开发各落在哪一层。
- **延伸阅读**：`stable_baselines3.common.policies.BasePolicy`（策略子类的 SB3 侧契约）、`torch.nn.DataParallel` 的 gather 语义（理解 value head 为何要单独搬设备）。
