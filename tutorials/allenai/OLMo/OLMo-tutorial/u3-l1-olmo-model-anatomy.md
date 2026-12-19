# u3-l1 · OLMo 模型总体解剖

> 对应源码版本：HEAD `090253dac6688f2532509daa7aa2eb5fae50e956`。本讲所有永久链接均指向该版本。

## 1. 本讲目标

前两个单元里，我们已经把「配置如何加载、数据如何变成训练批次」走通了。从本讲开始，我们进入模型本体。学完本讲，你应该能够：

1. 说出 `OLMo.transformer` 下每个子模块（`wte` / `emb_drop` / `blocks` / `block_groups` / `ln_f` / `ff_out` / `wpe` / `emb_norm`）的作用，以及哪些是「条件创建」的、条件是什么。
2. 解释 `weight_tying`（输出权重与词嵌入共享）与 `embedding_size` / `vocab_size` 分离这两个设计各自解决什么问题。
3. 从 `ModelConfig` 出发构建一个小模型，**手算**出理论参数量，并用 `OLMo.num_params()` 验证。
4. 参照 `tests/model_test.py` 断言 forward 输出 logits 的形状为 `(batch, seq, vocab)`。

本讲只做「总体解剖」：骨架怎么搭、参数从哪来。归一化、RoPE、注意力、block 内部细节分别在 u3-l2 ～ u3-l5 中展开，forward 的完整走读在 u3-l6。

## 2. 前置知识

本讲默认你已经读过：

- **u1-l4 配置系统**：所有配置类都是 dataclass，充当 schema；`ModelConfig.load(path, key="model")` 可以从 checkpoint 的 `config.yaml` 里单独取回模型配置。
- **u1-l3 tiny 配置**：`configs/tiny/OLMo-20M.yaml` 是官方提供的与大型号完全同构的迷你配置。

此外需要一点 PyTorch 基础概念，不熟悉的读者先看这里的两句话解释：

- **`nn.Embedding(V, D)`**：一张 `V × D` 的查表。输入 token id `i`，输出第 `i` 行的 `D` 维向量。它有 `V × D` 个参数，本质上是个不被训练时稀疏更新的矩阵。
- **`nn.Linear(in, out, bias=True)`**：普通全连接层，参数量 `in × out + out`（带 bias 时）。
- **`nn.ModuleDict` / `nn.ModuleList`**：PyTorch 的「具名子模块容器 / 子模块列表」。子模块里的参数会自动被 `named_parameters()` 收集到。
- **decoder-only 语言模型的直觉**：`token id → 词嵌入 → N 层 transformer block → 最终归一化 → 投影回词表 → logits`。第 t 个位置的 logits 表示「下一个 token 是词表中每个词的未归一化分数」。
- **残差连接（residual connection）**：`x = x + f(x)`，让深层网络梯度通畅。OLMo 的 block 输出投影叫 `ff_out`、`attn_out`，源码里带 `_is_residual` 标记的层就是接在残差分支上的（这个标记在 u5-l2 讲权重衰减分组时还会用到）。

## 3. 本讲源码地图

| 文件 | 角色 | 本讲关注点 |
| --- | --- | --- |
| [olmo/config.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py) | 配置 schema | `ModelConfig` 字段语义、`effective_n_kv_heads` |
| [olmo/model.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py) | 模型实现 | `OLMo.__init__` 骨架组装、`num_params`、forward 里 logits 的生成 |
| [conftest.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/conftest.py) | pytest 夹具 | 测试用小模型的 `ModelConfig` 长什么样 |
| [tests/model_test.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/model_test.py) | 模型测试 | `test_forward` 如何断言 logits 一致性 |
| [configs/tiny/OLMo-20M.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml) | 官方 tiny 配置 | 综合实践的参数量对账对象 |

`olmo/model.py` 是整个仓库最长的文件之一，本讲只读其中四段：文件开头的工具类（`BufferCache` 等）、`OLMoBlock` / `OLMoSequentialBlock` 的构造（只看它创建了哪些带参数的层）、`OLMo.__init__`、`num_params`。

## 4. 核心概念与源码讲解

### 4.1 OLMo 类：从配置到模型骨架

#### 4.1.1 概念说明

`OLMo` 是一个 decoder-only Transformer。它的设计哲学可以概括成一句话：**`ModelConfig` 是图纸，`OLMo.__init__` 是装配流水线**——给一份配置，模型骨架完全由配置决定，没有任何「隐藏的」架构决定。

模型全部的可学习参数都挂在 `self.transformer` 这个 `nn.ModuleDict` 下面，因此打印 `model.transformer` 的键就能知道「这个配置长出了哪些器官」。其中：

- `wte`（word token embedding）：token id → 向量，永远存在。
- `emb_drop`：嵌入层 dropout，永远存在（`p=0` 时 forward 直接原样返回，见 [olmo/model.py:131-136](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L131-L136)，零参数）。
- `blocks` 或 `block_groups`：`n_layers` 个 transformer block，二选一。
- `ln_f`：最终的归一化层，永远存在。
- `wpe`：**条件创建**——只有当位置信息不靠 ALiBi 也不靠 RoPE 时，才需要学习式的绝对位置嵌入。
- `ff_out`：**条件创建**——只有 `weight_tying=False` 时才有独立的输出投影层。
- `emb_norm`：**条件创建**——`embedding_layer_norm=True` 时对嵌入直接做一次归一化。

