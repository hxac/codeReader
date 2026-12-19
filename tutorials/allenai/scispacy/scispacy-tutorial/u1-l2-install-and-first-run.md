# 安装与首次运行:从零跑通第一条管线

> 本讲是 scispaCy 学习手册的第二讲。上一讲(u1-l1)你已经认识了 scispaCy 的定位、8 个模型和三个附加组件,并且已经知道了「模型 URL 版本必须与库版本配对」这条规则——本讲把这句话拆开:为什么是两步安装、配对在源码里的证据是什么、`pip install` 背后发生了什么,最后带你写出第一个稳定运行的脚本 `first_run.py`。本讲是全书「动手密度」最高的一讲,建议边读边在终端里跟着敲。

## 1. 本讲目标

学完本讲,你应该能够:

1. **独立完成两步安装**:在隔离的虚拟环境里先 `pip install scispacy`(装库),再 `pip install <模型 URL>`(装模型),并**解释为什么模型必须从 URL 装、为什么版本要配对**——能拿出仓库里的源码证据,而不是背结论。
2. **看懂 pyproject.toml 这份「合同」**:能说出 `requires-python` 和每条依赖约束(spacy、numpy、nmslib、pysbd 等)各管什么、哪些约束是有历史原因的,并能把每条依赖对应到具体源码文件的 `import` 落点。
3. **看懂官方开发环境**:能逐行解释 `requirements.in` 与 `Dockerfile` 如何组合出一个可复现的实验环境,理解 Docker 分层缓存为什么要求「代码最后拷贝」。
4. **跑通第一条管线**:写下并运行你的第一个 scispaCy 脚本,打印分词、词性与实体,并知道如何排查安装类故障。

## 2. 前置知识

### 2.1 隔离环境与 pip 的三种安装姿势

**为什么必须用隔离环境?** scispaCy 对 `spacy`、`numpy`、`scipy` 都有较窄的版本窗口(见 4.2)。如果装在系统 Python 里,很容易与你机器上其他项目的版本互相「顶翻」。官方 README 开篇就强烈建议使用隔离环境([README.md:L25-L26](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L25-L26))。常见的三种做法:

| 工具 | 命令示例 | 特点 |
|:--|:--|:--|
| `venv`(Python 自带) | `python -m venv .venv && source .venv/bin/activate` | 最轻,只隔离 Python 包 |
| `conda` / `mamba` | `mamba create -n scispacy python=3.10` 后 `mamba activate scispacy` | 连 Python 版本一起隔离,官方 README 用的是它 |
| Docker | `docker build -t scispacy .` | 连系统层(编译工具链)一起隔离,见 4.3 |

**pip 的三种安装姿势**(本讲三种都会用到):

1. `pip install <PyPI 包名>`——从 PyPI 安装发布的库,例如 `pip install scispacy`;
2. `pip install <URL>`——从网络地址直接安装一个 Python 包,scispaCy 的模型就是这么装的(为什么不给模型一个 PyPI 包名?见 4.1.1);
3. `pip install -r <文件>`——按清单批量安装,例如 Dockerfile 里的 `pip install -r requirements.in`。

### 2.2 依赖声明文件:一份「合同」与一份「清单」

现代 Python 项目通常有两类「我需要什么」的声明文件,职责不同,初学者最容易混淆:

- **pyproject.toml——发布「合同」**。声明包名、支持的 Python 版本(`requires-python`)、运行时依赖清单(`dependencies`)。`pip install scispacy` 时,pip **真的会执行**这份合同:Python 版本不满足直接拒绝安装,依赖版本也按这里写的窗口解析。这是用户视角唯一的权威文件。
- **requirements.in——开发环境「购物清单」**。它不是发布信息,而是「维护这个仓库的人需要装什么」:测试工具、发布工具、训练数据工具都在里面。仓库用 Dockerfile 把这份清单变成一个可复现的实验环境(见 4.3)。

**版本约束的读法**:`"spacy>=3.7.0,<3.9.0"` 表示「大于等于 3.7.0 且小于 3.9.0」的任意版本;`; python_version < '3.11'` 是**环境标记**(marker),表示这条约束只在指定 Python 版本下生效——阅读历史代码时会大量遇到它(本讲 4.2/4.3 都有真实例子)。

### 2.3 Docker 镜像、分层与缓存

