# 评估指标与验证管线：BaseMetric 与 evaluate_on_samples

## 1. 本讲目标

上一讲（u3-l2）我们搞清楚了「奖励」——训练时驱动策略更新的信号。本讲讲它的孪生兄弟「指标」：**不参与训练，只负责客观测量模型好坏**的那套机制。

读完本讲，你应该能够：

1. 说清 `BaseMetric.compute` 的输入输出契约：为什么返回值是「句子级分数列表 + 语料级分数」这样的二元组。
2. 独立实现一个自定义指标并注册到 `MetricRegistry`。
3. 读懂 `evaluate_on_samples` 从「批量生成 → 逐指标打分 → 组装预测记录 → 落盘」的完整流程，并知道它被训练器在哪些时机触发。
4. 分清实验目录里 `val_split_metrics.jsonl` 与 `epoch_*_split_predictions.json` 两类产物的内容结构、写入模式与各自用途。
5. 理解预测后处理器（post processor）在哪条评估路径上生效、哪条路径上不生效。

## 2. 前置知识

### 2.1 奖励与指标的分野（承接 u3-l2）

u3-l2 的结论值得再强调一遍：**奖励驱动训练，指标只监控与选优**。两者的对比如下：

| 维度 | 奖励函数（u3-l1、u3-l2） | 评估指标（本讲） |
|---|---|---|
| 调用位置 | rollout 循环内，`env.step` 每步一次 | 训练间隙，`evaluate_on_samples` 批量一次 |
| 输入粒度 | 单条样本的一步转移（prev_obs、action、current_obs、done） | 整个 split 的文本列表 |
| 输出 | 一个 float 标量 | `{指标名: (句子级分数列表, 语料级分数)}` |
| 去向 | 进 rollout buffer，参与策略梯度计算 | 写入 json/jsonl 文件，不进任何 loss |
| KL 惩罚 | 由算法层附加在奖励上 | 不涉及 |

这个分野是 RL4LMs 的刻意设计：如果直接拿指标当奖励，容易在指标上过拟合作弊（比如复读 prompt 骗 ROUGE，见 u3-l2 的塑形惩罚）；训练用奖励、监控用指标，两边可以选不同的东西。

### 2.2 句子级分数与语料级分数

一个 split 里有 \( N \) 条样本，第 \( i \) 条的分数记为 \( s_i \)。**句子级分数**（individual scores）就是列表 \( [s_1, s_2, \dots, s_N] \)，逐样本打分；**语料级分数**（corpus-level score）把整个 split 压缩成一个数。最常见的压缩方式是均值：

\[ s_{\text{corpus}} = \frac{1}{N}\sum_{i=1}^{N} s_i \]

但要注意：**并非所有语料级分数都等于句子级分数的均值**。BLEU 这类指标在语料级有专门的全局计算方式（跨样本累计 n-gram 统计），无法拆成逐样本分数；而 BERTScore 的 f1 天然逐句可算，语料级取均值即可。这正是本讲契约里「二元组」存在的原因——有的指标只有语料级、有的两者都有。

两类分数的用途也不同：

- **语料级分数**：写进 `{split}_split_metrics.jsonl`，一条一行，用来画「指标 vs epoch」曲线、做 checkpoint 选优。
- **句子级分数**：写进每条预测记录，让你能定位「哪条样本生成得差」，做逐样本诊断。

### 2.3 其他背景

- **jsonl 格式**：JSON Lines，每行一个独立 JSON 对象，适合追加写和逐行流式读取。
- **HuggingFace `datasets.load_metric`**：RL4LMs 的指标实现大量内部调用它加载官方指标（如 `meteor`、`rouge`、`bleu`），依赖在 `requirements.txt` 中锁版（如 `bert-score==0.3.11`、`nltk==3.7`、`sacrebleu==2.2.0`）。
- **`np.mean` 与 `"n/a"`**：指标实现里有的语料级分数用 `numpy` 均值，有的（如 BLEU 空预测时）直接返回字符串 `"n/a"` 兜底，下游要兼容这种非数值。

## 3. 本讲源码地图

| 文件 | 作用 | 本讲角色 |
|---|---|---|
| [rl4lms/envs/text_generation/metric.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py) | `BaseMetric` 契约 + 约 20 个内置指标实现 | **主战场 1** |
| [rl4lms/envs/text_generation/evaluation_utils.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/evaluation_utils.py) | `evaluate_on_samples` 评估管线（生成→打分→落盘） | **主战场 2** |
| [rl4lms/envs/text_generation/test_metric.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_metric.py) | 合成任务的两个指标（`increasing_numbers`、`dates`） | **自定义指标的最佳范本** |
| [rl4lms/envs/text_generation/post_processors.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/post_processors.py) | 预测后处理器（`three_sentence_summary`） | **主战场 3** |
| [rl4lms/envs/text_generation/registry.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py) | `MetricRegistry`、`PostProcessorRegistry` | 配置 id → 类的解析 |
| [rl4lms/envs/text_generation/training_utils.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py) | `build_metrics` 装配 + 评估触发时机 | 管线的调度方 |
| [rl4lms/envs/text_generation/logging_utils.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py) | `Tracker` 落盘（json/jsonl） | 产物的写入者 |
| [rl4lms/envs/text_generation/utils_supervised.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/utils_supervised.py) | 监督训练评估路径（后处理器在这里生效） | 对照参考 |

## 4. 核心概念与源码讲解

### 4.1 BaseMetric 契约

#### 4.1.1 概念说明

`BaseMetric` 是所有评估指标的抽象基类。它解决的问题是：**评估管线需要以统一方式调用任意指标**——管线不该关心你算的是 ROUGE 还是意图准确率，只关心「给你一批文本，你还我一个固定结构的字典」。

