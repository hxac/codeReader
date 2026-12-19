# 学习型奖励与偏好奖励模型

> 所属单元：u3 奖励函数与评估指标 ｜ 讲义编号：u3-l4 ｜ 难度：intermediate
> 前置讲义：u3-l2（用 NLG 指标当奖励：从 ROUGE 到 BERTScore）

## 1. 本讲目标

学完本讲，你应该能够：

1. 说清「规则奖励 → 指标奖励 → 学习型奖励」这条升级路径的动机：当目标写不出公式时，就训练一个模型来打分。
2. 精读 `LearnedRewardFunction` 与 `LearnedBatchedRewardFunction`：如何把一个 HuggingFace 分类器包装成符合 RL4LMs 契约的奖励，`label_ix` 与 `include_prompt_for_eval` 各自控制什么。
3. 读懂 `CommonGenPrefRM` 的奖励组合公式：偏好模型分、METEOR 分、概念缺失惩罚三者如何加权融合，以及 T5-11B 偏好模型如何用「good/bad 两个词元的 softmax」把生成模型变成打分器。
4. 跟踪意图分类器的完整数据管线：DailyDialog 数据池 → 训练脚本 → HuggingFace Hub 上的 checkpoint → `IntentAccuracy` 奖励与 `IntentAccuracyDailyDialog` 指标。
5. 独立实现并注册一个基于小型情感分类模型的自定义奖励。

## 2. 前置知识

本讲在 u3-l1、u3-l2、u3-l3 的基础上继续，先快速回顾三条已建立的认知：

- **奖励契约**：奖励函数是可调用对象，单样本版接收 \((prev\_obs, action, current\_obs, done, meta\_info)\) 返回 float；批式版（`BatchedRewardFunction`）接收等长的五个列表返回分数列表。环境从不跳过调用，稀疏与密集是奖励函数自己的选择——内置的学习型奖励全部是稀疏的：`done=False` 时一律返回 0。
- **批式奖励的回填机制**：`env.step` 遇到批式奖励先用 `-inf` 占位，rollout 结束后由 `compute_batched_rewards` 统一打分回填。本讲的 `CommonGenPrefRM`、`LearnedBatchedRewardFunction`、`IntentAccuracy` 全都走这条通道。
- **奖励驱动训练、指标只做监控**：同一套打分逻辑往往在 reward.py 与 metric.py 各有一份镜像，训练侧进 buffer 参与策略更新，评估侧只落盘画曲线。

本讲需要的新术语：

- **分类器（classifier）**：输入一段文本，输出每个类别的得分。HuggingFace 的 `AutoModelForSequenceClassification` 在最后接一个线性头，输出形状为 `(批大小, 类别数)` 的 logits，经 softmax 后可解释为各类别概率。
- **label_ix（目标类别下标）**：分类器输出多个类别的分数，奖励只关心其中一个——比如 IMDB 情感模型中下标 1 表示「积极」。奖励就是把「积极」的概率取出来当分数。
- **偏好数据（preference data）**：不给出标准答案，只给出「好/坏」或「A 比 B 好」的相对判断。RLHF 的奖励模型正是从这类数据训练而来；RL4LMs 的 CommonGen 偏好模型用的就是 `good`/`bad` 二值标注。
- **logits**：模型最后一层未归一化的原始分数，softmax 后才变成概率。

## 3. 本讲源码地图

| 文件 | 作用 |
| --- | --- |
| [rl4lms/envs/text_generation/reward.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py) | 奖励函数总库；本讲精读其中的 `LearnedRewardFunction`、`LearnedBatchedRewardFunction`、`IntentAccuracy` |
| [rl4lms/envs/text_generation/preference_reward.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/preference_reward.py) | T5-11B 偏好模型的加载与打分，以及组合式奖励 `CommonGenPrefRM` |
| [rl4lms/envs/text_generation/metric.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py) | 评估侧镜像：`LearnedRewardMetric`、`IntentAccuracyDailyDialog` |
| [rl4lms/envs/text_generation/registry.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py) | 注册表；本讲涉及的三个 id：`learned_reward`、`intent_accuracy`、`common_gen_preference_model` |
| [scripts/reward-modeling/train_intent_classifier.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/reward-modeling/train_intent_classifier.py) | 意图分类器训练脚本（HF Trainer） |
| [scripts/reward-modeling/evaluate_intent_classifier.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/reward-modeling/evaluate_intent_classifier.py) | 意图分类器评估脚本（classification_report） |
| [rl4lms/data_pools/custom_text_generation_pools.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/custom_text_generation_pools.py) | 打分对象与训练数据的来源：`IMDB`、`CommonGen`、`DailyDialog` 三个数据池 |
| [scripts/training/task_configs/imdb_text_continuation/gpt2_ppo.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/imdb_text_continuation/gpt2_ppo.yml) | 使用 `learned_reward` 的任务配置 |
| [scripts/training/task_configs/common_gen/t5_ppo_on_supervised.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/common_gen/t5_ppo_on_supervised.yml) | 使用 `common_gen_preference_model` 的任务配置 |
| [scripts/training/task_configs/dialog/gpt2_ppo.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/dialog/gpt2_ppo.yml) | 使用 `intent_accuracy` 的任务配置 |

## 4. 核心概念与源码讲解

### 4.1 分类器奖励：LearnedRewardFunction 与 LearnedBatchedRewardFunction

#### 4.1.1 概念说明

u3-l2 讲的指标奖励（ROUGE、METEOR……）有一个共同前提：目标能被一个**可计算的公式**衡量。但很多训练目标写不出公式——「这条影评续写是积极的吗？」「这句回复符合对话意图吗？」这类判断：

- 人一眼能看出对错，却很难形式化成规则；
- 但**收集一批标注样本、训练一个分类器**并不难。

于是产生了奖励的第三条升级路径：

```
规则奖励（increasing_numbers：手写逻辑）
    → 指标奖励（ROUGE/METEOR：现成 NLG 公式，u3-l2）
    → 学习型奖励（本讲：训练出来的模型当裁判）
    → 偏好奖励模型（4.2：从 human preference 数据训练的裁判）
```

RL4LMs 在 reward.py 中为「学习型奖励」准备了两个类，二者构造参数完全一致、打分逻辑完全一致，区别只在调用粒度：

| 类 | 输入粒度 | 特点 |
| --- | --- | --- |
| `LearnedRewardFunction` | 单条转移（5 个标量参数） | 契约样板；**未被注册进任何 YAML 可用的 id** |
| `LearnedBatchedRewardFunction` | 一批转移（5 个等长列表） | 一次前向打整批分数，注册 id 为 `learned_reward` |

为什么注册的是批式版？回忆 u3-l2 的回填机制：rollout 结束时 `compute_batched_rewards` 把整个 rollout 的所有转移一次性交给奖励函数。逐条调用分类器等于用 batch_size=1 推理，白白牺牲 GPU 吞吐；批式版把所有 `done=True` 的 episode 收集起来一次前向，效率高得多。

两个关键构造参数（在两个类中含义相同）：

