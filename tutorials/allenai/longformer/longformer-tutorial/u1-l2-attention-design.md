# 长文档注意力问题与滑动窗口 + 全局注意力的设计思想

## 1. 本讲目标

上一讲（u1-l1）我们把 Longformer 当作一个「黑盒产品」认识了一遍。本讲打开这个黑盒的设计图纸，读完你应该能：

1. 说清楚标准 \( n^2 \) 自注意力在长文档上的**计算量**与**显存**瓶颈到底出在哪里，并能用数字估算。
2. 画出**滑动窗口注意力**的连接模式：每个 token 只看左右各 `w` 个邻居。
3. 理解**全局注意力** token 的双向全连接角色：为什么加极少量的全局 token 就能弥补窗口注意力的表达力缺陷。
4. 知道 `attention_dilation` 与 `autoregressive` 两个进阶参数的含义，以及它们**只在 TVM 模式下可用**这一源码层面的硬约束。

本讲不要求你跑通任何 GPU 代码，核心实践只用到 numpy。

## 2. 前置知识

- **token**：文本被切分后的最小单位（词或子词）。一篇长文档可能有几千个 token，GPT-2/RoBERTa 这类模型通常只处理 512 个，这正是 Longformer 要突破的限制。
- **自注意力（self-attention）**：Transformer 的核心操作。序列中每个 token 生成三个向量：query（查询）、key（键）、value（值）。每个 token 用自己的 query 和所有 token 的 key 做点积得到「注意力分数」，再对 value 加权求和，得到该 token 的新表示。直觉：每个 token 都在「查询」整个序列，决定自己该吸收谁的信息。
- **复杂度 \( O(n^2) \)**：若序列长为 \( n \)，每个 token 要和 \( n \) 个 key 计算分数，总共 \( n \times n \) 次点积。序列长度翻 8 倍，计算量和显存就翻 64 倍。
- **softmax**：把一组任意实数分数归一化成和为 1 的概率分布。注意力分数经过 softmax 后才成为「权重」。
- **per-layer（逐层）配置**：Transformer 由多层堆叠，Longformer 允许每一层用不同的窗口大小，所以 `attention_window` 是一个「长度等于层数」的列表。

## 3. 本讲源码地图

| 文件 | 作用 | 本讲关注点 |
|---|---|---|
| [README.md](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md) | 项目主页 | 三种 attention_mode 的对比说明、attention_mask 的 0/1/2 语义 |
| [longformer/longformer.py](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py) | 核心模型 | `LongformerConfig` 四个字段、`LongformerSelfAttention` 中模式分派与全局注意力分支 |
| [longformer/diagonaled_mm_tvm.py](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/diagonaled_mm_tvm.py) | TVM 核封装 | dilation / autoregressive 在掩码与算子中的体现（本讲只看接口，细节留给进阶篇） |

本讲以「设计思想」为主，源码精读只挑与注意力模式直接相关的片段；`forward` 的完整张量流水线留到 u2-l6。

## 4. 核心概念与源码讲解

### 4.1 \( n^2 \) 注意力的复杂度瓶颈

#### 4.1.1 概念说明

标准自注意力的注意力矩阵是一个 \( n \times n \) 的表：第 \( i \) 行第 \( j \) 列表示「token \( i \) 对 token \( j \) 的注意力分数」。计算它需要：

\[ \text{attn} = \text{softmax}\left(\frac{QK^\top}{\sqrt{d_k}}\right)V \]

其中 \( Q, K, V \in \mathbb{R}^{n \times d} \)。瓶颈分析：

- **计算量**：\( QK^\top \) 是 \( (n \times d) \times (d \times n) \) 的乘法，约 \( n^2 d \) 次乘加。\( n=4096 \)、\( d=64 \)（单头）时约 10 亿次乘加/头，12 头的 base 模型单层就要上百亿次，而 attention 只是整层的一部分。
- **显存**：注意力矩阵本身占 \( n^2 \) 个元素。fp32 下 \( n=4096 \) 单头单层就是 \( 4096^2 \times 4\text{B} \approx 67\text{MB} \)，训练时还要为反向传播保存 softmax 后的概率矩阵，多头多层叠加后轻松把 48GB 的 GPU 吃满。
- **实际后果**：RoBERTa 的 `max_position_embeddings=512` 并非「文本超过 512 就没意义」，而是「超过 512 显存和算力就承受不起」。长文档（合同、论文、小说）只能切块处理，丢失跨块信息。

