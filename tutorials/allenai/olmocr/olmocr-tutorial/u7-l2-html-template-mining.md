# 合成数据生成：HTML 模板挖掘与增强

## 1. 本讲目标

学完本讲，你应该能够：

1. 画出 olmOCR-2 合成数据引擎的完整数据闭环：真实 PDF 页面 → Claude 逆向生成语义 HTML → Playwright 渲染成单页 PDF → 同时产出 SFT 训练对与 bench 式单元测试。
2. 解释 Claude 在这条流水线里的角色：它不是转写者，而是「版式逆向工程师」——看着页面图片把版式重建成 HTML，再对照自己的渲染结果自我修正。
3. 说清 cutoff 检测（溢出裁剪与遮挡两种探测）为什么是训练文本完整性的机器闸门。
4. 读懂三种数据增强（densify 加密、jpegify 压缩、故意注入错字）各自的动机，特别是「错字增强」如何反过来生成防止模型自作聪明纠错的 PRESENT 测试。
5. 理解 `generate_tests_from_html` 如何复用第 5 单元学过的 bench 测试类型，给每一页合成数据自动配上一套「先自证、再收录」的单元测试。

## 2. 前置知识

本讲是专家层内容，默认你已读过第 5 单元 olmOCR-Bench 的测试类型体系。开始前请确认理解以下概念。

**为什么需要合成数据？** 训练 OCR 模型最大的瓶颈是「图像-标注对」：互联网上有的是 PDF 图像，但没有逐字正确的 ground truth。第 7 单元第 1 讲（u7-l1）的 silver 数据路线是请 GPT-4o **转写真实页面**——标注质量受限于老师。本讲的合成路线把问题反转：**先有完美的标准答案（HTML），再反向生成图像**。因为 HTML 是我们自己写下的，从它派生的 markdown 标注绝对正确；而且版式、难度、内容密度完全可控，可以故意造出密集表格、复杂公式这类难例。

**图像-标注一致性（image-label consistency）。** SFT 训练时模型看到的是渲染后的 PDF 图像，学的标注是从 HTML 派生的 markdown。若图像里有文字被裁掉、被遮挡，而标注里却有这段文字，就等于教模型「转录看不见的东西」——直接鼓励幻觉。cutoff 检测就是为了在数据入库前拦住这类样本。

**无头浏览器与 Playwright。** Playwright 是浏览器自动化库，可在无界面（headless）模式下启动 Chromium，把 HTML 渲染成像素或打印成 PDF。本讲中它承担两件事：给 Claude 看「你生成的 HTML 长什么样」，以及把最终 HTML 定稿成单页 PDF。DOM（文档对象模型）指浏览器把 HTML 解析成的节点树，cutoff 检测的 JavaScript 就是在 DOM 上遍历、量几何。

**水库采样（reservoir sampling）。** 从未知大小的流中均匀抽 k 个样本的经典算法：前 k 个直接保留；第 i 个到来时以 \( k/(i+1) \) 的概率替换池中随机一员。u7-l1 的 buildsilver 用过它，本讲 `main()` 又用它从百万级 PDF 清单里抽 10 万个候选。

**Zipf 频率。** wordfreq 库给词一个 0～8 的常见度分，分越低越罕见。`generate_tests_from_html` 专挑 Zipf ≤ 3 的罕见词做 PRESENT 测试——罕见词才是检验 OCR 硬功夫的地方。

**KaTeX。** 浏览器端的 LaTeX 渲染库，第 5 单元已见过它（公式渲染对比）。本讲合成 HTML 时会把 `\( ... \)` / `\[ ... \]` 里的公式真渲染出来，这样合成 PDF 里才有「看起来像出版物」的数学公式。

## 3. 本讲源码地图

| 文件 | 行数规模 | 作用 |
|---|---|---|
| [olmocr/synth/mine_html_templates.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/mine_html_templates.py) | 约 2300 行 | 合成数据引擎主脚本：四步 Claude 提示链、Playwright 渲染、markdown/front matter 生成、单元测试自动生成 |
| [olmocr/synth/claude_client.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/claude_client.py) | 86 行 | Claude API 的薄封装：过载退避、流式调用、代码块提取 |
| [olmocr/synth/cutoff_detection.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/cutoff_detection.py) | 565 行 | 文字截断/遮挡探测：两段注入浏览器的 JS + 判定阈值，附独立 CLI |
| [olmocr/synth/augmentations.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/augmentations.py) | 249 行 | 数据增强：densify 加密、JPEG 压缩、故意注入错字 |
| [olmocr/synth/rotate_html_templates.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/rotate_html_templates.py) | 辅助脚本 | 对合成 bench PDF 批量旋转并更新 front matter（仅供旋转评测，不进训练集） |
| [tests/test_mine_html_templates_mine_tests.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_mine_html_templates_mine_tests.py) | 测试 | 用手写 HTML 样本验证测试生成逻辑（页眉页脚 absent、表格、脚注等） |
| [tests/test_mine_html_templates_introduce_text_errors.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_mine_html_templates_introduce_text_errors.py) | 测试 | 验证错字注入：策略、跳过规则、可复现性、与 TextPresenceTest 的联动 |

注意依赖边界：`olmocr` 基础安装**不含** `anthropic`、`playwright`、`syntok`、`wordfreq`——synth 子包是独立于 pip extras 之外的重依赖区，跑本讲实践需要手动补装（见各实践步骤）。

## 4. 核心概念与源码讲解

### 4.1 HTML 模板挖掘：数据闭环与 process_pdf 主流程

#### 4.1.1 概念说明

「HTML 模板挖掘」的输入不是网页，而是**真实 PDF 的随机一页**。流程是：把这一页渲染成 PNG 给 Claude 看，请它把页面的**版式逆向重建**成一份语义 HTML——标题、段落、表格、公式、页眉页脚各就各位。这份 HTML 就是「模板」：它是完美 ground truth，之后一切产物都从它派生。

为什么这个闭环妙？因为它一次产出、三处消费：

- **SFT 训练对**：HTML 转 markdown，与渲染出的 PDF 配对，正好是 u6-l1 `BaseMarkdownPDFDataset` 要的 md/pdf 同名配对目录；
- **bench 单元测试**：同一份 HTML 自动生成 olmOCR-Bench 格式的测试规则，直接喂给评测器，也能当 u6-l3 GRPO 的奖励素材；
- **溯源**：metadata 记录每个合成页来自哪份原始 PDF。

#### 4.1.2 核心流程

`main()` 的准备阶段：

1. argparse 解析参数，核心开关有 `--densify`、`--jpegify`、`--introduce-text-errors`、`--filter`、`--name`；
2. 从 `ANTHROPIC_API_KEY` 取密钥，建 `AsyncAnthropic` 客户端；
3. 可选启用 u4-l2 学过的 `PdfFilter` 滤掉表单/垃圾/非英语 PDF；
4. 水库采样收集至多 10 万条 PDF 路径，洗牌后截取 `--max_tests` 条；
5. 加载已有测试的 PDF 集合，支持断点续跑；
6. 用 `asyncio.Semaphore(--parallel)` 限并发地跑 `process_pdf`，结果在文件锁保护下追加进 JSONL；
7. 结束时打印成功/失败统计与 Claude API 花费。

`process_pdf()` 是单篇 PDF 的装配线：

