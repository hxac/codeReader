# olmOCR-Bench（一）：像单元测试一样评测 OCR

## 1. 本讲目标

从本讲开始，我们进入 olmOCR 仓库中最有特色的一个子包：`olmocr/bench`（olmOCR-Bench）。在第 1 单元里你已经见过 README 中那张各 OCR 工具的对比表，本讲要回答的问题是：**这些分数到底是怎么算出来的？**

学完本讲，你应该能够：

1. 说清 olmOCR-Bench 为什么放弃编辑距离这类「软指标」，改用「一条事实 = 一条断言」的单元测试式评测；
2. 列举 `TestType` 枚举的八种测试类型（baseline / present / absent / order / table / math / format / footnote），说出每种断言什么、JSONL 里有哪些专有字段、判定逻辑是什么；
3. 手写复刻 `normalize_text` 的多级规范化流水线，并解释每一步为什么存在、为什么**顺序敏感**；
4. 会用 `load_single_test` 把 `dataset.jsonl` 里的一行变成可执行的测试对象，亲自调用它的 `run()` 观察判定结果；会用 `load_tests` 批量加载整个测试套件。

## 2. 前置知识

本讲用到的概念都不复杂，先用人话过一遍：

- **单元测试与断言**：软件开发中，对一个最小功能单元写「给定输入 → 期望输出」的检查，如 `assert add(1, 2) == 3`。olmOCR-Bench 的核心思想就是把这套东西搬到 OCR 质量评估上：对每个 PDF 页面写若干条**机器可校验的事实**，转换结果满足全部事实才算通过。
- **OCR 输出的形态**：在单元 2 你已经看到，olmOCR 流水线最终把每一页 PDF 变成一段 Markdown 文本。评测就是「拿一段 Markdown 文本，检查关于这页纸内容的若干事实」。
- **编辑距离 / Levenshtein 距离**：把字符串 A 变成 B 所需的最少单字符编辑（增、删、改）次数。传统 OCR 评测常拿模型输出与人工转录算编辑距离，本讲会解释 olmOCR-Bench 为什么拒绝这种方式。
- **模糊匹配的两个工具**（bench 的判定引擎都建立在这两个库上）：
  - `rapidfuzz.fuzz.partial_ratio(短查询, 长文本)`：在长文本中为短查询寻找**最佳对齐片段**，返回 0~100 的相似度。直觉：「查询是否（近似地）出现在长文本的某个地方」。
  - `fuzzysearch.find_near_matches(模式, 长文本, max_l_dist=k)`：找出长文本中所有与模式的 Levenshtein 距离不超过 k 的出现位置，返回带 `start`/`end` 坐标的匹配列表。直觉：「模式近似出现在哪里」。
- **dataclass 与 `__post_init__`**：Python 的 `@dataclass` 让你用声明字段的方式定义类；对象构造完成后会立即调用 `__post_init__`，常用于参数校验和预处理。本讲的每一种测试都是一个 dataclass，**构造即校验**。
- **JSONL**：每行一个独立 JSON 对象的文本文件。olmOCR-Bench 的测试套件就是一堆 JSONL 文件。

