# LayerNorm 家族：标准归一化与 RMSNorm

## 1. 本讲目标

本讲聚焦 OLMo 模型里所有归一化层的公共骨架与两种具体实现。读完本讲，你应该能够：

1. 说清 `LayerNormBase` 的模板方法设计：公共的 `__init__` 决定「有没有参数」，抽象的 `forward` 留给子类决定「怎么算」。
2. 掌握标准 LayerNorm 与 RMSNorm 的公式差异，以及 `elementwise_affine` 三态取值（`True` / `False` / `None`）对参数创建的影响。
3. 知道 `LayerNormType`、`layer_norm_with_affine`、`layer_norm_eps`、`bias_for_layer_norm` 等配置项如何一路映射到具体实现类，以及 OLMo 官方模型为什么选择「无 bias 的 RMSNorm」。

本讲承接 u3-l1（OLMo 模型总体解剖）：上一讲你已见过 `transformer` 下恒有 `ln_f`、block 内有 `attn_norm` / `ff_norm`，本讲就把这些模块单独拆开看。位置编码（u3-l3）、注意力（u3-l4）与 block 形态（u3-l5）在后续各讲展开。

## 2. 前置知识

**为什么需要归一化？** Transformer 的残差流（residual stream）是逐层累加的：\( h_{l+1} = h_l + f_l(h_l) \)。层数一深，激活值的幅度容易越滚越大（或越缩越小），梯度和 logits 随之失控。归一化层的作用就是**在每个位置上，把该 token 的特征向量重新拉回稳定的尺度**，让深层网络可以持续训练。

**LayerNorm 是「按 token」归一化，不是「按 batch」。** 它对输入最后一维（特征维 \(d\)）独立计算均值和方差，与 batch 维、序列维无关——batch 大小是 1 也能算，序列长短不一也不互相干扰。这与依赖批统计量的 BatchNorm 完全不同，也是 Transformer 一律使用 LayerNorm 的原因。

**RMSNorm 是 LayerNorm 的减法版。** 它去掉「减均值」这一步，只用均方根（root mean square）来缩放，连带的偏置项通常也一并省掉。计算更少、更快，而在大模型上效果与完整 LayerNorm 基本持平——因此 LLaMA、OLMo-2 等模型都采用它。

**术语速查**：

- **affine（仿射）**：归一化之后乘 `weight`、加 `bias` 这一步。「带 affine」意味着归一化层自己持有可学习参数。
- **eps（\(\epsilon\)）**：加在方差上的极小常数，防止除零。OLMo 默认 `1e-5`，官方训练配置常用 `1e-6`。
- **模板方法模式**：父类写好固定流程（参数怎么建），把可变步骤（前向怎么算）留给子类。
- **autocast / 混合精度**：PyTorch 的自动混合精度机制，会按算子策略把部分计算降到 bf16/fp16 以提速。

## 3. 本讲源码地图

| 文件 | 与本讲的关系 |
|---|---|
| [olmo/model.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py) | 归一化层的全部实现：`LayerNormBase`、`LayerNorm`、`RMSLayerNorm`，以及模型内所有构建点（`ln_f`、block 内 norm、QK norm、`emb_norm`） |
| [olmo/config.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py) | `LayerNormType` 枚举与 `ModelConfig` 中所有归一化相关配置字段 |
| [configs/tiny/OLMo-20M.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml) | 真实训练配置中的归一化设置（rms、无 bias、eps=1e-6） |
| [configs/official-1124/OLMo2-7B-stage1.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-1124/OLMo2-7B-stage1.yaml) | 官方 7B 预训练配置：在 tiny 基础上额外开启 QK norm |
| [tests/model_test.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/model_test.py) | `test_layer_norm`：官方用参数化测试验证 LayerNorm 与 `F.layer_norm` 等价 |

## 4. 核心概念与源码讲解

### 4.1 LayerNormBase：归一化层的公共骨架

#### 4.1.1 概念说明

OLMo 里所有归一化类——标准的 `LayerNorm`、`RMSLayerNorm`——都继承自同一个抽象基类 `LayerNormBase`。这个基类承担两件事：

1. **公共构造**：从 `ModelConfig` 里读出 eps、归一化维度，并决定要不要创建 `weight` / `bias` 参数。这套逻辑对任何归一化公式都一样，所以只写一遍。
2. **统一工厂**：类方法 `build()` 是模型里创建归一化层的**唯一入口**——你在 `olmo/model.py` 里看到的所有 `LayerNorm.build(config)` 调用，最终都由它按配置分发。

这正是经典的模板方法设计：**「参数长什么样」是公共的，「前向怎么算」是各自的**。`LayerNormBase.forward` 被声明为抽象方法（[olmo/model.py:164-166](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L164-L166)），子类必须实现。

#### 4.1.2 核心流程

`LayerNormBase.__init__` 的决策流程：

```
读配置
├── self.eps ← config.layer_norm_eps          # ε 常数
├── self.normalized_shape ← (size 或 config.d_model)   # 归一化作用在最后一维
└── 参数创建（三态开关）
    ├── elementwise_affine = True   → 创建 weight（+ 可能的 bias）
    ├── elementwise_affine = False  → 不创建任何参数
    └── elementwise_affine = None   → 回退到 config.layer_norm_with_affine 决定
        └── 若创建：
            ├── weight = 全 1 参数
            └── bias 是否创建？
                ├── config.bias_for_layer_norm 不为 None → 按它
                └── 为 None → 继承 config.include_bias
```

