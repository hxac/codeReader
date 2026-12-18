# u10-l5 Checkpoint 转换：OLMo-core ↔ Hugging Face ↔ MaxText

## 1. 本讲目标

学完本讲，你应该能够：

1. 说出一次「权重转换」到底转换了什么：**键名**、**张量内存布局**、**dtype** 三类差异，以及它们分别由哪层代码负责。
2. 掌握 OLMo-core 的通用转换引擎 `StateConverter` / `StateMappingTemplate`：模板 + 占位符的声明式映射，以及 `cat → unflatten → permute → flatten → chunk` 的五步张量重排管线。
3. 走通 HF 双向转换链路：`examples/huggingface/` 的两个 CLI 脚本、`olmo_core.nn.hf` 的映射表与库函数，理解「骨架加载法」和前向 logits 验证。
4. 理解 MaxText 转换的特殊性：JAX 生态的 `[in, out]` kernel 布局、逐层映射构建器、`scan_layers` 布局与比特级往返校验。
5. 说清 `save_hf_model` 的 dtype 策略：调用方请求 BF16 导出时，KDA 衰减参数 `A_log` / `dt_bias` 仍保持 FP32（#967），以及这条规则在 #936 之后如何被抽成 `fp32_decay_parameters()` 供训练路径与多模态导出复用。

## 2. 前置知识

**状态字典（state dict）**。PyTorch 模型的权重本质是一个 `{参数名: 张量}` 的字典，`model.state_dict()` 可取出、`model.load_state_dict()` 可装回。转换 checkpoint 就是把这个字典从「OLMo-core 的命名和布局」改写成「另一个框架的命名和布局」。

**OLMo-core checkpoint 的磁盘形态**（承接 u6-l4）。一个训练 step 目录长这样：

```text
step1000/
├── config.json          # 实验 config（含 model / dataset.tokenizer 等节）
├── model_and_optim/     # PyTorch DCP 写出的模型 + 优化器状态分片
└── rank0/ ...           # trainer 状态
```

本讲只关心**模型权重**这一块。要记住：优化器状态在转换中是**单向丢失**的——HF / MaxText 格式没有它的对应物，转出去的 checkpoint 只能用来推理或重新初始化优化器微调，**不能续训**（脚本 docstring 明确警告了这一点）。

**为什么要转换？** OLMo-core 处在「生产侧」（u1-l1 的生态图）：训练产物要发布给社区就转成 Hugging Face 格式（`transformers` / vLLM 都能直接加载）；要在 JAX/TPU 生态（MaxText）里做跨框架实验就转成 MaxText checkpoint；反过来，把 HF Hub 上的模型（甚至别家训练的 Llama 系模型）拿回 OLMo-core 微调，也要走反向转换。

**三类差异，三层代码**：

| 差异 | 例子 | 负责的代码层 |
|---|---|---|
| 键名 | `blocks.3.attention.w_q.weight` ↔ `model.layers.3.self_attn.q_proj.weight` | 映射表（声明式） |
| 内存布局 | PyTorch Linear `[out, in]` ↔ MaxText kernel `[in, out]`；MoE 专家折叠方式 | `StateMappingTemplate` 的变换字段 |
| dtype | 训练 FP32/BF16 → 发布 BF16，个别参数例外 | `save_hf_model` 的 dtype 策略（4.4 节） |

**两个阅读本讲需要的术语**：
- **meta 设备**：PyTorch 的「占位」设备，在 meta 上构建的模型有完整的参数结构与形状、但不分配真实内存，`to_empty()` 之后才落到实体设备。转换代码大量用它来「零内存拿到键骨架」。
- **DTensor**：分布式的张量抽象（u7 系列讲过）。checkpoint 里的参数可能是分片的 `DTensor`，转换前要先 `get_full_tensor()` 归约成普通张量。

## 3. 本讲源码地图

| 文件 | 作用 |
|---|---|
| [src/olmo_core/nn/conversion/state_mapping.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/conversion/state_mapping.py) | 转换引擎的数据结构：`TemplatePlaceholder`、`StateType`、`StateMappingTemplate`（模板）、`StateMapping`（填充后的映射） |
| [src/olmo_core/nn/conversion/state_converter.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/conversion/state_converter.py) | 转换引擎的执行器：枚举占位符组合、过滤相关映射、执行五步重排 |
| [src/olmo_core/nn/hf/convert.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/convert.py) | HF 方向的全部映射表 + `convert_state_to_hf` / `convert_state_from_hf` 入口（含 olmo3moe、Gemma/Qwen3.5 特例） |
| [src/olmo_core/nn/hf/checkpoint.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/checkpoint.py) | `load_hf_model`（HF→OLMo-core 填充）与 `save_hf_model`（OLMo-core→HF 落盘，**dtype 策略所在地**） |
| [src/olmo_core/nn/hf/convert_checkpoint.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/convert_checkpoint.py) | 库函数 `convert_checkpoint_to_hf`：串起 config 重建、DCP 加载、MoE 特判、落盘与验证 |
| [src/examples/huggingface/convert_checkpoint_to_hf.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/examples/huggingface/convert_checkpoint_to_hf.py) | OLMo-core → HF 的 CLI 薄壳 |
| [src/examples/huggingface/convert_checkpoint_from_hf.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/examples/huggingface/convert_checkpoint_from_hf.py) | HF → OLMo-core 的 CLI（含骨架加载、dropless MoE 修正、验证） |
| [src/olmo_core/nn/maxtext/__init__.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/maxtext/__init__.py) | MaxText 转换的门面（config / convert / convert_checkpoint 三个子模块） |
| [src/olmo_core/nn/maxtext/convert.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/maxtext/convert.py) | OLMo-core ↔ MaxText 的逐层映射构建器与 `_convert`（比特级往返校验） |
| [src/olmo_core/nn/maxtext/convert_checkpoint.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/maxtext/convert_checkpoint.py) | MaxText checkpoint 级转换（含 `scan_layers` 布局与伴生 config） |
| [src/olmo_core/nn/attention/kda.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/attention/kda.py) | `KimiDeltaAttention`：`A_log` / `dt_bias` 参数的定义处（模型侧本来就是 FP32） |
| [src/olmo_core/nn/ddp/model.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/ddp/model.py) | `fp32_decay_parameters()`：#936 抽出的 FP32 例外共享 helper |
| [src/scripts/export_multimodal_olmoddp.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/export_multimodal_olmoddp.py) | 多模态 OLMoDDP 导出脚本，复用 `fp32_decay_parameters()`（u11-l4 会展开） |
| [src/test/nn/conversion/state_converter_test.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/conversion/state_converter_test.py) / [src/test/nn/hf/checkpoint_test.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/hf/checkpoint_test.py) / [src/test/nn/maxtext/convert_test.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/maxtext/convert_test.py) | 本讲的 CPU 可跑测试 |
| [src/test/nn/hf/olmo3moe_export_test.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/hf/olmo3moe_export_test.py) | KDA FP32 导出的回归测试 |

## 4. 核心概念与源码讲解

### 4.1 转换引擎：StateMappingTemplate 与 StateConverter

#### 4.1.1 概念说明

两个框架给同一个权重起的名字几乎从不一样。最朴素的写法是写两份 `if key == "...": new_key = "..."` 的过程式代码，但 OLMo-core 选择了**声明式**路线：把「一类权重怎么映射」写成一条**模板**，把「执行映射」交给一个通用引擎。

这么做解决三个问题：

1. **规模**。一个 32 层 × 64 专家的 MoE 模型有几千个权重键，但只有十几种「映射模式」。模板里写 `blocks.[layer].attention.w_q.weight`，`[layer]` 是**占位符**，一条模板覆盖全部 32 层。
2. **形状变换**。有些映射不是改名，还要重排张量（合并 MoE 专家、转置 kernel）。模板把这些变换声明成字段，引擎统一执行。
3. **双向一致**。同一个模板机制同时服务「转出去」和「转回来」两个方向，两边用各自的映射表，但引擎只有一个，行为可测试（`src/test/nn/conversion/` 下两个测试文件专门锁它）。

#### 4.1.2 核心流程

一次 `StateConverter.convert(state_dict, placeholder_bounds)` 的执行过程：