**关键直觉**：90% 以上的注意力分数在 softmax 之后权重趋近于 0，却仍然付出了 100% 的计算和显存。能不能只算「值得算的那一小部分连接」？这正是 Longformer 的出发点。

#### 4.1.2 核心流程

```text
标准注意力:
  对每个 token i:  计算 i 与全部 n 个 token 的分数  →  n² 个分数

复杂度:
  计算量 O(n² · d),  显存 O(n²)
  n 翻倍 → 计算量、显存 ×4
```

#### 4.1.3 源码精读

`LongformerConfig` 保留了 `'n2'` 这个模式作为基线——它就是普通 RoBERTa 注意力，不做任何替换。这段代码同时是「模式合法性」的单一事实来源：

[longformer/longformer.py:32-52](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L32-L52) —— `LongformerConfig` 在 RoBERTa 配置之上新增四个字段；docstring 明确写了窗口的定义是「window size = number of attention locations on each side（每一侧的注意力位置数）」，也就是说 `attention_window=256` 的**有效**窗口宽度是 \( 2 \times 256 + 1 = 513 \)（自己 + 两侧各 256）；最后一句 `assert self.attention_mode in [...]` 把四种合法模式钉死。

[longformer/longformer.py:12-19](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L12-L19) —— `Longformer.__init__`：如果 `attention_mode == 'n2'` 就什么都不做，继承下来的 `BertSelfAttention` 原样保留。这既是调试回退路径，也是后续所有等价性测试的「对照组」。

README 中对三种可跑模式的一句话定位：

