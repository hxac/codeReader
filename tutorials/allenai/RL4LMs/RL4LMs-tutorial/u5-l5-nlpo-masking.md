# NLPO：带动作掩码的 PPO

## 1. 本讲目标

学完本讲，你应该能够：

1. 解释**动作掩码（action masking）**如何把 GPT-2 的 50257 维词表动作空间等效收缩到一个每步动态变化的合法 token 子集，以及 NLPO 为什么要这么做。
2. 说出 **mask 模型**的两种来源（ref 副本 / policy 副本）、三种 `mask_type` 的语义差异，以及 `target_update_iterations` 到期后掩码边界如何"追着策略走"。
3. 完整追踪 `action_masks` 的数据流：generate（logits 处理器置 -inf）→ 逐步回放（forward_policy 重放掩码）→ `TransitionInfo` → `MaskableDictRolloutBuffer` → `train()` → `evaluate_actions`，并理解"掩码必须随转移落盘"背后的 PPO ratio 一致性要求。
4. 会配置 `top_mask`、`min_tokens_to_keep`、`mask_type`、`target_update_iterations` 等参数，并通过 `ep_rew` 与 entropy 指标观察掩码强度对训练行为的影响。

## 2. 前置知识

本讲是第 5 单元的收官，会大量复用前面讲义建立的结论，请先确认你理解以下概念：

