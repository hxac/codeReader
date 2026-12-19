# 用 NLG 指标当奖励：从 ROUGE 到 BERTScore

## 1. 本讲目标

上一讲（u3-l1）我们弄清了奖励函数的**契约**：五个输入、一个 float 输出、稀疏奖励是函数自己的选择。本讲继续往下问一个更实际的问题：**分数从哪来？**

对文本生成任务来说，一个天然答案是：**用 NLG（自然语言生成）自动评估指标当分数**。生成得越像参考答案，奖励越高。RL4LMs 在 `reward.py` 里内置了十余个这样的"指标奖励"，ROUGE、METEOR、BLEU、BERTScore、BLEURT、PARENT、TER、chrF 全部被包装成了奖励函数。

学完本讲，你应该能：

1. **说出指标奖励的通用包装套路**：done 时取生成文本与参考文本 → 调用对应的 `BaseMetric` 实现 → 取出分数；非 done 一律返回 0。能独立仿写一个。
2. **理解奖励塑形（shaping）**：为什么单纯的指标分数不够用、`CommonGenPenaltyShapingFunction` 如何通过 `shaping_fn` 参数叠加进指标奖励。
3. **解释批式奖励与 -inf 占位回填机制**：`BatchedRewardFunction` 为什么存在、`env.step` 为什么先返回 `-inf`、rollout 阶段如何统一回填，以及批式奖励函数必须遵守的"长度对齐"契约。

本讲仍是"离线代码实践"风格：所有动手环节都不需要跑完整 RL 训练。

## 2. 前置知识

### 2.1 回顾：奖励契约与稀疏奖励（来自 u3-l1）

