# 统一数据抽象：Sample 与 TextGenPool

## 1. 本讲目标

学完本讲，你应该能够：

1. 说出 `Sample` 四个字段（`id`、`prompt_or_input_text`、`references`、`meta_data`）各自的类型、默认值，以及它们在训练全链路中被谁消费；
2. 解释 `TextGenPool` 的双重身份——它既是「样本容器」（实现 `__len__` / `__getitem__`），又是「工厂」（声明 `prepare` 抽象方法），并说清 `__getitem__` 为什么返回 `(sample, 1.0)` 二元组；
3. 从 YAML 的 `datapool` 配置块出发，沿 `build_datapool` → `DataPoolRegistry.get` → `prepare(split=...)` 的调用链，解释 train/val/test 三个 split 是如何各自实例化的；
4. 浏览 `DataPoolRegistry` 中 13 个已注册数据池，理解它们如何把 HuggingFace datasets、自下载 TSV/zip 等不同来源的数据装配成统一样本格式；
5. 参照 `TestTextGenPool`，用自己准备的 10~20 条数据实现一个可注册、可被 YAML 引用的数据池子类。

## 2. 前置知识

本讲承接第 1 单元（项目定位、源码地图、YAML 跑通首次训练）。你只需记住上讲的一个结论：YAML 里的 `datapool` 配置块长这样——

```yaml
datapool:
  id: dummy_pool        # 注册表里的字符串名字
  args:
    n_samples: 50       # 传给 prepare 的关键字参数
    prompt: ''
```

框架拿着 `id` 去注册表查类，再把 `args` 喂给它。本讲回答的问题是：**这一查一喂之后，你的数据到底变成了什么？** 先补三个基础概念。

**dataclass（数据类）。** Python 的 `@dataclass` 装饰器可以自动为类生成 `__init__` 等方法：你只声明字段和类型，构造函数就自动有了。它只做「存数据」，类型注解不会在运行时强制检查（后面有个真实的坑）。

**工厂方法模式。** 「工厂」指不直接 `MyClass(...)` 手工构造对象，而是由一个统一入口按参数决定「造哪个类的实例」。RL4LMs 用 `classmethod`（类方法，第一个参数是类本身 `cls`）实现：`prepare()` 读原始数据 → 组装样本 → `cls(samples)` 返回实例。每种任务一个子类、各自重写 `prepare`，配置里换个 `id` 就换了整套数据装配逻辑。

**train / val / test 三个 split。** 机器学习的惯例：训练集用于更新参数，验证集用于选模型/调参，测试集用于最终报告。在 RL4LMs 里三者都通过**同一个类的同一个 `prepare` 方法**产生，只是传入的 `split` 参数不同——这是本讲最重要的机制之一。

另外，内置数据池大量使用 HuggingFace 的 `datasets` 库（`load_dataset("数据集名")` 会联网下载数据集并缓存到本地 `~/.cache/huggingface`）。本讲的实践任务全部设计成**零下载**即可完成，涉及联网的部分会单独标注。

## 3. 本讲源码地图

| 文件 | 作用 |
| --- | --- |
| [rl4lms/data_pools/text_generation_pool.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/text_generation_pool.py) | 本讲核心：`Sample` 数据类与 `TextGenPool` 基类，全文仅 47 行 |
| [rl4lms/data_pools/custom_text_generation_pools.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/custom_text_generation_pools.py) | 13 个内置任务数据池的实现（12 个已注册 + 1 个未注册的 `Xsum`） |
| [rl4lms/envs/text_generation/test_datapool.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_datapool.py) | `dummy_pool`：合成任务的凭空造数池，也是你写自定义池的参考模板 |
| [rl4lms/envs/text_generation/registry.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py) | `DataPoolRegistry`：`id → 类` 对照表及 `get` / `add` 方法 |
| [rl4lms/envs/text_generation/training_utils.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py) | `build_datapool` 工厂：注入 `split` 参数、调用三次注册表、把池拆成样本列表 |
| [rl4lms/envs/text_generation/observation.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py) | 消费端：`init_from_sample` 把 `Sample` 各字段转成环境观测（下一讲主角，本讲只看数据流向） |
| [rl4lms/envs/text_generation/env.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py) | 消费端：`TextGenEnv` 把带权样本装进优先级采样器 |
| [rl4lms/core_components/sampler.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/core_components/sampler.py) | `PrioritySampler`：样本权重的最终去向（细节留到下一讲） |
| [rl4lms/envs/text_generation/evaluation_utils.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/evaluation_utils.py) | 消费端：评估落盘时用 `sample.id` 标识每条预测 |
| [scripts/training/task_configs/common_gen/t5_ppo.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/common_gen/t5_ppo.yml) | 真实任务配置示例：`commongen` 数据池的 `args` 传法 |

## 4. 核心概念与源码讲解

### 4.1 Sample：一条训练数据的四字段契约

#### 4.1.1 概念说明

RL4LMs 支持 7 类 NLP 任务（摘要、情感续写、常见概念造句、表格到文本、对话、问答、翻译），原始数据形态五花八门：CNN/DM 是「文章 + 要点摘要」，CommonGen 是「概念集合 + 包含这些概念的句子」，ToTTo 是「表格 + 描述表格的句子」。如果环境、奖励、指标都要为每种格式单独写适配代码，框架就没法「可插拔」。

于是 RL4LMs 在最底层定义了一张统一契约——`Sample`：**不管原始数据长什么样，进训练循环前必须先变成 `Sample`**。环境只认 `Sample`，奖励函数只认 `Sample`，指标也只认 `Sample`。它是整个数据侧唯一贯穿全程的结构。

