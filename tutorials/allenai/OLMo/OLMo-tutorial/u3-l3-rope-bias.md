# 位置信息：RoPE、学习式位置嵌入与 ALiBi

## 1. 本讲目标

学完本讲，你应该能够：

1. 说清楚 OLMo 为什么必须给 Transformer 注入位置信息，以及它在 `rope`（旋转位置编码）、`alibi`（注意力线性偏置）、学习式位置嵌入（`wpe`）三之间「三选一」的选择机制与互斥校验。
2. 读懂 `RotaryEmbedding` 的完整实现：频率如何构造、`sin/cos` 如何缓存、`rotate_half` 如何对 q/k 做旋转，以及它为什么天然只依赖**相对位置**。
3. 理解注意力偏置矩阵的构造：`causal_attention_bias`（因果掩码）与 `alibi_attention_bias`（ALiBi）如何生成、如何在 `forward` 中合并，以及 `BufferCache` 为什么用普通 dict 而不是 PyTorch buffer。
4. 动手验证：对比 `rope=true/false` 两个模型的 logits 差异，并亲手取出旋转用的 `cos/sin` 权重，观察「频率随维度递减」。

## 2. 前置知识

### 2.1 为什么注意力需要位置信息

回顾上一讲（u3-l2）：LayerNorm 解决的是「数值尺度」问题，而本讲解决的是另一个更根本的问题——**注意力本身对顺序不敏感**。

自注意力的核心运算是 \( q_i \cdot k_j \)，即第 \(i\) 个位置的 query 和第 \(j\) 个位置的 key 做内积。如果我们把输入序列的 token 顺序打乱，每个 token 的 embedding 不变，那么所有内积也只是跟着换位置，**模型无法区分「猫追狗」和「狗追猫」**。这种性质叫**置换不变性**（permutation invariance）。因此必须额外注入位置信息。

注入位置有两大流派，OLMo 都实现了：

| 流派 | 思路 | OLMo 中的实现 |
| --- | --- | --- |
| 加法式：改输入 | 把「位置向量」加到 token embedding 上，或把「位置偏置」加到注意力分数上 | 学习式位置嵌入 `wpe`、ALiBi |
| 旋转式：改 q/k | 在每个注意力头内部，把 q/k 向量按位置角度旋转 | RoPE |

### 2.2 你需要熟悉的两个数学对象

1. **二维旋转矩阵**。把向量 \(\begin{pmatrix} x \\ y \end{pmatrix}\) 逆时针旋转角度 \(\theta\)：

   \[ R(\theta) = \begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix} \]

   RoPE 的全部数学就建立在这一件事上：把 q/k 的维度两两配对、按位置旋转。旋转矩阵是**正交矩阵**，满足 \( R(m)^\top R(n) = R(n-m) \)——这正是「只看相对位置」的来源。

2. **注意力分数矩阵与偏置**。注意力计算前，分数矩阵形状为 \((B, n_{heads}, T, T)\)，第 \([b,h,i,j]\) 个元素是「第 \(i\) 个 query 对第 \(j\) 个 key 的原始分数」。偏置（bias）是一个同样形状（或可广播）的张量，**在 softmax 之前直接加到分数上**：被填成极小值的格子相当于「禁止注意」。

### 2.3 与前面讲义的衔接

- u3-l1 已经指出：RoPE 的 sin/cos 和注意力偏置存放在 `BufferCache`（一个普通 dict）而非 `register_buffer`，本讲讲清楚为什么。
- u3-l2 的 `LayerNormBase.build` 工厂让你熟悉了「配置驱动构建」的模式，本讲的 `RotaryEmbedding`、`OLMoBlock.__init__` 中的条件创建遵循同一思路。
- 本讲只讲「位置与偏置怎么来」；这些偏置如何被 SDPA / FlashAttention 实际消费，留给下一讲 u3-l4。

## 3. 本讲源码地图

| 文件 | 角色 | 本讲关注点 |
| --- | --- | --- |
| [olmo/config.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py) | 所有配置 dataclass | `alibi`、`alibi_bias_max`、`rope`、`rope_full_precision`、`rope_theta`、`max_sequence_length` 字段 |
| [olmo/model.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py) | 模型本体 | `BufferCache`、`RotaryEmbedding`、`causal_attention_bias` / `alibi_attention_bias`、`OLMo.__init__` 校验与 `forward` 中的偏置合并 |
| [olmo/torch_util.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py) | torch 工具 | `ensure_finite_`：把 `-inf` 替换回 `finfo.min`，防止 SDPA 产出 NaN |
| [configs/tiny/OLMo-20M.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml) | tiny 训练配置 | 真实配置中 `rope: true` 的写法 |
| [configs/official-0425/OLMo2-1B-stage1.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml) | OLMo-2 官方配置 | `rope_theta: 500000` 大基数设置 |
| [tests/model_test.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/model_test.py) | 模型测试 | 官方如何参数化 alibi / rope 两种模式 |

## 4. 核心概念与源码讲解

### 4.1 位置编码配置：三选一的互斥机制

#### 4.1.1 概念说明

`ModelConfig` 里没有名为「position_encoding_type」的枚举，位置方案由几个布尔字段**隐式组合**决定：

- `rope=true`：用 RoPE，q/k 在每个注意力头内旋转；不创建位置嵌入层。
- `alibi=true`：用 ALiBi，把距离惩罚加进注意力分数；不创建位置嵌入层。
- 两者都为 `false`：退回最经典的**学习式位置嵌入**——创建一个 `wpe`（word position embedding）查表，把位置向量加到 token embedding 上。

