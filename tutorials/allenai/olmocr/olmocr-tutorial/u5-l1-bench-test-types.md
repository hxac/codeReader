# olmOCR-Bench（一）：像单元测试一样评测 OCR

## 1. 本讲目标

学完本讲，你应该能够：

1. 说清 olmOCR-Bench 的设计哲学：为什么它放弃「参考全文 + 编辑距离」的传统 OCR 评测方式，改用「单元测试式」的逐条事实断言。
2. 列举 `TestType` 枚举中的八种测试类型（baseline / present / absent / order / table / math / format / footnote），并说出每一类校验什么、靠什么算法判定。
3. 逐条解释 `normalize_text` 的多级归一化流水线：`<br>`、粗体/斜体标记、空白、NFC、花哨字符映射，以及为什么这些变换必须同时作用于「查询串」和「被测内容」两侧。
4. 会用 `load_single_test` / `load_tests` 把 JSONL 里的一行规则变成可执行的测试对象，并手工构造内容跑通它的 `run()`。

本讲是单元 5（olmOCR-Bench 评测体系）的第一讲。前置讲义摘要中提到过两个与本讲相关的认知：其一，主 README 宣称 olmOCR-Bench 是「覆盖 1400 份文档、7000+ 条测试用例」的基准（[README.md:L52-L53](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/README.md#L52-L53)，本讲我们终于要看这些「测试用例」长什么样）；其二，u1-l4 指出 `train` 子包引用 `bench` 子包是依赖图里的「灵魂边」——GRPO 训练把 bench 测试通过率当奖励函数。不懂 bench 的测试怎么判定，就没法真正读懂那条边，所以评测体系放在训练（单元 6）之前讲。

## 2. 前置知识

本讲不需要 GPU，全部内容在 CPU 上就能实践。需要理解以下几个基础概念：

- **评测基准（benchmark）**：一套固定的问题集和打分规则，用来横向比较不同系统。OCR 领域的传统做法是：拿一份「人工标准答案（ground truth）」，把系统输出与它逐字符比对，算出字符错误率或编辑距离。olmOCR-Bench 反其道而行，这是本讲的核心。
- **编辑距离（Levenshtein distance）**：把一个字符串改成另一个字符串所需的最少单字符编辑（插入、删除、替换）次数。`max_diffs` 参数允许的正是这种「差几个字符」的容忍度。
- **单元测试（unit test）**：对程序的最小可校验断言，例如 `assert add(1, 2) == 3`，结果只有通过/失败两种。olmOCR-Bench 把这个思想搬到了 OCR 评测上：对文档的每一页写断言，例如「这句应该出现在页面上」。
- **JSONL**：每行一个独立 JSON 对象的文本格式。olmOCR-Bench 的所有规则都以 JSONL 存储，一行就是一条测试。
- **dataclass 与 Enum**：Python 的 `@dataclass` 自动生成带类型标注的数据类构造器；`Enum` 定义枚举。`tests.py` 用「一个 dataclass 对应一种测试类型 + 一个 `type` 字符串字段做分发」的组合，下文详述。
- **模糊匹配**：`rapidfuzz` 的 `fuzz.partial_ratio(a, b)` 返回 0~100 的整数，表示「短串在长串中最佳对齐位置的相似度」；`fuzzysearch` 的 `find_near_matches` 则直接返回允许 \(k\) 次编辑以内所有近似命中的位置区间。`max_diffs` 就是喂给它们的编辑预算。
- **Unicode 归一化（NFC）**：同一个视觉字符在 Unicode 里可能有多种码位组合（如 `é` 可以是一个码位，也可以是 `e` + 重音符组合符），`unicodedata.normalize("NFC", s)` 把它们统一成「尽量合成单码位」的形式。

## 3. 本讲源码地图

| 文件/目录 | 作用 |
| --- | --- |
| [olmocr/bench/README.md](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/README.md) | bench 的设计哲学、七类文档采集策略、评测原则、运行方法 |
| [olmocr/bench/tests.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py) | 本讲主文件：`TestType` 枚举、`normalize_text`、八个测试 dataclass、`load_single_test` / `load_tests` / `save_tests` |
| [olmocr/bench/sample_data/dataset.jsonl](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/sample_data/dataset.jsonl) | 仓库自带的小型样例规则集（99 条，覆盖 present/absent/order/table/math 五种类型） |
| [olmocr/bench/sample_data/blanks.jsonl](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/sample_data/blanks.jsonl) | 一条 baseline 空白页检查规则 |
| `olmocr/bench/sample_data/pdfs/` | 样例被测 PDF（含 `headers_footers/` 子目录） |
| `olmocr/bench/sample_data/olmocr_pipeline/` | olmocr 自己对这些 PDF 的候选输出（`{pdf名}_pg{页}_repeat{次数}.md`） |
| [olmocr/bench/table_parsing.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/table_parsing.py) | 把 HTML/Markdown 表格解析成带行列关系的结构（TableTest 的依赖，u5-l3 详讲） |
| [olmocr/bench/katex/render.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py) | 用无头浏览器渲染 LaTeX 公式（MathTest 的依赖，u5-l3 详讲） |
| [olmocr/repeatdetect.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/repeatdetect.py) | BaselineTest 用的「文本尾部重复 n-gram 检测器」 |
| [tests/test_tests.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_tests.py) | bench 测试类自己的单元测试（2300 余行），官方行为示例的权威来源 |
| [olmocr/bench/benchmark.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/benchmark.py) | 整合运行器（本讲只借用一两处佐证，u5-l2 精读） |

## 4. 核心概念与源码讲解

本讲拆成五个最小模块：设计哲学、公共契约（TestType + BasePDFTest）、normalize_text、八种测试类型、加载与反序列化。

### 4.1 设计哲学：把文档「事实」写成单元测试

#### 4.1.1 概念说明

评测一个 OCR 系统，最直觉的方案是：找一批人工校对过的「标准答案」，把系统输出与标准答案算编辑距离，距离越小越好。这个方案有两个方向的失真：

- **过严**：一份报纸版面含两篇独立文章，正确转写允许两篇文章整体互换顺序（阅读每篇内部顺序正确即可），但编辑距离会因为这批「搬家」的字符而大幅变差；
- **过松**：公式里 \(x\) 与 \(y\) 互换，编辑距离只有 1~2 个字符，代价微乎其微，但语义完全错误。

olmOCR-Bench 的回答是：不比全文，改为对每一页写若干条**简单、无歧义、机器可校验的「事实」断言**，每条只有通过/失败两种结果——和单元测试一模一样。比如「这句话应该出现在页面上」「这个页脚不应该出现」「这个公式的渲染结果等价于 \(e^{i\pi}+1=0\)」。这样，转写只要在语义上正确，排版细节不同不扣分；而关键语义（如公式的符号）错误则直接判失败。

#### 4.1.2 核心流程

一条「事实」从定义到判定的完整生命周期：

```text
JSONL 一行规则
    → load_single_test 反序列化成测试对象（4.5）
    → 定位候选输出文件 {pdf名}_pg{页}_repeat{次数}.md
    → test.run(页面 markdown 内容)
        → 内部先 normalize_text 归一化（4.3）
        → 按类型各自的算法做模糊断言（4.4）
    → 返回 (True/False, 失败原因)
```

设计上还有几个全局原则（都写在 bench README 的 Benchmark Principles 一节）：

- 期望输出是「自然阅读顺序的纯文本/Unicode 文档」；
- Markdown 语法**允许但被忽略**——找 "enlightenment" 时输出 `**enlightenment**` 也算命中（靠 normalize 实现）；
- 断言**不关心位置**，句子出现在页面任何位置都行；唯一例外是页眉页脚类测试，可以用「只在前 N / 后 N 个字符内找」来限定；
- 表格可以是 Markdown 也可以是 HTML `<table>`；公式必须能用 KaTeX 渲染，且用 `$`、`$$`、`\(`、`\[` 之一定界；
- 所有 Unicode 先归 NFC；各种连字符/破折号统一成 ASCII `-`，各种引号统一成 ASCII 引号；
- 每条断言都是明确的 pass/fail，「失败时你应该能看出什么样的输出才能通过」。

#### 4.1.3 源码精读

设计哲学的原文在 bench README 开头。[olmocr/bench/README.md:L7-L10](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/README.md#L7-L10) 说明：bench 测试的是「文档页面级的事实」，每条事实必须简单、无歧义、机器可校验，就像单元测试；并解释了为什么远离编辑距离这类「软指标」——同一份文档可能有多种都正确的转写，而公式里 x/y 互换虽然只差一个字符编辑，却可能彻底改变含义。

[olmocr/bench/README.md:L12](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/README.md#L12) 说明 bench 直接操作单页 PDF：PDF 保留了一些数字元数据对某些 OCR 系统有帮助，而且几乎所有格式都能转成 PDF、反之则不行。

[olmocr/bench/README.md:L216-L234](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/README.md#L216-L234) 描述了七类「olmOCR（或其早期版本）经常处理不好」的文档采集策略，每类对应成绩表中的一列：

| 代号 | 文档类型 | 采集来源 |
| --- | --- | --- |
| AR | arXiv Math | arXiv 数学子集论文，公式直接取自 TeX 源码 |
| OSM | Old Scans Math | Internet Archive 上的公有领域旧数学书 |
| TA | Tables | 内部爬取库中含表格的 PDF，用 Gemini-Flash 生成单元格关系后人工复核 |
| OS | Old Scans | 国会图书馆历史信件/打字稿，配有人工转写 |
| HF | Headers Footers | 用 DocLayout-YOLO 定位页眉页脚区域，期望它们在输出中**缺席** |
| MC | Multi Column | 多栏多文章版面，用 Claude 渲染成 HTML 后提取先后关系 |
| LTT | Long Tiny Text | 字典页、参考文献页等密集小字文档 |

[olmocr/bench/README.md:L236-L250](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/README.md#L236-L250) 是上面那几条全局原则的原始出处（Markdown 忽略、位置不敏感、NFC、pass/fail 等）。

规模数字见 [README.md:L52-L53](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/README.md#L52-L53)：7000+ 条测试、1400 份文档。成绩表的八列（ArXiv / Old scans math / Tables / Old scans / Headers & footers / Multi column / Long tiny text / Base）就是七类采集文档加上一个跨类的 Base（基础转写，由 baseline 测试支撑，见 4.4）。

#### 4.1.4 代码实践（阅读型）

1. **实践目标**：用自己的话复述「单元测试式评测」相对「编辑距离评测」的优势。
2. **操作步骤**：
   - 通读 [olmocr/bench/README.md:L7-L12](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/README.md#L7-L12) 与 [olmocr/bench/README.md:L236-L250](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/README.md#L236-L250)。
   - 记下「编辑距离过严」与「过松」的两个具体例子（多文章换序、公式 x/y 互换）。
   - 对照 [olmocr/bench/README.md:L222-L234](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/README.md#L222-L234)，把七类文档与成绩表八列一一对上。
3. **需要观察的现象**：七类采集文档全部是「某类版面难题」而不是随机抽样——基准是**针对性**构造的，不是通用语料抽样。
4. **预期结果**：能写出三条设计原则（事实式断言、Markdown 允许但忽略、pass/fail 明确可解释），并解释成绩表里为什么老扫描件（OS）列分数普遍最低（u1-l1 提到 47.7 是全场最弱项：历史手写/打字稿本身最难）。
5. 本实践为纯阅读，无运行结果，不需要「待本地验证」。

#### 4.1.5 小练习与答案

**练习 1**：编辑距离评测在哪两个方向上失真？各举 bench README 中的原例。

**答案**：过严——两篇文章整体换序是合法转写，但字符层面大量「搬家」会拉高编辑距离；过松——公式中 x 与 y 互换只造成 1 个字符的编辑，代价几乎为零，但语义完全不同（[olmocr/bench/README.md:L10](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/README.md#L10)）。

**练习 2**：为什么 bench 坚持以单页 PDF 为输入，而不是先转成图片？

**答案**：PDF 保留了数字元数据，可能对某些 OCR 系统有帮助；几乎所有格式都能转成 PDF，反之不行，所以用 PDF 能最大限度保留原始信息（[olmocr/bench/README.md:L12](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/README.md#L12)）。

**练习 3**：样例规则 [olmocr/bench/sample_data/dataset.jsonl:L5](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/sample_data/dataset.jsonl#L5) 是一条 `absent` 测试，期望 `Downloaded from http://tobaccocontrol.bmj.com/` **不出现**。它想校验 OCR 系统的什么能力？

**答案**：过滤页眉/页脚/水印。这行是 BMJ 期刊的下载水印（属于 HF 类文档的典型目标）——好的文档转换应把它从正文中剔除，这正是 olmOCR「版面语义理解」卖点所对应的能力（可对照 u1-l1）。

### 4.2 TestType 枚举与 BasePDFTest 公共契约

#### 4.2.1 概念说明

八种测试类型共用同一套「骨架」：每条规则都描述「哪个 PDF 的哪一页 + 一条类型专属的断言参数」。`tests.py` 用两个构件表达这个共性：

- `TestType` 枚举：八种类型的名字，也是 JSONL 里 `type` 字段的合法取值；
- `BasePDFTest` dataclass：公共字段与公共校验，八种测试类都继承它，各自实现 `run()`。

这是典型的**模板方法模式**：基类锁定「身份字段 + 校验时机」，子类只负责「怎么判定」。所有子类的 `__post_init__` 都会先调 `super().__post_init__()` 完成公共校验，再做类型专属校验和查询文本的预归一化。

#### 4.2.2 核心流程

一条规则的数据结构：

```text
公共字段（BasePDFTest）
    pdf        被测 PDF 文件名（相对 pdfs 目录）
    page       页码
    id         全局唯一标识（报告、失败定位都用它）
    type       八种类型之一
    max_diffs  模糊匹配的编辑预算，默认 0（即完全匹配）
    checked    人工复核状态：verified / rejected（元数据，不参与判定）
    url        可选出处链接

子类字段（示例）
    TextPresenceTest → text, case_sensitive, first_n, last_n
    TableTest        → cell, up/down/left/right, top_heading/left_heading
    MathTest         → math, ignore_dollar_delimited
    ...
```

类型 → 子类的分发关系（共 7 个子类覆盖 8 个类型值，present 与 absent 共用 `TextPresenceTest`）：

| type 值 | 子类 |
| --- | --- |
| present / absent | TextPresenceTest |
| order | TextOrderTest |
| table | TableTest |
| math | MathTest |
| baseline | BaselineTest |
| format | FormatTest |
| footnote | FootnoteTest |

#### 4.2.3 源码精读

[olmocr/bench/tests.py:L23-L33](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L23-L33) 定义八种测试类型的枚举；注意它继承自 `str`，这样枚举成员可以直接与 JSONL 里的字符串值比较。[olmocr/bench/tests.py:L24](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L24) 的 `__test__ = False` 与模块级的 [olmocr/bench/tests.py:L20](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L20) 是给 pytest 的信号：这个模块/类里的名字虽然以 `Test` 开头，但**不是**单元测试，别收集执行。bench 测试类真正的单元测试在 [tests/test_tests.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_tests.py)。

[olmocr/bench/tests.py:L36-L38](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L36-L38) 定义 `TestChecked`（verified/rejected），它只是数据集建设时的人工复核标记，匹配逻辑完全不读它。

[olmocr/bench/tests.py:L83-L102](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L83-L102) 是 `BasePDFTest` 的字段定义；[olmocr/bench/tests.py:L104-L112](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L104-L112) 是公共校验：PDF 名与 id 不能为空、`max_diffs` 必须是非负整数、`type` 必须是八个枚举值之一，违规抛 `ValidationError`。[olmocr/bench/tests.py:L114-L125](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L114-L125) 声明抽象的 `run(md_content) -> (bool, str)`：入参是整页 markdown，出参是「是否通过 + 失败原因」二元组——这就是所有断言的统一接口。

#### 4.2.4 代码实践

1. **实践目标**：亲手触发公共校验，确认非法规则在**构造时**（而非运行时）就被拦截；同时搭好本讲后续实践所需的 bench 环境。
2. **操作步骤**：
   - 按 bench README 的方式安装 bench 依赖（[olmocr/bench/README.md:L278-L293](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/README.md#L278-L293)，bench extra 的依赖清单见 [pyproject.toml:L92-L107](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/pyproject.toml#L92-L107)，其中不含 torch，纯 CPU 即可）：

     ```bash
     conda create -n olmocr-bench python=3.11
     conda activate olmocr-bench
     cd <仓库根目录>
     pip install -e .[bench]
     ```

     注意：此时**暂不需要** `playwright install chromium`——只有真正执行 MathTest 的公式渲染时才需要浏览器（见 4.4）。
   - 运行下面的脚本（示例代码，保存为任意 `.py` 文件执行均可）：

     ```python
     # 示例代码
     from olmocr.bench.tests import BasePDFTest, ValidationError

     cases = [
         dict(pdf="", page=1, id="t", type="baseline"),                       # 空 pdf 名
         dict(pdf="a.pdf", page=1, id="", type="baseline"),                    # 空 id
         dict(pdf="a.pdf", page=1, id="t", type="baseline", max_diffs=-1),     # 负编辑预算
         dict(pdf="a.pdf", page=1, id="t", type="not_a_real_type"),            # 未知类型
     ]
     for kwargs in cases:
         try:
             BasePDFTest(**kwargs)
             print("未被拦截(不应该发生):", kwargs)
         except ValidationError as e:
             print("构造时拦截:", e)
     ```

3. **需要观察的现象**：四条非法构造全部在 `BasePDFTest(...)` 这一行立刻抛出 `ValidationError`，信息直接指出违规字段。
4. **预期结果**：错误消息分别对应 [olmocr/bench/tests.py:L104-L112](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L104-L112) 的四个分支：`PDF filename cannot be empty`、`Test ID cannot be empty`、`Max diffs must be positive number or 0`、`Invalid test type: not_a_real_type`。若依赖安装报错（如找不到 `fuzzysearch`），说明装的不是 `[bench]` extra，回到第一步。
5. 若在只装了轻量 `olmocr`（无 bench extra）的环境运行，`import olmocr.bench.tests` 会在 `fuzzysearch`/`rapidfuzz` 等导入处直接失败——这是预期行为，不是 bug。

#### 4.2.5 小练习与答案

**练习 1**：`TestType` 为什么要继承 `str` 而不是普通 `Enum`？

**答案**：JSONL 里的 `type` 是字符串。`str` 枚举让成员可以直接与字符串比较、可以直接传给 `json.loads` 出来的字典做 `data.get("type")` 分发，且 `t.value` 恰是合法字符串值，省去到处 `.value`/`.name` 换算（见 [olmocr/bench/tests.py:L111-L112](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L111-L112) 的 `{t.value for t in TestType}` 用法）。

**练习 2**：`__test__ = False` 出现在模块级和 `TestType` 类里两处，作用是什么？

**答案**：pytest 收集测试时会扫描名字以 `Test` 开头的类；本模块里全是这种名字（`TextPresenceTest` 等）。`__test__ = False` 是 pytest 认识的开关，声明「这不是测试」（[olmocr/bench/tests.py:L20](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L20)、[L24](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L24)，两处都写是因为模块级与类级各挡一层）。bench 类的真实单测在 [tests/test_tests.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_tests.py)。

**练习 3**：`max_diffs` 与模糊匹配阈值是什么关系？

**答案**：\(\text{threshold} = 1 - \frac{\text{max\_diffs}}{\text{len(参考串)}}\)。`max_diffs` 是「这条断言容忍的编辑量预算」：0 表示精确匹配；2 表示允许约两个字符级别的差异（具体用法见 4.4 各测试类的实现，例如 [olmocr/bench/tests.py:L167-L169](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L167-L169)）。

### 4.3 normalize_text：多级归一化流水线

#### 4.3.1 概念说明

同一个「正确答案」，模型可能写出 N 种表面形态：花引号还是 ASCII 引号、粗体用 `**` 还是 `<b>`、换行用 `\n` 还是 `<br>`、连字符用 `-` 还是 `—`、微米符号用 µ 还是 μ……如果断言直接做字符串比对，这些无害差异会制造大量假失败。`normalize_text` 就是断言前的「公平化」步骤：**把表面形态的多样性压平，只留内容**。

它最关键的设计不是某条正则，而是一个不变量：**同一条 `normalize_text` 会作用在断言的两侧**——规则里的查询文本在测试对象构造时归一化（各子类 `__post_init__` 里调用），被测页面内容在 `run()` 里归一化。因此即使某个变换有「副作用」（下文的练习 1 会展示它甚至会把 snake_case 的成对下划线剥掉），两侧同样变形，匹配依旧成立。

需要注意它的**分工边界**：`normalize_text` 只服务于「内容存在性/顺序」类断言。`FormatTest`（4.4）恰恰要校验粗体/标题这些**格式本身**，而 normalize 会把格式标记全部剥掉——所以 FormatTest 必须先在原始内容上提取格式片段、再对片段做归一化，而不是先归一化整页。

#### 4.3.2 核心流程

`normalize_text` 是一条固定顺序的流水线（对应源码中的执行顺序）：

```text
输入 md_content（None 直接原样返回）
 1. <br> / <br/>        → 空格
 2. **加粗**            → 保留内侧文字（固定模式）
 3. __加粗__            → 保留内侧文字（固定模式）
 4. <b> </b> <i> </i>   → 删除标签
 5. 通用成对标记        → 先 (\*\*|__)(.*?)\1 再 (\*|_)(.*?)\1，保留内侧文字
 6. 任意空白（含换行）   → 单个空格
 7. Unicode 归一化为 NFC
 8. 花哨字符映射为 ASCII：各种弯引号→ ' "；全角下划线 ＿ → _；
    – — ‑ ‒ − 五种横线 → -；微米符号 µ(U+00B5) → 希腊字母 μ(U+03BC)
输出归一化后的字符串
```

两个容易忽略的细节：

- 第 2~5 步的正则都用 `.` 匹配，而 `.` 不匹配换行——所以 `**start\n\n end**` 这种**跨段落**的标记对不会被误剥除（源码注释明说了这是刻意行为）；
- 第 6 步把一切空白压成单空格，所以 `Hello<br>everyone` 与 `Hello\neveryone` 归一化后完全相同——行结构在内容断言中本来就不重要。

#### 4.3.3 源码精读

[olmocr/bench/tests.py:L47-L80](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L47-L80) 是完整函数，共 30 余行。分段看：

- [olmocr/bench/tests.py:L51-L52](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L51-L52)：`re.sub(r"<br/?>", " ", ...)` 把 `<br>`、`<br/>` 统一替换成空格（注意替换目标是空格而非换行，反正第 6 步会把所有空白统一）。
- [olmocr/bench/tests.py:L54-L58](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L54-L58)：先删四种显式加粗/斜体标记——`\*\*(.*?)\*\*`、`__(.*?)__`、`</?b>`、`</?i>`。
- [olmocr/bench/tests.py:L60-L65](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L60-L65)：再跑一遍**通用成对模式** `(\*\*|__)(.*?)\1` 与 `(\*|_)(.*?)\1` 兜底（处理前一轮漏掉的组合）；注释明确解释了 `.` 不跨换行的防误配对作用。
- [olmocr/bench/tests.py:L67-L68](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L67-L68)：`re.sub(r"\s+", " ", ...)` 压平所有空白。
- [olmocr/bench/tests.py:L70-L71](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L70-L71)：`unicodedata.normalize("NFC", ...)` 统一 Unicode 组合形式（对应 bench README 原则里「é 与 e+重音符等价」那一条）。
- [olmocr/bench/tests.py:L73-L78](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L73-L78)：花哨字符字典 + 逐个 `str.replace`。注意最后一项 `µ → μ`：把「微米符号 µ」换成「希腊字母 μ」——两者视觉一样但码位不同，OCR 输出哪个都算对。

官方单元测试对这条流水线的行为背书：[tests/test_tests.py:L52-L57](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_tests.py#L52-L57) 验证 `<br>` 与换行等价；[tests/test_tests.py:L30-L34](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_tests.py#L30-L34) 验证弯引号/长横线映射；[tests/test_tests.py:L59-L65](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_tests.py#L59-L65) 用一段真实的法语文献验证 `**粗体**`、`–`、`*斜体*` 被整体剥除。

#### 4.3.4 代码实践（本讲核心实践一）

1. **实践目标**：亲眼看到每一级正则各自「吃掉」什么，最终与官方 `normalize_text` 的输出逐字符一致。
2. **操作步骤**：先跑一段不依赖任何第三方库的「分步复刻」，再与真函数对照（示例代码）：

   ```python
   # 示例代码：第一步，分步复刻流水线（只用 re/unicodedata，无需安装）
   import re, unicodedata

   sample = "“花引号”和’单引号‘ —— **粗体** 与 *斜体* <br> ＿全角下划线＿ µ 3−1"

   steps = [
       ("1 <br>→空格",      lambda s: re.sub(r"<br/?>", " ", s)),
       ("2 去成对**粗体**",  lambda s: re.sub(r"\*\*(.*?)\*\*", r"\1", s)),
       ("3 去成对__粗体__",  lambda s: re.sub(r"__(.*?)__", r"\1", s)),
       ("4 去<b>/<i>标签",   lambda s: re.sub(r"</?b>", "", re.sub(r"</?i>", "", s))),
       ("5 通用成对标记",    lambda s: re.sub(r"(\*|_)(.*?)\1", r"\2",
                                  re.sub(r"(\*\*|__)(.*?)\1", r"\2", s))),  # 内层先执行：先粗体对、后斜体，与源码 L64-L65 同序
       ("6 空白归一",        lambda s: re.sub(r"\s+", " ", s)),
       ("7 NFC",            lambda s: unicodedata.normalize("NFC", s)),
   ]

   s = sample
   print("0 原始输入:", s)
   for name, fn in steps:
       s = fn(s)
       print(name + ":", s)

   replacements = {"‘": "'", "’": "'", "‚": "'", "“": '"', "”": '"', "„": '"',
                   "＿": "_", "–": "-", "—": "-", "‑": "-", "‒": "-", "−": "-",
                   "µ": "μ"}
   for k, v in replacements.items():
       s = s.replace(k, v)
   print("8 花哨字符映射:", s)

   # 第二步：与官方实现对照（需要 pip install -e .[bench]）
   from olmocr.bench.tests import normalize_text
   official = normalize_text(sample)
   print("官方结果:      ", official)
   print("逐字符一致:", s == official)
   ```

3. **需要观察的现象**：
   - 第 1 步后 `<br>` 消失；第 2/5 步后 `**粗体**`、`*斜体*` 的标记符号消失但文字保留；注意第 5 步的 `(\*|_)(.*?)\1` 字符类只认 ASCII `_`，**不会碰全角 `＿`**——`＿ → _` 的映射要等到第 8 步字典才发生，同理 `3−1` 里的 `−`（U+2212）也是第 8 步才变 `-`；
   - 第 6 步后所有换行/多空格变成单空格；第 7 步 NFC 对本例可能看不出变化（输入已是合成形式）；第 8 步后弯引号变直引号、长横线变 `-`、`µ` 变 `μ`。
4. **预期结果**：复刻版输出与官方 `normalize_text(sample)` 逐字符相同（最后一行打印 `True`）。分步顺序不同（例如把空白归一提前）时两者会不一致——这能帮你体会「顺序即语义」。具体每步的中间字符串请以本地实际打印为准（待本地验证）。
5. 若第 8 步对照不一致，优先检查你是否漏掉了 `‚`、`„`、`‑`、`‒` 这些冷门变体（它们的视觉差异极小，容易漏抄）。

#### 4.3.5 小练习与答案

**练习 1**：`normalize_text("max_diffs_count")` 的输出是什么？这个「副作用」为什么不会伤害评测？

**答案**：输出 `maxdiffscount`。第 5 步的通用成对规则 `(\*|_)(.*?)\1` 把 `_diffs_` 当成斜体标记剥掉了下划线（而只有一个下划线的 `max_diffs` 不受影响——单个 `_` 找不到配对）。它无害的原因是本模块开头强调的不变量：**查询文本在 `__post_init__` 里也过同一遍 `normalize_text`**（如 [olmocr/bench/tests.py:L146](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L146)），两侧同样变形，匹配依然成立。请本地运行验证（待本地验证）。

**练习 2**：为什么 `Hello<br>everyone` 和 `Hello\neveryone` 归一化后相等？

**答案**：`<br>` 先被替换成空格，随后 `\s+` 把空格/换行一律压成单个空格，两条路径殊途同归。官方测试 [tests/test_tests.py:L54-L57](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_tests.py#L54-L57) 正是这么断言的。

**练习 3**：`＿`（全角下划线）与 `_` 码位不同，为什么字典里还要专门放一条 `＿ → _`？

**答案**：正则只认 ASCII `_`，全角 `＿` 不参与斜体剥除；但 PDF（尤其中日韩文档与表格下划线）里常见全角变体，若不映射，模型输出 `＿x＿` 而规则写 `_x_` 时会字符串不等。[olmocr/bench/tests.py:L74](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L74) 把它与五种横线变体、六种引号变体放进同一张映射表，一并拉平。

### 4.4 八种测试类型逐个精读

#### 4.4.1 概念说明

八种类型解决四类问题：

1. **内容对不对**（present / absent）：一句话应当出现/不应当出现。absent 主要用于页眉页脚过滤能力。
2. **顺序对不对**（order / footnote）：块间先后关系（多栏阅读顺序、脚注标记与正文的关系）。
3. **结构对不对**（table / format）：表格单元格的邻接关系、文字的粗体/标题/斜体格式。
4. **输出质量底线**（baseline / math）：非空、不重复、不乱码；公式渲染等价。

它们共享两个设计手段：**模糊匹配容忍转录细节差异**（`max_diffs` 编辑预算），以及**「存在任意一处满足即可」**（不挑位置、不挑表格、不挑匹配对）——这正是 4.1 说的「合法转写可以有很多种」在算法层的落实。

#### 4.4.2 核心流程

八种类型的判定要点一览：

| 类型 | 子类 | 校验内容 | 匹配机制 | 特色参数 |
| --- | --- | --- | --- | --- |
| present | TextPresenceTest | 句子出现在页面上 | `fuzz.partial_ratio` ≥ threshold | `case_sensitive`、`first_n`/`last_n` 限定首尾窗口 |
| absent | TextPresenceTest | 句子**不**出现（页眉页脚过滤） | 同上，方向相反 | 同上 |
| order | TextOrderTest | before 文出现在 after 文之前（任意一对即可） | `find_near_matches`（Levenshtein 界内） | `max_diffs` 不得超过两串长度的一半 |
| table | TableTest | 某单元格存在且其上/下/左/右/行头/列头邻居符合预期 | 解析出全部表格后逐格 `fuzz.ratio` | `top_heading`/`left_heading` 依赖 rowspan/colspan，只有 HTML 表格能满足 |
| math | MathTest | 页面某公式与参考公式**渲染等价** | KaTeX 渲染成图再比较 | 精确字符串命中可跳过渲染 |
| format | FormatTest | 某文字带指定格式（heading/bold/italic） | 先在**原始内容**上抽取格式片段，再归一化比对 | 只支持三种格式 |
| baseline | BaselineTest | 空白页/非空/不无限重复/无违禁字符 | 直接检查 | `max_length`（空白页上限）、`max_repeats` |
| footnote | FootnoteTest | 脚注标记以三种形态之一出现，且前后文本符合预期 | 标记正则 + 前后 200 字符窗口模糊比对 | `appears_before_marker`/`appears_after_marker` |

通用阈值公式（present/format/table/footnote 共用思路）：

\[ \text{threshold} = 1 - \frac{\text{max\_diffs}}{\text{len(参考串)}} \]

`max_diffs = 0` 时 threshold 为 1.0，即要求精确匹配；`max_diffs = 2`、参考串长 121 时约为 0.983，即容忍约两个编辑距离。

#### 4.4.3 源码精读

**present / absent —— TextPresenceTest**。[olmocr/bench/tests.py:L142-L148](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L142-L148) 在构造时校验 type 并对 `text` 预归一化；[olmocr/bench/tests.py:L150-L169](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L150-L169) 是运行主体：先 `normalize_text(md_content)`，可选小写化，再按 `first_n`/`last_n` 截取首尾窗口（页眉页脚类断言只在该窗口内找），随后按公式算 threshold、用 `fuzz.partial_ratio` 得到 0~1 的最佳匹配率。[olmocr/bench/tests.py:L171-L182](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L171-L182) 给出双向判定：present 要求 `best_ratio >= threshold`，absent 要求 `best_ratio < threshold`（即「以该置信度找不到」才算过）。

**order —— TextOrderTest**。[olmocr/bench/tests.py:L208-L209](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L208-L209) 限定 `max_diffs` 不得超过 before/after 两串长度的一半（近似搜索文本太短会失真）。[olmocr/bench/tests.py:L211-L226](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L211-L226) 用 `find_near_matches(..., max_l_dist=self.max_diffs)` 分别找两段文本的全部近似命中，然后**双重循环任意配对**：只要存在一对「before 的起点 < after 的起点」就通过。这就是「两篇文章可以换序、文章内部顺序必须对」在算法上的样子。

**table —— TableTest**。字段在 [olmocr/bench/tests.py:L347-L360](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L347-L360)：目标 `cell` 必须存在，可选的 `up/down/left/right` 约束紧邻格，`top_heading/left_heading` 约束「一路向上/向左的表头」。[olmocr/bench/tests.py:L395-L404](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L395-L404) 计算 threshold（下限 0.5）并把 Markdown 与 HTML 表格都解析进候选（可用 `ignore_markdown_tables` 关掉前者）。[olmocr/bench/tests.py:L411-L422](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L411-L422) 对每个表格的每个单元格做 `fuzz.ratio` 模糊匹配找候选目标格；[olmocr/bench/tests.py:L425-L474](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L425-L474) 对每个候选格逐项检查邻居关系——由于 rowspan/colspan 的存在，「上/下/左/右」可能对应多个格子（关系表由 `table_parsing.py` 的 `TableData` 提供），**任一邻居满足即可**。bench README 特别注明（[olmocr/bench/README.md:L266](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/README.md#L266)）：部分测试依赖 rowspan/colspan 信息，只有 HTML 表格携带——所以只输出 Markdown 表格的系统在这一节拿不到满分，这是**有意为之**的能力区分。

**math —— MathTest**。[olmocr/bench/tests.py:L554-L564](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L554-L564) 在**构造时**就把参考公式用 KaTeX 渲染成图像存起来（`render_equation`，渲染失败直接拒绝这条规则）；[olmocr/bench/tests.py:L566-L590](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L566-L590) 用四组定界符正则（`\(...\)`、`\[...\]`、`$$...$$`、`$...$`，后两组美元符号定界的可用 `ignore_dollar_delimited` 关闭）从页面内容里抠出全部公式候选，且每抠出一类就从内容中移除，避免重复计数。[olmocr/bench/tests.py:L592-L608](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L592-L608) 是两条捷径：若某候选与参考公式**字符串完全相等**，直接通过（省掉昂贵的渲染）；否则按与参考的 `fuzz.ratio` 相似度**降序排序**候选（最像的先渲染），逐个渲染后用 `compare_rendered_equations` 做图像级比较。为什么不用字符串比较而要渲染比较？因为 `\frac{a}{b}` 与 `\dfrac{a}{b}`、空格与花括号差异都会让字符串不等但渲染结果相同（详见 u5-l3）。

**format —— FormatTest**。[olmocr/bench/tests.py:L243-L251](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L243-L251) 限定 type 与 format 取值（heading/bold/italic）。运行时**保留原始内容**（[olmocr/bench/tests.py:L257-L258](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L257-L258)），分别用正则抽取 Markdown 标题/HTML `<h1>`~`<h6>`（[L263-L275](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L263-L275)）、Markdown `**`/`__` 与 HTML `<b>`/`<strong>`（[L277-L291](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L277-L291)）、单星/单下划线斜体与 `<i>`/`<em>`（[L293-L308](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L293-L308)）——斜体正则带负向断言避免误吃粗体。抽完之后再对每个片段做 `normalize_text` 并与预归一化的目标做 `partial_ratio` 比对（[L310-L326](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L310-L326)）。「先提取、后归一」的顺序是这类测试的灵魂：normalize 会消灭格式标记，顺序反了就什么都测不到。失败消息还会附上页面上实际找到的同格式片段样本（[L329-L338](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L329-L338)），方便人工排查。

**baseline —— BaselineTest**。三种检查共用一个类，字段见 [olmocr/bench/tests.py:L493-L497](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L493-L497)：

- **空白页检查**（`max_length` 非空时启用）：统计字母数字字符数，超过上限即失败——「我们预期这页是空的，你却输出了这么多字」；`max_length_skips_image_alt_tags` 可先剥掉 `![alt](img)` 再计数（[L500-L512](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L500-L512)）。仓库自带的 [olmocr/bench/sample_data/blanks.jsonl:L1](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/sample_data/blanks.jsonl#L1) 就是一条 `max_length=10` 的空白页规则。
- **重复检测**：`RepeatDetector`（实现在 [olmocr/repeatdetect.py:L6-L44](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/repeatdetect.py#L6-L44)，对结尾 n-gram（\(n=1..5\)）**从后向前数连续非重叠重复次数**）任一尺寸超过 `max_repeats`（默认 30）即失败（[L517-L526](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L517-L526)）——这是抓「模型退化成复读机」的典型信号。源码注释坦承这条检查目前命中率不高（[L517-L519](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L517-L519)），也许未来重构为综合「文本质量」测试。
- **违禁字符**：正则匹配 CJK 汉字/平假名/片假名与四段 emoji 区（[L528-L543](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L528-L543)），命中即失败。本基准的文档以英文为主，输出整段 CJK 或 emoji 通常意味着模型产生了幻觉（此为笔者的解读，源码未写明动机）。

另外，整卷运行时 benchmark 会**自动**给每个没有 baseline 测试的 PDF 补一条（[olmocr/bench/benchmark.py:L242-L244](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/benchmark.py#L242-L244)）——这就是成绩表里 Base 列的来源，细节留给 u5-l2。

**footnote —— FootnoteTest**。脚注标记接受三种形态（[olmocr/bench/tests.py:L655-L690](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L655-L690)）：Markdown 引用 `[^1]`（但**排除**定义式 `[^1]:`，[L669-L672](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L669-L672)）、HTML 上标 `<sup>1</sup>`（[L674-L677](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L674-L677)）、Unicode 上标字符 `¹²³…`（仅当 marker 全为数字，[L679-L686](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L679-L686)）。三种都找不到即失败；若规则还带 `appears_before_marker` / `appears_after_marker`，则在标记前后各 200 字符的窗口内做「清洗后模糊比对」——清洗函数（[L696-L699](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L696-L699)）只留字母数字并小写，再取约两倍目标长度的切片做 `partial_ratio`（前后向分别在 [L701-L725](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L701-L725) 与 [L727-L751](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L727-L751)）。

最后说明样例覆盖度：仓库自带的 [dataset.jsonl](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/sample_data/dataset.jsonl) 共 99 条规则，只覆盖 present(30)、absent(24)、order(13)、table(20)、math(12) 五类；baseline 在 blanks.jsonl 有一条；**format 与 footnote 不在仓库样例里**（bench README 的 Test classes 清单也未收录它们，文档滞后于代码），这两类的行为示例可看官方单测 [tests/test_tests.py:L1865-L1895](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_tests.py#L1865-L1895)（其中给了一条可直接运行的脚注样例：`[^2]` 引用形态通过判定）。

#### 4.4.4 代码实践

1. **实践目标**：构造「能通过」与「不能通过」两种页面内容，亲手验证 present/absent 的双向判定与 baseline 的三种失败模式。
2. **操作步骤**（示例代码，接 4.2 已装好的环境，在仓库根目录运行）：

   ```python
   # 示例代码
   from olmocr.bench.tests import BaselineTest, load_single_test

   # ---- present / absent 双向实验 ----
   with open("olmocr/bench/sample_data/dataset.jsonl") as f:
       lines = [l for l in f if l.strip()]

   present = load_single_test(lines[0])   # multi_column_miss_00，type=present
   absent  = load_single_test(lines[4])    # multi_column_miss_04，type=absent

   passage = "Corporate social responsibility and the tobacco industry: hope or hype? 是正文。"
   watermark = "Downloaded from http://tobaccocontrol.bmj.com/"

   print("present 找得到:", present.run(passage))
   print("present 找不到:", present.run("完全无关的内容。"))
   print("absent 页面干净:", absent.run(passage))
   print("absent 页面带水印:", absent.run(watermark + " " + passage))

   # ---- baseline 三种失败模式 ----
   base = BaselineTest(pdf="x.pdf", page=1, id="b0", type="baseline")
   print("正常文本:", base.run("This page contains regular text, 42 numbers, and punctuation."))
   print("无字母数字:", base.run("!!!! ---- ****"))
   print("复读机文本:", base.run("word " * 40))
   print("违禁字符:", base.run("你好世界，这是一段测试文本。"))
   ```

   另外单独体验一下重复检测器（它不在 `bench` extra 里，属主包公共模块）：

   ```python
   # 示例代码
   from olmocr.repeatdetect import RepeatDetector
   d = RepeatDetector(max_ngram_size=5)
   d.add_letters("word " * 40)
   print(d.ngram_repeats())   # 列表下标 i 是 (i+1)-gram 的结尾连续重复次数
   ```

3. **需要观察的现象**：
   - present 在含目标句的内容上返回 `(True, "")`，在无关内容上返回 `(False, "Expected '...' with threshold 1.0 but best match ratio was ...")`；
   - absent 在干净页面通过、在含水印的页面上**失败**（说明水印被找到了，即 OCR 系统该过滤而没过滤）；
   - baseline 四次调用中：正常文本通过；`!!!! ---- ****` 因没有字母数字字符失败；`"word " * 40` 的 5-gram 结尾重复达到 40 次、超过默认 `max_repeats=30` 而失败；中文文本因命中 CJK 违禁字符区失败；
   - `RepeatDetector.ngram_repeats()` 返回长度为 5 的列表，其中某个尺寸的计数是 40，其余尺寸较小。
4. **预期结果**：以上行为都对应 4.4.3 引用的源码分支；具体失败消息文本以本地输出为准（待本地验证）。失败消息里会带上「期望串前 40 个字符 + 实际匹配率」，这正是 bench README 承诺的「失败时要能看出怎么才能通过」。
5. 想试 math 类型的话需要先执行 `playwright install chromium`（[olmocr/bench/README.md:L289-L290](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/README.md#L289-L290)），因为 MathTest **构造时**就要渲染参考公式（[olmocr/bench/tests.py:L561](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L561)）；KaTeX 的 js/css 资产已随包分发（见 [pyproject.toml:L145-L146](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/pyproject.toml#L145-L146) 的包数据声明）。

#### 4.4.5 小练习与答案

**练习 1**：`max_diffs=0` 时 present 测试如何判定？这意味着什么？

**答案**：threshold = 1.0，`fuzz.partial_ratio` 必须等于 100，即归一化（+可选小写化）后的查询串必须是页面内容的**精确子串**。样例集中大多数 present 规则就是这种严格模式；只有像 [dataset.jsonl:L3](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/sample_data/dataset.jsonl#L3) 那样带 `"max_diffs": 2` 的规则才容忍少量转录差异（threshold = 1 − 2/121 ≈ 0.983）。

**练习 2**：order 测试为什么用「任意一对 before/after 命中满足先后即可」，而不是要求所有命中都满足？

**答案**：一份报纸版面有多篇文章，正确的转写允许文章之间换序（bench README 用这个例子解释为什么不用编辑距离），但文章**内部**的阅读顺序不能乱。双重循环任取一对（[olmocr/bench/tests.py:L222-L226](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L222-L226)）恰好表达「存在一种合法阅读顺序」。

**练习 3**：如果 FormatTest 先对整页 `normalize_text` 再抽格式片段，会发生什么？

**答案**：什么都抽不到。normalize 的第 2~5 步会把 `**`、`__`、`<b>`、`<i>` 等标记全部剥掉、第 6 步把空白压平——而格式标记正是 FormatTest 要校验的对象。所以它在原始内容上抽取片段、之后只对片段与目标做归一化比对（[olmocr/bench/tests.py:L257-L326](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L257-L326)）。这也解释了 4.3.1 说的分工边界：normalize 服务内容断言，格式断言必须「先提取、后归一」。

### 4.5 load_single_test 与 load_tests：从 JSONL 到可执行测试对象

#### 4.5.1 概念说明

规则在磁盘上是 JSONL，在内存里是测试对象。把前者变成后者的函数只有两个：

- `load_single_test(data)`：一行 JSON（字符串或字典）→ 一个测试对象。这是 GRPO 训练（单元 6）在奖励函数里也会用的入口，也是「灵魂边」的具体形态。
- `load_tests(jsonl_file)`：整个文件 → 测试对象列表，供 benchmark 全量运行。

设计上有三个值得注意的点：

1. **类型分发靠字典直传**：`TextPresenceTest(**data)` 把整行 JSON 的键作为关键字参数直接展开。这意味着 JSONL 的 schema 与 dataclass 字段**必须一一对应**——多一个字段、少一个必填字段都会在构造时 TypeError。数据格式由代码结构单方面决定，没有中间转换层。
2. **校验与预处理在构造期完成**：`__post_init__` 里做类型校验、查询文本归一化、MathTest 参考公式渲染。**加载即校验**，坏规则在加载阶段就炸出来，不会混到跑分阶段。
3. **并行加载 + 唯一 id 检查**：MathTest 的构造要跑无头浏览器渲染，较慢，所以按行并行；所有测试靠全局唯一 `id` 定位，加载完查重。

#### 4.5.2 核心流程

```text
load_single_test(data)
  data 为字符串 → json.loads
  取 data["type"] 分发（8 个值 → 7 个子类，未知值抛 ValidationError）
  子类(**data) 构造 → __post_init__ 公共校验 + 专属校验 + 预处理
  返回测试对象

load_tests(jsonl_file)
  逐行编号读入 → ThreadPoolExecutor(min(CPU数, 64)) 并行逐行 load_single_test
  空行跳过；解析/校验错误打印行号后原样上抛
  全部完成后检查 id 重复，重复抛 ValidationError
  返回测试对象列表（完成顺序，无需保序——每条规则自带 pdf/page/id，彼此独立）

save_tests(tests, jsonl_file)
  asdict(test) → json.dumps → 逐行写回（与 load 构成往返）
```

#### 4.5.3 源码精读

[olmocr/bench/tests.py:L766-L806](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L766-L806) 是 `load_single_test`：先处理字符串输入（剥空白、`json.loads`，[L781-L785](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L781-L785)），再按 `data.get("type")` 走八路的分发（[L788-L804](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L788-L804)），未知类型抛 `ValidationError`。注意 present 与 absent 在这里合流到同一个 `TextPresenceTest`。

[olmocr/bench/tests.py:L809-L867](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L809-L867) 是 `load_tests`：内部函数先剥空白跳过空行（样例文件就用空行给不同 PDF 的规则组分隔），错误处理区分 JSON 解析错误、校验错误与意外错误，**都带行号打印再上抛**（[L820-L841](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L820-L841)）；[L849-L858](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L849-L858) 用 `ThreadPoolExecutor(max_workers=min(os.cpu_count() or 1, 64))` 并行处理、`tqdm` 显示进度；[L860-L865](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L860-L865) 在最后做全局 id 查重。

[olmocr/bench/tests.py:L870-L880](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L870-L880) 是 `save_tests`：`dataclasses.asdict` 展平对象后 `json.dumps` 逐行写出，与 `load_tests` 构成完整的序列化往返（数据标注工具 review_app 编辑后保存用的就是这条路）。

样例文件的组织值得看一眼：[dataset.jsonl](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/sample_data/dataset.jsonl) 的第 1 行是最简单的 present 规则；[L3](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/sample_data/dataset.jsonl#L3) 展示 `max_diffs`；[L5](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/sample_data/dataset.jsonl#L5) 是 absent；[L7](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/sample_data/dataset.jsonl#L7) 是 order（before/after 双文本）；[L40-L45](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/sample_data/dataset.jsonl#L40-L45) 是 table（`cell` + 方向邻居 + `top_heading`）；[L68](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/sample_data/dataset.jsonl#L68) 是 math（LaTeX 字符串，注意 JSON 转义 `\\pi`）。

#### 4.5.4 代码实践（本讲核心实践二）

1. **实践目标**：从样例集中加载五种类型的规则各一条，打印其数据类与关键参数，并**用一句话描述每条规则的判定方式**；再手工给其中一条喂内容跑 `run()`。
2. **操作步骤**（示例代码，在仓库根目录运行）：

   ```python
   # 示例代码
   import json
   from olmocr.bench.tests import load_single_test

   TARGET = {"multi_column_miss_00", "multi_column_miss_02", "multi_column_miss_04",
             "multi_column_miss_10", "olmo2-pg4_table05"}   # 五种类型各一条，不含 math

   loaded = []
   with open("olmocr/bench/sample_data/dataset.jsonl") as f:
       for line in f:
           if not line.strip():
               continue
           if json.loads(line)["id"] in TARGET:
               t = load_single_test(line)
               loaded.append(t)
               print(f"{t.id:25s} 类型={t.type:8s} 子类={type(t).__name__:18s} max_diffs={t.max_diffs}")

   # 挑一条 present 规则，手工构造内容验证判定
   t = next(x for x in loaded if x.id == "multi_column_miss_02")
   md = open("olmocr/bench/sample_data/olmocr_pipeline/multi_column_miss_pg1_repeat1.md").read()
   print("对 olmocr 真实输出运行:", t.run(md))
   ```

   注意这里刻意**避开了 math 规则**：`load_single_test` 一条 math 就会在构造期触发 KaTeX 渲染，没装 chromium 会直接报错（对应 4.4 的说明）。
3. **需要观察的现象**：
   - 五条规则被加载成三种子类对象：`TextPresenceTest`（两条 present 加一条 absent，共三条）、`TextOrderTest`、`TableTest`；
   - `multi_column_miss_02` 与 `multi_column_miss_10` 的 `max_diffs` 是 2（JSONL 里带了该字段），其余三条是默认值 0；
   - 最后一步把规则对 olmocr 的**真实输出文件**运行——这个文件名 `multi_column_miss_pg1_repeat1.md` 正是 benchmark 约定的 `{pdf名}_pg{页}_repeat{次数}.md` 命名。
4. **预期结果**：五条加载全部成功；对真实输出的判定结果可能是 `(True, "")` 也可能是 `(False, ...)`——**两种结果都有教学价值**：失败时读返回的 explanation（含期望串与实际匹配率），对照 4.4 的机制说明定位差异来源。该 PDF 的名字 `multi_column_miss` 暗示它曾被 olmOCR 在多栏版面上处理失败过，具体通过与否待本地验证。
5. 把你给每条规则写下的「一句话判定描述」和 4.4.2 的表格逐行核对，修正理解偏差。

#### 4.5.5 小练习与答案

**练习 1**：如果给 `load_single_test` 的 JSON 行里多写一个 dataclass 没有的字段（比如 `"foo": 1`），会发生什么？

**答案**：`TextPresenceTest(**data)` 之类的构造直接抛 `TypeError: __init__() got an unexpected keyword argument 'foo'`。因为分发用的是字典直传，schema 完全由 dataclass 字段决定；缺必填字段（如 TableTest 缺 `cell`）同样 TypeError。这是「数据格式跟代码走」的取舍。

**练习 2**：`load_tests` 为什么最后要查 id 重复？为什么并行加载是安全的？

**答案**：id 是全流程的唯一键——失败报告、`--output_failed` 输出、HTML 报告定位都靠它；重复会让统计与归因错乱（[olmocr/bench/tests.py:L860-L865](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L860-L865)）。并行安全是因为每行规则的反序列化完全独立、无共享可变状态（唯一的跨行检查——查重——放在全部完成之后）；结果列表的顺序是完成顺序，但每条规则自带 pdf/page/id，顺序无关紧要。

**练习 3**：为什么 `load_tests` 要用线程池而不是直接循环？

**答案**：MathTest 的 `__post_init__` 会调 `render_equation` 走无头浏览器渲染参考公式（[olmocr/bench/tests.py:L561](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L561)），是加载阶段最贵的操作；7000+ 条规则里公式类占相当比例，按行并行（最多 64 线程）能显著缩短加载时间。渲染本身也带 sqlite 缓存（见 [olmocr/bench/katex/render.py:L1-L9](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py#L1-L9) 的模块说明），重复公式不必重渲。

## 5. 综合实践

**任务：给 `sample_data` 写一个迷你评分器——亲手复现 benchmark 的核心循环。**

u5-l2 会精读的 [olmocr/bench/benchmark.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/benchmark.py) 做的事情，本质就是本讲各模块的串接：加载规则 → 按 `{pdf名}_pg{页}_repeat{次数}.md` 找候选输出 → 逐条 `run()` → 汇总通过率。我们先自己拼一个只覆盖四种类型（present/absent/order/table，全部无需浏览器）的最小版本，跑仓库自带的样例集，看看 olmocr 自己的输出能拿多少分。

1. **实践目标**：把 4.3（归一化）、4.4（判定）、4.5（加载）三块知识串成一个可运行的闭环；对「单元测试式评测」获得量化体感。
2. **操作步骤**（示例代码，在仓库根目录运行）：

   ```python
   # 示例代码：mini_bench.py
   import glob, json, os
   from collections import defaultdict
   from olmocr.bench.tests import load_single_test

   DATA = "olmocr/bench/sample_data"
   CAND = os.path.join(DATA, "olmocr_pipeline")

   tests = []
   with open(os.path.join(DATA, "dataset.jsonl")) as f:
       for line in f:
           if not line.strip():
               continue
           d = json.loads(line)
           if d.get("type") == "math":
               continue  # MathTest 构造期需要 KaTeX 渲染，本迷你版先跳过（见 4.4）
           tests.append(load_single_test(line))

   stats = defaultdict(lambda: [0.0, 0])   # type -> [累计分, 条数]
   for t in tests:
       base = os.path.splitext(t.pdf)[0]
       md_files = glob.glob(os.path.join(CAND, base + f"_pg{t.page}_repeat*.md"))
       if not md_files:
           print(f"跳过 {t.id}: 没有候选输出 {base}_pg{t.page}_repeat*.md")
           continue
       scores = []
       for md_file in md_files:            # 多次 repeat 采样取平均，与 benchmark.py 同思路
           with open(md_file) as fh:
               ok, reason = t.run(fh.read())
           scores.append(1.0 if ok else 0.0)
           if not ok:
               print(f"  失败 {t.id}: {reason[:90]}")
       stats[t.type][0] += sum(scores) / len(scores)
       stats[t.type][1] += 1

   print()
   for typ, (score, n) in sorted(stats.items()):
       print(f"{typ:8s}: {score / n * 100:5.1f}%  (共 {n} 条)")
   overall = sum(s for s, _ in stats.values()) / sum(n for _, n in stats.values())
   print(f"迷你总分(present/absent/order/table): {overall * 100:.1f}%")
   ```

3. **需要观察的现象**：
   - 「跳过」提示集中出现在引用 `headers_footers/` 子目录 PDF 的规则上——那些候选输出在 `olmocr_pipeline/headers_footers/` 子目录里，本迷你版的平铺 glob 找不到（可作为扩展练习修复）；
   - 失败消息里能看到期望串、threshold、实际匹配率（present/absent）、或者「哪个邻居格不匹配」（table）——每条失败都可解释；
   - 再把 `blanks.jsonl` 的那条 baseline 规则也加载进来，对 `blank_book_pg1_pg1_repeat1.md` 运行，看空白页检查是否通过。
4. **预期结果**：会得到一个按类型分解的迷你分数表。**不要**期望满分——样例集里 `multi_column_miss`、`mathfuncs_colswitch` 这类名字本身就是「曾经的失败案例档案」，个别规则失败是设计预期。具体的分数与失败清单待本地验证，请记录你的实际数字，u5-l2 用官方 `python -m olmocr.bench.benchmark --dir` 重跑同一目录时可以对照（官方版还会给出 bootstrap 置信区间与 HTML 报告）。
5. 想让 mini 版支持 math 类型：先 `playwright install chromium`，把循环里跳过 math 的 `continue` 删掉即可（KaTeX 资产随包分发，无需额外下载）。

## 6. 本讲小结

- olmOCR-Bench 放弃「全文比对 + 编辑距离」，改为对每页写**简单、无歧义、机器可校验**的事实断言，每条 pass/fail——像单元测试一样评测 OCR；多文章换序不罚分（order 只要求「存在一对先后关系」），公式 x/y 互换必罚（math 按渲染等价判定）。
- 八种测试类型共用 `BasePDFTest` 骨架（pdf/page/id/type/max_diffs）+ 模板方法模式：`__post_init__` 构造期完成校验与预处理（含 MathTest 的 KaTeX 预渲染），`run(md) -> (bool, 原因)` 是统一判定接口。
- `normalize_text` 是断言公平性的基石：`<br>`、粗斜体标记、空白、NFC、花哨字符五级流水线把「表面形态多样性」压平；其无害性的根源是**同一条变换作用于查询串与内容两侧**。FormatTest 是唯一例外——它要测的正是被 normalize 剥掉的格式，所以必须「先提取、后归一」。
- 模糊判定统一使用编辑预算：\(\text{threshold} = 1 - \frac{\text{max\_diffs}}{\text{len(参考串)}}\)，`max_diffs=0` 即精确匹配；present/absent 用 `partial_ratio`，order 用 `find_near_matches`，table 在行列关系图上做逐格比对。
- `load_single_test` 用 `TestClass(**data)` 的字典直传实现类型分发——JSONL schema 与 dataclass 字段严格一一对应；`load_tests` 并行加载（MathTest 渲染慢）+ 全局 id 查重；GRPO 训练的奖励函数复用的正是这个入口。
- 仓库自带 `sample_data/` 只覆盖五种类型 + 一条 baseline；format/footnote 的权威行为示例在 `tests/test_tests.py`。

## 7. 下一步学习建议

- **下一讲（u5-l2）**：精读 [olmocr/bench/benchmark.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/benchmark.py) 的 `evaluate_candidate`：`_pg{page}_repeat{repeat}.md` 的匹配与多次采样平均、per-JSONL 两级评分聚合、bootstrap 置信区间，以及 [olmocr/bench/report.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/report.py) 的 HTML 报告。本讲综合实践写的迷你评分器就是它的缩影，届时逐块替换成官方实现即可。
- **再下一讲（u5-l3）**：两个最硬核的校验器内部——[olmocr/bench/katex/render.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py) 的公式渲染与图像相似度比较、[olmocr/bench/table_parsing.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/table_parsing.py) 的 rowspan/colspan 行列关系图。
- 想预看 bench 在训练侧的用法，可先浏览 [tests/test_grpo.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_grpo.py)（单元 6 的 u6-l3 会精读 `grpo_train.py` 里 `load_single_test` + `overall_reward` 的奖励闭环）。
- 动手加深：给综合实践的 mini 评分器补上 `headers_footers/` 子目录支持与 math 类型支持，然后先 `playwright install chromium`（样例集中含 math 规则，官方运行器加载它们时就要渲染），再跑官方 `python -m olmocr.bench.benchmark --dir ./olmocr/bench/sample_data` 对照结果（bench README 的运行说明见 [olmocr/bench/README.md:L297-L311](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/README.md#L297-L311)）。
