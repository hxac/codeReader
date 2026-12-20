# 实战：从零接入一个新任务

## 1. 本讲目标

学完本讲，你应该能够：

1. 独立完成 RL4LMs 的「任务接入闭环」：实现 TextGenPool 子类 → 选择或实现奖励与指标 → 注册三件套 → 编写 YAML → 训练并验收产物，全程不需要修改框架核心代码。
2. 为不同类型的任务做出正确的奖励选型：规则型、指标型（单样本 / 批式）、学习型（分类器 / 偏好模型），并理解「奖励驱动训练、指标只做监控」的两条通道为什么必须同口径。
3. 排解接入新任务时最常见的坑：prompt 模板的隐式契约、split 命名、长度参数对齐、参考文本缺失、注册时机等。

本讲是第 1～6 单元所有知识的「合体技」：数据池来自 [u2-l1]，奖励来自 [u3-l1]/[u3-l2]/[u3-l4]，指标与评估管线来自 [u3-l3]，配置装配来自 [u1-l3]/[u6-l1]，注册表来自 [u6-l2]。

## 2. 前置知识

### 2.1 什么叫「接入一个新任务」

在 RL4LMs 的语境里，一个「任务」= 一组 (prompt, 参考答案) 样本 + 一个告诉模型「什么叫生成得好」的奖励函数。框架本身（环境、rollout、算法、训练器）对任务一无所知——它只通过三张注册表认识你的组件。所以接入新任务**不碰算法、不碰环境、不碰策略**，你只交付三样东西：数据池、奖励、指标，再用一张 YAML 把它们串起来。

这正是 [u1-l1] 讲过的「四大构建块」设计的回报：可插拔的边界早在架构期就画好了。

### 2.2 两条你必须滚瓜烂熟的契约

**奖励契约**（[u3-l1]）：奖励是可调用对象，每步被环境调用一次：

```python
reward_fn(prev_obs, action: int, current_obs, done: bool, meta_info=None) -> float
```

稀疏奖励的写法是 `if done: 打分 else: return 0`；生成中的文本从 `current_obs.context_text` 拿，参考文本从 `current_obs.target_or_reference_texts` 拿。

**指标契约**（[u3-l3]）：指标只被评估管线批量调用：

```python
metric.compute(prompt_texts, generated_texts, reference_texts,
               meta_infos=None, model=None, split_name=None)
    -> Dict[str, (句子级分数列表或 None, 语料级分数)]
```

两者的关键差别：奖励逐步进 buffer 参与训练；指标批量调用、只写日志。奖励与指标可以（而且建议）复用同一个打分函数。

### 2.3 注册表与时机纪律

[u6-l2] 的核心结论：三张表 `DataPoolRegistry` / `RewardFunctionRegistry` / `MetricRegistry` 都是「类属性字典 + get/add」，`Registry.add` 是运行时注册的标准姿势，但**必须发生在 `OnPolicyTrainer` 构造之前**——因为 Trainer 构造函数内部立即执行 `_setup`，把配置块装配成运行时对象。官方文档同样指出最后一步是把组件加进 registry（[README.md:L291-L292](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L291-L292)）。

### 2.4 配置即字典

