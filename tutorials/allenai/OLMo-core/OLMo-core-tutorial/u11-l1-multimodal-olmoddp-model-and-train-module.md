# MultimodalOLMoDDPModel 与多模态训练模块：损失分组、冻结与 document mode

## 1. 本讲目标

本讲打开 OLMo 3.5 视觉对齐训练（提交 #936）的**模型层与训练模块层**。学完后你应该能够：

1. 跟踪 `MultimodalOLMoDDPModel.forward` 中「图像特征注入 → 按 `loss_masks` 加权的 response-only CE + z-loss」的完整计算路径，并说出它的三个分支各在什么条件下触发（多模态损失 / 纯文本损失 / 只返回 logits）。
2. 解释 KDA 循环语言模型下的 **document mode**：`example_ids` 如何推导出文档长度与边界（`doc_lens` → `cu_doc_lens`）、为什么 sibling-branch 打包会被拒绝、数据侧的 `annotation_sampling="one"` 如何规避这个问题。
3. 说明 **损失分组归一化**（joint 阶段文本/视觉 0.35/0.65 加权的全局均值损失）的数学形式，以及它与「逐 token 混合归一化」的差别。
4. 说出 `MultimodalOLMoDDPTrainModule` 覆写了 `OLMoDDPTrainModule` 的哪些**惰性钩子**（`_frozen_model_param_state_dict`、`_batch_auxiliary_loss_kwargs`、`_optimizer_state_dict_for_load/after_load`、`config.py` 的 `_build_train_module`、`_olmo_ddp_compatible` 白名单），分别解决什么问题。
5. 解释**参数冻结**如何贯穿对齐训练的三个阶段：`freeze_params` 模式匹配、冻结参数写入 checkpoint 的 `frozen_model.*` 键、以及 `RoutedExperts.apply_ep` 修复后冻结专家的 `requires_grad` 如何被保留。

## 2. 前置知识

本讲是高级单元，默认你已读过以下讲义（只做要点回顾，不展开）：

- **u10-l3（视觉编码器与多模态模型组件）**：`MultimodalLM` 在 LM 外自行查 embedding，把连接器输出的图像特征用 `+=` 叠加到 `<im_patch>` 占位上，并用 or/and 掩码实现「图像 token 双向注意、文本保持因果」。当 `lm` 是 `OLMoDDPModelConfig` 时，`MultimodalLMConfig.build()` 会改而返回本讲的主角 `MultimodalOLMoDDPModel`。
- **u6-l2（TransformerTrainModule）**：训练模块是与 Trainer 的「合同」，`train_batch/eval_batch/optim_step` 按固定节奏被调用；损失以 sum 归约再除以有效 token 数，使梯度与 micro-batch 划分无关。
- **u7-l1（数据并行）**：DDP/FSDP/HSDP 共享「同步后梯度 = 各 rank 平均」契约，因此损失除数必须与梯度平均配套（#957 的全局 token 归一化）。
- **u10-l9（OLMoDDP 融合路径）**：`OLMoDDPModel` 把参数物化、前向/反向精度、权重同步都收进自己的运行时表面（runtime surface）；训练模块只通过这一个小表面与模型对话。#936 在这个表面上留了五个**默认恒等**的惰性扩展钩子，文本路径零改动——本讲讲的正是多模态子类如何消费这些钩子。

另外补充两个本讲直接用到的背景概念：

