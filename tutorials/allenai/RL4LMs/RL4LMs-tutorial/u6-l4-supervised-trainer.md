# 第 6 单元 · 第 4 讲：监督训练基线：SupervisedTrainer

在前三讲里，我们已经拆开了 `OnPolicyTrainer` 的装配车间（u6-l1）、七大注册表（u6-l2）和 Tracker/warm start 机制（u6-l3）。但 RL4LMs 的入口脚本里其实藏着**两条**训练路径：`alg.id` 里只要含 `supervised` 子串，整条 RL 流水线（环境、奖励、rollout）就全部退场，换成一套对 HuggingFace `Trainer` 的薄包装——这就是本讲的主角 `SupervisedTrainer`。

它不只是"顺手实现的另一个训练器"。README 明确说它是 **for benchmarking purposes**（用于对照基线），而所有 `*_on_supervised.yml` 配置（如 `t5_ppo_on_supervised.yml`）都把监督产出当作 RL 训练的起点。理解"先监督、再 RL"的衔接，是第 7 单元实战前的最后一块拼图。

## 1. 本讲目标

学完本讲，你应该能够：

1. 复述 `SupervisedTrainer` 的**分派条件**（子串匹配）与 `_setup` 装配流程，并说出监督路径与 RL 路径在"消费哪些配置块、查不查注册表、有没有断点续训"上的三个差异。
2. 讲清 `get_datasets_for_causal` / `get_datasets_for_seq2seq` 如何把 `Sample` 摊平成训练行，以及 causal 与 seq2seq 两条 `tokenize + collator` 路线的本质区别（labels 由谁生成、prompt 是否计入损失）。
3. 解释 `EvalCallack`（注意拼写）如何挂在 HF Trainer 的 `on_log` 钩子上，监督产出的模型文件如何经 `model_name` 衔接进 `*_on_supervised` 的 RL 配置，以及"先监督再 RL"为什么能显著改善稀疏奖励下的 RL 训练。

## 2. 前置知识

**SFT 与 RL 的信号差异（回顾 u1-l1）。** 监督微调（SFT）拿得到"逐 token 标准答案"，损失是标准的自回归交叉熵——对每个参考 token \( y_t \) 在给定前缀条件下求最大似然：

\[ \mathcal{L}_{\text{SFT}}(\theta) = -\frac{1}{N}\sum_{i=1}^{N}\sum_{t=1}^{|y_i|} \log p_\theta\!\left(y_{i,t}\mid x_i,\; y_{i,<t}\right) \]

而 RL 微调只有 episode 结束时的一次性打分（稀疏奖励），需要在"没有逐步标签"的前提下靠策略梯度摸索。本讲的监督路径就是实现上面这条 SFT 损失的那条流水线。

**HuggingFace `Trainer` 五件套（若你没用过 HF Trainer，先补这一段）。**

| 组件 | 作用 | 在本讲的对应物 |
| --- | --- | --- |
| `TrainingArguments` | 训练超参（batch size、epoch、学习率、输出目录……） | YAML `alg.training_args` 直接展开传入 |
| `Trainer` | 训练循环引擎：组 batch、前向、反传、记录日志 | `SupervisedTrainer._trainer` |
| `Dataset.map` | 对数据集逐批做预处理（这里就是 tokenize） | `_tokenized_dataset` |
| `DataCollator` | 把单条样本组装成张量 batch（动态 padding、造 labels） | causal/seq2seq 二选一 |
| `TrainerCallback` | 训练事件钩子（这里用来做周期评估） | `EvalCallack` |

**监督路径只吃 4 个配置块。** RL 路径的 `OnPolicyTrainer` 吃 6 块（tokenizer、reward_fn、datapool、env、alg、train_evaluation）；监督路径没有环境与奖励的概念，因此只收 tokenizer、datapool、alg、train_evaluation 四块。

**前置讲义**：u6-l1（OnPolicyTrainer 装配流程）、u2-l1（`Sample` 与 `TextGenPool`）、u3-l3（`evaluate_on_samples` 评估管线）。本讲会多次与 u6-l1 对照。

## 3. 本讲源码地图

| 文件 | 本讲关注的角色 |
| --- | --- |
| [scripts/training/train_text_generation.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py) | 唯一入口，L37-L44 的子串分派是两条路径的岔路口 |
| [rl4lms/envs/text_generation/training_utils.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py) | `SupervisedTrainer` 类；与 RL 路径共享的 `build_tokenizer` / `build_datapool` 工厂 |
| [rl4lms/envs/text_generation/utils_supervised.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/utils_supervised.py) | 监督专用工具箱：数据集构造、tokenize、生成、评估回调（本讲主战场） |
| [rl4lms/envs/text_generation/logging_utils.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py) | `save_auto_model` 落盘监督产出的模型；`checkpoint_base_path` 是 HF checkpoint 的 output_dir |
| [rl4lms/envs/text_generation/test_datapool.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_datapool.py) | `dummy_pool` 的实现——它的 `references=[]` 正是"合成任务不能直接监督训练"的原因 |
| [scripts/training/task_configs/summarization/t5_supervised.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_supervised.yml) | 监督训练的参考配置 |
| [scripts/training/task_configs/summarization/t5_ppo_on_supervised.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_ppo_on_supervised.yml) | RL 接续监督产出的参考配置（本讲实践的主对照材料） |
| [README.md](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md) | L128 官方定位：监督训练器用于 benchmarking，warm start 模型已上传 HF Hub |

