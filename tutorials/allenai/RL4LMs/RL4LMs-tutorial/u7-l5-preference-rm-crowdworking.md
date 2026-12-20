# 偏好奖励建模与众包数据

## 1. 本讲目标

学完本讲，你应该能够：

1. 说明**众包标注如何一步步变成奖励模型的训练数据**——likert（绝对评分）与 pairwise（成对比较）两类 MTurk 模板各自产出什么形状的数据、如何转化为打分模型的监督信号。
2. 读懂意图分类器脚本 `train_intent_classifier.py` / `evaluate_intent_classifier.py`：它如何从 DailyDialog 数据池构造 `(输入文本, 标签)`、用 HuggingFace Trainer 训练、发布到 Hub，再被 `intent_accuracy` 奖励与指标消费。
3. 掌握 `CommonGenPrefRM` 偏好奖励的**三个加权成分**——偏好分 P(good)、METEOR 分、概念缺失惩罚——以及它们的组合公式与默认行为。
4. 能够独立画出「人评数据 → 打分模型 → 奖励/指标 → 训练循环」的完整数据管线图。

本讲是奖励系统三部曲的收官：u3-l4 讲了「怎么用」学习型奖励，u7-l1 讲了「怎么接」新任务，本讲补上最上游的一环——**打分模型本身从哪来**。

## 2. 前置知识

本讲默认你已掌握以下前置内容（对应讲义 u3-l2、u3-l4、u7-l1），不再重复展开：

- **学习型奖励**：当训练目标写不出公式（"这句话常识吗？"）时，训练一个模型来打分。`LearnedBatchedRewardFunction`（注册 id `learned_reward`）取分类器 softmax 概率中 `label_ix` 所指类别的概率为分数。
- **稀疏批式奖励与回填机制**：学习型奖励都是 `BatchedRewardFunction`——`done=False` 时恒为 0，episode 结束后由 rollout 链路统一打分并回填；环境侧先以 `-inf` 占位。
- **meta_data 通道**：`Sample` 的第四字段 `meta_data` 携带任务附加信息，经 `info["meta_info"]` 一路传给奖励函数。
- **IntentAccuracy 奖励**：0.75 × 意图判对 + 0.25 × METEOR 塑形（dialog 任务的默认奖励）。

本讲会解释的几个新术语：

- **MTurk / HIT**：Amazon Mechanical Turk 是一个众包平台；HIT（Human Intelligence Task）是一条待完成的标注任务。请求者上传一个 HTML 模板和一批 CSV 输入，平台把 CSV 每行渲染进模板发给标注者，标注者提交表单后平台回收结果。
- **Likert 量表**：心理测量学中的绝对评分量表，这里指"1 到 5 打分"。
- **成对偏好（pairwise preference）**：给标注者看同一 prompt 下两个系统的输出 A/B，让它二选一。相对判断比绝对判断更容易保持标注一致性，且可直接转化为 good/bad 二元标签。
- **偏好模型（Preference Model, PM）**：在 good/bad 标签数据上微调的生成式模型，能对任意输入句输出 P(good)。

## 3. 本讲源码地图

| 文件 | 角色 |
|---|---|
| `scripts/crowdworking_templates/likert/*.html` | 5 个 MTurk Likert 评分模板（commongen / daily_dialogue / summarization / totto / IMDB_sentiment_completion），每个配一个 `*_example_input.csv` |
| `scripts/crowdworking_templates/pairwise/commongen_pairwise.html` | CommonGen 成对偏好模板，配 `commongen_pairwise_example_input.csv` |
| `scripts/reward-modeling/train_intent_classifier.py` | 意图分类器训练脚本（本讲的"训练站"） |
| `scripts/reward-modeling/evaluate_intent_classifier.py` | 意图分类器评估脚本（产出 classification_report） |
| `rl4lms/data_pools/custom_text_generation_pools.py` | `DailyDialog` 与 `CommonGen` 数据池——标签与 `meta_data` 的源头 |
| `rl4lms/envs/text_generation/preference_reward.py` | 偏好模型打分 API 与 `CommonGenPrefRM` 奖励 |
| `rl4lms/envs/text_generation/reward.py` | `IntentAccuracy` 奖励（消费端之一） |
| `rl4lms/envs/text_generation/metric.py` | `IntentAccuracyDailyDialog` 指标（消费端之二） |
| `rl4lms/envs/text_generation/registry.py` | 三个相关注册表条目 |
| `scripts/training/task_configs/dialog/gpt2_ppo.yml` | 意图分类器奖励的完整使用示例 |
| `scripts/training/task_configs/common_gen/t5_ppo_on_supervised.yml` | 偏好奖励的完整使用示例 |
| `rl4lms/envs/text_generation/alg_wrappers.py` | `compute_batched_rewards`——批式奖励回填入口（u3-l2 已精读，本讲只引用） |

README 对众包模板的官方定位（两种用途：人评自己的模型 / 给学习型奖励收集训练数据）：

- [README.md:294-296](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L294-L296) —— 官方说明这些模板既可用来评估自己模型的生成，也可用来给学习型奖励函数收集训练数据。

## 4. 核心概念与源码讲解

### 4.1 众包模板与标注流

#### 4.1.1 概念说明

RL 奖励的尽头是人类偏好。ROUGE、METEOR 这类 NLG 指标只是偏好的粗糙代理——CommonGen 里一句"语法完美但违背常识"的句子能拿很高的重合分。要得到真正对齐人类判断的奖励，需要：

1. **先有人评数据**：让真人给模型的输出打分或做两两比较。
2. **再训练打分模型**：把人评数据变成监督信号，微调出一个能批量打分的模型。
3. **最后包装成奖励**：把打分模型接进 u3-l4 讲过的 `BatchedRewardFunction` 框架。

第 1 步的工程载体就是本节要读的众包模板。RL4LMs 提供两类：

- **Likert 模板**：标注者对单条生成在 1~5 之间打分，按任务定制评分轴（例如 dialog 任务评"流畅/语法"和"质量/连贯"两轴，commongen 评"连贯/质量"和"常识性"两轴）。
- **Pairwise 模板**：标注者在同一概念集的两个生成 A/B 之间二选一。

