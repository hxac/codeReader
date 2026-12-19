# IterableDataset 与分布式数据加载

## 1. 本讲目标

上一讲（u2-l2）我们弄清了 `MemMapDataset` 如何把裸 `.npy` token 数组切成一个个训练实例。但「第 i 个实例」并不等于「训练第 i 步喂给模型的数据」——中间还隔着**打乱**和**分布式切分**两道工序。

本讲沿着数据流水线的最后一公里，回答四个问题：

1. OLMo 如何只凭 `seed + epoch` 就能在**任意机器、任意时刻**重现完全一致的数据访问顺序？
2. 数据如何被 **rank → DataLoader worker → 线程** 三级切分，保证不重不漏、且跨重启续上？
3. 断点续训时，`start_index` 和 `work_dir/global_indices.npy` 各扮演什么角色？
4. 训练 dataloader 与评估 dataloader 为什么长得**不一样**（一个用 `IterableDataset`，一个用 `DistributedSampler`）？

学完本讲，你应该能独立读懂 `olmo/data/iterable_dataset.py` 的每一行，并能自己动手验证分布式切分的正确性。

## 2. 前置知识

- **rank 与 world_size**（回顾 u1-l3）：分布式训练中每个进程有一个全局编号 `rank`（0 到 `world_size-1`），环境变量 `RANK` / `WORLD_SIZE` / `LOCAL_RANK` 由 `torchrun` 注入。单机直跑时这些变量不存在，OLMo 的 `get_global_rank()` / `get_world_size()` 会返回 0 / 1（[olmo/torch_util.py:35-50](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py#L35-L50)）。`barrier()` 是进程组内的「会合点」，所有 rank 到齐才继续（[olmo/torch_util.py:101-103](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py#L101-L103)）。

- **两种 PyTorch Dataset**：
  - *map-style*：实现 `__len__` + `__getitem__(index)`，按索引随机访问，`MemMapDataset` 就是这种；
  - *iterable-style*：实现 `__iter__`，像水流一样按顺序吐样本，无法随机跳转。
  训练数据动辄上千亿 token，逐个「按索引取样 + 采样器排序」的开销和内存压力都大，而且断点续训时需要精确回答「我刚才流到哪了」，所以 OLMo 训练选择了 iterable-style，并把 PyTorch `DistributedSampler` 的切分逻辑**改编**进了自己的 `IterableDataset`（类文档字符串原话，[olmo/data/iterable_dataset.py:20-26](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L20-L26)）。

- **DataLoader 的角色**：`torch.utils.data.DataLoader` 负责（a）把样本流攒成 batch（调用 collate 函数，本手册下一讲 u2-l5 详讲）；（b）可选地用 `num_workers` 个子进程并行预取（每个子进程内还能再开线程）；（c）`prefetch_factor` / `persistent_workers` 等流水线调优参数。DataLoader 不负责跨 rank 切分——那是 Dataset/Sampler 的事。

- **可复现性需求**：一个几千步的训练中途崩溃后重启，重启后的数据顺序必须与「从未崩溃」时**逐字节一致**，否则梯度更新序列不同，模型就不是同一个模型。OLMo 的解法是：**不保存顺序本身，只保存决定顺序的参数**。

## 3. 本讲源码地图

| 文件 | 作用 |
|---|---|
| [olmo/data/iterable_dataset.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py) | 本讲主角：可确定性重启的打乱 + rank/worker/thread 三级切分 |
| [olmo/data/__init__.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py) | 装配线：`build_train_dataloader` / `build_eval_dataloader` / `build_collator` / `build_memmap_dataset` |
| [olmo/util.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py) | 多线程工具：`threaded_generator`（带缓冲队列的线程化生成器）与 `roundrobin`（交错还原顺序） |
| [olmo/torch_util.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py) | 分布式环境探测：`get_world_size` / `get_global_rank` / `get_fs_local_rank` / `barrier` |
| [olmo/train.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py) | 消费方：Trainer 如何维护 `global_train_examples_seen_this_epoch`、如何在恢复时设置 `start_index` |
| [scripts/run_dataloader.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/run_dataloader.py) | 「数据重放」工具：把某份配置产出的 batch 原样落盘成 `.npy`，用于训练数据的离线检查 |
| [tests/data/iterable_dataset_test.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/data/iterable_dataset_test.py) | 官方测试：切分、padding、重启、worker 保序的行为基准 |
| [olmo/config.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py) | `DataConfig`：`num_workers` / `drop_last` / `prefetch_factor` 等装配参数的定义处 |

## 4. 核心概念与源码讲解

### 4.1 IterableDataset：可确定性重启的打乱

#### 4.1.1 概念说明

`IterableDataset` 包装任意一个「样本序列」（最常见就是上一讲的 `MemMapDataset`），对外只暴露一个按顺序吐样本的迭代器。它要解决的核心矛盾是：

> 分布式训练需要**每个 rank 各拿一部分数据且互不重叠**；断点续训需要**重启后从精确位置继续**；而数据本身在磁盘上是固定的、不打乱的。

它的解法分两层：

1. **全局顺序是一个纯函数**。对固定的「数据集长度 \( N \)、`seed`、`epoch`、`shuffle`、`drop_last`」，全局访问顺序完全确定。谁、在何时、在哪台机器上算，结果都一样。因此**不需要把顺序存进 checkpoint**——重启时用同样的参数重新算一遍即可。
2. **每个 rank 只取全局顺序的一个「跨步切片」**。rank \( r \) 取第 \( r, r+W, r+2W, \dots \) 个位置（\( W \) 为 world_size），天然不重不漏。

这两点合起来，就是类文档里那句设计的核心：数据集「can be deterministically restarted at any point by setting `start_index`」（[olmo/data/iterable_dataset.py:22-25](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L22-L25)）。

#### 4.1.2 核心流程

**构造期**（`__init__`）做三件事：

1. 记录 `seed` / `epoch` / `start_index` / `max_examples` / `shuffle` / `drop_last`，并解析 `rank` / `fs_local_rank` / `world_size`（没传就读进程组环境变量）。
2. 计算每个 rank 的样本配额：
   - 设数据集长度 \( N \)，副本数（world_size）\( W \)。`drop_last=False`（默认）时补齐到整除，`drop_last=True` 且 \( W \nmid N \) 时削尾到整除：

     \[ n_{\text{samples}} = \begin{cases} \left\lceil \dfrac{N - W}{W} \right\rceil & \text{drop\_last} \wedge (W \nmid N) \\[6pt] \left\lceil \dfrac{N}{W} \right\rceil & \text{其他} \end{cases} \qquad \text{total\_size} = n_{\text{samples}} \times W \]

   - 校验 `global_batch_size % world_size == 0`，并算出每卡批大小：

     \[ b_{\text{device}} = \frac{B_{\text{global}}}{W} \]

3. 如果传了 `work_dir`，由「文件系统本地 0 号」rank 把全局顺序算好写成 `global_indices.npy`，其余 rank 在 `barrier()` 后共享这份文件。

**全局顺序的生成**（`_build_global_indices`）：

```
indices = [0, 1, ..., N-1]
若 shuffle: 用 np.random.PCG64(seed + epoch) 洗牌
若 drop_last=False: total_size > N 时，从头复制索引补齐（wrap-around，不是补 0）
若 drop_last=True:  截掉尾部多余的
断言 len(indices) == total_size
```

**关键直觉**：补齐不是用 0 填充，而是把打乱后的索引**从头再复制一份接在后面**——这与 PyTorch `DistributedSampler` 的 padding 策略一致，保证每个 rank 样本数相同。

#### 4.1.3 源码精读

**① 构造函数：配额计算与 work_dir 触发**

[olmo/data/iterable_dataset.py:28-44](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L28-L44) 是完整的参数表：`dataset`（被包装的样本序列）、`global_batch_size` 为位置参数，其余全是关键字参数。

[olmo/data/iterable_dataset.py:52-54](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L52-L54) 里，`rank` / `fs_local_rank` / `world_size` 若未显式传入，就调用 [olmo/torch_util.py:35-65](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py#L35-L65) 的探测函数从进程组/环境变量读取——所以**单进程脚本里不初始化进程组也能用**（返回 rank=0、world_size=1），本讲的实践正是利用这一点在不启动 `torchrun` 的情况下模拟多 rank。

[olmo/data/iterable_dataset.py:57-68](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L57-L68)：这段是上面两条公式的实现。`drop_last` 且不能整除时先减掉 `world_size` 再向上取整（保证每个 rank 分到**相同数量**且不超发）；然后断言 `global_batch_size % world_size == 0`（每个全局批必须能均分到各卡），算出 `self.device_batch_size`。

[olmo/data/iterable_dataset.py:69-73](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L69-L73)：记录 `global_indices_file = None` 和 `work_dir`，若给了 `work_dir` 立刻触发落盘——这就是第 ③ 点。

**② 全局顺序生成：PCG64 种子加 epoch**

[olmo/data/iterable_dataset.py:91-98](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L91-L98)：先断言数据集长度能塞进 `uint32`（`global_indices.npy` 的元素类型），再 `np.arange` 生成顺序索引；`shuffle` 时用 `np.random.Generator(np.random.PCG64(seed + self.epoch))` 洗牌。注释（第 95-96 行）说明动机：**Torch 内置的随机性不够好，改用 numpy 的 PCG64**。注意 `seed + epoch` 这个组合——同 seed 不同 epoch 得到不同洗牌，于是「换一个 epoch」就是一次全局重洗。

[olmo/data/iterable_dataset.py:100-114](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L100-L114)：padding 与截尾。`drop_last=False` 时用 `while` 循环把 `indices` 从头部切片、重复拼接直到长度达到 `total_size`（wrap-around）；`drop_last=True` 则直接 `indices[:total_size]` 削尾。最后断言长度精确相等。

**③ work_dir：把全局顺序物化成文件**

[olmo/data/iterable_dataset.py:75-89](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L75-L89)：`_build_and_save_global_indices` 把顺序写进 `work_dir/global_indices.npy`。只有 `fs_local_rank == 0` 的进程写（每个**文件系统**一个，而不是每个节点一个——多节点共享 NFS 时全局只有 0 号写；各节点磁盘独立时每节点各有一份，这正是 [olmo/torch_util.py:57-65](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py#L57-L65) 中 `get_fs_local_rank` 的语义：环境变量 `OLMO_SHARED_FS` 存在时取全局 rank，否则取节点内 local rank）；写入用 `np.memmap(..., mode="w+")`（内存映射写，避免把上亿个索引整个搬进内存）；最后 `barrier()` 保证文件可见后其他 rank 才继续。

为什么要这个文件？真实预训练的 `MemMapDataset` 可能有**数十亿个实例**，洗牌一次代价不小；而 DataLoader 的 `num_workers` 个子进程**每个都会独立执行 `__iter__`**。有文件后，所有 rank、所有 worker 都通过 `get_global_indices()` 直接内存映射读取同一份（[olmo/data/iterable_dataset.py:116-120](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L116-L120)），既省 CPU 又保证视图严格一致；没文件时每次 `__iter__` 现算（小数据集无所谓）。

**④ reshuffle：epoch 切换**

[olmo/data/iterable_dataset.py:122-125](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L122-L125)：`reshuffle(epoch)` 只是更新 `self.epoch` 并（有 `work_dir` 时）重写文件。由于顺序是 `PCG64(seed + epoch)` 的函数，这一步开销极小、且天然确定。

#### 4.1.4 代码实践

**实践目标**：亲手验证「顺序是 (seed, epoch, N, drop_last) 的纯函数」——同参数重建两次顺序逐元素一致，改 epoch 顺序改变，`drop_last=False` 的补齐是头部复制。

**操作步骤**（以下为示例代码，保存为 `/tmp/order_check.py` 运行；需已按 u1-l1 安装本项目）：

```python
# 示例代码
import numpy as np
from olmo.data import IterableDataset

pack = lambda values: [[x] for x in values]   # 造一个"每样本 1 个 token"的序列

# 1) 同参数重建两次 → 全局顺序必须一致
a = IterableDataset(pack(range(20)), 2, seed=42, epoch=0, world_size=1, rank=0)
b = IterableDataset(pack(range(20)), 2, seed=42, epoch=0, world_size=1, rank=0)
ia = [x["index"] for x in a]
ib = [x["index"] for x in b]
assert ia == ib, "同参数重建，顺序不一致！"
print("同参数两次构建，顺序前 8 个:", ia[:8])

# 2) 改 epoch → 顺序变化
c = IterableDataset(pack(range(20)), 2, seed=42, epoch=1, world_size=1, rank=0)
ic = [x["index"] for x in c]
assert sorted(ic) == sorted(ia) and ic != ia   # 元素一样，排列不同
print("epoch=1 顺序前 8 个:", ic[:8])

# 3) N=20、world_size=3、drop_last=False → total_size=21，补的是"打乱序列的开头"
d = IterableDataset(pack(range(20)), 3, seed=0, epoch=0, world_size=3,
                    rank=2, shuffle=False, drop_last=False)
print("rank=2 拿到的索引:", [x["index"] for x in d])
assert d.total_size == 21
```

**需要观察的现象**：
- 第 1 步两次打印完全相同；
- 第 2 步排列不同但元素集合相同；
- 第 3 步 rank=2 输出 `[2, 5, 8, 11, 14, 17, 0]`——最后那个 `0` 正是 wrap-around 补上的第 21 个位置（`shuffle=False` 时全局顺序就是 0..19，补的是开头）。

**预期结果**：与官方测试 [tests/data/iterable_dataset_test.py:23-28](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/data/iterable_dataset_test.py#L23-L28) 的断言完全吻合（该测试断言 rank=2 的输出正是 `list(range(2, 18, 3)) + [0]`）。打印值的具体排列因 seed 而异，属确定性输出；完整跑通结果**待本地验证**。

**小贴士**：上面 `x["index"]` 来自 4.2.3 要讲的 `_get_dataset_item`——它是样本在**原始数据集里的编号**，不是打乱后的位置，因此可以直接当「数据指纹」审计任何一次训练到底看到了哪些样本。

#### 4.1.5 小练习与答案

**练习 1**：`work_dir` 模式下为什么由 `fs_local_rank == 0` 而不是全局 `rank == 0` 来写 `global_indices.npy`？

**答案**：多节点集群可能不共享文件系统——每块盘需要各写一份。`get_fs_local_rank()` 的语义（[olmo/torch_util.py:57-65](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py#L57-L65)）是「同一文件系统内的本地编号」：节点不共享盘时等于节点内 local rank（每节点各有一名写手）；共享 NFS 时通过 `OLMO_SHARED_FS` 环境变量退化为全局 rank（全集群只有一名写手），写完 `barrier()` 后所有人读同一份。

**练习 2**：`N=20`、`world_size=3`、`drop_last=True` 时 `total_size` 是多少？丢了哪些数据？

**答案**：`num_samples = ceil((20-3)/3) = 6`，`total_size = 18`；打乱后**尾部 2 个**索引被削掉（[olmo/data/iterable_dataset.py:110-112](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L110-L112)）。对照 [tests/data/iterable_dataset_test.py:30-32](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/data/iterable_dataset_test.py#L30-L32)：`total_size == 18` 且 rank=0 拿到 `range(0, 18, 3)`。

**练习 3**：为什么用 `np.random.PCG64(seed + epoch)` 而不用 `torch.randperm`？

**答案**：源码注释（[olmo/data/iterable_dataset.py:95-96](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L95-L96)）直言「Torch 内置的随机性不够随机」；更关键的是顺序必须是**可重放的纯函数**，numpy 的 PCG64 流在同一 seed 下跨进程、跨机器稳定，把 `epoch` 编进 seed 还免费获得「每轮换一版洗牌」。

### 4.2 分布式切分：start_index、rank、worker、thread 四刀

#### 4.2.1 概念说明

有了确定的全局顺序，`__iter__` 还要回答「这个 rank、这个 worker 进程、这个预取线程各拿哪些样本」。OLMo 的做法是**只维护一条全局序列，连续切四刀**：

| 切分维度 | 解决的问题 | 手段 |
|---|---|---|
| `max_examples` | 限制本轮训练最多看多少样本 | 全局截断 |
| `start_index` | 断点续训：跳过已经看过的 | 全局截断（**必须在 rank 切片之前**） |
| rank | 各 GPU 互不重叠 | 跨步切片 `indices[rank::world_size]` |
| DataLoader worker | 各预取子进程互不重叠 | 按「整批」轮转分配 |
| 线程 | 单进程内并行预取 | 交错分配 + `roundrobin` 还原顺序 |

`start_index` 必须是 `global_batch_size` 的整数倍（类文档的要求，[olmo/data/iterable_dataset.py:24-25](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L24-L25)）。原因看切分顺序就明白：**先**按 `start_index` 在全局序列上砍掉头部，**再**按 rank 跨步取。只有砍掉的恰好是整数个「全局批」（每个全局批含 \( W \times b_{\text{device}} \) 个样本），每个 rank 剩下的序列才和「从未中断、继续往下走」完全一样。

#### 4.2.2 核心流程

`__iter__` 的完整流程（伪代码）：

```
indices = get_global_indices()              # 文件版(memmap) 或 现算版
if max_examples:  indices = indices[:max_examples]      # 截断①（须整除 world_size）
if start_index:    indices = indices[start_index:]       # 截断②（须整除 global_batch_size）
indices = indices[rank : total_size : world_size]        # 切分③：rank 跨步

worker_info = get_worker_info()
if worker_info:                                # 切分④：DataLoader 多进程
    truncated = device_batch_size * (len(indices) // device_batch_size)
    尾巴 = indices[truncated + worker_id :: num_workers]
    indices = indices[:truncated].reshape(-1, device_batch_size) \
                 [worker_id :: num_workers].flatten() + 尾巴
elif num_threads is None:
    num_threads = 4                             # 单进程时默认开 4 线程

if num_threads:                                 # 切分⑤：线程交错
    queue_size = ceil(device_batch_size * 2 / num_threads)
    每线程 i 生成 indices[i::num_threads] 的样本流，包进 threaded_generator（有界队列）
    return roundrobin(*线程流)                   # 交错还原成原顺序
else:
    return 逐个 yield 样本
```

两个保序细节的数学解释：

- **worker 切分**：把 rank 内序列按 `device_batch_size` 行重排成矩阵，worker \( i \) 拿第 \( i, i+P, i+2P, \dots \) 行（\( P \) 为 worker 数）。因为 DataLoader 按轮转顺序向 worker 请求**整批**数据，这样无论 \( P \) 是几，拼回来的批序不变——「1 号 worker 拿第 2 批、第 6 批……」。矩阵不满整行的尾巴单独按步长切分追加。
- **线程切分 + roundrobin**：线程 \( i \) 负责 `indices[i::T]`，`roundrobin` 每次轮流从各线程队列取一个，交错后恰好还原原顺序；`threaded_generator` 用容量 \( \lceil 2 b_{\text{device}} / T \rceil \) 的有界队列让线程在训练消费时提前把数据拉满（注释解释：**总队列长度必须大于批大小**才能跑赢训练，[olmo/data/iterable_dataset.py:169-171](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L169-L171)）。

#### 4.2.3 源码精读

**① 截断与 rank 切片**

[olmo/data/iterable_dataset.py:127-141](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L127-L141)：`__iter__` 开头。第 128 行拿全局索引（有文件走 memmap，无文件现算，[olmo/data/iterable_dataset.py:116-120](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L116-L120)）；第 131-133 行按 `max_examples` 截断并断言其能整除 `world_size`；第 136-138 行按 `start_index` 砍头；**第 141 行是分布式核心一刀**：`indices[self.rank : self.total_size : self.world_size]`，跨步切片保证各 rank 互不重叠、合并为全集。

**② worker 切分：按整批轮转**

[olmo/data/iterable_dataset.py:148-161](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L148-L161)：第 148 行取 `torch.utils.data.get_worker_info()`（DataLoader 子进程内非 None）；第 154-161 行实现上面的矩阵重排逻辑。注释（第 150-153 行）详细解释了动机：每个 worker 一次攒**一整批**，DataLoader 按 rank 轮转调用 worker，因此给 worker 0 第 1 批、worker 1 第 2 批……无论 worker 数多少顺序都不变。官方测试 [tests/data/iterable_dataset_test.py:77-106](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/data/iterable_dataset_test.py#L77-L106) 用 monkeypatch 假造 worker 信息，断言 1 号 worker 拿到的正是第 2、6、10……批。

**③ 线程切分与 roundrobin**

[olmo/data/iterable_dataset.py:162-180](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L162-L180)：无 worker 且未指定线程数时默认 4 线程（第 165 行）；第 171 行算队列长度；第 173-178 行给每个线程造一个 `indices[i::num_threads]` 的生成器并包进 `threaded_generator`；第 180 行 `roundrobin(*thread_generators)` 交错合成单一流。

[olmo/util.py:813-835](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L813-L835) 的 `threaded_generator`：把生成器放进守护线程跑，中间隔一个 `maxsize` 有界的 `Queue`（生产者被队列背压）；线程内抛异常会被塞进队列、由消费端包成 `OLMoThreadError` 重新抛出；结束时用哨兵对象通知结束。

[olmo/util.py:838-853](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L838-L853) 的 `roundrobin`：轮流调用各迭代器的 `__next__`，谁先耗尽就把它从轮转表里剔除。docstring 里的例子 `roundrobin('ABC', 'D', 'EF') --> A D E B F C` 直观展示了「交错还原」。

**④ 出厂包装：index 字段**

[olmo/data/iterable_dataset.py:184-191](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L184-L191)：`_get_dataset_item` 把底层样本统一成字典并注入 `index`（原始数据集编号）：样本本身是 dict 就 `dict(**item, index=idx)`；是 dataclass 就转 dict；是裸序列/张量就包成 `{"input_ids": item, "index": idx}`。训练时每个 batch 都带着它，任何一步训练都能追溯「这 8 × 4096 个 token 来自哪个文件的第几个 chunk」。

**⑤ 与 Trainer 的联动：start_index 从哪来**

Trainer 每训练一步就把本 epoch 已见样本数加上一个全局批（[olmo/train.py:1206-1212](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1206-L1212)：`global_train_examples_seen_this_epoch += global_batch_size`，其中 `global_batch_size = batch_size × get_world_size()`）；这个计数随 checkpoint 一起保存（[olmo/train.py:322-339](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L322-L339) 的 `trainer_state_dict` 里有 `epoch`、`global_step`、`global_train_examples_seen_this_epoch`、`global_train_tokens_seen`、RNG 状态等）。

恢复时的编排（[olmo/train.py:376-406](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L376-L406)）：
- `restore_dataloader=False`：刻意从头训练，把 epoch/step 计数全部归零；
- epoch 变了：调 `self.dataset.reshuffle(self.epoch)` 换一版洗牌（第 389-391 行）；
- `fast_forward_batches`：loss spike 等场景下跳过若干批数据但不训练——第 393-399 行直接把它折算进「已见样本数」（注释说明：这批数据**没被训练**，但用于推进位置，所以不计入 tokens_seen）；
- 最后第 403-406 行：`self.dataset.start_index = self.global_train_examples_seen_this_epoch`——**这就是断点续训的临门一脚**。

epoch 自然走完时（[olmo/train.py:1348-1356](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1348-L1356)）：epoch + 1、已见样本数清零、`start_index` 归零、再次 `reshuffle`。

#### 4.2.4 代码实践

**实践目标**：本讲的主实践（上承 u2-l2 的 `MemMapDataset`）。模拟 `world_size=2` 的两个 rank，验证（a）两 rank 数据互不重叠、合并恰为全集的前缀；（b）`start_index` 重启后序列与「从未中断」完全一致。

**操作步骤**（示例代码，保存为 `/tmp/two_ranks.py`）：

```python
# 示例代码
import numpy as np
from olmo.data import IterableDataset
from olmo.data.memmap_dataset import MemMapDataset

# 1) 造本地数据：4096 个 token 的裸 uint16 数组（u2-l2 的写入方式）
tokens = np.random.RandomState(0).randint(0, 1000, size=4096).astype(np.uint16)
tokens.tofile("/tmp/tiny-tokens.npy")          # 注意：tofile 写裸数组，不带 .npy 头

ds = MemMapDataset("/tmp/tiny-tokens.npy", chunk_size=16)
assert len(ds) == 4096 // 16 == 256             # 256 个实例，余数丢弃规则见 u2-l2

# 2) world_size=2 两个 rank：global_batch_size=8 → device_batch_size=4
#    num_threads=0 走单线程分支，便于观察；shuffle=False 让全局顺序就是 0..255
r0 = IterableDataset(ds, 8, world_size=2, rank=0, shuffle=False, num_threads=0)
r1 = IterableDataset(ds, 8, world_size=2, rank=1, shuffle=False, num_threads=0)

def take_two_batches(ds):
    """按 device_batch_size=4 切流，取前 2 个 batch 的 index 列表。"""
    idxs = [x["index"] for x in ds]
    return [idxs[0:4], idxs[4:8]]

b0 = take_two_batches(r0)
b1 = take_two_batches(r1)
print("rank0 的 2 个 batch:", b0)
print("rank1 的 2 个 batch:", b1)

seen0 = {i for batch in b0 for i in batch}
seen1 = {i for batch in b1 for i in batch}
assert seen0 & seen1 == set(), "两 rank 数据重叠了！"
assert seen0 | seen1 == set(range(16)), "合并后不是全局前 2 个 batch！"

# 3) start_index 重启：模拟「已训练 3 个全局批后崩溃重启」
full = [x["index"] for x in r0]               # rank0 不中断的完整序列（共 128 个）
r0_restart = IterableDataset(ds, 8, world_size=2, rank=0, shuffle=False,
                             start_index=3 * 8, num_threads=0)   # 3 个全局批 = 24 个样本
tail = [x["index"] for x in r0_restart]
assert full[12:] == tail, "重启后续上的序列与不中断时不一致！"
print("两 rank 互不重叠；start_index 重启后序列与连续版一致 ✔")
```

**需要观察的现象**：
- 第 2 步打印 `rank0: [[0, 2, 4, 6], [8, 10, 12, 14]]`、`rank1: [[1, 3, 5, 7], [9, 11, 13, 15]]`——两 rank 各拿全局序列的偶/奇位置，合起来正好是前 16 个实例（= 2 个全局批）。
- 第 3 步所有断言通过：截掉 3 个全局批（24 个样本）后，rank0 剩余序列恰为 `full[12:]`（rank0 本来每个全局批只消费 4 个，3 个全局批 = 12 个 rank0 样本）。

**预期结果**：`shuffle=False` 时输出完全确定（如上所列）；`shuffle=True` 时排列随 seed 变化，但两条断言依然成立。完整运行结果**待本地验证**。

**思考题（选做）**：把 `num_threads=0` 去掉再跑第 3 步——默认会开 4 线程，但断言依然应该通过。为什么线程切分不会破坏顺序？（答案见 `roundrobin` 的交错还原。）

#### 4.2.5 小练习与答案

**练习 1**：官方测试 [tests/data/iterable_dataset_test.py:57-68](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/data/iterable_dataset_test.py#L57-L68) 里，同一份 `start_index=4` 分别用 `world_size=2` 和 `world_size=4` 重启，两轮各 rank 合并后都恰好等于 `set(range(4, 20))`。为什么换了 world_size 也不丢不重？

**答案**：`start_index` 的截断发生在 rank 跨步切片**之前**（[olmo/data/iterable_dataset.py:136-141](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L136-L141)）。截断后的序列 `4..19`（16 个）无论按步长 2 还是 4 切，都是「不重不漏的完整划分」。前提正是 start_index 取全局批大小的整数倍——这样不同 `world_size` 下每个全局批的边界仍然对齐。

**练习 2**：`start_index=5`、`global_batch_size=8` 会发生什么？

**答案**：没有任何断言会拦你（第 137 行的断言被注释掉了），程序照常运行，但**续训后的数据流与不中断时不再一致**：截掉的 5 个样本不是整数个全局批，各 rank 的跨步切片会错位。这就是文档把「must be a multiple of your global batch size」写成约定的原因（[olmo/data/iterable_dataset.py:24-25](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L24-L25)）。Trainer 侧只会赋 `global_train_examples_seen_this_epoch`（恒为 global_batch_size 的倍数，[olmo/train.py:1211](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1211)），因此真实训练不会踩中。

**练习 3**：`max_examples` 与 `start_index` 有什么区别？分别对应什么训练场景？

**答案**：两者都是全局截断（[olmo/data/iterable_dataset.py:131-138](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L131-L138)）：`max_examples` 在头（限流，比如评估时只看前 N 批），`start_index` 也在头但语义是「跳过已消费的」（断点续训、`fast_forward_batches` 跳批）。评估 dataloader 并不走 `IterableDataset`，所以实践中 `max_examples` 主要服务训练侧的「控制总样本数」场景，`start_index` 服务崩溃恢复。

### 4.3 dataloader 组装：train 与 eval 的两条装配线

#### 4.3.1 概念说明

`IterableDataset` 只是引擎，真正交付给 Trainer 的 `DataLoader` 由 `olmo/data/__init__.py` 的两个工厂函数组装。它们看起来相似，设计意图却截然不同：

- **`build_train_dataloader`**：训练数据要**可打乱、可重启、可跨 epoch 重洗**，所以包一层 `IterableDataset`，`shuffle` 恒为 `True`，并启用 `work_dir` 把全局顺序落盘。
- **`build_eval_dataloader`**：评估是「每次从头把固定子集跑一遍算指标」，不需要断点续训，直接用 PyTorch 原生的 map-style `DistributedSampler` 切分即可，实现更简单、也天然支持按 `batch_size` 乱序访问。

#### 4.3.2 核心流程

**训练装配线**（[olmo/data/__init__.py:127-180](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L127-L180)）：

1. 断言 `device_train_batch_size` 已由入口算好（[scripts/train.py:81-83](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L81-L83)：`global_train_batch_size // world_size`，及梯度累积步数推导）；
2. 选种子：`data.seed` 没设就退回 `train_config.seed`；
3. 造 collator（默认 `DataCollator`，或 custom dataset 指定的自定义函数——细节在下一讲 u2-l5）；
4. 造底层 dataset：`custom_dataset` 配置与 `paths/datasets` 互斥（第 139-142 行显式校验），二选一；
5. 定 `work_dir = save_folder/train_data`：全局 0 号 rank 检查该目录——已存在且没开 `save_overwrite` 就直接抛 `OLMoConfigurationError`，否则创建；
6. 包 `IterableDataset(..., shuffle=True, drop_last=data.drop_last, epoch=cfg.epoch or 0, work_dir=...)`；
7. `barrier()`（确保 0 号 rank 把 `global_indices.npy` 写完）；
8. 返回 `DataLoader(dataset, batch_size=device_train_batch_size, drop_last=..., collate_fn=..., num_workers=..., ...)`。

**评估装配线**（[olmo/data/__init__.py:92-124](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L92-L124)）：造 `MemMapDataset`（`include_instance_metadata=True`）→ 造默认 `DataCollator` → `drop_last` 时把 batch_size 收紧到 `len(dataset) // world_size`（数据太少还要 `assert batch_size > 0`）→ 造 `DistributedSampler(shuffle=..., drop_last=..., num_replicas=world_size, rank=global_rank, seed=...)` → 返回 `DataLoader`。

两条线的差异汇总：

| 维度 | 训练 `build_train_dataloader` | 评估 `build_eval_dataloader` |
|---|---|---|
| 切分器 | 自研 `IterableDataset`（内部按 rank/worker/thread 切） | PyTorch 原生 `DistributedSampler`（map-style） |
| shuffle | 硬编码 `True`（第 161 行） | 参数可调（默认 `True`，见签名第 96 行） |
| drop_last | 读 `data.drop_last`，用于 padding/削尾 | 读 `data_config.drop_last`，且小数据集会自动收紧 batch_size |
| 断点续训 | 支持（`start_index` + `work_dir`） | 不支持（每次评估从固定起点重放） |
| 实例元数据 | 默认 `include_instance_metadata=False`（省内存） | 恒 `True`（下游评估要靠 metadata 里的 label） |
| collator | 可自定义（custom dataset 路径） | 恒为默认 `DataCollator` |

#### 4.3.3 源码精读

**① 训练线的关键行**

[olmo/data/__init__.py:148-155](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L148-L155)：`work_dir` 取 `save_folder/train_data`。全局 0 号 rank 负责检查/创建：目录已存在且未开 `save_overwrite` 时抛错——这保证重启恢复时不会误覆盖上一轮的 `global_indices.npy`（顺序文件是断点续训正确性的基石）。

[olmo/data/__init__.py:156-167](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L156-L167)：`IterableDataset` 的实参清单——注意 `shuffle=True` 是写死的、`epoch=train_config.epoch or 0`、`start_index` 在这里**不传**（由 Trainer 恢复状态时再赋值，见 4.2.3⑤）。`world_size`/`rank`/`fs_local_rank` 也不传，交由 `IterableDataset` 从进程组读取——因此同一份代码在单机与多机行为一致。

[olmo/data/__init__.py:168-179](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L168-L179)：`barrier()` 后组装 `DataLoader`。`batch_size=device_train_batch_size`（每卡批大小），`prefetch_factor`/`persistent_workers` 在 `num_workers == 0` 时必须给 `None`/`False`（PyTorch 的要求）。这些字段的默认值定义在 [olmo/config.py:609-625](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L609-L625) 的 `DataConfig`（`num_workers=0`、`drop_last=False`、`pin_memory=False`、`prefetch_factor=None`、`persistent_workers=False`、`timeout=0`、`seed=None`）。

**② 评估线的关键行**

[olmo/data/__init__.py:100-104](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L100-L104)：`drop_last` 时收紧 batch_size 的防御逻辑——评估集常比训练集小几个数量级（比如 tiny 配置里每个下游任务的数据），batch_size 大于「每 rank 可分到的样本数」时会出现空 batch 或挂死，这里直接 `min` 收紧并断言大于 0。

[olmo/data/__init__.py:105-113](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L105-L113)：`DistributedSampler` 的构造。它与 `IterableDataset` 的切分思想同源（OLMo 类的注释里也写明「Adapted from PyTorch's DistributedSampler」），但作为 **map-style 采样器**它输出的是「索引序列」，由 DataLoader 按索引去 `dataset[index]` 取样——这正是评估不需要 `start_index` 机制时最省事的方案。

**③ 调用点与种子接线**

[scripts/train.py:81-83](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L81-L83)：入口先把 `global_train_batch_size` 换算成 `device_train_batch_size`；第 132 行 `train_loader = build_train_dataloader(cfg)` 完成装配。种子链路：tiny 配置顶层 `seed: 6198`（[configs/tiny/OLMo-20M.yaml:2](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L2)）→ `DataConfig.seed=None` 时退回它 → 传给 `IterableDataset(seed=...)` → 编进 `PCG64(seed+epoch)`。

**④ 重放工具 `scripts/run_dataloader.py`**

[scripts/run_dataloader.py:98](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/run_dataloader.py#L98)：脚本自建一个单进程 gloo 进程组（`world_size=1`），不需要 `torchrun`。第 26-31 行把 `device_train_batch_size` 直接设为 `global_train_batch_size`、`num_workers` 固定为 4。第 37-54 行手工组装 `DataLoader(IterableDataset(...), collate_fn=DataCollator(...))`——等于「不带训练的数据加载回归测试」；注意第 41 行它把 `seed + epoch` 直接作为 seed 传入（`IterableDataset` 内部再做 `seed+epoch` 时 epoch 为 0，两种写法殊途同归）。第 60-80 行把每个 batch 的每个字段（`input_ids`、`index`……）累积进 `name_to_batches`，**每满 1000 个 batch** 落盘为 `{name}-{起始批号:07d}-{结束批号:07d}.npy`（第 74-80 行）——不满 1000 的尾批不会写出文件，重放小数据集时要留意这一点。第 64 行还有个隐藏约束：`assert source_t.max() <= 2**16`，即该脚本假定 token id 装得进 uint16（与默认 `memmap_dtype: uint16` 对应），大词表 uint32 数据不能用这个脚本原样重放。

#### 4.3.4 代码实践

**实践目标**：用真实配置跑一次「数据重放」，观察 tiny 配置产出的批次形状；同时理解 `run_dataloader.py` 的行为边界。

**操作步骤**：

1. tiny 配置的 `data.paths` 指向 S3（[configs/tiny/OLMo-20M.yaml:218-226](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L218-L226)）。本地实验先把配置拷一份、把 `data.paths` 列表整体替换为本地文件，并生成足够的数据（`chunk_size = max_sequence_length = 4096`，见 [configs/tiny/OLMo-20M.yaml:31](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L31)）：

   ```bash
   # 示例命令：生成 256 × 4096 个 token 的本地 uint16 数组
   python -c "
   import numpy as np
   tokens = np.random.RandomState(0).randint(0, 1000, size=256*4096).astype(np.uint16)
   tokens.tofile('/tmp/tiny-4096.npy')
   "
   cp configs/tiny/OLMo-20M.yaml /tmp/tiny-local.yaml
   # 编辑 /tmp/tiny-local.yaml：把 data.paths 整段替换为
   #   paths:
   #     - /tmp/tiny-4096.npy
   ```

2. tiny 配置的 `global_train_batch_size` 是 1024（[configs/tiny/OLMo-20M.yaml:81-82](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L81-L82)），单进程重放时每个 batch 就是 1024 个样本——256 个实例撑不满一个 batch。用命令行覆盖把它调小（`clean_opt` 会把 `--key=value` 转成 OmegaConf dotlist，见 u1-l4）：

   ```bash
   python scripts/run_dataloader.py /tmp/tiny-local.yaml -o /tmp/dl-out --global_train_batch_size=16
   ```

   注意 `-o` 是输出目录参数（脚本用 `argparse` 定义了 `-o` 与位置参数 `config_file`，见 [scripts/run_dataloader.py:87-89](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/run_dataloader.py#L87-L89)），不写 `-o` 会因为 `args.o` 为 `None` 而直接报错。

3. 观察批次形状：在上一步的 `/tmp/two_ranks.py` 基础上加几行，用与 `run_dataloader.py` 相同的组装方式（`DataLoader` + `DataCollator`）打印一个真实 batch：

   ```python
   # 示例代码（接在 two_ranks.py 之后）
   from torch.utils.data import DataLoader
   from olmo.config import PaddingDirection
   from olmo.data.collator import DataCollator

   loader = DataLoader(
       IterableDataset(ds, 8, world_size=2, rank=0, shuffle=False),
       batch_size=4,                                   # device_batch_size = 8 // 2
       collate_fn=DataCollator(pad_direction=PaddingDirection.right, pad_token_id=1),
   )
   batch = next(iter(loader))
   print(batch["input_ids"].shape)    # torch.Size([4, 16]) = (device_batch_size, chunk_size)
   print(batch["index"].tolist())     # [0, 2, 4, 6] —— collator 保留了 index 字段
   ```

**需要观察的现象**：
- 步骤 2 中 tqdm 进度条恰好迭代 16 次（256 个实例 ÷ 每批 16 个，`drop_last=true` 且整除无剩余）；
- `/tmp/dl-out` 目录**保持为空**——因为脚本只在攒满 1000 个 batch 时落盘（[scripts/run_dataloader.py:74-80](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/run_dataloader.py#L74-L80)），16 < 1000，尾批不写出。想看到文件，需要把数据加大到 ≥ 1000 × 16 个实例再跑（约 1000 × 16 × 4096 个 token ≈ 131 MB 的 uint16 文件）；
- 步骤 3 打印 `(4, 16)` 与 `[0, 2, 4, 6]`——若换成 tiny 真实参数，形状应为 `(16, 4096)`（`global_train_batch_size=16` 单进程时 device batch = 16，序列长 = `max_sequence_length` = 4096）。

**预期结果**：以上数值均由配置与代码路径唯一确定；步骤 2 的 S3 版本（不替换 paths 直接用原配置）会真实下载数据文件，代价较大，若网络受限会下载失败——此时报错发生在 `MemMapDataset` 构造/首次访问阶段（u1-l3 已分析过）。本地完整运行结果**待本地验证**。

#### 4.3.5 小练习与答案

**练习 1**：为什么训练线的 `shuffle=True` 硬编码，而评估线的 `shuffle` 是参数（默认 `True`）？

**答案**：训练必须打乱——语言模型预训练数据若按原顺序（往往同类文档聚簇）训练会伤泛化；因此 [olmo/data/__init__.py:161](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L161) 直接写死。评估算的是固定数据子集上的指标，打乱与否不影响数值（只影响批次内组成），所以留了参数（[olmo/data/__init__.py:92-97](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L92-L97)），下游评估调用时常以 `shuffle=False` 传入以保证确定性。

**练习 2**：`build_train_dataloader` 里 `barrier()`（[olmo/data/__init__.py:168](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/__init__.py#L168)）删掉会怎样？

**答案**：非 0 号 rank 可能赶在 0 号 rank 写完 `global_indices.npy` 之前就进入 `__iter__` 去读该文件——文件尚不存在或不完整，读到的顺序错误甚至直接 `FileNotFoundError`。多机上还叠加 NFS 写可见性延迟的问题。`barrier()` 强制所有 rank 等 0 号写完（[olmo/data/iterable_dataset.py:89](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L89) 已同步过一次，装配线这里再次同步是双保险）。

**练习 3**：评估数据集只有 3 个样本、`world_size=4`、`drop_last=True`，`build_eval_dataloader` 会发生什么？

**答案**：第 102-104 行收紧逻辑算出 `samples_per_device = 3 // 4 = 0`，`batch_size = min(batch_size, 0) = 0`，随后 `assert batch_size > 0` 失败，抛出「dataset ... is too small」——这是刻意的快速失败，避免评估循环静默产出错误指标。

## 5. 综合实践

**任务：把本讲三个模块串成一次「崩溃-重启」全真演练。**

场景：单机模拟 `world_size=2` 的训练。数据用 `MemMapDataset`（256 个实例），训练每步消耗一个全局批（16 个样本：每 rank 8 个）。跑到第 3 步后「崩溃」，用与 Trainer 相同的机制（checkpoint 里只存 `global_train_examples_seen_this_epoch`，重启时换算成 `start_index`）恢复，验证数据流严格衔接。

（以下为示例代码，保存为 `/tmp/restart_drill.py`）

```python
# 示例代码
import numpy as np
from olmo.data import IterableDataset
from olmo.data.memmap_dataset import MemMapDataset

SEED, GLOBAL_BS, WORLD = 42, 16, 2
DEVICE_BS = GLOBAL_BS // WORLD          # 8

tokens = np.random.RandomState(0).randint(0, 1000, size=4096).astype(np.uint16)
tokens.tofile("/tmp/tiny-tokens.npy")
ds = MemMapDataset("/tmp/tiny-tokens.npy", chunk_size=16)     # 256 个实例

def run(rank, start_index=0, steps=None):
    """模拟一个 rank 顺序取数据，返回它依次看到的 index 流。"""
    it = IterableDataset(ds, GLOBAL_BS, seed=SEED, epoch=0, world_size=WORLD,
                         rank=rank, start_index=start_index, num_threads=0)
    seen = [x["index"] for x in it]
    return seen[: steps * DEVICE_BS] if steps else seen

# ── 阶段 1：不中断的完整运行（基准）──
full = {rank: run(rank) for rank in range(WORLD)}
assert sorted(full[0] + full[1]) == list(range(256))           # 合并 = 全集

# ── 阶段 2：跑 3 步后崩溃，只留下「已见样本数」──
steps_done = 3
examples_seen = steps_done * GLOBAL_BS                        # Trainer 累计的就是它
partial = {rank: run(rank, steps=steps_done) for rank in range(WORLD)}
for rank in range(WORLD):
    assert partial[rank] == full[rank][: steps_done * DEVICE_BS]

# ── 阶段 3：以 start_index = examples_seen 重启，验证续上 ──
restarted = {rank: run(rank, start_index=examples_seen) for rank in range(WORLD)}
for rank in range(WORLD):
    assert restarted[rank] == full[rank][steps_done * DEVICE_BS:], \
        f"rank {rank} 重启后数据流与连续版不一致！"
    # 同时验证：两段拼接 == 连续版
    assert partial[rank] + restarted[rank] == full[rank]

print("崩溃-重启演练通过：partial + restart == full ✔")
```

**验收标准**：
1. 三组断言全部通过——特别是最后一组：**「崩溃前已见 + 重启后所见」逐元素等于「从未崩溃」的序列**；
2. 能说出每个数字的来源：`examples_seen = 3 × 16`（[olmo/train.py:1211](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1211) 的累加方式）、`start_index=48` 对应 [olmo/train.py:403-406](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L403-L406) 的赋值、`DEVICE_BS=8` 对应 `global_batch_size // world_size`（[olmo/data/iterable_dataset.py:67-68](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L67-L68)）。
3. **待本地验证**：示例中 `MemMapDataset` 每个样本是 16 个 token 的 dict，`run()` 一次完整迭代 256 个样本，单机 CPU 几秒内可完成；若你的环境没有 GPU 也没关系——本演练**完全不需要 GPU**，这正是本讲所有机制可以在笔记本上做实验的原因。

**进阶方向（选做）**：给 `run()` 传 `work_dir`，确认 `global_indices.npy` 被创建（可检查其大小应为 `total_size × 4` 字节，因为 dtype 是 `uint32`，见 [olmo/data/iterable_dataset.py:82-84](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L82-L84)），再比较两个 `IterableDataset` 实例（一个从文件读、一个现算）产出的顺序是否一致。

## 6. 本讲小结

- **顺序即函数**：全局数据顺序由 \( \text{PCG64}(\text{seed} + \text{epoch}) \) 对 \( 0..N-1 \) 的一个固定排列完全决定（[olmo/data/iterable_dataset.py:91-114](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L91-L114)）。不存顺序、只存参数，重启后重算即得逐字节一致的流。
- **四级切分保序不重不漏**：`max_examples`/`start_index` 全局截断 → `indices[rank::world_size]` 跨步切 rank → 按「整批」轮转切 DataLoader worker → 线程交错 + `roundrobin` 还原（[olmo/data/iterable_dataset.py:127-182](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L127-L182)、[olmo/util.py:838-853](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L838-L853)）。
- **断点续训的契约**：`start_index` 必须是 `global_batch_size` 的整数倍，且在 rank 切片之前截断；Trainer 把每步累加的 `global_train_examples_seen_this_epoch` 存进 checkpoint，恢复时一秒换算回 `start_index`（[olmo/train.py:403-406](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L403-L406)）。
- **work_dir 物化全局顺序**：`fs_local_rank==0` 把洗牌索引写进 `global_indices.npy`（uint32 memmap），其余 rank/worker 共享只读视图——大数据集上省 CPU 且保证所有进程看到严格一致的顺序。
- **两条装配线、两种哲学**：训练用 `IterableDataset`（可打乱、可重启、`shuffle=True` 硬编码、`work_dir` 保护、元数据默认不带）；评估用 map-style `DistributedSampler`（简单直接、batch_size 自动收紧、元数据必带）。
- **每个 batch 都带 index 字段**：`_get_dataset_item` 注入原始数据集编号（[olmo/data/iterable_dataset.py:184-191](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py#L184-L191)），collator 会把它叠成张量——训练数据可全程审计、可离线重放（`run_dataloader.py` 正是干这个的）。

## 7. 下一步学习建议

- **下一讲 u2-l5（Collator 与自定义数据集扩展点）**：本讲多次把 `DataCollator` 当黑盒——batch 里 `input_ids`/`attention_mask`/`index`/`label_mask` 等字段是谁拼的？不等长样本怎么左右填充？通过 `custom_dataset` 配置用字符串路径动态导入自定义 Dataset 和 collate 函数的机制也将在下一讲展开。
- **向后看（u4 训练主循环）**：`build_train_dataloader` 返回的 loader 会被 `Trainer.fit()` 消费，`global_train_examples_seen_this_epoch` 的累加、eval_interval 的触发都在那条主线上；学完 u2 剩余两讲再读 `olmo/train.py` 的 fit 循环会非常顺。
- **延伸阅读（选做）**：对照 PyTorch 官方 `torch.utils.data.DistributedSampler` 的源码与文档，看 OLMo 把它的 `indices[rank::world_size]` + padding 逻辑移植成 iterable 版本时保留了什么、改掉了什么（本类注释里明说「Adapted from PyTorch's DistributedSampler」）；官方行为基准全部沉淀在 [tests/data/iterable_dataset_test.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/data/iterable_dataset_test.py)，值得逐条断言精读。