这种「骨架随配置伸缩」的风格，是 OLMo 能用同一份代码训练 1B/7B/13B 以及做大量消融实验的基础。

#### 4.1.2 核心流程

`OLMo(config)` 的执行顺序：

1. **校验配置**：ALiBi 与 FlashAttention 互斥、ALiBi 与 RoPE 互斥、`embedding_size >= vocab_size`、`block_group_size` 必须整除 `n_layers`。
2. **创建缓存**：`BufferCache`（一个普通 dict）存放注意力偏置、RoPE 的 sin/cos 等常量——刻意不用 `register_buffer`。
3. **组装必备骨架**：`ModuleDict(wte, emb_drop, ln_f)`。
4. **构建 blocks**：`OLMoBlock.build(i, ...)` 循环 `n_layers` 次；`block_group_size > 1` 时再打包成 `block_groups`。
5. **条件添加**：`wpe`（无 alibi 且无 rope）、`ff_out`（无 weight tying）、`emb_norm`（可选嵌入归一化）。
6. **初始化参数**：`init_device != "meta"` 时调用 `reset_parameters()`；meta 设备则跳过（留给 FSDP 包装后再初始化）。
7. **预热缓存**：ALiBi 模型提前把因果偏置和 ALiBi 偏置算好放进缓存。

forward 的骨架（详细走读见 u3-l6）用伪代码表示：

```
x = wte(input_ids)                    # 查表得嵌入
if 不是 alibi 且不是 rope:
    x = x + wpe(pos)                  # 学习式位置嵌入
x = emb_drop(x)
for block in blocks:                  # L 层变换
    x = block(x)
x = ln_f(x)                           # 最终归一化
logits = wte.weight 与 x 的内积        # weight_tying=True
       或 ff_out(x)                   # weight_tying=False
```

#### 4.1.3 源码精读

**① 类定义与校验**。[olmo/model.py:1070-1091](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1070-L1091) 定义了 `OLMo` 类，`__init__` 一开始就做三组校验：ALiBi 与 FlashAttention 互斥、ALiBi 与 RoPE 互斥、`embedding_size` 不得小于 `vocab_size`（且非 128 倍数时打警告）：

```python
if self.config.alibi and self.config.flash_attention:
    raise OLMoConfigurationError("ALiBi is currently not supported with FlashAttention")
if self.config.alibi and self.config.rope:
    raise OLMoConfigurationError("ALiBi and RoPE are mutually exclusive")
if self.config.embedding_size is not None and self.config.embedding_size != self.config.vocab_size:
    if self.config.embedding_size < self.config.vocab_size:
        raise OLMoConfigurationError("embedding size should be at least as big as vocab size")
```

注意：**这些校验发生在 `OLMo.__init__` 里，而不是 `ModelConfig` 里**。`ModelConfig(alibi=True, rope=True)` 本身能构造成功——配置类只是个数据容器（承接 u1-l4 的结论：配置层的校验只管字段名和类型）。随后 [olmo/model.py:1096-1100](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1096-L1100) 校验 `block_group_size` 必须落在 `(0, n_layers]` 且整除 `n_layers`。

**② 必备骨架**。[olmo/model.py:1105-1113](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1105-L1113) 创建三个永远存在的子模块——注意 `wte` 的行数取 `embedding_size or vocab_size`：

```python
self.transformer = nn.ModuleDict(
    dict(
        wte=nn.Embedding(config.embedding_size or config.vocab_size, config.d_model, device=config.init_device),
        emb_drop=Dropout(config.embedding_dropout),
        ln_f=LayerNorm.build(config),
    )
)
```

**③ blocks 与 block_groups**。[olmo/model.py:1115-1123](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1115-L1123) 先用工厂方法 `OLMoBlock.build` 造出 `n_layers` 个 block，然后按 `block_group_size` 决定挂 `blocks` 还是 `block_groups`（打组只是改变模块树的形状，不改变参数量与计算结果，见 u3-l5）：

```python
blocks = [OLMoBlock.build(i, config, self.__cache) for i in range(config.n_layers)]
if self.config.block_group_size > 1:
    block_groups = [OLMoBlockGroup(config, i, blocks[i : i + config.block_group_size]) ...]
    self.transformer.update({"block_groups": nn.ModuleList(block_groups)})
else:
    self.transformer.update({"blocks": nn.ModuleList(blocks)})
```

**④ 三个条件子模块**。[olmo/model.py:1125-1141](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1125-L1141) 依次按条件补齐 `wpe`、`ff_out`、`emb_norm`：

```python
if not (self.config.alibi or self.config.rope):
    self.transformer.update(
        {"wpe": nn.Embedding(config.max_sequence_length, config.d_model, device=config.init_device)}
    )
if not config.weight_tying:
    self.transformer.update({"ff_out": nn.Linear(config.d_model, config.embedding_size or config.vocab_size,
                                                bias=config.include_bias, device=config.init_device)})
if config.embedding_layer_norm:
    self.transformer.update({"emb_norm": LayerNorm.build(config)})
```

三个条件的对照表：

| 子模块 | 创建条件 | 参数量 |
| --- | --- | --- |
| `wpe` | `not (alibi or rope)` | `max_sequence_length × d_model` |
| `ff_out` | `weight_tying == False` | `d_model × embedding_size (+ bias)` |
| `emb_norm` | `embedding_layer_norm == True` | `d_model (+ bias)` |