注意 `weight` 初始化为**全 1**、`bias` 初始化为**全 0**（[olmo/model.py:152-159](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L152-L159)）——即新初始化的归一化层近似恒等变换，训练中再逐渐学出缩放。`reset_parameters()`（[olmo/model.py:190-194](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L190-L194)）重复同样动作，供 FSDP 在 `init_device="meta"` 下的延迟初始化调用（u3-l1 讲过该机制）。

#### 4.1.3 源码精读

**基类构造与三态开关**（[olmo/model.py:139-166](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L139-L166)）：

```python
class LayerNormBase(nn.Module):
    def __init__(self, config: ModelConfig, *, size: Optional[int] = None,
                 elementwise_affine: Optional[bool] = True):
        super().__init__()
        self.config = config
        self.eps = config.layer_norm_eps
        self.normalized_shape = (size or config.d_model,)
        if elementwise_affine or (elementwise_affine is None and self.config.layer_norm_with_affine):
            self.weight = nn.Parameter(torch.ones(self.normalized_shape, device=config.init_device))
            use_bias = self.config.bias_for_layer_norm
            if use_bias is None:
                use_bias = self.config.include_bias
            ...
```

逐点说明：

- **第 151 行是本类最精妙的一行**：`elementwise_affine or (elementwise_affine is None and ...)`。三态语义为——`True` 强制带参数、`False` 强制不带、`None` 回退到全局配置 `layer_norm_with_affine`。后面会看到：block 里普通 norm 调用时不传（`None`），QK norm 调用时显式传 `attention_layer_norm_with_affine`，各走各的开关。
- `size` 参数允许归一化作用在「非 `d_model`」的维度上——QK norm 的 `k_norm` 就会用它（见 4.3.3）。
- `bias` 的决定链是**两级**的：`bias_for_layer_norm` 优先，`None` 时继承 `include_bias`。

**build 工厂**（[olmo/model.py:168-177](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L168-L177)）：

```python
@classmethod
def build(cls, config: ModelConfig, size: Optional[int] = None, **kwargs) -> LayerNormBase:
    if config.layer_norm_type == LayerNormType.default:
        return LayerNorm(config, size=size, low_precision=False, **kwargs)
    elif config.layer_norm_type == LayerNormType.low_precision:
        return LayerNorm(config, size=size, low_precision=True, **kwargs)
    elif config.layer_norm_type == LayerNormType.rms:
        return RMSLayerNorm(config, size=size, **kwargs)
    else:
        raise NotImplementedError(f"Unknown LayerNorm type: '{config.layer_norm_type}'")
```

这段代码有一个**非常容易踩的 Python 陷阱**：`build` 是定义在基类上的 `classmethod`，子类 `LayerNorm` 并没有重写它。所以模型里随处可见的 `LayerNorm.build(config)`——例如 [olmo/model.py:1111](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1111) 构建 `ln_f`、[olmo/model.py:704-705](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L704-L705) 构建 block 内的 `attn_norm` / `ff_norm`——**并不保证返回 `LayerNorm`**。当配置 `layer_norm_type: rms` 时，它返回的是 `RMSLayerNorm`。写哪个类名无所谓，配置才是唯一的分发依据。读源码时千万不要被 `LayerNorm.build` 的字面意思骗到。

**辅助方法**（[olmo/model.py:179-188](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L179-L188)）：`_cast_if_autocast_enabled` 在混合精度上下文中把张量降到 autocast 当前 dtype（CUDA 与 CPU 分开判断，代码注释里附了 PyTorch issue 链接）。它只在 `LayerNorm` 的 low_precision 分支被使用，本讲 4.2.3 会见到。

#### 4.1.4 代码实践

**实践目标**：亲手验证 `build` 工厂的分发规则与 `elementwise_affine` 三态语义，并亲眼确认 `LayerNorm.build` 陷阱。

**操作步骤**：保存以下脚本为 `explore_build.py` 并运行（需已按 u1-l1 安装本项目）。

```python
# 示例代码：explore_build.py
from olmo.config import ModelConfig, LayerNormType
from olmo.model import LayerNormBase, LayerNorm

cfg = ModelConfig(d_model=64, n_heads=4, init_device="cpu")

# 步骤 1：build 工厂按 layer_norm_type 分发
for t in (LayerNormType.default, LayerNormType.low_precision, LayerNormType.rms):
    cfg.layer_norm_type = t
    print(t, "->", type(LayerNormBase.build(cfg)).__name__)

# 步骤 2：classmethod 陷阱——写 LayerNorm 还是 LayerNormBase 都一样
cfg.layer_norm_type = LayerNormType.rms
print(type(LayerNorm.build(cfg)).__name__)       # 打印什么？
print(type(LayerNormBase.build(cfg)).__name__)

# 步骤 3：elementwise_affine 三态
for ea in (True, False, None):
    m = LayerNormBase.build(cfg, elementwise_affine=ea)
    print(f"elementwise_affine={ea}: weight={m.weight is not None}, bias={m.bias is not None}")

# 步骤 4：None 态的回退开关
cfg.layer_norm_with_affine = False
m = LayerNormBase.build(cfg)   # 不传 elementwise_affine → None
print("with_affine=False:", "weight=", m.weight is not None, "bias=", m.bias is not None)

# 步骤 5：bias 两级决定链
cfg.layer_norm_with_affine = True
cfg.include_bias = False
print("include_bias=False:", "bias=", LayerNormBase.build(cfg).bias is not None)
```

