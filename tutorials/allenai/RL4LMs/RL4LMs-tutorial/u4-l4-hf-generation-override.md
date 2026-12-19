# 改造 HF generate：返回每步的 raw/processed logits

## 1. 本讲目标

在 [u4-l2](u4-l2-causal-policy.md) 中我们看到了策略的 rollout 期"三路增量前向"，但那里刻意跳过了一个前提问题：**rollout 的动作序列最开始是从哪里来的？** 答案是 HuggingFace 的 `model.generate()`——它一次性把整个 batch 的 episode 全部生成完。可原生 `generate` 只把"最终文本"交给你，RL 需要的却是**每一步的分布信息**。本讲就讲 RL4LMs 为此做的最"黑魔法"的一件事：**fork 一份 transformers 的生成代码，并用运行时基类替换把模型的 `generate` 悄悄换掉**。

读完本讲，你应该能够：

1. **理解为什么 rollout 需要每步 logits 而不只是最终文本**——PPO 的 importance ratio、KL 奖励、NLPO 的动作掩码，全都建立在"每个时间步的分布"之上。
2. **读懂 `__bases__` 替换技巧的原理与风险**——`override_generation_routines` 如何在不改动 transformers 源码的前提下，把 `GPT2LMHeadModel` 的继承基类从 `GenerationMixin` 换成打补丁的 `GenerationMixinWithRawScores`，以及这种元编程的代价。
3. **知道 `GenerationOutputs` 各字段的来源**——`step_wise_logprobs`、`step_wise_actions`、`gen_tokens`、`gen_texts`、`action_masks` 分别由哪段代码、从 `generate` 输出的哪一部分加工而来。

本讲处于 u4 单元的收尾位置：u4-l1 讲契约、u4-l2/u4-l3 讲两族策略的实现，本讲讲它们共同依赖的**底层生成设施**。

## 2. 前置知识

### 2.1 HF `generate()` 的基本工作方式

transformers 的 `model.generate()` 内部是一个自回归循环：每轮前向取 `outputs.logits[:, -1, :]`（下一个 token 的全词表分数，即 **logits**），经过两类"整形器"后再采样：

- **LogitsProcessor**：硬约束，比如"没到最短长度前禁止 EOS"（`MinLengthLogitsProcessor`）。本框架还给它扩展了自定义的 `MaskLogitsProcessorCasualLM`（NLPO 动作掩码，把非法 token 的 logits 置 `-inf`）。
- **LogitsWarper**：软整形，比如 top-k / top-p 过滤（把落选 token 的 logits 置 `-inf`，等价于从采样分布中删除）。注意在 4.18 里 processor 与 warper 共用同一个 `LogitsProcessorList` 容器，只是分别由 `generate` 内的 `logits_processor` / `logits_warper` 两个变量先后作用。

之后对整形完的分数做 `softmax` → `multinomial` 采样出下一个 token。当传入 `output_scores=True, return_dict_in_generate=True` 时，`generate` 返回的 `ModelOutput` 里会有一个 `scores` 元组——**每一步一个元素**。原生 transformers 4.18 里，`sample` 模式存的是**整形后**的分数（processed），整形前的原始 logits 在循环里就被覆盖丢掉了。

### 2.2 承接前几讲的结论

以下结论直接沿用，不再展开推导：

- **u4-l1**：`PolicyOutput` 有 raw / processed 双通道 log-prob——raw 与 ref 模型输出相减算 KL，processed 进 buffer 作 PPO 的旧 log-prob；未掩码时两者相同。
- **u4-l2**：causal 策略 rollout 期的三路前向（policy/value/ref）靠 `past_model_kwargs` 逐 token 增量计算，`raw_log_probs`、`log_probs`、`values`、`ref_log_probs` 都来自这三路前向。
- **u2-l3**：观测是六键定长张量，`input_*` 的形状是 \(1 \times (L_p + L_c)\)，左 padding、右对齐。
- **u1-l3**：`generation_kwargs.max_new_tokens` 必须与 `env.max_episode_length` 对齐；rollout 配置里写的是 `do_sample: True`。

### 2.3 本讲的新术语

| 术语 | 含义 |
| --- | --- |
| raw logits | 模型 LM head 直接输出的、未经任何 processor/warper 整形的每步全词表分数 |
| processed logits | 经过 `LogitsProcessorList` + `LogitsProcessorList`（warper）整形后、真正用于采样的分数；被过滤的位置是 `-inf` |
| `GenerationMixin` | transformers 中承载 `generate`/`sample`/`greedy_search` 等方法的混入基类，所有 `*LMHeadModel` 都继承它 |
| `__bases__` 替换 | 在运行时把一个类的直接基类列表改掉，从而改变方法解析顺序（MRO）的元编程技巧 |
| MRO | Method Resolution Order，Python 查找属性/方法时遍历基类的顺序，`cls.__mro__` 可查看 |

## 3. 本讲源码地图

| 文件 | 在本讲中的角色 |
| --- | --- |
| [rl4lms/envs/text_generation/hf_generation_utils.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/hf_generation_utils.py) | 主角：transformers 4.18 `generation_utils.py` 的私有 fork（3493 行），`GenerationMixinWithRawScores` 与 `override_generation_routines` 都在这里 |
| [rl4lms/envs/text_generation/policy/base_policy.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py) | 消费方之一：基类 `generate()` 把 scores 加工成 `GenerationOutputs`；也是 `min_length` 修正的所在地 |
| [rl4lms/envs/text_generation/policy/causal_policy.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py) | 调用 `override_generation_routines` 的现场；`MaskedCausalLMActorCriticPolicy.generate` 是双通道的完整消费者 |
| [rl4lms/envs/text_generation/policy/seq2seq_policy.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/seq2seq_policy.py) | 同样的 override 调用现场（T5 族） |
| [rl4lms/algorithms/common/maskable/logits_processor.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/maskable/logits_processor.py) | NLPO 掩码处理器：processed logits 里 `-inf` 的制造者 |
| [rl4lms/envs/text_generation/alg_wrappers.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py) | `generate_batch`：把 `GenerationOutputs` 逐步喂回环境与三路前向的下游 |
| [scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml) | 实例配置：rollout 的 `generation_kwargs` 长什么样 |
| [requirements.txt](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/requirements.txt) | 锁版证据：`transformers==4.18.0`，整个 fork 的存活前提 |

