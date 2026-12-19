# OLMoDDP 融合训练路径：精度策略、梯度钩子与进程组生命周期

## 1. 本讲目标

本讲专讲 OLMo-core 中 MoE-v2 融合训练路径 `OLMoDDP*` 的内部实现。此前 u5-l3（SkipStepOptimizer）与 u7-l1（数据并行）只从配置入口浅尝辄止；本讲把 `OLMoDDPModel → MultiGroupDistributedDataParallel → OLMoDDPOptimizer → OLMoDDPTrainModule` 这条链路真正打开。读完本讲你应当能够：

1. 跟踪 `A_log`/`dt_bias` 从参数物化 → `apply_dp` 包装 → 优化器 step → 权重回写 → HF 导出全程的 dtype 流转，并能解释为什么 KDA 的衰减参数必须保 FP32（BF16 舍入死区）。
2. 理解 `OLMoDDPOptimizer` 的混合精度同步：FP32 主参数/动量/step 的 checkpoint 布局对所有参数一致，扁平回写缓冲按 (进程组标签, dtype) 分组。
3. 解释 `MultiGroupDistributedDataParallel` 的梯度钩子为何只持 wrapper 的**弱引用**，以及这如何修复 #973 的 CPU Gloo shutdown abort。
4. 会运行 `model_test.py` 与 `distributed_test.py` 的 CPU gloo 回归测试来验证上述行为。
5. 说出 #936 新增的惰性扩展钩子（`root_module` 参数、`fp32_decay_parameters()`、冻结参数/辅助损失钩子、`_build_train_module` 工厂钩子、`_olmo_ddp_compatible` 放宽）为多模态子类（u11-l1）留下了哪些接缝——文本路径行为完全不变。

## 2. 前置知识

- **BF16 与 ULP**：BF16 有 8 个指数位、**7 个尾数存储位**（加隐含前导 1 共 8 位有效数字）。一个数 \(x \in [2^e, 2^{e+1})\) 的最小可表示间隔（ULP, unit in the last place）是 \(2^{e-7}\)。对 \(|x| \approx 1\)，ULP ≈ 0.0078，半 ULP ≈ 0.0039——任何小于半 ULP 的增量都会被「四舍五入」回原值。FP32 有 23 个尾数位，\(|x|\approx 1\) 处半 ULP ≈ \(2^{-24}\) ≈ 6×10⁻⁸。
- **master weight（主权重）思想**：低精度训练的经典做法是模型持有 BF16 参数用于前向/反向，优化器另持一份 FP32「主参数」做更新，回写时再降精度——u10-l1 的 mxfp8 路径也是同一思路（FP32 主权重由 OLMoDDP 融合优化器持有）。
- **`register_post_accumulate_grad_hook`**：PyTorch 的参数级钩子，在 autograd 完成某个参数的梯度累积**之后**触发。它比传统 DDP 的 `Bucket` 反向钩子更细，是本路径梯度同步的挂载点。
- **弱引用（`weakref.ref`）**：不增加对象引用计数的引用。`ref()` 取回对象时，若对象已被回收则返回 `None`。u7-l3 已介绍进程组（process group）与 `destroy_process_group`。
- **回顾依赖**：u5-l3 的 SkipStepOptimizer 滚动窗口检测（本讲的 `OLMoDDPOptimizer` 自带同款逻辑）；u7-l1 的「同步后梯度 = 各 rank 平均」契约；u10-l1 的 FP8WeightStore（MXFP8 专家权重逻辑上归属优化器管理）。

## 3. 本讲源码地图

| 文件 | 作用 |
| --- | --- |
| [src/olmo_core/nn/ddp/model.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/ddp/model.py) | `OLMoDDPModel`：融合 MoE Transformer；本讲聚焦其精度策略（`fp32_decay_parameters`、`_cast_to_fwd_bwd_precision`、`apply_dp`、`init_weights`） |
| [src/olmo_core/nn/parallel/distributed.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/parallel/distributed.py) | `MultiGroupDistributedDataParallel`：多进程组、桶式梯度归约 wrapper，弱引用钩子所在 |
| [src/olmo_core/optim/moe_optimizer.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/moe_optimizer.py) | `OLMoDDPOptimizer`/`OLMoDDPOptimizerConfig`：FP32 主参数、混合 dtype 扁平回写缓冲、梯度裁剪、skip-step |
| [src/olmo_core/train/train_module/transformer/ddp_train_module.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/ddp_train_module.py) | `OLMoDDPTrainModule`：组装并行化、调用 `apply_dp`、惰性扩展钩子 |
| [src/olmo_core/train/train_module/transformer/config.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/config.py) | `OLMoDDPTrainModuleConfig.build()` 与 `_build_train_module()` 工厂钩子 |
| [src/olmo_core/nn/attention/kda.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/attention/kda.py) | `KimiDeltaAttention`：`A_log`/`dt_bias` 的定义处（FP32 分配） |
| [src/test/nn/ddp/model_test.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/ddp/model_test.py) | KDA 衰减参数 FP32 保留的分布式回归测试 |
| [src/test/nn/parallel/distributed_test.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/parallel/distributed_test.py) | MultiGroupDDP 梯度对拍、wrapper 释放（弱引用）回归 |
| [src/test/train/train_module/transformer/ddp_train_module_hooks_test.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/train/train_module/transformer/ddp_train_module_hooks_test.py) | 惰性钩子默认恒等的单元测试（纯 CPU） |

辅助引用：[src/olmo_core/nn/hf/checkpoint.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/checkpoint.py)（HF 导出的 FP32 例外）、[src/scripts/export_multimodal_olmoddp.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/export_multimodal_olmoddp.py)（复用 `fp32_decay_parameters` 的多模态导出）。

## 4. 核心概念与源码讲解

### 4.1 OLMoDDPModel 精度策略：一次统一的 cast 与 FP32 豁免名单

#### 4.1.1 概念说明

