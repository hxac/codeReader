# u7-l1 Beam Search 算法实现

## 1. 本讲目标

在 u3-l6 里我们已经走完了 `OLMo.forward` 全流程，并留下了悬念：`generate` 是「三个推理开关（`use_cache` / `past_key_values` / `last_logits_only`）与 beam search 的总装」。本讲就打开这个总装的算法内核——`olmo/beam_search.py`，一个自包含的、改编自 AllenNLP 的束搜索实现。

学完本讲，你应当能够：

1. 读懂 `BeamSearch.search` 的状态机主循环：束（beam）如何扩展、重组、提前终止，以及那个贯穿全过程的**状态字典**如何跟随幸存束被搬运（这正是 KV Cache 能接入的机制）。
2. 说清 `Sampler` 家族的分工：节点级采样（`sample_nodes`）与束级采样（`sample_beams`）两级各自由谁负责，`Deterministic` / `Multinomial` / `TopK` / `TopP` / `Gumbel` 五种采样器分别怎么做。
3. 掌握两类可插拔组件：`FinalSequenceScorer`（最终打分，含长度归一化）与 `Constraint`（约束，重点是 `RepeatedNGramBlockingConstraint` 的 n-gram 重复拦截）。
4. 不依赖任何模型，用一个「玩具转移矩阵」直接驱动 `BeamSearch` 做实验——本讲所有代码实践都不需要 GPU 和真实模型。

## 2. 前置知识

本讲只需要很少的深度学习知识，但以下几个概念要先对齐：

- **自回归生成**：语言模型逐个 token 生成文本。每一步给定已生成的前缀 \( y_{1:t-1} \)，模型输出下一个 token 的概率分布 \( p(y_t \mid y_{1:t-1}) \)。整句概率按链式法则分解：

  \[ p(y_1, \dots, y_T) = \prod_{t=1}^{T} p(y_t \mid y_{<t}) \]

  取对数后变成「逐 token 的 log 概率求和」，这也是束搜索打分的基础。
- **贪心解码 vs 束搜索**：贪心每步只选概率最高的 1 个 token，一旦某步选错就永远错下去。束搜索同时保留 \( k \) 条（`beam_size` 条）最优候选路径，每步从所有候选的扩展里再选出全局最优的 \( k \) 条，本质是把「宽度为 \( k \) 的搜索树」逐步前推。
- **log 概率与 −inf**：概率 0 取 log 得 \( -\infty \)。本讲的玩具矩阵里大量出现 `log(0)`，代码对「被禁止的候选」统一用 `torch.finfo(dtype).min`（float 可表示的最小值）而非 −inf，原因在 u3-l3 讲过：两个 −inf 相加会产生 NaN，而两个 `finfo.min` 相加仍是有限值。
- **张量操作三件套**：`torch.topk`（取前 k 大）、`torch.gather`（按索引取值）、`reshape/view`（维度重排）。`BeamSearch` 的全部「重组」操作只靠这三件套完成。
- **状态字典（回顾 u3-l6）**：`generate` 把每层的 KV Cache 展平成 `past_key_i` / `past_value_i` 张量塞进一个 dict，作为束搜索的 `state`。束搜索本身不关心 dict 里装的是什么，它只要求每个值是第 0 维等于「组大小」的张量——这条契约就是本讲 4.1 节的主角。

## 3. 本讲源码地图