## 4. 核心概念与源码讲解

### 4.1 为什么 rollout 需要每步的 logits

#### 4.1.1 概念说明

先想清楚一个"效率账"。RL4LMs 的 rollout（u5-l1 将精读的 `generate_batch`）不是逐步地问模型"下一个 token 该是什么"，而是**一次 HF generate 批量采完所有 episode 的全部动作**，然后再把这些动作逐步"回放"给环境和三路前向。这样 KV 缓存只需在 generate 内部维护一遍，`n_envs` 个环境并行采样的吞吐远高于逐步交互。

但这个设计立刻带来一个数据缺口：**RL 更新需要的是"每个时间步的策略分布"，而原生 `generate(output_scores=True)` 交出来的东西并不合用**：

1. **PPO 的 importance ratio 需要采样时刻的 log-prob**。\[ \text{ratio}(\theta) = \exp\left( \log \pi_\theta(a_t \mid s_t) - \log \pi_{\text{old}}(a_t \mid s_t) \right) \] 这里的 \(\log \pi_{\text{old}}\) 必须是**采样那个瞬间**、模型实际依据的分布。
2. **KL 奖励需要"模型的真实分布"**。u5-l2 会讲 \( r_{\text{KL}} = -c \cdot (\log \pi(a_t) - \log \pi_{\text{ref}}(a_t)) \)，两侧都必须是未整形的 raw logits 上的值，否则 KL 的含义就变了。
3. **NLPO 的动作掩码藏在 processed logits 里**。掩码处理器把非法 token 置成 `-inf`，事后只有拿到 processed logits 才能恢复"这一步哪些动作合法"。

而原生 transformers 4.18 的 `sample` 循环里，整形前的 logits 在下一步就被覆盖了——**raw 信息在循环内部就永久丢失**。这不是能在 `generate` 外面再包一层能解决的：外包一层只能拿到已经丢信息的返回值。所以 RL4LMs 的作者选择**把循环本身换掉**。

#### 4.1.2 核心流程

```text
rollout 需要逐步分布
        │
        ▼
原生 generate 只存 processed 分数，raw 循环内即丢
        │
        ▼
解法：fork 整个 generation_utils.py
      在 sample 循环里 clone 一份 raw、与 processed 成对存入 scores
        │
        ▼
但模型类还继承着原生 GenerationMixin
        │
        ▼
override_generation_routines：运行时把 __bases__ 里的
GenerationMixin 换成 GenerationMixinWithRawScores
        │
        ▼
策略的 generate() 调用时自动走到补丁版实现
```

#### 4.1.3 源码精读

这个文件的第一行就暴露了它的身份——它 import 的全是 transformers 4.18 的**内部模块**：