- **`label_ix`**：从分类器输出的各类别概率中取哪一个下标当奖励。IMDB 情感任务取 1（积极类），奖励即 \( r = P(\text{积极} \mid \text{text}) \)。
- **`include_prompt_for_eval`**：打分输入是「prompt + 生成」还是只有「生成」。IMDB 是续写任务，只评生成部分会缺语境，所以默认 `True`。

#### 4.1.2 核心流程

单个 `LearnedRewardFunction` 的打分流程：

```
输入: prev_obs, action, current_obs, done, meta_info
1. 若 not done → 返回 0（稀疏奖励契约）
2. 拼接文本: text = (prev_obs.prompt 若 include_prompt_for_eval) + current_obs.context_text
3. tokenizer(text) → 分类器前向 → logits
4. r = softmax(logits)[label_ix]
5. 返回 float(r)
```

批式版本 `LearnedBatchedRewardFunction` 的流程：

```
输入: prompt_texts, gen_texts, ref_texts, dones, meta_infos（五个等长列表）
1. rewards = 全 0 向量（长度 = len(prompt_texts)）
2. 过滤出 done=True 的位置 ix，收集其 (prompt, gen) 拼接文本
3. 收集到的文本一次性 tokenize + 分类器前向
4. scores = softmax(logits, dim=1)[:, label_ix]
5. rewards[done 的位置] = scores，返回
```

注意第 5 步：**只有 done 的位置拿到真实分数，其余位置保持 0**。这不是疏漏——`compute_batched_rewards` 在 rollout 结束后回填时，只有 episode 终止步的 `task_reward` 会被消费为该 episode 的奖励（非终止步的转移奖励在稀疏设定下本来就是 0）。

与环境的协作流程（承接 u3-l2，批式奖励特有的两阶段）：

1. `env.step` 检测到奖励是 `BatchedRewardFunction` 子类 → 本步返回 `reward = -inf` 占位；
2. rollout 结束 → `compute_batched_rewards` 收集所有转移的 prompt/生成/参考/done/meta_info，调用奖励函数得到真实分数并写入 `transition.task_reward`。

数学上，分类器奖励就是一次带温度 1 的 softmax 归一化：

\[ r = \mathrm{softmax}(\mathbf{z})[k] = \frac{\exp(z_k)}{\sum_{j} \exp(z_j)}, \quad k = \text{label\_ix} \]

分数落在 \((0, 1)\) 内且对生成文本可微（当然，奖励训练时只取数值、不回传梯度）。

#### 4.1.3 源码精读

**① 构造函数：加载分类器并设置左截断**

[rl4lms/envs/text_generation/reward.py:L442-L454](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L442-L454) 定义 `LearnedRewardFunction.__init__`：按 `model_name` 加载 `AutoTokenizer` 与 `AutoModelForSequenceClassification`，自动选择 cuda/cpu，并保存 `label_ix` 与 `include_prompt_for_eval`。其中这行值得注意：

```python
self._metric_tokenizer.truncation_side = "left"
```

左截断意味着：当「prompt + 生成」超过分类器最大长度时，**从左侧截掉 prompt 的开头、完整保留生成部分**。奖励应当对「模型生成了什么」敏感，而不是对固定不变的 prompt 敏感——这是个小而关键的设计。

**② 单样本打分逻辑**

[rl4lms/envs/text_generation/reward.py:L456-L483](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L456-L483) 是 `LearnedRewardFunction.__call__`：`done` 时按 `include_prompt_for_eval` 决定是否把 `current_observation.prompt_or_input_text`（注意：取的是**前一个观测**的 prompt，二者在同一 episode 内恒相同）拼在 `next_observation.context_text` 前面，然后 tokenize、前向、`softmax(outputs.logits.flatten())`、取 `scores[self._label_ix].item()`；`done=False` 时返回 0。与 u3-l1 讲过的稀疏契约完全一致。

**③ 批式版本**

[rl4lms/envs/text_generation/reward.py:L318-L330](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L318-L330) 是 `LearnedBatchedRewardFunction.__init__`，构造参数与单样本版逐字相同。[rl4lms/envs/text_generation/reward.py:L332-L367](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L332-L367) 是其 `__call__`：先遍历挑出 `done` 的位置（L345-L352），再把收集到的文本一次性送入分类器（L355-L362），`softmax(..., dim=1)` 后取第 `label_ix` 列，最后 `rewards[indices_with_done] = scores`（L363-L365）把分数精确写回 done 位置，其余位置保持 0。

**④ 一个重要的阅读陷阱：注册表里的 `learned_reward` 是批式版**

[rl4lms/envs/text_generation/registry.py:L58-L78](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L58-L78) 同时 import 了两个类（`LearnedRewardFunction` 在 L65、`LearnedBatchedRewardFunction` 在 L66），但看注册表本体 [rl4lms/envs/text_generation/registry.py:L115-L136](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L115-L136)：`"learned_reward": LearnedBatchedRewardFunction`（L119）——**只有批式版注册了 id，单样本版被 import 却没有注册**。也就是说，YAML 里写 `id: learned_reward` 实例化的一定是批式版；单样本版 `LearnedRewardFunction` 在当前仓库里无法通过任何配置 id 引用，它的角色更像一份「契约样板」。如果你在代码里直接实例化单样本版逐条打分（比如做调试），是完全可以的——鸭子类型不要求走注册表。

**⑤ 实战配置：IMDB 情感续写任务**

