# muP 学习率与 NanoChat 初始化：跨宽度迁移超参

## 1. 本讲目标

学完本讲后，你应该能够：

1. 说清 muP（maximal update parameterization）的核心主张：为什么把学习率按参数在宽度增长时的「角色」来缩放，就能让小模型上调好的学习率直接迁移到大模型。
2. 掌握 `MuPConfig` 的两种基准方式：`base_width` 常数基准，以及 `MuPConfig.from_base_model()` 记录的逐角色 `base_fan_ins` 基准，并说出两者的差别与适用场景。
3. 说明 `named_param_shapes` / `named_matrix_roles` 如何把模型参数分为 matrix / embedding / vector 三类、如何给每个权重矩阵起一个「跨尺寸对齐」的角色名。
4. 跟踪 `OptimConfig.mup` 在 `build_groups()` 里按学习率乘数切分参数组的完整链路。
5. 理解 `InitMethod.nanochat` 谱条件初始化的公式、它覆盖哪些组件，以及它为什么是 muP 学习率的配套初始化。
6. 读懂坐标检查（coord check）示例想观察到什么现象。

## 2. 前置知识

### 2.1 从一个痛苦的问题说起：最优学习率随宽度漂移

在 u3-l6 里我们学过，OLMo-core 默认用 `InitMethod.normal`（截断正态、std=0.02）初始化权重；在 u5-l1 里我们学过，`OptimConfig` 默认对**所有参数用同一个学习率**。这套「标准参数化」（standard parameterization）有一个广为人知的麻烦：**在 d_model=256 的模型上调到最优的学习率，拿到 d_model=4096 的模型上通常不再是好的学习率**——往往变得过大，导致训练早期就发散或震荡。于是每换一个宽度，就要重新网格搜索学习率，代价高昂。