一个重要的诚实观察：**仓库里的意图分类器并不是用这些模板标出来的数据训练的**。`intent_accuracy` 管线的人评来自 DailyDialog 数据集自带的 `act`（对话行为）标注——众包发生在数据集作者那一层，RL4LMs 直接复用。而 pairwise 模板产出的 good/bad 数据，才是 CommonGen 偏好模型（4.3 节）的训练来源（偏好模型本身的训练脚本不在仓库中，仓库只提供打分 API 与托管 checkpoint）。likert 模板则主要用于 GRUE 基准的人评环节。三条线索在本讲末尾的管线图（第 5 节）汇合。

#### 4.1.2 核心流程

一次众包标注流的完整生命周期：

```text
1. 导出候选：从 RL4LMs 评估产物（各 split 预测 json）抽取
   (prompt, machine_completion)，附 algorithm 列标记来源系统
2. 渲染 HIT：MTurk 把 CSV 每行填进 HTML 模板的
   ${prompt} / ${machine_completion} / ${choice_A} / ${choice_B} 占位符
3. 标注：likert → 移动滑块打 1~5 分；
        pairwise → 单选 A 或 B
4. 回收：平台返回结果 CSV（每个表单字段一列）
5. 清洗 → 转化为训练数据：
   likert 分数 → 回归 / 排序目标
   pairwise A/B → good/bad 二元标签
```

#### 4.1.3 源码精读

**（1）Likert 模板：daily_dialogue.html**

先看模板的骨架。表单提交到 MTurk 的回调地址：

