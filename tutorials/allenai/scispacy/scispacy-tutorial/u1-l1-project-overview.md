# 项目概览:scispaCy 是什么,解决什么问题

> 本讲是 scispaCy 学习手册的第一讲。你不需要任何生物医学背景,也不需要预先熟悉 spaCy——我们会从零开始,先建立对项目的整体认识,再为后续深入源码打好地基。本讲以「读文档 + 读关键源码行」为主,不要求你先跑通环境(想立刻动手的读者可以直接跳到第 5 节的综合实践)。

## 1. 本讲目标

学完本讲,你应该能够:

1. **说清 scispaCy 与 spaCy 的关系**:scispaCy 不是从零另造的 NLP 框架,而是「spaCy 引擎的生物医学改装包 + 一批生物医学语料训练出的模型集合」,并能说出它针对科学文本做了哪些增强(分词、断句、词性/句法、实体识别、实体链接)。
2. **在 8 个预训练模型中做出选择**:面对一个具体任务,知道该用 `en_core_sci_sm/md/lg/scibert` 四个「全家桶」中的哪一个,还是 4 个 `en_ner_*` 专用 NER 模型中的哪一个,并能说出理由(词表大小、向量、性能指标、实体类型)。
3. **知道附加组件把结果写在哪**:scispaCy 提供的三个附加管线组件——缩写检测(AbbreviationDetector)、实体链接(EntityLinker)、上下位关系检测(HyponymDetector)——分别把结果写到 `doc._.abbreviations`、`span._.kb_ents`、`doc._.hearst_patterns` 这些扩展属性上。这三个属性名是你之后阅读源码、调试程序时最重要的「路标」。

## 2. 前置知识

### 2.1 什么是 spaCy

