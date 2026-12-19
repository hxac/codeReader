# anchor 文本提取：多种 PDF 文本引擎

## 1. 本讲目标

学完本讲，你应该能够：

1. 说清楚什么是 anchor 文本（锚文本）：它从 PDF 的哪里来、当年为什么要塞进提示词、今天为什么不再塞。
2. 精读 [olmocr/prompts/anchor.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/anchor.py) 中的 `get_anchor_text` 分发器，理解它支持的五种引擎（`pdftotext`、`pdfium`、`pypdf`、`topcoherency`、`pdfreport`）各自的实现方式与差异。
3. 对比 `pdftotext` / `pdfium` / `pypdf` 三种文本提取引擎在「数字原生 PDF」与「扫描件」上的输出差异，并能解释原因。
4. 理解 `topcoherency` 模式的核心思想：用一个小语言模型（SmolLM-135M）给三段候选文本分别打「连贯性分」，择优返回，包括它背后的对数似然数学。
5. 知道 anchor 文本今天在 pipeline 中的新角色：`make_fallback_result` 里的 `pdftotext` 兜底，以及它在 buildsilver、bench runners、训练 dataloader 中仍然活跃的角落。

本讲是第 2 单元（pipeline 调用链）的延伸：我们在 u2-l4 已经学过提示词体系，当时提到过「锚文本」这个词——本讲就把这个词彻底讲透。

## 2. 前置知识

### 2.1 PDF 的两种内容形态：文本对象 vs 图像

PDF 页面内部的内容大致分两类（这是理解本讲一切差异的根基）：

- **文本对象（text object）**：数字原生（native digital）PDF 的正文以矢量形式存储——每串字符附带字体、编码映射（CMap）和绘制坐标。显示器把它渲染成字，提取器也可以把字直接「读」出来，完全不需要 OCR。
- **图像 XObject**：扫描件的页面其实只是一张（或多张）照片。照片里的「字」只是像素，PDF 内部没有任何文本对象。要读出这些字，只能靠 OCR 或视觉语言模型。

**关键推论**：任何「文本提取引擎」都只能读文本对象。扫描件对它们来说是一张白纸。这正是 olmocr 主体选择 VLM（视觉语言模型）路线的原因，也解释了为什么 `pdftotext` 在 pipeline 中只能当「兜底」而不是主角——扫描件恰恰是最需要 OCR 的场景，而它最无能。

### 2.2 什么是 anchor 文本

所谓 anchor 文本（锚文本），就是用传统工具从 PDF 文本对象里直接抽出来的那一段文字。它的特点是：

- **便宜**：不用模型推理，毫秒级。
- **有位置感**：抽出来的是「这页原本写了什么」的草稿，但阅读顺序、换行、连字往往一团糟。

早期 olmocr 的思路是「两条腿走路」：把页面渲染成图片给 VLM **看**，同时把 anchor 文本塞进提示词给模型**读**，让模型对着草稿做整理与校对。这叫 document anchoring（文档锚定）。

### 2.3 语言模型的对数似然（为 topcoherency 铺垫）

语言模型给一段文本 \( T = (t_1, t_2, \dots, t_N) \) 打分的方式是看它预测每个 token 的概率有多高：

\[ \text{score}(T) = \frac{1}{N}\sum_{i=1}^{N} \log P_\theta(t_i \mid t_{<i}) \]

直觉上：**越像人话的文本，模型预测它的每个词越轻松，平均对数似然越高（越接近 0）**；乱码、乱序、编码错乱的文本，模型每一步都预测不准，分数会低得多（大负数）。`topcoherency` 引擎正是利用这一点让语言模型当裁判。对数以自然对数为底时单位叫 nat（奈特），不熟悉的话可以先记住「分数越高越连贯」。

### 2.4 承接上一讲

u2-l4 中我们学过：当前推理使用的提示词是 `build_no_anchoring_v4_yaml_prompt()`——名字里的 **no_anchoring** 正是本讲的主角退场后留下的痕迹。本讲会讲清楚它退场前后的完整故事。

## 3. 本讲源码地图

| 文件 | 作用 |
|---|---|
| [olmocr/prompts/anchor.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/anchor.py) | 本讲主角：`get_anchor_text` 分发器 + 五种引擎的全部实现 |
| [olmocr/filter/coherency.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/filter/coherency.py) | SmolLM-135M 连贯性打分器，`topcoherency` 引擎的裁判 |
| [olmocr/pipeline.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py) | `make_fallback_result`（anchor 在 pipeline 中的唯一调用点）与 `--target_anchor_text_len` 参数 |
| [olmocr/prompts/prompts.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/prompts.py) | 新老提示词对照：anchor 注入版 vs 无锚版 |
| [olmocr/data/buildsilver.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/buildsilver.py) | `pdfreport` 引擎的现实使用方之一（GPT-4o silver 数据） |
| [olmocr/bench/runners/run_chatgpt.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/runners/run_chatgpt.py) | bench 的闭源模型基线也用 `pdfreport` 构造提示词 |
| [olmocr/train/dataloader.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/dataloader.py) | 训练侧的 anchor pipeline step：有锚版与无锚版并存 |
| [tests/test_anchor.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_anchor.py) | `pdfreport` 引擎的测试，观察断言的好材料 |
| tests/gnarly_pdfs/ | 37 个「难缠」样例 PDF，本讲实践的原料 |

一个值得先记下的全局事实（我用 `Grep` 全仓库验证过）：**`topcoherency` 引擎在仓库中没有任何调用方**；`get_document_coherency` 的唯一调用方就是 anchor.py 的 `topcoherency` 分支。它是一条休眠的实验性路径——但其中的思想值得学。

## 4. 核心概念与源码讲解

### 4.1 anchor 文本：VLM 的「草稿」与它的退役

#### 4.1.1 概念说明

把 anchor 文本放进提示词，就是给 VLM 一份「这页大概写了什么」的草稿。模型的任务从「从零辨认」变成「对着草稿校对整理」，在模型能力较弱的时代（7B 级 VLM 刚起步时），这份草稿能显著降低幻觉、提高保真度——尤其是对密集小字和复杂版面。

代价也很明显：草稿本身可能就是错的（错误的阅读顺序、OCR 错字、编码乱码），模型会被草稿「带偏」，甚至把草稿里的错误抄进输出。**当模型足够强，草稿从「拐杖」变成「枷锁」。** olmocr 的公开模型从某个版本起改为纯视觉：页面图片进，文本出，不再注入任何 anchor。

#### 4.1.2 核心流程

anchor 文本的生涯时间线：

