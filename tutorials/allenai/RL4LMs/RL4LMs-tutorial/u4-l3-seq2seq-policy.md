# 编码器-解码器策略：Seq2SeqLMActorCriticPolicy

## 1. 本讲目标

在 [u4-l2](u4-l2-causal-policy.md) 中，我们精读了 GPT-2 这类**解码器-only（causal）**模型的 actor-critic 策略。本讲转向另一族策略：以 T5 为代表的**编码器-解码器（seq2seq）**模型，对应类 `Seq2SeqLMActorCriticPolicy`。

读完本讲，你应该能够：

1. **说出 causal 与 seq2seq 两族策略在输入构造上的本质差异**——causal 把 prompt 和已生成内容拼成一条序列喂进模型；seq2seq 把 prompt 送编码器、把已生成内容送解码器，两条路各走各的。
2. **理解 `context_start_token: 0` 对 T5 解码初始化的意义**——为什么编码器-解码器模型必须有一个"解码器起始 token"才能产生第一个动作，以及它在 YAML、环境、观测三处如何联动。
3. **把 YAML 里的 policy / env 配置字段逐一对应到策略类的构造参数**——看到配置文件就知道运行时会装配出什么。

本讲仍然只讲"差异"，u4-l1 建立的公共契约（抽象方法、`PolicyOutput` 等输出数据类、同源三网络）不再重复。

## 2. 前置知识

### 2.1 两类语言模型的架构直觉

- **解码器-only（GPT-2）**：只有一摞带因果掩码的自注意力层。输入是一整条 token 序列，第 \(i\) 个位置只能看见前 \(i\) 个 token。生成 = 在序列末尾不断续写。
- **编码器-解码器（T5、BART、Blenderbot）**：编码器先读完整个输入（无因果掩码，双向注意力），把每个位置压成一组向量 `encoder_outputs`；解码器再自回归地产出输出序列，且通过 **cross-attention** 在每一步"查阅"编码器输出。T5 的训练目标就是把"翻译 / 摘要 / 问答"都统一成 text-to-text。

一句话记忆：**causal 是"一条序列"，seq2seq 是"两条序列"**。这条差异会渗到本讲的每一个角落。

### 2.2 承接前几讲的结论

以下结论直接沿用，不再展开推导：

- **u4-l1**：`LMActorCriticPolicy` 规定了 8 个抽象方法；策略内部装着同源而独立的三网络——policy（actor）、value 模型 + 线性价值头（critic）、冻结的 ref 模型（供 KL）；`PolicyOutput` 有 raw / processed 双通道 log-prob，未掩码时两者相同。
- **u4-l2**：causal 策略的 rollout 期三路前向靠 `past_model_kwargs` 链式传递 KV 缓存，每步只前向新增 token；训练期 `evaluate_actions` 整段重算。
- **u2-l3**：观测里的六键张量——`prompt_*`（形状 \(1 \times L_p\)）、`context_*`（\(1 \times L_c\)）、`input_*`（拼接，\(1 \times (L_p + L_c)\)），全部左 padding、有效内容右对齐；`Observation.update` 是"左移一格、末列追加动作"的定长滑动窗口。

### 2.3 本讲的新术语

| 术语 | 含义 |
| --- | --- |
| `encoder_outputs` | 编码器对 prompt 的最后一层隐藏状态，解码器经 cross-attention 读取它 |
| `decoder_input_ids` | 送进解码器的自回归输入序列（本框架中就是观测里的 context） |
| `decoder_attention_mask` | 标记 decoder 输入中哪些位置是真实 token（非 pad） |
| `decoder_start_token_id` | HF `generate` 里解码器的第一个输入 token；T5 的取值是 **0**（与 pad 同 id） |
| cross-attention | 解码器每一层里"查询来自解码器、键值来自编码器输出"的注意力 |

## 3. 本讲源码地图

| 文件 | 在本讲中的角色 |
| --- | --- |
| [rl4lms/envs/text_generation/policy/seq2seq_policy.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/seq2seq_policy.py) | 主角：`Seq2SeqLMActorCriticPolicy` 的全部实现 |
| [rl4lms/envs/text_generation/policy/base_policy.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py) | 公共基类：seq2seq 策略没有覆写 `generate()`，直接用基类实现 |
| [rl4lms/envs/text_generation/policy/causal_policy.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py) | 对照组：每一处差异都拿它来比 |
| [rl4lms/envs/text_generation/observation.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py) | `context_start_token` 在这里真正生效 |
| [rl4lms/envs/text_generation/env.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py) | 把 YAML 的 `context_start_token` 传给 Observation 的桥 |
| [rl4lms/envs/text_generation/registry.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py) | `seq2seq_lm_actor_critic_policy` 这个字符串 id 的解析处 |
| [rl4lms/envs/text_generation/training_utils.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py) | `build_alg` / `build_env`：YAML → 运行时对象的装配现场 |
| [scripts/training/task_configs/summarization/t5_ppo.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_ppo.yml) | 全讲贯穿的实例配置：T5 + PPO 做新闻摘要 |

## 4. 核心概念与源码讲解

### 4.1 编码器-解码器输入构造：prompt 与 context 分道扬镳

#### 4.1.1 概念说明

先看 causal 策略怎么喂模型（u4-l2 已讲，此处只摆事实作对照）：

- 它读的是拼接键 `input_encoded_pt`（prompt + context，u2-l3 的 `_concat` 产物），整条序列一次前向；
- 序列的"开头"天然就是 prompt，所以**第一个动作的分布直接以 prompt 结尾为条件**，不需要任何额外的起始 token。

seq2seq 策略则完全不同。T5 的解码器**看不到 prompt 原文**，它只能通过 cross-attention 读取 `encoder_outputs`。于是"状态"被拆成了两个部件：

1. **prompt 侧**：`prompt_or_input_encoded_pt` + `prompt_or_input_attention_mask_pt` → 送进**编码器**，产出 `encoder_outputs`；
2. **context 侧**：`context_encoded_pt` + `context_attention_mask_pt` → 作为 `decoder_input_ids` 送进**解码器**，产出下一 token 的分布。

关键问题随之而来：**解码器要产生第一个 token 的分布，它的输入序列里得先有一个 token**——不能凭空从零开始。这个"垫底"的 token 就是 `context_start_token`。对 T5 而言，YAML 里写的是 `context_start_token: 0`，恰好等于 T5 的 `decoder_start_token_id`（0）。这就是本讲标题里"联动"的含义：

