# 运行时指标与监控：MetricsKeeper 和 WorkerTracker

> 代码版本：`f7cfe4c` ｜ 关键文件：`olmocr/metrics.py`（200 行，仅标准库依赖）、`olmocr/pipeline.py`（1533 行）

## 1. 本讲目标

学完本讲，你应该能够：

1. 解释 `MetricsKeeper` 用 `deque` 增量维护滑动窗口的方式——为什么每次 `add_metrics` 的清理代价是摊还 O(1)、为什么「Lifetime」与「Recently」两列速率会相同或分叉、以及惰性清理（只在 `add_metrics` 时驱逐旧条目）带来的观察效果。
2. 读懂 `WorkerTracker` 的状态上报——`started` / `finished` / `errored` 三个状态分别埋在 `process_page` 的哪些路径上、为什么每个 work item 开始时要 `clear_work` 清零、表格里「started − finished − errored」为什么就是每个 worker 的在途页数。
3. 描述 `metrics_reporter` 每 10 秒打印的三段心跳日志（队列剩余 / 速率表 / worker 状态表），以及 `main()` 收尾时 `FINAL METRICS SUMMARY` 里 `finished_on_attempt_N` 直方图如何评估 u2-l6 重试策略的有效性。
4. 理解 `print_stats`（`--stats`）的产出外推算法——如何用已完成 work item 的落盘产出，按比例线性外推全量 token 数，以及为什么队列洗牌（u3-l1）让这个外推近似无偏。

## 2. 前置知识

### 2.1 批处理为什么需要「心跳」

olmOCR 的一次完整运行可能持续数小时、处理几十万页。如果没有任何监控，你只能在结束后才知道「刚才到底跑得多快」「某个 worker 是不是卡死了」「有多少页退化成了 pdftotext 兜底」。运行时可观测性要回答三类问题：

- **吞吐**（throughput）：现在每秒处理多少页 / 多少 token？是变快了还是变慢了？
- **健康**（health）：20 个 worker 是不是都在干活？队列还剩多少？
- **质量**（quality）：重试救回了多少页？兜底（fallback）比例是多少？

olmOCR 用三个组件回答它们：`MetricsKeeper`（吞吐与质量计数）、`WorkerTracker`（健康状态表）、`metrics_reporter`（把前两者每 10 秒打进日志）。这三者就是本讲主角。

### 2.2 速率与滑动窗口

速率的定义是「计数 ÷ 时长」。对一个还在运行的任务，有两种视角：

- **平均速率**（Lifetime）：从启动到现在累计的总量除以总耗时。它反映长期趋势，但对「刚刚发生了什么」非常迟钝——哪怕流水线已经卡死 4 分钟，平均值也只是缓慢下降。
- **瞬时速率**：只统计最近一小段时间。窗口取得越短越灵敏，但抖动越大。

**滑动窗口**（sliding window）是两者的折中：只保留最近 \( W \) 秒内的数据，速率定义为

\[ r_{\text{win}} = \frac{\text{窗口内累计值}}{W} \]

olmOCR 取 \( W = 300 \) 秒（5 分钟）：既足够长到平滑单页耗时（一页可能要几秒）的抖动，又足够短到能在几分钟内反映「服务器变慢了」这类故障。

### 2.3 defaultdict 与 deque

`metrics.py` 只用标准库，其中两个容器是理解源码的钥匙：

- `collections.defaultdict(int)`：访问不存在的键时自动返回 `0`，省去「先判断键在不在」的样板代码。`MetricsKeeper` 用它存「指标名 → 累计值」。
- `collections.deque`：双端队列，`append`（右端进）与 `popleft`（左端出）都是 O(1)。滑动窗口的经典实现就是「新数据从右进、过期数据从左出」。
- 嵌套写法 `defaultdict(lambda: defaultdict(int))`：外层键不存在时自动创建一个内层 defaultdict——`WorkerTracker` 用它存「worker_id → {状态: 计数}」。

### 2.4 asyncio 里的「原子性」与锁

在 u2-l1 中我们说过：事件循环是**单线程**的，协程只在 `await` 处让出控制权。由此得到一个重要推论：

> 一段不含 `await` 的同步代码，在事件循环里天然是原子的——它执行期间不可能被其他协程插队。

`MetricsKeeper.add_metrics` 的整个函数体没有任何 `await`，所以多协程并发调用它不会产生竞态，也不需要锁。而 `WorkerTracker` 的每个方法都拿了 `asyncio.Lock`——严格说临界区内同样没有 `await`，锁属于**防御性设计**：明确表达「这里需要互斥」，也为将来有人在临界区里加 `await` 留了保险。

### 2.5 模块级单例

`metrics` 与 `tracker` 在 `pipeline.py` 模块顶层创建一次，进程内所有协程共享同一份。这与 u3-l3 的 `vllm_queued_requests` 是同一种模式：**跨协程共享的可变状态放在模块级全局量里**。代价是这两个类必须自己处理好并发（见 2.4）。

### 2.6 与前面讲义的衔接

- **u2-l1**：main() 事件循环上的四类协程（worker、vLLM 看护、报表、main）——本讲的 `metrics_reporter` 正是其中的「报表」协程，最后被 `cancel()` 收场。
- **u2-l6**：`process_page` 的三条出路（首试成功 / 旋转串行重试 / 非旋转重试）与 `make_fallback_result` 兜底——本讲会逐条找出这些路径埋下的指标点，`finished_on_attempt_N` 就是它们的账本。
- **u2-l8**：Dolma 文档的 `metadata`（`total-input-tokens`、`total-output-tokens`、`Source-File` 等）与 `attributes.primary_language`——`print_stats` 消费的正是这些落盘字段。
- **u3-l1**：`WorkQueue.initialize_queue` 会**随机洗牌**剩余项、`size` 属性读的是内存中 `asyncio.Queue` 的大小——前者是本讲外推算法无偏性的来源，后者是心跳日志第一行的数据源。

## 3. 本讲源码地图

