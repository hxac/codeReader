# OLMo.generate：基于 KV Cache 的生成解码

## 1. 本讲目标

上一讲（u7-l1）我们读完了自包含的 `beam_search.py`：`BeamSearch` 是一个不认识 transformer 的纯搜索算法，它只认两样东西——一个 `step` 函数和一个「状态字典」。本讲回答剩下的那半问题：

> **模型这半边是怎么接上去的？**

具体来说，学完本讲你应当能：

1. 讲清 `OLMo.generate` 如何把「一次带 KV Cache 的增量前向」包装成 `BeamSearch` 需要的 `step` 函数，以及它如何组装初始状态字典。
2. 理解 **状态扁平化**：`forward` 返回的 `attn_key_values` 是 `List[Tuple[Tensor, Tensor]]` 这种 Python 嵌套结构，为什么必须拆平成 `past_key_0 / past_value_0 / ...` 这样的扁平字典，beam search 才能对它做束重组。
3. 掌握 **增量解码** 的条件分支：`tokens_generated > 0` 时只喂上一个 token、`attention_mask` 逐步补 1、`attention_bias` 一次性预留 `seq_len + max_steps`，以及这三个动作如何与 `forward` 内部的 `past_length`、`last_logits_only` 配合。
4. 会用 `beam_size`、`sampler`（`MultinomialSampler`、`TopPSampler`）等参数实际调用 `model.generate`，并解释不同参数下生成行为的差异。

本讲所有实践都可以在 **纯 CPU** 上完成，使用仓库自带的迷你已训练模型 `test_fixtures/test-olmo-model`。

## 2. 前置知识

本讲建立在此前几讲的概念之上，先用三段话把它们唤醒：

**自回归生成与 KV Cache（承接 u3-l6）。**
语言模型生成文本是逐步进行的：每步以已有序列为条件，输出下一个 token 的概率分布。若每步都把整段历史重新前向一遍，注意力计算量随序列长度呈平方增长。KV Cache 把历史 token 在每层产生的 key/value 缓存下来，之后每步只需前向 **一个新 token**，用缓存的 K/V 参与注意力。对应 `forward` 的三个开关：`use_cache=True`（每层返回拼接后的 K/V）、`past_key_values`（喂入历史 K/V）、`last_logits_only=True`（只算最后一个位置的 logits）。上讲已验证：增量路径与全量路径的下一个 token logits 数值一致。

**Beam Search 的状态契约（承接 u7-l1）。**
`BeamSearch.search(start_predictions, start_state, step)` 中，状态字典 `StateType = Dict[str, torch.Tensor]`（[olmo/beam_search.py:29-31](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L29-L31)）要求**每个值都是第 0 维等于 `group_size`（= `batch_size × beam_size`，首步例外为 `batch_size`）的张量**。`BeamSearch` 对状态只做两种格式无关的操作：初始步把每个张量沿束维度复制扩张（`_update_initial_state`），此后每步按 backpointer 用 `gather` 重排（`_update_state`）。它不关心第 0 维之后是什么——这正是本讲「扁平化」得以工作的全部前提。

**贪心解码是 beam search 的特例。**
`generate` 默认 `beam_size=1`，此时 `DeterministicSampler` 的 `topk(1)` 等价于 `argmax`，搜索退化为贪心解码。

一个贯穿本讲的心智模型：

```
BeamSearch（纯算法，u7-l1）  ←—— step 函数 + 状态字典 ——→  OLMo（模型，u3 系列）
                                        ↑
                              OLMo.generate（本讲）：负责「翻译」
```

## 3. 本讲源码地图

