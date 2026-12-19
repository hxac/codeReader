# train_step：梯度裁剪、学习率更新与指标收集

## 1. 本讲目标

上一讲（u4-l3）我们拆开了 `train_step` 的前向反向内核 `train_batch`：微批次怎么切、损失怎么算、梯度怎么累积。本讲从 `train_batch` 返回的地方继续，把一个**完整优化步**的剩余工序走完。

学完本讲，你应该能够：

1. 说出 `Trainer.train_step` 的八段工序，并解释每段为什么出现在那个位置。
2. 理解 `dist.reduce` 如何把各 rank 的 loss 聚合到 rank 0，以及为什么除以 `world_size` 恰好得到全局平均。
3. 掌握两种梯度裁剪：固定阈值 `max_grad_norm` 与自适应阈值 `max_grad_norm_ratio`，以及 `clip_grads_and_collect_metrics` 的三段式实现。
4. 掌握 `scheduler_current` / `scheduler_max` 如何驱动每步的 lr 与裁剪阈值刷新，并注意到「裁剪用旧值、lr 用新值」的顺序细节。
5. 知道控制台与 wandb 里 `train/CrossEntropyLoss`、`train/Perplexity`、`optim/total_grad_norm`、`optim/learning_rate_groupN` 等指标各自产生于哪一行代码。

## 2. 前置知识

### 2.1 梯度、范数与裁剪的直觉

训练时我们靠 `梯度` 指路。把模型所有参数的梯度拼成一个大向量 \( g \)，它的「长度」通常用 **L2 范数**度量：

\[ \lVert g \rVert_2 = \sqrt{\sum_i g_i^2} \]

训练早期或遇到异常批次（loss spike）时，\(\lVert g \rVert_2\) 可能突然变得很大，一步走太远会把参数带进很差的位置，这就是「梯度爆炸」。**梯度裁剪**的做法是：范数超过阈值 \(M\) 时，把整个梯度向量等比例缩小到长度恰为 \(M\)——方向不变、长度受限：

\[ g \leftarrow g \cdot \min\left(1,\ \frac{M}{\lVert g \rVert_2 + \epsilon}\right),\quad \epsilon=10^{-6} \]

\(\epsilon\) 防止除零；`min(1, …)` 保证范数本来就小于阈值时**不放大**梯度。

### 2.2 分布式回顾：rank、world_size、reduce

承接 u4-l1 的术语：数据并行训练时每个进程是一个 **rank**，进程总数是 **world_size**（记作 \(W\)）。`torch.distributed.reduce(tensor, dst)` 是「把各 rank 手中的同名张量求和，只送到 `dst` 号进程」；`all_reduce` 则是每个 rank 都拿到求和结果。二者的区别本讲会反复用到。

一个容易困惑的点：我在 u1-l3 用 `python scripts/train.py configs/tiny/OLMo-20M.yaml` 单机跑训练，里面也有 `dist.reduce`，为什么没报错？因为训练入口**总是**会初始化进程组——GPU 用 NCCL，MPS/CPU 用 gloo，单机时就是 world_size=1 的进程组：

- [scripts/train.py:388-414](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L388-L414)：`__main__` 段按 CUDA/MPS/CPU 三种情况分别调用 `dist.init_process_group`，最后一行 `else: dist.init_process_group(backend="gloo", ...)` 兜底。单进程时 `reduce` 求和等于原值、除以 1 不变，一切照常工作。

### 2.3 host-device 同步：为什么 `.item()` 是「贵」操作

CPU 想读一个 GPU 张量的数值（比如 `loss.item()`），必须等 GPU 把队列里所有排在前面的算子算完，再把结果拷回内存。这叫 **host-device sync**（主机-设备同步），它会打断 GPU 的异步流水线。本讲会看到 OLMo 在两处刻意规避它：裁剪时用「clamp 后直接乘」代替 `if` 判断；把所有 `.item()` 推迟到 `optim.step()` 之后统一做。

## 3. 本讲源码地图

| 文件 | 本讲涉及内容 |
| --- | --- |
| `olmo/train.py` | 主角：`Trainer.train_step`（832-912）、`scheduler_current`/`scheduler_max` 属性、`should_log_optim_metrics_this_step`、`LRMonitor`、`fit()` 中调用 `train_step` 的上下文 |
| `olmo/optim.py` | `Optimizer` 基类与 `clip_grads_and_collect_metrics` 的三段式、两种裁剪实现、`Scheduler` 基类、`get_param_groups` / `build_optimizer` / `build_scheduler` |
| `olmo/config.py` | `max_grad_norm` / `max_grad_norm_ratio` 字段定义、`SchedulerConfig` 的 `grad_clip_warmup_*` |
| `olmo/torch_util.py` | `is_distributed` / `get_world_size` / `get_default_device`、`SingleAccelerator` |
| `scripts/train.py` | 进程组初始化（解释单机下 `dist.reduce` 可用） |
| `conftest.py` | `model_config` 测试夹具（实践脚本参照它构建小模型） |

## 4. 核心概念与源码讲解

### 4.1 train_step：一个优化步的完整工序

#### 4.1.1 概念说明

`fit()` 主循环（u4-l2）每取到一个 batch 就调用一次 `train_step`。它是 OLMo 训练的「心跳」：一次调用 = 一次完整的参数更新。它把上一讲的 `train_batch`（前向反向 + 梯度累积）与优化器、调度器、指标系统组装成一条固定顺序的流水线。理解了这条流水线，训练日志里的每一个数字都能找到出处。

#### 4.1.2 核心流程

`train_step` 的八段工序（行号对应下文源码）：

```
① 记账准备      把本批样本索引写入 indices_file（可审计）；统计被过滤实例数
② 清零梯度      optim.zero_grad(set_to_none=True)
③ 搬运数据      batch 里所有张量 move_to_device
④ 前向反向      train_batch(batch) → (ce_batch_loss, z_batch_loss)   ← u4-l3 已讲
⑤ 聚合 loss     dist.reduce 到 rank0，除以 world_size 得全局平均（可选）
⑥ 裁剪+收集     clip_grads_and_collect_metrics：算全局梯度范数、裁剪、收集优化器指标
⑦ 刷新+更新     按调度器逐参数组写 lr 与 max_grad_norm/max_grad_norm_ratio → optim.step()
⑧ 收尾检查      NaN 检测（抛 ValueError）、把 loss/指标转成 Python float 装进 metrics 字典
```

关键顺序约束：

- **⑥ 在 ⑦ 之前**：本步裁剪用的是**上一步**写入参数组的阈值，然后才按调度器算出新阈值供下一步用；而 lr 在 `optim.step()` 之前刷新，所以 lr 是**本步生效**的。
- **⑧ 在 ⑦ 之后**：所有 `.item()`、NaN 判断统一推迟到 `step()` 完成后，避免中途打断 GPU 流水线。

#### 4.1.3 源码精读

先看签名与前三段准备工作：

- [olmo/train.py:832-848](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L832-L848)：`train_step` 定义、`metrics` 字典初始化；若配置了 `indices_file`（审计用），把本批的 `index` 字段（u2-l4 讲过 IterableDataset 会自动注入）连同 `global_step` 写进文件；若批里带 `instance_mask`（u2-l2 的实例过滤），统计被 mask 掉的实例数记入 `train/masked_instances_local_rank`；随后 `zero_grad` 与数据搬运。

