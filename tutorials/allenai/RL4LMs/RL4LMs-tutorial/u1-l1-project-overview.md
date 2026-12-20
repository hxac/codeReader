# RL4LMs 是什么：用强化学习微调语言模型

## 1. 本讲目标

这是 RL4LMs 学习手册的第一讲。读完本讲，你应该能够：

1. 说出 RL4LMs 解决的核心问题，以及它与"监督微调（Supervised Fine-Tuning, SFT）"的根本区别；
2. 列出 RL4LMs 支持的四种在线策略算法（PPO、NLPO、A2C、TRPO）和两类 LM 策略（causal 与 seq2seq）；
3. 理解"把 NLG 指标当奖励、把 token 当动作"的基本思路——也就是"文本生成 = 序列决策"这个核心抽象；
4. 在本地完成 RL4LMs 的安装，并验证关键依赖版本；
5. 浏览项目支持的 7 类 NLP 任务，为其中一类挑选一个合适的奖励指标。

本讲不要求你理解任何一行 RL4LMs 的实现代码——那正是后续讲义的任务。本讲要建立的是"地图感"：这个项目为什么存在、由哪几块拼成、站在哪些库的肩膀上。

## 2. 前置知识

本讲面向零基础读者，用到的概念在这里一次性解释清楚。

**语言模型（Language Model, LM）**：给定一段文本前缀，预测"下一个 token 该是什么"的概率分布模型。token 是模型处理文本的最小单位，由分词器（tokenizer）切分得到，可能是一个词、半个词或一个标点。模型的输出空间（动作空间）就是它的**词表**——GPT-2 约 50257 个 token。

**causal LM 与 seq2seq LM**：两种主流的语言模型结构。

- **causal LM（decoder-only，因果语言模型）**：如 GPT-2/GPT-3，只有一个解码器，从左到右逐个生成 token，prompt 和生成内容拼在同一条序列里。适合开放式生成。
- **seq2seq LM（encoder-decoder，序列到序列模型）**：如 T5、BART，prompt 送入编码器压缩成中间表示，解码器再据此逐个生成 token。适合"输入→输出"边界清晰的任务，如摘要、翻译。

**监督微调（SFT）**：在"人工标注的标准答案"上训练。对每个位置，模型都被要求逼近给定的"正确 token"，损失函数是逐 token 的交叉熵。它的前提是：**你得知道每一步的正确答案**。

**强化学习（RL）**：不告诉模型每步该做什么，只告诉它"整件事做得怎么样"。模型自己试（生成），环境给一个**奖励（reward）**分数，算法据此调整模型参数，让高奖励的生成更容易出现。

**RL4LMs 里会用到的几个术语**（混个眼熟即可，后续讲义会精讲）：

| 术语 | 含义 |
|---|---|
| MDP（马尔可夫决策过程） | 用"状态、动作、奖励、转移"四要素描述的决策问题框架 |
| episode（回合） | 一次完整生成：从 prompt 开始，到生成结束 |
| rollout（采样/ rollout 收集） | 用当前策略跑一批 episode、记录轨迹的过程 |
| on-policy（在线策略） | 用"当前策略自己产生的数据"来更新当前策略 |
| gym | 一个标准化的"RL 环境接口"库：`reset()` 开始新回合，`step(action)` 执行动作返回奖励 |
| stable-baselines3（SB3） | 一组经典 RL 算法（PPO、A2C、TRPO 等）的高质量 PyTorch 实现 |
| NLG 指标 | 自然语言生成评价指标，如 ROUGE、BLEU、METEOR，用来给生成文本打分 |

如果你对"为什么逐 token 交叉熵做不到的事，一个句子级分数反而能做到"感到疑惑——这正是下一节的核心问题。

## 3. 本讲源码地图

本讲以阅读项目的"门面文件"为主，只需粗读少量代码。

| 文件/目录 | 作用 | 在本讲中的角色 |
|---|---|---|
| `README.md` | 项目门户：定位、安装方式、配置 schema、扩展指南、论文与引用信息 | **主读**。建立项目全景认知 |
| `setup.py` | Python 打包配置：包名、版本、依赖来源 | **主读**。理解 `pip install -e .` 发生了什么 |
| `requirements.txt` | 23 行精确锁定的第三方依赖清单 | **主读**。看清技术栈 |
| `rl4lms/envs/text_generation/registry.py` | 各类组件的"注册表"（字典：字符串 id → Python 类） | **辅读**。从代码侧印证"可插拔构建块" |
| `scripts/training/task_configs/` | 9 个任务配置目录，每个目录下有若干 YAML 配置 | **辅读**。浏览 7 类任务 + 2 个合成任务 |
| `rl4lms/` | 包主体：`algorithms/`（算法）、`data_pools/`（数据）、`envs/`（环境/奖励/指标/策略）、`core_components/`（采样器） | 只看目录名，建立印象 |

