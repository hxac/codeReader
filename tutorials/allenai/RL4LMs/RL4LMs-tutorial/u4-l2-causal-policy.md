# 解码器-only 策略：CausalLMActorCriticPolicy

## 1. 本讲目标

上一讲（u4-l1）我们画出了所有 LM 策略的公共契约 `LMActorCriticPolicy`——8 个抽象方法、6 个输出数据类。本讲把镜头推近到第一个具体实现：**解码器-only（decoder-only）家族的 `CausalLMActorCriticPolicy`**，也就是 YAML 里 `policy.id: causal_lm_actor_critic_policy` 背后真正干活（u1-l3 合成任务用的就是它）的类。凡是 GPT-2 这种「从左到右逐 token 生成」的因果语言模型，在 RL4LMs 里都由它驱动。

学完本讲你应该能够：

1. 说出策略里**三份 GPT-2**（policy / value / ref）各自的用途，以及 value head 为什么接在最后隐藏状态上；
2. 解释 rollout 期间 `forward_policy` / `forward_value` / `get_log_probs_ref_model` 如何借 `past_model_kwargs`（KV 缓存）做到「每步只前向一个 token」；
3. 掌握 `evaluate_actions` 如何把 policy 前向与 value 前向**组合**成一次调用，供 PPO 的三类损失计算；
4. 看懂 **model parallel 与 DataParallel** 两条并行分支的选择逻辑与设备路由。

## 2. 前置知识

本讲在 u4-l1 的契约之上展开，并用到 u2-l3 的观测结构。以下概念先用一句话激活，细节讲到时再展开。

1. **actor-critic（演员-评论家）**：RL 里「策略」负责选动作（actor），同时再学一个「价值网络」估计当前状态的期望回报（critic），两者配合算优势（advantage）以降低策略梯度的方差。RL4LMs 的做法是：actor 就是一个 GPT-2，critic 是另一个 GPT-2 加一个一层线性头（value head）。
2. **KV 缓存（`past_key_values`）**：因果语言模型第 \(i\) 个位置的隐藏状态只依赖位置 \(\le i\) 的 token。因此生成第 \(t+1\) 个 token 时，前面所有位置算过的 K、V 向量不会变，可以缓存下来，每步只前向**新增的那个 token**。HuggingFace 的 `generate` 内部就是这么做的。
3. **左 padding 与「最后位置」**：u2-l3 讲过，RL4LMs 全程左 padding、有效内容右对齐。因此对张量取 `[:, -1, :]` 恒定指向「最新的 token」——这一讲会反复看到这个操作。
4. **参考模型（ref）与 KL 惩罚**：为了防止策略为刷奖励而「跑偏」，RL4LMs 在任务奖励之外，按 token 计算策略与冻结参考模型的 KL 偏差作为惩罚项。ref 模型是 policy 模型初始权重的**深拷贝**，永远不更新。
5. **术语提醒**：`log_prob` 指动作（token）在策略分布下的对数概率；`entropy` 是该分布的熵，衡量探索程度；`values` 是 critic 对状态价值的估计，形状多一维（每个状态一个标量）。

## 3. 本讲源码地图

| 文件 | 在本讲中的角色 |
| --- | --- |
| [rl4lms/envs/text_generation/policy/causal_policy.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py) | **主角**。`CausalLMActorCriticPolicy` 全部实现，共 605 行（后 290 行是 NLPO 用的 Masked 子类，留给 u5-l5） |
| [rl4lms/envs/text_generation/policy/base_policy.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py) | u4-l1 精读过的抽象基类；本讲引用它的 `__init__` 装配顺序、`generate` 与抽象方法签名 |
| [rl4lms/envs/text_generation/alg_wrappers.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py) | **调用方之一**（rollout 循环 `generate_batch`）：三个前向方法在哪被调、`past_model_kwargs` 怎么被链式传递、KL 奖励在哪算 |
| [rl4lms/algorithms/ppo/ppo.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py) | **调用方之二**（训练循环 `train()`）：`evaluate_actions` 的输出如何进 PPO 损失 |
| [rl4lms/envs/text_generation/warm_start.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py) | `ActorCriticWarmStartMixin`：`__init__` 末尾那个 `load_from_dict` 的来源（细节在 u6-l3） |
| [rl4lms/envs/text_generation/registry.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py) | YAML 里的字符串 id 如何映射到本类 |
| [scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml) | 本讲所有配置话题的落点：policy 块只有三个参数 |

阅读顺序建议：先 4.1（构建期）→ 4.2（rollout 期）→ 4.3（训练期）→ 4.4（设备编排）。这四个阶段正好对应 rollout 一次训练里时间上的先后。

## 4. 核心概念与源码讲解

### 4.1 三模型与 value head：`_build_model_heads` 如何装配同源三网络

#### 4.1.1 概念说明

RL 微调一个 GPT-2，为什么要在内存里同时放**三份**？

| 网络 | 来源 | 是否训练 | 在算法中的用途 |
| --- | --- | --- | --- |
| `_policy_model`（actor） | `from_pretrained` 加载 | ✅ 随梯度更新 | 选动作（生成 token）、提供 log_prob 与 entropy |
| `_value_model` + `_value_head`（critic） | 另一次 `from_pretrained` + 一层 `Linear` | ✅ 随梯度更新 | 估计状态价值 \(V(s_t)\)，供 GAE 算优势（u5-l1） |
| `_ref_model`（参考模型） | `deepcopy(_policy_model)` | ❌ 永久冻结 | 提供 `log π_ref`，供 KL 奖励约束策略别跑偏（u5-l2） |

三份模型**同源**（同一预训练权重出发）但**独立**：policy 和 value 各自加载一次，初始权重相同、之后各走各的梯度轨迹；ref 则是对 policy 的逐参数深拷贝，保证初始时刻两者输出**逐位一致**——这一点在综合实践里会被我们亲手验证。

value head 是唯一「新长出来」的模块：`nn.Linear(hidden_size, 1, bias=False)`。直觉是：critic 不需要重新学一门语言，它复用 LM 的全部表示能力，只在其背部接一个线性层，把「最后位置的隐藏状态」映射成一个标量——即「从当前状态出发、按当前策略继续生成，能拿到的期望总奖励」的估计。

#### 4.1.2 核心流程

构造函数链路（`__init__` → 基类 → 回调到子类）：

