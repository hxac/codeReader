# 学习率调度器家族

> 对应大纲：单元 5 · 第 3 讲（u5-l3）。前置：u5-l1（优化器体系）、u5-l2（参数分组与权重衰减）、u4-l4（train_step 后半程）。

## 1. 本讲目标

学完本讲，你应当能够：

1. 说清 OLMo 的 `Scheduler` 与 PyTorch `torch.optim.lr_scheduler` 的本质区别：它是一个**无状态纯函数**，不持有优化器、不做内部计数。
2. 画出（或手算）`cosine_with_warmup` / `linear_with_warmup` / `inverse_sqrt_with_warmup` / `constant`（含 `constant_with_warmup`）四种曲线的形状，并解释 `t_warmup`、`alpha_f`、`warmup_min_lr`、`t_max` 各自控制曲线的哪一段。
3. 理解调度器不只调度学习率——`grad_clip_warmup_steps` / `grad_clip_warmup_factor` 还调度梯度裁剪阈值的预热。
4. 说明 `SchedulerUnits.steps` 与 `SchedulerUnits.tokens` 两种计量下，`Trainer.scheduler_current` / `scheduler_max` 各自从哪个状态字段取值，以及切换单位时 `t_warmup` / `t_max` 数值必须同步换算这个坑。
5. 解释 `BoltOnWarmupScheduler` 在 `reset_optimizer_state`（loss spike 后重启）场景下如何把一段"从 0 爬升到原曲线"的预热"焊"（bolt on）到任意内层调度器上。

## 2. 前置知识

- **学习率（learning rate）**：优化器每步更新参数的步长系数。太大会震荡甚至发散，太小则收敛慢。
- **warmup（预热）**：训练最初期不直接用峰值学习率，而是从一个小值线性爬升。直觉：Adam 系优化器刚启动时二阶矩估计尚未校准，梯度噪声也大，猛踩油门容易把参数带飞。
- **衰减（decay / annealing）**：训练后期逐步降低学习率，让模型"精修"。余弦衰减是最常用的形状——先慢降、中间快降、末端再放缓。
- **alpha_f**：曲线终点学习率的比例系数，终值 \(\eta_{min} = \alpha_f \cdot \mathrm{lr}_0\)。`alpha_f=0` 表示衰减到 0。
- **纯函数**：输出只由输入决定、不依赖也不修改任何外部状态的函数。本讲的调度器就是纯函数：`lr = f(initial_lr, step, max_steps)`。
- 承接前讲：u5-l1 讲过 `Optimizer` 基类如何把指标收集与梯度裁剪融进优化器；u5-l2 讲过参数组携带 `max_grad_norm` / `max_grad_norm_ratio` 等自定义字段；u4-l4 讲过 train_step 中"写 lr → optim.step()"的时机。本讲专门回答：**每一步的 lr 数值究竟从哪条公式来、由谁喂进度**。

## 3. 本讲源码地图

| 文件 | 与本讲相关的部分 | 作用 |
| --- | --- | --- |
| `olmo/config.py` | `SchedulerType` / `SchedulerUnits` / `SchedulerConfig` | 调度器的配置 schema：选哪种曲线、什么单位、warmup 多长 |
| `olmo/optim.py` | `Scheduler` 抽象基类 + 7 个实现 + `build_scheduler` 工厂 | 曲线公式的全部实现 |
| `olmo/train.py` | `Trainer.scheduler_current` / `scheduler_max`、train_step 中写 lr 的接线、`LRMonitor` | 把"训练进度"换算成调度器需要的 `step` / `max_steps` 参数 |
| `scripts/train.py` | 构建 scheduler 的装配点、`BoltOnWarmupScheduler.wrap` 的接线 | 入口如何组装、如何在 reset 优化器后换上新调度器 |
| `tests/optim_test.py` | 两个调度器测试 | 官方对曲线行为的断言，也是本讲实践的验算基准 |
| `configs/` | tiny / OLMo2-1B stage1 / stage2 等配置的 `scheduler:` 段 | 真实工程里各字段怎么取值 |

## 4. 核心概念与源码讲解

本讲拆为 4 个最小模块：**Scheduler 抽象**、**warmup 与衰减曲线**、**调度器单位**、**BoltOnWarmupScheduler**。

### 4.1 Scheduler 抽象：一个无状态的纯函数

#### 4.1.1 概念说明

PyTorch 自带的 `torch.optim.lr_scheduler` 体系是**有状态**的：调度器对象内部持有 `last_epoch` 计数和对 optimizer 的引用，每次调用 `scheduler.step()` 才推进。

OLMo 反其道而行：`Scheduler` 只是一个 dataclass，唯一的抽象方法签名是

```python
def get_lr(self, initial_lr: float, step: int, max_steps: int) -> float
```

- **不持有优化器**；
- **不持有进度**——"现在训练到哪了"（`step`）和"总共要练多久"（`max_steps`）都由调用方（`Trainer`）每次现喂；
- **内部没有计数器、没有需要存档的状态**。

这个设计带来两个直接好处：

1. **断点续训天然安全**：进度本身已经存在 trainer state 里（`global_step`、`global_train_tokens_seen`，见 u4-l2），恢复时把进度重新喂给纯函数即可，调度器自己无需进 checkpoint。
2. **可组合**：`MaxScheduler`（逐点取两个调度器的最大值）和 `BoltOnWarmupScheduler`（外面包一层预热）都只是"套娃"式地调用内层调度器，纯函数让组合零成本。

#### 4.1.2 核心流程

