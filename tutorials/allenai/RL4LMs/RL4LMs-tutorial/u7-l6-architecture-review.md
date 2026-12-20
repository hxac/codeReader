# 架构复盘与进阶路线

> 所属单元：u7 高级实践与二次开发 · 依赖讲义：u7-l2（自定义算法）、u7-l3（定制策略）、u7-l4（并行与显存）
> 这是全套手册的收官之讲。它不再引入任何新的源码机制，而是把前面 25 讲拼回一张完整的图。

## 1. 本讲目标

学完本讲后，你应该能够：

1. **合上讲义，默画**出从 YAML 到模型保存的完整数据流图，并标注每一步用到的类与文件——这是检验你是否真正「拥有」这套架构的唯一标准。
2. 对本框架的每个关键设计取舍，说出它回答的**约束**是什么、付出的**代价**是什么：1-D 扁平 buffer、HF `generate` 改造、双模型族策略、同源三网络、配置驱动 + 注册表、KL 奖励放在环境侧。
3. 把 RL4LMs 放进 2022 年之后快速演化的 RLHF 生态中：说清它与 InstructGPT 式三阶段管线、与 DPO 这类离线偏好优化在方法论上的对应关系，并据此判断「给 RL4LMs 加一个 DPO 类算法」要动哪几层、能复用哪几层。
4. 规划自己的进阶方向：自定义算法、接入新任务、奖励建模，或转向生态中的其他工具。

## 2. 前置知识

本讲是全手册的汇总，默认你已完成 u1～u7 的学习。如果只是快速自测，至少需要以下几条已建立的认知（均为前文核心结论，不再重新论证）：

- **文本生成即序列决策**：状态 = prompt + 已生成前缀，动作 = 一个 token id，一次完整生成 = 一个 episode（u1-l1、u2-l2）。
- **六大配置块经 `build_*` 工厂装配**，可插拔组件一律走「id 查注册表、args 实例化」（u1-l3、u6-l1）。
- **双拍流水线 rollout**：先用 HF `generate` 整批生成动作，再逐步回放做 policy/value/ref 三路前向，KL 奖励按 token 在线计算（u5-l1）。
- **四个更新引擎**（PPO/A2C/TRPO/NLPO）共享 `wrap_onpolicy_alg` 生成的动态组合类，各只实现 `train()`（u5-l3～u5-l5、u7-l2）。
- **策略扩展点与并行/显存账本**（u7-l3、u7-l4）。

本讲还要用到三个手册之外的生态概念，先在此补齐：

**RLHF 三阶段管线**：InstructGPT（Ouyang 等，2022）确立的标准做法是「SFT（监督微调）→ RM（在成对偏好数据上训练奖励模型）→ RL（用 PPO 最大化 RM 分数，同时用 KL 惩罚锚定 SFT 模型）」。三阶段各有独立的数据格式与训练循环。

**DPO（Direct Preference Optimization）**：Rafailov 等（NeurIPS 2023）观察到奖励可以被策略隐式定义：\( r(x, y) = \beta \log \frac{\pi_\theta(y \mid x)}{\pi_{\text{ref}}(y \mid x)} \)。把这一代换代入 RLHF 的目标，可以把整个 RL 环节替换成一个**离线的**二分类损失，直接在静态偏好对 \((y_w, y_l)\) 上训练：

\[
\mathcal{L}_{\text{DPO}} = -\mathbb{E}_{(x,\, y_w,\, y_l)} \left[ \log \sigma \left( \beta \log \frac{\pi_\theta(y_w \mid x)}{\pi_{\text{ref}}(y_w \mid x)} - \beta \log \frac{\pi_\theta(y_l \mid x)}{\pi_{\text{ref}}(y_l \mid x)} \right) \right]
\]

注意它的两个关键词：**离线**（不再需要 rollout 采样，数据集是预先收集好的偏好对）、**无显式奖励模型**（奖励被比值吸收了）。

**MRO（Method Resolution Order，方法解析顺序）**：Python 多继承时查找方法所走的类序列。第 4.2 节会用到它来解释一个危险的运行时技巧。

## 3. 本讲源码地图

本讲沿「从配置到产物」的顺序引用全部主干文件（多数已在前面各讲精读过，此处只做架构级引用）：

| 文件 | 在本讲中的角色 |
| --- | --- |
| `README.md` | 项目定位、GRUE 基准与 NLPO 论文背景、自述四大构建块 |
| `scripts/training/train_text_generation.py` | 唯一入口：YAML → dict → 分派 Trainer |
| `rl4lms/envs/text_generation/training_utils.py` | 总装配车间 + 训练-评估编排循环 |
| `rl4lms/envs/text_generation/registry.py` | 七大注册表：字符串 id → 类 |
| `rl4lms/envs/text_generation/alg_wrappers.py` | rollout 主链路：`wrap_onpolicy_alg` 类工厂 |
| `rl4lms/envs/text_generation/hf_generation_utils.py` | HF `generate` 补丁：raw/processed 双通道 |
| `rl4lms/envs/text_generation/policy/base_policy.py`、`policy/causal_policy.py` | 策略公共契约与三网络装配 |
| `rl4lms/envs/text_generation/warm_start.py` | 三层断点续训 mixin（含 off-policy 预留位） |
| `rl4lms/envs/text_generation/env.py`、`evaluation_utils.py`、`logging_utils.py` | 环境、评估管线、实验落盘 |
| `rl4lms/algorithms/ppo/ppo.py` | `train()` 更新引擎的代表 |
| `rl4lms/algorithms/common/maskable/buffers.py` | 1-D 扁平 rollout buffer |

---

## 4. 核心概念与源码讲解

### 4.1 分层复盘：一条配置驱动的装配线

#### 4.1.1 概念说明

回头看，RL4LMs 的全部代码可以压成一句话：

> **它是一个把嵌套字典翻译成运行时对象的「编译器」，外加一个让数据单向流动的「循环」。**

「编译器」是 `OnPolicyTrainer._setup` 及其背后的七张注册表：输入是 YAML 读出的嵌套 dict，输出是一组活的对象（tokenizer、奖励函数、指标、数据池、环境、算法）。「循环」是 `train_and_eval`：每一轮迭代把环境采样交给 rollout 包装、把 buffer 交给 `train()`、把策略交给评估管线、把状态交给落盘与存档。除此之外，代码里没有别的「主干」。

