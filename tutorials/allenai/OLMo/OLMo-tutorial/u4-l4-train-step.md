# train_step：梯度裁剪、学习率更新与指标收集

## 1. 本讲目标

学完本讲，你应该能够：

1. 完整走读 `Trainer.train_step()`，说出从 `zero_grad` 到 `optim.step()`、再到返回指标字典的每一站；
2. 解释 `dist.reduce` 如何把各 rank 的本地 loss 聚合成全局平均 loss，以及为什么 reduce 之后还要除以 `world_size`；
3. 读懂 `clip_grads_and_collect_metrics` 的「本地统计 → 跨 rank 归约 → 执行裁剪」三段式实现，并区分 `max_grad_norm`（固定阈值）与 `max_grad_norm_ratio`（自适应阈值）两种裁剪模式；
4. 掌握 `scheduler_current` / `scheduler_max` 如何驱动每一步的 `lr` 与 `max_grad_norm` 更新，包括裁剪阈值「滞后一步生效」的时序细节；
5. 说出 `train/CrossEntropyLoss`、`train/Perplexity`、`optim/total_grad_norm` 等指标的来源、收集频率，并理解 NaN loss 的 fail-loudly（宁可崩溃也不带病更新）处理。

## 2. 前置知识

本讲是 u4-l3 的直接续篇：u4-l3 已经讲清 `train_batch` 如何把一个 batch 切成微批次、算出按 token 数归一化的损失并完成 `backward`。本讲从「梯度已经攒好」讲起，覆盖 `train_step` 的后半程。还需要以下基础概念：

- **梯度范数与梯度裁剪**：把模型所有参数的梯度 \(g_1, \dots, g_P\) 拼成一个大向量 \(g\)，它的 L2 范数 \(\|g\|_2\) 就是「全局梯度范数」——衡量这一步更新有多猛烈。大 batch、深网络的训练里偶尔会出现 loss spike（损失突然飙升），伴随梯度爆炸；裁剪（clipping）就是当 \(\|g\|_2\) 超过阈值时，把整个梯度向量按比例缩短，防止单步坏梯度毁掉训练。
- **loss 是本地的，梯度是全局的**：分布式训练里每个 rank 只持有自己那份 batch，所以 `ce_batch_loss` 张量天然是「本 rank 的平均损失」；但 DDP 在 backward 时会自动对梯度做跨 rank 平均、FSDP 会 reduce-scatter，所以**梯度不需要 train_step 再做任何通信**。想让日志里的 loss 变成「全局平均」，必须显式通信——这正是 `dist.reduce` 一行代码的职责。
- **指数移动平均（EMA）**：用 \(\bar{n} \leftarrow \bar{n} + (1-\beta)(x - \bar{n})\) 平滑一个随时间波动的量。自适应裁剪模式用它跟踪每个参数「历史上正常的梯度范数」，以此作为裁剪基准。
- **param_groups**：PyTorch 优化器把参数分成若干组，每组是一个普通的 dict，`lr`、`weight_decay` 等超参就存在组里，**每一步都可以直接改写**。OLMo 正是利用这一点，每步手动向组里写入新的 `lr` 和 `max_grad_norm`（见 [olmo/train.py:47](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L47)：`Scheduler` 是 OLMo 自定义类，来自 `olmo.optim`，不是 `torch.optim.lr_scheduler`）。
- **rank 与 world_size**：rank 是进程编号（0 到 W−1），world_size W 是进程总数，承接 u1-l3 引入的概念。

## 3. 本讲源码地图

| 文件 | 角色 | 本讲关注点 |
|---|---|---|
| [olmo/train.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py) | Trainer 与训练循环 | `train_step` 主体、`fit` 中的调用点、`scheduler_current/max`、`should_log_optim_metrics_this_step`、`LRMonitor`、指标日志出口 |
| [olmo/optim.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py) | 优化器与调度器 | `Optimizer` 基类的 `clip_grads_and_collect_metrics` 与两个裁剪函数、`Scheduler` 抽象、`get_param_groups` / `build_optimizer` |
| [olmo/config.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py) | 配置 schema | `max_grad_norm` / `max_grad_norm_ratio` 字段、`SchedulerConfig` 的 `grad_clip_warmup_*` |
| [olmo/torch_util.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py) | 分布式工具 | `is_distributed`、`get_world_size`、`SingleAccelerator.process_group` |
| [configs/tiny/OLMo-20M.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml) / [configs/official-0724/OLMo-7B-0424.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0724/OLMo-7B-0424.yaml) | 真实配置 | 裁剪参数与 grad clip 预热的实际取值 |
| [conftest.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/conftest.py) | 测试夹具 | 本讲实践脚本借用它的小模型参数 |

## 4. 核心概念与源码讲解

### 4.1 train_step：一步优化的总指挥

#### 4.1.1 概念说明

`train_step` 是 `fit()` 主循环每个 batch 调用一次的方法，它把「一个 batch 的梯度」加工成「一次参数更新 + 一份指标字典」，是 u4-l2 所述八道关卡中的核心一站。u4-l3 讲了它的前半程（`train_batch`：微批次切分、前向、反向）；本讲讲后半程：loss 聚合、梯度裁剪、学习率更新、参数更新、NaN 检测与指标汇总。

它身上体现了三个值得学习的工程设计：

1. **能省的通信绝不浪费**：跨 rank 的 loss 聚合只在真正要写日志的步才做；
2. **计算与通信合批**：裁剪所需的范数统计和逐参数指标共用一次归约；
3. **宁可崩溃也不带病训练**：NaN 检测直接抛 `ValueError`，把问题暴露在发生的第一步。

#### 4.1.2 核心流程

一次 `train_step(batch)` 的完整时序：

```text
fit() 记账：global_step += 1, tokens_seen += …     ← 在 train_step 之前！
    │
train_step(batch, reduce_global_loss=是否日志步)
    ├─ 1. 写数据索引审计文件（可选）
    ├─ 2. 记录被 instance_mask 跳过的样本数
    ├─ 3. optim.zero_grad(set_to_none=True)
    ├─ 4. batch 搬到训练设备
    ├─ 5. train_batch(batch)：微批次循环 前向→loss→backward（u4-l3）
    ├─ 6. [仅日志步] dist.reduce 各 rank loss 到 rank 0，再除以 world_size
    ├─ 7. clip_grads_and_collect_metrics：算全局范数 → 裁剪 → 收集指标
    ├─ 8. 按调度器重写每个参数组的 lr 与裁剪阈值
    ├─ 9. optim.step()：真正更新参数
    ├─ 10. NaN 检测（在 step 之后！），失败则抛 ValueError
    ├─ 11. 汇总 train/* 与 optim/* 指标
    └─ 12. [仅日志步] 收集优化器特有的后置指标
    → 返回 Dict[str, float]
```

其中第 6 步的数学含义：设第 \(r\) 个 rank 的本地平均损失为 \(\ell_r\)（u4-l3 已证：每个 rank 的 `ce_batch_loss` 是「本 rank batch 的 CE 总和 / 本 rank batch 的 token 数」），world size 为 \(W\)，则 rank 0 上最终得到

\[ \text{全局平均 loss} = \frac{1}{W}\sum_{r=0}^{W-1} \ell_r \]

`dist.reduce(..., 0)` 做的是求和（PyTorch 默认 `op=ReduceOp.SUM`，且只把结果写到目标进程 rank 0），紧随其后的 `div_(world_size)` 才把它变成平均值。当各 rank 的 batch 大小一致时（`fit` 里有断言保证，见 [olmo/train.py:1206-1208](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1206-L1208)），这个值恰好等于「全局 batch 的每 token 平均 CE」——与 DDP 平均后的梯度在语义上配套。

注意第 6 步有一个前提：**梯度不需要再除以任何东西**。DDP 的梯度 all-reduce、FSDP 的 reduce-scatter 已经是「平均」语义，所以第 7 步裁剪时拿到的梯度天然是全局平均梯度；第 6 步的通信只是为了得到一个可写进日志的全局标量。

#### 4.1.3 源码精读