**需要观察的现象**：

- 步骤 1 输出三种类型名：`default -> LayerNorm`、`low_precision -> LayerNorm`、`rms -> RMSLayerNorm`。
- 步骤 2 两行**都**打印 `RMSLayerNorm`。
- 步骤 3 中 `True` 与 `None` 都有 weight（默认配置 `layer_norm_with_affine=True` 且 `include_bias=True`），`False` 则全无。
- 步骤 4 因回退开关关闭，weight/bias 均为 `None`。
- 步骤 5 中 `include_bias=False` 传染给 bias，weight 仍在。

**预期结果**：全部现象与上述列表一致。若步骤 2 打印出 `LayerNorm`，说明你把 `build` 理解成了按调用类分发——重读 4.1.3。运行环境为 CPU，无 GPU 依赖；具体打印输出待本地验证。

#### 4.1.5 小练习与答案

**练习 1**：为什么 `LayerNorm.build(cfg)` 在 `layer_norm_type=rms` 时返回 `RMSLayerNorm` 而不是 `LayerNorm`？

> **答案**：`build` 是定义在 `LayerNormBase` 上的 `classmethod`，`LayerNorm` 只是继承、没有重写。方法体内只看 `config.layer_norm_type` 分发，`cls` 根本没被使用，所以写在哪个类名上调用都一样，返回类型完全由配置决定。

**练习 2**：`elementwise_affine` 取 `True`、`False`、`None` 时分别发生什么？模型里哪些调用点依赖 `None` 态？

> **答案**：`True` 强制创建参数（weight 必有，bias 按两级决定链）；`False` 强制不创建（weight、bias 都注册为 `None`）；`None` 回退到 `config.layer_norm_with_affine`。block 内 `attn_norm` / `ff_norm`、`ln_f`、`emb_norm` 的构建点都不传该参数（即 `None` 态），所以受 `layer_norm_with_affine` 控制；QK norm 构建点显式传 `attention_layer_norm_with_affine`（非 `None`），所以不受它控制（见 4.3.3）。

**练习 3**：为什么 OLMo 要为 LayerNorm 单独设一个 `bias_for_layer_norm` 开关，而不是直接用 `include_bias`？

> **答案**：[olmo/config.py:392-398](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L392-L398) 的文档字符串写明：在 ROCm 平台上禁用 LayerNorm 的 bias 曾引发 crash，因此把「LN 有没有 bias」从「全局 Linear 有没有 bias」中独立出来。取 `None`（默认）时继承 `include_bias`，需要时可以单独关掉。

### 4.2 LayerNorm 与 RMSLayerNorm：两种归一化公式与实现

#### 4.2.1 概念说明

两种归一化都是**逐 token、按最后一维 \(d\)** 计算，区别只在于公式。标准 LayerNorm 先中心化再缩放；RMSNorm 只做缩放。

标准 LayerNorm，对每个 token 的特征向量 \(x \in \mathbb{R}^d\)：

\[
\mu = \frac{1}{d}\sum_{i=1}^{d} x_i, \qquad
\sigma^2 = \frac{1}{d}\sum_{i=1}^{d} (x_i - \mu)^2
\]

\[
\mathrm{LN}(x) = w \odot \frac{x - \mu}{\sqrt{\sigma^2 + \epsilon}} + b
\]

RMSNorm 去掉了均值 \(\mu\)，自然也不再需要偏置 \(b\)：

\[
\mathrm{RMSNorm}(x) = w \odot \frac{x}{\sqrt{\dfrac{1}{d}\sum_{i=1}^{d} x_i^2 + \epsilon}}
\]

两者的关键差异一目了然：

| | LayerNorm | RMSLayerNorm |
|---|---|---|
| 减均值 | 有 | 无 |
| 除数 | 标准差 \(\sqrt{\sigma^2+\epsilon}\) | 均方根 \(\sqrt{\mathrm{mean}(x^2)+\epsilon}\) |
| bias 参数 | 可有 | 可有（通常不用） |
| 计算量 | 多一次均值统计与减法 | 更少，更快 |

注意两处 eps 语义一致：都**加在方差上、位于平方根之内**——OLMo 的 RMS 实现是 `torch.rsqrt(variance + self.eps)`，PyTorch 的 `F.layer_norm` 同样按 \(\sqrt{\sigma^2+\epsilon}\) 计算。只有当某个 token 的特征均值恰好为 0 时，两者的输出才会相等；一般情况下同一输入经过两者会得到不同结果（4.2.4 的实践会验证这一点）。

OLMo 把两种实现都放在 `LayerNormBase` 之下，还有一个工程考量：`LayerNormType.rms` 的文档字符串特别注明，配合 `torch.compile` 时 RMSNorm 是最快的实现（见 4.3.3），这也是官方 1B/7B/13B 配置的选择。

#### 4.2.2 核心流程

`LayerNorm.forward` 的分支（[olmo/model.py:212-225](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L212-L225)）：

```
forward(x)
├── low_precision=True 分支
│   ├── 把 x / weight / bias 经 _cast_if_autocast_enabled 降到 autocast dtype
│   ├── 在 torch.autocast(enabled=False) 中调用 F.layer_norm
│   └── 目的：强制整个算子以低精度（如 bf16）运行以提速
└── 默认分支
    └── 直接 F.layer_norm(x, normalized_shape, weight, bias, eps)
```

`RMSLayerNorm.forward` 的流程（[olmo/model.py:241-255](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L241-L255)）：

