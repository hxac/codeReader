# u5-l2 参数分组与权重衰减策略

## 1. 本讲目标

上一讲（u5-l1）我们打开了 OLMo 优化器的黑盒，看到 `Optimizer` 基类的指标收集与梯度裁剪钩子都依赖一个前提：**每个参数组必须携带 `sharded`、`max_grad_norm`、`max_grad_norm_ratio`、`param_names` 四个自定义字段**。当时我们把这个前提"留待本讲展开"——这些字段从哪里来、参数是怎么被分进组的，正是本讲的主题。

学完本讲，你应该能够：

1. 说出 `get_param_groups` 把参数划分为 decay / no-decay 两组的**完整判定规则**，以及这条规则为什么是"看参数名的后缀 + 参数直接父模块的类型"，而不是看什么自定义标记。
2. 掌握 `decay_norm_and_bias` 与 `decay_embeddings` 两个开关的四种组合行为，并能对照官方配置（OLMo2-1B/7B）与 tiny 配置说出它们各自的选择。
3. 澄清一个容易以讹传讹的细节：源码里确实存在 `_is_residual` 标记（在 `ff_out` 上赋值），但**它在当前代码中从未被读取**——本讲会用 grep 证据说明这一点，并借机练习"以源码为准"的阅读方法。
4. 理解优化器 `state_dict` 里参数状态与参数组的对应关系是**位置索引**而非参数名，从而明白 `fix_optim_state_dict` 在恢复旧 checkpoint 时到底修复了什么。

## 2. 前置知识

### 2.1 权重衰减是什么

权重衰减（weight decay）是最常用的正则化手段：每一步优化都把参数往 0 的方向"拉"一小把，抑制参数无限变大，从而限制模型的有效复杂度。衰减强度由超参 \(\lambda\)（配置里的 `weight_decay`）控制。

### 2.2 耦合式 L2 与解耦式衰减

- **耦合式（Adam + L2 正则）**：把 \(\lambda\theta\) 加进梯度再进动量。由于 Adam 的自适应缩放，衰减项会被动量的归一化"稀释"，实际衰减强度随梯度尺度变化，行为难以预测。
- **解耦式（AdamW 式）**：衰减作为独立项直接作用于参数。每步更新可写成：

\[ \theta_t \leftarrow \theta_{t-1}\,(1 - \eta_t\lambda) \;-\; \eta_t \,\frac{\hat{m}_t}{\sqrt{\hat{v}_t}+\epsilon} \]

其中 \(\eta_t\) 是学习率。衰减项实际是给参数乘上系数 \(1-\eta\lambda\)：学习率高的阶段衰减强，学习率衰减到底时衰减也随之减弱——这正是"decoupled"（解耦）的含义。OLMo 的 LionW 与 AdamW 用的都是这种解耦形式（见 4.2.3 的源码）。

### 2.3 为什么有些参数通常不衰减

经验上，三类参数常被排除在衰减之外：

- **bias**：只做平移，不影响方向的缩放；衰减它几乎得不到正则收益，却可能限制表达能力。
- **LayerNorm 的仿射权重**：它直接缩放残差流的幅度，是"每层输出的音量旋钮"；若把它往 0 拉，深层表示会被逐层压瘪。
- **Embedding**：查表更新是稀疏的——一个 batch 只会"摸到"极少几行；解耦衰减却会惩罚**所有行**（包括本步从未被查询的行），等于对未见过的 token 施加持续漂移。

但社区实践并不一致：现代配置常把 norm/bias 也纳入衰减（OLMo2 官方配置就是这样），因为解耦衰减配合暖身后衰减量很小、收益有限却简化了分组。OLMo 把这个选择完全交给配置。

### 2.4 PyTorch 参数组：一组一套超参

`torch.optim.Optimizer` 接受参数组列表 `List[Dict]`，每个组可以携带独立超参（`lr`、`weight_decay` 等），组内缺省的键继承优化器级默认值。两点关键机制：

1. **衰减是按组生效的**：decay 组用 `weight_decay=0.1`，no-decay 组用 `weight_decay=0.0`，两组走同一套 update 公式，只是 \(\lambda\) 不同。
2. **state_dict 按"位置"对应**：`optimizer.state_dict()` 返回的 `state` 的键是参数在其组内的**位置索引**（整数），不是参数名。恢复时按各组内顺序重新对位。因此**参数组的数量、组内参数的顺序都必须稳定**，否则动量（`exp_avg`）会张冠李戴地装到别的参数上。

### 2.5 与前几讲的接口

- u4-l4 中，`clip_grads_and_collect_metrics` 逐参数裁剪时 `zip(group["param_names"], group["params"])`——`param_names` 就是本讲要讲的四个自定义字段之一。
- u5-l1 中，`build_optimizer` 是参数组的唯一生产者，`get_param_groups` 是它的第一步。
- u6（检查点单元）会用到本讲的 `fix_optim_state_dict`：恢复优化器状态前的键名/字段修复。

## 3. 本讲源码地图

| 文件 | 关键位置 | 职责 |
| --- | --- | --- |
| `olmo/optim.py` | `PARAM_GROUP_FIELDS`（L826）、`get_param_groups`（L829-L908）、`fix_optim_state_dict`（L911-L939）、`build_optimizer`（L942-L965） | 分组规则、状态修复、组装入口 |
| `olmo/config.py` | `OptimizerConfig`（L504-L551）、`TrainConfig.max_grad_norm/max_grad_norm_ratio`（L1182-L1190） | 两个开关与裁剪阈值的配置定义 |
| `olmo/model.py` | `transformer` 组装（L1105-L1141）、`OLMoBlock` 的各投影层（L451-L463、L685-L705）、`_is_residual` 赋值（L463）、weight tying 投影（L1455） | 参数的"出生地"：谁拥有哪些参数、类型是什么 |
| `olmo/checkpoint.py` | `load_fsdp_model_and_optim_state`（L150-L216）、`load_fsdp_optim_state`（L219-L243） | `fix_optim_state_dict` 的唯一调用链 |
| `scripts/train.py` | 旧配置迁移（L84-L92） | `no_decay_norm_and_bias` → 新开关的一次性翻译 |
| `tests/grad_norm_test.py` | `_init_torch_optim`（L24-L82） | 复刻分组逻辑的"对照组"测试 |
| `configs/tiny/OLMo-20M.yaml`、`configs/official-1124/OLMo2-7B-stage1.yaml` | optimizer 段 | 开关在真实配置中的取值 |

## 4. 核心概念与源码讲解