- **KDA（Kimi Delta Attention）**：一种线性循环（recurrent）序列混合器。它的状态沿序列推进，**无法施加任意的注意力掩码**——它靠在「文档边界」处重置状态来隔离打包在一起的不同样本。OLMo 3.5 的语言模型混合使用 KDA 层与少量注意力层。
- **response-only 损失**：对齐阶段只对「回答」token 计损失（prompt、图像 token 不计），数据管线用浮点 `loss_masks`（每 token 一个权重，0 表示不计损）表达，并且 `labels`/`loss_masks` 已在数据侧完成 next-token 对齐（预移位），训练代码不再左移。
- **sibling-branch 打包**：u10-l4 讲过的逐实例数据管线允许「一图多标注」共享前缀、各回答分支相互隔离地打进一个序列，隔离手段是 `subsegment_ids` 掩码（前缀用 `ATTEND_ALL_SUBSEGMENT_ID = 10000` 标记，见 [src/olmo_core/data/multimodal/sequence_builder.py:31](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/sequence_builder.py#L31)）。本讲会解释为什么 document mode 拒绝它。

## 3. 本讲源码地图

| 文件 | 角色 |
| --- | --- |
| [src/olmo_core/nn/vision/multimodal.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py) | 多模态模型本体：`MultimodalLMConfig`（含 molmo2 尺寸工厂与 build 分发）、`MultimodalLM`（图像注入 + 掩码）、`MultimodalOLMoDDPModel`（本讲主角，1258 行文件的后 300 行）、document mode 工具 `has_sibling_branches` / `document_lengths_from_example_ids` |
| [src/olmo_core/train/train_module/transformer/multimodal_train_module.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py) | 两个训练模块：`MultimodalTransformerTrainModule`（stage-1，DDP/FSDP/HSDP）与 `MultimodalOLMoDDPTrainModule`（对齐训练，DP+EP）；损失分组归一化 `_normalize_loss_groups`；冻结与 checkpoint 适配 |
| [src/olmo_core/train/train_module/transformer/ddp_train_module.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/ddp_train_module.py) | 文本侧 `OLMoDDPTrainModule`：本讲只看它的四个惰性钩子默认实现、`_is_olmo_ddp_compatible` 白名单与各钩子的调用点 |
| [src/olmo_core/train/train_module/transformer/config.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/config.py) | `OLMoDDPTrainModuleConfig.build()` 拆出的 `_build_train_module` 工厂钩子 |
| [src/olmo_core/nn/moe/v2/routed_experts.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/moe/v2/routed_experts.py) | MoE v2 的 `RoutedExperts.apply_ep`：专家并行物化时保留冻结状态的修复 |
| [docs/source/guides/vision_alignment.md](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/docs/source/guides/vision_alignment.md) | 视觉对齐训练官方指南：三阶段可训练组件、学习率、joint 的 0.35/0.65、document mode 说明（注意实际路径在仓库根的 `docs/` 下，不是 `src/docs/`） |
| [src/test/train/train_module/transformer/group_loss_test.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/train/train_module/transformer/group_loss_test.py) | 分组损失的 CPU 回归测试：单进程参照、双 rank gloo 累积、非法输入协同报错、配置往返 |
| [src/olmo_core/nn/functional/cross_entropy_loss.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/functional/cross_entropy_loss.py) | `weighted_cross_entropy_loss`：浮点加权 CE 与 z-loss 的底层实现 |
| [src/olmo_core/data/utils.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/utils.py) | `get_cumulative_document_lengths`：`doc_lens` → `cu_doc_lens` 的下游换算 |

## 4. 核心概念与源码讲解

### 4.1 MultimodalOLMoDDPModel：把多模态模型装进 OLMoDDP 的适配层

#### 4.1.1 概念说明

u10-l3 已经讲过 `MultimodalLM`（视觉塔 + 连接器 + LM，图像特征叠加到 `<im_patch>` 占位）。当其中的 LM 是 **OLMoDDP 模型**（MoE v2 的融合训练路径，u10-l9）时，直接拿 `MultimodalLM` 去训练会遇到一个结构性矛盾：

- OLMoDDP 训练模块（`OLMoDDPTrainModule`）只认 `OLMoDDPModel`——它通过一个**运行时表面**（`tbo`、`apply_dp`、`init_weights`、`post_batch`……）与模型对话，并假设这个表面就挂在模型根上。
- 多模态模型 = LM + 视觉塔 + 连接器，是一个更大的 wrapper；若让 OLMoDDP 只包住 LM，视觉塔和连接器就游离在数据并行之外，梯度无法归约。

`MultimodalOLMoDDPModel` 就是解决这个矛盾的**适配器**：它继承 `MultimodalLM` 保持组合性，把 OLMoDDP 的运行时表面**转发**给内部的 LM，并在 `apply_dp` 时把**整个多模态模型**（视觉塔、连接器、LM）一起包进 LM 的 MultiGroupDDP。注意它**刻意不暴露 TP/PP/CP**——类文档字符串写得直白：多模态掩码与图像 embedding 需要每个 rank 持有完整序列（[multimodal.py:957-962](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L957-L962)）。

它还自带多模态训练目标：给定 `labels` 与浮点 `loss_masks`，forward 自己算「按权重加权的 response-only 交叉熵 + 同权重的 z-loss」，而不是把损失计算下放给 LM。

#### 4.1.2 核心流程

模型的构建分发在 Config 层完成：

```text
MultimodalLMConfig.build()
    ├── lm 是 OLMoDDPModelConfig ──► MultimodalOLMoDDPModel(cfg)
    └── 否则                      ──► MultimodalLM(cfg)
```

`MultimodalOLMoDDPModel.forward(input_ids, labels, loss_masks, ...)` 的三分支决策：

```text
labels is None?
 ├── 是 ──► 委托父类：返回 logits（或 response_logits_only=True 时只返回计损位置 logits）
 └── 否 ── loss_masks is None?
          ├── 是（纯文本批，如下游评测器）──► 委托父类：LM 的普通逐 token CE
          │                                    （用 LM 侧除数与 reduction）
          └── 否（多模态批）────────────────► 自算加权损失：
                1. 强制 loss_reduction == "sum"（否则 ValueError）
                2. response_mask = loss_masks > 0
                3. response_logits_only=True 取 (N_response, vocab) logits
                4. ce, z = weighted_cross_entropy_loss(logits, flat_labels,
                       flat_weights, ...)
                5. ce /= loss_weight_div_factor; z 同除
                6. 返回 LMOutputWithLoss(loss = ce + z)
```

除数约定（docstring 给出的公式）：

\[ \mathrm{ce} = \frac{\sum_i \mathrm{loss\_masks}_i \cdot \mathrm{CE}(\mathrm{logits}_i, \mathrm{labels}_i)}{\mathrm{loss\_weight\_div\_factor}} \]

训练模块传入的 `loss_weight_div_factor` = **全局权重和 ÷ DP world size**。于是 DDP 梯度平均（乘 \(1/\text{world size}\) 再对 rank 求和）之后，有效除数恰好还原为全局权重和——与 #957 的全局 token 归一化同一思路（u7-l1），只是「有效 token 数」换成了「有效损失权重和」。z-loss 用同一套权重；router 辅助损失保留自己的除数（`router_loss_div_factor`，见 4.4）。

#### 4.1.3 源码精读

**构建分发**——`build()` 按 LM 的配置类型选择类，这就是「同一个 Config，两条训练路径」的入口（[multimodal.py:324-336](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L324-L336)）：

```python
def build(self, init_device: str = "cpu") -> "MultimodalLM":
    from olmo_core.nn.transformer import OLMoDDPModelConfig
    if isinstance(self.lm, OLMoDDPModelConfig):
        return MultimodalOLMoDDPModel(self, init_device=init_device)
    return MultimodalLM(self, init_device=init_device)
```

**适配器标记与类型检查**——`_olmo_ddp_compatible = True` 是给 4.4 节 `_is_olmo_ddp_compatible` 白名单看的标记；构造函数再确认 LM 确实是 `OLMoDDPModel`（[multimodal.py:977-987](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L977-L987)）：

```python
class MultimodalOLMoDDPModel(MultimodalLM):
    _olmo_ddp_compatible = True

    def __init__(self, cfg: MultimodalLMConfig, init_device: str = "cpu"):
        super().__init__(cfg, init_device=init_device)
        if not isinstance(self.lm, OLMoDDPModel):
            raise TypeError(...)
```

**不支持的并行维度直接拒绝**，而不是静默忽略（[multimodal.py:1064-1074](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L1064-L1074)）：

```python
def apply_cp(self, *args, **kwargs) -> None:
    raise NotImplementedError("Context parallelism is not supported for multimodal OLMoDDP")

def apply_pp(self, *args, **kwargs) -> None:
    raise NotImplementedError("Pipeline parallelism is not supported for multimodal OLMoDDP")
```

**关键的 root_module 转发**：u10-l9 提过 `OLMoDDPModel` 的 `_cast_to_fwd_bwd_precision()` / `apply_dp()` 在 #936 后多了可选 `root_module` 参数——模型嵌在更大 wrapper 里时，cast/包装要作用于**整个根**。多模态模型正是那个 wrapper（[multimodal.py:1088-1098](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L1088-L1098)）：

```python
def _cast_to_fwd_bwd_precision(self, root_module=None) -> None:
    self._olmo_lm._cast_to_fwd_bwd_precision(self if root_module is None else root_module)

def apply_dp(self, *args, **kwargs):
    """Wrap the complete multimodal model (not just the LM) in data parallelism."""
    return self._olmo_lm.apply_dp(*args, root_module=self, **kwargs)
```

即：DP 包装的**根是整个多模态模型**，视觉塔与连接器的梯度因此也进入 MultiGroupDDP 的归约路径；精度 cast（KDA 衰减参数保 FP32 的规则，u10-l9）同样覆盖视觉塔与连接器。

**forward 的三分支**（[multimodal.py:1200-1223](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L1200-L1223)）：先 `del router_token_mask`（见下），再按 labels / loss_masks 的有无分流：

```python
del router_token_mask
if labels is None:
    return super().forward(input_ids, loss_masks=loss_masks,
                           response_logits_only=response_logits_only, **kwargs)
if loss_masks is None:
    # A text-only batch (e.g. a downstream evaluator's) ...
    return super().forward(input_ids, labels=labels, ignore_index=ignore_index, ...)
```

**加权损失主体**（[multimodal.py:1224-1257](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L1224-L1257)）：

```python
if loss_reduction != "sum":
    raise ValueError(...)
labels = labels.to(self.lm.device)
response_mask = loss_masks > 0
logits = super().forward(input_ids, loss_masks=loss_masks,
                         response_logits_only=True, **kwargs)   # (N_response, vocab)
flat_labels = labels.reshape(-1)[response_mask.reshape(-1)]
flat_weights = loss_masks.reshape(-1)[response_mask.reshape(-1)]
ce_loss, z_loss = weighted_cross_entropy_loss(
    logits, flat_labels, flat_weights, ignore_index=ignore_index,
    compute_z_loss=z_loss_multiplier is not None, z_loss_multiplier=z_loss_multiplier or 0.0)
...
loss = ce_loss if z_loss is None else ce_loss + z_loss
```

底层的 `weighted_cross_entropy_loss` 很直白：逐 token CE 与权重的点积（[cross_entropy_loss.py:92-104](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/functional/cross_entropy_loss.py#L92-L104)）：

```python
per_token = F.cross_entropy(logits, labels, ignore_index=ignore_index, reduction="none")
ce_loss = torch.dot(per_token, loss_weights)
z_weights = (labels != ignore_index).to(logits.dtype) * loss_weights
z_loss = torch.dot(logits.logsumexp(-1).pow(2), z_weights) * z_loss_multiplier
```

**router_token_mask 为什么被丢弃**（[multimodal.py:1195-1198](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L1195-L1198) 与类文档 [multimodal.py:970-975](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L970-L975)）：这个掩码只喂给训练模块做 router 损失除数与数据指标；LM 内部的路由器**看到每个位置**，所以负载均衡与 z-loss 统计把打包 padding 也计入了。bridge 阶段因此把负载均衡损失权重置零（见 4.3 的实践部分），这一点在 LM 本身开始训练（perception/joint 与中训）时才需要修正回来。

#### 4.1.4 代码实践

**实践目标**：用最小张量验证「加权 CE = 逐 token CE × 权重的点积」，并体会 `loss_weight_div_factor` 的除法含义。

**操作步骤**（示例代码，CPU 即可；需已按 u1-l2 安装 `pip install -e '.[all]'`）：

```python
# 文件名建议：scratch/weighted_ce_check.py（放在仓库外或临时目录，勿写入库内）
import torch
import torch.nn.functional as F
from olmo_core.nn.functional import weighted_cross_entropy_loss

torch.manual_seed(0)
logits = torch.randn(6, 11)                                        # 6 个 response 位置、11 词表
labels = torch.tensor([3, 1, 4, 1, 5, 9])
weights = torch.tensor([0.0, 0.5, 0.5, 1.0, 1.0, 0.25])           # 浮点权重，0 不计损

ce, z = weighted_cross_entropy_loss(
    logits, labels, weights, compute_z_loss=True, z_loss_multiplier=1e-4
)

# 手工参照：逐 token CE 乘权重再求和
per_token = F.cross_entropy(logits, labels, reduction="none")
manual = torch.dot(per_token, weights)

print("ce      =", ce.item())
print("manual  =", manual.item())
print("z-loss  =", z.item())
print("每权重均值 =", (ce / weights.sum()).item())
```

**需要观察的现象**：

1. `ce` 与 `manual` 完全一致（都等于 \(\sum_i w_i \cdot \mathrm{CE}_i\)）。
2. `ce / weights.sum()` 才是训练日志里那种「均值」量纲——这正是 forward 里除以 `loss_weight_div_factor` 做的事。

**预期结果**：两组数值逐位相等（同一公式）；具体数值取决于随机种子，「待本地验证」实际打印值。

**另一个分支观察任务**：对照 [multimodal.py:1200-1223](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L1200-L1223) 写一张三分支决策表（输入组合 → 走哪条路 → 损失由谁算），检验自己是否真的理解了分流条件。

#### 4.1.5 小练习与答案

**练习 1**：为什么 `MultimodalOLMoDDPModel.forward` 要求 `loss_reduction == "sum"`，而普通 `Transformer.forward` 接受 `"mean"`？

**答案**：加权损失是先对全批求加权和、再除以全局权重除数的；"mean" 的除法语义与「除数来自另一个张量（`loss_weight_div_factor`）」冲突。除法必须由训练模块在拿到跨 rank 归约后的全局量统一执行，模型内只产出 sum。

**练习 2**：如果 bridge 阶段把 `apply_dp` 改成只包 LM（不传 `root_module=self`），会发生什么？

**答案**：视觉塔与连接器不会被 MultiGroupDDP 包装，它们的梯度不参与归约、其参数也不进 OLMoDDPOptimizer 的扁平回写缓冲；同时 FSDP 式的通信锁步（u10-l3 提过的 `h + 0.0 * image_features.sum()` 那类技巧所服务的目标）失效，各 rank 的集合通信不再对齐。所以适配器必须把**整个模型**作为 DP 的根。

**练习 3**：`encode_images` 为什么在子类里要先把像素 cast 到视觉塔参数的 dtype（[multimodal.py:989-1002](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L989-L1002)）？

**答案**：OLMoDDP 训练模块会把整个包装模型 cast 到训练 dtype（比如 bf16），而 collator 送来的像素是 float32；不 cast 的话 dtype 不匹配会报错。当塔本身就用该 dtype 运行时，这次 cast 是 no-op。

### 4.2 document mode：example_ids 如何变成文档边界

#### 4.2.1 概念说明

u10-l3 的 `MultimodalLM` 用 **or/and 掩码**隔离打包样本：图像 token 互相双向注意、文本保持因果、不同 `example_ids` 互不可见、sibling 分支用 `subsegment_ids` 掩码隔离。这一切的前提是注意力层**能施加掩码**。

KDA 循环混合器做不到这一点。它没有「掩码」这个概念，只能**在文档边界处重置循环状态**；配套的注意力层则走 varlen 内核（`cu_doc_lens`）按文档切分。于是 #936 给 `MultimodalLM` 增加了 **document mode**：

- 打包样本的隔离不再靠掩码，而靠「每个打包 example = 一个文档」的边界声明；
- forward **完全不发**注意力掩码与位置（`position_ids`），RoPE 对这类 LM 也不适用；
- 图像 token 退化为**和文本一样因果**（不再双向）。

边界信息从哪来？数据加载器已经为每个打包序列提供了逐 token 的 `example_ids`（u10-l4 讲过：装箱时每个 example 一个 id，padding 用 -1）。`document_lengths_from_example_ids` 把它换算成 KDA/varlen 内核要的 `doc_lens`；下游再用 `get_cumulative_document_lengths` 得到 `cu_doc_lens`。

代价是：**sibling-branch 打包不可用了**。分支隔离本质需要掩码（`subseg_q <= subseg_k` 那套规则），document mode 没有掩码可给。数据侧的解法是多标注源设 `annotation_sampling="one"`——每条样本按 seed/row/epoch 确定性地只保留一条标注，从源头消灭分支（见 u11-l3 与指南 [vision_alignment.md:74-88](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/docs/source/guides/vision_alignment.md#L74-L88)）。

#### 4.2.2 核心流程

**模式判定**（惰性、带缓存）：`uses_document_boundaries()` 遍历 LM 的子模块，任何一个 `KimiDeltaAttention` 都触发 document mode（[multimodal.py:372-390](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L372-L390)）。

**forward 内的 document mode 分支**（[multimodal.py:699-718](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L699-L718)）：

```text
uses_document_boundaries() == True
 ├── subsegment_ids 存在且 has_sibling_branches(...) ──► ValueError（拒绝 sibling 分支）
 ├── subsegment_ids = None（打包器总会发它，但无分支时它不携带额外信息）
 ├── position_ids = None（循环混合器无位置，注意力层无 RoPE）
 └── doc_lens, max_doc_lens = document_lengths_from_example_ids(example_ids)
      kwargs["doc_lens"], kwargs["max_doc_lens"] = ...   # 传给 LM
```

**`document_lengths_from_example_ids` 的形状变化链**（本讲综合实践的主线）：

```text
example_ids (B, S) 逐 token 打包样本 id（-1 = padding）
   │  逐行：change = [True, row[1:] != row[:-1]]        # 标记每段 run 的起点
   │  starts = run 起点下标；ends = starts 右移一位 + [S] # 每段 [start, end)
   │  校验：len(starts) == len(unique(row))              # 不等 ⇒ 同一 id 出现在两段
   │        ⇒ ValueError：交错 = sibling-branch 打包
   ▼
lengths: List[List[int]]  每行各文档长度（含尾部 padding 段）
   │  max_docs = 各行文档数的最大值
   ▼
doc_lens (B, max_docs) int32，零填充
max_doc_lens: List[int] 每行最长文档（内核启动参数，须为 Python int）
   │  下游：get_cumulative_document_lengths(doc_lens)
   ▼
cu_doc_lens: 1D int32，长度 1 + 文档总数                    # KDA / varlen 内核的边界
```

注意两个细节：每段的长度之和恰为序列长 S（padding 段也是「一个文档」，与真实样本隔离）；读取在 CPU 上做，因为 `max_doc_lens` 要当 Python 整数传给内核。

#### 4.2.3 源码精读

**document mode 分支本体**（[multimodal.py:699-718](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L699-L718)）——注释说得很清楚：打包器对无分支样本也总是发 `subsegment_ids`（常量 id），所以只有**真有 sibling 分支**的批才被拒绝：

```python
document_mode = self.uses_document_boundaries()
if document_mode:
    if subsegment_ids is not None and has_sibling_branches(subsegment_ids, example_ids):
        raise ValueError(
            "Sibling-branch packing (`subsegment_ids` with several branches in one "
            "example) needs an attention mask, which the LM's recurrent sequence mixers "
            "cannot apply; pack one document per example instead.")
    subsegment_ids = None
    position_ids = None
    doc_lens, max_doc_lens = document_lengths_from_example_ids(
        example_ids if example_ids is not None else torch.zeros_like(input_ids))
    kwargs["doc_lens"] = doc_lens
    kwargs["max_doc_lens"] = max_doc_lens
```

**`has_sibling_branches`**（[multimodal.py:882-904](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L882-L904)）：逐 example 数 `subsegment_ids` 的去重值，剔除共享前缀的 `ATTEND_ALL_SUBSEGMENT_ID`，剩下一个以上就是 sibling 分支：

```python
ids = torch.unique(row_subseg[row_examples == example])
if int((ids != ATTEND_ALL_SUBSEGMENT_ID).sum()) > 1:
    return True
```

**`document_lengths_from_example_ids`**（[multimodal.py:907-948](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L907-L948)）核心几行：

```python
change = torch.ones(row.numel(), dtype=torch.bool)
change[1:] = row[1:] != row[:-1]
starts = torch.nonzero(change, as_tuple=False).flatten()
ends = torch.cat([starts[1:], torch.tensor([row.numel()])])
if len(starts) != len(torch.unique(row)):
    raise ValueError(
        "example_ids must be contiguous per example (one document each); interleaved "
        "ids indicate sibling-branch packing, which needs attention masks")
lengths.append((ends - starts).tolist())
```

**下游换算**：`get_cumulative_document_lengths` 把 `(B, max_docs)` 的 `doc_lens` 摊平（丢掉零填充）、前缀 0、做前缀和，得到变长内核用的 `cu_doc_lens`（[data/utils.py:395-407](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/utils.py#L395-L407)）：

```python
return torch.cat([
    torch.tensor([0], dtype=torch.int32, device=doc_lens.device),
    torch.cumsum(doc_lens.masked_select(doc_lens != 0), 0, dtype=torch.int32),
])
```

**配方侧的配套**（指南 [vision_alignment.md:74-88](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/docs/source/guides/vision_alignment.md#L74-L88)）：OLMo 3.5 的 LM 混用 KDA 与少量注意力层；document mode 下「图像 token 与文本一样因果」；多标注源（PixMo points、CoSyn pointing）设 `annotation_sampling="one"`，按 seed/row/epoch 确定性采样一条标注，并使用配套的校准权重 `ALIGNMENT_ONE_ANNOTATION_MEAN_LOSS_WEIGHTS`。

#### 4.2.4 代码实践

**实践目标**：亲手验证「连续 example_ids → doc_lens → cu_doc_lens」的形状变化链，以及交错 id 触发的 ValueError。这是本讲综合实践的第一部分，此处先单独跑通。

**操作步骤**（示例代码，仅需 CPU + 安装好的 olmo_core）：

```python
# scratch/doc_mode_check.py
import torch
from olmo_core.nn.vision.multimodal import (
    document_lengths_from_example_ids, has_sibling_branches)
from olmo_core.data.utils import get_cumulative_document_lengths

# ① 每个 example 连续（合法）
contiguous = torch.tensor([
    [0, 0, 0, 1, 1, 2],        # 行 0：三个样本，长度 3/2/1
    [3, 3, -1, -1, -1, -1],    # 行 1：一个样本 + 尾部 padding 段
])
doc_lens, max_doc_lens = document_lengths_from_example_ids(contiguous)
print("doc_lens      =", doc_lens)         # 预期 [[3,2,1],[2,4,0]] (int32)
print("max_doc_lens  =", max_doc_lens)     # 预期 [3, 4]
print("cu_doc_lens   =", get_cumulative_document_lengths(doc_lens))
# 预期 [0, 3, 5, 6, 8, 12]：行 0 三段 3/2/1，行 1 两段 2/4

# ② 交错（非法：同一 id 出现在两段 —— sibling-branch 打包的特征）
interleaved = torch.tensor([[0, 1, 0, 1, 0, 1]])
try:
    document_lengths_from_example_ids(interleaved)
except ValueError as e:
    print("ValueError:", str(e)[:60], "...")

# ③ sibling 分支探测：前缀 10000 不算分支，两个回答 id 才算
example_ids = torch.tensor([[0, 0, 0, 0, 0, 0]])
one_branch = torch.tensor([[10000, 10000, 1, 1, 1, 1]])
two_branch = torch.tensor([[10000, 10000, 1, 1, 2, 2]])
print("one branch ->", has_sibling_branches(one_branch, example_ids))  # False
print("two branch ->", has_sibling_branches(two_branch, example_ids))  # True
```

**需要观察的现象**：

1. `doc_lens` 形状 `(2, 3)`、int32；行 1 的 padding 段（四个 -1）成为长度 4 的一个「文档」，与样本隔离。
2. `cu_doc_lens` 长度 = 1 + 文档总数（3 + 2 = 5 段），取值是各段长度的前缀和再前置 0。
3. 交错输入抛出的错误信息点名「interleaved ids indicate sibling-branch packing」。
4. `has_sibling_branches` 只把非 `ATTEND_ALL` 的 id 计为分支。

**预期结果**：如代码注释所标（由源码逐行推得）；数值型输出「待本地验证」。

#### 4.2.5 小练习与答案

**练习 1**：为什么 padding 段（一串 -1）要被当成「一个文档」而不是简单丢弃？

**答案**：KDA 的状态沿整个序列推进，`cu_doc_lens` 必须切满全部 S 个位置；把 padding 归入自己的文档，等价于「padding 之后重置状态」，既让 padding 与真实样本互相隔离，又让每行文档长度之和恒等于 S，前缀和结构才闭合。

**练习 2**：数据管线已保证 sibling 分支不会出现（`annotation_sampling="one"`），代码为什么还要在 forward 里检查并抛错？

**答案**：这是**fail-fast 防御**：sibling 分支一旦混进来，document mode 没有掩码可以兜住它，结果会是静默的串扰（分支互相看见）而非报错——静默错误比崩溃糟糕得多。显式 ValueError 把配置错误挡在第一步 forward，而不是让训练悄悄变坏。

**练习 3**：`uses_document_boundaries()` 为什么用「LM 里是否存在 KDA 模块」判定，而不是加一个显式的 config 开关？

**答案**：document mode 是**能力约束**推导出来的（循环混合器不能施加掩码），不是用户偏好；跟随 LM 实际结构判定，可避免「配置说不是 document mode、模型却用 KDA」这种静默错配。`_document_mode` 缓存一次遍历结果，测试也可直接注入。

### 4.3 损失分组归一化：joint 阶段的 0.35/0.65

#### 4.3.1 概念说明

joint 阶段每个全局更新混入 16 条文本序列 + 112 条视觉序列（指南 [vision_alignment.md:39-41](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/docs/source/guides/vision_alignment.md#L39-L41)）。此时损失怎么算，有一个微妙的设计选择：

- **朴素做法**（所有 token 混在一起除以总有效权重）：文本与视觉的 token 数相差悬殊，token 多的一方主导梯度——「配额」间接决定了目标比例。
- **本库的做法**（损失分组归一化）：文本与视觉**各自**算「组内全局均值损失」，再按固定系数加权求和：

\[ \mathcal{L} \;=\; \sum_g \alpha_g \cdot \frac{\sum_{i \in g} w_i \cdot \mathrm{CE}_i}{M_g} \qquad \text{joint 阶段} \;\alpha_{\text{text}} = 0.35,\; \alpha_{\text{vision}} = 0.65 \]

其中 \(M_g\) 是组 \(g\) 的**全局有效标注质量**（active annotation mass：非 ignore 标签处的权重和）。指南特别强调这是「global text/vision mean losses 的加权和，不是 per-token 或 gradient-norm 的切分」。

关键术语：**loss_groups**（组名，由数据源推导：预训练回放是 text，视觉适配器是 vision）、**loss_group_weights**（目标系数 α，正数且和为 1）、**annotation weight**（`loss_masks` 里的逐 token 浮点权重，组内仍然相对有效）。z-loss 沿用同一套权重；router 辅助损失保持独立的 valid-token 归一化。

#### 4.3.2 核心流程

难点在于：除数（全局权重和）与梯度平均（DP）交织时，如何让各组**恰好**得到自己的 \(M_g\) 归一化？`_normalize_loss_groups` 的做法是**重标定权重**，让既有的「全局除数 + DP 平均」机制自动产出分组目标（[multimodal_train_module.py:124-131](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L124-L131) 的 docstring 写明了公式）：

设组 \(g\) 的全局有效质量为 \(M_g\)，对组 \(g\) 的每个权重做：

\[ w_i \leftarrow w_i \cdot \alpha_g \cdot \frac{M}{M_g}, \qquad M = \max\Big(\textstyle\sum_g M_g,\; \text{DP world size}\Big) \]

重标定后全局权重和恰为 \(M\)（因为 \(\sum_g \alpha_g = 1\)）。随后训练模块照常用「重标定后权重全局和 ÷ DP world size」做除数、DDP 平均梯度——两相抵消，最终目标严格等于上式的 \(\mathcal{L}\)。

为什么要 \(M\) 与 world size 比较下限？两个训练模块的除数零保护时机不同（一个先 clamp 再除 DP 规模、一个先除再 clamp，见 [multimodal_train_module.py:172-175](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L172-L175) 的注释）：把参考质量 \(M\) 钉到至少 world size，可保证每 rank 的参考值 ≥ 1，使两种 clamp 顺序都不改变目标——即使权重是小数（测试里 `mass_scale=0.01` 把全部权重缩到百分之一）也精确成立。

流程补充三点：

1. **每个 optimizer batch 只做一次**，发生在按 token 预算切 micro-batch 之前（多模态版 `train_batch` 在 [multimodal_train_module.py:1082-1099](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L1082-L1099) 调用）。
2. **忽略标签不进分母**：`active_weights = masks * (labels != ignore_index)`；且每个配置的组在每个更新里都必须有**全局为正**的质量，否则报错。
3. **跨 rank 协同失败**：任何 rank 的批元数据非法（缺 `loss_group_names`、未知组名、负/NaN 权重……）都要在进入归约**之前**同步失败（`reduce_distributed_failure_flag`，u7-l3 讲过的失败标记原语），避免有的 rank 抛错、其余 rank 挂在 all-reduce 上。

#### 4.3.3 源码精读

**`_normalize_loss_groups`**（[multimodal_train_module.py:116-180](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L116-L180)）是本模块的核心数学。校验、失败同步之后，四步完成重标定：

```python
active_weights = masks.to(device=device, dtype=torch.float32) * (
    labels.to(device) != label_ignore_index)          # ① 忽略标签不计入
group_indices = {name: index for index, name in enumerate(group_weights)}
row_groups = torch.tensor([group_indices[name] for name in names], ...)  # 每行的组号
local_mass = torch.stack(
    [active_weights[row_groups == index].sum() for index in range(len(group_weights))])
global_mass = local_mass.clone()
if is_distributed():
    dist.all_reduce(global_mass, group=dp_process_group)  # ② 全局组质量
...
reference_mass = global_mass.sum().clamp_min(float(get_world_size(dp_process_group)))
coefficients = torch.tensor(list(group_weights.values()), device=device)
scales = coefficients * reference_mass / global_mass        # ③ α_g · M / M_g
normalized_batch = dict(batch)
normalized_batch["loss_masks"] = active_weights * scales[row_groups, None]  # ④ 重标定
```

其中第 ① 步之前的失败同步（[multimodal_train_module.py:147-151](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L147-L151)）：

```python
# Even malformed metadata on one rank must fail before peers enter mass reductions.
if reduce_distributed_failure_flag(error is not None, device, group=dp_process_group):
    raise OLMoConfigurationError(error or "Invalid loss-group batch on another DP rank")
```

**系数校验**（[multimodal_train_module.py:101-113](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L101-L113)）：`loss_group_weights` 必须非空、每个值为正有限数、和为 1。

**配置契约**（[multimodal_train_module.py:656-664](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L656-L664)）：每条同质打包序列（homogeneous packed sequence）带一个 `loss_group_names` 条目（由分组混合加载器的配额产生）；组内标注权重保持相对；每个组在每个更新上全局质量必须为正。

**配方与文档**（[vision_alignment.md:242-250](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/docs/source/guides/vision_alignment.md#L242-L250)）——序列配额与目标系数是**两件事**，分开配置：

```python
config.data_loader.group_sequence_quotas = {"text": 16, "vision": 112}
config.train_module.loss_group_weights = {"text": 0.35, "vision": 0.65}
```

配额（quota）决定「每组来多少条序列」（计 padding、必须能被 DP 规模整除）；`loss_group_weights` 决定「每组损失在目标里占多少」。

**测试证据**：[group_loss_test.py:62-86](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/train/train_module/transformer/group_loss_test.py#L62-L86) 用一个 4 行小批（前两行 text 组、后两行 vision 组，系数 0.3/0.7）做**单进程参照对拍**：

```python
def _reference(parameter, batch):
    losses = []
    for group, coefficient in _COEFFICIENTS.items():
        rows = torch.tensor([name == group for name in batch["loss_group_names"]])
        group_batch = {key: value[rows] for key, value in batch.items() ...}
        denominator = (group_batch["loss_masks"] * (group_batch["labels"] != -100)).sum()
        losses.append(coefficient * _ce(parameter, group_batch) / denominator)
    return sum(losses)
```

然后断言：按重标定权重、走「全局除数 + micro-batch 累积 +（分布式用例里）DP 梯度平均」算出的梯度与该参照**逐位一致**（`torch.testing.assert_close(parameter.grad, reference.grad)`）。分布式用例（[group_loss_test.py:108-146](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/train/train_module/transformer/group_loss_test.py#L108-L146)）还显式覆盖两种 clamp 顺序，并检查「一个 rank 元数据非法 → 两 rank 都抛错不挂起」「某组全局质量为零 → 全体报错」。

#### 4.3.4 代码实践

**实践目标**：跑通分组损失的 CPU 回归测试，并用自己的话解释「0.35/0.65 加权」与「全局 token 归一化」如何共存。

**操作步骤**：

1. 通读 [group_loss_test.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/train/train_module/transformer/group_loss_test.py)（173 行），重点看 `_batch()`（L21-30，注意 `loss_group_names` 是**每行**一个组名）、`_reference()`（L50-59）与主断言（L79-86）。
2. 运行（CPU 即可；分布式用例用 gloo 双进程，见 u7-l3 / u10-l6 的 `run_distributed_test`）：

```bash
pytest -v src/test/train/train_module/transformer/group_loss_test.py
```

3. 回答两个问题（写进你的笔记）：
   - 为什么测试系数用 0.3/0.7 而配方用 0.35/0.65？——因为测试验证的是**机制**（任意正系数、和为 1 都成立），配方只是代入具体值；
   - 「全局 token 归一化」体现在哪？——`_ce` 产出加权和后除的 `denominator` 是**全部 rank 求和后再处理**的全局量：单进程参照直接用全局权重和（L77 的 `clamp_min(1)`），分布式用例先把各 rank 除数 all-reduce（L118-119）再除 world size（L121-124 的两种顺序）。

**需要观察的现象**：7 个用例（1 个单进程参照 + 3 个非法输入 + 1 个分布式 + 2 个配置往返）全部通过；分布式用例在无多 GPU 的机器上照常运行（CPU gloo）。

**预期结果**：`7 passed`；若本地环境缺依赖或行为不同，以实际输出为准（「待本地验证」）。

**延伸观察**：把 `_batch()` 里某行改到未配置的组名再调用 `_normalize_loss_groups`（测试 L95-96 已示范），确认错误信息与 `OLMoConfigurationError` 类型——这是 4.3.2 第 3 点的 fail-fast。

#### 4.3.5 小练习与答案

**练习 1**：joint 阶段为什么不用「全部 token 混合、除以总有效权重」的朴素损失？

**答案**：文本 16 条 vs 视觉 112 条的配额会让两组 token 数相差悬殊；混合归一化下 token 多的组主导梯度，0.35/0.65 的目标比例被配额淹没。分组归一化把「序列配额」（数据吞吐的选择）与「目标系数」（优化目标的选择）解耦：组内是均值、组间按 α 加权。

**练习 2**：重标定为什么乘 \(M / M_g\)，而不是只乘 \(\alpha_g\)？

**答案**：只乘 \(\alpha_g\) 时，除数（全局权重和）会变成 \(\sum_g \alpha_g M_g\)，最终目标是 \(\sum_g \alpha_g \cdot (\sum_{i \in g} w_i CE_i) / (\sum_g \alpha_g M_g)\)——组间仍按质量混权重。乘上 \(M/M_g\) 后，组 g 的质量恰好变成 \(\alpha_g M\)，全局和固定为 M，与除数相消，各组严格剩下 \(1/M_g\) 的组内归一化。

**练习 3**：bridge 阶段冻结整个 LM 时，为什么要把路由负载均衡（LB）损失权重置零？

**答案**：两个原因叠加（模型类文档 [multimodal.py:970-975](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L970-L975) 与指南 [vision_alignment.md:43-47](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/docs/source/guides/vision_alignment.md#L43-L47)）：① `router_token_mask` 不传入 LM，路由器统计把打包 padding 也计入，LB 读数被污染；② LM（含路由器）在 bridge/perception 冻结，LB 的梯度无处更新，只会污染损失与指标。因此 bridge/perception 置零、joint 阶段（LM 解冻后）恢复预训练的逐层 LB 系数（`recipe.restore_pretraining_router_lb`），保证对齐不改变路由行为。

### 4.4 OLMoDDP 惰性钩子：文本路径为零改动的扩展面

#### 4.4.1 概念说明

u10-l9 结尾列过 #936 留下的五个惰性扩展钩子。本节从**多模态消费者的视角**把它们串起来：文本侧 `OLMoDDPTrainModule` 的公共流程里预埋了一批「默认什么都不做」的方法，多模态子类覆写它们即可改行为，而文本路径一行未改。这是「开闭原则」在训练库里的落地——对扩展开放（钩子）、对修改关闭（文本语义不变）。

五个钩子一览：

| 钩子 | 文本默认 | 多模态覆写后的职责 |
| --- | --- | --- |
| `_batch_auxiliary_loss_kwargs(batch)` | 返回 `{}` | 从整批算损失除数 kwargs：`router_loss_div_factor` + `loss_weight_div_factor` |
| `_frozen_model_param_state_dict()` | 返回 `{}` | 把所有冻结参数映射成 `frozen_model.<name>` checkpoint 键 |
| `_optimizer_state_dict_for_load` / `_after_load` | 恒等 | 加载前改写键（对齐原生文本 checkpoint、延迟新组件、并入冻结参数），加载后复原 |
| `_build_train_module`（config.py） | 构造 `OLMoDDPTrainModule` | 构造 `MultimodalOLMoDDPTrainModule`（config 子类的工厂） |
| `_is_olmo_ddp_compatible`（模型白名单） | `isinstance(OLMoDDPModel)` | 额外接受 `_olmo_ddp_compatible = True` 的 wrapper（即 4.1 的适配器） |

（`root_module` 参数是第六处扩展点，但它在模型侧 `OLMoDDPModel` 上，u10-l9 已讲，4.1 也见到了它的消费。）

#### 4.4.2 核心流程

以一次 `train_batch` 与一次 checkpoint 保存/加载为线索，钩子的插入点：

```text
MultimodalOLMoDDPTrainModule.train_batch(batch)
 └── OLMoDDPTrainModule.train_batch(batch)          # 文本主循环，未改
      ├── _normalize_loss_groups(...)               # 多模态子类自己加的前置步骤
      ├── auxiliary_loss_kwargs = self._batch_auxiliary_loss_kwargs(batch)   # ← 钩子①
      ├── 切 micro-batch → model_forward_no_pipeline(...,
      │        loss_div_factor=全局token数, **auxiliary_loss_kwargs)          # ← 除数进 forward
      │        （多模态模型优先用 loss_weight_div_factor，见 4.1）
      └── loss.backward() ...

保存 checkpoint
 └── save_dict 里并入 _persistent_model_buffer_state_dict()
      与 _frozen_model_param_state_dict()            # ← 钩子②

加载 checkpoint
 └── sd_to_load = self._optimizer_state_dict_for_load(sd, keys)   # ← 钩子③a
     optim.load_state_dict(self._optimizer_state_dict_after_load(sd))# ← 钩子③b

构建入口
 └── OLMoDDPTrainModuleConfig.build() → self._build_train_module(**kwargs)   # ← 钩子④
```

**钩子① 的语义**（[multimodal_train_module.py:877-900](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L877-L900)）：遵循 OLMoDDP 的除数约定（全局和 ÷ DP world size，让平均后的梯度具有一个全局批的尺度）——router 辅助损失用**有效 token 数**（`router_token_mask` 之和，没有时用全部 token 数），加权 CE 用**正 loss 权重之和**：

```python
kwargs = {"router_loss_div_factor": self._global_batch_divisor(valid_tokens)}
if (loss_masks := batch.get("loss_masks")) is not None:
    kwargs["loss_weight_div_factor"] = self._global_batch_divisor(
        (loss_masks * (loss_masks > 0)).sum())
```

`_global_batch_divisor`（[multimodal_train_module.py:902-911](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L902-L911)）：all-reduce 后**只把全零的和替换成 1**——分数权重的和必须仍然精确归一化（clamp 成 1 会悄悄缩小梯度），再除以 world size。

**钩子③ 的语义**（`_optimizer_state_dict_for_load`，[multimodal_train_module.py:1570-1643](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L1570-L1643)）：多模态 checkpoint 要能吃三种来源——

1. 自己写的 checkpoint：直接命中；
2. **原生文本 checkpoint**：多模态模型里 LM 挂在 `lm.` 前缀下（`lm.blocks.0...`），文本 checkpoint 里没有这个前缀——`_resolve_optimizer_checkpoint_key` 把 `model.module.lm.` 等前缀剥掉再找（[multimodal_train_module.py:1509-1520](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L1509-L1520)）；
3. **冻结参数**：写入时在 `frozen_model.*` 键下（钩子②）；读取时若该参数此刻可训练，权重经 `frozen_model.*` 原地进模型、其优化器 FP32 主参数**延后重同步**（`_load_resync_names`，加载完成后从模型参数拷回主参数，[multimodal_train_module.py:1610-1616](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L1610-L1616) 与 L1711-1715）；连接器/视觉塔这类**新初始化组件**在「只载主参数」的部分加载里允许缺失（`_FRESH_COMPONENTS`，[multimodal_train_module.py:1522-1527](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L1522-L1527)）。

#### 4.4.3 源码精读

**文本侧的钩子默认实现**（刻意写得「空」且带说明）：

- `_batch_auxiliary_loss_kwargs`（[ddp_train_module.py:2689-2692](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/ddp_train_module.py#L2689-L2692)）：

```python
def _batch_auxiliary_loss_kwargs(self, batch: Dict[str, Any]) -> Dict[str, Any]:
    """Extra model-forward kwargs computed from the whole batch. Empty by default."""
    del batch
    return {}
```

- `_frozen_model_param_state_dict`（[ddp_train_module.py:1601-1606](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/ddp_train_module.py#L1601-L1606)）：

```python
def _frozen_model_param_state_dict(self) -> Dict[str, torch.Tensor]:
    """
    Frozen model parameters that the optimizer does not own and that must still be saved.
    Empty here; multimodal train modules override it.
    """
    return {}
```

- `_optimizer_state_dict_for_load` / `_after_load`（[ddp_train_module.py:1457-1466](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/ddp_train_module.py#L1457-L1466)）：两个都是恒等函数，docstring 一句「Identity by default」。

**调用点**（文本主循环里的预埋位置，全部早已存在）：

- 训练：[ddp_train_module.py:1791](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/ddp_train_module.py#L1791) 取 kwargs → [ddp_train_module.py:1820-1830](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/ddp_train_module.py#L1820-L1830) 传入 `model_forward_no_pipeline`（注意同时传的 `loss_div_factor=batch_num_tokens_for_loss` 就是 #957 的全局 token 除数；多模态模型收到 `loss_weight_div_factor` 时优先用后者，见 4.1）；
- 评估：[ddp_train_module.py:2086-2099](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/ddp_train_module.py#L2086-L2099)；
- 保存：[ddp_train_module.py:1221-1223](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/ddp_train_module.py#L1221-L1223)；
- 加载：[ddp_train_module.py:1395](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/ddp_train_module.py#L1395) 与 [ddp_train_module.py:1410](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/ddp_train_module.py#L1410)。

**模型白名单**（[ddp_train_module.py:100-102](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/ddp_train_module.py#L100-L102)）与放宽后的构造断言（[ddp_train_module.py:181](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/ddp_train_module.py#L181)）：

```python
def _is_olmo_ddp_compatible(model: torch.nn.Module) -> bool:
    """An OLMoDDPModel, or a wrapper that sets `_olmo_ddp_compatible = True`."""
    return isinstance(model, OLMoDDPModel) or bool(getattr(model, "_olmo_ddp_compatible", False))

... 
assert _is_olmo_ddp_compatible(model), "OLMoDDPTrainModule only supports OLMoDDPModel"
```

之前这里是硬 `isinstance` 断言；放宽后，设了 `_olmo_ddp_compatible = True` 的 `MultimodalOLMoDDPModel`（4.1）也能进同一训练模块。

**config 工厂钩子**：文本侧 [config.py:569-580](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/config.py#L569-L580) 把 `build()` 的最后一步拆成 `_build_train_module`；多模态 config 子类只需三行覆写（[multimodal_train_module.py:1749-1750](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L1749-L1750)）：

```python
def _build_train_module(self, **kwargs) -> MultimodalOLMoDDPTrainModule:
    return MultimodalOLMoDDPTrainModule(**kwargs)
```

这样 `build()` 里那些 kwargs 清洗逻辑（`max_grad_norm` 并进 optim、StateDictOptions 重建等）对两个子类都复用。

#### 4.4.4 代码实践

**实践目标**：不运行训练，仅凭源码追踪把「钩子 → 调用点 → 多模态职责」三者对上号，检验对扩展面的理解。

**操作步骤**：

1. 在 `ddp_train_module.py` 里用编辑器搜索 `_batch_auxiliary_loss_kwargs`，记下**全部**出现行（定义 L2689、训练调用 L1791、评估调用 L2086）。
2. 从 [ddp_train_module.py:1820-1830](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/ddp_train_module.py#L1820-L1830) 跳进 `model_forward_no_pipeline`（[ddp_train_module.py:2330-2337](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/ddp_train_module.py#L2330-L2337)），确认 kwargs 一路透传到 `model_parts[0](input_ids, labels=labels, **kwargs)`——即钩子产物最终成为 `MultimodalOLMoDDPModel.forward` 的关键字参数。
3. 填写下面这张表（答案见本节末尾的小练习 1）：

| 钩子 | 文本默认 | 多模达覆写位置（文件:行） | 解决的问题 |
| --- | --- | --- | --- |
| `_batch_auxiliary_loss_kwargs` | ？ | ？ | ？ |
| `_frozen_model_param_state_dict` | ？ | ？ | ？ |
| `_optimizer_state_dict_for_load/after_load` | ？ | ？ | ？ |
| `_build_train_module` | ？ | ？ | ？ |
| `_is_olmo_ddp_compatible` | ？ | ？ | ？ |

4.（可选，待本地验证）用一行 Python 验证 config 继承链：

```python
python -c "
from olmo_core.train.train_module.transformer.multimodal_train_module import MultimodalOLMoDDPTrainModuleConfig
print([c.__name__ for c in MultimodalOLMoDDPTrainModuleConfig.__mro__[:4]])
"   # 预期 ['MultimodalOLMoDDPTrainModuleConfig', 'OLMoDDPTrainModuleConfig', 'TrainModuleConfig', ...]
```

**需要观察的现象**：每个钩子在文本类里都能找到「空默认 + 至少一个调用点」，且调用点不在任何 `if multimodal` 分支里——扩展靠子类覆写，不靠分支判断。

**预期结果**：表格能完整填出（下题给出答案）；MRO 打印如注释所示（「待本地验证」）。

#### 4.4.5 小练习与答案

**练习 1**：完成 4.4.4 的表格。

**答案**：

| 钩子 | 文本默认 | 多模态覆写位置 | 解决的问题 |
| --- | --- | --- | --- |
| `_batch_auxiliary_loss_kwargs` | `{}`（ddp L2689-2692） | multimodal_train_module L877-900 | 给 forward 提供 router 与加权 CE 的全局除数 kwargs |
| `_frozen_model_param_state_dict` | `{}`（ddp L1601-1606） | multimodal_train_module L1448-1462 | 冻结参数（优化器不持有）也要进 checkpoint |
| `_optimizer_state_dict_for_load/after_load` | 恒等（ddp L1457-1466） | multimodal_train_module L1570-1643 / L1700-1721 | 兼容原生文本 checkpoint（剥 `lm.` 前缀）、冻结参数、新组件缺失、QK 增益展开 |
| `_build_train_module` | `OLMoDDPTrainModule`（config L576-580） | multimodal_train_module L1749-1750 | 让 config 子类产出正确的训练模块子类 |
| `_is_olmo_ddp_compatible` | `isinstance(OLMoDDPModel)`（ddp L100-102） | 模型侧设标记（multimodal L977） | 允许 `MultimodalOLMoDDPModel` wrapper 通过构造断言 |

**练习 2**：为什么钩子③要在加载**前**改写、加载**后**再「撤销」，而不是写一个独立的「多模态专用 loader」？

**答案**：底层分布式加载（DCP 的 state_dict 机制、重分片、元数据）非常复杂且已被文本路径验证；改写-撤销让多模态复用同一套加载管线，只是把「checkpoint 世界」和「模型世界」之间的键名翻译做成一对可逆变换。代价是两个方法必须严格互逆——测试里 `_load_key_map`/`_load_deferred`/`_load_in_place_keys` 等簿记状态（L1579-1583、L1716-1720）就是用来保证这一点的。

**练习 3**：`_batch_auxiliary_loss_kwargs` 的 docstring 说除数「following the OLMoDDP loss-scaling convention」——这个约定具体是什么？为什么 `loss_weight_div_factor` 要除以 DP world size？

**答案**：约定 = 「全局和 ÷ DP world size，使 DDP 平均后的梯度具有一个全局批的尺度」。除以 world size 是因为梯度随后会被 DDP 平均（等效除以 world size），两者相消，除数还原为全局权重和——于是每个 rank 用局部加权和 ÷（全局权重/world size）的反传，平均后恰好等于全局加权均值损失的梯度（与 #957 同构）。

### 4.5 参数冻结：freeze_params、frozen_model.* 与 apply_ep 修复

#### 4.5.1 概念说明

对齐训练的三个阶段，可训练组件逐阶段扩大（指南 [vision_alignment.md:17-21](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/docs/source/guides/vision_alignment.md#L17-L21)）：

| 阶段 | 可训练组件 | 冻结组件 |
| --- | --- | --- |
| Bridge（500 步） | 连接器 + 六个图像 token 输入行 | 整个 LM、整个视觉塔 |
| Perception（2000 步） | bridge 组件 + 视觉塔 | LM |
| Joint（1500 步） | perception 组件 + LM 本体 | **输出投影冻结** |

冻结在本库由三层机制支撑：

1. **冻结的施加**：`freeze_params` 是 fnmatch 模式列表（如 `"vision.*"`），在优化器 build **之前**逐参数 `requires_grad_(False)`——冻结参数因此不进优化器参数组。
2. **冻结的存续**：#936 修了 `RoutedExperts.apply_ep`——专家并行物化会**替换** `nn.Parameter` 对象，替换前的冻结状态必须显式保留，否则已冻结的专家被悄悄解冻。
3. **冻结的持久化**：优化器不持有冻结参数，常规 checkpoint（优化器状态）里就没有它们；`_frozen_model_param_state_dict` 把每个冻结参数映射到 `frozen_model.<name>` 键并入 checkpoint，加载侧再按三种来源还原（见 4.4 钩子③）。

#### 4.5.2 核心流程

**施加时机**（`MultimodalOLMoDDPTrainModule.__init__`）：

```text
构造函数
 ├── 校验：模型必须是 MultimodalOLMoDDPModel；tp/cp/pp 配置必须为 None；
 │        tbo 必须关；connector 激活检查点必须关（要在物化前包装，OLMoDDP 做不到）
 ├── freeze_params 模式匹配 → requires_grad_(False)     # 冻结①
 ├── train_embedding_rows：可选的“embedding 行级冻结”    # 只留指定行可训练
 ├── super().__init__(...)                              # OLMoDDP：物化权重、建 mesh、
 │        并行化、build 优化器（EP 在这期间应用 → 冻结②面临考验）
 └── 物化之后：在最终的 embedding Parameter 上装梯度行掩码钩子
      （to_empty 会替换 Parameter 对象，钩子必须装在新对象上）
```

物化替换 Parameter 这一事实（[multimodal_train_module.py:798-800](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L798-L800) 的注释）正是 `apply_ep` 修复的动机：**任何「替换参数」的代码都必须继承旧参数的 requires_grad**。

**apply_ep 的修复模式**（[routed_experts.py:1186-1191](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/moe/v2/routed_experts.py#L1186-L1191) 快照 → [routed_experts.py:1229-1230](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/moe/v2/routed_experts.py#L1229-L1230) 恢复）：

```text
for name in ("w_up_gate", "w_down", "b_up_gate", "b_down"):
    trainable[name] = 旧参数.requires_grad          # ① 替换前快照
（用 nn.Parameter(torch.empty(本 rank 专家分片形状)) 替换全部四个参数）
for name, requires_grad in trainable.items():
    getattr(self, name).requires_grad_(requires_grad)  # ② 替换后恢复
```

**持久化路径**：

```text
保存：_frozen_model_param_state_dict()
      遍历全部参数，requires_grad == False 的 → 键 "frozen_model." + 去前缀名
      （EP 下冻结的路由专家经 _ep_checkpoint_view 包成全形状 DTensor → 任意 EP 度可加载）
加载：三来源解析 _resolve_model_checkpoint_key()
      ① 常规候选 → ② 原生文本名（剥 "lm." 前缀）→ ③ "frozen_model.<name>"
      冻结-现在-但当时-可训练的参数 ← 从优化器 ".main" FP32 主参数条目读
```

`train()` 还有一个细节：训练模式下**完全冻结的视觉塔保持在 eval()**（[multimodal.py:1037-1042](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L1037-L1042)），避免 dropout 等训练态行为泄漏进冻结组件；stage-1 变体 `_set_model_mode` 有对应逻辑（[multimodal_train_module.py:425-428](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L425-L428)）。

#### 4.5.3 源码精读

**冻结施加**（[multimodal_train_module.py:764-771](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L764-L771)）——注意它在 `super().__init__()`（L796）之前，从而赶在优化器 build 之前：

```python
self.freeze_params = freeze_params or []
frozen = []
for name, param in model.named_parameters():
    if any(fnmatch(name, pattern) for pattern in self.freeze_params):
        param.requires_grad_(False)
        frozen.append(name)
if self.freeze_params:
    log.info("Froze %d parameter tensors matching %s", len(frozen), self.freeze_params)
```

**为什么梯度行掩码钩子要等物化之后**（[multimodal_train_module.py:798-829](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L798-L829)）：

```python
# OLMoDDP materializes meta-device weights inside ``super().__init__`` with ``to_empty``,
# which replaces Parameter objects. Install gradient hooks only on the final materialized
# parameters so they run before MultiGroupDDP's post-accumulate FP32 reduction hooks.
materialized_lm = self.multimodal_model.lm
...
self._embedding_grad_hook = embeddings.weight.register_hook(
    lambda grad: _retain_embedding_gradient_rows(grad, self.train_embedding_rows))
```

bridge 阶段「六个图像 token 输入行可训练」用的正是这个 `train_embedding_rows` 机制：embedding 权重整体可训练，但梯度钩子把非图像行的梯度清零（`_retain_embedding_gradient_rows`，[multimodal_train_module.py:83-87](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L83-L87)）。配套初始化入口是 `reset_image_token_rows`（[multimodal_train_module.py:1360-1419](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L1360-L1419)）：给新分配的图像 token 行做初始化并把优化器主参数的对应行同步过去。

**apply_ep 修复**（[routed_experts.py:1186-1191](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/moe/v2/routed_experts.py#L1186-L1191)）：

```python
# The parameters are replaced below; keep any freeze applied before EP was set up.
trainable = {
    name: getattr(self, name).requires_grad
    for name in ("w_up_gate", "w_down", "b_up_gate", "b_down")
    if getattr(self, name, None) is not None
}
```

以及替换完成后的恢复（[routed_experts.py:1229-1230](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/moe/v2/routed_experts.py#L1229-L1230)）：

```python
for name, requires_grad in trainable.items():
    getattr(self, name).requires_grad_(requires_grad)
```

bridge/perception 阶段整个 LM 冻结、joint 阶段输出投影冻结——若 LM 是 MoE v2 架构且开了 EP，`apply_ep` 恰好在这两次冻结之后执行；没有这个修复，`nn.Parameter(torch.empty(...))` 默认 `requires_grad=True` 会把冻结的专家悄悄解冻，梯度与 checkpoint 语义都会错。

**冻结参数入 checkpoint**（[multimodal_train_module.py:1448-1462](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L1448-L1462)）：

```python
_FROZEN_MODEL_PARAM_KEY_PREFIX: ClassVar[str] = "frozen_model."

def _frozen_model_param_state_dict(self) -> Dict[str, torch.Tensor]:
    frozen_state: Dict[str, torch.Tensor] = {}
    for model_part in self.model_parts:
        for name, param in model_part.named_parameters():
            if param.requires_grad:
                continue
            key = self._FROZEN_MODEL_PARAM_KEY_PREFIX + self._strip_wrapper_prefixes(name)
            ...
            frozen_state[key] = self._ep_checkpoint_view(name, param.data)
    return frozen_state
```

**EP 下的冻结专家**（`_ep_checkpoint_view`，[multimodal_train_module.py:1423-1446](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L1423-L1446)）：本 rank 只持有路由专家的一个分片，写出时包成 `Replicate × Shard(0)`、**全形状**的 DTensor——checkpoint 条目与非 EP 写出的完全一致，因此**任意 EP 度都能加载**。

**加载侧的三来源解析**（[multimodal_train_module.py:1489-1507](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L1489-L1507)）：`_resolve_model_checkpoint_key` 依次尝试常规候选 → 原生文本名（剥 `lm.`）→ `frozen_model.<name>`；而**现在冻结、当时可训练**的参数（如 joint 阶段的输出投影在 perception checkpoint 里的形态）没有 `frozen_model.*` 条目，由 `_frozen_checkpoint_model_param_state_dict_for_load`（[multimodal_train_module.py:1529-1556](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L1529-L1556)）改从优化器的 `.main` FP32 主参数条目读。

#### 4.5.4 代码实践

**实践目标**：用纯 PyTorch 复现「替换 Parameter 丢失冻结」的 bug 与修复后的模式，直观理解 `apply_ep` 修复为什么必要。

**操作步骤**（示例代码，仅依赖 torch，CPU 可跑）：

```python
# scratch/freeze_apply_ep.py
import torch.nn as nn

class FakeExperts(nn.Module):
    """仿照 RoutedExperts 的参数布局（缩小版）。"""
    def __init__(self):
        super().__init__()
        self.w_up_gate = nn.Parameter(torch.randn(4, 8))
        self.w_down = nn.Parameter(torch.randn(4, 8))

m = FakeExperts()
m.w_up_gate.requires_grad_(False)     # bridge/joint 阶段冻结 LM 的部分专家
print("冻结后:", m.w_up_gate.requires_grad, m.w_down.requires_grad)   # False True

# ---- 旧版 apply_ep 的行为：直接顶替 Parameter ----
m.w_up_gate = nn.Parameter(torch.empty(2, 8))   # EP 物化：本 rank 只要 2 个专家
print("直接替换后:", m.w_up_gate.requires_grad)  # True —— 冻结被悄悄解除了！

# ---- 修复后的模式（对照 routed_experts.py L1186-1230）----
m2 = FakeExperts()
m2.w_up_gate.requires_grad_(False)
trainable = {name: getattr(m2, name).requires_grad
             for name in ("w_up_gate", "w_down") if getattr(m2, name, None) is not None}
m2.w_up_gate = nn.Parameter(torch.empty(2, 8))  # 替换
m2.w_down = nn.Parameter(torch.empty(2, 8))      # 替换
for name, requires_grad in trainable.items():   # 恢复
    getattr(m2, name).requires_grad_(requires_grad)
print("修复后:", m2.w_up_gate.requires_grad, m2.w_down.requires_grad)  # False True
```

**需要观察的现象**：

1. 第一段：替换后 `requires_grad` 变回 `True`——这就是修复前的 bug 形态。
2. 第二段：快照-恢复模式把冻结状态原样带到了新 Parameter 上。

**预期结果**：三次打印依次为 `False True`、`True`、`False True`（由 `nn.Parameter` 默认 `requires_grad=True` 的语义决定，逻辑上确定；运行验证「待本地验证」）。

**源码观察任务**：在 [routed_experts.py:1169-1244](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/moe/v2/routed_experts.py#L1169-L1244) 里找出：快照发生在**任何** `nn.Parameter(` 替换之前；恢复发生在**全部**替换之后。思考：如果只快照不恢复、或恢复写在第一个替换之后，分别会出什么错？

#### 4.5.5 小练习与答案

**练习 1**：为什么冻结必须在优化器 build 之前完成？

**答案**：优化器的参数组来自 `requires_grad=True` 的参数（`optim.build(self.model, strict=True)`）；冻结晚了，冻结参数就进了优化器——白占 FP32 主参数与动量的显存，还会在 checkpoint 里以 `.main` 条目出现，与 `frozen_model.*` 语义打架。

**练习 2**：joint 阶段「输出投影冻结」时，`lm_head` 的权重是从哪里加载的——`frozen_model.*` 还是优化器 `.main`？

**答案**：取决于写它的那个 checkpoint 的当时状态（`_frozen_checkpoint_model_param_state_dict_for_load` 的 docstring，[multimodal_train_module.py:1529-1538](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L1529-L1538)）：在文本预训练 checkpoint 里它可训练，只有优化器 `.main` 条目 → 从 `.main` 读；在 perception checkpoint 里它是冻结参数 → 有 `frozen_model.*` 条目 → 从那里读（且无论现在是否可训练都读它）。

**练习 3**：`train_embedding_rows`（行级冻结）与 `freeze_params`（整参数冻结）为什么是两套机制，而不是把前者表达成后者？

**答案**：`freeze_params` 的粒度是「整个 Parameter 张量」（fnmatch 匹配名字）；bridge 阶段需要的是「同一张 embedding 表里只有 6 行可训练」——粒度是张量的行。整表冻结会让图像行也拿不到梯度；因此用「整表可训练 + 梯度钩子把其他行清零」（`_retain_embedding_gradient_rows`）实现行级冻结，还要求 LM 输入/输出权重**不绑定**（否则清零的行会经 tied 输出投影漏进损失，见 [multimodal_train_module.py:817-823](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L817-L823) 的报错）。

## 5. 综合实践

把本讲五个模块串成一条线：**一个打包批从 example_ids 到损失的全过程**。产出一份你自己的笔记（不要写进仓库），包含以下四部分。

**任务 A：形状变化链（对应 4.2）**

对照 [multimodal.py:907-948](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L907-L948) 与 [data/utils.py:395-407](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/utils.py#L395-L407)，手画形状链：

```text
打包 example_ids (B, S)
  → 每行 run 切分（change/starts/ends）
  → 每行文档长度 List[List[int]]（含尾部 padding 段）
  → doc_lens (B, max_docs) int32 + max_doc_lens List[int]
  → cu_doc_lens (1, 1 + 文档总数) int32        # KDA 状态重置 / varlen 边界
```

用你自己的数字填一张表（建议 B=2、S=8、三四个样本加 padding 段），标出每一步的张量形状与dtype。

**任务 B：交错验证（对应 4.2）**

运行 4.2.4 的脚本，确认：连续 example_ids 得到预期 `doc_lens`/`cu_doc_lens`；交错 example_ids 抛出点名 sibling-branch packing 的 ValueError。把实际输出贴进笔记（「待本地验证」部分单独标注）。

**任务 C：分组损失解释（对应 4.3 + 4.1）**

完成 4.3.4 的 pytest 运行，然后用三到五句话回答：`loss_group_weights={'text': 0.35, 'vision': 0.65}` 的加权发生在哪一步（答：`_normalize_loss_groups` 把 α 折进重标定后的 `loss_masks`）、它与「全局 token/权重归一化」如何配合（答：重标定让全局权重和固定为参考质量 M，训练模块的全局除数 + DP 梯度平均把各组的目标精确还原为 α 加权的组内均值损失）、以及 z-loss 与 router 损失各用什么归一化（答：z-loss 同 CE 权重；router 辅助损失用独立的 valid-token 除数 `router_loss_div_factor`）。

**任务 D：bridge 阶段的 LB 置零（对应 4.3 + 4.5）**

写出三条理由说明为什么 bridge 阶段把路由负载均衡损失权重置零（提示：路由器统计含 padding、LM 全冻结梯度无处去、joint 需恢复预训练系数以保证路由行为不被对齐扰动），并各给一条源码/文档出处（[multimodal.py:970-975](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L970-L975)、[vision_alignment.md:43-47](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/docs/source/guides/vision_alignment.md#L43-L47)）。

**检验标准**：不看讲义，你能向别人解释「一个 KDA 多模态批的前向为什么既没有 or_mask/and_mask 也没有 position_ids，却仍然样本隔离」；以及「joint 的 0.35/0.65 为什么不是把 128 条序列的 token 混在一起除」。

## 6. 本讲小结

- **MultimodalOLMoDDPModel 是适配器不是新模型**：继承 `MultimodalLM` 保持「视觉塔 + 连接器 + LM」的组合结构，把 OLMoDDP 的运行时表面转发给 LM，并把 DP 的根设为整个多模态模型（`apply_dp(root_module=self)`）；TP/PP/CP 被显式拒绝。forward 三分支：无 labels 出 logits、纯文本批走 LM 普通损失、多模态批自算「加权 response-only CE + 同权重 z-loss」。
- **document mode 是能力约束的产物**：KDA 施加不了掩码，于是 `example_ids` 的连续 run 就是文档边界（`doc_lens` → `cu_doc_lens`），掩码与位置都不发、图像 token 退化为因果；sibling-branch 打包需要掩码而被 fail-fast 拒绝，数据侧以 `annotation_sampling="one"` 从源头规避。
- **损失分组归一化把「配额」与「目标」解耦**：`_normalize_loss_groups` 用 \(w_i \leftarrow w_i \cdot \alpha_g M / M_g\) 重标定权重，使既有的「全局除数 + DP 平均」机制自动产出 \(\sum_g \alpha_g \cdot (\sum_{i \in g} w_i \mathrm{CE}_i)/M_g\)；joint 阶段 α = text 0.35 / vision 0.65。
- **五个惰性钩子让文本路径零改动**：`_batch_auxiliary_loss_kwargs`（损失除数）、`_frozen_model_param_state_dict`（冻结入 checkpoint）、`_optimizer_state_dict_for_load/after_load`（checkpoint 键翻译）、`_build_train_module`（config 工厂）、`_olmo_ddp_compatible`（模型白名单）——文本侧默认全部为空/恒等。
- **冻结要穿过三层**：施加（优化器 build 前的 fnmatch 冻结 + embedding 行级钩子）、存续（`apply_ep` 替换 Parameter 前快照 `requires_grad`、替换后恢复）、持久化（`frozen_model.*` 键 + EP 下全形状 DTensor 视图 + 三来源加载解析）。
- **除数约定贯穿全讲**：「全局和 ÷ DP world size，配合梯度平均还原全局尺度」在加权 CE（`loss_weight_div_factor`）、分组归一化（参考质量 clamp 到 world size）、router 辅助损失（valid-token 除数）里反复出现——它与 #957 的全局 token 归一化是同一条设计原则。

## 7. 下一步学习建议

- **下一讲 u11-l2（多模态优化器、回调与评测器）**：本讲的损失分组只定义了「目标」，`MultimodalOLMoDDPOptimizer` 的**逐逻辑组件裁剪**（连接器/视觉/LM 三组梯度尺度差异大）、可选的非有限梯度跳步、`InitializeMultimodalModelCallback` 的 SigLIP 引导与 `MultimodalLMEvaluator`/`MultimodalBlankImageEvaluator` 才把训练真正跑起来并度量它。
- **u11-l3（对齐数据源）**：本讲反复出现的 `example_ids`、`loss_group_names`、`annotation_sampling="one"` 都来自数据层——去看 `pretraining_replay.py`（joint 的文本回放）与逐阶段源注册，理解「16 条文本 + 112 条视觉」的配额如何落进每个 rank 的批。
- **u11-l4（Vision-Align 流水线与配方）**：三阶段如何以子进程顺序执行、checkpoint 如何在阶段间 handoff、`MULTIMODAL_OVERRIDES` 如何只覆盖与文本中训的差异——把本讲的 freeze_params/LB 置零/损失分组放进完整配方里看。
- **回看 u10-l9**：本讲 4.4 的钩子清单在那一讲有模型侧（`root_module`、FP32 衰减参数、弱引用梯度钩子）的完整背景；两讲合起来才是 OLMoDDP 扩展面的全景。
- **动手验证建议**：按 u10-l6 的方法给 `document_lengths_from_example_ids` 或 `_normalize_loss_groups` 写一个自己的最小参数化测试（例如 padding 段在行首/行中/多处出现的 `example_ids`），跑 `make style && make checks` 走一遍贡献流程。
