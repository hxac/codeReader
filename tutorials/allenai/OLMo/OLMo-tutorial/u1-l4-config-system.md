# 配置系统：BaseConfig 与 OmegaConf

## 1. 本讲目标

学完本讲，你应该能够：

1. 说出 `BaseConfig` 的 `new` / `load` / `save` / `asdict` 四个核心方法各自做什么，并理解它们都建立在同一条「OmegaConf structured schema + merge + to_object」流水线上。
2. 理解为什么 YAML 里的 `model: 256` 能被安全地合进 `ModelConfig`、写错字段名或类型为什么会在加载时立刻报错。
3. 分清 YAML 中两种「动态值」机制：节点插值（如 `${run_name}`）与 resolver（如 `${path.glob:...}`、`${oc.env:...}`），并掌握 `path.glob`、`path.choose`、`path.last_checkpoint` 三个 OLMo 自定义 resolver 的用途。
4. 会用 `--setting=value` / `--setting.subsetting=value` 形式的命令行参数覆盖任意嵌套配置项，并知道 `clean_opt` 在中间做了什么清洗。

上一讲（u1-l3）你已经跑过 `scripts/train.py configs/tiny/OLMo-20M.yaml ...`，并且知道命令行参数经 `clean_opt` 清洗后以 dotlist 形式合并进 YAML。本讲就钻进这条流水线的源头：`olmo/config.py`。

## 2. 前置知识

### 2.1 为什么训练框架需要一套配置系统

OLMo 的核心主张是「全开源、可复现」（回顾 u1-l1）：一次预训练实验的完整描述，除了代码就是**配置文件**。所以配置系统必须做到三件事：

- **有默认值**：新手不用写几百行配置就能起步；
- **能被覆盖**：改一两个超参数不应该复制整份文件；
- **能被校验**：写错字段名（`n_layer` 少个 s）、填错类型（`d_model` 填了字符串）应该在启动瞬间报错，而不是训练到一半崩掉。

OLMo 用 **OmegaConf**（一个流行的 Python 配置库，作者 Omry Yadan）同时实现这三点。

### 2.2 本讲需要的几个基础概念

- **dataclass（数据类）**：Python 的 `@dataclass` 装饰器让你用一个类同时声明「字段名 + 类型 + 默认值」。OLMo 的所有配置类（`ModelConfig`、`TrainConfig` 等）都是 dataclass。它就是配置的 **schema（模式/骨架）**。
- **YAML**：一种用缩进表示嵌套的文本格式，`model:\n  d_model: 256` 表示 `model` 下面有个键 `d_model` 值为 `256`。
- **structured config（结构化配置）**：OmegaConf 的核心特性——把一个 dataclass 交给 `OmegaConf.structured()`，会得到一个「记得字段类型和默认值」的配置对象。之后往它里面合并任何数据，都会被逐字段校验。
- **dotlist（点列表）**：形如 `model.d_model=128` 的字符串，用点号表示嵌套路径，等价于往配置树的深处写一个值。`a.0.b=1` 这类路径中的整数还可以表示列表下标。
- **resolver（解析器）**：YAML 里 `${oc.env:FOO}` 这样的写法，在取值时会调用一个注册好的 Python 函数。
- **插值（interpolation）**：YAML 里 `${run_name}` 表示「引用同一份配置里 `run_name` 这个键的当前值」。

不需要先学 OmegaConf 的全部 API——本讲只用到上表列出的概念，其余边角在源码里遇到再解释。

## 3. 本讲源码地图

| 文件 | 作用 |
| --- | --- |
| [olmo/config.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py) | 本讲主角：`BaseConfig` 基类、全部配置 dataclass（`ModelConfig`、`TrainConfig` 等）、三个自定义 resolver 的注册 |
| [scripts/init_config.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/init_config.py) | 「从命令行生成一份训练配置文件」的小工具，本讲的实践对象 |
| [scripts/train.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py) | 训练入口，`TrainConfig.load` + dotlist 覆盖的真实调用方（u1-l3 已走读过整体流程） |
| [olmo/util.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py) | `clean_opt`（命令行参数清洗）、`is_url`、`find_latest_checkpoint`（resolver 的底层实现） |
| [olmo/exceptions.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/exceptions.py) | `OLMoConfigurationError`：所有配置错误的统一出口 |
| [configs/tiny/OLMo-20M.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml) | 20M 参数小模型的训练配置，插值机制的真实示例 |
| [configs/official-0724/OLMo-1B.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0724/OLMo-1B.yaml) | 官方 1B 配置，`path.choose` + `oc.env` 的实战用例 |
| [tests/config_test.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/config_test.py) | 配置系统的单元测试，本讲多个结论的「证据来源」 |
| [olmo/checkpoint.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py) | 保存 checkpoint 时把 config.yaml 一起写进 checkpoint 目录 |
| [olmo/model.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py) | `OLMo.from_checkpoint` 用 `key="model"` 从 checkpoint 的 config.yaml 里只取 model 段 |

## 4. 核心概念与源码讲解

本讲的三个最小模块：

- **4.1 BaseConfig**：所有配置类的基座，`new`/`load`/`save`/`asdict` 的统一实现；
- **4.2 OmegaConf resolver**：`path.glob`、`path.choose`、`path.last_checkpoint`，以及 `${...}` 插值；
- **4.3 配置加载**：命令行参数如何经 `clean_opt` → dotlist → merge 最终覆盖配置树。

### 4.1 BaseConfig：所有配置类的基座

#### 4.1.1 概念说明

打开 [olmo/config.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py) 你会发现它定义了 20 多个 dataclass：`ModelConfig`（模型结构）、`OptimizerConfig`（优化器）、`SchedulerConfig`（学习率调度）、`DataConfig`（数据）、`TrainConfig`（把前述全部组合起来的训练总配置）等等。它们的共同父类是 `BaseConfig`。