把这条主干按职责切成十层，就是下面这张职责地图（从下往上，每层只依赖它下面的层）：

| # | 层 | 代码位置 | 职责一句话 | 谁调用它 |
| --- | --- | --- | --- | --- |
| 1 | 入口层 | `scripts/training/train_text_generation.py` | 解析 CLI、读 YAML、建 Tracker、按 alg id 分派 | 用户命令行 |
| 2 | 训练编排层 | `training_utils.py` 的 `OnPolicyTrainer` | 按依赖序装配组件、驱动迭代/评估/存档循环 | 入口层 |
| 3 | 注册表层 | `registry.py` | 字符串 id → 类（七张独立命名空间） | 训练层的 `build_*` |
| 4 | 数据层 | `data_pools/text_generation_pool.py` | `Sample` 契约 + 各任务数据池 | `build_datapool` |
| 5 | 环境层 | `envs/text_generation/env.py` + `observation.py` | gym 化：reset/step、状态编码 | 向量化环境 |
| 6 | 奖励/指标层 | `reward.py` / `metric.py` / `preference_reward.py` | 驱动训练的分数 vs 只监控的分数 | 环境的 step / 评估管线 |
| 7 | 策略层 | `policy/base_policy.py` + `causal_policy.py` / `seq2seq_policy.py` | 三网络 actor-critic + generate 前向 | rollout 包装层与算法层 |
| 8 | rollout 包装层 | `alg_wrappers.py` | 采样、KL 奖励、buffer、日志的统一代劳 | 算法基类 |
| 9 | 算法层 | `algorithms/{ppo,a2c,trpo,nlpo}` | 唯一抽象方法 `train()`：如何用 buffer 更新参数 | 包装层组合出的类 |
| 10 | 实验管理层 | `logging_utils.py` + `warm_start.py` | 唯一落盘出口；三层断点续训 | 所有层 |

这个分层回答了一个初学者最容易困惑的问题：**「我到底该改哪一层？」**

- 换数据、换任务 → 层 4（u7-l1）；
- 换打分逻辑 → 层 6（u3 全单元、u7-l5）;
- 换更新规则 → 层 9（u7-l2）；
- 换网络结构 → 层 7（u7-l3）;
- **换训练范式（on-policy → offline/监督/偏好类）→ 不在 1～9 里找，走「另立 Trainer」路线**（u6-l4 的 `SupervisedTrainer` 已示范过这种「平行入口」，第 4.3 节会用到这个结论）。

#### 4.1.2 核心流程

把十层串成一次完整训练的执行流，是下面八个阶段。这就是「综合实践」要求你默画的那张图的文字版：

```
YAML 文件（scripts/training/task_configs/**.yml）
   │  yaml.safe_load
   ▼
嵌套 config dict ──────► Tracker（先落盘 config.json，建立实验目录）
   │
   ▼
main()：按 config["alg"]["id"] 是否含 "supervised" 分派
   ├──► SupervisedTrainer（4 个配置块，无环境无奖励）
   └──► OnPolicyTrainer（6 个配置块）
   ▼
_setup() 依赖序装配（load_trainer_state 必须最先）
   1. load_trainer_state   ← 断点续训：找编号最大的 checkpoint
   2. build_tokenizer      ← AutoTokenizer
   3. build_reward_fn     ← RewardFunctionRegistry
   4. build_metrics       ← MetricRegistry
   5. build_datapool      ← DataPoolRegistry.prepare ×（train/val/test）
   6. build_env           ← TextGenEnv × n_envs（SubprocVecEnv）
   7. build_alg           ← 三注册表协作：wrap_onpolicy_alg 动态组合类
   ▼
train_and_eval() 外层循环：for epoch in range(n_iters)
   │   alg.learn(n_envs × n_steps)
   │   按 save_every / eval_every 存档、评估
   ▼
collect_rollouts（包装类整体代劳）
   ├── 第一拍：policy.generate（打补丁的 HF generate，产出逐步动作）
   ├── 第二拍：逐步回放 → env.step（任务奖励）
   │            + forward_policy / forward_value / get_log_probs_ref_model
   │            → log_prob、value、KL 奖励
   ├── TransitionInfo 暂存 → _add_to_buffer → 1-D 扁平 buffer → GAE
   └── 结束：KLController.step、rollout_info.jsonl
   ▼
alg.train()（PPO/A2C/TRPO/NLPO 各自的更新规则）→ training_info.jsonl
   ▼
evaluate_on_samples：批量生成 → 逐指标打分 → 预测与指标落盘
   ▼
tracker.save_auto_model（最终只存语言模型主干 → model/）
```

八个阶段一句话概括各自的「输入契约」：

1. **加载**：文件 → 嵌套 dict（除 CLI 参数外无其他输入）。
2. **分派**：dict + 一个字符串子串判断（`"supervised" in config["alg"]["id"]`）。
3. **装配**：dict → 对象图（组件间零直接引用，全部由 Trainer 属性串起来）。
4. **循环**：n_iters 次「learn + 存档 + 评估」，量纲是**迭代**不是 epoch（u6-l1）。
5. **采样**：观测 → 动作序列 →（观测、动作、奖励、log-prob、value、掩码）转移流。
6. **更新**：buffer → 参数增量（唯一会改模型权重的地方）。
7. **评估**：策略 + 指标 → jsonl/json 文件（不反哺训练，只供选优）。
8. **保存**：三份状态（策略权重 / KL 系数 / 迭代号）+ 最终主干。

#### 4.1.3 源码精读

按数据流顺序，逐点对应代码（建议对照阅读，验证你脑中的图与代码一致）：

