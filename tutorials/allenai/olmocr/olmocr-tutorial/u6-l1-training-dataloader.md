# u6-l1 训练数据加载：BaseMarkdownPDFDataset 与 pipeline steps

## 1. 本讲目标

学完本讲，你应该能够：

1. 描述 `BaseMarkdownPDFDataset` 如何扫描一个「markdown + PDF 同名成对」的目录树：`validate_pdf_pair` 的三重校验（能加载、恰好一页、文本层可解析），以及为什么用 `ProcessPoolExecutor` 并行、为什么要对结果排序。
2. 说出 `PipelineStep` 协议的形状（`__call__(sample) -> Optional[Sample]`），并把 dataloader.py 里二十来个步骤按「读取 → 渲染 → 清洗/过滤 → 增强 → 提示词 → 输出格式 → 消息组装 → tokenize」分类，理解一条真实训练配置里步骤的组装顺序及其数据依赖。
3. 逐步跟踪 `Tokenizer` step：chat template 如何把「图片 + 指令」变成 `input_ids`，图像 patch token 如何与 `pixel_values` / `image_grid_thw` 对齐，`labels` 里哪些位置被置成 -100、为什么。
4. 对照代码指出 `FrontMatterParser`（u2-l5 精读过的老朋友）在训练管线里被调用的确切位置。

本讲是单元 6（模型训练）的第一讲。前面五个单元我们一直在看 olmOCR「怎么用」：推理流水线把 PDF 页渲染成图片、喂给 VLM、解析输出。从本讲开始视角反转——**训练端的 dataloader 与推理端是同一套世界观**：同样的 `render_pdf_to_base64png`（u2-l3）、同样的提示词（u2-l4）、同样的 `FrontMatterParser` 与 `PageResponse` 契约（u2-l5），只是方向变了：磁盘上的 markdown 是「老师给的答案」，我们要把它变成模型可以计算 loss 的张量。

## 2. 前置知识

