# 注意力实现：SDPA、FlashAttention、GQA 与文档掩码

## 1. 本讲目标

上一讲（u3-l3）我们解决了「注意力如何感知位置」的问题。本讲继续向下钻一层，钻到注意力计算本身。学完本讲，你应该能够：

1. 读懂 `OLMoBlock.attention()` 这条所有 block 共用的注意力主入口：头重排、KV Cache 拼接、bias 切片、分支分发，一条不漏。
2. 说清 `_scaled_dot_product_attention()` 三条分支（flash_attn_varlen 文档掩码 → flash_attn_func → PyTorch SDPA）的**选择条件**，以及 `flash_attention=True` 但没装 flash-attn 包时会发生什么。
3. 理解 GQA（分组查询注意力）：`n_kv_heads` 如何让 q 头数多于 kv 头数、`effective_n_kv_heads` 如何推断、SDPA 分支为什么必须 `repeat_interleave` 而 flash-attn 不用。
4. 掌握文档掩码（document masking）：`doc_lens`/`max_doc_lens` 如何从数据集一路流到 `flash_attn_varlen`，从而让打包进同一个 chunk 的多篇文档互不「看见」。

## 2. 前置知识

本讲会用到以下概念，不熟悉的读者请先补课：

- **缩放点积注意力**：这是 transformer 的核心运算，公式为

  \[ \mathrm{Attention}(Q,K,V)=\mathrm{softmax}\!\left(\frac{QK^{\top}}{\sqrt{d_h}}+B\right)V \]

  其中 \(d_h\) 是每个注意力头的维度（head_dim，OLMo 中等于 `d_model / n_heads`），\(B\) 是加性注意力偏置（可以为空）。上一讲讲过的 causal 偏置和 ALiBi，就是以 \(B\) 的形式进入这个公式的。
- **头（head）与 head_dim**：多头注意力把 \(d_{model}\) 维向量切成 \(n\) 个头并行计算，每个头维度 \(d_h = d_{model}/n\)。本讲大量操作「把张量在第 1 维（头维度）上重排」，请先在脑中建立 `(B, 头数, T, 头维)` 这个四维形状直觉。
- **KV Cache**：自回归解码时，已生成 token 的 K、V 可以缓存复用，只需计算新 token 的 q/k/v。缓存大小与 **kv 头数**成正比——这正是 GQA 存在的理由。
- **MHA / MQA / GQA 谱系**：标准多头注意力（MHA）中 q 头数 = kv 头数；多查询注意力（MQA）让所有 q 头共享 1 个 kv 头（缓存最小但质量易掉）；分组查询注意力（GQA）折中——\(g\) 个 q 头共享 1 个 kv 头。Llama 2/3 与 OLMo-2 均采用 GQA。
- **SDPA**：`torch.nn.functional.scaled_dot_product_attention`，PyTorch 内置的融合注意力算子，会按硬件自动选后端（flash / memory-efficient / math）。
- **FlashAttention**：通过分块（tiling）计算使注意力**从不物化** \(T\times T\) 的分数矩阵，从而把显存占用从 \(O(T^2)\) 降到 \(O(T)\)，同时减少 HBM 读写。`flash_attn_func` 处理等长定长序列，`flash_attn_varlen_func` 处理「一个 batch 里长度不一」的变长序列——后者是本讲文档掩码的主角。
- **打包（packing）与文档边界**：预训练数据按 `chunk_size` 切块（见 u2-l2），一个 chunk 里往往装着多篇以 EOS 分隔的文档。如果不加干预，第二篇文档的 token 会「看到」第一篇文档的内容。文档掩码就是把这些跨文档的注意力也屏蔽掉。

另外请回忆 u3-l1 与 u3-l3 的两个结论：注意力偏置等中间量存放在普通 dict 的 `BufferCache` 中而非 `register_buffer`；causal 偏置用 `torch.finfo(dtype).min` 而非 `-inf`，防止 AMP 下产生 NaN。

## 3. 本讲源码地图

| 文件 | 本讲关注的内容 |
| --- | --- |
| `olmo/model.py` | 主战场：`OLMoBlock.attention()`（L588-654）、`_scaled_dot_product_attention()`（L533-586）、block 的 qkv 投影与 forward、`OLMo.forward` 中 doc_lens 的处理与逐 block 透传、`OLMoLlamaBlock` 的朴素注意力实现 |
| `olmo/config.py` | `n_kv_heads`（L252-258）、`flash_attention`（L324）、`attention_dropout`（L329）、`effective_n_kv_heads` 属性（L477-496） |
| `olmo/torch_util.py` | `get_cumulative_document_lengths()`（L150-160）：doc_lens 到 varlen 边界的换算；`ensure_finite_()`（L81-89） |
| `olmo/data/util.py` | `get_document_lengths()`（L122-130）：按 EOS 切出每篇文档长度 |
| `olmo/data/collator.py` | 把各样本的 `doc_lens` 补 0 对齐并堆进批（L111-115、L133-136） |
| `olmo/data/memmap_dataset.py` | `generate_doc_lengths` 开关下产出 `out["doc_lens"]`（L217-219） |
| `olmo/train.py` | `Trainer.model_forward()` 把批里的 doc_lens 传给模型（L731-741） |
| `tests/model_test.py` | 官方对 mha/mqa/gqa 与 flash-attn 的等价性断言（L202 起） |