## 4. 核心概念与源码讲解

本讲拆成三个最小模块：**分派条件与装配**、**数据集构造与 tokenize**、**评估回调与 warm start 衔接**。

### 4.1 分派条件与装配：一个 `alg.id`，两条训练路径

#### 4.1.1 概念说明

入口脚本里两条路径的分派只看一件事：`config["alg"]["id"]` 这个字符串**是否包含 `supervised` 子串**。注意这是子串匹配而非全等比较——`supervised`、`my_supervised_v2` 都会走进监督路径，反过来这也意味着该字段在监督路径下只是一个"分派标签"，**不进任何注册表**。

这一点与 RL 路径形成鲜明对比：`OnPolicyTrainer` 的 `alg.id` 会在 `build_alg` 里查 `AlgorithmRegistry` + `WrapperRegistry` 两张表（u6-l1、u6-l2）；而监督路径的 `_setup` 直接从 `alg_config` 字典按键取值（`model_type`、`model_name`、`training_args`、`generation_kwargs`），全程没有一次 `Registry.get` 调用。可以概括为：

> RL 路径的 `alg.id` 是"注册表 id"，监督路径的 `alg.id` 是"路由标签"。

第二个关键差异是**配置块数量**：监督 YAML 顶层只有四个键，缺了 `reward_fn` 与 `env`。这不报错的原因很朴素——入口脚本只在 `else` 分支里才会访问这两个键。

第三个差异是**断点续训**：`OnPolicyTrainer` 继承了 `TrainerWarmStartMixin`（u6-l3 的三层 mixin），而 `SupervisedTrainer` 是一个没有任何基类的普通类——监督路径没有 warm start 机制，中途断掉只能重跑（HF `Trainer` 自身虽支持 `resume_from_checkpoint`，但这里 `self._trainer.train()` 是无参调用，未启用）。

#### 4.1.2 核心流程

```
入口脚本 main()
 ├─ yaml.safe_load 读配置（四块监督配置没有 reward_fn/env 也没关系）
 ├─ Tracker(...)                        # 结果目录、工件落盘
 └─ if "supervised" in config["alg"]["id"]:   # 子串匹配分派
      SupervisedTrainer(tokenizer/datapool/alg/train_evaluation 四块, tracker)
        └─ _setup() 装配：
             ① build_tokenizer        ← 复用 RL 路径的同一份工厂
             ② build_datapool         ← 同上；train split 携带权重元组
             ③ 按 model_type 选 数据集构造器 + tokenize 函数
             ④ 按 model_type 选 AutoModelForCausalLM / AutoModelForSeq2SeqLM 加载
             ⑤ 构造 EvalCallack（验证集评估回调）
             ⑥ TrainingArguments(**training_args)（强制注入 output_dir、随机 seed）
             ⑦ 按 model_type 选 DataCollator
             ⑧ HF Trainer(...) 组装完成
      trainer.train_and_eval()
```

#### 4.1.3 源码精读

