# 分布式策略：DDP、FSDP 与混合分片

> 对应大纲：单元 5 · 第 4 讲（u5-l4）。前置：u4-l1（训练入口 scripts/train.py 全景）、u4-l3（微批次切分与梯度累积）。

## 1. 本讲目标

学完本讲，你应当能够：

1. 说出 `DistributedStrategy` 三种取值（`ddp` / `fsdp` / `single`）分别由 `scripts/train.py` 中哪段源码包装，各自有哪些启动瞬间的前置校验。
2. 解释 `FSDPWrapStrategy` 的七种取值分别把哪些模块圈成独立的 FSDP 单元，以及「单元粒度 ↔ 显存峰值 ↔ 通信次数」之间的权衡。
3. 掌握 HYBRID_SHARD 下副本数的默认推导 \(R = W / L\)、`init_device_mesh` 网格形状 \((R, W/R)\) 的含义：**第 0 维是复制维、第 1 维是分片维**。
4. 说清 `DDPGradSyncMode.batch` 与 `micro_batch` 的 `no_sync` 语义差异：何时同步、为什么 `find_unused_params=True` 时被迫逐微批同步、以及 OLMo 为什么只对 DDP 使用 `no_sync`。
5. 解释 `SingleAccelerator` 为什么存在：它的 `process_group = None` 类属性被训练循环里的哪两行代码消费。

## 2. 前置知识

先回收 u1-l3 引入的进程术语：

