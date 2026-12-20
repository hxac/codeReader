# 用 NLG 指标当奖励：从 ROUGE 到 BERTScore

## 1. 本讲目标

学完本讲，你应该能够：

1. 说出 RL4LMs 把 NLG 指标包装成奖励函数的「通用套路」，并能独立实现一个新的指标奖励（如包装 `SacreBLEUMetric`）；
2. 理解奖励塑形（reward shaping）如何与主奖励组合、它为什么复用同一个奖励契约，以及它与数据池 prompt 模板之间的隐式契约；
3. 解释 `BatchedRewardFunction` 批式奖励的动机、`TextGenEnv.step` 中 `-inf` 占位的原理，以及 rollout 阶段 `compute_batched_rewards` 统一回填的完整数据流。

## 2. 前置知识

本讲建立在 u3-l1（奖励函数契约）和 u2-l3（Observation 数据结构）之上，另外需要补充几个 NLG 评估领域的名词。

**NLG 指标是什么。** NLG（Natural Language Generation，自然语言生成）指标用来给一段「生成的文本」对照「参考文本」打分。常见的有：

- **ROUGE**：以 n-gram 重叠与最长公共子序列衡量生成文本「覆盖」了参考文本多少，常用于摘要；
- **BLEU / sacreBLEU**：以 n-gram 精确率衡量生成文本有多少出现在参考里，常用于翻译；
- **METEOR**：考虑词形变化与同义词的对齐式指标；
- **BERTScore / BLEURT**：用预训练语言模型算语义相似度，BLEURT 的分数可以为负；
- **PARENT / TER / chrF / SPICE / CIDEr**：分别面向表到文本、编辑距离、字符级 n-gram、语义命题、语料级 TF-IDF 的指标。

**句子级分数 vs 语料级分数。** 一次只给一条生成打分的叫句子级（individual）分数；把一批生成放在一起算出的汇总值（通常是均值）叫语料级（corpus-level）分数。本讲会反复遇到 `(individual_scores, corpus_level_score)` 这样的二元组。

**包装器模式。** 一个类内部持有另一个对象、把调用转发给它并在前后做少量加工，这叫包装器（wrapper）。RL4LMs 的「指标奖励」正是：奖励类包着一个指标对象，在 `done` 时调用它取分。