- **四算法共享 rollout 包装器**（u5-l1）：`wrap_onpolicy_alg` 是类工厂，PPO/A2C/TRPO/NLPO 共用同一套 LM 专用 rollout 主链路（`collect_rollouts` → `generate_batch` → `_add_to_buffer`），算法之间的差异集中在 `train()`。但 NLPO 的特殊之处在于：它不仅换了一个 `train()`，还换了一族**策略类**（masked 变体）和一条**采样管线**（logits 处理器）。
- **PPO 的 ratio 与 old_log_prob**（u5-l3）：ratio = \(\exp(\log\pi_{\text{new}} - \log\pi_{\text{old}})\)，训练初始时 ratio 必须为 1。这要求"旧 log_prob 存的是什么分布，新 log_prob 就必须在同一个分布上重算"——这句话就是本讲掩码必须落盘进 buffer 的根本原因。
- **raw / processed 双通道**（u4-l2、u4-l4）：策略的 `PolicyOutput` 同时携带未经处理的 `raw_log_probs` 和经处理（掩码后）的 `log_probs`；RL4LMs 改造过的 HF `generate` 会在 `scores` 里返回每步的 `(raw_logits, processed_logits)` 二元组。
- **KL 奖励用 raw 通道**（u5-l1）：`kl_div = raw_log_probs - ref_log_probs`，即与参考模型的偏离程度在**未掩码**分布上度量。
- **HF 的 top-k / top-p 采样**：top-k 只在概率最高的 k 个 token 里采样；top-p（nucleus）在累计概率达到 p 的最小前缀集合里采样。NLPO 的掩码可以理解为"把这类采样约束升级为 RL 训练过程的一部分"。
- **Invalid action masking 背景**：在策略梯度中把非法动作概率置零，等价于在收缩后的动作空间上做策略梯度，既缩小探索范围又不会引入额外的梯度偏置。NLPO 类的文档字符串引用了综述 [arXiv:2006.14171](https://arxiv.org/abs/2006.14171)。

术语提示：本讲出现三个容易混淆的"模型"——**policy 模型**（actor，被训练）、**value 模型 + value head**（critic）、**mask 模型**（掩码模型，只读、不训练）。masked 策略里同样还有冻结的 **ref 模型**（供 KL）。它们自同一预训练权重独立加载（u4-l1 的"同源三网络"在 masked 变体里变成四份）。

## 3. 本讲源码地图

| 文件 | 角色 |
| --- | --- |
| `rl4lms/algorithms/nlpo/nlpo.py` | NLPO 算法本体：`train()` 几乎照抄 PPO，差异是把 buffer 里的掩码传给 `evaluate_actions`；`learn()` 里按周期调用 `update_mask_model` |
| `rl4lms/envs/text_generation/policy/causal_policy.py` | `MaskedCausalLMActorCriticPolicy`：在 causal 策略之上增加 mask 模型、掩码计算、带掩码的三路前向与带掩码的 `generate` |
| `rl4lms/algorithms/common/maskable/distributions.py` | `MaskableCategorical` / `MaskableCategoricalDistribution`：训练期把非法动作概率置零并重建分布，掩码下的熵计算 |
| `rl4lms/algorithms/common/maskable/logits_processor.py` | `MaskLogitsProcessorCasualLM`：挂在 HF `generate` 内部的采样期掩码，三种 `mask_type` 的实现 |
| `rl4lms/algorithms/common/maskable/buffers.py` | `MaskableDictRolloutBuffer`：在标准 Dict buffer 上多存一份每个转移的 `action_masks` |
| `rl4lms/envs/text_generation/alg_wrappers.py` | rollout 主链路（u5-l1 精读过），本讲只看 `action_mask` 的穿行路径 |
| `rl4lms/envs/text_generation/hf_generation_utils.py` | 改造过的 HF `sample` 循环（u4-l4 精读过），本讲看 logits 处理器的调用点与 (raw, processed) 打包处 |
| `scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_nlpo.yml` | 合成任务上的 NLPO 配置：`learned_top_p`、`top_mask: 0.9` 等掩码参数的实例 |

配套但不在本讲展开：`rl4lms/algorithms/common/maskable/policies.py`（SB3 风格的通用 masked 策略，供 NLPO 的 `policy_aliases` 使用）、`rl4lms/envs/text_generation/policy/seq2seq_policy.py` 的 `MaskedSeq2SeqLMActorCriticPolicy`（T5 族的对应物）、`rl4lms/envs/text_generation/registry.py`（装配入口）。

## 4. 核心概念与源码讲解

### 4.1 掩码模型与 top-k 掩码

#### 4.1.1 概念说明

RL4LMs 支持 4 种在线策略算法，其中 NLPO（Natural Language Policy Optimization）是本项目提出的新算法，README 把它列为四大构建块之一。NLPO 的自我定位写在类文档字符串的第一行：

> "Proximal Policy Optimization algorithm (PPO) (clip version) with Invalid Action Masking."

也就是说：**NLPO = PPO + 动作掩码**。它要解决的问题是：文本生成的动作空间是整个词表（GPT-2 是 50257 个 token）。在这么大的离散空间上跑 PPO，策略既难探索，也容易被稀疏奖励带偏。NLPO 的做法是引入第四个模型——**mask 模型**——在每个生成步给出一个 token 分布，只保留其中概率最高的少数 token 作为**合法动作**，策略（actor）只能在合法集合内采样。等效地，每一步的策略梯度从"50257 选 1"收缩为"k 选 1"。

mask 模型有两种来源，由 `mask_type` 的字面量决定：

- `mask_type` 含 `"learned"`（`learned_top_k` / `learned_top_p`）：mask 模型初始是 **policy 模型的深拷贝**。之所以叫 "learned"，是因为它不是静态的——每训练 `target_update_iterations` 轮，就重新 deepcopy 一次**当前** policy 模型作为新的 mask 模型，掩码边界随策略共同演化。
- `mask_type` 为 `"topk"`：不查 mask 模型，直接用**策略自身当前步的 logits** 取 top-k。

三种 `mask_type` 中 `top_mask` 的语义不同，这是一个高频踩坑点：

| `mask_type` | `top_mask` 语义 | 说明 |
| --- | --- | --- |
| `learned_top_k` | 保留的 token 个数（整数） | mask 模型分布的 top-k 个 token 合法 |
| `learned_top_p` | 累计概率阈值（0~1 的浮点） | mask 模型分布从高到低累计概率达到 `top_mask` 的前缀集合合法，另有 `min_tokens_to_keep` 兜底 |
| `topk` | 保留的 token 个数（整数） | 用策略自身当前 logits 的 top-k，不查 mask 模型 |

特殊约定：`top_mask: -1` 表示保留整个词表（即退化为不掩码的 PPO 行为）。另外**特殊 token（如 EOS）始终被强制置为合法**，避免掩码把终止动作也屏蔽掉导致生成停不下来。

#### 4.1.2 核心流程

masked 策略构造期的装配流程：

```text
YAML alg.policy.args
   │  (model_name, top_mask, mask_type, target_update_iterations, ...)
   ▼
PolicyRegistry 按 id 解析出 MaskedCausalLMActorCriticPolicy
   │
   ├─ 父类 LMActorCriticPolicy.__init__
   │    ├─ _build_model_heads：policy / value+value_head / ref 三份模型（u4-l2）
   │    └─ _setup_optimizer
   │
   └─ masked 专属
        ├─ mask 模型 = deepcopy(policy)   ← 当 mask_type 含 "learned"
        │          或 = ref 模型          ← 否则（如 "topk"）
        ├─ MaskableCategoricalDistribution 替换 _action_dist
        └─ MaskLogitsProcessorCasualLM(绑定 mask 模型)
```

训练期的掩码生命周期：

```text
第 t 轮 rollout 采样
   └─ generate 内部：mask 模型对当前前缀做前向 → 得 next_token 分布
        → 取 top-k / top-p 集合 → 掩码（bool 张量）→ 非法 logits 置 -inf
        → 采样只在合法集合中进行
第 t 轮 train() 更新（与 PPO 相同）
每 target_update_iterations 轮：
   └─ update_mask_model()：mask 模型 ← deepcopy(当前 policy 模型)
```

从数学上看，设 mask 模型在状态 \(s\) 下给出分布 \(q(\cdot|s)\)，掩码函数 \(m(a|s) \in \{0,1\}\) 标记动作合法性，则合法集合为：

- top-k：\[ A_{\text{legal}}(s) = \operatorname{TopK}(q(\cdot|s),\; k) \]
- top-p：\(A_{\text{legal}}(s)\) 为按 \(q\) 从大到小排序后累计概率首次超过 `top_mask` 的最小前缀（并强制至少保留 `min_tokens_to_keep` 个）。

策略实际采样的分布是掩码归一后的 \(\pi_m(a|s)\)，其有效动作空间大小 \(|A_{\text{legal}}|\) 从 50257 降为 \(k\) 或一个几百量级的动态集合——这就是"掩码等效缩小词表动作空间"的含义。

#### 4.1.3 源码精读

**(1) masked 策略类的骨架与专属参数。** masked 变体直接继承 causal 策略，并混入掩码专用的 warm start mixin：

[rl4lms/envs/text_generation/policy/causal_policy.py:L314-L315](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L314-L315) —— `MaskedCausalLMActorCriticPolicy(CausalLMActorCriticPolicy, MaskableActorCriticWarmStartMixin)`，一句话说明：它复用父类的全部模型构建与前向逻辑，只叠加掩码能力。

[rl4lms/envs/text_generation/policy/causal_policy.py:L317-L339](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L317-L339) —— 构造函数比父类多出四个掩码参数：`top_mask`（默认 None）、`mask_type`（默认 `"learned_top_k"`）、`target_update_iterations`（默认 1000）、`min_tokens_to_keep`（默认 100）。注意 L338 的特殊约定：`self.top_mask = top_mask if top_mask != -1 else self._action_space.n`，即 `top_mask: -1` 会展开成"整个词表大小"，等价于不掩码。

[rl4lms/envs/text_generation/policy/causal_policy.py:L355-L358](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L355-L358) —— 在父类构造完成后，把 `_action_dist` 替换为 `MaskableCategoricalDistribution`（供带掩码的 log_prob/entropy 计算），另设 `_ref_action_dist` 和 `_mask_action_dist` 两个普通 `CategoricalDistribution`（分别用于 ref 前向与 mask 模型前向，二者都不需要掩码能力）。

**(2) mask 模型的来源与 logits 处理器的绑定。**

[rl4lms/envs/text_generation/policy/causal_policy.py:L360-L374](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L360-L374) —— `_build_model_heads` 先调用父类建好三份模型，再决定第四份：`if "learned" in self.mask_type: self._mask_model = deepcopy(self._policy_model).eval()`，否则 mask 模型直接复用 `self._ref_model`。随后按 CUDA 可用性与 `is_parallelizable` 给 mask 模型做并行化（与 u4-l2 相同的 model parallel / DataParallel 二选一）。

[rl4lms/envs/text_generation/policy/causal_policy.py:L376-L384](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L376-L384) —— 构造 `MaskLogitsProcessorCasualLM`，把 mask 模型、动作空间、`top_mask`、`mask_type`、`min_tokens_to_keep` 等全部打包进去。这个处理器会在 `generate` 内部每一步被调用（见 4.2）。

**(3) 掩码的"离线"计算路径。** 策略类自己也有一份 `_get_action_masks`：

[rl4lms/envs/text_generation/policy/causal_policy.py:L386-L417](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L386-L417) —— 全零掩码矩阵 → mask 模型对当前输入整体前向 → `torch.topk(next_token_probs, k=self.top_mask)` 取 top-k 索引（L405-L406）→ `scatter` 把这些位置置 1（L408）→ 若已知特殊 token id 再强制置 1（L410-L413）→ 转为 bool（L415）。注意两点：一，这条路径**只实现了 top-k 语义**，与 `mask_type` 是否为 top_p 无关——它只是 rollout 回放/训练时的兜底（正常路径下掩码由 generate 阶段的处理器产出，见 4.3）；二，mask 模型在这里做的是完整前向（不增量），因为回放时输入本身就是逐步增长的完整序列。

**(4) 掩码边界的到期更新。**

[rl4lms/envs/text_generation/policy/causal_policy.py:L604-L605](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L604-L605) —— `update_mask_model` 的实现只有一行：`self._mask_model = deepcopy(self._policy_model).eval()`。掩码边界被"追平"到当前策略。

[rl4lms/algorithms/nlpo/nlpo.py:L289](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/nlpo/nlpo.py#L289) —— NLPO 在 `_setup_learn` 里读取 `self.target_update_iterations = self.policy.target_update_iterations`，即更新周期来自 YAML 的 policy 配置。

[rl4lms/algorithms/nlpo/nlpo.py:L482-L494](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/nlpo/nlpo.py#L482-L494) —— `learn()` 主循环：每次 `collect_rollouts` 后 `self.iteration += 1`，当 `self.iteration % self.target_update_iterations == 0` 时调用 `self.policy.update_mask_model()`。这是 NLPO 的 `learn` 相对 PPO 的 `learn` 唯一的结构性改动。

**(5) YAML 到参数的映射实例。**

[scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_nlpo.yml:L39-L51](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_nlpo.yml#L39-L51) —— policy 配置块：`id: maskable_causal_lm_actor_critic_policy`（L40），`top_mask: 0.9`（L44），`mask_type: 'learned_top_p'`（L45），`target_update_iterations: 100`（L46）。注意这份默认配置用的是 **top-p 语义**，`0.9` 是概率阈值而非 token 数；`min_tokens_to_keep` 没写，因此取默认值 100。`generation_kwargs` 里 `max_new_tokens: 20` 必须与 env 的 `max_episode_length: 20`（L21）对齐——这条纪律在 u1-l3 已建立。

**(6) 装配路径。**

[rl4lms/envs/text_generation/registry.py:L189-L190](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L189-L190) —— `PolicyRegistry` 登记了两个 masked 策略 id（causal 与 seq2seq 各一）。

[rl4lms/envs/text_generation/registry.py:L203-L209](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L203-L209) 与 [rl4lms/envs/text_generation/registry.py:L228-L234](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L228-L234) —— `AlgorithmRegistry` 里 `"nlpo": NLPO`，`WrapperRegistry` 里 `"nlpo"` 同样指向 `wrap_onpolicy_alg`。也就是说 NLPO 与 PPO 共用同一套 rollout 包装器，差异全部下沉到策略层与算法的 `train()`。

另外，断点续训时 mask 模型随 checkpoint 一起保存：[rl4lms/envs/text_generation/warm_start.py:L44-L53](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py#L44-L53) —— `MaskableActorCriticWarmStartMixin.get_state_dict` 的返回字典里多一个 `"mask_model"` 键（对比普通策略只有 policy/value/value_head/optimizer 四项）。

#### 4.1.4 代码实践

**实践目标**：跳过训练器，直接实例化 masked 策略并调用 `generate`，亲手数一数每步有多少合法动作，验证"top_mask 就是合法集合大小"。

**操作步骤**（以下为**示例代码**，非项目自带代码，需在已 `pip install -e .` 的环境中运行；首次运行会从 HuggingFace Hub 下载 gpt2）：

```python
# 文件名建议：inspect_nlpo_mask.py（放在仓库根目录之外任意位置）
import numpy as np
import torch
from gym import spaces
from transformers import AutoTokenizer
from rl4lms.envs.text_generation.policy.causal_policy import MaskedCausalLMActorCriticPolicy

vocab, Lp, Lc = 50257, 5, 20
# 观测空间的形状照抄 TextGenEnv 的六键定义（u2-l2），这里只是占位，不影响 generate
obs_space = spaces.Dict({
    "prompt_or_input_encoded_pt": spaces.Box(0, vocab, (Lp,)),
    "prompt_or_input_attention_mask_pt": spaces.Box(0, 1, (Lp,)),
    "context_encoded_pt": spaces.Box(0, vocab, (Lc,)),
    "context_attention_mask_pt": spaces.Box(0, 1, (Lc,)),
    "input_encoded_pt": spaces.Box(0, vocab, (Lp + Lc,)),
    "input_attention_mask_pt": spaces.Box(0, 1, (Lp + Lc,)),
})
policy = MaskedCausalLMActorCriticPolicy(
    obs_space, spaces.Discrete(vocab), lr_schedule=lambda _: 1e-5,
    model_name="gpt2", apply_model_parallel=False,
    top_mask=50, mask_type="learned_top_k",
    generation_kwargs={"do_sample": True, "max_new_tokens": 5, "min_length": 5},
)
tok = AutoTokenizer.from_pretrained("gpt2")
tok.pad_token = tok.eos_token
out = policy.generate(tokenizer=tok, texts=["1 2 3"], max_prompt_length=Lp)
for i, mask in enumerate(out.action_masks):
    print(f"step {i}: 合法动作数 = {int(mask.sum())}, 是否含 EOS = {bool(mask[0, tok.eos_token_id])}")
```

**需要观察的现象**：`out.action_masks` 是每步一个 `(batch=1, vocab)` 的 bool 张量；`int(mask.sum())` 应约等于 50 加上特殊 token 数量（gpt2 的 `all_special_ids` 只有 EOS 一个，且 top-k 选中时可能重叠）。

**预期结果**：每个 step 打印的合法动作数在 50~51 附近；把 `top_mask=50` 改成 `top_mask=500` 后应变成 500~501；把 `mask_type="learned_top_p"`、`top_mask=0.01` 后（概率阈值极低）合法动作数不会少于约 100——这正是 `min_tokens_to_keep=100` 的兜底效果（详见 4.2.3 的 top-p 分支）。

**待本地验证**：本实践未在当前环境实际运行。特别注意一个设备假设：masked 策略的 `generate` 会把输入张量搬到 `get_policy_first_device()` 返回的设备——当 `apply_model_parallel=False` 时该函数返回**字面量 `"cuda"`**（[causal_policy.py:L257-L263](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L257-L263)），因此本实践需要一块可用的 CUDA GPU；纯 CPU 环境会在这一步抛出设备错误（基类的 `generate` 同样如此，见 [base_policy.py:L230-L231](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L230-L231)，这是 RL4LMs 训练管线的隐含前提）。若没有 GPU，建议改做 4.2.4 的轻量分布实验来达成同样的观察目标。

#### 4.1.5 小练习与答案

**练习 1**：把 YAML 里 `top_mask` 设为 `-1` 会发生什么？

**参考答案**：构造函数里 `self.top_mask = top_mask if top_mask != -1 else self._action_space.n` 会把 `-1` 替换成词表大小。此后 top-k/top-p 掩码覆盖全词表，等效于所有动作都合法，NLPO 退化为"带掩码机制的 PPO"——掩码管线仍在运行（多一份 mask 模型前向的开销），但不再收缩动作空间。

**练习 2**：`mask_type: "topk"` 时 mask 模型还有用吗？

**参考答案**：基本没有。`_build_model_heads` 中 `"learned" not in "topk"`，mask 模型退化为复用 ref 模型（不额外占显存）；且处理器的 `topk` 分支用的是**策略自身当前步的 scores**（见 4.2.3 的第 (3) 点），完全不查 mask 模型。到期的 `update_mask_model()` 仍会执行，但对掩码结果无影响。

**练习 3**：为什么 mask 模型要周期性地 deepcopy 当前 policy 模型，而不是一直用最初的 ref 模型？

**参考答案**：如果一直用 ref 模型，随着策略被奖励信号拉离参考分布，"ref 认为的 top-k" 与 "策略实际想选的 token" 会越来越脱节——策略很多高概率动作会被判非法，掩码反而变成探索的枷锁，掩码分布与策略分布严重错配时训练信号也会失真。周期性同步让掩码边界追着策略走：训练初期两者一致（初始 KL 为 0），之后每隔 `target_update_iterations` 轮"重新校准"一次。这也解释了 `MaskableActorCriticWarmStartMixin` 为什么要保存 mask 模型：断点续训时必须恢复演化后的边界，而不是回到初始 ref。

### 4.2 可掩码分布与 logits 处理器

#### 4.2.1 概念说明

掩码需要**在两个不同的场合分别生效**，这是本模块的核心：

1. **采样期（generate 内）**：RL4LMs 改造过的 HF `sample` 循环会在每步把原始 logits 交给 `LogitsProcessorList`（u4-l4）。`MaskLogitsProcessorCasualLM` 就挂在这里：它用 mask 模型算出合法集合，把非法位置的 logits 用 `masked_fill` 置 \(-\infty\)，softmax 之后非法 token 概率恰为 0，后续 `torch.multinomial` 只可能采到合法 token。**这决定了"能生成什么"。**
2. **训练期（前向重算 log_prob 时）**：`train()` 里要重算新参数下的 log_prob 来构造 ratio，这个 log_prob 必须是**同一个掩码分布**上的 log_prob。`MaskableCategorical.apply_masking` 把非法动作概率置 0 后重建分布，`log_prob` 与 `entropy` 都在掩码后分布上计算。**这决定了"log_prob 在哪个分布上算"。**

为什么两处不能共用一套实现？因为两个场合的张量形态与数值约定不同：HF 生成器约定处理器输出的是 logits（用 \(-\infty\) 屏蔽，交给 softmax 归一）；而训练期如果直接把 \(-\infty\) 塞回 Categorical，会在 `log`/熵计算里引入数值不稳定。RL4LMs 的注释明确说了这个取舍：用"概率置 0"替代"极大负 logits"，数值更稳。

#### 4.2.2 核心流程

**训练期掩码分布的数学定义**：设原分布为 \(p(a)\)，掩码 \(m(a) \in \{0,1\}\)，则掩码后分布为

\[ p_m(a) = \frac{p(a)\, m(a)}{\sum_{a'} p(a')\, m(a')} \]

实现上 RL4LMs 直接令非法概率为 0 再交给 `Categorical(probs=probs)` 重新归一。掩码下的熵为

\[ H_m = -\sum_{a} m(a)\; p_m(a) \log p_m(a) \]

即被掩掉的动作对熵贡献为 0（它们没有不确定性）。这意味着：**掩码越紧，日志里的 entropy_loss 越接近 0**——这是综合实践里对比两档 `top_mask` 的核心观测量。

**采样期 top-p 掩码 + 兜底**的流程（`learned_top_p` 分支）：

```text
mask 模型前向 → next_token_logits
→ 降序排序，逐位置累计 softmax 概率 cumulative_probs
→ 标记删除：cumulative_probs > top_mask 的位置
→ 兜底 1：前 min_tokens_to_keep - 1 个位置强制不删
→ 兜底 2：整体右移一位（保证概率最高的第 1 个 token 永远保留）
→ 按 sorted_indices 把标记散射回原始词表顺序
→ 取反得到掩码（True = 合法）
→ 特殊 token 强制合法
→ 非法 logits masked_fill(-inf)
```

`min_tokens_to_keep` 的兜底语义：当 mask 模型分布**极其尖锐**时（例如训练初期 mask 模型还是原始 gpt2，对某个前缀非常笃定），累计概率可能在几个 token 内就超过阈值。若听之任之，合法集合会塌缩到个位数，策略的每一步几乎变成确定性行为——探索消失、entropy 归零、PPO 的 ratio 也失去意义。兜底保证无论分布多尖锐，合法动作**至少**有 `min_tokens_to_keep` 个（默认 100）。

#### 4.2.3 源码精读

**(1) 训练期的可掩码分布。**

[rl4lms/algorithms/common/maskable/distributions.py:L18-L45](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/maskable/distributions.py#L18-L45) —— `MaskableCategorical` 继承 PyTorch 的 `Categorical`，构造时先把原始 logits/probs 存进 `_original_logits` / `_original_probs`，再调用 `apply_masking`。保存原始值是为了支持"先掩码、后撤销"的反复操作。

[rl4lms/algorithms/common/maskable/distributions.py:L47-L67](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/maskable/distributions.py#L47-L67) —— `apply_masking` 的核心三行（L59-L66）：把掩码转成 bool 并 reshape 到 logits 形状；`probs = th.where(self.masks, self._original_probs, BIG_ZERO)` 把非法概率置 0（注意 L62-L63 的注释：**用概率 0 而不是巨大负 logits 是为了数值稳定**）；然后 `super().__init__(probs=probs)` 重建分布并用 `probs_to_logits` 回填 logits（内部会 clamp，避免 log(0)）。

[rl4lms/algorithms/common/maskable/distributions.py:L87-L97](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/maskable/distributions.py#L87-L97) —— 掩码下的熵：先按常规算 \(p \log p\)，再用 `where(masks, p_log_p, 0)` 把被掩掉的动作贡献清零。注释解释得很直白："masked actions possess no uncertainty"。

[rl4lms/algorithms/common/maskable/distributions.py:L138-L140](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/maskable/distributions.py#L138-L140) —— `MaskableCategoricalDistribution.proba_distribution` 用普通 logits 构造 `MaskableCategorical`；此时还没掩码，掩码由随后单独调用的 `apply_masking` 施加（[rl4lms/algorithms/common/maskable/distributions.py:L168-L170](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/maskable/distributions.py#L168-L170) 委托给内部分布）。

**(2) 采样期的 logits 处理器：三个掩码分支。**

[rl4lms/algorithms/common/maskable/logits_processor.py:L65-L101](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/maskable/logits_processor.py#L65-L101) —— `learned_top_k` 分支：mask 模型整体前向得到 next_token 概率，`torch.topk(next_token_probs, k=self.top_mask)` 取前 k 个索引，`scatter` 置 1。**阅读陷阱**：L96 的变量名 `indices_to_remove` 实际是"要保留"的 top-k 索引——这是从 HF 的 TopKLogitsWarper（那边删的是补集）抄来的命名，`scatter` 的 value 是 1 而不是 0，语义恰好相反，读代码时别被名字带偏。

[rl4lms/algorithms/common/maskable/logits_processor.py:L102-L126](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/maskable/logits_processor.py#L102-L126) —— `learned_top_p` 分支：降序排序（L110-L111）→ softmax 后 cumsum（L113）→ 超过阈值的位置标记删除（L115）→ `min_tokens_to_keep` 兜底（L116-L117：前 `min_tokens_to_keep - 1` 个位置强制保留）→ 右移一位（L118-L121：保证 top-1 token 永远合法）→ 按 `sorted_indices` 散射回原顺序并取反（L123-L126）。移位之后，位置 0 到 `min_tokens_to_keep - 1` 全部保留，兜底恰好是"至少保留 min_tokens_to_keep 个"。

[rl4lms/algorithms/common/maskable/logits_processor.py:L127-L134](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/maskable/logits_processor.py#L127-L134) —— `topk` 分支：`next_token_probs = scores`，即用**策略自身当前步的 logits**（由 generate 循环传入）取 top-k，完全不碰 mask 模型。

[rl4lms/algorithms/common/maskable/logits_processor.py:L139-L140](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/maskable/logits_processor.py#L139-L140) —— 三个分支汇合后：特殊 token（EOS/BOS 等 `all_special_ids`）一律强制合法，最后转 bool。这就是"掩码永远给终止动作留门"的实现。

[rl4lms/algorithms/common/maskable/logits_processor.py:L144-L156](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/maskable/logits_processor.py#L144-L156) —— `__call__`：HF 每步以 `(input_ids, scores, model_inputs)` 调用处理器；这里算出掩码、reshape 到 scores 形状，然后 `scores = torch.masked_fill(scores, ~action_masks, -float("Inf"))`。非法 token 的 logit 变成 \(-\infty\)，softmax 后概率为 0。

顺带一提：seq2seq 版处理器 `MaskLogitsProcessorSeq2SeqLM` 的 top-p 兜底写的是 `sorted_indices_to_remove[..., : self.min_tokens_to_keep] = 0`（[rl4lms/algorithms/common/maskable/logits_processor.py:L262-L263](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/maskable/logits_processor.py#L262-L263)，没有 `-1`），右移后实际比 causal 版多保底 1 个 token——两族策略的这个小差异说明这段代码是分头维护的，读的时候不能想当然。

**(3) 处理器在 generate 循环里的调用点（承接 u4-l4）。**

[rl4lms/envs/text_generation/hf_generation_utils.py:L1960-L1983](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/hf_generation_utils.py#L1960-L1983) —— 改造过的 `sample` 主循环：每步 `prepare_inputs_for_generation`（L1961-L1962）→ 模型前向 → 克隆出 `next_token_logits_raw`（L1976）→ `logits_processor(input_ids, next_token_logits, model_inputs=model_inputs)`（L1980-L1981，掩码在这里生效）→ `logits_warper` 再处理采样温度类参数（L1982-L1983）。

[rl4lms/envs/text_generation/hf_generation_utils.py:L1988](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/hf_generation_utils.py#L1988) —— `scores += ((next_token_logits_raw, next_token_scores),)`：把 raw 和 processed 成对存入 scores，这正是 u4-l4 说的双通道，也是 4.3 数据流里"掩码可从 processed logits 反推"的来源。

[rl4lms/envs/text_generation/hf_generation_utils.py:L2004-L2006](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/hf_generation_utils.py#L2004-L2006) —— 对掩码后的 scores 做 softmax 再 `torch.multinomial` 采样：非法 token 概率为 0，永远不可能被采中。这就是"掩码约束生成"的最终落点。

最后补一个容易忽略的点：masked 策略的 `generate` 把 `logits_processor=[self.logits_processor]` 硬编码进每次调用（[rl4lms/envs/text_generation/policy/causal_policy.py:L557-L565](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L557-L565)），而 u3-l3 讲过的评估管线 `evaluate_on_samples` 走的也是 `policy.generate`——所以**RL 评估阶段的生成同样受掩码约束**，评估与训练的生成口径一致。

#### 4.2.4 代码实践

**实践目标**：用十行代码直接验证 `MaskableCategoricalDistribution` 的掩码语义——log_prob 与熵如何随掩码变化。本实践只需 torch，不需要加载语言模型。

**操作步骤**（**示例代码**，在仓库根目录下 `python` 直接可跑）：

```python
import torch
from rl4lms.algorithms.common.maskable.distributions import MaskableCategoricalDistribution

torch.manual_seed(0)
dist = MaskableCategoricalDistribution(action_dim=10)
dist.proba_distribution(action_logits=torch.randn(4, 10))   # batch=4、10 个动作
actions = torch.tensor([0, 1, 2, 3])
print("掩码前 log_prob:", dist.log_prob(actions))
print("掩码前 entropy: ", dist.entropy())

mask = torch.zeros(4, 10, dtype=torch.bool)
mask[:, :3] = True        # 每个样本只保留前 3 个动作合法
dist.apply_masking(mask)
print("掩码后 log_prob:", dist.log_prob(actions))          # 动作 3 已非法 → -inf
print("掩码后 entropy: ", dist.entropy())                  # 只剩 3 个动作的熵
```

**需要观察的现象**：掩码前 `log_prob` 是 4 个有限值；掩码后第 4 个样本的动作 3 非法，其 log_prob 变为 \(-\infty\)；掩码后 entropy 明显变小（分布只在 3 个动作上）。

**预期结果**：掩码前 entropy 是 10 类分布的熵（约 2 上下），掩码后降至 3 类分布的熵（约 1 上下）；若把动作 3 换成 0、1、2 之内的值，掩码后 log_prob 是有限值且比掩码前更大（概率被重新归一到更小的支撑集上）。

**待本地验证**：以上数值区间为按分布定义推断的定性预期，具体数值取决于随机种子，请以本地实际输出为准。

#### 4.2.5 小练习与答案

**练习 1**：既然 `masked_fill(-inf)` 和"概率置 0"都能让非法动作选不中，为什么训练期偏偏用后者？

**参考答案**：`-inf` logits 进入 `Categorical` 后，`log_prob`、熵以及反向传播中的 `log(0)`/`0×(-inf)` 类运算会产生 NaN 风险；而"概率置 0 + 重建分布"让被掩动作的概率是干净的 0，`probs_to_logits` 内部还会 clamp 防止 log(0)。RL4LMs 在 [distributions.py:L62-L63](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/maskable/distributions.py#L62-L63) 的注释里直接写明了这一动机。采样期则不同：softmax 天然把 \(-\infty\) 归一成 0，交给 `multinomial` 是安全的，所以沿用 HF 的 logits 约定。

**练习 2**：`mask_type: learned_top_p`、`top_mask: 0.9`、`min_tokens_to_keep: 100`，若 mask 模型在某个状态下 5 个 token 就累计了 95% 的概率，合法集合多大？

**参考答案**：不受这 5 个 token 限制——兜底条款先把前 99 个位置（`min_tokens_to_keep - 1`）强制保留，再右移一位，最终至少 100 个动作合法。top-p 阈值只在分布足够平坦时才真正决定边界；分布越尖锐，越由 `min_tokens_to_keep` 说了算。

**练习 3**：掩码会不会把 EOS 屏蔽掉，导致序列永远无法终止？

**参考答案**：不会。两个掩码计算路径最后都有"特殊 token 强制合法"：处理器的 [logits_processor.py:L139-L140](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/maskable/logits_processor.py#L139-L140) 和策略兜底路径的 [causal_policy.py:L410-L413](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L410-L413) 都把 `all_special_ids` scatter 成 1。特殊 id 列表在 `generate` 时从 tokenizer 取得（[causal_policy.py:L534-L542](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L534-L542)）。

### 4.3 掩码 buffer 与数据流

#### 4.3.1 概念说明

PPO 的更新依赖 ratio：

\[ r_t(\theta) = \frac{\pi_\theta(a_t|s_t)}{\pi_{\theta_{\text{old}}}(a_t|s_t)} = \exp\big(\log\pi_\theta(a_t|s_t) - \log\pi_{\theta_{\text{old}}}(a_t|s_t)\big) \]

u5-l3 强调过：第一次迭代时 ratio 必须是 1。对 NLPO 来说，分母（rollout 时的旧 log_prob）是在**掩码后分布**上算的（4.1.3 的 forward_policy 里 `log_prob` 在 `apply_masking` 之后取），那么分子（训练时重算的 log_prob）也必须在**同一个掩码后分布**上算——如果训练时不重放掩码，log_prob 会在全词表分布上计算，第一次迭代的 ratio 就不再等于 1，clip 机制立刻被触发，训练信号失真。

因此，**掩码必须像观测、动作、奖励一样，作为每条转移的一部分存进 rollout buffer**，训练时随 minibatch 一同取出传给 `evaluate_actions`。这就是 `MaskableDictRolloutBuffer` 存在的意义，也是 `MaskableRolloutBufferSamples` 比 SB3 原版的 `DictRolloutBufferSamples` 多出的那个字段。

一个重要的兼容性设计：buffer 的 `action_masks` 预分配为**全 1**（全部合法）。这样 PPO/A2C/TRPO 也用同一个 buffer 类（u5-l1 已看到包装器统一构造 `MaskableDictRolloutBuffer`），只是它们的转移 `action_mask` 为 `None`、buffer 保持默认的全 1 掩码——掩码机制对非掩码算法完全透明。

#### 4.3.2 核心流程

`action_masks` 从产生到消费的完整数据流（行号均为本讲引用过的源码）：

```text
【采样期】 policy.generate（causal_policy.py）
  1. logits_processor.reset()                                  (L509)
  2. 设置 attention_mask 与 all_special_ids                    (L531-L542)
  3. HF generate(logits_processor=[处理器], output_scores=True) (L557-L565)
  4. sample 循环每步：处理器算掩码 → 非法 logits 置 -inf       (hf_generation_utils L1980-L1981)
     → scores 存 (raw, processed) 二元组                       (L1988)
     → multinomial 只采合法 token                               (L2005-L2006)
  5. 逐步解包：action_mask = ~torch.isneginf(processed_logits)  (causal_policy L583-L597)
  6. GenerationOutputs.action_masks（每步一个 (batch, vocab) bool）(L599-L602)

【回放期】 generate_batch（alg_wrappers.py）
  7. masks = gen_output.action_masks（PPO 时为 None 占位）      (L171-L175)
  8. 逐步 zip 回放：get_policy_kwargs 注入 action_masks         (L177-L179, L189-L191)
  9. forward_policy：raw log_prob 先算（供 KL） → apply_masking
     → 掩码后 log_prob / entropy                                (causal_policy L447-L457)
 10. TransitionInfo.action_mask = action_mask[env_ix]           (alg_wrappers L269-L271)

【落盘期】 _add_to_buffer（alg_wrappers.py）
 11. rollout_buffer.add(..., action_masks=transition.action_mask)(L313-L321)
     → MaskableDictRolloutBuffer.add 写入 action_masks[self.pos] (buffers L178-L186)

【更新期】 NLPO.train()（nlpo.py）
 12. rollout_data = buffer.get(batch_size)
     → action_masks 随 minibatch 展平返回                        (buffers L214-L226)
 13. evaluate_actions(obs, actions, action_masks=rollout_data.action_masks)
                                                                 (nlpo L344-L345)
 14. forward_policy 用同一掩码重放 → 掩码后 log_prob → ratio=1 起步
```

关键理解点：**同一份掩码在 rollout 和 train 各用一次**——rollout 期决定采样与旧 log_prob，train 期决定新 log_prob 的计算分布。KL 奖励则始终走 raw 通道（[alg_wrappers.py:L237-L239](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L237-L239)），掩码不影响"偏离参考模型多少"这把尺子。

#### 4.3.3 源码精读

**(1) rollout 侧：掩码如何随转移流转。**

[rl4lms/envs/text_generation/alg_wrappers.py:L171-L175](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L171-L175) —— `generate_batch` 从 `gen_output` 取掩码；当策略是普通（非 masked）策略时 `GenerationOutputs.action_masks` 为 None，补一个等长的 `None` 列表占位，让后面的 zip 循环长度一致——这就是 PPO 也能走同一管线的兼容开关。

[rl4lms/envs/text_generation/alg_wrappers.py:L124-L139](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L124-L139) —— `get_policy_kwargs`：只有当 `action_mask is not None` 才把它塞进 `forward_policy` 的关键字参数。注意 `forward_policy` 的签名（[causal_policy.py:L419-L425](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L419-L425)）默认 `action_masks=None`，此时策略会现场算一份掩码兜底（4.1.3 的第 (3) 点）。

[rl4lms/envs/text_generation/alg_wrappers.py:L177-L200](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L177-L200) —— 逐步回放循环把 `(step_wise_actions, step_wise_logprobs, masks)` 三元组 zip 起来，每步带着掩码调 `forward_policy`。回忆 u5-l1：`step_wise_logprobs` 这个位置的值在循环里被丢弃（用 `_` 接收），log_prob 由三路前向重算——掩码版同理，重算时掩码同步重放。

[rl4lms/envs/text_generation/alg_wrappers.py:L263-L271](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L263-L271) —— `TransitionInfo` 的装配：`log_prob=log_probs[env_ix]`（**掩码后**的 log_prob，将作为 buffer 里的 `old_log_prob`）、`action_mask=action_mask[env_ix].cpu().numpy()`（每个环境各存自己那一份）。`TransitionInfo` 数据类新增的 `action_mask` 字段定义在 [alg_wrappers.py:L26-L40](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L26-L40) 的 L39。

[rl4lms/envs/text_generation/alg_wrappers.py:L312-L321](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L312-L321) —— `_add_to_buffer` 在把转移摊平进 1-D 扁平 buffer 时，`rollout_buffer.add(..., action_masks=transition.action_mask)`。掩码与观测/动作/奖励同批落盘。

**(2) buffer 侧：多一个字段的代价。**

[rl4lms/algorithms/common/maskable/buffers.py:L17-L34](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/maskable/buffers.py#L17-L34) —— 两个 NamedTuple（普通版与 Dict 版）都在 SB3 原版的七个字段之后追加 `action_masks`。train() 里 `rollout_data.action_masks` 就是这个字段。

[rl4lms/algorithms/common/maskable/buffers.py:L161-L176](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/maskable/buffers.py#L161-L176) —— `reset`：按动作空间算出 `mask_dims`（Discrete 时就是词表大小），预分配 `action_masks = np.ones((buffer_size, n_envs, mask_dims))`。**默认全 1 = 全部合法**——这行是"掩码机制向后兼容 PPO"的实现基础。注意内存代价：一个 `n_steps×n_envs=1280` 步、词表 50257 的 buffer，光掩码就要 `1280 × 50257 × 8 字节 ≈ 500 MB`（float64）；所以 u5-l1 里包装器统一用 `n_envs=1` 的扁平 buffer 时，掩码张量也是按 1280 步一份预分配的。

[rl4lms/algorithms/common/maskable/buffers.py:L178-L186](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/maskable/buffers.py#L178-L186) —— `add`：`action_masks` 不为 None 才写入 `self.action_masks[self.pos]`，然后照常调用父类 `add` 存其余七个字段。PPO 的转移传 None，掩码就保持全 1。

[rl4lms/algorithms/common/maskable/buffers.py:L188-L226](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/maskable/buffers.py#L188-L226) —— `get` 把 `action_masks` 纳入 `swap_and_flatten` 展平列表（L197-L202），`_get_samples` 把它 reshape 成 `(-1, mask_dims)` 随 minibatch 吐出（L224-L225）。对 NLPO 而言 mask_dims = 50257，意味着每个 batch_size=64 的 minibatch 会带上一个 `64 × 50257` 的 bool/float 张量——这是掩码方案最实在的内存/带宽开销。

**(3) train 侧：NLPO 与 PPO 的那一点差异。**

[rl4lms/algorithms/nlpo/nlpo.py:L338-L346](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/nlpo/nlpo.py#L338-L346) —— `train()` 的 minibatch 循环：取 `rollout_data`，把 `action_masks=rollout_data.action_masks` 传给 `evaluate_actions`。除此之外，clipped surrogate（L364-L367）、值损失（L385）、熵正则（L388-L395）、总损失（L397）、approx KL 早停（L403-L414）与 u5-l3 精读过的 PPO 完全同构。日志键依旧用 `ppo/` 前缀（L445-L450），所以在 `training_info.jsonl` 里 NLPO 与 PPO 的指标名是同一套。

[rl4lms/envs/text_generation/policy/causal_policy.py:L477-L491](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L477-L491) —— masked 策略的 `evaluate_actions` 比父类版本多一个 `action_masks` 参数，把它透传给 `forward_policy`。

[rl4lms/envs/text_generation/policy/causal_policy.py:L447-L457](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L447-L457) —— `forward_policy` 的双通道时序，这是全讲最值得背诵的十行：先用未掩码分布取 `raw_logprobs`（L447-L448，供 KL 奖励）；若调用方没给掩码就现场算（L450-L451）；`dist.apply_masking(action_masks)`（L452-L453）；然后才取掩码后的 `entropy`（L454）与 `log_prob`（L457）。三路输出里：raw → KL，processed → buffer 的 old_log_prob → PPO ratio。

**(4) NLPO 原生的 buffer 选择（会被包装器覆盖）。**

[rl4lms/algorithms/nlpo/nlpo.py:L143-L171](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/nlpo/nlpo.py#L143-L171) —— `_setup_model` 里按观测空间是否为 `Dict` 选择 `MaskableDictRolloutBuffer` 或 `MaskableRolloutBuffer`。但要记住 u5-l1 的结论：RL4LMs 的文本任务中，`wrap_onpolicy_alg` 会在算法构造完之后**重新赋值** `self.rollout_buffer` 为 `n_envs=1` 的扁平 `MaskableDictRolloutBuffer`（[alg_wrappers.py:L113-L121](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L113-L121)），所以 `_setup_model` 里这个选择在文本管线上实际不生效——它服务于把 NLPO 当通用 SB3 算法用的场景（配套的 `rl4lms/algorithms/nlpo/policies.py` 里那些 SB3 风格 `MlpPolicy` 等别名）。

#### 4.3.4 代码实践

**实践目标**：不动手改代码也能内化数据流——完成一张"掩码数据流追踪表"，把 4.3.2 的流程图里每一步还原成"文件:行号 + 这一行做了什么"。这是后续做二次开发（比如自定义掩码来源）前的必要功课。

**操作步骤**：

1. 打开 [rl4lms/envs/text_generation/alg_wrappers.py:L171-L179](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L171-L179)，回答：PPO（非 masked 策略）走这条路径时 `masks` 的值是什么？为什么 zip 循环不会因为长度不齐而崩？
2. 打开 [rl4lms/envs/text_generation/alg_wrappers.py:L257-L275](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L257-L275)，找到 `action_mask` 被写进 `TransitionInfo` 的那一行，记下它为什么必须做 `[env_ix]` 索引与 `.cpu().numpy()`。
3. 打开 [rl4lms/algorithms/nlpo/nlpo.py:L338-L346](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/nlpo/nlpo.py#L338-L346)，与 [rl4lms/algorithms/ppo/ppo.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py) 的 `train()` 并排对比，列出所有差异行。
4. 把 4.3.2 流程图抄一遍，但不许看讲义——只对照源码，把每个箭头标注的行号补全。

**需要观察的现象**：步骤 3 里你应该发现 NLPO 与 PPO 的 `train()` 差异仅有两处：`evaluate_actions` 多传了 `action_masks`；`learn()` 多了 `update_mask_model()` 的周期调用。步骤 1 的答案是：`masks` 为 `[None] * len(...)` 的占位列表；zip 以最短可迭代对象为准，`gen_output.step_wise_actions` 与占位列表等长，因此不会崩。

**预期结果**：你手绘的表格能覆盖从 `gen_output.action_masks` 到 `rollout_data.action_masks` 的至少 6 个关键落点（generate 解包、generate_batch 提取、get_policy_kwargs 注入、TransitionInfo 存储、buffer.add 写入、train 传递）。

**待本地验证**：本实践为纯源码阅读型任务，无需运行环境。

#### 4.3.5 小练习与答案

**练习 1**：如果训练时**不**重放掩码（即 `evaluate_actions` 忽略 buffer 里的掩码），第一次 `train()` 迭代会发生什么？

**参考答案**：rollout 存进 buffer 的 `old_log_prob` 是掩码后分布的 log_prob，而重算的 `log_prob` 是全词表分布的 log_prob。同一个动作在两个不同分布上的 log_prob 一般不相等，于是第一次迭代的 ratio ≠ 1（甚至可能严重偏离），clipped surrogate 一上来就把更新方向搞乱，clip_fraction 异常偏高，训练不稳定。NLPO 通过在 minibatch 里随 `action_masks` 重放掩码保证两边分布在第一次迭代时逐位一致，ratio 精确为 1。

**练习 2**：掩码方案的主要内存开销在哪里？RL4LMs 用了什么手段缓解？

**参考答案**：buffer 里的 `action_masks` 形状是 `(buffer_size, n_envs, vocab_size)`，文本任务词表 5 万量级，这一项与 obs 相当甚至更大。缓解手段是 u5-l1 已分析的 1-D 扁平 buffer（`n_envs=1`，`buffer_size = n_steps × n_envs`）——掩码只随转移长度（1280 步）而非 `n_steps × n_envs` 网格分配。但每个 minibatch 取出的 `batch_size × vocab` 掩码张量仍然可观（batch_size=64、GPT-2 词表下约 64×50257 个元素），这是方案固有的代价。

**练习 3**：PPO（非掩码版）也用 `MaskableDictRolloutBuffer`，它存的 `action_masks` 是什么值？这会不会改变 PPO 的训练行为？

**参考答案**：全是 1（`reset` 时 `np.ones` 预分配，PPO 的转移 `action_mask=None`，`add` 不覆盖）。全 1 掩码意味着"全部合法"，对 PPO 完全透明：`train()` 不读这个字段，策略的 `evaluate_actions` 也不接收掩码，因此 PPO 的行为与用普通 buffer 无异——这是"一套 buffer 服务四个算法"的兼容性设计。

## 5. 综合实践

**任务**：在合成任务（生成递增数字）上跑 NLPO，把 `top_mask` 设为两档（50 与 500）各跑一次，对比 `ep_rew` 与 entropy 指标的差异，并解释 `min_tokens_to_keep` 的兜底作用。

**实践目标**：把本讲三个模块串起来——改配置（模块一）、跑训练（模块二）、读日志验证掩码强度对探索与收敛的影响（模块三）。

**操作步骤**：

0. **环境要求**：需要一块 CUDA GPU。masked 策略的 `generate` 会把输入搬到 `get_policy_first_device()` 返回的设备，不启用模型并行时它返回字面量 `"cuda"`，纯 CPU 环境会在这里直接报错（见 4.1.4 的说明）。

1. **复制两份配置**。默认配置 [gpt2_nlpo.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_nlpo.yml) 用的是 `learned_top_p`（`top_mask: 0.9` 是概率阈值，不是 token 数）。为了做"50 vs 500 个 token"的对照实验，把它复制为 `gpt2_nlpo_top50.yml` 与 `gpt2_nlpo_top500.yml`，在两份文件中把 policy 参数块改为：

   ```yaml
   # gpt2_nlpo_top50.yml（top500 版把 50 换成 500）
   policy:
     id: maskable_causal_lm_actor_critic_policy
     args:
       model_name: gpt2
       apply_model_parallel: True
       top_mask: 50            # ← 档位 1：只保留 50 个合法 token
       mask_type: 'learned_top_k'
       target_update_iterations: 100
       generation_kwargs:
         do_sample: True
         top_k: 0
         min_length: 20
         max_new_tokens: 20     # 必须与 env 的 max_episode_length 对齐（u1-l3 的纪律）
   ```

2. **缩短训练轮数以便快速对照**。把两份配置的 `train_evaluation.n_iters` 从 200 降到 30 左右（`eval_every`/`save_every` 保持 10 即可）。为了让两次实验的结果目录不互相覆盖，运行时用不同的 `--experiment_name`。

3. **分别启动训练**（命令承接 u1-l2 的入口脚本）：

   ```bash
   python scripts/training/train_text_generation.py \
       --config_path scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_nlpo_top50.yml \
       --experiment_name nlpo_top50

   python scripts/training/train_text_generation.py \
       --config_path scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_nlpo_top500.yml \
       --experiment_name nlpo_top500
   ```

4. **对比两份日志**。在每个实验的结果目录（`{base_path}/{project_name}/{experiment_name}/`，u1-l2）下：
   - `rollout_info.jsonl`：看 `rollout_info/ep_rew`（纯任务奖励，u5-l1）与 `rollout_info/ep_kl_rew` 随迭代的变化；
   - `training_info.jsonl`：看 `ppo/entropy_loss`（注意日志键前缀是 `ppo/`，NLPO 沿用了 PPO 的键名）。

5. **回答两个分析题**：
   - 哪一档的 `ppo/entropy_loss` 更接近 0？为什么？（提示：`entropy_loss = -mean(entropy)`，而熵是在**掩码后分布**上算的——合法集合只有 50 个动作时，熵天然更低。）
   - 两档实验的 `ep_rew` 曲线谁爬得快、谁更容易卡住？掩码更紧意味着探索空间被强约束在"mask 模型认为的 top-k"里，对"生成递增数字"这种需要精确拼写数字序列的任务是助力还是阻力？

6. **解释 `min_tokens_to_keep` 的兜底作用**并验证：这一档实验用的是 `learned_top_k`，`min_tokens_to_keep` **并不参与**（兜底只写在 `learned_top_p` 分支里）。若想让兜底生效，做一个附加小实验：把 `mask_type` 改回 `learned_top_p`、`top_mask` 设成 `0.01`（极苛刻的概率阈值），用 4.1.4 的脚本数一数每步合法动作数——你应该观察到它**不会**塌缩到几个，而是稳定在 100 附近（默认 `min_tokens_to_keep: 100`），因为兜底条款保证至少这么多 token 合法。这就是"掩码再紧也不至于让策略每步只剩唯一选择"的安全阀。

**需要观察的现象**：
- top50 跑法：`ppo/entropy_loss` 数值上更靠近 0（熵低），采样集中在 mask 模型眼里的少数 token；
- top500 跑法：熵更高，行为更接近不掩码的 PPO；
- `ep_rew`：两档都应相对初始水平上升（合成任务奖励可学），但上升速率与最终水平可能不同。

**预期结果**：定性预期如上；具体数值、两档谁更优**待本地验证**——"生成递增数字"任务里掩码是助力还是阻力取决于 mask 模型（初始为 gpt2 副本）的 top-k 里数字 token 的占比，建议以实测曲线为准，并把观察写进你的实验笔记。若没有 GPU：如步骤 0 所述，纯 CPU 环境无法跑通 NLPO 训练，此时可把本实践降级为——用 4.2.4 的分布实验验证"熵随掩码收缩"的机制、用 4.1.4 的思路阅读 `MaskLogitsProcessorCasualLM` 三个分支、完成 4.3.4 的数据流追踪表，学习目标中的概念性条目仍可完整达成。

## 6. 本讲小结

- **NLPO = PPO + 动作掩码**：`train()` 与 PPO 几乎逐行相同，真正的增量在策略层——masked 策略多维护一个 mask 模型，`generate` 时用 `MaskLogitsProcessorCasualLM` 把非法 token 的 logits 置 \(-\infty\)，等效地把 50257 维词表动作空间收缩为每步动态的 top-k/top-p 合法子集。
- **掩码是"learned"的**：mask 模型初始为 policy 副本（`mask_type` 含 `learned` 时），每 `target_update_iterations` 轮由 `update_mask_model()` 重新 deepcopy 当前策略，掩码边界随训练共同演化；`top_mask: -1` 退化为全词表。
- **掩码在两处各生效一次**：采样期在 HF `sample` 循环里以 \(-\infty\) logits 屏蔽（决定"能生成什么"）；训练期由 `MaskableCategorical.apply_masking` 以概率置 0 重建分布（决定"log_prob 在哪个分布上算"），后者用 0 概率而非负无穷是刻意为之的数值稳定选择。
- **掩码必须随转移落盘**：rollout 存的 `old_log_prob` 是掩码后分布的 log_prob，训练时 `evaluate_actions` 必须重放同一掩码，第一次迭代的 ratio 才为 1——这是 `MaskableDictRolloutBuffer` 多存一份 `action_masks`（默认全 1，兼容 PPO）的根本原因。
- **KL 与掩码解耦**：与参考模型的偏离始终用 raw 通道度量（`kl_div = raw_log_probs − ref_log_probs`），掩码只约束探索与 PPO 目标，不改变"别跑偏"那把尺子。
- **兜底与例外**：`min_tokens_to_keep` 只在 `learned_top_p` 分支生效，防止分布尖锐时合法集合塌缩；特殊 token（EOS 等）永远强制合法；`topk` 分支用的是策略自身 logits，mask 模型形同虚设。

## 7. 下一步学习建议

- **进入第 6 单元**：NLPO 是四个算法里最"重"的一个，它的装配涉及 Policy/Algorithm/Wrapper 三个注册表的协作——这正是 [u6-l1（OnPolicyTrainer 装配）] 与 [u6-l2（七大注册表）] 的主题，建议按序学习。
- **动手扩展**：本讲的 `update_mask_model` 与 `MaskLogitsProcessorCasualLM._get_action_masks` 是天然的二次开发切点。u7-l3 会带你子类化 masked 策略定制 critic 与掩码来源；u7-l2 则带你写自己的 `train()`。
- **延伸阅读**：掩码思想的源头是 invalid action masking 综述（[arXiv:2006.14171](https://arxiv.org/abs/2006.14171)，nlpo.py 文档字符串引用），NLPO 算法本身出自 RL4LMs 团队的论文（README 引用）；对照阅读 `rl4lms/envs/text_generation/policy/seq2seq_policy.py` 里的 `MaskedSeq2SeqLMActorCriticPolicy`（L345 起）可以体会两族策略在掩码实现上的镜像与细微差异（如 top-p 兜底差 1 个 token）。
- **如果想立刻加深本讲**：把综合实践里 `target_update_iterations` 也做个对照（如 10 vs 200，注意 `n_iters` 需大于它才能观察到更新发生），观察"掩码边界追策略"的快慢对 `ep_rew` 与 `ep_kl_rew` 的影响。
