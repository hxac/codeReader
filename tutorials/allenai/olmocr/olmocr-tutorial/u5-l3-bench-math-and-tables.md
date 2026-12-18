# olmOCR-Bench（三）：数学公式渲染对比与表格解析

## 1. 本讲目标

olmOCR-Bench 的八种测试类型（见第 5 单元第 1 讲）中，`math` 和 `table` 是最特殊的两种：它们校验的不是"某段文字出现没出现"，而是**数学公式的语义**和**表格的行列结构**——这两样东西用普通的字符串匹配完全没法判断。

本讲结束后，你应该能够：

1. 说清楚为什么数学公式评测不能靠字符串比较或编辑距离，以及 olmOCR-Bench 定义的"公式等价"到底是什么含义。
2. 读懂 [olmocr/bench/katex/render.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py) 中 `render_equation`（把 LaTeX 交给真实浏览器渲染）和 `compare_rendered_equations`（两级判定算法）的完整实现。
3. 读懂 [olmocr/bench/table_parsing.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/table_parsing.py) 中 `TableData` 数据模型、HTML 表格的 occupancy 铺格子算法，以及 `parse_html_tables` / `parse_markdown_tables` 两个入口。
4. 理解 `MathTest` 与 `TableTest` 如何把这两个校验器接入单元测试式评测，并知道 GRPO 强化学习（第 6 单元）复用的正是这一套能力。

## 2. 前置知识

本讲是高级（advanced）阶段内容，承接 u5-l1（olmOCR-Bench 的八种 TestType、`normalize_text`、`load_single_test`）。下面这些术语如果陌生，建议先补一补：

- **LaTeX**：一种数学排版语言，例如 `\frac{a}{b}` 表示分数 a/b，`\sum_{i=1}^{n}` 表示求和。同一个数学含义可以有很多种 LaTeX 写法，这是本讲一切问题的根源。
- **KaTeX**：一个 JavaScript 库，能在浏览器里把 LaTeX 字符串渲染成漂亮的公式。渲染结果是一个 DOM 树（页面上的节点结构），同时附带一份 **MathML**（数学标记语言，公式语义的标准序列化格式，读屏软件用它理解公式）。
- **DOM 与 bounding box**：浏览器把 HTML 解析成 DOM 树，每个可见元素都有一个"包围盒"（bounding box），即它在页面上的位置和宽高（`getBoundingClientRect()` 返回 x、y、width、height）。
- **Playwright**：微软的浏览器自动化库，能让 Python 代码驱动一个真实的 Chromium 浏览器：加载 HTML、执行 JavaScript、读取页面状态。
- **SQLite**：一个单文件嵌入式数据库，本讲中用来做渲染结果缓存。
- **BeautifulSoup（bs4）**：Python 的 HTML/XML 解析库，本讲中用于解析 MathML 和 HTML 表格。
- **rowspan / colspan**：HTML 表格中，一个单元格可以用 `rowspan="2"` 纵向合并 2 行、`colspan="3"` 横向合并 3 列。这是表格解析的难点所在。
- **回溯搜索（backtracking）**：一种递归搜索算法，逐个给元素分配候选，失败就撤销上一步换下一个候选，`compare_rendered_equations` 的第二级判定用的就是它。
- **rapidfuzz 的 `fuzz.ratio`**：模糊字符串相似度，返回 0~100 的分值，u5-l1 已介绍过它配合 `max_diffs` 的用法，本讲 `TableTest` 还会用到。

## 3. 本讲源码地图

| 文件 | 作用 |
| --- | --- |
| [olmocr/bench/katex/render.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py) | 数学公式校验器：`render_equation` 用 Playwright + KaTeX 渲染公式并提取 span 几何信息与 MathML；`compare_rendered_equations` 两级判定两个渲染结果是否等价。 |
| [olmocr/bench/katex/__init__.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/__init__.py) | 包入口，把两个核心函数原样再导出，外部从 `olmocr.bench.katex` 导入即可。 |
| [olmocr/bench/katex/katex.min.js](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/katex.min.js) / [katex.min.css](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/katex.min.css) | 随仓库打包的 KaTeX 库本体，渲染时从本地文件加载，不需要联网。 |
| [olmocr/bench/table_parsing.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/table_parsing.py) | 表格校验器底座：`TableData` 格子图模型、`_build_table_data_from_specs` 铺格子算法、`parse_html_tables` / `parse_markdown_tables` 两个解析入口。 |
| [olmocr/bench/tests.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py) | `MathTest`（L548-L613）与 `TableTest`（L341-L480）把上面两个校验器接入评测体系。 |
| [tests/test_katex_render.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_katex_render.py) | 公式判定的行为规范：几十组"应判等/应判不等"的公式对，是理解判定边界的最佳材料。 |
| [tests/test_table_parsing.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_table_parsing.py) | 表格解析的行为规范：rowspan/colspan、多层表头、`is_rectangular` 等各种场景的断言。 |
| [olmocr/bench/sample_data/dataset.jsonl](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/sample_data/dataset.jsonl) | 样例测试集，本讲引用其中的 math 与 table 测试行。 |
| [pyproject.toml](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/pyproject.toml) | `bench` extra 声明了 `playwright` 与 `lxml`（本讲运行实践所需）；KaTeX 资产经 package-data 打进安装包。 |

## 4. 核心概念与源码讲解

本讲拆成 4 个最小模块：

1. **模块一**：为什么公式要"渲染后对比"，以及 `compare_rendered_equations` 的两级判定算法。
2. **模块二**：`render_equation` 渲染流水线（Playwright + KaTeX + SQLite 缓存 + 线程模型），以及 `MathTest` 如何使用它。
3. **模块三**：`TableData` 格子图模型与 occupancy 铺格子算法。
4. **模块四**：`parse_html_tables` / `parse_markdown_tables` 两个解析入口，以及 `TableTest` 如何用邻接关系写断言。

### 4.1 模块一：渲染对比的动机与 `compare_rendered_equations` 判定算法

#### 4.1.1 概念说明

先建立一个直觉：**LaTeX 是排版语言，不是数学语义。**同一个公式在 LaTeX 里有无穷多种写法：

| 两种写法 | 数学含义 |
| --- | --- |
| `\sum_{i=1}^{n} x_i` 与 `\sum\limits_{i=1}^{n} x_i` | 完全相同的求和 |
| `T_{ij}^{kl}` 与 `T^{kl}_{ij}` | 上下标顺序互换的同一张量记号 |
| `\begin{align*}a+b\end{align*}` 与 `\begin{aligned}a+b\end{aligned}` | 同一公式的两种环境包裹 |
| `\newcommand{\ab}{\alpha + \beta}\ab` 与 `\alpha + \beta` | 宏展开前后的同一公式 |
| `\to` 与 `\rightarrow` | 同一个箭头符号的两种命令 |

如果用字符串相等（甚至编辑距离）来判分，上面每一组都会被误判为"模型转写错误"。反过来，编辑距离还可能把**真正不同的公式**放过——这正是 u5-l1 里说过的"全文编辑距离对合法换序过严、对符号互换过松"在数学场景下的极端版本。

olmOCR-Bench 的解法是：**把两侧的 LaTeX 都丢进真实浏览器渲染出来，再比较渲染结果**。注意，这个"比较"也不是拍脑袋的像素相似度——当前实现比较的是两个层次：

1. **MathML 包含检测**（快路径）：KaTeX 渲染时会同时产出公式的 MathML 语义树，把参考公式与模型输出的 MathML 归一化后，检查"参考是否包含在模型输出里"。
2. **字符几何邻接匹配**（慢路径）：把渲染页面上每个最小文本 span（连同其包围盒）提取出来，用回溯搜索给两边的字符一一配对，并要求配对后上下左右的邻接关系一致。