这个契约由三部分组成：

1. **输入六个参数**（详见 4.1.2），其中 `meta_infos`、`model`、`split_name` 三个是「可选原材料」，大多数指标用不上，个别指标（如意图准确率、困惑度）离不开。
2. **输出一个字典**：`{指标名: (句子级分数, 语料级分数)}`。
3. **指标名自带分类前缀**：内置实现普遍用 `lexical/`、`semantic/`、`diversity_metrics/`、`intent/` 这类斜杠前缀，把指标按维度分层，方便在日志和 wandb 里分组查看。

与 u3-l1 的奖励基类一样，这个基类本质上是**文档性契约**——Python 不做运行时签名检查，只要方法叫 `compute`、参数对得上、返回结构正确，不继承也能用（4.1.3 会给出仓库内的真实例子）。

#### 4.1.2 核心流程

`compute` 的调用契约如下：

```
输入：
  prompt_texts      List[str]          —— prompt 列表（评估时模型的条件输入）
  generated_texts   List[str]          —— 模型生成文本列表（与 prompt 逐位对齐）
  reference_texts   List[List[str]]    —— 多参考文本（外层每样本，内层多参考）
  meta_infos        List[Dict] = None  —— 每样本的任务元数据（如 ToTTo 的表格、daily_dialog 的意图）
  model             PreTrainedModel = None —— 策略的语言模型本体（困惑度等需要前向的指标用）
  split_name        str = None         —— 当前评估的 split 名（train/val/test）

输出：
  {
    指标名: (句子级分数列表 或 None, 语料级分数)
  }
  —— 一次 compute 可以返回多个指标名（如 RougeMetric 返回 4 个、DiversityMetrics 返回十几个）
```

约束要点：

- 四个文本列表**必须等长且逐位对齐**——`generated_texts[i]` 是 `prompt_texts[i]` 的生成、参考是 `reference_texts[i]`。这与 u3-l2 批式奖励的「长度对齐契约」同源。
- 句子级分数填 `None` 是**合法**的，管线会统一补齐（见 4.2.3）。
- 语料级分数应保证「越大越好」的方向一致（TER 这类「越小越好」的指标在实现里做了 `1 - score` 之类的归一）。

#### 4.1.3 源码精读

**（a）契约本体。** 基类只声明了 `compute`，docstring 里给出了返回结构的示例：

- [rl4lms/envs/text_generation/metric.py:21-41](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L21-L41) —— `BaseMetric` 用 `@abstractmethod` 声明 `compute`，六个参数如上；docstring 明确返回值形如 `"metric_1": ([0.5, 0.5, 0.8], 0.1)`，即 `(individual_scores, corpus_level_score)` 二元组。

**（b）最简实现：纯语料级指标。** `MeteorMetric` 是「只有语料级分数」的代表——HF 的 meteor 指标只输出整体分，所以二元组第一项填 `None`：

- [rl4lms/envs/text_generation/metric.py:107-127](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L107-L127) —— 构造函数里 `load_metric("meteor")`；`compute` 直接把 `generated_texts`/`reference_texts` 交给 HF 指标，返回 `{"lexical/meteor": (None, score)}`，指标名带 `lexical/` 前缀。

**（c）双分数实现：逐句 + 均值。** `BERTScoreMetric` 展示「两类分数都有」的标准写法：

- [rl4lms/envs/text_generation/metric.py:163-190](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L163-L190) —— HF bertscore 返回逐样本的 `f1` 列表，语料级分数用 `np.mean(bert_scores)` 现场聚合，返回 `{"semantic/bert_score": (bert_scores, corpus_level_score)}`。另注意构造函数里 `self._last_gpu`（[metric.py:169](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L169)）——大模型都堆在 `cuda:0`，指标特意挑最后一块卡跑，避免显存挤兑，这是多卡实践里的一个小细节。

**（d）用 `meta_infos` 的指标。** `IntentAccuracyDailyDialog`（daily_dialog 任务的意图准确率）展示了第三、四个输入参数的用法：

- [rl4lms/envs/text_generation/metric.py:663-719](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L663-L719) —— 整体流程：从 prompt 里按 `EOU_TOKEN` 切出对话历史并取最后一句（L685-690），与生成拼接后送入预训练意图分类器（L702-711）；真实意图标签从 `meta_infos` 里取 `info["intent"][0] - 1`（[metric.py:699](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L699)）；最后返回逐样本 0/1 匹配列表与均值（L713-718）。**关键点：这个指标打的是「生成回复的意图是否命中样本元数据里的目标意图」，根本不用 `reference_texts`**——说明契约里六个参数按需取用。

**（e）用 `model` 与 `split_name` 的指标。** `Perplexity` 把两个「环境参数」都用上了：

- [rl4lms/envs/text_generation/metric.py:444-445](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L444-L445) —— `split_name == "train"` 时直接返回空字典 `{}`：训练 split 上算困惑度既昂贵又意义有限，管线拿到空 dict 会自然跳过该指标的所有输出。
- [rl4lms/envs/text_generation/metric.py:450-454](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L450-L454) —— 注意它算的是**参考文本**（`reference_texts`）的困惑度而非生成文本，用传入的 `model`（即策略当前的语言模型）按滑动窗口逐段算 NLL，最后返回 `{"fluency_metrics/perplexity": (None, ...)}`（语料级 only）。

**（f）容错兜底。** `BLEUMetric` 展示「计算失败也不能让训练崩掉」的处理：

- [rl4lms/envs/text_generation/metric.py:216-224](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L216-L224) —— BLEU 的语料级计算在样本过短等情况下会抛异常（HF bleu 要求预测/参考非空等条件），这里 try/except 后返回 `{"lexical/bleu": (None, "n/a")}`，把失败编码成字符串哨兵值写进产物。

