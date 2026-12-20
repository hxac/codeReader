# 一切皆可插拔：七大注册表

## 1. 本讲目标

学完本讲，你应该能够：

1. 说出 RL4LMs 七个注册表各自管理的组件类型，以及每张表里存的是「类」还是「函数」。
2. 跟踪 `build_alg` 中 Policy / Algorithm / Wrapper 三个注册表的协作：一个 YAML 里的 `alg.id` 字符串如何被三次查表、拼装成一个可训练的算法实例。
3. 掌握用 `Registry.add` 接入自定义组件的标准姿势，特别是**注册必须发生在 Trainer 构造之前**这条时机纪律。
4. 理解「YAML 驱动」的本质是「dict 驱动」：`yaml.safe_load` 只是把配置读成嵌套字典，注册表负责把字典里的字符串 id 翻译成 Python 类——因此配置文件不是唯一入口，纯 Python 字典同样可以驱动整套装配。

## 2. 前置知识

### 2.1 注册表模式（Registry Pattern）：一张全局通讯录

注册表模式是插件化框架的常见手法。它回答的问题是：**配置文件里只能写字符串和数字，写不了 Python 类，那框架怎么知道 `id: ppo` 该实例化哪个类？**

答案是维护一张「字符串 id → Python 类」的对照表。RL4LMs 里每个注册表长这样：

```python
# 示例代码：注册表的标准形制（与 registry.py 中的真实结构一致）
class XXXRegistry:
    _registry = {"id_a": ClassA, "id_b": ClassB}  # 类属性：字典

    @classmethod
    def get(cls, id, kwargs):      # 查表
        ...

    @classmethod
    def add(cls, id, cls_):        # 注册新条目
        ...
```

三个初学者需要理解的 Python 细节：

- **类属性**：`_registry` 定义在 class 语句体内，属于类本身而不是某个实例。Python 模块只会被 import 一次，所以全进程所有代码共享**同一张字典**。
- **classmethod**：`get` / `add` 是类方法，不需要（也不应该）先实例化注册表，直接 `XXXRegistry.get("ppo")` 调用。
- **可变全局状态**：字典可以被运行时修改（这正是 `add` 的原理），也意味着 `add` 的副作用是进程级全局的。

### 2.2 YAML 只是字典：配置世界的本质

回顾 [u1-l2] 的结论：入口脚本用 `yaml.safe_load` 把 YAML 读成嵌套 dict，然后按顶层键分派给 Trainer。也就是说，**框架从头到尾消费的都是 dict，YAML 只是 dict 的一种来源**。这一认知是本讲综合实践的理论基础：既然配置就是 dict，那我们完全可以不写 YAML 文件，在 Python 里手写一个等价的 dict，再配上 `Registry.add` 注册的自定义组件，就能组装出一次完整训练。

### 2.3 装配期 fail-fast：拼错 id 死在起跑线

承接 [u1-l3] 与 [u6-l1] 的结论：`OnPolicyTrainer.__init__` 内部立即执行 `_setup`，把六个配置块装配成运行时对象；装配靠 build_* 工厂，工厂靠注册表查表。因此：

- 配置里拼错任何 id，报错发生在**构造 Trainer 时**，而不是训练跑了一半；
- 本讲的全部内容，就是把 [u6-l1] 里那六个 build_* 工厂的「查询后端」单独拿出来解剖。

## 3. 本讲源码地图

