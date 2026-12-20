# 状态的数据结构：Observation 的增量更新

## 1. 本讲目标

上一讲（u2-l2）我们站在环境 `TextGenEnv` 的视角看了一遍 `reset`/`step`，当时把 `Observation` 当成一个黑盒：reset 时"编码 prompt"，step 时"把动作追加进 context"。本讲打开这个黑盒。读完本讲，你应该能够：

1. 说出 RL4LMs 中 RL 状态（prompt + 已生成前缀）被编码成哪几组张量，以及每组张量的形状和 padding 布局；
2. 独立画出 prompt / context / input 三个张量在 episode 各阶段的形状与填充示意图；
3. 逐行解释 `init_from_sample`、`update`、`_concat` 三个方法的行为，包括"左移一位再末位追加"的滑动窗口语义和"先去 padding、再右对齐"的拼接策略；
4. 解释 `context_start_token` 这个参数为什么只对编码器-解码器模型（如 T5）有意义，而对 GPT-2 这类 decoder-only 模型用不上。

## 2. 前置知识

本讲默认你已读过 u2-l2（`TextGenEnv` 的整体流程）。在此基础上，补充三个张量层面的基础概念：

**张量形状记法。** 本讲所有张量形状都写成 `(1, L)`：第一维是 batch 维（恒为 1，因为单个环境一次只处理一个样本），第二维是序列长度。比如 `(1, 20)` 表示 1 条长度为 20 的序列。

**Attention mask（注意力掩码）。** 由于每个样本的文本长度不同，但 rollout buffer 要求定长，所以短序列要用 `pad_token` 补齐到固定长度。attention mask 是与 token 序列等长的 0/1 向量：1 表示这个位置是真实 token，0 表示是补齐用的 pad。模型前向时会借助它"看不见" pad 位置。

**Padding 与 truncation 的"方向"。** tokenizer 有两个关键配置：

- `padding_side`：pad 补在哪一侧。RL4LMs 全程使用**左 padding**——pad 在左、有效内容靠右（`TextGenEnv.__init__` 末尾强制设置，见 [rl4lms/envs/text_generation/env.py:94-97](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L94-L97)，这段代码同时处理了 GPT-2 缺 pad token 时借用 EOS 的情况）。
- `truncation_side`：超长文本从哪边截断。prompt 截断方向由 `prompt_truncation_side` 控制（env 默认 `"left"`，即保住文本末尾）。

**两类语言模型的输入差异（直觉版）。**

- decoder-only 模型（GPT-2）：prompt 和生成内容在**同一根**序列里，模型读 `[prompt..., 生成...]` 预测下一个 token。
- encoder-decoder 模型（T5）：prompt 送**编码器**，解码器只看"自己已生成的 token"从零开始自回归——HuggingFace 的 `generate` 内部会先给解码器塞一个 `decoder_start_token_id` 作为第 0 个输入。

这个差异正是本讲 `context_start_token` 参数存在的全部原因，第 4.2 节详细展开。策略侧的深入剖析留给第 4 单元。

## 3. 本讲源码地图

| 文件 | 在本讲中的角色 |
| --- | --- |
| [rl4lms/envs/text_generation/observation.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py) | **本讲主角**。`Observation` 数据类及 `to_dict` / `_concat` / `update` / `init_from_sample` 四个方法，外加文件末尾一个可运行的 `__main__` 演示 |
| [rl4lms/envs/text_generation/env.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py) | 调用方。`reset` 里调用 `init_from_sample`、`step` 里调用 `update`；观测空间的形状声明也与 Observation 字段一一对应 |
| [rl4lms/data_pools/text_generation_pool.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/text_generation_pool.py) | `Sample` 数据类（u2-l1 已精读），`init_from_sample` 的输入 |
| [rl4lms/envs/text_generation/policy/seq2seq_policy.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/seq2seq_policy.py) | 下游消费者（仅引用少量行作证）：把 prompt 和 context **分开**喂编码器/解码器 |
| [rl4lms/envs/text_generation/policy/causal_policy.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py) | 下游消费者（仅引用少量行作证）：只用拼接后的 input 整段喂模型 |
| [scripts/training/task_configs/summarization/t5_ppo.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_ppo.yml) / [scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml) | 配置证据：t5 配置里有 `context_start_token: 0`，gpt2 配置里没有这个键 |

建议把 `observation.py`（全文 193 行）在编辑器中打开对照阅读，本讲会把它逐段拆完。

## 4. 核心概念与源码讲解

### 4.1 Observation 字段总览：一个 episode 状态的完整快照

#### 4.1.1 概念说明

在 u1-l1 我们说过：RL4LMs 把文本生成建模为 MDP，**状态 = (prompt, 已生成前缀)**。但"状态"要在三个不同场合被消费，各有各的需求：

1. **SB3 算法层**只认固定形状的数值观测（要写进 rollout buffer 预分配的内存）；
2. **奖励函数**需要文本形态的信息（生成到目前的文本、参考文本）来打分；
3. **日志与评估**需要 action 历史、样本 id 等元信息。

`Observation` 用**一个 dataclass 同时装下这三类信息**：它是环境的内部状态对象，每个时刻持有"当前 episode 的完整快照"；对外则通过 `to_dict()` 只导出 SB3 需要的张量子集。这样设计的好处是：奖励函数拿到的 `prev_obs` / `current_obs`（第 3 单元会见到）不必再经历"张量→文本"的反解码猜测，一切信息都在对象里。