四个字段（注意真实字段名是 `prompt_or_input_text`，不是 `prompt`）：

| 字段 | 类型 | 默认值 | 一句话职责 |
| --- | --- | --- | --- |
| `id` | `str` | 必填 | 样本唯一标识，评估落盘时用来对上号 |
| `prompt_or_input_text` | `str` | 必填 | **状态起点**：episode 从这段文本开始生成 |
| `references` | `List[str]` | 必填 | **参考答案列表**：奖励函数与评估指标打分的依据 |
| `meta_data` | `Dict[str, Any]` | `None` | 附加信息：奖励/指标可能用到的任务专属数据 |

#### 4.1.2 核心流程

一条 `Sample` 在一次训练中的完整旅程：

```text
数据池 prepare() 构造 Sample
   │
   ├─ prompt_or_input_text ──→ env.reset() ──→ Observation.init_from_sample()
   │                                          ──→ 编码成 prompt 张量（状态起点）
   │
   ├─ references ──→ Observation.target_or_reference_texts
   │                  ──→ 奖励函数（episode 结束时对照参考打分）
   │                  ──→ 评估指标（ROUGE/BLEU/METEOR 等的 ground truth）
   │
   ├─ meta_data ──→ Observation.meta_info ──→ 奖励函数的附加输入
   │                                          （如 CommonGen 的 concepts、
   │                                           DailyDialog 的 intent/emotion）
   │
   └─ id ──→ 评估落盘 ──→ 预测 json 里的 "sample_id" 键（追踪每条预测）
```

#### 4.1.3 源码精读

**（1）契约本体：4 行字段声明。** `Sample` 是一个纯 `@dataclass`，全文只有 6 行：