运行本讲代码的环境提醒（呼应 u1-l2 的 extras 体系）：轻量安装 `pip install olmocr` **不含** bench 依赖，`from olmocr.bench.tests import ...` 会因为缺 `fuzzysearch` 等包而失败。实践前请按 [olmocr/bench/README.md:278-293](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/README.md#L278-L293) 在仓库根目录执行 `pip install -e .[bench]`（bench extras 的清单见 [pyproject.toml:92-106](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/pyproject.toml#L92-L106)）。其中 `math` 类型的测试构造时就要用 KaTeX 渲染公式，还需要一次性执行 `playwright install chromium` 装无头浏览器。

## 3. 本讲源码地图

| 文件 | 角色 |
| --- | --- |
| [olmocr/bench/tests.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py) | 本讲主战场，约 880 行：两个枚举（`TestType`/`TestChecked`）、`normalize_text`、1 个基类 + 7 个测试类、`load_single_test`/`load_tests`/`save_tests` |
| [olmocr/bench/README.md](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/README.md) | 设计哲学、七类文档的来源策略、评测原则清单 |
| [olmocr/bench/sample_data/dataset.jsonl](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/sample_data/dataset.jsonl) | 116 行迷你测试集（覆盖 present/absent/order/table/math 五种类型），是完整基准的缩影 |
| [olmocr/bench/sample_data/blanks.jsonl](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/sample_data/blanks.jsonl) | 1 条 `baseline` 空白页测试 |
| [olmocr/bench/sample_data/pdfs/](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/sample_data/pdfs) | 被测的样例 PDF（单页文件） |
| [olmocr/bench/sample_data/olmocr_pipeline/](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/sample_data/olmocr_pipeline) | 参考输出，命名形如 `{pdf主名}_pg{页号}_repeat{重复序号}.md` |
| [tests/test_tests.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_tests.py) | **对评测框架本身写的单元测试**（评测器也需要被评测），非常适合对照阅读 |

`tests.py` 还会引用两个「判定引擎」，本讲只认识它们的接口，留到 u5-l3 精读：

- `olmocr/bench/table_parsing.py`：把 Markdown / HTML 表格解析成带行列关系的结构（`table` 类型用）；
- `olmocr/bench/katex/render.py`：用无头浏览器 + KaTeX 把 LaTeX 渲染成可比较的结构（`math` 类型用）。

**谁在消费 tests.py**（这是理解本讲价值的关键）：`benchmark.py`（下一讲的评分主程序，见 [olmocr/bench/benchmark.py:29](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/benchmark.py#L29)）；`bench/miners/` 下一系列用 LLM 生成测试的挖掘脚本；`olmocr/train/grpo_train.py`——olmOCR-2 的强化学习**把测试通过率直接当奖励函数**（[olmocr/train/grpo_train.py:577-578](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L577-L578)，u6-l3 精读）；`olmocr/synth/mine_html_templates.py`（合成数据自检，u7-l2）。也就是说，学会本讲的测试类型，等于同时看懂了「评测怎么算分」和「RL 奖励怎么算」两件事的地基。

## 4. 核心概念与源码讲解

### 4.1 设计哲学：把「OCR 好不好」翻译成「事实断言」

#### 4.1.1 概念说明

OCR 评测的传统做法是：找人工转录的「标准答案」，拿模型输出和它算编辑距离或相似度。olmOCR-Bench 明确拒绝这条路，[olmocr/bench/README.md:8-10](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/README.md#L8-L10) 给出了两段关键陈述：

> Our intention is that each "fact" is very simple, unambiguous, and machine-checkable, similar to a unit test.
>
> We stay away from soft metrics like edit distance comparisons, because they may assign lower scores for parses of the document that differ from the reference, but may in fact still be correct.

编辑距离作为 OCR 指标有两个**方向恰好相反**的毛病：

1. **惩罚了其实正确的输出**：一页报纸上有两篇独立文章，任何 OCR 都应把每篇文章内部排好，但两篇的先后次序本无所谓。与固定参考答案逐字符比对，交换次序会产生巨大的编辑距离，但输出其实是可接受的。
2. **放过了其实错误的输出**：公式里 \( x \) 与 \( y \) 互换（如分子分母颠倒），语义完全崩塌，但在编辑距离里只是「一处小差异」。

所以 bench 的做法是：对每页 PDF 写一批**简单、无歧义、机器可校验的事实**，比如「这句话必须出现在页面上」「页脚的下载水印必须不出现」「标题 A 在段落 B 之前」「表格里 3.32T 的左边是 3.71T」。每条事实都是 pass/fail 二值判定，失败时还能明确指出什么样的输出能通过（[olmocr/bench/README.md:250](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/README.md#L250)：All facts checked about documents are either pass/fail）。

这套事实从哪来？[olmocr/bench/README.md:216-234](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/README.md#L216-L234) 说明基准定义了 7 类「olmOCR 容易翻车」的文档（arXiv 数学、老扫描件数学、表格、老扫描件、页眉页脚、多栏、超密小字），每类有专门的采集与标注策略，全部经人工复核，并去除了 PII、与训练数据做了 URL 级去污。README 的结果表里那 8 个分数列（ArXiv / Old scans math / Tables / … / Base / Overall）正对应这些类别加上基础质量项；完整基准按类别拆成多个 JSONL 文件（可从 [olmocr/bench/README.md:321](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/README.md#L321) 的 `multi_column.jsonl` 等文件名看出），`sample_data/` 里的 `dataset.jsonl` 是把它们混合抽样的缩影。

#### 4.1.2 核心流程

一条测试的完整生命周期：

```text
人工设计 + LLM 辅助生成，人工复核
        │  写成 JSONL 的一行（若干字段）
        ▼
load_single_test(行) ──► 按 type 字段分发到对应测试类
        │                 dataclass 构造：__post_init__ 校验字段 + 预处理
        │                 （present/order 等会把查询文本先 normalize_text；
        │                   math 会立刻用 KaTeX 渲染参考公式）
        ▼
被测 OCR 工具对该 PDF 产出 markdown 文件（如 xxx_pg1_repeat1.md）
        ▼
test.run(md_content) ──► (passed: bool, explanation: str)
        ▼
benchmark.py 汇总通过率（下一讲的内容）
```

注意一个重要的设计：**构造即校验（fail fast）**。坏数据在 `load_single_test` 阶段就抛 `ValidationError`，绝不会带着非法配置跑出含糊的分数。

#### 4.1.3 源码精读

所有测试类的公共基类是 `BasePDFTest`，先看它的字段与校验：[olmocr/bench/tests.py:83-125](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L83-L125) 定义了所有测试共享的元数据。

```python
@dataclass(kw_only=True)
class BasePDFTest:
    pdf: str                              # 测试针对哪个 PDF 文件
    page: int                             # 页号
    id: str                               # 全局唯一测试 ID（前缀通常即 pdf 主名）
    type: str                             # 测试类型（八种枚举值之一）
    max_diffs: int = 0                    # 允许的字符级差异数，决定模糊匹配阈值
    checked: Optional[TestChecked] = None # 人工审核状态：verified / rejected
    url: Optional[str] = None             # 来源链接（元数据，不参与判定）
```

- `__post_init__`（[olmocr/bench/tests.py:104-112](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L104-L112)）在构造时立即检查：pdf/id 非空、`max_diffs` 是非负整数、`type` 必须是 `TestType` 八个合法值之一，任何一条不满足都抛 `ValidationError`。
- `run` 方法（[olmocr/bench/tests.py:114-125](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L114-L125)）在基类中只有 `raise NotImplementedError`——基类只定义契约「输入 markdown 内容，输出 `(passed, explanation)`」，判定逻辑全部由子类实现。
- `max_diffs` 是理解所有模糊判定的一把钥匙：它会被换算成相似度阈值
  \[ \text{threshold} = 1 - \frac{\text{max\_diffs}}{\text{len(查询文本)}} \]
  `max_diffs=0` 意味着要求完美匹配；查询长 100 字符、`max_diffs=2` 时 threshold=0.98，即允许约 2 处字符差异。
- `checked` 与 `TestChecked` 枚举（[olmocr/bench/tests.py:36-38](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L36-L38)）是数据集管理用的「人工审核状态」，例如 `sample_data/dataset.jsonl` 中 mattsnotes 的测试就带着 `"checked": "verified"`（[olmocr/bench/sample_data/dataset.jsonl:15](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/sample_data/dataset.jsonl#L15)），它不影响 `run()` 的判定。

另一个值得一提的小细节：文件开头和 `TestType` 类里都有 `__test__ = False`（[olmocr/bench/tests.py:19-24](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L19-L24)）。因为 `TestType`、`TextPresenceTest` 这些类名以 `Test` 开头，pytest 会误把它们当作单元测试类去收集执行；`__test__ = False` 是告诉 pytest「这不是测试类」。评测器自己也需要防被评测器误伤，颇具趣味。

#### 4.1.4 代码实践

**实践目标**：亲手构造 `BasePDFTest`，体会「构造即校验」。

**操作步骤**（确保已 `pip install -e .[bench]`，在仓库根目录运行 `python` 进入交互环境或存成脚本）：

```python
# 示例代码：base_pdf_test_demo.py
from olmocr.bench.tests import BasePDFTest, TestType, ValidationError

ok = BasePDFTest(pdf="a.pdf", page=1, id="t1", type=TestType.BASELINE.value)
print("构造成功：", ok.max_diffs, ok.checked, ok.url)   # 预期打印 0 None None

bad_examples = [
    dict(pdf="", page=1, id="t1", type="baseline"),                       # 空 pdf
    dict(pdf="a.pdf", page=1, id="", type="baseline"),                    # 空 id
    dict(pdf="a.pdf", page=1, id="t1", type="nonsense"),                  # 非法 type
    dict(pdf="a.pdf", page=1, id="t1", type="baseline", max_diffs=-1),    # 负 max_diffs
]
for bad in bad_examples:
    try:
        BasePDFTest(**bad)
        print("竟然构造成功了？！", bad)
    except ValidationError as e:
        print("被拦截:", e)

# 基类只定义契约：直接调用 run 会怎样？
try:
    ok.run("随便一段 markdown")
except NotImplementedError as e:
    print("run 未实现:", e)
```

**需要观察的现象**：四条非法配置全部在**构造阶段**就抛出 `ValidationError`，报错信息直接指出问题字段；基类的 `run()` 抛 `NotImplementedError`。

**预期结果**：输出 4 条「被拦截」+ 1 条 `run 未实现`。由于 `BasePDFTest` 是 `kw_only=True`，尝试 `BasePDFTest("a.pdf", 1, "t1", "baseline")` 位置传参也会直接 `TypeError`。

#### 4.1.5 小练习与答案

**练习 1**：用编辑距离评测 OCR 时，「一页两篇文章互换先后次序」和「公式里 x 与 y 互换」分别会受到怎样的对待？为什么说这两个方向恰好都错了？

**答案**：前者输出可接受，却会产生巨大的编辑距离（被错误惩罚）；后者语义完全崩塌，编辑距离却只记一两处小差异（被错误放过）。所以 bench 用「事实断言」替代全文比对：次序类事实只约束单篇内部的相对顺序，数学类事实直接渲染公式做语义级比较。

**练习 2**：某 `present` 测试的查询文本长 30 个字符、`max_diffs=3`，它的相似度阈值是多少？

**答案**：threshold \( = 1 - 3/30 = 0.9 \)。即 `fuzz.partial_ratio` 的结果（0~1 归一后）须不低于 0.9 才算「文本出现了」。

**练习 3**：`checked` 和 `url` 字段会影响判定结果吗？它们存在的意义是什么？

**答案**：不会。`run()` 完全不读这两个字段。它们是基准数据集的**管理元数据**：`checked` 记录人工审核状态（verified/rejected），`url` 记录文档来源，方便在几百条测试里追溯质量与出处。

### 4.2 TestType 枚举与八种测试类型

#### 4.2.1 概念说明

八种测试类型定义在 `TestType` 枚举中：[olmocr/bench/tests.py:23-33](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L23-L33)（baseline、present、absent、order、table、math、format、footnote）。注意**八个枚举值只对应七个测试类**——`present` 和 `absent` 共用 `TextPresenceTest`，靠 `type` 字段区分判定方向。

| 枚举值 | 测试类 | 断言什么 | JSONL 专有字段 | 判定要点 |
| --- | --- | --- | --- | --- |
| present | TextPresenceTest | 一小段文字**必须出现**在页面输出中 | `text`, `case_sensitive`, `first_n`, `last_n` | `fuzz.partial_ratio` ≥ threshold |
| absent | TextPresenceTest | 一小段文字**必须不出现**（如页眉页脚水印） | 同上 | ratio < threshold 才通过（反向） |
| order | TextOrderTest | `before` 文本出现在 `after` 文本之前（自然阅读顺序） | `before`, `after` | `find_near_matches` 定位后比较起点 |
| format | FormatTest | 文字带着特定格式出现（标题/粗体/斜体） | `text`, `format`, `case_sensitive` | 从**原文**抽带格式片段，再模糊比对 |
| table | TableTest | 表格中某单元格存在，且邻居满足关系 | `cell`, `up`, `down`, `left`, `right`, `top_heading`, `left_heading`, `ignore_markdown_tables` | 解析表格后按行列关系校验 |
| math | MathTest | 页面上存在语义等价的公式 | `math`, `ignore_dollar_delimited` | 字符串捷径 + KaTeX 渲染后比较 |
| baseline | BaselineTest | 底线质量：该空的空、不空转、不输出越界字符 | `max_length`, `max_length_skips_image_alt_tags`, `max_repeats`, `check_disallowed_characters` | 多项检查依次短路 |
| footnote | FootnoteTest | 脚注标记以上标形态出现，前后文正确 | `marker`, `appears_before_marker`, `appears_after_marker` | 三种标记形态 + ±200 字符窗口 |

对照真实数据看几行（来自示例数据集）：

- present：[olmocr/bench/sample_data/dataset.jsonl:1](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/sample_data/dataset.jsonl#L1) —— 「Corporate social responsibility and the tobacco industry: hope or hype?」必须出现；
- absent：[olmocr/bench/sample_data/dataset.jsonl:4](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/sample_data/dataset.jsonl#L4) —— 「Downloaded from http://tobaccocontrol.bmj.com/」这类下载水印必须被过滤掉；
- order：[olmocr/bench/sample_data/dataset.jsonl:9](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/sample_data/dataset.jsonl#L9) —— 文章标题要出现在某段正文之前，`max_diffs=2` 容许少量字符差异；
- table：[olmocr/bench/sample_data/dataset.jsonl:43](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/sample_data/dataset.jsonl#L43) —— 单元格 11.8B 的**上方**是 12.2B；
- math：[olmocr/bench/sample_data/dataset.jsonl:68](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/sample_data/dataset.jsonl#L68) —— 页面须含 \( e^{i\pi}+1=0 \)；
- baseline：[olmocr/bench/sample_data/blanks.jsonl:1](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/sample_data/blanks.jsonl#L1) —— 这一页应该是空白页，输出的字母数字字符不得超过 10 个。

#### 4.2.2 核心流程

八种类型共用「先归一、再模糊、后判定」的骨架，差异在于**从输出里找什么**：

1. **present/absent**：把查询文本和输出内容都过一遍 `normalize_text`；可选地截取输出前 `first_n` 或后 `last_n` 个字符（页眉页脚测试专用）；计算 `partial_ratio` 得到 best_ratio；present 要求 best_ratio ≥ threshold，absent 要求 best_ratio < threshold。
2. **order**：用 `find_near_matches` 在输出中分别定位 `before` 与 `after` 的全部近似出现位置（容错度即 `max_diffs`）；只要存在任意一对位置满足 `before.start < after.start` 即通过——**不要求绝对位置，只要求相对顺序**。
3. **format**：先从**未归一化**的原始输出里用正则抽出所有带指定格式的文本片段（标题/粗体/斜体，Markdown 与 HTML 两种写法都认）；再把这些片段逐个 `normalize_text` 后与查询文本做模糊比对。
4. **table**：把输出中所有表格解析出来（Markdown 表格 + HTML 表格），先模糊定位目标单元格，再逐个检查上/下/左/右邻格与整行/整列表头的关系。
5. **math**：从输出里按四种定界符（`\( \)`、`\[ \]`、`$$`、`$`）抠出所有公式；若有字符串完全相等的，直接通过（免渲染捷径）；否则把候选公式按与参考的相似度**从高到低排序**，逐个 KaTeX 渲染后与参考渲染做结构比较。
6. **baseline**：三项检查依次短路——空白页检查（若设了 `max_length`：输出的字母数字字符数不得超过它，超了就说明把空白页写出了内容）、非空页反检查（一个字符都没有则失败）、重复与字符集检查。
7. **footnote**：在输出里找脚注标记的三种合法形态（Markdown `[^1]`、HTML `<sup>1</sup>`、Unicode 上标 ¹）；若还指定了前后文，则在标记 ±200 字符窗口内做模糊验证。

#### 4.2.3 源码精读

**present/absent —— TextPresenceTest**（[olmocr/bench/tests.py:128-182](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L128-L182)）

```python
# 截取窗口：只看输出的前 first_n 或后 last_n 个字符（归一化之后）
if self.first_n and self.last_n:
    md_content = md_content[: self.first_n] + md_content[-self.last_n :]
elif self.first_n:
    md_content = md_content[: self.first_n]
elif self.last_n:
    md_content = md_content[-self.last_n :]

# 阈值由 max_diffs 推出；partial_ratio 在全文中找最佳对齐片段
threshold = 1.0 - (self.max_diffs / (len(reference_query) if len(reference_query) > 0 else 1))
best_ratio = fuzz.partial_ratio(reference_query, md_content) / 100.0
```

这段代码位于 [olmocr/bench/tests.py:160-169](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L160-L169)，它实现了「位置不敏感 + 例外」原则（[olmocr/bench/README.md:243](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/README.md#L243)）：一般测试只问「出现在页面任何地方都行」，而页码这类测试用 `last_n` 限定只看页尾。注意 `absent` 的判定是反向的：[olmocr/bench/tests.py:171-182](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L171-L182) 中 `best_ratio < threshold` 才通过——「页脚水印长得足够像」就被视为「出现了」，测试即失败。

**order —— TextOrderTest**（[olmocr/bench/tests.py:185-226](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L185-L226)）

```python
before_matches = find_near_matches(self.before, md_content, max_l_dist=self.max_diffs)
after_matches = find_near_matches(self.after, md_content, max_l_dist=self.max_diffs)

for before_match in before_matches:
    for after_match in after_matches:
        if before_match.start < after_match.start:
            return True, ""
```

见 [olmocr/bench/tests.py:214-226](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L214-L226)：Levenshtein 容错定位 + 任意一对满足先后即可。`__post_init__` 还有一个防呆约束（[olmocr/bench/tests.py:208-209](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L208-L209)）：`max_diffs` 不得超过 `before`/`after` 长度的一半，否则短查询加高容错会匹配到页面上任何无关位置，测试就失去意义了。

**format —— FormatTest**（[olmocr/bench/tests.py:229-338](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L229-L338)）

```python
# 保留归一化前的原文用于抽取格式片段
original_content = md_content
...
# 抽出所有标题（Markdown 的 # 与 HTML 的 <h1>~<h6> 都认）
...
# 抽出的片段再归一化，与查询文本模糊比对
normalized_formatted_texts = [normalize_text(text) for text in formatted_texts]
```

关键代码在 [olmocr/bench/tests.py:258-326](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L258-L326)。抽取斜体时用了前后顾断言避免误吞粗体（`(?<!\*)\*(?!\*)(.*?)(?<!\*)\*(?!\*)`，[olmocr/bench/tests.py:296-299](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L296-L299)）。为什么要在归一化**之前**抽取？4.3 节揭晓——这是全文件最重要的一条设计模式。

**table —— TableTest**（[olmocr/bench/tests.py:341-480](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L341-L480)）

```python
if not self.ignore_markdown_tables:
    md_tables = parse_markdown_tables(content)
    tables_to_check.extend(md_tables)

html_tables = parse_html_tables(content)
tables_to_check.extend(html_tables)
```

[olmocr/bench/tests.py:399-404](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L399-L404) 同时解析两种表格；随后对每张表先用 `fuzz.ratio` 模糊定位目标 `cell`（[olmocr/bench/tests.py:413-418](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L413-L418)），再在 [olmocr/bench/tests.py:429-468](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L429-L468) 里逐个校验 `up`/`down`/`left`/`right`（紧邻格）与 `top_heading`/`left_heading`（一路向上/向左的表头）关系，全部满足才算通过。README 特别说明（[olmocr/bench/README.md:266](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/README.md#L266)）：部分测试依赖 rowspan/colspan 信息，**只有 HTML 表格保留**，所以只输出 Markdown 表格的模型在这个板块拿不到满分。

**baseline —— BaselineTest**（[olmocr/bench/tests.py:483-545](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L483-L545)）

```python
if self.max_length is not None:          # 空白页检查，满足即短路返回
    ...
    if base_content_len > self.max_length:
        return False, f"{base_content_len} characters were output for a page we expected to be blank"
...
d = RepeatDetector(max_ngram_size=5)     # 检查文末是否有退化的重复 n-gram
d.add_letters(content)
repeats = d.ngram_repeats()
```

见 [olmocr/bench/tests.py:503-526](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L503-L526)：`base_content_len` 只统计字母数字字符，天然免疫空白和标点噪声；`max_length_skips_image_alt_tags` 选项还会先把 `![alt](img)` 图片标签从计数中剔除（[olmocr/bench/tests.py:504-507](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L504-L507)），允许模型给空白页输出图片占位。最后一项检查是字符集白名单（[olmocr/bench/tests.py:528-543](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L528-L543)）：面向英文文档的基准把 CJK 汉字、假名和 emoji 列为「不该出现的字符」，输出里出现即失败——这通常意味着模型在幻象（hallucination）。

**math —— MathTest**（[olmocr/bench/tests.py:548-613](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L548-L613)）

```python
# 构造时（__post_init__）就把参考公式渲染好
self.reference_render = render_equation(self.math)
...
# 运行时：字符串精确相等 → 免渲染捷径
if any(hyp == self.math for hyp in equations):
    return True, ""
# 否则按相似度排序，逐个渲染后比较
equations.sort(key=lambda x: -fuzz.ratio(x, self.math))
for hypothesis in equations:
    hypothesis_render = render_equation(hypothesis)
    if compare_rendered_equations(self.reference_render, hypothesis_render):
        return True, ""
```

分别见 [olmocr/bench/tests.py:561](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L561) 与 [olmocr/bench/tests.py:594-608](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L594-L608)。公式从 `\( \)`、`\[ \]`、`$$`、`$` 四种定界符里抠出（[olmocr/bench/tests.py:568-579](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L568-L579)，`ignore_dollar_delimited` 可关掉后两种，避免把美元符号当公式）。渲染很贵，所以先试字符串捷径、再按相似度排序尽快命中。`compare_rendered_equations` 的真实做法（[olmocr/bench/katex/render.py:414-443](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py#L414-L443)）是先比较归一化 MathML 的包含关系，再做基于渲染 span 的邻居匹配——所以 \(\frac{a}{b}\) 和 \(\dfrac{a}{b}\) 这类写法不同、语义相同的公式能被判等，细节留待 u5-l3。

**footnote —— FootnoteTest**（[olmocr/bench/tests.py:616-763](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L616-L763)）

```python
markdown_pattern = rf"\[\^{re.escape(self.marker)}\](?!:)"   # [^1] 引用；(?!:) 排除 [^1]: 定义
html_sup_pattern = rf"<sup[^>]*>{re.escape(self.marker)}</sup>"
superscript_map = {"0": "⁰", "1": "¹", "2": "²", ...}          # Unicode 上标形态
```

见 [olmocr/bench/tests.py:670-686](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L670-L686)：模型用三种主流写法标记脚注都算对。若指定了 `appears_before_marker`/`appears_after_marker`，则只在标记前后 200 字符窗口内验证（[olmocr/bench/tests.py:704-751](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L704-L751)），比对前先把文本清洗成「只留字母数字并小写」（`clean_for_comparison`，[olmocr/bench/tests.py:697-699](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L697-L699)），对标点和空白完全免疫。

#### 4.2.4 代码实践

**实践目标**：不经过 JSONL，直接在 Python 里构造三种测试对象，对 `sample_data` 的参考输出运行，观察 `(passed, explanation)` 的返回形态。

**操作步骤**（在仓库根目录，`pip install -e .[bench]` 之后）：

```python
# 示例代码：run_tests_directly.py
from pathlib import Path
from olmocr.bench.tests import TextPresenceTest, TextOrderTest

ROOT = Path("olmocr/bench/sample_data")
md = (ROOT / "olmocr_pipeline" / "multi_column_miss_pg1_repeat1.md").read_text(encoding="utf-8")

# 1) present：标题必须出现
t1 = TextPresenceTest(pdf="multi_column_miss.pdf", page=1, id="demo_present",
                      type="present", text="Corporate social responsibility and the tobacco industry: hope or hype?")
print(t1.id, t1.run(md))

# 2) absent：下载水印必须不出现
t2 = TextPresenceTest(pdf="multi_column_miss.pdf", page=1, id="demo_absent",
                      type="absent", text="Downloaded from http://tobaccocontrol.bmj.com/")
print(t2.id, t2.run(md))

# 3) order：标题在该段正文之前，允许 2 处字符差异
t3 = TextOrderTest(pdf="multi_column_miss.pdf", page=1, id="demo_order", type="order",
                   before="Corporate social responsibility and the tobacco industry: hope or hype?",
                   after="The unprecedented expansion of power and influence of TNCs",
                   max_diffs=2)
print(t3.id, t3.run(md))

# 4) 故意喂错误内容，看失败说明长什么样
passed, why = t1.run("这段文本里根本没有那个标题")
print("失败案例:", "通过" if passed else "失败", "| 说明:", why)
```

**需要观察的现象**：

1. 前三个测试对参考输出都返回 `(True, "")`——`explanation` 只在失败时非空；
2. 构造 `t1` 时传入的查询文本已经被 `__post_init__` 归一化（`t1.text` 与你写的字符串相同，因为这里没有花哨字符）；
3. 第 4 步喂错误内容时，返回的失败说明形如 `Expected 'Corporate social responsibilit...' with threshold 1.0 but best match ratio was 0.xxx`——**失败信息会告诉你差多少、阈值是多少**，这正是 README 承诺的「失败时能明确指出什么样的输出能通过」。

**预期结果**：`(True, '')` × 3，加一条含 threshold 与 match ratio 的失败说明。参考输出正是 olmOCR 自己的产出，这些断言理应通过；以本地实际运行结果为准。

#### 4.2.5 小练习与答案

**练习 1**：[olmocr/bench/sample_data/dataset.jsonl:101](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/sample_data/dataset.jsonl#L101) 是一条 `"text": "1", "last_n": 20` 的 absent 测试，它想抓住什么 bug？为什么还要限定 `last_n`？

**答案**：抓住「页码混进了输出末尾」这个 bug——参考页是第 2 页，正常正文不该以页码结尾。限定 `last_n: 20` 是因为页码几乎必然出现在页面输出的最末尾，而数字 "1" 在正文中出现太容易（年份、编号、引用），不限定窗口会产生大量假阳性失败。

**练习 2**：`TextOrderTest` 为什么在 `__post_init__` 里限制 `max_diffs` 不超过 `before`/`after` 长度的一半？

**答案**：`find_near_matches` 用 Levenshtein 距离容错定位。若容错度超过查询长度的一半，一个短查询（比如 4 个字符允许 3 处差异）几乎能在页面任何位置「模糊命中」，order 断言就退化成噪声。这道防线保证测试标注者不会写出失去区分度的测试。

**练习 3**：一个只输出 Markdown 表格（不输出 HTML 表格）的 OCR 工具，为什么在 Tables 板块注定拿不到满分？

**答案**：README 明确说明部分表格测试依赖 rowspan/colspan 信息，只有 HTML `<table>` 能保留跨行跨列结构，Markdown 表格无法表达（[olmocr/bench/README.md:266](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/README.md#L266)）。这其实是 bench 的刻意引导：鼓励 OCR 工具在表格场景输出 HTML。

### 4.3 normalize_text：先把双方拉进同一个坐标系

#### 4.3.1 概念说明

OCR 模型 A 输出 `"**重要**发现"`，模型 B 输出 `"重要发现"`；模型 A 用花引号 `“good”`，模型 B 用直引号 `"good"`；模型 A 的重音字母是分解形式（e + 组合重音符），模型 B 是组合形式（é）。这些差异**无关对错**，如果直接字符串比对，会平白冤枉一大批其实正确的输出。

bench 的对应原则写在 [olmocr/bench/README.md:242-249](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/README.md#L242-L249)：「Markdown 语法允许但会被忽略」（输出 `**enlightenment**` 算输出 enlightenment）；「所有 Unicode 先归一到 NFC」；「各种变体连字符归一为 `-`，各种变体引号归一为 `'` 和 `"`」。

`normalize_text`（[olmocr/bench/tests.py:47-80](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L47-L80)）就是这个原则的**唯一实现点**，全文比较类测试（present/absent/order/format/table 的内容比对）都在它之上工作。它是一条流水线，**每一步的顺序都是精心安排的**。

#### 4.3.2 核心流程

`normalize_text` 的七步流水线（括号内是源码行号）：

| 步骤 | 做什么 | 行号 |
| --- | --- | --- |
| 0 | `None` 输入直接返回 `None` | L48-49 |
| 1 | `<br>` / `<br/>` 替换为空格 | L52 |
| 2 | 剥离 `**...**`、`__...__` 粗体包裹，删除 `<b>`/`<i>` 标签 | L55-58 |
| 3 | 再兜一层成对粗体/斜体 `(\*\*|__)(.*?)\1`、`(\*|_)(.*?)\1` | L64-65 |
| 4 | 所有空白（空格/换行/制表符…）压缩成单个空格 | L68 |
| 5 | Unicode 归一到 NFC 组合形式 | L71 |
| 6 | 花哨字符查表替换：`‘’‚“”„` → 引号、`＿` → `_`、`– — ‑ ‒ −` → `-`、`µ` → `μ` | L74-78 |

顺序敏感的两个典型例子（这是本模块最值得咀嚼的部分）：

1. **全角下划线的「穿越」**：`＿测试＿`（全角 U+FF3F）在第 6 步才被替换成 ASCII `_`，而斜体剥离发生在第 3 步——所以归一化结果是 `_测试_`，**下划线被保留了下来**。假如把第 6 步挪到第 3 步之前，它就会像普通斜体一样被剥掉。同一个函数，顺序不同，语义就不同。
2. **换行必须死在粗体剥离之后**：第 3 步的正则用 `.` 匹配包裹内容，而 `.` 不匹配换行（源码注释 [olmocr/bench/tests.py:60-63](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L60-L63) 特意说明了这一点）——这防止 `**开头\n\n结尾**` 这种跨段误匹配。如果第 4 步（空白压缩）先执行，换行没了，`.` 就能一路吃过去，跨段的粗体标记会被错误剥掉。

还有一个「消灭」与「保留」的辩证：第 4 步把换行全部压平，意味着归一化之后**版面结构信息不复存在**——`# 标题` 的行首锚点没了。所以 `FormatTest` 必须在归一化**之前**从原文里抽取标题/粗体/斜体片段（4.2.3 节的 `original_content = md_content`），抽完之后再对片段做归一化比对。我把这个模式总结为：**原文抽取、归一比较**——结构性判断用原文，内容性判断用归一化文本。

#### 4.3.3 源码精读

`normalize_text` 全函数在 [olmocr/bench/tests.py:47-80](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L47-L80)，核心片段如下：

```python
# 第 1 步：<br> 变体 → 空格
md_content = re.sub(r"<br/?>", " ", md_content)

# 第 2 步：剥粗体包裹、删 <b>/<i> 标签
md_content = re.sub(r"\*\*(.*?)\*\*", r"\1", md_content)
md_content = re.sub(r"__(.*?)__", r"\1", md_content)
md_content = re.sub(r"</?b>", "", md_content)
md_content = re.sub(r"</?i>", "", md_content)

# 第 3 步：成对粗体/斜体（. 不跨行，防止跨段误删）
md_content = re.sub(r"(\*\*|__)(.*?)\1", r"\2", md_content)   # 粗体
md_content = re.sub(r"(\*|_)(.*?)\1", r"\2", md_content)      # 斜体

# 第 4 步：全部空白 → 单个空格
md_content = re.sub(r"\s+", " ", md_content)

# 第 5 步：Unicode NFC（é 的两种编码形式在此拉平）
md_content = unicodedata.normalize("NFC", md_content)

# 第 6 步：花哨字符 → ASCII 对照（µ → 希腊 μ 也在其中）
replacements = {"‘": "'", "’": "'", "‚": "'", "“": '"', "”": '"', "„": '"', "＿": "_", "–": "-", "—": "-", "‑": "-", "‒": "-", "−": "-", "µ": "μ"}
for fancy_char, ascii_char in replacements.items():
    md_content = md_content.replace(fancy_char, ascii_char)
```

分别对应 [L52-58](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L52-L58)、[L64-65](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L64-L65)、[L68-71](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L68-L71)、[L74-78](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L74-L78)。

两个容易被忽略的细节：

- 查询文本与被测文本走**同一个**函数：`TextPresenceTest.__post_init__` 里就有 `self.text = normalize_text(self.text)`（[olmocr/bench/tests.py:146](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L146)），`run` 里再归一化输出内容（[L154](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L154)）。双方拉进同一坐标系后才开始比较。
- `µ`（U+00B5 微符号）被映射到 `μ`（U+03BC 希腊 mu），这是替换表里唯一一个「花哨字符 → 花哨字符」的条目，注释说这是因为二者在实际文档中经常混用。

另外，仓库对这个函数本身写了单元测试 [tests/test_tests.py:21-65](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_tests.py#L21-L65)，其中 `test_brs` 验证 `<br>` 与换行殊途同归、`test_two_stars` 验证一段含粗体与花引号的法文参考文献被正确拉平，值得对照阅读。

#### 4.3.4 代码实践（本讲主实践之一）

**实践目标**：亲手复刻流水线的每一步，打印中间结果，直观感受「归一化」到底做了什么、顺序为什么重要。

**操作步骤**：把下面的脚本存为 `normalize_steps_demo.py`，在仓库根目录用 `python normalize_steps_demo.py` 运行。输入字符串特意包含任务要求的四类元素——花引号（‘’“”）、粗体标记（`**...**`）、`<br>`、全角下划线（`＿`），外加破折号、多余空白和一个分解形式的重音字母：

```python
# 示例代码：normalize_steps_demo.py —— 逐行复刻 tests.py 的 normalize_text
import re
import unicodedata

raw = (
    "**重要结论**：模型在‘Benchmark’上的表现—相当“稳定”。<br>"
    "＿全角下划线＿包围的词。换行前\n换行后\t有制表符和  多余空格。"
    "分解写的重音字母：cafe\\u0301"
)

def show(title, s):
    print(f"[{title}] {s!r}")

md = raw
show("0 原始输入", md)

md = re.sub(r"<br/?>", " ", md)                       # 第 1 步（对应 L52）
show("1 <br> → 空格", md)

md = re.sub(r"\*\*(.*?)\*\*", r"\1", md)              # 第 2 步（L55-58）
md = re.sub(r"__(.*?)__", r"\1", md)
md = re.sub(r"</?b>", "", md)
md = re.sub(r"</?i>", "", md)
show("2 剥粗体与 <b>/<i> 标签", md)

md = re.sub(r"(\*\*|__)(.*?)\1", r"\2", md)            # 第 3 步（L64-65）
md = re.sub(r"(\*|_)(.*?)\1", r"\2", md)
show("3 剥成对斜体（本例无变化）", md)

md = re.sub(r"\s+", " ", md)                           # 第 4 步（L68）
show("4 空白压缩为单空格", md)

md = unicodedata.normalize("NFC", md)                  # 第 5 步（L71）
show("5 Unicode NFC", md)

replacements = {"‘": "'", "’": "'", "‚": "'", "“": '"', "”": '"', "„": '"',
                "＿": "_", "–": "-", "—": "-", "‑": "-", "‒": "-", "−": "-",
                "µ": "μ"}                     # 第 6 步（L74-78）
for fancy, ascii_char in replacements.items():
    md = md.replace(fancy, ascii_char)
show("6 花哨字符替换", md)

# 对照组：直接用仓库原函数（需 pip install -e .[bench]）
from olmocr.bench.tests import normalize_text
print("原函数一步到位:", normalize_text(raw))
print("与逐步复刻结果一致:", normalize_text(raw) == md)
```

**需要观察的现象**：

1. 第 1 步后 `<br>` 变空格，第 2 步后 `**重要结论**` 变 `重要结论`；
2. 第 4 步后换行符、制表符、连续空格全部消失，只剩单空格；
3. 第 5 步后 `café`（e + 组合重音符，两个码位）变成 `café`（单码位）；
4. **重点**：第 6 步后 `＿全角下划线＿` 变成 `_全角下划线_`——下划线**留下来了**！因为剥斜体的第 3 步只认 ASCII `_`，而全角 `＿` 是在第 6 步才换成 ASCII 的，早已错过剥离窗口；
5. 最后的对照输出应为 `True`。

**预期结果**（基于正则语义的推断，请以本地运行结果验证）：

```text
重要结论：模型在'Benchmark'上的表现-相当"稳定"。 _全角下划线_包围的词。换行前 换行后 有制表符和 多余空格。分解写的重音字母：café
```

**待本地验证**：具体打印格式（如 `repr` 的引号转义细节）以实际输出为准。

#### 4.3.5 小练习与答案

**练习 1**：模型输出 `**\*\*enlightenment\*\***`（即给加粗词又套了一层星号），bench 的 present 测试找 `enlightenment` 能通过吗？

**答案**：能。第 2、3 步的成对正则会层层剥掉 `**` 包裹，最终文本含 `enlightenment`；这正是 README 原则「Markdown 语法允许但被忽略」的落点（[olmocr/bench/README.md:242](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/README.md#L242)）。补一个边界思考：如果包裹跨了段（`**开头` 一段之后才有 `结尾**`），因为 `.` 不跨行，剥不掉——但第 4 步已把换行压平，这个问题在多数真实输出中不会出现。

**练习 2**：`＿测试＿`（全角下划线）和 `_测试_`（ASCII 下划线）经过 `normalize_text` 后结果分别是什么？为什么不同？

**答案**：前者得 `_测试_`（下划线保留），后者得 `测试`（下划线被当斜体剥掉）。原因是替换表把 `＿` 换成 `_` 的动作排在斜体剥离**之后**，晚了一步。这暴露了流水线顺序的敏感性，也提示标注者写测试时用 ASCII 形态更稳妥。

**练习 3**：为什么 `FormatTest` 要先把 `original_content` 留底、在归一化**之前**抽取格式片段？

**答案**：`normalize_text` 第 4 步把换行全部压平，`#` 标题的行首结构、逐行的 Markdown 语法都不可恢复。所以结构性判断（什么是标题、什么是粗体）必须用原文做，抽出的片段再单独归一化后与查询文本比较。「原文抽取、归一比较」。

### 4.4 load_single_test 与 load_tests：JSONL 即测试套件

#### 4.4.1 概念说明

测试的存储形态就是 JSONL：一行 JSON = 一条测试。加载函数负责把纯数据变成带校验、带判定逻辑的对象，这一层的设计要点有三个：

1. **类型分发**：`type` 字段是路由键，决定这行 JSON 变成哪个测试类。`load_single_test` 接受 JSON 字符串**或**已解析的 dict（`Union[str, Dict]`），对调用方非常友好——GRPO 训练循环里从数据集对象里拿到的是 dict，直接传进来即可（[olmocr/train/grpo_train.py:577-578](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L577-L578) 正是这么用的）。
2. **构造即校验**：JSON 行的所有键必须是目标 dataclass 的字段，多一个键 `TypeError`、少一个必填键 `TypeError`、值不合法则 `ValidationError`——坏数据在加载阶段就出局。
3. **构造可能很贵**：`MathTest.__post_init__` 会**立刻**用 KaTeX 渲染参考公式（[olmocr/bench/tests.py:561](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L561)），一个含上百条数学测试的 JSONL 光加载就要做上百次浏览器渲染。所以 `load_tests` 用**线程池并行**加载——浏览器调用是 I/O，线程并行有效。

#### 4.4.2 核心流程

`load_single_test`（[olmocr/bench/tests.py:766-806](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L766-L806)）：

```text
输入 str → strip → json.loads            （空串抛 ValueError）
输入 dict → 直接使用
取 data["type"]
├─ present / absent → TextPresenceTest(**data)
├─ order           → TextOrderTest(**data)
├─ table           → TableTest(**data)
├─ math            → MathTest(**data)      （构造时即渲染参考公式）
├─ baseline        → BaselineTest(**data)
├─ format          → FormatTest(**data)
├─ footnote        → FootnoteTest(**data)
└─ 其他            → raise ValidationError("Unknown test type: ...")
```

`load_tests`（[olmocr/bench/tests.py:809-867](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L809-L867)）：

```text
整文件读入，enumerate 记下行号（1 起）
    │  每行交给线程池中的一个 worker：
    │      strip → 空行返回 None（被跳过！）
    │      load_single_test → (行号, 测试对象)
    │      解析/校验失败 → 打印行号与错误 → 重新抛出（快失败）
    ▼
ThreadPoolExecutor(max_workers=min(CPU 数, 64)) + tqdm 进度条
    ▼
加载完成后做一次全局 id 查重 → 重复 id 抛 ValidationError
```

两个容易忽视的行为：

- **空行是合法的**：`dataset.jsonl` 用空行在不同 PDF 的测试组之间做视觉分隔（你在前面的节选里已经见过），`load_tests` 的 strip + skip 恰好把它消化掉；
- **id 全局唯一**：查重发生在**全部加载完成之后**，重复 id 直接让整个文件加载失败——因为评分时 id 是测试到 JSONL 分组的映射键（下一讲会看到 `test_to_jsonl` 字典），重名会把分数记错文件。

#### 4.4.3 源码精读

`load_single_test` 的分发主体：[olmocr/bench/tests.py:781-806](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L781-L806)

```python
# Handle JSON string input
if isinstance(data, str):
    data = data.strip()
    if not data:
        raise ValueError("Empty string provided")
    data = json.loads(data)

# Process the test data
test_type = data.get("type")
if test_type in {TestType.PRESENT.value, TestType.ABSENT.value}:
    test = TextPresenceTest(**data)
elif test_type == TestType.ORDER.value:
    test = TextOrderTest(**data)
...                                # 其余类型同理分发
else:
    raise ValidationError(f"Unknown test type: {test_type}")
```

`load_tests` 的并行与查重：[olmocr/bench/tests.py:846-865](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L846-L865)

```python
with open(jsonl_file, "r") as f:
    lines = list(enumerate(f, start=1))                # 带行号读入

with ThreadPoolExecutor(max_workers=min(os.cpu_count() or 1, 64)) as executor:
    futures = {executor.submit(process_line_with_number, item): item[0] for item in lines}
    for future in tqdm(as_completed(futures), total=len(futures), desc="Loading tests"):
        result = future.result()
        if result is not None:
            _, test = result
            tests.append(test)

# 加载完成后查重 id
unique_ids = set()
for test in tests:
    if test.id in unique_ids:
        raise ValidationError(f"Test with duplicate id {test.id} found, error loading tests.")
    unique_ids.add(test.id)
```

配套的还有 `save_tests`（[olmocr/bench/tests.py:870-881](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L870-L881)）：用 `dataclasses.asdict` 把测试对象转回字典再 `json.dumps` 逐行写出——加载与保存**互为逆操作**，miners 脚本生成新测试后正是用它落盘。

错误处理也值得一看：[olmocr/bench/tests.py:833-841](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L833-L841) 把 `json.JSONDecodeError`、`ValidationError`、`KeyError` 与其他异常分成四类，都**带行号打印**后再 `raise`——加载失败时你能立刻定位是第几行、哪条测试坏了，而不是面对一堆加载了一半的对象。

#### 4.4.4 代码实践（本讲主实践之二）

**实践目标**：从 `dataset.jsonl` 取真实的一行，加载成测试对象并亲自运行，完整描述它的判定过程。

**操作步骤**：

```python
# 示例代码：load_and_run_one.py —— 从示例数据集加载一条测试并运行
from pathlib import Path
from olmocr.bench.tests import load_single_test

ROOT = Path("olmocr/bench/sample_data")

# 1) 取 dataset.jsonl 的第一行（一条 present 测试）
line = (ROOT / "dataset.jsonl").read_text(encoding="utf-8").splitlines()[0]
print("原始 JSONL 行:", line)

# 2) 字符串直接喂给 load_single_test
test = load_single_test(line)
print("加载得到:", type(test).__name__)
print("查询文本(构造时已归一):", test.text)
print("max_diffs =", test.max_diffs,
      "→ threshold =", 1.0 - test.max_diffs / len(test.text))

# 3) 对参考输出运行
md = (ROOT / "olmocr_pipeline" / "multi_column_miss_pg1_repeat1.md").read_text(encoding="utf-8")
passed, explanation = test.run(md)
print("判定:", "通过" if passed else "失败", "| 说明:", explanation or "(无)")

# 4) 再试第 4 行（absent）和第 9 行（order，注意 max_diffs=2）
for idx in (3, 8):
    t = load_single_test((ROOT / "dataset.jsonl").read_text(encoding="utf-8").splitlines()[idx])
    print(t.id, t.type, t.run(md))
```

**需要观察的现象**：

1. `type(test).__name__` 是 `TextPresenceTest`——一行 JSON 变成了活的对象；
2. `threshold` 打印为 `1.0`（这条测试 `max_diffs=0`，要求逐字符精确匹配）；
3. 参考输出里标题确实出现，判定为通过；`explanation` 为空字符串；
4. 第 4 行 absent 测试：`Downloaded from http://tobaccocontrol.bmj.com/` 在输出中不存在，通过；第 9 行 order 测试：标题位置在该段正文之前，通过。

**预期结果**：三个测试均通过。随后做一个破坏性实验——把第 3 步的 `md` 换成另一个 PDF 的输出（如 `mathfuncs_pg1_repeat1.md`），present 测试应失败，`explanation` 形如 `Expected 'Corporate social responsibilit...' with threshold 1.0 but best match ratio was 0.xxx`，读失败说明你能精确知道缺了什么。以本地实际运行结果为准。

**思考题（随实践记录）**：这条测试的判定过程用你自己的话写一遍——「加载时构造函数先把查询文本归一化；运行时把整页输出归一化；不做窗口截取（无 first_n/last_n）；在全文任何位置做 partial_ratio 模糊搜索；ratio ≥ threshold 即通过」。如果你能不看讲义写出这段话，本模块就过关了。

#### 4.4.5 小练习与答案

**练习 1**：`dataset.jsonl` 里那些空行有什么作用？`load_tests` 怎么处理它们？

**答案**：空行是不同 PDF 测试组之间的视觉分隔，方便人工审阅。`load_tests` 的 worker 对每行 `strip()`，空行返回 `None` 被直接跳过——存储格式为可读性服务，加载逻辑天然兼容。

**练习 2**：`load_tests` 为什么用 `ThreadPoolExecutor` 并行加载，而不是串行循环？

**答案**：因为构造测试对象可能很贵：`MathTest.__post_init__` 会立即调用 `render_equation` 在无头浏览器里渲染 KaTeX，属于 I/O 密集操作，线程并行能显著提速（GIL 在 I/O 期间释放）。线程数取 `min(CPU 核数, 64)` 封顶。若只是加载不含 math 的 JSONL，并行收益不大但无害。

**练习 3**：如果两个测试的 `id` 相同，会在什么时候、以什么方式失败？

**答案**：在**全部行加载完成之后**的查重阶段（[olmocr/bench/tests.py:860-865](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L860-L865)）抛 `ValidationError`，整个文件加载失败。不放过的原因是：评分时 `test.id` 被用作「测试 → 所属 JSONL 文件」的映射键，重复 id 会让分数归属错乱。

## 5. 综合实践

**任务**：不借助 `benchmark.py`，用本讲学到的 `load_single_test` + `test.run()` 写一个约 50 行的「迷你判分器」，对 `sample_data` 的参考输出跑一遍 `dataset.jsonl` 和 `blanks.jsonl`，输出各测试类型的通过率。这既是对本讲三个最小模块（TestType、normalize_text、load/save）的总串联，也是对下一讲评分流程的提前预演。

**操作步骤**：

```python
# 示例代码：mini_scorer.py —— 手写迷你判分器
# 前置：仓库根目录下 pip install -e .[bench]
# 运行：python mini_scorer.py
import json
from collections import defaultdict
from pathlib import Path

from olmocr.bench.tests import load_single_test

ROOT = Path("olmocr/bench/sample_data")
CANDIDATE = ROOT / "olmocr_pipeline"
SKIP_TYPES = {"math"}   # math 构造时就要 KaTeX 渲染；装好 playwright chromium 后可移除

def md_path_for(pdf: str, page: int, repeat: int = 1) -> Path:
    """简化版文件匹配：{pdf主名}_pg{页号}_repeat{重复号}.md，子目录原样镜像。"""
    p = Path(pdf)
    cand_dir = CANDIDATE if p.parent == Path(".") else CANDIDATE / p.parent
    return cand_dir / f"{p.stem}_pg{page}_repeat{repeat}.md"

def score(jsonl_path: Path) -> None:
    stats = defaultdict(lambda: [0, 0])   # type -> [passed, total]
    for line in jsonl_path.read_text(encoding="utf-8").splitlines():
        line = line.strip()
        if not line:                       # 空行：组间分隔，跳过
            continue
        data = json.loads(line)
        if data.get("type") in SKIP_TYPES:
            continue
        test = load_single_test(data)      # 注意：dict 可以直接传
        md_file = md_path_for(test.pdf, test.page)
        passed, why = test.run(md_file.read_text(encoding="utf-8"))
        stats[test.type][0] += int(passed)
        stats[test.type][1] += 1
        if not passed:
            print(f"  FAIL {test.id}: {why[:120]}")
    print(f"== {jsonl_path.name} ==")
    for t, (p, n) in sorted(stats.items()):
        print(f"  {t:10s}: {p}/{n}")
    total_p = sum(v[0] for v in stats.values())
    total_n = sum(v[1] for v in stats.values())
    if total_n:
        print(f"  合计       : {total_p}/{total_n}  通过率 {total_p / total_n:.1%}")

for name in ["dataset.jsonl", "blanks.jsonl"]:
    score(ROOT / name)
```

**需要观察的现象**：

1. 输出按类型汇总 present / absent / order / table（/ baseline）的通过数与总数，逐条失败时打印 `id` 与失败说明；
2. `blanks.jsonl` 的唯一一条 baseline 测试对应的 `blank_book_pg1_pg1_repeat1.md` 是 **0 字节空文件**——空白页检查 `base_content_len > max_length` 不成立，直接通过；
3. headers_footers 子目录里的测试能找到镜像子目录下的 md 文件。

**预期结果**：参考输出是 olmOCR 自己的产出，绝大多数乃至全部测试应通过；如果出现个别 table 失败，失败说明会指出是哪个单元格的哪条邻居关系不满足。**待本地验证**：具体通过率以实际运行输出为准；若要包含 math 类型，先执行 `playwright install chromium` 再把 `SKIP_TYPES` 置空。

**延伸思考**（对照下一讲）：你的迷你判分器是「全部测试拉通算一个总通过率」，而真实的 `benchmark.py` 是**按 JSONL 文件分组、先算组内通过率再对组取平均**的两级聚合，并用 bootstrap 重采样给出置信区间。想想为什么混合算总分会让「测试条数多的类别」主导总分，两级聚合又是怎么解决这个问题的——带着这个问题进入 u5-l2。

## 6. 本讲小结

- olmOCR-Bench 的设计哲学是**像单元测试一样评测 OCR**：对每页 PDF 写简单、无歧义、机器可校验的「事实」，全部 pass/fail，拒绝编辑距离这类软指标——因为后者既冤枉可接受的输出，又放过语义级错误。
- `TestType` 八个枚举值对应七个测试类：present/absent（文字出现/不出现，`first_n`/`last_n` 窗口专治页眉页脚）、order（相对阅读顺序）、format（标题/粗体/斜体）、table（单元格及邻居关系，HTML 表格才能表达 rowspan）、math（KaTeX 渲染后语义比较）、baseline（空白页/重复/字符集底线）、footnote（三种上标形态）。
- `normalize_text` 是七步流水线：`<br>`→空格 → 剥粗体/斜体与 `<b>`/`<i>` 标签 → 空白压缩 → NFC → 花哨字符查表替换。它把「Markdown 允许但忽略、Unicode 拉平」两条原则落成代码，且**顺序敏感**（全角下划线的「穿越」是最生动的例子）。
- 判定的通用骨架是「先归一、再模糊、后判定」：阈值由 `max_diffs` 按公式 \( \text{threshold} = 1 - \frac{\text{max\_diffs}}{\text{len(查询)}} \) 推出，模糊引擎是 `rapidfuzz.partial_ratio`（出现性）与 `fuzzysearch.find_near_matches`（位置性）。
- `load_single_test` 按 `type` 字段把 JSONL 一行分发成对应测试对象，**构造即校验**（MathTest 构造时即渲染参考公式）；`load_tests` 用线程池并行加载、容忍空行、全局查重 id，加载与 `save_tests` 互为逆操作。
- 这套测试对象不止用于评测：`benchmark.py` 的评分、`grpo_train.py` 的 RL 奖励、`mine_html_templates.py` 的合成数据自检，消费的都是同一个 `tests.py`。

## 7. 下一步学习建议

本讲你掌握了「单条测试怎么判定」，下一讲 u5-l2（`olmocr-bench-runner-and-scoring`）解决「分数怎么算」：`benchmark.py` 如何把 PDF 与 `_pg{页号}_repeat{重复号}.md` 输出文件配对、并发跑测试、按 JSONL 文件两级聚合、用 bootstrap 给出置信区间，以及 `report.py` 如何生成 HTML 报告。你综合实践里那个「拉通算总分」的缺陷，正是下一讲要正面回答的问题。

随后 u5-l3 精读两个判定引擎：`katex/render.py`（无头浏览器渲染 + MathML/span 邻居匹配，本讲只掀了一角）与 `table_parsing.py`（含 rowspan/colspan 的表格结构解析）。

在此之前，推荐两个热身阅读：① [tests/test_tests.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_tests.py) ——给评测器写的单元测试，几乎为每个测试类都准备了正反用例，是免费的练习题库；② [olmocr/train/grpo_train.py:556-578](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L556-L578) ——先瞥一眼「测试通过率如何变成强化学习的奖励」，为单元 6 埋个伏笔。