Docker 构建镜像(build)时,会**按 Dockerfile 的指令顺序逐层执行,每层生成一个缓存**。下次 rebuild 时,从第一条**发生变化**的指令开始,之后所有层都要重新执行,之前的层直接复用缓存。因此写 Dockerfile 的黄金法则:**越常改动的内容越往后放**。scispaCy 的 Dockerfile 在源码拷贝处专门留了一行注释解释这一点([Dockerfile:L25-L27](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/Dockerfile#L25-L27)),我们会在 4.3.3 精读它。

### 2.4 术语速查表

| 术语 | 含义 |
|:--|:--|
| 虚拟环境(virtualenv / venv / conda env) | 一个独立的 Python 包安装空间,避免版本冲突 |
| wheel / 源码包(sdist) | Python 包的两种发布形态;wheel 是预构建产物,装得快;源码包需要本机构建 |
| 依赖解析 | pip 在所有约束的交集里挑出一套互相兼容的版本组合 |
| 环境标记(marker) | `; python_version < '3.11'` 这类条件,让一条依赖只在特定环境生效 |
| 镜像(image) / 分层(layer) | Docker 的可执行快照;image 由一层层只读的执行记录叠加而成 |
| 缓存击穿(cache busting) | 某层内容变化导致其后所有缓存层失效、必须重建 |
| CUI / KB / mention detector | 上一讲已讲过:概念唯一标识 / 知识库 / 无类型实体提及检测 |

## 3. 本讲源码地图

本讲的核心文件 5 个,辅助文件 5 个:

| 文件 | 作用 | 本讲关注点 |
|:--|:--|:--|
| [README.md](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md) | 安装说明、模型表、组件用法 | L13-L86 安装与模型部分 |
| [pyproject.toml](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/pyproject.toml) | 发布合同:Python 版本、依赖、动态版本 | L39-L51、L73-L74 |
| [requirements.in](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/requirements.in) | 开发环境依赖清单 | 全部 32 行 |
| [Dockerfile](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/Dockerfile) | 官方开发环境镜像定义 | 全部 33 行 |
| [scispacy/version.py](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/version.py) | 版本号的唯一来源 | 全部 6 行 |

辅助文件(本讲会引用,深入讲解留给后续讲义):

| 文件 | 作用 | 本讲关注点 |
|:--|:--|:--|
| [RELEASE.md](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/RELEASE.md) | 发布流程文档:库与模型如何配对发布 | L4-L25 |
| [scripts/install_remote_packages.py](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scripts/install_remote_packages.py) | 发布自检脚本:批量安装远程模型包 | L7、L19-L24 |
| [scripts/smoke_test.py](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scripts/smoke_test.py) | 安装后的「冒烟测试」:全部模型跑一遍 | L11-L44 |
| [scispacy/util.py](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/util.py) | 工具函数(本讲只看 scipy 兼容开关) | L22-L24 |
| [.github/workflows/old_scipy.yml](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/.github/workflows/old_scipy.yml) | 用 Docker 跑旧版 scipy 的 CI | L14-L17 |

> 与上一讲的分工:u1-l1 讲「有什么」(模型清单、组件能力),本讲讲「怎么装起来、装的是什么」。两讲对 README 模型表的引用角度不同,不是重复。

## 4. 核心概念与源码讲解

### 4.1 两步安装:pip 装库、URL 装模型,再到第一次 nlp() 调用

#### 4.1.1 概念说明

scispaCy 交付的其实是**两个产品**。RELEASE.md 开头一句话点明:

> Scispacy has two components: The scispacy pip package / The scispacy models(见 [RELEASE.md:L4-L7](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/RELEASE.md#L4-L7))

- **库(scispacy 包)**:纯 Python 代码,体积小,发布到 PyPI,`pip install scispacy` 即可。它提供分词规则、断句组件、缩写检测、链接组件等「改装件」的实现。
- **模型(en_core_sci_* 等)**:训练好的完整管线数据包——词表、神经网络权重、组件配置。体积大(几 MB 到上百 MB),**不走 PyPI**,托管在 AI2 的 S3 桶上,只能用 URL 安装。这就是 README 把安装拆成两步的原因([README.md:L13-L23](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L13-L23)):第一步装库,第二步装模型。

为什么不「装库时顺带装模型」?因为模型有 8 个、按需选用,而且体积大——强制捆绑会让只需要缩写检测的用户也下载数百 MB。URL 安装把选择权留给你。

**版本为什么必须配对?** 官方规则写在 [README.md:L60-L61](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L60-L61):升级 `scispacy` 后要重新下载模型,链接里的版本号必须与你手头库的版本一致。从发布流程看原因([RELEASE.md:L16-L22](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/RELEASE.md#L16-L22)):每次发布,模型的训练/打包由**当时版本**的 scispacy 代码执行(训练工程里用 `replace_tokenizer` 回调把当时的定制分词器装进模型,见 [scispacy/base_project_code.py:L24-L30](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/base_project_code.py#L24-L30)),再上传到 `releases/{版本号}` 目录——**模型的行为是在某一版库代码下固化下来的**。所以「版本配对」不是形式主义,而是「这批模型与这版代码一起测过」的承诺。至于模型包内部是否在元数据里强制声明对 scispacy 的依赖,仓库内无法直接确认——安装后用 `pip show en-core-sci-sm` 可以看到它的声明,待本地验证。

#### 4.1.2 核心流程

从零到第一次调用的完整决策流程:

```text
第 0 步:选 Python 版本
   硬约束:>=3.9 且 <3.13(依据 pyproject.toml:L39,pip 会强制检查)
   官方示范:README 虚拟环境命令用 python=3.10,Dockerfile 基础镜像是 python:3.10
   ↓
第 1 步:建隔离环境
   python -m venv .venv && source .venv/bin/activate
   或 mamba create -n scispacy python=3.10 && mamba activate scispacy
   ↓
第 2 步:装库(两步安装的第一步)
   pip install scispacy
   ↓
第 3 步:装模型(两步安装的第二步)
   pip install <README 模型表中对应版本的 tar.gz URL>
   ↓
第 4 步:验证
   python -c "import spacy; nlp = spacy.load('en_core_sci_sm'); print('OK')"
   ↓
第 5 步:首次运行(见本讲 5.2 的 first_run.py)
   doc = nlp("一段生物医学文本")
```

**现实核查(重要,直接抄作业用)**:u1-l1 已经指出 README 模型表的 URL 仍指向 `v0.5.4`,而源码版本是 0.6.2。本讲用更多源码证据把这件事讲透,给你可操作的结论:

1. 仓库内三处提到模型 URL,全部还是 `v0.5.4`:README 安装示例([README.md:L22](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L22))、模型表([README.md:L76-L86](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L76-L86))、Dockerfile([Dockerfile:L21](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/Dockerfile#L21))。
2. 发布自检脚本 [scripts/install_remote_packages.py:L7](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scripts/install_remote_packages.py#L7) 的 S3 前缀硬编码为 `releases/v0.5.4/`,但拼文件名时用的却是当前 `VERSION`(0.6.2)——[scripts/install_remote_packages.py:L19-L21](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scripts/install_remote_packages.py#L19-L21) 会生成形如 `v0.5.4/en_core_sci_sm-0.6.2.tar.gz` 的地址。这个「路径版本」与「文件名版本」不一致的组合,说明 0.6.x 系列发布时模型并未按 README L61 的字面规则整体换新链接。
3. 用 `git log -S "v0.5.4"` 检索可知:自 0.5.4 发布(提交 013ffda)以来,这些 URL 在 0.5.5、0.6.0、0.6.1、0.6.2 各次发布中都**没有**再被更新——最合理的解读是:**0.6.x 只是库的版本更新,模型仍沿用 v0.5.4 批次**,README 里的链接就是当前有效的模型下载地址。

**给你的操作结论**:装完库后,**以你安装的那个版本对应的 README 模型表为准**选 URL(今天 `pip install scispacy` 得到 0.6.2,对应 tag v0.6.2 的 README,其模型表就是 v0.5.4 的 URL);装完用 `pip show scispacy en-core-sci-sm` 记下两者的版本号;若 `spacy.load` 失败,优先怀疑配对问题。S3 桶里到底有哪些文件名的 wheel(是 `en_core_sci_sm-0.5.4.tar.gz` 还是 `0.6.2`),仓库内无法确认,**待本地验证**。

#### 4.1.3 源码精读

**① 安装总则:两步走。** [README.md:L13-L27](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L13-L27)——第 14 行点明「安装 scispacy 需要两步:装库、装模型」;[README.md:L15-L17](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L15-L17) 给出第一步命令 `pip install scispacy`;[README.md:L21-L23](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L21-L23) 给出第二步的 URL 安装样例:

```bash
pip install https://s3-us-west-2.amazonaws.com/ai2-s2-scispacy/releases/v0.5.4/en_core_sci_sm-0.5.4.tar.gz
```

URL 的结构值得背下来:`https://s3-us-west-2.amazonaws.com/ai2-s2-scispacy/releases/{库版本}/{模型名}-{版本}.tar.gz`——这个模式与 RELEASE.md 描述的上传目录规则([RELEASE.md:L20](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/RELEASE.md#L20))完全对应。

**② 装完之后怎么用:第一次加载。** [README.md:L53-L58](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L53-L58)——装好模型后,像加载任何 spaCy 模型一样用 `spacy.load`,并直接调用:

```python
import spacy
nlp = spacy.load("en_core_sci_sm")
doc = nlp("Alterations in the hypocretin receptor 2 and preprohypocretin genes produce narcolepsy in some animals.")
```

注意这段官方首跑例句刻意选了两个生僻生物医学词(`hypocretin`、`preprohypocretin`)——这是 scispaCy 对抗领域漂移的招牌演示。

**③ 虚拟环境的官方建议与一个文档小坑。** [README.md:L30-L48](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L30-L48) 给出 mamba 三步走(装 mamba → 建环境 → 激活)。但细看会发现文档自身不一致:L38 的说明文字说「用 Python 3.9(任何 ≥3.6 的版本都行)」,[README.md:L41](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L41) 的命令却写 `mamba create -n scispacy python=3.10`,而 L27 又说「Python 3.6 及以上」。哪个可信?上一讲已给过裁决规则:**以 pyproject.toml 为准**——`requires-python = ">=3.9,<3.13"`([pyproject.toml:L39](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/pyproject.toml#L39))才是 pip 实际执行的东西。README 的「3.6+」是历史遗留文案。

**④ 模型表与两种装法。** [README.md:L63-L74](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L63-L74) 说明模型可以「先下载到本地再 `pip install /path/to/download`」,也可以直接「复制链接地址后 `pip install <URL>`」。[README.md:L76-L86](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L76-L86) 是 8 个模型的完整下载表(模型的体量差异与选型已由 u1-l1 讲过,这里只取 URL)。

**⑤ 版本号从哪来:动态版本机制。** [scispacy/version.py:L1-L6](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/version.py#L1-L6) 是全仓库唯一的版本号定义:

```python
_MAJOR = "0"
_MINOR = "6"
_REVISION = "2"

VERSION_SHORT = "{0}.{1}".format(_MAJOR, _MINOR)
VERSION = "{0}.{1}.{2}".format(_MAJOR, _MINOR, _REVISION)
```

它在打包时被 pyproject 的动态版本机制读取:[pyproject.toml:L7](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/pyproject.toml#L7) 声明 `dynamic = ["version"]`,`version = {attr = "scispacy.version.VERSION"}`([pyproject.toml:L73-L74](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/pyproject.toml#L73-L74))。也就是说:**发版 = 改 version.py + 打 tag 触发发布 action**([RELEASE.md:L13-L14](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/RELEASE.md#L13-L14)、[RELEASE.md:L24-L25](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/RELEASE.md#L24-L25))。这也解释了一个初学者容易困惑的现象:本手册锁定的 HEAD(eacccd4)上 version.py 仍是 0.6.2,但它其实**比已发布的 v0.6.2 tag(ac03b40)晚了 3 个提交**——这些是「0.6.2 之后、0.6.3 之前」的开发中代码(用 `git log v0.6.2..HEAD` 可以看到这 3 个提交)。

**⑥ 发布自检脚本暴露的 URL 拼装方式。** [scripts/install_remote_packages.py:L3](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scripts/install_remote_packages.py#L3) `from scispacy.version import VERSION`——脚本直接引用当前版本号;[scripts/install_remote_packages.py:L19-L24](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scripts/install_remote_packages.py#L19-L24) 把 8 个模型名拼成 `f"{s3_prefix}{model_name}-{VERSION}.tar.gz"` 后逐个 `pip install`。结合 L7 硬编码的 `v0.5.4` 前缀,这就是 4.1.2 现实核查里「路径与文件名版本不一致」的直接出处。

**⑦ 发布流程全貌。** [RELEASE.md:L16-L22](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/RELEASE.md#L16-L22)——每次发布:训练/打包全部模型 → 上传 S3 的 `releases/{VERSION}` 目录 → **用 `git grep <previous version>` 找出所有引用旧版本号的地方并更新**(README、Dockerfile、脚本都在内)→ 合并 PR、打 tag,发布 action 自动把库推上 PyPI。第 ⑤⑥ 两个证据合起来说明:0.6.x 发布时没有执行「训练新模型」这一步,所以 `git grep` 也没有旧版本号可替换。理解了发布流程,你对「装哪个 URL」就有了自己的判断力,而不是死记某个链接。

#### 4.1.4 代码实践

**实践:三分钟安装冒烟验证(动手型)**

1. **实践目标**:跑通两步安装,并记录下 pip 到底给你装了什么——为 4.2 的依赖分析攒第一手数据。
2. **操作步骤**:
   - 建虚拟环境(Python 3.10/3.11/3.12 任选,依据 [pyproject.toml:L39](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/pyproject.toml#L39)):
     ```bash
     python -m venv .venv && source .venv/bin/activate
     ```
   - 第一步装库,并查看 pip 的解析结果:
     ```bash
     pip install scispacy
     pip show scispacy          # 记下 Version 和 Requires 字段
     pip list | wc -l           # 记下共装了多少个包
     ```
   - 第二步装模型(用 4.1.2 的结论,从 [README.md:L76-L86](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L76-L86) 取 en_core_sci_sm 的 URL):
     ```bash
     pip install https://s3-us-west-2.amazonaws.com/ai2-s2-scispacy/releases/v0.5.4/en_core_sci_sm-0.5.4.tar.gz
     pip show en-core-sci-sm    # 记下模型包的 Version 与 Requires
     ```
   - 验证加载:
     ```bash
     python -c "import spacy; nlp = spacy.load('en_core_sci_sm'); print('加载成功:', nlp.pipe_names)"
     ```
3. **需要观察的现象**:
   - `pip install scispacy` 过程中,哪些包是「编译安装」(输出里有 Building wheel 字样),哪些直接下载现成 wheel——重点看 `nmslib` 装的是什么(见 4.2.3 ⑥ 的版本差异说明);
   - `pip show scispacy` 的 Requires 列表与 [pyproject.toml:L40-L51](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/pyproject.toml#L40-L51) 逐项对得上吗?
   - 模型包 `en-core-sci-sm` 的 Requires 里**没有** `scispacy`?还是版本被钉死?(这就是 4.1.1 留下的「元数据是否强制配对」问题的答案。)
4. **预期结果**:最后一条命令打印出管线组件名列表(具体组件名**待本地验证**;对照 u1-l1 讲过的管线概念,你应该能看到 tagger/parser/ner 之类的名字)。若 `spacy.load` 报找不到模型,按 5.5 排错表处理。整个过程除了模型包几十 MB 的下载,不需要再下载任何大文件。

#### 4.1.5 小练习与答案

**练习 1**:为什么 Dockerfile 里通用 spaCy 模型用 `python -m spacy download en_core_web_sm` 安装([Dockerfile:L22](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/Dockerfile#L22)),而 scispaCy 模型必须写完整 URL([Dockerfile:L21](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/Dockerfile#L21))?

**参考答案**:`python -m spacy download <name>` 依赖模型在 spaCy 官方渠道(有注册的下载捷径)可查;scispaCy 的模型由 AI2 自行托管在 S3 桶上,没有进入任何「模型目录」,所以只能用 URL 直接 `pip install`。同一个 Dockerfile 里两条命令的对比,正好说明两者的分发渠道不同。

**练习 2**:同事说:「我把项目升级到了 scispacy 0.6.2,模型还是半年前装的,一直没动,应该没事。」这句话有什么风险?依据是什么?

**参考答案**:风险在于违反了 [README.md:L60-L61](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L60-L61) 的官方配对规则:模型是随某版库训练打包的,库换了模型没换,轻则加载报错,重则行为与发布时验证过的状态不一致。正确做法是升级后按当时 README 的模型表重新安装模型。不过结合 4.1.2 的现实核查可以补充:0.6.x 各版本发布时模型链接并未更换(v0.5.4 批次沿用至今),所以「0.6.2 的库 + v0.5.4 的模型」恰好就是官方当前 README 记载的组合;这属于「规则在理论上严格、实践中以 README 当前链接为准」的情形,结论仍需本地加载验证兜底。

**练习 3**:`scispacy/version.py` 里明明写着 0.6.2,为什么说 HEAD 上的代码「比已发布的 0.6.2 更新」?

**参考答案**:发布版本由 **git tag** 决定,v0.6.2 tag 打在提交 ac03b40 上;而本手册的 HEAD(eacccd4)在 tag 之后还有 3 个提交(scipy float32 改进、nmslib 依赖统一等)。version.py 要等下一次发版(0.6.3)才会被更新([RELEASE.md:L13-L14](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/RELEASE.md#L13-L14)),所以「版本号相同 ≠ 代码相同」。判断「我装的包对应哪个提交」的正确方法是查 tag(`git tag --points-at` / PyPI 的项目页),而不是只看 version.py。

### 4.2 pyproject.toml:运行时依赖与版本约束的「合同」

#### 4.2.1 概念说明

[pyproject.toml](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/pyproject.toml) 是 scispacy 这个包对外的**合同**。对使用者来说,合同里最重要的三个条款:

- **`requires-python = ">=3.9,<3.13"`**:声明「我只保证在 Python 3.9~3.12 上工作」。pip 安装时会**硬性检查**,用 Python 3.13 执行 `pip install scispacy` 会直接被拒绝。
- **`dependencies`**:9 项运行时依赖及其版本窗口。它们不是随口写的——每一条都对应 scispaCy 的一个功能模块,且窗口背后有真实的兼容性事故(下文逐条讲)。
- **`[build-system]`**([pyproject.toml:L1-L4](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/pyproject.toml#L1-L4)):声明「本包用 setuptools 构建」,pip 据此准备构建环境。

#### 4.2.2 核心流程

`pip install scispacy` 在你机器上实际发生的事:

```text
pip install scispacy
  ├─ 1. 读取元数据:requires-python = ">=3.9,<3.13"
  │      当前解释器不满足 → 直接报错退出(常见故障 A,见 5.5)
  ├─ 2. 依赖解析:对 9 项 dependencies 各自取版本窗口,求一套同时兼容的组合
  │      例:numpy<2.0 ∧ 其他包对 numpy 的要求 → 实际安装的 numpy 1.x
  ├─ 3. 下载并安装库本体 + 连带安装全部依赖
  └─ 4. 注意:到此为止没有任何模型被安装 —— 模型是第二步(4.1)
```

第二步「依赖解析」是理解版本约束的关键:约束写的是**窗口**而不是点版本,因为依赖之间互相也有要求,pip 要找的是所有窗口的交集。**依赖 → 功能 → 源码落点**的对照(这是本讲实践任务要求你亲手填的表,先给结论):

| 依赖(窗口) | 服务的功能 | 源码落点(import 证据) |
|:--|:--|:--|
| `spacy>=3.7.0,<3.9.0` | 一切的基座:管线、Doc/Token/Span、训练体系 | 全仓库 |
| `pysbd` | **断句**:pysbd_sentencizer 组件的底层引擎 | [scispacy/custom_sentence_segmenter.py:L3](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/custom_sentence_segmenter.py#L3)、[L7](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/custom_sentence_segmenter.py#L7) |
| `nmslib>=2.1.2` | **链接**:候选生成的近似最近邻索引 | [scispacy/candidate_generation.py:L12-L13](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/candidate_generation.py#L12-L13) |
| `scikit-learn>=0.20.3` | **链接**:TF-IDF 向量器 | [scispacy/candidate_generation.py:L11](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/candidate_generation.py#L11) |
| `scipy`、`numpy<2.0`、`joblib` | **链接**:稀疏矩阵存储、数值计算、并行工具 | [scispacy/candidate_generation.py:L8-L10](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/candidate_generation.py#L8-L10)、[scispacy/util.py:L22-L24](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/util.py#L22-L24) |
| `requests>=2.0.0,<3.0.0` | 远程资源下载(知识库、索引、语料都经 file_cache) | [scispacy/file_cache.py:L14](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/file_cache.py#L14) |
| `conllu` | 当前代码已不使用(历史遗留,见 4.3.3 ⑤) | 无(全仓库无 import) |
| **分词组件的额外依赖** | **无!** 定制分词器只靠 spaCy 自带的正则体系 | [scispacy/custom_tokenizer.py:L1-L9](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/custom_tokenizer.py#L1-L9) 只 import spacy 和自家的 consts |

这张表回答了实践任务的核心问题「哪些依赖分别服务于分词、断句、链接」:**分词零额外依赖,断句一个 `pysbd`,链接独占 `nmslib`/`scikit-learn`/`scipy`/`numpy`/`joblib` 五个**。所以如果你只用缩写检测 + 分词断句,理论上链接相关的那几个重依赖其实闲置(但 pip 还是会把它们装上——想裁剪只能自行处理,这是 pip 依赖模型的限制)。

#### 4.2.3 源码精读

**① 合同主条款。** [pyproject.toml:L39-L51](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/pyproject.toml#L39-L51):

```toml
requires-python = ">=3.9,<3.13"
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

逐条解读:

- **`numpy<2.0`**——旁边的英文注释([pyproject.toml:L45](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/pyproject.toml#L45))写明原因:「在 spacy 和 nmslib 完成重建(适配 numpy 2)之前,numpy 必须被约束在 1.x」。这是**注释记录约束原因**的好习惯,你在源码阅读中还能再遇到一次(requirements.in 的 scipy 注释,见 4.3.3)。
- **`spacy>=3.7.0,<3.9.0`**——窗口右端 `<3.9.0` 是「尚未验证 spaCy 3.9」的意思:spaCy 每个大版本都可能改变组件接口,窗口保护用户不被未来的破坏性变更波及。
- **`nmslib>=2.1.2`**——表面平淡,实则是**HEAD 上刚统一**的结果,见 ⑥。
- **`scipy` 不设窗口**——因为「新/旧 scipy 各有兼容路径」,见 ③。

**② 过时的分类器,别被它骗。** [pyproject.toml:L17-L24](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/pyproject.toml#L17-L24) 的 classifiers 里赫然写着 `Programming Language :: Python :: 3.6`([pyproject.toml:L21](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/pyproject.toml#L21))。classifiers 只是**给人看的标签**,pip 不据此做任何检查;真正执行的是 `requires-python`(L39)。这是「同一文件内新旧信息并存」的活例子——读合同要看有牙齿的条款。

**③ scipy 的双路径兼容(约束不设窗口的底气)。** [scispacy/util.py:L22-L24](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/util.py#L22-L24):

```python
def scipy_supports_sparse_float16() -> bool:
    # https://github.com/scipy/scipy/issues/7408
    return Version(scipy.__version__) < Version("1.11")
```

scipy 从 1.11 起不再支持 float16 稀疏矩阵,而这个函数让代码在两种 scipy 下都能选对存储类型(HEAD 上由提交 7704384 落地,属于 tag v0.6.2 之后的改进)。它解释了为什么 `dependencies` 里 `scipy` 不写窗口:仓库自己处理了新旧分支。细节在 u2-l3 讲,这里只需要记住:**没写窗口 ≠ 没有版本问题,可能是代码里自己处理了**。

**④ 测试依赖独立成组。** [pyproject.toml:L60-L68](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/pyproject.toml#L60-L68) 用 PEP 735 的 `dependency-groups` 把 pytest、flake8、black、mypy 等归入 `tests` 组——普通用户 `pip install scispacy` **不会**装它们,只有开发者按组安装时才进来。这实现了「用户合同」与「开发清单」的第一层分离;第二层就是 requirements.in(4.3)。

**⑤ 包的组装排除。** [pyproject.toml:L70-L71](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/pyproject.toml#L70-L71) 声明打包时排除 tests 目录——所以 PyPI 上的 scispacy 不含测试,这对理解 u6-l2 的「fixture 最小化」设计有铺垫作用。

**⑥ 现实核查:HEAD 与 PyPI 上 0.6.2 的依赖约束不同!** 用 git 直接比对:`git show v0.6.2:pyproject.toml | grep nmslib` 会得到两行带环境标记的依赖——

```toml
"nmslib>=1.7.3.6; python_version < '3.10'",
"nmslib-metabrainz==2.1.3; python_version >= '3.10'",
```

而 HEAD(eacccd4,PR #559)把它们统一成了 `"nmslib>=2.1.2"`([pyproject.toml:L48](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/pyproject.toml#L48))。含义上的差别非常实际:**今天 `pip install scispacy`(PyPI 0.6.2)在 Python ≥ 3.10 的环境里装的是 nmslib-metabrainz==2.1.3——一个由 metabrainz 社区维护的分发分支;而按 HEAD 源码构建才会装「正统」nmslib 2.1.2+**。给你的教训是:教程(锁 HEAD)与 pip(给你已发布版)可能有时差,动手时用 `pip show scispacy` + `pip list` 核对实际拿到的版本组合,一切以你环境里的实际解析结果为准(待本地验证)。

#### 4.2.4 代码实践

**实践:依赖落点考古(源码阅读型,无需安装)**

1. **实践目标**:亲手验证 4.2.2 的「依赖 → 落点」表——用检索工具而不是用记忆,得出「每个第三方依赖被谁 import」的证据。
2. **操作步骤**(在本地仓库根目录,可用任何 grep 工具):
   - 逐个检索 `import nmslib`、`from sklearn`、`import pysbd`、`import requests`、`import scipy`,记录命中的文件与行号;
   - 再检索 `import conllu` 和 `import pandas`(还有 `from conllu`、`from pandas` 两种形式)——预期一个都搜不到;
   - 打开 [scispacy/custom_tokenizer.py:L1-L9](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/custom_tokenizer.py#L1-L9),确认定制分词器只 import 了 spacy 和 `scispacy.consts`。
3. **需要观察的现象**:
   - `nmslib`/`sklearn`/`joblib`/`scipy`/`numpy` 全部只命中 [scispacy/candidate_generation.py:L8-L13](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/candidate_generation.py#L8-L13) 一处——**链接功能垄断了所有重型依赖**;
   - `pysbd` 只命中断句组件一个文件;`requests` 只命中 file_cache;
   - `conllu`/`pandas` 在当前代码中零命中。
4. **预期结果**:你的检索表与 4.2.2 的表一致。对 `conllu`/`pandas` 的进一步解释:`conllu` 历史上属于仓库已删除的数据转换脚本(2019 年提交 0d126a9 删除了使用它的 spacy_convert.py 等文件,可用 `git log -S "from conllu" --oneline` 查到),`pandas` 在全部提交历史中检索不到任何 import(可用 `git log -S "import pandas" --oneline` 验证,输出为空)——它们是 requirements.in 的历史遗留项(见 4.3),却仍留在 pyproject 的 `dependencies` 里,这算不算该删的依赖,留给你思考(练习 3)。

#### 4.2.5 小练习与答案

**练习 1**:`numpy<2.0` 的约束什么时候可以解除?解除的主动权在 scispaCy 手里吗?

**参考答案**:按 [pyproject.toml:L45](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/pyproject.toml#L45) 的注释,前提是 spacy 和 nmslib 完成 numpy 2 适配(重新构建)。所以主动权不完全在 scispaCy 手里——它依赖上游(spacy)和第三方二进制包(nmslib)的重建进度。这正是「窗口右端」约束的典型成因:不是不想要新版本,而是等不起上游。

**练习 2**:你只想用缩写检测功能,为什么 `pip install scispacy` 还是会装 nmslib、scikit-learn 这些用不到的包?有什么缓解思路?

**参考答案**:因为 pip 的依赖是包级的:`dependencies`([pyproject.toml:L40-L51](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/pyproject.toml#L40-L51))对包整体生效,不区分「你用哪个组件」。缓解思路:拆分可选依赖(把链接相关依赖放进 `optional-dependencies` 的 extra,如 `pip install scispacy[linking]`),这是上游可以做的改造;用户侧则只能接受全量安装,或事后卸载——但卸载有破坏 import 的风险,不推荐。顺带一提,4.2.2 的考古表明缩写检测/分词/断句本身只依赖 spacy 和 pysbd。

**练习 3**:`pip show scispacy` 显示 Requires 里包含 `conllu`,但仓库里没有任何代码 import 它。作为维护者你会怎么处理?作为用户它有什么代价?

**参考答案**:维护者角度——先确认无隐式依赖(某些 C 扩展或数据文件可能隐式需要;用 4.2.4 的检索 + 完整测试跑一遍),确认后可以移除或降级为可选依赖,减少用户的安装面;由于 `conllu` 是纯 Python 轻量包,代价小,但如果换成重型包,「装了没人用」会显著拖慢安装、放大版本冲突面。用户角度的代价:多一个潜在冲突点,以及阅读依赖时的误导性(让人误以为有 CoNLL-U 解析功能)。

### 4.3 requirements.in 与 Dockerfile:官方钦定的开发环境

#### 4.3.1 概念说明

如果说 pyproject.toml 是「用户合同」,那么 [requirements.in](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/requirements.in) 就是**「维护者购物清单」**:32 行,不仅包含运行时依赖,还包含测试工具、发布工具,以及几项训练/历史遗留依赖。而 [Dockerfile](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/Dockerfile) 把这份清单变成一个**一键可复现的实验环境**——连系统层的编译工具链都固定下来。CI 也直接用这个镜像跑测试([.github/workflows/old_scipy.yml:L14-L17](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/.github/workflows/old_scipy.yml#L14-L17)),所以它就是「官方钦定」的环境定义,遇到「我这装不上/跑不过」的问题时,拿 Dockerfile 对照是最快的诊断手段。

一个初学者最该先弄清的事实:**这个 Dockerfile 构建的是「开发容器」,不是「用户安装」**——里面根本没有 `pip install scispacy`!源码是作为普通目录 `COPY` 进去的([Dockerfile:L28](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/Dockerfile#L28)),Python 从工作目录直接 `import scispacy`(tests 目录带 `__init__.py`,pytest 因此会把仓库根放进 `sys.path`,import 解析到源码目录;机制细节 u6-l2 再讲)。这带来「改一行代码立刻生效」的开发体验,代价是:在容器里离开仓库目录就 import 不到 scispacy。用户侧的正规安装(4.1)装的是 PyPI 发布包,装进 site-packages,两者是并行的两条路。

#### 4.3.2 核心流程

`docker build` 时的分层执行顺序(Dockerfile 指令即层):

```text
层 1  FROM python:3.10-bullseye        ← 基础镜像:官方 Python 3.10(Linux Debian 11)
层 2  RUN apt-get install ...          ← 系统包:git/curl/gcc/g++/build-essential/wget/awscli
层 3  COPY requirements.in .           ← 先拷「清单」不拷代码!(缓存关键)
层 4  RUN pip install -r requirements.in ← 依赖只在清单变化时才重装
层 5  RUN pip install <模型 URL>         ← 装开发用的 scispacy 模型
层 6  RUN python -m spacy download ...  ← 装两个通用对照模型
层 7  COPY scispacy/ scripts/ tests/ .flake8 ← 代码最后拷贝:改代码只击穿这层
层 8  CMD ["/bin/bash"]                 ← 默认进交互 shell(开发容器实锤)
```

缓存逻辑推演:你改了 `scispacy/` 里一行 Python——层 1~6 全部命中缓存秒过,只有层 7 重新执行,整体重建只需几秒;而如果你改了 `requirements.in`——层 4 起全部失效,所有 Python 依赖重装一遍,耗时数分钟。这就是「**越常改动的越往后放**」的价值,[Dockerfile:L25-L27](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/Dockerfile#L25-L27) 的注释原文说得非常直白。

**没有 Docker 怎么办?** 等价本地流程:`python -m venv .venv && source .venv/bin/activate` → `pip install -r requirements.in` → `pip install <模型 URL>`(同 [Dockerfile:L21](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/Dockerfile#L21))→ 在仓库根目录跑 `pytest tests/`。前提是你的系统有层 2 那些编译工具(gcc 等),这正是 Dockerfile 把它们写死的原因(见下)。

#### 4.3.3 源码精读

**① 基础镜像。** [Dockerfile:L1](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/Dockerfile#L1) `FROM python:3.10-bullseye`——Python 3.10(符合 pyproject 的 `>=3.9,<3.13`),`bullseye` 是 Debian 11 的代号。选 3.10 而不是更新,是因为需要 wheels 与编译工具链的稳定组合(见 ②⑥)。

**② 系统层:编译工具链为谁准备。** [Dockerfile:L3-L13](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/Dockerfile#L3-L13) 安装 `gcc`、`g++`、`build-essential` 等编译工具——主要服务于 **nmslib 这类 C++ 扩展包**:当你的 Python 版本没有现成的预编译 wheel 时,pip 会退回源码构建,没有编译器就当场失败。其余系统包(`git`、`curl`、`wget`、`awscli`)是开发与发布流程用的——`awscli` 对应 RELEASE.md 里「上传模型到 S3」的步骤([RELEASE.md:L20](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/RELEASE.md#L20))。nmslib 在你的环境里是否真的触发源码编译,取决于 Python 版本与 wheel 可用性,**待本地验证**。

**③ 环境装配顺序。** [Dockerfile:L15-L21](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/Dockerfile#L15-L21) 依次:`WORKDIR /work` → 只拷 `requirements.in` → `pip install -r requirements.in` → 安装 en_core_sci_sm 模型(URL 与 README 一致,v0.5.4)。注意 pip 装的是**清单**,scispacy 本体不在内(见 4.3.1 的「开发容器」结论)。

**④ 通用对照模型。** [Dockerfile:L22-L23](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/Dockerfile#L22-L23) 额外下载了 `en_core_web_sm` 和 `en_core_web_md` 两个**通用**模型——它们是测试与对比实验的对照组(u1-l1 综合实践里「同一段文本两个模型对比」用的就是这一对)。

**⑤ requirements.in 逐段精读。** 全文 32 行,按注释分五段:

| 行 | 内容 | 说明 |
|:--|:--|:--|
| [L1-L10](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/requirements.in#L1-L10) | `numpy`、`scipy`、`spacy>=3.7.0,<3.8.0`、`spacy-lookups-data`、`pandas`、`requests`、`conllu` | 核心依赖。注意:**spacy 上限是 `<3.8.0`,比 pyproject 的 `<3.9.0` 更紧**——开发环境锁得更保守(练习 3);`pandas`/`conllu` 为历史遗留(4.2.4 已考古) |
| [L2-L4](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/requirements.in#L2-L4) | 一段注释:scipy<1.11 曾是构建 linker 索引的硬要求,并附 issue #519 链接 | 「写明原因」的又一例;但注意它描述的是历史状态——HEAD 上的提交 7704384 已让新 scipy 走 float32 路径(见 4.2.3 ③),注释本身滞后于代码,读注释也要带时间戳意识 |
| [L12-L15](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/requirements.in#L12-L15) | 注释「Candidate generation and entity linking」+ `joblib`、`nmslib>=2.1.2`、`scikit-learn` | 链接链路三件套,注释直接印证 4.2.2 的落点表 |
| [L17-L26](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/requirements.in#L17-L26) | `pytest`、`pytest-cov`、`flake8`、`black`、`mypy`、`types-*` | 测试与静态检查;L21 注释还记录了 black 被 pin 的原因(spacy/typer/click 的依赖冲突) |
| [L28-L32](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/requirements.in#L28-L32) | `twine`(发布上传工具)、`pysbd`(断句,注释写明「跑测试或使用自定义断句器必需」) | 发布工具 + 断句依赖 |

**⑥ nmslib 的进化史就写在 git 历史里。** requirements.in 现在只有一行 `nmslib>=2.1.2`,但在 tag v0.6.2 时还是两行环境标记(可用 `git show v0.6.2:requirements.in` 验证):`nmslib>=1.7.3.6; python_version < '3.11'` + `nmslib-metabrainz==2.1.3; python_version >= '3.11'`。HEAD 的 PR #559 把两行合并成一行——因为 nmslib 主线发布了支持新 Python 的版本。这段历史解释了 ② 为什么要留编译工具链,也再次印证 4.2.3 ⑥ 的「HEAD 与已发布版有差异」。

**⑦ CI 用 Dockerfile 当测试环境。** [.github/workflows/old_scipy.yml:L14-L17](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/.github/workflows/old_scipy.yml#L14-L17) 的 CI 步骤就两条命令:`docker build --tag scispacy .` 然后容器内 `pip install 'scipy<1.11' && pytest tests/`——先按 Dockerfile 装环境,再**降级 scipy** 跑全量测试,专门守护「旧 scipy 路径」不回归。这证明 Dockerfile 就是官方测试环境的唯一真源;你能用 Dockerfile 复现的环境,和 CI 验证过的环境完全一致。

#### 4.3.4 代码实践

**实践:复现官方环境并观察分层缓存(动手型;无 Docker 可走 B 路线)**

1. **实践目标**:亲手把 4.3.2 的缓存推演变成肉眼可见的现象;并得到一个「和 CI 一致」的本地环境。
2. **操作步骤**:
   - **A 路线(有 Docker)**:
     ```bash
     docker build --tag scispacy .          # 第一次会装全部依赖,耗时较长
     docker run --rm -it scispacy bash      # 进入开发容器(工作目录 /work)
     # 容器内验证:
     python -c "import spacy; spacy.load('en_core_sci_sm'); print('OK')"
     pytest tests/test_file_cache.py        # 跑一个轻量测试
     # 退出容器后,回到宿主机做缓存实验:
     # 随便改一行 scispacy/ 下任意 .py 文件(比如加一行注释),再执行:
     docker build --tag scispacy .           # 观察输出:CACHED 字样停在哪一层
     ```
   - **B 路线(无 Docker)**:在仓库根目录 `python -m venv .venv && source .venv/bin/activate` → `pip install -r requirements.in` → 按 [Dockerfile:L21](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/Dockerfile#L21) 的 URL 装模型 → `pytest tests/test_file_cache.py`(必须从仓库根目录启动 pytest,原因见 4.3.1)。
3. **需要观察的现象**:
   - A 路线第二次 build:输出应显示层 1~6 全部 `CACHED`,只有最后的 `COPY` 层重新执行,总耗时以秒计;
   - 容器里 `pip show scispacy` 应当**查不到**包(它不是装进去的,是拷进去的)——这是「开发容器」最直接的证据;
   - pytest 能发现并跑通 `tests/test_file_cache.py`(此测试不需要模型下载)。
4. **预期结果**:
   - 缓存实验的现象与 4.3.2 的推演一致(具体每层的 CACHED 输出**待本地验证**,取决于你的 Docker 版本输出格式);
   - `tests/test_file_cache.py` 全绿(它只测 file_cache 的本地文件分支,不联网、不加载模型);
   - 若 A 路线构建卡在 pip install,大概率是某依赖(重点怀疑 nmslib)在你的网络/架构环境下需要源码编译——对照 4.3.3 ② 检查容器内是否真的有编译工具链。

#### 4.3.5 小练习与答案

**练习 1**:为什么 `COPY requirements.in .` 单独成层,而不把「拷贝全部源码」放在 `pip install` 之前?

**参考答案**:**输入变了层就失效**。依赖安装是最慢的一层(数分钟),而它唯一需要的输入只是清单文件;把清单单独先拷、代码最后拷,使得「改代码」这件最常发生的事永远不会击穿依赖层缓存([Dockerfile:L25-L27](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/Dockerfile#L25-L27) 的注释原文)。反过来,如果先拷代码,任何一行改动都会让 pip install 重来一遍。这是所有 Python 项目 Dockerfile 的通用模板。

**练习 2**:requirements.in 里 spacy 的窗口是 `>=3.7.0,<3.8.0`,pyproject.toml 里是 `>=3.7.0,<3.9.0`。这两个窗口各在什么场合生效?哪个更「真」?

**参考答案**:pyproject 的窗口在**任何用户** `pip install scispacy` 时生效——它是承诺的上限;requirements.in 的窗口只在**开发者**按清单装环境时生效,把开发/CI 环境锁在更窄的 3.7.x,牺牲灵活性换取「维护者环境与最后一次验证的环境一致」。两个都真,服务的对象不同。推论:如果你要在 spaCy 3.8 下运行(用户合同允许),官方没验证过,遇到问题别惊讶——这时 Dockerfile 环境就是你的「已知好环境」对照组。

**练习 3**:CI 里专门有一个 `old_scipy.yml` 在 Docker 环境中降级 scipy 后跑全量测试。这说明 scispacy 对 scipy 版本持什么策略?如果去掉这条 CI 会怎样?

**参考答案**:策略是「**新旧 scipy 双支持**」:代码用 [scispacy/util.py:L22-L24](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/util.py#L22-L24) 的开关函数区分两条存储路径(float16/float32,详见 u2-l3、u4-l3),所以 `dependencies` 里 scipy 不写窗口。去掉这条 CI 的后果:旧 scipy 路径失去回归保护,某次改动可能在「老环境用户」处悄悄坏掉——双支持的成本正是这样持续支付的。这是一个很好的工程权衡样本:支持面越宽,测试矩阵越贵。

## 5. 综合实践

**任务:从零走通「建环境 → 两步安装 → first_run.py → 依赖清单标注」全流程。**

这是本讲的主实践。它把 4.1(两步安装与版本配对)、4.2(依赖合同与落点)、4.3(官方环境的对照)全部串起来。如果你在 u1-l1 的综合实践里已经装好了环境,直接从第 3 步开始,并补做依赖标注部分。

### 5.1 实践目标

- 得到一个可反复使用、可复现(记录了全部版本号)的 scispaCy 环境;
- 产出你的第一个正式脚本 `first_run.py`,以后每换环境都可用它做「三分钟体检」;
- 交出一张有源码证据的「依赖 → 功能」标注表(本讲实践任务的指定产出)。

### 5.2 操作步骤

**第 1 步:建虚拟环境**(Python 选 3.10~3.12;依据 [pyproject.toml:L39](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/pyproject.toml#L39) 与 [README.md:L30-L48](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L30-L48)):

```bash
python -m venv .venv && source .venv/bin/activate
```

**第 2 步:两步安装**(命令出处 [README.md:L13-L23](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L13-L23),URL 取自 [README.md:L78](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L78)):

```bash
pip install scispacy
pip install https://s3-us-west-2.amazonaws.com/ai2-s2-scispacy/releases/v0.5.4/en_core_sci_sm-0.5.4.tar.gz
pip freeze > environment.lock.txt        # 把复现环境所需的版本组合固化下来
```

**第 3 步:编写 first_run.py。** 以下为**示例代码**(非项目源码),文本取自 README 官方缩写检测示例([README.md:L111-L114](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L111-L114)):

```python
# first_run.py —— 示例代码(非项目源码)
import spacy

nlp = spacy.load("en_core_sci_sm")

text = ("Spinal and bulbar muscular atrophy (SBMA) is an inherited motor neuron disease "
        "caused by the expansion of a polyglutamine tract within the androgen receptor (AR). "
        "SBMA can be caused by this easily.")

doc = nlp(text)

print("管线组件:", nlp.pipe_names)
print()
print("--- 分词与词性 ---")
for token in doc:
    print(f"{token.i:3d}  {token.text!r:25s}  {token.pos_}")
print()
print("--- 实体(doc.ents) ---")
for ent in doc.ents:
    print(f"({ent.start_char:>3d}, {ent.end_char:>3d})  {ent.text!r}  label={ent.label_!r}")
```

运行:`python first_run.py`。

**第 4 步:依赖清单标注。** 对照 [requirements.in](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/requirements.in) 与 [pyproject.toml:L40-L51](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/pyproject.toml#L40-L51),填写下面这张表(空表交给你,参考答案见 5.4):

| 依赖 | 出现在 pyproject? | 出现在 requirements.in? | 源码 import 落点 | 服务的功能(分词/断句/链接/下载/其他) |
|:--|:--|:--|:--|:--|
| spacy | | | | |
| pysbd | | | | |
| nmslib | | | | |
| scikit-learn | | | | |
| scipy / numpy / joblib | | | | |
| requests | | | | |
| conllu / pandas | | | | |

### 5.3 需要观察的现象

1. **分词**:整句被切成了多少个 token?`SBMA)`、`polyglutamine`、`(AR)` 这类带括号/长词的片段是怎么切的?括号是否与缩写词分开?(定制分词器的规则在 u2-l1 精讲,这里先建立感性认识。)
2. **词性**:打印出的 `token.pos_` 列里,生物医学名词(如 `atrophy`、`receptor`)和普通词(如 `disease`)被标成什么?哪些词的词性让你意外?
3. **实体**:`doc.ents` 里有哪些 span?`label_` 是什么?——回忆 u1-l1 的结论:en_core_sci 系列的 NER 是**无类型的 mention detector**,你不应期待 PERSON/DATE 那样的标准类型标签。
4. **环境记录**:`pip show scispacy` 与 `pip show en-core-sci-sm` 的 Version 各是多少?两者的版本组合与 4.1.2 现实核查的结论是否对得上?
5. **依赖标注**:4.2.4 的检索你亲自做过一遍了吗?表里每一格都应该有一条「文件:行号」级别的证据。

### 5.4 预期结果

**first_run.py 的输出**:

- 管线组件列表与各列打印正常;
- **有官方记录可对照的部分**:README 的 EntityLinker 示例恰好也在同一段文本上运行过,官方记录显示 `doc.ents[1]` 是 `bulbar muscular atrophy`([README.md:L199-L202](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L199-L202))。你的输出里应当也能看到这个实体 span;
- **待本地验证的部分**:完整的 token 序列、每个 token 的词性、doc.ents 的完整清单与 label_ 取值——仓库内没有逐 token 的官方输出记录,以你本机结果为准;
- 若输出与上述官方记录偏差很大(比如一个实体都没有),先检查模型/库版本组合(5.5)。

**依赖清单标注表的参考答案**(与 4.2.2 的表格同源,此处按实践表格的口径重排):

| 依赖 | pyproject | requirements.in | 源码 import 落点 | 服务的功能 |
|:--|:--|:--|:--|:--|
| spacy | L41 | L6 | 全仓库 | 管线与一切组件的基座 |
| pysbd | L50 | L32 | [custom_sentence_segmenter.py:L3、L7](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/custom_sentence_segmenter.py#L3-L7) | **断句**(pysbd_sentencizer) |
| nmslib | L48 | L14 | [candidate_generation.py:L12-L13](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/candidate_generation.py#L12-L13) | **链接**(近似最近邻索引) |
| scikit-learn | L49 | L15 | [candidate_generation.py:L11](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/candidate_generation.py#L11) | **链接**(TF-IDF 向量器) |
| scipy / numpy / joblib | L42 / L46 / L47 | L5 / L1 / L13 | [candidate_generation.py:L8-L10](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/candidate_generation.py#L8-L10)、[util.py:L22-L24](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/util.py#L22-L24) | **链接**(稀疏矩阵/数值/并行) + scipy 版本开关 |
| requests | L43 | L9 | [file_cache.py:L14](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/file_cache.py#L14) | 远程资源下载(KB、索引、语料) |
| conllu / pandas | L44 / — | L10 / L8 | 当前无 import(见 4.2.4 考古) | 历史遗留(训练数据转换工具链时代) |
| **分词组件的额外第三方依赖** | **无** | **无** | [custom_tokenizer.py:L1-L9](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scispacy/custom_tokenizer.py#L1-L9) 只有 spacy 与自家 consts | **分词不引入任何第三方依赖** |
| (requirements.in 独有) | — | L7 spacy-lookups-data、L17-L26 测试工具、L29 twine | — | 训练查表数据(用途待确认)/测试/发布 |

一句话总结这张表:**链接功能是依赖大头,断句只靠一个轻量的 pysbd,分词零依赖——scispaCy 的重依赖几乎全部为实体链接服务**。

### 5.5 排错速查表

| 症状 | 最可能的原因 | 处理 |
|:--|:--|:--|
| `pip install scispacy` 直接报 Python 版本不满足 | 解释器不在 `>=3.9,<3.13` 窗口内(如 3.13 或 3.8) | 换 Python 3.10~3.12 重建虚拟环境([pyproject.toml:L39](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/pyproject.toml#L39)) |
| pip 在装 nmslib 时长时间编译/报编译错误 | 你的 Python 版本无预编译 wheel,pip 退回源码构建且缺编译器 | 装 gcc/g++/cmake;或换 Python 3.10;或干脆用 Dockerfile 环境(4.3)。注意 PyPI 0.6.2 在 Python≥3.10 装的是 nmslib-metabrainz 分支(4.2.3 ⑥),具体待本地验证 |
| `spacy.load("en_core_sci_sm")` 报找不到模型 | 模型没装、或装到另一个环境了 | 确认在**同一虚拟环境**里执行了第二步 URL 安装;`pip show en-core-sci-sm` 应能查到 |
| 加载时报组件/factory 相关错误 | 库与模型版本组合异常 | 对照 4.1.2 现实核查:以你安装版本的 README 模型表 URL 重装模型;核对 `pip show` 两者版本 |
| 想验证「到底是环境问题还是代码问题」 | — | 用官方 Dockerfile 环境(4.3.4 A 路线)做对照组——它与 CI 完全一致 |
| 装完一切正常,想全面自检 | — | 跑 [scripts/smoke_test.py:L11-L44](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scripts/smoke_test.py#L11-L44):逐个加载 8 个模型跑示例文本——注意它后面还会测 5 个 linker(需要下载各 KB 数据,比较重),自检装模型部分即可 |

## 6. 本讲小结

- **scispaCy = 库 + 模型两个产品**:两步安装(先 `pip install scispacy`,再按 README 模型表 URL 装模型);模型随 release 批次发布到 S3 的 `releases/{版本}` 目录,URL 版本必须与库版本配对([README.md:L60-L61](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/README.md#L60-L61)),但仓库现状是 0.6.x 各版本沿用了 v0.5.4 批次的模型链接——以你安装版本的 README 为准,并用 `pip show` 核对。
- **pyproject.toml 是 pip 真正执行的合同**:`requires-python = ">=3.9,<3.13"` 硬性把关;9 项依赖里,链接功能独占 nmslib/scikit-learn/scipy/numpy/joblib,断句只靠 pysbd,分词零第三方依赖;`numpy<2.0` 等约束的**原因写在注释里**——读约束要连注释一起读。
- **HEAD ≠ PyPI 已发布版**:v0.6.2 tag(ac03b40)发布在先,HEAD 又前进了 3 个提交,nmslib 依赖从「环境标记分叉」统一为 `>=2.1.2`;动手时以 `pip show`/`pip list` 的实际结果为准。
- **requirements.in + Dockerfile = 官方开发环境**:清单比用户合同多测试/发布/训练工具、spacy 窗口更窄;Dockerfile 按「系统工具链 → 依赖清单 → 模型 → 代码最后」分层构建,代码放最后是为了不击穿依赖层缓存;容器不安装 scispacy 本体,源码靠工作目录 import——它是开发容器,与用户侧 pip 安装是两条路。
- **排错心法**:环境问题先分层定位(Python 版本 → 依赖解析/编译 → 模型配对),拿官方 Dockerfile 环境做「已知好环境」对照组,再用 `scripts/smoke_test.py` 做装机自检。

## 7. 下一步学习建议

- **下一讲(u1-l3)「仓库结构与代码地图」**:本讲你已经在文件层面来回穿梭(README、pyproject、Dockerfile、scripts/),下一讲把整个仓库的目录树和 `scispacy/` 下每个模块的职责画成一张地图,「遇到问题去哪个文件看」从此有章法。
- **u1-l4「spaCy 管线与自定义组件机制」**:本讲的 `first_run.py` 打印了 `nlp.pipe_names`,但组件是如何注册、如何被 `add_pipe` 装配、结果为何写在 `._.xxx` 扩展属性上——这些读懂 scispaCy 源码的前置机制在 u1-l4 系统讲解,**请勿跳过**。
- **预告主线**:u2 进入预处理(定制分词器与 pySBD 断句——你会重新审视本讲 first_run.py 里的分词输出,这次知其所以然);u3 规则抽取;u4 实体链接(本讲埋下的 nmslib/scipy/TF-IDF 伏笔全部在那里兑现)。
- **本讲随手可做的加深**:
  - 通读 [scripts/smoke_test.py](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/scripts/smoke_test.py)(89 行,10 分钟),它就是 RELEASE.md 说的「发布自检」工具,也是你装机后的第一道体检;
  - 用 `git log --oneline v0.6.2..HEAD` 看看 HEAD 比 tag 多了什么——把本讲的「HEAD vs 发布版」差异亲眼看一遍;
  - 如果你走了 Docker 路线,试着把 [Dockerfile:L21](https://github.com/allenai/scispacy/blob/eacccd4ef3e7ef13d4aa35700e718bd4318ded17/Dockerfile#L21) 的模型换成 `en_core_sci_md` 再 build,体会「层失效」的边界到底在哪一层。