一个调度器对象的生命周期只有三步：

```text
TrainConfig(YAML)  --build_scheduler-->  某个具体 Scheduler dataclass
      |
      v
train_step 每步调用:
      lr = scheduler.get_lr(cfg.optimizer.learning_rate,   # 峰值 lr
                            trainer.scheduler_current,      # 当前进度（步数或 token 数）
                            trainer.scheduler_max)          # 总预算（同单位）
      for group in optim.param_groups: group["lr"] = lr
```

#### 4.1.3 源码精读

先看配置侧。`SchedulerConfig` 定义了所有可调字段：

- [olmo/config.py:554-561](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L554-L561) —— `SchedulerType` 枚举列出全部 7 种内置曲线名：`cosine_with_warmup`、`linear_with_warmup`、`inverse_sqrt_with_warmup`、`max_scheduler`、`constant`、`cosine_linear_envelope`、`constant_with_warmup`。
- [olmo/config.py:569-593](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L569-L593) —— `SchedulerConfig`：`name`（曲线类型，默认 cosine）、`units`（单位，默认 steps）、`t_warmup`（预热长度，默认 100）、`t_max`（可选，钉死曲线总长）、`alpha_f`（终值系数，默认 0.1）、`grad_clip_warmup_steps` / `grad_clip_warmup_factor`（裁剪阈值预热）、`warmup_min_lr`（预热起点 lr，缺省时取峰值的 10%）。每个字段的 docstring 就是最好的速查表。

再看抽象基类：

- [olmo/optim.py:650-691](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L650-L691) —— `Scheduler` 基类。三个字段（`grad_clip_warmup_steps`、`grad_clip_warmup_factor`、`warmup_min_lr`）刻意不设默认值（652-653 行注释解释了这是 dataclass 继承的顺序限制）。核心要点：
  - [olmo/optim.py:658-660](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L658-L660)：唯一的抽象方法 `get_lr(initial_lr, step, max_steps)`；
  - [olmo/optim.py:662-685](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L662-L685)：`_get_max_grad_norm_coeff` + 两个公开包装 `get_max_grad_norm` / `get_max_grad_norm_ratio`——**调度器同时负责梯度裁剪阈值的预热**：当 `step ≤ grad_clip_warmup_steps` 时阈值乘上 `grad_clip_warmup_factor`（例如训练前 1000 步把裁剪阈值放宽 10 倍），过后恢复原值。这正是 u4-l4 里"裁剪阈值滞后一步生效、可 warmup 放宽"机制的源头；
  - [olmo/optim.py:687-690](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L687-L690)：`_linear_warmup` 是所有曲线共用的预热段实现（下一模块精读）。

- [olmo/optim.py:968-1040](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L968-L1040) —— `build_scheduler(cfg, sched_cfg=None)` 工厂：按 `sched_cfg.name` 七路分发，把 `SchedulerConfig` 的字段逐个搬运成具体调度器 dataclass 的构造参数（注意 976 行 `warmup_steps=int(sched_cfg.t_warmup)`——预热长度统一取整）。`max_scheduler` 分支（1001-1010 行）有点特殊：它递归地用 `dataclasses.replace` 把同一份配置改成 cosine 和 inverse_sqrt 各建一个，再逐点取最大——这是大模型训练里常见的"双保险"曲线（初期按 inv_sqrt 保底，后期 cosine 说了算）。

最后确认装配点：[scripts/train.py:236-238](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L236-L238) 在 `build_optimizer(cfg, dist_model)` 之后立刻 `build_scheduler(cfg)`，随后在 [scripts/train.py:250-256](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L250-L256) 塞进 `Trainer(...)` 的 `scheduler=` 参数（对应 [olmo/train.py:208-216](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L208-L216) 的 `scheduler: Scheduler` 字段）。

#### 4.1.4 代码实践

**实践目标**：亲手证明"调度器是无状态纯函数"——不经任何训练，直接构造一个调度器并调用 `get_lr`。

**操作步骤**（以下为示例代码）：

```python
from olmo.optim import ConstantScheduler

s = ConstantScheduler(grad_clip_warmup_steps=None, grad_clip_warmup_factor=None, warmup_min_lr=None)
print(s.get_lr(1e-4, step=0, max_steps=1000))        # 预期 0.0001
print(s.get_lr(1e-4, step=999_999, max_steps=10**9))  # 预期仍是 0.0001：与 step 无关

# 再构造一个"lr 恒定、但裁剪阈值有预热"的版本：
s2 = ConstantScheduler(grad_clip_warmup_steps=200, grad_clip_warmup_factor=0.1, warmup_min_lr=None)
print(s2.get_lr(1e-4, step=50, max_steps=1000))      # 预期 0.0001：lr 不受影响
print(s2.get_max_grad_norm(1.0, step=50, max_steps=1000))   # 预期 0.1：warmup 期内阈值×factor
print(s2.get_max_grad_norm(1.0, step=201, max_steps=1000))  # 预期 1.0：过了 warmup 恢复原值
```

**需要观察的现象**：同一个对象连续调用 `get_lr` 传入不同 `step`，返回值只由传入参数决定；对象身上没有任何"上次调用"的痕迹。

**预期结果**：五次打印依次为 `0.0001`、`0.0001`、`0.0001`、`0.1`、`1.0`。最后一组证明调度器确实"身兼两职"：lr 与裁剪阈值各自独立调度。（完整运行输出待本地验证。）

#### 4.1.5 小练习与答案

**练习 1**：为什么 `Scheduler` 不需要被存进 checkpoint？

