# 优化器体系：AdamW 与 LionW

> 单元 5 · 第 1 讲（u5-l1）
> 前置：u4-l4《train_step：梯度裁剪、学习率更新与指标收集》

## 1. 本讲目标

上一讲（u4-l4）我们从 **Trainer 的视角**走读了 `train_step`：它调用 `optim.clip_grads_and_collect_metrics()` 收集指标并裁剪梯度、按调度器把学习率写进每个参数组、调用 `optim.step()`、最后可选地取回步后指标。当时我们把优化器当成一个黑盒。

本讲打开这个黑盒。读完本讲，你应该能够：

1. 理解 [olmo/optim.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py) 中 `Optimizer` 基类的设计动机：为什么要继承 PyTorch 优化器、把「指标收集」与「梯度裁剪」融进优化器本身，以及 `get_state_for_param` / `get_post_step_metrics` 两个钩子如何工作。
2. 掌握 `LionW` 的完整实现：sign 更新方向、解耦 weight decay 公式、动量状态的组织，以及它与 Adam 系公式在 β 参数角色上的「互换」。
3. 掌握 `AdamW` 封装的「快慢双路径」设计与 `class AdamW(torch.optim.AdamW, Optimizer)` 多继承的细节，并知道 `build_optimizer` 如何按 `OptimizerType` 分发。
4. 通过动手实验，亲眼看到两种优化器更新轨迹的本质差异（恒定步长 vs 信噪比自适应步长）。

## 2. 前置知识

本讲只假设你读过 u4-l4，其余概念在这里从零讲起。

**优化器在做什么。** 训练的每个 step 里，反向传播算出每个参数 \(\theta\) 的梯度 \(g\)，优化器负责把 \(g\) 变成参数的位移 \(\Delta\theta\)。最朴素的 SGD 是 \(\Delta\theta = -\eta g\)（\(\eta\) 即学习率 lr）。现代优化器都在这之上叠加两个东西：**动量**（对历史梯度做指数滑动平均，抵抗单步噪声）和**二阶矩**（对梯度平方做滑动平均，估计每个坐标的典型波动幅度）。

**指数滑动平均（EMA）**是本讲反复出现的算子：

\[ m \leftarrow \beta\, m + (1-\beta)\, g \]

\(\beta\) 越大，平均窗口越长（约 \(1/(1-\beta)\) 步），状态越「迟钝」；\(\beta\) 越小，越紧跟当前梯度。

**耦合 vs 解耦 weight decay。** 耦合写法把衰减当成正则项加进梯度（\(g \leftarrow g + \lambda p\)），衰减强度会被动量、二阶矩等自适应机制搅在一起；解耦写法则直接在参数上乘一个略小于 1 的系数：

\[ p \leftarrow p \,(1-\eta\lambda) \]

本讲的 LionW 与 AdamW 都用**解耦**写法——名字里的 "W" 就是指 decoupled Weight decay。

**param_groups。** PyTorch 优化器把参数组织成若干「参数组」，每组是一个 dict，自带 `lr`、`betas`、`weight_decay` 等超参，也允许塞任意自定义键。OLMo 正是利用后者往参数组里塞了 4 个自定义字段（`param_names`、`sharded`、`max_grad_norm`、`max_grad_norm_ratio`），这是 4.1 节的主角，细节在下一讲 u5-l2 展开。

**sign 更新。** \(\operatorname{sign}(x)\) 逐元素取符号：正数得 +1、负数得 −1、零得 0。用 sign 当更新方向，意味着**每个坐标每步的位移大小恒等于学习率**，只有方向可变——这是 Lion 类优化器的灵魂，也是 5 节实验要验证的核心性质。

**u4-l4 回顾（三句话）。** ① 梯度裁剪有两档：固定阈值 `max_grad_norm`（按全局梯度总范数缩放）与自适应阈值 `max_grad_norm_ratio`（按每个参数历史范数的 EMA 的 ρ 倍缩放）；② 学习率当步生效、裁剪阈值滞后一步生效；③ `train/*` 指标每步都出，逐参数 `optim/*` 指标只在 W&B 日志步收集。本讲解释这些行为在优化器源码里的落点。

## 3. 本讲源码地图

| 文件 | 作用 | 本讲关注 |
| --- | --- | --- |
| [olmo/optim.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py) | 全部优化器与调度器代码 | 优化器部分 L38–L647、工厂函数 L942–L965（调度器部分留给 u5-l3） |
| [olmo/config.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py) | `OptimizerType` / `OptimizerConfig` | L499–L551 |
| [olmo/train.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py) | Trainer 对优化器的调用点 | L208–L217、L861–L910、L991–L999 |
| [tests/optim_test.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/optim_test.py) | `optim.py` 相关单测 | 注意：它测的是**调度器**（见 4.3.4 的澄清） |
| [tests/grad_norm_test.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/grad_norm_test.py) | 优化器 + 裁剪等价性测试 | 全文件，CPU 可跑 |
| [configs/tiny/OLMo-20M.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml) | tiny 训练配置 | optimizer 段 L47–L57 |

导入方式提醒（承接 u1-l1）：`olmo/__init__.py` 只 star 导入了 config / model / tokenizer 等模块，`optim` 不在其中，所以要用 `from olmo.optim import AdamW, LionW` 这样的子模块路径导入。

## 4. 核心概念与源码讲解

本讲三个最小模块：**Optimizer 基类**（4.1）、**LionW**（4.2）、**AdamW 封装与 build_optimizer**（4.3）。

### 4.1 Optimizer 基类：优化器上的「仪表盘」与「刹车」

#### 4.1.1 概念说明

PyTorch 原生优化器只承诺三件事：`step()` 更新参数、`zero_grad()` 清梯度、`state_dict()` 存状态。大规模语言模型训练还需要两件原生优化器不管的事：