[rl4lms/data_pools/text_generation_pool.py:L7-L12](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/text_generation_pool.py#L7-L12) —— 定义 `Sample` 数据类：`id`、`prompt_or_input_text`、`references` 三个必填字段，`meta_data` 默认 `None`。

```python
@dataclass(init=True)
class Sample:
    id: str
    prompt_or_input_text: str
    references: List[str]
    meta_data: Dict[str, Any] = None
```

注意 `references` 是**列表**。原因见下一条。

**（2）`prompt_or_input_text` 如何变成状态。** 环境 `reset` 时调用 `Observation.init_from_sample`，其中对 prompt 做 tokenize、按 `max_input_length` 左截断、padding 到定长：

[rl4lms/envs/text_generation/observation.py:L121-L137](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py#L121-L137) —— 把 `sample.prompt_or_input_text` 编码成 prompt 张量（含截断方向切换的细节，下一讲细讲）。

**（3）`references` 与 `meta_data` 如何进入观测。** 同一个函数里，两个字段被原样存进新建的 `Observation`：

[rl4lms/envs/text_generation/observation.py:L165-L174](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py#L165-L174) —— 组装观测：`prompt_or_input_text` 存为观测的 prompt 文本，`sample.references` 存为 `target_or_reference_texts`（参考文本）。

```python
obs = Observation(prompt_or_input_encoded_pt=prompt_outputs.input_ids,
                  ...
                  prompt_or_input_text=sample.prompt_or_input_text,
                  ...
                  target_or_reference_texts=sample.references,
                  ...
```

而 `meta_data` 的注入发生在环境一侧：

[rl4lms/envs/text_generation/env.py:L146-L164](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L146-L164) —— `TextGenEnv.reset`：从采样器抽出样本，调用 `Observation.init_from_sample(...)`，最后一个实参就是 `sample.meta_data`。

此后奖励函数每一步都能从观测里拿到它们：`env.step` 调用奖励函数时传入 `self.__current_obs.meta_info`，并在 `info` 字典里同时暴露 `reference_text` 与 `meta_info`（见 [rl4lms/envs/text_generation/env.py:L124-L142](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L124-L142)）。

**（4）`id` 的去向：预测落盘。** 评估时每个样本的预测会被写成字典，其中：

[rl4lms/envs/text_generation/evaluation_utils.py:L79](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/evaluation_utils.py#L79) —— 预测字典里写入 `"sample_id": sample.id`，随预测 json 落到结果目录，用于事后核对「这条生成对应哪条输入」。

**（5）多参考的真实用例。** `references` 为什么是列表？看 NarrativeQA（叙事问答，一个问题可能有多个标准答案）：

[rl4lms/data_pools/custom_text_generation_pools.py:L324-L334](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/custom_text_generation_pools.py#L324-L334) —— 用 `defaultdict(list)` 把同一问题的多个答案聚成一列，构造 `references=[多个答案]` 的样本。

```python
prompts_and_answers = defaultdict(list)
for _, (prompt, answer) in split_df.iterrows():
    prompts_and_answers[prompt].append(answer)
...
sample = Sample(id=f"{split}_{ix}",
                prompt_or_input_text=cls.normalize_text(prompt, False),
                references=[cls.normalize_text(answer, True) for answer in answers])
```

多数指标（如 ROUGE 取各参考的最大值）天然支持多参考，所以列表是比单个字符串更通用 的选择。

#### 4.1.4 代码实践

**实践目标**：不依赖任何模型和数据下载，亲手构造 `Sample` 并验证四字段的类型与默认值；再通过阅读代码确认各字段的消费点。

**操作步骤**（以下为示例代码，保存为 `explore_sample.py` 运行）：

```python
# 示例代码：只需已安装 rl4lms（本步不依赖 torch/transformers）
from rl4lms.data_pools.text_generation_pool import Sample

# 1. 构造一条三字段齐全的样本
s1 = Sample(id="train_0",
            prompt_or_input_text="One two three",
            references=["1 2 3", "1 2 3 4"])
# 2. 省略 meta_data
s2 = Sample(id="train_1", prompt_or_input_text="x", references=[])

print(type(s1.id), type(s1.references), s1.meta_data)
print(s2.meta_data)          # 预期输出 None
print(s1)                    # dataclass 自动生成的 repr
```

**需要观察的现象**：
1. `s1.meta_data` 与 `s2.meta_data` 都是 `None`（默认值）；
2. `references` 保持你传入的列表原样；
3. `print(s1)` 能直接打印出全部字段——`@dataclass` 自动生成的 `__repr__` 在调试时非常有用。

**预期结果**：三条 print 均正常执行，第二条输出 `None`。

**延伸（需联网，待本地验证）**：`observation.py` 自带一个演示入口，[rl4lms/envs/text_generation/observation.py:L184-L188](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py#L184-L188) 构造了一条 `Sample("1", "Hello, this is cool", ["it is good", "going well"])` 并展示观测初始化。运行 `python -m rl4lms.envs.text_generation.observation` 需要下载 gpt2 分词器（仅几 MB），预期看到 `references` 出现在观测的 `target_or_reference_texts` 里。

#### 4.1.5 小练习与答案

**练习 1**：合成任务的 `dummy_pool` 把 `references` 设成了空列表 `[]`（见 [rl4lms/envs/text_generation/test_datapool.py:L7-L10](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_datapool.py#L7-L10)），训练为什么没崩？

**答案**：`increasing_numbers` 奖励与指标只检查「生成文本是否为递增数字序列」，从不读 `references`。空列表是合法的——但一旦换用 ROUGE/BLEU 这类依赖参考文本的奖励，空参考会让打分失真。所以「能不能留空」取决于你配的奖励/指标是否消费参考。

**练习 2**：`Sample` 的 `meta_data` 忘了传会怎样？

**答案**：什么也不会发生——它默认 `None`，观测里 `meta_info=None` 会一路传下去；只有当你的奖励函数试图从 `meta_info` 里取键时才会报 `TypeError`。

**练习 3**：为什么 `id` 要在数据池阶段就构造好（如 `f"{split}_{ix}"`），而不是评估时再生成？

**答案**：评估落盘的 `"sample_id"` 直接取 `sample.id`（[evaluation_utils.py:L79](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/evaluation_utils.py#L79)）。带 split 前缀的 id 让你在 val/test 的预测文件里能一眼分辨样本来源，也保证不同 split 的样本编号不冲突。

### 4.2 TextGenPool 与 prepare 工厂方法

#### 4.2.1 概念说明

`Sample` 解决了「数据长什么样」，`TextGenPool` 解决「数据从哪来、怎么装」。它有两重身份：

1. **容器**：内部就是一个 `List[Sample]`，提供 `__len__`、`__getitem__`、`sample()` 等读取接口；
2. **工厂**：声明了抽象类方法 `prepare(**args) -> TextGenPool`，规定「每种任务的数据池必须自己实现『从原始数据到样本列表』的装配逻辑」。

三个值得注意的设计细节：

- **`prepare` 用的是 `@abstractclassmethod`（抽象类方法），但 `TextGenPool` 并没有继承 `ABC`**。这意味着 `TextGenPool` 本身可以被直接实例化（不实现任何东西也不会报错），只有当你真的调用 `prepare` 时才会抛 `NotImplementedError`。它靠的是「纪律」而非语言层面的强制——这是读这个库时要有心理准备的点。
- **`__getitem__` 返回的不是 `Sample`，而是 `(sample, 1.0)` 二元组**。多出来的 `1.0` 是**采样权重**：环境内部用它做优先级采样，默认全 1.0 即均匀采样。权重的作用将在下一讲展开。
- **`__getitem__` 越界时抛 `StopIteration` 而不是 `IndexError`**。配合 Python 的序列迭代协议，`for sample, weight in pool` 这样的写法可以干净地遍历整个池（Python 3.7+ 支持以 `StopIteration` 终止旧式序列迭代），`build_datapool` 正是这么用的。

#### 4.2.2 核心流程

从 YAML 到三个数据池实例的完整链路：

```text
YAML datapool 块: {id: dummy_pool, args: {n_samples: 50, prompt: ''}}
   │
   └─ build_datapool(datapool_config)            # training_utils.py
        │  把 args 复制为 kwargs
        ├─ kwargs["split"] = "train"  → DataPoolRegistry.get(id, kwargs)
        │        → TestTextGenPool.prepare(split="train", n_samples=50, prompt='')
        ├─ kwargs["split"] = "val"    → … prepare(split="val", …)
        └─ kwargs["split"] = "test"   → … prepare(split="test", …)
             │
             └─ samples_by_split = {
                  "train": [(sample, weight) 列表]   # 保留权重，给训练环境
                  "val":   [sample 列表]             # 只要样本，给评估
                  "test":  [sample 列表]
                }
```

关键机制：**`split` 参数不是写在 YAML 里的，而是 `build_datapool` 注入的**——同一个 `prepare` 被调用三次，每次换一个 split。这就是「三份数据池」的来历：不是加载一次再切片，而是每份数据池独立装配。

#### 4.2.3 源码精读

**（1）基类全景：容器部分。**

[rl4lms/data_pools/text_generation_pool.py:L15-L30](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/text_generation_pool.py#L15-L30) —— `TextGenPool.__init__` 保存样本列表；`__len__` 返回池大小；`__getitem__` 越界抛 `StopIteration`、正常时返回 `(sample, 1.0)`（样本 + 均匀采样权重）；`sample()` 随机抽一条。

```python
class TextGenPool:
    def __init__(self, samples: List[Sample]):
        self._samples = samples

    def __getitem__(self, ix: int) -> Sample:
        if ix >= len(self):
            raise StopIteration
        sample = self._samples[ix]
        return sample, 1.0      # ← 权重就在这里诞生
```

**（2）基类全景：工厂部分。**

[rl4lms/data_pools/text_generation_pool.py:L32-L37](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/text_generation_pool.py#L32-L37) —— 声明抽象工厂方法 `prepare`：每个子类必须重写它，负责「原始数据 → `List[Sample]` → `cls(samples)`」。

[rl4lms/data_pools/text_generation_pool.py:L39-L47](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/text_generation_pool.py#L39-L47) —— 另有一个 `split(split_ratios)` 辅助方法：按比例把一个池切成多个子池。**但请注意：全仓库没有任何地方调用它**（可以用 `grep` 验证）。实际切分逻辑都发生在各数据池的 `prepare` 内部（如 IMDB 在 train/val 之间自己做 80/20 切分）。它更像是留给使用者的备用 API——读源码时要能区分「存在的 API」和「被使用的 API」。

**（3）调用方：`build_datapool` 工厂。**

[rl4lms/envs/text_generation/training_utils.py:L58-L68](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L58-L68) —— 内部函数 `_get_datapool_by_split` 把 YAML 的 `args` 复制出来、**强行注入 `split` 键**，然后交给 `DataPoolRegistry.get`；紧接着对 `"train"`、`"val"`、`"test"` 各调用一次。

```python
def _get_datapool_by_split(split: str):
    kwargs = datapool_config.get("args", {})
    kwargs["split"] = split              # ← split 在这里被注入
    dp_split = DataPoolRegistry.get(datapool_config["id"], kwargs)
    return dp_split

train_datapool = _get_datapool_by_split("train")
val_datapool = _get_datapool_by_split("val")
test_datapool = _get_datapool_by_split("test")
```

这也解释了上讲 YAML 里 `dummy_pool` 的 `args` 只有 `n_samples` 和 `prompt`：`split` 是框架注入的，写进 YAML 反而多此一举。

[rl4lms/envs/text_generation/training_utils.py:L70-L76](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L70-L76) —— 三个池被拆包成 `samples_by_split` 字典：**train 保留 `(sample, weight)` 权重元组**（供环境的优先级采样器使用），val/test 只要样本。

**（4）注册表：`id → 类` 的解析点。**

[rl4lms/envs/text_generation/registry.py:L104-L112](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L104-L112) —— `DataPoolRegistry.get`：按 `id` 查类、调 `prepare(**kwargs)` 实例化；`add`：把新类登记进 `_registry`（这是你接入自定义数据池的入口，第 6 单元详讲）。

```python
@classmethod
def get(cls, datapool_id: str, kwargs: Dict[str, Any]) -> TextGenPool:
    datapool_cls = cls._registry[datapool_id]   # id 不存在 → KeyError
    datapool = datapool_cls.prepare(**kwargs)
    return datapool
```

**（5）权重的去向（一句话预告）。** train split 的 `(sample, weight)` 最终被 `TextGenEnv` 装进 `PrioritySampler`：

[rl4lms/envs/text_generation/env.py:L89-L91](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L89-L91) —— 环境构造时逐条 `sampler_for_replaying.add(sample, weight)`。

采样概率正比于 \( w_i^{\alpha} \)（\( w_i \) 为权重、\( \alpha \) 为 `priority_scale`，见 [rl4lms/core_components/sampler.py:L26-L28](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/core_components/sampler.py#L26-L28)）；环境默认 \( \alpha = 0 \)，即所有权重 \( w_i^0 = 1 \)，均匀采样。机制细节留给下一讲。

#### 4.2.4 代码实践

**实践目标**：绕开注册表和训练器，直接调用 `TestTextGenPool.prepare` 装配三个 split，验证「一个 `prepare`、三次调用」的机制，并亲眼看到 `(sample, 1.0)` 权重元组。

**操作步骤**（示例代码，零下载、不依赖 torch/transformers）：

```python
# 示例代码：explore_pool.py
from rl4lms.envs.text_generation.test_datapool import TestTextGenPool

# 1. 同一个类、同一个方法，只是 split 参数不同
for split in ["train", "val", "test"]:
    pool = TestTextGenPool.prepare(split=split, prompt="One two", n_samples=10)
    print(split, "长度 =", len(pool))

# 2. 观察 __getitem__ 返回的二元组
pool = TestTextGenPool.prepare(split="train", prompt="One two", n_samples=10)
item = pool[0]
print("pool[0] =", item)
s, w = item
print("样本字段:", s.id, repr(s.prompt_or_input_text), s.references)

# 3. 观察旧式序列迭代：for 直接解包 (sample, weight)
unpacked = [(s.id, w) for s, w in pool]
print("迭代前 3 项:", unpacked[:3])

# 4. 越界行为
try:
    pool[10]        # 池里只有 10 条（0~9）
except StopIteration:
    print("越界抛出 StopIteration —— 这就是 for 循环能干净终止的原因")
```

**需要观察的现象**：三次 `prepare` 各返回一个独立实例；`pool[0]` 是 `(Sample, 1.0)` 元组；列表推导式 `[s.id for s, w in pool]` 恰好得到 0~9 共 10 个 id 后自动停止；越界访问触发 `StopIteration`。

**预期结果**：三个 split 打印出的长度都是 10（`dummy_pool` 不区分 split 内容）；`pool[0]` 输出形如 `(Sample(id=0, prompt_or_input_text='One two', references=[], meta_data=None), 1.0)`。注意这里的 `id=0` 是 **int**——`TestTextGenPool.prepare` 直接把循环变量 `ix` 传给了 `id`（[rl4lms/envs/text_generation/test_datapool.py:L7-L10](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_datapool.py#L7-L10)），与类型注解 `id: str` 不符，但 dataclass 不做运行时类型检查，所以不报错。这是个真实的「注解仅供参考」案例。

**延伸（需联网，待本地验证）**：[rl4lms/data_pools/custom_text_generation_pools.py:L585-L589](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/custom_text_generation_pools.py#L585-L589) 是文件自带的 `__main__` 演示，调用 `IMDB.prepare("test", 42)` 并打印 `dp[0]`。运行 `python -m rl4lms.data_pools.custom_text_generation_pools` 需要先联网下载 IMDB 数据集。

#### 4.2.5 小练习与答案

**练习 1**：`build_datapool` 总共调用了几次 `prepare`？为什么这样设计而不是加载一次数据再切三份？

**答案**：三次（train/val/test 各一次）。因为多数公开数据集本身就自带官方划分（如 `load_dataset` 的 `train/validation/test`），各 split 分别装配能直接用官方划分，避免自己随机切分造成评估口径与官方不可比。而像 IMDB 没有官方 val，就在 `prepare` 内部用 `shuffle(seed)` 后按 80/20 自切。

**练习 2**：如果 YAML 里 `datapool.id` 写错（如 `dumy_pool`），错误在哪个环节、以什么形式暴露？

**答案**：在 `DataPoolRegistry.get` 的 `cls._registry[datapool_id]` 处抛 `KeyError`，发生在 Trainer 装配阶段（`build_datapool`），训练还没开始——这正是第 1 讲说「id 拼错在装配阶段即报错」的具体落点。

**练习 3**：直接 `TextGenPool([sample1, sample2])` 实例化基类，会发生什么？

**答案**：实例化成功（它不是 `ABC`，`abstractclassmethod` 不会拦截构造），`len()`、`pool[0]` 都能用；只有调 `pool.prepare(...)` 才抛 `NotImplementedError`。所以「能不能实例化」和「是不是完整的任务数据池」是两回事。

### 4.3 内置数据池与注册表

#### 4.3.1 概念说明

`DataPoolRegistry._registry` 里登记着 13 个数据池，覆盖 GRUE 基准的主要任务：

| 注册 id | 类 | 任务 | prompt 怎么构造 | references 怎么来 | meta_data 存什么 |
| --- | --- | --- | --- | --- | --- |
| `dummy_pool` | `TestTextGenPool` | 合成任务（冒烟测试） | 固定字符串 | 空列表 | 无 |
| `imdb` | `IMDB` | 情感续写（causal） | 影评前 50% 词 | 影评全文 | 无 |
| `imdb_seq2seq` | `IMDBForSeq2Seq` | 正面影评生成（监督基线） | 影评前 50% 词 | 影评后 50% 词 | 原文全文 |
| `commongen` | `CommonGen` | 概念共现造句 | 概念拼接 + 前缀 | 包含概念的句子 | `concepts` 概念列表 |
| `totto` | `ToTTo` | 表格到文本 | 线性化的子表格 | 表格描述句（test 为空串） | `raw_table` 原始表格 |
| `cnn_daily_mail` | `CNNDailyMail` | 新闻摘要 | `prompt_prefix + 文章 + prompt_suffix` | highlights 要点 | 无 |
| `narrative_qa` | `NarrativeQA` | 叙事问答 | 规范化后的问题 | **多个**标准答案 | 无 |
| `wmt16` | `WMT` | 机器翻译 | 源语言句（可加前后缀） | 目标语言句 | 无 |
| `wmt14_processed_en_de` | `WMT14PreprocessedEnDe` | 机器翻译（预处理版） | 英文句 | 德文句 | 无 |
| `wmt16newsonly` | `WMT16NewsOnlyDatasetEnDe` | 机器翻译（新闻领域） | 英文句 | 德文句 | 无 |
| `iwslt2017en_de` | `IWSLT2017EnDe` | 口语翻译 | 英文句 | 德文句 | 无 |
| `crd3` | `CRD3DialogueGeneration` | 角色扮演对话生成 | 最近若干轮对话 + 说话人名 | 当前台词 | 无 |
| `daily_dialog` | `DailyDialog` | 日常对话 | 最近 `context_size` 轮（`<EOU>` 连接） | 下一句台词 | `emotion` / `intent` |

数据来源只有三种模式，理解了这三种，你就能读懂任何一个池：

1. **HuggingFace datasets**（占大头）：`load_dataset(...)` 拉取，逐条转成 `Sample`；
2. **自下载原始文件**：NarrativeQA 从远程 URL 下载 TSV，CRD3 从 GitHub 下载 zip 解析 JSON；
3. **凭空生成**：`dummy_pool` 用循环直接造样本，零数据成本——这就是第 1 单元合成任务的实现。

还有一个容易忽略的事实：`custom_text_generation_pools.py` 里其实定义了 **13** 个类，但只有 **12** 个被注册（加上 `test_datapool.py` 的 `TestTextGenPool`，注册表正好 13 项）。没注册的那个是 `Xsum`——下一小节带你验证。

#### 4.3.2 核心流程

任选一个数据池，`prepare` 的骨架都一样：

```text
prepare(split, ...):
  1. 按法定取值映射 split 名（val → validation 等，未知的 split 抛 NotImplementedError）
  2. 加载该 split 的原始数据（load_dataset / 下载 TSV / 解析 JSON）
  3. for 每条原始记录:
       a. 拼 prompt 文本（模板、截断、前后缀）
       b. 提取参考答案（一条或多条）
       c. （可选）打包 meta_data
       d. 构造 Sample(id=f"{split}_{ix}", ...) 并 append
  4. return cls(samples)   # 注意返回的是 cls，不是写死的类名
```

最后一步 `cls(samples)` 而非 `CommonGen(samples)` 是个地道的小技巧：将来有人继承你的池，拿到的实例仍是子类类型。

#### 4.3.3 源码精读

**（1）注册表全景。**

[rl4lms/envs/text_generation/registry.py:L87-L102](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L87-L102) —— `DataPoolRegistry._registry` 字典：13 个 `id → 类` 条目一字排开。YAML 里的 `datapool.id` 能用的名字就只有这 13 个。

**（2）split 名映射的公共约定。**

[rl4lms/data_pools/custom_text_generation_pools.py:L145-L155](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/custom_text_generation_pools.py#L145-L155) —— `CommonGen.gen_split_name` 静态方法：把 RL4LMs 的法定 split 名（`train`/`val`/`test`）映射成 HF datasets 的名字（`val` → `validation`），未知值抛 `NotImplementedError`。CNNDailyMail、WMT 等池直接复用它。

**（3）本讲实践重点：CNNDailyMail 的 `prepare`。**

[rl4lms/data_pools/custom_text_generation_pools.py:L175-L182](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/custom_text_generation_pools.py#L175-L182) —— 签名：`prepare(cls, split, prompt_suffix="", prompt_prefix="", truncate_article=None, max_size=None)`。

[rl4lms/data_pools/custom_text_generation_pools.py:L190-L197](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/custom_text_generation_pools.py#L190-L197) —— 三件事：`truncate_article` 非空时用 nltk 分词后只保留前 N 个 token（截断长文章）；prompt 按固定顺序拼接；参考取 highlights。

```python
if truncate_article is not None:
    tokens = word_tokenize(item["article"])
    tokens = tokens[:truncate_article]
    item["article"] = " ".join(tokens)

sample = Sample(id=f"{split}_{ix}",
                prompt_or_input_text=prompt_prefix +
                item["article"] + prompt_suffix,
                references=[item["highlights"]]
                )
```

[rl4lms/data_pools/custom_text_generation_pools.py:L202-L203](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/custom_text_generation_pools.py#L202-L203) —— `max_size` 到量即停，是调试时避免全量加载数据的「小阀门」。

**`prompt_prefix` 的用途**：在文章正文**前面**加一段固定指令文本。对 seq2seq 模型（如 T5）这是标准做法——摘要任务的 `t5_ppo.yml` 之外，CommonGen 的默认前缀甚至就是 `"summarize: "`。它让模型在 decoder 端「知道自己在干什么」。与 `prompt_suffix`（加在正文后，常用于风格提示词如 `TL;DR:`，见 Xsum 池 [rl4lms/data_pools/custom_text_generation_pools.py:L158-L172](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/custom_text_generation_pools.py#L158-L172)）一前一后，组合出「指令 + 正文 + 风格提示」的 prompt 模板。

**（4）一个跨模块耦合的坑：prompt 模板会「泄漏」进奖励函数。**

[rl4lms/data_pools/custom_text_generation_pools.py:L126-L129](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/custom_text_generation_pools.py#L126-L129) —— CommonGen 池把概念列表用 `prefix` 包在 prompt 前面（注意类的默认 `prefix="summarize: "` 只是占位）。

[scripts/training/task_configs/common_gen/t5_ppo.yml:L39-L45](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/common_gen/t5_ppo.yml#L39-L45) —— 真实配置里 `prefix` 被设为 `"generate a sentence with: "`。

[rl4lms/envs/text_generation/reward.py:L80-L94](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L80-L94) —— 而 `CommonGenPenaltyShapingFunction`（CommonGen 的奖励塑形函数）**硬编码**了 `prefix = "generate a sentence with: "`，靠 `prompt_text.split(prefix)` 从 prompt 里反解出概念，惩罚「把 prompt 内容复述进生成」的行为。

```python
prompt_text = next_observation.prompt_or_input_text
prefix = "generate a sentence with: "
concept_n_grams = prompt_text.split(prefix)[1][:-1]
```

结论：**数据池的 prompt 模板不是纯「数据格式」问题，它会与奖励函数形成隐式契约**。你改模板时必须检查下游奖励是否依赖它——这个坑在 u7-l1 接入新任务时还会再提醒。

**（5）meta_data 的两个真实用例。**

[rl4lms/data_pools/custom_text_generation_pools.py:L92-L98](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/custom_text_generation_pools.py#L92-L98) —— ToTTo 把整张原始表格塞进 `meta_data={"raw_table": item}`，供 PARENT/BLEU-toTTo 等表格专属指标使用（那些指标需要表格结构才能算分）。

[rl4lms/data_pools/custom_text_generation_pools.py:L566-L577](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/custom_text_generation_pools.py#L566-L577) —— DailyDialog 把每句话的 `emotion` 和 `intent` 标签存进 `meta_data`，供意图分类奖励（`intent_accuracy`）与 `scripts/reward-modeling/` 下的分类器训练脚本消费（u3-l4 详讲）。

**（6）未注册的池：Xsum。**

[rl4lms/data_pools/custom_text_generation_pools.py:L158-L172](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/custom_text_generation_pools.py#L158-L172) —— `Xsum.prepare` 定义完整、逻辑正确，但对照注册表 `L88-L102` 找不到 `"xsum"` 条目，所以 YAML 里写 `id: xsum` 会 `KeyError`。「实现了」和「接入了」之间隔着一次 `Registry.add`（或直接改注册表字典）——想用它，你可以自己注册（见综合实践）。

**（7）参考模板：TestTextGenPool。**

[rl4lms/envs/text_generation/test_datapool.py:L4-L12](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_datapool.py#L4-L12) —— 全文 12 行：忽略 `split`，循环造 `n_samples` 条同样的 `Sample`，返回 `cls(samples)`。这是「最小可用数据池」的极限形态，也是你写 `MyDataPool` 的起点。

```python
class TestTextGenPool(TextGenPool):
    @classmethod
    def prepare(cls, split: str, prompt: str, n_samples=100):
        samples = [Sample(id=ix,
                          prompt_or_input_text=prompt,  # a dummy prompt
                          references=[]
                          ) for ix in range(n_samples)]
        pool_instance = cls(samples)
        return pool_instance
```

#### 4.3.4 代码实践

**实践目标**：吃透 `CNNDailyMail.prepare` 的 `prompt_prefix` / `prompt_suffix` / `truncate_article` / `max_size` 四个参数，不下载 CNN/DM 也能验证拼接逻辑。

**操作步骤**：

1. 打开 [rl4lms/data_pools/custom_text_generation_pools.py:L175-L206](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/custom_text_generation_pools.py#L175-L206)，逐行阅读 `prepare`，给以下几处写下你的中文注释：
   - `L179-L181`：`prompt_suffix` / `prompt_prefix` / `truncate_article` / `max_size` 的默认值；
   - `L184`：为什么借用 `CommonGen.gen_split_name` 而不是自己写映射；
   - `L190-L193`：`truncate_article` 的截断发生在词级，且依赖 nltk 的 `word_tokenize`（运行时需要 nltk 数据，纯阅读无碍）；
   - `L196-L197`：拼接顺序 `prompt_prefix + article + prompt_suffix`，**prefix 在正文前**；
   - `L202-L203`：`ix == max_size-1` 时 break，即最多加载 `max_size` 条。
2. 用零下载的小脚本验证你对拼接顺序的理解（示例代码）：

```python
# 示例代码：模拟 CNNDailyMail 的 prompt 拼接（不含数据加载）
prompt_prefix, prompt_suffix = "summarize: ", "\nTL;DR:"
article = "The quick brown fox jumps over the lazy dog."
print(prompt_prefix + article + prompt_suffix)
# 预期：summarize: 在最前，TL;DR 提示在文章之后
```

3. （可选，需联网下载 CNN/DM，待本地验证）真正调用 `CNNDailyMail.prepare(split="val", max_size=5, prompt_prefix="summarize: ")`，打印 `pool[0]` 的 prompt 开头 100 个字符，核对你写的注释。

**需要观察的现象**：步骤 2 的输出中，`summarize: ` 紧贴文章开头、`TL;DR` 在文章结尾之后；如果你把 prefix 和 suffix 顺序记反了，这一步会立刻暴露。

**预期结果**：注释完整覆盖 5 处代码点；模拟脚本的输出与「指令在前、正文居中、风格提示在后」一致。

#### 4.3.5 小练习与答案

**练习 1**：`imdb` 与 `imdb_seq2seq` 两个池都用 IMDB 数据，为什么 references 一个是「影评全文」、一个是「影评后半」？

**答案**：`imdb`（[L209-L238](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/custom_text_generation_pools.py#L209-L238)）做的是**续写任务**：prompt 为前 50% 词，模型应续写出完整影评，参考即全文；`imdb_seq2seq`（[L241-L283](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/custom_text_generation_pools.py#L241-L283)）是**seq2seq 格式的监督基线**：前后各 50% 天然构成「输入→输出」对，且训练集只保留正面样本。同一份原始数据，不同任务定义产生不同的 `Sample` 划分方式。

**练习 2**：想在 YAML 里用 `id: xsum` 会发生什么？如何最小代价地让它可用？

**答案**：`DataPoolRegistry.get` 抛 `KeyError`（注册表无此条目）。最小代价：在你的训练入口脚本里先 `DataPoolRegistry.add("xsum", Xsum)` 再启动 Trainer——不需要改源码仓库（该池的 `prepare` 已完整实现）。

**练习 3**：`ToTTo.prepare` 在 test split 上为什么把 references 设成 `[""]` 而不是 `[]`？

**答案**：见 [rl4lms/data_pools/custom_text_generation_pools.py:L35-L36](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/custom_text_generation_pools.py#L35-L36) 的注释：官方 ToTTo 测试集没有公开参考句，留空串是为了**避免指标计算时因空引用列表崩溃**——这是「数据契约」里防御性编程的典型例子（与练习 4.1-1 呼应）。

## 5. 综合实践

把本讲三个模块串成一个闭环：**实现自己的数据池 → 三个 split 实例化 → 注册 → 与 YAML 无缝衔接**。

**任务描述**：准备 10~20 条你自己的数据（任何形式：几个技术名词 + 造句、几段歌词开头、几条常识问答，甚至手打 10 句中文都可以），实现 `MyDataPool` 并验证。

**参考实现**（示例代码，`my_datapool.py`）：

```python
# 示例代码：最小自定义数据池
from typing import List
from rl4lms.data_pools.text_generation_pool import TextGenPool, Sample

# 1. 你自己的原始数据：(prompt, reference) 二元组
MY_DATA = [
    ("One two", "1 2 3"),
    ("Red green", "Red green blue"),
    # ……凑满 10~20 条
]


class MyDataPool(TextGenPool):
    @classmethod
    def prepare(cls, split: str) -> 'TextGenPool':
        # 2. 自行划分 train/val/test：演示 80/10/10 比例切分
        n = len(MY_DATA)
        n_train, n_val = int(n * 0.8), int(n * 0.1)
        ranges = {"train": (0, n_train),
                  "val":   (n_train, n_train + n_val),
                  "test":  (n_train + n_val, n)}
        start, end = ranges[split]

        # 3. 装配成统一格式
        samples = [Sample(id=f"{split}_{ix}",
                          prompt_or_input_text=prompt,
                          references=[ref])
                   for ix, (prompt, ref) in enumerate(MY_DATA[start:end])]
        return cls(samples)


if __name__ == "__main__":
    # 4. 零依赖自测：三个 split 各实例化一次（对照 4.2 的机制）
    for split in ["train", "val", "test"]:
        pool = MyDataPool.prepare(split=split)
        print(f"{split}: {len(pool)} 条, 权重示例 = {pool[0][1]}")
    train_pool = MyDataPool.prepare(split="train")
    print("第一条训练样本:", train_pool[0][0])
```

**操作步骤**：

1. 把上面代码存为 `my_datapool.py`（注意：不要放进 `rl4lms/` 源码目录，也**不要修改仓库源码**；建议放在仓库外或教程目录），填入你的 10~20 条数据；
2. 直接运行 `python my_datapool.py` 完成自测——**这一步不需要 torch/transformers，也不需要联网**；
3. 阅读并注释 `CNNDailyMail.prepare`（4.3.4 的步骤 1），说明 `prompt_prefix` 如何参与 prompt 拼接；
4. （可选，需完整安装 rl4lms 且 import registry 会拉起 torch/sb3/transformers，待本地验证）在你的训练入口里注册：

```python
# 示例代码：注册后即可在 YAML 里写 datapool.id: my_pool
from rl4lms.envs.text_generation.registry import DataPoolRegistry
from my_datapool import MyDataPool
DataPoolRegistry.add("my_pool", MyDataPool)
```

5. （可选，待本地验证）把合成任务 `gpt2_ppo.yml` 复制一份，仅把 `datapool` 块改成 `id: my_pool`（args 留空，因为你的 `prepare` 只收 `split`），跑 2~3 个 iter 验证装配链可用。

**需要观察的现象**：步骤 2 打印出三个 split 的条数（如 20 条数据 → 16/2/2，注意 `int()` 截断导致 val/test 可能偏少——这本身就值得一问：20 条的 10% 是 `int(2.0)=2`，但换成 15 条时 val 就只剩 1 条了）；每条样本权重均为 `1.0`；`prompt_or_input_text`/`references` 与你的原始数据一一对应。

**预期结果**：自测脚本无异常跑完；注释能准确说出 `prompt_prefix + article + prompt_suffix` 的拼接顺序与用途。注册与训练环节若本机暂无环境，标注待本地验证即可。

## 6. 本讲小结

- `Sample` 是全框架唯一的数据契约：`id`（落盘追踪）、`prompt_or_input_text`（状态起点）、`references`（奖励与指标的 ground truth，天生支持多参考）、`meta_data`（任务专属附加信息）。
- 字段的消费点分散在三处：观测初始化（observation.py）、奖励函数与 `info` 字典（env.py）、预测落盘（evaluation_utils.py）；改字段语义前先 grep 消费点。
- `TextGenPool` = 容器 + 工厂：`__getitem__` 返回 `(sample, 1.0)` 权重元组，`prepare` 是每个数据池必须重写的装配入口；`split()` 方法存在但全仓库无人调用。
- 三个 split 不是「加载一次再切」，而是 `build_datapool` 注入 `split` 参数后**各调用一次 `prepare`**；多数池用官方划分，IMDB 自己做 80/20。
- 注册表是「实现」与「可用」之间的关卡：13 个 id 可直接用；`Xsum` 实现了但没注册，写进 YAML 会 `KeyError`；自己接入只需 `DataPoolRegistry.add`。
- 数据池的 prompt 模板会与奖励函数形成隐式契约（CommonGen 的 `prefix` 被奖励塑形函数硬编码依赖），改模板前必须检查下游。

## 7. 下一步学习建议

本讲你已把「数据长什么样、从哪来」彻底弄清，但刻意留下了两个消费端的黑盒：观测张量的具体布局，以及环境如何用 `(sample, weight)` 做采样。下一讲 **u2-l2「把文本生成变成 gym 环境：TextGenEnv」** 会打开这两个黑盒：精读 `TextGenEnv.reset` 如何用 `PrioritySampler` 按 `weight^priority_scale` 抽样本、`Observation.init_from_sample` 如何把本讲的 `prompt_or_input_text` 编码成六键观测空间，以及 `step` 如何判定 done、调用奖励。

如果你更想先动手，建议这样热身下一讲：把综合实践里的 `MyDataPool` 配上 `increasing_numbers` 奖励，试着不通过训练器、直接构造 `TextGenEnv` 跑几个随机 episode——正是 u2-l2 的代码实践任务。此外，可以提前浏览 [rl4lms/envs/text_generation/observation.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/observation.py) 自带的 `__main__` 演示（L184 起），它在下一讲会反复出现。