muP（Tensor Programs 系列论文，[arXiv:2203.03466](https://arxiv.org/abs/2203.03466)）的核心主张是：**换一套初始化与学习率的设定规则（参数化），使「每一步训练让激活值变化的幅度」与宽度无关**。这样一来，最优超参本身就是宽度无关的，在小模型上调好后可以直接搬到大模型上。

### 2.2 为什么 Adam 下学习率要按 fan-in 缩放：一个直觉推导

先回忆 AdamW 的更新公式（u5-l3 精读过 [src/olmo_core/optim/adamw.py:L39-L45](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/adamw.py#L39-L45)，这里 `step_size = lr / bias_correction1`，`denom` 来自二阶矩）：

\[ \Delta w \;=\; -\,\eta \cdot \frac{m_t}{\sqrt{v_t} + \epsilon} \;\approx\; -\,\eta \cdot \widehat{\text{sign}}(\nabla w) \]

也就是说，**Adam 的每坐标更新量与梯度尺度基本无关，量级就是 ±lr**。这一点是理解 muP 的钥匙：

- 一个 \( d_{\text{model}} \times d_{\text{model}} \) 的隐藏层权重矩阵 \( W \)，前向输出 \( y = Wx \) 的每个坐标是 \( d_{\text{model}} \) 个乘积之和。若想让 \( y \) 的尺度不随宽度爆炸或消失，谱条件（spectral condition，[Yang et al., 2023, arXiv:2310.17813](https://arxiv.org/abs/2310.17813)）要求 \( W \) 的初始化满足每行标准差约 \( 1/\sqrt{\text{fan\_in}} \)。
- 既然 Adam 每步对每个权重坐标的改动量级固定为 \( \eta \)，而权重本身的「自然尺度」是 \( 1/\sqrt{\text{fan\_in}} \)，那么要让「改动 / 自然尺度」保持不变，就必须让

\[ \eta \;\propto\; \frac{1}{\sqrt{\text{fan\_in}}} \quad \Longleftrightarrow \quad \text{每步相对改动量恒定} \]

这是随机游走的视角：宽度翻倍、fan-in 翻倍，若 \( \eta \) 不变，同样的步数对权重的「相对扰动」就大了 \( \sqrt{2} \) 倍。muP 论文在谱条件下推导出的 Adam 型优化器规则可以概括为下表（也就是本讲要精读的 `mup_lr_multipliers` 的三分派）：

| 参数角色 | 学习率 | 直觉 |
| --- | --- | --- |
| matrix（隐藏权重矩阵） | \( \text{lr} \cdot \dfrac{\text{base\_fan\_in}}{\text{fan\_in}} \) | 权重自然尺度 \( \propto 1/\sqrt{\text{fan\_in}} \)，步长要跟着缩 |
| embedding（词表查表） | \( \text{lr} \cdot \text{embedding\_lr\_multiplier} \) | 输入是 one-hot，词表大小不随宽度增长，天然宽度无关 |
| vector（norm 增益、bias、逐头标量、深度卷积抽头） | \( \text{lr} \)（不变） | 逐元素参数没有求和放大效应 |

对应地，初始化要用**配套的谱条件初始化**（`InitMethod.nanochat`），权重矩阵标准差为：

\[ \text{std} \;=\; \frac{1}{\sqrt{\text{fan\_in}}} \cdot \min\!\left(1,\ \sqrt{\frac{\text{fan\_out}}{\text{fan\_in}}}\right) \]

这套「初始化 + 学习率规则」合在一起，才是完整的 muP 参数化。只换其中一半，尺度就不匹配——这也是后面源码里「开了 muP 却没用 nanochat 初始化就告警」的原因。

### 2.3 本讲依赖的前置认知

- **u3-l6（模型初始化）**：`InitMethod` 枚举如何经 `Transformer.init_weights()` 分发到 attention / feed-forward / MoE 各组件；fan_in / fan_out、截断正态等概念。
- **u5-l1（优化器配置体系）**：`OptimConfig.build()` / `build_groups()` 的流程、参数组（param group）、`OptimGroupOverride` 通配符、`initial_lr` 钉进 `fixed_fields` 的机制。
- **u5-l2（学习率调度器）**：调度器以每组的 `initial_lr` 为基准重算学习率——这条性质保证了 muP 的组间比例在 warmup / cosine 衰减全程保持不变（本讲 4.3 会验证）。

## 3. 本讲源码地图

| 文件 | 作用 |
| --- | --- |
| [src/olmo_core/nn/transformer/mup.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/mup.py) | 参数角色分类的地基：`ParamKind` 三分类、`ParamShape`、`named_param_shapes()`、`named_matrix_roles()`、`matrix_fan_ins_by_role()` |
| [src/olmo_core/optim/mup.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/mup.py) | `MuPConfig`（两种基准）、`mup_lr_multipliers()`（计算每参数学习率乘数）、`split_groups_by_lr_multiplier()`（切分参数组） |
| [src/olmo_core/optim/config.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/config.py) | `OptimConfig.mup` 可选字段、`_apply_mup()` 与 `build_groups()` 的接入点 |
| [src/olmo_core/nn/transformer/init.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/init.py) | `InitMethod.nanochat` 枚举成员与 `nanochat_std()` / `init_linear_nanochat()` / `init_fused_linear_nanochat()` |
| [src/olmo_core/nn/attention/__init__.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/attention/__init__.py) | 注意力组件 `init_weights()` 的 nanochat 分支 |
| [src/examples/mup/coord_check.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/examples/mup/coord_check.py) | muP 坐标检查示例：多宽度训练几步，观察激活逐坐标变化量是否宽度无关 |
| [src/test/optim/mup_test.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/optim/mup_test.py) | muP 学习率乘数与参数组切分的回归测试（CPU 即可跑） |
| [src/test/nn/transformer/mup_test.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/transformer/mup_test.py) | 参数角色分类与「nanochat 实测 std」的回归测试 |

这套功能由提交 `704625ad9`（PR #955，"Implement NanoChat Init, muP, complete(d)P"）引入，同一提交还引入了 CompletedP 参数化（下一讲 u10-l8 的主题），两者在优化器侧共用「按乘数切分参数组」的骨架。

## 4. 核心概念与源码讲解

### 4.1 参数的三种角色：named_param_shapes 与 named_matrix_roles

#### 4.1.1 概念说明

muP 的学习率规则不是按「参数叫什么名字」分派，而是按「**这个参数在宽度增长时扮演什么角色**」分派。三类角色：

- **matrix**：隐藏层权重矩阵（线性层权重、专家权重、路由器权重）。fan-in 随宽度增长，学习率要缩放。
- **embedding**：词表查表权重。输入是 one-hot，宽度与它无关。
- **vector**：逐元素参数——norm 增益、bias、逐头/逐通道标量、深度卷积（depthwise conv）抽头。学习率保持不变。

要把参数分成这三类，有两个工程难题必须解决，这也正是 `nn/transformer/mup.py` 存在的理由：

1. **不能只看张量形状**。MoE v2 的专家权重 `w_up_gate` 是 3-D 张量（`num_experts × out × in`），路由器权重虽然是逻辑上的 `d_model → num_experts` 矩阵、却以 1-D 扁平张量存储；QK-norm 的逐头增益虽然是 2-D 张量、却是逐元素参数。所以必须**从模块属性（`in_features`、`d_model`、`hidden_size`……）读取逻辑 fan-in / fan-out**。
2. **跨尺寸对齐**。用「基准模型」模式（见 4.2）时，需要一种命名方式，让窄模型第 3 层的 `w_q` 和宽模型第 7 层的 `w_q` 认出彼此是「同一个矩阵」——这就是角色（role）。

#### 4.1.2 核心流程

`named_param_shapes(model)` 的执行过程：

1. 遍历 `model.named_modules()`，对每个模块调用模块级的分类表 `_module_param_shapes()`。
2. 对模块直接持有的每个参数：若名字在分类表里，用表项；否则按张量维度兜底——`ndim <= 1` 归 vector，**二维以上未知参数直接抛 `NotImplementedError`**（宁可失败，也不让参数静默拿错学习率）。
3. 共享参数（如 tied embeddings）按 `named_parameters()` 的惯例只记第一次出现；wrapper 前缀（`module.`）保留在名字里，以便直接用优化器参数名查询。

`named_matrix_roles(model)` 在此之上给每个 matrix 参数起角色名：

1. 先在模型里找到（可能被包着的）`Transformer`，确定 blocks 前缀。
2. 对每个 block 计算「块种类」：列出其非 norm、有参数的子模块名，其中序列混合器（`attention` 槽位）额外带上实现类名，如 `blocks[attention:Attention+feed_forward]` 或 `blocks[attention:GatedDeltaNet+feed_forward]`。
3. 块内矩阵的角色 = `blocks[块种类].块内路径`；块外矩阵（如 `lm_head.w_out.weight`）角色 = 原名去掉 wrapper 段。
4. 结果：**不同深度的模型共享同一套角色名，不同种类的块不共享角色**——这正是「模型可以变深度、但必须有同种块」这一约束的来源。

`matrix_fan_ins_by_role(model)` 则把角色映射到 fan-in，作为「基准模型」的学习率锚点；若同一角色出现两个不同 fan-in（说明角色命名有歧义），直接报配置错误。

#### 4.1.3 源码精读

先看三分类枚举与角色数据类，[src/olmo_core/nn/transformer/mup.py:L29-L60](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/mup.py#L29-L60) 这段定义了 `ParamKind`（matrix/embedding/vector 三值 StrEnum）和 `ParamShape`（记录角色类型，matrix 额外带逻辑 fan_in / fan_out）：

```python
class ParamKind(StrEnum):
    matrix = "matrix"      # fan-in 随宽度增长的权重矩阵
    embedding = "embedding"  # 词表查表，one-hot 输入宽度固定
    vector = "vector"      # 逐元素参数
```

模块级分类表的核心几行——普通线性层、融合专家投影、路由器，[src/olmo_core/nn/transformer/mup.py:L92-L119](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/mup.py#L92-L119) 这里可以看到三类「形状会说谎」的参数如何被正确分类（普通 `nn.Linear` 直接用 `in_features`；融合的 `w_up_gate` 用模块属性读逻辑 fan-in；路由器把扁平存储的权重按逻辑矩阵登记）：

```python
if isinstance(module, nn.Linear):
    return {"weight": ParamShape(matrix, module.in_features, module.out_features)}
if isinstance(module, nn.Conv1d):
    if module.groups == module.in_channels == module.out_channels:
        return {"weight": ParamShape(ParamKind.vector)}   # 深度卷积抽头是逐元素参数
    return {}
...
if isinstance(module, (MoERouterV2, MoERouter)):
    return {"weight": ParamShape(matrix, module.d_model, module.num_experts)}
```

fail-fast 兜底，[src/olmo_core/nn/transformer/mup.py:L152-L158](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/mup.py#L152-L158) 这段保证任何未被规则覆盖的多维参数都不会静默拿到错误的学习率，而是立刻报错并点名参数：

```python
elif param.ndim <= 1:
    shapes[full_name] = ParamShape(ParamKind.vector)
else:
    raise NotImplementedError(
        f"muP has no rule for parameter '{full_name}' with shape ..."
    )
```

块种类（角色命名的关键），[src/olmo_core/nn/transformer/mup.py:L190-L200](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/mup.py#L190-L200) 这段跳过 norm 与无参数子模块后，把剩余子模块名拼成块种类；注释点明用意：序列混合器的类型用于区分线性注意力块与全注意力块。

角色名生成，[src/olmo_core/nn/transformer/mup.py:L231-L235](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/mup.py#L231-L235) 这段把块内矩阵的角色写成 `blocks[块种类].路径`、块外矩阵保留原名（均先剥掉 `_checkpoint_wrapped_module` / `_orig_mod` 这类 wrapper 段，见同文件 L171-L179 的 `_strip_wrappers`）：

```python
if local.startswith("blocks."):
    idx, path = local[len("blocks.") :].split(".", 1)
    roles[name] = f"blocks[{block_kinds[idx]}].{_strip_wrappers(path)}"
else:
    roles[name] = _strip_wrappers(local)
```

角色→fan-in 表与歧义检查，[src/olmo_core/nn/transformer/mup.py:L253-L263](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/mup.py#L253-L263) 这段就是 `MuPConfig.from_base_model()` 读取的那张表；若两个矩阵共享角色却 fan-in 不同（例如给某一层单独加宽了前馈层），直接报错而不是猜一个。

#### 4.1.4 代码实践

**实践目标**：亲手对一个真实模型跑一次三分类，直观感受「逻辑形状」与「张量形状」的差异。

1. **操作步骤**：在你的开发环境（u1-l2 安装好的 `pip install -e '.[all]'`）中，把下面的脚本存为 `mup_shapes_probe.py` 运行（示例代码）：

```python
from olmo_core.nn.feed_forward import FeedForwardConfig
from olmo_core.nn.transformer import InitMethod, TransformerConfig
from olmo_core.nn.transformer.mup import (
    ParamKind,
    matrix_fan_ins_by_role,
    named_matrix_roles,
    named_param_shapes,
)

model = TransformerConfig.llama_like(
    d_model=128, vocab_size=256, n_layers=2, n_heads=2,
    feed_forward=FeedForwardConfig(hidden_size=512, bias=False),
    init_method=InitMethod.nanochat,
).build(init_device="cpu")

shapes = named_param_shapes(model)
for name, shape in shapes.items():
    print(f"{name:45s} kind={str(shape.kind):9s} fan_in={shape.fan_in}")

print("\nmatrix roles:")
for name, role in named_matrix_roles(model).items():
    print(f"{name:45s} -> {role}")

print("\nfan-ins by role:", matrix_fan_ins_by_role(model))
```

2. **需要观察的现象**：
   - `blocks.0.feed_forward.w2.weight` 的 `fan_in=512`（前馈中间维），而 `w1`/`w3` 的 `fan_in=128`；
   - 所有 `*norm.weight` 都是 `vector`；
   - `embeddings.weight` 是 `embedding` 且 fan_in 记录的是词表大小（这是逻辑属性，不用于学习率缩放）；
   - 角色名形如 `blocks[attention:Attention+feed_forward].feed_forward.w2.weight`。
3. **预期结果**：输出条数与 `model.named_parameters()` 完全一致（测试 `test_named_param_shapes_dense` 明确断言了这一点）。你也可以接着跑官方回归测试确认环境：`pytest -v src/test/nn/transformer/mup_test.py`（纯 CPU 测试）。
4. 若你本地没装好环境，以上输出均为「待本地验证」——但断言本身来自仓库测试 [src/test/nn/transformer/mup_test.py:L125-L143](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/transformer/mup_test.py#L125-L143)，该测试逐一验证了每类参数的 fan-in/fan-out。

#### 4.1.5 小练习与答案

**练习 1**：路由器 `MoERouterV2` 的权重张量是 1-D 的，为什么 muP 把它归为 matrix 而不是 vector？

> **答案**：因为它在逻辑上是一个 `d_model → num_experts` 的矩阵，只是存储时被展平（[src/olmo_core/nn/transformer/mup.py:L111-L113](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/mup.py#L111-L113) 的注释写明了这一点）。muP 的规则针对逻辑矩阵，逐元素参数（vector）的学习率不缩放，把 router 误判成 vector 会让它在宽度增长时学习率不对。

**练习 2**：如果你往模型里加了一个自定义的 2-D 参数（比如某种新的门控矩阵），`named_param_shapes` 会发生什么？

> **答案**：抛出 `NotImplementedError`，错误信息里点名这个参数（L152-L158 的 fail-fast 分支）。要支持它，需要在 `_module_param_shapes` 里为你的模块加一条分类规则。仓库测试 `test_named_param_shapes_raises_for_unknown_matrices` 专门验证了这个行为。

**练习 3**：角色命名为什么要把序列混合器的实现类编进块种类里？

> **答案**：让「全注意力块」和「线性注意力块（如 GatedDeltaNet）」的角色不同。否则一个混合两种块型的模型里，两类块的 `attention.w_q` 会共享同一个角色条目；当两类块宽度增长速率不同时，基准表就无法区分它们。代价是基准模型与目标模型必须含同种块（深度可不同）。

### 4.2 MuPConfig：两种基准与学习率乘数

#### 4.2.1 概念说明

`MuPConfig`（[src/olmo_core/optim/mup.py:L38-L99](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/mup.py#L38-L99)）是挂在优化器配置上的 muP 开关，它的 docstring 把整套规则总结成一句话：

> A weight matrix with fan-in `fan_in` gets the learning rate `lr * base_fan_in / fan_in`；embeddings get `lr * embedding_lr_multiplier`；element-wise parameters get `lr`。

其中「base_fan_in 从哪来」就是两种基准模式的分野：

| 模式 | 填法 | 语义 | 特点 |
| --- | --- | --- | --- |
| 常数基准 | `base_width=128` | 所有矩阵共用一个基准 fan-in | 简单，一行配置；但即使在 `d_model=128` 的模型里，fan-in 不等于 128 的矩阵（如前馈 `w2`，fan-in 是 hidden_size）也会被缩放 |
| 基准模型 | `MuPConfig.from_base_model(base)` | 逐角色记录基准模型每个矩阵的 fan-in（`base_fan_ins` 字典） | **基准模型本身的所有参数恰好拿到原始 lr**；目标模型按「自己相对基准角色的 fan-in 增长」缩放；模型可以变深度（角色跨深度对齐） |

为什么需要逐角色的基准？提交 704625ad9 的提交说明给出了设计动机：参考实现里所有矩阵通常以同一速率增长（都跟随 `d_model`），但 OLMo-core 的模型里**不同矩阵在不同尺寸之间增长率可能不同**（比如 MoE 的 latent 维度、前馈宽度取整到 256 的倍数），所以提供了逐矩阵（逐角色）的独立乘数。这也是为什么基准用 `from_dict` 序列化后要能原样存进 checkpoint 配置——它是实验的一部分。

另一个字段 `scale_weight_decay` 解决一个隐蔽的耦合：AdamW 的解耦权重衰减每步实际执行 `p ← p·(1 − lr·weight_decay)`（见 [src/olmo_core/optim/adamw.py:L29](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/adamw.py#L29)），乘的是 **lr 与 weight_decay 的乘积**。muP 把某组的 lr 乘了 μ，若想让 `lr·weight_decay` 保持基准值（即「有效衰减率」不随缩放漂移），就把该组的 weight_decay 除以 μ——这正是 `scale_weight_decay=True` 做的事。

#### 4.2.2 核心流程

`mup_lr_multipliers(model, config)` 计算模型每个参数的学习率乘数：

1. 扫描模型的模块，取第一个 `init_method` 属性（`Transformer` 在构造时把它存在自身，见 [src/olmo_core/nn/transformer/model.py:L190](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/model.py#L190)）；若它不是 `nanochat`，用 `log_once` 发一条警告——muP 的学习率规则是在谱条件初始化下推导的，初始化不配套则特征学习尺度不对。
2. 若用 `base_fan_ins` 模式，先算 `named_matrix_roles(model)`；逐参数按 `ParamKind` 分派：
   - matrix：查角色的基准 fan-in（`base_width` 模式直接用常数），乘数 = `base_fan_in / fan_in`；目标模型里出现基准模型没有的角色 → 配置错误；
   - embedding：乘数 = `embedding_lr_multiplier`；
   - 其他（vector）：乘数 = 1.0。

用伪代码总结整个语义：

```
multiplier(p) =
    base_fan_in(role(p)) / fan_in(p)   若 p 是 matrix    （base_width 模式下 base_fan_in ≡ base_width）
    embedding_lr_multiplier            若 p 是 embedding
    1.0                                其他（vector）
lr(p) = 基准 lr × multiplier(p)         # 基准 lr = 优化器 lr 或该参数组 override 的 lr
```

注意「基准固定」是迁移性的关键：**被比较的所有模型必须共用同一份基准**（同一个 `base_width` 常数或同一个基准模型的 `base_fan_ins`），这样在一个宽度上调好的 lr 才能原样搬到其他宽度。

#### 4.2.3 源码精读

`MuPConfig` 的字段与校验，[src/olmo_core/optim/mup.py:L58-L99](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/mup.py#L58-L99) 这段定义了 `base_width`、`base_fan_ins`（二选一）、`embedding_lr_multiplier`（默认 1.0）与 `scale_weight_decay`（默认 False），并在 `__post_init__` 里强制「恰好填一个基准」且所有 fan-in 必须为正：

```python
def __post_init__(self):
    if (self.base_width is None) == (self.base_fan_ins is None):
        raise OLMoConfigurationError(
            "MuPConfig requires exactly one of base_width and base_fan_ins"
        )
```

基准模型模式的工厂方法，[src/olmo_core/optim/mup.py:L101-L110](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/mup.py#L101-L110) 这段把基准模型每个权重矩阵角色的 fan-in 读进 `base_fan_ins`；docstring 特别说明基准模型可以建在 `meta` 设备上（只读模块属性，不需要真实权重）：

```python
@classmethod
def from_base_model(cls, model: nn.Module, **kwargs) -> "MuPConfig":
    return cls(base_fan_ins=matrix_fan_ins_by_role(model), **kwargs)
```

三分派主体，[src/olmo_core/optim/mup.py:L138-L158](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/mup.py#L138-L158) 这段是 muP 规则的全部落点：matrix 用 `base_fan_in / shape.fan_in`（`base_width` 模式退化为常数除法），embedding 用独立乘数，其余一律 1.0；`base_fan_ins` 模式下角色缺失即报错：

```python
if shape.kind == ParamKind.matrix:
    ...
    multipliers[name] = base_fan_in / shape.fan_in
elif shape.kind == ParamKind.embedding:
    multipliers[name] = config.embedding_lr_multiplier
else:
    multipliers[name] = 1.0
```

配套初始化的告警，[src/olmo_core/optim/mup.py:L122-L136](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/mup.py#L122-L136) 这段扫出模型的 `init_method`，不是 `nanochat` 就警告「muP 期望 nanochat」（只告警一次），把「初始化与学习率必须配套」这一契约写进了运行时。

#### 4.2.4 代码实践

**实践目标**：验证两种基准模式的差别，特别是「基准模型模式下基准模型恰好拿到原始 lr」。

1. **操作步骤**（示例代码，可直接保存运行）：

```python
from olmo_core.nn.feed_forward import FeedForwardConfig
from olmo_core.nn.transformer import InitMethod, TransformerConfig
from olmo_core.optim import MuPConfig
from olmo_core.optim.mup import mup_lr_multipliers

def make(d_model, hidden, n_layers):
    return TransformerConfig.llama_like(
        d_model=d_model, vocab_size=256, n_layers=n_layers, n_heads=d_model // 64,
        feed_forward=FeedForwardConfig(hidden_size=hidden, bias=False),
        init_method=InitMethod.nanochat,
    ).build(init_device="cpu")

base = make(128, 512, 1)   # 基准：窄而浅
model = make(256, 1024, 2) # 目标：宽一倍、深一倍

# 模式 1：常数基准
m_const = mup_lr_multipliers(model, MuPConfig(base_width=128))
print(m_const["blocks.0.attention.w_q.weight"])  # 预期 0.5 = 128/256
print(m_const["blocks.0.feed_forward.w2.weight"])  # 预期 0.125 = 128/1024

# 模式 2：基准模型
m_base = MuPConfig.from_base_model(base)
print(mup_lr_multipliers(base, m_base)["blocks.0.attention.w_q.weight"])  # 预期 1.0
print(mup_lr_multipliers(model, m_base)["blocks.1.feed_forward.w2.weight"])  # 预期 0.5（深层也按角色对齐）
```

2. **需要观察的现象**：常数基准下 `w2`（fan-in=1024）的乘数是 `w_q`（fan-in=256）的 1/4；基准模型模式下，基准模型**所有**参数乘数都是 1.0，而目标模型第 2 层（基准模型里不存在的层）也能查到角色并正确缩放。
3. **预期结果**：与仓库测试 [src/test/optim/mup_test.py:L98-L113](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/optim/mup_test.py#L98-L113)（`test_mup_base_model_multipliers`）的断言一致：基准模型每参数乘数 1.0（embedding 除外，若设了 multiplier）；宽模型矩阵乘数 0.5。也建议跑 `pytest -v src/test/optim/mup_test.py` 对照。
4. 若无法运行，标注「待本地验证」——以上数值断言全部来自该测试文件，方向不会错。

#### 4.2.5 小练习与答案

**练习 1**：`MuPConfig(base_width=128)` 配在 `d_model=128`、`hidden_size=512` 的模型上，`feed_forward.w2` 的学习率会被缩放吗？

> **答案**：会，乘数 `128/512 = 0.25`。`base_width` 是「矩阵的基准 fan-in」，不是「模型宽度达到 128 就全不缩放」——`MuPConfig` 的 docstring 明确写了「Even in a model of this width, matrices whose fan-in differs from it get other learning rates」。想让基准宽度的模型整体拿原始 lr，要用 `from_base_model`。

**练习 2**：`embedding_lr_multiplier` 为什么是独立字段，而不是像矩阵那样按 fan-in 缩放？

> **答案**：embedding 的输入是 one-hot 索引，宽度（`d_model`）增长时它的「输入维度」——词表大小——并不变，所以 muP 理论下它天然不需要随宽度缩放；但实践中常希望对它用一个与宽度无关的手动乘数（例如调大或调小 embedding 的有效步长），故暴露为独立字段。

**练习 3**：为什么 `mup_lr_multipliers` 只对「init 不是 nanochat」发警告而不是报错？

> **答案**：这是宽松契约——muP 是学习率规则，硬前提是「谱条件初始化」与之配套才能保证尺度推导成立，但代码无法断定用户的意图（比如只是想借用逐矩阵缩放），所以用 `log_once` 警告提示。测试 `test_mup_warns_without_nanochat_init` 锁定了这条警告的存在。

### 4.3 接入优化器：按学习率乘数切分参数组

#### 4.3.1 概念说明

PyTorch 优化器只能**按参数组**设置超参，而 muP 给出的是**逐参数**的学习率。把逐参数规则落到参数组世界的方法只有一个：**把参数按「乘数是否相同」切桶**，同桶共组、每组写上 `lr = 基准 lr × 乘数`。这就是 `OptimConfig.mup` 字段在 `build_groups()` 里的工作。

三个值得注意的设计点：

1. **与 `group_overrides` 组合而非互斥**：先用通配符把特殊参数（如 embedding）拉进独立组并设置该组自己的 lr/weight_decay，muP 再在每个组内部按乘数细分。组的基准值优先取「组自己设置的值」——`OptimGroupOverride` 里给 `w2` 设了 `lr=4e-3`，它组内所有参数的缩放就基于 4e-3。
2. **记录 `lr_multiplier` 字段**：每个切出来的组都会带一个 `lr_multiplier` 键，作用有三：可观测性（日志里直接看到缩放比例）、与调度器协作的正确性验证（见下）、以及 `scale_weight_decay` 的除法依据。
3. **与调度器天然兼容**：u5-l2 讲过，调度器以每组的 `initial_lr` 为基准重算学习率；`build()` 会把每组（已被 muP 缩放的）lr 写进该组的 `initial_lr`，于是 warmup/余弦衰减全程**组间比例恒等于乘数比例**。测试 `test_mup_scheduler_keeps_ratios` 断言了每组 `lr == scheduler.get_lr(...) × group["lr_multiplier"]`。

反例是矩阵感知优化器（Muon/Dion 的 `MatrixAwareOptimConfig`）：它们自己按参数维度分组、有专属的构建流程，与 muP/CompletedP 的组切分机制冲突，因此 `build()` 直接拒绝 `mup is not None`。

#### 4.3.2 核心流程

`AdamWConfig(..., mup=MuPConfig(...)).build(model)` 的完整链路：

```
build_groups(model)
 ├─ 1. named_parameters()：requires_grad 的进 all_params，冻结的进 frozen_params
 ├─ 2. group_overrides 的 glob 模式逐个展开（strict 模式下空匹配报错）
 ├─ 3. 未被任何 override 覆盖的参数 → 追加一个"默认组"
 ├─ 4. _apply_completedp(...)   # CompletedP 先走（若启用）
 └─ 5. _apply_mup(...)          # muP 后走
      ├─ mup_lr_multipliers(model, self.mup)      # 逐参数乘数
      └─ split_groups_by_lr_multiplier(...)
           ├─ split_groups_by_multipliers：组内按乘数元组分桶
           │    每桶：opts["lr"] = 基准 lr × 乘数；opts["lr_multiplier"] = 乘数
           └─ scale_weight_decay=True 时：opts["weight_decay"] /= 乘数
 → [{"params": [...], **opts}, ...] 交给优化器构造函数
build() 收尾：每组 setdefault("initial_lr", 组 lr)，钉进 fixed_fields
```

`split_groups_by_multipliers` 是通用引擎（CompletedP 复用它缩放 lr/eps/wd/betas 多个选项），muP 只缩放 `lr` 一个选项，把乘数表包装成 `{"lr": multiplier}` 传进去。

#### 4.3.3 源码精读

`OptimConfig.mup` 字段，[src/olmo_core/optim/config.py:L88-L92](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/config.py#L88-L92) 这段声明了可选的 `mup` 字段：设为 `None` 即完全关闭（零开销），设上之后「每个参数组（包括 group_overrides 产生的）都会按学习率乘数再切分」：

```python
mup: Optional[MuPConfig] = None
"""
Scale each parameter's learning rate following muP. Every parameter group, including the
ones from :data:`group_overrides`, is split by learning-rate multiplier.
"""
```

接入点，[src/olmo_core/optim/config.py:L188-L206](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/config.py#L188-L206) 这段是 `build_groups()` 的后半：glob 展开、默认组补齐之后，依次应用 CompletedP 与 muP，最后才把组转成优化器需要的字典列表。注意 `_apply_mup` 在 L200 被调用，且它内部在 `mup is None` 时原样返回组、在优化器没有 `lr` 字段时报错：

```python
group_overrides = self._apply_completedp(group_overrides, model)
group_overrides = self._apply_mup(group_overrides, model)

return [
    {"params": [all_params[param_name] for param_name in go.params], **go.opts}
    for go in group_overrides
    if len(go.params) > 0
]
```

`_apply_mup`，[src/olmo_core/optim/config.py:L123-L136](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/config.py#L123-L136) 这段把乘数计算与切分组装起来；`lr` 与 `weight_decay` 从优化器配置自身读取（这就是「学习率在 build 时读取，而不是在创建配置时」的原因）：

```python
return split_groups_by_lr_multiplier(
    group_overrides,
    mup_lr_multipliers(model, self.mup),
    self.mup,
    lr=getattr(self, LR_FIELD),
    weight_decay=getattr(self, "weight_decay", None),
)
```

通用切桶引擎，[src/olmo_core/optim/mup.py:L186-L207](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/mup.py#L186-L207) 这段按「乘数元组」把组内参数分桶，并为每个桶写入 `选项 = 基准值 × 乘数` 和 `选项_multiplier = 乘数`；基准值优先取组自己的 opts，其次取优化器的——这正是「与 group_overrides 组合」的实现：

```python
names_by_multipliers.setdefault(tuple(multipliers[name].items()), []).append(name)
...
base_value = group.opts.get(option, base_values.get(option))
opts[option] = base_value * multiplier
opts[f"{option}_multiplier"] = multiplier
```

weight decay 缩放与 lr 包装，[src/olmo_core/optim/mup.py:L235-L249](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/mup.py#L235-L249) 这段把逐参数乘数包装成 `{"lr": μ}` 交给通用引擎，随后按需把每组的 weight_decay 除以 `lr_multiplier`，使 `lr × weight_decay` 保持在基准值：

```python
split = split_groups_by_multipliers(
    groups,
    {name: {"lr": multiplier} for name, multiplier in multipliers.items()},
    {"lr": lr},
    parameterization="muP",
)
if config.scale_weight_decay:
    for group in split:
        ...
        group.opts["weight_decay"] = group_weight_decay / group.opts[LR_MULTIPLIER_FIELD]
```

`initial_lr` 的钉入，[src/olmo_core/optim/config.py:L236-L250](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/config.py#L236-L250) 这段在优化器构造完成后给每组写 `lr` 与 `initial_lr`——这里读到的 `group[LR_FIELD]` 已经是 muP 缩放后的值，所以调度器的基准也自动按比例缩放（u5-l2 讲过 `initial_lr` 被钉进 `fixed_fields`，加载 checkpoint 不会被旧值污染）。

矩阵感知优化器的拒绝，[src/olmo_core/optim/config.py:L394-L397](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/config.py#L394-L397) 这段在 `MatrixAwareOptimConfig.build()` 开头就拦下 `mup is not None` 的配置并报错，原因见上文设计点。

#### 4.3.4 代码实践

**实践目标**：亲手 build 一个带 muP 的 AdamW，看清参数组如何被切分、如何与 group_overrides 组合。

1. **操作步骤**（示例代码）：

```python
import torch
from olmo_core.nn.feed_forward import FeedForwardConfig
from olmo_core.nn.transformer import InitMethod, TransformerConfig
from olmo_core.optim import AdamWConfig, MuPConfig, OptimGroupOverride

model = TransformerConfig.llama_like(
    d_model=128, vocab_size=256, n_layers=2, n_heads=2,
    feed_forward=FeedForwardConfig(hidden_size=512, bias=False),
    init_method=InitMethod.nanochat,
).build(init_device="cpu")

optim = AdamWConfig(
    lr=1e-3, weight_decay=0.1,
    mup=MuPConfig(base_width=128),
    group_overrides=[
        OptimGroupOverride(params=["embeddings.weight"], opts={"weight_decay": 0.0}),
        OptimGroupOverride(params=["*.w2.weight"], opts={"lr": 4e-3}),
    ],
).build(model)

for g in optim.param_groups:
    names = [n for n, p in model.named_parameters()
             if any(p is q for q in g["params"])]
    print(f"lr={g['lr']:.4g}  lr_multiplier={g['lr_multiplier']:.4g}  "
          f"wd={g['weight_decay']}  params={names}")
```

2. **需要观察的现象**：
   - `w2` 组的 `lr = 4e-3 × 128/512 = 1e-3`——组自己的 lr 是组内缩放的基准；
   - `embeddings` 组 `weight_decay=0.0` 且乘数为 `embedding_lr_multiplier`（默认 1.0）；
   - `w1`/`w3` 等 fan-in=128 的矩阵留在默认组，`lr = 1e-3 × 1.0`；
   - 每组都有 `lr_multiplier` 与 `initial_lr` 键。
3. **预期结果**：与 [src/test/optim/mup_test.py:L150-L170](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/optim/mup_test.py#L150-L170)（`test_mup_composes_with_group_overrides`）的断言一致（该测试用的 hidden=512、base=64，注意换算比例）。可再跑 `pytest -v src/test/optim/mup_test.py -k "param_groups or composes"` 逐条对照。
4. 数值细节若与你本地输出不同请以本地为准（不同 `hidden_size_multiple_of` 取整会改变 fan-in），比例关系不变；否则标注「待本地验证」。

#### 4.3.5 小练习与答案

**练习 1**：muP 切组发生在 `group_overrides` 展开之前还是之后？这带来什么语义？

> **答案**：之后（`build_groups()` 里 L188-L200 的顺序：glob 展开 → 默认组 → CompletedP → muP）。语义是「组内再细分」：override 组自己的 opts（如 `lr=4e-3`）成为该组的基准值，muP 在其上按乘数缩放并按乘数继续切桶；其他组选项（如 `betas`）原样保留。

**练习 2**：为什么 `scale_weight_decay` 要除以乘数，而不是保持不变或跟着乘？

> **答案**：AdamW 解耦衰减每步执行 `p ← p·(1 − lr·wd)`，有效衰减率是 `lr·wd` 的乘积。muP 已把该组 lr 乘了 μ，若 wd 不动，有效衰减率也被乘了 μ；若跟着乘则膨胀 μ²。除以 μ 才能让 `lr·wd` 恒等于基准值 `lr_base·wd_base`。测试 `test_mup_weight_decay`（[src/test/optim/mup_test.py:L173-L189](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/optim/mup_test.py#L173-L189)）断言了 `lr × weight_decay ≈ 1e-3 × 0.1`。

**练习 3**：`MuonConfig(mup=MuPConfig(base_width=128)).build(model)` 会发生什么？为什么这样设计？

> **答案**：抛 `OLMoConfigurationError`，报错文案含「not supported for MuonConfig」（[src/olmo_core/optim/config.py:L394-L397](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/config.py#L394-L397)，u5-l1 讲过矩阵感知优化器不支持手动分组与 muP/CompletedP）。矩阵感知优化器（Muon/Dion）有自己的参数分组体系与更新规则，muP 的「Adam 每坐标 ±lr」推导前提对它们不成立。

### 4.4 InitMethod.nanochat：谱条件初始化

#### 4.4.1 概念说明

`InitMethod.nanochat` 是与 muP 配套的初始化方法，其名来自 [karpathy/nanochat](https://github.com/karpathy/nanochat) 项目在 2026 年 1 月前使用的初始化；nanochat 后来换成了「uniform `1/√d_model` + 调好的常数」，而 OLMo-core 保留了**谱版本**（枚举 docstring 里记录了这段渊源）。它的规则只有一条公式，作用于每个权重矩阵：

\[ \text{std} \;=\; \frac{1}{\sqrt{\text{fan\_in}}} \cdot \min\!\left(1,\ \sqrt{\frac{\text{fan\_out}}{\text{fan\_in}}}\right) \]

- 基础项 \( 1/\sqrt{\text{fan\_in}} \)：正交谱半径（谱条件的核心），隐藏层矩阵的每行像随机正交矩阵的一行一样「不放大也不缩小」信号。
- 修正项 \( \min(1, \sqrt{\text{fan\_out}/\text{fan\_in}}) \)：fan_out > fan_in 的「放大型」投影（如 `w_q` 把 d_model 投到 `n_heads·head_dim`）需要更大的方差才能在**宽度增长时**保持残差流尺度稳定——注意 `min(1, ...)` 保证修正只放大、不缩小。

与 u3-l6 已学的其他五种方法对比，nanochat 的鲜明差异是：**忽略 `init_std` / `embedding_init_std`**（尺度完全由公式决定）、**无深度缩放**（不像 `llama`/`llama_depth` 给输出侧乘 \( 1/\sqrt{2N} \)）、**embedding 用 std=1.0 的正态分布**（正常 `normal_` 的默认 std，不再用 0.02）、**输出投影与 LM head 不置零**。理论根据：muP 的宽度稳定化靠的是「每个矩阵都满足谱条件」，统一的 0.02 或深度缩放反而会破坏宽度无关性。

它覆盖 attention（含 KDA、GatedDeltaNet 循环混合器）、稠密前馈、MoE v1、OLMoDDP 的 MoE-v2 融合块、深度卷积（\( \text{std} = 1/\sqrt{\text{kernel\_size}} \)，即把 kernel 视为方阵）；唯一的硬性不兼容是 normalized transformer——它会在初始化后把每个矩阵归一化，谱条件 std 无从谈起（枚举 docstring 明确拒绝）。

#### 4.4.2 核心流程

nanochat 走的是 u3-l6 讲过的分发结构：`Transformer.init_weights()` → `InitMethod.init_attention / init_feed_forward / init_feed_forward_moe / init_moe_v2`，每个方法内部都有一个 nanochat 早返回分支。各组件的落点：

| 组件 | 规则 |
| --- | --- |
| attention 的 `w_q/w_k/w_v/w_g/w_out` | `init_linear_nanochat`：按各自 `in_features/out_features` 算 std，截断正态采样（±3σ） |
| attention `sinks`（注意力汇） | 正态采样，std 取 `w_out` 的 nanochat_std |
| 稠密前馈 `w1/w2/w3` | 各自按逻辑 fan-in/fan-out 算 std；`w2` 的 fan-in 是 hidden_size |
| 融合线性层（如 FusedAttentionV2 的 `w_qkv`） | `init_fused_linear_nanochat`：按融合的每个投影**切块**分别算 std，否则融合尺寸会污染公式 |
| MoE v1：router / 专家 w1-w3 / latent 投影 | router 用 `nanochat_std(d_model, num_experts)`；专家与 latent 投影按各自维度 |
| MoE v2（OLMoDDP 块）：融合 `w_up_gate` | gate 与 up 各贡献 `hidden_size` 个输出，std 按 `nanochat_std(d_model, hidden_size)` 计 |
| 深度卷积 | `fan_in = fan_out = kernel_size` → std = 1/√kernel_size |
| embedding（含 SplitVocabEmbedding 的扩展行） | 正态分布，std = 1.0 |
| bias / norm 增益 | 与其他方法一致：bias 置零、norm 增益走各组件默认 |

#### 4.4.3 源码精读

公式本体，[src/olmo_core/nn/transformer/init.py:L58-L68](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/init.py#L58-L68) 这段就是谱条件公式的全部——一个纯函数，fan-in/fan-out 两个参数，返回 `1/√fan_in · min(1, √(fan_out/fan_in))`：

```python
def nanochat_std(fan_in: int, fan_out: int) -> float:
    return fan_in**-0.5 * min(1.0, (fan_out / fan_in) ** 0.5)
```

普通矩阵与深度卷积，[src/olmo_core/nn/transformer/init.py:L71-L91](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/init.py#L71-L91) 这段把 std 换算好之后委托给 `init_linear` 做截断正态采样；深度卷积把 kernel 视为方阵（每个通道只与自己卷积，fan-in 就是抽头数），非深度卷积直接拒绝：

```python
if isinstance(m, nn.Conv1d):
    if not (m.groups == m.in_channels == m.out_channels):
        raise NotImplementedError(...)
    std = nanochat_std(m.kernel_size[0], m.kernel_size[0])
else:
    std = nanochat_std(m.in_features, m.out_features)
```

融合矩阵的切块初始化，[src/olmo_core/nn/transformer/init.py:L94-L120](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/init.py#L94-L120) 这段对融合层按输出维切块、每块单独算 std 并校验切块尺寸之和等于输出维——Q、K、V 是三个逻辑投影，必须各按各的 fan-out 初始化，整体一个 std 会破坏谱条件。

枚举成员与完整 docstring，[src/olmo_core/nn/transformer/init.py:L156-L171](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/init.py#L156-L171) 这段是 nanochat 的权威说明：出处（nanochat 到 2026 年 1 月的版本）、公式、与后续版本的差别（保留谱版本、不置零输出投影）、忽略 `init_std`、normalized transformer 不支持。

稠密前馈的 nanochat 分支，[src/olmo_core/nn/transformer/init.py:L266-L269](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/init.py#L266-L269) 这段让 SwiGLU 的三个投影各按自己的维度走 `init_linear_nanochat`，然后提前 return，跳过后面所有「深度缩放」逻辑：

```python
if self == InitMethod.nanochat:
    for w in (m.w1, m.w3, m.w2):
        init_linear_nanochat(w, generator=generator)
    return
```

注意力的 nanochat 分支，[src/olmo_core/nn/attention/__init__.py:L1262-L1273](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/attention/__init__.py#L1262-L1273) 这段在 `init_weights()` 里对 Q/K/V/门控/输出投影逐一做 nanochat 初始化并 return，`sinks` 用 `w_out` 的 std 走正态——这就是 u3-l6 说的「各组件自行解释 InitMethod」在注意力侧的落点：

```python
if init_method == InitMethod.nanochat:
    for w in (self.w_q, self.w_k, self.w_v, self.w_g, self.w_out):
        if w is not None:
            init_linear_nanochat(w, generator=generator)
```

MoE v2 融合块的 nanochat 分支，[src/olmo_core/nn/transformer/init.py:L459-L470](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/init.py#L459-L470) 这段处理 OLMoDDP MoE-v2 块的融合权重：`w_up_gate` 融合了 gate 与 up 两个投影、各含 `hidden_size` 个输出，因此 std 按 `nanochat_std(d_model, hidden_size)` 计算（不乘 2）；专家并行分片的权重用独立的 `ep_generator` 保证各分片初始化一致（u3-l6 讲过这一机制）。

一个优雅的对应关系：**初始化与学习率用的是同一张 fan-in 表**。`named_param_shapes` 读出的 `ParamShape(fan_in, fan_out)` 既是 nanochat 初始化 std 的输入，也是 muP 学习率乘数的分母——测试 `_assert_matrices_match_nanochat_init`（[src/test/nn/transformer/mup_test.py:L254-L263](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/transformer/mup_test.py#L254-L263)）正是用这一点做回归：初始化后逐矩阵实测 std，断言 `|实际 − nanochat_std(fan_in, fan_out)| ≤ 15%`。初始化、参数分类、学习率三处共享同一份逻辑形状，这是本套设计里最值得学习的工程决策。

#### 4.4.4 代码实践

**实践目标**：验证 nanochat 初始化确实让每个矩阵的经验标准差等于公式值。

1. **操作步骤**（示例代码）：

```python
import torch
from olmo_core.nn.transformer import InitMethod, TransformerConfig
from olmo_core.nn.transformer.init import nanochat_std
from olmo_core.nn.transformer.mup import named_param_shapes

model = TransformerConfig.olmo2_14M(
    vocab_size=256, init_method=InitMethod.nanochat,
).build(init_device="cpu")
model.init_weights(device=torch.device("cpu"))

for name, shape in named_param_shapes(model).items():
    if str(shape.kind) != "matrix":
        continue
    p = dict(model.named_parameters())[name]
    expected = nanochat_std(shape.fan_in, shape.fan_out)
    actual = p.float().std().item()
    print(f"{name:45s} std={actual:.4f}  expected={expected:.4f}")
```

2. **需要观察的现象**：每行 `std` 与 `expected` 相差在 ~15% 以内（样本噪声）；embedding 的 std 接近 1.0；`w2` 类参数的 std 明显小于 `w1` 类（fan-in 是 hidden_size）。
3. **预期结果**：这正是仓库测试 [src/test/nn/transformer/mup_test.py:L266-L276](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/transformer/mup_test.py#L266-L276)（`test_param_shapes_match_nanochat_init_dense/moe`，含 MoE 与 latent 变体）的断言逻辑，可用 `pytest -v "src/test/nn/transformer/mup_test.py" -k nanochat_init` 对照。
4. 若本地未跑，标注「待本地验证」（断言逻辑直接抄自上述测试）。

#### 4.4.5 小练习与答案

**练习 1**：`w_q` 把 `d_model` 投到 `n_heads·head_dim`。若固定 head_dim、让宽度增长时 `n_heads` 变多，nanochat 给 `w_q` 的 std 会怎样变化？

> **答案**：fan_out 与 fan_in 同比例增长，`√(fan_out/fan_in)` 恒为 1，std 恒为 \( 1/\sqrt{d_{\text{model}}} \)。这是「head_dim 固定、头数随宽度增长」这一常见设计（coord_check 示例也如此）下谱条件自然成立的表现。

**练习 2**：融合的 `w_qkv` 为什么不能整体用一个 std？

> **答案**：`w_qkv` 融合了三个 fan-out 各异的逻辑投影（GQA 下 K/V 的 fan-out 只有 `n_kv_heads·head_dim`）。若按总输出维算一个 std，K/V 投影的行数被当作 fan-out 拉大，违反谱条件；`init_fused_linear_nanochat` 按每个投影切块、各按各的 fan-out 算 std（[src/olmo_core/nn/transformer/init.py:L111-L118](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/init.py#L111-L118)）。

**练习 3**：muP 学习率规则是在什么初始化下推导的？如果用 `InitMethod.normal`（std=0.02）配 `MuPConfig` 会怎样？

> **答案**：谱条件初始化（每个隐藏矩阵谱半径约 1）。用 std=0.02 时矩阵「自然尺度」不再随宽度正确变化，muP 的更新量推导前提被破坏——激活的变化尺度仍会随宽度漂移。所以 `mup_lr_multipliers` 检测到非 nanochat 初始化会发警告（L122-L136），coord_check 示例也只在 muP 那一组同时开启 nanochat + `MuPConfig`。

## 5. 综合实践

把本讲四个模块串成一条线：**给一个 olmo2 小模型完整开启 muP 训练配置，验证学习率乘数的每一条规则，再用基准模型模式对照，最后读懂坐标检查**。

**任务**：把下面的脚本存为 `mup_practice.py`（示例代码），逐步运行并核对每个断言。

```python
import torch
from olmo_core.nn.feed_forward import FeedForwardConfig
from olmo_core.nn.transformer import InitMethod, TransformerConfig
from olmo_core.nn.transformer.mup import named_param_shapes, ParamKind
from olmo_core.optim import AdamWConfig, MuPConfig
from olmo_core.optim.mup import mup_lr_multipliers

# ---------- Part A：base_width 常数基准 + nanochat ----------
D_MODEL = 128  # olmo2_14M 的宽度
model = TransformerConfig.olmo2_14M(
    vocab_size=256, init_method=InitMethod.nanochat,
).build(init_device="cpu")
model.init_weights(device=torch.device("cpu"))  # muP 配套初始化

optim = AdamWConfig(
    lr=1e-3, betas=(0.9, 0.95), weight_decay=0.1,
    mup=MuPConfig(base_width=D_MODEL, embedding_lr_multiplier=1.0),
).build(model)

multipliers = mup_lr_multipliers(model, MuPConfig(base_width=D_MODEL))
assert sum(len(g["params"]) for g in optim.param_groups) == len(list(model.parameters()))

for g in optim.param_groups:  # 打印每个参数组的乘数与 lr
    names = [n for n, p in model.named_parameters() if any(p is q for q in g["params"])]
    print(f"lr={g['lr']:.4g}  lr_multiplier={g['lr_multiplier']:.4g}  n={len(names)}")

# 逐参数验证三条规则
for name, p in model.named_parameters():
    g = next(g for g in optim.param_groups if any(q is p for q in g["params"]))
    shape = named_param_shapes(model)[name]
    if shape.kind == ParamKind.matrix:      # 规则 1：lr ∝ base_width / fan_in
        assert g["lr_multiplier"] == D_MODEL / shape.fan_in, name
    elif shape.kind == ParamKind.embedding:  # 规则 2：embedding 用独立乘数
        assert g["lr_multiplier"] == 1.0, name
    else:                                    # 规则 3：逐元素参数保持原 lr
        assert g["lr_multiplier"] == 1.0 and g["lr"] == 1e-3, name
    assert g["lr"] == 1e-3 * g["lr_multiplier"], name

# ---------- Part B：from_base_model 基准模型模式 ----------
def make(d_model, hidden, n_layers):
    return TransformerConfig.llama_like(
        d_model=d_model, vocab_size=256, n_layers=n_layers, n_heads=d_model // 64,
        feed_forward=FeedForwardConfig(hidden_size=hidden, bias=False),
        init_method=InitMethod.nanochat,
    ).build(init_device="cpu")

base = make(128, 512, 2)                     # 基准：宽 128
mup = MuPConfig.from_base_model(base)        # 逐角色记录基准 fan-in

base_optim = AdamWConfig(lr=1e-3, mup=mup).build(base)
for g in base_optim.param_groups:            # 基准模型：每个参数的 lr 恰为原始 lr
    assert g["lr"] == 1e-3 and g["lr_multiplier"] == 1.0

wide = make(256, 1024, 4)                     # 目标：宽一倍、深一倍
wide_optim = AdamWConfig(lr=1e-3, mup=mup).build(wide)
for name, p in wide.named_parameters():
    g = next(g for g in wide_optim.param_groups if any(q is p for q in g["params"]))
    shape = named_param_shapes(wide)[name]
    if shape.kind == ParamKind.matrix:       # 每个 fan-in 翻倍的矩阵：lr 减半
        assert g["lr_multiplier"] == 0.5, name
print("All assertions passed.")
```

**观察与预期**：

- Part A 中你应看到 2~3 个参数组：fan-in 等于 `d_model` 的矩阵（`w_q/w_k/w_v/w_out`、`w1/w3`、`lm_head.w_out`）乘数为 1.0；fan-in 为前馈 hidden_size 的 `w2` 乘数小于 1（hidden_size 由 `llama_like` 的 `8/3·d_model` 取整到 256 的倍数而来，具体值待本地验证）；全部 norm 增益与逐元素参数留在原 lr 组。断言逻辑与 [src/test/optim/mup_test.py:L132-L147](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/optim/mup_test.py#L132-L147)（`test_mup_param_groups`）一致。
- Part B 复刻 [src/test/optim/mup_test.py:L116-L123](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/optim/mup_test.py#L116-L123)（基准模型恰好原始 lr）与 [src/test/optim/mup_test.py:L98-L113](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/optim/mup_test.py#L98-L113)（宽深模型按 fan-in 增长缩放，深层靠角色对齐）。
- 最后读一遍坐标检查 [src/examples/mup/coord_check.py:L35-L95](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/examples/mup/coord_check.py#L35-L95)：它在 4 个宽度上各训 10 步，用前向钩子抓取 embedding、中间块输出、logits 三处激活，报告每坐标 RMS 变化量。**它想观察到的是**：`width exponent`（log-log 斜率，[src/examples/mup/coord_check.py:L98-L107](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/examples/mup/coord_check.py#L98-L107)）在 muP 行（`InitMethod.nanochat` + `MuPConfig(base_width=128)`，见 L48 与 L55）约为 **0**，即激活变化量宽度无关；在标准参数化行（std=0.02、单一 lr，L48 的 `InitMethod.normal` 分支）显著 **大于 0**，即最优 lr 随宽度漂移的直接证据。有单 GPU 时运行 `python src/examples/mup/coord_check.py`（默认 `--widths 128 256 512 1024`、`--lr 3e-3`、`--steps 10`）；无 GPU 时试 `--device cpu --widths 128 256 --steps 5`（能否跑通待本地验证，脚本默认面向单 GPU）。

## 6. 本讲小结

- **muP 的核心主张**：按参数在宽度增长时的角色缩放学习率（matrix 按 \( \text{base\_fan\_in}/\text{fan\_in} \)、embedding 用独立乘数、vector 不动），配合谱条件初始化，使每步训练对激活的改动与宽度无关，从而让小模型调好的学习率直接迁移到大模型。
- **参数角色分类是地基**：`named_param_shapes` 从模块属性读逻辑 fan-in/fan-out（正确处理 3-D 专家权重、扁平 router、2-D 逐头增益），未知多维参数 fail-fast；`named_matrix_roles` 用「块种类 + 块内路径」给矩阵起跨尺寸对齐的角色名，深度可变、块种类不可变。
- **两种基准各有场景**：`base_width` 一行配置但基准宽度的模型里 fan-in≠base_width 的矩阵仍被缩放；`MuPConfig.from_base_model` 逐角色记录基准 fan-in，基准模型自身所有参数恰好拿原始 lr，且可以随配置序列化进 checkpoint。
- **接入点在 `OptimConfig.mup`**：`build_groups()` 在 group_overrides 展开与默认组补齐之后按乘数切桶，每组写 `lr = 基准 lr × μ` 并记录 `lr_multiplier`；`scale_weight_decay` 再除以 μ 维持 `lr·wd` 不变；`initial_lr` 钉入机制使比例在调度器全程保持；矩阵感知优化器不支持 muP。
- **`InitMethod.nanochat` 是配套初始化**：每个权重矩阵 std = \( 1/\sqrt{\text{fan\_in}} \cdot \min(1, \sqrt{\text{fan\_out}/\text{fan\_in}}) \)，忽略 `init_std`、无深度缩放、embedding std=1.0；融合矩阵按切块、深度卷积按 kernel、MoE v2 融合 `w_up_gate` 按 hidden_size。
- **一套逻辑形状三处复用**：同一份 `ParamShape` 表既喂给 nanochat 初始化的 std，也当 muP 学习率的分母，坐标检查脚本则给出端到端的「宽度指数 ≈ 0」验证——这是本套功能最值得借鉴的工程一致性。

## 7. 下一步学习建议

1. **下一讲（u10-l8）**：CompletedP 参数化——它在 muP 之上扩展了**深度、批量、训练时长**的缩放规则（`CompletedPConfig` / `CompletedPOptimConfig`），并复用本讲的 `split_groups_by_multipliers` 通用切桶引擎同时缩放 lr、eps、weight_decay 与 betas；还会讲到残差分支的深度缩放如何折进 `LayerNorm.output_scale`。带着「muP 为什么不管深度」这个问题去读会非常有收获。
2. **源码延伸**：`src/examples/mup/hero_lr_check.py` 是 muP 的另一个示例（学习率-宽度关系的 hero 检查），`src/examples/completedp/coord_check.py` 与 `hero_check.py` 是 CompletedP 侧的对应版本，可对照阅读。
3. **测试延伸**：`pytest -v src/test/optim/completedp_test.py` 与 `src/test/nn/transformer/completedp_test.py` 将展示「按乘数切组」引擎如何被第二种参数化复用；`src/test/optim/scheduler_test.py` 里也有 muP 与调度器组合的相关用例。