答案：它是无状态纯函数，全部"状态"就是几个静态配置字段（warmup 长度、alpha_f 等），而这些字段已随 `TrainConfig` 落盘（见 u1-l4：配置随 checkpoint 走）。训练进度由 trainer state 的 `global_step` / `global_train_tokens_seen` 承载，恢复后重新喂给 `get_lr` 即可还原曲线。

**练习 2**：`get_max_grad_norm` 与 `get_max_grad_norm_ratio` 为什么要共用同一个 `_get_max_grad_norm_coeff`？

答案：固定阈值裁剪（`max_grad_norm`）与自适应比例裁剪（`max_grad_norm_ratio`，见 u4-l4）只是"阈值"的含义不同，预热逻辑完全一致——warmup 期内阈值 × `grad_clip_warmup_factor`，过后还原。共用实现避免两份相同代码。

**练习 3**：若 `grad_clip_warmup_steps=200`、`grad_clip_warmup_factor=0.1`、初始 `max_grad_norm=1.0`，第 200 步和第 201 步的生效阈值各是多少？

答案：第 200 步为 `0.1`（[olmo/optim.py:671](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L671) 的条件是 `step > grad_clip_warmup_steps` 才还原，200 不大于 200）；第 201 步为 `1.0`。

### 4.2 warmup 与衰减曲线：内置调度器家族

#### 4.2.1 概念说明

除 `constant` 外的所有曲线都由两段拼接：**线性 warmup 段** + **衰减段**。

- **warmup 段**：从 `warmup_min_lr`（缺省为峰值的 10%）线性爬升到峰值 `lr_0`。注意起点不是 0 除非你显式设 `warmup_min_lr: 0`（tiny 与官方配置都设了 0）。
- **衰减段**：从峰值走向终值 \(\eta_{min} = \alpha_f \cdot \mathrm{lr}_0\)，形状由 `name` 决定。
- `t_max`（可选）：显式钉死曲线总长。不设时衰减段自动以 `max_steps`（Trainer 喂进来的总预算）为周期终点；设置后曲线形状与实际训练长度解耦。

#### 4.2.2 核心流程

记峰值学习率为 \(\mathrm{lr}_0\)，预热长度 \(T_w\)，总长 \(T\)，且 \(\eta_{min} = \alpha_f \cdot \mathrm{lr}_0\)。

**warmup 段**（所有曲线共用，[olmo/optim.py:687-690](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L687-L690)）：

\[
\mathrm{lr}(t) = \mathrm{lr}_{min} + (\mathrm{lr}_0 - \mathrm{lr}_{min}) \cdot \frac{\min(t,\, T_w)}{T_w}, \qquad \mathrm{lr}_{min} = \texttt{warmup\_min\_lr} \;?\; 0.1\,\mathrm{lr}_0
\]

**衰减段**（记 \(t' = t - T_w\)，\(T' = T - T_w\)）：

- cosine（余弦半周期）：
  \[ \mathrm{lr}(t) = \eta_{min} + (\mathrm{lr}_0 - \eta_{min}) \cdot \frac{1 + \cos(\pi \, t' / T')}{2} \]
- linear（线性）：
  \[ \mathrm{lr}(t) = \mathrm{lr}_0 - (\mathrm{lr}_0 - \eta_{min}) \cdot \frac{t'}{T'} \]
- inverse sqrt（平方根倒数，**与总长无关**）：
  \[ \mathrm{lr}(t) = \mathrm{lr}_0 \cdot \sqrt{\frac{T_w}{t}} \]
- constant / constant_with_warmup：warmup 结束后恒为 \(\mathrm{lr}_0\)。

四条曲线的直觉对比：**cosine** 先缓后陡再缓，是大模型预训练的默认选择；**linear** 匀速下降，常用于退火阶段；**inv_sqrt** 下降无终点、越到后面越平，适合不确定总预算的训练；**constant** 用于对比实验或固定 lr 的下游任务。

每个实现的 `get_lr` 内部结构完全一致（以 cosine 为例的伪代码）：

```text
if step <  warmup_steps: return 线性 warmup
if step >= max_steps:   return eta_min          # 超出预算后钉死在终值
otherwise:             衰减公式（以 warmup 结束点为原点）
```

#### 4.2.3 源码精读

- [olmo/optim.py:687-690](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L687-L690) —— `_linear_warmup`：688 行取 `warmup_min_lr`，未设置时回退 `initial_lr * 0.10`；689 行的 `assert 0 <= warmup_min_lr < initial_lr` 是唯一的前置校验（所以峰值 lr 必须为正）。690 行的 `min(step, warmup_steps)` 保证 warmup 结束后不再增长。
- [olmo/optim.py:693-709](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L693-L709) —— `CosWithWarmup.get_lr`：700 行 `max_steps = max_steps if self.t_max is None else self.t_max`（t_max 优先）；701 行 `eta_min = initial_lr * self.alpha_f`；707-708 行把坐标系原点平移到 warmup 结束点，再套余弦公式。注意 warmup 分支排在最前——即使 `warmup_steps > max_steps` 也先完成预热。
- [olmo/optim.py:712-728](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L712-L728) —— `LinearWithWarmup`：与 cosine 同构，仅 728 行衰减公式换成线性。
- [olmo/optim.py:731-739](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L731-L739) —— `InvSqrtWithWarmup`：738 行 `del max_steps` 明确宣告不依赖总长；739 行公式的分母用 `max(self.warmup_steps, step)` 防御 step 为 0 的除零。
- [olmo/optim.py:785-789](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L785-L789) —— `ConstantScheduler`：`del step, max_steps`，恒返回 `initial_lr`。
- [olmo/optim.py:815-823](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L815-L823) —— `ConstantWithWarmupScheduler`：先线性 warmup，之后恒为峰值。
- 组合件：[olmo/optim.py:742-750](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L742-L750) `MaxScheduler` 逐点取两个子调度器的最大值；[olmo/optim.py:792-812](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L792-L812) `CosLinearEnvelope` 是余弦与线性衰减的逐点乘积（docstring 注明用于退火）。

