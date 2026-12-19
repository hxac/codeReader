# 注意力实现：SDPA、FlashAttention、GQA 与文档掩码

## 1. 本讲目标

上一讲（u3-l3）我们解决了「注意力如何感知 token 顺序」——RoPE、学习式位置嵌入与 ALiBi。位置信息注入 q/k 之后，下一步就是真正计算注意力。本讲深入 `OLMoBlock.attention` 与 `_scaled_dot_product_attention` 这两个方法，学完后你应该能够：

1. 说出 OLMo 注意力计算的三条分支（文档掩码 varlen / FlashAttention / PyTorch SDPA）各自的选择条件与触发场景。
2. 理解 GQA（分组查询注意力）：`n_kv_heads` 如何让 K/V 投影变窄、KV 头如何在 SDPA 分支下用 `repeat_interleave` 复制，以及为什么 FlashAttention 不需要复制。
3. 掌握文档掩码机制：训练数据把多个文档打包进同一个序列时，`doc_lens` / `max_doc_lens` 如何一路传递并被转换成 `flash_attn_varlen` 需要的累积长度，从而保证「文档之间互不注意」。

## 2. 前置知识

### 2.1 缩放点积注意力回顾

注意力是「按相关性加权取值」。给定查询 \( Q \)、键 \( K \)、值 \( V \)，先算相似度矩阵、再 softmax 归一化、最后对 \( V \) 加权求和：

\[
\mathrm{Attention}(Q, K, V) = \mathrm{softmax}\!\left(\frac{QK^\top}{\sqrt{d_h}}\right)V
\]

其中 \( d_h \) 是每个注意力头的维度，除以 \( \sqrt{d_h} \) 是为了让点积的方差稳定在 1 附近，避免 softmax 进入梯度极小的饱和区。

在代码层面，\( Q \)、\( K \)、\( V \) 都是四维张量：`(batch, 头数, 序列长度, 头维度)`。因果语言模型要求每个 token 只能看到自己及之前的位置，这靠「因果掩码」实现：把不允许关注的位置在 softmax 之前加上一个极大的负数（如 `torch.finfo(dtype).min`），softmax 后这些位置权重趋近 0。

### 2.2 三种「头数配置」：MHA / MQA / GQA

- **MHA**（多头注意力）：K/V 的头数与 Q 相同（`n_kv_heads = n_heads`），最常见。
- **MQA**（多查询注意力）：K/V 只有 1 个头（`n_kv_heads = 1`），所有 Q 头共享一组 K/V。参数与 KV Cache 最省，但质量有损。
- **GQA**（分组查询注意力）：折中方案，K/V 头数介于 1 与 `n_heads` 之间。每 \( g = n_{heads} / n_{kv\_heads} \) 个 Q 头组成一组，共享一个 KV 头。Llama 2 70B 等模型采用的就是 GQA。

GQA 的收益体现在两处：一是 K/V 投影矩阵的参数量按比例缩小；二是推理时 KV Cache（缓存每层的 K/V 供增量解码复用，详见下一讲 u3-l6）的显存占用同样按比例缩小。

### 2.3 FlashAttention 的直觉

标准注意力实现要显式物化 \( T \times T \) 的注意力分数矩阵（\( T \) 为序列长度），显存开销 \( O(T^2) \)。FlashAttention 利用 GPU 显存分层（SRAM 远快于 HBM），把 Q/K/V 分块搬进 SRAM、在片上完成 softmax（通过在线 log-sum-trick 维持数值稳定），从不把完整分数矩阵写回显存，从而做到**显存 \( O(T) \)、计算加速**且**数值上与标准注意力等价**。

FlashAttention 有两个常用入口：

- `flash_attn_func`：处理一个规则的四维批次张量 `(B, T, nheads, headdim)`。
- `flash_attn_varlen_func`：处理「不规则长度」的输入——把整批 token 摊平成一维 `(total_tokens, nheads, headdim)`，再用「累积长度」`cu_seqlens` 划分每段的边界。文档掩码正是用它实现的。

需要注意：FlashAttention 是独立的 CUDA 包（`pip install flash-attn`，需要 GPU），它**不接受任意的注意力掩码张量**（只支持 causal 开关等少数选项）。这一点直接决定了 OLMo 的分支选择逻辑。

### 2.4 本讲用到的配置字段速查

| 字段（`ModelConfig`） | 默认值 | 作用 |
|---|---|---|
| `n_heads` | 12 | Q 的注意力头数 |
| `n_kv_heads` | `None` | K/V 头数；`None` 表示与 `n_heads` 相同 |
| `flash_attention` | `False` | 是否尝试使用 FlashAttention |
| `attention_dropout` | 0.1 | 注意力权重上的 dropout 概率 |
| `rope` | `False` | 是否使用 RoPE（上一讲） |

## 3. 本讲源码地图

| 文件 | 本讲关注的角色 |
|---|---|
| [olmo/model.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py) | 主战场：`OLMoBlock`（注意力装配线与三路分支）、`OLMoLlamaBlock`（另一种注意力实现）、`OLMo.forward`（doc_lens 的入口） |
| [olmo/torch_util.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py) | `get_cumulative_document_lengths`（doc_lens → 累积长度）、`ensure_finite_`（-inf 兜底） |
| [olmo/config.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py) | `n_kv_heads`、`flash_attention` 字段与 `effective_n_kv_heads` 属性 |
| [olmo/train.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py) | `model_forward`：把批字典里的 `doc_lens`/`max_doc_lens` 喂给模型 |
| [olmo/data/collator.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/collator.py)、[olmo/data/memmap_dataset.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/memmap_dataset.py) | `doc_lens` 的生产端：数据集按 EOS 切文档，collator 堆叠成批 |
| [tests/model_test.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/model_test.py) | `test_flash_attn`：官方如何断言「开/关 FlashAttention 等价」「mha/mqa/gqa 三档头数」 |

## 4. 核心概念与源码讲解

### 4.1 注意力计算：`attention()` 装配线与三路计算分支

#### 4.1.1 概念说明

回忆 u3-l1：`OLMoBlock` 是所有 transformer block 的公共基类，`OLMoSequentialBlock`（融合 QKV 投影）与 `OLMoLlamaBlock`（分离 q/k/v 投影）都继承它。基类里有两个方法构成本讲的核心：

- **`attention()`**：一条「装配线」。它不做真正的点积计算，而是依次完成 QK 归一化（可选）、把 `(B, T, C)` 重排成 `(B, 头数, T, 头维度)`、拼接 KV Cache（`layer_past`）、施加 RoPE、整理注意力偏置，最后把「整理好的 q/k/v + 各种开关」交给下面这个方法。
- **`_scaled_dot_product_attention()`**：真正的计算函数，内部按优先级分成三条互斥的分支——文档掩码分支（`flash_attn_varlen_func`）、普通 FlashAttention 分支（`flash_attn_func`）、PyTorch SDPA 兜底分支（`F.scaled_dot_product_attention`）。

这样设计的好处：头数配置、位置编码、缓存、掩码等「装配问题」与「用哪个内核算」解耦。新增一种内核只需在 `_scaled_dot_product_attention` 里加一个分支。