先看调用点。`fit()` 在调用 `train_step` **之前**先完成记账，并决定本步是否做全局 loss 归约——依据是 `should_log_this_step()`（`console_log_interval` 或 `wandb.log_interval` 是否整除当前步）：

来源：[olmo/train.py:1206-1226](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1206-L1226)。这段代码先校验每个 rank 的 batch 形状一致，然后自增 `global_step` 与 `global_train_tokens_seen`，最后以 `reduce_global_loss=should_log_this_step` 调用 `train_step`。

```python
batch_size, seq_len = batch["input_ids"].shape
assert seq_len == self.cfg.model.max_sequence_length
assert batch_size == self.cfg.device_train_batch_size
global_batch_size = batch_size * get_world_size()  # assumes batch size equal across ranks
self.global_step += 1
...
should_log_this_step = self.should_log_this_step()
metrics = self.train_step(batch, reduce_global_loss=should_log_this_step)
```

三个关键推论：

- `global_step += 1` 在前 → `train_step` 内部读到的 `scheduler_current` 反映的是**当前正在执行**的步；
- 非日志步不做 loss 通信 → 省下一次跨 rank reduce；反正非日志步的 loss 也没人消费；
- 凡是被真正记录的 loss，一定经过了全局平均（日志步必然开了 `reduce_global_loss`）。

`should_log_this_step` 的实现在 [olmo/train.py:1003-1009](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1003-L1009)，就是分别对 `console_log_interval` 和 `wandb.log_interval` 取模判断。

再看 `train_step` 主体，位于 [olmo/train.py:832-912](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L832-L912)。逐段来看：

**清场与准备**（[olmo/train.py:833-848](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L833-L848)）：这段代码先把本步 batch 的样本索引写进审计文件（承接 u2-l4 的 `index` 字段，`indices_file` 默认为 None、由外部打开），再统计被 `instance_mask` 跳过的样本数（承接 u2-l2 的实例过滤），然后 `zero_grad(set_to_none=True)` 清梯度——`set_to_none=True` 把 `.grad` 直接置为 None 而不是清零张量，省内存，也避免上一步的残留梯度混入。

```python
if self.indices_file is not None and "index" in batch:
    indices = "\t".join(str(int(i)) for i in batch["index"])
    self.indices_file.write(f"{self.global_step}\t{indices}\n")
if (instance_mask := batch.get("instance_mask")) is not None:
    metrics["train/masked_instances_local_rank"] = (~instance_mask).sum().item()
# Zero-gradients.
self.optim.zero_grad(set_to_none=True)
# Move tensors to the right device.
batch = move_to_device(batch, self.device)
```

**前向反向**（[olmo/train.py:850-851](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L850-L851)）：一行调用 u4-l3 精读过的 `train_batch`，返回本 rank 的 `ce_batch_loss`（可能还有 z_loss）。

**跨 rank 聚合 loss**（[olmo/train.py:853-859](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L853-L859)）：这段代码把各 rank 的本地平均 CE 求和送到 rank 0，再除以 world_size 得到全局平均；z_loss 同样处理。

```python
if reduce_global_loss:
    dist.reduce(ce_batch_loss, 0)
    ce_batch_loss.div_(get_world_size())
    if z_batch_loss is not None:
        dist.reduce(z_batch_loss, 0)
        z_batch_loss.div_(get_world_size())
```

三个值得咀嚼的细节：

1. **为什么用 `reduce` 而不是 `all_reduce`**：日志只从 rank 0 写（控制台与 W&B 都是），其他 rank 不需要这个值。`reduce` 只写目标进程，比 `all_reduce` 通信量减半。
2. **为什么除以 `world_size` 有意义**：reduce 得到的是「各 rank 平均损失**之和**」\(\sum_r \ell_r\)，除以 W 才是「各 rank 平均损失的**平均**」。
3. **没有传 `group` 参数**：`dist.reduce` 作用于全局默认进程组。对比第 7 步的裁剪把 `process_group` 传给了 `clip_grads_and_collect_metrics`（用于 HYBRID_SHARD 场景在分片子组内归约），loss 聚合则永远是全局的。

（补充一个诚实的边角：按 PyTorch 语义，非目标 rank 在 `reduce` 之后张量内容是未定义的，实践实现里通常仍是本地值；随后 `div_` 只会把它除以 W。但代码只消费 rank 0 上的结果——`fit` 里非 rank 0 只打印步数表头，见 [olmo/train.py:1238-1245](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1238-L1245)，所以未定义值无人在意。）

**后续步骤的预告**：第 7～12 步分别展开为 4.2、4.3、4.4 节。

#### 4.1.4 代码实践

**实践目标**：不运行任何代码，仅凭源码把 `train_step` 的执行时序内化成一张可复述的清单，并搞清「通信」和「同步」分别发生在哪几行——这是读懂后续三节源码的地图。

**操作步骤**：

1. 打开 [olmo/train.py:832-912](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L832-L912)，对照 4.1.2 的流程图给每一行标注它属于哪个阶段；
2. 用三种颜色/记号分别标出：①涉及跨 rank 通信的行（`dist.reduce`、`clip_grads_and_collect_metrics` 内部）、②涉及 host-device 同步的行（`.item()`、`torch.isnan(标量张量)` 这类把 GPU 数据拉回 CPU 的调用）、③纯计算行；
3. 回答三个问题（答案见下方练习）：
   - 非日志步的 `train/CrossEntropyLoss` 是全局值还是本 rank 本地值？
   - NaN 检测为什么放在 `optim.step()` 之后？
   - `move_to_device` 为什么在 `zero_grad` 之后才调用？

**需要观察的现象**：你会发现自己标注的 ②类调用全部集中在函数尾部（第 10～11 阶段），前面的计算行一条同步都没有——这正是源码注释里「wait until the last moment」的含义。

**预期结果**：得到一张 12 个阶段、约 80 行的标注清单。它是 4.2～4.4 节的阅读底图。

#### 4.1.5 小练习与答案

**练习 1**：`dist.reduce(ce_batch_loss, 0)` 之后为什么还要 `div_(get_world_size())`？不除会怎样？

**答案**：reduce 做的是**求和**，得到 \(\sum_r \ell_r\)（各 rank 本地平均损失之和），不除就是 W 倍偏大的值。除以 W 后才是「各 rank 平均损失的平均」；由于各 rank batch 等大（fit 中有断言），它等于全局 batch 的每 token 平均 CE，与 DDP 平均后的梯度语义配套。

**练习 2**：非日志步的 `train/CrossEntropyLoss` 是什么值？

**答案**：本 rank 的本地值。因为 `reduce_global_loss=False` 时完全跳过 reduce，`cur_train_loss = ce_batch_loss.item()` 记录的是本地平均损失。但这没有危害：非日志步的 metrics 没有任何出口（控制台与 W&B 都只在日志步消费）。

**练习 3**：NaN 检测为什么放在 `optim.step()` 之后，而不是 backward 之后、step 之前？

**答案**：性能取舍。`torch.isnan(张量)` 与 `.item()` 都会触发 host-device 同步，把异步执行的 CUDA 流「拽停」。源码注释（[olmo/train.py:889-890](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L889-L890)）明确说这涉及一堆同步、「所以放到最后一刻才做」。代价是：NaN 步的参数更新已经发生——这是「崩溃前多走一步坏更新」与「每步多付一次同步」之间的取舍，OLMo 选了前者，靠 u6-l3 将讲到的 `reset_optimizer_state` 在重启时清理被污染的优化器状态。

### 4.2 梯度裁剪：clip_grads_and_collect_metrics 的两种模式

#### 4.2.1 概念说明

梯度裁剪是数值稳定性的最后一道闸门：loss spike 期间梯度范数可能瞬间放大几十倍，若放任这一步照常更新，参数可能被推到无法恢复的坏区域。OLMo 在 `Optimizer` 基类里实现了自己的裁剪，而不是直接用 `torch.nn.utils.clip_grad_norm_`，原因有三：

