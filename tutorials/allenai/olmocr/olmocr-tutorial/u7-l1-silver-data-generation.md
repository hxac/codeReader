# 用 GPT-4o 构建 silver 训练数据

> 所属单元：单元 7 合成数据与工具生态 · 讲义 u7-l1（advanced）
> 前置讲义：u2-l4（提示词体系与 PageResponse）。本讲在其基础上，深入「数据是怎么造出来的」这一侧。

## 1. 本讲目标

学完本讲，你应该能够：

1. 说出 silver 数据的确切含义，以及它在 olmOCR「老师标数据 → 学生学格式与内容」训练路线中的位置。
2. 逐句解释 silver 提示词里的五条铁律（数学、表格、页眉页脚、手写、幻觉），并说明「位置坐标锚文本」和「保留跨页句子」这两条约束为什么存在。
3. 描述 `buildsilver.py` 的完整主流程：水库采样选文档、按页采样、渲染 2048px 图片、生成带坐标的锚文本、拼装成 OpenAI Batch API 请求行、99MB 滚动切分。
4. 描述 `runopenaibatch.py` 的提交/回取两段式流程：上传文件 → 创建批次 → 轮询状态 → 下载结果 → 删除文件释放配额，以及支撑这一切的本地状态机。
5. 把三个脚本串成闭环：请求文件 → batch 结果 → `process_openai_batch_results.py` 回收成 front matter markdown + PDF 训练对——也就是第 6 单元 `BaseMarkdownPDFDataset` 直接消费的形态。

## 2. 前置知识

### 2.1 gold 标注 vs silver 标注

- **gold 数据（金标）**：人工逐条校对过的标注，质量最高但贵、慢、量少。
- **silver 数据（银标）**：由另一个更强的模型自动生成的标注，便宜、量大，但带有噪声。

olmOCR 的训练文本主要来自 silver 数据：让当时最强的多模态商业模型 GPT-4o 阅读页面图片并写出高质量自然文本，再把「（页面，GPT-4o 的文本）」当作训练 7B 学生模型的监督信号。

### 2.2 蒸馏：老师出答案，学生学行为

用大模型的输出当小模型的训练目标，这一范式叫**知识蒸馏（distillation）**：GPT-4o 是老师（teacher），微调前的 Qwen2.5-VL 7B 是学生（student）。学生要学的不只是「转写内容」，还包括**输出格式**——front matter 加正文的 markdown 结构（见 u2-l5 的 `FrontMatterParser`）。蒸馏只需要「老师的答案」，不需要「老师的推理过程」，所以一次离线生成、永久复用。

### 2.3 OpenAI Batch API：离线、半价、按文件收发

silver 数据是**离线任务**：不需要实时响应，可以攒几万条请求一起提交。OpenAI 为此提供 Batch API：

