# 训练配置系统与 Muon 优化器

## 1. 本讲目标

在前两讲里，我们已经看清了训练端的两大主角：u6-l1 讲了 `BaseMarkdownPDFDataset` 如何让每个样本依次穿过一串 pipeline steps 变成训练样本；u6-l2 讲了 `train.py` 的主循环——数据上设备、前向、反向、`optimizer.step()`。但有两个问题一直悬着：

- 那串 pipeline steps 的**顺序和参数由谁决定**？
- 传给主循环的那个 `optimizer` **从哪来**，为什么 u6-l2 说"Muon 拒绝 LoRA"？

本讲就补上这两块拼图。读完本讲，你将能够：

1. 描述 `olmocr/train/config.py` 中嵌套 dataclass 构成的配置树，以及它如何通过 `Config.from_yaml` 与 YAML 文件互相转换（含 OmegaConf 的插值与校验）。
2. 理解 `optim` 字段如何驱动 `train.py` 在 AdamW 与 Muon 之间切换，切换时参数被怎样分桶、LoRA 为什么被拒。
3. 亲手用 OmegaConf 装载一份自己写的最小 YAML 训练配置并打印解析结果。
4. 解释 `olmocr/train/muon.py` 中 Newton-Schulz 五次迭代如何用纯矩阵乘法近似"谱归一化"，以及为什么对梯度做正交化能加速训练。

本讲属于专家层，但所有实践都设计为**不需要 GPU**：配置装载只需 `omegaconf`，Muon 数值实验只需 CPU 版 PyTorch。

## 2. 前置知识

### 2.1 dataclass：用类描述结构化数据

Python 的 `@dataclass` 装饰器让你写一个类就自动获得 `__init__`、`__repr__` 等方法，字段带默认值。olmOCR 用"嵌套 dataclass"描述配置：顶层 `Config` 里装着 `ModelConfig`、`DatasetConfig`、`TrainingConfig` 三个子配置，每个子配置又是一个 dataclass。好处是：**YAML 里写错一个键名，构造 dataclass 时会直接报 TypeError**，配置错误在装载期就暴露，而不是训练跑到一半才崩。

### 2.2 YAML 与两种"复用"机制

- **YAML 锚点（anchor）**：`&basic_pipeline` 给一段内容起名，`*basic_pipeline` 在别处原样复制。它在 `yaml.safe_load` 解析文本时就展开，和 OmegaConf 无关。
- **OmegaConf 插值（interpolation）**：`${...}` 形式的引用（如跨字段引用、环境变量），由 OmegaConf 库在 `resolve()` 时求值。

olmOCR 的真实训练配置大量使用前者复用 pipeline 定义，后者则是 `from_yaml` 里顺手支持的增强能力。

### 2.3 优化器基础：动量、AdamW 与 param group

- **动量（momentum）**：SGD 的改进，维护一个梯度的指数滑动平均 \(m \leftarrow \beta m + (1-\beta)g\)，沿 \(m\) 而不是原始梯度 \(g\) 走，能抹平震荡。
- **AdamW**：为每个参数维护一阶矩（均值）和二阶矩（平方均值），步长按二阶矩自适应缩放；"decoupled weight decay"指衰减直接作用于权重 \(p \leftarrow p(1-\text{lr}\cdot\lambda)\)，与自适应步长解耦。
- **param group**：`torch.optim` 允许一个优化器管理多组参数，每组有独立的 `lr`、`weight_decay` 等——本讲会看到 Muon 复用这个机制，让一个优化器内部同时跑两种算法。

### 2.4 矩阵的"形状语言"：SVD、谱范数与正交矩阵

任意矩阵 \(G \in \mathbb{R}^{m\times n}\) 可以分解为 \(G = U S V^\top\)（奇异值分解，SVD），其中 \(U\)、\(V\) 是正交矩阵，\(S\) 是对角阵，对角元 \(s_1 \ge s_2 \ge \dots \ge 0\) 叫奇异值。最大的奇异值叫**谱范数** \(\lVert G\rVert_2\)。如果把所有奇异值改成 1，得到 \(UV^\top\)——它既是 \(G\) 的"零次幂"近似（名字 `zeropower` 的由来），也是与 \(G\) 最近的正交矩阵（谱意义下）。Transformer 里的注意力投影、MLP 权重都是二维矩阵，是 Muon 的作用对象。

### 2.5 bfloat16

半精度浮点格式（1 符号位 + 8 指数位 + 7 尾数位）：数值范围与 float32 相同但精度低，GPU 上矩阵乘法极快。Newton-Schulz 迭代对精度不敏感，可以全程 bfloat16 跑，这是它比"直接做 SVD"快的原因之一。

## 3. 本讲源码地图

| 文件 | 角色 |
| --- | --- |
| [olmocr/train/config.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/config.py) | 配置系统中枢：定义整棵 dataclass 配置树、YAML 双向转换、合法性校验，以及把 YAML 里的 pipeline 描述实例化成真正 step 对象的工厂 `get_pipeline_steps` |
| [olmocr/train/muon.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/muon.py) | Muon 优化器移植（文件头注明来自 KellerJordan/Muon 仓库）：Newton-Schulz 正交化内核与四个优化器类，olmOCR 实际只导入 `SingleDeviceMuonWithAuxAdam` |
| [olmocr/train/train.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py) | 配置的消费端：`--config` 参数、`Config.from_yaml`、数据集构建、优化器在 AdamW/Muon 之间的切换（本讲只读 445-504 行这一段，主循环已在 u6-l2 讲过） |
| [olmocr/train/configs/v0.2.0/qwen25_vl_olmocrv2_1epoch_muon2e-6.yaml](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/configs/v0.2.0/qwen25_vl_olmocrv2_1epoch_muon2e-6.yaml) | 真实的 Muon 训练配置（v0.2.0 时期），是理解配置语法的最佳样本 |
| [olmocr/train/configs/v0.5.0/qwen25_vl_olmocrv5_sample_dataset.yaml](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/configs/v0.5.0/qwen25_vl_olmocrv5_sample_dataset.yaml) | 最新的示例配置（AdamW 路径），对照用 |
| [pyproject.toml](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/pyproject.toml) | `train` extra 声明了本讲实验需要的依赖（`omegaconf`、`peft`、`wandb` 等，见 L108-L118） |

## 4. 核心概念与源码讲解

本讲拆成五个最小模块：4.1 配置树与 OmegaConf 装载；4.2 pipeline step 配置类与工厂；4.3 优化器切换；4.4 Newton-Schulz 数学内核；4.5 `SingleDeviceMuonWithAuxAdam`。

### 4.1 配置总纲：dataclass 配置树与 OmegaConf 装载

#### 4.1.1 概念说明

olmOCR 没有训练框架（u6-l2 说过它是手写循环），因此也没有 HF `TrainingArguments` 这类现成配置对象——它自己造了一套：**用一棵嵌套 dataclass 描述整套训练，用 YAML 作为人类可编辑的序列化形态，用 OmegaConf 在两者之间搬运并做增强**。三个子配置各管一摊：

