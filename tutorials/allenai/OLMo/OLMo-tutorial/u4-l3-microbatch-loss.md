# 微批次切分、梯度累积与损失计算

上一讲（u4-l2）我们走完了 `Trainer.fit()` 主循环的骨架：它每个 batch 都调用一次 `train_step`。本讲沿着调用树继续下潜一层，拆开 `train_step` 内部真正干活的"前向反向内核"——`train_batch`。先把这层的调用层级摆出来，本讲的所有代码都挂在这棵树的三个枝干上：

```text
fit()                                    ← u4-l2 已讲
└─ train_step(batch)                     ← u4-l4 将讲（梯度裁剪、调度器、指标收集）
   ├─ optim.zero_grad(set_to_none=True)   先清空上一步的梯度
   ├─ train_batch(batch)                  ★ 本讲核心：forward + backward 全在这里
   │  ├─ split_batch(batch)               ★ 4.1 微批次切分
   │  └─ for 每个微批 micro_batch:
   │     ├─ train_micro_batch(mb)         ★ 4.3 梯度累积的每一步
   │     │  ├─ model_forward(mb)          ★ 4.2 损失计算
   │     │  │  ├─ get_labels(mb)          标签 = 输入左移一位
   │     │  │  └─ loss_fn(...)            cross_entropy_loss / fused_loss_fn
   │     │  └─ loss.backward()            梯度累加进 .grad
   │     └─（全部微批跑完后）返回批级 ce/z loss
   └─ dist.reduce → 梯度裁剪 → 调度器更新 lr → optim.step → 记指标
```

## 1. 本讲目标

学完本讲，你应该能够：

1. **说出 `split_batch` 的切分规则**：给定批大小和 `device_train_microbatch_size`，能预判切出几个微批次、每块的形状，包括"整除"与"不整除"两种情形。
2. **解释 OLMo 梯度累积的"精确等价"设计**：为什么 `train_micro_batch` 用 `reduction="sum"` 再除以**整批**的 token 数，就能保证"切成 M 份逐份跑"与"整批一次跑"的 loss 和梯度完全一致。
3. **讲清 DDP `no_sync` 的使用时机**：为什么 batch 同步模式下只有"非最后一个"微批次包在 `no_sync` 里，以及 `batch` 与 `micro_batch` 两种同步模式各自的适用条件。
4. **读懂损失函数的每一个细节**：`get_labels` 的左移与三种 mask、`cross_entropy_loss` 的可选 z-loss、`fused_loss` 与 flash-attn 的关系，以及一个容易踩的坑——`auxiliary_loss_multiplier` 在本仓库训练路径中并未真正接线。

## 2. 前置知识

### 2.1 批大小三级体系（承接 u1-l5、u4-l1）

OLMo 把"批量"拆成三个层次，配置里你只需要设两个：

| 配置字段 | 含义 | 谁来设置 |
|---|---|---|
| `global_train_batch_size` | **语义批量**：一次参数更新消耗的全局样本数（所有 rank 加起来） | 你，在 YAML 里 |
| `device_train_batch_size` | 每卡每步拿到的样本数 | 自动：`global_train_batch_size // world_size` |
| `device_train_microbatch_size` | **显存批量**：单次 forward/backward 喂给模型的样本数 | 你，按显存上限设 |

前两个的推导现场在 [scripts/train.py:L79-L83](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L79-L83)：入口先用整除算出每卡批大小，再算出梯度累积步数 `device_train_grad_accum = device_train_batch_size // device_train_microbatch_size`（配置注释明确写着"不要手动设"，见 [olmo/config.py:L1151-L1154](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1151-L1154) 与 [olmo/config.py:L1177-L1180](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1177-L1180)）。于是每一步训练的结构固定为：

```text
一步 = device_train_grad_accum 次微批 forward/backward + 1 次参数更新
```

**微批次（micro-batch）与梯度累积（gradient accumulation）就是本讲的主角**：当语义批量需要的显存超出一张卡时，把每卡的 batch 再切成小块，逐块 forward/backward，梯度在 `.grad` 里自然累加，最后一步更新——数学上等价于一次性喂进大 batch。

### 2.2 语言模型的 loss 与 label shift

语言模型的训练信号是"用第 \(t\) 个 token 预测第 \(t+1\) 个 token"，所以标签就是输入自己左移一位：序列长 \(L\) 的输入只产生 \(L-1\) 个有效预测位置。哪些位置计入损失由批字典里的可选字段决定（u2-l5 的契约）：`label_mask`、`attention_mask`、`instance_mask` 为假的位置都会被涂成 `-100`，损失函数凭 `ignore_index=-100` 跳过它们。

### 2.3 梯度会自动累加

PyTorch 的 `loss.backward()` 做的是**累加**：每次 backward 把新梯度加进 `param.grad`（不是覆盖）。这是梯度累积成立的基础——多次 backward 等价于先把各自的 loss 加起来再 backward 一次。清零靠 `optim.zero_grad(set_to_none=True)`，每个 `train_step` 开头做一次（[olmo/train.py:L845](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L845)）。

### 2.4 DDP 与梯度 all-reduce

DDP（DistributedDataParallel）是数据并行：每个 rank 持有完整模型副本、处理不同数据。若不干预，DDP 会在**每次** backward 结束时对梯度桶做一次跨 rank 的 all-reduce，保证各 rank 拿到全局一致的梯度。DDP 提供了 `no_sync()` 上下文：在其中做 backward 只累积本地梯度、不通信。这个开关与微批次的配合正是本讲 4.3 的重点（FSDP/single 策略下不涉及，见 [olmo/config.py:L741-L755](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L741-L755) 的三种 `DistributedStrategy`）。

### 2.5 autocast 混合精度

`torch.autocast` 是 PyTorch 的自动混合精度（AMP）开关：进入上下文后，前向中参与运算的张量会被自动转换成指定的低精度类型（`bfloat16` / `float16`）参与部分算子，节省显存与时间；反传时 autograd 按前向保存的精度重放。OLMo 的精度由 `cfg.precision`（`amp_bf16` / `amp_fp16` / `fp32`）决定，映射到 `cfg.autocast_precision` 属性（[olmo/config.py:L1317-L1326](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1317-L1326)）。

