# 策略的公共契约：LMActorCriticPolicy

> 本讲是第 4 单元「LM Actor-Critic 策略」的第一讲。前三单元里，"策略"一直是个黑盒：环境把 token 当动作收下（u2-l2），奖励函数对转移打分（u3-l1），但**每一步到底是谁、以什么接口给出动作**始终没有展开。本讲打开这个黑盒的第一层：不看某个具体策略怎么算，而是看**所有策略都必须遵守的契约**——`rl4lms/envs/text_generation/policy/base_policy.py` 里的 `LMActorCriticPolicy` 基类。

## 1. 本讲目标

学完本讲你应该能：

1. 不看源码列出 `LMActorCriticPolicy` 的 **8 个抽象方法**，并指出每个方法分别被 **rollout 阶段**、**train 阶段**还是**构造期**调用；
2. 解释"actor 与 critic 共用一个 LM"在 RL4LMs 中的确切含义（同源三网络设计：policy / value+value head / 冻结 ref），并定位对应源码；
3. 说出 `PolicyRegistry` 从新 `policy/` 包导入的 **四个策略类**及其注册 id；
4. 解释旧版单文件 `policy.py` 与新 `policy/` 包的关系——为什么旧文件还留在仓库里、却在运行时永远不可达。

## 2. 前置知识

- **Actor-Critic 直觉**：RL 里"策略"常拆成两个角色——actor（演员）根据状态输出动作分布，critic（评论家）给状态估一个价值标量 \( V(s) \)，训练时两者配合。在 RL4LMs 中，actor 就是**整个语言模型**（动作 = 从词表选一个 token，见 u2-l2），critic 是同一个 LM 骨干外接一个输出标量的"价值头"。
- **抽象基类与 `@abstractmethod`**：Python 里给方法加上 `@abstractmethod` 装饰器后，这个类就成了"契约"——任何子类若不实现全部抽象方法，**实例化时**就会被解释器拦截，抛出 `TypeError`。注意：拦截发生在 metaclass（`ABCMeta`）层面，而不是运行到方法体内那句 `raise NotImplementedError` 时——这个区别是本讲代码实践的核心观察点。
- **`@dataclass`**：Python 的数据类装饰器，自动生成 `__init__`、`__repr__` 等，本质是"带字段名的元组"，用来定义接口的返回值形状。
- **参考模型与 KL**：u3-l1 已讲到，RL4LMs 在任务奖励之外叠加 KL 惩罚防止模型跑偏；KL 需要一个**冻结的参考模型**的逐步 log-prob，所以策略类里其实藏着三份模型。
- **stable-baselines3（SB3）**：RL4LMs 的训练循环借用了 SB3 的 `OnPolicyAlgorithm` 体系，因此策略基类的父类是 SB3 的 `BasePolicy`（一个 `nn.Module + ABC`）。

## 3. 本讲源码地图

| 文件 | 角色 | 本讲怎么用 |
|---|---|---|
| `rl4lms/envs/text_generation/policy/base_policy.py`（367 行） | **主战场**：契约本体——8 个抽象方法 + 6 个输出数据类 + 1 个共享的 `generate()` | 精读 |
| `rl4lms/envs/text_generation/policy/causal_policy.py` | 契约的 causal 实现（GPT-2 族） | 只看类结构与 `_build_model_heads`，细节留 u4-l2 |
| `rl4lms/envs/text_generation/policy/seq2seq_policy.py` | 契约的 seq2seq 实现（T5 族） | 只看类名，细节留 u4-l3 |
| `rl4lms/envs/text_generation/policy.py`（1155 行） | 旧版单文件实现，**已被 `policy/` 包遮蔽** | 对照阅读，讲清来龙去脉 |
| `rl4lms/envs/text_generation/registry.py` | `PolicyRegistry`：id → 策略类 | 精读导入与注册表 |
| `rl4lms/envs/text_generation/alg_wrappers.py` | **rollout 阶段的调用方** | 只看 `generate_batch` 里的调用点，细节留 u5-l1 |
| `rl4lms/algorithms/ppo/ppo.py`、`a2c/a2c.py`、`nlpo/nlpo.py` | **train 阶段的调用方** | 只看 `evaluate_actions` 调用行 |
| `rl4lms/envs/text_generation/training_utils.py` | `build_alg`：YAML → 策略类的装配链 | 精读 105-114 行 |

## 4. 核心概念与源码讲解

### 4.1 抽象方法清单：八个必须实现的钩子与它们的调用方

#### 4.1.1 概念说明

**契约解决什么问题？** RL4LMs 的架构分两层：SB3 的算法（PPO/A2C/TRPO/NLPO）负责"怎么更新参数"，策略负责"怎么算前向"。算法代码不关心你用的是 GPT-2 还是 T5、是单卡还是模型并行——它只依赖一组**固定签名的方法**。只要你的类实现了这些方法，任何算法都能驱动它；反过来，换一个算法不需要动策略一行代码。这就是 [rl4lms/envs/text_generation/policy/base_policy.py:102-367](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L102-L367) 中 `LMActorCriticPolicy` 的存在意义：它把"策略"这个词翻译成一张精确到签名的方法清单。

**两类调用方，两个阶段。** 为什么契约方法天然分成两组？因为 RL 训练有两个性质完全不同的阶段：

- **rollout（采样）阶段**：模型用**当前参数**逐 token 生成。这一阶段不需要梯度（`torch.no_grad()`），但每步只前进一个 token，于是需要 **KV 缓存**（`past_model_kwargs`）做增量前向——第一步喂完整输入，之后每步只喂新 token。此阶段的调用方是 `alg_wrappers.py` 的 `generate_batch`。
- **train（更新）阶段**：参数已被更新过若干次，需要在新参数下**重新**前向同一批 `(obs, action)`，带梯度地算出 log-prob、价值与熵，供 PPO 的 ratio、价值损失与熵正则使用。此阶段的调用方是各算法的 `train()`。