```python
def train_step(self, batch: Dict[str, Any], reduce_global_loss: bool = True) -> Dict[str, float]:
    ...
    # Zero-gradients.
    self.optim.zero_grad(set_to_none=True)
    # Move tensors to the right device.
    batch = move_to_device(batch, self.device)
    # Run forward-backward pass.
    ce_batch_loss, z_batch_loss = self.train_batch(batch)
```

`zero_grad(set_to_none=True)` 把 `.grad` 直接置为 `None` 而不是填零，既省内存又让下一次 backward 必须重新写满梯度，避免残留。

接着是本讲的三个重点段（先混个眼熟，后面三节逐个拆）：

- [olmo/train.py:853-869](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L853-L869)：条件性地跨 rank 聚合 loss；然后调用 `clip_grads_and_collect_metrics`，注意它把 `self.dist_model.process_group` 传了进去——注释说明这是为了 HYBRID_SHARD 分片模式下指标能按正确的子进程组规约。

- [olmo/train.py:871-887](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L871-L887)：遍历 `optim.param_groups`，用调度器把 `lr`、`max_grad_norm`、`max_grad_norm_ratio` 三个字段逐组刷新，然后 `optim.step()`。

- [olmo/train.py:889-912](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L889-L912)：NaN 检查与指标收集的收尾，最后在日志间隔命中时补充优化器特有的 post-step 指标。

再看调用侧，理解 `reduce_global_loss` 从哪来：

- [olmo/train.py:1223-1226](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1223-L1226)：`fit()` 里先算 `should_log_this_step`（是否命中日志间隔），再调用 `train_step(batch, reduce_global_loss=should_log_this_step)`——**只有要记日志的步才做 loss 的跨 rank 聚合**，其余步省掉这次通信。代价是：非日志步的 `cur_train_loss` 记录的是本 rank 的本地平均值（见 4.2.3）。

#### 4.1.4 代码实践（源码阅读型）

1. **实践目标**：把 `train_step` 的八段工序与源码逐行对上，形成一张可复述的流程图。
2. **操作步骤**：
   - 打开 [olmo/train.py:832-912](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L832-L912)，在编辑器里给 ①-⑧ 段各加一个书签或注释行（只读即可，不必真改）。
   - 对照 [olmo/train.py:1206-1226](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1206-L1226) 确认三件事：批大小断言在哪、`global_step` 在调用 `train_step` **之前**就已加 1（所以 `train_step` 里读到的 `self.global_step` 是「当前步」编号）、`reduce_global_loss` 的取值来源。
   - 画出流程图：batch → ①②③④⑤⑥⑦⑧ → metrics 字典 → `fit()` 里的日志分支。
3. **需要观察的现象**：流程图中「调度器刷新」夹在「裁剪」与 `optim.step()` 之间的位置。
4. **预期结果**：你能不看讲义说出：本步裁剪用旧阈值、lr 用新值；NaN 检查发生在 `optim.step()` 之后。

#### 4.1.5 小练习与答案

**练习 1**：`train_step` 里为什么先 `zero_grad` 再 `move_to_device`，而不是反过来？

**答案**：两者其实无依赖关系，顺序不影响正确性；但 `zero_grad` 必须发生在 backward 之前（④），`move_to_device` 必须发生在 forward 之前。源码按「先优化器、后数据」的次序书写只是组织习惯，真正不可动摇的约束是：`zero_grad` → 前向反向 → 裁剪 → 刷新 → `step()`。

**练习 2**：`global_step` 在 `train_step` 被调用时的值是多少？第 1 个 batch 对应几？

**答案**：`fit()` 在 [olmo/train.py:1210](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1210) 先执行 `self.global_step += 1` 再调用 `train_step`，所以第 1 个 batch 时 `train_step` 内读到 `self.global_step == 1`。这也解释了 4.3.3 里自适应裁剪「第 1 步不跟踪 EMA」的行为：`global_step > 1` 才成立。

**练习 3**：如果把 ⑦（刷新 lr）挪到 ⑥（裁剪）之前，哪些行为会变？

**答案**：lr 不受影响（它只被 `optim.step()` 消费，且总在 step 之前刷新）。但裁剪阈值会提前一步「换成新值」——即本步裁剪将使用按 `scheduler_current` 计算出的阈值（含 `grad_clip_warmup` 系数），而不是上一步写入的旧值。现状代码的语义是「裁剪阈值滞后一步」。

### 4.2 跨 rank 的 loss 聚合：dist.reduce 与除以 world_size

#### 4.2.1 概念说明

日志里的 `train/CrossEntropyLoss` 想表达「这批数据上模型平均每个 token 的交叉熵」。但每个 rank 只看到自己那份切分（u2-l4 的分布式切分），算出来的只是**本地平均**。要让 rank 0 汇报一个**全局**数字，需要跨 rank 聚合。OLMo 的做法简单直接：`reduce` 求和再除以 `world_size`。这个「除以 world_size」为什么恰好正确？因为各 rank 的批大小被入口强制相等，本地平均的算术平均就是全局平均。

#### 4.2.2 核心流程

先回顾 `ce_batch_loss` 的量纲（承接 u4-l3）：

```
train_micro_batch:   ce_loss = Σ(有效 token 的 CE)  ÷  整批 token 位置数     （loss_reduction="sum"）
train_batch:         ce_batch_loss = Σ_{微批次} ce_loss                       （= 本 rank 平均每 token CE）
train_step:          ce_batch_loss = (Σ_{rank} 本地平均) ÷ world_size        （= 全局平均每 token CE）
```

数学表述：设 world size 为 \(W\)，每个 rank 的批含 \(N\) 个 token 位置（[olmo/train.py:1206-1208](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1206-L1208) 的断言保证各 rank 相同），rank \(i\) 的本地均值为 \(\bar\ell_i = \frac{1}{N}\sum_j \ell^{(i)}_j\)。`reduce` 求和后除以 \(W\)：

\[ \frac{1}{W}\sum_{i=0}^{W-1}\bar\ell_i \;=\; \frac{1}{WN}\sum_{i,j}\ell^{(i)}_j \]

即全部 \(WN\) 个位置的等权平均——正是我们想要的全局每 token 平均。

注意分子分母的口径：分母 `batch["input_ids"].numel()` 计入 padding 位置，分子里的 CE 则被 `-100` 标签 mask 掉了无效位置（u4-l3 的 `get_labels`）。所以严格说是「按批内 token 位置数（含 padding）平均的有效 CE」。

#### 4.2.3 源码精读

分母的定义在上一讲的 `train_batch`：

- [olmo/train.py:784-785](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L784-L785)：`batch_size_in_tokens = batch["input_ids"].numel()`——注意它是**本地整批**（切分前）的位置数，这正是 u4-l3 讲过的「与切法无关的固定分母」，保证梯度累积的等价性，同时让 `ce_batch_loss` 天然是本地平均。

- [olmo/train.py:759-776](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L759-L776)：`train_micro_batch` 把 `loss_reduction="sum"` 的 CE 除以 `batch_size_in_tokens`，z-loss 同样处理后再相加。