1. **裁剪与指标收集融合**：反正裁剪前必须算全局范数，顺手把每个参数的 min/max/avg/norm 一并收集进 W&B 日志，避免第二次遍历；
2. **支持 FSDP 分片参数**：分片参数在单个 rank 上只有局部梯度，全局范数必须跨 rank 归约才能得到，原生 `clip_grad_norm_` 不处理这个；
3. **按参数组设置不同模式**：每个 param group 独立决定裁剪方式，且支持两种模式（见下）。

两种裁剪模式（配置字段见 [olmo/config.py:1182-1191](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1182-L1191)）：

- **固定阈值 `max_grad_norm`**：全局梯度范数超过 M 就整体缩放到 M。tiny 与所有官方配置都设 `max_grad_norm: 1.0`（如 [configs/tiny/OLMo-20M.yaml:89-90](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L89-L90)）。
- **自适应比例 `max_grad_norm_ratio`**：不用常数阈值，而是允许每个参数的梯度范数不超过其**历史范数 EMA 的 ρ 倍**（\(\rho\) 即 ratio）。配置 docstring 明确写了优先级：**ratio 设置时优先于 `max_grad_norm`**。

自适应模式的直觉：训练中后期梯度范数会随 loss 下降而自然变化，固定阈值要么形同虚设、要么误伤正常步；用「相对自身历史的倍数」做上限，能自动适应不同训练阶段的尺度。

#### 4.2.2 核心流程

`clip_grads_and_collect_metrics` 是三段式流水线：

```text
part 1  本地统计：遍历每个参数组、每个参数，
        计算 grad 的 L2 范数（必需）；日志步再加算 min/max/sum
part 2  跨 rank 归约：分片参数 → all_reduce 范数平方；
        非分片/单进程 → 直接本地汇总
        产出 total_grad_norm（clip 前的全局范数）
part 3  执行裁剪：每个组先查 max_grad_norm_ratio（自适应），
        再查 max_grad_norm（固定），都没设则跳过
```

数学上，全局梯度范数是对所有参数范数平方求和再开方：

\[ \|g\|_2 = \sqrt{\sum_{i=1}^{P} \|g_i\|_2^2} \]

FSDP 分片下依然成立：参数 \(i\) 被切成各 rank 的局部分片，\(\sum_{\text{rank}} \|g_{i,\text{local}}\|_2^2 = \|g_i\|_2^2\)，所以先算本地范数平方、`all_reduce` 求和、再开方，得到的正是「把所有参数的完整梯度拼起来」的全局范数——这就是 part 2 的通信为什么用 SUM 归约**平方**、part 3 开方前先求和的原因。

固定裁剪对整个参数组的梯度统一缩放：

\[ \hat g = g \cdot \min\!\left(1,\ \frac{M}{\|g\|_2 + 10^{-6}}\right) \]

自适应裁剪对**每个参数单独**执行，阈值跟随历史：

\[ M_p^{(t)} = \rho \cdot \bar{n}_p^{(t)}, \qquad \hat g_p = g_p \cdot \min\!\left(1,\ \frac{M_p^{(t)}}{\|g_p\|_2 + 10^{-6}}\right) \]

\[ \bar{n}_p^{(t+1)} = \bar{n}_p^{(t)} + (1-\beta)\left(\|\hat g_p\|_2 - \bar{n}_p^{(t)}\right) \]

其中 \(\beta = \max(\beta_1, \beta_2)\)（AdamW/Lion 的动量系数取较大者）。注意 EMA 用**裁剪后**的范数更新——偶尔的 spike 被裁掉后不会抬高基线，防止「一次爆炸、步步误伤」。

#### 4.2.3 源码精读

**入口与签名**：[olmo/optim.py:48-59](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L48-L59)。这段代码定义了裁剪入口：裁剪所有带 `max_grad_norm` 字段的参数组，同时收集每个参数及其梯度的指标；`collect_param_metrics` 决定是否收集逐参数详细指标（范数永远收集，因为裁剪需要）。

```python
@torch.no_grad()
def clip_grads_and_collect_metrics(
    self,
    global_step: int,
    collect_param_metrics: bool = True,
    process_group: Optional[dist.ProcessGroup] = None,
    device: Optional[torch.device] = None,
) -> Dict[str, torch.Tensor]:
    """
    Clips gradients for every group that has the field `max_grad_norm`.
    At the same time collect metrics for each parameter and its gradient.
    """
```

**part 1：本地统计**：[olmo/optim.py:92-121](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L92-L121)。这段代码按「参数名-参数」对遍历每个组（参数名来自 `get_param_groups` 写入的 `param_names` 字段，顺序在各 rank 间一致——文件开头的 NOTE 解释了为什么可以依赖这个顺序），对每个有梯度的参数算 L2 范数（转 float32 防精度损失）；`collect_param_metrics=True` 时再补算绝对值 min/max、sum、元素数。FSDP 下某参数在本 rank 可能是空分片（`p.grad is None` 或 `numel()==0`），走 else 分支用 0/inf 占位，保证各 rank 的统计向量长度一致、才能一次归约。

```python
for group in self.param_groups:
    for name, p in zip(group["param_names"], group["params"]):
        name = self._clean_param_name(name)
        # Always need to collect the norm of gradients for clipping, even if we're not collecting
        # other metrics.
        tensors: List[Optional[torch.Tensor]] = [p.grad]
        prefixes: List[str] = [f"grad/{name}"]
        ...
        if x is not None and x.numel() > 0:
            ...
            per_param_norm_metrics.append(
                torch.linalg.vector_norm(x, 2.0, dtype=torch.float32).unsqueeze(0)
            )
```

**part 2：跨 rank 归约**：[olmo/optim.py:154-205](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L154-L205)。这段代码先判断是否有参数组被 FSDP 分片（`sharded` 字段）；分片时进入分布式分支——min/max 指标只需 rank 0 有（`dist.reduce`），但**范数平方必须 `all_reduce`**，源码注释说得非常清楚：每个 rank 都要拿到正确的范数，才能对本地分片执行完全一致的裁剪，否则各 rank 的梯度会不一致。sums/norms/numels 拼成一个张量做**一次** `all_reduce`（合批通信）。非分片/单进程则走 else 分支本地汇总。

```python
if is_distributed() and param_group_sharded:
    # Reduce metrics across all ranks. Note that we can use a `reduce` for most cases
    # instead of an `all_reduce`, but we need `all_reduce` for norms so that all ranks
    # get the right value for gradient norms so they can clip correctly.
    ...
    all_norms = torch.cat(per_param_norm_metrics).to(device) ** 2.0
    ...
    dist.all_reduce(all_sums_norms_numels, op=dist.ReduceOp.SUM, group=process_group)
    ...
    total_grad_norm = (all_norms * grad_norm_metric_mask).sum() ** 0.5
else:
    total_grad_norm = (
        torch.cat([m for m, n in zip(per_param_norm_metrics, per_param_norm_metric_names)
                   if is_grad_norm_metric(n)]) ** 2.0
    ).sum() ** 0.5
```

归约结果汇入 `all_metrics` 字典并附上 `total_grad_norm`，见 [olmo/optim.py:209-221](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L209-L221)。注意这个 `total_grad_norm` 是 **clip 之前**的全局范数——part 2 在 part 3 之前执行。

**part 3：执行裁剪**：[olmo/optim.py:226-243](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L226-L243)。这段代码体现优先级：先查 `max_grad_norm_ratio`（自适应），有则走 `_do_adaptive_clipping`；否则查 `max_grad_norm`（固定）走 `_do_global_fixed_clipping`；都没设就不裁剪。同时统计「本应参与裁剪的参数数」与「实际被裁剪的参数数」，算出 `clipping_rate` 指标（[olmo/optim.py:244-249](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L244-L249)）。

```python
for group in self.param_groups:
    if (max_norm_ratio := group.get("max_grad_norm_ratio")) is not None:
        num_clipped = self._do_adaptive_clipping(group, max_norm_ratio, global_step, all_metrics, ...)
    elif (max_norm := group.get("max_grad_norm")) is not None:
        num_clipped = self._do_global_fixed_clipping(group, max_norm, all_metrics, ...)
    else:
        continue  # No clipping needed.
```