rollout 存进 buffer 的 log-prob/value 是"旧值"，train 重算的是"新值"，两者必须来自两次独立前向——这就是为什么 `forward_policy/forward_value`（rollout 用）和 `evaluate_actions`（train 用）是分开的两套方法，而不是一套。

**"actor 与 critic 共用一个 LM"到底是什么意思？** 看契约本身是看不出三份模型的——基类只有一个抽象的 `_build_model_heads`，注释说它"构建 policy 和 value 模型并设置 `self._policy_model` 和 `self._value_model`"。真正的装配发生在 causal 实现里：**三份模型从同一份预训练权重出发，各自独立**。它**不是**共享参数的单一网络（A3C 式的底座共享），而是"同源三网络"：

1. `self._policy_model`——actor，完整的 LM，LM head 输出词表分布；
2. `self._value_model` + `self._value_head`——critic，另一份独立加载的 LM，砍掉 LM head，改接一个 `hidden_size → 1` 的无偏置线性层输出标量价值；
3. `self._ref_model`——policy 的深拷贝、立即 `.eval()`，**冻结不训练**，专门给 KL 奖励提供参考 log-prob（对应 u3-l1 讲过的防跑偏机制）。

为什么 critic 也用 LM？因为状态是一段文本（u2-l3 的 Observation），从零训一个能理解文本的价值网络成本太高；直接复用预训练 LM 的语言表征，只训一个小小的线性头，是性价比最高的做法。代价是显存 ×3。

#### 4.1.2 核心流程

一次完整迭代中，契约方法按如下顺序被调用（数字对应 4.1.3 表格中的方法编号）：

```text
构造期（训练器装配，只发生一次）
  build_alg → PolicyRegistry.get(id) → 策略类实例化
      └─ __init__ 内部：① _build_model_heads(model_name)  # 建三份模型
                       _setup_optimizer(...)               # 只对可训练参数建 AdamW
                       CategoricalDistribution(action_space.n)

rollout 阶段（每个批次重复，alg_wrappers.generate_batch）
  env.reset() 拿到一批 prompt 观测
  ② get_inputs_for_generation(obs)      # 每批一次：抽出 prompt 张量
  → generate(...)（具体方法，非抽象）    # 每批一次：HF 整批生成全部 token
  → 逐步循环（每步）：
       ③ forward_policy(obs, actions)       # 拿当前策略的 log-prob（含缓存）
       ④ forward_value(obs)                 # 拿状态价值
       ⑤ get_log_probs_ref_model(obs, ...)  # 拿冻结参考模型的 log-prob
       → kl_div = raw_log_probs − ref_log_probs
       → env.step(actions)                  # 把动作交还环境得分
       → TransitionInfo → 扁平 buffer

train 阶段（buffer 填满后，算法的 train()）
  对每个 minibatch 的 (obs, actions)：
       ⑥ evaluate_actions(obs, actions)     # 新参数下重算 log_prob/value/entropy
       → PPO/A2C/NLPO 的损失与梯度更新
```

一个关键细节：`__init__` 里调用的是**抽象方法** `self._build_model_heads(model_name)`——也就是说，契约不只在方法层面生效，还规定了**子类的构造必须先建好模型**，基类随后的 `_setup_optimizer` 才能收集到可训练参数。契约把"什么时机做什么事"一并锁死了。

#### 4.1.3 源码精读

**契约的强制力从哪里来。** `LMActorCriticPolicy` 直接继承 SB3 的 `BasePolicy`（第 11 行导入，[rl4lms/envs/text_generation/policy/base_policy.py:10-15](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L10-L15)），而 SB3 的 `BasePolicy` 是抽象基类（`nn.Module + ABC`）。证据就在眼前：基类里 `forward` 和 `_predict` 两个方法体只有一句注释 `# dummy just to comply with base policy`——它们是 SB3 父类要求的抽象方法，RL4LMs 用空实现"交差"，因为 RL4LMs 的动作选择不走 SB3 的 `predict()` 老路，而是走 rollout 里的 `generate()` + 逐步前向，见 [rl4lms/envs/text_generation/policy/base_policy.py:164-173](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L164-L173)。

**构造期就调用抽象方法。** 基类构造器把"必须由子类实现"的钩子嵌进初始化序列：

[rl4lms/envs/text_generation/policy/base_policy.py:132-139](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L132-L139)——这里先调 SB3 父类初始化，随即调用**抽象的** `_build_model_heads`（子类实现）建三份模型，再 `_setup_optimizer` 收集参数建 AdamW，最后建一个 `CategoricalDistribution` 作为动作分布（与 u2-l2 的 Discrete 动作空间对应）。

```python
super().__init__(observation_space, action_space)
self._action_space = action_space
self._apply_model_parallel = apply_model_parallel
self._build_model_heads(model_name)          # ← 抽象方法，子类负责
self._setup_optimizer(optimizer_kwargs, weight_decay, optimizer_class)
self._action_dist = CategoricalDistribution(self._action_space.n)
```

`_setup_optimizer`（[rl4lms/envs/text_generation/policy/base_policy.py:141-162](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L141-L162)）用了经典的 AdamW 分组：`bias` 和 `LayerNorm` 权重不做 weight decay，其余参数按 `weight_decay` 默认 1e-6。注意它遍历的是 `self.named_parameters()`——这解释了为什么 `_build_model_heads` 必须先于它执行。

**八个抽象方法。** 基类在 268 行用一句注释划清界限——`# Following methods need to be implemented by sub-classing`，随后的每一块都是 `@abstractmethod` + `raise NotImplementedError` 双保险：

[rl4lms/envs/text_generation/policy/base_policy.py:268-367](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L268-L367)——八个方法的签名、docstring 中声明的调用时机、以及真实的调用方，汇总成下面这张**本讲核心对照表**：