```
下载/复制 PDF →（可选过滤）→ sha1 内容哈希做随机种子
→ 数页数、随机选一页 → 渲染 1024px PNG
→ Claude 四步链生成 HTML →（可选 densify / 注入错字）
→ 打入 git commit meta 标签
→ Playwright 渲染（先过 cutoff 闸门，再缩放到单页）
→ 落盘 html / pdf / training md+软链 / bench_data
→ generate_tests_from_html 生成单元测试（错字另配 PRESENT 测试）
```

水库采样的保留概率：设池大小 \( k = 100000 \)，第 \( i \) 行（0 起）到来时，\[ P(\text{入选}) = \begin{cases} 1 & i < k \\ \dfrac{k}{i+1} & i \ge k \end{cases} \] 代码里用「随机整数 `< k` 则替换」实现，效果等价。

#### 4.1.3 源码精读

[argparse 定义](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/mine_html_templates.py#L2096-L2112) 里所有增强都是默认关闭的开关：`--densify` 让 Claude 把页面信息密度翻倍，`--jpegify` 给渲染 PDF 加 JPEG 压缩，`--introduce-text-errors` 注入 N 个错字，`--filter` 复用 `PdfFilter`。

[水库采样与限量](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/mine_html_templates.py#L2137-L2162)：前 10 万行直接进池，之后每行以递减概率替换池内成员；最后整体洗牌并截取 `--max_tests`。与 u7-l1 buildsilver 的水库采样同款，保证从超大清单里均匀抽样。

[process_pdf 的确定性种子](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/mine_html_templates.py#L1821-L1852)：`pdf_id` 按序号编号，临时目录混入进程 PID 与路径哈希防跨运行碰撞；**用 PDF 内容的 sha1 前几位做随机种子**——同一份 PDF 无论重跑多少次，选中的页、注入的错字、JPEG 质量全部一致。这是数据工程里「内容寻址的可复现性」，和 u3-l1 的组哈希同思想。

[渲染页面为 1024px](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/mine_html_templates.py#L1855-L1873)：随机选页后调用 u2-l3 的 `render_pdf_to_base64png`，目标最长边 1024（注意：SFT 分辨率是 1024，与推理/GRPO 的 1288 不同）。渲染是阻塞子进程，丢进线程池执行。

[输出目录全集](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/mine_html_templates.py#L1914-L1926) 一次性建好六个目录：

| 目录 | 内容 | 下游消费者 |
|---|---|---|
| `output/html/{name}/` | Claude 生成的页面 HTML（头部含 git commit meta） | 人工检查、重新渲染 |
| `output/pdfs/{name}/` | Playwright 渲染的单页 PDF + `_original.pdf` 原页 | 训练配对、bench |
| `output/training/{name}/` | `{id}_pageN.md` + 同名 `.pdf` 软链接 | u6-l1 `BaseMarkdownPDFDataset` |
| `output/bench_data/{name}.jsonl` | 单元测试规则 | olmOCR-Bench 评分、GRPO 奖励 |
| `output/bench_data/pdfs/{name}/` | PDF 软链接 | bench runner 找 PDF |
| `output/bench_data/claude_original/{name}/` | `*_pg1_repeat1.md` 软链接（标准答案） | bench 评分的候选文件 |
| `output/metadata/{name}.jsonl` | `pdf_id → source_url → page_number` | 溯源 |

注意 `claude_original` 里的命名 `_pg1_repeat1.md` 正是 u5-l2 学过的 bench 约定 `_pg{page}_repeat{repeat}.md`——合成目录天然就是一份能直接跑 `python -m olmocr.bench.benchmark` 的评测数据集。

[落盘与软链接](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/mine_html_templates.py#L1975-L2017)：HTML 与 markdown 直接写文件；training 目录里的 PDF、bench 目录里的 PDF 与 markdown 全部用**相对路径软链接**指回真实文件，一份产物多处引用零拷贝。

[并发写 JSONL](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/mine_html_templates.py#L2195-L2235)：`process_with_progress` 用 `asyncio.Lock` 串行化文件追加——每条测试一行 JSON，同时写一行溯源 metadata，并更新计数器。这是多协程安全写共享文件的最朴素做法（对照 u2-l8 的「临时文件+整体覆盖」是另一种取舍：这里单条粒度小，追加即安全）。

#### 4.1.4 代码实践

**实践目标**：不看答案，仅凭源码推导出「一张合成页会留下哪七类产物、分别被谁消费」。

**操作步骤**：

1. 打开 [olmocr/synth/mine_html_templates.py:1975-2017](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/mine_html_templates.py#L1975-L2017)，逐行找出所有 `open(..., "w")` 与 `os.symlink` 调用；
2. 对每个产物回答：写入的是**文件本体**还是**软链接**？链接目标是谁？
3. 对照 [check_outputs_exist](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/mine_html_templates.py#L1745-L1790)，数一数断点续跑时它要求哪几个文件必须齐备；
4. 把结果整理成上表那样的一张「产物-消费者」对照表（可补上 u6-l1 的 `BaseMarkdownPDFDataset` 与 u5-l2 的 bench runner 作为消费者）。

**需要观察的现象**：`check_outputs_exist` 检查的不只是文件存在，还包括 `bench_data` JSONL 里「已有该 PDF 的至少一条测试」——说明断点续跑的完整性单位是**整页七件套**，缺一不可。

**预期结果**：七类产物如上表；任何一类缺失都会导致该页重新生成。本实践为纯源码阅读，无需运行环境。

#### 4.1.5 小练习与答案

**练习 1**：为什么随机种子要用 PDF **内容**的 sha1，而不是文件路径的哈希？

**答案**：路径不稳定（同一份文件换个位置/重命名就变了），而内容稳定。用内容哈希做种子保证：同一份 PDF 无论从 S3 还是本地读入、无论跑多少次，选页、错字、JPEG 质量全部一致——可复现性锚定在内容上。这与 u3-l1 的「组哈希=路径排序后的 sha1」同理：内容寻址优于位置寻址。

**练习 2**：`process_pdf` 里为什么要在生成 HTML **之前**就做「断点续跑」检查（L1866-1869），而不是渲染完再查？

**答案**：Claude API 调用是整条流水线最贵的环节（见 4.2 的成本统计）。跳过检查放在渲染与 Claude 调用之前，已完成的页一分钱不花；若放在后面，重跑时会对已完成页重复烧 API 费。「先查缓存、后干重活」与 u3-l1 `get_work` 的三级跳过是同一个工程直觉。

**练习 3**：训练目录里的 PDF 为什么用软链接而不是拷贝？

**答案**：同一份渲染 PDF 要被 `pdfs/`、`training/`、`bench_data/pdfs/` 三处引用。软链接保证单一事实来源、零冗余磁盘占用，且用相对路径链接意味着整个输出目录搬家后链接依然有效。

### 4.2 Claude 的内容生成角色：四步提示链

#### 4.2.1 概念说明

`generate_html_from_image` 是全流水线最贵也最核心的函数：给定一张页面 PNG，产出一份能忠实还原该页的语义 HTML。它不是一次调用，而是**四步提示链**——每一步的输出都是下一步的输入，温度从 0 一路升到 1.0：

| 步骤 | 调用方式 | temperature | max_tokens | 职责 |
|---|---|---|---|---|
| 0 方向检查 | `call_claude` | 0 | 1000 | 判断页面是否正向，否则整页放弃 |
| 1 结构分析 | `call_claude` | 0.1 | 20000 | 描述栏数、区块、页眉页脚、难点 |
| 2 初版 HTML | `call_claude` | 0.2 | 20000 | 按分析结果生成 HTML |
| 3 渲染对比 | 本地 Playwright | — | — | 把初版 HTML 渲染回 PNG |
| 4 自我修正 | `claude_stream` + thinking | 1.0 | 40000 | 双图对照，输出修订版 |

这与 u2-l6 的 `TEMPERATURE_BY_ATTEMPT` 异曲同工：确定性任务用低温，创造性任务升温；第 4 步还开启了 12000 token 的 thinking 预算——最难的一步值得多想。

注意 Claude 的角色分工：u7-l1 里 GPT-4o 是**转写者**（读真实页面吐文本，batch API 一次性单向调用）；这里 Claude 是**版式逆向工程师 + 排版工人**（看图重建 HTML，看渲染差异自我返工，交互式多轮）。前者标注真实数据，后者制造可控数据。

#### 4.2.2 核心流程

```
PNG ──Step0──▶ 方向？非 RIGHT_SIDE_UP → 返回 None（整页放弃）
   ──Step1──▶ 结构分析文本（栏数、区块、页眉页脚、难点）
   ──Step2──▶ 初版 HTML（围栏代码块中）
   ──Step3──▶ Playwright 渲染成 PDF → 再渲染回 PNG
   │           └─ parse_html_tables 检查：有非矩形表格 → 附加整改指令
   ──Step4──▶ [原图 + 渲染图 + 当前 HTML] → 修订版 HTML（流式 + thinking）
   └─ 终检：表格仍非矩形 → 放弃；否则返回修订版（或回退初版）
```

任何一步 `stop_reason != "end_turn"`（输出被截断）都立即降级或放弃，绝不采用半成品。

#### 4.2.3 源码精读

[Step 0 方向检查](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/mine_html_templates.py#L384-L434)：要求 Claude 只能回答 `RIGHT_SIDE_UP / ROTATED_90 / ROTATED_180 / ROTATED_270 / UNCLEAR` 五个词之一，`temperature=0` 保证稳定；非正向直接放弃。注释写得直白：跳过旋转页「to keep the code simple」——旋转版式的重建交给增强脚本另行处理（见 4.4）。

[Step 2 初版生成的九条要求](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/mine_html_templates.py#L477-L527) 值得逐条读，这里摘四条关键的：

- 用 `<header>`/`<footer>` 标签装页码等非正文内容——**这为 absent 测试埋下钩子**（见 4.5）；
- 图片用 `class="image"` 的占位 div，附 `data-description`、`data-x/y/width/height`——渲染时是灰框，位置尺寸忠于原页；
- 数学公式用 `\( \)` / `\[ \]` 定界符，上下标用 `<sub>`/`<sup>` 标签而非 Unicode——**分别服务 math 测试与 format/footnote 测试**；
- 第 6 条加粗 CRITICAL：多栏布局必须用 flexbox/grid 保留栏数，并告知固定视口尺寸 `png_width × png_height`。

[Step 3 渲染回对照图](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/mine_html_templates.py#L529-L560)：初版 HTML 经 `render_pdf_with_playwright` 变成临时 PDF，再用 u2-l3 的 `render_pdf_to_base64png` 渲回 PNG。随后用 u5-l3 的 `parse_html_tables` 检查表格——只要有非矩形表格，就往第 4 步提示词里追加「请格外注意列对齐，可加 HTML 注释辅助追踪」的整改指令。

[Step 4 双图对照修正](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/mine_html_templates.py#L562-L631)：消息里依次放「原图」「这是原图」「渲染图」「这是我目前的 HTML 渲染效果」「当前 HTML 源码」，让 Claude 针对布局、定位、间距、遮挡、字体、数学定界符、表格对齐七个方面找差异。若修正步骤输出不完整，**回退使用完整的初版**而非丢弃。[终检](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/mine_html_templates.py#L623-L628) 再查一次表格，仍非矩形就整页放弃——非矩形表格会让 u5-l3 的 TableTest 结构断言失真，宁缺毋滥。

[全局 token 记账](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/mine_html_templates.py#L54-L55) 与 [成本公式](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/mine_html_templates.py#L2272-L2276)：每步响应的 usage 都累加进模块级全局量，进度条实时显示花费，单价按 Sonnet 定价 3 美元/百万输入、15 美元/百万输出估算。

#### 4.2.4 代码实践

**实践目标**：把四步提示链整理成一张「调用规格卡」，并解释每条指令背后的测试钩子。

**操作步骤**：

1. 通读 [generate_html_from_image](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/mine_html_templates.py#L384-L640)，为每一步记录：调用函数、temperature、max_tokens、失败时的行为（返回 None / 回退初版 / 继续带整改指令）；
2. 对 Step 2 的九条编号要求逐条注释意图，并回答：第 2、3、4、5 条分别服务 4.5 节的哪类测试？
3. 计算题：若一页平均消耗输入 45k token、输出 30k token，按源码单价估算单页 API 成本。

**需要观察的现象**：四步链中只有第 4 步用流式 + thinking；只有第 0 步温度为 0 且 max_tokens 只有 1000。

**预期结果**：规格卡如 4.2.1 的表格；第 2 条（header/footer 标签）→ absent 测试，第 3 条（image 占位 div）→ `is_diagram` 元数据与版面保真，第 4 条（LaTeX 定界符）→ math 测试，第 5 条（sub/sup 标签）→ format/footnote 测试。成本 ≈ 45/1000×3 + 30/1000×15 = 0.585 美元/页（以你自己的估算为准，此为算术演示）。

#### 4.2.5 小练习与答案

**练习 1**：为什么 Step 4 输出不完整时回退到初版，而不是再重试一次修正？

**答案**：初版是已经验证过「结构分析完整 + 代码块可提取」的可用产物，回退它保底不亏；而修正调用 max_tokens=40000 且开 thinking，是最贵的一步，盲目重试可能再次截断且翻倍烧钱。这是「有可用降级产物就不再赌」的兜底思想，与 u2-l6 的 pdftotext fallback 同构。

**练习 2**：Claude 生成的 HTML 里为什么要求图片用占位 div 而不是真的嵌图？

**答案**：合成数据的训练目标是**版面与文本**，不是图像内容识别。灰框占位 div 通过 `data-x/y/width/height` 保留原图的位置与尺寸，让模型学会「这里有张图、多大、在哪」，同时把信息量集中于文字转写；`extract_html_metadata` 还借此统计 `is_diagram`（图片占比超半即判定）。

**练习 3**：这条提示链和 u7-l1 的 silver 数据提示链，在对老师模型的使用方式上有何本质区别？

**答案**：silver 链是**单向单轮**（拼好页面图+锚文本，走 OpenAI batch API，等结果）；本链是**交互多轮**（生成→本地渲染→拿渲染结果回去对比→修正），需要老师能看两张图做差异分析，也需要本地渲染回路。因此前者可用离线 batch 省成本，后者必须在线调用、按页付费。

### 4.3 Claude 客户端：过载退避与代码块提取

#### 4.3.1 概念说明

[claude_client.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/claude_client.py) 只有 86 行，是 Anthropic SDK 之上的一层薄封装，解决三件事：**服务过载时的指数退避重试**、**长输出的流式调用**、**从自由文本里稳定抠出 HTML 代码块**。模型名硬编码为 `DEFAULT_MODEL_NAME = "claude-sonnet-4-6"`（第 6 行），对应 main 里 $3/$15 的单价。

这层封装与 u2-l7 手写 `apost` 的动机形成有趣对照：推理热路径把 HTTP 客户端削到最简，因为要发亿级请求；这里调用总量小得多，用官方 SDK + 退避就够了，真正要防的是两类偶发故障——服务端过载（429/529 类）与模型输出格式漂移。

#### 4.3.2 核心流程

```
call_claude(**kwargs)：
    尝试 client.messages.create
    ├─ 成功 → 返回
    └─ 异常且消息含 "Overloaded" 且未到第 3 次 → sleep(5→10→20s) 后重试
       其他异常 / 重试耗尽 → 原样上抛

claude_stream(...)：同款退避逻辑包住流式接口，
    消费完全部事件后 get_final_message() 拿聚合结果

extract_code_block(text)：
    1. 找 ```html 围栏块 → 取最后一个
    2. 否则找任意 ``` 围栏块 → 取最后一个
    3. 再放宽匹配（无换行变体）→ 仍取最后一个
    4. 全找不到 → 返回 None
```

退避序列 5s、10s、20s（`DEFAULT_BACKOFF_SECONDS=5`，每轮翻倍），共至多 3 次尝试。

#### 4.3.3 源码精读

[过载判定与 call_claude](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/claude_client.py#L11-L33)：`_is_overloaded_error` 只是朴素地检查异常字符串里有没有 "Overloaded"。重试条件相当克制：**只有**过载类错误才重试，鉴权错误、坏请求等一律立刻上抛——确定性失败重试无意义，这与 u4-l3 `get_s3_bytes_with_backoff` 对 AccessDenied/NoSuchKey 的处理是同一条原则。

[claude_stream](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/claude_client.py#L36-L56)：流式读完所有事件后 `get_final_message()` 还原完整响应对象，对调用方来说与非流式接口无差别。Step 4 修正用它，因为 40000 token 输出 + thinking 的长响应走流式更稳。

[extract_code_block 的四级降级](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/claude_client.py#L59-L85)：正则按「带语言标记的围栏 → 裸围栏 → 无换行变体」逐级放宽，**每级都取最后一个匹配**。设计意图（笔者的解读）：开了 thinking 的模型可能在推理过程中摆出多个半成品代码块，最终交付物几乎总在最后一个完整围栏里；取最后一个是对输出格式漂移最鲁棒的选择。返回 None 则由上层放弃该页。

#### 4.3.4 代码实践

**实践目标**：用 mock 验证 `call_claude` 的退避行为，零 API 花费。

**操作步骤**：

1. 确认依赖：`pip install anthropic`（claude_client 只用到 `AsyncAnthropic` 的类型与实例方法，mock 后不会真发请求）；
2. 阅读并运行下面这段示例代码（**示例代码**，非项目原有）：

```python
import asyncio
from unittest.mock import MagicMock
from olmocr.synth.claude_client import call_claude

class OverloadedErr(Exception):
    pass

client = MagicMock()
client.messages.create = MagicMock(
    side_effect=[OverloadedErr("Overloaded"), OverloadedErr("Overloaded"), "OK"]
)

async def main():
    import olmocr.synth.claude_client as cc
    original_sleep = asyncio.sleep
    sleeps = []
    async def fake_sleep(s): sleeps.append(s)
    asyncio.sleep = fake_sleep
    try:
        result = await call_claude(client, messages=[])
    finally:
        asyncio.sleep = original_sleep
    print("result:", result)
    print("sleeps:", sleeps)

asyncio.run(main())
```

3. 把第一处 `side_effect` 换成普通 `ValueError` 再跑一次。

**需要观察的现象**：第一次运行打印 `result: OK`、`sleeps: [5, 10]`（两次退避后第三次成功）；换普通 ValueError 后异常直接上抛、`sleeps` 为空。

**预期结果**：退避只针对 Overloaded 类错误；非过载异常不重试。若你的环境对 mock 异常签名有出入（SDK 版本差异），以现象「重试两次成功 / 立刻抛错」为准，细节可待本地验证。

#### 4.3.5 小练习与答案

**练习 1**：为什么「取最后一个代码块」比「取第一个」安全？

**答案**：修正步的提示词里本身就引用了「当前 HTML 源码」围栏块，加上 thinking 过程可能产生草稿块——文本里会出现多个围栏；而模型的最终交付物按指令写在回复末尾。取第一个会拿到引用的旧 HTML，取最后一个才是修订版。

**练习 2**：`call_claude` 重试耗尽后异常去哪了？谁兜底？

**答案**：原样上抛，最终被 `generate_html_from_image` 最外层的 `except Exception` 捕获，打印错误并返回 None；`process_pdf` 随之放弃该页并计入失败统计。整页放弃，流水线继续——与全流水线「单页永不阻塞」的取向一致（对照 u2-l6/u2-l7 的两级兜底）。

**练习 3**：这个客户端与 u2-l7 的 `apost` 相比，为什么退避策略一个放在客户端、一个放在调用方（`try_single_page_with_backoff`）？

**答案**：规模与故障面不同。apost 面对自建 vLLM 服务的连接抖动，退避语义（attempt 是否递增、何时放弃）属于流水线调度决策，所以放调用方且退避时长与渲染管线共享；这里面对的是第三方 API 的服务端限流，属于「这一层调用」自身的临时故障，封装进客户端最内聚，调用方无需感知。

### 4.4 cutoff 检测：保证训练文本完整的渲染闸门

#### 4.4.1 概念说明

[cutoff_detection.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/cutoff_detection.py) 的模块 docstring 开宗明义：检测两类「看得见 HTML、看不见 PDF」的隐藏内容——

1. **溢出裁剪（overflow clipping）**：文字超出某个 `overflow: hidden` 的容器边界被剪掉；
2. **遮挡（occlusion）**：不透明元素（水印除外）盖在文字上。

为什么这是训练数据质量的命门？因为**标注来自 HTML，图像来自 PDF 渲染**。HTML 里「存在」的文字若在渲染时被裁掉，就出现「标注有、图像无」的错位，SFT 等于在教模型转录不存在的东西。cutoff 检测在渲染阶段把这类样本拦下整页丢弃，是图像-标注一致性的机器闸门。

一个关键的细节分辨：**纵向溢出可以放过，横向不行**。Playwright 打印 PDF 时纵向内容会被完整分页/缩放处理（渲染函数里有 6 档缩放循环兜底），但 `overflow: hidden` 容器造成的横向裁剪是真实的内容丢失。所以判定函数只对横向可见率与遮挡亮红牌。

#### 4.4.2 核心流程

`render_pdf_with_playwright` 的两阶段：

```
Phase 1 完整性闸门
    建页面(原视口) → set_content → 注入 KaTeX(渲染公式)
    → _detect_cutoff_on_page(threshold=0.9)
    → has_significant_cutoff ? 是 → 返回失败(has_cutoff=True)，整页放弃

Phase 2 单页缩放循环  scale ∈ [1.0, 0.9, 0.8, 0.7, 0.6, 0.5]
    建页面(视口×scale) → 打印 PDF → pypdf 数页数
    → 恰好 1 页 → 成功返回 scale_used
    → 否则换更小 scale 重试；全失败 → 返回失败
```

检测端的两段 JS 各自量化：

- 裁剪 JS：对每个「直接持有文本的叶子元素」，把它的可见矩形与**所有**设置了 `overflow: hidden/clip` 的祖先矩形求交，得

\[ \text{visible\_ratio} = \frac{\text{可见面积}}{\text{内容面积}}, \qquad \text{hvis} = \frac{\text{可见宽度}}{\text{内容宽度}} \]

  （内容面积用 `scrollWidth/scrollHeight` 补偿，把溢出部分也算进去）；
- 遮挡 JS：在元素上撒 2×2 到 5×4 的采样点网格，逐点 `document.elementFromPoint`，若命中**不相关**元素（非祖先/后代）且背景不透明度 > 0.5，记为遮挡点；遮挡点占比 ≥ 20% 判遮挡。

最终 `has_significant_cutoff` 的判据：文本 ≥ 3 字符 且（`hvis ≤ 0.5` 或 被遮挡）。

#### 4.4.3 源码精读

[两阶段渲染](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/mine_html_templates.py#L706-L742)：先按原图宽高比把页面格式限定为 Letter/A4 的横竖四种之一（长宽比落在对应区间才设置显式页尺寸），保证合成 PDF 有真实纸张的观感。[Phase 1](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/mine_html_templates.py#L748-L762) 先加载 KaTeX 再做 cutoff 检测——顺序有讲究：公式渲染会改变布局，必须检测「最终形态」。[Phase 2](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/mine_html_templates.py#L764-L804) 用 [pypdf 数页数](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/mine_html_templates.py#L781-L785)，内容稍一超长就缩一档重来，直到恰好一页——合成数据的粒度契约是「一页一页一文件」，与 u6-l1 数据集「PDF 恰好一页」的校验（`validate_pdf_pair`）严丝合缝。

[KaTeX 注入](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/mine_html_templates.py#L684-L703)：把 bench/katex 目录下的 css/js 通过 `add_style_tag/add_script_tag` 塞进页面，再调 `renderMathInElement` 按 `\( \)` 与 `\[ \]` 定界符自动渲染——与 u5-l3 公式评测用的是同一套 KaTeX 资产。

[裁剪 JS 的祖先求交](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/cutoff_detection.py#L112-L152)：沿 `parentElement` 一路向上，任何设置了 `overflow: hidden/clip`（含分轴的 `overflowX/Y`）的祖先都拿自己的矩形裁一遍当前元素的可见矩形，并记录第一个真正产生裁剪效果的祖先标签名。注释特意说明**跳过视口裁剪**——「PDF scaling handles viewport overflow」，纵向问题交给 Phase 2。

[遮挡 JS 的采样网格](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/cutoff_detection.py#L241-L268)：网格密度随元素尺寸自适应（每 20px 一列/行，封顶 5×4）；`isRelated` 排除祖先与后代关系（父容器盖住子文字不算遮挡）；`parseAlpha` 解析背景色透明度，**≤ 0.5 的半透明覆盖（水印、浮层）直接忽略**，≥ 20% 采样点被不透明元素命中才算数。

[判定函数](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/cutoff_detection.py#L362-L397)：`min_text_length=3` 过滤孤字符噪声，`max_visible_ratio=0.5` 即横向可见宽度不到一半才算显著。独立的 [CLI 入口](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/cutoff_detection.py#L505-L564) 可对一批 HTML 文件做 cutoff / no-cutoff 分类归档，cutoff 样本还附 PNG 截图便于人工复盘——同一套检测既嵌在流水线里当闸门，也能单独当质检工具用。

#### 4.4.4 代码实践

**实践目标**：亲手构造一个「HTML 有、渲染看不见」的页面，看闸门如何拦截。

**操作步骤**：

1. 安装检测环境：`pip install playwright pypdf` 后执行 `playwright install chromium`；
2. 新建目录 `cutoff_lab/`，放入两个文件（**示例代码**）：

`ok.html`——正常一页：

```html
<!DOCTYPE html><html><body>
<p>Everything here is fully visible and nothing is clipped.</p>
</body></html>
```

`bad.html`——窄容器装宽文本：

```html
<!DOCTYPE html><html><head><style>
.narrow { width: 100px; overflow: hidden; white-space: nowrap; }
</style></head><body>
<div class="narrow">This is a very long line of text that will be horizontally cut off</div>
</body></html>
```

3. 运行独立 CLI：`python -m olmocr.synth.cutoff_detection cutoff_lab`；
4. 查看生成的 `cutoff_lab_cutoff/` 与 `cutoff_lab_no_cutoff/` 两个目录的内容。

**需要观察的现象**：`bad.html` 被归入 `cutoff` 目录并附带同名 `.png` 截图，终端打印类似 `clipped: DIV hvis=0.xx "This is a very long..."`；`ok.html` 落在 no-cutoff 目录。

**预期结果**：横向裁剪率约 100px/约 570px，`hvis` 远低于 0.5，必然命中。若无浏览器环境，可改做源码阅读版：只读 [判定函数](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/cutoff_detection.py#L362-L397)，回答练习 1。运行输出细节随 Chromium 版本可能略有差异，具体打印格式待本地验证。

#### 4.4.5 小练习与答案

**练习 1**：为什么纵向溢出被有意忽略，横向却要亮红牌？

**答案**：纵向内容超出视口时，Phase 2 的缩放循环会缩小视口重新打印，Playwright 打印 PDF 会输出完整文档高度，纵向内容最终都进 PDF——「看不见」只是屏幕视口的假象。而 `overflow: hidden` 容器的横向裁剪发生在渲染层面，无论怎么缩放，被剪掉的文字永远进不了 PDF——是真实内容损失，必须拦。

**练习 2**：遮挡检测为什么要排除「祖先/后代」关系，又为什么忽略透明度 ≤ 0.5 的覆盖？

**答案**：排除祖先/后代——父容器背景「盖住」子文字是正常排版（比如带背景色的段落），不是内容丢失；`isRelated` 双向走 parent 链就是判断这层关系。忽略半透明覆盖——水印、版权浮层是有意叠在文字上的，它们下面的文字仍然要被 OCR 学会读出来，把水印判成 cutoff 反而会错杀合法样本。

**练习 3**：`render_pdf_to_base64png`（u2-l3）与 `render_pdf_with_playwright` 都产出图像，分工有何不同？

**答案**：前者是 **PDF → PNG** 的通用渲染器（调 pdftoppm），在本模块里用于把 Claude 初版 HTML 渲出的 PDF 转回对照图给模型看；后者是 **HTML → PDF** 的专用渲染器（调 Playwright 打印），负责把 HTML 定稿成合成 PDF，并内嵌 cutoff 闸门与单页缩放。一个读 PDF，一个写 PDF。

### 4.5 augmentations：densify、jpegify、故意错字与旋转

#### 4.5.1 概念说明

合成数据的一大优势是**难度可控**。[augmentations.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/augmentations.py) 提供三种增强，各自针对模型一类弱点：

- **densify（加密）**：真实文档很多页相当稀疏，模型学不到「在密集版面里逐字追踪」。让 Claude 把页面信息密度翻倍——缩小字号、加倍内容，但必须仍是一页。这是唯一动用 LLM 的增强。
- **jpegify（压缩噪声）**：渲染 PDF 后再走一遍 PNG → JPEG（质量 70～95 随机）→ PDF 的有损压缩，模拟扫描件/低质量文档的压缩伪影——这正是 u1-l1 里提到的「老扫描件 47.7 分」那类难点的轻量仿制。
- **introduce_text_errors（错字注入）**：往正文词里注入少量拼写错误。动机微妙：OCR 模型的职业病是「自作聪明纠错」——看见接近的词就输出词典词。故意在图像里埋错字、再配上「必须转录出这个错字」的 PRESENT 测试，就是在教模型**忠实转写，别自作主张**。

另有兄弟脚本 [rotate_html_templates.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/rotate_html_templates.py#L1-L13)：对 bench 侧 PDF 批量旋转 90/180/270 度并同步改写 markdown 的 `rotation_correction` 字段——注意它明确标注只用于**旋转评测**，不进训练集。

#### 4.5.2 核心流程

错字注入（最有工程味道的一个）：

```
解析 HTML → 收集候选词
    候选条件：纯 ASCII 字母词、长度 ≥ 5、
              且祖先不在 _SKIP_ANCESTORS（header/footer/table/标题/sup/sub/script/style/code/pre）
              且祖先类名不在 page-header/page-footer/page-number
→ 打乱后取前 N 个
→ 每词随机施加一种错字策略（swap 换 / delete 删 / duplicate 复制），首尾字符不动
→ 同一文本节点内从右往左替换（保住前面的偏移量）
→ 返回 (修改后 HTML, [{original_word, typo_word}])
```

错字注入发生在 **Playwright 渲染之前**（[接入点](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/mine_html_templates.py#L1890-L1896)），所以 PDF 图像里**真的画着错字**。生成测试时，每个错字再转成一条 PRESENT 测试，判定条件极讲究（见 4.5.3）。

#### 4.5.3 源码精读

[densify_html](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/augmentations.py#L16-L63)：提示词要求「信息量 2X、缩字号、结构保持、页脚不得与扩张后的正文重叠、仍须打印为一页」——最后一条是硬约束，天然由 4.4 的单页缩放循环把关。token 用量通过模块引用记回主模块的全局账本，成本统计不分家。

[apply_jpeg_compression](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/augmentations.py#L66-L125)：管线是「PDF → 1288px PNG → JPEG（随机质量 70～95）→ 打包回单页 PDF → `os.replace` 原地替换」。RGBA/LA/P 模式先铺白底再转，避免透明通道变黑。JPEG 质量由 4.1 的内容 sha1 种子决定，同页可复现。

[跳过名单](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/augmentations.py#L128-L164)：`_SKIP_ANCESTORS` 把表头表体、标题、上下标、代码块、script/style 全部豁免——错字只该出现在正文流里；改了表格或标题会让 4.6 节的 table/format 测试的「标准答案」与图像脱节，改了上下标会破坏脚注标记。

[_apply_typo 的三种策略](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/augmentations.py#L167-L193)：swap 交换相邻内部字符、delete 删一个、duplicate 复制一个；**首尾字符永不动**——保持词长近似与首尾特征，让错字「像手滑」而不是「像乱码」。

[从右往左替换](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/augmentations.py#L196-L248)：同一文本节点可能有多个错字，按位置降序应用编辑，先改后面的词不影响前面词的偏移量——字符串多重原地编辑的经典手法。

[错字 → PRESENT 测试的双重验证](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/mine_html_templates.py#L2027-L2064)：对每个错字构造 `TextPresenceTest(text=typo_word, max_diffs=0)`，必须**在改前 markdown 上失败**（原词不是这个拼法）且**在改后 markdown 上通过**（错字确实存在）才收录；同时把 `generate_tests_from_html` 可能误生成的同词 present 测试删掉防重复。`max_diffs=0` 意味着模糊匹配编辑预算为零——一字不差。这一步把「增强」和「质检」焊在一起：增强创造的新事实立刻获得一条守护它的测试。

#### 4.5.4 代码实践

**实践目标**：离线运行错字注入，验证三件事——确定性、跳过规则、首尾保留。

**操作步骤**：

1. 安装依赖：`pip install anthropic beautifulsoup4`（`olmocr` 本体在 u1-l2 已装；`augmentations` 的 import 链上需要 anthropic，本实践不会真调 API）；
2. 运行下面脚本（**示例代码**）：

```python
import random
from olmocr.synth.augmentations import introduce_text_errors

html = """<html><head></head><body>
<h1>Quarterly Financial Report</h1>
<p>This paragraph contains several important words that should be
   eligible for modification throughout the document.</p>
<footer>Page 12</footer>
</body></html>"""

rng = random.Random(42)
modified, records = introduce_text_errors(html, rng, num_errors=3)

for r in records:
    print(r["original_word"], "->", r["typo_word"])
print("---")
print(modified)
```

3. 把种子换成 `random.Random(7)` 再跑；再用同一种子跑两遍对比输出；
4. 对照 [tests/test_mine_html_templates_introduce_text_errors.py:11-74](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_mine_html_templates_introduce_text_errors.py#L11-L74) 核对：`_apply_typo` 是否真的永不动首尾字符。

**需要观察的现象**：

- 3 条 `original_word -> typo_word` 记录，错字全部落在 `<p>` 正文里；
- `<h1>` 的 `Quarterly`/`Financial`/`Report` 与 `<footer>` 的内容**永远不会**出现在记录里（跳过名单生效）；
- 每个错字首尾字符与原词一致；
- 同一种子两次运行输出完全相同；换种子输出改变。

**预期结果**：以上四点全部成立。若你的 olmocr 是仓库内 `pip install -e .` 安装，直接可用；否则把工作目录切到仓库根再运行。

#### 4.5.5 小练习与答案

**练习 1**：densify 与 jpegify 一个改 HTML、一个改 PDF，为什么分工在不同层？

**答案**：densify 是**语义级**增强（内容更多），必须在标注派生之前改 HTML，这样 markdown 标注自动跟随新内容；jpegify 是**成像级**增强（噪声更像扫描件），故意在渲染之后破坏像素质量，让「干净标注 + 脏图像」这一目标组合成立。顺序错了就会要么标注对不上、要么噪声进不了图。

**练习 2**：错字 PRESENT 测试为什么要求「改前失败且改后通过」两个条件，只查「改后通过」不行吗？

**答案**：只查改后通过，无法排除「这个词本来就以这个拼法在页面别处出现过」——那样的测试对模型是无效信号（不吃亏也能通过）。「改前失败」保证这条测试捕捉的确实是**本次注入引入的新事实**。这与 u5-l1 中 absent 测试最后还要反向复查一次 markdown 的做法同源：测试必须先自证无懈可击，才配当考题。

**练习 3**：旋转增强为什么独立成后处理脚本，而不在 `process_pdf` 里加个 `--rotate` 开关？

**答案**：两者的消费者不同。densify/错字改的是**训练数据**（md+pdf 配对），必须在主流程内完成才能保证标注同步；旋转改的是 **bench 评测数据**——把 `is_rotation_valid`/`rotation_correction` 写进 front matter、让模型走旋转纠错路径，属于对已有合成产物的批量再加工，天然是「生成完之后再跑一遍」的后处理，独立脚本让两个阶段解耦。

### 4.6 自动质检：generate_tests_from_html 与 bench 式单元测试

#### 4.6.1 概念说明

闭环的最后一环：既然 HTML 是完美 ground truth，就能**从它机械地推导出**一批机器可校验的断言——这正是 u5-l1 学过的 bench 测试格式。`generate_tests_from_html` 把 4.2 提示链埋的每个钩子都兑现成测试：

| 提示链的钩子 | 生成的测试 | 校验什么 |
|---|---|---|
| `<header>`/`<footer>`/页码 | ABSENT | 模型输出里**不应**出现页眉页脚文本 |
| 表格（含 rowspan/colspan） | TABLE | 目标格与上下左右/表头的邻接关系 |
| 正文句子 | ORDER | 两句话的先后顺序 |
| 罕见词（Zipf ≤ 3）与罕见数字 | PRESENT | 难词必须一字不差出现 |
| `\( \)`/`\[ \]` 公式 | MATH | 公式渲染等价（复用 u5-l3 校验器） |
| 标题/粗体/斜体标签 | FORMAT | markdown 格式还原正确 |
| `<sup>` 脚注标记 | FOOTNOTE | 脚注标记与上下文的位置关系 |
| 整页 | BASELINE | 重复字符、违禁字符等底线检查 |

贯穿始终的铁律：**每条测试先在标准答案上自跑一遍，通过了才收录**。标准答案（markdown）与测试同源于 HTML，按构造必然满足；自跑校验的是**测试机器本身**——正则归一化、模糊匹配、表格解析这套 machinery 在这条样本上是否工作正常。测试不自证的样本直接丢弃。这与 u5-l1「断言简单、无歧义、机器可校验」一脉相承。

#### 4.6.2 核心流程

```
输入：最终 HTML + pdf_id + page_num + random_gen
  0. 预处理：div.page-header/footer 改名为 header/footer 标签；
     删掉 header 之前 / footer 之后的游离元素
  1. ABSENT：页眉/页脚叶子文本 → max_diffs = 5% 长度；
     页码 → max_diffs = 0
  2. TABLE：parse_html_tables（u5-l3）铺开 rowspan/colspan；
     洗牌格子，随机抽一种邻接关系；构造 TableTest 在表格 HTML 上
     自跑，通过才收；每表至多 25 条；小于 2×2 的表跳过
  3. ORDER：syntok 切句 → 随机配对（max_diffs = 较长句 2%）自跑；
     PRESENT：wordfreq 挑 10 个 Zipf ≤ 3 罕见词 + 5 个罕见数字，
     TextPresenceTest 自跑通过才收
  4. MATH：正则抠出公式（至多 50 条）
  5. FORMAT：标题/粗体/斜体（至多 5 条）自跑
  6. FOOTNOTE：sup 标记（数字/单字母/†‡§¶，至多 5 种）自跑
  终筛：absent 反查 markdown；剔除无字母数字、含 LaTeX 定界符、
     含 Unicode 上下标、含 sup/sub 标签的字段；按「除 id 外全字段」
     签名去重
  收尾：无条件追加一条 BASELINE
输出：测试字典列表（JSONL 一行一条）
```

#### 4.6.3 源码精读

[函数签名与预处理](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/mine_html_templates.py#L807-L841)：`random_gen` 由 4.1 的内容 sha1 种子传入——**连测试抽样都是可复现的**。div 改名保证 `class="page-header"` 这种版式习惯写法也能享受 header 语义处理。

[ABSENT 生成](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/mine_html_templates.py#L861-L941)：找页眉页脚里「不嵌套其他目标标签」的叶子文本元素；「长度 > 3 **或含数字**」才算有意义——页码 `47` 长度不足 3 但有数字，照样生成 `max_diffs=0` 的测试（这就是为什么 `<footer><p>47</p></footer>` 恰好产出一条测试，见实践）。注意方向：页眉页脚文本出现在模型输出里反而**扣分**，因为训练目标 markdown（4.6.3 末尾的 `html_to_markdown_with_frontmatter`）本来就删掉了这些内容。

[TABLE 的自证收录](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/mine_html_templates.py#L943-L1052)：格子全洗牌后逐格抽一种关系（上下左右/左表头/顶表头），构造 `TableTest` 后**立即对表格原 HTML 跑一遍**，通过才进列表。复杂表格（rowspan/colspan 铺开后关系易错）在这里被自动剔除——自跑就是试金石。

[罕见词挑选](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/mine_html_templates.py#L1173-L1288)：先用正则把表格与公式从 markdown 里剥掉（它们有专项测试），syntok 切句清洗后统计词频；`zipf_frequency ≤ 3.0` 的词按（Zipf 升序，计数升序）排序取前 10，数字取出现最少的 5 个；每条 `TextPresenceTest` 都要在完整 markdown 上自跑通过。罕见词专项是「OCR 硬功夫」的考点集中营。

[MATH 测试](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/mine_html_templates.py#L1368-L1407)：三种定界符正则抠出公式，去重后至多 50 条；注意 math 测试在终筛中被明确豁免 LaTeX 检查（公式本体当然含定界符），判定交给 u5-l3 的渲染等价比对。

[终筛与去重](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/mine_html_templates.py#L1599-L1687)：absent 测试的文本若在正文 markdown 里出现（说明它其实不是页眉页脚专属词）整条剔除；所有文本字段必须含字母数字、不含 LaTeX 定界符、不含 Unicode 上下标、不含 sup/sub 标签——这些形态会干扰 u5-l1 的 `normalize_text` 与模糊匹配。最后按「除 id 外全字段」元组签名去重。

[BASELINE 收尾](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/mine_html_templates.py#L1689-L1742)：每页无条件附一条 `BaselineTest(max_repeats=30, check_disallowed_characters=True)`；先试跑，若因违禁字符失败（页面本身就含此类字符）则降级关掉该项检查——基线测试保底每页至少有一条测试。

而训练目标 markdown 由 [html_to_markdown_with_frontmatter](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/mine_html_templates.py#L300-L381) 产出：`extract_html_metadata` 从 html 标签取语言（`pt-BR` 折叠为 `pt`）、统计表格/图片占比判定 `is_table`/`is_diagram`（每图估 500 字符当量），拼出五字段 YAML front matter——正好是 u2-l4 `PageResponse` 的五个元数据字段，`natural_text` 由正文承担，u2-l5 的 `FrontMatterParser` 在训练侧原样解析。转换器 `PreserveTablesConverter` 特意**把表格保留为原始 HTML**（markdown 表达不了 rowspan/colspan），sup/sub 也保留为标签——与提示链第 4、5 条要求闭环。

#### 4.6.4 代码实践

**实践目标**：从测试反推行为——读 `test_page_num`，先纸面预测断言数量，再对照源码验证。

**操作步骤**：

1. 阅读 [test_page_num 测试](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/tests/test_mine_html_templates_mine_tests.py#L247-L283)：输入 HTML 的 footer 只有 `<p>47</p>`，断言 `absent` 且 id 含 `footer` 的测试恰好 1 条；
2. 纸面推演：`47` 长度 2、不满足 `len(text) > 3`，凭什么过「有意义文本」关？
3. 对照 [有意义文本判定](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/mine_html_templates.py#L904-L914)（`len(text) > 3 or 含数字`）与 [终筛的字母数字检查](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/mine_html_templates.py#L1599-L1687) 验证你的推演；
4. （可选，需较重依赖）若装齐 `anthropic playwright syntok wordfreq` 并执行过 `playwright install chromium`，可运行 `pytest tests/test_mine_html_templates_mine_tests.py -k test_page_num` 实证。

**需要观察的现象**：推演链为——`"47"` 含 2 个数字 → 通过有意义门槛 → `max_diffs=0` → 终筛 `contains_alphanumeric("47")` 为真 → absent 反查：footer 已被 markdown 转换器删除，`47` 不在正文 → 收录。恰好 1 条。

**预期结果**：纸面推演与断言一致；不装重依赖也能完成主体步骤 1-3。步骤 4 的实际运行结果待本地验证（依赖较重，playwright 浏览器下载约数百 MB）。

#### 4.6.5 小练习与答案

**练习 1**：为什么测试生成要专门「剥掉表格和公式」再去挑罕见词？

**答案**：表格内容与公式各有专项测试（TABLE/MATH）。若罕见词统计把它们算进去，可能出现：某罕见词其实只在表格里，模型把表格转录漏了，present 测试失败——但失败原因该由 table 测试报告，present 测试重复计罚会把单点错误放大成多点，扭曲评分粒度。测试各管各的领地。

**练习 2**：终筛为什么禁止测试字段里出现 Unicode 上下标（如 `²`）和 sup/sub 标签？

**答案**：模型输出端这些形态极不稳定——可能输出 `x²`、`x<sup>2</sup>` 或 `x^2` 的任意一种，u5-l1 的 `normalize_text` 归一化只处理部分形态。与其写一条「怎么输都容易误伤」的模糊测试，不如在源头把这类字段全部剔除，只留归一化后稳定可比的纯文本。脚注测试是显式例外（标记本来就是上标形态），单独放宽。

**练习 3**：这一节生成的测试 JSONL 与 u5-l1 的 bench `dataset.jsonl`、u6-l3 的 GRPO 奖励是什么关系？

**答案**：三者同格式同判定入口。`generate_tests_from_html` 产出的每行就是 bench 的一行规则，`load_single_test` 能直接加载；因此合成测试既能立刻用 `python -m olmocr.bench.benchmark` 对合成目录评分，也能整体作为 GRPO 的奖励素材——模型每渲染一页合成 PDF，跑这些测试算通过率当 reward。数据闭环因此升级成了「训练-评测-奖励」三合一闭环，这是 olmOCR-2 合成引擎最深的复利。

## 5. 综合实践

**任务**：浏览 `mine_html_templates.py` 的主流程与 `tests/test_mine_html_templates_*.py` 中任一测试，写半页总结，回答三个问题。建议这样展开：

1. **输入是什么**：从 [main() 的输入收集](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/synth/mine_html_templates.py#L2137-L2162) 出发，说明 PDF 清单/目录如何被水库采样、洗牌限量；单篇 PDF 又如何被 sha1 种子决定「选哪一页、注几个错字」。
2. **Claude 负责什么**：对照 4.2 的四步链，强调它做的是**版式逆向与自我修正**（看图建 HTML、看渲染差异返工），而非 u7-l1 那种对真实页面的转写；并指出 densify 是唯一由 LLM 执行的增强。
3. **生成结果如何被自动质检**：说明同一份 HTML 派生出两类产物——训练对（md+pdf）与测试（JSONL），测试先在标准答案上自跑、自证通过才收录；渲染端另有 cutoff 闸门与「恰好一页」缩放循环两道几何质检；错字增强还会反向生成守护新事实的 PRESENT 测试。

写作时可参考的骨架：先一句话概括闭环（「先有完美答案，再造图像」），再按「输入 → Claude 环节 → 质检环节」三段展开，最后一句点出「测试与训练对同源，所以合成数据同时是 SFT 素材、bench 考题和 GRPO 奖励」。

**可运行的辅助实验**（可选，帮助你在总结里写出真实证据）：完成 4.5.4 的错字注入脚本，把输出写进总结（例如「同种子两次运行输出逐字节一致，证明增强可复现」）。整个综合实践不需要 GPU、不需要 Claude API key；纯阅读即可完成。

## 6. 本讲小结

- 合成引擎把 OCR 训练数据的瓶颈反转为「先写完美答案（HTML），再造图像」：真实 PDF 随机一页 → Claude 四步链逆向重建 HTML → Playwright 渲染成单页 PDF，md+pdf 训练对与 bench 式单元测试**同源产出**，一次生成三处消费（SFT / bench / GRPO）。
- Claude 的角色是版式逆向工程师：方向门禁（temp 0）→ 结构分析（0.1）→ 初版 HTML（0.2）→ 渲染对照自我修正（1.0 + thinking），表格非矩形、输出截断一律降级或放弃；客户端对 Overloaded 做 5→10→20 秒的指数退避，`extract_code_block` 永取最后一个围栏。
- cutoff 检测是图像-标注一致性的机器闸门：溢出裁剪（横向可见率 ≤ 0.5 亮红牌，纵向交给缩放循环）与遮挡（≥20% 采样点被不透明无关元素覆盖）两类探测，任一命中整页丢弃。
- 三种增强分工明确：densify 在语义层加倍信息密度（渲染前改 HTML）、jpegify 在成像层注入压缩噪声（渲染后改 PDF）、错字注入制造「图像有错字、测试要求照抄」的样本对抗模型的自作聪明纠错——且全部由内容 sha1 种子驱动，完全可复现。
- 自动质检复用 u5-l1 的八类测试：每个提示链钩子（header/footer、表格、公式、上下标）都兑现成对应断言，**每条测试先在标准答案上自跑、通过才收录**；终筛剔除一切归一化不稳定的字段形态。
- 工程取向上，本模块与流水线主篇一致但更「苛刻」：pipeline 容忍单页失败走 fallback，合成引擎对可疑样本一律整页丢弃——训练数据宁可少、不可脏。

## 7. 下一步学习建议

- **下一讲（u7-l3）**：Dolma 结果查看器——学完合成数据后，顺理成章地看「转换结果如何被人工抽查」，把机器质检（本讲）与人工质检（viewer）对照理解。
- **回读源码**：带着本讲的视角回读 u6-l1 的 `dataloader.py`——`training/{name}/` 目录里 md+pdf 配对正是本讲 `process_pdf` 的产物，验证 `validate_pdf_pair` 的「恰好一页」校验为何与合成端的单页缩放循环呼应。
- **延伸阅读**：u6-l3 的 `grpo_train.py` 中奖励函数对 `load_single_test` 的调用——本讲生成的测试 JSONL 就在那里变成 reward；把「测试即奖励」的闭环亲手连一遍。
- **动手方向**：若你有 Anthropic API key，可对 `tests/gnarly_pdfs/` 里的任一 PDF 跑一遍 `python -m olmocr.synth.mine_html_templates --input_list <清单> --output_dir <目录> --max_tests 2`，亲眼看看 `output/` 下七类产物的样子（预计每页成本见 4.2.4 的估算）。