- 把 N 条请求写成一个 JSONL 文件（每行一条独立请求），上传后创建一个批次（batch），OpenAI 在最长 24 小时的完成窗口内慢慢算完，再给你一个结果文件（每行一条结果）。
- [olmocr/data/buildsilver.py:32-39](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/buildsilver.py#L32-L39) 的源码注释直言：batch 系统价格只有常规 API 的一半、性能完全一致——对百万页级的离线标注任务，这是决定性优势。
- 代价是**异步与配额管理**：你得自己轮询批次状态、自己回收结果文件，并且 OpenAI 账户的文件存储有 100GB 上限（见 [olmocr/data/runopenaibatch.py:16](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py#L16)）。

### 2.4 与前置讲义的衔接

| 你应该已经知道 | 来自哪一讲 | 本讲怎么用 |
|---|---|---|
| `PageResponse` 六字段与 `__post_init__` 校验 | u2-l4 | 老师模型的结构化输出契约就是它 |
| front matter 解析（`FrontMatterParser`） | u2-l5 | 回收后的训练 md 必须能被它解析 |
| Dolma 文档把各页 `natural_text` 顺序拼接 | u2-l8 | 解释「保留跨页句子」约束的动机 |
| 锚文本与 `pdfreport` 引擎 | u4-l1 | silver 提示词里的 `base_text` 由它生成 |
| `PdfFilter`（语言/SEO 垃圾过滤） | u4-l2 | buildsilver 在标注前先过滤文档 |
| `render_pdf_to_base64png` 渲染原理 | u2-l3 | 2048px 高保真渲染给老师看 |
| `BaseMarkdownPDFDataset` 扫描 md/pdf 配对 | u6-l1 | silver 数据最终的消费端 |

## 3. 本讲源码地图

| 文件 | 职责 | 在本讲中的角色 |
|---|---|---|
| [olmocr/data/buildsilver.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/buildsilver.py) | 采样 PDF、逐页拼装 GPT-4o 请求，输出 `output_N.jsonl` 请求文件 | 最小模块一：主流程 |
| [olmocr/prompts/prompts.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/prompts.py) | silver 提示词模板 + 结构化输出 schema | 最小模块二：提示词 |
| [olmocr/data/runopenaibatch.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py) | 上传请求文件、创建/轮询批次、回取结果、管理 100GB 配额 | 最小模块三：batch 编排（提交段） |
| [olmocr/data/process_openai_batch_results.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/process_openai_batch_results.py) | 把 batch 结果解析、格式化成 front matter markdown，落成 md+pdf 训练对 | 最小模块三：batch 编排（结果落地段） |
| [olmocr/prompts/anchor.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/anchor.py) | `pdfreport` 引擎产出带坐标的锚文本 | 提示词里 `base_text` 的来源 |
| [olmocr/data/renderpdf.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/renderpdf.py) | 页面渲染为 base64 PNG | 请求体里的图片载荷 |
| [olmocr/filter/filter.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/filter/filter.py) | 语言与 SEO 垃圾过滤 | 标注前的质量闸门 |
| [README.md](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/README.md) | 「Code overview」把 buildsilver 列为可复用件 | 官方定位佐证 |

README 的 Code overview 明确把这条流水线列为「值得你自己项目复用的部件」：[README.md:495-496](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/README.md#L495-L496)。

## 4. 核心概念与源码讲解

### 4.1 最小模块一：buildsilver 主流程——从海量 PDF 到批量请求文件

#### 4.1.1 概念说明

`buildsilver.py` 是 silver 数据工厂的**第一道工序**：它本身不调用任何 OpenAI 接口，只负责把「一页 PDF」翻译成「一行 OpenAI Batch API 请求」，攒够一批后写进请求文件。真正发起调用的是 4.3 节的 `runopenaibatch.py`。

为什么这一步有专门设计？

- **文档太多**：候选 PDF 可能有几百万个，但预算只够标注几千个文档的若干页——需要**均匀采样**，还要在不知道总数的情况下就能采样（**水库采样**，reservoir sampling）。
- **标注很贵**：每一页都是一次 GPT-4o 调用。每个文档只采少量页（默认至多 15 页），多样性靠文档数量而不是页数来保证。
- **垃圾进垃圾出**：SEO 垃圾站 PDF 标出来的也是垃圾，所以标注前先过 `PdfFilter`（u4-l2）。

#### 4.1.2 核心流程

```text
main()
 ├─ 解析参数（num_sample_docs=5000, max_sample_pages=15, first_n_pages=0, ...）
 ├─ 用「水库采样」收集 PDF 路径（reservoir_size 默认 10 × num_sample_docs）
 │    支持 S3 glob / 本地 glob / txt 路径清单 三种来源
 ├─ random.shuffle(pdf_paths)  ← 洗牌，消除水库槽位与处理顺序的相关性
 └─ 循环（ProcessPoolExecutor 多进程并发）：
      ├─ process_pdf(path)
      │    ├─ s3:// 路径 → 下载到 /tmp
      │    ├─ PdfFilter 过滤（--no_filter 可关闭），命中则整篇跳过
      │    ├─ pypdf 数页数 → sample_pdf_pages 挑页
      │    └─ 逐页 build_page_query()  ← 单页失败不影响其他页（try/except）
      │         ├─ render_pdf_to_base64png(page, 2048)
      │         ├─ get_anchor_text(page, pdf_engine="pdfreport")
      │         └─ 拼请求体：custom_id / method / url / body
      └─ 每条请求 json.dumps 成一行，写入 output_N.jsonl
           └─ 文件超过 99MB 就滚动切出 output_{N+1}.jsonl
      └─ 凑够 num_sample_docs 个「有产出的 PDF」后提前停止
```

#### 4.1.3 源码精读

**（1）单页请求 `build_page_query`：整条流水线的原子单位**

先看两个常量与入口，注意渲染分辨率特意取 2048——这是仓库里最高的推理分辨率（u2-l3 梳理过：流水线推理 1288、SFT 训练 1024）：**老师要看最清楚的图**，标注质量优先。

- [olmocr/data/buildsilver.py:22](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/buildsilver.py#L22)：`TARGET_IMAGE_DIM = 2048`，渲染目标长边 2048 像素。
- [olmocr/data/buildsilver.py:25](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/buildsilver.py#L25)：模块级 `pdf_filter = PdfFilter()`。注意这行会在 **import 该模块时**就预载 lingua 语言模型（[olmocr/filter/filter.py:23](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/filter/filter.py#L23)），比较重——这是 4.1.4 实践里我们「不直接 import 它」的原因。

[olmocr/data/buildsilver.py:28-62](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/buildsilver.py#L28-L62) 的 `build_page_query(local_pdf_path, pretty_pdf_path, page)` 为一页生成一条完整的请求：

```python
def build_page_query(local_pdf_path: str, pretty_pdf_path: str, page: int) -> dict:
    image_base64 = render_pdf_to_base64png(local_pdf_path, page, TARGET_IMAGE_DIM)
    anchor_text = get_anchor_text(local_pdf_path, page, pdf_engine="pdfreport")
    ...
    return {
        "custom_id": f"{pretty_pdf_path}-{page}",
        "method": "POST",
        "url": "/v1/chat/completions",
        "body": { "model": "gpt-4o-2024-08-06", ... },
    }
```

请求体的每个字段都值得说一句：

| 字段 | 值 | 设计意图 |
|---|---|---|
| `custom_id` | `f"{pretty_pdf_path}-{page}"`（[L41](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/buildsilver.py#L41)） | **请求与结果的唯一连接键**，同时编码「哪个 PDF 的第几页」，回收阶段靠它反查原文 |
| `url` | `/v1/chat/completions`（[L43](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/buildsilver.py#L43)） | Batch API 的行格式就是「相对 URL + body」，OpenAI 按行转发到该端点 |
| `model` | `gpt-4o-2024-08-06`（[L45](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/buildsilver.py#L45)） | **钉死的快照版本号**，不是 `gpt-4o`。数据工程要可复现，模型版本漂移会污染数据集 |
| `messages` | 先文本块、后图片块（[L50-L51](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/buildsilver.py#L50-L51)） | 文本块是 silver 提示词；图片用 `data:image/png;base64,...` 内嵌；先读指令再看图 |
| `temperature` | `0.1`（[L55](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/buildsilver.py#L55)） | 近乎确定性输出，保证训练标注的一致性；与流水线推理首次尝试的温度一致（u2-l6 的 `TEMPERATURE_BY_ATTEMPT` 首档也是 0.1） |
| `max_tokens` | `6000`（[L56](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/buildsilver.py#L56)） | 单页输出的硬顶，防止退化重复烧钱；6000 对一页文本非常宽裕 |
| `logprobs` / `top_logprobs` | `True` / `5`（[L57-L58](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/buildsilver.py#L57-L58)） | 源码注释：不要额外花钱，但可以事后用来识别可疑回答（低置信度的标注适合剔除） |
| `response_format` | `openai_response_format_schema()`（[L59](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/buildsilver.py#L59)） | 结构化输出：强制 JSON、schema 校验，详见 4.2.3 |

[olmocr/data/buildsilver.py:32-39](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/buildsilver.py#L32-L39) 这段注释本身就是一个「GPT-4o 数据工程经验清单」，作者写了五条心得：用 batch 半价、非聊天机器人就用结构化输出、**schema 字段顺序＝模型作答顺序**（可以让模型先答简单的元数据题再写正文，天然 chain-of-thought）、提示词里的错别字会真实影响性能、记得要 logprobs。

**（2）采页与单文档处理**

- [olmocr/data/buildsilver.py:64-71](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/buildsilver.py#L64-L71) `sample_pdf_pages`：页数不多于 `first_n_pages` 就全取；否则保底前 `first_n_pages` 页，再从剩余页里随机抽满 `max_sample_pages`。默认参数下（`first_n_pages=0, max_sample_pages=15`，见 [L119-L120](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/buildsilver.py#L119-L120)），一篇 100 页的 PDF 只会随机标注 15 页。
- [olmocr/data/buildsilver.py:84-110](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/buildsilver.py#L84-L110) `process_pdf`：S3 路径先下载到 `/tmp`（[L85-L89](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/buildsilver.py#L85-L89)）；默认先过 `pdf_filter.filter_out_pdf`，命中垃圾规则就整篇返回空（[L91-L93](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/buildsilver.py#L91-L93)）；数页数、挑页之后**逐页 try/except**（[L103-L108](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/buildsilver.py#L103-L108)）——某一页渲染失败只打印错误，不拖垮整篇文档。

**（3）main：水库采样、99MB 切分、多进程与提前停止**

水库采样（[olmocr/data/buildsilver.py:129-175](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/buildsilver.py#L129-L175)）解决的问题是：**在只扫一遍、事先不知道总数的情况下，从 N 个路径里均匀抽出 m 个**。算法是教科书式的 Algorithm R：水库未满时直接放入；水库满了之后，第 n 个到来的路径以

\[ P = \frac{m}{n} \]

的概率替换水库中随机一个槽位（代码在 [L152-L154](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/buildsilver.py#L152-L154)：`s = random.randint(1, n)`，若 `s <= reservoir_size` 则替换第 `s-1` 槽）。可以证明扫描结束后每个路径留在水库中的概率相等，都是 \( \frac{m}{N} \)。三种输入源（S3 分页列举、本地 `glob.iglob`、txt 清单）都走同一套水库逻辑。

水库容量默认放大 10 倍（[olmocr/data/buildsilver.py:126-127](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/buildsilver.py#L126-L127)）：`reservoir_size = 10 * num_sample_docs`。因为过滤、渲染失败、空文档都会淘汰样本，超额配置才凑得够目标数量。

采样后先 `random.shuffle`（[L178](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/buildsilver.py#L178)）：水库里的槽位顺序与路径到来顺序相关，不洗牌的话「先处理哪 5000 个」会系统性偏向早期到来的路径。

写文件（[olmocr/data/buildsilver.py:183-227](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/buildsilver.py#L183-L227)）：每条请求 `json.dumps` 成一行写入，单文件上限 99MB（[L185](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/buildsilver.py#L185)），超了就关闭当前文件、滚动开出 `output_{N+1}.jsonl`（[L216-L222](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/buildsilver.py#L216-L222)）。**文件粒度＝批次粒度＝重试粒度**：每个 `output_N.jsonl` 之后都对应一次独立的 batch 提交。

并发与止损（[olmocr/data/buildsilver.py:199-240](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/buildsilver.py#L199-L240)）：`ProcessPoolExecutor` 多进程并行跑 `process_pdf`（渲染是 CPU 密集的子进程调用，进程池绕开 GIL）；`as_completed` 收结果；一旦凑够 `num_sample_docs` 个有产出的 PDF 就 `executor.shutdown(cancel_futures=True)` 提前止损（[L235-L237](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/buildsilver.py#L235-L237)）——标注预算是硬约束。

#### 4.1.4 代码实践

**实践目标**：不 import 重量级的 buildsilver 模块，手工复刻 `build_page_query`，为仓库自带的一页 PDF 拼出一条完整、可直接提交 Batch API 的请求体（只打印与落盘，不调用 API，不花一分钱）。

**操作步骤**：

1. 确认环境：已完成 u1-l2 的安装（需要系统 poppler），并 `cd` 到本仓库根目录，使 `tests/gnarly_pdfs/` 可达。
2. 新建 `silver_request_demo.py`（**示例代码**，非 olmocr 源码）：

```python
# silver_request_demo.py —— 示例代码：手工复刻 build_page_query
import json

from olmocr.data.renderpdf import render_pdf_to_base64png
from olmocr.prompts import build_openai_silver_data_prompt, openai_response_format_schema
from olmocr.prompts.anchor import get_anchor_text

PDF_PATH = "tests/gnarly_pdfs/edgar.pdf"  # 换成 tests/gnarly_pdfs/ 下任意 PDF 亦可
PAGE = 1
TARGET_IMAGE_DIM = 2048                   # 与 buildsilver.TARGET_IMAGE_DIM 一致

# 第 1 步：渲染页面为长边 2048px 的 base64 PNG（u2-l3 讲过的 dpi 换算）
image_base64 = render_pdf_to_base64png(PDF_PATH, PAGE, TARGET_IMAGE_DIM)

# 第 2 步：用 pdfreport 引擎提取「带坐标」的锚文本（u4-l1 讲过的引擎之一）
anchor_text = get_anchor_text(PDF_PATH, PAGE, pdf_engine="pdfreport")
print("===== anchor_text 前 600 字符 =====")
print(anchor_text[:600])

# 第 3 步：套入 silver 提示词模板
prompt = build_openai_silver_data_prompt(anchor_text)

# 第 4 步：按 OpenAI Batch API 的行格式拼装请求体
request = {
    "custom_id": f"{PDF_PATH}-{PAGE}",
    "method": "POST",
    "url": "/v1/chat/completions",
    "body": {
        "model": "gpt-4o-2024-08-06",
        "messages": [
            {
                "role": "user",
                "content": [
                    {"type": "text", "text": prompt},
                    {"type": "image_url", "image_url": {"url": f"data:image/png;base64,{image_base64}"}},
                ],
            }
        ],
        "temperature": 0.1,
        "max_tokens": 6000,
        "logprobs": True,
        "top_logprobs": 5,
        "response_format": openai_response_format_schema(),
    },
}

# 第 5 步：落盘成一行 JSONL 并打印统计（不发送任何网络请求）
with open("one_silver_request.jsonl", "w") as f:
    f.write(json.dumps(request) + "\n")

print("custom_id =", request["custom_id"])
print("prompt 总长 =", len(prompt), "字符")
print("图片 base64 长度 =", len(image_base64), "字符")
print("整条请求大小 ≈", len(json.dumps(request).encode("utf-8")), "字节")
```

3. 运行：`python silver_request_demo.py`。若提示缺 `pyyaml`/`tqdm` 之类的包，按报错 `pip install` 补齐即可（基础安装清单见 [pyproject.toml:22-40](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/pyproject.toml#L22-L40)）。

**需要观察的现象**：

- 打印出的 `anchor_text` 第一行是 `Page dimensions: 宽x高`，其后是 `[x坐标x y坐标]文本片段` 行，夹杂 `[Image x0x y0 to x1x y1]` 行——这就是 pdfreport 引擎的「带位置信息的原始文本」。
- 打开 `one_silver_request.jsonl`，肉眼确认它与 `build_page_query` 的返回结构逐字段一致。

**预期结果**：

- `prompt 总长` 在 4000 字符上下：因为 `get_anchor_text` 的 `target_length` 默认 4000（[olmocr/prompts/anchor.py:18](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/anchor.py#L18)），锚文本被截断到预算内。
- `图片 base64 长度` 通常在数十万到数百万字符之间（2048px 长边的 PNG 编码后不小），因此 `整条请求大小` 可能达到几百 KB 甚至数 MB——这正是 buildsilver 要按 99MB 切文件的原因之一。
- 若选了扫描型 PDF（如 `edgar_image.pdf`），锚文本里的文本行会很少、`[Image ...]` 行会占主导；数字原生 PDF 则相反。**待本地验证**（具体数值取决于所选 PDF）。

#### 4.1.5 小练习与答案

**练习 1**：为什么水库容量默认要放大到 `10 × num_sample_docs`，而不是恰好 `num_sample_docs`？

**参考答案**：采出的路径还要经过 `PdfFilter` 过滤（[L91-L93](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/buildsilver.py#L91-L93)）、渲染失败丢弃（[L103-L108](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/buildsilver.py#L103-L108)）、空文档淘汰等多道损耗。10 倍超额让「有产出的 PDF 数」大概率覆盖目标数，同时保持样本仍是均匀采样。

**练习 2**：`process_pdf` 的返回类型注解写的是 `Generator[dict, None, None]`，它实际返回什么？这提醒我们读码时要注意什么？

**参考答案**：实际返回 `list`——被过滤时 `return []`（[L93](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/buildsilver.py#L93)），正常时 `return result`（[L110](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/buildsilver.py#L110)）。类型注解与实现不符，读码时应以 `return` 语句为准，注解只能当线索不能当事实。

**练习 3**：两个不同 S3 目录下的 PDF 恰好同名（如 `a/report.pdf` 与 `b/report.pdf`），`process_pdf` 会怎么处理？有什么隐患？

**参考答案**：`fetch_s3_file` 把所有 S3 文件都下载到 `/tmp/{basename}`（[L85-L89](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/buildsilver.py#L85-L89)），只取文件名不保留目录。多进程并发时两个同名文件会互相覆盖 `/tmp/report.pdf`，导致其中一篇文档标注到了别人的页面上（`custom_id` 记的还是原路径，数据就静默配错了对）。这是批处理脚本里典型的「能跑但有边界条件」问题，读码时要能看出来。

### 4.2 最小模块二：silver 提示词——五条铁律与结构化输出契约

#### 4.2.1 概念说明

silver 数据的质量上限几乎完全由提示词决定：老师模型「怎么写」直接变成学生模型「学什么」。u2-l4 已经给出过提示词家族的全景图，本讲从**数据制造**的视角精读当前 buildsilver 实际调用的 `build_openai_silver_data_prompt`（v1），并梳理它与后续版本、与结构化输出 schema 的配合。

先回答本讲的核心问题之一——**提示词里为什么要位置坐标**？

- **锚文本长什么样**：`get_anchor_text(..., pdf_engine="pdfreport")` 走的是 [olmocr/prompts/anchor.py:46-47](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/anchor.py#L46-L47) 分支，最终由 `_linearize_pdf_report` 输出三样东西：页面尺寸行、图片包围盒行、带坐标的文本片段行：

  - [anchor.py:257](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/anchor.py#L257)：`Page dimensions: {宽}x{高}`（MediaBox，单位是 PDF 点，见 u2-l3）。
  - [anchor.py:271](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/anchor.py#L271)：`[Image {x0}x{y0} to {x1}x{y1}]`——告诉老师「这里有一张图/图表」。
  - [anchor.py:282](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/anchor.py#L282)：`[{x}x{y}]{文本}`——每个文本片段前面挂上它的坐标。坐标来自 pypdf 的文本矩阵（[anchor.py:137-139](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/anchor.py#L137-L139)），**原点在左下角、y 向上**——这正是提示词里要专门解释「origin [0x0] 在左下角」的原因。

- **坐标的三个作用**：
  1. **阅读顺序**：PDF 内部文本对象的存储顺序不等于阅读顺序，坐标给老师模型一个客观的排序依据（y 大的在页面上方）。
  2. **版面语义**：页眉页脚天然聚集在页面顶端/底端（体现为大 y 或小 y），参考文献与脚注在正文下方——「删除页眉页脚、保留脚注」这条指令如果没有坐标辅助，执行起来会困难得多。
  3. **防幻觉的交叉校验**：锚文本来自 PDF 的数字文本层，**标识符、数字、公式的拼写是精确的**。老师模型「看图」的同时能「对字」，显著降低把看不清的词编错的风险——这与「Do not hallucinate」铁律互为表里。

#### 4.2.2 核心流程

提示词模板是一个**填空结构**：固定指令 + `RAW_TEXT_START ... RAW_TEXT_END` 定界符包裹的动态锚文本。作答侧则是被 JSON Schema 强制的结构化输出。整体流程：

```text
render_pdf_to_base64png(2048px 图片)  ──┐
get_anchor_text(pdfreport 带坐标文本) ──┴─▶ build_openai_silver_data_prompt(base_text)
                                              │
                                              ▼
                              messages = [text(提示词), image(页面图)]
                                              │  + response_format = PageResponse JSON Schema
                                              ▼
                                     GPT-4o 输出（严格 JSON）
```

版本演进一览（均为真实源码函数）：

| 版本 | 函数 | 表格格式 | 数学格式 | 锚文本 | 关键增量 |
|---|---|---|---|---|---|
| v1 | `build_openai_silver_data_prompt`（[L7-L17](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/prompts.py#L7-L17)） | markdown | LaTeX | 有（坐标） | 当前 buildsilver 实际使用的版本 |
| v2 | `build_openai_silver_data_prompt_v2`（[L20-L32](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/prompts.py#L20-L32)） | HTML | LaTeX，规定 `\(` `\)` `\[` `\]` 定界 | 有（坐标） | 增加图表标注语法 |
| v2_simple | `build_openai_silver_data_prompt_v2_simple`（[L35-L47](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/prompts.py#L35-L47)） | HTML | 同上 | **无**，改传页面宽高 | 走向纯视觉 |
| v3_simple | `build_openai_silver_data_prompt_v3_simple`（[L50-L63](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/prompts.py#L50-L63)） | HTML（`<th>`/rowspan/colspan，禁 `<br>`、禁 Markdown 表格） | LaTeX，**禁用 Unicode 数学符号**（`∈` 等一律写 `\in`） | 无 | 约束最紧的收官版 |

#### 4.2.3 源码精读

**（1）v1 提示词逐句精读**。[olmocr/prompts/prompts.py:7-17](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/prompts.py#L7-L17)：

```python
def build_openai_silver_data_prompt(base_text: str) -> str:
    return (
        f"Below is the image of one page of a PDF document, as well as some raw textual content ... "
        f"Just return the plain text representation of this document as if you were reading it naturally.\n"
        f"Turn equations into a LaTeX representation, and tables into markdown format. Remove the headers and footers, but keep references and footnotes.\n"
        f"Read any natural handwriting.\n"
        f"This is likely one page out of several in the document, so be sure to preserve any sentences that come from the previous page, or continue onto the next page, exactly as they are.\n"
        f"If there is no text at all that you think you should read, you can output null.\n"
        f"Do not hallucinate.\n"
        f"RAW_TEXT_START\n{base_text}\nRAW_TEXT_END"
    )
```

五条铁律（对应本讲实践任务要求的清单）：

| # | 铁律 | 原文出处 | 为什么重要 |
|---|---|---|---|
| 1 | **数学**：公式一律转 LaTeX | [L11](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/prompts.py#L11) | 预训练语料里公式需要机器可解析的规范表示；后续 v3 甚至禁用 Unicode 数学符号，保证形式唯一 |
| 2 | **表格**：转 markdown（v1；v2 起改 HTML） | 同上 | 表格是结构信息，纯文本会丢行列关系；HTML 版本进一步能表达合并单元格 |
| 3 | **页眉页脚**：删除，但保留参考文献与脚注 | 同上 | 页眉页脚是「页面家具」，每页重复会污染预训练语料；脚注和文献是真实内容，必须保留——这条铁律正是 olmOCR「版面语义理解」卖点的来源 |
| 4 | **手写**：识别自然手写 | [L12](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/prompts.py#L12) | 传统 OCR 引擎几乎做不了手写；VLM 老师能做，学生跟着学会 |
| 5 | **幻觉**：禁止编造（Do not hallucinate） | [L15](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/prompts.py#L15) | OCR 场景最致命的失败模式是「把看不清的编成看似合理的」；训练数据里混入幻觉会直接教坏学生 |

**（2）保留跨页句子：为什么是「一字不差」**。[L13](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/prompts.py#L13) 要求把「来自上一页的半句」和「延续到下一页的半句」**原样保留**。这条看似奇怪的约束，用 u2-l8 的知识就能看透：`build_dolma_document` 把各页 `natural_text` **顺序无缝拼接**成一篇文档（`pdf_page_spans` 首尾相接覆盖全文）。如果老师模型出于「洁癖」把页尾的断句补全、或把页首的残句丢弃，拼接后的全文就会出现重复或缺失。所以学生必须学会：**单页上看起来不完整的句子，也要逐字复制**。

- 与之配套的是空页出口：`If there is no text at all ... you can output null`（[L14](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/prompts.py#L14)）——空页的 `natural_text` 为 null，对应 u2-l8 里「空白页也占一个 span」的处理。

**（3）`RAW_TEXT_START/END` 定界与反解**。锚文本被定界符包裹（[L16](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/prompts.py#L16)）；配套的 `extract_raw_text`（[L174-L184](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/prompts.py#L174-L184)）用正则把锚文本从既有提示词串里抠回来——提示词的构造与解析是可逆的，训练数据整理时能从旧提示词里回收锚文本。

**（4）结构化输出契约与「字段顺序」技巧**。`openai_response_format_schema`（[L95-L142](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/prompts.py#L95-L142)）把 u2-l4 讲过的 `PageResponse` 六字段原样翻译成 JSON Schema：`additionalProperties: False`、六字段全部 required、`strict: True`（[L130-L140](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/prompts.py#L130-L140)）——OpenAI 会用受限解码保证输出严格符合 schema。注意 schema 里的属性顺序（[L102-L128](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/prompts.py#L102-L128)）：`primary_language` → `is_rotation_valid` → `rotation_correction` → `is_table` → `is_diagram` → `natural_text`。结合 buildsilver 注释里的「schema 字段顺序＝模型作答顺序」，这是刻意安排：**先答五个简单的元数据判断（相当于热身/审题），再产出长的 `natural_text`**——一份被结构化输出伪装起来的 chain-of-thought。

**（5）老师与学生提示词的传承关系**。[L145-L153](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/prompts.py#L145-L153) 的 `build_finetuning_prompt` 注释写得明白：它是「从 silver 提示词简化而来、用于训练和运行微调模型」的基础提示词。也就是说：**给老师的提示词很啰嗦（五条铁律逐条叮嘱），给学生的是简化版（学生经过 SFT 已经内化了这些行为）**。到 olmOCR-2 时代更进一步，学生端提示词变成纯视觉的 `build_no_anchoring_v4_yaml_prompt`（[L164-L170](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/prompts.py#L164-L170)，u2-l4 精读过）——锚文本在数据制造期帮老师把活干好，老师产出的高质量文本才是留给学生的全部遗产。

#### 4.2.4 代码实践

**实践目标**：写出五条铁律清单（上表），并打印完整提示词逐句标注意图；再对比 v1 与 v3_simple 的差异，理解「约束逐版收紧」。

**操作步骤**：

```python
# prompt_inspect.py —— 示例代码：打印并对比 silver 提示词
from olmocr.prompts.prompts import (
    build_openai_silver_data_prompt,
    build_openai_silver_data_prompt_v3_simple,
    openai_response_format_schema,
)

# 模拟一段 pdfreport 风格的锚文本（真实场景由 get_anchor_text 生成）
fake_anchor = "Page dimensions: 612.0x792.0\n[72x720]Chapter 1\n[72x96]3\n"

v1 = build_openai_silver_data_prompt(fake_anchor)
v3 = build_openai_silver_data_prompt_v3_simple(page_width=612, page_height=792)

print("===== v1（buildsilver 当前使用）=====")
for i, line in enumerate(v1.split("\n"), 1):
    print(f"{i:02d}| {line}")
print("\n===== v3_simple（收官版）=====")
print(v3)
print("\n===== schema 字段顺序（决定模型作答顺序）=====")
print(list(openai_response_format_schema()["json_schema"]["schema"]["properties"].keys()))
```

**需要观察的现象**：v1 逐句输出后，每行对应 4.2.3 表格中的一条铁律或一个辅助约束；v3_simple 中表格规则细到 `<th>`、rowspan/colspan、禁 `<br>`、禁 Markdown 表格，数学规则细到枚举禁用的 Unicode 符号。

**预期结果**：schema 字段顺序打印为 `['primary_language', 'is_rotation_valid', 'rotation_correction', 'is_table', 'is_diagram', 'natural_text']`——元数据在前、正文在后。所有输出均为纯本地字符串操作，无网络请求。

#### 4.2.5 小练习与答案

**练习 1**：v1 要求表格转 markdown，v2 起改为 HTML 并不断加码。从表达能力角度，这次切换的直接动机是什么？

**参考答案**：markdown 表格无法表达**合并单元格**（rowspan/colspan）。v3_simple 明确要求 `use rowspan and colspans appropriately`（[L55](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/prompts.py#L55)），说明标注目标里大量真实表格带合并单元格；HTML 是能同时表达行列结构与合并语义的最简格式。顺带一提，bench 的 TableTest 也是按 HTML/Markdown 双格式解析汇入同一格子模型的（u5-l3），评测与训练格式互相对齐。

**练习 2**：为什么锚文本给老师模型时要带 `[x, y]` 坐标，而学生模型（olmOCR-2）干脆不要锚文本？

**参考答案**：老师（GPT-4o）是零样本使用，没有针对 PDF 版面微调过，坐标是帮它判断阅读顺序、识别页眉页脚、防幻觉的「拐杖」；学生（微调后的 7B VLM）在 SFT 中已经把「看图→版面语义→输出顺序」内化成了参数，拐杖反而成为推理负担和攻击面（锚文本错了会带偏输出），所以 olmOCR-2 走纯视觉路线。这也是 u4-l1 讲过的「anchor 的退场史」。

**练习 3**：`extract_raw_text` 在什么场景下有用？

**参考答案**：当你手里只有拼装好的完整提示词、却需要回收其中的锚文本时（例如整理历史训练数据、比对不同批次数据使用的锚文本、或把旧提示词迁移到新管线），它用 `RAW_TEXT_START ... RAW_TEXT_END` 正则做可逆拆解（[L174-L184](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/prompts.py#L174-L184)），没有定界符就抛 `ValueError`，是个防御性的小工具。

### 4.3 最小模块三：OpenAI batch 任务编排——提交、回取与结果落地

#### 4.3.1 概念说明

`runopenaibatch.py` 解决的是**两段式流程的工程化**：

- **提交段**：请求文件（buildsilver 的 `output_N.jsonl`）上传到 OpenAI → 创建 batch → 拿到 `batch_id`。
- **回取段**：轮询每个 batch 的状态 → 完成后下载结果文件 → **删除 OpenAI 侧的输入与输出文件**腾出配额。

难点有三个：其一，OpenAI 账户文件存储上限 100GB（[L16](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py#L16) 与文件头注释 [L1-L3](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py#L1-L3)），而请求文件动辄几十 GB，必须限流提交；其二，整个过程以天计，进程可能崩溃重启，**状态必须持久化**；其三，batch 可能失败/过期，要有终态收敛。

值得注意：这个脚本对 olmocr 包**零依赖**（import 清单只有 argparse/datetime/json/os/time/openai/tqdm，见 [L4-L11](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py#L4-L11)），可以单独拷走用于任何「批量文件 → OpenAI batch → 结果回收」的项目。

#### 4.3.2 核心流程

两段式加一个本地状态机：

```text
提交段（upload_and_start_batch）：
  output_N.jsonl ──client.files.create(purpose="batch")──▶ file_id
  file_id ──client.batches.create(endpoint=/v1/chat/completions, window=24h)──▶ batch_id

回取段（process_folder 主循环，按状态机驱动）：
  init       ──(在途总量 < max_gb)──▶ 上传+建批 ──▶ processing
  init       ──(空间不足)──▶ 原地等待（仅刷新 last_checked）
  processing ──retrieve──▶ completed ──▶ 下载结果到 {batch_id}.json
             │                        └─▶ 删除输入+输出两个文件（腾配额）
  processing ──retrieve──▶ failed/expired/cancelled ──▶ errored_out + 删除输入文件
  processing ──retrieve──→ in_progress 等中间态 ──▶ 原地等待
  终止条件：所有文件 ∈ {completed, errored_out}
```

#### 4.3.3 源码精读

**（1）提交段**：[olmocr/data/runopenaibatch.py:21-37](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py#L21-L37) `upload_and_start_batch`：先 `client.files.create(file=..., purpose="batch")` 上传（[L25](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py#L25)），再 `client.batches.create(input_file_id=..., endpoint="/v1/chat/completions", completion_window="24h", ...)` 建批（[L31-L33](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py#L31-L33)），返回 `batch_id`。注意 `metadata` 里写了 `"pdf gold/silver data"`——批次描述用于人工辨认。

**（2）回取段**：[olmocr/data/runopenaibatch.py:40-63](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py#L40-L63) `download_batch_result`：`batches.retrieve` 查状态（[L42](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py#L42)）；未完成或没有 `output_file_id` 都返回失败标记（[L44-L50](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py#L44-L50)）；完成则 `client.files.content(output_file_id)` 拉回整个结果文件，存为 `{batch_id}.json`（[L54-L57](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py#L54-L57)）。

**（3）状态机与原子持久化**。状态清单在 [olmocr/data/runopenaibatch.py:66-67](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py#L66-L67)：`init / processing / completed / errored_out / could_not_upload`，其中前四种是主循环真正会流转的。全部状态存在请求目录下一个名为 `SENDSILVER_DATA` 的文件里（[L17](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py#L17)；无扩展名，恰好不会被当作工作项）：

- `get_state`（[L85-L112](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py#L85-L112)）：状态文件不存在或损坏时，扫描目录下所有 `.jsonl` 文件重建状态（每个文件初始为 `init`，记录大小与检查时间）。
- `update_state`（[L115-L134](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py#L115-L134)）：读-改-写三步走，但写入是**先写临时文件、`fsync` 落盘、再 `os.replace` 原子改名**（[L122-L132](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py#L122-L132)）。这与 u2-l8 的 worker 落盘、u3-l1 的队列索引写是同一个仓库级习惯：**怕进程在半路死掉，宁可多写一个临时文件**。

**（4）配额管理三板斧**：

- `get_total_space_usage`（[L137-L138](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py#L137-L138)）：遍历账户里**所有**文件求总量——配额是账户级的，不只算本任务。
- `get_estimated_space_usage`（[L141-L143](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py#L141-L143)）：只累加状态为 `processing` 的请求文件大小，即「在途占用」。
- 启动时要求空闲空间 ≥ 2 × `max_gb`（[L173-L178](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py#L173-L178)）：一份留给上传、一份留给结果（结果文件和输入同量级）。

**（5）主循环 `process_folder`**：[olmocr/data/runopenaibatch.py:168-238](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py#L168-L238)。每轮用 `get_next_work_item` 取**最久未检查**（按 `last_checked` 升序，[L146-L151](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py#L146-L151)）的文件，天然形成轮转；若一整轮耗时不足 1 秒就 `sleep(0.2)` 做节流（[L188-L189](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py#L188-L189)）。分支逻辑：

- `init` 且在途 < `max_gb`：提交（[L191-L198](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py#L191-L198)），提交异常就留在 `init` 下轮重试；空间不够就只刷新时间戳等别的批次完成（[L199-L202](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py#L199-L202)）。
- `processing` 且远端 `completed`：下载结果，成功记 `completed`、失败记 `errored_out`（[L203-L212](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py#L203-L212)），然后**无论成败都删除 OpenAI 侧的输入与输出文件**（[L214-L224](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py#L214-L224)，best-effort，失败只打印）。
- `processing` 且远端 `failed/expired/cancelled`：记 `errored_out` 并删除输入文件（[L225-L231](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py#L225-L231)）。
- 其余中间态：刷新时间戳，下轮再看（[L232-L234](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py#L232-L234)）。

CLI 侧（[L241-L258](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py#L241-L258)）：`--max_gb` 默认 25，位置参数是请求目录；`--clear_all_files` 是一个需要交互确认的「清空账户全部文件」急救开关。另注意 [L14](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py#L14) 在**模块级**就构造 OpenAI client，所以 `OPENAI_API_KEY` 环境变量必须在 import 前就位；且 `openai` 包只在 `bench` extra 里（[pyproject.toml:92-105](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/pyproject.toml#L92-L105)，`openai` 在 [L98](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/pyproject.toml#L98)），要用它需 `pip install olmocr[bench]` 或单独装 `openai`。

**（6）结果落地：从 batch JSON 到 SFT 训练对**。回收脚本 [olmocr/data/process_openai_batch_results.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/process_openai_batch_results.py) 完成最后一步：

- `parse_batch_response`（[L20-L50](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/process_openai_batch_results.py#L20-L50)）：逐行读结果文件，校验 `response.status_code == 200` 后取出 `choices[0].message.content`（一个 JSON **字符串**），二次 `json.loads` 成六字段字典，连同 `custom_id` 返回。
- `format_frontmatter_markdown`（[L53-L84](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/process_openai_batch_results.py#L53-L84)）：把六字段重新组装成 **YAML front matter + 正文** 的 markdown——注意 `natural_text` 不进 front matter，直接做正文（[L80-L83](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/process_openai_batch_results.py#L80-L83)）。布尔值写作 `True/False`（Python `str(bool)`），`FrontMatterParser` 的字符串强转能兜住（u2-l5 讲过 int/bool 强转，[olmocr/train/front_matter.py:77-80](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/front_matter.py#L77-L80)）。
- `process_single_result`（[L87-L138](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/process_openai_batch_results.py#L87-L138)）：用 `custom_id` 反查原始 PDF（`custom_id` 即 `f"{pdf路径}-{page}"`，见 4.1.3），把 PDF 复制到输出目录、同名写 `{custom_id}.md`——**md 与 pdf 并排、同名异后缀**，这正是 u6-l1 `BaseMarkdownPDFDataset` 扫描的配对形态。找不到文件时还有一次正则兜底（[L110-L113](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/process_openai_batch_results.py#L110-L113)），适配「每页一个单页 PDF、命名带 `-页码`」的数据集习惯。

至此闭环合龙：**GPT-4o 的严格 JSON → 离线一次性转成 front matter markdown → md+pdf 训练对 → SFT**。学生在训练中看到的是「页面图 → front matter + 正文」，于是学会了直接产出 front matter 格式（u2-l4 讲的「微调即格式」机制）——老师用 JSON Schema 保证格式，学生用 SFT 内化格式，两者之间只隔一次离线转换。

#### 4.3.4 代码实践

**实践目标**：不发起任何网络请求，在本地驱动 `runopenaibatch` 的状态机，验证状态文件的持久化与原子写。

**操作步骤**：

1. 准备：`pip install openai tqdm`（或 `pip install olmocr[bench]`）。`openai` SDK 要求 import 时就有 key，离线实验设个假值即可：

```bash
export OPENAI_API_KEY=sk-dummy-key-for-offline-test
```

2. 建一个实验目录，放两个假请求文件：

```bash
mkdir -p silver_state_lab
echo '{"custom_id": "doc-1"}' > silver_state_lab/output_0.jsonl
echo '{"custom_id": "doc-2"}' > silver_state_lab/output_1.jsonl
```

3. 运行（**示例代码**）：

```python
# state_machine_lab.py —— 示例代码：离线驱动 runopenaibatch 状态机
import json
from olmocr.data.runopenaibatch import (
    get_state, update_state, get_next_work_item,
    get_estimated_space_usage, FINISHED_STATES,
)

folder = "silver_state_lab"

# 第一次调用：没有状态文件 → 扫描 .jsonl 自动建档，全部 init
state = get_state(folder)
print("初始状态:", {k: v["state"] for k, v in state.items()})
print("在途空间占用:", get_estimated_space_usage(folder), "字节（应为 0，尚无 processing）")

# 模拟 output_0 提交成功
update_state(folder, "output_0.jsonl", state="processing", batch_id="batch_abc123")

# 下一个工作项应是 output_1（最久未检查）
item = get_next_work_item(folder)
print("下一个工作项:", item["filename"], "状态:", item["state"])

# 模拟 output_0 完成
update_state(folder, "output_0.jsonl", state="completed")
print("全部完成?", all(s["state"] in FINISHED_STATES for s in get_state(folder).values()))
```

4. 打开 `silver_state_lab/SENDSILVER_DATA` 看看状态文件长什么样。

**需要观察的现象**：第一次 `get_state` 后目录里出现 `SENDSILVER_DATA`；`get_next_work_item` 返回的是 `output_1.jsonl`（因为 `output_0` 刚被 update 过、`last_checked` 更新）；`update_state` 执行期间目录会短暂出现 `.tmp` 文件后消失（原子改名）。

**预期结果**：输出依次为 `{'output_0.jsonl': 'init', 'output_1.jsonl': 'init'}`、`0`、`output_1.jsonl init`、`False`（output_1 仍是 init，未进 FINISHED_STATES）。全程无网络调用。假 key 仅供构造 client；若你的 openai SDK 版本对 import 行为不同导致报错，请以实际报错为准（**待本地验证**）。

#### 4.3.5 小练习与答案

**练习 1**：如果 `SENDSILVER_DATA` 状态文件因磁盘故障变成非法 JSON，会发生什么？后果有多严重？

**参考答案**：`get_state` 会捕获 `JSONDecodeError` 并按 `.jsonl` 清单**从零重建**状态（[L91-L107](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py#L91-L107)），所有文件回到 `init`。已提交批次的 `batch_id` 全部丢失：这些批次成了「孤儿」——钱已经花了，结果没人回收；且重新提交会重复花钱。这正是 `update_state` 要做临时文件 + fsync + 原子改名（[L122-L132](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py#L122-L132)）的原因：状态文件损坏的概率必须压到最低。

**练习 2**：`ALL_STATES` 里的 `could_not_upload` 在状态机中会到达吗？

**参考答案**：不会。全仓库只有 [L66](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py#L66) 的清单里出现它；所有 `update_state` 调用只写了 `init`（[L198](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py#L198)）、`processing`（[L195](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py#L195)）、`completed`、`errored_out`（[L210-L212](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py#L210-L212)、[L226](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/runopenaibatch.py#L226)）。它是一个「列表里有、状态机里没有」的死状态——读码时要能识别这种遗留。

**练习 3**：batch 请求行与结果行靠什么配对？为什么这个字段同时承担了「找到原 PDF」的职责？

**参考答案**：靠 `custom_id`。buildsilver 生成它时就是 `f"{pretty_pdf_path}-{page}"`（[buildsilver.py:41](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/buildsilver.py#L41)），OpenAI 原样把它写回结果行，`parse_batch_response` 取出（[L34](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/process_openai_batch_results.py#L34)），回收端再由它反推出 PDF 路径与页码（[L103](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/process_openai_batch_results.py#L103)）。一物三用：请求去重键、结果配对键、原文定位键——这是无状态批处理系统里典型的「把元数据缝进 ID」设计。

## 5. 综合实践

**任务**：把三个脚本串成一个**本地零成本闭环**——生成真实请求行、伪造对应的 batch 结果行、用仓库的真实回收函数把它变成训练 md，最后验证它能被 `FrontMatterParser` 解析回 `PageResponse`。做完你就亲手走完了「GPT-4o JSON → SFT 训练样本」的全过程，中间只有一步（真的调用 GPT-4o）是模拟的。

**操作步骤**：

1. 先完成 4.1.4 的实践，确认 `one_silver_request.jsonl` 已生成。
2. 新建 `mini_silver_loop.py`（**示例代码**）：

```python
# mini_silver_loop.py —— 示例代码：silver 数据全链路本地演练
import json

from olmocr.data.process_openai_batch_results import (
    format_frontmatter_markdown, parse_batch_response,
)
from olmocr.prompts import PageResponse
from olmocr.train.front_matter import FrontMatterParser

custom_id = "tests/gnarly_pdfs/edgar-1"  # 与 4.1.4 请求里的 custom_id 对应

# ── 第 1 步：伪造 GPT-4o 的回答（真实流程里它由 Batch API 返回）──
fake_answer = {
    "primary_language": "en",
    "is_rotation_valid": True,
    "rotation_correction": 0,
    "is_table": False,
    "is_diagram": False,
    "natural_text": "UNITED STATES SECURITIES AND EXCHANGE COMMISSION "
                    "(这是本页正文，实际应由 GPT-4o 看图写出)",
}
# 结果行的外层结构必须与 parse_batch_response 的字段约定一致；
# content 必须是 JSON 字符串——回收函数会对它再做一次 json.loads
response_line = json.dumps({
    "custom_id": custom_id,
    "response": {
        "status_code": 200,
        "body": {"choices": [{"message": {"content": json.dumps(fake_answer)}}]},
    },
})

# ── 第 2 步：用仓库的真实回收函数解析 + 格式化 ──
parsed = parse_batch_response(response_line)
assert parsed is not None, "解析失败：检查 status_code 与 content 结构"
md = format_frontmatter_markdown(parsed["content"])
print("===== 回收得到的训练 md =====")
print(md)

# ── 第 3 步：格式闭环验证——这份 md 必须能被训练端解析回 PageResponse ──
parser = FrontMatterParser(front_matter_class=PageResponse)
sample = parser({"markdown_content": md})
page_data = sample["page_data"]
print("解析产物:", type(page_data).__name__, page_data)
assert isinstance(page_data, PageResponse)
assert page_data.primary_language == "en"
assert page_data.natural_text.startswith("UNITED STATES")
print("闭环验证通过：JSON → 训练 md → PageResponse")
```

3. 运行 `python mini_silver_loop.py`。

**需要观察的现象**：

- 第 2 步打印的 md 由 `---` 包住的五行 front matter（`primary_language` / `is_rotation_valid` / `rotation_correction` / `is_table` / `is_diagram`）加正文组成——和 u6-l1 里 `tests/sample_dataset` 的训练 md 同构。
- 第 3 步解析出的 `PageResponse` 各字段与 `fake_answer` 一致，`natural_text` 来自正文而非 front matter。

**预期结果**：脚本以「闭环验证通过」结束。如果失败，最常见原因是结果行的 JSON 结构与 `parse_batch_response` 的预期不符（status_code 缺失、content 不是字符串）。全程零网络请求、零 API 费用。

**延伸思考**（可选）：把 `is_rotation_valid` 改成 `False`、`rotation_correction` 改成 `90`，重跑一遍——你会得到一份「页面旋转」的训练样本；结合 u2-l6 的旋转纠错流程，理解 silver 数据如何同时教会学生「识别并报告旋转」这件事。

## 6. 本讲小结

- **silver 数据**是 GPT-4o 老师模型批量产出的转写标注：贵模型只用一次、离线半价，产出的（页面，高质量文本）对是 7B 学生模型 SFT 的监督信号——这既是内容蒸馏，也是格式蒸馏（front matter 契约）。
- **`buildsilver.py`** 只造请求不调 API：水库采样（10 倍超额）保证从海量路径均匀取文档，`PdfFilter` 拦垃圾，`sample_pdf_pages` 每篇至多采 15 页，`build_page_query` 把「2048px 页面图 + pdfreport 带坐标锚文本」拼成 Batch API 请求行，99MB 滚动切分成 `output_N.jsonl`。
- **silver 提示词的五条铁律**：公式转 LaTeX、表格转结构化格式（v1 markdown、v2 起为 HTML）、删页眉页脚但保留参考文献与脚注、识别手写、禁止幻觉；位置坐标帮老师判断阅读顺序与版面语义，**跨页句子一字不差**的约束是为了 Dolma 拼接（u2-l8）不破句。
- **结构化输出是第二道质量闸**：`strict` JSON Schema 把输出钉成 `PageResponse`，而 schema 的字段顺序（元数据在前、正文在后）是一次免费的 chain-of-thought。
- **`runopenaibatch.py`** 用一个四状态本地状态机（`SENDSILVER_DATA`，原子写）编排提交/回取两段式流程，限制在途用量、用完即删文件以腾出 100GB 配额，进程可随时崩溃重启。
- **`process_openai_batch_results.py`** 以 `custom_id` 为连接键，把结果 JSON 转成 front matter markdown、与原 PDF 并排落成 md+pdf 训练对——`BaseMarkdownPDFDataset`（u6-l1）的输入，至此闭环合龙。

## 7. 下一步学习建议

1. **下一讲 u7-l2（HTML 模板挖掘与合成数据）**：看 olmOCR-2 时代如何用 Claude 填充真实网页模板、加旋转/噪声增强、并用与 bench 相同的单元测试自动质检——它与本讲的 GPT-4o silver 流水线是新旧两代「数据工厂」，对照着读最能看清取舍（花钱买质量 vs 程序化造数据）。
2. **回看训练侧**：带着本讲的产物形态（md+pdf 对）重读 u6-l1 的 `BaseMarkdownPDFDataset` 与 u6-l2 的 `train.py`，确认「数据格式 → dataloader → 训练目标」每一环都能对上。
3. **读 bench 侧脚本**：`olmocr/bench/miners/` 下一批 `mine_*_gpt.py` 与本讲流水线高度同构（也是 GPT-4o 批量造数据），可作为本讲方法的第二个实例自测。
4. **动手项目建议**：仿照 `runopenaibatch.py` 的状态机 + 原子写，为任何外部批量任务（哪怕不是 LLM）写一个可断点续跑的提交/回取调度器——这是本讲最值得带走的通用工程模式。