| 文件 | 本讲涉及内容 | 作用 |
| --- | --- | --- |
| [olmo/model.py:1603-1728](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1603-L1728) | `OLMo.generate` | 本讲主角：把模型适配成 beam search 的 `step` 函数 |
| [olmo/model.py:1253-1465](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1253-L1465) | `OLMo.forward` 的 KV Cache 三开关、`past_length`、注意力偏置初始化、`last_logits_only` | `step` 函数每步调用的底层实现 |
| [olmo/model.py:998-1008](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L998-L1008) | `OLMoGenerateOutput` | 生成结果的容器（token_ids 与 scores） |
| [olmo/beam_search.py:1047-1078](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L1047-L1078) | `_update_initial_state` / `_update_state` | 状态字典的复制扩张与按 backpointer 重排 |
| [olmo/beam_search.py:44-113](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L44-L113) | `Sampler` 基类与 `DeterministicSampler` | 两级采样的接口与默认贪心实现 |
| [olmo/beam_search.py:116-145](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L116-L145), [olmo/beam_search.py:205-288](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L205-L288) | `MultinomialSampler`、`TopPSampler` | 本讲实践用到的两个随机采样器 |
| [tests/model_test.py:393-440](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/model_test.py#L393-L440) | `test_generate` | 官方对 `generate` 的批处理一致性测试 |
| [test_fixtures/test-olmo-model/](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/hf_olmo/modeling_olmo_test.py#L14) | 迷你已训练模型（32 维、1 层、1 头）+ 真实 tokenizer | 本讲全部实践的运行载体 |

提示：`test_fixtures/test-olmo-model` 是一个 `model.pt + config.yaml + tokenizer.json` 的非分片 checkpoint（`d_model=32, n_layers=1, n_heads=1, vocab_size=50257`），`OLMo.from_checkpoint` 可直接加载——[tests/hf_olmo/modeling_olmo_test.py:14](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/hf_olmo/modeling_olmo_test.py#L14) 就是这么用的。

## 4. 核心概念与源码讲解

本讲拆成三个最小模块：

- **4.1 generate 方法**：适配器的整体骨架——构造 `BeamSearch`、校验输入、定义 `step` 闭包、调用 `search`。
- **4.2 状态扁平化**：KV Cache 如何进状态字典、如何随束复制与重排、增量解码为何只喂一个 token。
- **4.3 采样策略**：`sampler` 参数如何一路透传，以及各采样器改变的是「候选选择」而非「记分规则」。

### 4.1 generate 方法：把模型包装成 step 函数

#### 4.1.1 概念说明

`OLMo.generate` 本质是一个 **适配器（adapter）**。回顾分工：

- `BeamSearch`（u7-l1）负责搜索：扩展候选、累加分数、按 backpointer 重组状态、回溯序列。它对「模型」一无所知。
- `OLMo` 模型负责概率：给定 token 序列，输出下一个 token 的 logits。

适配器要完成四件事：

1. **构造搜索器**：`BeamSearch(end_index=eos_token_id, max_steps=..., beam_size=..., sampler=...)`——注意终止符直接取自 `ModelConfig.eos_token_id`，模型配置里声明的 EOS 语义（u2-l1 讲过：EOS 语义由配置声明而非词表文件）在这里被消费。
2. **校验输入形状**：尤其是 `attention_bias` 必须为「将来要生成的 token」预留空间。
3. **定义 `step` 闭包**：把一次模型前向包装成 beam search 需要的 `(last_predictions, state) → (log_probs, new_state)` 形态。这是本模块的核心。
4. **组装初始状态并触发搜索**：初始状态就是「prompt + 可选 mask/bias」打包成字典，然后 `beam_search.search(...)`。

#### 4.1.2 核心流程

`generate` 的整体流程可以写成这样的伪代码：

```text
generate(input_ids, attention_mask?, attention_bias?, max_steps, beam_size, sampler?, ...):
    1. bs = BeamSearch(config.eos_token_id, max_steps, beam_size, sampler, ...)
    2. 校验：attention_mask 形状 == (B, L)
           attention_bias 形状第 2/3 维 ≥ L + max_steps 且 ≤ config.max_sequence_length
    3. 定义闭包：
         flatten(past)    : List[Tuple[k,v]] → {"past_key_i": k, "past_value_i": v}
         unflatten(state) : 扁平字典        → List[Tuple[k,v]]
         step(last_predictions, state):
             若是第一步（tokens_generated == 0）:
                 input_ids = state["input_ids"]        # 整段 prompt
                 past = None
             否则:
                 past = unflatten(state)                # 从状态里取回 KV
                 input_ids = last_predictions.unsqueeze(1)  # 只喂上一个 token
                 若有 attention_mask：尾部补一列 1
             out = forward(input_ids, use_cache=True, last_logits_only=True,
                           past_key_values=past, ...)
             return log_softmax(out.logits[:, -1]),  flatten(out.attn_key_values) + mask/bias
    4. with torch.no_grad():
           token_ids, scores = bs.search(全零初始 preds, {"input_ids": ...}, step)
    5. return OLMoGenerateOutput(token_ids, scores)
```

一个容易忽略的细节：**「是不是第一步」不是靠 beam search 告诉 `step`，而是靠闭包里一个 `nonlocal tokens_generated` 计数器自己记**。beam search 对 `step` 的调用约定是「首步 `group_size = batch_size`，其后 `group_size = batch_size × beam_size`」，但 `step` 并不依赖这个约定判断阶段——首步之所以特殊，是因为此时状态里还没有任何 KV，只能喂完整 prompt。

#### 4.1.3 源码精读

**① 方法签名与默认值**（[olmo/model.py:1603-1615](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1603-L1615)）：`generate` 的参数表几乎就是 `BeamSearch.__init__` 的参数表——`max_steps`、`beam_size`、`per_node_beam_size`、`sampler`、`min_steps`、`final_sequence_scorer`、`constraints` 一一对应。docstring（[olmo/model.py:1617-1629](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1617-L1629)）明确写着：默认 `beam_size=1` 即贪心解码；`attention_bias` 需要形状 `(batch, 1, seq_len + tokens_to_generate, seq_len + tokens_to_generate)`。

**② 构造 `BeamSearch`**（[olmo/model.py:1630-1639](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1630-L1639)）：`end_index` 取 `self.config.eos_token_id`；`per_node_beam_size=None` 传入后由 `BeamSearch.__init__` 兜底为 `beam_size`（[olmo/beam_search.py:715](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L715)）。四个可选组件（`sampler`、`final_sequence_scorer`、`constraints`）传 `None` 时，`BeamSearch.__init__` 分别落入默认的 `DeterministicSampler`、`SequenceLogProbabilityScorer`、空列表（[olmo/beam_search.py:716-719](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L716-L719)）——u7-l1 已读过这些默认值。

**③ 输入校验**（[olmo/model.py:1641-1653](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1641-L1653)）：除了常规形状断言，这里有一条重要约束——`attention_bias` 的第 2、3 维必须满足：

```text
seq_len + max_steps ≤ bias.shape[2] == bias.shape[3] ≤ config.max_sequence_length
```

原因：`step` 里的增量步 **不会扩张 bias**（bias 从状态原样取出），所以 bias 必须一次性覆盖「prompt + 全部将要生成的 token」。`forward` 每步会把它裁剪到当前实际长度（见 4.2.3 的 ⑤）。

**④ 初始状态与搜索调用**（[olmo/model.py:1716-1723](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1716-L1723)）：

```python
initial_preds = input_ids.new_zeros((batch_size,))  # This is arbitrary, we won't use this.
state: dict[str, torch.Tensor] = {"input_ids": input_ids}
if attention_mask is not None:
    state["attention_mask"] = attention_mask
if attention_bias is not None:
    state["attention_bias"] = attention_bias
with torch.no_grad():
    token_ids, scores = beam_search.search(initial_preds, state, step)
```

三个值得注意的点：

- `initial_preds` 全是 0 且注释明说「不会用到」——因为首步 `step` 读的是 `state["input_ids"]`，`last_predictions` 被忽略。beam search 只是形式上需要一个起点。
- `attention_mask` / `attention_bias` 一旦传入就 **立即进入状态字典**，从此它们的载体不再是 `generate` 的局部变量，而是随束流动的 state——4.2 会解释为什么必须这样。
- 整个搜索包在 `torch.no_grad()` 里，生成不需要梯度。

**⑤ 输出容器**（[olmo/model.py:1725-1728](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1725-L1728) 与 [olmo/model.py:998-1008](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L998-L1008)）：`OLMoGenerateOutput` 是 `NamedTuple`，两个字段：

- `token_ids`：形状 `(batch_size, beam_size, 步数)`，**不含原始 prompt**，且步数可能小于 `max_steps`——若所有束都提前命中 EOS，`BeamSearch._search` 的主循环会 break（[olmo/beam_search.py:910-913](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L910-L913)），已结束的束后续位置恒为 EOS。
- `scores`：形状 `(batch_size, beam_size)`，且 `_search` 返回前已按分数降序排序（[olmo/beam_search.py:1038-1043](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L1038-L1043)），**第 0 束永远是当前打分规则下的最优序列**。

**⑥ 官方测试如何用 generate**（[tests/model_test.py:393-440](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/model_test.py#L393-L440)）：`test_generate` 用两条不同长度的 prompt 组批，断言「单条生成」与「组批生成」在 beam 0 上的分数一致。注意它的两个前提注释（[tests/model_test.py:403-407](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/model_test.py#L403-L407)）：

```python
# Should always pad left when generating.
train_config.data.pad_direction = PaddingDirection.left
# We also need to use a relative positional embedding so that
# the padding doesn't affect the results.
train_config.model.alibi = True
```

组批必然带来填充；**左填充**让真实 token 靠右、新生 token 紧接其后，注意力偏置在处理「pad 位置不可见」时更自然。但即便左填充，**学习式位置嵌入（wpe）下 pad 仍会改变位置编号**，所以该测试切到 ALiBi 这种相对位置编码才敢断言一致。这对实战的启示是：用 OLMo 做批量生成时，若模型用 wpe，批内填充会影响结果；用 RoPE/ALiBi 则不受影响。

#### 4.1.4 代码实践

**实践目标**：亲手调用 `model.generate`，观察 `beam_size=1`（贪心）与 `beam_size=4` 在同一段提示词下的输出差异，验证「束更宽 → 最优分数不更差」这一 beam search 的理论性质。

**操作步骤**：在仓库根目录保存以下脚本（示例代码）并运行，只需要 CPU：

```python
# practice_generate_beam.py（示例代码）
import torch
from olmo.model import OLMo
from olmo.tokenizer import Tokenizer

# 1. 加载仓库自带的迷你已训练模型（32 维、1 层、1 头，词表 50257）
model = OLMo.from_checkpoint("test_fixtures/test-olmo-model", device="cpu")
tokenizer = Tokenizer.from_checkpoint("test_fixtures/test-olmo-model")

# 2. 构造提示词；不加 EOS，避免提示词本身携带终止符
prompt_ids = tokenizer.encode("My name is OLMo and ", add_special_tokens=False)
input_ids = torch.tensor(prompt_ids).unsqueeze(0)
print("prompt token ids:", prompt_ids)

# 3. beam_size=1（贪心）与 beam_size=4 对比
for beam_size in (1, 4):
    out = model.generate(input_ids, beam_size=beam_size, max_steps=10)
    print(f"\n=== beam_size={beam_size} ===")
    print("token_ids 形状:", tuple(out.token_ids.shape))
    for beam_idx in range(beam_size):
        seq = out.token_ids[0, beam_idx].tolist()
        score = out.scores[0, beam_idx].item()
        print(f"beam {beam_idx}: score={score:.4f} text={tokenizer.decode(seq)!r}")
```

**需要观察的现象**：

1. `token_ids` 形状分别为 `(1, 1, 10)` 与 `(1, 4, 10)`（若生成提前命中 EOS，末维会短于 10）。
2. `beam_size=4` 时，`scores[0]` 从 beam 0 到 beam 3 **单调不增**（返回前已降序排序）。
3. `beam_size=4` 的 beam 0 分数应当 **大于等于** `beam_size=1` 的分数——搜索空间变宽不可能丢掉贪心本来就保留的路径。
4. `token_ids` 不包含 prompt 本身；`decode` 出来的只是新生成部分。

**预期结果**：形状与排序性质如上成立；具体生成什么文本取决于该迷你模型的权重（它只被训练了很短时间，产出的多半是流畅度很低的字符串），**具体文本待本地验证**。

#### 4.1.5 小练习与答案

**练习 1**：`generate` 里 `initial_preds` 全是 0，beam search 为什么不会把 token 0 当成「上一步的预测」生成出错误序列？

**参考答案**：因为 beam search 首步调用 `step(start_predictions, start_state, 0)` 时，`step` 内部走的是 `tokens_generated == 0` 分支，`input_ids` 取自 `state["input_ids"]`（即 prompt），`last_predictions` 参数被完全忽略；源码注释也明确标注「This is arbitrary, we won't use this」（[olmo/model.py:1716](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1716)）。真正进入候选池的第一个 token 是首步 `log_softmax` 后由采样器选出的。

**练习 2**：把 `max_steps` 从 10 改成 20，`attention_bias=None` 时程序能正常跑吗？如果调用方传入了 `attention_bias` 呢？

**参考答案**：不传 `attention_bias` 时能正常跑——`step` 每步从状态里取出 `attention_bias` 为 `None`，`forward` 会按需自建 causal 偏置。但若调用方传入了 `attention_bias`，其第 2/3 维必须 ≥ `seq_len + max_steps`（[olmo/model.py:1648-1653](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1648-L1653) 的断言），否则 `assert` 失败。这就是「bias 一次性预留生成空间」约定的执行点。

**练习 3**：`OLMoGenerateOutput.token_ids` 的最后一个维度什么时候会小于 `max_steps`？

**参考答案**：当所有束都在某一步生成了 EOS 时，`BeamSearch._search` 的主循环检测到 `(last_predictions == self._end_index).all()` 就 break（[olmo/beam_search.py:910-913](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L910-L913)）；此后 `predictions` 列表不再增长，`token_ids` 末维等于实际生成的步数。另外，单束（beam_size=1）提前 EOS 时 `_search` 也有一个直接返回的分支（[olmo/beam_search.py:877-883](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L877-L883)）。

### 4.2 状态扁平化：KV Cache 如何随束复制与重排

#### 4.2.1 概念说明

beam search 每一步都可能 **淘汰一些束、让幸存束「认领」被淘汰束的前缀**——即束重组。重组意味着：束 `b` 的全部「随身状态」要被替换成它的祖先束 `backpointer[b]` 的状态。对语言模型来说，随身状态就是 KV Cache：束 `b` 换了前缀，它缓存的 K/V 必须整体换成新前缀的 K/V，否则后续 token 的注意力会算在错误的历史上。

这里出现一个工程矛盾：

- `forward` 返回的 KV Cache 是 `List[Tuple[Tensor, Tensor]]`——Python 嵌套结构，每层一对 `(k, v)`；
- `BeamSearch` 的状态重排逻辑（`_update_state`）是 **格式无关** 的：它对状态字典里每个值执行同一种「reshape → gather → reshape」，要求每个值都是第 0 维为 `group_size` 的张量。

嵌套的 `List[Tuple]` 无法被这种通用逻辑处理。解法就是 **扁平化**：把每层的 `k`、`v` 拆出来，以 `past_key_0`、`past_value_0`、`past_key_1`、`past_value_1`、…为键放进扁平字典。这样 KV Cache 就变成了「普通张量状态」，beam search 的复制扩张与 gather 重排对它 **自动生效**，`BeamSearch` 无需任何模型知识。

一句话概括本模块：

> **状态扁平化不是性能优化，而是让 KV Cache 满足 beam search 状态契约的必要变换；契约一旦满足，束重组、束复制全部由格式无关的 gather 完成。**

#### 4.2.2 核心流程

完整的状态生命周期分四个阶段（设 `B` 为批大小、`K` 为 beam_size、`L` 为 prompt 长度、`N` 为层数）：

```text
阶段 0：初始
    state = {"input_ids": (B, L), "attention_mask"?: (B, L), "attention_bias"?: (B,1,S,S)}
    其中 S ≥ L + max_steps

阶段 1：首步（prefill，group_size = B）
    step 执行：喂整段 prompt，past=None
    返回新 state = {"past_key_i": (B, H_kv, L, D), "past_value_i": (B, H_kv, L, D), ...全部 N 层...
                   "attention_mask"?: (B, L), "attention_bias"?: (B,1,S,S)}
    注意：input_ids 键从此消失（新 state 是重建的 dict，不再包含它）

阶段 2：束扩张（sample_beams 之后）
    _update_initial_state：每个张量 (B, ...) → (B*K, ...)
    即：prompt 的 KV Cache 被复制 K 份，每束一份相同副本

阶段 3：循环内每步（group_size = B*K）
    step 执行：unflatten(state) → past；
              input_ids = 上一个 token (B*K, 1)；
              attention_mask 尾部补 1 → (B*K, L+t)
    forward(use_cache=True, past_key_values=past, last_logits_only=True)
    返回 log_probs (B*K, V) 与新 state（每束携带自己的 KV）
    sample_nodes → sample_beams → 得到 backpointer (B, K)
    _update_state：按 backpointer 对 state 里每个张量 gather 重排
```

**backpointer 的计算**（[olmo/beam_search.py:998-1004](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L998-L1004)）：候选按 `(束, 节点候选)` 的顺序排布成 `(B, K × per_node)` 的矩阵，束 `b` 的第 `j` 个候选位于列 `b × per_node + j`。因此对胜出的列索引做整除：

\[ b_{\text{ancestor}} = \lfloor \text{restricted\_beam\_indices} / \text{per\_node\_beam\_size} \rfloor \]

就得到该候选来自哪个祖先束。源码用 `torch.divide(..., rounding_mode="trunc")`（LongTensor 整除）。

**gather 重排**（[olmo/beam_search.py:1062-1078](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L1062-L1078)）：对每个状态张量 `s (B*K, *)`：

```text
s.reshape(B, K, *)  →  gather(维度1, backpointer 扩展到 (B, K, *))  →  reshape(B*K, *)
```

即「束 `b` 的新状态 = 祖先束 `backpointer[b]` 的旧状态」。对 `past_key_i` 来说，后三个维度 `(H_kv, past_len, D)` 完全不受影响——重排对张量内容一无所知，这正是契约的威力。

**增量解码为什么正确**：`forward` 用 `past_length = past_key_values[0][0].size(-2)`（[olmo/model.py:1305-1308](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1305-L1308)）推断历史长度，位置编码从 `past_length` 起算（[olmo/model.py:1327](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1327)），注意力偏置覆盖 `past_length + seq_len`。所以每步只喂一个新 token，位置、掩码、注意力范围都自动正确。复杂度对比：

\[ \text{无缓存每步} = O(T^2 \cdot d), \qquad \text{增量每步} = O(T \cdot d) \]

生成 `max_steps` 个 token 的总注意力计算量从三次方级降到二次方级。

#### 4.2.3 源码精读

**① flatten / unflatten 闭包**（[olmo/model.py:1657-1674](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1657-L1674)）：

```python
def flatten_past_key_values(past_key_values):
    out = {}
    for i, (key, value) in enumerate(past_key_values):
        out[f"past_key_{i}"] = key
        out[f"past_value_{i}"] = value
    return out

def unflatten_past_key_values(past_key_values):
    out = []
    for i in range(self.config.n_layers):
        past_key = past_key_values[f"past_key_{i}"]
        past_value = past_key_values[f"past_value_{i}"]
        out.append((past_key, past_value))
    return out
```

注意不对称性：`unflatten` 按层号 `0..n_layers-1` 主动取键，`flatten` 按实际列表枚举。两者是纯字典↔列表的互逆变换，不涉及任何计算。

**② step 闭包**（[olmo/model.py:1676-1714](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1676-L1714)），逐段看：

前两行取状态（[olmo/model.py:1681-1682](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1681-L1682)）：

```python
attention_mask = state.get("attention_mask")
attention_bias = state.get("attention_bias")
```

这是 Python 作用域的一个教学点：这两个赋值让 `step` 内的 `attention_mask` / `attention_bias` 成为 **局部变量**，遮蔽了外层 `generate` 的同名参数。`step` 从此不使用 `generate` 的入参，每步只从 `state` 取。为什么必须这样？因为 beam search 会对 state 做 expand / gather——mask 只有待在 state 里，才能跟着每条束走（束重组后每条束的 mask 长度必须与自己的 KV 长度一致）。

条件分支（[olmo/model.py:1684-1692](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1684-L1692)）：

```python
if tokens_generated > 0:
    past_key_values = unflatten_past_key_values(state)
    input_ids = last_predictions.unsqueeze(1)
    if attention_mask is not None:
        group_size = input_ids.shape[0]
        attention_mask = torch.cat(
            (attention_mask, attention_mask.new_ones((group_size, 1))), dim=-1
        )
else:
    past_key_values = None
    input_ids = state["input_ids"]
```

三个动作：

- **增量分支只喂一个 token**：`last_predictions` 形状 `(group_size,)`，`unsqueeze(1)` 变 `(group_size, 1)`——序列长度为 1 的输入。
- **attention_mask 逐步补 1**：新生 token 永远有效，所以每步在 mask 尾部 `cat` 一列 1，使其长度追上 KV 长度。
- **首步喂整段 prompt**：`past_key_values=None`，让 `forward` 从零开始建缓存。

计数器自增后调用前向（[olmo/model.py:1694-1704](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1694-L1704)）：

```python
output = self(
    input_ids,
    attention_mask=attention_mask,
    attention_bias=attention_bias,
    past_key_values=past_key_values,
    use_cache=True,
    last_logits_only=True,
)
log_probs = F.log_softmax(output.logits[:, -1, :], dim=-1)
```

三个 KV Cache 开关全部打开（u3-l6 讲过分工）：`use_cache=True` 让每层返回拼接后的 `(k, v)`；`past_key_values` 喂入历史；`last_logits_only=True` 在 `ln_f` 之前把隐状态裁到只剩最后位置（[olmo/model.py:1441-1443](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1441-L1443)），避免对不关心的位置做 `d_model × vocab_size` 的大矩阵投影。`[:, -1, :]` 在增量步取的是唯一位置，在首步取的是 prompt 末位。

新状态的构建（[olmo/model.py:1707-1712](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1707-L1712)）：

```python
state = flatten_past_key_values(output.attn_key_values)
if attention_mask is not None:
    state["attention_mask"] = attention_mask
if attention_bias is not None:
    state["attention_bias"] = attention_bias
```

注意 `state = flatten(...)` 是 **整体替换**：首步之后，`input_ids` 键就此消失——新字典只含 KV、mask、bias。这解释了为什么阶段 1 之后 state 里不再有 `input_ids`：prompt 的信息已经全部「物化」进了 KV Cache，原始 token 序列不再需要。

**③ beam search 侧的两种状态变换**：

`_update_initial_state`（[olmo/beam_search.py:1047-1060](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L1047-L1060)）：对每个状态张量做 `(B, *) → unsqueeze → expand(B, K, *) → reshape(B*K, *)`，把 prompt 的 KV Cache 复制 K 份。调用点在首步采样之后（[olmo/beam_search.py:900-901](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L900-L901)）——先选出 K 条初始候选，再让每条候选各携带一份完整副本。

`_update_state`（[olmo/beam_search.py:1062-1078](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L1062-L1078)）：按 4.2.2 的公式 gather 重排，调用点在每步束重组之后（[olmo/beam_search.py:1006-1008](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L1006-L1008)）。逐字读一遍你会发现它对 `state` 里 **每个键** 一视同仁——`past_key_3` 和 `attention_mask` 用的是同一段代码。这就是「扁平化换来了通用重排」的直接证据。

**④ forward 侧的配套**（支撑增量步正确性的三处）：

- `past_length` 的推断（[olmo/model.py:1301-1308](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1301-L1308)）：校验层数匹配后，用第 0 层 key 的长度推断历史长度——`step` 不需要显式告诉模型「现在是第几步」。
- **有 KV Cache 时必须显式初始化注意力偏置**（[olmo/model.py:1342-1357](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1342-L1357)）：偏置初始化的条件里专门列了 `or past_key_values is not None`，源码注释（[olmo/model.py:1347-1349](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1347-L1349)）解释了原因：否则 `F.scaled_dot_product_attention()` 在增量模式下算不出正确的分数——这是 u3-l6 讲过的正确性需求，在增量解码场景再次生效。随后按 `mask_len = past + seq_len` 把偏置裁剪到当前实际长度（[olmo/model.py:1362-1368](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1362-L1368)）——这解释了为什么 `generate` 可以传一个「预留了 max_steps 空间」的大 bias 而不会越界。
- `last_logits_only` 的裁剪位置（[olmo/model.py:1441-1443](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1441-L1443)）：在 `ln_f` **之前**裁剪，再过归一化与输出投影（[olmo/model.py:1452-1457](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1452-L1457)），省掉的是对多余位置的整段 `d_model × vocab_size` 投影。

#### 4.2.4 代码实践

**实践目标**：验证「KV Cache 增量解码」与「每步全量重算」两条路径产生 **相同的贪心序列**——这是对 4.2 全部机制（past_length 推断、mask 扩展、偏置裁剪）正确性的端到端检验。

**操作步骤**（示例代码）：

```python
# practice_kv_equivalence.py（示例代码）
import torch
from olmo.model import OLMo
from olmo.tokenizer import Tokenizer

model = OLMo.from_checkpoint("test_fixtures/test-olmo-model", device="cpu")
tokenizer = Tokenizer.from_checkpoint("test_fixtures/test-olmo-model")
eos_id = model.config.eos_token_id

prompt_ids = tokenizer.encode("My name is OLMo and ", add_special_tokens=False)
n_steps = 10

# 路径 A：不用 KV Cache，每步喂整段序列，手动贪心
tokens = list(prompt_ids)
with torch.no_grad():
    for _ in range(n_steps):
        ids = torch.tensor(tokens).unsqueeze(0)
        logits = model(ids).logits[:, -1, :]        # 取最后一个位置
        next_id = int(logits.argmax(dim=-1))
        tokens.append(next_id)
path_a = tokens[len(prompt_ids):]

# 路径 B：model.generate（内部走 KV Cache 增量路径），beam_size=1 即贪心
out = model.generate(torch.tensor(prompt_ids).unsqueeze(0), beam_size=1, max_steps=n_steps)
path_b = out.token_ids[0, 0].tolist()

print("路径 A（全量重算）:", path_a)
print("路径 B（KV 增量） :", path_b)
print("两条路径一致:", path_a == path_b)
```

**需要观察的现象**：两条路径的 token 序列应当逐位一致（`beam_size=1` 时 `DeterministicSampler.topk(1)` 与 `argmax` 等价）。

**预期结果**：一致（待本地验证）。若不一致，优先排查两点：(1) 序列里是否提前出现了 `eos_id`（=50256）——beam search 在所有束命中 EOS 后提前停止，而路径 A 会继续把 EOS 喂回模型解码，产生分叉；(2) 是否有并列的 top-1 logits 导致 `argmax` 与 `topk` 在浮点边界上选了不同 token（极少见）。

#### 4.2.5 小练习与答案

**练习 1**：如果 `generate` 不做扁平化，直接把 `output.attn_key_values`（`List[Tuple[Tensor, Tensor]]`）塞进 `state` 会发生什么？

**参考答案**：`BeamSearch._update_state` / `_update_initial_state` 会对 state 里每个值调用 `.size()`、`reshape`、`gather`（[olmo/beam_search.py:1065-1077](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L1065-L1077)）。`List[Tuple]` 没有 `.size()`，会直接抛 `AttributeError`。更本质地说：beam search 的重排逻辑之所以能格式无关，是因为它假设「状态张量的第 0 维就是束维度」；嵌套结构破坏了这个假设。扁平化把每层一对 `(k, v)` 变成两个以 `past_key_i` / `past_value_i` 为键的张量，契约即满足。

**练习 2**：束重组之后，束 `b` 的 `past_key_i` 内容来自哪里？用一句话说出对应的代码行为。

**参考答案**：来自它的祖先束——`_update_state` 把状态 reshape 成 `(B, K, *)` 后在束维度上按 `backpointer` 做 `gather`，使「束 `b` 的新状态 = 祖先束 `backpointer[b] = restricted_beam_indices[b] // per_node_beam_size` 的旧状态」（[olmo/beam_search.py:1062-1078](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L1062-L1078) 与 [olmo/beam_search.py:1003](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L1003)）。这就是「束 `b` 认领了新前缀」在张量层面的实现。

**练习 3**：`step` 里增量步给 `attention_mask` 尾部补 1，那 `attention_bias` 为什么不用补？

**参考答案**：两者的预留策略不同。`attention_bias` 在 `generate` 入口就被要求覆盖 `seq_len + max_steps`（[olmo/model.py:1648-1653](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1648-L1653)），是一块提前画好的「大画布」，`forward` 每步用 `attention_bias[:, :, :mask_len, :mask_len]` 裁剪到实际长度（[olmo/model.py:1363-1368](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1363-L1368)）；而 `attention_mask` 是逐 token 的有效位向量，长度必须等于「历史 + 当前」的 token 数，只能每步 `cat` 一列 1 来增长（[olmo/model.py:1687-1689](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1687-L1689)）。

### 4.3 采样策略：用 Sampler 改变生成行为

#### 4.3.1 概念说明

`generate` 的 `sampler` 参数原样透传给 `BeamSearch`（[olmo/model.py:1630-1639](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1630-L1639)）。u7-l1 已讲过两级采样，本模块把它落到 `generate` 的调用现场：

- **节点级** `sample_nodes`：对每条束的 log 分布选 `per_node_beam_size` 个候选——决定「哪些 token 有资格进入比赛」；
- **束级** `sample_beams`：从 `beam_size × per_node_beam_size` 个候选中选 `beam_size` 条幸存束——决定「谁留下」。

关键结论（承接 u7-l1，但从 `generate` 视角重述）：**采样器只改变候选的选择方式，不改变记分与回溯规则**。无论采样多随机，幸存束的累计分数永远是「真实 log 概率的累加」（[olmo/beam_search.py:962-969](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L962-L969)），所以 `scores` 仍可比较、序列回溯仍正确。

各采样器在 `generate` 中的效果：

| sampler | 节点级 | 束级 | 在 `generate` 中的行为 |
| --- | --- | --- | --- |
| `DeterministicSampler`（默认） | topk | topk | 确定性；`beam_size=1` 即严格贪心 |
| `MultinomialSampler` | 按概率多项式采样 | topk（基类默认） | 每步随机挑候选；温度可调锐度 |
| `TopKSampler` | top-k 内重归一化后采样 | topk | 候选限制在 k 个最高概率 token 内 |
| `TopPSampler` | 累计概率 ≥ p 的最小集合内采样 | topk | 候选限制在核采样（nucleus）集合内 |
| `GumbelSampler` | Gumbel-Top-K | Gumbel-Top-K | 两级都随机（随机束搜索） |

注意表里只有 `GumbelSampler` 覆写了束级——其余采样器的 `sample_beams` 都落在基类的确定性 topk（[olmo/beam_search.py:94-99](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L94-L99)）。

温度的数学含义：对 log 概率除以温度 \(T\) 再归一化，

\[ p_i(T) = \frac{\exp(\log p_i / T)}{\sum_j \exp(\log p_j / T)} \]

\(T < 1\) 分布更尖锐（趋向贪心），\(T > 1\) 更平坦（更多样）。

#### 4.3.2 核心流程

采样发生在 `_search` 的三个位置（u7-l1 已读过外围，这里只标出与 `generate` 相关的调用点）：

```text
首步：step() 得到 (B, V) 的 log probs
      → sampler.sample_beams(初始分布, beam_size)          [L875]
      → _update_initial_state(state, B)  # KV Cache 复制 K 份  [L900-901]

循环内每步：step() 得到 (B*K, V) 的 log probs
      → sampler.sample_nodes(分布, per_node_beam_size)      [L954]
      → 累加父束分数 → sampler.sample_beams(总分数, beam_size) [L987]
      → 算 backpointer → _update_state 重排 KV Cache          [L1003-1008]
```

对照上表能看清「随机性注入点」：`MultinomialSampler` 只在 `sample_nodes` 处掷骰子，幸存束仍由确定性 topk 从「随机挑出的候选」里决出。

#### 4.3.3 源码精读

**① 默认即贪心**：`BeamSearch.__init__` 中 `self.sampler = sampler or DeterministicSampler()`（[olmo/beam_search.py:716](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L716)）。`DeterministicSampler.sample_nodes` 就一行 `torch.topk`（[olmo/beam_search.py:108-113](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L108-L113)）。

**② `MultinomialSampler`**（[olmo/beam_search.py:116-145](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L116-L145)）：

```python
if self.temperature != 1.0:
    _probabilities = torch.nn.functional.softmax(log_probs / self.temperature, dim=-1)
else:
    _probabilities = log_probs.exp()
selected_indices = torch.multinomial(_probabilities, per_node_beam_size,
                                     replacement=self.with_replacement)
return torch.gather(log_probs, 1, selected_indices), selected_indices, state
```

两个细节：温度不为 1 时重算一遍 softmax（等价于上面 \(p_i(T)\) 公式）；返回的 **分数取自原始 `log_probs`**（`torch.gather`），不掺温度——温度只影响「选中谁」，不影响记分。这保证了 beam search 的累计分数始终是真实 log 概率之和。

**③ `TopPSampler`（核采样）**（[olmo/beam_search.py:205-288](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L205-L288)）：核心序列是「降序排序 → exp → 累计和 → 构造排除 mask → 被排除位置填 `dtype.min` → 对剩余重归一化 → `torch.multinomial`」（[olmo/beam_search.py:250-273](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L250-L273)）。两处防呆值得一提：

- 排除 mask 右移一位（[olmo/beam_search.py:261-263](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L261-L263)）：让「恰好首次使累计和越过 p」的那个 token 也保留，避免把概率质量切断在边界上；
- 无放回时强制保留前 `per_node_beam_size` 个（[olmo/beam_search.py:265-267](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L265-L267)）：保证候选数量够 `torch.multinomial` 无放回抽取。

**④ 采样随机性与 beam search 记分互不干扰的证据**：`sample_nodes` 返回后，`_search` 用 **原始 log probs**（而非温度调整后的概率）累加父束分数（[olmo/beam_search.py:958-969](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L958-L969)）。所以在 `generate` 的输出里，`MultinomialSampler` 产生的序列分数仍是标准的 log 概率之和，可与贪心的分数直接比较——这解释了实践 4.3.4 里「采样序列分数普遍低于贪心」的现象。

#### 4.3.4 代码实践

**实践目标**：对比 `MultinomialSampler`（不同温度）与 `TopPSampler(p=0.9)` 在 `generate` 中的行为，直观感受随机性与多样性。

**操作步骤**（示例代码）：

```python
# practice_samplers.py（示例代码）
import torch
from olmo.model import OLMo
from olmo.beam_search import MultinomialSampler, TopPSampler
from olmo.tokenizer import Tokenizer

model = OLMo.from_checkpoint("test_fixtures/test-olmo-model", device="cpu")
tokenizer = Tokenizer.from_checkpoint("test_fixtures/test-olmo-model")
prompt_ids = tokenizer.encode("My name is OLMo and ", add_special_tokens=False)
input_ids = torch.tensor(prompt_ids).unsqueeze(0)

configs = [
    ("贪心（默认）", None),
    ("Multinomial T=1.0", MultinomialSampler()),
    ("Multinomial T=1.5", MultinomialSampler(temperature=1.5)),
    ("TopP p=0.9", TopPSampler(p=0.9)),
]

for name, sampler in configs:
    print(f"\n=== {name} ===")
    for trial in range(3):
        torch.manual_seed(trial)  # 每个试验固定不同种子
        out = model.generate(input_ids, beam_size=1, max_steps=10, sampler=sampler)
        seq = out.token_ids[0, 0].tolist()
        print(f"  trial {trial}: score={out.scores[0, 0].item():.4f} "
              f"text={tokenizer.decode(seq)!r}")
```

**需要观察的现象**：

1. 贪心（默认）：三次 trial 输出完全相同——确定性。
2. `Multinomial T=1.0`：三次 trial 输出互不相同——节点级采样注入了随机性。
3. `Multinomial T=1.5`：输出与 T=1.0 不同，且通常更「跳跃」（平坦分布下低概率 token 更易被选中）。
4. `TopP p=0.9`：同样随机，但候选被限制在累计概率 0.9 的核集合内，长尾 token 基本不会出现。
5. 各随机序列的 `score` 通常 **低于** 贪心的 score——因为贪心每步都取 log 概率最大的 token，其序列分数是该长度下分数的上界。

**预期结果**：以上 5 条性质成立；具体文本内容待本地验证（迷你模型只被短暂训练过，文本本身不追求流畅）。固定 `torch.manual_seed` 后结果可复现。

#### 4.3.5 小练习与答案

**练习 1**：为什么用 `MultinomialSampler` 时 `generate` 的输出仍是「可打分、可回溯」的 beam search 结果，而不是一堆无法比较的随机路径？

**参考答案**：因为采样器只介入 `sample_nodes` / `sample_beams` 的「选择」环节；`_search` 对被选中候选的记分永远取原始 log probs 累加（[olmo/beam_search.py:962-969](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L962-L969)），backpointer 与序列回溯也照常进行。随机性改变的只是「谁进入候选池」，比赛的记分规则没变，因此 `scores` 之间仍可比较。

**练习 2**：想生成「每条结果都彻底不同」的多个样本（如随机束搜索），应选哪个 sampler？它与 `MultinomialSampler` 的区别在哪一「级」？

**参考答案**：选 `GumbelSampler`。区别在束级：`MultinomialSampler` 只覆写节点级 `sample_nodes`，束级仍用基类的确定性 topk（[olmo/beam_search.py:94-99](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L94-L99)）；`GumbelSampler` 连束级 `sample_beams` 也用 Gumbel-Top-K 随机化，使幸存束本身也是随机抽出的。

**练习 3**：`TopPSampler` 的排除 mask 为什么要向右移一位（保留首次越过 p 的那个 token）？

**参考答案**：若不右移，恰好使累计概率首次达到/超过 p 的那个 token 会被排除，导致入选集合的概率和略小于 p、且可能把概率较大的边界 token 错误丢弃。右移一位（[olmo/beam_search.py:261-263](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L261-L263)）保证入选集合是「累计概率 ≥ p 的最小前缀」——正是核采样的定义。

## 5. 综合实践

把本讲三个模块串成一个 **「生成行为实验报告」**。任务：写一个脚本，对同一段提示词产出下面这张表，并回答三个问题。

```text
| 配置                        | beam0 score | beam1 score | 与贪心序列是否相同 |
| --------------------------- | ----------- | ----------- | ------------------ |
| beam=1 贪心                 |             |      —      |        （基准）     |
| beam=4                       |             |             |         —          |
| beam=1 Multinomial(T=1.0)   |             |      —      |                    |
| beam=1 Multinomial(T=1.5)   |             |      —      |                    |
| beam=1 TopP(0.9)            |             |      —      |                    |
```

**操作要点**：

1. 复用 4.1.4 的模型加载代码；对每个配置固定 `torch.manual_seed(42)` 再调用，保证随机配置之间可公平比较。
2. 「与贪心序列是否相同」一列：把贪心的 `token_ids[0, 0]` 存下来，逐配置比较。
3. 对 `beam=4`，另取 `scores[0]` 检查从 beam 0 到 beam 3 是否单调不增。

**需要回答的三个问题**：

1. `beam=4` 的 beam 0 score 与贪心的 score 谁大？为什么这必须是 beam search 的性质（提示：beam 越宽，搜索空间包含窄 beam 的所有路径）。
2. 温度从 1.0 升到 1.5 后，三次运行（可用不同种子）生成序列的重合度是上升还是下降？用 4.3.1 的温度公式解释。
3. 综合本讲：`MultinomialSampler` + `beam_size=4` 时，随机性发生在哪一步、KV Cache 重排发生在哪一步？（答案应能分别指出 `sample_nodes` 与 `sample_beams` 之后的 `_update_state`。）

**预期结果**：表格中 beam=4 的 beam 0 score ≥ 贪心 score；随机配置多数与贪心序列不同且 score 更低；`scores[0]` 单调不增。具体数值待本地验证。

## 6. 本讲小结

- `OLMo.generate` 是模型与算法之间的 **适配器**：构造 `BeamSearch`（终止符取 `config.eos_token_id`）、校验形状、把一次带 KV Cache 的前向包装成 `step` 闭包、组装初始状态并触发搜索；默认 `beam_size=1` 即贪心解码。
- **状态扁平化** 是本讲的核心机制：`forward` 返回的 `List[Tuple[k, v]]` 必须拆成 `past_key_i / past_value_i` 扁平字典，才能满足 beam search「状态每个值第 0 维 = group_size」的契约；契约满足后，束复制（`_update_initial_state`）与束重组（`_update_state` 按 backpointer gather）对 KV Cache 全自动生效。
- **增量解码** 靠 `nonlocal tokens_generated` 区分首步与后续：首步喂整段 prompt，之后每步只喂上一个 token；`attention_mask` 每步补一列 1，`attention_bias` 则在入口一次性预留 `seq_len + max_steps`、由 `forward` 每步裁剪。
- 正确性由 `forward` 侧兜底：`past_length` 从 KV 推断位置起点；有 KV Cache 时必须显式初始化注意力偏置（否则 SDPA 算分错误）；`last_logits_only` 在 `ln_f` 前裁剪省掉无用的输出投影。
- **采样器只改候选选择，不改记分**：`MultinomialSampler` / `TopPSampler` 仅覆写节点级采样，束级仍是确定性 topk（Gumbel 例外）；幸存束的分数永远是原始 log 概率累加，因此随机序列的分数仍可与贪心直接比较。
- 输出 `OLMoGenerateOutput.token_ids` 形状 `(batch, beam, 步数)` 且不含 prompt，步数在提前命中 EOS 时可小于 `max_steps`；`scores` 已降序排序，beam 0 恒为最优。

## 7. 下一步学习建议

- **下一讲 u7-l3（HuggingFace 集成）**：`OLMoForCausalLM` 是另一条生成路线——把 OLMo 包装进 transformers 生态后，生成走的是 HuggingFace 自己的 `GenerationMixin`（含 sampling、beam search 等一整套策略）。学完本讲再对比 HF 的 `generate`，能看清「KV Cache + 搜索循环」这件事的两套工程实现。
- **回读测试**：[tests/model_test.py:393-440](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/model_test.py#L393-L440) 的 `test_generate` 断言「单条生成与组批生成分数一致」，其左填充 + ALiBi 的前提注释值得再想一遍：如果换成 RoPE 模型（如 OLMo-2 官方配置，`rope_theta=500000`），这个测试还需要 ALiBi 吗？
- **延伸阅读**：`RepeatedNGramBlockingConstraint`（[olmo/beam_search.py:593](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L593)）可通过 `generate(constraints=[...])` 直接启用，用来抑制复读；结合 `min_steps` 参数可以强制生成不早停——动手试一次即可巩固本讲的采样与终止机制。
