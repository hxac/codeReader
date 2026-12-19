# OLMo.forward 全流程与 KV Cache

## 1. 本讲目标

学完本讲，你应该能够：

1. 完整走读 `OLMo.forward` 的执行路径：嵌入 → 位置信息 → attention mask/bias 合并与 `-inf` 治理 → 逐 block 计算 → `ln_f` → logits，并能说出每一步的张量形状变化。
2. 理解 `attention_mask`（填充掩码）如何被转换成「加法注意力偏置」，以及为什么两个 `dtype.min` 相加会产生 `-inf`、`ensure_finite_` 又如何兜底。
3. 掌握三个推理加速开关：`use_cache`（返回每层 K/V）、`past_key_values`（复用历史 K/V）、`last_logits_only`（只算最后一个 token 的 logits），理解 KV Cache 为什么能把自回归生成从「每步重算整段」变成「每步只算一个 token」。
4. 理解 `ActivationCheckpointingStrategy` 如何按层号选择性激活检查点（activation checkpointing），以及 `fine_grained` 与整层检查点两种机制的差异。

## 2. 前置知识

本讲是单元 3 的收官，假设你已读完 u3-l1～u3-l5（模型骨架、归一化、位置编码、注意力、block 形态）。先把几个本讲反复用到的概念用通俗语言过一遍：

- **logits**：模型最后一层输出的、未经 softmax 归一化的「下一 token 打分」，形状通常是 `(batch, seq_len, vocab_size)`。取最后一行做 argmax 就得到下一个 token，这就是「自回归生成」。
- **加法注意力偏置（additive attention bias）**：在 softmax 之前往注意力分数上加一个矩阵。把「禁止注意」的位置加一个很大的负数（如 `-3.4e38`），softmax 之后该位置概率就变成 0。因果掩码（下三角）、填充掩码都是这样实现的。
- **`dtype.min` 与 `-inf` 的区别**：`torch.finfo(torch.float32).min` 是 float32 能表示的有限最小值（约 `-3.4e38`），它加上有限数仍是有限数；而真正的 `-inf` 参与运算容易产生 `inf - inf = NaN`。本讲会看到 OLMo 处处刻意「用 `dtype.min` 而不用 `-inf`」，并在两数相加意外产生 `-inf` 时用 `ensure_finite_` 修回来。
- **KV Cache（键值缓存）**：自注意力里每个 token 的 Key/Value 只依赖它自己及之前的 token，与「后面来了什么」无关。生成第 t+1 个 token 时，前 t 个 token 的 K/V 与上一步完全相同——不缓存就白白重算一遍。缓存后每步只需前向 1 个新 token。
- **激活检查点（activation checkpointing）**：训练时显存大头是各层中间激活。检查点技术在前向时不保存被标记层的中间结果，反向需要时再重算一遍，用「重算时间」换「显存空间」。

一个贯穿本讲的直觉：**`forward` 是模型唯一入口，训练与推理只是同一个流程的两种用法**——训练时一次喂整段序列、不需要缓存；推理生成时逐 token 增量喂、必须缓存。

## 3. 本讲源码地图

| 文件 | 作用 | 本讲关注点 |
| --- | --- | --- |
| `olmo/model.py` | 模型全部实现 | `OLMo.forward`（L1253-1465）、`OLMoBlock.attention` 的 KV 拼接（L588-654）、激活检查点工具（L78-105）、`OLMo.generate`（L1603-1728） |
| `olmo/torch_util.py` | 通用 torch 工具 | `ensure_finite_`（L81-89）、`get_cumulative_document_lengths`（L150-160） |
| `olmo/config.py` | 全部配置 dataclass | `ActivationCheckpointingStrategy` 枚举（L905-944）、`TrainConfig.activation_checkpointing` 字段（L1294-1296） |
| `scripts/train.py` | 训练入口 | 把配置中的激活检查点策略接给模型（L152） |
| `tests/model_test.py` | 模型测试 | 官方的 KV Cache 等价性测试（L163-199） |
| `conftest.py` | pytest 夹具 | 测试用小模型配置（L43-54） |

## 4. 核心概念与源码讲解

### 4.1 forward 主流程：从 token id 到 logits

#### 4.1.1 概念说明

`OLMo.forward` 是模型的唯一前向入口，输入 token id 矩阵，输出 `OLMoOutput`（一个 NamedTuple，含 `logits`、`attn_key_values`、`hidden_states` 三个字段）。它要完成四件事：

1. 把离散的 token id 变成连续向量（嵌入），并注入位置信息；
2. 把调用方给的两类「掩码输入」——`attention_mask`（哪些位置是填充）和 `attention_bias`（因果/自定义偏置）——统一加工成 block 层能直接消费的一个浮点加法偏置张量；
3. 逐层执行 transformer block（本讲的视角是「循环怎么组织」，block 内部已在 u3-l4/l5 讲透）；
4. 末端归一化 + 投影到词表，得到 logits。

`forward` 的签名有 10 个参数，其中 5 个是本讲的三个模块共享的「开关」：

[olmo/model.py:L1253-L1265](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1253-L1265) —— `forward` 的完整签名：`input_ids`、`input_embeddings`（可跳过嵌入查表，HF 集成会用）、`attention_mask`、`attention_bias`、`past_key_values`、`use_cache`、`last_logits_only`、`output_hidden_states`、`doc_lens`/`max_doc_lens`（文档级掩码，u3-l4 已讲）。