#### 4.1.2 核心流程

`attention()` 的执行顺序（对应 [olmo/model.py:L588-L654](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L588-L654)）：

1. **可选 QK-norm**：`attention_layer_norm=True` 时对 q、k 各做一次归一化（7B 以上配置用于稳定训练，u3-l2 讲过）。
2. **重排成多头形状**：q 按 configuração 的 `n_heads` 切，k/v 按 `effective_n_kv_heads` 切，头维度都是 `d_model // n_heads`。GQA 在这里开始显现——k/v 的头数比 q 少。
3. **拼接 KV Cache**：若传入 `layer_past`，把历史 K/V 与当前 K/V 在序列维度（`dim=-2`）上拼接。
4. **记录 `present`**：`use_cache=True` 时返回拼接后的完整 K/V，供增量解码复用（下一讲展开）。
5. **施加 RoPE**（若启用）：注意这发生在 Cache 拼接**之后**——存进 Cache 的 K 是未旋转的，每次 forward 对拼接后的整段 K 重新旋转。
6. **整理注意力偏置**：从完整的 `attention_bias` 中切出与当前 query/key 长度匹配的窗口，并转换 dtype（AMP 场景防 -inf 变 NaN）。
7. **调用 `_scaled_dot_product_attention`**：`is_causal=attention_bias is None`——没有显式偏置时，把因果性交给内核的内置开关；有显式偏置时通过偏置表达因果性。
8. **重组与输出投影**：`(B, 头数, T, 头维度)` → `(B, T, d_model)`，经 `attn_out` 投影。

`_scaled_dot_product_attention()` 的三分支选择（伪代码）：

```text
if 提供了 max_doc_len 且 cu_doc_lens:          # 分支 1：文档掩码
    断言 flash-attn 已安装、attn_mask 为 None
    把 (B, 头数, T, hd) 摊平成 (B*T, 头数, hd)
    调 flash_attn_varlen_func(..., cu_doc_lens, max_doc_len, causal=...)
elif flash_attn_func 可用 且 attn_mask 为 None:  # 分支 2：普通 FlashAttention
    调 flash_attn_func(q, k, v, dropout_p, causal)
else:                                           # 分支 3：PyTorch SDPA 兜底
    若头数不一致（GQA）：repeat_interleave 复制 KV 头
    调 F.scaled_dot_product_attention(q, k, v, attn_mask, dropout_p, is_causal)
```

两个关键细节值得提前点出：

- **分支 2 要求 `attn_mask is None`**。FlashAttention 不接受任意掩码张量，所以一旦批次里有 padding（padding 会物化成偏置张量，见 u3-l1/u3-l3），即使装了 flash-attn 也会退回 SDPA 分支。
- **分支 1 排在分支 2 之前**。文档掩码是「功能需求」，优先于「性能优化」。

#### 4.1.3 源码精读

**先看三条分支的实现**——[olmo/model.py:L533-L586](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L533-L586)。基类 `OLMoBlock` 的 `_scaled_dot_product_attention` 完整定义如下（节选关键部分）：

分支 1（文档掩码，L548-563）：要求两个断言成立，然后把四维张量沿 `(B, 头数, T, hd)` → `transpose(1, 2)` → `(B, T, 头数, hd)` → `view(B*T, -1, hd)` 摊平成 flash_attn_varlen 需要的二维 token 流，返回结果再逆变换回 `(B, 头数, T, hd)`：

[olmo/model.py:L548-L563](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L548-L563) —— 文档掩码分支：断言 flash-attn 可用且没有 attn_mask，把 q/k/v 摊平后交给 `flash_attn_varlen_func`，`cu_doc_lens` 同时作为 query 段与 key 段的边界（文档只对自己做注意力）。

分支 2（普通 FlashAttention，L564-568）：

[olmo/model.py:L564-L568](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L564-L568) —— 条件是 `self.flash_attn_func is not None and attn_mask is None`：先 `transpose(1, 2)` 变成 `(B, T, 头数, hd)`（flash-attn 的输入约定），返回后再转回来。注意这个分支**没有任何头数复制代码**——flash-attn 原生支持 GQA（q 的头数可以多于 k/v）。

分支 3（SDPA 兜底，L569-586）：

[olmo/model.py:L569-L586](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L569-L586) —— 注释写明动机："torch's sdpa doesn't support GQA"。当 `num_q_heads != num_kv_heads` 时，先断言 `num_q_heads % num_kv_heads == 0`，再用 `repeat_interleave` 把每个 KV 头沿头维度复制 \( g \) 份；随后调用 PyTorch 内置的 `F.scaled_dot_product_attention`。GQA 的复制逻辑在 4.2 单独精读。

**flash-attn 函数从哪来**——[olmo/model.py:L469-L481](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L469-L481)：`OLMoBlock.__init__` 里，仅当 `config.flash_attention=True` 时尝试 `from flash_attn import flash_attn_func, flash_attn_varlen_func`，并捕获 `ModuleNotFoundError`。也就是说：**配置开了 flash 但机器上没装包，会静默退回 SDPA 分支**，不会报错。排查性能问题时记得检查 `block.flash_attn_func is None`。

**模型级约束**——[olmo/model.py:L1077-L1078](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1077-L1078)：`OLMo.__init__` 禁止 `alibi=True` 且 `flash_attention=True` 的组合（"ALiBi is currently not supported with FlashAttention"）。原因同分支 2 的条件：ALiBi 是一个逐头的偏置张量，flash-attn 吃不下任意掩码。另有 [olmo/model.py:L1102-L1103](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1102-L1103)：`torch.backends.cuda.enable_flash_sdp(True)` / `enable_mem_efficient_sdp(False)`——前者让 PyTorch SDPA 在 CUDA 上优先选用 flash 内核，后者显式关掉 memory-efficient 内核（注释：实测非常慢）。

**再看装配线**——[olmo/model.py:L588-L654](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L588-L654)。逐段对照：

[olmo/model.py:L602-L613](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L602-L613) —— 可选 QK-norm 之后，把 `(B, T, C)` 形状的 q/k/v `view` 成 `(B, T, 头数, 头维度)` 再 `transpose(1, 2)` 得到 `(B, 头数, T, 头维度)`。注意 q 用 `self.config.n_heads` 切、k/v 用 `self.config.effective_n_kv_heads` 切——GQA 模型里 k/v 的第三维比 q 窄。

[olmo/model.py:L615-L621](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L615-L621) —— `layer_past` 拼接：把上一轮缓存的 K/V 与当前 K/V 沿序列维 `cat`，然后视 `use_cache` 决定是否把拼接结果作为 `present` 返回。`query_len`/`key_len` 分别取自拼接后的 q 和 k——增量解码时 `key_len > query_len`。