这是一个「三选一」：三种状态互斥，且 `alibi` 与 `rope` 被 `OLMo.__init__` 显式校验禁止同时开启。为什么互斥？因为三者的目的是同一个（告诉模型 token 的位置），同时开两套只会互相干扰、浪费参数与计算。

#### 4.1.2 核心流程

配置到实现的映射流程：

```text
ModelConfig.alibi / rope 字段
        │
        ├─ OLMo.__init__ 校验
        │     ├─ alibi 且 flash_attention → 抛 OLMoConfigurationError
        │     └─ alibi 且 rope            → 抛 OLMoConfigurationError
        │
        ├─ 构建 blocks 时：OLMoBlock.__init__ 中
        │     └─ if config.rope: 创建 self.rotary_emb = RotaryEmbedding(...)
        │
        ├─ not (alibi or rope) 时：transformer.update({"wpe": nn.Embedding(max_seq_len, d_model)})
        │
        └─ forward 时：
              ├─ not (alibi or rope)：x = wte(input_ids) + wpe(pos)
              ├─ rope：块内 attention() 中旋转 q/k（见 4.2）
              └─ alibi：forward 中 causal bias + alibi bias 相加（见 4.3）
```

#### 4.1.3 源码精读

**配置字段定义**。[olmo/config.py:L298-L322](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L298-L322) 中定义了 `alibi`（默认 `False`，注释明确写着与 `rope` 互斥）、`alibi_bias_max`（默认 8.0，控制各头斜率上限）、`rope`（默认 `False`）、`rope_full_precision`（默认 `True`，无论输入什么精度都以 float32 做旋转）、`rope_theta`（默认 10 000，RoPE 的频率基数）。这些字段的默认值都是「不启用」——也就是说，**如果你不配置任何位置编码字段，得到的就是学习式位置嵌入**。

**互斥校验**。[olmo/model.py:L1077-L1081](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1077-L1081) 在 `OLMo.__init__` 一开始就做两道检查：ALiBi 与 FlashAttention 不兼容（因为 FlashAttention 内部自己处理因果掩码，无法注入额外偏置张量）；ALiBi 与 RoPE 互斥。这两条都是直接抛出 `OLMoConfigurationError`，和 u1-l4 讲过的「配置错误在加载/构建瞬间被拦下」是同一设计哲学。

**wpe 的条件创建**。[olmo/model.py:L1125-L1128](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1125-L1128)：只有当 `alibi` 和 `rope` **都为假**时，才向 `transformer` 字典里放进 `wpe`——一个形状为 `(max_sequence_length, d_model)` 的 `nn.Embedding`。注意它按 `config.max_sequence_length` 建表，所以学习式位置嵌入**天然不能外推到训练长度之外**；而 RoPE / ALiBi 是纯公式，理论上可以。这是三种方案最重要的实践差异之一。

**wpe 在 forward 中的使用**。[olmo/model.py:L1324-L1330](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1324-L1330)：同样以 `not (alibi or rope)` 为条件，取位置下标 `pos = arange(past_length, past_length + seq_len)`（`past_length` 非 0 说明在做增量解码，位置要接续之前的），查表得到 `pos_emb` 后直接加到 token embedding 上。注意 `wpe` 的查表发生在 `emb_drop` 之前、`emb_norm` 之后（见 [L1316-L1334](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1316-L1334)）。

**wpe 的初始化**。[olmo/model.py:L1198-L1211](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1198-L1211)：`reset_parameters` 中用 `hasattr(self.transformer, "wpe")` 判断是否存在位置嵌入，再按 `init_fn` 类型选标准差做截断正态初始化（mitchell 方案下为 \(1/\sqrt{d_{model}}\)，初始化细节是 u8-l3 的主题）。