[olmo/model.py:L980-L995](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L980-L995) —— 返回类型 `OLMoOutput` 的定义：`logits` 形状 `(batch, seq_len, vocab_size)`（注意 u3-l1 讲过，末维实际是 `embedding_size`）；`attn_key_values` 是「每层一个 `(k, v)` 元组」的列表，仅在 `use_cache=True` 时非 None；`hidden_states` 遵循 HuggingFace 惯例。

#### 4.1.2 核心流程

把 `forward` 的主干抽象成伪代码：

```text
输入: input_ids (B, T)
1. past_length = past_key_values 里的历史长度（无缓存则为 0）
2. x = wte(input_ids)                       # (B, T, d_model) 词嵌入
3. 若无 rope 且无 alibi: x += wpe(位置)     # 学习式位置嵌入
4. x = emb_drop(x)
5. 统一加工注意力偏置:
   mask → 加法偏置: (1 - mask) * dtype.min
   bias 缺失则取 causal 偏置(缓存), alibi 再叠加 alibi 偏置
   bool/int8 bias → float, 0 处填 dtype.min
   裁剪到窗口大小, 转 float
   有 mask 则 bias += mask, 若出现 -inf 用 ensure_finite_ 修复
6. for 每个 block:
   x, cache = block(x, attention_bias, layer_past, use_cache, ...)
   (可选: 该层启用激活检查点, 则用 checkpoint 包装这次调用)
7. 若 last_logits_only: x = x[:, -1, :]     # 先裁再算, 省 (T-1) 个位置的末端计算
8. x = ln_f(x)
9. logits = x @ wte.weight.T (weight tying) 或 ff_out(x)
10. return OLMoOutput(logits, attn_key_values, hidden_states)
```

关键形状：进入 block 前是 `(B, T, d_model)`；注意力偏置是 4 维 `(B或1, 1, key_len, key_len)`；logits 是 `(B, T 或 1, vocab_size)`。

#### 4.1.3 源码精读

**第一步：确定历史长度与取嵌入。**

[olmo/model.py:L1301-L1308](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1301-L1308) —— 若传入 `past_key_values`，先断言其长度等于层数，并从第 0 层缓存的 Key 上读出历史序列长度 `past_length`；没有缓存时 `past_length = 0`。这个值决定了新 token 的绝对位置从几号开始。

[olmo/model.py:L1316-L1334](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1316-L1334) —— 词嵌入查表（或直接采用调用方给的 `input_embeddings`）、可选的嵌入层归一化、位置嵌入加法、embedding dropout。注意位置嵌入的取值区间是 `arange(past_length, past_length + seq_len)`——增量解码时新 token 的位置编号会正确地从历史长度续起，这就是学习式位置嵌入也能配合 KV Cache 的原因。

**第二步：`attention_mask` → 加法偏置。**

[olmo/model.py:L1336-L1340](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1336-L1340) —— 把 `(B, T)` 的 0/1 掩码转成 `(B, 1, 1, T)` 的浮点加性偏置：

\[ b_{\text{mask}}(b, t) = (1 - m_{b,t}) \cdot d_{\min}, \quad d_{\min} = \text{finfo(float).min} \]

即 `1`（有效 token）映射为 0（不惩罚），`0`（填充）映射为 `dtype.min`（softmax 后概率为 0）。这个形状会自动广播到所有头、所有 query 位置。

**第三步：合并出唯一的 `attention_bias`，并治理 `-inf`。** 这是本模块最精细的一段：

[olmo/model.py:L1342-L1376](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1342-L1376) —— 进入合并分支的触发条件是四者任一成立：显式传了 `attention_bias`、传了 `attention_mask`、配置了 alibi、**或传了 `past_key_values`**。分支内依次做四件事：

1. `attention_bias` 缺失时，从 `BufferCache` 里取（或新建）causal 偏置；alibi 模型再叠加 alibi 偏置。缓存机制见 [olmo/model.py:L384-L393](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L384-L393) 的 `get_causal_attention_bias`——够长就复用，不够才重建，避免每次 forward 都分配矩阵。
2. 若传入的是 bool/int8 偏置，转成 float 并把 0 的位置填 `dtype.min`（L1358-1360），统一成「加法浮点偏置」语义。
3. 裁剪到当前窗口 `[:, :, :mask_len, :mask_len]` 并转 float（L1363-1368）：无掩码时窗口就是当前 `seq_len`；增量解码时窗口是 `past_length + seq_len`，正好覆盖「历史 + 新 token」。
4. 若有 `attention_mask`，把两者相加（L1371-1372）。**问题来了**：causal 偏置里被禁止的位置本来就是 `dtype.min`，填充位置再加上 mask 的 `dtype.min`，即 \( d_{\min} + d_{\min} = -\infty \)。源码注释明确指出 `F.scaled_dot_product_attention()` 遇到 `-inf` 并不会像你期望的那样工作，而可能产出 NaN——所以紧接着调用 `ensure_finite_` 把 `-inf` 修回 `dtype.min`。

