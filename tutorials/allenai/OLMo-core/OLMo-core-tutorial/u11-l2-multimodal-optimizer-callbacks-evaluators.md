# u11-l2 多模态优化器、回调与评测器

## 1. 本讲目标

上一讲（u11-l1）我们打开了 OLMo 3.5 视觉对齐训练的模型层与训练模块层：`MultimodalOLMoDDPModel` 如何自算加权损失、`MultimodalOLMoDDPTrainModule` 如何覆写 OLMoDDP 的惰性钩子。本讲沿着同一条调用链继续向外走，讲清楚对齐训练的「外围三件套」：

1. **优化器**：`MultimodalOLMoDDPOptimizer` 为什么必须按逻辑组件（连接器 / 视觉 / LM）独立裁剪梯度，以及它如何在预训练权重「迟到」加载时只重同步动过的 FP32 主参数；
2. **回调**：`train/callbacks/multimodal.py` 里的回调家族如何分工——从 SigLIP 视觉引导初始化，到断点续训时接手旧 checkpoint、续接同一个 W&B run；
3. **评测器**：`MultimodalLMEvaluator` 如何只凭「标量加权 CE」做响应损失评测，以及空白图像对照组（`MultimodalBlankImageEvaluator`）与有界错图配对（`MultimodalImagePairDataset`）如何回答一个关键问题——*模型到底有没有在看图？*

读完本讲，你应该能独立回答：

- 三组梯度裁剪系数是如何独立计算、又如何汇入同一次优化器步的？
- 为什么预训练权重加载之后必须「部分重同步」主参数，不做会发生什么？
- 多模态版的「非有限梯度跳步」与文本侧 `SkipStepOptimizer` 的 loss spike 检测在层次与目的上有何不同？
- 空白图对照的 CE 差、错图配对的 CE gap，分别诊断什么？

## 2. 前置知识

本讲是 advanced 层讲义，假设你已掌握以下前置内容（均来自已完成的讲义）：

- **u11-l1**：`MultimodalOLMoDDPModel` 的 forward 三分支（labels/loss_masks/纯 logits）、损失除数 `loss_weight_div_factor`、`MultimodalOLMoDDPTrainModule` 覆写的五个惰性钩子。本讲的优化器与回调正是围绕这些钩子的「消费方」。
- **u10-l9**：OLMoDDP 融合路径的精度策略——优化器持有 FP32 主参数（main params），模型参数住 BF16，两者在优化器步之间来回同步；`_copy_model_params_to_main_params()` 与 `_check_model_param_main_param_the_same()` 这对方法的名字会反复出现。
- **u6-l3**：回调系统的钩子体系（`pre_train`、`post_step`、`post_checkpoint_loaded`、`state_dict`/`load_state_dict` 的 Stateful 协议）与 priority 降序执行规则。
- **u8-l1**：评测框架的三段式协议（`update_metrics` → `compute_metrics` → `reset_metrics`）、`MeanMetric` 的分布式加权均值、指标全名 `{prefix}/{evaluator.name}/{指标名}`。
- **u5-l3**：文本侧 `SkipStepOptimizer` 的滚动窗口均值 + kσ 判据与「step_factor 乘进更新公式每一项」的跳步语义——本讲要把它与多模态跳步对照。
- **u5-l1**：`OptimGroupOverride` 用 fnmatch 通配符按参数名把特定参数拉进独立参数组——多模态配方正是用它给连接器/视觉打上 `scheduler_name` 标签。

补充两个本讲新用到的小概念：