聚合本身只有五行：

- [olmo/train.py:853-859](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L853-L859)：

```python
if reduce_global_loss:
    dist.reduce(ce_batch_loss, 0)
    ce_batch_loss.div_(get_world_size())
    if z_batch_loss is not None:
        dist.reduce(z_batch_loss, 0)
        z_batch_loss.div_(get_world_size())
```

三个值得咀嚼的细节：

1. `dist.reduce(t, 0)` 用的是**默认进程组**（全世界），目标 `dst=0` 是全局 rank 0，规约操作默认 `SUM`。即使在 HYBRID_SHARD 模式下（模型分片只在节点内），loss 也是按全世界平均的——它与 4.3 里按 `process_group` 规约的优化器指标口径不同。
2. `reduce` 之后**只有 rank 0** 保证拿到正确的和；其他 rank 手中的张量不保证有意义。这没问题，因为日志只从 rank 0 输出（[olmo/train.py:1237-1245](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1237-L1245) 里 console 日志有 `get_global_rank() == 0` 守卫，wandb 也只在 rank 0 初始化）。但 NaN 检查（⑧）在每个 rank 都执行——好在非日志步不 reduce，每个 rank 检查的是自己本地的 loss，任何 rank 出 NaN 都会在原地抛错。
3. `get_world_size()` 来自工具模块：[olmo/torch_util.py:27-39](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py#L27-L39)——`is_distributed()` 判断进程组是否已初始化，未初始化时 `get_world_size()` 返回 1。入口总是初始化进程组（见 2.2），所以这条兜底分支在正常训练中不会走到。

#### 4.2.4 代码实践（可运行示例）

1. **实践目标**：亲眼看到 `reduce` + 除以 `world_size` 的聚合语义。
2. **操作步骤**：把下面的脚本存为 `reduce_demo.py`（**示例代码**，非项目自带文件），用 `torchrun --nproc_per_node=2 reduce_demo.py` 启动：

```python
# 示例代码
import os
import torch
import torch.distributed as dist

dist.init_process_group(backend="gloo")   # torchrun 会注入 RANK/WORLD_SIZE 等环境变量
rank = dist.get_rank()
world_size = dist.get_world_size()

local_mean = torch.tensor([float(rank + 1)])   # 模拟：rank0 的本地均值=1，rank1 的=2
local_mean_cloned = local_mean.clone()
dist.reduce(local_mean, 0)                     # 求和送到 rank 0
local_mean.div_(world_size)                   # 复刻 train_step 的除法

if rank == 0:
    print(f"各 rank 本地均值: 1.0 和 2.0 -> 聚合结果 = {local_mean.item()}")  # 预期 1.5
```

3. **需要观察的现象**：rank 0 打印的聚合值。
4. **预期结果**：`(1 + 2) / 2 = 1.5`。把两个「本地均值」看成两个 rank 各自的 `ce_batch_loss`，1.5 就是全局每 token 平均（**待本地验证**）。

#### 4.2.5 小练习与答案

**练习 1**：为什么这里用 `reduce` 而不是 `all_reduce`？

**答案**：聚合结果只被 rank 0 用来记日志，其他 rank 不需要；`reduce` 通信量更小。对比 4.3 里的梯度范数必须用 `all_reduce`——因为每个 rank 都要拿全局范数来裁自己的梯度，那是正确性需求。

**练习 2**：非日志步（`reduce_global_loss=False`）里 `self.cur_train_loss` 存的是什么？

**答案**：本 rank 的本地平均 CE（[olmo/train.py:897](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L897) 无条件执行 `.item()`，但张量没被 reduce 过）。多卡时它会比全局平均略「吵」，好在用于早停的 `min_train_loss` 比较与日志通常命中同一些步（`should_log_this_step` 与 `console_log_interval` 同源）。

**练习 3**：如果某个 rank 的批里全是 padding（有效 token 数为 0），这套「除以 world_size」的口径还公平吗？

**答案**：不公平——该 rank 的本地均值会异常（CE 的 sum 为 0，除以含 padding 的位置数得 0），但仍被等权计入平均。OLMo 靠 [olmo/train.py:1207-1208](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1207-L1208) 的均匀批断言与 `drop_last=True` 的 dataloader 保证各 rank 批形状一致，从机制上排除了这种输入；这是「假设均匀批」换来的免通信设计（注释见 1200-1205）。

### 4.3 梯度裁剪：固定阈值与自适应阈值

#### 4.3.1 概念说明

`clip_grads_and_collect_metrics` 是 OLMo 自定义 `Optimizer` 基类的核心方法，一个调用干两件事：**裁剪梯度** + **顺路收集指标**。它支持两种裁剪模式，按参数组配置，**自适应模式优先**（[olmo/config.py:1187-1191](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1187-L1191) 的 docstring 明说 `max_grad_norm_ratio` 设置时优先于 `max_grad_norm`）：

- **固定阈值 `max_grad_norm`（全局裁剪）**：算出**整组参数**的全局梯度范数 \(T\)，超过 \(M\) 就整组等比缩放。简单、可预测，是最常见的做法。
- **自适应阈值 `max_grad_norm_ratio`（逐参数裁剪）**：给每个参数 \(p\) 维护其梯度范数的指数移动平均（EMA），把该参数的梯度裁到 \(r \times \mathrm{EMA}_p\) 以内。直觉是「不让任何参数这一步的梯度超过它历史水平的 \(r\) 倍」，对 loss spike 更鲁棒，代价是几乎每步都在裁（详见 4.3.3）。

#### 4.3.2 核心流程

方法内部是清晰的三段式：

```
part 1（本地收集）  逐参数计算 grad/param/优化器状态的 min/max/sum/范数
part 2（跨 rank 规约）
    FSDP 分片模式：min/max/sum 用 reduce（只给 rank0），范数² 用 all_reduce（人人都要）
    其他（单机/DDP）：不通信——DDP 的梯度已被 backward 自动 all-reduce，各 rank 本地即全局
part 3（裁剪）      逐参数组：ratio 模式走 _do_adaptive_clipping，否则 norm 模式走 _do_global_fixed_clipping
```

两个数学要点：

**全局范数的分块计算**。全局梯度 2-范数可以拆成各参数分别算再合并：

\[ T=\sqrt{\sum_p \lVert g_p\rVert_2^2} \]

part 1 对每个参数算 \(\lVert g_p\rVert\)（用 float32 保证低精度训练下的数值准确），part 2 把各 rank 的 \(\lVert g_p\rVert^2\) 求和后开方。FSDP 下每个 rank 只有参数分片，只有这样才能得到全局范数——而且必须 `all_reduce`，因为**每个 rank 都要拿它来裁自己的那片梯度**（[olmo/optim.py:161-163](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L161-L163) 的注释解释了 reduce 与 all_reduce 的取舍）。

**自适应模式的 EMA 更新**。取 \(\beta=\max(\beta_1,\beta_2)\)（Adam 的两个动量系数里较大的那个），每步：

\[ \mathrm{EMA}_p \leftarrow \beta\cdot \mathrm{EMA}_p + (1-\beta)\cdot \lVert g_p^{\text{clipped}}\rVert_2 \]

注意更新用的是**裁剪后**的范数——EMA 追踪的是「被驯服的梯度」的历史水平，若用裁剪前的值更新，一个巨大的 spike 会永久抬高阈值（代码里留了一行注释展示这个备选方案）。

#### 4.3.3 源码精读

**基类与构造**：OLMo 的 `Optimizer` 继承 `torch.optim.optimizer.Optimizer`，只加了三个开关字段：

- [olmo/optim.py:38-43](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L38-L43)：`_record_update_metrics` / `_selective_updates` 由配置传入；`_collecting_metrics` 是每次调用裁剪方法时刷新的临时标志。

**part 1 本地收集**：

- [olmo/optim.py:92-104](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L92-L104)：关键在 `zip(group["param_names"], group["params"])`——**参数组里必须带名字**，这是 `get_param_groups` 写入的（u5-l2 详讲）。`tensors` 列表以 `p.grad` 开头（裁剪永远需要范数），`collect_param_metrics=True` 时再追加参数本体与 `get_state_for_param()` 返回的优化器状态（AdamW 返回 `exp_avg`/`exp_avg_sq`）。

- [olmo/optim.py:107-121](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L107-L121)：对每个张量算绝对值 min/max、sum、 numel 和 float32 的 2-范数。`x is None` 的分支处理 FSDP 下「本 rank 分片为空」的参数——注意范数列表**无条件**追加（第 119-121 行），这就是为什么 `collect_param_metrics=False` 时仍能算出 `total_grad_norm`。

**part 2 规约与全局范数**：

- [olmo/optim.py:151-205](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L151-L205)：先看 `param_group_sharded`——它来自参数组里的 `"sharded"` 标记，由 [olmo/optim.py:834-838](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L834-L838) 的 `param_group_defaults` 写入，值就是 `isinstance(model, FullyShardedDataParallel)`。只有 `is_distributed() and param_group_sharded` 才走通信分支——这解释了「为什么 DDP 不需要在这里规约」：DDP 的 backward 已经把梯度同步成各 rank 一致的全量梯度。非分片分支（194-205 行）直接本地平方求和开方。

```python
total_grad_norm = (
    torch.cat([m for m, n in zip(per_param_norm_metrics, per_param_norm_metric_names)
               if is_grad_norm_metric(n)]) ** 2.0
).sum() ** 0.5
```

注意过滤条件 `is_grad_norm_metric`：只把 `grad/` 前缀的范数计入全局范数，`param/...` 的范数不算——全局「梯度」范数当然不该包含参数值本身。

- [olmo/optim.py:209-221](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L209-L221)：把所有指标装进 `all_metrics` 字典，压轴的是 `all_metrics["total_grad_norm"]`。**它是在 part 3 裁剪之前算出的，所以 wandb 里的 `optim/total_grad_norm` 记录的是裁剪前的范数**（代码注释 251-252 强调它任何时候都会被计算）。

**part 3 两种裁剪的分发**：

- [olmo/optim.py:223-252](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L223-L252)：

```python
for group in self.param_groups:
    if (max_norm_ratio := group.get("max_grad_norm_ratio")) is not None:
        num_clipped = self._do_adaptive_clipping(group, max_norm_ratio, ...)
    elif (max_norm := group.get("max_grad_norm")) is not None:
        num_clipped = self._do_global_fixed_clipping(group, max_norm, ...)
    else:
        continue   # 该组不裁剪
```

两组都设了时自适应优先；都没设则跳过。末尾统计 `clipping_rate`（被裁参数数 / 参与裁剪组的参数总数）。

- [olmo/optim.py:322-352](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L322-L352)：`_do_global_fixed_clipping`——`clip_coef = max_norm / (total_grad_norm + 1e-6)`，`clamp(max=1.0)` 后**直接对组里每个参数的 `.grad` 乘这个系数**。注释点睛：系数等于 1 时乘它是无意义的，但写 `if clip_coef < 1` 就得把 GPU 上的值读回 CPU 判断（host-device sync），直接乘则完全不阻塞流水线。

- [olmo/optim.py:254-320](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L254-L320)：`_do_adaptive_clipping` 的几个关键细节：

  - **EMA 初始化时机**（289-297 行）：`grad_norm_exp_avg` 一开始等于当前梯度范数；但只有 `global_step > 1` 才写进 `self.state[p]`——因为很多优化器用 `len(state) == 0` 判断「参数还没初始化状态」，提前塞状态会弄坏它们。副作用是第 1 步不开始跟踪 EMA，第 2 步起才生效。
  - **第 1 步的行为**：`max_allowed_norm = 0.8 × 当前范数`，于是 `clip_coef ≈ 0.8`，每个参数都被裁到八成——第一次调用自适应裁剪时 `clipping_rate` 必然是 1.0。
  - **裁剪**（305-308 行）：逐参数算 `clip_coef = max_allowed / (grad_norm + 1e-6)`，clamp 后乘到 `.grad` 上（`p.grad` 为 None 也处理了，FSDP 空分片）。
  - **EMA 更新**（311 行）：`grad_norm_exp_avg.lerp_((grad_norm * clip_coef_clamped), 1 - beta)`，即 \(\mathrm{EMA} \leftarrow \beta\,\mathrm{EMA} + (1-\beta)\,\lVert g^{\text{clipped}}\rVert\)。

**warmup**：裁剪阈值本身也可以有预热期——[olmo/config.py:577-587](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L577-L587) 的 `grad_clip_warmup_steps` / `grad_clip_warmup_factor` 声明「前 N 步把阈值乘上 factor」，实现见 4.4.3 的 `_get_max_grad_norm_coeff`。

#### 4.3.4 代码实践（核心实践）

本讲的主实践：脱离 Trainer，手动模拟 `train_step` 的裁剪段，对比两种模式，并触发 NaN 防线。

1. **实践目标**：
   - 观察固定裁剪：pre-clip 全局范数 → post-clip 范数被压到 `max_grad_norm`。
   - 观察自适应裁剪：第 1 步全部参数被乘上约 0.8 的系数，`clipping_rate = 1.0`。
   - 人为制造 NaN loss，验证 `ValueError("nan loss encountered")` 防线。
2. **操作步骤**：安装好项目（u1-l1）后，把下面的脚本存为 `mini_clip_demo.py`（**示例代码**，非项目自带文件），运行 `python mini_clip_demo.py`（纯 CPU 即可）：

```python
# 示例代码：手动模拟 train_step 的裁剪段与 NaN 检查
import torch
import torch.nn.functional as F

from olmo.config import ModelConfig, OptimizerConfig, OptimizerType, SchedulerConfig, TrainConfig
from olmo.model import OLMo
from olmo.optim import build_optimizer, build_scheduler

LOSS_SCALE = 50.0  # 放大 loss 只为保证梯度范数明显超过 1.0，便于观察裁剪


def build_pair(seed: int, **clip_setting):
    """同一 seed 构建 (模型, TrainConfig, 优化器, 调度器)；clip_setting 只放裁剪字段。"""
    torch.manual_seed(seed)
    mc = ModelConfig(d_model=64, n_heads=4, n_layers=2, vocab_size=256,
                     embedding_size=256, max_sequence_length=32, init_device="cpu")
    model = OLMo(mc)
    cfg = TrainConfig(
        model=mc,
        optimizer=OptimizerConfig(name=OptimizerType.adamw, learning_rate=1e-3),
        scheduler=SchedulerConfig(),
        **clip_setting,          # max_grad_norm=1.0 或 max_grad_norm_ratio=0.8
    )
    return model, cfg, build_optimizer(cfg, model), build_scheduler(cfg)


def forward_backward(model, optim):
    """对应 train.py 的 ② zero_grad -> ④ 前向反向。"""
    torch.manual_seed(99)                       # 固定假数据
    input_ids = torch.randint(0, 256, (4, 32))
    labels = torch.randint(0, 256, (4, 32))
    optim.zero_grad(set_to_none=True)
    logits = model(input_ids).logits             # (B, L, embedding_size)
    ce = F.cross_entropy(logits.view(-1, logits.size(-1)), labels.view(-1))
    (ce * LOSS_SCALE).backward()
    return ce.detach()


def clip_and_report(optim, global_step: int, tag: str):
    """调用 clip_grads_and_collect_metrics，打印裁剪前/后的全局范数。"""
    metrics = optim.clip_grads_and_collect_metrics(
        global_step, collect_param_metrics=True, device=torch.device("cpu"))
    pre = metrics["total_grad_norm"].item()      # 返回的是裁剪「前」的范数

    saved = [(g.get("max_grad_norm"), g.get("max_grad_norm_ratio")) for g in optim.param_groups]
    for g in optim.param_groups:                 # 临时关掉裁剪再调一次，量出裁剪后的范数
        g["max_grad_norm"] = None
        g["max_grad_norm_ratio"] = None
    post = optim.clip_grads_and_collect_metrics(
        global_step, collect_param_metrics=False, device=torch.device("cpu")
    )["total_grad_norm"].item()
    for g, (mn, mr) in zip(optim.param_groups, saved):
        g["max_grad_norm"], g["max_grad_norm_ratio"] = mn, mr

    print(f"[{tag}] pre-clip={pre:.4f}  post-clip={post:.4f}  "
          f"clipping_rate={metrics['clipping_rate'].item():.2f}")


# ---- A. 固定阈值 max_grad_norm=1.0 ----
model_a, cfg_a, optim_a, _ = build_pair(seed=1234, max_grad_norm=1.0)
forward_backward(model_a, optim_a)
clip_and_report(optim_a, global_step=1, tag="max_grad_norm=1.0")

# ---- B. 自适应阈值 max_grad_norm_ratio=0.8 ----
model_b, cfg_b, optim_b, _ = build_pair(seed=1234, max_grad_norm_ratio=0.8)
forward_backward(model_b, optim_b)
clip_and_report(optim_b, global_step=1, tag="ratio=0.8")

# ---- C. 人为把某步 loss 置为 NaN，复刻 train.py:891-892 的检查 ----
with torch.no_grad():
    model_b.transformer.wte.weight.fill_(float("nan"))   # 污染词嵌入 -> logits 全 NaN
ce = forward_backward(model_b, optim_b)                    # loss 即为 NaN
print("污染后 loss =", ce.item())                          # 预期 nan（待本地验证）
if torch.isnan(ce):                                       # 复刻 train_step 第 ⑧ 段
    raise ValueError("nan loss encountered")
```

3. **需要观察的现象**：
   - A 组：`pre-clip` 是一个远大于 1 的数（LOSS_SCALE 放大后），`post-clip` 恰为 1.0 附近，`clipping_rate=1.00`。
   - B 组：`post-clip ≈ 0.8 × pre-clip`（每个参数都被乘了约 0.8 的系数），`clipping_rate=1.00`。
   - C 组：打印 `nan`，随后脚本以 `ValueError: nan loss encountered` 终止。
4. **预期结果**：
   - 固定裁剪把全局范数精确压到阈值：\(T_{\text{post}} = T_{\text{pre}} \cdot \frac{M}{T_{\text{pre}}+10^{-6}} \approx M\)。
   - 自适应裁剪在第 1 步等价于「整体乘 0.8」，因为 EMA 初始化为当前范数；第 2 步起 EMA 开始跟踪历史，`clipping_rate` 会持续接近 1（它永远在按历史水平的 0.8 倍裁）。
   - 具体数值因随机数与硬件而异，**待本地验证**；若把 `LOSS_SCALE` 调回 1.0，A 组可能出现 `pre-clip < 1.0`、`clipping_rate=0.00`（不裁）——同样是正确行为。
5. 另一种触发 NaN 的简化方式（跳过模型）：直接 `ce = torch.tensor(float("nan"))` 再走同一个 `torch.isnan` 检查，适合快速验证第 ⑧ 段的语义。

#### 4.3.5 小练习与答案

**练习 1**：为什么 `clip_grads_and_collect_metrics` 里范数用 `all_reduce` 而 min/max/sum 用 `reduce`？

**答案**：裁剪发生在每个 rank 自己的梯度分片上，每个 rank 都需要正确的**全局范数**才能算出相同的裁剪系数——所以范数必须 `all_reduce`。min/max/sum/avg 只是给 rank 0 记日志用的，`reduce` 足矣（见 [olmo/optim.py:161-163](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L161-L163) 的注释）。

**练习 2**：`optim/total_grad_norm` 指标记录的是裁剪前还是裁剪后的范数？从代码哪里看出来？

**答案**：裁剪前。范数在 part 2（[olmo/optim.py:192](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L192) 与 194-205 行）算出并存入 `all_metrics`，裁剪在 part 3（223 行起）才修改 `p.grad`，返回值不会重算。所以看 wandb 时要知道这个口径。

**练习 3**：DDP 模式下这个方法完全不通信，会不会导致各 rank 裁剪结果不一致？

**答案**：不会。DDP 的 backward 已把梯度 all-reduce（平均）到各 rank，每个 rank 手中的 `.grad` 完全一致，本地算出的范数与裁剪系数自然一致。这也是代码用 `param_group_sharded`（而非 `is_distributed()` 单独一个条件）作为通信开关的原因——[olmo/optim.py:160](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L160) 要求「分布式 **且** 分片」才规约。

### 4.4 每步刷新学习率与裁剪阈值：scheduler_current 与 scheduler_max

#### 4.4.1 概念说明

PyTorch 生态里常见 `lr_scheduler.step()` 的回调式写法，OLMo 没有这么做：它在每次 `train_step` 里**显式地**遍历参数组，把调度器算出的值直接写进 `group["lr"]`、`group["max_grad_norm"]`、`group["max_grad_norm_ratio"]`。好处是所有状态都摊在参数组字典里——保存/恢复检查点（u6 单元）、重置学习率（`reset_steps`）时都能直接读写字段，没有隐藏的调度器内部状态要同步。

调度器的时间轴有两套单位：按**步**（`global_step`）或按 **token**（`global_train_tokens_seen`，OLMo-2 官方配置的用法）。`scheduler_current` / `scheduler_max` 就是把 Trainer 的进度三轴（u4-l2）翻译成调度器坐标的两个属性。

#### 4.4.2 核心流程

```
每步（裁剪之后、step 之前）:
    for group in optim.param_groups:
        group["lr"]               = scheduler.get_lr(初始lr,  scheduler_current, scheduler_max)
        group["max_grad_norm"]     = scheduler.get_max_grad_norm(cfg.max_grad_norm,     同两参)
        group["max_grad_norm_ratio"] = scheduler.get_max_grad_norm(cfg.max_grad_norm_ratio, 同两参)
    optim.step()   # 用刚写入的新 lr 更新参数
```

时序上注意三点：

1. **lr 本步生效**：刷新在 `optim.step()` 之前。
2. **裁剪阈值滞后一步**：刷新在 `clip_grads_and_collect_metrics` **之后**，所以本步裁剪用的是上一步写入的阈值；第 1 步用的则是 `get_param_groups` 写入的 `cfg.max_grad_norm` 原始值（未经 warmup 系数缩放）。`grad_clip_warmup_factor` 因此从第 2 步起才影响裁剪。
3. 所有参数组共用 `self.cfg.optimizer.learning_rate` 作为「初始 lr」——代码里的 TODO 注释（[olmo/train.py:873-875](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L873-L875)）说明按组设置不同 lr 是尚未支持的扩展方向。

#### 4.4.3 源码精读

**Trainer 侧的两个坐标属性**：

- [olmo/train.py:305-320](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L305-L320)：

```python
@property
def scheduler_current(self) -> int:
    if self.cfg.scheduler.units == SchedulerUnits.steps:
        return self.global_step
    elif self.cfg.scheduler.units == SchedulerUnits.tokens:
        return self.global_train_tokens_seen
    ...

@property
def scheduler_max(self) -> int:
    if self.cfg.scheduler.units == SchedulerUnits.steps:
        return self.max_steps          # u4-l2 讲过的派生属性
    elif self.cfg.scheduler.units == SchedulerUnits.tokens:
        return self.max_tokens
```

单位枚举与配置见 [olmo/config.py:564-589](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L564-L589)（`SchedulerUnits.steps/tokens`、`SchedulerConfig.t_warmup/alpha_f/t_max` 等）。

**刷新循环**：

- [olmo/train.py:871-887](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L871-L887)：三个字段共用 `(初值, current, max)` 三元组调调度器；`get_max_grad_norm` 与 `get_max_grad_norm_ratio` 是同一个公式套不同初值。

**调度器侧**：

- [olmo/optim.py:658-685](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L658-L685)：`Scheduler` 基类。`get_lr` 是抽象方法，各曲线实现（cosine/linear/inv_sqrt/constant 等，u5-l3 逐个精读）填形状；`_get_max_grad_norm_coeff` 是裁剪阈值的 warmup 逻辑：

```python
if initial_value is None:
    return None                                # 配置里没设阈值 -> 该组不裁剪
elif (self.grad_clip_warmup_steps is None or self.grad_clip_warmup_factor is None
      or step > self.grad_clip_warmup_steps):
    return initial_value                       # warmup 结束 -> 原始阈值
else:
    return self.grad_clip_warmup_factor * initial_value   # warmup 期 -> 阈值×factor
```

注意第一条：`cfg.max_grad_norm=None` 时每步都往参数组写 `None`，part 3 的 `group.get("max_grad_norm") is not None` 判空后跳过——裁剪的总开关就是这样贯穿的。

- [olmo/optim.py:687-690](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L687-L690)：`_linear_warmup`——lr 预热从 `warmup_min_lr`（缺省为 `initial_lr × 0.10`）线性爬到 `initial_lr`。

- [olmo/optim.py:754-782](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L754-L782)：`BoltOnWarmupScheduler` 在内层调度器外面再包一段线性 warmup，且它的 `_get_max_grad_norm_coeff` 直接转发给内层——这是 u6-l3「重置优化器后续训」场景的专用件，此处混个脸熟即可。

**lr 指标的来源**：wandb 里的 `optim/learning_rate_group0/1` 并不是 `train_step` 产生的，而是 fit 循环在日志步从 `LRMonitor` 合并进来的：

- [olmo/train.py:116-121](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L116-L121)：`LRMonitor.check()` 逐参数组读 `group["lr"]`（也就是上一行刷新进去的值）。
- [olmo/train.py:1228-1235](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1228-L1235)：`should_log_this_step` 命中时，`fit()` 把 speed/system/lr 三家指标 `update` 进 `metrics`。

#### 4.4.4 代码实践

1. **实践目标**：亲眼验证 cosine warmup 曲线与裁剪阈值 warmup 的取值，并体会 `(current, max)` 坐标含义。
2. **操作步骤**：接续 4.3.4 脚本里的 `build_pair`，追加：

```python
# 示例代码：打印 lr 与裁剪阈值随步数的取值
from olmo.config import SchedulerConfig

cfg = TrainConfig(
    model=ModelConfig(),
    optimizer=OptimizerConfig(name=OptimizerType.adamw, learning_rate=1e-3),
    scheduler=SchedulerConfig(t_warmup=100, grad_clip_warmup_steps=50,
                              grad_clip_warmup_factor=0.01),
    max_grad_norm=1.0,
)
sched = build_scheduler(cfg)
for step in (1, 25, 60, 100, 200, 500, 999, 1000):
    lr = sched.get_lr(1e-3, step, 1000)
    mgn = sched.get_max_grad_norm(1.0, step, 1000)
    print(f"step={step:4d}  lr={lr:.6f}  max_grad_norm={mgn}")
```

3. **需要观察的现象**：`lr` 在 0→100 步从 `1e-4`（`1e-3 × 0.10`，warmup_min_lr 缺省值）线性爬升到 `1e-3`，随后沿 cosine 缓降到 `1e-4`（`alpha_f=0.1`）；`max_grad_norm` 在前 50 步恒为 `0.01`（= `1.0 × 0.01`），第 51 步起跳回 `1.0`。
4. **预期结果**：`step=1` 时 `lr≈0.0001`、`max_grad_norm=0.01`；`step=25` 时 `lr≈0.00055`（线性中点附近）；`step=60` 时 `max_grad_norm=1.0`；`step=1000` 时 `lr=0.0001`（**待本地验证**，可与 u5-l3 的公式推导互相对照）。

#### 4.4.5 小练习与答案

**练习 1**：`scheduler.units=tokens` 时，`scheduler_current` 与 `scheduler_max` 分别返回什么？为什么这让长程训练的 lr 不受批次大小影响？

**答案**：返回 `global_train_tokens_seen` 与 `max_tokens`（train.py:305-320）。lr 进度按「见过的 token 总数」计量，改 world_size 或批大小不会改变 lr-进度曲线的物理含义，只改变走完这段路用了多少步——这是 OLMo-2 官方配置选 token 单位的原因。

**练习 2**：第 1 个训练步裁剪时，参数组里的 `max_grad_norm` 是多少？

**答案**：是 `cfg.max_grad_norm` 的原始值。它由 `get_param_groups` 的 `param_group_defaults`（[olmo/optim.py:834-838](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L834-L838)）在构建优化器时写入，尚未经过调度器的 `grad_clip_warmup_factor` 缩放；第一次刷新发生在第 1 步裁剪之后。

**练习 3**：为什么 OLMo 不用 `torch.optim.lr_scheduler` + `scheduler.step()`？

**答案**：显式写字段让 lr 与裁剪阈值和参数组一起被检查点体系序列化（u6-l1 的 optimizer state dict），恢复/重置时（如 `reset_optimizer_state` 配合 `BoltOnWarmupScheduler`）也只需操作这些字段，避免了 PyTorch 调度器隐藏内部 epoch 计数带来的状态漂移问题；代价是必须记住「每步刷新」这件事由 `train_step` 负责，`eval` 之类的路径不刷新。

### 4.5 指标收集与 NaN 检测：train_step 的收尾

#### 4.5.1 概念说明

`train_step` 返回的 `metrics` 字典是训练可观测性的源头——`fit()` 直接把它交给控制台日志与 wandb。这一段代码回答两个问题：日志里那些 `train/...`、`optim/...` 前缀的指标从哪来；以及一个更隐蔽的问题——**数值事故如何被及时发现**。NaN 是深度学习训练最典型的静默杀手：一旦某个参数变成 NaN，loss 会在若干步之后跟着变 NaN，此时越早停下越少浪费算力。OLMo 的防线简单粗暴：每步检查 loss，是 NaN 就抛异常终止。

#### 4.5.2 核心流程

收尾段的执行顺序（[olmo/train.py:889-912](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L889-L912)）：

```
optim.step() 之后:
1. isnan(ce_batch_loss) 或 isnan(z_batch_loss) -> raise ValueError("nan loss encountered")
2. 遍历 clip_grads_and_collect_metrics 的返回值 -> metrics["optim/<key>"] = value.item()
3. cur_train_loss / min_train_loss 更新 -> metrics["train/CrossEntropyLoss"]
4. metrics["train/Perplexity"] = e^{cur_train_loss}
5. 若本步收集了优化器指标 -> 再补 get_post_step_metrics() 的优化器特有指标
return metrics
```

`train/CrossEntropyLoss` 与 `train/Perplexity` 的换算是语言模型领域的惯例：困惑度定义为交叉熵的指数，

\[ \mathrm{PPL} = e^{\mathrm{CE}} \]

CE 越低、PPL 越接近 1，模型对下一个 token 的预测越「不困惑」。

#### 4.5.3 源码精读

- [olmo/train.py:889-902](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L889-L902)：先 NaN 检查，再把 `optim_metrics` 逐项加 `optim/` 前缀转成 float；`cur_train_loss` 更新进 `min_train_loss`（u4-l2 早停的数据来源）；CE 与 PPL 写入 metrics。

```python
# NOTE: this involves a bunch of host-device syncs so we wait until the last moment to do this.
if torch.isnan(ce_batch_loss):
    raise ValueError("nan loss encountered")
...
metrics["train/CrossEntropyLoss"] = self.cur_train_loss
metrics["train/Perplexity"] = math.exp(self.cur_train_loss)
```

那行 NOTE 印证 2.3 的概念：`.item()` / `isnan` 都要等 GPU 队列排空，所以全部推迟到 `optim.step()`（GPU 上最后一个大动作）之后，流水线不被打断。

**优化器指标的节流**：`clip_grads_and_collect_metrics` 每步都跑（裁剪是正确性问题），但**详细指标**（每个参数的 min/max/avg/norm）代价高，只在日志步收集：

- [olmo/train.py:991-1001](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L991-L1001)：`should_log_optim_metrics_this_step`——`cfg.wandb is None` 直接返回 False（详细指标只进 wandb，控制台放不下几千个参数的指标）；间隔取 `optimizer.metrics_log_interval`（未设则用 `wandb.log_interval`，设了则取二者较大值）。

- [olmo/train.py:904-910](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L904-L910)：命中收集步时，再调 `get_post_step_metrics` 拿优化器特有的「更新量」指标——AdamW 返回每参数更新步长的 `step/{name}.norm/max`（[olmo/optim.py:610-647](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L610-L647)），LionW 返回 update 与 sign(update) 的余弦相似度 `update_cos_sim`（[olmo/optim.py:393-430](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L393-L430)）。

**指标全家福**（一张表说清来源）：

| 指标名 | 产生位置 | 含义 |
| --- | --- | --- |
| `train/CrossEntropyLoss` | train.py:899 | 全局平均每 token CE（见 4.2） |
| `train/Perplexity` | train.py:900 | \(e^{\mathrm{CE}}\) |
| `train/ZLoss` | train.py:901-902 | softmax 辅助损失（配置 `softmax_auxiliary_loss` 时才有） |
| `train/masked_instances_local_rank` | train.py:842 | 本 rank 被实例过滤 mask 掉的样本数 |
| `optim/total_grad_norm` | optim.py:221 → train.py:895-896 | 裁剪**前**的全局梯度范数 |
| `optim/clipping_rate` | optim.py:244-249 | 被裁参数数 / 参与裁剪参数数 |
| `optim/grad/{参数名}.norm` | optim.py:135, 219-220 | 单参数梯度范数（FSDP 下为全局值） |
| `optim/param/{参数名}.min/max/avg/norm` | optim.py:131-134, 211-217 | 参数本体的统计 |
| `optim/exp_avg/{参数名}...` | AdamW 的 `get_state_for_param`（optim.py:607-608） | 优化器动量状态的统计 |
| `optim/step/{参数名}.norm/max` | AdamW `get_post_step_metrics`（optim.py:640-642） | 本步参数更新量大小 |
| `optim/update_cos_sim` | LionW（optim.py:426-430） | update 与其符号的余弦相似 |
| `optim/learning_rate_group{N}` | `LRMonitor.check`（train.py:116-121，fit 内 1235 行合并） | 各参数组当前 lr |

#### 4.5.4 代码实践（源码阅读型）

1. **实践目标**：把训练日志里的数字与本讲的指标表逐一对号。
2. **操作步骤**：
   - 若你在 u1-l3/u4-l1 跑过 tiny 训练（或愿意再跑 `python scripts/train.py configs/tiny/OLMo-20M.yaml --dry_run=true` 之外的真训练），翻出一段控制台日志；没有条件就构造假想日志。
   - 对照上表，给日志中每个指标标注「产生于 train.py 哪一行」。
   - 阅读测试夹具 [conftest.py:43-54](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/conftest.py#L43-L54)，注意 `d_model=128, n_layers=3` 的小模型配置——这正是本讲实践脚本可以再缩小的参照。
3. **需要观察的现象**：console 日志与 wandb 指标的集合并不相同（console 只有粗粒度指标）。
4. **预期结果**：能解释为什么 `optim/param/...` 这类指标在纯 console 训练里**永远不出现**——`should_log_optim_metrics_this_step` 在 `cfg.wandb is None` 时恒为 False（train.py:991-995）。

#### 4.5.5 小练习与答案

**练习 1**：NaN 检查为什么放在 `optim.step()` 之后？会不会因此先用 NaN 梯度更新了一次参数？

**答案**：会——`step()` 确实已经用（可能含 NaN 的）梯度更新了参数，检查不能挽回本步。放后面的动机是性能：`isnan` 与 `.item()` 触发 host-device sync，提前做会打断裁剪与 step 的 GPU 流水线；训练发现 NaN 后整个进程都会终止，本步更新是否被污染已无意义。

**练习 2**：如果梯度是 NaN 但 loss 是有限值，这道防线能拦住吗？

**答案**：拦不住。防线只检查 `ce_batch_loss` 与 `z_batch_loss`（loss），不检查梯度。这类事故（如 AMP fp16 下溢）会让参数悄悄变成 NaN，直到若干步后 loss 变 NaN 才会被发现。这正是 u1-l5 提到的 `z-loss`、QK-norm 等数值稳定手段要在「上游」预防 NaN 的原因。

**练习 3**：`optim/total_grad_norm` 明明每步都在 wandb 里出现，但 4.3 说详细指标只在日志步收集——矛盾吗？

**答案**：不矛盾。`total_grad_norm` 在 `collect_param_metrics=False` 时也会被计算并返回（[olmo/optim.py:251-252](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L251-L252) 的注释），因为它是裁剪的副产品；只有 per-param 的 min/max/avg 等详细指标才受 `should_log_optim_metrics_this_step` 节流。

## 5. 综合实践

**任务**：写一个「迷你 train_step」，把本讲四件事——两种裁剪、调度器刷新、NaN 防线、指标收集——串成 20 步的完整循环，对比两种裁剪模式的长期行为。

**操作步骤**（**示例代码**，可基于 4.3.4 的 `build_pair` / `forward_backward` 扩展）：

```python
# 示例代码：mini_train_loop.py —— 复刻 train_step 的 ⑥⑦⑧ 段，跑 20 步
import math
import torch

from olmo.optim import build_scheduler   # 其余导入同 4.3.4

def mini_train_loop(clip_setting: dict, steps: int = 20, max_steps: int = 1000):
    model, cfg, optim, sched = build_pair(seed=1234, **clip_setting)
    print(f"\n=== {clip_setting} ===")
    print(f"{'step':>4} {'lr':>9} {'pre-clip-norm':>14} {'clip-rate':>9} "
          f"{'CE':>8} {'PPL':>9}")
    for step in range(1, steps + 1):
        # ②④ zero_grad + 前向反向（对应 train.py:845,851）
        ce = forward_backward(model, optim)

        # ⑥ 裁剪 + 指标（对应 train.py:862-869；单进程传 device=cpu）
        m = optim.clip_grads_and_collect_metrics(
            step, collect_param_metrics=True, device=torch.device("cpu"))
        pre_norm = m["total_grad_norm"].item()
        clip_rate = m["clipping_rate"].item()

        # ⑦ 调度器刷新 + step（对应 train.py:871-887）
        for group in optim.param_groups:
            group["lr"] = sched.get_lr(cfg.optimizer.learning_rate, step, max_steps)
            group["max_grad_norm"] = sched.get_max_grad_norm(
                cfg.max_grad_norm, step, max_steps)
            group["max_grad_norm_ratio"] = sched.get_max_grad_norm(
                cfg.max_grad_norm_ratio, step, max_steps)
        optim.step()

        # ⑧ NaN 防线 + 指标（对应 train.py:891-900）
        if torch.isnan(ce):
            raise ValueError("nan loss encountered")
        cur = ce.item()
        print(f"{step:>4} {optim.param_groups[0]['lr']:>9.6f} {pre_norm:>14.4f} "
              f"{clip_rate:>9.2f} {cur:>8.4f} {math.exp(cur):>9.2f}")

mini_train_loop({"max_grad_norm": 1.0})
mini_train_loop({"max_grad_norm_ratio": 0.8})
```

**需要观察与思考的现象**：

1. lr 列：`SchedulerConfig()` 缺省是 `cosine_with_warmup`、`t_warmup=100`，前 20 步都在 warmup 线性爬升段。
2. 固定模式：`pre-clip-norm` 若低于 1.0，`clip-rate` 变为 0（不裁）；随机标签的假数据下 loss 不下降，范数大致随机波动。
3. 自适应模式：`clip-rate` 从第 2 步起持续为 1.00——因为阈值永远等于历史水平的 0.8 倍，梯度几乎总「超标」，这印证了 4.3.1 说的「代价是几乎每步都在裁」。
4. `PPL` 列与 `CE` 列满足 \( \mathrm{PPL} = e^{\mathrm{CE}} \)。

**预期结果**：两种模式各跑满 20 行日志且无异常；具体数值**待本地验证**。若想复刻「续训后 lr 重新 warmup」的现象，可把调度器换成 `BoltOnWarmupScheduler.wrap(sched, warmup_start=5, warmup_end=10)` 再跑一次（`wrap` 的用法见 [olmo/optim.py:759-768](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L759-L768)），观察 lr 列在第 5-10 步的爬升。

## 6. 本讲小结

- `train_step` 是八段固定工序：记账 → `zero_grad` → 搬数据 → 前向反向（`train_batch`）→ 条件性聚合 loss → 裁剪+收集 → 调度器刷新+`step` → NaN 检查与指标；顺序里藏着「裁剪用旧阈值、lr 本步生效」的细节。
- loss 聚合用 `dist.reduce` 求和到 rank 0 再除以 `world_size`，因为各 rank 批大小相等，本地平均的平均恰是全局每 token 平均；只在日志步做这次通信。
- `clip_grads_and_collect_metrics` 三段式：本地逐参数收集 → 仅 FSDP 分片时跨 rank 规约（范数必须 `all_reduce`，因为每个 rank 都要拿它裁自己的分片）→ 按「ratio 优先于 norm」分发裁剪；返回的 `total_grad_norm` 是裁剪**前**的范数。
- 两种裁剪：固定 `max_grad_norm` 把全局范数压到阈值；自适应 `max_grad_norm_ratio` 逐参数裁到「梯度范数 EMA × ratio」，第 1 步等价于整体乘 ratio，第 2 步起 EMA 生效。
- lr 与裁剪阈值每步由 `scheduler_current/scheduler_max`（steps 或 tokens 双轨坐标）驱动、显式写进参数组字典；`grad_clip_warmup_*` 可给阈值单独设预热期。
- NaN 防线只检查 loss（不检查梯度），且刻意放在 `optim.step()` 之后以避免提前的 host-device 同步；`train/...` 与 `optim/...` 两族指标的每一行来源都已对号入座。

## 7. 下一步学习建议

- **下一讲 u4-l5（训练中的评估循环）**：`fit()` 的另一个节拍器——`Trainer.eval()` 如何在评估间隔命中时切换 eval 模式、遍历 evaluator、产出 `eval/...` 指标。你会发现它同样遵守「rank 0 汇总、指标进 wandb」的套路。
- **单元 5（优化器与调度器）**：本讲把 `LionW`/`AdamW` 当黑盒调用，u5-l1 精读 `LionW` 的 sign 更新公式与 `Optimizer` 基类的指标收集扩展点，u5-l2 讲 `get_param_groups` 如何产出本讲反复出现的 `param_names`/`sharded`/两组 decay 结构，u5-l3 把 cosine/linear/inv_sqrt 等曲线家族补齐。
- **单元 6（检查点）**：本讲的 lr/裁剪阈值都活在参数组字典里，u6-l1 会看到 `optim.state_dict()` 连同这些字段一起被保存与恢复，`BoltOnWarmupScheduler` 在 u6-l3 的「断点续训」里正式登场。
- 建议随手做的一件事：重跑一遍你 u1-l3 的 tiny 训练日志，用 4.5.3 的指标表逐一标注每个数字的出处——这是检验本讲是否真正内化的最快方式。
