# 工具链：unshard、safetensors 与远端存储

## 1. 本讲目标

学完本讲，你应该能够：

1. 独立使用 `scripts/unshard.py` 把一份**分片 checkpoint**（u6-l2 的产物）在**单进程、纯 CPU** 环境下合并还原成完整的权重目录，并说清楚三种分片格式各自的合并原理差异。
2. 说清楚 OLMo 为什么在 `torch.save` 之外还要引入 **safetensors** 格式：它解决什么问题、`olmo/safetensors_util.py` 这层适配做了什么「额外动作」、以及训练代码为什么能**不改一行**就自动受益。
3. 读懂 `olmo/util.py` 对本地路径、S3、GCS、HTTP 等多种存储后端的统一抽象，理解 `find_latest_checkpoint` 跨后端找「最新检查点」的判定规则，从而明白为什么 OLMo 的配置里可以随手写一个 `s3://` 或 `gs://` 路径。

本讲是单元 6（检查点与容错）的收官：u6-l1 讲了非分片路径，u6-l2 讲了四种分片格式的**保存**，u6-l3 讲了断点续训；本讲讲的是**分片之后怎么用**——把训练中间产物变成可以发布、评估、转 HF 格式的完整权重。

## 2. 前置知识

### 2.1 分片 checkpoint 的「不可直接用」问题

回顾 u6-l2：FSDP 训练时每个 rank 只持有参数、梯度、优化器状态的一个分片，分片保存把单进程内存压力从约 \(12P\) 字节（\(P\) 为参数量，具体构成见 u6-l2 的推导）降到 \(12P/W\)（\(W\) 为 world size）。代价是：分片目录里的文件**不是一份完整的模型**——它必须在一个相同（或兼容）world size 的 FSDP 分布式环境里才能恢复。

但下游场景几乎都需要**完整权重**：

| 场景 | 为什么需要完整权重 |
|---|---|
| 发布 checkpoint 给社区 | 用户没有你的 world size 和 FSDP 环境 |
| 转换为 HuggingFace 格式（u7-l4） | 转换脚本按「完整参数名 → 张量」的字典工作 |
| 下游评估、微调 | 通常单卡/单机加载 |
| 人工检查某些参数值 | 不想为看一个矩阵启动 8 个进程 |

**unshard**（去分片/合并）就是把分片目录还原成一份完整 state dict 的操作。它的本质是：在单进程里，把所有 rank 的分片数据读进来，按元数据拼回每个完整张量。

### 2.2 `torch.save` 的性能瓶颈

OLMo 的非分片检查点用 `torch.save()` 写盘，它底层是标准库的 `pickle`。按 `docs/Safetensors.md` 的记录（针对 65B 模型，单个 checkpoint 约 700GB），pickle 有三个问题：

1. **慢且单线程**；
2. **必须先读入整个文件才能读其中任何一段**；
3. 一台 8 卡机器上 8 个进程各自加载同一份模型，等于**把 700GB 读 8 遍**，内存也放不下。

safetensors 用「头部 JSON 元数据 + 连续张量数据区」的布局配合**内存映射**（memory map）解决 2 和 3：张量数据不真正加载，直到代码第一次访问它；同一台机器上多个进程 mmap 同一个文件时，操作系统只保留一份物理内存页。

### 2.3 URL scheme：`s3://`、`gs://`、`http://` 是什么

对象存储服务的路径通常写成「协议名（scheme）+ `//` + bucket + `/` + key」的形式，例如 `s3://ai2-olmo/checkpoints/step1000/model.pt`。`urllib.parse.urlparse` 能把它拆成 `scheme="s3"`、`netloc="ai2-olmo"`、`path="/checkpoints/step1000/model.pt"` 三段。OLMo 的做法是：**凡是长得像 URL 的路径走远端分支，否则当本地文件处理**——这是 `util.py` 多后端抽象的第一道闸门。

### 2.4 本讲的术语

- **state dict**：`Dict` 形式的参数字典，键是参数全限定名（FQN，如 `transformer.wte.weight`）。
- **ShardedTensor**：PyTorch 旧版分布式张量容器，只存本 rank 的分片数据和全局布局元数据（各分片落在哪个 rank、形状如何）。
- **FlatParameter / flat param**：FSDP 把一个包装单元（u5-l4 讲过的 FSDP unit）内所有参数拍平拼接成的一维大张量，再按 rank 切分。
- **local cache**：远端目录的本地缓存目录，下载的分片文件先落到这里。

## 3. 本讲源码地图

| 文件 | 作用 |
|---|---|
| [scripts/unshard.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/unshard.py) | 命令行入口：把分片 checkpoint 合并还原为完整目录（model/optim/train + config.yaml） |
| [olmo/safetensors_util.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/safetensors_util.py) | safetensors 适配层：任意嵌套 state dict ⇄ `Dict[str, Tensor]` 的双向映射 |
| [olmo/util.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py) | 多协议存储抽象：`file_size` / `get_bytes_range` / `upload` / `find_latest_checkpoint` 及各后端私有实现 |
| [docs/Safetensors.md](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/docs/Safetensors.md) | 设计文档：为什么需要这层「奇怪的 safetensors 格式」 |
| [olmo/checkpoint.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py) | 本讲的「被调用方」：`unshard_checkpoint` 的四种实现、`save_state_dict`/`load_state_dict` 的 safetensors 回退 |
| [scripts/convert_pt_to_safetensors.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/convert_pt_to_safetensors.py) | 单文件转换工具：把已有的 `.pt` state dict 转成 `.safetensors` |

## 4. 核心概念与源码讲解

### 4.1 unshard 脚本：把分片 checkpoint 还原成完整权重

#### 4.1.1 概念说明

`scripts/unshard.py` 是一个薄薄的命令行外壳，真正干活的是 u6-l2 里那批 sharded checkpointer 的 `unshard_checkpoint()` 方法。它解决的问题是：**分片 checkpoint 只能配着原训练环境（FSDP + 相同 world size）一起用，而发布、评估、格式转换需要一份「谁都能加载」的完整权重**。