**固定裁剪实现**：[olmo/optim.py:322-352](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L322-L352)。这段代码用全局范数算缩放系数，`+1e-6` 防除零，`clamp(max=1.0)` 保证范数不超标时不缩放；然后对组内所有参数乘上这个系数。源码注释点出一个精妙的性能细节：系数为 1 时乘法本身无意义，但写成乘法可以避免 `if clip_coef < 1` 判断引发的 host-device 同步。

```python
total_grad_norm = all_metrics["total_grad_norm"]
clip_coef = max_norm / (total_grad_norm.to(device) + 1e-6)
clip_coef_clamped = torch.clamp(clip_coef, max=1.0)
...
for p in group["params"]:
    if p.grad is not None:   # p.grad could be none for some ranks when using FSDP.
        p.grad.detach().mul_(clip_coef_clamped.to(p.grad.device, p.grad.dtype))
```

**自适应裁剪实现**：[olmo/optim.py:271-320](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L271-L320)。这段代码对每个参数独立维护 `grad_norm_exp_avg`（存在优化器 state 里）：用 `max(beta1, beta2)` 作为 EMA 平滑系数；首次遇到某参数时用**当前范数**初始化基准（所以第一步的裁剪系数约等于 ρ 本身）；`global_step > 1` 才把基准存进 state，注释解释了原因——部分优化器用 `len(state)` 判断是否初始化过，提前塞键会让它们误判；最后用 `lerp_` 以裁剪后的范数更新 EMA。

```python
beta1, beta2 = group["betas"]
beta = max(beta1, beta2)
...
state = self.state[p]
grad_norm_exp_avg = state.get("grad_norm_exp_avg")
if grad_norm_exp_avg is None:
    grad_norm_exp_avg = grad_norm.clone().to(device)
    if global_step > 1:          # 第 1 步不持久化，防止破坏依赖 len(state) 的优化器
        state["grad_norm_exp_avg"] = grad_norm_exp_avg

max_allowed_norm = max_norm_ratio * grad_norm_exp_avg
clip_coef = max_allowed_norm / (grad_norm + 1e-6)
clip_coef_clamped = torch.clamp(clip_coef, max=1.0)
if p.grad is not None:
    p.grad.detach().mul_(clip_coef_clamped.to(p.grad.device, p.grad.dtype))
# 用裁剪后的范数更新 EMA 基线
grad_norm_exp_avg.lerp_((grad_norm * clip_coef_clamped).to(grad_norm_exp_avg.device), 1 - beta)
```

**参数组从哪来**：[olmo/optim.py:829-908](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L829-L908) 的 `get_param_groups` 把参数分成 decay/no_decay 两组（细节在 u5-l2 展开），并给**每个组**写入 `sharded`、`max_grad_norm`、`max_grad_norm_ratio`、`param_names` 四个字段（[olmo/optim.py:833-838](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L833-L838)），这正是裁剪函数 `zip(group["param_names"], group["params"])` 能工作的前提。`build_optimizer`（[olmo/optim.py:942-965](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L942-L965)）据此构造 AdamW 或 LionW。

#### 4.2.4 代码实践

**实践目标**：绕开整套 Trainer，直接调用 `optim.clip_grads_and_collect_metrics`，在同一模型、同一 batch 上分别体验固定阈值（`max_grad_norm=1.0`）与自适应阈值（`max_grad_norm_ratio=0.8`）两种模式，验证「clip 前后全局梯度范数」的行为差异。

**操作步骤**：

1. 确认已按 u1-l1 安装项目（`pip install -e .[all]` 或 `pip install ai2-olmo`）；
2. 把下面的示例代码保存为仓库外的独立脚本（如 `/tmp/clip_demo.py`）并运行 `python /tmp/clip_demo.py`。

