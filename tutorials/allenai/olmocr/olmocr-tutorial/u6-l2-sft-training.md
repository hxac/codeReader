# SFT 监督微调：train.py 主循环与 LoRA

## 1. 本讲目标

上一讲（u6-l1）我们搞清楚了训练数据从哪里来：`BaseMarkdownPDFDataset` 把 md/pdf 配对目录扫描成样本，经过一串 pipeline steps，最终由 `Tokenizer` step 产出 `input_ids / attention_mask / labels / pixel_values / image_grid_thw` 五个字段。但样本造出来只是「食材」，本讲要讲的是「厨房」——[olmocr/train/train.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py)（736 行）。

学完本讲，你应该能够：

1. 按顺序描述 `main()` 的装配序列：加载配置 → 初始化 wandb → 加载 processor → 按模型名分派模型类 → 可选注入 LoRA → 构建数据集 → 选择优化器（AdamW 或 Muon）→ 建立学习率调度器 → 断点续训。
2. 画出主训练循环中一个 step 的完整数据流图：`batch → to(device) → autocast 前向 → loss/GAS → backward → clip → optimizer.step → scheduler.step → zero_grad`。
3. 逐行解释 `QwenDataCollator` 如何过滤 None 样本、做 numpy 到 torch 的转换、按 `max_token_len` 截断，以及它的一个重要局限。
4. 说清 LoRA 与全参微调在代码路径上的所有分叉点：注入、优化器互斥、参数统计、检查点保存与恢复。
5. 理解梯度累积的数学、混合精度（bfloat16 autocast）的组织方式，以及 wandb 日志在哪些节点被写入。

## 2. 前置知识

本讲是专家层讲义，假设你已学完 u6-l1（数据加载与 pipeline steps）。以下几个概念如果陌生，请先补课：

