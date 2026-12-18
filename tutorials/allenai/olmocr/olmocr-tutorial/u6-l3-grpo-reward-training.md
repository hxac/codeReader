# GRPO 强化学习：单元测试通过率作为奖励

> 所属单元：单元 6 模型训练（SFT 与 GRPO）· 第 3 讲
> 依赖：u6-l2（SFT 监督微调）、u5-l1（olmOCR-Bench 测试类型）

## 1. 本讲目标

学完本讲，你应该能够：

1. 解释「把 olmOCR-Bench 单元测试通过率当作 RL 奖励」的动机——它是 RLVR（可验证强化学习）思想在 OCR 上的落地；
2. 逐行读懂奖励函数 `olmocr_bench_reward` 与打分器 `evaluate_single_completion`：一个 completion 如何从「渲染出的页面图」走到「一个 0 到 1 之间的浮点分数」；
3. 描述 `OlmOCRBenchDataset` 如何把 bench 格式的 JSONL 变成携带测试元数据的训练样本，以及 TRL 框架「数据集列名 = 奖励函数形参名」的传参约定；
4. 理解 `GRPOTrainer`、多奖励函数加权装配、`TrainerCallback` 钩子（`DetailedRewardLoggingCallback` / `S3SyncCallback`）三者如何协作；
5. 说清 `--bench_type_filter` 全局变量的作用边界，以及 `DetailedRewardLogger` 往 wandb 写了哪些以 `bench_reward/` 为前缀的指标。

## 2. 前置知识

### 2.1 强化学习的三个词

- **策略（policy）**：就是模型本身。给定输入（页面图片 + 提示词），策略决定输出什么 token 序列。
- **奖励（reward）**：一个把输出映射成分数的函数。RL 的全部目标就是调整策略参数，让高奖励输出出现的概率变大。
- **策略梯度（policy gradient）**：把「奖励高了多少」翻译成「参数往哪个方向挪」的算法。本讲只用到直觉：**组内比其他 completion 分高的输出被加强，分低的被抑制**。

### 2.2 GRPO：不用裁判模型，组内互相比较

传统 RLHF（如 PPO）要额外训练一个「奖励模型」给输出打分，再训一个「价值网络」估计基线，工程重且容易被奖励模型骗（reward hacking，模型学会输出「奖励模型喜欢的样子」而非「真正好的内容」）。

GRPO（Group Relative Policy Optimization）的思路是：**对同一个 prompt 采样 \(G\) 个 completion 组成一个组，奖励在组内归一化后直接当优势（advantage）用**，既不需要奖励模型，也不需要价值网络：

\[ A_i = \frac{r_i - \bar{r}}{\sigma_r} \quad \text{其中 } \bar{r}、\sigma_r \text{ 是组内 } G \text{ 个奖励的均值与标准差} \]

- \(A_i > 0\)：这个 completion 比组内平均好，输出概率被推高；
- \(A_i < 0\)：比平均差，被压低；
- **关键推论**：如果组内 28 个 completion 全部同分（全过或全挂），则 \(\sigma_r = 0\)、\(A_i = 0\)，这个 prompt 在这一步**不产生任何梯度信号**。奖励必须「能在组内分出高下」，这是后面理解奖励设计细节的钥匙。

### 2.3 可验证奖励（RLVR）

对于数学、代码、OCR 这类**输出对错可以被程序自动判定**的任务，奖励函数可以直接是「验证器通过率」，不必学一个打分模型。好处：

1. **不可欺骗**：断言要么过要么不过，模型糊弄不了正则和渲染器；
2. **零训练成本**：验证器就是测试代码本身；
3. **优化目标即产品指标**：u5-l1 讲过，olmOCR-Bench 放弃全文编辑距离（对合法换序过严、对公式符号互换过松），改用「简单、无歧义、机器可校验」的事实断言。那么把这些断言直接当奖励，「在训练中提升的东西」和「最终评测中测量的东西」就是同一个东西。

