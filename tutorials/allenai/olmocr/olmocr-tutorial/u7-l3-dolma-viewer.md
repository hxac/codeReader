# Dolma 结果查看器与质量抽查

## 1. 本讲目标

在第 2 单元第 8 讲（u2-l8）中，我们已经知道流水线最终把每个 PDF 聚合成一篇 Dolma 文档 JSONL 落盘。但落盘只是开始——批量 OCR 一百万份 PDF 之后，你如何知道转写质量到底好不好？靠肉眼去 S3 里翻原始 PDF 再对照文本，效率极低。

本讲讲解 olmOCR 自带的质检工具 `olmocr/viewer/dolmaviewer.py`：它读取 Dolma JSONL，按需取回原始 PDF，把每一页渲染成图片，与该页的 OCR 文本左右并排拼成一个可以在浏览器里翻阅、可以一键切换 Markdown/原文视图的 HTML 报告。

学完本讲，你应当能够：

1. 说清 Dolma JSON 的每个字段在查看器中分别被用到哪里（很多字段根本没被显示——知道哪些「没被用」同样重要）。
2. 解释页级 span（`pdf_page_numbers` 属性）如何驱动「切文本 + 渲页图」的对照排版。
3. 独立运行 `python -m olmocr.viewer.dolmaviewer` 生成本地 HTML，并对一次真实转换结果做人工质量抽查。

## 2. 前置知识

本讲默认你已读过 u2-l8（Dolma 文档结构）与 u2-l3（PDF 渲染），这里把关键结论快速复述，并补充几个新名词。

- **Dolma 文档**：AI2 预训练语料库 Dolma 的标准 JSON 结构，核心字段为 `id`（全文 sha1）、`text`（全文）、`metadata`、`attributes`。olmOCR 的一行 JSONL 就是一篇 Dolma 文档，对应一个 PDF。
- **页级 span**：流水线把各页文本顺序拼接成 `text`，同时在 `attributes["pdf_page_numbers"]` 里为每页记录一个三元组 `[起始字符偏移, 结束字符偏移, 页码]`。相邻 span 首尾相接，无缝覆盖全文。注意一个容易踩的坑：**流水线里的 Python 变量名叫 `pdf_page_spans`，但落进 JSON 的键名是 `pdf_page_numbers`**，查看器读的正是后者。
- **渲染（render）**：用 poppler 的 `pdftoppm` 把 PDF 某一页画成图片。查看器复用 `olmocr/data/renderpdf.py` 里的函数，先出 PNG 再转 WEBP。
- **WEBP**：一种比 PNG 更小的图片格式。查看器把图片以 base64 内嵌进 HTML，图片越小 HTML 越轻。
- **Jinja2**：Python 最流行的模板引擎。你写一个带占位符的文本（模板），调用 `template.render(变量=值)` 把占位符填掉，得到最终文本。查看器用它生成 HTML 骨架。
- **smart_open**：一个「云地同构」的文件打开库——`open()` 一个本地路径或 `s3://` 路径用同一套代码。查看器用它读 JSONL，因此输入的 JSONL 文件本身可以放在 S3 上。
- **presigned URL（预签名 URL）**：S3 的一种临时授权链接，拿到链接的人在有效期内无需 AWS 凭证即可下载该对象。查看器用它让浏览报告的人能点开原始 PDF。
- **tarball 双冒号记法**：`压缩包路径::包内文件名`。olmOCR 在批量处理 tar 打包的 PDF 时，用这种记法在 `metadata["Source-File"]` 里记录「文件住在哪个包的哪一层」。

一句话建立全局直觉：**Dolma JSONL 是一本自带索引的账本，查看器按账本回放证据**——它不信任任何中间状态，只凭 `Source-File` 重新取回原始 PDF，再凭 span 把账本里的每一页文本与重新渲染出来的页面图像对上。

## 3. 本讲源码地图

| 文件 | 作用 |
|---|---|
| `olmocr/viewer/dolmaviewer.py` | 主程序：CLI 参数、读取 JSONL、取回 PDF、切页文本、渲染页图、套模板、写 HTML |
| `olmocr/viewer/dolmaviewer_template.html` | 单文档 Jinja2 模板：默认模式下每个文档生成一个独立 HTML |
| `olmocr/viewer/dolmaviewer_merged_template.html` | 合并模板：`--merge` 模式下每个 JSONL 文件生成一个大 HTML，带文档跳转下拉框 |
| `olmocr/data/renderpdf.py` | `render_pdf_to_base64webp`：单页 → PNG → WEBP → base64 |
| `olmocr/s3_utils.py` | `parse_s3_path` / `get_s3_bytes`：云地同构地取回字节（本地路径自动回退） |
| `olmocr/pipeline.py` | `build_dolma_document`：被查看的 Dolma JSON 的「生产端」，本讲复习其字段契约 |
| `pyproject.toml` | 依赖声明与打包配置：HTML 模板作为 package-data 随包分发 |

查看器在整个仓库中的位置很特殊：它是纯「消费端」，不写 workspace、不碰队列，任何实验都不会污染流水线状态——这也是它适合作为质量抽查工具的原因。

## 4. 核心概念与源码讲解

### 4.1 dolmaviewer CLI：命令行、主流程与 span 驱动的页级渲染

#### 4.1.1 概念说明

