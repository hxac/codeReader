# u4-l5 训练中的评估循环

## 1. 本讲目标

前四讲我们走通了「入口装配 → fit 主循环 → 微批次梯度累积 → train_step」。训练循环只低头拉车还不够，还需要定期抬头看路——**评估（evaluation）** 就是训练过程中的"看路"环节：每隔若干步，暂停训练，在 held-out 数据上算一组指标，回答"模型现在到底学得怎么样"。

本讲聚焦三个问题：

1. **谁在评？** `Evaluator` 这个数据结构长什么样，它的 `reset → update → compute` 生命周期如何运转。
2. **怎么组装？** `build_evaluators` 如何把 YAML 里的 `evaluators:` 配置段变成两类评估器——语言模型困惑度（`lm`）与下游任务（`downstream`）。
3. **何时评、结果去哪？** `Trainer.eval()` 与 `fit()` 中的触发点（`eval_interval`、`eval_on_load`），以及指标如何被命名、聚合并写入控制台与 wandb。

学完本讲，你应该能：为一个 CPU 小训练配置亲手添加一个 `lm` 评估器，跑几步训练，在日志中找到形如 `eval/.../CrossEntropyLoss` 的指标，并解释它的数值含义。

## 2. 前置知识

### 2.1 torchmetrics 的 Metric 三段式