**分派点。** [train_text_generation.py:L37-L44](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py#L37-L44) 是岔路口本身：`"supervised" in config["alg"]["id"]` 为真时把四个配置块交给 `SupervisedTrainer`；为假时才在 [L45-L54](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py#L45-L54) 里访问 `config["reward_fn"]` / `config["env"]` 并构造 `OnPolicyTrainer`。所以监督 YAML 少写两个顶层键完全合法。

**构造即装配。** [training_utils.py:L230-L242](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L230-L242) 的 `__init__` 只是存下五个配置引用，随即调用 `self._setup()`——与 `OnPolicyTrainer` 相同的"构造即装配"风格（对比 [L126](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L126) 的 `class OnPolicyTrainer(TrainerWarmStartMixin)`，注意 `SupervisedTrainer` 没有基类）。

**装配车间 `_setup`。** [training_utils.py:L259-L278](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L259-L278)：先复用 RL 路径的 [build_tokenizer（L34-L43）](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L34-L43) 与 [build_datapool（L58-L76）](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L58-L76)——这两份代码在两条路径间一字不差地共享，是"四大构建块"模块化的直接红利。随后 4 处按 `self._alg_config["model_type"] == "causal"` 分叉：数据集构造器（`get_datasets_for_causal` / `get_datasets_for_seq2seq`）、tokenize 函数（`tokenize_causal` / `tokenize_seq2seq`，用 `partial` 绑定 tokenizer 后交给 `Dataset.map`）、模型类（`AutoModelForCausalLM` / `AutoModelForSeq2SeqLM`）、collator（见 4.2）。[L277](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L277) 无条件调用 `self._model.parallelize()`——这是 HF 模型的模型并行钩子，在多 GPU 环境下对 T5/GPT-2 这类支持的模型按层切分；单卡/无卡环境的行为取决于 transformers 版本，**待本地验证**（RL 路径里对应的则是策略配置项 `apply_model_parallel`，见 u4-l2）。

[training_utils.py:L280-L294](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L280-L294)：`max_prompt_length` 默认取 `tokenizer.model_max_length`（监督路径没有 env 块，所以长度参数从 tokenizer 块的 `max_length` 读，缺省即模型上限）；若模型是 causal 且 `max_prompt_length + max_new_tokens` 超过模型上限，就把生成空间预留出来（减去 `max_new_tokens`）——与 RL 路径里"max_prompt_length 必须与生成长度自洽"是同一条纪律。接着构造 `EvalCallack`（4.3 精读）。

[training_utils.py:L295-L306](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L295-L306)：装配收尾。注意两处硬注入：

- `train_args["output_dir"] = self._tracker.checkpoint_base_path`——HF Trainer 的 checkpoint 统一写进实验目录下的 `checkpoints/`；
- `train_args["seed"] = np.random.randint(1e+2)`——**每次运行随机生成 0~99 的种子**。代码注释只写了 `# random seed`，但它的实际含义是：监督训练默认**不可复现**，两次运行结果会不同，做基线对比时务必留意。

最后组装 HF `Trainer`：模型、tokenizer、训练参数、collator、tokenized 数据集、回调列表 `[self._eval_callback]`。

#### 4.1.4 代码实践

**实践目标**：不看答案，把 `t5_supervised.yml` 的 `alg` 块每个键映射到 `_setup` 中消费它的代码行，验证你已掌握装配链。

**操作步骤**：

1. 打开 [t5_supervised.yml 的 alg 块（L12-L30）](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_supervised.yml#L12-L30)，逐键抄下来：`id`、`training_args.*`、`model_type`、`model_name`、`generation_kwargs.*`。
2. 在 [training_utils.py 的 `_setup`（L259-L306）](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L259-L306) 里找到每个键被读取的那一行，填进表格。
3. 做两个纯推演（不需要运行）：
   - 把 `alg.id` 改成 `supervised_v2`（只改你自己复制出来的 YAML 副本，不动仓库），入口脚本会走哪条路径？依据是哪一行代码？
   - 一个 `alg.id: ppo` 的 YAML 若漏写 `reward_fn` 顶层键，会在哪一行、以什么方式失败？

**参考映射表**（答案）：

| YAML 键 | 消费位置 | 用途 |
| --- | --- | --- |
| `alg.id` | [train_text_generation.py:L37](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py#L37) | 子串分派（不查注册表） |
| `alg.model_type` | [training_utils.py:L264-L274](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L264-L274)、L299-L300 | 四处分叉：数据集构造器 / tokenize / 模型类 / collator |
| `alg.model_name` | [training_utils.py:L276](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L276) | `from_pretrained` 的初始模型 |
| `alg.training_args` | [training_utils.py:L295-L298](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L295-L298) | 展开成 `TrainingArguments`（output_dir/seed 被覆盖） |
| `alg.generation_kwargs` | [training_utils.py:L275](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L275) | 评估期生成参数（4.3） |
| `train_evaluation.eval_batch_size` | [training_utils.py:L278](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L278) | 评估生成的 batch 大小（必填键） |
| `train_evaluation.metrics` | [training_utils.py:L261](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L261) | 评估指标配置（可缺省，见 4.3） |

**预期结果**：`supervised_v2` 仍走监督路径（L37 只做子串判断）；`ppo` 缺 `reward_fn` 会在 [train_text_generation.py:L48](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py#L48) 以 `KeyError: 'reward_fn'` 失败（fail-fast，符合 u1-l3 建立的"拼错在装配阶段即报错"纪律）。

#### 4.1.5 小练习与答案

1. **为什么监督 YAML 顶层不写 `reward_fn`、`env` 也不报错？** 入口脚本对这两个键的访问只发生在 `else` 分支（RL 路径）；监督分支根本不碰它们。
2. **监督路径的 `alg.id` 与 RL 路径的 `alg.id` 语义有何不同？** RL 路径是注册表 id（要查 `AlgorithmRegistry`/`WrapperRegistry`）；监督路径只是子串路由标签，`_setup` 全程不查任何注册表。
3. **`SupervisedTrainer` 中断后能像 RL 路径那样从 checkpoint 续训吗？** 不能。它没有继承 `TrainerWarmStartMixin`，`_setup` 里也没有 `load_trainer_state`；HF `Trainer` 的续训能力（`resume_from_checkpoint`）也未被启用（`train()` 无参调用）。

### 4.2 数据集构造与 tokenize：把 `Sample` 摊平成带标签的数据集

#### 4.2.1 概念说明

RL 路径里，`Sample` 是**环境初始状态**——交给 `TextGenEnv.reset` 去逐步生成；监督路径里，`Sample` 是**标准答案**——摊平成 `(输入 → 标签)` 的训练行一次性学习。摊平规则是：**每个样本的每条参考答案各生成一行**。若某数据集第 \( i \) 条样本有 \( r_i \) 条 references，则训练行数为：

\[ R = \sum_{i} r_i \]

两条族路线的差异集中在"标签从哪来"：

- **causal 族**：prompt 与参考直接**字符串拼接**成单列 `content`；`tokenize_causal` 只产出 `input_ids`，**没有 labels**。labels 由 `DataCollatorForLanguageModeling(mlm=False)` 在组 batch 时补：复制 `input_ids`、把 pad 位改成 -100（损失忽略）。这意味着 causal 监督损失**同时覆盖 prompt 和参考答案**——不像现代 SFT 惯例那样只对 completion 计损失。
- **seq2seq 族**：两列 `input_text` / `output_text` 分别进编码器与解码器；`tokenize_seq2seq` 用 `as_target_tokenizer` 单独编码目标产出 `labels`；`DataCollatorForSeq2Seq` 负责动态 padding 并把 labels 中的 pad 位改成 -100。

一个重要的**陷阱**：合成任务的 `dummy_pool`（`TestTextGenPool`）造的样本 `references=[]`。摊平规则下这会产生 **0 行训练数据**——空数据集没法监督训练。所以本讲的实践必须用带参考答案的真实/自备数据，这正是任务书里"合成任务**或**小数据"要选后者的原因。

#### 4.2.2 核心流程

```
build_datapool（与 RL 路径共享）
   └─ train split: [(sample, weight), ...]   ← 元组列表
        │
        ▼ 按 model_type 分叉
causal: get_datasets_for_causal            seq2seq: get_datasets_for_seq2seq
   每条 ref 一行: content = prompt + ref       每条 ref 一行: (input_text, output_text)
   Dataset.from_dict({"content": ...})         Dataset.from_dict(两列)
        │                                            │
        └──────────────┬─────────────────────────────┘
                       ▼
        Dataset.map(tokenize_*, batched=True, remove_columns=原列)
                       ▼
        HF Trainer + DataCollator（causal: 造 labels；seq2seq: 动态 padding）
```

注意一个实现细节：[training_utils.py:L264-L268](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L264-L268) 传给 `get_datasets_for_*` 的其实是 `samples_by_split["train"]`——一个 `(sample, weight)` 元组的**列表**，而函数签名声称参数类型是 `TextGenPool`。两处都能 `for sample, _ in ...` 解包，所以恰好兼容；这个类型注解是误导性的，读代码时不要被它带偏。

#### 4.2.3 源码精读

**causal 摊平。** [utils_supervised.py:L150-L163](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/utils_supervised.py#L150-L163)：双层循环——外层遍历样本、内层遍历 `sample.references`，把 `sample.prompt_or_input_text + ref` 拼成一条文本。注意**没有加分隔符**：`cnn_daily_mail` 的 prompt 带前缀 `"Summarize: "` 且以空格结尾，靠这个空格充当软分隔；换一个数据池时要自查拼接的可读性。`references` 为空的样本在这里被静默跳过（0 行）。

**seq2seq 摊平。** [utils_supervised.py:L166-L181](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/utils_supervised.py#L166-L181)：同样的每参考一行，但保留输入/目标的两列结构，与 seq2seq 策略"prompt 进编码器、context 进解码器"的结构（u4-l3）一一对应。

**causal tokenize。** [utils_supervised.py:L184-L189](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/utils_supervised.py#L184-L189)：只调 `tokenizer(item["content"], truncation=True)`（截断到 `model_max_length`，无 padding——padding 交给 collator 按批动态做，这与 RL 路径"定长预 padding"是两种取舍），返回里**只有 `input_ids`**。labels 的缺口由 [training_utils.py:L299-L300](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L299-L300) 选择的 `DataCollatorForLanguageModeling(self._tokenizer, mlm=False)` 在批次级别补齐：labels = input_ids 的副本、pad 位替换为 -100。

**seq2seq tokenize。** [utils_supervised.py:L192-L206](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/utils_supervised.py#L192-L206)：输入正常编码；目标在 `tokenizer.as_target_tokenizer()` 上下文里编码（这是 transformers 4.18 时代的旧 API，对 T5 这类模型允许目标侧使用独立的词表处理），产出 `model_inputs["labels"]`。随后 `DataCollatorForSeq2Seq` 负责把变长样本 pad 成张量并把 labels 中的 pad 位改成 -100。

**dummy_pool 为何不能监督训练。** [test_datapool.py:L6-L12](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_datapool.py#L6-L12)：`Sample(..., references=[])`——摊平后训练集为空。

#### 4.2.4 代码实践

**实践目标**：不启动完整训练，离线验证"摊平规则 + labels 来源"这两个最容易想错的点。

**操作步骤**：

1. 确认本地已 `pip install -e .`（依赖 transformers==4.18 系列，u1-l1）。
2. 新建一个独立脚本（**示例代码**，不放入仓库源码目录），手工构造 3 条样本——其中一条给 2 条参考、一条给 1 条参考、一条不给参考：

```python
# 示例代码：offline_check_dataset.py（放你自己的目录，勿写进仓库）
from rl4lms.data_pools.text_generation_pool import Sample
from rl4lms.envs.text_generation.utils_supervised import (
    get_datasets_for_causal, get_datasets_for_seq2seq,
    tokenize_causal, tokenize_seq2seq)

samples = [
    Sample(id=0, prompt_or_input_text="写一句问候：", references=["你好呀", "你好朋友"]),
    Sample(id=1, prompt_or_input_text="写一句告别：", references=["再见啦"]),
    Sample(id=2, prompt_or_input_text="写一句废话：", references=[]),   # 空参考
]
ds = get_datasets_for_causal(samples)          # 传元组列表，见 4.2.2 的说明
print("行数 =", len(ds), "列 =", ds.column_names)   # 预期 3 行（2+1+0）
print(ds["content"])
```

3. 接一个 tokenizer 继续验证 tokenize 与拼接（**示例代码**续）：

```python
from transformers import AutoTokenizer
tok = AutoTokenizer.from_pretrained("gpt2")
item = {"content": ds["content"][0]}
out = tokenize_causal(item, tok)
print("keys =", list(out.keys()))               # 预期只有 input_ids，没有 labels
print(tok.decode(out["input_ids"]))             # 预期 = "写一句问候：你好呀"
```

**需要观察的现象**：

- 行数 = 各样本参考数之和（3 行），空参考样本被静默跳过；
- `tokenize_causal` 输出里没有 `labels`；
- 解码结果即 `prompt + ref` 的直接拼接，中间没有任何分隔符。

**预期结果**：如上三条。`get_datasets_for_seq2seq` 的验证可以自行补做（预期产出 `input_text`/`output_text` 两列）。
若你的环境未安装依赖，步骤 2-3 标注**待本地验证**——第 1 步的摊平规则也可以纯靠读代码完成。

#### 4.2.5 小练习与答案

1. **一个样本有 3 条 references，会产生几行训练数据？** 3 行。causal 与 seq2seq 都是"每参考一行"。
2. **causal 路径 `tokenize_causal` 的输出里为什么没有 labels？** labels 延迟到 `DataCollatorForLanguageModeling(mlm=False)` 在批次组装时生成（复制 input_ids、pad 位置 -100）。
3. **用 `dummy_pool` 跑监督训练会发生什么？** `references=[]` → `get_datasets_for_*` 产出空数据集 → HF Trainer 无训练样本，训练无法正常进行（具体报错形式取决于 HF Trainer 对空数据集的处理，待本地验证）。
4. **causal 监督损失对 prompt 部分也计损失，这件事的利弊？** 利：实现极简，只靠一个 collator 搞定；弊：模型被同时训练"复述 prompt"，与现代 SFT 只对 completion 计损失的做法相比会稀释任务信号。

### 4.3 评估回调与 warm start 衔接

#### 4.3.1 概念说明

监督路径的评估有**两层**：

1. **显式两拍**：`train_and_eval` 在训练前（epoch=0）与训练后（epoch=num_train_epochs）各评一次 val + test，训练前那一拍给出"基线数字"。
2. **回调评估**：`EvalCallack`（类名拼写少了个 b，grep `EvalCallback` 会扑空）挂在 HF `Trainer` 的 `on_log` 钩子上——HF Trainer 每累计 `logging_steps` 个优化步输出一次日志，每次都会触发对 val split 的完整生成+打分。所以监督训练的"周期评估频率"由 `training_args.logging_steps` 决定，这与 RL 路径的 `eval_every`（u6-l1）是两套完全不同的旋钮。

评估的执行体是 `utils_supervised.evaluate_on_samples`——它与 RL 路径的 `evaluation_utils.evaluate_on_samples`（u3-l3）是**平行的两套实现**：`training_utils.py` 用别名导入消歧（`import ... as evaluate_supervised`）。两套管线结构相似（生成 → 打分 → 落盘），但监督版直接调用**原生** `model.generate`——全仓库只在 RL 策略类里调用过 `override_generation_routines` 补丁（u4-l4），监督路径不碰它，因为监督训练不需要每步 raw logits。另一个与 u4-l4 一脉相承的细节：causal 模型的 `min_length` 需要加上 prompt 长度才符合"至少生成 N 个 token"的语义，监督版的 `generate` 保留了同一修正。

**warm start 衔接**是本模块的重头戏。训练结束后 `tracker.save_auto_model(self._model)` 把语言模型存到 `{实验目录}/model/`；而 `*_on_supervised.yml`（如 [t5_ppo_on_supervised.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_ppo_on_supervised.yml)）把 `alg.policy.args.model_name` 指向这个监督产出——官方示例指向的是已上传 HF Hub 的监督 checkpoint（README L128："Supervised Warm start models are already uploaded to Huggingface Hub"）。注意 `model_name` 接受任何 `from_pretrained` 认识的东西：本地 `{实验目录}/model` 路径或 Hub id 都行。

为什么"先监督、再 RL"有效？三个理由：

1. **稀疏奖励下的探索**。指标奖励（episode 末的 METEOR/ROUGE）对只会输出乱码的通用 LM 几乎没有梯度信号；监督基座让 policy 从第一个 rollout 起就产出"像任务答案"的文本，奖励地形立刻可辨。
2. **KL 锚点更合理**。RL 的参考模型是 policy 的深拷贝（u4-l1）——`on_supervised` 之后，KL 惩罚的参照系从"通用预训练模型"变成"已学会任务的监督模型"，RL 只需在其邻域内做奖励优化，而不是背着巨大 KL 代价从通用分布跳到任务分布。
3. **公平基线**。监督训练器本身（README 说的 benchmarking purposes）给出 SFT 数字，供论文比较 SFT vs RL vs RL-on-SFT 三条曲线。

#### 4.3.2 核心流程

```
train_and_eval()
 ├─ ① _evaluate_on_datapools(epoch=0)            # 训练前: val + test，落"基线"预测与指标
 ├─ ② self._trainer.train()                       # HF Trainer 主循环
 │     └─ 每 logging_steps 步 → on_log → EvalCallack
 │          └─ 对 val split 生成 + 打分 → tracker 落盘
 ├─ ③ _evaluate_on_datapools(epoch=num_train_epochs)   # 训练后: val + test
 └─ ④ tracker.save_auto_model(self._model)        # 语言模型 → {实验目录}/model/
        │
        ▼  （衔接点：模型文件离开监督实验目录）
*_on_supervised.yml:  alg.policy.args.model_name → "{实验目录}/model" 或 Hub id
        │
        ▼
RL 训练: policy 与 ref 三网络均从监督 checkpoint 初始化（ref = policy 深拷贝）
```

#### 4.3.3 源码精读

**训练主循环。** [training_utils.py:L308-L322](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L308-L322)：三拍评估 + 末尾存模型的骨架与 RL 版 [L194-L222](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L194-L222) 高度对称——连注释 `# save model here - we save only the language model` 都一字不差；区别是 RL 版存 `self._alg.policy.get_language_model()`（策略里的主干，u6-l1），监督版直接存 `self._model`（它本来就是纯 LM）。

**评估回调。** [utils_supervised.py:L120-L147](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/utils_supervised.py#L120-L147)：`on_log` 从 `kwargs` 里 `pop("model")` 拿到正在训练的模型，对 `self._val_samples` 调 `evaluate_on_samples`。注意传入的"epoch"是 HF `state.epoch`——它是**浮点进度**（如 0.34），所以中途评估落盘的文件名会是 `epoch_0.34_val_split_predictions.json` 这种形式；训练前/后两拍分别用整数 0 和 `num_train_epochs`。

**评估管线。** [utils_supervised.py:L22-L45](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/utils_supervised.py#L22-L45)：先生成（`generate_on_samples`）、再打分（`compute_metrics`）、最后经 tracker 落盘预测 json 与指标 jsonl。[compute_metrics（L209-L253）](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/utils_supervised.py#L209-L253) 与 RL 路径的一个实现差异：这里每次评估时才从 `MetricRegistry` 现场 `get` 实例化指标（RL 路径在 `build_metrics` 里一次性建好对象传入）；且 `metrics_config_dict is None` 时**跳过打分只落预测**——所以 `train_evaluation.metrics` 在监督配置里可以整体省略。

**生成函数。** [utils_supervised.py:L63-L117](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/utils_supervised.py#L63-L117)：原生 `model.generate`，`padding="max_length"` 按 `max_prompt_length` 定长编码 prompt；[L84-L89](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/utils_supervised.py#L84-L89) 的 causal `min_length` 修正与 u4-l4 同源；[L91-L96](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/utils_supervised.py#L91-L96) 硬编码了 `model.encoder` / `model.transformer` 两个属性名来找 `first_device`——对 T5/GPT-2 家族成立，换其它架构要留意。

**`post_processing_fn` 必须存在。** [utils_supervised.py:L256-L292](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/utils_supervised.py#L256-L292) 的 `generate_on_samples` 用 `generation_kwargs.pop("post_processing_fn")` 无条件弹键——监督 YAML 的 `generation_kwargs` 里**必须**写这个键（值可以是 `null`），否则评估一启动就 `KeyError`（[t5_supervised.yml:L30](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_supervised.yml#L30) 就写着 `post_processing_fn: null`）。这也是 u3-l3 说"后处理器目前只在监督评估路径生效"的具体代码位置。

**模型落盘。** [logging_utils.py:L150-L153](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L150-L153)：`save_auto_model` 把模型 `save_pretrained` 到 `{run_path}/model`；而 HF Trainer 自己的 checkpoint 走 `output_dir`=[checkpoint_base_path（L154-L156）](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L154-L156) 即 `{run_path}/checkpoints`。

**两份配置的衔接现场。** 监督侧：[t5_supervised.yml:L12-L30](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_supervised.yml#L12-L30)——`id: supervised`、`model_type: seq2seq`、`model_name: t5-base`、`training_args`（16 的 batch、2 个 epoch、cosine 调度）、`generation_kwargs`（含 `post_processing_fn: null`）。RL 侧：[t5_ppo_on_supervised.yml:L37-L47](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_ppo_on_supervised.yml#L37-L47)——`policy.id: seq2seq_lm_actor_critic_policy`，而 [L40](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_ppo_on_supervised.yml#L40) 的 `model_name: rajkumarrrk/t5-base-fine-tuned-on-cnn-dm` 正是监督训练产出的 Hub checkpoint。衔接就这么一行：**监督 YAML 的"入口 `model_name`"与 RL YAML 的"policy `model_name`"通过磁盘/Hub 上的模型文件握手**。

#### 4.3.4 代码实践（本讲主实践）

**实践目标**：完成任务书的两件事——(a) 对照阅读两份 YAML，写清 `model_name` 的衔接方式；(b) 在小数据上跑通一次监督训练并记录评估输出。

**第一部分：对照阅读（零运行）。**

对照 [t5_supervised.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_supervised.yml) 与 [t5_ppo_on_supervised.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/summarization/t5_ppo_on_supervised.yml)，回答四个问题（参考答案见下）：

1. 监督配置的哪个产出会成为 RL 配置的哪个输入？
2. 官方示例为什么写 Hub id `rajkumarrrk/t5-base-fine-tuned-on-cnn-dm` 而不是本地路径？
3. `on_supervised` 之后，RL 的 KL 参考模型（ref）是什么？这如何改变 KL 惩罚的含义？
4. RL 配置里 `reward_fn: meteor`——监督配置里有对应物吗？为什么？

**参考答案**：(1) 监督训练末尾 `save_auto_model` 存到 `{实验目录}/model/` 的语言模型，衔接为 RL 配置 `alg.policy.args.model_name`；(2) README L128 说明官方把 warm start 模型上传到了 HF Hub，方便任何人复用，免于先跑一遍 CNN DailyMail 监督训练；用本地路径同样可行；(3) ref 是 policy 的深拷贝（u4-l1），policy 从监督 checkpoint 初始化，因此 ref 也是该 checkpoint——KL 的参照系从"通用 t5-base"变成"任务已学会的监督模型"，KL 惩罚约束的是"别偏离你已会的任务分布"；(4) 没有对应物——监督学习不需要奖励，它的"目标"就是逐 token 的参考答案。

**第二部分：小数据监督训练。**

由于 `dummy_pool` 参考为空（4.2），请使用你在 u2-l1 实践里自备的 `MyDataPool`（10~20 条带参考答案的样本；没有就现场编 12 条）。新建一个驱动脚本（**示例代码**，放在你自己的目录）：

```python
# 示例代码：run_my_supervised.py —— 自定义数据池必须先注册再构造 Trainer（u6-l2）
import yaml
from rl4lms.envs.text_generation.registry import DataPoolRegistry
from my_pools import MyDataPool          # 你在 u2-l1 实现的数据池（带 references）
DataPoolRegistry.add("my_data_pool", MyDataPool, {})

from rl4lms.envs.text_generation.logging_utils import Tracker
from rl4lms.envs.text_generation.training_utils import SupervisedTrainer

with open("my_supervised.yml") as fp:
    config = yaml.safe_load(fp)
tracker = Tracker("/tmp/rl4lms_results", config, "u6l4", "sup_demo", None, False)
trainer = SupervisedTrainer(
    tokenizer_config=config["tokenizer"],
    datapool_config=config["datapool"],
    alg_config=config["alg"],
    train_eval_config=config["train_evaluation"],
    tracker=tracker,
)
trainer.train_and_eval()
```

配套的最小 YAML（**示例配置**，注意 `generation_kwargs` 里必须有 `post_processing_fn` 键）：

```yaml
# 示例配置：my_supervised.yml
tokenizer:
  model_name: gpt2
  padding_side: left
  pad_token_as_eos_token: true

datapool:
  id: my_data_pool        # 上面刚注册的自定义池，三个 split 都能 prepare
  args: {}

alg:
  id: supervised          # 子串匹配即可命中监督路径
  model_type: causal
  model_name: gpt2
  training_args:
    per_device_train_batch_size: 4
    num_train_epochs: 1
    logging_steps: 1      # 每步触发一次 on_log 评估，便于观察回调
  generation_kwargs:
    do_sample: true
    max_new_tokens: 20    # causal 必填：_setup 要用它预留 prompt 长度
    post_processing_fn: null

train_evaluation:
  eval_batch_size: 4
  # metrics 可整体省略：compute_metrics 对 None 只落预测不打分
```

**运行**：`python run_my_supervised.py`。

**需要观察的现象与预期结果**：

1. 训练开始前的"基线评估"：`/tmp/rl4lms_results/u6l4/sup_demo/` 下出现 `epoch_0_val_split_predictions.json`、`epoch_0_test_split_predictions.json`（内容是未训练 gpt2 的胡乱续写）。
2. HF Trainer 每 `logging_steps` 步打一行训练 loss；同时（因 `logging_steps: 1`）每个优化步都会看到一次评估——中途落盘的文件名 epoch 是**浮点数**（如 `epoch_0.33_val_split_predictions.json`），印证 4.3.3 说的 `state.epoch` 语义。
3. 训练后一拍：`epoch_1_val/test_split_predictions.json`，生成文本应比 `epoch_0` 更"像参考答案"（小数据 + 1 epoch 只会有微弱变化，属正常）。
4. `{实验目录}/model/` 出现监督产出的语言模型文件（`config.json`、`pytorch_model.bin` 等）——这就是衔接给 RL 的产物。
5. 若省略了 `metrics`，则不会有指标计算，`*_split_metrics.jsonl` 里每次评估只追加含 epoch/split 的空记录；若想看指标，把合成任务用的 `increasing_numbers` 指标或 `meteor` 加进 `metrics` 列表即可（同样需要 `MetricRegistry` 认识的 id）。

**无法确定运行结果的项**：CPU-only 环境下 `self._model.parallelize()`（[L277](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L277)）的行为与整段训练耗时——**待本地验证**；若该行在无卡环境报错，本实践退化为第一部分的对照阅读 + 4.2.4 的离线脚本，不影响学习目标。

#### 4.3.5 小练习与答案

1. **监督训练的周期评估频率由哪个参数控制？与 RL 路径的哪个参数对位？** 由 `training_args.logging_steps` 控制（`on_log` 钩子）；对位 RL 路径的 `train_evaluation.eval_every`。两者机制完全不同：一个是 HF 日志事件，一个是外层迭代计数取模。
2. **监督路径评估用的 `generate` 与 RL 路径策略的 `generate` 最大差异？** 监督路径用原生 HF `generate`（不需要逐步 raw logits）；RL 策略的模型类被打上 `override_generation_routines` 补丁（u4-l4），`generate` 返回每步 (raw, processed) logits 二元组。
3. **监督 YAML 的 `generation_kwargs` 漏写 `post_processing_fn` 会怎样？** `generate_on_samples` 评估时 `pop` 该键直接 `KeyError`，fail-fast。
4. **RL 版与监督版 `train_and_eval` 末尾都存"语言模型"，两者存的对象分别是什么？** RL 版存 `self._alg.policy.get_language_model()`（从 actor-critic 策略里剥出主干）；监督版存 `self._model` 本身（本来就是纯 LM）。

## 5. 综合实践

**综合任务：亲手走一遍"监督产出 → RL 接续"的完整衔接。**

这是把本讲三个模块串起来的收官任务，也是通向第 7 单元"接入新任务"的预演：

1. **准备数据与池**（承接 u2-l1 / u6-l2）：自备 12~20 条带 1~2 条参考答案的样本，实现 `MyDataPool.prepare`（train/val/test 三个 split 可用同一批数据的不同切片），`DataPoolRegistry.add` 注册。
2. **监督训练**：按 4.3.4 第二部分跑通一次监督训练（gpt2、1 epoch 即可），到 `{实验目录}/model/` 确认产出。
3. **写 RL 接续配置**（**示例配置**骨架，只列关键差异）：

```yaml
reward_fn:
  id: increasing_numbers        # 或任何适合你数据的奖励；没有现成的就自实现+注册（u3-l1）
datapool:
  id: my_data_pool
  args: {}
env:
  n_envs: 2
  args:
    max_prompt_length: 128
    max_episode_length: 20     # 与下面 max_new_tokens 对齐（u1-l3 纪律）
    terminate_on_eos: true
alg:
  id: ppo
  args: {n_steps: 128, batch_size: 64, n_epochs: 5}
  kl_div: {coeff: 0.01, target_kl: 0.2}     # 必填键（u6-l1）
  policy:
    id: causal_lm_actor_critic_policy
    args:
      model_name: /tmp/rl4lms_results/u6l4/sup_demo/model   # ← 衔接点：指向监督产出
      generation_kwargs: {do_sample: true, max_new_tokens: 20}
train_evaluation:
  eval_batch_size: 4
  n_iters: 2
  eval_every: 1
```

4. **运行并验收**：`python scripts/training/train_text_generation.py --config_path <上面的 yml> --base_path_to_store_results /tmp/rl4lms_results`。回答三个验收问题：
   - 日志里有没有出现 RL 训练正常启动的迹象（rollout 开始、`rollout_info.jsonl` 开始追加）？
   - 初始几条 `ep_rew` 与"从通用 gpt2 冷启动"相比是否更平稳（若你的奖励可量化）？
   - 训练前的基线评估预测文本，是否明显比未监督时的胡乱续写更贴近你的参考答案？

**约束与降级路径**：全流程需要 GPU 与本地依赖，跑不动时至少完成"监督产出的 `{实验目录}/model` 路径填进 RL 配置 `policy.args.model_name`"这一配置级衔接（纯文本工作，无需运行），并在笔记中标注其余步骤**待本地验证**。

## 6. 本讲小结

- **分派**：入口脚本用子串匹配 `"supervised" in alg.id` 切换到 `SupervisedTrainer`；监督路径的 `alg.id` 只是路由标签、不查任何注册表，只吃 4 个配置块，且没有 `TrainerWarmStartMixin`（无断点续训）。
- **装配**：`_setup` 与 RL 路径共享 `build_tokenizer` / `build_datapool`，其余围绕 HF `Trainer` 组装：`model_type` 在四处分叉（数据集构造器、tokenize、模型类、collator）；`output_dir` 与随机 seed 被硬注入——监督训练默认不可复现。
- **数据**：监督路径把 `Sample` 按"每条参考一行"摊平成数据集；causal 是"prompt+ref 拼接单列 + collator 事后造 labels（prompt 也计损失）"，seq2seq 是"两列 + `as_target_tokenizer` 编码 labels"；`dummy_pool` 因 `references=[]` 而无法监督训练。
- **评估**：两层——训练前/后各一次显式 val+test 评估，加上 `EvalCallack` 挂 `on_log`（频率由 `logging_steps` 决定，epoch 是浮点、体现在落盘文件名里）；评估走**原生** `generate`，与 RL 路径的补丁版评估是平行双轨；`generation_kwargs` 必须含 `post_processing_fn` 键。
- **衔接**：监督产出经 `save_auto_model` 落到 `{实验目录}/model/`，RL 配置用 `policy.args.model_name` 指向它完成"先监督、再 RL"；衔接后 KL 参考模型变成监督 checkpoint，稀疏奖励下的 RL 探索与 KL 锚点同时受益——这正是所有 `*_on_supervised.yml` 的设计动机。

## 7. 下一步学习建议

本讲补完了训练器的最后一块拼图，第 6 单元到此收束。接下来：

1. **进入第 7 单元**：u7-l1"从零接入一个新任务"会把你在这讲（以及 u2/u3/u6 全系列）练手的自定义数据池、奖励、指标组装成一次完整的端到端实战，本讲的 5 节综合实践就是它的直接预演。
2. **建议重读**：带着"两条路径"的视角回头看 [training_utils.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py) 里两个 trainer 的 `_setup` 并排阅读，体会"共享什么、分叉什么"——这是 RL4LMs 分层设计的最佳标本。
3. **延伸阅读**：想深挖监督路径的引擎，可对照 transformers 4.18 的 `Trainer`/`TrainerCallback`/`DataCollatorForLanguageModeling` 官方文档，理解本讲刻意没展开的细节（梯度累积、`save_strategy`、`as_target_tokenizer` 的 deprecated 历史）。
4. **论文对照**：若你正在读 RL4LMs 的论文，本讲的监督路径正是论文里 SFT 基线与 "RL on supervised warm start"（`*_on_supervised`）实验配置的实现出处。