1. **深度可观测性**：训练一个 7B 模型时，你需要盯着每个参数张量的梯度范数、参数范数、优化器状态（如 Adam 的一阶/二阶动量）是否健康，才能在 loss spike 之前发现问题。逐参数指标有几千项，只能在少数日志步收集。
2. **自适应梯度裁剪**：`max_grad_norm_ratio` 模式要求维护「每个参数梯度范数的指数平均」，这些状态天然属于优化器。

OLMo 的选择是：**把这两件事做进优化器基类**，让裁剪与指标收集在**同一次遍历**里完成，并让子类通过两个钩子暴露自己的内部状态。

#### 4.1.2 核心流程

每个训练 step 中（接在反向传播之后），基类参与的时序是：

```text
backward 结束（梯度已由 DDP/FSDP 聚合为全局平均）
   │
   ├─① optim.clip_grads_and_collect_metrics(global_step, collect_param_metrics, ...)
   │      ├─ part1: 本地逐参数收集 grad（恒收集）+ param/优化器状态（仅指标步）
   │      ├─ part2: 分布式时跨 rank 归约（norm 需要 all_reduce，min/max/sum 只需 reduce）
   │      └─ part3: 按每个 group 的 max_grad_norm / max_grad_norm_ratio 裁剪
   │      ★ 副作用：把 self._collecting_metrics 置为 collect_param_metrics
   ├─② Trainer 把 scheduler 算出的 lr / max_grad_norm / max_grad_norm_ratio 写进每个 group
   ├─③ optim.step()                         ← 子类实现，基类不管
   └─④ (仅指标步) optim.get_post_step_metrics(dist_model) ← 子类钩子，取回步后专属指标
```

注意 ①③ 与 u4-l4 讲过的「裁剪阈值滞后一步」相对应：本次裁剪用的是上一步 ② 写进 group 的阈值。

#### 4.1.3 源码精读

先看构造函数与两个标志位：

[olmo/optim.py:L38-L43](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L38-L43) —— `Optimizer` 继承 PyTorch 的 `OptimizerBase`，构造参数原样透传给父类，自己只登记三个字段：`_record_update_metrics`（是否记录参数更新类指标，来自配置）、`_collecting_metrics`（**运行时开关**，每步由 ① 置位，标记「当前是不是指标步」）、`_selective_updates`（零梯度坐标是否冻结）。

基类的主体是 `clip_grads_and_collect_metrics`：

[olmo/optim.py:L48-L60](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L48-L60) —— 方法签名。docstring 说明了职责：对每个带 `max_grad_norm` 字段的参数组做裁剪，同时收集指标。

[olmo/optim.py:L95-L104](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L95-L104) —— part1 的关键设计：`p.grad` **无论是否指标步都加入收集列表**（因为裁剪每步都需要范数）；指标步才额外通过 `get_state_for_param(p)` 取回子类暴露的优化器状态，并把参数本身也纳入收集。收集的统计量是每个张量的 min / max / sum（用于算 avg）/ norm，前缀形如 `grad/{name}`、`param/{name}`、`{state_key}/{name}`。

[olmo/optim.py:L148-L149](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L148-L149) 与 [L194-L204](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L194-L204) —— 用 `grad/…​.norm` 前缀筛选出梯度范数指标；单进程（非分片）分支里把它们平方求和再开根，得到 `total_grad_norm`。分布式分支（L160–L193）用一次 `all_reduce` 把 norms、sums、numels 拼起来归约——细节 u4-l4 已讲，这里只需知道所有 rank 必须拿到一致的 `total_grad_norm` 才能裁剪一致。

[olmo/optim.py:L226-L249](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L226-L249) —— part3 裁剪分发：参数组带 `max_grad_norm_ratio` 就走自适应裁剪（`_do_adaptive_clipping`，u4-l4 已精读），否则带 `max_grad_norm` 就走固定阈值裁剪，都没有则跳过。同时统计 `clipping_rate`（本步有多少比例的参数被裁剪）。

[olmo/optim.py:L322-L352](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L322-L352) —— `_do_global_fixed_clipping` 的核心三行：`clip_coef = max_norm / (total_grad_norm + 1e-6)`，`clamp(max=1.0)`，然后所有梯度乘上该系数。用「乘 clamp 后的系数」代替「if 系数<1 才乘」是为了避免 host-device 同步（注释在 L347-L348 有解释）。分母加 `1e-6` 防零除。

[olmo/optim.py:L354-L362](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L354-L362) —— 两个基类钩子，默认都是空实现：`get_post_step_metrics` 由子类返回 step 之后的专属指标（如 AdamW 的步长范数）；`get_state_for_param` 由子类返回要被 part1 收集的内部状态张量（如 AdamW 的 `exp_avg` / `exp_avg_sq`）。LionW/AdamW 各自重写它们。

Trainer 侧的四个调用点（u4-l4 已见过，此处标注行号供回查）：

- [olmo/train.py:L208-L217](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L208-L217) —— `Trainer` dataclass 持有 `optim: Optimizer` 字段（L213），类型就是本讲的基类。
- [olmo/train.py:L861-L869](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L861-L869) —— train_step 中调用 `clip_grads_and_collect_metrics`，`collect_param_metrics` 由 `should_log_optim_metrics_this_step()` 决定，并把 `dist_model.process_group` 传进去以支持 HYBRID 分片。
- [olmo/train.py:L904-L910](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L904-L910) —— 指标步取回 `get_post_step_metrics`，键名加 `optim/` 前缀后并入日志。
- [olmo/train.py:L991-L999](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L991-L999) —— `should_log_optim_metrics_this_step`：没配 wandb 直接返回 False（逐参数指标太多，只写 W&B 不写控制台），间隔由 `optimizer.metrics_log_interval` 或 wandb 的 `log_interval` 决定。

最后两个基类细节：[olmo/optim.py:L45-L46](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L45-L46) 的 `_clean_param_name` 只是把 FSDP 包装产生的 `_fsdp_wrapped_module.` 前缀从日志名里去掉；[olmo/optim.py:L826](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L826) 定义了 `PARAM_GROUP_FIELDS = ("sharded", "max_grad_norm", "max_grad_norm_ratio", "param_names")`——这四个自定义键是上面整套机制的运行前提，由 `get_param_groups` 统一注入，细节是 u5-l2 的主题。