**`load_metric` 小知识。** 本仓库锁定 `datasets==2.5.1`（见 [requirements.txt:L5](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/requirements.txt#L5)），`load_metric("rouge")` 这类调用是 datasets 2.x 的旧版指标 API：它会从 HuggingFace Hub 拉取指标脚本，**首次调用需要联网**。这在跑本讲的实践时要注意。

**回顾两个关键词。** 在 u2-l3 中我们知道：`Observation.context_text` 是当前已生成的文本（即 `info["output"]`），`Observation.target_or_reference_texts` 是本样本的参考文本列表。本讲的所有指标奖励，输入都是从这两个字段取的。

## 3. 本讲源码地图

| 文件 | 作用 | 本讲关注点 |
| --- | --- | --- |
| `rl4lms/envs/text_generation/reward.py` | 全部奖励函数的定义 | 十余个指标奖励类、两个塑形函数、`RewardFunction`/`BatchedRewardFunction` 基类 |
| `rl4lms/envs/text_generation/metric.py` | NLG 指标的定义 | `BaseMetric` 契约与 `(individual, corpus)` 返回结构、`SacreBLEUMetric` |
| `rl4lms/envs/text_generation/env.py` | gym 环境 | `step` 中对批式奖励的 `-inf` 占位 |
| `rl4lms/envs/text_generation/alg_wrappers.py` | 算法包装器（rollout 主链路） | `compute_batched_rewards` 的统一回填 |
| `rl4lms/envs/text_generation/registry.py` | 七大注册表 | `RewardFunctionRegistry`、`MetricRegistry` 的 id→类映射 |
| `rl4lms/envs/text_generation/training_utils.py` | 训练装配 | `build_reward_fn` 如何把 YAML 变成奖励实例 |
| `scripts/training/task_configs/common_gen/t5_ppo.yml` | CommonGen 任务的 PPO 配置 | `shaping_fn` 的真实配置示例 |

阅读建议：先读 4.1 建立「包装套路」的直觉，再读 4.2 和 4.3 看两个进阶机制，最后做综合实践。

## 4. 核心概念与源码讲解

### 4.1 指标奖励的包装套路：一个指标 → 一个奖励类

#### 4.1.1 概念说明

RL 训练只需要一个标量奖励。如果你希望模型「ROUGE 分数变高」，最直接的做法就是：把 ROUGE 分数本身当作奖励。RL4LMs 把这个想法做成了体系——`reward.py` 中有十余个奖励类，每个类内部包着一个 NLG 指标对象，在 episode 结束（`done`）时调用指标、取回分数作为奖励。

这个设计有两个动机：

1. **为什么只在 `done` 时算？** u3-l1 讲过，稀疏奖励是奖励函数自己的选择——NLG 指标对「半句话」没有意义，只有完整生成才能对照参考打分。中间步一律返回 0。
2. **为什么是「包装」而不是重写指标？** 同一套指标实现既被训练奖励使用，也被评估管线（u3-l3 的 `evaluate_on_samples`）使用。这样「训练时优化的东西」和「验证时监控选优的东西」是同一个数，不会出现「训练奖励涨了但评估指标不涨」的两套实现分歧。

#### 4.1.2 核心流程

十余个指标奖励类都遵循同一个模板，用伪代码概括：

```text
class XxxRewardFunction(RewardFunction):
    def __init__(...):
        self._metric = <BaseMetric 子类，或 load_metric("某指标")>   # 准备指标对象

    def __call__(self, prev_obs, action, next_obs, done, meta_info=None):
        if not done:
            return 0                                    # 稀疏：中间步不打分
        predicted  = [next_obs.context_text]            # 单条生成 → 包成单元素批
        references = [next_obs.target_or_reference_texts]
        metric_dict = self._metric.compute(None, predicted, references)
        return metric_dict["某指标"][1]                   # 取语料级；或 [0][0] 取句子级
```

两个关键细节：

- **单元素列表包装**：`BaseMetric.compute` 的契约是批式的（评估时一次喂整个 split），所以给单条样本打分时要手动包成 `[x]`。
- **取值槽 `[1]` 还是 `[0][0]`**：指标返回 `{name: (individual_scores, corpus_level_score)}`。取 `[1]`（语料级）时，由于输入只有一个元素，「语料级均值」就等于该样本自己的分数；若指标提供了句子级列表，取 `[0][0]`（第一条的句子级分数）也能得到同一个数。两种写法在单样本输入下等价。

#### 4.1.3 源码精读

**第一步：`BaseMetric` 契约。** 所有指标都实现这个接口，返回值的结构是本讲反复用到的「二元组」：

[rl4lms/envs/text_generation/metric.py:L21-L41](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L21-L41) 定义了 `compute` 的签名（`prompt_texts`、`generated_texts`、`reference_texts`、`meta_infos` 等）和返回值约定：`{metric_name: (individual_scores, corpus_level_score)}`，docstring 里还给了 `"metric_1": ([0.5, 0.5, 0.8], 0.1)` 这样的示例。

**第二步：看一个最简指标。** [rl4lms/envs/text_generation/metric.py:L107-L127](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L107-L127) 的 `MeteorMetric` 内部就是 `load_metric("meteor")`，返回 `{"lexical/meteor": (None, score)}`——句子级槽位是 `None`，只有语料级分数。

**第三步：包装套路的标准样板。** [rl4lms/envs/text_generation/reward.py:L126-L160](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L126-L160) 的 `MeteorRewardFunction` 把它包成奖励。核心就几行（`shaping_fn` 相关的留给 4.2）：

```python
# 出自 rl4lms/envs/text_generation/reward.py:L148-L152
if done:
    references = [next_observation.target_or_reference_texts]
    predicted = [next_observation.context_text]
    metric_dict = self._metric.compute(None, predicted, references)
    score = metric_dict["lexical/meteor"][1]
```

`done` 时把生成与参考各包成单元素列表，调用指标，取 `[1]`（语料级）即该样本的 METEOR 分。

**第四步：变体——绕过 metric.py 直接用 `load_metric`。** [rl4lms/envs/text_generation/reward.py:L163-L205](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L163-L205) 的 `RougeRewardFunction` 没有走 `metric.py` 的 `RougeMetric`，而是构造函数里直接 `load_metric("rouge")`。它多了一个 `use_single_ref` 分支：

```python
# 出自 rl4lms/envs/text_generation/reward.py:L188-L192
if self._use_single_ref:
    references = [next_observation.target_or_reference_texts[0]]
else:
    references = [next_observation.target_or_reference_texts]
```

单参考分支喂给 HF rouge 的是 `[第一条参考]`（字符串列表），多参考分支喂的是 `[[ref1, ref2, ...]]`（列表的列表）。取分方式是 `metric_results[self._rouge_type].mid.fmeasure`（[reward.py:L195-L198](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L195-L198)）。

所以「包装套路」有两个变体：**变体 A** 包装 `metric.py` 里的 `BaseMetric` 子类（METEOR、BERTScore、BLEU、PARENT、RougeLMax、TER、chrF）；**变体 B** 直接 `load_metric(...)`（ROUGE、sacreBLEU、BLEURT）。无论哪种，套路骨架完全一致。

**第五步：整个奖励家族总览。** 结合 [rl4lms/envs/text_generation/registry.py:L116-L136](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L116-L136) 的注册表，可以一张表看全：

| 注册表 id | 奖励类（均在 reward.py） | 底层指标来源 | 取分方式 | 备注 |
| --- | --- | --- | --- | --- |
| `meteor` | `MeteorRewardFunction` | `MeteorMetric` | `["lexical/meteor"][1]` | 支持 `shaping_fn` |
| `rouge` | `RougeRewardFunction` | `load_metric("rouge")` | `[rouge_type].mid.fmeasure` | `use_single_ref`；支持 `shaping_fn` |
| `rouge_combined` | `RougeCombined` | `load_metric("rouge")` | rouge1/2/L 的 fmeasure 均值 | 支持 `shaping_fn` |
| `bert_score` | `BERTScoreRewardFunction` | `BERTScoreMetric` | `["semantic/bert_score"][1]` | 语义相似度，需下载模型 |
| `bleu` | `BLEURewardFunction` | `BLEUMetric` | `["lexical/bleu"][1]` | 语料级 BLEU |
| `bleurt` | `BLEURTRewardFunction` | `load_metric("bleurt")` | `["scores"][0]` | 句子级，分数可为负 |
| `sacre_bleu` | `SacreBleu` | `load_metric("sacrebleu")` | `["score"] / 100` | 归一到 0~1 |
| `parent` | `PARENTRewardFunction` | `ParentToTTo` | `["table_to_text/parent_overall_f_score"][0][0]` | 依赖 `meta_info`，见下 |
| `rouge_l_max` | `RougeLMaxRewardFunction` | `RougeLMax` | `["lexical/rouge_l_max"][0][0]` | 多条参考取最大 |
| `ter` | `TER` | `TERMetric` | `1 - ["lexical/ter"][1]` | 方向反转，见下 |
| `chrf` | `chrF` | `chrFmetric` | `["lexical/chrf"][1]` | 字符级 n-gram |
| `spider` | `SpiderRewardFunction` | SPICE + CIDEr | 两者加权和 | **批式**（4.3） |
| `intent_accuracy` | `IntentAccuracy` | 意图分类器 + METEOR | intent 分 + METEOR 塑形 | **批式**（4.3），u3-l4 详讲 |
| `learned_reward` | `LearnedBatchedRewardFunction` | 分类器模型 | `softmax(logits)[label_ix]` | **批式**，u3-l4 详讲 |
| `common_gen_preference_model` | `CommonGenPrefRM` | 偏好模型 + METEOR + 惩罚 | 组合 | **批式**，u3-l4 详讲 |
| `common_gen_repeat_penalty(_batched)` | 两个塑形类 | — | 0 或 -1 | 塑形函数（4.2、4.3） |
| `increasing_numbers` / `sentences_with_dates` | `test_reward.py` 规则奖励 | — | 手写规则 | u3-l1 已精读 |

三个值得单独看的成员：

- **TER 的方向反转**：TER（Translation Edit Rate）衡量把生成改成参考需要多少次编辑，「越低越好」；而 RL 奖励需要「越高越好」，所以 [rl4lms/envs/text_generation/reward.py:L574-L580](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L574-L580) 里先取分再做 `score = 1 - score`（`TERMetric` 内部已先除以 100 归一，见 [metric.py:L632-L636](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L632-L636)）。**把指标当奖励时，分数方向和量纲必须归一到「越大越好、量级合理」**——这是自己实现时最容易忘的一步。
- **PARENTRewardFunction 不用参考文本、改用 `meta_info`**：[rl4lms/envs/text_generation/reward.py:L527-L532](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L527-L532) 给 `compute` 的参考位置传的是 `None`，真实输入是 `meta_info` 里的 `raw_table`（PARENT 是表到文本指标，拿生成与**表格**比对）。这演示了契约中 `meta_info` 参数的用途。
- **`SacreBLEUMetric`（实践任务的目标）**：[rl4lms/envs/text_generation/metric.py:L593-L614](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L593-L614) 内部 `load_metric("sacrebleu")`，把 0~100 的分数除以 100，返回 `{"lexical/sacrebleu": (None, bleu_score)}`。

**最后看装配。** YAML 的 `reward_fn` 块经 [rl4lms/envs/text_generation/training_utils.py:L46-L49](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L46-L49) 的 `build_reward_fn` 实例化：`RewardFunctionRegistry.get(config["id"], config.get("args", {}))`，即「字符串 id 查类、args 当构造参数」。注册表的 `get`/`add` 定义在 [rl4lms/envs/text_generation/registry.py:L138-L146](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L138-L146)。注意 `RewardFunctionRegistry` 与 `MetricRegistry`（[registry.py:L149-L182](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L149-L182)）是两个独立的注册表，`meteor`、`rouge_l_max`、`sacre_bleu` 等 id 在两边各有一个入口：奖励侧入口参与训练，指标侧入口只用于评估监控。

#### 4.1.4 代码实践

**实践 1：跑通 reward.py 自带的 `__main__` 演示。** `reward.py` 末尾自带一个不依赖环境的小演示（[rl4lms/envs/text_generation/reward.py:L662-L694](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L662-L694)）：手工构造一个只填了 `context_text`（生成文本）和 `target_or_reference_texts`（参考）两个有效字段的 `Observation`，然后依次调用 METEOR、chrF、ROUGE、BERTScore、BLEU、BLEURT 奖励并打印分数。

1. 实践目标：直观看到「同一句完全命中的生成，在不同指标奖励下拿到的分数」。
2. 操作步骤：
   - 确保已按 u1-l1 的方式 `pip install -e .`；
   - 建议先把演示中 `BERTScoreRewardFunction` 与 `BLEURTRewardFunction` 两行注释掉（它们要下载大模型），只留 METEOR/chrF/ROUGE 系列；
   - 在仓库根目录运行 `python -m rl4lms.envs.text_generation.reward`（首次运行会经 `load_metric` 联网拉取指标脚本）。
3. 需要观察的现象：每行打印一个 0~1 的分数。
4. 预期结果：生成文本与第一条参考完全一致，ROUGE 各型 fmeasure 与 METEOR 应接近 1.0。具体数值**待本地验证**（本讲不假设已运行）。
5. 顺带读懂一个技巧：演示用 `Observation(None, None, None, None, None, predictions, references, None, None, None, None)` 按位置传参——第 6、7 个位置正好是 `context_text` 与 `target_or_reference_texts`（字段顺序见 [rl4lms/envs/text_generation/observation.py:L10-L35](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py#L10-L35)）。指标奖励只读这两个字段，所以其余字段填 `None` 也能正常打分——这是「手工单测奖励函数」的最小途径。

**实践 2：仿照 `RougeRewardFunction` 实现 `MySacreBLEURewardFunction`。** 注册表里虽有 `sacre_bleu`（变体 B，直接 `load_metric`），但按本讲规格，我们用「变体 A：包装 `SacreBLEUMetric`」再实现一遍，体会套路的可复制性。

```python
# 示例代码：my_sacrebleu_reward.py（学习用脚本，不是仓库原有代码）
from rl4lms.envs.text_generation.metric import SacreBLEUMetric
from rl4lms.envs.text_generation.observation import Observation
from rl4lms.envs.text_generation.reward import RewardFunction


class MySacreBLEURewardFunction(RewardFunction):
    """包装 SacreBLEUMetric 的指标奖励（示例代码）。"""

    def __init__(self, **args) -> None:
        super().__init__()
        self._metric = SacreBLEUMetric(**args)   # args 透传给 sacrebleu，如 tokenize="intl"

    def __call__(self, current_observation, action, next_observation,
                 done, meta_info=None) -> float:
        if done:
            references = [next_observation.target_or_reference_texts]
            predicted = [next_observation.context_text]
            metric_dict = self._metric.compute(None, predicted, references)
            return metric_dict["lexical/sacrebleu"][1]   # 单样本时语料级 == 该样本分数
        return 0


if __name__ == "__main__":
    obs = Observation(
        prompt_or_input_encoded_pt=None, prompt_or_input_attention_mask_pt=None,
        prompt_or_input_text="", context_encoded_pt=None,
        context_attention_mask_pt=None, context_text="hello there general kenobi",
        target_or_reference_texts=["hello there general kenobi", "hello there!!"],
        input_encoded_pt=None, input_attention_mask_pt=None,
        action_history=None, meta_info={},
    )
    reward_fn = MySacreBLEURewardFunction()
    print("done 时的奖励：", reward_fn(None, None, obs, True))    # 预期 1.0（完全命中）
    print("中间步的奖励：", reward_fn(None, None, obs, False))   # 预期 0（稀疏）
```

1. 实践目标：验证你能在不看答案的情况下独立写出一个指标奖励。
2. 操作步骤：把上面的示例代码保存为独立脚本（建议放在仓库外的练习目录），运行它。
3. 需要观察的现象：`done=True` 时返回接近 1.0 的分数；`done=False` 时返回 0。
4. 预期结果：完全命中参考时 sacreBLEU 为 100，`SacreBLEUMetric` 除以 100 后奖励应为 1.0。具体数值**待本地验证**。
5. 说明：这里用关键字参数构造 `Observation`，比 `__main__` 演示的一串 `None` 位置参数更不易错。

#### 4.1.5 小练习与答案

**练习 1**：`MeteorRewardFunction` 里 `metric_dict["lexical/meteor"][1]` 取的是句子级还是语料级分数？为什么单样本输入下这样取是安全的？

> **答案**：取的是语料级（`MeteorMetric` 的句子级槽位是 `None`）。输入只有一个元素时，语料级分数（均值）就等于该样本自己的分数，所以 `[1]` 恰好是本样本的 METEOR 分。

**练习 2**：`TER` 奖励为什么要写 `score = 1 - score`？如果忘了这步会发生什么？

> **答案**：TER 是「编辑距离比率」，越低越好；RL 奖励需要越大越好，所以要反转方向。忘了这步，策略梯度会把「改得越差」当成越好，模型朝错误方向优化——这是把指标当奖励时必须检查的「分数方向」问题。

**练习 3**：`RougeRewardFunction` 的 `use_single_ref=True` 与 `False` 两个分支喂给指标的东西有什么区别？

> **答案**：`True` 时 `references = [refs[0]]`，即一个「字符串列表」，只用第一条参考；`False` 时 `references = [refs]`，即「列表的列表」，把所有参考都交给 ROUGE 取最优匹配。默认 `True`（代码注释标注 TBD，目前只考虑单参考）。

### 4.2 奖励塑形函数：给主奖励打「防作弊补丁」

#### 4.2.1 概念说明

指标奖励只看「与参考像不像」，不管模型怎么凑出这个分数。一个真实案例是 CommonGen 任务（给定几个概念词，生成包含它们的句子）：模型可能学会直接复读 prompt，比如把 `"generate a sentence with: fire bank"` 原样吐出来——它与 prompt 高度重叠，某些指标分不低，但完全不是合法生成。

解决方案叫**奖励塑形（reward shaping）**：在主奖励之上叠加一个辅助的惩罚/引导信号。RL4LMs 的实现方式非常轻：主奖励类的构造函数接收一个字符串 `shaping_fn`（塑形函数在注册表里的 id），构造时从 `RewardFunctionRegistry` 解析成实例；`done` 时把主奖励与塑形奖励相加：

\[ r = r_{\text{metric}} + r_{\text{shaping}} \]

关键设计：**塑形函数与主奖励是同一个契约**（都是 `RewardFunction`），主奖励直接用同样的五参数调用它。于是任何注册过的奖励都能当塑形函数用，不需要发明新机制。

#### 4.2.2 核心流程

以 CommonGen 的配置为例，完整链路是：

1. YAML 写 `reward_fn: {id: meteor, args: {shaping_fn: "common_gen_repeat_penalty"}}`；
2. `build_reward_fn` 构造 `MeteorRewardFunction`，其 `__init__` 内用 `RewardFunctionRegistry.get(shaping_fn, {})` 把字符串解析成塑形实例；
3. 训练中每个 `done` 步：METEOR 分数 + 塑形分数 = 最终任务奖励。

#### 4.2.3 源码精读

**塑形的注入点。** [rl4lms/envs/text_generation/reward.py:L127-L136](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L127-L136)（`MeteorRewardFunction.__init__`）：

```python
# 出自 rl4lms/envs/text_generation/reward.py:L130-L136
from rl4lms.envs.text_generation.registry import RewardFunctionRegistry

self._shaping_fn = (
    RewardFunctionRegistry.get(shaping_fn, {})
    if shaping_fn is not None
    else shaping_fn
)
```

注意 `import` 写在函数体内部而不是文件顶部——因为 `registry.py` 在模块级导入 `reward.py`（见 [registry.py:L58-L77](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L58-L77)），`reward.py` 若再在顶部导入 registry 就成了循环导入，运行时反而先崩。这是读这段代码时容易疑惑、值得记住的工程细节。

**相加的位置。** [rl4lms/envs/text_generation/reward.py:L154-L158](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L154-L158)：`done` 分支里用与主奖励完全相同的五个参数调用塑形函数，把结果加到 METEOR 分数上。`RougeRewardFunction`（[reward.py:L199-L203](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L199-L203)）、`RougeCombined`（[reward.py:L242-L246](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L242-L246)）是同样的写法。

**塑形函数本体。** [rl4lms/envs/text_generation/reward.py:L71-L95](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L71-L95) 的 `CommonGenPenaltyShapingFunction` 专门惩罚四种作弊输出（命中任一即 -1，否则 0）：

```python
# 出自 rl4lms/envs/text_generation/reward.py:L85-L93（节选）
if (
    concept_n_grams.lower() in next_observation.context_text.lower()
    or prefix in next_observation.context_text.lower()
    or "generate" in next_observation.context_text.lower()
    or "sentence" in next_observation.context_text.lower()
):
    penalty_score = -1
else:
    penalty_score = 0
```

四个条件分别是：生成里含**概念词串本身**、含**prompt 前缀**、含单词 "generate"、含单词 "sentence"——覆盖「把任务指令复述出来」的各种变体。

**`[:-1]` 背后的隐式契约。** [reward.py:L81-L83](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L81-L83) 用 `prompt_text.split(prefix)[1][:-1]` 提取概念词：按硬编码前缀 `"generate a sentence with: "` 切开、去掉最后一个字符（句号）。这能工作的前提是 CommonGen 数据池恰好按「`prefix + 概念词 + concept_end_token('.')`」构造 prompt——见 [rl4lms/data_pools/custom_text_generation_pools.py:L119-L129](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/custom_text_generation_pools.py#L119-L129) 中 `prefix`、`concept_end_token` 的拼接，以及配置文件里的取值。这正是 u2-l1 说的「数据池的 prompt 模板被奖励函数硬编码依赖」：换模板不换奖励，`split(prefix)[1]` 会直接 `IndexError`。

**真实配置。** [scripts/training/task_configs/common_gen/t5_ppo.yml:L7-L17](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/common_gen/t5_ppo.yml#L7-L17) 是 `meteor + common_gen_repeat_penalty` 组合的实战写法；紧随其后的注释块（[t5_ppo.yml:L22-L36](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/common_gen/t5_ppo.yml#L22-L36)）还列出了 `spider` 的三种系数组合，都搭配批式塑形 `common_gen_repeat_penalty_batched`。要澄清一点：`build_reward_fn` 只接受**单个** `id`（[training_utils.py:L46-L49](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L46-L49)），注释里的 `values:` 列表只是「备选菜单」，不是已实现的多奖励混合机制。

**哪些主奖励支持塑形？** 只有构造函数带 `shaping_fn` 参数的：非批式的 `MeteorRewardFunction`、`RougeRewardFunction`、`RougeCombined`，以及批式的 `SpiderRewardFunction`。`BERTScoreRewardFunction`、`BLEURewardFunction` 等没有这个参数——想给它们加塑形就得改代码，这也可以看作框架留给二次开发的一个小扩展点（u7-l2 会再遇到）。

#### 4.2.4 代码实践

手工单测塑形函数，观察三种生成文本的打分差异。

```python
# 示例代码：shaping_demo.py（学习用脚本，不是仓库原有代码）
from rl4lms.envs.text_generation.observation import Observation
from rl4lms.envs.text_generation.registry import RewardFunctionRegistry


def make_obs(prompt: str, gen: str) -> Observation:
    return Observation(
        prompt_or_input_encoded_pt=None, prompt_or_input_attention_mask_pt=None,
        prompt_or_input_text=prompt, context_encoded_pt=None,
        context_attention_mask_pt=None, context_text=gen,
        target_or_reference_texts=["a house on the river bank caught fire"],
        input_encoded_pt=None, input_attention_mask_pt=None,
        action_history=None, meta_info={},
    )


shaping = RewardFunctionRegistry.get("common_gen_repeat_penalty", {})
# 复刻 CommonGen 数据池的 prompt 模板：prefix + 概念词 + '.'
prompt = "generate a sentence with: fire bank."
cases = [
    "a house on the river bank caught fire",    # 正常生成
    "generate a sentence with: fire bank",       # 复读 prompt
    "the fire spread to the bank of the river",  # 正常生成（概念词未连排出现）
]
for gen in cases:
    print(repr(gen), "->", shaping(None, None, make_obs(prompt, gen), True))
```

1. 实践目标：亲眼确认塑形函数只在 `done` 时打分，且能识别复读式作弊。
2. 操作步骤：保存并运行上述示例代码；再追加一行 `print(shaping(None, None, make_obs(prompt, cases[0]), False))`。
3. 需要观察的现象：三个 `done=True` 的分数，以及一个 `done=False` 的分数。
4. 预期结果：第二段（复读 prompt）得 -1，第一、三段得 0；`done=False` 恒为 0。具体行为**待本地验证**。
5. 进阶一步（不改源码）：抄一份 [t5_ppo.yml:L7-L17](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/common_gen/t5_ppo.yml#L7-L17) 的 `reward_fn` 块到你的笔记，把 `id` 换成 `rouge_combined`，保留 `shaping_fn`，检查两个类的构造函数签名（[reward.py:L209-L218](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L209-L218)）确认这个 YAML 是合法的。

#### 4.2.5 小练习与答案

**练习 1**：塑形函数为什么必须也满足 `RewardFunction` 契约？主奖励在哪里调用它？

> **答案**：因为主奖励用与契约完全一致的五参数 `(current_observation, action, next_observation, done, meta_info)` 调用它并在 `done` 时把分数相加（[reward.py:L154-L158](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L154-L158)）。同一契约意味着任何注册过的奖励都能直接当塑形函数注入，无需新机制。

**练习 2**：把 `shaping_fn` 配成一个未注册的 id，会在什么时候、以什么方式报错？

> **答案**：在 Trainer 装配阶段构造主奖励时就报错——`RewardFunctionRegistry.get` 对未知 id 直接 `KeyError`（`_registry[reward_fn_id]`，见 [registry.py:L138-L142](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L138-L142)）。训练尚未开始，这是 u1-l3「id 拼错在装配阶段即报错」的又一例。

**练习 3**：`CommonGenPenaltyShapingFunction` 中 `prompt_text.split(prefix)[1][:-1]` 依赖什么隐式约定？如果数据池换了 prompt 前缀、奖励没改，会怎样？

> **答案**：依赖 CommonGen 数据池「`prefix`（恰为 `"generate a sentence with: "`）+ 概念词 + 结尾句号」的 prompt 构造，`[:-1]` 去的正是那个句号。若 prompt 不含该前缀，`split(prefix)` 只有一个元素，取 `[1]` 直接 `IndexError`；若前缀变了而奖励没同步，要么崩溃、要么提取到错误的概念串——这是数据池与奖励之间的隐式契约，接入新任务时必须一起维护。

### 4.3 批式奖励与 -inf 占位回填机制

#### 4.3.1 概念说明

4.1 的奖励都是「一次给一条转移打分」。但有一类奖励天然面向**一批文本**：

- **学习型奖励**（u3-l4 详讲）：要过一遍 GPU 分类器，逐条推理浪费且慢，批推理才高效；
- **SPICE / CIDEr**（`SpiderRewardFunction`）：SPICE 要跑语义解析器、CIDEr 的 TF-IDF 统计依赖语料，整批算更合理；
- **意图分类奖励**（`IntentAccuracy`，daily_dialog 任务）：同样是模型批推理。

矛盾在于调用时机：gym 的 `env.step` 是逐步调用的，一次只见一个转移，而批式奖励需要「攒够一批再算」。RL4LMs 的解法是**两阶段「占位 + 回填」**：

1. **占位阶段**：`TextGenEnv.step` 检查奖励函数是否是 `BatchedRewardFunction`，是的话不调用它，先塞一个哨兵值 `-inf`（代码注释写着 `will be overridden later`）；
2. **回填阶段**：rollout 把整批 episode 采完后，`alg_wrappers.compute_batched_rewards` 收集所有转移的 `(prompt, 生成, 参考, done, meta_info)`，**一次性**调用批式奖励，再覆写每个转移里暂存的奖励。

为什么占位值选 `-inf` 而不是 0？因为 0 是一个完全合法的稀疏奖励值——万一回填逻辑被遗漏，0 会无声混进训练；而 `-inf` 一旦泄漏进 buffer 与 GAE，会立刻以 NaN/异常的形式暴露。这套代码里「数值出问题尽早炸」是普遍风格，例如 rollout 阶段对参考模型 log-prob 就有 `torch.isfinite` 断言（[rl4lms/envs/text_generation/alg_wrappers.py:L232-L235](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L232-L235)）。

#### 4.3.2 核心流程

完整数据流（对照 u5-l1 的 rollout 链路，本讲只取奖励相关部分）：

```text
generate_batch 的每一步
   │
   ├─ env.step(actions) ──► 奖励函数是批式？──是──► reward = -inf（占位）
   │                                    └─否──► 正常调用 RewardFunction
   │
   └─ TransitionInfo(task_reward=-inf, kl_reward=…, info=…)
      暂存进 episode_wise_transitions
                │  （一批 episode 全部采完、准备写 buffer 时）
                ▼
_add_to_buffer
   ├─ isinstance(self.reward_fn, BatchedRewardFunction)？
   │     └─ 是 ──► compute_batched_rewards：
   │           收集全部转移的 (prompt, gen, ref, done, meta_info)
   │           ──► 一次性调用批式奖励 ──► 逐转移覆写
   │              task_reward = reward
   │              total_reward = reward + kl_reward
   ├─ 之后才 rollout_buffer.add(total_reward)     ← -inf 永远进不了 buffer
   └─ ep_rew 统计也在覆写之后                     ← 日志同样干净
```

其中的奖励合成关系（KL 奖励在 rollout 每一步已经算好并存进转移，回填时直接复用，详见 u5-l2）：

\[ r^{kl}_t = -\beta \cdot \big(\log \pi_\theta(a_t \mid s_t) - \log \pi_{\text{ref}}(a_t \mid s_t)\big), \qquad r^{total}_t = r^{task}_t + r^{kl}_t \]

**长度对齐契约**（自己实现批式奖励时最重要的一条）：`compute_batched_rewards` 用 `zip(indices, rewards)` 把返回的分数对回各转移的位置，所以**主奖励的返回序列必须与输入列表等长**——非 `done` 的位置填 0，`done` 的位置填真实分数。

#### 4.3.3 源码精读

**批式契约。** [rl4lms/envs/text_generation/reward.py:L48-L65](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L48-L65) 定义 `BatchedRewardFunction`：输入是四个等长列表（`prompt_texts`、`gen_texts`、`ref_texts`、`dones`，另有 `meta_infos`），输出是分数列表。与 4.1 的单条契约对照着看：单条契约的「一次一个转移」变成了「一次一批转移」。

**占位点。** [rl4lms/envs/text_generation/env.py:L104-L144](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L104-L144) 的 `step` 中，奖励分支只有六行：

```python
# 出自 rl4lms/envs/text_generation/env.py:L119-L132
if not isinstance(self.reward_function, BatchedRewardFunction):
    reward = (
        None if self.reward_function is None
        else self.reward_function(previous_obs, action, self.__current_obs,
                                   done, self.__current_obs.meta_info)
    )
else:
    reward = -inf  # will be overridden later
```

`-inf` 来自文件第一行 `from cmath import inf`（[env.py:L1](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L1)，`cmath.inf` 等价于 `float("inf")`，是个普通浮点数）。同时 `step` 把每个转移的原始文本都装进 `info` 字典（[env.py:L135-L142](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L135-L142)）：`output`（当前生成文本）、`prompt_text`、`reference_text`、`meta_info` 等——这些正是回填阶段要收集的原料。

**暂存。** rollout 每步拿到 `-inf` 后并不丢掉，而是连同 KL 奖励等一起存进 `TransitionInfo`（数据类定义在 [rl4lms/envs/text_generation/alg_wrappers.py:L26-L40](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L26-L40)，其中 `task_reward`、`total_reward`、`kl_reward` 是三个独立的奖励字段）。构造现场在 [alg_wrappers.py:L241-L275](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L241-L275)：`env.step` 返回的 `rewards[env_ix]`（此时是 `-inf`）存为 `task_reward`。另外，包装器在初始化时通过 `self.reward_fn = self.env.get_attr("reward_function", 0)[0]`（[alg_wrappers.py:L122](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L122)）从向量化环境里取回同一个奖励函数实例，供回填时做 `isinstance` 判断。

**回填本体。** [rl4lms/envs/text_generation/alg_wrappers.py:L57-L87](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L57-L87) 的 `compute_batched_rewards` 分三步：

```python
# 出自 rl4lms/envs/text_generation/alg_wrappers.py:L67-L87（节选）
for env_ix, transitions in enumerate(episode_wise_transitions):
    for trans_ix, transition in enumerate(transitions):
        prompts.append(info["prompt_text"])          # ① 收集全部转移的原料
        ...
# compute rewards all at once
rewards = reward_fn(prompts, generated_texts, reference_texts, is_dones, meta_infos)
# override the rewards in transitions
for (env_ix, trans_ix), reward in zip(indices, rewards):   # ② 一次调用
    episode_wise_transitions[env_ix][trans_ix].task_reward = reward   # ③ 覆写
    episode_wise_transitions[env_ix][trans_ix].total_reward = (
        reward + episode_wise_transitions[env_ix][trans_ix].kl_reward)
```

注意 ③ 中 `total_reward` 用的是**转移里已存的 `kl_reward`** 现场重加，不重算 KL。

**触发时机与顺序保障。** [rl4lms/envs/text_generation/alg_wrappers.py:L290-L295](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L290-L295)：`_add_to_buffer` 一进来就检查 `isinstance(self.reward_fn, BatchedRewardFunction)` 并调用回填。此后才是逐转移 `total_reward += transition.task_reward` 累计 `ep_rew`（[alg_wrappers.py:L297-L303](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L297-L303)）和 `rollout_buffer.add(transition.total_reward, ...)`（[alg_wrappers.py:L312-L321](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L312-L321)）——**回填严格先于进 buffer 与统计**，所以 `-inf` 既不会污染 GAE，也不会污染日志里的 `ep_rew`。

**批式塑形的「短返回」设计。** [rl4lms/envs/text_generation/reward.py:L98-L123](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L98-L123) 的 `BatchedCommonGenPenaltyShapingFunction` 是 4.2 塑形函数的批式版：只把 `done` 的样本 append 进结果，**返回长度等于 done 的个数而不是输入长度**。它不违反长度对齐契约，因为它从不当主奖励、只被 `SpiderRewardFunction` 内部消费——[reward.py:L424-L432](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L424-L432) 里 `aux_scores` 与 `indices_with_done` 逐位置 zip，两边都是「done 子集」的长度，恰好对齐。读源码时要能看出这两个 `zip` 的对齐是**成对设计**：塑形函数省掉了非 done 位置的 0，消费方就按 done 索引来取。

**批式主奖励的标准写法。** [rl4lms/envs/text_generation/reward.py:L371-L434](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L371-L434) 的 `SpiderRewardFunction` 是最佳参考：先 `rewards = torch.zeros(len(prompt_texts))` 开一个**等长**容器，收集 `done` 样本的位置索引（L404-L411），批式调用 SPICE/CIDEr 拿到**句子级**分数（L413-L422），加塑形分后按索引写回（L429-L432）。而 [reward.py:L318-L367](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L318-L367) 的 `LearnedBatchedRewardFunction` 是同构的 GPU 版：收集 done 样本 → 一次批推理 → `rewards[indices_with_done] = scores`。

顺带看一个「内置塑形」的批式奖励：[rl4lms/envs/text_generation/reward.py:L608-L659](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L608-L659) 的 `IntentAccuracy`（daily_dialog 任务）把「意图分类器准确率」与「METEOR 自动奖励」按系数组合在同一个批式 `__call__` 里——它不靠注入 `shaping_fn`，而是把塑形逻辑写死在类内部（细节留待 u3-l4）。

#### 4.3.4 代码实践

**实践：给 4.1 的 SacreBLEU 奖励写批式版本，并在 `TextGenEnv.step` 上验证 `-inf` 占位。**

第一步，仿照 `BatchedCommonGenPenaltyShapingFunction` 与 `SpiderRewardFunction` 的「done 收集 + 等长容器 + 按索引写回」写法，实现批式版本：

```python
# 示例代码：batched_sacrebleu_reward.py（学习用脚本，不是仓库原有代码）
from typing import Any, Dict, List

import numpy as np

from rl4lms.envs.text_generation.metric import SacreBLEUMetric
from rl4lms.envs.text_generation.reward import BatchedRewardFunction


class MyBatchedSacreBLEURewardFunction(BatchedRewardFunction):
    """SacreBLEU 的批式奖励（示例代码）。

    长度对齐契约：返回序列与输入等长，非 done 位置为 0。
    注意：SacreBLEUMetric 只产出语料级分数（句子级槽位为 None），
    因此对每个 done 样本单独调用一次——单条输入的语料级分数即该样本分数。
    """

    def __init__(self, **args) -> None:
        super().__init__()
        self._metric = SacreBLEUMetric(**args)

    def __call__(self, prompt_texts: List[str], gen_texts: List[str],
                 ref_texts: List[List[str]], dones: List[bool],
                 meta_infos: List[Dict[str, Any]] = None) -> List[float]:
        rewards = np.zeros(len(prompt_texts))          # 等长容器
        for ix, (prompt, gen, ref, done) in enumerate(
            zip(prompt_texts, gen_texts, ref_texts, dones)
        ):
            if done:                                   # 只给 done 的转移打分
                metric_dict = self._metric.compute([prompt], [gen], [ref])
                rewards[ix] = metric_dict["lexical/sacrebleu"][1]
        return rewards.tolist()
```

第二步，构造一个不经过训练器的 `TextGenEnv`，验证占位与回填：

```python
# 示例代码：env_inf_demo.py（学习用脚本，不是仓库原有代码）
import math

from transformers import AutoTokenizer

from rl4lms.data_pools.text_generation_pool import Sample
from rl4lms.envs.text_generation.env import TextGenEnv
from batched_sacrebleu_reward import MyBatchedSacreBLEURewardFunction

tokenizer = AutoTokenizer.from_pretrained("gpt2")
reward_fn = MyBatchedSacreBLEURewardFunction()

# TextGenEnv 期望的 samples 是 (Sample, weight) 元组的列表
# （训练侧的来源见 training_utils.py:L70-L76，权重来自数据池 __getitem__ 的 1.0）
samples = [
    (Sample(id=str(ix),
            prompt_or_input_text="generate a sentence with: fire bank",
            references=["a house on the river bank caught fire"]), 1.0)
    for ix in range(4)
]
env = TextGenEnv(tokenizer=tokenizer, reward_function=reward_fn,
                 samples=samples, max_episode_length=10, terminate_on_eos=True)

infos, dones = [], []
obs = env.reset()
done = False
while not done:
    action = int(env.action_space.sample())   # 随机 token id，只为观察奖励占位
    obs, reward, done, info = env.step(action)
    print(f"done={done}  reward={reward}")
    assert reward == -math.inf, "批式奖励在 env.step 中应恒为 -inf 占位"
    infos.append(info)
    dones.append(done)

# 手工模拟 alg_wrappers.compute_batched_rewards 的回填（对照 alg_wrappers.py:L67-L87）
prompts = [info["prompt_text"] for info in infos]
gens = [info["output"] for info in infos]
refs = [info["reference_text"] for info in infos]
backfilled = reward_fn(prompts, gens, refs, dones)
print("回填后的奖励序列：", backfilled)
```

1. 实践目标：验证「`env.step` 恒返回 `-inf` → 整批收集 → 一次性打分 → 按 zip 回填」这条链路的每一环。
2. 操作步骤：先跑 `env_inf_demo.py`（依赖 `batched_sacrebleu_reward.py`）。
3. 需要观察的现象：循环里每一步 `reward` 都是 `-inf`；`max_episode_length=10` 时 episode 恰在第 10 步结束（随机动作几乎不会命中 EOS，所以走的是步数上限终止）；最后的回填序列只有末位非 0。
4. 预期结果：10 个 `-inf`，随后 `backfilled` 形如 `[0.0, 0.0, ..., 0.0, 0.xx]`（只有 `done=True` 的末位拿到 sacreBLEU 分数，随机生成的文本分数会很低）。具体数值**待本地验证**。
5. 思考题（做完再看 4.3.5 答案）：如果把 `MyBatchedSacreBLEURewardFunction` 换成 4.1 的非批式版本再跑，`env.step` 的行为会怎么变？

#### 4.3.5 小练习与答案

**练习 1**：占位值为什么选 `-inf` 而不是 0？

> **答案**：0 是合法的稀疏奖励值，回填逻辑一旦被遗漏会无声地混进 buffer、被当成真实奖励训练；`-inf` 是显式哨兵值，一旦泄漏进 GAE/训练会立刻以 NaN/异常形式暴露（`env.py:L132` 的注释 `will be overridden later` 也明示这是占位）。

**练习 2**：如果你的批式主奖励只返回了 done 样本的分数（长度小于输入长度），会发生什么？仓库里哪个类就是这样却不出错的？

> **答案**：`compute_batched_rewards` 用 `zip(indices, rewards)` 对齐（[alg_wrappers.py:L83-L87](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L83-L87)），zip 按短的截断——排在前面的转移拿到**错位**的分数，后面的转移保持 `-inf`。`BatchedCommonGenPenaltyShapingFunction`（[reward.py:L98-L123](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L98-L123)）就是这种「只返回 done 子集」的风格，但它只作为 `SpiderRewardFunction` 内部的塑形函数、按 done 索引 zip 消费（[reward.py:L429-L432](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L429-L432)），从不当主奖励，所以不出错。自己写主奖励必须返回等长序列。

**练习 3**：`-inf` 有机会污染 `rollout buffer` 或日志里的 `ep_rew` 吗？

> **答案**：没有。`_add_to_buffer` 先做 `isinstance` 检查并调用 `compute_batched_rewards` 覆写（[alg_wrappers.py:L290-L295](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L290-L295)），之后才累计 `ep_rew`（L303）和 `rollout_buffer.add`（L312-L321）。顺序保证回填永远发生在使用之前。

## 5. 综合实践

把三个最小模块串成一个完整闭环：**实现一对 SacreBLEU 奖励（非批式 + 批式），注册进注册表，并验证 `-inf` 占位与回填的一致性。**

**任务步骤：**

1. **实现**：完成 4.1.4 的 `MySacreBLEURewardFunction`（变体 A 包装）与 4.3.4 的 `MyBatchedSacreBLEURewardFunction`（批式版本）。
2. **注册**：用 `RewardFunctionRegistry.add` 把它们分别注册为新 id，例如：

   ```python
   # 示例代码：register_my_rewards.py
   from rl4lms.envs.text_generation.registry import RewardFunctionRegistry
   from my_sacrebleu_reward import MySacreBLEURewardFunction
   from batched_sacrebleu_reward import MyBatchedSacreBLEURewardFunction

   RewardFunctionRegistry.add("my_sacre_bleu_metric", MySacreBLEURewardFunction)
   RewardFunctionRegistry.add("my_sacre_bleu_metric_batched", MyBatchedSacreBLEURewardFunction)

   assert RewardFunctionRegistry.get("my_sacre_bleu_metric", {}) is not None
   ```

   注意：注册表里已有内置 id `sacre_bleu`（[registry.py:L130](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L130)），`Registry.add` 会直接覆盖同名项，所以务必用新 id，避免意外顶掉内置实现。
3. **一致性验证**：对同一条「完全命中参考」的样本，分别用非批式（手工 `Observation`、`done=True`）与批式（单元素列表、`dones=[True]`）调用，两者给出的分数应**完全相同**——这验证你对「单样本语料级 == 句子级」的理解。
4. **占位验证**：跑 4.3.4 的 `env_inf_demo.py`，确认 `env.step` 全程 `-inf`、回填序列只有末位非 0。
5. **（可选）接入配置**：写一个 YAML 片段 `reward_fn: {id: my_sacre_bleu_metric, args: {}}`。要端到端跑训练需要一个**有参考文本**的数据池——注意 `dummy_pool` 的样本 `references` 为空（见 [rl4lms/envs/text_generation/test_datapool.py:L4-L12](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_datapool.py#L4-L12)），sacreBLEU 奖励对它没有意义；可以参考 `cnn_daily_mail` + `rouge` 奖励的摘要配置思路自己组一份小配置。此步涉及下载数据集与较长训练，**待本地验证**。

**验收清单：**

- [ ] `done=True` 且完全命中参考时，非批式奖励 ≈ 1.0；
- [ ] `done=False` 时非批式奖励恒为 0；
- [ ] 非批式与批式在同一样本上分数一致；
- [ ] 批式返回序列长度等于输入长度；
- [ ] `env.step` 期间奖励恒为 `-inf`，回填后仅 done 位非 0；
- [ ] 两个新 id 都能被 `RewardFunctionRegistry.get` 取到。

## 6. 本讲小结

- **指标奖励包装套路**：奖励类包一个指标对象（`BaseMetric` 子类或直接 `load_metric`），`done` 时把 `(context_text, target_or_reference_texts)` 包成单元素批喂给指标、取一个标量；十余个内置奖励全是这一个模板，差异只在指标来源、取值槽（`[1]` 语料级 / `[0][0]` 句子级）与分数方向归一（TER 的 `1 - score`）。
- **奖励塑形**：主奖励通过 `shaping_fn` 字符串 id 从注册表注入另一个 `RewardFunction`，`done` 时分数相加；`CommonGenPenaltyShapingFunction` 惩罚复读 prompt 的四种变体，并与数据池的 prompt 模板存在硬编码的隐式契约。
- **批式奖励**：`BatchedRewardFunction` 契约接收四个等长列表、返回等长分数序列；`env.step` 对批式奖励先占位 `-inf`，rollout 结束后由 `compute_batched_rewards` 一次性打分并按 `zip` 回填 `task_reward` 与 `total_reward`。
- **顺序保障**：回填严格发生在 `rollout_buffer.add` 与 `ep_rew` 统计之前，`-inf` 不会进入训练或日志；哨兵值 `-inf` 让回填遗漏这类 bug 更容易被暴露。
- **长度对齐契约**：批式主奖励必须返回与输入等长的序列；「只返回 done 子集」的短返回风格仅适用于被按 done 索引消费的批式塑形函数（如 `SpiderRewardFunction` 内部的组合）。

## 7. 下一步学习建议

- **下一讲（u3-l3）**：深入 `BaseMetric` 家族与 `evaluate_on_samples` 评估管线——本讲只把指标当「奖励的原料」，下一讲看它们在验证/测试阶段如何被批量调用、句子级分数如何落盘到 `val_split_metrics.jsonl`。
- **u3-l4**：学习型奖励与偏好奖励模型（`LearnedRewardFunction`、`CommonGenPrefRM`），本讲 4.3 提到的 `LearnedBatchedRewardFunction` 会在那里展开。
- **u5-l1**：rollout 主链路精读。本讲的 `compute_batched_rewards` 只是其中一环，到时候你能看到 `-inf` 从产生到回填在完整训练循环里的确切位置。
- 建议顺带阅读 [rl4lms/envs/text_generation/reward.py:L662-L694](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L662-L694) 与 [rl4lms/envs/text_generation/metric.py:L722-L748](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L722-L748) 的两个 `__main__` 演示——它们是仓库自带的「最小实验台」，以后调试任何指标/奖励都可以从抄这两个 demo 开始。