```
forward(x)
├── 关闭 autocast，保证统计量不被自动降精度
├── og_dtype ← x.dtype；x ← x 转 float32
├── variance ← x.pow(2).mean(-1, keepdim=True)      # 均方，逐 token
├── x ← x * rsqrt(variance + eps)                   # eps 在根号内
├── x ← x 转回 og_dtype
└── 仿射：weight * x（+ bias，若存在）              # 在原 dtype 下进行
```

注意一个细节：RMS 实现里**归一化统计在 float32 中计算**，而**仿射变换在原 dtype 中进行**——统计量对精度最敏感，所以单独升精度；这属于 OLMo 数值稳定性手段的一部分（更系统的讨论见 u8-l3）。

#### 4.2.3 源码精读

**`LayerNorm`：默认实现即 PyTorch 原生算子的封装**（[olmo/model.py:197-225](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L197-L225)）：

```python
class LayerNorm(LayerNormBase):
    def __init__(self, config, size=None, low_precision=False, elementwise_affine=None):
        super().__init__(config, size=size, elementwise_affine=elementwise_affine)
        self.low_precision = low_precision

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        if self.low_precision:
            ...  # 显式降到 autocast dtype，再关闭 autocast 执行
            with torch.autocast(enabled=False, device_type=module_device.type):
                return F.layer_norm(downcast_x, self.normalized_shape,
                                     weight=downcast_weight, bias=downcast_bias, eps=self.eps)
        else:
            return F.layer_norm(x, self.normalized_shape, weight=self.weight,
                                bias=self.bias, eps=self.eps)
```

两点说明：