```
YAML env.args.context_start_token: 0
        │
        ▼
TextGenEnv.__init__ 存为 self._context_start_token          (env.py:25, 49)
        │  reset() 时
        ▼
Observation.init_from_sample(..., context_start_token, ...) (env.py:156-164)
        │  写进 context 张量的最后一列
        ▼
Seq2SeqLMActorCriticPolicy.forward_policy 把 context 当解码器输入 (seq2seq_policy.py:122-124)
```

注意观测里的 `input_encoded_pt` / `input_attention_mask_pt` 两个拼接键：**seq2seq 策略从头到尾没有读过它们**（只有 causal 读）。它们仍然会进 rollout buffer 占内存，但对本族策略是"死重"。

#### 4.1.2 核心流程

以 [rl4lms/envs/text_generation/policy/seq2seq_policy.py:94-166](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/seq2seq_policy.py#L94-L166) 的 `forward_policy` 为例，每次调用走三步：

```text
输入: obs（prompt 编码、context 编码、各自的 attention mask） + action
1. 丢弃传入的 past_model_kwargs        # "Temp workaround"，见下
2. 编码器侧:
     用 prompt_ids + prompt_mask 组装输入
     调 _prepare_encoder_decoder_kwargs_for_generation  →  跑一遍编码器 → encoder_outputs
3. 解码器侧:
     input_ids = obs["context_encoded_pt"]      # 定长滑动窗口
     decoder_attn_mask = obs["context_attention_mask_pt"]
     prepare_inputs_for_generation(input_ids, encoder_outputs=...)
     前向 → logits[:, -1, :] → Categorical 分布 → log_prob(action)、entropy
4. 维护并返回一份"看起来能用"的 past_model_kwargs（含追加了 1 列的 decoder_attention_mask）
```

**滑动窗口里 start token 的命运**。设 context 窗口长 \(L_c\)，start token 为 \(s\)，\(t\) 步之后解码器输入为：

\[ D_t = [\,\underbrace{\text{pad},\dots,\text{pad}}_{L_c-t-1\ \text{个}},\ s,\ a_1,\ a_2,\ \dots,\ a_t\,] \]

即 `Observation.update` 的"左移一格、末列追加"（[rl4lms/envs/text_generation/observation.py:86-93](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py#L86-L93)）恰好重建出 T5 标准 `generate` 的解码器输入 `[decoder_start_token_id, a_1, ..., a_t]`。由于 \(L_c\) 就是 `max_episode_length`，episode 内最多走 \(L_c\) 步，窗口在第 \(L_c\) 步才填满——**start token 在整个 episode 里永远不会被移出窗口**。

**"Temp workaround"——被放弃的增量缓存**。u4-l2 里 causal 策略最大的性能技巧是 `past_model_kwargs` 链式 KV 缓存：每步只前向新增 token。seq2seq 策略却在每个前向函数的第一行写死了：

```python
# Temp workaround for Seq2seq policy
past_model_kwargs = None
```

即**主动丢弃上一步返回的缓存**，每一步都重跑编码器 + 整段解码器前缀。rollout 循环（[rl4lms/envs/text_generation/alg_wrappers.py:168-230](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L168-L230)）确实把 `policy_past_state` 一路传进来，但每次都被这一行清空。代价是计算量随步数二次增长；换来的是正确性简单直接——**观测本身（prompt + context + mask）就是状态的全部事实**，不依赖缓存链不出错。作者注释里的 "Temp" 也说明这是一个以正确换速度的临时方案。

两族策略对照速查：

| 维度 | causal（u4-l2） | seq2seq（本讲） |
| --- | --- | --- |
| 模型加载 | `AutoModelForCausalLM` | `AutoModelForSeq2SeqLM` |
| rollout 前向读的观测键 | `input_encoded_pt`（拼接） | `prompt_*` 送编码器、`context_*` 送解码器 |
| 逐步缓存 | `past_model_kwargs` 链式增量前向 | 每步置 `None`，编码器 + 解码器整段重算 |
| 第一个动作的条件 | prompt 结尾（无需 start token） | `context_start_token`（T5 为 0） |
| 价值头读哪里 | 整个模型最后隐藏层末位 | **解码器**最后隐藏层末位 |
| 生成种子 `get_inputs_for_generation` | `input_encoded_pt` + mask | `prompt_or_input_encoded_pt` + mask |
| `generate()` 的 `min_length` | 需加 input 长度修正 | 无需修正（只数解码步） |

#### 4.1.3 源码精读

**（a）模型装配：三网络 + 线性价值头。**

[rl4lms/envs/text_generation/policy/seq2seq_policy.py:66-77](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/seq2seq_policy.py#L66-L77)：用 `AutoModelForSeq2SeqLM.from_pretrained` 分别加载 policy 模型与 value 模型，再 `deepcopy` 出冻结的 ref 模型；value head 是一层无偏置的线性映射。注意 `AutoModelForSeq2SeqLM` 是个通用入口——T5、BART、Blenderbot 都从它加载，所以合成任务配置里的 `bart_ppo.yml`、`blendorbot_ppo.yml` 用的也是同一个策略类。

```python
self._policy_model = AutoModelForSeq2SeqLM.from_pretrained(model_name)
self._policy_model.__class__ = override_generation_routines(...)  # 改造 generate，u4-l4 详讲
self._value_model = AutoModelForSeq2SeqLM.from_pretrained(model_name)
self._ref_model = deepcopy(self._policy_model).eval()
self._value_head = nn.Linear(self._value_model.config.hidden_size, 1, bias=False)
```

对比 causal 版 [rl4lms/envs/text_generation/policy/causal_policy.py:68-79](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L68-L79)：结构完全同构，只有加载类和隐藏状态来源不同。

**（b）`forward_policy`：三步输入构造。**

第一处关键代码在 [rl4lms/envs/text_generation/policy/seq2seq_policy.py:101-124](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/seq2seq_policy.py#L101-L124)：先清空缓存，然后用 **prompt 两个键**组装输入，借 HF `generate` 内部同款两个私有工具方法跑出编码器输出；紧接着把 **context 两个键**接出来当解码器输入：

```python
past_model_kwargs = None                                   # Temp workaround
past_model_kwargs = {"attention_mask": obs["prompt_or_input_attention_mask_pt"]}
inputs_tensor, model_input_name, past_model_kwargs = unwrap_model(self._policy_model)._prepare_model_inputs(
    obs["prompt_or_input_encoded_pt"].int(), None, past_model_kwargs)   # ① prompt 送编码器
past_model_kwargs = unwrap_model(self._policy_model)._prepare_encoder_decoder_kwargs_for_generation(
    inputs_tensor, past_model_kwargs, model_input_name)                  # ② 跑编码器 → encoder_outputs
input_ids = obs["context_encoded_pt"].int()                # ③ context 送解码器
decoder_attn_mask = obs["context_attention_mask_pt"]
```

随后的前向与 causal 如出一辙——都是取最后一个位置的 logits（[rl4lms/envs/text_generation/policy/seq2seq_policy.py:131-145](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/seq2seq_policy.py#L131-L145)）：

```python
model_inputs = unwrap_model(self._policy_model).prepare_inputs_for_generation(input_ids, **past_model_kwargs)
outputs = self._policy_model(**model_inputs, decoder_attention_mask=decoder_attn_mask, return_dict=True)
next_token_logits = outputs.logits[:, -1, :]      # 有效内容右对齐 ⇒ 末位 = 新 token 的预测位
dist = self._action_dist.proba_distribution(action_logits=next_token_logits)
log_prob = dist.log_prob(actions)
```

因为 context 是左 padding、有效内容右对齐，`[:, -1, :]` 恰好是"已生成前缀之后下一个 token"的分布。`decoder_attention_mask` 把 pad 位置的注意力关掉，模型实际只看得见 \([s, a_1, \dots, a_t]\)。

顺带一提函数末尾 [rl4lms/envs/text_generation/policy/seq2seq_policy.py:157-164](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/seq2seq_policy.py#L157-L164)：仍然维护着 `decoder_attention_mask` 追加一列 1 并塞进返回的 `past_model_kwargs`——但下一步入口处就被清空，属于"照常维护、从不使用"的死记账。125-127 行还有一个从缓存取 mask 的 `else` 分支，同样永远不会走到。这两处是读懂"Temp workaround"的最好注脚。

**（c）`context_start_token` 的生效点。**

配置从环境传到观测的路径：[rl4lms/envs/text_generation/env.py:25](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L25) 声明参数（docstring 明说"For Encoder-Decoder models!"），[rl4lms/envs/text_generation/env.py:49](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L49) 存为 `self._context_start_token`，`reset` 时经 [rl4lms/envs/text_generation/env.py:156-164](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L156-L164) 传入 `Observation.init_from_sample(..., self._context_start_token, sample.meta_data)`。

真正写张量的代码在 [rl4lms/envs/text_generation/observation.py:141-151](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py#L141-L151)：

```python
if context_start_token is not None:
    context_outputs = tokenizer("", padding="max_length", max_length=max_context_length, ...)
    context_outputs.input_ids = torch.ones(1, max_context_length, dtype=torch.int32) * tokenizer.pad_token_id
    context_outputs.input_ids[:, -1] = context_start_token    # 末列放起始 token
    context_outputs.attention_mask = torch.zeros(1, max_context_length, dtype=torch.int32)
    context_outputs.attention_mask[:, -1] = 1                 # 只有末列是"真实 token"
else:
    context_outputs = tokenizer("", padding="max_length", ...)  # 全 pad，mask 全 0
```

两个细节值得咀嚼：

- 对 T5，`pad_token_id` 和 `context_start_token`（0）**数值相同**，所以带 start token 的 context 张量打印出来全是 0——真正的区分在 attention mask：前者末列为 1，后者全 0。语义靠 mask 承载，不靠数值。
- `else` 分支（不配置时）得到的是"全 pad + mask 全 0"的解码器输入：解码器没有任何可看的内容。第一步的 log-prob / value / KL 全部会建立在一个模型从未见过的病态状态上——这正是必须给 T5 配 `context_start_token` 的原因。

**（d）词表大小的特判为何必要。**

[rl4lms/envs/text_generation/env.py:83-88](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L83-L88) 把 T5 的动作空间硬编码为 `Discrete(32128)`（u2-l2 讲过取整动机）。策略侧必须与之严格对齐：基类构造函数里 `self._action_dist = CategoricalDistribution(self._action_space.n)`（[rl4lms/envs/text_generation/policy/base_policy.py:137](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L137)），而 t5-base 的 logits 最后一维恰好是 32128（模型词表按 128 对齐；分词器的 `vocab_size` 只有 32100）。若动作空间取 32100，`dist.log_prob` 会直接形状不匹配。

#### 4.1.4 代码实践：亲眼看 `context_start_token` 写进 context

这个实践只需要下载 t5 的分词器（几 MB），不加载模型本体，笔记本上几分钟内可完成。

**实践目标**：验证「配置 `context_start_token: 0` 之后，初始 context 变成 `[pad, ..., pad, 0]` 且 mask 只有末列为 1；不配置则 mask 全 0」，并观察一步之后滑动窗口如何保留 start token。

**操作步骤**：新建 `context_start_probe.py`（示例代码，非项目原有代码）：

```python
# 示例代码：观察 context_start_token 对初始 context 的影响
import torch
from transformers import AutoTokenizer
from rl4lms.data_pools.text_generation_pool import Sample
from rl4lms.envs.text_generation.observation import Observation

tokenizer = AutoTokenizer.from_pretrained("t5-base")
sample = Sample("1", "Summarize: The tower is 324 metres tall.", ["the tower is 324 metres tall"])

# 与 t5_ppo.yml 的 env 参数对齐：max_prompt_length=512, max_episode_length=100
obs_with = Observation.init_from_sample(sample, tokenizer, 512, 100,
                                        "right", context_start_token=0)
obs_without = Observation.init_from_sample(sample, tokenizer, 512, 100,
                                           "right", context_start_token=None)

print("start=0    -> context 末列:", obs_with.context_encoded_pt[:, -1].item(),
      "| context mask 求和:", int(obs_with.context_attention_mask_pt.sum()))
print("start=None -> context 末列:", obs_without.context_encoded_pt[:, -1].item(),
      "| context mask 求和:", int(obs_without.context_attention_mask_pt.sum()))

# 模拟环境执行一个动作（token id 260 在 t5 词表内任取）
next_obs = obs_with.update(action=260, tokenizer=tokenizer)
print("update 后 context 末两列:", next_obs.context_encoded_pt[:, -2:].tolist())
print("update 后 mask   末两列:", next_obs.context_attention_mask_pt[:, -2:].tolist())
```

**需要观察的现象**：两次初始化的 context 末列数值（都是 0）与 mask 求和（1 vs 0）的差异；`update` 之后末两列 `[0, 260]` 与 mask `[1, 1]`。

**预期结果**：

- `start=0`：context 末列 = 0，mask 求和 = 1（整条 context 张量因 T5 的 pad 也是 0 而看起来全零）。
- `start=None`：mask 求和 = 0（空串 padding 出的全 pad 序列）。
- `update` 之后：context 末两列 = `[0, 260]`，即解码器输入变成了 `[decoder_start_token, action]`——T5 标准 `generate` 的解码器输入形态。

**待本地验证**：以上数值推导自源码，建议实际运行确认（尤其 t5 分词器对空串的编码行为在不同 transformers 版本间可能有细微差异）。

#### 4.1.5 小练习与答案

**练习 1**：为什么 causal 策略不需要 `context_start_token`，而 seq2seq 需要？

> **答案**：causal 模型读的是 prompt 与 context 的拼接序列，第一个动作的分布直接以 prompt 结尾为条件，prompt 本身就是天然的起始上下文；seq2seq 的解码器与 prompt 物理隔离，只能通过 cross-attention 读编码器输出，解码器输入序列里必须先有一个 token 才能算出第一个位置的分布，这个垫底 token 就是 `context_start_token`（T5 的 `decoder_start_token_id` = 0）。

**练习 2**：T5 的 `context_start_token` 与 `pad_token_id` 都是 0，下游代码靠什么区分"这是起始 token"还是"全是 padding"？

> **答案**：靠 `context_attention_mask_pt`。配置了 start token 时 mask 末列为 1，未配置时全 0。注意力掩码承担了全部语义区分，张量数值本身无法分辨。

**练习 3**：`forward_policy` 每步都重跑编码器，这会让训练"错"吗？会让它"慢"吗？分别说明。

> **答案**：不会错——观测（prompt、context、两个 mask）完整刻画了状态，每次从头算是确定性正确的方式，也正是 `past_model_kwargs = None` 这行 workaround 的动机；但会慢——第 \(t\) 步要对长度 \(t\) 的解码器前缀做完整前向，同时多跑一次编码器，单步代价随步数线性增长、整条 rollout 的解码器计算量呈平方级（相比 causal 的 KV 缓存增量前向）。

### 4.2 解码器价值头与三路前向

#### 4.2.1 概念说明

三网络的装配逻辑与 causal 完全一致（u4-l1 的"同源三网络"），本模块聚焦两点差异：

1. **价值头的读出位置**。critic 要估计状态价值 \(V(s)\)，其中 \(s = (\text{prompt}, \text{已生成前缀})\)。对 seq2seq，解码器最后位置的隐藏状态是一个理想的读出点：它经 cross-attention 汇聚了 prompt 的全部信息，又经自注意力汇聚了已生成前缀——一个张量装下了完整状态。所以 value head 挂在**解码器**的最后隐藏状态上。
2. **三路前向的 seq2seq 版**。rollout 期每步要跑三路（policy / value / ref），u4-l2 里 causal 靠缓存把它们都加速；seq2seq 的三路全部采用 4.1 的"每步重算"模式，结构彼此雷同——读懂一路就等于读懂三路。

#### 4.2.2 核心流程

`forward_value` 与 `forward_policy` 共享同一套三步输入构造，差别只在最后一步：多开 `output_hidden_states=True`，取解码器末位隐藏状态过线性头。KL 奖励沿用 u4-l2 的公式（在线计算，见 [rl4lms/envs/text_generation/alg_wrappers.py:237-239](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L237-L239)）：

\[ r_{\text{KL}} = -\alpha \,\big(\log \pi_\theta(a\mid s) - \log \pi_{\text{ref}}(a\mid s)\big) \]

其中 \(\alpha\) 是 KL 控制器的自适应系数（u5-l2 详讲）。对 seq2seq，两边的 log-prob 都是每步重算出来的。

#### 4.2.3 源码精读

**（a）价值头读解码器隐藏状态。**

[rl4lms/envs/text_generation/policy/seq2seq_policy.py:209-218](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/seq2seq_policy.py#L209-L218)：

```python
outputs = self._value_model(**model_inputs,
                            output_hidden_states=True,
                            decoder_attention_mask=decoder_attn_mask,
                            return_dict=True)
last_tokens_hidden = outputs.decoder_hidden_states[-1][:, -1, :].to(self.device)  # 解码器末位
values = self._value_head.forward(last_tokens_hidden)
```

对照 causal 版 [rl4lms/envs/text_generation/policy/causal_policy.py:186-191](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L186-L191)：读的是 `output.hidden_states[-1][:, -1, :]`——整个（唯一）transformer 栈的末位；seq2seq 版读的是 `decoder_hidden_states`。价值头本身完全相同：`nn.Linear(hidden_size, 1, bias=False)`（t5-base 的 hidden_size 为 768）。

一个诚实的观察：value 模型是完整的 `AutoModelForSeq2SeqLM`，前向时它的 lm_head 也会算出一份**从来没人用**的 logits——causal 的 value 模型同样如此。这是实现上的小浪费，不影响正确性。

**（b）ref 前向：与 policy 前向逐行同构。**

[rl4lms/envs/text_generation/policy/seq2seq_policy.py:259-325](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/seq2seq_policy.py#L259-L325) 的 `get_log_probs_ref_model` 在 `_ref_model` 上重复同样的三步。两处细节：

- 第 263 行的形参名是一处源码笔误：`model_kwarpast_model_kwargsgs: Dict[str, Any] = None`——看起来是 `model_kwargs` 与 `past_model_kwargs` 的拼接残留。函数体从不使用该参数，而是新建局部变量 `past_model_kwargs = None`（265-266 行）。读源码时不必被它迷惑，但它佐证了这套 seq2seq 前向是"未打磨的临时方案"。
- 与 `forward_policy` 一样只产出 `log_prob`，不产出 entropy（entropy 只在 policy 前向里算）。

**（c）`evaluate_actions`：训练期的整段重算。**

[rl4lms/envs/text_generation/policy/seq2seq_policy.py:238-250](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/seq2seq_policy.py#L238-L250) 与 causal 版（[rl4lms/envs/text_generation/policy/causal_policy.py:208-220](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L208-L220)）逐行同构：组合调用 `forward_policy` + `forward_value`，拼出 `EvaluateActionsOutput(values, log_prob, entropy)` 供 PPO 的损失计算。训练期本来就没有缓存可用——对 seq2seq 而言 rollout 期也放弃了缓存，于是"rollout 快、训练慢"的落差在它身上并不存在，处处一样慢。

**（d）两个小覆写：`to` 与 `get_policy_first_device`。**

- [rl4lms/envs/text_generation/policy/seq2seq_policy.py:252-257](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/seq2seq_policy.py#L252-L257)：模型并行时三份模型已被 `parallelize()` 分层摆到多卡上，搬设备时只需挪价值头。
- [rl4lms/envs/text_generation/policy/seq2seq_policy.py:327-332](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/seq2seq_policy.py#L327-L332)：返回编码器的 `first_device`——模型并行时 T5 的编码器在第一张卡上，喂给策略的 prompt 张量必须先送到那里。对照 causal 版取的是 `transformer.first_device`（[rl4lms/envs/text_generation/policy/causal_policy.py:257-263](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L257-L263)）。

**（e）`generate()` 与 `get_inputs_for_generation`。**

seq2seq 非掩码策略**没有覆写** `generate()`，直接用基类实现（[rl4lms/envs/text_generation/policy/base_policy.py:178-263](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L178-L263)）。两个要点：

- 生成种子由 [rl4lms/envs/text_generation/policy/seq2seq_policy.py:334-339](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/seq2seq_policy.py#L334-L339) 提供——只返回 **prompt** 的编码和 mask（编码器输入）；causal 版（[rl4lms/envs/text_generation/policy/causal_policy.py:265-269](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L265-L269)）返回的是拼接好的 `input_encoded_pt`。
- 基类 `generate` 里有一段"族特判"（[rl4lms/envs/text_generation/policy/base_policy.py:216-226](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L216-L226)）：配置了 `min_length` 且**不是** encoder-decoder 时，要把 `min_length` 加上输入长度再传给 HF（因为 causal 的 `generate` 把 prompt 也算进输出长度）；seq2seq 的 `generate` 只数解码步，无需修正，直接原样传。4.1 对照表的最后一行就来自这里。

另外注意：rollout 头部的批量生成走的是 HF `generate`（它内部自带 `decoder_start_token_id` 起始、自带 KV 缓存），**不经过** `forward_policy`；随后 `generate_batch` 才用环境逐步重放去补算 log-prob / value / ref log-prob（[rl4lms/envs/text_generation/alg_wrappers.py:153-163](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L153-L163)）。`context_start_token` 的使命就是让**重放路径**的第一步状态与 HF `generate` 实际采样的状态一致——两条路径在同一状态上必须给出同一分布。

#### 4.2.4 代码实践：给两个价值头读出行写注释，并验证形状

**实践目标**：确认"价值头读出位置"这一族间差异，并验证三路前向的输出形状。

**操作步骤**：

1. 阅读型（必做）：打开 [rl4lms/envs/text_generation/policy/seq2seq_policy.py:216-218](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/seq2seq_policy.py#L216-L218) 与 [rl4lms/envs/text_generation/policy/causal_policy.py:189-191](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L189-L191)，各写一行注释：说明这条隐藏状态"经历了哪些注意力"才到达末位（seq2seq：自注意力看前缀 + cross-attention 看 prompt；causal：因果自注意力看 prompt+前缀）。
2. 运行型（可选，接第 5 节综合实践的脚本）：在策略实例化之后追加：

```python
# 示例代码：在综合实践脚本的基础上追加
value_out = policy.forward_value(as_batch(obs_with))            # 需先执行综合实践的定义
ref_out = policy.get_log_probs_ref_model(as_batch(obs_with), first_action)
print("value 形状:", value_out.values.shape)      # 预期 (1, 1)
print("ref log_prob 形状:", ref_out.log_probs.shape)  # 预期 (1,)
```

**需要观察的现象**：`forward_policy` 的 `log_probs`、`forward_value` 的 `values`、`get_log_probs_ref_model` 的 `log_probs` 三个张量的形状。

**预期结果**：批大小为 1 时，log-prob 与 ref log-prob 形状均为 `(1,)`，value 形状为 `(1, 1)`（线性头输出 1 维）。**待本地验证**。

#### 4.2.5 小练习与答案

**练习 1**：value head 为什么挂在解码器而不是编码器的输出上？

> **答案**：\(V(s)\) 必须读出**完整状态** \(s=(\text{prompt}, \text{前缀})\)。编码器输出只含 prompt，看不到已生成内容；解码器末位隐藏状态既经自注意力看过前缀、又经 cross-attention 看过 prompt，是唯一同时携带两部分信息的单点读出位置。

**练习 2**：`evaluate_actions`（训练期）为什么不担心缓存问题？

> **答案**：它对 buffer 里抽出的每个 mini-batch 做完整前向，本来就不接受缓存参数（seq2seq 版调用 `forward_policy` / `forward_value` 时不传 `past_model_kwargs`）。seq2seq 的 rollout 期同样每步重算，所以这个族里"训练期必须整段重算"是自然延伸，不存在额外落差。

**练习 3**：三路前向（policy / value / ref）中哪一路不产出 entropy？这对 PPO 的损失意味着什么？

> **答案**：`get_log_probs_ref_model` 只产出 log-prob（ref 模型只用来算 KL 惩罚）。entropy 只来自 policy 前向；PPO 的熵正则项（`ent_coef`）因此只依赖策略分布本身。

### 4.3 与 config 的字段对应：从 YAML 到策略参数

#### 4.3.1 概念说明

RL4LMs 是"配置驱动 + 注册表组装"的框架（u1-l2、u1-l3 的结论）。本模块把 [scripts/training/task_configs/summarization/t5_ppo.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_ppo.yml) 里与 seq2seq 策略相关的每一个字段落到代码位置，做到"看 YAML 知运行时"。

先看策略 id 如何变成类。[rl4lms/envs/text_generation/registry.py:185-200](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L185-L200)：

```python
class PolicyRegistry:
    _registry = {
        "causal_lm_actor_critic_policy": CausalLMActorCriticPolicy,
        "seq2seq_lm_actor_critic_policy": Seq2SeqLMActorCriticPolicy,
        "maskable_causal_lm_actor_critic_policy": MaskedCausalLMActorCriticPolicy,
        "maskable_seq2seq_lm_actor_critic_policy": MaskedSeq2SeqLMActorCriticPolicy,
    }
```

`get` 按字符串查表返回类，`add` 供自定义策略注册（u6-l2 详讲注册体系）。装配发生在 [rl4lms/envs/text_generation/training_utils.py:105-115](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L105-L115)：`build_alg` 取出策略类与 `args` 字典，再把 warm-start 状态注入 `state_dict`，最后整个交给 SB3 算法作为 `policy_kwargs`——策略并不在这里直接实例化，而是由 PPO 等算法在其构造函数内部以 `policy_cls(**policy_kwargs)` 创建（完整链路 u6-l1 精读）。

#### 4.3.2 核心流程

```
YAML alg.policy.id ──► PolicyRegistry.get ──► 策略类
YAML alg.policy.args ─┐
warm start 状态 state_dict ─┴─► policy_args ──► PPO(policy=策略类, policy_kwargs=policy_args)
                                                      │ 构造时
                                                      ▼
                                         Seq2SeqLMActorCriticPolicy(obs_space, action_space,
                                             lr_schedule, **policy_args)
```

策略的观测空间和动作空间不来自 YAML，而来自环境：观测六键的形状由 `max_prompt_length` / `max_episode_length` 决定（[rl4lms/envs/text_generation/env.py:55-81](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L55-L81)），动作空间是 32128 的 `Discrete`（含 t5 特判）。因此 env 块与 policy 块之间存在**隐式一致性约束**（框架不校验，配错会在运行时炸）。

#### 4.3.3 源码精读

**policy 块逐字段映射**（[scripts/training/task_configs/summarization/t5_ppo.yml:39-49](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_ppo.yml#L39-L49) → [rl4lms/envs/text_generation/policy/seq2seq_policy.py:36-50](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/seq2seq_policy.py#L36-L50) 构造参数）：

| YAML 字段 | 策略参数 | 作用 |
| --- | --- | --- |
| `id: seq2seq_lm_actor_critic_policy` | （查注册表选类） | [registry.py:188](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L188) |
| `args.model_name: t5-base` | `model_name` | 三份 `AutoModelForSeq2SeqLM` 的加载来源（[seq2seq_policy.py:67-73](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/seq2seq_policy.py#L67-L73)） |
| `args.apply_model_parallel: True` | `apply_model_parallel` | 有多卡时按层切模型；单卡会自动落到普通路径（[seq2seq_policy.py:80-92](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/seq2seq_policy.py#L80-L92)，u7-l4 详讲） |
| `args.prompt_truncation_side: "right"` | `prompt_truncation_side` | **评估生成**（`generate` 的 texts 路径）时对超长 prompt 的截断方向（[base_policy.py:201-214](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L201-L214)） |
| `args.generation_kwargs.*` | `generation_kwargs` | rollout 与评估的默认生成参数（`do_sample`、`top_k`、`min_length`、`max_new_tokens`） |
| （YAML 中不写） | `state_dict` | 由 `build_alg` 注入 warm-start 检查点（[training_utils.py:109-110](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L109-L110)，u6-l3 详讲） |

**env 块与 tokenizer 块如何塑造策略输入**（[scripts/training/task_configs/summarization/t5_ppo.yml:1-25](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_ppo.yml#L1-L25)）：

| YAML 字段 | 生效位置 | 对策略的意义 |
| --- | --- | --- |
| `env.args.max_prompt_length: 512` | [env.py:45-47](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L45-L47) | 编码器输入（观测 `prompt_*` 键）的定长 |
| `env.args.max_episode_length: 100` | [env.py:44](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L44) | 解码器滑动窗口（观测 `context_*` 键）的定长 |
| `env.args.context_start_token: 0` | [env.py:49](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L49) → [observation.py:141-151](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py#L141-L151) | T5 解码器的起始 token（本讲 4.1） |
| `env.args.prompt_truncation_side: "right"` | [observation.py:129-138](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py#L129-L138) | 环境编码 prompt 时的截断方向；与 policy 块同值，两条路径口径一致 |
| `env.args.terminate_on_eos: True` | [env.py:114-116](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L114-L116) | 生成 EOS 即结束 episode（t5 自带 pad=EOS 之外的真实 EOS，与 gpt2 的借用策略不同） |
| `tokenizer.model_name: t5-base` | [training_utils.py:34-43](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L34-L43) | 必须与 policy 的 `model_name` 相同（隐式约束）；T5 自带 pad（id 0），`pad_token_as_eos_token: False` 使其不必借 EOS |
| `datapool.args.prompt_prefix: "Summarize: "` | [t5_ppo.yml:12-15](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_ppo.yml#L12-L15) | 每个 episode 的 prompt 字面形态——策略实际看到的输入就是 `"Summarize: <文章>"` |

还有三处值得点名的对照关系：

- **两套 `generation_kwargs` 互不相同**：rollout 用 [t5_ppo.yml:45-49](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_ppo.yml#L45-L49)（`top_k: 50`），评估用 [t5_ppo.yml:78-83](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_ppo.yml#L78-L83)（`top_k: 0`、`temperature: 0.7`）。训练时探索、评估时放开采样——u3-l3 的评估管线在批量生成时会把后者传给 `policy.generate`。
- **长度对齐纪律**（u1-l3）：`generation_kwargs.max_new_tokens: 100` 必须与 `env.args.max_episode_length: 100` 对齐，否则稀疏奖励收不到分、或生成的动作多于环境步数上限。
- **`alg.kl_div`**（[t5_ppo.yml:36-38](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_ppo.yml#L36-L38)）驱动本讲 4.2 的第三路 ref 前向：`coeff: 0.001` 是 \(\alpha\) 的初值，`target_kl: 0.2` 是自适应控制器的目标（u5-l2）。

最后给一个横向事实：seq2seq 策略不止 summarization 一个任务在用。在 `scripts/training/task_configs/` 下用 `grep -rn "seq2seq_lm_actor_critic_policy"` 可以找到 common_gen、iwslt2017、narrative_qa、summarization、totto 的 `t5_ppo*.yml`，以及合成任务的 `bart_ppo.yml`、`blendorbot_ppo.yml`（`t5_ppo.yml:40` 等，均已验证存在）。

#### 4.3.4 代码实践：YAML → 类参数映射表 + 任务清单盘点

**实践目标**：不看讲义表格，独立复现"每个 YAML 字段落到哪行代码"的映射。

**操作步骤**：

1. 打开 [scripts/training/task_configs/summarization/t5_ppo.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_ppo.yml)，对 `alg.policy`、`env.args`、`tokenizer` 三个块逐字段填写一张三列映射表：YAML 字段 → 策略/环境参数 → 源码位置（文件与行号）。
2. 运行检索，盘点哪些任务配置选择了本讲的策略类：

```bash
grep -rn "seq2seq_lm_actor_critic_policy" scripts/training/task_configs/ | sort
grep -rn "maskable_seq2seq_lm_actor_critic_policy" scripts/training/task_configs/ | sort
```

3. 任选一个检索结果（如 [scripts/training/task_configs/common_gen/t5_ppo.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/common_gen/t5_ppo.yml)），对比它与 summarization 配置在 `env.args` 上的差异（提示：common_gen 不需要 `context_start_token` 吗？去看它的 `max_prompt_length`、`context_start_token` 与 datapool 的 `prompt_prefix`）。

**需要观察的现象**：两个 grep 的命中清单；不同任务的 env 块差异。

**预期结果**：第一个 grep 命中约 12 个文件（summarization、common_gen、iwslt2017、narrative_qa、totto 的 `t5_ppo*.yml` 加上合成任务的 `bart_ppo.yml`、`blendorbot_ppo.yml`、`t5_ppo.yml`），第二个 grep 命中各任务的 `t5_nlpo*.yml`（掩码版策略，u5-l5 详讲）。common_gen 的 `t5_ppo.yml` 同样配置了 `context_start_token`（所有走本策略类的 T5 配置都需要）。**待本地验证**：以你机器上的实际 grep 输出为准。

#### 4.3.5 小练习与答案

**练习 1**：`alg.policy.args` 里并没有 `state_dict` 字段，断点续训时策略参数从哪来？

> **答案**：`build_alg` 在装配时把 warm-start 读出的策略状态显式注入 `policy_args["state_dict"]`（[training_utils.py:109-110](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L109-L110)），策略构造函数最后调用 `self.load_from_dict(state_dict)`（[seq2seq_policy.py:64](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/seq2seq_policy.py#L64)）覆盖权重，因此 YAML 里看不到它。机制细节在 u6-l3。

**练习 2**：`prompt_truncation_side` 同时出现在 env 块和 policy 块，两者各控制什么？为什么 t5_ppo.yml 里都写成 `"right"`？

> **答案**：env 块的值在 `Observation.init_from_sample` 里临时覆盖分词器的截断方向，决定**训练 episode 的 prompt 编码**；policy 块的值在 `generate` 的 texts 路径里生效，决定**评估生成的 prompt 编码**。两处同值保证训练与评估对同一篇文章截出同一段 prompt，指标口径一致。对摘要任务保留文章开头（right 截断）符合"导语偏置"。

**练习 3**：如果要把 t5_ppo.yml 改成用 `facebook/bart-base` 训练，至少要检查哪些字段？

> **答案**：`tokenizer.model_name` 与 `alg.policy.args.model_name` 都要改（两处必须一致，隐式约束）；`env.args.context_start_token` 要核对 BART 的 `decoder_start_token_id`（BART 为 2，`</s>`，不是 0——需查该模型 config 确认）；`max_prompt_length` / `max_new_tokens` 按新模型与任务的长度预算重估；动作空间特判不受影响（env 的特判匹配 `'t5' in name` 之外的模型走 `tokenizer.vocab_size`，需确认 BART 的分词器 `vocab_size` 与模型 logits 维度一致，BART 两者同为 50265，无特判问题）。合成任务目录下的 `bart_ppo.yml` 就是现成参照。

## 5. 综合实践：实例化 t5 策略并做 `context_start_token` 对照实验

这是本讲规格要求的完整实践：**实例化 `Seq2SeqLMActorCriticPolicy`（t5-base），对 "Summarize: …" 风格 prompt 调用 `generate()`；对比 `Observation.init_from_sample` 设置 / 不设置 `context_start_token` 时 context 张量与生成行为的差异，并写出解释。**

**实践目标**：

1. 走通"手动装配策略"的路径（不经过 Trainer），验证你已理解观测空间、动作空间与策略构造参数的对应关系。
2. 验证两个关键论断：(a) rollout 重放前向（`forward_policy`）在**带** start token 的状态上给出的首步 log-prob，应与 HF `generate` 批量生成时记录的首步 log-prob 几乎一致；(b) **不带** start token 的状态是病态的——log-prob 无意义甚至非有限。

**操作步骤**：

保存为 `seq2seq_policy_probe.py`（示例代码，非项目原有代码；需能联网下载 t5-base，约 900MB，CPU 可跑但较慢）：

```python
# 示例代码：Seq2SeqLMActorCriticPolicy 实例化 + generate + context_start_token 对照
import torch
from gym import spaces
from transformers import AutoTokenizer
from rl4lms.envs.text_generation.policy.seq2seq_policy import Seq2SeqLMActorCriticPolicy
from rl4lms.envs.text_generation.observation import Observation
from rl4lms.data_pools.text_generation_pool import Sample

MAX_PROMPT_LEN, MAX_CONTEXT_LEN = 512, 100   # 对齐 t5_ppo.yml 的 env 块

tokenizer = AutoTokenizer.from_pretrained("t5-base")

# 观测空间/动作空间：镜像 TextGenEnv 的定义（六键 + t5 词表特判 32128）
obs_space = spaces.Dict({
    "prompt_or_input_encoded_pt": spaces.Box(low=0, high=tokenizer.vocab_size, shape=(MAX_PROMPT_LEN,)),
    "prompt_or_input_attention_mask_pt": spaces.Box(low=0, high=1, shape=(MAX_PROMPT_LEN,)),
    "context_encoded_pt": spaces.Box(low=0, high=tokenizer.vocab_size, shape=(MAX_CONTEXT_LEN,)),
    "context_attention_mask_pt": spaces.Box(low=0, high=1, shape=(MAX_CONTEXT_LEN,)),
    "input_encoded_pt": spaces.Box(low=0, high=tokenizer.vocab_size, shape=(MAX_PROMPT_LEN + MAX_CONTEXT_LEN,)),
    "input_attention_mask_pt": spaces.Box(low=0, high=1, shape=(MAX_PROMPT_LEN + MAX_CONTEXT_LEN,)),
})
action_space = spaces.Discrete(32128)        # env.py:86-88 的 t5 特判

policy = Seq2SeqLMActorCriticPolicy(
    observation_space=obs_space,
    action_space=action_space,
    lr_schedule=lambda progress: 2e-6,       # 满足 SB3 策略接口的常数调度
    model_name="t5-base",
    apply_model_parallel=False,              # 纯 CPU 环境建议关闭，避开模型并行分支
    prompt_truncation_side="right",         # 对齐 t5_ppo.yml
    generation_kwargs={"do_sample": True, "top_k": 50, "min_length": 50, "max_new_tokens": 100},
)

# ---- 第 1 步：对 "Summarize: ..." 风格 prompt 调用 generate() ----
article = ("The tower is 324 metres tall. About 12 million people visit it every year. "
           "It was the tallest structure in the world for 41 years. " * 8)
texts = ["Summarize: " + article]
gen = policy.generate(tokenizer, texts=texts, max_prompt_length=MAX_PROMPT_LEN)
print("生成文本:", gen.gen_texts)
print("生成步数:", len(gen.step_wise_logprobs))
print("首步动作 id:", gen.step_wise_actions[0].tolist())

# ---- 第 2 步：context_start_token 对照实验 ----
sample = Sample("1", texts[0], ["the eiffel tower is 324 metres tall"])
obs_with = Observation.init_from_sample(sample, tokenizer, MAX_PROMPT_LEN,
                                        MAX_CONTEXT_LEN, "right", context_start_token=0)
obs_without = Observation.init_from_sample(sample, tokenizer, MAX_PROMPT_LEN,
                                           MAX_CONTEXT_LEN, "right", context_start_token=None)

def as_batch(obs):
    return {k: torch.tensor(v).reshape(1, -1) for k, v in obs.to_dict().items()}

first_action = gen.step_wise_actions[0].to(torch.int64)
with torch.no_grad():
    out_with = policy.forward_policy(as_batch(obs_with), first_action)
    out_without = policy.forward_policy(as_batch(obs_without), first_action)

print("带 start token  -> 首步 log_prob:", out_with.log_probs.item())
print("不带 start token -> 首步 log_prob:", out_without.log_probs.item())
print("HF generate 记录的首步 log_prob:", gen.step_wise_logprobs[0].item())
```

**需要观察的现象**：

1. `gen.gen_texts` 是否是一段通顺的英文摘要（t5-base 预训练即含摘要能力，未做 RL 也应能摘要；`do_sample=True` 有随机性）。
2. 三个 log-prob 数值的对比：`out_with.log_probs` vs `gen.step_wise_logprobs[0]`（两者都用 raw logits 计算，理论上应几乎一致）；`out_without.log_probs` 与它们的偏差。
3. 若 `out_without.log_probs` 出现 `nan` / `-inf`，请记录。

**预期结果**：

- 带 start token 时：解码器输入 = `[0]`（即 T5 的 `decoder_start_token_id`），首步状态与 HF `generate` 内部状态一致，`out_with.log_probs` 与 `gen.step_wise_logprobs[0]` 数值应基本重合（浮点误差量级；若差异明显，先检查两处的 top-k 处理——两者都基于 raw logits，理论一致）。
- 不带 start token 时：解码器输入全 pad 且 `decoder_attention_mask` 全 0——一个"什么都不看"的病态状态，log-prob 或为 `nan`，或是明显无意义的数值。若真是 NaN，真实训练里 rollout 的有限性断言（[rl4lms/envs/text_generation/alg_wrappers.py:202-210](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L202-L210)）会当场崩溃；即便侥幸有限，首步的 value、KL、旧 log-prob 也全部失真。
- **待本地验证**：以上第 2、3 点是源码推理的预期，我没有在你的机器上运行过；请以实际输出为准，如实记录。

**最后写出你的解释**（本实践要求的交付物）：用 100～200 字解释为什么 `context_start_token: 0` 是 T5 配置的必需品——围绕"解码器必须有一个起始输入 token"、"重放前向必须重建与 HF generate 相同的条件分布"、"mask 承载 pad 与 start token 的语义区分"三点展开。

**常见问题排查**：

- 显卡相关报错：确认 `apply_model_parallel=False`（CPU）；有多卡时可改回 `True` 体验 `parallelize()`。
- `Categorical` / logits 形状不匹配：确认 `action_space` 用了 32128 而不是分词器的 32100。
- 下载受限：先单独跑 4.1.4 的纯分词器实践。

## 6. 本讲小结

- **输入构造的本质差异**：causal 把 prompt+context 拼成一条序列（读 `input_encoded_pt`）；seq2seq 把 prompt 送编码器、context 送解码器（只读 `prompt_*` 与 `context_*` 四个键，拼接键对它是死重）。
- **`context_start_token` 的联动链**：YAML `env.args.context_start_token: 0` → `TextGenEnv` → `Observation.init_from_sample` 写进 context 末列、mask 末位置 1 → seq2seq 策略把它当解码器第一个输入。滑动窗口让 start token 在整个 episode 内始终保留，从而逐步重建出 T5 标准的 `[decoder_start_token_id, a_1, ..., a_t]` 解码器输入。
- **放弃缓存的 Temp workaround**：seq2seq 三个前向函数（policy / value / ref）每步都把传入的 `past_model_kwargs` 置 `None`，重跑编码器 + 整段解码器——以平方级计算换确定性正确；ref 前向形参名还留着一处拼接笔误，佐证其"临时"属性。
- **价值头挂解码器**：critic 的读出点是 `decoder_hidden_states[-1][:, -1, :]`（对照 causal 的整模型末位）——这一位置的隐藏状态经自注意力看前缀、经 cross-attention 看 prompt，恰好编码完整状态。
- **配置映射**：`alg.policy.id` 经 `PolicyRegistry` 解析成类，`args` 逐字段对应构造参数；`state_dict` 由 `build_alg` 隐式注入。env 块（`max_prompt_length` / `max_episode_length` / `context_start_token`）决定观测形状与解码初始化，与 policy 块之间存在框架不校验的隐式一致性约束（`model_name` 两处一致、`max_new_tokens` 对齐 `max_episode_length`、动作空间 32128 特判）。
- **两套生成路径**：批量采样走 HF `generate`（自带起始 token 与缓存），随后 rollout 逐步重放前向补算三路量——`context_start_token` 的存在意义就是让重放路径的状态与真实生成路径严格一致。

## 7. 下一步学习建议

- **[u4-l4 改造 HF generate](u4-l4-hf-generation-override.md)**：本讲多处出现 `scores` 的 `(raw_logits, processed_logits)` 二元组（如基类 generate 的解包、掩码版策略的 action mask 重算），其来源正是下一讲的 `override_generation_routines`——理解它你就掌握了 rollout 批量生成与重放一致的另一半保证。
- **[u5-l1 Rollout 主链路](u5-l1-rollout-wrapper.md)**：本讲的三个前向函数在 `generate_batch` 的逐步循环里被如何调用、`TransitionInfo` 如何进 1-D 扁平 buffer、GAE 何时触发，下一讲把整条链串起来。
- **[u5-l2 KL 控制器](u5-l2-kl-controller.md)**：本讲 ref 前向产出的 `log π - log π_ref` 在那里变成自适应系数下的 KL 奖励。
- **延伸阅读**：transformers 4.18 的 `generation_utils.py` 中 `_prepare_encoder_decoder_kwargs_for_generation`、`prepare_inputs_for_generation`——本讲策略直接复用了这两个 generate 内部工具，读它们能加深对"三步输入构造"的理解；T5 论文（Raffel et al., 2020）的 relative position bias 一节可解释为什么 `decoder_attention_mask` 屏蔽 pad 后位置偏移仍然正确。