它的运行要求出奇地低：**不需要 GPU、不需要 `torchrun`、不需要初始化进程组**——所有合并都在单进程 CPU 上完成。这一点对动辄几百 GB 的真实 checkpoint 意味着：你可以在一台只有大内存的普通机器上完成合并。

#### 4.1.2 核心流程

脚本整体是一条五步流水线：

```text
输入: 分片 checkpoint 目录（含 config.yaml 与各 rank 分片文件）
  │
  ├─ ① TrainConfig.load(input_dir/config.yaml)     # 恢复训练配置
  ├─ ② build_sharded_checkpointer(config, name=…)   # 按类型构造 checkpointer
  ├─ ③ checkpointer.unshard_checkpoint(input_dir)   # 单进程合并 → 三个完整 state dict
  │      ├─ model_state_dict   # Dict[FQN, Tensor]
  │      ├─ optim_state_dict   # 完整优化器状态
  │      └─ trainer_state_dict # 训练进度、RNG 等
  ├─ ④ 写出 model / optim / train 三个文件（torch.save 或 safetensors）
  └─ ⑤ 拷贝 config.yaml 到输出目录
  │
输出: 一个「非分片风格」的完整 checkpoint 目录
```

注意两个细节：

- **`--model-only`** 时第 ③ 步就不加载优化器和 trainer 状态（`load_optimizer_state=load_trainer_state=False`），输出目录只有模型权重和 config.yaml——这是发布/转换场景最常用的形态；
- **trainer 状态永远用 `torch.save`**，不受 `--safe-tensors` 影响，因为里面是嵌套的进度字典与 RNG 状态，不是纯张量集合。

#### 4.1.3 源码精读