**① 入口分派**：[scripts/training/train_text_generation.py:L22-L55](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py#L22-L55) —— 全部入口逻辑只有 30 余行：`yaml.safe_load` 读配置、构建 `Tracker`、然后按 `alg.id` 是否含 `"supervised"` 子串二选一。入口层没有任何训练逻辑，也不查注册表——查表是 `build_*` 工厂的事。

**② 依赖序装配**：[rl4lms/envs/text_generation/training_utils.py:L151-L178](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L151-L178) —— `_setup` 的七个调用顺序就是「编译器」的语序：先 `load_trainer_state`（让 `build_alg` 能接住 warm start 状态，u6-l3 的 off-by-one 边界正源于此），再依次 build 六件套，最后抽出 `n_steps_per_iter = num_envs × alg.n_steps` 的步数语义。

**③ 工厂模式**：[rl4lms/envs/text_generation/training_utils.py:L34-L95](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L34-L95) —— 六个 `build_*` 全部是「id 查表、args 实例化」的同构写法；`build_env` 里 `make_vec_env(..., vec_env_cls=SubprocVecEnv, ...)` 一行决定了环境侧的进程级并行（u7-l4）。

**④ 三注册表协作**：[rl4lms/envs/text_generation/training_utils.py:L98-L123](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L98-L123) —— `build_alg` 是装配的收官步：同一个 alg id 查算法表拿到 `alg_cls`、查包装表拿到 `wrap_onpolicy_alg`、policy id 查策略表拿到 `policy_cls`，随后 `alg.load_from_dict(alg_state)` 接住断点状态。注意 `alg_config["kl_div"]["coeff"]` 是**硬下标**——这是全配置里唯一 fail-fast 的必填键。

**⑤ 编排循环**：[rl4lms/envs/text_generation/training_utils.py:L194-L222](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L194-L222) —— `train_and_eval`：训练前先评一次 val+test（拿到零点基线），循环体内 `learn → 存档 → 周期评估`，循环后最终评估 + `save_auto_model`。`epoch` 变量实为迭代号。

**⑥ rollout 主链路**：[rl4lms/envs/text_generation/alg_wrappers.py:L352-L404](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L352-L404) 与 [rl4lms/envs/text_generation/alg_wrappers.py:L141-L288](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L141-L288) —— `collect_rollouts` 外层只管「buffer 未满就再生成一批 + 汇总日志 + 步进 KL 控制器」；真正的双拍流水线在 `generate_batch` 里（u5-l1 已十步拆解）。

**⑦ 环境步进**：[rl4lms/envs/text_generation/env.py:L104-L144](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/env.py#L104-L144) —— `step` 的契约即整条奖励总线的入口：`Observation.update` 追加动作 → 判 done（EOS 或步数上限） → 非批式奖励当场打分、批式奖励以 `-inf` 占位 → 六键 info 字典把文本世界带给上层。

**⑧ 更新、评估与落盘**：[rl4lms/algorithms/ppo/ppo.py:L179](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/ppo/ppo.py#L179)（`train()` 是算法层唯一必须实现的抽象方法）；[rl4lms/envs/text_generation/evaluation_utils.py:L21-L97](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/evaluation_utils.py#L21-L97)（评估与训练彻底解耦：批量生成 → 逐指标 → 落盘）；[rl4lms/envs/text_generation/logging_utils.py:L150-L152](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/logging_utils.py#L150-L152)（最终产物只存语言模型主干，不存 value/ref）。

#### 4.1.4 代码实践：「YAML 即 dict」装配实验

**实践目标**：亲手验证分层复盘的核心论断——YAML 文件在这条装配线里没有任何特殊地位，纯 Python 字典与之完全等价。理解了这一点，「配置驱动」就不再神秘。

**操作步骤**：

1. 在项目根目录新建脚本（可放任意位置，仅用于观察，不修改源码），内容如下（**示例代码**）：

   ```python
   #!/usr/bin/env python
   # yaml_is_dict_demo.py —— 只装配、不训练（与 gpt2_ppo.yml 等价的纯 dict 配置）
   from rl4lms.envs.text_generation.training_utils import (
       build_tokenizer, build_reward_fn, build_metrics, build_datapool,
   )

   config = {
       "tokenizer": {"model_name": "gpt2", "pad_token_as_eos_token": True},
       "reward_fn": {"id": "increasing_numbers", "args": {"min_tokens": 20}},
       "datapool": {"id": "dummy_pool",
                    "args": {"n_samples": 50, "prompt": "1 2 3"}},
       "metrics": [{"id": "increasing_numbers", "args": {"min_tokens": 20}}],
   }

   tok = build_tokenizer(config["tokenizer"])
   reward = build_reward_fn(config["reward_fn"])
   metrics = build_metrics(config["metrics"])
   pools = build_datapool(config["datapool"])

   print(type(tok).__name__, type(reward).__name__,
         type(metrics[0]).__name__, type(pools["train"][0][0]).__name__)
   print("train/val/test 池大小:", len(pools["train"]), len(pools["val"]), len(pools["test"]))
   ```

2. 在已 `pip install -e .` 的环境中运行 `python yaml_is_dict_demo.py`。注意 `dummy_pool` 的 `prepare` 要求必填的 `prompt` 参数（见 [rl4lms/envs/text_generation/test_datapool.py:L5-L12](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/test_datapool.py#L5-L12)），`split` 由 `build_datapool` 注入——这正是 u2-l1「三个 split 独立调用三次 prepare」的现场。

**需要观察的现象**：四行装配全部成功；打印出的类型分别是 `GPT2Tokenizer`（或 `GPT2TokenizerFast`）、`RewardIncreasingNumbers`、`IncreasingNumbersinText`、`Sample`；三个 split 的池大小相同（本例均为 50，`dummy_pool` 凭空造样本，无需下载数据）。

**预期结果**：你将看到 id 字符串在装配阶段被逐个翻译成 Python 对象——这正是「编译器」隐喻的直接证据。若把 `reward_fn.id` 故意改错成 `"increasing_number"`，错误会在**这一步**立即以 `KeyError` 爆出，而不是等到训练中途——这就是 u1-l3「拼错 id 在装配期即报错」的结论。

**待本地验证**：具体打印的 tokenizer 类名与池大小数值取决于本地安装的 transformers 版本与 `dummy_pool` 的默认配置，请以实际输出为准。

#### 4.1.5 小练习与答案

**练习 1**：如果把 `build_datapool` 从 `_setup` 的第 5 步挪到 `build_env` 之后，会发生什么？

**参考答案**：直接报错。`build_env` 的签名要求传入 `train_samples`（[training_utils.py:L79-L82](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L79-L82)），而它来自 `build_datapool` 的返回值——装配顺序本质上是依赖图的拓扑序，不是任意排列。

**练习 2**：为什么 `load_trainer_state` 必须是 `_setup` 的第一步，而不是最后一步？

**参考答案**：因为 `build_alg` 需要接收 warm start 的策略状态与 KL 状态（[training_utils.py:L164-L167](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L164-L167)）。如果先装配再恢复，`build_alg` 拿到的就是 `None` 状态，权重会被预训练权重覆盖、KL 系数回到初始值——断点续训就名存实亡了。

**练习 3**：在这条装配线上，「唯一会修改模型权重的地方」和「唯一的落盘出口」分别在哪一层？

**参考答案**：改权重的只有算法层的 `train()`（以及 warm start 恢复时的 `load_from_dict`）；落盘出口只有实验管理层的 `Tracker`——rollout/training 两条 jsonl、预测 json、指标 jsonl、checkpoint、最终模型全部经它写出，wandb 只是它背后的可选第二通道。

---

### 4.2 关键设计取舍：动机与代价

#### 4.2.1 概念说明

架构复盘的第二步不是背下「是什么」，而是回答「**为什么非这样不可**」。每个关键设计都是对一个具体约束的回应；回应从来不是免费的——代价写在代码里，只是初学者常常视而不见。逐一过一遍六个核心取舍（均已在前面各讲出现，这里收拢成对照视角）：

**取舍一：1-D 扁平 buffer。**约束是「变长 episode × SB3 的定长预分配 buffer」。文本生成回合长短不齐（EOS 提前终止），SB3 的 `DictRolloutBuffer` 却按 `(n_steps, n_envs)` 预分配。回应：以 `n_envs=1` 构造扁平 buffer，把多环境的转移摊平成一条一维流，回合边界改由 `episode_start` 标记表达；GAE 恰在 buffer 翻满瞬间触发。代价：多了一次「`TransitionInfo` 按 env 暂存 → 逐个塞入 buffer」的中转拷贝；且「buffer 恰好在转移边界翻满」的假设并不总是成立——`_add_to_buffer` 里 GAE 只能取「下一转移的 value 或 0」做 bootstrap（u5-l1 已分析过这一近似）。

**取舍二：改造 HF `generate`。**约束是「PPO 的 ratio、KL 奖励、NLPO 掩码都依赖**每步**的 logits，而原生 `generate` 只保留整形后分数、raw logits 在循环内即被丢弃」。回应：fork transformers 4.18 的生成代码，运行时把模型类的 `__bases__` 里的 `GenerationMixin` 换成补丁类 `GenerationMixinWithRawScores`。代价：类级全局变异、不可撤销、锁死 transformers 4.18（u4-l4）。

**取舍三：双模型族策略。**约束是「解码器-only 与编码器-解码器两种 LM 的输入构造完全不同，但四套算法希望共用一个策略接口」。回应：以 `LMActorCriticPolicy` 抽象基类规定 8 个抽象方法，causal / seq2seq 两族各自实现。代价：两族之间出现了不对称（seq2seq 前向放弃 KV 缓存整段重算；TRPO 依赖的 `get_distribution` 仅 causal 实现，u5-l4）。

**取舍四：同源三网络。**约束是「KL 锚定需要冻结参考，值函数需要独立 critic」。回应：从同一预训练权重独立加载 policy / value / ref 三份模型。代价：显存 ×3 外加优化器状态；ref 全程冻结、不进 checkpoint（u6-l3）。

**取舍五：配置驱动 + 七张注册表。**约束是「GRUE 基准要求跑 2000+ 次实验，任务×奖励×指标×算法×策略的**组合爆炸**不可能靠手写脚本管理」。回应：一切组件以字符串 id 引用，`Registry.add` 运行时注入。代价：拼错 id 到装配期才炸；跨块一致性（`max_new_tokens` 对齐 `max_episode_length`、policy 族匹配模型）无任何校验，全是隐式契约（u7-l1 的七条清单）。

**取舍六：KL 惩罚走奖励侧而非损失侧。**约束是「KL 约束必须**逐 token**生效且能进优势估计，但 PPO 的损失函数来自 SB3、不便掺入 ref 前向」。回应：rollout 期在 no_grad 下算出 \( r_{kl} = -\beta \cdot (\log \pi - \log \pi_{ref}) \)，与环境奖励相加后进 buffer、参与 GAE。代价：训练期损失里看不到任何 KL 项（读 `ppo.py` 的人会误以为没有 KL 控制）；KL 因此只通过优势间接影响梯度，而非作为一个可微正则项。

#### 4.2.2 核心流程

把六个取舍压成一张对照表（**约束 → 回应 → 代价**是架构评审的标准三栏，建议读者把它内化为审读任何框架的姿势）：

| 设计 | 回答的约束 | 解决方案 | 付出的代价 | 代码锚点 |
| --- | --- | --- | --- | --- |
| 1-D 扁平 buffer | 变长 episode × 定长预分配 | `n_envs=1` 扁平化 + `episode_start` 标记 | 中转拷贝；GAE 的 bootstrap 近似 | `alg_wrappers.py:L113-L121` |
| HF generate 改造 | RL 需要逐步 raw/processed logits | 替换 `__bases__` 注入补丁类 | 全局变异、锁版 4.18 | `hf_generation_utils.py:L3481-L3492` |
| 双模型族策略 | 两族 LM 输入构造不同 × 一套算法接口 | 抽象基类 + 8 个抽象方法 | 两族不对称、维护翻倍 | `policy/base_policy.py:L269-L364` |
| 同源三网络 | 冻结参考 + 独立 critic | 同权重独立加载三份 | 显存 ×3；ref 不可训 | `causal_policy.py:L68-L79` |
| 配置驱动 + 注册表 | 组合爆炸的实验管理 | id → 类的七张表 | 装配期才报错；隐式契约无校验 | `registry.py` 全文件 |
| KL 奖励环境侧 | 逐 token KL 且不动 SB3 损失 | rollout 期折算成奖励进 GAE | 损失里看不到 KL；只能经优势间接生效 | `alg_wrappers.py:L237-L248` |

一个值得单独强调的观察：这六个取舍里有**五个**都是「为了复用上游基础设施而付出的适配成本」——为了复用 SB3 的 buffer/训练骨架，甘愿摊平转移、把 KL 挪出损失；为了复用 HF 的 generate 生态，甘愿 fork 并打运行时补丁；为了复用 transformers 的两族模型，甘愿维护两套策略实现。RL4LMs 的架构史就是一部「站在巨人肩上要付的过路费」清单。

#### 4.2.3 源码精读

三个旗舰取舍的代码证据（其余三个的锚点已在表中给出）：

**① 1-D 扁平 buffer 的构造现场**：[rl4lms/envs/text_generation/alg_wrappers.py:L112-L121](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L112-L121) —— 包装类初始化时直接顶替 SB3 装好的 rollout buffer：容量是 `n_steps * num_envs`，但 `n_envs=1`。注释 `# flattened rollout buffer` 一行就是整个设计的自白。buffer 实现见 [rl4lms/algorithms/common/maskable/buffers.py:L122](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/algorithms/common/maskable/buffers.py#L122) 的 `MaskableDictRolloutBuffer`——「Maskable」意味着即便跑 PPO 也用掩码版 buffer，为 NLPO 预付了一点点内存税（u7-l4）。

**② `__bases__` 替换现场**：[rl4lms/envs/text_generation/hf_generation_utils.py:L3481-L3492](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/hf_generation_utils.py#L3481-L3492) —— `override_generation_routines` 递归遍历模型类的基类元组，把 `GenerationMixin` 换成 `GenerationMixinWithRawScores` 再整体写回 `cls.__bases__`。补丁后的采样循环在 [rl4lms/envs/text_generation/hf_generation_utils.py:L1976-L1988](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/hf_generation_utils.py#L1976-L1988) 存下 `(raw, processed)` 二元组：`next_token_logits_raw` 是未经任何 logits 处理器加工的原始分布（算 KL），`next_token_scores` 是加工后的分布（反推动作掩码）。调用点在 [rl4lms/envs/text_generation/policy/causal_policy.py:L68-L72](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L68-L72)——实例化 policy 模型的当下就对它的**类**动了手术。

**③ KL 走奖励侧的现场**：[rl4lms/envs/text_generation/alg_wrappers.py:L237-L248](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L237-L248) —— 在 `torch.no_grad()` 下算出 `kl_div = raw_log_probs - ref_log_probs`，乘 `self._kl_controller.kl_coeff` 取负得 KL 奖励，加到环境奖励上得 `total_rewards`。全程在 rollout 阶段完成，`train()` 里的损失从此与 ref 模型无关（u5-l3）。自适应系数的更新规则在 [rl4lms/envs/text_generation/kl_controllers.py:L10-L17](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/kl_controllers.py#L10-L17)：相对偏差 clip 到 ±0.2、乘性步长 0.1，每轮 rollout 末步进一次。

#### 4.2.4 代码实践：观察类级变异的 MRO 代价

**实践目标**：亲眼确认取舍二的「代价」不是一句空话——`override_generation_routines` 改的不是某个实例，而是**整个模型类**；并且确认这一变异会传导到所有后续创建的实例。

**操作步骤**：

1. 新建脚本（**示例代码**）：

   ```python
   # mro_experiment.py —— 观察 __bases__ 替换的类级效应
   from transformers import GPT2LMHeadModel
   from rl4lms.envs.text_generation.hf_generation_utils import (
       override_generation_routines, GenerationMixinWithRawScores,
   )
   import transformers
   print("锁版检查: transformers", transformers.__version__)

   cls = GPT2LMHeadModel
   print("补丁前:", GenerationMixinWithRawScores in cls.__mro__)

   cls = override_generation_routines(cls)

   print("补丁后:", GenerationMixinWithRawScores in cls.__mro__)
   print("MRO:", [c.__name__ for c in cls.__mro__[:4]])
   ```

2. 在项目环境（依赖锁版 transformers 4.18）中运行 `python mro_experiment.py`。

**需要观察的现象**：补丁前 `False`、补丁后 `True`；MRO 前几个类名中出现了 `GenerationMixinWithRawScores`（在 `GPT2PreTrainedModel` 之前）。再在脚本末尾追加一行 `from transformers import AutoModelForCausalLM; m = AutoModelForCausalLM.from_pretrained("gpt2")`，你会发现**之后**创建的任何 gpt2 实例也都带着这个补丁——变异发生在类上，无法按实例撤销。

**预期结果**：由此得出取舍二的完整代价清单：① 全局性——同一进程内所有 gpt2 模型（包括 ref、value）共享同一个被改的类；② 不可逆——`__bases__` 换回旧元组虽理论可行，但代码没有提供撤销接口；③ 锁版——补丁 fork 自 transformers 4.18 的 `generation_utils`，上游重构后补丁即失效。

**待本地验证**：MRO 打印的具体顺序（是否恰好是 `[GPT2LMHeadModel, GPT2PreTrainedModel, ..., GenerationMixinWithRawScores, ...]`）取决于 transformers 的类定义，请以实际输出为准。

#### 4.2.5 小练习与答案

**练习 1**：为什么「KL 惩罚进奖励」对 GAE 是**免费**的，而对损失函数是**昂贵**的？（提示：想想 ref 前向需要梯度吗？）

**参考答案**：KL 项只需要 ref 模型的 **no_grad** 前向——它是一个数值，不是一个可微项。放进奖励里，GAE 自然把它折算进优势，无需向 ref 模型回传梯度；若放进损失里，就必须把 \(\log \pi_{ref}\) 写进计算图，ref 模型被迫参与反传——这既违背「ref 冻结」的语义，又白白多存一份激活。所以这个取舍本质是「数值可以走奖励总线，可微项才走损失总线」。

**练习 2**：双模型族策略的代价清单里，「TRPO 只能搭配 causal」暴露的是哪一层的契约漏洞？

**参考答案**：暴露的是「契约只是最小公倍数」的问题（u4-l1 的结论）。`LMActorCriticPolicy` 只规定了 8 个抽象方法，TRPO 需要的 `get_distribution` / `predict_values` 是契约外的编外方法，只有 causal 策略顺手实现了。这说明抽象契约划线过低时，算法层只能靠鸭子类型「碰运气」——这是复用接口换取灵活性的又一笔过路费。

**练习 3**：如果把 `MaskableDictRolloutBuffer` 换回普通 `DictRolloutBuffer`，PPO 还能跑吗？NLPO 呢？

**参考答案**：PPO 大概率能跑（掩码恒为全 1 时两者行为一致，u5-l5），但需要同步改掉 `rollout_buffer.add(..., action_masks=...)` 与 `get()` 中的掩码存取代码。NLPO 则直接瘫痪——它的核心数据流（掩码随转移落盘、训练期重放）就住在 maskable buffer 里。这说明「为 NLPO 预付」的取舍实际上把**一个算法的需求**摊派成了**所有算法的公共依赖**。

---

### 4.3 与 RLHF 生态的对照：从 RL4LMs 到 DPO

#### 4.3.1 概念说明

复盘的最后一步是把 RL4LMs 放回它的历史坐标。它出自论文 *"Is Reinforcement Learning (Not) for Natural Language Processing?"*（Ramamurthy 等，2022，[README.md:L13](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L13)），这篇论文做了两件事：提出 GRUE 基准（General Reinforced Generation benchmark）与 NLPO 算法，并在超过 2000 次实验（[README.md:L17](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L17)）中系统对比了监督与 RL 微调——论文报告的总体结论是：当奖励函数与真实评估指标对齐时，PPO/NLPO 微调在多数任务上可匹配或超过监督基线，而 NLPO 借助动作掩码在大词表下更稳定（详见论文实验章节）。

用 InstructGPT 的三阶段管线做参照系，RL4LMs 的覆盖面一目了然：

| RLHF 阶段 | InstructGPT 的做法 | RL4LMs 对应物 | 完备程度 |
| --- | --- | --- | --- |
| ① SFT | 在高质量示范上监督微调 | `SupervisedTrainer`（u6-l4） | ✅ 有，且产出可直接经 `*_on_supervised` 配置衔接 RL |
| ② RM 训练 | 在人工成对偏好上训练打分模型 | 三种形态并存：规则/指标型奖励（u3-l1/l2）、分类器奖励（u3-l4）、`CommonGenPrefRM` 偏好模型（u7-l5，其人评数据来自 [README.md:L294-L296](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/README.md#L294-L296) 所述的众包模板） | ⚠️ 有打分器，但**偏好对数据集 → 训练 RM** 这条流水线不在框架内（`train_intent_classifier.py` 训练的是分类器，非偏好对 RM） |
| ③ RL 优化 | PPO + KL 惩罚锚定 SFT 模型 | 本框架的主体：四算法 + KL 控制器（u5 全单元） | ✅ 完整，且 GRUE 的立场是「奖励不必须是人训的 RM，NLG 指标也能当奖励」 |

这个对照揭示了 RL4LMs 的方法论立场：它是 **RLHF 的「去 RM 化」先驱**——论证了当任务存在良好指标（ROUGE、BLEURT、BERTScore……）时，可以跳过昂贵的人工标注与 RM 训练，直接用指标当奖励。这与后来 DPO 的「去 RL 化」形成有趣的接力：DPO 干掉了③里的采样循环，RL4LMs 干掉了②。

于是「给 RL4LMs 增加一个 DPO 类算法」成了一个绝佳的架构终考：DPO 同时挑战这条装配线的两个根基——**它不需要 rollout（环境、奖励函数整条线失业）**，**它的数据不是 `Sample`（prompt + references）而是偏好对（chosen/rejected）**。

#### 4.3.2 核心流程

先做一次「换层分析」的预演（500 字短文的骨架，第 5 节要求你自己写完整版）：

**必须动的层**：

1. **数据层**：`Sample` 没有 chosen/rejected 概念，`references` 语义完全不同。需要一个偏好对数据类与新数据池（或在 `meta_data` 里塞两个文本——更脏但改动更小）。
2. **训练编排层**：DPO 是**离线**算法，环境、奖励函数、`n_envs`、KL 控制器全部无关。应效仿 `SupervisedTrainer` 的先例（它已经示范了「绕开 env/rollout 另立一条训练路径」的合法姿势，见 [training_utils.py:L225-L321](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L225-L321)），新写一个 `DPOTrainer`，入口分派加一个分支。
3. **配置层**：`build_alg` 硬性要求 `alg_config["kl_div"]["coeff"]`（[training_utils.py:L119](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L119)），DPO 路径根本不该走 `build_alg`——这反过来证明新 Trainer 是唯一干净的接法。

**可直接复用的层**：

1. **策略层的整段前向机器**：DPO 损失需要的全部原料是 \(\log \pi_\theta(y \mid x)\) 与 \(\log \pi_{ref}(y \mid x)\)（对完整序列、非逐步）——ref 模型的加载与冻结（[causal_policy.py:L74-L75](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/policy/causal_policy.py#L74-L75)）就是为此而生的现成部件；`evaluate_actions` 风格的整段重算（u4-l2）稍加改写即可产出序列级 log-prob。
2. **实验管理层**：`Tracker` 的全部产物管线与三层 warm start 存取（策略权重经 `ActorCriticWarmStartMixin`，[warm_start.py:L27-L41](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py#L27-L41)）原样可用——DPO 同样有策略权重与优化器状态要存。
3. **评估层**：`evaluate_on_samples` + `BaseMetric` 完全无需改动，训练完照样能算 ROUGE/BERTScore（DPO 论文的惯例是另报 reward margin，可作为一个自定义 `BaseMetric` 的练习）。

**框架自己预留的伏笔**：这不是我们的一厢情愿——库作者早就在两处留下了 off-policy 的钩子（见 4.3.3）。

#### 4.3.3 源码精读

**① 算法注册表的类型自白**：[rl4lms/envs/text_generation/registry.py:L211-L219](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/registry.py#L211-L219) —— `AlgorithmRegistry.get` 的返回类型注解是 `Union[Type[OnPolicyAlgorithm], Type[OffPolicyAlgorithm]]`。当前四表里只住了在线算法，但类型签名表明作者明确设想过离线算法入驻（虽然 DPO 连 `OffPolicyAlgorithm` 都不是——它没有 replay buffer，这提示「新范式应挂在训练编排层而非算法注册表」）。

**② off-policy 的断点续训预留位**：[rl4lms/envs/text_generation/warm_start.py:L78-L89](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/warm_start.py#L78-L89) —— `OffPolicyWarmStartMixin` 保存/恢复 replay buffer，注释里还留着 `# TBD` 的自问。经全库检索，它没有任何调用方——u6-l3 已确认这是死代码。死代码也是架构证据：**warm start 体系当初就按三类算法（actor-only / actor-critic / off-policy）分层设计**，接入新训练范式时应该顺着这层的分层惯性走，而不是硬挤进现有四算法的框架。

**③ 学习型奖励的雏形**：[rl4lms/envs/text_generation/preference_reward.py:L189-L218](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/preference_reward.py#L189-L218) —— `CommonGenPrefRM` 是一个**预训练好的**偏好打分器（T5-11B 用解码首步的 good/bad logits 做二元 softmax，u7-l5）。它是 RLHF 管线阶段②的一个「结果」被插进阶段③当奖励用——恰好反衬出框架缺失的一环：**训练这个打分器的偏好对流水线**（众包模板 → 数据集 → 训练循环）不在框架里，只有 `train_intent_classifier.py` 这个训练**分类器**的孤例。

**④ 对照：RL4LMs 自己的「平行入口」先例**：[scripts/training/train_text_generation.py:L37-L45](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/scripts/training/train_text_generation.py#L37-L45) —— 分派逻辑用 `"supervised" in config["alg"]["id"]` 一个子串判断切出两条完全不同的训练路径。DPO 接入的最小改动就是把这个判断扩成三分支（或更干净：按配置块结构分派——有 `env` 块走 on-policy，有 `preference_data` 块走 DPO）。

#### 4.3.4 代码实践：「DPO 预埋点」扫描

**实践目标**：亲手验证 4.3.2 的换层分析有代码依据——库确实为离线/新范式预留了接缝；并测量接入 DPO 的「表面积」到底有多大。

**操作步骤**：

1. 新建脚本（**示例代码**）：

   ```python
   # dpo_surface_scan.py —— 扫描接入 DPO 的预埋点与阻碍点
   import inspect
   from rl4lms.envs.text_generation.registry import AlgorithmRegistry
   from rl4lms.envs.text_generation.warm_start import OffPolicyWarmStartMixin
   from rl4lms.envs.text_generation.training_utils import build_alg

   # 预埋点 1：注册表类型注解
   print("AlgorithmRegistry.get 返回注解:",
         inspect.signature(AlgorithmRegistry.get).return_annotation)

   # 预埋点 2：off-policy 断点续训 mixin（死代码但已就位）
   print("OffPolicyWarmStartMixin 已定义:", OffPolicyWarmStartMixin.__name__)

   # 阻碍点：build_alg 对 kl_div 的硬依赖
   src = inspect.getsource(build_alg)
   print('kl_div 硬下标出现次数:', src.count('kl_div'))
   ```

2. 运行 `python dpo_surface_scan.py`。
3. 再执行一次全文检索：`grep -rn "OffPolicyWarmStartMixin" rl4lms/`，确认除定义处外无引用。

**需要观察的现象**：返回注解打印出包含 `OffPolicyAlgorithm` 的联合类型；`kl_div` 在 `build_alg` 源码中出现 3 次（`["coeff"]` 硬下标与两次 `.get`）；grep 只命中 `warm_start.py` 的定义行。

**预期结果**：三处证据合成一个判断——接入 DPO 的正确姿势**不是**往 `AlgorithmRegistry` 里塞类（`build_alg` 的 KL 耦合与 rollout 假设会处处掣肘），而是像 `SupervisedTrainer` 那样在训练编排层**另立一条平行路径**，复用策略层、评估层、实验管理层的现成机器。改动表面积 ≈ 一个新数据类 + 一个新 Trainer + 入口一个新分支。

**待本地验证**：`kl_div` 出现次数以你仓库版本的 `build_alg` 源码为准（本讲引用的 HEAD 中为 3 处：L119 的硬下标、L120 与 L121 的 `.get`）。

#### 4.3.5 小练习与答案

**练习 1**：RL4LMs 用 NLG 指标当奖励，跳过了 RM 训练；DPO 用策略比值隐式定义奖励，跳过了 RM 与 RL。两者对「奖励从哪来」的回答，各自牺牲了什么？

**参考答案**：RL4LMs 的代价是**奖励的保真度上限受限于指标**——ROUGE 高不完全等于人类觉得好（论文也只在「指标对齐任务目标」的前提下报告优势）；它换来的是零标注成本与可解释性。DPO 的代价是**奖励不再是独立可审计的模型**——你无法单独评估或干预奖励，且依赖偏好对数据的质量与覆盖面；它换来的是训练的稳定性与简单性（离线、无采样、无 KL 控制器调参）。

**练习 2**：DPO 损失里的 \(\beta \log \frac{\pi_\theta}{\pi_{ref}}\) 与 RL4LMs 的 KL 奖励 \(-\beta(\log \pi - \log \pi_{ref})\)，形式上都出现「策略对 ref 的比值」，语义有何不同？

**参考答案**：KL 奖励是把偏离去向当**惩罚**加在环境奖励里，进 GAE 影响优势，控制「训练中别跑太远」；DPO 的比值是 Bradley-Terry 模型下**奖励的定义本身**（可差一个与 y 无关的常数），它在两个候选间求差后进 sigmoid，衡量的是「偏好概率」。前者的 \(\beta\) 由 KLController 动态调节（u5-l2），后者的 \(\beta\) 是固定超参。

**练习 3**：如果只想做最小 DPO 实验，连新数据池都不想注册，能利用 `Sample` 的现有字段承载偏好对吗？

**参考答案**：能，但不优雅——例如把 chosen 文本放 `references[0]`、rejected 文本放 `meta_data["rejected"]`。`Sample` 是纯 dataclass 且不做运行时类型检查（u2-l1），任何字段都能塞进 `meta_data`。代价是语义腐化：`references` 同时被奖励函数解释为「打分参考」，训练后若想对同一数据池做 RL 评估管线会全部踩雷。架构上更干净的做法是新定义 `PreferenceSample` 数据类与配套数据池——这也正是综合实践短文里你应该论证的第一个决策点。

---

## 5. 综合实践

本讲综合实践就是规格任务本身，分两个子任务，完成后可以把产物放进你自己的学习仓库。

### 任务一：默画完整数据流图

**实践目标**：合上所有讲义与 IDE，在白纸上画出「YAML → 组件装配 → rollout → 训练 → 评估 → 保存」的完整数据流图，并标注**每一步用到的类与所在文件**。

**操作步骤**：

1. 白纸手画（不许翻讲义），至少覆盖：1 个入口判断、7 个装配步骤（含顺序）、双拍流水线内 3 路前向、3 类奖励的结算位置、GAE 触发时机、`train()` 与 buffer 的关系、3 类评估时机、3 类落盘产物、最终保存什么不保存什么。
2. 画完再对照两个源头自查：本讲 4.1.2 的八阶段流程图，以及真实代码——重点核对装配顺序（[training_utils.py:L151-L178](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/training_utils.py#L151-L178)）与 `generate_batch` 的三路前向（[alg_wrappers.py:L185-L248](https://github.com/allenai/RL4LMs/blob/97df0bd2f7406a906206c9610aea795fbf52884c/rl4lms/envs/text_generation/alg_wrappers.py#L185-L248)）。

**验收清单**（每答对一项 1 分，低于 14 分重画）：

| 检查点 | 应能回答 |
| --- | --- |
| 入口分派条件 | `"supervised" in config["alg"]["id"]`，`train_text_generation.py:L37` |
| 为什么 `load_trainer_state` 最先 | `build_alg` 要接 warm start 状态 |
| 装配顺序 7 步 | state → tokenizer → reward → metrics → datapool → env → alg |
| 三个 split 各自 `prepare` | `build_datapool` 调 `DataPoolRegistry.get` 三次 |
| 三注册表协作 | `build_alg` 同一 alg id 查 Algorithm + Wrapper 两表，policy id 查第三表 |
| 双拍流水线 | 第一拍 `policy.generate`；第二拍逐 token 三路前向 |
| 三路前向产出的三元组 | log_prob（raw+processed）、value、ref_log_prob |
| KL 奖励结算位置 | rollout 期 no_grad，加进 total_rewards，**不进** train() 损失 |
| 批式奖励结算位置 | `_add_to_buffer` 开头 `compute_batched_rewards` 回填 |
| GAE 触发时机 | buffer 翻满瞬间，next_values 取自下一转移或 0 |
| `train()` 读什么 | buffer 的（obs, action, log_prob, value, advantage, action_masks） |
| 三类评估时机 | 训练前 val+test、每 eval_every val、训练后 val+test |
| 两类保存物 | 周期 checkpoint（策略+KL 系数+迭代号）、最终仅 LM 主干 |
| 最终不保存什么 | ref 模型（全程冻结）、value 模型（除 checkpoint 外） |

### 任务二：500 字短文《给 RL4LMs 加一个 DPO 类算法》

**实践目标**：写下你的架构终考答卷：哪些层需要动、哪些层可直接复用、为什么。用 4.3 节的换层分析做骨架，但必须包含你自己的一句话判断——「我会在哪一层动手」。

**操作步骤**：

1. 覆盖以下四个论点（每个都要点名具体文件/类）：
   - 数据层怎么承载偏好对（新数据类 vs 复用 `Sample` 的 `meta_data`，给出你的取舍）；
   - 训练编排层为什么应另立 `DPOTrainer` 而非注册进 `AlgorithmRegistry`（引用 `build_alg` 的 `kl_div` 耦合与 `wrap_onpolicy_alg` 的 rollout 假设）；
   - 策略层哪些现成部件可直接复用（ref 模型的冻结加载、整段 log-prob 前向）；
   - 实验管理与评估层为什么零改动可用（`Tracker`、`ActorCriticWarmStartMixin`、`evaluate_on_samples`）。
2. 严格控制在 500 字左右，写成连贯短文而非提纲。
3. 写完后自查：论文按你的方案改，入口 `train_text_generation.py` 需要改几行？`registry.py` 需要动吗？如果答案分别是「≤3 行」和「不动」，说明你的方案踩在了框架的接缝上而不是把墙砸了。

**参考要点**（写完再对）：架构正确的方案应做到——新增三个文件（偏好数据池、`DPOTrainer`、DPO 损失实现），改动一个文件（入口加分支），`registry.py`、`alg_wrappers.py`、`policy/` 全部不动；复用四层现成机器（tokenizer 构建、策略前向与 ref 冻结、评估管线、落盘与断点续训）。如果你发现自己想改 `build_alg` 或 `wrap_onpolicy_alg`，说明走错了层——那是在线算法的领地，DPO 的家在 `SupervisedTrainer` 旁边。

## 6. 本讲小结

- RL4LMs 的本质是「**配置驱动的装配线 + 数据单向流动的循环**」：`_setup` 是把嵌套 dict 翻译成对象图的编译器，`train_and_eval` 是驱动迭代的外循环；十层职责各自只回答一个问题，改框架前先问「我该在哪一层动手」。
- 六个关键设计取舍全部是「为了复用上游基础设施（SB3、HF transformers）而付出的适配成本」：1-D 扁平 buffer、`__bases__` 补丁、双模型族、同源三网络、配置驱动注册表、KL 奖励环境侧——每个都有明确的约束来源与明确的代价清单。
- 在 RLHF 坐标系里，RL4LMs 覆盖了 SFT 与 RL 优化两阶段、把「RM」替换为「指标/规则/预训练打分器」，是「用指标当奖励」的先驱；它两度预埋 off-policy 接缝（注册表类型注解、`OffPolicyWarmStartMixin`），却从未启用。
- DPO 类离线偏好算法无法挤进现有四算法的框架——正确姿势是效仿 `SupervisedTrainer` 在训练编排层另立平行路径，复用策略层（ref 冻结、整段 log-prob）、评估层与实验管理层。
- 架构复盘的方法论比结论更值得带走：对每个设计问「它回答什么约束、付出什么代价」，对每个扩展问「它在哪一层动手、接缝还是砸墙」。

## 7. 下一步学习建议

本讲收官，全套 26 讲的学习路线到此闭合。三条继续前进的路：

1. **沿 RL4LMs 深耕**：把 u7-l1 的实战任务升级为真实任务——选一个 HuggingFace 数据集，从数据池、奖励、指标到 YAML 走完整闭环；或者把你 u7-l2 的 `MyPPO` 与 u7-l3 的定制策略组合起来，跑一次「自定义算法 × 自定义策略」的交叉实验。
2. **通读论文与后续工作**：精读 Ramamurthy 等（2022，arXiv:2210.01241）的实验章节，重点看 GRUE 各任务的奖励选择与 NLPO 消融——你会重新认识框架里每个参数（`ent_coef`、`kl_div`、`top_mask`）在论文里的出处；再读 Rafailov 等（2023）的 DPO 推导，对照本讲 4.3 的换层分析检验你的短文结论。
3. **转入更活跃的 RLHF 生态**：RL4LMs 锁版 transformers 4.18、以 fork 起家，这决定了它是极佳的教学标本而非生产工具。下一步建议带着本手册建立的概念地图去读 HuggingFace 的 `trl` 库（`PPOTrainer`、`DPOTrainer` 等现代实现）：找它的「装配线」（Trainer 构造）、它的「rollout 包装」（generation 阶段）、它的「KL 控制器」，你会发现术语全换了一遍，而架构问题还是同一批。

最后一条建议：把 4.1.2 那张数据流图放进你的笔记首页。三个月后如果还能凭它快速定位到任何一行代码，这套手册的目标就达成了。