1. **枚举占位符组合**。对每个占位符（如 `LAYER` 上界 32、`EXPERT` 上界 8），枚举它的所有取值**外加 `None`**，做笛卡尔积。`None` 表示「这条模板不用该占位符」。
2. **填充模板**。把每条 `StateMappingTemplate` 在每个占位符组合下实例化为 `StateMapping`（具体键名 + 具体变换）。填充规则很严格：模板里出现但组合里没给值的占位符（或反之）都判为无效，该组合直接丢弃。
3. **过滤相关性**。只保留 source 键**全部**存在于当前 state dict 的映射——这样同一张映射表既能服务大模型也能服务小模型，缺谁的键谁就自动不参与。
4. **执行五步重排管线**（对每条映射）：

```text
torch.cat(多个源, dim=source_concat_dim)     # 多源合并（可选）
  → unflatten(dim, shape)                     # 拆维度（可选）
  → permute(dims_permutation)                 # 重排维度（可选）
  → flatten(start_dim, end_dim)               # 合并维度（可选）
  → torch.chunk(目标数, dim=dest_chunk_dim)    # 多目标切分（可选）
```

5. **fail-fast**。所有映射执行完后，若有源键没被任何映射消费，直接抛 `RuntimeError`——宁可失败，绝不静默丢权重。

#### 4.1.3 源码精读