- [scripts/crowdworking_templates/likert/daily_dialogue.html:160-165](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/crowdworking_templates/likert/daily_dialogue.html#L160-L165) —— 表单 `action` 指向 `https://www.mturk.com/mturk/externalSubmit`，即 MTurk 外部题目的标准提交端点；`assignmentId` 是隐藏字段，由平台注入。

标注者看到两块内容：对话上下文（只读）和待评分的系统生成（只读）：

- [scripts/crowdworking_templates/likert/daily_dialogue.html:166-183](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/crowdworking_templates/likert/daily_dialogue.html#L166-L183) —— `${prompt}` 与 `${machine_completion}` 两个占位符分别渲染"Dialogue context"和"System's generation"两个只读框。这两个名字就是 CSV 的列名——平台按列名把 CSV 值填进占位符。

评分轴的定义在说明书里：两个轴各配一个 1~5 的滑块：

- [scripts/crowdworking_templates/likert/daily_dialogue.html:98-112](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/crowdworking_templates/likert/daily_dialogue.html#L98-L112) —— 说明书告诉标注者要评两个轴：Fluency/Grammaticality（语法是否通顺）与 Quality/Coherence（下一句在对话上下文里是否连贯合理）。
- [scripts/crowdworking_templates/likert/daily_dialogue.html:184-208](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/crowdworking_templates/likert/daily_dialogue.html#L184-L208) —— 第一个滑块：`name="coherence"`，`type="range"`，`min=1 max=5 step=1`，默认值 3；每个分值都有锚点描述（5 分=语法完全正确流畅，1 分=严重错误几乎不可读），滑块下方的小字会随拖动实时更新。
- [scripts/crowdworking_templates/likert/daily_dialogue.html:209-234](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/crowdworking_templates/likert/daily_dialogue.html#L209-L234) —— 第二个滑块：`name="quality"`，同样是 1~5 的 range 控件。

注意一个命名小陷阱：第一个轴叫 Fluency/Grammaticality，但表单字段名是 `coherence`——读结果 CSV 时不要被字段名误导。

**（2）Likert 输入：daily_dialogue_example_input.csv**

- [scripts/crowdworking_templates/likert/daily_dialogue_example_input.csv:1](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/crowdworking_templates/likert/daily_dialogue_example_input.csv#L1) —— 表头三列：`prompt,machine_completion,algorithm`。前两列对应模板占位符，第三列不上传给标注者，是请求者自己的溯源列。
- [scripts/crowdworking_templates/likert/daily_dialogue_example_input.csv:2-10](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/crowdworking_templates/likert/daily_dialogue_example_input.csv#L2-L10) —— 示例行的 `algorithm` 列取值有 `zero_shot`、`base_ppo`、`supervised`、`supervised_nlpo`：**同一批待评文本来自多个不同系统**。这一点对"收集奖励训练数据"尤其关键——让打分模型见过多种策略的输出分布，而不是只见过单一系统的输出。

`prompt` 列的对话内容是带 HTML 标签的（`<p><b>Person 1: ...`），与数据池里纯文本 + `<EOU>` 分隔的格式不同——模板为了渲染双色对话做了富文本包装。

**（3）Pairwise 模板：commongen_pairwise.html**

- [scripts/crowdworking_templates/pairwise/commongen_pairwise.html:106-109](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/crowdworking_templates/pairwise/commongen_pairwise.html#L106-L109) —— 简化指示："读两个选项，选出更合常识、更完整、更通顺的那个；两个都差也必须选一个"——强制二选一保证每条样本都有监督信号。
- [scripts/crowdworking_templates/pairwise/commongen_pairwise.html:113-131](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/crowdworking_templates/pairwise/commongen_pairwise.html#L113-L131) —— 两个单选按钮共用 `name="explanation_option"`（单选组），值分别为 `1`（选 A）与 `2`（选 B）；`required` 属性强制必选；`${choice_A}` / `${choice_B}` 渲染两个候选句。

**（4）Pairwise 输入：commongen_pairwise_example_input.csv**

- [scripts/crowdworking_templates/pairwise/commongen_pairwise_example_input.csv:1](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/crowdworking_templates/pairwise/commongen_pairwise_example_input.csv#L1) —— 表头五列：`concept,choice_A,choice_B,choice_A_id,choice_B_id`。每行是同一组概念下两个系统的候选句。
- [scripts/crowdworking_templates/pairwise/commongen_pairwise_example_input.csv:2-5](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/crowdworking_templates/pairwise/commongen_pairwise_example_input.csv#L2-L5) —— 示例行的 `choice_A_id` / `choice_B_id` 取值为 `supervised` 或 `pref_model`：**被比较的正是"监督模型"和"偏好模型"两代系统的输出**——人评直接服务于迭代。

**（5）pairwise 数据如何变成偏好模型的训练数据**

对照打分 API 文件头的文档字符串——这就是偏好模型训练数据的样子：

- [rl4lms/envs/text_generation/preference_reward.py:1-11](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/preference_reward.py#L1-L11) —— 文档给出 `{"input": "a ceile overlooks a window on the ground floor.", "target": "good"}` 这样的样例：**pairwise 的 A/B 选择被整理成"输入句子 + good/bad 标签"**，用于微调 T5-11B（微调脚本本身不在仓库，见 4.3 节）。

#### 4.1.4 代码实践

**实践目标**：不运行任何代码，仅通过阅读模板与 CSV，掌握"一次标注任务由哪些字段构成"。

**操作步骤**：

1. 用文本编辑器打开 `scripts/crowdworking_templates/likert/daily_dialogue.html`，搜索 `name=`，列出所有表单字段名。
2. 打开 `scripts/crowdworking_templates/likert/daily_dialogue_example_input.csv`，对照表头确认哪些列会被渲染进模板、哪些列只是溯源列。
3. 在浏览器（或 `python -m http.server` 后访问本地文件）打开该 HTML，确认滑块与说明文字的联动效果（模板内嵌 JS 会在拖动时更新分值说明）。

**需要观察的现象**：滑块拖到不同分值时，下方灰色小字会切换为该分值的锚点描述；字段名与评分轴并非一一对应（`coherence` 字段实际是 Fluency 轴）。

**预期结果**：你能填写出这样一张字段表——

| 字段名 | 类型 | 取值 | 含义 |
|---|---|---|---|
| `assignmentId` | hidden | 平台注入 | MTurk 任务标识 |
| `coherence` | range | 1~5 | 流畅/语法评分 |
| `quality` | range | 1~5 | 质量/连贯评分 |
| `feedback` | textarea | 自由文本 | 可选反馈 |
| `ee` | hidden | 秒数 | 停留时长（用于过滤低质量标注） |

其中 `ee` 字段值得留意：模板内置了 TimeMe.js 计时脚本，提交时把"标注者在页面上的停留秒数"写进隐藏字段——请求者用它过滤"3 秒刷完 5 条评分"的可疑标注。

#### 4.1.5 小练习与答案

**练习 1**：likert 与 pairwise 两类模板各产出什么形状的标注数据？哪种更容易保证标注一致性？

**参考答案**：likert 对每条生成产出一组 1~5 的整数分（可作回归或排序目标）；pairwise 对每对生成产出一个 A/B 二选一结果（可整理成 good/bad 二元标签）。相对判断（"哪个更好"）比绝对判断（"打几分"）的认知负担更低，标注者间一致性通常更高；pairwise 还天然规避了"不同标注者分值标尺不一"的问题。

**练习 2**：likert CSV 的 `algorithm` 列与 pairwise CSV 的 `*_id` 列有什么共同的设计意图？

**参考答案**：都是**溯源列**，记录该样本来自哪个系统（`zero_shot`/`base_ppo`/`supervised`/`pref_model` 等）。作用有二：其一，人评结果可按系统分组对比（GRUE 基准就是这样评各算法的）；其二，若用这些数据训练奖励模型，训练分布能覆盖多个策略的输出，防止打分模型只认得单一系统的口癖。

**练习 3**：pairwise 模板里两个 radio 的 `required` 与"两个都差也必须选一个"的指示，为什么对数据质量重要？

**参考答案**：强制每个 HIT 都产出一个明确的监督信号，避免"都差不多/都太差"类的空返回；而"must pick"配合溯源列，使得即使两个候选都差，选出的相对偏好仍是有效梯度——偏好模型学的是相对排序，不要求被选中的那一份绝对质量高。

---

### 4.2 意图分类器训练/评估

#### 4.2.1 概念说明

DailyDialog 任务：给定对话历史，生成下一句。它有个写不出公式的子目标——**生成的下一句应当有正确的"对话行为"（dialogue act / intent）**：对方在问问题，你的回复若是"陈述信息"就答非所问。判断"行为对不对"需要一个分类器。

这条管线的巧妙之处在于**标签来源**：daily_dialog 数据集本身就为每条 utterance 标注了 `act`（对话行为，取值 1~4）与 `emotion`。RL4LMs 的做法是——

1. 把数据池切出的"上一句 → 参考下一句"样本，重新组装成分类器训练样本：输入 = 上一句 + 参考下一句，标签 = **参考下一句自带的 act**；
2. 训练一个分类器，学会"看对话上文和一句回复，判断这句回复的行为类别"；
3. RL 时把参考下一句换成**模型生成的下一句**，分类器预测生成句的行为，与参考句自带的真实行为比对——预测对了给分。这就是 `intent_accuracy` 奖励/指标的语义：**生成的回复在对话功能上应当扮演与人类参考相同的角色**。

#### 4.2.2 核心流程

```text
DailyDialog.prepare("train"/"val", 1)          # 数据池：切 (历史→下一句) 窗口
        │  Sample.meta_data = {"emotion": [...], "intent": [act值(1基)]}
        ▼
get_dataset(dp, label="intent")               # 训练脚本：池 → HF Dataset
        │  input_text = 上一句 + "<EOU>" + 参考句(以<EOU>结尾)
        │  label = meta_data["intent"][0] - 1  # 1基 → 0基
        ▼
HF Trainer(cardiffnlp/twitter-roberta-base-emotion, num_labels=4)
        │  10 epochs / lr 1e-6 常数 / batch 8 / 每100步存档评估
        ▼
发布到 HF Hub：rajkumarrrk/roberta-daily-dialog-intent-classifier
        │
        ├──► IntentAccuracyDailyDialog (metric.py)   # 指标：evaluate_on_samples 调用
        └──► IntentAccuracy (reward.py)              # 奖励：rollout 末 compute_batched_rewards 调用
```

注意分类器评估的是**预测行为 vs 参考句的真实行为**，不是"模型生成 vs 分类器自己"的自洽性。

#### 4.2.3 源码精读

**（1）标签的源头：DailyDialog 数据池**

- [rl4lms/data_pools/custom_text_generation_pools.py:553-558](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/custom_text_generation_pools.py#L553-L558) —— `DailyDialog` 定义 `EOU_TOKEN = "<EOU>"`（utterance 分隔符，普通文本而非 special token），`prepare(split, context_size)` 从 HuggingFace 加载 `daily_dialog`。
- [rl4lms/data_pools/custom_text_generation_pools.py:563-565](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/custom_text_generation_pools.py#L563-L565) —— 关键一行：`zip(item["dialog"], item["emotion"], item["act"])` 中，**数据集的 `act` 字段被当作 `intent` 使用**——代码里的"意图"就是 DailyDialog 论文里的"对话行为"。
- [rl4lms/data_pools/custom_text_generation_pools.py:566-578](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/custom_text_generation_pools.py#L566-L578) —— 滑窗构造：上下文取最近 `context_size` 句用 `<EOU>`` 拼接、目标为 `utterance + "<EOU>"`；`meta_data` 同时存下 `emotion` 与 `intent`（即目标句的 act）。

**（2）训练脚本：train_intent_classifier.py**

数据组装函数与训练脚本里的完全同构（这是"训练/推理同构"纪律的正例）：

- [scripts/reward-modeling/train_intent_classifier.py:8-22](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/reward-modeling/train_intent_classifier.py#L8-L22) —— `get_dataset`：遍历数据池（`__getitem__` 返回 `(sample, 权重)` 二元组，承接 u2-l1），把 prompt 按 `<EOU>`` 切开取**最后一句**，拼上 `EOU_TOKEN` 与 `references[0]` 作为输入文本；标签取 `sample.meta_data[label][0] - 1`。
- [scripts/reward-modeling/train_intent_classifier.py:45-46](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/reward-modeling/train_intent_classifier.py#L45-L46) —— `DailyDialog.prepare("train", 1)` / `prepare("val", 1)`：**context_size=1**，即训练样本就是"单句上文 + 单句回复"的最小对；而 RL 配置（dialog/gpt2_ppo.yml）用 `context_size: 5`——两者通过"只取最后一句"的组装规则保持兼容。
- [scripts/reward-modeling/train_intent_classifier.py:52-54](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/reward-modeling/train_intent_classifier.py#L52-L54) —— 底座选 `cardiffnlp/twitter-roberta-base-emotion` 并设 `num_labels=4`：DailyDialog 的 act 共 4 类，分类头按 4 类重建。
- [scripts/reward-modeling/train_intent_classifier.py:56-61](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/reward-modeling/train_intent_classifier.py#L56-L61) —— `tokenize` 只做 `truncation=True`（不做 padding，padding 交给 collator 动态做，按批取最长，省显存的标准做法），再 `map(batched=True)`。
- [scripts/reward-modeling/train_intent_classifier.py:63-67](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/reward-modeling/train_intent_classifier.py#L63-L67) —— `compute_metrics`：`argmax(logits)` 对比 `labels` 算 accuracy——与 4.2.1 描述的"判对"语义一致。
- [scripts/reward-modeling/train_intent_classifier.py:69-81](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/reward-modeling/train_intent_classifier.py#L69-L81) —— 训练配置逐项：`num_train_epochs=10`、`per_device_train_batch_size=8` / 评估批 64、`evaluation_strategy="steps"` + `logging_steps=20` / `save_steps=100`（每 100 步存档并评估一次）、`save_total_limit=1`（只留最新 checkpoint）、`lr_scheduler_type="constant"` + `learning_rate=1e-6`（极小学习率——分类微调中保护底座表示的常见配置）。
- [scripts/reward-modeling/train_intent_classifier.py:83-92](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/reward-modeling/train_intent_classifier.py#L83-L92) —— `DataCollatorWithPadding` + `Trainer` 装配；末行 `trainer.train(resume_from_checkpoint=True)`：**默认从 `output_dir` 里已有的 checkpoint 续训**（没有 checkpoint 时 HF 会从头开始，但这个默认值意味着"重复运行脚本 = 在旧结果上继续训"）。注意第 71 行 `push_to_hub=True` 被注释掉了——发布到 Hub 是另行手动执行的。

**（3）评估脚本：evaluate_intent_classifier.py**

- [scripts/reward-modeling/evaluate_intent_classifier.py:46-47](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/reward-modeling/evaluate_intent_classifier.py#L46-L47) —— 直接从 HF Hub 加载训练产物 `rajkumarrrk/roberta-daily-dialog-intent-classifier`——**这就是训练脚本发布出去的模型**。
- [scripts/reward-modeling/evaluate_intent_classifier.py:50-55](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/reward-modeling/evaluate_intent_classifier.py#L50-L55) —— 用与训练**同一份 `get_dataset`**（本文件 19-44 行复制了一份）在 val split 上组装测试集——训练与评估共用同一套文本构造逻辑，杜绝"评的不是训的"。
- [scripts/reward-modeling/evaluate_intent_classifier.py:58-72](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/reward-modeling/evaluate_intent_classifier.py#L58-L72) —— 按批（`get_batch` 每批 10 条）编码、`torch.no_grad()` 前向、`argmax` 取预测标签。
- [scripts/reward-modeling/evaluate_intent_classifier.py:73](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/reward-modeling/evaluate_intent_classifier.py#L73) —— `classification_report` 输出每类的 precision / recall / F1——比单一 accuracy 多回答"哪类意图分不清"。

**（4）消费端一：IntentAccuracyDailyDialog（指标）**

- [rl4lms/envs/text_generation/metric.py:663-674](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L663-L674) —— 构造时加载 Hub 上的同一个分类器；注意第 673 行把设备硬编码为 `cuda:{device_count-1}`（最后一块 GPU）——**该指标假定多 GPU 环境，纯 CPU 机器上会因非法设备名出错**，读配置时要知道这个前提。
- [rl4lms/envs/text_generation/metric.py:685-690](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L685-L690) —— 推理侧输入构造 `get_input_for_classifier`：同样"取最后一句 + 生成文本"——但注意它是**直接拼接**（`last_utterance + generated_text`），而训练侧在两句之间显式插了 `<EOU>`（见上面 get_dataset 第 19 行），且训练目标的参考句本身以 `<EOU>` 结尾。分隔符的缺失构成一处轻微的 train/serve 输入不对称——生成文本若不含 `<EOU>`（EOS 解码时被跳过），分类器看到的串和训练分布略有偏移。这正是 u3-l4 提出"输入须严格同构"纪律的反面教材：**两端拼接规则的任何差异都是读代码时必须核对的对象**。
- [rl4lms/envs/text_generation/metric.py:698-718](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L698-L718) —— `target_intents = [info["intent"][0] - 1]`（与训练侧同一次 1 基转 0 基换算，两端严格一致）；预测标签与目标逐条比对，返回 BaseMetric 契约要求的 `(句子级 0/1 列表, 语料级均值)` 二元组，键名 `intent/accuracy`。

**（5）消费端二：IntentAccuracy（奖励）**

- [rl4lms/envs/text_generation/reward.py:608-617](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L608-L617) —— 构造参数：`shape=True`（默认开 METEOR 塑形）、`intent_coeff=1.0`、`auto_coeff=1.0`（dialog 配置里分别调为 0.75 / 0.25）。
- [rl4lms/envs/text_generation/reward.py:628-629](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L628-L629) —— 惰性初始化：首次调用时才加载 `IntentAccuracyDailyDialog`——奖励对象构造发生在 Trainer `_setup` 阶段，此时拉起一个 RoBERTa 没有必要，推迟到第一次真正打分。
- [rl4lms/envs/text_generation/reward.py:632-653](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L632-L653) —— 批式契约：先收集 done 样本，塑形分支对 done 样本记 METEOR 分。这里有一个值得批判性阅读的细节：`score["lexical/meteor"][1]` 取的是**语料级均值**，且每次循环都对"到目前为止累积的 done 列表"整体重算一遍——第 k 个 done 样本拿到的是"前 k 个 done 样本的累计均值分"，而非它自己的逐样本 METEOR（那是 `[0]` 列表的最后一个元素）。这更像是遗留代码的简化写法而非精心设计：逐样本塑形的意图很明显，实现上用了语料级标量。**阅读研究代码时，契约（"METEOR 塑形"）与实现（"累计均值塑形"）之间的缝隙本身就是知识点。**
- [rl4lms/envs/text_generation/reward.py:655-658](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L655-L658) —— 意图判对分：调 `IntentAccuracyDailyDialog.compute` 拿句子级 0/1 列表，按 `intent_coeff` 加权叠加。组合即 u3-l4 讲过的 \( 0.75 \times \text{intent} + 0.25 \times \text{METEOR} \)（dialog 配置取值）。

**（6）配置侧的完整闭环**

- [scripts/training/task_configs/dialog/gpt2_ppo.yml:7-17](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/dialog/gpt2_ppo.yml#L7-L17) —— `reward_fn.id: intent_accuracy`（系数 0.75/0.25）+ `datapool.id: daily_dialog`（context_size 5）。
- [scripts/training/task_configs/dialog/gpt2_ppo.yml:55-56](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/dialog/gpt2_ppo.yml#L55-L56) —— `train_evaluation.metrics` 里同名 `intent_accuracy` 指标——**奖励与指标共用同一个 Hub 分类器，训练驱动与监控口径一致**（u7-l1 的选型建议在这里被官方配置亲自示范）。
- [rl4lms/envs/text_generation/registry.py:134-135](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L134-L135) —— 两张注册表里各有一个 `intent_accuracy`：`RewardFunctionRegistry` → `IntentAccuracy`，`MetricRegistry` → `IntentAccuracyDailyDialog`（第 171 行）——同名不同表、互不冲突（u6-l2 的"独立命名空间"在此得到实例印证）。

#### 4.2.4 代码实践

**实践目标**：不训练模型，只验证"数据池 → 分类器训练集"的构造逻辑，并核对 1 基转 0 基换算。

**操作步骤**：

1. 写一个 `inspect_intent_data.py`（放在仓库外的任意目录，**不要**写进 `rl4lms/`），内容约 15 行：

```python
# 示例代码（非项目原有代码）
import numpy as np
from rl4lms.data_pools.custom_text_generation_pools import DailyDialog

dp = DailyDialog.prepare("val", 1)          # 与训练脚本同参
texts, labels = [], []
for sample, _ in dp:
    history = [u for u in sample.prompt_or_input_text.split(DailyDialog.EOU_TOKEN) if u != ""]
    input_text = history[-1] + DailyDialog.EOU_TOKEN + sample.references[0]
    texts.append(input_text)
    labels.append(sample.meta_data["intent"][0] - 1)
print(np.unique(labels, return_counts=True))   # 与 train_intent_classifier.py 第 24 行同款打印
print(texts[0])
```

2. 运行 `python inspect_intent_data.py`（需联网首次下载 `daily_dialog` 数据集，**待本地验证**）。
3. 若无法下载数据集：记录替代数据来源（例如从 HF Hub 页面查看 `daily_dialog` 的样例数据），在脚本旁注明"数据获取待确认"。

**需要观察的现象**：打印出的类别分布应是 4 个类别（0~3）各自的样本数；第一条 `input_text` 应形如 `上一句<EOU>参考句<EOU>`。

**预期结果**：`np.unique` 输出 `[0 1 2 3]` 与四个计数；对照 [train_intent_classifier.py:24](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/reward-modeling/train_intent_classifier.py#L24) 的同款打印，确认你的复刻与训练脚本看到的是同一分布。**注意分布大概率不均衡**（DailyDialog 里 inform 类占大头）——这解释了为什么评估脚本用 `classification_report` 而不是只看 accuracy。

#### 4.2.5 小练习与答案

**练习 1**：为什么标签要减 1？如果训练侧减 1、推理侧不减，会发生什么？

**参考答案**：DailyDialog 的 `act` 取值是 1~4，而 PyTorch 交叉熵的类别索引约定是 0~3，所以训练标签 = `act - 1`。若推理侧不减，真实标签整体偏移 +1，两端索引错位一格：act=1 的样本永远不可能被判对（模型输出 0~3，对不上"1"以外的偏移目标），而少数"碰巧对上"的样本实际也是错类的巧合——准确率会掉到毫无意义的水平。这正是 u3-l4 强调"1 基转 0 基换算须贯穿两端"的原因。

**练习 2**：训练脚本 `resume_from_checkpoint=True` 是危险默认值吗？

**参考答案**：视使用场景。它让脚本重复运行时自动从 `output_dir` 的最新 checkpoint 续训（配合 `save_total_limit=1`），对长时间训练被抢占的场景是便利；但如果你本想从头重训而忘了清空 `./results/intent`，会"悄悄在旧模型上继续训"，得到与预期不符的结果。研究代码里"方便的默认值"与"可复现性"之间的张力值得注意。

**练习 3**：为什么奖励和指标要共用同一个分类器，而不是训练两个？

**参考答案**：其一，口径一致——`ep_rew` 上升时，`intent/accuracy` 指标必然同步上升（同一个打分器），否则你无法判断"奖励涨了但人评指标没涨"这类奖励失配（reward hacking）；其二，工程上只维护一份权重与一次下载。RL4LMs 把同一模型分别包装进 `IntentAccuracy`（奖励，逐步进 buffer 参与更新）与 `IntentAccuracyDailyDialog`（指标，只写日志），正复用了 u3-l3 讲过的"训练驱动与监控同口径"原则。

---

### 4.3 偏好奖励组合

#### 4.3.1 概念说明

CommonGen 任务：给定一组概念（如 `shirt street walk wear`），生成一句包含全部概念且合乎常识的通顺句子。这个任务的"好"几乎完全由人类判断决定——4.1 节的 pairwise 模板收集的正是这种判断。

`CommonGenPrefRM` 是把 T5-11B 偏好模型包装成的批式奖励。它的分数由**三个加权成分**组合：

1. **偏好分 P(good)**——主信号：偏好模型对"这句话在人类眼里好不好"的概率。
2. **METEOR 分**——可选：与参考句的词面重合，`meteor_coeff` 加权。
3. **概念缺失惩罚**——可选：生成的句子漏掉了几个给定概念，用除法衰减偏好分，`concept_penalty_coeff` 控制。

两个系数默认都是 0.0——**出厂形态是纯偏好分模式**（u3-l4 的结论在源码中得到确认）。三个成分可独立开关，是"混合奖励"的典型样板。

#### 4.3.2 核心流程

组合公式（对应源码 257-260 行）：

\[ r_i \;=\; c_m \cdot \text{METEOR}(g_i, R_i) \;+\; \frac{P(\text{good}\mid g_i)}{1 + c_p \cdot m_i} \]

其中 \(g_i\) 是第 \(i\) 个 done 样本的生成文本，\(R_i\) 是其参考句集合，\(m_i\) 是生成句中**缺失的概念个数**，\(c_m\) 是 `meteor_coeff`，\(c_p\) 是 `concept_penalty_coeff`。

P(good) 的计算利用了偏好模型的**生成式本质**——它是 T5-11B 在 good/bad 标签上微调出来的 seq2seq 模型，所以"打分"就是"问它输出什么"：前向后取**解码第一步** logits 里 `good` 与 `bad` 两个词元的值做二元 softmax：

\[ P(\text{good}) \;=\; \frac{e^{z_{\text{good}}}}{e^{z_{\text{good}}} + e^{z_{\text{bad}}}} \]

为什么取第一步：训练目标是"输入句子 → 输出单词 good 或 bad"，两个候选目标都是单 token，条件概率完全集中在首步——首步 logits 就是模型的全部判断。这个技巧把"分类"化归为"受限生成的首步分布"，与 4.2 的 RoBERTa 分类头殊途同归：一个学出显式分类头，一个复用生成词表里的两个既有词元。

为什么必须是批式（`BatchedRewardFunction`）：T5-11B 逐 token 调用不可行，只能等 episode 结束后对整句一次前向——于是走 u3-l2 的 `-inf` 占位 → `compute_batched_rewards` 回填路径。

#### 4.3.3 源码精读

**（1）模型获取：下载与单例缓存**

- [rl4lms/envs/text_generation/preference_reward.py:27-29](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/preference_reward.py#L27-L29) —— `model2url` 指向 AI2 托管的偏好模型权重 `t5-11b~commongen_prefs.pt`——**偏好模型的训练脚本不在仓库**，仓库只负责下载、加载与打分。
- [rl4lms/envs/text_generation/preference_reward.py:41-68](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/preference_reward.py#L41-L68) —— 单例模式（模块级 `_model`）：首次调用时 `urlretrieve` 下载 checkpoint，再 `AutoModelForSeq2SeqLM.from_pretrained("t5-11b")` 建骨架、`resize_token_embeddings` 对齐词表（注释说明：checkpoint 因 deepspeed 训练被填充了词表行，这些填充行不会被访问，resize 仅为形状对齐）、`load_state_dict` 覆盖为偏好权重。整个过程只发生一次。

**（2）打分核心：get_scores**

- [rl4lms/envs/text_generation/preference_reward.py:120-129](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/preference_reward.py#L120-L129) —— 用 `T5Dataset` 把待评句子包成数据集，标签用哑标签 `"x"` 填充（seq2seq 前向需要 `labels` 才能走标准 API，但打分只读 logits，标签内容无关紧要）；`DataCollatorForSeq2Seq` 负责动态 padding。
- [rl4lms/envs/text_generation/preference_reward.py:131](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/preference_reward.py#L131) —— 取两个词元的 id：`tokenizer("good").input_ids[0]` 与 `tokenizer("bad").input_ids[0]`（T5 的 sentencepiece 下它们都是单 token）。
- [rl4lms/envs/text_generation/preference_reward.py:133-151](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/preference_reward.py#L133-L151) —— `torch.no_grad()` 下逐批前向；`model_output["logits"][:, 0, good_idx]` / `[:, 0, bad_idx]` 取**解码第一步**两个词元的 logits，随后手工做二元 softmax 得 P(good)。注意这是**只对两个 logit 做归一**的 softmax，不是全词表 softmax—— P(good) + P(bad) = 1，其余词元不参与。
- [rl4lms/envs/text_generation/preference_reward.py:167-186](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/preference_reward.py#L167-L186) —— `main()` 的自测样例：三句语义递减的句子，注释里给出 T5-11B 的期望分数 `0.73 / 0.54 / 0.23`——P(good) 与"句子合常识程度"单调对应，这就是 4.1 pairwise 标注蒸馏进模型的东西。

**（3）奖励类：CommonGenPrefRM**

- [rl4lms/envs/text_generation/preference_reward.py:189-204](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/preference_reward.py#L189-L204) —— 构造参数五个：`model_type` / `device` / `batch_size`（打分基建）与 `concept_penalty_coeff=0.0` / `meteor_coeff=0.0`（两个可选成分，默认关）；同时内置一个 `MeteorMetric` 供塑形用。
- [rl4lms/envs/text_generation/preference_reward.py:206-216](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/preference_reward.py#L206-L216) —— 两个辅助打分：`_get_missing_concepts` 用简单子串匹配数出漏掉的概念；`_get_meteor_scores` 调 METEOR 指标取语料级分数。
- [rl4lms/envs/text_generation/preference_reward.py:226-249](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/preference_reward.py#L226-L249) —— 批式契约的标准开场：`rewards` 初始化为全 0（非 done 样本自动为 0——稀疏批式），随后收集 done 样本并顺手算好缺失概念数与 METEOR 分。第 246-247 行取 `meta_info["concepts"]`——这个键由 CommonGen 数据池写入：
  - [rl4lms/data_pools/custom_text_generation_pools.py:137-139](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/custom_text_generation_pools.py#L137-L139) —— CommonGen 池把概念列表存进 `meta_data["concepts"]`——**又一个"数据池与奖励函数的隐式契约"**（u7-l1 契约清单的实例）：换数据池而不提供该键会直接 KeyError。
- [rl4lms/envs/text_generation/preference_reward.py:252-260](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/preference_reward.py#L252-L260) —— 组合公式落地：先加 METEOR 项，再加偏好分除以 `(1 + concept_penalty_coeff × 缺失数)`——与 4.3.2 的公式逐项对应。
- [rl4lms/envs/text_generation/preference_reward.py:264-301](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/preference_reward.py#L264-L301) —— `__main__` 自测：直接实例化 `CommonGenPrefRM("11b", "cpu", 5)` 打三句分。**注意这会下载 t5-11b 基座 + 偏好权重（数十 GB 级），本机磁盘与内存不足请勿尝试**——读代码理解即可。

**（4）回填与配置侧闭环**

- [rl4lms/envs/text_generation/alg_wrappers.py:57-87](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L57-L87) —— `compute_batched_rewards`（u3-l2 精读过）：把整轮 rollout 的 prompt/生成/参考/done/meta_info 摊平成等长列表喂给批式奖励函数，再把返回分数写回每个转移的 `task_reward` 与 `total_reward`。`CommonGenPrefRM.__call__` 的五参数签名正是为这个调用点定制的。
- [scripts/training/task_configs/common_gen/t5_ppo_on_supervised.yml:7-12](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/common_gen/t5_ppo_on_supervised.yml#L7-L12) —— 官方用法：`reward_fn.id: common_gen_preference_model`，args 只给 `device: "cpu"` / `batch_size: 5` / `model_type: "11b"`——两个系数留默认 0，即**官方配置就是纯偏好分模式**；注释里还列着被替换掉的旧方案（rouge/meteor/spider 等指标奖励），能看出这条任务奖励的演进史：指标 → 偏好模型。
- [rl4lms/envs/text_generation/registry.py:135](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L135) —— 注册 id `common_gen_preference_model`（u6-l2 讲过的"id 查表 + args 实例化"路径）。

#### 4.3.4 代码实践

**实践目标**：吃透组合公式的每个系数如何改变最终奖励，不动模型、纯手算。

**操作步骤**：

1. 假设某 done 样本：偏好模型给出 \(P(\text{good}) = 0.73\)，METEOR 语料级分 0.42，概念列表 5 个中漏了 1 个（\(m=1\)）。
2. 用 4.3.2 的公式分别计算三种配置下的奖励：
   - 配置 A（默认）：\(c_m = 0, c_p = 0\)
   - 配置 B：\(c_m = 0.5, c_p = 0\)
   - 配置 C：\(c_m = 0.5, c_p = 0.5\)
3. 打开 [preference_reward.py:257-260](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/preference_reward.py#L257-L260)，把你的三行算式与代码两行对照，确认顺序（先 METEOR 后偏好分）与除法结构。
4. 追加思考题：若漏了全部 5 个概念，配置 C 的奖励是多少？奖励会变负吗？

**需要观察的现象**：三种配置的奖励应分别为 0.73、0.94 与约 0.70（\(0.21 + 0.73/1.5 \approx 0.697\)）；全漏时配置 C 为 \(0.21 + 0.73/3.5 \approx 0.419\)。

**预期结果**：由于分母 \(1 + c_p m \ge 1\) 且偏好分非负，**该奖励恒为非负**——这正是"除法惩罚"的设计取向（见练习 1）。以上为手算推导，公式与代码逐行核对即可确认，无需运行。

#### 4.3.5 小练习与答案

**练习 1**：概念缺失惩罚为什么用除法 \((1 + c_p \cdot m)\) 而不用减法 \(c_p \cdot m\)？

**参考答案**：除法让惩罚**有界且保号**——分母不小于 1，偏好分只会被稀释、不会变负，缺失越多分数越低但始终落在 \((0, P(\text{good})]\) 内，量纲与偏好分一致；减法可能把高分抵扣成负值，与逐步叠加的 KL 奖励（可正可负）混合后语义更难解释，也容易让优势估计的尺度失衡。

**练习 2**：为什么 P(good) 的 softmax 只在 good/bad 两个 logit 上做，而不是全词表？

**参考答案**：因为监督信号只有 good/bad 两类，我们关心的就是这两个目标的**相对**概率。全词表归一会把概率质量分给其余 3 万多个词元，P(good) 的绝对值被无关词稀释；二值归一后 P(good)+P(bad)=1，分数有干净的 \((0,1)\) 值域且对"好坏相对倾向"最敏感。

**练习 3**：若把 `CommonGenPrefRM` 用到自建数据池上，最小要满足哪些契约？

**参考答案**：三点——(1) 池的 `Sample.meta_data` 必须含 `"concepts"` 键（否则 246 行 KeyError）；(2) YAML `reward_fn.args` 的 `model_type` 只接受 `"11b"`（`get_model` 显式白名单，其他值 NotImplementedError）；(3) 奖励是稀疏批式的，须容忍非 done 步的 0 分与 `-inf` 占位回填时序（u3-l2）。另外 `context_start_token` 等与 T5 策略相关的配置要按 u4-l3 对齐——这是跨配置块的隐式一致性约束。

---

## 5. 综合实践

**实践任务**（对应本讲规格）：打开 `scripts/crowdworking_templates/likert` 中的一个 HTML 模板与其示例 CSV，画出「标注 → 分类器训练 → intent_accuracy 奖励/指标」的数据管线图；有标注数据则用 `train_intent_classifier.py` 小样本训练一次，没有则注明替代数据来源并标注待确认。

### 步骤一：读模板与 CSV（15 分钟）

1. 打开 `scripts/crowdworking_templates/likert/daily_dialogue.html` 与 `daily_dialogue_example_input.csv`，完成 4.1.4 的字段表。
2. 再扫一眼 `pairwise/commongen_pairwise.html` 与其 CSV，注意两类模板的输入列差异（`prompt,machine_completion,algorithm` vs `concept,choice_A,choice_B,choice_A_id,choice_B_id`）。

### 步骤二：画管线图

画出下面这条端到端的数据流，标注每一步用到的文件与关键函数（参考答案，请先自己画再对照）：

```text
【人评数据的两个来源】
  甲) MTurk 众包模板（likert 5 份 / pairwise 1 份）
     ├─ likert: (prompt, machine_completion, algorithm) → 1~5 分 → GRUE 人评
     └─ pairwise: (concept, choice_A, choice_B, *_id) → A/B → good/bad 标签
                                                    │
  乙) DailyDialog 数据集自带的 act/emotion 标注       │
     （intent_accuracy 管线的标签源头）              │
                                                    ▼
【训练打分模型】                              T5-11B 偏好模型
  train_intent_classifier.py                 （训练脚本不在仓库；
  ├─ DailyDialog.prepare("train", 1)            打分 API =
  ├─ get_dataset: 最后一句+<EOU>+参考句,          preference_reward.py
  │   label = meta_data["intent"][0]-1           get_model/get_scores）
  ├─ HF Trainer(roberta, num_labels=4)                    │
  └─ 发布 HF Hub: rajkumarrrk/roberta-                   │
      daily-dialog-intent-classifier                      ▼
        │                                    CommonGenPrefRM（奖励）
        │                                    r = c_m·METEOR + P(good)/(1+c_p·m)
        ▼                                              │
【包装成奖励/指标】                                     │
  IntentAccuracyDailyDialog (metric.py)                 │
  IntentAccuracy (reward.py, 0.75×意图+0.25×METEOR)      │
        │                                              │
        └───────────────┬──────────────────────────────┘
                        ▼
【接入训练循环】
  奖励: env.step 置 -inf → alg_wrappers.compute_batched_rewards
        回填 task_reward/total_reward → GAE → PPO 更新
  指标: evaluate_on_samples → val_split_metrics.jsonl
```

### 步骤三（可选）：小样本训练

- 若环境可联网下载数据集且有算力：把 [train_intent_classifier.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/reward-modeling/train_intent_classifier.py#L1) 复制一份，将 `num_train_epochs` 改为 1、`output_dir` 指向临时目录、`resume_from_checkpoint` 改为 False，跑一次小样本训练，记录每 20 步的 eval accuracy 曲线。**待本地验证**（依赖 `daily_dialog` 下载与 GPU 可用性）。
- 若没有标注数据/算力：写一段 3~5 句话的说明，指出替代数据来源——本管线的"标注"实际来自 daily_dialog 数据集自带的 act 字段（见 4.2.3 第 (1) 点），因此**无需额外众包**即可复现该管线的训练数据；如需为自己的任务造同类标签，可参考 4.1 模板收集 likert/pairwise 标注（来源与转化方式标注"待确认"，取决于你的任务是否已有类似元数据）。

### 验收标准

- 字段表完整（4.1.4）；
- 管线图中每条边都能指到一个真实文件/函数；
- 能回答："intent_accuracy 奖励的'真值'来自哪里？"（答：参考句自带的 act 标注，而非众包标注——这是本管线最容易被想当然的地方）。

## 6. 本讲小结

- **众包模板是"人评数据"的工程载体**：likert 产出 1~5 绝对分（主要服务 GRUE 人评），pairwise 产出 A/B 偏好（整理成 good/bad 标签后成为 T5-11B 偏好模型的训练数据）；CSV 的 `algorithm`/`*_id` 溯源列让标注天然覆盖多系统输出分布。
- **intent_accuracy 管线的人评来自数据集元数据**：DailyDialog 自带的 act 标注经 `meta_data["intent"]` 通道流过整条管线，训练侧与推理侧共享同一份 `get_dataset` 式输入构造与同一次 1 基转 0 基换算；但两侧 `<EOU>` 分隔符的细微不对称提醒我们"训练/推理同构"是要逐行核对的纪律，不是自动成立的属性。
- **偏好打分的本质是受限生成的首步分布**：T5-11B 偏好模型用"输出 good 还是 bad"表达判断，`get_scores` 取解码第一步两个词元的 logits 做二元 softmax得 P(good)——生成式模型当分类器用，无需显式分类头。
- **CommonGenPrefRM 是三成分混合奖励的样板**：\(r = c_m \cdot \text{METEOR} + P(\text{good}) / (1 + c_p \cdot m)\)，两个系数默认 0（纯偏好分），除法惩罚保号有界；官方 `t5_ppo_on_supervised.yml` 正以默认系数运行。
- **学习型奖励都是稀疏批式的**：done 过滤 + 非零初始化 + `compute_batched_rewards` 回填，这套时序贯穿 intent 分类器与偏好模型两种实现——理解 u3-l2 的回填机制后，本讲所有奖励的"何时打分"问题都有了同一个答案。
- **批判性阅读**：研究代码里契约与实现之间有缝隙（IntentAccuracy 塑形取的是累计语料均值而非逐样本 METEOR；指标硬编码最后一块 GPU；`resume_from_checkpoint=True` 的隐性续训）——能识别这些缝隙，是从"会用"到"能改"的分水岭。

## 7. 下一步学习建议

- **下一讲 u7-l6（架构复盘与进阶路线）**将把本讲管线放进全系统分层图：数据池 → 环境 → 奖励 → 策略 → rollout → 算法 → 训练器，请带着本讲的管线图去对照。
- **顺藤摸瓜读源码**：把 [evaluate_intent_classifier.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/reward-modeling/evaluate_intent_classifier.py#L1) 整文件通读一遍（仅 73 行），验证训练-评估两端输入构造逐字一致；再读 `preference_reward.py` 的 `__main__`（L264-301），体会打分 API 的最小用法。
- **对比 RLHF 生态**：本讲的"偏好数据 → 偏好模型 → 奖励"正是 RLHF 的 RM 阶段（如 InstructGPT 用 pairwise 偏好训练 RM 再配 PPO）；建议对照思考：RL4LMs 的 `CommonGenPrefRM` 用生成式打分、InstructGPT 用判别式打分头，各自取舍在哪。
- **动手方向**：如果你想给自己的任务造一个学习型奖励，按 4.2 的流程复刻一条最小管线——找一个自带元标签的小数据集（如情感分类数据），训练分类器、发布、包装成 `LearnedBatchedRewardFunction` 子类、经 `RewardFunctionRegistry.add` 注册（须先于 Trainer 构造，见 u6-l2），再用 u7-l1 的接入清单验收。