- **torch 的 `Dataset` 协议**：PyTorch 数据集只需实现 `__len__`（数据集多大）和 `__getitem__`（按下标取一个样本）两个方法，`DataLoader` 就能消费它。本讲的 `BaseMarkdownPDFDataset` 直接继承 `torch.utils.data.Dataset`（`class BaseMarkdownPDFDataset(Dataset)`，[olmocr/train/dataloader.py:94-95](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/dataloader.py#L94-L95)）。
- **SFT（监督微调）的样本形态**：一条样本 = 一段输入 + 一段目标文本。训练时 loss **只算目标部分**：输入部分的 label 被置成 -100，这是 PyTorch `CrossEntropyLoss` 的默认 `ignore_index`，意为「这个位置的预测错误不要惩罚」。
- **VLM 的图像 token**：视觉语言模型不直接「吃」图片。处理器把图片切成 patch 网格，每个 patch 对应词表里的一个专用 image token，这些 token 像 ordinary token 一样排进 `input_ids`；图片本身的像素经预处理后放在另一个张量 `pixel_values` 里。模型内部由视觉编码器把 `pixel_values` 编出的向量「焊接」到对应 image token 的位置上。
- **chat template**：Qwen 系模型用 `<|im_start|>role\n...<|im_end|>` 的消息格式，`apply_chat_template` 把结构化消息渲染成这个字符串；`add_generation_prompt=True` 表示在末尾补上 `<|im_start|>assistant\n`，即「轮到助手说话了」的引子，目标文本正是从这里接续。
- **多进程与 pickle**：`ProcessPoolExecutor` 把提交的函数与参数 pickle 后传给子进程执行，所以被提交的必须是**模块级函数**——绑定方法会连宿主对象一起序列化。
- **承接 u2-l3 / u2-l4 / u2-l5**：`render_pdf_to_base64png(pdf, page_num, target_longest_image_dim)` 把单页渲染成 base64 PNG；`PageResponse` 是六字段的 frozen dataclass 输出契约；`FrontMatterParser` 把「front matter + 正文」字符串解析成 `PageResponse`。
- **环境提醒**：dataloader.py 顶层就 `import torch / numpy / PIL / pypdf / tqdm`（[olmocr/train/dataloader.py:22-27](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/dataloader.py#L22-L27)），这些不在 `pip install olmocr` 的核心依赖里（torch 在 `gpu` extra，见 [pyproject.toml:52-57](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/pyproject.toml#L52-L57)）。本讲实践需要 `pip install olmocr[gpu]`（或手动 `pip install torch numpy tqdm pyyaml`）加上 poppler（`PDFRenderer` 要调 pdftoppm）。好消息：**本讲所有实践都不需要 GPU，也不需要下载 30GB 模型权重**。

## 3. 本讲源码地图

| 文件 | 在本讲中的角色 |
|---|---|
| [olmocr/train/dataloader.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/dataloader.py) | **主角**，约 1790 行：`validate_pdf_pair`、`BaseMarkdownPDFDataset`、全部 `PipelineStep` 实现类，以及一个很实用的 `__main__` 自检 CLI。 |
| [olmocr/train/front_matter.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/front_matter.py) | u2-l5 已整篇精读；本讲只看它作为 pipeline step 的接入点（`__call__`）和 `Sample` 类型别名。 |
| [olmocr/train/train.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py) | 消费方：`QwenDataCollator` 如何把样本凑成 batch、如何丢弃被过滤的 None；本讲埋点，u6-l2 展开。 |
| [olmocr/train/config.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/config.py) | `get_pipeline_steps`：按名字把 YAML 配置实例化成步骤对象，是「组装顺序」的权威来源之一（配置系统全貌留到 u6-l4）。 |
| [olmocr/train/configs/v0.5.0/qwen25_vl_olmocrv5_sample_dataset.yaml](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/configs/v0.5.0/qwen25_vl_olmocrv5_sample_dataset.yaml) | 官方样例训练配置，**恰好指向 `tests/sample_dataset`**，是「真实训练管线长什么样」的最佳实物证据。 |
| [tests/test_dataloader.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_dataloader.py) | 五组单测，覆盖文本清洗类 step 的全部边界行为，可直接跑、无需 GPU。 |
| [tests/sample_dataset/](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/sample_dataset) | 三对样例：`empty_document/blanktext`（正文为空）、`simple_document/edgar`（普通英文页）、`synth_table/untable`（HTML 大表格）。 |
| [olmocr/data/renderpdf.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/renderpdf.py) | `PDFRenderer` step 的底层（u2-l3 精读）。 |
| [olmocr/prompts/anchor.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/anchor.py) | 校验阶段的 pdfreport 引擎探针与 `StaticLengthDocumentAnchoring` step 的实现。 |

## 4. 核心概念与源码讲解

### 4.1 BaseMarkdownPDFDataset：md/pdf 配对校验与多进程扫描

#### 4.1.1 概念说明

SFT 需要大量「（页面图片， 目标文本）」样本。olmOCR 把训练数据在磁盘上组织成这样一棵目录树：

```text
root_dir/
├── empty_document/
│   ├── blanktext.md      # 目标文本：front matter + 正文（这篇正文为空）
│   └── blanktext.pdf     # 渲染源：恰好一页的 PDF
├── simple_document/
│   ├── edgar.md
│   └── edgar.pdf
└── synth_table/
    ├── untable.md        # 内含 HTML <table> 大表格
    └── untable.pdf
```

约定有两条：**同名配对**（`foo.md` 找 `foo.pdf`）与**单页 PDF**——一个样本就是一页，整篇多页文档在上游（GPT-4o silver 数据管线 u7-l1、合成数据 u7-l2）就已切好页。这些 markdown 就是 u2-l5 讲过的格式：顶部 YAML front matter（`primary_language`、`is_rotation_valid` 等五参数）+ 正文。

`BaseMarkdownPDFDataset` 的职责因此分两层：

- **急切层（`__init__` 时）**：扫全盘、验配对，产出一个只含两个路径键的样本清单——此时还没碰任何图片和文本内容。
- **懒层（`__getitem__` 时）**：每次按下标取样本，才临时读 md、渲染 PDF、跑完一整条 pipeline steps，现场把两个路径变成一个张量包。

为什么这样分？扫描便宜且需要一次性确定数据集大小；而渲染 + tokenize 又贵又依赖配置好的 steps，放到取数时才做，还能让带随机性的步骤（数据增强）每次取出不同的变体。

#### 4.1.2 核心流程

```text
__init__ 阶段（扫描与校验）
────────────────────────────────────────────
root_dir.rglob("*.md")                 递归收集全部 markdown
        │  每个 md 一个任务
        ▼
ProcessPoolExecutor(max_workers=8)     8 进程并行校验
        │  每个任务跑 validate_pdf_pair：
        │    ① 同名 .pdf 存在（或是指向它的符号链接，先 resolve）
        │    ② PdfReader 能加载，且页数 == 1
        │    ③ pdfreport 引擎能从该页抽出文本报告（结构健康探针）
        ▼
按 markdown_path 排序                  保证跨运行顺序确定
        │
        ▼
self.samples = [{"markdown_path", "pdf_path"}, ...]
（坏 PDF 记入 invalid_pdfs，只打前 5 条警告日志）


__getitem__ 阶段（逐样本变换）
────────────────────────────────────────────
sample = self.samples[idx].copy()      从最小字典出发
for step in self.pipeline_steps:       依次应用每个 step
    sample = step(sample)
    if sample is None:                 任一 step 返回 None
        return None                    → 本样本被过滤，交给下游 collator 丢弃
return sample
```

#### 4.1.3 源码精读

**校验函数**——先看签名与返回约定：

[olmocr/train/dataloader.py:42-56](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/dataloader.py#L42-L56) 定义了模块级函数 `validate_pdf_pair(md_path)`，返回 `(valid_sample, invalid_pdf_info)` 二元组：配对成功时第一个元素是 `{"markdown_path", "pdf_path"}` 字典；PDF 存在但有毛病时第二个元素是 `(pdf路径, 原因)`。这段代码用 `with_suffix(".pdf")` 找同名 PDF，并特意支持符号链接——真实数据集里常用 symlink 把同一份 PDF 挂进多个数据子集。

**三重校验的主体**：

[olmocr/train/dataloader.py:63-79](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/dataloader.py#L63-L79) 依次做三件事：`PdfReader` 加载（坏文件在此抛异常，被 `except` 收编成 `(pdf_path, "Failed to load: ...")`）；页数必须恰好为 1（`num_pages != 1` → `"Expected 1 page, found N"`）；最后调 `get_anchor_text(pdf, page=1, pdf_engine="pdfreport", target_length=100)` 做一次冒烟测试。第三个检查值得多说一句：pdfreport 引擎（[olmocr/prompts/anchor.py:46-47](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/anchor.py#L46-L47)）用 pypdf 的 visitor 遍历文本与图片对象（[olmocr/prompts/anchor.py:130-160](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/anchor.py#L130-L160)），它既是老式带锚提示词时代的前置排雷，客观上也充当「这份 PDF 的结构层能被 pypdf 解析」的健康检查。注意它**不需要 poppler**，纯 Python 即可跑通。

一个诚实的细节：若 md 压根没有同名 PDF，函数走到 [olmocr/train/dataloader.py:81](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/dataloader.py#L81) 返回 `(None, None)`——**既不算有效也不进 invalid 列表，静默忽略**。只有「PDF 存在但坏了」才被报告。

**并行扫描与确定性排序**：

[olmocr/train/dataloader.py:111-122](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/dataloader.py#L111-L122) 递归 `rglob("*.md")` 后，用 `ProcessPoolExecutor(max_workers=8)` 把每个 md 路径提交给 `validate_pdf_pair`。`validate_pdf_pair` 之所以必须写成模块级函数，正是 pickle 的要求——顺带一提，`__main__` 块里的 `--save-filtered` 功能为了并行处理每个样本，不得不手工 `BaseMarkdownPDFDataset.__new__` 出一个假 dataset（[olmocr/train/dataloader.py:1480-1484](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/dataloader.py#L1480-L1484)，注释原话是 "dataset objects can't be pickled"），因为完整的 dataset 对象（含 processor）不可 pickle。

[olmocr/train/dataloader.py:126-144](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/dataloader.py#L126-L144) 用 `as_completed` 收结果（配 tqdm 进度条），**收完后立刻按 `markdown_path` 排序**——`as_completed` 的完成顺序是随机的，不排序的话数据集顺序每次运行都不同，训练就不可复现了。

**`__getitem__` 的流水线协议**：

[olmocr/train/dataloader.py:158-179](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/dataloader.py#L158-L179) 先 `self.samples[idx].copy()`（不污染清单），然后按列表顺序应用每个 step；任何一个 step 返回 `None` 就整条短路返回 `None`。注意这里**没有 try/except**——step 内部的异常会直接冒泡，这是刻意取向：校验阶段已经把结构性坏数据挡在门外，step 抛异常意味着配置错了（比如步骤顺序不对），应该在第一时间炸给你看。

#### 4.1.4 代码实践

**实践目标**：亲眼观察「急切扫描层」的行为——不改任何源码，只跑扫描。

**操作步骤**：

1. 进入仓库根目录，确认环境里有 torch / numpy / tqdm / pyyaml（见第 2 节的环境提醒）。
2. 新建脚本 `scan_dataset.py`（放在仓库外的任意目录均可）：

```python
# 示例代码：观察 BaseMarkdownPDFDataset 的扫描与校验阶段
import logging

logging.basicConfig(level=logging.INFO, format="%(levelname)s %(name)s: %(message)s")

from olmocr.train.dataloader import BaseMarkdownPDFDataset

ds = BaseMarkdownPDFDataset("tests/sample_dataset")

print("有效样本数:", len(ds))
for i, s in enumerate(ds.samples):
    print(i, s["markdown_path"], "->", s["pdf_path"])
```

3. 运行 `python scan_dataset.py`。

**需要观察的现象**：

- 日志依次出现 `Scanning for markdown files...`、`Validating 3 markdown-PDF pairs using ProcessPoolExecutor...`、一个 `Validating PDFs` 进度条、`Found 3 valid markdown-PDF pairs`。
- 打印出的三个样本**按 md 路径字母序**排列：`empty_document/blanktext.md` → `simple_document/edgar.md` → `synth_table/untable.md`。
- `tests/sample_dataset/urls.jsonl` 不是 markdown，被 `rglob("*.md")` 无视。
- 此刻 `ds.samples` 里**只有路径**，还没有任何文本、图片或张量——验证「急切层只管配对」。

**预期结果**：三对 md/pdf 全部通过校验（三个 PDF 的页树 `/Count` 均为 1，单页），输出 `有效样本数: 3` 与三条路径映射。如果你想看校验失败长什么样，可以临时在 `tests/sample_dataset` 之外自建一个目录，放一个 md 配一个两页 PDF——日志会警告 `Expected 1 page, found 2`。若你的环境缺依赖导致 import 失败，按报错补装即可；具体日志排版细节（如 tqdm 样式）因终端而异，属「待本地验证」的正常范畴。

#### 4.1.5 小练习与答案

**练习 1**：为什么 `validate_pdf_pair` 必须是模块级函数，而不能写成 `BaseMarkdownPDFDataset` 的方法？

**答案**：`ProcessPoolExecutor` 通过 pickle 把「函数 + 参数」传给子进程。绑定方法会连宿主对象（整个 dataset，包括可能持有 processor 的 `pipeline_steps`）一起序列化，既慢又可能直接失败；模块级函数只序列化一个路径参数。代码里 `--save-filtered` 那段手工 `__new__` 假 dataset 的别扭写法（dataloader.py:1478-1482）就是同一约束的又一处体现。

**练习 2**：目录里有一个 `orphan.md`，同名 `orphan.pdf` 不存在。扫描结果是什么？它会被报告为 invalid 吗？

**答案**：`validate_pdf_pair` 走到第 81 行返回 `(None, None)`——它既不进 `self.samples`，也不进 `invalid_pdfs`，完全静默。invalid 列表只收「PDF 存在但加载失败/页数不对/文本探针失败」的情况。想找出孤儿 md，得自己另写扫描。

**练习 3**：既然 `as_completed` 返回顺序随机，为什么最终数据集顺序仍是确定的？

**答案**：第 144 行在收集完后按 `x["markdown_path"]` 对 `self.samples` 显式排序。`rglob` 的遍历顺序也依赖文件系统实现，所以这行排序是训练可复现性的直接保障。

### 4.2 pipeline steps 组合：从一对文件到一个训练样本

#### 4.2.1 概念说明

扫描层给出的样本只有两个路径键。真正把它变成训练样本的，是一串**可组合的 pipeline steps**。协议极简：

[olmocr/train/dataloader.py:84-91](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/dataloader.py#L84-L91) 定义了抽象基类 `PipelineStep`：一个 frozen dataclass，唯一的抽象方法 `__call__(sample) -> Optional[Sample]`。`Sample` 是 `Dict[str, Any]` 的别名（[olmocr/train/front_matter.py:15-16](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/front_matter.py#L15-L16)）。返回 `None` 的语义统一为「把这个样本过滤掉」。

这实际上是一个**黑板模式**（blackboard）：样本字典是流水线上的工件，每个 step 读前人写的键、写自己的键。步骤顺序因此不是风格问题，而是**数据依赖**问题——`FinetuningPrompt` 读 `anchor_text`，所以必须排在 `StaticLengthDocumentAnchoring` 之后；`Tokenizer` 读 `user_messages` 和 `response`，所以必须是最后一步。

把 dataloader.py 里全部 step 按职能分类：

| 类别 | Step（行号） | 写入的键 | 一句话职责 |
|---|---|---|---|
| 读取解析 | `FrontMatterParser`（front_matter.py） | `markdown_content`、`page_data` | md → `PageResponse`（u2-l5 精读） |
| 渲染 | `PDFRenderer`（185-201） | `image` | PDF 单页 → PIL 图（u2-l3 的 `render_pdf_to_base64png`） |
| 锚文本 | `StaticLengthDocumentAnchoring`（204-213） | `anchor_text` | pdfreport 引擎抽带坐标文本，喂给老式带锚提示词 |
| 提示词 | `FinetuningPrompt`（216-222）/ `NewYamlFinetuningPromptWithAnchoring`（225-236）/ `NewYamlFinetuningPromptWithNoAnchoring`（239-245） | `instruction_prompt` | 三代提示词：带锚、带锚新格式、无锚（与推理同源） |
| 文本清洗 | `LatexBracketNormalizer`（292-331）、`ReformatLatexBoldItalic`（832-931） | 改写 `page_data` | `$$..$$`→`\[..\]`、`$..$`→`\(..\)`；`\textbf{}`→`**`、`\textit{}`→`*` |
| 过滤 | `FilterOutRotatedDocuments`（395-415）、`DatasetTextRuleFilter`（418-829） | 返回 None | 旋转样本整条丢弃；markdown 表格/坏 HTML 表格/渲染不了的公式等一律丢弃 |
| 表格增强 | `TableTransformation`（934-1079） | 改写 `page_data` | 给 HTML 表注入 `data-totalrows` 或「样例行」注释 |
| 图像增强 | `RotationAugmentation`（334-392）、`AugraphyBasicAugmentations`（1082-1179） | 改写 `image` 与 `page_data` | 随机旋转并翻转旋转元数据；墨水/纸张噪声 |
| 输出格式 | `FrontMatterOutputFormat`（248-266）、`JSONOutputFormat`（269-289） | `response` | 把 `page_data` 重新序列化成训练目标文本 |
| 消息组装 | `InstructUserMessages`（1182-1209） | `user_messages` | 图片 + 指令 → 一条 user 消息 |
| tokenize | `Tokenizer`（1212-1284）、`RandomTokenFlipper`（1287-1322） | `input_ids` 等 | 消息 + 目标 → 张量（4.3 节主角） |

**关键洞察：训练目标是「解析后重新序列化」的产物，不是 md 原文。** 数据流是 md → `FrontMatterParser` 解析成 `PageResponse` → 清洗/增强步骤改写 `page_data` → `FrontMatterOutputFormat` 再序列化成 `response`。这个 round-trip 带来三个好处：清洗步骤有一个统一的作用点（改 `page_data` 即可，不用操作字符串）；目标文本的格式被强制规范成与推理端契约完全一致的形状；md 里契约之外的内容天然被剥掉。

#### 4.2.2 核心流程

真实训练管线长什么样？看官方样例配置（它指向的正是 `tests/sample_dataset`）：

[olmocr/train/configs/v0.5.0/qwen25_vl_olmocrv5_sample_dataset.yaml:32-50](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/configs/v0.5.0/qwen25_vl_olmocrv5_sample_dataset.yaml#L32-L50) 列出 11 步，顺序值得逐个品味：

```text
① FrontMatterParser            解析目标文本（最便宜的，最先做）
② FilterOutRotatedDocuments    旋转样本直接丢弃（早丢弃省后面所有算力）
③ ReformatLatexBoldItalic      LaTeX 排版转 markdown
④ DatasetTextRuleFilter        内容规则过滤（markdown 表格/坏 HTML 表/坏公式…）
⑤ TableTransformation          表格注入 firstrowpreview 注释   ┐
⑥ PDFRenderer (1288)           渲染页面图片                    │ 过滤完才做贵操作
⑦ RotationAugmentation (0.05)  5% 概率旋转图像+改元数据         ┘
⑧ NewYamlFinetuningPromptWithNoAnchoring   无锚提示词（与推理同源）
⑨ FrontMatterOutputFormat      把最终 page_data 序列化成 response
⑩ InstructUserMessages (prompt_first: true)  文本在前、图片在后组装 user 消息
⑪ Tokenizer                    最后一步：消息+目标 → input_ids/labels
```

规律清晰可见：**便宜且能淘汰样本的步骤放前面**（文本解析和过滤都在渲染之前，被过滤的样本连 pdftoppm 都不用跑）；**有随机性的增强放在过滤之后**（先保证文本值得训练，再对图像做旋转/噪声）；**提示词在图像定稿之后**（它要引用最终形态的输入）；**输出格式在所有改写之后**（response 是 page_data 的终态快照）；**tokenize 永远压轴**。

另外注意 `MarkdownPDFDocumentDataset` 这个子类固化了一套「默认六步」：

[olmocr/train/dataloader.py:1325-1348](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/dataloader.py#L1325-L1348) 组装 `FrontMatterParser → PDFRenderer → StaticLengthDocumentAnchoring(6000) → FinetuningPrompt → FrontMatterOutputFormat → InstructUserMessages`——这是带锚提示词时代的老组合；而真实训练入口 `train.py` 走的是 config 驱动的可定制管线（见下）。

#### 4.2.3 源码精读

**渲染 step**——与推理共用同一个底层函数：

[olmocr/train/dataloader.py:185-201](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/dataloader.py#L185-L201) 的 `PDFRenderer` 只有一个参数 `target_longest_image_dim`，内部调 `render_pdf_to_base64png(..., page_num=1, target_longest_image_dim=...)`，再 base64 解码成 PIL 图放进 `sample["image"]`。分辨率是逐配置可调的场景超参数：`config.py` 的默认值是 1024（[olmocr/train/config.py:29-33](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/config.py#L29-L33)），而 v0.5.0 样例配置显式用 1288 与推理端保持一致（u2-l3 讲过这层关系）。

**三代提示词 step**——训练与推理的「同源」证据：

[olmocr/train/dataloader.py:239-245](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/dataloader.py#L239-L245) 的 `NewYamlFinetuningPromptWithNoAnchoring` 只有一行实质代码：调 `build_no_anchoring_v4_yaml_prompt()`——正是推理端 `try_single_page` 用的同一个函数（u2-l4 精读过，定义在 [olmocr/prompts/prompts.py:164](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/prompts.py#L164)）。**训练时模型看到的指令和上线后看到的一字不差**，这是 olmOCR「训练-推理一致性」的核心机制之一。对照另外两代：`FinetuningPrompt`（216-222）用 `build_finetuning_prompt(anchor_text)` 把锚文本嵌进提示词；`NewYamlFinetuningPromptWithAnchoring`（225-236）是把提示词直接内联成 f-string 的过渡版本。

**序列化器**——训练目标的诞生地：

[olmocr/train/dataloader.py:248-266](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/dataloader.py#L248-L266) 的 `FrontMatterOutputFormat` 先断言 `page_data` 是 `PageResponse`，然后用一个 f-string 重新生成「front matter + 正文」写入 `sample["response"]`，末尾 `.strip()`。它是 `FrontMatterParser` 的**镜像操作**：解析器是「字符串 → 对象」，它是「对象 → 字符串」。注意第 263 行的三元表达式：`natural_text` 为 None 或空白时正文位置输出空串——`empty_document/blanktext.md` 这样的空页样本，response 就只剩 front matter 块。（若想训练 JSON 输出风格，还有 `JSONOutputFormat`，269-289 行，把六字段 `json.dumps`。）

**过滤与清洗**——以测试为镜：

`FilterOutRotatedDocuments` 的过滤条件只有一行判断（[olmocr/train/dataloader.py:412-413](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/dataloader.py#L412-L413)）：`is_rotation_valid is False or rotation_correction != 0` 即丢弃。`DatasetTextRuleFilter`（418-829）则是最重的一个：markdown 管道表格、开闭标签不匹配的 HTML 表、KaTeX 渲染失败的公式、表格外的数学符号、公式外的 LaTeX 排版命令、LaTeX 表格环境，六类内容命中即返回 None。它的 `_validate_math_equations` 甚至直接 import 了 bench 的 KaTeX 渲染器（[olmocr/train/dataloader.py:652-666](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/dataloader.py#L652-L666)）——训练数据质检与评测器共用同一套「公式能不能渲染」的判据。

`RotationAugmentation` 有一个精巧的细节：随机把图转 90/180/270 度后，`rotation_correction` 写的是**反向角**（转 90 写 270，[olmocr/train/dataloader.py:373-380](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/dataloader.py#L373-L380)），并把 `is_rotation_valid` 置 False（384 行）。因为该字段的语义是「要转多少度才能回正」——这正好教模型复现推理端 u2-l6 旋转纠错所依赖的输出行为。

**工厂**——从 YAML 名字到 step 实例：

[olmocr/train/config.py:374-457](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/config.py#L374-L457) 的 `get_pipeline_steps` 是一个按 `name` 字符串分发的长 if-elif 工厂：`"FrontMatterParser"` 映射到解析器、`"PDFRenderer"` 映射到渲染器（缺省 1024）、`"Tokenizer"` 需要 processor 否则直接 `ValueError`（449-450 行）。训练入口 `train.py` 对配置里每个数据集调用它拿到步骤列表，再喂给 `BaseMarkdownPDFDataset`（[olmocr/train/train.py:363-368](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L363-L368)），多个数据集最后 `ConcatDataset` 拼接（375 行）。

#### 4.2.4 代码实践

**实践目标**：亲手组装一条最小步骤链，观察样本字典的键如何一步步长出来；并回答本讲核心问题——`FrontMatterParser` 在哪一步被调用。

**操作步骤**：

1. 新建 `build_pipeline.py`：

```python
# 示例代码：最小步骤链，观察样本字段的生长
from olmocr.prompts.prompts import PageResponse
from olmocr.train.dataloader import (
    BaseMarkdownPDFDataset, FrontMatterParser, PDFRenderer,
    NewYamlFinetuningPromptWithNoAnchoring, FrontMatterOutputFormat,
    InstructUserMessages,
)

steps = [
    FrontMatterParser(PageResponse),           # ① md -> page_data
    PDFRenderer(1024),                          # ② pdf -> image
    NewYamlFinetuningPromptWithNoAnchoring(),  # ③ instruction_prompt
    FrontMatterOutputFormat(),                  # ④ page_data -> response
    InstructUserMessages(),                     # ⑤ user_messages
]

ds = BaseMarkdownPDFDataset("tests/sample_dataset", steps)
sample = ds[1]   # 排序后第 2 个 = simple_document/edgar

print("字段:", sorted(sample.keys()))
print("page_data:", sample["page_data"])
print("--- response 前 200 字 ---")
print(sample["response"][:200])
print("--- instruction_prompt 前 80 字 ---")
print(sample["instruction_prompt"][:80])
print("image 尺寸:", sample["image"].size)
```

2. 运行 `python build_pipeline.py`。
3. 再跑一遍官方单测（不需要 GPU、不需要下载模型）：`python -m pytest tests/test_dataloader.py -v`。

**需要观察的现象**：

- `ds[1]` 的字段从扫描层的 2 个键长成：`markdown_path, pdf_path, markdown_content, page_data, image, instruction_prompt, response, user_messages`。
- `response` 开头正是 `---\nprimary_language: en\n...`——`FrontMatterOutputFormat` 序列化的结果，与 md 原文的 front matter 语义一致但格式被规范化（比如 True 的大小写、末尾空白）。
- `instruction_prompt` 的内容与推理端提示词（u2-l4 里打印过的）完全相同。
- `image` 尺寸的较长边等于 1024——u2-l3 讲过的「目标最长边」渲染约定。
- 单测里重点看三类：`test_invalid_rotation`（旋转样本被过滤成 None）、`test_markdown_table_detection`（管道表格被过滤）、`test_latex_in_math_equation_preserved`（公式内的 `\textbf` 不被改写，公式外的才转 markdown）。

**预期结果**：edgar 样本成功打印全部字段；`page_data` 是 `PageResponse(primary_language='en', is_rotation_valid=True, rotation_correction=0, is_table=True, is_diagram=False, natural_text='Edgar (or Eadgar;...')` 形态。**FrontMatterParser 的调用位置**：它是 `steps` 列表的第 ① 项，在 `BaseMarkdownPDFDataset.__getitem__` 的循环里被调用（[olmocr/train/dataloader.py:174-175](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/dataloader.py#L174-L175)），实际执行体是 [olmocr/train/front_matter.py:102-120](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/front_matter.py#L102-L120) 的 `__call__`。若把第 ① 步去掉，第 ④ 步会在 `sample["page_data"]` 处 KeyError——顺序即依赖。单测 30 个左右全绿；具体数量以本地运行为准。

#### 4.2.5 小练习与答案

**练习 1**：如果把 `FrontMatterOutputFormat` 挪到 `FrontMatterParser` 之前，会发生什么？

**答案**：`FrontMatterOutputFormat.__call__` 第一行就取 `sample["page_data"]`（dataloader.py:253），此时该键不存在，抛 `KeyError`；`__getitem__` 没有 try/except，异常直达调用方。这印证：步骤列表的顺序就是数据依赖图的一个合法拓扑序。

**练习 2**：v0.5.0 配置里 `DatasetTextRuleFilter` 排在 `PDFRenderer` 之前、`RotationAugmentation` 排在其后，为什么？

**答案**：过滤类步骤返回 None 后，该样本剩余步骤全部短路——把便宜的文本过滤放在昂贵的渲染之前，被淘汰的样本就不用付 pdftoppm 的成本；而 `RotationAugmentation` 是「制造」变体而非「淘汰」样本，且必须作用在最终图像上、并把旋转元数据写进 `page_data` 供后续步骤序列化，所以放在渲染之后、输出格式之前。

**练习 3**：训练目标为什么不直接把 md 原文整个塞给模型，而要经过「解析 → 清洗 → 重新序列化」的 round-trip？

**答案**：一是清洗步骤有统一作用点——所有文本修正都改 `page_data.natural_text`，最后一次性序列化，避免在字符串上做多次脆弱替换（`LatexBracketNormalizer`、`ReformatLatexBoldItalic`、`TableTransformation` 都是这样接入的）；二是格式硬约束——重新序列化保证 response 严格符合推理端 `FrontMatterParser` 期望的形状（字段顺序、定界符、空正文行为都由代码控制）；三是 md 里混入的契约外内容（额外 front matter 字段、格式噪声）在 round-trip 中被自然剥除。

### 4.3 processor tokenization：input_ids / labels 与图像 token 的对齐

#### 4.3.1 概念说明

前两节结束时样本还是一个「PIL 图 + 字符串」的字典；模型真正能吃的只有整数序列和浮点张量。收尾的两个 step 完成这最后一跳：

- `InstructUserMessages`：把「图片 + 指令」组装成 Qwen 聊天格式的**一条 user 消息**；
- `Tokenizer`：对「消息 + 目标文本」做两次 tokenize，拼成训练序列，并把 prompt 部分的 label 掩成 -100。

这里的核心概念是**掩码（masking）**：SFT 只希望模型学「看到这页图和这条指令后，该输出什么」，不希望它学「复述指令」。所以序列里指令（含图像 token）的位置 label 全部置 -100，只有目标文本加上收尾的 `<|im_end|>` 参与损失。

第二个核心概念是**图像 token 对齐**：chat template 渲染出的文本里，图片位置只有一个占位符；Qwen 的 processor 在调用时会把它展开成一长串 image token——数量恰好等于视觉 patch 数，且与 `pixel_values` 里预处理后的像素块一一对应。所以 `input_ids` 的长度 = 文本 token 数 + 图像 patch token 数，后者由 `image_grid_thw`（t、h、w 三个数）决定，patch 总数为 \(t \times h \times w\)。对齐后，模型前向时视觉编码器的输出就被安插到这些位置上。

#### 4.3.2 核心流程

`Tokenizer.__call__`（dataloader.py:1212-1284）分解为六步：

```text
① apply_chat_template([user_messages], tokenize=False,
                      add_generation_prompt=True)
      消息 → 完整提示文本，末尾是 "<|im_start|>assistant\n"
② processor(text=[提示文本], images=[图], return_tensors="pt")
      → inputs.input_ids（图像占位符已展开为 N 个 image token）
      → inputs.pixel_values、inputs.image_grid_thw
③ processor(text=[response])           单独 tokenize 目标文本
      → labels.input_ids
④ labels += tokenizer("<|im_end|>")    目标末尾补一个收尾 token
⑤ input_ids = cat(①②的 input_ids, ③④的 labels)
      attention_mask = 全 1
      labels_full  = 前 prompt_len 个全 -100，后 response_len 个真实 id
⑥ 写回样本：input_ids / attention_mask / labels / pixel_values / image_grid_thw
```

序列布局一图流：

```text
位置：  [ chat头 | 图像token×N | 指令文本 | assistant头 || response | <|im_end|> ]
input_ids:  …………  …………………  …………  …………   …………  …………  …………
labels:    -100    -100        -100     -100      真实id  真实id   真实id
           └────────── prompt：只看不学 ──────────┘└──── 只在这一段算 loss ────┘
```

掩码边界的实现只有两行：先 `torch.full_like(input_ids, -100)`，再把后半段用真实 label 覆盖（dataloader.py:1272-1273）。

#### 4.3.3 源码精读

**消息组装**——图片放前面还是后面是可配置的：

[olmocr/train/dataloader.py:1182-1209](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/dataloader.py#L1182-L1209) 的 `InstructUserMessages` 造出单条消息字典：`prompt_first=False`（默认）时 content 列表是 `[{"type": "image"}, {"type": "text"}]`（图在前，1198-1205 行）；`prompt_first=True` 则文本在前（1190-1197 行）。v0.5.0 样例配置用的是 `prompt_first: true`（见其第 46-47 行）——图和指令的先后是一种被实验过的超参，而不是写死的选择。

**Tokenizer 主体**：

[olmocr/train/dataloader.py:1220-1247](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/dataloader.py#L1220-L1247) 完成流程①②：`apply_chat_template` 传 `tokenize=False` 拿纯文本（外层包一层 list，因为 `user_messages` 是单条消息而非列表），`add_generation_prompt=True` 保证结尾有 assistant 引子；然后从 content 里把 PIL 图找出来（1233-1239 行，`assert main_image is not None` 兜底），交给 processor 得到 `input_ids` + `pixel_values`。

[olmocr/train/dataloader.py:1249-1263](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/dataloader.py#L1249-L1263) 完成流程③④：response 单独 tokenize（不套 chat template——引子已经在 prompt 里了），`end_of_message_token` 默认 `<|im_end|>`（Qwen 格式，1218 行声明为可配置字段），用 `add_special_tokens=False` 编码后拼到 response 末尾；1257-1262 行还处理了 response 为空串时的退化情形（此时 labels 段只剩收尾 token）。

[olmocr/train/dataloader.py:1265-1284](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/dataloader.py#L1265-L1284) 完成流程⑤⑥：`torch.cat` 拼接两侧 input_ids；`attention_mask = torch.ones_like(input_ids)`（每条样本自成一批、没有 padding 位，所以全 1）；`labels_full` 前段 -100、后段真实 id；最后把 `pixel_values` 和 `image_grid_thw` 一并写回样本。

**官方自带的「显微镜」**：`__main__` 块就是一个诊断 CLI。加 `--analyze-tokens` 后它逐 token 打印整条序列（token 原文、label、id，并标出掩码切换点），还用 `image_token_threshold = 151000` 这个阈值数出图像 token 的个数（Qwen 的 image patch token 是词表高位区间的专用 id，代码注释举了 151859、151860 这样的例子，见 [olmocr/train/dataloader.py:1684-1702](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/dataloader.py#L1684-L1702)），并给出「prompt token（含图）/ 非图 prompt token / 输出 token」的分类统计——图像 token 通常远多于文本 token，这是 VLM 训练成本的大头。掩码率分析在 [olmocr/train/dataloader.py:1626-1650](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/dataloader.py#L1626-L1650)。

**下游衔接**——collator 怎么接住这些样本：

[olmocr/train/train.py:80-132](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/train.py#L80-L132) 的 `QwenDataCollator` 把一批样本凑成 batch：`example is None` 的直接跳过（91 行，被过滤样本在这里真正消失）；numpy 数组转 torch 张量（93-95 行）；超出 `collator_max_token_len`（样例配置 8192）的截断（98-101 行）；全批皆空则返回 None。注意 126-132 行用的是 `torch.stack`——它要求批内各样本形状一致，而本管线样本长度天然参差，所以这套 collator 开箱即用的前提是 `per_device_train_batch_size: 1`（样例配置与 `TrainingConfig` 默认值都是 1，[olmocr/train/config.py:206-212](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/config.py#L206-L212)）。批大于 1 时需要额外对齐手段——这是读码时应保持警惕的诚实边界，u6-l2 讲训练循环时会再回到这里。

#### 4.3.4 代码实践

**实践目标**：完整跑通「消息 → 张量」，亲眼看到 input_ids 的长度构成与掩码率。

**操作步骤**（两级，按条件选做）：

*A 级：脚本直连 Tokenizer step（需要能联网下载 processor 配置，约几 MB，**不是**模型权重）*

1. 新建 `tokenize_sample.py`：

```python
# 示例代码：给样本装上 input_ids / labels
from transformers import AutoProcessor

from olmocr.prompts.prompts import PageResponse
from olmocr.train.dataloader import (
    BaseMarkdownPDFDataset, FrontMatterParser, PDFRenderer,
    NewYamlFinetuningPromptWithNoAnchoring, FrontMatterOutputFormat,
    InstructUserMessages, Tokenizer,
)

processor = AutoProcessor.from_pretrained("Qwen/Qwen2.5-VL-7B-Instruct")

steps = [
    FrontMatterParser(PageResponse),
    PDFRenderer(1024),
    NewYamlFinetuningPromptWithNoAnchoring(),
    FrontMatterOutputFormat(),
    InstructUserMessages(prompt_first=True),   # 与 v0.5.0 样例配置一致
    Tokenizer(processor=processor, masking_index=-100, end_of_message_token="<|im_end|>"),
]

ds = BaseMarkdownPDFDataset("tests/sample_dataset", steps)
sample = ds[1]  # edgar

input_ids, labels = sample["input_ids"], sample["labels"]
masked = int((labels == -100).sum())
print("字段:", sorted(k for k in sample.keys()))
print("input_ids 长度:", input_ids.shape)
print("labels 长度:", labels.shape)
print(f"被掩码 token: {masked}/{labels.numel()}（{(masked/labels.numel()*100):.1f}%）")
print("参与 loss 的 token 数:", labels.numel() - masked)
print("pixel_values 形状:", sample["pixel_values"].shape)
print("image_grid_thw:", sample["image_grid_thw"])
```

2. 运行 `python tokenize_sample.py`。

*B 级：官方诊断 CLI*。把 `olmocr/train/configs/v0.5.0/qwen25_vl_olmocrv5_sample_dataset.yaml` 复制一份（比如存到 `/tmp/localtest.yaml`），把其中两处 `root_dir: /home/ubuntu/olmocr/tests/sample_dataset` 改成你本机的仓库路径，然后：

```bash
python -m olmocr.train.dataloader --config /tmp/localtest.yaml --sample-index 1
```

它会打印样本的全部字段、label 掩码分析、掩码→非掩码的切换位置，以及逐 token 表格。

**需要观察的现象**：

- `input_ids` 是一维张量（shape 形如 `[1, L]` 里取出的 `[L]`），长度 L = 图像 patch token 数 + 文本 token 数。
- 掩码占比极高（通常 80% 以上）——绝大多数位置是图像 token 与指令文本，它们只当「眼睛」，不当「答案」。
- `image_grid_thw` 是三个数（t=1、h、w），例如 1024 长边渲染下 h、w 大约在几十的量级；`pixel_values` 的第一维对应 patch 数，与 \(t \times h \times w\) 吻合。
- B 级输出的 token 表格里，能直接看到 `<|vision_start|>` … 一长串 image token … `<|vision_end|>` 的区块，以及掩码切换点恰好落在 assistant 引子之后、front matter `---` 之前。

**预期结果**：脚本打印出各项统计且数量关系自洽（L、掩码数、patch 数对得上）。**具体的 token 数值因模型 processor 版本与图片内容而异，属「待本地验证」**；B 级 CLI 需要先联网拉取 `allenai/olmOCR-2-7B-1025-FP8` 的 processor 配置文件。若网络受限，A 级里把模型名换成任何本地可得的 Qwen2.5-VL 系 processor 亦可。

#### 4.3.5 小练习与答案

**练习 1**：`labels` 里哪些位置是 -100？`attention_mask` 全 1 说明什么？

**答案**：prompt 段——chat 头、全部图像 token、指令文本、assistant 引子——一律 -100；只有 response 加 `<|im_end|>` 是真实 id。attention_mask 全 1 说明没有 padding 位：`Tokenizer` 每次只处理一条样本，batch 维度为 1（collator 的 `torch.stack` 也因此才能成立），不存在需要被 attention 忽略的填充 token。

**练习 2**：一张图在 `input_ids` 里占多少个 token？这个数和 `image_grid_thw` 是什么关系？

**答案**：占 \(t \times h \times w\) 个 image token，即 `image_grid_thw` 三个分量的乘积（单页图 t=1）。processor 在展开占位符时同时生成 `pixel_values`（每个 patch 一块预处理像素），两者按位置严格对齐；这些 token 全部落在 -100 掩码区——「看图」属于输入侧，监督信号只覆盖输出文本。

**练习 3**：`RandomTokenFlipper` 在做什么？为什么训练时要做这种「自毁」操作？

**答案**：它以 `token_flip_rate`（默认 1e-4）的概率把**输出段**里的个别 token 换成词表中随机的非特殊 token，并把被换位置的 label 掩成 -100（dataloader.py:1305-1316）。效果是：模型在前缀已被轻微污染的情况下仍要产出正确的后续——抑制对自回归前缀的过度自信，减少暴露偏置。配置目录里 v0.2.0 的 `qwen25_vl_olmocrv2_tokflip*.yaml` 一族就是围绕它的消融实验（不同 flip 配额），机制上它只有搭配 `Tokenizer` step 才能工作，所以 `config.py` 的工厂在实例化它时同样要求传入 processor（[olmocr/train/config.py:458-460](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/config.py#L458-L460)）。

## 5. 综合实践

把三个模块串成一个「样本侦探」任务，全面解剖 `tests/sample_dataset` 里的三个样本。

**任务**：写一个 `explore_dataset.py`，分三个阶段打印报告：

1. **阶段一（扫描层）**：`BaseMarkdownPDFDataset("tests/sample_dataset")` 不带 steps，打印样本数与配对路径——确认急切层产出。
2. **阶段二（变换层）**：用本讲 4.2.4 的五步链（`FrontMatterParser → PDFRenderer → NewYamlFinetuningPromptWithNoAnchoring → FrontMatterOutputFormat → InstructUserMessages`），**循环取全部三个样本**，各打印一行摘要：md 文件名、`page_data.is_table`、`response` 的前 60 个字符（repr 形式）、`image.size`。
3. **阶段三（对照实验）**：在步骤链的 `FrontMatterParser` 之后插入 `TableTransformation(transformation="firstrowpreview")`，重新取 `synth_table/untable` 样本，在 `response` 中查找 `<!-- Sample row` 注释并打印它——验证 4.2 讲的「表格增强改写 page_data、由序列化器落地」链路；再取 `empty_document/blanktext` 样本，确认它的 `response` **只有 front matter 块**、`page_data.natural_text is None`——验证 u2-l5 讲过的「空正文归一为 None」在训练侧的镜像行为。

**产出**：一张三行对照表（样本 / response 形态 / 揭示的机制），并写三句话回答：为什么 blanktext 没有被 `DatasetTextRuleFilter` 淘汰？（提示：看 [olmocr/train/dataloader.py:798-801](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/dataloader.py#L798-L801)——没有文本就放行。）

**预期结果**：三个样本全部通过；blanktext 的 response 是一个孤零零的 front matter 块；untable 的 response 中被注入一条 `<!-- Sample row (N): Column 1: ..., Column 2: ... -->` 形态的注释——`firstrowpreview` 找的是「起点格数量等于最大列数」的第一行，对 untable 这种首行被 rowspan/colspan 占满的表，命中的多半是下面某条国家数据行（如 Algeria 行），具体 N 与列内容由 [olmocr/bench/table_parsing.py:138-163](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/table_parsing.py#L138-L163) 的 occupancy 铺格子结果决定，待本地验证；edgar 行为同 4.2.4。可选加练：给三个样本补上 `Tokenizer` step（按 4.3.4），对比 edgar 与 untable 的 input_ids 长度——表格页的文本 token 明显更多，图像 token 数则由同一张图的网格决定。

## 6. 本讲小结

- `BaseMarkdownPDFDataset` 是两层结构：`__init__` 急切扫描（`rglob("*.md")` + `validate_pdf_pair` 三重校验 + 8 进程并行 + 路径排序保确定序），`__getitem__` 懒变换（样本字典依次穿过 pipeline steps，任一步返回 None 即被过滤）。
- `PipelineStep` 协议极简——`__call__(sample) -> Optional[Sample]`，但撑起了二十来个可组合步骤：读取、渲染、清洗、过滤、增强、提示词、输出格式、消息组装、tokenize；真实配置的顺序规律是「便宜且能淘汰的在前、随机增强在渲染后、序列化在终态、tokenize 压轴」。
- 训练目标是 round-trip 产物：md → `PageResponse` → 清洗改写 → `FrontMatterOutputFormat` 重新序列化，保证目标文本与推理端契约严格一致；`NewYamlFinetuningPromptWithNoAnchoring` 直接复用推理提示词函数，训练-推理同源。
- `Tokenizer` step 两次 tokenize、一次拼接：chat template 渲染「图 + 指令」（图像占位符被 processor 展开为与 `pixel_values` 对齐的 image token），response 单独编码再补 `<|im_end|>`；prompt 段 label 全 -100，只有目标段参与 loss，掩码占比通常八成以上。
- 下游 `QwenDataCollator` 负责丢弃 None、截断超长样本并 stack 成 batch；其 `torch.stack` 隐含「批内等长」假设，当前默认 `per_device_train_batch_size: 1` 下成立——这是读训练代码时必须盯住的边界。

## 7. 下一步学习建议

- **u6-l2（SFT 监督微调：train.py 主循环与 LoRA）**：本讲已把样本送到 collator 门口，下一讲看它进模型后的完整训练循环——loss 如何从掩码后的 labels 算出、LoRA 如何注入、检查点怎么存。重点回看本讲 4.3.3 提到的 `torch.stack` 约束在训练循环里的实际影响。
- **u6-l4（训练配置系统与 Muon 优化器）**：本讲只用了 `get_pipeline_steps` 工厂；下一讲从 `Config.from_yaml` 讲整个 dataclass + OmegaConf 配置树，你会看到 `PDFRenderer` 默认 1024、`Tokenizer` 的 `end_of_message_token` 等字段在配置层的完整定义。
- **回看依赖**：如果对图像 token 展开仍然抽象，回到 u2-l3 重读 `render_pdf_to_base64png`（分辨率如何影响 patch 数），并对照 u2-l4 的提示词文本——你会对本讲「prompt 段为什么那么长」有更具体的数量感。
- **数据从哪来**：本讲的 md/pdf 配对是「已加工」的训练数据。想知道它们最初如何被生产出来，直接跳到 u7-l1（GPT-4o silver 数据构建）和 u7-l2（HTML 模板合成数据）——你会发现那两条管线产出的正是本讲扫描器要吃的目录树。
