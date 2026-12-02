# PDF 过滤器：语言、表单与 SEO 垃圾检测

## 1. 本讲目标

学完本讲，你应该能够：

- 说清楚 olmocr 为什么要在 VLM 推理**之前**对输入 PDF 做「体检」，以及这道**输入侧闸门**与 u2-l8 讲过的 `--max_page_error_rate` **输出侧闸门**如何分工配合。
- 逐行读懂 `PdfFilter` 的三道过滤关卡：表单检测、lingua 语言检测、SEO/download spam 词频打分，以及两个「拿不准就保留」的安全分支。
- 手算垃圾词频阈值 0.004 的含义（平均每 250 个词里出现多于 1 个垃圾词就过滤），并能构造恰好卡在阈值边界上的文本。
- 掌握 `--apply_filter` 在 pipeline 中的接入点：为什么它默认关闭、为什么用 `functools.cache` 做惰性单例、检查发生在 worker 处理流程的哪个时机。

## 2. 前置知识

本讲会用到下面几个概念，先用通俗语言过一遍：

- **pdftotext**：poppler 工具集（u1-l2 安装的 `poppler-utils`）里负责「从 PDF 抽取内嵌文本」的命令行工具。注意它和 u2-l3 见过的 `pdftoppm`（把页面渲染成图片）是同一工具集的两个兄弟：一个抽文字、一个出图像。本讲里 pdftotext 扮演的角色是「廉价的初检员」——不用 GPU，就能大致看出这份 PDF 里装的是什么。
- **AcroForm 表单**：PDF 格式里允许嵌入「可交互填写字段」（比如你在银行网站上下载的、用 Adobe Acrobat 填写的退税表单）。这类文档的正文本质上是给软件读的字段标签和空框，不是给人连续阅读的文章，对语料来说通常是噪音。
- **语言检测（language detection）**：给定一段文本，判断它最可能是哪种自然语言。本讲用到的 `lingua` 库基于 n-gram 统计模型做判断，纯 CPU 计算、无需网络。检测结果可以是「检测不出来」（返回 `None`）——这个 `None` 在本讲里会反复出现，它有特殊含义。
- **词频（word frequency）**：一段文本里某个词出现的次数除以总词数。SEO 垃圾页的典型特征是 `download`、`pdf`、`free` 这类「钓鱼词」的密度异常高。
- **`functools.cache`**：Python 标准库的装饰器，被装饰的函数只在第一次被调用时真正执行，之后所有调用直接返回第一次的结果。本讲会看到它被用来做「惰性单例」。
- **过滤器的取舍哲学**：任何过滤器都会犯两种错——**错杀**（把好文档当垃圾扔掉，永远损失）和**漏杀**（把垃圾文档放进来，只是浪费一点后续算力）。olmocr 的过滤器整体取向是「有明确证据才踢、证据不足就留」，这个取向会在后面每一处细节里反复体现。

## 3. 本讲源码地图

| 文件 | 作用 |
| --- | --- |
| `olmocr/filter/filter.py` | 本讲主角：`PdfFilter` 类的完整实现，以及一个可独立运行的 S3 批量过滤脚本 |
| `olmocr/filter/__init__.py` | 从 `.filter` 导出 `PdfFilter`，测试代码经 `from olmocr.filter import PdfFilter` 引用 |
| `olmocr/pipeline.py` | 过滤器的消费方：`--apply_filter` 参数定义、`get_pdf_filter` 惰性缓存、`process_single_pdf` 中的调用点 |
| `tests/test_filter.py` | 仓库自带的过滤器单元测试，验证表单检测行为 |
| `tests/gnarly_pdfs/` | 各种「刁钻」样例 PDF，本讲实践的实验材料 |
| `pyproject.toml` | `lingua-language-detection` 与 `pypdf` 都是核心依赖（轻量安装也包含） |

## 4. 核心概念与源码讲解

本讲拆成三个最小模块：

1. **PdfFilter**——类的设计与 pipeline 接入点（惰性缓存）；
2. **`_is_download_spam`**——SEO 垃圾词频打分算法与 0.004 阈值；
3. **语言检测过滤**——`filter_out_pdf` 的完整判定流程，把表单检测、文本抽取、语言判定、垃圾判定串成一条流水线。

### 4.1 模块一：PdfFilter 类与流水线接入点

#### 4.1.1 概念说明

当你要用 VLM 处理百万份 PDF 时，一个朴素的成本账是：**每页都要过一次 7B 模型推理，GPU 时间是整个系统里最贵的资源**。如果语料里混着大量明显没有价值的文档——空表单、看不懂的火星文、SEO 垃圾农场生成的「Download Free PDF eBook」页——先花几秒 CPU 时间把它们拦下来，比让它们白白烧掉几十分钟 GPU 划算得多。