以下为**示例代码**（模型参数取自项目测试夹具 [conftest.py:43-55](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/conftest.py#L43-L55)，裁剪调用与 [olmo/train.py:863-869](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L863-L869) 完全同构）：

```python
import torch
from olmo.config import (InitFnType, ModelConfig, OptimizerConfig,
                         OptimizerType, SchedulerConfig, TrainConfig)
from olmo.model import OLMo
from olmo.optim import build_optimizer

torch.manual_seed(42)

model_cfg = ModelConfig(
    vocab_size=50257, eos_token_id=50256, pad_token_id=50256,
    d_model=128, n_heads=2, n_layers=3, max_sequence_length=128,
    init_fn=InitFnType.normal,
)
model = OLMo(model_cfg)

def make_batch():
    torch.manual_seed(123)          # 固定 batch，保证两次实验的梯度完全相同
    return {"input_ids": torch.randint(0, model_cfg.vocab_size, (2, 64))}

def grad_norm(optim):
    """手工计算 clip 前后的全局梯度范数：sqrt(所有参数梯度范数平方和)。"""
    sq = sum(p.grad.detach().pow(2).sum().item()
             for g in optim.param_groups for p in g["params"] if p.grad is not None)
    return sq ** 0.5

for clip_cfg in ({"max_grad_norm": 1.0, "max_grad_norm_ratio": None},
                 {"max_grad_norm": None, "max_grad_norm_ratio": 0.8}):
    train_cfg = TrainConfig(
        model=model_cfg,
        optimizer=OptimizerConfig(name=OptimizerType.adamw),
        scheduler=SchedulerConfig(),
        **clip_cfg,
    )
    optim = build_optimizer(train_cfg, model)
    model.zero_grad(set_to_none=True)

    # 前向 + 反向，制造一份真实梯度
    batch = make_batch()
    logits = model(input_ids=batch["input_ids"]).logits
    loss = torch.nn.functional.cross_entropy(
        logits[:, :-1].reshape(-1, logits.size(-1)),
        batch["input_ids"][:, 1:].reshape(-1),
    )
    loss.backward()

    before = grad_norm(optim)                              # clip 前（自算）
    metrics = optim.clip_grads_and_collect_metrics(       # train_step 里正是这一调用
        global_step=1, collect_param_metrics=True)
    reported = metrics["total_grad_norm"].item()           # clip 前（框架上报）
    after = grad_norm(optim)                              # clip 后（自算）

    print(f"配置: {clip_cfg}")
    print(f"  clip 前(自算)={before:.6f}  clip 前(框架)={reported:.6f}  clip 后={after:.6f}")
    print(f"  clipping_rate={metrics['clipping_rate'].item():.3f}")
    print(f"  指标示例: {[k for k in metrics if k.startswith('grad/')][:2]} ...")
```

**需要观察的现象**：

1. 第一组实验：clip 后范数应精确等于 1.0（前提是 clip 前范数明显大于 1，随机初始化模型通常满足）；`clipping_rate` 应为 1.0（整组参数都被缩放）；
2. 第二组实验：因为 `global_step=1` 时 EMA 基线尚未持久化（用当前范数初始化），裁剪系数约等于 0.8，clip 后范数 ≈ 0.8 × clip 前范数；
3. `total_grad_norm` 是 clip **前**的值，与你自算的 `before` 应一致（浮点误差内）；
4. `collect_param_metrics=True` 时返回字典很大（每个参数 4 类指标 × decay/no_decay 两组），真实训练里只在 W&B 日志步才这么干（见 4.4）。

**预期结果**：打印出两组「clip 前 / clip 后」范数，验证公式 \(\hat g = g \cdot \min(1, M/(\|g\|_2+10^{-6}))\) 的行为。具体数值**待本地验证**（取决于随机初始化的梯度大小）。

#### 4.2.5 小练习与答案

**练习 1**：part 2 里 min/max 指标用 `dist.reduce`（只有 rank 0 拿到结果），范数却必须 `all_reduce`，为什么？

**答案**：min/max 只是日志指标，只有 rank 0 写 W&B，reduce 即可；而范数要参与**每个 rank 上的裁剪计算**——每个 rank 都必须用同一个全局范数算出同一个缩放系数，才能保证各 rank 的梯度分片缩放后仍然一致。如果用 `reduce`，非 rank 0 会用错误的本地值裁剪，直接破坏数据并行的梯度一致性。

**练习 2**：`max_grad_norm_ratio=0.8` 时第一步训练会发生什么？之后呢？

**答案**：第一步时该参数的 `grad_norm_exp_avg` 尚不存在，代码用**当前梯度范数本身**初始化基准（[olmo/optim.py:291-292](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L291-L292)），于是 `max_allowed_norm = 0.8×当前范数`，裁剪系数 ≈ 0.8——**第一步无论范数多小都会被乘 0.8**。且因 `global_step=1` 不大于 1，这个基准不会存入 state；从第二步起基准才持久化并被 `lerp_` 持续更新。

**练习 3**：`+1e-6` 出现在两处裁剪系数的分母里，作用是什么？`clamp(max=1.0)` 又是什么语义？

**答案**：`1e-6` 防止梯度范数为 0 时除零产生 inf/NaN；`clamp(max=1.0)` 保证只在范数**超过**阈值时缩放——范数低于阈值时系数按公式会大于 1，clamp 后取 1，即「只裁不放大」。

### 4.3 调度器驱动的每步更新：lr 与裁剪阈值

#### 4.3.1 概念说明

PyTorch 的惯用做法是配一个 `torch.optim.lr_scheduler`，在每个 step 后调用 `scheduler.step()`。OLMo 没有用它：`Scheduler`（[olmo/optim.py:651](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L651)）是一个**无状态的纯函数对象**——`get_lr(initial_lr, step, max_steps)` 由调用方喂进度，不自己记进度。这样设计的好处：

1. 调度进度完全由 Trainer 的状态字段（`global_step` / `global_train_tokens_seen`）推导，checkpoint 保存了它们就等于保存了调度进度，恢复时无需重建任何调度器内部状态（承接 u4-l2 的 trainer_state_dict）；
2. 调度单位可以是 step 或 token（官方 OLMo-2 配置用 token），torch 原生调度器不提供这种抽象。

`train_step` 里每个参数组被写入三个键：`lr`、`max_grad_norm`、`max_grad_norm_ratio`。有一个值得在纸上推演的**时序细节**：

- `lr` 当步写入、当步就被 `optim.step()` 消费——无滞后；
- `max_grad_norm`/`max_grad_norm_ratio` 也是当步写入，但被消费是在**下一步的裁剪**里（4.2 的 part 3 读 `group["max_grad_norm"]`，而 part 3 在这三行赋值**之前**执行）——阈值滞后一步。第一步裁剪用的阈值来自 `get_param_groups` 写入的初始值（未经 warmup 缩放）。

此外调度器还支持**梯度裁剪预热**（`grad_clip_warmup_steps` / `grad_clip_warmup_factor`）：训练最初的一段进度内，裁剪阈值放大 factor 倍再逐步收回。直觉是：训练初期参数远离稳定区域、梯度天然偏大且波动剧烈，一开始就用严苛阈值会步步截断正常学习。

#### 4.3.2 核心流程

调度进度的两个只读属性（[olmo/train.py:304-320](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L304-L320)）按 `SchedulerUnits` 二选一：

| `scheduler.units` | `scheduler_current` | `scheduler_max` |
|---|---|---|
| `steps`（默认） | `global_step` | `max_steps` |
| `tokens` | `global_train_tokens_seen` | `max_tokens` |

以最常用的 `CosWithWarmup` 为例，lr 曲线分三段（`t_warmup` 记作 \(t_w\)，总进度 \(T\)，目标 lr \(\eta_0\)，终值系数 \(\alpha_f\)，warmup 起点 \(\eta_{w} = \text{warmup\_min\_lr}\)，缺省为 \(0.1\eta_0\)）：

\[ \eta(t) = \eta_w + (\eta_0 - \eta_w)\cdot\frac{t}{t_w} \quad (t < t_w), \qquad \eta(t) = \eta_{\min} + \frac{\eta_0-\eta_{\min}}{2}\left(1+\cos\frac{\pi(t-t_w)}{T-t_w}\right) \quad (t_w \le t < T), \qquad \eta(t) = \alpha_f\eta_0 \ (t \ge T) \]

裁剪阈值的调度则简单得多：

\[ M(t) = \begin{cases} f \cdot M_0 & \text{配置了预热且 } t \le \text{grad\_clip\_warmup\_steps} \\ M_0 & \text{否则} \end{cases} \]

其中 \(f\) 是 `grad_clip_warmup_factor`，\(M_0\) 是 `cfg.max_grad_norm` 或 `cfg.max_grad_norm_ratio`。`max_grad_norm` 和 `max_grad_norm_ratio` 走同一个函数 `_get_max_grad_norm_coeff`，所以两者都可被预热。

#### 4.3.3 源码精读

**train_step 里的三行赋值**：[olmo/train.py:871-884](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L871-L884)。这段代码遍历优化器的每个参数组，把调度器算出的 lr 与两个裁剪阈值写进组里；TODO 注释说明未来若想给不同组配不同的 lr/裁剪设置，应改传 `group["initial_lr"]` 等组内初值而不是全局 cfg 值。

```python
# Adjust the learning rate.
for group in self.optim.param_groups:
    group["lr"] = self.scheduler.get_lr(
        self.cfg.optimizer.learning_rate, self.scheduler_current, self.scheduler_max
    )
    group["max_grad_norm"] = self.scheduler.get_max_grad_norm(
        self.cfg.max_grad_norm, self.scheduler_current, self.scheduler_max
    )
    group["max_grad_norm_ratio"] = self.scheduler.get_max_grad_norm_ratio(
        self.cfg.max_grad_norm_ratio, self.scheduler_current, self.scheduler_max
    )
```

**调度进度属性**：[olmo/train.py:304-320](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L304-L320)（`scheduler_current`）与 [olmo/train.py:313-320](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L313-L320)（`scheduler_max`）。这两段代码把「时间」抽象出来：选 steps 就用步数，选 tokens 就用已见 token 数与总 token 预算（`max_steps`/`max_tokens` 的三种 max_duration 换算见 u4-l2）。

**Scheduler 抽象**：[olmo/optim.py:651-685](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L651-L685)。这段代码定义抽象接口：`get_lr` 由子类实现；`_get_max_grad_norm_coeff` 是所有调度器共用的阈值系数函数——初值为 None 直接返回 None（不裁剪），配置了预热且当前进度未超过 `grad_clip_warmup_steps` 时返回 `factor × 初值`，否则返回初值本身；`get_max_grad_norm` 与 `get_max_grad_norm_ratio` 都委托给它。

```python
def _get_max_grad_norm_coeff(
    self, initial_value: Optional[float], step: int, max_steps: int
) -> Optional[float]:
    del max_steps  # might need this in the future, but for now I just wanted to match the API of `get_lr()`.
    if initial_value is None:
        return None
    elif (
        self.grad_clip_warmup_steps is None
        or self.grad_clip_warmup_factor is None
        or step > self.grad_clip_warmup_steps
    ):
        return initial_value
    else:
        return self.grad_clip_warmup_factor * initial_value
```

**warmup 的起点**：[olmo/optim.py:687-690](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L687-L690)。这段代码实现线性 warmup：lr 从 `warmup_min_lr`（缺省为目标 lr 的 10%，配置字段见 [olmo/config.py:589-593](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L589-L593)）爬升到目标值。

**CosWithWarmup.get_lr**：[olmo/optim.py:693-709](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L693-L709)。这段代码实现 4.3.2 的分段公式：warmup 段线性爬升，主体段余弦衰减，超过 `t_max`（或 max_steps）后停在 `alpha_f × initial_lr`。

**配置字段**：[olmo/config.py:570-593](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L570-L593) 的 `SchedulerConfig`：`t_warmup`、`alpha_f`、`units`（枚举见 [olmo/config.py:564-566](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L564-L566)）以及 `grad_clip_warmup_steps` / `grad_clip_warmup_factor`（[olmo/config.py:577-587](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L577-L587)，docstring 明说 warmup 期间阈值取 `max_grad_norm * grad_clip_warmup_factor`）。

**官方真实取值**：[configs/official-0724/OLMo-7B-0424.yaml:54-59](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0724/OLMo-7B-0424.yaml#L54-L59) 与 [configs/official-0724/OLMo-7B-0424.yaml:88-89](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0724/OLMo-7B-0424.yaml#L88-L89)。这份 7B 配置用 **token 单位**调度（`units: tokens`），并把裁剪阈值设为「前 2,097,152,000 token 放宽到 5.0（`grad_clip_warmup_steps: 2097152000` + `factor: 5`），之后收紧到 1.0（`max_grad_norm: 1.0`）」——正是 4.3.1 所述「初期放宽、后期收紧」策略的真实用例。

**lr 指标的来源**：[olmo/train.py:115-121](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L115-L121)。`LRMonitor` 在每个日志步直接读每个参数组刚被写入的 `lr`，产出 `optim/learning_rate_group0/1/...` 指标——你在 W&B 里看到的 lr 曲线就是从这几行出去的。

```python
@dataclass
class LRMonitor:
    optim: torch.optim.Optimizer

    def check(self) -> Dict[str, float]:
        lrs = [group["lr"] for group in self.optim.param_groups]
        return {f"optim/learning_rate_group{idx}": lr for idx, lr in enumerate(lrs)}
```

#### 4.3.4 代码实践

**实践目标**：把 `Scheduler` 当黑盒函数用——只喂 `(initial, current, max)`，打印 lr 与裁剪阈值随进度的曲线，亲眼验证 4.3.2 的公式与 warmup 的两段行为。

**操作步骤**：将下面**示例代码**保存为 `/tmp/sched_demo.py` 并运行：

```python
from olmo.config import (OptimizerConfig, SchedulerConfig, SchedulerType,
                         SchedulerUnits, TrainConfig)
from olmo.optim import build_scheduler

cfg = TrainConfig(
    optimizer=OptimizerConfig(learning_rate=1.0e-4),
    scheduler=SchedulerConfig(
        name=SchedulerType.cosine_with_warmup,
        units=SchedulerUnits.steps,
        t_warmup=100,
        alpha_f=0.1,
        grad_clip_warmup_steps=50,    # 前 50 步阈值放宽 10 倍
        grad_clip_warmup_factor=10.0,
    ),
)
sched = build_scheduler(cfg)
print(f"{'step':>6} {'lr':>12} {'max_grad_norm':>14}")
for step in (0, 25, 50, 100, 300, 600, 999, 1000):
    lr = sched.get_lr(cfg.optimizer.learning_rate, step, 1000)
    clip = sched.get_max_grad_norm(1.0, step, 1000)   # max_grad_norm 初值取 1.0
    print(f"{step:>6} {lr:>12.6f} {clip:>14}")
```

**需要观察的现象**：

1. lr：step=0 时约为 1e-5（warmup_min_lr = 10% × 1e-4），step=100 到达峰值 1e-4，之后沿余弦下降，step=1000 及以后停在 1e-5（= `alpha_f` × 1e-4）；
2. `max_grad_norm`：step 0/25/50 都是 10.0（预热窗口内），step 100 起变回 1.0；
3. `build_scheduler` 是纯函数式的工厂（[olmo/optim.py:968-1040](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L968-L1040)）：同一配置每次构建得到等价对象，不携带任何内部进度状态。

**预期结果**：一张两列曲线表，数值与上述推演一致（可先手算 step=0/100/1000 三点核对）。此脚本纯 CPU、无需模型，可直接运行；个别数值若与推演不符，请对照 `_get_max_grad_norm_coeff` 与 `get_lr` 源码排查。

#### 4.3.5 小练习与答案

**练习 1**：把 `scheduler.units` 从 `steps` 改成 `tokens` 后，`train_step` 里喂给 `get_lr` 的 `step` 参数从哪来？`max_steps` 呢？

**答案**：来自 `Trainer.scheduler_current`（[olmo/train.py:304-311](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L304-L311)）：units=steps 时是 `global_step`，units=tokens 时是 `global_train_tokens_seen`；上界同理来自 `scheduler_max`（`max_steps` 或 `max_tokens`）。整个 train_step 无需改动——调度进度被抽象成了两个只读属性，这是「调度单位与训练循环解耦」的实现方式。

**练习 2**：为什么说「lr 无滞后、裁剪阈值滞后一步」？

**答案**：两者都在 [olmo/train.py:871-884](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L871-L884) 写入参数组，但消费点不同：`lr` 紧接着就被同一次调用里的 `optim.step()`（[olmo/train.py:886-887](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L886-L887)）读取，当步生效；而 `max_grad_norm` 的消费点是**裁剪**（[olmo/train.py:861-869](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L861-L869)），它在写入之前执行——第 N 步裁剪读的是第 N−1 步末写入的阈值，第 1 步读的是 `get_param_groups` 放进去的初始值。

**练习 3**：OLMo-7B 官方配置的 `grad_clip_warmup_steps: 2097152000` + `grad_clip_warmup_factor: 5`（且 `units: tokens`）合起来是什么训练策略？

**答案**：调度按 token 计，训练前约 21 亿 token（`grad_clip_warmup_steps: 2097152000`）内，梯度裁剪阈值放宽为 5.0——给训练初期天然偏大、尚未稳定的梯度留出充分的学习余地；越过该 token 数后阈值收紧到 `max_grad_norm: 1.0`，进入「严守稳定」的中后期阶段。作为量级参照，同一份配置里 lr 的 warmup 长度是 `t_warmup: 10485760000`（约 105 亿 token），即裁剪的放松期只覆盖 lr 预热期的前五分之一。这是大模型训练里「先松后紧」裁剪策略的实例。

### 4.4 NaN 检测与指标收集

#### 4.4.1 概念说明

训练的健康度监控分两件事：**发现坏步骤**（NaN 检测）和**留下证据**（指标收集）。

NaN 检测采用 fail-loudly 哲学：一旦当前步 loss 是 NaN，立即 `raise ValueError("nan loss encountered")` 让整个训练崩溃，而不是默默跳过这个 batch。理由是：NaN 几乎从不是孤立的——它通常意味着数据、精度设置或某次 loss spike 已经把参数/优化器状态污染，带病续训只会浪费算力。多卡下这个检测依然严密：日志步上 rank 0 检查的是所有 rank loss 之和（NaN 参与求和必然传染，任何 rank 出 NaN rank 0 都能看到），非日志步上每个 rank 检查自己的本地 loss——**哪个 rank 出 NaN，训练一定在那一步崩**。

指标收集则分三个层次，频率不同：

| 层次 | 键名样式 | 频率 | 来源 |
|---|---|---|---|
| 训练指标 | `train/CrossEntropyLoss`、`train/Perplexity`、`train/ZLoss` | 每步 | `train_step` 尾部直接算 |
| 裁剪副产品 | `optim/total_grad_norm` | 每步 | `clip_grads_and_collect_metrics` part 2 |
| 逐参数详细指标 | `optim/grad/<参数名>.norm`、`optim/param/<参数名>.min/max/avg/norm`、`optim/clipping_rate`、`optim/grad_norm_exp_avg/...` | 仅 W&B 日志步 | part 1 + part 3，由 `collect_param_metrics` 开关控制 |

#### 4.4.2 核心流程

每步 `train_step` 尾部的流程：

```text
optim.step() 之后：
    ├─ isnan(ce_batch_loss)? → 是则 raise ValueError("nan loss encountered")
    ├─ isnan(z_batch_loss)?  → 同上（若启用 z-loss）
    ├─ 遍历 optim_metrics：全部转 float，加 "optim/" 前缀
    ├─ cur_train_loss = ce_batch_loss.item()
    ├─ metrics["train/CrossEntropyLoss"] = cur_train_loss
    ├─ metrics["train/Perplexity"] = exp(cur_train_loss)
    ├─ [有 z-loss] metrics["train/ZLoss"] = ...
    └─ [仅日志步] get_post_step_metrics → 追加优化器特有指标
```

逐参数指标的开关 `should_log_optim_metrics_this_step()` 逻辑：**没配 W&B 恒为 False**（逐参数指标太多，控制台放不下，只进 W&B）；配了则看 `global_step` 是否整除 `max(optimizer.metrics_log_interval, wandb.log_interval)`（前者未设时取后者）。对应源码 [olmo/train.py:991-1001](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L991-L1001)。

指标在 `fit()` 中的出口（[olmo/train.py:1229-1253](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1229-L1253)）：日志步上合并 `SpeedMonitor`（吞吐）、`system_metrics`（显存）、`LRMonitor`（各组 lr），然后写控制台和 W&B。控制台有一条专门的过滤规则（[olmo/train.py:964-989](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L964-L989)）：逐参数的 `optim/*` 指标太多，控制台只保留 `optim/total_grad_norm`，其余只进 W&B。

#### 4.4.3 源码精读

**NaN 检测与 train 指标**：[olmo/train.py:889-902](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L889-L902)。这段代码在 `optim.step()` 之后做健康检查：loss 为 NaN 直接抛错；否则把裁剪收集的指标转 float 塞进 metrics，记录当前 loss、其指数（困惑度）与可选 z-loss。注释解释了为什么这些同步操作被压到最后：它们都引发 host-device 同步。

```python
# Collect metrics and check for NaN loss.
# NOTE: this involves a bunch of host-device syncs so we wait until the last moment to do this.
if torch.isnan(ce_batch_loss):
    raise ValueError("nan loss encountered")
if z_batch_loss is not None and torch.isnan(z_batch_loss):
    raise ValueError("nan loss encountered")
for key, value in optim_metrics.items():
    metrics[f"optim/{key}"] = value.item()
self.cur_train_loss = ce_batch_loss.item()
self.min_train_loss = min(self.min_train_loss, self.cur_train_loss)
metrics["train/CrossEntropyLoss"] = self.cur_train_loss
metrics["train/Perplexity"] = math.exp(self.cur_train_loss)
```

两点解读：

- `train/Perplexity` 就是 \(e^{\text{CE}}\)——语言模型「每个位置平均候选数」的直观指标，完全由 CE 派生，零额外计算；
- `cur_train_loss` 同时维护着 `min_train_loss`（[olmo/train.py:228](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L228) 定义），它被 u4-l2 提过的 early stopping 机制消费。

**为什么 `total_grad_norm` 每步都有**：[olmo/optim.py:251-252](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L251-L252)。这段代码的注释点明：`total_grad_norm` 在所有步都计算——即便 `collect_param_metrics=False`——因为它是裁剪的必需品，不是可有可无的指标。

**逐参数指标的开关**：[olmo/train.py:991-1001](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L991-L1001)（`should_log_optim_metrics_this_step`，见 4.4.2）；该开关在 [olmo/train.py:861-869](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L861-L869) 被消费——`collect_param_metrics=should_log_optim_metrics_this_step`。这两个函数配合，实现了「重指标只在 W&B 日志步采集」的成本控制。

**优化器特有的后置指标**：[olmo/train.py:904-910](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L904-L910)。这段代码在日志步调用 `get_post_step_metrics` 收集优化器自定义的指标——基类返回空 dict（[olmo/optim.py:354-358](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L354-L358)）；LionW 借此上报 `update_cos_sim`（更新量与符号更新量的余弦相似度，见 [olmo/optim.py:393-430](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L393-L430)，注意它断言 `module` 必须是 FSDP——单机训练没有这个指标）。另外 AdamW 的 `get_state_for_param`（[olmo/optim.py:607-608](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L607-L608)）会让日志步的指标里额外出现 `optim/exp_avg/<参数名>.norm` 一类的动量统计。

**控制台过滤**：[olmo/train.py:964-989](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L964-L989) 的 `log_metrics_to_console` 用一行条件把输出限制为 `optim/total_grad_norm` 与所有非 `optim/*` 指标——所以你在控制台永远看不到逐参数指标，它们只活在 W&B 里。

#### 4.4.4 代码实践

**实践目标**：亲手让一次前向产出 NaN，验证 `train_step` 的 fail-loudly 路径确实抛出 `ValueError("nan loss encountered")`，并体会「异常发生在 optim.step() 之后」这一时序。

**操作步骤**：

1. 先完成本讲综合实践中的最小 Trainer 装配（第 5 节步骤 1～3）；
2. 在其脚本末尾追加以下**示例代码**并运行：

```python
# ---- 人为制造 NaN：把词嵌入整体置为 NaN，前向输出必然全 NaN ----
with torch.no_grad():
    model.transformer.wte.weight.fill_(float("nan"))

trainer.global_step += 1          # 模拟 fit() 的记账
try:
    trainer.train_step(batch, reduce_global_loss=False)   # 未初始化进程组时不能开 reduce
    print("没有触发 NaN 检测 —— 不应发生")
except ValueError as e:
    print(f"捕获预期异常: {e}")

# 验证异常发生在 optim.step() 之后：优化器动量已被 NaN 梯度污染
first_p = trainer.optim.param_groups[0]["params"][0]
state = trainer.optim.state[first_p]
print("exp_avg 是否已存在且为 NaN:", "exp_avg" in state,
      bool(state.get("exp_avg", torch.tensor(0.0)).isnan().all()))
```

**需要观察的现象**：

1. 抛出 `ValueError: nan loss encountered`；
2. `exp_avg` 已存在于优化器 state 且全为 NaN——证明第 4.1.5 练习 3 所说「NaN 步的参数更新已经发生」，也解释了为什么 loss spike 后重启需要 `reset_optimizer_state`（u6-l3 会展开）。

**预期结果**：两个打印分别输出捕获的异常与污染证据。**待本地验证**：如果你在装了 GPU 的机器上跑，现象相同；纯 CPU 上跑综合实践时会看到 PyTorch 对 autocast 的警告（`train_batch` 里硬编码了 `torch.autocast("cuda", ...)`，无 CUDA 时较新版本的 PyTorch 会提示并禁用 autocast，前向退回全精度，不影响本实验）。

#### 4.4.5 小练习与答案

**练习 1**：多卡训练中，某个 rank 的 loss 变 NaN，其他 rank 正常。训练一定会崩溃吗？分日志步与非日志步讨论。

**答案**：会。日志步：所有 rank 的 loss 被 `dist.reduce` 求和到 rank 0，NaN 对求和是「传染」的（NaN + 任何数 = NaN），rank 0 检查聚合值必然命中；出 NaN 的那个 rank 自己检查的本地值（reduce 后未定义、实践中多为本地值/W）也是 NaN，同样命中。非日志步：没有任何聚合，但每个 rank 检查自己的本地 loss，出 NaN 的 rank 直接命中。两种情况下训练都会在 NaN 发生的那一步崩溃。

**练习 2**：一份配置没有启用 W&B（`wandb: null`），训练时还能看到哪些 `optim/*` 指标？在哪里看？

**答案**：只有 `optim/total_grad_norm`（外加日志步的 `optim/learning_rate_group0/1`，它来自 LRMonitor 而非本节函数）。逐参数指标因 `should_log_optim_metrics_this_step` 恒为 False 而完全不采集。查看出口是控制台日志：`log_metrics_to_console` 只放行 `optim/total_grad_norm` 与非 `optim/*` 指标。

**练习 3**：`train/Perplexity` 是怎么算出来的？为什么可以在每步都计算它而不心疼开销？

**答案**：`math.exp(cur_train_loss)`——就是 CE 损失的指数，一次标量 `exp` 而已。困惑度 = 每个位置等效候选词数的几何平均，是 CE 的单调变换，用于人读日志时更直观；它的信息量与 CE 完全等价。

## 5. 综合实践

**实践目标**：装配一个能跑 `train_step` 的最小 Trainer（不需要 dataloader、评估器和真实的分布式），连跑 5 步，观察 lr warmup、裁剪阈值的预热与滞后一步、每步指标字典的内容，最后触发 NaN 崩溃——把本讲四个模块串成一条线。

**操作步骤**：

1. 模型与配置沿用 conftest 夹具参数（[conftest.py:43-55](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/conftest.py#L43-L55)），`max_grad_norm=1.0`，并给调度器配上裁剪预热（`grad_clip_warmup_steps=2`、`factor=10`）以便观察阈值切换；
2. 用 `SingleAccelerator` 包装模型充当 `dist_model`——它的 `process_group = None`（[olmo/torch_util.py:163-171](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py#L163-L171)），与 scripts/train.py 单机训练的 single 策略同款（u4-l1）；
3. 构造 Trainer 时 `train_loader=None`（`train_step` 不触碰它，只有 `fit()` 迭代它）、`evaluators=[]`；
4. 手动循环：每步先 `trainer.global_step += 1` 模拟 fit 的记账，再调用 `train_step(batch, reduce_global_loss=False)`（未初始化进程组时不能调用 `dist.reduce`），打印每步的指标与参数组状态；
5. 追加 4.4.4 的 NaN 注入代码收尾。

以下为完整**示例代码**（保存为 `/tmp/train_step_demo.py` 运行）：

```python
import torch
from olmo.config import (InitFnType, ModelConfig, OptimizerConfig,
                         OptimizerType, SchedulerConfig, TrainConfig)
from olmo.model import OLMo
from olmo.optim import build_optimizer, build_scheduler
from olmo.torch_util import SingleAccelerator
from olmo.train import Trainer

torch.manual_seed(42)

# 1) 小模型 + 配置（裁剪阈值 1.0；调度器：warmup 100 步 + 裁剪预热 2 步 ×10 倍）
model_cfg = ModelConfig(
    vocab_size=50257, eos_token_id=50256, pad_token_id=50256,
    d_model=128, n_heads=2, n_layers=3, max_sequence_length=128,
    init_fn=InitFnType.normal,
)
model = OLMo(model_cfg)
train_cfg = TrainConfig(
    model=model_cfg,
    optimizer=OptimizerConfig(name=OptimizerType.adamw, learning_rate=1.0e-4),
    scheduler=SchedulerConfig(t_warmup=100,
                              grad_clip_warmup_steps=2, grad_clip_warmup_factor=10.0),
    max_grad_norm=1.0,
)

# 2) 最小 Trainer 装配：dist_model 用 SingleAccelerator，train_loader 允许为 None
trainer = Trainer(
    cfg=train_cfg,
    model=model,
    dist_model=SingleAccelerator(model),
    optim=build_optimizer(train_cfg, model),
    scheduler=build_scheduler(train_cfg),
    train_loader=None,              # train_step 不消费 dataloader；只有 fit() 迭代它
    device=torch.device("cpu"),
    evaluators=[],
)

batch = {"input_ids": torch.randint(0, model_cfg.vocab_size, (2, 64))}

# 3) 跑 5 步，模拟 fit() 的「先记账、再 train_step」
for _ in range(5):
    trainer.global_step += 1
    metrics = trainer.train_step(batch, reduce_global_loss=False)
    print(f"step={trainer.global_step}  "
          f"lr={trainer.optim.param_groups[0]['lr']:.6e}  "
          f"写入的 max_grad_norm={trainer.optim.param_groups[0]['max_grad_norm']}  "
          f"optim/total_grad_norm={metrics['optim/total_grad_norm']:.4f}  "
          f"train/CrossEntropyLoss={metrics['train/CrossEntropyLoss']:.4f}  "
          f"train/Perplexity={metrics['train/Perplexity']:.2f}")

print("指标字典全部键:", sorted(metrics.keys()))
# 4) 追加 4.4.4 的 NaN 注入段……
```

**需要观察的现象**：

| 观察项 | 预期（按机制推演） |
|---|---|
| `lr` 序列 | 线性 warmup 中：约 1.09e-5 → 1.45e-5，每步递增 9e-7（4.3.4 手算核对） |
| `写入的 max_grad_norm` 序列 | 10.0, 10.0, 1.0, 1.0, 1.0（第 1、2 步末写入的是预热值 10×1.0，第 3 步起写回 1.0） |
| 实际裁剪阈值 | 第 1 步按初始值 1.0 裁剪；第 2、3 步按 10.0；第 4 步起按 1.0（阈值滞后一步） |
| `optim/total_grad_norm` | 随机初始化模型一般远大于 1（具体数值**待本地验证**），因此多数步都应看到被压到阈值的迹象（可另用 4.2.4 的自算范数对照裁剪后范数） |
| 指标键 | 只有 `optim/total_grad_norm`、`train/CrossEntropyLoss`、`train/Perplexity`——没配 W&B，逐参数指标不采集（4.4） |
| NaN 注入段 | 抛 `ValueError("nan loss encountered")`，且优化器 `exp_avg` 已被污染 |

**预期结果**：一张 5 行的逐步日志 + 指标键清单 + NaN 异常。以上预期均由本讲机制推演得出；具体数值与 CPU 上 autocast 的警告行为**待本地验证**。

**延伸（可选）**：若想真实验证 `dist.reduce` 路径，可在脚本开头初始化一个 world_size=1 的 gloo 进程组（设好 `RANK`/`WORLD_SIZE`/`MASTER_ADDR`/`MASTER_PORT` 环境变量后调用 `torch.distributed.init_process_group("gloo")`，与 scripts/train.py 单机路径同思路，见 u4-l1），然后改用 `reduce_global_loss=True`：单进程下 reduce 与除以 1 都是空操作，日志值应与 False 分支一致。

## 6. 本讲小结

- `train_step` 是一步优化的总指挥：`zero_grad` → 前向反向（u4-l3）→ 跨 rank 聚合 loss → 裁剪 → 按调度器改写 `lr`/阈值 → `optim.step()` → NaN 检测 → 汇总指标；跨 rank 的 loss 通信只在日志步发生，聚合方式是 `dist.reduce` 求和到 rank 0 再除以 `world_size`，得到与 DDP 平均梯度语义配套的全局平均 loss。
- 梯度裁剪由 `clip_grads_and_collect_metrics` 三段完成：本地统计每个参数的范数 → （分片时）`all_reduce` 范数平方得到全局范数 → 按「`max_grad_norm_ratio` 优先、否则 `max_grad_norm`」执行裁剪；固定模式按全局范数整体缩放，自适应模式按每参数的范数 EMA 的 ρ 倍缩放，EMA 用裁剪后的范数更新以免疫 spike。
- 每步向每个参数组写入三个键：`lr`（当步生效）、`max_grad_norm`/`max_grad_norm_ratio`（滞后一步被裁剪消费）；调度进度由 `scheduler_current`/`scheduler_max` 抽象，支持 steps/tokens 两种单位，`grad_clip_warmup_*` 让裁剪阈值拥有自己的预热期。
- NaN 检测 fail-loudly：loss 为 NaN 直接抛 `ValueError`，且检查被刻意放在 `optim.step()` 之后以减少 host-device 同步——意味着坏步的更新已发生，重启时需清理优化器状态（u6-l3）。
- 指标三层：`train/*` 每步产出（CE、困惑度 = \(e^{\text{CE}}\)、ZLoss）；`optim/total_grad_norm` 是裁剪副产品、每步必有；逐参数 `optim/*` 指标只在配了 W&B 的日志步采集，控制台只放行 `total_grad_norm`。

## 7. 下一步学习建议

- **下一讲 u4-l5（训练中的评估循环）**将走出 `train_step`，看 `Trainer.eval()`/`eval_step` 如何复用本讲的 `model_forward`，以及 `train/*` 指标之外的 `eval/.../CrossEntropyLoss` 一族指标如何产出——建议先记住本讲 `metrics` 字典的键名规律（`模块/指标名`），它在评估循环里会再次出现。
- 若想深挖裁剪的「自适应」血统，可以横向对比 [olmo/optim.py:365-503](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L365-L503) 的 LionW 实现：它的 `step` 与 `get_post_step_metrics`（`update_cos_sim`）与本讲的 `Optimizer` 基类接口如何配合，这正好是 u5-l1 的入口。
- `get_param_groups` 如何把参数分进 decay/no_decay 两组、`fix_optim_state_dict` 如何在恢复时校验参数组字段，请留到 u5-l2 与 u6 单元；本讲只需记住参数组里的 `param_names`/`sharded` 等字段是裁剪与指标收集的契约。