**（g）鸭子类型的真实案例。** 并非所有注册进 `MetricRegistry` 的类都继承了 `BaseMetric`：

- [rl4lms/envs/text_generation/metric.py:486-525](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L486-L525) —— `class ParentToTTo:` 后面**没有 `(BaseMetric)`**，[metric.py:528-552](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L528-L552) 的 `BLEUToTTo` 同理（两者都是 ToTTo 表格到文本任务的官方指标包装）。它们照样注册在 `MetricRegistry`（见下）并在训练里工作——注册表和调用方只认 `compute` 的签名与返回结构，与 u3-l1 奖励基类「文档性契约」完全一致。

**（h）注册表。** `MetricRegistry` 覆盖了 20 个指标 id，get/add 模式与其他注册表一致：

- [rl4lms/envs/text_generation/registry.py:149-182](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L149-L182) —— `_registry` 字典里 `"increasing_numbers"`、`"dates"` 指向 test_metric.py 的两个类；`"parent_totto"`、`"bleu_totto"` 指向上面两个不继承基类的类。`get(metric_id, kwargs)` 按 id 取类并 `cls(**kwargs)` 实例化；`add(id, metric_cls)` 供我们注入自定义指标（综合实践将用到）。

**（i）最佳范本：合成任务的指标。** 自定义指标照着 test_metric.py 写最省事，它零额外依赖、逻辑完整：