- **SFT（Supervised Fine-Tuning，监督微调）**：拿「输入 + 标准答案」对，让模型模仿标准答案。对 OCR 来说，输入是页面图片和指令提示词，答案是带 front matter 的 markdown。损失函数是下一个 token 预测的交叉熵，且只在答案部分计算（u6-l1 讲过 `labels` 里提示词部分被置为 -100，PyTorch 的 CrossEntropyLoss 会忽略 -100）。
- **优化器与学习率调度**：优化器决定「梯度往参数上怎么落」。AdamW 是通用默认；Muon 是一种对二维参数矩阵做正交化的新优化器（u6-l4 详讲）。学习率调度器控制学习率随步数变化的曲线（warmup 升温 → cosine/linear 衰减）。
- **梯度累积（Gradient Accumulation）**：显存放不下大 batch 时，把一个大 batch 切成 k 个 micro-batch 依次前向反向，梯度在 `.grad` 里累加，凑满 k 次再更新一次参数。数学上等效于大 batch 训练。
- **混合精度（autocast, bfloat16）**：前向和反向在 bf16 下进行（数值范围与 fp32 相同、精度更低），节省显存和算力；优化器内部仍持有高精度参数。`torch.autocast` 是上下文管理器，包住前向即可。
- **LoRA（Low-Rank Adaptation）**：不直接改模型的权重矩阵 \( W \)，而是旁边挂一对小矩阵做增量更新：

  \[ W' = W + \frac{\alpha}{r} BA, \quad B \in \mathbb{R}^{d \times r},\ A \in \mathbb{R}^{r \times k},\ r \ll \min(d, k) \]

  其中 \( r \) 是秩（rank），\( \alpha \) 是缩放系数。只训练 \( A、B \)，可训练参数量骤减，还能缓解小数据微调的灾难性遗忘。
- **检查点（checkpoint）**：训练中途保存模型权重 + 优化器状态 + 调度器状态 + 进度计数，崩了能从最近检查点续训。
- **wandb**：Weights & Biases，实验跟踪服务，把 loss 曲线、学习率等指标实时上报到网页面板。

一个重要的全局直觉：**train.py 是一个「手写版 Trainer」**。它不用 HuggingFace `Trainer`、不做分布式（单卡单进程），每个环节——优化器、调度、日志、存档、断点续训——都是手写的。这既是它适合精读的原因（没有任何框架黑盒），也是它代码较长的原因（736 行做完了 Trainer 几千行的事）。

## 3. 本讲源码地图

| 文件 | 角色 |
| --- | --- |
| [olmocr/train/train.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py) | 本讲主角：`main()` 装配线 + 主训练循环 + `QwenDataCollator` + `prepare_lora_model` + 检查点存取 |
| [olmocr/train/dataloader.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/dataloader.py) | 上讲已精读；本讲只引用 `Tokenizer` step 产出的样本字段 |
| [olmocr/train/config.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/config.py) | `Config.from_yaml` 与 `TrainingConfig`/`ModelConfig` 的全部默认值 |
| [olmocr/train/muon.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/muon.py) | `SingleDeviceMuonWithAuxAdam` 优化器实现（u6-l4 详讲，本讲只看它如何被装配） |
| [olmocr/train/README.md](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/README.md) | 训练指南：环境、数据格式、启动命令 |
| [olmocr/train/configs/v0.5.0/qwen25_vl_olmocrv5_sample_dataset.yaml](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/configs/v0.5.0/qwen25_vl_olmocrv5_sample_dataset.yaml) | 指向 `tests/sample_dataset` 的真实训练配置（全参微调示例） |
| [olmocr/train/configs/v0.4.0/qwen25_vl_olmocrv4_finetuning.yaml](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/configs/v0.4.0/qwen25_vl_olmocrv4_finetuning.yaml) | 官方 LoRA 微调示例配置（`use_lora: true`） |

> 版本注意：仓库没有 `olmocr/train/train.py` 里 argparse 默认的 `olmocr/train/configs/example_config.yaml`，配置按版本组织在 `configs/v0.2.0` ~ `v0.5.0/` 子目录下，README 的启动命令总是显式传 `--config`（见 [olmocr/train/README.md:100-103](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/README.md#L100-L103)）。

## 4. 核心概念与源码讲解

本讲按四个最小模块拆解：**4.1 装配线**（main() 前半段）、**4.2 QwenDataCollator**、**4.3 主训练循环**、**4.4 LoRA 与检查点**。

### 4.1 装配线：从 YAML 到可训练的模型

#### 4.1.1 概念说明

`main()` 前半段是一条「装配线」：它不做任何训练计算，只负责把所有零件装好。这条线大概 250 行，一口气完成：读配置 → 校验 → wandb → processor → 模型 → LoRA → 数据集 → 检查点发现 → 优化器 → 调度器 → collator → 断点恢复。理解装配线的关键是记住它的**顺序敏感性**：比如 LoRA 必须在统计可训练参数之前注入（否则统计的是全参），优化器的构建必须在断点恢复之前（恢复时要把优化器状态装进去）。

#### 4.1.2 核心流程

`main()` 装配线的检查点序列（括号为对应函数/代码位置）：

1. 解析 `--config` 参数，`Config.from_yaml` 装载并 `validate()` 校验；
2. 设置 `WANDB_PROJECT` 环境变量，`wandb.init` 初始化实验跟踪；
3. `AutoProcessor.from_pretrained` 加载分词器/图像预处理器；
4. 组装 `model_init_kwargs`（dtype、device_map、注意力实现）；
5. 按模型名字符串分派模型类（Qwen3-VL / Qwen2.5-VL / Qwen2-VL）并 `from_pretrained`；
6. 若 `use_lora`，调用 `prepare_lora_model` 注入适配器；
7. 打印可训练参数占比；按需开 gradient checkpointing；
8. 构建 train/eval 数据集（`BaseMarkdownPDFDataset` + `ConcatDataset`）；
9. 扫描输出目录，发现可续训的检查点；
10. 定设备，可选 `torch.compile`；
11. 按配置分派优化器（AdamW / Muon），计算总步数，建学习率调度器；
12. 实例化 `QwenDataCollator`；若发现检查点则恢复模型/优化器/调度器/进度状态。

#### 4.1.3 源码精读

**入口与配置装载**：[olmocr/train/train.py:293-308](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L293-L308) 定义了 `main()`，从 YAML 路径装载配置并校验。注意 L295 的默认值 `olmocr/train/configs/example_config.yaml` 在仓库里并不存在——运行时必须显式传 `--config`。`validate()` 会检查每个数据集 `root_dir` 是否存在，不存在直接 `ValueError`（[olmocr/train/config.py:346-355](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/config.py#L346-L355)），所以照抄示例配置而不改路径，第一步就会失败。

**wandb 初始化**：[olmocr/train/train.py:310-317](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L310-L317) 把 `config.project_name` 写进 `WANDB_PROJECT` 环境变量；并且只有当 `report_to` 列表里含 `"wandb"` 时才 `wandb.init`。想离线跑训练，把配置里 `report_to` 改成空列表即可。

**模型分派**：[olmocr/train/train.py:326-345](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L326-L345) 是全讲最朴素的分支：对 `config.model.name.lower()` 做子串匹配——含 `"qwen3-vl"` 用 `Qwen3VLForConditionalGeneration`；含 `"qwen2.5-vl"` **或** `"olmocr-2-7b-1025"` 用 `Qwen2_5_VLForConditionalGeneration`；含 `"qwen2-vl"` 用 `Qwen2VLForConditionalGeneration`；否则 `NotImplementedError`。三个模型类在模块顶层导入（[olmocr/train/train.py:19-25](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L19-L25)），这意味着 **import 这个模块就需要安装带 Qwen3-VL 支持的 transformers**（`gpu` extra 钉死 `transformers==4.57.3`，见 [pyproject.toml:53-57](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/pyproject.toml#L53-L57)；训练 README 单独写的 `transformers==4.52.4` 是否包含 `Qwen3VLForConditionalGeneration` 需以本地安装为准，若缺失会在 import 阶段报 ImportError——待本地验证）。

`model_init_kwargs`（L326-331）里的条件表达式值得注意：`attn_implementation` 只有当 `use_flash_attention=True` 时才取配置值，否则传 `None` 交给 transformers 默认；`torch_dtype` 支持 `"auto"`。

**LoRA 注入点与参数统计**：[olmocr/train/train.py:347-358](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L347-L358)。LoRA 紧跟在模型加载之后、参数统计之前——顺序保证了 L351-354 打印的 `trainable_params / total_params` 反映的是适配器注入后的真实比例。全参微调时这个比例是 100%，LoRA 时通常只有百分之几。L356-358 按需开启梯度检查点（用重算换显存）。

**数据集装配**：[olmocr/train/train.py:360-397](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L360-L397)。训练集可以有多个（配置里 `dataset.train` 是列表），逐个用 `config.get_pipeline_steps(dataset_cfg["pipeline"], processor)` 把 YAML 里的 step 名字列表实例化为真正的 `PipelineStep` 对象（u6-l1 讲过的工厂方法），再建 `BaseMarkdownPDFDataset`；多个数据集用 `ConcatDataset` 拼接（[olmocr/train/train.py:375](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L375)）。eval 数据集同理，装进一个以名字为键的字典。

**输出目录与检查点发现**：[olmocr/train/train.py:399-416](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L399-L416)。真实输出目录是 `output_dir/run_name` 拼接（L400），扫描其下所有 `checkpoint-N` 目录、按 N 排序取最大者记为 `found_resumable_checkpoint`。

**优化器分派**：[olmocr/train/train.py:445-504](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L445-L504) 是装配线里最有信息量的一段。

- `adamw_torch` 分支（L450-467）：按参数名把参数分成两组——名字含 `"bias"` 或 `"LayerNorm.weight"` 的不施加权重衰减（这是惯例：偏置和归一化尺度不需要 decay），其余用配置的 `weight_decay`；学习率、beta、eps 全部来自配置。
- `muon` 分支（L468-502）：**第一行就拒绝 LoRA**（L469-470，`NotImplementedError`）。然后把可训练参数四分（L473-476）：
  - `hidden_matrix_params`：`p.ndim >= 2` 且名字不含 `"embed"` 也不含 `"lm_head"`——这些是 Transformer 块里的方阵，交给 Muon 正交化；
  - `embed_params`（含 `"embed"`）、`head_params`（含 `"lm_head"`）、`scalar_params`（`ndim < 2`，即偏置等向量）——这三组交给内置的 Adam，并分别乘以学习率倍数（`muon_lr_multiplier_head` 默认 11.0、`muon_lr_multiplier_embed` 默认 30.0、`muon_lr_multiplier_scalar` 默认 2.0，见 [olmocr/train/config.py:230-234](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/config.py#L230-L234)）。
  - 最终 `SingleDeviceMuonWithAuxAdam(param_groups)` 构造（L502），该类在 [olmocr/train/muon.py:232-253](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/muon.py#L232-L253)，按每个 group 的 `use_muon` 标志选择走 Muon 更新还是 Adam 更新（原理留给 u6-l4）。
- 其他优化器名直接 `NotImplementedError`（L503-504）。

**步数计算与调度器**：[olmocr/train/train.py:506-519](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L506-L519)。关键定义：

\[ \text{samples\_per\_step} = b \times k \quad (b = \text{per\_device\_train\_batch\_size},\ k = \text{gradient\_accumulation\_steps}) \]

`num_update_steps_per_epoch = ceil(len(train_dataset) / samples_per_step)`；`max_train_steps = ceil(num_train_epochs × num_update_steps_per_epoch)`。预热步数 = `int(max_train_steps × warmup_ratio)`，调度曲线类型由 `lr_scheduler_type` 指定（transformers 的 `get_scheduler`）。

**collator 实例化与断点恢复**：[olmocr/train/train.py:521-542](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L521-L542)。`QwenDataCollator(max_token_len=config.training.collator_max_token_len)` 在这里诞生（默认 `None` 即不截断，[olmocr/train/config.py:265-266](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/config.py#L265-L266)）。若发现检查点，`load_checkpoint` 用保存的模型类和 `model_init_kwargs` 重建模型、恢复优化器/调度器状态字典、读回 `global_step / samples_seen / best_metric`（细节见 4.4）。

#### 4.1.4 代码实践

**实践目标**：用真实配置对照代码默认值，验证你对装配线的理解；顺便确认「示例配置里的每个字段都能在 config.py 里找到落点」。

**操作步骤**：

1. 确认你在仓库根目录，且已 `pip install .[train]`（至少需要 `omegaconf` 与 `pyyaml`，这两个是 `train` extra 的一部分；本实践**不需要** GPU 和 torch——`olmocr.train.config` 模块只导入 `os/dataclasses/pathlib/typing/yaml/omegaconf`）。
2. 新建脚本（示例代码，放在仓库外或临时目录均可）：

```python
# config_audit.py —— 对照 YAML 与代码默认值（无需 GPU）
from dataclasses import fields
from olmocr.train.config import Config, ModelConfig, TrainingConfig

yaml_path = "olmocr/train/configs/v0.5.0/qwen25_vl_olmocrv5_sample_dataset.yaml"
config = Config.from_yaml(yaml_path)  # 故意不调用 validate()：样本配置里的 root_dir 指向作者机器路径

print("== 模型配置 ==  yaml值  vs  代码默认值")
for f in fields(ModelConfig):
    print(f"{f.name:26s} {getattr(config.model, f.name)!r:28} {getattr(ModelConfig(), f.name)!r}")

print("\n== 训练配置 ==  yaml值  vs  代码默认值")
for f in fields(TrainingConfig):
    print(f"{f.name:26s} {getattr(config.training, f.name)!r:28} {getattr(TrainingConfig(), f.name)!r}")
```

3. 运行 `python config_audit.py`，重点观察三处差异：`gradient_accumulation_steps`（yaml=32，代码默认 8）、`collator_max_token_len`（yaml=8192，代码默认 None）、`lr_scheduler_type`（yaml=linear，代码默认 cosine）。
4. 再打开 [qwen25_vl_olmocrv4_finetuning.yaml](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/configs/v0.4.0/qwen25_vl_olmocrv4_finetuning.yaml) 的模型段（[L10-27](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/configs/v0.4.0/qwen25_vl_olmocrv4_finetuning.yaml#L10-L27)），核对 `use_lora/lora_rank/lora_alpha/lora_dropout/lora_target_modules` 五个字段与 [olmocr/train/config.py:197-203](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/config.py#L197-L203) 的 `ModelConfig` 字段一一对应。

**需要观察的现象**：表格打印出来后，每个 yaml 字段都有代码默认值兜底——这解释了为什么示例配置只写少量字段也能跑。

**预期结果**：yaml 里没写的字段（如 `adam_beta1`、`save_total_limit`）会显示代码默认值；写了的字段显示 yaml 覆盖值。如果你改动 yaml 里一个不存在的字段名，`ModelConfig(**cfg_dict["model"])` 会以 `TypeError` 报错——这正是「字段强校验」的证据（待本地验证）。

#### 4.1.5 小练习与答案

**练习 1**：`allenai/olmOCR-2-7B-1025-FP8` 这个模型名会命中哪个分支？为什么 olmOCR-2 要特判这个名字？

**答案**：命中 [train.py:338-340](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L338-L340) 的 elif 分支——名字里含 `"olmocr-2-7b-1025"`，加载 `Qwen2_5_VLForConditionalGeneration`。特判是因为 olmOCR-2 的 HuggingFace 仓库名里不含 "qwen2.5-vl" 字样，但它本质上就是 Qwen2.5-VL 架构微调出来的。

**练习 2**：装配线为什么必须在 `prepare_lora_model` **之后**才统计可训练参数（[L351-354](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L351-L354)）？为什么必须在统计**之前**完成 LoRA？

**答案**：`p.requires_grad` 的分布由 LoRA 决定：注入前所有参数 `requires_grad=True`（全参微调的统计口径），注入后底座被冻结、只有适配器可训练。若先统计后注入，打出的「可训练占比」是错误的 100%。

**练习 3**：`config.training.optim = "sgd"` 会发生什么？

**答案**：[train.py:503-504](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L503-L504) 抛出 `NotImplementedError("Optimizer sgd not supported in custom loop")`。这个手写循环只实现了两种优化器，白名单外一律拒绝——这是好事：配置拼错时快速失败，而不是静默用错误的超参跑几十个小时。

### 4.2 QwenDataCollator：把样本字典堆叠成批

#### 4.2.1 概念说明

PyTorch `DataLoader` 每次取样本的方式是：按 `batch_size` 从 Dataset 索引出一组样本，交给 `collate_fn`，由它把这组「样本字典的列表」组装成一个「字段为维度的批字典」。collator 是批处理界面的翻译官。

olmOCR 的 `QwenDataCollator` 有两个特殊职责，都源于上一讲讲过的特性——**样本可能为 None**（pipeline steps 任何一个返回 None 都会过滤样本，见 [dataloader.py:158-179](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/dataloader.py#L158-L179)），以及**样本长度天然不等**（不同页面转出的 token 数不同）。

- 对 None：逐个过滤，剩下的才组批；全空则返回 `None`，训练循环里对应「跳过这一批」。
- 对变长：提供 `max_token_len` 截断兜底，防止极端长样本炸显存。

#### 4.2.2 核心流程

伪代码（与真实实现一一对应）：

```text
QwenDataCollator.__call__(examples):
    batch = {input_ids/attention_mask/labels/pixel_values/image_grid_thw: 各自空列表}
    for e in examples:
        if e is None:            跳过        # 被 pipeline 过滤掉的样本
        input_ids 等三字段:  numpy → torch
        if max_token_len is not None:
            三个序列字段各自 [:max_token_len] 截断   # 只截序列，不截图像
        pixel_values / image_grid_thw: numpy → torch，收集
    if batch["input_ids"] 为空:  return None  # 整批全被过滤
    return {k: torch.stack(v) for k in batch}
```

#### 4.2.3 源码精读

完整实现只有约 50 行：[olmocr/train/train.py:80-132](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L80-L132)。

- **L83-84**：构造时只收一个参数 `max_token_len`（可空）。
- **L88**：批骨架，五个键正好是 `Tokenizer` step 写进样本的五个字段（[dataloader.py:1276-1282](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/dataloader.py#L1276-L1282)），也是 `Qwen2VLForConditionalGeneration.forward` 的入参——collator 两头接口天然对齐。
- **L90-91**：`if example is not None` —— None 过滤就在这一行。
- **L93-95**：`isinstance(x, np.ndarray)` 则 `torch.from_numpy`。为什么需要这层转换？DataLoader 开了多进程 worker（`dataloader_num_workers` 默认 16），张量跨进程序列化开销大，而 numpy 数组更省；到 collator 再统一转回 torch。
- **L98-101**：`max_token_len` 截断——只截 `input_ids / attention_mask / labels` 三个序列字段的前 `max_token_len` 个 token；`pixel_values` 和 `image_grid_thw` 原样保留。
- **L107-117**：`pixel_values` 与 `image_grid_thw` 的 numpy→torch 转换与收集。
- **L120-121**：如果整个批没有留下任何有效样本，返回 `None`（训练循环 L637-638 对应跳过）。
- **L126-132**：`torch.stack` 把列表堆成 `[batch, ...]` 的批张量。

**一个必须指出的局限**：L123-125 的注释写着「Qwen2-VL 通常要处理变长序列，processor 会在内部处理 padding」，但这段实现**并没有做任何 padding**——`torch.stack` 要求所有张量形状完全一致。因此当 `per_device_train_batch_size > 1` 且批内样本长度不等时，`torch.stack` 会因形状不齐直接抛 `RuntimeError`。仓库里所有示例配置的 `per_device_train_batch_size` 都是 1（[qwen25_vl_olmocrv5_sample_dataset.yaml:64](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/configs/v0.5.0/qwen25_vl_olmocrv5_sample_dataset.yaml#L64)、[config.py:212](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/config.py#L212)），正好回避了这个问题；真正的「大 batch」是靠梯度累积在优化器层面等效出来的，而不是靠 collator 真堆大。

**截断的一个隐患**（进阶思考）：截断发生在序列尾部，而训练信号的 `labels` 恰好集中在尾部（提示词部分全是 -100）。若某个样本 `prompt + response` 超过 `collator_max_token_len`（8192），截断可能把答案部分整个切掉，留下全 -100 的 labels（交叉熵损失会变 NaN），或切断图像占位 token 区块、使 `input_ids` 与 `pixel_values` 不再一致。配置 8192 相对典型样本长度（约 2~3k，由图像 token 数主导）留了很大余量，所以实践中罕见，但这是「简单截断」的已知理论风险（行为待本地验证）。

#### 4.2.4 代码实践

**实践目标**：不训练、不碰 GPU，直接驱动 `QwenDataCollator`，验证三件事：None 过滤、max_token_len 截断、stack 的等长要求。

**操作步骤**：

1. 环境需要 `pip install .[train]`（import `olmocr.train.train` 会连带导入 torch / transformers / wandb / peft 等，但不需要 GPU）。
2. 新建脚本：

```python
# collator_probe.py —— 验证 QwenDataCollator 的行为（示例代码，无需 GPU）
import numpy as np
from olmocr.train.train import QwenDataCollator

def fake_sample(seq_len: int):
    """模仿 Tokenizer step 的输出构造假样本（示例代码）。"""
    return {
        "input_ids": np.arange(seq_len, dtype=np.int64),
        "attention_mask": np.ones(seq_len, dtype=np.int64),
        "labels": np.full(seq_len, -100, dtype=np.int64),
        "pixel_values": np.random.rand(1, 1176).astype(np.float32),
        "image_grid_thw": np.array([[1, 14, 14]], dtype=np.int64),
    }

# 实验 1：None 样本被静默过滤，剩下的仍能组批
coll = QwenDataCollator(max_token_len=None)
batch = coll([None, fake_sample(10), None])
print("实验1 keys:", sorted(batch.keys()), "input_ids shape:", batch["input_ids"].shape)

# 实验 2：max_token_len 截断
coll2 = QwenDataCollator(max_token_len=8)
batch2 = coll2([fake_sample(20)])
print("实验2 截断后:", batch2["input_ids"].shape, batch2["labels"].shape)  # 期望 [1, 8]

# 实验 3：整批全 None → 返回 None
print("实验3 返回值:", coll([None, None]))

# 实验 4：批内长度不等时 stack 的行为
try:
    batch4 = coll([fake_sample(10), fake_sample(12)])
    print("实验4 shape:", batch4["input_ids"].shape)
except RuntimeError as e:
    print("实验4 报错:", type(e).__name__)
```

3. 运行 `python collator_probe.py`。

**需要观察的现象**：实验 1 中 `input_ids` 形状为 `[1, 10]`（两个 None 消失）；实验 2 中三字段都被截到长度 8；实验 3 输出 `None`；实验 4 抛 `RuntimeError`（stack 需要同形状）。

**预期结果**：如上四条。若实验 4 没有报错，说明你所在版本的 collator 已加入 padding——请回头核对源码（待本地验证）。

#### 4.2.5 小练习与答案

**练习 1**：训练循环在什么意义上「感知」到样本被过滤了？过滤会不会让 `samples_seen` 计数失真？

**答案**：两种情况。批内**部分**样本为 None：collator 只堆剩余样本，批可能小于名义 `batch_size`，但 `samples_seen` 仍按名义 `per_device_train_batch_size` 累加（[train.py:649](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L649)）——计数会略微高估；整批全为 None：collator 返回 None，循环 `continue`（[L637-638](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L636-L638)），`samples_seen` 不动。默认 `batch_size=1` 时两种情况退化为一种，计数精确。

**练习 2**：为什么 `pixel_values` 不参与 `max_token_len` 截断？

**答案**：`max_token_len` 是**序列长度**限制（防 Transformer 上下文爆炸），而 `pixel_values` 是图像特征（形状由图像网格决定，与文本 token 数无关）；`image_grid_thw` 记录图像在网格维度的信息，模型用它推回图像 token 数。但要注意：截断 `input_ids` 后，序列里图像占位 token 的数量可能与 `pixel_values` 隐含的数量不再一致——如 4.2.3 所述，这是该截断策略的潜在风险。

**练习 3**：如果想让这个 collator 支持真正的变长批（batch_size > 1），你会怎么改？

**答案**：把 `torch.stack` 换成「右侧 pad 到批内最长 + 更新 attention_mask 的 padding 位」，即标准 pad-and-stack：`input_ids`/`labels` pad（labels 用 -100 pad），`attention_mask` pad 0，`pixel_values` 在第一维 concat（Qwen2-VL 支持批内多图的拼接布局），`image_grid_thw` 在第 0 维 concat。Qwen2-VL 系列的 attention 支持基于 `image_grid_thw` 的 3D 位置编码，因此只要 mask 正确即可正确前向（具体兼容性待本地验证）。

### 4.3 主训练循环：一个 step 的数据流

#### 4.3.1 概念说明

主循环（[train.py:572-717](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L572-L717)）是整个脚本的心脏。它要同时管理四件事：**训练步进**（前向/反向/更新的循环）、**梯度累积**（多少个 micro-batch 凑一次更新）、**周期性事件**（日志、评估、存档，都按 `global_step` 触发）、**epoch 边界**（DataLoader 迭代完后按新种子重建以获得新的洗牌顺序）。此外还有**断点续训的批跳过**逻辑。

先建立梯度累积的数学直觉。设一个更新步吃 \( k \) 个 micro-batch（每个 \( b \) 个样本），每个 micro-batch 的原始损失为 \( L_i \)。代码对每个 micro-batch 计算 \( \ell_i = L_i / k \) 再 backward，梯度在 `.grad` 中累加：

\[ \sum_{i=1}^{k} \nabla \ell_i = \sum_{i=1}^{k} \nabla \frac{L_i}{k} = \nabla \left( \frac{1}{k} \sum_{i=1}^{k} L_i \right) \]

即等效于在 \( b \times k \) 个样本的平均损失上做一次标准更新。除以 \( k \) 保证了「调大梯度累积步数」与「学习率不变」两个愿望可以同时成立。

#### 4.3.2 核心流程

一个完整训练 step 的数据流图（节点右侧标注源码位置）：

```text
DataLoader(batch_size=b, shuffle, drop_last=True)
   │ collate_fn = QwenDataCollator                      train.py:546-552
   ▼
batch ── 全是 None? ── 是 ──► continue（不计 samples_seen）  train.py:636-638
   ▼ 否
batch = {k: v.to(device) for ...}                       train.py:640
   ▼
with autocast("cuda", bfloat16):
    outputs = model(**batch)                            train.py:642-643
   ▼
loss = outputs.loss / k                                 train.py:644
loss.backward()      ← 梯度累加进 .grad                  train.py:645
   ▼
accumulated_loss += outputs.loss（未除 k，仅供日志）      train.py:647
samples_seen += b                                       train.py:649
   ▼
samples_seen % samples_per_step == 0 或 已到最后？        train.py:655
   │ 否 ──► 回到顶部取下一个 micro-batch
   ▼ 是（一个「更新步」完成了）
clip_grad_norm_(model.parameters(), max_grad_norm)      train.py:657
optimizer.step()                                        train.py:660
lr_scheduler.step()                                     train.py:661
optimizer.zero_grad()                                   train.py:662
global_step += 1                                         train.py:664
   ▼
按 global_step 触发三件事：
  logging_steps 的倍数 ──► 日志 + wandb.log               train.py:673-686
  eval_steps 的倍数   ──► evaluate_model + best_metric    train.py:689-704
  save_steps 的倍数   ──► save_checkpoint                 train.py:707-710
```

#### 4.3.3 源码精读

**epoch 边界与续训跳批**：[train.py:585-634](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L585-L634)。循环以 `iter(train_dataloader)` 为基础；恢复训练时按 `samples_seen % len(train_dataset)` 换算出要跳过的批数，`next()` 硬跳（L592-609）。`StopIteration`（一轮数据吃完）时，用 `current_epoch_num + 1` 作为新种子重建 DataLoader（[create_train_dataloader](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L253-L290)，L272-279 `manual_seed(data_seed + epoch_num)`），保证每个 epoch 洗牌顺序不同且可复现。

**混合精度前向与反向**：[train.py:640-645](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L640-L645)。

```python
batch = {k: v.to(device) for k, v in batch.items()}
with autocast(device_type="cuda", enabled=True, dtype=torch.bfloat16):
    outputs = model(**batch)
loss = outputs.loss / config.training.gradient_accumulation_steps
loss.backward()
```

`model(**batch)` 直接把五个字段作为关键字参数传给模型 forward——`labels` 在场时 Qwen2-VL 的 forward 会自己算好交叉熵损失。注意 autocast 恒为 `device_type="cuda"`、`bfloat16`：脚本在无 GPU 机器上会退化到 CPU fp32 蹒跚前进，混合精度事实上只服务 GPU。评估走同一个 autocast（[train.py:236](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L236)）。

**损失记账的「两本账」**：[train.py:647-649](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L647-L649)。`accumulated_loss` 累加的是**未除 k** 的原始 `outputs.loss`，注释写明「Use undivided loss for logging」——日志里看到的是每个 micro-batch 的真实损失量级，而反向走的是除过 k 的版本。两本账互不干扰。

**更新触发条件**：[train.py:654-662](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L654-L662)。`samples_seen % samples_per_step == 0 or samples_seen >= max_train_samples`——后半句是尾部冲刷：数据集尾部的残余 micro-batch 不足 `k` 个也要凑一次更新，否则最后几个 micro-batch 的梯度永远等不到 `optimizer.step`。更新四连击是「clip → optimizer.step → scheduler.step → zero_grad」。`zero_grad` 放在 step **之后**而不是每个 micro-batch 前，正是梯度累积的命门：梯度需要跨 micro-batch 存活（循环首轮开始时 `.grad` 本来就是零）。

**周期性事件**：

- **日志**（[L672-686](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L672-L686)）：`global_step % logging_steps == 0` 时打 `train_loss / learning_rate / epoch / samples_seen` 四元组，`wandb.log(logs, step=global_step)` 上报，随后清零两个累计器。
- **评估**（[L688-704](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L688-L704)）：`evaluate_model` 遍历所有 eval 数据集算平均 loss（[L217-250](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L217-L250)），按 `metric_for_best_model` 更新 `best_metric`，评估完 `model.train()` 切回训练模式（评估前 `model.eval()` 会改 dropout 等行为）。
- **存档**（[L706-710](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L706-L710)）：调 `save_checkpoint`（4.4 详讲）。

**收尾**：[train.py:719-732](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L719-L732) 无论中途是否达到样本上限，最后总是再存一次检查点、做一次最终评估、`wandb.finish()`。注意训练开始**前**也强制做一次初始评估（[L566-570](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L566-L570)），这给了你一条「未训练基线」的 loss 曲线起点。

**wandb 的组织全景**：初始化（L316-317，project/name/config 全量上传）→ 初始评估（L570）→ 训练日志（L683）→ 评估日志（L693）→ 最终（L731-732 `wandb.log` + `wandb.finish`）。所有上报都以 `global_step` 为横轴，于是 wandb 面板上 train_loss 与 eval_loss 天然可叠在一张图上对比。

#### 4.3.4 代码实践

**实践目标**：把本讲规格里的核心任务落到纸面——画出数据流图，并对「纸上训练」做一次步数推演。

**操作步骤**：

1. 通读 [train.py:572-717](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L572-L717)，按 4.3.2 的模板画你自己的数据流图，要求每个箭头标注行号。
2. 纸上推演：假设你用 `tests/sample_dataset` 训练（假设有效样本数为 \( N \)），配置取 [qwen25_vl_olmocrv5_sample_dataset.yaml](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/configs/v0.5.0/qwen25_vl_olmocrv5_sample_dataset.yaml)：`per_device_train_batch_size=1`、`gradient_accumulation_steps=32`、`num_train_epochs=1`。计算：
   - `samples_per_step = 1 × 32 = 32`；
   - `num_update_steps_per_epoch = ceil(N / 32)`；
   - `max_train_steps`、`max_train_samples`（对照 [L506-510](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L506-L510) 的公式）；
   - 热身步数 = `int(max_train_steps × 0.1)`。
3. 若有充足 GPU 显存的机器（7B VLM 全参微调约需 B200/A100-80G 级别），可以把样本配置中两个 `root_dir` 改为本仓库 `tests/sample_dataset` 的绝对路径、`report_to` 改为空列表、`output_dir` 改为 `./outputs`，然后运行：

```bash
python -m olmocr.train.train --config my_first_train.yaml
```

对照 [olmocr/train/README.md:100-103](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/README.md#L100-L103) 的官方命令。

**需要观察的现象**：日志中先出现初始评估的 `eval_*_loss`；训练循环的进度条 postfix 显示 loss/lr/epoch/step；`eval_steps=500` 时小数据集上可能全程不触发中期评估（步数太少），只在结尾做最终评估——请用第 2 步的推算解释这个现象。

**预期结果**：纸上推演结果与日志中的 `Total training steps: ...`（L575）一致。GPU 实跑部分**待本地验证**（本讲义写作环境无 GPU，未实际运行）。

#### 4.3.5 小练习与答案

**练习 1**：为什么 `loss.backward()` 用除以 k 的损失，而 `accumulated_loss` 用未除的？

**答案**：反向走 \( L_i/k \) 是梯度累积的数学要求（4.3.1 的求和式），保证等效大 batch 的平均梯度；日志用原始 \( L_i \) 是因为训练日志的语义是「这一小批数据的真实平均损失」，除以 k 反而会让读者误以为损失骤降 k 倍。

**练习 2**：把 `optimizer.zero_grad()` 挪到每次 `loss.backward()` 之后会发生什么？

**答案**：梯度累积被彻底破坏——每个 micro-batch 反向完就清零，`optimizer.step()` 时 `.grad` 里只有最后一个 micro-batch 的梯度，等效 batch 退化回 \( b \)，与配置宣称的 \( b \times k \) 严重不符，训练噪声变大、有效学习率语义改变。

**练习 3**：`samples_seen >= max_train_samples` 在更新条件里是「或」的第二支，去掉它会有什么后果？

**答案**：当训练在数据集尾部结束、最后一个更新组的 micro-batch 数不足 k 时，`samples_seen % samples_per_step == 0` 可能永远不再为真，尾部若干 micro-batch 的已反向梯度被丢弃，最后一批数据白算。第二支保证「到站必下车」。

**练习 4（选做）**：为什么每个 epoch 重建 DataLoader 时要用 `data_seed + epoch_num` 做种子，而不是固定 `data_seed`？

**答案**：固定种子会让每个 epoch 的洗牌顺序完全相同，模型每轮以相同顺序重见数据，不利于收敛；`+ epoch_num` 既保证每轮顺序不同，又保留完整可复现性（[create_train_dataloader, L272-279](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L272-L279)）。

### 4.4 prepare_lora_model 与 LoRA / 全参微调的分叉

#### 4.4.1 概念说明

olmOCR 仓库支持两种微调形态，它们在 train.py 里的分叉点贯穿始终：

- **全参微调（full fine-tuning）**：所有 7B 参数都训练。用于 olmOCR-2 那种数十万页、单 B200 训一两天的正式训练（[olmocr/train/README.md:88-92](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/README.md#L88-L92)），优化器可用 AdamW 或 Muon。
- **LoRA 微调**：冻结底座，只训练注入的低秩适配器。面向「自己的一小批本地数据」的轻量定制（README 的 Finetuning Configs 一节，[olmocr/train/README.md:93-98](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/README.md#L93-L98)），只支持 AdamW。

`prepare_lora_model` 是分叉的起点：它拿到 `from_pretrained` 出来的完整模型，用 `peft` 库包上一层适配器外壳。包完之后模型对象还是那个模型对象（forward 接口不变），但 `requires_grad` 的世界观变了。

#### 4.4.2 核心流程

LoRA 注入的流程与生命周期：

```text
from_pretrained(底座)                     train.py:337/340/343
   ▼ config.model.use_lora == True ?
prepare_lora_model(model, config.model)   train.py:347-349
   ├─ 构造 LoraConfig(r, alpha, dropout, target_modules, bias=none, task_type=CAUSAL_LM)
   ├─ get_peft_model(model, lora_config)   ← 冻结底座 + 注入 lora_A/lora_B
   ├─ 修正 config.base_model_name_or_path（防止合并时丢失底座名）
   └─ print_trainable_parameters()
   ▼ 后续所有环节照常走，但：
   ├─ Muon 优化器被拒绝（NotImplementedError）   train.py:469-470
   ├─ save_pretrained 只保存 adapter 权重          train.py:151（PEFT 语义）
   └─ 恢复时先 from_pretrained(底座) 再 PeftModel.from_pretrained(ckpt)  train.py:200-201
```

#### 4.4.3 源码精读

**prepare_lora_model 全文**：[olmocr/train/train.py:40-72](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L40-L72)。

- **L42-45**：`peft` 是可选依赖，缺失时抛出带安装指引的 `ImportError`（而不是让用户在深处遇到莫名的 `ModuleNotFoundError`）。
- **L47-56**：从 `model_cfg` 取五个 LoRA 超参组装 `lora_kwargs`：`r=model_cfg.lora_rank`、`lora_alpha`、`lora_dropout`、`target_modules`，外加固定的 `bias="none"` 和 `task_type="CAUSAL_LM"`；若配置了 `lora_modules_to_save`（需要在保存时一并落盘的原始层，比如嵌入层），追加进 kwargs。默认目标模块是注意力投影四件套 `["q_proj", "v_proj", "k_proj", "o_proj"]`（[config.py:202](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/config.py#L202)）——即 LoRA 只挂在注意力上，不碰 MLP。官方微调配置取 rank=8、alpha=32（[qwen25_vl_olmocrv4_finetuning.yaml:16-27](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/configs/v0.4.0/qwen25_vl_olmocrv4_finetuning.yaml#L16-L27)），缩放系数 \( \alpha/r = 32/8 = 4 \)。
- **L58-59**：`LoraConfig(**lora_kwargs)` → `get_peft_model(model, lora_config)`。这一步之后：底座参数 `requires_grad=False`；每个目标模块旁挂上 `lora_A`（形状 \( r \times k \)）与 `lora_B`（形状 \( d \times r \)）两个小矩阵。
- **L61-67**：把底座名字写回 `model.config.base_model_name_or_path` 和内部模型的 `_name_or_path`。这是很务实的补丁——PEFT 包装后配置对象的模型名字段可能丢失，恢复与合并（`prepare_checkpoint.py` 把 adapter 合并回底座导出完整模型，见 [olmocr/train/README.md:106-115](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/README.md#L106-L115)）都依赖这个字段知道「合到谁身上」。
- **L69-70**：`print_trainable_parameters()`，打印 `trainable / total (百分比)`——对照 [train.py:351-354](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L351-L354) 的独立统计，两处数字应一致。

**LoRA 与 Muon 的互斥**：[train.py:468-470](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L468-L470)。`optim == "muon"` 且 `use_lora` 时直接 `NotImplementedError`。可以推测原因：Muon 的更新规则假设参数是「隐藏层里的大致方阵」（对梯度矩阵做正交化），而 LoRA 的 `lora_A/lora_B` 是秩 8 的极扁长方形矩阵，且会被 L473 的 `ndim >= 2` 筛进 Muon 组——正交化语义对它们并不成立，作者选择硬拒绝而非冒进（此为合理推断，未见注释明示）。

**检查点保存**：[train.py:135-174](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L135-L174)。`save_checkpoint` 落四样东西：`model.save_pretrained(checkpoint_dir)`（L151，PEFT 包装下只存 adapter，通常几十 MB；全参则是数 GB 的完整权重）、`optimizer.pt`、`scheduler.pt`、`training_state.pt`（`epoch/global_step/samples_seen/best_metric` 四元组，[L157-164](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L157-L164)）。最后按 `save_total_limit` 从旧到新淘汰超额检查点（[L168-174](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L168-L174)）。

**检查点恢复与 LoRA 识别**：[train.py:75-77](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L75-L77) 的 `is_lora_checkpoint` 只做一件事——探测目录下有没有 `adapter_config.json`（PEFT 保存 adapter 的标志文件）。[train.py:177-214](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L177-L214) 的 `load_checkpoint` 据此走两条路：

- LoRA 检查点（或当前配置 `use_lora`）：必须提供 `base_model_path`（否则 `ValueError`，[L191-193](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L189-L193)），先 `model_class.from_pretrained(base_model_path)` 重建底座，再 `PeftModel.from_pretrained(base_model, checkpoint_dir, is_trainable=True)` 挂上 adapter 并保持可训练（[L200-201](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L200-L201)）——**adapter 权重本身不含底座**，这就是必须给底座路径的原因。
- 全参检查点：直接 `model_class.from_pretrained(checkpoint_dir)`（[L205](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L205)），检查点目录自含一切。

随后优化器与调度器用 `load_state_dict` 恢复、`training_state.pt` 读回进度（[L209-214](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L209-L214)）。

**分叉点总结表**（本讲规格要求的「代码路径分叉清单」）：

| 环节 | 全参微调 | LoRA 微调 | 源码位置 |
| --- | --- | --- | --- |
| 模型对象 | `from_pretrained` 即用 | 额外 `get_peft_model` 包装 | [L347-349](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L347-L349) |
| 可训练参数 | 100% | 仅 `lora_A/lora_B`（+`modules_to_save`） | [L351-354](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L351-L354) |
| 优化器 | AdamW 或 Muon | 仅 AdamW（Muon 抛异常） | [L468-470](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L468-L470) |
| 检查点内容 | 完整权重 | adapter_config.json + adapter 权重 | [L151](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L151) |
| 恢复方式 | 从检查点直接加载 | 底座重建 + adapter 挂载，需 base_model_path | [L189-205](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L189-L205) |
| 部署 | 直接 FP8 量化 | 需先 `prepare_checkpoint.py` 合并回底座 | [README L106-115](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/README.md#L106-L115) |

#### 4.4.4 代码实践

**实践目标**：在没有 GPU 的条件下，产出本讲规格要求的「LoRA 与全参微调代码路径分叉点」清单，并量化 LoRA 的参数节约。

**操作步骤**：

1. 打开 [qwen25_vl_olmocrv4_finetuning.yaml:10-27](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/configs/v0.4.0/qwen25_vl_olmocrv4_finetuning.yaml#L10-L27)，抄下五个 LoRA 超参：`use_lora: true`、`lora_rank: 8`、`lora_alpha: 32`、`lora_dropout: 0.1`、`target_modules: q/v/k/o_proj`。
2. 对照 [train.py:47-56](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L47-L56)，写出从这五个字段到 `LoraConfig` 的映射，标出两个硬编码值（`bias="none"`、`task_type="CAUSAL_LM"`）。
3. 纸面估算参数量：Qwen2.5-VL-7B 的语言部分约 28 层、隐藏维 3584（以 HF 模型卡为准，若你查到不同数字请以实际为准），每层 4 个注意力投影的形状为 \( 3584 \times 3584 \) 级别。每个投影挂一对 LoRA 矩阵，参数量为：

  \[ r(d + k) = 8 \times (3584 + 3584) = 57344 \]

  每层 4 个投影、全模型语言部分合计约 \( 28 \times 4 \times 57344 \approx 6.4\text{M} \)——对比 7B 总量约 **0.09%**。与训练日志里 `print_trainable_parameters` 的实际输出核对量级即可。
4. 有 GPU 的进阶路线（可选）：在配置中把 `optim` 改成 `muon` 保持 `use_lora: true`，运行训练命令，观察在装配线哪一步被拒绝（预期是优化器构建处抛 `NotImplementedError`，即模型加载与数据集扫描**之后**）。

**需要观察的现象**：第 4 步中异常发生前，日志应已出现 `Loading model: ...`、`Applying LoRA adapters...`、`Trainable parameters: ... (0.x%)`、数据集扫描输出——这能帮你确认分叉点在装配线的精确位置。

**预期结果**：分叉清单与 4.4.3 的表格一致；参数量估算与实跑日志同一量级。GPU 实跑部分待本地验证。

#### 4.4.5 小练习与答案

**练习 1**：为什么 LoRA 检查点恢复必须提供 `base_model_path`，全参检查点却不用？

**答案**：全参检查点通过 `save_pretrained` 存了完整模型（自包含）；LoRA 检查点只存 adapter（`adapter_config.json` + 低秩矩阵权重），底座 7B 参数不在里面，恢复时必须先 `from_pretrained(base_model_path)` 重建底座再挂 adapter（[L191-201](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L189-L201)）。这是 LoRA「省磁盘」优点的镜像代价。

**练习 2**：`is_lora_checkpoint` 为什么选择探测 `adapter_config.json` 而不是探测权重文件名？

**答案**：`adapter_config.json` 是 PEFT 库写检查点时必然生成、且全参检查点必然没有的**协议标志文件**——单文件、零歧义；权重文件名会随模型架构与 PEFT 版本变化，脆弱。

**练习 3**：`prepare_lora_model` 里 L61-67 为什么要手动改 `base_model_name_or_path`？

**答案**：`get_peft_model` 包装后，外层模型的 `config` 可能丢失或错置底座名字；而后续流程（LoRA 检查点恢复、`prepare_checkpoint.py` 把 adapter 合并回底座、FP8 量化）都靠这个名字知道底座是谁。训练脚本在注入后立刻把 `model_cfg.name` 写回去，是给下游工具铺路。

## 5. 综合实践

**任务：制作你自己的「训练前检查单」（Training Preflight Checklist）。**

场景设定：假设你手上有一批本公司扫描文档（比如 2000 页 PDF，已被 `python -m olmocr.data.prepare_workspace` 切成单页 md/pdf 配对），想在一个 A100-80G 上对 `allenai/olmOCR-2-7B-1025` 做 LoRA 微调。你不确定配置会不会跑挂，所以要在按下回车前系统地过一遍 train.py 的装配线。请产出四件交付物：

1. **配置审计表**（对应 4.1）：复制 `configs/v0.4.0/qwen25_vl_olmocrv4_finetuning.yaml` 为 `my_finetune.yaml`，把 `root_dir` 指向你的数据、`output_dir` 指向可写目录，然后运行 4.1.4 的 `config_audit.py`（路径改成你的 yaml），确认每个字段都有预期值。特别检查：`optim` 是 `adamw_torch`（LoRA 白名单）、`report_to` 按需设置、`save_total_limit` 不至于把磁盘吃满。
2. **collator 行为验证**（对应 4.2）：运行 4.2.4 的 `collator_probe.py`，确认四个实验的输出符合预期；再用 4.2.5 练习 3 的思路回答「如果我把 `per_device_train_batch_size` 调到 4 会发生什么」，把结论写进检查单。
3. **步数推演卡**（对应 4.3）：以 N=2000、`per_device_train_batch_size=1`、`gradient_accumulation_steps=32`、`num_train_epochs=3`、`warmup_ratio=0.1` 推算：`samples_per_step=32`、每个 epoch 约 63 个更新步、`max_train_steps≈189`、热身约 18 步。对照 [train.py:506-510](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L506-L510) 验算，并把「`eval_steps=500` 意味着全程无中期评估」这类推论写下来（该场景应把 `eval_steps` 调小，比如 30）。
4. **LoRA 分叉清单**（对应 4.4）：按 4.4.3 的表格逐项填入你场景的具体取值（底座名、adapter 预期体积、恢复时需要的 `base_model_path`、部署前要跑的 `prepare_checkpoint.py` 合并命令，参考 [olmocr/train/README.md:106-115](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/README.md#L106-L115)）。

完成标准：这份检查单应该让你在真正按下 `python -m olmocr.train.train --config my_finetune.yaml` 之前，就能预测日志的前五条输出（配置加载、wandb、processor、模型加载、Trainable parameters 百分比），并说出训练结束时磁盘上会多出哪些文件（`output_dir/run_name/checkpoint-N/` 下的 adapter + optimizer.pt + scheduler.pt + training_state.pt）。有 GPU 的读者请实跑验证，没有的读者标注「待本地验证」即可。

## 6. 本讲小结

- **train.py 是手写的单卡训练器**：`main()` 前半是装配线（配置 → wandb → processor → 模型分派 → LoRA → 数据集 → 优化器 → 调度器 → collator → 断点恢复），后半是主循环；没有任何框架黑盒，每个环节都可精读。
- **主循环数据流五步**：`batch.to(device) → autocast(bfloat16) 前向 → loss/梯度累积步数 → backward → 满足条件则 clip + optimizer.step + scheduler.step + zero_grad`；梯度累积用除以 k 的损失保证等效大 batch 的平均梯度语义。
- **QwenDataCollator 的三个职责**：过滤 None 样本、numpy→torch、`max_token_len` 截断；其 `torch.stack` 实现不支持变长批，仓库全部配置用 `batch_size=1` + 大梯度累积回避了这一点。
- **周期性事件按 global_step 触发**：日志（logging_steps）、评估（eval_steps，评估前后切换 train/eval 模式）、存档（save_steps，外加收尾强制存一次）；训练开始前还有一次基线评估。
- **LoRA 与全参的分叉贯穿五处**：注入（get_peft_model）、优化器白名单（Muon 拒绝 LoRA）、参数统计口径、检查点内容（adapter vs 全量）、恢复路径（需底座重建 + adapter 挂载）。
- **诚实的坑位标注**：argparse 默认配置路径并不存在于仓库；README 的 transformers 版本建议与 train.py 的 Qwen3-VL 导入可能不一致；collator 截断存在切断答案区/图像 token 的理论风险——这三处都应在你自己的环境里复核。

## 7. 下一步学习建议

1. **u6-l3（GRPO 强化学习）**：olmOCR-2 的核心创新——把 olmOCR-Bench 的单元测试通过率变成 RL 奖励函数。你会发现本讲的 `build_no_anchoring_v4_yaml_prompt`、页面渲染（u2-l3）与 bench 断言（u5-l1）在 `grpo_train.py` 里以另一种身份重逢。
2. **u6-l4（训练配置系统与 Muon 优化器）**：本讲只把 `SingleDeviceMuonWithAuxAdam` 当黑盒装配进了优化器槽位；u6-l4 会打开这个黑盒，讲 Newton-Schulz 五次迭代如何对梯度矩阵做正交化，以及 `config.py` 的嵌套 dataclass 如何与 YAML 互转。
3. **检查点的后半生**：阅读 [olmocr/train/prepare_checkpoint.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/prepare_checkpoint.py) 与 [olmocr/train/compress_checkpoint.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/compress_checkpoint.py)，看训练产物如何被合并、量化成可供 vLLM（u3-l3）推理的 FP8 模型——这条链路把训练单元和推理单元接成了一个闭环。
4. **想动手的训练者**：从 [olmocr/train/README.md](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/README.md) 的 Dataset Format 一节（L18-49）开始，用 `prepare_workspace` 从你自己的 PDF 造一小批训练数据，走完本讲综合实践的检查单，再考虑租卡实跑。