`OLMoDDPModel` 的类文档写明：**训练一律使用 BF16 激活，与参数初始化时的 dtype 无关**（见 [src/olmo_core/nn/ddp/model.py:L92-L101](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/ddp/model.py#L92-L101)，其中 L101 的类变量 `_training_dtype = torch.bfloat16`）。模型 `build()` 时参数可能是 FP32（甚至挂在 meta 设备上，见 u1-l4），进入训练前必须「cast 到前向/反向精度」。

但 KDA（Kimi Delta Attention，一种线性循环注意力混合器，见 u3-l3）的两个衰减参数 `A_log` 与 `dt_bias` 不能跟着降精度。它们在 [src/olmo_core/nn/attention/kda.py:L125-L130](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/attention/kda.py#L125-L130) 就以 `torch.float32` 显式分配——衰减率经 `exp(A_log)` 等运算**乘性**地缩放每个通道的记忆衰减，微小的绝对误差会被指数放大；而退火阶段学习率降到 1e-6 量级后，BF16 的舍入死区会让更新**长期停滞**（详见 4.1.2）。#967 之前，`init_weights()`/`apply_dp()` 里的一刀切 BF16 cast 会把它们连同 `.grad` 一起压到 BF16，训练后期这两个参数实质上冻结。

因此 #967 引入的核心机制是：**cast 时维护一份「FP32 豁免名单」，名单内的张量（参数与其梯度）强制保持/回到 FP32，其余浮点张量统一转 BF16**。#936 又把这份名单抽成独立函数 `fp32_decay_parameters()`，供训练与导出两侧共用。

#### 4.1.2 核心流程

`_cast_to_fwd_bwd_precision` 的执行过程：

1. 确定作用对象 `root`：默认是模型自身；传入 `root_module` 时改为整个外层 wrapper（多模态场景，LM 嵌在视觉塔+连接器的更大模块里）。
2. 遍历 `fp32_decay_parameters(root)`，把每个豁免参数的 `id()`（以及已存在的 `.grad` 的 `id()`）收进集合——**注意是 `id()` 而非名字匹配**，避免同名误伤。
3. 定义 `cast_tensor`：`id` 在豁免集合内 → 转 FP32；其余浮点/复数张量 → 转 `_training_dtype`（BF16）；整数张量原样返回。
4. `root._apply(cast_tensor)`：`nn.Module._apply` 会同时作用于参数数据、**已存在的梯度**和 buffer，一步完成整棵模块树的替换。

为什么「低学习率下 BF16 舍入使更新长期停滞」？设模型参数本身存 BF16。优化器每步把 FP32 主参数的值写回 BF16 参数，写入值被舍入到 BF16 网格上。参数 \(x\) 每步的更新量约 \( \Delta \approx \mathrm{lr} \)（AdamW 的 \( \hat m / (\sqrt{\hat v} + \epsilon) \) 量级为 1）。当

\[ |\Delta| < \tfrac{1}{2}\,\mathrm{ULP}(x) \approx x \cdot 2^{-8} \]

时，写回值舍入回原值，这一步的更新完全丢失。对 \( x \approx 1 \)、lr = 10⁻⁶：半 ULP ≈ 0.0039 ≫ 10⁻⁶，主参数要连续累积约 \( 0.004 / 10^{-6} = 4000 \) 步才能越过一次半 ULP，模型可见的参数在长达数千步内纹丝不动；lr 继续退火趋零时，停滞区间无界增长——参数实质上停止训练。FP32 的半 ULP（≈ 6×10⁻⁸）则完全容纳 10⁻⁶ 量级的更新。所以修复必须同时覆盖三层：模型参数存储（FP32 扁平组，见 4.3）、梯度（FP32 桶，见 4.2）、导出（见 4.5/综合实践），单保 FP32 主参数还不够。

#### 4.1.3 源码精读

**FP32 豁免名单的唯一事实来源**（#936 抽出）：

- [src/olmo_core/nn/ddp/model.py:L79-L89](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/ddp/model.py#L79-L89)——`fp32_decay_parameters(root)` 遍历 `root.modules()`，对每个 `KimiDeltaAttention` 产出 `A_log` 与 `dt_bias`。docstring 明确：「无论训练 dtype 如何都保持 FP32 的参数」。训练侧的 cast 与多模态导出脚本共用这一个函数，杜绝两处规则漂移。

**cast 本体**：

- [src/olmo_core/nn/ddp/model.py:L744-L764](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/ddp/model.py#L744-L764)——`_cast_to_fwd_bwd_precision(root_module=None)`。L750 选 root；L751-L755 把豁免参数**及其 `.grad`** 的 `id()` 收进集合（`_apply` 会连梯度一起变换，已算好的 FP32 梯度不能被降级）；L757-L762 的 `cast_tensor` 实现三分支规则；L764 对整棵树执行 `_apply`。`root_module` 参数是 #936 新增：LM 被包进更大的 wrapper 时，cast 整个 root，保证视觉塔、连接器等外层模块也得到同样处理。

**三个调用点**：

- [src/olmo_core/nn/ddp/model.py:L901-L926](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/ddp/model.py#L901-L926)——`init_weights()` 开头先 cast、再 `to_empty(device)` 物化、再逐模块 `reset_parameters()`。即**权重一落地就是训练 dtype**，初始化期没有「FP32 参数被 BF16 初始化覆盖」的窗口。
- [src/olmo_core/nn/ddp/model.py:L766-L794](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/ddp/model.py#L766-L794)——`apply_dp()` 的签名（L776 新增 `root_module` 参数）与 L785 的 root 选择、L794 的二次 cast（幂等，双保险）。随后进入 4.2 的 MultiGroupDDP 包装。
- [src/olmo_core/train/train_module/transformer/ddp_train_module.py:L3000-L3006](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/ddp_train_module.py#L3000-L3006)——`eval_only=True` 时不包 DDP，但训练模块仍调用与 `apply_dp()` **相同的精度策略**（其 fallback 实现在 [L426-L443](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/ddp_train_module.py#L426-L443)：没有 `_cast_to_fwd_bwd_precision` 方法的模型直接全部转 BF16）。

另外，模型侧还有一个 FP32 梯度累积入口 [src/olmo_core/nn/ddp/model.py:L63-L76](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/ddp/model.py#L63-L76) 的 `_fp32_post_grad_acc_hook` 与 [L1012-L1020](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/ddp/model.py#L1012-L1020) 的 `attach_fp32_accum`：把 `.grad` 升精度累加进 `param._main_grad_fp32` 后丢弃 BF16 梯度。当前生产路径中这套钩子由 MultiGroupDDP 注册并绑定到桶视图（见 4.2.3 的 wrapper 侧同构实现）。

#### 4.1.4 代码实践：在 CPU 上亲眼看见 BF16 舍入死区

**实践目标**：用 10 行代码复现「BF16 参数吃掉小学习率更新、FP32 参数正常累积」的现象，理解 #967 的动机。

**操作步骤**（示例代码，可在任何装有 PyTorch 的机器上运行，无需 GPU）：

```python
# 示例代码（非项目源码）
import torch

lr = 1e-6  # 退火后期的学习率量级

# 变体 A：参数本身就是 BF16（#967 之前 A_log 的处境）
bf16_direct = torch.tensor([1.0], dtype=torch.bfloat16)
for _ in range(1000):
    bf16_direct += lr

# 变体 B：FP32 主参数累积 + 写回 BF16 模型参数（master-weight 方案的量化阶梯）
master = torch.tensor([1.0], dtype=torch.float32)
bf16_writeback = torch.tensor([1.0], dtype=torch.bfloat16)
stall_steps = None
for step in range(10000):
    master += lr
    bf16_writeback.copy_(master)          # 回写：舍入到 BF16 网格
    if stall_steps is None and bf16_writeback.item() != 1.0:
        stall_steps = step                # 首次"看得见"的更新发生在第几步

print("A: 直接 BF16 累加 1000 步 ->", bf16_direct.item())      # 预期：1.0（纹丝不动）
print("B: 半 ULP 约为", 2**-8, "首次可见更新在第", stall_steps, "步")  # 预期：约 4000 步
print("B: master 现为", master.item())                          # 预期：约 1.01
```

**需要观察的现象**：变体 A 打印 1.0——1000 步更新全部被舍入吞掉；变体 B 在约 3900~4000 步前 BF16 参数毫无变化，之后一次性跳到下一个网格点（约 1.0078）。

**预期结果**：`0.004 / 1e-6 = 4000` 正是「半 ULP ÷ 每步更新量」，与公式 \[ |\Delta| < \tfrac{1}{2}\mathrm{ULP}(x) \] 的预测一致。这就是 A_log/dt_bias 必须在**模型参数层**保 FP32、而不能只靠 FP32 主参数兜底的原因。

#### 4.1.5 小练习与答案

**练习 1**：`_cast_to_fwd_bwd_precision` 为什么用 `id(param)` 集合而不是 `param.name.endswith("A_log")` 之类的名字匹配？

**答案**：`nn.Module._apply` 是对张量对象做变换，此阶段拿不到稳定的参数名；而且 `root` 可能是任意 wrapper（`root_module`），前缀会随包装层级改变。`id()` 在单次 cast 的作用域内唯一且与命名解耦，同时能一并覆盖 `param.grad`（梯度没有名字）。同名风险也存在——其他模块完全可能定义叫 `A_log` 的普通参数，按类型（`KimiDeltaAttention` 的成员）识别才准确。

**练习 2**：既然优化器里所有主参数都是 FP32（见 4.3），为什么模型参数还必须保 FP32？

**答案**：因为每步回写时 `copy_` 会把 FP32 主参数的值舍入到模型参数的 dtype（4.1.4 变体 B 的阶梯效应）。学习率低到每步更新 < 半 ULP 时，BF16 模型参数在数千步内看不到任何变化，且随 lr→0 停滞无界增长。只有模型参数本身（及其回写缓冲）也是 FP32，更新才逐步可见。

**练习 3**：`init_weights()` 里 cast 发生在 `to_empty()` 之前还是之后？为什么顺序重要？

**答案**：之前（L925 cast，L926 `to_empty`）。`to_empty()` 会在目标设备上分配全新存储，随后 `reset_parameters()` 在这个新存储上写初始化值。先 cast 保证「落地即训练 dtype」，初始化直接写 BF16（A_log/dt_bias 写 FP32），不存在先写 FP32 再被二次降精度、或 dtype 与存储不一致的中间态。

### 4.2 MultiGroupDistributedDataParallel：多进程组的桶式梯度归约

#### 4.2.1 概念说明

[`MultiGroupDistributedDataParallel`](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/parallel/distributed.py#L45-L79)（下称 MultiGroupDDP）是自研的 DDP wrapper，**不是** `torch.nn.parallel.DistributedDataParallel` 的子类。它解决两个 torch DDP 做不到的问题：

1. **多进程组路由**：稠密参数要在 DP 组归约，EP 切分的专家参数要在 EP-DP 组归约（本讲依赖 u7-l2 的 EP 概念），由 `param_process_group_fn` 按参数逐一指定。
2. **桶视图梯度**：每个参数的 `.grad`（或 `_main_grad_fp32`）不是独立张量，而是**预分配扁平桶（bucket）存储的一个视图**。桶按逆参数序填充，装满/条件变化即异步 all-reduce，与反向过程重叠；`loss.backward()` 之后必须调用 `finalize_grad_reduce()` 等待完成（类文档的用法示例见 [L60-L66](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/parallel/distributed.py#L60-L66)）。

`OLMoDDPModel.apply_dp()` 默认开启 `accumulate_grads_in_fp32=True, reduce_grads_in_fp32=True`（[model.py:L766-L773](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/ddp/model.py#L766-L773) 的默认参数），即所有梯度无论参数 dtype 一律在 FP32 中累积与归约——这是精度链路的第二层保障。

#### 4.2.2 核心流程

一次训练 step 中梯度侧的时序（配合 u6-l2 的 micro-batch 循环）：

1. **构造**：`apply_dp()` 先收集 EP 切分参数集合，再 cast、再按 `param_process_group_fn`（稠密→`dp_group`，EP→`epdp_group`，见 [model.py:L813-L819](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/ddp/model.py#L813-L819)）建参数→进程组映射，最后构造 MultiGroupDDP（[model.py:L854-L864](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/ddp/model.py#L854-L864)），并注册把 CPU 输入藏进 wrapper 的前向 pre-hook（[model.py:L872-L877](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/ddp/model.py#L872-L877)）。
2. **建桶**：逆参数序扫描，任一条件变化就切一个新桶：进程组、存储 dtype、通信 dtype、是否 reduce-scatter、字节超 `bucket_bytes_cap`。
3. **反向**：每个参数的 `post_accumulate_grad_hook` 先把 `.grad` 累加进 FP32 桶视图并把 `.grad` 置 None；随后第二个钩子标记「该参数就绪」，桶内全部参数就绪即**异步**发射 all-reduce（或 reduce-scatter），发射顺序固定为桶序、与反向大致重叠。
4. **收尾**：`finalize_grad_reduce()` 等待所有在飞的句柄，把通信缓冲拷回存储缓冲（若 dtype 不同），重置就绪状态。
5. **清零**：`zero_grad(set_to_none=False)` 只需把每个桶的 `flat_storage` 清零一次并保持视图绑定（微批之间不重新分配）。

关键契约（承接 u7-l1）：all-reduce 之前桶内除以该桶进程组的 world size，所以「同步后的梯度 = 各 rank 梯度的平均」；非最后一个 micro-batch 必须处于 `no_sync()` 上下文，一个累积窗口内每个桶恰好归约一次——`OLMoDDPTrainModule` 为此强制 `only_allreduce_last_microbatch=True`（[ddp_train_module.py:L276-L285](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/ddp_train_module.py#L276-L285)）。

#### 4.2.3 源码精读

- **桶的数据结构**：[src/olmo_core/nn/parallel/distributed.py:L28-L43](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/parallel/distributed.py#L28-L43) 的 `_GradBucket` 记录每个桶的进程组、存储/通信 dtype、参数列表、全量与本地区间、扁平存储与通信缓冲。存储与通信 dtype 分离由 [L274-L282](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/parallel/distributed.py#L274-L282) 决定：`accumulate_grads_in_fp32` 时存储恒为 FP32，`reduce_grads_in_fp32` 时通信也恒为 FP32——BF16 参数的梯度同样以 FP32 存储与传输。
- **桶切分条件**：[L405-L418](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/parallel/distributed.py#L405-L418)——`should_flush` 在进程组、存储 dtype、通信 dtype、reduce-scatter 标志任一变化或字节超限时冲刷当前桶。注意**通信 dtype 变化也切桶**：归约要求同桶张量同 dtype。绑定视图在 [L388-L394](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/parallel/distributed.py#L388-L394)：`_param_to_bucket_view[param] = flat_storage[start:end].view_as(param)`。
- **FP32 累积钩子（wrapper 侧）**：[L555-L589](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/parallel/distributed.py#L555-L589)——校验 `.grad` 确实是预期桶视图（防止外部替换梯度张量），`main_grad.add_(g)` 就地累加（超过阈值时可走向量化的 `gradient_add` Triton 内核），然后 `param.grad = None` 释放 BF16 中间梯度。
- **归约发射**：[L603-L681](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/parallel/distributed.py#L603-L681)——先 `div_(world_size)` 再 `torch.distributed.all_reduce(..., async_op=True)`（reduce-scatter 分支同理），句柄入队等待 `finalize_grad_reduce()` 逐一 `handle.wait()`（[L747-L798](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/parallel/distributed.py#L747-L798)）。`finalize` 里还有一条 MoE 特有注释（[L753-L757](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/parallel/distributed.py#L753-L757)）：路由不均衡时某些参数本步从未被触发、钩子不会调用，须补标就绪——但**不能清零桶**，因为 `no_sync()` 微批里累积的梯度就在桶里。
- **构造期广播**：[L800-L811](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/parallel/distributed.py#L800-L811) 的 `init_sync()` 按进程组校验形状并从组内 rank 0 广播参数（`apply_dp` 里可经 `OLMO_DDP_INIT_SYNC` 环境变量关闭，见 [model.py:L821-L826](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/ddp/model.py#L821-L826)）。

#### 4.2.4 代码实践：跑 CPU gloo 梯度对拍测试

**实践目标**：用仓库自带的分布式测试在 CPU 上验证「MultiGroupDDP 同步后的梯度 == 手工 all-reduce 平均的参照梯度」。

**操作步骤**：

```bash
# 在仓库根目录（需先按 u1-l2 完成开发安装）
pytest -v "src/test/nn/parallel/distributed_test.py::test_grad_parity[backend=GLOO]"
pytest -v "src/test/nn/parallel/distributed_test.py::test_fp32_grad_accumulation[backend=GLOO]"
```

`run_distributed_test()`（u7-l3、u10-l6）会在 pytest 内以 spawn 方式拉起 2 个 gloo 进程。参照实现在 [distributed_test.py:L63-L72](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/parallel/distributed_test.py#L63-L72)：对参照模型逐参数手工 `all_reduce` 求平均，再与 DDP 桶视图中的梯度逐项 `assert_close`；FP32 累积用例（[L178-L205](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/parallel/distributed_test.py#L178-L205)）额外断言 `.grad is None`、归约结果住在 `_main_grad_fp32` 且 dtype 为 FP32。

**需要观察的现象**：两个用例各拉起双进程，输出 `PASSED`；日志里无 NCCL 相关内容（纯 gloo/CPU）。

**预期结果**：对拍通过即证明桶视图 + FP32 累积 + 除以 world size 的链路数学正确。若本机多进程环境受限（如 CI 沙箱禁 spawn），此步骤标注「待本地验证」。

#### 4.2.5 小练习与答案

**练习 1**：为什么非最后一个 micro-batch 必须在 `no_sync()` 里？如果每个 micro-batch 都同步会发生什么？

**答案**：梯度累积进的是同一批桶视图，桶的 all-reduce 一个累积窗口只能做一次。若中途同步：第一次 all-reduce 后桶里已是「平均值」，后续 micro-batch 继续往里累加，第二次 all-reduce 会把已归约的值再次求和——梯度被错误放大且不同桶的次数不一致，产生静默损坏。源码把该约束写成了构造期检查（[ddp_train_module.py:L276-L285](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/ddp_train_module.py#L276-L285)）。

**练习 2**：`finalize_grad_reduce` 对「本步从未产生梯度的参数」（MoE 路由不均衡）只补标就绪、不清零桶。为什么清零反而是 bug？

**答案**：该参数可能在 `no_sync()` 的微批里被写过——桶里已经累着它的梯度，等待最后一起归约。此时清零会把这份累积梯度丢掉；置零的反面论据在源码注释里写得很清楚：未触碰的参数桶里本来就是 0（窗口开始时统一清零），触碰过的参数桶里是正确的累积值，两种情况都「保持原样即正确」。

### 4.3 OLMoDDPOptimizer：FP32 主参数与 (进程组, dtype) 分组的扁平回写

#### 4.3.1 概念说明

[`OLMoDDPOptimizer`](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/moe_optimizer.py#L519-L528) 是**有意不继承** `torch.optim.Optimizer` 的独立类：它自带 MoE 状态布局、EP/DP 分片、来自 MultiGroupDDP 的梯度入口、FP8 缓存刷新与 checkpoint 序列化。它为每个可训练参数持有 4 份状态——`.main`（FP32 主参数）、`.exp_avg`、`.exp_avg_sq`（FP32 动量）、`.step`（FP32 步数）——统一以 DTensor 按 DP/EP-DP 网格 Shard 或 Replicate 摆放。

#967 之前它只支持同质 BF16 参数（扁平回写缓冲是 BF16-only），A_log/dt_bias 被压进 BF16 就卡死在 4.1.2 的死区。#967 的改造是：**允许混合 BF16/FP32 参数**——主参数/动量/step 的布局与 checkpoint 格式对所有参数保持不变（全 FP32），只有「模型参数的扁平回写缓冲」按 `(pg 标签, 参数 dtype)` 分组，BF16 组照旧，FP32 组无损。

#### 4.3.2 核心流程

`step()` 的五段式（[moe_optimizer.py:L1242-L1273](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/moe_optimizer.py#L1242-L1273)）：

1. **梯度入口** `_copy_model_grads_to_main_grads`：从 `_main_grad_fp32` 桶视图（或 reduce-scatter 分片 `_olmo_ddp_reduced_grad_shard`）取已归约梯度，`narrow_tensor` 直接切出优化器分片视图（省去 CPU 上昂贵的 `distribute_tensor`）；EP-DP 参数再除以 EP-MP world size（专家算力看过所有 EP-MP rank 的 token，除回去才与稠密梯度同尺度）。FP8WeightStore 走独立的分组归约通道。
2. **有限性断言**：`latest_loss` 存在时设备端异步断言有限（无 host 同步，`_assert_finite_async` 见 [L64-L73](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/moe_optimizer.py#L64-L73)）。
3. **裁剪** `_clip_grad`：按 dp/ep_dp × sharded/replicated 四类分别算局部范数、按各自的进程组归约合成全局总范数（[L1054-L1122](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/moe_optimizer.py#L1054-L1122)，PP 维再归约一次），乘上 clamp 到 ≤1 的系数。
4. **更新** `_step_foreach`：逐组把 main/grad/动量/step 的**本地片**攒批（chunk 阈值防 OOM），调用与 u5-l3 同源的 `foreach_adamw_step`，并把 skip-step 的 `step_factor`（0/1 张量）乘进每一项——跳步是数学上严格的 no-op，全程无 host-device 同步（[L2091-L2140](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/moe_optimizer.py#L2091-L2140)）。
5. **回写** `_copy_main_params_to_model_params` → `_copy_main_params_to_flat_model_buffers`（存在扁平组时），并刷新 MXFP8/rowwise-FP8 缓存；`_dealloc_main_grad` 释放本步梯度引用。

#### 4.3.3 源码精读

- **混合 dtype 的判定**：[moe_optimizer.py:L630-L648](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/moe_optimizer.py#L630-L648)——扫到**任一**参数是 fp16/bf16 就置 `should_maintain_fp32_main_param = True`；注释点明关键设计：「对**所有**参数（包括混合 dtype 模型里的 FP32 参数）保持相同的主参数分片与 checkpoint 布局」。也就是说 KDA 豁免参数的主状态 `.main`/`.exp_avg`/… 与普通参数完全同构，checkpoint 读写零特判。
- **状态物化**：[L656-L697](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/moe_optimizer.py#L656-L697)——`.main` 用 `torch.zeros(..., dtype=torch.float32)` 物化后经 `_distribute_tensor` Shard/Replicate（小张量按 `do_not_shard_tensor_smaller_than` 复制），动量与 step 同理；随后 [L700-L711](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/moe_optimizer.py#L700-L711) 依次：建扁平组 → 把模型参数拷进主参数 → 自检一致 → 刷新 MXFP8 权重 → 释放锚点存储。
- **(进程组, dtype) 分组的扁平回写缓冲**：[L824-L916](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/moe_optimizer.py#L824-L916) 的 `_init_flat_model_param_buffers`：
  - 分组键在 [L841](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/moe_optimizer.py#L841)：`groups.setdefault((tag, param.dtype), ...)`——`tag` 是 `"dp"`/`"ep_dp"`（决定进程组与 all-gather 网格），`param.dtype` 区分 BF16 与 FP32（KDA 豁免参数落进 FP32 组）。
  - 每组分配**自己 dtype** 的 `flat_buffer`（[L865](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/moe_optimizer.py#L865)），组内按 16 字节对齐排布（[L848-L859](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/moe_optimizer.py#L848-L859)，保护编译内核的对齐假设），然后把每个参数的 `.data` 重指到缓冲里的视图（[L874-L880](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/moe_optimizer.py#L874-L880)）。**从此模型参数就住在扁平缓冲里**——A_log/dt_bias 住 FP32 缓冲，普通参数住 BF16 缓冲。
  - 组结构 `_FlatModelParamSyncGroup`（[L502-L511](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/moe_optimizer.py#L502-L511)）带 `tag`/`dtype`/`flat_buffer`/分片条目/进程组。
- **回写**：[L1982-L2034](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/moe_optimizer.py#L1982-L2034)——复制条目直接 `flat_slice.copy_(main.to_local())`（BF16 组隐式降精度；**FP32 组无损**）；分片条目把各 rank 的本地片打包进同 dtype 的 `pack_buffer`，`all_gather_into_tensor` 到 `gathered_buffer`（world_size × 本地总量）后按条目散开。分片回写的 gather 用 `sync_group.dtype`，与组 dtype 一致——A_log 的主参数更新从 FP32 到 FP32，全程不经过 BF16。
- **梯度入口的豁免视角**：[L1709-L1780](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/moe_optimizer.py#L1709-L1780)——`model_has_grad_accum_fp32_buffer=True` 时强制要求梯度来自 `_main_grad_fp32`（且 `.grad is None`），A_log 的梯度天然是 FP32 桶视图，`main_grad[name]` 即 FP32，无需 upcast。

#### 4.3.4 代码实践：源码阅读——画 A_log 的回写路径

**实践目标**：不看讲义，独立从源码画出「`A_log.main` 的 FP32 更新如何回到 `attention.A_log`」的路径，并指出与普通 `w_q.weight` 的分叉点。

**操作步骤**：

1. 打开 `_init_flat_model_param_buffers`（L824 起），找到 `A_log`（FP32）与 `w_q.weight`（BF16）各落入哪个 `(tag, dtype)` 组、各自的 `flat_buffer.dtype`。
2. 跟踪 `_copy_main_params_to_flat_model_buffers`（L1982 起）：两者分别走复制条目还是分片条目？`copy_` 的目标 dtype 是什么？
3. 对照 `state_dict()`（L2258 起）确认 `.main` 状态的 key 与 dtype 不因参数 dtype 而异。

**需要观察的现象**：A_log 与 w_q 走的是**同一个函数的两条并行组**，代码路径完全相同、只有组键 `(tag, dtype)` 不同；`.main` 状态均为 FP32。

**预期结果**：分叉点只有一处——`(tag, param.dtype)` 分组键（L841）。这正是「混合精度同步」的全部秘密：不做 per-parameter 特判，而是让 dtype 成为分组维度，豁免参数自动获得 FP32 缓冲。若你画出的路径里有任何一处 per-name 判断，说明读漏了（正确答案：没有）。

#### 4.3.5 小练习与答案

**练习 1**：`OLMoDDPOptimizerConfig.build()` 如何知道模型有没有 FP32 梯度累积缓冲？

**答案**：[moe_optimizer.py:L411-L420](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/moe_optimizer.py#L411-L420)：model parts 已是 MultiGroupDDP 包装时直接读 `wrapper._accumulate_grads_in_fp32`；否则读各 `OLMoDDPModel.has_grad_accum_fp32_buffer`（由 `attach_fp32_accum` 置位）并要求各 part 一致。

**练习 2**：EP-DP 参数的梯度已经过 EP-DP 组的桶归约平均，为什么还要除以 EP-MP world size？

**答案**：[L1773-L1779](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/moe_optimizer.py#L1773-L1779) 的注释：专家参数被 EP-MP 组内所有 rank 复制，每个 EP-MP rank 的专家都处理过自己那份数据，梯度「天然」相当于对 EP-MP 个 rank 求和；MultiGroupDDP 只在 EP-DP 内做了平均。再除以 EP-MP size 后，专家梯度尺度恰为 `1 / dense_DP`，与稠密参数对齐——否则专家的有效学习率被放大 EP-MP 倍。

**练习 3**：为什么 `step()` 的更新数学（`_step_foreach`）不需要知道参数是 BF16 还是 FP32？

**答案**：更新只发生在 `.main`/`.exp_avg`/`.exp_avg_sq` 状态上，而这三者对所有参数一律 FP32（L656-L697）；`grads.append(...float())` 再显式升精度。参数 dtype 只在回写阶段（4.3.3 的扁平组）出现一次。把「更新精度」与「存储精度」解耦，正是混合 dtype 支持不需要改动更新公式的原因。

### 4.4 弱引用梯度钩子：参数比 wrapper 活得久（#973）

#### 4.4.1 概念说明

`post_accumulate_grad_hook` 注册在**参数**上，生命周期跟着参数走；而 MultiGroupDDP wrapper 持有梯度桶与进程组引用。训练脚本与测试常常在 wrapper 之外长期保留模型（参数）——比如 u10-l6 的对拍测试保留 `model` 供参照前向，随后 `del ddp`。

#973 之前，两个钩子闭包（accumulate、notify）直接捕获 `self`，形成「参数 → 钩子 → wrapper → 进程组」的强引用链。测试体返回后 wrapper 仍被参数活体引用，进程组到解释器关闭时仍然存活，**Gloo 的工作线程在 Python 退出阶段还在运行**，触发 abort（#967 的 CI 就因此挂掉）。修复方式一行千钧：钩子只持 `weakref.ref(self)`，wrapper 可被正常回收，钩子在 wrapper 死后自动退化为 no-op。

#### 4.4.2 核心流程

- 注册时：`wrapper = ref(self)`；两个钩子函数体先 `ddp = wrapper()`，取到 `None` 直接返回。
- 训练中：wrapper 活着，`wrapper()` 返回原对象，行为与强引用完全一致。
- wrapper 被删除后：引用归零 → wrapper（及其进程组句柄）立即回收；参数还活着，钩子仍挂着，但 `wrapper()` 为 `None`，安静地什么都不做。
- 于是 `dist.destroy_process_group()` / 解释器退出时不再有 Gloo 工作线程滞留，shutdown 干净完成。

#### 4.4.3 源码精读

- **注册处**：[src/olmo_core/nn/parallel/distributed.py:L717-L745](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/parallel/distributed.py#L717-L745)。L718-L719 的注释一语道破设计约束：「参数可以比 wrapper 活得久，钩子必须允许 wrapper 在解释器关闭**之前**释放进程组」。L720 `wrapper = ref(self)`；L722-L725 `accumulate_grad`、L727-L730 `notify_grad_ready` 两个闭包都先解引用再干活；L732-L745 逐参数注册（FP32 累积钩子 + 就绪钩子各一枚）。
- **同模式的第二个使用点**：[L246-L263](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/parallel/distributed.py#L246-L263) 的实验性 external-grad 探针同样用 `ref(self)`，但它**fail-closed**：wrapper 已死时抛 `RuntimeError` 而非静默跳过——对必须完成簿记的路径，静默 no-op 会掩盖 bug。两种失败策略的选择取决于「漏掉是否安全」。
- **回归测试**：[src/test/nn/parallel/distributed_test.py:L261-L288](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/parallel/distributed_test.py#L261-L288)。`_run_wrapper_lifetime` 先正常跑一次 `backward` + `finalize_grad_reduce`，然后 `wrapper = ref(ddp); del ddp; assert wrapper() is None`——**弱引用断言是本测试的灵魂**：若钩子强持 wrapper，`del ddp` 后 `wrapper()` 仍非 None，断言失败。接着故意 `model.zero_grad()` 并再跑一次裸模型的前向反向（L276-L278），证明「参数比 wrapper 活得久、且死钩子被触发也不炸」。测试以 gloo 双进程运行并参数化 `accumulate_grads_in_fp32 ∈ {False, True}`，覆盖两种钩子组合（L281-L288）。

#### 4.4.4 代码实践：跑 wrapper 释放回归（CPU gloo 双 rank）

**实践目标**：验证「删除 wrapper 后钩子不再保活、进程组可先于解释器退出而释放」。

**操作步骤**：

```bash
pytest -v src/test/nn/parallel/distributed_test.py -k test_parameter_hooks_release_ddp_wrapper
```

**需要观察的现象**：两条参数化用例（`accumulate_grads_in_fp32=False/True`）各拉起 2 个 gloo 进程；进程组在测试体返回后被 `run_distributed_test` 的收尾逻辑销毁，**进程正常退出、无 abort/段错误**。

**预期结果**：两条用例 PASSED。回归的意义在于：若有人把 `ref(self)` 改回 `self`，`wrapper() is None` 断言立刻失败——但更隐蔽的是即使不断言，双进程也会在 Python 退出时因 Gloo 工作线程滞留而 abort（这正是 #973 修复前 CI 的实际症状）。本机若限制多进程 spawn，标注「待本地验证」。

#### 4.4.5 小练习与答案

**练习 1**：把 `ref(self)` 换成普通闭包捕获 `self`，`test_parameter_hooks_release_ddp_wrapper` 会在哪一行失败？失败前是否还有别的症状？

**答案**：失败在 [distributed_test.py:L274](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/parallel/distributed_test.py#L274) 的 `assert wrapper() is None, "parameter hooks kept the DDP wrapper alive"`。但该断言是修复时**新增的哨兵**；修复前的原始症状是断言根本不存在时进程在解释器退出阶段 abort——弱引用断言把「退出时偶发崩溃」转成了「测试内确定性失败」，这是回归测试设计的经典手法。

**练习 2**：为什么 external-grad 探针（L246-L263）在 wrapper 死后选择抛异常，而梯度钩子选择静默跳过？

**答案**：external-grad 探针的契约是「必须把外部梯度写进 wrapper 拥有的 FP32 桶视图并通知就绪」，wrapper 不存在则写无处可写，静默跳过等于丢失梯度却不报错——所以 fail-closed。梯度钩子则相反：wrapper 已死意味着训练循环已结束，本步剩余的梯度累积/就绪通知本来就没有消费者，静默跳过恰好是正确语义。

### 4.5 惰性扩展钩子：留给多模态子类的接缝（#936）

#### 4.5.1 概念说明

#936（OLMo 3.5 视觉对齐训练，详见 u11-l1~u11-l4）需要在 `OLMoDDPTrainModule` 之上叠加多模态能力：视觉塔+连接器包裹 LM、冻结组件、分组损失等。为了**不改动文本路径的任何行为**，它没有fork 一套 train module，而是在文本基类上凿出五个「惰性钩子」——默认实现为空/恒等，多模态子类覆写即可注入行为：

| 钩子 | 默认行为 | 多模态覆写后的用途 |
| --- | --- | --- |
| `_frozen_model_param_state_dict()` | 返回 `{}` | 把优化器不拥有的冻结参数（如 bridge 阶段冻结的 LM）并入 checkpoint |
| `_optimizer_state_dict_for_load()` / `_optimizer_state_dict_after_load()` | 恒等 | 加载前适配 key（如冻结参数键），加载后还原 |
| `_batch_auxiliary_loss_kwargs(batch)` | 返回 `{}` | 从整个 batch 计算额外的模型前向 kwargs（如损失分组的 token 权重） |
| `OLMoDDPTrainModuleConfig._build_train_module()` | 构造 `OLMoDDPTrainModule` | 构造多模态子类 train module（[multimodal_train_module.py:L1749](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L1749)） |
| 构造断言 `_is_olmo_ddp_compatible` | 仅限 `OLMoDDPModel` | 额外接受自设 `_olmo_ddp_compatible = True` 的 wrapper（[multimodal.py:L977](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L977) 的 `MultimodalOLMoDDPModel`） |

配套的还有 4.1.3 介绍的 `root_module` 参数：`MultimodalOLMoDDPModel` 调用 `apply_dp(root_module=self)` 时，cast 与 MultiGroupDDP 包装作用于**整个多模态根模块**（视觉塔、连接器与 LM 一起进 DDP），而不是只包 LM。

#### 4.5.2 核心流程

文本路径调用这些钩子的位置（也是多模态行为的注入点）：

- **训练/评估前向**：`train_batch` 在切 micro-batch 前调用 `_batch_auxiliary_loss_kwargs(batch)`，其返回值展开进模型前向 kwargs（[ddp_train_module.py:L1791](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/ddp_train_module.py#L1791) 与 [L1828](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/ddp_train_module.py#L1828)）；`eval_batch` 同样（[L2086-L2099](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/ddp_train_module.py#L2086-L2099)）。
- **checkpoint 保存**：`save_state_dict_direct` 把 `_persistent_model_buffer_state_dict()` 与 `_frozen_model_param_state_dict()` 的条目并入优化器 state dict 后统一走 DCP 写出（[L1213-L1229](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/ddp_train_module.py#L1213-L1229)，冻结参数在 L1221-L1223）。
- **checkpoint 加载**：`load_state_dict_direct` 在 load 前 [L1395](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/ddp_train_module.py#L1395) 套 `_optimizer_state_dict_for_load`，load 后 [L1410](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/ddp_train_module.py#L1410) 套 `_optimizer_state_dict_after_load` 再交给优化器。
- **构建**：`OLMoDDPTrainModuleConfig.build()` 组装 kwargs 后委托 `_build_train_module`（[config.py:L541-L580](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/config.py#L541-L580)），子类配置覆写即可换掉 train module 类型而完全复用 build 的参数装配。

#### 4.5.3 源码精读

- **兼容性判定**：[ddp_train_module.py:L100-L102](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/ddp_train_module.py#L100-L102) 的 `_is_olmo_ddp_compatible`：`isinstance(model, OLMoDDPModel) or getattr(model, "_olmo_ddp_compatible", False)`。构造断言（[L181](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/ddp_train_module.py#L181)）与 `parallelize_and_init_model`（[L2761](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/ddp_train_module.py#L2761)、[L2812](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/ddp_train_module.py#L2812)）都改为经它判定——「opt-in 白名单」而非鸭子类型全放行，普通 `nn.Module` 依旧被拒。
- **三个恒等/空钩子**：[L1457-L1466](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/ddp_train_module.py#L1457-L1466)（load 前后适配）、[L1601-L1606](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/ddp_train_module.py#L1601-L1606)（冻结参数，docstring 直说「此处为空，多模态 train module 覆写它」）、[L2689-L2692](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/ddp_train_module.py#L2689-L2692)（整 batch 级辅助损失 kwargs）。
- **工厂钩子**：[config.py:L576-L580](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/config.py#L576-L580)——docstring「子类可以改为构造它的子类」。
- **契约测试**：[src/test/train/train_module/transformer/ddp_train_module_hooks_test.py:L12-L48](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/train/train_module/transformer/ddp_train_module_hooks_test.py#L12-L48)。三个用例分别锁定：opt-in 白名单只认 `_olmo_ddp_compatible`（L12-L20）；默认钩子恒等/空——用 `__new__` 绕过构造直接在裸对象上验证（L23-L28）；`_build_train_module` 收到的正是 `build()` 的 `model`/`device`/`eval_only` 等参数（L31-L48）。
- **导出侧复用**：`fp32_decay_parameters` 同样被多模态导出脚本共用——[src/scripts/export_multimodal_olmoddp.py:L90-L93](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/export_multimodal_olmoddp.py#L90-L93) 用它算 `keep_fp32` 名单，[L96-L129](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/export_multimodal_olmoddp.py#L96-L129) 导出时对名单内张量保 FP32。HF 侧的 `save_hf_model` 在 [src/olmo_core/nn/hf/checkpoint.py:L157-L180](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/checkpoint.py#L157-L180) 实现同一例外（按 KDA 模块扫描 `kda_decay_keys`），两处规则语义一致——这就是「训练怎么保，导出就怎么保」的端到端闭环（u10-l5 已讲过 HF 侧）。

#### 4.5.4 代码实践：跑惰性钩子的契约测试

**实践目标**：验证五个扩展面在文本路径上全部「不可见」。

**操作步骤**：

```bash
pytest -v src/test/train/train_module/transformer/ddp_train_module_hooks_test.py
```

**需要观察的现象**：三个用例均为纯 CPU 单元测试，不拉进程、不建模型；`test_default_hooks_are_identity` 用 `OLMoDDPTrainModule.__new__(OLMoDDPTrainModule)` 绕过 `__init__` 直接调用钩子。

**预期结果**：3 条用例 PASSED。这组测试是「文本路径行为不变」承诺的可执行形式：任何人往基类加钩子但忘了保持默认恒等，这里会先红。

#### 4.5.5 小练习与答案

**练习 1**：`_frozen_model_param_state_dict` 的条目在 `save_state_dict_direct` 里与优化器 state dict 合并保存。为什么冻结参数不能靠优化器保存？

**答案**：`OLMoDDPOptimizerConfig.build_groups` 只收 `requires_grad=True` 的参数（frozen 的进 `frozen_params` 集合，见 [moe_optimizer.py:L249-L264](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/moe_optimizer.py#L249-L264)），优化器 state dict 里自然没有它们。但 bridge 等阶段冻结的 LM 权重必须随 checkpoint 走，否则恢复训练/评估时缺一大块权重——所以由 train module 钩子单独收集、与优化器状态合并写盘（L1221-L1223 的 assert 还防止 key 撞车）。

**练习 2**：为什么构造断言用 `_olmo_ddp_compatible` 白名单属性，而不是「任何 `nn.Module` 都接受」的鸭子类型？

**答案**：`OLMoDDPTrainModule` 的内部协议远不止 `nn.Module` 接口——`parallelize_and_init_model` 会调用 `apply_ep`/`apply_dp`/`init_weights`/`refresh_rowwise_fp8_cache` 等 `OLMoDDPModel` 特有方法。白名单强制 wrapper 作者显式声明「我实现了这些协议」（`MultimodalOLMoDDPModel` 内部确实持有真正的 `OLMoDDPModel` 并转发这些调用），杜绝静默传入不兼容模块后在并行化中途才炸。

**练习 3**：`root_module` 参数（4.1.3）与 `_olmo_ddp_compatible`（本节）分别解决包装的哪一侧问题？

**答案**：`root_module` 解决「**向外**包装」——LM 在多模态根模块**里面**，cast 与 DDP 必须作用于外层根，让视觉塔/连接器也被同一精度策略与梯度归约覆盖；`_olmo_ddp_compatible` 解决「**向内**准入」——train module 收到的顶层对象从「必须是 OLMoDDPModel」放宽为「OLMoDDPModel 或声明兼容的 wrapper」。两者合起来，多模态模型才能既把整个 wrapper 放进 MultiGroupDDP，又通过 train module 的构造断言。

## 5. 综合实践

**任务：画出 A_log/dt_bias 的全程 dtype 流转图，并用两组回归测试锁定它。**

**步骤 1——绘制 dtype 流转图。** 对照源码画出下表（持有人 × dtype 规则），并在每个箭头上标注依据的源码行：

| 阶段 | 持有人 | A_log/dt_bias 的 dtype | 依据 |
| --- | --- | --- | --- |
| ① 构造分配 | `KimiDeltaAttention` 参数 | **FP32**（源头规定） | [kda.py:L125-L130](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/attention/kda.py#L125-L130) |
| ② 物化 `init_weights()` | 模型参数（meta→device） | **FP32**（豁免名单强制保持） | [model.py:L925-L926](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/ddp/model.py#L925-L926) + [L79-L89](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/ddp/model.py#L79-L89) |
| ③ `apply_dp` 二次 cast | 同上（幂等复验） | FP32（连同 `.grad` 一起豁免） | [model.py:L744-L764](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/ddp/model.py#L744-L764) |
| ④ 反向累积 | MultiGroupDDP 的 FP32 桶视图 `_main_grad_fp32` | **FP32**（全参数统一 FP32 梯度） | [distributed.py:L555-L589](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/parallel/distributed.py#L555-L589) |
| ⑤ 优化器状态 | `OLMoDDPOptimizer.states["*.main"/".exp_avg"/".exp_avg_sq"/".step"]` | **FP32**（与普通参数同构） | [moe_optimizer.py:L644-L697](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/moe_optimizer.py#L644-L697) |
| ⑥ 权重回写 | `(tag, float32)` 扁平组的 `flat_buffer` → 参数视图 | **FP32→FP32 无损** | [moe_optimizer.py:L841](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/moe_optimizer.py#L841)、[L1982-L2034](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/moe_optimizer.py#L1982-L2034) |
| ⑦ HF / 多模态导出 | 导出 state dict | 请求 BF16 时仍 **FP32** | [hf/checkpoint.py:L171-L180](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/checkpoint.py#L171-L180)、[export_multimodal_olmoddp.py:L90-L129](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/export_multimodal_olmoddp.py#L90-L129) |

对比行：普通参数在 ②③⑥ 处是 BF16（⑥ 有一次 FP32→BF16 的量化阶梯），④⑤ 处与 A_log 完全相同——**整条链路只有三处 dtype 分叉，全部由同一个 `fp32_decay_parameters()` 名单驱动**。

**步骤 2——运行两组 CPU 回归。**

```bash
# A. KDA 衰减参数 FP32 保留（需要 flash-linear-attention；无 fla 时被 skipif 跳过）
pytest -v src/test/nn/ddp/model_test.py -k test_kda_decay_params_stay_fp32_during_materialization_and_dp
# B. 弱引用钩子释放 wrapper（纯 CPU gloo 双进程）
pytest -v src/test/nn/parallel/distributed_test.py -k test_parameter_hooks_release_ddp_wrapper
```

测试 A 的断言链在 [model_test.py:L71-L96](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/ddp/model_test.py#L71-L96)：meta 设备构建 → `init_weights` 后断言 `A_log/dt_bias == float32` 而 `w_q/q_conv1d == bfloat16`（L79-L80）→ 预填特征值再 `apply_dp`（gloo 双进程 mesh）→ 断言值逐位不变（L82-L89，`rtol=0, atol=0`）。注意它带 `@requires_fla`（[testing/utils.py:L173-L182](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/testing/utils.py#L173-L182)：`pytest.mark.gpu` + 无 fla 时 skipif），本机能否跑通取决于 fla 安装与 CI 的 `-m` 筛选，**待本地验证**；测试 B 无特殊门控，预期直接 PASSED。

**步骤 3——用弱引用生命周期解释 #973。** 写下（或口头复述）`destroy_process_group` 前后各发生了什么：

- **之前**（钩子已注册、wrapper 活着）：每次 backward 中 `wrapper()` 成功解引用，钩子把 BF16 `.grad` 累加进 FP32 桶视图、标记就绪、发射归约——弱引用此时与强引用行为无异；
- **之后**（训练代码 `del ddp` → 引用归零 → wrapper 与其进程组句柄被回收）：`dist.destroy_process_group()` 执行时没有仍被参数钩子强持的 PG 存活，Gloo 工作线程已随 wrapper 一起结束；此后参数上残留的钩子再被触发（比如测试里那次裸模型 backward）只会拿到 `None` 而安静返回。一句话：**弱引用把「进程组必须活到解释器退出」的隐式依赖，反转成了「进程组可随 wrapper 正常先死」的显式生命周期**。

## 6. 本讲小结

- **精度策略**：`OLMoDDPModel` 以 `fp32_decay_parameters()` 为唯一豁免名单，`_cast_to_fwd_bwd_precision()`（#936 后带 `root_module`）在 `init_weights`/`apply_dp`/eval-only 三处把浮点参数统一 cast 到 BF16，唯独 KDA 的 `A_log`/`dt_bias` 连参数带梯度保 FP32——根因是 BF16 半 ULP（≈\(2^{-8}\)）远大于退火期步长（≈lr），低学习率下 BF16 存储会让更新长期停滞。
- **梯度同步**：MultiGroupDDP 用扁平桶视图 + 参数级 `post_accumulate_grad_hook` 实现多进程组（稠密 DP / EP-DP）的桶式异步归约，FP32 累积与归约对全部参数一视同仁；一个累积窗口只归约一次，`finalize_grad_reduce` 负责收尾并容忍 MoE 路由不均衡。
- **混合精度优化器**：`OLMoDDPOptimizer` 的 `.main`/动量/step 一律 FP32 且 checkpoint 布局不变；模型参数被重指进按 `(pg 标签, dtype)` 分组的扁平回写缓冲——豁免参数自动落入 FP32 组，回写全程不经 BF16。
- **弱引用钩子（#973）**：梯度钩子只持 wrapper 的 `weakref`，让参数比 wrapper 活得久的同时，进程组能先于解释器退出而释放，修复 CPU Gloo shutdown abort；回归测试用 `ref() is None` 断言把退出期崩溃转成确定性失败。
- **惰性扩展钩子（#936）**：冻结参数入 checkpoint、加载前后适配、整 batch 辅助损失 kwargs、`_build_train_module` 工厂与 `_olmo_ddp_compatible` 白名单——五条接缝默认恒等/空，文本路径零改动，多模态子类据此生长（u11-l1 展开）。
- **端到端闭环**：训练保 FP32 的名单被 HF 导出（`save_hf_model`）与多模态 OLMoDDP 导出（`fp32_names`）复用，「训练怎么保、导出就怎么保」。

## 7. 下一步学习建议

1. **进入 u11-l1**（`MultimodalOLMoDDPModel` 与多模态训练模块）——本讲的所有惰性钩子在那里被逐个覆写：`_frozen_model_param_state_dict` 承接 bridge 阶段冻结的 LM、`_batch_auxiliary_loss_kwargs` 注入文本/视觉 0.35/0.65 的损失分组、`root_module` 与 `_olmo_ddp_compatible` 让视觉塔+连接器与 LM 一起进 MultiGroupDDP。
2. **对照阅读 u10-l1**（float8/mxfp8）——`OLMoDDPOptimizer` 中反复出现的 `FP8WeightStore`（`_copy_fp8_model_grads_to_main_grads`、`_copy_main_params_to_mxfp8_weight_entries`）是 MXFP8 专家权重的独立同步通道，与本讲的普通参数通道并列。
3. **源码延伸**：带着两个问题重读 [moe_optimizer.py 的 `state_dict`/`load_state_dict`](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/optim/moe_optimizer.py#L2258-L2420)：EP-DP 状态如何经 `("ep_mp", "ep_dp")` 重排成拓扑无关的 checkpoint 布局？`save_state_dict_direct`（[ddp_train_module.py:L1156-L1245](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/ddp_train_module.py#L1156-L1245)）为什么在 `finally` 里要把 state dict `load` 回优化器？
4. **动手实验**：把 4.1.4 的示例代码改成 `lr=3e-4`（预训练峰值量级），观察死区消失——体会「为什么这个 bug 只在退火后期暴露」，这正是它直到 #967 才被修复的原因。