[scripts/training/task_configs/imdb_text_continuation/gpt2_ppo.yml:L7-L12](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/imdb_text_continuation/gpt2_ppo.yml#L7-L12) 展示了标准用法：

```yaml
reward_fn:
  id: learned_reward
  args:
    model_name: lvwerra/distilbert-imdb
    label_ix: 1
    include_prompt_for_eval: True
```

三个参数正好一一对应构造函数形参：用 `lvwerra/distilbert-imdb`（在 IMDB 上微调过的 DistilBERT 情感分类器）打分，取下标 1（积极类）的概率当奖励，打分时拼上 prompt。注意此奖励**不使用参考文本**——分类器直接对生成内容打分，`ref_texts` 参数虽然传入但被忽略，这与指标奖励（必须与参考比对）形成本质区别。

顺带一提：IMDB 数据池 [rl4lms/data_pools/custom_text_generation_pools.py:L209-L238](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/custom_text_generation_pools.py#L209-L238) 把每条影评前 50% 的词当 prompt、全文当参考——所以「参考」其实只是原始影评，奖励并没有用它。

**⑥ 评估侧镜像：LearnedRewardMetric**

[rl4lms/envs/text_generation/metric.py:L44-L104](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L44-L104) 的 `LearnedRewardMetric` 与奖励版共用同一套打分逻辑，注册为指标 id `learned_reward`（[rl4lms/envs/text_generation/registry.py:L153](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L153)）。IMDB 配置 [scripts/training/task_configs/imdb_text_continuation/gpt2_ppo.yml:L55-L59](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/imdb_text_continuation/gpt2_ppo.yml#L55-L59) 用同一个模型同时做奖励与监控指标，保证训练曲线与评估曲线口径一致。它比奖励版多一个 `batch_size` 参数做分批推理（评估集可能很大），并把逐样本分数与语料均值一并返回（L101-L103）——正是 u3-l3 讲过的「句子级 + 语料级」二元组结构。

**⑦ 学习型奖励的另一个实例：IntentAccuracy（预告 4.3）**

[rl4lms/envs/text_generation/reward.py:L608-L659](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L608-L659) 的 `IntentAccuracy` 是 daily_dialog 对话任务的学习型奖励：意图分类器判对得 1 分、判错得 0 分，再叠加 METEOR 作为平滑塑形分。它的组合方式与细节放在 4.3 精读，这里只需知道：**它也是 `BatchedRewardFunction`，也走 `-inf` 占位回填通道**。

#### 4.1.4 代码实践

**实践目标**：亲手实现一个 `LearnedRewardFunction` 风格的自定义情感奖励，通过 `RewardFunctionRegistry.add` 注册，并在 `dummy_pool` 的几条文本上跑通打分逻辑，最后用两句话写清「是否把 prompt 拼进打分输入」的取舍。

**操作步骤**：

第 1 步：在仓库外（或任意可被 Python import 的目录）新建 `my_rewards.py`，写下你自己的奖励类。以下为**示例代码**（仿照 [rl4lms/envs/text_generation/reward.py:L442-L483](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L442-L483) 手写，非项目原有代码；刻意不继承 `LearnedRewardFunction`，目的是把模式内化一遍）：

```python
# my_rewards.py —— 示例代码
import torch
from transformers import AutoModelForSequenceClassification, AutoTokenizer
from rl4lms.envs.text_generation.observation import Observation
from rl4lms.envs.text_generation.reward import RewardFunction
from rl4lms.envs.text_generation.registry import RewardFunctionRegistry


class MySentimentRewardFunction(RewardFunction):
    def __init__(self, model_name: str, label_ix: int,
                 include_prompt_for_eval: bool = True):
        super().__init__()
        self._device = "cuda" if torch.cuda.is_available() else "cpu"
        self._tokenizer = AutoTokenizer.from_pretrained(model_name)
        self._tokenizer.truncation_side = "left"     # 超长时保住"生成"，截掉 prompt 开头
        self._model = AutoModelForSequenceClassification.from_pretrained(
            model_name).to(self._device)
        self._label_ix = label_ix
        self._include_prompt_for_eval = include_prompt_for_eval

    def __call__(self, current_observation: Observation, action: int,
                 next_observation: Observation, done: bool,
                 meta_info=None) -> float:
        if done:
            text = (current_observation.prompt_or_input_text
                    if self._include_prompt_for_eval else "")
            text += next_observation.context_text
            with torch.no_grad():
                enc = self._tokenizer(text, return_tensors="pt", truncation=True)
                logits = self._model(input_ids=enc.input_ids.to(self._device),
                                     attention_mask=enc.attention_mask.to(self._device)).logits
                probs = torch.softmax(logits.flatten(), dim=0)
                return probs[self._label_ix].item()
        return 0        # 稀疏奖励契约：中间步恒为 0


# 模块导入时即完成注册
RewardFunctionRegistry.add("my_sentiment_reward", MySentimentRewardFunction)
```

第 2 步：写一个测试脚本，从 `dummy_pool` 取 prompt、手工构造 `Observation` 来调用奖励。构造方式模仿 reward.py 自带的 `__main__` 演示（[rl4lms/envs/text_generation/reward.py:L662-L670](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L662-L670)）：`Observation` 共 11 个位置参数，奖励函数只用到第 3 位（`prompt_or_input_text`）和第 6 位（`context_text`），其余填 `None` 即可（字段顺序见 [rl4lms/envs/text_generation/observation.py:L10-L35](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py#L10-L35)）。以下为**示例代码**：

```python
# test_my_reward.py —— 示例代码
import my_rewards   # 触发 RewardFunctionRegistry.add
from rl4lms.envs.text_generation.observation import Observation
from rl4lms.envs.text_generation.registry import RewardFunctionRegistry
from rl4lms.envs.text_generation.test_datapool import TestTextGenPool


def make_obs(prompt: str, generated: str) -> Observation:
    # 11 个位置参数中，只填第 3 位 prompt 文本、第 6 位已生成文本
    return Observation(None, None, prompt, None, None, generated,
                       [], None, None, None, None)


if __name__ == "__main__":
    # dummy_pool：n_samples 条相同 prompt 的样本（prepare 签名见 test_datapool.py L6）
    pool = TestTextGenPool.prepare(split="train", prompt="The movie was really",
                                   n_samples=100)
    sample, weight = pool[0]          # __getitem__ 返回 (sample, 权重) 元组
    prompt = sample.prompt_or_input_text

    # 走注册表实例化，与 YAML 装配路径一致
    reward_fn = RewardFunctionRegistry.get("my_sentiment_reward", {
        "model_name": "lvwerra/distilbert-imdb",   # 与 imdb 任务配置同款分类器
        "label_ix": 1,
        "include_prompt_for_eval": True,
    })

    candidates = ["a wonderful experience.", "a complete waste of time."]
    for gen in candidates:
        prev_obs = make_obs(prompt, "")          # 前观测提供 prompt
        cur_obs = make_obs(prompt, gen)          # 当前观测提供已生成文本
        print(gen, "->", reward_fn(prev_obs, 0, cur_obs, True, None))

    # 验证稀疏契约：done=False 应返回 0
    print("not done ->", reward_fn(make_obs(prompt, ""), 0,
                                   make_obs(prompt, "a wonderful"), False, None))
```

第 3 步：运行（需要联网从 HuggingFace Hub 下载 `lvwerra/distilbert-imdb`，约 260MB；首次运行较慢属正常）：

```bash
python test_my_reward.py
```

第 4 步：把两句话的取舍写进笔记（提示见下面「需要观察的现象」第 3 条）。

**需要观察的现象**：

1. 同一 prompt 下，积极候选（"a wonderful experience."）的分数应明显高于消极候选（"a complete waste of time."）；具体数值**待本地验证**。
2. `done=False` 的调用恒返回 `0`，与内置稀疏奖励行为一致。
3. 把 `include_prompt_for_eval` 改为 `False` 再跑一遍，比较两种口径下消极候选的分数变化——prompt 本身（"The movie was really"）不带明显情感，但对更长的 prompt 差异会更明显。

**预期结果**：

- 积极候选得分接近 1、消极候选接近 0（该分类器 label 1 为积极类；具体分值**待本地验证**）。
- 本实践只验证打分逻辑，未经过真实训练；接入训练闭环的完整实验放在第 5 节综合实践。

#### 4.1.5 小练习与答案

**练习 1**：注册表里 `learned_reward` 指向批式版而非单样本版，除了吞吐还有什么原因？单样本版还有存在的价值吗？

**答案**：批式版与 rollout 的回填机制天然契合——`compute_batched_rewards` 本来就一次性交出整批转移，批式前向能吃满 GPU。单样本版的价值在于它是「分类器如何适配单样本契约」的最小样板：调试时逐条打分、或在自定义类中参考其拼接逻辑都更直观；同时它表明契约是鸭子类型的——不注册也能直接实例化使用。

**练习 2**：`truncation_side = "left"` 对长文本输入意味着什么？为什么这对奖励设计很重要？

**答案**：输入超长时从左侧丢弃 token，即截掉 prompt 的开头、完整保留生成部分。因为 prompt 在整个 episode 内固定不变，奖励应反映模型「生成」的质量；若从右侧截断，被截掉的恰恰是模型刚生成的内容，奖励信号就失真了。

**练习 3**：如果把 IMDB 配置中的 `include_prompt_for_eval` 改为 `False`，训练会发生什么副作用？

**答案**：奖励只对生成部分打分，信号更「纯净」，但也与监控指标脱节——评估侧 `LearnedRewardMetric` 的同名参数默认仍为 `True`（[rl4lms/envs/text_generation/metric.py:L50](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L50)，IMDB 配置的 metrics args 未覆盖它），训练曲线与验证曲线口径不一致，ep_rew 的上升不再能直接与 val 指标对齐。这正是本讲实践要求你写两句话取舍的核心：拼 prompt 语境完整、与评估口径一致，但奖励可能被 prompt 的既有情感主导（模型只需顺着情绪续写即可得分）；不拼 prompt 信号纯净但语境不足、口径分裂。

### 4.2 偏好奖励模型：CommonGenPrefRM

#### 4.2.1 概念说明

4.1 的分类器奖励仍是「在标准分类数据上训练的小模型」。CommonGen 任务走得更远一步：作者**用众包收集了人类偏好标注**，在 T5-11B 上训练了一个偏好模型（preference model），让它给句子打「P(好)」分。

- 数据格式见文件头注释 [rl4lms/envs/text_generation/preference_reward.py:L1-L11](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/preference_reward.py#L1-L11)：每条是 `{"input": <一句话>, "target": "good"/"bad"}`——人类只做二值判断，不写标准答案。这正是 RLHF「奖励模型从偏好数据学习」思想的雏形。
- 打分方式很巧妙：偏好模型本身是个 **T5-11B 序列到序列模型**，不是分类头结构。打分时把句子喂给编码器，然后只看解码器第一步输出中 `good` 与 `bad` 两个词元的 logits，做二元 softmax得到 \( P(\text{good}) \)。也就是说，**把「生成模型」当成「分类器」用**。

`CommonGenPrefRM` 则在偏好分之上组合了两个自动信号，构成「混合奖励」：

| 成分 | 来源 | 控制参数 | 作用 |
| --- | --- | --- | --- |
| 偏好分 \( P(\text{good}) \) | T5-11B 偏好模型 | `model_type` | 主信号，人类偏好的代理 |
| METEOR 分 | 与参考文本比对 | `meteor_coeff` | 自动补充的词汇重叠信号 |
| 概念缺失惩罚 | 检查 prompt 中的概念是否出现在生成里 | `concept_penalty_coeff` | 防止漏掉必用概念 |

至此可以把本讲四类「数据驱动」的奖励放在一起对比：

| 类 | 注册 id | 底层模型 | 打分方式 | 打分是否含 prompt | 批式 |
| --- | --- | --- | --- | --- | --- |
| `LearnedRewardFunction` | （未注册） | 分类器 | \(\mathrm{softmax}(\mathbf{z})[k]\) | 可选（默认含） | 否 |
| `LearnedBatchedRewardFunction` | `learned_reward` | 分类器 | 同上 | 可选（默认含） | 是 |
| `IntentAccuracy` | `intent_accuracy` | 意图分类器 | 判对 1 / 判错 0，+ METEOR 塑形 | 只取最后一句 | 是 |
| `CommonGenPrefRM` | `common_gen_preference_model` | T5-11B 偏好模型 | 二元 softmax 的 \( P(\text{good}) \) | 不含（只喂生成句） | 是 |

#### 4.2.2 核心流程

**偏好模型打分（`get_scores`）**：

```
输入: 一批句子（CommonGen 的一条"生成"本身就是一个完整句子）
1. 每句配一个 dummy label "x"，构造 seq2seq 批
2. model(input_ids=句子, labels=dummy) → logits
3. 取解码第一步 logits[:, 0] 上的两个词元: good_idx, bad_idx
4. P(good) = exp(z_good) / (exp(z_good) + exp(z_bad))
输出: 每句一个 (0,1) 分数
```

写成公式（等价于只在 good/bad 两个词元上做 Bradley-Terry 式归一化）：

\[ P(\text{good} \mid s) = \frac{\exp(z_{\text{good}})}{\exp(z_{\text{good}}) + \exp(z_{\text{bad}})} \]

**CommonGenPrefRM 的组合奖励**（对第 \(i\) 个 done 的 episode）：

\[ r_i = \lambda_m \cdot \text{METEOR}(g_i, R_i) + \frac{P_{\text{pref}}(g_i)}{1 + \lambda_c \cdot |C_i^{\text{miss}}|} \]

其中 \( g_i \) 是生成文本，\( R_i \) 是参考文本列表，\( |C_i^{\text{miss}}| \) 是 prompt 给定概念中未出现在生成里的个数，\( \lambda_m \)、\( \lambda_c \) 分别是 `meteor_coeff` 与 `concept_penalty_coeff`。概念缺失用「分母 +1」而非减法：缺得越多折扣越大，且偏好分始终非负，奖励整体不会被打成负数。

**整体调用链**：`compute_batched_rewards`（rollout 末尾）→ `CommonGenPrefRM.__call__` → 过滤 done → 逐条算缺失概念与 METEOR → 批量调 `get_scores` → 组合回填。

#### 4.2.3 源码精读

**① 权重下载与模型加载**

[rl4lms/envs/text_generation/preference_reward.py:L27-L29](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/preference_reward.py#L27-L29) 登记了唯一的权重地址：AI2 公开存储上的 `t5-11b~commongen_prefs.pt`。[L32-L73](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/preference_reward.py#L32-L73) 的 `get_model` 首次调用时把权重下载并缓存到 `scripts/reward-modeling/common_gen_preference/` 目录，用 `torch.load` 读取 state dict，装进 `AutoModelForSeq2SeqLM.from_pretrained("t5-11b")`（L61-L68 中因 deepspeed 训练痕迹需要 `resize_token_embeddings` 对齐词表），随后 `eval()` 并全局单例缓存（模块级 `_model`，L25）——第二次调用不再重复加载。

**② 用 seq2seq 模型当分类器**

[rl4lms/envs/text_generation/preference_reward.py:L104-L152](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/preference_reward.py#L104-L152) 是核心打分函数 `get_scores`：

- [L90-L101](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/preference_reward.py#L90-L101) 定义的 `T5Dataset` 把每句配上 dummy label `"x"`（注释明言 "dummy labels for inference"）——labels 只是为了驱动 seq2seq 前向产生 logits，本身不参与打分；
- [L131](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/preference_reward.py#L131) 取 `"good"` 与 `"bad"` 首词元 id；[L144-L151](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/preference_reward.py#L144-L151) 取 `logits[:, 0, good_idx]` 与 `logits[:, 0, bad_idx]`（解码第一步对两个标签词元的原始 logits），按上式做二元 softmax 得到 \( P(\text{good}) \)。

直觉解释：T5 解码器读完整句后的**第一个预测词元**，若训练数据让好句子倾向先吐出 `good`、坏句子倾向先吐出 `bad`，那这两个词元的相对概率就是偏好分数。

**③ CommonGenPrefRM 的三个组件**

[rl4lms/envs/text_generation/preference_reward.py:L189-L204](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/preference_reward.py#L189-L204) 是构造函数：接收 `model_type`、`device`、`batch_size` 与两个缺省为 0.0 的系数，并内置一个 `MeteorMetric`（L204）。

- [L206-L212](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/preference_reward.py#L206-L212) `_get_missing_concepts`：对 `meta_info["concepts"]` 里的每个概念做大小写不敏感的子串匹配，返回缺失清单。这个 `concepts` 字段由 CommonGen 数据池写入样本 `meta_data`（[rl4lms/data_pools/custom_text_generation_pools.py:L137-L139](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/custom_text_generation_pools.py#L137-L139)）——注意这是**数据池与奖励之间的隐式契约**（承接 u2-l1 的结论）。
- [L214-L216](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/preference_reward.py#L214-L216) `_get_meteor_scores`：单元素批调用 METEOR 取语料级分数。
- [L218-L261](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/preference_reward.py#L218-L261) `__call__`：先建全 0 奖励数组并收集 done 位置（L227-L249，同时顺带算好缺失概念数与 METEOR）；然后 [L252-L254](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/preference_reward.py#L252-L254) **只把 done 的生成文本**送 `get_scores`（偏好模型只吃生成句，不含 prompt——CommonGen 的生成本身就是完整句子）；最后 [L257-L260](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/preference_reward.py#L257-L260) 按组合公式把 METEOR 加权项与「偏好分 ÷ (1 + 系数×缺失数)」写回 done 位置，`tolist()` 返回。

**④ 配置与注册**

[rl4lms/envs/text_generation/registry.py:L135](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L135) 把它注册为 `common_gen_preference_model`；实战配置 [scripts/training/task_configs/common_gen/t5_ppo_on_supervised.yml:L7-L12](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/common_gen/t5_ppo_on_supervised.yml#L7-L12) 只传了 `device: "cpu"`、`batch_size: 5`、`model_type: "11b"`——**两个系数没传，取缺省 0.0**，代入公式后 METEOR 项为 0、分母为 1，实际奖励退化为纯偏好分 \( P_{\text{pref}} \)。若想启用混合信号，在 args 里显式加 `meteor_coeff`、`concept_penalty_coeff` 即可。

**⑤ 进程内的热身演示**

[rl4lms/envs/text_generation/preference_reward.py:L264-L301](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/preference_reward.py#L264-L301) 的 `__main__` 连续对同样三条句子调用两次 `CommonGenPrefRM` 并计时——第一次触发 11B 权重加载，第二次显著更快，直观展示全局单例缓存的效果。

#### 4.2.4 代码实践

**实践目标**：不动用 11B 模型，通过纸面计算与源码走查掌握组合公式与回填链路。

**操作步骤**：

1. **纸面计算**：设某 episode 结束时偏好模型给出 \( P_{\text{pref}} = 0.6 \)，METEOR = 0.5，生成漏掉了 1 个概念；取 `meteor_coeff = 0.1`、`concept_penalty_coeff = 0.5`。手工代入组合公式计算奖励。
2. **链路走查**：打开 [rl4lms/envs/text_generation/env.py:L119-L132](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L119-L132)，确认 `isinstance(self.reward_function, BatchedRewardFunction)` 为真时本步 reward 被置为 `-inf`；再打开 [rl4lms/envs/text_generation/alg_wrappers.py:L57-L84](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L57-L84)，跟踪 `compute_batched_rewards` 如何把五个等长列表传给奖励函数（L79）并把结果写入 `transition.task_reward`（L84）；最后确认它的调用时机在 rollout 采集完成之后（[rl4lms/envs/text_generation/alg_wrappers.py:L295](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L295)）。
3. **（可选，资源充足时）实跑验证**：运行 `python rl4lms/envs/text_generation/preference_reward.py`。需要下载约数十 GB 的 T5-11B 权重与偏好模型 checkpoint，并建议有大内存或多 GPU 环境。

**需要观察的现象**：

1. 纸面计算的奖励数值（见「预期结果」）。
2. 链路走查中应确认：`CommonGenPrefRM` 只对 `done=True` 的转移打分；非 done 位置在 `rewards` 数组中保持 0。
3. 可选实跑时，第一轮计时应远大于第二轮；三个例句的分数与源码注释 [rl4lms/envs/text_generation/preference_reward.py:L186](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/preference_reward.py#L186) 记录的 t5-11b 参考值 `[0.7317, 0.5395, 0.2287]` 同序（语序正确的句子得分最高）。

**预期结果**：

1. 纸面计算：\( r = 0.1 \times 0.5 + \frac{0.6}{1 + 0.5 \times 1} = 0.05 + 0.4 = 0.45 \)。
2. 若两个系数取配置缺省的 0.0，则 \( r = 0 + \frac{0.6}{1} = 0.6 \)——这正是 `t5_ppo_on_supervised.yml` 实际使用的纯偏好分模式。
3. 可选实跑的输出**待本地验证**（依赖资源）；本机无法验证时，以源码注释的参考分数作为核对基准即可。

#### 4.2.5 小练习与答案

**练习 1**：偏好模型为什么只在 good/bad 两个词元上做 softmax，而不是全词表 softmax？

**答案**：打分只需要 good 与 bad 的相对强弱；限制在两个词元内做归一化，既把分数稳定映射到 \((0,1)\)，又不让词表中其他词元分走概率质量，保证「好句子分数严格更高」的比较语义。全词表 softmax 的绝对值受整个分布影响，两两比较时不如二元归一化直接。

**练习 2**：`t5_ppo_on_supervised.yml` 没有传 `meteor_coeff` 和 `concept_penalty_coeff`，实际奖励是什么？

**答案**：两者取构造函数缺省值 0.0，METEOR 加权项为 0，惩罚分母为 1，奖励退化为纯偏好分 \( P_{\text{pref}}(g) \)。仓库默认配置选择「单一强信号」，把组合的开关留给使用者。

**练习 3**：概念缺失惩罚为什么设计成「偏好分除以 \( 1 + \lambda_c \cdot |C^{miss}| \)」而不是直接减去一个罚分？

**答案**：除法形式下偏好分始终非负、且缺失越多折扣越大（如 \(\lambda_c = 2\)、缺 1 个概念时，偏好分被缩减为原来的 \(\frac{1}{3}\)），奖励量纲稳定；减法可能把奖励打成负数，且罚分随缺失数无上界增长、奖励无下界，与 PPO 的优势归一化、KL 奖励叠加（第 5 单元会讲 \( r_{total} = r_{task} - \alpha \cdot KL \)）配合时更难控制尺度。

### 4.3 意图分类器：从 DailyDialog 到奖励的完整数据管线

#### 4.3.1 概念说明

4.1 的 `lvwerra/distilbert-imdb` 与 4.2 的 T5-11B 偏好模型都是「别人训好的现成模型」。本模块回答一个更根本的问题：**这些打分模型自己是怎么训练出来的？** 仓库给出的完整案例是 daily_dialog 对话任务的意图分类器——从数据到奖励形成一条闭环小流水线：

```
DailyDialog 数据集（HF datasets）
    → DailyDialog 数据池（u2-l1 的 TextGenPool 子类，带 intent 标注的 meta_data）
    → scripts/reward-modeling/train_intent_classifier.py（HF Trainer 微调 RoBERTa）
    → 上传 HuggingFace Hub（作者已上传，推理侧硬编码加载）
    → IntentAccuracyDailyDialog 指标 + IntentAccuracy 奖励（reward.py）
    → dialog/gpt2_ppo.yml 等配置装配使用
```

一个必须先澄清的命名细节：DailyDialog 数据集本身有三个逐句标注字段——`dialog`（句子）、`emotion`（情绪）、`act`（对话行为，1~4 四类）。而数据池 [rl4lms/data_pools/custom_text_generation_pools.py:L563-L576](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/custom_text_generation_pools.py#L563-L576) 在遍历时把 `item["act"]` 存进了 `meta_data["intent"]` 键。**仓库里说的「意图」就是数据集的 `act` 字段**，共 4 类，这也是分类器 `num_labels=4` 的由来。

#### 4.3.2 核心流程

训练侧（`train_intent_classifier.py`）：

```
1. DailyDialog.prepare("train"/"val", context_size=1) 取两个 split
2. 每个样本: prompt 按 <EOU> 切开取最后一句，输入 = 最后一句 + <EOU> + 参考回复
   标签 = meta_data["intent"][0] - 1   （1 基转 0 基）
3. cardiffnlp/twitter-roberta-base-emotion 重置为 num_labels=4
4. HF Trainer: 10 epochs, bs 8, lr 1e-6, 每 100 步存档/评估
```

推理侧（`IntentAccuracyDailyDialog` 指标，metric.py）：

```
1. 输入构造与训练侧同构: prompt 最后一句 + 生成文本
2. 目标意图 = meta_info["intent"][0] - 1
3. argmax(logits) == 目标 → 该样本得 1，否则 0
4. 返回 (句子级 0/1 列表, 语料级均值)
```

奖励侧（`IntentAccuracy`，reward.py）——把上表 0/1 信号与 METEOR 塑形组合：

\[ r_i = \underbrace{\lambda_a \cdot \text{METEOR}(g_i, R_i)}_{\text{平滑塑形分}} + \underbrace{\lambda_i \cdot \mathbb{1}[\text{意图判对}]}_{\text{稀疏主信号}} \]

其中 \(\lambda_i\)、\(\lambda_a\) 分别是 `intent_coeff`、`auto_coeff`。

#### 4.3.3 源码精读

**① 训练数据构造**

[scripts/reward-modeling/train_intent_classifier.py:L8-L33](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/reward-modeling/train_intent_classifier.py#L8-L33) 的 `get_dataset` 把数据池转成 `(text, label)`：

- [L14-L19](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/reward-modeling/train_intent_classifier.py#L14-L19)：prompt 按 `DailyDialog.EOU_TOKEN`（即 `"<EOU>"`，定义在 [rl4lms/data_pools/custom_text_generation_pools.py:L554](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/custom_text_generation_pools.py#L554)）切开，取**最后一句**，与参考回复（`sample.references[0]`，数据池里它本身就是「回复 + `<EOU>`」）拼成分类器输入——只喂「上一句 + 这一句」，不喂全部历史；
- [L22](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/reward-modeling/train_intent_classifier.py#L22)：`labels.append(sample.meta_data[label][0]-1)`——`act` 标注是 1~4，减 1 转成模型需要的 0~3。这两处 `-1`（训练侧与推理侧各一处）是贯穿整条管线的关键换算。

**② 模型与训练配置**

[scripts/reward-modeling/train_intent_classifier.py:L45-L54](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/reward-modeling/train_intent_classifier.py#L45-L54)：分别 prepare train/val 两个数据池；基模型选 `cardiffnlp/twitter-roberta-base-emotion` 并以 `num_labels=4` 重建分类头。[L56-L67](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/reward-modeling/train_intent_classifier.py#L56-L67) 是常规的 tokenize 与 accuracy 评估函数。[L69-L92](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/reward-modeling/train_intent_classifier.py#L69-L92)：10 个 epoch、batch 8、恒定学习率 1e-6、每 100 步存档评估（`save_total_limit=1`），最后 `trainer.train(resume_from_checkpoint=True)`（L92，若 output_dir 已有 checkpoint 会自动续训）。注意 [L71](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/reward-modeling/train_intent_classifier.py#L71) 的 `push_to_hub=True` 被注释掉了——**仓库没有提供自动上传的代码**；推理侧加载的是作者已上传到 Hub 的 `rajkumarrrk/roberta-daily-dialog-intent-classifier`（[rl4lms/envs/text_generation/metric.py:L666-L671](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L666-L671)），训练脚本的作用是公开这条流水线的做法。

**③ 评估脚本**

[scripts/reward-modeling/evaluate_intent_classifier.py:L46-L74](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/reward-modeling/evaluate_intent_classifier.py#L46-L74)：直接从 Hub 加载成品模型，在 val split 上分批推理（bs 10），最后用 `classification_report` 打出逐类精确率/召回率/F1。它的 `get_dataset`（[L19-L44](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/reward-modeling/evaluate_intent_classifier.py#L19-L44)）与训练脚本逐字同构，保证评估与训练的输入分布一致。

**④ 推理侧指标：IntentAccuracyDailyDialog**

[rl4lms/envs/text_generation/metric.py:L663-L719](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L663-L719)：

- [L685-L690](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L685-L690) `get_input_for_classifier`：取 prompt 最后一句 + 生成文本——与训练侧的输入构造严格同构（这正是奖励模型泛化的前提：**推理输入必须落在训练分布上**）；
- [L699](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L699) `target_intents = [info["intent"][0] - 1 ...]`：与训练侧对称的 `-1` 换算；
- [L706-L718](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L706-L718)：argmax 与目标比对，返回 `(句子级 0/1 列表, 语料级准确率)`——u3-l3 讲过的标准二元组结构。

一个值得记录的坑：[L672-L674](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L672-L674) 先写了 `self._device = "cuda" if torch.cuda.is_available() else "cpu"`，紧接着一行 `self._device = f"cuda:{torch.cuda.device_count() - 1}"` **无条件覆盖**了它。在没有 GPU 的机器上 `device_count()` 为 0，得到 `"cuda:-1"`，`.to()` 时会直接报错——纯 CPU 环境下 `intent_accuracy` 奖励/指标无法初始化，跑 dialog 配置前需要留意（也可自行在本地补丁为条件赋值，但注意不要提交对源码的改动）。

**⑤ 奖励侧：IntentAccuracy**

[rl4lms/envs/text_generation/reward.py:L608-L659](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L608-L659) 的 `IntentAccuracy` 继承 `BatchedRewardFunction`，`__init__`（L609-L617）接收 `shape`（默认 True）、`intent_coeff`、`auto_coeff`，并惰性初始化指标（`self._metric` 初始为 `None`，首次 `__call__` 才实例化，L628-L629——把下载模型的开销推迟到第一次真正打分）。`__call__` 的组合逻辑：

- [L632-L653](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L632-L653)：遍历收集 done 位置；对每个 done 样本调 `MeteorMetric.compute` 取语料级 METEOR，乘 `auto_coeff` 写入该位置——注意这里 METEOR 是在循环内**对「目前已收集的 done 列表」**计算的，因此先结束的 episode 与后结束的拿到的塑形分略有不同（一个实现上的小瑕疵，读代码时不必误以为是自己看错了）；
- [L655-L658](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L655-L658)：对完整的 done 列表调用意图分类器取 0/1 分数，乘 `intent_coeff` 叠加回填。

**⑥ 配置**

[scripts/training/task_configs/dialog/gpt2_ppo.yml:L7-L11](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/dialog/gpt2_ppo.yml#L7-L11)：`intent_coeff: 0.75`、`auto_coeff: 0.25`——稀疏的意图 0/1 信号占主导，平滑的 METEOR 作辅助。同一指标 id 也出现在评估配置中（[L56](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/dialog/gpt2_ppo.yml#L56)），训练与监控共用一个裁判，与 4.1 中 IMDB 的做法一致。

#### 4.3.4 代码实践

**实践目标**：走查「标注 → 分类器训练 → 奖励/指标」的数据管线，验证训练侧与推理侧的输入构造严格同构，并理解两处 `-1` 换算。

**操作步骤**：

1. **对照阅读**：并排打开 [scripts/reward-modeling/train_intent_classifier.py:L14-L22](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/reward-modeling/train_intent_classifier.py#L14-L22)（训练侧输入：`最后一句 + <EOU> + 参考`，标签 `-1`）与 [rl4lms/envs/text_generation/metric.py:L685-L699](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L685-L699)（推理侧输入：`最后一句 + 生成`，目标 `-1`），写出两者拼接方式的异同并解释为什么必须同构。
2. **数据抽样观察**：在 Python 里运行（需联网下载 `daily_dialog` 数据集，**待本地验证**）：

```bash
python -c "
from rl4lms.data_pools.custom_text_generation_pools import DailyDialog
dp = DailyDialog.prepare('val', context_size=5)
sample, w = dp[0]
print('prompt:', sample.prompt_or_input_text)
print('reference:', sample.references[0])
print('meta_data:', sample.meta_data)
"
```

3. **（可选）实跑评估脚本**：`python scripts/reward-modeling/evaluate_intent_classifier.py`，观察逐类 precision/recall/F1（需联网下载 Hub 模型与数据集；分类器 4 类对应 act 的 1~4，**待本地验证**）。
4. **（可选）实跑训练脚本**：`python scripts/reward-modeling/train_intent_classifier.py`。注意默认配置对全量 DailyDialog 训练 10 个 epoch，建议先有 GPU 再尝试；CPU 上跑通小样本版本需要自行缩减数据（属改造练习，不在本讲范围内）。

**需要观察的现象**：

1. prompt 是形如 `句A <EOU> 句B <EOU>` 的多轮拼接（取决于 `context_size`），而分类器输入只取其中**最后一句**——多轮历史对分类器是裁剪掉的。
2. `meta_data` 中 `intent` 字段的取值范围是 1~4 的整数。
3. （可选实跑）`classification_report` 的输出与宏平均 F1。

**预期结果**：

1. 步骤 1 的结论：训练侧拼「上一句 + 正确回复」，推理/奖励侧拼「上一句 + 模型生成」——分布同构（都是「一句对话后跟一句应答」），只是第二句的来源不同；这正是分类器在生成文本上仍然可靠的前提。
2. 步骤 2、3 的具体输出**待本地验证**；若 `daily_dialog` 数据集在 HF Hub 上的版本或地址变化，下载可能失败，届时以错误信息为准。

#### 4.3.5 小练习与答案

**练习 1**：为什么分类器输入只取「最后一句 + 回复」，而不是把全部对话历史喂给分类器？

**答案**：一是任务假设——对话行为主要取决于紧邻的上一句；二是更根本的原因是**分布一致性**：分类器在什么输入上训练，就必须在什么输入上被奖励函数调用。两侧代码（`get_dataset` 与 `get_input_for_classifier`）刻意保持同构，如果奖励侧喂全历史而训练侧只喂两句，分类器会遇到没见过的输入格式，打分就不可信了。

**练习 2**：管线里两处 `-1` 各自的用途是什么？漏掉会怎样？

**答案**：DailyDialog 的 `act` 标注是 1~4 的 1 基整数，模型分类头需要 0~3 的标签。训练侧 `meta_data[label][0]-1`（train 脚本 L22）把标注转成训练目标；推理侧 `info["intent"][0] - 1`（metric.py L699）把同样规则应用到评估目标上。若漏掉任何一处，`pred_labels`（0~3）与目标（1~4）将永远错位 1，准确率会跌到接近 0——这是把外部数据集接进学习型奖励时最常见的 off-by-one 事故。

**练习 3**：`IntentAccuracy` 奖励为什么在 0/1 意图信号之外还要默认叠加一个 METEOR 分？

**答案**：0/1 信号本身是极稀疏的——判错得 0、判对得 1，episode 之间几乎没有梯度过渡，策略很难从中获得「差一点对了」的中间信号。METEOR 与参考回复比对，提供 0~1 之间平滑的词汇重叠分，充当 u3-l1 讲过的塑形（shaping）角色；两个系数（配置中 0.75/0.25）控制主信号与塑形信号的配比，让训练既朝意图正确收敛，又不至于在两档之间无路可走。

## 5. 综合实践

**任务**：把 4.1 中你实现并注册的 `my_sentiment_reward` 接进真实的训练闭环——不改动任何源码，让标准 YAML 装配流程直接用上你的自定义奖励。

**背景**：入口脚本 [scripts/training/train_text_generation.py:L37-L54](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py#L37-L54) 只做「读 YAML → 建 Tracker → 建 Trainer」，它**不会 import 你的模块**。而 `build_reward_fn`（[rl4lms/envs/text_generation/training_utils.py:L46-L49](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L46-L49)）在 `OnPolicyTrainer._setup()` 里按 id 查注册表——注册必须发生在 Trainer 构造**之前**。因此需要一个先 `import my_rewards` 再构造 Trainer 的驱动脚本。

**操作步骤**：

第 1 步：仿照 `dialog/gpt2_ppo.yml` 裁剪一份迷你配置 `my_sentiment_ppo.yml`（**示例配置**，参数刻意调小以便 CPU/小显存可跑；`dummy_pool` 的 `prepare` 签名见 [rl4lms/envs/text_generation/test_datapool.py:L4-L12](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_datapool.py#L4-L12)，只需 `prompt` 一个实质参数）：

```yaml
tokenizer:
  model_name: gpt2
  padding_side: left
  truncation_side: left
  pad_token_as_eos_token: True

reward_fn:
  id: my_sentiment_reward
  args:
    model_name: lvwerra/distilbert-imdb
    label_ix: 1
    include_prompt_for_eval: True

datapool:
  id: dummy_pool
  args:
    prompt: "The movie was really"

env:
  n_envs: 2
  args:
    max_prompt_length: 8
    max_episode_length: 8
    terminate_on_eos: True

alg:
  id: ppo
  args:
    n_steps: 32
    batch_size: 16
    verbose: 1
    learning_rate: 0.000002
    n_epochs: 5
  kl_div:
    coeff: 0.1
    target_kl: 0.5
  policy:
    id: causal_lm_actor_critic_policy
    args:
      model_name: gpt2
      generation_kwargs:
        do_sample: True
        top_k: 20
        min_length: 2
        max_new_tokens: 8

train_evaluation:
  eval_batch_size: 4
  n_iters: 2
  eval_every: 2
  save_every: 2
  metrics: []
  generation_kwargs:
    do_sample: True
    top_k: 20
    min_length: 2
    max_new_tokens: 8
```

说明：`max_new_tokens` 与 `max_episode_length` 对齐为 8（承接 u1-l3 的关键纪律）；`metrics: []` 是合法的——`evaluate_on_samples` 对指标列表做的是 `if metrics is not None` 判断加循环（[rl4lms/envs/text_generation/evaluation_utils.py:L52-L66](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/evaluation_utils.py#L52-L66)），空列表只意味着不计算任何指标；dummy_pool 的参考文本为空，也解释了为什么不能配 ROUGE/METEOR 这类需要参考的指标。

第 2 步：写驱动脚本 `run_my_reward.py`（**示例代码**，逻辑与入口脚本一致，仅多一行 `import my_rewards`）：

```python
import yaml
import my_rewards   # 关键：先注册，后装配（触发 RewardFunctionRegistry.add）
from rl4lms.envs.text_generation.logging_utils import Tracker
from rl4lms.envs.text_generation.training_utils import OnPolicyTrainer

with open("my_sentiment_ppo.yml", "r") as fp:
    config = yaml.safe_load(fp)

tracker = Tracker("./my_results", config, "my_project", "my_exp", None, False)
trainer = OnPolicyTrainer(
    tokenizer_config=config["tokenizer"],
    datapool_config=config["datapool"],
    reward_config=config["reward_fn"],
    env_config=config["env"],
    on_policy_alg_config=config["alg"],
    train_eval_config=config["train_evaluation"],
    tracker=tracker,
)
trainer.train_and_eval()
```

（`OnPolicyTrainer` 的形参名与入口脚本的调用一字不差，见 [scripts/training/train_text_generation.py:L46-L54](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py#L46-L54)；构造函数内部立即执行 `_setup()`（[rl4lms/envs/text_generation/training_utils.py:L131-L149](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L131-L149)），所以 import 顺序不能颠倒。）

第 3 步：运行 `python run_my_reward.py`，然后打开 `./my_results/my_project/my_exp/` 下的结果目录，查看 `rollout_info.jsonl` 中 `ep_rew` 字段随迭代的变化。

**验收标准**：

1. 训练能完整跑完 2 个迭代，不出现 `KeyError: 'my_sentiment_reward'`（若出现，说明 `import my_rewards` 没有发生在 Trainer 构造之前）。
2. `ep_rew` 大概率**为 0 或接近 0**——这不是失败：GPT-2 在 8 个 token 内很难生成带情感的完整句子，且 `pad_token_as_eos_token: True` 下 EOS 频繁提前终止。把 `max_episode_length`/`max_new_tokens` 提到 16 再试，观察 `ep_rew` 是否开始大于 0。
3. 全程未改动 `rl4lms/` 下的任何源码——这就是「注册表 + Registry.add」扩展方式的意义（为 u6-l2 系统化学习七大注册表埋下伏笔）。

**注意**：本实践涉及真实训练，运行耗时与是否成功受机器与网络影响，所有运行结论**待本地验证**；若要快速验证装配链而不训练，可把 `train_and_eval()` 前的构造部分单独运行并打印 `trainer` 各组件的类型。

## 6. 本讲小结

- **升级路径**：规则奖励 → 指标奖励 → 学习型奖励 → 偏好奖励模型。当目标写不出公式时，就训练一个模型来打分——RL4LMs 把这一步完全做进了标准奖励契约，`LearnedBatchedRewardFunction`（注册 id `learned_reward`）用一个 HF 分类器的 `softmax(logits)[label_ix]` 当奖励；**注意单样本版 `LearnedRewardFunction` 被 import 但从未注册**，YAML 里的 `learned_reward` 永远是批式版。
- **两个关键开关**：`label_ix` 决定取哪个类别的概率；`include_prompt_for_eval` 决定打分输入是否拼上 prompt（配合 `truncation_side="left"` 保证截断时保住生成部分）。取舍的核心是「语境完整性 vs 奖励信号纯度」，且要兼顾评估指标口径。
- **偏好奖励**：`CommonGenPrefRM`（注册 id `common_gen_preference_model`）把 T5-11B 偏好模型的 \( P(\text{good}) \)（good/bad 两词元上的二元 softmax）、METEOR 与概念缺失惩罚组合为 \( r = \lambda_m \cdot \text{METEOR} + P_{\text{pref}} / (1 + \lambda_c \cdot |\text{缺失概念}|) \)；仓库默认配置两个系数取 0，实际是纯偏好分模式。
- **完整数据管线**：意图分类器演示了「数据池标注 → HF Trainer 训练 → Hub checkpoint → 奖励与指标」的闭环；训练侧与推理侧的输入构造必须严格同构（最后一句 + 应答），1 基到 0 基的 `-1` 换算贯穿两侧，`IntentAccuracy` 奖励 = 0.75×意图判对 + 0.25×METEOR 塑形。
- **通用纪律**：所有学习型/偏好型奖励都是稀疏批式奖励——`done=False` 恒为 0，经 `-inf` 占位与 `compute_batched_rewards` 回填进 rollout buffer；只对 done 位置打分、其余位置保持 0。

## 7. 下一步学习建议

1. **本单元收官**：u3 的四讲（契约、指标奖励、评估管线、学习型奖励）已覆盖奖励侧全貌。建议回头把 `RewardFunctionRegistry._registry`（[rl4lms/envs/text_generation/registry.py:L115-L136](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L115-L136)）里的每个 id 按「规则 / 指标 / 学习型 / 偏好」分类列表——这是检验你是否真正消化 u3 的最好测试。
2. **下一单元预告（u4）**：奖励解决「打分」，接下来的问题是「谁在被训练」。第 4 单元精读 LM actor-critic 策略（`base_policy.py` 的抽象契约、causal 与 seq2seq 两族实现），届时你会看到 `policy.generate` 如何产出本讲奖励函数消费的 `context_text`。
3. **进阶延伸**：本讲的偏好模型是 RLHF 奖励模型的直系前身——T5-11B 用 good/bad 二元比较打分，正对应 InstructGPT 中「pairwise preference → Bradley-Terry 奖励模型」的思想。第 7 单元的 u7-l5 会回到这条线，串起众包模板（likert/pairwise 标注）到奖励建模的完整路径；届时可对照阅读 `trlx`、`trl` 等库中的 RewardTrainer 实现，体会「训练 RM」这件事从脚本到框架的演进。
4. **如果对本讲实践意犹未尽**：试着把 4.2 的组合公式实现为一个不依赖 11B 模型的 `MockCommonGenPrefRM`（用 `lvwerra/distilbert-imdb` 冒充偏好分），注册后在 dummy_pool 上跑通「METEOR + 偏好分 ÷ 概念惩罚」的完整组合逻辑——注意 dummy_pool 没有参考文本与概念元数据，你需要手工构造这两个输入，这恰好会加深你对「数据池与奖励之间的隐式契约」的理解。
