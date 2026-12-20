# 仓库结构与代码地图

> 前置讲义:[u1-l1 项目概览](u1-l1-project-overview.md)、[u1-l2 安装与首次运行](u1-l2-install-and-first-run.md)

## 1. 本讲目标

学完本讲,你应该能够:

1. **画出 scispaCy 仓库的目录树**,并对每个顶层目录和根文件说出一句话职责。
2. **把 `scispacy/` 包里的 20 个 `.py` 模块与一句话职责对应起来**,并理解它们按「预处理 → 规则抽取 → 实体链接 → 数据与训练 → 基础设施」五层组织的方式。
3. **用检索工具找出全部 4 个管线组件注册点**(`@Language.factory` / `@Language.component`),填出「组件名—装饰器—所在文件」对照表,并解释为什么 `import scispacy` 本身不足以让 `add_pipe` 找到组件。
4. **看懂 `scripts/` 与 `evaluation/` 里的命令行工具**,特别是 `smoke_test.py` 如何用一条脚本串联验证全部 8 个模型和 3 类组件。
5. **读懂 `project.yml` 训练工程的 `vars/commands/workflows` 三段式结构**,理解 `deps/outputs` 构成的增量构建依赖图。
6. **看懂 `tests/` 的两层测试组织**(`tests/` 单元测试 vs `tests/custom_tests/` 组件行为测试),以及 `conftest.py` 里 `LOADED_SPACY_MODELS` 避免重复加载模型的缓存设计。

一句话:本讲是「地图课」——不深入任何算法,而是建立**「遇到问题去哪个文件看」**的索引能力,为 u2~u6 的模块深潜做准备。

## 2. 前置知识

### 2.1 承接前两讲的认知

- u1-l1 告诉我们:scispaCy 是构建在 spaCy 之上的生物医学扩展包,提供**定制分词/断句规则、附加组件、8 个预训练模型**;组件结果写在扩展属性上(`doc._.abbreviations`、`span._.kb_ents`、`doc._.hearst_patterns`)。
- u1-l2 告诉我们:scispaCy 是**库与模型两个产品**,`pyproject.toml` 是「发布合同」,`requirements.in` 与 `Dockerfile` 构成官方开发环境;库版本(`scispacy/version.py`,当前 `0.6.2`)与模型 wheel 批次(README 仍指向 `v0.5.4`)**不必同步**。

### 2.2 本讲的新概念

| 术语 | 通俗解释 |
|:--|:--|
| 包(package)与模块(module) | 一个 Python「包」是一个含 `__init__.py` 的目录;目录下每个 `.py` 文件是一个「模块」。`scispacy/` 是包,`scispacy/abbreviation.py` 是模块。 |
| import 的副作用 | Python 执行 `import` 时会**从头到尾运行目标模块的代码**。所以模块里的装饰器(如 `@Language.factory(...)`)在 import 的瞬间就完成了注册——这一讲会反复用到这个事实。 |
| spaCy factory / component | `@Language.factory("名字")` 把一个**类**注册进 spaCy 的全局组件工厂表;`@Language.component("名字")` 把一个**函数**注册进去。注册后才能 `nlp.add_pipe("名字")`。细节在 u1-l4 展开。 |
| spaCy project | spaCy v3 提供的工程化机制:用一份 `project.yml` 声明「变量 + 命令 + 工作流」,由 `spacy project run` 按依赖关系执行,类似一个轻量 Makefile。 |
| pytest fixture 与 conftest | `conftest.py` 是 pytest 自动加载的公共配置文件;`@pytest.fixture` 标记的函数是「测试前置数据」,测试用参数名自动注入。 |
| deps / outputs 依赖图 | `project.yml` 中每个命令声明自己**依赖的文件**(deps)和**产出的文件**(outputs),spaCy 据此判断「产物已存在就跳过」,形成增量构建的 DAG。 |
| 冒烟测试(smoke test) | 最粗粒度的正确性检查:把系统整体跑一遍,看是否「冒烟」。u1-l2 已引入该术语,本讲会读到真实的 `smoke_test.py`。 |

### 2.3 阅读地图的方法论

读一个陌生仓库的顺序,推荐「**由外向内**」:

1. 先看**根文件**(`README.md`、`pyproject.toml`)——确认项目定位与安装合同;
2. 再看**顶层目录名**——推断功能分区;
3. 然后扫**包内模块清单**(只看文件名、行数、类/函数名,不读实现);
4. 最后带着具体问题,进入**单个模块**精读。

本讲带你走完 1~3 步;第 4 步是后续讲义(u2 起)的任务。

## 3. 本讲源码地图

本讲涉及的关键文件(均已在 HEAD `eacccd4` 下核实存在):

| 文件/目录 | 作用 | 在本讲中的角色 |
|:--|:--|:--|
| `scispacy/__init__.py` | 包入口,仅 1 行,导出 `__version__` | 证明「注册点不在包入口」的反直觉事实 |
| `scispacy/version.py` | 库版本号定义(当前 0.6.2) | 对照 `project.yml` 的模型版本串 |
| `scispacy/umls_linking.py` | 向后兼容别名,仅 2 行 | 「最小模块」的极端示例 |
| `scispacy/abbreviation.py` 等 4 处 | 4 个组件注册点 | 填写注册点对照表 |
| `pyproject.toml` | 发布合同 | 看 `packages.find` 如何把测试排除出 wheel |
| `scripts/smoke_test.py` | 全模型+全组件冒烟脚本 | 本讲精读对象 |
| `project.yml` | 训练工程声明 | 看 vars/commands/workflows 三段式 |
| `tests/conftest.py` | 测试公共配置与模型缓存 | 本讲精读对象 |
| `pytest.ini` / `.flake8` | 测试与静态检查配置 | 质量门槛的入口 |
| `.github/workflows/tests.yml` | CI 定义 | 看 lint/test 如何串起整个质量体系 |

## 4. 核心概念与源码讲解

### 4.1 仓库全景:顶层目录与根文件

#### 4.1.1 概念说明

一个成熟的 Python 仓库通常分四个功能区:

- **声明区**:告诉 pip「我是谁、依赖什么」的文件;
- **源码区**:真正被安装的 Python 包;
- **工程区**:训练、评估、维护用的脚本与配置(不随 wheel 发布);
- **质量区**:测试、CI、静态检查配置。

scispaCy 仓库虽不大(纯 Python 源码共约 3200 行),但四个功能区俱全。下面这张目录树中,括号内是对应的功能区标注。

#### 4.1.2 核心流程

仓库目录树(只列到第二层,`#` 后是文件数):

