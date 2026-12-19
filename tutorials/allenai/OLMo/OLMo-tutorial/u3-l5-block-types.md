# Block 形态：sequential、llama 与 block group

> 前置讲义：u3-l4（注意力实现）。本讲是模型架构单元（单元 3）的第五讲。

## 1. 本讲目标

学完本讲，你应该能够：

1. 说清 `OLMoBlock` 基类放了什么、子类放了什么，以及 `OLMoBlock.build` 工厂如何根据 `BlockType` 分发。
2. 对比 `OLMoSequentialBlock` 与 `OLMoLlamaBlock` 两种块形态在**投影方式、注意力实现、归一化位置、文档掩码支持**上的差异，并能用 `norm_after` 开关解释 sequential 块的 pre-norm / post-norm 两种计算顺序。
3. 解释 `block_group_size` 打组的动机（FSDP 包装粒度 + 减少 Python 层循环次数）、它的取值约束（必须整除 `n_layers`），以及为什么分组**不改变任何计算结果**、只改变模块树的组织方式。
4. 亲手验证：同一个模型的 `block_group_size=1` 与 `=2` 两个版本，前向输出逐元素一致。

## 2. 前置知识

本讲默认你已读过 u3-l1 到 u3-l4。这里补充三个还需要的直觉：

- **Transformer block（块）是什么**：Transformer 不是一整团计算，而是同构层的堆叠。一个"块"= 一次自注意力子层 + 一次前馈（MLP）子层 + 两条残差连接 + 若干归一化层。`n_layers=16` 的 OLMo2-1B 就是把同一个结构的块重复 16 次，逐块处理残差流（residual stream）。
- **pre-norm 与 post-norm**：归一化层放在子层**输入**前（`Attn(LN(x))` 加回 `x`）是 pre-norm，训练稳定，是大多数现代 LLM 的选择；放在子层**输出**处（`LN(Attn(x))` 加回 `x`）是 Swin 论文（Liu et al.）式的 post-norm 变体。OLMo 的 sequential 块两种都支持，用 `norm_after` 开关切换。
- **FSDP 与"包装单元"**：FSDP（Fully Sharded Data Parallel）把模型参数分片到各个 rank，包装（wrap）哪些模块，就决定了参数分片与梯度 all-gather/reduce 的粒度。把 2 个 block 包在同一个父容器里，FSDP 就能以"组"为单位包装。细节在 u5-l4 展开，本讲只需要"包装粒度"这个概念。

另外一个工程直觉：Python 的 `for` 循环每迭代一次就要发起多次 CUDA kernel 启动，层数越多，Python 层的调度开销越明显。把多个 block 收进一个父模块、让循环发生在父模块内部，能把模型主干循环的迭代次数按比例减少。

## 3. 本讲源码地图