`dolmaviewer.py` 是一个独立的小工具，没有注册成 `olmocr` 那样的命令行脚本——`pyproject.toml` 的 `[project.scripts]` 只注册了 `olmocr` 一个入口（[pyproject.toml:L49-L50](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/pyproject.toml#L49-L50)），因此查看器要用 `python -m olmocr.viewer.dolmaviewer` 来运行。

它解决的问题：一篇 Dolma 文档里，所有页的文本被拼接成了一整根字符串，肉眼看不出「哪段文字来自哪一页」。只有把 span 三元组套上去，文本才能重新按页切开；再配合重新渲染的页面图像，才谈得上「逐页比对」。

先明确 span 的数学语义。设全文为 \(\text{text}\)，第 \(i\) 页的 span 为 \((s_i, e_i, p_i)\)，其中 \(p_i\) 是原始 PDF 中的页码（从 1 开始），则：

\[
s_1 = 0,\qquad e_i = s_{i+1},\qquad e_n = |\text{text}|,\qquad \text{page\_text}_i = \text{text}[s_i:e_i]
\]

即相邻 span 首尾相接，把全文切成互不重叠、按页码排列的段落。查看器要做的，就是对每个 span 执行这个切片，同时把 PDF 的第 \(p_i\) 页画成图。

#### 4.1.2 核心流程

CLI 层只有五个参数（详见 [olmocr/viewer/dolmaviewer.py:L340-L349](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/viewer/dolmaviewer.py#L340-L349)）：

| 参数 | 默认值 | 作用 |
|---|---|---|
| `jsonl_paths`（位置参数，可多个） | 必填 | Dolma JSONL 文件，本地或 `s3://`；本地路径支持 glob 通配符 |
| `--output_dir` | `dolma_previews` | HTML 输出目录 |
| `--template_path` | `dolmaviewer_template.html` | Jinja2 模板文件（注意：相对包目录解析，见 4.2） |
| `--s3_profile` | `None` | boto3 的 AWS profile 名，用于取 S3 上的 PDF 与生成 presigned URL |
| `--merge` | 关闭 | 开启后每个 JSONL 生成一个合并大 HTML，而非一文档一 HTML |

主流程（[olmocr/viewer/dolmaviewer.py:L238-L337](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/viewer/dolmaviewer.py#L238-L337)）用伪代码表示：

```text
main(jsonl_paths, output_dir, template_path, s3_profile, merge):
    建输出目录
    展开 JSONL 路径：
        s3:// 开头 → 原样保留（注意：查看器不展开 S3 通配符）
        否则 → glob.glob() 本地展开，无匹配则打印警告
    加载 Jinja 模板（merge 时无视 --template_path，固定用合并模板）
    boto3.Session(profile_name=s3_profile) 建 S3 客户端
    if merge:
        逐个 JSONL 文件：
            线程池并发处理每一行 → 收集文档字典
            用合并模板渲染 → 写 <jsonl文件名>_merged.html
    else:
        一个线程池吃掉所有文件的所有行：
            每行 → process_document() → 各自写一个 HTML
    打印输出目录
```

每个文档的处理（[olmocr/viewer/dolmaviewer.py:L80-L163](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/viewer/dolmaviewer.py#L80-L163)）：

```text
process_document(data):
    取 id / text / attributes / metadata
    source_file = metadata["Source-File"]        # 取回原始 PDF 的唯一依据
    pdf_bytes = get_pdf_bytes_from_source(source_file)   # 见 4.3
    写入临时 PDF 文件
    对 attributes["pdf_page_numbers"] 中的每个 span (start, end, page_num):
        page_text = text[start:end]              # 按 span 切出本页文本
        转义 5 个 HTML 危险字符（保留花括号给 LaTeX）
        base64_image = render_pdf_to_base64webp(临时PDF, page_num)  # 渲染本页图
    （临时 PDF 在 finally 中删除）
    若 source_file 是 s3:// → 生成 presigned URL
    template.render(...) → 写 <清洗后的source_file>.html
```

#### 4.1.3 源码精读

**Dolma 字段与查看器用途的完整映射。** 先看生产端：`build_dolma_document` 把页文本拼成全文、记录 span 三元组、组装 metadata（[olmocr/pipeline.py:L602-L651](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L602-L651)）。其中 span 的追加在 [olmocr/pipeline.py:L617](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L617)，写入 JSON 的键是 `"pdf_page_numbers"`（[olmocr/pipeline.py:L643](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L643)）——变量名与键名不一致，读代码时务必记住。查看器端的消费：

| Dolma 字段 | 在查看器中的去向 |
|---|---|
| `id` | HTML 页面标题、元数据表、错误日志 |
| `text` | 按 span 切片后成为每页正文（经转义塞进 `data-raw-text` 属性） |
| `attributes["pdf_page_numbers"]` | **驱动页级切分与页码**（[dolmaviewer.py:L84](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/viewer/dolmaviewer.py#L84)） |
| `attributes["primary_language"]` | 元数据区 Language（模板里取第 0 个元素） |
| `attributes["rotation_correction"]` | 元数据区 Rotation（取第 0 个元素） |
| `attributes` 其余键（`is_table`、`is_diagram` 等） | 整个 attributes 原样传入模板，但默认模板不显示（自定义模板可以取用，见 4.2） |
| `metadata["Source-File"]` | 取回原始 PDF 的依据 + 输出 HTML 文件名 + presigned URL 的对象 |
| `metadata["pdf-total-pages"]` / `total-input-tokens` / `total-output-tokens` / `olmocr-version` | 元数据区的 Pages / Tokens In / Tokens Out / OlmOCR 版本 |
| `source` / `created` | 元数据区的 Source / Created |
| `added` | 传给模板但默认模板不显示 |
| `metadata["total-fallback-pages"]` | **完全没有被查看器读取**——想知道 fallback 页比例，查看器帮不上忙 |

**span 切片与转义。** 这是 `process_document` 的心脏（[olmocr/viewer/dolmaviewer.py:L104-L118](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/viewer/dolmaviewer.py#L104-L118)）：对每个 span 解包出 `start_index, end_index, page_num`，切片得到页文本；然后逐个替换 5 个字符——`&` `<` `>` `"` `'`：

```python
for span in pdf_page_numbers:
    start_index, end_index, page_num = span
    page_text = text[start_index:end_index]
    # Escape only dangerous HTML characters, preserving curly braces for LaTeX
    page_text = page_text.replace("&", "&amp;")
    page_text = page_text.replace("<", "&lt;")
    ...
    base64_image = render_pdf_to_base64webp(local_pdf.name, page_num)
    pages.append({"page_num": page_num, "text": page_text, "image": base64_image})
```

为什么只转义这 5 个？因为页文本最终要放进 HTML 的属性值里（`data-raw-text="..."`，见 4.2），这 5 个字符会破坏 HTML 结构；而花括号 `{}`、反斜杠 `\` 等必须原样保留——它们是 LaTeX 公式的语法字符，KaTeX 要在浏览器里用。浏览器解析属性时会自动把 `&amp;` 还原回 `&`，所以 JavaScript 读到的仍是原文，转义是「无损往返」的。

**临时文件与容错。** 原始 PDF 字节写进一个 `delete=False` 的临时文件（[olmocr/viewer/dolmaviewer.py:L94-L101](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/viewer/dolmaviewer.py#L94-L101)），供逐页渲染；无论成败，`finally` 块都会关闭并删除它（[olmocr/viewer/dolmaviewer.py:L120-L125](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/viewer/dolmaviewer.py#L120-L125)）。整个文档处理被 `try/except Exception` 包住：任何一行 JSONL 出错只打印一条 `Error processing document ID ...` 然后跳过（[olmocr/viewer/dolmaviewer.py:L120-L122](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/viewer/dolmaviewer.py#L120-L122)），不会拖垮整个批次——「一文档失败不连坐」的取向与流水线一脉相承。

**输出文件名。** 非 merge 模式下，每个 HTML 的文件名由 `Source-File` 清洗而来：去掉 `s3://`，`/` 和 `.` 都换成 `_`（[olmocr/viewer/dolmaviewer.py:L157-L161](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/viewer/dolmaviewer.py#L157-L161)）；若没有 `Source-File` 则退化为 `id_{id}.html`。副作用是同一来源路径的两行文档会互相覆盖文件名，抽查大量重复来源时值得留意。

**并发与输入。** 两处 `ThreadPoolExecutor`（[L282](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/viewer/dolmaviewer.py#L282)、[L321](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/viewer/dolmaviewer.py#L321)）用线程池并行处理文档（渲染页图是阻塞的子进程调用，线程池能 overlap 等待时间）；进度条来自 `tqdm(as_completed(futures))`。JSONL 读取用生成器 `read_jsonl`（[olmocr/viewer/dolmaviewer.py:L55-L66](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/viewer/dolmaviewer.py#L55-L66)），底层是 `smart_open`——因此 `jsonl_paths` 直接填 `s3://bucket/results/output_xxx.jsonl` 也能工作，无需先下载到本地。

#### 4.1.4 代码实践

**实践：先摸清 CLI，再手工构造一个「离线也能跑」的最小 Dolma JSONL。**

一个环境提醒：`dolmaviewer.py` 顶部 `import jinja2` 和 `import tqdm`（[L13-L14](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/viewer/dolmaviewer.py#L13-L14)），但这两个库**并不在 `pyproject.toml` 的核心依赖里**（[pyproject.toml:L22-L40](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/pyproject.toml#L22-L40) 里找不到它们）。轻量安装下如果报 `ModuleNotFoundError`，手动补装即可（`pip install jinja2 tqdm`）。渲染页图还需要 poppler（`pdftoppm`，见 u1-l2）。

1. **实践目标**：不依赖 S3、不依赖 GPU，仅凭本地一个 PDF 就让查看器跑起来，从而验证你对 Dolma 字段契约的理解。

2. **操作步骤**：
   - 运行 `python -m olmocr.viewer.dolmaviewer --help`，对照 [olmocr/viewer/dolmaviewer.py:L341-L346](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/viewer/dolmaviewer.py#L341-L346) 制作一张参数表（参数名、默认值、作用）。
   - 选一个本地 PDF，比如仓库测试目录 `tests/gnarly_pdfs/` 下的任意一份。写一个小脚本（放在仓库之外的临时目录即可）构造一行 Dolma JSON：

     ```python
     # 示例代码：手工构造最小 Dolma JSONL（非项目原有代码）
     import json

     pdf_path = "/absolute/path/to/your.pdf"   # 指向你选的 PDF
     doc = {
         "id": "handmade-doc-001",
         "text": "第一页的文本。\n第二页的文本。",
         "source": "olmocr",
         "added": "2026-12-19",
         "created": "2026-12-19",
         "metadata": {
             "Source-File": pdf_path,
             "olmocr-version": "handmade",
             "pdf-total-pages": 2,
         },
         "attributes": {
             # 两页各占一段，span 首尾相接覆盖全文。
             # 「第一页的文本。」占索引 0-6，页间换行符索引 7 归前一页（u2-l8 约定），
             # 所以第 1 页 span 是 [0, 8]，第 2 页从 8 起、全长 15 结束。
             "pdf_page_numbers": [[0, 8, 1], [8, 15, 2]],
         },
     }
     with open("mini.jsonl", "w", encoding="utf-8") as f:
         f.write(json.dumps(doc, ensure_ascii=False) + "\n")
     ```

     注意 `text` 里的字符位置要与 span 完全对应（含换行符；建议用脚本算好偏移，别手数）。
   - 运行：`python -m olmocr.viewer.dolmaviewer mini.jsonl --output_dir previews`。

3. **需要观察的现象**：
   - 控制台出现 tqdm 进度条，最后打印 `Output HTML-viewable pages to directory: previews`；
   - `previews/` 下出现一个 HTML 文件，文件名是清洗后的 PDF 路径；
   - 打开 HTML：每页左侧是你的文本片段、右侧是该 PDF 对应页码的真实渲染图；
   - 全程不需要任何 AWS 凭证——`boto3.Session(profile_name=None)` 可以无凭证创建客户端，而 `generate_presigned_url` 失败时只会打印一行错误并返回 `None`（[olmocr/viewer/dolmaviewer.py:L69-L77](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/viewer/dolmaviewer.py#L69-L77)），本地路径则走 `get_s3_bytes` 的本地回退（[olmocr/s3_utils.py:L87-L98](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L87-L98)）。

4. **预期结果**：能看到图文并排的页面；第一页文本区显示「第一页的文本。」，第二页显示「第二页的文本。」，右侧图像分别是 PDF 的第 1、2 页。若把某个 span 的 `page_num` 改成 PDF 里不存在的页码，渲染会抛异常、该文档被跳过并打印 `Error processing document ID ...`。

5. 上述具体运行输出**待本地验证**（本讲义的作者只做了源码推演，未替你执行命令）。

#### 4.1.5 小练习与答案

**练习 1**：为什么没有 AWS 凭证也能对本地 JSONL + 本地 PDF 跑通整个查看器？

**答案**：三重原因叠加——(a) `boto3.Session(profile_name=None)` 创建客户端对象本身不需要有效凭证；(b) `Source-File` 是本地路径时，`get_s3_bytes` 直接走本地文件回退分支，根本不联网；(c) 唯一真正需要凭证的 `generate_presigned_url` 被 `try/except (NoCredentialsError, PartialCredentialsError)` 包住，失败只是打印并返回 `None`，浏览报告时该链接位置留空。

**练习 2**：`--merge` 与默认模式的输出粒度有什么区别？

**答案**：默认模式是「一行 JSONL → 一个 HTML」，文件名由 `Source-File` 清洗而来；`--merge` 是「一个 JSONL 文件 → 一个 `*_merged.html`」，内含该文件全部文档，顶部带文档跳转下拉框与文档计数。合并模式下输出文件名取 JSONL 文件名去掉 `.jsonl` 后缀加 `_merged.html`（[olmocr/viewer/dolmaviewer.py:L307-L311](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/viewer/dolmaviewer.py#L307-L311)）。

**练习 3**：如果某行 JSON 缺少 `metadata["Source-File"]`，会发生什么？

**答案**：`source_file` 为 `None`，`get_pdf_bytes_from_source` 里执行 `"::" in None` 触发 `TypeError`；这个异常在 `process_document` 的 `try` 块内被捕获，打印 `Error processing document ID ...` 后跳过该文档（输出文件名退化为 `id_{id}.html` 的分支不会走到，因为函数在渲染前就返回了）。批次中其他文档不受影响。

### 4.2 Jinja2 HTML 模板：服务端填空，客户端渲染

#### 4.2.1 概念说明

查看器的 HTML 生成分为泾渭分明的两半：

- **服务端（Python + Jinja2）只做「填空」**：把元数据、每页原文、base64 图片、presigned 链接填进一个静态骨架。服务端完全不解析 Markdown、不渲染 LaTeX。
- **客户端（浏览器里的 JavaScript）负责「渲染」**：从 jsdelivr CDN 加载 `marked.js`（Markdown → HTML）和 KaTeX（LaTeX → 排版公式），页面加载后由 JS 把原文渲染成漂亮的 Markdown 视图，并可一键切回原始文本视图。

这个分工的好处：Python 侧零重型渲染依赖（不用装 markdown 库），生成的 HTML 是自足的单文件（图片内嵌 base64），可以直接发给同事；代价是需要网络加载 CDN 上的两个 JS 库。

模板文件随包分发：`pyproject.toml` 的 package-data 明确把 `viewer/*.html` 打进安装包（[pyproject.toml:L140-L143](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/pyproject.toml#L140-L143)），Python 侧通过 `os.path.dirname(__file__)` 定位它们。

#### 4.2.2 核心流程

```text
服务端：
    Template(模板文本) 编译
    template.render(id=..., pages=..., s3_link=..., metadata=..., attributes=...)
        每页 pages[i] = {page_num, text(已转义), image(base64 webp)}
    写出 HTML

客户端（浏览器）：
    DOMContentLoaded
      → renderMarkdown()
          → 对每个 .text-content 节点：
              raw = getAttribute("data-raw-text")   # 浏览器已把实体还原成原文
              markdown 视图: innerHTML = marked.parse(renderLatexToHtml(raw))
              raw 视图:     innerHTML = "<pre>" + raw + "</pre>"
    点击切换按钮
      → 翻转 isMarkdownView → 重新 renderMarkdown()
```

Jinja2 语法速览（模板里出现的三类标记）：`{{ 表达式 }}` 输出值、`{% if %}...{% endif %}` 条件、`{% for x in xs %}...{% endfor %}` 循环。另外注意 `jinja2.Template()` 构造时默认 **autoescape=False**——不做自动 HTML 转义，这正是 4.1 中那段手工转义存在的原因：转义责任被代码显式承担了。

#### 4.2.3 源码精读

**模板加载与一个隐蔽的路径规则。** [olmocr/viewer/dolmaviewer.py:L257-L265](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/viewer/dolmaviewer.py#L257-L265)：

```python
template_file_name = "dolmaviewer_merged_template.html" if merge else template_path
with open(os.path.join(os.path.dirname(__file__), template_file_name), ...) as template_file:
```

两点值得注意：

1. `--template_path` 是**相对 `olmocr/viewer/` 包目录**拼接的，不是相对你的当前工作目录！所以默认值 `dolmaviewer_template.html` 才能命中包内模板。想用自定义模板必须传**绝对路径**（`os.path.join` 遇到绝对路径的第二参数会直接采用它）。
2. `--merge` 模式下 `--template_path` 被完全无视，固定使用包内的合并模板。

**页面区循环。** 单文档模板的核心（[olmocr/viewer/dolmaviewer_template.html:L321-L336](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/viewer/dolmaviewer_template.html#L321-L336)）：

```html
{% for page in pages %}
<div class="page-section" id="page-{{ page.page_num }}">
    <div class="text">
        <div class="text-content markdown" data-raw-text="{{ page.text }}"></div>
    </div>
    {% if page.image %}
    <div class="image">
        <a href="{{ s3_link }}#page={{ page.page_num }}" target="_blank">
        <img src="data:image/webp;base64,{{ page.image }}" alt="Page {{ page.page_num }} Image">
        </a>
    </div>
    {% endif %}
</div>
{% endfor %}
```

- 每页一个 `page-section`，CSS 用 flex 让文本占 2/3、图片占 1/3（左文右图）；
- 原文藏在 `data-raw-text` 属性里等 JS 来取——HTML 属性解析时会把 `&amp;` 还原为 `&`，所以 JS 拿到的是**未转义的原文**，4.1 的转义因此是无损往返；
- 图片内嵌为 `data:image/webp;base64,...`，点击图片会新标签页打开 presigned URL 并附 `#page=N` 片段——Chrome 等浏览器内置 PDF 查看器支持该片段语法直接跳页，方便「顺着文本发现可疑 → 点图跳到原 PDF 深挖」。

**客户端渲染脚本。** [dolmaviewer_template.html:L339-L413](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/viewer/dolmaviewer_template.html#L339-L413)：`renderLatexToHtml` 用三个正则先捕获 `$$...$$`、`\[...\]`、`\(...\)` 三种公式并交给 KaTeX 渲染成 HTML（[L353-L374](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/viewer/dolmaviewer_template.html#L353-L374)），再由 `marked.parse` 处理其余 Markdown；切换按钮只是翻转布尔值后对全部节点重渲（[L393-L407](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/viewer/dolmaviewer_template.html#L393-L407)）。Raw 视图用 `<pre>` 等宽字体展示，是核对模型「原话」的关键——Markdown 视图经过渲染，可能掩盖模型输出的原始格式缺陷（比如多余的空格、错位的表格管道符）。

**合并模板的差异。** [dolmaviewer_merged_template.html:L308-L326](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/viewer/dolmaviewer_merged_template.html#L308-L326) 顶部多出「Jump to document...」下拉框与文档计数，`{% for doc in documents %}` 外层循环套上文档分隔线（[L328-L411](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/viewer/dolmaviewer_merged_template.html#L328-L411)）。还有个细节：合并模板的 KaTeX 正则**多了 `$...$` 单美元内联公式**（[L429-L434](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/viewer/dolmaviewer_merged_template.html#L429-L434)），单文档模板没有——两份模板是手工维护的平行副本，功能略有漂移，用模板前值得先读一遍。

**为什么 WEBP？** 渲染调用 `render_pdf_to_base64webp(local_pdf.name, page_num)` 不传第三参，使用默认 1024 像素最长边（[olmocr/data/renderpdf.py:L63-L70](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/renderpdf.py#L63-L70)）：先把 PNG 渲出来，PIL 再转存为 WEBP，最后 base64。回忆 u2-l3——分辨率是场景超参数，推理用 1288，这里的预览图用更小的 1024：人眼抽查够用，而 base64 内嵌意味着每页图片体积都直接摊进 HTML 文件大小，几百页的大文档 HTML 会相当大，能省一点是一点。

#### 4.2.4 代码实践

**实践：自定义模板，显示默认模板不展示的字段。**

1. **实践目标**：亲手改一份模板副本，让元数据区额外显示每页的 `is_table` / `is_diagram` 标记，体会「Python 端已把 attributes 全量传入、显示什么完全由模板决定」。

2. **操作步骤**：
   - 把 `olmocr/viewer/dolmaviewer_template.html` 复制一份到仓库外的临时目录（比如 `mytemplate.html`），**不要改动仓库内文件**；
   - 在元数据网格（找到 `metadata-grid` 所在的 `{% if ... %}` 组）里仿照 Language 那一项（[dolmaviewer_template.html:L300-L305](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/viewer/dolmaviewer_template.html#L300-L305)）加两行：

     ```html
     {% if attributes.is_table %}
     <div class="metadata-item">
         <span class="metadata-label">Table pages:</span>
         <span class="metadata-value">{{ attributes.is_table }}</span>
     </div>
     {% endif %}
     {% if attributes.is_diagram %}
     <div class="metadata-item">
         <span class="metadata-label">Diagram pages:</span>
         <span class="metadata-value">{{ attributes.is_diagram }}</span>
     </div>
     {% endif %}
     ```

   - 用 4.1 的 `mini.jsonl` 重新运行，模板传**绝对路径**：

     ```bash
     python -m olmocr.viewer.dolmaviewer mini.jsonl \
         --output_dir previews2 \
         --template_path /absolute/path/to/mytemplate.html
     ```

3. **需要观察的现象**：新 HTML 元数据区多出两行，值是逐页布尔列表（如 `[True, False]`）——因为这两个 attribute 在生产端就是按页记录的列表（[olmocr/pipeline.py:L647-L648](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L647-L648)），其顺序与 `pdf_page_numbers` 的页序一致，可以对照哪个下标的页是表格。
   （若你手造的 `mini.jsonl` 没有这两个键，`{% if %}` 会跳过显示——顺带验证了模板对缺字段的健壮性。）

4. **预期结果**：能通过改模板而**不改一行 Python** 扩展报告内容；同时体会到「`--template_path` 相对路径会拼到包目录下」这个规则——如果传了相对路径，多半会报 `Error loading template`。

5. CDN 依赖行为（断网时正文区是否保持空白）**待本地验证**：从代码看，`marked.setOptions` 在脚本一开始就会执行（[dolmaviewer_template.html:L344](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/viewer/dolmaviewer_template.html#L344)），CDN 不可达时 `marked` 未定义、脚本中断，正文区不渲染，但原文仍在 `data-raw-text` 属性里，可用浏览器开发者工具查看。

#### 4.2.5 小练习与答案

**练习 1**：如果页文本里含有双引号而没有转义，会发生什么？

**答案**：页文本被填进 `data-raw-text="..."` 的属性值里，未转义的 `"` 会被浏览器当作属性结束符，导致 HTML 解析错乱——该页之后的所有内容可能被吞掉或错位。这正是 4.1 中转义清单包含 `"` 与 `'` 的原因。

**练习 2**：为什么把 Markdown/LaTeX 渲染放在浏览器端而不是 Python 端预渲染？

**答案**：(a) Python 侧只需 jinja2 填空，不用引入 markdown/LaTeX 渲染依赖，与「查看器是轻量消费端」的定位一致；(b) 生成的 HTML 是自足单文件，直接发给同事就能看；(c) 切换 Markdown/Raw 视图无需重新生成文件。代价：需要 CDN 网络加载 marked 与 KaTeX，完全离线时渲染功能降级。

**练习 3**：元数据区的 `Language` 显示的是哪种语言的什么？取的是哪个值？

**答案**：显示 `attributes.primary_language[0]`，即**第一页**的语言代码（模板取列表第 0 个元素，[dolmaviewer_template.html:L300-L305](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/viewer/dolmaviewer_template.html#L300-L305)）。生产端为每一页都记了语言，但模板只展示第一页的——多语言混排文档会以第一页语言为代表。`Rotation` 同理只显示第一页的旋转角。

### 4.3 tarball 双冒号路径解析与 presigned URL

#### 4.3.1 概念说明

批量处理 PDF 时，逐个传文件效率太低，olmOCR 支持把许多 PDF 打成 `tar.gz` 上传，处理时把整个 tar 当一个工作项（u2-l2）。于是 `metadata["Source-File"]` 可能长这样：

```text
s3://bucket/archives/docs.tar.gz::papers/abc.pdf
└──────────── 压缩包路径 ───────────┘└── 包内文件名 ──┘
```

查看器要展示这份文档，就必须解开这个记号，把 `abc.pdf` 的字节从 tar 包里抠出来——这就是 `get_pdf_bytes_from_source` 的职责（[olmocr/viewer/dolmaviewer.py:L20-L52](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/viewer/dolmaviewer.py#L20-L52)）。

配套的 `generate_presigned_url` 则解决另一个问题：报告读者看到可疑页面时，想打开**原始 PDF** 核对。若文档住在 S3 上，查看器生成一个一周有效的临时下载链接，并让图片的点击跳转带上 `#page=N` 锚点直达对应页。

#### 4.3.2 核心流程

```text
get_pdf_bytes_from_source(s3_client, source_file):
    若 source_file 含 "::":
        (tar_path, internal) = source_file.rsplit("::", 1)   # 从右侧切，包内路径含 :: 也不怕
        tar_bytes = get_s3_bytes(s3_client, tar_path)        # 云地同构，本地回退
        with tarfile.open(tar_bytes, mode="r:gz"):            # 硬编码 gzip 模式
            第一轮：member.name == internal 或 member.name 以 "/" + internal 结尾
                    → 读字节返回
            第二轮：os.path.basename(member.name) == internal → 读字节返回
            都没中 → raise ValueError
    否则:
        return get_s3_bytes(s3_client, source_file)
```

两轮匹配是核心设计：第一轮尊重完整路径，第二轮只比文件名。为什么要第二轮？因为同一个 PDF 在不同打包方式下的内部路径可能是 `papers/abc.pdf`、`./papers/abc.pdf` 甚至 `abc.pdf`，第二轮 basename 兜底能显著提高命中率。代价是：若包内不同目录存在同名文件，可能匹配到错误成员（返回第一个命中项）——抽查场景下这个风险可接受，比对不通过时值得回头检查。

presigned URL 的有效期计算在 [olmocr/viewer/dolmaviewer.py:L69-L77](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/viewer/dolmaviewer.py#L69-L77)：`ExpiresIn = 3600 × 24 × 7 − 100`，即「一周减 100 秒」——留一点余量避免链接在分享出去的最后一刻刚好过期。

另一个值得注意的细节：tarball 来源生成 presigned URL 时，链接指向**整个 tar 包**而不是包内单个文件——S3 上没有「包内成员」这个对象，只能先下载整个压缩包（[olmocr/viewer/dolmaviewer.py:L129-L133](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/viewer/dolmaviewer.py#L129-L133) 先 `rsplit("::")` 再生成 URL）。此时 `#page=N` 锚点自然无从谈起，点击会下载整个 tar.gz。

#### 4.3.3 源码精读

**双冒号解析。** [olmocr/viewer/dolmaviewer.py:L27-L52](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/viewer/dolmaviewer.py#L27-L52)：

```python
if "::" in source_file:
    tar_path, internal_filename = source_file.rsplit("::", 1)
    tar_bytes = get_s3_bytes(s3_client, tar_path)
    with tarfile.open(fileobj=BytesIO(tar_bytes), mode="r:gz") as tar:
        for member in tar.getmembers():
            if member.name == internal_filename or member.name.endswith("/" + internal_filename):
                ...
        for member in tar.getmembers():          # 第二轮 basename 兜底
            if os.path.basename(member.name) == internal_filename:
                ...
        raise ValueError(f"File '{internal_filename}' not found in archive '{tar_path}'")
else:
    return get_s3_bytes(s3_client, source_file)
```

四个要点：

1. `rsplit("::", 1)` **从右侧**只切一次——即便包内路径本身含 `::`（罕见但合法）也不会切错位置；
2. `tarfile.open(..., mode="r:gz")` 硬编码 gzip 解压：**纯 `.tar` 包会解不开**，报错被上层捕获后跳过该文档；
3. 整个 tar 的字节先全部读进内存（`BytesIO`），不是流式解包——大压缩包会占内存，抽查时挑包的大小要心里有数；
4. 第一轮的 `endswith("/" + internal_filename)` 容忍 `./papers/abc.pdf` 这类前缀差异。

**取字节的云地同构。** `get_s3_bytes`（[olmocr/s3_utils.py:L87-L98](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L87-L98)）先判断是否 `s3://`、`gs://`、`weka://` 开头，否则直接读本地文件——所以 **tar 包放在本地磁盘也能完整演练 `::` 语法**，这是 4.3.4 实践的基础。S3 分支则通过 `parse_s3_path` 拆出 bucket 与 key（[olmocr/s3_utils.py:L26-L33](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L26-L33)）。

**presigned URL 生成与容错。** [olmocr/viewer/dolmaviewer.py:L129-L133](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/viewer/dolmaviewer.py#L129-L133) 先把 tarball 记号剥成包路径；[L69-L77](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/viewer/dolmaviewer.py#L69-L77) 生成 URL 时用 `try/except` 捕获凭证类异常——无凭证环境下报告仍能生成，只是少了跳转链接。

#### 4.3.4 代码实践

**实践：在本地复现 tarball 双冒号路径解析。**

1. **实践目标**：亲手打包一个 `tar.gz`、亲手构造 `::` 记法的 `Source-File`，验证查看器能从包里正确抠出 PDF；再故意制造「找不到成员」错误，观察容错行为。

2. **操作步骤**：
   - 准备目录与 PDF 后，把 PDF 打进 **gzip 压缩** 的 tar 包（注意代码里 `mode="r:gz"`，纯 `.tar` 不行）：

     ```bash
     mkdir -p packed/papers
     cp /path/to/your.pdf packed/papers/report.pdf
     tar czf mydocs.tar.gz -C packed papers/report.pdf
     ```

   - 修改 4.1 的构造脚本，把 `Source-File` 换成相对路径记法：

     ```python
     # 示例代码：tarball 记法的 Source-File（非项目原有代码）
     doc["metadata"]["Source-File"] = "mydocs.tar.gz::papers/report.pdf"
     ```

   - 运行 `python -m olmocr.viewer.dolmaviewer mini.jsonl --output_dir previews3`。
   - 对照实验一：把 `Source-File` 改成 `mydocs.tar.gz::report.pdf`（只有 basename），再跑一次——应命中第二轮 basename 匹配。
   - 对照实验二：把 `Source-File` 改成 `mydocs.tar.gz::not_exist.pdf`，再跑一次。

3. **需要观察的现象**：
   - 主实验：HTML 正常生成，页图来自包内 `papers/report.pdf`——本地 tar 走了 `get_s3_bytes` 的本地回退，全程无 S3；
   - 对照实验一：仍能找到文件（basename 兜底生效）；
   - 对照实验二：控制台打印 `Error processing document ID ...: File 'not_exist.pdf' not found in archive 'mydocs.tar.gz'`，批次不中断。

4. **预期结果**：验证「两轮匹配」的每一轮，以及异常只跳过单文档的容错边界。由于 `s3_link` 只对 `s3://` 开头的路径生成（[dolmaviewer.py:L131](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/viewer/dolmaviewer.py#L131)），本地报告的图片点击不会跳转（`href` 为 `#page=N` 锚点，点击只滚到页内位置）。

5. 具体控制台输出**待本地验证**。

#### 4.3.5 小练习与答案

**练习 1**：`s3://bucket/archives/docs.tar.gz::papers/abc.pdf` 各部分分别如何被处理？

**答案**：`rsplit("::", 1)` 得到 `tar_path = s3://bucket/archives/docs.tar.gz`、`internal_filename = papers/abc.pdf`；下载整个 tar 的字节到内存；第一轮找 `member.name == "papers/abc.pdf"` 或以 `/papers/abc.pdf` 结尾的成员，命中后读取该成员字节。生成 presigned URL 时用的是剥掉 `::` 尾巴后的 tar 路径本身。

**练习 2**：为什么需要两轮匹配？它的代价是什么？

**答案**：不同打包方式的包内路径前缀不一致（`papers/abc.pdf` / `./papers/abc.pdf` / `abc.pdf`），第二轮 basename 匹配能兜住这些差异。代价是包内若有多个同名文件，可能返回错误成员（第一个 basename 命中者），且单靠 basename 无法区分目录。

**练习 3**：把 `mydocs.tar.gz` 换成未压缩的 `mydocs.tar` 会发生什么？

**答案**：`tarfile.open(..., mode="r:gz")` 期望 gzip 流，遇到未压缩的 tar 会抛 `tarfile.ReadError`，被 `process_document` 捕获后打印错误并跳过该文档。这是双冒号语法「只支持 gzip 压缩 tar」的硬约束。

## 5. 综合实践

**用查看器完成一次真实转换结果的人工质量抽查。** 前面的实践用的都是手造 JSONL；现在把真数据接进来，跑一次完整的「转换 → 查看器 → 抽查」闭环。

**准备材料**（三选一，按你的环境）：

- 最好：u1-l3 运行 `olmocr ./localworkspace --markdown --pdfs <pdf>` 留下的 `./localworkspace/results/output_*.jsonl`——里面是真实流水线的完整 Dolma 文档；
- 次好：任何一个现成的 Dolma JSONL（字段契约见 4.1.3 的映射表）；
- 兜底：用 4.1 的手造 `mini.jsonl`。

**步骤**：

1. 运行非合并模式：

   ```bash
   python -m olmocr.viewer.dolmaviewer ./localworkspace/results/'output_*.jsonl' \
       --output_dir my_preview
   ```

   注意本地路径走 `glob.glob` 展开，所以 `output_*.jsonl` 通配符可以一次吃进所有分片文件（S3 路径则不展开通配符）。
2. 打开 `my_preview/` 下的任一 HTML。先看元数据区：Pages 数、Tokens In/Out、第一页语言与旋转角。
3. 逐页抽查，每页回答四个问题（这就是一份「人工版 olmOCR-Bench」清单）：
   - 页眉/页脚/页码是否被正确剔除（对照右图）；
   - 阅读顺序是否合理（双栏、表格、脚注）；
   - 公式与表格在 Markdown 视图下是否成形，切到 Raw 视图看原始输出是否干净；
   - 文本与图像内容是否一一对应——若某页文本明显来自别的页，多半是 span 或页码出了问题。
4. 再跑一次 `--merge`，对比两种产物形态：单文档 HTML 便于逐份转发，合并 HTML 便于一份份快速跳转批量过。
5. 随机挑 3 页，从 HTML 里读出页码，再在源 PDF（或 presigned 链接 `#page=N`）里翻到同一页，验证 `pdf_page_numbers` 的页码映射准确无误。

**产出**：一份简短的抽查笔记——抽了几页、发现几类问题（如「老扫描件人名 OCR 错误」「表格边界丢失」）。这与 u5 系列的机器评分互补：bench 给你分数，查看器给你直觉。

（运行中的具体输出与页面效果**待本地验证**；作者基于源码推演给出上述预期。）

## 6. 本讲小结

- **查看器是纯消费端**：只读 Dolma JSONL，按 `metadata["Source-File"]` 重新取回原始 PDF、按 `attributes["pdf_page_numbers"]` 的 span 三元组把全文切片逐页对照渲染，不写 workspace、不碰流水线状态。
- **命名陷阱**：生产端变量叫 `pdf_page_spans`，落盘键名是 `pdf_page_numbers`——span 语义（`[起始, 结束, 页码]`，首尾相接覆盖全文）不变，读 JSON 时认键名。
- **服务端填空、客户端渲染**：Python + Jinja2 只把转义后的原文、base64 WEBP 图与元数据填进模板；Markdown/LaTeX 渲染全部交给浏览器里的 marked.js + KaTeX（依赖 CDN）。
- **转义策略**：只转义 `& < > " '` 五个 HTML 危险字符，花括号与反斜杠为 LaTeX 原样保留；原文放 `data-raw-text` 属性，浏览器解析属性时自动还原实体，JS 读到的仍是原文。
- **双冒号记法**：`tar包::包内文件`，`rsplit` 切分、`r:gz` 硬编码 gzip、两轮匹配（全路径 → basename）加兜底 ValueError；本地路径可凭 `get_s3_bytes` 的本地回退完整离线演练。
- **工程细节**：`--template_path` 相对包目录解析（自定义模板要传绝对路径）、`--merge` 无视该参数；`jinja2`/`tqdm` 未声明在 pyproject 核心依赖里；无 AWS 凭证也能处理本地数据，presigned URL 生成失败优雅降级为无链接。

## 7. 下一步学习建议

- **顺着「谁还在消费 `pdf_page_numbers`」走**：`olmocr/data/prepare_workspace.py`（[L100-L115](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/prepare_workspace.py#L100-L115)）同样按这个属性切页文本，把 Dolma 文档反向整理成带 md/pdf 配对的工作区——读完你会对「span 是 Dolma 与训练数据之间的通用接口」有更深的体会。
- **定性 → 定量**：本讲的抽查给你直觉，u5 系列的 olmOCR-Bench 给你可复现的分数；两者结合才是完整的质量评估。可以试着把你在抽查中发现的问题对应到 bench 的八种测试类型，看机器评分是否覆盖了你的观察。
- **定制你的查看器**：复制两份模板做深度定制（如给 fallback 页加红色边框——注意 `total-fallback-pages` 没有传入模板，需要动 Python 侧的 `display_metadata`，届时记得 fork 而不是改仓库文件）。
- 本系列讲义到此收束：从跑通第一条命令（u1），到精读流水线（u2）、队列与部署（u3）、支撑工具（u4）、评测（u5）、训练（u6）、数据构建与查看器（u7），你已走完 olmOCR 的完整链路。回头看 `olmocr/pipeline.py` 的 `main()`，它的每个分支你现在都认识了。