| 文件 | 角色 | 本讲关注点 |
|---|---|---|
| `olmocr/metrics.py` | 两个监控类的全部实现，只 import 标准库（`asyncio` / `time` / `collections` / `typing`），轻量安装即可实验 | `MetricsKeeper`（L7-101）、`WorkerTracker`（L104-175）、休眠工具 `cpu_vs_wall`（L178-200） |
| `olmocr/pipeline.py` | 指标的使用方：全局单例（L78-79）、埋点（L195-198、L303-373、L796-800）、心跳协程（L983-989）、收尾汇报（L1475-1523）、`print_stats`（L1105-1196） | 4.1–4.4 全部模块 |
| `olmocr/work_queue.py` | 心跳日志第一行 `Queue remaining` 依赖的 `size` 属性 | [L232-L235](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/work_queue.py#L232-L235) |

一张鸟瞰图：**数据从埋点流向日志**。

```
try_single_page ──┐
process_page ─────┤ add_metrics(**{...})      metrics(MetricsKeeper) ──┐
worker ───────────┘                           tracker(WorkerTracker) ──┤──> metrics_reporter（每 10 秒）
                                                                       │       打三段心跳日志
process_page ─────── track_work(...) ──────────────────────────────────┘
                                                ↓  运行结束
main() 收尾：get_metrics_summary() → FINAL METRICS SUMMARY + attempt 直方图
                                                ↓  事后统计（不跑推理）
print_stats(--stats)：读 S3 上的 results/*.jsonl + 索引 → 外推全量产出
```

## 4. 核心概念与源码讲解

### 4.1 MetricsKeeper：累计指标 + 5 分钟滑动窗口

#### 4.1.1 概念说明

`MetricsKeeper` 是一个通用的进程内计数器集合：调用方用任意关键字调用 `add_metrics(**kwargs)`，它同时维护两套视图——

- **累计视图** `total_metrics`：从创建以来的总计数。回答「到现在一共处理了多少」。
- **窗口视图** `window_sum`：最近 `window` 秒内的计数。回答「刚才这 5 分钟处理了多少」。

它解决的问题是：跑几小时的任务需要随时回答两个不同时间尺度的问题，而最朴素的实现（每次打印时遍历全部历史记录重算）在大规模下代价太高。olmOCR 的做法是**增量维护**：每来一条新数据，同时更新两套视图，摊还代价 O(该条数据的键数)。

pipeline 里只有一个实例，窗口取 5 分钟：`metrics = MetricsKeeper(window=60 * 5)`（[olmocr/pipeline.py:78](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L78)）。

#### 4.1.2 核心流程

`add_metrics(**kwargs)` 每次执行五步：

1. 记下当前时间戳 `current_time`。
2. 把每个指标累加进 `total_metrics`（累计视图）。
3. 把 `(current_time, kwargs)` 整条追加进 `window_metrics` 这个 deque——**历史原文永不修改**。
4. 把每个指标同步累加进 `window_sum`（窗口视图）。
5. **驱逐**：从 deque 左端弹出所有时间戳满足 \( t < t_{\text{now}} - W \) 的旧条目，并逐键从 `window_sum` 里扣回它们的值。

打印时两列速率的公式：

\[ r_{\text{life}}(k) = \frac{T_k}{\Delta t}, \qquad r_{\text{win}}(k) = \frac{S_k}{\min(W, \Delta t)} \]

其中 \( T_k \) 是累计值，\( S_k \) 是窗口和，\( \Delta t \) 是从创建到现在的耗时。分母取 `min` 是个关键细节：任务刚启动的前 \( W \) 秒内，窗口还没填满，用整个 \( W \) 做分母会**低估**速率（比如只跑了 5 秒就除以 300），所以用实际耗时代替。

**摊还分析**：每条记录一生只进一次 deque、最多出一次；`window_sum` 在进出两侧做对称的加/减，而不是每次打印时重新扫描整个 deque。n 次 `add_metrics` 的总清理代价是 O(n)，摊还到每次是 O(1)。

**惰性驱逐**：驱逐只发生在 `add_metrics` 里，`__str__` 打印时**不清理**。如果任务中途闲置了 10 分钟再打印（中间没有任何 add），窗口里滞留的还是旧数据——这一点在 4.1.4 的实践里会亲眼看到。

#### 4.1.3 源码精读

**构造函数**：两个 defaultdict 一个 deque，`start_time` 是 Lifetime 列的分母基准——见 [olmocr/metrics.py:7-19](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/metrics.py#L7-L19)。

**add_metrics 与驱逐循环**：先双写（累计 + 窗口），再从左端清理过期条目并扣回窗口和：

```python
# [olmocr/metrics.py:28-46] 每次上报：双写累计与窗口，再从左端驱逐过期记录
current_time = time.time()
for key, value in kwargs.items():
    self.total_metrics[key] += value        # 累计视图
self.window_metrics.append((current_time, kwargs))   # 历史原文进 deque
for key, value in kwargs.items():
    self.window_sum[key] += value           # 窗口视图
# Remove metrics that are outside the time window
while self.window_metrics and self.window_metrics[0][0] < current_time - self.window:
    old_time, old_metrics = self.window_metrics.popleft()
    for key, value in old_metrics.items():
        self.window_sum[key] -= value       # 出窗时对称扣回
        if self.window_sum[key] <= 0:
            del self.window_sum[key]        # 归零即删，防止负计数
```

完整实现见 [olmocr/metrics.py:21-46](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/metrics.py#L21-L46)。注意整个函数没有 `await`，在事件循环里天然原子（见 2.4）。

**打印函数 `__str__`**：行集合由**累计表**的键决定（这样即使某指标的窗口和已归零，行也在），窗口值用 `.get(key, 0)` 兜底；分母取 `min(window, elapsed)`——见 [olmocr/metrics.py:48-73](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/metrics.py#L48-L73)。两个真实的源码细节：

- 表头第一列宽 30、数据行第一列宽 20（[L60](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/metrics.py#L60) 与 [L70](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/metrics.py#L70) 的格式宽度不一致），所以实际打印出来数字列与表头是**错开的**——不是你终端的毛病。
- 表头写死了「tokens/sec」，但 pipeline 实际往里塞的还有 `completed_pages` 这类非 token 指标——这个类最初为 token 统计而写，后来被当通用计数器复用了。

**两个读取接口**：`get_total_metrics()` 返回累计表的拷贝（[olmocr/metrics.py:75-82](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/metrics.py#L75-L82)）；`get_metrics_summary()` 把累计值除以总耗时得到**全程平均速率**，打包成 `{elapsed_time_seconds, total_metrics, rates}` 字典（[olmocr/metrics.py:84-101](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/metrics.py#L84-L101)）——它是 4.3 收尾汇报的数据源。

**pipeline 侧的埋点**（谁在往里写数据）：

- **每次推理的 token 消耗**：`try_single_page` 里只要服务器返回 200 就记 `server_input_tokens` / `server_output_tokens`——注意这发生在 `is_valid` 判定**之前**，所以无效输出、旋转错误输出的 token 也都计入——见 [olmocr/pipeline.py:195-198](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L195-L198)。
- **每页的完成路径**：`process_page` 在每条成功路径记 `completed_pages=1` 加 `finished_on_attempt_N`（首试记 attempt_0，重试成功记 attempt_N），兜底路径记 `failed_pages=1`——见 [olmocr/pipeline.py:302-305](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L302-L305)、[L339-L341](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L339-L341)、[L330-L332](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L330-L332)。
- **落盘成功的 token**：`worker()` 在整组 Dolma 文档写完盘后记 `finished_input_tokens` / `finished_output_tokens`——只有真正进入最终产出的 token 才计入，见 [olmocr/pipeline.py:796-800](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L796-L800)。

由此得到一个只有读了源码才能发现的诊断技巧：`server_*` 与 `finished_*` 两组同名列的比值就是**有效利用率**——重试、无效输出、fallback 造成的浪费越多，两者差距越大。

#### 4.1.4 代码实践

**实践目标**：亲手操作 `MetricsKeeper`，理解滑动窗口与惰性驱逐；验证「负载恒定且运行短于窗口时，两列速率相等」这一反直觉现象。

**操作步骤**：写脚本 `practice_metrics.py`（轻量安装即可运行，`olmocr.metrics` 只依赖标准库）：

```python
# 示例代码：practice_metrics.py
import time
from olmocr.metrics import MetricsKeeper

metrics = MetricsKeeper(window=60)   # 本实验用 60 秒窗口（pipeline 实际用 300）

for i in range(100):
    metrics.add_metrics(pages=1)      # 模拟每完成一页上报一次
    time.sleep(0.05)

print(str(metrics))
print("累计值:", metrics.get_total_metrics())
```

**需要观察的现象**：

1. 运行总耗时约 5.0～5.5 秒（100 次 sleep 0.05 加循环开销，具体数值待本地验证）。
2. Lifetime 列 ≈ 100 ÷ 5.x ≈ **18～20 页/秒**；Recently 列与之**几乎完全相同**。
3. 数字列与表头是错位的（见 4.1.3 的列宽细节），属正常现象。

**预期结果与解释**：两列相等不是巧合，而是三个条件叠加的必然——(a) 整个运行比窗口短，没有任何条目被驱逐，窗口和＝累计值；(b) `min(window, elapsed)` 让 Recently 的分母恰好等于实际耗时；(c) 负载速率恒定。**要看到两列分叉，必须打破其中至少一个条件**。接着追加这段「突发 + 闲置」实验：

```python
# 示例代码：接在上一段之后——演示惰性驱逐
metrics2 = MetricsKeeper(window=2)     # 把窗口缩小到 2 秒
for i in range(50):
    metrics2.add_metrics(pages=1)      # 突发 50 页，几乎不耗时间
time.sleep(3)                          # 闲置 3 秒 > 窗口 2 秒
print("=== 闲置后、尚未触发驱逐 ===")
print(str(metrics2))                   # Recently 仍虚高！
metrics2.add_metrics(pages=1)          # 这次 add 才触发驱逐
print("=== 再 add 一次之后 ===")
print(str(metrics2))
```

预测：第一次打印时 Recently ≈ 50/2 = 25「页/秒」而 Lifetime ≈ 50/3 ≈ 17——**Recently 反而虚高**，因为打印不清理、3 秒前的旧条目还滞留在窗口里；再 `add_metrics` 一次后旧条目全部出窗，Recently 骤降到 ≈ 0.5，而 Lifetime 几乎不变。这正是 4.1.2 说的惰性驱逐（精确数值待本地验证）。

#### 4.1.5 小练习与答案

1. **为什么驱逐逻辑放在 `add_metrics` 里而不是 `__str__` 里？**
   答：`__str__` 是只读操作，打印不应有副作用；而 `add_metrics` 本来就要写状态，顺手清理的摊还代价又是 O(1)。副作用是窗口里可能滞留过期数据（刚做过实验），但代价只是「Recently 短暂虚高」，不影响正确性累计值。
2. **`del self.window_sum[key]` 会不会让后续打印报 KeyError？**
   答：不会。打印时用 `self.window_sum.get(key, 0)`（[olmocr/metrics.py:67](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/metrics.py#L67)）兜底为 0，且行集合由 `total_metrics` 的键决定，键删除只影响窗口列的显示值。
3. **表头写着「tokens/sec」，但实践中你看到的是 pages/sec。这说明什么设计取舍？**
   答：类是按「任意命名指标」的通用计数器设计的（`**kwargs` 接口），表头文案是早期 token 统计用途的遗留；正确做法是像 pipeline 一样把它当通用速率表用，不必为每种指标新写一个类。

### 4.2 WorkerTracker：每个 worker 的当前工作状态表

#### 4.2.1 概念说明

`WorkerTracker` 回答健康问题：**每个 worker 此刻在干什么？** 数据结构极其简单——「worker_id → {状态名: 计数}」的嵌套 defaultdict 加一把 `asyncio.Lock`（[olmocr/metrics.py:104-112](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/metrics.py#L104-L112)）。

它需要存在的原因：一个 work item 是几百页的一组 PDF（u3-l1），`--workers` 默认 20 个协程各领一个，一跑就是几十分钟。心跳日志里的状态表能一眼看出「worker 7 的 started 一直是 300、finished 一直是 0——它卡住了」这类问题。

一个源码里明说的细节：`track_work(worker_id, work_item_id, state)` 的 `work_item_id` 参数**没有被使用**（docstring 注明 "unused in this implementation"）——计数按 worker 汇总，不按页面。也就是说它不是「哪个页面在哪」的精确账本，而是每个 worker 的**粗粒度进度仪表**。

#### 4.2.2 核心流程

三个状态的计数点全部埋在 `process_page` 及其调用方 `worker` 里：

```
worker() 领到新 work item
  └─ tracker.clear_work(worker_id)        ← 每个新 work item 先清零（pipeline.py:708）
       └─ 对组内每页并发调 process_page
            ├─ 进入时:           track_work(..., "started")   ← pipeline.py:293
            ├─ 任一成功路径:     track_work(..., "finished") ← pipeline.py:304/316/325/340/359/368
            └─ 两条兜底路径:     track_work(..., "errored")   ← pipeline.py:331/374
```

关键语义：

- **clear_work 时机**：`worker()` 每从队列领到一个新 work item，第一件事就是清零自己的状态（[olmocr/pipeline.py:708](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L708)）。所以表格永远反映「**当前这个 work item**」的进度，不是进程生命周期的累计。
- **在途页数**：每页恰好记一次 `started`、终态记一次 `finished` 或 `errored`，所以任一时刻 `started − finished − errored` 就是该 worker 当前在途（in-flight）的页数。
- **表格生成**：`get_status_table()` 先收集所有 worker 出现过的状态集合、排序作为列，再按最长单元格对齐每列宽度，拼出 ASCII 表。

#### 4.2.3 源码精读

**上报与清零**：两个写方法都在锁内操作嵌套 defaultdict——见 [olmocr/metrics.py:114-128](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/metrics.py#L114-L128)：

```python
# [olmocr/metrics.py:114-116 / 118-128] clear_work 清零；track_work 对状态 +1
async def clear_work(self, worker_id: int):
    async with self.lock:
        self.worker_status[worker_id].clear()

async def track_work(self, worker_id: int, work_item_id: str, state: str):
    # work_item_id 参数实际未被使用（见 docstring）
    async with self.lock:
        self.worker_status[worker_id][state] += 1
```

**表格拼装**：状态列取并集排序、宽度对齐、拼 header/分隔线/行——完整实现见 [olmocr/metrics.py:130-168](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/metrics.py#L130-L168)。

**为什么 `__str__` 直接抛异常**：生成表格要拿锁，是**异步**操作；而 Python 的 `__str__` 必须是同步的。于是类干脆把 `__str__` 实现成抛 `NotImplementedError` 并在消息里指路——见 [olmocr/metrics.py:170-175](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/metrics.py#L170-L175)。这是「异步资源无法走同步协议」的一个小巧示例。

**pipeline 埋点对照**（真实调用位置）：

- 进入 `process_page` 先记 started：[olmocr/pipeline.py:293](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L293)。
- 首试成功（u2-l6 的 attempt_0 路径）记 finished：[L302-L305](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L302-L305)。
- 旋转串行重试成功、重试耗尽但有有效结果、并行重试成功——三条成功路径同样记 finished：[L314-L317](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L314-L317)、[L323-L326](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L323-L326)、[L352-L360](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L352-L360)。
- 两条兜底路径（旋转重试耗尽、普通重试耗尽，都会走 `make_fallback_result`）记 errored：[L329-L332](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L329-L332)、[L371-L375](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L371-L375)。

把 4.1 的指标埋点与这里的状态埋点并排看，会发现它们成对出现在**完全相同的行**上（如 L303 的 `add_metrics` 与 L304 的 `track_work`）：指标表回答「多少与多快」，状态表回答「谁在哪」。

#### 4.2.4 代码实践

**实践目标**：在不跑任何推理的前提下，模拟 3 个 worker 的状态流转，亲眼看到状态表格式与「clear_work 归零」语义。

**操作步骤**：

```python
# 示例代码：practice_tracker.py
import asyncio
from olmocr.metrics import WorkerTracker

async def main():
    tracker = WorkerTracker()

    # worker 0 领到新 work item：先清零，再处理两页（一页完成、一页在途）
    await tracker.clear_work(0)
    await tracker.track_work(0, "a.pdf-1", "started")
    await tracker.track_work(0, "a.pdf-2", "started")
    await tracker.track_work(0, "a.pdf-1", "finished")

    await tracker.track_work(1, "b.pdf-1", "started")   # worker 1 一页在途
    await tracker.track_work(2, "c.pdf-1", "started")   # worker 2 一页兜底
    await tracker.track_work(2, "c.pdf-1", "errored")

    print(await tracker.get_status_table())

    try:
        str(tracker)                                    # __str__ 会抛异常
    except NotImplementedError as e:
        print("caught:", e)

asyncio.run(main())
```

**需要观察的现象与预期结果**（状态列按字母序排列）：

```
Worker ID | errored | finished | started
----------+---------+----------+---------
0         | 0       | 1        | 2
1         | 0       | 0        | 1
2         | 1       | 0        | 1
```

worker 0 行：started=2、finished=1——按 4.2.2 的公式，在途页数为 2−1−0=1；`str(tracker)` 抛出 `NotImplementedError` 并提示改用 `await get_status_table()`。以上为源码逻辑推导，具体渲染待本地验证。

#### 4.2.5 小练习与答案

1. **既然事件循环单线程、临界区内又没有 `await`，`asyncio.Lock` 是不是多余的？**
   答：就当前实现而言是多余的——没有 `await` 的临界段天然原子。但锁把「这里需要互斥」的意图写进了类型签名，也为将来有人在临界区内加 `await` 留了保险，属于防御性设计。
2. **心跳日志里 worker 3 显示 started=420、finished=0 持续了 20 分钟，最可能发生了什么？**
   答：该 worker 的当前 work item 已为 420 页记了 started 却无一完成。结合 u2-l6/u2-l7：可能是推理请求全部超时走指数退避（最长累计约 2.84 小时）、或 vLLM 服务器崩溃重启中。这是「卡死」的典型指纹。
3. **如果想让表格精确到「哪个页面卡住了」，需要改什么？**
   答：把 `track_work` 里未使用的 `work_item_id` 真正用起来——把内层 dict 从「状态→计数」改成「页面→状态」。当前实现刻意保持了粗粒度（每行一个 worker），因为页级明细会随页数增长、表格失去可读性。

### 4.3 metrics_reporter：每 10 秒的心跳与 main() 的收尾汇报

#### 4.3.1 概念说明

`metrics_reporter` 是 u2-l1 里四类长驻协程中的「报表」协程：一个**无限循环**，每 10 秒把三段信息打进日志，直到被 `cancel()`。它是纯消费者——只读 `metrics` / `tracker` / 队列大小，从不写。

三段心跳回答三个问题：

| 心跳段 | 数据源 | 回答的问题 |
|---|---|---|
| `Queue remaining` | `work_queue.size`（内存中 `asyncio.Queue` 的 qsize） | 总体还剩多少活？在收敛吗？ |
| `str(metrics)` | `MetricsKeeper.__str__` | 每个指标的平均速率与近 5 分钟速率 |
| tracker 状态表 | `await tracker.get_status_table()` | 每个 worker 干到哪了？有没有卡死？ |

运行结束后，`main()` 还有一场「收尾汇报」：把 `get_metrics_summary()` 的累计值落成 `FINAL METRICS SUMMARY` 日志块，其中最重要的是 `finished_on_attempt_N` 直方图——它是评估 u2-l6 重试策略有效性的**直接证据**。

#### 4.3.2 核心流程

**心跳循环**：无限循环 → 打三段 → `sleep(10)`。作为 `asyncio.create_task` 启动，运行期与 worker 协程并发；所有 worker 退出后（`gather` 返回）被 `cancel()`，再 `gather(..., return_exceptions=True)` 等它收尾——`CancelledError` 被 `return_exceptions=True` 吞掉，不会让 main 崩溃。

**收尾汇报的拼装顺序**（对照 main() 末尾）：

1. `get_metrics_summary()` 取 `{elapsed_time_seconds, total_metrics, rates}`。
2. 打总耗时、四组 token（`server_*` 与 `finished_*` 两两对照即 4.1.3 说的利用率）。
3. 打 `completed_pages` / `failed_pages` 与**页面失败率** \( \frac{F}{\max(C+F,1)} \times 100\% \)。
4. 打 **attempt 直方图**：对 \( i \in [0, N) \)（\( N \) = `--max_page_retries`，默认 8）逐行输出 `finished_on_attempt_i` 的计数、占比与累计占比。
5. 打四条 `*_per_sec` 全程平均速率。

**怎么用直方图评估重试策略**（本讲实践任务的第二问）：

- `attempt_0` 的占比＝**首试成功率**。它高（如 99%）说明模型与提示词质量好，重试机制只是保险；它低则意味着系统性问题（提示词、服务器负载、页面渲染质量），因为 u2-l6 的温度阶梯只在「偶发退化」时有效。
- 高 attempt 桶（attempt_2 及以上）与 `failed_pages` 的占比＝**重试救不回来**的比例。attempt_1 的小占比是正常的（偶发采样问题），attempt_5、attempt_6 出现明显计数则值得警惕。
- `finished_on_parallel_retry` 只在 vLLM 队列清空时才会出现（u2-l6 的并行重试路径），它通常意味着**运行已近尾声**、服务器开始空闲——这是从指标反推运行阶段的小技巧。

**一个必须读源码才知道的细节**：直方图只统计 `finished_on_attempt_0..N-1`。`finished_on_attempt_N`（重试耗尽但仍有有效输出的桶，[olmocr/pipeline.py:324](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L324)、[L367](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L367)）与 `finished_on_parallel_retry`（[L358](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L358)）这两个桶**不会出现在直方图里**——它们只安静地躺在 `total_metrics` 中，要用 `get_total_metrics()` 才能读到。解读直方图时别把「各项占比加和为 100%」当成全页数。

#### 4.3.3 源码精读

**心跳协程本体**——三段日志加 10 秒睡眠，共 7 行：

```python
# [olmocr/pipeline.py:983-989] 每 10 秒一次的三段心跳
async def metrics_reporter(work_queue):
    while True:
        logger.info(f"Queue remaining: {work_queue.size}")
        logger.info("\n" + str(metrics))
        logger.info("\n" + str(await tracker.get_status_table()))
        await asyncio.sleep(10)
```

`work_queue.size` 是 `WorkQueue` 的属性，直接读内存队列的 qsize——见 [olmocr/work_queue.py:232-235](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/work_queue.py#L232-L235)。注意它的语义：`get_work` 用 `get_nowait` 领走任务（[olmocr/work_queue.py:181-185](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/work_queue.py#L181-L185)），所以 `size` 是「**还没被任何 worker 领走的项数**」——正在处理中的项不计入。

**生命周期三站**：worker 全部启动后被创建——[olmocr/pipeline.py:1453](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L1453)；所有 worker `gather` 完成后连 vLLM 一起被 cancel——[olmocr/pipeline.py:1462-1473](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L1462-L1473)。

**收尾汇报**：数据全部来自 `get_metrics_summary()`——见 [olmocr/pipeline.py:1475-1496](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L1475-L1496)（token 四联与页面失败率）。attempt 直方图的循环：

```python
# [olmocr/pipeline.py:1501-1510] 直方图只覆盖 attempt 0..N-1
total_finished = sum(total_metrics.get(f"finished_on_attempt_{i}", 0) for i in range(args.max_page_retries))
cumulative = 0
for i in range(args.max_page_retries):
    if f"finished_on_attempt_{i}" in total_metrics:
        count = total_metrics[f"finished_on_attempt_{i}"]
        cumulative += count
        percentage = (count / total_finished * 100) if total_finished > 0 else 0
        logger.info(f"  Attempt {i}: {count:,} pages ({percentage:.1f}%) - Cumulative: ...")
```

四条平均速率的打印见 [olmocr/pipeline.py:1512-1520](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L1512-L1520)。`--max_page_retries` 的默认值 8 定义在 [olmocr/pipeline.py:1221](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L1221)。

#### 4.3.4 代码实践

**实践目标**：无 GPU 复现「心跳协程 + cancel 收场」的节奏，并练习解读 attempt 直方图。

**操作步骤**：跑一个缩小版（心跳间隔 10 秒 → 1 秒，每项页数缩小为 5）：

```python
# 示例代码：practice_heartbeat.py
import asyncio
from olmocr.metrics import MetricsKeeper, WorkerTracker

metrics = MetricsKeeper(window=60 * 5)
tracker = WorkerTracker()

async def fake_worker(worker_id, queue):
    while True:
        try:
            item = queue.get_nowait()              # 对照 WorkQueue.get_work 的 get_nowait
        except asyncio.QueueEmpty:
            break                                  # 对照 worker() 的 "empty queue" 退出
        await tracker.clear_work(worker_id)        # 对照 pipeline.py:708
        for p in range(5):                         # 一个 work item 假装 5 页
            await tracker.track_work(worker_id, f"{item}-pg{p}", "started")
            await asyncio.sleep(0.3)               # 模拟一次推理
            metrics.add_metrics(**{"completed_pages": 1, "finished_on_attempt_0": 1})
            await tracker.track_work(worker_id, f"{item}-pg{p}", "finished")

async def heartbeat(queue):
    while True:                                    # 对照 pipeline.py:983-989，10 秒 → 1 秒
        print(f"Queue remaining: {queue.qsize()}")
        print("\n" + str(metrics))
        print("\n" + str(await tracker.get_status_table()))
        await asyncio.sleep(1)

async def main():
    queue = asyncio.Queue()
    for i in range(3):
        await queue.put(f"item{i}")
    hb = asyncio.create_task(heartbeat(queue))                       # 对照 pipeline.py:1453
    workers = [asyncio.create_task(fake_worker(i, queue)) for i in range(2)]
    await asyncio.gather(*workers)                                  # 对照 pipeline.py:1462
    hb.cancel()                                                      # 对照 pipeline.py:1467
    await asyncio.gather(hb, return_exceptions=True)               # 对照 pipeline.py:1473

asyncio.run(main())
```

**需要观察的现象**：心跳大约打印 2～3 次；每次 `Queue remaining` 递减；tracker 表里 `started − finished` 恒等于该 worker 的在途页数（0 或 1）；程序退出时没有 `CancelledError` 崩溃（被 `return_exceptions=True` 吞掉）。（具体输出待本地验证。）

**第二部分（分析题）——解读直方图**。下面是一次真实运行可能出现的收尾日志**片段（示例数据，仅供练习）**：

```text
Completed pages: 250,000
Failed pages: 1,200
Page Failure rate: 0.48%
Pages finished by attempt number:
  Attempt 0: 243,000 pages (97.3%)
  Attempt 1: 4,600 pages (1.8%)
  Attempt 2: 900 pages (0.4%)
  Attempt 3: 300 pages (0.1%)
```

问：这些数字如何反映 u2-l6 重试策略的有效性？参考答案：(1) 首试成功率 97.3%，温度阶梯只需救回 2.7% 的页面，说明模型+提示词组合是健康的；(2) 重试桶占比沿 attempt 递减（1.8% → 0.4% → 0.1%），说明升温确实在「越来越难救」的页面上持续起效；(3) 最终失败率 0.48% 落在 `--max_page_error_rate` 默认阈值 0.4%（1/250）附近的量级——意味着约有千分之几的页走了 pdftotext 兜底，其中部分文档可能因整篇错误率超标被丢弃（u2-l8 的整篇裁决）；(4) 若还想知道有多少页是「队列清空时的并行重试」救回的，直方图里看不到——得另外读 `finished_on_parallel_retry`（见 4.3.2 的细节）。

#### 4.3.5 小练习与答案

1. **`metrics_task.cancel()` 会不会丢失指标？**
   答：不会。指标存在模块级全局单例 `metrics` / `tracker` 里，cancel 只是停掉「打印循环」这个消费者；收尾汇报随后直接读单例，一个计数都不丢。
2. **心跳第一行 `Queue remaining: 300`，但你知道还有 320 个 work item 没完成。差的 20 个去哪了？**
   答：它们已被某些 worker `get_nowait` 领走、正在处理中——`size` 只数「还没被领走的项」（见 4.3.3）。20 个在途项 ≈ 在跑的 worker 数（默认 `--workers` 20），一切正常。
3. **收尾日志里 `Server Output tokens` 与 `Finished Output tokens` 相差 15%，差额是什么？**
   答：所有 200 响应的 token 都计入 `server_*`（含无效输出与旋转错误输出的重试），只有进入最终落盘产出的才计入 `finished_*`（见 4.1.3 埋点位置）。差额就是重试与无效输出的浪费。

### 4.4 print_stats：对 S3 产出的全局统计与线性外推

#### 4.4.1 概念说明

前三节看的是「**进行时**」——进程内的实时计数。`print_stats` 看的是「**完成时**」：不启动任何推理，只对一个已有的 S3 workspace 做**事后统计**。两者的数据源完全不同：

| | 心跳 / 收尾汇报 | print_stats |
|---|---|---|
| 数据位置 | 进程内存 | S3 上的落盘产物 |
| 数据形态 | `add_metrics` 埋点的计数 | `results/*.jsonl`（Dolma 文档）+ `work_index_list.csv.zstd` |
| 运行前提 | 正在跑的任务 | 只要 workspace 存在，随时可跑 |

`--stats` 在 u1-l3 里出现过：它在 GPU 检查**之前**短路返回（[olmocr/pipeline.py:1414-1416](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L1414-L1416)），所以轻量环境也能跑。但有一个硬约束：函数第一行就 `assert args.workspace.startswith("s3://")`——因为它用 `expand_s3_glob` / `download_zstd_csv` / `get_s3_bytes` 走对象存储接口（u4-l3 的工具函数），本地 workspace 会直接断言失败。

它的招牌能力是**外推**：任务只跑完 3%，就能估出全部跑完后大约产出多少 token。这在「要不要为这次数据清洗申请预算/排期」的决策里非常实用。

#### 4.4.2 核心流程

`print_stats` 五步走：

1. **展开产出清单**：`expand_s3_glob` 列出 `workspace/results/*.jsonl`，得到 `done_work_items`——完成与否按「**产出文件存在**」判定，而不是查 done flag。
2. **重建索引字典**：下载 `work_index_list.csv.zstd`（u4-l3 的双层格式），逐行 CSV 解码成 `{组哈希: [路径, ...]}`——`total_items` 是索引里的全部 work item 数。
3. **并发聚合**：`ThreadPoolExecutor` 并行处理每个 output 文件（`tqdm` 显示进度），从每篇 Dolma 文档的 `metadata` / `attributes` 里累加九项统计；单文件损坏则记 warning、按零值跳过（best-effort）。
4. **算差集**：已完成项覆盖的原始路径中，没在任何产出里出现的就是「skipped」文档。
5. **打印与外推**：完成率、平均值、长文档统计，以及本讲的主角——线性外推。

外推公式（\( c \) 为已完成项数，代码里取 `max(1, c)` 防除零）：

\[ \hat{O} = \frac{O_{\text{done}}}{c} \times N_{\text{total}} \]

直觉：**每个已完成 work item 是全体的一个样本**，样本的平均产出乘以总体规模就是总体估计。这个估计近似无偏的前提是「先完成的项是随机样本」——而 u3-l1 里 `initialize_queue` 恰好对剩余项做了**随机洗牌**（[olmocr/work_queue.py:163-169](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/work_queue.py#L163-L169)），所以「先跑完的 c 个」在期望意义上与全体同分布。误差来源也要心里有数：work item 的页数不均、token 分布重尾（长文档），\( c \) 越小方差越大——完成 3% 时外推只能看数量级，完成 50% 后就相当准了。

#### 4.4.3 源码精读

**骨架与断言**——完成判定与索引重建：

```python
# [olmocr/pipeline.py:1105-1113] 完成数 = 产出文件数；总数 = 索引行数
def print_stats(args, root_work_queue):
    LONG_CONTEXT_THRESHOLD = 32768
    assert args.workspace.startswith("s3://"), "Printing stats functionality only works with s3 workspaces for now."

    done_work_items = expand_s3_glob(workspace_s3, os.path.join(args.workspace, "results", "*.jsonl"))
    work_queue_lines = download_zstd_csv(workspace_s3, os.path.join(args.workspace, "work_index_list.csv.zstd"))
    work_queue = {parts[0]: parts[1:] for line in work_queue_lines ...}

    total_items, completed_items = len(work_queue), len(done_work_items)
```

注意 `root_work_queue` 参数其实只被借用了静态方法 `_decode_csv_row`（CSV 反转义，u3-l1 讲过），统计数据全部从 S3 现读——所以**不传 `--pdfs` 也能统计**已有 workspace。

**单文件聚合**：九项统计全部来自 u2-l8 定义的 Dolma 字段；长文档阈值 32768 token；英文文档按「超过一半页面的 `primary_language == "en"`」判定；异常按零值跳过——见 [olmocr/pipeline.py:1115-1153](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L1115-L1153)，其中判定片段：

```python
# [olmocr/pipeline.py:1141-1147] 长文档与英文文档的判定
if out_tokens > LONG_CONTEXT_THRESHOLD:
    stats["long_docs"] += 1
    stats["long_tokens"] += out_tokens
langs = attrs.get("primary_language", [])
if langs and sum(1 for ln in langs if ln == "en") > len(langs) / 2:
    stats["en_docs"] += 1
    stats["en_tokens"] += out_tokens
```

**汇总与外推打印**：`ThreadPoolExecutor` + `tqdm` 并发（[olmocr/pipeline.py:1155-1169](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L1155-L1169)），报告主体与两条外推（总 token 与英文 token）见 [olmocr/pipeline.py:1171-1196](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L1171-L1196)：

```python
# [olmocr/pipeline.py:1171 / 1185] 线性外推：样本均值 × 总体规模
d, p, o, c = totals["docs"], totals["pages"], totals["output_tokens"], max(1, completed_items)
...
Projected output tokens: {round(o / c * total_items):,}
...
Projected English-only output tokens: {round(totals['en_tokens'] / c * total_items):,}
```

`--stats` 参数定义在 [olmocr/pipeline.py:1227](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L1227)。

#### 4.4.4 代码实践（源码阅读 + 手算型）

**实践目标**：吃透外推公式与三个统计口径；因 `--stats` 需要 S3 workspace，真跑部分标注待本地验证，先做纸面推演。

**操作步骤一（手算）**：假设某 workspace 索引共 \( N = 10{,}000 \) 个 work item，已完成 \( c = 200 \) 个，聚合得到 `output_tokens = 1,234,567`、`en_tokens = 900,000`。按公式计算外推值。

**预期结果**：

\[ \hat{O} = \frac{1{,}234{,}567}{200} \times 10{,}000 = 61{,}728{,}350 \quad \text{个输出 token} \]

英文文档部分：\( 900{,}000 / 200 \times 10{,}000 = 45{,}000{,}000 \)。对照 `round(o / c * total_items)` 的代码形式核对一遍。

**操作步骤二（源码阅读三问）**，对照 [olmocr/pipeline.py:1105-1196](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L1105-L1196) 回答：

1. `Total documents skipped` 是怎么算出来的？（提示：[L1159-1163](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L1159-L1163) 用正则 `output_(\w+).jsonl` 把产出文件名映射回组哈希，取该项登记的原始路径；与实际产出中出现过的 `Source-File` 做差集。）
2. 一个 output JSONL 中途损坏会怎样？（提示：[L1149-1153](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L1149-L1153) 的 except 分支——warning + 全零 stats，不影响其余文件。）
3. 为什么完成判定用「产出文件存在」而不是 done flag？（见下方 4.4.5 第 1 题的答案。）

**操作步骤三（可选，需真实 S3 workspace，待本地验证）**：对一个跑过一部分的 workspace 执行 `olmocr s3://your-bucket/your-workspace --stats`（不传 `--pdfs`，数据从 S3 现读），把报告里的 `Projected output tokens` 与你手工按公式算的值对一遍。

#### 4.4.5 小练习与答案

1. **用「产出文件存在」而非 done flag 判定完成，有什么偏差？**
   答：worker 先上传 `results/output_{hash}.jsonl`、**之后**才 `mark_done` 写 done flag（[olmocr/pipeline.py:749-802](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L749-L802)）。崩溃发生在这个窗口里的项会被 `print_stats` 计为「已完成」。代价是统计口径略微偏松（对统计报表无关紧要）；换来的是一次 glob 就能列出全部产出，不必逐 hash 查询 done flag。
2. **外推的无偏性依赖队列的哪个性质？如果去掉会怎样？**
   答：依赖 `initialize_queue` 的随机洗牌（[olmocr/work_queue.py:163-169](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/work_queue.py#L163-L169)）——先完成的项近似全体的随机样本。若按固定顺序处理（比如索引顺序），而 PDF 恰好按来源排序（学术论文桶、扫描件桶……），先完成的就不再是随机样本，外推会系统性偏移。
3. **`en_docs` 的判定为什么用「>50% 的页面」而不是「任何一页是英文」？**
   答：Dolma 文档把 `primary_language` 作为逐页属性写进 `attributes`（u2-l8），一篇混排文档（正文英文、引文页德语）不该因为一两页被排除；过半数判定与人类对「这篇文档算什么语言」的直觉一致，也让 `en_tokens` 统计的口径稳定。

## 5. 综合实践

**任务：搭建一个无 GPU 的「迷你 olmocr 监控台」**，把本讲三个模块串成一条链：埋点 → 心跳 → 收尾汇报。这个实验纯 CPU、只依赖标准库加轻量安装的 `olmocr.metrics`，完整跑一遍大约十几秒。

设计要点：模拟 3 个 worker、6 个 work item（每个 10 页）；每页走一个简化版 `process_page`——成功率随 attempt 递减（模拟 u2-l6 温度阶梯救回越来越难救的页面），重试耗尽则记 `failed_pages` 并走 `errored` 状态；心跳每秒一跳；结束后仿照 main() 打印收尾汇报与 attempt 直方图。

```python
# 示例代码：monitor_lab.py —— 综合实践（简化了旋转/并行重试路径，只保留统计骨架）
import asyncio
import random

from olmocr.metrics import MetricsKeeper, WorkerTracker

MAX_RETRIES = 8                          # 对照 --max_page_retries 默认值（pipeline.py:1221）
metrics = MetricsKeeper(window=60 * 5)   # 对照 pipeline.py:78
tracker = WorkerTracker()                # 对照 pipeline.py:79

async def process_page(worker_id: int, page_id: str):
    """简化版 process_page：90% 首试成功，每次重试成功率递减 10%。"""
    await tracker.track_work(worker_id, page_id, "started")        # 对照 pipeline.py:293
    for attempt in range(MAX_RETRIES):
        await asyncio.sleep(random.uniform(0.05, 0.15))            # 模拟一次推理
        if random.random() < 0.90 - attempt * 0.1:                  # 越往后越难救
            metrics.add_metrics(**{"completed_pages": 1, f"finished_on_attempt_{attempt}": 1})
            await tracker.track_work(worker_id, page_id, "finished")
            return
    metrics.add_metrics(failed_pages=1)                             # 对照兜底埋点（pipeline.py:330/373）
    await tracker.track_work(worker_id, page_id, "errored")         # 对照 pipeline.py:331/374

async def worker(worker_id: int, queue: asyncio.Queue):
    while True:
        try:
            item = queue.get_nowait()
        except asyncio.QueueEmpty:
            break
        await tracker.clear_work(worker_id)                        # 对照 pipeline.py:708
        for p in range(10):
            await process_page(worker_id, f"{item}-pg{p}")

async def metrics_reporter(queue: asyncio.Queue):
    while True:                                                    # 对照 pipeline.py:983-989，10 秒 → 1 秒
        print(f"Queue remaining: {queue.qsize()}")
        print("\n" + str(metrics))
        print("\n" + str(await tracker.get_status_table()))
        await asyncio.sleep(1)

async def main():
    queue = asyncio.Queue()
    for i in range(6):
        await queue.put(f"item{i}")
    hb = asyncio.create_task(metrics_reporter(queue))              # 对照 pipeline.py:1453
    workers = [asyncio.create_task(worker(i, queue)) for i in range(3)]
    await asyncio.gather(*workers)                                 # 对照 pipeline.py:1462
    hb.cancel()                                                     # 对照 pipeline.py:1467

    # ===== 收尾汇报：对照 pipeline.py:1475-1523 =====
    tm = metrics.get_metrics_summary()["total_metrics"]
    completed, failed = tm.get("completed_pages", 0), tm.get("failed_pages", 0)
    print("=" * 60)
    print(f"Completed pages: {completed:,}  Failed pages: {failed:,}")
    print(f"Page Failure rate: {failed / max(completed + failed, 1) * 100:.2f}%")
    print("Pages finished by attempt number:")
    total_finished = sum(tm.get(f"finished_on_attempt_{i}", 0) for i in range(MAX_RETRIES))
    for i in range(MAX_RETRIES):
        if f"finished_on_attempt_{i}" in tm:
            cnt = tm[f"finished_on_attempt_{i}"]
            print(f"  Attempt {i}: {cnt:,} pages ({cnt / total_finished * 100:.1f}%)")

asyncio.run(main())
```

**观察与思考**（输出含随机性，具体数值待本地验证）：

1. 心跳里的 tracker 表：每个 worker 的 `started − finished − errored` 是否等于在途页数？`clear_work` 后下一项从零重新计数了吗？
2. 收尾直方图：`attempt_0` 是否占 90% 上下？把 `0.90 - attempt * 0.1` 改成 `0.50 - attempt * 0.05`（模拟一个病态的服务器），重跑后 `attempt_0` 占比与 `Page Failure rate` 如何变化？——你会直观看到 u2-l6 的重试策略在「首试成功率崩塌」时也无能为力，这正是 4.3.2 直方图解读的现实版。
3. 把 `hb.cancel()` 注释掉会发生什么？（提示：`metrics_reporter` 是无限循环，主协程结束后事件循环里还挂着它——体会 main() 里先 cancel、再 `gather(return_exceptions=True)` 等收场的必要性。）

## 6. 本讲小结

- `MetricsKeeper` 用「deque 存历史 + `window_sum` 增量加减」实现累计与 5 分钟滑动窗口两套视图，每次 `add_metrics` 的驱逐代价摊还 O(1)；驱逐是**惰性**的，只在 add 时发生，打印不会清理。
- Lifetime 列 = 累计值 ÷ 总耗时，Recently 列 = 窗口和 ÷ min(窗口, 耗时)；负载恒定且运行短于窗口时两列相等，分叉需要突发或长闲置。
- `WorkerTracker` 是「worker → 状态计数」的嵌套字典，`started / finished / errored` 埋在 `process_page` 的各条路径上，每个新 work item 先 `clear_work` 清零；`started − finished − errored` 即在途页数，是发现「worker 卡死」的主要手段。
- `metrics_reporter` 是每 10 秒打三段心跳的长驻协程，在所有 worker 退出后被 cancel；收尾时 `get_metrics_summary()` 落成 `FINAL METRICS SUMMARY`，其中 `finished_on_attempt_N` 直方图是重试策略有效性的直接证据（注意 `finished_on_parallel_retry` 与 `finished_on_attempt_N` 不进直方图）。
- `print_stats`（`--stats`）是对 S3 落盘产出的事后统计：完成数按产出文件存在判定、数据从 `results/*.jsonl` 与 zstd 索引现读；外推公式 \(\hat{O} = O_{\text{done}} / c \times N_{\text{total}}\) 之所以近似无偏，靠的是 `initialize_queue` 的随机洗牌。
- 指标表回答「多少与多快」（`server_*` 与 `finished_*` 同名对照即有效利用率），状态表回答「谁在哪」，两者在 `process_page` 里成对埋点、在心跳里并肩打印。

## 7. 下一步学习建议

- **下一讲 u5-l1（olmOCR-Bench（一）：像单元测试一样评测 OCR）**：本讲的 `failed_pages`、fallback 率是「运行时质量信号」，只能告诉你**多少页**出了问题；bench 的 7000+ 条断言则能回答「错在哪里、错成什么样」。进入单元 5 之前，建议回头把 u2-l8 的 Dolma 文档字段再扫一遍——bench 与训练数据都建立在同一套文本表示上。
- **延伸阅读一**：[olmocr/metrics.py:178-200](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/metrics.py#L178-L200) 的 `cpu_vs_wall` 是一个**休眠工具**（当前 pipeline 并未调用）：用 `time.process_time` 与 `perf_counter` 的差值打印 CPU 占比。想一想：在 GPU 推理为主的流水线里，为什么它对发现「渲染子进程把 CPU 打满」这类问题有用。
- **延伸阅读二**：`print_stats` 里的 `ThreadPoolExecutor` + `tqdm` 组合（[olmocr/pipeline.py:1165-1169](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L1165-L1169)）是**线程**并发（ boto3 阻塞调用），与 pipeline 主体的事件循环**协程**并发并存——对照 u2-l1 的「阻塞调用如何进入事件循环」思考两者为何不同。
- **动手挑战**：不修改源码的前提下，写一个外部脚本定期解析 `--disk_logging` 落盘的日志（[olmocr/pipeline.py:1232](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L1232) 附近定义该参数），把心跳里的 `Queue remaining` 与 Recently 速率画成时间序列图——你就拥有了一个不侵入源码的 Grafana 平替。