| 文件 | 角色 |
| --- | --- |
| [olmo/model.py:411-675](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L411-L675) | `OLMoBlock` 抽象基类：公共部件的构建 + 共享的 `attention()` 入口 + `build()` 工厂 |
| [olmo/model.py:678-823](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L678-L823) | `OLMoSequentialBlock`：默认块形态，含 `norm_after` 分支 |
| [olmo/model.py:826-977](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L826-L977) | `OLMoLlamaBlock`：模仿 Llama 的块形态，重写了朴素注意力 |
| [olmo/model.py:1011-1067](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1011-L1067) | `OLMoBlockGroup`：块分组的父容器（继承 `nn.ModuleList`） |
| [olmo/model.py:1096-1123](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1096-L1123) | `OLMo.__init__` 中分组约束校验与 blocks / block_groups 的二选一构建 |
| [olmo/model.py:1383-1439](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1383-L1439) | `OLMo.forward` 主干：逐块循环与逐组循环的双分支 |
| [olmo/model.py:1828-1872](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1828-L1872) | state dict 在不同 `block_group_size` 间的键名重排 |
| [olmo/config.py:193-200](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L193-L200) | `BlockType` 枚举（sequential / llama） |
| [olmo/config.py:286-296](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L286-L296) | `block_type` 与 `block_group_size` 两个配置字段 |
| [olmo/config.py:472-475](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L472-L475) | `norm_after` 字段（post-norm 开关） |
| [olmo/config.py:796-826](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L796-L826) | `FSDPWrapStrategy`，其中 `by_block_group` 依赖本讲的分组 |
| [tests/model_test.py:476-503](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/model_test.py#L476-L503) | `test_block_groups`：官方对"分组前后输出一致"的断言 |
| [configs/official-0425/OLMo2-1B-stage1.yaml:10-41](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L10-L41) | OLMo2-1B 官方模型配置：`block_type: sequential` + `norm_after: true` |

## 4. 核心概念与源码讲解

### 4.1 OLMoBlock：块实现的公共骨架与 build 工厂

#### 4.1.1 概念说明

`OLMoBlock` 是所有块实现的抽象基类。它的设计思路和你在 u3-l2 见过的 `LayerNormBase` 一模一样——**模板方法模式**：

- **基类负责"造零件"**：所有块形态都需要的部件（dropout、激活函数、注意力输出投影 `attn_out`、前馈输出投影 `ff_out`、可选的 QK-norm、RoPE 模块、flash-attn 函数句柄、激活检查点钩子）统一在 `OLMoBlock.__init__` 里创建。
- **子类负责"定工序"**：零件怎么排（先归一化还是先投影、qkv 是一个投影还是三个投影），由子类的 `__init__`（补齐自己的零件）和 `forward`（决定计算顺序）决定。基类的 `forward` 是 `@abstractmethod`，逼着每个子类给出自己的装配顺序。

为什么这样设计？因为注意力计算本身（KV Cache 拼接、RoPE 施加、GQA 头复制、SDPA/flash 三选一分发）对两种块形态完全相同——u3-l4 已经精读过 `attention()`，本讲直接复用不重复展开。不同的只是"块怎么组织自己"，那就只把组织方式留给子类。

`OLMoBlock.build` 是创建块的**唯一入口**：`OLMo.__init__` 里的列表推导对每一层调用它，它按 `config.block_type` 分发到具体子类。新增一种块形态，只需要写一个子类、在 `BlockType` 加一个枚举值、在 `build` 里加一个分支。

#### 4.1.2 核心流程

```
OLMo.__init__(config)
  └─ blocks = [OLMoBlock.build(i, config, cache) for i in range(n_layers)]   # 每层一次
        └─ OLMoBlock.build 按 config.block_type 分发
              ├─ BlockType.sequential → OLMoSequentialBlock(layer_id, config, cache)
              └─ BlockType.llama      → OLMoLlamaBlock(layer_id, config, cache)

块内前向（由子类 forward 决定）：
  x ──→ 子类自己的投影/归一化工序 ──→ self.attention(q, k, v, ...)   # 基类共享方法（u3-l4）
                                        └─ 返回 (att, present)
        ──→ attn_out 投影 ──→ 残差合并 ──→ FFN ──→ 残差合并 ──→ 返回
```

#### 4.1.3 源码精读

**① 基类构造：统一造零件**

[olmo/model.py:411-424](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L411-L424) 定义了基类签名，并确定 MLP 内部宽度：

```python
class OLMoBlock(nn.Module):
    """
    A base class for transformer block implementations.
    """
    def __init__(self, layer_id: int, config: ModelConfig, cache: BufferCache):
        super().__init__()
        self.layer_id = layer_id
        self.config = config
        self.hidden_size = (
            config.mlp_hidden_size if config.mlp_hidden_size is not None else config.mlp_ratio * config.d_model
        )
```

这段代码声明了"每个块知道自己是谁"（`layer_id`，初始化和激活检查点策略都要用到层数）以及 MLP 隐藏宽度（`mlp_hidden_size` 未设时取 `mlp_ratio * d_model`）。

[olmo/model.py:428-481](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L428-L481) 是零件清单，关键几件：

- `self.dropout = Dropout(config.residual_dropout)`：残差分支上的 dropout；
- `self.k_norm / self.q_norm`：只有 `config.attention_layer_norm` 为真才创建，且 `k_norm` 的 `size` 按 GQA 的 KV 维度收缩（u3-l2 讲过）；
- `self.act = Activation.build(config)`：激活函数（默认 SwiGLU，无参数模块）；
- `self.attn_out`：注意力输出投影，\(D \to D\)；
- `self.ff_out`：MLP 输出投影，从激活输出维度映回 \(D\)，并打上 `self.ff_out._is_residual = True` 标记——这个标记在 u5-l2 讲参数分组（是否做 weight decay）时会被用上；
- 若 `config.rope`，创建 `self.rotary_emb = RotaryEmbedding(config, self.__cache)`；
- 若 `config.flash_attention`，尝试导入 flash-attn 的两个函数并存成句柄，**缺包时静默降级**（`try/except ModuleNotFoundError: pass`），后续回落到 PyTorch SDPA（u3-l4 的三分支）。

注意：基类**不创建** `attn_norm` / `ff_norm` / qkv 投影——这些在不同形态中长得不一样，留给子类。

**② 共享的注意力入口与抽象 forward**

[olmo/model.py:588-654](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L588-L654) 的 `attention()` 方法被两种块形态共用：QK-norm、头重排、`layer_past` 拼接、RoPE 施加、attention bias 裁剪与 dtype 治理，最后调 `_scaled_dot_product_attention` 三选一（详见 u3-l4）。

[olmo/model.py:656-666](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L656-L666) 把 `forward` 声明为抽象方法：

```python
@abstractmethod
def forward(self, x, attention_bias=None, layer_past=None, use_cache=False,
            max_doc_len=None, cu_doc_lens=None):
    raise NotImplementedError
```

这是模板方法模式的"留白"：输入输出签名固定（输入残差流 `x`，输出 `(新残差流, 可选 KV Cache)`），工序由子类填。

**③ build 工厂与 BlockType**

[olmo/model.py:668-675](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L668-L675)：

```python
@classmethod
def build(cls, layer_id: int, config: ModelConfig, cache: BufferCache) -> OLMoBlock:
    if config.block_type == BlockType.sequential:
        return OLMoSequentialBlock(layer_id, config, cache)
    elif config.block_type == BlockType.llama:
        return OLMoLlamaBlock(layer_id, config, cache)
    else:
        raise NotImplementedError(f"Unknown block type: '{config.block_type}'")
```

这段代码把"块形态"的选择收敛到一个出口。对应配置侧，[olmo/config.py:193-200](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L193-L200) 定义枚举：

```python
class BlockType(StrEnum):
    sequential = "sequential"
    llama = "llama"
```

[olmo/config.py:286-289](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L286-L289) 是模型配置里的开关字段 `block_type: BlockType = BlockType.sequential`——**默认 sequential**。也就是说你在 YAML 里写 `model.block_type: llama` 即可全模型切换形态，一行不用改代码。

**④ 基类的初始化与激活检查点钩子**

[olmo/model.py:483-506](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L483-L506) 的 `reset_parameters()` 只初始化基类持有的零件（`attn_out` / `ff_out` / QK-norm），并且尺度与 `layer_id`、`init_fn` 相关（u8-l3 会展开三种 `InitFnType` 的公式）。[olmo/model.py:508-514](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L508-L514) 的 `set_activation_checkpointing()` 只在 `fine_grained` 策略下给块内装上 `_activation_checkpoint_fn` 钩子，其他策略下清空——整块粒度的检查点是在 `OLMo.forward` / `OLMoBlockGroup.forward` 层面做的（见 4.3）。

#### 4.1.4 代码实践

**实践 4.1：用 build 工厂造两种块，观察分发**

1. **实践目标**：确认 `OLMoBlock.build` 是唯一的块创建入口，且两种 `BlockType` 分发到不同的类。
2. **操作步骤**（示例代码，纯 CPU 可运行）：

```python
# 示例代码：build_factory_demo.py
from olmo.config import BlockType, ModelConfig
from olmo.model import OLMoBlock, BufferCache

cfg = ModelConfig(d_model=64, n_heads=2, n_layers=2, vocab_size=256,
                  max_sequence_length=32, init_device="cpu")
cache = BufferCache()

b1 = OLMoBlock.build(0, cfg, cache)
cfg_llama = cfg.__class__(**{**cfg.__dict__, "block_type": BlockType.llama})
b2 = OLMoBlock.build(0, cfg_llama, cache)

print(type(b1).__name__, type(b2).__name__)
print(b1.hidden_size, b1.act)
```

3. **需要观察的现象**：打印出的两个类型名分别是 `OLMoSequentialBlock` 与 `OLMoLlamaBlock`；`hidden_size` 等于 `mlp_ratio * d_model`（默认 `mlp_ratio=4`，即 256）；`act` 是 `SwiGLU` 实例。
4. **预期结果**：两次 `build` 返回不同子类实例，其余基类部件（`attn_out`、`ff_out`、`dropout`）两者都有。若打印 `cfg.block_type` 应分别为 `sequential` 与 `llama`。（运行结果待本地验证）

#### 4.1.5 小练习与答案

**练习 1**：想让整个模型用 llama 块，最短路径是什么？

**答案**：改配置而非改代码——YAML 里 `model.block_type: llama`（或 `ModelConfig(block_type=BlockType.llama)`）。`OLMo.__init__` 里对每一层统一调用 `OLMoBlock.build`（见 4.3.3 的构建代码），工厂会自动分发。

**练习 2**：为什么 `build` 是定义在基类上的 classmethod，而不是让 `OLMo.__init__` 直接写 if/else？

**答案**：单一出口原则。所有调用方（目前是 `OLMo.__init__` 的列表推导，见 [olmo/model.py:1115](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1115)）只认识 `OLMoBlock.build`，不感知具体子类。新增形态时只改工厂与枚举，调用方零改动。

**练习 3**：`q_norm` / `k_norm` 默认存在于块里吗？

**答案**：不存在。只有 `config.attention_layer_norm=True` 才创建（[olmo/model.py:434-441](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L434-L441)）。官方 OLMo2 配置开启了它（如 [configs/official-0425/OLMo2-1B-stage1.yaml:27](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L27) 的 `attention_layer_norm: true`），这是 u3-l2 讲过的 QK norm。

---

### 4.2 两种块形态：OLMoSequentialBlock 与 OLMoLlamaBlock

#### 4.2.1 概念说明

两种形态共享同一套注意力计算（基类 `attention()`），差异集中在三处：

| 差异点 | OLMoSequentialBlock | OLMoLlamaBlock |
| --- | --- | --- |
| qkv 投影 | 一个融合投影 `att_proj`，一次算出 q、k、v 再 `split` | 三个独立投影 `q_proj` / `k_proj` / `v_proj` |
| 注意力算子 | 基类 `_scaled_dot_product_attention`：flash_attn_varlen（文档掩码）→ flash_attn → PyTorch SDPA 三选一 | 重写为朴素实现：`matmul` + `softmax` + `matmul` |
| 归一化位置 | `norm_after` 可切换：默认 pre-norm，`true` 时切换为 Swin 式 post-norm | 恒 pre-norm，没有 `norm_after` 分支 |
| 文档掩码（doc_lens） | 支持（走 flash_attn_varlen） | 不支持，直接抛 `NotImplementedError` |
| fine-grained 激活检查点 | attn_norm、attention、ff_norm、act 均可被包装 | 只有 FFN 部分（ff_norm、act）被包装，注意力部分不包装 |

一个容易搞错的事实要先澄清：**本仓库所有官方配置（包括 OLMo2-1B/7B/13B）用的都是 `sequential`**。对整个 `configs/` 目录检索 `block_type`，所有配置文件写的都是 `sequential`，没有任何官方配置用 `llama`；`llama` 是代码层支持的可选形态，用于"某些操作模仿 Llama 的行为"（[olmo/config.py:197-200](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L197-L200) 的枚举注释原话）。而 OLMo-2 的"post-norm 架构"是通过 **sequential + `norm_after: true`** 实现的——见 [configs/official-0425/OLMo2-1B-stage1.yaml:22](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L22)（`block_type: sequential`）与 [同文件:29](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L29)（`norm_after: true`）。

#### 4.2.2 核心流程

**sequential 块，pre-norm（默认，`norm_after=false`）**：

\[ x' = x + \mathrm{Attn}_{\text{out}}\big(\mathrm{LN}(x)\big), \qquad x'' = x' + \mathrm{FF}_{\text{out}}\big(\mathrm{LN}(x')\big) \]

**sequential 块，post-norm（`norm_after=true`，Swin 论文的变体，OLMo-2 采用）**：

\[ x' = x + \mathrm{LN}\big(\mathrm{Attn}_{\text{out}}(x)\big), \qquad x'' = x' + \mathrm{LN}\big(\mathrm{FF}_{\text{out}}(x')\big) \]

区别只在于 LN 作用在**子层输入**还是**子层输出**。写成伪代码：

```
# sequential，norm_after = False（默认）
h      = attn_norm(x)          # 先归一化
qkv    = att_proj(h)           # 融合投影
q,k,v  = split(qkv, fused_dims)
att    = attention(q, k, v, ...)          # 基类共享方法
x      = x + dropout(att)      # 第一条残差
og_x   = x
h2     = ff_norm(x)            # 先归一化
x      = ff_out( act( ff_proj(h2) ) )
x      = og_x + dropout(x)     # 第二条残差

# sequential，norm_after = True：attn_norm/ff_norm 挪到 att 与 FF 输出之后
# llama：形状与上面 pre-norm 相同，但 q/k/v 由三个独立投影产生，注意力走朴素实现
```

**llama 块**（恒 pre-norm）：

```
x_normed = attn_norm(x)
q, k, v  = q_proj(x_normed), k_proj(x_normed), v_proj(x_normed)   # 分离投影
att      = attention(q, k, v, ...)   # 基类入口，但算子被重写为朴素 matmul+softmax
x        = x + dropout(att)
og_x     = x
x        = og_x + dropout( ff_out( act( ff_proj( ff_norm(x) ) ) ) )
```

**投影维度的数学**。设 \(D\) 为 `d_model`、\(n_h\) 为 `n_heads`、\(n_{kv}\) 为有效的 KV 头数（`effective_n_kv_heads`，GQA/MQA 场景由 [olmo/config.py:477-489](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L477-L489) 推断），则 sequential 的融合投影输出宽度为：

\[ D + 2 \cdot n_{kv} \cdot \frac{D}{n_h} \]

普通多头（\(n_{kv}=n_h\)）时是 \(3D\)；GQA（如 4 个 KV 头对 16 个 Q 头）时显著小于 \(3D\)，这正是 u3-l1 说过的 GQA 省参数的落点。

#### 4.2.3 源码精读

**① sequential 块的零件：fused_dims 与双 norm**

[olmo/model.py:685-705](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L685-L705)：

```python
head_dim = config.d_model // config.n_heads
self.fused_dims = (
    config.d_model,                                   # q
    config.effective_n_kv_heads * head_dim,           # k
    config.effective_n_kv_heads * head_dim,           # v
)
self.att_proj = nn.Linear(config.d_model, sum(self.fused_dims), ...)
self.ff_proj = nn.Linear(config.d_model, self.hidden_size, ...)
self.attn_norm = LayerNorm.build(config, size=config.d_model)
self.ff_norm = LayerNorm.build(config, size=config.d_model)
```

这段代码定义了融合投影的三个输出段宽（q/k/v），`fused_dims` 稍后在 `forward` 里传给 `qkv.split(self.fused_dims, dim=-1)` 精确切分。`LayerNorm.build` 工厂按 `layer_norm_type` 决定标准 LN 还是 RMSNorm（u3-l2）。

**② sequential 的 forward：norm_after 四连分支**

[olmo/model.py:728-823](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L728-L823) 是完整的装配工序。注意力子层的前半段：

```python
# apply norm before
if not self.config.norm_after:
    ...
    h = self.attn_norm(x)      # pre-norm：先归一化再投影
else:
    h = x                       # post-norm：直接投影原始 x

qkv = self.att_proj(h)
...
q, k, v = qkv.split(self.fused_dims, dim=-1)
```

后半段（[olmo/model.py:786-794](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L786-L794)）：

```python
if self.config.norm_after:
    ...
    att = self.attn_norm(att)   # post-norm：归一化注意力输出

x = x + self.dropout(att)       # 第一条残差合并
```

FFN 子层同样用 `norm_after` 分支（[olmo/model.py:800-821](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L800-L821)）：pre-norm 时先 `ff_norm(x)` 再投影，post-norm 时对 `ff_out(...)` 的结果归一化。配置侧依据是 [olmo/config.py:472-475](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L472-L475)：

```python
norm_after: bool = False
"""
Apply norm after the attention/feedforward layers rather than before,
as introduced in the Swin transformer paper (Liu et al).
"""
```

另外注意 [olmo/model.py:746-750](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L746-L750)、[762-773](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L762-L773)、[800-818](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L800-L818)：sequential 的 attn_norm、attention、ff_norm、act 每一步都有 `_activation_checkpoint_fn` 包装分支，即 fine-grained 策略下四个部件都参与重算。

**③ llama 块的零件：三个分离投影**

[olmo/model.py:834-863](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L834-L863)：

```python
self.attn_norm = LayerNorm.build(config)
self.ff_norm = LayerNorm.build(config)
if config.multi_query_attention:
    q_proj_out_dim = config.d_model
    k_proj_out_dim = config.d_model // config.n_heads   # MQA：单个 KV 头
    v_proj_out_dim = config.d_model // config.n_heads
else:
    q_proj_out_dim = config.d_model
    k_proj_out_dim = config.d_model
    v_proj_out_dim = config.d_model
self.q_proj = nn.Linear(config.d_model, q_proj_out_dim, ...)
self.k_proj = nn.Linear(config.d_model, k_proj_out_dim, ...)
self.v_proj = nn.Linear(config.d_model, v_proj_out_dim, ...)
```

这段代码把融合的 `att_proj` 拆成三个独立 `nn.Linear`——Llama 系模型的命名与结构习惯。注意维度分支只覆盖**普通多头**与 **MQA** 两种情况；GQA（设置 `n_kv_heads`）的投影维度并未在此处理，而 sequential 块是经由 `fused_dims` 用 `effective_n_kv_heads` 统一处理的，测试也只对 sequential 参数化了 mqa/gqa 组合（[tests/model_test.py:204](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/model_test.py#L204) 只参数化 `BlockType.sequential`）。实践上应避免 `llama + GQA` 的组合。

**④ llama 重写注意力算子：朴素实现 + 拒绝文档掩码**

[olmo/model.py:888-919](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L888-L919)：

```python
if max_doc_len is not None or cu_doc_lens is not None:
    raise NotImplementedError(
        f"attention document masking is not implemented for {self.__class__.__name__}"
    )

attn_weights = torch.matmul(q, k.transpose(-2, -1)) / math.sqrt(q.size(-1))
...
attn_weights += attn_bias
attn_weights = nn.functional.softmax(attn_weights, dim=-1).to(q.dtype)
attn_weights = nn.functional.dropout(attn_weights, p=dropout_p)
return torch.matmul(attn_weights, v)
```

这段代码重写了基类的三分支分发（u3-l4），改为手写的 \(\mathrm{softmax}(QK^\top/\sqrt{d})V\)。因果偏置从 `get_causal_attention_bias` 缓存里取（[olmo/model.py:909-910](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L909-L910)）。代价是显式的注意力权重矩阵（\(O(T^2)\) 显存），收益是完全可控、不依赖 flash-attn/SDPA 行为。**文档掩码（doc_lens，u3-l4）在这里被明确拒绝**。

**⑤ llama 的 forward：恒 pre-norm**

[olmo/model.py:921-977](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L921-L977)：

```python
x_normed = self.attn_norm(x)
q = self.q_proj(x_normed)
k = self.k_proj(x_normed)
v = self.v_proj(x_normed)
...
att, cache = self.attention(q, k, v, attention_bias, layer_past=layer_past, use_cache=use_cache, ...)
x = x + self.dropout(att)
og_x = x
x = self.ff_norm(x)
x = self.ff_proj(x)
x = self.act(x)
x = self.ff_out(x)
x = self.dropout(x)
x = og_x + x
```

对照 sequential 的 forward 可以看到：没有任何 `norm_after` 分支，LN 恒定作用在子层输入上；且 [olmo/model.py:964-972](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L964-L972) 只有 FFN 部分（`ff_norm`、`act`）带 `_activation_checkpoint_fn` 包装，注意力部分没有——即 fine-grained 检查点下两者的重算范围不同。

#### 4.2.4 代码实践

**实践 4.2：打印两种块的模块树，找出子模块差异**

1. **实践目标**：直观看到两种块形态的零件表差异（`att_proj` vs `q_proj/k_proj/v_proj`），其余部件一致。
2. **操作步骤**（示例代码，纯 CPU 可运行）：

```python
# 示例代码：block_tree_demo.py
import torch
from olmo.config import BlockType, ModelConfig
from olmo.model import OLMo

def make(block_type):
    torch.manual_seed(0)
    cfg = ModelConfig(d_model=64, n_heads=2, n_layers=2, vocab_size=256,
                      max_sequence_length=32, init_device="cpu",
                      block_type=block_type)
    return OLMo(cfg).eval()

seq_model = make(BlockType.sequential)
llama_model = make(BlockType.llama)

print("=== sequential block 0 ===")
print(seq_model.transformer.blocks[0])
print("=== llama block 0 ===")
print(llama_model.transformer.blocks[0])

# 参数名对照
seq_names = dict(seq_model.transformer.blocks[0].named_parameters())
llama_names = dict(llama_model.transformer.blocks[0].named_parameters())
print("只在 sequential 中:", sorted(set(seq_names) - set(llama_names)))
print("只在 llama 中:", sorted(set(llama_names) - set(seq_names)))
```

3. **需要观察的现象**：两个块都有 `attn_norm`、`ff_norm`、`attn_out`、`ff_proj`、`ff_out`；差异集中在投影——sequential 有 `att_proj.weight`（+bias），llama 有 `q_proj/k_proj/v_proj` 三组。默认配置（`include_bias=True`、`layer_norm_type=default`、`activation_type=swiglu`、无 rope/alibi）下两个块都会带 `wpe` 位置嵌入（在模型层）。
4. **预期结果**：`只在 sequential 中` 打印出 `att_proj` 相关键，`只在 llama 中` 打印出 `q_proj`、`k_proj`、`v_proj` 相关键；块的参数**总量应相等**——普通多头下融合投影 \(D \times 3D + 3D\) 与三个分离投影 \(3 \times (D \times D + D)\) 逐项相同，可用 `sum(p.numel() for p in block.parameters())` 对比验证（若你的环境中两者不一致，请记录差异，待本地验证）。

#### 4.2.5 小练习与答案

**练习 1**：`d_model=128`、`n_heads=2`、GQA `n_kv_heads=1` 时，sequential 块的 `att_proj` 输出宽度是多少？

**答案**：头维 \(128/2=64\)，融合宽度 \(= D + 2\cdot n_{kv}\cdot d_h = 128 + 2\times1\times64 = 256\)。对照 [olmo/model.py:689-694](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L689-L694) 的 `fused_dims=(128, 64, 64)`，`sum` 为 256。比普通多头的 \(3\times128=384\) 窄，这就是 GQA 的参数节省。

**练习 2**：llama 块为什么不能用于文档掩码（`doc_lens`）训练？

**答案**：它把注意力算子重写为朴素 matmul+softmax，没有 varlen 分支；传入 `max_doc_len`/`cu_doc_lens` 时直接抛 `NotImplementedError`（[olmo/model.py:899-902](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L899-L902)）。文档掩码依赖 `flash_attn_varlen_func`（u3-l4），只在 sequential 块的基类实现里可用。

**练习 3**：`norm_after=true` 时，归一化发生在残差合并的哪一侧？这还是 pre-norm 吗？

**答案**：发生在子层输出、残差合并**之前**：\(x' = x + \mathrm{LN}(\mathrm{Attn}(x))\)。不再是 pre-norm，而是 Swin 论文式的作用于分支输出的 post-norm（[olmo/config.py:472-475](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L472-L475)）。OLMo2-1B 官方配置即采用此设置（[configs/official-0425/OLMo2-1B-stage1.yaml:29](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L29)）。

---

### 4.3 block 分组：OLMoBlockGroup 与 block_group_size

#### 4.3.1 概念说明

`block_group_size`（默认 1）把**相邻的 g 个 block 包进同一个父容器 `OLMoBlockGroup`**。当 g=1 时模型树里是 `transformer.blocks`（N 个块的平铺列表）；g>1 时变成 `transformer.block_groups`（N/g 个组，每组 g 个块）。

为什么要分组？配置字段的 docstring 给出了主要动机（[olmo/config.py:291-296](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L291-L296)）：

> The number of blocks to group together into a single parent block. This has no affect on the number of parameters in the model and is only used to wrap groups of blocks together with a single FSDP wrapper during training.

即：**为 FSDP 提供一个"多块合一"的包装单元**。FSDP 的 `by_block_group` 包装策略（[olmo/config.py:807-811](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L807-L811)，要求 g>1）会把每个组整体作为一个 FSDP 实例。组越大，FSDP 的通信归并次数越少、每次 all-gather 的缓冲越大——这是典型的粒度权衡（u5-l4 展开）。

其次是一个顺带的工程收益：`OLMo.forward` 主干的 Python 层循环从 N 次降到 N/g 次（循环下沉到 `OLMoBlockGroup.forward` 内部），减少 Python 调度开销。

最重要的性质是：**分组不改变任何数学**。分组发生在所有 block 创建与参数初始化之后，只是把既有模块对象重新装进一个 `nn.ModuleList` 容器——参数不多不少、计算顺序不变。所以同一组权重在 g=1 与 g=2 下前向输出必须逐元素一致，官方测试就断言了这一点。唯一"看起来变了"的是 state dict 的键名（`transformer.blocks.3.xxx` vs `transformer.block_groups.1.1.xxx`），模型提供了自动重排来抹平这个差异。

#### 4.3.2 核心流程

```
OLMo.__init__：
  校验：0 < g <= n_layers 且 n_layers % g == 0，否则抛 OLMoConfigurationError
  blocks = [OLMoBlock.build(i, ...) for i in range(n_layers)]   # 先建 N 个块（与分组无关）
  if g > 1:
      transformer["block_groups"] = [OLMoBlockGroup(config, i, blocks[i:i+g]) for i in range(0, N, g)]
  else:
      transformer["blocks"] = nn.ModuleList(blocks)

OLMo.forward 主干（双分支，数学等价）：
  if g == 1:  逐块 for 循环，每块传 layer_past
  else:       逐组 for 循环，layers_past 按 [k*g, (k+1)*g) 切片传给组
  组内：OLMoBlockGroup.forward 再对 g 个块循环，还原全局层号后做激活检查点决策

load_state_dict：
  _make_state_dict_compatible 检测 checkpoint 的 g 与当前模型的 g 是否一致，
  不一致则先展平（block_groups.G.B → blocks.N）再按当前 g 重新分组
```

约束的数学表达：设层数 \(L\)、组大小 \(g\)，合法当且仅当

\[ 0 < g \le L \quad\text{且}\quad L \bmod g = 0 \]

例如 \(L=16\) 合法的 \(g\in\{1,2,4,8,16\}\)；\(g=5\) 在构造瞬间就会报错。

#### 4.3.3 源码精读

**① 配置与约束校验**

[olmo/config.py:291-296](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L291-L296) 定义字段（docstring 见上）。校验在模型构造的最早期，[olmo/model.py:1096-1100](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1096-L1100)：

```python
if not (
    0 < self.config.block_group_size <= self.config.n_layers
    and self.config.n_layers % self.config.block_group_size == 0
):
    raise OLMoConfigurationError("n layers must be divisible by block group size")
```

这段代码保证组内切分不出现"半块"：余数无法成组的配置在 `OLMo(config)` 那一行立即失败，而不是训练中途崩掉。

**② 构建：先建块、后装组**

[olmo/model.py:1115-1123](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1115-L1123)：

```python
blocks = [OLMoBlock.build(i, config, self.__cache) for i in range(config.n_layers)]
if self.config.block_group_size > 1:
    block_groups = [
        OLMoBlockGroup(config, i, blocks[i : i + config.block_group_size])
        for i in range(0, config.n_layers, config.block_group_size)
    ]
    self.transformer.update({"block_groups": nn.ModuleList(block_groups)})
else:
    self.transformer.update({"blocks": nn.ModuleList(blocks)})
```

两个关键观察：其一，**blocks 列表永远先完整构建**，分组只是把现成的块对象切片装进新容器，不创建任何新参数、不消耗随机数——这就是"分组不改变初始化结果"的代码依据。其二，`transformer` 里 `blocks` 与 `block_groups` **互斥**，同一时刻只有其一，所以后续代码（`reset_parameters`、`set_activation_checkpointing`、`forward`）都要按分组与否走两条对称的分支。

**③ OLMoBlockGroup：一个带记号的 ModuleList**

[olmo/model.py:1011-1017](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1011-L1017)：

```python
class OLMoBlockGroup(nn.ModuleList):
    def __init__(self, config: ModelConfig, layer_offset: int, modules: Optional[Iterable[nn.Module]] = None):
        super().__init__(modules)
        self.config = config
        self.layer_offset = layer_offset
        self.activation_checkpointing_strategy: Optional[ActivationCheckpointingStrategy] = None
        self._activation_checkpoint_fn = activation_checkpoint_function(self.config)
```

这段代码继承 `nn.ModuleList`（天然支持迭代、索引），额外记住 `layer_offset`——本组第一块的全局层号。它是激活检查点策略按**全局层号**取模判断的关键（见下）。

**④ 组内 forward：还原全局层号 + 逐块检查点决策**

[olmo/model.py:1019-1056](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1019-L1056)：

```python
attn_key_values: Optional[List[...]] = [] if use_cache else None
for block_idx, block in enumerate(self):
    layer_past = None if layers_past is None else layers_past[block_idx]
    block_idx += self.layer_offset
    if should_checkpoint_block(self.activation_checkpointing_strategy, block_idx):
        x, cache = self._activation_checkpoint_fn(block, x, attention_bias=..., layer_past=layer_past, ...)
    else:
        x, cache = block(x, attention_bias=..., layer_past=layer_past, ...)
    if attn_key_values is not None:
        attn_key_values.append(cache)
return x, attn_key_values
```

`enumerate` 得到的是组内序号（0..g-1），加上 `layer_offset` 才是全局层号；随后用 [olmo/model.py:91-105](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L91-L105) 的 `should_checkpoint_block(strategy, block_idx)` 判断本层是否做整块激活检查点——`one_in_two`、`one_in_three`、`two_in_three` 等策略全部按全局层号取模，因此**无论怎么分组，检查点落点都不变**。注意 KV Cache 的收集从组内列表最终 `extend` 成全局列表（见下）。

**⑤ OLMo.forward 主干的双分支**

[olmo/model.py:1383-1439](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1383-L1439) 先判 `block_group_size == 1` 走逐块循环（[1384-1415](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1384-L1415)），否则走分组循环。分组分支的 `layers_past` 切片（[olmo/model.py:1416-1439](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1416-L1439)）：

```python
for group_idx, block_group in enumerate(self.transformer.block_groups):
    ...
    layers_past = (
        None
        if past_key_values is None
        else past_key_values[
            group_idx * self.config.block_group_size : (group_idx + 1) * self.config.block_group_size
        ]
    )
    x, cache = block_group(x, attention_bias=..., layers_past=layers_past, ...)
    if attn_key_values is not None:
        attn_key_values.extend(cache)     # 组内列表摊平进全局列表
```

这段代码把推理时的 `past_key_values`（每层一对 KV 张量，u3-l6 展开）按组切片传入，返回的组内列表再 `extend` 摊平——外部使用者看到的仍是"每层一项"的平坦结构，分组对 KV Cache 的消费者完全透明。

**⑥ 激活检查点与初始化的分组分发**

[olmo/model.py:1155-1163](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1155-L1163)（`set_activation_checkpointing`）与 [olmo/model.py:1232-1238](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1232-L1238)（`reset_parameters` 尾部）都按 `block_group_size` 分发到组或块，两条路径最终做的事一样（逐层重置/设置）。

**⑦ state dict 的自动重排**

[olmo/model.py:1828-1872](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1828-L1872) 在 `load_state_dict` 前检测 checkpoint 保存时的组大小与当前配置是否一致，不一致则两步走：先把 `transformer.block_groups.G.B.xxx` 展平回 `transformer.blocks.N.xxx`（\(N = G \cdot g_{\text{ckpt}} + B\)），再按当前 g 重新分组（\(G = N // g,\ B = N \bmod g\)）。这意味着**用 g=2 保存的 checkpoint 可以无缝加载进 g=1 的模型，反之亦然**。顺带一提，同函数上方（[olmo/model.py:1810-1826](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1810-L1826)）还处理了更老版本 checkpoint 中单一 `norm` 键拆成 `attn_norm`/`ff_norm` 的兼容问题。

**⑧ 官方测试的等价性断言**

[tests/model_test.py:476-503](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/model_test.py#L476-L503) 的 `test_block_groups` 用 `n_layers=9, block_group_size=3` 建两个模型，经 `_make_state_dict_compatible` 互载权重后断言：

```python
torch.testing.assert_close(block_groups_output, no_block_groups_output)
```

这是"分组不改变计算"的官方背书，也是下面实践的蓝本。

#### 4.3.4 代码实践

**实践 4.3：验证 `block_group_size=2` 与 `=1` 输出逐元素一致**

1. **实践目标**：亲手证明分组只是容器重组——参数一致、前向输出一致；并验证不整除的 g 会被拒绝。
2. **操作步骤**（示例代码，纯 CPU 可运行；蓝本是 [tests/model_test.py:476-503](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/model_test.py#L476-L503)）：

```python
# 示例代码：block_group_demo.py
import torch
from olmo.config import ModelConfig
from olmo.model import OLMo

def make(g):
    torch.manual_seed(1234)   # 每次构建前重置种子
    cfg = ModelConfig(d_model=64, n_heads=2, n_layers=4, vocab_size=256,
                      max_sequence_length=32, init_device="cpu",
                      block_group_size=g)
    return OLMo(cfg).eval()

g1, g2 = make(1), make(2)
print(list(g1.transformer.keys()))    # 应含 'blocks'
print(list(g2.transformer.keys()))    # 应含 'block_groups'，且 len == 2

# --- 方法 A：同 seed 直接构建，比对键名对齐后的参数值 ---
# 把 g1 的 state dict 转成 g2 的键空间（blocks.0.x → block_groups.0.0.x）
sd2, _ = g2._make_state_dict_compatible(g1.state_dict())
sd2_own = g2.state_dict()
for k in sd2:
    assert torch.equal(sd2[k], sd2_own[k]), k
print("同 seed 下两模型参数逐元素一致")

# --- 方法 B（官方测试的做法）：state dict 互载 + 前向对拍 ---
sd, _ = g2._make_state_dict_compatible(g1.state_dict())
g2.load_state_dict(sd)
input_ids = torch.randint(0, 256, (2, 16))
with torch.no_grad():
    out1 = g1(input_ids)
    out2 = g2(input_ids)
torch.testing.assert_close(out2.logits, out1.logits)
print("logits 完全一致，最大差异:", (out2.logits - out1.logits).abs().max().item())

# --- 非法分组：4 层不能按 3 分组 ---
try:
    OLMo(ModelConfig(d_model=64, n_heads=2, n_layers=4, vocab_size=256,
                     max_sequence_length=32, init_device="cpu", block_group_size=3))
except Exception as e:
    print(type(e).__name__, ":", e)
```

3. **需要观察的现象**：
   - g=1 的模型树里有 `blocks`，g=2 的模型树里有 `block_groups` 且长度为 2（4 层 ÷ 每组 2）；
   - 方法 A 中同 seed 构建的两个模型，经键名重排后每个参数张量逐元素相等——因为 blocks 先建、分组后包（见 4.3.3 ②），分组不消耗随机数；
   - 方法 B 中 `assert_close` 通过，最大差异应为 0.0（eval 模式关闭 dropout，纯确定性计算）；
   - 最后一步抛出 `OLMoConfigurationError: n layers must be divisible by block group size`。
4. **预期结果**：三条结论全部成立。若在你的环境中方法 A 的参数比对出现个别不相等（理论上不应发生），请以方法 B 的 state dict 互载结果为准并记录差异——待本地验证。

#### 4.3.5 小练习与答案

**练习 1**：`n_layers=12`、`block_group_size=5` 会发生什么？

**答案**：`OLMo(config)` 构造瞬间抛 `OLMoConfigurationError("n layers must be divisible by block group size")`，因为 \(12 \bmod 5 = 2 \ne 0\)（[olmo/model.py:1096-1100](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1096-L1100)）。合法取值是 \(\{1,2,3,4,6,12\}\)。

**练习 2**：分组模型 checkpoint 的键 `transformer.block_groups.2.1.ff_proj.weight` 对应平铺模型的哪个键（g=4）？

**答案**：全局层号 \(N = G \cdot g + B = 2 \times 4 + 1 = 9\)，即 `transformer.blocks.9.ff_proj.weight`。这正是 [olmo/model.py:1842-1854](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1842-L1854) 展平逻辑所做的事。

**练习 3**：为什么 `FSDPWrapStrategy.by_block_group` 要求 `block_group_size > 1`？

**答案**：g=1 时"组"退化为单个块，`by_block_group` 与已有的 `by_block` 完全等价，没有存在的意义；字段 docstring 明确写了"This requires `block_group_size` to be bigger than 1"（[olmo/config.py:807-811](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L807-L811)）。

**练习 4**：激活检查点策略 `one_in_two` 下，分组（g=2）与不分组的检查点落点相同吗？

**答案**：相同。`OLMoBlockGroup.forward` 里 `block_idx` 先 `+= self.layer_offset` 还原全局层号再调 `should_checkpoint_block`（[olmo/model.py:1029-1032](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1029-L1032)），`one_in_two` 按全局层号取模（[olmo/model.py:96](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L96)），所以分组与否每层"是否重算"的判定一致。

## 5. 综合实践

**任务：写一个《块形态对比报告》脚本**（示例代码，纯 CPU 可运行），串联本讲三个最小模块：

1. **对比零件表**：用实践 4.2 的方式分别构建 `block_type=sequential` 与 `llama` 的小模型（`d_model=64, n_heads=2, n_layers=4, vocab_size=256`），`print` 各自第 0 个块的模块树，输出一张差异表（`att_proj` vs `q_proj/k_proj/v_proj`；两者共有的部件清单）。
2. **对比计算顺序**：把 sequential 的 `norm_after` 分别设为 `false` 与 `true`，为两种设置各画一张"归一化位置"文字流程图（参照 4.2.2 的伪代码），并回答：OLMo2-1B 官方配置（[configs/official-0425/OLMo2-1B-stage1.yaml:22,29](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L22)）用的是哪种形态、归一化在哪一侧？
3. **验证分组等价**：用实践 4.3 的方法 B（state dict 互载 + `assert_close`）验证同参数下 `block_group_size=1` 与 `=2` 的 logits 完全一致，并故意用 `n_layers=4, block_group_size=3` 触发一次构造报错，把报错信息抄进报告。
4. **（加分项）跑官方测试**：`CUDA_VISIBLE_DEVICES='' pytest -xq tests/model_test.py::test_block_groups`，确认官方断言在你的环境同样通过。

**预期产出**：一份包含模块树输出、差异表、两张流程图、一致性验证日志与报错信息的报告。做完后你应当能不看讲义回答：块的差异有哪几处、分组改变什么与不改变什么。

## 6. 本讲小结

- `OLMoBlock` 用模板方法模式把"造零件"（dropout、act、attn_out、ff_out、可选 QK-norm、rotary、flash 句柄）收在基类，"定工序"留给子类；`OLMoBlock.build` 工厂按 `BlockType`（sequential / llama）分发，是块创建的唯一出口。
- `OLMoSequentialBlock` 用一个融合投影 `att_proj` 按 `fused_dims=(D, n_kv·d_h, n_kv·d_h)` 一次产出 qkv 再切分；`norm_after` 开关让它支持 pre-norm（默认）与 Swin 式 post-norm 两种归一化位置，**OLMo2 官方配置 = sequential + `norm_after: true`**。
- `OLMoLlamaBlock` 换成 `q_proj/k_proj/v_proj` 三个分离投影（维度分支只覆盖普通多头与 MQA），把注意力算子重写为朴素 `matmul + softmax`，恒 pre-norm、不支持文档掩码，fine-grained 检查点只覆盖 FFN 部分。
- `block_group_size` 把相邻 g 个块包进 `OLMoBlockGroup`（继承 `nn.ModuleList`，记录 `layer_offset`）：动机是给 FSDP 提供多块合一的包装单元（`by_block_group` 策略要求 g>1），顺带把主干 Python 循环次数降为 N/g。
- 约束 \(0 < g \le L\) 且 \(L \bmod g = 0\) 在构造最早期校验；分组发生在参数初始化之后，不消耗随机数、不改变计算，KV Cache 与激活检查点策略对分组完全透明（`layers_past` 按组切片、组内还原全局层号）。
- 唯一随之变化的是 state dict 键名，`_make_state_dict_compatible` 自动展平/重排，使不同 g 的 checkpoint 可以互载；官方测试 `test_block_groups` 断言了输出逐元素一致。

## 7. 下一步学习建议

- **下一讲 u3-l6（OLMo.forward 全流程与 KV Cache）**：本讲的"逐块/逐组循环"只是 `forward` 的中段，下一讲从嵌入、attention mask 合并讲到 `ln_f` 与 logits，并把 `layers_past` 切片放进增量解码的完整语境——你在 4.3 看到的 `past_key_values` 会在那里彻底展开。
- **u5-l4（分布式策略）**：`block_group_size` 的 FSDP 动机在那里兑现，阅读 `scripts/train.py` 中 `FSDPWrapStrategy` 到 `auto_wrap_policy` 的映射，理解"组"如何变成一个 FSDP 单元。
- **源码延伸阅读**：`tests/model_test.py` 的 `test_forward`（参数化表 [tests/model_test.py:100-113](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/model_test.py#L100-L113) 目前只对 sequential 做 CPU 参数化）；以及 `hf_olmo/modeling_olmo.py`，看 HF 侧如何用单一形态复刻 OLMo 架构（u7-l3 的伏笔）。