[README.md:79-83](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md#L79-L83) —— 注释写明 `'n2'` 是常规 \( n^2 \) 注意力，`'tvm'` 是自定义 CUDA 核实现，`'sliding_chunks'` 是纯 PyTorch 实现。

#### 4.1.4 代码实践

**实践目标**：用数字感受 \( n^2 \) 增长的残酷性。

1. 新建 `exp_bottleneck.py`（示例代码，放任意目录，不要放进仓库源码里）：

```python
# 示例代码
for n in [512, 1024, 2048, 4096, 16384]:
    attn_matrix_fp32_mb = n * n * 4 / 1024 / 1024   # 单头单层的注意力矩阵显存
    print(f"seqlen={n:>6}: 单头注意力矩阵 = {attn_matrix_fp32_mb:10.1f} MB")
```

2. 运行 `python exp_bottleneck.py`，观察每翻一倍序列长度，显存变为 4 倍。
3. **预期结果**：`seqlen=16384` 时单头注意力矩阵已约 1GB；乘上 12 头 12 层（假设不做检查点），训练需要保存的激活规模超出常见 GPU。这就是为什么 LED 论文把 16K 输入列为卖点时要同时强调梯度检查点与 fp16。
4. 实测数值依赖具体环境，本文不代跑；如与你的环境不符，以你本机输出为准（待本地验证）。

#### 4.1.5 小练习与答案

**练习 1**：`attention_window=[256]*12` 的「有效窗口宽度」是多少？
**答**：每侧 256 加上自己，共 \( 2 \times 256 + 1 = 513 \) 个位置。

**练习 2**：为什么 RoBERTa 能处理 512 token 而 4K/16K 不行？是位置嵌入编码不出去，还是算不动？
**答**：两者都有。位置嵌入表是 512 行的，超出需要扩充（这正是转换 notebook 做的手术之一）；但即使扩了嵌入表，\( n^2 \) 计算与显存也会先爆。Longformer 用稀疏注意力解决后者，用复制初始化位置嵌入解决前者（u3-l2 详述）。

**练习 3**：既然 `'n2'` 模式不能处理长序列，仓库为什么还要保留它？
**答**：作为对照与调试回退——短序列下用它与稀疏实现对比输出，可以验证稀疏实现的正确性；出问题时也可切回 `n2` 排除自定义算子的嫌疑。

### 4.2 滑动窗口注意力（每侧 \( w \) 个 token）

#### 4.2.1 概念说明

滑动窗口注意力的规则一句话就能说完：**每个 token 只 attend 自己左右各 `w` 个 token（加上自己）**。注意力矩阵从「几乎全满」变成「只有主对角线附近一条带宽为 \( 2w+1 \) 的带状区域非零」。

- **复杂度**：非零连接数从 \( n^2 \) 降为 \( n \cdot (2w+1) \)。当 \( w \ll n \) 时，这是关于 \( n \) 的**线性**复杂度。
- **多层的叠加效应**：一层窗口注意力只能聚合 \( 2w \) 范围内的信息，但第 2 层的每个 token 又能通过第 1 层的输出间接「看到」窗口内每个 token 的窗口——感受野随层数线性扩张，\( L \) 层后约 \( L \times 2w \)。这与 CNN 的堆叠卷积扩大感受野是同一个思想。
- **层级窗口**：`attention_window` 是 per-layer 列表，论文中高层用更大的窗口（低层 128、高层 512 之类），让远处信息逐层汇入。

注意一个实现细节：序列**开头和结尾**的 token 窗口会「越界」（它们左/右邻居不足 \( w \) 个）。处理方式不是把序列补齐，而是在越界位置填 \( -\infty \) 的分数，softmax 后权重为 0。这个边界问题在 u2-l5 专门精读，本讲只需知道它被正确处理了。

#### 4.2.2 核心流程

```text
滑动窗口注意力:
  for i in range(n):
      可看的 j ∈ {i-w, ..., i, ..., i+w} ∩ [0, n)
      分数矩阵中只有这些位置参与计算

注意力矩阵形态（w=2, n=10, 可 attend 为 1）:
  行 = query token, 列 = key token，主对角线附近一条带
  0 0 1 0 0 0 0 0 0 0        ← token0: j∈{0,1,2}
  0 0 1 1 0 0 0 0 0 0        ← token1: j∈{0,1,2,3}
  0 0 1 1 1 0 0 0 0 0        ← token2: j∈{0..4}
  ...（中间行完整带宽 5）
  ...（结尾行带宽重新收窄）
```

非零连接数公式（忽略首尾收窄，按满带宽估算）：

\[ \text{连接数} \approx n \times (2w + 1) \quad \text{vs} \quad \text{全注意力} = n^2 \]

压缩比约为 \( \frac{2w+1}{n} \)。

#### 4.2.3 源码精读

`LongformerSelfAttention.__init__` 把配置从 per-layer 列表里取出来，并对模式能力做了断言：

[longformer/longformer.py:76-86](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L76-L86) —— `self.attention_window = config.attention_window[self.layer_id]` 说明窗口大小是**按层**取的；末尾两条断言非常关键：`sliding_chunks` 与 `sliding_chunks_no_overlap` 两个纯 PyTorch 模式下，`assert not self.autoregressive` 和 `assert self.attention_dilation == 1`——即这两个模式**不支持**自回归与膨胀（README 中也说明了这点：[README.md:45-49](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md#L45-L49)），它们是微调场景的便捷实现；而 `'tvm'` 模式躲过了这两条断言。

`forward` 里按模式分派窗口乘法（本讲只看「它分派了什么」，不看每个乘法内部）：

[longformer/longformer.py:146-156](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L146-L156) —— 三种模式分别调用 `diagonaled_mm_tvm` / `sliding_chunks_matmul_qk` / `sliding_chunks_no_overlap_matmul_qk` 计算 `q × k`；得到的是 `(bsz, seq_len, num_heads, window*2+1)` 形状的**对角线**得分张量（注释见 L145），而不是 \( n \times n \) 的稠密矩阵——这正是稀疏模式的显存来源：每行只存 \( 2w+1 \) 个数，而不是 \( n \) 个。之后 `mask_invalid_locations(...)` 负责把首尾越界位置填成 \( -\infty \)。

TVM 核中窗口语义的最权威佐证（算法层的边界判断）：

[longformer/diagonaled_mm_tvm.py:52-63](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/diagonaled_mm_tvm.py#L52-L63) —— `tvm.compute` 的算法里，`i + D[q] * (k - w) >= 0` 与 `< n` 两个条件判断「query 第 \( i \) 行、第 \( k \) 条对角线对应的 key 位置 \( i + D[q](k-w) \) 是否落在序列内」；\( D[q] \) 是该头的膨胀率，\( w \) 是单侧窗口。越界时取 `padding`（正向乘法传 0）。**这就是滑动窗口的定义在算子中的直接体现。**

#### 4.2.4 代码实践

**实践目标**：亲手把滑动窗口的注意力矩阵画出来，直观感受稀疏比例。

1. 写 `exp_sliding_window.py`（示例代码）：

```python
# 示例代码
import numpy as np

n, w = 10, 2
attn = np.zeros((n, n), dtype=int)
for i in range(n):
    for j in range(max(0, i - w), min(n, i + w + 1)):
        attn[i, j] = 1
print(attn)
print("滑动窗口非零比例:", attn.sum() / (n * n))
print("全注意力非零比例: 1.0")
```

2. 运行并观察矩阵形态：**开头几行**（如第 0 行只有 3 个 1）和**结尾几行**带宽收窄，中间行是完整的 5 连 1——这就是窗口越界的直观形态。
3. **预期结果**：非零比例约 `33/100 = 0.33`（精确值以你的输出为准）。若把 `n` 改成 1000，比例会降到约 0.5%；改到 4096，约 0.012%——序列越长，稀疏收益越大。
4. 待本地验证：具体非零个数请以实际运行输出为准。

#### 4.2.5 小练习与答案

**练习 1**：`n=1000`、`w=128` 时，滑动窗口的非零连接数与压缩比是多少？
**答**：约 \( 1000 \times 257 = 257{,}000 \)（首尾略有少量损失），对比全注意力 \( 10^6 \)，压缩比约 25.7%，即 4 倍左右的节省；\( n=4096 \) 时压缩比约 \( 257/4096 \approx 6.3\% \)。

**练习 2**：一层窗口 \( w=256 \)，堆 12 层后理论感受野多大？
**答**：约 \( 12 \times 512 = 6144 \) 个位置（每层双向扩展 \( 2w \)），所以 4096 长度的文档在高层已经能被完整覆盖。

**练习 3**：为什么 `attn_weights` 的最后一维是 `window*2+1` 而不是 `2*window`？
**答**：窗口包含「左侧 \( w \) 个 + 自己 + 右侧 \( w \) 个」，共 \( 2w+1 \) 个位置；断言见 [longformer/longformer.py:175-176](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L175-L176)，其中 `no_overlap` 模式是 `window*3`（见 4.4 及 u2-l9）。

### 4.3 全局注意力：少量 token 看全序列

#### 4.3.1 概念说明

纯窗口注意力有个表达力缺陷：文档首尾 token 之间没有任何信息通路，一个 token 只能看到 \( 2w \) 范围，**跨段的「问答对」类交互**（比如问题在开头、答案在文末）需要多层才能间接传递，且信号会被稀释。Longformer 的补救手段是：**指定极少数 token 为全局注意力 token**，规则是双向的：

1. **全局 token 看所有人**：它作为 query 时 attend 整个序列（自己的窗口注意力之外，额外与全部 token 计算分数）。
2. **所有人看全局 token**：任何 token 的窗口邻居列表里，都被追加了全部全局 token——全局 token 的 key/value 被「广播」到每个窗口里。

论文中的典型用法（README 示例注释也提到了）：分类任务把 `<s>`（序列首 token）设为全局，让它汇总全文后接分类头；问答任务把**问题**的每个 token 设为全局，让文档每个位置都能直接对齐到问题。注意全局 token 数量通常只有个位数到几十个，复杂度上只是把 \( n \cdot (2w+1) \) 加上 \( n \times g + g \times n \)（\( g \) 为全局 token 数），仍然近似线性。

用户侧接口是三值 `attention_mask`：

- `0`：该 token 不被任何人看（padding/屏蔽）；
- `1`：本地注意力（滑动窗口）；
- `2`：全局注意力。

#### 4.3.2 核心流程

```text
用户构造 attention_mask ∈ {0, 1, 2}^n
        │
        ▼  BertModel.forward 内部扩展为 (bsz,1,1,seqlen)，并把取值映射为
   负数: 不被看 /  0: 本地 /  正数: 全局     (docstring 见 longformer.py L97-102)
        │
        ▼  LongformerSelfAttention.forward 开头拆成三个派生掩码
   key_padding_mask            (< 0): 屏蔽位
   extra_attention_mask        (> 0): 全局 token 位置
   remove_from_windowed_attention_mask (!= 0): 从窗口里剔除的位置
        │
        ▼
   ① 所有 token 的窗口注意力：把全局 token 的 k/v 拼到窗口末尾一起算
   ② 全局 token 自己：用独立的全局投影 (query_global/key_global/value_global)
      与全序列做一次普通 n² 注意力，覆写输出
```

#### 4.3.3 源码精读

三值掩码语义的官方定义（forward 的 docstring）：

[longformer/longformer.py:97-102](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L97-L102) —— 明确写出 `attention_mask` 在 `BertModel.forward` 中从 `0/1/2` 变换为「负：no attention；0：local；正：global」。语义细节（三个派生掩码的推导）留给 u2-l3，本讲记住「正数=全局」即可。

模块里为全局注意力**单独准备了一组投影**：

[longformer/longformer.py:70-72](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L70-L72) —— `self.query_global / key_global / value_global` 三个 `nn.Linear`。这暗示全局注意力是「独立的一套 QKV」而非复用窗口投影——这是设计上的一个巧思：模型可以学到与窗口注意力完全不同的全局信息聚合方式，也让全局路径更像普通注意力（原生全连接）。

「所有人看全局 token」的实现（把全局 token 的 k/v 收集后拼进窗口注意力）：

[longformer/longformer.py:179-187](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L179-L187) —— `selected_k` 收集全局 token 的 key，`selected_attn_weights = einsum('blhd,bshd->blhs', q, selected_k)` 让**每个**位置 \( l \) 都对**每个**全局 token \( s \) 打分，然后 `torch.cat((selected_attn_weights, attn_weights), dim=-1)` 把这些分数拼接在窗口分数后面，一起做 softmax——softmax 分母同时包含窗口邻居和全部全局 token，实现「窗口 ∪ 全局」的联合归一化。

「全局 token 看所有人」的实现（独立的全局 QKV + 普通 \( n^2 \) 注意力 + 覆写）：

[longformer/longformer.py:219-251](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L219-L251) —— 注释写得很直白："we'll just recompute the attention for these indices and overwrite the attn tensor"。用 `query_global(key)` 生成全局 token 的 q，用 `key_global / value_global` 对**全序列**重新投影 k/v，`torch.bmm` 算出 `(全局数 × 全序列)` 的全连接分数，softmax 后覆写 `attn` 中对应位置。全局 token 只有 \( g \) 个，所以这一步的 \( g \times n \) 计算量依然可控。

README 中使用层面的呼应：

[README.md:96-100](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/README.md#L96-L100) —— 注释写明三种取值，并举例：分类用 `<s>` token、QA 用 question tokens 设全局。这就是你实际驱动全局注意力的入口。

#### 4.3.4 代码实践

**实践目标**：在本讲的 numpy 连接矩阵上叠加全局 token，体会「双向全连接」到底改了矩阵的哪些格子。

1. 扩展 `exp_sliding_window.py`（示例代码）：

```python
# 示例代码
import numpy as np

n, w, g_pos = 10, 2, 3
attn = np.zeros((n, n), dtype=int)
for i in range(n):
    for j in range(max(0, i - w), min(n, i + w + 1)):
        attn[i, j] = 1

print("加全局前非零个数:", attn.sum())

# 规则①：位置 3 这一列全点亮（所有人都能看全局 token）
attn[:, g_pos] = 1
# 规则②：位置 3 这一行全点亮（全局 token 看所有人）
attn[g_pos, :] = 1

print(attn)
print("加全局后非零个数:", attn.sum())
print("对比全注意力 n² =", n * n)
```

2. 运行观察：矩阵中出现了完整的一行（第 3 行）和完整的一列（第 3 列），其余仍是带状。
3. **预期结果**：非零个数从 33 增加到约 `33 + (n-1) 行增 + (n-1) 列增 - 重复`，本例 `n=10` 时为 `33 + 9 + 9 = 51` 个（以实际输出为准）。对比全注意力的 100 个，仍然只占约一半；且全局 token 只有 1 个。若 `n=4096`、`w=256`、全局 5 个，非零比例仍只有约 6%，而跨段信息通路已经建立。
4. 待本地验证：非零精确计数请以运行输出为准（注意 `attn[:, g_pos] = 1` 与行点亮之间的重叠格只计一次）。

#### 4.3.5 小练习与答案

**练习 1**：为什么说全局注意力是「双向」的？只做「全局看所有人」会缺什么？
**答**：只做单向的话，普通 token 的窗口注意力里看不到全局 token 的 key/value，全局 token 收集到的信息无法回流到普通 token 的表示里，`<s>` 分类头的思路就失效了。双向才能让全局 token 成为全序列的信息枢纽。

**练习 2**：复杂度上，\( g \) 个全局 token 给 \( n(2w+1) \) 增加多少项？
**答**：每行多 \( g \) 个拼接分数（所有人看全局），加上全局 token 自身 \( g \) 行的 \( n \) 个分数（全局看所有人），合计 \( O(ng) \)；\( g \ll n \) 时整体仍线性。

**练习 3**：`output_attentions=True` 且存在全局 token 时返回的是哪种注意力概率？
**答**：只返回全局注意力概率（全局 token 到全序列），窗口/local 概率不返回。见 [longformer/longformer.py:254-262](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L254-L262) 的注释（batch × heads × 全局数 × seqlen）。

### 4.4 进阶参数：dilation 与 autoregressive（仅 TVM 模式）

#### 4.4.1 概念说明

这两个参数来自论文对窗口模式的两个增强，**只在 `attention_mode='tvm'` 时可用**：

- **dilation（膨胀，类比空洞卷积）**：窗口内不再看紧邻的 \( w \) 个 token，而是每隔 \( d-1 \) 个取一个。例如 `d=2`、`w=4` 时，token \( i \) 看的是 \( i-8, i-6, i-4, i-2, i, i+2, i+4, i+6, i+8 \)——同样的 \( 2w+1 \) 个连接数，**感受野却扩大到 \( 2wd+1 \)**。不同注意力头可以用不同膨胀率（TVM 核里 `d` 可以是 per-head 的向量），让有的头看近邻、有的头看远处，廉价地获得多尺度。config 定义见 docstring：「attention dilation of `1` means no dilation」。
- **autoregressive（自回归）**：把窗口从「左右各 \( w \)」改成「只看左边 \( w \) 个」——query \( i \) 的可用 key 范围变为 \( [i-w, i] \)（下三角）。这是**语言模型（预测下一个词）**的因果掩码需求：右侧是还没生成的未来 token，绝不能偷看。注意与 MLM 微调不同，Longformer 做 MLM 预训练时用的是双向窗口，自回归模式服务的是 GPT 式从左到右的语言建模。

为什么纯 PyTorch 的两个模式不支持它们？README 的说法是「not needed for finetuning」：微调任务（QA、分类、摘要）不需要这两种能力，于是用「不支持」换取「可跑 CPU/TPU/fp16」的便利。

#### 4.4.2 核心流程

```text
dilation 的几何效果（d=2, w=3, 看单侧）:
  d=1:  i-3, i-2, i-1, i        连接跨度 3
  d=2:  i-6, i-4, i-2, i        连接跨度 6（位置数相同，看得更远）

autoregressive 的窗口几何:
  双向:  j ∈ [i-w, i+w]        → 算子中 w_upper = w
  自回归: j ∈ [i-w, i]          → 算子中 w_upper = 0（右侧带宽清零）

注意: 当 autoregressive=True 时，越界掩码不再需要处理「结尾」一侧
（末尾 token 的右侧本来就被禁掉），所以 ending_mask = None。
```

#### 4.4.3 源码精读

config 层面的定义与默认值：

[longformer/longformer.py:33-45](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L33-L45) —— `attention_dilation: List[int]`（per-layer 列表，`1` 表示无膨胀）、`autoregressive: bool = False`（docstring："do autoregressive attention or have attention of both sides"）。

支持性断言（能力边界就在这三行里）：

[longformer/longformer.py:83-86](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L83-L86) —— `assert self.attention_mode in ['tvm', 'sliding_chunks', 'sliding_chunks_no_overlap']`（进入本模块就排除了 n2）；随后若模式是两个纯 PyTorch 实现之一，则断言 `not autoregressive` 与 `attention_dilation == 1`。换句话说，**膨胀与自回归只有 TVM 路径放行**。

TVM 算子里 per-head 膨胀的输入约定：

[longformer/diagonaled_mm_tvm.py:50-62](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/diagonaled_mm_tvm.py#L50-L62) —— `D = tvm.placeholder((h), name='D', dtype='int')`：膨胀率是一个**每个注意力头一个值**的张量；边界条件 `i + D[q] * (k - w)` 中 key 位置随膨胀率缩放，直观展示了「窗口内第 \( k \) 个连接映射到 \( d \) 倍距离」的几何。

自回归在算子层的实现（`w_upper` 的把戏）：

[longformer/diagonaled_mm_tvm.py:180-181](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/diagonaled_mm_tvm.py#L180-L181) —— `w_upper = 0 if autoregressive else w`，随后 `c = w_upper + w + 1`（对角线条数）：自回归时对角线总数从 \( 2w+1 \) 缩到 \( w+1 \)，右侧 \( w \) 条对角线被整体裁掉；反向传播的 `backward` 里也一致地传了 `autoregressive`（[longformer/diagonaled_mm_tvm.py:279-284](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/diagonaled_mm_tvm.py#L279-L284)），保证因果约束对梯度也成立。

越界掩码对自回归模式的特判：

[longformer/diagonaled_mm_tvm.py:312-324](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/diagonaled_mm_tvm.py#L312-L324) —— `ending_mask = None if autoregressive else mask.flip(...)`：自回归时末尾不再需要「右侧越界」处理；而 `mask_invalid_locations` 在 `autoregressive=True` 时只对开头一侧填 \( -\infty \)（L321 的 `if not autoregressive:` 跳过结尾处理）。

#### 4.4.4 代码实践

**实践目标**：把 dilation 的「等连接数、更大感受野」变成看得见的矩阵。

1. 写 `exp_dilation.py`（示例代码，用 numpy 画连接矩阵）：

```python
# 示例代码
import numpy as np

n, w, d = 10, 3, 2
attn = np.zeros((n, n), dtype=int)
for i in range(n):
    for k in range(-w, w + 1):          # 2w+1 个连接，与 d=1 数量相同
        j = i + k * d                    # 膨胀：间隔取数
        if 0 <= j < n:
            attn[i, j] = 1
print(attn)
print("d=2 非零个数:", attn.sum(),
      " 最大单侧跨度:", d * w, "（d=1 时只有", w, "）")
```

2. 运行观察：非零个数与 `d=1` 版本几乎相同（首尾少量越界损失），但非零格子在行内变成「隔一格点亮」，单侧跨度从 3 拉大到 6。
3. 再做自回归版：把循环改为 `for k in range(-w, 1):`（只看左侧），观察矩阵变为严格下三角带状。
4. **预期结果**：dilation 版感受野 \( 2wd+1 = 13 \)，连接数仍约 \( n(2w+1) \)；自回归版右上角全 0。
5. 待本地验证：非零精确计数请以实际输出为准。

#### 4.4.5 小练习与答案

**练习 1**：`w=256`、`d=2` 的感受野是多少？相比 `w=256, d=1` 多花多少计算？
**答**：单侧跨度 \( wd = 512 \)，感受野 \( 2 \times 512 + 1 = 1025 \)，是 `d=1` 时的两倍；连接数不变（仍 \( 2w+1 \) 个/行），计算量基本不增——这正是膨胀的性价比。

**练习 2**：为什么 MLM 预训练用双向窗口，而生成式语言建模必须 `autoregressive=True`？
**答**：MLM（masked language modeling）预测的是被挖空的 token，被挖位置两侧的信息都可见，双向没问题；逐词生成时右侧 token 尚不存在，看了就等于作弊，必须因果掩码。

**练习 3**：你微调一个 QA 任务，想要 `attention_dilation=2`，能用 `sliding_chunks` 模式吗？
**答**：不能，会在实例化时触发 [longformer/longformer.py:86](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/longformer.py#L86) 的 `assert self.attention_dilation == 1` 报错；只能用 `tvm` 模式（需要 CUDA 核与 Linux 环境）。

## 5. 综合实践

**任务：把本讲三个概念串成一份「模式对比报告」。**

写一个 numpy 脚本 `longformer_patterns.py`（示例代码），完成：

1. 实现函数 `dense(n)`、`sliding_window(n, w)`、`with_global(n, w, g_positions)`、`dilated(n, w, d)`、`autoregressive(n, w)`，分别返回对应的 0/1 连接矩阵（统一 `seqlen=64, w=8`）。
2. 对每个模式统计三样东西：
   - 非零连接数与占比（分母 \( n^2 \)）；
   - 「信息从 token 0 到 token 63 的最短路径跳数」（提示：把连接矩阵当作邻接矩阵，用 BFS 或反复做布尔矩阵乘幂 \( A^k \) 直到右上角出现 1；窗口注意力的跳数应约为 \( 63/(2w) \)，全局注意力的跳数应约为 2 或 3）；
   - 粗略的浮点乘加次数（非零连接数 × 头数 × 头维，任选一组合理的多头参数）。
3. 用一张 Markdown 表格汇报结果，并在表格下用 3 到 5 句话回答：Longformer 牺牲了什么、换来了什么、全局 token 在其中扮演什么角色。

**参考结论**（供自检，具体数字待本地验证）：64² = 4096 个连接里，dense 占 100%；滑动窗口约 \( 64 \times 17 \approx 1088 \)（约 26%）；加 1 个全局 token 后约多 120 个连接，但首尾信息通路从约 4 跳缩到 3 跳以内；dilation=2 时占比几乎不变而单侧跨度翻倍。核心叙事：**用极少数额外连接（全局注意力）弥补窗口的连通性缺陷，整体复杂度保持线性。**

## 6. 本讲小结

- 标准 \( n^2 \) 自注意力的计算量与显存都随长度平方增长，\( n{=}4096 \) 时仅注意力矩阵就能吃掉数十 GB 级显存，这是长文档任务的根本瓶颈。
- Longformer 的主注意力是**滑动窗口**：每 token 只看左右各 `w` 个邻居，得分矩阵按对角线压缩存储为 `(bsz, seq_len, heads, 2w+1)`，复杂度线性化；多层堆叠让感受野逐层扩张。
- **全局注意力**是双向的「信息枢纽」：少数 token 既看全序列、又被全序列看到（其 k/v 拼进每个窗口），用 `attention_mask` 的三值语义（0/1/2 = 不看/本地/全局）驱动，且拥有独立的全局 QKV 投影。
- **dilation** 用相同连接数换取更大感受野，**autoregressive** 把窗口裁成因果（下三角）；两者**仅在 `tvm` 模式**受支持，是源码断言硬编码的边界。
- `'n2'` 模式保留为基线对照，是理解与调试稀疏实现的参照系。

## 7. 下一步学习建议

- **下一讲 u1-l3（仓库结构导航）**：在深入张量细节前，先建立 longformer/、scripts/、tests/、tvm/ 的模块依赖地图。
- 如果你想先跑一次真实模型，可以跳到 **u1-l4（第一次推理）**，把本讲的 `attention_mask` 三值语义用到 README 示例里。
- 进阶篇的入口是 **u2-l1（LongformerConfig 与四种 attention_mode）**：本讲从「设计角度」理解的四个字段，将在那里从「源码约定角度」逐条落实为断言与限制。
- 想看窗口几何如何变成代码的读者，可以提前浏览 [longformer/diagonaled_mm_tvm.py:52-84](https://github.com/allenai/longformer/blob/caefee668e39cacdece7dd603a0bebf24df6d8ca/longformer/diagonaled_mm_tvm.py#L52-L84) 的 `tvm.compute` 算法——本讲 4.2.3 与 4.4.3 已给出解读它的全部背景。