**官方配置的实际选择**。本仓库所有官方配置都启用 RoPE：tiny 配置 [configs/tiny/OLMo-20M.yaml:L15-L16](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L15-L16) 显式写 `alibi: false`、`rope: true`；OLMo-7B 同样是 `rope: true`（[configs/official-0724/OLMo-7B.yaml:L16-L17](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0724/OLMo-7B.yaml#L16-L17)）；OLMo-2 系列则额外把基数调大到 `rope_theta: 500000`（[configs/official-0425/OLMo2-1B-stage1.yaml:L16-L18](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L16-L18)）。为什么调大？4.2.2 会给出定量答案。

**测试中的参数化**。[tests/model_test.py:L202-L226](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/model_test.py#L202-L226) 用 `@pytest.mark.parametrize("positional_embeddings", (None, "rope"))` 把位置方案参数化，测试函数内部再把字符串翻译成 `alibi` / `rope` 布尔——官方测试确认「无位置配置（wpe）」和「RoPE」两条路径都被覆盖。

#### 4.1.4 代码实践

**实践目标**：亲眼确认「三选一」——`rope` 与 `alibi` 互斥会被拦下；`wpe` 只在两者都关闭时出现；RoPE 开启时每个 block 里多出一个（无参数的）`rotary_emb` 模块。

**操作步骤**（示例代码，可直接保存为 `exp_41.py` 运行）：

```python
# 示例代码
import torch
from olmo.config import ModelConfig
from olmo.exceptions import OLMoConfigurationError
from olmo.model import OLMo

base = dict(
    d_model=64, n_heads=4, n_layers=2,
    vocab_size=256, embedding_size=256,
    max_sequence_length=32, init_device="cpu",
)

# ① 两者都不开 → 学习式位置嵌入
m_default = OLMo(ModelConfig(**base))
print("默认模型有 wpe：", "wpe" in m_default.transformer)          # 预期 True
print("默认模型块里有 rotary_emb：", hasattr(m_default.transformer.blocks[0], "rotary_emb"))  # 预期 False

# ② 只开 rope → 无 wpe，块里有 rotary_emb
m_rope = OLMo(ModelConfig(**base, rope=True, alibi=False))
print("rope 模型有 wpe：", "wpe" in m_rope.transformer)             # 预期 False
print("rope 模型块里有 rotary_emb：", hasattr(m_rope.transformer.blocks[0], "rotary_emb"))   # 预期 True

# ③ 同时开 alibi + rope → 触发互斥校验
try:
    OLMo(ModelConfig(**base, rope=True, alibi=True))
except OLMoConfigurationError as e:
    print("捕获异常：", e)   # 预期 "ALiBi and RoPE are mutually exclusive"

# ④ alibi + flash_attention → 触发另一个校验
try:
    OLMo(ModelConfig(**base, alibi=True, flash_attention=True))
except OLMoConfigurationError as e:
    print("捕获异常：", e)   # 预期 "ALiBi is currently not supported with FlashAttention"
```

**需要观察的现象**：
- ① 中 `wpe` 存在、`rotary_emb` 不存在；② 中恰好相反。
- ③④ 都在模型构建瞬间抛出 `OLMoConfigurationError`，而不是等到训练时才神秘报错。

**预期结果**：四个 print 依次输出 `True False`、`False True`、两条异常消息。若第 ④ 步环境里没装 `flash-attn` 也不影响——校验只看配置布尔值，与库是否安装无关。

#### 4.1.5 小练习与答案

**练习 1**：如果不写 `rope`、`alibi` 任何字段（全默认），OLMo 用哪种位置方案？如果输入长度超过 `max_sequence_length` 会发生什么？

**参考答案**：默认全为 `False`，走学习式位置嵌入 `wpe`。超长输入会在 `wpe` 查表时索引越界（`nn.Embedding` 表只有 `max_sequence_length` 行）而报错——这正是学习式方案不可外推的体现；RoPE/ALiBi 是公式计算，无此硬限制（但效果不保证）。

**练习 2**：为什么校验写在 `OLMo.__init__` 而不是 `ModelConfig` 的 `__post_init__` 里？（提示：回顾 u3-l1 讲过的「ModelConfig 只是数据容器」。）

**参考答案**：本仓库的设计分工是 ModelConfig 只存数据、不做跨字段合法性判断，互斥与尺寸校验集中在 `OLMo.__init__`（如 [olmo/model.py:L1077-L1100](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1077-L1100)，那里还校验了 embedding_size 与 block_group_size）。这样的好处是配置对象永远可以被自由构造、序列化（配合 u1-l4 的配置落盘），合法性在「要用它构建模型」时才统一把关。

### 4.2 RotaryEmbedding：频率构造与 q/k 旋转

#### 4.2.1 概念说明

RoPE（Rotary Position Embedding）的核心思想：**不改 token 的 embedding，而是在每个注意力头内部，把 q 和 k 向量按其所在位置的角度旋转**。设头的维度为 \(d\)，把维度两两配对（第 \(j\) 对为 \((x_j, x_{j+d/2})\)），每对用一个只跟「位置 \(m\) × 该对的频率 \(\omega_j\)」有关的角度旋转：

\[ \begin{pmatrix} x_j' \\ x_{j+d/2}' \end{pmatrix} = \begin{pmatrix} \cos(m\omega_j) & -\sin(m\omega_j) \\ \sin(m\omega_j) & \cos(m\omega_j) \end{pmatrix} \begin{pmatrix} x_j \\ x_{j+d/2} \end{pmatrix} \]

频率按几何级数从高到低排列：

\[ \omega_j = \theta^{-2j/d}, \qquad j = 0, 1, \dots, d/2-1 \]

其中 \(\theta\) 就是配置里的 `rope_theta`（默认 10 000）。\(j=0\) 时 \(\omega_0=1\)（最高频，每个位置转 1 弧度），\(j\) 越大频率越低、转得越慢。

为什么这样做就编码了「相对位置」？把位置 \(m\) 的 query 和位置 \(n\) 的 key 做内积，利用旋转矩阵正交性：

\[ (R(m)q) \cdot (R(n)k) = q^\top R(m)^\top R(n) k = q^\top R(n-m) k \]

内积只依赖距离 \(n-m\)，与绝对位置无关。注意力分数恰好就是内积——所以模型「看见」的天然是相对距离。

`rope_theta` 调大到 500 000 的效果也可从公式读出：\(\theta\) 越大，\(\omega_j\) 衰减越慢，高频维度减少，位置信号在更长距离上仍可分辨——这正是 OLMo-2 长上下文配置的选择（见 [configs/official-0425/OLMo2-1B-stage1.yaml:L16-L18](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L16-L18)）。

#### 4.2.2 核心流程

`RotaryEmbedding` 的执行流程：

```text
__init__(config, cache)
  └─ 预热：get_rotary_embedding(max_sequence_length, device)
        └─ 首次调用时构建 sin/cos 并写入共享 BufferCache

forward(q, k)   # q: (B, nh, Tq, hs)，k: (B, nkv, Tk, hs)
  ├─ 若 rope_full_precision：q_, k_ 转成 float32
  ├─ 关闭 autocast，避免低精度计算 sin/cos
  ├─ get_rotary_embedding(key_len)：命中缓存直接切片返回
  ├─ q 用 [key_len - query_len, key_len) 段的角度旋转（增量解码时 query 在末尾）
  ├─ k 用 [0, key_len) 段的角度旋转（含拼接进来的历史 KV）
  └─ 转回原 dtype，返回
```

频率构造的三步（对应源码）：

1. \( \text{inv\_freq}_j = 1 / \theta^{(2j/d)} \)，得到 \(d/2\) 个频率；
2. \( \text{freqs} = \text{positions} \times \text{inv\_freq} \)，外积得到每个位置每对维度的角度；
3. `cat((freqs, freqs))` 把角度复制成 \(d\) 维，前 \(d/2\) 与后 \(d/2\) 一一对应——这正是「维度配对」的体现。

#### 4.2.3 源码精读

**模块定义与预热**。[olmo/model.py:L258-L268](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L258-L268)：`RotaryEmbedding` 是一个 `nn.Module`，但它**没有任何参数**——位置信息全部来自确定性公式。构造函数保存共享的 `cache`，并立刻以 `max_sequence_length` 预热缓存（设备用 `_non_meta_init_device` 解析，`init_device="meta"` 时也能落到真实设备，呼应 u3-l1 讲过的 meta 延迟初始化）。

**sin/cos 的构建与缓存复用**。[olmo/model.py:L270-L296](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L270-L296)：

- 缓存命中条件是 `pos_sin.shape[-2] >= seq_len`——**已有的表足够长就直接切片** `[None, None, :seq_len, :]` 返回，序列变长才重建；设备不一致时把缓存搬到当前设备并回写。
- 构建时整体包在 `torch.autocast(..., enabled=False)` 里，保证表是 float32 算出来的。
- 频率公式在这里落地：`inv_freq = 1.0 / (rope_theta ** (torch.arange(0, dim, 2) / dim))`，`dim = d_model // n_heads`（**头维度**，不是 d_model，u3-l1 的 `effective_n_kv_heads` 概念在此也适用：RoPE 作用在每个头的 hs 维上，GQA 下 q 头与 kv 头的头维度相同，因此同一张表两边通用）。
- `freqs = einsum("i , j -> i j", seq, inv_freq)`（[olmo/model.py:L32](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L32) 引入 `einsum`）就是位置 × 频率的外积；随后 `torch.cat((freqs, freqs), dim=-1)` 把角度成对复制，`sin()/cos()` 后加上两个广播维存进 cache，键名分别为 `rope_pos_sin` / `rope_pos_cos`。

**rotate_half 与旋转的等价实现**。[olmo/model.py:L298-L305](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L298-L305)：`rotate_half` 把最后一维拆成前后两半 \(x_1, x_2\)，返回 `cat(-x2, x1)`；`apply_rotary_pos_emb` 则计算

\[ \text{out} = x \odot \cos + \text{rotate\_half}(x) \odot \sin \]

展开前一半维度就是 \( x_j\cos(m\omega_j) - x_{j+d/2}\sin(m\omega_j) \)，后一半是 \( x_{j+d/2}\cos(m\omega_j) + x_j\sin(m\omega_j) \)——与 4.2.1 的二维旋转公式逐项一致。这种「拆两半」写法与 RoPE 原论文的「相邻配对」只差一个固定的维度重排，二者等价，也是 GPT-NeoX / Llama 系代码的惯用形态。

**forward：增量解码的关键切片**。[olmo/model.py:L307-L324](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L307-L324)：三个要点——

1. `rope_full_precision=True` 时先把 q/k 升到 float32，算完再 `type_as` 转回，牺牲一点速度换数值稳定；
2. `query_len` 与 `key_len` 可以不同：带 KV cache 解码时 `key_len = 过去长度 + 1`，q 只占最后一个位置，所以 q 用的角度取自 `pos_sin[:, :, key_len - query_len : key_len, :]`——**query 永远对应序列末尾**；
3. k 用完整 `[0, key_len)` 角度旋转。这保证了「历史 KV 也被旋转过」，增量结果与全量计算一致（u3-l6 会做实验验证）。

**在哪里被调用**。每个 block 在构造时按需创建：[olmo/model.py:L465-L467](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L465-L467)（`if self.config.rope: self.rotary_emb = RotaryEmbedding(config, self.__cache)`）。真正施加旋转的位置在 `OLMoBlock.attention`：[olmo/model.py:L615-L625](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L615-L625)，注意顺序——先把 q/k 重排成 `(B, n_heads, T, hs)`、**先拼接 `layer_past`（历史 KV）、再旋转**。先拼后转保证历史 key 与新 key 用同一张角度表旋转，数值上完全等价于「各自旋转后再拼」。

另外注意所有 block 共享**同一个** `BufferCache` 实例（`OLMo.__init__` 中 `OLMoBlock.build(i, config, self.__cache)`，[olmo/model.py:L1115](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1115)）：N 层模型虽然创建了 N 个 `RotaryEmbedding`，但 sin/cos 表只存一份，第一个 block 构造时预热、其余全部命中缓存。

#### 4.2.4 代码实践

**实践目标**：完成规格要求的两个实验——(a) 对比只差 `rope=true/false` 的两个模型对同一段输入的 logits；(b) 从 `RotaryEmbedding` 取出旋转用的 `cos/sin`，打印前 4 个位置、前 8 个维度，验证频率随维度递减。

**操作步骤**（示例代码，CPU 可跑）：

```python
# 示例代码
import torch
from olmo.config import ModelConfig
from olmo.model import OLMo

def build(rope: bool) -> OLMo:
    torch.manual_seed(1118)
    cfg = ModelConfig(
        d_model=128, n_heads=4, n_layers=2,          # 头维度 hs = 128 // 4 = 32
        vocab_size=256, embedding_size=256,
        max_sequence_length=64, init_device="cpu",
        rope=rope, alibi=False,
        attention_dropout=0.0, embedding_dropout=0.0, residual_dropout=0.0,
    )
    return OLMo(cfg).eval()

torch.manual_seed(0)
input_ids = torch.randint(0, 256, (1, 10))

with torch.no_grad():
    out_rope = build(True)(input_ids).logits    # RoPE 模型
    out_wpe = build(False)(input_ids).logits    # 学习式位置嵌入模型

print("形状：", tuple(out_rope.shape), tuple(out_wpe.shape))
print("logits 最大绝对差：", (out_rope - out_wpe).abs().max().item())

# 取出旋转用的 sin / cos（get_rotary_embedding 是公开方法）
rope_module = build(True).transformer.blocks[0].rotary_emb
pos_sin, pos_cos = rope_module.get_rotary_embedding(16, torch.device("cpu"))
print("sin/cos 形状：", tuple(pos_sin.shape))   # (1, 1, 16, 32)
print("前 4 个位置 × 前 8 个维度的 cos：")
print(pos_cos[0, 0, :4, :8])
print("前后两半是否一致（维度配对的体现）：",
      torch.allclose(pos_cos[0, 0, :, :16], pos_cos[0, 0, :, 16:]))
```

**需要观察的现象**：

1. 两个模型输出形状都是 `(1, 10, 256)`，但数值明显不同——两种位置方案都成功注入了位置信息，且注入方式不同（注意两模型参数集也不同：`wpe` 多一张位置嵌入表，所以这里比较的是「整体行为差异」而非隔离变量）。
2. `pos_cos` 的第 0 行（位置 0）应全为 1.0，因为 \(\cos(0)=1\)。
3. 位置 1 那一行，从左到右数值迅速逼近 1.0——第 0 维是 \(\cos(1)\approx 0.5403\)，第 1 维 \(\cos(10000^{-1/16})\approx 0.846\)，之后依次 \(\approx 0.950、0.984、0.995、0.998、0.9995、0.9998\)（近似值，待本地验证）。**振荡越来越慢 = 频率随维度递减**，与 \(\omega_j=\theta^{-2j/d}\) 的几何衰减一致。
4. 最后一行输出 `True`：`cat((freqs, freqs))` 让前 16 维与后 16 维的角度完全相同，这正是 `rotate_half` 配对旋转所依赖的布局。

**预期结果**：`(1, 10, 256) (1, 10, 256)`；logits 差异为一个大于 0 的数；cos 表呈现「第 0 行全 1、之后各行高频在前低频在后」的形态。若你的环境中 `rope_theta` 用了非默认值（如官方的 500 000），衰减会明显变缓——可以试试在 `ModelConfig` 里改 `rope_theta=500000` 再打印一次对比。

#### 4.2.5 小练习与答案

**练习 1**：RoPE 模型的参数量比学习式位置嵌入模型多了多少？

**参考答案**：一个都没多。`RotaryEmbedding` 零参数（sin/cos 由公式即时算出并缓存），而 `wpe` 是一张 `max_sequence_length × d_model` 的可学习表。以 `max_sequence_length=2048、d_model=4096`（OLMo-7B 规模）计，学习式方案要额外背上 \(2048 \times 4096 \approx 8.4\text{M}\) 参数。

**练习 2**：为什么 `forward` 里 q 的角度切片是 `pos_sin[:, :, key_len - query_len : key_len, :]` 而不是从头开始？

**参考答案**：增量解码时输入只有一个新 token，但 k 里拼了历史 KV，`key_len = past_length + 1`，新 token 的绝对位置是 `key_len - 1`（即序列末尾）。从 `key_len - query_len` 起切片，正是让这批 query 对准它们在完整序列中的真实位置；若从头切片，每个新 token 都会被当成位置 0，解码结果立刻错乱。

**练习 3**：把 `rope_full_precision` 设为 `False` 会发生什么？为什么默认是 `True`？

**参考答案**：设为 `False` 后 q/k 保持输入精度（如 bf16）做旋转，速度略快；但低精度下三角函数的舍入误差会随位置累 积放大，长序列注意力分数可能失真。默认 `True` 强制在 float32 中计算旋转、完成后转回，是「用少量计算换数值稳定」的保守选择——与 u3-l2 讲过的 RMSNorm 把统计量锁在 float32 计算是同一种工程权衡。

### 4.3 注意力偏置：causal/ALiBi 构造与 BufferCache 复用

#### 4.3.1 概念说明

这一模块讲两个偏置矩阵，外加它们共同的「家」——`BufferCache`。

**causal bias（因果偏置）**：语言模型只能看过去、不能看未来。在分数矩阵上把「query i 对 key j（j > i）」的格子填成 dtype 最小值（`finfo.min`，约 \(-3.4\times 10^{38}\)），softmax 后这些位置权重趋近 0。注意填的是 `finfo.min` 而**不是** `-inf`：`-inf` 在相加/降精度时容易产生 NaN（`min + min = -inf`），而 `finfo.min` 参与普通算术仍有限。

**ALiBi bias**：给注意力分数加上「距离惩罚」——key 离 query 越远，分数被减得越多，且**每个头的惩罚斜率不同**：前面的头斜率陡（只关心近处），后面的头斜率缓（能看很远）。这相当于让不同头分工覆盖不同尺度的时间跨度，是比 RoPE 更简单的「相对位置」方案（不需要旋转，直接改分数）。

**BufferCache**：这两个矩阵以及 RoPE 的 sin/cos 都有「形状只增不减、内容确定性」的特点，为它们建一个全局缓存，长序列来一次、建一次，之后全部复用切片。

#### 4.3.2 核心流程

三个函数共用一个缓存模式：

```text
get_xxx(cache, seq_len, device):
  ├─ cache 命中（已存且 shape 足够长）？
  │    ├─ 是 → 设备不符则 .to(device) 并回写缓存；直接返回
  │    └─ 否 → 在 autocast 关闭下重建 float32 矩阵，写缓存，返回
```

causal 矩阵构造（`seq_len=4` 示意，`m` 代表 `finfo.min`）：

```text
key→    0     1     2     3
query 0  0     m     m     m
      1  0     0     m     m
      2  0     0     0     m
      3  0     0     0     0
```

ALiBi 矩阵构造分三步：

1. 广播相减 + 取绝对值再取负，得到基础距离矩阵 \(-|i-j|\)；
2. 按头计算斜率指数 \( m_h = \text{alibi\_bias\_max} \cdot h / H \)（\(h=1..H\)），得到每头系数 \( 2^{-m_h} \)；
3. 距离矩阵 × 每头系数，广播成 \((1, H, T, T)\)。

合并时机（`OLMo.forward`）：若外部传了 `attention_bias`、或传了 `attention_mask`、或启用了 alibi、或带 KV cache，就统一把 causal（+alibi）偏置物化成显式张量传给各 block；block 内部再按 `key_len` 切片、按 autocast 精度转换后交给 `F.scaled_dot_product_attention`。

#### 4.3.3 源码精读

**BufferCache 的存在理由**。[olmo/model.py:L108-L116](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L108-L116)：它就是 `dict` 的子类，docstring 写明了动机——FSDP 对 buffer 的处理行为不明确：不分片却会跨进程同步；而这些偏置里常有 `-inf`/极小值，同步时一旦发生类型转换就可能变 NaN。所以干脆绕开 buffer 机制，用普通 dict 自己管理。这是 u3-l1 提过的设计，这里看到了它的完整出处。

**causal 矩阵**。[olmo/model.py:L375-L381](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L375-L381)：`torch.triu(ones, diagonal=1)` 取出严格上三角（未来位置），`masked_fill_` 成 `finfo(dtype).min`，最后 `view(1, 1, T, T)` 加两个广播维。

**causal 的缓存包装**。[olmo/model.py:L384-L393](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L384-L393)：`get_causal_attention_bias` 实现了 4.3.2 的通用缓存模式，键名 `"causal_attention_bias"`。注意它**不切片**——命中时返回整个大矩阵，由调用方按需裁剪。

**ALiBi 矩阵**。[olmo/model.py:L396-L408](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L396-L408)：

- 第 397-401 行构造距离矩阵：`arange(1-seq_len, 1)` 两个方向 view 成 `(1,1,1,T)` 与 `(1,1,T,1)` 广播相减得 \(j-i\)，`abs_().mul_(-1)` 后即 \(-|i-j|\)；
- 第 404-405 行算每头指数：\(m_h = h \cdot \text{alibi\_bias\_max} / H\)；
- 第 408 行乘上 \(1/2^{m_h}\) 广播成 `(1, H, T, T)`。合并公式为：

  \[ \text{bias}[h, i, j] = -|i - j| \cdot 2^{-m_h} \]

  值得注意的是 ALiBi 自身**不分方向**（未来位置的格子同样只是距离惩罚），真正屏蔽未来靠的是与 causal bias 相加——两矩阵相加后未来格仍是 `min` 级别。

**ALiBi 的缓存包装与模型级入口**。[olmo/model.py:L1240-L1251](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1240-L1251) 的 `OLMo.get_alibi_attention_bias` 是同一模式的类方法版本（键名 `"alibi_attention_bias"`）。并且 [olmo/model.py:L1149-L1152](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1149-L1152) 在 `OLMo.__init__` 末尾对 alibi 模型做了**预热线身**：构造时就把两个矩阵按 `max_sequence_length` 建好，避免第一个 batch 才触发大矩阵构建。

**forward 中的合并逻辑**。[olmo/model.py:L1342-L1377](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1342-L1377)，四个触发条件（外部 bias / attention_mask / alibi / KV cache）满足其一时进入合并分支：

- alibi 模型：`attention_bias = causal + alibi`（[L1352-L1355](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1352-L1355)）；其他情况 bias 为 None 时补一个纯 causal（[L1356-L1357](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1356-L1357)）——注释（L1347-L1349）解释了为何带 KV cache 时必须给显式 bias：否则 `F.scaled_dot_product_attention` 在 q/k 长度不等时的因果计算不正确；
- attention_mask（padding 掩码，形状 `(B, T)`）转成 `(B,1,1,T)` 的 `min/0` 偏置后加到 bias 上（[L1364-L1372](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1364-L1372)）；
- 相加可能产生 `-inf`（`min + min` 下溢），于是 [L1373-L1376](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1373-L1376) 调用 `ensure_finite_` 把 `-inf` 拉回 `finfo.min`。`ensure_finite_` 的实现在 [olmo/torch_util.py:L81-L89](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py#L81-L89)：原地 `masked_fill_`。

**block 内的消费**。[olmo/model.py:L627-L648](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L627-L648)：`attention()` 先把 bias 切成 `[:, :, key_len - query_len : key_len, :key_len]`（同样为增量解码对齐），经 `_cast_attn_bias`（[L516-L531](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L516-L531)）转到 autocast 精度——转低精度本身也可能把 `min` 变成 `-inf`，所以这里再次调用 `ensure_finite_`——最后作为 `attn_mask` 传给 `_scaled_dot_product_attention`；而 `is_causal=attention_bias is None`（[L645](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L645)）：没有显式 bias 时才用 SDPA 内建的快速因果路径。

#### 4.3.4 代码实践

**实践目标**：验证缓存模式的三条性质（命中不重建、短序列复用长矩阵、构造即 float32），并亲手算一遍 ALiBi 的斜率。

**操作步骤**（示例代码，CPU 可跑）：

```python
# 示例代码
import torch
from olmo.model import BufferCache, OLMo, get_causal_attention_bias
from olmo.config import ModelConfig

# ① causal bias 与缓存复用
cache = BufferCache()
b8 = get_causal_attention_bias(cache, 8, torch.device("cpu"))
b8_again = get_causal_attention_bias(cache, 8, torch.device("cpu"))
b6 = get_causal_attention_bias(cache, 6, torch.device("cpu"))
print("b8 形状：", tuple(b8.shape))            # (1, 1, 8, 8)
print("同长度命中缓存（同一对象）：", b8_again is b8)   # 预期 True
print("更短长度复用（同一对象）：", b6 is b8)           # 预期 True
print("数据类型（float32）：", b8.dtype)
print("第一行：", b8[0, 0, 0])     # 位置 0：自己为 0，其余为 finfo.min
print("最后一行：", b8[0, 0, 7])   # 位置 7：全部可见，全 0

# ② ALiBi 偏置：逐头斜率
cfg = ModelConfig(
    d_model=64, n_heads=4, n_layers=2,
    vocab_size=256, embedding_size=256,
    max_sequence_length=16, init_device="cpu",
    rope=False, alibi=True,      # alibi 默认 alibi_bias_max=8.0
)
m_alibi = OLMo(cfg)
bias = m_alibi.get_alibi_attention_bias(16, torch.device("cpu"))
print("alibi 形状：", tuple(bias.shape))       # (1, 4, 16, 16)
print("头 0 在查询位置 4 的一行（前 5 个 key）：", bias[0, 0, 4, :5])
print("头 3 在查询位置 4 的一行（前 5 个 key）：", bias[0, 3, 4, :5])
```

**需要观察的现象**：
- ① 中两次 `is` 判定都为 `True`：缓存命中时返回**同一对象**，短序列直接借用长矩阵（配合 4.3.3 读到的「命中不切片」）。
- causal 矩阵第一行 `[0, min, min, ...]`，最后一行全 0；打印出的 `min` 是 `torch.finfo(torch.float32).min`（约 \(-3.40\times 10^{38}\)），不是 `-inf`。
- ② 中头 0 在距离 4 处的偏置约为 \(-4 \times 2^{-2} = -1.0\)（H=4、max=8 时 \(m_1 = 8 \times 1/4 = 2\)），头 3 约为 \(-4 \times 2^{-8} \approx -0.0156\)——**同样的距离，后面的头惩罚轻得多**，这就是 ALiBi 的多尺度分工。

**预期结果**：如上所列。头 0 那一行的近似值应为 `[-1.0, -0.75, -0.5, -0.25, 0.0]`（距离 4→0 递减），头 3 约为 `[-0.0156, -0.0117, -0.0078, -0.0039, 0.0]`；具体数值待本地验证。

#### 4.3.5 小练习与答案

**练习 1**：为什么 `causal_attention_bias` 用 `torch.finfo(dtype).min` 而不用 `-inf`？

**参考答案**：softmax 之前 bias 是**相加**合并的：`finfo.min + finfo.min` 会下溢成 `-inf`，`-inf` 再参与 SDPA 的浮点运算就可能产出 NaN。用 `finfo.min` 保证参与普通算术仍是有限值；即便如此仍有两处保险——合并后与降精度后各调一次 `ensure_finite_`（[L1376](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1376) 与 [L530](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L530)）把漏网的 `-inf` 拉回来。

**练习 2**：`get_causal_attention_bias(cache, 8, ...)` 之后调用 `get_causal_attention_bias(cache, 6, ...)`，返回的矩阵形状是多少？下游会不会因此出错？

**参考答案**：返回的是整个 `(1,1,8,8)` 大矩阵（缓存命中路径不做切片）。不会出错：block 内消费时会按 `[:, :, :key_len, :key_len]` 精确裁剪（`OLMo.forward` 的 L1368 与 `attention()` 的 L634 两级裁剪），大矩阵只是「素材库」。

**练习 3**：既然 ALiBi 这么简单（不旋转、无参数），为什么 OLMo 官方配置全部选了 RoPE？

**参考答案**：这是一个工程取舍（源码层面的事实是：本仓库所有官方配置均为 `rope: true`、`alibi: false`）。ALiBi 的斜率在训练后固定，插值外推要额外技巧；RoPE 通过调大 `rope_theta`（OLMo-2 用 500 000）就能显著扩展有效上下文，与官方长序列目标契合；且 ALiBi 与 FlashAttention 不兼容（[L1077-L1078](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1077-L1078) 的校验侧面印证），而官方大规模训练启用了 FlashAttention（如 [configs/official-0724/OLMo-7B.yaml:L18](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0724/OLMo-7B.yaml#L18)）。

## 5. 综合实践

**任务：一次实验串起三种位置方案 + RoPE 相对位置性质验证**。

**实践目标**：构建 wpe / rope / alibi 三个小模型，确认三者都「可用但行为不同」；再用 `RotaryEmbedding` 自身的旋转函数验证「注意力分数只依赖相对距离」这一 RoPE 的核心数学性质。

**操作步骤**（示例代码，CPU 可跑）：

```python
# 示例代码
import torch
from olmo.config import ModelConfig
from olmo.model import OLMo

def build(**pos) -> OLMo:
    torch.manual_seed(42)
    cfg = ModelConfig(
        d_model=128, n_heads=4, n_layers=2,
        vocab_size=256, embedding_size=256,
        max_sequence_length=64, init_device="cpu",
        attention_dropout=0.0, embedding_dropout=0.0, residual_dropout=0.0,
        **pos,
    )
    return OLMo(cfg).eval()

torch.manual_seed(0)
input_ids = torch.randint(0, 256, (1, 12))

with torch.no_grad():
    logits_wpe = build(rope=False, alibi=False)(input_ids).logits
    logits_rope = build(rope=True, alibi=False)(input_ids).logits
    logits_alibi = build(rope=False, alibi=True)(input_ids).logits   # 注意 alibi 需 flash_attention=False（默认即是）

print("三者形状一致：",
      logits_wpe.shape == logits_rope.shape == logits_alibi.shape)
print("wpe vs rope 最大差：", (logits_wpe - logits_rope).abs().max().item())
print("rope vs alibi 最大差：", (logits_rope - logits_alibi).abs().max().item())

# ---- RoPE 相对位置性质验证：同样距离、不同绝对位置 → 分数相同 ----
rope_module = build(rope=True).transformer.blocks[0].rotary_emb
pos_sin, pos_cos = rope_module.get_rotary_embedding(16, torch.device("cpu"))

q = torch.randn(1, 1, 1, 32)   # 一个 query 头向量 (B, nh, T=1, hs)
k = torch.randn(1, 1, 1, 32)   # 一个 key 头向量

def score_at(m, n):
    """把 q 放在位置 m、k 放在位置 n 旋转后的内积（注意力分数核心项）。"""
    q_r = rope_module.apply_rotary_pos_emb(pos_sin[:, :, m : m + 1], pos_cos[:, :, m : m + 1], q)
    k_r = rope_module.apply_rotary_pos_emb(pos_sin[:, :, n : n + 1], pos_cos[:, :, n : n + 1], k)
    return (q_r * k_r).sum().item()

print("距离 3（位置 2→5） 分数：", score_at(2, 5))
print("距离 3（位置 7→10）分数：", score_at(7, 10))
print("距离 5（位置 2→7） 分数：", score_at(2, 7))
```

**需要观察的现象与预期结果**：

1. 三个模型都能正常前向，logits 形状完全一致；两两最大差都大于 0——三种方案「注入位置的方式」确实不同（wpe 改输入、rope 改 q/k、alibi 改分数）。
2. 相对位置验证：`score_at(2,5)` 与 `score_at(7,10)` 应在 float32 误差内**相等**（同一对 q/k、同样相对距离 3），而 `score_at(2,7)`（距离 5）明显不同。这正是 \( q^\top R(n-m) k \) 的数值体现：分数只由「key 比 query 靠后多少」决定，与两 token 在句中的绝对位置无关。
3. 想再进一步：把 `score_at(2,5)` 换成 `score_at(5,2)`（距离变 -3，即 key 在 query 之前），分数会改变——RoPE 保留方向信息，这是它优于纯「对称距离」方案之处。

**思考题（选做）**：`build(rope=False, alibi=True)` 的模型如果同时设 `flash_attention=True` 会怎样？请先预测再实验，对照 [olmo/model.py:L1077-L1078](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1077-L1078) 的校验验证你的判断。

## 6. 本讲小结

- **位置方案是三选一**：`rope` / `alibi` 都为 `false` 时自动落到学习式 `wpe`；`alibi` 与 `rope` 互斥、`alibi` 与 `flash_attention` 互斥，均在 `OLMo.__init__` 构建瞬间以 `OLMoConfigurationError` 拦截。本仓库所有官方配置均选 RoPE，OLMo-2 把 `rope_theta` 调大到 500 000 以支持长上下文。
- **RoPE 零参数、只依赖相对位置**：频率 \(\omega_j = \theta^{-2j/d}\) 随维度几何递减；`rotate_half` + `cat((freqs, freqs))` 以「前后半配对」的方式实现二维旋转；由旋转矩阵正交性，注意力分数只依赖相对距离。
- **增量解码的正确性来自角度切片**：q 永远取 `[key_len - query_len, key_len)` 段角度、k 取完整段，且旋转发生在拼接 `layer_past` 之后——这保证 KV cache 复用历史 KV 时数值与全量计算一致。
- **causal bias 用 `finfo.min` 而非 `-inf`**，配合两处 `ensure_finite_`（合并 padding 掩码后、降精度转换后）防 NaN；ALiBi bias 为 \(-|i-j| \cdot 2^{-m_h}\)，逐头斜率不同实现多尺度感受野。
- **BufferCache 是绕开 FSDP buffer 同步的普通 dict**，四类张量（rope sin/cos、causal、alibi）共享「够长即复用、变长才重建」的单调缓存模式；alibi 模型在构造时即预热。
- **bias 的消费链**：`OLMo.forward` 合并（causal [+ alibi] [+ padding mask]）→ 传各 block → 按 `key_len` 切片、按 autocast 精度转换 → 作为 `attn_mask` 交给 SDPA；`is_causal` 快速路径只在无显式 bias 时启用。

## 7. 下一步学习建议

下一讲 **u3-l4 注意力实现：SDPA、FlashAttention、GQA 与文档掩码** 是本讲的直接下游：本讲生产的 `attention_bias` 将在那里被 `F.scaled_dot_product_attention` 与 `flash_attn_varlen_func` 真正消费。建议带着三个问题去读：

1. GQA 下 `n_kv_heads < n_heads` 时，同一个 `rotary_emb` 为什么能同时服务 q 和 k？（提示：RoPE 只看头维度 `hs`。）
2. `flash_attn_func` 分支要求 `attn_mask is None`（[olmo/model.py:L564](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L564)），这解释了为什么 alibi 与 FlashAttention 互斥。
3. 带文档掩码（`doc_lens`）时 bias 张量被完全绕开，改由 `cu_doc_lens` 驱动——位置方案此时如何自处？

若想巩固本讲，可回头重读 [olmo/model.py:L258-L324](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L258-L324) 并手推一遍 `rotate_half` 与二维旋转的对应关系；生成解码与 KV cache 的全流程实验则留到 u3-l6。