对照真实配置（`scheduler:` 段）：

| 配置 | name | units | t_warmup | t_max | alpha_f | warmup_min_lr |
| --- | --- | --- | --- | --- | --- | --- |
| [configs/tiny/OLMo-20M.yaml:59-63](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L59-L63) | cosine_with_warmup | steps（默认） | 5000 | — | 0.1 | 0 |
| [configs/official-0425/OLMo2-1B-stage1.yaml:61-67](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L61-L67) | cosine_with_warmup | tokens | 8388608000 | 5e12 | 0.1 | 0.0 |
| [configs/official-0425/OLMo2-1B-stage2-seed42.yaml:61-64](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage2-seed42.yaml#L61-L64) | linear_with_warmup | steps（默认） | 0 | — | 0 | — |
| [configs/annealing/peteish13-anneal-from-596057-100B-legal-whammy-2-google.yaml:61-65](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/annealing/peteish13-anneal-from-596057-100B-legal-whammy-2-google.yaml#L61-L65) | linear_with_warmup | steps | 0 | — | 0 | — |

可见 OLMo-2 两阶段配方的完整叙事：**Stage 1 用 cosine 曲线、以 token 计量**；**Stage 2（退火）用 linear、无 warmup、直接衰减到 0**——退火阶段不再需要从 0 爬升（模型已训好，续训起点就是低 lr 峰值），追求的是把 loss 精修到收敛终点。

还有一个值得玩味的细节：OLMo2-1B stage1 的 `t_max: 5e12` 大于它自己的 `max_duration: 4e12T`（[configs/official-0425/OLMo2-1B-stage1.yaml:86](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L86)）。也就是说训练在余弦曲线走完 80%（4e12/5e12）时就结束了——按公式手算，结束时的 lr 约为 \(0.1\,\mathrm{lr}_0 + 0.9\,\mathrm{lr}_0 \cdot \frac{1+\cos(0.8\pi)}{2} \approx 0.186\,\mathrm{lr}_0\)（峰值 `learning_rate: 4.0e-4`，即约 7.4e-5），**并未触底**。这是刻意为之：把曲线周期设长一点，让训练收尾在下降沿的中段而非谷底。

#### 4.2.4 代码实践

**实践目标**：用 `build_scheduler` 构建官方默认的 cosine 调度器（`t_warmup=100`、`alpha_f=0.1`），打印 0→1000 每 50 步的 lr，验证三件事：warmup 段线性上升、峰值恰在 warmup 结束点、终值 = `learning_rate × alpha_f`。

**操作步骤**（以下为示例代码，在仓库根目录运行）：

```python
from olmo.config import TrainConfig
from olmo.optim import build_scheduler

cfg = TrainConfig()
# TrainConfig 的默认值：optimizer.learning_rate=1.0e-4（config.py:507），
# scheduler.name=cosine_with_warmup、units=steps、t_warmup=100、alpha_f=0.1
sched = build_scheduler(cfg)
print(type(sched).__name__)            # 预期：CosWithWarmup

initial_lr = cfg.optimizer.learning_rate
for step in range(0, 1001, 50):
    print(f"step={step:4d}  lr={sched.get_lr(initial_lr, step, max_steps=1000):.6e}")
```

**需要观察的现象**：

1. 前 100 步 lr 线性爬升（0 → 50 → 100 步应为 1e-5 → 5.5e-5 → 1e-4，因为 `warmup_min_lr` 未设置、自动取 10% 峰值）；
2. 第 100 步（warmup 结束点）达到峰值 1e-4；
3. 之后沿余弦下降，第 550 步回到中点 5.5e-5；
4. 第 1000 步及以后钉死在 1e-5 = `1e-4 × alpha_f(0.1)`。

**预期结果**（按公式手算的锚点值，完整 21 行输出待本地验证）：

| step | 0 | 50 | 100 | 550 | 1000 | >1000 |
| --- | --- | --- | --- | --- | --- | --- |
| lr | 1.0e-05 | 5.5e-05 | **1.0e-04**（峰值） | 5.5e-05 | **1.0e-05**（终值） | 1.0e-05 |

若想复现 tiny 配置"从 0 起预热"的形状，只需加一行 `cfg.scheduler.warmup_min_lr = 0`，再观察 step=0 变为 0。

#### 4.2.5 小练习与答案

**练习 1**：手算 `CosWithWarmup`（`initial_lr=0.001`、`t_warmup=200`、`alpha_f=0.1`、`warmup_min_lr=None`、`max_steps=5000`）在 `step=200` 时的 lr。

答案：`step=200` 不满足 `step < warmup_steps`（200 < 200 为假），进入衰减段；此时 `t'=0`，`cos(0)=1`，故 lr = η_min + (lr0 − η_min)·(1+1)/2 = lr0 = 0.001。**峰值恰好出现在 warmup 结束的那一刻**。

**练习 2**：`t_max` 字段什么时候有用？如果 stage1 把 `t_max: 5e12` 删掉会发生什么？

答案：`t_max` 把曲线周期与实际训练预算解耦。删掉后 `max_steps` 由 Trainer 喂入（即 `max_duration` 的 4e12 tokens），余弦在训练结束时恰好走完整个半周期、lr 触底到 η_min——曲线形状会随训练预算变化，且失去"收尾在下降沿中段"的效果。

**练习 3**：为什么 stage2 退火配置敢用 `t_warmup: 0`？预热段代码会不会除零？

答案：退火是从已收敛模型继续训练，无需从 0 爬升。`t_warmup: 0` 时 `step < warmup_steps` 恒为假，`_linear_warmup` 根本不会被调用，因此不存在除零风险（该函数只在 `step < warmup_steps` 分支内被调用，且传入的 `warmup_steps` 就是自己的参数）。

### 4.3 调度器单位：steps 与 tokens

#### 4.3.1 概念说明

`SchedulerConfig.units` 只有两种取值（[olmo/config.py:564-566](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L564-L566)）：`steps`（默认）与 `tokens`。

关键认知：**调度器本身对单位一无所知**。`get_lr(initial_lr, step, max_steps)` 里的 `step` 只是"一个表示进度的整数"。单位完全由 Trainer 决定——它决定把哪个状态字段喂进 `step`：

| units | scheduler_current 取自 | scheduler_max 取自 |
| --- | --- | --- |
| steps | `global_step`（步数计数） | `max_steps`（由 `max_duration` 换算） |
| tokens | `global_train_tokens_seen`（已训练 token 总数） | `max_tokens`（由 `max_duration` 换算） |

用 tokens 计量的动机：lr 曲线锚定在"**见过多少数据**"而非"更新了多少次"。步数会随 global batch size 变化（batch 大则步数少），而 token 数与硬件、batch 配置解耦——官方 OLMo2 stage1 用 tokens 单位，正因为它在不同硬件上的吞吐不同，但"总数据预算"是固定配方。

随之而来的最大坑：**切换 units 后，`t_warmup`、`t_max`、`grad_clip_warmup_steps` 的数值口径必须同步换算**。`t_warmup: 100` 在 steps 单位下是 100 步；在 tokens 单位下是 100 个 token——warmup 形同虚设。所以 stage1 写的是 `t_warmup: 8388608000`（token 数）。换算成步数感受一下量级：stage1 的 `global_train_batch_size=512`、`max_sequence_length=4096`，每步 2,097,152 tokens，8,388,608,000 ÷ 2,097,152 = **恰好 4000 步**的预热。

#### 4.3.2 核心流程

fit 主循环（[olmo/train.py:1198-1226](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1198-L1226)）的记账顺序决定了 `step` 参数的语义：

```text
for batch in train_loader:
    global_step += 1                                # 先记账（train.py:1210）
    global_train_tokens_seen += batch_tokens        #       （train.py:1212）
    metrics = self.train_step(batch)                # 再训练
        # train_step 内部（train.py:876-878）：
        # group["lr"] = scheduler.get_lr(
        #     cfg.optimizer.learning_rate,          # 峰值 lr（写死用全局配置，非组内值）
        #     self.scheduler_current,               # 本讲主角：按 units 取 global_step 或 tokens_seen
        #     self.scheduler_max)
```

因为先加一再训练，第 N 个 batch 的 train_step 拿到的 `scheduler_current` 是 **N（1-indexed）**——lr 在 optim.step() 之前写入参数组，当步生效；而同一处写入的 `max_grad_norm` 要到下一次 train_step 才被裁剪逻辑消费（裁剪在 [olmo/train.py:861-869](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L861-L869) 先于写入执行），滞后一步——这正是 u4-l4 已讲过的现象，其根源就在这里。

#### 4.3.3 源码精读

- [olmo/train.py:304-320](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L304-L320) —— 本讲的核心接线，两个 property 合计十几行，把 units 翻译成进度参数。`scheduler_current`：steps → `global_step`；tokens → `global_train_tokens_seen`。`scheduler_max`：steps → `max_steps`（[olmo/train.py:261-279](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L261-L279)）；tokens → `max_tokens`（[olmo/train.py:281-302](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L281-L302)，u4-l2 已拆解过其三种 `max_duration` 写法的换算）。
- [olmo/train.py:871-884](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L871-L884) —— train_step 中把 lr 与两个裁剪阈值写进每个参数组。873-875 行的 TODO 注释说明目前所有组共用 `cfg.optimizer.learning_rate` / `cfg.max_grad_norm`（尚不支持按组差异化）。
- [olmo/train.py:115-121](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L115-L121) —— `LRMonitor`：从参数组读回 lr，以 `optim/learning_rate_group{idx}` 为键进日志——你在 wandb / 控制台看到的 lr 曲线就是它。
- [olmo/train.py:408-417](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L408-L417) —— 恢复 checkpoint 时刻意"Resetting learning rate..."：不信任 checkpoint 里参数组残留的 lr，而是**以当前 config 为准**重算一遍写回。所以"改配置里的 learning_rate 后续训"是安全的。
- 两个单位错位的暗坑（读码时值得留意，本讲只陈述代码事实）：
  - 早停判断 [olmo/train.py:1067-1071](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1067-L1071) 用 `global_step > cfg.scheduler.t_warmup` 比较——steps 单位下没问题；若 units=tokens（t_warmup 是数十亿），该判断实质上长期为真/失真，早停的"warmup 保护期"语义会变形。
  - 下一模块将看到 `BoltOnWarmupScheduler.wrap` 的窗口参数也以步数传递。

#### 4.3.4 代码实践

**实践目标**：不改任何训练代码，直接观察 units 切换后 `scheduler_current` / `scheduler_max` 的取值来源变化，体会"同一份 t_warmup 数值在两种单位下含义差百万倍"。

**操作步骤**（以下为示例代码；用 `Trainer.__new__` 跳过构造函数，只为驱动这两个 property，不需要模型和数据）：

```python
from olmo.config import SchedulerUnits, TrainConfig
from olmo.train import Trainer

cfg = TrainConfig()
cfg.max_duration = 10000                  # 计划训练 10000 步
cfg.global_train_batch_size = 512
cfg.model.max_sequence_length = 1024      # 每步全局 token 数 = 512 x 1024 = 524288

def progress(units: SchedulerUnits, global_step: int) -> None:
    cfg.scheduler.units = units
    t = Trainer.__new__(Trainer)           # 跳过 __init__/__post_init__，仅演示 property
    t.cfg = cfg
    t.global_step = global_step
    t.global_train_tokens_seen = global_step * 512 * 1024
    print(f"units={units}: current={t.scheduler_current}, max={t.scheduler_max}")

progress(SchedulerUnits.steps, 5)
progress(SchedulerUnits.tokens, 5)
```

**需要观察的现象**：同一个训练进度（第 5 步），两种单位下喂给调度器的 `(current, max)` 完全不同，但比例一致。

**预期结果**（按属性公式手算，待本地验证）：

```text
units=steps:  current=5,        max=10000
units=tokens: current=2621440,   max=5242880000
```

两组的进度比例同为 0.0005——曲线"走到哪了"不变，**变的只是坐标系的刻度**。此时若不把 `t_warmup: 100` 改成 token 口径（100 步 = 52,428,800 tokens），warmup 窗口将从"100 步"缩水成"100 个 token"（不到一步），预热彻底失效。

#### 4.3.5 小练习与答案

**练习 1**：第 1 个 batch 的 train_step 计算 lr 时，`scheduler.get_lr` 收到的 `step` 参数是多少？

答案：1。因为 [olmo/train.py:1210](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L1210) 先 `global_step += 1` 再调用 train_step，所以 lr 曲线上的 step 是 1-indexed。

**练习 2**：官方 stage1 配置 `t_warmup: 8388608000`、units=tokens。若集群的 global batch size 减半（每步 token 数减半），warmup 对应的**步数**变不变？对应的**语义**变不变？

答案：token 数不变（仍是 8.39e9 tokens ≈ 2 亿页文本量级的数据预算），所以"预热期见多少数据"这一语义不变；但换算成步数会翻倍（原 4000 步变 8000 步）。这正是 tokens 单位的设计意图：lr 曲线锚定数据量而非更新次数。

**练习 3**：为什么恢复 checkpoint 时 [olmo/train.py:408-417](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L408-L417) 要"重置"学习率，而不是沿用参数组里存的 lr？

答案：调度器是无状态纯函数，恢复时的 lr 完全由 `(当前 config 的 learning_rate, 恢复后的进度)` 重新计算。显式重算保证：改小 `optimizer.learning_rate` 再续训时新值立即生效，且不依赖 checkpoint 里参数组残留的旧 lr。

### 4.4 BoltOnWarmupScheduler：重置优化器后的再热身

#### 4.4.1 概念说明

场景（u1-l5、u6-l3 都预告过）：训练中途 loss spike，诊断后想丢弃优化器状态（Adam 的一二阶矩已被坏数据污染）从当前权重续训，但**不想丢训练进度**（`reset_optimizer_state=true` 且 `reset_trainer_state=false`）。

问题：优化器状态是全新的（等效于从零启动），但内层调度器按原曲线此刻可能正处在很高的 lr——直接续训等于"全新优化器 + 峰值附近的 lr"，很容易二次爆掉。

解法：`BoltOnWarmupScheduler`——一个**装饰器**，把任意内层调度器包起来，在原曲线上"焊"一段从 0 开始的线性爬坡：

\[
\mathrm{lr}(t) =
\begin{cases}
0, & t < s \\\\
\mathrm{inner}(e) \cdot \dfrac{t - s}{e - s}, & s \le t < e \\\\
\mathrm{inner}(t), & t \ge e
\end{cases}
\quad \text{其中 } s = \texttt{warmup\_start},\; e = \texttt{warmup\_end}
\]

最妙的是爬坡段的目标值：不是爬向固定峰值，而是爬向 **`inner` 在 `warmup_end` 时刻的取值** `inner(e)`——这样爬坡终点与原曲线无缝衔接，之后原曲线原样接管。

#### 4.4.2 核心流程

```text
入口 scripts/train.py 恢复 checkpoint 时：
    if reset_optimizer_state and not reset_trainer_state:      # 丢优化器、保进度
        trainer.scheduler = BoltOnWarmupScheduler.wrap(
            trainer.scheduler,                                  # 原调度器作 inner
            trainer.global_step,                                # s：恢复时刻的步数
            trainer.global_step + cfg.scheduler.t_warmup)      # e：再热身长度 = t_warmup
之后每步 train_step 无感知：还是调 scheduler.get_lr(...)
    t < s   -> 0（实际训练中 t 从 s 起步，此分支是防护）
    s..e    -> 线性爬向 inner(e)
    t >= e  -> 原样返回 inner(t)
```

#### 4.4.3 源码精读

- [olmo/optim.py:753-782](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L753-L782) —— `BoltOnWarmupScheduler`：
  - [olmo/optim.py:759-768](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L759-L768)：`wrap` 类方法把基类三个无默认值字段填 `None`，避免调用方操心；
  - [olmo/optim.py:770-777](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L770-L777)：`get_lr` 三分支，774 行 `self.inner.get_lr(initial_lr, self.warmup_end, max_steps)` 就是"爬向衔接点"的关键——注意喂给 inner 的 step 是 `warmup_end` 而非当前 step；
  - [olmo/optim.py:779-782](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L779-L782)：`_get_max_grad_norm_coeff` 直接委托 inner——裁剪阈值的预热策略不受外层影响。
- [scripts/train.py:351-367](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L351-L367) —— 唯一的接线点：362 行条件 `reset_optimizer_state and not reset_trainer_state` 说明只有"丢优化器、保进度"这一种组合才包 BoltOn（两类状态都丢的话等效全新训练，直接走原生 warmup 即可）。注意 365-366 行的窗口参数用的是 `trainer.global_step`（步数口径）——若调度器 `units=tokens`，窗口单位与进度单位不一致，存在错位隐患；官方退火/续训配置均以 steps 为单位，恰好规避了这个问题。
- [tests/optim_test.py:18-35](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/optim_test.py#L18-L35) —— 官方测试 `test_bolt_on_warmup_scheduler`，逐条断言对应的数学事实（inner 为 `LinearWithWarmup(warmup_steps=1000, alpha_f=0.1)`，`initial_lr=1.0`，`max_steps=11000`，wrap 窗口 [5000, 6000]）：

| 断言 | 数值 | 解释 |
| --- | --- | --- |
| `get_lr(1.0, 100, …) == 0.0` | 0 | 100 < warmup_start(5000) → 冻结 |
| `get_lr(1.0, 5000, …) == 0.0` | 0 | 爬坡段起点，乘子 (5000−5000)/1000 = 0 |
| `get_lr(1.0, 5500, …) ≈ 0.25×(1+α)` | 0.275 | inner(6000)=0.55，乘子 0.5 → 0.275 |
| `get_lr(1.0, 6000, …) ≈ 0.5×(1+α)` | 0.55 | 爬坡终点 = inner(6000) = 衔接点 |
| `get_lr(1.0, 7000, …) == inner.get_lr(1.0, 7000, …)` | 相等 | 之后原曲线接管 |

其中 inner(6000) 的手算：warmup(1000) 已过，`t'=5000`、`T'=10000`，linear 公式 `1 − 0.9×(5000/10000) = 0.55`，恰好等于 `0.5×(1+0.1)`——测试里的"魔数"就是这么来的。同文件 [tests/optim_test.py:6-15](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/optim_test.py#L6-L15) 的 `test_linear_with_warmup_scheduler` 则验证了 4.2 的三个锚点：step=0 → 0.1（默认 10% 起点）、step=2000 → 1.0（峰值）、step=10000 → 0.1（终值 = lr0×alpha_f）。

#### 4.4.4 代码实践

**实践目标**：跑通官方调度器测试，并亲手复现测试里的魔数。

**操作步骤**：

1. 在仓库根目录运行（这两个测试不依赖 GPU，纯 float 断言）：

```bash
CUDA_VISIBLE_DEVICES="" python -m pytest -v tests/optim_test.py
```

2. 用 Python 交互式解释器复现魔数（示例代码）：

```python
from olmo.optim import BoltOnWarmupScheduler, LinearWithWarmup

inner = LinearWithWarmup(grad_clip_warmup_steps=None, grad_clip_warmup_factor=None,
                         warmup_steps=1000, alpha_f=0.1, warmup_min_lr=None)
wrapped = BoltOnWarmupScheduler.wrap(inner, 5000, 6000)

for t in (100, 5000, 5500, 6000, 7000):
    print(t, wrapped.get_lr(1.0, t, 11000))
```

**需要观察的现象**：wrap 之后，5000 步以前 lr 被强行压到 0；5000→6000 线性爬升；6000 之后与 inner 完全一致。

**预期结果**：5 行输出依次为 `0.0、0.0、0.275、0.55、0.46`。最后一个 0.46 是 inner 自己在 7000 步的值：`1 − 0.9×(6000/10000) = 0.46`——衔接之后各步均应与直接调用 `inner.get_lr(1.0, t, 11000)` 相等。（pytest 与脚本的完整运行输出待本地验证。）

#### 4.4.5 小练习与答案

**练习 1**：为什么爬坡段的目标是 `inner(warmup_end)` 而不是 `initial_lr`？

答案：若爬向峰值 `initial_lr`，到达 `warmup_end` 时会与原曲线出现跳变（inner 此刻未必在峰值——可能已在下降沿）。爬向 `inner(e)` 保证在衔接点两侧 lr 连续，之后曲线形状与"从未中断"完全一致。

**练习 2**：`wrap(inner, 4000, 8000)` 包住上文的 inner（`warmup_steps=1000`、`alpha_f=0.1`、`initial_lr=1.0`、`max_steps=11000`），求 `step=6000` 时的 lr。

答案：`inner(8000) = 1 − 0.9×(7000/10000) = 0.37`；乘子 `(6000−4000)/(8000−4000) = 0.5`；lr = `0.37 × 0.5 = 0.185`。

**练习 3**：既然 BoltOn 窗口内 lr 从 0 爬起，那这段时间梯度裁剪阈值也会跟着压低吗？

答案：不会。裁剪阈值走 `get_max_grad_norm` → `_get_max_grad_norm_coeff`，BoltOn 在 [olmo/optim.py:779-782](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L779-L782) 直接委托 inner，BoltOn 的窗口只影响 lr，不影响裁剪阈值的预热行为。

## 5. 综合实践

**任务：调度器巡礼——一张表看懂本讲全部内容。**

写一个独立脚本（示例代码），对同一份 `TrainConfig`（默认 `learning_rate=1e-4`、`max_steps` 固定取 1000）：

1. 用 `build_scheduler` 分别构建 4 种调度器：`cosine_with_warmup`、`linear_with_warmup`、`inverse_sqrt_with_warmup`、`constant_with_warmup`（统一设 `t_warmup=100`、`alpha_f=0.1`）；
2. 采样 `step ∈ {0, 50, 100, 300, 550, 800, 1000}`，打印一张 4×7 的 lr 对照表；
3. 把 cosine 版本用 `BoltOnWarmupScheduler.wrap(..., 200, 400)` 包一层，再采样同区间，观察 200→400 段的爬坡与 400 之后的衔接；
4. 最后把 `cfg.scheduler.units` 切到 tokens，用 4.3 实践的 `Trainer.__new__` 手法打印 `(scheduler_current, scheduler_max)`，回答：要把 `t_warmup=100` 换算成 token 口径，该乘以哪个数？（答：`tokens_per_batch = global_train_batch_size × max_sequence_length`，本配置为 512 × 1024 = 524288，即 `t_warmup` 应设 52,428,800。）

**验收标准**：

- 表中 cosine 行的 0 / 100 / 550 / 1000 四个锚点应分别等于 1e-5 / 1e-4 / 5.5e-5 / 1e-5（与 4.2 实践互相印证）；
- linear 行终值同为 1e-5，且在 step=550 与 cosine 相遇（两者在中点都是 5.5e-5）；但在前半段 linear 降得更快——step=300 处 linear 为 `1e-4 − 9e-5×(200/900) = 8.0e-5`，而 cosine 为 `1e-5 + 9e-5×(1+cos(π·200/900))/2 ≈ 8.9e-5`；
- inv_sqrt 行在 step=1000 时约为 `1e-4×√(100/1000) ≈ 3.16e-5`，且不随 `max_steps` 变化（把 max_steps 改成 2000 再算一次验证）；
- constant_with_warmup 行自 step=100 起恒为 1e-4；
- BoltOn 行在 step ∈ [200, 400) 内单调爬向 cosine 在 400 的值，step=400 与未包装版本相等。

以上锚点均由公式手算可得，完整运行输出待本地验证。若你手头有可运行环境，还可以进阶：用 `configs/custom_dataset_example.yaml`（本地小数据即可训练的示例配置，其中 `scheduler` 段见 [configs/custom_dataset_example.yaml:55-60](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/custom_dataset_example.yaml#L55-L60)，顺带演示了 `grad_clip_warmup_steps: 1000`、`grad_clip_warmup_factor: 10.0` 的真实用法）跑几步训练，在控制台日志里找 `optim/learning_rate_group0`，确认它就是本讲公式算出的数值。

## 6. 本讲小结

- OLMo 的 `Scheduler` 是**无状态纯函数** `lr = f(initial_lr, step, max_steps)`，不持有优化器与进度，因此无需进 checkpoint、天然适配断点续训与组合（`MaxScheduler`、`BoltOn`）。
- 曲线 = 线性 warmup 段（起点 `warmup_min_lr`，缺省 10% 峰值）+ 衰减段（cosine / linear / inv_sqrt / constant），终值 \(\eta_{min} = \alpha_f \cdot \mathrm{lr}_0\)；`t_max` 可把曲线周期与训练预算解耦（stage1 的 5e12 > max_duration 的 4e12，训练收尾在下降沿中段而非谷底）。
- 调度器"身兼两职"：除 lr 外还通过 `grad_clip_warmup_steps/factor` 调度梯度裁剪阈值的预热。
- `units` 决定 Trainer 喂进度用哪个计数器：steps → `global_step`/`max_steps`，tokens → `global_train_tokens_seen`/`max_tokens`；切单位必须同步换算 `t_warmup`/`t_max` 数值（stage1 的 8,388,608,000 tokens ≈ 4000 步）。
- `BoltOnWarmupScheduler` 是装饰器：`reset_optimizer_state` 续训时在原曲线上焊一段从 0 线性爬向 `inner(warmup_end)` 的再热身，衔接点之后与原曲线无缝续接。
- 恢复 checkpoint 时 lr 一律以**当前 config** 重算写回（train.py 的 "Resetting learning rate..."），所以续训前调 `optimizer.learning_rate` 是安全的。

## 7. 下一步学习建议

- **u5-l4（DDP、FSDP 与混合分片）**：本单元收官讲，进入分布式策略；届时再看 `scripts/train.py` 里优化器/调度器与 FSDP 分片模型的组装顺序会更有感觉。
- **回看 u4-l4**：把本讲的"lr 写入时机"与该讲"梯度裁剪、NaN 检测"拼成完整的 train_step 心智图。
- **预告 u6-l3（断点续训）**：本讲的 `reset_optimizer_state` + `BoltOnWarmupScheduler` 将在那里落地为一次完整的中断续训实战（含 loss spike 处置），届时可亲手验证"lr 从 warmup 重新爬升"。
- 想深入曲线设计的读者可以读 `CosLinearEnvelope`（[olmo/optim.py:792-812](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L792-L812)）与 `MaxScheduler`（[olmo/optim.py:742-750](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L742-L750)）这两个组合件，并思考：什么样的训练目标会让你需要"两条曲线取最大"？