- 构造器把 `elementwise_affine` 的默认值改成了 `None`（注意：基类签名默认是 `True`，子类各自覆盖）——也就是说凡是经 `build` 工厂创建的 `LayerNorm`，affine 与否一律交给配置决定。
- 默认分支直接透传给 `F.layer_norm`，因此**行为与 PyTorch 官方逐位一致**。仓库里的 `test_layer_norm`（[tests/model_test.py:443-473](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/model_test.py#L443-L473)）就以此为断言：它用 `elementwise_affine × include_bias` 四种组合参数化构建，把随机 weight/bias 拷进去，再与 `F.layer_norm` 的输出做 `torch.testing.assert_close` 逐元素对账。这个测试同时覆盖了 4.1 里的三态逻辑——`layer_norm_with_affine` 被直接赋值为 `elementwise_affine`（[tests/model_test.py:446-448](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/model_test.py#L446-L448)）。

**`RMSLayerNorm`：手工实现的均方根归一化**（[olmo/model.py:228-255](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L228-L255)）：

```python
class RMSLayerNorm(LayerNormBase):
    def forward(self, x: torch.Tensor) -> torch.Tensor:
        with torch.autocast(enabled=False, device_type=x.device.type):
            og_dtype = x.dtype
            x = x.to(torch.float32)
            variance = x.pow(2).mean(-1, keepdim=True)
            x = x * torch.rsqrt(variance + self.eps)
            x = x.to(og_dtype)

        if self.weight is not None:
            if self.bias is not None:
                return self.weight * x + self.bias
            else:
                return self.weight * x
        else:
            return x
```

逐点说明：

- 4 行核心计算就是 RMSNorm 公式的直译：`pow(2).mean(-1)` 对应 \(\frac{1}{d}\sum x_i^2\)，`rsqrt(variance + eps)` 对应 \(\sqrt{\cdot+\epsilon}\) 的倒数。没有调用任何现成归一化算子，因此**不会像 `F.layer_norm` 那样被 autocast 改写行为**——整个统计过程被显式锁在 float32。
- 仿射分支对 `weight` / `bias` 是否为 `None` 做了完整的三路处理（有 bias / 只有 weight / 都没有），这正是 4.1 三态开关在消费端的镜像：无参数的归一化层就是「纯缩放、可插可拔」的算子。
- 与 `LayerNorm` 不同，`RMSLayerNorm` 没有任何额外分支——没有 low_precision 模式，因为公式本身已手工掌控精度。

#### 4.2.4 代码实践

**实践目标**：直观感受两种归一化在同一输入上的差异，并用手工公式验证 `RMSLayerNorm` 的行为与文档公式逐位一致。

**操作步骤**：保存以下脚本为 `compare_norms.py` 并运行。

```python
# 示例代码：compare_norms.py
import torch
from olmo.config import ModelConfig, LayerNormType
from olmo.model import LayerNormBase

d_model = 64
cfg_rms = ModelConfig(d_model=d_model, n_heads=4, init_device="cpu",
                      layer_norm_type=LayerNormType.rms)
cfg_std = ModelConfig(d_model=d_model, n_heads=4, init_device="cpu",
                      layer_norm_type=LayerNormType.default)

rms_norm = LayerNormBase.build(cfg_rms)
std_norm = LayerNormBase.build(cfg_std)
print(type(rms_norm).__name__, type(std_norm).__name__)

# 1) 同一输入，比较两种归一化的输出
torch.manual_seed(0)
x = torch.randn(2, 8, d_model)          # (batch, seq, d_model)
y_rms, y_std = rms_norm(x), std_norm(x)
print("rms  输出均值(第一个 token):", y_rms[0, 0].mean().item())
print("std  输出均值(第一个 token):", y_std[0, 0].mean().item())
print("两者最大绝对差:", (y_rms - y_std).abs().max().item())

# 2) 手工实现 RMSNorm 公式，逐位对账
with torch.no_grad():
    w = rms_norm.weight.clone()          # 初始为全 1
    var = x.pow(2).mean(-1, keepdim=True)
    y_manual = w * x * torch.rsqrt(var + cfg_rms.layer_norm_eps)
torch.testing.assert_close(y_rms, y_manual)
print("手工 RMSNorm 与框架输出逐位一致")

# 3)（选做）标准 LN 也对账一次：weight=None, bias=None 的 F.layer_norm
import torch.nn.functional as F
torch.testing.assert_close(std_norm(x), F.layer_norm(x, (d_model,), eps=1e-5))
print("默认 LayerNorm 与 F.layer_norm(weight=None) 逐位一致")
```

**需要观察的现象**：

- 两个类型名分别是 `RMSLayerNorm` 与 `LayerNorm`。
- 新初始化的层 `weight` 为全 1、`bias` 为全 0（默认 `include_bias=True`），两种归一化输出都「接近原尺度」但**互不相同**：标准 LN 的每个 token 输出均值为 0（它减掉了均值），RMS 的输出均值一般不为 0。
- 第 2 步的 `assert_close` 通过，证明框架实现就是 4.2.1 的公式。
- 第 3 步（选做）也通过，因为此时 `std_norm` 的 weight=1、bias=0，等价于无参数的 `F.layer_norm`。

**预期结果**：`两者最大绝对差` 为一个非零的、可观的数值（具体大小待本地验证），其余断言全部通过。若第 2 步失败，优先检查你是否漏了 `rsqrt` 里的 eps，或者把 eps 写到了根号外。

**顺带跑一个官方测试**（可选）：`pytest tests/model_test.py -k test_layer_norm -v` 会执行上面提到的参数化测试，四种 `elementwise_affine × include_bias` 组合全部通过与 `F.layer_norm` 的对账（依赖测试环境已装好，结果待本地验证）。

#### 4.2.5 小练习与答案

**练习 1**：`weight=1`、`bias=0` 时，同一输入过 LN 与过 RMSNorm 的输出是否相等？什么条件下才会相等？

> **答案**：一般不相等。LN 输出每个 token 均值为 0 且方差为 1，RMS 输出均值通常不为 0、均方为 1。只有当该 token 的特征均值恰为 \(\mu=0\) 时，两者才逐位相等（此时 \(\sigma^2 = \mathrm{mean}(x^2)\)，公式重合）。

**练习 2**：`RMSLayerNorm.forward` 为什么要先把 `x` 转成 `float32` 再算方差，算完又转回去？

> **答案**：方差是「平方再求和」的统计量，对精度非常敏感——bf16 只有约 3 位十进制有效数字，平方求和容易失真甚至下溢。先升到 float32 保证统计稳定，除法完成后立刻转回原 dtype，兼顾精度与速度/显存。这与 `LayerNorm` 的 low_precision 模式思路相反：后者是主动追求低精度提速，前者是防止低精度破坏统计量。

**练习 3**：把 `cfg_rms.layer_norm_eps` 从默认 `1e-5` 改成 `0.1`，第 2 步的断言还会通过吗？输出本身会怎么变？

> **答案**：断言仍然通过——手工公式用的是 `cfg_rms.layer_norm_eps`，会同步读取新值，所以两者依然逐位一致。输出本身会整体向 0 收缩一点：eps 变大意味着除数 \(\sqrt{\mathrm{mean}(x^2)+\epsilon}\) 变大，缩放被「压平」。eps 的本质就是当方差极小时给除数托底。

### 4.3 归一化配置：LayerNormType 与 affine 系配置的映射

#### 4.3.1 概念说明

模块 4.1 和 4.2 回答了「实现长什么样」，本模块回答「配置怎么选实现」。OLMo 的设计是**配置驱动一切**：`ModelConfig` 上的若干字段共同决定每个归一化层实例化成什么类、带不带参数、eps 多大。把这些字段串起来，你就能从一份 YAML 直接「脑内编译」出模型里每个 norm 的形态。

归一化相关的配置一览：

| 配置字段 | 默认值 | 决定什么 |
|---|---|---|
| `layer_norm_type` | `default` | `build()` 分发到 `LayerNorm`（default / low_precision）还是 `RMSLayerNorm`（rms） |
| `layer_norm_with_affine` | `true` | `elementwise_affine=None` 时是否创建 weight/bias |
| `layer_norm_eps` | `1e-5` | 公式里的 \(\epsilon\)（官方配置常用 `1e-6`） |
| `bias_for_layer_norm` | `None` | LN 是否带 bias；`None` 时继承 `include_bias` |
| `include_bias` | `true` | 所有 Linear 与（继承地）LN 的 bias 总开关 |
| `attention_layer_norm` | `false` | 是否启用 QK norm（构建 `q_norm` / `k_norm`） |
| `attention_layer_norm_with_affine` | `true` | QK norm 自己的 affine 开关 |
| `embedding_layer_norm` | `false` | 是否在嵌入后立刻加 `emb_norm` |
| `norm_after` | `false` | norm 放在注意力/FFN 之前（pre-norm）还是之后（post-norm），详见 u3-l5 |

#### 4.3.2 核心流程

从 YAML 到归一化层的完整映射链：

```
YAML 配置
    │  (layer_norm_type: rms)
    ▼
ModelConfig.dataclass 实例
    │  (结构化 schema，见 u1-l4)
    ▼
LayerNormBase.build(config)
    │  按 config.layer_norm_type 分发
    ├── default        → LayerNorm(low_precision=False)
    ├── low_precision  → LayerNorm(low_precision=True)
    └── rms            → RMSLayerNorm
            │
            ▼
     __init__ 查询其余配置
    ├── eps ← layer_norm_eps
    ├── affine ← elementwise_affine 参数（显式传入）或 layer_norm_with_affine（None 回退）
    └── bias ← bias_for_layer_norm → include_bias
```

模型内一共有**五类构建点**消费这套配置：

1. **block 内 `attn_norm` / `ff_norm`**：sequential block 在 [olmo/model.py:703-705](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L703-L705) 构建（显式 `size=d_model`）；llama block 在 [olmo/model.py:836-838](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L836-L838) 构建（`size` 缺省，同样落到 `d_model`）。
2. **最终 `ln_f`**：[olmo/model.py:1105-1113](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1105-L1113) 随 `transformer` ModuleDict 创建，恒存在；前向里在输出 logits 之前应用（[olmo/model.py:1445-1447](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1445-L1447)）。
3. **嵌入层 `emb_norm`**：仅当 `embedding_layer_norm=true` 才创建（[olmo/model.py:1140-1141](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1140-L1141)），并在 forward 中紧跟词嵌入使用（[olmo/model.py:1320-1322](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1320-L1322)）。
4. **QK norm（`q_norm` / `k_norm`）**：仅当 `attention_layer_norm=true` 才创建（[olmo/model.py:432-441](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L432-L441)），前向中在注意力内部逐头应用（[olmo/model.py:603-605](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L603-L605)）。
5. 归一化层的**位置**（pre-norm / post-norm）由 `norm_after` 决定，属于 block 形态话题，u3-l5 详讲。

#### 4.3.3 源码精读

**`LayerNormType` 枚举**（[olmo/config.py:169-184](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L169-L184)）：

```python
class LayerNormType(StrEnum):
    default = "default"          # 等价 PyTorch 内置实现
    low_precision = "low_precision"  # 默认实现的低精度版本
    rms = "rms"                  # RMSNorm；配合 torch.compile 大概率最快
```

三个取值与 4.1.3 `build` 工厂的三个分支一一对应。`rms` 的文档字符串特别注明它是 `torch.compile` 下的最快实现——官方配置全部选择它。

**`ModelConfig` 上的归一化字段**：

- `layer_norm_type`（[olmo/config.py:360-363](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L360-L363)）：归一化实现的选择开关，默认 `default`。
- `layer_norm_with_affine`（[olmo/config.py:365-371](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L365-L371)）：文档字符串写得很精确——它只影响「前向中紧跟线性层的归一化」，即除 QK norm 之外的一切；QK norm 由 `attention_layer_norm_with_affine` 单独控制。这正是 4.1 三态开关的设计动机：两类构建点一个传 `None`、一个显式传值，让两个开关各管一摊。
- `layer_norm_eps`（[olmo/config.py:373](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L373)）：默认 `1e-5`。
- `attention_layer_norm`（[olmo/config.py:339-342](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L339-L342)）与 `attention_layer_norm_with_affine`（[olmo/config.py:375-378](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L375-L378)）：QK norm 的总开关与 affine 开关，文档注明该机制可帮助稳定训练。
- `embedding_layer_norm`（[olmo/config.py:355-358](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L355-L358)）：嵌入层归一化开关。
- `include_bias`（[olmo/config.py:385-390](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L385-L390)）与 `bias_for_layer_norm`（[olmo/config.py:392-398](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L392-L398)）：bias 的两级决定链，4.1 已分析。

**QK norm 的构建细节**（[olmo/model.py:432-441](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L432-L441)）值得单独看一眼，因为它用到了 `size` 参数：

```python
if config.attention_layer_norm:
    self.k_norm = LayerNormBase.build(
        config,
        size=(config.d_model // config.n_heads) * config.effective_n_kv_heads,
        elementwise_affine=config.attention_layer_norm_with_affine,
    )
    self.q_norm = LayerNormBase.build(config, elementwise_affine=config.attention_layer_norm_with_affine)
```

- `q_norm` 不传 `size` → 归一化整条 Q 向量（\(n_{heads} \times head_{dim} = d\_model\)）。
- `k_norm` 传了 `size` → 在 GQA/MQA 下 K 向量更短（`effective_n_kv_heads × head_dim`），必须按实际长度归一化（`effective_n_kv_heads` 的推导见 u3-l1）。
- 两者都**显式**传 `elementwise_affine`，因此完全绕过 `layer_norm_with_affine`——呼应字段文档「To turn off affines for QK norms as well, set `attention_layer_norm_with_affine`」。

**真实配置对账**。tiny 配置（[configs/tiny/OLMo-20M.yaml:23-27](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L23-L27)）：

```yaml
layer_norm_type: rms
layer_norm_with_affine: true
layer_norm_eps: 1e-6
bias_for_layer_norm: false
attention_layer_norm_with_affine: false
```

结合上面的字段表逐行翻译：模型里所有 norm 都是 `RMSLayerNorm`；带 weight、不带 bias（`bias_for_layer_norm: false` 且 `include_bias: false`，见 [configs/tiny/OLMo-20M.yaml:21](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L21)）；eps 为 `1e-6`。官方 7B 配置（[configs/official-1124/OLMo2-7B-stage1.yaml:18-23](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-1124/OLMo2-7B-stage1.yaml#L18-L23)）在此基础上把 `attention_layer_norm` 与其 affine 都设为 `true`——7B 额外启用了 QK norm 来稳定更大规模的训练。

#### 4.3.4 代码实践

**实践目标**：用配置矩阵把「字段组合 → 实现形态」的映射跑一遍，并对照 tiny 配置验证你能读懂真实 YAML。

**操作步骤**：保存以下脚本为 `config_matrix.py` 并运行。

```python
# 示例代码：config_matrix.py
from olmo.config import ModelConfig, LayerNormType
from olmo.model import LayerNormBase

cases = [
    ("全默认", {}),
    ("rms", {"layer_norm_type": LayerNormType.rms}),
    ("rms + 无 LN bias（tiny 同款）",
     {"layer_norm_type": LayerNormType.rms, "bias_for_layer_norm": False}),
    ("rms + 无 affine",
     {"layer_norm_type": LayerNormType.rms, "layer_norm_with_affine": False}),
]
for label, kw in cases:
    cfg = ModelConfig(d_model=64, n_heads=4, init_device="cpu", **kw)
    m = LayerNormBase.build(cfg)
    print(f"{label:32s} -> {type(m).__name__:12s} "
          f"weight={m.weight is not None}, bias={m.bias is not None}")

# 5）显式传参优先于回退开关（QK norm 的传参方式）
cfg = ModelConfig(d_model=64, n_heads=4, init_device="cpu",
                  layer_norm_type=LayerNormType.rms, layer_norm_with_affine=False)
m = LayerNormBase.build(cfg, elementwise_affine=True)   # 模拟 attention_layer_norm_with_affine=True
print("with_affine=False 但显式 elementwise_affine=True ->",
      "weight=", m.weight is not None, "bias=", m.bias is not None)

# 对照 tiny 配置逐项翻译
print("\n按 tiny 配置构建：")
tiny = ModelConfig(d_model=256, n_heads=8, init_device="cpu",
                   layer_norm_type=LayerNormType.rms,
                   layer_norm_with_affine=True,
                   layer_norm_eps=1e-6,
                   bias_for_layer_norm=False,
                   include_bias=False)
m = LayerNormBase.build(tiny)
print(type(m).__name__, "weight=", m.weight is not None,
      "bias=", m.bias is not None, "eps=", m.eps)
```

**需要观察的现象**：

- 全默认 → `LayerNorm`，weight、bias 齐全。
- `rms` → `RMSLayerNorm`，weight、bias 齐全。
- `rms + bias_for_layer_norm=False` → `RMSLayerNorm`，**只有 weight**（bias 消失）。
- `rms + layer_norm_with_affine=False` → `RMSLayerNorm`，weight、bias 全无。
- 步骤 5：虽然 `layer_norm_with_affine=False`，显式传 `elementwise_affine=True` 后 weight/bias 仍然出现——这就是 QK norm 的传参方式，验证显式传参优先于回退开关。

**预期结果**：输出与上表完全吻合；最后按 tiny 字段构建的层应是 `RMSLayerNorm`、`weight=True`、`bias=False`、`eps=1e-6`，与 [configs/tiny/OLMo-20M.yaml:21-27](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L21-L27) 的语义一致。具体输出待本地验证。

#### 4.3.5 小练习与答案

**练习 1**：想要「weight 有、bias 无」的 RMS 归一化，应该怎么配置？这有没有真实出处？

> **答案**：`layer_norm_type: rms` + `layer_norm_with_affine: true` + `bias_for_layer_norm: false`（Linear 的 `include_bias: false` 也会经继承路径得到同样结果，但显式写 `bias_for_layer_norm` 更清晰）。tiny 配置与官方 OLMo2-7B/13B 配置正是这个组合：RMSNorm 公式本身不需要 bias，保留 weight 让网络保留逐特征的缩放能力。

**练习 2**：把 `layer_norm_with_affine` 设为 `false`，模型结构会发生什么？哪些 norm 不受影响？

> **答案**：所有以 `elementwise_affine=None`（即不传）方式构建的归一化层——block 内 `attn_norm` / `ff_norm`、`ln_f`、`emb_norm`——都会退化成无参数的纯归一化（`weight`、`bias` 均为 `None`，前向只是缩放）。QK norm 不受影响，因为它的构建点显式传了 `attention_layer_norm_with_affine`，只有该开关能控制它。

**练习 3**：tiny 配置与官方 7B 配置在归一化上的差异是什么？为什么大模型要开 QK norm？

> **答案**：tiny（[configs/tiny/OLMo-20M.yaml:19](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L19)、[27](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L27)）关闭 `attention_layer_norm`；官方 7B（[configs/official-1124/OLMo2-7B-stage1.yaml:22-23](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-1124/OLMo2-7B-stage1.yaml#L22-L23)）开启 QK norm 且带 affine。两者的共同点是 rms、`eps=1e-6`、无 LN bias。QK norm 直接约束注意力的 query/key 分布，字段文档（[olmo/config.py:339-342](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L339-L342)）写明其目的在于稳定训练；模型越大，注意力 logits 越容易随深度放大，这个额外的约束就越有价值。

## 5. 综合实践

**任务：审计一个真实 tiny 模型的全部归一化层。** 把本讲三块知识串起来——用 `ModelConfig.load` 从真实 YAML 取配置、构建完整 OLMo 模型、盘点所有 `LayerNormBase` 实例，再用手工公式做数值复核。

**操作步骤**：

```python
# 示例代码：audit_tiny_norms.py
import torch
from collections import Counter
from olmo.config import ModelConfig
from olmo.model import OLMo, LayerNormBase

# 1) 从真实配置文件取 model 段（key 参数的用法见 u1-l4）
cfg = ModelConfig.load("configs/tiny/OLMo-20M.yaml", key="model")
cfg.init_device = "cpu"

# 2) 构建模型并盘点归一化层
model = OLMo(cfg)
norms = {n: m for n, m in model.named_modules() if isinstance(m, LayerNormBase)}
print("归一化层总数:", len(norms))   # 预期 2 * n_layers + 1（tiny 的 n_layers=8 → 17）
print("类型分布:", Counter(type(m).__name__ for m in norms.values()))
print("出现的名字:", sorted(norms))

# 3) 逐项校验 tiny 配置的约定（对照 configs/tiny/OLMo-20M.yaml 第 21-27 行）
for name, m in norms.items():
    assert type(m).__name__ == "RMSLayerNorm", (name, type(m))
    assert m.eps == 1e-6, name                  # layer_norm_eps: 1e-6
    assert m.weight is not None, name           # layer_norm_with_affine: true
    assert m.bias is None, name                 # include_bias/bias_for_layer_norm: false
print("校验通过：全部为 weight-only 的 RMSLayerNorm，eps=1e-6")

# 4) 用手工公式逐位复核 ln_f
ln_f = model.transformer.ln_f
x = torch.randn(2, 16, cfg.d_model)
with torch.no_grad():
    var = x.pow(2).mean(-1, keepdim=True)
    y_manual = ln_f.weight * x * torch.rsqrt(var + ln_f.eps)
torch.testing.assert_close(ln_f(x), y_manual)
print("ln_f 与手工 RMSNorm 公式逐位一致")
```

**需要观察的现象与预期结果**：

1. 归一化层总数为 **17**：8 个 block × (`attn_norm` + `ff_norm`) + 1 个 `ln_f`。由于 tiny 的 `attention_layer_norm: false`、`embedding_layer_norm` 未开启，所以没有 QK norm 和 `emb_norm`——你应当能从 4.3.2 的五类构建点推出这个数字，而不是靠运行背诵。
2. 类型分布全部为 `RMSLayerNorm`；名字形如 `transformer.blocks.0.attn_norm`、`transformer.ln_f` 等。
3. 三条断言全部通过，说明你已能从 YAML 字段直接预测每个 norm 的形态。
4. `assert_close` 通过——真实模型里的 `ln_f` 就是 4.2.1 的公式。

**进一步实验（可选）**：把脚本第 2 步之前加一行 `cfg.attention_layer_norm = True` 再重建模型（等价写法是 `ModelConfig.load(..., key="model", overrides=["attention_layer_norm=true"])`——注意 `load` 先按 `key` 截取 `model` 段再合并 overrides，见 [olmo/config.py:139-145](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L139-L145)，所以 dotlist 里不要带 `model.` 前缀）。归一化层总数应增加 `2 * n_layers`（每个 block 多出 `q_norm` 与 `k_norm`），且 `k_norm.normalized_shape` 等于 `(d_model // n_heads) * n_kv_heads` 而非 `d_model`——呼应 4.3.3 对 `size` 参数的分析。运行本实践需要安装好项目依赖，脚本在纯 CPU 上即可运行，具体输出待本地验证。

## 6. 本讲小结

- **模板方法**：`LayerNormBase` 把「参数怎么建」写死在基类，`forward` 留白给子类；`LayerNorm` 与 `RMSLayerNorm` 只需要各写一个前向函数。
- **三态开关**：`elementwise_affine=True/False/None` 分别表示强制带参、强制无参、回退到 `layer_norm_with_affine`；QK norm 走显式传参，普通 norm 走回退，两个 affine 开关各管一摊。
- **工厂陷阱**：`build` 是基类 classmethod，`LayerNorm.build(config)` 不保证返回 `LayerNorm`——返回什么完全由 `config.layer_norm_type` 决定。
- **公式差异**：标准 LN 减均值、除标准差、带 bias；RMSNorm 不减均值、除均方根、通常无 bias。两者 eps 都加在方差上（根号内）。OLMo 的 RMS 实现把统计量锁在 float32 计算，仿射在原 dtype 进行。
- **配置即形态**：`layer_norm_type` + `layer_norm_with_affine` + `layer_norm_eps` + `bias_for_layer_norm`（→ `include_bias`）四组字段就能完全确定模型中每个归一化层的实现类、参数与数值行为；官方配置选择的是「weight-only RMSNorm，eps=1e-6」，7B 以上再叠加 QK norm。
- **bias 两级决定链**：`bias_for_layer_norm` 优先、`None` 时继承 `include_bias`，独立开关的由来是 ROCm 平台的历史 crash 规避。

## 7. 下一步学习建议

本讲搞定的是「每个 norm 内部怎么算」，下一讲 **u3-l3（位置信息：RoPE、学习式位置嵌入与 ALiBi）**继续沿 block 自顶向下：你会看到 OLMo 如何在 RoPE / 学习式位置嵌入 / ALiBi 三者中互斥地选一，以及 `RotaryEmbedding` 的旋转实现。随后 **u3-l4** 进入注意力内部——届时你会再次遇到本讲的 `q_norm` / `k_norm` 在注意力计算中的实际应用位置。如果你想提前热身，可以先跑综合实践里的「进一步实验」，把 `attention_layer_norm` 打开，为下一讲做铺垫。