- **rank**：全局进程编号；**world_size（W）**：总进程数；**local_rank**：本机内的进程编号；**local_world_size（L）**：每台机器的进程数（[olmo/torch_util.py:35-54](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py#L35-L54)）。
- **数据并行（DDP）**：每个进程持有**一份完整的模型副本**，各吃不同的数据；反向传播结束后把各副本的梯度做 **all-reduce 平均**。模型多大，每张卡就得装多大。
- **FSDP（Fully Sharded Data Parallel，即 ZeRO-3 思路）**：把参数、梯度、优化器状态按进程**切分**，每张卡只存自己那一片；用到某段参数时临时 **all-gather** 拼出全量，反向后再 **reduce-scatter** 把梯度求和并切回各卡。
- 三种集合通信一句话版：

| 集合通信 | 作用 | 在哪个策略里出现 |
| --- | --- | --- |
| all-reduce | 各 rank 求和/平均后，人人持有完整结果 | DDP 梯度同步；HSDP 的副本间同步 |
| all-gather | 各 rank 交出自己那片，拼出全量 | FSDP 前向取参数（瞬时） |
| reduce-scatter | 跨 rank 求和后按块分发，每人只拿回自己那片 | FSDP 反向收梯度 |

- **显存量级直觉**：Adam + 混合精度训练下，每个参数大致需要 fp32 主参数 4 字节 + 一阶矩 4 + 二阶矩 4 + fp32 梯度 4 ≈ 16 字节（另有低精度计算副本）。设参数量为 \(N\)，则 DDP 每卡稳态约 \(16N\) 字节；FSDP FULL_SHARD 每卡约 \(16N/S\)（\(S\) 为分片组大小），再叠加「当前正在 all-gather 的 FSDP 单元」的瞬时峰值——这正是包装粒度影响显存的原因。
- **device mesh**：把 W 个 rank 排成一张逻辑网格，从而把「哪些 rank 一起分片、哪些 rank 互为副本」讲清楚。本讲的网格是二维 \((R, S)\)，\(R \cdot S = W\)。
- 承接前讲：u4-l1 给出了入口装配顺序（构建 OLMo → 逐块 compile → 激活检查点 → 三选一包装为 `dist_model` → 优化器 → Trainer）；u4-l3 证明了梯度累积的「除以整批 token 数」精确等价设计。本讲回答：**那层包装的内部到底做了什么、不同选择差在哪**。

## 3. 本讲源码地图

| 文件 | 与本讲相关的部分 | 作用 |
| --- | --- | --- |
| `scripts/train.py` | `__main__` 进程组初始化、`main()` 中 154-232 行的三分支包装、MPS/CPU 自动降级 | 三种策略的唯一装配现场 |
| `olmo/config.py` | `DistributedStrategy` / `DDPConfig` / `DDPGradSyncMode` / `FSDPWrapStrategy` / `FSDPPrecision` / `FSDPConfig`、`TrainConfig.fsdp_precision` 属性 | 全部策略配置的 schema 与精度映射 |
| `olmo/model.py` | `OLMo.get_fsdp_wrap_policy()`（1467-1560 行） | 七种包装策略的判定函数实现 |
| `olmo/torch_util.py` | rank 工具函数、`peak_gpu_memory`、`SingleAccelerator` | 分布式辅助设施与单机「占位壳」 |
| `olmo/train.py` | `model_forward`（dist_model 消费点）、`train_batch` 的 no_sync、`clip_grads_and_collect_metrics` 的 `process_group`、fit 循环中 FSDP-only 的分片保存 | 训练循环如何「消化」这层包装 |
| `configs/official-0425/OLMo2-1B-stage1.yaml` | `fsdp:` 段 | 官方 1B 配置的真实取值 |

## 4. 核心概念与源码讲解

本讲拆为 5 个最小模块：**策略选择与统一包装接口（含 SingleAccelerator）**、**DDP 包装**、**FSDP 包装与 FSDPWrapStrategy**、**HYBRID_SHARD：device mesh 与副本数**、**梯度同步模式：DDPGradSyncMode 与 no_sync**。

### 4.1 三种策略与统一包装接口

#### 4.1.1 概念说明

`DistributedStrategy` 是一个三值枚举（[olmo/config.py:741-755](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L741-L755)）：`ddp`、`fsdp`、`single`。**默认值是 `fsdp` 而不是 DDP**（[olmo/config.py:1224-1227](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1224-L1227)）——训练千亿模型时内存才是第一瓶颈，切分是默认选项。

关键设计：`Trainer` 从不直接调用裸模型，前向永远走 `self.dist_model(...)`（[olmo/train.py:731-741](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L731-L741)）。所以三种策略都必须产出一个「长得很像」的 `dist_model`：可调用（`forward`）、可 `eval()/train()`、并且**有 `process_group` 属性**。`SingleAccelerator` 就是单机路径下的占位壳——它本身不做任何分布式的动作，只负责让接口形状对齐。

#### 4.1.2 核心流程

入口装配线（承接 u4-l1）中与包装相关的一段，按执行顺序：

1. 选设备：CUDA → `cuda`；MPS → `mps`；否则 `cpu`（[scripts/train.py:69-77](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L69-L77)）。
2. 构建 OLMo（裸模型），打印参数量与「包装前峰值显存」（[scripts/train.py:138-143](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L138-L143)）。
3. 三选一包装为 `dist_model`（154-226 行，下两模块精读）。
4. 统一决定参数初始化时机（[scripts/train.py:228-230](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L228-L230)）。
5. 打印「包装后峰值显存」与包装后的模块树（[scripts/train.py:232-234](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L232-L234)）——包装前后两条显存日志是肉眼观察「FSDP 分片省了多少」的直接证据。
6. 用 `dist_model` 构建优化器、连同裸 `model` 一起交给 `Trainer`（[scripts/train.py:250-260](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L250-L260)）。

进程组本身在 `__main__` 里初始化：CUDA 用 `nccl`，MPS/CPU 用 `gloo`（[scripts/train.py:382-412](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L382-L412)）。MPS 分支还会手工补齐 `RANK`/`WORLD_SIZE`/`MASTER_ADDR`/`MASTER_PORT` 环境变量，从而支持 `python` 直启。

#### 4.1.3 源码精读

- [olmo/torch_util.py:163-171](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py#L163-L171) —— `SingleAccelerator` 全部实现，短短九行：

```python
class SingleAccelerator(torch.nn.Module):
    process_group = None          # 关键的类属性！

    def __init__(self, module: torch.nn.Module):
        super().__init__()
        self.module = module

    def forward(self, *args, **kwargs):
        return self.module(*args, **kwargs)
```

`process_group = None` 不是装饰：训练循环里有两处直接读 `self.dist_model.process_group`——收集裁剪指标时（[olmo/train.py:861-869](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L861-L869)，注释明确写着「传这个进程组是为了在 HYBRID sharding 下正确归约指标」）和收集优化器步后指标时（[olmo/train.py:904-908](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L904-L908)）。DDP 和 FSDP 实例天然带这个属性，`SingleAccelerator` 不补上就会在单机训练里 `AttributeError`。

- [scripts/train.py:221-226](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L221-L226) —— `single` 分支：把模型 `to(device)` 后包进 `SingleAccelerator`，没有任何通信。
- [scripts/train.py:427-435](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L427-L435) —— **自动降级**：MPS 机器把 `init_device` 改为 `"mps"`、策略强制 `"single"`；纯 CPU 机器同理。所以 YAML 里不写 `distributed_strategy`（默认 fsdp）也能在笔记本上安全 `python` 直启——入口会在加载配置后改写它。
- [olmo/torch_util.py:106-125](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py#L106-L125) —— `peak_gpu_memory`：无 CUDA 返回 `None`；有 CUDA 时测 `torch.cuda.max_memory_allocated`，并 `dist.reduce(..., MAX)` 汇总到 rank 0（**只有 rank 0 拿到最终值**）。入口日志里的 `int(peak_gpu_memory() or 0)` 专门兜住 `None`。
- 裸 `model` 与 `dist_model` 并存的意义：`Trainer` 里裸模型只被用于模块输出钩子与 FLOPs 统计（[olmo/train.py:710](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L710)、[olmo/train.py:1218-1219](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1218-L1219)），前反向与梯度全走 `dist_model`；两份引用还都会传给 checkpointer（u6 展开）。

#### 4.1.4 代码实践

**实践目标**：亲眼确认「CPU 机器上实际走的是 single 路径」，并看清 `SingleAccelerator` 的接口形状。

操作步骤：

1. 在 CPU 机器上执行（u4-l1 已跑过，这次带着新问题看日志）：

   ```bash
   python scripts/train.py configs/tiny/OLMo-20M.yaml --dry_run=true --save_overwrite=true
   ```

2. 在日志中定位三行：`Peak GPU Memory (MB) before ...`、`after ...`（值应为 0）以及 `log.info(dist_model)` 打出的模块树。
3. 另存一个三行验证脚本（示例代码，非仓库自带）：

```python
from olmo.config import ModelConfig
from olmo.model import OLMo
from olmo.torch_util import SingleAccelerator
import torch

model = OLMo(ModelConfig(d_model=64, n_heads=4, n_layers=2, vocab_size=256,
                         embedding_size=256, init_device="cpu"))
dist_model = SingleAccelerator(model)
print(type(dist_model.process_group), type(dist_model.module))
print(dist_model(input_ids=torch.randint(0, 256, (1, 8))).logits.shape)
```

需要观察的现象与预期结果：

- 步骤 1 日志中**不会**出现 `Wrapping model with FSDP...` 或 `Wrapping model with DDP...`——因为 [scripts/train.py:432-435](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L432-L435) 已把策略改写为 `single`；两条显存日志显示 `before single: 0` / `after single: 0`（无 CUDA 时 `peak_gpu_memory()` 返回 `None`，`or 0` 兜底）。
- 步骤 3 预期打印 `NoneType`、`OLMo` 与 `torch.Size([1, 8, 256])`（logits 末维是 embedding_size，见 u3-l1）。
- 精确日志文本与 S3 数据下载是否报错取决于环境，**待本地验证**；若 dataloader 阶段因远端数据失败，可只核对日志到 `Building model...` 之前的部分。

#### 4.1.5 小练习与答案

**练习 1**：把 `SingleAccelerator` 的 `process_group = None` 删掉会怎样？
**答案**：`train_step` 中 `self.dist_model.process_group`（[olmo/train.py:868](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L868)、[olmo/train.py:907](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L907)）会抛 `AttributeError`。DDP/FSDP 实例自带该属性，占位壳必须同形。

**练习 2**：为什么 Mac 上 YAML 不写 `distributed_strategy` 也从不报错？
**答案**：默认值是 `fsdp`，但 `__main__` 检测到 MPS 后强制改写 `cfg.distributed_strategy = "single"` 并补齐单进程环境变量（[scripts/train.py:400-409](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L400-L409)、[scripts/train.py:427-430](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L427-L430)），`single` 路径不需要任何通信。

**练习 3**：入口为什么在包装前后各打一次 `peak_gpu_memory`？
**答案**：差值直观显示策略对驻留显存的改写——FSDP 分片后「包装后」显著低于「包装前」（GPU 上）；CPU 上恒为 0。见 [scripts/train.py:143](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L143) 与 [scripts/train.py:232](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L232)。

### 4.2 DDP 包装

#### 4.2.1 概念说明

DDP（`torch.nn.parallel.DistributedDataParallel`）= **完整副本 + 梯度 all-reduce 平均**。它的优点是通信最少（每步只有一次梯度 all-reduce，没有前向取参数的 all-gather）、实现最简单、检查点天然是完整的；缺点是显存完全不分摊——7B 级别以上模型，光静态状态每卡就要 \(16N\) 字节。

对 OLMo 而言 DDP 是**非默认选项**：适合小模型、调试和快速实验。配置上它也比 FSDP「薄」——`TrainConfig.ddp` 默认 `None`，选了 DDP 才必须显式给 `cfg.ddp`（[olmo/config.py:1234-1237](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1234-L1237)）。

#### 4.2.2 核心流程

DDP 分支（[scripts/train.py:154-169](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L154-L169)）做三件事：

1. **前置校验**：`cfg.ddp` 必须存在；`init_device` 必须是 `cuda`；`find_unused_params=True` 时强制 `grad_sync_mode=micro_batch`（原因见 4.5）。
2. **先上设备再包装**：`DDP(olmo_model.to(device), find_unused_parameters=...)`——DDP 在构造时会从 rank 0 广播参数，要求模型已经真实落在 GPU 上。
3. `param_init_fn = None`，随后在包装后统一调用 `olmo_model.reset_parameters()`（[scripts/train.py:228-230](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L228-L230) 的条件对 DDP 成立）。所有 rank 都用同一个种子（`seed_all(cfg.seed)`，[scripts/train.py:129](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L129)），重置后各副本参数依然一致。

为什么 `init_device` 必须是 `cuda`？因为 OLMo 的 meta 设备延迟物化（u4-l1 讲过的「先建壳、包装时再真正分配」）只给 FSDP 实现了 `param_init_fn`；DDP 路径没有这层支持，模型必须直接在 GPU 上初始化。

#### 4.2.3 源码精读

- [scripts/train.py:154-169](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L154-L169) —— DDP 分支全文。注意 158-159 行的 `init_device` 校验与 161-164 行的组合校验：

```python
if cfg.ddp.find_unused_params is True and cfg.ddp.grad_sync_mode != DDPGradSyncMode.micro_batch:
    raise OLMoConfigurationError(
        "`find_unused_params` is set to True. DDP needs to synchronize gradients "
        "for every micro-batch to avoid errors. Set `grad_sync_mode` to `micro_batch`."
    )
```

- [olmo/config.py:775-793](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L775-L793) —— `DDPConfig` 只有两个字段：`grad_sync_mode`（默认 `batch`）与 `find_unused_params`（默认 `False`，docstring 明言遍历 autograd 图有额外开销，仅在必要时开启）。
- **DDP 没有分片检查点**：入口在训练前确定 checkpoint 类型时，DDP 被钉死为 `unsharded`，且未配置 `save_interval_unsharded` / `save_num_unsharded_checkpoints_to_keep` 时自动借用分片侧的值并打 warning（[scripts/train.py:300-314](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L300-L314)）；fit 循环里「分片保存」这道关卡整个被 `if self.cfg.distributed_strategy == DistributedStrategy.fsdp` 挡住（[olmo/train.py:1261-1273](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1261-L1273)、收尾同理 [olmo/train.py:1369-1376](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1369-L1376)）。u1-l5 说过「分片保存仅在 FSDP 下生效」，这就是代码出处。

#### 4.2.4 代码实践

**实践目标**：用最小纯 PyTorch 例子验证「DDP 的梯度 all-reduce 平均」真实发生——这是综合实践的前置热身。

操作步骤：

1. 保存以下脚本为 `mini_ddp.py`（示例代码，非仓库自带）：

```python
import torch
import torch.distributed as dist
from torch.nn.parallel import DistributedDataParallel as DDP

dist.init_process_group(backend="gloo")   # CPU 上用 gloo
rank = dist.get_rank()
torch.manual_seed(7)                      # 两个 rank 初始化出同一份权重
model = torch.nn.Linear(16, 16, bias=False)
ddp = DDP(model)

torch.manual_seed(1000 + rank)            # 数据不同，才是数据并行
x = torch.randn(8, 16)
ddp(x).pow(2).mean().backward()

g = model.weight.grad.norm()
gmax, gmin = g.clone(), g.clone()
dist.all_reduce(gmax, op=dist.ReduceOp.MAX)
dist.all_reduce(gmin, op=dist.ReduceOp.MIN)
print(f"rank{rank}: grad-norm={g.item():.6f}, max={gmax.item():.6f}, min={gmin.item():.6f}")
dist.destroy_process_group()
```

2. 运行：

   ```bash
   torchrun --nproc_per_node=2 mini_ddp.py
   ```

3. 对照组：把 `ddp = DDP(model)` 删掉、调用改为 `model(x)`，再跑一次。

需要观察的现象与预期结果：两次 all_reduce 后 `max == min`，即两个 rank 的梯度范数**逐位相同**——all-reduce 平均已经发生；对照组中两个 rank 的范数不同（各自本地梯度）。具体数值**待本地验证**。

#### 4.2.5 小练习与答案

**练习 1**：为什么 DDP 分支禁止 `init_device="meta"`？
**答案**：meta 延迟物化依赖 FSDP 的 `param_init_fn`（[scripts/train.py:176-181](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L176-L181)）；DDP 分支显式抛错（[scripts/train.py:158-159](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L158-L159)）。

**练习 2**：DDP 下配置 `save_interval: 500` 而不配置 `save_interval_unsharded`，会发生什么？
**答案**：入口打 warning 并把 `save_interval_unsharded` 设为 500、`save_num_unsharded_checkpoints_to_keep` 借用分片侧数值——因为 DDP 根本没有分片保存路径（[scripts/train.py:304-314](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L304-L314)）。

**练习 3**：既然默认策略是 fsdp，OLMo 为什么还保留 DDP？
**答案**：小模型上 DDP 通信更少、检查点无需 unshard、调试链路更简单；且 `DDPGradSyncMode` 等机制为部分参数不参与梯度的场景（如 MoE）保留了通路（见 4.5）。

### 4.3 FSDP 包装与 FSDPWrapStrategy

#### 4.3.1 概念说明

FSDP 的核心概念是 **FSDP 单元（unit）**：被同一个 FSDP 实例管理的一组参数会被打平成一个 `FlatParameter` 并按进程组切分。前向进入该单元时 all-gather 出全量参数、算完立即 reshard；反向结束时 reduce-scatter 收梯度。于是：

- **单元越大**：通信次数少，但 all-gather 的瞬时显存峰值越高（要一次拼出全量）；
- **单元越小**：驻留显存与瞬时峰值都低、通信还能和计算重叠，但通信次数变多。

**包装策略（wrapping strategy）就是回答「哪些模块各自成为一个 FSDP 单元」**。`FSDPWrapStrategy` 七种取值见 [olmo/config.py:796-826](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L796-L826)：`by_block`、`by_block_and_size`、`by_block_group`、`by_block_group_and_size`、`size_based`、`one_in_two` ~ `one_in_five`。而 `wrapping_strategy: null`（默认）表示**不设任何 auto-wrap 策略，整个模型只有顶层一个 FSDP 实例**（[olmo/config.py:852-856](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L852-L856)）——这是显存最省、通信最频繁的一端的对立面：**通信最少、单次 all-gather 峰值最大**。

切分范围（sharding_strategy）则由 PyTorch 的 `ShardingStrategy` 决定，OLMo 默认 `FULL_SHARD`（参数+梯度+优化器状态全切，[olmo/config.py:850](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L850)）。PyTorch 对各档的定义（依据 v2.2 源码 `torch/distributed/fsdp/api.py`）：`SHARD_GRAD_OP` 只切梯度与优化器状态、参数在前向后不 reshard（省掉反向前的再次 all-gather）；`HYBRID_SHARD` / `_HYBRID_SHARD_ZERO2` 见 4.4；`NO_SHARD` 等价 DDP。

#### 4.3.2 核心流程

FSDP 分支（[scripts/train.py:170-220](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L170-L220)）：

1. 取包装策略：`wrap_policy = olmo_model.get_fsdp_wrap_policy(cfg.fsdp.wrapping_strategy)`——策略判定函数由**模型自己**提供（[olmo/model.py:1467](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1467)），因为「哪些模块该打包」是模型结构知识。
2. 构造 `param_init_fn`：torch ≥ 2.1 时用一个只做 `module.to_empty(device=get_default_device())` 的 `dummy_init_fn`——注释明言「防止参数被初始化两次」（[scripts/train.py:176-181](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L176-L181)）；配合官方配置的 `init_device: meta`，FSDP 在包装时把 meta 壳物化到默认设备，随后入口在包装后统一调用 `reset_parameters()` 完成真正的（带种子的）初始化（[scripts/train.py:228-230](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L228-L230)）。torch < 2.1 时 `param_init_fn=None`，FSDP 自己会对 meta 模块调用 `reset_parameters()`（代码注释 228 行）。
3. 若是混合分片策略，构造 `device_mesh`（4.4 精读）。
4. 包装：

```python
dist_model = FSDP(
    olmo_model,
    sharding_strategy=cfg.fsdp.sharding_strategy,
    mixed_precision=cfg.fsdp_precision,     # 属性，见下
    auto_wrap_policy=wrap_policy,
    use_orig_params=cfg.fsdp.use_orig_params,  # needed for compile and some of our optimizer/parameter metrics
    limit_all_gathers=True,
    device_id=get_local_rank(),
    param_init_fn=param_init_fn,
    **hybrid_sharding_fsdp_kwargs,
)
```

几个参数的「为什么」：`use_orig_params=True`（OLMo 默认）让 FSDP 保留原始参数对象而非只暴露内部 `FlatParameter`——这是 `torch.compile` 的硬性要求，也是 u5-l2 参数组携带 `param_names` 等逐参数字段的前提（[olmo/config.py:845-848](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L845-L848)）；`limit_all_gathers=True` 是 PyTorch 的「限流器」，限制并发 all-gather 数量防止预取把显存打爆。`cfg.fsdp_precision` 是 `TrainConfig` 的属性，把 `pure`/`mixed` 两档翻译成 `MixedPrecision`（[olmo/config.py:1328-1348](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1328-L1348)）：`pure` 三个 dtype 全取 autocast 精度；`mixed` 把梯度归约保持 fp32，计算与 buffer 用低精度。

#### 4.3.3 源码精读

`get_fsdp_wrap_policy` 开头的注释值得整段读（[olmo/model.py:1467-1479](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1467-L1479)）：auto-wrap 的 `recurse` 模式「不按你期望的方式工作」——即便返回 False，PyTorch 也可能继续递归，所以 OLMo 的所有策略都在 `recurse=True` 时恒返回 True、把真正的判定全部放在 `recurse=False` 分支里。同一段还定义了 `size_based_module_to_wrap = {wte} + {ff_out 若存在}`——这就是各 `*_and_size` 策略里「大模块」的含义（注意与 PyTorch 的 `size_based` 是两回事）。

七种策略的判定核心：

- [olmo/model.py:1481-1491](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1481-L1491) —— `by_block`：`wrap = isinstance(module, OLMoBlock)`，每个 transformer 块一个单元，其余参数（词嵌入、ln_f 等）归顶层单元。
- [olmo/model.py:1492-1502](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1492-L1502) —— `by_block_and_size`：块之外再单包 `wte` 与 `ff_out`（用模块对象做集合成员判断，即按身份匹配）。
- [olmo/model.py:1503-1517](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1503-L1517) —— `by_block_group`：包装 `OLMoBlockGroup`（[olmo/model.py:1011](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1011)），要求 `block_group_size > 1` 否则抛 `OLMoConfigurationError`（1504-1507 行）。u3-l5 讲过 block group 的动机之一正是「为 FSDP 提供多块合一的包装单元」。
- [olmo/model.py:1518-1532](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1518-L1532) —— `by_block_group_and_size`：上一条再加大模块。
- [olmo/model.py:1533-1536](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1533-L1536) —— `size_based`：直接返回 PyTorch 的 `size_based_auto_wrap_policy`（子树参数量 ≥ 1e8 才包）。
- [olmo/model.py:1537-1558](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1537-L1558) —— `one_in_two` ~ `one_in_five`：`isinstance(module, OLMoBlock) and module.layer_id % c == 0`（`layer_id` 在块构造时记录，[olmo/model.py:418](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L418)），即每 c 层产生一个独立单元，介于「全打组」与「逐块」之间的折中。

官方配置的真实取值（[configs/official-0425/OLMo2-1B-stage1.yaml:92-95](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L92-L95)）：

```yaml
fsdp:
  wrapping_strategy: null    # 整模型一个顶层 FSDP 单元
  sharding_strategy: SHARD_GRAD_OP   # 只切梯度+优化器状态，参数前向后不 reshard
  precision: mixed
```

1B 模型显存绰绰有余，于是牺牲一点内存换吞吐：`SHARD_GRAD_OP` 省掉反向前的参数 re-all-gather，顶层单单元使通信轮次最少。

#### 4.3.4 代码实践

**实践目标**：不启动任何分布式，直接「问」每个包装策略会把哪些模块圈成单元。

操作步骤：保存为 `inspect_wrap_policy.py`（示例代码，非仓库自带）：

```python
from olmo.config import FSDPWrapStrategy, ModelConfig
from olmo.exceptions import OLMoConfigurationError
from olmo.model import OLMo

model = OLMo(ModelConfig(d_model=64, n_heads=4, n_layers=4, vocab_size=256,
                          embedding_size=256, init_device="cpu"))

for strategy in (FSDPWrapStrategy.by_block,
                 FSDPWrapStrategy.by_block_and_size,
                 FSDPWrapStrategy.one_in_two,
                 FSDPWrapStrategy.size_based):
    policy = model.get_fsdp_wrap_policy(strategy)
    wrapped = [name for name, mod in model.named_modules()
              if policy(mod, recurse=False, nonwrapped_numel=0)]
    print(f"{strategy}: {wrapped}")

try:
    model.get_fsdp_wrap_policy(FSDPWrapStrategy.by_block_group)
except OLMoConfigurationError as e:
    print("by_block_group ->", e)
```

需要观察的现象与预期结果：

- `by_block` → 4 个 `transformer.blocks.N`；`by_block_and_size` → 4 块 + `transformer.wte`（本例 `weight_tying` 默认 True，`ff_out` 不存在，故不在集合里，见 [olmo/model.py:1478-1479](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1478-L1479) 的 `hasattr` 判断）；
- `one_in_two` → `layer_id % 2 == 0` 的第 0、2 块；
- `size_based` → 空列表：手动调用时 `nonwrapped_numel` 恒为 0，永远够不到 1e8 阈值（真实包装时该计数由 PyTorch 在遍历中维护，这是它与 OLMo 自家 `*_and_size` 的本质区别）；
- `by_block_group` 在 `block_group_size=1` 时抛出 `OLMoConfigurationError`（[olmo/model.py:1504-1507](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1504-L1507)）。
- 精确打印顺序与文本**待本地验证**。

#### 4.3.5 小练习与答案

**练习 1**：`wrapping_strategy: null` 时模型有几个 FSDP 单元？通信与显存各是什么档位？
**答案**：1 个（顶层）。通信轮次最少，但每一步前向都要 all-gather **整个模型**的参数，瞬时峰值最高。官方 1B 配置用的就是它（[configs/official-0425/OLMo2-1B-stage1.yaml:92-95](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L92-L95)）。

**练习 2**：`by_block_group` 为什么必须 `block_group_size > 1`？
**答案**：它包装的是 `OLMoBlockGroup`；`block_group_size=1` 时模型里根本没有 group 对象，包装将无的放矢，所以模型侧直接抛错（[olmo/model.py:1504-1507](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/model.py#L1504-L1507)）。

**练习 3**：`use_orig_params=False` 会破坏 OLMo 的什么功能？
**答案**：`torch.compile` 不再可用，且优化器的逐参数指标（u5-l2 的 `param_names` 分组）失去对象基础——入口 215 行注释「needed for compile and some of our optimizer/parameter metrics」即指此。

### 4.4 HYBRID_SHARD：device mesh 与副本数

#### 4.4.1 概念说明

纯 FSDP（`FULL_SHARD`）把整个 world 当作一个分片组：省显存，但每次 all-gather/reduce-scatter 都要跨全部 \(W\) 张卡，节点间带宽成为瓶颈。混合分片（HSDP）的思路是**两级结构**：

- **组内分片**：\(S\) 张卡共同持有一份模型（参数按 \(S\) 切分）；
- **组间复制**：\(R\) 个这样的副本各自吃不同数据，副本之间只做梯度的 all-reduce（DDP 的通信方式）。

这样 all-gather 只在分片组内部跑（同节点内是 NVLink 高带宽），跨节点只传梯度。副本数 \(R\) 是关键旋钮：

\[ R = \frac{W}{L} \quad (\text{默认，即每节点一个副本，} L=\text{每节点进程数}), \qquad S = \frac{W}{R} \]

副本数越少（\(S\) 越大），单副本分片组越大、每卡稳态显存 \( \approx 16N/S \) 越小，但 all-gather 跨的机器越多；反之 \(R=W\) 时 \(S=1\)，HSDP 退化为纯 DDP。

#### 4.4.2 核心流程

仅当 `sharding_strategy` 取 `HYBRID_SHARD` 或 `_HYBRID_SHARD_ZERO2` 时触发（[scripts/train.py:185-208](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L185-L208)）：

1. **版本门槛**：device mesh 要求 torch ≥ 2.2.0，否则直接抛 `OLMoConfigurationError`（189-193 行）。
2. **副本数**：`cfg.fsdp.hybrid_sharding_num_model_replicas or (world_size // local_world_size())`——不配就用「每节点一副本」（197-199 行，与 [olmo/config.py:860-866](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L860-L866) 的 docstring 一致）。
3. **校验**：副本数必须为正（201-202 行）、必须整除 world_size（204-205 行，代码校验的是 world_size 而非 docstring 所说的「节点数」）。
4. **建 mesh**：`init_device_mesh("cuda", (R, W // R))` 并塞进 FSDP kwargs（207-208 行）。

mesh 的形状语义（依据 PyTorch v2.2 的 [`_init_process_group_state_for_hybrid_shard`](https://github.com/pytorch/pytorch/blob/v2.2.0/torch/distributed/fsdp/_init_utils.py)）：**第 0 维的子组是复制组**（`_inter_node_pg`，做副本间梯度 all-reduce），**第 1 维的子组是分片组**（`process_group`，做组内 all-gather/reduce-scatter）。`init_device_mesh` 按行优先填入全局 rank，所以 mesh 第 \(i\) 行 = 连续的 \(S\) 个 rank（默认恰好是同一节点的 \(L\) 个进程）、第 \(j\) 列 = {第 \(j\)、\(S+j\)、… 个 rank}（各副本里位置相同的进程）。

另一个 HSDP 专属细节：梯度裁剪的指标归约传的是 `self.dist_model.process_group`（[olmo/train.py:861-869](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L861-L869)）——HSDP 下 FSDP 实例的 `process_group` 是**分片组**，各 rank 只持有自己分片内的参数梯度；范数归约必须限制在分片组内，跨副本全 world 归约会把不同副本的份额重复计入，裁剪阈值就错了。这就是注释「ensures metrics are reduced correctly when we're using HYBRID sharding」的含义。

#### 4.4.3 源码精读

- [scripts/train.py:185-208](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L185-L208) —— 混合分片全部逻辑，核心四行：

```python
num_model_replicas = cfg.fsdp.hybrid_sharding_num_model_replicas or (
    get_world_size() // get_local_world_size()
)
...
device_mesh = init_device_mesh("cuda", (num_model_replicas, get_world_size() // num_model_replicas))
hybrid_sharding_fsdp_kwargs["device_mesh"] = device_mesh
```

- [olmo/config.py:829-840](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L829-L840) —— `FSDPPrecision` 两档的文档：`pure` 三 dtype 全低精度，`mixed` 归约保 fp32。注意 `init_device_mesh` 第一个参数硬编码 `"cuda"`——**HSDP 在 OLMo 里是 GPU 专属路径**。
- [olmo/torch_util.py:42-43](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/torch_util.py#L42-L43) —— `get_local_world_size` 读 `LOCAL_WORLD_SIZE` 环境变量（torchrun 注入），默认 1；这就是「默认副本数 = 节点数」的依据。

#### 4.4.4 代码实践（纸笔推演）

**实践目标**：在 4 节点 × 8 卡（\(W=32\)、\(L=8\)，rank 0-31 行优先填入 mesh）的假想集群上，推演 mesh 形状与归属。

操作步骤：逐题写下 mesh 形状、每个 rank 所在的分片组与复制组，然后对照源码检查校验结果：

1. 不配置 `hybrid_sharding_num_model_replicas`：\(R = 32/8 = 4\)，mesh 形状？
2. 配置为 2：mesh 形状？副本跨几节点？
3. 配置为 5：入口哪一行报什么错？
4. 配置为 0：哪一行报错？
5. torch 2.1.0 环境：还能走到建 mesh 吗？

参考答案（也是预期结果）：

1. mesh \((4, 8)\)；第 \(i\) 行 = rank \(8i \ldots 8i+7\)（一个节点 = 一个副本的分片组）；第 \(j\) 列 = {j, 8+j, 16+j, 24+j}（复制组，跨 4 节点 all-reduce 梯度）。每卡稳态约 \(16N/8\) 字节。
2. mesh (2, 16)；副本跨 2 节点；all-gather 需跨 1 条节点边界；每卡约 \(16N/16\)，显存更省但组内通信更贵；\(32 \% 2 = 0\) 通过校验。
3. \(32 \% 5 = 2 \ne 0\) → [scripts/train.py:204-205](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L204-L205) 抛 `must divide world size`。
4. [scripts/train.py:201-202](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L201-L202) 抛 `must be a positive integer`。
5. 不能：[scripts/train.py:189-193](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L189-L193) 要求 torch ≥ 2.2.0。

#### 4.4.5 小练习与答案

**练习 1**：为什么 `num_model_replicas` 越大，显存越不省、通信越省？
**答案**：\(R\) 大 ⇒ 分片组 \(S=W/R\) 小 ⇒ 每卡 \(16N/S\) 大；但副本多 ⇒ 单副本内 all-gather 只在更小的组内（且默认就在节点内高带宽域）进行。

**练习 2**：HSDP 下如果不把 `dist_model.process_group` 传给裁剪指标收集，会发生什么？
**答案**：归约会发生在全 world（默认组）上，把其他副本对同一参数分片的梯度份额也加进来，全局梯度范数被放大 \(R\) 倍量级，裁剪行为失真——[olmo/train.py:866-868](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L866-L868) 注释点名了这一场景。

**练习 3**：\(R = W\)（每卡一副本）时 HSDP 变成什么？
**答案**：\(S=1\)，分片组退化为单进程——没有可切分的对象，等价于纯 DDP（NO_SHARD）。

### 4.5 梯度同步模式：DDPGradSyncMode 与 no_sync

#### 4.5.1 概念说明

u4-l3 讲过梯度累积：一个全局 batch 被切成多个微批次依次前向反向。DDP 默认在**每次**反向结束就 all-reduce 梯度，于是微批次一多，通信轮次成倍增加。`DDPGradSyncMode`（[olmo/config.py:758-772](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L758-L772)）给出两档：

- **`batch`（默认）**：只有最后一个微批次触发同步，前面的微批次全部包进 `dist_model.no_sync()`——梯度在各 rank 本地累加，最后一次 all-reduce 平均。通信最少；代价是 bucket 的驻留时间更长，官方 docstring 直言「稍快但更耗显存」。
- **`micro_batch`**：每个微批次反向结束都同步。更慢但更省显存；**`find_unused_params=True` 时被强制要求**——此时不同微批次可能激活模型的不同子图，DDP 需要在每个微批次都遍历 autograd 图、把「这一批没被用到的参数」标记为 ready；若只在最后同步一次，某个参数只在微批次 0 参与计算，它的梯度就永远不会进入最终归约，得到的是脏数据。

关键的一点：两种模式的**最终梯度数值完全相同**。`no_sync` 下各微批本地累加，最后一步 all-reduce 的对象是「本地各微批之和」，对其求跨 rank 平均 = 各微批分别平均后再求和（求和与平均可交换）。

另一个容易忽略的事实：**OLMo 只对 DDP 使用 `no_sync`**。FSDP 的梯度归约本身就以分片形式进行，逐微批归约的累积与整批一次归约等价——这正是官方 FSDP 配置全部搭配 `device_train_grad_accum > 1` 且被 u4-l3 讲过的等价性测试覆盖的前提；而 PyTorch FSDP 自己的 `no_sync()` 文档明言它会改为「以全量（而非分片）形式累积梯度，直到退出上下文」——对 FSDP 反而更耗显存。所以 4.5 节的整套机制是 DDP 专属的。

#### 4.5.2 核心流程

[olmo/train.py:794-809](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L794-L809)，每个微批次循环开头决定同步上下文：

```python
grad_sync_context = nullcontext
if (
    self.cfg.distributed_strategy == DistributedStrategy.ddp
    and self.cfg.ddp is not None
    and self.cfg.ddp.grad_sync_mode == DDPGradSyncMode.batch
):
    if micro_batch_idx != num_micro_batches - 1:
        grad_sync_context = self.dist_model.no_sync
```

读法：非 DDP ⇒ 恒 `nullcontext`；DDP + `batch` 模式 ⇒ 除最后一个微批外全部 `no_sync`；DDP + `micro_batch` 模式 ⇒ 每个微批都同步（`nullcontext` 即默认行为）。入口侧的组合校验（[scripts/train.py:161-164](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L161-L164)）保证非法组合根本起不了训练。

#### 4.5.3 源码精读

- [olmo/config.py:758-772](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L758-L772) —— 两档的官方 docstring，含显存/速度权衡的原文表述。
- [olmo/config.py:785-793](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L785-L793) —— `find_unused_params` 的 docstring：允许只对子图 backward，DDP 靠遍历 autograd 图发现未用参数，开销不小，「仅在必要时开启」。
- [scripts/train.py:161-164](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L161-L164) —— 组合校验，错误信息直接告诉你改成 `micro_batch`。
- [olmo/train.py:796-803](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L796-L803) —— `no_sync` 的唯一消费点；与 u4-l3 的「除以整批 token 数」配合，保证任意切分方式下最终梯度精确一致。

#### 4.5.4 代码实践

**实践目标**：用纯 PyTorch（不依赖 olmo）复现两种模式的中间状态差异，验证「最终一致、过程不同」。

操作步骤：保存为 `nosync_demo.py`（示例代码，非仓库自带）：

```python
from contextlib import nullcontext
import torch
import torch.distributed as dist
from torch.nn.parallel import DistributedDataParallel as DDP

dist.init_process_group(backend="gloo")
rank = dist.get_rank()
torch.manual_seed(7)
model = torch.nn.Linear(16, 16, bias=False)
ddp = DDP(model)

torch.manual_seed(1000 + rank)
micro_batches = torch.randn(4, 16).chunk(2, dim=0)   # 一个 batch 切两个微批

for mode in ("micro_batch", "batch"):
    ddp.zero_grad(set_to_none=True)
    for i, mb in enumerate(micro_batches):
        if mode == "micro_batch" or i == len(micro_batches) - 1:
            ctx = nullcontext          # 正常同步
        else:
            ctx = ddp.no_sync          # DDPGradSyncMode.batch 的做法
        with ctx():
            ddp(mb).pow(2).mean().backward()
        print(f"rank{rank} mode={mode} micro{i}: "
              f"grad[0,:2]={model.weight.grad[0, :2].tolist()}")

dist.destroy_process_group()
```

运行：`torchrun --nproc_per_node=2 nosync_demo.py`。

需要观察的现象与预期结果：`micro_batch` 模式下 micro0 结束时两 rank 打印的梯度切片**已经相同**（每微批都 all-reduce）；`batch` 模式下 micro0 结束时两 rank **不同**（各持本地梯度，尚未同步），micro1 结束后转为相同；且两种模式 micro1 后的最终梯度**逐位一致**。具体数值**待本地验证**。

#### 4.5.5 小练习与答案

**练习 1**：为什么 `batch` 模式最终梯度与 `micro_batch` 模式逐位相同？
**答案**：`batch` 模式最后一次 all-reduce 作用在「本地各微批之和」上，均值 = 各微批均值的和；求和与跨 rank 平均可交换，故两种次序等价（配合 u4-l3 的整批 token 归一化）。

**练习 2**：把 `find_unused_params` 设为 True、`grad_sync_mode` 保持默认，启动时会发生什么？
**答案**：入口抛 `OLMoConfigurationError`（[scripts/train.py:161-164](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L161-L164)），提示必须 `micro_batch`，否则部分参数的梯度不会被归约。

**练习 3**：FSDP 策略下把某个微批包进 `no_sync` 会更省显存吗？
**答案**：不会——恰恰相反。PyTorch FSDP 的 `no_sync` 会以**全量**而非分片形式累积梯度；OLMo 因此只在 DDP 分支用 `no_sync`（[olmo/train.py:797-803](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L797-L803) 条件里写死了 `strategy == ddp`）。

## 5. 综合实践：双进程对比 DDP 与 FSDP

**任务**：写一段独立脚本，用 `torchrun --nproc_per_node=2`（无 GPU 时 gloo + CPU 模拟）分别以 DDP 和 FSDP 包装小 OLMo 模型，对一个假 batch 执行 backward，用 `peak_gpu_memory`（GPU）或进程峰值 RSS（CPU 近似）对比两种策略的显存/内存占用，并记录「可训练 batch 上限」的差异结论。

> 勘误与说明：大纲中的 `FSDPWrapStrategy.wrap_everything` 并不存在——「整模型打成一个单元」对应的真实配置是 `wrapping_strategy: null`（[olmo/config.py:852-856](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L852-L856)，顶层单 FSDP 实例）。本实践用 `by_block` 做逐块包装，与 `null` 的差异通过 FSDP 单元数观察。

第一步，保存脚本 `compare_ddp_fsdp.py`（示例代码，非仓库自带）：

```python
"""用法: torchrun --nproc_per_node=2 compare_ddp_fsdp.py <ddp|fsdp>
环境变量: BIG=1 用 ~85M 小模型（显存差异才可见）; BS=16/SEQ=256 调 batch 形状。"""
import os
import resource
import sys

import torch
import torch.distributed as dist
from torch.distributed.fsdp import FullyShardedDataParallel as FSDP
from torch.nn.parallel import DistributedDataParallel as DDP

from olmo.config import FSDPWrapStrategy, ModelConfig
from olmo.model import OLMo
from olmo.torch_util import peak_gpu_memory, seed_all

BIG = os.environ.get("BIG") == "1"
BS, SEQ = int(os.environ.get("BS", "8")), int(os.environ.get("SEQ", "256"))

def build_model() -> OLMo:
    cfg = (ModelConfig(d_model=1024, n_heads=16, n_layers=12, vocab_size=50257,
                       embedding_size=50304) if BIG else
           ModelConfig(d_model=128, n_heads=4, n_layers=4, vocab_size=256,
                       embedding_size=256))
    cfg.init_device = "cpu"
    return OLMo(cfg)

def rss_mb() -> float:
    # Linux 下 ru_maxrss 单位为 KB
    return resource.getrusage(resource.RUSAGE_SELF).ru_maxrss / 1024

def main() -> None:
    strategy = sys.argv[1] if len(sys.argv) > 1 else "ddp"
    use_cuda = torch.cuda.is_available()
    dist.init_process_group(backend="nccl" if use_cuda else "gloo")
    seed_all(1234)                      # 各 rank 初始化完全一致（DDP 的前提）
    rank = dist.get_rank()
    device = torch.device("cuda", rank) if use_cuda else torch.device("cpu")
    if use_cuda:
        torch.cuda.set_device(rank)

    model = build_model().to(device)
    n_params = model.num_params()

    if strategy == "ddp":
        dist_model = DDP(model)
    elif strategy == "fsdp":
        wrap_policy = model.get_fsdp_wrap_policy(FSDPWrapStrategy.by_block)
        dist_model = FSDP(model, auto_wrap_policy=wrap_policy,
                          use_orig_params=True,   # OLMo 的默认取值
                          device_id=device)        # CPU 实验必须显式传 cpu 设备
    else:
        raise ValueError(f"unknown strategy {strategy}")

    torch.manual_seed(1000 + rank)     # 各 rank 数据不同，才是数据并行
    input_ids = torch.randint(0, 256, (BS, SEQ), device=device)
    logits = dist_model(input_ids=input_ids).logits
    logits.float().pow(2).mean().backward()   # 任意可反传的假损失

    n_units = sum(1 for m in dist_model.modules() if isinstance(m, FSDP))
    print(f"[{strategy}] rank{rank}: params={n_params:,}, FSDP units={n_units}")

    if use_cuda:
        peak = peak_gpu_memory()       # 跨 rank reduce，仅 rank 0 有汇总值
        if rank == 0:
            print(f"[{strategy}] peak GPU memory = {peak:.1f} MB")
    else:
        print(f"[{strategy}] rank{rank}: peak RSS = {rss_mb():.1f} MB")

    dist.barrier()
    dist.destroy_process_group()

if __name__ == "__main__":
    main()
```

第二步，依次运行并记录（建议表格：策略 × batch 尺寸 → 峰值内存 / 是否 OOM）：

```bash
# CPU 快速冒烟（验证接线正确）
torchrun --nproc_per_node=2 compare_ddp_fsdp.py ddp
torchrun --nproc_per_node=2 compare_ddp_fsdp.py fsdp

# 显存/内存实验：放大模型，逐级加大 batch
BIG=1 BS=4  SEQ=128 torchrun --nproc_per_node=2 compare_ddp_fsdp.py ddp
BIG=1 BS=4  SEQ=128 torchrun --nproc_per_node=2 compare_ddp_fsdp.py fsdp
BIG=1 BS=8  SEQ=128 torchrun --nproc_per_node=2 compare_ddp_fsdp.py ddp   # 逐级加倍直到失败
BIG=1 BS=8  SEQ=128 torchrun --nproc_per_node=2 compare_ddp_fsdp.py fsdp
```

需要观察的现象与预期结果：

1. **结构**：`fsdp` 运行时 FSDP 单元数 = 1（顶层）+ n_layers（by_block 逐块）；`ddp` 运行时为 0。这是 4.3 包装粒度的直接可视化。
2. **内存**：同一 batch 下 FSDP 的峰值低于 DDP（GPU 上看 `peak_gpu_memory`，CPU 上看 RSS；CPU 上若差异淹没在解释器噪声里，请用 `BIG=1`——约 85M 参数 ≈ 340MB fp32，DDP 每进程需要参数 + 全量梯度 ≈ 680MB，FSDP(2 进程) 应接近其一半）。
3. **batch 上限**：逐级加倍 `BS`/`SEQ`，记录每种策略最后一个能完成 forward+backward 的档位；预期 FSDP 的可训练 batch 上限显著高于 DDP——因为 DDP 每卡驻留全量参数与梯度，而 FSDP 把它们摊到 \(S=2\) 个进程上。
4. GPU 上的绝对数值、以及 FSDP 在 gloo+CPU 下是否一切正常（个别旧版本 torch 对 CPU FSDP 支持不完整），**待本地验证**；若 FSDP+CPU 报通信相关错误，优先升级 torch 或改在 GPU 上做该实验。

两个容易踩的坑：

- **必须 ≥ 2 进程**：PyTorch FSDP 在进程组 world_size=1 时会把策略自动降级为 `NO_SHARD` 并告警，你将看不到任何分片效果。
- **`device_id=device` 不能省**：CPU 上不传它，FSDP 会把计算设备解析成 `cuda:当前卡号` 而直接出错；这与 GPU 入口写法 `device_id=get_local_rank()`（[scripts/train.py:217](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L217)）不同，是 CPU 模拟实验的特有补丁。

## 6. 本讲小结

- OLMo 的分布式策略是一个三选一枚举，默认 `fsdp`；`Trainer` 只认 `dist_model`，三种包装（DDP/FSDP/`SingleAccelerator`）都必须提供可调用的 forward 与 `process_group` 属性——后者被训练循环两处直接消费。
- DDP 路径「薄而全」：`init_device` 必须 `cuda`、没有分片检查点（入口自动把保存设置借给 unsharded 侧）、`find_unused_params=True` 强制逐微批同步。
- FSDP 的显存/通信权衡由两个旋钮控制：**切什么**（`sharding_strategy`，从 FULL_SHARD 到 SHARD_GRAD_OP 再到 HYBRID）与**按什么粒度切**（`FSDPWrapStrategy` + `wrapping_strategy: null` 顶层单单元）；判定函数由 `OLMo.get_fsdp_wrap_policy` 提供，所有策略都规避了 auto-wrap `recurse` 模式的坑。
- HSDP 用二维 device mesh \((R, W/R)\) 表达「组内分片、组间复制」：第 0 维是复制维（all-reduce 梯度），第 1 维是分片维（all-gather/reduce-scatter 参数与梯度）；默认副本数 = 节点数，且裁剪指标归约必须走分片组。
- `DDPGradSyncMode.batch` 用 `no_sync` 把梯度同步推迟到最后一个微批（更快、更耗显存），`micro_batch` 每微批同步（`find_unused_params` 的硬性要求）；两种模式最终梯度逐位一致，且 OLMo 只对 DDP 用 `no_sync`。

## 7. 下一步学习建议

1. **进入单元 6（检查点）**：本讲埋了两处伏笔——「分片检查点只在 FSDP 下保存」（[olmo/train.py:1261-1273](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1261-L1273)）与 `Trainer` 同时持有裸 `model` 与 `dist_model`。u6-l1/l2 会解释分片 checkpoint 如何在 FSDP 包装下逐 rank 写盘、又如何被 unshard 工具合并。
2. **回读两段源码补全链条**：`scripts/train.py` 的 154-232 行（本讲主线）与 [olmo/config.py:1328-1348](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L1328-L1348) 的 `fsdp_precision`（`pure` 与 `mixed` 究竟差在哪次归约）。
3. **有条件时上真机**：在 2 卡 GPU 机器上把综合实践的 `BIG=1` 换成真实 tiny 训练（`torchrun --nproc_per_node=2 scripts/train.py configs/tiny/OLMo-20M.yaml ...`，需去掉 CPU 自动降级的干扰、显式保留 `distributed_strategy: fsdp` 与 `ddp:` 段），观察 `Peak GPU Memory before/after fsdp` 两条日志的差值——那是分片策略最直接的「账单」。