- [rl4lms/envs/text_generation/test_metric.py:11-32](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_metric.py#L11-L32) —— `IncreasingNumbersinText`：对每条生成文本调用 `RewardIncreasingNumbers.reward_increasing_numbers_in_text`（**直接复用训练奖励的静态方法**），返回 `{"synthetic/increasing_numbers_in_text": (逐文本分数列表, np.mean(列表))}`。
- [rl4lms/envs/text_generation/test_metric.py:35-51](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_metric.py#L35-L51) —— `DateInText` 同构，复用 `RewardSentencesWithDates.date_in_text` 的正则判断。

这里有个值得记住的设计味道：**「指标复刻奖励逻辑」**。合成任务的奖励和指标共用同一个打分函数，训练时奖励驱动、评估时指标验证，保证两边口径一致；而真实任务（如摘要）则刻意让奖励（ROUGE）与指标可以不同。复用的实现基础是奖励侧把打分逻辑写成了 `@staticmethod`（[test_reward.py:22-39](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_reward.py#L22-L39)），指标侧无需构造转移观测就能直接调用。

#### 4.1.4 代码实践

**实践目标**：不启动训练，单独调用一个内置指标的 `compute`，亲眼确认契约的输入输出结构；再通过改动输入观察句子级分数如何变化。

**操作步骤**：

1. 按第 1 讲完成 `pip install -e .`（本实践只用到 numpy 与合成任务指标，无网络下载）。
2. 在仓库根目录新建 `probe_metric.py`：

```python
# probe_metric.py（示例代码）
from rl4lms.envs.text_generation.test_metric import IncreasingNumbersinText

metric = IncreasingNumbersinText(min_tokens=20)
result = metric.compute(
    prompt_texts=["", ""],
    generated_texts=["1 2 3 4 5 6 7 8 9 10", "9 8 7"],
    reference_texts=[[""], [""]],
    meta_infos=[{}, {}],
    model=None,
    split_name="val",
)
print(result)
```

3. 运行 `python probe_metric.py`。
4. 把 `generated_texts` 里的 `"9 8 7"` 换成 `"3 4 5"`，再跑一次，对比两个分数。
5. 给 `generated_texts` 增加第三条 `"1"`（同时给 `prompt_texts`/`reference_texts`/`meta_infos` 各补一个元素，保持等长），观察句子级列表长度与语料级均值的变化。

**需要观察的现象**：

- 返回值是一个单键字典，键为 `"synthetic/increasing_numbers_in_text"`，值是 `(列表, 标量)` 二元组。
- `model=None`、`reference_texts` 为空串也不报错——这个指标根本不看它们。

**预期结果**（按 [test_reward.py:25-39](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_reward.py#L25-L39) 手动推演）：

- `"1 2 3 4 5 6 7 8 9 10"`：10 个 token 全是递增数字，`sorted_count = 10`，分母 `max(10, 20/2) = 10`，得分 `10/10 = 1.0`。
- `"9 8 7"`：首数字后立刻不递增，`sorted_count = 1`，分母 `max(3, 10) = 10`，得分 `0.1`。
- 因此第一次输出应为 `{'synthetic/increasing_numbers_in_text': ([1.0, 0.1], 0.55...)}`（语料级为两者均值 0.55）。
- 换成 `"3 4 5"` 后该样本得分 `3 / max(3, 10) = 0.3`，句子级分数随之上升、语料级均值变为 0.65。

以上数值为源码推演结果，请以本地运行输出为准（待本地验证）。

#### 4.1.5 小练习与答案

**练习 1**：`MeteorMetric` 和 `BERTScoreMetric` 的返回二元组第一项有何不同？为什么允许不同？

**答案**：`MeteorMetric` 返回 `(None, score)`——HF meteor 只给整体分，无逐句分可给；`BERTScoreMetric` 返回 `(f1 列表, np.mean(f1))`——HF bertscore 天然逐样本输出。契约允许第一项为 `None`，管线会统一填充（见 4.2.3），所以「只有语料级」的实现不必造假逐句分。

**练习 2**：`ParentToTTo` 和 `BLEUToTTo` 没有继承 `BaseMetric`，为什么还能注册进 `MetricRegistry` 并在训练中正常工作？

**答案**：Python 的鸭子类型。`MetricRegistry.get` 只做 `cls(**kwargs)`，评估管线只调用 `metric.compute(...)` 并按 `(sample_scores, corpus_score)` 解包返回值——全程没有 `isinstance` 检查。只要方法名、签名、返回结构对得上即可，与 u3-l1 讲过的奖励基类「文档性契约」一致。

**练习 3**：`Perplexity.compute` 为什么在 `split_name == "train"` 时返回空字典 `{}`？此外它打分的是生成文本还是参考文本？

**答案**：训练 split 上的文本正是策略在拟合的数据，困惑度参考意义有限且计算昂贵（要逐窗口跑前向），返回空字典让管线无痕跳过该指标。它计算的是**参考文本**的困惑度（[metric.py:450-454](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L450-L454)），用传入的策略语言模型 `model` 作为打分模型，衡量的是当前 LM 对任务参考文本的流畅度。

### 4.2 evaluate_on_samples 流程

#### 4.2.1 概念说明

`evaluate_on_samples` 是评估管线的唯一主干：给它一批 `Sample`（u2-l1 的数据契约）和一组指标，它负责「让模型把这批样本全部生成一遍、逐指标打分、组装预测记录、交给 Tracker 落盘」。

它与训练 rollout 是**完全独立的两条路**：

- rollout 走 `env.step`：逐 token、算奖励、算 KL、进 buffer（u5-l1 会精读）。
- 评估走 `policy.generate`：一次 HF 批量生成，只拿最终文本，不算任何训练用的量。

为什么评估不需要逐步过程？因为指标只消费**成品文本**——ROUGE、METEOR、意图准确率都只看「整段生成了什么」，不需要每步 logits 或优势。这也意味着评估生成本身可以完全复用 HF 的 `generate`（经 u4-l4 讲过的改造，返回值里恰好带有解码好的 `gen_texts`）。

管线的触发由 `OnPolicyTrainer` 控制（4.2.3 第 (e) 点），指标实例的装配由 `build_metrics` 完成。

#### 4.2.2 核心流程

`evaluate_on_samples` 的五段式流程（伪代码）：

```
输入: policy, tokenizer, samples(一个 split 的全部样本), batch_size,
      max_prompt_length, metrics(指标实例列表), epoch, split_name, tracker, gen_kwargs

第 1 段  分批生成
    for batch in get_batch(samples, batch_size):
        gen_texts = policy.generate(tokenizer, batch 的 prompts).gen_texts
        并行收集 generated / references / prompts / meta_infos 四个列表

第 2 段  逐指标打分
    for metric in metrics:
        metric_dict = metric.compute(prompts, gens, refs, metas,
                                     policy.get_language_model(), split_name)
        拆解: corpus_level_metrics[指标名] = 语料级分数
              sample_scores_by_metric[指标名] = 句子级分数（None → ["n/a"] × N 补齐）

第 3 段  组装预测记录
    每个样本一个 dict: split_name / sample_id / prompt_text / generated_text
                      / ref_text(<START-i>...<END-i> 标记) + 每个指标一列句子级分数

第 4 段  落盘
    tracker.log_predictions(epoch, split, 记录列表)  → 每个 epoch 一个 json（覆盖写）
    tracker.log_metrics(epoch, split, 语料级字典)    → 每个 split 一个 jsonl（追加写）
```

一个容易忽略的细节：**评估的生成参数默认复用 rollout 的**。`OnPolicyTrainer._setup` 从 `train_evaluation.generation_kwargs` 读取评估专用参数（没配就是 `None`），而 `policy.generate` 在 `gen_kwargs=None` 时回落到策略自己的 `_generation_kwargs`（即 YAML 里 `alg.policy.args.generation_kwargs`，如 `do_sample: True`）。所以想让评估用贪心解码而训练用采样解码时，要在 `train_evaluation` 里显式配 `generation_kwargs`。

#### 4.2.3 源码精读

**（a）分批工具。**

- [rl4lms/envs/text_generation/evaluation_utils.py:12-18](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/evaluation_utils.py#L12-L18) —— `get_batch` 是一个简单的滑动窗口生成器，把样本切成 `batch_size` 大小的批。简单到不值得复述，但它就是全框架唯一的分批工具，监督评估路径也用它。

**（b）第 1 段：批量生成。**

- [rl4lms/envs/text_generation/evaluation_utils.py:34-50](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/evaluation_utils.py#L34-L50) —— 外层 `tqdm(list(get_batch(...)), desc="Evaluating")` 逐批处理；每批调用 `generate_text` 拿生成文本，再从 `Sample` 上抽取 `references`、`prompt_or_input_text`、`meta_data` 三个平行列表（u2-l1 讲过的 Sample 四字段，这里 `id` 留到第 3 段用）。**注意这里没有 reward_fn、没有 KL**——评估与奖励彻底解耦。
- [rl4lms/envs/text_generation/evaluation_utils.py:100-114](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/evaluation_utils.py#L100-L114) —— `generate_text`：把 `dt_control_token` 前缀拼到每个 prompt 上，然后 `policy.generate(tokenizer, prompt_texts, max_prompt_length, gen_kwargs=gen_kwargs).gen_texts`。`gen_texts` 字段来自 `GenerationOutputs`（[policy/base_policy.py:89-97](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L89-L97)，其中 [L97](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/base_policy.py#L97) 就是解码好的文本列表）。`dt_control_token` 默认空串且训练器调用时不传（4.2.3 第 (e) 点），属于预留的控制前缀参数。

**（c）第 2 段：逐指标打分与 "n/a" 补齐。**

- [rl4lms/envs/text_generation/evaluation_utils.py:52-70](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/evaluation_utils.py#L52-L70) —— 对每个指标调用 `metric.compute(...)`，注意第 5 个实参是 `policy.get_language_model()`（[L62](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/evaluation_utils.py#L62)，即策略当前 LM，`Perplexity` 靠它前向）。返回的字典逐键解包成 `(sample_scores, corpus_score)`；`sample_scores is None` 时用 `["n/a"] * n_samples` 补齐（[L66-69](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/evaluation_utils.py#L66-L69)），保证第 3 段组装时每个指标列与样本严格对齐。产出两个字典：`corpus_level_metrics`（指标名→标量）与 `sample_scores_by_metric`（指标名→列表）。

**（d）第 3、4 段：预测记录与落盘。**

- [rl4lms/envs/text_generation/evaluation_utils.py:72-91](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/evaluation_utils.py#L72-L91) —— 每个样本组装一个 dict：`split_name`、`sample_id`（Sample.id，u2-l1 讲过它专为落盘追踪而生）、`prompt_text`、`generated_text`、`ref_text`。多参考文本被拼成一个带 `<START-1>...<END-1>` 标记的字符串（[L82-87](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/evaluation_utils.py#L82-L87)），人类可读且可逆解析。随后把 `sample_scores_by_metric` 里每个指标的第 `ix` 个分数挂到该记录上——**每个指标名成为预测记录的一个列**。
- [rl4lms/envs/text_generation/evaluation_utils.py:93-97](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/evaluation_utils.py#L93-L97) —— 两个落盘调用；`tracker` 为 `None` 时（如独立调用管线做实验）直接跳过落盘。

**（e）触发时机：训练器侧。**

- [rl4lms/envs/text_generation/training_utils.py:52-55](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L52-L55) —— `build_metrics`：把 YAML `train_evaluation.metrics` 列表逐个 `MetricRegistry.get(id, args)` 实例化。没配 `metrics` 时 `get("metrics", [])` 给空列表（[training_utils.py:158-159](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L158-L159)），训练照常、只是不评估打分。
- [rl4lms/envs/text_generation/training_utils.py:180-192](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L180-L192) —— `_evaluate_on_datapools`：对每个 split 调一次 `evaluate_on_samples`，把策略、tokenizer、该 split 样本、`eval_batch_size`、指标列表、评估专用 `gen_kwargs` 全部递进去。注意这里**没有传 `dt_control_token`**，保持默认空串。
- [rl4lms/envs/text_generation/training_utils.py:194-217](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L194-L217) —— `train_and_eval` 里的三个评估时机：**训练前**（L196-197，`epoch=iter_start`，断点续训时即恢复到的迭代号，先评 val+test 得到基线）；**训练中**（L213-214，每 `eval_every` 个迭代评一次 val）；**训练后**（L216-217，最后再评 val+test）。这也回答了 u1-l3 的一个遗留问题：产物目录里那些 `epoch_*` 文件正是这三类时机写出来的。
- 合成任务配置的指标清单见 [scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml:51-54](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L51-L54) —— `metrics` 列表里就一项 `increasing_numbers`（`min_tokens: 20` 与奖励同参，即 4.1.3 (i) 说的「口径一致」）。

**（f）落盘细节：Tracker 侧。**

- [rl4lms/envs/text_generation/logging_utils.py:67-74](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L67-L74) —— `log_predictions`：文件名 `epoch_{epoch}_{split_name}_split_predictions.json`，用 `"w"` **覆盖写**——每个 epoch 一个独立文件，不会互相覆盖（epoch 号不同）；同 epoch 重跑才会覆盖旧文件。它还会随机挑 10 条打进 log.txt 方便肉眼巡查（L77-81），wandb 开启时转成表格记录（L85-99）。
- [rl4lms/envs/text_generation/logging_utils.py:101-112](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L101-L112) —— `log_metrics`：文件名 `{split_name}_split_metrics.jsonl`，用 `"a"` **追加写**，每行 `{"epoch": ..., "metrics": {...}}`。一次实验跑完，这个文件就是「指标 vs epoch」曲线的原始数据。

汇总成一张产物对照表：

| 产物文件 | 写入者 | 写入模式 | 内容 |
|---|---|---|---|
| `{split}_split_metrics.jsonl` | `Tracker.log_metrics` | 追加（一行一 epoch） | 语料级分数（每指标一个标量） |
| `epoch_{e}_{split}_split_predictions.json` | `Tracker.log_predictions` | 覆盖（每 epoch 一文件） | 每样本：id、prompt、生成、参考 + 各指标句子级分数 |
| `rollout_info.jsonl`（u1-l3 讲过） | `Tracker.log_rollout_infos` | 追加 | 训练期奖励均值（`ep_rew` 等） |

#### 4.2.4 代码实践

**实践目标**：如果你在第 1 讲跑通过合成任务训练，本实践带你解剖结果目录里两类评估产物的结构；如果还没跑过，先完成第 5 节综合实践再回来。

**操作步骤**：

1. 进入结果目录 `{base_path}/{project_name}/{experiment_name}/`（第 1 讲的默认运行会落在 `rl4lm_exps/rl4lm_experiment/` 下）。
2. 查看 `val_split_metrics.jsonl`：

```python
# inspect_results.py（示例代码）
import jsonlines

with jsonlines.open("val_split_metrics.jsonl") as reader:
    for line in reader:
        print(line["epoch"], line["metrics"])
```

3. 挑一个预测文件（如 `epoch_0_val_split_predictions.json`），检查单条记录的字段：

```python
import json
preds = json.load(open("epoch_0_val_split_predictions.json"))
print(len(preds))
print(preds[0].keys())
print(preds[0])
```

**需要观察的现象**：

- `val_split_metrics.jsonl` 有多少行、每行的 `epoch` 取值是否与你配置的评估时机吻合（训练前一次 + `eval_every` 间隔各一次 + 结束一次）。
- 单条预测记录的键：`split_name`、`sample_id`、`prompt_text`、`generated_text`、`ref_text`，再加**每个配置的指标一列**（合成任务即 `synthetic/increasing_numbers_in_text`）。
- `ref_text` 是否带 `<START-1>`/`<END-1>` 标记。

**预期结果**：jsonl 逐行输出形如 `0 {'synthetic/increasing_numbers_in_text': 0.0x}`；预测记录的句子级分数与 `sample_id` 一一对应。具体数值取决于你的运行，待本地验证。

#### 4.2.5 小练习与答案

**练习 1**：`log_predictions` 每 epoch 写一个新 json 文件，`log_metrics` 却往同一个 jsonl 追加——为什么这样设计？

**答案**：预测记录含全量 prompt/生成/参考文本，一个 split 几十条就是上百 KB，若追加写目录会随 epoch 数线性膨胀且难以按 epoch 覆盖查看，所以每 epoch 独立成文件、用覆盖写（`"w"`）；指标每 epoch 只有几 KB 的一行，追加进同一 jsonl 恰好形成按行对齐的时间序列，一行一 epoch，方便直接画曲线和对比。

**练习 2**：管线里 `sample_scores is None` 时的补齐逻辑在哪一行？不补齐会发生什么？

**答案**：[evaluation_utils.py:66-69](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/evaluation_utils.py#L66-L69) 把 `None` 替换成 `["n/a"] * n_samples`。不补齐的话，第 3 段组装循环里 `sample_scores[ix]` 会对 `None` 取下标抛 `TypeError`，整个评估失败——所以任何「只有语料级」的指标实现**必须**返回 `None` 而不是省略或返回任意占位列表。

**练习 3**：评估生成为什么不需要奖励函数和 KL 控制器参与？

**答案**：指标只消费成品文本，奖励与 KL 都是**训练信号**——奖励进 buffer 参与优势估计（u5 系列），KL 由算法层逐步计算并叠加进总奖励（u5-l2）。评估只是「看看现在生成得多好」，不做任何参数更新，因此 `evaluate_on_samples` 的签名里根本没有这两个组件的位置；这也让评估可以在训练中途任意次触发而不影响训练状态。

### 4.3 预测后处理器

#### 4.3.1 概念说明

后处理器（post processor）是一类**纯文本函数**：`str -> str`，在「模型生成完」与「指标打分」之间插一刀，把生成文本变换成更适合打分的形态。

典型场景：CNN/DailyMail 的标准评估约定是「取生成的前三句」与参考摘要比 ROUGE。如果模型一口气生成了长文本，直接全文打分口径就错了——这时 `three_sentence_summary` 这类后处理器先截前三句，指标再打分。

它和 u3-l2 的「奖励塑形函数」方向相反：塑形发生在**训练侧**（改奖励信号），后处理发生在**评估侧**（改打分输入）。两者都不改变文本生成本身。

#### 4.3.2 核心流程

当前仓库里后处理器的接入流程（监督评估路径）：

```
YAML 配置 generation_kwargs.post_processing_fn: {id: three_sentence_summary}
        │
        ▼
生成时 pop 出 post_processing_fn（HF generate 不认识这个参数，不 pop 会报错）
        │
        ▼
PostProcessorRegistry.get(id) 解析成函数
        │
        ▼
对每条生成文本应用该函数 → 再收集参考/元数据 → 之后才进入指标 compute
```

注册方式与所有注册表一致：`PostProcessorRegistry.add(id, fn)`。

#### 4.3.3 源码精读

**（a）唯一内置后处理器。**

- [rl4lms/envs/text_generation/post_processors.py:4-8](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/post_processors.py#L4-L8) —— `three_sentence_summary`：用 `nltk.sent_tokenize` 切句，取前三句，`"\n".join` 返回。整个文件就这一个函数，`str -> str`，无状态。

**（b）注册表。**

- [rl4lms/envs/text_generation/registry.py:249-264](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L249-L264) —— `PostProcessorRegistry` 目前只登记了 `"three_sentence_summary"` 一个 id，get/add 模式与其余六个注册表完全一致（u6-l2 会系统梳理）。

**（c）接入点：目前只在监督评估路径。**

- [rl4lms/envs/text_generation/utils_supervised.py:256-289](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/utils_supervised.py#L256-L289) —— `generate_on_samples`（SupervisedTrainer 的评估路径）：先 `deepcopy(generation_kwargs)`，再 `pop("post_processing_fn")`（[L264-265](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/utils_supervised.py#L264-L265)）——**必须 pop**，因为剩下的 kwargs 会原样透传给 HF `model.generate`，多塞一个它不认识的键会直接报错；随后按 id 从注册表解析函数（L266-268），逐条应用于生成文本（L280-282），最后收集参考等进入指标阶段。

**（d）一个必须知道的边界事实。** RL 微调的评估路径（本讲 4.2 的 `evaluate_on_samples`）**目前没有后处理器**——对比两个签名：

- [rl4lms/envs/text_generation/evaluation_utils.py:21-33](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/evaluation_utils.py#L21-L33) —— RL 评估的参数表里没有任何后处理入口；生成后的文本原样进指标。

也就是说：在 RL 任务（如摘要 PPO 配置）的 `train_evaluation.generation_kwargs` 里写 `post_processing_fn` 并不会生效。若要支持，需要仿照监督路径在 `evaluate_on_samples` 的生成循环里做同样的 pop + apply（这是一个很小的改造点，留给你在综合实践后思考）。

#### 4.3.4 代码实践

**实践目标**：亲手验证 `three_sentence_summary` 的行为，并注册一个自定义后处理器，体会 `str -> str` 契约的简单性。

**操作步骤**：

1. 新建 `probe_post_processor.py`：

```python
# probe_post_processor.py（示例代码）
import nltk
from rl4lms.envs.text_generation.post_processors import three_sentence_summary
from rl4lms.envs.text_generation.registry import PostProcessorRegistry

text = ("Jeff joined Microsoft in 1992. He led SharePoint Portal Server. "
        "It exceeded $2 billion in revenue. Later he led corporate strategy.")

try:
    print(three_sentence_summary(text))
except LookupError:
    # 首次使用 nltk 切句需要下载 punkt 分词器
    nltk.download("punkt")
    print(three_sentence_summary(text))

# 注册一个自定义后处理器：只保留最后一句
def last_sentence(text: str) -> str:
    sents = nltk.sent_tokenize(text)
    return sents[-1] if sents else text

PostProcessorRegistry.add("last_sentence", last_sentence)
print(PostProcessorRegistry.get("last_sentence")(text))
```

2. 运行 `python probe_post_processor.py`（`nltk` 已在 requirements 锁版；若触发 `LookupError` 自动下载 punkt，需要网络）。

**需要观察的现象**：

- 第一个输出只有前三句、以换行分隔；第二个输出只有最后一句。
- `PostProcessorRegistry.get("last_sentence")` 能取到刚注册的函数——`add` 之后立刻可用。

**预期结果**（句子切分是确定性的）：第一个输出为 `"Jeff joined Microsoft in 1992.\nHe led SharePoint Portal Server.\nIt exceeded $2 billion in revenue."`；第二个输出为 `"Later he led corporate strategy."`。待本地验证。

#### 4.3.5 小练习与答案

**练习 1**：`post_processing_fn` 为什么必须从 `generation_kwargs` 里 `pop` 出来，而不是一起传给 `model.generate`？

**答案**：它是 RL4LMs 自己的配置约定，不是 HuggingFace generate 的参数。`utils_supervised.py:264-268` 先 deepcopy 再 pop，剩余 kwargs 才透传给 generate；不 pop 会因未知关键字参数直接抛错。这也解释了为什么它被塞在 `generation_kwargs` 字典里——借着已有的配置通道搭便车。

**练习 2**：后处理器的函数签名约束是什么？能返回 None 或列表吗？

**答案**：约定是单参数 `str -> str`。调用处 `[post_processing_fn(text) for text in batch_generated_texts]` 期望每条变换后仍是字符串并进入后续指标计算，返回 None/列表会让指标收到错误类型。极端输入（空文本）也应优雅返回字符串而非抛异常。

**练习 3**：如果想让 RL 评估路径也支持后处理，最小改动点在哪里？

**答案**：在 [evaluation_utils.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/evaluation_utils.py) 的 `generate_text`（或其调用循环）里仿照 `utils_supervised.py:263-268`：从 `gen_kwargs` pop 出 `post_processing_fn`、经 `PostProcessorRegistry.get` 解析、对 `gen_texts` 逐条应用。注意 RL 评估的 `gen_kwargs` 允许为 `None`（此时策略回落到自己的生成参数），要处理好这个默认值分支。这是改造建议而非仓库现有功能。

## 5. 综合实践

把本讲三块知识串成一个闭环：**实现自定义指标 `MyMetric`（生成长度的句子级分布 + 语料级均值）→ 注册 → 接进合成任务配置 → 跑通训练 → 解剖产物文件**。

### 5.1 实现并注册 MyMetric

新建 `my_metrics.py（示例代码，与第 2 步的运行脚本放同一目录）`：

```python
# my_metrics.py（示例代码）
from typing import Any, Dict, List

import numpy as np
from transformers import PreTrainedModel

from rl4lms.envs.text_generation.metric import BaseMetric


class MyGenerationLengthMetric(BaseMetric):
    """句子级：每条生成文本的词数分布；语料级：平均词数。"""

    def compute(
        self,
        prompt_texts: List[str],
        generated_texts: List[str],
        reference_texts: List[List[str]],
        meta_infos: List[Dict[str, Any]] = None,
        model: PreTrainedModel = None,
        split_name: str = None,
    ) -> Dict[str, Any]:
        # 句子级分数：逐样本的生成词数，本身就是该 split 上的"长度分布"
        lengths = [len(text.split()) for text in generated_texts]
        # 语料级分数：均值
        corpus_score = float(np.mean(lengths))
        return {"my/avg_generation_length": (lengths, corpus_score)}
```

对照 4.1 的契约自查一遍：六个参数签名一致、返回单键字典、值是 `(句子级列表, 语料级标量)` 二元组、指标名带 `my/` 前缀——不继承 `BaseMetric` 也能工作（练习 4.1-2），但继承它更利于读代码的人。

### 5.2 写一个「注册后再启动训练」的入口

关键点：`MetricRegistry` 的查找发生在 `OnPolicyTrainer._setup` → `build_metrics`（构造 Trainer 时），所以**注册必须发生在 Trainer 构造之前**。不能先跑 `train_text_generation.py` 再想办法注入。为此写一个 wrapper 脚本（不修改任何源码）：

```python
# run_with_my_metric.py（示例代码，放在 scripts/training/ 目录下）
from rl4lms.envs.text_generation.registry import MetricRegistry
from my_metrics import MyGenerationLengthMetric

# 先注册，再进入训练装配
MetricRegistry.add("my_gen_length", MyGenerationLengthMetric)

from train_text_generation import main  # 同目录下直接导入入口

main(
    config_path="task_configs/synthetic_generate_increasing_numbers/gpt2_ppo_my_metric.yml",
    project_name="rl4lm_exps",
    experiment_name="my_metric_exp",
    base_path_to_store_results="./results",
    entity_name=None,
    log_to_wandb=False,
)
```

在 `scripts/training/` 目录下运行 `python run_with_my_metric.py`（`my_metrics.py` 也放在该目录，保证可导入）。

### 5.3 准备配置

复制 `gpt2_ppo.yml` 为 `task_configs/synthetic_generate_increasing_numbers/gpt2_ppo_my_metric.yml`，只改 `train_evaluation` 块（其余原样保留）：

```yaml
train_evaluation:
  eval_batch_size: 256
  n_iters: 10          # 实验调小，原值 100
  eval_every: 5
  save_every: 20
  metrics:
    - id: increasing_numbers
      args:
        min_tokens: 20
    - id: my_gen_length     # 新增；不写 args 时按 {} 处理（见 training_utils.py:53-54）
```

### 5.4 验收：跑训练、查产物

1. 运行 `python run_with_my_metric.py`。合成任务零数据依赖、gpt2 很小，CPU 也能慢跑（待本地验证具体耗时）。
2. 训练结束后进入 `scripts/training/results/rl4lm_exps/my_metric_exp/`，逐项检查：

| 检查项 | 预期 |
|---|---|
| `val_split_metrics.jsonl` | 有 3 行：epoch 0（训练前基线）、epoch 4、epoch 9（对应 4.2.3 (e) 的三个时机：训练前、`(4+1)%5==0`、训练结束），每行 `metrics` 里同时出现 `synthetic/increasing_numbers_in_text` 与 `my/avg_generation_length` |
| `test_split_metrics.jsonl` | 有 2 行：epoch 0 与 epoch 9（test 只在训练前后评） |
| `epoch_0_val_split_predictions.json` | 每条记录含 7 个键：`split_name`、`sample_id`、`prompt_text`、`generated_text`、`ref_text`、`synthetic/increasing_numbers_in_text`、`my/avg_generation_length` |
| 句子级分布 | 预测文件里 `my/avg_generation_length` 列是逐样本整数列表的逐元素值；配合 `terminate_on_eos` 与 `max_episode_length=20`，长度不应超过 20（GPT-2 以 EOS 兼 pad，见 u1-l3） |
| 曲线关系 | `rollout_info.jsonl` 的 `ep_rew`（任务奖励）若上升，`val_split_metrics.jsonl` 里 `synthetic/increasing_numbers_in_text` 应同步上升——因为两者复用同一打分逻辑（4.1.3 (i)）；而 `my/avg_generation_length` 观察的是另一个维度，涨跌不限 |

3. 用 4.2.4 的 `inspect_results.py` 快速核对结构。

**思考题**（选做）：如果把 `my/avg_generation_length` 换成负号当奖励去训练，模型会学会什么？（提示：长度趋近 0——这正是 2.1 节说的「指标不等于好的奖励」的活例子。）

## 6. 本讲小结

- **`BaseMetric.compute` 契约**：输入六个等长参数（prompt、生成、多参考、元数据、LM、split 名），输出 `{指标名: (句子级分数或 None, 语料级分数)}`；一次可返回多个键；契约靠鸭子类型维系，`ParentToTTo` 等不继承基类也能注册使用。
- **两类分数各司其职**：句子级分数逐样本写进预测记录供诊断，语料级分数按 epoch 追加进 `{split}_split_metrics.jsonl` 供画曲线与选优；`None` 句子级分数由管线统一补成 `"n/a"`。
- **`evaluate_on_samples` 五段式**：分批生成（`policy.generate().gen_texts`，与奖励/KL 完全解耦）→ 逐指标 `compute`（传入 `policy.get_language_model()`）→ 组装逐样本预测记录（含 `<START-i>/<END-i>` 参考标记）→ 双通道落盘；由训练器在「训练前 / 每 eval_every / 训练后」三类时机触发。
- **两个落盘通道**：预测 json 每 epoch 独立覆盖写，指标 jsonl 每 split 一个追加写——体量与时间序列两种需求决定两种模式。
- **指标可以复刻奖励逻辑**：合成任务的 `IncreasingNumbersinText` 直接调用奖励的静态打分方法，保证训练驱动信号与监控口径一致。
- **后处理器现状**：`str -> str` 的 `three_sentence_summary` 经 `PostProcessorRegistry` 解析，目前只在监督评估路径（`utils_supervised.generate_on_samples`）生效，RL 评估路径暂无此入口。
- **注册先于装配**：自定义指标必须经 `MetricRegistry.add` 注入、且发生在 `OnPolicyTrainer` 构造之前，才能被 YAML 的字符串 id 找到。

## 7. 下一步学习建议

- **u3-l4（学习型奖励与偏好奖励模型）**：本讲 4.1.3 见过的 `LearnedRewardMetric`/`IntentAccuracyDailyDialog` 的「奖励版」 counterparts——同一批分类器如何既当奖励又当指标，以及偏好奖励模型如何组合多个信号。
- **u6-l1（OnPolicyTrainer 精读）**：本讲只看了训练器里评估相关的三段代码，下一单元第 1 讲将完整拆解六个 `build_*` 工厂与训练-评估外层循环。
- **u6-l3（Tracker 与 Warm Start）**：本讲只解剖了 `log_predictions`/`log_metrics` 两个方法，那一讲会给出实验目录全部 8 类产物的「文件 ↔ 写入代码」对照表与断点续训机制。
- **顺手读**：[rl4lms/envs/text_generation/metric.py:722-777](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L722-L777) 的 `__main__` 演示块——里面是被注释掉的各指标最小调用样例（ROUGE、TER、chrF 等），是写自定义指标时最好的「参数怎么传」参考；注意其中当前启用的 CIDEr/SPICE 演示需要额外的外部工具（SPICE 依赖 Java），本地未配置时可能失败，优先参考注释掉的纯文本指标样例。
