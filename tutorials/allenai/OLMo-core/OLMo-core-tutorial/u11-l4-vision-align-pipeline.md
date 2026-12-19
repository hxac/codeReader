# u11-l4 Vision-Align 流水线：三阶段配方、handoff 与导出

> 本讲是「OLMo 3.5 视觉对齐训练」单元（#936）的收官篇。前三讲分别拆了模型与训练模块（u11-l1）、优化器/回调/评测器（u11-l2）、数据源（u11-l3）；本讲把它们装配成一条**可断点续训的三阶段流水线**，并讲清训练产物如何导出为可分发格式。

## 1. 本讲目标

学完本讲，你应该能够：

1. **画出 bridge → perception → joint 三阶段的 checkpoint handoff 图**：说清每个阶段训练哪些组件、冻结哪些组件、上一个阶段的哪个 checkpoint（endpoint）以什么方式（只取权重）传给下一个阶段，以及最终 joint 产物如何初始化混合中训。
2. **掌握 `MULTIMODAL_OVERRIDES` 的「只改差异」配方组织方式**：对齐阶段从文本 mid-training 的 `text_config` 继承一切（优化器、训练模块、监控回调、launch 设置），只修改这张表列出的字段，并且这张表由单元测试保证**精确**——既不漏也不多。
3. **用内部脚本 CLI（u9-l2 的 `dry_run`/`launch` 子命令）驱动 `Vision-Align.py`**，用 `--recipe.phase` 单独选择一个阶段，解释「dry_run 不加载权重与数据」的设计意图。
4. **理解 `export_multimodal_olmoddp.py` 如何把 OLMoDDP 多模态 checkpoint 导出为单一 safetensors 文件**——包括它如何从「优化器 FP32 主参数 + 冻结参数」的特殊键布局还原模型权重，以及 KDA 衰减参数如何经 `fp32_decay_parameters()` 保持 FP32。

## 2. 前置知识

本讲是高级篇的收官，建立在以下已建立的认知之上（请按需回顾）：