[u6-l2] 证明过：`yaml.safe_load` 之后框架消费的只是嵌套 dict。入口脚本 [scripts/training/train_text_generation.py:L22-L24](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py#L22-L24) 读 YAML、按 `alg.id` 是否含 `supervised` 分派 Trainer（[L37-L54](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py#L37-L54)）。这意味着「写 YAML」和「在 Python 里手写字典再调 Trainer」完全等价——本讲的实践会用到这一点，用一个小启动器绕开「改源码注册」的问题。

## 3. 本讲源码地图

| 文件 | 角色 |
| --- | --- |
| [rl4lms/data_pools/text_generation_pool.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/text_generation_pool.py#L1-L47) | 数据契约源头：`Sample` 四字段与 `TextGenPool.prepare` 抽象工厂（48 行小文件） |
| [rl4lms/data_pools/custom_text_generation_pools.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/custom_text_generation_pools.py#L117-L172) | 本讲主样板：`CommonGen`（已注册的正确姿势）与 `Xsum`（实现了却没注册的反面教材） |
| [rl4lms/envs/text_generation/registry.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L87-L182) | 三张必须打交道的注册表：数据池 / 奖励 / 指标 |
| [scripts/training/task_configs/common_gen/t5_ppo.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/common_gen/t5_ppo.yml#L1-L103) | 一个「接好了」的真实任务配置，本讲逐块走读 |
| [rl4lms/envs/text_generation/training_utils.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L34-L123) | 六个 `build_*` 工厂：你的 YAML 块如何变成运行时对象（[u6-l1] 精读过，本讲只看接入相关细节） |
| [rl4lms/envs/text_generation/reward.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L23-L160) | 奖励基类、指标型奖励样板 `MeteorRewardFunction`、CommonGen 塑形函数（隐式契约的活证据） |
| [rl4lms/envs/text_generation/metric.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L21-L41) | `BaseMetric` 契约与 `MeteorMetric` 实现 |
| [rl4lms/envs/text_generation/test_metric.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_metric.py#L11-L32)、[rl4lms/envs/text_generation/test_datapool.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_datapool.py#L4-L12) | 仓库自带的最小指标 / 数据池样例，自定义组件的直接模板 |
| [rl4lms/envs/text_generation/evaluation_utils.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/evaluation_utils.py#L21-L114) | 验收产物的直接来源：`evaluate_on_samples` 如何生成、打分、落盘 |
| [rl4lms/envs/text_generation/logging_utils.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L67-L152) | 结果目录的文件命名规则，验收清单的依据（[u6-l3] 精读过） |
| [README.md](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L190-L292) | 官方「Custom Building Blocks」章节：数据集 / 奖励 / 指标 / 注册的正式文档 |

## 4. 核心概念与源码讲解

### 4.1 接入清单：五步走完「数据→奖励→指标→注册→配置」

#### 4.1.1 概念说明

把一个新任务接进 RL4LMs，本质上是一次「面向契约的编程」：训练器从头到尾不 import 你的代码，它只认三张注册表里的字符串 id 和三份固定签名。接入清单固定为五步：

1. **写数据池**：继承 `TextGenPool`，重写类方法 `prepare`，把原始数据装配成 `Sample` 列表；
2. **定奖励**：从注册表里选现成的，或实现 `RewardFunction` 子类；
3. **定指标**：从注册表里选现成的，或实现 `BaseMetric` 子类；
4. **注册三件套**：对自定义组件执行三次 `Registry.add`，且必须发生在 Trainer 构造之前；
5. **写 YAML 并验收**：六大配置块 + 一致性检查 + 结果目录验收。

前两步是「类」的交付，后三步是「动作」的交付。很多人卡在第四步：注册发生在 Trainer 构造之后，等于白注册——装配时查表查不到，照样 KeyError。

#### 4.1.2 核心流程

用伪代码表达一次完整接入的装配链（结合 [u6-l1] 的 `_setup` 顺序）：

```text
【接入时的装配链】
OnPolicyTrainer(config) 构造
 ├─ load_trainer_state()                # 断点续训状态（接入新任务时通常是冷启动）
 ├─ build_tokenizer(tokenizer_config)   # HF AutoTokenizer，处理 pad 借用与 padding 方向
 ├─ build_reward_fn(reward_config)      # ← 查 RewardFunctionRegistry 一次
 ├─ build_metrics(metrics_config)       # ← 查 MetricRegistry N 次（N = metrics 列表长度）
 ├─ build_datapool(datapool_config)     # ← 查 DataPoolRegistry 三次（train/val/test 各一次）
 ├─ build_env(env_config, ...)          # n_envs 个 TextGenEnv，注入训练样本与奖励
 └─ build_alg(alg_config, ...)          # ← 查 Policy/Algorithm/Wrapper 三张表，组装可训练算法

【你的交付物 → 框架的查询点】
MyDataPool.prepare()   ──→  DataPoolRegistry.get(id, args)
MyReward.__call__()    ──→  env.step 每步调用
MyMetric.compute()     ──→  evaluate_on_samples 批量调用
```

数据池这一步有三个容易踩的契约点，先在这里列出来（4.1.3 逐一用源码证明）：

- **split 命名契约**：框架只会注入 `"train"` / `"val"` / `"test"` 三个字符串，把它映射到数据集真实 split 名是**你自己的责任**；
- **参考文本契约**：`references` 至少一条非空字符串，否则指标计算会崩；
- **prompt 模板契约**：prompt 的拼装方式可能被奖励函数硬编码依赖（见 4.2）。

#### 4.1.3 源码精读

**先看契约的源头。** `Sample` 是全框架唯一的数据契约，四个字段：`id` 供评估落盘追踪、`prompt_or_input_text` 是 episode 起点、`references` 是打分依据、`meta_data` 存任务附加信息：

[rl4lms/data_pools/text_generation_pool.py:L7-L13](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/text_generation_pool.py#L7-L13)——数据类定义。注意 `meta_data` 默认 `None` 而不是空字典，读取前要判空：

```python
@dataclass(init=True)
class Sample:
    id: str
    prompt_or_input_text: str
    references: List[str]
    meta_data: Dict[str, Any] = None
```

[rl4lms/data_pools/text_generation_pool.py:L32-L37](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/text_generation_pool.py#L32-L37)——`prepare` 是抽象类方法工厂：子类必重写，返回 `cls(samples)`。它不接收数据、只接收参数，因此数据从哪里来（HuggingFace、本地文件、凭空生成）完全由你决定。

**再看框架如何注入 split。** [rl4lms/envs/text_generation/training_utils.py:L58-L68](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L58-L68)——`build_datapool` 定义一个闭包，把 `"split": split` 塞进 YAML 的 `args` 里再查表，然后对 train / val / test **各调用一次** `prepare`：

```python
def _get_datapool_by_split(split: str):
    kwargs = datapool_config.get("args", {})
    kwargs["split"] = split
    dp_split = DataPoolRegistry.get(datapool_config["id"], kwargs)
    return dp_split

train_datapool = _get_datapool_by_split("train")
val_datapool = _get_datapool_by_split("val")
test_datapool = _get_datapool_by_split("test")
```

这就是「split 命名契约」的出处：你的 `prepare` 收到的 `split` 只可能是这三个字符串之一。

**正确姿势的样板：CommonGen。** [rl4lms/data_pools/custom_text_generation_pools.py:L119-L143](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/custom_text_generation_pools.py#L119-L143)——CommonGen 的 `prepare` 完整体，几十行做完所有正确的事：

```python
@classmethod
def prepare(cls, split: str,
            concept_separator_token: str = " ",
            concept_end_token=" ",
            prefix: str = "summarize: ") -> 'TextGenPool':
    ds = load_dataset("gem", "common_gen")
    samples = []
    split_id = CommonGen.gen_split_name(split)        # ① split 名映射
    for ix, item in enumerate(ds[split_id]):
        concepts = concept_separator_token.join(item["concepts"])
        concepts = prefix + concepts                   # ② prompt 模板（前缀）
        concepts += concept_end_token                 # ③ 尾标记
        if item["target"] == "":                       # ④ 空参考防御
            item["target"] = "empty reference"
        targets = [item["target"]]
        sample = Sample(id=f"{split}_{ix}",
                        prompt_or_input_text=concepts,
                        references=targets,
                        meta_data={"concepts": item["concepts"]})  # ⑤ 任务信息进 meta_data
        samples.append(sample)
    pool_instance = cls(samples)
    return pool_instance
```

五个标注依次是：① 用 `gen_split_name` 把框架的 `"val"` 映射成 GEM 数据集的 `"validation"`（[rl4lms/data_pools/custom_text_generation_pools.py:L145-L155](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/custom_text_generation_pools.py#L145-L155)）；② prompt 前缀可由 YAML 覆盖；④ 空参考被替换成占位字符串，注释明说是「避免指标计算崩溃」；⑤ 把概念列表放进 `meta_data`，下游的 PARENT 等指标用得上。`id` 用 `f"{split}_{ix}"` 保证全局可追溯——评估落盘时 `sample_id` 直接取自它（[rl4lms/envs/text_generation/evaluation_utils.py:L77-L80](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/evaluation_utils.py#L77-L80)）。

**反面教材：Xsum。** [rl4lms/data_pools/custom_text_generation_pools.py:L158-L172](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/custom_text_generation_pools.py#L158-L172)——`Xsum.prepare` 已经完整实现（`load_dataset("gem", "xsum")`、拼 `prompt_suffix`），但看注册表 [rl4lms/envs/text_generation/registry.py:L88-L102](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L88-L102)——`DataPoolRegistry._registry` 的 13 项里**没有** `"xsum"`。YAML 里写 `id: xsum`，装配时 [rl4lms/envs/text_generation/registry.py:L104-L108](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L104-L108) 的 `cls._registry[datapool_id]` 直接 `KeyError`：

```python
@classmethod
def get(cls, datapool_id: str, kwargs: Dict[str, Any]) -> TextGenPool:
    datapool_cls = cls._registry[datapool_id]      # 查不到 → KeyError，装配即失败
    datapool = datapool_cls.prepare(**kwargs)
    return datapool
```

更隐蔽的是：即使你把 Xsum 注册进去，它还有第二个坑——`dataset[split]` 直接用框架注入的字符串索引，**没有做** `gen_split_name` 那样的映射。GEM xsum 的官方 split 名是 `train` / `validation` / `test`（与 CommonGen 同源），因此 `"test"` 恰好能用，`"val"` 大概率 `KeyError`（待本地验证）。一个组件「实现了」和「接入可用」之间，隔着注册与命名两层契约。

**官方模板。** [README.md:L193-L214](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L193-L214)——README 的「Adding dataset」给出的 `MyDataPool` 骨架与上面的分析一致：子类化 `TextGenPool`、重写 `prepare(cls, split: str, **args)`、返回 `cls(samples)`。奖励（[README.md:L216-L241](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L216-L241)）与指标（[README.md:L244-L266](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L244-L266)）的官方模板分别对应 2.2 节的两条契约。

#### 4.1.4 代码实践：给注册表做一次「体检」

**实践目标**：在写任何新组件之前，先看清三张注册表现有 13 / 18 / 20 个 id（数据池 / 奖励 / 指标）里有什么，并亲身体验「未注册 id」和「split 契约」这两个错误长什么样。

**操作步骤**：

1. 在仓库根目录新建 `inspect_registries.py`（示例代码，只读不写，不修改源码）：

```python
# 示例代码：inspect_registries.py
from rl4lms.envs.text_generation.registry import (
    DataPoolRegistry, RewardFunctionRegistry, MetricRegistry)

print("数据池:", sorted(DataPoolRegistry._registry.keys()))
print("奖励:", sorted(RewardFunctionRegistry._registry.keys()))
print("指标:", sorted(MetricRegistry._registry.keys()))

# 体验坑一：未注册的 id
try:
    DataPoolRegistry.get("xsum", {"split": "train"})
except KeyError as e:
    print("KeyError（未注册）:", e)

# 把实现了但没注册的 Xsum 注册进来
from rl4lms.data_pools.custom_text_generation_pools import Xsum
DataPoolRegistry.add("xsum", Xsum)
print("注册后 'xsum' 在表里:", "xsum" in DataPoolRegistry._registry)

# 体验坑二：split 契约（需要联网下载 GEM xsum，待本地验证）
# DataPoolRegistry.get("xsum", {"split": "val"})    # 预期在 dataset[split] 处失败
```

2. 运行 `python inspect_registries.py`。

**需要观察的现象**：

- 三张表的 id 清单打印出来——这本来就是你的「组件菜单」，接入新任务前先看菜单能省大量重复造轮子；
- `KeyError` 的报错信息——记住这个错误的「长相」，它就是 YAML 里 id 拼错时你会在装配阶段看到的错误；
- 注册后 `"xsum" in ...` 变为 `True`——验证 `add` 是进程级生效的运行时字典修改。

**预期结果**：前两步在已按 [u1-l1] 安装好依赖的环境下必然成立；最后一步涉及 GEM 数据集下载与 split 命名，**待本地验证**（预期 `val` 索引失败，`test` 可用）。

#### 4.1.5 小练习与答案

**练习 1**：为什么 `build_datapool` 对三个 split 各调用一次 `prepare`，而不是让数据池一次返回三个池？

**答案**：`prepare` 的契约被压到最小——只处理单个 split、返回单个池，数据池作者不必操心「一次装配三个」的切片逻辑；框架用同一个闭包注入 split 参数，三次独立装配（见 [training_utils.py:L58-L68](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L58-L68)）。IMDB 池就是利用这一点，在 `prepare` 内部按 split 自行切分 train/val（[custom_text_generation_pools.py:L214-L223](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/custom_text_generation_pools.py#L214-L223)）。

**练习 2**：合成任务用的 `TestTextGenPool` 的 `references` 是空列表（[test_datapool.py:L4-L12](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_datapool.py#L4-L12)），为什么训练不崩？

**答案**：因为它的奖励 `increasing_numbers` 是规则型，只看生成文本本身、不看参考（[u3-l1]）。但如果你给 dummy_pool 配上 meteor 这类指标型奖励，`done` 时会拿空参考去算指标，分数没有意义甚至报错。启示：**奖励类型与数据形状必须匹配**，这是三件套选型的第一条纪律。

**练习 3**：新任务的数据集只有一个 `data` split，怎么接入？

**答案**：在 `prepare` 里自己切：`if split == "train": rows = all[:80]` elif `split == "val": rows = all[80:90]` …；或参照 IMDB 的做法用固定 seed 洗牌后按比例切（[custom_text_generation_pools.py:L216-L223](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/custom_text_generation_pools.py#L216-L223)）。框架不关心数据从哪来，只关心三个 split 各拿到一个 `TextGenPool`。

### 4.2 奖励与指标选型：从规则到学习型的决策树

#### 4.2.1 概念说明

接入新任务时，最难的往往不是写代码，而是回答「**奖励到底该怎么定**」。RL4LMs 的奖励生态给了四条路线，按「你的目标能不能写成公式」递进：

| 路线 | 适用条件 | 注册表 id 例子 | 详讲讲义 |
| --- | --- | --- | --- |
| 规则型 | 目标可用确定性规则判定（正则、数值检查） | `increasing_numbers`、`sentences_with_dates` | [u3-l1] |
| 指标型·单样本 | 有参考文本、追求与参考重叠；每回合独立打分 | `meteor`、`rouge`、`bert_score`、`bleu`、`ter`、`chrf` 等 | [u3-l2] |
| 指标型·批式 | 同上，但逐样本调用太慢、希望整批评分 | `spider`、`parent`、`common_gen_preference_model` | [u3-l2]、[u3-l4] |
| 学习型 | 目标主观、写不出公式（语气、意图、人类偏好） | `learned_reward`、`intent_accuracy` | [u3-l4] |

三条选型经验：

1. **优先复用**。奖励注册表里已有 18 个 id（[registry.py:L116-L136](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L116-L136)），先扫一遍菜单再动手写。
2. **奖励与指标同口径**。至少放一个与奖励打分逻辑一致的指标进 `train_evaluation.metrics`，这样验证集曲线和训练奖励可直接对照。仓库自带的合成任务就是这么干的——指标 `IncreasingNumbersinText` 内部直接调用奖励的静态方法 `RewardIncreasingNumbers.reward_increasing_numbers_in_text`（[test_metric.py:L24-L27](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_metric.py#L24-L27)），一处实现、两处使用。
3. **警惕「为指标而指标」**。ROUGE 类重叠指标容易被「抄 prompt」「复读参考」这类作弊输出刷分，此时要叠塑形函数（shaping）做惩罚——但塑形有自己的坑，见 4.2.3。

#### 4.2.2 核心流程

选型落地为代码时，两条通道各自的数据流：

```text
【训练通道】（奖励，驱动参数更新）
env.step(prev_obs, action, obs', done)
  └─ reward_fn(prev_obs, action, obs', done, meta_info)
       ├─ done=False → 返回 0（稀疏）
       └─ done=True  → 对 obs'.context_text 与 obs'.target_or_reference_texts 打分
            └─（可选）+ shaping_fn(...) 辅助惩罚分

【评估通道】（指标，只写日志）
evaluate_on_samples(policy, tokenizer, samples, ...)
  ├─ 批量生成 → generated_texts
  ├─ 逐个 metric.compute(prompt_texts, generated_texts, reference_texts, ...)
  └─ tracker.log_metrics(...) / tracker.log_predictions(...)
```

混合奖励（学习型 + 指标型）的通用形态：

\[ r = c_{\text{learned}} \cdot r_{\text{learned}}(x, y) + c_{\text{auto}} \cdot \text{meteor}(y, y_{\text{ref}}) \]

其中 \( c \) 是权重系数、\( y \) 是生成文本、\( y_{\text{ref}} \) 是参考文本。仓库里 DailyDialog 对话任务用的 `intent_accuracy` 奖励就是这一形态：意图判对率为主、METEOR 为辅。

#### 4.2.3 源码精读

**指标型奖励的标准样板：MeteorRewardFunction。** [rl4lms/envs/text_generation/reward.py:L126-L136](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L126-L136)——构造器做两件事：内部持有一个 `MeteorMetric` 实例（训练与评估共用同一套指标实现）；把 YAML 传来的 `shaping_fn` 字符串 id **再查一次** `RewardFunctionRegistry` 解析成奖励实例：

```python
class MeteorRewardFunction(RewardFunction):
    def __init__(self, shaping_fn: str = None) -> None:
        super().__init__()
        self._metric = MeteorMetric()
        from rl4lms.envs.text_generation.registry import RewardFunctionRegistry
        self._shaping_fn = (
            RewardFunctionRegistry.get(shaping_fn, {})
            if shaping_fn is not None
            else shaping_fn
        )
```

[rl4lms/envs/text_generation/reward.py:L145-L160](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L145-L160)——`__call__` 是「稀疏 + 包装 + 塑形」三合一的标准形态：只有 `done` 时打分；把参考与生成各自包成**单元素批**喂给指标，取语料级分数（列表只有 1 个元素，语料分即该样本分）；有塑形函数则相加：

```python
if done:
    references = [next_observation.target_or_reference_texts]
    predicted = [next_observation.context_text]
    metric_dict = self._metric.compute(None, predicted, references)
    score = metric_dict["lexical/meteor"][1]

    if self._shaping_fn is not None:
        aux_score = self._shaping_fn(
            current_observation, action, next_observation, done, meta_info
        )
        score = score + aux_score
    return score
return 0
```

给自己写新奖励时，照抄这个骨架即可。

**隐式契约的活证据：CommonGen 塑形函数。** [rl4lms/envs/text_generation/reward.py:L71-L95](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L71-L95)——这个塑形函数惩罚「复读 prompt / 指令词」的作弊输出，但它把 prompt 前缀**硬编码**进了奖励代码：

```python
if done:
    prompt_text = next_observation.prompt_or_input_text
    prefix = "generate a sentence with: "          # ← 硬编码！
    concept_n_grams = prompt_text.split(prefix)[1][:-1]   # ← 还假定结尾恰好 1 个字符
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
```

对照任务配置 [scripts/training/task_configs/common_gen/t5_ppo.yml:L39-L45](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/common_gen/t5_ppo.yml#L39-L45)——YAML 里数据池的 `prefix` 也是 `"generate a sentence with: "`，**两个地方必须一字不差**；同时 `concept_end_token: '.'` 恰好 1 个字符，才对得上奖励里 `[1][:-1]` 的剥尾逻辑：

```yaml
datapool:
  id: commongen
  args:
    concept_end_token: '.'
    concept_separator_token: ' '
    prefix: "generate a sentence with: "
```

注意 `CommonGen.prepare` 代码里的默认前缀其实是 `"summarize: "`（[custom_text_generation_pools.py:L122](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/custom_text_generation_pools.py#L122)）——是 YAML 的显式覆盖让三处（数据池默认值、YAML、奖励硬编码）达成一致的。这就是「prompt 模板是全局契约」的确切含义：**改模板时，奖励代码、YAML、塑形函数三处都要动**，而且框架不会替你校验。另外这个塑形还惩罚出现 `"generate"`、`"sentence"` 两个英文单词——换任务、换语言时这套惩罚毫无意义，别直接照搬。

**混合奖励的实例：IntentAccuracy。** [rl4lms/envs/text_generation/reward.py:L608-L659](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L608-L659)——批式奖励 `IntentAccuracy`：先给 `done` 的样本按 METEOR 打底分（[L649-L653](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L649-L653)），再叠加意图分类器的判对分（[L655-L658](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L655-L658)）：

```python
if self._shape:
    score = self._shaping_metric.compute(...)
    rewards[ix] = self._auto_coeff * score["lexical/meteor"][1]      # c_auto × meteor

scores = self._metric.compute(...)["intent/accuracy"][0]
rewards[done_ixs] += self._intent_coeff * np.array(scores)          # + c_intent × 意图判对
```

系数不写死在代码里，而是由 YAML 注入——[scripts/training/task_configs/dialog/gpt2_ppo.yml:L7-L11](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/dialog/gpt2_ppo.yml#L7-L11) 用了 `intent_coeff: 0.75` + `auto_coeff: 0.25`。这是「学习型为主、指标型兜底」选型的成熟范本：意图分类器管「答没答对方向」，METEOR 管「话像不像人说的」。

**指标侧的契约与复用。** [rl4lms/envs/text_generation/metric.py:L21-L41](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L21-L41)——`BaseMetric.compute` 的返回形状由 docstring 规定：`{metric_name: (individual_scores, corpus_level_score)}`。没有句子级分数时第一个元素给 `None`，评估管线会用 `"n/a"` 占位补齐（[evaluation_utils.py:L66-L70](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/evaluation_utils.py#L66-L70)）。[rl4lms/envs/text_generation/metric.py:L107-L127](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L107-L127)——`MeteorMetric` 是最简实现：语料级一锤定音，返回 `(None, score)`。

**契约必须匹配：单样本 vs 批式。** [rl4lms/envs/text_generation/registry.py:L115-L146](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L115-L146)——`RewardFunctionRegistry` 里有两类塑形 id：`common_gen_repeat_penalty`（单样本）与 `common_gen_repeat_penalty_batched`（批式）。看 CommonGen 任务配置里被注释掉的备选方案 [t5_ppo.yml:L26-L36](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/common_gen/t5_ppo.yml#L26-L36)：主奖励换成批式的 `spider` 时，塑形也**必须**跟着换成 `common_gen_repeat_penalty_batched`——主奖励与塑形的契约（单样本五参数 / 批式五列表）必须一致，否则调用即崩溃（[u3-l2] 的长度对齐契约）。

#### 4.2.4 代码实践：用 `__main__` 演示当「奖励试吃台」

**实践目标**：在写自己的奖励前，先用仓库自带的演示入口快速「试吃」全部内置奖励，建立对分数取值范围的直觉。

**操作步骤**：

1. 阅读 [rl4lms/envs/text_generation/reward.py:L662-L694](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L662-L694)——文件末尾的 `__main__` 演示构造了一个**假的** `Observation`（位置参数只填了 `context_text` 和参考两处），对同一对 (生成, 参考) 依次调用 METEOR、chrF、ROUGE×5、BERTScore、BLEU、BLEURT 奖励并打印分数：

```python
if __name__ == "__main__":
    predictions = "hello there general kenobi"
    references = ["hello there general kenobi", "hello there!!"]
    observation = Observation(
        None, None, None, None, None, predictions, references, None, None, None, None
    )
    reward_fn = MeteorRewardFunction()
    print(reward_fn(None, None, observation, True))
```

2. 仿照它写 `taste_my_reward.py`（示例代码）：把你 4.2.5 将要实现的奖励函数放进来，用三组手写样例（完全命中 / 部分重叠 / 完全不沾）各打一次分：

```python
# 示例代码：taste_my_reward.py
from rl4lms.envs.text_generation.reward import MeteorRewardFunction, RougeRewardFunction
from rl4lms.envs.text_generation.observation import Observation

cases = [
    ("hello there general kenobi", ["hello there general kenobi", "hello there!!"]),  # 完全命中
    ("hello there friend",           ["hello there general kenobi"]),                   # 部分重叠
    ("goodbye my friend",            ["hello there general kenobi"]),                   # 不沾
]
for gen, refs in cases:
    obs = Observation(None, None, None, None, None, gen, refs, None, None, None, None)
    print(MeteorRewardFunction()(None, None, obs, True),
          RougeRewardFunction(rouge_type="rouge1")(None, None, obs, True))
```

3. 运行 `python taste_my_reward.py`。

**需要观察的现象**：三组样例的分数是否单调递减；METEOR 与 ROUGE-1 对「部分重叠」的宽容度差异。

**预期结果**：完全命中应接近 1.0，完全不沾接近 0.0。运行需要下载 METEOR 依赖与 rouge 指标包，**待本地验证**。这个脚本的价值在于：以后每写一个新奖励，都先在这里过一遍再进训练，把「奖励逻辑 bug」挡在昂贵的训练之前。

#### 4.2.5 小练习与答案

**练习 1**：CommonGen 任务有 3 条参考文本时，`RougeRewardFunction` 默认只用第一条，为什么？怎么改？

**答案**：[reward.py:L189-L192](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L189-L192) 里 `use_single_ref` 默认 `True`，只取 `target_or_reference_texts[0]`，代码注释自陈「TBD: considers only one reference for now」——HF 的 rouge 指标对多参考的包装方式有坑（`RougeMetric` 里也有一处注释说多参考会导致低分，[metric.py:L145-L148](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L145-L148)）。改法：YAML 的 `reward_fn.args` 里传 `use_single_ref: False`。

**练习 2**：想让模型生成「更长的句子」，直接把「生成长度」当指标选 `meteor` 奖励行吗？

**答案**：不行——`meteor` 度量的是与参考的重叠，不含长度诉求。正确做法二选一：写规则型奖励（`done` 时按长度打分，仿照 [u3-l1] 的合成奖励）；或在 `meteor` 上叠一个长度塑形。注意「奖励」与「评估指标」别混用：若长度只是想**观察**而非**优化**，把它做成 `BaseMetric` 放进 `train_evaluation.metrics` 即可，别进奖励。

**练习 3**：`common_gen_preference_model`（[u3-l4]）与 `intent_accuracy` 同属「学习型」，接入成本差在哪？

**答案**：`intent_accuracy` 只需要一个 HF Hub 上的意图分类器 checkpoint（[u3-l4] 的 reward-modeling 管线可训练），YAML 直接可用；`common_gen_preference_model` 则需要先训好一个偏好模型（论文里是 T5-11B 量级），推理成本也高得多。选型时先掂量「训练打分器」的成本是否小于收益——小数据集上往往规则型 + 指标型就够。

### 4.3 配置组装与验收：跨块一致性清单与结果验收

#### 4.3.1 概念说明

三件套写好并注册后，最后一步是写 YAML。RL4LMs 的六大配置块是「六个独立王国」：框架只做极少的 fail-fast 检查（`kl_div.coeff` 缺失会在 [training_utils.py:L119](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L119) 直接 KeyError），**跨块的一致性全靠你自己保证**。本节把散落在 [u1-l3]、[u2-l3]、[u4-l3]、[u5-l1]、[u6-l1] 的对齐要求收拢成一张可勾选的清单，然后定义「跑通了」的验收标准。

#### 4.3.2 核心流程

**一致性清单**（写完 YAML 后逐项勾选）：

| # | 约束 | 涉及块 | 违反后果 |
| --- | --- | --- | --- |
| 1 | `alg.policy.args.generation_kwargs.max_new_tokens` == `env.args.max_episode_length` | alg ↔ env | rollout 以「generate 实际产出的动作」为节拍（[alg_wrappers.py:L177-L182](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L177-L182)）；若上限没对齐且未采到 EOS，`done` 永远不为真，**稀疏奖励一次也拿不到** |
| 2 | `env.args.max_prompt_length` ≥ 数据集 prompt 的典型 token 长度 | env ↔ datapool | prompt 被截断，任务信息丢失（如 CommonGen 概念串很短，20 够用；CNN/DM 文章必须几百） |
| 3 | seq2seq 策略必须配 `env.args.context_start_token`（t5 为 0） | env ↔ policy | 解码器没有起始 token，首步动作无从谈起（[u4-l3]） |
| 4 | `n_envs × n_steps` 能被 `batch_size` 整除 | env ↔ alg | PPO minibatch 切分出碎尾（[u6-l1] 的步数语义） |
| 5 | datapool 的 prompt 前缀 == 塑形函数硬编码的前缀 | datapool ↔ reward | `prompt_text.split(prefix)[1]` 越界 IndexError（见 4.2.3） |
| 6 | `pad_token_as_eos_token`：gpt2（无 pad）设 True 借用 EOS；t5 有自己的 pad 设 False | tokenizer | pad 参与生成语义错乱（[u2-l2]） |
| 7 | 三个自定义 id 都已注册且**先于 Trainer 构造** | 全局 | 装配阶段 KeyError |

**验收流程**（跑 3 个 iter 的最小闭环）：

```text
python <启动脚本>  ──→  {base_path}/{project}/{experiment}/
                        ├─ config.json                    ← Tracker 存档的配置快照
                        ├─ log.txt                        ← 全局日志
                        ├─ rollout_info.jsonl             ← 每轮 rollout 追加，看 ep_rew / ep_kl_rew
                        ├─ training_info.jsonl           ← 每次 train() 追加
                        ├─ epoch_0_val_split_predictions.json   ← 训练前评估（必产生！）
                        ├─ epoch_N_{split}_split_predictions.json  ← 各 epoch 覆盖写
                        ├─ val_split_metrics.jsonl        ← 追加写，训练曲线的数据源
                        ├─ test_split_metrics.jsonl      ← 训练前 + 训练后各一条
                        └─ model/                        ← 最终语言模型
```

#### 4.3.3 源码精读

以「已经接好的」CommonGen 任务为样本逐块走读（[scripts/training/task_configs/common_gen/t5_ppo.yml:L1-L103](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/common_gen/t5_ppo.yml#L1-L103)）：

**tokenizer 块**（[L1-L5](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/common_gen/t5_ppo.yml#L1-L5)）——`pad_token_as_eos_token: False`，对应清单第 6 条：T5 自带 pad token，不需要借用 EOS。

**reward_fn 块**（[L7-L10](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/common_gen/t5_ppo.yml#L7-L10)）——主奖励 `meteor`，塑形 `common_gen_repeat_penalty`，两者都是单样本契约，匹配；注释掉的备选奖励组合（[L11-L36](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/common_gen/t5_ppo.yml#L11-L36)）是官方留下的「指标型 vs 学习型」对比实验菜单（含 `spider` 的批式组合与 `common_gen_preference_model`）。

**datapool 块**（[L39-L45](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/common_gen/t5_ppo.yml#L39-L45)）——`prefix` 与塑形函数硬编码一致（清单第 5 条）；`concept_end_token: '.'` 恰好 1 字符，满足奖励里 `[1][:-1]` 的剥尾假定。

**env 块**（[L47-L54](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/common_gen/t5_ppo.yml#L47-L54)）——`max_prompt_length: 20` 与 `max_episode_length: 20`：概念串短、目标句也短；`context_start_token: 0` 因为主角是 T5（清单第 3 条）；`terminate_on_eos: True` 让模型自己学会「说完了就停」。

**alg 块**（[L57-L79](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/common_gen/t5_ppo.yml#L57-L79)）——`n_steps: 256` × `n_envs: 10` = 每迭代 2560 个环境步，能被 `batch_size: 64` 整除（清单第 4 条）；`generation_kwargs` 的 `max_new_tokens: 20`（[L75-L79](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/common_gen/t5_ppo.yml#L75-L79)）与 env 的 `max_episode_length: 20` 严格对齐（清单第 1 条）。合成任务的官方配置里这条约束甚至写了注释——[scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml:L44](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L44)：`max_new_tokens: 20  #this must align with env's max steps`。

**train_evaluation 块**（[L81-L102](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/common_gen/t5_ppo.yml#L81-L102)）——`n_iters: 200`、`eval_every: 20`；`metrics` 列表里 `meteor` 排第一——与奖励同口径（4.2 节的经验 2），后面跟 `rouge`、`bleu`、`bert_score`、`cider`、`spice`、`diversity` 做互补监控；注意评估生成参数（[L99-L102](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/common_gen/t5_ppo.yml#L99-L102)）用 `num_beams: 5`，与 rollout 的 `do_sample: True` 是**两套独立**的生成配置——评估走原生 HF generate，不受 u4-l4 那个「必须 do_sample」补丁约束，可以用 beam search 拿到更高质量的评估生成。

**评估时机的代码依据。** [rl4lms/envs/text_generation/training_utils.py:L194-L217](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L194-L217)——`train_and_eval` 的三段式：

```python
iter_start = self._trainer_state["current_iter"]
self._evaluate_on_datapools(epoch=iter_start)          # ① 训练前先评 val+test
for epoch in range(iter_start, self._n_iters):
    self._trainer_state["current_iter"] = epoch
    self._alg.learn(self._n_steps_per_iter)             # ② 一轮 rollout + train()
    if (epoch + 1) % save_every == 0: ...              #    周期存档
    if (epoch + 1) % eval_every == 0:                   # ③ 周期评 val
        self._evaluate_on_datapools(epoch=epoch, splits=["val"])
self._evaluate_on_datapools(epoch=epoch)               # ④ 最终再评 val+test
self._tracker.save_auto_model(...)                     # ⑤ 只存语言模型主干
```

由此可精确推出验收算术：设 `n_iters: 3`、`eval_every: 2`，则 val 指标记录出现在 epoch 0（训练前）、epoch 1（iter 1 末，因 (1+1)%2==0）、epoch 2（最终）共 **3 条**；test 只有 epoch 0 与 epoch 2 共 **2 条**。预测文件按 epoch 覆盖写、指标流按 split 追加写（[logging_utils.py:L67-L74](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L67-L74) 与 [L101-L112](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L101-L112)）。训练是否「有效果」看 `rollout_info.jsonl` 的 `ep_rew`（纯任务奖励）是否随迭代上升，同时 `ep_kl_rew` 不要失控——两者由总奖励公式联结（[u5-l2]）：

\[ r_{total} = r_{task} - \beta \cdot (\log \pi_\theta(a|s) - \log \pi_{ref}(a|s)) \]

其中只有 \( r_{task} \) 计入 `ep_rew`、KL 项单独记在 `ep_kl_rew`，因此任务奖励上升而 KL 代价可控，就是「模型在朝目标走且没有跑偏」的证据。

#### 4.3.4 代码实践：写一个配置静态检查器

**实践目标**：把 4.3.2 的 7 条一致性清单固化成一个 30 行的检查脚本，在你自己的任务配置上跑，把「跑到一半才炸」的错误消灭在启动前。

**操作步骤**：

1. 新建 `check_config.py`（示例代码）：

```python
# 示例代码：check_config.py
import sys, yaml
from rl4lms.envs.text_generation.registry import (
    DataPoolRegistry, RewardFunctionRegistry, MetricRegistry,
    PolicyRegistry, AlgorithmRegistry)

def check(path):
    with open(path) as fp:
        cfg = yaml.safe_load(fp)
    env_args = cfg["env"]["args"]
    alg_args = cfg["alg"]["args"]
    gen_kwargs = cfg["alg"]["policy"]["args"]["generation_kwargs"]

    # 清单 1：长度对齐
    assert gen_kwargs.get("max_new_tokens") == env_args["max_episode_length"], \
        "max_new_tokens 必须等于 env.args.max_episode_length"
    # 清单 4：整除
    n = cfg["env"]["n_envs"] * alg_args["n_steps"]
    assert n % alg_args["batch_size"] == 0, "n_envs*n_steps 必须被 batch_size 整除"
    # 清单 7：id 已注册
    for registry, key in [(DataPoolRegistry, cfg["datapool"]["id"]),
                          (RewardFunctionRegistry, cfg["reward_fn"]["id"]),
                          (AlgorithmRegistry, cfg["alg"]["id"]),
                          (PolicyRegistry, cfg["alg"]["policy"]["id"])]:
        assert key in registry._registry, f"id 未注册: {key}"
    for m in cfg["train_evaluation"].get("metrics", []):
        assert m["id"] in MetricRegistry._registry, f"指标 id 未注册: {m['id']}"
    # kl_div.coeff 必填（框架自身的 fail-fast，提前触发给出友好提示）
    assert "coeff" in cfg["alg"]["kl_div"], "alg.kl_div.coeff 必填"
    print(f"{path}: 全部通过")

if __name__ == "__main__":
    for p in sys.argv[1:]:
        check(p)
```

2. 对内置配置与自己的新配置分别运行：

```bash
python check_config.py \
  scripts/training/task_configs/common_gen/t5_ppo.yml \
  scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml \
  <你自己写的 yml>
```

**需要观察的现象**：两个官方配置是否全绿；故意把某个 YAML 的 `max_new_tokens` 改大 1 再跑，观察断言是否按预期拦截。

**预期结果**：官方 CommonGen 与合成任务配置应全部通过（长度、整除、id 均已人工核对）；拦截实验应打印出你写的中文错误信息。纯静态检查、无需下载数据与模型，可在本讲环境直接验证。

#### 4.3.5 小练习与答案

**练习 1**：`n_iters: 3`、`eval_every: 2` 时，`val_split_metrics.jsonl` 和 `test_split_metrics.jsonl` 各有几条记录？

**答案**：val 3 条（epoch 0 训练前、epoch 1 周期评估、epoch 2 最终评估），test 2 条（epoch 0 与 epoch 2）。推导过程见 4.3.3 的三段式分析；也可以对照 [logging_utils.py:L101-L112](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L101-L112) 确认追加写语义。用这个算术可以反过来检验你的训练是否真的按预期节奏在评估。

**练习 2**：为什么评估生成敢用 `num_beams: 5`，而 rollout 生成必须 `do_sample: True`？

**答案**：评估走原生 HF generate（[evaluation_utils.py:L100-L114](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/evaluation_utils.py#L100-L114)），只要文本不要逐步分布，beam search 可用；rollout 的逐步 logits 依赖 u4-l4 的补丁版 generate，`scores` 按二元组解包的约定要求采样路径，greedy/beam 下补丁逻辑不适用。这也是接入新任务时「评估参数可以自由调优、rollout 参数不能乱动」的原因。

**练习 3**：清单第 2 条说 `max_prompt_length` 要覆盖典型 prompt。CommonGen 配 20，如果你的新任务 prompt 长度方差很大（有的 5 个 token、有的 500 个），怎么办？

**答案**：权衡取舍：`max_prompt_length` 是观测张量的固定维度（[u2-l2]：SB3 buffer 按形状预分配），设 500 会让每一步前向都吃满长序列的显存与时间。常见做法是在**数据池侧**做截断/过滤（如 `CNNDailyMail` 的 `truncate_article` 参数，[custom_text_generation_pools.py:L190-L193](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/custom_text_generation_pools.py#L190-L193)），把分布控制住后再定一个紧凑的 `max_prompt_length`。数据池是做这种「任务级清洗」的天然位置。

## 5. 综合实践：从零接入「迷你知识填空」任务

**任务定义**：一个自带 10 条数据、零下载成本的迷你任务——prompt 是 `"complete: <陈述句>"`，参考答案是句子末尾缺失的词（如 prompt `"complete: The capital of France is"`，参考 `"Paris"`）。目标：产出「DataPool + 奖励 + Metric」自定义三件套，注册后跑 3 个 iter，拿到 `val_split_metrics.jsonl` 与预测文件。3 个 iter 的目的是**验收管线**而不是收敛模型——诚实预期：`ep_rew` 初始应接近 0（GPT-2 随机生成恰好包含答案词的概率很低）。

**步骤 1：实现三件套**（示例代码，文件 `scripts/training/my_task_components.py`，放在仓库内但不修改任何现有源文件）：

```python
# 示例代码：scripts/training/my_task_components.py
import numpy as np
from typing import Any, Dict, List
from rl4lms.data_pools.text_generation_pool import TextGenPool, Sample
from rl4lms.envs.text_generation.reward import RewardFunction
from rl4lms.envs.text_generation.metric import BaseMetric
from rl4lms.envs.text_generation.registry import (
    DataPoolRegistry, RewardFunctionRegistry, MetricRegistry)

# 迷你语料：按框架的 split 命名直接分桶（4.1 的 split 契约）
_CORPUS = {
    "train": [
        ("The capital of France is", "Paris"),
        ("The largest planet is", "Jupiter"),
        ("Water boils at 100 degrees", "Celsius"),
        ("The chemical symbol for gold is", "Au"),
        ("The speed of light is measured in", "meters"),
        ("A baby cat is called a", "kitten"),
    ],
    "val": [("The first man on the moon was", "Armstrong"),
            ("The largest ocean is the", "Pacific")],
    "test": [("The opposite of hot is", "cold"),
             ("The currency of Japan is the", "yen")],
}

class MyMiniPool(TextGenPool):
    @classmethod
    def prepare(cls, split: str, prefix: str = "complete: "):
        samples = [Sample(id=f"{split}_{ix}",
                          prompt_or_input_text=prefix + cue,
                          references=[answer])
                   for ix, (cue, answer) in enumerate(_CORPUS[split])]
        return cls(samples)

class MyMatchReward(RewardFunction):
    """done 时：生成文本包含任一参考答案 → 1.0，否则 0.0（稀疏、规则型）"""
    def __call__(self, prev_obs, action: int, current_obs,
                 done: bool, meta_info: Dict[str, Any] = None) -> float:
        if done:
            gen = current_obs.context_text.lower()
            for ref in (current_obs.target_or_reference_texts or []):
                if ref.strip() and ref.strip().lower() in gen:
                    return 1.0
            return 0.0
        return 0.0

class MyMatchMetric(BaseMetric):
    """与奖励同口径（4.2 的经验 2）：同一规则的批量版"""
    def compute(self, prompt_texts, generated_texts, reference_texts,
                meta_infos: List[Dict[str, Any]] = None,
                model=None, split_name: str = None) -> Dict[str, Any]:
        scores = []
        for gen, refs in zip(generated_texts, reference_texts):
            gen_c, hit = gen.lower(), 0.0
            for ref in (refs or []):
                if ref.strip() and ref.strip().lower() in gen_c:
                    hit = 1.0
                    break
            scores.append(hit)
        return {"my_task/match_ratio": (scores, float(np.mean(scores)))}

# 注册三件套——必须在 Trainer 构造之前执行（u6-l2 的时机纪律）
DataPoolRegistry.add("my_mini_pool", MyMiniPool)
RewardFunctionRegistry.add("my_match_reward", MyMatchReward)
MetricRegistry.add("my_match_metric", MyMatchMetric)
```

**步骤 2：写配置**（示例配置，`scripts/training/task_configs/my_task/gpt2_ppo.yml`，新建目录即可）：

```yaml
tokenizer:
  model_name: gpt2
  padding_side: left
  truncation_side: left
  pad_token_as_eos_token: True        # 清单 6：gpt2 无 pad

reward_fn:
  id: my_match_reward
  args: {}

datapool:
  id: my_mini_pool
  args: {}                             # prefix 用默认值

env:
  n_envs: 2
  args:
    max_prompt_length: 12              # 清单 2：覆盖最长的 prompt
    max_episode_length: 8              # 答案很短，8 步够
    terminate_on_eos: True

alg:
  id: ppo
  args:
    n_steps: 32                        # 2 envs × 32 steps = 64/iter
    batch_size: 32                     # 清单 4：64 % 32 == 0
    verbose: 1
    learning_rate: 0.000001
    n_epochs: 5
    ent_coef: 0.01
  kl_div:
    coeff: 0.02                        # 唯一 fail-fast 必填键
    target_kl: 2
  policy:
    id: causal_lm_actor_critic_policy
    args:
      model_name: gpt2
      apply_model_parallel: False
      generation_kwargs:
        do_sample: True
        max_new_tokens: 8              # 清单 1：与 max_episode_length 对齐

train_evaluation:
  eval_batch_size: 4
  n_iters: 3
  eval_every: 2
  save_every: 1
  metrics:
    - id: my_match_metric
      args: {}
```

**步骤 3：写启动器**（示例代码，`scripts/training/run_my_task.py`）。自定义组件没进 `registry.py`，入口脚本不会 import 它们——所以用一个 30 行的启动器复刻入口逻辑（[train_text_generation.py:L22-L55](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py#L22-L55)），第一步 import 触发注册副作用：

```python
# 示例代码：scripts/training/run_my_task.py
import my_task_components          # 副作用：三张表完成注册，必须在 Trainer 之前
import yaml
from rl4lms.envs.text_generation.logging_utils import Tracker
from rl4lms.envs.text_generation.training_utils import OnPolicyTrainer

with open("scripts/training/task_configs/my_task/gpt2_ppo.yml") as fp:
    config = yaml.safe_load(fp)
tracker = Tracker("my_results", config, "my_project", "my_first_task")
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

**步骤 4：启动前先跑 4.3.4 的静态检查器**，再运行 `python scripts/training/run_my_task.py`（从仓库根目录执行，保证两个 import 都能找到）。

**步骤 5：验收**。打开 `my_results/my_project/my_first_task/`：

- [ ] `epoch_0_val_split_predictions.json` 存在，且里面能看到 val 的两条样本与 GPT-2 的初始生成；
- [ ] `val_split_metrics.jsonl` 有 3 条记录（epoch 0/1/2，见练习 1 的算术）；
- [ ] `test_split_metrics.jsonl` 有 2 条记录；
- [ ] `rollout_info.jsonl` 每轮 rollout 后追加，检查 `ep_rew` 与 `ep_kl_rew` 字段；
- [ ] `model/` 目录存下了最终语言模型。

**预期结果**：管线全部产出如上文件即验收通过；`ep_rew` 与 `my_task/match_ratio` 在 3 个 iter 内大概率仍是 0 附近——这是正常的（数据只有 6 条、训练只有 3 轮）。需要下载 GPT-2 权重与已安装全量依赖（[u1-l1] 的锁版安装），**待本地验证**。想看真的学会，把 `n_iters` 提到 100 并观察 `ep_rew` 是否爬升。

**两条路线的取舍**：本实践的「启动器姿势」不改任何源码，适合实验；若你的任务要长期维护、希望 YAML 直接被官方入口接受，就走「官方姿势」——把组件写进 `rl4lms` 包并在 [registry.py:L88-L182](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L88-L182) 的对应 `_registry` 字典里加一行（这是 README 认可的做法，[README.md:L291-L292](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L291-L292)），但那需要在你的 fork 里修改源码。

## 6. 本讲小结

- **接入新任务 = 交付三件套 + 两个动作**：数据池（`prepare` 类方法工厂）、奖励（`RewardFunction` 契约）、指标（`BaseMetric.compute` 契约），再完成注册（先于 Trainer 构造）与 YAML 组装；算法、环境、策略一行都不用碰。
- **数据池三契约**：split 命名（框架只注入 train/val/test，映射到真实 split 名是你自己的责任，Xsum 就是没做映射的反面教材）、参考非空（CommonGen 的占位防御）、prompt 模板全局一致（塑形函数硬编码前缀，改模板要三处同步）。
- **奖励选型决策树**：能写成公式 → 规则型；有参考重叠 → 指标型（单样本 / 批式契约要匹配）；目标主观 → 学习型（分类器 / 偏好模型）；可按 \[ r = c_{\text{learned}} r_{\text{learned}} + c_{\text{auto}} \cdot \text{meteor} \] 混合（`intent_accuracy` 是范本）。
- **奖励与指标同口径**：至少放一个与奖励打分逻辑一致的指标（合成任务的 `test_metric.py` 直接复用奖励静态方法），否则训练曲线与评估曲线无法互证。
- **七条跨块一致性清单**是排坑地图：长度对齐（`max_new_tokens` == `max_episode_length`，否则稀疏奖励永远拿不到）、prompt 长度、`context_start_token`、整除、前缀一致、pad 借用、注册时机——框架只替你校验 `kl_div.coeff` 一项。
- **验收有精确算术**：训练前必有一次 val+test 评估，`n_iters: 3` + `eval_every: 2` 意味着 val 指标 3 条、test 2 条；预测文件按 epoch 覆盖、指标流按 split 追加；效果看 `ep_rew` 升而 `ep_kl_rew` 可控。

## 7. 下一步学习建议

- 三件套之外，RL4LMs 还有两个扩展维度，分别由后续两讲覆盖：**自定义算法**（[u7-l2]，只需继承 SB3 的 `OnPolicyAlgorithm` 实现 `train()`）与**自定义策略**（[u7-l3]，换 critic 架构 / 定制前向）。如果你在综合实践里觉得 PPO 的超参难调，那就是 [u7-l2] 的前奏。
- 想给任务上学习型奖励而苦于没有标注数据：回看 [u3-l4] 的意图分类器管线，并阅读 [scripts/reward-modeling/train_intent_classifier.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/reward-modeling/train_intent_classifier.py)——本讲的 `intent_accuracy` 奖励正是它的下游。
- 建议精读两份「异质任务」配置做对比：[scripts/training/task_configs/dialog/gpt2_ppo.yml:L7-L11](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/dialog/gpt2_ppo.yml#L7-L11)（学习型混合奖励 `intent_coeff: 0.75` + `auto_coeff: 0.25`；DailyDialog 数据池用 `<EOU>` 分隔对话轮次，[custom_text_generation_pools.py:L553-L582](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/custom_text_generation_pools.py#L553-L582)）与 [scripts/training/task_configs/totto/t5_ppo.yml:L17-L29](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/totto/t5_ppo.yml#L17-L29)（表格到文本：prompt 是线性化的子表、`max_prompt_length: 512`——正是练习 3 长 prompt 的真实案例；其 [L59-L68](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/totto/t5_ppo.yml#L59-L68) 的 `parent_totto` 指标依赖数据池在 `meta_data` 里携带的 `raw_table`，[custom_text_generation_pools.py:L92-L98](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/data_pools/custom_text_generation_pools.py#L92-L98)）——看看真实任务如何偏离 CommonGen 的模板。
- 最后，把你在综合实践中画的装配链保留下来：[u7-l6] 的架构复盘要求你默画「YAML→装配→rollout→训练→评估→保存」全图，本讲就是那张图的前半段实物版。