## 4. 核心概念与源码讲解

本讲对应三个最小模块：**注意力计算**（attention 方法与三条分支）、**GQA**（kv 头数少于 q 头数）、**文档掩码**（doc_lens 驱动的 varlen 注意力）。

### 4.1 注意力计算：`OLMoBlock.attention()` 与分支分发

#### 4.1.1 概念说明

`attention()` 是两种 block（sequential 和 llama）**共用**的注意力入口：`OLMoLlamaBlock` 继承它而不重写（重写的只是 `_scaled_dot_product_attention`）。它负责把 block forward 已经算好的 q/k/v 三份张量，加工成最终的注意力输出。它解决三件事：

1. **形状统一**：q/k/v 进来时是 `(B, T, ·)` 的「批-序列-特征」排布，注意力算子需要「批-头-序列-头维」排布。
2. **推理加速**：拼接上一层的 KV Cache（`layer_past`）、按需返回本层缓存（`present`）。
3. **后端分发**：在 FlashAttention 与 PyTorch SDPA 之间选择实现，并把文档掩码参数一路带下去。

#### 4.1.2 核心流程

`attention()` 的执行流程（每一步都对应下文源码）：

```text
输入 q, k, v: (B, T, C)          # C 对 q 是 d_model；对 GQA 的 k/v 是更窄的 kv 宽度
  1. 可选 QK-norm（attention_layer_norm 开启时对 q、k 各做一次归一化）
  2. view + transpose → q: (B, n_heads, T, hs)；k, v: (B, n_kv_heads, T, hs)
  3. 若 layer_past 非空：k、v 与缓存在序列维（dim=-2）上拼接
  4. 若 use_cache：present = (k, v)，作为本层新缓存返回
  5. 若开启 RoPE：对 q、k 施加旋转位置编码（上一讲）
  6. 若 attention_bias 非空：按 (key_len - query_len) 切片并转换 dtype
  7. 调 _scaled_dot_product_attention() 做三选一分发
  8. 合并各头输出 → (B, T, C) → attn_out 线性投影 → 返回 (att, present)
```

第 7 步的三选一是本模块的灵魂，条件如下（按优先级）：

| 优先级 | 条件 | 走的分支 |
| --- | --- | --- |
| 1 | `max_doc_len` 与 `cu_doc_lens` 都非 None | `flash_attn_varlen_func`（文档掩码，要求 `attn_mask is None` 且装有 flash-attn） |
| 2 | `flash_attn_func` 非 None **且** `attn_mask is None` | `flash_attn_func`（FlashAttention） |
| 3 | 其余情况 | `F.scaled_dot_product_attention`（SDPA；GQA 需先展开 kv 头） |

注意一个关键开关语义：`is_causal` 由调用方传入，其值是 `attention_bias is None`（见 4.1.3 第 5 个代码点）。也就是说：**没有 bias 时交给算子内置因果掩码；有 bias 时，因果与屏蔽信息全部由 bias 张量自己承载**——这正是上一讲 causal/ALiBi bias 的消费现场。

#### 4.1.3 源码精读

**代码点 1：flash-attn 的导入是「尽力而为」的。** block 构造时，只有 `flash_attention=True` 才尝试导入 flash-attn；导入失败（没装包）会被 `except ModuleNotFoundError: pass` 静默吞掉，两个函数句柄保持 `None`：

[olmo/model.py:L469-L481](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L469-L481)

这段代码的含义：`flash_attention=True` 只是「意向」，实际是否走 flash 分支取决于包是否可用。这决定了本讲实践的观察方式——想知道模型走哪条分支，直接打印 `block.flash_attn_func` 即可。

**代码点 2：头重排。** q/k/v 被 view 成「批-头-序列-头维」。注意 q 用 `n_heads`、k/v 用 `effective_n_kv_heads`——GQA 就在这里分岔（详见 4.2）：

[olmo/model.py:L607-L613](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L607-L613)

`view(B, T, 头数, C // n_heads)` 把特征维拆成「头数 × 头维」，`transpose(1, 2)` 把头维提到批维之后。k/v 的总元素数与投影输出宽度一致，因此即使 kv 宽度只有 q 的一半，view 也能成功。

**代码点 3：layer_past 拼接与 present 返回。** 推理时上一层缓存沿**序列维**（`dim=-2`）拼接到当前 k/v 前面；随后 `present = (k, v)` 就是本层待缓存的新 KV：

[olmo/model.py:L615-L620](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L615-L620)

**代码点 4：RoPE 施加在拼接之后、bias 处理之前**，且作用于整段序列：

[olmo/model.py:L623-L625](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L623-L625)

这个位置对文档掩码有一个重要推论，见 4.3.1。

**代码点 5：bias 的切片与 dtype 治理。** attention_bias 先按 `key_len - query_len : key_len` 切片（增量解码时只取对齐窗口），再交给 `_cast_attn_bias` 做 AMP dtype 对齐——若目标精度更低，`finfo.min` 加 `finfo.min` 会溢出成 `-inf`，SDPA 遇 `-inf` 会算出 NaN，所以转换后必须 `ensure_finite_` 兜底：

[olmo/model.py:L627-L635](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L627-L635)