`BaseConfig` 解决的问题是：**配置类的「定义」和配置的「来源」是两件事**。定义由 dataclass 写死在代码里（字段、类型、默认值）；来源则五花八门——可以从零构造（全默认值）、可以从 YAML 文件加载、可以在任何来源之上再打命令行补丁。`BaseConfig` 把「来源 → 校验 → 合并 → 得到一个完整配置对象」的流水线写一次，所有子类免费复用。

一句话概括设计思想：

> **dataclass 是 schema（骨架），YAML 和命令行参数是补丁；先立骨架，再按优先级打补丁，补丁不合骨架就报错。**

合并的优先级（后者覆盖前者）：

\[ \text{最终配置} = \text{schema 默认值} \;\triangleleft\; \text{YAML 文件} \;\triangleleft\; \text{命令行 dotlist} \]

其中 \(\triangleleft\) 表示「右边覆盖左边」的 OmegaConf merge 操作。

#### 4.1.2 核心流程

`BaseConfig` 的两条构造路径可以概括为下面的伪代码（`new` 用于从零构造，`load` 用于从文件构造）：

```text
new(**kwargs):                        # kwargs 是「字段名 = 新值」
    schema = om.structured(cls)        # dataclass → 带类型信息的骨架（全默认值）
    conf   = om.merge(schema, kwargs) # 逐字段校验并覆盖
    return om.to_object(conf)          # DictConfig → dataclass 实例（此时求值所有 ${...}）

load(path, overrides, key=None, validate_paths=True):
    注册 resolver                       # path.glob / path.choose / path.last_checkpoint
    schema = om.structured(cls)
    raw  = om.load(path)               # 读 YAML
    raw  = raw[key]                    # 可选：只取某个顶层段
    raw  = update_legacy_settings(raw) # 旧配置迁移（向后兼容）
    conf = om.merge(schema, raw)       # 骨架 ← YAML（校验）
    conf = om.merge(conf, om.from_dotlist(overrides))  # ← 命令行（校验）
    return om.to_object(conf)          # 转成 dataclass 实例
```

三个关键时序值得记住：

1. **merge 是分层进行的**：先让 YAML 覆盖默认值，再让命令行覆盖 YAML。所以命令行的优先级最高。
2. **校验发生在 merge 时**：合并进来的数据如果与 schema 的字段名/类型不符，OmegaConf 立即抛出异常，被捕获后统一转成 `OLMoConfigurationError`。
3. **`${...}` 的求值发生在 `to_object` 时**：也就是说，resolver（如 `path.glob`）真正执行是在整条流水线的最后一步，此时所有补丁都已打完。

#### 4.1.3 源码精读

**（1）`new()`：从零构造。**

[olmo/config.py:L116-L125](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L116-L125) —— `new` 先注册 resolver、用 `om.structured(cls)` 把 dataclass 变成带类型信息的骨架，再把关键字参数合并进去，最后 `to_object` 转回 dataclass 实例；任何 OmegaConf 异常都被转成 `OLMoConfigurationError`：

```python
@classmethod
def new(cls: Type[C], **kwargs) -> C:
    cls._register_resolvers()
    conf = om.structured(cls)
    try:
        if kwargs:
            conf = om.merge(conf, kwargs)
        return cast(C, om.to_object(conf))
    except OmegaConfBaseException as e:
        raise OLMoConfigurationError(str(e))
```