> 提示：`README.md`、`setup.py`、`requirements.txt` 三个文件都很短，建议你打开源码对照本讲一起读。

## 4. 核心概念与源码讲解

本讲拆成三个最小模块：**4.1 项目定位与论文背景**、**4.2 四大构建块与任务全景**、**4.3 技术栈与依赖**。

### 4.1 项目定位与论文背景

#### 4.1.1 概念说明

一句话定位：**RL4LMs 是一个模块化的强化学习库，用任意可定制的奖励函数微调语言模型，使其对齐人类偏好。**

先看官方自己的说法。README 顶部写明这是一个"微调语言模型以对齐人类偏好的模块化 RL 库"——见 [README.md:7-7](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L7-L7)，这里就是项目的 tagline，点出两个关键词：**模块化**（modular）与**人类偏好**（human preferences）。

它解决的核心问题是什么？回到监督微调的局限。很多我们真正想要的生成性质，无法表达成"每个位置的正确 token"：

- 想让摘要的 ROUGE 更高——但 ROUGE 是对**整句**算的离散指标，没有哪个 token 是"ROUGE 的正确答案"；
- 想让评论续写更积极——"积极"是一个整体印象，逐 token 监督无法编码它；
- 想避免重复啰嗦——我们说不出"第 7 个 token 该改成什么"，只知道这整句不够好。

共同点：**这些目标都容易"整体打分"，却难以"逐步给标准答案"**。监督学习需要后者，RL 只需要前者。于是策略反转：

- 监督微调：最小化与标准答案 \(y^*\) 的交叉熵

  \[ \mathcal{L}_{\text{SFT}} = -\sum_{t} \log p_\theta\left(y_t^* \mid y_{<t}^*, x\right) \]

- RL 微调：直接最大化期望奖励——模型自己采样生成 \(y\)，我们只对结果打分 \(R(x, y)\)

  \[ J(\theta) = \mathbb{E}_{y \sim \pi_\theta(\cdot \mid x)}\big[ R(x, y) \big] \]

其中 \(x\) 是 prompt，\(\pi_\theta\) 就是那个被微调的语言模型（RL 术语里叫"策略"）。注意 \(R\) 完全**不需要可导**——策略梯度类算法只要求它是"分数"，这正适合 ROUGE、BLEU 这类离散指标。这就是"**以 NLG 指标当奖励**"的全部含义。