#### 4.1.4 代码实践

**实践目标**：不开训练循环，直接手工驱动 `clip_grads_and_collect_metrics`，验证基类的「收集 + 固定阈值裁剪」行为，并亲眼看到 `get_state_for_param` 钩子如何把 AdamW 状态送进指标。

**操作步骤**（示例代码，保存为独立脚本或逐段在 REPL 中执行）：

```python
# 示例代码
import torch
from olmo.optim import AdamW

w = torch.nn.Parameter(torch.tensor([30.0, -40.0, 0.0]))
# 手工构造一个带 OLMo 约定字段的参数组（平时由 get_param_groups 生成，见 u5-l2）
group = {
    "params": [w],
    "param_names": ["demo.w"],
    "sharded": False,
    "max_grad_norm": 0.5,        # 固定阈值
    "max_grad_norm_ratio": None,
    "weight_decay": 0.0,
}
opt = AdamW([group], lr=1e-3, betas=(0.9, 0.95), eps=1e-8)

w.grad = torch.tensor([3.0, -4.0, 0.0])   # 故意让总范数 = 5 = max_grad_norm 的 10 倍
m1 = opt.clip_grads_and_collect_metrics(global_step=1, collect_param_metrics=True)
print("total_grad_norm =", m1["total_grad_norm"])
print("clipping_rate   =", m1["clipping_rate"])
print("grad/demo.w.norm =", m1["grad/demo.w.norm"])

opt.step()                                  # 用裁剪后的梯度走一步
m2 = opt.clip_grads_and_collect_metrics(global_step=2, collect_param_metrics=True)
print("grad/demo.w.norm (第二次) =", m2["grad/demo.w.norm"])
print("exp_avg/demo.w.norm (第二次) =", m2["exp_avg/demo.w.norm"])
print("exp_avg/demo.w.avg  (第二次) =", m2["exp_avg/demo.w.avg"])
```

**需要观察的现象与预期结果**（以下数值为按源码公式手工推导，**待本地验证**）：

1. `total_grad_norm = 5.0`：即 \(\sqrt{3^2+4^2+0^2}\)。
2. `clipping_rate = 1.0`：clip 系数 \(0.5/(5+10^{-6}) \approx 0.1 < 1\)，该组唯一参数被裁剪，1 个参数 / 1 个候选 = 1.0。
3. 第一次调用后梯度被就地缩放为 `[0.3, -0.4, 0.0]`，所以第二次调用的 `grad/demo.w.norm = 0.5`，且 clip 系数 ≈ 0.5/(0.5+1e-6) ≈ 0.999998，仍然小于 1——注意分母里的 `1e-6` 使得恰好等于阈值的范数也会被记为「已裁剪」。
4. `opt.step()` 之后 `exp_avg/demo.w.norm = 0.05`：AdamW 慢/快路径的一阶动量 \(m = 0.1 \times [0.3,-0.4,0]\)，范数 \(\sqrt{0.03^2+0.04^2} = 0.05\)；`exp_avg/demo.w.avg = -1/300 \approx -0.00333`。同时注意第一次调用时这两个 `exp_avg/*` 键也存在，但取值为占位符（状态还未初始化时 `get_state_for_param` 返回的 `None` 被记成 min=inf / max=0 / avg=0）——这正是 [olmo/optim.py:L108-L130](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L108-L130) 对空张量分支的处理。

本环境无法执行 Python，以上预期值请以本地运行结果为准；若与推导不符，优先检查你传的 `eps` 与 `betas`。

#### 4.1.5 小练习与答案

**练习 1**：PyTorch 自带 `torch.nn.utils.clip_grad_norm_`，OLMo 为什么还要把裁剪做进优化器？