[spaCy](https://spacy.io) 是一个非常流行的 Python 工业级 NLP 库。它的核心抽象是**管线(pipeline)**:你把一段文本交给 `nlp` 对象,文本会依次流过一串处理组件,每个组件负责一件事,最后得到一个 `Doc` 对象。

一个典型的 spaCy 管线包括:

| 组件 | 作用 | 产出 |
|:--|:--|:--|
| tokenizer(分词器) | 把字符串切成词(token) | `doc` 里的 `Token` 序列 |
| tagger(词性标注器) | 给每个 token 标词性 | `token.pos_` |
| parser(依存句法分析器) | 分析词与词的语法关系 | `token.dep_`、`token.head` |
| ner(命名实体识别器) | 找出人名、地名、机构名等实体 | `doc.ents`(一组 `Span`) |

几个本讲会反复用到的对象:

- **`Token`**:一个词。`token.text` 是词的文本,`token.pos_` 是词性。
- **`Span`**:文档中一段连续的 token 区间,实体(entity/mention)就是 `Span`。
- **`doc.ents`**:文档中识别出的所有实体,类型是 `Tuple[Span, ...]`。
- **`doc._.xxx` / `span._.xxx`**:spaCy 的**扩展属性(extension attribute)**机制——第三方库可以在 `Doc`/`Span`/`Token` 上注册自己命名空间下的自定义属性,读取时写成 `doc._.xxx`。scispaCy 的附加组件正是靠这个机制暴露结果的(机制细节在 u1-l4 详解,本讲只需要记住「组件把结果写到哪个属性」)。

### 2.2 为什么生物医学文本需要专门的库

通用英文 NLP 模型(比如在新闻、网页语料上训练的模型)拿到生物医学文本上会明显「水土不服」,这在 NLP 里叫**领域漂移(domain shift)**。scispaCy 的论文(见 4.1.3)开篇就指出:很多统计文本模型在领域漂移下表现极差,而生物医学/临床文本处理又恰恰是 NLP 最重要的应用方向之一,却缺少健壮、实用、公开可用的模型。

科学文本难在哪里?几个直观例子:

- 词汇:`hypocretin`(食欲素)、`preprohypocretin` 这类词在通用语料里几乎不出现,通用模型的词表里没有它们,词性标注、依存分析都会跟着出错。
- 格式:生物医学文本充满缩写定义(`Spinal and bulbar muscular atrophy (SBMA)`)、基因名带连字符(`IL-2`)、化学剂量(`5mg`)、上下标和嵌套括号,通用分词和断句规则容易切错。
- 任务:科学文本的核心任务——把文中提到的疾病、基因、药物**链接(linking)到标准知识库条目**——在通用 NLP 里根本没有对应物。

scispaCy 就是针对这三层问题给出的回答:改造分词/断句规则、在生物医学语料上重训词性与句法模型、额外提供实体链接等专用组件。

### 2.3 术语表

初学者可以先把下表过一遍,后文遇到再回来查:

| 术语 | 含义 |
|:--|:--|
| 分词(tokenization) | 把连续文本切成词单元 |
| 词性标注(POS tagging) | 判断每个词的词性(名词、动词……) |
| 依存句法分析(dependency parsing) | 分析「哪个词修饰/支配哪个词」,输出树结构 |
| UAS / LAS | 依存分析的两项指标:无标签附着正确率 / 有标签附着正确率(4.2.2 详解) |
| NER(命名实体识别) | 找出文本中的实体 span 及其类型 |
| mention detection(提及检测) | scispaCy 的特殊叫法:只找「可能是实体的 span」,不判类型 |
| 知识库(KB, Knowledge Base) | 结构化的概念库,如 UMLS;每个概念有唯一编号 |
| CUI(概念唯一标识) | UMLS 中一个概念的 ID,如 `C1839259` |
| TF-IDF | 把文本转成数值向量的经典方法,常用于文本相似度 |
| 近似最近邻(ANN) | 在大规模向量集合里快速找「最相似的 k 个」的索引技术 |
| 上位/下位关系(hypernym/hyponym) | 「是某种」关系:fig trees 是 Keystone plant species 的下位概念 |
| Hearst 模式 | 用 "such as / including" 等句式抽上下位关系的规则方法 |

## 3. 本讲源码地图

本讲涉及的关键文件(全部在仓库根目录下):

| 文件 | 作用 | 本讲关注点 |
|:--|:--|:--|
| [README.md](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md) | 项目门面:定位说明、安装方式、模型清单、附加组件用法与示例、论文引用 | 几乎全部章节 |
| [docs/index.md](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/docs/index.md) | GitHub Pages 首页:模型表、**性能指标表**、训练数据来源 | 性能表与数据来源 |
| [pyproject.toml](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/pyproject.toml) | 包的元数据:名称、描述、Python 版本约束、依赖清单 | 包描述与依赖 |
| [scispacy/abbreviation.py](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/abbreviation.py) | 缩写检测组件(本讲只看注册点与扩展属性) | L154、L182-L183 |
| [scispacy/linking.py](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/linking.py) | 实体链接组件(本讲只看注册点与扩展属性) | L12、L98 |
| [scispacy/hyponym_detector.py](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/hyponym_detector.py) | 上下位关系检测组件(本讲只看注册点与扩展属性) | L8、L47 |
| [scispacy/custom_sentence_segmenter.py](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/custom_sentence_segmenter.py) | 基于 pySBD 的断句组件(本讲只提一句) | L12 |
| [scispacy/version.py](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/version.py) | 源码中的版本号 | 全部 6 行 |

> 提示:本讲刻意**不**深入任何算法实现——分词器在 u2-l1,缩写算法在 u3-l1,链接全链路在 u4。本讲你只需要「认识路牌」,不需要「会修发动机」。

## 4. 核心概念与源码讲解

### 4.1 项目定位与论文引用

#### 4.1.1 概念说明

scispaCy 与 spaCy 的关系,可以用一个比喻说清:

> spaCy 是一台通用发动机;scispaCy 是一套「生物医学改装件」(改装进气 = 换分词规则、重调点火 = 生物医学语料重训的词性/句法模型),外加一批出厂就调校好的整车(8 个预训练模型)。

所以 scispaCy 的仓库内容分成两类:

1. **`scispacy/` Python 包——组件(pipes)的集合**:自定义分词器、断句器、缩写检测器、实体链接器、上下位关系检测器等,这些是可以挂到任何 spaCy 管线上的「改装件」。
2. **模型集合**:`en_core_sci_*` 和 `en_ner_*` 系列模型**不在本仓库代码里**(它们通过 URL 安装,训练工程在本仓库的 `project.yml` 中,见 u5-l2),但训练它们正是这个项目存在的目的。

如果 scispaCy 对你的研究有帮助,官方要求引用其论文 *ScispaCy: Fast and Robust Models for Biomedical Natural Language Processing*(Neumann, King, Beltagy, Ammar, 2019, BioNLP Workshop),并且注明你使用的版本和模型,以便复现。

#### 4.1.2 核心流程

使用 scispaCy 的完整生命周期:

```text
1. 安装库        pip install scispacy
2. 安装模型      pip install <与库版本匹配的模型 wheel URL>
3. 加载          nlp = spacy.load("en_core_sci_sm")
                 └─ 此时管线 = 分词器(已换成 scispaCy 定制版)
                              + 词性标注器(生物医学语料训练)
                              + 依存句法分析器(生物医学语料训练)
                              + 实体识别器(MedMention 语料训练的 mention detector)
4. 可选:挂附加组件
                 nlp.add_pipe("abbreviation_detector")   → 缩写检测
                 nlp.add_pipe("scispacy_linker", ...)    → 实体链接
                 nlp.add_pipe("hyponym_detector", ...)   → 上下位关系
5. 运行          doc = nlp("一段生物医学文本")
6. 读结果        doc / token / span 上读取常规属性与扩展属性
```

一个关键认知:**模型 URL 里的版本号必须和 scispacy 库的版本号一致**。库和模型是配对发布的,升级库之后必须重新下载对应版本的模型(见 4.1.3 中 README 的「Note on upgrading」)。

#### 4.1.3 源码精读

**① 项目的自我定位。** README 开头一句话说明了仓库里有什么:

[README.md:L4-L8](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L4-L8)——这段英文的意思是:本仓库包含「在 spaCy 上处理科学文档的自定义组件(pipes)和模型」,具体有:(a) 在 spaCy 规则分词器之上增加规则的自定义分词器;(b) 在生物医学数据上训练的词性标注器和依存句法分析器;(c) 一个实体 span 检测模型;(d) 另有面向更具体任务的 NER 模型。这正是 4.1.1 的比喻在源码层面的依据。

**② 包的官方描述与依赖。** [pyproject.toml:L6-L9](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/pyproject.toml#L6-L9) 声明了包名 `scispacy` 和一句话描述 "A full SpaCy pipeline and models for scientific/biomedical documents."(用于科学/生物医学文档的完整 spaCy 管线与模型)。

运行时依赖在 [pyproject.toml:L40-L51](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/pyproject.toml#L40-L51):

```toml
dependencies = [
    "spacy>=3.7.0,<3.9.0",
    "scipy",
    "requests>=2.0.0,<3.0.0",
    "conllu",
    # numpy needs to be constrained until spacy and nmslib are rebuilt
    "numpy<2.0",
    "joblib",
    "nmslib>=2.1.2",
    "scikit-learn>=0.20.3",
    "pysbd",
]
```

每一项依赖都对应 scispaCy 的一项能力(中文注释为本文所加,非源码注释):

| 依赖 | 服务的功能 |
|:--|:--|
| `spacy>=3.7.0,<3.9.0` | 一切的基座:管线、Doc/Token/Span 抽象、训练体系 |
| `numpy<2.0`、`scipy` | 数值计算;注释明确说明 numpy 被限到 1.x 是因为 spacy 和 nmslib 尚未适配 numpy 2 |
| `nmslib>=2.1.2` | 实体链接候选生成用的近似最近邻索引库(见 u4-l3) |
| `scikit-learn` | 链接用的 TF-IDF 向量器 |
| `pysbd` | 「Python Sentence Boundary Disambiguation」,断句组件 `pysbd_sentencizer` 的底层(见 u2-l2) |
| `conllu` | 读取 CoNLL-U 格式的句法树库(GENIA 训练数据就用这种格式) |
| `requests` | 下载远程资源(知识库、索引文件都走 [scispacy/file_cache.py](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/file_cache.py),见 u6-l1) |
| `joblib` | 并行与缓存工具 |

**③ 版本配对规则与仓库现状。** [README.md:L60-L61](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L60-L61) 明确写着:升级 `scispacy` 后需要重新下载模型,下载链接里必须包含你手头 scispacy 的版本号。而 [scispacy/version.py:L1-L6](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/version.py#L1-L6) 显示源码当前版本号是 `0.6.2`:

```python
_MAJOR = "0"
_MINOR = "6"
_REVISION = "2"

VERSION_SHORT = "{0}.{1}".format(_MAJOR, _MINOR)
VERSION = "{0}.{1}.{2}".format(_MAJOR, _MINOR, _REVISION)
```

需要如实指出一个仓库现状:本讲所基于的 HEAD 上,README 模型表里的下载链接仍指向 `v0.5.4` 的 wheel(如 [README.md:L22](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L22) 的示例链接),与源码版本号 0.6.2 并不一致(哪组 URL 与你安装的库版本匹配,**待本地验证**,以你安装时 README 当前给出的链接为准)。类似地,[pyproject.toml:L39](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/pyproject.toml#L39) 要求 `requires-python = ">=3.9,<3.13"`,而 README 第 27 行还写着「Python 3.6 及以上」——遇到文档与包元数据冲突时,以 `pyproject.toml` 为准,因为它是 pip 安装时真正读取的文件。

**④ 论文引用。** [README.md:L309-L330](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L309-L330) 给出了完整的 BibTeX 条目(作者 Neumann、King、Beltagy、Ammar,BioNLP Workshop 2019,DOI `10.18653/v1/W19-5034`),并要求注明使用的版本和模型以便复现。写论文时直接复制这一段即可。

#### 4.1.4 代码实践

**实践:给依赖清单画一张「依赖 → 功能」地图(源码阅读型实践,无需安装)**

1. **实践目标**:通过依赖清单反推项目能力版图,验证 4.1.1 中「scispaCy = 分词/断句改造 + 统计模型 + 链接组件」的认知。
2. **操作步骤**:
   - 打开 [pyproject.toml:L40-L51](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/pyproject.toml#L40-L51),把 9 项依赖抄到一张表里。
   - 对每项依赖,先**自己猜**它服务的功能,再在仓库里检索验证(例如用检索工具搜 `import nmslib`、`from sklearn` 出现在哪个文件,从而确认依赖的落点)。
3. **需要观察的现象**:每个 `import` 语句出现在哪个模块——你会发现 `nmslib`/`sklearn` 只出现在 `candidate_generation.py`(链接),`pysbd` 只出现在 `custom_sentence_segmenter.py`(断句),印证「一个依赖对应一个组件」的结构。
4. **预期结果**:得到一张与 4.1.3 ② 中表格等价的对照表;并能回答「如果只想要缩写检测,不想要实体链接,理论上哪些重依赖其实用不上?」(答案:`nmslib`、`scikit-learn`、`scipy` 都只为链接链路服务。)

#### 4.1.5 小练习与答案

**练习 1**:为什么说「scispaCy 是 spaCy 的扩展,而不是 spaCy 的替代品」?

**参考答案**:因为 scispaCy 完全构建在 spaCy 之上——`pyproject.toml` 把 `spacy` 列为第一依赖;scispaCy 的组件通过 spaCy 的 `@Language.factory` 机制注册、通过 `nlp.add_pipe` 挂载;模型加载也用标准 `spacy.load`。scispaCy 没有自己的 `Doc`/`Token` 抽象,它做的是「换规则、换语料、加组件」。

**练习 2**:安装 scispacy 0.6.x 之后,直接加载以前下载的 v0.5.4 模型 wheel,可能发生什么?依据是什么?

**参考答案**:依据 [README.md:L60-L61](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L60-L61)「升级库后必须重新下载与库版本匹配的模型」,版本不配对可能导致加载失败或行为异常;正确做法是下载链接版本号与已装库一致的模型。

**练习 3**:`pyproject.toml` 中 `numpy<2.0` 旁边那行英文注释说了什么?它体现了什么工程习惯?

**参考答案**:注释说「numpy 需要被约束,直到 spacy 和 nmslib 重新构建(适配 numpy 2)」。它体现的工程习惯是:给每条非常规的版本约束**留下原因说明**,让后来者知道何时可以解除约束。(这个兼容性话题在 u6-l3 还会展开。)

### 4.2 预训练模型清单

#### 4.2.1 概念说明

scispaCy 一共发布 **8 个模型**,分两族(完整表格见 [README.md:L76-L86](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L76-L86)):

**第一族:`en_core_sci_*`——完整管线(4 个)**

这类模型是一条「全家桶」管线:分词器 + 词性标注器 + 依存句法分析器 + 实体识别器,加载即可用 `nlp(text)` 得到全套结果。四者的区别是**体量与精度**:

| 模型 | 词表规模 | 词向量 | 特点 |
|:--|:--|:--|:--|
| `en_core_sci_sm` | ~100k | 无 | 最轻量,快速上手/ CPU 推理首选 |
| `en_core_sci_md` | ~360k | 50k | 中等,带词向量 |
| `en_core_sci_lg` | ~785k | 600k | 大词表大向量,精度与体量兼顾 |
| `en_core_sci_scibert` | ~785k | — | 用 `allenai/scibert-base` 作 transformer,精度最高,官方建议配 GPU |

**第二族:`en_ner_*`——专用 NER 模型(4 个)**

这类模型**只做命名实体识别**(在专用语料上训练),适合「我只要某一类实体」的任务。四者按训练语料区分,实体类型各不相同(完整表格见 [docs/index.md:L43-L48](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/docs/index.md#L43-L48)):

| 模型 | 训练语料 | 实体类型 |
|:--|:--|:--|
| `en_ner_craft_md` | CRAFT | GGP、SO、TAXON、CHEBI、GO、CL(基因/序列本体/物种/化学/基因本体/细胞系等) |
| `en_ner_jnlpba_md` | JNLPBA | DNA、CELL_TYPE、CELL_LINE、RNA、PROTEIN |
| `en_ner_bc5cdr_md` | BC5CDR | DISEASE、CHEMICAL(只有两类,聚焦疾病与化学物) |
| `en_ner_bionlp13cg_md` | BIONLP13CG | 16 类细胞生物学实体(AMINO_ACID、CANCER、CELL、ORGAN、TISSUE 等) |

> 注意两族模型 NER 的本质区别:`en_core_sci_*` 内置的实体识别器是一个 **mention detector(提及检测器)**,输出的是「可能是实体的 span」且**没有类型标签**;`en_ner_*` 输出的才是**带类型标签**的传统 NER 结果。文档 [docs/index.md:L71-L87](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/docs/index.md#L71-L87) 对此有明确说明,并展示了 `en_core_sci_sm` 的输出——实体列表里甚至包含 `accumulate` 这样的动词,因为「任何在 UMLS 中可能是实体的 span」都会被召回。这一点在综合实践中会被你亲眼验证。

#### 4.2.2 核心流程

**如何为任务选模型?** 按下面的问题流走:

```text
你的任务需要什么输出?
├── 只需要实体(带类型)
│     ├── 疾病/化学物          → en_ner_bc5cdr_md
│     ├── 基因/蛋白质/DNA/RNA  → en_ner_jnlpba_md
│     ├── 基因本体/细胞系等    → en_ner_craft_md
│     └── 细胞生物学 16 类     → en_ner_bionlp13cg_md
├── 需要分词/词性/句法(± 实体 span)
│     ├── 追求最高精度(有 GPU) → en_core_sci_scibert
│     └── CPU / 快速原型       → en_core_sci_sm(轻)或 md/lg(更准)
└── 还要把实体链接到知识库
      → 先选一个能产出 doc.ents 的模型,再挂 scispacy_linker(见 4.3)
```

**怎么读懂性能表?** [docs/index.md:L31-L40](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/docs/index.md#L31-L40) 给出了完整管线的指标,以 `en_core_sci_scibert` 一行为例:UAS 92.12、LAS 90.58、POS 98.18、Mentions (F1) 67.70、Web UAS 92.58。各列含义:

- **UAS**(Unlabelled Attachment Score):依存分析中,弧的「箭头指向」(head)判断正确的 token 占比;
- **LAS**(Labelled Attachment Score):head **和**关系标签都对才算对,所以 LAS ≤ UAS;
- **POS**:词性标注准确率;
- **Mentions (F1)**:内置 mention detector 的实体识别 F1 值;
- **Web UAS**:在**普通网页文本**上的 UAS——衡量「出了生物医学领域还能不能用」的鲁棒性指标。

其中 F1 是精确率 \( P \) 与召回率 \( R \) 的调和平均:

\[
F_1 = \frac{2 \cdot P \cdot R}{P + R}
\]

读完表格你能得出两个结论:(1) 官方声称模型依存分析性能与已发表的 SOTA 相差 3% 以内、词性准确率相差 0.4% 以内([docs/index.md:L33](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/docs/index.md#L33));(2) scibert 版在句法上明显最强(sm/md/lg 差距较小),但 mention F1 反而略低于 md/lg——「最贵 ≠ 每项都最好」,选型要按指标对齐任务。

**这些数字从哪来?** [docs/index.md:L101-L111](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/docs/index.md#L101-L111) 列出了训练数据来源,这直接解释了模型的特长:GENIA 1.0 生物医学树库(词性/句法)、PubMed Central 开放获取子集上训练的 word2vec 词向量(`md`/`lg` 的向量)、MedMention 实体链接数据集(mention detector)、Ontonotes 5.0(混入通用语料以保持域外鲁棒性,即「Web UAS」不崩的原因)。

#### 4.2.3 源码精读

**① 模型总表。** [README.md:L76-L86](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L76-L86) 是 8 个模型的权威清单,含每个模型的下载 URL(4.2.1 的两张表即由它翻译整理而来)。[docs/index.md:L18-L28](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/docs/index.md#L18-L28) 是同一张表在文档站点的版本,内容一致。

**② 性能指标表。** [docs/index.md:L35-L40](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/docs/index.md#L35-L40)(完整管线)与 [docs/index.md:L43-L48](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/docs/index.md#L43-L48)(NER 模型,含各模型的实体类型清单)是选型时唯一需要反复看的两张表。

**③ mention detector 的行为说明。** [docs/index.md:L71-L87](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/docs/index.md#L71-L87) 在示例旁明确注释:输出的实体「没有类型(不像 spaCy 常规 NER),更泛化(例如包含动词)——它们是任何在 UMLS 这个大型生物医学库中可能是实体的 span」。这段注释是理解 `en_core_sci_*` 实体输出的关键,也是第 5 节综合实践中对比两个模型差异的理论依据之一。

#### 4.2.4 代码实践

**实践:三个场景的模型选型(阅读 + 决策实践)**

1. **实践目标**:不看答案先自己选,再对照依据,训练「按指标和实体类型选模型」的能力。
2. **操作步骤**:对下面三个场景,分别从 8 个模型中选出 1 个,并在 [README.md:L76-L86](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L76-L86) 与 [docs/index.md:L43-L48](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/docs/index.md#L43-L48) 中找到支撑你选择的行:
   - 场景 A:在一台没有 GPU 的服务器上,给 10 万篇 PubMed 摘要做分词、词性和句法分析。
   - 场景 B:从药物不良事件报告中抽取「疾病」和「化学物质(药物成分)」两类实体,并要求实体带类型。
   - 场景 C:研究基因功能注释,需要最好的句法分析精度,有一张闲置的 GPU 卡。
3. **需要观察的现象**:你写下的理由里是否引用了具体指标(如 UAS、F1)或实体类型清单——凡是能引用的,都是可复现的依据。
4. **预期结果**(参考答案):
   - 场景 A → `en_core_sci_sm`:无 GPU、批量大数据,sm 无向量、体量最小;若追求更高句法精度可换 `md`(UAS 89.18 → 90.08)。
   - 场景 B → `en_ner_bc5cdr_md`:需要「带类型」的实体,而完整管线的 mention detector 不带类型;BC5CDR 的类型恰是 DISEASE、CHEMICAL。
   - 场景 C → `en_core_sci_scibert`:句法最强(UAS 92.12、LAS 90.58),README 标注建议用 GPU。

#### 4.2.5 小练习与答案

**练习 1**:`en_core_sci_sm` 和 `en_core_web_sm`(spaCy 官方通用小模型)名字都带 `sm`,它们的核心差异是什么?

**参考答案**:结构相同(small 体量),差异在**训练数据**:词表(~100k 生物医学词汇 vs 通用词汇)、词性/句法模型(GENIA 生物医学树库 vs 通用树库)、NER(MedMention mention detector vs OntoNotes 类型 NER),且 scispaCy 模型内置定制分词器。一句话:`sm/md/lg` 描述的是**体量**,`sci` 描述的是**领域**。

**练习 2**:为什么 `en_core_sci_scibert` 的 Mentions (F1) 只有 67.70,反而低于 `en_core_sci_lg` 的 68.98,这矛盾吗?

**参考答案**:不矛盾。scibert 增强的是 transformer 编码器,主要提升句法/词性(UAS 92.12 对 89.97);mention detection 的 F1 由各自的 NER 组件训练决定,换更强的底层编码器并不保证每个下游任务都提升。选型应对着任务需要的指标列选,而不是默认「最贵的最好」。

**练习 3**:想判断 `en_ner_craft_md` 是否适合你的任务,最快的方法是什么?

**参考答案**:查 [docs/index.md:L45](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/docs/index.md#L45) 它的实体类型清单(GGP、SO、TAXON、CHEBI、GO、CL)与 F1(78.01),和你的目标实体类型对得上、且 F1 达到要求就可用;类型对不上就直接排除,不必安装。

### 4.3 附加组件总览

#### 4.3.1 概念说明

除了随模型发布的「内置增强」,scispaCy 还提供三个**需要手动 `add_pipe` 挂载**的管线组件。它们各自解决一类通用 NLP 完全不处理的问题:

| 组件 | factory 注册名 | 解决什么问题 | 结果写在哪 | 结果类型 |
|:--|:--|:--|:--|:--|
| 缩写检测 AbbreviationDetector | `"abbreviation_detector"` | 找出 `长式 (ABBR)` 模式的缩写及其全称定义 | `doc._.abbreviations`、`span._.long_form` | `List[Span]`;每个缩写 span 上挂 `Span` 类型的长式 |
| 实体链接 EntityLinker | `"scispacy_linker"` | 把 `doc.ents` 里的实体映射到知识库(UMLS/MeSH/RxNorm/GO/HPO)的概念 ID | `span._.kb_ents` | `List[Tuple[concept_id, score]]` |
| 上下位关系检测 HyponymDetector | `"hyponym_detector"` | 用 Hearst 句式("such as" 等)抽「上下位概念对」 | `doc._.hearst_patterns` | `List[Tuple[关系规则, 上位 Span, 下位 Span]]` |

**能力边界(重要)**——知道组件「不做什么」,和知道它做什么同样重要:

- **缩写检测**只认「括号定义」模式(Schwartz & Hearst, 2003 算法):只处理 `Spinal and bulbar muscular atrophy (SBMA)` 这种长式紧邻括号缩写的写法;文中从未给出定义的缩写、非标准写法都检测不到。它也**不会合并或替换**原文 span([scispacy/abbreviation.py:L165](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/abbreviation.py#L165) 的类文档字符串明确说明 "does not replace the spans, or merge them")。
- **实体链接**目前**只是字符串相似度检索**——用字符 3-gram TF-IDF 向量在知识库里找最近邻([scispacy/linking.py:L25-L26](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/linking.py#L25-L26) 类文档明确写着 "just compares string similarity"),不是基于上下文的语义消歧;它**依赖 `doc.ents` 已经有实体**,自己不产实体。另外,链接 UMLS 需要下载约 1GB 数据([README.md:L183-L184](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L183-L184))。
- **上下位关系检测**是纯规则的 Matcher 模式匹配: precision 高、recall 低;`extended=True` 会启用扩展模式集,「召回换精度」([README.md:L237](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L237))。

组件之间还有**协作关系**:EntityLinker 的 `resolve_abbreviations=True` 参数会消费 AbbreviationDetector 的结果——链接时把缩写替换成它的长式再检索([README.md:L146-L149](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L146-L149)),前提是管线里已经挂了缩写检测器。这是后续 u4-l4 精读的内容。

#### 4.3.2 核心流程

三个组件挂入管线后,一次 `nlp(text)` 的数据流:

```text
text
 └→ [模型自带组件] 分词 → 词性 → 句法 → NER/mention detection
       └→ 产出 doc.ents(一组 Span)                      ← EntityLinker 的输入
 └→ [abbreviation_detector] Matcher 扫描 "长式 (ABBR)" 括号模式
       └→ 写 doc._.abbreviations = [SBMA@33, SBMA@6, AR@29 ...]
       └→ 每个缩写 Span 上写 span._.long_form = 对应长式 Span
 └→ [scispacy_linker] 对每个 doc.ents 里的实体 span:
       (可选)先用长式替换缩写 → 字符3-gram TF-IDF → ANN 检索知识库
       └→ 写 span._.kb_ents = [(C1839259, 0.93), (C0541794, 0.89), ...]
 └→ [hyponym_detector] Matcher 扫描 "such as / including" 等 Hearst 句式
       └→ 写 doc._.hearst_patterns = [('such_as', 上位Span, 下位Span), ...]
```

注意数据写回的**位置**规律:`doc.ents` 是 spaCy 原生属性,而三个组件的结果全部通过 `set_extension` 注册的扩展属性(`._.xxx`)暴露——这是 spaCy 官方推荐的第三方组件写结果方式,可以避免污染原生命名空间。机制原理(factory 注册、扩展属性生命周期)在 u1-l4 专门讲解,本讲记住结论即可。

#### 4.3.3 源码精读

**① 缩写检测组件的注册与扩展属性。** [scispacy/abbreviation.py:L154-L156](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/abbreviation.py#L154-L156) 用 `@Language.factory("abbreviation_detector")` 把类注册成可 `add_pipe` 的组件:

```python
@Language.factory("abbreviation_detector")
class AbbreviationDetector:
```

[scispacy/abbreviation.py:L182-L186](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/abbreviation.py#L182-L186)——组件初始化时注册两个扩展属性,并配置了一个「括号模式」Matcher(这行直接印证了 4.3.1 说的能力边界:只认括号定义):

```python
Doc.set_extension("abbreviations", default=[], force=True)
Span.set_extension("long_form", default=None, force=True)

self.matcher = Matcher(nlp.vocab)
self.matcher.add("parenthesis", [[{"ORTH": "("}, {"OP": "+"}, {"ORTH": ")"}]])
```

**② 实体链接组件的注册与扩展属性。** [scispacy/linking.py:L12-L13](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/linking.py#L12-L13) 注册 factory 名 `"scispacy_linker"`;其类文档字符串([scispacy/linking.py:L28-L30](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/linking.py#L28-L30))写明了结果属性的结构——`List[Tuple[str, float]]`,即 `(概念ID, 分数)` 列表。[scispacy/linking.py:L98](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/linking.py#L98) 一行完成属性注册,注意它写在 **Span** 上(因为链接的对象是实体 span):

```python
Span.set_extension("kb_ents", default=[], force=True)
```

[scispacy/linking.py:L18-L23](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/linking.py#L18-L23) 的文档字符串列出了 5 个内置知识库(`umls`/`mesh`/`rxnorm`/`go`/`hpo`),与 [README.md:L135-L141](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L135-L141) 一致:UMLS(约 300 万概念)、MeSH(约 3 万,注意其 ID 体系与其他 KB 不同)、RxNorm(约 10 万临床药名)、GO(约 6.7 万基因功能)、HPO(约 1.6 万人类表型异常)。查询概念详情用 `linker.kb.cui_to_entity[concept_id]`([scispacy/linking.py:L32-L34](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/linking.py#L32-L34))。

**③ 上下位关系组件的注册与扩展属性。** [scispacy/hyponym_detector.py:L8-L16](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/hyponym_detector.py#L8-L16) 注册 factory 名 `"hyponym_detector"`,文档字符串给出结果结构:

```python
@Language.factory("hyponym_detector")
class HyponymDetector:
    """
    A spaCy pipe for detecting hyponyms using Hearst patterns.
    This class sets the following attributes:

    - `Doc._.hearst_patterns`: A List[Tuple[str, Span, Span]] corresonding to
       the matching predicate, extracted general term and specific term
       that matched a Hearst pattern.
```

[scispacy/hyponym_detector.py:L47](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/hyponym_detector.py#L47) 注册 Doc 级属性:`Doc.set_extension("hearst_patterns", default=[], force=True)`;紧随其后的 L49-L54 把 `BASE_PATTERNS`(及可选的 `EXTENDED_PATTERNS`)逐条加入 Matcher——「纯规则」三个字在源码里的样子。[scispacy/hyponym_detector.py:L41-L43](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/hyponym_detector.py#L41-L43) 就是 `extended=True` 的开关逻辑。

**④ 顺带一提:断句组件是另一种注册形态。** [scispacy/custom_sentence_segmenter.py:L12](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/custom_sentence_segmenter.py#L12) 用的是 `@Language.component("pysbd_sentencizer")`——函数式组件,与上面三个类式组件(`@Language.factory`)是两种注册方式;它的结果不写扩展属性,而是直接影响 `doc.sents`(u1-l4 与 u2-l2 展开)。

#### 4.3.4 代码实践

**实践:填写「组件 → 属性」对照表,并跑通官方缩写示例**

1. **实践目标**:亲手在源码里验证 4.3.1 的表格,把「组件输出在哪」焊进肌肉记忆。
2. **操作步骤**:
   - 第一步(无需安装):打开 [scispacy/abbreviation.py:L182-L183](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/abbreviation.py#L182-L183)、[scispacy/linking.py:L98](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/linking.py#L98)、[scispacy/hyponym_detector.py:L47](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/hyponym_detector.py#L47),填写四列对照表:组件名 / factory 注册名 / 扩展属性写在 Doc 还是 Span / 属性名。
   - 第二步(完成第 5 节安装后可选):把 [README.md:L101-L118](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L101-L118) 的 AbbreviationDetector 官方示例原样运行。
3. **需要观察的现象**:第二步中同一个缩写 `SBMA` 出现**两次**(文档中出现两次),两次都被列入 `doc._.abbreviations` 且都指向同一个长式——这说明组件不仅处理定义点,还会把定义回填给全文后续出现处;对比 `(33, 34)` 与 `(6, 7)` 两个位置的不同。
4. **预期结果**:第一步得到与 4.3.1 表格一致的对照表;第二步输出与 [README.md:L120-L123](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L120-L123) 记录的官方输出一致(`SBMA`、`AR` 两个缩写及其长式)。若你的输出与官方示例不同,先检查模型与库版本是否匹配(见 4.1.3 ③)。运行环境的实际输出**待本地验证**。

#### 4.3.5 小练习与答案

**练习 1**:为什么 EntityLinker 的属性注册在 `Span` 上,而 HyponymDetector 的注册在 `Doc` 上?

**参考答案**:链接的输入是单个实体(一个 `doc.ents` 里的 Span),结果(候选概念列表)自然属于那个实体,所以 `kb_ents` 挂在 Span 上;上下位关系是一对概念的关系,不属于任何一个既有实体 span,而属于整篇文档,所以 `hearst_patterns` 挂在 Doc 上。(见 [scispacy/linking.py:L98](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/linking.py#L98) 与 [scispacy/hyponym_detector.py:L47](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/hyponym_detector.py#L47)。)

**练习 2**:一段文本里出现了 `SBMA`,但全文从未写过 `Spinal and bulbar muscular atrophy (SBMA)`,AbbreviationDetector 能给出它的全称吗?为什么?

**参考答案**:不能。组件靠括号定义模式(Matcher 模式 `("(", "+", ")")`,[scispacy/abbreviation.py:L186](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/abbreviation.py#L186))找到「长式 + 括号缩写」的定义点,再回填全文;没有定义点就没有长式来源。要补全这类缩写,需要外部的缩写词典或知识库(例如把 UMLS 的 alias 表当作缩写字典)。

**练习 3**:有人抱怨「scispaCy 的链接器把实体链到了错误概念」。结合 4.3.1 的能力边界,给出两条可能的改进方向。

**参考答案**:(1) 它本质是字符串相似度检索([scispacy/linking.py:L25-L26](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/linking.py#L25-L26)),不做上下文消歧——可以调 `threshold`/`no_definition_threshold`/`filter_for_definitions` 等参数(参数语义见 [README.md:L146-L163](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L146-L163))先控住低分候选;(2) 换更小更干净的 KB(如 MeSH 约 3 万概念,比 UMLS 300 万歧义少),或用 `resolve_abbreviations=True` 先把缩写展开成长式再链接,降低短字符串的误配率。

## 5. 综合实践

**任务:安装 scispaCy + en_core_sci_sm,与通用模型 en_core_web_sm 同场对比,记录并解释至少 3 处差异。**

这是本讲的主实践,把 4.1(版本配对)、4.2(两族模型的本质差异)、4.3(扩展属性)全部串起来。

### 5.1 实践目标

- 走通「装库 → 装模型 → 跑管线」最小闭环;
- 亲眼验证 4.2.1 的论断:`en_core_sci_*` 的实体是「无类型、更泛化的 mention」,而通用模型输出「带类型」的实体;
- 学会用训练数据来源(4.2.2)解释两个模型的行为差异。

### 5.2 操作步骤

**第 1 步:建隔离环境**(README 强烈建议,[README.md:L25-L26](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L25-L26);Python 版本以 `pyproject.toml` 的 `>=3.9,<3.13` 为准):

```bash
mamba create -n scispacy python=3.10   # 或 python -m venv .venv && source .venv/bin/activate
mamba activate scispacy
```

**第 2 步:两步安装**(顺序与命令来自 [README.md:L13-L23](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L13-L23)):

```bash
pip install scispacy
pip install <en_core_sci_sm 的下载 URL,取 README 模型表中与你安装的库版本一致的链接>
```

**第 3 步:再装一个通用对照模型**(通用 spaCy 命令,非 scispaCy 仓库内容,示例命令):

```bash
python -m spacy download en_core_web_sm
```

**第 4 步:编写对比脚本。** 以下为**示例代码**(非项目源码),测试文本取自 [README.md:L111-L114](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L111-L114) 的官方示例句:

```python
# compare_models.py —— 示例代码(非项目源码)
import spacy

text = ("Spinal and bulbar muscular atrophy (SBMA) is an inherited motor neuron disease "
        "caused by the expansion of a polyglutamine tract within the androgen receptor (AR). "
        "SBMA can be caused by this easily.")

for name in ["en_core_sci_sm", "en_core_web_sm"]:
    nlp = spacy.load(name)
    doc = nlp(text)
    print(f"===== {name} =====")
    print("--- 分词 ---")
    print(" | ".join(t.text for t in doc))
    print("--- 词性(只打印前 20 个 token) ---")
    for t in doc[:20]:
        print(f"{t.text!r:30s} {t.pos_}")
    print("--- 实体 ---")
    for ent in doc.ents:
        print(f"{ent.text!r:40s} label={ent.label_!r}")
```

**第 5 步:运行并把差异抄进下面的记录表**(至少 3 行):

| # | 差异点 | en_core_sci_sm 的表现 | en_core_web_sm 的表现 | 我的解释 |
|:--|:--|:--|:--|:--|
| 1 | (例:实体数量/类型) | | | |
| 2 | (例:某个连字符词的切分) | | | |
| 3 | (例:领域词的词性) | | | |

### 5.3 需要观察的现象

重点盯三类差异(与 4.2.2 的数据来源一一对应):

1. **实体差异**:哪个模型能认出 `Spinal and bulbar muscular atrophy`、`androgen receptor` 这类生物医学 span?各自的 `label_` 是什么——sci 模型的实体有没有类型标签?
2. **分词差异**:连字符词、领域长词(如 `polyglutamine`)是否被切成不同数量/不同边界的 token?——sci 模型内置的是 scispaCy 定制分词器(README L6-L8,细节在 u2-l1),web 模型用 spaCy 默认分词器。
3. **词性差异**:领域词(如 `receptor`、`tract`)在两个模型下的 `pos_` 是否不同?——词性模型训练数据不同(GENIA 生物医学树库 vs 通用树库,见 [docs/index.md:L106](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/docs/index.md#L106))。

### 5.4 预期结果

- **可从文档预知的部分**:docs/index.md 记录了 `en_core_sci_sm` 在另一段生物医学文本([docs/index.md:L58-L64](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/docs/index.md#L58-L64))上的官方示例输出([docs/index.md:L76-L87](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/docs/index.md#L76-L87)):识别出一批无类型、泛化的 mention(含 `immunosuppressive activity` 这样的动宾 span)。据此可预期:sci 模型在你的文本上也会产出多个生物医学 span 且 `label_` 大多为空/无意义;web 模型按 OntoNotes 类型体系输出,生物医学 span 大概率识别不全,但能给出 PERSON/DATE 之类的类型。
- **必须本地验证的部分**:两个模型在这段 SBMA 文本上的**具体** token 序列、实体清单与词性标注,本讲没有仓库内的记录可引用,标注为**待本地验证**——这正是你要填进记录表的内容。
- **解释模板**(把你观察到的差异归因到训练数据):实体差异 → MedMention mention detector vs OntoNotes NER;词表差异 → ~100k 生物医学词表 vs 通用词表;分词差异 → 定制分词器 vs 默认分词器;词性差异 → GENIA vs 通用树库。
- **排错提示**:若 `spacy.load("en_core_sci_sm")` 报找不到模型,回到 4.1.3 ③ 检查「库版本与模型 wheel 版本是否一致」;若想免安装快速体验,可先玩官方在线 demo([README.md:L10](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L10),注意其运行的是旧版本)。

## 6. 本讲小结

- **scispaCy = spaCy 的生物医学改装包**:不重造框架,而是在 spaCy 之上提供定制组件 + 在生物医学语料上训练的 8 个模型;论文为 Neumann et al., BioNLP 2019,使用时须引用并注明版本。
- **两族模型**:`en_core_sci_sm/md/lg/scibert` 是完整管线(sm→scibert 体量与精度递增),`en_ner_craft/jnlpba/bc5cdr/bionlp13cg_md` 是带类型标签的专用 NER;选型看 [docs/index.md:L35-L48](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/docs/index.md#L35-L48) 的指标与实体类型清单。
- **完整管线的实体是无类型的 mention**(可能含动词),这是它与 `en_ner_*`、与通用模型 NER 的本质区别。
- **三个附加组件的结果位置**:缩写检测写 `doc._.abbreviations` + `span._.long_form`;实体链接写 `span._.kb_ents`(`(概念ID, 分数)` 列表);上下位检测写 `doc._.hearst_patterns`。这些属性都通过 `set_extension` 注册,是阅读源码时的路标。
- **能力边界**:缩写检测只认括号定义模式;实体链接是字符串相似度检索且依赖已有 `doc.ents`、UMLS 需下载约 1GB;上下位检测是纯规则、高精确低召回。
- **版本配对规则**:模型 URL 中的版本号必须与 scispacy 库版本一致;文档与 `pyproject.toml` 冲突时以 `pyproject.toml` 为准。

## 7. 下一步学习建议

- **下一讲(u1-l2)「安装与首次运行」**:本讲的综合实践只用了 README 的最简安装路径;下一讲会系统讲解 `pyproject.toml` 的版本约束、`requirements.in`/`Dockerfile` 的可复现环境搭建,并写出你的第一个稳定运行脚本。
- **再下一讲(u1-l3)「仓库结构与代码地图」**:把 `scispacy/` 包里每个模块的职责画成地图,你会知道分词器、链接器、数据工具分别住在哪个文件。
- **u1-l4「spaCy 管线与自定义组件机制」**:本讲反复出现的 `@Language.factory`、`set_extension`、`add_pipe` 将在那讲被彻底拆解——它是读懂 scispaCy 全部源码的前置课,请勿跳过。
- **提前预告主线**:u2(预处理:定制分词器与断句)→ u3(规则式抽取:缩写与 Hearst 模式)→ u4(实体链接五连讲)→ u5(训练数据与模型生产)→ u6(缓存、测试与二次开发)。
- **本讲随手可读的补充材料**:[README.md:L261-L306](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L261-L306) 的 pyobo 扩展示例(把 HGNC 基因库接进 scispaCy),可以先感受「自定义知识库」这条 u4-l5 才展开的路。