```text
allenai-scispacy/
├── README.md              # (声明区)项目门户:安装、模型表、组件用法、引用
├── pyproject.toml         # (声明区)发布合同:依赖、Python 版本、动态版本
├── requirements.in        # (声明区)开发环境依赖清单(u1-l2 已讲)
├── Dockerfile             # (声明区)官方开发环境镜像
├── MANIFEST.in            # (声明区)sdist 打包时的附加文件规则
├── LICENSE / RELEASE.md    # (声明区)许可证 / 维护者发布流程备忘
│
├── scispacy/              # (源码区)库本体:20 个 .py,共 3194 行
│   ├── __init__.py / version.py / consts.py / util.py ...
│   └── (共 20 个模块,见 4.2 的职责表)
│
├── scripts/               # (工程区)11 个维护/冒烟脚本(smoke_test.py 等)
├── evaluation/            # (工程区)2 个评估脚本(evaluate_linker.py 等)
├── project.yml            # (工程区)spaCy project:训练 8 个模型的命令 DAG
├── configs/               # (工程区)5 个训练配置 .cfg
├── data/                  # (工程区)8 个模型打包元数据 .json(spacy package 用)
│
├── tests/                 # (质量区)单元测试 + fixtures/
│   └── custom_tests/      # (质量区)组件行为快测 + data_fixtures/
├── pytest.ini / .flake8   # (质量区)pytest 与 flake8 配置
│
├── docs/                  # GitHub Pages 站点(index.md + Jekyll 配置)
└── .github/workflows/     # CI:main.yml / tests.yml / publish.yml / old_scipy.yml
```

一个关键事实:**`tests/` 不会被装进 wheel**。pip 打包时只收集包目录,且 `pyproject.toml` 显式排除了 tests:

#### 4.1.3 源码精读