olmOCR-2 的完整配方是：**合成数据 + SFT（u6-l1/u6-l2）打底 → GRPO（本讲）再强化**，bench 总分再涨约 4 分（u1-l1）。README 也把 [GRPO RL Trainer](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py) 列为官方推荐的复用组件之一（[README.md:493-502](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/README.md#L493-L502)）。

### 2.4 与前讲的接口

本讲大量复用前几讲建立的认知，不再重讲：

| 复用件 | 来自 | 在本讲的角色 |
|---|---|---|
| `render_pdf_to_base64png`，最长边 1288 | u2-l3 | 数据集把 PDF 单页渲染成模型可见的图 |
| `build_no_anchoring_v4_yaml_prompt` | u2-l4 | completion 的提示词，与线上推理一字不差 |
| 八种 `TestType` 与 `load_single_test` | u5-l1 | 奖励函数的核心依赖，本讲只需它的「调用面」 |
| `FrontMatterParser` | u2-l5、u6-l1 | 校验 claude_original 参考文件、front matter 奖励 |
| SFT 训练器 train.py | u6-l2 | GRPO 通常从 SFT 产出的检查点起步 |

## 3. 本讲源码地图

| 文件 | 作用 | 本讲精读范围 |
|---|---|---|
| [olmocr/train/grpo_train.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py) | GRPO 训练脚本：数据集、奖励函数族、日志器、main 装配线 | 全文 1593 行 |
| [olmocr/bench/tests.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py) | 单元测试的定义与执行（u5-l1 精读过判定细节） | 只看 `load_single_test` 调用面 |
| [olmocr/bench/sample_data/dataset.jsonl](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/sample_data/dataset.jsonl) | bench 格式测试规则的迷你样例（含 `pdfs/`） | 实践任务的原料 |
| [olmocr/data/renderpdf.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/data/renderpdf.py) | 页面渲染（u2-l3 已精读） | 仅被调用 |
| [pyproject.toml](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/pyproject.toml) | `train` / `bench` 两个 extras 的依赖清单 | 运行环境说明 |

u1-l4 曾把 `train → bench` 称为依赖图的「灵魂边」：训练代码 import 评测代码。本讲就是这条边的全景展开（[olmocr/train/grpo_train.py:34-38](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L34-L38)）：

```python
from olmocr.bench.table_parsing import parse_html_tables
from olmocr.bench.tests import load_single_test
from olmocr.data.renderpdf import render_pdf_to_base64png
from olmocr.prompts import PageResponse, build_no_anchoring_v4_yaml_prompt
from olmocr.train.front_matter import FrontMatterParser
```

## 4. 核心概念与源码讲解

本讲拆成三个最小模块：**4.1 GRPO 奖励函数**（分数怎么算出来）、**4.2 单测加载与判定**（样本怎么携带并执行测试）、**4.3 训练循环集成**（TRL 框架怎么把它们串起来）。

---

### 4.1 GRPO 奖励函数：单元测试通过率

#### 4.1.1 概念说明

奖励函数回答一个问题：**给定模型对一个页面转写出的 markdown，给它打几分？**

olmOCR 的答案分三层，按可靠性递减、按覆盖面递增：

1. **主奖励（本模块主角）**：这个页面在 bench JSONL 里登记的所有单元测试中，通过的比例。
   \[ r_i = \frac{\text{passed}_i}{\text{total}_i} \]
   分子是过了几条断言，分母是该页共有几条断言。注意它**不是 0/1 的硬信号**——比如某页有 8 条测试，模型过了 5 条得 0.625，过 3 条得 0.375。这正是 2.2 节说的「组内可比性」需要的：28 个采样更容易拉开差距，避免 \(\sigma_r = 0\) 的死组。
2. **辅助奖励（4.3 节装配）**：front matter 可解析性、表格/公式元素计数、HTML 表格规整度、EOS 终止、与 claude_original 参考的编辑距离、组内 medoid 一致性等，可按权重叠加。
3. **兜底**：completion 缺失或找不到测试时返回 `None`（不是 0），把「没法评」和「评砸了」区分开。

为什么不用「和参考文本的编辑距离」当主奖励？除了 u5-l1 讲过的判定失真，还有 GRPO 特有的原因：编辑距离对所有字一视同仁，把标题抄对和把公式抄错扣分可能一样多，梯度信号的方向性差；单元测试每条只盯一个**预先认定重要**的事实（某词出现、某词不出现、谁在谁前面、表格结构、公式等价），奖励的每一分都对应一个可解释的行为改善。

#### 4.1.2 核心流程

一次奖励计算的完整流程（伪代码）：

```text
olmocr_bench_reward(prompts, completions, completion_ids, pdf_path, jsonl_file, test_ids):
    对每个 completion（并行，线程池 ≤16 线程）:
        completion 若是 list，取 completion[0]["content"]
        relevant_tests = load_specific_tests_cached(jsonl_file, test_ids)   # 带缓存
        relevant_tests 按 _bench_type_filter 全局变量再筛一遍
        对每条 test:  passed, reason = test.run(completion)   # ← bench 的判定器
        micro: reward = 通过数 / 测试总数
        macro: reward = 各 TestType 通过率的平均（每种类型等权）
        把 overall / by_type / jsonl_file 等明细塞进 detailed_stats
    全部结果交给 detailed_reward_logger 累计
    返回 rewards 列表（长度 = completion 数）
```

micro 与 macro 两种平均方式的差异（[olmocr/train/grpo_train.py:1117-1120](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L1117-L1120) 的注释原文说明了这个设计）：

- **micro（默认）**：\( r = \frac{\sum_t \text{passed}_t}{\sum_t \text{total}_t} \)，每条测试一票。若某类测试数量占压倒性多数，它会主导奖励。
- **macro（`--reward_bench_macroavg`）**：\( r = \frac{1}{|T|}\sum_{t \in T} \frac{\text{passed}_t}{\text{total}_t} \)，每种 `TestType` 一票。防止「把 present 全做好」就能拿高分，而稀疏的 table/math 类型做烂了也几乎不掉分。

#### 4.1.3 源码精读

**① 主入口 `olmocr_bench_reward`**（[olmocr/train/grpo_train.py:1093-1102](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L1093-L1102)）——签名就是它与外界的全部契约：

```python
def olmocr_bench_reward(
    prompts,
    completions: list[str] | list[list[dict]],
    completion_ids: list[list[int]],
    pdf_path: list[str],
    jsonl_file: list[str],
    test_ids: list[list[str]],
    macro_average: bool = False,
    **kwargs,
):
```

`prompts`、`completions`、`completion_ids` 是 TRL 框架固定传入的；`pdf_path`、`jsonl_file`、`test_ids` 三个**列表形参的名字与数据集返回字典的键一字不差**——这是 TRL 的传参约定（详见 4.2）。框架每生成一批 completion，就按同名把数据集列批量喂进来。

**② 并行判定**（[olmocr/train/grpo_train.py:1130-1151](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L1130-L1151)）：先为每个 completion 打包一个参数元组，再交给线程池：

```python
max_workers = min(os.cpu_count() or 4, 16, len(completions))
with ThreadPoolExecutor(max_workers=max_workers) as executor:
    futures = [executor.submit(evaluate_single_completion, args) for args in eval_args]
    for future in futures:
        idx, reward, stats = future.result()
        ...
```

测试判定是 CPU 密集的（正则、模糊匹配、必要时还有 KaTeX 渲染），一个生成批有几十上百个 completion，所以用线程池并行，线程数上限取 CPU 数与 16 的较小者。结果按预先分配的 `rewards[idx]` 归位，**顺序与输入严格对齐**——GRPO 的组归一化要求每个奖励对回自己的 completion，顺序错乱会直接毁掉训练信号。

**③ 打分器 `evaluate_single_completion`**（[olmocr/train/grpo_train.py:590-600](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L590-L600)）——单个 completion 的完整判定，是本讲最重要的一段代码：

```python
i, completion, comp_jsonl_file, comp_pdf_path, comp_test_ids = args
...
if isinstance(completion, list):
    completion = completion[0]["content"]          # 从对话格式抽出正文
relevant_tests = load_specific_tests_cached(comp_jsonl_file, tuple(comp_test_ids))
```

接着按全局 `_bench_type_filter` 过滤（[olmocr/train/grpo_train.py:626-631](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L626-L631)，4.3 节详解），然后跑测试（[olmocr/train/grpo_train.py:638-653](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L638-L653)）：

```python
for test in relevant_tests:
    test_type = getattr(test, "type", "unknown")
    stats_by_type[test_type]["total"] += 1
    try:
        test_passed, failure_reason = test.run(completion)
        if test_passed:
            stats_by_type[test_type]["passed"] += 1
            overall_stats["passed"] += 1
    except Exception as e:
        # Count errored tests as failures
        continue
```

三个细节值得停一下：

- `test.run(completion)` 吃的是 **completion 原文**（含 YAML front matter 的整段 markdown），与 u5-l1 讲的 bench 判定入口完全一致；
- 测试执行抛异常时**按失败计**但不中断——奖励函数永远不能让训练崩掉；
- 每条测试同时计入 `by_type`（供 macro 平均与分类型日志）和 `overall`（供 micro 平均）。

最后算分并打包明细（[olmocr/train/grpo_train.py:655-675](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L655-L675)）：

```python
overall_reward = overall_stats["passed"] / overall_stats["total"] if overall_stats["total"] > 0 else 0.0
...
return i, overall_reward, detailed_stats
```

`detailed_stats` 里带着 `overall`、`by_type`、`pdf_path`、`jsonl_file`——这份明细不参与梯度，专门喂给 4.3 节的 `DetailedRewardLogger`。

**④ 判定器本身**在 bench 一侧。以最常用的 `present`/`absent` 类型为例（[olmocr/bench/tests.py:150-182](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L150-L182)）：

```python
threshold = 1.0 - (self.max_diffs / (len(reference_query) if len(reference_query) > 0 else 1))
best_ratio = fuzz.partial_ratio(reference_query, md_content) / 100.0
if self.type == TestType.PRESENT.value:
    if best_ratio >= threshold:
        return True, ""
```

两侧文本先过 `normalize_text`（[olmocr/bench/tests.py:47-80](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L47-L80)）再做模糊匹配，`max_diffs` 换算成容错阈值——u5-l1 已拆解过这条流水线，本讲只需记住接口：**`run(页面 markdown) → (是否通过, 失败原因)`**（[olmocr/bench/tests.py:114-126](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L114-L126)）。

#### 4.1.4 代码实践：无 GPU 模拟一次打分

**实践目标**：不碰 GPU、不装 TRL，用 sample_data 里的真实测试规则，亲手复现 `evaluate_single_completion` 的打分逻辑，观察「通过率奖励」的粒度和陷阱。

**操作步骤**：

1. 安装依赖（sample_data 的这条路径不需要 `train` extra）：

   ```bash
   pip install "olmocr[bench]"
   ```

   `bench` extra 提供 `fuzzysearch`、`rapidfuzz`、`playwright`、`lxml` 等（[pyproject.toml:92-106](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/pyproject.toml#L92-L106)）。注意 `olmocr.bench.tests` 顶层 import 了 KaTeX 渲染器，所以 playwright 的 **Python 包**必须装；但本任务选的测试只有 `present/absent/order` 三种类型，不会真正执行 KaTeX 渲染，因此**不需要**下载 chromium。
2. 在仓库根目录新建脚本（示例代码，命名 `reward_sim.py`）：

   ```python
   # 示例代码：模拟 evaluate_single_completion 的打分（无 GPU）
   import json
   from collections import defaultdict
   from olmocr.bench.tests import load_single_test

   PDF, PAGE = "multi_column_miss.pdf", 1

   tests = []
   with open("olmocr/bench/sample_data/dataset.jsonl") as f:
       for line in f:
           line = line.strip()
           if not line:
               continue
           entry = json.loads(line)
           if entry.get("pdf") == PDF and entry.get("page", 0) == PAGE:
               tests.append(load_single_test(entry))

   # 三个假 completion：空输出 / 用 present 测试的文本拼出来的"半成品" / 乱码
   good = "\n".join(t.text for t in tests if hasattr(t, "text"))
   candidates = {"empty": "", "assembled": good, "garbage": "xkcd 42 ???"}

   for name, comp in candidates.items():
       stats = defaultdict(lambda: [0, 0])
       for t in tests:
           stats[t.type][1] += 1
           if t.run(comp)[0]:
               stats[t.type][0] += 1
       passed = sum(v[0] for v in stats.values())
       total  = sum(v[1] for v in stats.values())
       print(f"{name:10s} reward={passed/total:.3f}  "
             + "  ".join(f"{k}:{v[0]}/{v[1]}" for k, v in sorted(stats.items())))
   ```

3. 运行 `python reward_sim.py`。

**需要观察的现象**：

- `multi_column_miss.pdf` 第 1 页共 8 条测试：4 条 `present`（[dataset.jsonl:1-4](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/sample_data/dataset.jsonl#L1-L4)）、1 条 `absent`（[dataset.jsonl:5](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/sample_data/dataset.jsonl#L5)）、3 条 `order`（[dataset.jsonl:7-9](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/sample_data/dataset.jsonl#L7-L9)）。
- 三种输出各得多少分、每种类型的通过明细。

**预期结果**（基于源码逻辑推断，**待本地验证**）：

- `assembled`：4 条 present 的期望文本被原样包含，全部通过；`absent` 检查的 "Downloaded from http://tobaccocontrol.bmj.com/" 未出现，通过；但 3 条 `order` 的 `before`/`after` 文本并不在拼出来的字符串里（[dataset.jsonl:7-9](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/sample_data/dataset.jsonl#L7-L9) 的 order 断言引用了拼串里没有的句子），应全部失败。总分约 **5/8 = 0.625**。
- `empty`：present 全挂；但 `absent` 在空文本上「空满足」（`partial_ratio` 为 0，小于阈值即判「确实不存在」），**应该通过**；order 因找不到锚文本失败。总分约 **1/8 = 0.125**。
- `garbage`：预期接近 **1/8 = 0.125**（同样只有 absent 空满足）。

**最重要的一问**：空输出的奖励为什么不是 0？——`absent` 类型断言「某些垃圾（页眉水印等）不该出现」，空输出天然全过。这就是为什么奖励体系里还要有 `present`/`baseline` 类测试兜住「摆烂输出」，也是 4.3 节引入 `--bench_type_filter`（可以只训某些类型）时必须小心的地方：**只保留 absent 类测试奖励，RL 会学会输出空串刷分**。

#### 4.1.5 小练习与答案

**练习 1**：GRPO 默认每个 prompt 采样 28 个 completion（`num_generations=28`）。假设某页只有 1 条 `present` 测试，且当前模型已很强，28 个采样全部通过。这一步训练会发生什么？

**参考答案**：28 个奖励全为 1.0，组内均值 1.0、标准差 0，归一化优势 \(A_i = 0\)，策略梯度为零，这一步对该 prompt 不产生参数更新（也不浪费负向信号）。这说明奖励设计要保证「组内有分差」：一个页面挂多条测试（通过率有梯度）、温度采样（默认 0.8）制造多样性，都是在制造分差。

**练习 2**：micro 与 macro 平均下，某页有 6 条 `present` + 1 条 `math` 测试，模型 present 全过、math 没过，两种 reward 各是多少？这解释了 `--reward_bench_macroavg` 存在的意义。

**参考答案**：micro = 6/7 ≈ 0.857——math 只占 1/7，惩罚被稀释，模型「偏科」也能拿高分；macro = (1.0 + 0.0)/2 = 0.5——每种 TestType 等权，稀疏但难的类型（math/table）获得与其类别平等的话语权。macroavg 是对抗「测试数量不均衡导致奖励偏科」的手段。

**练习 3**：为什么 `evaluate_single_completion` 里测试执行抛异常时选择「按失败计并 continue」而不是让异常上抛？

**参考答案**：奖励函数在 TRL 训练循环内部被调用，一个异常会让整个训练进程崩溃（损失一批样本甚至整个 run）。把异常测试当作失败，最坏情况是该 completion 得到偏低分数——错误方向是「保守」，永远不会因为奖励组件自身的 bug 而中断价值数小时/天的训练。这与推理 pipeline 的 best-effort 哲学（u2-l6）一致。

---

### 4.2 单测加载与判定：从 bench JSONL 到训练样本

#### 4.2.1 概念说明

GRPO 的训练单元不是「一份 PDF」，而是 **「一页 PDF + 它的全部测试规则」**。`OlmOCRBenchDataset` 的职责就是把 bench 格式的目录（`*.jsonl` 规则文件 + `pdfs/` 页面文件 + 可选的 `claude_original/` 参考转写）翻译成这样的样本。

一个样本里必须同时携带两类东西：

1. **喂给模型的**：页面渲染图 + 与线上推理相同的提示词（u2-l4 的 `build_no_anchoring_v4_yaml_prompt`）；
2. **喂给奖励函数的**：`pdf_path`、`jsonl_file`、`test_ids` 三件元数据——奖励函数拿它们才能找到该跑哪些断言。

第 2 类数据怎么从 `Dataset.__getitem__` 流进奖励函数？靠 **TRL 的按名传参约定**：TRL 会把数据集中除 prompt 以外的列，按**形参名匹配**打包成列表传给奖励函数。所以代码里出现了一个巧妙的「远程握手」：`__getitem__` 返回的字典键叫 `test_ids`，`olmocr_bench_reward` 的形参也叫 `test_ids`（[olmocr/train/grpo_train.py:1099](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L1099)），框架在中间做对接。`GRPOConfig` 里的 `remove_unused_columns=False`（[olmocr/train/grpo_train.py:1516](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L1516)）正是为了让这些「模型用不到」的列**不被框架自动丢弃**。

#### 4.2.2 核心流程

数据集构建期（`__init__`）做一次性的聚合：

```text
对 bench 目录下所有 *.jsonl（可按 --jsonl_filter 正则筛选文件名）:
    逐行解析 JSON:
        key = f"{pdf名}::{page}"          # 一页 = 一个训练样本
        首次出现 → 建新样本（渲染路径、jsonl_file、test_ids、claude_original）
        再次出现 → 往该样本的 test_ids 追加这条测试
按 key 排序保证可复现，再按 max_samples 截断
```

取样期（`__getitem__`，每个 epoch 都会重新执行）：

```text
render_pdf_to_base64png(pdf, page, target_longest_image_dim=1288)   # u2-l3 的渲染器
base64 → PIL Image
prompt = build_no_anchoring_v4_yaml_prompt()                        # u2-l4 的提示词
组装成 Qwen 对话格式的 messages
返回 {prompt, pdf_path, jsonl_file, test_ids, image, claude_original}
渲染失败 → 返回 None（防御性跳过）
```

打分期加载测试（`load_specific_tests_cached`）：以 `(jsonl_file, test_ids 元组)` 为键做 `lru_cache`——同一个 prompt 的 28 个共享完全相同的测试集合，**整组只解析一次 JSONL**，下一 epoch 再遇到同样本直接命中缓存。

#### 4.2.3 源码精读

**① 聚合逻辑**（[olmocr/train/grpo_train.py:425-502](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L425-L502)）——核心是 `pdf_page_key`：

```python
pdf_page_key = f"{pdf_name}::{page}"
if pdf_page_key not in pdf_data:
    pdf_data[pdf_page_key] = {
        "pdf_path": pdf_path, "pdf_name": pdf_name, "page": page,
        "jsonl_file": jsonl_file, "test_ids": [test_id], ...
    }
else:
    pdf_data[pdf_page_key]["test_ids"].append(test_id)
```

同一个 (pdf, page) 的多条测试**收拢成一个样本**——奖励因此才有 4.1 节说的「通过率粒度」。`--jsonl_filter` 按**文件名正则**筛选哪些类别的测试文件进训练集（[olmocr/train/grpo_train.py:433-450](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L433-L450)，如 `'arxiv|physics'`），注意它筛的是**文件**，与 4.3 节筛**测试类型**的 `--bench_type_filter` 是两个正交维度。最后 `sorted(pdf_data.keys())` 保证跨运行可复现（[olmocr/train/grpo_train.py:498-500](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L498-L500)）。

小考据：sample_data 的 [dataset.jsonl](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/sample_data/dataset.jsonl) 第 6 行是个空行，会走进 `json.JSONDecodeError` 分支被跳过并记 warning（[olmocr/train/grpo_train.py:490-495](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L490-L495)）——加载器对脏数据的态度同样是「跳过而非崩溃」。

**② 渲染与提示词**（[olmocr/train/grpo_train.py:516-544](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L516-L544)）：

```python
image_base64 = render_pdf_to_base64png(pdf_path, page_num, target_longest_image_dim=self.target_longest_image_dim)
...
text_prompt = build_no_anchoring_v4_yaml_prompt()
messages = [{"role": "user", "content": [{"type": "text", "text": text_prompt}, {"type": "image"}]}]
return {"prompt": messages, "pdf_path": pdf_path, "jsonl_file": jsonl_file,
        "test_ids": test_ids, "image": image, "claude_original": sample.get("claude_original")}
```

三个与前讲呼应的事实：渲染最长边硬编码 1288（[olmocr/train/grpo_train.py:1395](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L1395)）——与线上推理一致（u2-l3 讲过「推理与 GRPO 用 1288、SFT 用 1024」）；提示词与线上推理一字不差（训练-推理同源，u6-l1 的 round-trip 原则延续到 RL 阶段）；页码直接取 bench JSONL 的 `page` 字段，两者都是 1 起点约定，无需换算。

**③ 带缓存的测试加载**（[olmocr/train/grpo_train.py:552-587](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L552-L587)）：

```python
@lru_cache(maxsize=1024)
def load_specific_tests_cached(jsonl_file: str, test_ids_tuple: tuple):
    ...
    if test_data.get("id") in test_ids:
        test = load_single_test(test_data)   # ← bench 的官方反序列化入口
        relevant_tests.append(test)
        if len(relevant_tests) == len(test_ids):
            break                            # 找齐即提前退出
```

`list` 不可哈希，所以形参是 `tuple`——`lru_cache` 按参数哈希缓存。`load_single_test` 正是 u5-l1 精读过的分发器：按 `type` 字段把一行 JSON 构造成对应测试对象，构造期即完成字段校验（[olmocr/bench/tests.py:766-806](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/tests.py#L766-L806)）。GRPO 复用的正是这一个入口——**训练奖励与离线评测走同一条判定路径**，不存在「训练时一套标准、评测时另一套标准」的漂移风险。

**④ claude_original 参考文件**（[olmocr/train/grpo_train.py:371-423](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L371-L423)）：若 bench 目录带 `claude_original/`（Claude 产出的参考转写），数据集按 `{pdf名}_page{N}_pg1_repeat1.md` 命名约定找到它，并用 `FrontMatterParser` 校验其格式；**校验失败直接 `sys.exit(1)`**（[olmocr/train/grpo_train.py:406-416](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L406-L416)）。对比推理 pipeline 的 best-effort 兜底（u2-l6），这里是「参考数据坏了就别训了」——奖励的锚点脏了，整个训练方向都不可信，宁可在启动时就失败。

#### 4.2.4 代码实践：亲手聚合一次 bench 数据

**实践目标**：用纯标准库脚本复现 `_load_unique_pdfs_from_jsonl` 的聚合骨架，直观看到「多行测试 → 一个 (pdf, page) 样本」的收拢过程。本实践**不需要安装 olmocr**。

**操作步骤**：

1. 保存以下脚本（示例代码，命名 `bench_group.py`）并运行：

   ```python
   # 示例代码：模拟 OlmOCRBenchDataset 的样本聚合（纯标准库）
   import glob, json, os
   from collections import defaultdict

   folder = "olmocr/bench/sample_data"
   pdf_data = {}

   for jsonl_file in sorted(glob.glob(os.path.join(folder, "*.jsonl"))):
       with open(jsonl_file) as f:
           for line in f:
               line = line.strip()
               if not line:
                   continue                      # 空行直接跳过
               entry = json.loads(line)
               pdf, page, tid = entry.get("pdf"), entry.get("page", 0), entry.get("id")
               if not (pdf and tid):
                   continue
               key = f"{pdf}::{page}"
               sample = pdf_data.setdefault(key, {"jsonl": os.path.basename(jsonl_file), "types": defaultdict(int)})
               sample["types"][entry["type"]] += 1

   for key in sorted(pdf_data):
       print(f"{key:40s} {dict(pdf_data[key]['types'])}")
   ```

2. 观察输出中每个 `pdf::page` 组的类型构成。

**需要观察的现象**：`multi_column_miss.pdf::1` 恰好收拢 8 行测试（present×4、absent×1、order×3）；dataset.jsonl 里其余若干组分别以 table、math、present 等类型为主。

**预期结果**（基于对文件的实际核对）：至少能看到 `multi_column_miss.pdf::1` 等多个组；table/math 类测试集中在另外几个 pdf 组。每组将来的 reward 分母 = 该组测试总数。具体各组数量**待本地验证**。

3. （可选）把 `folder` 换成任何 olmOCR-Bench 完整数据目录，这就是训练集的真实规模统计。

#### 4.2.5 小练习与答案

**练习 1**：为什么训练单元是「页」而不是「整份 PDF」？

**参考答案**：bench 的测试规则本来就按页登记（每行 JSON 有 `page` 字段），VLM 一次转写一页（u2-l4 提示词约束的就是单页）；以页为单元还能把一份多页文档拆成多个独立样本，扩充样本量，且每页的奖励粒度天然精细（5/8 与 3/8 的差距比整篇 0/1 细得多）。

**练习 2**：`load_specific_tests_cached` 为什么用 `lru_cache` 而不是在 `__init__` 时把所有测试一次性加载进内存？

**参考答案**：训练集可能有数千个 (pdf, page) 样本、每个只在自己的生成批被用到。`lru_cache` 惰性加载：首次用到某组才解析对应 JSONL（且提前退出找齐即停），热点组（epoch 反复采到）常驻，冷组换出。配合 `maxsize=1024` 有界，兼顾解析成本与内存。代价是同一 JSONL 可能被多个组各读一遍——以重复 IO 换内存峰值，是合理的取舍。

**练习 3**：`__getitem__` 渲染失败时返回 `None`（[olmocr/train/grpo_train.py:546-549](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L546-L549)），这与 u6-l1 SFT dataloader 里「任一步返回 None 即整条过滤」是同一手法。猜一猜：SFT 侧靠什么把 None 样本挡在训练外？GRPO 侧 TRL 默认的 collator 对 None 是否同样宽容？

**参考答案**：SFT 侧靠 `QwenDataCollator` 显式过滤 None 样本（u6-l2 讲过）。GRPO 侧把 collator 交给了 TRL 默认实现，`OlmOCRBenchDataset` 返回 None 属于防御性意图，但 TRL 默认 collator 未必容忍 None 样本；若某样本渲染持续失败，实际行为取决于所用 TRL 版本对 None 的处理（**待确认**，可在小规模数据上试跑观察）。这提示我们：跨框架拼装时，「返回 None 表示跳过」的内部约定不会自动传播到框架的 collator。

---

### 4.3 训练循环集成：GRPOTrainer、Callback 与多奖励装配

#### 4.3.1 概念说明

u6-l2 的 SFT 是**手写训练循环**（自己 forward/backward/optimizer.step）；GRPO 则改为**框架托管**：`trl.GRPOTrainer` 接管采样、组归一化、梯度更新、日志、保存，olmOCR 只提供三样东西：

1. **模型**（从 SFT 检查点起步；argparse 默认值 `Qwen/Qwen2.5-VL-7B-Instruct` 只是占位，[olmocr/train/grpo_train.py:1231](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L1231)）；
2. **奖励函数列表与权重**（`reward_funcs` + `reward_weights`）；
3. **回调（TrainerCallback）**——挂在训练生命周期上的钩子。本讲涉及两个：`DetailedRewardLoggingCallback`（每次日志事件时把累计的奖励明细写 wandb 并清零）和 `S3SyncCallback`（每次存档后用 s5cmd 把输出目录同步到 S3）。

为什么需要 Callback？因为奖励明细（分类型通过率）是**奖励函数在打分时顺手攒出来的**，而 wandb 的写入时机由**训练循环的日志节奏**（`logging_steps=5`）决定——两者分属不同组件，`DetailedRewardLogger` 全局单例做中转站：奖励函数往里累加，Callback 在恰当时机倒出去。

#### 4.3.2 核心流程

`main()` 是一条与 u2-l1「main() 是纯编排层」同风格的装配线：

```text
解析 argparse → 写全局 _bench_type_filter
rank 0 初始化 wandb（其余 rank 跳过）
加载 processor → 按模型名分派 Qwen2.5-VL / Qwen3-VL 类 → bf16 加载模型
构建 train / eval 两个 OlmOCRBenchDataset（1288 渲染）
按 --reward_* 开关装配 reward_funcs / reward_weights / reward_names
    ↓ 一个都没开？→ 报错 return（短路）
构造 GRPOConfig（max_completion_length=8000、num_generations=28、
    loss_type=bnpo、scale_rewards=group、beta=0、vllm colocate…）
构造 GRPOTrainer(model, args, processing_class, datasets, reward_funcs)
trainer.add_callback(DetailedRewardLoggingCallback)   ← 用了 bench 奖励才加
trainer.add_callback(S3SyncCallback)                   ← 给了 --s3_save_path 才加
trainer.train() → save → wandb.finish
```

一次训练 step 中，奖励相关部分的生命周期（本讲规格要求的核心流程图，请读者在实践里核对每个节点）：

```text
Dataset.__getitem__ ──→ 渲染页面图 + prompt + (pdf_path, jsonl_file, test_ids)
        │
TRL 采样 num_generations=28 个 completion（vLLM colocate，温度 0.8）
        │
TRL 按列名把元数据打包 → 调用每个 reward_funcs[i] → 各自返回分数列表
        │   ├─ olmocr_bench_reward（本讲主角）
        │   │     └─ ThreadPoolExecutor → evaluate_single_completion
        │   │           ├─ load_specific_tests_cached → load_single_test（bench）
        │   │           ├─ _bench_type_filter 类型过滤
        │   │           ├─ test.run(completion) 逐条判定
        │   │           ├─ micro/macro 通过率 → reward
        │   │           └─ detailed_stats → detailed_reward_logger 累计
        │   └─ 其余辅助奖励（front_matter / eos / medoid / …）
        │
TRL 按 reward_weights 加权求和 → 组内归一化成优势 → 策略梯度更新参数
        │
logging_steps=5 触发 on_log → DetailedRewardLoggingCallback
        └─ log_to_wandb：跨 rank all_gather → rank 0 写 wandb + 控制台摘要 → clear()
```

#### 4.3.3 源码精读

**① `_bench_type_filter` 全局变量**（[olmocr/train/grpo_train.py:48-49](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L48-L49)）：

```python
# Global variable for bench type filtering
_bench_type_filter: Optional[List[str]] = None
```

它在 `main()` 里被 CLI 参数赋值（[olmocr/train/grpo_train.py:1217-1223](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L1217-L1223) 用 `action="append"`，可重复传 `--bench_type_filter table --bench_type_filter math`；[olmocr/train/grpo_train.py:1336-1340](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L1336-L1340) 写入全局），在 `evaluate_single_completion` 里被消费（[olmocr/train/grpo_train.py:626-631](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L626-L631)）：

```python
if _bench_type_filter:
    relevant_tests = [t for t in relevant_tests if getattr(t, "type", "unknown") in _bench_type_filter]
    if not relevant_tests:
        return i, None, None
```

**作用**：训练时只让指定类型的测试参与打分，其余类型的测试即使加载了也不进分母——例如专门针对 table/math 弱项做专项 RL。**为什么用全局变量而不是函数参数**？TRL 按固定约定调用奖励函数（prompt/completions + 数据集列），要传自定义配置就得像 `--reward_bench_macroavg` 那样现造一个闭包包装（[olmocr/train/grpo_train.py:1428-1437](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L1428-L1437) 的 wrapper 就是这种写法）；而过滤逻辑还要穿透 `olmocr_bench_reward → executor.submit → evaluate_single_completion` 三层调用，模块级全局是改动最小的通道——代价是奖励函数不再是纯函数。**设计警示**（承接 4.1.4 的发现）：过滤后没有剩余测试时返回 `None` 奖励；更隐蔽的是，若某类型在该页本就没有测试，过滤等于把奖励架空，**切不可只按 absent 过滤**。

**② 多奖励装配**（[olmocr/train/grpo_train.py:1417-1496](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L1417-L1496)）：每个 `--reward_*` 开关都是 `nargs="?"`——裸写 `--reward_bench` 得默认权重 1.0，写 `--reward_bench 0.5` 得 0.5，不写则该奖励不参与。装配完把权重列表塞进 `GRPOConfig(reward_weights=...)`（[olmocr/train/grpo_train.py:1527](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L1527)），TRL 负责加权合成总奖励。六个辅助奖励一览：

| 奖励函数 | 信号 | 是否需要 claude_original | 位置 |
|---|---|---|---|
| `bench_edit_distance_reward` | 与参考转写的 `fuzz.ratio` 相似度 | 是 | [L682-724](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L682-L724) |
| `medoid_reward` | 组内两两 Levenshtein 距离，离「组中心」越近分越高 | 否（组内自比） | [L727-798](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L727-L798) |
| `reward_front_matter` | front matter 可解析得 0.5，五个字段与参考逐个匹配各 +0.1 | 可选 | [L801-897](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L801-L897) |
| `reward_element_count` | 表格数、公式数与参考各占 0.5 | 是 | [L900-989](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L900-L989) |
| `reward_rect_tables` | completion 中 HTML 表格的矩形率（复用 bench 的 `parse_html_tables`） | 否 | [L992-1050](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L992-L1050) |
| `reward_eos` | completion_ids 末位是否为 EOS token（鼓励干净收尾，防止拖满 8000 token） | 否 | [L1053-1090](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L1053-L1090) |

装配线的精神：**单测通过率是主信号，辅助奖励是可组合的补丁**——比如 bench 奖励对「输出格式合法但不完整」不敏感时，`reward_front_matter` 与 `reward_eos` 提供格式层面的第二道梯度。

**③ GRPOConfig 关键字段**（[olmocr/train/grpo_train.py:1499-1540](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L1499-L1540)）：

- `max_prompt_length=3000`、`max_completion_length=8000`：completion 预算上限；
- `num_generations=28`：GRPO 的组大小 \(G\)（[olmocr/train/grpo_train.py:1325](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L1325)）；
- `loss_type="bnpo"`（可选 grpo/exo）、`scale_rewards="group"`：组内 std 归一化——2.2 节公式的框架侧落点；
- `beta=0.0`：**KL 惩罚系数为零**，即不加载参考模型、不约束与初始策略的距离。配合「可验证奖励本身就很难被 hacking」的判断，这是 RLVR 风格的典型配置；
- `use_vllm=True, vllm_mode="colocate"`：生成走常驻同卡 vLLM（显存只分 15%，`vllm_gpu_memory_utilization=0.15`）——u3-l3 的 vLLM 知识迁移到这里；
- `log_completions=True, num_completions_to_print=2`：训练日志里直接打印样本 completion，便于人工嗅探退化输出。

**④ GRPOTrainer 与 Callback 挂载**（[olmocr/train/grpo_train.py:1547-1564](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L1547-L1564)）：

```python
trainer = GRPOTrainer(model=model, args=grpo_config, processing_class=processor,
                      train_dataset=train_dataset, eval_dataset=eval_dataset, reward_funcs=reward_funcs)
if args.reward_bench is not None or args.reward_bench_macroavg is not None:
    trainer.add_callback(DetailedRewardLoggingCallback())
if args.s3_save_path is not None:
    trainer.add_callback(S3SyncCallback(args.s3_save_path, args.output_dir))
```

`S3SyncCallback`（[olmocr/train/grpo_train.py:251-313](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L251-L313)）在 `on_save`/`on_train_end` 时用 `s5cmd sync --delete` 把输出目录镜像到 S3（排除 `*.lock` 与 `.git/*`，仅 rank 0 执行）——多卡训练的检查点安全网。

**⑤ `DetailedRewardLogger` 与 wandb 指标体系**（[olmocr/train/grpo_train.py:57-238](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L57-L238)）：

- 奖励函数每批调用 `add_batch_stats(detailed_stats)`（[olmocr/train/grpo_train.py:1169](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L1169)），累加进 `accumulated_stats` 的三个维度：**overall**（总通过/总数）、**by_type**（按 `TestType`）、**by_jsonl**（按测试文件名，即文档类别）。`defaultdict` 的工厂函数特意写成具名函数 `_make_type_stats` 而非 lambda——注释直言「picklable, unlike lambdas」（[olmocr/train/grpo_train.py:52-54](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L52-L54)），因为多卡场景要用 `dist.all_gather_object` 序列化这些统计（[olmocr/train/grpo_train.py:170-184](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L170-L184)）；
- **写入 wandb 的指标**（`get_summary_stats`，[olmocr/train/grpo_train.py:102-123](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L102-L123)），全部以 `bench_reward/` 为前缀：

  | wandb 指标键 | 含义 |
  |---|---|
  | `bench_reward/total_completions` | 累计评估的 completion 数 |
  | `bench_reward/overall_pass_rate` | 全局通过率（通过数 ÷ 总测试数） |
  | `bench_reward/{test_type}/pass_rate` | 该类型测试的通过率 |
  | `bench_reward/{test_type}/total_tests` | 该类型测试累计条数 |
  | `bench_reward/{test_type}/avg_tests_per_completion` | 平均每个 completion 挂多少条该类型测试 |
  | `bench_reward/jsonl_{文件名}/pass_rate` | 该测试文件（文档类别）的通过率 |
  | `bench_reward/jsonl_{文件名}/total_tests` | 该文件累计测试条数 |

- 时序与清零：`DetailedRewardLoggingCallback.on_log`（[olmocr/train/grpo_train.py:241-248](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L241-L248)）在训练器每次日志事件（`logging_steps=5`，即每 5 步）触发：先 `log_to_wandb`（内部跨 rank 聚合，rank 0 调 `wandb.log(summary)` 且**故意不传 step**，见 [L207](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L207) 注释「否则 wandb 会混淆」，同时往控制台打一段人类可读摘要，[olmocr/train/grpo_train.py:211-234](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L211-L234)），然后 `clear()` 清零累计器——所以这些指标反映的是**两次日志事件之间的增量**而非全程累计。按类型分解的 reward 日志体系（本讲学习目标之二）指的就是这张表：它能直接回答「训练是否在提升 math 类通过率、还是只把 present 刷上去了」——这是 GRPO 训练最重要的诊断面板。

**⑥ 多卡细节**：`is_main_process()` 靠 `LOCAL_RANK`/`RANK` 环境变量或 `dist.get_rank()` 判定（[olmocr/train/grpo_train.py:316-334](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L316-L334)）；wandb 只在 rank 0 初始化（[olmocr/train/grpo_train.py:1346-1352](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L1346-L1352)），其余 rank 的 `report_to=[]`；`on_log` 在每个 rank 都会触发，`_gather_across_ranks` 用 `all_gather_object` 把各 rank 攒的明细汇到 rank 0——否则 wandb 上的通过率只覆盖了 1/N 的数据。

#### 4.3.4 代码实践：定位奖励链路并画出流程图（本讲核心实践）

**实践目标**：完成本讲规格指定的任务——在源码中定位奖励计算函数，画出一次 completion 从渲染到打分的流程图，解释 `_bench_type_filter` 全局变量，列出 `DetailedRewardLogger` 写入 wandb 的指标。全程只需读源码，**不需要 GPU**。

**操作步骤**：

1. 在仓库根目录用两条搜索定位奖励计算链路（也可用编辑器的全局搜索）：

   ```bash
   grep -n "overall_reward" olmocr/train/grpo_train.py
   grep -n "load_single_test" olmocr/train/grpo_train.py
   ```

2. 核对命中位置：
   - `overall_reward`：定义于 [olmocr/train/grpo_train.py:656](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L656)（`evaluate_single_completion` 内的通过率计算），另在 [L670](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L670) 的日志语句中出现；
   - `load_single_test`：[L35](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L35) 导入自 bench，[L578](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L578) 在 `load_specific_tests_cached` 中调用。
3. 依次通读四个节点（每个 5~15 分钟）：`OlmOCRBenchDataset.__getitem__`（L507-549）→ `olmocr_bench_reward`（L1093-1194）→ `evaluate_single_completion`（L590-679）→ `DetailedRewardLogger`（L57-238）。
4. 画出流程图（手绘或 mermaid 均可），与 4.3.2 的参考流程图逐节点核对，标注每个节点对应的函数名与行号。
5. 回答两个解释题：`_bench_type_filter` 为什么必须做成全局变量？它过滤后为空时奖励函数返回什么、这对训练有什么含义？（参考答案见 4.3.3①；也可对比 [L1428-1437](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L1428-L1437) 的闭包包装法。）
6. 列出 `DetailedRewardLogger` 写入 wandb 的全部指标键名，并标注每个键来自 `get_summary_stats` 的哪一行。

**需要观察的现象**：搜索命中的行号是否与上面一致；流程图能否把「数据集列名 → 奖励函数形参」的跨组件传参画清楚。

**预期结果**：流程图应与 4.3.2 的参考图同构（节点可能多寡，但渲染 → 采样 → 打分 → 组归一化 → 日志的顺序不能错）；wandb 指标清单应与 4.3.3⑤ 的表格完全一致。若 repo 后续更新导致行号漂移，以 grep 结果为准。

#### 4.3.5 小练习与答案

**练习 1**：`--jsonl_filter` 与 `--bench_type_filter` 都能让「部分测试不参与训练」，两者分别在哪个层面起作用？先删哪个会改变数据集大小？

**参考答案**：`--jsonl_filter` 在**数据集构建期**按文件名筛选 JSONL 文件（L433-450），被排除文件里的 (pdf, page) 样本整个消失，数据集变小；`--bench_type_filter` 在**打分期**按测试类型过滤已加载的测试（L626-631），数据集大小不变，只是部分类型不进奖励的分母。前者选「训练哪类文档」，后者选「优化哪类能力」。

**练习 2**：`beta=0.0` 意味着什么？什么情况下你可能会想把它调为非零？

**参考答案**：`beta` 是相对参考模型的 KL 惩罚系数，0 表示不加载参考模型、不约束策略漂移（省一份 7B 模型的显存与计算）。可验证奖励本身难以被 hacking，所以敢放开漂移。但若你观察到 wandb 上通过率上升、`log_completions` 打印的样本却出现格式怪异或语言漂移（奖励没覆盖到的自由度被任意优化），就该考虑加一点 KL 把策略拴在 SFT 检查点附近。

**练习 3**：`medoid_reward` 不需要任何参考答案——它在 28 个组内成员之间算两两 Levenshtein 距离，给「组中心」满分（[olmocr/train/grpo_train.py:763-798](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L763-L798)）。它与 bench 奖励的信息来源有何不同？组合使用时互补在哪里？

**参考答案**：bench 奖励是**外部事实信号**（对照人类写定的断言，绝对但稀疏——每页只有几条）；medoid 是**内部一致性信号**（多数派意见，稠密但无绝对标准——组内集体错也会一致）。互补点：当测试覆盖不到的细节（措辞、空白、标题级别）上出现多数派习惯时，medoid 能把组内共识强化；风险是组整体退化时它没有纠错能力，所以它只适合做低权重的辅助奖励，主信号仍须是 bench。

---

## 5. 综合实践：搭一个「迷你奖励管线」

**任务**：把本讲三个模块串成一个可运行的脚本 `reward_sandbox.py`——它就是去掉 TRL/torch/GPU 的 `olmocr_bench_reward`，用来在训练前「试吃」你的奖励配置。

1. **数据准备**：用 4.2.4 的聚合逻辑，把 `olmocr/bench/sample_data` 按页收拢成样本字典（`pdf::page` → test_ids、jsonl_file）。
2. **打分器**：用 4.1.4 的方法经 `load_single_test` 加载 `multi_column_miss.pdf::1` 的 8 条测试，为三个假 completion（`empty` / `assembled` / `garbage`）各算一遍 micro 通过率。
3. **mini medoid**：仿照 [olmocr/train/grpo_train.py:763-798](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/train/grpo_train.py#L763-L798)，用 `rapidfuzz.distance.Levenshtein.distance` 对三个候选两两算距离，找出平均距离最小者（medoid），按 `1 - 距离/最大距离`（medoid 记 1.0）给分。
4. **日志器**：仿照 `get_summary_stats` 的键名，打印 `bench_reward/overall_pass_rate`、各 `bench_reward/{type}/pass_rate`，再加一行 `reward: bench=..., medoid=...`。
5. **对照与思考**（写进脚本输出末尾的注释或你的笔记）：
   - `assembled` 的 bench 分约 0.625 却拿不到满分——缺的 order 断言说明什么？（奖励只认「登记过的事实」，转写完整度的其余部分由辅助奖励兜。）
   - 三个候选的 medoid 分数与 bench 分数排序一致吗？什么时候会不一致？（一致性与正确性是两个维度。）
   - 若把这三个候选当作一个 GRPO 组做组内归一化，谁的 \(A_i > 0\)、谁被抑制？（把 2.2 节公式手动算一遍。）

**预期结果**：脚本在只装了 `olmocr[bench]` 的环境即可运行，输出各候选的分解通过率与两种奖励的对比。具体数值**待本地验证**（4.1.4 的推断值可作对照）。完成后再去看 `olmocr_bench_reward` 的真身，你会发现自己的沙盒与它的差别只剩「并行、macro 平均、明细日志」三件事——那正是框架替你做的部分。

## 6. 本讲小结

- **可验证奖励是本讲一切设计的出发点**：OCR 输出质量可被机器判定，于是 olmOCR 直接把 olmOCR-Bench 单元测试搬进 RL——`r = 通过测试数 / 测试总数`，与最终评测同源、不可欺骗、零训练成本；`beta=0`（无 KL、无参考模型）正是基于「奖励验证器不可骗」的自信。
- **打分链路**：`OlmOCRBenchDataset` 把「一页 + 它的全部测试规则」打包成样本（渲染 1288、提示词与线上同源），TRL 按列名把 `pdf_path/jsonl_file/test_ids` 喂给 `olmocr_bench_reward`；线程池并行调用 `evaluate_single_completion`，经 `lru_cache` 的 `load_single_test` 加载测试、逐条 `test.run(completion)` 判定，返回 micro/macro 通过率。
- **奖励是连续的、带分解的**：每页多条测试让通过率有粒度（5/8 vs 3/8），组内 28 个采样才拉得出优势；`--bench_type_filter` 全局变量可做类型专项训练（当心只剩 absent 时空输出刷分的反例）。
- **框架协作**：`GRPOConfig`（组归一化、vLLM colocate 生成、加权多奖励）+ 两个 `TrainerCallback`——`DetailedRewardLoggingCallback` 借全局 `DetailedRewardLogger` 单例，在每 5 步的日志事件把跨 rank 聚合的 `bench_reward/*` 指标写进 wandb 后清零；`S3SyncCallback` 负责检查点上云。
- **六种辅助奖励可组合**：front matter 可解析性、元素计数、表格矩形率、EOS 终止、参考编辑距离、组内 medoid——主信号管事实，辅助信号管格式与一致性。
- **工程取向**：奖励组件永不崩溃（异常测试按失败计、脏 claude_original 才 sys.exit）、顺序严格对齐、跨 rank 聚合——训练循环里每一处「宁可保守」都服务于「几十小时训练不许白跑」。

## 7. 下一步学习建议

- **u6-l4（训练配置系统与 Muon 优化器）**：看 SFT 侧如何用 dataclass + OmegaConf 组织配置、Muon 的 Newton-Schulz 正交化如何加速训练；可与本讲的 TRL 配置面（GRPOConfig）对比两种配置管理风格。
- **u7-l1（silver 数据构建）与 u7-l2（合成数据）**：本讲数据集里的 `claude_original/` 参考文件从哪来、olmOCR-2 的合成数据引擎如何产出「自带单元测试」的训练 PDF——它们是 GRPO 奖励的上游供给。
- **源码延伸阅读**：`trl` 库中 `GRPOTrainer._calculate_rewards` 与组归一化的实现（对照 2.2 节公式看 `scale_rewards="group"` 的框架侧代码）；[olmocr/bench/benchmark.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/benchmark.py)（u5-l2）看同一批测试在离线评测中如何被消费——训练与评测共享 `load_single_test`，这条「灵魂边」值得双向走一遍。