注意 **kwargs 的语义是「字段名 = 新值」**：仓库测试 [tests/config_test.py:L49-L51](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/config_test.py#L49-L51) 正是这么用的——`TrainConfig.new(seed=2)` 断言 `config.seed == 2`。传一个 schema 里不存在的键名会被 structured 校验拒绝（这一点在 4.3 节还会派上用场）。

**（2）`load()`：从 YAML 文件构造。**

[olmo/config.py:L127-L148](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L127-L148) —— `load` 的完整流程：注册 resolver（带 `validate_paths` 开关）→ 立骨架 → 读 YAML → 可选取子键 → 迁移旧配置 → 与骨架 merge → 与 dotlist overrides merge → `to_object`：

```python
@classmethod
def load(cls, path, overrides=None, key=None, validate_paths=True) -> C:
    cls._register_resolvers(validate_paths=validate_paths)
    schema = om.structured(cls)
    try:
        raw = om.load(str(path))
        if key is not None:
            raw = raw[key]
        raw = cls.update_legacy_settings(raw)
        conf = om.merge(schema, raw)
        if overrides:
            conf = om.merge(conf, om.from_dotlist(overrides))
        return cast(C, om.to_object(conf))
    except OmegaConfBaseException as e:
        raise OLMoConfigurationError(str(e))
```

几个参数的真实用途都有仓库内的调用方佐证：

- `key="model"`：[olmo/model.py:L1751](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1751)（`OLMo.from_checkpoint` 内部）从 checkpoint 目录的完整 config.yaml 里**只取出 `model` 这一段**构造成 `ModelConfig`：`model_config = ModelConfig.load(config_path, key="model", validate_paths=False)`。
- `validate_paths=False`：[scripts/unshard.py:L29](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/unshard.py#L29) 加载 checkpoint 配置时关掉路径存在性校验——因为 `data.paths` 指向的 S3 训练数据在「合并分片」这个场景下既不需要、也不应该去触碰。
- `overrides=[...]`：dotlist 覆盖，等价测试在 [tests/config_test.py:L44-L46](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/config_test.py#L44-L46)：`TrainConfig.load(save_path, ["model.n_layers=2"])` 后断言 `loaded_train_config.model.n_layers == 2`。

**（3）`update_legacy_settings()`：向后兼容钩子。**

[olmo/config.py:L109-L114](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L109-L114) —— 基类里它是个什么都不做的空钩子，留给子类在**merge 之前**改写原始 YAML。子类确实用到了它：

- [olmo/config.py:L540-L551](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L540-L551)（`OptimizerConfig.update_legacy_settings`）把历史遗留的 `name: decoupled_lionw` 改写成 `lionw`，并顺手删掉该老优化器没有的 `eps` 字段；
- [olmo/config.py:L1350-L1365](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1350-L1365)（`TrainConfig.update_legacy_settings`）把旧式的 `activation_checkpointing: true/false` 翻译成新式的枚举值，再把 optimizer 段委托给上面那个方法。

这就是「2023 年的老配置文件今天还能加载」的原因：老写法在进 schema 之前先被翻译成新写法。

**（4）`save()` / `asdict()` / `update_with()`：三个小工具。**

[olmo/config.py:L150-L166](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L150-L166) —— `save` 把配置对象写回 YAML 文件；`asdict` 转成普通字典（可 `exclude` 掉若干键）；`update_with` 返回一个改了若干字段的深拷贝：

```python
def save(self, path: PathOrStr) -> None:
    om.save(config=self, f=str(path))

def asdict(self, exclude: Optional[Iterable[str]] = None) -> Dict[str, Any]:
    out = asdict(self)
    ...

def update_with(self, **kwargs):
    result = deepcopy(self)
    for key, value in kwargs.items():
        setattr(result, key, value)
    return result
```

它们的真实调用方：

- `save`：[olmo/checkpoint.py:L608](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L608) 在每次保存 checkpoint 时把 `config.yaml` 写进 checkpoint 目录——这就是为什么每个 OLMo checkpoint 里都躺着一份配置文件（第 6 单元讲 checkpoint 时会再遇到它）；[scripts/train.py:L99-L102](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L99-L102) 在训练前也把生效配置存到 `save_folder/config.yaml`。
- `asdict`：[hf_olmo/configuration_olmo.py:L20](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/hf_olmo/configuration_olmo.py#L20) 把 `ModelConfig` 摊平成字典喂给 HuggingFace 的 config（第 7 单元详讲）；[scripts/storage_cleaner.py:L1051](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/storage_cleaner.py#L1051) 用 `asdict(exclude=["wandb"])` 比较两份配置是否一致（比较时排除 wandb 段）。
- `update_with`：[scripts/ladder.py:L81-L84](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/ladder.py#L81-L84) 在一个基准 `ModelConfig` 上批量衍生出 300M/750M/1B/7B 一系列模型变体。

**（5）schema 校验到底校验什么？**

以 [olmo/config.py:L234-L247](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L234-L247) 的 `ModelConfig` 开头为例，字段自带类型和默认值（`d_model: int = 768`、`n_heads: int = 12`）：

```python
@dataclass
class ModelConfig(BaseConfig):
    d_model: int = 768
    n_heads: int = 12
```

由于骨架「记得」这些类型和字段名，merge 时 OmegaConf 会做两层检查（依据 OmegaConf 官方文档的 structured config 行为）：

- **类型检查与转换**：YAML 里写 `d_model: 256` 是 int，通过；写 `d_model: "oops"` 无法转成 int，抛 `ValidationError`；甚至 `"256"` 这种字符串会被自动转成 int 256。
- **未知字段拒绝**：合并进来的键必须是 schema 里已定义的字段——结构化节点不允许访问或设置未定义的字段。YAML 里写 `n_layer: 8`（拼错）不会被静默忽略，而是报错。

这两类异常都是 `OmegaConfBaseException` 的子类，在 `new`/`load` 里被捕获并转成 [olmo/exceptions.py:L17](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/exceptions.py#L17) 定义的 `OLMoConfigurationError`，错误信息里带着完整的配置路径（如 `full_key: model.d_model`），非常便于定位。

枚举字段同理：[olmo/config.py:L169-L185](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L169-L185) 定义了 `LayerNormType` 枚举，tiny 配置里直接写 `layer_norm_type: rms`（[configs/tiny/OLMo-20M.yaml:L23](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L23)），加载时自动转换成枚举成员；写了不存在的值（如 `rms2`）会在 merge 时报错。这些枚举都基于 [olmo/util.py:L52-L58](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L52-L58) 的 `StrEnum`（等价于 Python 3.11 的内置 `StrEnum`，为兼容旧版本自带实现），既是一个枚举又可以直接当字符串用。

#### 4.1.4 代码实践

**实践目标**：亲手验证「new → save → load」往返不丢信息，并观察 schema 校验拦下非法字段。

**操作步骤**：

1. 确认环境里已按 u1-l1 的方式安装了本项目（`pip install -e .[all]`）。
2. 写一个临时脚本（示例代码，保存为任意路径如 `/tmp/config_roundtrip.py`）：

```python
# 示例代码
from olmo import TrainConfig          # 导入方式与 scripts/init_config.py:L9 一致

cfg = TrainConfig.new(seed=42)        # 从零构造：全默认值 + seed 覆盖为 42
cfg.model.n_layers = 5                # 直接改字段（它就是个普通 dataclass 对象）
cfg.save("/tmp/my-roundtrip.yaml")   # 写出 YAML

cfg2 = TrainConfig.load("/tmp/my-roundtrip.yaml")  # 再从文件加载
print("seed =", cfg2.seed, "| n_layers =", cfg2.model.n_layers)
print("d_model 默认值 =", cfg2.model.d_model)

cfg3 = TrainConfig.load("/tmp/my-roundtrip.yaml", ["model.n_layers=2"])  # dotlist 覆盖
print("覆盖后 n_layers =", cfg3.model.n_layers)
```

3. 运行 `python /tmp/config_roundtrip.py`。
4. 打开 `/tmp/my-roundtrip.yaml`，对照 [olmo/config.py:L947-L976](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L947-L976) 里 `TrainConfig` 的字段名看一遍结构。
5. 把脚本最后一行换成 `TrainConfig.load("/tmp/my-roundtrip.yaml", ["model.n_layer=2"])`（故意拼错字段名）再运行一次。

**需要观察的现象**：

- 步骤 3 打印 `seed = 42`、`n_layers = 5`，且 `d_model` 等未改字段仍是默认值（768）；
- 步骤 4 中 YAML 顶层键与 `TrainConfig` 字段一一对应，`model:` 段与 `ModelConfig` 字段一一对应；
- 步骤 5 抛出 `OLMoConfigurationError`，报错信息里包含非法键的完整路径。

**预期结果**：往返加载的配置与原对象等值（仓库测试 [tests/config_test.py:L34-L46](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/config_test.py#L34-L46) 的 `test_save_and_load` 断言的就是这个行为）；拼错字段名会报错而不是被静默忽略。具体打印格式（如枚举的 repr 形式）**待本地验证**。

#### 4.1.5 小练习与答案

**练习 1**：`TrainConfig.new()` 和 `TrainConfig.load(path)` 有什么异同？

**答案**：相同点——两者都先 `om.structured(cls)` 立骨架、都做 schema 校验、最后都 `om.to_object` 转成 dataclass 实例。不同点——`new` 不读文件，全部字段取默认值，只接受「字段名=值」形式的关键字参数；`load` 以 YAML 文件为主体（先经 `update_legacy_settings` 迁移旧写法再 merge），并额外支持 dotlist `overrides` 与 `key`（只取某个顶层段）。

**练习 2**：为什么 YAML 里写 `model: {d_model: "abc"}` 会在启动时报错，而不是等到训练时才出问题？

**答案**：`load` 在 `om.merge(schema, raw)` 这一步就进行了类型校验。骨架 `ModelConfig.d_model` 的类型注解是 `int`，`"abc"` 无法转换成 int，OmegaConf 抛出 `ValidationError`，被 `BaseConfig.load` 捕获转成 `OLMoConfigurationError`。校验发生在配置加载时，而不是使用该值的模型构建时。

**练习 3**：为什么每个 OLMo checkpoint 目录里都有一份 `config.yaml`？它是谁写的？

**答案**：checkpointer 在保存 checkpoint 时调用 `self.cfg.save(config_path)`（[olmo/checkpoint.py:L608](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L608)）把训练时的完整 `TrainConfig` 序列化进 checkpoint。这样恢复模型时只需这一个目录就能同时知道结构和权重（`OLMo.from_checkpoint` 用 `ModelConfig.load(config_path, key="model")` 取回模型结构，[olmo/model.py:L1751](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1751)），这正是全开源可复现理念在工程上的落点。

### 4.2 OmegaConf resolver：让 YAML 里的路径「活」起来

#### 4.2.1 概念说明

YAML 是静态文本，但训练配置里有两类天然「动态」的值：

1. **引用配置内部其他键**——tiny 配置里 `save_folder: workspace/${run_name}`，改一处 `run_name`，所有引用它的地方跟着变；
2. **运行时才能确定的值**——「某个目录下最新的 checkpoint 是哪个」「一组文件里哪些真实存在」「环境变量里的集群路径」。

OmegaConf 用统一的 `${...}` 语法支持这两类需求，但机制不同，务必分清：

| 写法 | 机制 | 求值者 | 例子 |
| --- | --- | --- | --- |
| `${run_name}` | **节点插值**：引用同一配置树里的另一个键 | OmegaConf 内核 | `save_folder: workspace/${run_name}` |
| `${oc.env:FOO,default}` | **resolver**：调用注册的 Python 函数，`oc.env` 是 OmegaConf 内置的读环境变量 resolver | 内置函数 | 读取集群环境变量 |
| `${path.glob:...}` 等 | **resolver**：OLMo 自己注册的三个函数 | OLMo 注册 | 见下文 |

OLMo 在 `BaseConfig._register_resolvers` 里注册了三个 resolver：

- **`path.glob`**：把一个或多个通配符模式展开成**实际存在的文件列表**（数据分片常见写法，如把 `data/part-*.npy` 一次性列进来）；没有匹配项时报 `FileNotFoundError`；
- **`path.choose`**：从多个候选路径里**选第一个真实存在的**（或 URL），典型场景是「本地缓存目录存在就用本地的，否则用集群上的」；
- **`path.last_checkpoint`**：在目录里**找最新的 checkpoint** 并返回其路径，专为断点续训设计——你不用记住上次训练到第几步。

#### 4.2.2 核心流程

resolver 的生命周期：

```text
注册（load/new 开始时） → 写在 YAML 里（此时不求值）
    → merge（仍然不求值，${...} 原样搬运）
    → to_object（此时才真正执行函数，把 ${...} 替换为具体结果）
```

两个容易踩坑的点：

1. **求值是惰性的**：`path.glob` 里的相对模式是相对「**运行时的当前工作目录**」求值的，不是相对 YAML 文件所在目录。仓库测试 [tests/config_test.py:L18-L23](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/config_test.py#L18-L23) 里 `paths: ${path.glob:*.md}` 就依赖于从仓库根目录运行 pytest 才能匹配到 README 等文件。
2. **`validate_paths` 开关会改变失败行为**：`validate_paths=True`（默认）时，glob 无匹配、choose 无人命中、找不到 checkpoint 都会抛 `FileNotFoundError`；`validate_paths=False` 时则安静地返回空列表/空串，用于「只想读配置、不关心数据路径是否存在」的场景（如 unshard）。

#### 4.2.3 源码精读

**（1）三个 resolver 的实现与注册。**

[olmo/config.py:L68-L107](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L68-L107) —— `_register_resolvers` 定义并注册三个函数。先看 `path.glob` 与注册动作：

```python
@classmethod
def _register_resolvers(cls, validate_paths: bool = True):
    def path_glob(*paths) -> List[str]:
        out = []
        for path in paths:
            matches = sorted(glob(path))
            if not matches and validate_paths:
                raise FileNotFoundError(f"{path} does not match any files or dirs")
            out.extend(matches)
        return out
    ...
    om.register_new_resolver("path.glob", path_glob, replace=True)
    om.register_new_resolver("path.choose", path_choose, replace=True)
    om.register_new_resolver("path.last_checkpoint", path_last_checkpoint, replace=True)
```

`path.glob` 接受**多个逗号分隔的模式**，逐一展开、排序、拼接。注意 `register_new_resolver(..., replace=True)`——`load`/`new` 每次被调用都会重新注册一遍，`replace=True` 保证重复注册不报错。

`path.choose`（[olmo/config.py:L81-L90](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L81-L90)）逐个检查候选，`is_url(path) or Path(path).exists()` 即命中——**URL 直接视为可用**（远端路径不做本地存在性检查），全部落空时按 `validate_paths` 决定报错还是返回空串。

`path.last_checkpoint`（[olmo/config.py:L93-L103](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L93-L103)）把工作交给 [olmo/util.py:L393](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L393) 的 `find_latest_checkpoint`，找到返回路径字符串，找不到按 `validate_paths` 报错或返回空串。

**（2）`path.last_checkpoint` 与断点续训。**

[olmo/config.py:L1087-L1101](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1087-L1101) —— `TrainConfig.load_path` 字段的文档字符串就自带官方用法示例：恢复训练时不必记住具体步数目录，写

```bash
--load_path='${path.last_checkpoint:s3://ai2-llm/checkpoints/7b/v1_5-mix-run-001}'
```

加载时这个 `${...}` 会被解析成该目录下最新的 checkpoint 路径。`find_latest_checkpoint` 本身同时支持本地目录和 `gs://`、`s3://` 等远端 scheme（见 [olmo/util.py:L393-L405](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L393-L405) 的分支）。第 6 单元讲断点续训时会反复用到它。

**（3）插值与 resolver 的实战：tiny 配置与官方 1B 配置。**

[configs/tiny/OLMo-20M.yaml:L1-L7](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L1-L7) —— 第一处节点插值：`run_name` 只定义一次（第 1 行），wandb 段引用它：

```yaml
run_name: OLMo-20M
...
wandb:
  name: ${run_name}
  project: olmo-tiny
```

同一个 `${run_name}` 还出现在 [configs/tiny/OLMo-20M.yaml:L69-L70](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L69-L70)（`save_folder: workspace/${run_name}`、`remote_save_folder: s3://.../${run_name}`）和 [configs/tiny/OLMo-20M.yaml:L97](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L97)（`device_eval_batch_size: ${device_train_microbatch_size}`——评估批大小自动跟随训练微批次大小，改一处即可）。

[configs/official-0724/OLMo-1B.yaml:L58](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0724/OLMo-1B.yaml#L58) —— 官方 1B 配置里则是「resolver + 插值 + 环境变量默认值」的组合拳，一行顶五行业务逻辑：

```yaml
save_folder: ${path.choose:${oc.env:SCRATCH_DIR,no_exist}/checkpoints,/results}/${oc.env:SLURM_JOB_ID,${run_name}}
```

拆开读：先用内置 `oc.env` 读环境变量 `SCRATCH_DIR`（缺省值 `no_exist`），与 `/checkpoints` 拼出第一个候选；`path.choose` 在「该候选」与 `/results` 之间选真实存在的那个；再拼上环境变量 `SLURM_JOB_ID`（没设置就退回 `${run_name}` 插值）。这就是「本地调试与集群训练共用同一份配置」的秘诀。

#### 4.2.4 代码实践

**实践目标**：亲手复现仓库测试 `test_resolvers`，观察 `${...}` 在加载时被替换成什么。

**操作步骤**：

1. 创建 `/tmp/resolver-demo.yaml`（示例配置）：

```yaml
paths: ${path.glob:/tmp/resolver-demo/*.md}
env_var: ${oc.env:USER,anonymous}
```

2. 准备两个匹配文件：`mkdir -p /tmp/resolver-demo && touch /tmp/resolver-demo/a.md /tmp/resolver-demo/b.md`
3. 运行下面的 Python（示例代码，与仓库测试 [tests/config_test.py:L12-L23](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/config_test.py#L12-L23) 的 `FakeConfig` 完全同构）：

```python
from dataclasses import dataclass
from typing import List
from olmo.config import BaseConfig

@dataclass
class DemoConfig(BaseConfig):
    paths: List[str]
    env_var: str

cfg = DemoConfig.load("/tmp/resolver-demo.yaml")
print("paths =", cfg.paths)
print("env_var =", cfg.env_var)
```

4. 把 YAML 第一行改成 `paths: ${path.glob:/tmp/resolver-demo/*.xyz}`（无匹配）再运行一次。
5. 把目录里的 `b.md` 改名为 `0-b.md`，观察列表顺序。

**需要观察的现象**：

- 步骤 3：`paths` 是 `['/tmp/resolver-demo/a.md', '/tmp/resolver-demo/b.md']` 这样的**具体文件列表**（不再是 `${...}` 字符串）；`env_var` 是你的用户名（或 `anonymous`）；
- 步骤 4：抛出 `FileNotFoundError`（消息形如 `... does not match any files or dirs`）；
- 步骤 5：`sorted` 保证列表有序（`0-b.md` 排在 `a.md` 前面）。

**预期结果**：`${...}` 在 `to_object` 阶段被替换为具体值；无匹配时按 `validate_paths=True` 报错；glob 结果有序。这正是 [tests/config_test.py:L18-L23](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/config_test.py#L18-L23) 测试覆盖的行为，具体打印内容**待本地验证**。

#### 4.2.5 小练习与答案

**练习 1**：`${run_name}` 和 `${path.glob:*.md}` 都长着 `${}` 的面孔，本质区别是什么？

**答案**：`${run_name}` 是**节点插值**，引用同一配置树里 `run_name` 键的值，由 OmegaConf 内核直接解析；`${path.glob:*.md}` 是 **resolver 调用**，冒号后面的内容作为参数传给 OLMo 通过 `om.register_new_resolver("path.glob", ...)` 注册的 Python 函数，函数返回值替换整个 `${...}`。前者只能引用配置内的值，后者可以执行任意逻辑（访问文件系统、环境变量等）。

**练习 2**：`path.choose` 为什么要用 `is_url(path)` 来判断，而不是统一 `Path(path).exists()`？

**答案**：因为候选里可能是 `s3://...` 这类 URL（见 [olmo/config.py:L81-L90](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L81-L90) 的实现）。`Path("s3://x").exists()` 对本地文件系统语义是错的（永远不算「存在」），而远端对象是否存在既无法廉价检查、也不该在加载配置时逐个访问。所以策略是：URL 直接视为可用并返回，本地路径才做存在性检查。

**练习 3**：`scripts/unshard.py` 加载 checkpoint 配置时为什么传 `validate_paths=False`？

**答案**：unshard 的任务是合并分片权重，只需要配置里的**模型结构信息**；而配置里 `data.paths` 指向的训练数据可能在远端 S3、甚至已被清理，与合并任务无关。传 `validate_paths=False`（[scripts/unshard.py:L29](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/unshard.py#L29)）让 resolver 放弃路径存在性校验，安静返回空值，避免合并权重这种本地操作被无关的路径问题卡死。

### 4.3 配置加载与命令行覆盖：从 argv 到 TrainConfig

#### 4.3.1 概念说明

回顾 u1-l3：`python scripts/train.py configs/tiny/OLMo-20M.yaml --dry_run=true --save_overwrite=true` 的第二个及之后的参数，会被 entry point 转成配置覆盖。本讲拆开这条链路的每一环。

命令行覆盖的本质是 **dotlist**：`--model.d_model=128` 经过清洗变成 `model.d_model=128`，再由 `om.from_dotlist` 解析成嵌套字典 `{"model": {"d_model": 128}}`，最后 merge 进配置树。它支持任意深度的路径，所以**改任何嵌套字段都不需要碰 YAML 文件**——这正是 u1-l3 讲过的 `--dry_run` 类 flag 的底层支撑。

这条链路上还有一个容易忽视的角色：`clean_opt`。命令行世界的习惯（`--dry-run`、`--save_overwrite` 等价 flag）与 OmegaConf dotlist 世界的要求（`dry_run=True`、`save_overwrite=...`）之间有三处差异需要清洗。

最后要认识一个「读源码侦探」案例：仓库里**第二个**配置加载入口 `scripts/init_config.py`，它走的路径与训练入口不同，行为也值得用本讲学到的知识分析一遍。

#### 4.3.2 核心流程

训练入口的完整管道：

```text
sys.argv[2:]
    → clean_opt（逐个清洗：见下）
    → TrainConfig.load(yaml_path, overrides=清洗后的列表)
        → om.from_dotlist(overrides)          # "a.b=1" → {"a": {"b": 1}}
        → merge(conf, dotlist_conf)           # 校验后覆盖
        → to_object                           # dataclass 实例
    → 训练入口继续手工微调 cfg（如 MPS 设备适配）
```

`clean_opt` 的三步清洗规则（对应 [olmo/util.py:L214-L219](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L214-L219)）：

1. 没有 `=` 的参数补上 `=True`（`--dry_run` → `dry_run=True`，布尔 flag 写法）；
2. 去掉开头的横杠（`--model.d_model=128` → `model.d_model=128`）；
3. 键里的连字符换成下划线（`--load-path=...` → `load_path=...`）。

因此 `--dry_run`、`--dry-run`、`--dry_run=true` 三种写法最终等价。

#### 4.3.3 源码精读

**（1）训练入口：`load` + `clean_opt`。**

[scripts/train.py:L426-L429](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L426-L429) —— `__main__` 中把第一个参数当 YAML 路径，其余全部清洗成 dotlist 交给 `TrainConfig.load`：

```python
cfg = TrainConfig.load(yaml_path, [clean_opt(s) for s in args_list])
if torch.backends.mps.is_available():
    log.info("Device is MPS. Updating config...")
    cfg.model.init_device = "mps"
```

注意加载完成后 `cfg` 就是一个普通的 dataclass 对象，入口脚本可以**直接改属性**（如上面把 `init_device` 换成 `"mps"`）——这是「配置 = 可编程对象」的体现。`clean_opt` 的实现在 [olmo/util.py:L214-L219](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L214-L219)：

```python
def clean_opt(arg: str) -> str:
    if "=" not in arg:
        arg = f"{arg}=True"
    name, val = arg.split("=", 1)
    name = name.strip("-").replace("-", "_")
    return f"{name}={val}"
```

**（2）生成配置文件的小工具：`init_config.py`。**

[scripts/init_config.py:L16-L21](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/init_config.py#L16-L21) —— `main` 从零构造一份配置并保存到指定路径：

```python
def main(save_path: Path, args_list: List[str]) -> None:
    cfg = TrainConfig.new(overrides=args_list)
    log.info("Configuration:")
    log.info(cfg)
    cfg.save(save_path)
    log.info(f"Config saved to {save_path}")
```

[scripts/init_config.py:L24-L32](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/init_config.py#L24-L32) —— `__main__` 部分做环境初始化、解析 `argv`，并把每个参数经 `clean_opt` 清洗后传入 `main`：

```python
if __name__ == "__main__":
    prepare_cli_environment()
    try:
        save_path, args_list = sys.argv[1], sys.argv[2:]
    except IndexError:
        raise OLMoCliError(f"Usage: {sys.argv[0]} [SAVE_PATH] [OPTIONS]")
    main(Path(save_path), [clean_opt(s) for s in args_list])
```

**（3）源码侦探：`new(overrides=...)` 的语义疑点。**

把上面两段代码和 4.1 节的 `new()` 实现对照，会发现一个值得推敲的细节：`TrainConfig.new(overrides=args_list)` 里的 `overrides` 是 `new(cls, **kwargs)` 的**关键字参数**，于是 `kwargs = {"overrides": ["model.d_model=128", ...]}`。而 `new()` 对 kwargs 的处理是 `om.merge(conf, kwargs)`——按「字段名 = 新值」合并进 schema。检查 [olmo/config.py:L947-L1365](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L947-L1365) 的 `TrainConfig` 字段清单，**并不存在名为 `overrides` 的字段**。据此推断：

- `--model.d_model=128` 不会以「覆盖 `model.d_model`」的 dotlist 语义生效——`new()` 根本没有 dotlist 处理逻辑（那是 `load()` 的 `overrides` 参数的职责）；
- 合并一个 schema 之外的键 `overrides`，按 structured 校验规则（见 4.1.3 第（5）点：结构化节点拒绝未定义字段）应当触发 OmegaConf 异常，进而被 `new()` 转成 `OLMoConfigurationError`。

也就是说，这个小工具把「dotlist 覆盖」误当成了「字段覆盖」。这一分析完全基于当前 HEAD 的源码与 OmegaConf 的 structured config 文档行为；**具体运行结果待本地验证**（见下面实践任务的观察要求）。无论实际结果是报错还是别的情况，`new(**kwargs)` 都不是实现 dotlist 覆盖的正确接口——训练入口 [scripts/train.py:L426](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L426) 的 `TrainConfig.load(path, overrides)` 才是仓库测试（[tests/config_test.py:L44](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/config_test.py#L44)）验证过的标准机制。

> 给读者的提示：这正是一次「用本讲知识审读源码」的机会。配置系统的三层校验（字段名、类型、合并规则）足够严格，所以即便真有此类不一致，也会在启动的一瞬间以明确的异常暴露，而不是悄悄生成错误配置。

#### 4.3.4 代码实践

**实践目标**：完成本讲规格指定的任务——生成一份只改两个模型参数、其余取默认值的配置文件，并用 `TrainConfig.load` 加载验证「覆盖生效 + 默认值保留」；顺带用实践检验 4.3.3 第（3）点的源码分析。

**操作步骤**：

1. **运行指定命令**（在仓库根目录）：

```bash
python scripts/init_config.py /tmp/my-config.yaml --model.d_model=128 --model.n_layers=2
```

2. **如实记录结果**，分两种情况：
   - 若命令**报错**（预期是 `OLMoConfigurationError`，提示 `overrides` 不是合法配置键）：对照 4.1.3 的 merge 校验逻辑，用自己的话解释报错原因，然后进入步骤 3 的替代方案；
   - 若命令**成功**生成了 `/tmp/my-config.yaml`：打开文件，检查 `model.d_model` 是否真的等于 128、`model.n_layers` 是否等于 2。若没变，结合 4.3.3 第（3）点解释原因。
3. **替代方案（仓库测试验证过的标准路径）**——无论步骤 2 结果如何，用下面几行 Python（示例代码）完成任务目标：

```python
from olmo import TrainConfig

cfg = TrainConfig.new()                          # 全部字段取默认值
cfg.save("/tmp/my-config.yaml")                  # 先落一份默认配置到文件
cfg = TrainConfig.load(                          # 再从文件加载，并施加 dotlist 覆盖
    "/tmp/my-config.yaml",
    ["model.d_model=128", "model.n_layers=2"],
)
print(cfg.model)                                 # 打印 model 字段检查覆盖效果
```

4. 运行后对照 [olmo/config.py:L242-L265](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L242-L265) 检查打印出的 `ModelConfig`：`d_model` 应为 128、`n_layers` 应为 2，其余字段（如 `n_heads=12`、`mlp_ratio=4`、`activation_type` 为 `swiglu`）应保持 dataclass 默认值。
5. 再试一个深层覆盖：把第 3 步的 overrides 换成 `["optimizer.learning_rate=1e-5", "scheduler.t_warmup=200"]`，观察嵌套段同样可以一行覆盖。

**需要观察的现象**：

- 步骤 1 的真实输出（成功/失败及报错原文）——**待本地验证**；
- 步骤 3 中打印的 `model` 段：两个指定字段变为新值，其余保持默认；
- 步骤 5 中 `optimizer`、`scheduler` 嵌套字段同样被精准覆盖，且其他段不受影响。

**预期结果**：通过 `TrainConfig.load(path, dotlist)` 这条经过 [tests/config_test.py:L44-L46](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/config_test.py#L44-L46) 验证的路径，「覆盖生效且其余字段取默认值」这一目标可以稳定达成；`init_config.py` 路径的实际行为待你本地运行确认。

#### 4.3.5 小练习与答案

**练习 1**：`--dry_run`、`--dry-run=true`、`--model.d_model=128` 各会被 `clean_opt` 清洗成什么？

**答案**：分别变成 `dry_run=True`、`dry_run=true`、`model.d_model=128`。规则（[olmo/util.py:L214-L219](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L214-L219)）：无 `=` 则补 `=True`；去掉键开头横杠；键内连字符换下划线（所以 `--dry-run` 与 `--dry_run` 等价）。随后 `om.from_dotlist` 再按 YAML 语法解析值（`True`/`true` 都是真值，`128` 是整数）。

**练习 2**：加载 configs/tiny/OLMo-20M.yaml 时，`save_folder` 的最终值是什么？写出求值过程。

**答案**：YAML 第 69 行是 `save_folder: workspace/${run_name}`，第 1 行 `run_name: OLMo-20M`。节点插值在 `to_object` 阶段求值，把 `${run_name}` 替换为 `OLMo-20M`，最终 `cfg.save_folder == "workspace/OLMo-20M"`。同一机制还作用于 `wandb.name`、`remote_save_folder`、`device_eval_batch_size`（后者引用第 82 行的 `device_train_microbatch_size: 16`）。

**练习 3**：一份 2023 年的老配置写着 `optimizer: {name: decoupled_lionw}`，今天用它调用 `TrainConfig.load` 会发生什么？

**答案**：能正常加载。`load` 在 merge 之前先调用 `update_legacy_settings`（[olmo/config.py:L142](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L142)），其中 optimizer 段经由 [olmo/config.py:L540-L551](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L540-L551) 被改写：`name` 从 `decoupled_lionw` 翻译成 `lionw`，并删除老优化器没有的 `eps` 字段，然后才与 schema 合并。这就是配置系统向后兼容的关键设计——迁移逻辑集中在 schema 侧，而不是要求用户改文件。

## 5. 综合实践

**任务：给「自己的实验」造一份可复现配置，并让三个模块的知识各就位。**

背景：假设你要跑一个只训练 100 步的小模型实验，希望配置文件能完整描述这次实验（可复现），且不想手写几百行 YAML。

**步骤**：

1. **从 schema 生成底稿**（4.1 模块）：用 4.3.4 步骤 3 的代码生成 `/tmp/my-config.yaml`（全默认 `TrainConfig`）。打开它，数一数顶层键（`run_name`、`model`、`optimizer`、`scheduler`、`data`、`evaluators`……），与 [olmo/config.py:L947-L1365](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L947-L1365) 的 `TrainConfig` 字段一一对照，确认「YAML 键 = dataclass 字段名」。
2. **dotlist 定制**（4.3 模块）：仿照 `scripts/train.py` 的方式加载并覆盖——

```python
# 示例代码
from olmo import TrainConfig

cfg = TrainConfig.load(
    "/tmp/my-config.yaml",
    [
        "run_name=my-first-exp",
        "model.d_model=128",
        "model.n_layers=2",
        "max_duration=100",
        "save_folder=/tmp/my-first-exp",   # 去掉 tiny 配置里的 workspace/ 相对路径
    ],
)
cfg.save("/tmp/my-first-exp.yaml")
```

3. **加一个插值与一个 resolver**（4.2 模块）：用文本编辑器打开 `/tmp/my-first-exp.yaml`，确认顶层 `run_name` 为 `my-first-exp` 后，把 `save_folder` 的值改成 `/tmp/${run_name}`——一个节点插值；再在 `data` 段的 `paths` 位置手写一行试试 resolver（示例配置，注意目标目录要先真实存在）：

```yaml
data:
  paths: ${path.glob:/tmp/demo-data/*.npy}
```

（先用 `mkdir -p /tmp/demo-data && touch /tmp/demo-data/part-0.npy` 造出匹配文件。）保存后用 `TrainConfig.load("/tmp/my-first-exp.yaml")` 加载，打印 `cfg.data.paths` 与 `cfg.save_folder`。
4. **对照官方配置**：打开 [configs/official-0724/OLMo-1B.yaml:L58](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0724/OLMo-1B.yaml#L58)，用 4.2.3 的拆解方法向自己复述这行 `save_folder` 的求值顺序。
5. **诚实记录**：把你在 4.3.4 步骤 1 里运行 `init_config.py` 的真实输出记下来（无论成败），并写两三句话解释现象。若它报错，这就是「structured schema 拒绝未知键」的活案例；若它成功但覆盖未生效，就说明 `new(**kwargs)` 与 `load(overrides=[...])` 语义不同。

**需要观察的现象与预期结果**：

- 步骤 2：保存的 `/tmp/my-first-exp.yaml` 中被覆盖的 5 个键是新值，其余键仍是默认值；
- 步骤 3：加载后 `cfg.data.paths` 是展开后的具体文件列表（如 `['/tmp/demo-data/part-0.npy']`），`cfg.save_folder` 是插值解析后的具体字符串 `/tmp/my-first-exp`；
- 全程不需要任何 GPU 或 S3 访问，纯 CPU 即可完成。

（各项具体打印格式**待本地验证**；若某个 resolver 因路径不存在报错，请先核对 `mkdir`/`touch` 是否执行成功。）

## 6. 本讲小结

- **dataclass 即 schema**：`BaseConfig` 的 `new`/`load` 都先 `om.structured(cls)` 立骨架，任何来源（YAML、命令行、关键字参数）都以「merge 进骨架」的方式生效，字段名与类型错误在加载瞬间被拦下并转成 `OLMoConfigurationError`。
- **合并优先级**：schema 默认值 < YAML 文件 < 命令行 dotlist；`load(path, overrides)` 与 `train.py` 中 `TrainConfig.load(yaml_path, [clean_opt(s) for s in args_list])` 是这条规则的完整实现。
- **两种 `${...}`**：节点插值（`${run_name}`，引用配置内其他键）与 resolver（`${path.glob:...}`、`${oc.env:...}`，调用注册函数）；它们都在 `to_object` 阶段才求值，`path.glob` 的相对模式基于运行时工作目录。
- **三个 OLMo resolver 各司其职**：`path.glob` 展开文件通配符、`path.choose` 多候选择一（URL 直接放行）、`path.last_checkpoint` 找最新断点（断点续训的基石）；`validate_paths=False` 用于「只想读配置」的场景（如 unshard）。
- **向后兼容靠钩子**：`update_legacy_settings` 在 merge 前把老配置翻译成新 schema 的写法（`decoupled_lionw`→`lionw`、布尔型 `activation_checkpointing`→枚举），老文件无需修改。
- **配置是活对象**：加载完成后 `cfg` 就是普通 dataclass 实例，入口脚本可继续改属性（如 MPS 适配）；`save` 让它随 checkpoint 落盘，`key="model"` 又能从全量配置中只取回模型段——「配置随 checkpoint 走」贯穿了训练与恢复两个方向。

## 7. 下一步学习建议

- **下一讲（u1-l5）**：`TrainConfig` 全字段导览。本讲只零星用到 `dry_run`、`model`、`load_path`、`max_duration` 几个字段，下一讲会系统过一遍每个子配置段流向哪个组件，并对照官方 OLMo2-1B/7B 配置看大规模训练的工程选项（fsdp、activation_checkpointing、save_interval_unsharded 等）。
- **回头看 u1-l3**：现在你已能完整解释 `python scripts/train.py configs/tiny/OLMo-20M.yaml --dry_run=true` 里每个参数的命运，建议带着本讲知识重读一遍 [scripts/train.py:L426-L429](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L426-L429) 之后的设备适配代码。
- **往后衔接**：第 2 单元讲数据流水线时，`data.paths` 里的 `.npy` 路径如何被 `MemMapDataset` 消费；第 6 单元讲检查点时，`path.last_checkpoint`、`try_load_latest_save` 与 checkpoint 目录里那份 `config.yaml` 会重新登场。
- **想深入 OmegaConf 本身**：可以阅读其官方文档的 Structured Configs 与 Resolvers 章节——OLMo 只用了它的一小部分能力（structured、merge、from_dotlist、register_new_resolver、save/load）。