[olmo/torch_util.py:L81-L89](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py#L81-L89) —— `ensure_finite_` 的实现：原地（`masked_fill_`）把等于 `-inf` 的元素替换为该 dtype 的最小有限值。就这么两行，却是因果掩码 + 填充掩码叠加场景下的 NaN 保险丝。

另一个值得注意的注释在 [olmo/model.py:L1347-L1350](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1347-L1350) —— 作者解释了为什么「有 KV Cache 时必须显式初始化注意力偏置」：否则 `F.scaled_dot_product_attention()` 在 key/value 缓存场景下会算错分数。这就是条件列表里那个看似多余的 `past_key_values is not None` 的由来——它是正确性需求，不只是优化。

[olmo/model.py:L108-L116](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L108-L116) —— `BufferCache` 的类注释顺便说明了为什么这些偏置不注册成 PyTorch buffer：FSDP 会跨进程同步 buffer，而偏置里的 `-inf` 在同步时的类型转换中可能变成 NaN（u3-l3 已提过，这里能看到原始注释）。

**第四步：逐 block 循环。**

[olmo/model.py:L1378-L1415](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1378-L1415) —— `block_group_size == 1` 时的标准循环：每个 block 拿到自己的 `layer_past`（`past_key_values[block_idx]`），若 `should_checkpoint_block` 判定该层要检查点，就用 `self._activation_checkpoint_fn` 包装这次调用（4.3 节展开），否则直接调用；`use_cache=True` 时把每层返回的 `cache` 逐个 `append` 进 `attn_key_values`。若 `output_hidden_states`，每轮循环开头把**进入该 block 之前**的隐状态存档（遵循 HF 惯例）。

[olmo/model.py:L1416-L1439](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1416-L1439) —— 分组模式（u3-l5 讲过 `block_group_size > 1`）下循环体换成遍历 `block_groups`，`layers_past` 按组切片传入，组内多层的缓存用 `extend` 摊平进 `attn_key_values`，保证最终结构仍是「每层一个 `(k, v)` 元组」。

**第五步：`ln_f` 与 logits。**

[olmo/model.py:L1441-L1465](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1441-L1465) —— 注意执行顺序：**先**按 `last_logits_only` 把序列裁到最后一个 token（`x[:, -1, :].unsqueeze(1)`），**再**做 `ln_f` 和词表投影。`weight_tying=True` 时用 `F.linear(x, wte.weight)` 复用嵌入矩阵做投影（u3-l1），否则走独立的 `ff_out`。这个顺序是 `last_logits_only` 省算力的根源：归一化与那步 `d_model × vocab_size` 的大矩阵乘只对 1 个 token 执行，而不是 T 个。最后打包成 `OLMoOutput` 返回。

#### 4.1.4 代码实践

**实践目标**：亲眼验证「`attention_mask` 的确把填充挡在了注意力之外」，并确认 `hidden_states` 的条数约定。

**操作步骤**（CPU 即可，标为示例代码）：

```python
# 示例代码
import torch
from olmo.config import ModelConfig, InitFnType
from olmo.model import OLMo

torch.manual_seed(1234)
cfg = ModelConfig(           # 尺寸参照 conftest.py 的 model_config 夹具
    vocab_size=512, eos_token_id=1, pad_token_id=1,
    d_model=64, n_heads=4, n_layers=3,
    max_sequence_length=64, rope=True, init_device="cpu",
    init_fn=InitFnType.normal,
)
model = OLMo(cfg).eval()     # 必须切 eval，关掉 dropout 才可比对

seq_a = torch.randint(2, 500, (1, 10))   # 长度 10
seq_b = torch.randint(2, 500, (1, 6))    # 长度 6
# 右填充成 (2, 10)：b 后面补 4 个 pad（id=1）
batch = torch.cat([seq_a, torch.cat([seq_b, torch.full((1, 4), 1)], dim=1)], dim=0)
mask = torch.tensor([[1]*10, [1]*6 + [0]*4])          # (2, 10)

with torch.inference_mode():
    out_masked = model(batch, attention_mask=mask, output_hidden_states=True)
    out_unmasked = model(batch)                       # 故意不给 mask
    # 对照：b 单独、无填充地前向
    out_b_alone = model(seq_b)

print("hidden_states 数量:", len(out_masked.hidden_states))   # 预期 4 = n_layers + 1
print("带 mask 时 b 与单独算的差距:",
      (out_masked.logits[1, :6] - out_b_alone.logits[0]).abs().max())
print("不带 mask 时 b 与单独算的差距:",
      (out_unmasked.logits[1, :6] - out_b_alone.logits[0]).abs().max())
```

**需要观察的现象**：

1. `hidden_states` 长度为 `n_layers + 1`（3 个 block 各存一个「进 block 前」的隐状态，外加最终 `ln_f` 之后的那个）。
2. 带 `attention_mask` 时，第二条序列的 logits 应与单独无填充前向一致（差距在浮点误差内）。
3. 不带 mask 时，填充 token 会真实参与注意力，第二条序列的 logits 与「单独算」出现明显数值差异。

**预期结果**：带 mask 的差距约为 0（`1e-6` 量级），不带 mask 的差距显著非零。这正是官方测试 [tests/model_test.py:L188-L199](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/model_test.py#L188-L199) 用 `torch.testing.assert_close` 断言的两件事（批内结果 == 逐条结果）。具体数值待本地验证。

#### 4.1.5 小练习与答案

**练习 1**：同时传入 bool 型 `attention_bias` 和 `attention_mask`，会发生什么？

**答案**：bool 偏置先被转成 float、0 的位置填 `dtype.min`（L1358-1360）；两数相加后原本「双重禁止」的位置变成 `dtype.min + dtype.min = -inf`，随即被 `ensure_finite_` 原地修回 `dtype.min`（L1371-1376）。最终语义是「任一来源禁止即禁止」，且全程无 `-inf` 进入 SDPA。

**练习 2**：`output_hidden_states=True` 时返回多少个隐状态？各是什么时刻的？

**答案**：`n_layers + 1` 个。前 `n_layers` 个是进入每个 block **之前**的隐状态（L1386-1388 每轮循环开头 append），最后一个是 `ln_f` **之后**的隐状态（L1448-1450）——遵循 HuggingFace 的约定，方便与 `transformers` 生态互通。

**练习 3**：为什么 `get_causal_attention_bias` 要带缓存？缓存什么时候会失效重建？

**答案**：causal 偏置是 `(1, 1, L, L)` 的常量矩阵，每个 forward 都重建是纯浪费；`BufferCache` 里存一份，只要已缓存的长度 `>= seq_len` 就直接复用（必要时搬到当前 device），不够长才用更大的 `seq_len` 重建（L384-393）。增量解码时窗口不断变长，重建只发生在缓存追不上序列长度的那几步。

### 4.2 KV Cache：use_cache、past_key_values 与 last_logits_only

#### 4.2.1 概念说明

自回归生成是「滚雪球」：第 t 步产出 token \( x_t \)，第 t+1 步把它拼进序列再算一次。如果每步都对全部前缀做完整前向，设单个 token 的一次前向成本约为 c，生成 T 个 token 的总成本是

\[ \sum_{t=1}^{T} c \cdot t = \frac{c\,T(T+1)}{2} = O(cT^2) \]

即平方级——前缀被一遍遍重复计算。但注意因果注意力的性质：**token 的 Key/Value 只由它自己决定**，与后面出现什么无关。于是历史 K/V 可以原样保留：

- **`use_cache=True`**：让每层 attention 把本次算出的（含历史的）完整 K/V 作为 `present` 返回，`forward` 收集成 `attn_key_values` 列表。
- **`past_key_values`**：下次调用把它传回来，block 内部把新算的 K/V **拼接**到历史后面，等价于「全序列一次算完」。
- **`last_logits_only=True`**：生成时只关心最后一个位置的下一个 token，没必要对 T 个位置都做 `ln_f` + 词表投影。

三者组合后，每步只前向 1 个新 token，总成本降到 \( O(cT) \)，代价是缓存占用 \( O(L \cdot n_{kv} \cdot t \cdot d_{head}) \) 的显存（这也是 GQA 在 u3-l4 讲的「省 KV Cache」的意义所在）。空间换时间，这就是 KV Cache。

#### 4.2.2 核心流程

一次增量解码分两拍：

```text
[预填充 prefill]
  input_ids = 整段提示词 (B, T0)
  out = model(input_ids, use_cache=True, last_logits_only=True)
  past = out.attn_key_values        # 每层 (k, v), 形状 (B, n_kv_heads, T0, d_head)
  next_tok = out.logits[:, -1].argmax()

[逐 token 解码 decode]  循环 max_steps 次:
  out = model(next_tok, past_key_values=past,
              use_cache=True, last_logits_only=True)
  past = out.attn_key_values        # 每层 K/V 已自动拼接成 (..., T0+t, ...)
  next_tok = out.logits[:, -1].argmax()
```

两个容易踩的坑：

1. **已缓存的历史 token 不能再作为 `input_ids` 传入**——源码 docstring 明确警告（L1289-1291），传了等于重复计算两遍。
2. **模型必须处于 `eval()` 且用 `torch.no_grad()`/`inference_mode()`**——否则 dropout 会让两条路径的随机性不同，等价性验证必然失败。

#### 4.2.3 源码精读

**block 内部：拼接 `layer_past`。** KV Cache 的实体操作发生在 `OLMoBlock.attention`：

[olmo/model.py:L615-L621](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L615-L621) —— 若给了 `layer_past`，则 `k = torch.cat((past_key, k), dim=-2)`、`v` 同理，沿序列维拼接；随后 `present = (k, v) if use_cache else None`。注意 `present` 存的是**拼接后的完整 K/V**，所以下一次调用直接把它作为 `layer_past` 传入即可，不需要外部再拼接——`forward` 一层只透传一次。`query_len` 与 `key_len` 从此可以不同（L621）。

[olmo/model.py:L623-L635](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L623-L635) —— 拼接后做两件对齐：① RoPE 施加（`self.rotary_emb(q, k)`）；② 注意力偏置切片 `attention_bias[:, :, key_len - query_len : key_len, :key_len]` 后经 `_cast_attn_bias` 转成与 K 同 dtype。切片的含义：完整窗口偏置有 `key_len` 行，但本次只有 `query_len` 个新 query，所以只取**最后 `query_len` 行**（新 token 对全部 key 的因果偏置）。

**RoPE 在拼接后施加为什么位置不乱？** 关键在 `RotaryEmbedding.forward`：

[olmo/model.py:L307-L324](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L307-L324) —— q 用 `pos_sin[:, :, key_len - query_len : key_len, :]` 切片旋转，即新 query 拿到的角度对应绝对位置 `[key_len - query_len, key_len)`；k 从位置 0 起整段旋转。由于因果性，历史 K 的旋转结果与上一步完全一致；新 query 的绝对位置（比如第 8 号 token）也是对的。这与上面 bias 的切片下标一模一样，两处 `key_len - query_len` 是同一个思想。

**`forward` 侧：收集与长度推断。**

[olmo/model.py:L1301-L1308](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1301-L1308) —— `past_length` 从 `past_key_values[0][0].size(-2)`（第 0 层 Key 的序列维）读出，供位置嵌入与 causal 偏置窗口使用。

[olmo/model.py:L1378](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1378) 与 [olmo/model.py:L1413-L1415](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1413-L1415) —— `attn_key_values` 仅在 `use_cache=True` 时初始化为列表，循环里逐层 `append`（分组模式 `extend`），最终随 `OLMoOutput` 返回。`use_cache=False`（默认）时是 `None`——**训练路径完全不碰缓存**。

[olmo/model.py:L1441-L1443](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1441-L1443) —— `last_logits_only` 在 `ln_f` 之前把 `(B, T, d_model)` 裁成 `(B, 1, d_model)`，后面的大矩阵乘就只算 1 个位置。

**官方验证就在测试里。** [tests/model_test.py:L163-L169](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/model_test.py#L163-L169) 的做法正是本讲实践任务的范本：对 `input1[:-1]` 用 `use_cache=True` 拿缓存，再只喂最后一个 token 配合 `past_key_values`，最后 [tests/model_test.py:L196-L199](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/model_test.py#L196-L199) 断言「缓存路径的末位 logits」与「整段直算的末位 logits」逐元素一致。

**`generate` 就是这套开关的总装线。** [olmo/model.py:L1676-L1714](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1676-L1714) 的 `step` 函数：第一步把整段 `input_ids` 走 prefill；之后每步只把上一步的预测 `last_predictions.unsqueeze(1)` 作为新输入，同时把 `attention_mask` 右侧补 1（L1687-1689）、从 state 字典里 `unflatten` 出各层 `past_key_values`，以 `use_cache=True, last_logits_only=True` 调用 `forward`，再对 `logits[:, -1, :]` 做 `log_softmax` 交给 beam search 采样，并把新的 `attn_key_values` 摊平回 state（L1657-1674 的 `flatten/unflatten` 两个辅助函数负责在「层列表」与「扁平字典」之间转换，因为 beam search 的状态字典只认张量）。beam search 的细节属下一单元（u7），本讲只需看到：**`generate` 对 `forward` 的每一次调用都同时点亮了三个推理开关**。

#### 4.2.4 代码实践

**实践目标**：亲手验证「增量 + 缓存」与「整段重算」得到相同的下一个 token logits，并量化 `last_logits_only` 的收益。

**操作步骤**（CPU 即可，示例代码）：

```python
# 示例代码
import time
import torch
from olmo.config import ModelConfig, InitFnType
from olmo.model import OLMo

torch.manual_seed(0)
cfg = ModelConfig(
    vocab_size=512, eos_token_id=1, pad_token_id=1,
    d_model=128, n_heads=4, n_layers=4,
    max_sequence_length=64, rope=True, init_device="cpu",
    init_fn=InitFnType.normal,
)
model = OLMo(cfg).eval()            # 关键: eval 关 dropout

prompt = torch.randint(2, 500, (1, 16))
with torch.inference_mode():
    # ---- 方式 A: 喂完整序列, 不用缓存 ----
    out_full = model(prompt)
    next_tok = out_full.logits[:, -1].argmax(-1)          # 第 1 个新 token
    seq2 = torch.cat([prompt, next_tok.unsqueeze(1)], dim=1)
    logits_A = model(seq2).logits[:, -1]                  # 第 2 个新 token 的 logits

    # ---- 方式 B: prefill + 增量解码 ----
    pre = model(prompt, use_cache=True)                   # 16 个 token 的 K/V
    logits_B1 = pre.logits[:, -1]                          # 应与 out_full.logits[:,-1] 一致
    logits_B = model(next_tok.unsqueeze(1),               # 只喂 1 个新 token
                     past_key_values=pre.attn_key_values).logits[:, -1]

    print("第一步两种方式是否一致:",
          torch.allclose(logits_B1, out_full.logits[:, -1], atol=1e-5))
    print("第二步两种方式是否一致:",
          torch.allclose(logits_A, logits_B, atol=1e-5))

    # ---- last_logits_only 的形状与耗时 ----
    long_prompt = torch.randint(2, 500, (1, 48))
    out_plain = model(long_prompt)                          # (1, 48, 512)
    out_last   = model(long_prompt, last_logits_only=True)  # (1,  1, 512)
    print("形状:", out_plain.logits.shape, "vs", out_last.logits.shape)
    print("末位 logits 是否一致:",
          torch.allclose(out_plain.logits[:, -1], out_last.logits[:, -1]))

    t0 = time.perf_counter()
    for _ in range(50): model(long_prompt)
    t_plain = time.perf_counter() - t0
    t0 = time.perf_counter()
    for _ in range(50): model(long_prompt, last_logits_only=True)
    t_last = time.perf_counter() - t0
    print(f"耗时: 完整 {t_plain:.3f}s vs last-only {t_last:.3f}s")
```

**需要观察的现象**：

1. 两个 `allclose` 均为 `True`——缓存路径与整段重算在数值上等价（浮点误差内）。
2. `last_logits_only` 输出形状 `(1, 1, vocab)` vs `(1, 48, vocab)`，末位 logits 一致。
3. 耗时上 `last_logits_only` 更快（省掉 47 个位置的 `ln_f` + 词表投影）。

**预期结果**：一致性必然成立（官方测试同款断言，见 4.2.3）；耗时差在如此小的模型上可能只有百分之几，序列越长、词表越大越明显，具体数字**待本地验证**。

#### 4.2.5 小练习与答案

**练习 1**：prefill 之后 `attn_key_values` 的数据结构长什么样？

**答案**：长度为 `n_layers` 的列表，每个元素是 `(k, v)` 元组；`k`、`v` 的形状为 `(B, n_kv_heads, T, d_head)`（GQA 下是 KV 头数）。下一次调用把它整体作为 `past_key_values` 传入，`forward` 断言 `len == n_layers`（L1301-1302），每层用 `past_key_values[block_idx]` 取自己的那份。

**练习 2**：为什么 `generate` 的 `step` 里每步要把 `attention_mask` 补一个 1，而不是维持原长度？

**答案**：`forward` 计算 bias 窗口 `mask_len` 时，若给了 `attention_mask` 就以其长度为准（L1363-1365）。生成中序列每步 +1，mask 若不跟着长，窗口就比真实的 `past + seq` 短，历史 token 会被错误地排除在注意力之外。补 1 表示「新 token 是有效 token」。

**练习 3**：训练时 `Trainer` 调用 `forward` 会传 `use_cache=True` 吗？为什么？

**答案**：不会。默认 `use_cache=False`，`attn_key_values` 为 `None`（L1378）。训练每步都是对完整序列做一次前向+反向，不存在「下一步接着算」的场景，缓存毫无用处还白白多存每层 K/V（并干扰梯度检查点等机制）。KV Cache 是纯推理优化。

### 4.3 激活检查点：ActivationCheckpointingStrategy

#### 4.3.1 概念说明

训练一个 L 层模型，反向传播需要每层的中间激活来算梯度，显存开销随 \( O(B \times T \times d_{model} \times L) \) 增长，长上下文下这比参数本身还大。**激活检查点**的思路：前向时只保存被标记层的输入，丢掉中间结果；反向到该层时先用保存的输入**重算一遍前向**恢复中间量，再算梯度。省显存、费时间——典型的重算（recomputation）交换。

重算全部层最省显存但最慢，于是 OLMo 提供按层号选择性检查点的粒度旋钮：`whole_layer`（全部）、`one_in_two`（隔一层查一层）、`two_in_three`、`three_in_four`……以及与众不同的 `fine_grained`——不做整层包装，而是在 block **内部**对归一化、注意力、激活函数等子操作逐个包装，只在「重算便宜、省显存多」的位置下手。

注意它属于 `TrainConfig`（训练配置）而非 `ModelConfig`：[olmo/config.py:L1294-L1296](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1294-L1296) —— `activation_checkpointing` 字段挂在 `TrainConfig` 上，训练入口接线时才施加到模型。

#### 4.3.2 核心流程

```text
配置: TrainConfig.activation_checkpointing = "one_in_three"
                          │
scripts/train.py:152       ▼ model.set_activation_checkpointing(strategy)
                          │
        ┌─────────────────┴──────────────────┐
  block_group_size == 1                block_group_size > 1
  逐 block 设置                        逐 block_group 设置
        │                                   │
forward 每层: should_checkpoint_block(strategy, block_idx)?
  是 → 用 checkpoint 包装整层调用
  否 → 直接调用 block
fine_grained 特殊: 外层包装不触发, 但 block 内部
  的 attn_norm/attention/act/ff_norm 会被逐个 checkpoint
```

`should_checkpoint_block` 的判定规则（`block_idx` 从 0 开始）：

| 策略 | 被检查点的层号 | 16 层示例 |
| --- | --- | --- |
| `whole_layer` | 全部 | 0..15 |
| `one_in_two` | `idx % 2 == 0` | 0,2,4,…,14 |
| `one_in_three` | `idx % 3 == 0` | 0,3,6,9,12,15 |
| `one_in_four` | `idx % 4 == 0` | 0,4,8,12 |
| `one_in_eight` | `idx % 8 == 0` | 0,8 |
| `two_in_three` | `idx % 3 != 0` | 0,1,3,4,6,7,… |
| `three_in_four` | `idx % 4 != 0` | 0,1,2,4,5,6,… |
| `fine_grained` | 外层规则不命中（交给 block 内部） | — |

#### 4.3.3 源码精读

**策略枚举**：[olmo/config.py:L905-L944](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L905-L944) —— `ActivationCheckpointingStrategy` 定义上述 8 个取值，`fine_grained` 的 docstring 直白说明其动机：「把检查点集中在重算便宜、省显存最多的地方」。

**判定函数**：[olmo/model.py:L91-L105](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L91-L105) —— `should_checkpoint_block` 用一长串 `or` 把策略与层号的模运算对上。注意 `two_in_three` 是 `% 3 != 0`（三层里查两层），`three_in_four` 是 `% 4 != 0`（四层里查三层），方向别记反。

**检查点函数的构造**：[olmo/model.py:L78-L88](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L78-L88) —— `activation_checkpoint_function` 返回 `torch.utils.checkpoint.checkpoint` 的偏函数，两个关键参数：`use_reentrant=False`（新版 PyTorch 推荐的非重入实现，对嵌套、no_grad 场景更稳）和 `preserve_rng_state`——**只有当模型开了任何 dropout（attention/embedding/residual 任一非零）才保留 RNG 状态**。原因：dropout 在前向时消费随机数，重算时若 RNG 位置不同会产生不同的 dropout mask，梯度就是错的；而全零 dropout 时保留 RNG 纯属浪费，关掉还省一次状态拷贝。这个细节是「检查点正确性」的隐藏地雷，源码用配置推导替你避开了。

**设置入口**：[olmo/model.py:L1154-L1163](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1154-L1163) —— `OLMo.set_activation_checkpointing` 把策略记在模型上，并按 `block_group_size` 分两种方式向下传播：分组模式设给每个 `OLMoBlockGroup`，否则设给每个 block。而 [olmo/model.py:L508-L514](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L508-L514) 的 block 级实现揭示了双轨机制：**只有 `fine_grained` 才给 block 装上 `_activation_checkpoint_fn`**，其余策略置 `None`——即整层策略在 `forward` 外层生效，`fine_grained` 在 block 内部生效，两者互不纠缠。

**`forward` 里的外层分支**：[olmo/model.py:L1391-L1401](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1391-L1401) —— 每层先问 `should_checkpoint_block`，命中就用 `self._activation_checkpoint_fn`（`__init__` 里无条件创建，见 [olmo/model.py:L1093-L1094](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1093-L1094)）把**整层调用**包起来，参数（`attention_bias`、`layer_past` 等）原样透传；分组模式同理（[olmo/model.py:L1028-L1042](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1028-L1042)）。

**`fine_grained` 的内部分支**：[olmo/model.py:L762-L784](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L762-L784) —— `OLMoSequentialBlock.forward` 中，`self._activation_checkpoint_fn is not None` 时连 `self.attention(...)`（连同 `layer_past`、`use_cache`）乃至 attn_norm、激活函数、ff_norm 都逐个包装。同一文件里还有 L747-748、L787-790、L801-804、L808-818 多处同款分支。这就是「细粒度」：检查点边界不在层与层之间，而在 block 内的每个子操作上。

**训练入口接线**：[scripts/train.py:L152](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L152) —— `olmo_model.set_activation_checkpointing(cfg.activation_checkpointing)`，一行完成「配置字符串 → 模型行为」的落地。你在官方配置里写的 `activation_checkpointing: whole_layer`（如 `configs/official-0425/OLMo2-1B-stage1.yaml`）就是沿这条线生效的。

#### 4.3.4 代码实践

**实践目标**：不动 GPU，纯靠 `should_checkpoint_block` 把各策略的「层号命中表」打出来，直观建立粒度感。

**操作步骤**（示例代码）：

```python
# 示例代码
from olmo.config import ActivationCheckpointingStrategy as ACS
from olmo.model import should_checkpoint_block

N = 16
for strategy in ACS:
    hit = [i for i in range(N) if should_checkpoint_block(strategy, i)]
    print(f"{strategy.value:14s} -> {hit}")
```

**需要观察的现象**：逐策略打印命中层号，与 4.3.2 表格逐一核对；特别确认 `two_in_three` 命中 11 层、`three_in_four` 命中 12 层、`fine_grained` 外层一个都不命中。

**预期结果**：输出与上表 16 层示例列完全一致（该函数是纯函数式取模判断，无随机性，可确定性验证）。

**延伸（可选，需 GPU）**：构建 `d_model=1024, n_layers=16, max_sequence_length=2048` 的模型，对同一批 `(2, 2048)` 输入分别以 `whole_layer`、`one_in_four`、`None` 做一次 `forward + backward`，用 `olmo.torch_util.peak_gpu_memory`（[olmo/torch_util.py:L106-L125](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py#L106-L125)）对比峰值显存，应观察到 `whole_layer < one_in_four < None`，同时单步耗时反向排序。具体数值**待本地验证**（CPU 上不适用，无 CUDA 时 `peak_gpu_memory` 返回 `None`）。

#### 4.3.5 小练习与答案

**练习 1**：`two_in_three` 策略下，16 层模型哪些层被检查点？省显存与费时间的比例大概如何？

**答案**：命中 `idx % 3 != 0` 的层：0,1,3,4,6,7,9,10,12,13,15（共 11 层）。约 2/3 的层做重算，显存接近 `whole_layer` 的省法，但保留 5 层的激活使其比全检查点略快。这就是粒度旋钮的意义：在「显存够用」与「时间最省」之间连续调档。

**练习 2**：为什么 `preserve_rng_state` 由三个 dropout 配置决定，而不是恒为 `True`？

**答案**：dropout 前向会消费全局 RNG。重算时若不恢复 RNG 状态，第二次前向会画出不同的 dropout mask，算出的梯度与第一次前向不再对应，训练直接出错——所以只要任一 dropout 非零就必须保留（L79-81）。反之全零 dropout 时前向不碰 RNG，保留状态没有正确性收益，只有每次 checkpoint 多存一份 RNG 状态的开销，干脆关掉。

**练习 3**：`fine_grained` 策略下，`forward` 外层的 `should_checkpoint_block` 分支（L1391）会触发吗？检查点发生在哪里？

**答案**：不会。`fine_grained` 不在 `should_checkpoint_block` 的整层规则列表里（L94-102），外层恒走普通调用；同时 block 级 `set_activation_checkpointing` 会给每个 block 装上 `_activation_checkpoint_fn`（L511-512），于是 `OLMoSequentialBlock.forward` 内部对 `attn_norm`、`self.attention`、`self.act`、`ff_norm` 等子操作逐个包装（L747-748、L762-784、L808-818）。两套机制由同一个策略值驱动、在不同层级各自生效。

## 5. 综合实践

**任务：不借助 `model.generate`，手写一个带完整 KV Cache 的贪心生成器，并与官方 `generate` 对拍。**

这个任务把本讲三个模块全部串起来：你得理解 `forward` 的参数语义（模块一）、正确维护 `past_key_values` 与 `last_logits_only`（模块二），并顺手回答「为什么生成时激活检查点毫无用处」（模块三——检查点是反向传播技术，生成在 `no_grad` 下运行，无从重算）。

**操作步骤**（CPU 即可，示例代码）：

```python
# 示例代码
import torch
from olmo.config import ModelConfig, InitFnType
from olmo.model import OLMo

torch.manual_seed(0)
cfg = ModelConfig(
    vocab_size=512, eos_token_id=1, pad_token_id=1,
    d_model=128, n_heads=4, n_layers=4,
    max_sequence_length=64, rope=True, init_device="cpu",
    init_fn=InitFnType.normal,
)
model = OLMo(cfg).eval()

def greedy_generate(model, input_ids, max_steps=8):
    """手写贪心解码: prefill 一次, 之后每步只喂 1 个新 token。"""
    with torch.inference_mode():
        # prefill: 三个推理开关同时点亮
        out = model(input_ids, use_cache=True, last_logits_only=True)
        past = out.attn_key_values
        next_tok = out.logits[:, -1].argmax(-1, keepdim=True)
        generated = [next_tok]
        for step in range(max_steps - 1):
            out = model(next_tok,                 # 只喂新 token
                        past_key_values=past,     # 复用历史 K/V
                        use_cache=True,           # 为下一步继续缓存
                        last_logits_only=True)    # 只要末位 logits
            past = out.attn_key_values            # K/V 已自动拼接变长
            next_tok = out.logits[:, -1].argmax(-1, keepdim=True)
            generated.append(next_tok)
            if (next_tok == cfg.eos_token_id).all():
                break
    return torch.cat(generated, dim=1)

prompt = torch.randint(2, 500, (1, 8))
mine = greedy_generate(model, prompt, max_steps=8)

# 对拍: BeamSearch 的默认 sampler 是 DeterministicSampler
# (olmo/beam_search.py:L716), beam_size=1 即贪心
official = model.generate(prompt, max_steps=8, beam_size=1)
print("我的生成:   ", mine[0].tolist())
print("官方 generate:", official.token_ids[0, 0].tolist())
print("是否一致:", mine[0].tolist() == official.token_ids[0, 0].tolist())
```

**需要观察的现象与预期结果**：

1. 你手写的循环与 `model.generate(beam_size=1)` 产出**相同的 token 序列**——因为 `generate` 的 `step` 函数（L1676-1714）做的正是同样的事，且 `beam_size=1` 时 `BeamSearch` 的默认采样器是确定性的（[olmo/beam_search.py:L716](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L716) 的 `sampler or DeterministicSampler()`）。若个别位置 argmax 出现并列最大值，两边取的索引可能不同，属预期边界情况。
2. 随机初始化的模型生成的是无意义 token——本任务验证的是**机制等价**，不是文本质量。
3. 想进一步观察缓存收益，可把 `greedy_generate` 改成「每步重算整段」版本（把 `next_tok` 拼回完整序列、不传 `past_key_values`），生成 8 步后用 `time.perf_counter` 对比两个版本耗时；序列越长差距越大。具体数值**待本地验证**。

## 6. 本讲小结

- `OLMo.forward` 是唯一前向入口，主干为「嵌入（含位置）→ 统一加工注意力偏置 → 逐 block → `ln_f` → logits」；`attention_mask` 被转换成 `(1 - m) × dtype.min` 的加法偏置，与 causal/bias 合并时可能产生 `-inf`，`ensure_finite_` 负责在 SDPA 之前把它修回有限值，杜绝 NaN。
- 有 KV Cache 时**必须**显式初始化注意力偏置（`forward` L1347-1350 的注释），否则 `F.scaled_dot_product_attention` 会在缓存场景算错分数——这是正确性问题而非优化。
- KV Cache 三开关：`use_cache=True` 让每层返回拼接后的 `(k, v)`；`past_key_values` 传入历史使每步只前向 1 个新 token；`last_logits_only=True` 在 `ln_f` 之前裁掉前 T-1 个位置，省掉大词表投影。block 内 `torch.cat` 拼接 K/V，RoPE 与 bias 用同一个 `key_len - query_len` 切片保证新 query 的绝对位置对齐。
- 训练路径从不使用 KV Cache（默认 `use_cache=False`）；激活检查点则正相反，是纯训练技术：`ActivationCheckpointingStrategy` 用取模规则按层号选择性重算，`fine_grained` 走 block 内部逐操作包装的另一条轨道，`preserve_rng_state` 依 dropout 配置自动决定。
- `generate` 只是「三个推理开关 + beam search」的总装：prefill 一次，之后每步喂 1 个 token、补 1 位 mask、把 `attn_key_values` 在扁平字典与层列表间转换。
- 官方测试 `tests/model_test.py` 已经用 `torch.testing.assert_close` 断言了「缓存路径 == 整段重算」，本讲所有实践都是这条断言的展开。

## 7. 下一步学习建议

本讲收官单元 3，你已完整掌握 OLMo 从 token id 到 logits 的每一层。接下来：

1. **u4-l1（训练入口全景）**：看 `scripts/train.py` 如何调用 `forward` 做梯度累积，以及 `model_forward` 如何剥离批字典中的标签——`forward` 的调用方视角。
2. **u7-l2（generate 详解）**：本讲只拆到 `step` 函数，beam search 的束重组、状态字典、约束解码将在单元 7 展开。
3. **u8-l3（数值稳定性）**：`ensure_finite_`、`_cast_attn_bias` 的 AMP 场景、`causal_attention_bias` 用 `finfo.min` 而非 `-inf` 的完整防线，建议届时回头对照本讲 4.1.3。
4. **顺手阅读**：`olmo/model.py` 的 `OLMo.generate`（L1603-1728）与 `olmo/beam_search.py` 的 `BeamSearch.search` 状态机，为单元 7 预热。