- 奖励函数是可调用对象：`__call__(prev_obs, action, current_obs, done, meta_info) -> float`，由 `TextGenEnv.step` 在**每一步**调用。
- **稀疏奖励**是最常见的实现选择：中间步返回 `0`，`done=True` 时对整段生成文本打一次分。本讲的全部指标奖励都是稀疏的。
- `Observation` 上有三个字段是奖励的核心原料（见 [rl4lms/envs/text_generation/observation.py:L11-L35](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py#L11-L35)）：
  - `context_text`：已生成的文本（模型的"输出"）；
  - `target_or_reference_texts`：参考答案列表；
  - `prompt_or_input_text`：输入提示。
- 训练时奖励还会加上算法层的 KL 惩罚项（本讲只碰 `task_reward`，KL 细节留到 u5-l2）。

### 2.2 NLG 指标速览

NLG 指标就是"给定（生成文本, 参考文本），输出一个质量分数"的自动评估函数。本讲会遇到的指标：

| 指标 | 直觉解释 | 常见任务 |
|---|---|---|
| ROUGE | 生成文本覆盖了参考文本多少 n-gram（召回倾向的 F1） | 摘要 |
| BLEU / sacreBLEU | 生成的 n-gram 有多少出现在参考里（精确倾向） | 翻译 |
| METEOR | 匹配时考虑词干、同义词，比 n-gram 更"宽容" | 通用 |
| BERTScore | 用 BERT 的上下文向量算词级余弦相似度，语义级对齐 | 通用 |
| BLEURT | 一个**学习出来的**回归模型给（参考, 生成）对打分 | 翻译/摘要 |
| PARENT | 表格到文本：兼顾流畅性与对表格内容的忠实度 | ToTTo |
| TER | 把参考文本"编辑"成生成文本所需的编辑次数（**错误率，越低越好**） | 翻译 |
| chrF | 字符级 n-gram F 值 | 翻译 |
| SPICE / CIDEr | 图像描述生成社区的语义/共识指标 | CommonGen |

关键认知：**指标分数 ∈ [0, 1]（TER 是错误率，需翻转），天然适合当 RL 的奖励标量**。这就是 RL4LMs 论文的核心卖点——任意 NLG 指标、任意可调用函数都能当奖励。

### 2.3 句子级分数与语料级分数

RL4LMs 的指标统一遵守 [rl4lms/envs/text_generation/metric.py:L21-L41](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L21-L41) 的 `BaseMetric` 约定：`compute` 返回一个字典，**值为 `(individual_scores, corpus_level_score)` 二元组**——第一个元素是每条样本各自的分数列表（有些指标给不出，为 `None`），第二个元素是整批样本的汇总分数。

这个约定是理解 4.1 节取分代码的钥匙：奖励函数一次只评**一条**样本，所以"语料级分数 = 这一条样本自己的分数"。下一讲（u3-l3）会看到评估管线如何批量使用同一套指标。

## 3. 本讲源码地图

| 文件 | 角色 |
|---|---|
| [rl4lms/envs/text_generation/reward.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py) | 本讲主战场。两个奖励基类、十余个指标奖励、塑形函数、批式奖励全在这里 |
| [rl4lms/envs/text_generation/metric.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py) | `BaseMetric` 契约与全部指标实现。奖励与评估**共用**这一层 |
| [rl4lms/envs/text_generation/env.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py) | `TextGenEnv.step`：调用奖励的地方，也是 `-inf` 占位的产生地 |
| [rl4lms/envs/text_generation/alg_wrappers.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py) | rollout 主链路。`compute_batched_rewards` 在这里把 `-inf` 回填成真实分数 |
| [rl4lms/envs/text_generation/registry.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py) | `RewardFunctionRegistry` / `MetricRegistry`：字符串 id → 类 |
| [scripts/training/task_configs/common_gen/t5_ppo.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/common_gen/t5_ppo.yml) | CommonGen 任务的 PPO 配置，能看到 `shaping_fn` 在 YAML 里怎么写 |

## 4. 核心概念与源码讲解

### 4.1 指标奖励的通用包装套路

#### 4.1.1 概念说明

"用指标当奖励"听起来直白，但要落地成 RL 奖励需要解决三个落差：

1. **输入形状不同**：指标吃的是**文本列表**（`predictions: List[str]`、`references: List[List[str]]`），而奖励契约给的是**单个 Observation**；
2. **打分时机不同**：指标是"整篇文本评一次"，而奖励是"每个 token 评一次"；
3. **输出结构不同**：指标返回 `(individual, corpus)` 二元组字典，奖励要的是一个 float。

RL4LMs 的解法是一个高度模板化的包装套路——所有指标奖励类都长着同一副骨架：

```
如果没到 done：
    返回 0                     # 稀疏：中间步不打分
否则：
    从 next_observation 取生成文本、参考文本
    包一层列表（batch 大小 = 1）
    调用指标 → 取分数
    （可选）叠加塑形分数
    返回分数
```

奖励写成公式：

\[ r_t = \begin{cases} 0, & t < T \\ m(x_{1:T}), & t = T \end{cases} \]

其中 \( T \) 是 episode 结束步，\( m \) 是指标函数，\( x_{1:T} \) 是完整生成文本。这就是"稀疏奖励"的标准数学形态。

#### 4.1.2 核心流程

一个指标奖励的完整调用链（承接 u3-l1）：

```
TextGenEnv.step(action)
  └─ isinstance(reward_function, RewardFunction 普通版)
      └─ reward_fn(prev_obs, action, current_obs, done, meta_info)
          └─ done == True:
              ├─ predicted = [current_obs.context_text]
              ├─ references = [current_obs.target_or_reference_texts ...]
              ├─ score = metric.compute(...)   ← 复用 metric.py 或直接 load_metric
              └─ return score (+ 塑形分数)
```

值得注意的一个事实：**`reward.py` 里所有指标奖励都在构造函数里建好自己的指标对象**（如 `self._metric = MeteorMetric()`），而不是每次调用时临时加载——指标加载（尤其 BERTScore/BLEURT 这类带模型的）很贵，必须复用。

#### 4.1.3 源码精读

**先看两个基类**。[rl4lms/envs/text_generation/reward.py:L23-L45](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L23-L45) 定义了普通版 `RewardFunction`（u3-l1 已精读）；[rl4lms/envs/text_generation/reward.py:L48-L65](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L48-L65) 定义了本讲的另一位主角——批式基类：

```python
class BatchedRewardFunction(ABC):
    """
    Computes rewards for several instances at once
    """
    @abstractclassmethod
    def __call__(
        self,
        prompt_texts: List[str],
        gen_texts: List[str],
        ref_texts: List[List[str]],
        dones: List[bool],
        meta_infos: List[Dict[str, Any]] = None,
    ) -> List[float]:
```

它不再吃 Observation，而是吃**平铺的文本列表**——`env.step`（单环境单步）根本攒不出这种批，所以批式奖励注定要走另一条数据通路（4.3 节）。

**模板一：复用 metric.py 指标类的 MeteorRewardFunction**。[rl4lms/envs/text_generation/reward.py:L126-L160](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L126-L160)，核心四行：

```python
if done:
    references = [next_observation.target_or_reference_texts]
    predicted = [next_observation.context_text]
    metric_dict = self._metric.compute(None, predicted, references)
    score = metric_dict["lexical/meteor"][1]
```

- `predicted`/`references` 各包一层列表，把单样本伪装成 batch-of-1；
- `compute` 的第一个参数 `prompt_texts` 传 `None`——METEOR 用不到 prompt；
- **取分用下标 `[1]`**（语料级分数）。对照 [rl4lms/envs/text_generation/metric.py:L107-L127](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L107-L127)：`MeteorMetric` 返回 `{"lexical/meteor": (None, score)}`，句子级分数是 `None`，只有语料级——batch 为 1 时两者本来就相等，所以取 `[1]` 完全正确。**batch-of-1 是"语料级 = 句子级"成立的唯一条件**，记住这点，4.3 节它会反咬一口。

**模板二：绕过 metric.py、直接调 `datasets.load_metric` 的 RougeRewardFunction**。[rl4lms/envs/text_generation/reward.py:L163-L205](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L163-L205)：

```python
def __init__(self, rouge_type: str, shaping_fn: str = None, use_single_ref: bool = True):
    self._metric = load_metric("rouge")        # 直接用 HF datasets 的指标
    self._rouge_type = rouge_type
    ...
if done:
    if self._use_single_ref:
        references = [next_observation.target_or_reference_texts[0]]   # 只用第一条参考
    else:
        references = [next_observation.target_or_reference_texts]     # 多条参考
    predicted = [next_observation.context_text]
    metric_results = self._metric.compute(
        predictions=predicted, references=references, use_stemmer=True)
    reward = metric_results[self._rouge_type].mid.fmeasure
```

三个新知识点：

- **`rouge_type` 参数化**：`rouge1`/`rouge2`/`rougeL` 由 YAML 传入（`args` 直接变成构造参数，u1-l3 讲过的装配机制）；
- **`use_single_ref`**：注释 `# TBD: considers only one reference for now`——多参考时只取第一条。这是从评估惯例继承的权宜之计；
- **`.mid.fmeasure`**：HF rouge 指标对 bootstrap 采样给出 low/mid/high 三个置信区间值，奖励取中值 F1。

**全家福：reward.py 里的指标奖励一览**（均已在 [rl4lms/envs/text_generation/registry.py:L116-L136](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L116-L136) 注册）：

| 类名 | 注册 id | 底层指标 | 精读锚点 |
|---|---|---|---|
| `MeteorRewardFunction` | `meteor` | `MeteorMetric`（复用） | [reward.py:L126-L160](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L126-L160) |
| `RougeRewardFunction` | `rouge` | `load_metric("rouge")`（直连） | [reward.py:L163-L205](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L163-L205) |
| `RougeCombined` | `rouge_combined` | rouge1/2/L 三者取均值 | [reward.py:L208-L248](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L208-L248) |
| `BERTScoreRewardFunction` | `bert_score` | `BERTScoreMetric`（复用） | [reward.py:L251-L270](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L251-L270) |
| `BLEURewardFunction` | `bleu` | `BLEUMetric`（复用） | [reward.py:L273-L292](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L273-L292) |
| `SacreBleu` | `sacre_bleu` | `load_metric("sacrebleu")`（直连） | [reward.py:L295-L316](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L295-L316) |
| `BLEURTRewardFunction` | `bleurt` | `load_metric("bleurt")`（直连） | [reward.py:L486-L507](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L486-L507) |
| `PARENTRewardFunction` | `parent` | `ParentToTTo`，从 `meta_info` 取表 | [reward.py:L510-L533](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L510-L533) |
| `RougeLMaxRewardFunction` | `rouge_l_max` | `RougeLMax`，多条参考取最大 | [reward.py:L536-L556](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L536-L556) |
| `TER` | `ter` | `TERMetric`，**分数取 1 − TER** | [reward.py:L559-L581](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L559-L581) |
| `chrF` | `chrf` | `chrFmetric` | [reward.py:L584-L605](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L584-L605) |
| `SpiderRewardFunction`（批式） | `spider` | SPICE + CIDEr 加权组合 | [reward.py:L371-L434](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L371-L434) |
| `IntentAccuracy`（批式） | `intent_accuracy` | 意图分类器 + METEOR 塑形 | [reward.py:L608-L659](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L608-L659) |

几个值得一说的细节：

- **TER 的翻转**：[rl4lms/envs/text_generation/reward.py:L578-L579](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L578-L579) 中 `score = 1 - score`。TER 是**错误率**（越小越好），奖励必须"越大越好"，所以取补。这是"指标方向性"要自己校准的好例子。
- **sacreBLEU 的归一化**：[rl4lms/envs/text_generation/reward.py:L312-L315](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L312-L315) 返回 `metric_results["score"] / 100`——HF 指标给的是百分制，奖励里压回 [0, 1]。`metric.py` 的 [SacreBLEUMetric:L593-L614](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L593-L614)、`TERMetric`、`chrFmetric` 也做了同样的除以 100。
- **PARENT 的特殊输入**：[rl4lms/envs/text_generation/reward.py:L528-L531](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L528-L531) 不用参考文本，而是把 `meta_info` 传给指标——ToTTo 任务的表数据藏在样本的 `meta_data` 里（u2-l1 讲过 Sample 四字段），指标从 `info["raw_table"]` 取表。**奖励契约的 `meta_info` 参数在这里真正派上了用场**。
- **两种包装风格并存**：Meteor/BERTScore/BLEU/PARENT/TER/chrF/RougeLMax 复用 `metric.py` 的类；Rouge/sacreBLEU/BLEURT 直接连 `load_metric`。好处是同一指标只维护一份实现（前者），代价是 reward 与 metric 的取分下标耦合（`[0][0]` vs `[1]`——取决于该指标是否提供句子级分数，见 [metric.py:L189](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L189) BERTScore 给了 `(bert_scores, corpus)` 两种，而 [metric.py:L126](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L126) METEOR 只有 `(None, score)`）。

最后看 `reward.py` 自带的演示入口 [rl4lms/envs/text_generation/reward.py:L662-L679](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L662-L679)：

```python
predictions = "hello there general kenobi"
references = ["hello there general kenobi", "hello there!!"]
observation = Observation(
    None, None, None, None, None, predictions, references, None, None, None, None
)
reward_fn = MeteorRewardFunction()
print(reward_fn(None, None, observation, True))
```

它手工拼了一个只填 `context_text`（第 6 位）和 `target_or_reference_texts`（第 7 位）的假 Observation，直接调用奖励——**这就是不跑训练也能单测奖励函数的官方姿势**，本讲的实践会反复用到它。

#### 4.1.4 代码实践

**目标**：仿照 `RougeRewardFunction`/`MeteorRewardFunction` 的模板，实现一个包装 `SacreBLEUMetric` 的自定义奖励函数（注册为 `my_sacrebleu`），并用假 Observation 验证打分正确。

> 背景说明：reward.py 其实已有直连 `load_metric("sacrebleu")` 的 `SacreBleu`（注册 id 也是 `sacre_bleu`）。本实践故意改走"复用 metric.py 指标类"的包装路线，练的就是 4.1.1 的套路。

**步骤**：

1. 先跑通仓库自带演示（需要 u1-l1 的 `pip install -e .` 安装环境）：

   ```bash
   python rl4lms/envs/text_generation/reward.py
   ```

   注意两点：`load_metric`（`datasets==2.5.1`，见 [requirements.txt:L5](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/requirements.txt#L5)）首次使用会从 HuggingFace Hub 下载指标脚本，需要联网；末尾的 BERTScore/BLEURT 需要额外下载模型，失败不影响前面的轻量指标。

2. 在你自己的脚本（**示例代码**，不是仓库文件）中实现奖励类并注册：

   ```python
   # 示例代码
   from typing import Any, Dict
   from rl4lms.envs.text_generation.metric import SacreBLEUMetric
   from rl4lms.envs.text_generation.observation import Observation
   from rl4lms.envs.text_generation.registry import RewardFunctionRegistry
   from rl4lms.envs.text_generation.reward import RewardFunction


   class SacreBLEURewardFunction(RewardFunction):
       def __init__(self, **metric_args) -> None:
           super().__init__()
           self._metric = SacreBLEUMetric(**metric_args)   # 构造时建好指标对象

       def __call__(
           self,
           current_observation: Observation,
           action: int,
           next_observation: Observation,
           done: bool,
           meta_info: Dict[str, Any] = None,
       ) -> float:
           if done:
               # 套路三步：取文本 → 包列表 → batch-of-1 打分
               references = [next_observation.target_or_reference_texts]
               predicted = [next_observation.context_text]
               metric_dict = self._metric.compute(None, predicted, references)
               # SacreBLEUMetric 只有语料级分数（individual 为 None）→ 取 [1]
               return metric_dict["lexical/sacrebleu"][1]
           return 0


   RewardFunctionRegistry.add("my_sacrebleu", SacreBLEURewardFunction)
   ```

3. 用 `reward.py` `__main__` 的假 Observation 手法验证：

   ```python
   # 示例代码（续）
   obs = Observation(None, None, None, None, None,
                     "hello there general kenobi",
                     ["hello there general kenobi", "hello there!!"],
                     None, None, None, None)
   fn = RewardFunctionRegistry.get("my_sacrebleu", {})
   print("done 时:", fn(None, None, obs, True))    # 预期 ≈ 1.0（完全匹配）
   print("非 done:", fn(None, None, obs, False))   # 预期 0（稀疏）
   ```

**观察现象**：

- `done=False` 时打印 `0`——稀疏性由奖励函数自己保证；
- `done=True` 时应得到接近 1 的分数；
- 把 `context_text` 换成一句毫不相干的文本，分数应显著下降。

**预期结果**：完全匹配时 sacreBLEU=100 → 除以 100 后奖励为 1.0；不匹配文本的分数介于 0 与 1 之间。精确数值**待本地验证**。

**常见坑**：`compute` 的 `references` 参数必须是**列表的列表**（每条生成可配多条参考）。假 Observation 的 `target_or_reference_texts` 本身是列表，再包一层 `[...]` 才是正确形状——对照 [metric.py:L609-L611](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L609-L611)。

#### 4.1.5 小练习与答案

**练习 1**：`MeteorRewardFunction` 取分用 `metric_dict["lexical/meteor"][1]`，而 `PARENTRewardFunction` 用 `scores["table_to_text/parent_overall_f_score"][0][0]`。为什么一个取 `[1]`、一个取 `[0][0]`？

**答案**：`[0]` / `[1]` 对应 `BaseMetric` 约定的 `(句子级分数, 语料级分数)` 二元组。METEOR 的 HF 指标只给一个总分，句子级是 `None`，只能取 `[1]`；PARENT 的实现返回逐条 F 分数列表，奖励评的是单条样本，所以取第 0 条样本的分数 `[0][0]`。batch-of-1 时两种取法数值一致，但**如果哪天改成批量打分，`[1]` 会退化成"整批平均"**——这正是 4.3 节批式奖励必须重新设计取分方式的原因。

**练习 2**：`TER` 奖励为什么要写 `score = 1 - score`？如果忘了翻转会发生什么？

**答案**：TER 是翻译错误率，越低越好；奖励约定越大越好，方向相反，所以要取补。忘了翻转的话，模型会被激励生成**离参考越来越远**的文本——一个方向性 bug 就足以让整个训练南辕北辙，而且损失曲线看起来"完全正常"。

**练习 3**：为什么所有指标奖励都在 `__init__` 里创建 `self._metric`，而不是在 `__call__` 里临时 `load_metric`？

**答案**：构造函数只在装配时调用一次，而 `__call__` 每个 done 步都会调用。`load_metric`（以及 BERTScore/BLEURT 背后的模型加载）开销大且结果不变，放在 `__call__` 里会让训练慢到不可用。这也提示我们：自定义奖励里任何重资源（模型、大词表）都应初始化一次并复用。

### 4.2 奖励塑形函数

#### 4.2.1 概念说明

单一指标分数有个隐患：**指标会有盲区，而 RL 是最擅长钻空子的优化器**。

以 CommonGen 任务为例（给定一组概念词，生成包含它们的句子）：如果奖励只有 METEOR 分数，模型很容易学到一个作弊解——直接把 prompt 里的概念词**原样复读**出来（"generate a sentence with: dog, cat"），或者复述指令词 "generate"/"sentence"。这种输出的 METEOR 分不低（和参考有词重叠），任务却完全失败。

奖励塑形（reward shaping）就是在主奖励上**叠加一个辅助惩罚项**，把已知的作弊模式显式压下去：

\[ r = \underbrace{m(x)}_{\text{指标奖励}} + \underbrace{p(x)}_{\text{塑形惩罚}} \]

在 RL4LMs 里，塑形函数不是一个独立的配置块，而是主奖励的**一个字符串参数** `shaping_fn`——主奖励构造时从注册表把它解析成实例，done 时先算主分、再算塑形分、相加返回。

#### 4.2.2 核心流程

`shaping_fn` 的装配与调用链：

```
YAML:  reward_fn.args.shaping_fn: "common_gen_repeat_penalty"
  ↓ build_reward_fn（u1-l3 的工厂）
MeteorRewardFunction(shaping_fn="common_gen_repeat_penalty")
  ↓ 构造函数内
RewardFunctionRegistry.get("common_gen_repeat_penalty", {})
  → 拿到 CommonGenPenaltyShapingFunction 的实例
  ↓ 训练中 done 步
score = metric分数 + shaping_fn(prev_obs, action, next_obs, done, meta_info)
```

注意一个精妙之处：**塑形函数本身就是普通 `RewardFunction`**（同样的五输入契约），所以它能复用同一张注册表——注册表里存的类既可当主奖励也可当塑形函数，身份由"谁调用它"决定。

#### 4.2.3 源码精读

**CommonGenPenaltyShapingFunction**，[rl4lms/envs/text_generation/reward.py:L71-L95](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L71-L95)：

```python
if done:
    prompt_text = next_observation.prompt_or_input_text
    prefix = "generate a sentence with: "
    concept_n_grams = prompt_text.split(prefix)[1][:-1]

    if (
        concept_n_grams.lower() in next_observation.context_text.lower()
        or prefix in next_observation.context_text.lower()
        or "generate" in next_observation.context_text.lower()
        or "sentence" in next_observation.context_text.lower()
    ):
        penalty_score = -1
    else:
        penalty_score = 0
    return penalty_score
return 0
```

逐条解读：

- **`[:-1]` 剥掉概念串末尾的句号**：CommonGen 数据池用 `concept_end_token: '.'` 拼接概念词（见 [common_gen/t5_ppo.yml:L39-L44](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/common_gen/t5_ppo.yml#L39-L44)），prompt 形如 `generate a sentence with: dog cat.`；
- **四个泄漏检测**：概念词组原样出现、指令前缀出现、"generate"/"sentence" 字样出现——任一命中即罚 `-1`；
- **同样是稀疏的**：非 done 步一律 0，只在 episode 结束时对完整文本做一次判定。

**主奖励侧的接线**，以 `MeteorRewardFunction` 为例，[rl4lms/envs/text_generation/reward.py:L130-L136](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L130-L136)：

```python
from rl4lms.envs.text_generation.registry import RewardFunctionRegistry

self._shaping_fn = (
    RewardFunctionRegistry.get(shaping_fn, {})
    if shaping_fn is not None
    else shaping_fn
)
```

`Registry.get` 内部执行 `reward_cls(**kwargs)`（[registry.py:L138-L142](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L138-L142)），所以 `_shaping_fn` 拿到的是**实例**。done 时的叠加在 [reward.py:L154-L159](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L154-L159)：

```python
if self._shaping_fn is not None:
    aux_score = self._shaping_fn(
        current_observation, action, next_observation, done, meta_info
    )
    score = score + aux_score
```

`RougeRewardFunction`（[reward.py:L199-L204](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L199-L204)）、`RougeCombined`（[reward.py:L242-L247](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L242-L247)）的这段代码几乎逐字相同——**支持塑形是"复制粘贴级别"的模板代码**。

**YAML 里的真实用法**，[scripts/training/task_configs/common_gen/t5_ppo.yml:L7-L10](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/common_gen/t5_ppo.yml#L7-L10)：

```yaml
reward_fn:
  id: meteor
  args:
    shaping_fn: "common_gen_repeat_penalty"
```

同一文件 L11-L36 的注释里还列出了备选组合：`rouge_combined` + 塑形、`rouge` + 塑形、`spider` + **批式塑形** `common_gen_repeat_penalty_batched`——后者正是 4.3 节的主角之一。

值得留意的隐患（与 u2-l1 的"数据池 prompt 模板被硬编码依赖"一脉相承）：`prefix = "generate a sentence with: "` 是**硬编码**的，与 CommonGen 数据池的 `prefix` 参数构成隐式契约。给别的任务用这个塑形函数，prompt 里没有该前缀时 `split(prefix)[1]` 会直接 IndexError。

#### 4.2.4 代码实践

**目标**：给你在 4.1.4 写的 `SacreBLEURewardFunction` 接上塑形惩罚，验证"作弊文本被扣分、干净文本不受罚"。

**步骤**（**示例代码**）：

1. 给构造函数加 `shaping_fn` 参数（照抄 `MeteorRewardFunction` 的接线）：

   ```python
   def __init__(self, shaping_fn: str = None, **metric_args) -> None:
       super().__init__()
       self._metric = SacreBLEUMetric(**metric_args)
       from rl4lms.envs.text_generation.registry import RewardFunctionRegistry

       self._shaping_fn = (
           RewardFunctionRegistry.get(shaping_fn, {})
           if shaping_fn is not None
           else shaping_fn
       )
   ```

2. `done` 分支在 `return` 前叠加塑形分（照抄 [reward.py:L154-L159](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L154-L159)）：

   ```python
   reward = metric_dict["lexical/sacrebleu"][1]
   if self._shaping_fn is not None:
       aux = self._shaping_fn(current_observation, action,
                              next_observation, done, meta_info)
       reward = reward + aux
   return reward
   ```

3. 用两个假 Observation 对比验证。塑形函数要求 prompt 含 `generate a sentence with: ` 前缀：

   ```python
   # 示例代码
   from rl4lms.envs.text_generation.reward import CommonGenPenaltyShapingFunction

   shaping = CommonGenPenaltyShapingFunction()

   obs_bad = Observation(None, None, "generate a sentence with: dog, cat.",
                         None, None, "generate a sentence with: dog, cat.",
                         ["a dog chases a cat"], None, None, None, None)
   obs_good = Observation(None, None, "generate a sentence with: dog, cat.",
                          None, None, "a dog chases a cat",
                          ["a dog chases a cat"], None, None, None, None)

   print("作弊文本:", shaping(None, None, obs_bad, True))    # 预期 -1
   print("干净文本:", shaping(None, None, obs_good, True))   # 预期 0
   ```

4. 再把 `RewardFunctionRegistry.get("my_sacrebleu", {"shaping_fn": "common_gen_repeat_penalty"})` 拿到的实例对两个 Observation 各打一次分，对比有无塑形时的奖励差。

**观察现象**：作弊文本（复读 prompt）的塑形分为 `-1`，最终奖励 = 指标分 − 1，很可能为负；干净文本塑形分为 0，奖励不变。**塑形只改变作弊样本的排序，不动正常样本**。

**预期结果**：第 3 步打印 `-1` 与 `0`。第 4 步两组奖励的差恰好为 1。精确数值**待本地验证**。

**常见坑**：塑形分数没有被 clip 到 [0,1]——叠加后总奖励可以越界（甚至为负）。RL4LMs 不约束奖励范围，但 SB3 的 `norm_reward` / 优势归一化会统一处理尺度（u5-l3 再展开）。

#### 4.2.5 小练习与答案

**练习 1**：`shaping_fn` 在主奖励里是字符串还是实例？在哪一步完成转换？

**答案**：YAML 里写字符串；主奖励的**构造函数**里经 `RewardFunctionRegistry.get(shaping_fn, {})` 转成实例并缓存到 `self._shaping_fn`。转换只发生一次（装配时），训练中每步直接调用实例。

**练习 2**：塑形函数可以自己再嵌套一个塑形函数吗？从代码结构看为什么？

**答案**：结构上完全可以——`CommonGenPenaltyShapingFunction` 继承的正是 `RewardFunction`，与主奖励是同一个契约、同一张注册表，理论上没有阻止再挂一层 `shaping_fn` 的机制。但内置塑形函数没有实现这条接线，真要嵌套得自己加。这体现了"契约即接口"设计的扩展弹性。

**练习 3**：`CommonGenPenaltyShapingFunction` 为什么在 `done=False` 时也返回 0，而不是每步都检查？

**答案**：泄漏判定针对的是**完整生成文本**（`context_text` 只有到 episode 结束才完整），且主指标奖励本身是稀疏的——中间步总分已经是 0，塑形再返回非零反而会把稀疏奖励变成密集奖励，改变奖励结构。保持"done 时一次性判定"与主奖励的时间对齐。

### 4.3 批式奖励与 -inf 占位回填机制

#### 4.3.1 概念说明

现在回答本讲最有趣的问题：`BatchedRewardFunction` 为什么存在？

普通奖励的调用时机是 `env.step`——一次一个环境、一步一个动作。这对廉价的词面指标（ROUGE、METEOR）没问题，但对**两类奖励是灾难**：

1. **带神经网络/大模型的奖励**：意图分类器、BLEURT、BERTScore。它们的前向开销主要在模型调用上，逐条调用无法吃满 GPU 的批处理能力；
2. **天然按批设计的指标**：SPICE/CIDEr 这类图像描述指标内部要做跨样本的语料统计。

而 rollout 阶段（u5-l1 将精读）本来就是把 `n_envs` 个环境并行跑完一整段 episode 的——**一个 rollout 里的所有 (prompt, 生成文本) 都已经躺在 `TransitionInfo` 里了**，等 episode 结束后一次性喂给奖励函数才是自然姿势。

问题来了：`env.step` 必须当场返回一个 reward（gym 接口不许返回"待定"）。解法分两拍：

- **step 拍**：占位。检测到批式奖励函数，直接返回 `-inf`；
- **rollout 拍**：回填。整批 episode 结束后，把所有转移的文本收集起来、一次调用奖励函数、按位置把真分数写回每个转移。

`-inf` 而不是 `0` 的选择颇有讲究（`env.py:L132` 的注释只写了 `will be overridden later`，以下是笔者的解读）：0 是一个**合法**的奖励值，如果回填逻辑因故没执行，0 会静默混进训练信号，你永远发现不了；而 `-inf` 是"毒药值"，一旦漏回填，它会在 GAE、优势归一化或日志里立刻爆出 `-inf`/`nan`，让错误**显性失败**。占位值的本质是断言："这个数字绝对不该被当成真奖励使用"。

#### 4.3.2 核心流程

批式奖励的完整数据流：

```
rollout（alg_wrappers.generate_batch）
  ├─ 每步：alg 生成动作 → env.step(actions)
  │     └─ isinstance(reward_fn, BatchedRewardFunction)？
  │           ├─ 否 → 正常打分（4.1 套路）
  │           └─ 是 → reward = -inf（占位）
  │     └─ TransitionInfo(task_reward=-inf, total_reward=-inf+kl, info=...)
  ├─ 所有 episode 结束
  └─ _add_to_buffer
        └─ isinstance(reward_fn, BatchedRewardFunction)？
              └─ compute_batched_rewards(全部转移, reward_fn)
                    ├─ 收集每个转移的 prompt/gen/ref/done/meta_info
                    ├─ 一次调用：rewards = reward_fn(五个平铺列表)
                    └─ 逐转移回填：
                        task_reward  = rewards[i]
                        total_reward = rewards[i] + kl_reward[i]
        └─ （回填完毕后）才进入 1-D 扁平 buffer 与 GAE
```

**契约要点**（务必记住）：`compute_batched_rewards` 会把**全部**转移（含非 done 步）都收集起来传给奖励函数，因此**批式奖励函数必须返回与输入等长的分数序列，非 done 步填 0**。一旦长度对不上，回填用的 `zip` 会按位置错配——4.3.3 会看到仓库里恰好有一个内置类踩着这条线。

#### 4.3.3 源码精读

**第一站：占位的发生地**。[rl4lms/envs/text_generation/env.py:L118-L132](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L118-L132)：

```python
# compute reward
if not isinstance(self.reward_function, BatchedRewardFunction):
    reward = (
        None
        if self.reward_function is None
        else self.reward_function(
            previous_obs, action, self.__current_obs, done,
            self.__current_obs.meta_info,
        )
    )
else:
    reward = -inf  # will be overridden later
```

- `-inf` 来自文件第一行 `from cmath import inf`（[env.py:L1](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L1)），即 Python 的负无穷浮点数；
- **判定完全靠 `isinstance`**：同一个 `reward_function` 对象在 env 和 rollout 两端各查一次类型，两端必须一致——它们查的都是同一个 ABC `BatchedRewardFunction`，所以天然一致；
- 普通分支里 `reward_function is None` 时返回 `None`——这给了"无奖励纯 KL 训练"一类用法留了口子（但 rollout 侧对 `None` 的处理需另行确认，待确认）。

**第二站：占位值的去向**。rollout 循环里 [rl4lms/envs/text_generation/alg_wrappers.py:L241-L261](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L241-L261)：

```python
new_obs, rewards, dones, infos = self.env.step(actions)
...
total_rewards = rewards + kl_rewards.cpu().numpy()    # -inf + kl = -inf
...
transtion = TransitionInfo(
    ...
    task_reward=rewards[env_ix],       # 占位值先入转移
    total_reward=total_rewards[env_ix],
    ...
    kl_reward=kl_rewards.cpu().numpy()[env_ix],
    info=infos[env_ix],
)
```

此时 `TransitionInfo`（定义在 [alg_wrappers.py:L26-L40](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L26-L40)）里 `task_reward` 和 `total_reward` 都是 `-inf`，但 `kl_reward`、`info` 里都是真值。`info` 字典（prompt、生成文本、参考文本，见 [env.py:L135-L142](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L135-L142)）就是稍后回填时要用的"原料包"。

**第三站：回填本体**。[rl4lms/envs/text_generation/alg_wrappers.py:L57-L88](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L57-L88)：

```python
def compute_batched_rewards(episode_wise_transitions, reward_fn):
    # first collect all the prompts, ref and gen texts
    prompts, reference_texts, generated_texts = [], [], []
    is_dones, indices, meta_infos = [], [], []
    for env_ix, transitions in enumerate(episode_wise_transitions):
        for trans_ix, transition in enumerate(transitions):
            ...
            prompts.append(info["prompt_text"])
            reference_texts.append(info["reference_text"])
            generated_texts.append(info["output"])
            is_dones.append(done)
            meta_infos.append(info["meta_info"])
            indices.append((env_ix, trans_ix))

    # compute rewards all at once
    rewards = reward_fn(prompts, generated_texts, reference_texts,
                        is_dones, meta_infos)

    # override the rewards in transitions
    for (env_ix, trans_ix), reward in zip(indices, rewards):
        episode_wise_transitions[env_ix][trans_ix].task_reward = reward
        episode_wise_transitions[env_ix][trans_ix].total_reward = (
            reward + episode_wise_transitions[env_ix][trans_ix].kl_reward
        )
```

三个关键点：

- **收集范围是全部转移**（不只是 done 步），`indices` 记录每条分数的 (env, step) 坐标；
- **一次调用**打完整批——这就是批式的全部收益；
- **`zip(indices, rewards)` 按位置配对**：奖励函数返回多长，就回填前多少条。长度一致时正确；**长度不足时，前 k 条转移会被错误地填上别处的分数，其余永远停在 `-inf`**。这是批式契约最脆的地方。

**第四站：触发时机**。[rl4lms/envs/text_generation/alg_wrappers.py:L290-L295](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L290-L295)：

```python
def _add_to_buffer(self, rollout_buffer, episode_wise_transitions, rollout_info):
    # if the reward function is batchable, we override the rewards here
    if isinstance(self.reward_fn, BatchedRewardFunction):
        compute_batched_rewards(episode_wise_transitions, self.reward_fn)
```

回填发生在"episode 级转移列表 → 1-D 扁平 rollout buffer"的**临界点之前**：先修好分数，再进 buffer、算 GAE。顺序保证了 buffer 里永远不会有 `-inf`。

**第五站：契约的正反两例**。

正面——[LearnedBatchedRewardFunction，rl4lms/envs/text_generation/reward.py:L318-L367](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L318-L367)：

```python
rewards = torch.zeros(len(prompt_texts))     # 先建全 0（长度对齐！）
...
if done:
    gens.append(...); indices_with_done.append(ix)
...
rewards[indices_with_done] = scores          # 只改 done 下标
return rewards
```

先 `zeros(len(输入))` 保证长度，再只对 done 下标写真分数、其余保持 0——**0 正是稀疏奖励下非 done 步的合法值**。`SpiderRewardFunction`（[reward.py:L371-L434](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L371-L434)，SPICE + CIDEr 加权，[L420-L422](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L420-L422)）和 `IntentAccuracy`（[reward.py:L608-L659](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L608-L659)，[L632](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L632) 同样 `np.zeros(len(gen_texts))`）都遵守同一写法。

反面——[BatchedCommonGenPenaltyShapingFunction，rl4lms/envs/text_generation/reward.py:L98-L123](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L98-L123)：

```python
scores = []
for done, prompt_text, gen_text in zip(dones, prompt_texts, gen_texts):
    if done:
        ...
        scores.append(penalty_score)
return scores          # 长度 = done 条数，不是输入长度！
```

它**只对 done 条目追加**，返回列表比输入短。当它作为 `SpiderRewardFunction` 的 `shaping_fn` 被调用时（[reward.py:L424-L432](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L424-L432)，与 `indices_with_done`、done-only 分数一起 `zip`）三个列表都是"done-only"长度，对得上；但假如有人把它直接配成 `reward_fn.id`（它确实注册在 [registry.py:L128](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L128)），`compute_batched_rewards` 传给它的是**全部**转移，返回的短列表会在 `zip(indices, rewards)` 处错位回填。结论：**"done-only 返回"的写法只能当塑形函数用；当主奖励必须返回全长度**。写自己的批式奖励时，永远从 `zeros(len(...))` 开始。

#### 4.3.4 代码实践

**目标**：为 4.1.4 的 SacreBLEU 奖励写一个批式版本，遵守长度对齐契约；然后在 `TextGenEnv.step` 上亲眼看到 `-inf` 占位。

**步骤**：

1. 实现批式版本（**示例代码**）。注意 4.1.5 练习 1 埋的伏笔在这里兑现：批量打分时 `SacreBLEUMetric` 只有**语料级**分数（句子级为 `None`），无法给每条 done 样本不同的分——示例中把这个限制显式写出来：

   ```python
   # 示例代码
   from typing import Any, Dict, List
   from rl4lms.envs.text_generation.metric import SacreBLEUMetric
   from rl4lms.envs.text_generation.reward import BatchedRewardFunction


   class BatchedSacreBLEURewardFunction(BatchedRewardFunction):
       def __init__(self, **metric_args) -> None:
           super().__init__()
           self._metric = SacreBLEUMetric(**metric_args)

       def __call__(
           self,
           prompt_texts: List[str],
           gen_texts: List[str],
           ref_texts: List[List[str]],
           dones: List[bool],
           meta_infos: List[Dict[str, Any]] = None,
       ) -> List[float]:
           # 契约：长度必须等于输入，非 done 一律 0
           rewards = [0.0] * len(gen_texts)
           done_ixs = [ix for ix, d in enumerate(dones) if d]

           if len(done_ixs) > 0:
               done_gens = [gen_texts[ix] for ix in done_ixs]
               done_refs = [ref_texts[ix] for ix in done_ixs]
               metric_dict = self._metric.compute(None, done_gens, done_refs)
               # 限制说明：sacreBLEU 只有语料级分数（individual=None），
               # 批量时所有 done 样本只能共享同一个（均值）分数。
               # 需要逐条分数时，应换用提供 individual 分数的指标
               # （如 metric.py 的 BERTScoreMetric），或退回非批式实现。
               corpus_score = metric_dict["lexical/sacrebleu"][1]
               for ix in done_ixs:
                   rewards[ix] = corpus_score
           return rewards


   from rl4lms.envs.text_generation.registry import RewardFunctionRegistry
   RewardFunctionRegistry.add("my_sacrebleu_batched", BatchedSacreBLEURewardFunction)
   ```

2. 构造一个使用批式奖励的 `TextGenEnv`，随机步进，观察 reward（**示例代码**）：

   ```python
   # 示例代码
   import random
   from transformers import AutoTokenizer
   from rl4lms.envs.text_generation.env import TextGenEnv
   from rl4lms.envs.text_generation.test_datapool import TestTextGenPool

   tokenizer = AutoTokenizer.from_pretrained("gpt2")   # 需联网/本地缓存
   pool = TestTextGenPool.prepare(split="train",
                                  prompt="generate a sentence with: dog, cat")
   samples = [pool[ix] for ix in range(len(pool))]      # [(sample, 1.0), ...]

   env = TextGenEnv(
       tokenizer=tokenizer,
       reward_function=BatchedSacreBLEURewardFunction(),
       samples=samples,
       max_episode_length=10,
       terminate_on_eos=True,
   )

   obs = env.reset()
   random.seed(0)
   for t in range(10):
       action = random.randrange(0, tokenizer.vocab_size)
       obs, reward, done, info = env.step(action)
       print(f"step {t}: reward={reward}, done={done}")
       if done:
           break
   ```

3. 对照实验：把 `reward_function` 换成 4.1.4 的 `SacreBLEURewardFunction()`（非批式），重跑一遍，对比 reward 打印值。

**观察现象**：

- 第 2 步中**每一步** `reward` 都打印 `-inf`——你的批式函数一次都没被 `env.step` 调用，它只负责占位。这正是 `env.py:L119` 的 `isinstance` 分支；
- `done=True` 的那一步 reward 依然是 `-inf`（占位与 done 无关）；
- 第 3 步对照实验里，非 done 步打印 `0`（稀疏），若随机动作恰好抽到 EOS 且 `terminate_on_eos=True`，done 步会打印一个真分数。

**预期结果**：批式版每步 `-inf`；非批式版非 done 步为 `0`。由于随机动作几乎不会恰好抽中 EOS，两种情况大概率都走"步数上限终止"路径。完整回填路径（`-inf` → 真分数）需跑真实训练（n_envs、策略、rollout 全套），留待 u5-l1 的实践中验证，此处**待本地验证**。

**常见坑**：`TestTextGenPool`（即 `dummy_pool`，[test_datapool.py:L4-L12](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_datapool.py#L4-L12)）的样本 `references=[]`——用它做**指标**奖励的端到端训练会因空参考而报错；本实践不受影响，因为占位模式下奖励函数根本不被调用。

#### 4.3.5 小练习与答案

**练习 1**：如果把 `BatchedCommonGenPenaltyShapingFunction` 直接配置为 `reward_fn.id`，`compute_batched_rewards` 里会发生什么？

**答案**：它返回的列表只含 done 条目的分数（长度 < 输入长度），`zip(indices, rewards)` 按位置配对时会把前 k 条转移（无论是否 done）错误地填上这些分数，没被覆盖到的转移则永远保持 `-inf` 并流入 buffer，引发 nan/异常。它注册在 `RewardFunctionRegistry` 里的正确用法是当 `SpiderRewardFunction` 的 `shaping_fn`（`spider` 内部把三个 done-only 列表 `zip` 在一起，长度恰好一致）。

**练习 2**：占位值为什么选 `-inf` 而不是 `0` 或 `None`？

**答案**：`0` 是合法奖励（稀疏奖励的中间步本来就是 0），回填失败时它会静默混入训练信号，无法察觉；`None` 无法与 KL 奖励相加（[alg_wrappers.py:L248](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L248) 的 `rewards + kl_rewards` 会当场 TypeError）。`-inf` 是"毒药值"：可参与算术（`-inf + kl = -inf`）、又绝不可能被误认为真奖励，漏回填必在后续爆出显性错误。（对 `-inf` 动机部分为笔者解读，代码注释仅写 `will be overridden later`。）

**练习 3**：回填时 `total_reward` 为什么重算为 `reward + kl_reward`，而不是直接把 `rewards` 写进去？

**答案**：总奖励的定义是"任务奖励 + KL 奖励"（u1-l1 讲过 KL 惩罚在算法层逐步计算）。占位阶段 `total_reward` 是 `-inf + kl = -inf`；回填时任务分换真值，KL 分保留真值，两者相加恢复正确定义。回填代码 [alg_wrappers.py:L82-L87](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L82-L87) 同时重写这两个字段，正是为了保证 `task_reward`（进 `ep_rew` 日志）与 `total_reward`（进 GAE）口径一致。

## 5. 综合实践

**任务：把本讲三件套串成一条可复用的自定义奖励流水线**——"指标奖励 + 塑形 + 批式版本"，全程不依赖大型数据集。

1. **整理代码**：把 4.1.4、4.2.4、4.3.4 的成果合并进一个模块 `my_rewards.py`（放在你自己维护的目录，不动仓库源码）：
   - `SacreBLEURewardFunction`（非批式，支持 `shaping_fn`）；
   - `BatchedSacreBLEURewardFunction`（批式，长度对齐）；
   - 两行 `RewardFunctionRegistry.add(...)`。
2. **离线单测**（不跑训练）：写一个 `python my_rewards.py` 可执行的自测入口——仿照 [reward.py:L662-L679](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L662-L679) 的 `__main__` 风格，对三个断言各打印一条结果：
   - 非批式：done 时分数 ∈ [0,1]、非 done 为 0、带 `shaping_fn` 时作弊文本被扣 1 分；
   - 批式：输入 4 条转移（仅第 4 条 done）时，返回长度必须为 4 且前三条为 0；
   - 注册表：`RewardFunctionRegistry.get("my_sacrebleu", {})` 能拿回可调用实例。
3. **环境行为验证**：用 4.3.4 第 2 步的脚本确认 `-inf` 占位。
4. **（可选，进阶）接入真实训练**：参考 u2-l1 的 `MyDataPool` 实践，自备 10~20 条带参考答案的样本（例如把一句话任务写成"prompt=指令、references=2~3 条可接受答案"）做一个数据池并注册；复制 [scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml) 为新配置，把 `reward_fn.id` 换成 `my_sacrebleu`（或 `my_sacrebleu_batched`），`n_iters` 调到 2~3，跑通后打开结果目录的 `rollout_info.jsonl` 检查 `ep_rew` 字段存在且非 `-inf`/nan。

验收标准：离线单测全部通过即达标；第 4 步跑通则说明你已具备"从奖励到训练"的完整接线能力。运行环境数值**待本地验证**。

## 6. 本讲小结

- **指标奖励的通用套路**：构造时建好指标对象 → done 时从 `Observation` 取生成文本与参考文本 → 包成 batch-of-1 调 `BaseMetric.compute` → 按 `(句子级, 语料级)` 约定取分（batch 为 1 时二者相等）→ 非 done 一律返回 0。`reward.py` 十余个奖励类共用这副骨架，差异只在指标种类与取分下标。
- **方向与尺度要自己校准**：TER 是错误率需取补（`1 - score`）；HF 指标普遍是百分制需除以 100——包装指标前先确认"越大越好"。
- **奖励塑形**：主奖励通过 `shaping_fn` 字符串参数从同一张 `RewardFunctionRegistry` 解析出辅助惩罚实例，done 时叠加；`CommonGenPenaltyShapingFunction` 用 -1 惩罚"复读概念词/指令词"的作弊模式，且塑形函数与主奖励共用五输入契约。
- **批式奖励的两拍设计**：`env.step` 对 `BatchedRewardFunction` 实例返回 `-inf` 占位（`env.py:L119-L132`），rollout 收完整批 episode 后由 `compute_batched_rewards` 一次调用、按 (env, step) 坐标回填 `task_reward` 并重算 `total_reward = task + kl`（`alg_wrappers.py:L57-L88`），回填完毕才进 buffer 算 GAE。
- **长度对齐是批式契约的命门**：奖励函数必须返回与输入等长的序列、非 done 填 0（`zeros(len(...))` 起手）；"done-only 返回"的 `BatchedCommonGenPenaltyShapingFunction` 只能当塑形函数，直接当主奖励会在 `zip` 处错位。
- **奖励与评估共用指标层**：`metric.py` 的 `BaseMetric` 实现既被 `reward.py` 包装成训练信号，也被下一讲的评估管线用来选最优 checkpoint——一份代码、两种消费方式。

## 7. 下一步学习建议

本讲把"奖励从哪来"讲完了，接下来两条路自然展开：

1. **u3-l3（下一讲）：评估指标与验证管线**——同样一批 `BaseMetric`，换一个消费方：`evaluate_on_samples` 如何批量生成、逐指标计算并落盘 `val_split_metrics.jsonl`。你会看到本讲刻意回避的"语料级分数 ≠ 句子级分数"问题在评估侧如何被正确处理（逐条分数列表才是选模型的依据），以及后处理器（post processor）如何把生成文本修剪后再打分。
2. **u3-l4：学习型奖励与偏好奖励模型**——`LearnedRewardFunction`/`LearnedBatchedRewardFunction`（本讲 4.3.3 已打照面）与 `CommonGenPrefRM`：当"好"无法用规则指标定义时，用一个训出来的分类器/偏好模型当奖励，以及它是如何把偏好分、METEOR 与概念惩罚组合成批式奖励的。

若想立刻看到本讲的批式回填在真实训练里跑起来，可以预习 u5-l1（rollout 主链路精读）——`generate_batch` → `_add_to_buffer` 的完整调用序正是 `-inf` 被"治好"的地方。