[olmo/model.py:L516-L531](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L516-L531)

[olmo/torch_util.py:L81-L89](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py#L81-L89)

**代码点 6：分发调用本身。** `is_causal=attention_bias is None` 是理解全部分支的钥匙；dropout 只在训练态生效：

[olmo/model.py:L637-L648](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L637-L648)

**代码点 7：三条分支的完整实现。** 请对照 4.1.2 的表格逐行读：

[olmo/model.py:L533-L586](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L533-L586)

其中 flash 分支把 `(B, 头数, T, 头维)` transpose 成 `(B, T, 头数, 头维)` 喂给 flash-attn（它要求头维在前），算完再转回来：

[olmo/model.py:L564-L568](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L564-L568)

SDPA 分支（else，即既没有文档掩码参数、也没有可用的 flash-attn、或者 flash 可用但传入了 bias）：

[olmo/model.py:L569-L586](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L569-L586)

**代码点 8：合并头并投影输出。** 各头输出 `(B, 头数, T, 头维)` transpose 回 `(B, T, 头数, 头维)` 再 view 回 `(B, T, C)`，最后过 `attn_out` 线性层：

[olmo/model.py:L650-L654](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L650-L654)

**代码点 9：block forward 是怎么调用它的。** 以 `OLMoSequentialBlock` 为例：一个融合的 `att_proj` 同时投影出 q/k/v，`split` 按 `fused_dims` 切开，可选 `clip_qkv` 截断，然后带着 `layer_past`/`use_cache`/文档掩码参数调用 `attention()`（激活检查点的包装先略过，u3-l6 展开）：

[olmo/model.py:L754-L759](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L754-L759)

[olmo/model.py:L762-L784](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L762-L784)

**代码点 10：`OLMoLlamaBlock` 的旁路。** llama 型 block 继承 `attention()` 却**重写**了 `_scaled_dot_product_attention`：文档掩码直接抛 `NotImplementedError`，其余情况走朴素的 matmul + softmax 实现（不走 flash、也不走 SDPA）：

[olmo/model.py:L888-L919](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L888-L919)

[olmo/model.py:L899-L902](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L899-L902)

这说明**文档掩码只支持 sequential block + flash-attn 的组合**。另外一个小细节：基类的文档掩码分支条件是「两者都非 None」（`and`），llama 重写版是「任一非 None 就报错」（`or`），更严格。

#### 4.1.4 代码实践：确认你的模型走哪条分支

**实践目标**：构建一个 CPU 小模型，学会用代码观察「分支三选一」的实际结果，为后续两个模块的实践打底。

**操作步骤**（以下为示例代码，可存为 `/tmp/branch_probe.py` 从项目根目录运行；本机已 `pip install -e .` 的情况下直接 `python /tmp/branch_probe.py`）：

```python
import torch
from olmo.config import ModelConfig
from olmo.model import OLMo

torch.manual_seed(0)
cfg = ModelConfig(
    d_model=128, n_heads=8, n_layers=2,
    vocab_size=512, embedding_size=512,
    rope=True, flash_attention=False, init_device="cpu",
)
model = OLMo(cfg).eval()

block = model.transformer.blocks[0]
print(type(block).__name__)               # OLMoSequentialBlock
print(block.flash_attn_func)              # None → flash 分支不可能命中
print(block.flash_attn_varlen_func)       # None → 文档掩码分支不可能命中

input_ids = torch.randint(0, cfg.vocab_size, (2, 16))
out = model(input_ids, use_cache=True)
print(out.logits.shape)                   # 期望 (2, 16, 512)
k0, v0 = out.attn_key_values[0]
print(k0.shape)                           # 期望 (2, 8, 16, 16) = (B, n_heads, T, head_dim)
```

**需要观察的现象**：

- `block.flash_attn_func` 打印 `None`，因此此模型必然走 SDPA 分支——分支选择在**构造期**就被导入结果决定了大半，在**调用期**再由 `attn_mask` 是否为 None 决定剩余部分。
- `out.attn_key_values[0]` 是第一层的 `(k, v)` 元组，形状 `(B, 头数, T, head_dim)`——这就是 `present` 的庐山真面目。

**预期结果**：两个打印形状分别为 `(2, 16, 512)`（logits 末维是 `embedding_size`，回顾 u3-l1）与 `(2, 8, 16, 16)`。若你的环境装了 flash-attn 且把 `flash_attention` 设为 True，`flash_attn_func` 将不再是 `None`；可以在 GPU 机器上对比。此实践只依赖 CPU 与已安装的 olmo 包，若尚未安装请先执行 `pip install -e .[all]`（见 u1-l1），其余结果待本地验证。

#### 4.1.5 小练习与答案

1. **问**：把配置里 `flash_attention` 设为 `True`，但运行环境没装 `flash-attn` 包，前向会崩吗？
   **答**：不会。构造时的 `try/except ModuleNotFoundError: pass` 会静默放行，`flash_attn_func` 保持 `None`，于是 `elif self.flash_attn_func is not None` 不成立，自动回落 SDPA 分支。代价是没有任何告警——所以要像实践里那样主动打印确认。
2. **问**：`is_causal` 什么时候为 True？为什么这样设计？
   **答**：`attention()` 在调用分发函数时传 `is_causal=attention_bias is None`（[olmo/model.py:L645](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L645)）。bias 为 None 时没有任何张量承载掩码信息，只能靠 SDPA/flash 的内置 causal 标志；bias 非 None 时掩码（含因果结构）全部由 bias 张量表达，内置标志必须关闭以免双重掩码。
3. **问**：为什么 flash 分支要求 `attn_mask is None` 才能命中？
   **答**：`flash_attn_func` 的接口只接受 `causal` 布尔标志，不接受任意的加性 bias 矩阵；OLMo 的 attention_bias 恰是加性矩阵，所以有 bias 时必须回落 SDPA（条件写在 [olmo/model.py:L564](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L564)）。

### 4.2 GQA：用更少的 KV 头省显存

#### 4.2.1 概念说明

GQA（grouped query attention）回答一个纯工程问题：**推理时 KV Cache 太大怎么办**。设层数 \(L\)、批大小 \(B\)、序列长 \(T\)、kv 头数 \(n_{kv}\)、头维 \(d_h\)、每元素字节数 \(s\)，则 KV Cache 显存约为

\[ 2 \cdot L \cdot B \cdot T \cdot n_{kv} \cdot d_h \cdot s \ \text{字节} \]

（因子 2 是 K 和 V 两份。）其中唯一可以动的杠杆就是 \(n_{kv}\)：把 8 个 kv 头减到 2 个，缓存立减为 1/4。训练侧同样受益——att_proj 的 k/v 输出宽度与优化器状态都随 \(n_{kv}\) 线性缩小。代价是表达力下降，GQA 是 MHA（\(n_{kv}=n\)，质量最好）与 MQA（\(n_{kv}=1\)，最省）之间的折中：相邻的 \(g = n_{\text{heads}}/n_{kv}\) 个 q 头共享同一组 kv 头。

OLMo 用一个配置字段表达整个谱系：`n_kv_heads=None` 或 `n_kv_heads=n_heads` 即普通 MHA；`n_kv_heads=1` 即 MQA；中间值即 GQA。

#### 4.2.2 核心流程

GQA 在代码里贯穿三处，串成一条线：

```text
1. 配置层：ModelConfig.n_kv_heads
        ↓（effective_n_kv_heads 属性推断出有效 kv 头数）
2. 投影层：OLMoSequentialBlock.att_proj 的 k/v 输出宽度 = effective_n_kv_heads × head_dim
        ↓（forward 里 split 出「窄」的 k、v）
3. 计算层：attention() 把 k/v view 成 (B, n_kv_heads, T, head_dim)
        ↓
   分两条路：
   a. SDPA 分支：repeat_interleave 把 kv 头「复制」到与 q 头数一致，再算
   b. flash 分支：不复制，直接把不同头数的 q/k/v 交给 flash-attn（原生支持 GQA）
```

#### 4.2.3 源码精读

**代码点 1：配置字段与弃用开关。** `n_kv_heads` 是新式写法，`multi_query_attention` 是旧式布尔开关：

[olmo/config.py:L252-L258](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L252-L258)

[olmo/config.py:L334-L337](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L334-L337)

**代码点 2：`effective_n_kv_heads` 属性做统一仲裁。** 新旧两个开关同时设置且矛盾时在这里抛 `OLMoConfigurationError`：

[olmo/config.py:L477-L496](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L477-L496)

读法：`n_kv_heads=None` 时，旧开关 `multi_query_attention=True` 得 1，否则得 `n_heads`；`n_kv_heads` 非 None 时以它为准，但若旧开关也被显式设置且与之矛盾则报错。

**代码点 3：投影层直接产出「窄」k/v。** sequential block 的 `att_proj` 是一个融合线性层，输出按 `fused_dims` 三段切开——q 段宽 `d_model`，k、v 段各宽 `effective_n_kv_heads × head_dim`：

[olmo/model.py:L689-L697](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L689-L697)

以 `d_model=128, n_heads=8, n_kv_heads=2` 为例：head_dim=16，`fused_dims=(128, 32, 32)`，`att_proj` 输出总宽 192——对比 MHA 的 384，参数量省了一半。

**代码点 4：k/v 按自己的头数重排。** 回看 4.1.3 代码点 2：q 用 `config.n_heads`，k/v 用 `config.effective_n_kv_heads`，从此张量层面就是 `(B, 2, T, 16)` 对 `(B, 8, T, 16)` 的不对等局面：

[olmo/model.py:L607-L613](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L607-L613)

注意 `attention()` 里对 layer_past 的拼接、对 KV Cache 的返回都发生在头数不对等的 k/v 上，所以**缓存的形状天生就是 `(B, n_kv_heads, T, head_dim)`**——GQA 的显存收益自动传导到缓存。

**代码点 5：SDPA 分支的 kv 头展开。** PyTorch 的 SDPA 不接受头数不一致的 q/k/v（代码注释明说），于是用 `repeat_interleave` 沿头维把每个 kv 头复制 \(g\) 份，凑成与 q 相同的头数：

[olmo/model.py:L569-L577](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L569-L577)

`repeat_interleave` 的语义是**连续分组**：`(k0, k0, k0, k0, k1, k1, k1, k1)`，即 q 头 0-3 共享 kv 头 0、q 头 4-7 共享 kv 头 1。展开发生在**前向计算时**，所以省下的是投影参数与 KV Cache，不省这一步的计算量。

**代码点 6：flash 分支不需要展开。** `flash_attn_func` 原生支持 q 头多于 kv 头的输入，`n_heads=8, n_kv_heads=2` 的 q/k/v 直接传即可（[olmo/model.py:L564-L568](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L564-L568) 同 4.1.3 代码点 7）。官方测试对 MHA/MQA/GQA 三种模式逐一验证了 flash 与非 flash 前向的等价性，可作为权威参考：

[tests/model_test.py:L202-L246](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/model_test.py#L202-L246)

[tests/model_test.py:L237-L243](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/model_test.py#L237-L243)

#### 4.2.4 代码实践：构建并验证一个 GQA 小模型

**实践目标**：构建 `n_kv_heads < n_heads` 的 CPU 小模型（`flash_attention=False`，走 SDPA 分支），验证 forward 形状、KV Cache 头数、投影宽度与 `repeat_interleave` 的分组语义。

**操作步骤**（示例代码，接 4.1.4 的环境）：

```python
import torch
from olmo.config import ModelConfig
from olmo.model import OLMo

torch.manual_seed(0)
cfg = ModelConfig(
    d_model=128, n_heads=8, n_kv_heads=2, n_layers=2,
    vocab_size=512, embedding_size=512,
    rope=True, flash_attention=False, init_device="cpu",
)
print(cfg.effective_n_kv_heads)          # 期望 2

model = OLMo(cfg).eval()
att_proj = model.transformer.blocks[0].att_proj
print(att_proj.in_features, att_proj.out_features)   # 期望 128 192（= 128 + 32 + 32）

input_ids = torch.randint(0, cfg.vocab_size, (2, 16))
out = model(input_ids, use_cache=True)
print(out.logits.shape)                   # 期望 (2, 16, 512)
k0, v0 = out.attn_key_values[0]
print(k0.shape)                           # 期望 (2, 2, 16, 16)：kv 头数是 2，不是 8

# 单独验证 repeat_interleave 的「连续分组」语义
k = torch.tensor([10.0, 20.0]).view(1, 2, 1, 1)      # 2 个 kv 头
k_exp = k.repeat_interleave(4, dim=1, output_size=8) # 每个 kv 头复制 4 份
print(k_exp.flatten())
# 期望 tensor([10., 10., 10., 10., 20., 20., 20., 20.])
```

**需要观察的现象**：

- `att_proj.out_features` 从 MHA 的 `3 × d_model = 384` 缩到 `192`；
- KV Cache 第一维形状 `(2, 2, 16, 16)`：头数维是 **2**——GQA 的省显存效果直接体现在缓存形状上；
- `repeat_interleave` 展开后 q 头 0-3 对应 kv 头 0、q 头 4-7 对应 kv 头 1。

**预期结果**：以上注释中的每个期望值。若把 `n_kv_heads` 改为 `1`（MQA），`att_proj.out_features` 应变为 `128 + 16 + 16 = 160`，缓存形状变为 `(2, 1, 16, 16)`。CPU 即可完成，待本地验证。

#### 4.2.5 小练习与答案

1. **问**：`n_kv_heads=1`、`n_kv_heads=None`、`n_kv_heads=n_heads` 分别对应什么注意力形式？
   **答**：分别是 MQA（所有 q 头共享 1 个 kv 头）、MHA（`effective_n_kv_heads` 回退为 `n_heads`，除非旧开关 `multi_query_attention=True`）、MHA（显式写全）。GQA 是 `1 < n_kv_heads < n_heads` 的中间值，如官方测试中的 `n_kv_heads = n_heads // 2`。
2. **问**：GQA 在 SDPA 分支要 `repeat_interleave`，flash 分支为什么不用？
   **答**：`flash_attn_func` 的 kernel 接口原生允许 q 头数多于 kv 头数，直接计算共享映射；而 `F.scaled_dot_product_attention` 要求三者头数一致，只能在进 kernel 前把 kv 头复制到与 q 相同的数目（见 [olmo/model.py:L570-L577](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L570-L577) 的注释与代码）。
3. **问**：GQA 省的是哪部分显存，不省哪部分？
   **答**：省 KV Cache（与 \(n_{kv}\) 成正比）和 att_proj 中 k/v 段的参数与优化器状态；不省注意力主体计算量——SDPA 分支中 kv 头仍被展开成 q 头数后再算，flash 分支中 q 与展开后等价。另外 `attention()` 的输出仍是 `n_heads` 个头拼回 `d_model`，attn_out 不变。

### 4.3 文档掩码：doc_lens 驱动的 flash_attn_varlen

#### 4.3.1 概念说明

预训练时一个 `chunk_size` 长度的训练实例通常打包了多篇以 EOS 分隔的文档（u2-l2、u2-l3）。普通因果注意力下，第二篇文档的每个 token 都能「看见」第一篇文档——这在语义上通常是噪声（两篇文档本无关系），也让梯度跨界流动。文档掩码（intra-document masking）把注意力进一步限制在「**同一篇文档内部 + 因果**」，即块对角的因果掩码。

实现上 OLMo 没有走「构造 (B, 头, T, T) 偏置矩阵」的老路，而是借助 FlashAttention 的 **varlen** 接口：把整个 batch 摊平成一条「拼接了若干变长文档」的序列，用每个文档的起止边界告诉 kernel「文档之间不许看」。这既是掩码语义，也天然规避了 \(T\times T\) 矩阵的显存开销。

两个前置约束必须记住：

- **强依赖 flash-attn**：代码用 `assert` 硬性要求（通常意味着需要 GPU，flash-attn 是 CUDA 实现）；
- **RoPE 位置不重置**：RoPE 在 `_scaled_dot_product_attention` 分发**之前**、按整段序列统一施加（[olmo/model.py:L623-L625](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L623-L625)；位置由 [olmo/model.py:L307-L324](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L307-L324) 按 `key_len` 全局编号）。也就是说文档掩码只屏蔽「可见性」，第二篇文档的位置编号仍从第一篇之后继续排——这是与「每篇文档从 0 重新编号」不同的设计取舍。

#### 4.3.2 核心流程

doc_lens 的完整数据流（从数据集到 kernel）：

```text
1. MemMapDataset.__getitem__（generate_doc_lengths=true 时）
   用 get_document_lengths() 按 EOS 位置切分 → 样本字典 out["doc_lens"]，如 [5, 7]
2. DataCollator
   把批内各样本的 doc_lens 右侧补 0 对齐到 max_docs，堆叠 →
   批字典 doc_lens: (B, max_docs)，max_doc_lens: 每行最大文档长组成的列表
3. Trainer.model_forward
   batch.get("doc_lens") / batch.get("max_doc_lens") 原样传给模型 forward
4. OLMo.forward
   两者都非 None 时：max_doc_len = max(max_doc_lens)；
   cu_doc_lens = get_cumulative_document_lengths(doc_lens)
5. 逐 block 透传 max_doc_len / cu_doc_lens → attention() → _scaled_dot_product_attention()
6. varlen 分支：把 q/k/v 从 (B, 头, T, 头维) 摊平成 (B*T, 头, 头维)，
   连同 cu_doc_lens 边界交给 flash_attn_varlen_func，causal=True
```

`get_cumulative_document_lengths` 的换算是理解第 4→6 步的钥匙。设 `doc_lens = [[5, 7], [3, 9]]`、`T=12`、`B=2`：

- `masked_select(doc_lens != 0)` 剔除补 0 的槽位并按行主序摊平 → `[5, 7, 3, 9]`；
- `cumsum` → `[5, 12, 15, 24]`，即每篇文档在摊平序列中的**结束下标**；
- 前面补 `0` → `[0, 5, 12, 15, 24]`，这就是 varlen API 要求的「累积长度」格式，恰好对应 4 篇文档 `[0,5) [5,12) [12,15) [15,24)`。

由于第 6 步把 batch 摊平成 `B*T` 行（也是行主序），两侧的下标体系完全对齐。注意每个样本行的 doc_lens 之和必须等于该行实际长度，否则边界覆盖不满 `B*T`。

#### 4.3.3 源码精读

**代码点 1：doc_lens 的出生地——按 EOS 切分。** `get_document_lengths` 用 EOS 位置数组做差分得到每篇文档长度；末尾无 EOS 时把最后一个位置补为边界：

[olmo/data/util.py:L122-L130](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/util.py#L122-L130)

MemMapDataset 在 `generate_doc_lengths` 开启（且配置了 eos_token_id）时把它挂进每个样本：

[olmo/data/memmap_dataset.py:L217-L219](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/memmap_dataset.py#L217-L219)

**代码点 2：collator 的对齐与堆叠。** 各样本文档数不同，右侧补 0 到批内最大文档数；同时记录每行的最大文档长度：

[olmo/data/collator.py:L111-L115](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/collator.py#L111-L115)

[olmo/data/collator.py:L133-L136](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/collator.py#L133-L136)

**代码点 3：训练循环的接线。** `model_forward` 用 `batch.get(...)` 按需取出（批里没有就传 None，自动退回普通注意力）：

[olmo/train.py:L731-L741](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L731-L741)

**代码点 4：forward 签名与文档说明。** `doc_lens` 形状 `(batch_size, max_docs)`，`max_doc_lens` 是批内每个实例的最大文档长度序列：

[olmo/model.py:L1253-L1265](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1253-L1265)

[olmo/model.py:L1295-L1297](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1295-L1297)

**代码点 5：换算成 varlen 边界。** 两者都提供才启用文档掩码；`max_doc_len` 取全批最大（varlen 的 `max_seqlen` 只能大不能小）：

[olmo/model.py:L1310-L1314](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1310-L1314)

[olmo/torch_util.py:L150-L160](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py#L150-L160)

**代码点 6：varlen 分支本体。** 三个要点：两个 `assert`（必须装 flash-attn；不能同时给 attn_mask）；`(B, 头, T, 头维)` 先 transpose 再 view 摊平成 `(B*T, 头, 头维)`；q 与 k/v 用同一套 `cu_doc_lens` 和 `max_doc_len`，`causal=is_causal` 保持文档内因果：

[olmo/model.py:L548-L563](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L548-L563)

这里 `is_causal` 仍是 `attention_bias is None`（4.1.3 代码点 6）——启用文档掩码的训练批若不带 padding bias，就是「文档内 + 因果」的组合，符合预训练预期。

**代码点 7：逐层透传。** 单块路径与 block group 路径都把两个参数原样下发到每个 block：

[olmo/model.py:L1384-L1411](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1384-L1411)

[olmo/model.py:L1029-L1052](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1029-L1052)

**代码点 8：不支持清单。** llama block 重写版里直接抛错（条件比基类的 `and` 更严，用 `or`）；基类分支还要求 `attn_mask is None`——padding 掩码与文档掩码不能同时用：

[olmo/model.py:L899-L902](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L899-L902)

#### 4.3.4 代码实践：验证「文档间不互相注意」

**实践目标**：把一段序列切成两篇文档，对比「普通因果注意力」与「文档掩码」两种设置下的隐状态，验证：**第一篇文档的输出完全不变，第二篇文档的输出发生改变**（因为因果性本来就禁止第一篇「看未来」，而第二篇原本能回头看第一篇）。

由于真·文档掩码分支 `assert` 要求 flash-attn（实践中需要 GPU），本实践分 A、B 两部分：A 用 `attention_bias` 在 CPU 上构造**数学等价**的块对角因果掩码（走 SDPA 分支）；B 在有 flash-attn 的环境里走真路径。

**操作步骤 A（CPU 可跑，示例代码）**：

```python
import torch
from olmo.config import ModelConfig
from olmo.model import OLMo

torch.manual_seed(0)
cfg = ModelConfig(
    d_model=128, n_heads=8, n_kv_heads=2, n_layers=2,
    vocab_size=512, embedding_size=512,
    rope=True, flash_attention=False, init_device="cpu",
)
model = OLMo(cfg).eval()

T, doc1, doc2 = 12, 5, 7            # 两篇文档：位置 0-4 / 5-11
input_ids = torch.randint(0, cfg.vocab_size, (1, T))

# 基线：普通因果注意力
with torch.inference_mode():
    out_plain = model(input_ids, output_hidden_states=True)

# 手工构造「块对角 + 因果」的加性 bias（与 causal_attention_bias 同款做法：
# 屏蔽位填 finfo.min 而不是 -inf，出处见 olmo/model.py:L375-L381）
neg = torch.finfo(torch.float).min
bias = torch.full((1, 1, T, T), neg)
for s, e in ((0, doc1), (doc1, T)):
    for i in range(s, e):
        for j in range(s, i + 1):
            bias[0, 0, i, j] = 0.0

with torch.inference_mode():
    out_masked = model(input_ids, attention_bias=bias, output_hidden_states=True)

h_plain, h_masked = out_plain.hidden_states[-1], out_masked.hidden_states[-1]
print("doc1 max diff:", (h_plain[0, :doc1] - h_masked[0, :doc1]).abs().max().item())
print("doc2 max diff:", (h_plain[0, doc1:] - h_masked[0, doc1:]).abs().max().item())
```

**需要观察的现象**：

- 传入 bias 后 `is_causal` 变为 False（4.1.3 代码点 6），因果结构改由 bias 承载——所以 bias 里必须**同时**写入块对角与因果两种约束（上面循环里 `j <= i` 就是因果）。
- `hidden_states[-1]` 是 `ln_f` 之后的最终隐状态（`output_hidden_states=True` 时逐块收集，末尾追加 post-`ln_f` 一份）。

**预期结果**：`doc1 max diff` 为 0（或极小浮点误差）——位置 0-4 的注意力在两种设置下可见范围完全相同；`doc2 max diff` 明显大于 0——位置 5-11 在基线里能注意到位置 0-4，被掩码后不再可见。CPU 即可运行，待本地验证。

**操作步骤 B（真路径，需要 `pip install flash-attn`，通常需 GPU；无此环境则记录为待本地验证）**：

```python
doc_lens = torch.tensor([[doc1, doc2]])     # 形状 (B, max_docs)
max_doc_lens = [doc1, doc2]                  # 与 collator 产出的格式一致
with torch.inference_mode():
    out_doc = model(input_ids, doc_lens=doc_lens, max_doc_lens=max_doc_lens,
                    output_hidden_states=True)
h_doc = out_doc.hidden_states[-1]
print("doc1 max diff:", (h_plain[0, :doc1] - h_doc[0, :doc1]).abs().max().item())
print("doc2 max diff:", (h_plain[0, doc1:] - h_doc[0, doc1:]).abs().max().item())
```

**预期结果（B）**：现象与 A 相同——文档 1 差异接近 0（两次走的是不同 kernel，允许浮点级微小差异），文档 2 差异显著。若在未装 flash-attn 的 CPU 环境运行 B，会在 [olmo/model.py:L549](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L549) 的 `assert` 处抛出 `AssertionError: flash-attn is required for document masking`——这本身就是一个值得记录的观察点。

#### 4.3.5 小练习与答案

1. **问**：`doc_lens = [[2, 3]]`（`T=5`）时，`cu_doc_lens` 等于什么？
   **答**：`masked_select` 得 `[2, 3]`，`cumsum` 得 `[2, 5]`，前面补 0 → `[0, 2, 5]`，对应两篇文档 `[0,2)` 与 `[2,5)`。
2. **问**：为什么文档掩码分支 `assert attn_mask is None`？llama block 又是什么行为？
   **答**：代码层面是 [olmo/model.py:L550](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L550) 的硬性断言：官方只实现了「无加性 bias」的 varlen 路径；从 varlen 的摊平语义看，padding 位置不属于任何文档，也难以在文档边界框架里表达。llama block 则在重写的 `_scaled_dot_product_attention` 里对文档掩码直接抛 `NotImplementedError`（条件为 `or`，任一参数非 None 即报错）。
3. **问**：启用文档掩码后，第二篇文档的 RoPE 位置编号会从 0 重新开始吗？
   **答**：不会。RoPE 在 `attention()` 里、进入分发函数**之前**按整段序列统一施加（[olmo/model.py:L623-L625](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L623-L625)），位置由 `key_len` 全局编号（[olmo/model.py:L307-L324](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L307-L324)）。文档边界只改变注意力的可见范围，不改变位置编号。

## 5. 综合实践

**综合任务：给你的 GQA 小模型装上「文档感知」，并写出一份分支与掩码的实验报告。**

把 4.2.4 与 4.3.4 的代码合并成一个脚本，完成以下三组实验并回答问题：

1. **构建模型**：`d_model=128, n_heads=8, n_kv_heads=2, n_layers=2, rope=True, flash_attention=False`，`eval()` 模式。
2. **实验一（GQA 形状审计）**：打印 `att_proj` 输出宽度、`cfg.effective_n_kv_heads`、一次 `use_cache=True` 前向的 `attn_key_values[0][0].shape`，并按 4.2.1 的公式手工核算该模型相对于 MHA 版本省下的 KV Cache 比例（应为 1/4）与 att_proj 参数量之比（192/384）。
3. **实验二（文档掩码语义验证）**：构造 `T=12`、文档切分 `(5, 7)` 的输入，分别运行「无掩码基线」「attention_bias 块对角因果掩码（CPU）」「doc_lens/max_doc_lens 真路径（需 flash-attn，无则记录 AssertionError 的报错信息作为结论之一）」三份前向，用 `output_hidden_states=True` 汇出一张逐位置差异表：12 个位置上，掩码版本与基线最终隐状态的最大绝对差。
4. **写结论**（各一两句话即可）：为什么文档 1 的差异为 0 而文档 2 不为 0？你的环境实际命中了 `_scaled_dot_product_attention` 的哪条分支，依据是什么？

**预期结果**：逐位置差异表应呈现「前 5 个位置全 0、后 7 个位置非零」的结构；GQA 形状审计与 4.2.4 的期望值一致。整个任务 CPU 可完成（实验二的真路径除外），真路径部分待本地验证。

## 6. 本讲小结

- `OLMoBlock.attention()` 是两种 block 共用的注意力入口：头重排 → layer_past 拼接 → RoPE → bias 切片/转型 → 分发 → 合并头 → `attn_out` 投影；llama block 只重写了最底层的 `_scaled_dot_product_attention`（朴素 matmul 实现）。
- `_scaled_dot_product_attention` 三分支按优先级选择：文档掩码（`flash_attn_varlen_func`，要求 flash-attn 且无 attn_mask）→ `flash_attn_func`（要求装了包且无 attn_mask）→ PyTorch SDPA。`flash_attention=True` 但缺包时**静默**回落 SDPA。
- `is_causal = (attention_bias is None)`：无 bias 用算子内置因果，有 bias 则掩码语义完全由 bias 张量承载；AMP 下 bias 的 dtype 治理靠 `_cast_attn_bias` + `ensure_finite_` 防 NaN。
- GQA 由 `n_kv_heads` 配置驱动、`effective_n_kv_heads` 仲裁（与旧开关 `multi_query_attention` 冲突时报错）；att_proj 的 k/v 段宽度与 KV Cache 形状都随 kv 头数缩小。SDPA 分支用 `repeat_interleave` 连续分组展开 kv 头，flash-attn 原生支持 GQA 无需展开。
- 文档掩码的数据链是：MemMapDataset 按 EOS 产出 `doc_lens` → collator 补 0 堆叠成 `(B, max_docs)` → `model_forward` 透传 → `get_cumulative_document_lengths` 换算成 varlen 边界 → `flash_attn_varlen_func` 实现文档内因果注意力；llama block 与「带 padding bias」两种情形明确不支持。
- 验证「文档间不互相注意」的关键观察：掩码前后第一篇文档的隐状态不变、第二篇改变——因为因果性本来就单向，被切断的只有第二篇向第一篇的回望。

## 7. 下一步学习建议

下一讲（u3-l5）**Block 形态：sequential、llama 与 block group** 将把本讲的 `OLMoBlock` 放回整体结构中：对比 `OLMoSequentialBlock` 与 `OLMoLlamaBlock` 的归一化位置差异（本讲已见其注意力实现差异），以及 `block_group_size` 如何把多个 block 打组以减少 Python 层循环开销。之后再进入 u3-l6 **OLMo.forward 全流程与 KV Cache**，把本讲出现的 `layer_past`/`use_cache` 放进完整前向流程中理解。建议阅读顺序：先重读本讲 4.1.3 代码点 9 所在的 `OLMoSequentialBlock.forward`，再读 `OLMoLlamaBlock.forward`（[olmo/model.py:L921-L977](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L921-L977)），带着「归一化在哪一步」的问题去看，衔接最顺。