**入口与参数。** `main()` 一共五个参数，见 [scripts/unshard.py:15-22](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/unshard.py#L15-L22)：输入/输出目录、可选的分片类型覆盖、`model_only`、`safe_tensors` 与 `use_shared_mem_impl`。

第一步创建输出目录并**从输入目录的 `config.yaml` 恢复配置**，见 [scripts/unshard.py:27-29](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/unshard.py#L27-L29)。注意 `validate_paths=False`——配置里的数据路径可能指向早已失效的 S3 位置，合并权重不需要它们有效。

第二步决定用哪种 checkpointer。不传 `--type` 时**默认取配置文件里记录的 `sharded_checkpointer` 字段**（即保存时用的那种），这正是 u1-l4 讲过的「配置随 checkpoint 走」的兑现时刻：checkpoint 目录里的 config.yaml 自带格式说明书，见 [scripts/unshard.py:31-34](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/unshard.py#L31-L34)。工厂函数按 `ShardedCheckpointerType` 四选一，见 [olmo/checkpoint.py:2017-2030](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L2017-L2030)。

第三步调用 `unshard_checkpoint` 拿到三个完整 state dict，见 [scripts/unshard.py:36-40](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/unshard.py#L36-L40)。`--model-only` 就是在这里把两个加载开关置为 `False`。

第四步写出文件。`safe_tensors` 为真时模型与优化器走 `state_dict_to_safetensors_file`（4.2 的主角），否则 `torch.save`；写完立刻 `del` 释放内存，因为完整 state dict 本身就是 GB 级对象，见 [scripts/unshard.py:43-65](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/unshard.py#L43-L65)。trainer 状态固定 `torch.save`，见 [scripts/unshard.py:67-71](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/unshard.py#L67-L71)。

第五步把 `config.yaml` 原样拷进输出目录，见 [scripts/unshard.py:73-74](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/unshard.py#L73-L74)。输出物正是一套 `model.* + optim.* + train.pt + config.yaml` 四件套——与 u6-l1 的 `FullCheckpointer` 非分片产物同构；如果你把输出目录命名为 `stepN-unsharded`，它就符合 u6-l3 讲过的命名约定，Trainer 恢复时凭 `-unsharded` 后缀即可识别类型。

**命令行参数。** [scripts/unshard.py:80-104](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/unshard.py#L80-L104) 定义了四个可选参数：`--type`（覆盖配置里记录的类型）、`--model-only`、`--safe-tensors` 和 `--use-legacy-shared-mem-impl`。注意实际参数名用的是**连字符**（`--safe-tensors`），argparse 会自动转成下划线属性 `args.safe_tensors`。

**合并的三种实现。** 基类把 `unshard_checkpoint` 定义为「可选能力」，未实现则抛 `NotImplementedError`，见 [olmo/checkpoint.py:534-548](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L534-L548)。这个「可选」是认真的：

- **torch_new 不支持 unshard。** `TorchNewStyleShardedCheckpointer`（[olmo/checkpoint.py:892-930](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L892-L930)）没有重写 `unshard_checkpoint`，所以对 `torch_new` 类型跑 `unshard.py` 会直接撞上基类的 `NotImplementedError`。替代方案是模块级函数 `load_model_state()`：它借助 `torch.distributed.checkpoint` 的 `no_dist=True` 模式，单进程把 dist_cp 格式的模型状态加载进一个**未被 FSDP 包装**的裸模型，见 [olmo/checkpoint.py:320-331](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L320-L331)。

- **torch_legacy：递归拼装 ShardedTensor。** 实现见 [olmo/checkpoint.py:1051-1068](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1051-L1068)：用 `skip_keys={"rng"}` 跳过 RNG 状态（合并权重用不到），从拼装结果里弹出 `model` 和 `optim` 两个顶层键，剩余部分就是 trainer 状态。真正干活的是 `_unshard`：用线程池并行 `torch.load` 所有 `rank*.pt` 文件（每个文件由保存它的 rank 写出，见 [olmo/checkpoint.py:1340-1353](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1340-L1353)），然后**递归**遍历这组结构相同的字典，见 [olmo/checkpoint.py:1363-1379](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1363-L1379)：

  - 各 rank 相同的普通对象（字符串、整数）→ 校验一致后取 rank 0 的值；
  - 列表/字典 → 按元素递归；
  - **`ShardedTensor` → `_gather` 拼成完整张量**（按每个分片元数据里记录的 rank 与偏移写回大张量的对应区间）。

  源码在拼装前留了一句著名的注释 `# At this point in time we need 2x memory :-(`（[olmo/checkpoint.py:1357-1359](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1357-L1359)）：所有 rank 的分片加起来恰好是完整模型（约 \(4P\) 字节），拼装结果又是一份完整拷贝，所以峰值内存约为

  \[ M_{\text{peak}} \approx 2 \times S_{\text{model}} \]

  其中 \(S_{\text{model}}\) 是模型 state dict 的字节数。对 7B 模型即约 56 GB——unshard 大模型前先看内存。命令行的 `--use-legacy-shared-mem-impl` 可切换到共享内存版实现，在 world size 很大（如 1024）时更快，但对 CPU/RAM 要求更高（帮助文本见 [scripts/unshard.py:97-104](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/unshard.py#L97-L104)）。

  另一个限制：该实现开头 `assert local_cache is None`，且用 `Path(input_dir).glob("rank*.pt")` 枚举文件——**只支持本地输入目录**，远端 checkpoint 需先自行下载。

- **local：逐 rank 物化 flat param 分片。** 实现见 [olmo/checkpoint.py:1743-1865](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1743-L1865)。它是四种格式中对「离线合并」最友好的：类文档明确写着合并**无需分布式初始化**，见 [olmo/checkpoint.py:1474-1482](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1474-L1482)。流程：

  1. 读 `metadata.yaml` 拿 world size，用 `resource_path`（必要时经 cached_path 下载）收集 `model/rank0.pt` … `model/rank{W-1}.pt` 的路径，见 [olmo/checkpoint.py:1755-1759](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1755-L1759)——因此 local 类型**支持远端输入目录**；
  2. 逐 rank 加载，遍历其中的 flat param 分片：第一次遇到某个参数全名时分配完整形状的大张量并**填满 NaN**，然后把该 rank 的分片数据 `copy_into` 对应区间，见 [olmo/checkpoint.py:1767-1786](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1767-L1786)。分片的写入逻辑浓缩在 `_FlatParamShard.copy_into`（一维视图上的切片拷贝，见 [olmo/checkpoint.py:1461-1471](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1461-L1471)）；
  3. **NaN 哨兵校验**：如果合并后有参数仍是 NaN，说明有区间没被任何分片覆盖——直接抛 `ValueError`，见 [olmo/checkpoint.py:1788-1791](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1788-L1791)。这是比 legacy 更强的完整性保证；
  4. 优化器状态同理拼装：`param_groups` 各 rank 应相同（不一致即断言失败）；`step`、`grad_norm_exp_avg` 这类**标量状态**各 rank 相同，直接取用；动量等张量状态按分片物化，见 [olmo/checkpoint.py:1830-1859](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1830-L1859)。最后把参数名里的 `_fsdp_wrapped_module.` 前缀清理干净，见 [olmo/checkpoint.py:1861-1863](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1861-L1863)。

  顺带一提：local 格式合并出的模型键是**干净的 FQN**（`transformer.wte.weight`），因为遍历分片时就剥掉了 FSDP 前缀，见 [olmo/checkpoint.py:1689-1693](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1689-L1693)。

- **olmo_core：委托外部库。** 官方 OLMo2 配置使用的类型，合并逻辑委托给 `ai2-olmo-core` 库的 `unshard_model_state` / `unshard_optim_state`，本仓库只做转发，见 [olmo/checkpoint.py:1993-2014](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L1993-L2014)。

#### 4.1.4 代码实践

**实践目标**：把 u6-l2 实践中保存出的分片 checkpoint 合并成完整目录，并逐张量验证合并结果与原始模型一致。

**操作步骤**：

1. 确认手头有 u6-l2 的产物：一个含 `config.yaml` 与分片文件（`rank*.pt` 或 `model/rank*.pt` 等）的目录。没有且无 GPU 的读者请先完成 u6-l2 的实践，或采用本节末尾的「纯 CPU 替代路径」。
2. 默认方式合并（产出 `model.pt`、`optim.pt`、`train.pt`、`config.yaml`）：

   ```bash
   python scripts/unshard.py <分片checkpoint目录> /tmp/step100-unsharded
   ```

3. safetensors 方式、且只取模型权重再合并一次：

   ```bash
   python scripts/unshard.py <分片checkpoint目录> /tmp/step100-st --safe-tensors --model-only
   ```

   注意参数名是 `--safe-tensors`（连字符）。
4. 写一个验证脚本（示例代码）：

   ```python
   # verify_unshard.py（示例代码）
   import torch
   from olmo.config import TrainConfig
   from olmo.model import OLMo
   from olmo.safetensors_util import safetensors_file_to_state_dict

   # 从输出目录的 config.yaml 恢复模型结构
   model_config = TrainConfig.load("/tmp/step100-st/config.yaml", key="model", validate_paths=False)
   model_config.init_device = "cpu"
   model = OLMo(model_config)

   # 读回合并出的完整权重
   state_dict = safetensors_file_to_state_dict("/tmp/step100-st/model.safetensors")
   # torch_legacy 的产物键名可能带 "_fsdp_wrapped_module." 前缀（取决于 torch 版本），先清洗
   state_dict = {k.replace("_fsdp_wrapped_module.", ""): v for k, v in state_dict.items()}

   result = model.load_state_dict(state_dict, strict=False)
   assert not result.unexpected_keys, result.unexpected_keys
   print("missing:", result.missing_keys)  # 理想为空；非空说明结构对不上
   ```

   若你还持有保存时的原始模型（例如 u6-l2 实践脚本里的对象），可仿照官方测试的模式做逐张量对比：`FullCheckpointer` 存一份完整非分片检查点，再与 unshard 结果比较——这正是 `tests/checkpoint_test.py` 的做法（见 [tests/checkpoint_test.py:67-81](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/tests/checkpoint_test.py#L67-L81)，注意该测试标记了 `gpu`）。

**需要观察的现象**：

- 两次输出目录的文件清单差异：默认版有 `optim.pt`/`train.pt`，`--model-only --safe-tensors` 版只有 `model.safetensors` + `config.yaml`；
- 合并过程中日志逐条打印 `Loading shards from rank N...` / `Materializing full parameter ...`（local 类型尤其明显）；
- `--type` 不传时脚本如何从 config.yaml 推断类型。

**预期结果**：`load_state_dict` 的 `missing_keys` 与 `unexpected_keys` 均为空，即合并出的权重与训练时的模型逐张量一致。上述 bash 步骤依赖 u6-l2 的 GPU 产物，本讲编写环境未实际运行，**待本地验证**。

**纯 CPU 替代路径**（无分片 checkpoint 时的源码阅读型实践）：对照 4.1.3 的三种实现，画一张「文件布局 → 合并算法 → 内存峰值」对照表（`rank*.pt` + ShardedTensor 递归拼装 vs `model/rank*.pt` + flat param 物化 vs dist_cp 委托 olmo-core）；再用 `--help` 逐个确认四个命令行参数的存在与语义。

#### 4.1.5 小练习与答案

**练习 1**：为什么 `unshard.py` 能在单进程、无 GPU 环境下工作，而恢复检查点续训（u6-l3）却需要启动与保存时一致的分布式环境？

**参考答案**：unshard 只需要**读分片、拼张量、写文件**，全程没有集合通信（all-gather/reduce 都是手工用内存拷贝模拟的）；而续训恢复是把权重装回 FSDP 包装的模型继续训练，FSDP 的分片布局、优化器状态对位都依赖 world size 与进程组，所以必须回到分布式环境。两者的区别是「把分片变完整」vs「把完整语义在分片间重建」。

**练习 2**：对 `torch_new` 类型的 checkpoint 执行 `python scripts/unshard.py <dir> <out>` 会发生什么？正确做法是什么？

**参考答案**：`TorchNewStyleShardedCheckpointer` 没有实现 `unshard_checkpoint`，会命中基类方法抛出的 `NotImplementedError`。正确做法是用 `load_model_state(checkpoint_dir, model)`（[olmo/checkpoint.py:320-331](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L320-L331)）：先按 config 构造裸 `OLMo`，再让 dist_cp 以 `no_dist=True` 单进程加载。torch_new 是唯一支持 resharding（跨 world size 恢复）的仓库内格式，但它的离线合并走的是这条独立通道。

**练习 3**：local 实现里先把新分配的完整参数**填满 NaN** 再拷贝分片，最后再查一次 NaN。如果去掉这两步，什么 bug 会变成静默错误？

**参考答案**：某些参数区间可能从未被任何 rank 的分片覆盖（例如保存与合并的 world size 元数据不一致、flat param 分片路由错误）。填 NaN 再校验相当于给「每个字节都被真实数据写过」上了保险——有洞就抛 `ValueError`。去掉后，未覆盖区间会保留 `torch.empty` 的随机垃圾值，模型看起来能加载，输出却是错的，极难排查。

### 4.2 safetensors：给 state dict 换一个更快的容器

#### 4.2.1 概念说明

合并出完整权重后，下一个问题是**用什么格式存/读它**。`torch.save`（pickle）的三个痛点在 2.2 节已经讲过：慢、整读、多进程重复 IO。HuggingFace 的 safetensors 用内存映射解决了后两个，但它有一个硬限制：**只接受 `Dict[str, Tensor]`**——扁平的「字符串键 → 张量」映射。

模型权重恰好满足这个形状，但**优化器状态不满足**：AdamW 的 state dict 是 `{"state": {参数id: {"exp_avg": Tensor, "step": ...}}, "param_groups": [{"lr": 0.0003, ...}]}` 这样的多层嵌套结构，混着张量、整数、浮点数和列表。

OLMo 的选择是不改动任何训练代码，而是在 safetensors 之上加一层**双向适配器**（`olmo/safetensors_util.py`）：写出前把任意嵌套结构「压扁」成 safetensors 认识的形状，读入后原样「还原」。训练代码面对的永远是普通字典；只有这两个函数知道转换的存在。

#### 4.2.2 核心流程

写出方向（`state_dict_to_safetensors_file`）三步：

```text
任意嵌套 state dict
  │ ① flatten_dict：递归展开
  │     · Tensor            → 直接保留
  │     · 嵌套 dict         → 递归，键路径拼接成元组
  │     · 其它对象(int/list) → pickle 成字节 → 包装成 uint8 张量
  │ ② encode_key：STKey 元组 → pickle → base64 → ASCII 字符串
  │ ③ safetensors.torch.save_file 写盘（张量数据区支持 mmap）
  ▼
Dict[str, Tensor]（键是一串 base64 乱码）
```

读入方向（`safetensors_file_to_state_dict`）恰好是逆过程：`load_file`（mmap，惰性读取）→ `decode_key` 还原键 → `unflatten_dict` 重建嵌套结构，把 uint8 张量 `pickle.loads` 回原对象。

配合 `olmo/checkpoint.py` 的回退规则——**要加载 `foo.pt` 时先看有没有 `foo.safetensors`**（见 [olmo/checkpoint.py:306-314](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L306-L314)）——就形成了 docs 所描述的部署方式：把转换好的 `.safetensors` 文件放到 checkpoint 目录里 `.pt` 文件的旁边，加载就会自动走快路径，`docs/Safetensors.md` 对此的完整约定见 [docs/Safetensors.md:44-49](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/docs/Safetensors.md#L44-L49)。

#### 4.2.3 源码精读

**键的编码。** safetensors 的键必须是字符串，而 OLMo 的真实键是「嵌套路径元组 + 是否被 pickle 过」这个二元信息。`STKey` 把它装进一个 frozen dataclass，`encode_key` 用 `pickle.dumps` → `base64.urlsafe_b64encode` → ASCII 字符串三连完成编码，`decode_key` 反向解码，见 [olmo/safetensors_util.py:17-32](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/safetensors_util.py#L17-L32)。用 base64 而不是直接拼接字符串，是为了不管元组里有什么字符都不产生歧义——pickle 负责无损、base64 负责合法字符集。

**压扁与还原。** `flatten_dict` 是适配器的核心，见 [olmo/safetensors_util.py:35-48](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/safetensors_util.py#L35-L48)，三分支处理：

- 张量 → `STKey((键名,), False)` 直接保留；
- 嵌套字典 → 递归压扁后**把键路径前缀拼进元组**（`("state", "0", "exp_avg")` 这种形状）；
- 其它对象 → `pickle.dumps` 成字节、`torch.frombuffer` 包装成 `uint8` 张量，并打上 `value_is_pickled=True` 标记——**「假装成张量」骗过 safetensors 的类型检查**，见 [olmo/safetensors_util.py:44-47](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/safetensors_util.py#L44-L47)。

`unflatten_dict` 按元组路径逐级建回嵌套字典；带 pickle 标记的值先 `pickle.loads(value.numpy().data)` 还原成原对象，见 [olmo/safetensors_util.py:51-67](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/safetensors_util.py#L51-L67)。

**两个入口函数**各自只有三行，全部逻辑在上述编解码里：写出见 [olmo/safetensors_util.py:70-73](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/safetensors_util.py#L70-L73)，读入见 [olmo/safetensors_util.py:76-81](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/safetensors_util.py#L76-L81)。读入的 `map_location` 缺省 `cpu`。

**消费端。** 加载 `.pt` 文件时的优先级回退在 `load_state_dict` 里，见 [olmo/checkpoint.py:288-317](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L288-L317)：文件名以 `.pt` 结尾时，先尝试 `fname[:-2] + "safetensors"`（即 `model.pt` → `model.safetensors`，`[:-2]` 去掉 `pt` 留下 `model.`），命中就走 `safetensors_file_to_state_dict`，`FileNotFoundError` 才回退 `torch.load`。`resource_path` 兼容远端目录与本地缓存，所以这条快路径对远端 checkpoint 同样有效。

**单文件转换工具。** [scripts/convert_pt_to_safetensors.py:9-11](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/convert_pt_to_safetensors.py#L9-L11) 就是「慢速读 + 适配层写」的两行组合，适合给存量的 `.pt` 补一份 safetensors。注意 docs 的提醒：转换必须把原文件整个读进内存，**很吃内存**，见 [docs/Safetensors.md:9-11](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/docs/Safetensors.md#L9-L11)。

#### 4.2.4 代码实践

**实践目标**：在纯 CPU 上完整走一遍 safetensors 适配层的「压扁 → 编码 → 落盘 → 读回 → 还原」闭环，亲眼看到文件里的键确实不是人类可读的参数名。

**操作步骤**：

1. 运行下面的脚本（示例代码，依赖 `olmo` 与 `safetensors`，均可 CPU 运行）：

   ```python
   # st_roundtrip.py（示例代码）
   import torch
   import safetensors.torch
   from olmo.config import ModelConfig
   from olmo.model import OLMo
   from olmo.safetensors_util import state_dict_to_safetensors_file, safetensors_file_to_state_dict

   # 1) 用 mini 配置构建一个小模型，取其 state dict
   cfg = ModelConfig(
       d_model=64, n_heads=4, n_layers=2,
       vocab_size=256, embedding_size=256, init_device="cpu",
   )
   model = OLMo(cfg)
   orig = model.state_dict()

   # 2) 写出 / 读回
   state_dict_to_safetensors_file(orig, "/tmp/model.safetensors")
   restored = safetensors_file_to_state_dict("/tmp/model.safetensors")

   # 3) 逐张量验证 round-trip 无损
   assert set(orig.keys()) == set(restored.keys())
   for k in orig:
       torch.testing.assert_close(orig[k], restored[k])
   print(f"model round-trip OK: {len(orig)} tensors")

   # 4) 嵌套结构 + 非张量值（模拟优化器状态）
   demo = {
       "state": {"exp_avg": torch.ones(4), "exp_avg_sq": torch.zeros(4)},
       "step": 123,                    # 非张量 → pickle 成 uint8 张量
       "param_groups": [{"lr": 3e-4}],  # 嵌套列表 → 同样走 pickle
   }
   state_dict_to_safetensors_file(demo, "/tmp/demo.safetensors")
   back = safetensors_file_to_state_dict("/tmp/demo.safetensors")
   assert back["step"] == 123 and back["param_groups"] == [{"lr": 3e-4}]
   torch.testing.assert_close(back["state"]["exp_avg"], demo["state"]["exp_avg"])
   print("nested round-trip OK")
   ```

2. 再运行一个观察脚本（示例代码）：

   ```python
   # st_peek.py（示例代码）
   import safetensors.torch
   raw = safetensors.torch.load_file("/tmp/demo.safetensors")
   for k, v in raw.items():
       print(repr(k), v.dtype, tuple(v.shape))
   ```

**需要观察的现象**：

- `st_peek.py` 打出的键是一串以 `gA` 开头的 base64 乱码（pickle 协议头 `\x80` 系字节经 base64 编码的特征），`step` 对应的值是 `uint8` 张量——非张量被 pickle 成字节串再伪装成张量的直接证据；
- `/tmp/model.safetensors` 的大小与参数量吻合（约 \(P \times 4\) 字节级别）。

**预期结果**：两个 round-trip 断言全部通过，`nested round-trip OK` 与 `model round-trip OK: N tensors` 先后打印（N 为该 mini 模型的参数张量个数，含 weight tying 下 `ff_out` 不存在等 u3-l1 讲过的细节）。本实践只依赖 CPU 与已安装依赖，逻辑上无不确定因素；具体打印值**待本地验证**。

#### 4.2.5 小练习与答案

**练习 1**：为什么不直接改造优化器，让它的 state dict 天生就是 `Dict[str, Tensor]`，从而省掉整个适配层？

**参考答案**：优化器状态的结构由 PyTorch 的 `Optimizer.state_dict()` 约定（嵌套的 `state`/`param_groups`），训练代码、检查点恢复、fix_optim_state_dict（u5-l2）都围绕这个形状工作；强行改造意味着侵入 PyTorch 生态的公共契约，得不偿失。适配层把「不标准形状」的代价收敛到两个函数里，是典型的**在边界上做转换**而不是在核心里做改造。

**练习 2**：`encode_key` 用了 `pickle` + `base64` 两层。如果只用 pickle 的结果直接当键（不 base64），会出什么问题？

**参考答案**：pickle 字节串里包含 `\n`、`\x00` 等任意字节和不可打印字符，而 safetensors 的键（以及文件头部的 JSON 元数据）要求合法字符串，直接塞入会产生非法文件或键冲突/歧义。base64 把任意字节映射到 URL/ASCII 安全字符集，`urlsafe_b64encode` 保证了这一点。

**练习 3**：把 `model.safetensors` 拷贝到一个非分片 checkpoint 目录里（与 `model.pt` 并排放），重启训练从该目录恢复时会发生什么？这个行为有什么工程价值？

**参考答案**：`load_state_dict` 会优先发现 `model.safetensors` 并走内存映射快路径，找不到才 `torch.load`（[olmo/checkpoint.py:306-314](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/checkpoint.py#L306-L314)）。价值：**不需要改训练代码或配置**，就能让多进程共载场景（8 卡加载同一份模型）把重复 IO 折叠成操作系统共享页缓存，正是 `docs/Safetensors.md` 记录的部署手法（[docs/Safetensors.md:44-49](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/docs/Safetensors.md#L44-L49)）。

### 4.3 远端存储抽象：一套 API 吃下本地、S3、GCS 与 HTTP

#### 4.3.1 概念说明

OLMo 是「云原生」到骨子里的项目：预训练数据（`MemMapDataset` 的 `.npy`）、checkpoint 目录、tokenizer 资产，配置里写的都是 `s3://` 或 `gs://` 开头的远端路径。支撑这一切的是 `olmo/util.py` 里的一组统一函数：

| 函数 | 语义 | 典型调用方 |
|---|---|---|
| `is_url(path)` | 判断路径是不是 `xxx://` 形态 | 所有远端函数的入口闸门 |
| `file_size(path)` | 取本地/远端文件字节数 | MemMapDataset 构造期、检查点完整性校验 |
| `get_bytes_range(path, start, n)` | 按字节区间读取 | **MemMapDataset 的实际读数据通道**（u2-l2） |
| `upload(src, target)` | 上传单个文件到 GCS/S3 系 | 检查点写远端（`upload_to` 参数） |
| `resource_path(folder, fname, local_cache)` | 在目录里定位一个文件（必要时经 cached_path 下载） | `load_state_dict`、unshard 的分片收集 |
| `find_latest_checkpoint(dir)` | 找「最新 step」的检查点目录 | `path.last_checkpoint` resolver、`try_load_latest_save` |

设计模式非常朴素：**每个函数内部都是一张「scheme → 私有实现」的分发表**。上层代码（数据集、Trainer、脚本）完全不感知后端差异——这就是为什么 u2-l2 能宣称「本地与远端路径同一套代码」。

#### 4.3.2 核心流程

以 `find_latest_checkpoint` 为例，完整决策流是：

```text
find_latest_checkpoint(dir)
  │
  ├─ is_url(dir) 为假 → 本地分支
  │    Path(dir).glob("step*") 逐个解析目录名
  │    "step1024" → 1024；"step1024-unsharded" → 1024
  │    取 step 号最大者；同号时「分片」优先于「-unsharded」
  │
  └─ is_url(dir) 为真 → urlparse 拆 scheme
       ├─ gs://  → _gcs_find_latest_checkpoint（列 blob，按 config.yaml 过滤）
       ├─ s3:// r2:// weka:// → _s3_find_latest_checkpoint（list_objects，head config.yaml 验完整性）
       ├─ file:// → 去掉前缀后递归回本地分支
       └─ 其它   → NotImplementedError
```

三条远端分支共享同一个**判定口径**：目录名能解析出 step 号，且目录内存在非空的 `config.yaml`——因为保存流程把 config.yaml **最后写**（u6-l2 讲过的「封印」约定），它的存在即代表上传完整。

#### 4.3.3 源码精读

**入口闸门 `is_url`。** 一行正则 `[a-z0-9]+://.*`，见 [olmo/util.py:298-299](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L298-L299)。它把「远端」与「本地」的边界定义得非常宽：任何 `scheme://` 形态都算 URL。

**`find_latest_checkpoint` 的本地分支。** 见 [olmo/util.py:393-419](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L393-L419)：`glob("step*")` 后把目录名剥掉 `step` 与 `-unsharded` 前后缀取整数；`step > latest_step` 更新，同号且**不是** `-unsharded` 也更新——这保证了同一步的分片版总是压过非分片版，见 [olmo/util.py:409-418](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L409-L418)。注意一个与远端分支的差异：**本地分支不校验 config.yaml 是否存在**，远端分支校验。

**GCS 分支。** 见 [olmo/util.py:476-517](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L476-L517)：用 `list_blobs(prefix=..., match_glob="**/config.yaml")` 只列出带 config 的候选，跳过空 config（防止半成品目录，见 [olmo/util.py:485-489](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L485-L489)），排除子目录、剥 `step` 前缀与 `-unsharded` 后缀后比大小，优先分片。GCS API 的一个特色是每次调用都要显式带重试策略——代码为此专门包了一个指数退避的 `_gcs_retry`，见 [olmo/util.py:422-431](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L422-L431)。

**S3 系分支与三种 scheme。** OLMo 把 `s3`、`r2`（Cloudflare R2）、`weka` 三种 S3 兼容后端统一走 boto3，仅用环境变量区分 profile 与 endpoint：`S3_PROFILE`、`R2_PROFILE`/`R2_ENDPOINT_URL`、`WEKA_PROFILE`/`WEKA_ENDPOINT_URL`，见 [olmo/util.py:520-541](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L520-L541) 与 [olmo/util.py:544-564](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L544-L564)；客户端本身用 `@cache` 单例化并内置 10 次重试配置，见 [olmo/util.py:567-575](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L567-L575)。`_s3_find_latest_checkpoint` 见 [olmo/util.py:668-694](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L668-L694)：`list_objects` + `Delimiter="/"` 列出一级「子目录」，对每个候选 `head_object` 检查 `config.yaml` 是否存在——不存在（上传中断）就跳过，见 [olmo/util.py:684-689](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L684-L689)。

**字节区间读取。** `get_bytes_range` 是 MemMapDataset 的真实读数据通道（u2-l2 的 `get_bytes_range` 按需读字节区间）。分发表见 [olmo/util.py:368-390](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L368-L390)：GCS 用 `download_as_bytes(start, end)`，S3 系用 `get_object(Range=...)`，HTTP 用 `requests` 带 `Range` 头，本地直接 `f.seek + f.read`。HTTP 分支自带 5 次重试 + 长度校验 + 指数退避，见 [olmo/util.py:704-727](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L704-L727)；S3 分支的重试与异常包装则把底层错误统一转成 `FileNotFoundError` / `OLMoNetworkError`，见 [olmo/util.py:629-665](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L629-L665)——统一异常语义让上层不必按后端写 try/except。

**上传与文件大小。** `upload` 只实现了 `gs` 与 `s3`/`r2`/`weka` 两族，其它 scheme 直接 `NotImplementedError`，见 [olmo/util.py:353-365](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L353-L365)；`file_size` 的分发表见 [olmo/util.py:331-350](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L331-L350)。`resource_path` 先查 `local_cache`（远端目录的本地缓存），未命中再走 cached_path 下载，见 [olmo/util.py:319-328](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L319-L328)——u6-l3 的 `try_load_latest_save` 与本讲 local 类型的 unshard 都靠它支持远端输入。

**两个接线点**（帮读者把 util 与已学内容连起来）：配置系统的 `path.last_checkpoint` resolver 底层就是 `find_latest_checkpoint`，见 [olmo/config.py:92-103](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/config.py#L92-L103)（u1-l4）；训练入口的自动续训先查本地 `save_folder` 再查远端 `remote_save_folder`，用的也是它，见 [scripts/train.py:266-272](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/train.py#L266-L272)（u6-l3）。

#### 4.3.4 代码实践

**实践目标**：不依赖任何云服务，在本地验证 `find_latest_checkpoint` 的判定规则（step 号大小、分片优先、本地不校验 config）与 `is_url` 的边界。

**操作步骤**：

1. 造一个模仿真实 run 目录的假目录树，然后调用（示例代码）：

   ```python
   # fake_run_dirs.py（示例代码）
   from pathlib import Path
   from olmo.util import find_latest_checkpoint, is_url

   root = Path("/tmp/fake-run")
   (root / "step100").mkdir(parents=True, exist_ok=True)
   (root / "step100-unsharded").mkdir(parents=True, exist_ok=True)
   (root / "step300").mkdir(parents=True, exist_ok=True)   # 故意不放 config.yaml
   (root / "garbage").mkdir(parents=True, exist_ok=True)

   print("latest:", find_latest_checkpoint(root))          # 预期 step300
   (root / "step300").rmdir()                               # 移掉最新的
   print("latest:", find_latest_checkpoint(root))          # 预期 step100（同号时压过 -unsharded）

   print(is_url("s3://bucket/run/step100"))   # True
   print(is_url("gs://bucket/run/step100"))   # True
   print(is_url("/tmp/fake-run"))             # False
   ```

2. 把 4.1 实践里的 unshard 输入目录换成 `find_latest_checkpoint` 的返回值，串成「自动挑最新检查点 → 合并」的两行命令。

**需要观察的现象**：

- 第一次打印选中 `step300`——**即使它没有 config.yaml**（本地分支不校验，这是与 S3/GCS 分支的关键差异）；
- `garbage` 目录永远不被选中（名字解析不出 step 号）；
- 第二次打印选中 `step100` 而非 `step100-unsharded`（同号分片优先）。

**预期结果**：三行 `latest:`/`is_url` 输出依次为 `/tmp/fake-run/step300`、`/tmp/fake-run/step100`、`True/True/False`。该实践只依赖本地文件系统与已安装的 `olmo` 包，可确定性推演；具体输出**待本地验证**。

#### 4.3.5 小练习与答案

**练习 1**：为什么远端分支（S3/GCS）要坚持「目录里必须有非空 config.yaml 才算有效检查点」，而本地分支不做这个检查？

**参考答案**：因为**远端上传可能中途失败**——文件是逐个上传的，上传进行到一半进程挂掉，就会留下一个半成品「目录」。保存流程把 config.yaml 最后写（u6-l2 中 local/legacy 实现的注释明说了这一点），所以「config.yaml 存在且非空」是上传完成的可靠封印。本地写盘走的是 u6-l1 的**原子目录替换**（`-tmp` 目录最后一次性 rename），要么完整要么根本不存在，天然没有半成品问题，自然不需要这个检查。

**练习 2**：`get_bytes_range` 对 HTTP 分支做了「返回长度必须精确等于 `num_bytes`，否则重试」的校验（[olmo/util.py:704-727](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L704-L727)）。如果去掉这个校验，MemMapDataset 会出什么问题？

**参考答案**：MemMapDataset 按固定 `chunk_size` 把 token 流切成训练实例，一次区间读取的长度错了，要么凑不满一个实例、要么把错位的数据当 token id 解析——而且这类错误不报异常，只会表现为 loss 异常，极难归因。长度校验把「静默数据损坏」变成即时错误，这与 4.1 练习 3 的 NaN 哨兵是同一种防御哲学：**宁可 fail loudly，不要悄悄出错**。

**练习 3**：`r2://` 和 `weka://` 并不是 Python 标准库认识的协议，`urlparse` 为什么还能正确拆出 scheme，OLMo 又是怎么把它们路由到正确客户端的？

**参考答案**：`urlparse` 按 `://` 的通用语法拆分，`scheme` 就是 `://` 之前的任意 `[a-z0-9+.-]+` 字符串，不要求是「已知协议」。OLMo 在分发表里把 `s3`、`r2`、`weka` 一起归到 S3 兼容族，仅通过环境变量注入各自的 AWS profile 与 endpoint URL（[olmo/util.py:520-575](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/util.py#L520-L575)）——因为 R2、Weka 都实现了 S3 API，boto3 只要换个 endpoint 就能通吃。

## 5. 综合实践

**任务：搭一条「最新检查点 → 合并 → 加载验证」的三步迷你发布流水线。**

训练在云端跑，你本地的同事想要其中一份能直接用的权重。请把本讲三个模块串起来完成：

1. **选点**：写一行 Python，对一个包含多个 `step*` 目录的 run 根目录（本地或 `s3://`/`gs://`，本地可用 4.3.4 的假目录树充任）调用 `find_latest_checkpoint`，拿到最新检查点路径；再用 `is_url` 判断它是否需要先下载（torch_legacy 需要本地目录，local 类型可直接交给脚本）。
2. **合并**：执行 `python scripts/unshard.py <上一步的路径> <stepN-unsharded> --safe-tensors --model-only`，产出一个只含 `model.safetensors` + `config.yaml` 的发布目录。
3. **验证**：用 4.1.4 的 `verify_unshard.py` 从 `config.yaml` 恢复 `ModelConfig`、构建裸 `OLMo`、加载 `model.safetensors`，确认 `load_state_dict` 无缺失/多余键；再随机生成一批 token id（`torch.randint(0, vocab_size, (2, 16))`）跑一次 `forward`，打印 logits 形状是否为 `(2, 16, embedding_size)`（为什么是 embedding_size 而不是 vocab_size？回看 u3-l1 的 weight tying 与嵌入行数填充设计）。

**纯 CPU 无分片 checkpoint 的替代版本**：跳过步骤 1-2，改用 `scripts/convert_pt_to_safetensors.py`——先用 4.2.4 的 mini 模型 `torch.save` 出一份 `model.pt`，再用该脚本转成 `model.safetensors`，然后执行步骤 3 的加载与 forward 验证。这条路径完整覆盖「写盘格式 → safetensors 适配 → 按 config 重建模型 → 权重回装」的全部知识点，只少了分片合并一环。

完成后的自查清单：

- [ ] 能说出 `--safe-tensors` 与默认输出在**文件清单**上的差异；
- [ ] 能说出 torch_legacy 与 local 两种合并算法的关键差异（ShardedTensor 递归拼装 + 2 倍内存 vs flat param 物化 + NaN 哨兵校验）；
- [ ] 能解释为什么 `load_state_dict` 遇到 `.pt` 会先找同名 `.safetensors`；
- [ ] 能说出 `find_latest_checkpoint` 在「同 step 分片 vs 非分片」时的取舍规则，以及远端分支为什么要验 config.yaml。

## 6. 本讲小结

- `scripts/unshard.py` 是一条「load config → 选 checkpointer → `unshard_checkpoint` → 写 model/optim/train → 拷 config」的五步流水线：**单进程、CPU、无分布式环境**即可把分片 checkpoint 还原为完整权重目录（`model.*` + `optim.*` + `train.pt` + `config.yaml`），与 `FullCheckpointer` 的非分片产物同构。
- 合并算法随格式而异：torch_legacy 递归拼装 `ShardedTensor`（峰值内存约 \(2 \times S_{\text{model}}\)，且只支持本地输入）；local 逐 rank 物化 flat param 分片并用 **NaN 哨兵**校验完整性、支持远端输入、键名干净；olmo_core 委托外部库；**torch_new 不支持 unshard**，需改走 `load_model_state` 的 dist_cp 单进程通道。
- safetensors 解决 pickle 的慢与重复 IO（内存映射 + 多进程共享），但只接受 `Dict[str, Tensor]`；`olmo/safetensors_util.py` 用「flatten（嵌套路径进元组、非张量 pickle 成 uint8）→ encode（pickle + base64）→ save / 逆过程」的双向适配层抹平差距，配合 `load_state_dict` 的「`.pt` 先找 `.safetensors`」回退规则，**训练代码零改动**即可受益。
- `olmo/util.py` 用「`is_url` 闸门 + scheme 分发表」把本地、`s3`/`r2`/`weka`（boto3 + 环境变量区分 profile/endpoint）、`gs`（google-cloud-storage + 显式重试策略）、`http(s)`（Range 请求）统一进 `file_size`/`get_bytes_range`/`upload`/`find_latest_checkpoint` 五个 API；异常统一成 `FileNotFoundError`/`OLMoNetworkError`，上层无感知后端差异。
- `find_latest_checkpoint` 的判定口径：解析 `stepN[-unsharded]` 取最大 step，**同号分片优先**；远端分支额外要求目录含非空 `config.yaml`（上传完成的封印），因为远端可能留下半成品目录，而本地的原子目录替换（u6-l1）天然杜绝半成品。

## 7. 下一步学习建议

- **权重格式转换（u7-l4）**：本讲产出的完整权重目录正是 `hf_olmo/convert_olmo_to_hf.py` 与 `scripts/convert_olmo2_to_hf.py` 的标准输入——「unshard → 转 HF」是发布模型的固定两连招，学完下一单元回来看本讲的步骤 2 会更有体会。
- **推理侧 safetensors**：阅读 `hf_olmo/modeling_olmo.py` 时留意 HuggingFace 生态本身也用 safetensors 存权重（`model.safetensors` 是 HF hub 的标准文件名），理解为什么同一格式在训练侧（本讲）与推理侧（u7-l3）都被选中。
- **延伸阅读**：`docs/Safetensors.md` 全文（本讲已覆盖大部分，值得通读一遍原文）；`scripts/s3_unshard_to_hf.py` 是把本讲的 unshard 与 u7-l4 的转换一步串起来的官方脚本，可以作为「读代码练手」材料，验证你能否独立说出它的每一行在做什么。