- `ModelConfig`：加载哪个底座、精度/注意力实现、是否 LoRA；
- `DatasetConfig`：train/eval 各用哪些 `root_dir`，每个数据集用哪条 pipeline；
- `TrainingConfig`：批大小、学习率、优化器选择（本讲的主角之一）、保存与日志策略。

顶层 `Config` 把三者打包，再附带项目名、wandb 信息等环境字段。

#### 4.1.2 核心流程

`Config.from_yaml` 的装载流程：

1. 检查文件存在，`yaml.safe_load` 解析文本（YAML 锚点在此展开）；
2. `OmegaConf.create` 包装成 OmegaConf 对象，`OmegaConf.resolve` 求值 `${...}` 插值；
3. `to_container(resolve=True)` 转回普通 dict（再保险地做一次插值求解）；
4. 按键拆包：`model` / `dataset` / `training` 三块分别用 `**` 展开构造子 dataclass——**多余键会在这里 TypeError 报错**；
5. 剩余顶层键（`project_name` 等）展开进 `Config` 本体。

反向 `to_yaml` 则走 `OmegaConf.structured(self)`：从 dataclass 实例重建带类型信息的 OmegaConf 对象再存盘，因此**配置可以无限次 YAML ⇄ 对象往返而不丢结构**。

#### 4.1.3 源码精读

顶层 `Config` 的字段定义——三个必填子配置加环境字段：