- **u9-l2 内部脚本 CLI**：`SUBCOMMAND RUN_NAME CLUSTER [OVERRIDES...]` 的子命令模式；`launch` 提交的远端命令就是「同一脚本 + `train` 子命令 + 原样 overrides」；`prepare_cli_environment()` 只做日志与异常钩子，`prepare_training_environment()` 才初始化进程组。基础设施类 `CliContext`（含 `remote_cmd` 属性）与 `SubCmd` 枚举定义在 [src/olmo_core/internal/experiment.py:56-71](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/experiment.py#L56-L71) 与 [src/olmo_core/internal/experiment.py:110-123](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/experiment.py#L110-L123)。
- **u6-l4 Checkpoint 布局**：每个 rank 一份训练状态（`train/rank0.pt`）、DCP 写出的 `model_and_optim/`（内含 `.metadata`）、rank0 写入的 `.metadata.json` 有效性标记——这三个文件正是本讲判断「阶段是否完成」的依据。
- **u10-l9 OLMoDDP 融合路径**：OLMoDDP 优化器对全部参数持有 FP32 主参数（扁平布局），`fp32_decay_parameters()` 是 KDA 衰减参数 `A_log`/`dt_bias` 的 FP32 豁免名单（[src/olmo_core/nn/ddp/model.py:79-89](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/ddp/model.py#L79-L89)）；训练模块把**冻结参数**以 `frozen_model.*` 键持久化（u11-l1）。
- **u11-l1 模型与训练模块**：`MultimodalOLMoDDPModel` 的 response-only 加权 CE、document mode（KDA 模型下以 `example_ids` 推导文档边界、拒绝 sibling 分支）、joint 阶段损失分组归一化（0.35/0.65）。
- **u11-l2 外围三件套**：`MultimodalOLMoDDPOptimizer` 按逻辑调度组裁剪；`InitializeMultimodalModelCallback` 的三段式初始化引导（LM 权重 / SigLIP 视觉塔 / 图像 token embedding 行）。
- **u11-l3 数据源**：`PretrainingReplayConfig` 文本回放、感知数据源、`internal/vision_alignment_data.py` + `vision_alignment_phases.py` 的逐阶段源注册、document mode 下 `annotation_sampling="one"`。

本讲涉及但需现场解释的术语：

- **阶段（phase / stage）**：对齐训练的一段连续训练，有独立的可训练组件集合、学习率与步数预算。
- **分配（allocation）**：一次 Beaker 任务申请到的集群资源（若干节点 × 若干 GPU）。三阶段默认在**同一个两节点分配内**顺序完成。
- **handoff（交接）**：上一阶段把「只含模型权重」的最终 checkpoint 交给下一阶段当起点，同时重置优化器、loader 与 trainer 状态。
- **endpoint**：阶段步数预算对应的目标 checkpoint 目录，形如 `<save_folder>/step<N>`——流水线只承认「恰好到达 horizon」的 checkpoint。
- **fnmatch 模式**：Unix 文件名通配符（`*` 匹配任意字符），`MULTIMODAL_OVERRIDES` 的键用它覆盖「展平后的配置字典」中的多个键。

## 3. 本讲源码地图

本讲涉及的关键文件（注意：本讲规格中写的是 `src/docs/source/guides/vision_alignment.md`，实际路径是仓库根下的 [docs/source/guides/vision_alignment.md](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/docs/source/guides/vision_alignment.md)，`Vision-Align.py` 的文件头注释也指向后者）：

| 文件 | 作用 |
| --- | --- |
| [src/olmo_core/internal/vision_alignment.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py)（1577 行） | **配方层**：`AlignmentPhase` 枚举、`VisionAlignmentRecipeConfig`、`MULTIMODAL_OVERRIDES` 差异表、`_PHASES` 阶段默认值、`build_config()` 总装与 `_validate_config()` 校验、单阶段的 `train`/`run`/`main` |
| [src/olmo_core/internal/vision_alignment_pipeline.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment_pipeline.py)（291 行） | **流水线控制器**：按 bridge→perception→joint 顺序为每个阶段拉起一个全新 torchrun 子进程；`stage_complete.json` 完成标记、endpoint 校验、跳过已完成阶段 |
| [src/scripts/train/Vision-Align.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/train/Vision-Align.py)（9 行） | CLI 入口：直接转发到流水线控制器的 `main()` |
| [src/scripts/export_multimodal_olmoddp.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/export_multimodal_olmoddp.py)（210 行） | **导出脚本**：把 OLMoDDP 多模态 checkpoint 合并为单一 `model.safetensors` + `olmo_core_config.json`，供 olmo-eval 的 `olmo_core_vlm` provider 加载 |
| [docs/source/guides/vision_alignment.md](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/docs/source/guides/vision_alignment.md) | 用户指南：三阶段默认值表、命令示例、handoff 与续训语义 |
| [src/test/internal/vision_alignment_pipeline_test.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/internal/vision_alignment_pipeline_test.py) | 流水线控制器的单元测试（全 CPU、全 mock，本地可跑） |
| [src/test/internal/vision_alignment_olmo35_test.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/internal/vision_alignment_olmo35_test.py) / [..._phases_test.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/internal/vision_alignment_olmo35_phases_test.py) / [..._handoffs_test.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/internal/vision_alignment_handoffs_test.py) | 保证 `MULTIMODAL_OVERRIDES` 精确、handoff 策略正确的回归测试 |
| [src/test/internal/conftest.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/internal/conftest.py) | `alignment_recipe` fixture：在 tmp_path 里伪造微型预训练 checkpoint 与数据源，让上述测试不需要任何真实数据 |

一句话概括分工：`vision_alignment.py` 回答「**一个阶段**的配置长什么样」，`vision_alignment_pipeline.py` 回答「**三个阶段**如何自动接力」，导出脚本回答「练完的 checkpoint **如何交付**」。

## 4. 核心概念与源码讲解

### 4.1 AlignmentPhase：三阶段配方与阶段默认值

#### 4.1.1 概念说明

视觉对齐要解决的问题是：一个纯文本预训练出的 LM，如何在不破坏其文本能力的前提下，学会「看图」。直接全参数微调风险太大——视觉编码器与连接器的梯度量级和 LM 完全不同，且一开始连接器还是随机初始化的，梯度全是噪声。因此配方采用了**渐进解冻**的三阶段设计：

| 阶段 | 训练的组件 | 冻结的组件 | 步数 | 每卡微批序列数 |
| --- | --- | --- | ---: | ---: |
| **bridge**（桥接） | 连接器 + 6 个图像 token 的输入 embedding 行 | 视觉塔、整个 LM（含 embedding_norm、blocks、lm_head） | 500 | 4 |
| **perception**（感知） | bridge 的组件 + 视觉编码器 | LM 主体 | 2,000 | 4 |
| **joint**（联合） | perception 的组件 + LM 主体；**输出投影保持冻结** | 仅 `lm.lm_head.w_out.weight` | 1,500 | 2 |

直觉上：先用便宜的 caption 任务把随机初始化的连接器「扶上马」（bridge），此时 LM 和视觉塔都冻结，噪声梯度不会污染预训练权重；再打开视觉塔让两个模态对齐特征（perception）；最后小心翼翼地用极低学习率（LM 侧 `1e-6`）松动 LM 本体（joint），同时混入文本回放数据防止语言能力退化。输出投影最终也保持冻结（joint 阶段 `freeze_params` 只有 `lm.lm_head.w_out.weight` 一项），因为它是文本预训练收益的最终出口。

在代码里，「阶段」首先是一个枚举：

- [src/olmo_core/internal/vision_alignment.py:240-245](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L240-L245) — `AlignmentPhase` 是一个 `StrEnum`，成员依次为 `bridge`/`perception`/`joint`，docstring 写明它们是「mixed vision/text midtraining 之前的连续训练阶段」。

而「配方」（recipe）是一个与组件 Config 不同的概念：`VisionAlignmentRecipeConfig` 描述的是**构建组件 Config 所需的输入**（阶段、步数、父 checkpoint、输出根目录……），而不是组件本身。总装函数 `build_config()` 读取 recipe 后，才生成普通的 `model`/`dataset`/`data_loader`/`train_module`/`trainer` 五块积木。

#### 4.1.2 核心流程

`build_config()` 的总装流程（[src/olmo_core/internal/vision_alignment.py:1248-1291](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L1248-L1291)）：

```text
parse_cli_args()                     # "SUBCMD RUN_NAME CLUSTER [OVERRIDES...]"，仅接受 launch|train|dry_run
  └─ build_config(cli)
       ├─ _build_recipe(cli)         # 解析 --recipe.* 覆盖，校验 router LB 互斥与 steps 取值
       ├─ _sequence_length(recipe)   # 默认 8,192
       ├─ _resolve_parent(recipe)     # 决定「从预训练 checkpoint 起步」还是「从父阶段 checkpoint 接力」
       ├─ _load_text_config(...)      # 可选：读文本 mid-training 的 config.json 作为继承源
       ├─ _build_datasets(...)        # 混合数据源 + 验证集（u11-l3）
       ├─ 组装 VisionAlignmentExperimentConfig(...)  # 五块积木 + recipe + pretraining_checkpoint
       │    └─ .merge(cli.overrides)  # 组件级 dotlist 覆盖最后落地
       └─ _validate_config(...)       # 一长串防呆校验（详见下文）
```

阶段默认值全部集中在一个不可变的数据类表里（`_PhaseDefaults`），再由 `_PHASES` 字典按阶段索引：

- [src/olmo_core/internal/vision_alignment.py:366-380](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L366-L380) — `_PhaseDefaults` 是 `@dataclass(frozen=True)`，字段含微批实例数、步数、冻结参数元组、三组件学习率与 warmup、序列长度（默认 8,192）、每序列裁剪上限（64）等。
- [src/olmo_core/internal/vision_alignment.py:383-420](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L383-L420) — `_PHASES` 的三行就是上面那张表的代码形态。注意 joint 的 `freeze_params=("lm.lm_head.w_out.weight",)`——**只有输出投影**。

`_build_train_module()` 把 `_PHASES` 翻译成训练模块配置，有三处值得精读的「阶段差异逻辑」：

1. **连接器学习率的 horizon 缩放**（bridge 特有）：bridge 把连接器的余弦衰减周期定为阶段的一个固定比例（`connector_decay_steps=250` 对默认 500 步）。若用户改了 `recipe.steps`，horizon 按比例缩放：

   \[ T_{\text{conn}} = \operatorname{round}\!\left(250 \cdot \frac{S}{500}\right) \]

   其中 \( S \) 是本阶段实际步数。另一个分支：后续阶段如果**没有父 checkpoint**（stage ablation，直接从文本 LM 起步），连接器是全新初始化的，就复用 bridge 的连接器调度（峰值 `2e-4`、warmup 100、绝对衰减长度 250），其 10% floor 恰好等于后续阶段自己的连接器学习率，衰减完成后与链式设计衔接。见 [src/olmo_core/internal/vision_alignment.py:615-630](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L615-L630)。

2. **冻结策略与分组调度**：[src/olmo_core/internal/vision_alignment.py:701-757](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L701-L757) 构造 `MultimodalOLMoDDPTrainModuleConfig`：`freeze_params=list(policy.freeze_params)`（L732）；`train_embedding_rows` 是 6 个图像 token 的 embedding 行（可训练的 embedding 只有它们，LM 其余输入行冻结）；优化器用 `group_overrides` 把 `*lm.embeddings.weight`、`*connector.*`、`*vision.*` 拆成三组（`scheduler_name` 分别是 `connector`/`connector`/`vision`），配套 `PerGroupScheduler` 为每组挂独立 warmup 与 horizon 的 `CosWithWarmup(alpha_f=0.1)`（L747-L755）——10% floor 即 `alpha_f=0.1`，所以 bridge 在第 250 步衰减到底后就以 `2e-5` 的 floor 水平走完余下 250 步（见指南 [docs/source/guides/vision_alignment.md:34-37](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/docs/source/guides/vision_alignment.md#L34-L37)）。
3. **joint 的损失分组**：[src/olmo_core/internal/vision_alignment.py:744-746](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L744-L746) 只在 joint 阶段设 `loss_group_weights={"text": 0.35, "vision": 0.65}`；数据侧对应每个全局更新 16 条文本 + 112 条视觉序列的配额（[src/olmo_core/internal/vision_alignment.py:1014-1016](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L1014-L1016)）。**序列配额与目标权重是解耦的两件事**：配额决定每个 batch 里各模态占多少条序列，而优化目标是两组**全局均值损失**的加权和

   \[ \mathcal{L} = 0.35\,\bar{L}_{\text{text}} + 0.65\,\bar{L}_{\text{vision}} \]

   不是按 token 数或梯度范数切分（机制详见 u11-l1 的 `_normalize_loss_groups`）。

还有两处阶段相关策略：

- **路由负载均衡（LB）损失**：[src/olmo_core/internal/vision_alignment.py:578-581](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L578-L581) — 无父阶段且非 joint 时（即 LM 冻结的 bridge/perception），`lb_loss_weight` 置 0（LM 不动时路由分布不该被拉动，后续阶段经父 checkpoint 继承这一设置）；joint 默认经 `_restore_pretraining_router_lb()`（[L760-L840](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L760-L840)）恢复预训练时的逐层系数——恢复前还校验两个模型的拓扑一致，且只改 `lb_loss_weight`，不动 z-loss 与专家容量。
- **document mode（KDA 循环 LM）**：[src/olmo_core/internal/vision_alignment.py:587-597](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L587-L597) 检测到 KDA 混合器时关闭实验性 `kernel_fun` 内核（其 `is_supported()` 把 `cu_seqlens` 张量当 bool 求值会崩溃），[L462-L468](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L462-L468) 的 `_sample_one_annotation()` 把多标注源改成 `annotation_sampling="one"`（sibling 分支打包需要注意力掩码，document mode 下会被拒绝，见 u11-l1）。

**joint 产物如何初始化混合中训**：指南开头明确「The final joint checkpoint can initialize mixed text/vision midtraining」（[docs/source/guides/vision_alignment.md:9-13](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/docs/source/guides/vision_alignment.md#L9-L13)）。接力的载体仍是 checkpoint 的 `config.json`：它由 `ConfigSaverCallback` 写入，其中 `recipe`、`pretraining_checkpoint` 祖链让下游配方能追溯对齐设置与原始预训练 checkpoint（这正是 `_resolve_parent` 读取的内容）。混合中训本身（以 Nemotron 图像源与 stage-1 v3 数据为底座，见 u11-l3）在后续 PR 中接入，不在本讲范围。

#### 4.1.3 源码精读

**recipe 的关键字段**（[src/olmo_core/internal/vision_alignment.py:259-341](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L259-L341)）：

- `phase`/`data`（L272-L276）：`data` 选视觉数据的来源（`alignment` 配方自有源，或 `stage1_v3` 即 Molmo2-Stage1 v3 混合；bridge 恒为 caption-only，选 `stage1_v3` 会被 [L894-L897](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L894-L897) 拒绝）。
- `text_config`（L277-L287）：文本 mid-training 的已解析 `config.json` 路径，继承机制的入口（下一模块主角）。
- `steps`（L295-L299）：覆盖阶段步数；同时改 `trainer.max_duration` 与所有组件调度器的 horizon，但 warmup 与 10% floor 保持阶段默认。
- `pretraining_checkpoint` / `parent_checkpoint`（L300-L301）：起点二选一的依据，`_resolve_parent`（[L492-L524](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L492-L524)）强制约束——bridge 必须给 pretraining 且不许给 parent；perception/joint 要么给 parent（校验其阶段顺序：perception 的父必须是 bridge，joint 的父是 bridge 或 perception），要么给 pretraining 做 stage ablation（此时与 bridge 同样初始化）；并从父 checkpoint 的 config 里找回**原始** pretraining checkpoint，要求与本 recipe 声明一致。

**父 checkpoint 的解析与祖链传递**（[src/olmo_core/internal/vision_alignment.py:492-524](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L492-L524)）：`_resolve_parent` 返回 `(checkpoint, parent_dict)` 二元组——`checkpoint` 是预训练 checkpoint（权重与词表事实的来源），`parent_dict` 是父阶段的已保存配置（`None` 表示全新起步）。后者决定了模型结构继承父阶段的多模态包装（`_build_model` 在 [L564-L565](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L564-L565) 直接 `MultimodalLMConfig.from_dict(parent["model"])`），保证三阶段结构一致。

**实验配置本体**（[src/olmo_core/internal/vision_alignment.py:344-363](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L344-L363)）：`VisionAlignmentExperimentConfig` 继承 u9-l2 的 `ExperimentConfig`，但收窄了类型——`model: MultimodalLMConfig`、`dataset: MultimodalMixtureConfig`、`train_module: MultimodalOLMoDDPTrainModuleConfig`——并新增两个字段：`recipe`（可移植的配方输入）与 `pretraining_checkpoint`（记录在案的训练祖链）。`from_dict` 里 `{"launch": None, **data}` 的小技巧（L363）是因为本地运行没有 launch 配置而 `as_config_dict()` 会省略 `None` 字段。

**防呆校验**（[src/olmo_core/internal/vision_alignment.py:1294-1440](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L1294-L1440)）：`_validate_config` 在组件级 CLI 覆盖落地**之后**运行，典型断言包括：分词器只能通过 `recipe.pretraining_checkpoint` 选择（L1322-L1328）；改了数据源就必须给出配套校准的 `mean_loss_weight`（L1329-L1341）；`trainer.load_path` 必须等于 `recipe.parent_checkpoint`（L1386-L1389）；输出目录不得与输入目录互相包含（L1390-L1401，防止阶段覆盖自己的父）；**必须 untied embeddings**（L1404-L1407——行级图像 embedding 训练要求输入/输出权重分离）；数据集/模型/加载器/评测器的词表与序列长度两两一致（L1414-L1426）。这一长串 fail-closed 校验是「配置即合同」哲学的集中体现。

**单阶段执行入口**（[src/olmo_core/internal/vision_alignment.py:1539-1577](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L1539-L1577)）：`train()` 依次 seed → meta 设备建模型 → 建训练模块 → 建数据加载器（用训练模块的 DP 进程组）→ barrier → 建训练器并把 config 挂进 `config_saver` 回调 → `trainer.fit()`；`run()` 按子命令分发（launch / train / dry_run，dry_run 只打印配置）；`main()` 是「parse → build_config → prepare_environment → run」。注意 `parse_cli_args`（[L1443-L1450](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L1443-L1450)）**只接受 `launch|train|dry_run` 三个子命令**——比通用内部脚本的七个子命令窄（u9-l2）。

#### 4.1.4 代码实践

**实践目标**：不看文档、直接从代码读出三阶段的默认策略，并与用户指南对账。

**操作步骤**：

1. 在已 `pip install -e '.[all]'` 的环境里运行（示例代码，非项目自带脚本）：

   ```python
   from olmo_core.internal.vision_alignment import _PHASES, AlignmentPhase
   for phase in AlignmentPhase:
       p = _PHASES[phase]
       print(phase, "steps=", p.steps, "freeze=", p.freeze_params)
       print("  lr(conn/vision/lm)=", p.connector_lr, p.vision_lr, p.lm_lr,
             "warmup=", (p.connector_warmup, p.vision_warmup, p.lm_warmup))
   ```

2. 对照 [docs/source/guides/vision_alignment.md:17-37](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/docs/source/guides/vision_alignment.md#L17-L37) 的两张表（可训练组件表与学习率表），逐行核对。
3. 观察 bridge 与 joint 的 `freeze_params` 差异，并解释为什么 bridge 冻结清单以 `vision.*` 开头、而 joint 只剩一个键。

**需要观察的现象**：程序输出与指南表格完全一致；joint 的 freeze 元组只有 `("lm.lm_head.w_out.weight",)`。

**预期结果**：三个阶段的 steps 为 500/2000/1500；bridge 的 `vision_lr=lm_lr=0.0`（冻结组件学习率为零）、joint 三者全为正；`connector_decay_steps` 只有 bridge 非 `None`（250）。

该实践只做纯导入与打印，不需要任何数据或 GPU；若环境中未安装 olmo_core，则标注**待本地验证**。

#### 4.1.5 小练习与答案

**练习 1**：为什么 bridge 阶段要冻结 `lm.embedding_norm.*` 和 `lm.blocks.*`，但图像 token 的 embedding 行却要训练（`train_embedding_rows`）？这两者不矛盾吗？

**答案**：不矛盾。`freeze_params` 与 `train_embedding_rows` 是两层互补的机制（u11-l1 讲过它们的实现层）：`freeze_params` 用 fnmatch 冻结**模块级**参数（整个 embedding 矩阵也在此列）；`train_embedding_rows` 是 OLMoDDP 训练模块提供的**行级例外**——从被冻结的 embedding 矩阵里挑出 6 个图像 token 行参与训练。桥接阶段连接器输出的图像特征要投影进 LM 的输入空间，对应的「入口行」必须可训练，但其余 10 万多个文本 token 行必须原封不动，所以用行级训练而不是解冻整个矩阵。这也解释了 `_validate_config` 为什么强制 untied embeddings：输出侧（lm_head）的行不能跟着动。

**练习 2**：把 `--recipe.steps=1000` 传给 bridge 阶段，连接器调度的 warmup 和衰减 horizon 分别是多少？

**答案**：warmup 仍取阶段默认 100（`steps` 的文档字符串明确「Warmups and the final learning-rate fraction keep the phase defaults」）；horizon 按比例缩放为 \( \operatorname{round}(250 \times 1000/500) = 500 \)（[src/olmo_core/internal/vision_alignment.py:619-621](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L619-L621)）。LM/视觉组无此特殊逻辑，`t_max` 直接用 1000。

**练习 3**：为什么 joint 阶段的每个全局更新是 16 条文本 + 112 条视觉序列，而不是简单地把文本和视觉序列混在一个池子里采样？

**答案**：因为 joint 的目标是**组内均值损失的加权和**（0.35/0.65），而不是全批 token 均值。若两种模态混在一个池中自由采样，每次更新的有效文本/视觉 token 比例会随数据源序列长度波动，0.35/0.65 的目标权重就无从谈起。`group_sequence_quotas` 把配额钉死（和恰为全局 128 条序列），`loss_group_weights` 再对两组各自的全局均值损失加权——指南 [docs/source/guides/vision_alignment.md:39-41](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/docs/source/guides/vision_alignment.md#L39-L41) 强调它「not a per-token or gradient-norm split」。

### 4.2 MULTIMODAL_OVERRIDES：「只改差异」的配方组织方式

#### 4.2.1 概念说明

对齐训练的模型来自**文本团队**的 mid-training checkpoint，最自然的做法是直接继承文本 run 的全部训练设置——优化器超参（betas、eps、weight_decay、`sigma_factor`、compile）、训练模块设置（z-loss、`compile_model`、DP/EP 配置、优化器状态重置策略）、trainer 的簿记节奏与监控回调、loader 的 worker 数、launch 的镜像与资源——然后只改多模态必须改的部分。`--recipe.text_config=/path/to/config.json` 就是这个继承的开关。

问题在于：继承面这么大，**如何让「到底改了什么」保持可见、可审计**？这个仓库的答案是 `MULTIMODAL_OVERRIDES`——一张「键为 fnmatch 模式、值为英文说明」的字典，位于 [src/olmo_core/internal/vision_alignment.py:90-160](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L90-L160)。它的键是对**展平后的 `ExperimentConfig` 字典**（文本 LM 嵌在 `model.lm` 位置）的 fnmatch 模式，值是这段差异「是什么、为什么改」的一句话说明。比如：

```python
"train_module.optim.lr": "phase learning rate",
"train_module.optim.clip_grad_norm_by_scheduler_group": (
    "connector and vision gradients are on different scales"
),
"model.lm.block*.routed_experts_router.lb_loss_weight": (
    "router load balancing off while the LM is frozen (bridge, perception, ...); "
    "joint restores the pretrained coefficients"
),
```

这张表有三重身份：**文档**（每个差异自带理由）、**合同**（表外的一切都必须逐字继承）、**被测试保护的数据**（两个单测断言它精确）。这是「documentation as data」的设计——文档错了测试会红。

#### 4.2.2 核心流程

继承发生在 `build_config()` 内部的各个 `_build_*` 函数里，统一模式是「`text` 不为 `None` 时从文本配置抄，否则用 legacy 默认」：

```text
_load_text_config(path)            # 读 JSON；若顶层无 "model" 则解包 "config" 包装层
  └─ text: dict                    # 必须含 model / train_module / trainer 三节

_build_model(text=...)             # LM 用 text["model"]（并校验与预训练 checkpoint 匹配）
_build_train_module(text=...)       # optim_settings 从 text["train_module"]["optim"] 逐字段抄
_build_trainer(text=...)           # 簿记从 text["trainer"] 抄；监控回调除四个被替换者外全部继承
_build_launch(text=...)            # 镜像、安装步骤、GPU 数、共享内存、优先级、Weka 挂载、环境变量
  └─ 最终 config = VisionAlignmentExperimentConfig(...).merge(cli.overrides)
  └─ _validate_config(...)
```

精确性由两个测试机器保证（fixture 是 [src/test/internal/conftest.py:30-151](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/internal/conftest.py#L30-L151) 里用 tmp_path 伪造的微型 OLMoDDP LM，加上仓库自带的文本配置样例 `src/test/fixtures/olmo35_text_midtraining_config.json`）：

1. **无漏**（uncovered）：把文本配置与对齐配置都展平成「键 → JSON 字符串」（文本 LM 对齐到 `model.lm` 前缀下），求值不同的键集合，断言每个差异键都被 `MULTIMODAL_OVERRIDES` 的某个模式覆盖（fnmatch 或前缀匹配）——[src/test/internal/vision_alignment_olmo35_test.py:105-119](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/internal/vision_alignment_olmo35_test.py#L105-L119)。
2. **无多**（stale）：三阶段全部跑完后合并所有差异键，断言表里**每个**模式至少解释一个真实差异——防止表里留着已经不再发生的「差异」误导读者——[src/test/internal/vision_alignment_olmo35_phases_test.py:126-134](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/internal/vision_alignment_olmo35_phases_test.py#L126-L134)。

#### 4.2.3 源码精读

**文本配置的加载与形状**（[src/olmo_core/internal/vision_alignment.py:428-438](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L428-L438)）：`_load_text_config` 接受两种文件——trainer 存进 checkpoint 的 `config.json`，或外层包了一层 `"config"` 键的 dry_run dump；缺 `model`/`train_module`/`trainer` 任一节直接报配置错误。

**优化器继承**（[src/olmo_core/internal/vision_alignment.py:632-655](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L632-L655)）：`optim_settings` 白名单式逐字段抄录（`betas`/`eps`/`weight_decay`/`compile`/`sigma_factor`/`max_grad_norm`/`use_distributed`/`check_nan_inf_grad`/`rolling_interval_length`/`reset_optimizer_moments_on_load`），betas 从 JSON list 转回 tuple；注意**不抄 `lr`**——学习率是阶段策略（表内 `train_module.optim.lr`）。对照无 `text_config` 时的 legacy 默认（[L677-L700](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L677-L700)）：EP8、`eps=1e-6`、`sigma_factor=12`、z-loss `1e-4`——与指南 [docs/source/guides/vision_alignment.md:70-72](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/docs/source/guides/vision_alignment.md#L70-L72) 的描述一致。

**trainer 继承**（[src/olmo_core/internal/vision_alignment.py:1049-L1079](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L1049-L1079)）：簿记五元组（checkpointer 相关、`metrics_collect_interval`、`cancel_check_interval`、`async_bookkeeping`、`bookkeeping_soft_timeout`、`save_overwrite`）从文本 trainer 抄；监控回调按名字继承但**排除四个**（`checkpointer`/`wandb`/`slack_notifier`/`beaker`）——它们分别被 `MultimodalCheckpointerCallback`（阶段保留策略）、`MultimodalWandBCallback`（新项目 vision-alignment、auto_resume）、删除 notifier、`MultimodalBeakerCallback` 替换。若文本配置里有 `CheckpointerCallback`，其全部 init 字段被抄进多模态子类后，仅覆盖三个节奏字段：`save_interval=500`、`ephemeral_save_interval=50`、`max_checkpoints=3 if joint else 2`（[L1074-L1079](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L1074-L1079)）——对应表内 `trainer.callbacks.checkpointer.*` 的三个短阶段条目。

**launch 继承**（[src/olmo_core/internal/vision_alignment.py:1183-1210](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L1183-L1210)）：镜像、`post_setup`、GPU 数、共享内存、优先级、GCS 凭证、Weka 桶全部从文本 launch 抄；唯独 `PYTHONPATH` 不抄（注释说明：对齐脚本的源码布局不同，从克隆树导入，故固定为 `/gantry-runtime/src`，L1220-L1226）。无文本 launch 时用 `olmo-ddp` preset 的 legacy 默认（两节点八卡、urgent、32GiB 共享内存）。

**一条表项的完整旅程**（以 `train_module.rank_microbatch_size` 为例）：表项说「4 x seq (joint 2 x seq): vision tower cost per sequence」——代码依据在 [src/olmo_core/internal/vision_alignment.py:701-702](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L701-L702)：`rank_microbatch_size=policy.microbatch_instances * sequence_length`（joint 的 microbatch_instances=2，其余为 4）。视觉塔对每张图做 multi-crop 前向，显存开销远大于纯文本，所以每卡微批序列数减半。

**继承的实证**（[src/test/internal/vision_alignment_olmo35_test.py:122-152](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/internal/vision_alignment_olmo35_test.py#L122-L152)）：`test_hero_bridge_inherits_text_side_settings` 逐项断言从 fixture 文本配置抄来的值（`eps=1e-8`、`sigma_factor=6`、`weight_decay=0.1`、z-loss `1e-5`、`metrics_collect_interval=10`……），同时断言 `slack_notifier` 不在、`profiler` 在、checkpointer 节奏被覆盖为 500/50——这就是这张表「不漏不多」的可执行文档。

#### 4.2.4 代码实践

**实践目标**：把 `MULTIMODAL_OVERRIDES` 从「一张英文表」变成你能复述的「改动清单」，并亲眼看到测试如何保证它精确。

**操作步骤**：

1. 通读 [src/olmo_core/internal/vision_alignment.py:90-160](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L90-L160)，按前缀把约 50 个键分成六组，手写一张中文清单：
   - 顶层（`_CLASS_`、`run_name`、`recipe`、`pretraining_checkpoint`、`init_seed`、`launch`）；
   - 模型（`model._CLASS_`、`vision`、`connector`、`image_patch_token_id`、`vit_layers`、两条 `model.lm.block*.*`）；
   - 训练模块（microbatch、冻结策略、激活检查点、`response_logits_only`、诊断间隔、损失分组、逐源损失目标、调度器）；
   - 优化器（`_CLASS_`、lr、分组覆盖、`foreach_chunk_size`、非有限梯度跳步、逐组裁剪）；
   - 训练器（save_folder、work_dir、三个 load_* 交接策略、max_duration、五类回调替换与新增）；
   - 数据（`dataset`、`data_loader`）。
2. 本地运行精确性测试（CPU 即可，fixture 全在 tmp_path 与仓库内）：

   ```bash
   pytest -q src/test/internal/vision_alignment_olmo35_test.py \
     src/test/internal/vision_alignment_olmo35_phases_test.py
   ```

3. 做一次「破坏性实验」：临时在本地把 [L124-L125](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L124-L125) 的 `loss_group_weights` 一行注释掉再跑测试，观察 `test_all_hero_phases_differ_from_the_text_config_only_by_the_override_table` 报出的 uncovered 键（提示：会在 bridge/joint 报 `train_module.loss_group_weights` 与相关键）。**看完务必还原，不要提交这次修改。**

**需要观察的现象**：步骤 2 全绿；步骤 3 出现形如 `joint: differences not in MULTIMODAL_OVERRIDES: ['train_module.loss_group_weights']` 的断言失败。

**预期结果**：证明这张表是「活文档」——代码改了表不改，测试立刻红。

#### 4.2.5 小练习与答案

**练习 1**：为什么 `train_module.optim.betas` **不在**表里，而 `train_module.optim.lr` 在？

**答案**：betas 属于「文本侧训练设置」，对齐阶段逐字继承（`_build_train_module` 的白名单里有它），两边配置相等，展平对比后不构成差异，所以进表反而会违反 stale 断言；lr 是阶段策略（bridge 连接器 `2e-4`、joint LM `1e-6`……），每个阶段都和文本 run 不同，必须进表。表只收录「真实差异」。

**练习 2**：`trainer.callbacks.slack_notifier` 的表值是「text run's notifier is not carried」——注意它说的是**删除**而非替换。删除也算「差异」吗？测试怎么覆盖「一边有一边没有」的键？

**答案**：算。展平比较（[src/test/internal/vision_alignment_olmo35_test.py:55-76](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/internal/vision_alignment_olmo35_test.py#L55-L76)）对「只在一边存在的键」也成立：取两边键的并集，一边 `dict.get` 得 `None`、另一边是 JSON 值，必然不等。所以「删掉一个回调」同样必须登记进表，否则 uncovered 断言失败。

**练习 3**：假设你在代码里给 `_build_trainer` 新增了一行：把文本 run 的 `metrics_collect_interval` 乘以 2。会发生什么？

**答案**：`metrics_collect_interval` 不在 `MULTIMODAL_OVERRIDES` 表里，两边配置展平后该键不等 → `uncovered` 断言失败，测试红。正确做法是二选一：要么别改（继承），要么改的同时在表里加 `"trainer.metrics_collect_interval": "..."` 条目并给出理由——这正是这张表的设计意图：**任何对继承面 的偏离都必须显式登记**。

### 4.3 阶段 handoff：同一分配内的多阶段控制器

#### 4.3.1 概念说明

三个阶段如果当作三个独立的 Beaker 任务手工提交，会有三个问题：排队等待重复发生（两节点的分配可能要等很久）；阶段间交接靠人拷贝 checkpoint 路径，容易出错；某一阶段失败后重启，无法自动跳过已完成的阶段。`vision_alignment_pipeline.py` 的解法是**在一个分配内跑一个 Python 控制器**：它自己不做训练，而是按顺序为每个阶段**拉起一个全新的 torchrun 子进程**，等待其结束，校验其 endpoint，再拉起下一阶段。指南的描述（[docs/source/guides/vision_alignment.md:9-11](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/docs/source/guides/vision_alignment.md#L9-L11)）：「Each phase uses a fresh distributed process and its own config, optimizer and output folder.」

「fresh distributed process」是关键词：每个阶段的进程组、优化器状态、数据流都是干净的——阶段交接**只传模型权重**，不传动量、不传步数、不传 loader 光标。这既是工程选择（三阶段的目标函数与冻结策略完全不同，旧动量是有害噪声），也被 `_endpoint` 强制为不变式（见下）。

完整的 handoff 图：

```text
预训练 checkpoint（文本 LM）
   │  bridge：InitializeMultimodalModelCallback 引导
   │  （LM 权重 + SigLIP 视觉塔 + 全新连接器/图像 token 行）
   ▼
[bridge] 训练连接器 + 6 个图像 token 行，500 步
   │  endpoint: <output_root>/<run>-bridge/step500   ← stage_complete.json 标记
   │  handoff：recipe.parent_checkpoint=…step500，只加载模型权重
   ▼
[perception] +视觉塔，2,000 步
   │  endpoint: <output_root>/<run>-perception/step2000
   ▼
[joint] +LM 本体（输出投影冻结），1,500 步，0.35/0.65 损失分组 + 文本回放
   │  endpoint: <output_root>/<run>-joint/step1500
   ├──→ 初始化混合（文本/视觉）midtraining
   └──→ export_multimodal_olmoddp.py → model.safetensors（评测用，见 4.4）
```

#### 4.3.2 核心流程

控制器 `main()`（[src/olmo_core/internal/vision_alignment_pipeline.py:249-291](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment_pipeline.py#L249-L291)）先分流：

```text
_selected_phase(cli) != "all"？
  ├─ 是（显式 --recipe.phase=X）：
  │    build_config → prepare_environment
  │    若 train 且子进程环境变量 OLMO_ALIGNMENT_PIPELINE_STAGE=1 → _train_stage(config)（worker 模式）
  │    否则 run(cli.cmd, config)（单阶段 launch/dry_run/train 走 4.1 的入口）
  └─ 否（全阶段模式）：
       仅接受 launch|train|dry_run；拒绝 --trainer.save_folder / --recipe.parent_checkpoint /
         --recipe / --trainer 整段覆盖（输出与父 checkpoint 由控制器分配）
       prepare_cli_environment()                      # 注意：不建进程组
       bridge = build_config(_stage_cli(cli, "bridge", None))   # run_name 加后缀 "-bridge"
       _endpoint(bridge)                                # 提前校验 endpoint 不变式
       launch：bridge.launch.cmd = cli.remote_cmd；launch.torchrun = False；launch()
       dry_run：run(dry_run, bridge) + 打印提示「后续阶段配置由已完成父 checkpoint 解析」
       train（分配内）：_run_pipeline(cli, bridge)
```

worker 侧 `_train_stage`（[L134-L166](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment_pipeline.py#L134-L166)）：

```text
checkpoint = _endpoint(config)          # <save_folder>/step<N>，N = max_duration
completion = _completion(config, checkpoint)   # 五元组 {phase, step, checkpoint,
                                               #  parent_checkpoint, pretraining_checkpoint}
若 _finalized(checkpoint)：              # 已有完整终态 checkpoint（含优化器状态）？
    ├─ 缺 config.json？先 keep_resumed_tokenizer_split(config) 再快照待补写
    ├─ _validate_endpoint(...)           # 阶段/步数/祖链 必须匹配
    └─ 关闭 checkpointer、关 eval_on_startup   # 只为补跑收尾评测，不重写模型状态
trainer = train(config)                  # 全量训练/续训（续训恢复完整状态）
若 canceled 或 global_step != N：RuntimeError   # 必须恰好到达 horizon
若非 _finalized(checkpoint)：RuntimeError
（补写缺失的 config.json，仅 rank0）
_validate_endpoint → barrier → rank0 写 stage_complete.json（覆写式）→ barrier
```

控制器侧 `_run_pipeline`（[L228-L246](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment_pipeline.py#L228-L246)）：

```text
若 "RANK" in os.environ：报错——控制器必须用 python 跑，不能套 torchrun
parent = None
for index, phase in (bridge, perception, joint):
    stage_cli = _stage_cli(cli, phase, parent)      # 剥掉旧 --recipe.phase、注入新 phase 与 parent
    config = build_config(stage_cli)                # perception/joint 在此解析（bridge 复用）
    checkpoint = _endpoint(config)
    若 _stage_complete(config, checkpoint)：跳过（日志 "Skipping completed …"）
    否则：_run_command(_torchrun_command(stage_cli, index))；再校验 _stage_complete，否则抛错
    parent = checkpoint                             # 下一阶段的父
```

三个关键不变式（`_endpoint`，[L58-L71](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment_pipeline.py#L58-L71)）：

1. 时长必须是**正的 step 数**——endpoint 的目录名 `<save_folder>/step<N>` 依赖一个确定的最终权重路径，tokens/epochs 无法命名；
2. 必须**开** checkpoint 保存与加载（`load_strategy != never`）——没有终态 checkpoint 就没有交接物；
3. 非 bridge 阶段必须 `load_optim_state is False` 且 `load_trainer_state is False`——**阶段交接只载模型权重**。

完成判定 `_stage_complete`（[L122-L131](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment_pipeline.py#L122-L131)）是四重合取：`stage_complete.json` 存在且内容**逐键相等**于 `_completion` 的期望五元组；checkpoint `_finalized`（三个文件齐全：[L74-L83](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment_pipeline.py#L74-L83) 检查 `.metadata.json` 标记、`model_and_optim/.metadata`、`train/rank0.pt`——注意 model-only checkpoint 不算，因为它无法续训当前阶段）；`_validate_endpoint` 通过（config.json 的阶段/父/祖链/时长匹配 + `train/rank0.pt` 里 `global_step == max_steps == N`，[L96-L119](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment_pipeline.py#L96-L119)）。

torchrun 子进程的构造（[L169-L196](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment_pipeline.py#L169-L196)）：从 Beaker 分配的环境变量读节点数/本节点 rank/GPU 数/leader 主机名；**每阶段一个独立 rendezvous 端口**（`MASTER_PORT + index`）与 `rdzv-id`（`BEAKER_EXPERIMENT_ID-{index}`），保证三个阶段各自干净握手、互不串扰；最终命令就是「同一脚本 + `train` 子命令 + 阶段化后的 overrides」。信号转发（[L199-L225](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment_pipeline.py#L199-L225)）：`start_new_session=True` 让子进程独立成进程组，SIGTERM/SIGINT 到达时用 `os.killpg` 转发给整组，控制器再以 `SystemExit(128+signum)` 退出——被抢占时阶段可被干净地重启，而已完成的阶段靠 `stage_complete.json` 跳过。

#### 4.3.3 源码精读

**阶段 CLI 的构造**（[src/olmo_core/internal/vision_alignment_pipeline.py:50-55](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment_pipeline.py#L50-L55)）：`_stage_cli` 剥掉所有 `--recipe.phase=` 覆盖、追加本次阶段与父 checkpoint，run_name 变为 `<run>-<phase>`——所以指南说全阶段模式产出 `align-bridge`、`align-perception`、`align-joint` 三个输出目录（[docs/source/guides/vision_alignment.md:132-136](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/docs/source/guides/vision_alignment.md#L132-L136)）。`_selected_phase`（[L40-L47](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment_pipeline.py#L40-L47)）取**最后一个** `--recipe.phase=` 覆盖（与 dotlist 覆盖的「后者胜」语义一致）。

**handoff 策略的配置侧**（[src/olmo_core/internal/vision_alignment.py:1080-1089](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L1080-L1089)）：`_build_trainer` 里四行就是「fresh vs 接力」的分野——`load_path=recipe.parent_checkpoint`；`load_strategy = if_available if fresh else always`；`load_optim_state/load_trainer_state = None if fresh else False`。fresh（无父）时不在 trainer 层加载任何东西，模型初始化交给 `InitializeMultimodalModelCallback`（[L1123-L1134](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L1123-L1134)，引导三段式，见 u11-l2）；有父时 trainer 强制从父 checkpoint 恰好加载模型权重。配套地，`_resolve_parent` 对父的阶段顺序做白名单校验（perception 的父必须是 bridge，joint 的父是 bridge 或 perception，[L509-L516](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L509-L516)）。

**handoff 策略的测试侧**（[src/test/internal/vision_alignment_handoffs_test.py:28-60](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/internal/vision_alignment_handoffs_test.py#L28-L60)）：`test_all_phases_roundtrip_and_checkpoint_handoff` 先后 build 三个阶段并互相 save/reload，断言：bridge 有 `initialize_multimodal` 回调且 `load_optim_state is None`；perception/joint **没有**初始化回调、`load_path == 父路径`、`load_strategy == always`、`load_optim_state is False`、`load_trainer_state is False`；三阶段的配置经 JSON 往返后仍相等、`pretraining_checkpoint` 祖链保真。

**续训语义**（指南 [docs/source/guides/vision_alignment.md:156-159](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/docs/source/guides/vision_alignment.md#L156-L159)）：「A phase transition loads model weights and resets optimizer, loader and trainer state. Resuming in the same phase's existing output folder restores full state.」——即 **load_path（父）→ 只载权重**与**save_folder（自己）→ 全量续训**是两条正交路径，这正是 u6-l4 讲过的 LoadStrategy 双语义在多阶段场景的用法。`keep_resumed_tokenizer_split`（[src/olmo_core/internal/vision_alignment.py:1495-1536](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/internal/vision_alignment.py#L1495-L1536)）则保证旧 run 续训时用**当年**的分词器切分（u10-l10 讲过 `tokenizer_json_split` 陷阱），连配套的损失校准表也一并从 checkpoint 恢复（`_restore_earlier_split_calibration`）。

**入口脚本**（[src/scripts/train/Vision-Align.py:1-9](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/train/Vision-Align.py#L1-L9)）：九行——docstring 指向指南、`from olmo_core.internal.vision_alignment_pipeline import main`、`if __name__ == "__main__": main()`。所有阶段逻辑都在库里，脚本只是壳；这也让远端克隆树（`PYTHONPATH=/gantry-runtime/src`）以同一路径导入成为可能。

#### 4.3.4 代码实践

**实践目标**：亲眼看流水线控制器在「跳过已完成阶段」「阶段失败即停」「恰好到达 horizon 才算完成」上的行为——全部本地可跑，无需 GPU 与数据。

**操作步骤**：

```bash
# 1) endpoint 与 handoff 不变式（约 15 个用例，参数化覆盖 tokens/epochs、model-only 违规等）
pytest -v src/test/internal/vision_alignment_pipeline_test.py -k "endpoint"

# 2) 完成标记的严格性（stage_complete.json 逐键比对、缺文件不算完成）
pytest -v src/test/internal/vision_alignment_pipeline_test.py -k "stage_complete"

# 3) 控制器的三阶段循环：顺序、精确的父 endpoint、跳过已完成、失败即停
pytest -v src/test/internal/vision_alignment_pipeline_test.py -k "pipeline"

# 4) handoff 策略（配置侧）：bridge 有初始化回调、后续阶段只载权重
pytest -q src/test/internal/vision_alignment_handoffs_test.py
```

**需要观察的现象**：

- 步骤 1 中 `test_endpoint_requires_model_only_stage_handoffs` 对 perception/joint 的 `load_optim_state=True/None` 各参数组合都报 "handoffs must load only model weights"；
- 步骤 2 中 `test_stage_complete_requires_success_marker` 证明「有完整 checkpoint 但没写 stage_complete.json」不算完成——**一个 checkpoint 本身不构成阶段完成**（指南 [docs/source/guides/vision_alignment.md:140-141](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/docs/source/guides/vision_alignment.md#L140-L141) 也强调这一点：完成还要求收尾评测成功）；
- 步骤 3 中 `test_pipeline_trains_all_stages_in_order_with_exact_parent_endpoints` 断言三个 torchrun 命令按 bridge→perception→joint 顺序发出、且后续阶段的 `--recipe.parent_checkpoint` 恰是前一阶段的 `<save_folder>/step<N>`。

**预期结果**：全部通过。如果哪一步红了，先检查环境里 olmo_core 是否可编辑安装（这些测试只依赖 torch 与核心包）。

#### 4.3.5 小练习与答案

**练习 1**：为什么 `_endpoint` 拒绝 `Duration.tokens(...)` 与 `Duration.epochs(...)`？

**答案**：endpoint 的定义是「阶段步数预算对应的**确定**checkpoint 路径」`<save_folder>/step<N>`。tokens/epochs 计量下，训练结束时的实际步数依赖数据（每个 step 消耗的 token 数或一个 epoch 的步数都不是编译期常量），无法预先命名最终 checkpoint 目录，也无法在 `stage_complete.json` 里写下「step」这一完成判据。此外 `_validate_endpoint` 要求 `train/rank0.pt` 里 `global_step == max_steps == N`，这套判定只在 step 计量下有确定语义。

**练习 2**：阶段失败被抢占重启后，为什么不会把已完成的阶段再跑一遍？

**答案**：控制器重启后从 bridge 开始重新循环，但对每个阶段先调 `_stage_complete`：只要 `stage_complete.json` 存在且五元组精确匹配、checkpoint 三件套齐全、`global_step` 恰为 horizon，就记日志跳过（`_run_pipeline` 的 `Skipping completed alignment phase` 分支）。而**未完成**的阶段在自己的 save_folder 里有全量 checkpoint（含优化器与 loader 状态），`train()` 会以 LoadStrategy.always 恢复完整状态续跑——「跳过完成阶段 + 全量续训活动阶段」两条路径合起来就是可抢占的断点续训。对应的测试是 `test_pipeline_skips_completed_stages_without_starting_workers`（[src/test/internal/vision_alignment_pipeline_test.py:597-607](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/internal/vision_alignment_pipeline_test.py#L597-L607)）。

**练习 3**：`_train_stage` 在发现终态 checkpoint 已经 `_finalized` 时，为什么把 `checkpointer.enabled` 与 `eval_on_startup` 关掉，却保留 `eval_on_finish`？

**答案**：这是一个只差「收尾评测」的终态 checkpoint（例如评测没跑完作业就被杀）。此时模型权重已到位，重训只会浪费；所以关闭 checkpointer（**绝不重写**模型状态——`test_train_stage_recovers_final_checkpoint_without_rewriting_model_state` 用「前后目录逐字节相等」锁死了这一点）、关闭开机评测（防止重复评测），但保留 finish 评测让该阶段走完「训练 + 收尾评测都成功」的完成定义，随后才写 `stage_complete.json`。如果模型状态不完整，`_validate_endpoint` 会在进入 `train()` 之前就拒绝，绝不会用部分状态「续」出一个假完成。

### 4.4 OLMoDDP 导出：export_multimodal_olmoddp.py

#### 4.4.1 概念说明

训练完成后，checkpoint 是 OLMoDDP 融合路径的**私有布局**（u10-l9/u11-l1）：`MultimodalOLMoDDPTrainModule` 保存的 checkpoint 里根本没有 `model.*` 键——可训练参数只以优化器的扁平 FP32 主参数存在（`module.<name>.main`），冻结参数在 `frozen_model.<name>` 下，持久 buffer 在 `model_buffer.<name>` 下。这种布局对续训最友好，但对**评测与分发**不友好：下游工具（olmo-eval 的 `olmo_core_vlm` provider）想看到一个普通的、可直接 `load_state_dict` 的模型。导出脚本做的就是这层「布局翻译」：把三种前缀的键合并回模型的原始键名，写出**单一** `model.safetensors` 与一份 `olmo_core_config.json`（checkpoint `config.json` 的副本）。

两个贯穿始终的精度决策：

1. **默认 dtype 是 bfloat16**——正是 OLMoDDP 训练模块跑前向的 dtype，所以导出物「holds exactly the weights the training forward used」（脚本 docstring，[src/scripts/export_multimodal_olmoddp.py:13-15](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/export_multimodal_olmoddp.py#L13-L15)）。
2. **KDA 衰减参数豁免**——`A_log`/`dt_bias` 在训练中就是 FP32（BF16 半 ULP 大于退火期步长、会把小学习率更新永久卡死，见 u10-l9），导出时经 `fp32_decay_parameters()` 识别后**依旧保持 FP32**，请求什么 dtype 都不改它们。这是「训练—导出」精度闭环的最后一段。

#### 4.4.2 核心流程

```text
python export_multimodal_olmoddp.py CHECKPOINT_STEP_DIR OUTPUT_DIR [--dtype …] [--verify] [--overwrite]
  ├─ 读 step_dir/config.json；从 model_and_optim/ 的 DCP metadata 取全部键集合
  ├─ 在 meta 设备上按 config 重建 MultimodalLM（注意力 backend 一律改成 torch——backend 无权重，
  │   flash_4 等只在特定平台可建）
  ├─ keep_fp32 = fp32_names(model)         # fp32_decay_parameters() 命中的参数名
  ├─ 对模型 state_dict 的每个键 name：
  │     key = checkpoint_key(name, keys)   # 按候选顺序找到**恰好一个**命中：
  │     "frozen_model.<name>" → "module.<name>.main" → "<name>.main" → "model.<name>" → "model_buffer.<name>"
  │     .main（扁平缓冲）→ tensor.view(shape) 还原形状；其余要求形状精确相等
  │     dtype = float32 if name in keep_fp32 else 请求 dtype
  ├─ （可选 --verify）用训练模块自己的 eval-only 加载器把 checkpoint 载入 CPU 模型，
  │     逐张量 torch.equal 比对
  └─ 原子写出：先写 model.safetensors.tmp，复制 config.json → olmo_core_config.json，
       最后 rename 成 model.safetensors（「完整导出 = 目录里恰有 model.safetensors」）
```

#### 4.4.3 源码精读

**键解析的五候选规则**（[src/scripts/export_multimodal_olmoddp.py:44-63](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/export_multimodal_olmoddp.py#L44-L63)）：`checkpoint_key` 按固定顺序探测五个前缀，命中**必须恰好一个**——零命中或多个命中都抛 `KeyError`。fail-closed 的理由：一个参数名如果同时能从 `frozen_model.` 和 `module.…main` 读到，说明冻结快照与优化器主参数的分工被破坏（u11-l1 的 `_frozen_model_param_state_dict` 钩子就是保证可训练参数不落 `frozen_model.` 的机制），静默取其中一个会让导出物不可信。

**FP32 名单的复用**（[src/scripts/export_multimodal_olmoddp.py:90-93](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/export_multimodal_olmoddp.py#L90-L93)）：`fp32_names` 不是自己维护一份列表，而是直接调用训练侧的 `fp32_decay_parameters(model)`（[src/olmo_core/nn/ddp/model.py:79-89](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/ddp/model.py#L79-L89)），用 `id()` 匹配把参数对象换回参数名。这样训练、HF 导出（u10-l5）与多模态导出共享**同一份豁免名单**——名单将来若扩员，三处同步生效。

**状态还原与 dtype 决策**（[src/scripts/export_multimodal_olmoddp.py:96-129](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/export_multimodal_olmoddp.py#L96-L129)）：`.main` 键存的是优化器扁平缓冲，用 `view(shapes[name])` 无拷贝还原成参数原形（扁平回写缓冲按（进程组, dtype）分桶的布局天然与原形状兼容，u10-l9）；其余键（frozen/buffer）要求形状精确相等，否则报错。L128 一行完成 dtype 三态：`tensor.to(torch.float32 if name in keep_fp32 else dtype).contiguous()`。日志同时统计「多少个张量来自优化器主参数、多少个来自冻结参数」（L114-L120），导出时能直观看到该阶段冻结面的规模——joint 产物里绝大多数 LM 参数都走过 `.main`，而 bridge 产物里 `frozen_model.` 占大头。

**verify 的参照法**（[src/scripts/export_multimodal_olmoddp.py:132-177](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/export_multimodal_olmoddp.py#L132-L177)）：这是 u10-l6 讲过的「对拍/参照法」的又一次应用——参照不是手写的第二套导出逻辑，而是**训练模块自己的加载路径**：`object.__new__(MultimodalOLMoDDPTrainModule)` 绕过构造器，只挂上 `model_parts` 与 `expand_shared_qk_norm_on_load=False`，然后调用模块私有的 `_load_model_state_dict_direct` 做真正的 DCP 加载（这套键解析逻辑与训练续训用的完全相同，所以 verify 校验的是「导出物 == 训练自己会载入的东西」）。注释还点出一个细节：该加载器只载参数，持久 buffer（路由器的 `score_bias`）要照训练模块的做法单独补一遍（L158-L169），再逐张量 `torch.equal` **比特级**比对（L174-L176）。

**原子写出**（[src/scripts/export_multimodal_olmoddp.py:186-205](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/export_multimodal_olmoddp.py#L186-L205)）：`--overwrite` 缺省拒绝覆盖既有导出；先写 `model.safetensors.tmp`，`shutil.copyfile` 复制配置，**最后才 rename**——与 u6-l4 Checkpointer 的「临时目录＋原子替换」同款哲学：导出物要么完整、要么不存在，下游的「目录里恰有 model.safetensors」就是完成判据。

#### 4.4.4 代码实践

**实践目标**：不跑脚本，纯靠读源码推导「一个参数在 checkpoint 里住在哪」，并解释导出脚本如何把它找回来。

**操作步骤**：

1. 打开 [src/scripts/export_multimodal_olmoddp.py:5-11](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/export_multimodal_olmoddp.py#L5-L11) 的 docstring，记住三种前缀的语义。
2. 对照阶段冻结策略（4.1 的 `_PHASES`）做推导练习，写下表中每个参数在 **bridge 产物**与 **joint 产物**中的前缀：

   | 模型参数 | bridge checkpoint 里的键 | joint checkpoint 里的键 |
   | --- | --- | --- |
   | `connector.*`（可训练） | ？ | ？ |
   | `lm.blocks.*.attention.*` | ？ | ？ |
   | `lm.lm_head.w_out.weight` | ？ | ？ |
   | `vision.*` | ？ | ？ |

3. 用 `checkpoint_key` 的候选顺序验证你的答案：可训练参数应命中 `module.<name>.main`，冻结参数命中 `frozen_model.<name>`，路由 buffer 命中 `model_buffer.<name>`。
4. （可选，需一个真实的多模态 OLMoDDP checkpoint）运行：

   ```bash
   python src/scripts/export_multimodal_olmoddp.py /path/to/align-joint/step1500 /path/to/export --verify
   ```

   并观察日志里「N tensors (M optimizer main params, K frozen params)」的计数。

**需要观察的现象**：步骤 2 的推导应得出——`connector.*` 在两个产物里都是 `module.…main`（bridge 起就解冻）；`lm.blocks.*` 在 bridge 产物是 `frozen_model.`、在 joint 产物是 `module.…main`；`lm.lm_head.w_out.weight` 在两个产物里都是 `frozen_model.`（joint 也冻结输出投影）；`vision.*` 在 bridge 产物是 `frozen_model.`、joint 产物是 `module.…main`。

**预期结果**：与步骤 3 的候选顺序自洽；如有真实 checkpoint，步骤 4 的 verify 输出「Verified all N tensors against the train module's loader」。没有真实 checkpoint 时，步骤 4 标注**待本地验证**——脚本的 `--verify` 依赖 checkpoint 内含 `model_and_optim/` 的 DCP 分片与训练模块的加载路径，无法用假数据代替。

#### 4.4.5 小练习与答案

**练习 1**：`export_state_dict` 对 `.main` 张量用 `tensor.view(shape)`，对其他张量却要求形状精确相等。为什么一个用 view、另一个直接比对？

**答案**：`.main` 是优化器的**扁平** FP32 主参数缓冲——它把整个参数压平存储（这正是 u10-l9 讲的扁平回写缓冲布局），形状信息不在张量里、而在模型的 state_dict 骨架里，所以要用 `view` 按骨架还原（view 不拷贝数据、还要求内存布局兼容，等价于一次零成本的「重排视角」）。而 `frozen_model.*` 与 `model_buffer.*` 保存时就没有压平，形状应当与模型骨架逐维相等；若不等说明 checkpoint 与 config.json 描述的模型不配套，必须报错而不是猜测。

**练习 2**：假设给导出脚本传 `--dtype float32`，KDA 模型的 `A_log` 会变成什么 dtype？某个 bridge 产物的 LM block 权重呢？

**答案**：`A_log` 仍是 FP32——`keep_fp32` 集合与请求 dtype 无关（`fp32_decay_parameters` 是唯一判据）。bridge 产物里的 LM block 权重来自 `frozen_model.*`，按请求 dtype 转成 FP32（这次是**真的** FP32，因为冻结参数在训练中本来就是 BF16 模型参数、以原样保存，`--dtype float32` 才升上来）。换句话说：`keep_fp32` 是「无论请求什么都保持 FP32」的豁免名单，请求 dtype 只作用于名单之外的张量。

**练习 3**：为什么 `_with_torch_attention` 要把所有注意力 backend 改成 `torch`，而不用训练时的 flash_4？

**答案**：注意力 backend 不持有权重（它是可插拔的执行策略，u3-l3），换 backend 不改变 state_dict 的键与形状；但 `flash_4` 这类后端只在支持其内核的平台上才能 build（多与 GPU 内核版本绑定）。导出的模型要在任意 CPU/GPU 环境被评测工具加载，dense `torch` backend 是「runs everywhere」的最大公约数（[src/scripts/export_multimodal_olmoddp.py:66-81](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/export_multimodal_olmoddp.py#L66-L81) 的 docstring 明说这一点）。评测工具如果需要高性能推理，可以在加载后再换 backend。

## 5. 综合实践

本综合实践把四条线索串起来：**用 CLI 审配方 → 对照差异表 → 用测试验证 handoff → 理解导出物**。分两档：A 档需要 Ai2 基础设施（真实 checkpoint 与数据路径），B 档完全本地可跑。

### A 档：dry_run 审配方（需基础设施，标注待本地验证）

**实践目标**：在**不加载权重、不回放数据**的前提下审阅一份完整的三阶段计划——这正是 dry_run 的设计意图：`run()` 对 `dry_run` 只做「build 配置 → rank0 打印 → 返回」，从不调用 `train()`；`build_config` 读的只是**元数据**（预训练 checkpoint 的 `config.json`、分词器、数据源的构造参数），因此一次「审配方」的成本是秒级的，远低于把两节点 GPU 排上队列再发现配置错误。

**操作步骤**（命令取自指南 [docs/source/guides/vision_alignment.md:92-108](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/docs/source/guides/vision_alignment.md#L92-L108)）：

```bash
# 1) 全阶段 dry_run：打印 bridge 的完整配置 + 阶段计划
python src/scripts/train/Vision-Align.py dry_run align local \
  --recipe.pretraining_checkpoint=/path/to/pretraining/stepN

# 2) 单阶段 dry_run（perception，需要 bridge 的 endpoint 已存在）
python src/scripts/train/Vision-Align.py dry_run align-perception local \
  --recipe.phase=perception \
  --recipe.parent_checkpoint=/path/to/align-bridge/step500

# 3) 提交全阶段训练（一个 Beaker 任务内跑完三阶段）
python src/scripts/train/Vision-Align.py launch align ai2/holmes \
  --recipe.pretraining_checkpoint=/path/to/pretraining/stepN
```

**需要观察的现象**：步骤 1 先打印 `Alignment stages: align-bridge → align-perception → align-joint`，随后是 bridge 的完整配置树（model/dataset/data_loader/train_module/trainer/launch/recipe 七大节），最后一行提示「后续阶段配置由已完成父 checkpoint 解析」；步骤 2 打印 perception 配置，其中 `trainer.load_path` 指向 bridge 的 `step500`、`load_optim_state=false`。

**预期结果**：配置树中肉眼检查四个点——`train_module.freeze_params` 符合阶段策略；`train_module.scheduler` 里三组 `CosWithWarmup` 的 warmup/horizon 与 4.1 的表一致；`trainer.max_duration` 等于 `recipe.steps`；`train_module.optim.clip_grad_norm_by_scheduler_group=true`。

> **为什么说「不加载权重与数据」**：`train()`（真正建模型、拉数据的那条路径）只在 `train` 子命令里被调用；dry_run 走的是 `run(SubCmd.dry_run, bridge)` → 打印后即返回。配置构建读 checkpoint 的 `config.json`（元数据）、加载分词器、构造数据源 Config（指向路径而不打开数据文件）——所以它足以暴露「结构、路径、超参、校验」层面的全部错误，却不花一分 GPU 时间。
>
> **本地运行的现实约束**：默认的 `artifact_root`/`output_root` 指向 AI2 的 Weka 文件系统；校准数据（`mean_loss_weight`）依赖默认 artifact 的字节级 manifest。在没有这些路径的机器上，dry_run 会在 `_validate_config` 的校准检查处报 `OLMoConfigurationError`（要求显式给 `--dataset.mean_loss_weight.*`）。因此 A 档整体标注**待本地验证**（在 Ai2 环境外）。

### B 档：本地闭环（无需任何基础设施）

**实践目标**：完成规格要求的三件事——解释「不加载权重与数据」、列出差异表清单、说明 handoff 与续训如何被测试保护——并把每条结论落到一条可运行的命令上。

1. **阶段计划与配置**：跑 4.1.4 的 `_PHASES` 打印实践，并与指南默认值表对账；再跑：

   ```bash
   pytest -q src/test/internal/vision_alignment_test.py \
     src/test/internal/vision_alignment_bridge_test.py \
     src/test/internal/vision_alignment_perception_test.py \
     src/test/internal/vision_alignment_joint_test.py \
     src/test/internal/vision_alignment_data_test.py
   ```

   （这份清单来自指南 [docs/source/guides/vision_alignment.md:315-327](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/docs/source/guides/vision_alignment.md#L315-L327)；所有测试都靠 `alignment_recipe` fixture 在 tmp_path 里伪造微型 checkpoint 与数据源，CPU 即可跑。）

2. **差异表清单**：完成 4.2.4 的六组分类清单，然后跑两个精确性测试确认「不漏不多」：

   ```bash
   pytest -q src/test/internal/vision_alignment_olmo35_test.py \
     src/test/internal/vision_alignment_olmo35_phases_test.py
   ```

3. **handoff 与续训的保护网**：跑 4.3.4 的四组 pytest 命令，然后**用一句话回答**（答案在本讲正文中）：`stage_complete.json` 的五元组各是什么、为什么「有 checkpoint」不等于「阶段完成」、perception 的父为什么必须是 bridge 的 `step500` 而不是中途某个临时 checkpoint（提示：`_endpoint` + `_validate_endpoint` 只认 horizon）。
4. **导出**：完成 4.4.4 的前缀推导表，并解释 `--verify` 为什么用训练模块自己的加载器当参照。

## 6. 本讲小结

- **三阶段配方**：`AlignmentPhase`（bridge/perception/joint）+ `_PHASES` 默认值表实现渐进解冻——先扶起随机初始化的连接器（500 步），再对齐视觉塔（2,000 步），最后以 `1e-6` 级学习率松动 LM 本体并混入文本回放（1,500 步，0.35/0.65 损失分组，输出投影最终也冻结）；`VisionAlignmentRecipeConfig` 是「构建组件配置的输入」，`build_config()` 负责把它翻译成普通五块积木并过一长串 fail-closed 校验。
- **只改差异**：`--recipe.text_config` 让对齐阶段继承文本 mid-training 的一切（优化器、训练模块、簿记、监控回调、launch），`MULTIMODAL_OVERRIDES` 用「fnmatch 键 + 说明值」登记全部差异，并被两个单测锁定为**精确**——不漏一个差异、不留一条陈旧条目；它是一份「会被测试执行的文档」。
- **阶段 handoff**：`vision_alignment_pipeline.py` 在同一 Beaker 分配内以控制器形态顺序拉起三个全新 torchrun 子进程（每阶段独立 rendezvous 端口）；交接只传模型权重（`load_optim_state=False`/`load_trainer_state=False`），阶段完成要求「训练 + 收尾评测 + `stage_complete.json` 五元组精确匹配 + 恰好到达步数 horizon」四条件齐备；重启后跳过已完成阶段、全量续训活动阶段。
- **CLI 形态**：`Vision-Align.py` 是九行的薄壳，子命令只接受 `launch|train|dry_run`；全阶段模式禁改 `--trainer.save_folder` 与 `--recipe.parent_checkpoint`（由控制器分配），`--recipe.phase` 选单阶段；dry_run 构建的全部是元数据，专门用于把配置错误拦在排队之前。
- **导出闭环**：`export_multimodal_olmoddp.py` 把 OLMoDDP 私有布局（`module.<name>.main` 扁平 FP32 主参数 / `frozen_model.<name>` / `model_buffer.<name>`）翻译回普通模型 state_dict，默认 BF16（训练前向的真实 dtype）、KDA 衰减参数经共享的 `fp32_decay_parameters()` 名单保持 FP32，`--verify` 用训练模块自己的加载器做比特级对拍，最后以「tmp + rename」原子落盘。

## 7. 下一步学习建议

- **混合中训（mixed midtraining）**：joint checkpoint 是混合中训的初始化入口，其数据底座（Nemotron 图像源、stage-1 v3 混合）已在 u11-l3 读过 `nemotron_image.py` 与 `build_stage1_v3_sources`。建议关注仓库后续 PR（CHANGELOG 的 Unreleased 段），观察 `VisionAlignmentExperimentConfig` 的祖链字段（`recipe`/`pretraining_checkpoint`）如何被中训配方消费。
- **评测套件**：本讲的导出物服务于 `src/scripts/eval/Vision-Align.py` 的三个独立 runner（`fast-text`/`decoded`/`academic`，见 [docs/source/guides/vision_alignment.md:267-296](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/docs/source/guides/vision_alignment.md#L267-L296)）；结合 u8-l1 的评测框架阅读它如何复用 OLMES-fast 面板与「correct/shuffled/blank image」对照组。
- **流水线模式的迁移**：如果你要在自己的项目里复刻「一个分配内多阶段接力」，`vision_alignment_pipeline.py` 的四个构件——不变式前置校验（`_endpoint`）、完成标记（`stage_complete.json`）、子进程隔离（每阶段独立 torchrun 与端口）、信号转发（`killpg`）——是可直接借鉴的模板；配套阅读 [src/test/internal/vision_alignment_pipeline_launch_test.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/internal/vision_alignment_pipeline_launch_test.py) 与 `vision_alignment_resume_test.py`（tokenizer split 恢复的顺序测试）。
- **回到数据面**：若对 joint 阶段 16/112 配额、按源损失目标（`target_loss_mass / mean_loss_weight`）的采样换算还想再深一层，回到 u10-l10 的 `MixtureDataLoaderConfig`（epoch 感知混合加载）与 u11-l3 的损失校准表，把「配额 → 采样 → 分组归一化」的完整数学链路走通。