由此得到本模块最重要的定义——olmOCR-Bench 里所谓"两个公式等价"，指的是**渲染等价（排版出来长得一样）**，而不是**数学等价**。一个绝佳的反例就写在仓库测试里：`\frac{a}{b}` 和 `a / b` 数学上完全相等，但一个渲染成上下分数、一个渲染成斜杠式，判定为**不等价**（见 4.1.4 实践）。同时也要澄清一点：代码中**没有**像素相似度比较的实现——它比像素更"结构化"，比较的是字符的位置关系。`tests.py` 里还留着两行被注释掉的 `save(...png)` 调用，是早期图像方案的残迹，当前已不可运行（`RenderedEquation` 上根本没有 `save` 方法）：[olmocr/bench/tests.py:610-611](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L610-L611)。

#### 4.1.2 核心流程

`compare_rendered_equations(reference, hypothesis)` 接收两个已渲染结果，返回 `bool`。整体流程：

```text
输入: reference(标准答案的渲染结果), hypothesis(模型输出的渲染结果)

第一级: MathML 包含检测（快速路径）
  1. 从 MathML 中取 <semantics> 的内容,去掉 <annotation>(KaTeX 会把
     原始 LaTeX 源码塞进 annotation,不去掉就退化成字符串比较)
  2. 归一化: 删除所有空白字符与零宽字符(\u200a-\u200d, \u2060, \ufeff)
  3. 若 normalize(reference_mathml) 是 normalize(hypothesis_mathml) 的子串 → True

第二级: 字符几何邻接匹配（回退路径,MathML 不同时才走）
  4. 过滤空白 span,把多字符 span 按字符数等宽拆成单字符伪 span
  5. 为参考侧每个字符找 hypothesis 侧同文字候选;只要有一个字符
     没有任何候选 → False
  6. 分别计算两侧每个字符的"最近邻"(上/下/左/右,横向偏差 ≤ 5px)
  7. 回溯搜索: 尝试把参考侧每个字符一一分配给 hypothesis 侧不同字符,
     且分配后两侧的四方向邻接关系必须一致
  8. 找到一组完整分配 → True;穷尽所有可能 → False
```

方向性上要特别注意：两级判定都是**"参考 ⊆ 假设"**的方向——模型输出可以比标准答案**多**东西（比如套了一层 align 环境、前面多写了一段文字），但不能**少**。第一级是子串包含；第二级要求参考侧每个字符都能被分配到假设侧。

#### 4.1.3 源码精读

**第一级的三个关键片段。**先看 `extract_inner`——把 MathML 语义树从 `<semantics>` 里剥出来，同时剔除 `<annotation>`：