- **逻辑调度组（scheduler group）**：优化器的物理参数组按进程组（`"dp"` / `"ep_dp"`）切分，而「逻辑组」是给参数组打的一个名字标签 `scheduler_name`，由 `PerGroupScheduler` 消费、用来给不同组件派发不同学习率曲线（见 [scheduler.py:1148-1171](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/scheduler.py#L1148-L1171)，其文档字符串里就给了 `OptimGroupOverride(params=["connector.*"], opts={"scheduler_name": "connector"})` 的示例）。本讲的裁剪分组直接复用这个标签。
- **SigLIP 引导（bootstrap）**：对齐训练开始时 LM 是已预训练好的，但视觉塔还没有「语言对齐」的概念，所以从 Hugging Face Hub 拉取一个预训练 SigLIP 视觉编码器的权重作为视觉侧的初始值。

## 3. 本讲源码地图

| 文件 | 角色 |
| --- | --- |
| [src/olmo_core/optim/multimodal_optimizer.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/multimodal_optimizer.py) | `MultimodalOLMoDDPOptimizer` 与其 Config：按调度组独立裁剪、逐组件梯度范数诊断、可选非有限梯度跳步、部分主参数重同步 |
| [src/olmo_core/optim/moe_optimizer.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/moe_optimizer.py) | 父类 `OLMoDDPOptimizer`：全局裁剪、跨 mesh 范数归约、滚动统计 `get_step_factor`、主参数同步（本讲只读被继承/复用的方法） |
| [src/olmo_core/train/callbacks/multimodal.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/callbacks/multimodal.py) | 多模态回调家族：初始化引导、指标保存/恢复、评测、checkpoint 接手、W&B/Beaker 续训变体，以及 `MultimodalEvaluatorCallbackConfig` |
| [src/olmo_core/eval/multimodal_lm_evaluator.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/eval/multimodal_lm_evaluator.py) | `MultimodalLMEvaluator`（响应加权 CE）与 `MultimodalBlankImageEvaluator`（空白图对照） |
| [src/olmo_core/eval/multimodal_image_pairing.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/eval/multimodal_image_pairing.py) | 有界错图配对：`build_bounded_image_pairs` 与 `MultimodalImagePairDataset` |
| [src/olmo_core/eval/__init__.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/eval/__init__.py) | eval 包门面，导出 6 个名字（u8-l1 讲 4 个时的修正） |
| [src/olmo_core/train/train_module/transformer/multimodal_train_module.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py) | 训练模块侧的「消费方」：`optim_step` 的诊断挂载、`load_vision_state_dict`/`reset_image_token_rows` 的重同步调用 |
| [src/test/optim/multimodal_optimizer_test.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/optim/multimodal_optimizer_test.py) | 优化器单测（CPU、分布式机制全部打桩）——本讲代码实践的主要依据 |
| [src/test/train/callbacks/multimodal_test.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/train/callbacks/multimodal_test.py) | 回调与评测器装配单测（CPU） |

一句话定位：`multimodal_optimizer.py` 管「怎么更新」，`callbacks/multimodal.py` 管「训练开始前装什么、续训时接什么」，`multimodal_lm_evaluator.py` + `multimodal_image_pairing.py` 管「怎么证明模型在进步」。

## 4. 核心概念与源码讲解

### 4.1 MultimodalOLMoDDPOptimizer：按调度组独立裁剪与逐组件梯度诊断

#### 4.1.1 概念说明

对齐训练同时训练三个来源迥异的组件：**视觉编码器**（从 SigLIP 引导）、**连接器**（新初始化的小投影模块）、**语言模型**（预训练过的大模型）。它们的梯度范数天然生活在不同的数量级上——连接器从零起步、梯度可能很大；预训练 LM 的梯度相对温和；视觉塔介于两者之间。

父类 `OLMoDDPOptimizer` 的裁剪是**全局一刀切**：先算全模型总范数，再用同一个系数缩放所有梯度。这在纯文本训练里没问题，但在多模态场景会出麻烦——总范数被量级最大的组件主导，于是：

- 如果 `max_grad_norm` 按大组件调好，小组件（如连接器）的梯度永远轮不到被裁，等于给它放开了不设限的更新；
- 反过来，一旦总范数超限，**所有**组件一起被压，小组件陪着大组件「吃药」。

解法是**按逻辑调度组独立裁剪**：每个组用自己的组内范数算自己的裁剪系数。模块文档字符串开宗明义地写了这个动机：

> A multimodal model trains a vision encoder, a connector and a language model whose gradients live on very different scales, so the alignment recipe clips each logical scheduler group on its own and reports per-component gradient norms.
> —— [multimodal_optimizer.py:1-10](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/multimodal_optimizer.py#L1-L10)

注意「逻辑」二字的含义：优化器的**物理**参数组按进程组（`"pg": "dp"` 或 `"ep_dp"`）切分，同一个组件的参数可能散落在多个物理组里。裁剪分组把它们按 `scheduler_name` 标签**重新合并**——物理上分属 DP 与 EP 的同名调度组合成一个裁剪组；没有标签的参数（对齐配方里就是 LM 主体）落进私有的兜底组 `<default>`，在指标里显示为 `language model`。

额外带两个正交能力：

- **逐组件梯度范数诊断**：按 fnmatch 模式把参数划归 vision/connector/LM attention 等命名组件，分别上报范数——**纯观测、不改变裁剪**（[multimodal_optimizer.py:95-108](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/multimodal_optimizer.py#L95-L108) 的 docstring 明确说 "The total clipping norm is unchanged"）；
- **foreach 分块上限** `foreach_chunk_size`：一次 foreach AdamW 调用最多更新多少个本地参数元素，用更多内核 launch 换更小的瞬时优化器显存。

#### 4.1.2 核心流程

一次 `optim_step` 中裁剪阶段（`_clip_grad`）的分组流程：

```text
param_groups（物理组，按 pg=dp/ep_dp 切分）
    │  按 scheduler_name 归并（无标签 → "<default>"）
    ▼
逻辑裁剪组 OrderedDict{组名 → [参数名]}        ← _logical_grad_clip_groups()
    │  校验：组间不相交、并集 == 全部有梯度的参数  ← 否则 RuntimeError
    ▼
对每个组：
    ├─ _partition_main_grads(该组参数名)          ← 仍按 dp/ep_dp × replicated/sharded 分四桶
    ├─ _compute_total_grad_norm(四桶)            ← 复用父类的 DP/EP/PP 跨 rank 归约
    ▼
组范数 ‖g_g‖（每个都是全局正确的）
    ├─ 总范数 = L2(各组范数)                      ← 数学上等价于全局总范数
    └─ 每组独立算裁剪系数并就地缩放该组梯度
```

数学上，设第 \( g \) 个逻辑组的梯度为 \( \mathbf{g}_g \)，裁剪阈值为 \( \tau \)（即 `max_grad_norm`），则该组的裁剪系数为：

\[ c_g \;=\; \min\!\left(1,\; \frac{\tau}{\lVert \mathbf{g}_g \rVert_2 + 10^{-6}}\right) \]

而上报的总范数由组范数合成：

\[ \lVert \mathbf{g} \rVert_2 \;=\; \sqrt{\sum_{g} \lVert \mathbf{g}_g \rVert_2^2} \]

因为逻辑组构成参数的不相交完备划分（源码里显式校验），这个合成值与「把所有梯度拼在一起直接算 L2」严格相等——所以开不开分组，**总范数指标口径不变**，变的只是每组各自的缩放系数。

#### 4.1.3 源码精读

**构造与两条配置守卫。** [multimodal_optimizer.py:58-88](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/multimodal_optimizer.py#L58-L88) 是 `__init__`：分组裁剪尚不支持流水线并行（PP 下各 rank 看到的参数集合不同，组划分无法对齐，L69-L76 直接抛 `OLMoConfigurationError`）；`skip_nonfinite_grad_steps` 依赖分组裁剪（L77-L80），后面 4.3 节会讲为什么。`_foreach_chunk_threshold`（L84）会被父类的 `_step_foreach` 在刷新 foreach 分块时读到——见 [moe_optimizer.py:2104](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/moe_optimizer.py#L2104) 的 `getattr(self, "_foreach_chunk_threshold", 600_000_000)`。

**物理组 → 逻辑组。** [multimodal_optimizer.py:169-178](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/multimodal_optimizer.py#L169-L178) 遍历物理 `param_groups`，用 `param_group.get("scheduler_name") or _DEFAULT_CLIP_GROUP` 归并，只收 `requires_grad` 的参数（冻结参数不参与裁剪，自然也不该进范数）：

```python
for param_group in self.param_groups:
    group_name = param_group.get("scheduler_name") or _DEFAULT_CLIP_GROUP
    names = groups.setdefault(group_name, [])
    names.extend(
        name for name, param in param_group["named_params"].items() if param.requires_grad
    )
```

**分组裁剪主体。** [multimodal_optimizer.py:180-226](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/multimodal_optimizer.py#L180-L226) 是 `_clip_grad` 覆写。关键点逐段看：

- L193-L200 先做**不相交 + 完备**校验，防止配置出的组划分漏掉或多算任何参数——这是「总范数口径不变」的前提；
- L201-L207 逐组算范数并合成总范数（就是上面的 \( \sqrt{\sum_g \lVert\mathbf{g}_g\rVert^2} \)）；
- L213-L219 每组独立算系数并 `torch._foreach_mul_` 就地缩放——注意每个组用的都是**同一个** `max_grad_norm`，只是分母换成了组内范数。

每组范数经由 [\_partition_main_grads：L110-L141](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/multimodal_optimizer.py#L110-L141) 按名字子集筛选后，调用父类 [_compute_total_grad_norm：moe_optimizer.py:1135-1169](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/moe_optimizer.py#L1135-L1169)——它会把分片范数在 DP/EP mesh 上归约、必要时再跨 PP 归约（u10-l9 讲过这套机制），所以**每个组的范数也是全局正确的**，各 rank 对每组算出的系数一致，裁剪不需要任何额外通信协商。

对照父类的全局裁剪 [moe_optimizer.py:1054-1122](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/moe_optimizer.py#L1054-L1122)：L1113-L1120 只算一个系数 `clip_coef = max_grad_norm / (total + 1e-6)`，然后 `torch._foreach_mul_(all_grads, clip_coef_clamped)` 一刀切。多模态子类不开分组时走的正是这条父类路径（[multimodal_optimizer.py:189-190](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/multimodal_optimizer.py#L189-L190)）。

**逐组件诊断。** [multimodal_optimizer.py:143-167](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/multimodal_optimizer.py#L143-L167) 的 `_compute_component_grad_norms` 在 `_clip_grad` 最开头执行（L186），把结果存进 `latest_component_grad_norms`。它与裁剪分组是**两套独立的划分**：裁剪按 `scheduler_name`（对齐配方里只有 connector/vision/default 三组），诊断按语义组件（vision、connector、LM attention、LM routed experts……可以有十来个）。某个组件的模式匹配不到任何可训练参数会直接 `ValueError`——所以训练模块会先按当前可训练参数过滤模式。

**消费方：训练模块的 optim_step。** [multimodal_train_module.py:1126-1201](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L1126-L1201) 展示了完整的挂载方式：仅当本步落在 `diagnostics_interval` 上（[L1075-L1080](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L1075-L1080) 的 `_diagnostics_enabled_for_step`）且优化器确为多模态子类时，才设置组件模式（L1137-L1165 定义了 vision/connector/各 LM 子组件的 fnmatch 模式表，并经 [\_matched_component_grad_norm_patterns：L90-L98](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L90-L98) 过滤掉当前无可训练参数的组件）；`super().optim_step()` 执行后把 `latest_component_grad_norms`、`latest_clip_group_grad_norms`、`latest_clip_group_coefficients` 逐一记成 `optim` 命名空间的指标（兜底组名在指标里翻译成 `language model`，L1174-L1185）；`finally` 里把模式重置为 `None`（L1198-L1201），避免诊断状态跨步泄漏。

**配方里的真实用法。** 对齐配方在 [vision_alignment.py:704-731](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L704-L731) 组装优化器：三个 `OptimGroupOverride` 分别把 `*lm.embeddings.weight`、`*connector.*`（共享 `scheduler_name="connector"` 与同一学习率）和 `*vision.*`（`scheduler_name="vision"`）拉出默认组，`clip_grad_norm_by_scheduler_group=True`、`foreach_chunk_size=50_000_000`。于是实际形成三个裁剪组：**connector（含图像 token 的 embedding 行）／vision／默认组（LM 主体）**。

#### 4.1.4 代码实践

**实践目标**：用一个 CPU 可跑的打桩测试，验证「三组独立裁剪、总范数口径不变」两个论断。

**操作步骤**：

1. 阅读 [multimodal_optimizer_test.py:24-70](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/optim/multimodal_optimizer_test.py#L24-L70)。注意测试的手法：`object.__new__` 绕过 `__init__` 直接造实例，再把 `param_groups`/`states`/`main_grad` 等属性手工填上，并用单 rank 的 lambda 替身顶掉 `_compute_total_grad_norm`（L38-L40）——分布式机制全部打桩，纯逻辑在 CPU 上跑（文件 docstring L1-L5 说明了这一点）；
2. 重点读 `_params_and_grads`（L59-L70）构造的数值场景：LM 两个参数的梯度范数合起来是 5（`[3,0]` 与 `[0,4]`），连接器参数梯度 `[0.3,0.4]` 范数是 0.5——刻意做成「一组远超阈值、一组远低于阈值」；
3. 运行：

```bash
pytest -v src/test/optim/multimodal_optimizer_test.py \
  -k 'clipping_by_scheduler_group or logical_clip_groups'
```

**需要观察的现象**：

- `test_logical_clip_groups_merge_by_scheduler_name`：冻结 `lm.b` 后，逻辑组只剩 `["lm.a"]`（默认组）与 `["connector.w"]`（connector 组）——证明分组按标签归并、且自动剔除冻结参数；
- `test_clipping_by_scheduler_group_scales_each_group_independently`：LM 组范数 5 被压到 1（系数 ≈ 1/(5+1e-6)），连接器组范数 0.5 < 1、系数被 clamp 到 1、梯度原封不动；上报的总范数是 \(\sqrt{5^2 + 0.5^2}\) 而不是 5.5——验证 L2 合成。

**预期结果**：两个测试全部通过。这些数值断言直接写在 [multimodal_optimizer_test.py:83-94](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/optim/multimodal_optimizer_test.py#L83-L94)（`torch.testing.assert_close(total, torch.tensor((5.0**2 + 0.5**2) ** 0.5))` 等），测试通过即证明上述行为。若你环境里没装好依赖跑不了，可对照断言做「源码阅读型验证」。

#### 4.1.5 小练习与答案

**练习 1**：如果把连接器的 `scheduler_name` 从 `"connector"` 改成默认组也有的空标签（即删掉这个 `OptimGroupOverride`），裁剪行为会怎么变？

**答案**：连接器参数会并入 `<default>` 兜底组，与 LM 一起共享一个范数与一个系数。由于 LM 体量远大于连接器，组范数几乎完全由 LM 决定：要么 LM 超阈时连接器被同系数压小（连接器学习被无关方拖累），要么阈值按合并范数调大、LM 实际上不被裁。这正是分组裁剪要解决的问题。

**练习 2**：为什么每组范数要复用父类的 `_compute_total_grad_norm`（带 DP/EP 归约），而不是各 rank 直接算本地范数？

**答案**：裁剪系数必须对所有 rank 一致，否则同一参数在不同 rank 上被缩放不同倍数，DP 梯度归约后结果无意义。`_compute_total_grad_norm` 把分片范数在对应 mesh 上归约成全局范数，保证每个 rank 对每组算出的 \( c_g \) 完全相同。这与 u7-l1「同步后梯度＝各 rank 平均」的契约一脉相承。

**练习 3**：组件诊断（`latest_component_grad_norms`）和裁剪分组（`latest_clip_group_grad_norms`）有什么本质区别？为什么训练模块要在 `finally` 里把诊断模式重置为 `None`？

**答案**：裁剪分组**改变梯度数值**（每组独立缩放），组件诊断**只读不写**（范数仅用于上报）。诊断模式带 `ValueError` 风险（某组件匹配不到可训练参数即抛错），且逐组件范数计算有额外开销；按 `diagnostics_interval` 采样、用完立即关闭，可以让绝大多数步骤零开销。

---

### 4.2 迟到的预训练权重：部分主参数重同步

#### 4.2.1 概念说明

u10-l9 讲过 OLMoDDP 的所有权关系：**优化器在 build 时就把 FP32 主参数（master params）物化出来**，此后模型的 BF16 参数只是主参数的投影，两者在每个优化器步之间来回同步。

视觉对齐的训练流程与这个时序有一处天然冲突：**预训练权重的加载发生在优化器物化之后**。对齐 run 开始时要分别装三份权重——LM 用 mid-training checkpoint、视觉塔用 SigLIP、图像 token 的 embedding 行用新初始化——而这些加载都是「只写模型参数、不经过优化器状态」的 model-only 加载。加载完成后，模型参数与优化器主参数就**不一致**了：下一步 `_copy_main_params_to_model_params` 回写时，会把优化器里那份**陈旧的初始值**写回模型，等于预训练权重白加载了。

解法不是全量重新同步（浪费 I/O 与带宽），而是**按名字部分重同步**：加载哪个组件，就把哪个组件的参数名集合交给优化器，让它只把这些参数从模型复制回主参数，随后再做一次只针对这些名字的一致性校验。模块 docstring 的第三段说的就是这件事（[multimodal_optimizer.py:6-8](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/multimodal_optimizer.py#L6-L8)）。

训练模块侧的 [load_vision_state_dict：multimodal_train_module.py:1309-1318](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L1309-L1318) docstring 把后果讲得很直白：

> Any model-only load performed afterwards must update those masters before the first optimizer step, otherwise that step copies the stale initialization back into the vision tower.

#### 4.2.2 核心流程

一次「迟到加载」的完整闭环（由 `InitializeMultimodalModelCallback.pre_train` 驱动，详见 4.4）：

```text
优化器 build ──► FP32 主参数物化（内容 = 随机初始化）
     │
pre_train（priority=4，早于评测与 step-0 checkpoint）
     ├─ trainer.checkpoint_loaded? ── 是 ──► 什么都不做（整 checkpoint 恢复优先）
     ├─ ① LM 权重：load_state_dict_direct(..., load_optim_state=False)
     │      └─ 走优化器状态加载钩子，_load_resync_names 记录需重同步的名字
     ├─ ② 视觉权重：model.vision.load_state_dict(strict=True)  ← model-only！
     │      └─ 优化器._copy_model_params_to_main_params(vision_param_names)   ← 部分重同步
     │      └─ 优化器._check_model_param_main_param_the_same(vision_param_names) ← 校验
     ├─ ③ assert_vision_optimizer_state_synced() ← 显式断言全组一致
     └─ ④ 图像 token 行：reset_image_token_rows(token_ids, seed, reset_output_rows=False)
            └─ 新初始化 embedding 行（可选 lm_head 行）
            └─ 优化器._copy_model_param_rows_to_main_params(names, token_ids) ← 行级重同步
```

三个同步方法的分工：

| 方法 | 粒度 | 场景 |
| --- | --- | --- |
| `_copy_model_params_to_main_params(param_names)` | 整个张量 | 加载视觉塔这类「整个模块都被替换」的场景 |
| `_copy_model_param_rows_to_main_params(names, rows)` | 矩阵的行 | 只动 embedding / lm_head 的若干行（词表矩阵巨大，整张拷贝浪费） |
| `_check_model_param_main_param_the_same(param_names)` | 校验 | 每次部分同步后的 allclose 断言（`atol=1e-5`） |

#### 4.2.3 源码精读

**整张量部分同步。** [multimodal_optimizer.py:249-279](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/multimodal_optimizer.py#L249-L279) 覆写父类同名方法，增加可选的 `param_names` 参数：`None` 时行为与父类完全一致（全量同步）；给了名字集合则只遍历命中的参数，把 `param.data.float().reshape(-1)` 经 `assign_full_tensor_to_dtensor` 写进 FP32 主参数（DTensor 上的全量赋值，各 rank 自动写自己负责的分片）。两个防御点值得注意：

- L275-L277 **fail-closed**：请求的名字若没有全部命中（拼错、漏在优化器外），抛 `KeyError` 列出缺失名字——宁可失败也不静默漏同步；
- L278-L279 同步后顺手刷新 mxfp8 权重缓存与 rowwise FP8 缓存（u10-l1 的两条低精度路线如果开着，它们的派生缓存也必须看到新权重）。

**行级同步。** [multimodal_optimizer.py:281-331](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/multimodal_optimizer.py#L281-L331) 处理「只初始化了 embedding 的 k 行」的场景。核心技巧是**行区间与 DTensor 本地分片求交集**（L307-L326）：先用 `compute_local_shape_and_global_offset` 算出本 rank 持有的扁平主参数覆盖全局的哪个区间 `[local_start, local_end)`，再对每个请求行算它与该区间的重叠部分，只拷贝重叠切片。这样无论请求的行落在本 rank 还是别的 rank，都只有「真正持有该数据的 rank」执行拷贝，其余 rank 空转。同样 fail-closed：非 2D 参数、FP8 weight store、主参数非扁平布局都直接 `ValueError`（L297-L305）。

**部分校验。** [multimodal_optimizer.py:333-362](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/multimodal_optimizer.py#L333-L362) 把父类的全量一致性校验改成可按名字子集执行：每个命中参数做 `main_param.full_tensor()` 与 `param.data.float()` 的 `allclose(atol=1e-5)`，不一致抛 `ValueError`，名字没命中抛 `KeyError`。

**三个调用方。**

1. **视觉塔加载**：[multimodal_train_module.py:1309-1331](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L1309-L1331) —— `model.vision.load_state_dict(vision_state, strict=True)` 后立即对 `_trainable_vision_param_names()`（L1341-L1358，用参数 `id()` 把视觉塔的可训练参数映射到优化器名字，映射不全数直接 `RuntimeError`）做同步 + 校验。注意条件：bridge 阶段视觉塔若被整体冻结（`freeze_params`），`vision_param_names` 为空集时直接返回——**冻结参数没有优化器状态，无从也不同步**（u11-l1 讲过冻结参数走 `frozen_model.*` 键）。
2. **独立断言**：[assert_vision_optimizer_state_synced：L1333-L1339](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L1333-L1339) —— 回调在「加载视觉 + 同步」之后、初始化图像 token 行之前再显式调一次校验（对应 4.4 的调用顺序）。
3. **checkpoint 加载钩子**：[\_optimizer_state_dict_after_load：L1700-L1721](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L1700-L1721) —— 这是 u11-l1 提过的惰性钩子之一：某些权重在加载时被**就地写进模型张量**（`_load_in_place_keys`，绕过优化器状态），加载完成后必须对这些名字（`_load_resync_names`）补一次部分同步，并把同步后的主参数重新放回优化器 state_dict（L1711-L1715）。LM 的 mid-training checkpoint 走 `load_state_dict_direct` 时正是这条路径。

**图像 token 行的初始化**：[reset_image_token_rows：multimodal_train_module.py:1360-1419](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L1360-L1419) 用专属 `torch.Generator` 按 `seed` 初始化一个 k×d_model 的小 embedding，`index_copy_` 进 `lm.embeddings.weight` 的指定行（L1383-L1396）；可选同样初始化 untied 的 `lm_head.w_out` 对应行（L1398-L1409）；最后把 embedding（和可选 lm_head）参数名连同行号交给行级同步（L1411-L1419）。回调传 `reset_output_rows=False`——因为这些输出行在预训练 softmax 里已经训练过，重新初始化反而毁掉它们（4.4 详述）。

#### 4.2.4 代码实践

**实践目标**：验证「部分同步只动请求的参数、并对未知名字 fail-closed」。

**操作步骤**：

1. 阅读 [multimodal_optimizer_test.py:194-208](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/optim/multimodal_optimizer_test.py#L194-L208) `test_partial_master_sync_touches_only_the_requested_parameters`：打桩优化器后，把 `assign_full_tensor_to_dtensor` 换成一个只记录目标（dst）的假函数，然后请求只同步 `{"connector.w"}`；
2. 接着读 [multimodal_optimizer_test.py:211-226](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/optim/multimodal_optimizer_test.py#L211-L226) `test_partial_master_check_compares_only_the_requested_parameters`：手工把 `connector.w` 的模型参数改成 `[1,2]`、主参数也改成 `[1,2]`，把 `lm.a` 的主参数故意留成 `[9,9]`；
3. 运行：

```bash
pytest -v src/test/optim/multimodal_optimizer_test.py -k 'partial'
```

**需要观察的现象**：同步请求只触碰了 `connector.w.main` 这一个目标（`copied == [optim.states["connector.w.main"]]`）；请求不存在的 `vision.w` 时抛 `KeyError`；校验 `{"connector.w"}` 通过、`{"lm.a"}` 因不一致抛 `ValueError not close`。

**预期结果**：两个测试通过。这证明「部分」语义严格成立——没被请求的 `lm.a` 即便不一致也不报错，被请求的必须一致。

#### 4.2.5 小练习与答案

**练习 1**：假设删掉 `load_vision_state_dict` 里的 `optim._copy_model_params_to_main_params(vision_param_names)` 这一行，训练第一步会发生什么？

**答案**：第一步的优化器更新会用主参数里那份**陈旧的随机初始化**计算 AdamW 更新并 `step+1`，随后把被污染的主参数回写进模型——视觉塔的 SigLIP 权重被覆盖回垃圾值，第一步就把引导毁掉。这正是 docstring 里 "copies the stale initialization back into the vision tower" 的含义。

**练习 2**：为什么图像 token 行用「行级」同步而不是整张量同步？词表矩阵在 DTensor 分片下又如何处理「行不在我这」的情况？

**答案**：embedding 矩阵是 `d_model × vocab_size` 的大矩阵，而初始化通常只动几十到几百行（图像 patch token 数），整张拷贝绝大部分是无效 I/O。行级同步先算出本 rank 分片覆盖的全局区间，再把每行与区间求交，只有真正持有该行数据的 rank 执行拷贝——天然适配 DTensor 分片。

**练习 3**：`_optimizer_state_dict_after_load` 里的 `_load_resync_names` 与 `load_vision_state_dict` 的主动同步，两者分别对应哪种加载方式？

**答案**：前者对应**经由优化器状态字典的 checkpoint 加载**（`load_state_dict_direct`）——某些键被就地写进模型张量后，钩子在加载收尾时对这些名字补同步并把主参数放回 state_dict；后者对应**绕过优化器、直接 `load_state_dict` 进模型**的 model-only 加载（SigLIP 视觉塔、embedding 行初始化），必须由调用方显式补同步。一句话：走钩子的加载钩子兜底，不走钩子的加载自己负责。

---

### 4.3 非有限梯度跳步：多模态版的「软熔断」

#### 4.3.1 概念说明

CHANGELOG 的 Unreleased 段新增了这条（[CHANGELOG.md:12](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/CHANGELOG.md#L12)）：

> ... and an opt-in skip of optimizer steps with a non-finite gradient norm in the multimodal optimizer.

背景：对齐训练是数周级的 Beaker 作业，中途一次 inf/NaN 梯度（坏数据、数值事故）在默认行为下会**直接 abort 整个 run**（`check_nan_inf_grad` 断言）。但对齐流水线（u11-l4）是多阶段、可续训的——单步的数值事故更合理的处置是**跳过这一步、继续训练**，把硬故障降级成软熔断。

开启 `skip_nonfinite_grad_steps=True` 后的语义（类 docstring，[multimodal_optimizer.py:49-53](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/multimodal_optimizer.py#L49-L53)）：

- 非有限的梯度值被清零；
- AdamW 更新（权重、动量、step 计数）**完全不做**——数学上严格的 no-op；
- 该步的 loss 与梯度范数**不进入**滚动统计窗口（用前序均值顶替），避免污染后续各步被比较的基线；
- 非有限的 **loss** 仍然 abort（`check_nan_inf_grad` 的 loss 检查不受影响）。

**与文本侧 SkipStepOptimizer（u5-l3）的层次与目的对比**——这是本讲的核心对照：

| 维度 | 文本侧 `SkipStepOptimizer`（u5-l3） | 多模态 `skip_nonfinite_grad_steps` |
| --- | --- | --- |
| 所在层次 | **包装器**：包在普通优化器外面的 wrapper，训练模块每步喂 `latest_loss` | **子类内建**：`get_step_factor()` 覆写，融进 OLMoDDP 融合路径本身 |
| 检测对象 | **有限但异常**的 loss spike / 梯度尖峰（滚动窗口均值 + kσ 单边判据） | **非有限**（inf/NaN）的梯度范数——硬数值故障 |
| 触发后动作 | 跳步（step_factor=0 乘进更新公式每一项，含 step 计数） | 同样跳步，且额外**清零非有限梯度**并把坏样本从滚动统计里换出 |
| 设计动机 | 防 loss spike 毁掉模型（官方大模型配方默认开） | 长对齐作业的容错：单步事故不 abort 数周 run |

两者共享同一套「无 host-device 同步跳步」的机制资产：step_factor 是留在设备上的 0/1 张量，乘进 AdamW 更新的每一项，跳步即严格 no-op（u5-l3 已详述）。

#### 4.3.2 核心流程

非有限梯度步的完整时间线：

```text
裁剪阶段 _clip_grad()（分组模式）
  ├─ 某组范数非有限（inf/NaN）
  ├─ 系数 c_g = min(1, τ/(inf+ε)) = 0     ← 该组被"缩放"为全零？——不完全是！
  │     inf × 0 = NaN：先 foreach_mul 会制造 NaN
  ├─ nan_to_num_(grad, nan=0, posinf=0, neginf=0)  ← 把该组梯度彻底清零
  ├─ check_nan_inf_grad 的"梯度范数"断言被抑制（loss 断言仍在训练模块里）
  ▼
get_step_factor()
  ├─ 最新 loss 非有限？── finite = 0
  ├─ 滚动历史 _losses/_grad_norms 里最新值若非有限
  │     └─ 用"前序均值"（len>1）或 0（len==1）顶替 ── 统计基线不被污染
  └─ 返回 父类step_factor × finite.float()     ← 0.0 则整步跳过
  ▼
_step_foreach → foreach_adamw_step(step_factor=0)
  └─ 权重、exp_avg、exp_avg_sq、step 计数全部不动
      （grad² 仍会被计算，但因梯度已清零 → 0，不会把 NaN 带进动量）
```

一个容易被忽略的细节——**为什么裁剪后还要 `nan_to_num_`**：`foreach_adamw_step` 是按 step_factor 编写的「乘进去」式更新，即使 \( s = 0 \)，它仍然会计算 \( \mathbf{g} \odot \mathbf{g} \)（见 [adamw.py:82-86](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/adamw.py#L82-L86)：`grad_squares = torch._foreach_mul(grads, grads)` 然后 `exp_avg_sqs += grad_squares * w2`）。对有限梯度，\( \text{NaN-free 量} \times 0 = 0 \)，无害；但对 inf 梯度，\( \infty \times 0 = \text{NaN} \)，\( \text{NaN} \times 0 \) 再加进 `exp_avg_sq` 就是把 NaN 永久焊进二阶动量。所以必须在裁剪循环里就地清零。源码注释原话（[multimodal_optimizer.py:221-223](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/multimodal_optimizer.py#L221-L223)）：

> A non-finite group norm gives a zero coefficient, but inf \* 0 is NaN and the skipped AdamW update still forms grad \* grad; zero what is not finite.

这也解释了配置守卫「`skip_nonfinite_grad_steps` 依赖分组裁剪」（[multimodal_optimizer.py:77-80](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/multimodal_optimizer.py#L77-L80)）：清零逻辑长在分组裁剪循环里，且「只有坏组清零、好组不动」的隔离（见下）也以分组为前提。

#### 4.3.3 源码精读

**裁剪循环里的跳步分支。** [multimodal_optimizer.py:210-226](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/multimodal_optimizer.py#L210-L226)：总范数的有限性断言只在**未开跳步**时执行（L210-L211 `_assert_finite_async`）；开了跳步后，每组先按常规算系数缩放（L213-L219），随后仅对开启跳步的情形把组内非有限梯度就地清零（L220-L224）。注意隔离粒度是**组**：坏组（比如 LM 爆了 inf）被清零，好组（连接器正常）的梯度**原样保留**——配合 `get_step_factor` 返回 0，这一步整体被跳过，好组的梯度会在下一步的裁剪前被 `zero_grads` 清掉，不影响后续。

**get_step_factor 覆写。** [multimodal_optimizer.py:228-247](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/multimodal_optimizer.py#L228-L247)：

```python
finite = torch.isfinite(self._losses[-1])
for history in (self._losses, self._grad_norms):
    ...
    replacement = (
        torch.stack(history[:-1]).mean() if len(history) > 1 else torch.zeros_like(latest)
    )
    history[-1] = torch.where(torch.isfinite(latest), latest, replacement)
return super().get_step_factor() * finite.float()
```

三层语义：① 最新 loss 非有限 → `finite=0`（乘性跳步）；② `_losses` 与 `_grad_norms` 两条滚动历史的最后一项若非有限，用**前序均值**（长度 >1 时）或 0 顶替——父类的 spike 判据用 `history[:-1]`（排除最新值）算均值与标准差（[moe_optimizer.py:2077-2084](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/moe_optimizer.py#L2077-L2084)），坏样本换出后基线保持干净，否则一个 inf 会让 σ 爆炸、此后所有正常步都被误判；③ 最终因子 = 父类 spike 判据 × finite——即**两种跳步可以叠加**：有限但异常的 spike 仍由父类规则拦截（这正是 `test_finite_steps_are_unchanged_by_the_skip_option` 验证的：loss=5.0 的 spike 在开了 skip 选项后依旧被父规则跳过，且历史**不**被改写，[multimodal_optimizer_test.py:164-174](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/optim/multimodal_optimizer_test.py#L164-L174)）。

**严格 no-op 的最终保证。** [adamw.py:50-86](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/adamw.py#L50-L86) 的 `foreach_adamw_step` 里，step_factor 乘进了权重衰减（L71）、一阶动量（L78-L80）、二阶动量（L84-L86）的每一项；step 计数与偏置校正同样经 step_factor 门控——这就是 u5-l3 讲过的「跳步在数学上严格无操作」的实现处，多模态路径完全复用。

#### 4.3.4 代码实践

**实践目标**：用 CPU 测试验证三件事——非有限梯度被清零且只清坏组、跳步后统计基线不被污染、跳步是严格 no-op。

**操作步骤**：

1. 阅读 [multimodal_optimizer_test.py:111-139](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/optim/multimodal_optimizer_test.py#L111-L139)：`_history` 帮手先铺 80 条正常历史，再注入一条 `lm.a = [inf, 1.0]` 的梯度，`check_nan_inf_grad=True`（证明梯度范数断言确实没触发）；
2. 阅读 [multimodal_optimizer_test.py:142-161](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/optim/multimodal_optimizer_test.py#L142-L161)：直接以 `step_factor=0` 调 `foreach_adamw_step`，检查权重与两个动量、step 计数纹丝不动；
3. 运行：

```bash
pytest -v src/test/optim/multimodal_optimizer_test.py \
  -k 'nonfinite or skipped_step or finite_steps or skip_nonfinite_requires'
```

**需要观察的现象**：

- `test_nonfinite_grad_norm_skips_the_step_instead_of_aborting`：`_clip_grad` 返回非有限总范数但**不抛错**；LM 组两个梯度全变零，连接器组 `[0.3, 0.4]` 原样；随后 `get_step_factor()` 返回 0.0，且 `_grad_norms` 历史里那条 inf 已被换成有限值；再补一条正常历史后 step_factor 回到 1.0；
- `test_skipped_step_leaves_weights_and_moments_unchanged`：param/exp_avg/exp_avg_sq/step 四个张量逐项等于初值；
- `test_skip_nonfinite_requires_scheduler_group_clipping`：不开分组裁剪直接开跳步 → `OLMoConfigurationError`。

**预期结果**：四条测试全部通过——「软熔断」的完整语义（清零、隔离、统计换出、no-op、配置守卫）逐条被断言锁定。

#### 4.3.5 小练习与答案

**练习 1**：如果把 `torch.nan_to_num_` 那行删掉，`skip_nonfinite_grad_steps` 会在哪一步坏掉、坏成什么样？

**答案**：坏在 `foreach_adamw_step` 的二阶动量更新：`grad_squares = grad*grad` 对 inf 梯度产生 inf，乘上 `w2 = step_factor*(1-beta2) = 0` 后得到 NaN（inf×0），`exp_avg_sqs += NaN` 把 NaN 永久写进二阶动量；即便 step_factor=0 让权重更新与一阶动量乘零项无害，二阶动量这行是「先乘后加」，NaN 已经加了进去。此后每步 AdamW 的分母都含 NaN，模型彻底不可恢复。

**练习 2**：为什么 `get_step_factor` 里替换坏历史用的是「前序均值」而不是 0？

**答案**：替换的目的是让滚动统计（父类 spike 判据的均值与标准差）保持在「这步像没发生过」的状态。填 0 会在历史里制造一个离群低值，同样扭曲 σ（向下拉均值、放大 σ），让后续正常步更容易被判为 spike 或漏判真正的 spike。前序均值是唯一「无痕」的填充。

**练习 3**：开启跳步后，`check_nan_inf_grad=True` 的哪个断言仍会触发 abort？为什么这样设计？

**答案**：**loss** 的非有限断言仍在（它在训练模块侧，不在此优化器路径），只有梯度范数断言被抑制。理由：非有限 loss 通常意味着数据或模型输出已经病态，继续训练很可能连续产生垃圾步；而单组梯度的 inf 更可能是孤立数值事故，跳一步的代价远小于 abort 数周作业。

---

### 4.4 多模态回调家族：初始化引导与可续训簿记

#### 4.4.1 概念说明

[callbacks/multimodal.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/callbacks/multimodal.py) 的模块 docstring 给出了这个家族的设计立场（L1-L4）：

> Everything here subclasses the shared callbacks without changing them.

也就是说，文本侧的共享回调一行未动，多模态的需求全部通过**子类化**满足。家族全景：

| 回调 | 继承自 | 解决的对齐特有问题 |
| --- | --- | --- |
| `InitializeMultimodalModelCallback` | `Callback` | 全新 run 的「三段式装权重」：LM checkpoint + SigLIP 视觉 + 图像 token 行 |
| `MultimodalMetricSaverCallback` | `MetricSaverCallback` | 同一步的多份指标片段（训练/评测/checkpoint）需要**覆写**同名快照文件 |
| `RestoreMetricsCallback` | `Callback` | 续训 run 只补做评测时，把 checkpoint 同步已有的指标文件合并进 saver，防止启动评测覆盖丢失 |
| `MultimodalEvaluatorCallback` | `EvaluatorCallback` | 记住上次评测过的 step，`eval_on_finish` 不重复评测 |
| `MultimodalCheckpointerCallback` | `CheckpointerCallback` | 续训 run **接手**前一个 run 留下的永久 checkpoint 并裁剪到 `max_checkpoints` |
| `MultimodalWandBCallback` | `WandBCallback` | 重启后**续接同一个 W&B run**（run ID 存进 trainer checkpoint） |
| `MultimodalBeakerCallback` | `BeakerCallback` | 续接 W&B run 后，Beaker 实验 URL/id 变了，要先 `allow_val_change` 预写配置 |

前半（MetricSaver/Restore/Evaluator/Checkpointer/WandB/Beaker）服务于 u11-l4 将讲的**多阶段流水线 + 可抢占 Beaker 作业**这一运行环境：对齐的三个阶段以子进程顺序执行，任何一个阶段都可能被抢占重启，所以「断点续训的簿记」必须做到 checkpoint、指标文件、W&B 三处一致。后半（Initialize）则实现 4.2 节的迟到加载时序。

#### 4.4.2 核心流程

`InitializeMultimodalModelCallback.pre_train` 的决策树（结合 4.2 的同步闭环）：

```text
pre_train()（priority=4 → 先于 Checkpointer(1) 与 Evaluator(0) 执行）
  ├─ trainer.checkpoint_loaded == True?
  │     └─ 是 → 直接返回：整 checkpoint（含 step-0 checkpoint）恢复永远优先，
  │              绝不重复初始化（否则会覆盖恢复出来的权重！）
  ├─ train_module 不是 MultimodalOLMoDDPTrainModule?
  │     └─ 是 → OLMoConfigurationError（当前只支持这一种）
  ├─ ① load_state_dict_direct(<language_checkpoint>/model_and_optim,
  │        process_group=WORLD, load_optim_state=False)      ← 只取权重，不取优化器状态
  ├─ ② _load_siglip_vision_state(vision_model_id, revision, cache_dir,
  │        n_blocks=cfg.vision.image_num_layers)
  │     └─ HF SiglipVisionModel.from_pretrained(dtype=float32)
  │        → siglip_state_dict_to_vision_encoder(state_dict, n_blocks)   ← 键名映射
  │     → train_module.load_vision_state_dict(state)          ← 触发 4.2 的部分重同步
  ├─ ③ train_module.assert_vision_optimizer_state_synced()    ← 显式校验
  └─ ④ train_module.reset_image_token_rows(image_token_ids,
             seed=self.seed, reset_output_rows=False)        ← 行级重同步
```

优先级的意义（u6-l3：priority 降序执行）：`InitializeMultimodalModelCallback.priority = 4`（[multimodal.py:331](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/callbacks/multimodal.py#L331)）高于 `CheckpointerCallback.priority = 1`（[checkpointer.py:61](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/callbacks/checkpointer.py#L61)）与 `EvaluatorCallback` 继承自基类的 0（[callback.py:24](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/callbacks/callback.py#L24)）——所以初始化发生在「pre-train checkpoint 保存」与「启动评测」**之前**，后两者看到的已是装配完成的模型。

#### 4.4.3 源码精读

**初始化回调。** [InitializeMultimodalModelCallback：multimodal.py:320-387](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/callbacks/multimodal.py#L320-L387)。字段：`language_checkpoint`（LM checkpoint 目录，会自动补 `/model_and_optim` 后缀，L364-L366）、`vision_model_id`（HF 仓库名，如 `google/siglip2-so400m-patch14-384`）、`image_token_ids`（要初始化的 embedding 行）、以及 revision/cache_dir/seed/load_threads。`pre_train`（L348-L387）逐段看：

- L350-L351 `checkpoint_loaded` 守卫——**恢复的 checkpoint 永远优先**。这一行是多阶段流水线正确性的关键：阶段 2 从阶段 1 的产物恢复时，如果再跑一遍「装 LM + 装 SigLIP」，会拿预训练 LM 权重覆盖掉已经对齐过的权重；
- L368-L373 LM 加载带 `load_optim_state=False`——对齐第一阶段不需要 mid-training 的优化器动量（要的是权重不是续训状态）；
- L375-L382 视觉加载：[\_load_siglip_vision_state：L305-L317](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/callbacks/multimodal.py#L305-L317) 从 Hub 拉 `SiglipVisionModel`（**FP32**），经 `siglip_state_dict_to_vision_encoder` 把 HF 的参数名映射到 OLMo-core 视觉编码器的命名空间，`n_blocks` 取自模型配置——即只对齐用到的层；
- L384-L387 图像 token 行初始化带 `reset_output_rows=False`：`lm_head.w_out` 的这些行在预训练里已经参与过 softmax，重置反而倒退；只有**输入** embedding 行是新的（预训练词表里这些 ID 从未被多模态用过）。

**指标快照的覆写与恢复。** `write_file_overwrite`（[multimodal.py:48-79](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/callbacks/multimodal.py#L48-L79)）是绕过 checkpointer 覆写保护的**原子覆写**工具：本地走「临时文件 + `os.replace`」，远端 URL 走临时目录 + `upload(save_overwrite=True)`。为什么需要它？`Trainer.write_file` 遵循 checkpointer 的 `save_overwrite=False` 策略（保护 checkpoint 不被覆盖），但对齐流水线里训练、评测、checkpoint 三方可能在**同一步**各写一份指标片段（续训 run 还会重写它重启的那一步），`MultimodalMetricSaverCallback`（L82-L92）只覆写 `_write_metrics` 一个方法，换成 `write_file_overwrite`，让同一步的快照文件可以多次重写而 checkpoint 保护不受影响。`RestoreMetricsCallback`（L95-L117，priority=4 抢在启动评测之前）则在续训时把 checkpoint 同步已存在的同步骤文件 JSON 读回来 `log_metrics` 合并进 saver——「只恢复 checkpoint 恰好那一步，之后未保存的训练不包含在内」（docstring L100）。

**评测与 checkpoint 的续训适配。** `MultimodalEvaluatorCallback`（L120-L147）只加一个记忆字段 `_last_eval_step`：`perform_eval(prefix="eval")` 记下当前步，`post_train` 时若 `eval_on_finish` 且记忆的步不是当前步才补评，`pre_train` 与 `post_checkpoint_loaded` 都清空记忆。`MultimodalCheckpointerCallback`（L150-L185）的 `pre_train` 在父类之后**接手**旧 run 的永久 checkpoint：只在 rank 0 上扫描 `save_folder`（L166-L174，注释说明避免 hammering 远端文件存储），`broadcast_object` 共享给全部 rank，把步数 ≤ 当前步的旧 checkpoint 并入 `_checkpoints` 簿记，再统一 `_trim_checkpoints()` 裁剪到 `max_checkpoints`——效果是「重启的 run 结束时留下的 checkpoint 集合与不中断的 run 完全一致」。

**W&B 与 Beaker 的续接。** `MultimodalWandBCallback`（L188-L261）实现 Stateful 协议（u6-l3）：`state_dict` 存 run_id/step/name/project/entity（L204-L211），随 trainer checkpoint 落盘；`load_state_dict`（L213-L223）在身份三元组匹配且 `auto_resume` 时取回 run_id；`pre_train` 用 `wandb.init(id=run_id, resume="allow", allow_val_change=True)` 续接同一个 run（L235-L247）。`MultimodalBeakerCallback`（L264-L302）解决续接带来的连锁问题：W&B run 的 config 里还存着**上一个** Beaker 实验的 URL/id，基类回调的普通 `config.update` 遇到值变化会抛错，所以 `_preset_wandb_config`（L284-L297）先用 `allow_val_change=True` 把新实验的 URL/id 写进去，再调 `super().pre_train()` 让基类的 update 变成 no-op。

#### 4.4.4 代码实践

**实践目标**：验证初始化回调的「恢复优先」守卫与调用顺序契约。

**操作步骤**：

1. 阅读 [multimodal_test.py:26-45](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/train/callbacks/multimodal_test.py#L26-L45) 的 `bootstrap` fixture：把 train_module 换成 `Mock(spec=MultimodalOLMoDDPTrainModule)`、把 `_load_siglip_vision_state` 换成假加载器——不打网络、不碰真模型；
2. 对比两条测试：`test_restored_checkpoint_is_never_reinitialized`（L48-L58，`checkpoint_loaded=True`）与 `test_fresh_run_loads_components_and_resets_only_input_rows`（L60-L90）；
3. 运行：

```bash
pytest -v src/test/train/callbacks/multimodal_test.py \
  -k 'restored_checkpoint or fresh_run'
```

**需要观察的现象**：恢复过的 run 里 `train_module.mock_calls == []`、视觉加载器一次都没被调；全新 run 里四个调用按顺序发生——`load_state_dict_direct` → `load_vision_state_dict` → `assert_vision_optimizer_state_synced` → `reset_image_token_rows`（L83-L88 的顺序断言），且 `reset_image_token_rows` 收到 `reset_output_rows=False`；最后两条断言验证 `priority > CheckpointerCallback.priority` 与 `> EvaluatorCallback.priority`（L89-L90）。

**预期结果**：两条测试通过。特别留意顺序断言——它把 4.2 节的「同步闭环」在回调层钉死：视觉加载之后**必须先校验再初始化 token 行**（校验的是纯视觉状态，token 行初始化会再改动 embedding，两者不可交换）。

#### 4.4.5 小练习与答案

**练习 1**：如果 `InitializeMultimodalModelCallback` 的 priority 是 0（与 EvaluatorCallback 同级、按插入序执行），可能出什么问题？

**答案**：取决于回调插入顺序，启动评测（`eval_on_startup`）或 pre-train checkpoint 保存可能先于权重初始化执行——启动评测会测到「未装配」的模型（随机视觉塔），pre-train checkpoint 会把未装配的权重存下来。priority=4 保证初始化最先执行，这两类消费者看到的都是完整模型。

**练习 2**：`RestoreMetricsCallback` 为什么 priority=4（很早）而不是默认 0？

**答案**：它的职责是把 checkpoint 同步的同步骤指标文件合并进 metric saver，这必须发生在**启动评测写同一步快照之前**——否则启动评测先写了一份不完整的快照，旧文件内容就被顶掉了。priority=4 让它抢在 EvaluatorCallback（0）的 `pre_train` 之前执行；两者再配合 `MultimodalMetricSaverCallback` 的「可覆写」语义完成合并。

**练习 3**：`MultimodalCheckpointerCallback` 为什么要「接手」旧 checkpoint？不接手会发生什么？

**答案**：不接手的话，重启 run 的簿记 `_checkpoints` 里没有旧 run 的 checkpoint，裁剪逻辑只管理新 run 自己存的——旧 checkpoint 永远不会被删，随抢占次数增长无限堆积在存储里。接手 + 裁剪让「重启 N 次的 run」与「不中断的 run」留下同样的有界 checkpoint 集合。

---

### 4.5 MultimodalLMEvaluator 与对照组评测：空白图、错图与 CE gap

#### 4.5.1 概念说明

对齐训练最要紧的科学问题是：**模型生成 response 时到底有没有利用图像内容？**光看验证集 CE 的绝对值下降是不够的——CE 下降可能只是模型在背 prompt 分布。本讲的评测器组合用两个「对照组实验」直接回答这个问题：

1. **空白图对照**（`MultimodalBlankImageEvaluator`）：把图像张量整体置零再评测。由于 Molmo2 图像预处理对各通道做了归一化（减均值除标准差），**全零张量恰好等于「均值颜色」的图**——不引入裁剪数或 padding 不匹配，token 序列、labels、crop 几何、图像位置索引全部不变。正常 CE 与空白 CE 的差值就是「图像内容依赖度」的诊断量；
2. **错图配对**（`MultimodalImagePairDataset` + `reference_evaluator`）：找几何完全相同的两条 held-out 样本，把其中一条的图像换给另一条。正确图 CE 与错误图 CE 的差——**CE gap**——为正且大，说明模型确实在读图（图错了损失就升）。

底座 `MultimodalLMEvaluator` 继承 u8-l1 的 `Evaluator` 三段式协议，但有一个与文本侧 `LMEvaluator` 不同的关键约束：它要求训练模块的 `eval_batch()` 返回**标量、已按 loss_masks 加权求和**的 CE——类 docstring 给出理由（[multimodal_lm_evaluator.py:15-18](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/eval/multimodal_lm_evaluator.py#L15-L18)）：避免在 Stage 1 评测中物化全序列的词表 logits。多模态序列很长（图像 token 占大头），逐 token 的 `(B, S-1, V)` logits 张量在评测时纯属浪费。

另一个乘法诊断：`response_prefix_tokens`——只给每个序列**前 N 个受监督位置**计损失（loss_masks 截断，teacher-forced 输入与注意力上下文完全不变）。它回答「模型多快用上图」：若只看前 8 个 response token 时错图 gap 已经拉开，说明图像信息在生成一开始就参与了。

#### 4.5.2 核心流程

评测由 `EvaluatorCallback.perform_eval`（u8-l1）驱动，对每个 evaluator 执行协议循环（[evaluator_callback.py:139-177](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/callbacks/evaluator_callback.py#L139-L177)）：`reset_metrics` → 迭代批次 → `train_module.eval_batch` → `evaluator.update_metrics(batch, ce_loss, logits)` → `eval_duration` 到期停 → `compute_metrics` → 按 `{prefix}/{evaluator.name}/{指标名}` 记指标。

`MultimodalLMEvaluator.update_metrics` 的归一化链路：

```text
eval_batch 返回: ce_loss = Σ_i w_i · ℓ_i        ← 标量、加权求和（w = loss_masks）
batch:          loss_masks (B,S)、labels (B,S)
    ▼
valid = (loss_masks > 0) & (labels != -100)
W     = Σ valid 处的 loss_masks                 ← 本批受监督 token 的权重和
    ▼
ce_loss.update( ce_loss / W ,  weight = W )      ← MeanMetric
    ▼
compute():  Σ_b (ce_b/W_b)·W_b / Σ_b W_b  =  Σ_b ce_b / Σ_b W_b
            ↑ MeanMetric 的乘法天然望远镜抵消 —— 得到全局 token 加权均值 CE
```

写成公式：批次内第 \( i \) 个受监督 token 的损失为 \( \ell_i \)、权重 \( w_i \)，则全局指标

\[ \mathrm{CE} \;=\; \frac{\sum_i w_i \, \ell_i}{\sum_i w_i}, \qquad \mathrm{PPL} = e^{\mathrm{CE}} \]

而 `MeanMetric` 的实现（[metrics.py:67-89](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/eval/metrics.py#L67-L89)）按 `update(value=ce_b/W_b, weight=W_b)` 累计 \( \sum_b (\text{ce}_b/W_b)\cdot W_b = \sum_b \text{ce}_b \)，`compute` 时才对 `weighted_sum` 与 `weight` 各做一次 all_reduce——既得到**精确**的全局加权均值（不是各批均值的平均），又只在 compute 时通信一次。这与 u6-l2/u11-l1 里「全局 token 数归一化」的目标一脉相承：分批除以局部权重、汇总时按权重回乘，恰好还原全局均值。

有 `reference_evaluator` 时（[multimodal_lm_evaluator.py:82-88](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/eval/multimodal_lm_evaluator.py#L82-L88)）：

\[ \text{CE gap} \;=\; \mathrm{CE}_{\text{本评测器}} - \mathrm{CE}_{\text{参照（正确图）}} \]

docstring 说得很清楚：错图评测器的 gap 为正说明图像内容有用（[multimodal_lm_evaluator.py:20-24](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/eval/multimodal_lm_evaluator.py#L20-L24)）。

#### 4.5.3 源码精读

**MultimodalLMEvaluator。** [multimodal_lm_evaluator.py:12-91](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/eval/multimodal_lm_evaluator.py#L12-L91)：

- 构造（L26-L42）：`MeanMetric(device, process_group)` 绑定 DP 进程组；`response_prefix_tokens > 0` 校验；
- `__iter__`（L44-L57）：前缀诊断的实现是一次优雅的掩码乘法——`valid & (valid.cumsum(-1) <= N)` 标出每个序列**前 N 个**受监督位置，只把 `loss_masks` 乘上这个前缀掩码，labels 与输入原样保留，所以注意力上下文与完整评测完全一致，只有计损范围变了；
- `update_metrics`（L59-L80）：先断言 ce_loss 是标量（`numel() != 1` 即配置错误，L66-L72——防止有人喂了未归约的逐 token 损失）；`valid` 同时要求 `loss_masks > 0` 与 `labels != -100`；`divisor = where(W>0, W, 1)` 防零除；`ce_loss.detach()` 不携带梯度；
- `compute_metrics`（L82-L88）：`{"CE loss": ce, "PPL": exp(ce)}` + 可选 `CE gap`。

**MultimodalBlankImageEvaluator。** [multimodal_lm_evaluator.py:94-118](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/eval/multimodal_lm_evaluator.py#L94-L118)：整个子类只覆写 `__iter__`——`transformed["images"] = torch.zeros_like(images)`，且 batch 缺 `images` 张量时抛配置错误（fail-closed，L112-L115）。docstring 对「零=均值颜色」的解读（L97-L101）值得整段读：归一化预处理使全零张量表示均值色的空白对照，**且不引入 crop 数量或 padding 不匹配**；同时提醒它是 content-reliance 诊断、不是视觉理解的完整度量。

**有界错图配对。** [multimodal_image_pairing.py:83-132](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/eval/multimodal_image_pairing.py#L83-L132) 的 `build_bounded_image_pairs`：

- **有界**：只预处理前 `min(max_candidates, len(dataset))` 行、固定 epoch 0——「不扫描训练集、不扫标注清单、不碰源文件」（docstring L91-L92），把评测准备的代价钉死在常数；
- **几何键**（[\_geometry：L60-L72](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/eval/multimodal_image_pairing.py#L60-L72)）：数组种类、dtype、图像形状 + `pooled_patches_idx` 的 dtype/形状/**sha256**——只有几何完全一致的样本才可能互换图像而不破坏 `<im_patch>` token 数不变式（u10-l4）；
- **去重**：`(几何, 图像sha256)` 已见过即跳过（L113-L115）——同一张图配对没有诊断意义；
- **环形配对**：每组洗牌后 `zip(group, group[1:] + group[:1])`（L120-L124）——k 个成员产生 k 对循环配对，人人当一次 recipient 也当一次 donor；
- 凑不够 `examples` 对则报错并提示增大候选或减少样本数（L125-L130）。

回放侧 [MultimodalImagePairDataset：L135-L174](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/eval/multimodal_image_pairing.py#L135-L174)：`get(index, epoch)` 强制 `epoch == 0`；`wrong_images=True` 时读取 donor、校验几何与「像素确实不同」后**只替换图像张量**（L159-L173）——recipient 的 labels、loss 权重、几何、注意力元数据全部保留；任何校验不过抛 `OLMoConfigurationError`（fail-closed：数据若在两次读取间变化，宁可评测失败也不产出不可解释的数字）。

**装配：MultimodalEvaluatorCallbackConfig。** [multimodal.py:390-587](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/callbacks/multimodal.py#L390-L587) 的 `build(trainer)` 把评测器组装成 `MultimodalEvaluatorCallback`：

- 语义（docstring L392-L397）：每个源取配置顺序的**前 `examples_per_source` 行**做 held-out；「mixture 的 loss 权重与校准均值不用于评测」；
- 一批构造期校验（L428-L462）：源名必须存在于 eval_dataset、`examples_per_source` 与 `matched_image_examples` 必须被全局评测批大小（`rank_batch_size × dp_world_size`）整除——保证 DP 各 rank 步数均匀；
- 分词器经 `eval_dataset.build_tokenizer()`（u10-l10 的 `tokenizer_json_split` 语义），collator 统一 pad 到 `sequence_length`；
- 每个源产出 `{name}-validation` 评测器；命中 `blank_image_sources` 加一个 `{name}-blank-image`；命中 `matched_image_sources` 的源走**leader 预处理**：只有 DP leader 解码候选图像并调 `build_bounded_image_pairs`，结果（或异常）经 `broadcast_object` 共享给各 rank（L519-L540）——避免每个 GPU 重复解码同一批候选图；随后产出四个评测器：`{name}-matched-correct`、`{name}-matched-wrong`（带 `reference_evaluator=correct`），以及 `response_prefix_tokens` 启用时的 `-first{N}` 早响应变体（L555-L575）；
- `eval_duration=Duration.steps(max_examples // global_instances)`（L576-L587）截断每轮评测的批数。

**eval 门面。** [eval/__init__.py:5-20](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/eval/__init__.py#L5-L20) 现在导出 6 个名字：u8-l1 讲过的 `Evaluator`/`LMEvaluator`/`Metric`/`MeanMetric`，加上本轮 #936 新增的 `MultimodalLMEvaluator`/`MultimodalBlankImageEvaluator`——外部代码只需要从 `olmo_core.eval` 一个门面拿全部评测器。

#### 4.5.4 代码实践

**实践目标**：不依赖 GPU 与真实模型，用「协议级」驱动方式对比正常评测与空白图对照的批次变换，并亲手算一次 CE gap。

**操作步骤**：

1. 先读测试里的装配验证：[multimodal_test.py:93-152](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/train/callbacks/multimodal_test.py#L93-L152)。`eval_setup` fixture 用假 tokenizer 与 8 条假样本把 `MultimodalEvaluatorCallbackConfig.build` 拉起来，`test_multimodal_evaluators_pair_identical_heldout_examples` 断言：两个评测器共享**同一个** loader（同一步的 held-out 样本）、正常批 `images.count_nonzero() > 0`、空白批全零、且 `input_ids/labels/loss_masks/pooled_patches_idx` 四个字段逐位相等；
2. 写一个独立小脚本（示例代码，非项目原有文件，可放在任意临时目录）：

```python
import torch
from olmo_core.eval import MultimodalLMEvaluator, MultimodalBlankImageEvaluator

batch = {
    "input_ids": torch.randint(0, 100, (2, 6)),
    "labels": torch.randint(0, 100, (2, 6)),
    "loss_masks": torch.ones(2, 6),
    "images": torch.rand(2, 1, 4, 8),          # 随机图像张量（已归一化语义）
    "pooled_patches_idx": torch.arange(4).reshape(1, 4).expand(2, 4),
}

normal = MultimodalLMEvaluator(name="demo", batches=[batch])
blank  = MultimodalBlankImageEvaluator(name="demo-blank", batches=[batch])

nb = next(iter(normal)); bb = next(iter(blank))
assert not torch.equal(nb["images"], bb["images"])
assert torch.equal(nb["input_ids"], bb["input_ids"])         # 除 images 外逐位相同
assert bb["images"].count_nonzero() == 0                     # 空白 = 全零

# 三段式协议：假装模型分别返回不同的标量加权 CE（总和）
# 本例 loss_masks 全 1，权重和 W = 2×6 = 12，故指标 = 总和 / 12
normal.update_metrics(nb, torch.tensor(48.0), None)   # 正常图：加权 CE 总和 48
blank.update_metrics(bb, torch.tensor(66.0), None)    # 看不到图：损失总和升高
print("normal:", normal.compute_metrics())            # {'CE loss': 4.0, 'PPL': e^4.0}
print("blank :", blank.compute_metrics())             # {'CE loss': 5.5, 'PPL': e^5.5}
```

3. 再补一段 CE gap 演示（示例代码）：构造 `wrong = MultimodalLMEvaluator(name="w", batches=[batch], reference_evaluator=correct)`，给 correct/wrong 各喂一个标量加权 CE 总和（如 72.0 与 84.0），`wrong.compute_metrics()` 里会出现 `CE gap = (84-72)/12 = 1.0`——gap 是两个**均值** CE 之差。这正是 [multimodal_test.py:195-197](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/train/callbacks/multimodal_test.py#L195-L197) 用 `update_metrics` + `compute_metrics` 验证的那条断言（测试里喂 6.0 与 12.0、权重和为 6，gap 恰为 1.0）。

**需要观察的现象**：空白评测器产出的批次只有 `images` 变成全零，其余字段与正常评测逐位一致；协议驱动下两个评测器给出不同的 CE/PPL，差值（正常 − 空白）就是你手工构造的「图像内容依赖度」。

**预期结果**：脚本打印出两组指标，空白 CE 高于正常 CE。**注意**：这里我们用手工指定的标量 CE 绕过了真实模型前向——「真实的多模态模型在空白图上损失升高多少」需要实际权重与图像数据，属于训练中的真实 run 才能得到的观测，**待本地验证**（若有单卡环境，可用 u10-l3 的 `MultimodalLMConfig.molmo2_0_6B()` 小模型加随机图前向构造真实对照）。

#### 4.5.5 小练习与答案

**练习 1**：为什么 `update_metrics` 坚持要求标量 ce_loss（`numel() != 1` 即抛错），而文本侧 `LMEvaluator` 接受逐 token 的形状？

**答案**：文本 `LMEvaluator` 需要按数据集分桶统计（u8-l1），所以吃逐 token CE；多模态侧为了在长序列（图像 token 大头）下避免物化 `(B, S, V)` logits，`eval_batch` 直接在模型内部完成加权求和返回标量——评测器因此把「必须是标量」写成硬约束，防止两种约定被混用后静默算错。

**练习 2**：`MeanMetric.update(ce_loss/W, weight=W)` 为什么等价于全局 token 加权均值，而不是「各批均值的平均」？

**答案**：MeanMetric 累计的是 value×weight = (ce_b/W_b)·W_b = ce_b 与 weight = W_b；compute 时对两个累计量各 all_reduce 一次再相除，得到 Σce_b / ΣW_b——分子分母都是全局和。若改成先对各批均值再简单平均，批间 token 数不均时结果会偏向小批（与 u6-l2 修复前的「各 rank 均值的平均」同构的偏差）。

**练习 3**：错图配对为什么用「几何完全一致（含 pooled_patches_idx 的 sha256）」而不是只匹配图像尺寸？

**答案**：`<im_patch>` token 数由 pooled 特征数决定，position、注意力掩码、crop 几何都依赖它。若只匹配尺寸而 pooling 索引不同，换图后 token 结构与图像张量对不上，模型前向要么报错要么给出无法归因的损失。几何键（数组种类、dtype、形状、pooled idx 的 sha256）保证换图是**唯一**的变量——CE gap 才能被干净地归因于「图像内容错了」。

## 5. 综合实践

**综合实践目标**：把本讲四个模块串成一条「一次优化器步的全景审计」，填出下面的审计表（所有信息都来自本讲读过的源码与测试）：

| 时刻 | 谁在做 | 调用的优化器方法/回调钩子 | 防护机制 |
| --- | --- | --- | --- |
| 优化器 build | `MultimodalOLMoDDPOptimizerConfig.build` | 物化 FP32 主参数 | （继承父类） |
| 训练开始（全新 run） | `InitializeMultimodalModelCallback.pre_train` | ① LM `load_state_dict_direct` ② `load_vision_state_dict` → `_copy_model_params_to_main_params(名字)` ③ `assert_vision_optimizer_state_synced` ④ `reset_image_token_rows` → `_copy_model_param_rows_to_main_params` | `checkpoint_loaded` 守卫、KeyError fail-closed、allclose 校验 |
| 训练开始（续训 run） | `MultimodalCheckpointerCallback` / `RestoreMetricsCallback` / `MultimodalWandBCallback` | 接手旧 checkpoint、恢复指标、续接 W&B run | rank0 独占扫描 + broadcast、身份匹配 |
| 每个优化步（裁剪） | `MultimodalOLMoDDPOptimizer._clip_grad` | 分组算范数 → 每组独立系数 → （可选）nan_to_num | 不相交完备校验、PP 不支持守卫 |
| 每个优化步（更新） | `get_step_factor` + `foreach_adamw_step` | 父类 spike 判据 × finite、step_factor 乘进每项 | 统计基线换出、严格 no-op |
| 评测间隔步 | `MultimodalEvaluatorCallbackConfig.build` 产出的评测器家族 | `{name}-validation` / `-blank-image` / `-matched-correct` / `-matched-wrong`(-firstN) | 标量 CE 约束、leader 预处理 + broadcast、几何 fail-closed |

**操作步骤**：

1. 把三个 CPU 测试文件全部跑一遍（依赖装好的前提下）：

```bash
pytest -v src/test/optim/multimodal_optimizer_test.py
pytest -v src/test/train/callbacks/multimodal_test.py
```

   观察输出里每个测试名与你在源码里读到的行为一一对应；哪个断言失败就回到对应小节的源码精读复核；
2. 做 4.5.4 的协议级迷你脚本，把「正常 vs 空白」的 CE 差与 `CE gap` 都亲手算一遍；
3. 回答串联问题（自测）：**为什么这三个组件必须同时存在？** 提示——试着在脑中推演删掉任何一环的后果：没有部分重同步 → 引导被第一步覆盖；没有分组裁剪 → 连接器与 LM 互相绑架、且没有隔离清零的载体；没有对照组评测 → 无法证明「模型在看图」这个对齐训练的根本目标是否达成。

**预期结果**：测试全绿；审计表能不看讲义独立填出；能用自己的话讲清楚「一次 step 里，梯度从三个组件汇入、按组独立缩放、再经一次（可能被跳过的）foreach AdamW 更新写回 FP32 主参数」的完整链路。

## 6. 本讲小结

- **`MultimodalOLMoDDPOptimizer`** 在父类之上加了三件事：按 `scheduler_name` 逻辑调度组**独立裁剪**（连接器/视觉/LM 各用各的系数，总范数口径不变）、fnmatch 模式的**逐组件梯度范数诊断**（只读不写、按 `diagnostics_interval` 采样）、可选的**非有限梯度跳步**；配方里三个 `OptimGroupOverride` 实际形成 connector（含图像 embedding 行）/vision/默认 LM 三组。
- **部分主参数重同步**是 OLMoDDP「优化器持有 FP32 主参数」所有权模型与「预训练权重迟到加载」的和解：整张量同步（视觉塔）、行级同步（图像 token embedding 行）、checkpoint 就地加载后的 `_load_resync_names` 补同步，三处都 fail-closed 并以 allclose 校验收尾。
- **非有限梯度跳步**与文本侧 `SkipStepOptimizer` 是互补的两层：后者（包装器）拦「有限但异常」的 loss spike，前者（子类内建）把「非有限」的硬故障降级为跳步——先 `nan_to_num_` 清零坏组（否则 inf×0=NaN 会经 grad² 焊进二阶动量），再把坏样本从滚动统计里换出，最后 step_factor=0 做严格 no-op。
- **回调家族全部子类化共享回调**：`InitializeMultimodalModelCallback`（priority=4，恢复优先、三段式装权重）负责引导；MetricSaver/Restore/Evaluator/Checkpointer/WandB/Beaker 六个变体负责可抢占、可续训的簿记——同步骤指标快照可覆写、旧 checkpoint 被接手并裁剪、W&B run 跨重启续接。
- **评测器用对照组回答科学问题**：`MultimodalLMEvaluator` 只吃标量加权 CE（MeanMetric 的乘法恰好望远镜还原全局 token 加权均值）；`MultimodalBlankImageEvaluator` 全零=均值色空白对照；`build_bounded_image_pairs` + `MultimodalImagePairDataset` 做几何严格一致的错图配对，`CE gap` 为正说明模型真的在读图；`response_prefix_tokens` 则量测「多快用上图」。

## 7. 下一步学习建议

本讲补齐了对齐训练的外围组件，接下来两条线：

1. **u11-l3（对齐数据源）**：本讲的评测与训练都消费 `MultimodalMixtureConfig` 组装的数据源，但还没讲数据本身从哪来——`PretrainingReplay` 如何从预训练 checkpoint 回放文本、OCR/audited alignment 感知数据如何做 image-disjoint provenance 选择、`annotation_sampling="one"` 如何让 document mode 可行。这是理解「joint 阶段 16 条文本 + 112 条视觉序列」配方的最后一块拼图；
2. **u11-l4（Vision-Align 流水线）**：把 u11-l1（模型/训练模块）、本讲（优化器/回调/评测器）、u11-l3（数据）三层装配成 bridge→perception→joint 三阶段流水线——重点看 `MULTIMODAL_OVERRIDES` 如何只覆盖差异字段、阶段间 checkpoint handoff 如何被 `stage_complete.json` 保护，以及 `export_multimodal_olmoddp.py` 如何导出产物。

复习建议：如果对 `get_step_factor` 的滚动统计或 `foreach_adamw_step` 的 step_factor 语义感到生疏，回读 u5-l3；`MeanMetric` 与三段式评测协议的分布式细节在 u8-l1；本讲反复出现的「FP32 主参数 + BF16 模型参数」所有权模型在 u10-l9。