| 文件 | 作用 |
| --- | --- |
| [olmo/beam_search.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py) | 全部算法所在，自包含（只依赖 torch 和标准库），文件头注明改编自 AllenNLP：[olmo/beam_search.py:1-4](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L1-L4)。全文 1078 行，按顺序是：类型别名 → Sampler 家族 → FinalSequenceScorer → Constraint → BeamSearch。 |
| [tests/beam_search_test.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae956/tests/beam_search_test.py) | 用「6 词表玩具转移矩阵」对束搜索做全覆盖测试。本讲所有实践任务的预期结果都出自这里的断言，可以把它当作官方算例手册。 |
| [olmo/model.py:35](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L35) | `from .beam_search import BeamSearch, Constraint, FinalSequenceScorer, Sampler`——模型侧对 beam_search 的唯一引用点。 |
| [olmo/model.py:1603-1728](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1603-L1728) | `OLMo.generate`：构造 `BeamSearch` 并把 KV Cache 展平进 state。本讲只指路，下一讲（u7-l2）精读。 |
| [pyproject.toml:163-168](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/pyproject.toml#L163-L168) | pytest 配置 `python_classes = ["Test*", "*Test"]`，解释了为什么测试类叫 `BeamSearchTest`（而非 `TestBeamSearch`）也能被收集。 |

一个重要的学习技巧：`beam_search.py` 是 OLMo 中少数**完全不依赖项目其他模块**的文件，你可以把它单独抽出来读、单独做实验。测试文件同样如此——它用一个 6×6 的转移矩阵充当「假语言模型」：

- 词表只有 6 个「token」：`START=0`、`1`、`2`、`3`、`4`、`END=5`；
- 「模型」就是查表：给定上一个 token，返回下一 token 的概率分布（见 [tests/beam_search_test.py:20-29](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/beam_search_test.py#L20-L29) 的 `transition_probabilities`，它定义了一条链 `START → 1 → 2 → 3 → 4 → END`，加上 START 行的多路分支）。

## 4. 核心概念与源码讲解

本讲按三个最小模块展开：**BeamSearch**（主循环与束重组）、**Sampler 家族**（两级采样）、**约束与打分**。

### 4.1 BeamSearch：束搜索主循环

#### 4.1.1 概念说明

`BeamSearch` 解决的问题是：在自回归解码中，贪心只走一条路，而穷举所有路径是词表大小的指数级 \( V^T \)（\( V \) 是词表大小，\( T \) 是生成长度）。束搜索取折中：每步只维护 \( k \) 条当前累积 log 概率最高的路径（称为「束」），每条束再各自扩展出若干候选，然后从全部 \( k \times \text{per\_node\_beam\_size} \) 个候选中重新选出 \( k \) 条。

\[ \ell(y_{1:t}) = \ell(y_{1:t-1}) + \log p(y_t \mid y_{1:t-1}) \]

即束的累积分数是逐 token log 概率的**累加**——这也是 `FinalSequenceScorer` 默认实现的含义（见 4.3 节）。

OLMo 的 `BeamSearch` 把「怎么算下一步分布」完全外置：它不认识语言模型，只接收一个 `step` 函数。这个设计让解码算法与模型彻底解耦，也让它可测（玩具矩阵）可复用。

#### 4.1.2 核心流程

先看两个关键类型别名（[olmo/beam_search.py:29-41](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L29-L41)）：`StateType` 是 `Dict[str, torch.Tensor]`（状态字典）；`step` 函数接受 `(上一批预测的 token id, 状态字典[, 时间步])`，返回 `(下一 token 的 log 概率 (组大小, V), 新状态字典)`。其中「组大小」= `batch_size`（第一步）或 `batch_size × beam_size`（主循环中）。

主循环 `_search` 的流程（伪代码）：

```text
第一步（循环外）:
    log_probs ← step(初始预测, 初始状态)          # (batch, V)
    采样器初始化 sampler.init_state(...)
    应用约束、min_steps 屏蔽 end
    初始束 ← sample_beams(log_probs, beam_size)   # 取前 k 个 token 作为 k 条束
    状态字典从 (batch, *) 平铺复制到 (batch*beam, *)   # 每条束一份
    预制一张「end 后分布」：只有 end 的 log 概率为 0，其余全为 finfo.min

主循环（最多 max_steps - 1 轮）:
    若上一轮所有束都选了 end → 提前退出
    log_probs ← step(上一轮 token 展平后的 (batch*beam,), 状态)   # (batch*beam, V)
    应用约束（改写 log_probs）
    若还没到 min_steps → 把 end 列改成 finfo.min
    已结束的束 → 整行替换成「end 后分布」（torch.where）
    每条束内 sample_nodes 选 per_node_beam_size 个候选 token
    候选分数 = 束的累积 log 概率 + 该 token 的 log 概率
    把 (batch*beam, per_node) 重排成 (batch, beam*per_node)
    sample_beams 从中选出前 beam_size 条 → 新的 k 条束
    backpointer ← 候选下标 整除 per_node_beam_size   # 每条新束来自哪条父束
    状态字典按 backpointer 沿束维度 gather   # 状态跟随幸存束重组
    约束状态同步更新

收尾:
    沿 backpointer 回溯重建完整序列（从最后一步往前）
    用 final_sequence_scorer 对 k 条序列打分
    按分数从高到低排序后返回
```

用玩具矩阵手动推演一遍（`beam_size=2`，取自测试 `test_take_repeated_ngram_step` 的算例，见 [tests/beam_search_test.py:594-658](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/beam_search_test.py#L594-L658)，该矩阵鼓励产生重复 n-gram `1 → 3 → 1 → 3`）：

| 步骤 | 幸存束（概率） | 落选者 |
| --- | --- | --- |
| 1 | 1.0: [1] | — |
| 2 | 0.6: [1,3]；0.4: [1,2] | 1e-9: [1,END] |
| 3 | 0.6: [1,3,1]；0.4: [1,2,3] | 1e-9 级别的 [1,3,END]、[1,2,END] |
| 4 | 0.4: [1,2,3,1]；0.36: [1,3,1,3] | 0.24: [1,3,1,2] 及两条 END 路径 |
| 5 | 0.36: [1,3,1,3,1]；0.24: [1,2,3,1,3] | — |

注意第 4 步：候选 `[1,3,1,2]`（0.24）虽然比 `[1,2,3,1]`（0.4）低，但两条束是**各自独立**保留的——束搜索只要求每轮结束后全局前 k 条，不保证找到全局最优解。这个算例将在 4.3 节加约束后再次出现。

#### 4.1.3 源码精读

**构造器与默认值**（[olmo/beam_search.py:688-719](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L688-L719)）——先做参数校验（`max_steps`、`beam_size`、`per_node_beam_size` 必须为正，`0 ≤ min_steps ≤ max_steps`），再落默认值：`per_node_beam_size` 缺省取 `beam_size`；`sampler` 缺省为 `DeterministicSampler()`；`final_sequence_scorer` 缺省为 `SequenceLogProbabilityScorer()`；`constraints` 缺省为空列表。文档注释里特别提到把 `per_node_beam_size` 设成小于 `beam_size` 的值可以增加搜索多样性（引用 Freitag & Al-Onaizan 2017 的束搜索策略论文）。

**search：step 函数的签名自适应**（[olmo/beam_search.py:749-811](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L749-L811)）——`search()` 是公开入口，它用 `inspect.signature` 检查 step 函数有几个参数：少于 3 个（即不带 `timestep`）就自动包一层丢弃时间步参数的壳，再交给 `_search`。所以两种签名的 step 函数都能用，测试里两种都验证过：[tests/beam_search_test.py:145-147](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/beam_search_test.py#L145-L147)。

**_search 第一步**（[olmo/beam_search.py:819-898](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L819-L898)）——为什么第一步在循环外？注释（[olmo/beam_search.py:832-837](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L832-L837)）解释：第一步是从**单个**输入扩展出 `beam_size` 个输出，而循环内是从 `beam_size` 个扩展出 `beam_size²`（束 × 每束候选）再选回 `beam_size`。随后的关键准备：

- 校验 `per_node_beam_size` 不超过词表大小，否则抛 `ValueError`（[olmo/beam_search.py:843-849](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L843-L849)），对应测试 `test_catch_bad_config`。
- 若 `min_steps ≥ 1`，先把 end 列改写成 `finfo.min` 防止序列过早结束（[olmo/beam_search.py:863-867](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L863-L867)）。
- 若 `beam_size=1` 且第一步就选中 end，直接返回并发出「空序列」警告（[olmo/beam_search.py:877-883](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L877-L883)）。
- 预制「end 后分布」`log_probs_after_end`（[olmo/beam_search.py:892-898](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L892-L898)）：形状 `(batch*beam, V)`，全部填 `finfo.min`，只有 end 列为 0.0——它的用途见下。

**主循环：候选扩展与选择**（[olmo/beam_search.py:906-1013](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L906-L1013)）。逐段看：

- **提前终止**：若上一轮所有束的 token 都是 end，直接 break（[olmo/beam_search.py:910-913](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L910-L913)）。
- **end 冻结**：`torch.where` 把「上一轮已选中 end 的束」的整行分布替换成 `log_probs_after_end`（[olmo/beam_search.py:937-951](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L937-L951)）。效果是已结束的束永远只能再「选」end，且该步 log 概率为 0，**累积分数不再变化**——束被冻结在结束状态，占一个名额始终留在前 k 里。
- **节点级采样**：`sample_nodes` 从每条束的 V 维分布里选出 `per_node_beam_size` 个候选 token（[olmo/beam_search.py:953-956](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L953-L956)），由 4.2 节的采样器完成。
- **分数累加与重排**：把上一轮的束分数广播成 `(batch*beam, per_node)` 与候选 log 概率相加（[olmo/beam_search.py:958-969](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L958-L969)），再 reshape 成 `(batch, beam*per_node)`（[olmo/beam_search.py:971-979](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L971-L979)）——注意这里的内存布局：候选下标 = `束编号 × per_node_beam_size + 束内候选编号`。
- **束级采样**：`sample_beams` 从 `beam*per_node` 个候选里选出前 `beam_size` 条（[olmo/beam_search.py:981-987](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L981-L987)）。
- **backpointer**：候选下标对 `per_node_beam_size` 做截断整除得到父束编号（[olmo/beam_search.py:998-1004](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L998-L1004)），注释说明了这正是上一条的布局决定。
- **状态重组**：`_update_state` 按下标 gather 状态字典（[olmo/beam_search.py:1006-1008](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L1006-L1008)）；约束状态同步更新（[olmo/beam_search.py:1010-1013](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L1010-L1013)）。

**状态字典的两次搬运**——这是本模块最重要、也是下一讲 `generate` 能工作的机制根基：

- 初始平铺（[olmo/beam_search.py:1047-1060](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L1047-L1060)）：`unsqueeze(1).expand(batch, beam, ...).reshape(batch*beam, ...)`，即把 batch 维的每一行**连续复制 beam_size 份**——第一步之后每条束持有相同的初始状态。测试 `test_finished_state`（[tests/beam_search_test.py:149-180](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/beam_search_test.py#L149-L180)）精确断言了这个复制行为。
- 束重组（[olmo/beam_search.py:1062-1078](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L1062-L1078)）：把状态 reshape 成 `(batch, beam, ...)`，沿束维度（dim=1）按 backpointer gather，再摊平——第 \( i \) 条新束的状态取自其父束的整行状态。对 KV Cache 而言，这意味着「第 \( i \) 条新束继续用父束的 past_key/past_value 做增量解码」，全部是纯张量操作，束搜索对「状态是什么」一无所知。

**序列回溯与最终排序**（[olmo/beam_search.py:1029-1045](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L1029-L1045)）：每轮只存了 `(batch, beam)` 的当轮 token 和 backpointer，完整序列需要回溯。`_reconstruct_sequences`（[olmo/beam_search.py:721-747](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L721-L747)）从最后一步开始，用 backpointer 逐级 gather 上一步的 token，得到从新到旧的片段列表，最后 `reversed` + `cat` 拼成 `(batch, beam, 实际步数)`。最终用 `final_sequence_scorer` 打分并降序排序，保证最优序列在下标 0。

**一个已知边界情况**：若 step 函数返回的分布里有效（非零概率）转移数少于 `beam_size`，`topk` 会把 log 概率为 `-inf` 的候选也捞进束里，最终可能返回 `-inf` 分数的序列。`search` 的文档注释专门提醒了这一点（[olmo/beam_search.py:763-770](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L763-L770)），未启用约束时主循环结束后还会发 `RuntimeWarning`（[olmo/beam_search.py:1015-1027](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L1015-L1027)），对应测试 `test_warn_for_bad_log_probs`。

#### 4.1.4 代码实践

**实践目标**：不依赖模型，用一个固定构造的转移矩阵充当「假语言模型」，驱动 `BeamSearch` 跑 `beam_size=3` 的搜索，并对照测试断言验证你理解的搜索路径。

**操作步骤**（以下为示例代码，转移矩阵直接取自测试文件）：

```python
# 示例代码（建议保存为 /tmp/beam_demo.py，需先 pip install -e .[all] 安装项目）
import torch
from olmo.beam_search import BeamSearch

transition = torch.tensor(
    [  # START  1    2    3    4   END
        [0.0, 0.4, 0.3, 0.2, 0.1, 0.0],  # START -> 多路分支
        [0.0, 0.0, 1.0, 0.0, 0.0, 0.0],  # 1 -> 2（确定性）
        [0.0, 0.0, 0.0, 1.0, 0.0, 0.0],  # 2 -> 3
        [0.0, 0.0, 0.0, 0.0, 1.0, 0.0],  # 3 -> 4
        [0.0, 0.0, 0.0, 0.0, 0.0, 1.0],  # 4 -> END
        [0.2, 0.1, 0.2, 0.2, 0.2, 0.1],  # END -> （无所谓，束冻结后不会真正用到）
    ]
)

def step(last_predictions: torch.Tensor, state: dict, timestep: int):
    # 「假模型」：按上一个 token 查表得到下一 token 的 log 概率
    rows = torch.stack([transition[t.item()] for t in last_predictions])
    return torch.log(rows), state

bs = BeamSearch(end_index=5, max_steps=10, beam_size=3)
preds, scores = bs.search(torch.tensor([0]), {}, step)
print("predictions =", preds)          # 形状 (1, 3, 5)
print("scores(exp) =", scores.exp())   # 形状 (1, 3)
```

再试两个变体：把 `max_steps` 改成 3（`BeamSearch(5, max_steps=3, beam_size=3)`）观察提前截断；把 `beam_size` 改成 1 观察贪心退化。

**需要观察的现象**：

1. 三条束分别走 `1→2→3→4→END`、`2→3→4→END→END`、`3→4→END→END→END`——首 token 的概率排序（0.4 / 0.3 / 0.2）决定了三条束的「起点」，此后每条束沿着确定性链条走到 END。
2. 已到 END 的束后面全是 END（end 冻结机制），且分数不再变化。
3. `max_steps=10` 但输出宽度只有 5——最后一轮所有束都是 END，触发提前 break；`max_steps=3` 时输出宽度为 3，序列还没走到 END 就被截断。

**预期结果**（与 [tests/beam_search_test.py:113-116](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/beam_search_test.py#L113-L116) 及 `test_search`、`test_early_stopping` 的断言一致）：

- `preds[0] = [[1,2,3,4,5], [2,3,4,5,5], [3,4,5,5,5]]`；
- `scores.exp()[0] = [0.4, 0.3, 0.2]`；
- `beam_size=1` 时只剩 `[[1,2,3,4,5]]`，分数 `[0.4]`（`test_greedy_search`）；
- `max_steps=3` 时为 `[[1,2,3],[2,3,4],[3,4,5]]`（`test_early_stopping`）。

具体打印格式待本地验证。

#### 4.1.5 小练习与答案

**练习 1**：`max_steps=10`，为什么最终输出的序列长度只有 5？

**答案**：主循环每轮开头检查「上一轮是否所有束都选了 END」（[olmo/beam_search.py:910-913](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L910-L913)），命中即 break；返回的 `predictions` 只拼接实际走过的步数，不补齐到 `max_steps`。

**练习 2**：一条束在第 3 步选中了 END，之后它的累积分数为什么不会被「稀释」或改变？

**答案**：下一轮 `torch.where` 会把该束的整行分布替换成 `log_probs_after_end`（[olmo/beam_search.py:937-951](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L937-L951)），它只有 END 列的 log 概率为 0.0、其余为 `finfo.min`；于是该束每轮「选择」的 token 必然是 END，且加上的 log 概率是 0，累积分数保持不变。

**练习 3**：backpointer 为什么是对 `per_node_beam_size` 整除，而不是对 `beam_size`？

**答案**：候选分数矩阵按 `(batch*beam, per_node)` reshape 成 `(batch, beam*per_node)`（[olmo/beam_search.py:971-979](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L971-L979)），展平后的下标布局是「束编号 × per_node_beam_size + 束内候选编号」，所以整除 `per_node_beam_size` 才能还原父束编号（[olmo/beam_search.py:998-1004](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L998-L1004)）。

### 4.2 Sampler 家族：节点级与束级的两级采样

#### 4.2.1 概念说明

`BeamSearch` 里「选」这个动作出现了两次，OLMo 把它抽成了两级接口（基类见 [olmo/beam_search.py:44-99](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L44-L99)）：

- **节点级 `sample_nodes`**（抽象方法）：在**每条束内部**，从 V 维词表分布里选 `per_node_beam_size` 个候选 token。输入 `(batch*beam, V)`，输出选中的 log 概率与下标 `(batch*beam, per_node)`。
- **束级 `sample_beams`**（有默认实现）：从 `beam_size × per_node_beam_size` 个「束 × 候选」组合里选出全局前 `beam_size` 条。默认实现就是确定性 `torch.topk`（[olmo/beam_search.py:94-99](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L94-L99)）。

这个两级设计的关键事实是：**除 `GumbelSampler` 外，所有采样器都不覆写 `sample_beams`**，即束级选择永远是确定性 topk；随机性（温度、截断、多项式采样）只发生在节点级。此外每个采样器还有 `init_state` 钩子（默认返回空 dict，[olmo/beam_search.py:82-86](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L82-L86)），只有 `GumbelSampler` 用它携带跨步状态。

另一个必须知道的细节：第一步的初始束也是通过 `sample_beams` 选的（[olmo/beam_search.py:869-875](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L869-L875)）——所以对 `TopPSampler` 而言，**第一个 token 仍然是确定性 topk 选出的**，top-p 的随机性从第二步（节点级）才开始生效。

#### 4.2.2 核心流程

五个采样器的节点级策略一览：

| 采样器 | 节点级策略 | 是否随机 | 束级 |
| --- | --- | --- | --- |
| `DeterministicSampler`（默认） | `topk(log_probs, per_node)` | 否 | 默认 topk |
| `MultinomialSampler` | 按概率多项式采样 | 是 | 默认 topk |
| `TopKSampler` | 先截前 k 再重归一化采样 | 是 | 默认 topk |
| `TopPSampler` | 截累计概率 ≥ p 的最小前缀再重归一化采样 | 是 | 默认 topk |
| `GumbelSampler` | Gumbel-Top-K 扰动采样 | 是 | **覆写**：按扰动分数选束 |

温度参数的通用数学含义：

\[ p_T(i) = \mathrm{softmax}\big(\log p_i \,/\, T\big) \]

\( T < 1 \) 分布更尖锐（趋向贪心），\( T > 1 \) 更平坦（增加多样性）。

top-p（nucleus）截断的定义：把概率降序排列，取累计概率首次达到 \( p \) 的最小前缀 \( S_p \)：

\[ S_p = \min\Big\{ S : \sum_{i \in S} p_{(i)} \ge p \Big\} \]

Gumbel 采样的原理（Gumbel-Max 技巧）：给每个候选加独立 Gumbel 噪声再取最大，等价于按原分布采样一次：

\[ G_i = -\log(-\log U_i), \quad U_i \sim \mathrm{Uniform}(0,1); \qquad \arg\max_i \,(\log p_i + G_i) \;\sim\; \mathrm{Categorical}(p) \]

对其取 top-k 即得「不重复采样 k 个序列」，这正是随机束搜索（Stochastic Beam Search，Kool et al. 2019）的思想，`BeamSearch` 的文档注释里给了论文链接（[olmo/beam_search.py:667-672](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L667-L672)）。

#### 4.2.3 源码精读

**DeterministicSampler**（[olmo/beam_search.py:102-113](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L102-L113)）：节点级就是 `torch.topk`，与基类默认的束级实现一起构成纯贪心束搜索。

**MultinomialSampler**（[olmo/beam_search.py:116-145](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L116-L145)）：先按温度重算概率（`temperature != 1` 时 `softmax(log_probs / T)`，否则直接 `exp`），再 `torch.multinomial` 采样 `per_node_beam_size` 个，最后 `torch.gather` 把选中的原始 log 概率取回来（注意返回的是**未加温度**的原始 log 概率，保证束的分数语义一致）。

**TopKSampler**（[olmo/beam_search.py:148-202](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L148-L202)）：校验 `per_node_beam_size ≤ k ≤ V`（[olmo/beam_search.py:174-177](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L174-L177)）→ `topk` 取前 k → 加温度 → 对这 k 个重做 `softmax` 归一化 → `multinomial` 采样 → 用 `top_k_indices.gather` 把「k 子集内的下标」映射回**原词表下标**（[olmo/beam_search.py:198-202](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L198-L202)）。这个「子集下标→原下标」的往返映射是 TopK/TopP 共同的实现要点，注释里都有醒目提醒。

**TopPSampler**（[olmo/beam_search.py:205-288](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L205-L288)）是本家族里流程最长的，分五步：

1. 校验 `p ∈ [0, 1]`（[olmo/beam_search.py:232-233](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L232-L233)）、`per_node_beam_size ≤ V`。
2. 温度处理 + 降序排序，保留 `sorting_indices` 用于最后映射回原下标（[olmo/beam_search.py:250-255](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L250-L255)）。
3. 累计概率 `cumsum`，标记 `>= p` 的位置；然后**右移一位**再强制首位为 False（[olmo/beam_search.py:257-263](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L257-L263)）——右移的目的是把「首次达到 p 的那个位置」保留在候选池内，即实现 \( S_p \) 的定义。例如概率 [0.5, 0.3, 0.2] 与 p=0.8：cumsum 为 [0.5, 0.8, 1.0]，`≥0.8` 标记 [F,T,T]，右移后 [F,F,T]，候选池 = 前 2 个（累计 0.8）。
4. 不放回采样时保证至少有 `per_node_beam_size` 个候选（把前 `per_node_beam_size` 个位置强行取消屏蔽，[olmo/beam_search.py:265-267](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L265-L267)）；被排除位置的 log 概率写成 `finfo.min`（[olmo/beam_search.py:269](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L269)）。
5. 对全词表重新 `softmax`（被排除者概率归零）→ `multinomial` → `sorting_indices.gather` 映射回原下标（[olmo/beam_search.py:271-288](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L271-L288)）。

**GumbelSampler**（[olmo/beam_search.py:291-421](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L291-L421)）是唯一动用两级和状态的采样器：

- `init_state`（[olmo/beam_search.py:305-314](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L305-L314)）：对初始分布做一次 `gumbel_with_max` 扰动，得到 `G_phi_S`。
- `sample_nodes`（[olmo/beam_search.py:316-354](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L316-L354)）：把父束真实分 `phi_S` 加上各候选 log 概率得到 `phi_S_new`，再扰动一次取 topk——按**扰动分数**选节点。
- `sample_beams`（[olmo/beam_search.py:356-393](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L356-L393)）：按扰动分数选束，但选出后**按真实 log 概率重新排序**返回（保证返回语义与其他采样器一致：束列表按真实分数降序）。同时把新的 `G_phi_S` 与 `phi_S` 写回状态，供下一轮使用。
- `gumbel_with_max`（[olmo/beam_search.py:403-421](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L403-L421)）：采样「最大值被约束为给定 T 的 Gumbel 变量」，这是让各步扰动保持祖先一致性（ancestral consistency）的技巧——父束被选中时的扰动值被保留并传播，从而整条序列的扰动是「一次性采样」出来的，不重复。

注意 [olmo/beam_search.py:344-346](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L344-L346) 有一行被注释掉的 NaN 修复代码——当 `phi` 中出现 −inf（概率为 0 的候选）时扰动会产生 NaN，这是阅读 Gumbel 实现时值得留意的粗糙边缘。

**模型侧的接线**：`generate` 的参数表直接把 `sampler`、`per_node_beam_size` 等透传给 `BeamSearch` 构造器（[olmo/model.py:1603-1639](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1603-L1639)），也就是说用户在 `model.generate(...)` 上换采样器，最终就是换掉了这里 `sample_nodes` / `sample_beams` 的实现。

#### 4.2.4 代码实践

**实践目标**：先用「单步直调」看懂 `TopPSampler` 的候选池如何随 p 变化，再把 `TopPSampler(p=0.9)` 换进 `BeamSearch`，与默认 `DeterministicSampler` 对比选择差异。

**操作步骤 1：单步直调采样器**（示例代码，`log_probabilities` 取自测试文件 [tests/beam_search_test.py:68](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/beam_search_test.py#L68)）：

```python
# 示例代码（接续 4.1.4 的环境）
import torch
from olmo.beam_search import TopPSampler, MultinomialSampler

log_probs = torch.log(torch.tensor(
    [[0.1, 0.3, 0.3, 0.3, 0.0, 0.0],
     [0.0, 0.0, 0.4, 0.3, 0.2, 0.1]]))

torch.manual_seed(0)
p_probs, p_classes, _ = TopPSampler(p=0.7).sample_nodes(log_probs, 2, {})
print("p=0.7 选中的类别:", p_classes)
q_probs, q_classes, _ = TopPSampler(p=0.9).sample_nodes(log_probs, 2, {})
print("p=0.9 选中的类别:", q_classes)
```

**预期结果**（对照 `test_top_p_sampler` 的断言，[tests/beam_search_test.py:449-455](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/beam_search_test.py#L449-L455)）：

- 第 0 行概率 [0.1, 0.3, 0.3, 0.3, 0, 0]：p=0.7 时候选池是累计概率达 0.9 的前三个 0.3（0.3+0.3+0.3=0.9 ≥ 0.7），选中的类别必属于 {1, 2, 3}，token 0（0.1）被排除；
- 第 1 行概率 [0, 0, 0.4, 0.3, 0.2, 0.1]：p=0.7 时累计 0.4+0.3=0.7 已达标，候选池只有 {2, 3}；
- p=0.9 时候选池变大：第 1 行累计 0.4+0.3+0.2=0.9，token 4（0.2）也进入池子。因为是不放回采样且每次只取 2 个，具体选中哪两个取决于随机种子，待本地验证；多跑几个种子可以观察到候选池扩大带来的多样性。

**操作步骤 2：在 BeamSearch 层替换采样器**（示例代码）：

```python
# 示例代码：给玩具链换成“每行都有多个活路”的矩阵，才能看出节点级差异
from olmo.beam_search import BeamSearch, TopPSampler

rich = torch.tensor(
    [  # START   1     2     3     4    END
        [0.00, 0.30, 0.25, 0.20, 0.15, 0.10],  # 起点：5 个候选
        [0.00, 0.05, 0.10, 0.15, 0.20, 0.50],  # 从 1 出发：倾向 END 但不止一条路
        [0.00, 0.05, 0.10, 0.15, 0.20, 0.50],  # 从 2 出发
        [0.00, 0.05, 0.10, 0.15, 0.20, 0.50],  # 从 3 出发
        [0.00, 0.05, 0.10, 0.15, 0.20, 0.50],  # 从 4 出发
        [0.20, 0.10, 0.20, 0.20, 0.20, 0.10],  # END 行（冻结后不会真正用到）
    ]
)

def rich_step(last_predictions, state, timestep):
    rows = torch.stack([rich[t.item()] for t in last_predictions])
    return torch.log(rows), state

# 默认采样器（Deterministic）：跑 3 次输出应完全相同
for _ in range(3):
    preds, scores = BeamSearch(5, max_steps=6, beam_size=3).search(
        torch.tensor([0]), {}, rich_step)
    print("deterministic:", preds[0].tolist(), scores.exp()[0].tolist())

# TopPSampler(p=0.9)：换种子跑 3 次，观察输出变化
for seed in range(3):
    torch.manual_seed(seed)
    preds, scores = BeamSearch(5, max_steps=6, beam_size=3,
                               sampler=TopPSampler(p=0.9)).search(
        torch.tensor([0]), {}, rich_step)
    print(f"top-p seed={seed}:", preds[0].tolist(), scores.exp()[0].tolist())
```

**需要观察的现象**：

1. 默认采样器三轮输出**逐字节一致**（确定性）。
2. `TopPSampler` 的初始束仍然是确定性 topk 选出的 {1, 2, 3}（因为 `sample_beams` 用的是继承来的默认实现）——这验证了 4.2.1 的关键事实。
3. 从主循环开始（节点级），p=0.9 的候选池是每行累计概率达 0.9 的前缀（例如第 1 行 [0.05, 0.10, 0.15, 0.20, 0.50] 降序累计 0.50+0.20+0.15+0.10=0.95 ≥ 0.9，池 = {END, 4, 3, 2}），比确定性的 top-3（{END, 4, 3}）多一个低概率候选；不同种子下选中的组合不同，最终束的**轨迹和分数都可能变化**。

**预期结果**：确定性运行的三条束分数为 log(0.30×0.50)、log(0.25×0.50)、log(0.20×0.50) 的指数（即 0.15、0.125、0.10）——三条束全部第一步就倾向 END；TopP 运行各轮次输出**彼此不同且与确定性不同**（具体序列随种子而定，待本地验证）。

**最后**：运行 `pytest tests/beam_search_test.py -v`，其中 `test_top_p_search`、`test_top_k_search`、`test_multinomial_sampler`、`test_gumbel_sampler` 等用例分别覆盖各采样器的端到端行为（详见第 5 节综合实践）。

#### 4.2.5 小练习与答案

**练习 1**：`TopPSampler(p=0.8)` 与 `TopPSampler(p=0.95)` 谁的候选池更大？为什么排除掩码要向右移一位？

**答案**：p=0.95 更大——p 是累计概率阈值，越大就需要累计越多的候选才能达标。右移一位（[olmo/beam_search.py:261-263](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L261-L263)）是为了保留「首个让累计概率达到 p 的位置」：如果不移，恰好达到 p 的那个候选会被误排除，池子会比定义 \( S_p \) 少一项。

**练习 2**：为什么 `MultinomialSampler`、`TopKSampler`、`TopPSampler` 只在节点级随机，而 `GumbelSampler` 在束级也随机？

**答案**：前三者没有覆写 `sample_beams`，束级走基类的确定性 `topk`（[olmo/beam_search.py:94-99](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L94-L99)）；`GumbelSampler` 覆写了它（[olmo/beam_search.py:356-393](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L356-L393)），按 Gumbel 扰动分数选束，这样 k 条束合起来才是「不重复的 k 个序列采样」。

**练习 3**：把 `MultinomialSampler(temperature=2.0)` 换成 `temperature=0.5`，生成行为会有什么变化？

**答案**：温度小于 1 使分布更尖锐（\( \mathrm{softmax}(\log p / T) \)），节点级采样趋向于总选最高概率候选，行为逼近确定性；温度大于 1 则更平坦、更随机。注意温度只改变采样时的概率权重，被选中后累加到束分数的仍是原始 `log_probs`（[olmo/beam_search.py:143-145](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L143-L145) 返回的是 `torch.gather(log_probs, ...)`），保证打分语义不受温度污染。

### 4.3 打分与约束：FinalSequenceScorer 与 Constraint

#### 4.3.1 概念说明

搜出 k 条序列之后还剩两个问题：

1. **怎么给最终序列排名？** 默认按「整条序列 log 概率求和」排名，但 log 概率每加一个 token 就更负一点，天然**偏好短序列**——模型会倾向于早说 END。`FinalSequenceScorer` 抽象出最终打分，提供按长度归一化的修正。
2. **怎么在搜索过程中禁止某些转移？** 大模型最常见的毛病是「复读机」式的 n-gram 重复。`Constraint` 抽象允许在每一步采样**之前**改写 log 概率分布，把违规 token 的概率压到接近零。`BeamSearch` 支持同时挂多个约束（列表串行应用）。

#### 4.3.2 核心流程

**打分公式**：`LengthNormalizedSequenceLogProbabilityScorer` 定义为

\[ \mathrm{score}(y) = \frac{\ell(y)}{|y|^{\alpha}}, \qquad \alpha = \text{length\_penalty} \]

其中 \( |y| \) 是**含 END token** 的序列长度（注意不含 START）。\( \alpha = 1 \) 即「平均每个 token 的 log 概率」；\( \alpha > 1 \) 对长序列的惩罚被放大后反而**利好长序列**（分子固定为负数，除以更大的数结果更接近 0）；\( \alpha < 1 \) 则利好短序列。测试用 \( \alpha = -2 \) 直接把默认排名反转了（见下面实践）。

**约束生命周期**（与张量状态并行的一套 Python 状态）：

```text
init_state(batch_size)          # 搜索开始：外层 batch、内层 1 的嵌套 dict 列表
     ↓
每一步采样前：apply(state, log_probs)     # 把违规类别的 log 概率写成 finfo.min
     ↓
每一步选择后：update_state(state, 上一轮 token, backpointer)
     # 先按 backpointer 深拷贝父束的约束状态到幸存束，再各自记录新 token
     ↓
循环往复，直到搜索结束
```

约束状态 `ConstraintStateType` 是 `List[List[Dict]]`（[olmo/beam_search.py:41](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L41)）：外层按 batch、内层按束——与张量状态「纯张量、gather 重排」不同，它用 `copy.deepcopy` 逐束复制（[olmo/beam_search.py:550-572](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L550-L572)），因为约束需要携带任意 Python 对象（如 n-gram 字典）。代价是每步每束一次深拷贝，属于性能上的次要路径——文档注释提醒性能敏感的约束应自行实现拷贝。

#### 4.3.3 源码精读

**FinalSequenceScorer 抽象**（[olmo/beam_search.py:424-446](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L424-L446)）：`score(predictions, log_probabilities, end_index) → (batch, beam)` 分数。

- `SequenceLogProbabilityScorer`（默认，[olmo/beam_search.py:449-459](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L449-L459)）：直接返回输入的累积 log 概率，恒等打分。
- `LengthNormalizedSequenceLogProbabilityScorer`（[olmo/beam_search.py:462-491](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L462-L491)）：`lengths = (predictions != end_index).sum(dim=2)` 先数非 END 的 token，再检查**最后一个位置**是否为 END，是则加 1（[olmo/beam_search.py:479-487](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L479-L487)）。注释解释了这个 +1 的原因：束搜索期间已结束束的 `log_probabilities` 包含「转移到 END」的那一项，若不修正长度会少计 1。

**Constraint 抽象**（[olmo/beam_search.py:494-590](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L494-L590)）：三个必须实现的钩子 `init_state` / `apply` / `_update_state`，公开的 `update_state`（[olmo/beam_search.py:574-582](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L574-L582)）负责「按 backpointer 深拷贝 → 更新」的固定工序，`_copy_state`（[olmo/beam_search.py:550-572](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L550-L572)）里第一次预测时 backpointer 缺省为 0。

**RepeatedNGramBlockingConstraint**（[olmo/beam_search.py:593-646](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L593-L646)）是仓库里唯一的约束实现，思路极其朴素：

- 每条束维护两个状态：`seen_ngrams`（已见 n-gram 的前缀 → 已出现过的后继 token 列表）和 `current_prefix`（最近 `n-1` 个 token 组成的滚动窗口）。
- `apply`（[olmo/beam_search.py:604-622](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L604-L622)）：若当前前缀在 `seen_ngrams` 里有记录，就把那些后继 token 的 log 概率写成 `finfo.min`——若前束走过 (prefix → token)，则再次面临相同 prefix 时禁止再选相同的 token。
- `_update_state`（[olmo/beam_search.py:624-646](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L624-L646)）：窗口长度达到 `n-1` 时把新 (prefix, token) 记入字典；随后把新 token 追加进窗口并裁剪到 `n-1` 长。
- 特例 `ngram_size=1`：窗口恒为空元组，一切出现过的 token 都被禁止——即「unigram 拦截」，测试用它演示了 `[1,3,1]` 这条路被拦下（[tests/beam_search_test.py:660-673](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/beam_search_test.py#L660-L673)）。

**执行顺序的一个细节**：主循环里约束的 `apply` 在 end 冻结（`torch.where`）**之前**执行（[olmo/beam_search.py:919-928](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L919-L928) 在 [937-951](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L937-L951) 之前）。所以已结束束被强制重复选 END 时，即使约束想拦「重复的 END」，`torch.where` 也整行覆盖了约束的修改——这正是测试 `test_repeated_ngram_blocking_end_indices`（[tests/beam_search_test.py:715-731](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/beam_search_test.py#L715-L731)）验证的行为：重复的 END 不会破坏已结束序列的概率。

#### 4.3.4 代码实践

**实践目标**：用一个「鼓励重复」的转移矩阵重现复读机行为，然后用 `RepeatedNGramBlockingConstraint(ngram_size=2)` 把它治好；再用 `LengthNormalizedSequenceLogProbabilityScorer` 观察长度归一化对排名的影响。

**操作步骤**（示例代码，矩阵取自 [tests/beam_search_test.py:44-53](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/beam_search_test.py#L44-L53)）：

```python
# 示例代码
import torch
from olmo.beam_search import BeamSearch, RepeatedNGramBlockingConstraint
from olmo.beam_search import LengthNormalizedSequenceLogProbabilityScorer

rep = torch.tensor(
    [  # START  1    2    3    4   END
        [0.0, 1.0, 0.0, 0.0, 0.0, 0.0],    # START -> 1
        [0.0, 0.0, 0.4, 0.6, 0.0, 1e-9],   # 1 -> 2 或 3
        [0.0, 0.0, 0.0, 1.0, 0.0, 1e-9],   # 2 -> 3
        [0.0, 1.0, 0.0, 0.0, 0.0, 1e-9],   # 3 -> 1（于是 1,3 循环往复）
        [0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
        [0.0, 0.0, 0.0, 0.0, 0.0, 1.0],
    ]
)

def rep_step(last_predictions, state, timestep):
    rows = torch.stack([rep[t.item()] for t in last_predictions])
    return torch.log(rows), state

# 1) 无约束：束搜索爱上重复的 1,3 循环
bs = BeamSearch(5, max_steps=5, beam_size=2)
preds, scores = bs.search(torch.tensor([0]), {}, rep_step)
print("无约束:", preds[0].tolist(), scores.exp()[0].tolist())

# 2) bigram 拦截：禁止任何 bigram 出现第二次
bs = BeamSearch(5, max_steps=4, beam_size=2,
                constraints=[RepeatedNGramBlockingConstraint(ngram_size=2)])
preds, scores = bs.search(torch.tensor([0]), {}, rep_step)
print("bigram 约束:", preds[0].tolist(), scores.exp()[0].tolist())

# 3) 长度归一化打分：回到 4.1.4 的玩具链
chain = torch.tensor([
    [0.0, 0.4, 0.3, 0.2, 0.1, 0.0],
    [0.0, 0.0, 1.0, 0.0, 0.0, 0.0],
    [0.0, 0.0, 0.0, 1.0, 0.0, 0.0],
    [0.0, 0.0, 0.0, 0.0, 1.0, 0.0],
    [0.0, 0.0, 0.0, 0.0, 0.0, 1.0],
    [0.2, 0.1, 0.2, 0.2, 0.2, 0.1],
])
def chain_step(last_predictions, state, timestep):
    return torch.log(torch.stack([chain[t.item()] for t in last_predictions])), state

bs = BeamSearch(5, max_steps=10, beam_size=3,
               final_sequence_scorer=LengthNormalizedSequenceLogProbabilityScorer())
preds, scores = bs.search(torch.tensor([0]), {}, chain_step)
print("长度归一化分数:", scores[0].tolist())
```

**需要观察的现象**：

1. 无约束时最优束是 `[1,3,1,3,1]`（概率 0.36）——`1→3→1→3` 的循环正是束搜索的「复读」病。
2. 加 bigram 约束后，第 4 步 `1,3,1` 之后面临相同前缀 `(1,)` 时 token 3 被禁，束被迫改道成 `[1,3,1,2]`（概率 0.24）——分数更低，但行为更「像人」。
3. 长度归一化后三条链束的分数分别是 log(0.4)/5、log(0.3)/4、log(0.2)/3（长度含 END）。

**预期结果**（与测试断言一致）：

- 无约束：`[[1,3,1,3,1], [1,2,3,1,3]]`，分数 exp 为 `[0.36, 0.24]`（[tests/beam_search_test.py:649-658](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/beam_search_test.py#L649-L658)）；
- bigram 约束、`max_steps=4`：`[[1,2,3,1], [1,3,1,2]]`，分数 exp 为 `[0.4, 0.24]`（[tests/beam_search_test.py:685-698](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/beam_search_test.py#L685-L698)）；
- 长度归一化分数 `[log(0.4)/5, log(0.3)/4, log(0.2)/3]`（[tests/beam_search_test.py:479-483](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/beam_search_test.py#L479-L483)，换 `length_penalty=-2` 时三条束排名整体反转，见 [tests/beam_search_test.py:495-504](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/beam_search_test.py#L495-L504)）。

具体打印格式待本地验证。

#### 4.3.5 小练习与答案

**练习 1**：`RepeatedNGramBlockingConstraint(ngram_size=1)` 的效果是什么？

**答案**：`current_prefix` 恒为空元组 `()`，每生成一个 token 就记进 `seen_ngrams[()]`，于是**所有出现过的 token 都被永久禁止**。测试用它演示：第 3 步 `[1,3,1]` 因为 1 已出现过而被拦下，改由 `[1,3,END]`（1e-9 的极低概率路径）顶替（[tests/beam_search_test.py:660-673](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/beam_search_test.py#L660-L673)）。

**练习 2**：为什么默认打分（log 概率求和）偏好短序列？`length_penalty=-2.0` 时排名会怎么变？

**答案**：log 概率是负数，每多一个 token 分数就更小，所以同等条件下越短越好。\( \alpha=-2 \) 时分母是 \( |y|^{-2} \)，即分数乘上 \( |y|^2 \)，长序列被乘上更大的正数、负得更多，于是**更偏好短序列**；测试里三条束的默认排名 [log 0.4, log 0.3, log 0.2] 在 \( \alpha=-2 \) 下完全反转为最短者优先（[tests/beam_search_test.py:495-504](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/beam_search_test.py#L495-L504)）。

**练习 3**：如果要新增一个「禁止在生成中出现某个敏感词对应 token」的约束，需要实现哪些方法？它在每步的哪个时机被调用？

**答案**：继承 `Constraint`，实现 `init_state`（如返回 `{"banned": {token_id}}`）、`apply`（把禁词 token 的 log 概率写成 `finfo.min`）、`_update_state`（无状态可原样返回）。调用时机：每步采样**之前**——初始步在 [olmo/beam_search.py:853-861](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L853-L861)，主循环在 [olmo/beam_search.py:919-928](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L919-L928)，都在 `sample_nodes` 之前；注意它在 end 冻结之前执行，已结束束的分布随后会被 `torch.where` 整行覆盖。

## 5. 综合实践

把三个模块串成一个「束搜索实验台」：同一份「鼓励重复」的矩阵，四种配置各跑一遍，然后跑官方测试收尾。

```python
# 示例代码（保存为 /tmp/beam_lab.py；综合了 4.1/4.2/4.3 的素材）
import torch
from olmo.beam_search import (
    BeamSearch, TopPSampler, RepeatedNGramBlockingConstraint,
    LengthNormalizedSequenceLogProbabilityScorer,
)

rep = torch.tensor([  # 鼓励 1,3 重复的矩阵（见 4.3.4）
    [0.0, 1.0, 0.0, 0.0, 0.0, 0.0],
    [0.0, 0.0, 0.4, 0.6, 0.0, 1e-9],
    [0.0, 0.0, 0.0, 1.0, 0.0, 1e-9],
    [0.0, 1.0, 0.0, 0.0, 0.0, 1e-9],
    [0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
    [0.0, 0.0, 0.0, 0.0, 0.0, 1.0],
])

def step(last_predictions, state, timestep):
    return torch.log(torch.stack([rep[t.item()] for t in last_predictions])), state

configs = {
    "贪心(beam=1)":            BeamSearch(5, max_steps=5, beam_size=1),
    "束搜索(beam=2)":           BeamSearch(5, max_steps=5, beam_size=2),
    "束搜索+bigram约束(m=4)":   BeamSearch(5, max_steps=4, beam_size=2,
                                   constraints=[RepeatedNGramBlockingConstraint(2)]),
    "束搜索+trigram约束(m=5)":  BeamSearch(5, max_steps=5, beam_size=2,
                                   constraints=[RepeatedNGramBlockingConstraint(3)]),
    "束搜索+长度归一化打分":     BeamSearch(5, max_steps=5, beam_size=2,
                                   final_sequence_scorer=LengthNormalizedSequenceLogProbabilityScorer()),
}

for name, bs in configs.items():
    torch.manual_seed(0)
    preds, scores = bs.search(torch.tensor([0]), {}, step)
    print(f"{name:<24} 最优序列={preds[0][0].tolist()}  分数={scores[0][0].item():.4f}")
```

任务清单：

1. 运行脚本，对照下面的**测试断言基准**逐配置核对（这些数值全部出自 [tests/beam_search_test.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/beam_search_test.py)）：
   - 贪心：`[1,3,1,3,1]`，分数 log(0.36)（束搜索无约束时的第一条束同此）；
   - 无约束束搜索：`[[1,3,1,3,1], [1,2,3,1,3]]`，分数 exp 为 [0.36, 0.24]（`test_take_repeated_ngram_step`，[tests/beam_search_test.py:649-658](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/beam_search_test.py#L649-L658)）；
   - bigram 约束、`max_steps=4`：`[[1,2,3,1], [1,3,1,2]]`，分数 exp 为 [0.4, 0.24]（[tests/beam_search_test.py:685-698](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/beam_search_test.py#L685-L698)）——被拦截的复读束 `[1,3,1,3]` 让位给低概率但不重复的 `[1,3,1,2]`；
   - trigram 约束、`max_steps=5`：`[[1,2,3,1,3], [1,2,3,1,2]]`，分数 exp 为 [0.24, 0.16]（[tests/beam_search_test.py:700-713](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/beam_search_test.py#L700-L713)）——约束越松（n 越大），复读被允许得越久；
   - 长度归一化打分：本例中两条束都是 5 个 token，排名不变、只是分数被除以 5；要观察排名反转，把 `length_penalty=-2.0` 传给打分器，或换回 4.3.4 的链式矩阵（见 [tests/beam_search_test.py:495-504](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/beam_search_test.py#L495-L504) 的反转算例）。
2. 再把 `TopPSampler(p=0.9)` 加进第四种配置，固定 seed 跑三次，观察分数是否漂移（提示：初始束仍是确定性 topk，节点级才随机）。
3. 运行官方测试收尾：

   ```bash
   pytest tests/beam_search_test.py -v
   ```

   预期全部通过：该文件有 30 个测试函数，参数化展开约 35 个用例（精确数量以本地 `-v` 输出为准，待本地验证）。若 `BeamSearchTest` 类未被收集，检查是否在项目根目录运行——pytest 的类名收集规则在 [pyproject.toml:163-168](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/pyproject.toml#L163-L168)（`["Test*", "*Test"]`）。

## 6. 本讲小结

- `BeamSearch` 是与模型完全解耦的解码算法内核：只认 `step` 函数（`(上批 token, 状态[, 时间步]) → (log 概率, 新状态)`）和「状态字典的值是第 0 维等于组大小的张量」这条契约。
- 主循环每轮做四件事：节点级采样（每束取 `per_node_beam_size` 个候选）→ 累加束分数 → 束级采样（选回 `beam_size` 条）→ 按 backpointer 重组状态；已结束束被 `log_probs_after_end` 冻结（分数不再变化），全部束结束时提前 break。
- backpointer 靠「候选下标整除 `per_node_beam_size`」还原父束编号，序列靠它从后向前回溯重建；最终排序由 `final_sequence_scorer` 决定。
- 采样是两级的：`sample_nodes`（束内候选，可随机）与 `sample_beams`（束间选择，除 Gumbel 外均为确定性 topk）；`TopPSampler` 用「降序累计概率达 p 的最小前缀」截断候选池，右移掩码保证恰好达标者不被误删。
- 约束（`Constraint`）在每步采样前改写 log 概率；`RepeatedNGramBlockingConstraint` 用「前缀 → 已然后继」字典拦截重复 n-gram，其 Python 嵌套列表状态与张量状态并行、用深拷贝重组。
- 打分方面：默认 log 概率求和偏好短序列，`LengthNormalizedSequenceLogProbabilityScorer` 以 \( \ell/|y|^\alpha \) 修正，\( \alpha \) 的正负直接决定长/短序列偏好。

## 7. 下一步学习建议

本讲自底向上读完了算法内核，下一讲（u7-l2）自顶向下看 `OLMo.generate` 如何把真实模型接上来：`flatten_past_key_values` / `unflatten_past_key_values` 如何把 u3-l6 的 KV Cache 展平成本讲的状态字典（[olmo/model.py:1657-1674](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1657-L1674)）、step 函数如何只把最后一个 token 喂进模型做增量解码（[olmo/model.py:1676-1714](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1676-L1714)）、以及 `beam_search.search` 的最终调用点（[olmo/model.py:1716-1723](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1716-L1723)）。建议先复习 u3-l6 的 `use_cache` / `past_key_values` / `last_logits_only` 三开关，再对照本讲 4.1.3 的状态重组两段代码，看它们如何一一对应。

如果对本讲的某类采样器意犹未尽，可以直接阅读 [olmo/beam_search.py:291-421](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/beam_search.py#L291-L421) 的 `GumbelSampler` 及其引用的 Kool et al. 论文（随机束搜索），对照 [tests/beam_search_test.py:386-415](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/beam_search_test.py#L386-L415) 的 `test_stochastic_beam_search` 理解「选出 END 之后必须一直是 END」的约束如何被 end 冻结机制保证。