1. YAML 的 `policy.args` 被注册表解析成关键字参数，传入 [`CausalLMActorCriticPolicy.__init__`](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L38-L66)；
2. 它原封不动把参数传给基类 [`LMActorCriticPolicy.__init__`](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L102-L139)；
3. 基类依次做三件事：`_build_model_heads(model_name)` 建三份模型（L135）→ `_setup_optimizer` 建优化器（L136）→ 建 `CategoricalDistribution`（L137）；
4. `_build_model_heads` 是抽象方法，**回调**到本子类的实现（causal_policy.py L68-94）：加载 policy 模型 → 打 generate 补丁 → 加载 value 模型 → `deepcopy` 出 ref → 建 value head → 按 GPU 情况选择并行模式；
5. 回到子类 `__init__` 最后一行 `load_from_dict(state_dict)`（L66）：断点续训时从字典恢复权重，`state_dict=None` 时什么都不做（见 [warm_start.py:36-41](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py#L36-L41)，u6-l3 展开）。

YAML 到代码的对应关系（gpt2_ppo.yml 只有三个 policy 参数）：

| YAML 字段 | `__init__` 形参 | 作用 |
| --- | --- | --- |
| `model_name: gpt2` | `model_name` | 三份 GPT-2 的来源（[gpt2_ppo.yml:40](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L40)） |
| `apply_model_parallel: True` | `apply_model_parallel` | 并行分支开关（4.4 详讲，[gpt2_ppo.yml:41](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L41)） |
| `generation_kwargs` | `generation_kwargs` | rollout 时 `generate()` 的采样参数，如 `do_sample`、`max_new_tokens`（[gpt2_ppo.yml:42-44](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L42-L44)） |

而 id 字符串本身经 [registry.py:187](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L187) 的 `"causal_lm_actor_critic_policy": CausalLMActorCriticPolicy` 映射到本类——与 u6-l1 的装配链、u4-l1 的注册表机制完全一致。

#### 4.1.3 源码精读

**装载三份模型与 value head**（[causal_policy.py:68-79](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L68-L79)）：

```python
def _build_model_heads(self, model_name: str):
    self._policy_model = AutoModelForCausalLM.from_pretrained(model_name)
    self._policy_model.__class__ = override_generation_routines(
        type(self._policy_model)
    )

    self._value_model = AutoModelForCausalLM.from_pretrained(model_name)
    self._ref_model = deepcopy(self._policy_model).eval()

    self._value_head = nn.Linear(
        self._value_model.config.hidden_size, 1, bias=False
    )
```

逐行说明：

- **L69-72**：policy 模型加载后立刻被「打补丁」——把实例的 `__class__` 换成 `override_generation_routines(...)` 动态生成的类，其效果是让 `generate()` 额外返回每步的 raw/processed logits（u4-l1 的 `GenerationOutputs`、u4-l4 的主题）。**只有 policy 模型被补丁**；value 模型不需要 generate；ref 通过 `deepcopy` 继承了补丁后的类，但它从不 generate，补丁对它无影响。
- **L74**：value 模型是**独立的一次** `from_pretrained`，不是 policy 的拷贝——两者从同一预训练权重出发，但训练中各更新各的。
- **L75**：`deepcopy(self._policy_model).eval()`。深拷贝保证逐位一致（初始 KL 为 0 的前提）；`.eval()` 关闭 dropout——注意它**不冻结梯度**，`eval()` 与 `requires_grad` 是两回事（见小练习 3）。
- **L77-79**：value head 接在 `config.hidden_size`（GPT-2 为 768）上，输出 1 维、无偏置。它是策略对象里唯一新增的可训练顶层模块。

**装配顺序与优化器**（[base_policy.py:135-137](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L135-L137) 与 [base_policy.py:141-162](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L141-L162)）：基类先建模型再建优化器；优化器用 `_setup_optimizer` 把 `self.named_parameters()` 按「bias / LayerNorm 不衰减、其余带 weight_decay」分成两组交给 AdamW。这里有个读源码才能发现的细节：**ref 模型的参数也在优化器参数表里**——它们随 `nn.Module` 属性注册自动出现在 `named_parameters()` 中。但 rollout 全程在 `torch.no_grad()` 下（[alg_wrappers.py:185](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L185)），训练阶段 `evaluate_actions` 又不触达 ref，所以 ref 参数的 `.grad` 恒为 `None`，AdamW 会跳过它们——ref 因此在事实上冻结（代价是多占一份优化器状态）。

另外两个顺带观察：`lr_schedule` 形参在基类 `__init__` 中接收后**并未存储使用**（学习率调度由 SB3 的 `OnPolicyAlgorithm` 持有，训练时经 [ppo.py:186](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L186) 的 `self._update_learning_rate(self.policy.optimizer)` 直接步进策略自己的优化器）；`use_sde` 形参同样只是 SB3 兼容占位（[base_policy.py:126](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L126) 明确写了 Unused）。

#### 4.1.4 代码实践

本讲所有实践共用下面这段「装配 + 体检」脚本，后面各节的实验都在这个会话里继续。

1. **实践目标**：亲手构造策略对象，验证「三份独立模型 + ref 深拷贝 + value head 结构」。
2. **操作步骤**（示例代码，非项目原有文件；约需 1.5 GB 内存，CPU 即可，gpt2 需预先下载或可访问 HF 缓存）：

```python
import torch
from gym.spaces import Discrete
from rl4lms.envs.text_generation.policy.causal_policy import CausalLMActorCriticPolicy

policy = CausalLMActorCriticPolicy(
    observation_space=None,        # 仅被 SB3 BasePolicy 存储，策略自身不读它
    action_space=Discrete(50257),  # GPT-2 词表大小
    lr_schedule=lambda _: 1e-6,   # 未被基类使用，随便给
    model_name="gpt2",
    apply_model_parallel=False,   # CPU：两个并行分支都不会进入
)

count = lambda m: sum(p.numel() for p in m.parameters())
print("三份是不同对象：",
      len({id(policy._policy_model), id(policy._value_model), id(policy._ref_model)}) == 3)
print("参数量 policy/value/ref：", count(policy._policy_model),
      count(policy._value_model), count(policy._ref_model))     # 三者约 1.24 亿
print("value head：", policy._value_head)                        # Linear(768 -> 1, bias=False)
print("ref 处于 eval 模式：", policy._ref_model.training)         # False
print("ref 与 policy 初始权重逐位一致：",
      all(torch.equal(a, b) for a, b in zip(policy._policy_model.parameters(),
                                            policy._ref_model.parameters())))

# 优化器参数表：把 ref 也算进去了吗？
opt_params = sum(len(g["params"]) for g in policy.optimizer.param_groups)
print("优化器参数个数 == 策略全部参数个数：", opt_params == len(list(policy.parameters())))
```

3. **需要观察的现象**：三份模型参数量相同但对象不同；`value_head` 打印出 `Linear(in_features=768, out_features=1, bias=False)`；`_ref_model.training` 为 `False`；权重逐位一致性为 `True`；最后一行也为 `True`。
4. **预期结果**：全部布尔值为 `True`。注意 `observation_space=None` 依赖 SB3 1.5.1a5 的 `BasePolicy` 只存储空间不检查空间；若你的环境报错，可改传一个 gym `Dict` 观测空间（参照 u2-l2 中 `TextGenEnv` 的六键定义）——**待本地验证**。

#### 4.1.5 小练习与答案

**练习 1**：ref 为什么用 `deepcopy(self._policy_model)`，而不是再 `from_pretrained` 一次？

**答案**：三个理由。(1) `from_pretrained` 每次都从磁盘/缓存读权重，deepcopy 直接复制内存对象，更快；(2) 更重要的是**正确性**——deepcopy 保证 ref 与 policy 在初始时刻逐位一致，从而初始 KL 恰为 0，训练早期 KL 惩罚不会凭空产生噪声；(3) policy 已被打过 generate 补丁（L70-72），深拷贝自动继承补丁后的类，无需重复处理。

**练习 2**：value head 为什么输出 1 维、接在「最后隐藏状态」上？它估计的是什么量？

**答案**：它实现的是状态价值函数 \(V(s_t)\)——「从当前状态（prompt + 已生成前缀）出发、按当前策略走完整个 episode，期望拿到的总奖励」。状态是一个序列而非一个向量，所以先用 LM 把整个序列压缩成最后位置的隐藏状态（左 padding 保证 `[:, -1, :]` 恰好是最新有效 token），再用线性层映射成标量；输出 1 维是因为价值是标量，`bias=False` 只是精简（线性回归的截距对价值估计并非必需）。

**练习 3**：`self._ref_model = deepcopy(...).eval()` 中的 `.eval()` 能冻结参数吗？ref 的参数在优化器里为什么不会被更新？

**答案**：不能。`.eval()` 只切换**前向行为**（关 dropout / batchnorm 统计），与梯度无关；冻结梯度需要 `requires_grad_(False)`。ref 参数不被更新的真正原因是：所有触及 ref 的前向都在 `torch.no_grad()` 下运行、训练阶段不调用 ref，因此其参数的 `.grad` 恒为 `None`，AdamW 的 `step()` 会自动跳过无梯度参数。这也解释了 [causal_policy.py:228](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L228) 为什么在每次调用 `get_log_probs_ref_model` 时都要**再**执行一次 `self._ref_model.eval()`——防止任何外部 `.train()` 调用悄悄打开 ref 的 dropout。

### 4.2 增量前向与缓存：rollout 期的三路前向与 `past_model_kwargs`

#### 4.2.1 概念说明

rollout（采样经验）是 on-policy RL 的第一阶段：策略与环境交互，把 `(状态, 动作, 奖励, 价值, log_prob)` 存进 buffer。RL4LMs 的 rollout 主链路在 [alg_wrappers.py 的 `generate_batch`](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L141-L163)（u5-l1 精读），本讲只关注其中每一步都要做的**三路前向**：

1. `forward_policy(obs, action)` → 当前策略下这个 token 的 log_prob（以及熵）；
2. `forward_value(obs)` → 当前状态的价值估计；
3. `get_log_probs_ref_model(obs, action)` → 冻结参考模型下同一 token 的 log_prob。

三路前向每步都调、每步都要过一遍大模型——如果每步都把「prompt + 已生成前缀」整段重新前向，一个 20 步的 episode 就要重复计算几十次整个序列。**增量前向**（KV 缓存）把每步的前向量从 \(O(L)\) 个位置降到 \(O(1)\) 个位置：

\[ \text{因果性：} \quad h_i \text{ 只依赖 } x_{\le i} \implies \text{追加新 token 时旧的 } K,V \text{ 全部可复用} \]

RL4LMs 没有自己实现缓存机制，而是把 HF 的两个原生工具串起来：`prepare_inputs_for_generation`（发现 kwargs 里有 `past_key_values` 时只喂最后一个 token）与 `_update_model_kwargs_for_generation`（把新算出的 KV 与增长后的 attention_mask 写回 kwargs）。策略类做的只是**把这份叫 `past_model_kwargs` 的字典在调用之间链式传递**。

一个容易误解的点：rollout 并不是「边生成边前向」。实际顺序是——先用 HF `generate` **一次性整批生成**完所有 token（[alg_wrappers.py:158-163](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L158-L163)），然后**逐步回放**：每步把 obs 和该步动作喂给三路前向，只为拿逐步的 log_prob / value / ref_log_prob（这些正是 HF generate 不好直接批量给全的量，且 value/ref 需要另两份模型来算）。回放循环把 generate 期算好的逐步 log_prob 直接丢弃（[alg_wrappers.py:177-179](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L177-L179) 里它被绑到 `_`）。

#### 4.2.2 核心流程

一次 `generate_batch` 的逐步回放（`B = n_envs`，gpt2_ppo.yml 里为 10）：

```text
# 整批生成（略，u5-l1 的主题）
policy_past_state = None; value_past_state = None; ref_past_state = None   # 每批重置
for 第 t 步的动作 action_t in generate 输出:
    with torch.no_grad():                       # rollout 不建计算图
        po = forward_policy(obs_t, action_t, policy_past_state)
        vo = forward_value(obs_t, value_past_state)
        ro = get_log_probs_ref_model(obs_t, action_t, ref_past_state)
        policy_past_state = po.past_model_kwargs   # 三份缓存各自链式相传
        value_past_state   = vo.past_model_kwargs
        ref_past_state     = ro.past_model_kwargs

        kl_div    = po.raw_log_probs - ro.log_probs          # 逐步 KL 偏差
        kl_reward = -kl_coeff * kl_div                        # KL 奖励（负号：越偏越罚）
    new_obs, task_reward, done, info = env.step(action_t)     # 任务奖励
    total_reward = task_reward + kl_reward                    # 总奖励
    # (obs, action, log_prob, value, total_reward) → TransitionInfo → buffer（u5-l1）
```

每个前向方法内部的固定套路（以 `forward_policy` 为例）都是同一模式：

```text
1. 取 obs 的两个张量：input_encoded_pt、input_attention_mask_pt
2. past_model_kwargs 为空 → 只带 attention_mask（KV 缓存还不存在）
3. prepare_inputs_for_generation(input_ids, **kwargs)   # 有缓存时只喂最后一个 token
4. model(output_hidden_states=True, **model_inputs)
5. logits[:, -1, :] → CategoricalDistribution → entropy、log_prob(动作)
6. _update_model_kwargs_for_generation(...) 更新 kwargs → 存进输出 dataclass
```

KL 奖励的公式（与 u5-l2 呼应，对应 [alg_wrappers.py:237-239](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L237-L239)）：

\[ r^{KL}_t = -\beta_t \big( \log \pi_\theta(a_t \mid s_t) - \log \pi_{\text{ref}}(a_t \mid s_t) \big) \]

其中 \(\beta_t\) 是 KL 控制器的自适应系数。注意式子里用的是 **raw** 通道的 log_prob——u4-l1 讲过 `PolicyOutput` 有 raw / processed 两条通道；对未掩码的 causal 策略两者数值相同（见下文 L158-164），设计成两条通道是为 NLPO 的动作掩码预留的（u5-l5）。

#### 4.2.3 源码精读

**`forward_policy`**（[causal_policy.py:116-166](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L116-L166)）：

```python
input_ids = obs["input_encoded_pt"].int()
attention_mask = obs["input_attention_mask_pt"]

if not past_model_kwargs:
    # take attention mask only for the first step
    # for subsequent steps, update_model_kwargs will handle it
    past_model_kwargs = {"attention_mask": attention_mask}
model_inputs = self._prepare_inputs_for_model(
    self._policy_model, input_ids, past_model_kwargs
)
output = self._policy_model(output_hidden_states=True, **model_inputs)

next_token_logits = output.logits[:, -1, :]
dist = self._action_dist.proba_distribution(action_logits=next_token_logits)
entropy = dist.entropy()
log_prob = dist.log_prob(actions)
```

- **L126-131**：`if not past_model_kwargs`——只有**第一步**（kwargs 为 `None`/空）才从 obs 取 attention_mask 初始化；之后每步用的都是上一步 `_update_model_kwargs_for_generation` 更新过的字典（里面的 attention_mask 已随生成自动增长）。
- **L140**：`logits[:, -1, :]` 无缓存与有缓存时**都正确**：无缓存时喂了整段序列，取最后位置；有缓存时只喂了最后一个 token，logits 序列长度为 1，`[-1]` 同样指向它。左 padding（u2-l3）保证最后列恒是最新有效 token。
- **L141-145**：`_action_dist` 是基类构造的 SB3 `CategoricalDistribution`（[base_policy.py:137](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L137)），对整个词表的 logits 建分布后取「实际动作」的 log_prob——`动作 = 从 50257 维分布里挑一个 token` 的形式化。
- **L148-156**：调用 HF 的 `_update_model_kwargs_for_generation` 把新的 KV 写回 kwargs（`unwrap_model` 是为了兼容 DataParallel 包装，4.4 详讲）。
- **L158-164**：`PolicyOutput` 的 raw 与 processed 两条通道被赋了**同一个** `log_prob`——causal 未掩码策略不做任何 logits 后处理，所以两通道相等；掩码版（u5-l5）在此处分道扬镳。

**`forward_value`**（[causal_policy.py:168-206](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L168-L206)）：与上面完全同构（输入准备、增量、kwargs 更新都一样），差别只在「读 logits 的头」换成了「读隐藏状态的 value head」：

```python
output = self._value_model(output_hidden_states=True, **model_inputs)
last_tokens_hidden = output.hidden_states[-1][:, -1, :].to(self.device)
values = self._value_head.forward(last_tokens_hidden)
```

[causal_policy.py:190-191](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L190-L191)：取**最后一层**（`hidden_states[-1]`）在**最后位置**（`[:, -1, :]`）的隐藏状态——形状 `(B, 768)`——过 value head 得 `(B, 1)` 的价值。`.to(self.device)` 是为 model parallel 准备的：分卡时隐藏状态可能落在与 value head 不同的 GPU 上（4.4）。

**`get_log_probs_ref_model`**（[causal_policy.py:222-255](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L222-L255)）：

```python
self._ref_model = self._ref_model.eval()          # L228：每次调用都重新确保 eval
...
output = self._ref_model(output_hidden_states=True, **model_inputs)
next_token_logits = output.logits[:, -1, :]
dist = self._action_dist.proba_distribution(action_logits=next_token_logits)
log_prob = dist.log_prob(action)
```

与前两个方法的三点差异：**(1)** L228 防御性地在每次调用时重新 `.eval()`（防止外部 `policy.train()` 递归打开 ref 的 dropout，见 4.1.5 练习 3）；**(2)** 没有 `.int()` 类型转换（[L230](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L230) 对比 [L122](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L122)——无伤大雅的不一致，`torch.int` 本就是 int64）；**(3)** 不需要 entropy 和隐藏状态，只取 log_prob。

**调用方的拼装**（[alg_wrappers.py:193-239](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L193-L239)）：`get_policy_kwargs`（[L124-139](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L124-L139)）把 `(obs, action, past_state)` 打包成关键字参数；随后 `kl_div = raw_log_probs - ref_log_probs`（[L238](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L238)）、`kl_rewards = -1 * self._kl_controller.kl_coeff * kl_div`（[L239](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L239)）。三个 past_state 变量在 [L168-170](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L168-L170) 每批开始时清零，之后在 [L196-230](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L196-L230) 各自回填、逐步相传。

**形状约定速查**（B 为批量，rollout 时 = n_envs）：

| 方法 | 返回类型 | 关键字段 | 形状 |
| --- | --- | --- | --- |
| `forward_policy` | `PolicyOutput` | `raw_log_probs` / `log_probs` / `entropy` | `(B,)` |
| `forward_value` | `ValueOutput` | `values` | `(B, 1)` |
| `get_log_probs_ref_model` | `RefPolicyOutput` | `log_probs` | `(B,)` |
| 三者共有 | — | `past_model_kwargs` | dict（含 attention_mask、past_key_values 等） |

#### 4.2.4 代码实践

1. **实践目标**：验证「KV 缓存增量前向」与「整段重算」给出相同的 log_prob，并亲眼看到 `past_model_kwargs` 里长什么样。
2. **操作步骤**（示例代码，沿用 4.1.4 构造的 `policy`）：

```python
from transformers import AutoTokenizer
tokenizer = AutoTokenizer.from_pretrained("gpt2")

enc = tokenizer("One two three", return_tensors="pt")   # batch 维 = 1
obs = {"input_encoded_pt": enc.input_ids,                # (1, L)
       "input_attention_mask_pt": enc.attention_mask}    # (1, L)
action = torch.tensor([tokenizer.encode(" four")[0]])    # 任意 token id，形状 (1,)

# 第 1 步：不传缓存 —— 等价 episode 第一步（past_state=None）
po1 = policy.forward_policy(obs, action)
past = po1.past_model_kwargs
print("缓存键：", list(past.keys()))   # 预期含 attention_mask 与 past_key_values（待本地验证）

# 第 2 步：模拟 Observation.update —— 把已生成 token 追加为新观测的最右列
obs2 = {
    "input_encoded_pt": torch.cat([enc.input_ids, action.view(1, 1)], dim=1),
    "input_attention_mask_pt": torch.cat(
        [enc.attention_mask, torch.ones(1, 1, dtype=torch.long)], dim=1),
}
action2 = torch.tensor([tokenizer.encode(" five")[0]])

po2_cached = policy.forward_policy(obs2, action2, past_model_kwargs=past)  # 增量：只算新 token
po2_full   = policy.forward_policy(obs2, action2)                        # 整段重算
print("增量前向 log_prob：", po2_cached.log_probs.item())
print("整段重算 log_prob：", po2_full.log_probs.item())
print("差值：", abs(po2_cached.log_probs.item() - po2_full.log_probs.item()))
```

3. **需要观察的现象**：`past` 的键名（本地 transformers==4.18.0 下具体键名**待本地验证**）；两种方式的 log_prob 数值。
4. **预期结果**：差值为 0 或浮点噪声量级（两者数学上等价：因果注意力下历史位置的输出不变，只是计算路径不同）。若差值明显非 0，检查是否误把第 1 步的 obs 用到了第 2 步。

#### 4.2.5 小练习与答案

**练习 1**：第一步的 `past_model_kwargs` 里只有 attention_mask、没有 `past_key_values`，为什么？

**答案**：KV 缓存是前向的**产物**，第一步之前模型什么都没算过，没有可缓存的历史。所以第一步必须把完整序列喂进去（`prepare_inputs_for_generation` 在无缓存时会喂整段），从前向输出中生成第一份 KV；从第二步起这份缓存才存在、才会被更新与复用。

**练习 2**：rollout 循环里 policy / value / ref 用了三个独立的 past_state 变量，能不能只维护一份共享缓存？

**答案**：不能。KV 缓存的内容由**各自模型的参数**决定：训练开始后 policy 的参数在变，value 的参数也在独立地变，ref 冻结在初始权重。同一份输入在不同参数的模型里产生的 K、V 不同，三路前向必须各配一份缓存。这也是 [alg_wrappers.py:168-170](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L168-L170) 声明三个变量、并在 [L196-L230](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L196-L230) 里各自回填的原因。

**练习 3**：`output.logits[:, -1, :]` 这一行在有缓存和无缓存时语义有何不同？为什么结果都对？

**答案**：无缓存时输入是整段 `(B, L)` 序列，logits 形状 `(B, L, V)`，`[:, -1, :]` 取最后位置（即「下一个 token」的分布）；有缓存时 `prepare_inputs_for_generation` 只喂最后一个 token，logits 形状 `(B, 1, V)`，`[:, -1, :]` 取这个唯一的元素。两者都指向「基于 prompt + 已生成前缀、预测下一个 token」的分布，前者靠下标对齐、后者靠缓存对齐。

### 4.3 `evaluate_actions`：训练阶段如何组合 policy 与 value 前向

#### 4.3.1 概念说明

rollout 结束后，PPO 要在**同一批经验**上做多轮梯度更新（`n_epochs` × 若干 minibatch）。但注意一个关键事实：**第一次梯度更新之后，策略参数就变了**。PPO 的核心公式需要「新参数下重新评估旧动作」：

\[ \rho_t = \exp\big( \log \pi_{\theta_{\text{new}}}(a_t \mid s_t) - \log \pi_{\theta_{\text{old}}}(a_t \mid s_t) \big) \]

其中 \(\log \pi_{\theta_{\text{old}}}\) 是 rollout 时算好、存进 buffer 的 `old_log_prob`（4.2 的产出），而 \(\log \pi_{\theta_{\text{new}}}\) 必须在**当前参数**下、对 buffer 里的每个 `(状态, 动作)` 重算一遍——这正是 `evaluate_actions` 的职责：**一次调用同时产出 value、log_prob、entropy 三样东西**，分别喂给 PPO 的三类损失。它与 rollout 前向用的是同一对模型（policy 模型 + value 模型）与几乎同一套代码，唯一区别是**梯度开、缓存关**。

| 维度 | rollout（4.2） | 训练（4.3） |
| --- | --- | --- |
| 调用方法 | `forward_policy` / `forward_value` / `get_log_probs_ref_model` | `evaluate_actions` |
| 梯度 | `torch.no_grad()`（[alg_wrappers.py:185](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L185)） | 正常建图，需反传 |
| KV 缓存 | 链式复用 | 不用（minibatch 是乱序抽样的转移，序列上不连续，缓存无从复用） |
| 参数 | 采样时的旧参数 | 正在更新的新参数 |
| 输出去向 | buffer（`old_log_prob`、`values` 等） | PPO 损失 |

#### 4.3.2 核心流程

`evaluate_actions` 的实现极简（组合器模式）：

```text
evaluate_actions(obs, actions):
    policy_outputs = forward_policy(obs=obs, actions=actions)   # 不传 past → 整段前向
    value_outputs = forward_value(obs)                           # 同上
    return EvaluateActionsOutput(values, log_prob, entropy)
```

调用方 PPO 的 minibatch 循环（[ppo.py:204-292](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L204-L292)）把三者各派一个用场：

1. `ratio = exp(log_prob − old_log_prob)`（[L226](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L226)）→ 策略损失（clip surrogate，[L234-237](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L234-L237)）；
2. `values` → 价值损失（MSE，[L255](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L255)）；
3. `entropy` → 熵正则（[L263](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L263)）；
4. 总损失 `policy_loss + ent_coef * entropy_loss + vf_coef * value_loss`（[L267](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L267)），`loss.backward()` 后用**策略自己的优化器**步进（[L287-292](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L287-L292)——就是 4.1 里 `_setup_optimizer` 建的那个）。

另有几个值得记下的细节：

- **dropout 全程关闭**：SB3 原版 PPO 会先 `set_training_mode(True)`，RL4LMs 把这行**注释掉了**（[ppo.py:183-184](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L183-L184)，a2c.py:133、trpo.py:236、nlpo.py:318 同样），而 wrapper 在 rollout 前主动 `set_training_mode(False)`（[alg_wrappers.py:367](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L367)）。于是 GPT-2 的 dropout 在采样和训练两个阶段都关闭——梯度反传照常进行（dropout 是前向随机性，与梯度无关），但前向是确定性的。
- **不变量注释**：[ppo.py:227-231](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L227-L231) 保留（注释状态）了 SB3 的断言：第一次迭代时 ratio 应为 1、values 应等于 buffer 里的旧值——「参数没动过 → 新旧前向一致」。由于 dropout 也关着，RL4LMs 里这个不变量比 SB3 原版更严格地成立。
- **编外方法**：`get_distribution`（[causal_policy.py:281-309](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L281-L309)，整段前向返回分布，`detach` 控制是否切断梯度）与 `predict_values`（[L311-312](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L311-L312)）不在 8 个抽象方法之列——它们是 TRPO 需要的（[trpo.py:275](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L275)、[trpo.py:382](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/trpo/trpo.py#L382)），印证了 u4-l1 说的「契约只是最小公倍数」。

#### 4.3.3 源码精读

**组合器本体**（[causal_policy.py:208-220](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L208-L220)）：

```python
def evaluate_actions(self, obs, actions) -> EvaluateActionsOutput:
    policy_outputs = self.forward_policy(obs=obs, actions=actions)
    value_outputs = self.forward_value(obs)
    eval_outputs = EvaluateActionsOutput(
        values=value_outputs.values,
        log_prob=policy_outputs.log_probs,
        entropy=policy_outputs.entropy,
    )
    return eval_outputs
```

这段代码「什么都没做」——它不传 `past_model_kwargs`（4.2 里它是可选参数，缺省为 `None`，于是走整段前向的分支），不碰 ref（KL 只在 rollout 时按 token 计算），只是把两个已精读过的前向**重新组合**并打包成 `EvaluateActionsOutput`。这正是好抽象的味道：训练阶段与采样阶段共用同一套前向代码，只在「梯度、缓存、参数新旧」三个维度上不同。

**调用方**（[ppo.py:215-218](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L215-L218)）：

```python
evaluation_output: EvaluateActionsOutput = self.policy.evaluate_actions(
    rollout_data.observations, actions)
values, log_prob, entropy = (evaluation_output.values,
                             evaluation_output.log_prob, evaluation_output.entropy)
values = values.flatten()      # (B, 1) -> (B,)
```

注意 `actions` 在 [L207-209](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L207-L209) 先被 `.long().flatten()`——buffer 里离散动作以 float 存储、形状带冗余维，这里转回 `(B,)` 的 int64，正好匹配 4.2 练习 3 里的形状约定。

#### 4.3.4 代码实践

1. **实践目标**：亲手调用 `evaluate_actions`，验证「批量形状」与「初始 ratio=1 不变量」，并对比梯度开关。
2. **操作步骤**（示例代码，沿用前面的 `policy`、`obs`、`action`）：

```python
# 组一个 batch=2 的 minibatch（真实训练中 batch_size=64，样本来自 buffer 乱序抽样）
batch_obs = {"input_encoded_pt": obs["input_encoded_pt"].repeat(2, 1),
             "input_attention_mask_pt": obs["input_attention_mask_pt"].repeat(2, 1)}
batch_actions = action.repeat(2)

with torch.no_grad():                                  # 模拟 rollout：旧参数、无梯度
    old = policy.forward_policy(batch_obs, batch_actions)

eval_out = policy.evaluate_actions(batch_obs, batch_actions)   # 模拟训练：有梯度
print("values：", eval_out.values.shape)      # 预期 (2, 1)
print("log_prob：", eval_out.log_prob.shape)  # 预期 (2,)
print("entropy：", eval_out.entropy.shape)    # 预期 (2,)
print("训练态带计算图：", eval_out.log_prob.grad_fn is not None)   # True
print("rollout 态无计算图：", old.log_probs.grad_fn is None)       # True

ratio = torch.exp(eval_out.log_prob - old.log_probs)    # ppo.py:226 同款
print("初始 ratio：", ratio)   # 参数没变过 → 预期 ≈ 1.0
```

3. **需要观察的现象**：三个输出的形状；`grad_fn` 的有无；ratio 的数值。
4. **预期结果**：形状如注释所列；`ratio` 两个元素都极接近 1.0（此刻参数未更新，且 dropout 关闭、前向确定性）。真实训练第一次迭代满足同样不变量（[ppo.py:227-231](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L227-L231) 被注释掉的 assert 检查的就是它）。若 ratio 偏离 1，说明两次前向之间有随机性（比如有人打开了 `.train()`）。

#### 4.3.5 小练习与答案

**练习 1**：rollout 时已经算过每个动作的 log_prob 并存进 buffer，为什么训练时还要用 `evaluate_actions` 重算一遍？

**答案**：buffer 里的是 \(\log \pi_{\theta_{\text{old}}}\)——采样那一刻的参数下的概率。PPO 在一批数据上做 `n_epochs` 轮更新，从第一轮起参数就变了，重要性比值 \(\rho_t = \pi_{\theta_{\text{new}}}/\pi_{\theta_{\text{old}}}\) 必须用**当前**参数重算分子；同理 value 和 entropy 也要在新参数下评估。这就是「on-policy 采样 + 近似 off-policy 修正」的意义（u5-l3 展开）。

**练习 2**：`evaluate_actions` 为什么不传 `past_model_kwargs`？这会导致什么计算代价？

**答案**：KV 缓存要求逐步**连续**生成（第 t 步的缓存来自第 t−1 步），而 minibatch 里的转移是从整个 buffer 里**乱序抽样**的（[ppo.py:204](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L204) 的 `rollout_buffer.get(self.batch_size)`），彼此在序列上不相邻，缓存无从复用。代价是每个 minibatch 样本都要整段前向（\(O(L)\) 而非 \(O(1)\)），这是 PPO 这类「反复重放」算法用简单性换来的计算成本。

**练习 3**：RL4LMs 注释掉了 `self.policy.set_training_mode(True)`（[ppo.py:183-184](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L183-L184)），对训练有什么实际影响？

**答案**：模型在整个 rollout 和训练期间都保持 eval 模式，GPT-2 的三种 dropout（embedding / attention / residual）全部关闭。好处：(1) 前向确定性，让「初始 ratio=1」「KL 精确为 0」这类不变量严格成立；(2) 训练信号更稳定（不会因 dropout 噪声使 PPO 的近似 KL 早停误判）。代价：失去了 dropout 这个隐式正则化手段。由于梯度反传不受 eval 模式影响，梯度更新照常进行。

### 4.4 并行模式选择：model parallel 与 DataParallel

#### 4.4.1 概念说明

RL4LMs 面向的模型从 GPT-2（约 1.24 亿参数）到偏好奖励用的 T5-11B 不等，「多卡怎么摆模型」必须可配置。代码里两条路线是**互斥分支**（[causal_policy.py:82-94](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L82-L94)）：

| | model parallel（模型并行） | DataParallel（数据并行） |
| --- | --- | --- |
| 切分对象 | **一个模型**按层拆到多张卡 | 模型**复制**到每张卡，切分的是**批量** |
| 适用场景 | 单卡放不下的大模型（如 T5-11B） | 模型放得下、想提高吞吐 |
| HF 支持 | `model.parallelize()`（GPT-2 / T5 等实现了该方法） | `torch.nn.DataParallel` 包装 |
| 一个样本的流向 | 沿多卡**串行**流动（流水线） | 各卡**并行**处理各自样本，梯度在主卡归约 |

选择逻辑是「**用户开关 × 模型能力**」：`apply_model_parallel=True` **且** `model.is_parallelizable`（即模型类实现了 `parallelize()`，如 GPT-2、T5）才走模型并行；否则（包括 `apply_model_parallel=False`）一律退到 DataParallel。两份前向张量的「入户路由」也随之不同：模型并行时数据要送到**第一张卡**（`transformer.first_device`），DataParallel 时送到主卡（`"cuda"`）。

#### 4.4.2 核心流程

```text
_build_model_heads 尾部（仅当 torch.cuda.is_available()）:
    if apply_model_parallel and 模型.is_parallelizable:
        三份模型 .parallelize()          # 按层切到多卡
        value_head .to(第一张卡)
    else:
        三份模型 + value_head 包进 torch.nn.DataParallel
每次前向（_prepare_inputs_for_model）:
    if 模型并行: 所有输入张量 .to(model.transformer.first_device)   # 送到第一张卡
    else:        原样返回（DataParallel 自己分发）
生成时（get_policy_first_device）:
    模型并行 → transformer.first_device；否则 → "cuda"
```

`get_policy_first_device()` 被 `generate()` 用来决定输入张量搬到哪（[base_policy.py:229-231](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L229-L231) 的 `input_ids.to(self.get_policy_first_device())`）——流水线并行的入口必须是第一张卡，所以整批生成前要做这次搬运。

#### 4.4.3 源码精读

**分支选择**（[causal_policy.py:81-94](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L81-L94)）：

```python
if torch.cuda.is_available():
    if self._apply_model_parallel and self._policy_model.is_parallelizable:
        self._policy_model.parallelize()
        self._ref_model.parallelize()
        self._value_model.parallelize()
        self._value_head = self._value_head.to(self.device)
    else:  # else defaults to data parallel
        self._policy_model = torch.nn.DataParallel(self._policy_model)
        self._ref_model = torch.nn.DataParallel(self._ref_model)
        self._value_model = torch.nn.DataParallel(self._value_model)
        self._value_head = torch.nn.DataParallel(self._value_head.to(self.device))
```

外层条件 `torch.cuda.is_available()` 保证 **CPU 环境两个分支都不进**（这也正是本讲所有实践能在 CPU 上跑的原因）。模型并行分支里三份模型分别 `parallelize()`；value head 单独 `.to(self.device)`（`self.device` 来自 SB3 `BasePolicy`，即主卡）。

**`unwrap_model` 与输入路由**（[causal_policy.py:96-114](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L96-L114)）：

```python
model_inputs = unwrap_model(model).prepare_inputs_for_generation(
    input_ids, **model_kwargs
)
if self._apply_model_parallel and unwrap_model(model).is_parallelizable:
    # if model is in parallel mode, move the tensors to the first device
    model_inputs = {
        key: value.to(model.transformer.first_device)
        if isinstance(value, torch.Tensor) else value
        for key, value in model_inputs.items()
    }
```

`unwrap_model` 是 HF 提供的「脱掉 DataParallel 外壳」工具——`prepare_inputs_for_generation` 是模型类的方法，必须用真身调用。随后若处于模型并行，把所有输入张量搬到 `transformer.first_device`（流水线入口卡）。

**设备路由与 `to()` 特判**（[causal_policy.py:257-263](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L257-L263)、[causal_policy.py:274-279](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L274-L279)）：

```python
def get_policy_first_device(self):
    return (self._policy_model.transformer.first_device
            if self._apply_model_parallel
            and unwrap_model(self._policy_model).is_parallelizable
            else "cuda")

def to(self, device: str):
    if self._apply_model_parallel:
        self._value_head = self._value_head.to(device)
        return self
    else:
        return super().to(device)
```

`to()` 的特判动机：SB3 的 `OnPolicyAlgorithm` 构造策略后会调用 `self.policy.to(self.device)`，把整个策略模块搬到指定设备。对已 `parallelize()` 的模型再做整体 `.to()` 会把切好的权重**重新搅到一张卡上**、破坏切分——所以模型并行时只移动 value head 这个单层模块，其余不动。

顺带一提 [base_policy.py:216-226](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L216-L226) 的 causal 特调：`generate` 若带 `min_length`，causal LM 会把它改写成「输入长度 + min_length」——因为 causal 模型把 prompt 和生成内容算在**同一条序列**里，而 min_length 在 HF 语义里是整条序列的下限（seq2seq 模型则无此问题，见 u4-l3）。

#### 4.4.4 代码实践

多卡实验需要 GPU 集群，本节给出「CPU 可做的观察 + 纯代码跟踪」两部分。

1. **实践目标**：确认 CPU 下并行分支被完全跳过；跟踪多卡场景下张量的搬运路径。
2. **操作步骤**（示例代码，沿用 4.1.4 的 `policy`）：

```python
print("gpt2 实现 parallelize()：", hasattr(policy._policy_model, "parallelize"))  # True
print("is_parallelizable：", policy._policy_model.is_parallelizable)  # 待本地验证（预期 True）
print("策略所在设备：", policy.device)   # CPU 上为 cpu
```

   再做纯代码跟踪（不改任何文件，只读代码回答）：(a) 在 [causal_policy.py:82](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L82) 的条件里，哪个子条件在 CPU 上先短路？(b) 若单卡 GPU + gpt2 + `apply_model_parallel=True`，会走哪个分支？(c) 找出 `_prepare_inputs_for_model` 中张量搬运的目标设备表达式。
3. **需要观察的现象**：`is_parallelizable` 的取值；CPU 上策略构造后模型参数确实都在 CPU（`next(policy._policy_model.parameters()).device`）。
4. **预期结果**：(a) `torch.cuda.is_available()` 为 False，整个分支跳过；(b) 走 model parallel 分支（gpt2 具备 `parallelize()`，单卡上 `parallelize()` 的行为以本地 transformers==4.18.0 为准——**待本地验证**）；(c) `model.transformer.first_device`。另外注意：`get_policy_first_device()` 在 else 分支返回字面量 `"cuda"`，意味着 `generate()` 的设备路由**假定 CUDA 存在**；纯 CPU 环境下能否跑完整训练（走 generate 的完整 rollout）**待本地验证**——本讲实践绕开 `generate`、只驱动三个前向方法，CPU 一定可行。

#### 4.4.5 小练习与答案

**练习 1**：model parallel 和 DataParallel 各解决什么问题？给一个各自适用的具体场景。

**答案**：model parallel 解决「**一个模型放不进一张卡**」的问题——把层拆到多张卡上串行流动，例如用 T5-11B 做偏好奖励（u3-l4）时单卡放不下，必须 `parallelize()`。DataParallel 解决「**模型放得下但吞吐不够**」的问题——复制模型、按 batch 切分并行，例如多卡训练 GPT-2 时提高每步能并行的样本数。前者是「纵向切模型」，后者是「横向切数据」。

**练习 2**：为什么 `to()` 要在 `apply_model_parallel` 时只移动 value head？

**答案**：`parallelize()` 已经把三份大模型按层切到了不同卡上，并记录了每层的归属设备；如果再对整个策略模块执行标准的 `nn.Module.to(device)`，PyTorch 会把**所有**参数搬到同一张目标卡——等于撤销切分，轻则显存爆掉、重则破坏流水线。value head 是个独立的单层 `Linear`，不参与 `parallelize()`，所以可以安全地单独 `.to(device)`；DataParallel 分支则无此问题（模型整体在一卡上），照常调用 `super().to(device)`。

**练习 3**：`_prepare_inputs_for_model` 为什么同时出现在 4.2 的三个前向方法里？它做的两件事分别服务于谁？

**答案**：三路前向都要把 `(input_ids, past_model_kwargs)` 变成模型真正接受的 `model_inputs`，所以共用这个辅助方法。第一件事 `unwrap_model(model).prepare_inputs_for_generation(...)` 服务于**KV 缓存语义**（有缓存时只喂最后一个 token）——`unwrap_model` 服务于 **DataParallel 包装**（外壳上没有模型类的方法）；第二件事把张量搬到 `first_device` 服务于**模型并行的流水线入口**。

## 5. 综合实践

本讲的收官任务对应规格中的实践要求：**直接实例化 `CausalLMActorCriticPolicy`（gpt2），用一条合成观测分别调用 `forward_policy` / `forward_value` / `get_log_probs_ref_model`，打印 log_prob、value、ref_log_prob 的形状，并核对 `kl_div = raw_log_prob − ref_log_prob` 的数值**。这相当于把 rollout 循环（[alg_wrappers.py:185-239](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L185-L239)）的「单步核心」抽出来亲手执行一遍。

完整脚本（示例代码；CPU 即可，约需 1.5 GB 内存与预下载的 gpt2）：

```python
import torch
from gym.spaces import Discrete
from transformers import AutoTokenizer
from rl4lms.envs.text_generation.policy.causal_policy import CausalLMActorCriticPolicy

# ① 装配策略 —— 等价于 gpt2_ppo.yml 的 policy 块 + registry 的装配结果
policy = CausalLMActorCriticPolicy(
    observation_space=None, action_space=Discrete(50257),
    lr_schedule=lambda _: 1e-6, model_name="gpt2", apply_model_parallel=False,
)

# ② 一条合成观测：仅 forward 系列方法只读这两个键（真实训练中由 Observation.to_dict 提供，u2-l3）
tokenizer = AutoTokenizer.from_pretrained("gpt2")
enc = tokenizer("One two three", return_tensors="pt")
obs = {"input_encoded_pt": enc.input_ids,                # (1, L) int64
       "input_attention_mask_pt": enc.attention_mask}
action = torch.tensor([tokenizer.encode(" four")[0]])    # (1,) 一个 token id 即一个动作

# ③ 三路前向（对应 rollout 单步；no_grad 模拟 alg_wrappers.py:185 的执行环境）
with torch.no_grad():
    po = policy.forward_policy(obs, action)
    vo = policy.forward_value(obs)
    ro = policy.get_log_probs_ref_model(obs, action)

print("log_prob     形状：", po.log_probs.shape)      # torch.Size([1])
print("value       形状：", vo.values.shape)          # torch.Size([1, 1])
print("ref_log_prob 形状：", ro.log_probs.shape)      # torch.Size([1])
print("entropy     形状：", po.entropy.shape)          # torch.Size([1])
print("past_model_kwargs 键：", list(po.past_model_kwargs.keys()))

# ④ 核对 KL —— alg_wrappers.py:238-239 的同款计算
kl_div = po.raw_log_probs - ro.log_probs
kl_reward = -0.02 * kl_div          # gpt2_ppo.yml 的 kl_div.coeff
print("kl_div =", kl_div.item(), " kl_reward =", kl_reward.item())

# ⑤（可选）打开 train 模式再算一次，理解 4.3 的「dropout 全程关闭」设计
policy.train()                      # 递归打开所有子模块的 train 模式（含 ref）
po_t = policy.forward_policy(obs, action)
ro_t = policy.get_log_probs_ref_model(obs, action)   # L228 会把 ref 拉回 eval
print("train 模式下 kl_div =", (po_t.raw_log_probs - ro_t.log_probs).item())
```

**观察与预期**：

1. 形状与 4.2.3 的速查表一致；单样本时 B=1（真实 rollout 中 B = `n_envs` = 10）。
2. `kl_div` **应当为 0.0**（不只是近似）：ref 是 policy 的逐参数深拷贝、两者都处于 eval 模式、前向确定性且输入相同，所以 raw 与 ref 的 log_prob 逐位相等。若非 0，先检查 ⑤ 之前是否误调过 `policy.train()`。
3. ⑤ 中 policy 模型开着 dropout、ref 被拉回 eval，`kl_div` 变成非零且**每次运行都不同的噪声**——这一对比恰好解释了为什么 RL4LMs 要把 `set_training_mode(True)` 注释掉、为什么 [causal_policy.py:228](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L228) 每次都重申 ref 的 eval 模式。
4. `kl_reward` 的符号提醒你：策略偏离 ref 会招来**负**奖励（该公式与系数如何自适应调节是 u5-l2 的主题）。
5. 脚本中所有「预期」输出均基于源码逻辑推断，未在本机执行——**待本地验证**；若 `observation_space=None` 在你的 SB3 版本报错，参见 4.1.4 的备注。

## 6. 本讲小结

- **同源三网络**：`_build_model_heads` 装配三份独立 GPT-2——policy（actor，随梯度更新）、value+value_head（critic，`Linear(768→1)` 接在最后隐藏状态上）、ref（policy 的深拷贝、永久冻结，专供 KL 奖励）。
- **增量前向**：rollout 的三路前向（`forward_policy` / `forward_value` / `get_log_probs_ref_model`）靠 `past_model_kwargs` 链式传递 KV 缓存，每步只前向最新 token；第一步只带 attention_mask，之后由 HF 的 `_update_model_kwargs_for_generation` 接管。
- **evaluate_actions**：训练阶段不传缓存、整段重算，把 policy 与 value 两个前向组合成 `(values, log_prob, entropy)` 一次交付，分别供 PPO 的价值损失、重要性比值与熵正则使用；「参数更新后重算」正是 ratio 公式的另一半。
- **dropout 全程关闭**：rollout 前主动 `set_training_mode(False)`，各算法的 `set_training_mode(True)` 均被注释——初始时刻 `kl_div` 精确为 0、`ratio` 精确为 1 是可以被脚本验证的不变量。
- **并行两分支**：`apply_model_parallel × is_parallelizable` 决定走 HF `parallelize()`（大模型按层切卡）还是 `torch.nn.DataParallel`（切 batch 提吞吐）；`get_policy_first_device` 与 `_prepare_inputs_for_model` 负责把张量路由到流水线入口卡，`to()` 特判只移动 value head。

## 7. 下一步学习建议

本讲把「契约的第一个实现」讲完了，接下来两条线在此汇合：

1. **u4-l3（Seq2SeqLMActorCriticPolicy）**：读同目录的 [seq2seq_policy.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/seq2seq_policy.py)——同一契约在编码器-解码器模型上的实现：prompt 进编码器、context 进解码器、value head 挂在解码器一侧，并与 u2-l3 的 `context_start_token` 联动。对比两个实现是检验你是否真懂契约的最好方式。
2. **u4-l4（hf_generation_utils）**：本讲只把 `override_generation_routines` 当黑盒用了一次（4.1）；下一讲拆开它——`__bases__` 替换的原理、raw/processed logits 双通道到底为谁服务。
3. 若你更关心算法侧：`forward_policy` 的输出在 u5-l1 进入 1-D 扁平 buffer 与 GAE，KL 奖励在 u5-l2 由 `KLController` 自适应调权；想跑对比实验可先用 u1-l3 的 `gpt2_ppo.yml` 复训一次，再回头读 [alg_wrappers.py:141-350](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L141-L350) 的完整 rollout。