[rl4lms/envs/text_generation/hf_generation_utils.py:17](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/hf_generation_utils.py#L17) 从 4.18 版的模块路径引入原生 `GenerationMixin`（这是后面要被替换的目标）；

[rl4lms/envs/text_generation/hf_generation_utils.py:27-55](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/hf_generation_utils.py#L27-L55) 引入束搜索、logits 处理器与停止判据等全部依赖——这些模块路径在 4.22+ 的 transformers 里已重组为 `transformers.generation.*`，所以 [requirements.txt:16](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/requirements.txt#L16) 把版本死锁在 `transformers==4.18.0`。

rollout 的真实调用链是这样的（自下往上读）：

[rl4lms/envs/text_generation/alg_wrappers.py:159-163](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L159-L163) rollout 主链路调用 `self.policy.generate(input_ids, attention_mask, tokenizer)`，一次拿回整个 batch 的 `GenerationOutputs`；

[rl4lms/envs/text_generation/policy/base_policy.py:229-235](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L229-L235) 基类 `generate()` 里对策略模型调用 `unwrap_model(self._policy_model).generate(..., return_dict_in_generate=True, output_scores=True, ...)`——注意它拿的是**被换过类的那个模型实例**。

#### 4.1.4 代码实践

**源码阅读型实践：画一张"谁消费哪个字段"的表。**

1. **实践目标**：在动手跑代码之前，先从源码层面确认 `generate` 的输出到底被谁用了什么。
2. **操作步骤**：对照阅读 [rl4lms/envs/text_generation/policy/base_policy.py:237-263](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L237-L263)（生产方）与 [rl4lms/envs/text_generation/alg_wrappers.py:159-179](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L159-L179)（消费方），填出下表：

| `GenerationOutputs` 字段 | 来源（base_policy.py 行号） | 消费方（alg_wrappers.py 行号） | 实际用途 |
| --- | --- | --- | --- |
| `step_wise_actions` | 每步 `gen_tokens[:, step]` | L177-179 的 zip，喂给 `env.step` 与三路前向 | **核心**：rollout 的动作流 |
| `step_wise_logprobs` | 在 raw logits 上重建的 \(\log \pi(a_t)\) | L178 出现在 zip 里，但绑定给 `_`，被丢弃 | 调试/参考通道（见 4.3.3） |
| `gen_tokens` / `gen_texts` | `sequences` 末尾切片 + decode | 评估管线（u3-l3 的 `evaluate_on_samples`） | 预测落盘 |
| `action_masks` | 仅 masked 策略有（causal_policy.py） | L171-175，转成每步的 `masks` | NLPO 掩码数据流 |

3. **需要观察的现象**：`step_wise_logprobs` 在 generate_batch 里被 `_` 丢弃——训练用的 log-prob 全部来自三路增量前向重算。
4. **预期结果**：你会得出本讲的一个重要结论——**补丁版 generate 的不可替代产出是"动作序列 + （NLPO 的）掩码"，而不是 log-prob 本身**；log-prob 由前向通道独立计算（u5-l1 展开）。

#### 4.1.5 小练习与答案

**练习 1**：既然训练用的 log-prob 由三路前向重算，那 patched generate 返回每步 raw logits 是不是多余的？

**参考答案**：不多余。raw logits 至少支撑三件事：(1) masked 策略要拿 processed logits 恢复动作掩码，掩码必须逐位来自采样瞬间；(2) `step_wise_logprobs` 提供了与三路前向相互印证的参考值（两套实现不一致时能暴露 KV 缓存 bug）；(3) 没有 scores 元组，`seq_length = len(gen_output["scores"])` 就无法确定"实际生成了几步"、`gen_tokens` 也无从从 `sequences` 里切出来。

**练习 2**：为什么不能简单地写 `model.generate = patched_generate` 这种实例级猴子补丁？

**参考答案**：因为要改的是 `sample()`/`greedy_search()` **循环体内部**的记账逻辑（在每步 clone raw、成对追加进 `scores`），而不是 `generate()` 这一个入口。外面包一层 `generate` 只能后处理返回值，而 raw logits 在原生循环内就被覆盖了，事后无法恢复。

---

### 4.2 `override_generation_routines`：用 `__bases__` 替换给模型换"心脏"

#### 4.2.1 概念说明

fork 出补丁类 `GenerationMixinWithRawScores` 只完成了一半——还得让**模型实例真的用它**。在 transformers 4.18 里，`GPT2LMHeadModel` 的继承关系是：

```text
GPT2LMHeadModel(GPT2PreTrainedModel, GenerationMixin)
```

`generate`、`sample` 这些方法都是顺着 MRO 从 `GenerationMixin` 上找到的。Python 允许对兼容的类在运行后重新赋值 `cls.__bases__`，赋值后解释器会重算 MRO。于是查找 `generate` 时就会先命中 `GenerationMixinWithRawScores` 的版本——**模型类没被继承出新子类，但行为已经整体切换**。这相当于给模型做了一个"心脏移植手术"：外壳（权重、forward）不变，换掉的是生成循环这套循环系统。

#### 4.2.2 核心流程

`override_generation_routines(cls)` 的算法：

```text
函数 override(cls):
    bases = list(cls.__bases__)
    对每个位置 i:
        若 bases[i] == 原生 GenerationMixin:
            bases[i] = GenerationMixinWithRawScores     # 换基类
        若 bases[i] != object:
            bases[i] = override(bases[i])               # 沿继承链递归
    cls.__bases__ = tuple(bases)                         # 提交变更、重算 MRO
    返回 cls
```

之所以要递归，是因为 `GenerationMixin` 可能不出现在第一层基类里（某些模型类隔层继承）。注意 `GenerationMixinWithRawScores` 自身的基类是 `(object,)`，递归进去后原样返回，不会无限循环。

#### 4.2.3 源码精读

整个"手术"只有 12 行：

[rl4lms/envs/text_generation/hf_generation_utils.py:3481-3492](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/hf_generation_utils.py#L3481-L3492) `override_generation_routines` 的全部实现：遍历直接基类、把 `GenerationMixin` 替换为补丁类、对非 `object` 基类递归处理，最后重新赋值 `__bases__` 完成替换。

补丁类本体：

[rl4lms/envs/text_generation/hf_generation_utils.py:382](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/hf_generation_utils.py#L382) `class GenerationMixinWithRawScores:`——transformers 4.18 `generation_utils.GenerationMixin` 的完整拷贝加改动，方法签名与原版完全一致（`generate` 入口在 [L867](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/hf_generation_utils.py#L867)）。

两个调用现场，模式完全一致：

[rl4lms/envs/text_generation/policy/causal_policy.py:68-72](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L68-L72) `_build_model_heads` 里加载 GPT-2 后立即执行 `self._policy_model.__class__ = override_generation_routines(type(self._policy_model))`。注意 `override_generation_routines` 返回的就是**被原地修改后的同一个类对象**，所以 `__class__` 再赋值严格说是冗余的——真正的变异发生在函数内部的 `cls.__bases__ = ...`，而且**对进程内所有该类实例全局生效**。

[rl4lms/envs/text_generation/policy/seq2seq_policy.py:66-73](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/seq2seq_policy.py#L66-L73) T5 族策略的 `_build_model_heads` 同样处理。注意只有 **policy 模型**被显式 patch；value 模型是重新 `from_pretrained` 的（不需要 generate，无妨），ref 模型是 `deepcopy(policy)` 得到的——类对象共享，自然也是 patch 过的。

**风险清单**（读懂这个技巧的代价与收益）：

1. **全局副作用**：改的是类不是实例。进程里后续任何 `GPT2LMHeadModel.from_pretrained(...)` 新建的实例也全是补丁行为，且**进程内无法撤销**——MRO 没有备份。
2. **静态工具失明**：IDE 跳转、类型检查看到的还是原生 `generate`，调试时只有 `type(model).__mro__` 能揭穿真相。
3. **版本强耦合**：整份 fork import 的是 4.18 的私有模块路径，升级 transformers 即断（这也是 [requirements.txt:12-16](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/requirements.txt#L12-L16) 精确锁版的原因之一）。
4. **赋值约束**：`cls.__bases__ = ...` 只在旧新基类内存布局兼容时被 Python 允许（都是普通类时成立），这不是无限制的元编程。

#### 4.2.4 代码实践（本讲主实践）

**对 gpt2 先后对比：未打补丁 vs 打补丁后 `generate(output_scores=True)` 的 scores 结构。**

1. **实践目标**：亲手验证 (a) 补丁后 `scores` 的每个元素是 `(raw, processed)` 二元组；(b) 未打补丁时是原生结构（单张量）；(c) 补丁不改变采样行为本身。
2. **操作步骤**：先 `pip install -e .` 确保 `rl4lms` 可导入且 transformers 为 4.18.0（u1-l1 已完成）。新建脚本（**以下为示例代码**），注意顺序：**先跑未打补丁的 generate，再 patch**——因为 patch 无法在同进程内撤销：

```python
# demo_override.py —— 示例代码
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer
from rl4lms.envs.text_generation.hf_generation_utils import (
    GenerationMixinWithRawScores, override_generation_routines,
)

tok = AutoTokenizer.from_pretrained("gpt2")
model = AutoModelForCausalLM.from_pretrained("gpt2")
input_ids = tok("Once upon a time", return_tensors="pt").input_ids   # 4 个 token

gen_kwargs = dict(do_sample=True, max_new_tokens=8, pad_token_id=tok.eos_token_id,
                  return_dict_in_generate=True, output_scores=True)

torch.manual_seed(42)
before = model.generate(input_ids, **gen_kwargs)          # ① 原生行为

model.__class__ = override_generation_routines(type(model))  # ② 打补丁

torch.manual_seed(42)
after = model.generate(input_ids, **gen_kwargs)            # ③ 补丁行为

print(type(model).__mro__[0], "MRO 里有补丁类:", GenerationMixinWithRawScores in type(model).__mro__)
print("before: scores[0] 类型 =", type(before.scores[0]), "形状 =", before.scores[0].shape)
raw, processed = after.scores[0]
print("after : scores[0] 类型 =", type(after.scores[0]),
      "raw 形状 =", raw.shape, "processed 形状 =", processed.shape)

# ===== 规格要求的"3 行代码记录差异" =====
diff_1 = f"补丁前 scores[0] 是 {type(before.scores[0]).__name__}，补丁后是 {type(after.scores[0]).__name__}"
diff_2 = f"补丁前只拿得到整形后分数；补丁后 raw 与 processed 元素相等: {torch.equal(raw, processed)}"
diff_3 = f"两种情况下采到的序列完全一致: {torch.equal(before.sequences, after.sequences)}"
print(diff_1); print(diff_2); print(diff_3)
```

3. **需要观察的现象**：
   - `before.scores[0]` 是 `torch.Tensor`，形状 `torch.Size([1, 50257])`（gpt2 词表 50257）；
   - `after.scores[0]` 是 `tuple`，两个元素形状均为 `(1, 50257)`；
   - `len(after.scores)` 等于实际生成步数（中途采到 EOS 会提前结束，少于 8）；
   - `diff_2` 的相等性取决于 gpt2 config 的默认 `top_k=50` 是否生效——见下面"预期结果"的两种情况。
4. **预期结果**：MRO 中出现 `GenerationMixinWithRawScores`；`diff_3` 为 True（补丁只改记账，不动采样，同 seed 下序列一致——**待本地验证**）。`diff_2` 有一个值得注意的分岔：transformers 4.18 的 `PretrainedConfig` 默认 `top_k=50`，`sample` 模式会启用 `TopKLogitsWarper`，此时 processed 是 top-k 过滤后的（约 50 个有限值、其余 `-inf`），`torch.equal(raw, processed)` 为 **False**；若显式传 `top_k=0` 再跑，则相等为 **True**。到底走哪一支取决于你环境里 gpt2 config 的实际默认值，**待本地验证**。
5. **如果无法确定运行结果**：具体的形状（`(1, 50257)`）与类型（Tensor vs tuple）由源码逻辑决定，可从 4.3 节的代码直接推出；涉及采样值与相等性的结论均标注**待本地验证**。

#### 4.2.5 小练习与答案

**练习 1**：`override_generation_routines(type(self._policy_model))` 返回后再赋值给 `self._policy_model.__class__`，这步赋值能否省略？

**参考答案**：能。函数内部 `cls.__bases__ = tuple(bases)` 已经原地改了类对象，而 `type(self._policy_model)` 拿到的正是那个被改的类，进程内所有实例（包括 `self._policy_model`）立即生效。再赋值 `__class__` 只是把它写成显式语句，可读性大于功能性。

**练习 2**：如果换一个 transformers 版本（比如 4.30）安装 RL4LMs，会在哪一步失败？

**参考答案**：在 import 阶段就失败。[hf_generation_utils.py:17-55](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/hf_generation_utils.py#L17-L55) 引用的 `transformers.generation_utils`、`transformers.generation_logits_process`、`transformers.generation_stopping_criteria` 等模块路径在 4.22+ 已迁移到 `transformers.generation` 包下，会直接 `ModuleNotFoundError`。

**练习 3**：为什么 ref 模型（KL 参考模型）不需要单独 patch？

**参考答案**：[causal_policy.py:75](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L75) 的 `deepcopy(self._policy_model)` 拷贝的是实例，实例的 `__class__` 指向已被 patch 的同一个类对象，所以 ref 天然就是补丁版。ref 只用于 `get_log_probs_ref_model` 的前向，不调用 generate，patch 与否对它无行为影响——这恰好说明"换心脏"只对 generate 路径有意义。

---

### 4.3 raw + processed 双通道：`sample` 的改造与 `GenerationOutputs`

#### 4.3.1 概念说明

补丁的核心改动只有一处，但设计意图深。每个生成步维护**两条并行的 logits 通道**：

- **raw 通道**：`outputs.logits[:, -1, :]` 的克隆——模型此刻的真实分布（softmax 前）。用于重建 \(\log \pi(a_t \mid s_t)\)、与 ref 模型对齐语义。
- **processed 通道**：processor + warper 整形后的分数——**采样实际依据的分布**。被置 `-inf` 的位置就是"这一步被禁止的动作"。NLPO 正是从这条通道恢复掩码：掩码 = `~torch.isneginf(processed)`。

两条通道回答两个不同的问题：**"模型想做什么"**（raw）与**"策略实际允许做什么"**（processed）。PPO 的 ratio 用采样时刻的真实行为（processed 上采到的动作），KL 用模型分布（raw 与 ref）；在无掩码、无 warper 时两通道数值相同（u4-l1 已述）。

#### 4.3.2 核心流程

补丁版 `sample` 的每步循环（对照原生 4.18 的差异用 `★` 标出）：

```text
循环每一步:
    前向 → outputs.logits[:, -1, :]
    ★ next_token_logits_raw = logits.clone()        # 整形前留底
    processed = logits_processor(input_ids, logits, ★model_inputs=model_inputs)
    processed = logits_warper(input_ids, processed)
    ★ 若 output_scores: scores += ((raw, processed),)   # 原生只存 processed
    probs = softmax(processed); action = multinomial(probs)
    追加 action、更新 KV 缓存、判断停止
```

`generate()` 的模式分派逻辑（[L1310-1336](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/hf_generation_utils.py#L1310-L1336)）原样保留：`do_sample=True` 且 `num_beams=1` 走 `self.sample`。

#### 4.3.3 源码精读

**改动点一：clone 时机**。

[rl4lms/envs/text_generation/hf_generation_utils.py:1976-1988](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/hf_generation_utils.py#L1976-L1988) `sample` 循环里先用 `.clone()` 留下 raw 底片，再让 processor/warper 去整形，最后把 `(raw, processed)` 成对追加进 `scores`。原生 4.18 在同一位置只做 `scores += (next_token_scores,)`——只有 processed，raw 永久丢失。

**改动点二：processor 调用签名扩展**。

[rl4lms/envs/text_generation/hf_generation_utils.py:1980-1981](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/hf_generation_utils.py#L1980-L1981) 调用 logits_processor 时多传了 `model_inputs=model_inputs`（greedy 分支同样处理，见 [L1733-1734](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/hf_generation_utils.py#L1733-L1734)）。这不是装饰——NLPO 的 `MaskLogitsProcessorCasualLM.__call__(input_ids, scores, model_inputs)` 需要完整的模型输入才能给 mask 模型做前向（见 4.3 节末）。

**采样仍在 processed 上**。

[rl4lms/envs/text_generation/hf_generation_utils.py:2005-2006](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/hf_generation_utils.py#L2005-L2006) `softmax` + `torch.multinomial` 用的是 processed 分数——`-inf` 位置的 token 概率严格为 0，掩码因此对采样有硬约束力。

**各生成模式的 scores 结构对照**（fork 内实况，消费方必须按元组解包）：

| 模式 | 触发条件 | `scores` 每个元素 | 源码位置 |
| --- | --- | --- | --- |
| `greedy_search` | `num_beams=1, do_sample=False` | raw 单张量 | [L1716](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/hf_generation_utils.py#L1716) |
| `sample` | `num_beams=1, do_sample=True` | **(raw, processed) 二元组** | [L1988](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/hf_generation_utils.py#L1988) |
| `beam_search` | `num_beams>1, do_sample=False` | 循环中存 raw 单张量（[L2277](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/hf_generation_utils.py#L2277)）；encoder-decoder 最终用 `compute_beam_search_raw_logits`（[L825-864](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/hf_generation_utils.py#L825-L864)）按获胜束重建为 `(tensor, None)` 元组（[L2364-2374](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/hf_generation_utils.py#L2364-L2374)） | 结构不统一 |
| `beam_sample` | `num_beams>1, do_sample=True` | (raw, processed) 二元组 | [L2620](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/hf_generation_utils.py#L2620) |
| `group_beam_search` | `num_beam_groups>1` | processed 单张量 | [L3042](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/hf_generation_utils.py#L3042) |
| `constrained_beam_search` | `constraints != None` | (raw, processed) 二元组 | [L3351](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/hf_generation_utils.py#L3351) |

这张表揭示一个**隐含契约**：策略层按 `raw_logits, processed_logits = logits` 解包（要求元组），只有 `sample`（和两个 beam 采样变体）满足——所以 rollout 配置事实上必须 `do_sample: True`。全部 42 份任务配置无一例外（如 [gpt2_ppo.yml:42-44](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L42-L44) 的 `do_sample: True`）。若配成 greedy，`base_policy.generate` 会在解包单张量时直接抛 `ValueError`。

**消费方 A：基类策略（PPO / A2C / TRPO 路径）**。

[rl4lms/envs/text_generation/policy/base_policy.py:237-241](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L237-L241) 用 `len(gen_output["scores"])` 得到实际生成步数，再从 `sequences` 末尾切出 `gen_tokens`（causal 模型的 `sequences` 含 prompt，必须切；seq2seq 的 `sequences` 只含解码器输出）。

[rl4lms/envs/text_generation/policy/base_policy.py:249-258](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L249-L258) 逐步解包 `raw_logits, _ = logits`（丢弃 processed），在 raw 上建 `Categorical` 并对采样动作取 `log_prob`，得到 `step_wise_logprobs`。如 4.1.4 的表所述，这个字段在 `generate_batch` 的 zip 中被丢弃——训练用 log-prob 全部来自三路前向（[alg_wrappers.py:177-179](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L177-L179) 中绑定 `_`），两套实现互为印证。

[rl4lms/envs/text_generation/policy/base_policy.py:88-99](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L88-L99) `GenerationOutputs` 数据类的五个字段；基类在 [L260-262](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L260-L262) 只填前四个（`action_masks` 默认 None）。

**消费方 B：masked 策略（NLPO 路径）——双通道的完整形态**。

[rl4lms/envs/text_generation/policy/causal_policy.py:557-565](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L557-L565) `MaskedCausalLMActorCriticPolicy.generate` 调 generate 时额外传入 `logits_processor=[self.logits_processor]`（掩码处理器，在 [L376-384](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L376-L384) 构造），并在每次 generate 前 `self.logits_processor.reset()`（[L509](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L509)）清空处理器内部缓存的 KV 状态。

[rl4lms/envs/text_generation/policy/causal_policy.py:583-597](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L583-L597) 双通道解包 `raw_logits, processed_logits = logits`；log-prob 在 raw 上重建；**动作掩码用 `action_mask = ~torch.isneginf(processed_logits)` 从 processed 的 `-inf` 位置反向恢复**——掩码不是额外传出来的，而是"藏"在 processed logits 里带出来的。[L591-592](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L591-L592) 的 `if processed_logits is not None` 是给 beam_search 那条 `(tensor, None)` 路径留的兜底（源码注释原话："TBD: workaround due to beam search not returning processed logits yet"）。

`-inf` 的制造者在掩码处理器里：

[rl4lms/algorithms/common/maskable/logits_processor.py:144-156](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/maskable/logits_processor.py#L144-L156) `MaskLogitsProcessorCasualLM.__call__` 先由 mask 模型（ref 模型或 learned 模型）的分布选出 top-k 合法动作（[L138-140](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/maskable/logits_processor.py#L138-L140) 保证 bos/eos 等特殊 token 永远合法），再用 `torch.masked_fill(scores, ~action_masks, -float("Inf"))` 把其余 token 置 `-inf`——这就是 processed 通道里掩码的物理形态，也是 NLPO"等效缩小动作空间"的实现（u5-l5 展开）。

#### 4.3.4 代码实践

**处理 scores 元组：重建 log-prob、恢复掩码。**

1. **实践目标**：在 4.2.4 脚本的基础上，模仿策略层的手法消费 `(raw, processed)` 二元组。
2. **操作步骤**（**示例代码**，接在 4.2.4 脚本之后）：

```python
from torch.distributions import Categorical

gen = after                       # 4.2.4 里补丁后的输出
seq_len = len(gen.scores)
actions = gen.sequences[:, -seq_len:]          # 模仿 base_policy.py:237-241

for t, (raw, processed) in enumerate(gen.scores):
    a_t = actions[:, t]
    lp_raw = Categorical(logits=raw).log_prob(a_t)      # 模仿 base_policy.py:255-256
    mask = ~torch.isneginf(processed)                   # 模仿 causal_policy.py:594
    print(f"step {t}: action={a_t.item()}, log_prob={lp_raw.item():.4f}, "
          f"合法动作数={mask.sum().item()}, 动作在掩码内={bool(mask[0, a_t])}")
```

3. **需要观察的现象**：每步打印的"合法动作数"——默认配置（`top_k=50` 生效）应约为 50；动作一定落在掩码内（采样发生在 processed 上）。
4. **预期结果**：`动作在掩码内` 全部为 True；`log_prob` 为有限值。`合法动作数` 的具体数值取决于你的 config 默认 warper，**待本地验证**。
5. 补充：`~torch.isneginf` 这种"从 processed 反推掩码"的写法只在 `-inf` 是唯一非法标记时成立，所以掩码处理器恰好用 `-inf` 而不是别的大负数（如 -1e9）填充——这是一个跨文件的隐式约定。

#### 4.3.5 小练习与答案

**练习 1**：为什么 `step_wise_logprobs` 用 raw 而不是 processed 上的 log-prob？

**参考答案**：raw 上的 \(\log \pi(a_t)\) 与 `get_log_probs_ref_model` 输出的 ref log-prob 同源同义（都是未整形分布），二者相减才是合法的 KL；processed 上的分布在掩码/warper 生效时是被"削过"的，语义已不是模型本身。此外被 top-k 过滤的 token 在 processed 上是 `-inf`，log_prob 会得到 `-inf`/`nan`——[alg_wrappers.py:203-208](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L203-L208) 的有限性断言会拦住这类错误。

**练习 2**：NLPO 为什么不单独把掩码作为第三条通道传出来，而要从 processed logits 反推？

**参考答案**：HF generate 的返回值结构是固定的 dataclass（`SampleDecoderOnlyOutput` 等），往里面塞新字段会破坏与原生结构的兼容；而掩码处理器本来就要把非法 token 置 `-inf` 才能约束采样，`-inf` 位置与掩码是**同一个信息的两种编码**，`~isneginf` 零成本还原。代价是 beam search 路径 processed 为 None（未实现），只能跳过掩码恢复（causal_policy.py:591-592 的兜底）。

---

### 4.4 生成参数适配：`min_length` 修正

#### 4.4.1 概念说明

rollout 的 `generation_kwargs` 从 YAML 透传给 HF generate 时，有一个参数的**语义错位**必须修正：`min_length`。

- **HF 4.18 的语义**：`MinLengthLogitsProcessor(min_length, eos_token_id)` 在"当前 input_ids 总长 \(<\) min_length"时把 EOS 的 logits 置 `-inf`。对 decoder-only 模型，generate 过程中 `input_ids` 是 **prompt + 已生成**的整条序列——所以 HF 的 min_length 计的是**总长**。
- **RL4LMs 配置的语义**：用户在 `generation_kwargs` 里写的 min_length 意图是"**至少生成**多少个 token"。

两者相差一个 prompt 长度。修正公式：

\[ L_{\min}^{\text{HF}} = L_{\text{prompt}} + L_{\min}^{\text{gen}} \]

#### 4.4.2 核心流程

```text
策略 generate() 收到 gen_kwargs:
    若 "min_length" 在 gen_kwargs 且模型是 causal（非 encoder-decoder）:
        generation_kwargs_ = deepcopy(gen_kwargs)
        generation_kwargs_["min_length"] = input_ids.shape[1] + gen_kwargs["min_length"]
    否则:
        generation_kwargs_ = gen_kwargs   # seq2seq 原样透传
```

seq2seq 不需要修正的原因：在 HF generate 内部，encoder-decoder 模型的自回归 `input_ids` 是 `_prepare_decoder_input_ids_for_generation` 造出的**解码器起始 token**（长度 1，见 [L1199-1205](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/hf_generation_utils.py#L1199-L1205)），min_length 天然按解码长度计——这正对应 u4-l3 讲的"prompt 走编码器、context 走解码器"的分工。

#### 4.4.3 源码精读

[rl4lms/envs/text_generation/policy/base_policy.py:216-226](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L216-L226) 基类 `generate()` 的修正逻辑：条件是 `"min_length" in gen_kwargs` **且**模型非 encoder-decoder；注意 `input_ids.shape[1]` 是 padding 后的统一 prompt 长度（观测张量定长 padding，u2-l3），所以修正是对整个 batch 一致加 `max_prompt_length`。

[rl4lms/envs/text_generation/policy/causal_policy.py:544-555](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L544-L555) 与 [rl4lms/envs/text_generation/policy/seq2seq_policy.py:587-598](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/seq2seq_policy.py#L587-L598) 两个子类的 `generate` 覆写里**逐字重复**了同一段逻辑（基类版本与覆写版本并存是历史分层的结果）。

被修正的 min_length 在 HF 侧如何生效：

[rl4lms/envs/text_generation/hf_generation_utils.py:768-770](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/hf_generation_utils.py#L768-L770) `_get_logits_processor` 在 `min_length > 0` 时构造 `MinLengthLogitsProcessor`——它与 NLPO 的掩码处理器同住一个 `LogitsProcessorList`，按顺序作用于 raw logits，结果都汇入 processed 通道。也就是说：**min_length 屏蔽 EOS 和 NLPO 掩码，最终都以 processed 通道里同样的 `-inf` 形态被观测到**，上节的 `~isneginf` 也会把它们一并计入"掩码"——对 NLPO 来说特殊 token 本来就永远合法（[logits_processor.py:138-140](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/maskable/logits_processor.py#L138-L140)），两条机制是相容的。

另一处容易被忽略的"参数适配"：本讲 4.3 已讲过的 processor 签名扩展（[L1733-1734](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/hf_generation_utils.py#L1733-L1734)、[L1980-1981](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/hf_generation_utils.py#L1980-L1981) 多传 `model_inputs`）——它让 RL4LMs 的自定义 processor 能拿到模型输入跑前向，本质上和 min_length 修正是同一类工作：**把 HF 的生成循环改造得足以承载 RL 的控制需求**。

顺带一提：文件里还有一个 `top_k_top_p_filtering` 帮助函数（[L3447-3478](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/hf_generation_utils.py#L3447-L3478)），是旧版 HF 遗留的工具函数，仓库内没有其他调用方，读代码时可以跳过。

#### 4.4.4 代码实践

**验证 min_length 的 `-inf` 屏蔽行为，并解释修正公式。**

1. **实践目标**：亲眼看到 processed 通道里 EOS 被置 `-inf`，从而理解 base_policy 为什么要加 prompt 长度。
2. **操作步骤**（**示例代码**）：

```python
eos_id = tok.eos_token_id
out = model.generate(input_ids, do_sample=True, max_new_tokens=8,
                     min_length=20,                    # 注意：直接调 model.generate，没有策略层的修正
                     pad_token_id=tok.eos_token_id,
                     return_dict_in_generate=True, output_scores=True)
for t, (raw, processed) in enumerate(out.scores):
    print(f"step {t}: raw[eos]={raw[0, eos_id].item():.2f}, "
          f"processed[eos]={processed[0, eos_id].item()}")
```

3. **需要观察的现象**：prompt 只有 4 个 token、总长最多到 12，始终小于 `min_length=20`，所以**每一步** processed 的 EOS 位置都应是 `-inf`，而 raw 的 EOS 位置是有限值。
4. **预期结果**：全部打印行里 processed 的 EOS 为 `-inf`、raw 为有限浮点数——这演示了"若不修正，HF 的 min_length 会按总长误伤"；策略层修正后（例如配置 min_length=10、prompt 长 5），模型被允许在生成满 10 个 token 后才停，语义与配置一致。采样值与具体步数**待本地验证**。

#### 4.4.5 小练习与答案

**练习 1**：`max_prompt_length: 5`、`generation_kwargs.min_length: 10` 的 causal 配置，修正后传给 HF 的 min_length 是多少？

**参考答案**：\( 5 + 10 = 15 \)。HF 语义下序列总长到 15 前禁止 EOS；总长 = 5（prompt）+ 已生成，即**至少生成 10 个新 token** 才允许结束——与配置意图一致。

**练习 2**：同样的 `min_length: 10` 配在 T5（seq2seq）上会怎样？

**参考答案**：原样透传。T5 的 generate 里自回归序列从长度 1 的 `decoder_start_token_id` 起步（u4-l3 讲过 T5 配 `context_start_token: 0`），min_length=10 意味着解码到 10 个 token 前禁止 EOS，直接就是"生成 token 数"语义，无需修正。

**练习 3**：min_length 屏蔽的 `-inf` 会被 4.3 的 `~isneginf` 当成"掩码的一部分"恢复出来，这对 NLPO 是 bug 吗？

**参考答案**：不是。效果上二者一致：min_length 想禁 EOS，掩码恢复出的"合法集合"里 EOS 就不该出现；且 NLPO 的掩码处理器显式保证特殊 token（含 EOS）永远合法，但 min_length processor 排在掩码 processor 之前 `_merge_criteria_processor_list` 合并执行，后者不会把已被前者置 `-inf` 的位置"解禁"（processor 只会追加约束，不会撤销前序约束）。所以恢复出的合法集合是两条约束的交集，语义正确。

---

## 5. 综合实践

**把本讲串起来：写一个"迷你 rollout 数据抽取器"。**

任务：基于 4.2.4 的补丁后 gpt2，写一个脚本 `mini_rollout_extract.py`，完整复刻策略层从 patched generate 输出到 `GenerationOutputs` 的加工过程，并做三项验证：

1. **动作与文本对齐**：用 `seq_length = len(scores)` 从 `sequences` 末尾切出 `gen_tokens`（模仿 [base_policy.py:237-247](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L237-L247)），`tokenizer.decode(skip_special_tokens=True)` 得到 `gen_texts`，并确认逐 token decode 拼接后与整段 decode 一致（特殊 token 除外）。
2. **双通道一致性**：逐步解包 `(raw, processed)`，在 raw 上重建每个采样动作的 `log_prob`（模仿 [base_policy.py:249-258](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L249-L258)），并断言每个采样动作在 processed 上都是有限值（采样发生在 processed 上，模仿 [alg_wrappers.py:203-208](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L203-L208) 的有限性断言精神）。
3. **掩码恢复**：传入一个自定义 `LogitsProcessorList`（比如用 `MinLengthLogitsProcessor` 或自己写一个把 100 个固定 token 置 `-inf` 的 processor），再用 `~torch.isneginf(processed)` 恢复每步合法动作集合（模仿 [causal_policy.py:583-597](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L583-L597)），验证恢复集合与你的 processor 设定的非法集合互补。

完成后你应该能回答：**如果 HF 明天把 generate 的 scores 改成只返回 processed，RL4LMs 的哪几行代码会先崩？**（答：`base_policy.py:253` 的 `raw_logits, _ = logits` 解包，以及 `causal_policy.py:584` 的双通道解包。）具体运行输出**待本地验证**。

## 6. 本讲小结

- **原生 generate 不够用**：RL 需要"每步的分布"，而 transformers 4.18 的 `sample` 只在 `scores` 里存整形后（processed）的分数，raw logits 在循环内即被丢弃；这个缺口无法靠外包一层 `generate` 补上，只能改循环本身。
- **`override_generation_routines` 是运行时心脏移植**：fork 整份 `generation_utils.py` 得到 `GenerationMixinWithRawScores`，再用 `cls.__bases__ = ...` 把模型类继承链里的 `GenerationMixin` 换掉、重算 MRO；causal 与 seq2seq 两族策略的 `_build_model_heads` 都在加载后立即执行这一步。
- **双通道各司其职**：补丁版 `sample` 每步 `clone` 一份 raw、与 processed 成对存入 `scores`；raw 支撑 log-prob 重建与 KL 语义，processed 支撑采样约束，NLPO 用 `~isneginf(processed)` 从 `-inf` 位置恢复动作掩码。
- **消费侧的隐含契约**：策略层按二元组解包 `scores`，因此 rollout 配置事实上必须 `do_sample: True`（42 份任务配置全部如此）；`step_wise_actions` 与 `action_masks` 是 generate 的核心产出，`step_wise_logprobs` 在 `generate_batch` 中被丢弃、仅作参考。
- **min_length 修正是语义对齐**：HF 的 min_length 按"总长"（含 prompt）计，RL4LMs 配置按"生成 token 数"计，causal 策略统一加 `input_ids.shape[1]`；seq2seq 因解码序列从长度 1 起步而无需修正。
- **这个设计的代价**：类级全局变异不可撤销、IDE/静态检查失明、与 transformers 4.18 模块路径强耦合——是"不侵入上游源码"这一收益的对价。

## 7. 下一步学习建议

本讲补齐了"动作从哪来"的最后一块拼图，u4 单元到此收官。下一讲进入第 5 单元 [u5-l1：Rollout 主链路](u5-l1-rollout-wrapper.md)，你将看到本讲的 `GenerationOutputs` 如何被 `generate_batch` 逐步回放：动作喂给环境拿奖励、三路前向拿 log-prob 与 value、KL 奖励在线计算、`TransitionInfo` 落入 1-D 扁平 buffer——建议先自己重读 [alg_wrappers.py:141-260](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L141-L260)，带着"generate 的产出如何变成训练数据"这个问题去读。如果对 NLPO 的掩码如何从 generate 一路流进 buffer 与 `train()` 感兴趣，可以提前翻看 [maskable/logits_processor.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/maskable/logits_processor.py)（本讲 4.3 已覆盖一半），完整数据流留到 u5-l5。