### 4.1 模块一：参数分组——get_param_groups 的判定规则

#### 4.1.1 概念说明

`get_param_groups` 是 `build_optimizer` 的第一步：在把模型交给优化器之前，把所有可训练参数分成"要衰减"（decay）与"不衰减"（no-decay）两组，并给每组挂上 OLMo 的四个自定义字段。

它要解决三个问题：

1. **正则的粒度**：不同参数对衰减的敏感度不同（见 2.3），需要按"角色"区别对待。
2. **裁剪的粒度**：u4-l4 讲过梯度裁剪按参数组进行（`max_grad_norm` / `max_grad_norm_ratio` 挂在组上），分组同时就是裁剪的调度单位。
3. **指标的可读性**：`param_names` 让逐参数指标能以参数名（而非匿名索引）出现在 W&B 里。

#### 4.1.2 核心流程

```text
输入: TrainConfig cfg, nn.Module model
1. 准备组默认字段: sharded / max_grad_norm / max_grad_norm_ratio
2. 双层遍历 model.named_modules() × m.named_parameters():
     a. 跳过 requires_grad=False 的参数（冻结参数不进优化器）
     b. 用「父模块名.参数名」重建全限定名 fpn，登记进 all_params
     c. 判定（见下方规则表），加入 decay 或 no_decay 集合
3. 校验: 没有参数同时进两组; 没有参数两组都没进（否则 assert 失败）
4. 两组分别按名字排序，组装成 param_groups:
     - decay 组: 不显式写 weight_decay → 继承优化器级默认 cfg.optimizer.weight_decay
     - no_decay 组: 显式写 weight_decay=0.0
5. 两组都带上 4 个自定义字段，返回
```

判定规则表（对参数的直接父模块 `m` 与参数名 `pn`）：

| 条件 | 落组 |
| --- | --- |
| `pn` 以 `bias` 结尾 | `decay_norm_and_bias=True` → decay；否则 no-decay |
| `pn` 以 `weight` 结尾 且 `m` 是 `nn.Linear` | 恒为 decay |
| `pn` 以 `weight` 结尾 且 `m` 是 `LayerNormBase` / `nn.LayerNorm` | `decay_norm_and_bias=True` → decay；否则 no-decay |
| `pn` 以 `weight` 结尾 且 `m` 是 `nn.Embedding` | `decay_embeddings=True` → decay；否则 no-decay |
| 其他（既非 weight/bias 后缀，又不属于三类模块） | **两组都不进 → 触发完备性断言报错** |

#### 4.1.3 源码精读

先看四个自定义字段的定义（[olmo/optim.py:826](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L826)）：

```python
PARAM_GROUP_FIELDS = ("sharded", "max_grad_norm", "max_grad_norm_ratio", "param_names")
```

这四个字段是 u5-l1 中优化器钩子能工作的前提：`clip_grads_and_collect_metrics` 靠 `param_names` 逐参数记指标，靠 `max_grad_norm`/`max_grad_norm_ratio` 做两种裁剪，靠 `sharded` 判断要不要跨 rank 归约。函数末尾还会校验每组都带齐了这四个键。

然后是组默认值的来源（[olmo/optim.py:833-838](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L833-L838)）：

```python
param_group_defaults = {
    "sharded": isinstance(model, FullyShardedDataParallel),
    "max_grad_norm": cfg.max_grad_norm,
    "max_grad_norm_ratio": cfg.max_grad_norm_ratio,
}
```

`max_grad_norm` 与 `max_grad_norm_ratio` 来自 `TrainConfig` 顶层字段（[olmo/config.py:1182](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1182)、[olmo/config.py:1187-1190](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1187-L1190)）——这正是 u4-l4 里"裁剪阈值写在参数组上"的出处。`sharded` 只看模型是否已被 FSDP 包裹。

核心遍历与判定（[olmo/optim.py:840-871](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L840-L871)）：

```python
for mn, m in model.named_modules():
    for pn, p in m.named_parameters():
        # NOTE: because named_modules and named_parameters are recursive
        # we will see the same tensors p many many times, but doing it this way
        # allows us to know which parent module any tensor p belongs to...
        if not p.requires_grad:
            continue

        fpn = f"{mn}.{pn}" if mn else pn
        all_params[fpn] = p

        if pn.endswith("bias"):
            if cfg.optimizer.decay_norm_and_bias:
                decay.add(fpn)
            else:
                no_decay.add(fpn)
        elif pn.endswith("weight") and isinstance(m, nn.Linear):
            decay.add(fpn)
        elif pn.endswith("weight") and isinstance(m, (LayerNormBase, nn.LayerNorm)):
            if cfg.optimizer.decay_norm_and_bias:
                decay.add(fpn)
            else:
                no_decay.add(fpn)
        elif pn.endswith("weight") and isinstance(m, nn.Embedding):
            if cfg.optimizer.decay_embeddings:
                decay.add(fpn)
            else:
                no_decay.add(fpn)
```

这里有三个值得停留的细节：

1. **同一个张量会被访问很多次**。`named_modules()` 和 `named_parameters()` 都是递归的：张量 `transformer.wte.weight` 会在 `(m=根模块, pn="transformer.wte.weight")`、`(m="transformer", pn="wte.weight")`、`(m="transformer.wte", pn="weight")` 三次访问中出现，且三次重建出的全限定名一致。这是刻意设计——只为能拿到"参数的直接父模块"做类型判定。
2. **判定看的是"参数直接挂在哪种模块下"**。比如同为 `weight`，挂在 `nn.Linear` 下恒衰减；挂在归一化层或 Embedding 下则由开关决定。bias 规则不查模块类型，只认名字后缀。
3. **`requires_grad=False` 的参数直接跳过**，连 `all_params` 都不进——冻结参数完全不进优化器。

接着是两道防御性断言（[olmo/optim.py:873-879](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L873-L879)）：

```python
inter_params = decay & no_decay
union_params = decay | no_decay
assert len(inter_params) == 0, f"parameters {inter_params} made it into both decay/no_decay sets!"
assert (
    len(all_params.keys() - union_params) == 0
), f"parameters {all_params.keys() - union_params} were not separated into either decay/no_decay set!"
```

完备性断言是二次开发时的暗坑：若你给模型加一个参数名叫 `gamma` 的自定义模块（既不是 `weight`/`bias` 后缀，模块也不属于三类），`get_param_groups` 会在这里直接崩溃。**新增参数要么叫 `weight`/`bias`，要么把 `nn.Linear`/`LayerNormBase`/`nn.Embedding` 作为父模块**（这也是 u8-l4 扩展实战的注意点）。