## 3. 本讲源码地图

| 文件 | 在本讲中的角色 |
|---|---|
| [olmo/train.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py) | 全部主角代码：`cross_entropy_loss` / `fused_loss_fn`（L124-L205）、`get_labels`（L715）、`model_forward`（L731）、`train_micro_batch`（L759）、`train_batch`（L782）、`train_step`（L832）、`split_batch`（L934），以及 `fit()` 里的断言与调用点（L1206、L1226） |
| [olmo/config.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py) | 配置字段与枚举：`DDPGradSyncMode`（L758）、`DDPConfig`（L775）、三个批大小字段（L1146-L1180）、`precision`（L1193）、`softmax_auxiliary_loss`（L1244）、`fused_loss`（L1299）、`autocast_precision`（L1317） |
| [olmo/torch_util.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py) | `SingleAccelerator`（L163）：单机训练时的 `dist_model` 包装壳，实践脚本要用 |
| [olmo/optim.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py) | `build_optimizer`（L942）、`build_scheduler`（L968）工厂，实践脚本装配 Trainer 时要用；梯度裁剪留给 u4-l4 |
| [scripts/train.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py) | 批大小三字段的推导现场（L79-L83） |
| [tests/train_test.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/train_test.py) | 官方对 `cross_entropy_loss` 与 `fused_loss_fn` 的一致性测试（L8-L23） |
| [conftest.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/conftest.py) | 测试夹具风格参照：`model_config`（L43-L54）、`train_config`（L62-L78） |
| [configs/tiny/OLMo-20M.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml) | 真实配置样例：`global_train_batch_size: 1024`、`device_train_microbatch_size: 16`、`precision: amp_bf16`、`ddp.grad_sync_mode: batch` |

## 4. 核心概念与源码讲解

### 4.1 微批次切分

#### 4.1.1 概念说明

`split_batch` 回答一个问题：**每卡拿到的这个 batch，怎么按 `device_train_microbatch_size` 切成微批？** 它是纯函数式的一步——不算数、不碰设备、不产生梯度，只做字典级的重新组装。理解它需要记住两个背景：

- 批字典是数据侧与训练侧的契约（u2-l5）：`input_ids` 唯一必需，其他字段（`attention_mask`、`label_mask`、`index` 等）按需出现；每个值要么是第 0 维等于批大小的张量，要么是等长列表。
- `device_train_grad_accum` 只是"期望"的累积步数（入口按整除算出），而 `split_batch` **实际**切出几个微批由真实批大小决定——两者通常相等（`drop_last=True` 时批大小恒定），但代码不依赖这个相等关系，而是每次现场切分。

#### 4.1.2 核心流程

`split_batch`（[olmo/train.py:L934-L954](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L934-L954)）只有两条路径：

```text
若 batch_size ≤ microbatch_size:
    返回 [batch]                    # 整批就是 1 个微批，原样返回，不做任何切分
否则，对批字典的每个字段:
    张量  → value.split(microbatch_size, dim=0)     # 按第 0 维切块
    列表  → 按相同边界切片（块数 = ceil(batch_size / microbatch_size)）
    其他  → raise ValueError
最后按"第 i 块"重新组装成 List[Dict]，返回
```

切分结果由 `input_ids` 的切分长度决定（代码最后 `range(len(micro_batches["input_ids"]))`）。`torch.Tensor.split(size, dim=0)` 的语义是"每块尽量取 size 个，最后一块允许不满"，所以批大小 \(B\)、微批大小 \(m\) 会切出 \(\lceil B/m \rceil\) 块，各块大小依次为 \(m, m, \ldots\)，最后一块为 \(B \bmod m\)（若整除，则也是 \(m\)）。

#### 4.1.3 源码精读

核心实现（引用时略有删节）：

```python
def split_batch(self, batch: Dict[str, Any]) -> List[Dict[str, Any]]:
    microbatch_size = self.cfg.device_train_microbatch_size
    batch_size = batch["input_ids"].shape[0]
    if batch_size <= microbatch_size:
        return [batch]
    else:
        micro_batches = {}
        for key, value in batch.items():
            if isinstance(value, torch.Tensor):
                micro_batches[key] = value.split(microbatch_size, dim=0)
            elif isinstance(value, list):
                micro_batches[key] = [
                    value[microbatch_size * i : microbatch_size * i + microbatch_size]
                    for i in range(math.ceil(batch_size / microbatch_size))
                ]
            else:
                raise ValueError(f"unexpected item in batch: '{key}={value}'")
        return [{key: value[i] for key, value in micro_batches.items()}
                for i in range(len(micro_batches["input_ids"]))]
```

这段代码位于 [olmo/train.py:L934-L954](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L934-L954)，逐段说明：

- **早退分支（L937-L938）**：批大小不超过微批大小时，整批原样返回、连 `split` 都不调——这也意味着微批大小设成"等于每卡批大小"时梯度累积退化为普通的单次 forward/backward。
- **张量分支（L942-L943）**：用 `Tensor.split` 按第 0 维切。`input_ids` 切出的块数决定最终返回几个微批。
- **列表分支（L944-L948）**：用 `math.ceil(batch_size / microbatch_size)` 保证与张量分支**相同的块边界**（例如 `index` 字段、自定义 collate 加的字段，u2-l5）。
- **兜底 ValueError（L949-L950）**：批字典里出现既非张量也非列表的值（比如某个裸标量）直接报错——这是批字典契约的守门员：自定义 collate 函数新增字段必须满足"第 0 维 = 批大小"的形态。

配套的配置定义：`device_train_microbatch_size` 默认 16，注释建议"按显存上限尽量调大"（[olmo/config.py:L1156-L1160](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1156-L1160)）；真实样例见 tiny 配置的 [configs/tiny/OLMo-20M.yaml:L79-L85](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L79-L85)——全局 1024、微批 16，也就是每卡每步要累积多个微批（多卡时每卡批大小由 world_size 决定）。