**① 打包范围:tests 被显式排除。** [pyproject.toml:L70-L71](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/pyproject.toml#L70-L71) 让 setuptools 自动发现包,但排除 `tests`:

```toml
[tool.setuptools.packages.find]
exclude = ["*.tests", "*.tests.*", "tests.*", "tests"]
```

这行配置的含义:发布到 PyPI 的 `scispacy` wheel 里**只有 `scispacy/` 包**;`scripts/`、`evaluation/`、`configs/`、`project.yml`、`tests/` 都属于仓库(Git)但不属于发行版(pip 包)。这就解释了为什么「库」和「仓库」是两个概念。

**② 版本号的单一来源。** [scispacy/version.py:L1-L6](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/version.py#L1-L6) 用三个常量拼出版本串(当前 `0.6.2`):

```python
_MAJOR = "0"
_MINOR = "6"
_REVISION = "2"

VERSION_SHORT = "{0}.{1}".format(_MAJOR, _MINOR)
VERSION = "{0}.{1}.{2}".format(_MAJOR, _MINOR, _REVISION)
```

而 [pyproject.toml:L73-L74](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/pyproject.toml#L73-L74) 声明 `dynamic = ["version"]` 并指向这个属性——版本号只写在一处,构建时动态读取。u1-l2 提过「动态版本」,这里就是它的实现位置。

**③ README 的目录即学习路径。** `README.md` 的章节顺序(`## Installation` → `## Available Models` → `## Additional Pipeline Components`(缩写/链接/Hearst 三小节)→ `## Extending scispaCy to new databases and ontologies` → `## Citing`)几乎就是本套手册单元顺序(u1 安装 → u2 预处理 → u3 规则组件 → u4 链接与扩展)的影子——官方文档本身就暗示了阅读顺序。

**④ docs/ 是网站的源码。** `docs/index.md` 开头一句 "scispaCy is a Python package containing spaCy models for processing *biomedical*, *scientific* or *clinical* text" 与 README 呼应;`Gemfile` 和 `_config.yml` 表明这是一个 Jekyll 站点,发布到 `allenai.github.io/scispacy/`。**不要把它当独立文档,它就是 README 的门户版。**

#### 4.1.4 代码实践

**实践目标**:不借助任何 IDE,用两条 git 命令画出仓库的量化画像,验证「源码区最小、工程区最重」的直觉。

**操作步骤**:

```bash
# 1. 统计仓库文件总数与每个顶层目录的文件数
git ls-files | wc -l
git ls-files | cut -d/ -f1 | sort | uniq -c | sort -rn

# 2. 只看 scispacy/ 包里各模块的行数(按从小到大)
git ls-files 'scispacy/*.py' | xargs wc -l | sort -n
```

(`git ls-files` 是只读命令,列出版本库追踪的文件,不会改动任何东西。)

**需要观察的现象**:

- `scispacy/` 的模块总量约 3200 行,而 `project.yml` 一个文件就 600 多行——**训练工程比库本体还「重」**;
- `tests/` 的文件数与 `scispacy/` 相当甚至更多——测试在仓库里是一等公民;
- 最小的模块只有 1~2 行(`__init__.py`、`umls_linking.py`)。

**预期结果**:`git ls-files` 输出的每个顶层条目都能在你 4.1.2 的目录树上找到位置。若某目录文件数远超你的预期(比如 `tests/fixtures/`),说明它承担了你没想到的职责(测试数据)。

**待本地验证**:不同平台 `wc -l` 的总行输出格式略有差异,以本地实际输出为准。

#### 4.1.5 小练习与答案

**练习 1**:为什么 `scripts/smoke_test.py` 在 pip 安装 scispacy 后,用户本地仓库外无法直接运行?

**参考答案**:因为 `pyproject.toml` 的 `packages.find` 只打包 `scispacy/` 包,`scripts/` 属于仓库的工程区,不进入 wheel。仓库外安装的用户只有库代码,要跑冒烟脚本必须克隆仓库。

**练习 2**:`pyproject.toml` 里 `dynamic = ["version"]` 配合 `scispacy/version.py` 的组合,相比直接在两处各写一个版本字符串有什么好处?

**参考答案**:版本号只存在一份(source of truth)。发版时只改 `version.py` 一处,构建工具自动读取(u1-l2 讲过「版本配对」问题;如果版本写在两处,漏改一处的风险会加倍)。

---

### 4.2 `scispacy/` 包:模块清单、五层架构与组件注册点

#### 4.2.1 概念说明

`scispacy/` 是唯一随 pip 发布的包,20 个模块共 3194 行。它的组织有一条清晰的主线:**按「数据流经管线的顺序」分层**——文本先进预处理(分词、断句),再进规则抽取(缩写、上下位),然后进统计链接(候选生成、实体链接),旁边挂一条数据与训练支线,底层是通用基础设施。

先看包入口。有一个反直觉的事实:`scispacy/__init__.py` 只有 1 行:

#### 4.2.2 核心流程

**「import 触发注册」的因果链**(本讲最重要的机制):

```text
from scispacy.abbreviation import AbbreviationDetector
        │
        ▼  Python 执行模块顶层代码
@Language.factory("abbreviation_detector")  ← 装饰器此刻运行
        │
        ▼  把 "abbreviation_detector" 写进 spaCy 的全局工厂表
nlp.add_pipe("abbreviation_detector")  ← 查表成功
```

反之,如果只写 `import scispacy`,包入口只执行 `__init__.py` 那 1 行(导出 `__version__`),**不会**导入任何子模块,工厂表里什么也没有,`add_pipe` 必然报「找不到工厂」。这正是 README 每个组件示例都要求 `from scispacy.xxx import Xxx` 的原因(见 4.2.4 实践)。

#### 4.2.3 源码精读

**① 包入口极简。** [scispacy/__init__.py:L1-L1](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/__init__.py#L1-L1) 全文如下:

```python
from scispacy.version import VERSION as __version__
```

仅此一行。它不导入任何组件模块——所以**组件注册不会随 `import scispacy` 发生**。

**② 4 个组件注册点(对照表即综合实践交付物之一)。**

| 组件名 | 装饰器 | 所在文件 | 行号 |
|:--|:--|:--|:--|
| `abbreviation_detector` | `@Language.factory` | `scispacy/abbreviation.py` | [L154](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/abbreviation.py#L154-L154) |
| `pysbd_sentencizer` | `@Language.component` | `scispacy/custom_sentence_segmenter.py` | [L12](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/custom_sentence_segmenter.py#L12-L12) |
| `hyponym_detector` | `@Language.factory` | `scispacy/hyponym_detector.py` | [L8](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/hyponym_detector.py#L8-L8) |
| `scispacy_linker` | `@Language.factory` | `scispacy/linking.py` | [L12](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/linking.py#L12-L12) |

其中 [scispacy/abbreviation.py:L154-L155](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/abbreviation.py#L154-L155) 是典型的类式注册:

```python
@Language.factory("abbreviation_detector")
class AbbreviationDetector:
```

而 [scispacy/custom_sentence_segmenter.py:L12-L13](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/custom_sentence_segmenter.py#L12-L13) 是唯一的函数式注册:

```python
@Language.component("pysbd_sentencizer")
def pysbd_sentencizer(doc: Doc) -> Doc:
```

两类注册的差异(u1-l4 详述):factory 装饰**类**、支持 `config` 传参和自定义序列化;component 装饰**函数**、更轻量。

**③ 向后兼容的「最小模块」。** [scispacy/umls_linking.py:L1-L2](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/umls_linking.py#L1-L2) 全文只有:

```python
# Kept for backward compatability.
from scispacy.linking import EntityLinker as UmlsEntityLinker  # noqa: F401
```

老代码 `from scispacy.umls_linking import UmlsEntityLinker` 仍然可用,新代码应直接用 `scispacy.linking.EntityLinker`。这种「只留一行别名的兼容层」是公共库常见的退役手法——u6-l3 会作为架构决策再讨论。

**④ 20 个模块的职责表**(按五层分组;「后续讲义」列标出深读位置):

| 模块 | 行数 | 一句话职责 | 深读 |
|:--|:--|:--|:--|
| **一、预处理层** | | | |
| `custom_tokenizer.py` | 136 | `combined_rule_tokenizer`:基于 spaCy 前缀/中缀/后缀正则体系的科学文本定制分词器 | u2-l1 |
| `custom_sentence_segmenter.py` | 54 | `pysbd_sentencizer`:用 pySBD 得到字符级句子区间,把句界写回 Doc 的函数组件 | u2-l2 |
| `consts.py` | 24 | `ABBREVIATIONS` 缩写例外表(`Fig.`、`et al.` 等),分词与断句共用 | u2 |
| **二、规则抽取层** | | | |
| `abbreviation.py` | 278 | Schwartz & Hearst 缩写检测:纯函数 `find_abbreviation` + `AbbreviationDetector` 组件,产出 `doc._.abbreviations` | u3-l1/l2 |
| `hyponym_detector.py` | 142 | `HyponymDetector`:跑 Hearst 句式抽上下位关系,产出 `doc._.hearst_patterns` | u3-l3 |
| `hearst_patterns.py` | 560 | Hearst 句式的 spaCy Matcher token 模式库(`BASE_PATTERNS`/`EXTENDED_PATTERNS`) | u3-l3 |
| **三、实体链接层** | | | |
| `linking_utils.py` | 207 | `Entity` NamedTuple 与 `KnowledgeBase`(含 UMLS/MeSH/GO/HPO/RxNorm 五个子类) | u4-l1 |
| `candidate_generation.py` | 515 | 字符 3-gram TF-IDF + nmslib 近似最近邻的候选生成;`LinkerPaths` 与 `create_tfidf_ann_index` | u4-l3 |
| `linking.py` | 201 | `EntityLinker` 组件:把候选生成接到 `doc.ents` 上,产出 `span._.kb_ents` | u4-l4 |
| `umls_linking.py` | 2 | 向后兼容别名(见上文③) | u6-l3 |
| `umls_utils.py` | 179 | 离线解析 UMLS 释放包(MRCONSO/MRSTY/MRDEF)为概念字典 | u4-l2 |
| `umls_semantic_type_tree.py` | 115 | 从 DFS 顺序 TSV 重建 UMLS 语义类型树,支持按深度粗化标签 | u4-l2 |
| `file_cache.py` | 158 | `cached_path`:所有远程 KB/索引/数据集下载的统一缓存入口 | u6-l1 |
| **四、数据与训练层** | | | |
| `data_util.py` | 318 | MedMention Pubtator 解析、重叠实体贪心消除、BIO TSV 读取,输出 spaCy 训练格式 | u5-l1 |
| `per_class_scorer.py` | 104 | 分类型/无类型 TP/FP/FN 统计与 P/R/F1 计算 | u5-l3 |
| `train_utils.py` | 34 | `evaluate_ner`:批量加载模型并输出指标 JSON 的评估循环 | u5-l3 |
| `base_project_code.py` | 112 | spaCy project 训练用的 callback 与数据 reader 注册(`replace_tokenizer` 等) | u5-l2 |
| **五、基础设施层** | | | |
| `util.py` | 48 | `WhitespaceTokenizer`、`create_combined_rule_model`、`save_model`、scipy float16 兼容探测 | u2-l3, u6-l3 |
| `version.py` | 6 | 版本号单一来源(见 4.1.3②) | u1-l2 |
| `__init__.py` | 1 | 仅导出 `__version__`(见 4.2.3①) | 本讲 |

> 依赖方向也值得注意:预处理层不依赖任何人(只依赖 spaCy);链接层依赖 `file_cache`(下载远程资源)与 `umls_utils`/`umls_semantic_type_tree`(加工数据);训练层依赖预处理与数据工具。**没有循环依赖**——这也是它能按层讲解的原因。

#### 4.2.4 代码实践

**实践目标**:亲手验证「import 副作用决定注册成败」。

**操作步骤**(示例代码,非项目源码):

```bash
# 步骤 1:不导入任何 scispacy 子模块,直接 add_pipe
python -c "
import spacy
nlp = spacy.blank('en')
try:
    nlp.add_pipe('abbreviation_detector')
    print('已注册:', nlp.pipe_names)
except Exception as e:
    print(type(e).__name__, ':', e)
"

# 步骤 2:先导入子模块(触发装饰器),再 add_pipe
python -c "
import spacy
from scispacy.abbreviation import AbbreviationDetector  # 这一行触发注册
nlp = spacy.blank('en')
nlp.add_pipe('abbreviation_detector')
print('已注册:', nlp.pipe_names)
"
```

**需要观察的现象**:步骤 1 应抛出异常(spaCy 找不到名为 `abbreviation_detector` 的工厂);步骤 2 应成功打印 `已注册: ['abbreviation_detector']`。

**预期结果**:两次运行一败一成,差别只在那一行 `from scispacy.abbreviation import ...`。由此你可以自己推导出 README 各组件示例中那行「看似多余」的 import 其实必不可少。

**待本地验证**:步骤 1 报错的具体异常类型与文案随 spaCy 版本而变(通常形如 `ValueError: [E002] Can't find factory 'abbreviation_detector'...`),以本地输出为准。

#### 4.2.5 小练习与答案

**练习 1**:把注册点对照表补全——用一条命令列出全部注册点及行号。

**参考答案**:

```bash
grep -rn "@Language.factory\|@Language.component" scispacy/
```

应得到 4 条输出,与 4.2.3② 的表格逐一对应(`abbreviation.py:154`、`custom_sentence_segmenter.py:12`、`hyponym_detector.py:8`、`linking.py:12`)。

**练习 2**:`hearst_patterns.py` 有 560 行,是包里最大的模块,但它没有类也没有组件注册,它是什么?

**参考答案**:它是纯数据模块——Hearst 句式的 spaCy Matcher 模式定义(`BASE_PATTERNS`/`EXTENDED_PATTERNS`)。「模式库 + 执行器」的分离让 `hyponym_detector.py`(142 行)可以专心写执行逻辑。读源码时,行数最大的文件不一定是逻辑最复杂的,可能只是数据表。

**练习 3**:为什么 `pysbd_sentencizer` 用 `@Language.component` 而其他三个用 `@Language.factory`?

**参考答案**:`pysbd_sentencizer` 是一个「输入 Doc、输出 Doc」的无参数纯函数,函数组件最轻量;其余三个(AbbreviationDetector、HyponymDetector、EntityLinker)都是需要保存状态(如 Matcher、知识库、候选生成器)和接受 `config` 配置的类,类式 factory 才能表达。u1-l4 会系统对比两种方式。

---

### 4.3 `scripts/` 与 `evaluation/`:命令行工具箱与冒烟测试

#### 4.3.1 概念说明

`scripts/` 放维护者工具,`evaluation/` 放论文级评估脚本。它们都不随 wheel 发布,但都是「工程区」的核心:当你想复现模型训练、导出 UMLS、评估链接器时,入口在这里。

`smoke_test.py` 是本讲的主角——u1-l2 说过「冒烟测试」是最粗粒度的整体正确性检查,这个文件就是 scispaCy 版的标准实现:**一条脚本、三个阶段,把全部 8 个模型和 3 类组件过一遍**。

#### 4.3.2 核心流程

`smoke_test.py` 的三幕结构:

```text
第一幕(L9-L45)  验证 8 个核心模型
  循环 spacy.load(每个模型) → 处理固定文本
  → 逐句打印 token / lemma / pos / tag / dep / ent_type
  → input("Continue?") 人工确认后继续

第二幕(L47-L61) 验证缩写检测组件
  en_core_sci_sm + add_pipe("abbreviation_detector")
  → 打印 doc._.abbreviations 与各缩写的 long_form

第三幕(L63-L85) 验证 5 个实体的链接器
  umls / mesh / rxnorm / go / hpo 各建一个模型
  → add_pipe("scispacy_linker", config={...})
  → 对每个 doc.ents 打印 top-1 概念(含完整概念信息)
```

它刻意用 `input("Continue?")` 断点:这是**给人看的冒烟测试**,靠肉眼确认每个阶段的输出是否合理,而非自动化断言(自动化断言的版本在 `tests/custom_tests/test_all_model.py`,见 4.5)。

#### 4.3.3 源码精读

**① 全部 8 个模型的清单。** [scripts/smoke_test.py:L11-L20](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scripts/smoke_test.py#L11-L20) 硬编码了模型名单——与 u1-l1 讲的「4 个完整管线 + 4 个专用 NER」两族一一对应:

```python
model_names = [
    "en_core_sci_sm",
    "en_core_sci_md",
    "en_core_sci_lg",
    "en_core_sci_scibert",
    "en_ner_bc5cdr_md",
    "en_ner_craft_md",
    "en_ner_bionlp13cg_md",
    "en_ner_jnlpba_md",
]
```

**② 第一幕:六个维度逐句打印。** [scripts/smoke_test.py:L33-L45](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scripts/smoke_test.py#L33-L45) 对每个模型打印 `t.text`、`t.lemma_`、`t.pos_`、`t.tag_`、`t.dep_`、`t.ent_type_` 六个属性——这正好覆盖 u1-l1 讲过的「完整管线才有词性/句法,专用 NER 模型大多为 None」的差异,肉眼即能看出两类模型的能力边界:

```python
for model_name, model in zip(model_names, models):
    print(f"Testing {model_name}")
    doc = model(text)
    for sentence in doc.sents:
        print([t.text for t in sentence])
        print([t.lemma_ for t in sentence])
        ...
    input("Continue?")
```

**③ 第二幕:缩写检测。** [scripts/smoke_test.py:L47-L61](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scripts/smoke_test.py#L47-L61) 装配 `abbreviation_detector` 并用 u1-l1 出现过的 SBMA 例句验证 `doc._.abbreviations` 与 `span._.long_form`。

**④ 第三幕:五个本体的链接器。** [scripts/smoke_test.py:L65-L73](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scripts/smoke_test.py#L65-L73) 为每个本体单独加载一个模型并挂 `scispacy_linker`:

```python
ontology_names = ["umls", "mesh", "rxnorm", "go", "hpo"]
...
ontology_model.add_pipe(
    "scispacy_linker",
    config={"resolve_abbreviations": False, "linker_name": ontology_name},
)
```

注意 `linker_name` 直接决定了加载哪个知识库(u1-l1 讲过五选一),而 [scripts/smoke_test.py:L82-L84](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scripts/smoke_test.py#L82-L84) 用 `linker_pipe.kb.cui_to_entity[...]` 打印命中概念的完整信息——这里再次用到了 u1-l1 引入的 CUI(概念唯一标识符)术语。

**⑤ 其余工具一览**(均为维护入口,按用途分组;均已核实存在):

| 脚本 | 一句话职责 |
|:--|:--|
| `smoke_test.py` | 全模型+全组件人工冒烟(见上) |
| `create_linker.py` | 用 `KnowledgeBase` + `create_tfidf_ann_index` 为自定义 KB 生成本地 linker 索引(u4-l5 精读) |
| `export_umls_json.py` | 把 UMLS 释放包加工成概念 JSONL,文件开头的 docstring 写明 "Convert a umls release to a jsonl file of concepts"(u4-l2) |
| `evaluate_ner.py` | 命令行 NER 评估入口,`from scispacy.train_utils import evaluate_ner` 串起模型、数据与指标输出(u5-l3) |
| `convert_freqs.py` | 词频文件 → spaCy 词汇表 jsonl,被 `project.yml` 的 `convert-sm/md/lg` 命令调用(见 4.4) |
| `count_word_frequencies.py` | 对 PubMed 摘要语料统计词/文档频率(供 `convert_freqs.py` 消费的上游) |
| `print_out_metrics.py` | 汇总打印评估指标 |
| `install_local_packages.py` / `install_remote_packages.py` / `uninstall_local_packages.py` | 批量安装/卸载 8 个模型 wheel 的维护小工具 |
| `mypy.sh` | 一行脚本:`mypy scispacy --ignore-missing-imports`,即 CI lint 里的类型检查 |

**⑥ `evaluation/` 的两个评估脚本**:

- [evaluation/evaluate_linker.py:L8-L24](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/evaluation/evaluate_linker.py#L8-L24) 加载 `en_core_sci_sm`、挂 `scispacy_linker`,用 `read_full_med_mentions` 读 MedMention 测试集,统计 `correct_at_1/2/10/...` ——这就是 u1-l1 提过的 recall@k 指标的官方实现(u4-l5 精读);
- `evaluation/sentence_splitting_evaluation.py` 对比不同断句方案(规则断句器 / 定制分词器 / 模型自带)在真实摘要上的句子切分正确率。

#### 4.3.4 代码实践

**实践目标**:把三幕冒烟改写成「单模型迷你冒烟」,在不下载 8 个模型的前提下验证你已装的那一个。

**操作步骤**(示例代码,非项目源码;保存为你自己的文件,不要改动仓库):

```python
# mini_smoke.py —— 示例代码(改编自 scripts/smoke_test.py)
import spacy
# 关键:导入子模块触发 @Language.factory 注册(见 4.2 与 scripts/smoke_test.py 顶部)
from scispacy.abbreviation import AbbreviationDetector

nlp = spacy.load("en_core_sci_sm")  # 换成你已安装的任意模型

text = (
    "DNA is a very important part of the cellular structure of the body. "
    "John uses IL gene and interleukin-2 to treat diabetes and "
    "aspirin as proteins for arms and legs on lemurs and humans."
)
doc = nlp(text)
for sentence in doc.sents:
    print([t.text for t in sentence])
    print([t.pos_ for t in sentence])
print("实体:", doc.ents)

# 第二幕:缩写检测
nlp.add_pipe("abbreviation_detector")
doc2 = nlp(
    "Spinal and bulbar muscular atrophy (SBMA) is an inherited "
    "motor neuron disease caused by the expansion of a polyglutamine "
    "tract within the androgen receptor (AR). SBMA can be caused by this easily."
)
for abbr in doc2._.abbreviations:
    print(abbr, "->", abbr._.long_form)
```

**需要观察的现象**:`doc.ents` 输出无类型的实体(u1-l1 讲过 en_core_sci_sm 的 NER 是提及检测);第二幕应同时检出 `SBMA` 与第二次出现处的 `SBMA`(u3-l2 会解释为什么多次出现也能挂上定义)。

**预期结果**:如果你装的是 `en_core_sci_sm`,两幕都能顺利跑完;`add_pipe("abbreviation_detector")` 之所以能找到工厂,正是因为脚本顶部 `from scispacy.abbreviation import AbbreviationDetector` 这类导入不存在时……注意:本例**没有显式导入子模块**——请思考为什么也能成功(答案见本讲小结前的小练习 3)。

**待本地验证**:完整 `python scripts/smoke_test.py` 需要全部 8 个模型加上 5 个本体各约 1GB 的链接数据下载,不建议在入门阶段运行;迷你冒烟只需你已装的模型。

#### 4.3.5 小练习与答案

**练习 1**:`scripts/install_remote_packages.py` 第 7 行的 `s3_prefix` 指向 `releases/v0.5.4/`,但第 20 行拼接文件名用的是 `from scispacy.version import VERSION` 的当前值。按仓库当前状态运行它会发生什么?这说明维护脚本有什么特点?

**参考答案**:`s3_prefix` 是硬编码的 `v0.5.4`,而 `VERSION` 是动态的 `0.6.2`,拼出来的 URL 是 `.../v0.5.4/en_core_sci_sm-0.6.2.tar.gz`——一个两个批次都不匹配的路径,大概率 404。这印证了 u1-l2 的结论:库版本与模型批次不同步,一切以 `pip show` 实测为准;同时也提醒我们,维护脚本不是发布合同,可能滞后于现实。

**练习 2**:为什么 `smoke_test.py` 用 `input("Continue?")` 而测试套件不用?

**参考答案**:`smoke_test.py` 是**人工**冒烟——靠人眼判断输出是否合理,断点让人来得及看;测试套件(`tests/`)追求**自动化、确定性**,任何交互输入都会卡死 CI。

**练习 3**(接 4.3.4 留下的思考):迷你冒烟没有显式 `from scispacy.abbreviation import ...`,为什么 `add_pipe("abbreviation_detector")` 仍能成功?

**参考答案**:因为脚本里 `import spacy` 之后加载的是 `en_core_sci_sm` 模型包——模型在运行期需要 scispacy 的注册点吗?其实关键在于:`add_pipe` 找不到工厂才会报错,而你本地安装的 scispacy 环境中,`nlp.add_pipe` 的查找发生在 spaCy 的全局工厂表;只要进程里**任何代码**曾经 import 过该模块,注册就已完成。本例能成功的前提是模型包或解释器启动链路中导入了 scispacy 子模块(如 `en_core_sci_sm` 的依赖)。**这条结论需要用 4.2.4 的两段式实验对照验证**——这正是「不假设、用实验确认」的读码习惯。若你的环境中它失败,把 `from scispacy.abbreviation import AbbreviationDetector` 加在文件顶部即可修复。

---

### 4.4 `project.yml` + `configs/` + `data/`:训练工程总览

#### 4.4.1 概念说明

`project.yml`(632 行,仓库最大的单个文件)是 spaCy v3「project」机制的声明文件,描述**如何从公开语料训练出全部 8 个模型**。它本身不含任何 Python 代码,而是组织命令:下载 → 转换 → 训练 → 评估 → 打包。

三段式结构:

- **`vars`**:集中声明所有可复用的路径与参数(68 行,占了文件十分之一);
- **`commands`**:原子命令,每个命令有 `name`/`help`/`script`/`deps`(依赖文件)/`outputs`(产出文件);
- **`workflows`**:命令的有序组合,一条 workflow 就是一条完整生产线。

#### 4.4.2 核心流程

以 `small` workflow 为例(训练 en_core_sci_sm 的生产线),九步依赖链:

```text
download ──► convert-shared ──► convert-sm ──► parser-tagger-train-sm
 (S3 下载)   (GENIA/OntoNotes     (词频→词表       │
              转 spaCy 格式)       min_freq=1000)  ▼
                                     evaluate-parser-tagger-sm
                                              │
                                              ▼
                              ner-train-sm ──► evaluate-ner-sm
                     (基于 parser+tagger 训 MedMention NER)
                                              │
                                              ▼
                                    package-sm ──► evaluate-package-sm
                                    (spacy package 打成 wheel)
```

`deps/outputs` 构成增量构建:outputs 已存在的命令会被跳过——和 Makefile 的目标机制同构。

#### 4.4.3 源码精读

**① 标题与变量区。** [project.yml:L1-L5](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/project.yml#L1-L5) 开头是标题与第一个变量:

```yaml
title: "scispaCy pipeline"
description: "All the steps needed in the scispaCy pipeline"

vars:
  version_string: "0.5.4"
```

注意 `version_string: "0.5.4"`——这是**模型批次版本**,与库版本 `scispacy/version.py` 的 `0.6.2` 不同步。这正是 u1-l2 的考古结论「0.6.x 库沿用 v0.5.4 批次模型」在训练工程里的直接证据:模型 wheel 的版本号由这里决定(README 的模型下载 URL 同样指向 v0.5.4)。

**② vars 全是「S3 远程 → 本地 assets → 输出位置」三元组。** [project.yml:L7-L10](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/project.yml#L7-L10) 的命名模式非常规整:

```yaml
freqs_loc_s3: "s3://ai2-s2-scispacy/data/gorc_subset.freqs"
freqs_loc_local: "assets/gorc_subset.freqs"
```

后续的词向量、GENIA、OntoNotes、MedMention、四个 NER 语料全是这个模式。**训练语料不是放在仓库里的**——它们大到只能放 S3,由 `download` 命令拉取。

**③ 六条生产线。** [project.yml:L75-L118](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/project.yml#L75-L118) 定义了 `small/medium/large/scibert/specialized-ner/all` 六条 workflow。其中 [project.yml:L76-L84](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/project.yml#L76-L84) 的 `small` 就是 4.4.2 图中那九步;`specialized-ner`(L118-L122)最短,只有 4 步——专用 NER 模型复用已训好的 parser+tagger,无需再下载基础语料。

**④ 一个命令的解剖:`convert-sm`。** [project.yml:L219-L226](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/project.yml#L219-L226):

```yaml
- name: convert-sm
  help: "Convert a file of word/document frequency statistics to spacy's vocabulary format"
  script:
    - "python scripts/convert_freqs.py --input_path ${vars.freqs_loc_local} --output_path ${vars.vocab_sm_loc} --min_word_frequency 1000"
  deps:
    - "${vars.freqs_loc_local}"
  outputs:
    - "${vars.vocab_sm_loc}"
```

四个字段各司其职:`script` 是实际执行的 shell(`${vars.x}` 引用变量)、`deps` 声明输入、`outputs` 声明产物。sm/md/lg 三档的唯一差异是 `--min_word_frequency`(1000/150/50)——词表越小,词汇门槛越高,恰好对应「sm 是小词表模型」的直觉。

**⑤ 训练命令与 `--code`。** [project.yml:L266-L277](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/project.yml#L266-L277) 的 `parser-tagger-train-sm` 展示了训练命令的样板:

```yaml
- name: parser-tagger-train-sm
  help: "Train the base models"
  script:
    - "spacy train ${vars.parser_tagger_config_loc} --output ${vars.parser_tagger_sm_loc} --code ${vars.code_loc} --paths.vocab_path ${vars.vocab_sm_loc} ..."
```

其中 `code_loc` 指向 `scispacy/base_project_code.py`(L52)——训练时把仓库代码一起注入,这个模块里注册的 `replace_tokenizer` callback 和三个数据 reader 让训练管线用上 scispaCy 定制分词器与数据格式(u5-l2 精读)。

**⑥ 打包命令与 `data/` 的关系。** [project.yml:L509-L516](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/project.yml#L509-L516) 的 `package-sm` 用 `spacy package` 把训好的模型打成可 pip 安装的 wheel:

```yaml
- "spacy package ${vars.ner_sm_loc}/model-best packages/ --meta-path ${vars.meta_sm_loc} --version ${vars.version_string}"
```

`meta_sm_loc` 指向 `data/meta_small.json`——`data/` 目录那 8 个 json(4 个 meta + 4 个 NER meta)就是 `spacy package --meta-path` 的输入,写的是每个模型 wheel 的名称、描述、兼容版本等元信息。

**⑦ configs/ 的 5 个配置文件**与 workflow 的对应关系:

| 配置文件 | 用途 |
|:--|:--|
| `base_parser_tagger.cfg` / `base_parser_tagger_scibert.cfg` | 词性+句法模型的网络结构与超参 |
| `base_ner.cfg` / `base_ner_scibert.cfg` | MedMention 无类型 NER 的配置 |
| `base_specialized_ner.cfg` | 4 个专用 NER(BC5CDR/JNLPBA/CRAFT/BioNLP13CG)共用的配置,语料路径由命令行参数注入 |

#### 4.4.4 代码实践

**实践目标**:不下载任何数据,静态画出 `small` workflow 的步骤依赖图。

**操作步骤**:

1. 通读 [project.yml:L76-L84](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/project.yml#L76-L84) 的 `small` 列表,抄下 9 个命令名;
2. 对每个命令,在 `commands:` 区找到它的 `deps` 与 `outputs`,把「上游命令的 outputs 是本命令的 deps」的关系连成图(起点 `download` 没有 deps);
3. 把你画的图与 4.4.2 的参考图对比;
4. (可选,需本地有 spaCy CLI)`spacy project run --help` 验证 spaCy 能解析这份 project.yml。

**需要观察的现象**:`evaluate-*` 命令依赖训练产出的 `model-best`;`ner-train-*` 依赖 `parser-tagger-train-*` 的产出(NER 建立在 parser+tagger 之上);`package-*` 依赖 NER 产物。

**预期结果**:得到一张 9 节点、基本线性的依赖图;对比 `medium` workflow 会发现它多出 `vectors-init-md`(md/lg 档要额外初始化词向量,scibert 档复用 lg 的词表但不取向量)——三个档次的差异在图上一目了然。

**待本地验证**:第 4 步的输出依赖本地 spaCy 版本;若 CI 环境无 spaCy CLI 或无法访问数据源,以静态分析(第 1~3 步)为准。

#### 4.4.5 小练习与答案

**练习 1**:`workflows` 里为什么没有 `download` 出现在 `specialized-ner` 里?这是缺陷吗?

**参考答案**:不是缺陷,是有意设计。`specialized-ner` 复用 `parser_tagger_md_loc` 的产物(L387 deps),即默认你已经跑过 `medium` 生产线;同时它的 train/dev 数据(`assets/BC5CDR-IOB` 等)由 `download` 拉取——如果你从零只跑 `specialized-ner` 而没有 assets,`spacy project run` 会因 deps 缺失而报错。**workflow 的组合性以「前置产物已存在」为隐含前提**,读工程文件时要留意这种隐式依赖。

**练习 2**:想训一个自己的 NER 模型,最少要改动 `project.yml` 的哪些地方?

**参考答案**:`vars` 里加你的语料路径;`commands` 里仿照 `ner-train-specialized` 加一条 `spacy train` 命令(传入你的 train/dev TSV);仿照 `package-ner` 加打包命令并配一个 `data/xxx_ner.json` meta;最后把它加进某条 `workflows`。不需要写任何 Python——这正是 spaCy project 声明式工程的价值(具体见 u5-l2)。

---

### 4.5 `tests/`:两层测试组织与 conftest 的模型缓存

#### 4.5.1 概念说明

`tests/` 分两层,职责不同:

- **`tests/`(单元测试层)**:针对函数与类的确定性测试,**刻意用最小的输入**——能不用大模型就不用,要用也尽量用轻量的 `en_core_web_sm`(通用英文小模型)而非 scispaCy 模型;链接类测试用仓库自带的 `tests/fixtures/umls_test_fixture.json` 这个微型知识库,**完全不下载 1GB 的真实 UMLS**。
- **`tests/custom_tests/`(组件行为层)**:验证定制分词器、断句器、缩写组件在真实模型管线上的行为,以及 doc 序列化等工程性质。依赖 conftest 提供的 fixture。

两层都靠 `tests/conftest.py` 提供公共前置,而 conftest 的核心是一个**模型缓存字典**——spaCy 模型加载动辄数秒到数十秒,测试套件如果每个用例都加载一遍会慢到不可用。

#### 4.5.2 核心流程

`get_spacy_model` 的缓存逻辑(伪代码):

```text
def get_spacy_model(模型名, 开关们):
    key = (模型名, pos_tags, parse, ner, 定制分词器?, 断句器?, 可序列化缩写?)
    if key in LOADED_SPACY_MODELS:            # 命中缓存
        return LOADED_SPACY_MODELS[key]
    # 未命中:按需 disable 不用的组件 → 加载 → 失败则自动下载再加载
    # → 按开关挂定制分词器/断句器/缩写组件
    LOADED_SPACY_MODELS[key] = 模型
    return 模型
```

关键设计:**缓存的 key 是「配置七元组」**,不只是模型名——同一模型不同组件组合各存一份,互不污染。

#### 4.5.3 源码精读

**① 缓存字典与 key 设计。** [tests/conftest.py:L13-L13](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/tests/conftest.py#L13-L13) 声明缓存,类型注解说明 key 是七元组:

```python
LOADED_SPACY_MODELS: Dict[Tuple[str, bool, bool, bool], SpacyModelType] = {}
```

(注解里的 `Tuple[str, bool, bool, bool]` 与实际的七元组不完全一致——读源码时以 [tests/conftest.py:L31-L31](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/tests/conftest.py#L31-L31) 的实现为准:`options = (spacy_model_name, pos_tags, parse, ner, with_custom_tokenizer, with_sentence_segmenter, with_serializable_abbreviation_detector)`。这是一个活生生的「类型注解滞后于实现」的读码提醒。)

**② 命中判断与按需裁剪。** [tests/conftest.py:L31-L45](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/tests/conftest.py#L31-L45):先查缓存;未命中则组装 `disable` 列表(`vectors`/`textcat` 永远禁用,不需要 tagger/parser/ner 就追加禁用),然后 `spacy.load`。最妙的是 `OSError` 兜底——模型没装就当场下载:

```python
try:
    spacy_model = spacy.load(spacy_model_name, disable=disable)
except OSError:
    print(f"Spacy models '{spacy_model_name}' not found.  Downloading and installing.")
    spacy_download(spacy_model_name)
    spacy_model = spacy.load(spacy_model_name, disable=disable)
```

**③ 按开关挂组件。** [tests/conftest.py:L47-L52](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/tests/conftest.py#L47-L52) 依次处理定制分词器(直接替换 `spacy_model.tokenizer`)、断句器(`add_pipe("pysbd_sentencizer", first=True)`)和可序列化缩写组件(`add_pipe("abbreviation_detector", config={...})`)——这三种组装方式在本讲 4.2 的注册点表里都出现过,conftest 是它们的集中消费地。

**④ fixture 全家桶。** [tests/conftest.py:L58-L74](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/tests/conftest.py#L58-L74) 起的十来个 `@pytest.fixture` 都是 `get_spacy_model` 的预设组合,例如:

```python
@pytest.fixture()
def en_with_combined_rule_tokenizer_fixture():
    nlp = get_spacy_model("en_core_web_sm", True, True, True, with_custom_tokenizer=True)
    return nlp
```

——不同测试要不同组合时,加一个 fixture 就行,缓存保证同组合只加载一次。

**⑤ 两层测试的分工与「谁需要什么模型」**(均已核实):

| 测试文件 | 需要的模型/数据 | 测什么 |
|:--|:--|:--|
| `tests/test_abbreviation_detection.py` | `en_core_web_sm` | 缩写算法与组件行为(u3) |
| `tests/test_linking.py` | `en_core_web_sm` + `fixtures/umls_test_fixture.json` | linker 不依赖大模型,微型 KB 即可(u4-l4) |
| `tests/test_candidate_generation.py` | 纯本地 fixture 建索引,**无需任何模型** | 候选生成(u4-l3) |
| `tests/test_data_util.py` / `test_file_cache.py` / `test_per_class_scorer.py` / `test_umls_utils.py` / `test_umls_semantic_type_tree.py` / `test_util.py` | 纯函数/fixture | 数据工具、缓存、评估、UMLS 解析 |
| `tests/test_hyponym_detector.py` | `en_core_sci_sm` | Hearst 组件需要 scispaCy 管线 |
| `tests/custom_tests/test_custom_tokenizer.py` / `test_custom_segmentation.py` | `en_core_web_sm`(经 fixture) | 定制分词/断句在真实管线上的行为 |
| `tests/custom_tests/test_whitespace.py` | `en_core_sci_sm` | WhitespaceTokenizer 对齐 |
| `tests/custom_tests/test_all_model.py` | `en_core_sci_sm`(经 fixture) | 「自动化版冒烟」:断言+序列化 |

`tests/fixtures/` 的最小化构造尤其值得学习:一个几十 KB 的 `umls_test_fixture.json` 加四个 UMLS 原始格式样例(`umls_META/MRCONSO.RRF` 等),就让链接与解析测试**完全确定性、零下载**。

**⑥ 自动化冒烟:`test_all_model.py`。** [tests/custom_tests/test_all_model.py:L9-L13](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/tests/custom_tests/test_all_model.py#L9-L13) 断言定制分词 + 断句后的确切 token 序列与句数;[tests/custom_tests/test_all_model.py:L44-L53](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/tests/custom_tests/test_all_model.py#L44-L53) 则验证多进程 `nlp.pipe(..., n_process=2)` 下缩写结果可序列化(不序列化就会 pickle 失败)——它就是 `scripts/smoke_test.py` 的「带断言、无交互」版本。

**⑦ 质量门槛的三个配置文件**:

- [pytest.ini:L1-L2](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/pytest.ini#L1-L2):`testpaths = tests/`——pytest 的默认收集范围;
- [.flake8:L1-L2](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/.flake8#L1-L2):行宽 115,忽略 E203/W503/W504;注意 [scripts/** 有专门豁免](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/.flake8#L17-L17)(允许长行与 import 不在顶部)——工程脚本比库代码宽松一档;
- [.github/workflows/tests.yml:L12-L39](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/.github/workflows/tests.yml#L12-L39) 的 `lint` job 跑 `flake8 + black --check + mypy`(只查 `scispacy/`);[L41-L75](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/.github/workflows/tests.yml#L41-L75) 的 `test` job 用 Python 3.9~3.12 × Linux/macOS 矩阵跑 `pytest tests/ --cov scispacy --cov-fail-under=20`,并**显式安装 en_core_sci_sm 与 en_core_web_sm/md**(模型不装,依赖模型的测试全挂)。覆盖率门槛只有 20%——对于大量逻辑必须靠「下载大模型+大语料」才能触达的 NLP 库,这是务实的下限。

#### 4.5.4 代码实践

**实践目标**:亲手体验「两层测试 + 模型缓存」的运行效果。

**操作步骤**:

```bash
# 1. 只跑缩写检测的单元测试(仅需 en_core_web_sm,conftest 会自动下载)
pytest tests/test_abbreviation_detection.py -v

# 2. 紧接着跑数据工具测试(纯函数,不需要模型)
pytest tests/test_data_util.py -v

# 3. 对比:跑需要 en_core_sci_sm 的组件测试(会多一次模型下载)
pytest tests/custom_tests/test_all_model.py -v
```

**需要观察的现象**:第 1 步首次运行会打印 "Spacy models ... not found. Downloading and installing."(conftest 的 OSError 兜底);第二次跑同一测试时模型秒加载(缓存命中);第 2 步完全不需要模型;第 3 步如果 `en_core_sci_sm` 未安装会再次触发自动下载。

**预期结果**:全部测试通过;三次运行的总耗时长短分明,直观印证「单元层便宜、组件层贵」的分层设计。

**待本地验证**:第 3 步若 CI 环境无法联网下载模型,将以「收集报错/自动下载失败」结束——此时跳过即可,把结论建立在第 1、2 步上。

#### 4.5.5 小练习与答案

**练习 1**:`LOADED_SPACY_MODELS` 的 key 为什么必须是七元组而不是模型名?

**参考答案**:因为「同一个模型名 + 不同的组件组装」是不同的管线——同一个 `en_core_sci_sm`,挂不挂缩写组件、挂不挂断句器,是三个不同的对象。只用模型名做 key 会把第一个组装结果错误地返回给后续请求(比如拿到一个带断句器的模型去做假设无断句器的断言),测试互相污染。

**练习 2**:`tests/test_candidate_generation.py` 为什么能做到「无需任何模型」?

**参考答案**:候选生成(`CandidateGenerator`)的输入只是字符串 mention 和本地索引,它根本不依赖 spaCy 管线——那是 `EntityLinker` 组件的事。测试用 `create_tfidf_ann_index` 在临时目录里从 fixture JSON 现场构建微型索引。**「模块解耦」直接兑换成了「测试便宜」**,这是 u4-l3 深读时值得回味的架构红利。

**练习 3**:CI 的 `--cov-fail-under=20` 门槛很低,这说明什么?

**参考答案**:不是说代码没测试,而是「可测性受外部资源约束」:链接器、训练工具的完整路径需要 1GB 级 UMLS 与 MedMention 语料,CI 不下载。仓库的策略是:能用微型 fixture 确定性测的部分都测(覆盖率贡献主力),其余靠 `smoke_test.py` 与人工流程补位。读开源项目的覆盖率数字时要带着这种语境。

---

## 5. 综合实践

### 5.1 实践目标

产出你自己的**「scispaCy 代码地图」笔记**(建议存放在仓库之外的笔记软件或 `scispacy-tutorial/` 之外的个人目录,不要改动仓库),包含三件交付物:

1. 一张带中文注释的仓库目录树;
2. 一张 `scispacy/` 全部 20 个模块的「模块—一句话职责—所属层」注释表;
3. 一张「组件名—注册装饰器—所在文件」对照表(用检索工具找出,不许凭记忆)。

### 5.2 操作步骤

**第一步:生成目录树。**

```bash
git ls-files | cut -d/ -f1-2 | sort | uniq -c | sort -rn | head -30
```

把输出整理成 4.1.2 那样的树,每个顶层目录后用一句中文写它属于哪个功能区(声明区/源码区/工程区/质量区)。

**第二步:给模块补注释。**

```bash
# 列出每个模块的顶层类与函数,作为写职责的线索
grep -n "^class \|^def " scispacy/*.py
# 行数参考
wc -l scispacy/*.py | sort -n
```

对照线索与 4.2.3④ 的五层分组,给每个模块写**一句**中文职责(不超过 20 字)。写不出来就说明你还没读懂这个模块的位置——把它标记为「待 uX-lY 讲义确认」,并写上对应讲义编号。

**第三步:填写注册点对照表。**

```bash
grep -rn "@Language.factory\|@Language.component" scispacy/
```

把 4 条结果整理成三列表格:组件名 / 装饰器类型 / 文件与行号。再补一列「输出写在哪里」——提示:组件 docstring 或 u1-l1 的总结里有答案(`doc._.abbreviations` / `doc.sents` / `doc._.hearst_patterns` / `span._.kb_ents`)。

### 5.3 需要观察的现象

- grep 注册点时**只扫 `scispacy/`**,`tests/` 与 `scripts/` 里不会命中——注册点只存在于库源码;
- 模块注释表写完后,你会发现「行数与重要性不成正比」(`hearst_patterns.py` 最大但纯数据,`__init__.py` 最小但决定注册时机);
- 你在 4.2.4 做过的两段式 import 实验,是对照表成立的前提证据。

### 5.4 预期结果

三张表完成后,你应该能不看任何资料回答:

- 「想改分词行为去哪个文件?」→ `scispacy/custom_tokenizer.py`(u2-l1);
- 「想看链接算法去哪个文件?」→ `scispacy/candidate_generation.py` + `scispacy/linking.py`(u4);
- 「想复现模型训练从哪里开始?」→ `project.yml` 的 workflows(u5-l2);
- 「想给组件加测试该模仿谁?」→ `tests/` 对应文件 + `conftest.py` 的 fixture(u6-l2)。

如果某个问题答不上来,回到对应的 4.x 小节重读——这张地图就是本讲的核心交付物。

## 6. 本讲小结

- **仓库分四个功能区**:声明区(`pyproject.toml` 等)、源码区(`scispacy/`,唯一进 wheel)、工程区(`scripts/`、`evaluation/`、`project.yml`、`configs/`、`data/`)、质量区(`tests/`、`pytest.ini`、`.flake8`、CI);`pyproject.toml` 的 `packages.find` 把 tests 显式排除出发行版。
- **`scispacy/` 按「预处理 → 规则抽取 → 实体链接 → 数据与训练 → 基础设施」五层组织**,20 个模块无一例外可归入某一层,依赖方向单一、无循环——这是后续 u2~u6 逐层深潜的路线图。
- **组件注册发生在 import 具体子模块的瞬间**:`__init__.py` 只有 1 行,`add_pipe` 能否成功取决于装饰器 `@Language.factory`/`@Language.component` 所在模块是否被导入过;4 个注册点分布在 `abbreviation.py`、`custom_sentence_segmenter.py`、`hyponym_detector.py`、`linking.py`。
- **`scripts/smoke_test.py` 是三幕式人工冒烟**(8 模型 → 缩写组件 → 5 个 linker),自动化版本是 `tests/custom_tests/test_all_model.py`;维护脚本(如 `install_remote_packages.py`)可能滞后于发布现实,不是合同。
- **`project.yml` 用 vars/commands/workflows 三段式声明训练工程**,`deps/outputs` 构成增量构建 DAG;`version_string: "0.5.4"` 与库版本 `0.6.2` 的分裂再次印证「库与模型批次独立」。
- **测试分两层**:单元层刻意最小化依赖(能不用模型就不用,用也用 `en_core_web_sm` + 微型 fixture),组件层才碰 `en_core_sci_sm`;`conftest.py` 用「配置七元组 → 模型」的缓存字典消灭重复加载,`OSError` 兜底让测试环境自动补装模型。

## 7. 下一步学习建议

本讲建立了地图,下一讲 **u1-l4「spaCy 管线与自定义组件机制」** 补齐你手里的最后一块前置拼图:`@Language.factory` 与 `@Language.component` 两种注册方式的差异、`add_pipe` 的 config 传参、`Doc/Span.set_extension` 扩展属性——本讲 4.2 反复出现的注册点会在那一讲被彻底拆解。**请勿跳过 u1-l4 直接进入 u2**:从 u2-l1「自定义分词器」开始,每一讲都默认你理解 factory 机制。

之后沿着地图逐层进:

1. **u2 预处理层**:`custom_tokenizer.py`(136 行)与 `custom_sentence_segmenter.py`(54 行)——最小、最独立,适合作为第一个精读的模块;
2. **u3 规则抽取层**:`abbreviation.py` 的算法与组件工程细节;
3. **u4 链接层**:本讲只看了模块轮廓,真正的算法(TF-IDF + 近似最近邻)在那里的三篇讲义展开;
4. **u5 训练层**:带着 4.4 的 workflow 图去读 `base_project_code.py`,一切命令都有落点;
5. **u6 工程层**:回看本讲的 tests 组织与 CI 配置,做「为组件补测试」与「二次开发规划」的收束练习。

带着综合实践产出的三张表出发——从下一讲起,每精读一个模块,就在表上把它的「一句话职责」改写成「三句话机制」。