最后是组装（[olmo/optim.py:881-901](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L881-L901)）：

```python
decay_sorted = sorted(list(decay))
no_decay_sorted = sorted(list(no_decay))
param_groups = []
if len(decay_sorted) > 0:
    param_groups.append(
        {"params": [all_params[pn] for pn in decay_sorted], "param_names": decay_sorted, **param_group_defaults}
    )
if len(no_decay_sorted) > 0:
    param_groups.append(
        {
            "params": [all_params[pn] for pn in no_decay_sorted],
            "param_names": no_decay_sorted,
            "weight_decay": 0.0,
            **param_group_defaults,
        }
    )
```

三个要点：

- **排序**（`sorted`）保证组内顺序由参数名字典序唯一决定。源码在 [olmo/optim.py:63-67](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L63-L67) 的注释里明确假设"各 rank 上参数组的顺序一致"，排序正是这个假设的兑现方式——同时也是 4.3 节状态按位置对位能成立的前提。
- **decay 组不显式写 `weight_decay`**，因此继承 `build_optimizer` 传入的优化器级默认值 `cfg.optimizer.weight_decay`（[olmo/optim.py:942-965](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L942-L965) 里 LionW/AdamW 构造函数的 `weight_decay=cfg.optimizer.weight_decay`）；**no-decay 组显式写 0.0 覆盖默认**。注意这意味着"no-decay 组永远排第二"（若存在）——4.3 节的 `fix_optim_state_dict` 就依赖这一约定。
- **两组都可能为空**：`if len(...) > 0` 的守卫意味着极端配置下可能只产出 1 个组（4.2.4 的实践会亲眼看到）。

组装完成后逐组校验四个自定义字段齐全（[olmo/optim.py:903-906](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L903-L906)），然后返回。`build_optimizer` 拿到分组后打印 `Constructing optimizer with {len(param_groups)} param groups` 日志并分发到 LionW/AdamW。