**⑤ 初始化门与缓存**。[olmo/model.py:1143-1152](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1143-L1152)：`init_device="meta"` 时不做初始化（参数延迟到 FSDP 包装后由 `reset_parameters` 完成，这是 u1-l5 提过的「延迟物化」技巧）；ALiBi 模型在构造期就把两类注意力偏置预热进缓存。

**⑥ BufferCache**：`self.__cache` 的类型是 [olmo/model.py:108-116](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L108-L116) 里的 `BufferCache`——注释写得非常清楚：FSDP 对 buffer 的处理方式「没有被良好定义」，它不去分片 buffer 却会在进程间同步，而缓存里存着 `-inf`（因果掩码），同步时可能因类型转换变出 NaN。所以 OLMo 用普通 dict 存这些常量。RoPE 的 sin/cos 也是这样缓存的，见 [olmo/model.py:270-296](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L270-L296)——这也意味着 `RotaryEmbedding` **没有参数也没有 buffer**，手算参数量时可以完全忽略它。

**⑦ forward 的输入输出契约**。[olmo/model.py:1253-1265](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1253-L1265) 是 forward 的签名（`input_ids` 形状 `(batch_size, seq_len)`），返回值是 [olmo/model.py:980-996](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L980-L996) 定义的 `OLMoOutput` NamedTuple，含三个字段：`logits`、`attn_key_values`（KV Cache，`use_cache=True` 时非空）、`hidden_states`（`output_hidden_states=True` 时非空）。

#### 4.1.4 代码实践

**实践目标**：亲眼看到「配置 → 骨架」的条件创建逻辑，验证 4.1.1 的对照表。

**操作步骤**（示例代码，在仓库根目录保存为任意 `.py` 文件运行即可，只依赖 `pip install -e .` 装好的 olmo 包与 PyTorch，无需数据与 GPU）：

```python
from olmo.config import ModelConfig
from olmo.model import OLMo

base = dict(d_model=64, n_heads=4, n_layers=2, vocab_size=256, embedding_size=256, init_device="cpu")
for extra in [{}, {"rope": True}, {"weight_tying": False}]:
    cfg = ModelConfig(**base, **extra)
    m = OLMo(cfg)
    print(extra or "默认配置", "->", sorted(m.transformer.keys()))
    # rope 的 rotary_emb 挂在每个 block 内部，不在 transformer 顶层
    print("   block 内有 rotary_emb 吗:", hasattr(m.transformer["blocks"][0], "rotary_emb"))
```

**需要观察的现象**：

- 默认配置（`alibi=False, rope=False`）的键里有 `wpe`——学习式位置嵌入被创建；
- `rope=True` 的键里 **没有** `wpe`，但 `block.rotary_emb` 存在；
- `weight_tying=False` 的键里多出 `ff_out`。

**预期结果**（待本地验证）：

```
默认配置 -> ['blocks', 'emb_drop', 'ln_f', 'wpe', 'wte']
   block 内有 rotary_emb 吗: False
{'rope': True} -> ['blocks', 'emb_drop', 'ln_f', 'wte']
   block 内有 rotary_emb 吗: True
{'weight_tying': False} -> ['blocks', 'emb_drop', 'ff_out', 'ln_f', 'wpe', 'wte']
   block 内有 rotary_emb 吗: False
```

#### 4.1.5 小练习与答案

**练习 1**：`rope=True` 时位置信息由谁提供？它贡献多少参数？

答案：由每个 block 内部的 `RotaryEmbedding` 在 q、k 上做旋转提供（创建逻辑见 [olmo/model.py:466-467](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L466-L467)）；它的 sin/cos 存进 `BufferCache`（[olmo/model.py:270-296](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L270-L296)），既不是 parameter 也不是 buffer，**贡献 0 个参数**。

**练习 2**：为什么注意力偏置要放在普通 dict（`BufferCache`）里而不是 `register_buffer`？

答案：见 [olmo/model.py:108-116](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L108-L116) 的注释：FSDP 会跨进程同步 buffer，而缓存中的 `-inf` 在类型转换时可能变 NaN；这些常量每个 rank 自己算一份即可，不需要同步。

**练习 3**：`init_device="meta"` 的模型能直接 `model(input_ids)` 吗？

答案：不能。`meta` 设备上的张量没有实际数据，且构造期跳过了 `reset_parameters()`（[olmo/model.py:1143-1145](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1143-L1145)）。这个模式是给 FSDP 用的：先空壳包装、分片，再初始化真实参数，避免多份完整模型副本挤爆显存。

### 4.2 ModelConfig：模型的图纸

#### 4.2.1 概念说明

`ModelConfig` 是一个 dataclass（继承自 u1-l4 讲过的 `BaseConfig`），大约 40 个字段，每个字段都带 docstring。它的定位：