先看占位符与状态类型。[state_mapping.py:L7-L16](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/conversion/state_mapping.py#L7-L16) 定义了 `[layer]` 和 `[expert]` 两个占位符；[state_mapping.py:L19-L34](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/conversion/state_mapping.py#L19-L34) 定义 `StateType`：`weight`（转换权重本体）与 `module`（转换模块名，用于 debug 时逐层比对两个实现的激活，见 4.2.3 的 validate）。同一条模板用 `state_type` 标记自己属于哪类。

模板的核心字段在 [state_mapping.py:L37-L51](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/conversion/state_mapping.py#L37-L51)（源/目标模板键）和 [state_mapping.py:L79-L102](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/conversion/state_mapping.py#L79-L102)（五个变换字段，每个字段的 docstring 就是 4.1.2 管线里的一步）。

最有意思的是 `source_key_per_placeholder` / `dest_key_per_placeholder`（[state_mapping.py:L62-L77](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/conversion/state_mapping.py#L62-L77)）：它声明「这个方向的键要按占位符**展开**」。比如 OLMo-core 侧把 8 个 MoE 专家折叠进一个 fused 张量、HF 侧却是 8 个独立键，那么「OLMo-core → HF」的模板就设 `dest_key_per_placeholder=EXPERT`——引擎把一个源张量 chunk 成 8 份、按 `experts.0` ~ `experts.7` 分发；反方向的模板设 `source_key_per_placeholder=EXPERT`——引擎把 8 个源张量 cat 回一个。

模板实例化在 [state_mapping.py:L180-L232](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/conversion/state_mapping.py#L180-L232) 的 `to_mapping()`：它先检查必需占位符有没有上界（没有就返回 `None`——比如非 MoE 模型没有专家上界，MoE 模板整体作废，这是正常路径而非错误），再调用 `_templates_to_keys()`（[state_mapping.py:L115-L178](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/conversion/state_mapping.py#L115-L178)）把字符串模板填充成具体键元组，其中 [L162-L169](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/conversion/state_mapping.py#L162-L169) 就是「占位符给了值但模板里没有（或反过来）→ 组合无效」的判定。

引擎侧，`StateConverter` 只是一个持有一堆模板的 dataclass（[state_converter.py:L18-L23](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/conversion/state_converter.py#L18-L23)）。枚举与过滤在 [state_converter.py:L33-L74](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/conversion/state_converter.py#L33-L74)：注意 [L42-L52](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/conversion/state_converter.py#L42-L52) 用 `itertools.product` 生成「每个占位符的所有取值 + None」的组合，[L66-L74](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/conversion/state_converter.py#L66-L74) 按「source 键全在 state dict 里」过滤。

执行管线在 [state_converter.py:L94-L146](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/conversion/state_converter.py#L94-L146) 的 `convert()`：

```python
# src/olmo_core/nn/conversion/state_converter.py:L116-L133 —— 五步重排管线
original_state = torch.cat(
    [state_dict[key] for key in original_keys], dim=mapping.source_concat_dim,
)
if mapping.unflatten_dim is not None:
    original_state = original_state.unflatten(*mapping.unflatten_dim)
if mapping.dims_permutation is not None:
    original_state = original_state.permute(*mapping.dims_permutation)
if mapping.flatten_dims is not None:
    original_state = original_state.flatten(*mapping.flatten_dims)
state_chunks = torch.chunk(
    original_state, chunks=len(converted_keys), dim=mapping.dest_chunk_dim
)
```

每个目标键最后 `.contiguous()` 落盘。而 [state_converter.py:L141-L144](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/conversion/state_converter.py#L141-L144) 是 fail-fast 守卫：

```python
if len(unused_original_keys) > 0:
    raise RuntimeError(f"Some state keys were not converted: {sorted(unused_original_keys)}")
```

#### 4.1.4 代码实践

**实践目标**：用 20 行代码亲手驱动一遍转换引擎，确认你理解的「枚举 → 过滤 → 重排」流程与源码一致。

**操作步骤**：

1. 运行引擎自身的单元测试（纯 torch、CPU 秒级完成）：

```bash
pytest -v src/test/nn/conversion/state_converter_test.py
```

2. 在仓库根目录写一个临时脚本（不要放进 `src/`），模拟「OLMo-core 把 3 个专家的 `gate_proj` 合并成一个 fused 权重」——这正是 HF 映射表里 MoE 模板的形状：

```python
# 示例代码：迷你转换实验（CPU）
import torch
from olmo_core.nn.conversion import StateConverter, StateMappingTemplate, TemplatePlaceholder

EXPERT = TemplatePlaceholder.EXPERT

template = StateMappingTemplate(
    "blocks.0.feed_forward_moe.experts.mlp.w1",          # 源：单个 fused 键
    f"model.layers.0.mlp.experts.{EXPERT}.gate_proj.weight",  # 目标：按专家展开
    dest_key_per_placeholder=EXPERT,
    dims_permutation=(1, 0),      # [num_experts*d, h] -> [h, num_experts*d]
    dest_chunk_dim=1,             # 沿 dim=1 切成 3 份
)
converter = StateConverter([template])

# 3 个专家、每个 [d=4, h=2]，fused 成 [3*4, 2]
state = {"blocks.0.feed_forward_moe.experts.mlp.w1": torch.arange(24).float().reshape(12, 2)}
out = converter.convert(state, {EXPERT: 3})

for k, v in out.items():
    print(k, tuple(v.shape))
```

3. **需要观察的现象**：输出 3 个键 `experts.0/1/2.gate_proj.weight`，形状都是 `[2, 4]`——先转置（`[12,2] → [2,12]`）再沿 dim=1 三等分。
4. **预期结果**：`out["model.layers.0.mlp.experts.1.gate_proj.weight"]` 应等于 `state[...][4:8].t()`。你可以加断言验证；再试着把 `state` 里加一个无关键（如 `"foo"`），确认 fail-fast 的 `RuntimeError` 会触发。
5. 以上在 CPU 上可直接复现；如果你机器上没有 torch 环境，请标注「待本地验证」。

#### 4.1.5 小练习与答案

**练习 1**：为什么 `_get_mappings` 要为每个占位符额外枚举一个 `None` 值？

**答案**：映射表里混着两类模板——`blocks.[layer].attention.w_q.weight`（只用 LAYER）和 MoE 模板（同时用 LAYER 和 EXPERT）。枚举 `None` 让「不需要 EXPERT 的组合」也能填充非 MoE 模板；反过来，若某组合给了一个模板中不存在的占位符赋了值，`_templates_to_keys` 在 [state_mapping.py:L162-L169](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/conversion/state_mapping.py#L162-L169) 判其无效返回 `None`，这条组合的映射被静默丢弃。

**练习 2**：`StateMappingTemplate(("a1", "a2"), ("b1", "b2"), source_concat_dim=1, dest_chunk_dim=1)` 作用于 `{"a1": [[1., 2.]], "a2": [[3., 4.]]}`，输出是什么？

**答案**：先 `cat` dim=1 得 `[[1, 2, 3, 4]]`，再沿 dim=1 切两份：`b1 = [[1, 2]]`、`b2 = [[3, 4]]`。对应 `src/test/nn/conversion/state_converter_test.py` 中 [L24-L34](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/conversion/state_converter_test.py#L24-L34)（cat）与 [L57-L68](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/conversion/state_converter_test.py#L57-L68)（chunk）两个测试的组合。

**练习 3**：未消费键为什么必须抛异常，而不是打个 warning 忽略掉？

**答案**：转换的产物是要发布或加载的 checkpoint。静默丢一个权重会产生「能加载、但行为错误」的模型，这种 bug 极难发现。fail-fast 把错误挡在写盘之前。同样的哲学后面还会出现：`save_hf_model` 对 olmo3moe 做的「往返双射校验」（4.4 节）注释原话就是「Verify it as a lossless bijection before writing anything so a future missing/incorrect mapping cannot produce a superficially loadable checkpoint」。

### 4.2 HF 双向转换：映射表、脚本链路与验证

#### 4.2.1 概念说明

HF 的 `transformers` 生态里，Llama 系模型的命名是事实标准（`model.layers.i.self_attn.q_proj.weight`、`model.embed_tokens.weight`……）。OLMo 2/3 的 HF 实现也沿用这套命名。所以 HF 方向的转换 = 「LLama 系命名 ↔ OLMo-core 命名」+ 少量家族特例。

`src/olmo_core/nn/hf/convert.py` 把映射组织成**四张表**，按优先级叠加：

1. **1:1 权重表**：绝大多数权重的纯改名（如 `embeddings.weight ↔ model.embed_tokens.weight`）。
2. **1:1 模块表**：同样的改名但 `state_type=module`，只在 debug 验证时用于对齐两个实现的子模块激活，不参与权重转换。
3. **模板表**：需要重排的映射（MoE 专家的合并/展开、router 的 unflatten）。
4. **model_type 覆盖表**：同一个 HF 键名在不同 HF 家族里语义不同时的覆盖。典型例子是 norm 摆位——OLMo-core 的 `reordered_norm` 块（u3-l1）只有一个 `attention_norm`/`feed_forward_norm`，导到 OLMo 2 的 HF 实现时落在 `post_attention_layernorm`，但 Llama/Qwen3 的 HF 实现里这两个名字的**位置**不同，必须按 `model_type` 改写。

理解了 4.1 的引擎，这张表就是全部「知识」所在；剩下的是两个方向的**流程编排**。

#### 4.2.2 核心流程

**方向 A：OLMo-core → HF**（`convert_checkpoint_to_hf`）

```text
CLI 脚本 (examples/huggingface/convert_checkpoint_to_hf.py)
  → 读 checkpoint 的 config.json，取 model 与 dataset.tokenizer 两节
  → 库函数 convert_checkpoint_to_hf()（nn/hf/convert_checkpoint.py）
      1. 清理废弃字段(compile/dp_config/tp_config/float8_config)，TransformerConfig.from_dict 重建配置
      2. 把注意力后端强制改为 torch（降低验证假阴性），meta 设备 build 模型
      3. load_model_and_optim_state 从 model_and_optim/ 加载权重（u6-l4 的 DCP 读取）
      4. get_model_state_dict 拿到普通张量的 state dict
      5. 杂交模型(GDN+attention)走 save_hf_hybrid_model；普通模型：
         dropless MoE 先做布局归一化（见下），再 save_hf_model 落盘
      6. 用导出的 tokenizer 修补 config.json
      7. validate_conversion：随机 input_ids 前向 HF 与 OLMo-core 两个模型，比对 logits
```

**方向 B：HF → OLMo-core**（`convert_checkpoint_from_hf`）。这个方向有个关键难点：我们手里只有一个 HF checkpoint，怎么知道 OLMo-core 侧该有哪些键？答案是**骨架加载法**——先按配置把 OLMo-core 模型建出来（键集合由模型结构决定），再往骨架里填：

```text
CLI 脚本 (examples/huggingface/convert_checkpoint_from_hf.py)
  → 定位配置：优先读 HF 目录旁的 config.json（to_hf 刚写的就有）；
    没有则要求 --model-arch + --tokenizer，从硬编码架构表构造 TransformerConfig
  → meta build 模型 + to_empty → get_model_state_dict 得到「空骨架」（键名与形状都对）
  → load_hf_model()：AutoModelForCausalLM 加载 HF 模型
      → convert_state_from_hf() 把 HF state 转成 OLMo-core 命名
      → 逐键写回骨架（缺键直接 KeyError；DTensor 参数按骨架的 mesh 重新分片）
  → model.load_state_dict 一次性装配
  → dropless MoE 布局修正 → save_model_and_optim_state 写出 OLMo-core checkpoint
  → 写一份只含 model + tokenizer 的 config.json → validate_conversion 比对 logits
```

**验证是双向内建的**。两个 CLI 默认 `validate=True`：用一批随机 token 分别前向转换前后的模型，`torch.testing.assert_close(..., rtol=1e-4, atol=1e-4)`。这是行为级验证，比逐权重比对更强的兜底。

**三个值得记住的细节**：

- **tie_word_embeddings**：HF 的 tied 模型 state dict 里只有一个 embedding 张量。`convert_state_from_hf` 在 [convert.py:L1184-L1185](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/convert.py#L1184-L1185) 显式把 `embeddings.weight` 赋给 `lm_head.w_out.weight`，把缺的那份补上（u3-l4 讲过 OLMo-core 的 tied 实现是直接共享张量）。
- **norm 数值变换**：Gemma 3 与 Qwen3.5 的 HF 实现用零初始化 RMSNorm（`x * (1 + w)`），OLMo-core 用 1 初始化（`x * w`）。这**不是**键名问题而是数值问题，转换时要对 norm 权重整体 ±1.0（[convert.py:L413-L437](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/convert.py#L413-L437) 的 `_apply_gemma3_norm_transform` 与其逆）。
- **dropless MoE 布局归一化**：`StateConverter` 只认键名，但 dropless MoE 的 `w1`/`w3` 内存布局与常规 MoE 不同（专家折叠方式不同）。所以两个方向在调用引擎前后各做一次手动 reshape 归一化（见源码精读）。

#### 4.2.3 源码精读

**四张映射表**。[convert.py:L30-L54](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/convert.py#L30-L54) 是 HF→OLMo-core 的 1:1 权重表（`LAYER`/`EXPERT` 是占位符别名，[L18-L19](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/convert.py#L18-L19)）；[convert.py:L183-L206](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/convert.py#L183-L206) 是反方向的 1:1 权重表。采样几行看命名对照：

```python
# src/olmo_core/nn/hf/convert.py:L30-L54（节选）—— HF -> OLMo Core 的 1:1 权重映射
"model.embed_tokens.weight": "embeddings.weight",
"lm_head.weight": "lm_head.w_out.weight",
f"model.layers.{LAYER}.self_attn.q_proj.weight": f"blocks.{LAYER}.attention.w_q.weight",
f"model.layers.{LAYER}.mlp.gate_proj.weight": f"blocks.{LAYER}.feed_forward.w1.weight",
```

模板表 [convert.py:L253-L280](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/convert.py#L253-L280) 展示了 4.1 引擎的全部能力，MoE 专家 w1 一条就够典型：

```python
# src/olmo_core/nn/hf/convert.py:L254-L260 —— fused 专家权重 -> HF 逐专家权重
f"blocks.{LAYER}.feed_forward_moe.experts.mlp.w1": StateMappingTemplate(
    f"blocks.{LAYER}.feed_forward_moe.experts.mlp.w1",
    f"model.layers.{LAYER}.mlp.experts.{EXPERT}.gate_proj.weight",
    dest_key_per_placeholder=TemplatePlaceholder.EXPERT,  # 按专家展开目标键
    dims_permutation=(1, 0),                               # 转置
    dest_chunk_dim=1,                                     # 沿 dim=1 切 N 份
),
```

model_type 覆盖表：Llama 的 norm 摆位覆盖在 [convert.py:L319-L342](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/convert.py#L319-L342)（llama 与 qwen3 完全同构）——`attention_norm` 不再默认映射到 `post_attention_layernorm`，而是改到 `input_layernorm`。

**入口函数**。[convert.py:L1155-L1187](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/convert.py#L1155-L1187) 的 `convert_state_from_hf`：按 `model_type` 路由（qwen3.5 与 olmo3moe 有专门的手写转换器——olmo3moe 的 KDA 层键名映射在 [convert.py:L756-L785](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/convert.py#L756-L785) 的 `_convert_kda_layer_to_hf`，注意 `A_log`/`dt_bias` 原名直通）；杂交代数模型（GDN+attention 混层）因为「同一个 OLMo-core 前缀在不同层要映射到不同 HF 前缀」而无法用 LAYER 模板表达，改用逐层键名表 + `convert_hybrid_state_to_hf`（[convert.py:L1274-L1316](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/convert.py#L1274-L1316) 的键表、[L1321-L1365](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/convert.py#L1321-L1365) 的执行器）。反方向 [convert.py:L1239-L1261](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/convert.py#L1239-L1261) 的 `convert_state_to_hf` 结构对称。占位符上界的确定在 [convert.py:L1136-L1152](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/convert.py#L1136-L1152)：`LAYER` 取 `num_hidden_layers`、`EXPERT` 取 `num_experts`，都来自 HF config。

**方向 A 的编排**。CLI 壳（[examples/.../convert_checkpoint_to_hf.py:L99-L127](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/examples/huggingface/convert_checkpoint_to_hf.py#L99-L127)）只做一件事：读 config、调库函数。`--dtype` 默认 `bfloat16`（[L75-L80](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/examples/huggingface/convert_checkpoint_to_hf.py#L75-L80)）。库函数 [convert_checkpoint.py:L153-L171](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/convert_checkpoint.py#L153-L171) 完成「meta build → 加载 DCP → 取 state dict」；[L177-L188](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/convert_checkpoint.py#L177-L188) 检测杂交模型改走 raw 落盘路径；[L190-L212](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/convert_checkpoint.py#L190-L212) 是 dropless MoE 的布局归一化（代码注释明说：「conversion can't distinguish between dropless and regular MoE」——引擎按键名工作，布局得调用方归一）；最后 [L214-L240](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/convert_checkpoint.py#L214-L240) 调 `save_hf_model` 并用 tokenizer 信息修补 config.json。

**方向 B 的编排**。骨架加载法的关键三行在 [examples/.../convert_checkpoint_from_hf.py:L175-L181](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/examples/huggingface/convert_checkpoint_from_hf.py#L175-L181)：

```python
# src/examples/huggingface/convert_checkpoint_from_hf.py:L175-L181 —— 先建骨架，再填权重
model = model_config.build(init_device="meta")
model.to_empty(device=device or torch.device("cpu"))
model_state_dict = dist_cp_sd.get_model_state_dict(model, options=state_dict_options)
```

然后 [L185-L219](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/examples/huggingface/convert_checkpoint_from_hf.py#L185-L219) 调 `load_hf_model` 填充骨架、做 dropless 逆 reshape（[L199-L213](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/examples/huggingface/convert_checkpoint_from_hf.py#L199-L213)，与方向 A 的 reshape 互为逆操作）、`load_state_dict` 装配。[L221-L241](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/examples/huggingface/convert_checkpoint_from_hf.py#L221-L241) 用 `save_model_and_optim_state` 写出 `model_and_optim/` 并落一份「部分实验 config」的 config.json。CLI 侧的配置发现逻辑在 [L592-L633](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/examples/huggingface/convert_checkpoint_from_hf.py#L592-L633)：优先找输入目录的 config.json，找不到就要求 `--model-arch`，从 [L50-L97](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/examples/huggingface/convert_checkpoint_from_hf.py#L50-L97) 的架构表（`olmo2_190m`、`llama3_8b`……全是指向 `TransformerConfig` 工厂方法的字典）构造。脚本开头的警告（[L8-L12](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/examples/huggingface/convert_checkpoint_from_hf.py#L8-L12)）值得再读一遍：**只有权重，优化器状态不可恢复，不能续训**。

`load_hf_model` 本体在 [checkpoint.py:L44-L136](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/checkpoint.py#L44-L136)：它处理远端目录下载（只在 fs local rank 0 下载再 barrier）、`resize_token_embeddings` 对齐词表大小，然后 [L117-L133](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/checkpoint.py#L117-L133) 转换并写回骨架——注意 [L126-L131](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/checkpoint.py#L126-L131)：若骨架里的参数是 `DTensor`（模型已被 FSDP 等包装），加载的全量张量会按骨架的 mesh 与 placements **重新分片**。这就是「分布式透明加载」。

**验证**。[convert_checkpoint.py:L487-L489](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/convert_checkpoint.py#L487-L489) 的 `assert_close` 以 rtol=atol=1e-4 比对两实现的 logits（截断到真实词表宽度）。`--debug` 模式还会用 `state_type=module` 的映射表逐子模块比对激活（[L397-L485](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/convert_checkpoint.py#L397-L485)），定位「哪一层开始数值发散」。

#### 4.2.4 代码实践

**实践目标**：不看 CLI、纯编程完成一次「OLMo-core → HF → OLMo-core」往返，确认 logits 一致。

**操作步骤**（CPU 即可，模型约几 MB）：

1. 先跑仓库自带的往返测试（约 190M 参数、需数 GB 内存；若内存不足直接做第 2 步）：

```bash
pytest -v src/test/nn/hf/checkpoint_test.py
```

2. 用 `olmo2_14M`（d_model=128、4 层，见 [config.py:L597-L608](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/transformer/config.py#L597-L608)）做轻量版，模仿 [checkpoint_test.py:L54-L84](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/hf/checkpoint_test.py#L54-L84)：

```python
# 示例代码：olmo2_14M 的编程式往返（CPU）
import torch
import torch.distributed.checkpoint.state_dict as dist_cp_sd
from transformers import AutoModelForCausalLM
from olmo_core.nn.hf.checkpoint import save_hf_model, load_hf_model
from olmo_core.nn.transformer.config import TransformerConfig

VOCAB = 256
model_config = TransformerConfig.olmo2_14M(VOCAB)
model = model_config.build()   # 不 init_weights 也能测：转换只搬权重

opts = dist_cp_sd.StateDictOptions(flatten_optimizer_state_dict=True, cpu_offload=True)
state = dist_cp_sd.get_model_state_dict(model, options=opts)

save_hf_model("/tmp/hf-out", state, model, vocab_size=VOCAB)   # ① 导出
hf_model = AutoModelForCausalLM.from_pretrained("/tmp/hf-out").eval()

model2 = model_config.build(init_device="meta")
model2.to_empty(device="cpu")                                   # ② 骨架
state2 = dist_cp_sd.get_model_state_dict(model2, options=opts)
load_hf_model("/tmp/hf-out", state2, num_embeddings=VOCAB)     # ③ 填充
model2.load_state_dict(state2)

x = torch.randint(0, VOCAB, (2, 8))
with torch.no_grad():
    a = hf_model(input_ids=x).logits
    b = model2.eval()(input_ids=x)
torch.testing.assert_close(a, b[..., :VOCAB], rtol=1e-4, atol=1e-4)
print("往返 logits 一致 ✓")
```

3. **需要观察的现象**：`/tmp/hf-out` 下出现 `config.json` + `model.safetensors`（HF 标准布局）；`config.json` 的 `model_type` 是 `olmo2`、`architectures` 指向 Olmo2ForCausalLM。
4. **预期结果**：`assert_close` 通过。若报 `Attention backend is not set`，参照库函数 [convert_checkpoint.py:L115-L132](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/convert_checkpoint.py#L115-L132) 的做法，把 `model_config.block.sequence_mixer.backend` 设为 `torch` 再 build。
5. 需要 `pip install transformers accelerate`（或直接 `pip install -e '.[all]'`，见 u1-l2）。在无网络/无依赖环境请标注「待本地验证」。

#### 4.2.5 小练习与答案

**练习 1**：`q_proj → w_q` 这样的映射为什么放在 1:1 默认表，而 `input_layernorm` 要放进 model_type 覆盖表？

**答案**：投影的命名与语义在所有 Llama 系 HF 家族中完全一致，一条默认映射通吃。而 norm 的**摆位**因家族而异：OLMo-core 的 `reordered_norm` 块只有一个注意力 norm，默认导出到 OLMo 2 HF 实现的 `post_attention_layernorm`；但 Llama/Qwen3 的 HF 实现里 `post_attention_layernorm` 的语义位置不同，因此 [convert.py:L319-L342](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/convert.py#L319-L342) 按模型类型把 `attention_norm` 覆盖映射到 `input_layernorm`。规则：**命名一致走默认表，语义因家族而异才进覆盖表**。

**练习 2**：HF→OLMo-core 方向为什么要「先 build 模型再取 state dict 骨架」，而不是直接把转换结果存盘？

**答案**：决定「OLMo-core 侧应该有哪些键、什么形状」的是**模型结构**，不是 checkpoint。骨架法用 meta 设备零内存地拿到这份标准答案，之后填充时任何缺失/多余都会以 KeyError 的形式立刻暴露（[checkpoint.py:L123-L125](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/checkpoint.py#L123-L125) 逐键直取）。同时它天然支持并行加载：骨架参数若是 DTensor，全量张量会按 mesh 重新分片（[L126-L131](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/checkpoint.py#L126-L131)）。

**练习 3**：转换一个 `tie_word_embeddings=True` 的 HF 模型时，`convert_state_from_hf` 多做了什么？

**答案**：见 [convert.py:L1184-L1185](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/convert.py#L1184-L1185)：HF 的 tied 模型 state dict 只存一份 embedding（lm_head 是共享引用），转换后显式补 `converted_state["lm_head.w_out.weight"] = converted_state["embeddings.weight"]`，让 OLMo-core 侧的两个键都齐全。

### 4.3 MaxText 转换：逐层构建器、scan 布局与比特级往返

#### 4.3.1 概念说明

MaxText 是 Google AI-Hypercomputer 的 JAX/Flax 训练框架。把 OLMo-core 权重转过去（或反向转回来）用于跨框架对拍、TPU 实验等。它和 PyTorch 生态的差异有五条，每条都对应一段代码：

1. **参数路径风格**：MaxText 用 `/` 分隔（`decoder/layers_3/mlp/wi_0/kernel`），PyTorch 用 `.`。
2. **kernel 布局相反**：`nn.Linear` 权重是 `[out, in]`，JAX 约定 kernel 是 `[in, out]`——所有投影都要转置。
3. **层结构因 decoder 而异**：MaxText 的 `decoder_block` 是一个整体开关（`olmo3` 或 `olmoe3`，见 [config.py:L32-L48](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/maxtext/config.py#L32-L48)），决定 norm 摆位、MoE 风格等。**同一层内不同 sequence mixer 要映射到不同 MaxText 前缀**，所以 HF 那种「一条 LAYER 模板通吃」行不通，映射必须**逐层构建**。
4. **`scan_layers` 折叠布局**：MaxText 默认把模型参数按「层循环」折叠扫描存储（层 i 是第 `i // cycle` 个循环的第 `i % cycle` 个槽位，沿某条轴堆叠），转换时要展开/重折叠（[config.py:L51-L66](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/maxtext/config.py#L51-L66) 的 `ScanLayout`）。
5. **往返必须比特级一致**：MaxText 转换的每条映射都被约束为**纯重排**（转置、reshape、切分、拼接，无任何数值运算），因此「转过去再转回来」可以用 `torch.equal` 逐张量严格校验。

#### 4.3.2 核心流程

`convert_checkpoint_to_maxtext`（[convert_checkpoint.py:L42-L80](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/maxtext/convert_checkpoint.py#L42-L80)）：

```text
1. 读 OLMo-core config.json，get_maxtext_config(model 节) 推断：
   用哪个 decoder_block、每层结构、scan 布局、以及把 MaxText 模型调成同尺寸所需的 overrides
2. 读出全量权重 state
3. _convert(to_maxtext=True, round_trip=validate)：逐层转换，每层转完立刻逆转换并 torch.equal 比对
4. scan_params 把层折叠成 MaxText 的 scan_layers 布局
5. save_maxtext_params 写到 <output>/0/items；
   另写一份伴生 olmo_core_config.json 到输出根（[L37-L39] 的约定）
6. 打印 MaxText 侧的加载命令（model_name、load_parameters_path 与 overrides）
```

反向 `convert_checkpoint_from_maxtext`（[convert_checkpoint.py:L95-L125](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/maxtext/convert_checkpoint.py#L95-L125)）：从 `items` 路径反推出伴生 config 的位置（[L83-L92](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/maxtext/convert_checkpoint.py#L83-L92)）、检测 scanned 与否并 `unscan_params` 展开、再 `_convert` 回 OLMo-core 布局、写出 `model_and_optim/` + config.json。

还有一个容易踩的坑：**训练态 checkpoint 的参数名带训练包装的前缀**——`model.`（train module 包装）、`module.`（DDP wrapper）、`_orig_mod.`（torch.compile）、后缀 `.main`（OLMoDDP 的 FP32 主参数副本）。`normalize_olmo_core_key`（[convert.py:L434-L443](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/maxtext/convert.py#L434-L443)）负责在转换前剥掉这些前后缀。

#### 4.3.3 源码精读

映射构建器的两个原子操作（[convert.py:L45-L51](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/maxtext/convert.py#L45-L51)）：

```python
# src/olmo_core/nn/maxtext/convert.py:L45-L51
def _rename(source: str, dest: str) -> StateMappingTemplate:
    return StateMappingTemplate(source, dest)

def _transpose(source: str, dest: str) -> StateMappingTemplate:
    """``nn.Linear`` weights are ``[out, in]``; MaxText kernels are ``[in, out]``."""
    return StateMappingTemplate(source, dest, dims_permutation=(1, 0))
```

顶层映射（[convert.py:L59-L67](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/maxtext/convert.py#L59-L67)）：embedding 与 norm 直接改名（MaxText 的 norm 权重叫 `scale`），lm_head 转置。norm 摆位按 decoder 查表（[convert.py:L75-L88](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/maxtext/convert.py#L75-L88)）：`olmo3` decoder 对应 OLMo-core 的 reordered-norm（norm 在子层输出），`olmoe3` 对应 peri-norm（每个子层输入输出都有 norm）。

最能体现「MaxText 布局不合常理」的是 gated 注意力的 query 映射（[convert.py:L103-L135](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/maxtext/convert.py#L103-L135)）：MaxText 把 query 投影拓宽为每头 `2 * head_dim`、并把后半拆出来当逐元素输出门；OLMo-core 则是独立的 `w_q` 与 `w_g`。于是映射要**两源并一**再做维度编织：

```python
# src/olmo_core/nn/maxtext/convert.py:L127-L135（节选）
# [2 * heads * head_dim, d_model] -> [2, heads, head_dim, d_model] -> [d_model, heads, 2 * head_dim]
StateMappingTemplate(
    (f"{a}.w_q.weight", f"{a}.w_g.weight"),   # 两个源：cat 后再编织
    f"{mt}/query/kernel",
    unflatten_dim=(0, (2, -1, hd)),
    dims_permutation=(3, 1, 0, 2),
    flatten_dims=(2, 3),
)
```

对照 4.1 的五步管线读：cat(dim 0) → unflatten(0 成 `(2, heads, hd)`) → permute → flatten ——这正是模板字段存在的意义。

KDA 层的映射（[convert.py:L171-L180](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/maxtext/convert.py#L171-L180)）里，`A_log` 与 `dt_bias` 是**原名直通**的 rename——两个框架对这两个参数的命名与布局一致，但注意 4.4 节会讲它们的 dtype 特殊性。

执行与校验的核心 `_convert` 在 [convert.py:L468-L516](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/maxtext/convert.py#L468-L516)：先把 state 按层分组，逐层取「该层的转换器」转换；[L501-L505](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/maxtext/convert.py#L501-L505) 是比特级往返守卫：

```python
# src/olmo_core/nn/maxtext/convert.py:L501-L505
if round_trip:
    back = get_inverse(c, layer).convert(converted, {})
    mismatched = [k for k in part if not torch.equal(part[k], back[k])]
    if mismatched:
        raise RuntimeError(f"converting back doesn't reproduce {mismatched}")
```

`consume=True` 让每层转完即从输入字典删除，边转边释放内存（大模型转换的显存/内存工程）。开头还有 `_check_shapes` 双向形状核对（[L454-L465](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/maxtext/convert.py#L454-L465)），与 4.1 的 fail-fast 哲学一脉相承。

`get_maxtext_config`（[config.py:L259-L276](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/maxtext/config.py#L259-L276)）纯从 config 字典工作、**不构建模型**（模块 docstring 明说这让它在没有 GPU 内核包的 CPU 机器上也能跑），并会主动拒绝当前 decoder 表达不了的模型（tied embeddings、split vocab 等）。

#### 4.3.4 代码实践

**实践目标**：验证 MaxText 映射的「纯重排 + 比特往返」性质，并直观感受 `get_maxtext_config` 推断出的目标描述。

**操作步骤**：

1. 跑 MaxText 映射测试——它们用合成张量，**既不需要 JAX 也不需要构建模型**（[convert_test.py:L1-L5](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/maxtext/convert_test.py#L1-L5) 的 docstring 原话），CPU 直接可跑：

```bash
pytest -v src/test/nn/maxtext/convert_test.py
```

2. 观察某个 MaxText decoder 对 OLMo-core 模型的「翻译结果」（示例代码）：

```python
# 示例代码：打印 MaxText 侧的模型描述
from olmo_core.nn.transformer.config import TransformerConfig
from olmo_core.nn.maxtext import get_maxtext_config

model_dict = TransformerConfig.olmo2_14M(50304).as_config_dict()
mt = get_maxtext_config(model_dict)
print("decoder_block:", mt.decoder_block)
print("scan_layout:", mt.scan_layout)
print("overrides:", mt.overrides())
```

3. **需要观察的现象**：`decoder_block` 是 `olmo3`；`overrides()` 给出把 MaxText 模型调成同尺寸所需的配置覆盖（层数、头数、宽度等）；`scan_layout` 描述层折叠的 cycle 结构。
4. **预期结果**：命令正常打印；对含 KDA 的 OLMo 3.5 配置会得到 `olmoe3` decoder。本示例的具体输出「待本地验证」。
5. 把 `olmo2_14M` 换成不支持的配置（如手动把 `tie_word_embeddings` 设为 True 的 config dict），确认 `get_maxtext_config` 拒绝并给出明确原因（[config.py:L272-L276](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/maxtext/config.py#L272-L276)）。

#### 4.3.5 小练习与答案

**练习 1**：gated 注意力的 query 映射为什么要 `(w_q, w_g)` 两个源、四步变换？

**答案**：MaxText 把每头的 query 投影拓宽为 `2 * head_dim` 且后半是输出门；OLMo-core 拆成独立的 `w_q`/`w_g`。映射需 cat 两源成 `[2*h*hd, d]` → unflatten 出 `(2, h, hd)` 维 → permute 成 `[d, h, 2, hd]` → flatten 成 MaxText 要的 `[d, h, 2*hd]`。这是 [convert.py:L123-L135](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/maxtext/convert.py#L123-L135) 注释里写明的形状链。

**练习 2**：为什么 MaxText 转换必须「逐层构建映射」，而 HF 转换能用 `[layer]` 模板通吃？

**答案**：HF 的 Llama 系命名里每一层的前缀只由层号决定。而杂交模型里 KDA 层和注意力层**共享 OLMo-core 前缀** `blocks.{i}.attention.*`，却要映射到不同的 MaxText 前缀（KDA 走 `decoder/layers_{i}/...` 一套、注意力走另一套）——前缀依赖层的内容而非层号，模板无法表达。[convert.py:L468-L516](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/maxtext/convert.py#L468-L516) 于是按层分组、给每层现场构建转换器。

**练习 3**：`normalize_olmo_core_key` 剥掉的四类前后缀分别来自哪里？为什么不剥会出错？

**答案**：前缀 `model.` 来自 train module 对模型的包装，`module.` 来自 DDP wrapper，`_orig_mod.` 来自 `torch.compile`；后缀 `.main` 来自 OLMoDDP 训练模块保存的 FP32 主参数副本（u5-l3/u10-l9 讲过的 OLMoDDP 布局）。训练态 checkpoint 里的参数名带着这些包装，而映射表是按「裸模型」的 `named_parameters()` 名写的（[convert.py:L434-L443](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/maxtext/convert.py#L434-L443)），不归一化就一个键都匹配不上。

### 4.4 save_hf_model 的 dtype 策略与 KDA FP32 例外

#### 4.4.1 概念说明

发布权重几乎总是要降精度的：HF 侧的推理生态以 BF16 为主，`convert_checkpoint_to_hf.py` 的 `--dtype` 也默认 `bfloat16`。`save_hf_model` 的 dtype 语义是：**除少数例外参数外，全部权重 cast 到请求的 dtype**。

例外参数是 KDA（Kimi Delta Attention，OLMo-core 支持的一种线性/循环注意力层，u3-l3 的 SequenceMixer 插槽家族成员）的两组「衰减参数」：

- `A_log`：以对数参数化的衰减基准（每头一个标量，`nn.Parameter(torch.empty(n_heads, dtype=torch.float32))`）；
- `dt_bias`：delta 门的偏置（每个 key 通道一个，softplus 之前生效）。

两者共同控制线性注意力状态随时间的衰减速度。**它们在模型侧本来就是 FP32 物化的**（[kda.py:L121-L130](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/attention/kda.py#L121-L130)，构造参数时写死 `dtype=torch.float32`）——即使整个模块以 BF16 训练。#967 修复的问题是：导出时若一刀切 cast 到 BF16，会把训练里精心保住的 FP32 精度在发布产物里毁掉。

**为什么 BF16 对这两个参数是「正确性」问题？** BF16 只有 8 个指数位 + 7 个显式尾数位。对 \( x \in [2^e, 2^{e+1}) \)，它的最小可分辨步长（ULP）是：

\[ \mathrm{ULP}_{bf16}(x) = 2^{e-7} \]

就近舍入下，更新量不足半个 ULP 就会被完全舍掉：

\[ |\Delta x| < 2^{e-8} \;\Rightarrow\; x + \Delta x \text{ 舍回 } x \]

换算成相对量：只要 \( |\Delta x| / |x| < 2^{-9} \approx 0.2\% \)，这一步更新就**整体消失**。而 `A_log`/`dt_bias` 恰好是「参数值不小、更新量很小」的量——衰减参数的梯度相对值通常远低于这个阈值（尤其 mid-training 学习率已经很小的阶段），在 BF16 主参数下会陷入**舍入死区**：优化器看似在走，参数实际永远不动，衰减率学不到东西。每层只有几百个元素，FP32 的存储成本可以忽略，因此**例外是稳赚的**。

**#936 之后这条规则被抽成了共享 helper**：[ddp/model.py:L79-L89](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/ddp/model.py#L79-L89) 的 `fp32_decay_parameters(root)` 遍历模块树、yield 出所有 `KimiDeltaAttention` 的 `A_log`/`dt_bias` 参数对象。它服务于两条路径：

- **训练路径**：`OLMoDDPModel._cast_to_fwd_bwd_precision()` 用它把训练 dtype cast 的例外集合圈出来（u10-l9 将从训练侧展开）；
- **多模态导出**：`scripts/export_multimodal_olmoddp.py` 用它按 `id(param)` 匹配出 `keep_fp32` 名单（[export_multimodal_olmoddp.py:L90-L93](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/export_multimodal_olmoddp.py#L90-L93)），导出时逐张量 `.to(torch.float32 if name in keep_fp32 else dtype)`（[L128](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/export_multimodal_olmoddp.py#L128)）。

而 `save_hf_model` 的 **HF 路径**保留了自己的按键名实现（操作的是字符串键的 state dict 而不是模块树），见下。

#### 4.4.2 核心流程

`save_hf_model`（[checkpoint.py:L139-L164](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/checkpoint.py#L139-L164) 签名与 docstring——dtype 参数的说明就写着「KDA decay parameters are exported in FP32 when a dtype is requested」）：

```text
1. get_hf_config(model)：从 OLMo-core 模型推断 HF config（olmo2/olmo3/olmo3moe/...）
2. get_full_tensor：把所有 DTensor 参数归约成全量普通张量
3. dtype 策略（dtype 非 None 时）：
   a. 按「模型模块树」扫描：凡是 KimiDeltaAttention 的层，收集
      blocks.{i}.attention.A_log / dt_bias 两个键名进例外集合
   b. 逐键 cast：例外键 → float32，其余 → 请求的 export_dtype
4. convert_state_to_hf：键名/布局转换（4.2）
5. olmo3moe 双射校验：把转换结果再逆向转换一遍，逐键比对键集合、形状、dtype 与 torch.equal
6. init_empty_weights 下 from_config 建 HF 模型壳 → load_state_dict(assign=True) 直接装张量
7. 修 vocab_size / resize embeddings / 修补 tokenizer 特殊 token → save_pretrained 落盘（仅 fs local rank 0）
```

#### 4.4.3 源码精读

dtype 策略本体在 [checkpoint.py:L166-L181](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/checkpoint.py#L166-L181)：

```python
# src/olmo_core/nn/hf/checkpoint.py:L166-L181 —— dtype 策略：先 DTensor 归约，再按例外集合逐键 cast
hf_config = get_hf_config(model)

model_state_dict = {key: get_full_tensor(state) for key, state in model_state_dict.items()}
if dtype is not None:
    export_dtype = dtype.as_pt()
    kda_decay_keys = {
        f"blocks.{layer}.attention.{name}"
        for layer, block in model.blocks.items()
        if isinstance(block.attention, KimiDeltaAttention)
        for name in ("A_log", "dt_bias")
    }
    model_state_dict = {
        key: state.to(dtype=torch.float32 if key in kda_decay_keys else export_dtype)
        for key, state in model_state_dict.items()
    }
```

注意这里有两个动作容易被忽略：`get_full_tensor` 在 **cast 之前**把所有 DTensor 归约成全量张量（否则 `.to()` 会作用在分片上、保存时丢掉其余分片）；例外集合是**按键名**构建的，因为此函数操作的就是 `Dict[str, Tensor]`。

模型侧的「本源」在 [kda.py:L121-L130](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/attention/kda.py#L121-L130)——不管模块用什么 dtype，这两个参数构造时写死 FP32：

```python
# src/olmo_core/nn/attention/kda.py:L125-L130
self.A_log = nn.Parameter(
    torch.empty(self.n_heads, dtype=torch.float32, device=init_device)
)
self.dt_bias = nn.Parameter(
    torch.empty(self.gate_dim, dtype=torch.float32, device=init_device)
)
```

共享 helper `fp32_decay_parameters`（#936 抽出）在 [ddp/model.py:L79-L89](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/ddp/model.py#L79-L89)：

```python
# src/olmo_core/nn/ddp/model.py:L79-L89 —— 按模块扫描 yield 参数对象的共享实现
def fp32_decay_parameters(root: torch.nn.Module) -> Iterator[torch.nn.Parameter]:
    """The parameters under ``root`` that stay FP32 whatever the training dtype:
    the KDA decay parameters ``A_log`` and ``dt_bias``."""
    for module in root.modules():
        if isinstance(module, KimiDeltaAttention):
            yield module.A_log
            yield module.dt_bias
```

多模态导出脚本对它的复用（[export_multimodal_olmoddp.py:L90-L93](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/export_multimodal_olmoddp.py#L90-L93) 把参数对象换算回名字集合，[L96-L129](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/export_multimodal_olmoddp.py#L96-L129) 的 `export_state_dict` 逐张量按名单分流）。

olmo3moe 的双射校验在 [checkpoint.py:L188-L214](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/checkpoint.py#L188-L214)：转换后立刻逆向转回，任何键集合/形状/dtype/数值的偏差都会在**写盘之前**抛 `RuntimeError`——注释明说动机是「a future missing/incorrect mapping cannot produce a superficially loadable checkpoint」。注意该校验发生在 dtype cast **之后**，所以它锁住的是映射的双射性；FP32 例外本身由上面的 `kda_decay_keys` 逻辑实现，并由下面的回归测试锁定。

回归测试 [olmo3moe_export_test.py:L372-L397](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/hf/olmo3moe_export_test.py#L372-L397) 的设计很巧：它特意把 `A_log`/`dt_bias` 填成 **1.001**——一个「BF16 必丢精度」的值：

```python
# src/test/nn/hf/olmo3moe_export_test.py:L375-L397（节选）
source[key] = torch.full_like(source[key], 1.001, dtype=torch.float32)
assert not torch.equal(source[key], source[key].bfloat16().float())  # 先证明 BF16 会丢
...
save_hf_model(tmp_path / "hf", source, model, dtype=DType.bfloat16)
exported = load_file(tmp_path / "hf" / "model.safetensors")
torch.testing.assert_close(                                   # 再断言导出件里逐位保留
    exported[f"model.layers.{layer}.self_attn.{name}"],
    source[f"blocks.{layer}.attention.{name}"], rtol=0, atol=0,
)
```

同测试还断言 `q_proj.weight` **确实**被 cast 成了 BF16——例外只覆盖这两组衰减参数，不波及其余权重。

#### 4.4.4 代码实践

**实践目标**：亲手复现「BF16 舍入死区」，从数值上理解为什么 `A_log`/`dt_bias` 必须 FP32。

**操作步骤**：

1. 运行下面的纯 torch 小实验（不需要任何重依赖，CPU 即刻可跑）：

```python
# 示例代码：BF16 死区演示
import torch

x32 = torch.tensor(1.0)                          # FP32 主参数
x16 = torch.tensor(1.0, dtype=torch.bfloat16)    # BF16 主参数
for _ in range(1000):
    x32 = x32 + 1e-4                              # 每步 +1e-4（模拟小学习率更新）
    x16 = (x16.float() + 1e-4).bfloat16()         # BF16 参数 + 同样的更新

print("FP32 累积 1000 步:", x32.item())   # ≈ 1.1000：每步都生效
print("BF16 累积 1000 步:", x16.item())   # = 1.0：1e-4 < 半个 ULP(2^-8≈0.0039)，全部被舍掉
```

2. **需要观察的现象**：FP32 侧到达约 1.10，BF16 侧纹丝不动停在 1.0。对照 4.4.1 的公式：\( 1.0 \in [2^0, 2^1) \)，半 ULP \( = 2^{-8} \approx 0.0039 \)，更新 \( 10^{-4} \) 远小于它。
3. **预期结果**：两组数字如注释所示；把步长改成 `1e-2`（大于半 ULP），BF16 侧才会开始移动——这直观划出了死区边界。
4. （需要 flash-linear-attention + GPU 的环境）跑 FP32 例外回归测试；普通 CPU 环境会因 `@requires_fla` 装饰器（[olmo3moe_export_test.py:L370-L371](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/hf/olmo3moe_export_test.py#L370-L371)）自动跳过：

```bash
pytest -v "src/test/nn/hf/olmo3moe_export_test.py::test_bfloat16_export_preserves_kda_decay_parameters"
```

5. 若上一步被跳过，替代方案是**源码阅读型实践**：回到第 2 步的观察，写一句话解释 [olmo3moe_export_test.py:L379](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/hf/olmo3moe_export_test.py#L379) 为什么特意选 1.001 这个值（提示：`assert not torch.equal(...)` 一行就是在证明「若导出 cast 了 BF16，这个断言必挂」）。

#### 4.4.5 小练习与答案

**练习 1**：`save_hf_model` 的 olmo3moe 往返双射校验能防止「有人误把 A_log 也 cast 到 BF16」吗？

**答案**：不能。校验发生在 cast **之后**（[checkpoint.py:L188-L214](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/checkpoint.py#L188-L214)）：BF16→BF16→BF16 的往返依然逐位相等。dtype 例外的保证来自 `kda_decay_keys` 逻辑本身，并由 [olmo3moe_export_test.py:L372-L397](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/hf/olmo3moe_export_test.py#L372-L397) 用「1.001 会被 BF16 丢精度」的构造性断言锁定。

**练习 2**：`fp32_decay_parameters()`（模块树扫描）和 `save_hf_model` 里的 `kda_decay_keys`（键名集合）是重复实现吗？

**答案**：是同一策略的两种载体，服务于不同数据形态。`fp32_decay_parameters` yield **参数对象**，用于能拿到模块树的地方（OLMoDDP 训练的 dtype cast、多模态导出脚本按 `id(param)` 反查名字）；`save_hf_model` 手里只有 `{键名: 张量}`，没有模块树（且要在 DTensor 归约之后按全量张量逐键处理），所以按键名 `blocks.{i}.attention.A_log/dt_bias` 构建例外集合。两者识别的是同一批参数，由 [kda.py:L125-L130](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/attention/kda.py#L125-L130) 的参数定义统一起来。

**练习 3**：为什么 `get_full_tensor` 必须在 dtype cast 之前执行？

**答案**：checkpoint 里来自分布式训练的参数是 DTensor（分片）。若先 `.to(dtype)` 再归约，cast 作用在本地分片、`get_full_tensor` 需要跨分片通信归约，dtype 变了可能引入额外舍入甚至布局问题；正确顺序是先 `get_full_tensor` 得到全量普通张量（[checkpoint.py:L168](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/checkpoint.py#L168)），再对完整张量统一 cast（[L177-L180](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/checkpoint.py#L177-L180)），保证导出的每个键都是完整、精确的张量。

## 5. 综合实践

把四个模块串起来：用 CLI 完成一次**真实的双向往返**，并逐参数验证一致性（含 KDA FP32 例外检查）。

**前置**：一个小型 OLMo-core checkpoint step 目录（`config.json` + `model_and_optim/`）。手头没有的话，用 u6-l4 的经验跑一个几步的最小训练（数据可用合成 token），或先完成 4.2.4 的编程式往返作为替代。

**步骤**：

1. **OLMo-core → HF**（默认 `--dtype bfloat16`，即 4.4 的策略生效路径）：

```bash
python src/examples/huggingface/convert_checkpoint_to_hf.py \
  -i /path/to/step1000 -o /tmp/hf-out
```

2. **HF → OLMo-core**（to_hf 写出的目录带 config.json，from_hf 会自动发现并重建配置）：

```bash
python src/examples/huggingface/convert_checkpoint_from_hf.py \
  -i /tmp/hf-out -o /tmp/back-to-olmo
```

两个脚本默认都会在结束时自动跑 logits 验证（`--skip-validation` 可关）。观察日志里的 `Overriding attention backend ... to torch`（4.2.2 第 2 步）与最终 `Validation completed successful`。

3. **逐参数比对**（示例代码；普通权重经 BF16 往返会有舍入，比对方式要区分例外与非常规）：

```python
# 示例代码：往返逐参数一致性检查（CPU）
import json, torch
import torch.distributed.checkpoint.state_dict as dcp_sd
from olmo_core.nn.transformer.config import TransformerConfig
from olmo_core.distributed.checkpoint import load_model_and_optim_state

cfg = json.load(open("/path/to/step1000/config.json"))["model"]
for stale in ("compile", "dp_config", "tp_config", "float8_config"):
    cfg.pop(stale, None)
mc = TransformerConfig.from_dict(cfg)

original = mc.build(init_device="meta"); original.to_empty(device="cpu")
roundtrip = mc.build(init_device="meta"); roundtrip.to_empty(device="cpu")
load_model_and_optim_state("/path/to/step1000/model_and_optim", original)
load_model_and_optim_state("/tmp/back-to-olmo/model_and_optim", roundtrip)

opts = dcp_sd.StateDictOptions(flatten_optimizer_state_dict=True, cpu_offload=True)
a = dcp_sd.get_model_state_dict(original, options=opts)
b = dcp_sd.get_model_state_dict(roundtrip, options=opts)
assert set(a) == set(b)
for k in sorted(a):
    if k.endswith(".A_log") or k.endswith(".dt_bias"):
        assert torch.equal(a[k], b[k]), f"{k} 必须逐位一致（FP32 例外）"
    else:
        assert torch.equal(a[k].bfloat16().float(), b[k].float()), k
print(f"往返一致：{len(a)} 个张量")
```

4. **KDA 例外检查**：若模型含 KDA 层，直接检查导出件里的 dtype（safetensors 可能分片，按实际文件名调整；olmo3moe 自定义架构导出为 raw `config.json` + `model.safetensors`）：

```python
# 示例代码：检查 HF 导出件中 KDA 衰减参数的 dtype
from safetensors.torch import load_file
sd = load_file("/tmp/hf-out/model.safetensors")
for k, v in sd.items():
    if "A_log" in k or "dt_bias" in k:
        print(k, v.dtype)
        assert v.dtype == torch.float32, (k, v.dtype)   # 请求 BF16 时仍须 FP32（#967）
```

5. **预期结果**：步骤 3 打印张量总数且全部断言通过——普通权重与「BF16 后再读回」逐位一致、KDA 衰减参数两份 checkpoint 逐位一致；步骤 4 全部 `torch.float32`。若你的模型不含 KDA 层，步骤 4 无事可查——这本身就是一个结论：例外集合按模块类型动态发现，而不是硬编码名单。
6. 若暂无训练产物，本实践的 1–4 步「待本地验证」，可先以 4.2.4 的 `olmo2_14M` 编程式往返作为等价练习。

## 6. 本讲小结

- 权重转换 = **键名改写 + 张量重排 + dtype 策略** 三件事；OLMo-core 用声明式的 `StateMappingTemplate`（占位符 `[layer]`/`[expert]` + 五个变换字段）+ 通用引擎 `StateConverter`（`cat → unflatten → permute → flatten → chunk`，未消费键 fail-fast）统一解决前两件。
- HF 方向的知识全部在四张映射表里（1:1 权重 / 1:1 模块 / MoE 模板 / model_type 覆盖）；HF→OLMo-core 用**骨架加载法**：先 meta build 模型拿键骨架，再把转换后的 HF 权重填回去，缺键即报错、DTensor 自动重分片。
- 两个 CLI 都内建**前向 logits 验证**（rtol=atol=1e-4），注意力后端临时强制 torch 以减少假阴性；优化器状态是单向丢失的——转换产物不能续训。
- MaxText 方向因 JAX 布局（kernel `[in, out]`、`/` 路径、scan_layers 折叠、逐层异构前缀）必须**逐层构建映射**，但每条映射都是纯重排，因此能做 `torch.equal` 的**比特级往返**校验；训练态参数名要先用 `normalize_olmo_core_key` 剥掉 `model./module./_orig_mod.` 前缀与 `.main` 后缀。
- `save_hf_model` 请求 BF16 时**只把 KDA 衰减参数 `A_log`/`dt_bias` 留在 FP32**（#967）：它们在模型侧本就 FP32 物化，而 BF16 的舍入死区（相对更新 \( < 2^{-9} \) 即丢失）会让小步长更新永久停滞；#936 后该规则抽成 `fp32_decay_parameters()`，供 OLMoDDP 训练路径与多模态导出脚本复用。

## 7. 下一步学习建议

- **u10-l9（OLMoDDP 融合训练路径）**：从训练侧展开 `fp32_decay_parameters()` 的另一半故事——`_cast_to_fwd_bwd_precision()` 如何在 BF16 训练中保住 FP32 衰减参数、混合精度同步的扁平回写缓冲，以及 `export_multimodal_olmoddp.py` 背后的 OLMoDDP checkpoint 布局。
- **u10-l6（测试体系与贡献流程）**：本讲引用的 `state_converter_test.py`、`checkpoint_test.py`、`convert_test.py` 都是"合成张量 + CPU 可跑"的范例，下一讲系统讲这类测试怎么写。
- **u11-l4（Vision-Align 流水线）**：多模态 OLMoDDP checkpoint 的导出（`scripts/export_multimodal_olmoddp.py`）如何把本讲的 FP32 例外、DCP 键解析与 HF 导出组合成一条产品化的发布路径。
- 若想继续读源码，推荐顺序：[src/olmo_core/nn/hf/convert.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/convert.py) 里 olmo3moe 的专用转换器（`convert_olmo3moe_state_to_hf` 一带）→ [src/olmo_core/nn/hf/config.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/hf/config.py) 的 `get_hf_config`（OLMo-core 结构如何翻译成 HF config 字段）→ [src/olmo_core/nn/maxtext/checkpoint.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/maxtext/checkpoint.py) 的 `scan_params`/`unscan_params`（scan_layers 折叠的具体实现）。
