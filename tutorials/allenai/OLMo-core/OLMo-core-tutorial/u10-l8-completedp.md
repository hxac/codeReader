# CompletedP 参数化：跨模块、宽度、深度、批量与时长的超参迁移

## 1. 本讲目标

学完本讲，你应该能够：

1. 说出 CompletedP 相对 muP 多覆盖了哪几个迁移维度（深度、批量、训练时长），以及每个维度通过什么记号（\( m_N \)、\( m_L \)、\( r \)、\( s \)、\( \alpha \)）进入公式。
2. 掌握 `CompletedPConfig` 的字段（`base_width`、`base_depth`、`alpha`、`base_block_fan_ins`、`fixed_kv_width`），会用 `CompletedPConfig.from_base_model()` 记录基准模型的逐矩阵 fan-in。
3. 解释深度缩放如何落在残差分支上：dense 路径经 `ResidualStream` 的 `torch.add(..., alpha=...)`，OLMoDDP 融合路径经 `LayerNorm.output_scale` 折进归一化增益。
4. 说明初始化的宽度缩放：隐藏矩阵按 \( \sqrt{1/r} \)、LM head 与固定输出宽度的 readout 矩阵按 \( 1/r \) 缩放 `InitMethod.normal` 的结果。
5. 会用 `CompletedPOptimConfig` 让 AdamW 按参数角色/宽度/深度/批量/时长为每个参数组设置 `lr`、`eps`、`weight_decay` 和 `betas`，并能动手验证 base 模型恰好拿到未缩放的超参。

## 2. 前置知识

### 2.1 从 muP 到 CompletedP：问题是什么

在 u10-l7 我们讲过 muP 的核心主张：**标准参数化（SP）下，最优学习率随模型宽度漂移**，所以小模型上调好的超参不能直接搬到大模型。muP 的解法是按参数在宽度增长时的角色（matrix / embedding / vector）缩放学习率。

但 muP 只迁移**宽度**。实践中从 base 模型放大到大模型时往往同时改变三件事：

- **宽度**：\( d_{model} \) 变大（每个权重矩阵的 fan-in 变大）；
- **深度**：块数 \( n_{layers} \) 变多（残差流要经过更多次「加分支」）；
- **批量与训练时长**：大模型通常用更大 batch、训更多 token。