- **训练侧**：`TrainConfig.model` 字段的类型就是它，`scripts/train.py` 用 `OLMo(cfg.model)` 构建模型。
- **恢复侧**：`OLMo.from_checkpoint` 用 `ModelConfig.load(config_path, key="model")` 从 checkpoint 的 `config.yaml` 里取回它（[olmo/model.py:1749-1751](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1749-L1751)），保证「配置随 checkpoint 走」。
- **测试侧**：[conftest.py:43-54](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/conftest.py#L43-L54) 的 `model_config` 夹具就是一个手写的 `ModelConfig(...)`。

值得注意的是注释里的一句话：「默认值等价于 base GPT2 模型」（[olmo/config.py:240](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L240)）——`d_model=768, n_heads=12, n_layers=12, vocab_size=50257`，也就是说**什么都不配，得到的就是一个 GPT-2 small 骨架**（外加 OLMo 自己的默认激活 SwiGLU 与 `embedding_size=50304`）。

#### 4.2.2 核心流程

读 `ModelConfig` 的方法：把字段按「回答什么问题」分组。

| 问题 | 字段 | 默认值 |
| --- | --- | --- |
| 模型多大？ | `d_model`(242)、`n_layers`(265)、`n_heads`(247)、`n_kv_heads`(252)、`mlp_ratio`(270)、`mlp_hidden_size`(276) | 768 / 12 / 12 / None / 4 / None |
| 序列与词表多大？ | `max_sequence_length`(380)、`vocab_size`(405)、`embedding_size`(410) | 1024 / 50257 / 50304 |
| 用哪种 block？ | `block_type`(286)、`block_group_size`(291)、`activation_type`(281) | sequential / 1 / swiglu |
| 位置信息怎么来？ | `alibi`(298)、`rope`(308)、`rope_theta`(319) | False / False / 10000 |
| 用哪种归一化？ | `layer_norm_type`(360)、`layer_norm_with_affine`(365)、`bias_for_layer_norm`(392)、`embedding_layer_norm`(355)、`attention_layer_norm`(339) | default / True / None / False / False |
| 要 bias / dropout 吗？ | `include_bias`(385)、`attention_dropout`(329)、`residual_dropout`(345)、`embedding_dropout`(350) | True / 0.1 / 0.1 / 0.1 |
| 输出层怎么定义？ | `weight_tying`(418)、`scale_logits`(400) | True / False |
| 参数怎么初始化？ | `init_device`(433)、`init_fn`(438)、`init_std`(443)、`init_cutoff_factor`(449)、`emb_init_std`(467)、`scale_emb_init`(461) | None / normal / 0.02 / None / None / False |
| token 语义是什么？ | `eos_token_id`(423)、`pad_token_id`(428) | 50256 / 50256 |

（括号中的数字是该字段在 `olmo/config.py` 中的起始行号，方便你直接跳转阅读。）

字段的消费方有两类：**骨架构建**（`OLMo.__init__` 直接读）与**forward 行为**（如 `scale_logits`、`clip_qkv`）。还有一类是「派生属性」——不占字段，但由 property 动态计算，最典型的是 `effective_n_kv_heads`。

#### 4.2.3 源码精读

**① 体型与结构字段**。[olmo/config.py:242-296](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L242-L296) 集中了决定参数量的全部字段。几个容易忽略的点：

- `n_kv_heads`：设为 `None`（默认）就是普通多头注意力；设为 1 是 MQA；设为 1 与 `n_heads` 之间是 GQA。`att_proj` 的输出维度直接由它决定（详见 u3-l4）。
- `mlp_hidden_size`：不设时 MLP 中间宽度 = `mlp_ratio × d_model`；`OLMoBlock.__init__` 里也是这么算的（[olmo/model.py:420-422](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L420-L422)）。
- `block_group_size` 的 docstring 明确说它「不影响参数量，只是 FSDP 打包方式」（[olmo/config.py:291-296](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L291-L296)）。

**② 词表与嵌入三件套**。[olmo/config.py:405-431](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L405-L431) 定义了 `vocab_size`、`embedding_size`、`weight_tying`、`eos_token_id`、`pad_token_id`。`eos_token_id` / `pad_token_id` 默认指向 GPT-2 的 eos——这承接 u2-l1 的结论：**EOS/PAD 的语义由 ModelConfig 声明，而不是由词表文件声明**；tiny 配置里则显式写了 `eos_token_id: 0`、`pad_token_id: 1`。

**③ 派生属性 `effective_n_kv_heads`**。[olmo/config.py:477-496](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L477-L496) 是一个 property：`n_kv_heads=None` 时按 `multi_query_attention` 兼容旧配置推断出 1 或 `n_heads`；两者同时设置且矛盾时抛 `OLMoConfigurationError`。OLMo 的 `OLMoBlock` 一律通过它取 KV 头数。

**④ 配置是容器、模型是校验器**。再强调一次对照关系：`ModelConfig` 本身不校验 `alibi`+`rope` 互斥（那是 [olmo/model.py:1077-1081](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1077-L1081) 的事），配置层只校验字段名与类型（u1-l4 的 schema 校验）。所以「配置能加载」≠「模型能构建」。

#### 4.2.4 代码实践

**实践目标**：体会「ModelConfig 只是数据容器，校验在 OLMo.__init__」。

**操作步骤**（示例代码）：

```python
from olmo.config import ModelConfig
from olmo.model import OLMo

base = dict(d_model=64, n_heads=4, n_layers=2, vocab_size=256, embedding_size=256, init_device="cpu")

# 1. 看默认值：什么都不加就是 GPT-2 风格基线
print(ModelConfig().d_model, ModelConfig().n_layers, ModelConfig().vocab_size)

# 2. 非法组合 A：alibi 与 rope 互斥
cfg_bad = ModelConfig(**base, alibi=True, rope=True)
print("配置对象构造成功:", cfg_bad.alibi, cfg_bad.rope)  # 容器不校验
OLMo(cfg_bad)                                          # 这里才抛错

# 3. 非法组合 B：embedding_size 小于 vocab_size
OLMo(ModelConfig(**base, vocab_size=512, embedding_size=256))
```

**需要观察的现象**：第 1 步打印 `768 12 50257`；第 2 步中 `ModelConfig(...)` 正常构造、`OLMo(cfg_bad)` 抛 `OLMoConfigurationError: ALiBi and RoPE are mutually exclusive`；第 3 步抛 `OLMoConfigurationError: embedding size should be at least as big as vocab size`。另外把 `embedding_size` 设为一个非 128 倍数（例如 `vocab_size=200, embedding_size=200`）会看到 `UserWarning: Embedding size is not a multiple of 128!`（[olmo/model.py:1086-1091](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1086-L1091)）。

**预期结果**：三次交互分别演示「GPT-2 基线默认值」「容器不校验、模型校验」「嵌入尺寸约束」。具体报错文本以运行输出为准（待本地验证）。

#### 4.2.5 小练习与答案

**练习 1**：`ModelConfig()` 的默认激活是 SwiGLU 还是 GELU？它对参数量有什么影响？

答案：默认 `activation_type=swiglu`（[olmo/config.py:281-284](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L281-L284)）。SwiGLU 的 `output_multiplier` 是 0.5（[olmo/model.py:365-372](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L365-L372)）：它把 `ff_proj` 的输出对半劈成「值 × 门控」，所以 block 内 `ff_out` 的输入宽度是 `0.5 × mlp_hidden_size`——**SwiGLU 模型的 MLP 输出投影只有 GELU/ReLU 模型的一半宽**。

**练习 2**：`n_kv_heads=None` 且 `multi_query_attention=None` 时 `effective_n_kv_heads` 是多少？

答案：`n_heads`（[olmo/config.py:477-483](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L477-L483)）。

**练习 3**：tiny 配置（`configs/tiny/OLMo-20M.yaml:9-39`）里 `eos_token_id: 0`、`pad_token_id: 1`，而 ModelConfig 默认是 50256。这说明什么？

答案：EOS/PAD 是「配置声明的事实」，不同词表下 id 不同；这与 u2-l1 讲的「pad_token_id 缺省时复用 eos_token_id」共同构成 OLMo 的 token 语义体系。加载任意 checkpoint 时都应以其 `config.yaml` 里的这两个字段为准。

### 4.3 参数量统计与两个关键设计

#### 4.3.1 概念说明

本讲两个最重要的设计决策都直接体现在参数量上：

**设计一：`weight_tying`（权重绑定，默认 True）**。语言模型的输出层是个 `d_model × V` 的投影，而输入词嵌入是 `V × d_model`——两者形状互为转置。GPT-2 以来流行让它们**共享同一份参数**：省下 `V × D` 个参数（对 50k 词表、2048 隐藏维度就是上亿），还常带来小幅质量收益。代价是输出 logits 必须用 `F.linear(x, wte.weight)` 手工算，而不是一个独立的 `nn.Linear`。OLMo 把它做成开关：`weight_tying=False` 时才创建独立的 `ff_out`（tiny 配置就是这么配的）。

**设计二：`embedding_size` 与 `vocab_size` 分离**。GPU 上大规模矩阵乘在维度为 128 的倍数时吞吐明显更高。词表大小 `vocab_size` 是语义事实（50280 就是 50280），但嵌入矩阵的行数可以**填充**到下一个 128 的倍数（50304），多出来的行永远不被任何 token 使用，训练时也几乎不花钱。OLMo 把「语义词表」和「物理嵌入宽度」拆成两个字段，让两者解耦。

#### 4.3.2 核心流程

先把「每个部件有多少参数」写成公式。记：

- \(D\)：`d_model`，\(L\)：`n_layers`，\(H\)：`n_heads`，\(K\)：`effective_n_kv_heads`
- \(h\)：MLP 中间宽度 = `mlp_hidden_size` 或 `mlp_ratio × D`
- \(m\)：激活函数输出倍率（swiglu 为 0.5，gelu/relu 为 1）
- \(V\)：`vocab_size`，\(V_e\)：`embedding_size or vocab_size`，\(T\)：`max_sequence_length`
- \(b_f\)：`include_bias`（0/1），\(b_{ln}\)：LayerNorm 是否带 bias（`bias_for_layer_norm or include_bias`），\(a\)：`layer_norm_with_affine`（0/1）

每个 `OLMoSequentialBlock`（头维度 \(d_h = D/H\)，att_proj 输出 \(D + 2K d_h\)）：

\[ P_{\text{block}} = \underbrace{D(D + 2K d_h) + b_f (D + 2K d_h)}_{att\_proj} + \underbrace{D^2 + b_f D}_{attn\_out} + \underbrace{D h + b_f h}_{ff\_proj} + \underbrace{\lfloor m h \rfloor D + b_f D}_{ff\_out} + \underbrace{2(a D + b_{ln} D)}_{attn\_norm + ff\_norm} \]

整个模型：

\[ P = \underbrace{V_e D}_{wte} + \underbrace{\mathbb{1}_{\neg(alibi \lor rope)}\, T D}_{wpe} + \underbrace{\mathbb{1}_{\neg wt}\, (D V_e + b_f V_e)}_{顶层 ff\_out} + \underbrace{a D + b_{ln} D}_{ln\_f} + L \cdot P_{\text{block}} \]

对照部件到源码：`att_proj` / `ff_proj` / `attn_norm` / `ff_norm` 在 [olmo/model.py:685-705](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L685-L705) 创建，`attn_out` / `ff_out`（block 内）在 [olmo/model.py:452-463](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L452-L463) 创建，归一化层的参数取决于 [olmo/model.py:151-162](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L151-L162)。

#### 4.3.3 源码精读

**① `num_params` 的实现**。[olmo/model.py:1562-1572](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1562-L1572) 遍历 `named_parameters()` 求和；`include_embedding=False` 时**按参数名过滤**掉 `.wte.` 和 `.wpe.`：

```python
def num_params(self, include_embedding: bool = True) -> int:
    params = (np for np in self.named_parameters())
    if not include_embedding:
        params = filter(lambda np: ".wte." not in np[0] and ".wpe." not in np[0], params)
    return sum(p.numel() for _, p in params)
```

注意两个细节：其一，weight_tying=True 时输出投影复用 `wte.weight`，`named_parameters()` 对共享参数只出现一次，所以**不会重复计数**；其二，连 `wpe`（位置嵌入）也被算作「嵌入」排除——排除的不是「词表查找」而是「查表类参数」。

**② 为什么要区分含/不含嵌入**。[olmo/model.py:1574-1590](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1574-L1590) 的 `num_fwd_flops` 给出了答案：估算前向计算量时用「参数量 ≈ 乘加次数 × 2」的近似（每个参数对应一次乘加，每次乘加 2 FLOPs），但**嵌入层只是查表，不对应乘加**，所以 FLOPs 估算必须用 `num_params(include_embedding=False)`：

```python
# embedding table is just a lookup in the forward pass
n_params = self.num_params(include_embedding=False)
params_flops_per_token = 2 * n_params
attn_flops_per_token = self.config.n_layers * 2 * 2 * (self.config.d_model * self.config.max_sequence_length)
```

这也是学术界报参数量时习惯把嵌入参数单列的原因（Chinchilla 的计算量-参数量配比研究就是这么算的）。

**③ weight_tying 在 forward 里的分支**。[olmo/model.py:1441-1459](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1441-L1459) 是 forward 的收尾：`ln_f` 归一化后，按配置决定 logits 怎么来：

```python
x = self.transformer.ln_f(x)
if self.config.weight_tying:
    logits = F.linear(x, self.transformer.wte.weight, None)   # 直接用嵌入矩阵的转置做投影
else:
    logits = self.transformer.ff_out(x)
if self.config.scale_logits:
    logits.mul_(1 / math.sqrt(self.config.d_model))
```

**④ logits 的最后一维到底是多少**。`OLMoOutput` 的 docstring 说 logits 形状是 `(batch_size, seq_len, vocab_size)`（[olmo/model.py:981-985](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L981-L985)），但看代码：`F.linear(x, wte.weight)` 的输出宽度是 `wte` 的行数，`ff_out` 的 `out_features` 也是 `embedding_size or vocab_size`（[olmo/model.py:1129-1139](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1129-L1139)）。所以当 `embedding_size > vocab_size` 时，**logits 的最后一维是 `embedding_size`**，多出来的槽位只是永远不会被选中的「填充列」。这是「读 docstring 不如读代码」的一个真实例子（交叉熵仍正确：标签永远小于 `vocab_size`，落在合法区间内）。

**⑤ `embedding_size` 的校验与告警**。[olmo/model.py:1083-1091](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1083-L1091) 保证 `embedding_size >= vocab_size`，且非 128 倍数时发 `UserWarning` 提示吞吐受损——这正是该字段存在的动机（详见 `ModelConfig.embedding_size` 的 docstring，[olmo/config.py:410-416](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L410-L416)：「如果 vocab_size 不是 128 的倍数，把它填充到下一个 128 倍数可显著提升吞吐」）。

#### 4.3.4 代码实践（本讲主实践）

**实践目标**：构建规格指定的小模型，手算理论参数量，与 `num_params()` 对账；再参照 `tests/model_test.py` 断言 logits 形状。

**操作步骤**（示例代码，保存为 `build_mini_olmo.py`，在仓库根目录运行）：

```python
# 示例代码：与 OLMo-tutorial 配套，不属于 OLMo 仓库
import torch
from olmo.config import ModelConfig
from olmo.model import OLMo

cfg = ModelConfig(
    d_model=64, n_heads=4, n_layers=2,
    vocab_size=256, embedding_size=256,
    init_device="cpu",
)
model = OLMo(cfg).eval()

print("num_params()                          =", model.num_params())
print("num_params(include_embedding=False)   =", model.num_params(include_embedding=False))

# 参照 tests/model_test.py:188-199 的断言思路，检查 logits 形状
input_ids = torch.randint(0, cfg.vocab_size, (2, 8))  # (batch=2, seq=8)
with torch.inference_mode():
    logits = model(input_ids).logits
assert logits.shape == (2, 8, cfg.vocab_size), logits.shape
print("logits shape:", tuple(logits.shape))

# 顺带打印所有参数名和数量，与手算逐项对账
total = 0
for name, p in model.named_parameters():
    print(f"{name:45s} {tuple(p.shape)} = {p.numel():,}")
    total += p.numel()
print("named_parameters 合计 =", total)
```

**手算过程**（按 4.3.2 的公式；该配置的隐含默认值：`max_sequence_length=1024`、`mlp_ratio=4`、swiglu、`include_bias=True`、LayerNorm 带 affine+bias、`n_kv_heads=4`、无 alibi/rope 所以有 wpe、weight_tying=True 所以无顶层 ff_out）：

| 部件 | 公式 | 数值 |
| --- | --- | --- |
| `wte` | 256 × 64 | 16,384 |
| `wpe` | 1024 × 64 | 65,536 |
| `ln_f` | 64 + 64 | 128 |
| `att_proj` × 2 | (64×192 + 192) × 2 | 24,960 |
| `attn_out` × 2 | (64×64 + 64) × 2 | 8,320 |
| `ff_proj` × 2 | (64×256 + 256) × 2 | 33,280 |
| `ff_out`（block 内）× 2 | (128×64 + 64) × 2 | 16,512 |
| `attn_norm` + `ff_norm` × 2 | (64+64) × 2 × 2 | 512 |
| **合计** | | **165,632** |
| **不含嵌入**（去掉 wte、wpe） | | **83,712** |

其中 `att_proj` 输出宽度 192 = \(D + 2Kd_h\) = 64 + 2×4×16；`ff_out` 输入宽度 128 = ⌊0.5 × 256⌋。

**需要观察的现象**：`num_params()` 打印 165,632；`include_embedding=False` 打印 83,712（= 83,584 的 block 参数 + 128 的 ln_f）；`named_parameters` 里 `transformer.wte.weight` 出现一次（无重复），且**没有** `transformer.ff_out.*`（被 weight_tying 省掉了）；logits 断言通过，形状 `(2, 8, 256)`。

**预期结果**：上表即预期输出（按源码公式手算推导；请实际运行确认，待本地验证）。如果两者对不上，逐项比对打印出的参数名清单，找出公式与代码的偏差——这通常意味着你对某个条件创建逻辑的理解有误。

**参照测试**：`tests/model_test.py` 的 `test_forward`（[tests/model_test.py:115-199](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/model_test.py#L115-L199)）用 conftest 的小配置（`d_model=128, n_heads=2, n_layers=3`，[conftest.py:43-54](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/conftest.py#L43-L54)）构建模型后做两组断言：单条输入与批输入的 logits 一致、带 KV Cache 的增量 forward 与完整 forward 的 logits 一致（[tests/model_test.py:188-199](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/model_test.py#L188-L199)）。本实践只取其「形状断言」这一层；KV Cache 的原理留给 u3-l6。

#### 4.3.5 小练习与答案

**练习 1**：给实践配置加上 `weight_tying=False`，参数量会变成多少？

答案：多出顶层 `ff_out` = `d_model × embedding_size + embedding_size` = 64×256 + 256 = **16,448**。总数 165,632 + 16,448 = **182,080**；不含嵌入的口径同样加 16,448，变成 **100,160**。同时 forward 里 logits 改走 `self.transformer.ff_out(x)` 分支。

**练习 2**：把 `max_sequence_length` 从默认 1024 改成 128，参数量减少多少？

答案：`wpe` 从 1024×64 = 65,536 变成 128×64 = 8,192，减少 **57,344**；总数变成 108,288。这个练习说明：**无 RoPE/ALiBi 的模型里，`max_sequence_length` 是一个影响参数量的字段**（而 RoPE/ALiBi 模型的位置信息几乎不占参数）。

**练习 3**：为什么 `num_fwd_flops` 用 `include_embedding=False`，而 `num_bck_flops` 用全量参数（[olmo/model.py:1592-1601](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1592-L1601)）？

答案：前向时嵌入是查表，嵌入矩阵不参与逐 token 的乘加，所以估算前向 FLOPs 时把嵌入参数排除（代码注释：`embedding table is just a lookup in the forward pass`）；反向传播却要为**所有**参数计算梯度（包括嵌入矩阵的梯度更新），所以反向用全量参数乘以约 4 倍系数。两个口径的差异本身就是「嵌入参数很特殊」的证据。

## 5. 综合实践

**任务：给官方 tiny 配置「OLMo-20M」做一次参数量对账。**

这个任务把本讲三个模块串起来：读 `ModelConfig` 字段（4.2）→ 推导骨架与手算公式（4.1、4.3）→ 用 `num_params()` 验证并思考 `weight_tying` / `embedding_size` 两个设计的影响。

**步骤 1：读配置**。打开 [configs/tiny/OLMo-20M.yaml:9-39](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L9-L39) 的 `model` 段，抄下关键数值：`d_model=256, n_heads=8, n_layers=8, mlp_ratio=8`（MLP 宽度 2048）、`weight_tying=false`、`rope=true`（无 wpe）、`include_bias=false`、`bias_for_layer_norm=false`、`layer_norm_type=rms`（带 affine 无 bias）、swiglu、`vocab_size=50280, embedding_size=50304`。

**步骤 2：手算**。按 4.3.2 的公式代入（\(b_f=0\)，无 wpe，顶层有 ff_out）：

| 部件 | 公式 | 数值 |
| --- | --- | --- |
| `wte` | 50304 × 256 | 12,877,824 |
| 顶层 `ff_out` | 256 × 50304 | 12,877,824 |
| `ln_f`（RMS，仅 weight） | 256 | 256 |
| 每 block | 256×768 + 256×256 + 256×2048 + 1024×256 + 2×256 | 1,049,088 |
| 8 个 block | 8 × 1,049,088 | 8,392,704 |
| **合计** | | **34,148,608** |

**步骤 3：脚本验证**（示例代码；注意把 `init_device` 从 YAML 里的 `cuda` 改成 `cpu`。`flash_attention=true` 在没装 flash-attn 包时会安静地回退到 PyTorch SDPA——导入失败被捕获于 [olmo/model.py:471-481](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L471-L481)，`flash_attn_func=None` 时走 [olmo/model.py:569-586](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L569-L586) 的 SDPA 分支）：

```python
import torch
from olmo.config import ActivationType, BlockType, InitFnType, LayerNormType, ModelConfig
from olmo.model import OLMo

cfg = ModelConfig(
    d_model=256, n_heads=8, n_layers=8, mlp_ratio=8,
    weight_tying=False, rope=True, flash_attention=True,
    attention_dropout=0.0, attention_layer_norm=False, include_bias=False,
    block_type=BlockType.sequential, layer_norm_type=LayerNormType.rms,
    layer_norm_with_affine=True, layer_norm_eps=1e-6, bias_for_layer_norm=False,
    activation_type=ActivationType.swiglu,
    max_sequence_length=4096, vocab_size=50280, embedding_size=50304,
    init_device="cpu", init_fn=InitFnType.normal, init_std=0.02, init_cutoff_factor=3,
)
m = OLMo(cfg).eval()
print(f"total = {m.num_params():,}")
print(f"non-embedding = {m.num_params(include_embedding=False):,}")

input_ids = torch.randint(0, cfg.vocab_size, (1, 16))
with torch.inference_mode():
    logits = m(input_ids).logits
print("logits shape:", tuple(logits.shape))
```

**需要观察与思考的三个点**：

1. `num_params()` 是否等于手算的 34,148,608（待本地验证）。
2. **logits 形状是 `(1, 16, 50304)` 而不是 `(1, 16, 50280)`**——这就是 `embedding_size` / `vocab_size` 分离的直接后果：输出维度跟随嵌入矩阵的物理宽度，多出的 24 列是永不使用的填充。
3. 这个模型按公式手算约 **3415 万**参数，与文件名里的「20M」并不一致。文件名只是历史标签，**参数量永远以 `num_params()` 为准**——这正是「动手对账胜过望文生义」。

## 6. 本讲小结

- `OLMo` 的骨架完全由 `ModelConfig` 决定：`wte` / `emb_drop` / `ln_f` 永远存在；`wpe`（无 alibi 且无 rope 时）、`ff_out`（无 weight tying 时）、`emb_norm`（可选）是条件创建的。
- 配置校验分两层：字段名/类型在加载配置时校验（u1-l4），架构互斥约束（alibi×rope、alibi×flash、embedding_size≥vocab_size、block_group_size 整除）在 `OLMo.__init__` 里校验。
- `weight_tying=True`（默认）复用嵌入矩阵做输出投影（`F.linear(x, wte.weight)`），省下 `V×D` 参数；`False` 时才有独立 `ff_out`。
- `embedding_size` 与 `vocab_size` 分离：物理嵌入宽度可填充到 128 的倍数提升吞吐，代价是多出永不使用的填充行，且 logits 最后一维实际是 `embedding_size`。
- 参数量可以完全手算：嵌入层查表不参与乘加，因此 `num_params(include_embedding=False)` 是 FLOPs 估算（`num_fwd_flops`）用的口径。
- RoPE 的 sin/cos、注意力偏置都缓存在普通 dict（`BufferCache`）而非 buffer——避免 FSDP 同步 `-inf` 产生 NaN。

## 7. 下一步学习建议

本讲只看了骨架的「外形」。接下来按依赖顺序逐层拆开：

- **u3-l2 LayerNorm 家族**：本讲把归一化层当成「一个 weight + 一个 bias」的黑盒，下一讲拆开 `LayerNormBase` 的模板方法设计与 RMSNorm 公式。
- **u3-l3 RoPE 与 ALiBi**：本讲只说「rope=true 时没有 wpe」，下一讲看位置信息如何通过 `RotaryEmbedding` 注入 q/k。
- **u3-l4 注意力实现**：本讲的 `att_proj` 输出宽度 \(D + 2Kd_h\) 会在下一讲展开为 GQA 的 kv 头复制与 SDPA/FlashAttention 分支。
- **u3-l5 Block 形态**：本讲只用了 `OLMoSequentialBlock`，下一讲对比 llama 形态与 block group。
- **u3-l6 forward 全流程与 KV Cache**：把本讲的 forward 骨架逐步展开，覆盖 attention mask 合并、激活检查点与 `use_cache`。

如果你想在读下一讲之前热手，推荐先跑一遍 `tests/model_test.py:476-503` 的 `test_block_groups`（[链接](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/model_test.py#L476-L503)）：它展示了「block_group_size 只改模块树形状、不改输出」的断言方式，与本讲的 `test_forward` 断言风格一致。