OLMo 的评估指标不自己造轮子，直接用 [`torchmetrics`](https://torchmetrics.readthedocs.io/) 库。它的每个指标对象都遵循同一个生命周期：

- `reset()`：清空累计的内部状态（如累加和、样本计数）；
- `update(value)`：喂进一批观测值，内部累计；
- `compute()`：根据累计状态算出最终标量。

本讲最常用的是 `MeanMetric`——算术平均。默认每次 `update(x)` 等价于权重 1 的加权平均：

\[ \bar{x} = \frac{\sum_i w_i x_i}{\sum_i w_i} = \frac{1}{N}\sum_{i=1}^{N} x_i \]

### 2.2 train 模式与 eval 模式

`nn.Module` 有 `train()` / `eval()` 两个模式开关。对 OLMo 这种含 dropout 的模型，`eval()` 会关闭 dropout，保证评估结果确定、可复现。**评估前切 `eval()`、评估后切回 `train()`** 是训练循环的固定礼仪。

### 2.3 no_grad 与推理加速

评估不需要反传梯度，因此前向包在 `torch.no_grad()` 里，不记录计算图、省显存。OLMo 特意不用更激进的 `torch.inference_mode()`，源码注释说明原因是它与 `torch.compile()` 不兼容（后面源码精读会看到）。

### 2.4 交叉熵与困惑度

语言模型训练目标是最大化每个 token 的对数似然，等价于最小化交叉熵（CE，单位 nat）。**困惑度（Perplexity, PPL）** 是 CE 的指数：

\[ \mathrm{PPL} = e^{H} \]

直觉上 PPL ≈ "模型在每个位置平均在多少个候选里犹豫"。一个关键基线：对词表大小为 \(V\) 的完全随机（均匀）模型，\(H_0 = \ln V\)。OLMo 的 tiny 配置词表为 50257，故 \(H_0 = \ln 50257 \approx 10.82\)，\(\mathrm{PPL}_0 = 50257\)。**训练有效的标志就是 eval CE 从 10.8 附近持续下降**。

### 2.5 复习：损失计算与 reduction="none"

u4-l3 讲过 `model_forward` 的 `loss_reduction` 参数。训练路径用 `"sum"`（配合微批次梯度累积）；评估路径用 `"none"`——`F.cross_entropy` 返回**每个位置的逐元素损失**而不是标量。本讲会看到评估如何在此基础上做平均。另外 PyTorch 规定：`reduction="none"` 时被 `ignore_index`（OLMo 中为 -100）遮掉的位置返回 0。

## 3. 本讲源码地图

| 文件 | 作用 |
| --- | --- |
| [olmo/eval/evaluator.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/eval/evaluator.py) | `Evaluator` 数据结构与指标生命周期（全文仅 86 行，本讲主角） |
| [olmo/eval/__init__.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/eval/__init__.py) | 构建工厂：`build_evaluator` / `build_evaluators` / `build_downstream_evaluator` |
| [olmo/train.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py) | `Trainer.eval()` / `eval_step` / `eval_batch`，以及 `fit()` 中的评估触发点 |
| [olmo/config.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py) | `EvaluatorConfig` / `EvaluatorType` 与 `eval_interval` 等训练级字段 |
| [olmo/data/__init__.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py) | `build_eval_dataloader` 与 `build_memmap_dataset`（metadata 注入点） |
| [configs/tiny/OLMo-20M.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml) | 官方 tiny 配置：lm 多数据集 + downstream 两类评估器的真实写法 |
| [test_fixtures/train_tiny.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/test_fixtures/train_tiny.yaml) / [test_fixtures/train_tiny_with_evaluator.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/test_fixtures/train_tiny_with_evaluator.yaml) | CPU 小训练配置及其"加了评估器"版本（综合实践的模板） |
| [scripts/prepare_memmap_dataset.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py) | 从 json.gz 生成评估用 .npy 数据（u2-l3 已精读） |
| [.github/workflows/main.yml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/.github/workflows/main.yml) | CI 生成评估数据的标准命令（综合实践直接复用） |

## 4. 核心概念与源码讲解

### 4.1 Evaluator：评估器的数据结构与生命周期

#### 4.1.1 概念说明

`Evaluator` 是 OLMo 评估体系的最小单元：**一份 held-out 数据（`eval_loader`）+ 一个或一组指标（`eval_metric`）+ 一个名字（`label`）**。一个训练任务可以挂任意多个 Evaluator——比如官方 tiny 配置挂了 1 个 lm 评估器（内含 11 个数据集）加 20 多个 downstream 评估器。

为什么需要它？因为"评估"本身是个可组合的正交概念：数据从哪来、算什么指标、算多少批，这三件事彼此独立。把三者打包成一个 dataclass，`Trainer` 就能用统一的方式遍历所有评估器，而不关心每个评估器内部差异。

`type` 字段把评估分成两类（`EvaluatorType` 枚举只有两个值）：

- **`lm`（语言建模）**：在普通文本上算交叉熵与困惑度，衡量"语言建模基本功"；
- **`downstream`（下游任务）**：在多选题式任务（PIQA、MMLU 等）上算答题准确率，衡量"能力"。

#### 4.1.2 核心流程

一个 Evaluator 的完整生命周期由三段构成，分别对应 dataclass 的三个方法：

```text
            ┌──────────────────────────────────────────────┐
            │  Trainer.eval() 逐 evaluator 循环             │
            └──────────────────────────────────────────────┘
  ① reset_metrics()     清零所有指标的内部累计状态
            │
            ▼
  ② update_metrics(batch, ce_loss, logits)   每个 eval batch 调一次
            │    lm:         按样本把 loss 喂给 MeanMetric
            │    downstream: 把 (batch, logits) 喂给 ICLMetric
            ▼
  ③ compute_metrics()    把累计状态折叠成 {指标名: 标量} 字典
```

这正是 torchmetrics `reset/update/compute` 三段式的薄封装——`Evaluator` 本身不存任何中间数值，全部状态都藏在 `eval_metric` 对象里。

#### 4.1.3 源码精读

先看数据结构本身——[olmo/eval/evaluator.py:L14-L20](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/eval/evaluator.py#L14-L20) 定义了 `Evaluator` 的五个字段：

```python
@dataclass
class Evaluator:
    label: str
    type: EvaluatorType
    eval_loader: DataLoader
    eval_metric: Union[Metric, Dict[str, Metric]]
    subset_num_batches: Optional[int] = None
```

- `eval_metric` 是**单指标或指标字典**——这个 Union 类型正是 lm 评估器两种数据组织方式（单数据源 vs 多数据集）的伏笔；
- `subset_num_batches` 是这个评估器专属的"只评前多少批"覆盖项（4.3 节讲优先级）。

[olmo/eval/evaluator.py:L22-L27](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/eval/evaluator.py#L22-L27) 的 `reset_metrics` 对 Union 类型做了双分支分发——单指标直接 reset，字典则逐个 reset。

再看 `update_metrics` 的 lm 分支，[olmo/eval/evaluator.py:L76-L83](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/eval/evaluator.py#L76-L83)：

```python
for metadata, instance_loss in zip(batch["metadata"], ce_loss):
    if isinstance(self.eval_metric, dict):
        metric = self.eval_metric[metadata["label"]]
    else:
        metric = self.eval_metric
    metric.update(instance_loss)
```

这段做了两件事：

1. **按样本更新**：`ce_loss` 形状是 `(batch_size,)`——每个样本一个标量损失（4.3 节会看到它是怎么来的），逐样本喂给指标；
2. **按数据集路由**：若指标是字典，用 `batch["metadata"][i]["label"]` 找到该样本属于哪个数据集，喂给对应的 `MeanMetric`。这个 `label` 元数据是 `build_memmap_dataset` 在构造数据集时写进每个样本的（见 4.2.3）。

最后是 `compute_metrics` 的 lm 分支，[olmo/eval/evaluator.py:L37-L63](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/eval/evaluator.py#L37-L63)。核心是给每个指标起名字并求值，[olmo/eval/evaluator.py:L44-L62](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/eval/evaluator.py#L44-L62)：

```python
for label in sorted(metrics.keys()):
    metric = metrics[label]
    ...
    loss = metric.compute()
    if loss.isnan().item():
        continue
    else:
        out[f"eval/{label}/CrossEntropyLoss"] = loss.item()
        out[f"eval/{label}/Perplexity"] = torch.exp(loss).item()
```

三个要点：

- **指标键名**：`eval/{label}/CrossEntropyLoss` 与 `eval/{label}/Perplexity`，其中 `Perplexity = exp(CE)` 直接在这里算好；
- **label 的来源会变**：单指标时被包成 `{self.label: metric}`（[L40-L41](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/eval/evaluator.py#L40-L41)），此时用**评估器自己的 label**；指标字典时用**各数据集的 label**——所以 tiny 配置里那个名为 `all-small-ppl-validation` 的评估器，产出的键是 `eval/c4_en-validation/...` 而不是 `eval/all-small-ppl-validation/...`（见 4.4）；
- **NaN 防御**，[olmo/eval/evaluator.py:L48-L59](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/eval/evaluator.py#L48-L59)：若某指标累计权重为 0（`metric.weight.item() == 0.0`，即本轮一次都没 update 过），先补一次 `metric.update(0.0, 0.0)`——权重为 0，不影响均值，只是让 `compute()` 不至于在"零样本"下报错；若 compute 出来仍是 NaN（多数据集评估被 `subset_num_batches` 截短时，排在后面的数据集可能一个样本都没轮到），则整个键直接跳过。这是分布式采样 + 子集截断组合下的真实边界场景。

对照 downstream 分支（[olmo/eval/evaluator.py:L29-L36](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/eval/evaluator.py#L29-L36) 与 [L73-L75](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/eval/evaluator.py#L73-L75)）：downstream 的 `update` 只需要 `(batch, logits)`（ICLMetric 内部自己拿 logits 算各候选项得分），compute 出的键形如 `eval/downstream/{label}_{metric_type}`（如 `eval/downstream/piqa_acc`），细节留待 u8-l1 展开。

#### 4.1.4 代码实践

**实践目标**：不依赖模型和数据，只用 torchmetrics 手工复现 Evaluator 的 lm 指标生命周期，弄清均值口径与 `weight` 字段的关系。

**操作步骤**（示例代码，非项目原有代码）：

```python
# 示例代码：复现 Evaluator 的 reset/update/compute 生命周期
import torch
from torchmetrics import MeanMetric

metric = MeanMetric(nan_strategy="error")   # 与 build_evaluator 的 make_metric 完全一致
metric.update(torch.tensor(2.0))            # 模拟 3 个样本的逐样本损失
metric.update(torch.tensor(3.0))
metric.update(torch.tensor(4.0))
ce = metric.compute()
print("CE =", ce.item(), "| PPL =", torch.exp(ce).item())
print("累计权重(样本数) =", metric.weight.item())

metric.reset()                              # 对应 reset_metrics()
print("reset 后权重 =", metric.weight.item())  # 应为 0.0 → 即 compute_metrics 里检查的值
```

**需要观察的现象**：

- `compute()` 的结果是否等于三个样本损失的算术平均；
- `weight` 是否就是累计的样本计数；
- `reset()` 后 `weight` 是否归零。

**预期结果**（按 MeanMetric 语义数学推演，实际输出格式待本地验证）：CE = (2+3+4)/3 = **3.0**，PPL = e³ ≈ **20.086**，权重 = 3.0，reset 后权重 = 0.0。其中"reset 后权重为 0"正是 [evaluator.py:L48](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/eval/evaluator.py#L48) 那个分支判断的物理含义。

#### 4.1.5 小练习与答案

**练习 1**：一个 lm 评估器用 `data.datasets` 配了 3 个数据集，一轮完整评估后 `compute_metrics` 最多返回几个键？

**答案**：最多 6 个。每个数据集 label 产出 `CrossEntropyLoss` 和 `Perplexity` 两个键（[evaluator.py:L61-L62](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/eval/evaluator.py#L61-L62)），3 × 2 = 6。若有数据集本轮没被 update 到，对应的键会被跳过。

**练习 2**：`update_metrics` 的 lm 分支为什么要 `zip(batch["metadata"], ce_loss)` 逐样本循环，而不是一句 `metric.update(ce_loss.mean())`？

**答案**：两个原因。① 多数据集模式下每个样本要按 `metadata["label"]` 路由到各自数据集的 MeanMetric（[L79-L80](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/eval/evaluator.py#L79-L80)），先整体求均值就无法拆分归属；② 即使单数据集，逐样本 update 与先 `mean` 再 update 在等权重时数值相同，但逐样本写法让两种模式共用同一条代码路径。

**练习 3**：`subset_num_batches=2` 时配了 3 个数据集的 lm 评估器，`compute_metrics` 会发生什么？

**答案**：评估循环只跑前 2 个 batch，可能只覆盖部分数据集的样本。没轮到的数据集其 MeanMetric 权重为 0，触发 [L48-L54](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/eval/evaluator.py#L48-L54) 的兜底：先补一次 `update(0.0, 0.0)`（权重 0 不影响均值），compute 若仍为 NaN 则跳过该数据集的两个键，不崩溃、不污染其他数据集的结果。

### 4.2 Evaluator 构建：从 EvaluatorConfig 到可运行的评估器

#### 4.2.1 概念说明

YAML 里的 `evaluators:` 是一个列表，每项是一个 `EvaluatorConfig`。构建管线是三层漏斗：

```text
TrainConfig.evaluators: List[EvaluatorConfig]      (YAML)
        │
        ▼ build_evaluators(cfg, device)             总入口：建一次 tokenizer，逐项分发
        │
        ▼ build_evaluator(cfg, eval_cfg, tokenizer, device)
        │
   ┌────┴─────────────────────────────┐
   ▼ type == lm                       ▼ type == downstream
build_eval_dataloader + MeanMetric   label_to_task_map 查任务类
+ DataCollator                       + 任务自带 dataset/collate_fn
                                     + ICLMetric
```

两类评估器的本质差异：**lm 评估器复用训练侧的数据流水线**（MemMapDataset + DataCollator，u2-l2/u2-l5 的知识），只是换一份 held-out 数据；**downstream 评估器则自带整套数据集**——任务类自己知道怎么把一道多选题变成模型输入。

#### 4.2.2 核心流程

- `build_evaluators`（[eval/__init__.py:L109-L114](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/eval/__init__.py#L109-L114)）：先用 `Tokenizer.from_train_config(cfg)` 建一次 tokenizer（所有评估器共享），然后对 `cfg.evaluators` 逐项调用 `build_evaluator`。
- 配置侧，[olmo/config.py:L671-L677](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L671-L677)：

```python
@dataclass
class EvaluatorConfig(BaseConfig):
    label: str
    type: EvaluatorType = EvaluatorType.lm
    data: DataConfig = field(default_factory=DataConfig)
    device_eval_batch_size: Optional[int] = None
    subset_num_batches: Optional[int] = None
```

注意 `type` **默认是 `lm`**（[EvaluatorType 定义于 olmo/config.py:L666-L668](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L666-L668)，只有 `downstream` 和 `lm` 两个值）——所以 tiny 配置里 lm 评估器不写 `type`，而 downstream 评估器必须显式写 `type: downstream`。

#### 4.2.3 源码精读

**lm 分支**，[olmo/eval/__init__.py:L79-L96](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/eval/__init__.py#L79-L96)：

```python
elif eval_config.type == EvaluatorType.lm:
    eval_loader = build_eval_dataloader(
        train_config, eval_config.data,
        eval_config.device_eval_batch_size or train_config.device_eval_batch_size,
    )

    def make_metric():
        return MeanMetric(nan_strategy="error").to(device)

    if eval_config.data.paths:
        eval_metric = make_metric()                      # 单数据源 → 单指标
    elif eval_config.data.datasets:
        eval_metric = {label: make_metric() for label in eval_config.data.datasets.keys()}
    else:
        raise OLMoConfigurationError(...)
```

三个决策点：

1. **评估批大小**：`EvaluatorConfig.device_eval_batch_size` 优先，没设则回退到训练配置的 `device_eval_batch_size`（[TrainConfig 定义于 olmo/config.py:L1162-L1165](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1162-L1165)，默认 16）。tiny 配置用插值 `device_eval_batch_size: ${device_train_microbatch_size}` 复用训练微批大小。
2. **指标形态由数据组织方式决定**：`data.paths`（单数据源）→ 单 `MeanMetric`；`data.datasets`（`Dict[str, List[str]]`，label → 路径列表）→ 每个数据集一个 `MeanMetric`。两者互斥（[DataConfig 定义于 olmo/config.py:L609-L612](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L609-L612)），都不给则抛 `OLMoConfigurationError`。
3. **`nan_strategy="error"`**：评估中真出现 NaN loss 会直接炸出来（fail loudly），而不是静默吞掉——与 u4-l4 讲过的训练 NaN fail-loudly 哲学一致。

**metadata 的 label 是怎么注入的**：`build_eval_dataloader` 最终调 `build_memmap_dataset`，后者在 [olmo/data/__init__.py:L27-L40](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L27-L40) 做了 paths 与 datasets 的分流：

```python
if data_config.paths:
    ...
    for path in paths:
        metadata.append({"path": str(path)})
elif data_config.datasets:
    for label in sorted(data_config.datasets.keys()):
        label_paths = data_config.datasets[label]
        paths.extend(label_paths)
        metadata.extend([{"label": label}] * len(label_paths))
```

即：多数据集模式下，来自同一数据集的每个 chunk 实例都携带 `{"label": ...}` 元数据；经 `include_instance_metadata=True`（[L46](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L46)）随样本进入 batch 的 `metadata` 字段——这正是 4.1.3 中 `update_metrics` 路由所依赖的桥梁。**数据集 label 在数据构建期就已焊死在每个样本上**，评估循环无需再做任何对齐。

**评估 DataLoader 的组装**，[olmo/data/__init__.py:L98-L113](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L98-L113)：与训练线（u2-l4 的 IterableDataset）不同，评估线是普通的 `MemMapDataset + DataCollator + DistributedSampler`——按索引随机访问、跨 rank 不重不漏。两个细节：

- `drop_last=True` 时会把 batch size 收紧到 `len(dataset) // world_size`（[L100-L104](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L100-L104)），防止小数据集在某些 rank 上无批可取；
- 评估 sampler 的 `shuffle` 默认是 **True**（[L96](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L96) 与 [L105-L113](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L105-L113)），但种子固定（`data_config.seed or train_config.seed`），所以**打乱但确定**——这也是 4.1.3 中"subset 截短可能漏掉某些数据集"的根源：样本顺序被打乱后，前 N 批未必覆盖所有 label。

**downstream 分支**，[olmo/eval/__init__.py:L31-L35](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/eval/__init__.py#L31-L35)：用 `label_to_task_map[eval_cfg.label]` 查出任务类（注册表值可以是 `(class, kwargs)` 元组），实例化任务数据集；任务自带 `collate_fn`（[L48-L58](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/eval/__init__.py#L48-L58)），sampler 则 `shuffle=False`（[L40-L47](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/eval/__init__.py#L40-L47)，下游评估按固定顺序全量跑）；指标由 [L59](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/eval/__init__.py#L59) 的 `ICLMetric(metric_type=ds_eval_dataset.metric_type)` 创建，任务自己声明用哪种打分口径（acc/ce_loss 等）。本讲只需记住：downstream 的一切特殊逻辑都封装在任务类里，Trainer 看到的仍是同一种 Evaluator。

最后，Trainer 通过一个字段持有全部评估器——[olmo/train.py:L217](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L217) 的 `evaluators: List[Evaluator]`；装配发生在训练入口、模型构建之前——[scripts/train.py:L134-L136](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L134-L136)。

#### 4.2.4 代码实践

**实践目标**：把项目自带的评估器 fixture 配置变成活的 Evaluator 对象，检查两个评估器的内部结构差异。

**操作步骤**：

1. 先生成评估数据（与 CI 的 Data pipeline 任务完全相同的命令，见 [.github/workflows/main.yml:L73](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/.github/workflows/main.yml#L73)）：

```bash
python scripts/prepare_memmap_dataset.py test_fixtures/*.json.gz -o /tmp/c4-sample.npy --validate --ack-deprecated
```

2. 运行以下脚本（示例代码；注意 `tokenizer.identifier: "gpt2"` 首次运行需联网从 HF Hub 下载词表）：

```python
# 示例代码：构建并解剖评估器
import torch
from olmo.config import TrainConfig
from olmo.eval import build_evaluators   # 注意：需按子模块路径导入（见 u1-l1）

cfg = TrainConfig.load("test_fixtures/train_tiny_with_evaluator.yaml")
evaluators = build_evaluators(cfg, torch.device("cpu"))
for ev in evaluators:
    metric = ev.eval_metric
    metric_desc = (
        f"Dict[{', '.join(sorted(metric.keys()))}]" if isinstance(metric, dict)
        else type(metric).__name__
    )
    print(f"label={ev.label} | type={ev.type} | subset={ev.subset_num_batches} "
          f"| batches={len(ev.eval_loader)} | metric={metric_desc}")
```

**需要观察的现象**：打印出了几个评估器？它们的 `type`、指标类型、批次数各是什么？

**预期结果**：恰好 2 个评估器（与配置中 `evaluators:` 列表一致）：

- `c4-validation`：`type=lm`，指标是单个 `MeanMetric`（因为用了 `data.paths`），`subset_num_batches=5`；
- `piqa`：`type=downstream`，指标是单个 `ICLMetric`，`subset_num_batches=8`。

`len(eval_loader)`（数据总批数）取决于 c4-sample.npy 的实际 token 数除以 chunk_size 512 与评估批大小 4，具体数值待本地验证。对比模板：fixture 中 lm 评估器的真实字段见 [test_fixtures/train_tiny_with_evaluator.yaml:L33-L42](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/test_fixtures/train_tiny_with_evaluator.yaml#L33-L42)。

#### 4.2.5 小练习与答案

**练习 1**：lm 评估器用 `data.paths` 与用 `data.datasets` 有哪三点差异？

**答案**：① 指标对象：单 `MeanMetric` vs 每数据集一个 `MeanMetric` 字典；② 指标键名：用评估器自身 label vs 用各数据集 label（4.1.3）；③ 样本 metadata：`{"path": ...}` vs `{"label": ...}`——后者才能支撑 update 时的按 label 路由。

**练习 2**：为什么 `build_eval_dataloader` 在 `drop_last=True` 时要主动收紧 batch size？

**答案**：评估数据集往往很小（如几百个实例），若 `batch_size > len(dataset) // world_size`，DistributedSampler 会因某些 rank 分不到整批而报错或各 rank 批数不一致；代码用 `min(batch_size, samples_per_device)` 收紧并断言大于 0（[data/__init__.py:L100-L104](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L100-L104)）。

**练习 3**：`build_evaluators` 里 tokenizer 是每个评估器建一次，还是共享一个？

**答案**：共享一个。[eval/__init__.py:L109-L114](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/eval/__init__.py#L109-L114) 中 `Tokenizer.from_train_config(cfg)` 只在循环外调用一次，循环体内逐项传递。

### 4.3 评估循环：Trainer.eval() 与 fit() 的触发点

#### 4.3.1 概念说明

评估循环回答两个问题：**何时评**（fit 主循环里的触发条件）与**怎么评**（`Trainer.eval()` 的编排）。它与训练循环的关系是"嵌套"而非"平行"——评估不打断 fit 的步进结构，只是在特定步数上插入一整段独立流程：切 eval 模式 → 跑所有评估器 → 收指标 → 切回 train 模式。这保证评估结束后训练从完全相同的状态继续。

一个容易忽略的设计约束：**评估不能污染训练状态**。梯度要清掉、dropout 要关掉、吞吐统计要剔除评估耗时、评估结束模型要切回 train 模式——下面源码会逐一看到这四个"防污染"动作。

#### 4.3.2 核心流程

`fit()` 主循环中评估的触发条件（[olmo/train.py:L1311-L1314](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1311-L1314)）：

```python
if not cancel_initiated and (
    self.global_step % self.cfg.eval_interval == 0 or self.global_step >= stop_at
):
```

即：**每隔 `eval_interval` 步（默认 1000）评一次；或在临近停机（`global_step >= stop_at`）时强制评一次**——后者保证即使步数没对齐 `eval_interval`，训练结束前也总有一次"临终评估"。

触发后 `Trainer.eval()` 的完整编排（[olmo/train.py:L1011-L1055](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1011-L1055)）：

```text
fit() 步进到 global_step % eval_interval == 0
   │
   ▼ Trainer.eval()
   ├─ ① optim.zero_grad(set_to_none=True)   # 释放上一步的梯度图引用
   ├─ ② dist_model.eval()                   # 关 dropout
   │
   ├─ ③ 逐 evaluator：
   │    ├─ reset_metrics()                   # 指标清零
   │    ├─ num_eval_batches = evaluator.subset_num_batches ?? cfg.eval_subset_num_batches
   │    │      （>0 时再 min(…, len(loader)) 截断，islice 只取前 N 批）
   │    ├─ for batch: eval_step(batch, evaluator)
   │    │      move_to_device → no_grad 前向 → update_metrics → barrier
   │    ├─ compute_metrics() → 汇入 eval_metrics 字典
   │    └─ log_metrics_to_console(label, metrics) → del 迭代器
   │
   ├─ ④ 若 cfg.compile 非空 → torch.compiler.reset()
   └─ 返回 eval_metrics 字典
   │
   ▼ 回到 fit()
   ├─ wandb.log(eval_metrics, step=global_step)
   ├─ speed_monitor.reset()                  # 吞吐统计剔除评估耗时
   └─ dist_model.train()                     # 切回训练模式
```

#### 4.3.3 源码精读

**入口三件事**，[olmo/train.py:L1011-L1014](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1011-L1014)：`zero_grad(set_to_none=True)` 把上一步训练遗留的梯度引用释放掉（评估不反传，留着只会白占显存）；`dist_model.eval()` 关闭 dropout。注意操作的是**分布式包装后的** `dist_model`（DDP/FSDP/Single 壳，u4-l1），模式切换会传导到内部裸模型。

**子集截断的优先级**，[olmo/train.py:L1026-L1034](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1026-L1034)：

```python
num_eval_batches = (
    evaluator.subset_num_batches
    if evaluator.subset_num_batches is not None
    else self.cfg.eval_subset_num_batches
)
if num_eval_batches > 0:
    num_eval_batches = min(num_eval_batches, len(evaluator.eval_loader))
    eval_batches = islice(eval_batches, num_eval_batches)
```

规则：**评估器自己的 `subset_num_batches` 优先，没配则用训练级的 `eval_subset_num_batches`**（[olmo/config.py:L1167-L1170](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1167-L1170)，默认 -1）。-1/非正数意味着**全量评估**——`if num_eval_batches > 0` 不成立，迭代器不被截断，跑完整个 loader。这个"每评估器可单独覆盖"的设计让官方配置可以：下游任务全量评（准确率需要足够样本），而 lm 评估按数据集分别限量。

**单批评估 `eval_step`**，[olmo/train.py:L919-L932](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L919-L932)：

```python
def eval_step(self, batch, evaluator):
    batch = move_to_device(batch, self.device)
    with torch.no_grad():  # NOTE: 'torch.inference_mode()' doesn't work with 'torch.compile()'.
        ce_loss, logits = self.eval_batch(batch)
    evaluator.update_metrics(batch, ce_loss, logits)
    barrier()
```

三步：搬数据、无梯度前向、更新指标；末尾 `barrier()` 确保所有 rank 同步推进（评估是纯本地累加 torchmetrics 状态，各 rank 各自积累自己的那份数据——注意 torchmetrics 的分布式自动同步机制在此未被显式关闭，指标在 compute 时由 torchmetrics 内部处理跨 rank 合并）。

**前向内核 `eval_batch`**，[olmo/train.py:L914-L917](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L914-L917)：

```python
with torch.autocast("cuda", enabled=True, dtype=self.cfg.autocast_precision):
    ce_loss, _, logits = self.model_forward(batch, loss_reduction="none")
return ce_loss.mean(dim=-1), logits
```

与训练路径（u4-l3 的 `loss_reduction="sum"` + 整批 token 归一）不同，评估用 `"none"` 拿回 `(batch, seq_len)` 的逐位置损失，再 `mean(dim=-1)` 压成 `(batch,)` 的逐样本标量。注意这里的平均口径：**先在样本内对整个序列长度取平均，再（由 MeanMetric）对样本取平均**。由于被 -100 遮掉的位置在 `reduction="none"` 下返回 0 并计入分母，这个口径在等长 memmap chunk 下没有影响，但接入变长自定义数据（带 padding）时会让"不满批的样本"损失被稀释——这是读源码才能发现的细节。

一个实战陷阱：`self.cfg.autocast_precision`（[olmo/config.py:L1317-L1326](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1317-L1326)）在 `precision` 为 None 时**直接抛 ValueError**，而入口只是搬运 `cfg.precision → cfg.model.precision`（[scripts/train.py:L80](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L80)）并不会替你填默认值。所以 fixture 配置没写 `precision` 时，dry run 一切正常（不走 fit），真正开训会在第一次前向时炸掉——**CPU 跑通评估实践必须显式加 `--precision=fp32`**。

**进度日志与收尾**，[olmo/train.py:L1037-L1049](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1037-L1049)：每个 eval step 打一行 `[eval_step=k/N]`（`console_log_interval` 默认 1，见 [olmo/config.py:L1208-L1211](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1208-L1211)）；每个评估器结束时 `compute_metrics` 并打印指标，然后 `del eval_batches` 释放迭代器。全部评估器跑完后，若启用了 torch.compile 则执行 `torch.compiler.reset()`——[L1051-L1053](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1051-L1053) 的注释直言"eval 会编译出一堆新版本且结果糟糕"，干脆清零重来。

**fit 里的三个收尾动作**，[olmo/train.py:L1315-L1325](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1315-L1325)：`wandb.log`、`speed_monitor.reset()`（u4-l2 讲过：吞吐统计不掺评估耗时）、`dist_model.train()` 切回训练模式。缺一不可。

**两个补充触发点**：

- **续训即评**：`eval_on_load=True` 且从 checkpoint 恢复时，fit 一开始就先跑一轮评估（[olmo/train.py:L1125-L1128](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1125-L1128)，配置默认 False，[olmo/config.py:L1172-L1175](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1172-L1175)）——用来确认恢复后的模型和中断前一致。
- **stop_at 的默认值**：`cfg.stop_at` 未设时 fit 会把它定为 `max_steps + 10`（[olmo/train.py:L1115-L1116](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1115-L1116)）。这带来一个反直觉后果：**短训练里"终评兜底"几乎不会触发**——例如 `max_duration=4` 时 `stop_at=14`，训练在第 4 步就正常结束，`global_step >= stop_at` 永远不成立。所以 fixture 配置如果照原样跑（`eval_interval: 50`、`max_duration: 4`），**一次评估都不会发生**！综合实践中我们会用命令行覆盖来避开这个坑。

#### 4.3.4 代码实践（源码阅读型）

**实践目标**：不运行任何代码，仅凭源码画出一次评估的完整时序，并回答三个问题——这是读懂所有训练日志中 eval 段的前提。

**操作步骤**：

1. 通读 [olmo/train.py:L1011-L1055](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1011-L1055)（`eval`）与 [L1311-L1325](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1311-L1325)（fit 触发段）。
2. 回答：
   - 一轮 fit 中，评估在什么精确条件下触发？
   - 触发后到回到训练，中间的完整动作序列是什么（按顺序）？
   - 为什么 `zero_grad` 要发生在评估**开头**而不是结尾？

**需要观察的现象**：你能不看讲义复述出 4.3.2 的流程图。

**预期结果**：

1. 触发条件：`not cancel_initiated` 且（`global_step % eval_interval == 0` 或 `global_step >= stop_at`）。
2. 动作序列：zero_grad → eval 模式 → 逐评估器（reset → 截断迭代器 → 逐步 eval_step → compute → 打印）→ compiler reset → 返回字典 → wandb.log → speed_monitor.reset → train 模式。
3. 评估开头 zero_grad 是为了在进入长评估前就释放上一步训练遗留的梯度图引用，把显存峰值腾给评估前向（尤其是要算完整 logits 的 lm 评估）；如果放在结尾，评估全程都背着旧梯度。

#### 4.3.5 小练习与答案

**练习 1**：`eval_interval=1000`、`max_duration=2500`，且未设 `stop_at`。评估会在哪几步触发？

**答案**：第 1000、2000 步。第 2500 步不是 1000 的倍数；而 `stop_at` 默认被设为 `max_steps + 10 = 2510`（[train.py:L1115-L1116](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1115-L1116)），训练在 2500 步正常结束，永远到不了 2510，所以兜底条件不触发——最后一轮没有评估。

**练习 2**：`eval()` 里为什么要 `del eval_batches`？

**答案**：释放 dataloader 迭代器及与其绑定的 worker/缓冲资源，避免多个评估器（尤其是 `persistent_workers=True` 的 loader）的资源叠加；也与训练循环里"评估后立刻收尾"的防污染原则一致（[train.py:L1049](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1049)）。

**练习 3**：`global_step >= stop_at` 这个"终评兜底"条件是为谁服务的？

**答案**：为被取消的训练服务的。u4-l2 讲过：命中取消条件（时间限制、W&B 标签等）时 `stop_at` 会被收紧到当前步 + 少量步数，训练即将非正常结束；此时若 `eval_interval` 没对齐，也强制做最后一次评估，保证停机前拿到一份模型快照指标。正常跑完的训练（如练习 1）反而常因 `stop_at = max_steps + 10` 而用不上它。

### 4.4 指标输出：命名、聚合口径与落盘去向

#### 4.4.1 概念说明

评估算出数字只是第一步，**可读、可比、可追溯**才是目的。OLMo 用统一的键名前缀体系把训练指标（`train/...`）与评估指标（`eval/...`）放进同一个命名空间，控制台与 wandb 共享这套名字——你在日志里看到的键和你在 wandb 面板上看到的曲线名完全一致。

#### 4.4.2 核心流程

指标的三条命名规则（由 `compute_metrics` 决定，见 4.1.3）：

| 评估器配置 | type | 指标键 | 示例 |
| --- | --- | --- | --- |
| `data.paths`（单数据源） | lm | `eval/{评估器label}/CrossEntropyLoss`<br>`eval/{评估器label}/Perplexity` | `eval/c4-validation/CrossEntropyLoss` |
| `data.datasets`（多数据集） | lm | `eval/{数据集label}/CrossEntropyLoss`<br>`eval/{数据集label}/Perplexity` | `eval/c4_en-validation/Perplexity` |
| 任务注册表 | downstream | `eval/downstream/{label}_{metric_type}`<br>（`ce_loss`/`bpb` 时改写为 `eval/downstream_{metric_type}/...`） | `eval/downstream/piqa_acc` |

聚合口径的数学表达——lm 评估的 CE 是**两级平均**：

\[ H_i = \frac{1}{L}\sum_{t=1}^{L} \ell_{i,t} \quad\text{（样本内平均，eval\_batch 的 mean(dim=-1)）} \]

\[ \bar{H} = \frac{1}{N}\sum_{i=1}^{N} H_i \quad\text{（样本间平均，MeanMetric）} \]

而训练侧的 `train/CrossEntropyLoss`（u4-l3）是**按整批 token 数加权**的单级平均。在等长 memmap chunk 下两者数值一致，但这是两个不同的口径定义——对比曲线时应当知道。

#### 4.4.3 源码精读

**控制台输出**：`eval()` 里每个评估器结束时调用 `log_metrics_to_console(f"{evaluator.label}", metrics)`（[olmo/train.py:L1044-L1047](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1044-L1047)）。格式化函数 [olmo/train.py:L964-L989](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L964-L989) 按数量级选精度（<0.0001 用科学计数、>1000 用千分位整数……），并过滤掉绝大多数 `optim/*` 键（太多，只放行 `optim/total_grad_norm`）。注意 eval 输出的前缀就是评估器 label，不带步号——步号由 fit 的训练日志行（`[step=.../...]`）提供上下文。

**wandb 输出**：评估指标在 fit 中被整体 `wandb.log`，[olmo/train.py:L1317-L1319](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1317-L1319)：

```python
# Log metrics to W&B.
if wandb.run is not None:
    wandb.log(eval_metrics, step=self.global_step)
```

对比训练指标的门控（[olmo/train.py:L1247-L1253](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1247-L1253)）：训练指标要过三关（`wandb.run` 存在、`cfg.wandb` 配置存在、步数对齐 `wandb.log_interval`），而**评估指标只要 wandb run 在跑就必写**——评估不频繁、数据宝贵，没有理由再按 `log_interval` 节流。`step=self.global_step` 让 eval 曲线与 train 曲线共用横轴，可以在同一张图上对照"训练 loss 下降时，验证 loss 是不是也在降"。

**W&B 的配置面**在 [olmo/config.py:L692-L700](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L692-L700)（`WandbConfig`：project/entity/name/log_interval 等），由入口在训练前初始化，本讲不展开。

#### 4.4.4 代码实践

**实践目标**：学会解读 eval 指标数值——把抽象的 CE/PPL 变成"模型学得好不好"的判断。

**操作步骤**：

1. 手工计算（或用任何计算器）随机基线：词表 50257 时 \(H_0=\ln 50257\approx 10.82\)，\(\mathrm{PPL}_0 = 50257\)。
2. 假设训练日志中出现：

```text
c4-validation
    eval/c4-validation/CrossEntropyLoss=9.4100
    eval/c4-validation/Perplexity=12,210
```

3. 回答：这两个数说明什么？交叉验证 \(e^{9.4100}\approx 12210\) 是否自洽？

**需要观察的现象**：CE 与 PPL 的换算关系；数值相对基线 10.82 的位置。

**预期结果**：CE = 9.41 意味着模型在 c4 验证集上"平均每个 token 的等效候选数"从随机的 50257 压缩到了约 1.2 万——刚开训不久的典型水平；\(e^{9.41}\approx 12210\)，与打印的 PPL 自洽（Perplexity 就是 CE 取指数，见 [evaluator.py:L62](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/eval/evaluator.py#L62)）。随训练推进，健康运行中该数值应持续下降；若训练 loss 降而它回升，则是过拟合或数据问题的信号——这正是"看路"的意义。

#### 4.4.5 小练习与答案

**练习 1**：日志中 `eval/wikitext_103-validation/Perplexity=8800`，对应 CE 约是多少？

**答案**：\(H=\ln(8800)\approx 9.08\)。PPL 与 CE 一一对应（\(e^H\)），任给一个就能还原另一个。

**练习 2**：既然 PPL 只是 CE 的指数，为什么还要专门输出它？

**答案**：可读性。PPL 直接表达"等效候选数"，跨模型、跨时间的直觉对比更方便（从 5 万降到 1 万比从 10.8 降到 9.2 更有体感）；且两者单调等价，多输出一份没有信息损失（[evaluator.py:L61-L62](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/eval/evaluator.py#L61-L62) 一并产出）。

**练习 3**：eval 指标会被写进 checkpoint 吗？

**答案**：不会。`eval()` 只把指标字典返回给 fit，用于 wandb 与控制台（[train.py:L1315-L1319](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1315-L1319)）；checkpoint 里的 `trainer_state_dict` 只存训练进度与 RNG 状态（u4-l2、u6-l3）。想长期保存评估结果，得靠 wandb 的历史记录或外部评估管线（u8-l1 的 evaluation/ 目录）。

## 5. 综合实践：给 CPU 小训练配置加上一个 lm 评估器并观察指标

这是本讲的主实践，把 4 个模块串成一条完整链路：**造数据 → 加配置 → 跑训练 → 找指标 → 解释数值**。全程使用项目自带的 fixture 与 CI 同款命令，可在纯 CPU 单机上完成。

> 说明：本讲的撰写环境无法直接执行 Python（沙箱限制），下列命令均源自仓库 CI 与测试夹具的真实用法，运行输出待本地验证。

### 步骤 1：生成本地评估数据

CI 的 Data pipeline 任务用这条命令生成 fixture 配置所需的 `/tmp/c4-sample.npy`（[.github/workflows/main.yml:L73](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/.github/workflows/main.yml#L73)）：

```bash
python scripts/prepare_memmap_dataset.py test_fixtures/*.json.gz -o /tmp/c4-sample.npy --validate --ack-deprecated
```

脚本用法与参数细节见 [scripts/prepare_memmap_dataset.py:L5-L11](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L5-L11)（u2-l3 已精读：逐行 json.gz → gpt2 tokenize → 裸 uint16 数组）。

### 步骤 2：复制配置并添加 lm 评估器

以 [test_fixtures/train_tiny.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/test_fixtures/train_tiny.yaml)（一个 4 层、d_model=128 的 20MB 级小模型配置，被 [tests/grad_norm_test.py:L231](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/grad_norm_test.py#L231) 直接加载使用）为底稿复制出 `my-eval-config.yaml`，在文件末尾**追加**以下段（字段写法对照项目自带的 [test_fixtures/train_tiny_with_evaluator.yaml:L33-L42](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/test_fixtures/train_tiny_with_evaluator.yaml#L33-L42)）：

```yaml
evaluators:
  - label: c4-validation        # 指标键将是 eval/c4-validation/...
    device_eval_batch_size: ${device_train_microbatch_size}  # 插值复用训练微批大小=4
    subset_num_batches: 5       # 只评前 5 批
    data:
      paths:
        - "/tmp/c4-sample.npy"  # 步骤 1 的产物（与训练数据同源，仅作演示）
      persistent_workers: false
      num_workers: 0
      prefetch_factor: null
```

> 严格来说评估数据应是训练未见过的 held-out 数据；这里为复用 CI 现成数据源而指向同一文件，观察机制完全不受影响。

### 步骤 3：启动训练（CPU 单机）

```bash
CUDA_VISIBLE_DEVICES="" python scripts/train.py my-eval-config.yaml \
  --precision=fp32 --eval_interval=4 --max_duration=8 \
  --save_folder=/tmp/olmo-eval-demo --save_overwrite=true
```

逐个解释这些覆盖项为什么**必须**加（本讲源码给的答案）：

| 覆盖项 | 不加会怎样 | 依据 |
| --- | --- | --- |
| `--precision=fp32` | fixture 没设 `precision`，首次前向时 `autocast_precision` 抛 `ValueError`（dry run 不会暴露） | [config.py:L1317-L1326](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1317-L1326)；入口只搬运不补默认（[scripts/train.py:L80](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L80)） |
| `--eval_interval=4` | 默认 1000（[config.py:L1011-L1014](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1011-L1014)），8 步内一次评估都不会触发 | [train.py:L1312-L1313](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1312-L1313) |
| `--max_duration=8` | 原配置 4 步，把训练拉长到能触发两次评估（第 4、8 步各一次） | `max_duration` 支持步数写法（u4-l2） |
| `--save_folder` / `--save_overwrite` | 默认保存到 `/tmp/olmo-train-tiny`，重复运行会因已存在报错 | fixture 原值（[train_tiny.yaml:L1](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/test_fixtures/train_tiny.yaml#L1) 与 [L32](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/test_fixtures/train_tiny.yaml#L32)） |

CPU 单机无需 torchrun：入口检测到无 CUDA/MPS 后自动改写 `init_device=cpu` 与 `distributed_strategy=single`（[scripts/train.py:L432-L436](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L432-L436)）。

### 步骤 4：在日志中找到并解释指标

**预期日志形态**（数值待本地验证，结构由源码确定）：

```text
Running evaluation for 'c4-validation'...
[eval_step=1/5]
[eval_step=2/5]
[eval_step=3/5]
[eval_step=4/5]
[eval_step=5/5]
c4-validation
    eval/c4-validation/CrossEntropyLoss=10.xxxx
    eval/c4-validation/Perplexity=xxxxx.x
```

对照清单（每一条都能在源码中找到出处）：

1. `Running evaluation for '...'` —— [train.py:L1018](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1018)；
2. `[eval_step=k/5]` 共 5 行（`subset_num_batches=5` 截断生效，`console_log_interval` 默认 1）—— [train.py:L1041-L1042](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1041-L1042)；
3. 指标块：前缀是评估器 label，两个键分别是 CE 与 PPL，且 \(e^{\text{CE}}=\text{PPL}\)；
4. **数值解读**：模型词表 50257（[train_tiny.yaml:L14](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/test_fixtures/train_tiny.yaml#L14)），随机基线 CE ≈ ln(50257) ≈ **10.82**。第 4 步的 eval CE 应在 10.8 附近略低，第 8 步应更低——8 步训练学不到什么，但方向必须向下；PPL 同步下降。若数值不降反升，优先检查学习率与数据（`device_eval_batch_size` 等只影响速度不影响方向）。
5. 若配置了 wandb（`--wandb.project=...`），在面板上应看到 `eval/c4-validation/CrossEntropyLoss` 曲线在第 4、8 步各有一个点，与 `train/CrossEntropyLoss` 共享横轴。

**扩展**（可选）：把 `subset_num_batches` 改成 `null` 并同时设 `--eval_subset_num_batches=2`，验证"评估器级优先、训练级兜底"的优先级（4.3.3）；或给同一配置再加一个 `data.datasets` 形式的评估器，观察指标键名改用数据集 label（4.4.2 的表格）。

## 6. 本讲小结

- `Evaluator` = label + type + eval_loader + eval_metric（+ subset_num_batches），生命周期是 torchmetrics 三段式的薄封装：`reset_metrics → update_metrics（逐批）→ compute_metrics`；lm 用逐样本损失喂 `MeanMetric(nan_strategy="error")`，downstream 用 `ICLMetric` 吃 `(batch, logits)`。
- 构建管线 `build_evaluators → build_evaluator` 按 `EvaluatorType`（默认 lm）二分发：lm 复用 `build_eval_dataloader`（MemMapDataset + DataCollator + 确定性 shuffle 的 DistributedSampler），`data.paths` 得单指标、`data.datasets` 得指标字典——数据集 label 在 `build_memmap_dataset` 阶段就焊进每个样本的 metadata，供 update 时路由。
- `Trainer.eval()` 的编排处处是"防污染"：开头 `zero_grad` + `eval()` 模式，结尾（回到 fit）`speed_monitor.reset()` + `train()` 模式；评估指标只要 wandb run 在跑必写，且与训练指标共用 `step=global_step` 横轴。
- 触发条件：`global_step % eval_interval == 0` 或 `global_step >= stop_at`（终评兜底）；`eval_on_load` 支持续训先评一次。**注意 `stop_at` 默认 `max_steps + 10`，短训练的兜底几乎不会触发**——想让评估发生，必须自己保证 `eval_interval` 与步数对齐。
- 指标键名有三套规则（lm 单源 / lm 多数据集 / downstream），lm 的 CE 是"样本内平均再样本间平均"的两级口径，PPL = e^CE；判断训练是否有效，拿 eval CE 对比随机基线 ln(V)（50257 词表 ≈ 10.82）并看趋势。
- 实战陷阱：CPU 跑 fixture 必须显式 `--precision=fp32`（`autocast_precision` 对 None 直接抛错，dry run 不暴露此问题）。

## 7. 下一步学习建议

- **本单元收官，进入单元 5**：下一讲 u5-l1 转向优化器体系（`Optimizer` 基类、AdamW 与 LionW），评估循环中反复出现的 `optim/*` 指标与 `clip_grads_and_collect_metrics` 将在那里得到完整解释。
- **下游评估深挖**：本讲只把 `ICLMetric` 当黑盒。想理解 `acc`/`len_norm`/`pmi_dc`/`bpb` 等打分口径与多选任务的抽象，直接读 [olmo/eval/downstream.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/eval/downstream.py)，对应讲义 u8-l1。
- **离线评估管线**：训练内评估只覆盖"训练中看得见的指标"；OLMo 还有一套基于 tango + catwalk 的独立评估体系（[evaluation/README.md](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/evaluation/README.md)），用于对发布 checkpoint 做系统化评测。
- **验证你的理解**：读完 u5 后回头看本讲的 `should_log_optim_metrics_this_step`（[train.py:L991-L1001](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L991-L1001)），应能解释为什么逐参数组 `optim/*` 指标只进 wandb 不进控制台。