`PdfFilter` 就是这个「先体检、再住院」的守门员。它的定位有三个要点：

- **纯 CPU**：只用 pypdf 读结构、用 pdftotext 抽文本、用 lingua 做语言检测，完全不碰 GPU。
- **每文档一次**：判定粒度是「整份 PDF 留不留」，而不是逐页判定（逐页的质量裁决是 u2-l8 的 `--max_page_error_rate` 的事）。
- **默认关闭**：pipeline 里要显式加 `--apply_filter` 才启用。因为「要不要过滤、留什么语言」高度依赖你的语料目标（比如英文科研语料 vs 多语言语料），通用工具默认不替用户做这种决定。

#### 4.1.2 核心流程

先看它在 pipeline 里是怎么被「接电」的，流程如下：

1. 用户运行 `olmocr` 时显式带上 `--apply_filter`。
2. worker 从队列领到一个工作项（一组 PDF 路径），把其中每份 PDF 下载到本地临时文件（见 u2-l2：输入收集阶段只做格式分类，不做内容过滤；**内容过滤发生在 worker 拿到文件字节之后**）。
3. `process_single_pdf` 先用 pypdf 数一下页数，然后才调用过滤器：

   ```text
   process_single_pdf(pdf):
       num_pages = 数页数
       if --apply_filter 且 filter_out_pdf(本地文件) == True:
           return None            # 这份文档到此为止，省下全部逐页推理
       逐页创建 process_page 任务 ...
   ```

4. 被过滤的文档直接返回 `None`，不会出现在最终 results 里，也不会写 done flag 之外的任何输出；没被过滤的文档才进入逐页渲染与推理。

这里有一个关键的工程细节：构造一个 `PdfFilter` 实例本身是**很贵的**——它要在内存里预加载 lingua 的全部语言模型。所以 pipeline 没有在模块加载时直接构造它，而是用了 `functools.cache` + lambda 的组合做**惰性单例**：

```text
get_pdf_filter = cache(lambda: PdfFilter(...))
                      │
                      ├── 第一次被调用 → 真正构造（加载 lingua 模型，慢）
                      └── 之后的每次调用 → 直接返回同一个对象（零成本）
```

而调用点写的是 `args.apply_filter and get_pdf_filter().filter_out_pdf(...)`——`and` 短路求值意味着：**只要用户没传 `--apply_filter`，`get_pdf_filter()` 一次都不会被调用，那堆昂贵的语言模型永远不会加载**。这就是「cached so it will only get loaded when/if you need it」注释的含义。

#### 4.1.3 源码精读

先看类的构造函数。四个参数里三个带默认值，其中垃圾阈值默认就是本讲重点 0.004：