顺带一提，[tests/grad_norm_test.py:24-82](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/grad_norm_test.py#L24-L82) 的 `_init_torch_optim` 把这套判定逻辑**原样复刻**了一遍去构造原生 `torch.optim.AdamW`，专门用来对拍 OLMo 优化器与原生优化器的数值一致性——这是检验你对分组规则理解是否到位的绝佳参照（它的 docstring 明确写着 "This matches the decay/no-decay param group split without the gradient clipping"）。

#### 4.1.4 代码实践：打印两组参数清单

**实践目标**：亲手构建一个小 OLMo 模型，用 `get_param_groups` 打印 decay 与 no-decay 两组的参数全名，验证 LayerNorm 权重、bias、嵌入各自落进了你配置所指定的组。

**操作步骤**（以下为示例代码，非仓库原有文件）：

```python
# audit_param_groups.py —— 示例代码
from olmo.config import ModelConfig, OptimizerConfig, TrainConfig
from olmo.model import OLMo
from olmo.optim import get_param_groups

model_cfg = ModelConfig(
    d_model=64,
    n_heads=4,
    n_layers=2,
    mlp_ratio=4,
    vocab_size=256,
    embedding_size=256,
    max_sequence_length=64,
    rope=True,            # 用 RoPE，避免产生 wpe，清单更聚焦
    weight_tying=False,   # 关闭权重绑定，让顶层多出 transformer.ff_out 可观察
    include_bias=True,    # 保留全部 bias，观察 bias 的分组
    init_device="cpu",
)

cfg = TrainConfig(
    model=model_cfg,
    optimizer=OptimizerConfig(decay_norm_and_bias=False, decay_embeddings=False),
)

model = OLMo(model_cfg)
groups = get_param_groups(cfg, model)

print(f"参数组数量: {len(groups)}")
for i, g in enumerate(groups):
    # decay 组不显式带 weight_decay 键，会继承优化器级默认（cfg.optimizer.weight_decay）
    wd = g.get("weight_decay", "继承优化器级默认")
    print(f"\n-- 组 {i}（weight_decay={wd}，共 {len(g['param_names'])} 个参数）--")
    for name in g["param_names"]:
        print("   ", name)
```

运行：`python audit_param_groups.py`

**需要观察的现象**：

1. 打印出 `参数组数量: 2`。
2. 组 0（decay）应恰好是 9 个 `nn.Linear` 的权重：`transformer.blocks.0.att_proj.weight`、`transformer.blocks.0.attn_out.weight`、`transformer.blocks.0.ff_proj.weight`、`transformer.blocks.0.ff_out.weight`、`transformer.blocks.1.*.weight`（4 个）、`transformer.ff_out.weight`。
3. 组 1（no-decay，`weight_decay=0.0`）应包含：全部 20 个 bias 与归一化权重（`*.attn_norm.weight/bias`、`*.ff_norm.weight/bias`、`transformer.ln_f.weight/bias`、各 Linear 的 `.bias`）以及 `transformer.wte.weight`。
4. 组 0 的 `weight_decay` 显示"继承优化器级默认"（组字典里没有这个键），组 1 显式为 `0.0`——对应 4.1.3 讲的组装细节。

**预期结果**：decay 组 9 个参数、no-decay 组 20 个参数，两组之并恰好等于 `len(list(model.parameters()))`（29 个）。你可以用 `assert sum(len(g["param_names"]) for g in groups) == len(list(model.parameters()))` 自检。

#### 4.1.5 小练习与答案

**练习 1**：如果模型的某个新参数不叫 `weight` 也不叫 `bias`（例如自定义缩放因子 `gamma`），`get_param_groups` 会发生什么？

**答案**：该参数既不匹配任何判定分支，进不了 `decay` 也进不了 `no_decay` 集合，随后被完备性断言（[olmo/optim.py:877-879](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L877-L879)）拦下，抛出 `AssertionError: parameters {...} were not separated into either decay/no_decay set!`。自定义组件的参数必须命名为 `weight`/`bias`，或直接挂在 `nn.Linear`/`LayerNormBase`/`nn.Embedding` 之下。

**练习 2**：为什么组装时对两组参数名做 `sorted()`？不排序会出什么问题？

**答案**：其一，[olmo/optim.py:63-67](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L63-L67) 的注释假设分布式训练中"各 rank 参数组及组内顺序一致"（`named_modules()` 的遍历顺序虽然稳定，但排序让这一保证不依赖任何实现细节）；其二，优化器 `state_dict` 的状态键是组内位置索引（见 2.4），排序保证跨重启/跨 checkpoint 恢复时状态能按位置正确对位。

**练习 3**：`get_param_groups` 的第一个参数为什么必须是 `TrainConfig` 而不是 `OptimizerConfig`？

**答案**：因为组默认值需要 `TrainConfig` 顶层的 `max_grad_norm` / `max_grad_norm_ratio`（[olmo/config.py:1182](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1182)、[olmo/config.py:1187-1190](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1187-L1190)），同时又要读 `cfg.optimizer.decay_norm_and_bias` / `decay_embeddings`——所以裁剪配置和衰减配置在不同层级，一并经 `TrainConfig` 传入。这也是 u1-l5 "读配置就是沿 cfg.xxx 找消费点"方法的又一例。

### 4.2 模块二：权重衰减——两个开关的组合与 `_is_residual` 的真实角色

#### 4.2.1 概念说明

`decay_norm_and_bias` 与 `decay_embeddings` 是 `OptimizerConfig` 上的两个布尔开关（[olmo/config.py:522-523](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L522-L523)），默认都为 `False`：

```python
decay_norm_and_bias: bool = False
decay_embeddings: bool = False
```

- `decay_norm_and_bias`：归一化层的权重与**所有** bias 是否参与衰减。
- `decay_embeddings`：Embedding 权重是否参与衰减。

注意它们**不影响衰减强度**（强度由 `weight_decay` 决定，[olmo/config.py:508](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L508)，默认 `0.01`），只决定"谁参与"。

**关于 `_is_residual` 的澄清（本讲最重要的方法论一课）**：不少资料（包括本讲义的最初规划）会说 OLMo "依据模块上的 `_is_residual` 标记分组"。翻源码你会发现：`_is_residual` 确实存在，但它在整个仓库的 Python 代码中**只在 `ff_out` 上被赋值过一次，从未被任何代码读取**。用：

```bash
grep -rn "_is_residual" --include="*.py" .
```

全仓库只命中一处——[olmo/model.py:463](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L463)：

```python
self.ff_out._is_residual = True  # type: ignore
```

所以**当前版本的分组完全由 4.1 的"名字后缀 + 模块类型"规则决定，`_is_residual` 标记不参与任何逻辑**，它更像从相关代码谱系沿袭下来的一个"惰性"注记。它的语义倒是可以从上下文读出来：`ff_out` 是把 FFN 结果直接写回残差流的投影（`attn_out` 同理，见 [olmo/model.py:451-463](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L451-L463)），初始化时它和 `attn_out` 一起享受按层深缩小的特殊尺度（[olmo/model.py:483-506](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L483-L506) 里 `mitchell`/`full_megatron` 两种 init 下二者的 std 单独计算）——"直接注入残差流的投影需要特殊对待"这一语义是真实存在的，只是实现落在了初始化而非参数分组上。至于该标记在早期版本或其他分支中是否曾被消费，本讲不妄断（待确认）。**教训：讲义规格、README 甚至注释都可能过时或以讹传讹，唯一可信的是当前 HEAD 的源码本身。**

#### 4.2.2 核心流程

两个开关的组合矩阵（对可训练参数的最终落组）：

| decay_norm_and_bias | decay_embeddings | `nn.Linear` 权重 | 归一化权重 + 全部 bias | Embedding 权重 | 结果 |
| :---: | :---: | :---: | :---: | :---: | --- |
| False | False | decay | no-decay | no-decay | 经典两组（优化器默认值） |
| True | False | decay | decay | no-decay | **OLMo2 官方配置** |
| False | True | decay | no-decay | decay | 少见 |
| True | True | decay | decay | decay | **tiny 配置**；若模型再无 bias/自由参数，no-decay 组可能为空，只剩 1 个参数组 |

真实配置中的取值（均已核实）：

- **官方 OLMo2-1B**（[configs/official-0425/OLMo2-1B-stage1.yaml:52-55](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L52-L55)）与 **OLMo2-7B/13B**（[configs/official-1124/OLMo2-7B-stage1.yaml:47-50](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-1124/OLMo2-7B-stage1.yaml#L47-L50)）：`weight_decay: 0.1` + `decay_norm_and_bias: true` + `decay_embeddings: false`——衰减一切线性权重、norm 与 bias，**唯独嵌入不衰减**。以 7B 配置为例（`include_bias: false`、`weight_tying: false`、`rope: true`），no-decay 组里将只有 `transformer.wte.weight` 一个成员。
- **tiny 系列**（[configs/tiny/OLMo-20M.yaml:50-53](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L50-L53)）：`weight_decay: 0.1` + `decay_norm_and_bias: true` + `decay_embeddings: true`。注意该配置同时满足 `include_bias: false`（[L21](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L21)，模型里没有任何 bias）、`weight_tying: false`、`rope: true`、`bias_for_layer_norm: false`——于是**所有参数都进 decay 组，no-decay 组为空，`get_param_groups` 实际只返回 1 个参数组**，训练日志会打印 `Constructing optimizer with 1 param groups`。

旧配置的迁移路径：`OptimizerConfig` 上还有一个已弃用开关 `no_decay_norm_and_bias`（[olmo/config.py:512-515](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L512-L515)）。训练入口在装配前做一次性翻译（[scripts/train.py:84-92](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L84-L92)）：

```python
if cfg.optimizer.no_decay_norm_and_bias is not None:
    log.warning(...)
    cfg.optimizer.decay_norm_and_bias = not cfg.optimizer.no_decay_norm_and_bias
    cfg.optimizer.decay_embeddings = not cfg.optimizer.no_decay_norm_and_bias
    cfg.optimizer.no_decay_norm_and_bias = None  # So nobody uses this by accident.
```

旧开关是"一刀切"（两个新开关被一起翻转），新开关允许 norm/bias 与 embedding 分开控制——这就是拆成两个字段的意义。迁移发生得足够早，因此 `get_param_groups` 只需要面对新开关。

#### 4.2.3 源码精读

**衰减的实际作用点**。分组本身不产生衰减，衰减发生在 `step()` 里按组读取 `weight_decay`：

- LionW（[olmo/optim.py:454-456](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L454-L456)）：

  ```python
  # Perform step weight decay
  mask: Union[torch.Tensor, int] = grad != 0 if self._selective_updates else 1
  p.data.mul_(1 - mask * (group["lr"] * group["weight_decay"]))
  ```

- AdamW 手写慢路径（仅指标采集或 `selective_updates` 时走到，[olmo/optim.py:567-569](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L567-L569)）公式完全相同；快路径委托给 `torch.optim.AdamW`（[olmo/optim.py:522-523](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L522-L523)），其内部同样是解耦衰减。

两处都印证 2.2 的公式：衰减即 \(p \leftarrow p(1-\eta\lambda)\)，其中 \(\lambda\) 取自**当前参数组**的 `weight_decay`——no-decay 组为 0.0，乘子退化为 1，衰减彻底关闭。另注意衰减乘的是 `group["lr"] * group["weight_decay"]`，而 u4-l4 讲过调度器每步重写 `group["lr"]`，所以衰减强度随学习率调度同步伸缩。

**模型参数全名地图**。判定规则要落地，得知道每个参数的"父模块类型"。以 4.1.4 实践配置（`weight_tying=False`、`include_bias=True`、`rope=True`）为例，参数的出生地分布在：

| 参数全名（模式） | 父模块类型 | 出处 |
| --- | --- | --- |
| `transformer.wte.weight` | `nn.Embedding` | [olmo/model.py:1105-1113](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1105-L1113) |
| `transformer.ln_f.weight/bias` | `LayerNormBase` | 同上 |
| `transformer.wpe.weight` | `nn.Embedding`（仅当无 rope 且无 alibi） | [olmo/model.py:1125-1128](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1125-L1128) |
| `transformer.ff_out.weight/bias` | `nn.Linear`（仅 `weight_tying=False`） | [olmo/model.py:1129-1139](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1129-L1139) |
| `transformer.emb_norm.weight/bias` | `LayerNormBase`（仅 `embedding_layer_norm`） | [olmo/model.py:1140-1141](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1140-L1141) |
| `transformer.blocks.N.att_proj.weight/bias` | `nn.Linear`（融合 QKV 投影） | [olmo/model.py:685-701](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L685-L701) |
| `transformer.blocks.N.ff_proj.weight/bias` | `nn.Linear` | 同上 |
| `transformer.blocks.N.attn_norm.weight/bias`、`ff_norm.weight/bias` | `LayerNormBase` | [olmo/model.py:703-705](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L703-L705) |
| `transformer.blocks.N.attn_out.weight/bias` | `nn.Linear` | [olmo/model.py:451-454](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L451-L454) |
| `transformer.blocks.N.ff_out.weight/bias` | `nn.Linear`（带 `_is_residual` 标记） | [olmo/model.py:457-463](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L457-L463) |
| `transformer.blocks.N.q_norm/k_norm.weight/bias` | `LayerNormBase`（仅 `attention_layer_norm`） | [olmo/model.py:432-441](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L432-L441) |

（`block_group_size > 1` 时 `blocks` 换成 `block_groups` 前缀、多一层组索引，类型不变，判定不受影响；`RotaryEmbedding` 与 `Dropout` 零参数，不参与分组。）

**weight tying 与 `decay_embeddings` 的联动**：当 `weight_tying=True`（默认）时顶层没有独立的 `ff_out`，logits 直接由词嵌入矩阵投影得到——[olmo/model.py:1455](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1455)：

```python
logits = F.linear(x, self.transformer.wte.weight, None)
```

此时 `transformer.wte.weight` **同时是输入嵌入和输出投影**，`decay_embeddings` 这一个开关就同时决定了两者的衰减——这是"嵌入要不要衰减"比表面看起来更重要的原因（官方配置宁可衰减 norm/bias 也保留 `decay_embeddings: false`，即与此有关）。

#### 4.2.4 代码实践：切换开关对比清单

**实践目标**：在 4.1.4 的脚本基础上，遍历四种开关组合，观察两个参数组的成员如何流动，特别验证「嵌入的分组随 `decay_embeddings` 变化、norm/bias 随 `decay_norm_and_bias` 变化」。

**操作步骤**（以下为示例代码）：

```python
# audit_switches.py —— 示例代码（模型构建同 4.1.4，此处省略）
for dnb in (False, True):
    for de in (False, True):
        cfg = TrainConfig(
            model=model_cfg,
            optimizer=OptimizerConfig(decay_norm_and_bias=dnb, decay_embeddings=de),
        )
        model = OLMo(model_cfg)
        groups = get_param_groups(cfg, model)
        names = {i: set(g["param_names"]) for i, g in enumerate(groups)}
        print(f"decay_norm_and_bias={dnb}, decay_embeddings={de} -> "
              f"{len(groups)} 组 | decay {len(names.get(0, set()))} 个 | "
              f"no_decay {len(names.get(1, set()))} 个 | "
              f"wte 在 {'decay' if 'transformer.wte.weight' in names.get(0, set()) else 'no-decay' if 1 in names else 'decay(唯一组)'}")
```

运行：`python audit_switches.py`

**需要观察的现象**：

1. `(False, False)`：decay 9 个（纯 Linear 权重），no-decay 20 个，`wte` 在 no-decay 组。
2. `(True, False)`：`ln_f.weight`、`*.attn_norm.weight`、全部 `.bias` 移入 decay 组（28 个），no-decay 只剩 `transformer.wte.weight` 1 个。
3. `(False, True)`：仅 `transformer.wte.weight` 从 no-decay 移入 decay（10 个 / 19 个）。
4. `(True, True)`：29 个参数全在 decay 组，no-decay 组为空，**打印 `1 组`**——这正是 4.2.2 说的 tiny 配置情形（tiny 配置因 `include_bias: false` 连 bias 都没有，同样只产出 1 个组）。

**预期结果**：四种组合的两组数量依次为 (9,20)、(28,1)、(10,19)、(29,0→仅 1 组)，且 `transformer.wte.weight` 的落组完全由 `decay_embeddings` 决定。若你的环境缺少依赖无法运行，按上述数字手工核对代码路径即可，此实验亦可「待本地验证」。

#### 4.2.5 小练习与答案

**练习 1**：官方 OLMo2-7B 配置（`decay_norm_and_bias: true`、`decay_embeddings: false`、`include_bias: false`、`weight_tying: false`、RoPE 开启、`attention_layer_norm: false`、`bias_for_layer_norm: false`）下，no-decay 组里有几个参数？分别是什么？

**答案**：只有 1 个：`transformer.wte.weight`。因为 `include_bias=false` 且 `bias_for_layer_norm=false`，模型不存在任何 bias；norm 权重因 `decay_norm_and_bias=true` 进 decay 组；所有 Linear 权重恒进 decay 组；RoPE 开启故无 `wpe`；`weight_tying=false` 使顶层 `ff_out` 为 Linear（decay）。唯一走 Embedding 规则的 `wte.weight` 因 `decay_embeddings=false` 落入 no-decay。

**练习 2**：`weight_tying=True` 时若开启 `decay_embeddings=true`，被衰减的实际上是什么？

**答案**：不只是输入嵌入。weight tying 下 logits 由 `transformer.wte.weight` 直接投影（[olmo/model.py:1455](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1455) 的 `F.linear(x, wte.weight, None)`），该矩阵兼任输出分类头，`decay_embeddings=true` 会同时衰减"输入查表"与"输出投影"两种角色。

**练习 3**：deprecated 的 `no_decay_norm_and_bias: false` 会被翻译成什么？这说明了旧开关的什么局限？

**答案**：翻译为 `decay_norm_and_bias=true` **且** `decay_embeddings=true`（[scripts/train.py:90-91](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L90-L91) 对两个字段做相同的翻转）。旧开关把"norm/bias"与"embedding"绑在一根杆上，无法表达 OLMo2 官方配置所需的"衰减 norm/bias、但保留嵌入不衰减"（`true`/`false` 组合）——这正是拆成两个独立开关的动机。

### 4.3 模块三：状态修复——fix_optim_state_dict 与优化器状态对位

#### 4.3.1 概念说明

断点续训恢复优化器时，checkpoint 里的优化器 `state_dict` 与刚构建的新优化器可能"对不上"。对不上的原因有两类：

1. **组数变了**。`get_param_groups` 产出的组数取决于开关组合与模型结构（4.2.4 已亲眼看到可能是 1 组或 2 组）。如果旧 checkpoint 是 1 个参数组（旧版分组逻辑或 `no_decay` 为空的配置）保存的，而新会话构建的优化器有 2 个组，PyTorch 的 `Optimizer.load_state_dict` 会对参数组数量做硬校验、直接抛 `ValueError`（"loaded state dict has a different number of parameter groups"），恢复失败。
2. **OLMo 的四个自定义字段**（`sharded`/`max_grad_norm`/`max_grad_norm_ratio`/`param_names`）随组存进了 state_dict 的 `param_groups`。旧 checkpoint 可能缺这些字段——一旦 `load_state_dict` 用 checkpoint 的 `param_groups` 覆盖当前值，字段丢失后 `clip_grads_and_collect_metrics` 里的 `zip(group["param_names"], ...)` 会直接 `KeyError`；反之，checkpoint 里的**旧值**也可能不该被采纳——比如重启时你**故意**改了 `max_grad_norm`（这正是 u4-l4 讲过的"裁剪阈值滞后一步生效"之外，阈值还能跨重启改写的入口）。

`fix_optim_state_dict` 就是在 `load_state_dict` 之前把这两类问题修掉的一层适配器。

回顾 2.4 的机制：`state` 的键是参数的**位置索引**。在分片（FSDP）恢复路径中，checkpoint 里保存的键甚至是 FSDP flat 参数的全限定名，需要先经 `FSDP.optim_state_dict_to_load` 拍平成索引——[olmo/checkpoint.py:204-207](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L204-L207)、[olmo/checkpoint.py:221-224](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L221-L224) 的注释分别记录了拍平前后的结构。修复函数只负责"组结构对齐 + 字段刷新"，位置对位的正确性依赖 `get_param_groups` 的排序稳定性（4.1.3）。

#### 4.3.2 核心流程

```text
输入: 当前的 optimizer（已按新配置分组）、待加载的 state_dict
1. 若 state_dict 只有 1 个参数组而 optimizer 有 2 个:
     a. 断言当前优化器组 1 的 weight_decay == 0.0（no-decay 组约定排第二）
     b. 用旧组超参为模板克隆出两份:
          decay 组  ← 旧超参 + 当前优化器组 0 的参数索引
          no-decay 组 ← 旧超参 + weight_decay=0.0 + 当前优化器组 1 的参数索引
2. 对每组: 用【当前优化器】的值覆盖 state_dict 里的 4 个自定义字段
   （缺则补上、旧则刷新——保证加载后优化器钩子可用且阈值是最新的）
3. 返回修复后的 state_dict
```

#### 4.3.3 源码精读

函数本体（[olmo/optim.py:911-939](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L911-L939)）：

```python
def fix_optim_state_dict(optimizer: Optimizer, state_dict: Dict[str, Any]) -> Dict[str, Any]:
    """
    Make sure old optim state dicts are compatible with new versions.
    """
    if len(state_dict["param_groups"]) == 1 and len(optimizer.param_groups) == 2:
        assert optimizer.param_groups[1]["weight_decay"] == 0.0
```

第一段的"1 组拆 2 组"（[olmo/optim.py:915-927](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L915-L927)）：

```python
        # Decay
        decay_param_group = {k: v for k, v in state_dict["param_groups"][0].items() if k != "params"}
        decay_param_group["params"] = optimizer.state_dict()["param_groups"][0]["params"]

        # No decay.
        no_decay_param_group = {k: v for k, v in state_dict["param_groups"][0].items() if k != "params"}
        no_decay_param_group["weight_decay"] = 0.0
        no_decay_param_group["params"] = optimizer.state_dict()["param_groups"][1]["params"]

        state_dict["param_groups"] = [decay_param_group, no_decay_param_group]
```

细读有三处值得咀嚼：

1. **超参取旧值、参数索引取新值**。`lr`、`betas`、`weight_decay` 等沿用旧组（训练中途恢复本该延续旧超参；`lr` 反正会被调度器每步重写）；而 `"params"` 换成**当前**优化器 `state_dict()` 里两组的参数索引——因为 `state` 里的动量要靠"索引→当前参数"的位置映射对上位。
2. **no-decay 组强制 `weight_decay=0.0`**：旧单组的 `weight_decay` 只应作用于 decay 组。
3. **开头的断言**反过来印证 4.1.3 的组装约定：只要存在两个组，组 1 必是 no-decay 且 `weight_decay` 必为 0.0，所以这里敢直接下标 `[1]`。

第二段的字段刷新（[olmo/optim.py:929-937](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L929-L937)）：

```python
    assert len(optimizer.param_groups) == len(state_dict["param_groups"])

    # Make sure:
    #  - All required fields are included in the state dict,
    #  - And that the values of those fields doesn't change from what's currently set in the optimizer,
    #    since we might have changed those fields on purpose after a restart.
    for group, sd_group in zip(optimizer.param_groups, state_dict["param_groups"]):
        for key in PARAM_GROUP_FIELDS:
            sd_group[key] = group[key]
```

四个自定义字段一律以**当前优化器**为准覆盖 state_dict：旧 checkpoint 缺字段则补齐（避免加载后钩子 `KeyError`）；重启时故意调整过的裁剪阈值也不会被旧值回滚。注意这里刻意**没有**覆盖 `lr` 等原生超参——注释写明只有这四个字段需要"跟当前走"。

**调用链（全仓库唯一）**：`fix_optim_state_dict` 只在一处被调用——分片检查点的恢复路径：

[olmo/checkpoint.py:932-950](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L932-L950) 中 `TorchNewStyleShardedCheckpointer.restore_checkpoint`（断言模型必须是 FSDP 包装）→ 调用 [olmo/checkpoint.py:150-157](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L150-L157) 的 `load_fsdp_model_and_optim_state`（经 `torch.distributed.checkpoint` 的 `load_sharded_optimizer_state_dict` 读回分片优化器状态）→ 进入 [olmo/checkpoint.py:219-243](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L219-L243) 的 `load_fsdp_optim_state`：先 `FSDP.optim_state_dict_to_load` 拍平（注意 [L226-229](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L226-L229) 对 PyTorch 2.0→2.1 参数顺序变化的注释），再把状态挪回 CPU 省显存，最后：

```python
optim.load_state_dict(fix_optim_state_dict(optim, flattened_osd))
```

其他检查点实现（`FullCheckpointer` 等）直接 `optim.load_state_dict(...)`，不经过这层修复——即修复逻辑是**分片恢复路径专属**的兼容层。

#### 4.3.4 代码实践：手工模拟"旧单组 → 新双组"的修复

**实践目标**：不跑分布式，在纯 CPU 上复现 `fix_optim_state_dict` 要解决的场景——把一份"只有 1 个参数组、没有 OLMo 自定义字段"的旧式 state_dict，修复成能被双组优化器 `load_state_dict` 接受的形式。

**操作步骤**（以下为示例代码）：

```python
# fix_optim_state_demo.py —— 示例代码
from olmo.config import ModelConfig, OptimizerConfig, TrainConfig
from olmo.model import OLMo
from olmo.optim import build_optimizer, fix_optim_state_dict

# 模型与配置同 4.1.4（weight_tying=False, include_bias=True）
cfg = TrainConfig(
    model=model_cfg,
    optimizer=OptimizerConfig(decay_norm_and_bias=False, decay_embeddings=False, weight_decay=0.1),
)
model = OLMo(model_cfg)
optim = build_optimizer(cfg, model)          # 当前优化器: 2 组
current_sd = optim.state_dict()
total = sum(len(g["params"]) for g in current_sd["param_groups"])

# 伪造旧版 state_dict: 单组、只保留原生超参、没有任何 OLMo 自定义字段
legacy_group = {
    k: v for k, v in current_sd["param_groups"][0].items()
    if k in ("lr", "betas", "eps", "weight_decay", "amsgrad", "initial_lr")
}
legacy_group["params"] = list(range(total))   # 旧版把全部参数放在一个组里
legacy_sd = {"state": {}, "param_groups": [legacy_group]}

fixed = fix_optim_state_dict(optim, legacy_sd)

print("修复后组数:", len(fixed["param_groups"]))
print("组0 字段齐全:", all(k in fixed["param_groups"][0] for k in
      ("sharded", "max_grad_norm", "max_grad_norm_ratio", "param_names")))
print("组0 decay 参数个数:", len(fixed["param_groups"][0]["param_names"]))
print("组1 no-decay weight_decay:", fixed["param_groups"][1]["weight_decay"])
print("组1 no-decay 参数个数:", len(fixed["param_groups"][1]["param_names"]))

# 终极验证: 修复后的 state_dict 能被 load_state_dict 正常吃下
optim.load_state_dict(fixed)
print("load_state_dict 成功")
```

运行：`python fix_optim_state_demo.py`

**需要观察的现象**：

1. 修复前 `legacy_sd` 只有 1 个组且不含 `param_names` 等字段；若直接 `optim.load_state_dict(legacy_sd)`，PyTorch 会因参数组数量不一致抛 `ValueError`。
2. 修复后打印 `修复后组数: 2`；两个组的 `sharded`/`max_grad_norm`/`max_grad_norm_ratio`/`param_names` 字段齐全（从当前优化器补齐），组 0 / 组 1 的参数个数分别为 9 与 20（对齐 4.1.4 的审计结果）。
3. 组 1 的 `weight_decay` 被强制为 `0.0`，组 0 保留伪造的旧值 `0.1`。
4. 最后一步 `optim.load_state_dict(fixed)` 正常返回，无异常。

**预期结果**：如上 4 行输出全部符合。若你改用 `(True, True)` 开关（当前优化器只有 1 组），`fix_optim_state_dict` 的拆分组分支不会触发，`len` 断言通过后只做字段刷新——可以再跑一遍对照。该实验依赖本讲义给出的判定规则推演，具体输出请以本地运行为准（待本地验证）。

#### 4.3.5 小练习与答案

**练习 1**：为什么 `fix_optim_state_dict` 在拆分组时，`"params"` 要取**当前**优化器的索引，而 `lr`、`betas` 却保留**旧** checkpoint 的值？

**答案**：`state` 里的动量等状态在 `load_state_dict` 时按位置索引对位，索引必须指向当前优化器中的参数才能正确映射（这也是开头的 `len` 断言与 PyTorch 组数校验的意义）；而 `lr` 属于超参，恢复后每步都会被调度器按 `scheduler_current` 重写（u4-l4），旧值只是初值、无实质影响，保留旧值还能兼容旧版调度语义。

**练习 2**：如果 `fix_optim_state_dict` 不做第二段的字段刷新，恢复后训练会在哪里出问题？

**答案**：`load_state_dict` 会用 checkpoint 的 `param_groups` 覆盖当前组信息。旧 checkpoint 缺 `param_names` 时，下一次 `clip_grads_and_collect_metrics`（[olmo/optim.py:92-93](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L92-L93)）里的 `zip(group["param_names"], group["params"])` 直接 `KeyError`；即使字段存在但为旧值，重启时故意调整的 `max_grad_norm`/`max_grad_norm_ratio`（或 DDP→FSDP 切换导致的 `sharded` 变化）会被旧值回滚，裁剪行为悄然错误——这类错误不报错、最难排查。

**练习 3**：一个用 tiny 配置（`decay_norm_and_bias: true`、`decay_embeddings: true`，单参数组）训出来的 checkpoint，直接恢复到用 `(False, False)` 配置新开的会话，会发生什么？

**答案**：新会话的优化器有 2 组、旧 checkpoint 只有 1 组——正是 `fix_optim_state_dict` 第一段处理的情况：旧组超参被克隆为 decay/no-decay 两份，参数索引取当前优化器两组的索引。但要注意，这只保证"不崩、字段对"；`state` 里的动量是按**旧单组的位置顺序**（当时全参数排序）与新双组顺序做位置对位的，两者的参数顺序是否一致取决于两次 `get_param_groups` 排序结果——本例中旧单组是全部 29 个名字排序，新双组是"decay 排序 + no-decay 排序"拼接，两者顺序不同，动量可能错位。**跨开关组合恢复 checkpoint 时应格外谨慎，必要时用 `reset_optimizer_state=true` 重置动量**（这正是 u1-l5 与 u6-l3 中该选项存在的又一原因）。

## 5. 综合实践

**任务：写一个"配置分组审计器"，解释官方配置的分组结果。**

把本讲的三个模块串起来：加载真实配置文件 → 推演并验证分组 → 解释工程取舍。

1. **审计 tiny 配置**。`TrainConfig.load("configs/tiny/OLMo-20M.yaml")`（或按 u1-l4 学过的方式用 `--model...` 命令行覆盖后加载），取其 `model` 与 `optimizer` 两段，构建 OLMo 后调用 `get_param_groups`。你应观察到**只产出 1 个参数组**（`decay_norm_and_bias=true` + `decay_embeddings=true` + `include_bias=false` + `weight_tying=false` + RoPE 开启 → 无任何参数落入 no-decay）。对照 [olmo/optim.py:944](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L944) 的日志格式，解释为什么 tiny 训练日志里会出现 `Constructing optimizer with 1 param groups`。

2. **审计官方 7B 配置**。同样方式加载 [configs/official-1124/OLMo2-7B-stage1.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-1124/OLMo2-7B-stage1.yaml) 的配置（构建模型时可先 `--model.n_layers=2 --model.d_model=64` 缩小，不影响分组结论），验证 no-decay 组**只有 `transformer.wte.weight`**。用 4.2.1 的三条经验理由（bias/LN/Embedding 的衰减敏感性）+ weight tying 联动（4.2.3）写一段话，解释 OLMo2 为什么"宁衰 norm/bias、不衰 embedding"。

3. **对比断言**。在你的审计脚本里加入：

   ```python
   # 示例代码
   for g in groups:
       for key in ("sharded", "max_grad_norm", "max_grad_norm_ratio", "param_names"):
           assert key in g
   ```

   并把每组 `param_names` 的首尾各 3 个名字打印出来，与 4.2.3 的"参数全名地图"逐一对号。

**验收标准**：能不运行代码、仅凭配置文件的 6 个字段（`weight_decay`、`decay_norm_and_bias`、`decay_embeddings`、`include_bias`、`weight_tying`、`rope`）推断出参数组数量与 no-decay 组成员清单，再用脚本验证推断正确。

## 6. 本讲小结

- **分组规则**：`get_param_groups`（[olmo/optim.py:829-908](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L829-L908)）按"参数名后缀（weight/bias）+ 直接父模块类型（`nn.Linear` 恒衰减；`LayerNormBase`/`nn.LayerNorm` 与 bias 由 `decay_norm_and_bias` 决定；`nn.Embedding` 由 `decay_embeddings` 决定）"划分 decay/no-decay 两组，互斥与完备两道断言兜底；分组同时是裁剪与逐参数指标的单位，每组携带 `sharded`/`max_grad_norm`/`max_grad_norm_ratio`/`param_names` 四个自定义字段——u5-l1 优化器钩子的前提在此兑现。
- **衰减机制**：解耦式 \(p \leftarrow p(1-\eta\lambda)\) 按组读取 `weight_decay`（decay 组继承优化器级默认，no-decay 组显式 0.0），衰减强度随调度器重写的 `group["lr"]` 同步伸缩；`weight_tying=True` 时嵌入兼任输出投影，`decay_embeddings` 一个开关影响两种角色。
- **开关组合**：官方 OLMo2 取 `(true, false)`（no-decay 组仅剩 `transformer.wte.weight`），tiny 取 `(true, true)`（配合 `include_bias=false` 使 no-decay 组为空、仅 1 组）；旧开关 `no_decay_norm_and_bias` 在训练入口被一次性翻译为两个新开关。
- **`_is_residual` 澄清**：该标记只在 [olmo/model.py:463](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L463) 赋值、全仓库无任何读取——当前分组**不依据**它，判定纯靠类型与命名。"直接写回残差流的投影需特殊对待"的语义实际落在初始化尺度上（`attn_out`/`ff_out` 独立的 std）。
- **状态修复**：优化器状态按组内位置索引对位，组数不一致会被 PyTorch `load_state_dict` 拒绝；`fix_optim_state_dict`（[olmo/optim.py:911-939](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L911-L939)）负责"1 组拆 2 组 + 用当前优化器刷新四个自定义字段"，仅在分片检查点恢复路径（[olmo/checkpoint.py:243](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L243)）被调用。
- **方法论**：`sorted()` 的排序、组序约定（no-decay 排第二且 wd=0.0）这类"不起眼的小保证"，是跨 rank 一致、跨重启状态对位、修复函数敢用下标 `[1]` 的共同基石——读框架代码时要特别留意这类隐式契约。

## 7. 下一步学习建议

- **下一讲 u5-l3（学习率调度器家族）**：本讲反复出现"衰减强度随 `group["lr"]` 伸缩""调度器每步重写组内 lr"，下一讲系统拆解 `Scheduler` 抽象、warmup 与 `alpha_f` 衰减曲线，以及 `BoltOnWarmupScheduler` 在 `reset_optimizer_state` 重启场景中的角色——与本讲的参数组直接衔接。
- **向检查点进发（u6-l1、u6-l3）**：本讲的 `fix_optim_state_dict` 是 u6 检查点单元的序章。建议带着两个问题去读 `olmo/checkpoint.py`：优化器状态如何随分片 checkpoint 分布式保存？`reset_optimizer_state`/`restore_dataloader` 与本讲练习 3 的"跨开关恢复风险"如何配合？
- **顺手的源码练习**：通读 [tests/grad_norm_test.py:24-82](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/grad_norm_test.py#L24-L82) 的 `_init_torch_optim`，思考这个"复刻分组"的对拍测试为什么能证明 OLMo 优化器与原生 AdamW 数值等价——它同时是本讲分组规则的活文档。