#### 4.1.4 代码实践

**实践目标**：不依赖任何模型，用最小例子吃透 `Tensor.split` 的切分语义，从而能对任意 `batch_size` / `microbatch_size` 组合预判 `split_batch` 的输出。

**操作步骤**（示例代码，可保存为 `/tmp/split_demo.py` 运行）：

```python
import torch

B, m = 7, 3
x = torch.arange(B).unsqueeze(-1).expand(B, 4)  # 形状 (7, 4)，模拟批字典里某个张量字段
chunks = x.split(m, dim=0)                     # split_batch L943 的同一调用
for i, c in enumerate(chunks):
    print(i, tuple(c.shape))
```

**需要观察的现象**：打印出 3 块，形状依次为 `(3, 4)`、`(3, 4)`、`(1, 4)`。

**预期结果**：\(\lceil 7/3 \rceil = 3\) 个微批，最后一块只有 1 个样本。这正是"不整除"时的行为：**微批数向上取整、最后一块偏小**，而 `device_train_grad_accum = 7 // 3 = 2` 的整除值并不约束实际切分。具体打印数值待本地验证（`Tensor.split` 是 PyTorch 标准语义，可放心）。

#### 4.1.5 小练习与答案

**练习 1**：`batch_size=10`、`device_train_microbatch_size=4` 时，`split_batch` 返回几个微批？各多大？
**答案**：3 个微批，大小依次为 4、4、2（`Tensor.split` 的"最后一块允许不满"语义）。

**练习 2**：为什么列表分支要用 `math.ceil` 计算切片数，而不是直接 `batch_size // microbatch_size`？
**答案**：要与张量分支保持完全相同的块边界。`Tensor.split` 产出 \(\lceil B/m \rceil\) 块，整除写法在 \(B\) 不被 \(m\) 整除时会少切一块，导致列表字段与张量字段错位。

**练习 3**：如果你的自定义 collate 函数往批字典里塞了一个 Python `int`（比如全局步编号），会发生什么？
**答案**：`split_batch` 在 [olmo/train.py:L949-L950](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L949-L950) 抛出 `ValueError: unexpected item in batch`。自定义字段必须做成第 0 维等于批大小的张量（例如 `torch.tensor([step] * batch_size)`）或等长列表。

### 4.2 损失计算

#### 4.2.1 概念说明

微批的 loss 由四个函数接力算出：`get_labels`（造标签）→ `model_forward`（前向 + 展平 + 调损失函数）→ `cross_entropy_loss`（默认实现）→ 可选的 `fused_loss_fn`（flash-attn 加速版）。两个概念需要先建立：

- **交叉熵与 ignore_index**：对每个预测位置，损失是 \(-\log\frac{e^{z_y}}{\sum_j e^{z_j}}\)（\(z\) 是该位置对词表的 logits，\(y\) 是目标 token）。`F.cross_entropy` 的 `reduction` 参数决定汇总方式：`"none"` 逐位置返回、`"mean"` 对有效位置取均值、`"sum"` 求和；`ignore_index=-100` 的标签位置一律不计入。
- **z-loss（PaLM 辅助损失）**：训练很深的模型、跑数万亿 token 时，logits 会整体漂移，softmax 归一化项 \(\log\sum_j e^{z_j}\) 越来越大，容易诱发 loss spike。z-loss 对每个位置惩罚 \((\log\sum_j e^{z_j})^2\)，把这个归一化项往 0 拉（配置注释原文："encourages the softmax normalizing term to be close to 0"，[olmo/config.py:L1244-L1248](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1244-L1248)）。官方 OLMo-2 配置都开了它（u1-l5）。

#### 4.2.2 核心流程

`model_forward`（[olmo/train.py:L731-L757](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L731-L757)）的流程：

```text
1. logits = dist_model(input_ids, ...)          # (B, L, V)，V 实为 embedding_size
2. logits_for_loss = logits[..., :-1, :]        # 丢掉最后一个位置（没有下一个 token 可预测）
   → 展平成 (B·(L-1), V)
3. labels = get_labels(batch)
   → input_ids 克隆后按三种 mask 涂 -100，再左移一位、展平成 (B·(L-1),)
4. ce_loss, z_loss = loss_fn(logits_for_loss, labels,
                             ignore_index=-100,
                             reduction=...,        # 训练时是 "sum"
                             compute_z_loss=...)
```

交叉熵（以 `reduction="sum"`、有效位置集合 \(S\) 计）与 z-loss 的数学形式：

\[ \mathcal{L}_{\text{ce}} = -\sum_{t \in S} \log \frac{e^{z_{t,y_t}}}{\sum_{j} e^{z_{t,j}}} \]

\[ \mathcal{L}_z = \alpha \sum_{t \in S} \Big( \log \sum_{j} e^{z_{t,j}} \Big)^2, \qquad \alpha = 10^{-4} \]

其中 \(S\) 是 `labels != -100` 的位置集合，\(\alpha\) 即代码里的 `z_loss_multiplier`。

#### 4.2.3 源码精读

**第一步：`get_labels`**（[olmo/train.py:L715-L729](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L715-L729)）——标签就是输入左移一位，三个可选 mask 依次涂 `-100`：

```python
labels, label_mask, attention_mask, instance_mask = (
    batch["input_ids"].clone(), batch.get("label_mask"),
    batch.get("attention_mask"), batch.get("instance_mask"),
)
if label_mask is not None:
    labels.masked_fill_(~label_mask, -100)
if attention_mask is not None:
    labels.masked_fill_(attention_mask == 0.0, -100)
if instance_mask is not None:
    labels.masked_fill_(~instance_mask.unsqueeze(-1), value=-100)
return labels[..., 1:].contiguous()
```