- [olmocr/filter/filter.py:14-27](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/filter/filter.py#L14-L27)：`PdfFilter.__init__`。第 23 行用 `LanguageDetectorBuilder.from_all_languages().with_preloaded_language_models().build()` 构造 lingua 检测器——`with_preloaded_language_models()` 会把所有语言的检测模型一次性读进内存，这就是构造慢的原因。第 24 行说明：调用方不传 `languages_to_keep` 时默认只留英语（注意默认值是 `[Language.ENGLISH]`，**不含** `None`，与 pipeline 实际传入的集合不同，后面细说）。

- [olmocr/pipeline.py:90-91](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L90-L91)：pipeline 模块级的惰性缓存定义。注释原文「Filter object, cached so it will only get loaded when/if you need it」。注意这里传入的保留集合是 `{Language.ENGLISH, None}`——多了一个 `None`，表示「检测不出语言的文档也保留」。

- [olmocr/pipeline.py:1226](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L1226)：`--apply_filter` 的 argparse 定义，`action="store_true"` 意味着默认为 `False`（不启用）。help 文案「Apply basic filtering to English pdfs which are not forms, and not likely seo spam」一句话概括了整个过滤器的策略。

- [olmocr/pipeline.py:540-542](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L540-L542)：调用点。位于 `process_single_pdf` 内部——先数完页数（[olmocr/pipeline.py:530-536](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L530-L536)），再过滤，然后才创建逐页任务（[olmocr/pipeline.py:548-551](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L548-L551)）。返回 `None` 即整篇文档被丢弃。

- [olmocr/filter/filter.py:1-11](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/filter/filter.py#L1-L11)：依赖一览——`lingua`（语言检测）与 `pypdf`（PDF 结构读取）都在核心依赖里（[pyproject.toml:25-28](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/pyproject.toml#L25-L28)），所以轻量安装（u1-l2 的 `pip install olmocr`）就能跑本讲全部实践。

#### 4.1.4 代码实践

**实践目标**：亲眼验证「惰性单例」行为——第一次构造很慢，之后零成本，且拿到的是同一个对象。

**操作步骤**（示例代码，在仓库根目录运行；需要已按 u1-l2 装好 olmocr）：

```python
# lazy_filter_probe.py —— 示例代码
import time
from olmocr.pipeline import get_pdf_filter

t0 = time.perf_counter()
f1 = get_pdf_filter()
t_first = time.perf_counter() - t0

t0 = time.perf_counter()
f2 = get_pdf_filter()
t_second = time.perf_counter() - t0

print(f"第一次调用耗时: {t_first:.2f}s")
print(f"第二次调用耗时: {t_second:.6f}s")
print(f"两次是同一个对象: {f1 is f2}")
```

**需要观察的现象**：

1. 第一次调用会有明显的等待（要加载 lingua 全部语言模型，可能数秒到数十秒，取决于机器）。
2. 第二次调用几乎为 0。
3. `f1 is f2` 为 `True`——`functools.cache` 生效。

**预期结果**：三条现象都应成立（由 [olmocr/pipeline.py:91](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L91) 的 `cache(...)` 语义保证）。具体耗时数值**待本地验证**。

#### 4.1.5 小练习与答案

**练习 1**：为什么把 `PdfFilter` 的构造包在 `lambda` 里再用 `cache`，而不是在模块顶部直接写 `PDF_FILTER = PdfFilter(...)`？

**答案**：直接构造会在 `import olmocr.pipeline` 时（也就是**每次**运行 olmocr，包括 `--stats` 这类不碰文档内容的短路模式）都付出加载全部 lingua 语言模型的时间和内存。包进 `lambda` 后，构造被推迟到第一次真正调用 `get_pdf_filter()`；配合调用点的 `args.apply_filter and ...` 短路，不用过滤就永远不加载。

**练习 2**：过滤检查为什么放在「数页数之后、创建逐页任务之前」？

**答案**：数页数无论如何都需要（后续逐页循环要用 `num_pages`），成本已经付了；而放在逐页任务创建之前，意味着被过滤的文档连一次页面渲染、一次模型推理都不会发生——拦一份文档就省下它全部页数的 GPU 成本，拦截越早省钱越多。

**练习 3**：`filter_out_pdf` 是一个同步阻塞函数，却直接在 `async` 函数 `process_single_pdf` 里被调用。这会造成什么影响？为什么项目接受这个取舍？

**答案**：调用期间整个事件循环被阻塞，其他协程（渲染、请求、其他 worker 的推进）都要等它返回。但 `filter_out_pdf` 内部最重的操作是带 60 秒超时的 pdftotext 子进程（见 4.3.3），且每个文档只发生一次、通常毫秒到秒级完成；相比为它引入 `asyncio.to_thread` 的复杂度，项目选择了直接调用。这是「偶尔阻塞但简单可靠」对「处处异步但复杂」的典型工程取舍。

### 4.2 模块二：`_is_download_spam`——SEO 垃圾词频判定

#### 4.2.1 概念说明

互联网上存在大量「PDF 下载农场」页面：它们不是真正的文档，而是为了骗搜索引擎流量而生成的「Download Free PDF of 《某书名》 Now! Also available in EPUB and MOBI」式文字墙。对训练语料或批量 OCR 来说，这类页面是纯毒药。

怎么用最便宜、最可解释的方式识别它们？`_is_download_spam` 的思路朴素得可爱：

- 准备一份**垃圾词表**（11 个词）；
- 数一数文本里这些词**出现了多少次**；
- 算它们占总词数的**比例**，超过阈值就判垃圾。

不需要模型、不需要 GPU、结果可手算可复现——这是启发式规则的典范。

#### 4.2.2 核心流程

判定流程一共五步：

```text
输入 base_text（pdftotext 抽出的前 5 页文本）
 1. strip + lower          → 统一小写
 2. re.sub(r"\W+", " ", …) → 把所有非单词字符的连续段压成一个空格
 3. split + Counter        → 得到每个词的出现次数与总词数 N
 4. seo_score = 词表中所有命中词的计数之和
 5. 返回 (seo_score / N) > 0.004
```

写成公式就是：

\[ r \;=\; \frac{c_{\text{spam}}}{N} \;>\; \tau, \qquad \tau = 0.004 = \frac{1}{250} \]

其中 \( c_{\text{spam}} \) 是垃圾词命中总数，\( N \) 是清洗后的总词数。阈值的直白读法：**平均每 250 个词里出现多于 1 个垃圾词，就判为垃圾**。注意比较用的是严格大于 `>`，恰好等于 \( 1/250 \) 时不算——差一个词的文本放行，再次体现「拿不准就放过」的取向。

正则 `\W+` 在 Python 里等价于「非 `[a-zA-Z0-9_]`」字符，所以标点、换行、花哨符号都被压成空格：`"Now!"` 变成 `"now"`，`"e-book"` 变成 `"e book"`（不再命中 `ebook`），大小写差异被 lower 抹平。

#### 4.2.3 源码精读

- [olmocr/filter/filter.py:35-62](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/filter/filter.py#L35-L62)：`_is_download_spam` 全函数，26 行。

- [olmocr/filter/filter.py:36-49](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/filter/filter.py#L36-L49)：垃圾词表。前八个（download/pdf/epub/mobi/free/ebook/file/save）是下载农场的招牌词；后三个（casino/viagra/cialis）加上 ciprofloxacin 是经典 web 垃圾/制药垃圾词，顺带兜住伪装成文档站的垃圾站。

- [olmocr/filter/filter.py:51-55](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/filter/filter.py#L51-L55)：清洗与计数——lower、`\W+` 归一、`Counter`。空文本（`total_words == 0`）在第 57-58 行直接返回 `False`（不判垃圾），这是防御性分支。

- [olmocr/filter/filter.py:60-62](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/filter/filter.py#L60-L62)：`Counter` 直接支持下标访问，未出现的词返回 0，所以一行 `sum` 就能算出全部命中数；最后与 `self.download_spam_threshold` 比较——阈值是构造参数（[olmocr/filter/filter.py:20](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/filter/filter.py#L20)），默认 0.004，可调。

#### 4.2.4 代码实践

**实践目标**：构造一段垃圾文本与一段正常文本，验证判定结果；再做一次精确踩线的边界实验。

**操作步骤**（示例代码；先构造一次 `PdfFilter` 并全程复用——构造很贵，这正是在模仿 pipeline 的缓存设计）：

```python
# spam_probe.py —— 示例代码
from olmocr.filter import PdfFilter

flt = PdfFilter(languages_to_keep=None)  # 本实践只用 _is_download_spam，语言参数无所谓

# ① 垃圾文本
spam_text = (
    "Download Free PDF eBook Now! "
    "Download the EPUB and MOBI file for free. "
    "Save the ebook file today. "
    "PDF download link below."
)
print(flt._is_download_spam(spam_text))   # 预期 True

# ② 正常学术文本
normal_text = "This paper studies language models for document understanding. We evaluate our method on several public benchmarks."
print(flt._is_download_spam(normal_text)) # 预期 False

# ③ 边界实验：垃圾词占比恰好卡在 1/250 附近
text_249 = "pdf " + "word " * 248   # 249 个词，其中 1 个是 pdf
text_250 = "pdf " + "word " * 249   # 250 个词，其中 1 个是 pdf
print(flt._is_download_spam(text_249))   # 1/249 ≈ 0.004016 > 0.004 → 预期 True
print(flt._is_download_spam(text_250))   # 1/250 = 0.004，不严格大于 → 预期 False
```

**需要观察的现象与预期结果**（以下为按 [olmocr/filter/filter.py:51-62](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/filter/filter.py#L51-L62) 的逻辑手算的推导，请运行确认）：

1. ① 的清洗结果共 22 个词，垃圾词命中 `download×3 + free×2 + pdf×2 + ebook×2 + epub×1 + mobi×1 + file×2 + save×1 = 14` 个，\( 14/22 \approx 0.636 > 0.004 \) → `True`。
2. ② 共 16 个词，零命中 → `False`。
3. ③ 展示了阈值的锋利程度：249 个词里**一个** `pdf` 就足以判垃圾（\( 1/249 \approx 0.004016 > 0.004 \)），而 250 个词里同样一个 `pdf` 恰好压线放行。可见这个规则对「文本本身很短、又偶尔提到 pdf」的文档相当敏感——但结合 4.3 会看到，短文本根本走不到这一步（会被 `<200` 字符安全分支提前放行），两个分支配合得很巧妙。

#### 4.2.5 小练习与答案

**练习 1**：文本 `"Get the e-book for free, it's a bestseller!"` 会被判垃圾吗？

**答案**：清洗后变成 `"get the e book for free it s a bestseller"`——`e-book` 被拆成 `e` 和 `book` 两个词，不再命中词表里的 `ebook`，这是 `\W+` 归一化的一个有趣副作用。但请注意：命中虽只剩 `free` 一个，总词数也只有 10，\( 1/10 = 0.1 > 0.004 \)，所以**仍然判垃圾**！这个反直觉的例子揭示了垃圾判定的真正适用范围：它只在「文本足够长」时才有意义——短文本里一个垃圾词的密度就足以超标。而真实管线里恰好不会出这种冤案，因为不足 200 字符的短文本早在 4.3 的安全分支就被放行，根本走不到垃圾判定这一步；能走到这里的都是长文本，密度判定因此是合理的。

**练习 2**：词表里为什么有 `casino`、`viagra`、`ciprofloxacin` 这些和「PDF 下载」无关的词？

**答案**：这份词表混编了两类 web 垃圾：下载农场招牌词（download/pdf/epub/mobi/free/ebook/file/save）和经典垃圾站关键词（casino、viagra、cialis、ciprofloxacin）。垃圾站经常互相伪装、换皮，一次兜住两类更省心；而且多几个词只会让 `Counter` 下标访问多判几次 0，几乎不增加成本。

**练习 3**：如果把阈值调到 0.4，会发生什么？

**答案**：垃圾词要占到全文四成才会被判垃圾——除了纯文字墙式的极端垃圾页，几乎不会再有文档被过滤，spam 检查形同虚设。反过来调到 0.0001 则任何正常文档里出现一两个 `file`、`save` 都可能被判垃圾。0.004（1/250）是一个「正常英文文档几乎不可能命中、垃圾文字墙必然命中」的经验分界。

### 4.3 模块三：语言检测与 `filter_out_pdf` 全流程

#### 4.3.1 概念说明

`filter_out_pdf` 是把所有关卡串起来的总调度，返回 `True` 表示「这份 PDF 有问题，过滤掉」。它的判定顺序经过精心编排，先看全貌：

| 顺序 | 检查 | 结果为「踢」的条件 | 结果为「留」的条件 |
| --- | --- | --- | --- |
| 1 | 打开 PDF（pypdf） | 抛任何异常（如文件损坏） | —— |
| 2 | 表单检测 | `get_form_text_fields()` 返回非空 | —— |
| 3 | pdftotext 抽前 5 页 | 返回码非 0 | —— |
| 4 | 文本量安全检查 | —— | 文本不足 200 字符 → **保留** |
| 5 | 字母占比安全检查 | —— | 字母占比 < 50% → **保留** |
| 6 | 语言检测 | 检测结果 ∉ 保留集合 | —— |
| 7 | 垃圾词频 | 命中 4.2 的阈值 | —— |
| 8 | 全部通过 | —— | **保留** |

三个设计决策值得先咀嚼：

- **表单为什么踢**：AcroForm 表单的「文本」是字段标签（`Name: ____`、`Date: ____`），转成自然语言语料毫无价值，所以 `get_form_text_fields()` 能取到文本字段就整体踢掉。注意它检查的是整个文档对象结构，不受「前 5 页」限制——仓库测试用的样例就叫 `form_on_later_pages.pdf`。
- **检测不出语言 ≠ 坏文档**：lingua 的 `detect_language_of` 在文本太乱时会返回 `None`。pipeline 的保留集合是 `{Language.ENGLISH, None}`——`None` 也保留。为什么？因为「pdftotext 抽出来的文本乱到认不出语言」的文档，往往正是**扫描件**（内嵌文本层残缺或根本没有），而扫描件恰恰是 VLM 最能发挥价值的地方。这个 `None` 是「别把我的 OCR 主力军误杀」的保险丝。[olmocr/filter/filter.py:150](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/filter/filter.py#L150) 的注释原文写得很直白：「none means could not detect language, that's okay keep it, might be an OCR」。
- **两道「安全保留」在语言检测之前**：文本不足 200 字符、或字母占比不足一半的文档直接保留、跳过语言和垃圾判定。理由同上——**信号不足时不做裁决**。这也顺带省了 lingua 的计算量。

另外注意一个容易混淆的细节：pipeline 传入的保留集合含 `None`，但 `PdfFilter` 构造函数的默认值是 `[Language.ENGLISH]`（[olmocr/filter/filter.py:24](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/filter/filter.py#L24)），**不含** `None`。所以单独 `PdfFilter()` 使用时行为更严格——检测不出语言的文档会被踢。想复现 pipeline 行为必须显式传 `{Language.ENGLISH, None}`。

#### 4.3.2 核心流程

把判定过程整理成伪代码：

```text
filter_out_pdf(local_pdf_path) → bool   # True = 过滤掉
    try:
        reader = PdfReader(local_pdf_path)
        if 开了表单检查 and reader.get_form_text_fields():
            log "because it's a form"
            return True
    except 任何异常:
        log "Error reading PDF"
        return True

    r = subprocess.run(["pdftotext", "-f", "1", "-l", "5", 路径, "-"], timeout=60)
    if r.returncode != 0:
        return True
    base_text = r.stdout.decode("utf-8")

    if len(base_text) < 200:        # 信号不足
        log "not enough text … on the safe side"
        return False                # 保留
    if 字母数 / len(base_text) < 0.50:
        log "might be OCRed badly … on the safe side"
        return False                # 保留

    language = language_detector.detect_language_of(base_text)
    if language not in languages_to_keep:
        log "because language was {language}"
        return True

    if 开了垃圾检查 and _is_download_spam(base_text):
        log "because of SEO/download spam"
        return True

    return False                    # 保留
```

#### 4.3.3 源码精读

- [olmocr/filter/filter.py:65-76](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/filter/filter.py#L65-L76)：打开与表单检测。注意 `try` 块只覆盖「打开 + 表单检查」这一段——任何异常（如损坏文件）都收敛为「过滤掉」并记 warning，绝不让异常炸到调用方。

- [olmocr/filter/filter.py:29-33](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/filter/filter.py#L29-L33)：`_is_form` 的全部实现——一行真值判断。pypdf 的 `get_form_text_fields()` 返回「表单文本字段名 → 字段对象」的字典，无表单时返回空/None，直接用真值判断即可。

- [olmocr/filter/filter.py:79-89](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/filter/filter.py#L79-L89)：用 pdftotext 抽**前 5 页**（`-f 1 -l 5`）文本，60 秒超时，输出到 stdout（`"-"`）再解码。只取前 5 页是速度与代表性的折中——判定文档语言/是否垃圾，不需要读完几百页。**注意：这个 subprocess 调用在 try 块之外**，如果 pdftotext 超时抛出 `TimeoutExpired`，异常会一路传到 pipeline 的 `process_single_pdf` 外层 except，文档同样被丢弃，只是走的是异常日志路径（见 4.3.5 练习 3）。

- [olmocr/filter/filter.py:91-99](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/filter/filter.py#L91-L99)：两道安全保留。`len(base_text) < 200` 用**字符数**衡量文本量；`alpha_count / len(base_text) < 0.50` 里的分母包含空格标点——正常英文文本字母占比约八成，扫描件的残缺文本层往往远低于一半。两条日志都以「Keeping … on the safe side」开头，自我解释了取向。

- [olmocr/filter/filter.py:101-110](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/filter/filter.py#L101-L110)：语言检测与垃圾判定两连踢，每条都有对应的 INFO 日志（`because language was …`、`because of SEO/download spam`）。日志来自 [olmocr/filter/filter.py:10-11](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/filter/filter.py#L10-L11) 配置的模块 logger——顺带一提，第 11 行在**模块被导入时**就执行了 `logging.basicConfig(level=logging.INFO)`，所以只要 import 过这个模块，根日志器就被配置好了，这是 import 副作用，读代码时值得留意。

- [olmocr/filter/filter.py:115-203](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/filter/filter.py#L115-L203)：`if __name__ == "__main__"` 块——过滤器脱离 pipeline 的**原始用法**：从硬编码路径读入约 100 万条 S3 PDF 路径，用 `ProcessPoolExecutor` 以「最多 20 个在途 future」的滑动窗口并发下载、过滤，把结果分写 `keep`/`remove` 两个清单文件。这正是它在真实语料清洗（S2 学术 PDF 语料）中的角色：在昂贵的 OCR 之前先做廉价的大规模体检。这个脚本是理解「过滤器为何存在」的最好上下文。

- [tests/test_filter.py:10-17](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_filter.py#L10-L17)：仓库自带的单元测试。用 `form_on_later_pages.pdf` 验证：开表单检查 → 被过滤（`assertTrue`）；关表单检查（`apply_form_check=False`）→ 通过后续检查被保留（`assertFalse`）。这说明该样例的正文文本是「留得下」的，只有表单是踢出理由。

#### 4.3.4 代码实践

**实践目标**：用 pipeline 同款配置对 `tests/gnarly_pdfs/` 里的真实样例做一次「语料体检」，记录每份 PDF 的去留与原因日志。

**操作步骤**（示例代码，在仓库根目录运行；需要 pdftotext 已安装，见 u1-l2；首次构造 `PdfFilter` 较慢，请耐心）：

```python
# sweep_gnarly.py —— 示例代码
import glob, logging, os

logging.basicConfig(level=logging.INFO, format="%(levelname)s %(name)s: %(message)s")
logging.getLogger("pypdf").setLevel(logging.ERROR)   # 学 filter.py __main__ 的做法，让日志清爽

from lingua import Language
from olmocr.filter import PdfFilter

flt = PdfFilter(
    languages_to_keep={Language.ENGLISH, None},   # 与 pipeline.py:91 完全一致的配置
    apply_download_spam_check=True,
    apply_form_check=True,
)

report = []
for pdf in sorted(glob.glob("tests/gnarly_pdfs/*.pdf")):
    filtered = flt.filter_out_pdf(pdf)
    report.append(("过滤" if filtered else "保留", os.path.basename(pdf)))

print(f"共 {len(report)} 份，踢出 {sum(1 for r, _ in report if r == '过滤')} 份")
for verdict, name in report:
    print(f"{verdict}\t{name}")
```

**需要观察的现象**：

1. 每份被踢的 PDF 前面都应出现一条对应的 INFO 日志（`because it's a form` / `because language was …` / `because of SEO/download spam`）；被保留的则要么静默通过，要么打出「on the safe side」日志。
2. `form_on_later_pages.pdf` **必然**被踢——这是仓库测试 [tests/test_filter.py:13](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_filter.py#L13) 断言过的行为，可以当作你环境跑通了的锚点。

**预期结果**（依据源码逻辑与样例性质推断，完整清单**待本地验证**）：

| 样例（部分） | 预期 | 依据 |
| --- | --- | --- |
| `form_on_later_pages.pdf` | 过滤（表单） | 仓库测试直接断言 |
| `horribleocr.pdf`、`handwriting_bad_ocr.pdf`、`most_content_in_image_form.pdf`、`edgar_image.pdf` | 倾向保留 | 扫描/图像型文档，pdftotext 抽到的文本少，大概率走 `<200` 字符或字母占比不足的安全保留分支 |
| `olmo-page-1.pdf`、`dolma-page-1.pdf`、`edgar.pdf`、`newspaper.pdf`、`bws_book_ch2.pdf` | 倾向保留 | 有正常英文内嵌文本，语言检测应为 ENGLISH 且垃圾词密度极低 |
| 其余样例 | 待本地验证 | 需要实际跑一遍看日志 |

请把你机器上的实际结果与上表对照，重点记录**每一条踢出日志的措辞**——它们与 [olmocr/filter/filter.py:64-112](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/filter/filter.py#L64-L112) 中的 `logger.info` 文案一一对应，能帮你把「现象」钉回「源码」。

#### 4.3.5 小练习与答案

**练习 1**：为什么「文本不足 200 字符」的文档直接**保留**，而不是「文本都没有，肯定没价值，踢掉」？

**答案**：因为 pdftotext 只能抽**内嵌文本层**（见 u4-l1 对 PDF 内容结构的讲解）。扫描件的文本层是空的或残缺的——pdftotext 抽不出东西，恰恰说明它需要 OCR，而 OCR 正是 olmocr 的主业。此时踢掉等于把主力工作对象扔了；保留最多浪费一点 GPU 成本，这与整个过滤器「有明确证据才踢」的取向一致。

**练习 2**：保留集合 `{Language.ENGLISH, None}` 里的 `None` 是什么？如果漏掉它会怎样？

**答案**：`None` 是 lingua `detect_language_of` 在「无法可靠判断语言」时的返回值。漏掉它（比如用默认构造）会让所有「文本乱到认不出语言」的文档被踢——包括大量扫描件和 OCR 质量差的文档，正是错误率最高的那批。pipeline 在 [olmocr/pipeline.py:91](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L91) 特意把它加进集合，filter.py 的 `__main__` 脚本（[olmocr/filter/filter.py:149-153](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/filter/filter.py#L149-L153)）也用同样配置并留下注释解释。

**练习 3**：如果某份 PDF 巨大且结构复杂，pdftotext 抽前 5 页跑了超过 60 秒，会发生什么？

**答案**：`subprocess.run(..., timeout=60)` 会抛 `TimeoutExpired`。细读 [olmocr/filter/filter.py:66-79](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/filter/filter.py#L66-L79) 可以发现：这个 subprocess 调用在 try 块**之外**，所以异常不会在 `filter_out_pdf` 内部被吞掉，而是一路抛到调用方 `process_single_pdf`（[olmocr/pipeline.py:570-572](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L570-L572)）的外层 `except`，整篇文档以「异常 + traceback 日志」的路径被丢弃。最终效果同样是丢弃，但走的是异常通道而非过滤通道——这类「两条路到同一个终点」的细节只有读源码才能发现。

**练习 4**：为什么垃圾判定（第 7 步）放在语言判定（第 6 步）**之后**？交换顺序有问题吗？

**答案**：功能上交换几乎无差别（两者只依赖 `base_text`），但现顺序下「英文垃圾」先被语言关卡放行、再被垃圾关卡拦下，日志会准确打出 `because of SEO/download spam` 而不是误导性的 `because language was …`——先排语言再排垃圾，能让每条踢出日志的**归因**更准确。同时 `_is_download_spam` 是纯 Python 计数，lingua 检测相对更重，把便宜的检查放最后并不会增加多少成本，反而让前面的关卡先短路。

## 5. 综合实践

**任务：给你的语料写一份「体检报告」。**

把本讲的三个模块串起来：构造（复用 pipeline 配置）→ 逐份体检 → 归类统计 → 输出报告。

1. **准备语料**：把 `tests/gnarly_pdfs/` 的所有 PDF 复制到一个独立目录（比如 `./my_corpus/`）。如果条件允许，再往里放一两个你自己的 PDF（英文论文、表单、非英文文档、扫描件各来一份更好）。
2. **写体检脚本**：基于 4.3.4 的 sweep 脚本扩展，为每份 PDF 记录四列信息：去留结果、踢出原因（从日志文案归类为 form / language / spam / safe-side-keep / clean）、总字符数（在脚本里自己再调一次 pdftotext 统计，或者复用 `subprocess` 输出）、所属关卡编号（对照 4.3.1 的表）。
3. **跑出报告**：输出一张 Markdown 表格，并统计各关卡踢出/保留的数量分布。
4. **对照源码归因**：每一条记录都要能回答「源码里哪一行做了这个决定」。例如 `form_on_later_pages.pdf` → [olmocr/filter/filter.py:71-73](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/filter/filter.py#L71-L73)。
5. **（可选，需 GPU 或外部 server）pipeline 级验证**：如果你已按 u1-l3/u3-l3 跑通过完整 pipeline，可以对比 `olmocr ./ws --pdfs ./my_corpus` 与 `olmocr ./ws --pdfs ./my_corpus --apply_filter` 两次运行：检查第二次的 INFO 日志里出现 `Filtering out pdf ...`（[olmocr/pipeline.py:541](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L541)），并且 `results/` 里的输出文档数比第一次少——少的数量应与体检报告中被踢数量一致。

完成后的报告就是一份「输入侧闸门」的完整快照：哪些文档因为什么证据被拦下、哪些因为证据不足被放行，一目了然。

## 6. 本讲小结

- `PdfFilter` 是 olmocr 的**输入侧质检闸门**：纯 CPU、整篇文档粒度、在 worker 下载文档之后与逐页推理之前运行，拦下一份文档就省下它全部页数的 GPU 成本；它默认关闭，需显式 `--apply_filter`，与 u2-l8 的输出侧闸门 `--max_page_error_rate` 首尾呼应。
- pipeline 用 `functools.cache` + lambda 把 `PdfFilter` 做成**惰性单例**（[olmocr/pipeline.py:90-91](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L90-L91)）：不用过滤就不加载昂贵的 lingua 全语言模型，用了也只加载一次。
- `_is_download_spam` 用 11 个垃圾词的**词频占比**判定 SEO 垃圾：\( c_{\text{spam}}/N > 0.004 \)（严格大于，平均每 250 词多于 1 个即踢）。
- `filter_out_pdf` 的判定顺序是「打开异常/表单/pdftotext 失败 → 踢；文本不足 200 字符或字母占比不足一半 → **安全保留**；语言 ∉ {ENGLISH, None} → 踢；垃圾词频超标 → 踢」——`None` 也在保留集合里，因为「认不出语言」的文档往往正是需要 OCR 的扫描件。
- 整个过滤器贯彻「有明确证据才踢、信号不足就留」的保守取向：错杀的代价（永久损失文档）远大于漏杀（浪费一点算力）。
- filter.py 的 `__main__` 块展示了过滤器的原始用法：以滑动窗口并发对百万级 S3 PDF 做 keep/remove 分拣——这正是它为真实语料清洗而生的证据。

## 7. 下一步学习建议

- 下一讲 **u4-l3（S3 工具函数）**：本讲的 `__main__` 脚本大量使用 `parse_s3_path` 与 boto3 下载，下一讲会系统讲解 `s3_utils.py` 的路径解析、glob 展开与带退避下载。
- 复习关联讲义：**u2-l8**（输出侧闸门 `max_page_error_rate`，与本讲构成完整质量体系）、**u4-l1**（pdftotext 的另一个角色——锚文本与 fallback）。
- 深入一个方向：把 filter.py `__main__` 里的「最多 20 个在途 future」滑动窗口模式读懂——它是一种比 `executor.map` 更精细的并发控制手法，值得抄进你自己的工具箱。
- 如果你想给过滤器扩展新关卡（比如按页数上限、按文件大小过滤），先想清楚两件事：它应该是「有明确证据才踢」还是「安全保留」？它的证据来自 pypdf 结构还是 pdftotext 文本？