| 文件 | 角色 |
| --- | --- |
| [rl4lms/envs/text_generation/registry.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L1-L265) | 本讲主战场：七个注册表的完整定义，仅约 265 行 |
| [rl4lms/envs/text_generation/training_utils.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L46-L123) | build_* 工厂函数，注册表的主要消费方（[u6-l1] 已精读其装配顺序，本讲只看查表细节） |
| [rl4lms/envs/text_generation/utils_supervised.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/utils_supervised.py#L215-L268) | 监督评估路径对 Metric / PostProcessor 两张表的「延迟解析」 |
| [rl4lms/envs/text_generation/reward.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L126-L136) | 奖励函数构造期对 RewardFunctionRegistry 的二次查表（shaping_fn 懒解析） |
| [rl4lms/envs/text_generation/alg_wrappers.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L90-L114) | WrapperRegistry 四个 id 共同指向的包装工厂 `wrap_onpolicy_alg`（[u5-l1] 已精读其 rollout） |
| [scripts/training/train_text_generation.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py#L1-L10) | import 链的起点：import Trainer 模块就会连带加载全部注册表 |
| [README.md](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L193-L292) | 官方「Adding xxx」系列文档与 Registry 一节的正式说法 |
| [rl4lms/envs/text_generation/test_datapool.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_datapool.py#L4-L12)、[rl4lms/envs/text_generation/test_metric.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_metric.py#L11-L32) | 仓库自带的最小组件样例，可直接当自定义组件的模板 |
| [scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L1-L54) | id 引用方式的活样本：六个配置块里共出现 5 处注册表 id |

## 4. 核心概念与源码讲解

### 4.1 注册表清单与职责

#### 4.1.1 概念说明

RL4LMs 的全部可插拔组件分属七张注册表，全部集中在 `registry.py` 一个文件里。它们形制高度一致（类属性字典 + `get` + `add`），但**职责与「存的东西」不同**：

- 前三张对应 [u1-l1] 讲的「四大构建块」中的三个：数据池、奖励函数、评估指标；
- Policy 与 Algorithm 两张分别管理「谁生成文本」与「怎么更新参数」；
- Wrapper 表管理「把算法类加工成 LM 专用算法」的工厂函数（[u5-l1] 的 `wrap_onpolicy_alg`）；
- PostProcessor 表管理生成文本的后处理函数（目前只有 1 个，且仅监督路径消费，见 [u3-l3]）。

一个容易忽略的要点：**七张表是七个独立的命名空间**。同一个字符串 id 可以同时出现在多张表里而互不冲突——`"increasing_numbers"` 既是奖励也是指标，`"ppo"` 既是算法类也是包装函数。这就是为什么合成任务 YAML 里 `reward_fn.id` 和 `train_evaluation.metrics[].id` 可以写同一个名字而各查各的表。

#### 4.1.2 核心流程

以 [u6-l1] 的装配顺序为时间轴，一次 `OnPolicyTrainer(...)` 构造会触发如下查表：

1. `build_reward_fn` → 查 **RewardFunctionRegistry** 1 次；
2. `build_metrics` → 查 **MetricRegistry** N 次（N 为 metrics 列表长度，可为 0）；
3. `build_datapool` → 查 **DataPoolRegistry** 3 次（train / val / test 各一次）；
4. `build_alg` → 查 **PolicyRegistry** 1 次（id 来自 `alg.policy.id`）+ 查 **AlgorithmRegistry** 1 次（id 来自 `alg.id`）+ 查 **WrapperRegistry** 1 次（id 同样是 `alg.id`）。

另有两处训练期之外的消费：

- **奖励内部的二次查表**：带 `shaping_fn` 的奖励（如 meteor）在构造期再查一次 RewardFunctionRegistry 解析塑形函数（见 4.2）；
- **监督路径的延迟查表**：`utils_supervised` 在每次评估时按 metric_config 逐个查 **MetricRegistry**，并在生成时查 **PostProcessorRegistry**（RL 路径不用后处理表）。

#### 4.1.3 源码精读

先看整个文件的骨架。`registry.py` 顶部先 import 全部内置组件，再定义七张表。这段 import 区是理解「注册表 = 组件生态的汇总入口」的关键：

[rl4lms/envs/text_generation/registry.py:L6-L9](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L6-L9)——四个在线策略算法类在此被导入，AlgorithmRegistry 的 `_registry` 字典随后直接引用它们：

```python
from rl4lms.algorithms.a2c.a2c import A2C
from rl4lms.algorithms.nlpo import NLPO
from rl4lms.algorithms.ppo.ppo import PPO
from rl4lms.algorithms.trpo import TRPO
```

[rl4lms/envs/text_generation/registry.py:L10-L84](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L10-L84)——接着导入 13 个数据池类、包装工厂、21 个指标类、4 个策略类、19 个奖励类等。这段 import 的直接后果是：**任何人只要 import 这个模块，就会连带加载全部内置组件及其第三方依赖**（`metric.py` 顶部就 import 了 gem_metrics、rouge 等重依赖，见 [rl4lms/envs/text_generation/metric.py:L1-L19](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/metric.py#L1-L19)）。这解释了为什么自定义组件脚本必须装齐全量依赖——缺任何一个第三方包，连 import 都过不去。

七张表的定义逐一看。**第一张：DataPoolRegistry**：

[rl4lms/envs/text_generation/registry.py:L87-L112](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L87-L112)——数据池注册表，存 13 个 `TextGenPool` 子类；`get` 调用的不是构造器而是类方法 `prepare` 工厂（这是它与其余六张表最大的差异，4.2 详解）；`add` 把新类写进字典：

```python
class DataPoolRegistry:
    _registry = {
        "dummy_pool": TestTextGenPool,
        "imdb": IMDB,
        "commongen": CommonGen,
        # ……共 13 项：cnn_daily_mail、totto、narrative_qa、
        # wmt16、crd3、daily_dialog 等
    }

    @classmethod
    def get(cls, datapool_id: str, kwargs: Dict[str, Any]) -> TextGenPool:
        datapool_cls = cls._registry[datapool_id]
        datapool = datapool_cls.prepare(**kwargs)
        return datapool

    @classmethod
    def add(cls, id: str, datapool_cls: Type[TextGenPool]):
        DataPoolRegistry._registry[id] = datapool_cls
```

**第二张：RewardFunctionRegistry**（[rl4lms/envs/text_generation/registry.py:L115-L146](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L115-L146)）：存 19 个奖励类（含两个合成奖励、十余个指标奖励、学习型奖励与偏好奖励模型），`get` 用标准构造器 `reward_cls(**kwargs)` 实例化。

**第三张：MetricRegistry**（[rl4lms/envs/text_generation/registry.py:L149-L182](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L149-L182)）：存 21 个指标类，`get` 同样用构造器。注意它与 RewardFunctionRegistry 的条目名大量重合（`increasing_numbers`、`meteor`、`rouge`、`ter`、`chrf`、`sacre_bleu`、`learned_reward`、`intent_accuracy`），但映射到**不同的类**——奖励和指标是两套独立实现。

**第四张：PolicyRegistry**（[rl4lms/envs/text_generation/registry.py:L185-L200](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L185-L200)）：只存 4 个 LM actor-critic 策略类，`get` **不实例化、直接返回类本身**：

```python
class PolicyRegistry:
    _registry = {
        "causal_lm_actor_critic_policy": CausalLMActorCriticPolicy,
        "seq2seq_lm_actor_critic_policy": Seq2SeqLMActorCriticPolicy,
        "maskable_causal_lm_actor_critic_policy": MaskedCausalLMActorCriticPolicy,
        "maskable_seq2seq_lm_actor_critic_policy": MaskedSeq2SeqLMActorCriticPolicy,
    }

    @classmethod
    def get(cls, policy_id: str) -> Type[LMActorCriticPolicy]:
        policy_cls = cls._registry[policy_id]
        return policy_cls
```

这 4 个 id 全部指向 [u4-l1] 讲过的新 `policy/` 包两族四类；策略的具体实例化延迟到 SB3 算法构造器内部完成（4.2 详解）。

**第五张：AlgorithmRegistry**（[rl4lms/envs/text_generation/registry.py:L203-L225](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L203-L225)）：存 4 个算法类（`nlpo` / `trpo` / `ppo` / `a2c`），`get` 返回类，并且用 try/except 把未命中包装成 `NotImplementedError`：

```python
    @classmethod
    def get(
        cls, alg_id: str
    ) -> Union[Type[OnPolicyAlgorithm], Type[OffPolicyAlgorithm]]:
        try:
            alg_cls = cls._registry[alg_id]
        except KeyError:
            raise NotImplementedError
        return alg_cls
```

**第六张：WrapperRegistry**（[rl4lms/envs/text_generation/registry.py:L228-L246](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L228-L246)）：四个算法 id 全部指向**同一个函数** `wrap_onpolicy_alg`——即 [u5-l1] 精读的类工厂。这张表的意义在于解耦：如果某个算法将来需要不同的 rollout 包装，只要在这里换成别的函数即可，无需改 `build_alg`。

**第七张：PostProcessorRegistry**（[rl4lms/envs/text_generation/registry.py:L249-L264](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L249-L264)）：只有 1 个条目 `three_sentence_summary`（一个普通的 str→str 函数），目前仅被监督评估路径消费（[u3-l3] 已指出 RL 评估路径暂无后处理入口）。

汇总成一张职责总表（条目数由源码字典逐项数出）：

| 注册表 | 条目数 | 存的值 | `get` 返回 | 主要消费方 |
| --- | --- | --- | --- | --- |
| DataPoolRegistry | 13 | `TextGenPool` 子类 | `prepare()` 造出的池实例 | `build_datapool`（每 split 一次，共 3 次） |
| RewardFunctionRegistry | 19 | `RewardFunction` 子类 | 构造出的奖励实例 | `build_reward_fn`；奖励内部的 shaping_fn 解析 |
| MetricRegistry | 21 | `BaseMetric` 子类 | 构造出的指标实例 | `build_metrics`（RL 路径）；`utils_supervised` 评估期（监督路径） |
| PolicyRegistry | 4 | `LMActorCriticPolicy` 子类 | **类本身**（不实例化） | `build_alg` → 交给 SB3 算法构造器 |
| AlgorithmRegistry | 4 | `OnPolicyAlgorithm` 子类 | **类本身** | `build_alg` |
| WrapperRegistry | 4 | 包装工厂**函数** | **函数本身** | `build_alg` |
| PostProcessorRegistry | 1 | str→str **函数** | **函数本身** | `utils_supervised.generate_on_samples`（仅监督评估） |

七张表合计 66 个条目。它们是同一个文件里的七个平行世界：**决策表（id→类）在模块加载时就固化为类属性字典，`get` 负责翻译，`add` 负责扩充。**

#### 4.1.4 代码实践

**实践目标**：写一个「注册表体检脚本」，把七张表当成可枚举的字典直接观察，验证上表中的条目数与 id 清单。

**操作步骤**：

1. 在仓库根目录新建 `inspect_registries.py`，写入下面的**示例代码**：

```python
from rl4lms.envs.text_generation.registry import (
    DataPoolRegistry, RewardFunctionRegistry, MetricRegistry,
    PolicyRegistry, AlgorithmRegistry, WrapperRegistry, PostProcessorRegistry)

for reg in (DataPoolRegistry, RewardFunctionRegistry, MetricRegistry,
            PolicyRegistry, AlgorithmRegistry, WrapperRegistry,
            PostProcessorRegistry):
    print(f"{reg.__name__} ({len(reg._registry)} entries):")
    for id_ in sorted(reg._registry):
        print(f"  {id_} -> {reg._registry[id_].__name__}")
```

2. 运行 `python inspect_registries.py`。

**需要观察的现象**：七张表的全部 id 与对应的类名被逐行打印；`_registry` 虽然是下划线开头的「私有」属性，但没有任何公开枚举接口，直接读它是最可靠的体检方式（官方没有提供 `list()` 方法）。

**预期结果**（由源码字典静态数出，运行输出**待本地验证**）：条目数依次为 `13 / 19 / 21 / 4 / 4 / 4 / 1`；RewardFunctionRegistry 与 MetricRegistry 会打印出大量同名 id（如 `increasing_numbers`），但箭头右侧的类名不同（`RewardIncreasingNumbers` vs `IncreasingNumbersinText`）。

**注意**：此脚本 import 链很重（会加载 torch、transformers、全部指标依赖），首次运行可能较慢；若报 `ModuleNotFoundError`，说明环境缺某个第三方依赖，需按 README 安装。

#### 4.1.5 小练习与答案

**练习 1**：配置里写了 `id: rouge`，它究竟会实例化哪个类？不看源码的前提下如何回答？

**参考答案**：取决于它出现在哪个配置块——`reward_fn.id: rouge` 查 RewardFunctionRegistry 得 `RougeRewardFunction`；`train_evaluation.metrics[].id: rouge` 查 MetricRegistry 得 `RougeMetric`。同 id 跨表不冲突，因为七张表是独立命名空间。

**练习 2**：`import rl4lms.envs.text_generation.registry` 这行代码执行时，框架里发生了什么？

**参考答案**：模块级 import 立即加载全部内置组件（四种算法、13 个数据池、21 个指标、4 个策略、19 个奖励及其重依赖），同时七个 `_registry` 字典字面量被求值并固化为类属性。此后全进程共享这七张表。

**练习 3**：为什么 WrapperRegistry 里四个 id 指向的是同一个函数 `wrap_onpolicy_alg`，而不是像 AlgorithmRegistry 那样各指各的类？

**参考答案**：因为四个算法共享同一套 LM 专用 rollout 机制（[u5-l1] 的 `collect_rollouts`），差异只在各自的 `train()`。把「算法类」与「rollout 包装」分开注册，意味着将来某个算法若需要不同的 rollout 逻辑，只需替换它在 WrapperRegistry 里的条目，而 `build_alg` 一行都不用改——这正是注册表解耦的价值。

---

### 4.2 id → 类的解析路径

#### 4.2.1 概念说明

「解析」要回答三个问题：**查哪张表**（用哪个 id）、**拿到什么**（类？实例？函数？）、**何时查**（装配期还是评估期）。其中第二个问题最容易被想当然：七张表的 `get` 语义并不统一，可归纳为四种：

1. **`prepare` 工厂式**（仅 DataPoolRegistry）：`get` 调用 `datapool_cls.prepare(**kwargs)`——类方法工厂，不是构造器。你注册的池类必须重写 `prepare`，否则装配期直接 `AttributeError`。
2. **构造器式**（RewardFunctionRegistry、MetricRegistry）：`get` 调用 `cls(**kwargs)`——配置里的 `args` 字典被原样展开成 `__init__` 的关键字参数。
3. **返回类式**（PolicyRegistry、AlgorithmRegistry）：`get` 把类本身交出去，实例化交给调用方（SB3 算法构造器）。
4. **返回函数式**（WrapperRegistry、PostProcessorRegistry）：`get` 交出一个工厂函数或普通函数。

#### 4.2.2 核心流程

**主线：`build_alg` 的三表协作。** 一个 `alg.id: ppo` 要经过三次查表才能变成可训练对象，伪代码如下：

```
输入 alg_config（YAML 的 alg 块）
│
├─ 查表①  policy_cls = PolicyRegistry.get(alg_config["policy"]["id"])
│         # 注意：策略 id 在 alg.policy.id，与 alg.id 是两个字段！
│
├─ 查表②  alg_cls = AlgorithmRegistry.get(alg_config["id"])
│
├─ 组装   alg_kwargs = {"policy": policy_cls,        # 类本身传给 SB3
│                       "env": env,
│                       "policy_kwargs": policy_args}  # args 里注入 state_dict
│          alg_kwargs ← 合并 alg_config["args"]        # n_steps/batch_size 等
│
├─ 查表③  wrapper = WrapperRegistry.get(alg_config["id"])
│
└─ 组合   alg = wrapper(alg_cls, alg_kwargs, kl_coeff, tracker,
│                        target_kl, norm_reward)
          # wrapper 内部动态生成 OnPolicyAlgText(alg_class, WarmStartMixin)
          # 并实例化（见 u5-l1）
```

要害有三处：

- **两个 id 字段分工**：`alg.id` 同时是 AlgorithmRegistry 和 WrapperRegistry 的键；`alg.policy.id` 才是 PolicyRegistry 的键。两者完全独立，拼错任何一个都会 fail-fast。
- **策略实例化延迟**：`policy_cls`（类）被放进 `alg_kwargs["policy"]`，真正的 `policy_cls(**policy_kwargs)` 发生在 SB3 的算法构造器内部——这是 stable-baselines3 的原生机制（策略类作为参数传入算法），RL4LMs 原样复用。所以 PolicyRegistry.get 无需关心构造参数，参数经 `policy_kwargs` 通道单独传递。
- **`kl_div` 必填**：`alg_config["kl_div"]["coeff"]` 是直接下标访问，缺 `kl_div` 或 `coeff` 键立刻 KeyError——它是 [u6-l1] 指出的唯一 fail-fast 必填键。

**次线 1：两类报错风格。** 七张表的 `get` 对未知 id 的反应分两派：

| 风格 | 注册表 | 行为 |
| --- | --- | --- |
| 直接下标 | DataPool / Reward / Metric / Policy | 抛 `KeyError`，异常消息里带着拼错的 id |
| try/except 包装 | Algorithm / Wrapper / PostProcessor | 捕获 KeyError 后 `raise NotImplementedError` |

后一派的报错信息里**看不到**具体是哪个 id 没查到（`NotImplementedError` 无参数），排查时需要看 traceback 上层的调用点——这是这套代码的小瑕疵，但 traceback 会停在 `build_alg` 里，足以定位是哪个配置块。

**次线 2：奖励内部的二次查表（懒解析）。** `registry.py` 顶部 import 了 `reward.py`；反过来，`reward.py` 里带塑形的奖励又需要查 RewardFunctionRegistry 解析 `shaping_fn`。为避免循环 import，它把 import 推迟到构造函数体内执行。

**次线 3：RL 路径与监督路径的解析时机不同。**

- RL 路径：`build_metrics` 在 `_setup` 期一次性实例化所有指标，之后每次评估复用同一批实例；
- 监督路径：`utils_supervised` **每次评估时**才按 metric_config 逐个查表实例化（延迟解析）；
- 后处理器：仅监督路径的 `generate_on_samples` 消费 PostProcessorRegistry，且它对 `generation_kwargs` 执行 `pop("post_processing_fn")`（无默认值）——监督配置的 generation_kwargs **必须显式**带这个键（值可为 `None`），否则直接 KeyError。

**次线 4：dict 会被就地改写。** `build_datapool` 把 `"split"` 写进 `datapool_config["args"]`；`build_alg` 把 `"state_dict"` 写进 `alg_config["policy"]["args"]`。也就是说，**你的配置 dict 在装配过程中被就地修改了**（[u6-l1] 讲过的 warm start 注入正是靠这个）。这进一步印证「配置即数据、装配即改写」的 dict 驱动本质。

#### 4.2.3 源码精读

**主线：`build_alg` 全景**。[rl4lms/envs/text_generation/training_utils.py:L98-L123](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L98-L123)——三次查表 + 一次动态组合，就是 RL4LMs「配置驱动」在算法侧的全部实现：

```python
def build_alg(alg_config: Dict[str, Any],
              env: TextGenEnv,
              tracker: Tracker,
              policy_state: Dict[str, Any],
              alg_state: Dict[str, Any]):
    # TBD - move these to a registry once the experimentation is done
    # Also switch to Sb3 algos when possible with minimal code adaptations
    policy_config = alg_config["policy"]
    policy_cls = PolicyRegistry.get(policy_config["id"])     # 查表①
    alg_cls = AlgorithmRegistry.get(alg_config["id"])        # 查表②

    policy_args = policy_config["args"]
    policy_args["state_dict"] = policy_state                 # 就地注入 warm start
    alg_kwargs = {
        "policy": policy_cls,                               # 类本身，不实例化
        "env": env,
        "policy_kwargs": policy_args,
    }
    alg_kwargs = {**alg_kwargs, **alg_config.get("args")}   # 合并 alg.args
    wrapper = WrapperRegistry.get(alg_config["id"])         # 查表③
    alg = wrapper(alg_cls, alg_kwargs,
                  alg_config["kl_div"]["coeff"], tracker,
                  alg_config["kl_div"].get("target_kl", None),
                  alg_config["kl_div"].get("norm_reward", False))
    alg.load_from_dict(alg_state)
    return alg
```

两个细节值得指出：

- 第 103-104 行那句 `# TBD - move these to a registry once the experimentation is done`——注册表本身就是「TBD」的产物：这三行查表代码是后来演进出来的，注释忘了删，成了架构演化的活化石；
- `alg_kwargs = {**alg_kwargs, **alg_config.get("args")}` 中后者覆盖前者——若有人在 `alg.args` 里误写 `policy:` 或 `env:` 键，会悄悄覆盖掉前面塞好的值，这是配置合并顺序上一个小小的隐雷。

**wrapper 的签名**。[rl4lms/envs/text_generation/alg_wrappers.py:L90-L98](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L90-L98)——WrapperRegistry 里所有条目都指向这个函数，`build_alg` 用「算法类 + 参数包 + KL 配置」调用它：

```python
def wrap_onpolicy_alg(
    alg_class: Type[OnPolicyAlgorithm],
    alg_kwargs: Dict[str, Any],
    kl_coeff: float,
    tracker: Tracker,
    target_kl: float = None,
    norm_reward: bool = False,
):
    class OnPolicyAlgText(alg_class, OnPolicyWarmStartMixin):
        ...
```

函数末尾（[rl4lms/envs/text_generation/alg_wrappers.py:L406-L408](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L406-L408)）实例化这个动态组合类并返回——即 `build_alg` 最终拿到的 `alg`。

**其余 build_* 的查表点**：

- [rl4lms/envs/text_generation/training_utils.py:L46-L49](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L46-L49)——奖励解析：`RewardFunctionRegistry.get(reward_config["id"], reward_config.get("args", {}))`，id 缺失直接 KeyError；
- [rl4lms/envs/text_generation/training_utils.py:L52-L55](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L52-L55)——指标解析：列表推导逐个查 MetricRegistry；metrics 列表缺省为空（`.get("metrics", [])`），所以「不配指标」也合法；
- [rl4lms/envs/text_generation/training_utils.py:L58-L68](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L58-L68)——数据池解析：`_get_datapool_by_split` 内先 `kwargs["split"] = split` 再查表，对 train/val/test 各调用一次。

**懒解析的证据**。[rl4lms/envs/text_generation/reward.py:L126-L136](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/reward.py#L126-L136)——`MeteorRewardFunction.__init__` 在函数体内 import 注册表并解析 `shaping_fn`，绕开 `registry.py ⇄ reward.py` 的循环依赖；同样的写法在 reward.py 中出现 4 处（L130、L170、L212、L383）：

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

注意后果：塑形函数的解析发生在**奖励实例化时**（即 `build_reward_fn` 期间），所以自定义塑形函数同样必须**先注册、后构造 Trainer**。

**监督路径的延迟解析**。[rl4lms/envs/text_generation/utils_supervised.py:L221-L227](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/utils_supervised.py#L221-L227)——评估时才逐个 `MetricRegistry.get` 实例化指标（对比 RL 路径在 `_setup` 一次性实例化）：

```python
    if metrics_config_dict is not None:
        for metric_config in tqdm(metrics_config_dict, desc="Computing metrics"):
            # instantiate the config here
            metric = MetricRegistry.get(
                metric_config["id"], metric_config.get("args", {}))
            metric_dict = metric.compute(
                all_prompt_texts, all_generated_texts, all_ref_texts, all_meta_infos, model, split_name)
```

[rl4lms/envs/text_generation/utils_supervised.py:L264-L268](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/utils_supervised.py#L264-L268)——后处理器解析：从 generation_kwargs 里 `pop` 出 `post_processing_fn` 再查 PostProcessorRegistry（无默认值的 pop 意味着该键必填）：

```python
    generation_kwargs = deepcopy(generation_kwargs)
    post_processing_fn = generation_kwargs.pop("post_processing_fn")
    if post_processing_fn is not None:
        post_processing_fn = PostProcessorRegistry.get(
            post_processing_fn["id"])
```

**import 链的起点**。[scripts/training/train_text_generation.py:L6-L10](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py#L6-L10)——入口脚本 import Trainer 模块；而 [rl4lms/envs/text_generation/training_utils.py:L10-L15](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L10-L15) 顶部就 import 了六张表（RL 路径用到的那六张，PostProcessorRegistry 只被监督路径引用）。所以：**训练入口被 import 的那一刻，七张表就已带着默认条目躺在内存里了**。

#### 4.2.4 代码实践

**实践目标**：亲手触发两类查表失败，把「装配期 fail-fast」和两类报错风格变成可复现的体感。

**操作步骤**：

1. 在仓库根目录新建 `probe_registry_errors.py`，写入下面的**示例代码**：

```python
from rl4lms.envs.text_generation.registry import (
    DataPoolRegistry, RewardFunctionRegistry, MetricRegistry,
    PolicyRegistry, AlgorithmRegistry, WrapperRegistry, PostProcessorRegistry)

bad = "no_such_id"
for reg in (DataPoolRegistry, RewardFunctionRegistry,
            MetricRegistry, PolicyRegistry):
    try:
        reg.get(bad) if reg is PolicyRegistry else reg.get(bad, {})
    except KeyError as e:
        print(f"{reg.__name__} -> KeyError: {e}")

for reg in (AlgorithmRegistry, WrapperRegistry, PostProcessorRegistry):
    try:
        reg.get(bad)
    except NotImplementedError:
        print(f"{reg.__name__} -> NotImplementedError")
```

2. 运行脚本，记录四张表抛 `KeyError`（消息含 `no_such_id`）与三张表抛 `NotImplementedError`（消息为空）的差异。
3. 复制一份 `scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml`，把 `alg.id` 从 `ppo` 改成 `ppo_typo`，用入口脚本运行这份配置。
4. 观察报错的完整 traceback，记下它停在哪一层。

**需要观察的现象**：步骤 3 的 traceback 应当自上而下经过：入口 `main` → `OnPolicyTrainer(...)` → `_setup` → `build_alg` → `AlgorithmRegistry.get` → `NotImplementedError`；同时**结果目录和 config.json 已经被写下**——因为 [scripts/training/train_text_generation.py:L27-L34](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py#L27-L34) 中 Tracker 先于 Trainer 构造。

**预期结果**：以上报错位置与顺序均由源码静态可推（`_setup` 在 `__init__` 内同步执行、`build_alg` 直接下标取 `kl_div` 等），具体运行输出**待本地验证**。

#### 4.2.5 小练习与答案

**练习 1**：为什么 PolicyRegistry.get 不负责实例化策略？

**参考答案**：因为策略实例化的时机与方式由 stable-baselines3 的算法构造器决定——算法构造器接收 `policy`（类）与 `policy_kwargs`（参数）并在内部完成实例化。RL4LMs 复用了这套机制：注册表只负责「id→类」翻译，把类本身交给 `build_alg` 塞进 `alg_kwargs["policy"]`，参数则经 `policy_kwargs` 通道（含注入的 `state_dict`）单独传递。

**练习 2**：把 YAML 里的 `alg.id` 写成大写 `PPO` 会发生什么？

**参考答案**：查表是精确字符串匹配，`"PPO" not in _registry` → `KeyError` → 被 `AlgorithmRegistry.get` 捕获后转为 `NotImplementedError`，在 Trainer 构造阶段 fail-fast。id 是大小写敏感的。

**练习 3**：RL 路径与监督路径的指标解析时机有何不同？各自带来什么行为差异？

**参考答案**：RL 路径在 `OnPolicyTrainer._setup` 期由 `build_metrics` 一次性实例化所有指标实例，此后所有评估轮次复用；监督路径在每次评估时才按 metric_config 逐个实例化（延迟解析）。差异之一是资源占用模式（RL 常驻持有指标对象）；更重要的是它决定了「自定义指标必须先于 Trainer 构造注册」这条纪律对两条路径的约束点不同——RL 路径卡在 `_setup`，监督路径卡在第一次评估。

---

### 4.3 自定义组件接入流程

#### 4.3.1 概念说明

接入自定义组件有两条路，对应两类使用者：

- **方式 A（改源码 / PR 方式）**：直接在 `registry.py` 的对应 `_registry` 字典里加一行。README 的官方说法是「just register your custom components by adding them to corresponding registry」——面向想把组件贡献回仓库的人。
- **方式 B（运行时注册）**：在自己的脚本里 `XXXRegistry.add("my_id", MyClass)`，**不改任何源码**。因为 `_registry` 是可变的类属性字典，add 就是往这张进程级字典里塞一条。面向快速实验和私有组件——本讲综合实践采用的就是这条路。

无论哪条路，都必须满足各类组件的**实现契约**（前几讲已逐一精读过）：

| 组件 | 基类 / 契约 | 必须实现 | 详见 |
| --- | --- | --- | --- |
| 数据池 | `TextGenPool` | `prepare(cls, split, **args)` 类方法工厂 | [u2-l1] |
| 奖励函数 | `RewardFunction` | `__call__(prev_obs, action, current_obs, done, meta_info) -> float` | [u3-l1] |
| 指标 | `BaseMetric` | `compute(...) -> {名称: (句子级分数, 语料级分数)}` | [u3-l3] |
| 算法 | SB3 `OnPolicyAlgorithm` | `train()` | [u5-l3]、[u7-l2] |
| 策略 | `LMActorCriticPolicy` | 8 个抽象方法（`_build_model_heads` 等） | [u4-l1]、[u7-l3] |
| 后处理 | 无基类 | 普通 str→str 函数 | [u3-l3] |

**一条贯穿全讲的时机纪律**：`add` 必须发生在 `OnPolicyTrainer(...)` 构造**之前**。原因是 [u6-l1] 讲过的装配时序——`_setup` 就在 `__init__` 里同步执行，Trainer 构造完的那一刻，七张表里有没有你的条目已经决定了装配结果；之后再 add，这次训练永远不会用到它。

#### 4.3.2 核心流程

标准四步接入流程（方式 B）：

```
① 实现组件类（满足上表契约）
        ↓
② XXXRegistry.add("my_id", MyCls)   ← 必须先于 Trainer 构造
        ↓
③ 配置引用：YAML（或纯 Python dict）里写 id: my_id
        ↓
④ OnPolicyTrainer(...) → _setup → build_* → Registry.get 查到你的类
        ↓
   train_and_eval() 正常跑通
```

四个已知的坑（均可在源码中直接验证）：

1. **同名覆盖不报警**：`add` 对已存在的 id 直接覆盖。副作用有正反两面——可以借此「monkey-patch」替换内置组件做实验，也可能无意中踩坏内置行为；且影响同进程内**所有后续**装配。
2. **`add` 的实现写死了类名**：例如 [rl4lms/envs/text_generation/registry.py:L110-L112](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L110-L112) 写的是 `DataPoolRegistry._registry[id] = datapool_cls` 而非 `cls._registry[id]`——七张表无一例外。就算你继承某个注册表类，`add` 也永远写进原表，不存在「私有子注册表」。
3. **没有枚举 / 反注册 API**：排查只能直接读 `_registry`（见 4.1.4 体检脚本）。
4. **数据池走 `prepare` 而非构造器**：注册一个没有 `prepare` 的池类，装配期在 `datapool_cls.prepare(**kwargs)` 处抛 `AttributeError`，报错信息不会提醒你「该重写 prepare」——需要自己联想到 4.2 的第一类 `get` 语义。

#### 4.3.3 源码精读

**官方文档的说法**。[README.md:L291-L292](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L291-L292)——Registry 一节只有一句话，把五个「Adding xxx」小节（[README.md:L193-L289](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L193-L289)，覆盖数据集、奖励、指标、算法、策略）收束到同一个动作上：

> Finally, just register your custom components by adding them to corresponding [registry](…), after which they can be used directly from configs similar to pre-defined components

**`add` 七连**。七张表的 `add` 形制完全一致，可逐一核对：

- [rl4lms/envs/text_generation/registry.py:L110-L112](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L110-L112)——DataPoolRegistry.add：写死 `DataPoolRegistry._registry[id] = datapool_cls`；
- [rl4lms/envs/text_generation/registry.py:L144-L146](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L144-L146)——RewardFunctionRegistry.add：同样写死类名，收奖励类；
- [rl4lms/envs/text_generation/registry.py:L180-L182](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L180-L182)——MetricRegistry.add：收指标类；
- [rl4lms/envs/text_generation/registry.py:L198-L200](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L198-L200)——PolicyRegistry.add：收策略类；
- [rl4lms/envs/text_generation/registry.py:L221-L225](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L221-L225)——AlgorithmRegistry.add：收算法类；
- [rl4lms/envs/text_generation/registry.py:L244-L246](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L244-L246)——WrapperRegistry.add：收包装函数；
- [rl4lms/envs/text_generation/registry.py:L262-L264](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L262-L264)——PostProcessorRegistry.add：收普通函数。

**仓库自带的最小组件样例**（可直接当模板）。[rl4lms/envs/text_generation/test_datapool.py:L4-L12](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_datapool.py#L4-L12)——`TestTextGenPool`（注册名 `dummy_pool`）就是 README 教你写的那个 `MyDataPool` 的官方版：凭空生成 n 条相同样本，零数据成本：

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

[rl4lms/envs/text_generation/test_metric.py:L11-L32](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_metric.py#L11-L32)——`IncreasingNumbersinText` 指标则示范了「指标复用奖励的静态打分方法」的写法（[u3-l3] 讲过这一口径一致性设计）。

**时机纪律的直接证据**。[rl4lms/envs/text_generation/training_utils.py:L151-L167](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L151-L167)——`_setup` 的全部装配都发生在 `OnPolicyTrainer.__init__`（[rl4lms/envs/text_generation/training_utils.py:L131-L149](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L131-L149) 的末行）之内，没有任何延迟：

```python
    def _setup(self):
        # load trainer state from available previous checkpoint if available
        self.load_trainer_state(self._tracker)

        # build components
        self._tokenizer = build_tokenizer(self._tokenizer_config)
        self._reward_fn = build_reward_fn(self._reward_config)
        self._metrics = build_metrics(
            self._train_eval_config.get("metrics", []))
        self._samples_by_split = build_datapool(
            self._datapool_config)
        self._env = build_env(self._env_config, self._reward_fn,
                              self._tokenizer, self._samples_by_split["train"])
        self._alg = build_alg(self._on_policy_alg_config,
                              self._env, self._tracker,
                              self._policy_state_dict,
                              self._alg_state_dict)
```

因此「先 add、后构造 Trainer」不是风格建议，而是硬性时序要求：`__init__` 一执行完，查表结果就固化进了 `self._reward_fn`、`self._metrics` 等实例属性里。

#### 4.3.4 代码实践

**实践目标**：跑通「实现 → `Registry.add` → 与 Trainer 完全相同的解析路径 → 验证」的最小闭环，把注册表从「读到的知识」变成「用过的工具」。

**操作步骤**：

1. 在仓库根目录新建 `register_my_reward.py`，写入下面的**示例代码**（即 [u3-l1] 实现过的数字占比稀疏奖励，这里加上一个静态打分方法便于直接单测——模仿 [rl4lms/envs/text_generation/test_metric.py:L23-L27](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_metric.py#L23-L27) 里指标调用奖励静态方法的仓库惯例）：

```python
from typing import Any, Dict

from rl4lms.envs.text_generation.registry import RewardFunctionRegistry
from rl4lms.envs.text_generation.reward import RewardFunction
from rl4lms.envs.text_generation.training_utils import build_reward_fn


class MyRewardFunction(RewardFunction):
    """done 时按生成文本中数字字符的占比打稀疏分，否则为 0。"""

    @classmethod
    def digit_ratio(cls, text: str) -> float:
        return sum(ch.isdigit() for ch in text) / max(len(text), 1)

    def __call__(self, prev_observation, action: int,
                 current_observation, done: bool,
                 meta_info: Dict[str, Any] = None) -> float:
        if done:
            return self.digit_ratio(current_observation.context_text)
        return 0.0


# ① 注册（必须在任何 Trainer 构造之前执行本脚本/本 import）
RewardFunctionRegistry.add("my_digit_ratio", MyRewardFunction)

# ② 走与 Trainer._setup 完全相同的解析路径
reward_fn = build_reward_fn({"id": "my_digit_ratio", "args": {}})
print("查表实例化得到:", type(reward_fn).__name__)

# ③ 直接单测打分逻辑
print("digit_ratio('a1b2c3') =", MyRewardFunction.digit_ratio("a1b2c3"))
```

2. 运行 `python register_my_reward.py`。

**需要观察的现象**：第一行输出证明 `build_reward_fn`（Trainer 内部用的同一条工厂路径）查到了你注册的类并完成实例化；第二行输出验证打分逻辑。

**预期结果**：`查表实例化得到: MyRewardFunction`；`digit_ratio('a1b2c3') = 0.5`。打分函数是纯 Python，此结果可直接推得；import 链与注册流程**待本地验证**。

3. （可选）再写一行破坏性实验：把 `add` 移到 `build_reward_fn` 调用**之后**，观察 `KeyError: 'my_digit_ratio'`——亲手确认「注册时机」纪律。

#### 4.3.5 小练习与答案

**练习 1**：如果在 `OnPolicyTrainer` 构造完成之后才调用 `Registry.add`，会发生什么？

**参考答案**：这次训练完全不受影响——`_setup` 已经在 `__init__` 里查完表，组件实例固化进了 Trainer 的实例属性。你的新条目只是躺在字典里，要等**下一次**（重新）构造 Trainer 才可能被用到。

**练习 2**：想临时把内置 `increasing_numbers` 奖励换成自己魔改的版本，又不想改源码、不想新建 id，怎么办？

**参考答案**：用同名覆盖：`RewardFunctionRegistry.add("increasing_numbers", MyVariantReward)`。它会替换该进程内后续所有装配中的同名条目（[u3-l1] 的奖励契约是鸭子类型，不强制继承基类也能被 `cls(**kwargs)` 实例化）。代价是进程级全局生效，可能影响你接下来跑的其他实验。

**练习 3**：为什么你写的自定义组件脚本一 import 就报 `ModuleNotFoundError`，即使你根本没用任何指标？

**参考答案**：因为 `registry.py` 顶部无差别地 import 了全部内置组件（见 4.1.3），`metric.py` 又 import 了 gem_metrics、rouge 等第三方依赖。注册表把「用哪个组件」推迟到了查表时，但「加载哪个组件」在 import 时就全量发生了——这是集中式注册表的固有代价。

---

## 5. 综合实践

### 5.1 任务说明

把 [u2-l1] 的 `MyDataPool`、[u3-l1] 的 `MyRewardFunction`、[u3-l3] 的 `MyMetric` 三件套统一用 `Registry.add` 注册，然后**绕开 YAML 文件**，用纯 Python 字典驱动一次完整训练（2 个 iter），证明「注册表 + dict 配置」这条代码路径与官方 YAML 路径完全等价。如果你之前没做前面几讲的实践也没关系——下面给出完整可用的示例实现。

### 5.2 完整脚本

在仓库根目录新建 `my_registry_experiment.py`，写入下面的**示例代码**（约 90 行，可直接运行）：

```python
"""注册三件套 -> 纯 dict 配置 -> OnPolicyTrainer 跑 2 个 iter。
（示例代码：不依赖任何 YAML 文件）"""
from typing import Any, Dict, List

import numpy as np

from rl4lms.data_pools.text_generation_pool import Sample, TextGenPool
from rl4lms.envs.text_generation.metric import BaseMetric
from rl4lms.envs.text_generation.registry import (
    DataPoolRegistry, MetricRegistry, RewardFunctionRegistry)
from rl4lms.envs.text_generation.reward import RewardFunction
from rl4lms.envs.text_generation.logging_utils import Tracker
from rl4lms.envs.text_generation.training_utils import OnPolicyTrainer


# ---------- ① 三件套组件（承接 u2-l1 / u3-l1 / u3-l3） ----------

class MyDataPool(TextGenPool):
    """凭空生成 n 条样本的迷你数据池，三个 split 由 prepare 的 split 参数区分。"""

    @classmethod
    def prepare(cls, split: str, prompt: str = "Generate a sequence: ",
                n_samples: int = 20):
        samples = [Sample(id=f"{split}_{ix}",
                          prompt_or_input_text=prompt,
                          references=[])
                   for ix in range(n_samples)]
        return cls(samples)


class MyRewardFunction(RewardFunction):
    """稀疏奖励：done 时按生成文本中数字字符占比打分。"""

    @classmethod
    def digit_ratio(cls, text: str) -> float:
        return sum(ch.isdigit() for ch in text) / max(len(text), 1)

    def __call__(self, prev_observation, action: int,
                 current_observation, done: bool,
                 meta_info: Dict[str, Any] = None) -> float:
        if done:
            return self.digit_ratio(current_observation.context_text)
        return 0.0


class MyMetric(BaseMetric):
    """生成长度的句子级分布 + 语料级均值。"""

    def compute(self, prompt_texts: List[str],
                generated_texts: List[str],
                reference_texts: List[List[str]],
                meta_infos: List[Dict[str, Any]] = None,
                model=None, split_name: str = None):
        lengths = [len(t.split()) for t in generated_texts]
        return {"custom/gen_length": (lengths, float(np.mean(lengths)))}


# ---------- ② 注册：必须先于 Trainer 构造 ----------
DataPoolRegistry.add("my_datapool", MyDataPool)
RewardFunctionRegistry.add("my_digit_ratio", MyRewardFunction)
MetricRegistry.add("my_metric", MyMetric)


# ---------- ③ 纯 Python dict 配置（与 YAML 等价） ----------
config = {
    "tokenizer": {"model_name": "gpt2"},   # 其余键走 build_tokenizer 默认值
    "reward_fn": {"id": "my_digit_ratio", "args": {}},
    "datapool": {"id": "my_datapool",
                 "args": {"prompt": "Generate numbers: "}},
    "env": {
        "n_envs": 2,
        "args": {
            "max_prompt_length": 5,
            "max_episode_length": 20,
            "terminate_on_eos": True,
            # context_start_token 不写即为 None（causal 模型的默认值）
        },
    },
    "alg": {
        "id": "ppo",
        "args": {"n_steps": 24, "batch_size": 12, "n_epochs": 1,
                 "learning_rate": 0.000001, "verbose": 1},
        "kl_div": {"coeff": 0.02},
        "policy": {
            "id": "causal_lm_actor_critic_policy",
            "args": {"model_name": "gpt2",
                     "apply_model_parallel": False,
                     "generation_kwargs": {
                         "do_sample": True,
                         "max_new_tokens": 20,  # 必须对齐 env 的 max_episode_length
                     }},
        },
    },
    "train_evaluation": {
        "eval_batch_size": 8,
        "n_iters": 2,
        "eval_every": 2,
        "save_every": 20,          # 2 个 iter 不会触发周期存档
        "metrics": [{"id": "my_metric", "args": {}}],
    },
}


def main():
    tracker = Tracker(
        base_path_to_store_results="my_results",   # 结果目录的根
        run_config=config,
        project_name="u6l2_practice",
        experiment_name="registry_demo",
    )                                            # 注意：不传 entity_name/wandb_log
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


if __name__ == "__main__":
    main()
```

### 5.3 配置对照说明

这个 dict 的每个键都与 YAML schema 一一对应，几处取舍都有出处：

- `n_steps: 24`、`n_envs: 2` → 一次迭代 24×2 = 48 个环境步，能被 `batch_size: 12` 整除（[u1-l3] 的整除纪律）；
- `max_new_tokens: 20` 与 `max_episode_length: 20` 对齐（[u1-l3] 的对齐纪律，源配置 [gpt2_ppo.yml:L44](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/task_configs/synthetic_generate_increasing_numbers/gpt2_ppo.yml#L44) 同款注释）；
- `kl_div.coeff` 显式给出（[u6-l1] 的唯一 fail-fast 必填键）；
- `eval_every` / `save_every` / `eval_batch_size` / `n_iters` 直接下标或参与取模，全部显式写出；
- `apply_model_parallel: False`——演示环境通常单卡或纯 CPU（[u4-l2] 的并行开关）。

### 5.4 操作步骤与预期结果

1. 运行 `python my_registry_experiment.py`。
2. 等待训练结束（首次会下载 gpt2 权重）。
3. 打开 `my_results/u6l2_practice/registry_demo/` 目录，逐个核验以下产物：

| 产物 | 写入者 | 本实验预期 |
| --- | --- | --- |
| `config.json` | Tracker 构造期（[rl4lms/envs/text_generation/logging_utils.py:L43-L45](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L43-L45)） | 就是你手写的 config dict（注意：装配后它会多出 `split`、`state_dict` 等被就地注入的键） |
| `log.txt` | Tracker | 装配与训练日志 |
| `rollout_info.jsonl` | `log_rollout_infos`（[rl4lms/envs/text_generation/logging_utils.py:L124-L128](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L124-L128)） | 2 行（一次迭代一轮 rollout，追加一行），含 `rollout_info/ep_rew` 等键 |
| `training_info.jsonl` | `log_training_infos` | 记录 `ppo/` 前缀的训练损失（[u5-l3]） |
| `epoch_0_val_split_predictions.json` 等 | `log_predictions`（[rl4lms/envs/text_generation/logging_utils.py:L67-L74](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L67-L74)） | 训练前（epoch 0）与训练后（epoch 1）对 val/test 各 split 的逐样本预测 |
| `val_split_metrics.jsonl` / `test_split_metrics.jsonl` | `log_metrics`（[rl4lms/envs/text_generation/logging_utils.py:L101-L111](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L101-L111)） | 记录中应出现你的指标键 `custom/gen_length` |

4. **关键验收点**：`config.json` 里 `reward_fn.id` 是 `my_digit_ratio`、`datapool.id` 是 `my_datapool`、metrics 里的 id 是 `my_metric`——三个都不在 `registry.py` 源文件里，却全程被同一套 build_* 工厂装配成功。这就证明了「注册表 + dict」与「源码注册 + YAML」两条路完全等价，YAML 只是配置的一种序列化格式。

**需要观察的现象**：训练能正常跑完 2 个 iter 且评估流程不报「未注册」错误；`ep_rew`（数字占比奖励）两轮之间未必可见上升（迭代太少），这属正常现象。

**预期结果**：以上产物清单与文件名均由源码静态可推；实际运行（含 wandb 未启用、gpt2 权重下载等）**待本地验证**。

## 6. 本讲小结

- **七个注册表 = 七张类属性字典**，全部定义在 `registry.py`：数据池（13 条，`prepare` 工厂式实例化）、奖励（19 条）、指标（21 条，均构造器式）、策略（4 条）、算法（4 条，均返回类本身）、包装函数（4 条）、后处理（1 条，返回函数本身）——合计 66 个条目，覆盖全部可插拔组件。
- **七张表是独立命名空间**：`increasing_numbers` 同时是奖励和指标、`ppo` 同时是算法类和包装函数；配置里同一个 id 查哪张表，取决于它写在哪个配置块里。
- **`build_alg` 是三表协作的枢纽**：`alg.id` 查 Algorithm 与 Wrapper 两表、`alg.policy.id` 查 Policy 表；策略类不实例化、交给 SB3 算法构造器；`kl_div.coeff` 是唯一 fail-fast 必填键。
- **两类报错风格**：数据池 / 奖励 / 指标 / 策略四表对未知 id 抛 KeyError；算法 / 包装 / 后处理三表包装成 NotImplementedError（消息里不含 id，需靠 traceback 上层定位）。
- **`Registry.add` 是运行时扩展的正门**，但有硬性时机纪律——必须先于 Trainer 构造（`_setup` 在 `__init__` 内同步完成全部查表）；同名覆盖不报警、`add` 写死原类名、无枚举接口，是它的三个已知粗糙处。
- **「YAML 驱动」的本质是「dict 驱动」**：综合实践用纯 Python dict + 三条 `add` 注册跑通了完整训练，与官方 YAML 路径完全等价。

## 7. 下一步学习建议

- **下一讲 [u6-l3]**：实验管理——Tracker 产出的全部工件（本讲反复出现的 `rollout_info.jsonl`、各 split 的 metrics/predictions 文件）与 warm start 三层 mixin 的断点续训机制，把「注册→装配→产物」的闭环补全。
- **之后推荐 [u6-l4]**：SupervisedTrainer 这条「不走注册表装配算法」的另一条训练路径，对照理解注册表覆盖的边界在哪里。
- **进入第 7 单元前的热身**：重读本讲的 4.3 契约表，然后带着它去读 [u7-l1]（从零接入新任务：DataPool + 奖励 + Metric 三件套的完整实战）与 [u7-l2]（把自定义算法注册进 Algorithm + Wrapper 两张表的闭环）——那两讲是本讲「标准姿势」的大规模应用。
- **源码再读一遍**：带着「谁查表、何时查、拿到什么」三问重读 [rl4lms/envs/text_generation/registry.py](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L1-L265)（265 行）与 [rl4lms/envs/text_generation/training_utils.py:L46-L123](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L46-L123)，你会发现整个框架的「可插拔」不过是这两个文件的几十行查表代码。