- `label_mask` 是数据侧的"这些位置不计损失"（配合 u2-l2 的 MemMapDataset 过滤机制）；`attention_mask == 0` 的位置是 padding（u2-l5）；`instance_mask` 是 4.1 阶段被实例过滤标黑的样本（[olmo/train.py:L841-L842](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L841-L842) 在 train_step 里统计它）。
- `labels[..., 1:]` 丢掉第一个位置：第 \(t\) 个位置的 logits 负责预测第 \(t+1\) 个 token，首个位置没有"前文任务"。

**第二步：`model_forward` 的切片与展平**（[olmo/train.py:L731-L757](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L731-L757)）：`logits[..., :-1, :]` 与 `labels[..., 1:]` 恰好错开一位、长度都是 \(L-1\)，随后各自展平成 `(B·(L-1), V)` 与 `(B·(L-1),)` 喂给损失函数。当 `loss_reduction="none"`（评估路径用，u4-l5）时，逐位置损失会被重排回 `(B, L-1)` 矩阵，供下游按样本聚合。

**第三步：`cross_entropy_loss`**（[olmo/train.py:L124-L145](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L124-L145)）——本仓库的默认损失函数，主体是 `F.cross_entropy`，z-loss 是纯 PyTorch 追加项：

```python
loss = F.cross_entropy(logits, labels, ignore_index=ignore_index, reduction=reduction)
if not compute_z_loss:
    return loss, None
z_squared = logits.logsumexp(-1).pow(2)
if reduction == "mean":
    z_squared = (z_squared * (labels != ignore_index)).mean()
elif reduction == "sum":
    z_squared = (z_squared * (labels != ignore_index)).sum()
z_loss = z_loss_multiplier * z_squared
return loss, z_loss
```

- ce 部分直接委托给 PyTorch，`ignore_index` 语义由 `F.cross_entropy` 保证。
- z 部分注意 mask：`logsumexp` 本身对每个位置都算（与标签无关），再乘 `(labels != ignore_index)` 把无效位置清零，最后按传入的 `reduction` 汇总——保证 ce 与 z 的归约口径一致。
- `z_loss_multiplier` 默认 `1e-4`（PaLM 的取值）。

**第四步：可选的 `fused_loss_fn`**（[olmo/train.py:L150-L205](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L150-L205)）。若安装了 flash-attn，模块导入期会把 `fused_loss_fn` 绑定为 `flash_attn.ops.triton.cross_entropy.cross_entropy_loss` 的适配器（`lse_square_scale=z_loss_multiplier`，L172-L181），并在 `Trainer.__post_init__` 里整体替换 `self.loss_fn`（[olmo/train.py:L237-L242](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L237-L242)）。三个细节：