[olmo/model.py:L623-L625](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L623-L625) —— RoPE 施加在 Cache 拼接**之后**。对照 [olmo/model.py:L318-L323](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L318-L323)：`RotaryEmbedding.forward` 只对 q 取 `pos_sin[:, :, key_len - query_len : key_len, :]` 的窗口（q 只对应最后 `query_len` 个位置），而 k 用全长位置重新旋转。所以 OLMo 的 KV Cache 存的是**未旋转**的 K，每轮对整段重算 RoPE——与 HuggingFace「先旋转再缓存」的惯例不同，结果等价但每步多做一点重复计算。

[olmo/model.py:L627-L635](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L627-L635) —— 偏置整理。注释解释了 dtype 转换的动机：AMP 混合精度下，float32 偏置里的 `finfo.min`（约 -3.4e38）一旦降精度到 bf16/fp16 就会溢出成 `-inf`，SDPA 对 `-inf` 的处理会产生 NaN。`_cast_attn_bias`（[olmo/model.py:L516-L531](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L516-L531)）转换 dtype 后立刻用 `ensure_finite_`（[olmo/torch_util.py:L81-L89](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py#L81-L89)）把 `-inf` 拉回目标 dtype 的 `finfo.min`。数值稳定性的完整讨论在 u8-l3。

[olmo/model.py:L639-L654](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L639-L654) —— 调用 `_scaled_dot_product_attention`，`dropout_p` 在非训练模式下强制 0；随后 `transpose(1, 2).contiguous().view(B, T, C)` 重组多头输出，经 `attn_out` 线性投影返回。`attention()` 返回 `(attn_out(att), present)` 二元组。

**对照：`OLMoLlamaBlock` 的另一种注意力实现**——[olmo/model.py:L888-L919](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L888-L919)。Llama 风格 block 重写了 `_scaled_dot_product_attention`：**手写** `matmul(q, k^T) / sqrt(d)` + 加偏置 + `softmax` + dropout + `matmul(..., v)` 的完整流程（L904-919），不使用 flash-attn 也不使用 PyTorch SDPA。is_causal 时从 `BufferCache` 取因果偏置（[olmo/model.py:L910](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L910)，因果偏置的构造见 u3-l3）。另外两点值得注意：

- [olmo/model.py:L899-L902](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L899-L902)：文档掩码直接 `raise NotImplementedError`——Llama block 不支持该功能（官方 OLMo-2 的 doc masking 用在 sequential block 上）。
- 这个手写实现依赖广播处理 GQA：q 是 `(B, n_heads, T, hd)`，k 是 `(B, n_kv_heads, hd, T)`，`matmul` 自动把 KV 头广播到每组 Q 头。

两种 block 的整体差异在下一讲（u3-l5）展开，本讲只需记住：**`attention()` 装配线是共享的，`_scaled_dot_product_attention` 是每个 block 子类可以重写的「计算策略」**。

#### 4.1.4 代码实践

**实践目标**：亲手确认三路分支的选择逻辑——在没有 flash-attn 的 CPU 环境下验证「走的是 SDPA 分支」，并验证 padding 掩码通过 `attention_bias` → SDPA 的传导路径。

**操作步骤**（保存为 `attn_branch_probe.py`，示例代码）：

```python
import torch
from olmo.config import ModelConfig
from olmo.model import OLMo

torch.manual_seed(0)
cfg = ModelConfig(
    d_model=64, n_heads=4, n_layers=2, vocab_size=512,
    embedding_size=None,          # 让 logits 末维就是 vocab_size，便于观察
    max_sequence_length=64, rope=True, flash_attention=False,
    attention_dropout=0.0, residual_dropout=0.0, embedding_dropout=0.0,
    init_device="cpu",
)
model = OLMo(cfg).eval()

# ① 确认分支：flash_attn_func 是否为 None？
block0 = model.transformer.blocks[0]
print("flash_attn_func:", block0.flash_attn_func)  # 预期 None → 走 SDPA 分支

ids = torch.randint(0, 512, (1, 6))

# ② 无掩码 forward：attention_bias 为 None → is_causal=True
out_nomask = model(input_ids=ids).logits

# ③ 全 1 掩码 forward：会构造 attention_bias → is_causal=False、attn_mask 传给 SDPA
out_ones = model(input_ids=ids, attention_mask=torch.ones_like(ids)).logits

print("无掩码 vs 全1掩码 一致:", torch.allclose(out_nomask, out_ones, atol=1e-5))

# ④ padding 掩码：末尾 2 个位置是填充
padded_ids = torch.cat([ids, torch.zeros(1, 2, dtype=torch.long)], dim=1)
mask = torch.tensor([[1, 1, 1, 1, 1, 1, 0, 0]])
out_padded = model(input_ids=padded_ids, attention_mask=mask).logits
print("前6个位置 logits 一致:", torch.allclose(out_nomask, out_padded[:, :6], atol=1e-5))
```

**需要观察的现象**：

1. ① 打印 `None`——证明当前环境没有 flash-attn（或配置未开），分支 3（SDPA）生效。
2. ②③ 两种调用方式输出一致——全 1 的 `attention_mask` 经过 `(1.0 - mask) * finfo.min` 后全为 0，加到因果偏置上不改变任何权重，与 `is_causal=True` 的内置路径殊途同归。
3. ④ 末尾 padding 不影响前 6 个真实 token 的 logits——padding 位置在偏置中被压成 `finfo.min`，对因果掩码本来就只看前缀的真实 token 而言毫无影响。

**预期结果**：三条断言全部为 `True`。② 的原因：`attention()` 里 `is_causal=attention_bias is None`（[olmo/model.py:L645](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L645)），两条路径最终约束的是同一组 softmax 权重。④ 的原因：真实 token 位于序列前缀，因果性已经保证它们看不到 padding。

**注意**：上述脚本在 CPU + float32 下应得到严格成立的等式；若在你的环境因 PyTorch 版本差异出现细微数值偏差，把 `torch.allclose` 换成 `torch.testing.assert_close` 的默认容差即可。GPU + AMP 场景的行为待本地验证。

#### 4.1.5 小练习与答案

**练习 1**：为什么分支 2 的条件里要加 `attn_mask is None`？如果去掉这个条件会发生什么？

**答案**：FlashAttention 的 CUDA kernel 不接受任意形状的注意力掩码张量作为输入（只支持 causal 布尔开关等固定选项）。如果去掉这个条件，带 padding 的批次会把 `(B, 1, T, T)` 的偏置张量传给 `flash_attn_func`，要么接口不匹配直接报错，要么语义错误地忽略 padding。所以只要批次物化了 `attention_bias`（有 padding、有 KV Cache、或用 ALiBi），就必须退回 SDPA 分支。

**练习 2**：`attention()` 中 `dropout_p=0.0 if not self.training else self.config.attention_dropout` 这行（L644）为什么需要区分训练/推理模式？

**答案**：注意力 dropout 施加在 softmax 之后的注意力权重上，推理（`model.eval()`）时必须关闭以保证输出确定；训练时按配置概率随机丢弃注意力连接以正则化。PyTorch 的 `nn.Dropout` 内部也是按 `module.training` 开关的，这里是显式把参数传给不吃模块状态的底层函数（SDPA / flash-attn），所以必须自己判断。

**练习 3**：`OLMoLlamaBlock._scaled_dot_product_attention` 为什么要手写 matmul + softmax，而不复用基类的 SDPA 分支？

**答案**：为了逐比特复刻 Llama 的参考实现（行为对齐优先于性能），包括用 `BufferCache` 缓存的因果偏置、显式的 softmax/dropout 顺序。代价是没有 flash-attn 加速、且文档掩码未实现（`NotImplementedError`）。这是「正确性复刻」与「性能优化」之间的典型取舍。

---

### 4.2 GQA：`n_kv_heads` 与 KV 头复制

#### 4.2.1 概念说明

GQA（分组查询注意力）解决的问题是：MHA 里每个注意力头都有独立的 K/V 投影与 KV Cache，当模型很大、序列很长时，KV Cache 的显存会成为推理瓶颈；MQA（共享单头）太激进会伤质量。GQA 让每 \( g \) 个 Q 头共享一个 KV 头，是两者之间的甜点。

OLMo 用一个配置字段表达三种模式（[olmo/config.py:L252-L258](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L252-L258)，字段注释原文）：

- `n_kv_heads = None` 或 `n_heads` → 普通 MHA；
- `n_kv_heads = 1` → MQA（多查询注意力）；
- 中间值 → Llama2 风格的 GQA。

GQA 在 OLMo 里的实现分布在四处：配置解析（`effective_n_kv_heads`）、投影层变窄（`fused_dims`）、注意力重排（4.1 已见）、以及 SDPA 分支的头复制（`repeat_interleave`）。数学上，把第 \( j \) 个 KV 头复制给第 \( \lfloor j/g \rfloor \) 组的 \( g \) 个 Q 头，与「这 \( g \) 个 Q 头直接共享该 KV 头」完全等价——所以「复制」只是让不支持 GQA 的内核（PyTorch SDPA）也能正确计算的手段，不改变模型语义。

#### 4.2.2 核心流程

GQA 从配置到计算的完整链路：

1. **配置解析**：`ModelConfig.effective_n_kv_heads` 属性把 `n_kv_heads` 与已弃用的 `multi_query_attention` 归一成一个确定值；两者冲突时报错。
2. **投影变窄**：`OLMoSequentialBlock.__init__` 计算 `fused_dims = (d_model, n_kv_heads × head_dim, n_kv_heads × head_dim)`，`att_proj` 的输出宽度变成 \( d_{model} + 2 \cdot n_{kv} \cdot d_h \) 而不是 \( 3 d_{model} \)。
3. **切分**：`forward` 里 `qkv.split(self.fused_dims, dim=-1)` 一次切成三个张量（融合投影省两次 kernel 启动）。
4. **重排**：`attention()` 里 q 按 `n_heads`、k/v 按 `effective_n_kv_heads` 分别 `view` + `transpose`（4.1 精读过）。
5. **计算分支差异**：flash-attn 分支直接支持头数不一致；SDPA 分支先 `repeat_interleave` 复制 KV 头再算。

参数量影响（以 \( d_{model} \)、头数 \( n_h \)、KV 头数 \( n_{kv} \) 计）：每个 block 的 QKV 投影从 \( 3 d_{model}^2 \) 降到

\[
d_{model}^2 + 2 \cdot n_{kv} \cdot d_h \cdot d_{model}
= d_{model}^2 \left(1 + \frac{2 n_{kv}}{n_h}\right)
\]

当 \( n_{kv} = n_h/4 \) 时约为 \( 1.5 d_{model}^2 \)，即投影参数减半；KV Cache 显存同样按 \( n_{kv}/n_h \) 比例缩减。

#### 4.2.3 源码精读

**配置侧**——[olmo/config.py:L477-L496](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L477-L496)：`effective_n_kv_heads` 属性的归一化逻辑：`n_kv_heads is None` 时，若弃用字段 `multi_query_attention=True` 则取 1，否则取 `n_heads`；`n_kv_heads` 非 None 时，若 `multi_query_attention` 也显式设置了且期望值不一致，抛出 `OLMoConfigurationError`（"You can't set `multi_query_attention` and `n_kv_heads` at the same time."）。模型代码一律只读 `effective_n_kv_heads`，不直接碰两个原始字段。

**投影侧**——[olmo/model.py:L689-L697](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L689-L697)：`OLMoSequentialBlock` 计算三元组 `fused_dims = (d_model, effective_n_kv_heads * head_dim, effective_n_kv_heads * head_dim)` 并构造单一融合投影 `att_proj = nn.Linear(d_model, sum(fused_dims))`。GQA 模型下这个 Linear 的输出宽度显著小于 \( 3 d_{model} \)。

**切分侧**——[olmo/model.py:L754-L759](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L754-L759)：`forward` 中 `qkv = self.att_proj(h)` 后用 `qkv.split(self.fused_dims, dim=-1)` 得到 q/k/v。注释里明确写了三种模式的形状：MHA 时 q/k/v 都是 `(B, T, d_model)`；MQA 时 k/v 是 `(B, T, d_model // n_heads)`；GQA 时 k/v 是 `(B, T, d_model // n_kv_heads)`——注意这里指的是**每 token 的特征宽度**，而非头数。

**计算侧（复制发生地）**——[olmo/model.py:L569-L577](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L569-L577)：SDPA 分支开头先断言 `num_q_heads % num_kv_heads == 0`，然后：

```python
k = k.repeat_interleave(num_q_heads // num_kv_heads, dim=1, output_size=num_q_heads)
v = v.repeat_interleave(num_q_heads // num_kv_heads, dim=1, output_size=num_q_heads)
```

（见 [olmo/model.py:L576-L577](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L576-L577)，k 与 v 都复制到 `num_q_heads` 个头。）`repeat_interleave(g, dim=1)` 沿头维度把每个 KV 头连续复制 \( g \) 份：`[k0, k1]` → `[k0, k0, k0, k1, k1, k1]`（g=3 的例子）。**连续复制**是语义正确的做法——第 \( i \) 个 Q 头必须配第 \( \lfloor i/g \rfloor \) 个 KV 头，`repeat_interleave` 恰好给出这个配对（若是 `repeat`（平铺）就变成 `k0,k1,k0,k1...`，头配对就乱了）。

**不复制的一侧**——对照 [olmo/model.py:L564-L568](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L564-L568) 的 flash 分支与 [olmo/model.py:L548-L563](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L548-L563) 的 varlen 分支：都没有任何头复制代码，因为 `flash_attn_func` / `flash_attn_varlen_func` 原生接受 `nheads != n_kv_heads` 的输入。

**RoPE 与 GQA 的兼容性**——[olmo/model.py:L298-L305](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L298-L305)：`rotate_half` 只在**头内部**（`hs` 维度）做配对旋转，完全不碰头维度，所以 RoPE 天然兼容任意 KV 头数——这呼应 u3-l3 讲过的「RoPE 作用于头维度故 GQA 下通用」。

**官方测试**——[tests/model_test.py:L237-L244](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/model_test.py#L237-L244)：`test_flash_attn` 用参数化把 `attention_mode` 映射成三档头数——`"mha"` → `n_kv_heads = n_heads`、`"mqa"` → `n_kv_heads = 1`、`"gqa"` → `n_kv_heads = n_heads // 2`，并在 [tests/model_test.py:L264-L279](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/model_test.py#L264-L279) 断言「开/关 flash-attn 的两个模型 logits 一致」。这正说明：三条分支只是性能取舍，**数学上必须等价**。

#### 4.2.4 代码实践

**实践目标**：构建一个 GQA 小模型（`flash_attention=False`，走 SDPA 分支），观察投影变窄、头复制与输出形状。

**操作步骤**（示例代码）：

```python
import torch
from olmo.config import ModelConfig
from olmo.model import OLMo

def make(n_kv_heads):
    torch.manual_seed(0)
    cfg = ModelConfig(
        d_model=64, n_heads=4, n_kv_heads=n_kv_heads, n_layers=2,
        vocab_size=512, embedding_size=None, max_sequence_length=64,
        rope=True, flash_attention=False,      # 强制走 SDPA 分支
        attention_dropout=0.0, residual_dropout=0.0, embedding_dropout=0.0,
        init_device="cpu",
    )
    return OLMo(cfg).eval()

gqa = make(n_kv_heads=2)      # GQA：每 2 个 Q 头共享 1 个 KV 头
mha = make(n_kv_heads=None)   # MHA 基线

blk = gqa.transformer.blocks[0]
print("fused_dims:", blk.fused_dims)            # 预期 (64, 32, 32)
print("att_proj:", blk.att_proj.weight.shape)    # 预期 torch.Size([128, 64])
print("MHA att_proj:", mha.transformer.blocks[0].att_proj.weight.shape)  # (192, 64)
print("GQA 参数量:", gqa.num_params(), " MHA 参数量:", mha.num_params())

ids = torch.randint(0, 512, (2, 10))
out = gqa(input_ids=ids)
print("logits:", out.logits.shape)               # 预期 (2, 10, 512)

# 微观验证：repeat_interleave 与「共享」等价
q = torch.randn(1, 4, 3, 8)   # (B, 4 个 Q 头, T=3, hd=8)
k = torch.randn(1, 2, 3, 8)   # (B, 2 个 KV 头, T, hd)
v = torch.randn(1, 2, 3, 8)
r1 = blk._scaled_dot_product_attention(q, k, v, is_causal=True)
r2 = torch.nn.functional.scaled_dot_product_attention(
    q, k.repeat_interleave(2, dim=1), v.repeat_interleave(2, dim=1), is_causal=True
)
print("两种算法一致:", torch.allclose(r1, r2))
```

**需要观察的现象**：

1. `fused_dims = (64, 32, 32)`：q 占 64 维（4 头 × 16），k/v 各只占 32 维（2 头 × 16）。
2. `att_proj.weight` 形状 `(128, 64)`，而 MHA 是 `(192, 64)`——K/V 投影合计从 128 维缩到 64 维。
3. GQA 模型总参数量小于 MHA（差异全部来自每个 block 的 `att_proj`；`attn_out`、MLP、嵌入不受影响）。
4. `logits` 形状 `(2, 10, 512)`——GQA 不改变输入输出接口。
5. 微观验证输出 `True`——block 内部（自动复制）与手工显式复制再调 SDPA 完全一致。

**预期结果**：以上 5 条全部成立。第 5 条在 float32 CPU 上是精确等式（`atol=1e-6` 级别）。若把 `n_kv_heads` 改成 1（MQA），`fused_dims` 变 `(64, 16, 16)`，可再跑一遍确认。

**注意**：若安装了 flash-attn 且把 `flash_attention=True`，同一模型会走分支 2；`test_flash_attn`（[tests/model_test.py:L206-L279](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/model_test.py#L206-L279)）在 GPU 上验证两种路径 logits 一致，该测试需要 CUDA，待本地验证。

#### 4.2.5 小练习与答案

**练习 1**：把 `n_kv_heads=3`、`n_heads=4` 传给 `ModelConfig` 会发生什么？

**答案**：配置能通过（`effective_n_kv_heads` 只做归一化不校验整除性），模型构建也能完成（`fused_dims` 是 `(64, 48, 48)`，形状合法）；但第一次 forward 走到 SDPA 分支时，[olmo/model.py:L574-L575](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L574-L575) 的断言 `num_q_heads % num_kv_heads == 0` 失败（4 % 3 != 0），抛 `AssertionError`。校验时机在计算时而非构建时——这是阅读源码时容易踩的坑。

**练习 2**：为什么用 `repeat_interleave` 而不是 `repeat`（tile）？

**答案**：GQA 的配对关系是「第 \( i \) 个 Q 头 → 第 \( \lfloor i/g \rfloor \) 个 KV 头」。`repeat_interleave(g, dim=1)` 生成 `[k0×g, k1×g, ...]`，与该配对一致；`repeat`（平铺）生成 `[k0, k1, ..., k0, k1, ...]`，会把前一半 Q 头错误地配到所有不同的 KV 头上。张量形状不变但语义完全错乱，且不会报任何错——属于最危险的静默 bug。

**练习 3**：KV Cache 的显存收益：序列长 \( T \)、层数 \( L \)、头维 \( d_h \)、float16 存储，MHA 与 GQA（\( n_{kv} = n_h/4 \)）各占多少？

**答案**：KV Cache 每层存 K、V 两个张量，共 \( 2 \cdot n_{kv} \cdot T \cdot d_h \cdot 2 \) 字节；乘以层数：

\[ \text{MHA: } 4 n_h T d_h L \text{ 字节}, \qquad \text{GQA: } 4 n_{kv} T d_h L = n_h T d_h L \text{ 字节} \]

GQA 降到 1/4。这就是推理服务普遍采用 GQA 的直接动机。

---

### 4.3 文档掩码：`doc_lens` 驱动 `flash_attn_varlen`

#### 4.3.1 概念说明

回忆 u2-l2：MemMapDataset 把 token 流按 `chunk_size`（等于模型最大序列长度）切成训练实例，**实例边界与文档边界无关**——一个 2048 token 的实例里通常塞着好几篇文档。如果不做特殊处理，因果注意力下「后面的文档」会注意到「前面的文档」，造成跨文档信息泄漏，模型学到不真实的上下文依赖。

**文档掩码（document masking / intra-document masking）** 的目标：每个 token 只对自己所属文档之内的位置做注意力（文档内部仍是因果的），文档之间彻底隔离。

实现上有两条路：

1. **物化掩码**：构造一个 \( T \times T \) 的 0/负无穷矩阵表达「同文档且因果才可见」，走 SDPA 分支。概念简单，但显存 \( O(T^2) \)，且与 padding 掩码合并时容易出数值问题。
2. **变长内核**（OLMo 的选择）：把整个 batch 的 token 摊平成一维流，把「每个文档的长度」告诉 `flash_attn_varlen_func`，由 kernel 在文档边界处切分注意力——不物化任何 \( T \times T \) 矩阵，显存 \( O(T) \)。

这条链路上的数据契约（呼应 u2-l5 的「批字典」）是：`doc_lens` 形状 `(batch_size, max_docs)`，每行是「该实例中各文档的 token 数」（0 用于补齐）；`max_doc_lens` 是一个列表，第 \( i \) 个元素为第 \( i \) 个实例的最大文档长度。

#### 4.3.2 核心流程

`doc_lens` 从数据到 kernel 的完整旅程：

1. **生产**：`MemMapDataset.__getitem__` 用 EOS token 把 `input_ids` 切成文档，产出每实例的 `doc_lens`（[olmo/data/memmap_dataset.py:L219](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/memmap_dataset.py#L219)，实现在 [olmo/data/util.py:L122](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/util.py#L122)）。
2. **整理成批**：`DataCollator` 把各实例的 `doc_lens` 右侧补 0 到统一的 `max_docs`，堆叠为 `(B, max_docs)`；同时收集每个实例的 `max_doc_lens`（[olmo/data/collator.py:L110-L115](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/collator.py#L110-L115)、[L133-L136](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/collator.py#L133-L136)）。
3. **注入模型**：训练循环的 `model_forward` 用 `batch.get("doc_lens")` / `batch.get("max_doc_lens")` 传给 `OLMo.forward`（[olmo/train.py:L735-L741](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L735-L741)）——键不存在时自然为 `None`，功能默认关闭。
4. **格式转换**：`forward` 里 `max_doc_len = max(max_doc_lens)`，`cu_doc_lens = get_cumulative_document_lengths(doc_lens)`（[olmo/model.py:L1310-L1314](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1310-L1314)）。
5. **逐层下发**：`max_doc_len` 与 `cu_doc_lens` 作为参数穿过 block 循环（[olmo/model.py:L1384-L1411](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1384-L1411)）与 `OLMoBlockGroup`（[olmo/model.py:L1019-L1056](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1019-L1056)），到达每层的 `_scaled_dot_product_attention`。
6. **kernel 执行**：分支 1 摊平 + 调 `flash_attn_varlen_func`（4.1 精读过），每个文档独立做因果注意力。

`get_cumulative_document_lengths` 的转换举例。设 batch 有两个实例，`doc_lens = [[3, 2, 0], [4, 0, 0]]`（实例 1 含两篇文档长 3、2，补了一个 0；实例 2 含一篇长 4 的文档）：

1. `masked_select(doc_lens != 0)` 按行优先取出非零长度：`[3, 2, 4]`——补齐用的 0 被剔除，真实文档依 batch 顺序排成一维；
2. `cumsum` 得 `[3, 5, 9]`；
3. 前面拼一个 0 得 `cu_doc_lens = [0, 3, 5, 9]`。

含义：把 batch 的 9 个 token 看成一条一维流，第 0–2 个 token 是文档 A、第 3–4 个是文档 B、第 5–8 个是文档 C。`flash_attn_varlen_func` 拿到 `(total_tokens, nheads, headdim)` 的摊平张量与这组边界，就为每个文档独立计算因果注意力。`max_doc_len = max(max_doc_lens) = 3` 供 kernel 做块调度。

#### 4.3.3 源码精读

**转换函数**——[olmo/torch_util.py:L150-L160](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py#L150-L160)：

```python
def get_cumulative_document_lengths(doc_lens: torch.Tensor) -> torch.Tensor:
    return torch.cat(
        [
            torch.tensor([0], dtype=torch.int32, device=doc_lens.device),
            torch.cumsum(doc_lens.masked_select(doc_lens != 0), 0, dtype=torch.int32),
        ]
    )
```

两行核心：`masked_select` 剔除补零、`cumsum` 变累积边界，再在开头补 0——flash-attn varlen 接口的惯例是「段起始位置数组」。dtype 固定 `int32`（kernel 要求）。

**forward 入口**——[olmo/model.py:L1263-L1314](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1263-L1314)：`doc_lens`（形状 `(batch_size, max_docs)`）与 `max_doc_lens` 是 `forward` 的显式参数（docstring 在 [L1295-L1297](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1295-L1297)）；两者**必须同时提供**才启用文档掩码（L1312 的条件是 `doc_lens is not None and max_doc_lens is not None`），只给一个会被静默忽略——排查问题时先检查是不是漏传了 `max_doc_lens`。

**分支内的两个硬约束**——[olmo/model.py:L548-L550](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L548-L550)：

- `assert self.flash_attn_varlen_func is not None, "flash-attn is required for document masking"`：没装 flash-attn（或 `flash_attention=False`，导入根本不会发生，见 [olmo/model.py:L469-L481](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L469-L481)）时传 `doc_lens` 直接断言失败。
- `assert attn_mask is None`：文档掩码与显式注意力偏置互斥。结合 4.1 的分支顺序：**文档掩码批次不能带 padding 偏置**（padding 由 collator 的截断对齐避免——变长样本在打包成 chunk 时已是定长）。

**摊平细节**——[olmo/model.py:L551-L563](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L551-L563)：进入分支时 q/k/v 的逻辑形状是 `(B, 头数, T, hd)`，而 `flash_attn_varlen_func` 要的是 `(总 token 数, 头数, hd)`。代码先 `transpose(1, 2)` 回到 `(B, T, 头数, hd)`，再 `view(B * T, -1, D)` 把前两维合并摊平。为什么这里的 `view` 能成功？`view` 只对内存布局兼容的张量合法，而 q/k/v 在 `attention()` 里正是从 `(B, T, C)` 经 `view(...).transpose(1, 2)` 得到的（4.1.3 精读过）——数据从未搬动，物理布局本来就是 `(B, T, 头数, hd)`；分支 1 的 `transpose(1, 2)` 让逻辑形状与物理布局重新对齐，`view` 自然可用。随后 `cu_doc_lens` 被同时用作 query 段与 key 段的边界（L556-L557 各传一次），`max_doc_len` 同样传两次（L558-L559），`causal=is_causal` 让每个文档内部保持因果。想亲眼确认这条布局链条的读者，可以单独实验 `x.view(B, T, nh, hs).transpose(1, 2).transpose(1, 2).view(B * T, nh, hs)` 是否成功、对比只做一次 `transpose(1, 2)` 时是否报 `RuntimeError`——这是理解 PyTorch `view` 连续性要求的最小实验。

**Llama block 的拒绝**——[olmo/model.py:L899-L902](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L899-L902)：`OLMoLlamaBlock._scaled_dot_product_attention` 对文档掩码抛 `NotImplementedError`。想用文档掩码，block 类型必须是 sequential（`BlockType` 的机制在 u3-l5）。

**消费端**——[olmo/train.py:L731-L741](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L731-L741)：`model_forward` 里 `doc_lens=batch.get("doc_lens"), max_doc_lens=batch.get("max_doc_lens")`——批字典里没有这些键（例如数据源没有 `generate_doc_lens`）时传 `None`，整条链路自然关闭。这体现了 u2-l5 讲过的「批字典按需携带字段」的设计。

**生产端**——[olmo/data/memmap_dataset.py:L219](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/memmap_dataset.py#L219)：`MemMapDataset.__getitem__` 在 `generate_doc_lens=True` 时调 `get_document_lengths(input_ids, self._eos_token_id)`（定义于 [olmo/data/util.py:L122](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/util.py#L122)），按 EOS 位置切分出每篇文档的长度——呼应 u2-l3 讲过的「预 tokenize 时每篇文档末尾补一个 EOS，构成 token 流中唯一的文档边界」。

#### 4.3.4 代码实践

**实践目标**：在没有 flash-attn 的 CPU 环境下，① 触发并理解分支 1 的断言；② 用手工构造的「块对角因果偏置」走 SDPA 分支，等价复现文档掩码的隔离语义；③ 有 GPU + flash-attn 时跑真正的 varlen 路径。

**操作步骤**（示例代码）：

```python
import torch
from olmo.config import ModelConfig
from olmo.model import OLMo
from olmo.torch_util import get_cumulative_document_lengths

torch.manual_seed(0)
cfg = ModelConfig(
    d_model=64, n_heads=4, n_layers=2, vocab_size=512,
    embedding_size=None, max_sequence_length=64, rope=True,
    flash_attention=False,                # CPU 环境 → varlen 分支必然断言失败
    attention_dropout=0.0, residual_dropout=0.0, embedding_dropout=0.0,
    init_device="cpu",
)
model = OLMo(cfg).eval()
T = 8
ids = torch.randint(0, 512, (1, T))

# ① 观察分支 1 的硬约束：没装 flash-attn 时传 doc_lens 会怎样？
doc_lens = torch.tensor([[4, 4]])
try:
    model(input_ids=ids, doc_lens=doc_lens, max_doc_lens=[4, 4])
except AssertionError as e:
    print("断言触发:", e)   # 预期 "flash-attn is required for document masking"

# ② 手工构造块对角因果偏置，从 SDPA 分支复现文档隔离语义
doc_of_token = torch.tensor([0, 0, 0, 0, 1, 1, 1, 1])   # 前 4 个 token 属文档 A，后 4 个属文档 B
pos = torch.arange(T)
causal = pos.view(-1, 1) >= pos.view(1, -1)            # j <= i 才可见
same_doc = doc_of_token.view(-1, 1) == doc_of_token.view(1, -1)
neg = torch.finfo(torch.float).min
bias = torch.where(causal & same_doc, 0.0, neg).view(1, 1, T, T)

# 变异文档 A 的内容，文档 B 的 token 保持不变
ids2 = ids.clone()
ids2[0, :4] = torch.randint(0, 512, (4,))

h1 = model(input_ids=ids,  attention_bias=bias, output_hidden_states=True).hidden_states[-1]
h2 = model(input_ids=ids2, attention_bias=bias, output_hidden_states=True).hidden_states[-1]
h3 = model(input_ids=ids2, output_hidden_states=True).hidden_states[-1]  # 不加文档偏置

print("加文档掩码：文档B(后4位置)不变:", torch.allclose(h1[0, 4:], h2[0, 4:], atol=1e-5))
print("不加掩码：  文档B(后4位置)改变:", not torch.allclose(h2[0, 4:], h3[0, 4:], atol=1e-5))
print("加文档掩码：文档A(前4位置)改变:", not torch.allclose(h1[0, :4], h2[0, :4], atol=1e-5))

# ③ 对照官方转换函数的语义
print("cu_doc_lens:", get_cumulative_document_lengths(torch.tensor([[3, 2, 0], [4, 0, 0]])))
# 预期 tensor([0, 3, 5, 9], dtype=torch.int32)
```

**需要观察的现象**：

1. ① 打印 `断言触发: flash-attn is required for document masking`——证明分支 1 对运行环境的硬要求，也证明 `flash_attention=False` 时 `flash_attn_varlen_func` 根本不会被赋值。
2. ② 三个布尔值依次为 `True / True / True`：
   - 加了文档掩码后，**改文档 A 不影响文档 B 的 hidden states**（隔离生效）；
   - 不加掩码时，改文档 A 会改变文档 B 的输出（跨文档泄漏存在）；
   - 文档 A 自身的输出当然随内容改变（隔离不是互相看不见自己）。
3. ③ 打印 `tensor([0, 3, 5, 9], dtype=torch.int32)`——与 4.3.2 的手工推演一致。

**预期结果**：如上。② 的理论依据：`attention_bias` 是 float 张量，`forward` 会把它原样传给 SDPA 作为 `attn_mask`（本讲 4.1 精读过），`finfo.min` 位置在 softmax 后权重为 0。注意手工掩码必须用 `torch.finfo(torch.float).min` 而不是 `float("-inf")`——SDPA 遇 `-inf` 可能产生 NaN（[olmo/model.py:L1373-L1376](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1373-L1376) 的注释明确警告了这一点）。

**GPU + flash-attn 环境（待本地验证）**：把 `flash_attention=True`、`init_device="cuda"`，模型与输入搬到 GPU（flash-attn 要求 fp16/bf16），直接调用：

```python
out_varlen = model(input_ids=ids, doc_lens=torch.tensor([[4, 4]]), max_doc_lens=[4, 4])
```

预期现象：不传 `attention_mask`、不传 `attention_bias`（分支 1 的 `assert attn_mask is None` 要求），走真正的 `flash_attn_varlen_func` 路径；其输出应与 ② 中手工偏置的结果在浮点容差内一致（两者数学等价，实现不同）。完整对照可参考 [tests/model_test.py:L206-L279](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/model_test.py#L206-L279) 对 flash/非 flash 等价性的断言方式。本实践无 GPU 时停在 ①②③ 即可，③ 之后的 varlen 部分待本地验证。

#### 4.3.5 小练习与答案

**练习 1**：`doc_lens` 与 `max_doc_lens` 只传其中一个会发生什么？为什么要设计成「必须成对」？

**答案**：`forward` 在 [olmo/model.py:L1312](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1312) 用 `and` 连接两个条件，只传一个时 `max_doc_len`/`cu_doc_lens` 保持 `None`，文档掩码**静默关闭**，模型照常训练——没有任何报错。成对设计的原因：`cu_doc_lens` 描述「文档边界在哪」，`max_doc_len` 供 kernel 做调度（单段最大长度），两者缺一不可；而静默关闭的坑需要靠「训练日志中 doc_lens 相关统计」或单元测试来防。

**练习 2**：为什么文档掩码不沿用「物化 \( T \times T \) 偏置」的方案（就像 4.3.4 实践 ② 那样），而要依赖 flash-attn varlen？

**答案**：功能上两者等价，工程上差异巨大：物化偏置显存 \( O(T^2) \)（T=4096 时一个 head 一份就是千万级元素，乘 batch、乘头数），且大 dtype.min 矩阵参与 AMP 转换易踩 NaN 问题；varlen 只需要一维的 `cu_doc_lens`（\( O(\text{docs}) \)）和 `max_doc_len`，完全交给 kernel 处理。代价是引入 flash-attn 硬依赖（GPU 才能装）且不支持与显式 attn_mask 叠加——典型的空间换依赖取舍。

**练习 3**：`doc_lens = [[5, 0], [3, 2]]`，`max_doc_lens = [5, 3]`。求 `cu_doc_lens` 与 `max_doc_len`，并说明 batch 里每个 token 各属于哪个文档。

**答案**：`masked_select` 取 `[5, 3, 2]`，`cumsum` 得 `[5, 8, 10]`，补首 0：`cu_doc_lens = [0, 5, 8, 10]`；`max_doc_len = max(5, 3) = 5`。token 流共 10 个：位置 0–4（实例 1）是文档 1；位置 5–7（实例 2 前半）是文档 2；位置 8–9（实例 2 后半）是文档 3。kernel 为这三段各自独立计算因果注意力。

---

## 5. 综合实践

**任务：给一个「双文档打包序列」做注意力隔离审计。** 把本讲三块知识串起来：用 GQA 模型 + 文档掩码（CPU 下用等价的手工偏置），验证文档隔离语义，并量化 GQA 的参数收益。

```python
import torch
from olmo.config import ModelConfig
from olmo.model import OLMo

torch.manual_seed(42)

def build(n_kv_heads):
    cfg = ModelConfig(
        d_model=64, n_heads=4, n_kv_heads=n_kv_heads, n_layers=2,
        vocab_size=512, embedding_size=None, max_sequence_length=64,
        rope=True, flash_attention=False,
        attention_dropout=0.0, residual_dropout=0.0, embedding_dropout=0.0,
        init_device="cpu",
    )
    return OLMo(cfg).eval()

gqa, mha = build(2), build(None)
print(f"GQA 参数量 {gqa.num_params():,} vs MHA {mha.num_params():,}（差 {mha.num_params()-gqa.num_params():,}）")

T, split = 8, 4                                # 一个实例 = 文档 A(4) + 文档 B(4)
ids = torch.randint(0, 512, (1, T))
doc = torch.tensor([0]*split + [1]*(T-split))
pos = torch.arange(T)
causal = pos.view(-1, 1) >= pos.view(1, -1)
same_doc = doc.view(-1, 1) == doc.view(1, -1)
bias = torch.where(causal & same_doc, 0.0, torch.finfo(torch.float).min).view(1, 1, T, T)

ids_mut = ids.clone(); ids_mut[0, :split] = torch.randint(0, 512, (split,))  # 只改文档 A

with torch.no_grad():
    base   = gqa(input_ids=ids,     attention_bias=bias).logits
    mut    = gqa(input_ids=ids_mut, attention_bias=bias).logits
    nomask = gqa(input_ids=ids_mut).logits

print("隔离生效（B 段 logits 不随 A 改变）:", torch.allclose(base[0, split:], mut[0, split:], atol=1e-5))
print("泄漏存在（无掩码时 B 段 logits 改变）:", not torch.allclose(mut[0, split:], nomask[0, split:], atol=1e-5))
```

**审计清单**：

1. **GQA 收益**（4.2）：打印两个模型的 `num_params()`，差值应恰好等于每层 `att_proj` 的缩减量 × 层数。手算验证：权重部分每层差 \( 2 \cdot (n_h - n_{kv}) \cdot d_h \cdot d_{model} = 2 \times 2 \times 16 \times 64 = 4096 \)；本示例未显式设置 `include_bias`，默认为 `True`（[olmo/config.py:L385](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L385)），`att_proj` 的 bias 也随输出宽度从 192 缩到 128、再差 64；故每层合计 4160、两层共 8320。若对不上，检查 `attn_out`、MLP 与嵌入是否被误算（它们都不随 KV 头数变）。
2. **隔离语义**（4.3）：`True / True`。思考：为什么文档 A（前 4 个位置）的 logits 在有无掩码两种情况下都随自身内容改变，而文档 B 的行为却截然不同？
3. **分支确认**（4.1）：在 `gqa.transformer.blocks[0]` 上检查 `flash_attn_func is None`；给同一模型传 `attention_mask`（全 1），确认与不传时 logits 一致——掩码的「无操作」路径。
4. **进阶（待本地验证，需 GPU + flash-attn）**：设 `flash_attention=True`，直接传 `doc_lens=torch.tensor([[4,4]])`、`max_doc_lens=[4,4]` 走真 varlen 分支，与手工偏置的输出对比，验证两条路径数学等价。

## 6. 本讲小结

- `OLMoBlock.attention()` 是共享的「装配线」：QK-norm → 多头重排（q 按 `n_heads`、k/v 按 `effective_n_kv_heads`）→ KV Cache 拼接 → RoPE → 偏置整理，真正的计算交给可被子类重写的 `_scaled_dot_product_attention`。
- 计算分支按优先级三选一：文档掩码（`flash_attn_varlen_func`）> 普通 FlashAttention（`flash_attn_func`，要求无 attn_mask）> PyTorch SDPA 兜底；`flash_attention=True` 但包未安装时**静默**退到 SDPA。
- GQA 由 `n_kv_heads` 配置（`None`=MHA、1=MQA、中间值=GQA）：投影层用 `fused_dims` 变窄，SDPA 分支用 `repeat_interleave`（连续复制，保持头配对语义）把 KV 头扩展到与 Q 对齐；flash-attn 原生支持 GQA 无需复制；RoPE 作用于头维度，天然兼容。
- 文档掩码防止打包序列跨文档泄漏：`doc_lens`/`max_doc_lens` 必须成对传入，经 `get_cumulative_document_lengths` 变成一维累积边界 `cu_doc_lens`，由 varlen kernel 按文档独立计算因果注意力；硬约束是需要 flash-attn 且不能叠加显式 attn_mask，Llama block 直接 `NotImplementedError`。
- 掩码数值安全的两条纪律：偏置用 `finfo.min` 而非 `-inf`（SDPA 遇 `-inf` 出 NaN），AMP 降精度后用 `ensure_finite_` 兜底。
- RoPE 在 Cache 拼接之后施加——KV Cache 存未旋转的 K，每步对整段重旋转，与 HF「先旋转再缓存」不同但等价。

## 7. 下一步学习建议

本讲读完，注意力这一层已经通透。下一讲 **u3-l5（Block 形态）** 会把镜头拉远：对比 `OLMoSequentialBlock` 与 `OLMoLlamaBlock` 的归一化位置（pre/post-norm）与投影组织差异，以及 `OLMoBlockGroup` 如何按 `block_group_size` 把多个 block 打组配合 FSDP——你在本讲见过的「Llama block 重写 `_scaled_dot_product_attention`」正是那里的主角之一。

再往后，**u3-l6（forward 全流程与 KV Cache）** 把本讲 4.1 提到的 `use_cache`/`layer_past`/`present` 串成完整的增量解码故事，并解释 `attention_bias` 的切片窗口 `[:, :, key_len - query_len : key_len, :key_len]` 在两步生成中如何工作。

建议顺带阅读的源码：

- [olmo/data/util.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/util.py) 的 `get_document_lengths`——doc_lens 生产端的另一半。
- [tests/model_test.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/model_test.py) 的 `test_forward` / `test_flash_attn` / `test_generate`——官方对「三条分支数学等价」的完整断言方式。