- [olmocr/train/config.py:L282-L303](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/config.py#L282-L303)：定义 `Config` 主类，`model`、`dataset`、`training` 三个字段**没有默认值**（必填），`project_name`/`run_name`/wandb/分布式字段有默认。

装载入口 `from_yaml`：

- [olmocr/train/config.py:L305-L333](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/config.py#L305-L333)：完整装载流程。注意 L326-L328 用 `cfg_dict.get("model", {})` 兜底——YAML 里**整个省略 `model:` 块也可以**，全部默认值构造；L331 把 `model`/`dataset`/`training` 之外的顶层键收集起来传给 `Config` 构造器。

子配置中与本讲最相关的两处：

- [olmocr/train/config.py:L223](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/config.py#L223)：`optim: str = "adamw_torch"`，注释写明可选值只有 `"adamw_torch"` 与 `"muon"`——这就是 4.3 节切换的源头。
- [olmocr/train/config.py:L230-L234](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/config.py#L230-L234)：Muon 专属超参——动量 `0.95` 与三个学习率乘数（head 11.0 / embed 30.0 / scalar 2.0），4.3 节会看到它们如何被消费。

校验与反向序列化：

- [olmocr/train/config.py:L346-L367](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/config.py#L346-L367)：`validate()` 检查每个 train/eval 数据集的 `root_dir` 真实存在、8bit 与 4bit 量化互斥，并**顺带创建** `output_dir` 与 `logging_dir` 目录——校验带副作用，这点值得记住。
- [olmocr/train/config.py:L335-L344](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/config.py#L335-L344)：`to_yaml` 经 `OmegaConf.structured` 写回 YAML；`to_dict`（L369-L372）同理转 dict，是配置"快照进 wandb"一类用途的入口。

看一份真实配置怎么用这些字段（Muon 版）：

- [olmocr/train/configs/v0.2.0/qwen25_vl_olmocrv2_1epoch_muon2e-6.yaml:L72-L90](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/configs/v0.2.0/qwen25_vl_olmocrv2_1epoch_muon2e-6.yaml#L72-L90)：真实训练用过的 `training:` 块——`learning_rate: 2e-6`、`optim: muon`（L77），三个 Muon 乘数显式覆盖为 4.4 / 12.0 / 0.8（L83-L85，注释给出换算来源 0.22/0.05 等），非 Muon 组的 Adam 超参 `betas=(0.8, 0.95)`、`eps=1e-10`（L88-L90）。
- [olmocr/train/configs/v0.2.0/qwen25_vl_olmocrv2_1epoch_muon2e-6.yaml:L32-L53](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/configs/v0.2.0/qwen25_vl_olmocrv2_1epoch_muon2e-6.yaml#L32-L53)：数据集块的 YAML 锚点用法——`&basic_pipeline`（L32）定义一条 6 步 pipeline，train 的第二个数据集和两个 eval 数据集都用 `*basic_pipeline`（L45、L50、L53）原样复用，保证四处 pipeline 一字不差。

消费端入口：

- [olmocr/train/train.py:L295](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L295)：`--config` 参数，默认值指向 `olmocr/train/configs/example_config.yaml`——**这个文件在仓库里并不存在**（configs 目录下只有 v0.2.0/v0.3.0/v0.4.0/v0.5.0 等版本子目录），所以实际训练必须显式传 `--config`。
- [olmocr/train/train.py:L301](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L301)：`config = Config.from_yaml(args.config)`；L305 紧接着 `config.validate()`。

#### 4.1.4 代码实践

**实践目标**：亲手写一份能被 `Config.from_yaml` 装载的最小 YAML，观察"省略的字段被默认值补齐、写错的字段当场报错"。

`config.py` 模块级 import 只有标准库加 `yaml` 和 `omegaconf`（[olmocr/train/config.py:L1-L9](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/config.py#L1-L9)），且 `olmocr/train/` 是无 `__init__.py` 的命名空间包——所以这个实践**在没装 torch 的轻量环境也能跑**，只需 `pip install olmocr omegaconf`。

操作步骤（示例代码，待本地验证）：

1. 在仓库根目录新建 `minimal.yaml`：

```yaml
# minimal.yaml —— 示例代码：本讲实践用的最小配置
project_name: olmocr-u6l4-demo
model:
  name: allenai/olmOCR-2-7B-1025-FP8
  torch_dtype: bfloat16
dataset:
  train:
    - root_dir: ./tests/sample_dataset
      pipeline:
        - name: FrontMatterParser
          front_matter_class: PageResponse
        - name: PDFRenderer
          target_longest_image_dim: 1288
        - name: NewYamlFinetuningPromptWithNoAnchoring
        - name: FrontMatterOutputFormat
        - name: Tokenizer
          masking_index: -100
training:
  optim: muon
  learning_rate: 2e-6
  output_dir: /tmp/u6l4-outputs
```

2. 新建 `load_min_config.py` 并运行：

```python
# load_min_config.py —— 示例代码
from olmocr.train.config import Config

cfg = Config.from_yaml("minimal.yaml")

print(type(cfg).__name__)                      # Config
print(cfg.model.name, cfg.model.use_lora)      # 模型块 + 默认补齐的 LoRA 开关
print(cfg.training.optim, cfg.training.learning_rate)
print(cfg.training.muon_momentum)              # 没写的 Muon 字段被默认值 0.95 补齐
print(cfg.dataset.train[0]["pipeline"][0])     # pipeline 保持为原始 dict

# 反向序列化再读回，验证往返无损
cfg.to_yaml("roundtrip.yaml")
cfg2 = Config.from_yaml("roundtrip.yaml")
assert cfg2.to_dict() == cfg.to_dict()
print("round-trip OK")
```

3. 把 `model:` 块里加一行 `name_typo: 1` 再运行，观察报错。

需要观察的现象与预期结果：

- 省略的 `num_train_epochs`、`seed` 等字段不报错，因为 dataclass 默认值兜底；
- `pipeline` 条目在 `cfg.dataset.train[0]["pipeline"]` 里是**普通 dict 列表**，没有被转成 step 对象（实例化推迟到 4.2 的工厂）；
- 加错键后抛出 `TypeError: __init__() got an unexpected keyword argument 'name_typo'`——配置错误在装载期而非训练期暴露。完整运行输出待本地验证。

#### 4.1.5 小练习与答案

**练习 1**：为什么 `from_yaml` 里要做两次插值求解（`OmegaConf.resolve(cfg)` 之后 `to_container` 又传 `resolve=True`）？

**参考答案**：两次是"保险冗余"设计——`resolve()` 在 OmegaConf 对象上原地求值一次；`to_container(resolve=True)` 在转回 dict 的过程中再求值一次，确保即使有 resolve 之后才出现的嵌套引用（或前一步未覆盖到的角落）也被展开。代价可忽略，换来的是最终 dict 里绝不残留 `${...}` 字面量。

**练习 2**：真实配置里 `&basic_pipeline`/`*basic_pipeline` 和 OmegaConf 的 `${}` 插值有什么本质区别？

**参考答案**：锚点是 **YAML 语法层**的文本复制，`yaml.safe_load` 解析时就展开成四份独立 dict，改其中一份不会影响其他；`${}` 是 **OmegaConf 对象层**的引用求值，`Config.from_yaml` 用 `OmegaConf.create + resolve` 支持，解析后仍指向同一来源的值。真实配置用的是前者，后者只是装载路径顺带支持的能力。

**练习 3**：`Config` 的 `model` 字段没有默认值，但 YAML 里完全省略 `model:` 块却不报错，为什么？

**参考答案**：因为 `from_yaml` 用 `cfg_dict.get("model", {})` 拿到空 dict，再用 `ModelConfig(**{})` 全默认构造出一个实例传给 `Config`——"必填"约束作用在 `Config(model=...)` 这个调用上，而 `from_yaml` 自己先填好了默认实例。

### 4.2 pipeline step 配置类与 get_pipeline_steps 工厂

#### 4.2.1 概念说明

u6-l1 里样本穿过的每个 step（`FrontMatterParser`、`PDFRenderer`、`Tokenizer`……）都是 `dataloader.py` 里定义的类。YAML 里能写的只有 `name: PDFRenderer, target_longest_image_dim: 1288` 这样的字典，**必须有一个翻译官把字典变成对象**——这就是 `Config.get_pipeline_steps`，一个手写的工厂函数。

同时 `config.py` 顶部还定义了一整套 `*Config` dataclass（`PDFRendererConfig`、`TokenizerStepConfig`……），每个都镜像一个 step 的可配字段。值得先说破一个事实：**这些 step 配置类并不在装载路径上**——全仓库检索可确认没有任何代码引用它们，`get_pipeline_steps` 直接读原始 dict。它们的价值是"文档"：把"每个 step 有哪些可调参数"固化在类型里，改字段时这里有唯一权威清单。

#### 4.2.2 核心流程

`get_pipeline_steps(pipeline_config, processor)` 的流程：

1. **惰性导入**：所有 step 类在函数体内部 import（`dataloader.py` 依赖 torch，绝不能让"装载配置"这件事拖上 torch）；
2. 逐条遍历 pipeline dict：`enabled` 为假直接跳过（支持配置里留"注释掉的 step"）；
3. 按 `name` 走 if/elif 分发，用 `.get(key, 默认)` 取参数实例化对应 step；
4. `Tokenizer` 与 `RandomTokenFlipper` 需要 `processor`，缺了直接 `ValueError`；
5. 不认识的 step 名抛 `ValueError`——拼错名字在启动期报错，不会静默跳过。

#### 4.2.3 源码精读

step 配置类的样子（三个代表）：

- [olmocr/train/config.py:L12-L17](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/config.py#L12-L17)：基类 `PipelineStepConfig`，只有 `name` 与 `enabled` 两个字段。
- [olmocr/train/config.py:L28-L33](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/config.py#L28-L33)：`PDFRendererConfig` 在基类上加 `target_longest_image_dim: int = 1024`——与 u2-l3 呼应：训练用 1024，推理/GRPO 用 1288。
- [olmocr/train/config.py:L109-L115](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/config.py#L109-L115)：`TokenizerStepConfig`，`masking_index=-100` 与 `end_of_message_token="<|im_end|>"` 正是 u6-l1 讲过的 loss 掩码与结束符。

工厂本体：

- [olmocr/train/config.py:L384-L404](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/config.py#L384-L404)：函数内惰性导入全部 step 类 + `FrontMatterParser`——装载配置时不碰 torch。
- [olmocr/train/config.py:L407-L419](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/config.py#L407-L419)：循环头——`enabled` 检查跳过禁用项；`FrontMatterParser` 分支同时兼容新旧两种配置写法（`front_matter_class` 字符串或老的 `use_page_response_class` 布尔），u2-l5 讲过的解析器在此被实例化。
- [olmocr/train/config.py:L448-L457](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/config.py#L448-L457)：`Tokenizer` 分支强制要求 `processor`，否则 `ValueError`。
- [olmocr/train/config.py:L458-L480](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/config.py#L458-L480)：`RandomTokenFlipper` 分支——构造期就从 tokenizer 枚举出全部非特殊 token 的 id 列表 `valid_token_ids`（重活提前到启动期）。
- [olmocr/train/config.py:L500-L501](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/config.py#L500-L501)：兜底 `raise ValueError(f"Unknown pipeline step: {step_name}")`。

消费端：

- [olmocr/train/train.py:L364-L368](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L364-L368)：对 `config.dataset.train` 的每条数据集配置调用 `config.get_pipeline_steps(dataset_cfg["pipeline"], processor)`，把产出的 step 列表交给 `BaseMarkdownPDFDataset`（u6-l1 的主角）；eval 侧同理（L382-L389）。

另一个"配置即文档"的彩蛋：

- [olmocr/train/config.py:L506-L519](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/config.py#L506-L519)：模块自带 `__main__` 入口——`python -m olmocr.train.config` 会用 `create_default_config()` 生成全默认配置并写到 `configs/default_config.yaml`，等于免费获得一份"所有字段+默认值"的权威清单。

#### 4.2.4 代码实践

**实践目标**：拿到一份全默认配置作为速查表，并验证"未知 step 名在启动期报错"。

操作步骤（示例代码，待本地验证）：

1. 在仓库根目录运行 `python -m olmocr.train.config`（只依赖 omegaconf，不需要 torch），然后打开生成的 `configs/default_config.yaml` 浏览全部字段与默认值；
2. 在 4.1 的 `minimal.yaml` 的 pipeline 末尾加一条：

```yaml
        - name: NoSuchStep
```

3. 阅读下面两段代码预测报错来源与报错文案：工厂的兜底分支（[olmocr/train/config.py:L500-L501](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/config.py#L500-L501)），以及 train.py 构建数据集的调用点（[olmocr/train/train.py:L364-L365](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L364-L365)）；
4. （可选，需安装 `olmocr[train]`）在已加载 processor 的前提下调用 `config.get_pipeline_steps(...)` 实际触发报错。

需要观察的现象与预期结果：

- 步骤 1 会打印 `Default config saved to configs/default_config.yaml`，文件里能看到每个 `*StepConfig` 类对应的字段默认值；
- 步骤 2/3 的预期报错是 `ValueError: Unknown pipeline step: NoSuchStep`，抛在数据集构建处（train.py 装载模型与 processor 之后、训练循环开始之前）——即"坏配置活不过启动期"。若你实际运行的结果与此不同，待本地验证后记录差异。

#### 4.2.5 小练习与答案

**练习 1**：`PDFRendererConfig` 等 step 配置 dataclass 会参与 YAML 装载吗？为什么仓库还要保留它们？

**参考答案**：不参与——`DatasetConfig.train` 的类型是 `List[Dict[str, Any]]`，YAML 里的 pipeline 条目始终保持原始 dict，工厂直接用 `.get()` 取键；全仓库也没有任何代码引用这些 step 配置类。保留它们的价值是文档化的"配置模式清单"：每个 step 可调哪些参数、默认值是什么，类型里一目了然，改字段时有唯一权威出处。

**练习 2**：为什么 `get_pipeline_steps` 把所有 step 类的 import 写在函数体内部，而不是模块顶部？

**参考答案**：`dataloader.py` 依赖 torch 等重型库。如果把 import 提到 config.py 模块顶部，那么 4.1 的纯 CPU 实践（只装载配置、打印配置）也会被迫先装 torch。函数内惰性导入把"描述配置"与"构造会跑数据的对象"解耦成两个依赖等级。

**练习 3**：`RandomTokenFlipper` 的 `valid_token_ids` 为什么在工厂里算好再传给 step，而不是 step 内部自己算？

**参考答案**：`RandomTokenFlipper` 的职责是按 `token_flip_rate` 随机把 label 翻成词表里的合法 token（u6-l1 讲过的正则化手段），它需要"哪些 id 可以翻"这个信息；工厂拿着 processor 在启动期一次性枚举（排除全部特殊 token），把重活挡在训练循环之外，也让 step 构造函数保持"给什么用什么"的纯粹。

### 4.3 优化器切换：从 `optim` 字段到参数组

#### 4.3.1 概念说明

u6-l2 的主循环里只有一个 `optimizer.step()` 调用点，本模块回答"这个 optimizer 对象从哪来"。`train.py` 在模型加载完成后进入"Set up optimizer"段，按 `config.training.optim` 二选一：

- `"adamw_torch"`（默认）：用 PyTorch 自带的 `AdamW`，参数按"是否 bias/LayerNorm"分成两个权重衰减组；
- `"muon"`：进入 Muon 分支——**先检查 LoRA，互斥则抛 `NotImplementedError`**，然后把全部可训练参数按名字和维度分进四个桶，隐藏矩阵交给 Muon，其余三桶交内置 Adam，各自乘不同的学习率倍数。

为什么 AdamW 也要分两组？因为 bias 和 LayerNorm 的尺度语义不适合再被衰减压缩，习惯上对它们关掉 weight decay。Muon 分四桶的原因在 4.4 讲：正交化只对"隐藏权重矩阵"有意义。

#### 4.3.2 核心流程

Muon 分支的分桶规则（对每个名字为 `n`、张量为 `p` 的可训练参数）：

```text
ndim >= 2 且 "embed" ∉ n 且 "lm_head" ∉ n  →  隐藏矩阵组（走 Muon，lr = base_lr）
"embed" ∈ n                                 →  嵌入组（走 Adam，lr = base_lr × muon_lr_multiplier_embed）
"lm_head" ∈ n                               →  输出头组（走 Adam，lr = base_lr × muon_lr_multiplier_head）
ndim < 2                                    →  标量组（bias 等，走 Adam，lr = base_lr × muon_lr_multiplier_scalar）
```

随后组装 param_groups：三个 Adam 组补上 `betas/eps/weight_decay`，加一个 Muon 组（`params/lr/momentum/weight_decay/use_muon`），交给 `SingleDeviceMuonWithAuxAdam`。学习率调度器套在最外层（对每个组的 lr 同乘调度因子，组间倍数关系保持不变）。

#### 4.3.3 源码精读

- [olmocr/train/train.py:L16](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L16) 与 [olmocr/train/train.py:L27-L29](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L27-L29)：两套优化器来源的 import——`torch.optim.AdamW` 与本讲的 `Config`、`SingleDeviceMuonWithAuxAdam`。
- [olmocr/train/train.py:L446-L448](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L446-L448)：先收集全部 `requires_grad` 的命名参数，一个都没有就直接 `ValueError`——梯度检查点式防御。
- [olmocr/train/train.py:L450-L467](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L450-L467)：AdamW 分支——按名字里是否含 `"bias"` 或 `"LayerNorm.weight"` 分成 weight_decay / no_decay 两组，用 `TrainingConfig` 里的 `adam_beta1/adam_beta2/adam_epsilon` 构造。
- [olmocr/train/train.py:L468-L470](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L468-L470)：Muon 分支入口与 LoRA 互斥守卫——`use_lora` 为真抛 `NotImplementedError`。原因：LoRA 的 adapter 权重语义上不是"隐藏矩阵"（低秩增量 + 缩放结构），对它做谱正交化没有意义，作者直接关掉这条组合。
- [olmocr/train/train.py:L472-L476](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L472-L476)：四桶划分——注意全部是**字符串子串匹配 + ndim 判断**，`"embed" in n` 会命中所有名字里带 embed 的模块。
- [olmocr/train/train.py:L478-L489](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L478-L489)：三个 Adam 组的 lr = `learning_rate × 各自乘数`（4.1 读过的 `muon_lr_multiplier_*` 字段在此消费），随后统一补 `betas/eps/weight_decay`。
- [olmocr/train/train.py:L491-L502](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L491-L502)：Muon 组用基准 `learning_rate` + `muon_momentum` + `weight_decay`，标 `use_muon=True`；四个组合成一个列表交给 `SingleDeviceMuonWithAuxAdam`。
- [olmocr/train/train.py:L503-L504](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L503-L504)：`optim` 写了别的值（如 `sgd`）在这里 `NotImplementedError`——白名单只有两个值。

对照真实配置的乘数语义：

- [olmocr/train/configs/v0.2.0/qwen25_vl_olmocrv2_1epoch_muon2e-6.yaml:L82-L85](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/configs/v0.2.0/qwen25_vl_olmocrv2_1epoch_muon2e-6.yaml#L82-L85)：真实 Muon 配置把乘数覆盖为 head 4.4 / embed 12.0 / scalar 0.8，行内注释给出换算 `0.22 / 0.05 = 4.4` 等——即把 modded-nanogpt 生态里"Muon lr 0.05、head 0.22、embed 0.6、scalar 0.04"的经典比例换算成"以本配置基准 lr 为单位的乘数"。默认值 11.0/30.0/2.0（[config.py:L232-L234](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/config.py#L232-L234)）是另一套经典比例，真实配置显式覆盖了它。

#### 4.3.4 代码实践

**实践目标**：不用跑训练，把一份真实 Muon 配置换算成"每个参数组的实际学习率"，并预测三种非法配置的报错。

操作步骤（示例代码，纸面计算 + 源码对照即可完成）：

1. 打开 [olmocr/train/configs/v0.2.0/qwen25_vl_olmocrv2_1epoch_muon2e-6.yaml:L72-L85](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/configs/v0.2.0/qwen25_vl_olmocrv2_1epoch_muon2e-6.yaml#L72-L85)，用 `learning_rate: 2e-6` 乘各乘数，填出下表：

| 参数组 | 算法 | lr 计算 | 实际 lr |
| --- | --- | --- | --- |
| 隐藏矩阵（注意力/MLP 权重） | Muon | 基准 | 2e-6 |
| lm_head | Adam | 2e-6 × 4.4 | 8.8e-6 |
| embed | Adam | 2e-6 × 12.0 | 2.4e-5 |
| 标量（bias 等） | Adam | 2e-6 × 0.8 | 1.6e-6 |

2. 再算一遍"若不覆盖乘数"（用默认 11/30/2）会得到的 lr：2.2e-5 / 6e-5 / 4e-6——体会真实配置为什么选择覆盖（压低三组相对 Muon 组的步长）；
3. 预测以下三种配置各自在哪一行报什么错（写下来，再对照源码核对）：
   - a. `training.optim: sgd`
   - b. `optim: muon` 且 `model.use_lora: true`
   - c. 模型全部参数冻结导致 `trainable_named_params` 为空。

需要观察的现象与预期结果：a → [train.py:L503-L504](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L503-L504) 的 `NotImplementedError: Optimizer sgd not supported in custom loop`；b → [train.py:L469-L470](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L469-L470) 的 `NotImplementedError: LoRA training is not currently supported...`；c → [train.py:L447-L448](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L447-L448) 的 `ValueError: No trainable parameters found...`。三者全部在训练开始前抛出——本讲反复出现的"启动期失败"原则。实际运行验证为可选（需 GPU 环境），结果待本地验证。

#### 4.3.5 小练习与答案

**练习 1**：为什么嵌入、输出头、标量参数不交给 Muon，而要坚持内置 Adam？

**参考答案**：Muon 的正交化假设"参数是一个作用于隐藏表示的线性映射矩阵"，语义是让更新在所有方向上等幅移动。嵌入是查表行、输出头与词表绑定且常与嵌入共享、标量只是偏置/增益——它们的形状与语义都不满足该假设，正交化要么无定义（一维）、要么破坏其结构（稀疏更新的嵌入行被强行拉成满秩更新）。`Muon` 的 docstring 也明说：只应用于 hidden weight layers，其余用 AdamW（[muon.py:L57-L60](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/muon.py#L57-L60)）。

**练习 2**：学习率调度器套在这些组上后，组间倍数关系会变吗？

**参考答案**：不会。`train.py` 用 `get_scheduler` 包住整个优化器（[train.py:L512-L518](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L512-L518)），调度器输出的是乘性因子，作用在每个组各自的 lr 上——warmup/衰减把所有组同比例缩放，head 组始终是 Muon 组的 4.4 倍。

**练习 3**：`"embed" in n` 这种子串匹配可能误伤什么？如果你想修它，最小改动是什么？

**参考答案**：任何名字里恰好含 `embed` 的非嵌入层都会被分进 Adam 组（反向误伤：把隐藏矩阵错划走）。比如自定义模块叫 `MyEmbeddingGate` 之类的名字。最小改动是把匹配收紧为按模块路径结构判断（如 `n.endswith("embed_tokens.weight")`），但要同步检查 Qwen 各版本的命名——这正是这类"名字路由"代码的固有脆弱性，读代码时值得警觉。

### 4.4 Newton-Schulz 正交化：Muon 的数学内核

#### 4.4.1 概念说明

`zeropower_via_newtonschulz5` 是整个 Muon 的心脏，只做一件事：**把一个矩阵近似变成它的正交极因子 \(UV^\top\)，且只用矩阵乘法**。

直接对梯度做 SVD 拿 \(U\)、\(V\) 代价高（GPU 上 SVD 缺乏友好的高度优化内核，且对精度要求高）；Newton-Schulz（NS）迭代是经典的多项式迭代方案——从 \(G\) 出发反复做矩阵乘，把所有奇异值逐步推向 1，而 \(U\)、\(V\) 的方向保持不变。Muon 采用**五次多项式（quintic）**版本，系数特意选成"零点斜率最大"，只跑固定的 5 步，不检查收敛。

直觉：训练时梯度矩阵的奇异值谱通常非常偏——少数方向占了绝大部分能量。常规更新沿这些强方向走得远、弱方向几乎不动。NS 迭代把谱"压平"到 1 附近，等于**白化了更新的能量分布**：让每个方向上的参数移动幅度大致相等。

#### 4.4.2 核心流程

给定 \(G\)，设其 SVD 为 \(G = U S V^\top\)。流程：

1. **转置对齐**：若行数 > 列数，先转置，保证 \(X\) 是"宽"的（行 ≤ 列），后面算 \(X X^\top\) 是小方阵，省算力；
2. **谱范数压到 1 以内**：\(X \leftarrow X / (\lVert X \rVert_F + 10^{-7})\)。Frobenius 范数恒 ≥ 谱范数，所以除以它保证所有奇异值落入 \((0, 1]\)——这是迭代收敛域的要求；
3. **五步迭代**：设 \(A = X X^\top\)，反复执行

\[
X \;\leftarrow\; aX + \big(bA + cA^2\big)X
\]

若 \(X = U S V^\top\)，则 \(A = U S^2 U^\top\)，代入可得每一步对奇异值的作用是独立的多项式映射

\[
s \;\mapsto\; P(s) = a\,s + b\,s^3 + c\,s^5, \qquad a=3.4445,\; b=-4.7750,\; c=2.0315
\]

而 \(U\)、\(V\) 方向不动。\(P\) 被设计成把 \((0,1]\) 的 \(s\) 快速推向 1 附近（把零点斜率 \(P'(0)=a\) 拉到最大的代价是**不再严格收敛到 1**——docstring 明说结果是 \(U S' V^\top\)，\(S'\) 对角元散布在约 \((0.5, 1.5)\) 的窄带里，经验上完全不影响效果）；
4. **转置还原**：与步骤 1 对称，返回时转置回去。

外面再包一层 `muon_update` 完成一次完整的"Muon 梯度加工"：动量平滑 → Nesterov 混合 → （四维卷积权重摊平成二维）→ NS 正交化 → 长宽比缩放。

#### 4.4.3 源码精读

- [olmocr/train/muon.py:L1](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/muon.py#L1)：文件头注明代码取自 KellerJordan/Muon 仓库——olmOCR 是**原样移植**，这对溯源很重要（Keller Jordan 的 Muon 博客 `https://kellerjordan.github.io/posts/muon/` 是原理的权威出处，链接亦见 [muon.py:L50](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/muon.py#L50)）。
- [olmocr/train/muon.py:L7-L16](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/muon.py#L7-L16)：函数签名与 docstring——"zeroth power"（把 \(G\) 的谱幂指数变成 0，即奇异值全变 1）、五次迭代、零点斜率最大化的取舍说明、\(S' \sim \text{Uniform}(0.5, 1.5)\) 的坦白。
- [olmocr/train/muon.py:L17-L19](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/muon.py#L17-L19)：支持批量化（`G.ndim >= 2`，`.mT` 批量转置）；系数三元组写死；整个计算降到 `bfloat16`——NS 只含矩阵乘，低精度也稳，这是它比 SVD 快的另一个原因。
- [olmocr/train/muon.py:L20-L24](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/muon.py#L20-L24)：转置对齐 + Frobenius 归一——注释直说"Ensure spectral norm is at most 1"。
- [olmocr/train/muon.py:L26-L29](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/muon.py#L26-L29)：迭代本体，\(A = XX^\top\)、\(B = bA + cA^2\)、\(X = aX + BX\)，正好是上面推导的 \(s\mapsto as+bs^3+cs^5\)；每步 3 次方阵乘法，5 步共 15 次，全程无 SVD、无特征分解。
- [olmocr/train/muon.py:L31-L33](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/muon.py#L31-L33)：宽窄还原，返回正交化后的更新。
- [olmocr/train/muon.py:L36-L43](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/muon.py#L36-L43)：`muon_update` 包装——L37 动量 EMA \(m \leftarrow \beta m + (1-\beta)g\)（`lerp_` 即线性插值的原地版）；L38 Nesterov 式前瞻 \(u = (1-\beta)g + \beta m\)（把当前梯度与动量混合，比纯动量更早纠偏）；L39-L40 卷积权重（4 维）摊平成二维——olmOCR 训练的是 Transformer 用不到这条，但保留自上游；L41 调 NS；L42 `update *= max(1, m/n)^{0.5}` 按长宽比缩放，使不同形状参数的更新范数落在同一量纲（继承自 modded-nanogpt 的调参），单一 `lr` 才能跨形状生效。

#### 4.4.4 代码实践

**实践目标**：在 CPU 上直观看到"NS 迭代把散布的奇异值压成一条窄带"，并写出自己的正交化加速直觉。

操作步骤（示例代码，需 CPU 版 torch：`pip install torch`，待本地验证）：

```python
# ns_demo.py —— 示例代码：观察 Newton-Schulz 对奇异值谱的压平效果
import torch
from olmocr.train.muon import zeropower_via_newtonschulz5

torch.manual_seed(42)
# 造一个奇异值很散的矩阵：随机矩阵再逐元素乘一个偏斜分布
G = torch.randn(128, 256) * torch.pow(torch.rand(128, 256), 4)

print("NS 前:", torch.linalg.svdvals(G)[:8].tolist())
for steps in (1, 3, 5, 20):
    X = zeropower_via_newtonschulz5(G, steps=steps)
    s = torch.linalg.svdvals(X)
    print(f"steps={steps:>2}: 前8个奇异值 = {s[:8].tolist()}")
```

需要观察的现象与预期结果：

- NS 前奇异值从接近 0 到若干（很散）；`steps=5`（Muon 实际用的档位）后所有奇异值被压进约 \((0.5, 1.5)\) 的窄带——与 docstring 的坦白一致，**不是**精确的 1；
- `steps` 继续加到 20，窄带不会收敛到全 1（零点斜率最大化的设计放弃了严格收敛）；
- 再手写验证一次 \(s \mapsto 3.4445s - 4.7750s^3 + 2.0315s^5\)：取 \(s=0.1\) 算一次得约 0.34，再迭代几次看它被快速推向 1 附近。

然后用三到五句话写下"为什么对梯度做正交化能加速训练"。参考答案（对照你自己的版本）：

> 梯度矩阵的奇异值谱通常高度不均，沿大奇异值方向的更新幅度远大于其他方向，等效于每步只在少数几个方向上真正训练。正交化把更新替换为其最近的正交矩阵，所有奇异值被拉到同一量级——相当于对更新做了谱白化/预条件，让损失在参数空间的各个方向均衡下降。这让优化动力学不再被个别强方向绑架，也允许更大的稳定学习率，从而减少达到同样损失所需的步数。这一收益只对语义上是"隐藏层线性映射"的矩阵参数成立，所以嵌入、输出头与标量仍需 AdamW（回到 4.3 的分桶）。

#### 4.4.5 小练习与答案

**练习 1**：为什么归一化用 Frobenius 范数而不是精确的谱范数？

**参考答案**：Frobenius 范数 \(\lVert X\rVert_F = \sqrt{\sum x_{ij}^2}\) 一条 reduction 就能算出来，且恒有 \(\lVert X\rVert_2 \le \lVert X\rVert_F\)，所以除以 Frobenius 范数**保证**谱范数 ≤ 1（收敛域要求），只是比除以精确谱范数缩得更狠一点。而精确谱范数本身需要 SVD/幂迭代才能拿到——用我们要回避的昂贵操作去准备迭代就本末倒置了。

**练习 2**：经典 Newton-Schulz 极分解迭代是三次的：\(X \leftarrow \frac{1}{2}X(3I - X^\top X)\)。Muon 换成五次并牺牲精确收敛，图什么？

**参考答案**：图**零点附近的速度**。三次版对小奇异值收敛慢（零点斜率只有 1.5），而"很小的奇异方向"恰恰是最需要被救活的方向。五次多项式把零点斜率拉到 \(a=3.4445\)，每步对小 \(s\) 的放大快得多；代价是迭代不再把所有 \(s\) 精确送到 1（落点在 0.5~1.5 窄带），但 docstring 指出这对模型效果毫无损害——用可控的近似误差换 5 步定死的确定性算力。

**练习 3**：`muon_update` 里 L38 的 Nesterov 混合 \(u=(1-\beta)g+\beta m\) 和直接用 \(m\) 有什么区别？

**参考答案**：纯动量 \(m\) 是"旧方向的惯性"，在梯度转向时会拖一步后腿；Nesterov 混合给当前梯度 \(g\) 保留了 \((1-\beta)\) 的直接权重，等于在动量前瞻点上再校一次方向，转向更快。Muon 把正交化作用在这个混合量上，兼顾平滑与响应速度。

### 4.5 SingleDeviceMuonWithAuxAdam：一个优化器，两种算法

#### 4.5.1 概念说明

4.3 留下的伏笔在此收口：olmOCR 不想维护"Muon + AdamW 两个优化器、两次 step 调用"的笨重写法，于是用了上游提供的**合体优化器**——param group 上打一个 `use_muon` 标志，`step()` 内部按标志分流：True 的组走"动量 + NS 正交化"更新，False 的组走内置的手写 Adam 更新。olmOCR 的 `train.py` 只导入 `SingleDeviceMuonWithAuxAdam`（单设备版）；文件里的 `Muon`/`MuonWithAuxAdam` 是多卡分布式版本，用 `all_gather` 把参数按 rank 切分，本仓库的"单卡 + 梯度累积"训练器用不到，但值得知道它们在那儿。

这个设计让 u6-l2 主循环里的 `optimizer.step()` 保持唯一调用点——优化器选择完全变成配置驱动的装配细节。

#### 4.5.2 核心流程

`SingleDeviceMuonWithAuxAdam.step()` 对每个 param group：

```text
若 use_muon == True：
    对组内每个参数 p：
        grad 为 None → 补零张量（"Force synchronization"）
        维护 momentum_buffer，muon_update 得到正交化更新
        p ← p(1 - lr·weight_decay) - lr·update        # AdamW 风格的解耦衰减
否则（内置 Adam 组）：
    对组内每个参数 p：
        grad 为 None → 补零张量
        维护 exp_avg / exp_avg_sq / step 计数
        adam_update → 带偏差校正的标准 Adam 步
        p ← p(1 - lr·weight_decay) - lr·update
```

其中内置 `adam_update` 是教科书 Adam：

\[
\hat m_t = \frac{m_t}{1-\beta_1^t},\qquad
\hat v_t = \frac{v_t}{1-\beta_2^t},\qquad
\text{update} = \frac{\hat m_t}{\sqrt{\hat v_t}+\epsilon}
\]

衰减在 `step()` 里以 \(p \leftarrow p(1-\text{lr}\cdot\lambda)\) 与自适应步长**解耦**——这正是 AdamW 的定义性特征，所以虽然类名只说 Adam，语义是 AdamW。

#### 4.5.3 源码精读

- [olmocr/train/muon.py:L232-L253](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/muon.py#L232-L253)：构造器——每组必须带 `use_muon` 键；Muon 组只许 `params/lr/momentum/weight_decay/use_muon` 五个键，Adam 组只许 `params/lr/betas/eps/weight_decay/use_muon` 六个键，`assert set(group.keys()) == ...` 卡得极严：**多余键直接断言失败**，防止无效超参静默漂过。对比分布式版 `MuonWithAuxAdam`（L170-L187）会先按参数大小排序以便均衡分卡，单设备版不需要排序。
- [olmocr/train/muon.py:L255-L274](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/muon.py#L255-L274)：`step()` 的 Muon 分支——L267-L268 梯度缺失补零（注释"Force synchronization"：继承自分布式版的写法，那里所有 rank 必须参与 `all_gather`；单设备下的效果是"没有梯度的参数仍会被 weight decay 缓慢衰减"）；L272 `muon_update` 正交化；L273-L274 解耦衰减 + 施加更新。
- [olmocr/train/muon.py:L275-L290](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/muon.py#L275-L290)：Adam 分支——`exp_avg`/`exp_avg_sq`/`step` 三件套状态，L286 调 `adam_update`，同样以解耦方式衰减。
- [olmocr/train/muon.py:L134-L139](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/muon.py#L134-L139)：`adam_update` 本体——两次 `lerp_` 更新一二阶矩，除以 \(1-\beta^t\) 做偏差校正，最后 \(\hat m/(\sqrt{\hat v}+\epsilon)\)。与 PyTorch `AdamW` 数学等价，手写它只为在同一个类里服务 aux 组。
- [olmocr/train/muon.py:L142-L167](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/muon.py#L142-L167)：`MuonWithAuxAdam` 的 docstring 给了标准用法示例（隐藏矩阵 / embed / 标量 / head 四组，链接指向 modded-nanogpt 的实跑记录）——4.3 里 train.py 的参数组装就是这个模板的 Qwen-VL 落地。
- [olmocr/train/muon.py:L102-L131](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/muon.py#L102-L131)：`SingleDeviceMuon`（纯 Muon 单设备版，无 aux Adam）——结构上是 4.5.2 流程去掉 Adam 分支的形态，可作对照阅读。

#### 4.5.4 代码实践

**实践目标**：用一个小模型复刻 train.py 的"四桶分组 + 合体优化器"装配，亲眼看两种算法在一个 `step()` 里同时生效。

操作步骤（示例代码，需 CPU 版 torch，待本地验证）：

```python
# aux_adam_demo.py —— 示例代码：复刻 train.py 的参数分组
import torch
from olmocr.train.muon import SingleDeviceMuonWithAuxAdam

torch.manual_seed(0)
model = torch.nn.Sequential(
    torch.nn.Embedding(100, 32), torch.nn.Linear(32, 64), torch.nn.Linear(64, 100)
)
# 模拟 train.py 的四桶划分（这里手工点名，实际由名字/ndim 路由）
names = dict(model.named_parameters())
hidden  = [p for n, p in names.items() if n.endswith("0.weight") or n.endswith("1.weight")]
embed   = [names["0.weight"]]
scalar  = [names["1.bias"], names["2.bias"]]
head    = [names["2.weight"]]
lr = 2e-6
groups = [
    dict(params=head,   lr=lr * 4.4, use_muon=False, betas=(0.8, 0.95), eps=1e-10, weight_decay=0.01),
    dict(params=embed,  lr=lr * 12.0, use_muon=False, betas=(0.8, 0.95), eps=1e-10, weight_decay=0.01),
    dict(params=scalar, lr=lr * 0.8, use_muon=False, betas=(0.8, 0.95), eps=1e-10, weight_decay=0.01),
    dict(params=hidden, lr=lr, momentum=0.95, weight_decay=0.01, use_muon=True),
]
opt = SingleDeviceMuonWithAuxAdam(groups)

before = {n: p.clone() for n, p in names.items()}
for p in names.values():
    p.grad = torch.randn_like(p)          # 人为给全部参数发梯度
opt.step()
moved = {n: (not torch.equal(before[n], p)) for n, p in names.items()}
print("每个参数这一步是否移动：", moved)
```

再做一个构造期实验：给某个组多塞一个键 `foo=1`，重新构造 `SingleDeviceMuonWithAuxAdam`。

需要观察的现象与预期结果：

- 一次 `opt.step()` 后**所有参数都移动了**——Muon 分支与 Adam 分支在同一调用内各自完成更新；
- 故意不给某个参数梯度（删掉那行赋值里的一个），该参数仍然移动——因为 L267-L268 补零 + weight decay 在缓慢衰减它；
- 多塞键后构造器在 `assert set(group.keys()) == ...` 处抛 `AssertionError`。以上均为源码逻辑推演，运行输出待本地验证。

#### 4.5.5 小练习与答案

**练习 1**：为什么 olmOCR 选 `SingleDeviceMuonWithAuxAdam` 而不是上游的分布式 `MuonWithAuxAdam`？

**参考答案**：train.py 是手写单卡循环（u6-l2），靠"批大小 1 + 梯度累积 32"等效大批；没有 `torch.distributed` 进程组，而分布式版在 `step()` 里直接调 `dist.get_world_size()/get_rank()/all_gather`，单进程下会崩。单设备版去掉了排序与跨卡收集逻辑，行为等价且零分布式依赖。

**练习 2**：`p.grad is None` 时补零（而不是跳过该参数）在单设备下有什么实际后果？

**参考答案**：补零后更新仍会执行——Muon 分支里动量向零衰减、NS(0)=0，所以正交化更新为零，但 `p.mul_(1 - lr·weight_decay)` 照跑，参数仍被衰减；Adam 分支里 exp_avg 向零衰减、`step` 计数照加。即"没收到梯度的参数不会被冻结，而是继续（缓慢地）被 weight decay 与动量遗忘塑形"。这个语义来自分布式版对齐 `all_gather` 的需要，单设备下作为继承行为保留。

**练习 3**：内置 `adam_update` 与 PyTorch 的 `AdamW` 在数学上等价吗？工程上为什么还要手写？

**参考答案**：等价——一二阶矩的 EMA、偏差校正、\(\hat m/(\sqrt{\hat v}+\epsilon)\) 一步不差，衰减同样以解耦方式实施。手写是因为它必须活在 `SingleDeviceMuonWithAuxAdam.step()` 内部、与 Muon 分支共享同一循环和同一状态容器；若外挂 PyTorch AdamW 就得两个优化器两次 step，破坏"单一 optimizer.step() 调用点"的设计。

## 5. 综合实践

**任务：给 `tests/sample_dataset` 写一份 Muon 版训练配置并做一次"纸面启动演练"。**

这个任务把五个模块串成一条线：写配置 → 装载校验 → pipeline 实例化（纸面）→ 优化器参数组换算 → NS 数值直觉。全程不需要 GPU；真正起训练是可选的延伸。

1. **写配置**：对照 4.1 的字段与 [v0.5.0 sample 配置](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/configs/v0.5.0/qwen25_vl_olmocrv5_sample_dataset.yaml) 的结构，写 `muon_sample.yaml`：`root_dir` 指向 `./tests/sample_dataset`（复用 u6-l1 见过的 md/pdf 配对数据集），pipeline 抄该配置的 10 步链（含 `FilterOutRotatedDocuments`、`TableTransformation` 等），但把 `optim` 改为 `muon`、`learning_rate` 设 `2e-6`，并为三个乘数选一组值，写注释说明理由；
2. **装载**：运行 4.1 的装载脚本读你的 YAML，打印 `cfg.training` 全部字段，确认 Muon 超参进入配置树；再调 `cfg.validate()`（仓库根目录下 `./tests/sample_dataset` 存在，应通过）；
3. **换算**：按 4.3 的表格算出四个参数组的实际 lr，检查你选的乘数是否让 head/embed/scalar 相对隐藏矩阵的步长落在合理量级（对照 v0.2.0 真实配置的 4.4/12.0/0.8 思考）；
4. **数值直觉**：跑 4.4 的 `ns_demo.py`，把"steps=1/3/5/20 的奇异值带"截图或抄录进你的记录；
5. **写作**：用三到五句话回答"为什么正交化能加速训练"，对照 4.4 的参考答案修正自己的表述；
6. **（可选，需 `olmocr[gpu]` + GPU）**：用 `python -m olmocr.train.train --config muon_sample.yaml` 走几步训练，在日志里确认优化器装配行与你纸面换算一致——注意 `report_to` 默认含 wandb，本地试跑可先把 `report_to` 设为 `[]`。此步结果待本地验证。

产出物：一份 YAML + 一份包含装载输出、lr 换算表、NS 观察与正交化解释的简短实验记录。

## 6. 本讲小结

- olmOCR 的训练配置是**嵌套 dataclass 配置树**（`Config` = `ModelConfig` + `DatasetConfig` + `TrainingConfig` + 环境字段），`Config.from_yaml` 经 `yaml.safe_load → OmegaConf.create/resolve → to_container → **展开构造` 完成装载，`to_yaml` 经 `OmegaConf.structured` 无损写回——写错键名在装载期就 TypeError。
- pipeline 的真正实例化由 `Config.get_pipeline_steps` 工厂完成：惰性导入 step 类（配置装载不拖累 torch）、`enabled` 跳过、按 `name` 的 if/elif 分发、未知名抛 ValueError；`*StepConfig` dataclass 不在装载路径上，是字段文档。
- 优化器选择由 `TrainingConfig.optim` 单字段驱动：`adamw_torch` 走 PyTorch AdamW（bias/LayerNorm 免衰减两组）；`muon` 先拒 LoRA，再按"名字子串 + ndim"把参数分进隐藏矩阵/嵌入/输出头/标量四桶，三桶 Adam 组各乘 `muon_lr_multiplier_*` 学习率倍数，真实配置的 4.4/12.0/0.8 与默认 11/30/2 都源自 modded-nanogpt 生态的经典比例。
- `zeropower_via_newtonschulz5` 用**五步纯矩阵乘**逼近正交极因子 \(UV^\top\)：转置对齐 → Frobenius 归一保证谱范数 ≤ 1 → 迭代 \(X \leftarrow aX+(bA+cA^2)X\)（即奇异值映射 \(s\mapsto as+bs^3+cs^5\)），系数取零点斜率最大，牺牲"精确收敛到 1"换来 \(S'\in(0.5,1.5)\) 的窄带与确定性算力；外层 `muon_update` 加动量 + Nesterov + 长宽比缩放。
- `SingleDeviceMuonWithAuxAdam` 是**合体优化器**：param group 打 `use_muon` 标志，`step()` 内部 Muon 分支与手写 AdamW 分支并存，构造器对每组键集合做严格断言；这让训练循环保持单一 `optimizer.step()` 调用点，优化器选择完全变成配置装配问题。
- 本讲反复出现的工程原则：**让非法配置死在启动期**（TypeError、ValueError、NotImplementedError、AssertionError 全部在训练开始前抛出）。

## 7. 下一步学习建议

- **GRPO 训练（u6-l3）**：看另一半训练栈——`grpo_train.py` 不用本讲的 config.py 体系（走 argparse + TRL），但它的优化器与奖励设计同样体现"可验证信号驱动"的思想，对照两种配置风格（dataclass 树 vs 命令行参数）各适合什么场景。
- **Muon 的源头**：读 [muon.py:L1](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/muon.py#L1) 注明的 KellerJordan/Muon 仓库与 Keller Jordan 的博客文章（链接在 [muon.py:L50](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/muon.py#L50)），那里有正交化加速的完整实验叙事；再看 modded-nanogpt 的 speedrun 记录，理解"为什么快"的经验证据。
- **配置考古**：diff 对比 `olmocr/train/configs/v0.2.0/` 下的 `qwen25_vl_olmocrv2_1epoch_muon2e-5.yaml`、`..._muon6e-6.yaml`、`..._muon2e-6.yaml` 三份同结构配置——这是同一模型的一组学习率扫描实验，观察 Muon 学习率从 2e-5 到 2e-6 的收敛轨迹如何在配置里留下痕迹；再对比 v0.2.0 与 v0.5.0 的 pipeline 演变（v0.5.0 多了过滤与数据增强 step）。
- **动手延伸**：若你已完成第 5 节的综合实践，可以尝试给 4.5 的 demo 模型加一个 LoRA 适配器（`peft`），然后对照 [train.py:L468-L470](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L468-L470) 思考：为什么 LoRA 的低秩增量矩阵在语义上不适合正交化——把答案讲给别人听，是检验理解的最好方式。