| # | 抽象方法 | 一句话职责 | 调用阶段 | 真实调用方 |
|---|---|---|---|---|
| 1 | `_build_model_heads(model_name)` | 建三份模型（policy/value+head/ref） | **构造期** | 基类 `__init__`（base_policy.py:135） |
| 2 | `get_inputs_for_generation(obs)` | 从观测抽出 prompt 张量当生成种子 | rollout·每批一次 | [alg_wrappers.py:158](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L158) |
| 3 | `forward_policy(obs, actions, past_model_kwargs)` | 策略前向：所选动作的 log-prob、熵、缓存 | rollout·每步 | [alg_wrappers.py:193-195](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L193-L195) |
| 4 | `forward_value(obs, past_model_kwargs)` | 价值前向：状态价值 + 缓存 | rollout·每步 | [alg_wrappers.py:213-215](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L213-L215) |
| 5 | `get_log_probs_ref_model(obs, action, past_model_kwargs)` | 冻结参考模型前向，供 KL 奖励 | rollout·每步 | [alg_wrappers.py:222-226](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L222-L226) |
| 6 | `evaluate_actions(obs, actions)` | 新参数下重算 log_prob/value/entropy | **train**·每个 minibatch | [ppo.py:215](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L215)、[a2c.py:146](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/a2c/a2c.py#L146)、[nlpo.py:344](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/nlpo/nlpo.py#L344) |
| 7 | `get_policy_first_device()` | 返回模型首设备（模型并行时张量要搬去那里） | 内部工具 | 基类 `generate`（base_policy.py:230-231）、[logits_processor.py:58](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/maskable/logits_processor.py#L58) |
| 8 | `get_policy_type()` | 返回 `PolicyType.CAUSAL/SEQ2SEQ` 类型标记 | **当前仓库内没有调用方**，属于面向扩展保留的元信息接口 | —（仅子类实现，见 causal_policy.py:271、seq2seq_policy.py:341） |

几个值得咀嚼的细节：

- 抽象方法的 **docstring 自己声明了调用时机**：`forward_policy` 写着 "This is invoked during rollout generation"（[base_policy.py:288](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L288)），`evaluate_actions` 写着 "This is invoked for each mini-batch in rollout buffer during training iteration"（[base_policy.py:324](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L324)）——契约不只是签名，还写明了"谁在什么时候会敲你的门"。
- `use_sde` 参数被注明 "(Unused parameter from stable-baselines3)"（[base_policy.py:126](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L126)）——为了兼容 SB3 算法构造器的固定参数列表而保留的占位，是"借 SB3 骨架"的又一处痕迹。

**rollout 阶段的调用点连起来看。** [alg_wrappers.py:184-248](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L184-L248)——`generate_batch` 的逐步循环里，三路前向在 `torch.no_grad()` 下依次执行，随后当场算出 KL 奖励：

```python
with torch.no_grad():
    policy_outputs: PolicyOutput = self.policy.forward_policy(**policy_kwargs)
    ...
    value_outputs: ValueOutput = self.policy.forward_value(obs_tensor, value_past_state)
    ...
    ref_policy_outputs = self.policy.get_log_probs_ref_model(obs_tensor, actions_tensor, ref_past_state)
    ...
    kl_div = raw_log_probs - ref_log_probs
    kl_rewards = -1 * self._kl_controller.kl_coeff * kl_div

new_obs, rewards, dones, infos = self.env.step(actions)
total_rewards = rewards + kl_rewards.cpu().numpy()
```

注意三条独立的 `past_model_kwargs` 缓存线（`policy_past_state` / `value_past_state` / `ref_past_state`，见 [alg_wrappers.py:168-170](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L168-L170)）——三份模型各自增量前向，缓存互不共享。

**actor 与 critic 的"同源三网络"就在 `_build_model_heads` 的 causal 实现里。** [rl4lms/envs/text_generation/policy/causal_policy.py:68-79](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L68-L79)：

```python
def _build_model_heads(self, model_name: str):
    self._policy_model = AutoModelForCausalLM.from_pretrained(model_name)
    self._policy_model.__class__ = override_generation_routines(type(self._policy_model))

    self._value_model = AutoModelForCausalLM.from_pretrained(model_name)  # 独立实例
    self._ref_model = deepcopy(self._policy_model).eval()                 # 冻结副本

    self._value_head = nn.Linear(
        self._value_model.config.hidden_size, 1, bias=False)             # 价值头
```

policy 与 value 是**两份分别加载**的同名 LM（同样的预训练起点、此后各自独立训练）；ref 是 policy 的 `deepcopy` 后立刻 `.eval()`（[causal_policy.py:74-79](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L74-L79)），不进 optimizer、永不更新。第二行 `override_generation_routines` 的"类替换"技巧（把模型的基类换成改造过的 GenerationMixin）为 `generate()` 能拿到逐步 logits 埋下伏笔——u4-l4 专讲它。后续 [causal_policy.py:82-94](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L82-L94) 再按 `is_parallelizable` 决定模型并行还是 DataParallel。

**契约是"最小公倍数"，不是全部需求。** 值得警惕的一点：只实现 8 个抽象方法，未必能跑所有算法。TRPO 额外调用 `self.policy.get_distribution(...)`（[trpo.py:275、278、344](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L275)）和 `self.policy.predict_values(...)`（[trpo.py:382](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L382)），这两个方法**不在基类抽象清单里**，由 `CausalLMActorCriticPolicy` 额外提供（[causal_policy.py:281、311](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L281)）。自己写策略时，想跑 PPO 满足 8 个抽象方法即可；想跑 TRPO 还得补这两个"编外"方法——u7-l3 定制策略时会再遇到这个坑。

#### 4.1.4 代码实践：用 Python 的 ABC 机制"逼问"出完整契约

**实践目标**：写一个继承 `LMActorCriticPolicy` 但什么都不实现的空类，尝试实例化，把"必须实现的方法清单"逼出来；再搞清楚一个容易混淆的细节——拦截你的是 `TypeError`（ABCMeta 层）而不是方法体里的 `NotImplementedError`。

**操作步骤**：

1. 确认已按 u1-l1 完成安装（`pip install -e .`），在仓库根目录新建自己的实验脚本 `explore_contract.py`（示例代码，不属于 RL4LMs 源码）：

```python
# explore_contract.py —— 示例代码：用 ABC 机制反查策略契约
from rl4lms.envs.text_generation.policy.base_policy import LMActorCriticPolicy

class IncompletePolicy(LMActorCriticPolicy):
    """故意不实现任何抽象方法。"""
    pass

# 第 1 步：先“点名”——枚举欠了哪些方法，不用实例化
print(sorted(IncompletePolicy.__abstractmethods__))

# 第 2 步：尝试实例化（参数随意填，报错发生在参数被使用之前）
try:
    policy = IncompletePolicy(
        observation_space=None,
        action_space=None,
        lr_schedule=lambda _: 1e-5,
        model_name="gpt2",
    )
except TypeError as e:
    print("实例化被拦截：", e)

# 第 3 步：真正“看到”方法体里的 NotImplementedError——
# 从类上未绑定地调用抽象方法，拿任意对象充当 self
LMActorCriticPolicy._build_model_heads(object(), "gpt2")
```

2. 运行 `python explore_contract.py`。

**需要观察的现象**：

- 第 1 步打印出一个包含 8 个方法名的列表（frozenset 的字母序）；
- 第 2 步抛出 `TypeError`，错误消息里列出**全部**未实现的抽象方法名；
- 第 2 步的报错发生在进入 `__init__` **之前**——`model_name="gpt2"` 根本还没被用上（不会发生下载模型之类的事）；
- 第 3 步这次才看到货真价实的 `NotImplementedError`。

**预期结果**（依据 Python ABC 标准语义推演；报错文案随 Python 版本略有差异，Python 3.12 起措辞改为 "without an implementation for abstract methods..."。**以下输出待本地验证**）：

```text
['_build_model_heads', 'evaluate_actions', 'forward_policy', 'forward_value',
 'get_inputs_for_generation', 'get_log_probs_ref_model',
 'get_policy_first_device', 'get_policy_type']
实例化被拦截： Can't instantiate abstract class IncompletePolicy with
abstract methods _build_model_heads, evaluate_actions, forward_policy, ...
NotImplementedError
```

把 8 个方法名抄进 4.1.3 的对照表，补上你自己在源码里查到的"调用阶段"与"调用方文件:行号"，这张表就是本讲的产出物。

**关键认知**：`@abstractmethod` + `ABCMeta` 是**第一道闸门**（实例化即拦截，永远轮不到方法体执行）；方法体里的 `raise NotImplementedError` 是**兜底防线**（防御性编程，只有 ABC 机制被绕过时才可达）。两者缺一不可，但平时真正替你"执法"的是前者。

#### 4.1.5 小练习与答案

**练习 1**：为什么 `evaluate_actions` 不在 rollout 阶段顺便算掉，而要留到 train 阶段重算？

**参考答案**：两次前向的**参数快照**不同。rollout 存进 buffer 的 log-prob/value 是"旧参数"下的值，供 GAE 算优势和 PPO 算 ratio 用；train 时参数已经更新过，必须在"新参数"下带梯度地重算 `log_prob/value/entropy`，新旧差异正是策略梯度更新所需的信息。另外 rollout 走 `no_grad` + `past_model_kwargs` 增量前向（快），train 走全量小批量前向（准），两种计算的实现方式也不同，所以必须是两套方法。

**练习 2**：如果你的自定义策略漏实现了 `get_policy_type`（其余 7 个都实现了），会发生什么？

**参考答案**：实例化时被 `TypeError` 拦截，错误消息列出的抽象方法只剩 `get_policy_type` 一个。有意思的是，即使你强行绕过 ABC 检查（比如手动清空 `__abstractmethods__`），训练也不会立刻崩——因为 4.1.3 已确认当前仓库内没有它的调用方。这说明契约的强制力（必须全实现）与实际使用（可能暂时用不到）是两回事：ABCMeta 不区分"有没有人调用"。

**练习 3**：一个只实现了 8 个抽象方法的自定义策略，能直接拿去跑 TRPO 吗？

**参考答案**：不一定。TRPO 的 `train()` 额外调用 `get_distribution` 与 `predict_values`（trpo.py:275/344/382），它们不在基类抽象清单里，由 `CausalLMActorCriticPolicy` 以普通方法额外提供（causal_policy.py:281/311）。最小契约 ⊂ 算法实际需求——接入新算法前，应 grep 该算法源码里 `self.policy.` 的全部调用点。

### 4.2 输出数据类：策略与算法之间的六张"回执"

#### 4.2.1 概念说明

接口不只是"方法名"，还包括**返回值的形状**。base_policy.py 用六个 `@dataclass` 把每个抽象方法的输出定死成一张带字段名的"回执单"。为什么不用裸元组？三个理由：

1. **字段多且语义重**：`PolicyOutput` 有 5 个字段，裸元组既难读也易在加字段时悄悄破坏所有调用方；
2. **缓存通道必须显式命名**：每个 `*Output` 都带 `past_model_kwargs`，这是跨越 rollout 逐步循环的生命线，靠字段名传递意图；
3. **双通道需要命名区分**：`PolicyOutput` 同时带 `raw_log_probs`（掩码/温度处理**前**）与 `log_probs`（处理**后**），两者的去向完全不同（见 4.2.3），没有命名根本说不清。

六个数据类与八个方法的对应关系构成一张"生产者-消费者"网络：策略方法生产回执，`alg_wrappers`（rollout）与算法 `train()`（train）消费回执。

#### 4.2.2 核心流程

```text
GenerationInputs   ← ② get_inputs_for_generation   → 喂给 generate()（整批生成）
GenerationOutputs  ← generate()（具体方法）          → 逐步循环的驱动数据
PolicyOutput       ← ③ forward_policy               → KL 的原料 + buffer 的旧 log-prob + 缓存递推
ValueOutput        ← ④ forward_value                → buffer 的旧 value + 缓存递推
RefPolicyOutput    ← ⑤ get_log_probs_ref_model      → KL 的另一半 + 日志
EvaluateActionsOutput ← ⑥ evaluate_actions          → train 的 ratio/价值损失/熵正则
```

#### 4.2.3 源码精读

**六张回执单的定义**集中在 [rl4lms/envs/text_generation/policy/base_policy.py:23-99](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L23-L99)，先看四张"逐步前向回执"：

[rl4lms/envs/text_generation/policy/base_policy.py:38-77](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L38-L77)——`PolicyOutput`、`RefPolicyOutput`、`ValueOutput` 三个数据类的字段，注释写明了用途：

```python
@dataclass
class PolicyOutput:
    actions: torch.tensor          # 策略选出的动作
    raw_log_probs: torch.tensor    # 处理前（如动作掩码之前）的 log-prob
    log_probs: torch.tensor        # 处理后（如掩码之后）的 log-prob
    entropy: torch.tensor          # 动作分布的熵
    past_model_kwargs: torch.tensor  # 增量前向的缓存
```

`raw_log_probs` 与 `log_probs` 这对**双通道**是理解 NLPO 的钥匙（u5-l5 展开），先记住它们在 rollout 里的分工：

- KL 只用 raw 通道：[alg_wrappers.py:238-239](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L238-L239) `kl_div = raw_log_probs - ref_log_probs`——参考模型没有掩码，用掩码前的原始分布相减才是同一口径的 KL；
- 进 buffer 的是 processed 通道：[alg_wrappers.py:265](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L265) `log_prob=log_probs[env_ix]` → [alg_wrappers.py:319](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L319) `rollout_buffer.add(..., transition.log_prob, ...)`——它将成为 PPO ratio 的分母"旧 log-prob"。掩码等价于**缩小合法动作空间**，策略梯度就应当在掩码后的分布上计算。

再看"train 回执" [rl4lms/envs/text_generation/policy/base_policy.py:23-35](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L23-L35)：`EvaluateActionsOutput` 只有 `values/log_prob/entropy` 三个字段——train 阶段不需要 `actions`（动作来自 buffer）也不需要缓存（小批量全量前向）。causal 策略对它的实现恰好演示了"契约如何组合"：`evaluate_actions` 内部直接复用 rollout 的两个前向，把它们缝进一张回执里，见 [rl4lms/envs/text_generation/policy/causal_policy.py:208-220](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L208-L220)：

```python
def evaluate_actions(self, obs, actions) -> EvaluateActionsOutput:
    policy_outputs = self.forward_policy(obs=obs, actions=actions)
    value_outputs = self.forward_value(obs)
    return EvaluateActionsOutput(
        values=value_outputs.values,
        log_prob=policy_outputs.log_probs,
        entropy=policy_outputs.entropy)
```

**生成相关的两张回执**：[rl4lms/envs/text_generation/policy/base_policy.py:80-99](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L80-L99)——`GenerationInputs`（prompt 的 `inputs` + `attention_masks`）与 `GenerationOutputs`（逐步 log-prob、逐步动作、生成 token、生成文本，以及**默认 `None`** 的 `action_masks`）。`action_masks` 为何默认 None？因为只有 masked 系策略（NLPO 用）才覆写 `generate()` 填充掩码（[causal_policy.py:493](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L493) 的 `MaskedCausalLMActorCriticPolicy.generate`）；rollout 侧也做了兜底（[alg_wrappers.py:171-175](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L171-L175)：None 时补 `[None] * n`）。

**`generate()` 是基类里最大的具体方法**，也是数据类的组装现场。三段值得精读：

- **causal 模型的 min_length 修正**：[base_policy.py:216-226](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L216-L226)——HuggingFace 对 causal LM 的 `min_length` 按**全序列长度**（含 prompt）计数，所以要把配置值加上 prompt 长度才能达到"至少生成 N 个新 token"的本意；seq2seq 只在解码端计数，无需修正。这一细节写死在基类里，因为它对两族策略是共通的判断（分支依据 `is_encoder_decoder`）。
- **改造过的 generate 签名**：[base_policy.py:229-235](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L229-L235) 以 `return_dict_in_generate=True, output_scores=True` 调用 HF 的 `generate`；
- **回执组装**：[base_policy.py:250-263](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L250-L263)——每个时间步从 `scores` 解出 `(raw_logits, _)` 二元组、构造 `Categorical` 取所选动作的 log-prob，最后打包成 `GenerationOutputs`：

```python
for step, logits in enumerate(gen_output["scores"]):
    raw_logits, _ = logits                       # ← 二元组！
    actions_at_step = gen_tokens[:, step]
    distribution = Categorical(logits=raw_logits)
    log_probs = distribution.log_prob(actions_at_step)
    step_wise_logprobs.append(log_probs)
    step_wise_actions.append(actions_at_step)

gen_output = GenerationOutputs(step_wise_logprobs, step_wise_actions, gen_tokens, gen_texts)
```

注意 `raw_logits, _ = logits` 这行——**原生 HF 的 `generate` 返回的每个 score 是普通张量，不是二元组**。这行代码能工作，完全依赖 4.1.3 里提到的 `override_generation_routines` 已把模型的生成基类偷梁换柱（让每步 score 变成 `(raw, processed)` 二元组）。若没有那个补丁，这里会直接解包报错。这也解释了 `_build_model_heads` 为什么必须"先改造类、再 deepcopy"——整套改造原理留待 u4-l4。

另一个小观察：`step_wise_logprobs` 的类型标注是嵌套列表 `List[List[torch.tensor]]`，而基础 `generate()` 实际填充的是"每步一个 batch 维张量"的一维列表——类型标注与实际填充之间存在宽松出入，读源码时以行为为准。

#### 4.2.4 代码实践：逐字段追踪一张回执单的去向

**实践目标**：以 `PolicyOutput` 为例，把"数据类字段 → 消费位置"的映射亲手画出来，体会"回执单"如何驱动整个 rollout。

**操作步骤**：

1. 打开 [rl4lms/envs/text_generation/alg_wrappers.py:193-268](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L193-L268)，从 193 行的 `forward_policy` 调用开始，为 `PolicyOutput` 的 5 个字段各写一行"去向"；
2. 继续往下读到 319 行的 `rollout_buffer.add(...)`，核对哪些字段最终进入 buffer、哪些只是中间量；
3. 把结果整理成三列小表：字段 | 去向（文件:行号） | 用途一句话；
4. 追加思考：`raw_log_probs` 为什么**不进** buffer？

**需要观察的现象**：五个字段的去向各不相同——有的进 buffer、有的当场被消费、有的存活到下一步。

**预期结果**（参考答案，纯源码阅读，可直接核对）：

| 字段 | 去向 | 用途 |
|---|---|---|
| `raw_log_probs` | alg_wrappers.py:238 `kl_div = raw − ref` | 只做 KL，不进 buffer |
| `log_probs` | alg_wrappers.py:265 → 319 `buffer.add(..., transition.log_prob, ...)` | PPO ratio 的"旧 log-prob" |
| `actions` | 经 env.step（243 行）交还环境；再经 259 行存 TransitionInfo | 驱动环境、记录转移 |
| `entropy` | 本段未消费（NLPO/PPO 日志用途在别处） | 观测用 |
| `past_model_kwargs` | alg_wrappers.py:196-200 回写 `policy_past_state`，下一步传回 `forward_policy` | 增量前向缓存 |

**预期结论**：raw 通道不进 buffer 的原因是——KL 度量的是"当前策略相对**未加掩码的**冻结参考模型"的漂移，两边必须同口径；而策略梯度（ratio）应在掩码后的合法动作空间上计算，所以进 buffer 的是 processed 通道。一张回执单带两条 log-prob 通道，正是为这两种口径分别供货。

#### 4.2.5 小练习与答案

**练习 1**：`ValueOutput` 与 `PolicyOutput` 都带 `past_model_kwargs`，为什么 `EvaluateActionsOutput` 不带？

**参考答案**：rollout 是逐步生成、增量前向，KV/激活缓存能把每步前向的输入压缩到"只喂新 token"，所以必须把缓存回执传回下一步（alg_wrappers.py:168-170 维护三条缓存线）；train 是一次性处理小批量的完整 `(obs, actions)`，全量前向即可，无步进概念，缓存无从谈起。

**练习 2**：把 `generate()` 里的 `skip_special_tokens=True` 去掉，会先影响哪张回执单的哪个字段？

**参考答案**：影响 `GenerationOutputs.gen_texts`（base_policy.py:244-247 的 `tokenizer.decode(..., skip_special_tokens=True)`）——解码结果会带出 EOS、pad 等特殊 token。注意 `gen_tokens` 不受影响：它是从 `sequences` 切出来的原始 token id，特殊 token 仍在其列。另外 env 的 `info["output"]` 与奖励函数拿到的文本走的是 Observation 的 `context_text`（u2-l3），与本处无直接关系——两条文本通道要分清。

**练习 3**：既然 `EvaluationOutputs` 的 `action_masks` 默认 None，那 alg_wrappers 是如何做到同一份代码兼容普通策略与 masked 策略的？

**参考答案**：[alg_wrappers.py:171-175](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L171-L175) 在 `gen_output.action_masks is None` 时填充 `[None] * len(step_wise_logprobs)`，与 `step_wise_actions/logprobs` 一起 zip，保证逐步循环的三元组长度一致；下游 TransitionInfo 存 `action_mask` 时也做了 `is not None` 判断（269-271 行）。这种"占位对齐"让 masked 与非 masked 策略共用同一条 rollout 链路。

### 4.3 新包与旧文件：`policy/` 如何取代 `policy.py`

#### 4.3.1 概念说明

仓库里有个乍看奇怪的并存：[rl4lms/envs/text_generation/policy.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy.py)（1155 行的旧单文件）与 [rl4lms/envs/text_generation/policy/](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py) 包（`base_policy.py` + `causal_policy.py` + `seq2seq_policy.py` + 空的 `__init__.py`）。**运行时赢家只有一个：包。** 这是 Python 导入系统的固定规则——同目录下**包（带 `__init__.py` 的目录）优先于同名模块文件**，因此 `import rl4lms.envs.text_generation.policy` 永远解析到包，旧的 `policy.py` 成了**运行时不可达的文档化石**，只能当历史参考阅读。

为什么要重构？对比旧文件的类清单就能看出痛点：

- 旧文件把四个类塞进一个文件：`LMActorCriticPolicy`（25 行起）、`Seq2SeqLMActorCriticPolicy`（360 行起）、`MaskableLMActorCriticPolicy`（550 行起）、`MaskableSeq2SeqLMActorCriticPolicy`（922 行起）——mask 系与普通系**大量复制粘贴**；
- 旧版的**基类本身就是 causal 实现**：`_build_model_heads` 直接在"基类"里 `AutoModelForCausalLM.from_pretrained`（旧 policy.py:50 起），seq2seq 只能靠子类覆盖，"契约"与"实现"没有分层；
- 方法返回值靠裸元组与魔法下标，字段含义要数逗号（这正是重构提交标题里 "added data classes for outputs" 要解决的问题）。

新包的三层结构——`base_policy.py`（纯契约，零模型代码）、`causal_policy.py` 与 `seq2seq_policy.py`（两族平行实现）、mask 系以**子类**身份扩展普通系（`MaskedCausalLMActorCriticPolicy(CausalLMActorCriticPolicy, MaskableActorCriticWarmStartMixin)`，见 [causal_policy.py:314-317](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L314-L317)）——正是本讲 4.1/4.2 内容的载体。u4-l1 精读的"契约"就是这次重构的直接产物。

#### 4.3.2 核心流程

从 YAML 配置到策略实例的装配链（承接 u1-l3 的配置块机制）：

```text
YAML alg.policy.id: "causal_lm_actor_critic_policy"
  → build_alg（training_utils.py:105-106）读 alg_config["policy"]
  → PolicyRegistry.get(id)（registry.py:193-196）查表得类
  → 类作为 policy= 传给算法构造器 + policy_args 作为 policy_kwargs
     （training_utils.py:109-115）
```

四个注册 id 与类的对应关系见 [registry.py:185-191](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L185-L191)。

#### 4.3.3 源码精读

**registry 只认新包。** [rl4lms/envs/text_generation/registry.py:48-56](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L48-L56)——本讲学习目标第 3 条的答案就在这三段导入里，`PolicyRegistry` 用的**四个策略类**全部来自新包：

```python
from rl4lms.envs.text_generation.policy.base_policy import LMActorCriticPolicy
from rl4lms.envs.text_generation.policy.causal_policy import (
    CausalLMActorCriticPolicy,
    MaskedCausalLMActorCriticPolicy,
)
from rl4lms.envs.text_generation.policy.seq2seq_policy import (
    Seq2SeqLMActorCriticPolicy,
    MaskedSeq2SeqLMActorCriticPolicy,
)
```

[rl4lms/envs/text_generation/registry.py:185-200](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L185-L200)——注册表本身极薄，就是一张 id → 类的字典加 `get/add` 两个类方法：

| 注册 id | 类 | 用途 |
|---|---|---|
| `causal_lm_actor_critic_policy` | `CausalLMActorCriticPolicy` | GPT-2 系，PPO/A2C/TRPO |
| `seq2seq_lm_actor_critic_policy` | `Seq2SeqLMActorCriticPolicy` | T5 系，PPO/A2C/TRPO |
| `maskable_causal_lm_actor_critic_policy` | `MaskedCausalLMActorCriticPolicy` | GPT-2 系 + 动作掩码，NLPO |
| `maskable_seq2seq_lm_actor_critic_policy` | `MaskedSeq2SeqLMActorCriticPolicy` | T5 系 + 动作掩码，NLPO |

**装配现场。** [rl4lms/envs/text_generation/training_utils.py:105-115](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L105-L115)——`build_alg` 先查策略、再查算法，把"策略类"与"策略参数"分开交给算法构造器：

```python
policy_config = alg_config["policy"]
policy_cls = PolicyRegistry.get(policy_config["id"])
...
policy_args = policy_config["args"]
policy_args["state_dict"] = policy_state        # warm start 状态注入（u6-l3 讲）
alg_kwargs = {"policy": policy_cls, "env": env, "policy_kwargs": policy_args}
```

**重构的考古证据。** 用只读 git 命令可以还原时间线（读者可自行运行验证）：

- `git log --follow --oneline -- rl4lms/envs/text_generation/policy.py` 的最新一条是 `6f96c4a Refactored policy classes and added data classes for outputs`（2022-10-19）——**旧文件最后一次被修改就是重构当天**，此后再未动过；
- `git show 6f96c4a --stat` 显示该提交**新建**了 `policy/base_policy.py`（+374 行）与 `policy/causal_policy.py`（+496 行），`seq2seq_policy.py` 当时为空文件（后续提交 `f7f0f0b Seq2seq policy refactoring` 补齐），而旧 `policy.py` 只被顺手改了 5 行后就被永久搁置；
- 提交可见：https://github.com/allenai/RL4LMs/commit/6f96c4aa68c229ae7316b651f09ac837e120c276

重构时还有一次**命名升级**：旧文件的 `Maskable*` 系（policy.py:550、922）在新包里改名为 `Masked*` 系——读旧文件或旧资料时要注意换算。

**一个容易踩的坑**：新包的 [`__init__.py` 是空文件](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/__init__.py)（0 字节），没有任何 re-export。所以 `from rl4lms.envs.text_generation.policy import LMActorCriticPolicy` 会直接 `ImportError`——必须写全子模块路径 `from rl4lms.envs.text_generation.policy.base_policy import LMActorCriticPolicy`（registry.py:48 正是这么写的）。全仓库 grep 可确认：**没有任何代码引用旧 `policy.py` 的类**，它的存在纯粹是历史留存。

#### 4.3.4 代码实践：验证"包遮蔽同名模块"与导入陷阱

**实践目标**：亲手证实旧 `policy.py` 在运行时不可达，并记住正确的导入姿势。

**操作步骤**：

1. 在 RL4LMs 环境里进入 Python REPL（在仓库根目录运行 `python`），逐行执行：

```python
# ① 看看 policy 到底解析到了谁
import rl4lms.envs.text_generation.policy as P
print(P.__file__)
# 若旧文件胜出会打印 .../text_generation/policy.py
# 若包胜出会打印 .../text_generation/policy/__init__.py

# ② 陷阱演示：从包顶层导入名字
from rl4lms.envs.text_generation.policy import LMActorCriticPolicy
# 预期：ImportError（空 __init__.py 没有导出任何名字）

# ③ 正确姿势
from rl4lms.envs.text_generation.policy.base_policy import LMActorCriticPolicy
print(LMActorCriticPolicy.__module__)
```

2. 再做一个纯文本对照：并排打开旧 [policy.py:25-73](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy.py#L25-L73)（基类里直接建 GPT-2）与新 [base_policy.py:268-367](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L268-L367)（基类零模型代码），各写一句注释说明"契约与实现的边界"划在哪里。

**需要观察的现象**：①打印的路径指向 `__init__.py` 而不是 `policy.py`；②抛 `ImportError`；③打印 `rl4lms.envs.text_generation.policy.base_policy`。

**预期结果**：①③两条的输出如上所述（依据 Python 包优先规则推演，**待本地验证**）；②的报错信息形如 `ImportError: cannot import name 'LMActorCriticPolicy' from 'rl4lms.envs.text_generation.policy'`。若你在自己的环境里观察到的结果与此不符，欢迎回头修订本讲义。

#### 4.3.5 小练习与答案

**练习 1**：为什么重构后 registry 能"无感切换"到新包，YAML 一行都不用改？

**参考答案**：YAML 只写字符串 id，registry 负责把 id 翻译成类。重构提交同步更新了 registry.py 的导入路径（6f96c4a 的 stat 里 registry.py 改了 60 行），注册 id 保持不变，于是配置文件零改动。这正是 u1-l2 介绍的"注册表解耦"设计的回报。

**练习 2**：直接删掉旧 `policy.py` 会影响训练吗？

**参考答案**：不影响。运行时它不可达（包遮蔽 + 无 import 引用），删掉只损失一份历史参考。作者保留它，大概率是为了 git 考古与对照阅读——但你**不能**从它 import 任何类。

**练习 3**：旧版四个类与新包的类在命名上有什么对应变化？这提示我们阅读旧教程/旧 issue 时要留意什么？

**参考答案**：旧 `MaskableLMActorCriticPolicy`/`MaskableSeq2SeqLMActorCriticPolicy` → 新 `MaskedCausalLMActorCriticPolicy`/`MaskedSeq2SeqLMActorCriticPolicy`（`Maskable` → `Masked`，且明确冠以 `Causal`）；旧版"基类即 causal"的结构变为"基类纯契约 + 两族平行实现"。读旧资料遇到 `from rl4lms.envs.text_generation.policy import LMActorCriticPolicy` 这类顶层导入时，要意识到它如今会 ImportError，需要换成子模块路径。

## 5. 综合实践：渐进式实现一个"骨架策略"，亲历契约的强制力

**任务**：把 4.1.4 的空类实验升级为**逐个补洞**的过程，完整体验"契约从必要走向充分还需要什么"。

**步骤**：

1. 从 4.1.4 的 `IncompletePolicy` 出发，先记录 `len(IncompletePolicy.__abstractmethods__)`（应为 8）；
2. 依次实现方法，每实现一个就重新运行脚本，观察 `__abstractmethods__` 集合如何缩短。建议顺序：`get_policy_type`（返回 `PolicyType.CAUSAL`，一行）→ `get_policy_first_device`（返回 `"cuda"`）→ `get_inputs_for_generation`（返回 `None`）→ `_build_model_heads`（空方法体 `pass`）→ 其余四个前向方法（各自 `raise RuntimeError("骨架策略不做前向")`）；
3. 集合清空后再实例化，观察报错"后移"到了哪里：这次 `TypeError` 不再出现，`__init__` 真正开始执行——`_build_model_heads` 空转后，`_setup_optimizer` 里 `self.named_parameters()` 收集不到任何参数，AdamW 会因空参数列表报 `ValueError`；
4. 给 `_build_model_heads` 塞一个最小真实模型（如 `AutoModelForCausalLM.from_pretrained("gpt2")` 赋给 `self._policy_model`，value/ref 同 4.1.3 的写法）让实例化彻底通过；
5. 最后对照 [alg_wrappers.py:141-288](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L141-L288)，为每个骨架方法标注"第一次真实调用点"，预测骨架策略会在哪一步以什么方式失败（例如 `get_inputs_for_generation` 返回 None 会在哪行炸）。

**预期产出**：一份实验记录，包含三个阶段的报错形态——`TypeError`（接口缺失，ABCMeta 拦截）→ `ValueError`（接口齐了但实现不满足构造期依赖：空参数表）→ 自定义 `RuntimeError`（实现通过构造但撑不起 rollout）。**待本地验证**（本讲义撰写环境未运行训练依赖，无法替你执行；报错文案随 torch/Python 版本可能略有出入）。

**结论**：8 个抽象方法是契约的**必要条件**，不是**充分条件**——契约保证"接口在"，构造期依赖（优化器需要真实参数）与 rollout 期依赖（逐步前向需要真实张量流）由实现质量决定。这为 u7-l3"定制自己的策略"划定了验收标准。

## 6. 本讲小结

- **契约本体**：`LMActorCriticPolicy`（base_policy.py:102-367）用 `@abstractmethod` 规定了 8 个必须实现的方法——`_build_model_heads`（构造期）、`get_inputs_for_generation/forward_policy/forward_value/get_log_probs_ref_model`（rollout）、`evaluate_actions`（train）、`get_policy_first_device/get_policy_type`（工具与类型标记）；SB3 父类要求的 `forward/_predict` 用空实现交差。
- **强制力的真实来源**是 `ABCMeta`：漏实现时实例化即抛 `TypeError` 并列出全部缺失方法；方法体里的 `NotImplementedError` 只是绕过 ABC 之后的兜底防线。
- **同源三网络设计**：policy（actor）与 value（critic，LM 骨干 + `hidden→1` 线性头）从同一 `model_name` 独立加载、各自训练，ref 是 policy 的冻结深拷贝专供 KL——"共用 LM"指同源同架构，而非参数共享。
- **六个数据类是接口的返回值形状**；`PolicyOutput` 的 raw/processed 双通道各奔前程：raw 只与 ref 相减得 KL（同口径），processed 进 buffer 充当 PPO ratio 的旧 log-prob。
- **契约是最小公倍数**：TRPO 还需要不在清单里的 `get_distribution/predict_values`（由 causal/seq2seq 具体类额外提供）——自定义策略换算法前必须 grep 调用点。
- **新旧关系**：新 `policy/` 包（base=纯契约 / causal、seq2seq=两族实现 / Masked 系为子类）遮蔽旧单文件 `policy.py`（6f96c4a 重构后冻结，运行时不可达）；`PolicyRegistry` 的四个注册 id 全部指向新包，YAML 因此零改动。

## 7. 下一步学习建议

本讲只回答了"策略必须提供什么"，还没有回答"这些方法内部到底怎么算"。接下来按顺序：

1. **u4-l2（causal 策略精读）**：`CausalLMActorCriticPolicy` 如何用 `past_model_kwargs` 做增量前向、`evaluate_actions` 与三份模型的张量流——本讲 4.1.3/4.2.3 已为它铺好所有接口与数据类知识；
2. **u4-l3（seq2seq 策略）**：对照 causal 看两族实现的输入构造差异（prompt 进编码器、context 进解码器），体会"同一契约、两种实现"的分层价值；
3. **u4-l4（HF generate 改造）**：`override_generation_routines` 的类替换技巧——本讲在 4.2.3 留下的"`raw_logits, _ = logits` 为什么是二元组"悬念在那里揭晓；
4. 若你关心断点续训，可提前跳读 [warm_start.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py) 中 `ActorCriticWarmStartMixin` 与 causal_policy.py:37 策略类第二个基类的关系（u6-l3 正式展开）。