#### 4.1.2 核心流程

`Observation` 的生命周期完全由环境驱动（u2-l2 已讲调用时机，这里补上数据视角）：

```text
env.reset()
  └─ Observation.init_from_sample(sample, tokenizer, ...)   # 建造第 0 步快照
        ├─ prompt  = encode(sample.prompt_or_input_text)    # 定长 (1, Lp)
        ├─ context = 全 pad 或 [.., start_token]              # 定长 (1, Lc)
        └─ input   = _concat(prompt, context)                 # 定长 (1, Lp+Lc)

env.step(action)
  └─ new_obs = current_obs.update(action, tokenizer)       # 派生下一步快照
        ├─ context 左移一位，末位追加 action
        ├─ context_text = decode(context)
        └─ input = _concat(prompt, context)                  # 重新拼接
  └─ return current_obs.to_dict()                           # 只有 6 个张量键给 SB3
```

注意 `update` 永远不改旧对象，而是返回**全新的** `Observation`（不可变风格）——这一点 4.3 节展开。

#### 4.1.3 源码精读

字段定义在 [rl4lms/envs/text_generation/observation.py:10-35](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py#L10-L35)，`@dataclass` 装饰器自动生成构造函数。按用途分四组：

| 组 | 字段 | 形状/类型 | 含义 |
| --- | --- | --- | --- |
| **prompt 组** | `prompt_or_input_encoded_pt` | `(1, Lp)` | prompt 的 token id 序列（定长、左 padding） |
| | `prompt_or_input_attention_mask_pt` | `(1, Lp)` | prompt 的 attention mask |
| | `prompt_or_input_text` | `str` | prompt 原文（人类可读） |
| **context 组** | `context_encoded_pt` | `(1, Lc)` | "已生成前缀"的 token id 序列（定长、左 padding） |
| | `context_attention_mask_pt` | `(1, Lc)` | context 的 attention mask |
| | `context_text` | `str` | decode 后的已生成文本（初始为 `""`） |
| **拼接组** | `input_encoded_pt` | `(1, Lp+Lc)` | prompt ⊕ context 拼接后的整段输入 |
| | `input_attention_mask_pt` | `(1, Lp+Lc)` | 对应的 attention mask |
| **辅助组** | `target_or_reference_texts` | `List[str]` | 参考文本（给奖励/指标用，来自 `Sample.references`） |
| | `action_history` | `List[str]` | 已执行动作的 token 字符串列表（初始 `[]`） |
| | `meta_info` | `Dict[str, Any]` | 来自 `Sample.meta_data` 的任务元信息 |

其中 \( L_p \) 是 `max_input_length`（环境侧的 `max_prompt_length`），\( L_c \) 是 `max_context_length`（环境侧的 `max_episode_length`，即 `max_steps`）。这个对应关系在两处源码可以核实：

- 环境把 `self._max_text_length` 与 `self.max_steps` 传给 `init_from_sample`：见 [rl4lms/envs/text_generation/env.py:156-164](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L156-L164)（其中 `_max_text_length` 在 [rl4lms/envs/text_generation/env.py:45-47](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L45-L47) 定义：`max_prompt_length` 未配置时退化为 `tokenizer.model_max_length`）。
- 观测空间的形状声明与上表逐键对应：见 [rl4lms/envs/text_generation/env.py:55-80](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L55-L80)——`prompt_*` 键的 Box 形状是 `(max_text_length,)`，`context_*` 键是 `(max_steps,)`，`input_*` 键是 `(max_text_length + max_steps,)`。

导出逻辑在 [rl4lms/envs/text_generation/observation.py:37-50](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py#L37-L50)，两个要点：

- **只导出 6 个张量键**。`str` / `List` / `Dict` 类字段（原文、参考文本、action 历史、元信息）不进 SB3 的观测空间——它们留在 `Observation` 对象内部，由环境在 `info` 字典里转交给奖励函数和日志：见 [rl4lms/envs/text_generation/env.py:135-142](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L135-L142)，这段代码逐键从 `self.__current_obs` 和 `previous_obs` 里取出 `context_text`、`action_history`、`reference_texts` 等拼成 `info`。
- **`.numpy().flatten()`**：把 `(1, L)` 的 torch 张量展平成 `(L,)` 的 1-D numpy 数组，正好匹配观测空间里一维 Box 的形状（SB3 按空间形状预分配 buffer，这在 u2-l2 已解释过）。

#### 4.1.4 代码实践

**实践目标**：亲眼看到 13 个字段的形状与初值，验证上表。

**操作步骤**（示例代码，保存为独立脚本 `inspect_obs.py` 运行，不要改动源码）：

```python
# 示例代码：inspect_obs.py（需已 pip install -e .，且能联网下载 gpt2 tokenizer）
import torch
from transformers import AutoTokenizer
from rl4lms.data_pools.text_generation_pool import Sample
from rl4lms.envs.text_generation.observation import Observation

tokenizer = AutoTokenizer.from_pretrained("gpt2")
tokenizer.pad_token = tokenizer.eos_token      # gpt2 缺 pad，借用 eos
tokenizer.padding_side = "left"

sample = Sample("s1", "Hello world", ["hi there"])
obs = Observation.init_from_sample(sample, tokenizer,
                                   max_input_length=8, max_context_length=6,
                                   prompt_truncation_side="left")

print("prompt ids :", obs.prompt_or_input_encoded_pt)
print("prompt mask:", obs.prompt_or_input_attention_mask_pt)
print("context ids:", obs.context_encoded_pt)
print("context mask:", obs.context_attention_mask_pt)
print("input shape :", obs.input_encoded_pt.shape)
print("context_text:", repr(obs.context_text))   # 预期 ''
print("actions     :", obs.action_history)       # 预期 []
```

**需要观察的现象**：prompt ids 左边是一串相同的 pad id（GPT-2 下即 EOS id 50256）、有效 token 在右；context 全是 pad、mask 全 0；`input_encoded_pt` 形状为 `(1, 14)`。

**预期结果**：prompt 组 `(1, 8)`、context 组 `(1, 6)`、input 组 `(1, 14)`；mask 中 1 的个数等于 prompt 的真实 token 数。具体数值**待本地验证**（取决于所用 transformers 版本对 "Hello world" 的分词结果）。

#### 4.1.5 小练习与答案

**练习 1**：为什么 `to_dict()` 不把 `prompt_or_input_text`、`context_text` 这些字符串也放进观测？

**答案**：观测会被 SB3 写进 `DictRolloutBuffer`，buffer 按 `observation_space` 的形状预分配数值内存，只能接受固定形状的数组；字符串无法存放。文本类信息不进观测空间，改由环境放进 `step` 返回的 `info` 字典（[rl4lms/envs/text_generation/env.py:135-142](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L135-L142)），奖励函数和评估代码从那里取。

**练习 2**：t5_ppo.yml 配置 `max_prompt_length: 512`、`max_episode_length: 100`，问 input 组张量的形状是多少？这个形状是逐样本变化还是全场恒定？

**答案**：`(1, 612)`，因为 input 容器长度 = 512 + 100 = 612。全场恒定——这正是 `padding="max_length"` 的意义：无论 prompt 实际几个 token、episode 实际几步，容器尺寸固定，SB3 的 buffer 才能预分配。

**练习 3**：`input_attention_mask_pt` 中 1 的个数等于什么？

**答案**：等于"prompt 有效 token 数 + context 有效 token 数"。它由 `_concat` 统一计算（见 4.3.3），永远不会把两侧容器中的 pad 算进去。

### 4.2 init_from_sample：episode 第 0 步与 context 的两种初始化

#### 4.2.1 概念说明

`init_from_sample` 是"从 `Sample` 对象建造第 0 步快照"的工厂方法。它要回答三个问题：

1. prompt 怎么编码？——按 \( L_p \) 定长编码，截断方向可配；
2. context 初始是什么？——**这就是 `context_start_token` 参数登场的地方**：
   - decoder-only 模型：初始"已生成前缀"就是**空**，context 容器全 pad；
   - encoder-decoder 模型：解码器从零开始自回归，第 0 步需要一个**起始 token** 占位（对应 HF `generate` 内部的 `decoder_start_token_id`），RL4LMs 让你通过 `context_start_token` 显式指定它。
3. input 怎么来？——prompt ⊕ context 交给 `_concat` 拼接（4.3 节精读）。

为什么起始 token 只对编码器-解码器模型有意义？对比两个真实配置即可看出框架作者的使用意图：

- T5 的 summarization 配置显式写了 `context_start_token: 0`：见 [scripts/training/task_configs/summarization/t5_ppo.yml:18-25](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_ppo.yml#L18-L25)。数值 0 是 T5 的 `decoder_start_token_id`——T5 家族有个著名特性：拿 **pad token（id=0）充当解码器起始 token**，`generate` 时解码器的第一个输入就是它。README 对该参数的解释也是"对应编码器-解码器模型中给解码器的初始 token"：[README.md:110-114](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L110-L114)。
- GPT-2 的合成任务配置的 `env.args` 里**没有**这个键：见 [scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml:18-24](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L18-L24)，于是参数取默认值 `None`，走"空 context"分支。GPT-2 的生成从 prompt 末尾自然接续，不存在"解码器冷启动"问题。

下游策略代码能直接印证这两条路线的张量消费方式：seq2seq 策略把 prompt 单独喂编码器、把 `context_encoded_pt` 当**解码器的 input_ids** 用：[rl4lms/envs/text_generation/policy/seq2seq_policy.py:104-127](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/seq2seq_policy.py#L104-L127)；causal 策略则只用拼接好的 `input_encoded_pt` 整段前向：[rl4lms/envs/text_generation/policy/causal_policy.py:116-123](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L116-L123)。所以：seq2seq 的 context 必须以正确的起始 token 开头，才能复刻 HF 生成的解码器输入序列；causal 的 context 只是"prompt 之后接龙的内容"，空着即可。

#### 4.2.2 核心流程

```text
init_from_sample(sample, tokenizer, max_input_length=Lp, max_context_length=Lc,
                 prompt_truncation_side, context_start_token=None, meta_info)
 1. 临时把 tokenizer.truncation_side 切成 prompt_truncation_side
 2. 对 sample.prompt_or_input_text 编码：padding="max_length" + truncation=True
    → 定长 (1, Lp) 的 prompt 组（含 attention mask），随后恢复原 truncation_side
 3. 初始化 context 组 (1, Lc)，两个分支：
    a. context_start_token 不为 None（seq2seq）：
       全 pad 容器，最后一列写 start_token；mask 全 0、最后一列写 1
    b. context_start_token 为 None（causal）：
       对空字符串 "" 编码并 padding → (通常) 全 pad，mask 全 0
 4. input 组 = _concat(prompt 组, context 组)
 5. 组装 Observation：context_text=""、action_history=[]、references、meta_info
```

`context_start_token` 分支的效果用符号表示（设 \( L_c = 6 \)，pad 记为 `·`，start 记为 \( s \)）：

\[ \text{causal 初始: } [\cdot\,\cdot\,\cdot\,\cdot\,\cdot\,\cdot], \quad \text{mask} = [0\,0\,0\,0\,0\,0] \]

\[ \text{seq2seq 初始: } [\cdot\,\cdot\,\cdot\,\cdot\,\cdot\,s], \quad \text{mask} = [0\,0\,0\,0\,0\,1] \]

即有效 token 永远**靠右对齐**，起始 token 占住最后一列——之后每次 `update` 它都会随左移逐渐向左挪，给后续动作腾位（见 4.3）。

#### 4.2.3 源码精读

方法签名与参数默认值：[rl4lms/envs/text_generation/observation.py:120-127](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py#L120-L127)。注意 `context_start_token: int = None` 默认不启用。

**第一步：编码 prompt**，见 [rl4lms/envs/text_generation/observation.py:130-138](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py#L130-L138)。这段代码做了三件事：暂存并覆盖 `tokenizer.truncation_side`、用 `padding="max_length"` + `truncation=True` 得到定长输出、最后**恢复**原方向。这个"临时切换—恢复"的小技巧让 prompt 可以独立于全局配置选择截断方向：比如摘要任务配 `prompt_truncation_side: "right"`（超长时保留新闻正文**开头**、丢弃结尾），而 env 默认是 `"left"`（保结尾）。编码结果 `prompt_outputs.input_ids` / `.attention_mask` 就是 4.1 表中的 prompt 组。

**第二步：初始化 context**，两个分支在 [rl4lms/envs/text_generation/observation.py:142-157](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py#L142-L157)：

- **seq2seq 分支**（`context_start_token is not None`，L142-151）：先对空串做一次同样式编码拿到定长容器，然后干脆用 `torch.ones * pad_token_id` 把 input_ids 整体抹成 pad，只把**最后一列**改成 `context_start_token`（`context_outputs.input_ids[:, -1] = context_start_token`）；attention mask 同样抹成全 0 后在最后一列置 1。这样解码器输入的第一格就是 T5 期望的起始 token 0，与 HF `generate` 从 `decoder_start_token_id` 起步的行为对齐。
- **causal 分支**（L152-157）：直接编码空串并 pad 到 \( L_c \)。对 GPT-2 的 tokenizer，空串不含任何 token，所以结果是全 pad、mask 全 0。

**第三步：拼接并组装**，见 [rl4lms/envs/text_generation/observation.py:160-177](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py#L160-L177)。`_concat` 产出初始 input 组；随后按 4.1 的字段表组装 `Observation`，其中 `context_text=""`、`action_history=[]`、`target_or_reference_texts=sample.references`、`meta_info` 由环境传入（reset 调用点传的是 `sample.meta_data`，见 [rl4lms/envs/text_generation/env.py:156-164](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L156-L164)）。

一个值得留意的细节：causal 分支"编码空串"的行为依赖 tokenizer——如果某个 tokenizer 给空串也产出 token（例如带 BOS 的分词器），初始 context 就不一定是全 pad。对 GPT-2 与 T5（本库锁定的两类模型，见 requirements 的精确锁版）而言按上述描述成立；换新 tokenizer 时建议先打印验证（本讲综合实践会覆盖）。

#### 4.2.4 代码实践

**实践目标**：对比 `context_start_token` 传与不传时初始 context 的差异。

**操作步骤**（示例代码，在 4.1.4 的脚本基础上追加）：

```python
# 示例代码：继续使用 4.1.4 的 tokenizer 与 sample
obs_s2s = Observation.init_from_sample(sample, tokenizer,
                                       max_input_length=8, max_context_length=6,
                                       prompt_truncation_side="left",
                                       context_start_token=0)   # 模拟 T5 的 start token

print("causal init:", obs.context_encoded_pt, obs.context_attention_mask_pt)
print("s2s   init:", obs_s2s.context_encoded_pt, obs_s2s.context_attention_mask_pt)
```

**需要观察的现象**：causal 版 context 全是 pad id（GPT-2 下为 50256）、mask 全 0；s2s 版只有最后一列是 0、mask 最后一列为 1。

**预期结果**：

```text
causal init: tensor([[50256, 50256, 50256, 50256, 50256, 50256]]) tensor([[0, 0, 0, 0, 0, 0]], dtype=torch.int64)
s2s   init:  tensor([[50256, 50256, 50256, 50256, 50256,     0]]) tensor([[0, 0, 0, 0, 0, 1]], dtype=torch.int64)
```

具体 pad 数值**待本地验证**（不同 tokenizer 的 pad id 不同）。注意：GPT-2 并不需要 start token，这里只是借它观察张量布局，真实使用见 t5_ppo.yml。

#### 4.2.5 小练习与答案

**练习 1**：摘要任务为什么把 `prompt_truncation_side` 配成 `"right"`（t5_ppo.yml 第 24 行）而不是默认的 `"left"`？

**答案**：HF 的 `truncation_side="right"` 表示**截断发生在序列右侧**——保留开头、丢掉结尾；`"left"` 相反，保留结尾、丢掉开头。env 默认 `"left"`（保住文本末尾），摘要配置却选 `"right"`：新闻正文开头通常信息密度最高，作者的取舍是保住开头。两种方向各有所长（保末尾利于"紧接 prompt 生成"，保开头利于保留导语），这正是把截断方向暴露成环境参数的意义。

**练习 2**：如果把 `context_start_token: 0` 配到 GPT-2 的任务里，框架会报错吗？会发生什么？

**答案**：不会报错。`context_start_token` 只是"最后一列填什么数字"的开关（[observation.py:142-151](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py#L142-L151) 不校验模型类型），context 最后一列会变成 0、mask 相应置 1。但 GPT-2 的因果注意力会把 0 当成已生成的第一个 token 参与"接龙"，白白多出一个无意义前缀、多占一格窗口容量——所以配置里不这么用。

**练习 3**：seq2seq 分支里为什么先 `tokenizer("")` 编码一次、又马上用 `torch.ones * pad_token_id` 覆盖？

**答案**：先编码是为了借 tokenizer 拿到一个**形状和类型都正确**的定长容器（`(1, Lc)`、正确的 dtype），后面的覆盖则保证容器内容完全可控（全 pad + 末位 start token），不依赖空串编码的具体产物。这是一种防御式写法：即使换一个"空串也有 token"的 tokenizer，初始 context 的语义仍然确定。

### 4.3 update 与 _concat：一次动作如何变成新状态

#### 4.3.1 概念说明

`step(action)` 的本质是 `update`：把"策略吐出的一个 token id"变成新快照。这里有三个关键设计：

**其一，动作永远追加在最后一列，配合左移构成定长滑动窗口。** context 容器只有 \( L_c \) 格，不可能无限增长。每来一个新动作，整体左移一格、腾出最后一格写入新动作；容器左端的 token 在窗口滚满后会被挤出去。形式化地（\( L_c \) 列，\( c_i^{(t)} \) 表示第 \( t \) 步后第 \( i \) 列）：

\[ c_i^{(t)} = c_{i+1}^{(t-1)} \;\; (0 \le i < L_c-1), \qquad c_{L_c-1}^{(t)} = a_t, \qquad v^{(t)} = \min(v_0 + t,\; L_c) \]

其中 \( v^{(t)} \) 是有效 token 数（mask 中 1 的个数），初始有效数 \( v_0 \) 在 causal 分支为 0、seq2seq 分支为 1。attention mask 做完全相同的左移+末位置 1，因此 mask 的 1 段始终连续且贴右。

**其二，update 是不可变的（immutable）。** 每次都 `deepcopy` 旧字段、返回全新对象，旧 `Observation` 原封不动。这不是炫技：`env.step` 需要同时持有 `previous_obs` 和 `current_obs` 交给奖励函数计算转移奖励（见 [rl4lms/envs/text_generation/env.py:108-111](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L108-L111)：先保存 `previous_obs`，再让 `self.__current_obs` 指向 `update` 的返回值）。如果 update 原地修改，previous_obs 就"穿越"到了未来，奖励函数会拿到错误的前状态。

**其三，每次 update 后由 `_concat` 重新拼接 input。** 两个容器都是"带左 padding 的定长张量"，直接 `torch.cat` 会把 prompt 容器里的 pad 段原样拼在中间。`_concat` 的做法是：先用各自 mask 把有效列**抽出来**，再放进一个"有效内容右对齐"的大容器。

#### 4.3.2 核心流程

`update` 五步（对应 [observation.py:72-118](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py#L72-L118)）：

```text
update(action)
 1. deepcopy action_history，追加 tokenizer._convert_id_to_token(action)   # token 字符串形式
 2. deepcopy context_encoded_pt 与 context_attention_mask_pt
 3. 两个张量都左移一位（丢最左列）
 4. 最后一列写 action（mask 写 1）
 5. decode 出新 context_text；_concat 重拼 input；返回全新 Observation
```

`_concat` 四步（对应 [observation.py:52-70](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py#L52-L70)）：

```text
_concat(prompt, prompt_mask, context, context_mask, pad_token)
 1. 用 mask 的布尔索引压缩两侧，只留有效列（prompt_ / context_）
 2. actual_size = 两侧有效长度之和；full_size = 两侧容器长度之和
 3. 造一个全 pad 的 (1, full_size) 容器、全 0 mask
 4. 把 cat(prompt_, context_) 写进容器最右端，对应 mask 段置 1
```

用一个 8 格小例子走一遍（pad 记为 `·`，prompt 有效 2 个 token \(p_1 p_2\)，context 有效 1 个 token \(c_1\)，两容器各长 4）：

```text
prompt  = [ ·  ·  p1 p2 ]  mask [0 0 1 1]
context = [ ·  ·  ·  c1 ]  mask [0 0 0 1]
                          _concat
input   = [ ·  ·  ·  ·  ·  p1 p2 c1 ]   ← 长 8，左 5 格 pad，右 3 格有效
mask    = [ 0  0  0  0  0  1  1  1 ]
```

**为什么坚持左 padding / 右对齐？** 三个理由叠加：

1. 新动作永远追加在末列，"生成位置"是固定下标 \( L_c - 1 \) 与 \( F - 1 \)（\( F \) 为 input 容器长），实现无需关心当前生成了几个 token；
2. causal LM 从序列末尾读出下一个 token 的 logits，末列语义稳定；
3. 多环境并 batch 时（SB3 把 n_envs 条观测堆叠成 batch），所有序列有效内容都贴右对齐，注意力 mask 模式统一。

代价也有：每次 update 都要 O(\(F\)) 地重新拼接一遍 input——一个 episode 内重复 \( L_c \) 次。这是"简单正确"对"增量高效"的取舍，对 \( L_c \) 百级别的场景可以接受。

#### 4.3.3 源码精读

**`update` 的左移与追加**：[rl4lms/envs/text_generation/observation.py:77-93](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py#L77-L93)。四个片段各司其职：

- L78-79：`deepcopy(self.action_history)` 后 `append`——用 `tokenizer._convert_id_to_token(action)` 把动作 id 转成 **tokenizer 内部表示的 token 字符串**。注意这是 transformers 的私有 API（下划线开头），GPT-2 里空格会显示成 `Ġ`，因此 `action_history` 适合做日志/调试，人类可读文本要看 `context_text`。
- L82-84：context 与 mask 都 deepcopy，保证不可变语义。
- L87-89：`current_context[:, 0:-1] = current_context[:, 1:]` 即"所有列取它右邻居的值"——整体左移一格，最左列原值被覆盖丢弃（窗口滑出）。
- L92-93：末列写 `action`、mask 末列写 1。注意这里**无条件**写末列（代码注释也写明 assumes left padding）：即便窗口已满、mask 本来就全 1，左移+写末列后内容依然正确。

**decode 与重拼**：[rl4lms/envs/text_generation/observation.py:96-103](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py#L96-L103)。`tokenizer.decode(current_context.flatten(), skip_special_tokens=True)` 把展平后的 context 解码成文本；`skip_special_tokens=True` 让 pad（以及 EOS）不出现在结果里，所以 **`context_text` 就是到目前为止的"已生成文本"**——这正是 `env.step` 里 `info["output"]` 的来源（[env.py:135-142](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L135-L142)）。随后调用 `_concat` 用**原封未动的 prompt 张量**与新 context 重拼 input。

**组装新快照**：[rl4lms/envs/text_generation/observation.py:106-118](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py#L106-L118)。细看传参可以发现：prompt 组的两个张量是**直接复用旧对象的引用**（没拷贝），context 组、input 组是新张量，`action_history` 用的是第 1 步新造的列表。prompt 在整个 episode 中只读不变，共享引用是安全的，也省了一次拷贝。

**`_concat` 的压缩与右对齐**：[rl4lms/envs/text_generation/observation.py:52-70](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py#L52-L70)。

- L57-58：`prompt[:, prompt_mask.flatten().bool().tolist()]`——把 mask 转成布尔列表做**列选择**（布尔索引），仅保留 mask 为 1 的列且保持顺序。这一步把"定长 padded 张量"压回"有效 token 序列"。
- L59-61：`actual_size` 是有效内容总长，`full_size` 是容器总长（恒等于 \( L_p + L_c \)）。
- L62-64：造一个全 pad 的 `(1, full_size)` 容器和全 0 的 int mask。
- L66-69：`concatenated[:, full_size - actual_size:] = torch.cat((prompt_, context_), dim=1)`——把有效内容放进**最右端** `actual_size` 格，对应 mask 段置 1。左边的 `full_size - actual_size` 格保持 pad。这就是"保持左 padding"的落点：无论两侧各自怎么 padding，输出统一右对齐。

**边界推演（窗口滑出）**：正常配置下 \( L_c = \) `max_episode_length`，episode 最多 \( L_c \) 步。causal 分支第 \( L_c \) 步后窗口恰好装满 \( L_c \) 个动作，不丢内容；seq2seq 分支因 start token 先占一格，走满 \( L_c \) 步后 start token 恰好被移出窗口，最终 context 是 \( L_c \) 个动作 token。最后一步的 `current_obs` 会作为终止观测交给奖励函数——此时 context_text 不受影响（decode 本就跳过特殊 token）。这个推演**待本地验证**（综合实践的第 5 步正好覆盖）。

#### 4.3.4 代码实践

**实践目标**：本讲核心实践——改造 `observation.py` 自带的 `__main__` 演示，逐步执行 `update` 并打印 `context_text` 与解码结果，亲眼验证"**动作即生成 token**"。

**操作步骤**：

1. 先直接运行仓库自带的演示（在仓库根目录、完成 `pip install -e .` 的前提下）：

   ```bash
   python -m rl4lms.envs.text_generation.observation
   ```

   原始 `__main__`（[observation.py:180-193](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py#L180-L193)）只构造对象、连续 `update` 两次，**没有任何 print，预期无输出**——它是一份"能跑通"的最小演示，改造它是本实践的意义。

2. 把 `__main__` 的内容复制到独立脚本 `demo_update.py`（**不要修改源码文件**），并加入打印。以下是示例代码：

   ```python
   # 示例代码：demo_update.py
   from transformers import AutoTokenizer
   from rl4lms.data_pools.text_generation_pool import Sample
   from rl4lms.envs.text_generation.observation import Observation

   tokenizer = AutoTokenizer.from_pretrained("gpt2")
   tokenizer.pad_token = tokenizer.eos_token
   tokenizer.padding_side = "left"
   sample = Sample("1", "Hello, this is cool", ["it is good", "going well"])

   obs = Observation.init_from_sample(sample, tokenizer,
                                      max_input_length=24, max_context_length=24,
                                      prompt_truncation_side="left")

   def render(obs, step, action):
       """把 context 容器画出来：pad 显示为 ·，其余显示 id"""
       ids = obs.context_encoded_pt.flatten().tolist()
       mask = obs.context_attention_mask_pt.flatten().tolist()
       cells = [str(i) if m == 1 else "·" for i, m in zip(ids, mask)]
       print(f"--- step {step}, action={action} ---")
       print("context cells:", " ".join(cells))
       print("context_text  :", repr(obs.context_text))
       print("action_history:", obs.action_history)
       print("input tail    :", obs.input_encoded_pt.flatten().tolist()[-5:])

   render(obs, 0, None)
   # 取真实词的 token id，让"动作即生成 token"看得见
   for word in [" world", "!", " Bye"]:
       action = tokenizer.encode(word)[0]
       obs = obs.update(action, tokenizer)
       render(obs, obs.action_history.__len__(), action)
   ```

3. 运行 `python demo_update.py`。

**需要观察的现象**：每执行一次 `update`，`context_text` 从 `''` 逐步长成 `' world'`、`' world!'`、`' world! Bye'`；mask 为 1 的格子从 0 个逐次 +1 且始终贴右；`action_history` 每次追加一个 token 字符串（注意 GPT-2 内部表示里空格是 `Ġ`，例如 `Ġworld`）；`input` 尾部若干格逐次被有效 token 占据。

**预期结果**（**待本地验证**，具体 id 随 transformers 版本可能不同）：

```text
--- step 0, action=None ---
context cells: · · · · ... ·              # 24 格全 pad
context_text  : ''
--- step 1, action=<" world" 的 token id> ---
context cells: · · · ... <该 id>             # 23 格 pad + 1 个有效
context_text  : ' world'
...
```

4. **手绘图**：把 context 张量在 3 步内的变化画成一张图（纸上或表格皆可），模板如下（`ak` 是第 k 个动作）：

   | 时刻 | context 容器（Lc=6 示意） | mask |
   | --- | --- | --- |
   | 初始（causal） | `· · · · · ·` | `0 0 0 0 0 0` |
   | update(a1) 后 | `· · · · · a1` | `0 0 0 0 0 1` |
   | update(a2) 后 | `· · · · a1 a2` | `0 0 0 0 1 1` |
   | update(a3) 后 | `· · · a1 a2 a3` | `0 0 0 1 1 1` |

   并在图旁补一句：input 容器始终是"prompt 有效段 ⊕ 上面这段 context"，且整体右对齐。

#### 4.3.5 小练习与答案

**练习 1**：`context_text` 与 `action_history` 都描述"已生成内容"，它们是重复的吗？给出一个两者不一致的例子。

**答案**：不冗余，语义不同。`context_text` 是 `decode(context, skip_special_tokens=True)` 的人类可读文本，特殊 token 被跳过；`action_history` 是逐动作的原始 token 字符串（内部表示）。不一致的例子：某步动作恰是 EOS token——它会出现在 `action_history` 里（GPT-2 下形如 `"<|endoftext|>"` 的内部形式），但不出现在 `context_text` 中。另一个例子：`action_history` 里的空格显示为 `Ġ`，`context_text` 里是正常空格。

**练习 2**：如果 episode 长度超过 `max_context_length`（假设配置失误，`max_episode_length` 远大于 context 容器长度），context 会怎样？奖励函数看到的 `context_text` 还完整吗？

**答案**：context 是定长滑动窗口（4.3.1 的公式），超出部分从左端滑出、丢失最早的动作。`context_text` 只反映"窗口内"的内容，最早的生成 token 会悄悄消失——奖励若按整段文本打分就会拿到被截断的文本。所以**正常配置必须让 `max_context_length`（即 `max_episode_length`）≥ 实际生成长度**，这与 u1-l3 强调的 `max_new_tokens` 对齐 `max_episode_length` 是同一条纪律的两个侧面。

**练习 3**：在 4.3.4 脚本中把 `init_from_sample` 换成带 `context_start_token=0` 的版本，再跑 3 次 update。观察 start token 的位置变化，并回答：走满 6 步（容器也长 6）后 start token 在哪？

**答案**：start token 位于 mask=1 区段的最左端，且每步左移一格；容器长 6 时，3 步后布局为 `[· · s a1 a2 a3]`。当步数等于容器长度（6 步）时，最后一次左移把 `s` 从最左列挤出窗口、彻底消失，context 恰好被 \( L_c \) 个动作占满。用 `render` 的 cells 打印可直接看到 `s`（id 0）从右端一路挪到最左、最终消失的过程（**待本地验证**）。

## 5. 综合实践

**任务**：写一个约 40 行的独立脚本，把本讲三个模块串起来——建造快照（4.2）、执行动作（4.3）、检查张量布局（4.1），并产出一张"context 张量 3 步演化图"。

1. **实践目标**：不依赖训练器，仅用 `Observation` + tokenizer 手工模拟一个 mini episode，验证你对状态编码的全部理解。

2. **操作步骤**（示例代码，完整脚本）：

   ```python
   # 示例代码：mini_episode.py —— 建议参数贴近 gpt2_ppo.yml 的合成任务尺寸
   from transformers import AutoTokenizer
   from rl4lms.data_pools.text_generation_pool import Sample
   from rl4lms.envs.text_generation.observation import Observation

   LP, LC = 5, 10            # 对应 max_prompt_length=5, max_episode_length=10（缩小版）

   tokenizer = AutoTokenizer.from_pretrained("gpt2")
   tokenizer.pad_token = tokenizer.eos_token
   tokenizer.padding_side = "left"

   # gpt2_ppo.yml 里 dummy_pool 的 prompt 只有一个字符，这里类似地用短 prompt
   sample = Sample("s1", "Once", ["reference"])
   obs = Observation.init_from_sample(sample, tokenizer,
                                      max_input_length=LP, max_context_length=LC,
                                      prompt_truncation_side="left")

   def cells(t):            # 渲染一个 (1, L) 张量：有效列显示 id，pad 显示 ·
       ids = t[0].flatten().tolist()
       mask = t[1].flatten().tolist()
       return " ".join(str(i) if m else "·" for i, m in zip(ids, mask))

   print("step 0 | prompt:", cells((obs.prompt_or_input_encoded_pt,
                                     obs.prompt_or_input_attention_mask_pt)))
   print("        context:", cells((obs.context_encoded_pt,
                                    obs.context_attention_mask_pt)))
   print("        input  :", cells((obs.input_encoded_pt,
                                   obs.input_attention_mask_pt)), "| 长度", LP + LC)

   gen = " a b c"           # 5 个动作：把它们编码成 token id 逐个喂
   for t, action in enumerate(tokenizer.encode(gen)[:5], start=1):
       obs = obs.update(action, tokenizer)
       print(f"step {t} | action={action:5d} | context: {cells((obs.context_encoded_pt, obs.context_attention_mask_pt))}")
       print(f"        context_text: {obs.context_text!r}")

   # 对比实验：换 seq2seq 风格初始化（GPT-2 仅用于观察布局，真实场景配 T5）
   obs2 = Observation.init_from_sample(sample, tokenizer,
                                       max_input_length=LP, max_context_length=LC,
                                       prompt_truncation_side="left",
                                       context_start_token=0)
   print("s2s init | context:", cells((obs2.context_encoded_pt,
                                        obs2.context_attention_mask_pt)))
   obs2 = obs2.update(tokenizer.encode(" a")[0], tokenizer)
   print("s2s step1| context:", cells((obs2.context_encoded_pt,
                                       obs2.context_attention_mask_pt)))
   ```

3. **需要观察的现象**：
   - step 0 时 input 长度恰为 `LP + LC = 15`，其右端是 prompt 有效段、其余是 pad；
   - 每步 update 后 context 的 mask=1 段从右端起逐格扩张，`context_text` 逐字增长；
   - s2s 版初始 context 末列是 0 且 mask=1，一步 update 后 0 左移到倒数第二列。

4. **预期结果**：context 3 步演化的手绘图应与 4.3.4 的模板一致；`action_history` 的长度等于步数。逐格数值**待本地验证**。

5. **进阶（选做）**：把 `terminate_on_eos` 语义纳入——喂一次 EOS 动作 id（`tokenizer.eos_token_id`），观察 `context_text` 不增长（decode 跳过特殊 token）而 `action_history` 有记录的现象，为下一讲的奖励函数做好铺垫。

## 6. 本讲小结

- `Observation` 是 episode 状态的完整快照：13 个字段分 prompt / context / input / 辅助四组；对外只通过 `to_dict()` 导出 6 个展平张量键给 SB3，字符串与元信息走 `info` 字典给奖励和日志。
- 状态编码完全定长：prompt 组 `(1, Lp)`、context 组 `(1, Lc)`、input 组 `(1, Lp+Lc)`；\( L_p \) 来自 `max_prompt_length`，\( L_c \) 来自 `max_episode_length`，定长是 SB3 buffer 预分配的硬要求。
- `init_from_sample` 编码 prompt（临时切换截断方向再恢复）并初始化 context：causal 模型初始化为全 pad；encoder-decoder 模型在末列放 `context_start_token`（T5 是 0，即其 `decoder_start_token_id`）——因为 seq2seq 策略把 prompt 喂编码器、把 context 当解码器输入，必须复刻 HF 的解码器起步方式。
- `update` 是不可变更新：左移一格 + 末列追加动作，构成定长滑动窗口；旧快照留给奖励函数当 `prev_obs`。
- `_concat` 每步重新拼接 input：先用 mask 布尔索引抽掉两侧 padding，再把有效内容放进大容器**最右端**——"左 padding / 右对齐"让生成位置固定在末列，也让多环境 batch 布局统一。
- `context_text` 是 decode 时跳过特殊 token 的"已生成文本"，即 `info["output"]`；`action_history` 则保留内部 token 串（如 `Ġworld`），两者互补。

## 7. 下一步学习建议

下一讲（u3-l1「奖励函数契约」）将正式进入第 3 单元。你会发现本讲的结构设计在那里"回本"：奖励函数的调用契约 `__call__(prev_obs, action, current_obs, done, meta_info)` 里，`prev_obs` / `current_obs` 正是本讲的 `Observation` 对象——稀疏奖励只在 `done=True` 时读一次 `current_obs.context_text` 与 `target_or_reference_texts` 打分。建议带着两个问题去读 [rl4lms/envs/text_generation/reward.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py)：

1. 奖励函数是从 `Observation` 的哪些字段取信息的？为什么不需要自己 decode `context_encoded_pt`？
2. 逐步奖励与稀疏奖励分别利用了 `prev_obs` 的什么？

若你想先了解策略侧如何消费本讲的三组张量（`forward_policy` 里 `input_encoded_pt` 与 `context_encoded_pt` 的分工），可以跳到第 4 单元 u4-l2/u4-l3，但按学习路线顺序，先完成奖励函数单元会更顺畅。