- 适配器处理了 flash-attn v2.5.8 的参数改名（`ignored_index` → `ignore_index`，见 L164-L170 的版本判断）。
- 若 `cfg.fused_loss=True` 但没装 flash-attn，构造 Trainer 时直接抛 `NameError`，提示安装。
- 两者的数值一致性由 [tests/train_test.py:L8-L23](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/train_test.py#L8-L23) 守护：测试注释明确写着"allowing for very big differences"——容差放宽到 `atol=1e-2`，说明 fused 版本是数值近似等价，不是逐位一致。

**⚠ 一个值得注意的"断线"细节**：`model_forward` 调用 `loss_fn` 时只传了 `ignore_index`、`reduction`、`compute_z_loss` 三个参数（[olmo/train.py:L749-L751](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L749-L751)），**没有传 `z_loss_multiplier`**。也就是说：配置里的 `auxiliary_loss_multiplier` 字段（[olmo/config.py:L1250-L1253](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1250-L1253)，官方 YAML 普遍写 `1e-5`，例如 [configs/official-0425/OLMo2-1B-stage1.yaml:L44](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L44)）在**本仓库的训练路径中并没有被消费**，z-loss 乘数实际恒为函数默认值 `1e-4`。截至本讲写作的 HEAD（090253d）这一结论可以用下面的 grep 复现验证。如果你的实验对乘数敏感，需要自行把它接到 `loss_fn` 调用上。

#### 4.2.4 代码实践

**实践目标**：不依赖模型，直接调用模块级函数 `cross_entropy_loss`，逐项手工对账 ce 与 z-loss 的公式，并验证上面的"断线"结论。

**操作步骤**：

1. 运行下面这段示例代码（CPU 即可），手工公式用 `F.cross_entropy(reduction="none")` 与 `logsumexp` 重算：

```python
# 示例代码：保存为 /tmp/loss_demo.py，在仓库根目录运行
import torch
import torch.nn.functional as F
from olmo.train import cross_entropy_loss

torch.manual_seed(0)
logits = torch.randn(6, 10)                       # 6 个预测位置、词表大小 10
labels = torch.tensor([1, 3, -100, 7, 2, 0])      # 第 3 个位置被 mask 掉

ce_sum, z_sum = cross_entropy_loss(logits, labels, reduction="sum", compute_z_loss=True)

# 手工对账
valid = labels != -100
ce_manual = F.cross_entropy(logits, labels, ignore_index=-100, reduction="none")[valid].sum()
z_manual = 1e-4 * (logits.logsumexp(-1).pow(2) * valid).sum()

print("ce:", ce_sum.item(), "vs", ce_manual.item())
print("z :", z_sum.item(), "vs", z_manual.item())
assert torch.allclose(ce_sum, ce_manual)
assert torch.allclose(z_sum, z_manual)
```

2. 验证"断线"结论：在仓库根目录运行

```bash
grep -rn "auxiliary_loss_multiplier" olmo/
```

**需要观察的现象**：

- 步骤 1 中两组数逐项相等（masked 位置对 ce 与 z 都贡献 0）。
- 步骤 2 的 grep 在 `olmo/` 包内**只有一个匹配**：`olmo/config.py:1250`（字段定义处），没有任何消费点。

**预期结果**：步骤 1 的打印数值待本地验证，但两个 `assert` 应当通过（手工公式就是源码 L132、L137-L143 的直译）。步骤 2 的单匹配结果是确定的——这也是判断"配置字段是否真正接线"的通用审计方法。

#### 4.2.5 小练习与答案

**练习 1**：把 `reduction="sum"` 换成 `"mean"` 后，ce 与 z 的分母分别是什么？被 `-100` mask 掉的位置会进分母吗？
**答案**：`F.cross_entropy` 的 `mean` 只对 `labels != -100` 的位置取均值；z 分支乘 `(labels != ignore_index)` 后 `.mean()`，同样只对有效位置取均值。masked 位置在两种 reduction 下都不进分母、不贡献数值。

**练习 2**：z-loss 为什么用 \(\log\sum_j e^{z_j}\) 的平方，而不是 \(\sum_j e^{z_j}\) 的平方？
**答案**：数值稳定性。softmax 归一化项本身可能非常大，直接对 \(\sum_j e^{z_j}\) 求平方会轻易溢出；`logsumexp` 是它的对数（有界且梯度友好），惩罚目标等价——把归一化项拉回 1（即 log 值拉回 0）。

**练习 3**：`compute_z_loss=False` 时 `cross_entropy_loss` 返回什么？
**答案**：返回 `(loss, None)`（[olmo/train.py:L134-L135](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L134-L135)）。`train_batch` 里 `z_batch_loss` 相应初始化为 `None`（L791），最终的 metrics 也不会出现 `train/ZLoss`。

### 4.3 梯度累积

#### 4.3.1 概念说明

`train_batch` 是本讲的枢纽：它把 4.1 的切分与 4.2 的损失组装成"梯度累积"的完整工序，并处理两个工程问题——**DDP 何时同步梯度**（`no_sync`）与 **forward 用什么精度跑**（`autocast`）。核心设计一句话：**用 `reduction="sum"` 加"整批统一分母"做归一化，使任意微批切法都与整批一次前向反向精确等价**。设整批有 \(B\) 条序列、每条长 \(L\)，令 \(T = B \times L\)（`batch_size_in_tokens`，**整批**的 token 数，不是微批的）；第 \(m\) 个微批覆盖的预测位置集合为 \(D_m\)，整批为 \(D = \bigcup_m D_m\)：

\[ \ell_m = \frac{1}{T} \sum_{t \in D_m} \text{ce}_t \qquad\Rightarrow\qquad \sum_{m=1}^{M} \ell_m = \frac{1}{T} \sum_{t \in D} \text{ce}_t \]

分母 \(T\) 与切法 \(M\) 无关，所以不管切几份、每份多大，批级 loss 与梯度都和整批一次计算**逐位一致**（梯度等价由 backward 的线性性保证）。反过来，如果每个微批各自用 `reduction="mean"`，小微批里的每个 token 权重就会偏高（每份都被等权），结果依赖切法——这正是 OLMo 不这么做的原因。

一个口径细节值得留意：分母 \(T = B \times L\) 数的是**全部**位置，而有效预测位置至多 \(B \times (L-1)\)（再减去被 mask 的）。所以日志里的 `train/CrossEntropyLoss` 比"逐有效 token 均值"略低（无 mask 时恰差一个 \((L-1)/L\) 因子，\(L\) 上千时可忽略；带大量 padding 的批会再打折扣）。这不影响梯度累积的正确性——分母固定，只影响绝对数值的解读。

#### 4.3.2 核心流程

`train_batch`（[olmo/train.py:L782-L830](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L782-L830)）的工序：

```text
micro_batches = split_batch(batch)            # 4.1
T = batch["input_ids"].numel()                # B×L，整批统一分母
ce_sum = 0（张量）; z_sum = 0 或 None
for i, micro_batch in enumerate(micro_batches):
    # 同步上下文：仅当（策略==ddp 且配了 ddp 且 grad_sync_mode==batch）时，
    #              非最后一个微批用 dist_model.no_sync，其余一律 nullcontext
    with grad_sync_context():
        with torch.autocast(设备类型, dtype=cfg.autocast_precision):   # 只包 forward
            loss, ce_m, z_m = train_micro_batch(micro_batch, T)        # loss = (ce+z)/T
            ce_sum += ce_m.detach()      # 累计只用于日志，detach 掉计算图
            z_sum  += z_m.detach()
        loss.backward()                  # 在 autocast 外、同步上下文内反传
return ce_sum, z_sum                     # 已 detach 的批级累计值
```

`train_micro_batch`（[olmo/train.py:L759-L780](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L759-L780)）内部只有三件事：用 `loss_reduction="sum"`、`compute_z_loss=cfg.softmax_auxiliary_loss` 调 `model_forward`（4.2）；把 ce 与 z 各除以 \(T\)；两者相加得到真正参与 backward 的 `loss`。

**no_sync 的时机**：DDP 默认每次 backward 都对梯度桶做 all-reduce。若 \(M\) 个微批每个都同步，就要通信 \(M\) 轮；把前 \(M-1\) 个微包在 `no_sync` 里、只让**最后一个**微批的 backward 触发同步，梯度结果不变（all-reduce 是线性操作，先本地累加再一次性同步等价），通信轮数降为 1。反过来，如果把最后一个微批也包进 `no_sync`，循环结束后不再有任何 backward，梯度**永远不会被同步**——各 rank 会带着只属于自己的梯度去更新参数。所以"只包非最后一块"不是优化偏好，而是正确性边界。

**两种同步模式的取舍**（[olmo/config.py:L758-L772](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L758-L772)）：

| `ddp.grad_sync_mode` | 行为 | 代价与限制 |
|---|---|---|
| `batch`（默认） | 只在最后一个微批同步 | 更快、省通信，但更吃显存；**仅当 `find_unused_params=False` 可用** |
| `micro_batch` | 每个微批都同步 | 略慢，显存更省；`find_unused_params=True`（如 MoE，不同微批可能激活不同参数）时必须用它，否则报错（注释见 [olmo/config.py:L781-L782](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L781-L782)） |

注意这个分支的三个前提条件（`distributed_strategy == ddp` 且 `cfg.ddp is not None` 且 `grad_sync_mode == batch`，L797-L800）：**FSDP 与 single 策略下永远走 `nullcontext`**——FSDP 的梯度同步由其自身机制处理（u5-l4 展开），single 本来就没有多卡可同步。

#### 4.3.3 源码精读

**`train_micro_batch`**（[olmo/train.py:L759-L780](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L759-L780)）——"sum + 全局分母"的全部秘密在这 6 行：

```python
ce_loss, z_loss, logits = self.model_forward(
    micro_batch, compute_z_loss=self.cfg.softmax_auxiliary_loss, loss_reduction="sum"
)
ce_loss = ce_loss / batch_size_in_tokens        # 除的是整批 token 数，不是微批的！
...
if self.cfg.softmax_auxiliary_loss:
    z_loss = z_loss / batch_size_in_tokens      # z 用同一个分母
    loss = ce_loss + z_loss                     # 优化的目标是 ce + z 之和
else:
    loss = ce_loss
return loss, ce_loss, z_loss                    # loss 带计算图，ce/z 供日志
```

`batch_size_in_tokens` 由调用方 `train_batch` 在 L785 算好传入：`batch["input_ids"].numel()`。

**`train_batch` 的同步与精度段落**（[olmo/train.py:L794-L828](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L794-L828)）：

```python
grad_sync_context = nullcontext
if (self.cfg.distributed_strategy == DistributedStrategy.ddp
    and self.cfg.ddp is not None
    and self.cfg.ddp.grad_sync_mode == DDPGradSyncMode.batch):
    if micro_batch_idx != num_micro_batches - 1:
        grad_sync_context = self.dist_model.no_sync     # 只有非最后一块才 no_sync

with grad_sync_context():
    autocast_device = "mps" if self.device.type == "mps" else "cuda"
    with torch.autocast(autocast_device, enabled=True, dtype=self.cfg.autocast_precision):
        loss, ce_loss, z_loss = self.train_micro_batch(micro_batch, batch_size_in_tokens)
        ce_batch_loss += ce_loss.detach()
        if z_loss is not None:
            z_batch_loss += z_loss.detach()
    # Run backward pass.
    loss.backward()
```

四个要点：

- **`no_sync` 条件（L797-L803）**：三重前提 + `micro_batch_idx != num_micro_batches - 1`，与 4.3.2 的分析一致。
- **autocast 只包 forward 与损失累加（L811-L821），backward 在其外（L824）**：这是 AMP 的标准姿势——反传由 autograd 按前向保存的精度重放，不需要也不应该再包 autocast。`backward` 仍在 `grad_sync_context` 里，这是 `no_sync` 能拦住 DDP 同步的必要条件。
- **设备类型特判（L810）**：MPS 设备用 `"mps"`，其余（含 CPU）一律进 `"cuda"` 上下文。autocast 的作用域是按设备类型划分的——CPU 张量在 `"cuda"` 的 autocast 下不会被转换，所以纯 CPU 上 fp32 前向不受影响；但 `cfg.precision` 必须显式设置成合法值，否则 `train_batch` 一访问 `cfg.autocast_precision` 就抛 `ValueError`（[olmo/config.py:L1317-L1326](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1317-L1326)）。
- **内存小动作**：`del batch`（L787-L788）与 `del micro_batch`（L767-L768）都在注释里写明"以防有助于内存回收"——微批处理完立刻释放引用，让大 batch 的中间量早一步可回收。

**与上、下两讲的衔接**：

- `train_batch` 返回的 ce/z 是**本 rank** 的值。`train_step` 只在 `reduce_global_loss=True` 时做 `dist.reduce(ce, 0)` 再除以 `world_size`（[olmo/train.py:L853-L859](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L853-L859)）得到全局平均（只在 rank 0 有意义）；而 `fit()` 传的是 `should_log_this_step`（[olmo/train.py:L1226](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1226)）——**不落日志的步子连这次 reduce 都省掉**，这是主循环里少为人知的性能细节。
- `fit()` 开头对每个 batch 的两个断言（`seq_len == max_sequence_length`、`batch_size == device_train_batch_size`，[olmo/train.py:L1206-L1208](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1206-L1208)）保证了"每步批大小恒定"，这正是 4.3.1 的固定分母口径跨步可比的前提。
- loss 之后的事（NaN 检查在 [olmo/train.py:L891-L894](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L891-L894) 抛 `ValueError("nan loss encountered")`，指标 `train/CrossEntropyLoss`、`train/Perplexity = exp(loss)`、`train/ZLoss` 在 L897-L902）留给 u4-l4。

#### 4.3.4 代码实践

**实践目标**：在 CPU 上手工装配一个最小 `Trainer`，直接调用 `split_batch` / `train_batch`，验证三件事：(a) 同一 global batch 按 1 个与 2 个微批次执行，ce loss 与梯度**在浮点容差内一致**；(b) 未开 z-loss 时返回 `None`；(c) 开 `softmax_auxiliary_loss=true` 后能看到非零的 z_loss。

**操作步骤**（示例代码，保存为 `/tmp/microbatch_demo.py`，在仓库根目录运行；夹具风格对照 [conftest.py:L43-L78](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/conftest.py#L43-L78)）：

```python
# 示例代码：非项目自带文件
import torch
from torch.utils.data import DataLoader, TensorDataset

from olmo.config import (
    DataConfig, DistributedStrategy, InitFnType, ModelConfig,
    OptimizerConfig, SchedulerConfig, TokenizerConfig, TrainConfig,
)
from olmo.model import OLMo
from olmo.optim import build_optimizer, build_scheduler
from olmo.torch_util import SingleAccelerator
from olmo.train import Trainer

B, L, V = 4, 32, 256   # 批大小 4、序列长 32、词表 256


def make_trainer(microbatch_size: int, softmax_auxiliary_loss: bool) -> Trainer:
    cfg = TrainConfig(
        model=ModelConfig(
            d_model=64, n_heads=4, n_layers=2,
            vocab_size=V, embedding_size=V,
            eos_token_id=3, pad_token_id=3,
            max_sequence_length=L,
            init_fn=InitFnType.normal, init_device="cpu",
            # 三个 dropout 必须显式置 0！默认是 0.1（config.py L329/L345/L350），
            # 随机 dropout 会让两次前向不可比
            attention_dropout=0.0, residual_dropout=0.0, embedding_dropout=0.0,
        ),
        optimizer=OptimizerConfig(),     # 与 conftest 夹具同款默认值
        scheduler=SchedulerConfig(),
        data=DataConfig(),
        tokenizer=TokenizerConfig(identifier="gpt2"),
        save_folder="/tmp/microbatch-demo",
        precision="fp32",                 # 不设会在 train_batch 里触发 ValueError
        distributed_strategy=DistributedStrategy.single,  # single → no_sync 分支不生效
        device_train_microbatch_size=microbatch_size,
        softmax_auxiliary_loss=softmax_auxiliary_loss,
    )
    model = OLMo(cfg.model)
    return Trainer(
        cfg=cfg, model=model, dist_model=SingleAccelerator(model),
        optim=build_optimizer(cfg, model), scheduler=build_scheduler(cfg),
        train_loader=DataLoader(TensorDataset(torch.zeros(1))),  # 占位，本实践不迭代
        device=torch.device("cpu"), evaluators=[],
    )


# ① 两个 trainer：同一份初始权重，只差微批大小
torch.manual_seed(6198)
t_one = make_trainer(B, False)          # microbatch=4 → split_batch 早退，1 个微批
t_two = make_trainer(B // 2, False)     # microbatch=2 → 2 个微批
t_two.model.load_state_dict(t_one.model.state_dict())

# ② 同一份假数据（随机 token id，取 4..V-1 避开 eos/pad 无妨）
torch.manual_seed(42)
batch = {"input_ids": torch.randint(4, V, (B, L))}

# ③ 先看切分行为本身
for i, mb in enumerate(t_two.split_batch(batch)):
    print(f"micro-batch {i}: input_ids {tuple(mb['input_ids'].shape)}")

# ④ 分别执行 train_batch（内部完成 forward+backward）
t_one.optim.zero_grad(set_to_none=True)
ce1, z1 = t_one.train_batch(batch)
t_two.optim.zero_grad(set_to_none=True)
ce2, z2 = t_two.train_batch(batch)

print(f"1 个微批: ce={ce1.item():.6f}, z={z1}")
print(f"2 个微批: ce={ce2.item():.6f}, z={z2}")
# 切法不改变数学结果；浮点上允许 1e-5 量级差异（不同切分改变 fp32 求和顺序）
assert torch.allclose(ce1, ce2, atol=1e-5), (ce1, ce2)   # ← 核心断言：切法不影响 ce
assert z1 is None and z2 is None                          # 未开 z-loss 时恒为 None

# ⑤ 梯度也应一致（"精确等价"的另一面）
g1 = [p.grad.detach().clone() for p in t_one.model.parameters() if p.grad is not None]
g2 = [p.grad.detach().clone() for p in t_two.model.parameters() if p.grad is not None]
assert len(g1) == len(g2)
assert all(torch.allclose(a, b, atol=1e-5) for a, b in zip(g1, g2))
print("梯度一致性检查通过")

# ⑥ 开启 softmax_auxiliary_loss，观察 z_loss
t_z = make_trainer(B // 2, True)
t_z.model.load_state_dict(t_one.model.state_dict())
t_z.optim.zero_grad(set_to_none=True)
ce3, z3 = t_z.train_batch(batch)
print(f"z-loss 开启: ce={ce3.item():.6f}, z_loss={z3.item():.10f}")
assert z3 is not None and z3.item() > 0
print("z_loss 数值含义：1e-4 × Σ(logsumexp(logits))² / (B×L)")
```

**需要观察的现象**：

- 步骤 ③ 打出两个微批，形状都是 `(2, 32)`；若把 `t_one.split_batch(batch)` 打出来，只有一块 `(4, 32)`（早退分支，原样返回）。
- 步骤 ④ 两次打印的 ce 在 `atol=1e-5` 内一致（数学上精确相等；残余差异只来自 fp32 求和顺序），`z` 都是 `None`。
- 步骤 ⑥ `z_loss` 是一个很小的正数（量级取决于随机初始化的 logits；乘数是默认 `1e-4`，分母是 `B×L=128`）。

**预期结果**：脚本应当无异常跑完、所有 assert 通过。打印的具体数值**待本地验证**（编写环境未执行）。两个已知的运行前提：(a) 本实践不触碰任何集合通信（single 策略 + `nullcontext`；若想进一步调用 `train_step`，见综合实践第 3 步）；(b) 不需要 flash-attn（`cfg.fused_loss` 默认 `None`，[olmo/config.py:L1299-L1302](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1299-L1302)）。

#### 4.3.5 小练习与答案

**练习 1**：如果把 `train_batch` 循环里的条件改成"**所有**微批（包括最后一个）都包 `no_sync`"，会发生什么？
**答案**：DDP 在整个循环里都不触发梯度 all-reduce，循环结束后也不再有任何 backward 可以触发同步，于是各 rank 只带着本地累积的梯度去 `optim.step()`——参数更新错误（不同 rank 各走各的），且随训练逐步发散。这正是"最后一块必须裸跑"的原因。

**练习 2**：一个 MoE 风格的模型（不同微批可能激活不同子模块，即 `find_unused_params=True`）应该用哪种 `grad_sync_mode`？为什么 batch 模式不行？
**答案**：必须用 `micro_batch`。batch 模式的前提是"所有参数在每个微批里都被用到"，其文档明确写着"Can use this mode only when `find_unused_params` is set to False"（[olmo/config.py:L759-L764](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L759-L764)）；`DDPConfig` 的注释也要求 `find_unused_params` 时改用 `micro_batch`（[olmo/config.py:L781-L782](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L781-L782)）。

**练习 3**：假设把 `train_micro_batch` 改成 `loss_reduction="mean"`、去掉除以 `batch_size_in_tokens`，梯度累积还等价于整批一次计算吗？
**答案**：不等价。每个微批的 mean 会被等权累加，\(M\) 个微批时总 loss = \(\frac{1}{M}\sum_m \text{mean}_m\)，小微批里的每个 token 权重反而更大；只有"sum + 与切法无关的全局分母"才能让 \(\sum_m \ell_m\) 恒等于整批的 \(\frac{1}{T}\sum_t \text{ce}_t\)。这也是 4.3.4 实践里两个 assert 能通过的数学根据。

## 5. 综合实践

把 4.3.4 的脚本升级成一个**"梯度累积审计器"**，一次任务串起本讲三个模块。逐项完成并记录现象：

**第 1 步：不整除切分依然等价。** 构造第三个 trainer：`make_trainer(microbatch_size=3, ...)`（`B=4` 不能被 3 整除）。先打印 `split_batch` 的输出（预期两块：`(3, 32)` 与 `(1, 32)`），再跑 `train_batch`，与 `ce1` 对比。

- 预期：loss 与梯度仍在浮点容差内与 1 微批、2 微批的运行一致——因为分母恒为 \(B \times L = 128\)，与切法完全解耦。数值待本地验证。

**第 2 步：观察"固定分母"的口径。** 给批字典加 padding：`attention_mask = [1]*16 + [0]*16`，并把 `input_ids` 的后半填成 pad id（3）：

```python
batch_pad = {
    "input_ids": torch.randint(4, V, (B, L)),
    "attention_mask": torch.cat([torch.ones(B, 16), torch.zeros(B, 16)], dim=1),
}
batch_pad["input_ids"][:, 16:] = 3   # pad_token_id
```

用它跑一次 `train_batch`，与无 padding 的结果对比。

- 预期：ce 明显变小。两个原因叠加：`get_labels` 把 pad 位置的标签涂成 `-100`（贡献清零），而分母 \(B \times L\) 不变——有效 token 减半、分母不变，loss 自然缩水（同时也说明：对比不同 padding 程度的 run 时，绝对 loss 不可直接比）。数值待本地验证。

**第 3 步（选做）：接上完整的 train_step。** 在 4.3.4 的 `t_z` 上调用 `t_z.train_step(batch, reduce_global_loss=False)` 并打印返回的 metrics 字典。

- 预期能看到 `train/CrossEntropyLoss`、`train/Perplexity = exp(loss)`、`train/ZLoss` 等键（[olmo/train.py:L897-L902](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L897-L902)），且参数真的被更新了一步。
- 注意：`reduce_global_loss=False` 跳过了 `dist.reduce`；梯度裁剪路径里的跨 rank 归约有 `is_distributed()` 守卫（[olmo/optim.py:L158-L160](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L158-L160)，`is_distributed` 定义在 [olmo/torch_util.py:L27-L28](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py#L27-L28)），未初始化进程组时为 False，单进程可以安全走通。若你的环境报集合通信错误，先用 `torch.distributed.init_process_group` 初始化单进程组再试。此步行为待本地验证。

完成三步后，你应该能不假思索地回答：**"为什么 OLMo 的梯度累积不需要任何额外缩放系数，而有些框架需要？"**——因为 OLMo 从一开始就放弃了 per-microbatch 的 mean，改用 sum + 全局分母，缩放被吸收进了损失定义本身。

## 6. 本讲小结

- `split_batch`（[olmo/train.py:L934-L954](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L934-L954)）是纯字典重组：批大小不超过微批大小时原样早退；否则张量按 `Tensor.split` 切、列表按相同边界切，微批数 \(=\lceil B/m\rceil\)，最后一块允许不满，违规字段抛 `ValueError`。
- `train_micro_batch`（[olmo/train.py:L759-L780](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L759-L780)）以 `reduction="sum"` 算 loss，再除以**整批** token 数 \(B \times L\)——这个与切法无关的分母是梯度累积"精确等价"的全部秘诀，也决定了日志 loss 的归一化口径（分母含全部位置，含 pad）。
- `train_batch`（[olmo/train.py:L782-L830](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L782-L830)）逐微批 forward（autocast 包裹）+ backward（autocast 外）；DDP batch 模式下只有**非最后**一个微批进 `no_sync`，最后一块的 backward 触发唯一一轮梯度 all-reduce；FSDP/single 走 `nullcontext`。
- 损失链条是 `get_labels`（左移 + 三 mask 涂 `-100`）→ `model_forward`（logits 丢尾、labels 丢头，展平对齐）→ `cross_entropy_loss`（可选 z-loss：\(\alpha(\log\sum e^{z})^2\)，\(\alpha=10^{-4}\)）→ 可选 `fused_loss_fn`（flash-attn，宽容差数值等价，[tests/train_test.py:L8-L23](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/train_test.py#L8-L23)）。
- 两个工程暗坑：`cfg.precision` 不设会在 `train_batch` 里抛 `ValueError`；`auxiliary_loss_multiplier` 在本仓库训练路径中**没有接线**，z-loss 乘数恒为默认 `1e-4`。

## 7. 下一步学习建议

- **u4-l4（train_step：梯度裁剪、学习率更新与指标收集）**：本讲到 `train_batch` 返回为止，下一讲补完 `train_step` 的后半程——`clip_grads_and_collect_metrics` 的两种裁剪方式、调度器如何逐参数组改写 `lr`、`optim/total_grad_norm` 等指标从哪来，以及 NaN 检查的完整位置。
- **u5-l1 / u5-l2（优化器与参数分组）**：`build_optimizer` 在实践脚本里只是"能跑就行"，值得回头精读 `LionW` 的 sign 更新与 `get_param_groups` 的 decay/no-decay 分组。
- **u5-l4（分布式策略）**：本讲的 `no_sync` 只覆盖了 DDP；FSDP 为什么不需要这个分支、`HYBRID_SHARD` 的 device_mesh 怎么算，都在那里展开。
- **复习建议**：用一条 grep 把本讲的调用链现场走一遍——`grep -n "def \(split_batch\|train_batch\|train_micro_batch\|model_forward\|get_labels\|cross_entropy_loss\)" olmo/train.py`，对着行号从下往上读一遍，检验自己能否脱稿复述 4.3.2 的流程图。