```text
旧时代（有锚）:
  get_anchor_text(pdf, page, engine)          # 抽草稿
      ↓
  build_finetuning_prompt(base_text)          # 草稿塞进 RAW_TEXT_START ... RAW_TEXT_END
      ↓
  VLM 对照草稿输出正文

新时代（无锚）:
  build_no_anchoring_v4_yaml_prompt()         # 提示词不接收任何草稿参数
      ↓
  VLM 纯视觉输出正文
```

而 anchor 机制本身没有死，只是换了岗位：

1. **pipeline 兜底**：某页重试全部耗尽后，用 `pdftotext` 引擎抽文本顶上（见 4.4）。
2. **给闭源老师模型用**：buildsilver 和 bench runners 用 `pdfreport` 引擎为 GPT-4o / Claude / Gemini 构造带坐标的 anchor（见 4.4）。
3. **训练旧数据流**：dataloader 里保留了消费 anchor 的老 prompt step（见 4.4）。

#### 4.1.3 源码精读

先看旧时代怎么塞草稿——`build_finetuning_prompt` 把 `base_text` 原样嵌进提示词：

[olmocr/prompts/prompts.py:145-153](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/prompts.py#L145-L153)

```python
# This is a base prompt that will be used for training and running the fine tuned model
# It's simplified from the prompt which was used to generate the silver data, and can change from dataset to dataset
def build_finetuning_prompt(base_text: str) -> str:
    return (
        f"Below is the image of one page of a document, as well as some raw textual content that was previously extracted for it. "
        f"Just return the plain text representation of this document as if you were reading it naturally.\n"
        f"Do not hallucinate.\n"
        f"RAW_TEXT_START\n{base_text}\nRAW_TEXT_END"
    )
```

这段代码用 `RAW_TEXT_START` / `RAW_TEXT_END` 定界符把草稿包起来，还特意叮嘱「Do not hallucinate（不要幻觉）」——有草稿时代对幻觉的担忧可见一斑。

再看新时代的提示词——`build_no_anchoring_v4_yaml_prompt` **没有参数**，纯视觉指令：

[olmocr/prompts/prompts.py:164-170](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/prompts.py#L164-L170)

```python
def build_no_anchoring_v4_yaml_prompt() -> str:
    return (
        "Attached is one page of a document that you must process. "
        "Just return the plain text representation of this document as if you were reading it naturally. Convert equations to LateX and tables to HTML.\n"
        "If there are any figures or charts, label them with the following markdown syntax ![Alt text describing the contents of the figure](page_startx_starty_width_height.png)\n"
        "Return your output as markdown, with a front matter section on top specifying values for the primary_language, is_rotation_valid, rotation_correction, is_table, and is_diagram parameters."
    )
```

对比之后，退役的证据在 CLI 参数里写得明明白白：

[olmocr/pipeline.py:1230](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L1230)

```python
parser.add_argument("--target_anchor_text_len", type=int, help="Maximum amount of anchor text to use (characters), not used for new models", default=-1)
```

注意 help 字段的原文：**"not used for new models"**。这个参数如今在 pipeline.py 中只剩这一行 argparse 定义，没有任何下游消费点（全文件 `Grep target_anchor_text_len` 仅此一处）——纯粹是为了向后兼容而保留的空壳参数。

最后，prompts.py 还留了一把「考古铲」——从旧提示词里把草稿挖回来：

[olmocr/prompts/prompts.py:174-183](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/prompts.py#L174-L183)

```python
# Extracts the anchor text component from an existing prompt string
def extract_raw_text(prompt: str) -> str:
    pattern = r"RAW_TEXT_START\s*\n(.*?)\nRAW_TEXT_END"

    # Use re.DOTALL to ensure that the dot matches newline characters
    match = re.search(pattern, prompt, re.DOTALL)
    ...
```

正则 `RAW_TEXT_START\s*\n(.*?)\nRAW_TEXT_END` 配合 `re.DOTALL`，可以从一段完整旧提示词里无损还原出当时的草稿——用于处理旧数据。

#### 4.1.4 代码实践

**实践 1：亲手对比「有锚」与「无锚」提示词**

1. **实践目标**：直观看到 anchor 在提示词中的注入形态，确认新提示词中它已消失。
2. **操作步骤**：在装好 olmocr 的环境（u1-l2 的轻量安装即可，无 GPU 要求）中运行下面的「示例代码」：

```python
# 示例代码
from olmocr.prompts.prompts import build_finetuning_prompt, build_no_anchoring_v4_yaml_prompt, extract_raw_text

old = build_finetuning_prompt("这是从 PDF 里抽出来的粗䊁草稿：hello world")
print("=== 有锚（旧）===")
print(old)
print()

new = build_no_anchoring_v4_yaml_prompt()
print("=== 无锚（新）===")
print(new)
print()

# 用考古铲验证草稿能被无损还原
assert extract_raw_text(old) == "这是从 PDF 里抽出来的粗䊁草稿：hello world"
print("extract_raw_text 还原成功")
```

3. **需要观察的现象**：旧提示词中出现 `RAW_TEXT_START ... RAW_TEXT_END` 包裹的草稿；新提示词通篇没有任何文本注入点，只有行为指令（LaTeX、HTML 表格、figure 标注语法、front matter 五参数——与 u2-l4 学过的一致）。
4. **预期结果**：两个打印输出与上面源码逐字对应，断言通过。若 `extract_raw_text` 抛出 `ValueError("Prompt does not contain raw text")`，说明传入的不是含草稿的旧式提示词。

#### 4.1.5 小练习与答案

**练习 1**：`build_no_anchoring_v4_yaml_prompt()` 连参数都没有，那 `get_anchor_text` 这个函数今天还有存在的必要吗？

**参考答案**：有，但岗位变了。它在 pipeline 中唯一的调用点是 `make_fallback_result` 的兜底（4.4 精读），另外 buildsilver、bench runners、训练 dataloader 的旧 prompt step 都还在调用它。主角（推理提示词）退场了，配角（兜底与数据构建）还活着。

**练习 2**：`--target_anchor_text_len` 的默认值是 `-1`。为什么一个「不再被使用」的参数还留在 argparse 里？

**参考答案**：为了命令行向后兼容——老脚本里带着这个参数，直接删除会导致 argparse 报错退出。保留定义但不消费，是维护 CLI 稳定性的常见手段。它的 help 文本「not used for new models」就是对后来者的免责声明。

**练习 3**：如果给你一条旧式训练样本（含完整提示词），你怎么批量检查其中的 anchor 是否为空？

**参考答案**：对每条样本调用 `extract_raw_text(prompt)`（正则抓 `RAW_TEXT_START...RAW_TEXT_END` 之间内容），空字符串或抛 `ValueError` 即为空锚样本。注意 `re.DOTALL` 保证跨行匹配。

---

### 4.2 `get_anchor_text` 分发器与三种直接提取引擎

#### 4.2.1 概念说明

`get_anchor_text` 是一个纯粹的**分发器（dispatcher）**：接收 `pdf_engine` 字符串，把工作转给对应的私有函数。它不生产文本，只做「选哪台机器开工」的决定。设计动机很朴素——不同 PDF 提取工具对同一份 PDF 常常给出不同结果（它们各自独立实现了 PDF 规范中文本对象的解释：字体编码、布局线索处理各不相同），保留多个引擎，就能按场景择优。

#### 4.2.2 核心流程

```text
get_anchor_text(local_pdf_path, page, pdf_engine, target_length=4000)
    │
    ├─ assert page > 0                      # 页码 1 起
    ├─ "pdftotext"   → _get_pdftotext()     # 外部命令 poppler
    ├─ "pdfium"      → _get_pdfium()        # Chrome PDF 内核的 Python 绑定
    ├─ "pypdf"       → _get_pypdf_raw()      # 纯 Python 解析
    ├─ "topcoherency"→ 三引擎全跑 + 语言模型打分择优（4.3 讲）
    ├─ "pdfreport"   → _pdf_report + _linearize_pdf_report（4.4 讲）
    └─ 其他          → raise NotImplementedError
```

注意 `target_length` 参数只被 `pdfreport` 引擎消费；三种直接提取引擎**不做任何截断**，整页文本原样返回。

#### 4.2.3 源码精读

先看分发器本体：

[olmocr/prompts/anchor.py:17-27](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/anchor.py#L17-L27)

```python
def get_anchor_text(
    local_pdf_path: str | PathLike, page: int, pdf_engine: Literal["pdftotext", "pdfium", "pypdf", "topcoherency", "pdfreport"], target_length: int = 4000
) -> str:
    assert page > 0, "Pages are 1-indexed in pdf-land"

    if pdf_engine == "pdftotext":
        return _get_pdftotext(local_pdf_path, page)
    elif pdf_engine == "pdfium":
        return _get_pdfium(local_pdf_path, page)
    elif pdf_engine == "pypdf":
        return _get_pypdf_raw(local_pdf_path, page)
```

四个细节值得圈出来：

1. 参数名是 `local_pdf_path`——**只接受本地路径**。S3 上的 PDF 必须先下载到本地再进来（buildsilver、bench runners 都是这么干的）。
2. [anchor.py:20](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/anchor.py#L20) 的断言：`assert page > 0, "Pages are 1-indexed in pdf-land"`——页码从 1 数起，与 u2-l3 的渲染函数约定一致，传 0 会直接 `AssertionError`。
3. `Literal[...]` 类型注解把五种引擎枚举出来，写错引擎名时编辑器立刻标红。
4. 三个直接提取分支（22-27 行）一对一转发，零加工。

三种引擎的私有函数，实现风格差异极大：

**引擎一：`pdftotext`——外部命令进程**

[olmocr/prompts/anchor.py:52-60](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/anchor.py#L52-L60)

```python
def _get_pdftotext(local_pdf_path: str, page: int) -> str:
    pdftotext_result = subprocess.run(
        ["pdftotext", "-f", str(page), "-l", str(page), local_pdf_path, "-"],
        timeout=60,
        stdout=subprocess.PIPE,
        stderr=subprocess.PIPE,
    )
    assert pdftotext_result.returncode == 0
    return pdftotext_result.stdout.decode("utf-8")
```

这段代码调用 poppler 套件的 `pdftotext` 外部命令（u1-l2 装的系统依赖），四个要点：

- `-f page -l page`：from/to 页号，只抽指定页；
- 末尾的 `-`：输出写到 stdout 而不是文件，Python 从管道里直接读；
- `timeout=60`：外部进程可能挂死，60 秒封顶；
- `assert returncode == 0`：非零退出码立刻爆炸，不吞错误。

poppler 是 Firefox/Chrome 之外最老牌的开源 PDF 库（C++），`pdftotext` 自带版面启发式——它会尝试按人眼的阅读顺序重组文本（比如处理分栏），这是它相比另外两个引擎的最大优势。

**引擎二：`pdfium`——Chrome 的 PDF 内核**

[olmocr/prompts/anchor.py:70-73](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/anchor.py#L70-L73)

```python
def _get_pdfium(local_pdf_path: str, page: int) -> str:
    pdf = pdfium.PdfDocument(local_pdf_path)
    textpage = pdf[page - 1].get_textpage()
    return textpage.get_text_bounded()
```

`pypdfium2` 是 Google PDFium（Chrome 浏览器的 PDF 渲染内核）的 Python 绑定。进程内调用、无子进程开销；注意 `page - 1`——PDFium 的下标从 0 起，这里完成了「人类页码 → 数组下标」的换算。`get_text_bounded()` 按「页面边界内的文本」取整页。浏览器级的内核意味着对破损 PDF 的容错性好。

**引擎三：`pypdf`——纯 Python 实现**

[olmocr/prompts/anchor.py:63-67](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/anchor.py#L63-L67)

```python
def _get_pypdf_raw(local_pdf_path: str, page: int) -> str:
    reader = PdfReader(local_pdf_path)
    pypage = reader.pages[page - 1]

    return pypage.extract_text()
```

`pypdf` 全程纯 Python 解析 PDF 对象树，同样做了 `page - 1` 换算。它没有任何版面启发式，基本按 content stream 里文本指令的出现顺序吐字符——对多栏、表格这类需要重排的版面最容易散架，但胜在零外部依赖、行为完全可预测。

三种引擎一张对比表：

| 引擎 | 底层 | 调用方式 | 版面重排 | 依赖 |
|---|---|---|---|---|
| `pdftotext` | poppler (C++) | subprocess 外部命令 | 有（阅读顺序启发式） | 系统装 poppler |
| `pdfium` | Chrome PDFium (C++) | 进程内库调用 | 弱（按对象顺序） | pip 装 `pypdfium2` |
| `pypdf` | 纯 Python | 进程内库调用 | 几乎没有 | pip 装 `pypdf` |

三者都在 olmocr 的核心依赖里（见 [pyproject.toml:25-26](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/pyproject.toml#L25-L26)），轻量安装即可使用。另有一个交叉印证：`olmocr/filter/filter.py` 在语言检测时也直接 subprocess 调 `pdftotext` 抽前 5 页（[olmocr/filter/filter.py:79-89](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/filter/filter.py#L79-L89)），那是 u4-l2 的主角，此处先埋个钩子。

#### 4.2.4 代码实践

**实践 2（本讲主实践）：三引擎对比实验**

1. **实践目标**：对同一页 PDF 用三种引擎各抽一次文本，亲眼看到输出的差异；再对比「数字原生 PDF」与「扫描件」，验证 2.1 节的关键推论。

2. **操作步骤**：

   保存以下「示例代码」为 `compare_anchor.py`，在仓库根目录运行（需要 u1-l2 的轻量环境：`pip install olmocr` + 系统级 poppler）：

   ```python
   # 示例代码
   import pathlib
   from olmocr.prompts.anchor import get_anchor_text

   # 数字原生（正文以文本对象存储）vs 图像为主（扫描/图表页）
   CASES = [
       ("dolma-page-1.pdf", 1),            # 数字原生论文页
       ("most_content_in_image_form.pdf", 1),  # 内容主要以图像形式存在
       ("newspaper.pdf", 1),               # 报纸扫描件
   ]

   for name, page in CASES:
       pdf = pathlib.Path("tests/gnarly_pdfs") / name
       print(f"===== {name} page {page} =====")
       for engine in ["pdftotext", "pdfium", "pypdf"]:
           text = get_anchor_text(str(pdf), page, pdf_engine=engine)
           pathlib.Path(f"anchor_{name}_{engine}.txt").write_text(text, encoding="utf-8")
           print(f"[{engine:9s}] 总字符={len(text):5d} 非空白字符={sum(1 for c in text if not c.isspace()):5d}")
           print("  预览:", " ".join(text.split())[:120])
       print()
   ```

3. **需要观察的现象**：
   - 数字原生 PDF（dolma-page-1.pdf）：三个引擎都能抽出实质文本，但**彼此不一致**——空白与换行的位置、个别字符的编码处理、多栏的阅读顺序会有差异；`pdftotext` 的输出通常换行更有条理，`pypdf` 的输出通常最「碎」。
   - 图像为主的 PDF（most_content_in_image_form.pdf）：三个引擎都接近空输出（可能只剩页码、页眉等少量文本对象）——像素里的正文谁也读不出来。
   - 报纸扫描件（newspaper.pdf）：正文基本抽不出；若该 PDF 附带了当年 OCR 的隐藏文本层，则可能抽出质量参差的 OCR 文本。

4. **预期结果**：得到 9 个 `anchor_*.txt` 文件与三组统计。数字原生页三个引擎的非空白字符数同一量级但互有出入；扫描页三个引擎均接近 0。具体各文件的确切字符数与文本形态**待本地验证**——差异本身就是你要观察的对象，没有「标准答案」，把你看到的差异写进笔记即可。

5. **选做**：把 `get_anchor_text` 的 `page` 参数改成 0 再跑一次，观察 `AssertionError: Pages are 1-indexed in pdf-land`，加深对页码约定的印象。

#### 4.2.5 小练习与答案

**练习 1**：为什么 `_get_pdftotext` 里要写 `assert pdftotext_result.returncode == 0`，而 `_get_pdfium` / `_get_pypdf_raw` 没有类似断言？

**参考答案**：外部命令进程有独立的退出码通道，「命令跑了但实际失败」（如文件损坏）只体现在非零 returncode 上，必须显式检查否则会把空输出当正常结果静默吞掉；库调用则没有这个通道——失败会直接抛 Python 异常，不需要再检查退出码。

**练习 2**：`_get_pdfium` 和 `_get_pypdf_raw` 里都是 `page - 1`，而 `_get_pdftotext` 直接用 `page`，为什么？

**参考答案**：两种页码体系。PDF 文件内部与这两家库的数组下标从 0 起，而外部命令 `pdftotext` 的 `-f`/`-l` 参数与人一样从 1 数起。`get_anchor_text` 对外统一承诺「1-indexed」（断言把关），内部各自换算。

**练习 3**：如果一个 PDF 三种引擎都抽出大量乱码（比如 `�` 或错位的中文字符），最可能是什么原因？

**参考答案**：PDF 的字体没有正确内嵌 CMap（字符编码到 Unicode 的映射）——文本对象里存的是字形编号而映射缺失或损坏，任何提取器都无法可靠还原文字。这类「PDF 内部就烂了」的文档恰好是 VLM 路线的主场：渲染成图像后靠视觉辨认，绕过编码层。

---

### 4.3 `topcoherency`：让小语言模型当裁判

#### 4.3.1 概念说明

三个引擎都能抽文本，那到底信谁？`topcoherency` 给出了一个优雅的回答：**三个全跑，然后用语言模型给每段输出打「连贯性分」，谁最像人话就返回谁。**

裁判是 HuggingFace 的 SmolLM-135M——一个只有 1.35 亿参数的小语言模型。为什么不用大模型？因为打分只需要**相对排序**（三段候选谁更好），不需要理解能力本身；而打分动作要每页至少跑三次（每个候选一次前向传播），必须便宜到可以忽略。

这个模式有个更广为人知的名字——「语言模型当评估器（LM as a judge）」的最小应用：用模型的对数似然当质量指标。

#### 4.3.2 核心流程

[olmocr/prompts/anchor.py:28-45](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/anchor.py#L28-L45)

```python
    elif pdf_engine == "topcoherency":
        # Lazy import to avoid requiring torch/transformers for basic usage
        from olmocr.filter.coherency import get_document_coherency

        options = {
            "pdftotext": _get_pdftotext(local_pdf_path, page),
            "pdfium": _get_pdfium(local_pdf_path, page),
            "pypdf_raw": _get_pypdf_raw(local_pdf_path, page),
        }

        scores = {label: get_document_coherency(text) for label, text in options.items()}

        best_option_label = max(scores, key=scores.get)  # type: ignore
        best_option = options[best_option_label]

        print(f"topcoherency chosen: {best_option_label}")

        return best_option
```

流程三步：

1. **三引擎全跑**：把三种直接提取的结果收进 `options` 字典（32-36 行）。
2. **逐个打分**：`get_document_coherency(text)` 算每段文本的平均对数似然（38 行）。
3. **择优**：`max(scores, key=scores.get)` 取分数最高者的文本返回（40-45 行）。

两个工程细节：

- **Lazy import（懒导入，29-30 行注释）**：`get_document_coherency` 顶部 `import torch`，而轻量安装不含 torch。把 import 延迟到这个分支内部，用不到 `topcoherency` 的用户就完全不需要装深度学习框架。这是一条值得抄进自己工具箱的设计。
- **遗留的调试打印（43 行）**：`print(f"topcoherency chosen: ...")` 是裸 print 而非 logger——休眠实验路径留下的小瑕疵，也侧面证明它未在生产环境使用过（否则日志早就刷屏了）。

#### 4.3.3 源码精读

打分器本体在 `olmocr/filter/coherency.py`。先看裁判的装载：

[olmocr/filter/coherency.py:7-13](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/filter/coherency.py#L7-L13)

```python
@lru_cache()
def load_coherency_model(model_name: str = "HuggingFaceTB/SmolLM-135M"):
    tokenizer = AutoTokenizer.from_pretrained(model_name)
    model = AutoModelForCausalLM.from_pretrained(model_name, torch_dtype=torch.bfloat16)
    model.eval()  # Set the model to evaluation mode

    return tokenizer, model
```

`@lru_cache()` 把「装载」变成单例：第一次调用真装模型（从 HuggingFace 下载权重），之后所有调用直接命中缓存返回同一对 (tokenizer, model)。`model.eval()` 关闭 dropout 等训练行为，保证打分确定。

再看打分逻辑：

[olmocr/filter/coherency.py:16-59](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/filter/coherency.py#L16-L59)

核心数学只有一行（52 行）：

```python
    log_likelihood = -outputs.loss.item() * chunk.size(0)
```

HuggingFace 因果语言模型把 `labels=input_ids` 传入时，自动把预测目标右移一位并算出**平均交叉熵损失**：

\[ \text{loss} = -\frac{1}{N}\sum_{i=1}^{N}\log P_\theta(t_i \mid t_{<i}) \]

代码里 `-loss × N` 把平均损失还原成**对数似然总和** \(\sum_i \log P_\theta(t_i \mid t_{<i})\)。跨 chunk 累加总和、累加 token 数（53-54 行），最后（57 行）：

\[ \text{coherency}(T) = \frac{\sum_{\text{chunk}} \left(-\text{loss}_{\text{chunk}} \times N_{\text{chunk}}\right)}{\sum_{\text{chunk}} N_{\text{chunk}}} \]

即全文本平均每 token 的对数似然。**为什么要「乘 N 再总除」而不是直接平均各 chunk 的 loss？** 因为各 chunk 的 token 数不同——加权总和再除以总 token 数才是无偏的平均；直接对 loss 取算术平均会让短 chunk 获得不当权重。

外围还有三处防御性代码：

- **超长分块（30-33 行）**：`max_length = tokenizer.model_max_length - 1`；若 tokenizer 报了一个百万级的哨兵值（表示「无限制」），就改用模型配置里的 `max_position_embeddings`。
- **逐块推理（42-44 行）**：`for i in range(0, len(tokens), max_length)` 把 token 序列切成模型能吃下的块。
- **零除保护（57 行）**：`avg = total / total_tokens if total_tokens > 0 else 0.0`——空文本返回 0.0。

以及一个值得玩味的数学事实：**自然文本的平均对数似然是负数**（模型永远无法完美预测，正常英文文本在 135M 模型下大约是 \(-1\) 到 \(-4\) nat/token 的量级，具体量级待本地验证）。乱码、乱序、错编码的文本分数会显著更负。这保证了「分数越高越连贯」的排序通常成立——但也埋着一个陷阱，见练习 2。

最后补一句架构观察：这个文件住在 `olmocr/filter/` 包里，但全仓库它的唯一调用方就是 anchor.py 的 `topcoherency` 分支（`Grep get_document_coherency` 仅两处命中：定义与这个 import）。目录位置与实际角色并不总是一致——u1-l4 说过「包名不等于分层」，这里又是一个例子。

#### 4.3.4 代码实践

**实践 3：给两段文本打连贯性分（需装 torch，可选）**

1. **实践目标**：亲手验证「连贯文本得分高、乱码得分低」，把数学变成手感。

2. **操作步骤**：本实践需要 `torch` 和 `transformers`（轻量安装没有；可 `pip install torch transformers` 或用 gpu extra 的环境；CPU 即可跑 135M 模型，首次运行会从 HuggingFace 下载约 270MB 权重）。运行以下「示例代码」：

   ```python
   # 示例代码
   from olmocr.filter.coherency import get_document_coherency

   good = "The quick brown fox jumps over the lazy dog. Pack my box with five dozen liquor jugs."
   bad = "fxo nbrw tiieq kumsc tohss gheq zzzz 0101 pdfpdf T\x00T ..."

   print("good:", get_document_coherency(good))
   print("bad :", get_document_coherency(bad))
   ```

   然后回到实践 2 的产物，对数字原生 PDF 的三份 `anchor_*.txt` 各打一次分，看裁判会选谁：

   ```python
   # 示例代码
   from olmocr.filter.coherency import get_document_coherency
   from pathlib import Path

   for engine in ["pdftotext", "pdfium", "pypdf"]:
       t = Path(f"anchor_dolma-page-1.pdf_{engine}.txt").read_text(encoding="utf-8")
       print(f"{engine:9s} score={get_document_coherency(t):.3f}")
   # 也可以直接验证择优逻辑：
   # from olmocr.prompts.anchor import get_anchor_text
   # print(get_anchor_text("tests/gnarly_pdfs/dolma-page-1.pdf", 1, pdf_engine="topcoherency"))
   ```

3. **需要观察的现象**：`good` 的分数明显高于 `bad`（两者都是负数，good 更接近 0）；三份 anchor 文本中通常有一个胜出，且终端会打印 `topcoherency chosen: <引擎名>`。
4. **预期结果**：分数排序体现连贯性差异；被选中的引擎名与最高分一致。确切分值与选中结果**待本地验证**（取决于你环境中的模型与文本内容）。
5. **若无法安装 torch**：跳过本实践不影响后续学习，改为纸面推演——用 4.3.3 的公式手算「为什么空文本得 0.0 会赢过一切负分」。

#### 4.3.5 小练习与答案

**练习 1**：为什么裁判只用 135M 的小模型？

**参考答案**：打分只需要三段候选之间的**相对排序**，不需要模型有很强的理解能力；而打分是热路径操作（每个候选一次前向传播），必须便宜。小模型 CPU 可跑、显存忽略不计、推理毫秒级。如果将来要用强裁判，思路通常会变成「让大模型直接 pairwise 比较两段文本」而不是算对数似然。

**练习 2**：假设一个扫描件让三种引擎都抽出（几乎）空文本，`topcoherency` 会返回什么？这个行为合理吗？

**参考答案**：三种候选都是空或近空。若文本真空，`tokenizer.encode("")` 通常仍会产生至少一个特殊 token（如 BOS），于是 `total_tokens > 0`，在极少的 token 上算出一个数值（其大小无意义）；而若真的出现 `total_tokens == 0`，函数返回 `0.0`——**0.0 高于任何真实文本的负分**，空文本反而「夺冠」并被返回。两条路径都不合理：退化情形没有被特殊处理。不过实践影响为零，因为全仓库没有 `topcoherency` 的调用方（实验性休眠路径）。`encode("")` 是否真的产出 token、产出几个**待本地验证**。

**练习 3**：`-outputs.loss.item() * chunk.size(0)` 这行如果把 `chunk.size(0)`（即 N）去掉，直接累加 `-loss`，最终排序还正确吗？

**参考答案**：不保证正确。直接累加平均损失再除以 chunk 数，等价于对各 chunk 的 loss 做**等权平均**；当三段候选文本长度不同、分块数不同时，短块（往往只含开头几行）会获得与长块同等的权重，排序会被块长结构扭曲。加权还原成总和再除总 token 数，才是逐 token 的真实平均对数似然。

---

### 4.4 `pdfreport` 引擎与 anchor 的今天：从提示词主角到兜底配角

#### 4.4.1 概念说明

第五种引擎 `pdfreport` 与前四种有本质区别：它不产出「给人类读的纯文本」，而是产出一份**带坐标的结构化页面报告**——页面上每个文本元素出现在什么位置 `(x, y)`、每张图片覆盖哪块区域 `bbox`，线性化成一段字符串。给 GPT-4o 这个量级的强模型当 anchor 时，坐标信息极有价值：模型能据此判断「左栏还是右栏」「这块是图表还是正文」。

而本模块的第二个主题是 anchor 在**主 pipeline** 中的今天角色：当某页在 8 次温度阶梯重试后仍然失败（u2-l6），`make_fallback_result` 用 `pdftotext` 引擎抽出文本顶上，不让单页失败阻塞整篇文档。

#### 4.4.2 核心流程

`pdfreport` 引擎的内部流水线：

```text
_pdf_report(pdf, page)
    │  遍历页面 content stream：
    │    visitor_text  → 收集 TextElement(text, x, y)   # 坐标经 tm×cm 矩阵合成
    │    visitor_op    → 捕获 Do 操作符，经 CTM 变换算出图像 bbox
    ↓  PageReport(mediabox, text_elements, image_elements)
_merge_image_elements(...)        # Union-Find 合并重叠图片
    ↓
_linearize_pdf_report(report, max_length=4000)
    │  1. 输出 "Page dimensions: WxH"
    │  2. 全部元素总长不超预算 → 全保留
    │  3. 超预算 → 保留边缘元素(min/max 坐标) + 随机洗牌采样其余 + 按位置排序输出
    ↓
字符串，如 "[25x30]chapter one\n[Image 0x0 to 612x792]\n..."
```

pipeline 侧的兜底则简单直接：

```text
process_page 重试耗尽（u2-l6）
    → make_fallback_result(pdf_orig_path, pdf_local_path, page_num)
        → PageResponse(natural_text = get_anchor_text(..., "pdftotext"), 其余字段取中性默认值)
        → PageResult(is_fallback=True, is_valid=True, input/output_tokens=0)
    → 该页照常进入 build_dolma_document（u2-l8）
    → 整篇按 --max_page_error_rate 统计 fallback 比例，超标整篇丢弃
```

#### 4.4.3 源码精读

**（A）`pdfreport` 引擎的入口**：

[olmocr/prompts/anchor.py:46-47](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/anchor.py#L46-L47)

```python
    elif pdf_engine == "pdfreport":
        return _linearize_pdf_report(_pdf_report(local_pdf_path, page), max_length=target_length)
```

还记得 `get_anchor_text` 的 `target_length: int = 4000` 吗？它只在这里生效。报告的采集端 `_pdf_report` 用 pypdf 的 visitor 回调机制「旁听」解析过程：

[olmocr/prompts/anchor.py:130-154](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/anchor.py#L130-L154)

```python
def _pdf_report(local_pdf_path: str, page_num: int) -> PageReport:
    reader = PdfReader(local_pdf_path)
    page = reader.pages[page_num - 1]
    resources = page.get("/Resources", {})
    xobjects = resources.get("/XObject", {})
    text_elements, image_elements = [], []

    def visitor_body(text, cm, tm, font_dict, font_size):
        txt2user = _mult(tm, cm)
        text_elements.append(TextElement(text, txt2user[4], txt2user[5]))

    def visitor_op(op, args, cm, tm):
        if op == b"Do":
            xobject_name = args[0]
            xobject = xobjects.get(xobject_name)
            if xobject and xobject["/Subtype"] == "/Image":
                ...
```

PDF 的文本绘制指令自带两个矩阵：文本矩阵 `tm` 与当前变换矩阵 `cm`。`_mult(tm, cm)` 把它们合成为「文本空间 → 页面空间」的完整变换，取其平移分量（第 4、5 项）即该串文字在页面上的坐标。图像端则是捕获 `Do` 操作符（绘制 XObject），把 CTM 作用到单位正方形算出图片包围盒——就是上Module流程图里 `_transform_point(0,0,cm)` 与 `_transform_point(1,1,cm)` 那两步。

线性化端的预算控制策略相当讲究（255-360 行）：优先保留四条边上「最远」的元素（303-320 行，min/max 坐标者——它们标定了版面边界），剩余名额 `random.shuffle` 洗牌后装满预算（343-351 行），最后所有选中元素按坐标排序，保证输出顺序与版面阅读顺序一致（354 行）。另外两个辅助函数：`_cap_split_string`（[229-239](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/anchor.py#L229-L239)，超长元素掐头去尾中间填 ` ... `）与 `_cleanup_element_text`（[242-252](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/anchor.py#L242-L252)，ftfy 修字素错乱，把 `[`、`]`、换行等转义成 `\[`、`\n`——防止元素内文与「`[x,y]文本`」的定界语法混淆）。

这套引擎的测试断言很适合快速建立直觉，比如「预算归零时只剩尺寸行」：

[tests/test_anchor.py:145-150](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_anchor.py#L145-L150)

```python
    def testEmptyAnchor(self):
        local_pdf_path = os.path.join(os.path.dirname(__file__), "gnarly_pdfs", "tobacco_missed_tokens_pg1.pdf")

        anchor_text = get_anchor_text(local_pdf_path, 1, pdf_engine="pdfreport", target_length=0)

        self.assertEqual(anchor_text.strip(), "Page dimensions: 612.0x792.0")
```

`target_length=0` 恰好容不下任何元素，于是只剩 `Page dimensions: 612.0x792.0`（US Letter 纸型）。顺带一提 [anchor.py:259-262](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/anchor.py#L259-L262) 还有个特例：`max_length == -1` 时输出「整页是一张图」的一行式报告——注意这个 `-1` 与 CLI 参数 `--target_anchor_text_len` 默认的 `-1` **语义毫无关系**，纯属巧合撞车。

**（B）anchor 在主 pipeline 中的唯一调用点**——兜底：

[olmocr/pipeline.py:233-250](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L233-L250)

```python
def make_fallback_result(pdf_orig_path: str, pdf_local_path: str, page_num: int) -> PageResult:
    """Create a fallback PageResult using pdftotext."""
    return PageResult(
        pdf_orig_path,
        page_num,
        PageResponse(
            natural_text=get_anchor_text(pdf_local_path, page_num, pdf_engine="pdftotext"),
            primary_language=None,
            is_rotation_valid=True,
            rotation_correction=0,
            is_table=False,
            is_diagram=False,
        ),
        input_tokens=0,
        output_tokens=0,
        is_fallback=True,
        is_valid=True,
    )
```

逐字段解读：

- `natural_text` 用 `pdftotext` 引擎抽取（239 行）——能救回数字原生 PDF 的失败页；扫描件则会得到空文本，等于承认失败但**不阻塞**。
- `primary_language=None`、`is_table=False` 等 front matter 字段全部取中性值——这些字段本来要靠 VLM 判断，兜底时无从谈起。
- `input_tokens=0, output_tokens=0`：没走模型，没有 token 消耗（指标统计不会虚高，见 u4-l4）。
- `is_fallback=True, is_valid=True`：valid 表示「这个结果可以进入输出管线」，而 fallback 标记留给 u2-l8 的 `--max_page_error_rate`（默认 0.004）在整篇粒度上做质量裁决。

为什么兜底选 `pdftotext` 而不是 `pdfreport`？兜底的第一要务是**稳与省**：`pdftotext` 属于 poppler 套件，check.py 保证它在任何部署环境可用（u1-l2），输出即纯文本、无需后处理，可直接当 `natural_text` 落盘；而 `pdfreport` 的输出是带 `[x,y]` 坐标的合成格式，作为 Dolma 正文毫无意义。

**（C）anchor 仍活跃的三个角落**——用真实调用点收尾：

- **silver 数据构建**（u7-l1 预告）：GPT-4o 老师模型拿页面图片 + pdfreport anchor 生成高质量文本——[olmocr/data/buildsilver.py:28-31](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/buildsilver.py#L28-L31)：

  ```python
  def build_page_query(local_pdf_path: str, pretty_pdf_path: str, page: int) -> dict:
      image_base64 = render_pdf_to_base64png(local_pdf_path, page, TARGET_IMAGE_DIM)
      anchor_text = get_anchor_text(local_pdf_path, page, pdf_engine="pdfreport")
  ```

- **bench 的闭源模型基线**：评测 GPT-4o / Claude / Gemini 时同样用 pdfreport anchor 构造提示词，例如 [olmocr/bench/runners/run_chatgpt.py:60](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/runners/run_chatgpt.py#L60)：`anchor_text = get_anchor_text(pdf_path, page_num, pdf_engine="pdfreport")`，随后按 `prompt_template` 选择 67-72 行的多种提示词模板注入。

- **训练 dataloader 的旧 prompt step**：u6-l1 将精读的 dataloader 中，anchor step 与无锚 step 并存。抽取 step 是 [olmocr/train/dataloader.py:204-213](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/dataloader.py#L204-L213)：

  ```python
  @dataclass(frozen=True, slots=True)
  class StaticLengthDocumentAnchoring(PipelineStep):
      target_anchor_text_len: int

      """Pipeline step that runs document anchoring on the PDF and puts in the data to be used by later prompting stages"""

      def __call__(self, sample: Sample) -> Sample:
          anchor_text = get_anchor_text(sample["pdf_path"], page=1, pdf_engine="pdfreport", target_length=self.target_anchor_text_len)
          sample["anchor_text"] = anchor_text
          return sample
  ```

  而新版无锚 step 直接用我们 4.1 节的老朋友（[olmocr/train/dataloader.py:239-244](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/dataloader.py#L239-L244)）：

  ```python
  @dataclass(frozen=True, slots=True)
  class NewYamlFinetuningPromptWithNoAnchoring(PipelineStep):
      """Applies the standard fine tuning prompt"""

      def __call__(self, sample: Sample) -> Sample:
          sample["instruction_prompt"] = build_no_anchoring_v4_yaml_prompt()
  ```

  新旧 step 在 dataloader 中并存，由配置（u6-l4）决定训练数据用哪条链路——代码库完整保留了「有锚→无锚」的演进现场。

#### 4.4.4 代码实践

**实践 4：模拟一次 fallback，观察它的产物长什么样**

1. **实践目标**：把「重试耗尽 → pdftotext 兜底」的结果亲手构造出来，理解 fallback 文本将原样进入 Dolma 输出。

2. **操作步骤**：接续实践 2 的环境，运行以下「示例代码」：

   ```python
   # 示例代码
   from olmocr.prompts.anchor import get_anchor_text

   # 模拟 make_fallback_result 的核心步骤（pipeline.py:233-250）。
   # 完整版还 import PageResponse（from olmocr.prompts import PageResponse，
   # 定义在 prompts.py:67，见 u2-l4）并包一层 PageResult，此处略去。
   pdf = "tests/gnarly_pdfs/dolma-page-1.pdf"
   fallback_text = get_anchor_text(pdf, 1, pdf_engine="pdftotext")

   # 这就是失败页最终写进 Dolma 文档 text 的内容
   print("is_fallback=True 页的 natural_text 预览：")
   print(" ".join(fallback_text.split())[:300])
   print(f"\n长度={len(fallback_text)}")
   ```

   然后做两个对照观察：

   - 把 `pdf_engine` 换成 `"pdfium"`、`"pypdf"`，对比哪一版更适合当「最后救命稻草」；
   - 对扫描件（`most_content_in_image_form.pdf`）跑同一段代码，看兜底在扫描场景退化成什么。

3. **需要观察的现象**：数字原生页的 fallback 文本是有内容的（虽然是 pdftotext 风格的粗糙文本）；扫描页的 fallback 文本接近空——该页在 Dolma 文档里将贡献一个近乎空的 span（u2-l8）。
4. **预期结果**：理解「兜底≠纠错」——它只保证流程不中断、输出有内容（扫描场景下内容为空）。若整篇 fallback 页占比超过 `--max_page_error_rate`（默认 0.004，即 1/250），整篇文档在 build_dolma_document 一步被丢弃。各文件具体输出**待本地验证**。

#### 4.4.5 小练习与答案

**练习 1**：`pdfreport` 引擎的输出形如 `[25x30]chapter one\n[Image 0x0 to 612x792]`，为什么 `_cleanup_element_text` 要把元素文本里的 `[`、`]`、换行统统转义掉？

**参考答案**：线性化格式本身用 `[`、`]` 和换行作为元素的定界语法（坐标头 + 每元素一行）。如果元素内文里也出现这些字符，下游（消费报告的模型或解析器）就无法区分「定界符」与「内容」。转义成 `\[`、`\n` 保证了报告语法自洽、可逆解析。这和 u2-l5 里 front matter 用 `---` 定界、正文里出现 `---` 会引起歧义是同一类工程问题。

**练习 2**：`make_fallback_result` 把 `is_valid` 设为 `True`，明明是失败兜底，为什么还算 valid？

**参考答案**：这里的 valid 是「输出管线可用性」标志，不是「质量合格」标志。fallback 结果合法、有文本（可能为空）、可以正常写入 Dolma——流程必须继续。质量裁决被刻意推迟到整篇粒度：`is_fallback` 标记 + `--max_page_error_rate` 阈值共同决定整篇去留（u2-l8）。两个标志分工：`is_valid` 管「能不能进输出」，`is_fallback` 管「质量统计认不认」。

**练习 3**：`StaticLengthDocumentAnchoring` 调 `get_anchor_text` 时写的是 `page=1`——每个训练样本都只抽第 1 页的 anchor，为什么？

**参考答案**：训练样本中，markdown 转写与 PDF 是按页对齐的（u6-l1 的数据集布局），但该 step 的 anchor 是**文档级**（document anchoring）的辅助上下文——给模型「这份文档开头是什么」的全局线索，而非该页自身的草稿。用第 1 页当文档代表，是「文档锚定」的最省事实现。这也解释了 step 名里 Document 与 target_anchor_text_len 默认 6000 字符的「按预算截断」设计。

---

## 5. 综合实践

**迷你引擎画像报告**——把本讲全部内容串成一个任务：

1. **任务**：假设你是 olmocr 的维护者，收到一个 issue：「有人建议把 `make_fallback_result` 的兜底引擎从 `pdftotext` 换成 `topcoherency`，理由是后者更智能」。请你产出一份技术评估。
2. **步骤**：
   - 用实践 2 的脚本对 `tests/gnarly_pdfs/` 里至少 4 份 PDF（建议：`dolma-page-1.pdf`、`olmo-page-1.pdf`、`most_content_in_image_form.pdf`、`newspaper.pdf`）跑三引擎对比，记录每格的字符数与质量印象。
   - 挑出「三引擎输出各不相同」的一页，用实践 3（装 torch 的环境）跑 `topcoherency`，记录裁判的选择与分数。
   - 重读 [olmocr/pipeline.py:233-250](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L233-L250) 与 [olmocr/prompts/anchor.py:28-45](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/anchor.py#L28-L45)，从**依赖**（fallback 必须在任何环境可用）、**性能**（fallback 发生在重试耗尽之后，每页要跑 3 次抽取 + 至少 3 次 LM 前向）、**退化行为**（扫描件三引擎皆空时 topcoherency 的行为，见练习 4.3-2）三个维度论证。
3. **产出**：半页纸的评估结论（同意/反对/有条件同意），必须引用你实测的数据与至少两处源码行为。
4. **预期结论方向**（供对照）：`topcoherency` 作为 fallback 引擎在依赖面（要求 torch + 模型下载）与性能面上都不合格；它适合的是「离线数据构建时对同一页精挑细选」的场景，而非「流水线里最后一根救命稻草」。你的实测数据应该能支撑或修正这个方向——**待本地验证**。

## 6. 本讲小结

- **anchor 文本是 PDF 文本对象直接抽出的「草稿」**：便宜但粗糙，早期塞进提示词给 VLM 对照（`build_finetuning_prompt` + `RAW_TEXT_START/END`），新版模型纯视觉后退役（`build_no_anchoring_v4_yaml_prompt` 无参数，`--target_anchor_text_len` help 写明 "not used for new models"）。
- **`get_anchor_text` 是五引擎分发器**（[anchor.py:17-49](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/anchor.py#L17-L49)）：三种直接提取引擎实现风格迥异——`pdftotext` 走外部命令（subprocess + timeout + returncode 断言，poppler 带阅读顺序启发式）、`pdfium` 走 Chrome 内核绑定、`pypdf` 纯 Python 无版面重排；三者对扫描件统统无能为力。
- **`topcoherency` = 三引擎全跑 + 小语言模型当裁判**：SmolLM-135M 计算平均每 token 对数似然 \(\frac{1}{N}\sum\log P(t_i \mid t_{<i})\)，分数最高者胜；懒导入避免轻量安装被迫装 torch；但它是全仓库无调用方的休眠路径，且对「三引擎皆空」的退化情形无保护。
- **`pdfreport` 是带坐标的结构化报告引擎**：文本元素带 `(x,y)`、图像元素带 bbox，预算截断时优先保留边缘元素再随机采样、按位置排序输出；它是 anchor 机制今天最活跃的形态——buildsilver（GPT-4o silver 数据）、bench 闭源基线、训练 dataloader 的旧 step 都在用它。
- **主 pipeline 中 anchor 只剩一个岗位**：`make_fallback_result`（[pipeline.py:233-250](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L233-L250)）在重试耗尽后用 `pdftotext` 抽文本顶上，`is_fallback=True` 标记质量、`is_valid=True` 保证流程不断，整篇去留交给 `--max_page_error_rate`。

## 7. 下一步学习建议

- **u4-l2（PDF 过滤器）**：本讲两次撞见 `olmocr/filter/` 包——`coherency.py` 住在这里、filter.py 直接 subprocess 调 `pdftotext` 抽前 5 页做语言检测。下一讲系统讲 `PdfFilter` 如何用 lingua 语言识别、表单检测与 SEO 垃圾词频把不合格文档挡在流水线外，与本讲的「文本提取」是同一底座的两种用法。
- **u7-l1（silver 数据生成）**：想看 `pdfreport` anchor 真正发挥威力的完整现场，读 `olmocr/data/buildsilver.py`——GPT-4o 如何拿「页面图片 + 坐标报告」产出训练用的高质量文本。
- **u6-l1（训练数据加载）**：`StaticLengthDocumentAnchoring`、`FinetuningPrompt` 与无锚 step 的并存将在 dataloader 精读中展开，理解「可组合 pipeline step」这一设计。
- **回顾 u2-l6 / u2-l8**：带着本讲对 fallback 的理解重读重试编排与 Dolma 输出，检查你是否能完整复述「单页失败 → 兜底 → 整篇裁决」三层防线。