**参考答案**：三个原因。① 自适应裁剪（`max_grad_norm_ratio`）需要「每参数梯度范数的 EMA」这种跨步状态，优化器 state 是它天然的宿主；② 裁剪需要的每参数范数与指标收集要统计的量完全重叠，放进优化器可在一次遍历里同时完成，分布式下还能把 min/max/sum/norm 拼成一次通信；③ FSDP 分片下部分参数的本地分片为空（`p.grad is None` 或 `numel()==0`），裁剪逻辑必须感知 `group["sharded"]` 标记并做跨 rank 归约，这些信息只有优化器侧拿得到。顺带一提，[tests/grad_norm_test.py:L181](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/grad_norm_test.py#L181) 正是用 `clip_grad_norm_` 作为参照系来验证 OLMo 实现的等价性。

**练习 2**：`collect_param_metrics=False` 时 `total_grad_norm` 还会计算吗？为什么？

**参考答案**：会。[olmo/optim.py:L95-L97](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L95-L97) 的注释写明「即使不收集其他指标，也要收集梯度范数供裁剪使用」；L251–L252 也强调 `total_grad_norm` 每步都算。因为固定阈值裁剪是每步都要做的正确性行为，指标收集才是可选项。

**练习 3**：`_collecting_metrics` 是谁置位、谁消费的？

**参考答案**：由 `clip_grads_and_collect_metrics` 在每步开始时置为 `collect_param_metrics`（[L60](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L60)），由稍后执行的 `step()` 消费——它是 Trainer 与优化器之间「这一步要不要记录更新指标」的无参通信信道。AdamW 的慢路径只在 `_record_update_metrics and _collecting_metrics` 同时为真时启用（见 4.3）。

### 4.2 LionW：sign 更新与解耦权重衰减

#### 4.2.1 概念说明

LionW 是 Lion（**Li**quid linking, **o**ne st**e**p sig**n** momentum；由 Google 的符号自动搜索发现，见类 docstring 引用的 [automl/lion_pytorch](https://github.com/google/automl/blob/master/lion/lion_pytorch.py)）加上解耦 weight decay 的变体。核心直觉：

- **方向来自动量与当前梯度的插值**：\(u = \beta_1 m + (1-\beta_1)g\)；
- **大小恒为学习率**：更新取 \(\operatorname{sign}(u)\)，每个坐标每步位移 \(\pm\eta\)。

这带来三个直接后果：

1. **省内存**：只需维护一个 EMA（`exp_avg`），没有 `exp_avg_sq`。对 7B 模型，这相当于省掉一个 7B 元素的 fp32 张量（约 28 GB）的优化器状态。
2. **没有 eps、没有偏差修正**：公式里不存在分母，不需要防零除的 \(\varepsilon\)，也不需要 \(1-\beta^t\) 修正。
3. **学习率要取小**：因为每个坐标的有效步长恒为 \(\eta\)，没有 Adam 系「高噪声坐标自动缩小步长」的机制，\(\eta\) 上限通常比 AdamW 小几倍。OLMo 的 `OptimizerConfig` 默认 `learning_rate=1e-4`（见 4.3.3），而 tiny 配置的 AdamW 用 `6e-4`，正是这个惯例的体现。

#### 4.2.2 核心流程

`LionW.step()` 对每个有梯度的参数执行四步（\(\eta\) 为 lr，\(\lambda\) 为 weight decay，\(g\) 为梯度，\(m\) 为 `exp_avg`）：

\[ p \leftarrow p\,(1-\eta\lambda) \qquad \text{（解耦衰减）} \]

\[ u = \beta_1 m + (1-\beta_1)\,g \qquad \text{（插值出方向）} \]

\[ p \leftarrow p - \eta\,\operatorname{sign}(u) \qquad \text{（恒定步长的 sign 更新）} \]

\[ m \leftarrow \beta_2 m + (1-\beta_2)\,g \qquad \text{（更新动量 EMA）} \]

注意一个容易踩的坑：**β 的角色与 Adam 系互换**。这里 \(\beta_1\)（配置默认 0.9）是**插值权重**——越大越依赖历史动量；\(\beta_2\)（配置默认 0.95）才是**动量 EMA 的衰减系数**。而 AdamW 里 \(\beta_1\) 管一阶矩、\(\beta_2\) 管二阶矩。同一份 `betas` 配置喂给两种优化器时，语义上是「0.9 = 快通道、0.95 = 慢通道」的对应，而不是逐位对号。

#### 4.2.3 源码精读

[olmo/optim.py:L365-L368](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L365-L368) —— 类定义与出处注释：改编自 Google automl 的 Lion 参考实现。

[olmo/optim.py:L370-L391](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L370-L391) —— 构造函数。注意默认值 `lr=1e-4`、`betas=(0.9, 0.99)`、`weight_decay=0.0` 只是兜底，实际训练中会被 `build_optimizer` 用 `OptimizerConfig` 的值覆盖（见 4.3.3）。L386–L387 给每个 group 记一个 `initial_lr` 字段：Trainer 从 checkpoint 恢复时会用它做学习率重置的记账（消费点在 [olmo/train.py:L408-L417](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L408-L417)，把 `group["lr"]` 与 `group["initial_lr"]` 都重置为配置值）。

核心更新循环只占十几行：

[olmo/optim.py:L454-L476](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L454-L476) —— `step()` 的内核：先做解耦衰减 `p.data.mul_(1 - mask * (lr * wd))`（L456）；状态初始化只建一个 `exp_avg`（L459–L461，对比 AdamW 的三个状态）；L467 按插值公式算 `update`；L472–L473 取符号并施加 `p.add_(signed_update, alpha=-lr)`；L476 用 \(\beta_2\) 更新动量。`mask` 来自 `selective_updates`：开启时 `mask = (grad != 0)`，零梯度坐标的衰减、动量全部冻结（4.2.5 练习 2）。

[olmo/optim.py:L441-L503](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L441-L503) —— 指标收集分支：仅当 `_collecting_metrics and _record_update_metrics` 时，累计 \(\langle u, \operatorname{sign}(u)\rangle\) 点积与两者的范数，暂存到 `self._update_total_dot_prod` 等三个字段。

[olmo/optim.py:L393-L430](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L393-L430) —— `get_post_step_metrics`：先断言模型是 FSDP 包装（L396–L398，说明这套指标按分片训练设计，DDP 策略下会直接 `AssertionError`）；分布式时把三个量拼一次 `dist.reduce`（L410–L424）；最后算出唯一指标 `update_cos_sim`（L426–L430）：

\[ \text{update\_cos\_sim} = \cos\big(u,\ \operatorname{sign}(u)\big) = \frac{\sum_i |u_i|}{\|u\|_2\cdot\sqrt{n}} \]

由柯西—施瓦茨不等式，该值 ∈ (0, 1]，当且仅当 \(u\) 各坐标幅度完全相等时取 1。所以 `update_cos_sim` 度量的是「插值方向本身有多接近纯符号向量」——训练中如果它持续偏低，说明各坐标梯度幅度差异很大，sign 更新丢掉的信息更多。

一个佐证「LionW 无 eps」的小考古：[olmo/config.py:L540-L551](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L540-L551) 的 `update_legacy_settings` 在把旧配置名 `decoupled_lionw` 迁移为 `lionw` 的同时，会顺手删掉旧配置里残留的 `eps` 字段——旧时代的配置确实带着 eps，如今这个参数对 LionW 已无意义。

#### 4.2.4 代码实践

**实践目标**：验证 LionW「每步位移恒为 \(\eta(1+\lambda p)\)」的性质——与梯度大小无关。

**操作步骤**（示例代码）：

```python
# 示例代码
import torch
from olmo.optim import LionW

w = torch.nn.Parameter(torch.tensor([1.0]))
opt = LionW([w], lr=1e-3, betas=(0.9, 0.95), weight_decay=0.01)

for t in range(1, 6):
    w.grad = torch.tensor([0.1])     # 恒定正梯度，步幅信息完全相同
    prev = w.data.item()
    opt.step()
    print(f"step {t}: w = {w.data.item():.8f}   |Δ| = {w.data.item() - prev:+.8f}")
```

**预期结果**（手工推导，**待本地验证**）：递推式为 \(p_{t+1} = p_t(1-\eta\lambda) - \eta\)。取 \(\eta=10^{-3}, \lambda=0.01, p_0=1\)：

| t | p（预期） | \|Δ\|（预期） |
| --- | --- | --- |
| 1 | 0.99899 | 0.00101 |
| 2 | 0.99798 | 0.00101 |
| 3 | 0.99697 | 0.00101 |
| 4 | 0.99596 | 0.00101 |
| 5 | 0.99495 | 0.00101 |

每步位移 \(\eta\lambda p_t + \eta \approx 0.00101\)，几乎逐位不变——梯度是 0.1 还是 5.0，对 LionW 的步长毫无影响（这正是 5 节综合实验要对比的第二个坐标）。如果打印出的位移不是这个值，检查是否误把 `weight_decay` 设成了 0 之外又调了 `lr`。

**进一步观察**：把梯度换成 `torch.tensor([-0.1])` 再跑 5 步，w 会以同样速度反向移动（\(\operatorname{sign}\) 翻转、步长不变）；把梯度换成 `torch.tensor([0.0])`，`update` 与 `exp_avg` 全为 0，sign(0)=0，参数只受衰减项缓慢收缩。

#### 4.2.5 小练习与答案

**练习 1**：把 `betas` 改成 `(0.5, 0.95)`，更新方向会有什么变化？

**参考答案**：\(u = 0.5m + 0.5g\)——当前梯度与动量平权，方向更「抖」，单步噪声更容易翻转 sign。极端地 \(\beta_1 \to 0\) 就退化成 \(\operatorname{sign}(g)\)，动量完全失效；\(\beta_1 \to 1\) 则几乎只信动量，对新梯度反应迟钝。0.9 是「九分信历史、一分信当下」的经验折中。

**练习 2**：`selective_updates=True` 时，梯度恰为 0 的坐标会发生什么？

**参考答案**：`mask` 中这些坐标为 False，于是 L456 的衰减项为 0、L476 的动量 EMA 不更新（`mul_(1 - 0)` 且 `add_` 被 mask 抑制）；`update` 乘上 mask 后这些坐标为 0，`sign(0)=0`，L473 的位移也为 0。即**完全冻结**。典型用途是稀疏更新的场景（如只用了部分 embedding 行），不让没被梯度「点名」的坐标被 weight decay 或噪声动量悄悄改动。

**练习 3**：LionW 的 `update_cos_sim` 为什么能衡量「方向质量」？

**参考答案**：见 4.2.3 的推导——它等于 \(\|u\|_1 / (\|u\|_2\sqrt{n})\)。若插值方向 \(u\) 各坐标幅度均匀，sign 化几乎不丢信息，值接近 1；若幅度高度不均（少数坐标主导），sign 化会扭曲方向，值明显小于 1。它是把「sign 更新损失了多少信息」折算成一个可监控的标量。

### 4.3 AdamW 封装与 build_optimizer 分发

#### 4.3.1 概念说明

OLMo 的 AdamW 不是重写，而是一个**双面壳**：平时直接委托给 PyTorch 官方的 `torch.optim.AdamW`（快路径，零额外开销）；只有在需要记录「参数更新步长」指标或启用 `selective_updates` 时，才走一份手工实现的慢路径——因为官方实现不吐出每参数的更新量，也不支持按梯度掩码冻结。

先看两个更新公式的并排对比，这是本讲最重要的对照表：

| 维度 | LionW | AdamW |
| --- | --- | --- |
| 更新形式 | \(p \leftarrow p - \eta\,\operatorname{sign}(\beta_1 m + (1-\beta_1)g)\) | \(p \leftarrow p - \eta\,\dfrac{m/(1-\beta_1^t)}{\sqrt{v/(1-\beta_2^t)}+\varepsilon}\) |
| 每坐标每步位移 | 恒为 \(\pm\eta\) | \(\eta \cdot \hat m /(\sqrt{\hat v}+\varepsilon)\)，随坐标信噪比自适应 |
| 优化器状态 | 1 个 EMA（`exp_avg`） | `step` + 2 个 EMA（`exp_avg`、`exp_avg_sq`） |
| eps / 偏差修正 | 都没有 | 都有 |
| 高噪声坐标的行为 | 照样走满 \(\eta\)（随机游走） | 步长自动收缩到 \(\hat m/\sqrt{\hat v}\) 倍 |
| lr 惯例 | 较小（`OptimizerConfig` 默认 1e-4） | 较大（tiny 配置 6e-4） |
| 仓库配置使用现状 | 配置默认值；初代 OLMo 时代名为 `decoupled_lionw` | **当前所有**官方/tiny/退火配置（见 4.3.3） |

两者的解耦 weight decay 形式相同：\(p \leftarrow p(1-\eta\lambda)\)。

#### 4.3.2 核心流程

**快/慢路径的判据**（对应 [L522](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L522)）：

```text
not (record_update_metrics 且 本步是指标步) 且 not selective_updates
        → 快路径：super().step()  （即 torch.optim.AdamW 原生实现）
否则    → 慢路径：手工实现 AdamW（可产出 step/{param}.norm / step/{param}.max 指标）
```

慢路径对每个参数执行（与官方公式逐项对应）：

1. `step_t += 1`；解耦衰减 `param.mul_(1 - mask * lr * wd)`；
2. 更新一阶矩 `exp_avg.lerp_(grad, mask*(1-β₁))` 与二阶矩 `exp_avg_sq.mul_(1 - β₂…).addcmul_(grad, grad, …)`；
3. 偏差修正：\(\hat m = m/(1-\beta_1^t)\)、\(\hat v = v/(1-\beta_2^t)\)；
4. `update = -(lr/偏修1) * exp_avg / (√v/√偏修2 + eps)`，`param.add_(update)`；
5. 收集本参数的 `‖update‖` 与 `|update|.max`，供 `get_post_step_metrics` 使用。

**build_optimizer 的装配流程**：`TrainConfig` → `get_param_groups(cfg, model)`（把参数分成 decay / no-decay 两组并注入 4 个自定义字段）→ 按 `cfg.optimizer.name` 分发到 `LionW` 或 `AdamW` → 其余 `OptimizerType` 一律 `NotImplementedError`。

#### 4.3.3 源码精读

**类定义与 MRO 坑**：

[olmo/optim.py:L506-L518](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L506-L518) —— `class AdamW(torch.optim.AdamW, Optimizer)` 是**多继承**。按 MRO（方法解析顺序），`super().__init__()` 先落到 `torch.optim.AdamW`，基类 `Optimizer.__init__` **根本不会执行**——所以 L510–L514 的注释专门说明必须在本地手工补上 `_record_update_metrics`、`_collecting_metrics`、`_selective_updates` 三个字段，否则 4.1 的整套机制会因缺字段而崩溃。这是读这段源码时最容易「想当然」的地方。

**双路径**：

[olmo/optim.py:L520-L523](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L520-L523) —— 分支判据。注意 `selective_updates=True` 会**永久**触发慢路径（即使不在指标步），因为官方实现不支持掩码。

[olmo/optim.py:L564-L601](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L564-L601) —— 慢路径的核心段：L567–L569 解耦衰减；L572–L573 两个动量更新（注意与 LionW 相反，这里 \(\beta_1\) 管一阶矩）；L577–L582 偏差修正；L590–L594 分母 \(\sqrt{v}/\sqrt{1-\beta_2^t} + \varepsilon\)（eps 加在偏修**之后**，与官方实现一致）；L600–L601 收集 `‖update‖` 与 `max|update|`。

[olmo/optim.py:L607-L608](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L607-L608) —— `get_state_for_param` 返回 `exp_avg` 与 `exp_avg_sq`：这就是 4.1.4 实验里 `exp_avg/demo.w.*` 指标的来源，也是 W&B 上 `optim/` 面板能直接画动量统计的原因。

[olmo/optim.py:L610-L647](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L610-L647) —— `get_post_step_metrics`：把慢路径攒下的每参数步长列表归约（FSDP 分片时 norms 平方 `reduce`、max 取 `ReduceOp.MAX`），产出 `step/{param}.norm` 与 `step/{param}.max` 两个指标，然后清空暂存。

**配置与工厂**：

[olmo/config.py:L499-L501](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L499-L501) —— `OptimizerType` 枚举只有两个成员：`lionw` 与 `adamw`。

[olmo/config.py:L504-L535](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L504-L535) —— `OptimizerConfig` 字段：`name` 默认 **lionw**、`learning_rate=1e-4`、`weight_decay=0.01`、`betas=(0.9, 0.95)`、`eps=1e-5`、`selective_updates`、`decay_norm_and_bias` / `decay_embeddings`（这两个是 u5-l2 的主角）、`metrics_log_interval`、`record_update_metrics`（L531–L535 的 docstring 说明了它控制的就是 4.3 的慢路径指标）。

[olmo/optim.py:L942-L965](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L942-L965) —— `build_optimizer`：先 `get_param_groups`（L943），再按名字分发。注意两个分支的参数表差异：**只有 AdamW 分支读取 `eps`**（L962）；lionw 分支（L945–L953）不读。两个分支都透传 `record_update_metrics` 与 `selective_updates`。其他名字一律 `NotImplementedError`（L964–L965）。

**配置现状（用 grep 实证）**：在当前仓库的 `configs/` 里搜 `name: lionw` 没有任何命中——包括 [configs/tiny/OLMo-20M.yaml:L47-L57](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/tiny/OLMo-20M.yaml#L47-L57)（`name: adamw`、`lr: 6.0e-4`、`weight_decay: 0.1`、`eps: 1e-8`、`betas: [0.9, 0.95]`、`metrics_log_interval: 10`）以及全部 official/annealing 配置。也就是说：**lionw 只活在配置默认值与历史迁移逻辑里，现役训练配置清一色 AdamW**。`decoupled_lionw → lionw` 的迁移代码（[olmo/config.py:L546-L549](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L546-L549)）是初代 OLMo 用它训练过的化石证据。这个事实反过来也解释了为什么 `LionW.get_post_step_metrics` 敢于直接断言 FSDP（4.2.3）——它出生时的使用场景就是 FSDP 大规模训练。

#### 4.3.4 代码实践

**实践目标**：跑通 `optim.py` 的官方测试，并弄清「哪些行为有测试保护、哪些没有」。

**操作步骤**：

```bash
# ① 本讲 manifest 指定的测试
pytest tests/optim_test.py -v

# ② 真正覆盖优化器+裁剪行为的等价性测试（CPU 可跑）
CUDA_VISIBLE_DEVICES="" pytest tests/grad_norm_test.py -v
```

**需要澄清的事实**：[tests/optim_test.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/optim_test.py) 虽以 optim 为名，内容却只有两个**调度器**测试：[L6-L16](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/optim_test.py#L6-L16) 断言 `LinearWithWarmup` 在 0/2000/10000 步的学习率与单调性；[L18-L36](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/optim_test.py#L18-L36) 断言 `BoltOnWarmupScheduler.wrap` 在窗口外为 0、窗口内线性爬升、窗口后回归内层调度。它们属于 u5-l3 的主题，本讲先跑通即可。

优化器本身（LionW/AdamW 的 `step`）没有专门单测；与它最相关的保护在 [tests/grad_norm_test.py:L226-L263](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/grad_norm_test.py#L226-L263)：`_run_olmo_optim_againt_torch_optim` 从 [test_fixtures/train_tiny.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/test_fixtures/train_tiny.yaml) 加载配置，把数据指向三个本地 fixture 文件——这里有个值得学习的技巧：它把 `.json.gz` 当**裸二进制**喂给 MemMapDataset 当 token 数组用（所以 [L93](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/grad_norm_test.py#L93) 要把 `vocab_size` 拍成 \(2^{16}\)，保证任何 uint16 值都是合法 token）——反正两个模型吃的是同一份数据，等价性对比不要求「数据是正经文本」。然后它让两份完全相同的模型分别用「torch 官方 AdamW + `clip_grad_norm_`」与「`build_optimizer` 产出的 OLMo AdamW + `clip_grads_and_collect_metrics`」训练 10 步，并在每步断言三件事（[L216-L220](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/grad_norm_test.py#L216-L220)）：裁剪后梯度逐元素一致（差异 < 1e-4）、更新后参数一致（< 1e-2）、两种实现算出的全局梯度范数一致（< 1e-6）。

**预期结果**（**待本地验证**）：① `tests/optim_test.py` 报 `2 passed`；② `tests/grad_norm_test.py` 报 `1 passed, 1 skipped`（跳过的是需要 CUDA 的 gpu 变体，见 [L266-L270](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/grad_norm_test.py#L266-L270)）。

**一个诚实的提醒**：由于该测试的配置未开 `record_update_metrics`，OLMo 侧走的是**快路径**（官方 AdamW 内核）。也就是说，慢路径那份手工实现没有直接的单测覆盖——它的正确性靠「逐行镜像官方公式」保证，这正是 4.3.5 练习 3 要你亲手验证的东西。

#### 4.3.5 小练习与答案

**练习 1**：为什么 `Optimizer.__init__` 在 `AdamW` 子类中不会被调用？

**参考答案**：Python 多继承按 MRO 解析 `super()`。`class AdamW(torch.optim.AdamW, Optimizer)` 中 `torch.optim.AdamW` 排在前面，`AdamW.__init__` 里的 `super().__init__(*args, **kwargs)` 首先命中它；基类 `Optimizer.__init__` 不在调用链上。所以三个标志位必须在 `AdamW.__init__` 里手工补——[L510-L514](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L510-L514) 的注释原文就是警告这一点。

**练习 2**：配置里写了 `optimizer.eps` 但 `name: lionw`，eps 会生效吗？

**参考答案**：不会。`build_optimizer` 的 lionw 分支（[L945-L953](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L945-L953)）的参数表里根本没有 eps；旧配置迁移逻辑还会把 eps 字段直接删掉（[olmo/config.py:L546-L549](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L546-L549)）。

**练习 3**：动手验证「快路径 = 慢路径」。构造一个参数与固定梯度，跑 50 步产生两种对照：(a) `record_update_metrics=False`（快路径）；(b) 构造后手动置 `opt._record_update_metrics = True` 并在每次 `step()` 前调用 `opt.clip_grads_and_collect_metrics(1, collect_param_metrics=True)`（慢路径），比较两份参数是否逐元素一致。

**参考答案**：应一致或在浮点舍入量级内（比如 1e-7）。若显著不一致，说明慢路径实现偏离了官方公式——这相当于给 OLMo 补上了缺失的等价性测试。提示：两份参数、两份优化器、同一梯度序列即可，**待本地验证**。

**练习 4**：`metrics_log_interval` 与 `record_update_metrics` 分别控制什么？

**参考答案**：前者控制「多久算一次指标步」（在 [olmo/train.py:L991-L999](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/train.py#L991-L999) 里决定 `collect_param_metrics`，影响基类的逐参数指标）；后者是总开关，只有它为真时 AdamW 慢路径与 LionW 的 `update_cos_sim` 才会产出。两者独立：不开 wandb 时指标步恒为 False，`record_update_metrics` 开了也没有出口。

## 5. 综合实践

### 5.1 实践目标

用一个 100 步的受控实验，把本讲的公式变成肉眼可见的轨迹，回答一个问题：**「sign 更新」和「信噪比自适应更新」到底差在哪？**

### 5.2 实验设计

不训练任何模型，直接用人工构造的梯度序列驱动两个优化器更新同一个 2 坐标参数张量：

- **坐标 0（干净信号）**：前 50 步梯度 +0.01，第 51 步起跳到 +5.0——信号方向不变，幅度放大 500 倍；
- **坐标 1（零均值抖动）**：全程 \(0.01\times(-1)^t\)——正负交替，没有净方向。

两个优化器用完全相同的超参：`lr=1e-3`、`betas=(0.9, 0.95)`、`weight_decay=0.01`。每 10 步打印参数值，并额外打印第 51–55 步的单步位移以捕捉切换时刻。

### 5.3 操作步骤（示例代码）

```python
# 示例代码：AdamW vs LionW 更新轨迹对比
import torch
from olmo.optim import AdamW, LionW

LR, WD, BETAS, STEPS = 1.0e-3, 0.01, (0.9, 0.95), 100

w_a = torch.nn.Parameter(torch.tensor([1.0, 1.0]))   # AdamW 的参数
w_l = torch.nn.Parameter(w_a.data.clone())            # LionW 的参数（同初值）
opt_a = AdamW([w_a], lr=LR, betas=BETAS, weight_decay=WD, eps=1e-8)
opt_l = LionW([w_l], lr=LR, betas=BETAS, weight_decay=WD)

grads = [torch.tensor([0.01 if t <= 50 else 5.0, 0.01 * (-1) ** t]) for t in range(1, STEPS + 1)]

print(f"{'step':>4} | {'AdamW w0':>10} {'w1':>9} {'|Δw|':>9} | {'LionW w0':>10} {'w1':>9} {'|Δw|':>9}")
for t, g in enumerate(grads, start=1):
    pa, pl = w_a.data.clone(), w_l.data.clone()
    w_a.grad, w_l.grad = g.clone(), g.clone()
    opt_a.step(); opt_l.step()
    if t % 10 == 0 or 50 <= t <= 55:
        da = (w_a.data - pa).abs().max().item()
        dl = (w_l.data - pl).abs().max().item()
        print(f"{t:4d} | {w_a.data[0]:10.6f} {w_a.data[1]:9.6f} {da:9.6f} | "
              f"{w_l.data[0]:10.6f} {w_l.data[1]:9.6f} {dl:9.6f}")
```

### 5.4 需要观察的现象与预期结果

以下预期全部由 4.2/4.3 的公式手工推导（本环境无法执行 Python，**待本地验证**；每条都附推导线索，便于对照）：

1. **前 50 步，两者几乎逐位一致地匀速前进**（坐标 0 每步 ≈ −0.00101，50 步后 ≈ 0.94950）。反直觉点：梯度只有 0.01，AdamW 并不会因此「走慢」——恒定梯度下偏差修正恰好使 \(\hat m/\sqrt{\hat v} = g/|g| = \pm 1\)，每步位移同样 ≈ lr。Adam 系的尺度不变性在这里和 LionW 的 sign 不变性**殊途同归**。
2. **第 51 步梯度放大 500 倍的瞬间**：LionW 的单步位移纹丝不动（仍 ≈ 0.00101，sign 不看幅度）；AdamW 的位移骤降到 ≈ 0.00045（一阶矩 m 以 \(1-\beta_1=0.1\) 的速度追新尺度、二阶矩 v 以 \(1-\beta_2=0.05\) 的速度追新平方，分母先到位，比值 \(\hat m/\sqrt{\hat v}\) 先探底 ≈ 0.44），随后 10~20 步内回升并轻微过冲到 ≈ 1.07 倍，最终回到 1。两种「尺度不变」机制的瞬态差异全在这一段。
3. **坐标 1（抖动坐标）单步位移差 19 倍**：LionW 每步位移恒为 0.00101，只是方向随 sign 随机翻转——在零信号坐标上做步长为 lr 的「随机游走」；AdamW 稳态每步只挪 ≈ 0.000053（\(\hat m \approx 0.053\,g\)、\(\sqrt{\hat v} = |g|\)），谨慎地几乎原地踏步。这是两种优化器哲学最尖锐的对比：**LionW 对所有坐标一视同仁地走满步长，AdamW 按信噪比分级**。
4. **终点值两者几乎相同**（坐标 0 都 ≈ 0.899）：LionW 的随机游走正负抵消、AdamW 的瞬态亏损总量很小——差异体现在**过程**（轨迹、单步位移、对噪声的暴露面），而非这个玩具设定下的终点。第 1 步两个优化器在坐标 1 上都会走满一步（AdamW 首步的偏差修正恒等于 g，也是一个有趣的小现象）。

### 5.5 第二步：跑官方测试

```bash
pytest tests/optim_test.py -v                          # 预期 2 passed（调度器测试）
CUDA_VISIBLE_DEVICES="" pytest tests/grad_norm_test.py -v   # 预期 1 passed, 1 skipped
```

结合 4.3.4 的澄清，写下你的结论：`tests/optim_test.py` 保护的是**调度器**行为；优化器 `step` 的等价性由 `grad_norm_test.py` 的双实现对照保护，且只覆盖**快路径**。如果 5.4 的实验跑通了，你就亲手补上了慢路径缺失的那块验证。

## 6. 本讲小结

- **Optimizer 基类**（[olmo/optim.py:L38-L362](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L38-L362)）把逐参数指标收集与两档梯度裁剪融进优化器本身：`_collecting_metrics` 是 Trainer 与 step 之间的通信开关，`get_state_for_param` / `get_post_step_metrics` 是子类暴露内部状态的两个钩子，四个自定义参数组字段（`param_names`、`sharded`、`max_grad_norm`、`max_grad_norm_ratio`）是这套机制的运行前提。
- **LionW** 用 \(\operatorname{sign}(\beta_1 m + (1-\beta_1)g)\) 做方向、步长恒为 \(\eta\)：单 EMA 状态（省一个与参数同形的张量）、无 eps 无偏差修正；β 角色与 Adam 互换（β₁ 插值、β₂ 动量）。其专属指标 `update_cos_sim` \(=\|u\|_1/(\sqrt{n}\|u\|_2)\) 衡量 sign 化损失了多少方向信息，且只在 FSDP 下可用。
- **AdamW 是双面壳**：平时委托 PyTorch 官方实现（快路径），指标步或 `selective_updates` 才走手工慢路径并产出 `step/{param}.norm/.max`；多继承导致基类构造函数被跳过、三个标志位必须手工补。
- **build_optimizer** 按 `OptimizerType`（仅 lionw/adamw 两个成员）分发，eps 只进 AdamW 分支；当前仓库所有现役配置都用 adamw，lionw 只留在默认值与 `decoupled_lionw` 迁移逻辑中。
- **本质差异一句话**：LionW 的每坐标步长是常数 \(\eta\)（方向自适应、幅度统一），AdamW 的每坐标步长是 \(\eta\cdot\hat m/(\sqrt{\hat v}+\varepsilon)\)（幅度随信噪比自适应）——综合实验的第 2、3 条现象就是这句话的全部证据。

## 7. 下一步学习建议

- **下一讲 u5-l2《参数分组与权重衰减策略》**：本讲反复出现的 `get_param_groups`（[olmo/optim.py:L829-L908](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L829-L908)）将正式展开——decay/no-decay 两组怎么按模块类型切分、`decay_norm_and_bias` / `decay_embeddings` 两个开关的组合行为，以及 `fix_optim_state_dict`（L911–L939）如何修复旧 checkpoint 的优化器状态键名。建议先自己把 tiny 配置 L47–L57 里的 `decay_norm_and_bias: true` 与本讲的 `weight_decay` 参数对上号。
- **u5-l3《学习率调度器家族》**：`Scheduler` 抽象、cosine/linear/inv_sqrt 各曲线、`SchedulerUnits` 的 steps/tokens 双单位，以及 `BoltOnWarmupScheduler`——`tests/optim_test.py` 测的就是它们，你在 5.5 已经跑过其中两个断言。
- **延伸阅读**（按依赖排序）：① [olmo/optim.py:L650-L823](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/optim.py#L650-L823) 通读一遍 Scheduler 部分，为 u5-l3 预热；② Lion 原论文 *Symbolic Discovery of Optimization Algorithms*（源码 docstring 引用的 automl 仓库即其参考实现）可以帮助理解 `update_cos_sim` 的设计动机；③ 到 u6-l3 再回看 `fix_optim_state_dict` 在断点续训中的实际调用位置。