论文背景：RL4LMs 来自论文 *"Is Reinforcement Learning (Not) for Natural Language Processing? Benchmarks, Baselines, and Building Blocks for Natural Language Policy Optimization"*（Ramamurthy 等，2022，[arXiv:2210.01241](https://arxiv.org/abs/2210.01241)，论文链接列在 [README.md:13-13](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L13-L13)）。这篇论文做了三件与本库直接相关的事：

1. 提出 **GRUE 基准**（"Generation-language RL Under... Evaluation"，自然语言 RL 微调基准），系统比较 SFT 与多种 RL 算法；
2. 提出**NLPO（Natural Language Policy Optimization）**——一个带动作掩码的 PPO 变体（本手册第 5 单元精讲）；
3. 把整个实验基础设施开源成了这个库。README 强调它经过 2000 多次实验的测试与基准验证——见 [README.md:17-17](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L17-L17)。

#### 4.1.2 核心流程

理解 RL4LMs 的关键一步，是把文本生成"翻译"成一个 RL 能处理的决策过程。映射关系如下：

| MDP 要素 | 文本生成中的对应物 |
|---|---|
| 状态 \(s_t\) | prompt + 已生成的前缀文本（编码成张量） |
| 动作 \(a_t\) | 从词表中选出的**一个 token id** |
| 状态转移 | 把选中的 token 追加到前缀末尾 |
| 奖励 \(r_t\) | 通常在 episode 结束时用 NLG 指标打分（稀疏奖励） |
| 终止 `done` | 生成了 EOS token，或达到最大生成长度上限 |
| 策略 \(\pi_\theta\) | 被微调的语言模型本身 |
| 回合（episode） | 一次完整生成：从 prompt 到 done |

于是训练的整体循环可以写成伪代码：

```text
初始化策略 LM π_θ（如 GPT-2），并冻结一份副本作为参考模型 π_ref
for 每次训练迭代:
    # 1. rollout：用当前策略生成
    从数据池采样一批 prompt
    由 π_θ 逐步采样 token，得到完整生成（每选一个 token = 执行一个动作）
    # 2. 打分
    r_task = 奖励函数(prompt, 生成文本)      # 通常 episode 结束时计算
    # 3. 更新
    用 PPO / NLPO / A2C / TRPO 之一，朝提高
    "任务奖励 − KL 惩罚" 期望的方向更新 θ
    # 4. 定期评估
    每隔若干迭代在验证集上用指标评估，并保存 checkpoint
```

其中第 3 步的"KL 惩罚"是一个重要防线：纯靠奖励优化，模型可能为讨好指标而退化成乱码（一个只说"the the the"的模型也许 ROUGE 意外地高）。RL4LMs 在奖励中扣掉一项 \(\mathrm{KL}(\pi_\theta \,\|\, \pi_{\mathrm{ref}})\)，惩罚当前策略偏离原始 LM 太远，并用自适应控制器动态调节系数（README 在 [README.md:130-130](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L130-L130) 提到这一机制，通过 `alg/kl_div/coeff` 与 `alg/kl_div/target_kl` 配置）。细节留到第 5 单元，这里记住"**有这道防线**"即可。

#### 4.1.3 源码精读

README 开头的介绍区浓缩了整个项目的卖点，值得逐行读。

- [README.md:11-11](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L11-L11)：这句话列出了库提供的**可定制构建块**——在线策略算法（on-policy algorithms）、奖励函数（reward functions）、评估指标（metrics）、数据集（datasets）和 LM actor-critic 策略。这五个词就是本库的模块地图。
- [README.md:17-34](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L17-L34)：这段声明项目"经过 2000+ 实验的彻底测试与基准验证（GRUE 基准）"，并完整列出三大清单：**7 类 NLP 任务**（摘要、生成式常识推理、IMDB 情感续写、表格到文本、抽象式问答、机器翻译、对话生成）、**20+ 种可作为奖励的 NLG 指标**（词汇类如 ROUGE/BLEU/SacreBLEU/METEOR；语义类如 BERTScore/BLEURT；任务特定类如 PARENT/CIDER/SPICE；预训练分类器分数如情感分）、**4 种在线策略算法**（PPO、A2C、TRPO 以及论文首创的 NLPO）与**两类 LM 策略**（causal LM 如 GPT-2/3；seq2seq LM 如 T5/BART）。最后一行总结：所有构建块皆可定制，"在任何数据集上优化任意奖励函数"。
- [README.md:321-328](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L321-L328)：完整的论文引用（bibtex），包含论文标题、作者与 arXiv 编号，是你溯源论文的官方入口。

初学者不必背这些清单——本讲后面的表格会把它们整理好。这里只需要确认一件事：**README 开头 34 行 = 整个项目的功能边界**，之后所有讲义都在这个边界内展开。

#### 4.1.4 代码实践

**实践 A：读懂 README 的"自我介绍"，写一张对比卡**

1. **实践目标**：把"监督微调 vs RL 微调"的区别用自己的话固化下来。
2. **操作步骤**：
   1. 打开仓库根目录的 `README.md`，通读第 1 到 45 行（介绍区）；
   2. 访问 [README.md:13-13](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L13-L13) 中的论文链接（arXiv:2210.01241），只读摘要，弄清论文要回答的问题："RL 到底适不适合 NLP？"；
   3. 在自己的笔记里写三行对比，模板：
      - 监督微调的监督信号是：______（提示：逐 token 的标准答案）
      - RL 微调的监督信号是：______（提示：句子/episode 级的奖励分数）
      - 由此推断，当任务目标是"提高 ROUGE"时，只能用哪种范式？为什么？______
3. **需要观察的现象**：论文摘要会明确指出传统观点认为"RL 难以用于 NLP"（比如：数据效率低、难以容忍奖励稀疏、容易学出垃圾输出），而论文用 GRUE 基准反驳了其中一部分。
4. **预期结果**：你能在不看讲义的情况下，向别人解释 RL4LMs 的口号"以任意奖励微调语言模型"背后的动机。
5. 这是纯阅读型实践，不涉及运行命令，无需本地验证。

#### 4.1.5 小练习与答案

**练习 1**：为什么"让生成的摘要 ROUGE 更高"难以直接用监督学习实现？

> **参考答案**：ROUGE 是对完整句子计算的离散指标，不可导，也不存在"每个位置的正确 token"这种监督信号；监督微调的交叉熵损失要求每个位置都有标准答案。RL 把它转成奖励 \(R(x,y)\)，用策略梯度优化期望奖励，绕开了可微性与逐 token 标签的要求。

**练习 2**：RL4LMs 的 tagline 强调了哪两个关键词？分别对应什么设计？

> **参考答案**："modular"（模块化）对应四大可插拔构建块 + 算法引擎（4.2 节展开）；"human preferences"（人类偏好）对应"任意奖励函数"——奖励可以来自 NLG 指标、预训练分类器，甚至人评数据训练出的偏好模型。

**练习 3**：纯靠奖励优化可能出现什么灾难？RL4LMs 用什么机制兜底？

> **参考答案**：模型可能"钻指标空子"，输出退化为乱码或复读。RL4LMs 在奖励中加入对 \(\mathrm{KL}(\pi_\theta \| \pi_{\mathrm{ref}})\) 的惩罚，用自适应 KL 控制器（配置项 `alg/kl_div/coeff` 与 `target_kl`）把当前策略拴在原始 LM 附近。

### 4.2 四大构建块与任务全景

#### 4.2.1 概念说明

RL4LMs 的"模块化"不是空话，而是由一个统一的**注册表（registry）机制**支撑的。先看官方列出的可定制组件——[README.md:11-11](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L11-L11) 一共提到五类：在线策略算法、奖励函数、评估指标、数据集和 LM actor-critic 策略。本手册把它们组织成"**四大资源构建块 + 一个算法引擎**"的视图，便于记忆：

| 构建块 | 它决定什么 | 对应 YAML 顶层键 | 哪个注册表管理 |
|---|---|---|---|
| 数据集（DataPool） | 训练样本从哪来：prompt 是什么、参考答案是什么 | `datapool` | `DataPoolRegistry` |
| 奖励函数（RewardFunction） | 生成得好不好怎么打分（RL 训练信号） | `reward_fn` | `RewardFunctionRegistry` |
| 评估指标（Metric） | 验证集上怎么评（不参与 RL 训练，只用于监控选优） | `train_evaluation/metrics` | `MetricRegistry` |
| LM 策略（Policy） | 用哪个模型、什么样的结构生成（causal / seq2seq） | `alg/policy` | `PolicyRegistry` |
| （算法引擎） | 用什么 RL 更新规则（PPO/NLPO/A2C/TRPO） | `alg` | `AlgorithmRegistry` + `WrapperRegistry` |

注意**奖励函数**与**评估指标**的分工：奖励是训练中真正驱动参数更新的信号；指标只用来定期评估和选 checkpoint。它们底层可以复用同一套 NLG 指标实现（比如 ROUGE 既可以是奖励也可以是指标），但角色完全不同——这个区别在第 3 单元会反复出现。

为什么说它们"可插拔"？因为每一个构建块在配置里都只是一个**字符串 id**，运行时由注册表查表换成真正的 Python 类。这套机制让你可以"换一个词就换掉一个组件"，甚至完全自定义——官方扩展指南（[README.md:190-192](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L190-L192)）依次给出接入自定义数据集、奖励、指标、算法、策略的方法，最后在 [README.md:291-292](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L291-L292) 收口："把你的组件注册进对应 registry，之后就能像内置组件一样直接在配置里用"。

#### 4.2.2 核心流程

从 YAML 配置到运行时对象的装配链，是贯穿整个项目的主干流程：

```text
YAML 配置文件
   │  (每个构建块一个字符串 id，如 datapool.id: cnn_daily_mail)
   ▼
registry.get(id, args)          # 查表：字符串 id → Python 类
   │
   ├── DataPoolRegistry.get → DataPoolCls.prepare(**args)  → 数据池实例
   ├── RewardFunctionRegistry.get → RewardCls(**args)     → 奖励实例
   ├── MetricRegistry.get → MetricCls(**args)             → 指标实例
   ├── PolicyRegistry.get → PolicyCls(**args)             → LM 策略
   └── AlgorithmRegistry + WrapperRegistry                 → RL 算法
   ▼
OnPolicyTrainer 装配所有组件并驱动"训练-评估"外循环
```

本讲只需记住这条链的形状：**字符串 id 在注册表里查到类，类拿到 `args` 后被实例化**。第 6 单元会逐行精读。

再看任务全景。README 列出的 7 类 NLP 任务，与仓库里的配置目录、注册表里的数据池 id 的对应关系整理如下（配置目录已实际核对）：

| README 中的任务 | 配置目录（`scripts/training/task_configs/`） | 注册的数据池 id |
|---|---|---|
| Summarization（摘要） | `summarization/` | `cnn_daily_mail` |
| Generative Commonsense Reasoning（生成式常识推理） | `common_gen/` | `commongen` |
| IMDB Sentiment-based Text Continuation（IMDB 情感续写） | `imdb_text_continuation/` | `imdb`、`imdb_seq2seq` |
| Table-to-text generation（表格到文本） | `totto/` | `totto` |
| Abstractive Question Answering（抽象式问答） | `narrative_qa/` | `narrative_qa` |
| Machine Translation（机器翻译） | `iwslt2017/` | `wmt16`、`wmt14_processed_en_de`、`wmt16newsonly`、`iwslt2017en_de` |
| Dialogue Generation（对话生成） | `dialog/` | `crd3`、`daily_dialog` |
| （合成任务，不属于 7 类正式任务） | `synthetic_generate_increasing_numbers/`、`synthetic_generate_dates/` | `dummy_pool` |

表中两类合成任务是为快速原型特别提供的：不用下载任何真实数据集，训练 LM 去生成递增数字或含日期的句子（[README.md:241-241](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L241-L241) 明确说它们用来快速测试不同算法与策略）。**本手册所有需要"跑起来"的实践任务，都优先用这两个合成任务**，零数据成本、小模型即可。

奖励与指标的选择全景（依据 [README.md:26-30](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L26-L30)）：

| 指标类型 | 例子 | 适合的任务 |
|---|---|---|
| 词汇类（Lexical） | ROUGE、BLEU、SacreBLEU、METEOR | 摘要、翻译——与参考文本字面重合度高即好 |
| 语义类（Semantic） | BERTScore、BLEURT | 摘要、翻译——允许用词不同但意思一致 |
| 任务特定类 | PARENT（表格到文本）、CIDER、SPICE | 表格到文本等有结构化输入的任务 |
| 预训练分类器分数 | 情感分、意图准确率 | IMDB 情感续写、对话生成——"好坏"由分类器定义 |

#### 4.2.3 源码精读

- [README.md:81-88](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L81-L88)：数据集构建块的 YAML 写法——`datapool.id` 指定数据池（此处 `cnn_daily_mail`），`args` 传额外参数（如 `prompt_prefix: "Summarize: "`）。注意这里明说了可用数据池清单在 `DataPoolRegistry` 类中。
- [README.md:98-105](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L98-L105)：奖励函数构建块——`reward_fn.id: rouge` + `args.rouge_type: "rouge1"`。这里也预告了奖励函数在 MDP 的每个时间步被调用（token-level scores）。
- [README.md:127-157](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L127-L157)：算法与策略构建块——`alg.id: ppo`、超参在 `alg/args`、KL 控制在 `alg/kl_div`、策略通过 `alg/policy/id`（如 `seq2seq_lm_actor_critic_policy`）挂载，`model_name: t5-base` 决定用哪个预训练模型。
- [registry.py:87-108](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L87-L108)：`DataPoolRegistry` 的真身——`_registry` 字典维护 13 个已注册数据池 id 到类的映射（`dummy_pool`、`imdb`、`commongen`、`totto`、`cnn_daily_mail`、`imdb_seq2seq`、`narrative_qa`、`wmt16`、`wmt14_processed_en_de`、`wmt16newsonly`、`iwslt2017en_de`、`crd3`、`daily_dialog`）；`get()` 负责查表并调用类的 `prepare(**kwargs)` 工厂方法；`add()` 是留给用户的扩展口。
- [registry.py:115-146](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L115-L146)：`RewardFunctionRegistry` 同样结构——19 个已注册奖励函数，覆盖了 4.2.2 表中所有指标类型：词汇类（`rouge`、`bleu`、`sacre_bleu`、`meteor`、`ter`、`chrf`）、语义类（`bert_score`、`bleurt`）、任务特定类（`parent`、`spider`）、学习型（`learned_reward`、`intent_accuracy`、`common_gen_preference_model`）以及两个合成奖励（`increasing_numbers`、`sentences_with_dates`）。
- 同一文件里其余六个注册表依次是：`MetricRegistry`（[registry.py:149-149](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L149-L149)）、`PolicyRegistry`（[registry.py:185-185](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L185-L185)）、`AlgorithmRegistry`（[registry.py:203-203](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L203-L203)）、`WrapperRegistry`（[registry.py:228-228](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L228-L228)）、`PostProcessorRegistry`（[registry.py:249-249](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L249-L249)），结构大同小异，第 6 单元统一精读。

#### 4.2.4 代码实践

**实践 B：浏览任务目录，完成你的第一次"任务选型"**

1. **实践目标**：亲眼确认 7 类任务 + 2 个合成任务的配置目录都真实存在，并锁定你最感兴趣的任务。
2. **操作步骤**：
   1. 在仓库根目录执行 `ls scripts/training/task_configs/`。我在整理本讲义时实际执行过，共 9 个目录：`common_gen`、`dialog`、`imdb_text_continuation`、`iwslt2017`、`narrative_qa`、`summarization`、`synthetic_generate_dates`、`synthetic_generate_increasing_numbers`、`totto`。
   2. 挑一个你最感兴趣的任务目录（例如 `summarization/`），执行 `ls scripts/training/task_configs/summarization/` 看它有哪些配置文件；
   3. 用编辑器打开其中任意一个 YAML，只看两处：`datapool:` 块的 `id` 和 `reward_fn:` 块的 `id`（其余字段本讲忽略，u1-l3 再精读）；
   4. 在自己的笔记里完成一句话选型：**"任务是 ______，我打算用 ______ 当奖励函数，因为 ______。"**
3. **需要观察的现象**：你会看到每个任务目录下有多个 YAML 文件（不同算法/模型的组合），文件名形如 `t5_ppo.yml`、`gpt2_nlpo.yml`。
4. **预期结果**：9 个目录与 4.2.2 表格一致；你选的 YAML 里 `datapool.id` 能在上文 `DataPoolRegistry` 的 13 个键中找到，`reward_fn.id` 能在 19 个奖励键中找到。
5. 若你选择的 YAML 中两个字段与你的预期不同，记录下官方选择的理由（这本身就是很好的学习材料）；文件具体内容待本地验证。

#### 4.2.5 小练习与答案

**练习 1**：配置里写 `datapool: {id: cnn_daily_mail, args: {...}}`，运行时发生了什么？

> **参考答案**：`DataPoolRegistry.get("cnn_daily_mail", args)` 在 `_registry` 字典中查到 `CNNDailyMail` 类，然后调用它的类方法 `prepare(**args)` 构造数据池实例——见 [registry.py:104-108](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L104-L108)。

**练习 2**：为什么 RL4LMs 要提供"生成递增数字"这种看起来"不像 NLP"的合成任务？

> **参考答案**：用于低成本快速原型——奖励简单（数字递增就得分）、数据用内置的 `dummy_pool`、不需要下载任何数据集，因此可以在几分钟内验证"算法 + 策略 + 环境"整条链路是否正常工作（[README.md:241-241](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L241-L241)）。本手册的大量实践也会利用它们。

**练习 3**：奖励函数（reward_fn）和评估指标（metrics）都能用 ROUGE，它们是一回事吗？

> **参考答案**：不是。奖励是 RL 训练的驱动力，直接进入策略梯度的回报计算；指标只在验证集上定期计算，用于监控训练和挑选 checkpoint，不参与参数更新。同一个 ROUGE 实现可以被包装成奖励类（`RewardFunctionRegistry` 里的 `rouge`）和指标类（`MetricRegistry`），但注册表和调用时机完全不同。

### 4.3 技术栈与依赖

#### 4.3.1 概念说明

RL4LMs 本身不发明任何轮子，它是把三类成熟库粘合到"NLP 微调"这个场景上。理解这三层分工，以后你遇到报错就知道该去哪层查：

| 层 | 承担的职责 | RL4LMs 中的角色 |
|---|---|---|
| 深度学习框架层 | 张量运算、自动求导、GPU 加速 | `torch==1.11.0`：GPT-2/T5 的前向、反传都由它执行 |
| 预训练模型与数据层 | 加载模型/tokenizer/数据集 | `transformers==4.18.0`（模型）、`datasets==2.5.1`（数据集） |
| RL 基础设施层 | 算法骨架与环境接口 | `stable-baselines3==1.5.1a5`（算法）、`gym==0.21.0`（环境接口） |

再往外还有一圈"工具与指标"依赖：

- **指标库**：`bert-score`（BERTScore）、`rouge_score`、`py-rouge`、`sacrebleu`、`nltk`、`spacy`，以及两个直接从 GitHub 安装的项目——`BLEURT`（语义评分模型）与 `gem-metrics`；
- **实验管理**：`wandb`（Weights & Biases 云端日志）、`rich`（终端美化输出）、`jsonlines`（逐行 JSON 日志）；
- **基础工具**：`pandas`、`tqdm`、`six`、`absl-py`。

#### 4.3.2 核心流程

当你在仓库根目录执行 `pip install -e .` 时，pip 的执行流程是：

```text
读取 setup.py
   │  setup() 里 install_requires = requirements.txt 的每一行
   ▼
解析并安装全部依赖（包括两个 git+https 的特殊依赖）
   │
   ▼
以 editable（可编辑/开发）模式安装 rl4lms 包本身
   │  不复制源码，而是把当前目录登记进 Python 路径
   ▼
此后 `import rl4lms` 直接映射到你克隆的这份源码
```

`-e` 的价值对你（读者）至关重要：**你阅读的源码、你加的 print 日志、你做的实验改动，会立即生效**，不需要反复重装包。这正是读源码学习时的标准姿势。

#### 4.3.3 源码精读

- [setup.py:3-4](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/setup.py#L3-L4)：`setup.py` 打开并读取 `requirements.txt` 的全部行——依赖清单只有这一个来源，改依赖只需改 `requirements.txt`。
- [setup.py:6-15](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/setup.py#L6-L15)：`setup()` 的关键参数——包名 `rl4lms`（第 7 行，`import rl4lms` 的来源）、版本 `0.2.2`（第 8 行）、一句话描述（第 9 行，"A library for training language models (LM) using RL"）、`python_requires=">=3.7"`（第 12 行）、`install_requires=requirements`（第 13 行，把 `requirements.txt` 接进安装流程）。
- [requirements.txt:12-16](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/requirements.txt#L12-L16)：技术栈最核心的五行——`stable-baselines3==1.5.1a5`、`torch==1.11.0`、`torchvision==0.12.0`、`transformers==4.18.0`（这三层库的精确版本）。
- [requirements.txt:4-7](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/requirements.txt#L4-L7)：几个"特殊"依赖——`BLEURT` 和 `gem-metrics` 用 `@ git+https://...` 语法直接从 GitHub 固定 commit 安装（安装时需要网络与 git）；`gym==0.21.0` 锁定环境接口版本。
- [requirements.txt:17-17](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/requirements.txt#L17-L17)：`wandb==0.12.15`——云端实验追踪工具，配合训练脚本的 `--log_to_wandb` 开关使用。
- [README.md:49-53](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L49-L53)：官方的本地安装三步——`git clone` → `cd RL4LMs` → `pip install -e .`。另有 Docker 备选方案（[README.md:55-59](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L55-L59)，`docker build . -t rl4lms`）。

两点提醒（读 `requirements.txt` 就能直接看出的"年代感"）：

1. 全部依赖精确锁版（`==`），是 2022 年验证过的组合。这意味着**对 Python 版本敏感**：`torch==1.11.0` 等老版本的官方 wheel 不覆盖较新的 Python。建议使用 Python 3.8~3.10 的环境；具体可用的组合待本地验证。
2. 第 4、6 行是从 GitHub 拉 git 仓库安装，公司内网或代理环境下容易在这一步失败；如果失败，可先注释掉这两行完成基础安装（代价是 BLEURT 奖励与部分 gem-metrics 指标不可用）。

#### 4.3.4 代码实践

**实践 C：完成安装并验证技术栈（本讲核心实践）**

1. **实践目标**：搭好学习环境，亲眼确认三个关键库的版本与锁定值一致。
2. **操作步骤**：
   1. 准备一个干净的 Python 环境（建议 conda/venv，Python 3.8~3.10）；
   2. 克隆并安装（即 [README.md:49-53](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L49-L53) 的官方步骤）：

      ```bash
      git clone https://github.com/allenai/RL4LMs.git
      cd RL4LMs
      pip install -e .
      ```

   3. 安装完成后打印三个核心库的版本：

      ```bash
      python -c "import torch, transformers, stable_baselines3; \
        print('torch =', torch.__version__); \
        print('transformers =', transformers.__version__); \
        print('stable_baselines3 =', stable_baselines3.__version__)"
      ```

   4. 做一次包级冒烟测试（`rl4lms/__init__.py` 只定义了一个路径常量，导入很轻，不会连带拉起重依赖）：

      ```bash
      python -c "import rl4lms; print('rl4lms import ok')"
      ```

3. **需要观察的现象**：安装过程中 pip 会逐项解析 `requirements.txt`；若看到从 `github.com/google-research/bleurt` 和 `github.com/GEM-benchmark/GEM-metrics` 下载，说明两个 git 依赖正在安装；安装可能较慢，属于正常现象。
4. **预期结果**：版本打印应输出与 `requirements.txt` 锁定值一致的三行——`torch = 1.11.0`、`transformers = 4.18.0`、`stable_baselines3 = 1.5.1a5`（对照 [requirements.txt:12-16](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/requirements.txt#L12-L16)）；冒烟测试应输出 `rl4lms import ok`。若版本不一致，说明安装没有按锁定版本解析（例如环境中已有更新版本且 pip 妥协了依赖，或网络问题导致某些包装失败），建议重建干净环境重试。**实际输出待本地验证。**
5. 如果没有任何 GPU，也不必担心：本手册的实践任务选用 gpt2、t5-base 等小模型和合成数据，CPU 也能完成小规模训练（速度较慢而已）。

#### 4.3.5 小练习与答案

**练习 1**：RL4LMs 站在哪三个层次的技术栈上？各层做什么？

> **参考答案**：PyTorch（张量计算与自动求导）；HuggingFace `transformers`/`datasets`（预训练模型、tokenizer 与数据集加载）；`stable-baselines3` + `gym`（RL 算法骨架与标准环境接口）。RL4LMs 的工作是把第三层的算法接到第一、二层的 LM 上。

**练习 2**：`pip install -e .` 中的 `-e` 是什么含义？为什么本教程强烈推荐它？

> **参考答案**：editable（开发模式）安装——不把源码拷贝进 site-packages，而是让当前目录直接映射为可导入的 `rl4lms` 包。此后对源码的任何修改（比如加调试日志）都即时生效，非常适合"边读边改"的学习方式。

**练习 3**：为什么 RL4LMs 用 `==` 把每个依赖都锁死版本，而不是 `>=`？

> **参考答案**：这套组合（`gym==0.21.0`、`transformers==4.18.0`、`stable-baselines3==1.5.1a5` 等）是经过 2000+ 实验验证的组合（[README.md:17-17](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L17-L17)），而 RL/ML 生态迭代快、接口变动频繁（gym、transformers 后续版本都有不兼容改动），精确锁定版本才能保证仓库代码与依赖行为一致、实验可复现。

## 5. 综合实践

把本讲三个模块串成一个任务：**制作你自己的"环境自检卡 + 任务选型卡"**。

**任务描述**：完成 RL4LMs 的本地安装、验证技术栈、浏览任务全景并做出第一次任务选型，把结果固化成一页笔记。这是后续所有讲义实践的前提。

**操作步骤**：

1. **安装与验证**（对应 4.3）：
   1. 创建干净环境后执行 `git clone https://github.com/allenai/RL4LMs.git && cd RL4LMs && pip install -e .`；
   2. 运行 4.3.4 的版本打印命令，把三行输出誊进笔记；
   3. 运行 `python -c "import rl4lms; print('rl4lms import ok')"`。
2. **任务浏览与选型**（对应 4.2）：
   1. `ls scripts/training/task_configs/`，把 9 个目录名誊进笔记；
   2. 从 7 类正式任务中挑一个你最感兴趣的，打开它目录下任意一个 YAML，记录 `datapool.id` 与 `reward_fn.id`；
   3. 写下你的选型句："任务是 ______，官方用 ______ 当奖励，我觉得 ______ 更/也合适，因为 ______。"
3. **定位内化**（对应 4.1）：用三到五句话写下"RL4LMs 是什么、它与 SFT 的区别"，不看本讲义。

**验收标准（自检）**：

- [ ] 版本输出三行均与 `requirements.txt` 锁定值一致（不一致需记下差异原因）；
- [ ] `import rl4lms` 冒烟测试通过；
- [ ] 笔记里有 9 个任务目录名、一条完整的选型句；
- [ ] 能口头复述 4 种算法名（PPO/NLPO/A2C/TRPO）与两类策略（causal/seq2seq）。

**产出物示例格式**（你可以直接套用）：

```text
# u1-l1 学习笔记
torch = __________ transformers = __________ stable_baselines3 = __________
rl4lms import ok? ______
任务目录（9 个）：______________________
我选的任务：______  datapool.id = ______  reward_fn.id = ______
选型理由：______________________
RL4LMs 是什么（我的话）：______________________
```

**注意**：本综合实践涉及真实安装与运行，所有具体输出**待本地验证**；若安装受阻（如 git 依赖下载失败），回到 4.3.3 的两点提醒排查。

## 6. 本讲小结

- RL4LMs 是 AI2 开源的**模块化 RL 微调库**：把文本生成建模成序列决策——状态是"prompt + 已生成前缀"，动作是一个 token，奖励来自任意函数（通常是 NLG 指标），从而优化"难以逐 token 标注、但能整体打分"的目标。
- 它与监督微调的根本区别是监督信号：SFT 需要每个位置的"正确 token"（稠密标签），RL 只需要句子/回合级的奖励分数（往往稀疏），并靠 \(\mathrm{KL}(\pi_\theta \| \pi_{\mathrm{ref}})\) 惩罚防止模型偏离原始 LM 退化成乱码。
- 组件全景是"**四大构建块 + 一个算法引擎**"：数据集（DataPoolRegistry，13 个数据池）、奖励函数（RewardFunctionRegistry，19 个奖励）、评估指标（MetricRegistry）、LM 策略（PolicyRegistry，causal 与 seq2seq 两族），外加 PPO/NLPO/A2C/TRPO 四种在线策略算法；一切经字符串 id 从注册表装配。
- 任务全景覆盖 7 类 NLP 任务（摘要、常识推理、IMDB 情感续写、表格到文本、抽象式问答、机器翻译、对话生成），另有 2 个零数据成本的合成任务，它们是本手册实践的主力。
- 技术栈三层：PyTorch（张量与求导）→ HuggingFace transformers/datasets（模型与数据）→ stable-baselines3 + gym（RL 算法与环境接口）；依赖全部用 `==` 精确锁定（2022 年组合），安装推荐 `pip install -e .` 开发模式。

## 7. 下一步学习建议

1. **下一讲（u1-l2《源码地图：从 train_text_generation.py 进入》）**：正式打开源码，学习仓库目录的职责划分，并精读唯一的训练入口脚本 `scripts/training/train_text_generation.py`——看清 CLI 参数、YAML 如何被加载、又如何分派给 Trainer。建议带着本讲 4.2.2 的"装配链"图去读，你会发现那不是抽象，而是对入口脚本行为的精确预告。
2. **先自己探路**：在等待下一讲前，试试只跑 `python scripts/training/train_text_generation.py --help`，把每个 CLI 参数记下来（这也是 u1-l2 的实践任务，提前做收益更大）。
3. **论文阅读（可选）**：通读 arXiv:2210.01241 的第 1、2 节与图 1，重点关注 GRUE 基准的组成——它能帮你把本讲的任务表放进更严谨的实验语境。
4. **工具储备**：如果你还不熟悉 `git log` / `git show` 这类只读命令，趁现在补一下——手册后续讲义会引用当前 HEAD（`97df0bd`）的永久链接来保证行号稳定，学会打开 GitHub 上指定 commit 的文件是一个实用技能。