CompletedP（源自 `Mlodozeniec et al., 2025`，扩展自 CompleteP `Dey et al., 2025`，见 [completedp.py:L39-L41](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/completedp.py#L39-L41) 的论文引用）把后三者也纳入同一套缩放规则。

### 2.2 本讲的五个记号

| 记号 | 含义 | 来源 |
| --- | --- | --- |
| \( m_N = d_{model} / base\_width \) | 残差流的宽度比 | 模型侧 `width_ratio` |
| \( m_L = n_{layers} / base\_depth \) | 深度比 | 模型侧 `depth_ratio` |
| \( r = fan\_in / base\_fan\_in \) | **某个矩阵自己的**宽度比（它自己的 fan-in ÷ 基准模型中同一个矩阵的 fan-in） | 每个矩阵一对 |
| \( \alpha \in [0.5, 1] \) | 深度指数，1.0 即 CompleteP | 模型侧 `alpha` |
| \( s = \sqrt{m_B / m_D} \) | 批量比 \( m_B \) 与训练 token 比 \( m_D \) 之比的平方根 | 优化器侧 |

关键直觉：**\( m_N \) 是「残差流」的宽度比，\( r \) 是「每个矩阵」的宽度比**。二者不同，因为有些矩阵的 fan-in 不等于 \( d_{model} \)（例如 MLP 的降维投影 `w2` 读的是 4 倍宽的隐藏层，MoE 路由器读的是 \( d_{model} \) 但输出固定个专家）。CompletedP 允许不同维度以不同速率增长：增长慢（或不增长，如固定低秩瓶颈）的维度自动得到自己的 \( r \)，而基准模型中每个矩阵都有 \( r = 1 \)（[completedp.py:L54-L57](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/completedp.py#L54-L57)）。

### 2.3 需要回忆的前置组件

- **残差流与 block**（u3-l1）：每个 block 计算 \( x \leftarrow x + \text{branch}(x) \)，分支分别是注意力子层和前馈子层；`ResidualStream` 是无参数模块，把残差相加独立出来。
- **RMSNorm / LayerNorm**（u3-l4）：归一化后乘一个逐通道增益（`weight`）。
- **muP 的引擎**（u10-l7）：`named_param_shapes` 从模块属性读「逻辑 fan-in」，`split_groups_by_multipliers` 按乘数切参数组——本讲的优化器侧直接复用这台引擎（[mup.py:L161](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/mup.py#L161)）。
- **参数组与 `OptimGroupOverride`**（u5-l1）：优化器把参数切成多个 `param_groups`，每组可有自己的超参。

## 3. 本讲源码地图

| 文件 | 角色 |
| --- | --- |
| [src/olmo_core/nn/transformer/completedp.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/completedp.py) | **模型侧**：`CompletedPConfig`、七种参数角色、逐参数分类 `named_completedp_params`、初始化缩放 `apply_completedp_init_` |
| [src/olmo_core/optim/completedp.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/completedp.py) | **优化器侧**：`CompletedPOptimConfig`、逐参数乘数 `completedp_multipliers`、betas 缩放 `completedp_betas`、接线 `apply_completedp` |
| [src/olmo_core/nn/transformer/config.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/config.py) | `TransformerConfig.completedp` 字段（L372）与 `build()` 的类型检查（L419-L425） |
| [src/olmo_core/nn/transformer/model.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/model.py) | 构造期调用 `completedp_block_configs` 并校验（L161-L196），`init_weights()` 末尾应用初始化缩放（L480-L481） |
| [src/olmo_core/nn/transformer/block.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/block.py) / [src/olmo_core/nn/residual_stream.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/residual_stream.py) | dense 路径：残差乘子经 `ResidualStream` 的 `torch.add(..., alpha=...)` |
| [src/olmo_core/nn/layer_norm.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/layer_norm.py) | `output_scale`：折进归一化增益的常数乘子（L220-L247） |
| [src/olmo_core/nn/ddp/block.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/ddp/block.py) | OLMoDDP 融合路径：非 pre-norm 时把乘子折进 norm 的 `output_scale`（L1519-L1529） |
| [src/olmo_core/optim/config.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/config.py) / [src/olmo_core/optim/mup.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/mup.py) / [src/olmo_core/optim/adamw.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/adamw.py) | `OptimConfig.completedp` 公共字段、`build_groups` 接线、按乘数切组的共享引擎、哪些优化器声明支持 |
| [src/examples/completedp/coord_check.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/examples/completedp/coord_check.py) | 坐标检查示例：宽度/深度扫描验证激活变化不随尺寸漂移 |
| [src/test/nn/transformer/completedp_test.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/transformer/completedp_test.py) | 模型侧回归测试，本讲多处实践的依据 |

## 4. 核心概念与源码讲解

本讲拆成 4 个最小模块：①模型侧配置与角色分类，②深度缩放的落点（残差乘子与 `output_scale`），③宽度缩放的初始化，④优化器侧的逐组超参缩放。

---

### 4.1 CompletedPConfig 与参数角色分类：模型侧的地基

#### 4.1.1 概念说明

`CompletedPConfig` 是挂在 `TransformerConfig.completedp` 上的模型侧配置。它回答三个问题：

1. **基准是什么**：`base_width` / `base_depth`（以及可选的 `base_block_fan_ins`）记录「超参是在哪个模型上调出来的」。
2. **深度怎么缩**：`alpha` 是深度指数，取值 \( [0.5, 1] \)，1.0 即 CompleteP 原版。
3. **每个参数扮演什么角色**：优化器侧要按角色套不同公式，所以模型侧需要先把每个参数分类成七种 `CompletedPRole` 之一，并给每个矩阵标注它自己的 \( fan\_in \) 与 \( base\_fan\_in \)。

注意一个容易混淆的点：`CompletedPConfig` 本身**不算**任何乘数，它只是「基准的记录 + 角色分类的入口」。真正的缩放分三处发生——残差乘子写进 block 配置（4.2）、初始化在 `init_weights()` 末尾缩放（4.3）、优化器超参在 `build_groups()` 里缩放（4.4）。

#### 4.1.2 核心流程

```text
CompletedPConfig(base_width, base_depth, alpha)     # 手写基准
或 CompletedPConfig.from_base_model(base_cfg)        # 推荐：自动记录逐矩阵 base fan-in
        │
        ├─ 挂到 TransformerConfig.completedp
        │       │
        │       └─ build() 时:
        │           1. completedp_block_configs() 给每个 block 写入残差乘子 (→4.2)
        │           2. validate_completedp_model() 校验组件兼容性
        │           3. init_weights() 末尾 apply_completedp_init_() (→4.3)
        │
        └─ named_completedp_params(model)            # 每个参数 → (role, fan_in, base_fan_in)
                │
                └─ 优化器侧 completedp_multipliers() 消费 (→4.4)
```

`from_base_model` 的工作方式（[completedp.py:L125-L161](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/completedp.py#L125-L161)）：把基准配置的 `completedp` 置 None、在 meta 设备上构建一次模型，然后按「块内矩阵名集合 → fan-in 映射」逐块记录。若基准模型里两个块拥有**完全相同的矩阵名集合**但 fan-in 不同，就无法判断另一个模型的块该对标哪个，直接报错（L149-L154）。

#### 4.1.3 源码精读

**字段与校验。** `CompletedPConfig` 是普通 `Config` dataclass，五个字段全带完整 docstring（[completedp.py:L36-L98](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/completedp.py#L36-L98)）：

- `base_width`：基准模型的 `d_model`，超参在它上面调好；
- `base_depth`：基准模型的块数；
- `alpha`：深度指数，\( \in [0.5, 1] \)；
- `base_block_fan_ins`：基准模型每个「块结构」的矩阵名→fan-in 映射列表。**不设的话**所有矩阵用 `base_width` 当基准 fan-in，于是 fan-in 不等于 \( d_{model} \) 的矩阵（如 MLP 降维投影）即使在基准模型里也会被错误缩放——此模式只为兼容旧 run 保留（L86-L89）；
- `fixed_kv_width`：声明 softmax 注意力的 KV 宽度（`n_kv_heads * head_dim`）在所有被比较模型中固定。此时 `w_k`/`w_v` 是固定输出尺寸的 readout 矩阵而非隐藏矩阵。仅当 KV 宽度真的固定才可开启，且不支持融合 QKV 投影（L91-L98）。

[completedp.py:L100-L122](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/completedp.py#L100-L122) 的 `__post_init__` 校验：宽度深度必须为正、\( \alpha \) 必须落在 \( [0.5, 1] \)、`base_block_fan_ins` 不允许空映射 / 同名映射重复 / 非正 fan-in。

**三个比率方法**（[completedp.py:L163-L179](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/completedp.py#L163-L179)）：

```python
def width_ratio(self, d_model):    return d_model / self.base_width          # m_N
def depth_ratio(self, n_layers):  return n_layers / self.base_depth         # m_L
def residual_multiplier(self, n_layers):                                   # m_L ** -alpha
    return self.depth_ratio(n_layers) ** -self.alpha
```

**七种角色**（[completedp.py:L182-L234](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/completedp.py#L182-L234)）。角色决定初始化与优化器公式，是整篇参数化的「名词表」：

| 角色 | 含义 | 例子 |
| --- | --- | --- |
| `input_embedding` | 输入 embedding 表 | `embeddings.weight` |
| `input_vector` | 输入层的逐元素参数 | embedding norm 的增益 |
| `hidden_matrix` | 块内普通权重矩阵 | 注意力/FFN 投影、MoE 专家 |
| `hidden_readout_matrix` | 输出尺寸不随宽度增长的块内矩阵 | MoE 路由器（每专家一输出）、KDA 固定宽度门瓶颈的 `f_proj_1`/`g_proj_1`、开启 `fixed_kv_width` 时的 `w_k`/`w_v` |
| `hidden_vector` | 块内逐元素参数 | norm 增益、bias、逐头标量 |
| `hidden_head_shared_vector` | 跨注意力头共享的逐元素参数 | head-wise QK-norm 增益（无逐头增益时）、线性注意力的输出 norm 增益——它的梯度跨头求和，所以 eps 不随宽度缩放 |
| `output_matrix` / `output_vector` | LM head 的权重 / 逐元素参数 | `lm_head.w_out.weight` |

**逐参数分类的入口 `named_completedp_params`**（[completedp.py:L448-L494](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/completedp.py#L448-L494)）：先按「矩阵名集合」把模型的每个块匹配到基准块模板，查不到就报错（L475-L481）；然后给每个矩阵填上 `base_fan_in`——LM head 特殊处理，直接以 `base_width` 为基准 fan-in，因为它读的就是残差流（L487-L489）。

底层分类在 `_classify_params`（[completedp.py:L524-L577](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/completedp.py#L524-L577)）：按参数名第一段定位到 `embeddings` / `embedding_norm` / `blocks` / `lm_head` 四个区域，`kind` 来自 muP 的 `ParamKind`（[mup.py:L29](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/mup.py#L29)），fan-in 经 `named_param_shapes`（[mup.py:L123](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/mup.py#L123)）读取；不属于任何区域的参数直接报错「CompletedP has no rule for parameter」——也就是说**接入新组件时必须给它一个角色**。

head-shared 与 readout 的识别靠两个名字收集器：`_head_shared_param_names`（[completedp.py:L388-L414](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/completedp.py#L388-L414)）找 1 维的 head-wise QK-norm 增益和线性注意力的 `o_norm` 参数；`_readout_param_names`（[completedp.py:L417-L445](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/completedp.py#L417-L445)）找 MoE 路由器、KDA 门瓶颈投影，以及 `fixed_kv_width` 下的 `w_k`/`w_v`（遇到融合 QKV 直接报错，L438-L442）。二者都用 `_strip_wrappers` 剥掉激活检查点 / `torch.compile` 包装段，保证包装过的模型仍能对上未包装的基准（[mup.py:L171](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/mup.py#L171)）。

**兼容性围栏 `validate_completedp_model`**（[completedp.py:L306-L369](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/completedp.py#L306-L369)）：只允许 `InitMethod.normal` 初始化（L325-L329，因为缩放作用于已完成的标准初始化之上）、不允许 tied embeddings（L330-L331）、LM head 只能是 `LMHead`（L332-L335）、块只能是 dense/reordered/peri/OLMoDDP 四种且序列混合器只能是注意力族（Attention/FusedAttentionV2/KDA/GatedDeltaNet，L337-L354）。`embed_scale` 不配 embedding norm 会破坏输入 embedding 的宽度迁移，记 warning（L356-L360）；`base_block_fan_ins` 缺失也记 warning（L362-L367）。最后调用一次 `named_completedp_params` 提前暴露「块对不上基准」的错误（L368-L369）。

#### 4.1.4 代码实践：验证 `from_base_model` 记录了什么

**实践目标**：亲眼看到 `from_base_model` 为一个 dense 基准模型记录的逐矩阵 fan-in，并确认配置可序列化往返。

**操作步骤**（示例代码，CPU 即可）：

```python
"""观察 from_base_model 记录的 base_block_fan_ins（示例代码）。"""
from olmo_core.nn.attention import AttentionBackendName
from olmo_core.nn.feed_forward import FeedForwardConfig
from olmo_core.nn.transformer import CompletedPConfig, TransformerConfig

base = TransformerConfig.llama_like(
    d_model=128,          # BASE_WIDTH
    vocab_size=512,
    n_layers=2,           # BASE_DEPTH
    n_heads=128 // 64,
    feed_forward=FeedForwardConfig(hidden_size=4 * 128, bias=False),
    attn_backend=AttentionBackendName.torch,
)
config = CompletedPConfig.from_base_model(base)   # alpha 默认 1.0
print(config.base_width, config.base_depth, config.alpha)
for fan_ins in config.base_block_fan_ins:
    for name, fan_in in sorted(fan_ins.items()):
        print(f"{name:32s} fan_in={fan_in}")
print(CompletedPConfig.from_dict(config.as_config_dict()) == config)  # 往返等价
```

**需要观察的现象**：打印出 7 个矩阵名及其 fan-in；`from_dict` 往返为 `True`。

**预期结果**：与回归测试 [completedp_test.py:L172-L187](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/transformer/completedp_test.py#L172-L187) 的断言一致——`base_block_fan_ins` 恰好是：

```text
attention.w_q.weight   fan_in=128      attention.w_v.weight  fan_in=128
attention.w_k.weight   fan_in=128      attention.w_out.weight fan_in=128
feed_forward.w1.weight fan_in=128      feed_forward.w3.weight fan_in=128
feed_forward.w2.weight fan_in=512      # 降维投影读 4 倍宽的隐藏层 → fan_in = 4 * base_width
```

注意 `w2` 的 fan-in 是 512 而不是 128——这就是「每个矩阵用自己的 \( r \)」的意义：若模型加宽到 512，`w2` 的 fan-in 变 2048，\( r \) 仍是 4，与其他矩阵同步；而如果把 `base_width` 一刀切当所有矩阵的基准（不设 `base_block_fan_ins`），`w2` 会被错算成 \( r = 16 \)。也可直接跑该测试验证：

```bash
pytest -v src/test/nn/transformer/completedp_test.py -k test_from_base_model_records_base_shapes
```

（模型在 CPU / meta 上构建，无 GPU 应当也能运行；具体运行结果待本地验证。）

#### 4.1.5 小练习与答案

**练习 1**：为什么不直接用 `CompletedPConfig(base_width=128, base_depth=2)`，而推荐 `from_base_model`？
**答案**：手写构造时 `base_block_fan_ins=None`，所有矩阵的基准 fan-in 都取 `base_width`，于是 fan-in 不等于 \( d_{model} \) 的矩阵（如 MLP 的 `w2`）即使在基准模型里也会得到 \( r \ne 1 \) 的缩放——基准模型拿不到「未缩放」的超参与初始化，破坏「基准模型恰好得到基准超参」这一不变式（[completedp_test.py:L577-L588](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/transformer/completedp_test.py#L577-L588) 正是锁定这一点）。`from_base_model` 逐矩阵记录基准 fan-in，使每个矩阵在基准模型里 \( r = 1 \)。

**练习 2**：`from_base_model` 在什么情况下会拒绝一个基准模型？
**答案**：当基准模型中两个块拥有**相同的权重矩阵名集合**但 fan-in 不同时（例如用 `block_mods` 把某一层的 FFN 改窄），无法判断其他模型的块该对标哪一个，抛 `OLMoConfigurationError`（[completedp.py:L149-L154](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/completedp.py#L149-L154)），对应测试 [completedp_test.py:L190-L199](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/transformer/completedp_test.py#L190-L199)。

---

### 4.2 深度缩放的落点：残差乘子与 LayerNorm.output_scale

#### 4.2.1 概念说明

深度为什么需要单独处理？残差流每过一个块就加一次分支输出，\( L \) 层模型的残差流方差大致随层数线性累积。CompletedP 的做法是**把每个残差分支整体乘上**

\[
c = m_L^{-\alpha} = \left( \frac{n_{layers}}{base\_depth} \right)^{-\alpha}
\]

即每层计算 \( x \leftarrow x + c \cdot \text{branch}(x) \)。层数翻 4 倍（\( \alpha=1 \)）时每个分支乘 \( 1/4 \)，使分支贡献的总量级不随深度爆炸。\( \alpha \) 允许在 \( [0.5, 1] \) 内调节理论假设与经验效果。

这个乘子在代码里有**两个等价的落点**：

1. **dense 路径**：乘子作为 `ResidualStream` 的 `alpha`，在残差相加时用 `torch.add(residual, branch, alpha=c)` 一步完成。
2. **OLMoDDP 融合路径**：当分支以一个归一化收尾（非 pre-norm 布局）时，把 \( c \) 折进那个 norm 的 `output_scale`——归一化的逐通道增益本来就乘在输出上，再多乘一个常数**不增加任何算子**，就省掉了对分支输出单独做一次逐元素乘法。折不进去（pre-norm 布局，分支输出不经 norm）时才退回方案 1。

注意 `output_scale` 是运行时属性、不进 `state_dict`：参数张量本身不变，前向时 `_affine` 把它乘上去（[layer_norm.py:L242-L247](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/layer_norm.py#L242-L247)）。

#### 4.2.2 核心流程

```text
TransformerConfig.completedp 设置
    │
    ├─ build() → completedp_block_configs()        模型侧，见 4.1.2
    │      把每个 block 配置的 attention_residual_alpha / feed_forward_residual_alpha
    │      都设为 residual_multiplier(n_layers) = m_L ** -alpha
    │      （若配置已预设残差乘子 → 直接报错，二者互斥）
    │
    ├─ dense 块: TransformerBlock.__init__
    │      └─ ResidualStream(alpha=c)；forward: torch.add(x, branch, alpha=c)
    │
    └─ OLMoDDPTransformerBlock.__init__
           └─ 若非 pre-norm: c → norm.output_scale, 相加乘子归 1
              若 pre-norm :  c 留给 _add_residual
```

#### 4.2.3 源码精读

**把乘子写进 block 配置。** [completedp.py:L260-L303](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/completedp.py#L260-L303) 的 `completedp_block_configs` 是模型构造期唯一改写 block 配置的地方：先算 `multiplier = config.residual_multiplier(n_layers)`，再逐块检查类型在 `_SUPPORTED_BLOCK_NAMES = ("default", "reordered_norm", "peri_norm", "moe_fused_v2")` 内（[completedp.py:L257](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/completedp.py#L257)，Nemotron 块显式拒绝，L280-L287）、配置没有预设过残差乘子（L288-L295），最后用 `dataclasses.replace` 复制出带乘子的新配置（L296-L302）。

**调用点在模型构造函数里**：[model.py:L161-L168](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/model.py#L161-L168) 把 `resolve_block_configs` 的结果传给 `completedp_block_configs`，随后照常逐块 `build`。

**dense 路径。** [block.py:L120-L143](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/block.py#L120-L143)：块配置的 `attention_residual_alpha` / `feed_forward_residual_alpha` 作为构造参数传给两个 `ResidualStream(alpha=...)`。[residual_stream.py:L49-L65](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/residual_stream.py#L49-L65) 的 forward 最终落到：

```python
return torch.add(residual, self.dropout(x), alpha=self.alpha)
```

即数学上的 \( x + c \cdot \text{branch}(x) \)，且没有引入任何新参数。

**`output_scale` 的实现。** [layer_norm.py:L220-L224](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/layer_norm.py#L220-L224) 定义 `self.output_scale = 1.0`；[layer_norm.py:L233-L240](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/layer_norm.py#L233-L240) 的 `supports_output_scale()` 只有在「有仿射参数且 forward 就是 `LayerNorm.forward` 或 `RMSNorm.forward` 本身」时才返回 `True`——子类改写过 forward 就不能折，避免破坏语义。[layer_norm.py:L242-L247](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/layer_norm.py#L242-L247) 的 `_affine` 在 `output_scale != 1` 时把增益和 bias 都乘上它：

```python
if self.output_scale == 1.0:
    return param.type_as(x)
return param.type_as(x) * self.output_scale
```

**OLMoDDP 融合路径。** [ddp/block.py:L1519-L1529](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/ddp/block.py#L1519-L1529) 是折叠决策本身：

```python
@staticmethod
def _fold_into_norm(norm: LayerNorm, alpha: float) -> float:
    if alpha == 1.0 or not norm.supports_output_scale():
        return alpha
    norm.output_scale = alpha
    return 1.0
```

调用发生在块构造期 [ddp/block.py:L597-L607](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/ddp/block.py#L597-L607)：注释点明前提「除非是 pre-norm，每个分支都以 norm 收尾，所以残差乘子可以折进那个 norm 的增益，而不是缩放分支输出」；折完后 `_attention_add_alpha` / `_feed_forward_add_alpha` 归 1，[ddp/block.py:L1531-L1540](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/ddp/block.py#L1531-L1540) 的 `_add_residual` / `_res_norm_mlp` 在 \( \alpha=1 \) 时走普通 `+`，完全无额外开销。

两条路径在数学上完全一致——回归测试各锁一边：dense 路径由 [completedp_test.py:L244-L257](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/transformer/completedp_test.py#L244-L257) 验证「乘子为 \( c \) 时每个块计算 \( x + c \cdot \text{branch}(x) \)」；融合路径由 [completedp_test.py:L269-L294](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/transformer/completedp_test.py#L269-L294) 验证：peri-norm（非 pre-norm）时 `attention_norm.output_scale == 0.25`、`_attention_add_alpha == 1.0`；pre-norm 时 `output_scale == 1.0`、`_add_alpha == 0.25`，且两种布局的分支增量都是普通块的 0.25 倍。

#### 4.2.4 代码实践：验证「每个分支被乘了 \( c \)」

**实践目标**：用同权重、不同深度的两个模型，确认 CompletedP 只通过残差乘子改变前向行为。

**操作步骤**（示例代码，CPU 即可，仿照 [completedp_test.py:L244-L257](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/transformer/completedp_test.py#L244-L257)）：

```python
"""验证残差乘子：加深模型的块 = x + c * branch(x)（示例代码）。"""
import torch
from olmo_core.nn.attention import AttentionBackendName
from olmo_core.nn.feed_forward import FeedForwardConfig
from olmo_core.nn.transformer import CompletedPConfig, TransformerConfig

def make(depth, completedp=None):
    return TransformerConfig.llama_like(
        d_model=128, vocab_size=512, n_layers=depth, n_heads=2,
        feed_forward=FeedForwardConfig(hidden_size=512, bias=False),
        attn_backend=AttentionBackendName.torch,
        completedp=completedp,
    )

torch.manual_seed(0)
plain = make(2).build(init_device="cpu")
plain.init_weights(device=torch.device("cpu"))
scaled = make(8, CompletedPConfig(base_width=128, base_depth=2)).build(init_device="cpu")
scaled.blocks["0"].load_state_dict(plain.blocks["0"].state_dict())

c = (8 / 2) ** -1.0                                    # 0.25
x = torch.randn(2, 8, 128)
pb = plain.blocks["0"]
attn = pb.attention(pb.attention_norm(x))
h = x + c * attn
expected = h + c * pb.feed_forward(pb.feed_forward_norm(h))
torch.testing.assert_close(scaled.blocks["0"](x), expected)
print("residual alpha =", scaled.blocks["0"].attention_residual_stream.alpha)  # 0.25
```

**需要观察的现象**：`assert_close` 通过；打印的残差乘子为 0.25。

**预期结果**：加深模型（8 层，基准 2 层，\( \alpha=1 \)）的每个块等价于 \( x + 0.25 \cdot \text{branch}(x) \)。若把 `make(8, ...)` 的 `completedp` 去掉（或换成手设过 `attention_residual_alpha` 的块配置），前者会失去缩放、后者会在 build 时被 [completedp.py:L288-L295](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/completedp.py#L288-L295) 拒绝（预设乘子与 CompletedP 互斥）。运行结果待本地验证。

**延伸阅读**：跑 `pytest -v src/test/nn/transformer/completedp_test.py -k residual_multiplier` 可同时覆盖纯函数 `residual_multiplier`（[completedp_test.py:L213-L215](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/transformer/completedp_test.py#L213-L215)）、dense 块与 OLMoDDP 块三条路径（部分用例依赖 OLMoDDP 模型构建，若环境不满足会失败/跳过，具体待本地验证）。

#### 4.2.5 小练习与答案

**练习 1**：为什么 OLMoDDP 块只在非 pre-norm 布局下折叠 `output_scale`？
**答案**：折叠的前提是「分支输出在相加前必经一个归一化」，这样常数 \( c \) 可以并进该 norm 的逐通道增益 \( (x_{norm} \cdot w) \cdot c = x_{norm} \cdot (w c) \)，省一次显存带宽开销。pre-norm 布局里分支输出（注意力/FFN 的直接输出）不再经过任何 norm，没有可乘的地方，只能保留在 `torch.add(..., alpha=c)` 上（[ddp/block.py:L601-L607](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/ddp/block.py#L601-L607)）。

**练习 2**：`output_scale` 折叠会不会改变 checkpoint 内容或数值语义？
**答案**：不会。`output_scale` 是模块的普通 Python 属性而非参数/缓冲区，不进 `state_dict`；数学上 \( c \cdot (x_{norm} w) = x_{norm} (c w) \)，等价于在加法处乘 \( c \)，只是把逐元素乘法合并进了本来就要做的逐元素仿射乘法（[layer_norm.py:L242-L247](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/layer_norm.py#L242-L247)）。

**练习 3**：把 \( \alpha \) 从 1.0 改成 0.5，8 层模型的残差乘子变成多少？
**答案**：\( c = m_L^{-\alpha} = 4^{-0.5} = 0.5 \)。深度方向更温和（对应 [completedp_test.py:L260-L266](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/transformer/completedp_test.py#L260-L266) 对 OLMoDDP 块的断言），同时优化器侧隐藏参数的 lr 会多出一个 \( m_L^{\alpha-1} = 4^{-0.5} \) 因子（见 4.4）。

---

### 4.3 宽度缩放的初始化：apply_completedp_init_

#### 4.3.1 概念说明

初始化侧的宽度规则（在标准 `InitMethod.normal` 初始化完成后**原地二次缩放**）：

- **隐藏矩阵**（`hidden_matrix`）：乘 \( \sqrt{1/r} \) → 方差按 \( 1/\text{宽度} \) 缩放；
- **LM head 与固定输出尺寸的 readout 矩阵**（`output_matrix` / `hidden_readout_matrix`）：乘 \( 1/r \) → 方差按 \( 1/\text{宽度}^2 \) 缩放；
- 其余参数（embedding、各类 vector）不动。

直觉：读出型矩阵（把残差流「读出」到固定尺寸的输出）承担双重宽度责任——它的每个输出行要汇总更宽的输入，所以标准差要按 \( 1/r \)（而非 \( 1/\sqrt r \)）压低；这正是 [completedp.py:L48-L52](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/completedp.py#L48-L52) docstring 写的「init variance scales as \( 1/\text{width} \) and \( 1/\text{width}^2 \)」。

与 u10-l7 对照：muP 的 `nanochat` 是**绝对**谱条件公式 \( std = \frac{1}{\sqrt{fan_{in}}} \min(1, \sqrt{fan_{out}/fan_{in}}) \)；CompletedP 是**相对基准**的乘法 \( std = init\_std \times factor(r) \)，且只支持 `normal` 初始化（两者互斥的另一个原因：`validate_completedp_model` 直接拒绝非 normal 的 init method）。

#### 4.3.2 核心流程

```text
model.init_weights()                 # 标准 normal 初始化（std = init_std）
    │  … embedding → 每个 block → lm_head 逐组件初始化 …
    └─ if model.completedp is not None:
           apply_completedp_init_(model)      # 最后一步原地缩放
                │
                ├─ named_completedp_params(model)   # 复用 4.1 的分类
                └─ 对每个矩阵参数 param.mul_(factor)
```

两条模型路径都遵守同一流程：dense `Transformer` 在 [model.py:L480-L481](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/model.py#L480-L481)，`OLMoDDPModel` 在 [ddp/model.py:L1001-L1002](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/ddp/model.py#L1001-L1002)。

#### 4.3.3 源码精读

[completedp.py:L580-L602](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/completedp.py#L580-L602) 的 `apply_completedp_init_` 是本模块的全部核心，逻辑极短：

```python
for name, param in named_completedp_params(model).items():
    if param.role == CompletedPRole.hidden_matrix:
        factor = (param.base_fan_in / param.fan_in) ** 0.5      # sqrt(1/r)
    elif param.role in (CompletedPRole.output_matrix, CompletedPRole.hidden_readout_matrix):
        factor = param.base_fan_in / param.fan_in              # 1/r
    else:
        continue                                                # embedding/vector 不动
    if factor != 1.0:
        named_params[name].mul_(factor)
```

三个要点：

1. **乘法而非重新采样**：`@torch.no_grad()` 下 `mul_` 原地缩放，保持同一 `init_seed` 下「base 模型 == 未缩放模型」的确定性——`factor == 1.0` 时干脆不触碰参数；
2. **基准模型零缩放**：`from_base_model` 记录的 `base_fan_in` 使基准模型每个矩阵 \( r = 1 \)、\( factor = 1 \)，初始化与普通模型逐位相同（回归测试 [completedp_test.py:L577-L586](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/transformer/completedp_test.py#L577-L586) 用 `torch.equal` 锁定）；
3. **逐矩阵 fan-in 生效**：增长不同步的维度自动各得其所——[completedp_test.py:L591-L619](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/transformer/completedp_test.py#L591-L619) 用一个含固定宽度 latent 瓶颈的 OLMoDDP 模型验证：读 latent 的矩阵 \( r = 1 \)（不缩放），其余矩阵 \( r = 2 \)（d_model 翻倍）。

**入口检查**：`TransformerConfig.build()` 只允许 `default` 与 `moe_fused_v2`（经 `OLMoDDPModelConfig`）两种类型携带 `completedp`（[config.py:L419-L425](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/config.py#L419-L425)），字段本身定义于 [config.py:L372](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/config.py#L372)，构造 `Transformer` 时透传（[config.py:L445](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/config.py#L445)）。

#### 4.3.4 代码实践：base 模型拿到「恰好未缩放」的初始化

**实践目标**：验证两个不变式——①基准模型加不加 `completedp` 初始化逐位相同；②加宽模型各矩阵标准差符合 \( init\_std \cdot \sqrt{1/r} \) 或 \( init\_std / r \)。

**操作步骤**（示例代码，CPU 即可）：

```python
"""验证 CompletedP 初始化缩放（示例代码）。"""
import torch
from olmo_core.nn.attention import AttentionBackendName
from olmo_core.nn.feed_forward import FeedForwardConfig
from olmo_core.nn.transformer import CompletedPConfig, TransformerConfig

def make_config(width, completedp=None):
    return TransformerConfig.llama_like(
        d_model=width, vocab_size=512, n_layers=2, n_heads=width // 64,
        feed_forward=FeedForwardConfig(hidden_size=4 * width, bias=False),
        attn_backend=AttentionBackendName.torch,
        completedp=completedp,
    )

def init(width, completedp=None):
    model = make_config(width, completedp).build(init_device="cpu")
    model.init_weights(device=torch.device("cpu"))
    return model

cp = CompletedPConfig.from_base_model(make_config(128))

normal = init(128)                 # 不带 completedp
based = init(128, cp)              # base + completedp
wide = init(512, cp)                # r = 4

# ① 基准模型逐位一致
assert all(
    torch.equal(a.detach(), b.detach())
    for (a, _), (b, _) in zip(based.named_parameters(), normal.named_parameters())
)
# ② 加宽模型：隐藏矩阵 std = init_std * sqrt(1/r)，lm_head std = init_std / r
init_std = 0.02
p = dict(wide.named_parameters())
print("w_q   std:", p["blocks.0.attention.w_q.weight"].std().item())   # 预期 ≈ 0.02 * 0.5 = 0.01
print("lm_head std:", p["lm_head.w_out.weight"].std().item())          # 预期 ≈ 0.02 / 4  = 0.005
print("embed std:", p["embeddings.weight"].std().item())               # 预期 ≈ 0.02（不缩放）
```

**需要观察的现象**：三个断言/打印；①通过，②的三个 std 分别约为 0.01、0.005、0.02。

**预期结果**：与 [completedp_test.py:L577-L588](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/transformer/completedp_test.py#L577-L588)（基准模型逐位相等）和 [completedp_test.py:L520-L548](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/transformer/completedp_test.py#L520-L548)（`test_completedp_init_scales_normal_init` / `test_completedp_init_stds`）断言的行为一致。`TransformerConfig` 默认 `init_std=0.02`（[config.py:L356](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/config.py#L356)）；另外 `InitMethod.normal` 用 ±3σ 截断正态采样，实际 std 会比名义值低约 1.3%（测试注释 [completedp_test.py:L542](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/transformer/completedp_test.py#L542)，因此 `test_completedp_init_stds` 用 `rel=0.06` 容差断言 `std ≈ INIT_STD × factor`），故上面三个 std 读数允许有百分之几的偏差。具体运行输出待本地验证。

#### 4.3.5 小练习与答案

**练习 1**：为什么 CompletedP 拒绝 `InitMethod.nanochat`？
**答案**：缩放公式 `apply_completedp_init_` 是对**已完成**初始化的二次乘法，语义上锚定「normal 初始化 + init_std」这一基准（[completedp.py:L325-L329](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/completedp.py#L325-L329)）。nanochat 自己已经是谱条件的宽度相关初始化，两套宽度规则叠加没有定义好的语义。

**练习 2**：一个 512 宽的模型（基准 128，无 latent 瓶颈），`feed_forward.w2`（fan-in = 2048，基准 512）和 `lm_head.w_out`（fan-in = 512，基准 128）的 init 因子分别是多少？
**答案**：两者 \( r \) 都是 4，但角色不同：`w2` 是隐藏矩阵，\( factor = \sqrt{1/4} = 0.5 \)；`lm_head.w_out` 是输出矩阵，\( factor = 1/4 \)。若当初手写 `CompletedPConfig(base_width=128, base_depth=2)`（不设 `base_block_fan_ins`），`w2` 的基准 fan-in 会被当成 128，\( r = 16 \)，\( factor = 0.25 \)——初始化被过度压低。

---

### 4.4 CompletedPOptimConfig：优化器侧的逐组超参缩放

#### 4.4.1 概念说明

优化器侧是 CompletedP 公式最密集的地方。设 \( s = \sqrt{m_B / m_D} \)，每个参数组在优化器配置值（即基准值）的基础上乘：

| 角色 | lr 乘数 | eps 乘数 | weight_decay 乘数 |
| --- | --- | --- | --- |
| 隐藏矩阵 `hidden_matrix` | \( m_L^{\alpha-1} \cdot s / r \) | \( m_L^{-\alpha} / (m_N \, s) \) | \( r \cdot s \) |
| 固定输出 readout `hidden_readout_matrix` | \( m_L^{\alpha-1} \cdot s / r \) | \( m_L^{-\alpha} / s \) | \( r \cdot s \) |
| 隐藏向量 `hidden_vector` | \( m_L^{\alpha-1} \cdot s \) | \( m_L^{-\alpha} / (m_N \, s) \) | \( s \) |
| 跨头共享向量 `hidden_head_shared_vector` | \( m_L^{\alpha-1} \cdot s \) | \( m_L^{-\alpha} / s \) | \( s \) |
| 输入 embedding / embedding norm | \( s \) | \( 1 / (m_N \, s) \) | \( s \) |
| LM head 权重 `output_matrix` | \( s / r \) | \( 1 / s \) | \( r \cdot s \) |
| LM head 向量 `output_vector` | \( s \) | \( 1 / s \) | \( s \) |

另有**全组统一**的一条：\( 1 - \beta \) 乘 \( m_B / m_D \)（`betas` 缩放）。这张表完整对应 [optim/completedp.py:L47-L59](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/completedp.py#L47-L59) 的 docstring。

读表技巧：

- **宽度**（\( m_N \)、\( r \)）进 lr 的方式继承 muP（矩阵 \( 1/r \)，向量不动，embedding 独立）；进 eps 时按「梯度按宽度求和」的角色除 \( m_N \)，跨头共享/读出类不除。
- **深度**（\( m_L \)）进 lr 的方式是 \( m_L^{\alpha-1} \)——\( \alpha = 1 \) 时恰好消失（CompleteP 原版的结论：lr 不随深度迁移），\( \alpha < 1 \) 时深度会压低 lr；进 eps 时统一 \( m_L^{-\alpha} \)。
- **批量与时长**（\( s \)）对所有组的 lr 同乘 \( s \)、eps 同除 \( s \)、weight_decay 同乘 \( s \)，对 betas 乘 \( m_B/m_D = s^2 \)——这是「批量增大 ⇒ 有效学习率增大、动量窗变短」的结论。

与 muP 的关系：`apply_completedp` 明确拒绝二者同时开启（[optim/completedp.py:L235-L236](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/completedp.py#L235-L236)），但**复用同一台切组引擎** `split_groups_by_multipliers`——muP 只按 lr 一个乘数切组，CompletedP 按 (lr, eps, weight_decay) 三个乘数切组。

#### 4.4.2 核心流程

```text
AdamWConfig(lr, betas, eps, weight_decay, completedp=CompletedPOptimConfig(...))
        │  .build(model)
        └─ OptimConfig.build_groups(model)                     [optim/config.py L170-L206]
             ├─ group_overrides 展开 + 默认组
             ├─ _apply_completedp(...)                        L199（先于 muP 检查 L200）
             │    ├─ 一致性检查: 模型没开→报错 / 优化器不支持→报错 / 与 muP 同开→报错 / 无 betas→报错
             │    ├─ completedp_multipliers(model, config)    每个参数 → {lr,eps,wd} 乘数
             │    ├─ split_groups_by_multipliers(...)         按乘数元组切组并写入
             │    │    opts["lr"] = 基准值 × 乘数, 且记录 "lr_multiplier" 等
             │    └─ 每组 opts["betas"] = completedp_betas(基准 betas)
             └─ torch.optim.AdamW(param_groups, ...)
```

注意「基准值」的取法：某个参数组的基准值优先取该组自己的 opts（所以 `OptimGroupOverride` 里的 `lr` 会作为该组的 CompletedP 基准继续被缩放），否则取优化器的全局值（[mup.py:L199-L204](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/mup.py#L199-L204)）。

#### 4.4.3 源码精读

**配置字段与校验**（[optim/completedp.py:L31-L96](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/completedp.py#L31-L96)）：`CompletedPOptimConfig` 只有四个可选字段——`base_batch_size`/`batch_size`、`base_train_tokens`/`train_tokens`（均以 **token / optimizer step** 与总 token 计）。`__post_init__` 要求每对「基准/当前」要么都设要么都不设、都必须为正。两个比率属性在未设时返回 1（[L98-L114](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/completedp.py#L98-L114)）：

```python
@property
def batch_size_ratio(self):   # m_B
    ...
    return self.batch_size / self.base_batch_size
@property
def duration_ratio(self):     # m_D
    ...
    return self.train_tokens / self.base_train_tokens
```

**逐参数乘数 `completedp_multipliers`**（[optim/completedp.py:L117-L165](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/completedp.py#L117-L165)）是上表的直接翻译：

```python
alpha = model_config.alpha
m_n = model_config.width_ratio(transformer.d_model)      # m_N：从模型读！
m_l = model_config.depth_ratio(transformer.n_layers)     # m_L
s = (config.batch_size_ratio / config.duration_ratio) ** 0.5

hidden_lr = m_l ** (alpha - 1)
hidden_eps = m_l ** -alpha / m_n
for name, param in named_completedp_params(model).items():
    r = 1.0 if param.fan_in is None else param.width_ratio
    if param.role in (input_embedding, input_vector):
        lr, eps, weight_decay = 1.0, 1 / m_n, 1.0
    elif param.role == hidden_matrix:
        lr, eps, weight_decay = hidden_lr / r, hidden_eps, r
    elif param.role == hidden_readout_matrix:
        lr, eps, weight_decay = hidden_lr / r, m_l ** -alpha, r
    ...
    multipliers[name] = {"lr": lr * s, "eps": eps / s, "weight_decay": weight_decay * s}
```

三个值得注意的实现细节：

1. **宽度/深度设置从模型读**：`find_completedp_model(model)`（[completedp.py:L372-L385](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/completedp.py#L372-L385)）会在任意 wrapper（FSDP、OLMoDDP 包装等）里找到带 `completedp` 的 `Transformer`，优化器配置自己不重复声明宽度深度，杜绝两边不一致；
2. 向量参数 `fan_in is None`，统一取 \( r = 1 \)（L146）；
3. `s` 在最后统一乘上去（L164），使批量/时长规则与角色规则完全解耦。

**betas 缩放 `completedp_betas`**（[optim/completedp.py:L168-L190](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/completedp.py#L168-L190)）：

```python
ratio = config.batch_size_ratio / config.duration_ratio     # m_B / m_D
if ratio == 1.0:
    return (beta1, beta2)
scaled = (1 - (1 - beta1) * ratio, 1 - (1 - beta2) * ratio)
```

即「\( 1-\beta \) 乘批量比/时长比」；缩出 \( [0,1) \) 直接报错而不是静默 clamp。

**接线 `apply_completedp`**（[optim/completedp.py:L193-L251](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/completedp.py#L193-L251)）：四道闸门——模型开了优化器没开（L227-L232）、优化器不支持（L233-L234）、与 muP 同开（L235-L236）、优化器没有 betas（L237-L238）——全部 fail-fast。然后按模型分片汇总乘数、切组、逐组写 betas。

**`OptimConfig` 公共字段**：`completedp` 定义于 [optim/config.py:L94-L99](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/config.py#L94-L99)（docstring 明说「每个参数组包括 group_overrides 的都会被乘数切分」），默认 `_supports_completedp = False`（[L101](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/config.py#L101)）；`build_groups` 在 muP 之前先应用 CompletedP（[L199-L200](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/config.py#L199-L200)），两个参数化都会在各自的入口拒绝与对方共存。声明支持的只有 `AdamWConfig`（[adamw.py:L247](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/adamw.py#L247)）与 `SkipStepAdamWConfig`（[adamw.py:L291](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/adamw.py#L291)）；矩阵感知优化器（Muon/Dion）的 build 同时拒绝 muP 与 CompletedP（[config.py:L395-L401](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/config.py#L395-L401)）。

**切组引擎（复用 muP）**：`split_groups_by_multipliers`（[mup.py:L161-L207](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/mup.py#L161-L207)）按「乘数元组完全相同」把组内参数聚成子组，写入 `opts[option] = 基准值 × 乘数` 并记录 `opts[f"{option}_multiplier"]`——这些 `*_multiplier` 键就是你后续核对缩放的观察窗口。

#### 4.4.4 代码实践：对比 base / 加宽 / 加深模型的参数组

这是本讲的主实践。**实践目标**：亲手确认三件事——①基准模型所有乘数为 1；②加宽模型按 \( r \) 与角色缩放 lr/eps；③加深模型在 \( \alpha = 1 \) 时只动 eps 与残差乘子、不动 lr，而 betas 只随批量/时长比动。

**操作步骤**（示例代码，CPU 即可；沿用 coord_check.py 的模型形态，`head_dim=64` 固定、`use_head_qk_norm=True` 让 head-shared 向量出场）：

```python
"""对比 CompletedP 下 base/wide/deep 模型的优化器参数组（示例代码，CPU 即可）。"""
import torch
from olmo_core.nn.attention import AttentionBackendName
from olmo_core.nn.feed_forward import FeedForwardConfig
from olmo_core.nn.transformer import CompletedPConfig, TransformerConfig
from olmo_core.optim import AdamWConfig, CompletedPOptimConfig

HEAD_DIM = 64

def make_config(width, depth, completedp=None):
    return TransformerConfig.llama_like(
        d_model=width, vocab_size=512, n_layers=depth, n_heads=width // HEAD_DIM,
        feed_forward=FeedForwardConfig(hidden_size=4 * width, bias=False),
        qk_norm=True, use_head_qk_norm=True,
        attn_backend=AttentionBackendName.torch,
        completedp=completedp,
    )

cp = CompletedPConfig.from_base_model(make_config(128, 2))   # 基准：128 宽 × 2 层
optim_cfg = AdamWConfig(lr=3e-3, betas=(0.9, 0.95), eps=1e-8, weight_decay=0.0,
                       completedp=CompletedPOptimConfig())

for label, (w, d) in {"base 128x2": (128, 2), "wide 512x2": (512, 2), "deep 128x8": (128, 8)}.items():
    model = make_config(w, d, cp).build(init_device="cpu")
    optim = optim_cfg.build(model)
    name_of = {id(p): n for n, p in model.named_parameters()}
    print(f"== {label} ==")
    for g in optim.param_groups:
        rep = name_of.get(id(g["params"][0]), "?")
        print(f"  {rep:42s} n={len(g['params']):3d} lr={g['lr']:.3e} eps={g['eps']:.3e} "
              f"wd={g['weight_decay']:.1f} betas={tuple(g['betas'])} "
              f"mult={g['lr_multiplier']:.3f}/{g['eps_multiplier']:.3f}/{g['weight_decay_multiplier']:.1f}")
```

脚本先以 `make_config(128, 2)` 构造基准配置交给 `from_base_model`（它内部会在 meta 设备上构建一次基准模型读取逐矩阵 fan-in），再用同一工厂为三种尺寸挂上 `cp` 构建模型——保证被比较的模型只差宽度/深度这一个变量。

**需要观察的现象**：每个模型打印若干参数组；对照下表核对乘数。

**预期结果**（按 4.4.1 的公式手工推导，\( \alpha=1 \)、`CompletedPOptimConfig()` 未设批量/时长 → \( s=1 \)）：

- **base 128×2**（\( m_N = m_L = 1 \)，全部 \( r=1 \)）：单一行为基准值——`lr=3e-3, eps=1e-8, wd=0, betas=(0.9, 0.95)`，所有 `*_multiplier = 1`。这正是 [completedp_test.py:L587-L588](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/transformer/completedp_test.py#L587-L588) 断言的 `{"lr": 1.0, "eps": 1.0, "weight_decay": 1.0}`。
- **wide 512×2**（\( m_N = 4 \)，\( m_L = 1 \)，隐藏矩阵与 lm head 的 \( r = 4 \)）：
  - 隐藏矩阵（如 `blocks.0.attention.w_q.weight`，注意 `w2` 的 \( r \) 同为 4，因 hidden 也 ×4）：lr = 3e-3/4 = **7.5e-4**，eps = 1e-8/4 = **2.5e-9**；
  - 隐藏向量（如 `blocks.0.attention_norm.weight`）：lr = **3e-3**（不除 \( r \)），eps = **2.5e-9**（除 \( m_N \)）；
  - head-shared 向量（`attention.q_norm.weight`，1 维的 head-wise QK-norm 增益）：eps = **1e-8 不变**（不除 \( m_N \)）——与隐藏向量的 eps 分道扬镳；
  - 输入 embedding：lr = 3e-3，eps = **2.5e-9**；
  - LM head 权重：lr = **7.5e-4**（\( s/r \)），eps = **1e-8 不变**。
- **deep 128×8**（\( m_L = 4 \)，\( m_N = 1 \)，全部 \( r=1 \)）：
  - 隐藏参数（矩阵与向量）lr 都**保持 3e-3**（\( m_L^{\alpha-1} = 4^0 = 1 \)），eps = 1e-8/4 = **2.5e-9**；head-shared 向量同样 eps = 2.5e-9（\( m_L^{-\alpha} \)）；
  - embedding / lm_head 的 eps **不变**（它们不吃深度）；
  - 残差乘子 0.25 已在 4.2.4 亲眼验证。
- **betas 三种模型都不变**（(0.9, 0.95)），因为批量/时长比未设置。

**扩展步骤**（观察批量缩放）：把 `CompletedPOptimConfig()` 换成

```python
CompletedPOptimConfig(base_batch_size=1024, batch_size=4096)   # m_B=4, m_D=1
```

预期：\( s = 2 \)，所有组 lr ×2（如隐藏矩阵 3e-3→1.5e-3 前提是 \( r=1 \) 的 base 模型）、eps ÷2、wd ×2，且 `betas = (1 - 0.1×4, 1 - 0.05×4) = (0.6, 0.8)`。若把 `batch_size` 设到使 \( 1-\beta_1 \cdot ratio \ge 1 \) 的量级会直接报错（[optim/completedp.py:L184-L189](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/completedp.py#L184-L189)）。

以上运行输出均**待本地验证**；若个别组边界与预期不符（例如 `q_norm` 因参数形状判断为逐头 2 维增益而落入 `hidden_vector`），请回到 `_head_shared_param_names`（[completedp.py:L388-L414](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/completedp.py#L388-L414)）核对 `param.ndim == 1` 这个判据。

#### 4.4.5 小练习与答案

**练习 1**：\( \alpha = 1 \) 与 \( \alpha = 0.5 \) 下，把模型从 2 层加深到 8 层，隐藏矩阵的 lr 各怎么变？
**答案**：lr 乘数含 \( m_L^{\alpha - 1} \)。\( \alpha = 1 \)：\( 4^0 = 1 \)，lr 不变（CompleteP 结论：lr 与深度无关）；\( \alpha = 0.5 \)：\( 4^{-0.5} = 0.5 \)，lr 减半。两种情况下 eps 都乘 \( m_L^{-\alpha} \)（分别 ÷4 与 ÷2），残差乘子分别为 0.25 与 0.5。

**练习 2**：为什么 CompletedP 的 eps 缩放里，跨头共享向量（head-shared）不除 \( m_N \)，而普通隐藏向量要除？
**答案**：AdamW 的分母是 \( \sqrt{v} + \epsilon \)，\( \epsilon \) 的合理尺度取决于梯度二阶矩的量级。普通隐藏向量的每个元素只作用于一个坐标/一个头，其梯度统计随宽度变化；而 head-shared 增益的梯度是**跨头求和**的结果（一个增益服务所有头），求和抵消了宽度增长带来的尺度变化，所以它的 eps 只随深度（\( m_L^{-\alpha} \)）和批量（÷\( s \)）缩放，不随宽度（[completedp.py:L219-L224](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/completedp.py#L219-L224) 的角色 docstring 与 [optim/completedp.py:L156-L157](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/completedp.py#L156-L157) 的代码分支）。

**练习 3**：`group_overrides=[OptimGroupOverride(["lm_head.*"], {"lr": 1e-4})]` 与 CompletedP 同时使用时，`lm_head` 组的 lr 是多少？
**答案**：`1e-4 × (s/r)`。切组时基准值优先取该组自己的 opts（[mup.py:L199-L204](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/mup.py#L199-L204)），CompletedP 乘数再作用其上——组覆盖与参数化是**乘法叠加**而非覆盖关系。

---

## 5. 综合实践：跑一次坐标检查（coord check）

**任务**：用 [src/examples/completedp/coord_check.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/examples/completedp/coord_check.py) 把本讲四个模块串起来验证：**在 CompletedP 下，训练若干步后各层激活的逐坐标变化量不随宽度和深度漂移**。

**背景**：坐标检查（coordinate check，muP 论文的标准验证法）训练小模型几步，测量每个被追踪激活「平均每个坐标移动了多少」（RMS 变化）。若参数化正确，这个量应当与尺寸无关；标准参数化下它随宽度增长、残差流的变化随深度增长（脚本 docstring，[coord_check.py:L1-L14](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/examples/completedp/coord_check.py#L1-L14)）。

**操作步骤**：

1. **通读脚本**，标注它如何落实本讲内容：
   - [coord_check.py:L53-L57](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/examples/completedp/coord_check.py#L53-L57)：`alpha is None` 走标准参数化，否则构造 `CompletedPConfig(base_width, base_depth, alpha)`；
   - [coord_check.py:L58-L72](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/examples/completedp/coord_check.py#L58-L72)：`llama_like(..., completedp=completedp)`，`head_dim` 固定 64、头数随宽度增长（`n_heads=width // HEAD_DIM`）；
   - [coord_check.py:L74-L79](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/examples/completedp/coord_check.py#L74-L79)：`AdamWConfig(..., completedp=CompletedPOptimConfig())`——批量/时长比未设，纯宽度/深度实验；
   - [coord_check.py:L86-L124](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/examples/completedp/coord_check.py#L86-L124)：用 forward hook 捕获 embedding、中间块、最后块的输出与 logits，训练 `--steps` 步后对比 RMS 变化；
   - [coord_check.py:L127-L146](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/examples/completedp/coord_check.py#L127-L146)：`log_slope` 对 log(变化量)~log(尺寸) 做最小二乘拟合，「指数」列约等于 0 即尺寸无关。
2. **运行**（单 GPU，见脚本 docstring [L16-L18](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/examples/completedp/coord_check.py#L16-L18)）：

   ```bash
   python src/examples/completedp/coord_check.py
   ```

   无 GPU 时可缩小扫描规模在 CPU 上试跑（脚本的 `--device` 默认 `cuda`，可显式传 `cpu`）：

   ```bash
   python src/examples/completedp/coord_check.py --device cpu --steps 5 \
       --widths 128 256 --depths 2 4
   ```

3. **对照阅读三个视角**：宽度扫描（固定深度 4）验证 4.3/4.4 的宽度规则；深度扫描（固定宽度 256）验证 4.2 的残差乘子；`--alphas 1.0 0.5`（默认，[coord_check.py:L156](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/examples/completedp/coord_check.py#L156)）对比两个深度指数。

**需要观察的现象**：`standard` 行的指数明显为正（变化量随宽度/深度增长）；`CompletedP (alpha=1)` 与 `CompletedP (alpha=0.5)` 行的指数接近 0。

**预期结果**：默认参数（widths 128→1024、depths 2→32、base 128×2）下 CompletedP 各行指数应落在 0 附近（如 ±0.2 量级），标准参数化下宽度方向指数为正、深度方向残差流指数为正。**具体数值待本地验证**——这也是判断「你的 CompletedP 配置是否生效」的最直接实验：若 CompletedP 行的指数与 standard 行差不多，优先检查是否忘了在优化器上挂 `CompletedPOptimConfig`（此时 `apply_completedp` 会在 build 时报错提醒，见 [optim/completedp.py:L227-L232](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/completedp.py#L227-L232)）。

**收尾自检**（结合 4.4.4 的脚本）：解释为什么宽度扫描里 `middle block`/`last block` 的变化量在 CompletedP 下几乎不变，而 standard 下以约 \( w^{1/2} \) 量级增长——用「隐藏矩阵 lr ∝ 1/r、初始化 std ∝ \( \sqrt{1/r} \)、残差乘子只随深度」三句话写出你的推导。

## 6. 本讲小结

- CompletedP = muP 的宽度迁移 + **深度**（残差乘子 \( m_L^{-\alpha} \)、eps 的 \( m_L^{-\alpha} \)、lr 的 \( m_L^{\alpha-1} \)）+ **批量/时长**（\( s=\sqrt{m_B/m_D} \) 统一乘 lr/eps/wd，\( 1-\beta \) 乘 \( m_B/m_D \)）；基准模型恰好拿到全部基准超参，`from_base_model` 通过逐矩阵记录 fan-in 保证这一点。
- 模型侧 `CompletedPConfig` 只做「记录基准 + 角色分类」：七种 `CompletedPRole` 把每个参数放进初始化与优化器公式；新组件不给角色会直接报错。
- 深度缩放落在残差分支上：dense 路径 `torch.add(x, branch, alpha=c)`，OLMoDDP 非 pre-norm 路径把 \( c \) 折进 `LayerNorm.output_scale`——数学等价，后者把逐元素乘法并进归一化增益、零额外开销。
- 初始化缩放是 `init_weights()` 末尾的一次原地乘法：隐藏矩阵 \( \sqrt{1/r} \)、LM head 与 readout 矩阵 \( 1/r \)、其余不动；只支持 `InitMethod.normal`。
- 优化器侧复用 muP 的 `split_groups_by_multipliers` 引擎但按 (lr, eps, weight_decay) 三乘数切组；`lr`/`eps`/`weight_decay`/`betas` 的基准值取自优化器（或该组 override），与参数化是乘法叠加；模型侧必须同时开启，否则 build 即报错。
- 验证工具：`completedp_test.py` 的回归测试（逐位初始化等价、分支缩放、head-shared eps 规则）+ `coord_check.py` 的指数扫描（尺寸无关性）。

## 7. 下一步学习建议

- **下一讲 u10-l9（OLMoDDP 融合训练路径）**：本讲已见到 OLMoDDP 块如何消费 `output_scale`，下一讲进入 `OLMoDDPModel/OLMoDDPOptimizer` 的精度策略、梯度钩子与进程组生命周期，理解 CompletedP 支持的 `moe_fused_v2` 路径的完整内部。
- **回看 u5-l3（SkipStepOptimizer）**：`SkipStepAdamWConfig` 是 CompletedP 声明支持的另一个优化器（[adamw.py:L291](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/adamw.py#L291)），思考「逐参数组 lr/eps」与「loss spike 跳步」如何在大模型配方里同时工作。
- **继续阅读源码**：带着「新组件如何接入参数化」的问题重读 [completedp.py:L417-L445](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/completedp.py#L417-L445)（`_readout_param_names` 如何为 KDA 门瓶颈、MoE 路由器逐一指定角色），再对照 u10-l3 的 KDA/线性注意力实现，理解「固定输出宽度的投影」这一类组件为什么需要专门的 readout 规则。
- **动手方向**：把 4.4.4 的对比脚本扩展成你自己的 coord check——固定深度扫描宽度、再固定宽度扫描深度，并把 `qk_norm`/`use_head_qk_norm` 开关纳入对照，验证 head-shared eps 规则的实际影响。