[olmocr/bench/katex/render.py:422-434](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py#L422-L434) —— 用 BeautifulSoup 以 xml 模式解析 MathML，找到 `<semantics>` 节点后拼接除 `<annotation>` 以外的所有子节点；没有 `<semantics>` 时退回整棵树。KaTeX 的 MathML 里 `<annotation encoding="application/x-tex">` 存的是**原始 LaTeX 源码**，如果忘了剔除，这一步就退化成 LaTeX 字符串比较，所有合法变体都会被判错——这是整个函数最容易被忽视但最关键的一行。

[olmocr/bench/katex/render.py:437-438](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py#L437-L438) —— `normalize` 用一条正则删除所有空白和零宽字符（含 BOM `\ufeff`、词连接符 `\u2060` 等），KaTeX 输出的 MathML 带大量换行缩进，删掉后才能做包含判断。

[olmocr/bench/katex/render.py:440-443](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py#L440-L443) —— 第一级判定本体：`reference_inner in hypothesis_inner`。子串包含而非相等，所以假设侧的 align 环境包裹、前后附加内容都能容忍。

**第二级从 span 预处理开始。**

[olmocr/bench/katex/render.py:445-449](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py#L445-L449) —— 先声明变量（注意命名陷阱，见下方提示），然后过滤掉纯空白 span，并把 span 内部的空白也删掉（如 `"a b"` 变 `"ab"`）。

> **读源码提示**：[L445](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py#L445) 写的是 `H, R = reference.spans, hypothesis.spans`——H 装的是**参考侧**、R 装的是**假设侧**，与后文 `hyp_neighbors = compute_neighbors(H)`、`ref_neighbors = compute_neighbors(R)` 的变量名正好相反。跟着赋值读，不要被名字带偏。

[olmocr/bench/katex/render.py:451-467](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py#L451-L467) —— `expand_span_info` 把一个多字符 span（比如函数名 `sin` 或数字 `23`）拆成单字符伪 span：每个字符分到 `width/字符数` 的宽度，x 坐标按序号偏移。这是一个**等宽近似**——KaTeX 的 span 不提供字符级坐标，这里假设字符在 span 内均匀分布，对于绝大多数公式够用。

[olmocr/bench/katex/render.py:469-473](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py#L469-L473) —— 构建候选表：参考侧第 i 个字符能匹配假设侧所有同文字字符。若某参考字符在假设侧**一个候选都没有**，立即返回 `False`——即"假设侧缺字符"是硬失败，而"假设侧多字符"不在此步受罚。

[olmocr/bench/katex/render.py:475-508](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py#L475-L508) —— `compute_neighbors`：对每个字符，以其包围盒**中心点**为基准，在四个方向各找最近的邻居。以"上"为例，判定条件是 `ocy < cy and abs(ocx - cx) <= tol`（`tol=5`，即 CSS 像素）：对方中心在我的上方，且横向几乎对齐。分数的分子在分母正上方、求和号的上标在求和号正上方，这些 2D 排版关系就这样被编码成图结构。

[olmocr/bench/katex/render.py:513-549](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py#L513-L549) —— 回溯搜索主体。递归函数 `backtrack(i)` 尝试给参考侧第 i 个字符分配一个未占用的假设侧候选；每做一次分配就检查四个方向的邻接一致性（[L526-541](https://github.com/allenai/olmocr/blob/f7cfe4c22098b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py#L526-L541)）：若邻居已分配，则两侧邻居的分配必须相同；若未分配，则要求假设侧邻居的文字与参考侧邻居一致。全部 n 个参考字符分配成功返回 `True`；穷尽候选后回退（`used[cand] = False`），彻底失败返回 `False`。最坏情况是指数级搜索，但公式的字符数通常只有几十个，加上同文字候选剪枝，实践中足够快。

#### 4.1.4 代码实践

**实践目标**：不写一行渲染代码，先从仓库自带的行为规范测试里，把"判定边界"整理成一张表——这是读懂这个校验器最快的路径。

**操作步骤**：

1. 打开 [tests/test_katex_render.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_katex_render.py)。
2. 把下面这些用例找出来，记录"公式对 → 断言结果"：

| 用例（行号） | 公式对 | 断言 | 说明 |
| --- | --- | --- | --- |
| [test_exact_match L7-10](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_katex_render.py#L7-L10) | `a+b` vs `a+b` | True | 完全相同 |
| [test_whitespace_difference L12-15](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_katex_render.py#L12-L15) | `a+b` vs `a + b` | True | 空白无关 |
| [test_not_found L17-20](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_katex_render.py#L17-L20) | `c-d` vs `a+b` | False | 完全不同 |
| [test_align_block_contains_needle L22-25](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_katex_render.py#L22-L25) | `a+b` vs `\begin{align*}a+b\end{align*}` | True | 假设侧多环境包裹 OK |
| [test_fraction_vs_divided_by L83-86](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_katex_render.py#L83-L86) | `\frac{a}{b}` vs `a / b` | **False** | 数学等价但排版不同 |
| [test_different_bracket_types L88-91](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_katex_render.py#L88-L91) | `\left[ a+b \right]` vs `\left\{ a+b \right\}` | False | 括号类型不同 |
| [test_inline_vs_display_style_fraction L93-96](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_katex_render.py#L93-L96) | `\frac{1}{2}` vs `\displaystyle\frac{1}{2}` | True | 显示样式开关无关 |
| [test_tensor_notation_equivalent L133-136](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_katex_render.py#L133-L136) | `T_{ij}^{kl}` vs `T^{kl}_{ij}` | True | 上下标顺序无关 |
| [test_newcommand_expansion L199-202](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_katex_render.py#L199-L202) | `\alpha+\beta` vs `\newcommand{\ab}{...}\ab` | True | 宏展开后相同 |
| [test_arrow_vs_to L220-223](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_katex_render.py#L220-L223) | `\to` vs `\rightarrow` | True | 同符号异命令 |

3. 注意有两个用例被 `@unittest.skip` 标记跳过（[L53](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_katex_render.py#L53) 的 `\bar` vs `\overline`、[L113](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_katex_render.py#L113) 的 `\mathbf` vs `\boldsymbol`），读一下跳过理由。

**需要观察的现象**：同样是"数学上说得通"的差异，为什么 `T_{ij}^{kl}` vs `T^{kl}_{ij}` 判等，而 `\frac{a}{b}` vs `a / b` 判不等？

**预期结果**：判定的分水岭是**渲染后的视觉/几何形态**——上下标交换渲染结果完全一样（第一级 MathML 也一致）；分数与斜杠除式渲染出来是两种排印形态，所以判不等。跳过的两个用例则说明边界上仍有争议：`\bar` 与 `\overline` 目前也判不等（视觉上有细微差异），社区还在争论是否应该放宽。

#### 4.1.5 小练习与答案

**练习 1**：如果把 4.1.3 里"剔除 `<annotation>`"那一步去掉，`compare_rendered_equations` 的行为会变成什么样？哪类合法变体会开始误判？

**答案**：`<annotation>` 里是 KaTeX 保存的原始 LaTeX 源码。去掉剔除逻辑后，两串 MathML 的归一化结果里会保留两份原始 LaTeX 字符串，包含判断实际上变成"LaTeX 源码级别的比较"。于是 `\sum_{i=1}^{n} x_i` vs `\sum\limits_{i=1}^{n} x_i`、`T_{ij}^{kl}` vs `T^{kl}_{ij}` 这类只在源码写法上不同、渲染结果一致的变体会全部判错——正是这个校验器要消灭的误判。

**练习 2**：模型输出比标准答案多了一段正文文字（如公式前多了 `\text{area evolute }`），`compare_rendered_equations` 会不会因此判失败？依据哪段代码？

**答案**：不会。第一级是子串**包含**（`reference_inner in hypothesis_inner`，[L440-443](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py#L440-L443)）；第二级只要求参考侧的每个字符都能分配到假设侧（[L469-473](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py#L469-L473)），假设侧多余的字符不需要被分配。仓库测试 [test_text_added L124-131](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_katex_render.py#L124-L131) 正是这种情况，断言为 True。

**练习 3**：为什么第二级匹配用回溯搜索，而不是简单的"按文字统计字符集合是否一致"？

**答案**：字符集合一致无法保证**几何结构**一致。比如 `x_{i,j}` 与 `x_{j,i}` 字符集合完全相同，但下标内容互换后渲染出来的邻接关系不同（`i` 和 `j` 相对于 `x` 和逗号的位置变了），回溯中的邻接一致性检查（[L526-541](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py#L526-L541)）会拒绝这种分配。[test_subscript_order_invariance L153-156](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_katex_render.py#L153-L156)（名字反讽地写着 invariance，断言却是 False）验证了这一点。

### 4.2 模块二：`render_equation` 渲染流水线与 `MathTest` 接入

#### 4.2.1 概念说明

`compare_rendered_equations` 的输入不是 LaTeX 字符串，而是 `RenderedEquation` 对象——把字符串变成这个对象的过程由 `render_equation` 完成。它做的事听起来很"重"：启动一个真实的 Chromium 浏览器、加载 HTML、执行 KaTeX、读取 DOM。一个基准测试要对几千个公式各渲染一次，如果每次都冷启动浏览器，评测根本跑不完。所以这个模块的工程重点是三个：

1. **渲染产物是什么**：`RenderedEquation` = MathML 字符串 + span 列表（每个 span 是"文字 + 包围盒"），外加可选的 `error` 字段（渲染失败时存错误信息）。
2. **缓存**：以公式字符串和渲染参数的 SHA1 为键，存进用户主目录下的 SQLite 单文件数据库，重复评测时几乎零开销。
3. **并发模型**：固定 8 个线程的线程池，每个线程持有一个自己的浏览器实例（Playwright 的同步 API 不能跨线程共享实例），渲染工作实际发生在 Chromium 子进程里，Python 线程只是在等 I/O。

`MathTest` 则是这个校验器在评测体系里的"壳"：加载测试时就把标准答案公式渲染好存起来（每个测试只渲染一次），跑测试时从模型输出的 markdown 里把所有公式抠出来，逐个渲染、逐个比对。

#### 4.2.2 核心流程

`render_equation(equation, ...)` 的流程：

```text
1. eq_hash = sha1("公式|背景色|文字色|字号")
2. 查 SQLite 缓存,命中直接返回(渲染失败的记录也会被读回)
3. 未命中 → 提交到 8 线程的线程池:
   a. 取当前线程专属的 Chromium 浏览器实例(没有则启动一个)
   b. 新建页面: 注入内联样式(居中、背景/文字色、字号)
      + 从本地文件加载 katex.min.css 和 katex.min.js
   c. 在页面里执行 katex.render(公式, 容器, {displayMode: true, throwOnError: true})
   d. KaTeX 报错 → 返回带 error 的 RenderedEquation(不抛异常)
   e. 提取所有"叶子 span"(无子节点且含非空白文字)的文字与包围盒
   f. 提取 .katex-mathml 里的 MathML 字符串
4. 渲染成功且开缓存 → 写回 SQLite
5. 返回 RenderedEquation(mathml, spans)
```

`MathTest.run(content)` 的流程：

```text
1. 从模型输出的 markdown 里按四种定界符抽取公式:
   \( ... \)、\[ ... \]、$$ ... $$、$ ... $
   (每抽完一种定界符就把原文中对应片段整体替换为空串,
    防止同一段公式被后面的 $ 模式重复抽取)
2. 若某条公式与标准答案的 LaTeX 源码完全相同 → 直接通过(短路,省渲染)
3. 否则按 fuzz.ratio 相似度从高到低排序,逐条:
   render_equation(公式) → compare_rendered_equations(参考, 该渲染)
4. 任一条通过 → 通过;全部失败 → 返回失败原因
```

#### 4.2.3 源码精读

**渲染产物的数据结构。**

[olmocr/bench/katex/render.py:129-147](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py#L129-L147) —— 三个 frozen dataclass：`BoundingBox`（x/y/width/height 四个浮点数）、`SpanInfo`（文字 + 包围盒）、`RenderedEquation`（mathml + spans + 可选 error）。它们都是不可变的，方便缓存与并发传递。

**缓存键与缓存表。**

[olmocr/bench/katex/render.py:150-155](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py#L150-L155) —— `get_equation_hash` 把"公式|背景色|文字色|字号"四元组拼成字符串做 SHA1。渲染参数进键，意味着改字号后旧缓存不会误命中。

[olmocr/bench/katex/render.py:34-59](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py#L34-L59) —— `EquationCache` 在 `~/.cache/olmocr/bench/equations/cache.db` 建一张 `equations` 表，四个字段：`eq_hash`（主键）、`mathml`、`spans`（JSON 序列化的 span 列表）、`error`。所有方法都先拿 `threading.Lock`，因为渲染线程池会并发读写。

[olmocr/bench/katex/render.py:61-88](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py#L61-L88) 与 [olmocr/bench/katex/render.py:90-112](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py#L90-L112) —— `load` 与 `save`。`load` 对带 `error` 的行返回"只有错误信息、spans 为空"的对象，使渲染失败的公式也能被缓存语义覆盖。

不过这里有一处值得留意的**遗留设计**：[render.py:407-409](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py#L407-L409) 的 `render_equation` 只在 `not rendered_eq.error` 时调用 `save`——也就是说失败结果**目前不会**写入缓存（虽然表结构支持）。理解这类"schema 支持但写入路径未用"的细节，是读真实工程代码的必修课。

**线程模型。**

[olmocr/bench/katex/render.py:158-209](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py#L158-L209) —— 模块级 `_render_executor = ThreadPoolExecutor(max_workers=8)`，配合 `threading.local()` 让**每个工作线程**惰性启动并持有自己的 Playwright + Chromium（`_BrowserOwner`）。浏览器实例的清理用 `weakref.finalize` 挂在 owner 对象上，进程退出时还有 `atexit` 兜底关闭线程池（[L166-172](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py#L166-L172)）。为什么是"线程 + 同步 Playwright"而不是"协程 + 异步 Playwright"？因为同步 API 的每个实例绑定到创建它的线程、不能跨线程使用，所以并行渲染要么整体改异步、要么用"每线程一个实例"的写法；这里选了后者——写法最简单，且真正的排版计算发生在 Chromium 子进程里，Python 线程只是在等 I/O，不吃 GIL 的亏。

**浏览器内渲染 `_do_render`。**

[olmocr/bench/katex/render.py:240-241](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py#L240-L241) —— 渲染前检查 `katex.min.css` / `katex.min.js` 是否在脚本同目录（仓库已自带，且经 [pyproject.toml:141-147](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/pyproject.toml#L141-L147) 的 package-data 打进安装包），缺失直接抛 `FileNotFoundError`，不做任何联网下载。

[olmocr/bench/katex/render.py:283-308](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py#L283-L308) —— 在页面里执行 `katex.render(...)`，`displayMode: true`（行间公式风格）、`throwOnError: true`。KaTeX 抛错时**不向外传播异常**，而是返回 `RenderedEquation(mathml=错误信息, spans=[], error=错误信息)`——渲染失败被当成一种"结果"，让上层可以记录、跳过。这里也解释了为什么 `\frac{1}{2}` 与 `\displaystyle\frac{1}{2}` 判等：整个页面本来就在 displayMode 下渲染，两者产物相同。

[olmocr/bench/katex/render.py:322-342](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py#L322-L342) —— 用一段 JS 提取所有**叶子 span**（`span.children.length === 0` 且含非空白文字）的 `textContent` 与 `getBoundingClientRect()`。只取叶子节点很关键：KaTeX 的 DOM 有深层嵌套（根式套分数套上标），取最内层才能拿到"一个字符群一个包围盒"的粒度。

[olmocr/bench/katex/render.py:349-354](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py#L349-L354) —— 从 `.katex-mathml math` 节点提取 MathML。KaTeX 渲染产物同时包含视觉层（`.katex-html`）和语义层（`.katex-mathml`，隐藏不显示、供读屏与语义程序使用），span 来自前者、MathML 来自后者，正好对应 4.1 的两级判定。

**入口函数与 MathTest。**

[olmocr/bench/katex/render.py:377-411](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py#L377-L411) —— `render_equation`：算 hash → 查缓存 → 提交线程池 → 等结果 → 成功则写缓存。`use_cache=False` 可强制重渲染（仓库测试统一用它，保证断言不受缓存状态影响）。

[olmocr/bench/tests.py:554-564](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L554-L564) —— `MathTest.__post_init__` 在**测试对象构造时**就渲染标准答案公式存进 `self.reference_render`，渲染不出来直接 `ValidationError`。注意连带效应：`load_single_test` 一条 math 测试就会触发一次浏览器渲染，所以加载含 math 的数据集需要环境里装好 Playwright 和 Chromium。

[olmocr/bench/tests.py:566-590](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L566-L590) —— `MathTest.run` 的公式抽取：四种定界符模式依次 findall，并把已匹配片段从 `modified_content` 中整体抹掉再进行下一轮，防止 `\(...\)` 里的内容被 `$...$` 模式二次抽取。`ignore_dollar_delimited` 字段（[L552](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L552)）可关闭后两种模式，用于"只认标准定界符"的数据集。

[olmocr/bench/tests.py:592-613](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L592-L613) —— 判定主体：源码级完全相等则短路通过（渲染太贵，能省则省）；否则按 `fuzz.ratio` 相似度降序渲染候选（最像的排最前，找到匹配就提前退出），逐条 `compare_rendered_equations`。全部失败返回明确原因 `"No match found for ... anywhere in content"`——延续 u5-l1 说的"失败必须给出可读理由"风格。

#### 4.2.4 代码实践

**实践目标**：亲手渲染一条真实测试集里的公式，观察 `RenderedEquation` 里到底装了什么，并验证缓存生效。

**操作步骤**：

1. 确认环境（本实践需要浏览器，属重量级）：
   - `pip install "olmocr[bench]"`（`playwright` 与 `lxml` 都在 bench extra 中，见 [pyproject.toml:92-106](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/pyproject.toml#L92-L106)）
   - `python -m playwright install chromium`（这一步来自 [render.py:8-9](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py#L8-L9) 的官方说明；Playwright 启动的 Chromium 默认无头，无需显示器）
2. 新建脚本 `render_practice.py`（**示例代码**，非仓库自带）：

```python
from olmocr.bench.katex import render_equation  # 经 __init__.py 再导出的入口

eq = render_equation("e^{i \\pi}+1=0")  # 取自样例测试集 mathfuncs_03
print("mathml:", eq.mathml[:300])
print("spans 数量:", len(eq.spans))
for s in eq.spans:
    print(f"  text={s.text!r} box=(x={s.bounding_box.x:.1f}, y={s.bounding_box.y:.1f}, "
          f"w={s.bounding_box.width:.1f}, h={s.bounding_box.height:.1f})")
```

3. 运行两次，并在两次运行之间观察 `~/.cache/olmocr/bench/equations/` 目录（`cache.db` 应已生成；第二次运行明显更快且不再打印浏览器启动痕迹）。
4. 把 `render_equation(...)` 换成 `render_equation("e^{i \\pi}+1=0", debug_dom=True)` 再跑一次，对照 [render.py:313-319](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py#L313-L319)，看 KaTeX 生成的 DOM HTML 长什么样。

**需要观察的现象**：MathML 字符串里的 `<semantics>` 与 `<annotation encoding="application/x-tex">` 结构；spans 中 `+`、`1`、`=` 这类小 span 与 `e` 的包围盒坐标差异；第二次运行命中缓存的速度变化。

**预期结果**：能打印出带 `<semantics>` 的 MathML 和若干个 span；`e` 的 y 坐标高于 `+` 和 `1`（上标）；缓存数据库文件出现且第二次运行显著加速。具体 span 坐标数值依赖 Chromium 版本，**待本地验证**。

#### 4.2.5 小练习与答案

**练习 1**：`MathTest` 为什么在 `__post_init__`（加载时）就渲染参考公式，而不是每次 `run` 时现渲染？

**答案**：一个测试对象可能被反复 `run`（同一页多个候选输出、多次评测运行），参考公式是常量，加载时渲染一次即可；加上 SQLite 缓存，跨进程的重复评测也几乎零成本。反过来，假设侧公式是每次 `run` 才出现的动态内容，只能现渲染（[tests.py:601-608](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L601-L608)）。

**练习 2**：渲染一个 LaTeX 语法错误的字符串（如 `\frac{a`），`render_equation` 会抛异常吗？返回什么？

**答案**：不会抛。KaTeX 因 `throwOnError: true` 在页面里抛错，但 JS 侧 catch 住把错误消息返回（[render.py:283-301](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py#L283-L301)），Python 侧封装为 `RenderedEquation(mathml=错误消息, spans=[], error=错误消息)`（[render.py:303-308](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py#L303-L308)）。

**练习 3**：`MathTest.run` 为什么要"按 fuzz 相似度排序"后再逐条渲染？

**答案**：渲染是昂贵操作（每次一个浏览器页面 round-trip），把与参考最相似的候选排最前，一旦命中即可提前返回，最坏情况才需要渲染全部候选。这是"便宜的先算、贵的后算、能省则省"的通用工程手法，与"源码级完全相等直接短路"（[tests.py:592-595](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L592-L595)）属于同一条优化链。

### 4.3 模块三：`TableData` 格子图模型与 occupancy 铺格子算法

#### 4.3.1 概念说明

表格比公式更"结构性"：评测关心的不是表格里有没有某个词，而是**某个单元格的上下左右各是什么**——例如断言"数值 100 的左边是指标'收入'、上边是表头'Q1'"。要做这种断言，第一步是把 HTML/Markdown 表格解析成统一的、带坐标的结构。

难点在 rowspan/colspan。HTML 允许一个单元格跨多行多列，所以"表格"不能简单存成二维数组——被合并覆盖的位置没有自己的内容。olmOCR 的 `TableData` 用三个互相配合的结构解决：

1. **`cell_text`**：从 `(行号, 列号)` 到文字的映射，**只在 span 的起点格存一次**。例如第 0 行有个 `colspan=2` 的表头，文字只存在 `(0,1)`，`(0,2)` 这个键不存在。
2. **`heading_cells`**：哪些格子是"表头"（`<th>` 或 `<thead>` 里的格子）。表头可能是多层的（"2024 销售数据"下面分"上半年/下半年"，再下面分"Q1..Q4"，再下面是月份），所以提供"沿着某个方向一路走到底，收集途经的所有表头"的查询方法。
3. **四方向邻接关系**：`up/down/left/right_relations`，每个格子映射到该方向上紧邻的格子**集合**。注意是集合——一个 `rowspan=2` 的格子右边可能挨着上下两行两个不同的格子，所以一个方向可以有多于一个邻居。

还有一个整体健康度标志 `is_rectangular`：把 occupancy 网格铺满之后，如果存在"洞"（有位置没被任何格子覆盖），就说明这张表在结构上是残缺/错位的（模型转写常见病），设为 `False`。

`_build_table_data_from_specs` 是这一切的施工算法，它做的事和浏览器渲染 HTML 表格的布局算法是同一个思想：**逐行从左到右找空位，跳过被上方 rowspan 占用的列**。

#### 4.3.2 核心流程

```text
输入: row_specs —— 每行一个列表,每个单元格 {text, rowspan, colspan, is_heading}

铺格子(occupancy):
  active_rowspans: 每列一个"还剩几行"的计数器(装着占用该列的格子 id)
  对每一行:
    列指针 col 从 0 出发
    │ 若该列仍被上方 rowspan 占用 → 该格填那个格子的 id,计数减 1,col 右移
    │ 否则取下一个 spec,登记 cell_text[(行, col)] = text
    │   按 colspan 把格子 id 填进连续的几列
    │   若 rowspan > 1 → 在这些列上登记 active_rowspans = (格子id, rowspan-1)
    └  col 右移 colspan 格
  收尾: 若还有未耗尽的 rowspan → 自动补出额外的占位行(防止越界 span 丢行)

归一: 按实际出现过的最大列号统一表格宽度(短行补 None,长行截断)
建边: 对每个格子,从其 span 的四条边分别向外扫描,
      碰到的第一个"别的格子"即该方向的邻居
输出: TableData(cell_text, heading_cells, 四方向 relations, is_rectangular)
```

表头查询 `_walk_heading_relations` 则是一个沿关系图的小型图搜索：从某格出发沿 `up`（或 `left`）关系不断走，收集途经的表头格子；如果一路走到头一个表头都没有，就把"走到的端点格子"当作事实上的表头返回（例如没有左表头的表，最左列的格子会被当作左表头）。

#### 4.3.3 源码精读

[olmocr/bench/table_parsing.py:8-34](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/table_parsing.py#L8-L34) —— `TableData` 的字段与 docstring。docstring 明确说了两个约定：单元格文字只存一次（colspan 覆盖的位置不在数据里）；由于 rowspan/colspan，一个方向可能返回多个邻居。

[olmocr/bench/table_parsing.py:36-61](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/table_parsing.py#L36-L61) —— `_walk_heading_relations`：`to_visit` 集合驱动的遍历（深度/广度在这里无所谓，因为只要到达关系为空就记为端点）；途经格子若在 `heading_cells` 中就收集；最后把起点自身从结果里剔除。有表头返回表头集合，没有就返回端点集合——这个"端点兜底"让"无表头的表"也能得到合理的左/上表头语义。

[olmocr/bench/table_parsing.py:63-67](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/table_parsing.py#L63-L67) —— `top_heading_relations` / `left_heading_relations` 两个公开方法，分别沿 `up_relations` / `left_relations` 走。

[olmocr/bench/table_parsing.py:102-163](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/table_parsing.py#L102-L163) —— 铺格子主循环。外层 `while spec_idx < total_specs or col_index < len(active_rowspans)` 保证"既消耗完本行所有 spec，也消费完上方 rowspan 的占位"；[L109-115](https://github.com/allenai/olmocr/blob/f7cfe4c22098b6ec950d1c0a464eecf8d/olmocr/bench/table_parsing.py#L109-L115) 是核心三步——占位格直接引用上方格子的 id 并把剩余行数减一；[L137-138](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/table_parsing.py#L137-L138) 用 `(row_idx, col_index)`（即 span 起点）作为格子 id 并存文字；[L153-159](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/table_parsing.py#L153-L159) 对 colspan 覆盖的每一列登记 `active_rowspans`。

[olmocr/bench/table_parsing.py:165-176](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/table_parsing.py#L165-L176) —— 收尾 flush：某格 `rowspan` 超过了实际行数（HTML 里允许）时，把剩余占位自动铺成额外的行，保证 occupancy 不缺行。仓库测试 [test_extra_rowspans_okay](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_table_parsing.py#L160-L184) 验证的正是"rowspan 从最后一行出发 → flush 补出一行 → `is_rectangular` 仍为 True"。

[olmocr/bench/table_parsing.py:181-193](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/table_parsing.py#L181-L193) —— 宽度归一：以"出现过格子的最大列号"为表宽，短行补 `None`、超长截断，使 occupancy 成为一个规整的二维网格。

[olmocr/bench/table_parsing.py:195-244](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/table_parsing.py#L195-L244) —— 建边。以"右邻"为例（[L209-215](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/table_parsing.py#L209-L215)）：对该格子 rowspan 覆盖的**每一行**，从其右边缘向右扫描，跳过 `None` 和自己（跨列时的自引用），把碰到的第一个别的格子加进邻居集合。`rowspan=2` 的格子会为上下两行各找到一个右邻，邻居集合因此可能有多个元素——这正是 docstring 说的"一个方向多个值"。

[olmocr/bench/table_parsing.py:246-260](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/table_parsing.py#L246-L260) —— 组装输出。注意所有关系字典对**每个格子**都补齐键（哪怕值是空集），调用方可以直接 `table_data.up_relations[rowcol]` 不用担心 KeyError；`is_rectangular` 在 [L259](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/table_parsing.py#L259) 一行算出：occupancy 里只要出现一个 `None`（洞）就为 `False`。

#### 4.3.4 代码实践

**实践目标**：先纸笔推演一个带 rowspan 的表格的 occupancy 网格，再用代码验证你的推演（纸笔先行是读懂布局算法最快的办法）。

**操作步骤**：

1. **纸笔推演**。对下面的表格（也是本讲综合实践要用的例子），逐行画网格。规则：每行的 spec 从左往右放进"当前没被占用的最靠左的列"，被上方 rowspan 占用的列先"续命"：

   | 行 | 单元格（spec） |
   | --- | --- |
   | 0（thead） | `季度` / `指标` / `数值`（3 个 th） |
   | 1 | `Q1`（rowspan=2）/ `收入` / `100` |
   | 2 | `支出` / `60`（本行只有 2 个 spec） |
   | 3 | `Q2` / `收入` / `120` |

   推演第 2 行时回答：`支出` 会落在第 0 列还是第 1 列？为什么？

2. **写出你预测的**：`cell_text` 的键集合（特别注意哪些 `(行,列)` 键**不存在**）、`heading_cells`、`up_relations[(2,1)]`（"支出"的上邻）、`down_relations[(0,0)]`（"季度"的下邻）、`is_rectangular`。

3. **代码验证**（下一节的实践会给出完整脚本，这里只验证铺格子部分）：

```python
# 示例代码:只验证第 2 步的预测
from olmocr.bench.table_parsing import parse_html_tables

html = """<table>
  <thead><tr><th>季度</th><th>指标</th><th>数值</th></tr></thead>
  <tbody>
    <tr><td rowspan="2">Q1</td><td>收入</td><td>100</td></tr>
    <tr><td>支出</td><td>60</td></tr>
    <tr><td>Q2</td><td>收入</td><td>120</td></tr>
  </tbody>
</table>"""

data = parse_html_tables(html)[0]
print(sorted(data.cell_text))
print(data.heading_cells)
print("up(2,1) =", data.up_relations[(2, 1)])
print("down(0,0) =", data.down_relations[(0, 0)])
print("is_rectangular =", data.is_rectangular)
```

**需要观察的现象**：`(2,0)` 这个键在不在 `cell_text` 里；`支出` 的坐标是 `(2,1)` 还是 `(2,0)`；两个关系的返回值里装的是哪些格子 id。

**预期结果**：`支出` 落在 `(2,1)`——第 0 列被 `Q1` 的 rowspan 续占（[L109-115](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/table_parsing.py#L109-L115)），所以本行的第一个 spec 只能从第 1 列开始放。`cell_text` 含 11 个键、**不含** `(2,0)`（占位格不产生新键）；`heading_cells = {(0,0),(0,1),(0,2)}`；`up_relations[(2,1)] = {(1,1)}`（上邻是 `收入`）；`down_relations[(0,0)] = {(1,0)}`（下邻是 `Q1` 的起点格）；`is_rectangular = True`。本实践的完整输出在综合实践中再次出现，可与那里互相印证。

#### 4.3.5 小练习与答案

**练习 1**：一个 `rowspan=2` 且起始位置为 `(1,0)` 的格子，会在 `cell_text` 里留下几个键？分别是哪个？occupancy 里它出现在几个位置？

**答案**：`cell_text` 只有一个键 `(1,0)`（span 起点，[L137-138](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/table_parsing.py#L137-L138)）；occupancy 里出现两个位置——`(1,0)` 与 `(2,0)`，后者通过 `active_rowspans` 续占时引用同一个格子 id（[L109-115](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/table_parsing.py#L109-L115)）。

**练习 2**：`_walk_heading_relations` 在什么情况下会返回"根本不是表头的格子"？这个兜底有什么用？

**答案**：从起点沿指定方向走完全程，途经格子没有一个在 `heading_cells` 里时，返回沿途到达关系的端点集合（[L58-61](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/table_parsing.py#L58-L61)）。典型场景：数据表没有写 `<th>`、左表头是普通 `<td>`，此时最左列格子作为"事实上的左表头"返回，`TableTest` 的 `left_heading` 断言仍可工作。仓库测试 [test_basic_table L58-60](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_table_parsing.py#L58-L60) 明确验证了这一点（注释也写着"最左列被视为左表头"）。

**练习 3**：`is_rectangular=False` 说明表格出了什么问题？举一个模型转写中可能产生这种输出的真实场景。

**答案**：occupancy 网格有"洞"——存在既没有单元格内容、也不是任何 span 覆盖的位置。典型场景：模型转写带 rowspan 的表格时把某行少写了单元格（比如合并行只写了 1 个格子而该行本应有 2 个独立格），铺格子时就会在网格里留下 `None` 洞。仓库测试 [test_extra_rowspans L135-158](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_table_parsing.py#L135-L158) 正是这种结构，断言 `is_rectangular` 为 `False`。

### 4.4 模块四：`parse_html_tables` / `parse_markdown_tables` 与 `TableTest` 接入

#### 4.4.1 概念说明

`_build_table_data_from_specs` 要求输入是规整的 `row_specs`，而从模型输出的 markdown 到 row_specs 还有一步脏活：**真实世界的表格文本既可能是 HTML（`<table>` 标签），也可能是 Markdown 管道表格，还可能两种混在同一页**。olmOCR 的提示词体系（u2-l4）要求模型把表格输出为 HTML，但评测器本着"多召回"原则，两种格式都解析：

- **HTML 侧**（`parse_html_tables`）：BeautifulSoup 找 `<table>`/`<tr>`/`<th>`/`<td>`，处理 `rowspan`/`colspan` 属性的各种脏值（缺省、空串、0、非数字），处理 `<thead>`（表头语境）、`rowspan="0"` 这个 HTML 特殊语义、`<br>` 转换行。表头判定规则：`<th>` 标签或位于 `<thead>` 内。
- **Markdown 侧**（`parse_markdown_tables`）：没有标签可用，靠**行含管道符 `|`** 识别表格块，靠"去掉 `|` 后只剩 `-` 和 `:` 的行"识别分隔行，单元格按 `|` 切分并剥掉首尾空串。Markdown 表格不支持合并单元格，所以所有格子的 rowspan/colspan 都是 1，表头采用启发式：**首行或首列**视为表头。
- **接入层**（`TableTest`）：两种解析结果都丢进 `tables_to_check`，断言在"任何一张表"上满足即可通过；`ignore_markdown_tables` 字段可关闭 Markdown 解析（避免某类内容被误认成表格）。

#### 4.4.2 核心流程

```text
parse_html_tables(html):
  BeautifulSoup 解析全文 → 找所有 <table>
  对每张表:
    找所有 <tr>(含 thead/tbody 里的)
    对每行: 取直属的 <th>/<td> 子节点
      单元格内 <br> → "\n"
      rowspan/colspan 经 _safe_span_int 清洗(非法值 → 1)
      rowspan="0" 特例 → 展开为"到表格末尾的行数"
      is_heading = 是 <th> 或 行位于 <thead>
    _build_table_data_from_specs(row_specs) → TableData

parse_markdown_tables(md):
  逐行扫描: 连续含 "|" 的行聚成一个表格块(≥2 行才算)
  _process_table_lines:
    识别分隔行(去 | 后仅含 "- :")并剔除
    按 "|" 切分单元格,剥掉首尾管道产生的空串
  所有格子 rowspan=colspan=1; is_heading = 首行或首列
  _build_table_data_from_specs → TableData
```

#### 4.4.3 源码精读

**先看 HTML 入口与底层铺格子函数共用的清洗函数。**

[olmocr/bench/table_parsing.py:70-80](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/table_parsing.py#L70-L80) —— `_safe_span_int`：`None`/空串/`0`/非数字/非正数一律回退到默认值 1。模型转写的 HTML 里 `rowspan="abc"` 这类脏值很常见，这个函数保证解析永不因属性值崩溃。

**HTML 入口。**

[olmocr/bench/table_parsing.py:390-444](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/table_parsing.py#L390-L444) —— `parse_html_tables` 主体。几个关键行：

- [L415](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/table_parsing.py#L415)：`row.find_all(["th", "td"], recursive=False)`——只取 `<tr>` 的**直属**子节点，防止嵌套表格干扰。
- [L416](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/table_parsing.py#L416)：`heading_context = row.find_parent("thead") is not None`——行在 `<thead>` 里就是表头语境。
- [L420-423](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/table_parsing.py#L420-L423)：单元格里的 `<br>` 先替换成换行符再 `get_text`，这样"Old<br>scans"这类单元格文本保留折行信息。
- [L430-432](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/table_parsing.py#L430-L432)：HTML 规范里 `rowspan="0"` 表示"延伸到表格区段末尾"，代码把它展开为 `max(1, total_rows - row_idx)`——这是对标准的一个忠实实现，很容易被忽略。
- [L434](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/table_parsing.py#L434)：`is_heading = cell.name == "th" or heading_context`——两种表头来源的并集。

**Markdown 入口。**

[olmocr/bench/table_parsing.py:263-341](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/table_parsing.py#L263-L341) —— `parse_markdown_tables`：按"含 `|`"聚块，不足 2 行不产出表格；块处理完后组装 row_specs。注意 [L308](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/table_parsing.py#L308)：`"is_heading": row_idx == 0 or col_idx == 0`——Markdown 表格的首行、首列一律视为表头。这个启发式偏保守（把数据当表头），但对"首行首列通常是表头"的真实表格命中率很高。

[olmocr/bench/table_parsing.py:344-387](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/table_parsing.py#L344-L387) —— `_process_table_lines`：[L360-363](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/table_parsing.py#L360-L363) 用"去掉 `|` 后所有字符都在 `- :` 集合里"识别分隔行（这行定义了列对齐，但对结构断言无用，直接剔除）；[L376-382](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/table_parsing.py#L376-L382) 按 `|` 切分后剥掉首尾的空串——首尾管道 `| a | b |` 切分出来首尾各有一个空元素，不剥掉就会把整列右移一格。

**接入层 `TableTest`。**

[olmocr/bench/tests.py:345-360](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L345-L360) —— `TableTest` 的断言字段：`cell`（目标单元格文字）+ 可选的 `up`/`down`/`left`/`right`（四邻）+ `top_heading`/`left_heading`（走到头的表头）。字段在 `__post_init__` 里都过一遍 `normalize_text`（u5-l1 讲过多级归一化）。

[olmocr/bench/tests.py:394-404](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L394-L404) —— 阈值与双格式解析：单元格匹配阈值沿用 u5-l1 的公式 \[ \text{threshold} = \max\bigl(0.5,\ 1 - \frac{\text{max\_diffs}}{\text{len(cell)}}\bigr) \]；`ignore_markdown_tables` 为假时 Markdown、HTML 两种表全部收集。

[olmocr/bench/tests.py:411-474](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L411-L474) —— 判定主体：先用 `fuzz.ratio` 在**所有表的所有单元格**里找与 `cell` 匹配的格子（模糊匹配，容忍转写小错）；对每个命中格，逐一检查六个关系——四邻直接查 `*_relations` 字典（[L451-462](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L451-L462)），表头关系用 `top_heading_relations`/`left_heading_relations` 方法（[L464-468](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L464-L468)）；每个关系的检查是"邻居集合中**任一**格子与期望文字足够相似即通过"（`_check_relationship`，[L429-449](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L429-L449)）。任何一个命中格的所有关系全部满足 → 整条测试通过。

样例测试集里的真实例子：

- [olmocr/bench/sample_data/dataset.jsonl:68](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/sample_data/dataset.jsonl#L68) —— math 测试 `mathfuncs_03`：`{"type": "math", "math": "e^{i \\pi}+1=0"}`，只指定参考公式。
- [olmocr/bench/sample_data/dataset.jsonl:40](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/sample_data/dataset.jsonl#L40) —— table 测试 `olmo2-pg4_table00`：`{"type": "table", "cell": "Type"}`，只断言"某张表里存在单元格 Type"，不带关系约束——olmOCR-Bench 的断言粒度完全由标注者按页面事实决定，简单事实简单写。

#### 4.4.4 代码实践

**实践目标**：跑通 `parse_html_tables` 解析一个含 rowspan 的表格，把"格子图"完整打印出来。

**操作步骤**：

1. 确认 `import bs4` 可用（`bs4` 不在 pyproject 的直接依赖里，但会随核心依赖 `markdownify` 传递安装；若失败，`pip install beautifulsoup4` 即可）。本实践**不需要**浏览器。
2. 新建脚本 `table_practice.py`（**示例代码**，非仓库自带）：

```python
from olmocr.bench.table_parsing import parse_html_tables, parse_markdown_tables

html = """
<table>
  <thead><tr><th>季度</th><th>指标</th><th>数值</th></tr></thead>
  <tbody>
    <tr><td rowspan="2">Q1</td><td>收入</td><td>100</td></tr>
    <tr><td>支出</td><td>60</td></tr>
    <tr><td>Q2</td><td>收入</td><td>120</td></tr>
  </tbody>
</table>
"""

data = parse_html_tables(html)[0]

print("== cell_text ==")
for (r, c), text in sorted(data.cell_text.items()):
    print(f"  ({r},{c}) -> {text!r}")
print("== heading_cells ==", data.heading_cells)
print("== is_rectangular ==", data.is_rectangular)
print("== 关系查询 ==")
print("  支出(2,1) 的上邻:", data.up_relations[(2, 1)], "->", [data.cell_text[x] for x in data.up_relations[(2, 1)]])
print("  支出(2,1) 的左邻:", data.left_relations[(2, 1)])
print("  支出(2,1) 的顶表头:", data.top_heading_relations(2, 1))
print("  支出(2,1) 的左表头:", data.left_heading_relations(2, 1))

md = """
| 名称 | 数值 |
| --- | --- |
| a | 1 |
| b | 2 |
"""
for t in parse_markdown_tables(md):
    print("markdown 表 heading:", t.heading_cells, "is_rectangular:", t.is_rectangular)
```

3. 运行脚本，对照 4.3.4 的纸笔推演逐一核验。

**需要观察的现象**：`cell_text` 共 11 个键且不含 `(2,0)`；`heading_cells` 只有第一行的三个 th；左邻/左表头查询都会指向 `Q1` 的起点格 `(1,0)`；Markdown 表的 `heading_cells` 包含首行两格**和**首列两格（共 4 格）。

**预期结果**（依据铺格子算法可直接推出）：

- `up_relations[(2,1)] = {(1,1)}`，文字是 `收入`。
- `left_relations[(2,1)] = {(1,0)}`——注意是 `Q1` 的**起点格** `(1,0)` 而不是 `(2,0)`（`(2,0)` 不是格子 id）。
- `top_heading_relations(2,1) = {(0,1)}`（`指标` 表头）；`left_heading_relations(2,1) = {(1,0)}`（`Q1` 不是表头，走"端点兜底"路径）。
- Markdown 表 `heading_cells = {(0,0),(0,1),(1,0),(2,0)}`（首行+首列启发式）。

以上结论由源码逻辑唯一确定，但具体打印格式**待本地验证**。

#### 4.4.5 小练习与答案

**练习 1**：Markdown 表格为什么不可能产生 `is_rectangular=False`？

**答案**：`parse_markdown_tables` 组装 row_specs 时把每个格子的 rowspan/colspan 都写死为 1（[L305-309](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/table_parsing.py#L305-L309)），没有 span 也就没有 span 展开时的错位；唯一的例外是各行单元格数不一致时会出现"洞"，此时同样会 False——但格式良好的 Markdown 表每行列数一致，铺出的网格总是满的。

**练习 2**：`rowspan="0"` 在 HTML 里是什么意思？代码怎么处理？如果忽略这个特例会发生什么？

**答案**：HTML 规定 `rowspan="0"` 表示该格纵向延伸到所在表格区段（section）的末尾，而非"占 0 行"。代码在 [L430-432](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/table_parsing.py#L430-L432) 把它展开为 `max(1, total_rows - row_idx)`。若忽略，`_safe_span_int` 会把它当非法值回退成 1，该格就从"撑到表尾"变成"只占一行"，后续行会整体左移错位，所有邻接断言全部崩塌。

**练习 3**：`TableTest` 对一条断言"cell=100, left=支出, top_heading=数值"的测试，在 4.4.4 的表格上会通过吗？走一遍完整判定链。

**答案**：会通过。判定链：(1) 模糊匹配找到 `100` 在 `(1,2)`；(2) `left` 检查——`left_relations[(1,2)] = {(1,1)}`，文字 `支出`，`fuzz.ratio` 相似度 1.0，通过；(3) `top_heading` 检查——`top_heading_relations(1,2)` 从 `(1,2)` 沿 up 走到 `(0,2)`，它是表头、文字 `数值`，通过。三个条件全满足，返回 `(True, "")`。

## 5. 综合实践

把两个校验器串成一个脚本，完成本讲指定的实践任务：**用 `compare_rendered_equations` 比较同一分数的两种写法与两个不同公式，再用 `parse_html_tables` 解析含 rowspan 的表格并打印行列结构**。

> 先澄清一个容易误解的点：`compare_rendered_equations` 返回的是**布尔判定**（等价/不等价），不是数值分值。要观察"量化差别"，脚本里额外打印两侧 MathML 长度和 span 数量——这些数字能直观体现两种写法在渲染层面的差异。

**环境准备**（公式部分需要浏览器；表格部分只要 bs4）：

```bash
pip install "olmocr[bench]"        # 含 playwright 与 lxml
python -m playwright install chromium
```

**脚本 `u5_l3_practice.py`（示例代码，非仓库自带）**：

```python
# -*- coding: utf-8 -*-
# 综合实践:公式渲染对比 + 表格结构解析
from olmocr.bench.katex import compare_rendered_equations, render_equation
from olmocr.bench.table_parsing import parse_html_tables

# ---------- Part 1: 公式渲染对比 ----------
# 选取四组公式对:前两组探索"同一分数的不同写法",后两组对照已知判定
pairs = [
    (r"\frac{a}{b}", r"\dfrac{a}{b}"),   # 分数的 frac 与 dfrac 写法
    (r"\frac{a}{b}", r"a / b"),          # 分数 vs 斜杠除式(仓库测试断言 False)
    (r"\frac{a}{b}", r"\frac{c}{d}"),    # 两个语义不同的公式
    (r"a+b", r"a + b"),                   # 空白差异(仓库测试断言 True)
]

for ref_src, hyp_src in pairs:
    ref = render_equation(ref_src)
    hyp = render_equation(hyp_src)
    verdict = compare_rendered_equations(ref, hyp)
    print(f"{ref_src!r:20} vs {hyp_src!r:20} -> {verdict}")
    print(f"    ref: {len(ref.spans):2d} 个 span, MathML {len(ref.mathml):4d} 字符")
    print(f"    hyp: {len(hyp.spans):2d} 个 span, MathML {len(hyp.mathml):4d} 字符")

# ---------- Part 2: 含 rowspan 的表格解析 ----------
html = """
<table>
  <thead><tr><th>季度</th><th>指标</th><th>数值</th></tr></thead>
  <tbody>
    <tr><td rowspan="2">Q1</td><td>收入</td><td>100</td></tr>
    <tr><td>支出</td><td>60</td></tr>
    <tr><td>Q2</td><td>收入</td><td>120</td></tr>
  </tbody>
</table>
"""

data = parse_html_tables(html)[0]
print("\nis_rectangular:", data.is_rectangular)
print("cell_text 行列结构(按 (行,列) 排序):")
for (r, c), text in sorted(data.cell_text.items()):
    print(f"  行{r} 列{c}: {text!r}")
print("heading_cells:", sorted(data.heading_cells))
```

**运行与观察**：

1. Part 1 的四行判定结果，逐行对照 4.1.4 的判定边界表解释**为什么**。
2. Part 2 的输出与 4.3.4 / 4.4.4 两个模块的预测互相印证——三种途径（纸笔推演、模块小脚本、综合脚本）应得到完全相同的格子图。
3. 再把 Part 2 的 HTML 改坏一处做对照实验：把第二行改成 `<tr><td>支出</td></tr>`（删掉 `60`），重跑，观察 `is_rectangular` 从 True 翻转成 False，并解释哪个位置成了"洞"。

**预期结果**：

- `\frac{a}{b}` vs `\dfrac{a}{b}`：**预期 True**——`\dfrac` 等价于 `\displaystyle\frac`，而整个渲染在 `displayMode: true` 下进行，两者 MathML/渲染结果一致；仓库测试 [test_inline_vs_display_style_fraction](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_katex_render.py#L93-L96) 验证了同类情形（`\frac{1}{2}` vs `\displaystyle\frac{1}{2}` 判等）。**待本地验证**。
- `\frac{a}{b}` vs `a / b`：**False**（仓库测试 [test_fraction_vs_divided_by](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_katex_render.py#L83-L86) 的既定断言）——数学等价但排版不同。
- `\frac{a}{b}` vs `\frac{c}{d}`：**False**——参考侧的字符 `a` 在假设侧没有同文字候选，[render.py:471-474](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py#L471-L474) 直接返回 False。
- `a+b` vs `a + b`：**True**（[test_whitespace_difference](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_katex_render.py#L12-L15) 的既定断言）。
- Part 2 输出 11 个格子（`(2,0)` 缺席）、`heading_cells` 为第一行 3 格、`is_rectangular=True`；改坏后出现洞、`is_rectangular=False`。

前三条判定依赖本机浏览器渲染，**待本地验证**；Part 2 的结构输出由算法唯一确定。

## 6. 本讲小结

- **公式等价 = 渲染等价**：olmOCR-Bench 不比较 LaTeX 字符串，而是把两侧公式都交给 KaTeX 在真实浏览器里渲染，先做 MathML 归一化后的**子串包含**检测，失败再退到**字符几何邻接的回溯匹配**；判定方向始终是"参考 ⊆ 假设"，模型输出多了能容忍、少了不能容忍。
- **`render_equation` 是一条重型流水线**：Playwright 无头 Chromium + 本地 KaTeX 资产 + 8 线程各自的浏览器实例 + SHA1 键的 SQLite 缓存；渲染失败被封装成带 `error` 的结果而不是异常，`MathTest` 在加载时渲染参考公式、运行时按相似度顺序渲染候选。
- **表格被建模成"格子图"**：`TableData` 用"span 起点存一次文字 + 表头集合 + 四方向邻接关系 + is_rectangular 健康度"表达一切；`_build_table_data_from_specs` 用"逐行找空位、跳过 rowspan 占位"的经典布局算法铺格子，多层表头靠沿关系图遍历的 `_walk_heading_relations` 查询。
- **两种格式一个模型**：HTML 表（BeautifulSoup 解析、支持 rowspan/colspan 及 `rowspan="0"` 特例）与 Markdown 管道表（管道符聚块、首行首列启发式表头）都汇入同一 `TableData`；`TableTest` 在所有表的所有格子里模糊匹配目标单元格，再用 up/down/left/right/两个表头共六种关系做断言。
- **这两个校验器是 GRPO 的地基**：第 6 单元将看到，olmOCR-2 的强化学习奖励函数复用的正是 `load_single_test` → `MathTest`/`TableTest` 这条链——单元测试通过率直接变成奖励信号。

## 7. 下一步学习建议

1. **补上 u5-l2（benchmark 评分流程）**：本讲只讲了单条测试怎么判，`benchmark.py` 如何把成千上万条测试按 jsonl 文件聚合成分数、并发调度、算 bootstrap 置信区间，属于下一讲的范围；若你手头还没有该讲义，可直接阅读 [olmocr/bench/benchmark.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/benchmark.py) 与 [olmocr/bench/README.md](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/README.md)。
2. **动手跑一次小规模评测**：用 [olmocr/bench/sample_data/](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/sample_data/dataset.jsonl)（116 条测试，其中 12 条 math、20 条 table）加载 `load_tests`，逐条 `run` 一份模型输出，体会 math 测试加载时的渲染副作用。
3. **为 GRPO 学习做准备**：读 [olmocr/train/grpo_train.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py) 中搜索 `load_single_test` 的位置，看本讲的 `MathTest`/`TableTest` 如何被搬进奖励函数——这是第 6 单元第 3 讲的核心内容。
4. **延伸阅读表格断言的真实标注**：[tests/test_table_parsing.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_table_parsing.py) 里的 `test_complex_multi_level_headers` 与 `test_nested_header_groups_with_col_spans` 展示了多层表头在真实 PDF 里的复杂形态，值得逐个用 `parse_html_tables` 跑一遍。
