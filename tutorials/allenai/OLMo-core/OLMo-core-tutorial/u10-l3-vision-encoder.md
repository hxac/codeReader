# 视觉编码器与多模态模型组件

## 1. 本讲目标

学完本讲后，你应该能够：

1. 读懂 `nn/vision/` 的视觉侧四件套：`VisionEncoderConfig`/`VisionTransformer`（视觉塔）、`molmo2_image_processor`（图像预处理器）、`VisionConnector`（连接器）、`MultimodalLM`（多模态总装），并能跟踪「图像张量 → patch → ViT → connector → 语言模型输入」的完整形状变化链。
2. 解释 Molmo2 的 multi-crop 方案：低分辨率全局裁剪 + 若干带重叠边距的高分辨率裁剪，以及连接器的「取货单」`pooled_patches_idx` 如何把 patch 特征池化成序列里的 `<im_patch>` 占位 token。
3. 说明 `MultimodalLM.forward` 如何在语言模型外查 embedding、把投影后的图像特征用 `+=` 拼接到 `<im_patch>` 位置，并用 or/and 掩码实现「图像 token 双向注意、文本 token 保持因果」；并说明 #936 新增的 **document mode 分支**：LM 使用 KDA 等循环序列混合器时何时不发注意力掩码与位置、sibling-branch 打包为何被直接拒绝。
4. 使用 #934 新增的尺寸工厂 `MultimodalLMConfig.molmo2_0_6B()` / `molmo2_1_7B()`（Qwen3-0.6B/1.7B 骨架，无发布权重、仅用于从基础权重训练），并与 `molmo2_4B`/`molmo2_8B` 对比。
5. 说明 `molmo2_tokens.py` 的 `Molmo2TokenIds` / `prepare_molmo2_tokenizer` / `build_image_token_ids` 在新多模态数据管线中的角色：它们是「数据侧按源选择 token 布局」时模型侧的唯一契约入口。
6. 说出 `MultimodalLMConfig.build()` 的分发规则：`lm` 为 `OLMoDDPModelConfig` 时返回 `MultimodalOLMoDDPModel` 而不是普通 `MultimodalLM`——这是 #936 视觉对齐训练的模型入口，其内部机制（加权 CE/z-loss、损失分组、惰性钩子）留给 u11-l1。

本讲是单元十「高级主题」的视觉侧地基：u3-l2 给了 `TransformerConfig` 工厂方法的三层金字塔，本讲把同样的「Config + build + 工厂方法」模式搬到视觉塔；u4-l2 的数据管线思想将在 u10-l4（多模态数据管线）与本讲的 token 契约对接。#936（OLMo 3.5 视觉对齐训练）让 `multimodal.py` 从 703 行长到 1257 行，本讲吸收其中属于「模型组件」的部分——`build()` 分发与 document mode——而把 `MultimodalOLMoDDPModel` 的训练侧内部留给 u11-l1。

## 2. 前置知识

本讲默认你已读过 u3-l2（TransformerConfig 与工厂方法）与 u4-l2（composable 数据管线）。以下概念用一句话解释：

- **patch（图块）**：ViT 不逐像素处理图像，而是把图像切成 \( p \times p \) 的小方块（Molmo2 用 \( p = 14 \)），每块的像素摊平成一个向量喂给模型。378×378 的图 → 27×27 = 729 个 patch。
- **视觉塔（vision tower / ViT）**：一个只在图像上跑的 Transformer。它输出的不是文字概率，而是每个 patch 的特征向量。
- **multi-crop（多裁剪）**：把一张图切成「1 张缩到 378×378 的全局低分辨率图 + 最多 N 张 378×378 的高分辨率局部图」分别过 ViT，兼顾整体布局与局部细节；相邻裁剪之间留 4+4 个 patch 的重叠边距。
- **池化（pooling）**：把 2×2 相邻 patch 的特征合并成 1 个 token，序列长度立刻减到四分之一。合并后的每个 token 恰好对应语言模型序列里的一个 `<im_patch>`。
- **特征拼接（splicing）**：语言模型序列里预先放好 `<im_patch>` 占位 token；前向时把池化投影后的图像特征 `+=` 到这些位置的 embedding 上。
- **GQA**：注意力头数多于 KV 头数（`image_num_key_value_heads < image_num_heads`），KV 组内共享，省显存。视觉侧代码同样支持。
- **or/and 掩码**：u3-l3 引入的注意力掩码机制——`or_mask` 在因果掩码之外**额外放行**某些位置（图像 token 互相双向看），`and_mask` 在因果掩码之上**进一步限制**（只许看同一子段/同一例子）。
- **KDA（Kimi Delta Attention）**：一种**循环（recurrent）序列混合器**（u3-l3 的 `sequence_mixer` 插槽之一）。它不走标准注意力公式，因此**没有注意力掩码可发**——靠在文档边界重置内部状态（`doc_lens`/varlen 内核）来隔离打包进同一序列的不同样本。OLMo 3.5 对齐训练的 LM 用它，这就是 document mode 存在的原因。
- **OLMoDDPModel**：MoE-v2 融合训练路径的模型容器，自带数据/专家并行与融合优化器（u10-l9 讲过它的精度策略与梯度钩子）。`OLMoDDPModelConfig` 是它在 `nn/transformer/` 里的 Config。
- **`Config` + `build()`**：全库统一的「图纸 → 实物」模式（u2-l1）。视觉侧配置类继承 `ModuleConfig`，`build(init_device)` 返回真实 `nn.Module`。

形状记号约定（贯穿全讲）：批大小 \( B \)、每图裁剪数 \( T \)、每裁剪 patch 数 \( P \)（729）、patch 向量维 \( 588 = 3 \times 14^2 \)、视觉隐藏维 \( D_v \)（SigLIP2-SO400M 为 1152）、语言模型宽度 \( d \)、每图池化 token 数 \( n_{\text{pooled}} \)。

## 3. 本讲源码地图

| 文件 | 作用 |
| --- | --- |
| [src/olmo_core/nn/vision/config.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/config.py#L18-L416) | `VisionEncoderConfig`/`VisionBlockConfig`：一个实现覆盖 CLIP/SigLIP/SigLIP2 三族，附 8 个对应真实检查点的工厂方法 |
| [src/olmo_core/nn/vision/image_vit.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/image_vit.py#L44-L402) | `ViTAttention`/`ViTMLP`/`ViTBlock`/`VisionTransformer` 与 SigLIP 权重映射函数 |
| [src/olmo_core/nn/vision/sdpa.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/sdpa.py#L11-L37) | 视觉专用 SDPA：CUDA 上只允许 flash/efficient 内核 |
| [src/olmo_core/nn/vision/molmo2_image_processor.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_image_processor.py#L290-L362) | `preprocess_image_molmo2`：multi-crop、patch 化与池化索引，纯 numpy+torch 移植 |
| [src/olmo_core/nn/vision/connector.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/connector.py#L176-L430) | `VisionConnectorConfig`/`VisionConnector`：gather + 注意力池化 + SwiGLU 投影 |
| [src/olmo_core/nn/vision/multimodal.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L38-L1257) | 词表常量（L38-L45）；`MultimodalLMConfig`（L71-L336：尺寸工厂 + `build()` 分发）；`MultimodalLM`（L339-L879：forward 含 #936 的 document mode 分支）；文档模式工具 `has_sibling_branches`/`document_lengths_from_example_ids`（L882-L948）；`MultimodalOLMoDDPModel`（L951-L1257，对齐训练入口，详见 u11-l1） |
| [src/olmo_core/nn/vision/molmo2_tokens.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_tokens.py#L19-L196) | `Molmo2TokenIds`/`prepare_molmo2_tokenizer`/`build_image_token_ids`：图像 token 序列的纯逻辑契约 |
| [src/test/nn/vision/molmo2_native_config_test.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/vision/molmo2_native_config_test.py#L61-L129) | 尺寸工厂的形状不变量测试（本讲 4.4 对照表的来源） |
| [src/test/nn/vision/molmo2_tokens_test.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/vision/molmo2_tokens_test.py#L33-L94) | token 适配与序列构造的官方测试（4.5 的行为依据） |
| [src/test/nn/vision/multimodal_document_mode_test.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/vision/multimodal_document_mode_test.py#L1-L248) | #936 新增：document mode 的回归测试（4.4 的行为依据，大部分用例 CPU 可跑） |

视觉子包门面 [src/olmo_core/nn/vision/__init__.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/__init__.py#L29-L50) 把上述全部公共 API 再导出为 `from olmo_core.nn.vision import ...` 一站式入口；#936 起它的 `__all__` 多了一个 `MultimodalOLMoDDPModel`（[L45](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/__init__.py#L45)）。

## 4. 核心概念与源码讲解

### 4.1 模块一：VisionTransformer——一个实现覆盖三族视觉塔

#### 4.1.1 概念说明

视觉塔要解决的问题是：把「一坨像素」变成「一串特征向量」。OLMo-core 没有为 CLIP、SigLIP、SigLIP2 各写一个类，而是用**一个** `VisionTransformer` 实现 + **三个架构家族的差异字段**（`use_cls_token`、`patch_embedding_bias`、`use_pre_ln`）覆盖三族——这和 u3-l2 里「一个 `llama_like` 装配函数覆盖整个 Llama 家族」是同一种设计哲学：差异全在 Config，代码只写一遍。

三个开关的语义：

| 字段 | CLIP 式（openai） | SigLIP/SigLIP2 式 |
| --- | --- | --- |
| `use_cls_token` | True：在 patch 序列前拼一个可学习的 CLS 向量 | False：只有 patch |
| `patch_embedding_bias` | False：patch 投影无 bias | True：带 bias |
| `use_pre_ln` | True：块前先过一层 LayerNorm | False：直接进块 |

另有一个容易被忽略的细节：**ViT 的输入是「预先 patch 化」的张量**，形状 `(batch, n_patches, patch_size**2 * 3)`，不是原始像素。patch 化由数据预处理器（模块二）完成，ViT 自己只做一次线性投影。这样多个裁剪、不同分辨率的 patch 序列都能进同一个模型。

#### 4.1.2 核心流程

`VisionTransformer.forward` 的形状变化链（以 SigLIP2-SO400M/14-378 为例，\( D_v = 1152 \)）：

```text
输入 x: (B, 729, 588)          # 预 patch 化的图像
  ├─ patch_embedding(x)        # Linear(588 → 1152)
  │    → (B, 729, 1152)
  ├─ [可选] 拼接 CLS: (B, 730, 1152)
  ├─ _add_pos_emb               # 位置编码（网格不符时双三次插值）
  ├─ [可选] pre_ln
  └─ 逐块前向 × image_num_layers   # 每个 pre-LN ViT 块
       → 返回 List[Tensor]，长度 = image_num_layers
            每个元素 (B, 729, 1152)
```

每个块内部是标准 pre-LN 残差：

\[ x \leftarrow x + \mathrm{Attn}(\mathrm{LN}(x)), \qquad x \leftarrow x + \mathrm{FFN}(\mathrm{LN}(x)) \]

注意视觉注意力 `is_causal=False`：patch 之间互相全量可见（图像不是自回归序列），这一点与语言模型相反。

#### 4.1.3 源码精读

先看家族枚举与默认值。[src/olmo_core/nn/vision/config.py:18-41](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/config.py#L18-L41) 的 `VisionEncoderType` 列出 openai/siglip/siglip2 三个家族；`VisionEncoderConfig` 的字段默认值对应 CLIP ViT-L/14-336：输入 336×336、patch 14、`image_emb_dim` 1024、16 头、MLP 宽 4096、`image_num_pos` 577（24×24 patch + 1 CLS）。为什么默认层数是 23 而不是 CLIP ViT-L 的 24？[config.py:139-144](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/config.py#L139-L144) 的字段注释写明：特征从倒数第二层（index `-2`）读取，最后一个块没有消费者，干脆不建。

Molmo2 视觉塔的真实来源是 [config.py:359-380](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/config.py#L359-L380) 的 `siglip2_so400m_patch14_378()` 工厂：378×378 输入、patch 14、\( D_v = 1152 \)、16 头 × head_dim 72、27 层、MLP 宽 4304、`gelu_pytorch_tanh` 激活、729 个位置槽、无 CLS、patch 投影带 bias、无 pre-LN。对照同一文件里 CLIP 默认值的三个开关，能直观看到两族的全部差异。`build()` 在 [config.py:406-416](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/config.py#L406-L416)：直接 `VisionTransformer(self, init_device=init_device)`。

再看模型本体。[image_vit.py:222-262](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/image_vit.py#L222-L262) 的 `__init__` 里，patch 投影是一个普通 `nn.Linear(patch_pixels, image_emb_dim, bias=cfg.patch_embedding_bias)`——**不是** Conv2d（[L229-L237](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/image_vit.py#L229-L237)）；CLS 向量（`class_embedding`）、位置编码表（`positional_embedding`，形状 `(image_num_pos, D_v)`）与 pre-LN 都按开关条件创建；块列表由 `cfg.block.build(cfg)` 逐层构建（[L257-L259](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/image_vit.py#L257-L259)），`VisionBlockConfig.build` 在 [config.py:74-87](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/config.py#L74-L87) 按 `name` 分发——正是 u3-l2 讲过的「`name` 枚举 + `build()` 分发」多态模式。

前向主链在 [image_vit.py:304-339](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/image_vit.py#L304-L339)：投影 → 可选拼 CLS → 加位置编码 → 可选 pre-LN → 逐块循环并**收集每一层的 hidden states** 到列表。返回全部层而不是只返回最后一层，是因为下游可能要拼多层特征（Molmo2 取 `(24, 18)` 两层，见模块四）。

块与注意力：[image_vit.py:146-170](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/image_vit.py#L146-L170) 是 pre-LN 残差块；[image_vit.py:44-117](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/image_vit.py#L44-L117) 的 `ViTAttention` 用四个**带 bias** 的 `nn.Linear`（wq/wk/wv/wo），KV 头数小于 Q 头数时用 `repeat_interleave` 扩成 GQA（[L102-L104](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/image_vit.py#L102-L104)），最后调 `vision_scaled_dot_product_attention(..., is_causal=False)`（[L106-L112](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/image_vit.py#L106-L112)）。这个视觉专用 SDPA 在 [sdpa.py:11-22](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/sdpa.py#L11-L22) 把 CUDA 上的内核选择限制为 flash/efficient 两种（模仿 mm_olmo），CPU 上保持 PyTorch 默认。MLP 是两层 `w1/w2` 结构（[image_vit.py:120-143](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/image_vit.py#L120-L143)），激活函数按名字从 `_ACTIVATIONS` 表查（[L30-L41](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/image_vit.py#L30-L41)），包括 CLIP 特有、PyTorch 没有内置的 `quick_gelu`：\( \mathrm{QuickGELU}(x) = x \cdot \sigma(1.702x) \)。

两个值得注意的工程细节：

- **位置编码插值**：[image_vit.py:173-194](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/image_vit.py#L173-L194) 的 `_interpolate_pos_emb` 把训练好的位置编码按目标 patch 网格双三次插值（`mode="bicubic", antialias=True`），在 `_add_pos_emb`（[L298-L302](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/image_vit.py#L298-L302)）里每次前向现场调用。
- **训练期优化开关**：`apply_activation_checkpointing()`（逐块激活检查点）与 `apply_compile()`（逐块 `torch.compile`，与语言模型 `Transformer.apply_compile` 同一策略）在 [image_vit.py:264-282](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/image_vit.py#L264-L282)，注释要求「先激活检查点、后 FSDP 包装」。

最后，权重从哪来？[image_vit.py:342-402](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/image_vit.py#L342-L402) 的 `siglip_state_dict_to_vision_encoder` 把 HF SigLIP/SigLIP2 的视觉塔权重映射到本实现的参数名：HF 的 `embeddings.patch_embedding.weight` 是 Conv2d 权重 `(D, 3, p, p)`，直接 `reshape(D, -1)` 变成本实现的 Linear 权重 `(D, 3·p·p)`（[L379-L384](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/image_vit.py#L379-L384)，前提是 patch 化按 channel-first 展平，这正是模块二 `_batch_pixels_to_patches_cf` 的 `cf` 后缀含义）；`n_blocks` 参数支持截断加载——docstring 明确举例「Molmo2 keeps blocks 0..24 of SigLIP2-SO400M's 27」。

#### 4.1.4 代码实践

**实践目标**：亲手构建 Molmo2 的视觉塔并跑一次前向，验证「pre-patchified 输入 → 逐层 hidden states」的形状契约。

1. **操作步骤**（示例代码，可存为任意 `.py` 用 `python` 运行，无需 GPU）：

   ```python
   import torch
   from olmo_core.nn.vision import VisionEncoderConfig

   torch.manual_seed(0)
   cfg = VisionEncoderConfig.siglip2_so400m_patch14_378()
   print("emb_dim:", cfg.image_emb_dim, "layers:", cfg.image_num_layers,
         "grid:", cfg.image_num_patch)          # 1152 / 27 / (27, 27)

   vit = cfg.build(init_device="cpu")
   n_patches, patch_dim = 27 * 27, 14 * 14 * 3
   x = torch.randn(2, n_patches, patch_dim)      # 2 个“裁剪”的 patch 序列
   hidden = vit(x)
   print(len(hidden), tuple(hidden[0].shape))
   ```

2. **需要观察的现象**：`cfg.image_num_patch` 输出 `(27, 27)`；`len(hidden)` 等于 `image_num_layers`（27）；每个 hidden 的形状 `(2, 729, 1152)`。
3. **预期结果**：27 个 `(2, 729, 1152)` 张量。注意默认工厂是**完整 27 层**；Molmo2 实际用的是截断到 25 层的变体（模块四），层列表长度会变成 25。
4. 本机未运行该脚本，输出为源码推导，**待本地验证**。视觉塔约 4 亿参数，CPU fp32 约占 1.5 GB 内存；内存紧张时可在 `build` 前用 `dataclasses.replace(cfg, image_num_layers=2)` 建迷你塔，形状规律不变。

#### 4.1.5 小练习与答案

1. **问**：为什么 `VisionEncoderConfig` 默认 `image_num_layers=23`，而 CLIP ViT-L 明明有 24 层？
   **答**：[config.py:139-144](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/config.py#L139-L144) 注释说明：特征从倒数第二层（index `-2`）读取，最后一个块无人消费，默认直接不建，省参数省计算。
2. **问**：`VisionTransformer` 的 `forward` 为什么接受 `(B, n_patches, patch_size**2 * 3)` 而不是 `(B, 3, H, W)` 的原始像素？
   **答**：patch 化被上移到数据预处理器（模块二），模型内 patch 投影因此是一个 `nn.Linear`（[image_vit.py:231-237](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/image_vit.py#L231-L237)），不同裁剪、不同分辨率的 patch 序列可以统一进同一个塔；加载 HF SigLIP 权重时 Conv2d 权重只需 `reshape` 不需换算（[L379-L384](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/image_vit.py#L379-L384)）。
3. **问**：如果送入的 patch 网格和 `image_num_pos` 对不上（例如 16×16 的网格配 729 槽的位置表），会崩溃吗？
   **答**：不会。`_add_pos_emb` 每次前向都调 `_interpolate_pos_emb`（[image_vit.py:298-302](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/image_vit.py#L298-L302)），把 `(num_pos, D)` 的编码按目标网格双三次插值后再加上（[L173-L194](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/image_vit.py#L173-L194)）。

### 4.2 模块二：Molmo2 图像预处理器——multi-crop 与池化索引

#### 4.2.1 概念说明

预处理器要解决的问题是：**同一张图，既要看全貌又要看细节，还要把「看的结果」翻译成语言模型能消费的形状**。Molmo2 的答案是「双分辨率 + 池化索引」：

- 一张 378×378 的**低分辨率全局图**负责整体布局；
- 最多 `max_crops=8` 张 378×378 的**高分辨率裁剪**负责细节，相邻裁剪留 `overlap_margins=(4, 4)` 个 patch 的重叠带防漏缝；
- 2×2 相邻 patch 池化成 1 个 token，把序列压到 \( P/4 \)。

它对模型的输出是一份**取货单**：`pooling_idx` 张量，形状 `(1, n_pooled, pool_h*pool_w)`，每行列出「合并成一个 token 需要收集哪 4 个 patch 的特征」，`-1` 表示无效槽位（重叠带或池化补齐）。连接器（模块三）只认这份取货单，完全不管图像布局——**池化与空间布局完全由数据预处理器决定**（[connector.py:186-189](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/connector.py#L186-L189) 的设计声明）。

#### 4.2.2 核心流程

`preprocess_image_molmo2(pil_img, dtype, device, ...)` 的执行过程：

1. PIL 图转 RGB、除以 255 归一到 \([0,1]\)（[L335-L336](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_image_processor.py#L335-L336)）；训练时以 `p_high_res` 概率把裁剪预算提到 `high_res_max_crops`（[L340-L344](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_image_processor.py#L340-L344)）。
2. `_select_tiling` 在 \( i \times j \le \) `max_crops` 的候选里选与原图宽高比最贴合的平铺方案（[L63-L83](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_image_processor.py#L63-L83)）。
3. `_build_overlapping_crops`：把整图缩放到「平铺 × 裁剪窗口」尺寸后切出各裁剪，每个裁剪朝向邻居一侧的 `margins` 个 patch 在索引里标 `-1`（[L216-L223](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_image_processor.py#L216-L223)），再把有效 patch 按阅读顺序重排成一张大网格（[L227-L234](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_image_processor.py#L227-L234)）。
4. `_build_resized_image` 产出全局低分辨率裁剪，patch 索引 0..728（[L135-L156](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_image_processor.py#L135-L156)）。
5. 两批裁剪拼接时**全局图放最前**（[L270](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_image_processor.py#L270)），高分辨率 patch 的索引统一 `+729` 偏移避开全局图的 patch（[L277](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_image_processor.py#L277)）。
6. `_arange_for_pooling` 把 patch 网格按 2×2 分组（尺寸不整除时对称补 `-1`，[L99-L114](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_image_processor.py#L99-L114)）。
7. `_batch_pixels_to_patches_cf` 把每个裁剪的像素重排成 `(n_patches, 3·14·14)` 的 patch 序列，**channel-first** 展平（`(c, kh, kw)` 顺序，[L117-L132](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_image_processor.py#L117-L132)）——顺序必须与 SigLIP Conv2d 权重的 reshape 方式一致。

返回三元组：`images` `(1, n_crops, 729, 588)`、`pooling_idx` `(1, n_pooled, 4)`、`image_grid` `(4,)` 的 `[resized_h, resized_w, h, w]`（**池化 token 数**单位）。

#### 4.2.3 源码精读

公共入口的完整签名与返回值说明在 [molmo2_image_processor.py:290-362](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_image_processor.py#L290-L362)，默认参数即 SigLIP 归一化常数 0.5、`image_size=378`、`patch_size=14`、`pool_h=pool_w=2`。模块 docstring（[L1-L6](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_image_processor.py#L1-L6)）说明它是 mm_olmo `Molmo2ImageProcessor` 的纯 numpy+torch 移植、行为对齐。

一个生产级细节：[L22-L27](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_image_processor.py#L22-L27) 在 import 时设置 `PIL.ImageFile.LOAD_TRUNCATED_IMAGES = True`。注释解释了动机：PixMo 图像集里有少量截断文件，PIL 默认会抛 `OSError` 杀死数据加载线程，在分布式打包训练里会挂起其他 rank 的集合通信直至 NCCL watchdog abort；这是进程级设置。

`_select_tiling` 的选法（[L63-L83](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_image_processor.py#L63-L83)）：枚举所有 \( i \cdot j \le \) `max_crops` 的平铺并按「总格数、行数」排序；对每个候选计算能装下原图的最小缩放比 `required_scale`，全部候选都要放大时取缩放比最大的，否则取缩放比最小的。正方形 378×378 的图会选出 `(1, 1)` 平铺。

`image_grid` 的四个数以**池化后 token 数**为单位（[L254-L257](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_image_processor.py#L254-L257) 的 docstring 与 [L280](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_image_processor.py#L280) 的 `np.stack`）：它们正是 `build_image_token_ids(resized_h, resized_w, h, w)`（模块五）的入参，是「预处理 ↔ token 序列」两套逻辑的对账凭据。

#### 4.2.4 代码实践（源码阅读型）

**实践目标**：不动手跑，仅凭源码推导一张 378×378 正方形图的完整输出形状——这是读懂后续全部模块的钥匙。

1. **操作步骤**：沿 `_image_to_patches_and_grids`（[L238-L282](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_image_processor.py#L238-L282)）逐步推演：(a) `_select_tiling` 选出什么平铺？(b) 高分辨率裁剪数是多少？(c) 加上全局图后 `n_crops` 是多少？(d) 低分辨率与高分辨率两个 27×27 网格各自 2×2 池化后有多少组？(e) `pooling_idx` 与 `image_grid` 各是什么？
2. **需要观察的现象**：把推导答案与本讲第 5 节综合实践脚本的真实输出对照。
3. **预期结果**：(a) `(1,1)`；(b) 1；(c) `n_crops = 2`，`images` 形状 `(1, 2, 729, 588)`；(d) 各 14×14=196 组，合计 392；(e) `pooling_idx` `(1, 392, 4)`（后半索引整体 +729 偏移），`image_grid = [14, 14, 14, 14]`。以上为源码推导，**待本地验证**。
4. 若推导与运行不符，优先检查第 3 步的重叠边距逻辑（`(1,1)` 平铺无邻居、不标 `-1`）与第 6 步 27→28 的对称补齐。

#### 4.2.5 小练习与答案

1. **问**：`pooling_idx` 里的 `-1` 有哪两种来源？
   **答**：一是高分辨率裁剪朝向邻居的重叠边距 patch（[L216-L223](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_image_processor.py#L216-L223) 标记，防止重叠带被重复计数）；二是 2×2 池化分组时网格尺寸不整除、`np.pad` 补出的格子（[L101-L106](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_image_processor.py#L101-L106)）。两者语义一致：该槽位不参与池化。
2. **问**：为什么全局低分辨率图要放在裁剪列表的第 0 个？
   **答**：[L270](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_image_processor.py#L270) 的注释 `global crop first`；这样低分辨率 patch 独占 0..728 号索引，高分辨率索引统一偏移 `+729`（[L277](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_image_processor.py#L277)），一张取货单即可覆盖两种分辨率。
3. **问**：`image_grid` 的数值单位是像素、patch 还是池化 token？
   **答**：池化 token。`[14, 14, 14, 14]` 对应 27×27 patch 网格 2×2 池化后的 14×14（27 补齐到 28 再除 2）。它同时是 `build_image_token_ids` 的入参，保证 token 序列长度与视觉特征数量对得上。

### 4.3 模块三：VisionConnector——注意力池化与 SwiGLU 投影

#### 4.3.1 概念说明

连接器要解决的是**两个维度鸿沟**：视觉特征维（Molmo2 拼两层共 \( 2 \times 1152 = 2304 \)）不等于语言模型宽度 \( d \)（1024/2048/...），且 4 个 patch 特征要并成 1 个 token。`VisionConnector` 用三步完成：**gather**（按取货单收集组内 patch）→ **注意力池化**（组均值当 query、组内全部 patch 当 key/value，一次 cross-attention 输出 1 个向量）→ **SwiGLU MLP 投影**（映射到 \( d \)）。每组的输出恰好成为序列里一个 `<im_patch>` 位置的特征。

设计上有一处分工值得强调：池化组的大小、每组收哪些 patch，**完全由预处理器的 `pooled_patches_idx` 决定**；连接器自身只配置「怎么池化、怎么投影」。

#### 4.3.2 核心流程

```text
image_features: (B, T·P, num_input_layers·D_v)      # 全部裁剪摊平的 patch 特征
pooled_patches_idx: (B, n_pooled, pool_size)
  ├─ gather:  image_features[batch_idx, idx.clamp(min=0)] → (B, n_pooled, pool_size, dim)
  │           无效槽位（idx == -1）清零
  ├─ pooling（attention_meanq）:
  │     query = 组内（有效）均值               → (B·n_pooled, 1, dim)
  │     cross-attn(q, 组内 patch 特征)         → (B·n_pooled, 1, D_v)
  │     → reshape (B, n_pooled, D_v)
  └─ projector: w2(silu(w1(x)) * w3(x))        → (B, n_pooled, d)
```

池化注意力的输入维是 \( \text{num\_input\_layers} \times D_v \)（拼 2 层 ViT 特征即 2304），输出维回到 \( D_v \)——注意力本身完成了一次「先读宽、再写窄」。

#### 4.3.3 源码精读

`VisionConnectorConfig` 的字段在 [connector.py:176-240](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/connector.py#L176-L240)：`output_dim` 是 LM 的 \( d \)；`num_input_layers` 决定池化输入维（[L209-L214](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/connector.py#L209-L214) 注明 `vit_layers=[-2, -9]` 这类多层选择时填 2）；`pooling_type` 有 `attention_meanq` 与 `none` 两种（[L24-L44](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/connector.py#L24-L44)，`none` 要求 `pool_size=1`）；`pooling_attention_mask` 掩掉 `-1` 槽位（推荐在预处理器会补 padding 时开启）；`mlp_hidden_size` 缺省 `4 * image_emb_dim`。两个派生维度见 [L269-L283](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/connector.py#L269-L283)：`pooling_input_dim = num_input_layers · image_emb_dim`；`projector_input_dim` 在有池化时是 \( D_v \)、无池化时直接是池化输入维。

池化注意力 `_PoolingCrossAttention` 在 [connector.py:63-142](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/connector.py#L63-L142)：`wq/wk/wv/wo` 四个带 bias 的 Linear，`wq` 把 `input_dim`（=2304）投到头空间，`wo` 输出 `emb_dim`；支持 GQA；`attn_mask` 为布尔张量、`True` 表示允许注意（[L114-L121](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/connector.py#L114-L121)）。投影器 `_ConnectorMLP` 在 [connector.py:145-173](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/connector.py#L145-L173)：无 bias 的 SwiGLU，即 \( y = W_2\,\big(\mathrm{SiLU}(W_1 x) \odot W_3 x\big) \)。

`VisionConnector.forward`（[connector.py:373-430](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/connector.py#L373-L430)）的关键段落：

- gather 与清零（[L396-L407](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/connector.py#L396-L407)）：`pooled_patches_idx.clamp(min=0)` 防止 `-1` 直接触发负索引，再乘 `valid` 掩码把无效槽位置零。
- 池化（[L409-L422](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/connector.py#L409-L422)）：把组维折进 batch 维（`(B·n_pooled, pool_size, dim)`）；`pooling_attention_mask=True` 时用**有效槽位的均值**构造 query（分母 `clamp(min=1)`）并给注意力加 mask，否则用普通均值。
- 投影收尾（[L423-L430](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/connector.py#L423-L430)）：`pooling_type=none` 断言 `pool_size==1` 后直通；最后 `self.projector(pooled)`。

`apply_compile` 用 `dynamic=True` 编译（[connector.py:360-L371](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/connector.py#L360-L371)），注释说明原因：**每个 batch 的池化组数随裁剪数变化**，静态编译会在每个新形状上重编译。

#### 4.3.4 代码实践

**实践目标**：用一个 4-patch 的迷你组手工核对 gather + 池化的形状契约。

1. **操作步骤**（示例代码）：

   ```python
   import torch
   from olmo_core.nn.vision import VisionConnectorConfig, ImagePoolingType

   cfg = VisionConnectorConfig(
       image_emb_dim=8, image_num_heads=2, image_num_key_value_heads=2,
       image_head_dim=4, output_dim=16, num_input_layers=1,
       pooling_type=ImagePoolingType.attention_meanq, pooling_attention_mask=True,
   )
   conn = cfg.build(init_device="cpu")
   feats = torch.randn(1, 6, 8)                          # 1 图 6 patch
   idx = torch.tensor([[[0, 1, 2, -1], [3, 4, 5, -1]]])  # 2 组，末槽为 padding
   print(tuple(conn(feats, idx).shape))
   ```

2. **需要观察的现象**：输出形状 `(1, 2, 16)`——2 组各产出 1 个 \( d=16 \) 的 token；`-1` 槽位不参与。
3. **预期结果**：如上；若把 `pooling_attention_mask` 关掉，形状不变但数值会受 padding 槽位（已清零）影响。**待本地验证**。
4. 对照 [connector.py:373-392](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/connector.py#L373-L392) 的 forward docstring 逐项核对参数语义。

#### 4.3.5 小练习与答案

1. **问**：`num_input_layers=2`、`image_emb_dim=1152` 时，池化注意力的 `wq` 输入维是多少？
   **答**：2304。`pooling_input_dim = num_input_layers × image_emb_dim`（[connector.py:269-L272](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/connector.py#L269-L272)），`wq` 是 `Linear(input_dim=2304, ...)`。
2. **问**：`pooling_attention_mask=True` 时 query 怎么构造？为什么分母要 `clamp(min=1)`？
   **答**：对组内**有效**槽位求和后除以有效槽数（[connector.py:414-L418](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/connector.py#L414-L418)）；`clamp(min=1)` 防止全 padding 组除零。
3. **问**：连接器输出 `(B, n_pooled, output_dim)` 里的 `n_pooled` 由谁决定？
   **答**：由数据的 `pooled_patches_idx` 决定。配置 docstring 明言「Pool size and spatial layout are determined entirely by the data preprocessor」（[connector.py:186-L189](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/connector.py#L186-L189)）。

### 4.4 模块四：MultimodalLM——特征拼接、注意力掩码、document mode 与尺寸工厂

#### 4.4.1 概念说明

`MultimodalLM` 把三块独立 Config（`lm: TransformerConfig`、`vision: VisionEncoderConfig`、`connector: VisionConnectorConfig`）组装成一个 VLM。它的核心机制只有一句话：**语言模型的 embedding 查表被搬到 `MultimodalLM.forward` 里来做，查完先把图像特征 `+=` 到 `<im_patch>` 位置，再把改好的 embedding 序列传给 LM**。语言模型本体完全不知道图像的存在。

第二个重点是**多模态注意力**：图像 token 在 HF Molmo2 里互相**双向**注意（不看因果顺序），这通过 `token_type_ids`（标记哪些位置是图像 token）构造 `or_mask` 实现；打包多标注数据时还有 `subsegment_ids`/`example_ids` 构造 `and_mask` 实现分支隔离。

第三个重点是 **#934 新增的两个尺寸工厂**：`MultimodalLMConfig.molmo2_0_6B()`（[multimodal.py:243-L267](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L243-L267)）与 `molmo2_1_7B()`（[L269-L292](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L269-L292)）：同一套 Molmo2 视觉栈 + Qwen3-0.6B/1.7B 骨架，**没有发布权重、仅供从基础权重训练**（docstring 明说「There is no released Molmo2 at this size」）。它们是 `src/scripts/train/Molmo2-Stage1.py` 的 `--model_size=0.6b|1.7b` 背后的工厂（该脚本 [L223-L236](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/scripts/train/Molmo2-Stage1.py#L223-L236) 的 `ModelSizeSpec` 表里这两个尺寸的 `molmo2_id=None`，只能 `--init_from=scratch`）。

第四个重点是 **#936 新增的两件事**，它们让这个文件从 703 行长到 1257 行：

- **`build()` 分发**：`lm` 字段填 `OLMoDDPModelConfig`（MoE-v2 融合训练路径的模型配置）时，`build()` 返回的是新类 `MultimodalOLMoDDPModel` 而不是 `MultimodalLM`——视觉对齐训练（OLMo 3.5）的模型入口。它把视觉塔、连接器与 LM 一起包进 LM 自己的 multi-group DDP，并刻意不暴露 TP/PP/CP（多模态掩码与图像 embedding 需要每个 rank 持有完整序列）。本讲只认识这个入口，内部机制详见 u11-l1。
- **document mode 分支**：当 LM 使用 KDA 等**循环序列混合器**时，注意力掩码这条路走不通——循环混合器没有掩码可发，只能靠文档边界（`doc_lens`）重置状态来隔离打包样本。此时 `forward` 走 document 分支：**不构造 or/and 掩码、不发 `position_ids`**，改由 `example_ids` 推导每行文档长度；需要掩码隔离的 sibling-branch 打包在入口即被拒绝。

#### 4.4.2 核心流程

`MultimodalLM.forward(input_ids, images, pooled_patches_idx, encoded_image_features, labels, token_type_ids, subsegment_ids, position_ids, example_ids, ...)` 的步骤（[multimodal.py:619-L879](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L619-L879)）：

1. **入参校验**：`subsegment_ids` 必须配 `position_ids`（并行分支共享重叠位置区间，[L665-L666](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L665-L666)）；`response_logits_only` 与 `masked_dropout`（stage-1 的 `response_residual_dropout`）都需要 `loss_masks`（[L668-L686](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L668-L686)）。
2. **document mode 判定**（#936 新增，[L699-L718](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L699-L718)）：`uses_document_boundaries()`（[L372-L390](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L372-L390)）惰性探测 LM 里有没有 `KimiDeltaAttention` 模块；有则进入 document 分支——先检查 `subsegment_ids`：打包器对无分支的例子也会发一个常数 `subsegment_ids`，只有**真正的 sibling 分支**（`has_sibling_branches`，[L882-L904](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L882-L904) 检出「同一 example 内非共享前缀的 id 多于一个」）才会 `ValueError`，因为分支隔离需要注意力掩码而循环混合器给不了；随后丢弃 `subsegment_ids` 与 `position_ids`（循环混合器不带位置、其注意力层不用 RoPE，显式位置无处可去），由 `document_lengths_from_example_ids`（[L907-L948](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L907-L948)）把每行 `example_ids` 翻译成 `doc_lens`/`max_doc_lens` 塞进 kwargs。**document mode 下图像 token 与文本一样保持因果**——双向图像注意力那个 `or_mask` 也一并消失。
3. **后端判定**：从 LM 的**实际模块**收集 attention backend（不是看环境变量），`OLMO2_FLEX_ATTN=1` 与真实后端不一致时直接拒绝运行而非静默丢掩码；flex 与其他后端混用、滑窗 flex 都会被 `OLMoConfigurationError` 拦下（[L720-L745](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L720-L745)）；document mode 下这些掩码检查整体跳过。
4. **embedding 查表**（[L764-L785](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L764-L785)）：LM 的 `embeddings` 若是 `SplitVocabEmbedding`，必须把基础表与扩展表 `torch.cat` 起来查（图像特殊 token 住在扩展块）；FSDP 下权重是 DTensor，先 `full_tensor()` 聚合。查完施加 `embed_scale` 与 `embedding_norm`。
5. **视觉编码**：`images` 与 `encoded_image_features` 二选一（[L787-L788](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L787-L788)）——后者是 `encode_images`（[L586-L617](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L586-L617)，公开方法）的产物，供自回归生成把视觉特征算一次反复复用。内部 `_encode_images`（[L539-L584](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L539-L584)）分布式时把裁剪轴 `all_reduce(MAX)` 补齐到各 rank 最大值（防止裁剪数不同导致 FSDP 集合通信失配，[L558-L570](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L558-L570)）；按 `VIT_CROP_MICROBATCH`（默认 16）分块跑 ViT；`_vit_forward_features`（[L529-L537](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L529-L537)）取 `vit_layers` 指定的层拼接、剥掉前缀 token；`encode_images` 再剥掉全 `-1` 的池化行（collator 为对齐 batch 补的 padding，行序保持行主序对齐）。
6. **同步技巧**（[L796-L802](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L796-L802)）：`h = h + 0.0 * image_features.sum()`——纯文本微批也要让连接器的 FSDP reduce-scatter 与视觉 all-gather 在**每个 rank** 上照常触发，保证集合通信步调一致。
7. **拼接**（[L804-L824](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L804-L824)）：统计 `input_ids == image_patch_token_id` 的位置数，**必须等于**特征行数否则 `ValueError`（[L811-L816](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L811-L816)）；然后 `flat[is_image_patch] += image_features` 原地叠加。
8. **掩码构造与收尾**：flex 路径先把 `token_type_ids`/`subsegment_ids`/`example_ids` 打包成 mask kwargs（[L750-L762](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L750-L762)）、在视觉编码之后才 `build_block_mask_from_vectors`（[L838-L842](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L838-L842)，避免 ViT 期间掩码常驻显存）；dense 路径下 `or_mask = is_image[q] & is_image[k]`（图像 token 互看）、`and_mask` 由子段规则 `seg_q <= seg_k` 与 `example` 相等性合成（[L844-L860](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L844-L860)）；最后 `self.lm(input_ids, input_embeddings=h, or_mask=..., and_mask=..., ...)`（[L862-L879](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L862-L879)）。

#### 4.4.3 源码精读

**词表三常量**（[multimodal.py:38-L45](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L38-L45)）：`MOLMO2_BASE_VOCAB_SIZE = 151_936`（Qwen3 基础词表，也是 LM head 的覆盖范围）、`MOLMO2_N_EXTRA_TOKENS = 128`（仅输入侧的图像特殊 token，住在 `SplitVocabEmbedding` 的 `extra_weight` 块）、`MOLMO2_VOCAB_SIZE = 152_064`（总输入词表）。`<im_patch>` 的 ID 151938 落在扩展块里——**模型永远不会预测出图像 token**，头只覆盖基础词表，因此无需任何 logits 掩码（[L181](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L181) 的注释明说）。

**配置字段**（[multimodal.py:93-L117](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L93-L117)）：`image_patch_token_id` 是「哪些位置接收图像特征」的词表 ID（molmo2 工厂默认 `IM_PATCH_ID`，[L102-L109](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L102-L109)）；`vit_layers` 是取哪几层 ViT 特征（负数从末层数起，[L111-L117](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L111-L117)），选 2 层就要求 `connector.num_input_layers=2`。

**共享骨架 `_molmo2_like`**（[multimodal.py:119-L183](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L119-L183)）把各尺寸工厂的公共部分写一遍：视觉塔是 `siglip2_so400m_patch14_378` 截断到 25 层（`replace(..., image_num_layers=25)`；`name` 标成 `siglip` 仅为与 HF 导出的配置逐字节一致，[L155-L163](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L155-L163) 注释说明 name 只是标签、真正的家族差异由那三个开关决定）；`vit_layers=(24, 18)`；连接器固定 `attention_meanq` + mask + SwiGLU MLP，宽度 `connector_mlp_hidden_size` 逐尺寸给定；`response_residual_dropout` 被写进 LM block 的 `masked_dropout`（只对 response token 施加的残差 dropout，[L144-L153](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L144-L153)）。另有 `molmo2_vision_stack`（[L185-L207](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L185-L207)）：把 4B 的视觉栈接到**任意外部 LM** 上做对齐训练，连接器全新初始化——这正是 #936 视觉对齐流水线「给一个文本 mid-training checkpoint 接上视觉」用的工厂。

**`build()` 的分发**（#936 新增，[multimodal.py:324-L336](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L324-L336)）：`lm` 是 `OLMoDDPModelConfig` 时返回 `MultimodalOLMoDDPModel`（[L951-L1257](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L951-L1257)）。这个子类声明 `_olmo_ddp_compatible = True`（[L977](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L977)，u7-l1 讲过 OLMoDDPTrainModule 的构造断言已放宽为接受带此标记的 wrapper），把 OLMoDDP train module 需要的运行时表面（`tbo`、`apply_dp`、`init_weights`、`zero_grad` 等）转发给内部 LM，其中 `apply_dp` 用 `root_module=self` 把**整个**多模态模型（而不只是 LM）包进数据并行，`apply_cp`/`apply_pp` 直接 `NotImplementedError`（[L1068-L1074](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L1068-L1074)）。它还给 `encode_images` 覆写了一层数型转换（[L989-L1002](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L989-L1002)）：OLMoDDP train module 会把整个模型 cast 到训练 dtype，而 collator 送来的是 float32 像素。它的 `forward` 自带对齐训练目标（加权 response-only CE + z-loss），属于 u11-l1 的内容。

**document mode 的两个工具函数**（#936 新增）：

- `document_lengths_from_example_ids`（[L907-L948](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L907-L948)）：逐行扫描 `example_ids`，**每段连续相同的 id 是一个文档**（末尾 `-1` padding 段也是独立文档，把 padding 与真实例子隔开），返回 `(B, max_docs)` 的 `doc_lens`（int32、零填充）与每行最长文档 `max_doc_lens`（内核启动参数，须是 Python 整数，所以转 CPU 计算）。若同一 id 在一行里出现于两段（sibling-branch 打包交错的痕迹），直接 `ValueError`。
- `has_sibling_branches`（[L882-L904](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L882-L904)）：检查是否有打包例子里「除共享前缀（`ATTEND_ALL_SUBSEGMENT_ID`）外的子段 id 多于一个」——即真正的分支。打包器总是发 `subsegment_ids`（无分支例子是常数），所以这个检查只拦真分支。

官方测试 [multimodal_document_mode_test.py:107-L114](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/vision/multimodal_document_mode_test.py#L107-L114) 给出 `document_lengths_from_example_ids` 的最小例子：`[[0,0,0,1,1,-1,-1,-1],[0,0,0,0,0,0,0,0]]` → `doc_lens=[[3,2,3],[8,0,0]]`、`max_doc_lens=[3,8]`；[L137-L154](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/vision/multimodal_document_mode_test.py#L137-L154) 用 Mock 拦下 LM 调用，断言 document mode 下 `or_mask`/`and_mask`/`flex_attn_block_mask`/`position_ids` 全是 `None` 而 `doc_lens` 进了 kwargs；[L116-L129](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/vision/multimodal_document_mode_test.py#L116-L129) 确认普通注意力 LM 仍走掩码路径（`and_mask` 非 None、无 `doc_lens`）。**机制层面的完整图景（KDA 如何消费 doc_lens、数据侧如何保证一例一文档）详见 u11-l1。**

四个尺寸工厂只差三样东西：LM 骨架、connector MLP 宽度、RoPE 基。官方测试 [molmo2_native_config_test.py:75-L104](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/vision/molmo2_native_config_test.py#L75-L104) 把不变量钉死：

| 工厂 | LM \( d \) | LM 层数 | FFN 宽（= connector MLP 宽） | tie | RoPE 基默认 | 发布权重 |
| --- | --- | --- | --- | --- | --- | --- |
| `molmo2_0_6B`（#934 新增） | 1024 | 28 | 3072 | 是 | 1M | 无 |
| `molmo2_1_7B`（#934 新增） | 2048 | 28 | 6144 | 是 | 1M | 无 |
| `molmo2_4B` | 2560 | 36 | 9728 | 是 | 5M（从基础 Qwen3-4B 初始化则传 1M） | 有 |
| `molmo2_8B` | 4096 | 36 | 12288 | 否 | 1M | 有 |

测试还断言：视觉栈完全共享（`image_num_layers == 25`、`vit_layers == (24, 18)`）、`connector.output_dim == lm.d_model`、`mlp_hidden_size == LM FFN 宽`（[L98-L104](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/vision/molmo2_native_config_test.py#L98-L104)）——「connector MLP 与 LM 前馈同宽」是所有已发布尺寸遵循的规则，0.6B/1.7B 沿用了它。

**FLOPs 记账**（[multimodal.py:494-L522](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L494-L522)）：`image_encoder_flops` 按「ViT 冻结只前向（2 FLOPs/参数/patch，可训练则 6；注意力二次项 \( 4LPd \) 或 12）、连接器可训练（6 FLOPs/参数）」估算视觉侧开销，供吞吐/MFU 统计与 LM 的 `num_flops_per_token`（[L476-L480](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L476-L480)）分开上报。

#### 4.4.4 代码实践

**实践目标**：对比两个新尺寸工厂，并跑官方不变量测试与 document mode 测试确认理解。

1. **操作步骤**（示例代码）：

   ```python
   from olmo_core.nn.vision import MultimodalLMConfig

   for name in ("molmo2_0_6B", "molmo2_1_7B"):
       c = getattr(MultimodalLMConfig, name)()
       print(name,
             "lm.d_model =", c.lm.d_model,
             "lm.n_layers =", c.lm.n_layers,
             "vision.layers =", c.vision.image_num_layers,
             "vit_layers =", c.vit_layers,
             "conn.out =", c.connector.output_dim,
             "conn.mlp =", c.connector.mlp_hidden_size)
   ```

2. **需要观察的现象**：两行的 `vision.layers`（25）、`vit_layers`（`(24, 18)`）完全相同；`conn.out` 与各自 `lm.d_model` 相等；只有 \( d \)、层数、connector MLP 宽三处不同。
3. **预期结果**：0.6B → `1024 / 28 / 3072`，1.7B → `2048 / 28 / 6144`。**待本地验证**。
4. **测试验证（尺寸不变量）**：运行 `pytest -v src/test/nn/vision/molmo2_native_config_test.py -k shape`（CPU 可跑），应通过 `test_native_config_shape` 的 4 组参数化断言。
5. **测试验证（document mode，#936 新增）**：运行 `pytest -v src/test/nn/vision/multimodal_document_mode_test.py -k "not gpu"`。重点看三个：`test_document_lengths_follow_contiguous_example_runs`（[L107](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/vision/multimodal_document_mode_test.py#L107)）验证「连续 id 段 = 文档」的推导；`test_document_mode_sends_boundaries_and_no_masks_or_positions`（[L137](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/vision/multimodal_document_mode_test.py#L137)）用 Mock 拦截 LM 调用，断言不发掩码与位置、只发 `doc_lens`/`max_doc_lens`；`test_document_mode_rejects_sibling_branch_packing`（[L224](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/vision/multimodal_document_mode_test.py#L224)）断言 sibling 分支触发 `ValueError`。需要 `fla`（flash-linear-attention）的 KDA 用例会自动 `importorskip` 跳过。

#### 4.4.5 小练习与答案

1. **问**：序列里的 `<im_patch>` 数与连接器输出的特征数不一致时会发生什么？
   **答**：直接 `ValueError`——[multimodal.py:811-L816](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L811-L816) 的显式检查，报错文案指出数据预处理器必须「每个池化特征恰好插入一个 `<im_patch>`」。
2. **问**：LM 用 KDA 循环混合器时，`MultimodalLM.forward` 对同一批打包数据的处理与普通注意力 LM 有什么不同？sibling-branch 打包为什么被拒绝？
   **答**：走 document mode（[L699-L718](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L699-L718)）：不构造 `or_mask`/`and_mask`（图像 token 退化为与文本一样因果）、不发 `position_ids`，改由 `document_lengths_from_example_ids` 从 `example_ids` 推导文档边界传给 LM。sibling 分支要靠注意力掩码隔离（多个标注分支共享前缀、互相不可见），循环混合器没有掩码可发，所以入口即 `ValueError`；数据侧用「一个例子只采一条标注」的打包方式规避（u11-l3）。
3. **问**：`h = h + 0.0 * image_features.sum()` 这行看似无用的代码作用是什么？
   **答**：[L796-L802](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/multimodal.py#L796-L802) 注释：给激活加 0 不改变数值，但把连接器输出挂进 autograd 图，使纯文本微批的 rank 也触发连接器的 FSDP reduce-scatter 与视觉 all-gather——各 rank 集合通信保持步调一致，这是分布式正确性手段，不是冗余代码。

### 4.5 模块五：Molmo2TokenIds 与 prepare_molmo2_tokenizer——token 布局契约

#### 4.5.1 概念说明

模块四解决了「特征怎么进序列」，模块五回答「序列里的图像段长什么样、ID 是谁」。`molmo2_tokens.py` 刻意做成**纯逻辑模块**（docstring [molmo2_tokens.py:1-L10](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_tokens.py#L1-L10)：「no tokenizer, model, or PIL dependency」），让推理示例与训练数据管线都能 import 它而互不依赖。#934 在原有裸常量与 `build_image_token_ids` 之上新增了两个可序列化入口：`Molmo2TokenIds`（把 7 个特殊 token ID 收进一个 `Config` dataclass）与 `prepare_molmo2_tokenizer`（把 6 个图像特殊 token 追加进任意 HF 分词器并返回解析后的 ID）。此后 `data/multimodal/` 下每个数据集配置都持有 `token_ids: Molmo2TokenIds` 字段（如 [academic_dataset.py:121](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/academic_dataset.py#L121)），数据管线据此按源选择 document/qwen3 两种消息布局（详见 u10-l4）——**本模块就是那条「按源选择布局」产线共用的模型侧契约**。

#### 4.5.2 核心流程

图像段在序列中的固定结构（`build_image_token_ids`，[molmo2_tokens.py:154-L196](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_tokens.py#L154-L196)）：

```text
<low_res_im_start>
resized_h × resized_w 个 <im_patch>          # 低分辨率全局段（无 <im_col>）
<im_end> <im_start>
h 行 × (w 个 <im_patch> + 1 个 <im_col>)      # 高分辨率段，每行末一个列分隔符
<im_end>
```

`resized_h/resized_w` 与 `h/w` 正是模块二 `image_grid` 的四个数。`<im_patch>` 的总数 \( = \text{resized\_h} \cdot \text{resized\_w} + h \cdot w \)，必须与连接器产出的 `n_pooled` 相等——这是模块四那个 `ValueError` 检查的另一半。

7 个特殊 token 的 ID（[molmo2_tokens.py:31-L54](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_tokens.py#L31-L54)）：

| token | ID | 角色 |
| --- | --- | --- |
| `<im_start>` | 151936 | 高分辨率段开始 |
| `<im_end>` | 151937 | 段结束 |
| `<im_patch>` | 151938 | 池化特征占位（forward 时被 `+=` 特征） |
| `<im_col>` | 151939 | 高分辨率行分隔 |
| `<low_res_im_start>` | 151940 | 低分辨率段开始 |
| `<\|image\|>` | 151941 | 数据构建期的图像占位符（随后展开为完整图像段），字符串常量 `IMAGE_PLACEHOLDER_TOKEN` 定义于 [molmo2_tokens.py:53](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_tokens.py#L53) |
| `<|im_end|>` | 151645 | 聊天回合结束（Qwen2.5 词表自带，不追加） |

其中前 5 个结构 token（不含占位符与 `<|im_end|>`）构成 `Molmo2TokenIds.image_token_ids` 集合（[molmo2_tokens.py:81-L92](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_tokens.py#L81-L92)）——即 HF Molmo2 处理器里 `token_type_ids==1` 的双向注意力集合；数据侧据此构造 `token_type_ids`，模型侧据此构造 `or_mask`（模块四第 8 步；注意 document mode 下这条双向注意力路径整体让位于文档边界）。

#### 4.5.3 源码精读

**`Molmo2TokenIds`**（[molmo2_tokens.py:69-L92](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_tokens.py#L69-L92)）是继承 `Config` 的 dataclass，7 个字段默认取发布词表的常量 ID；`image_token_ids` property 把 5 个结构 token 聚成 `frozenset`。它使「换了分词器」的实验（例如 s002 追加式词表）可以通过字段覆盖而非改常量完成。

**`prepare_molmo2_tokenizer`**（[molmo2_tokens.py:98-L151](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_tokens.py#L98-L151)）的四步：

1. `tokenizer.add_tokens(list(IMAGE_SPECIAL_TOKENS), special_tokens=True)`：按发布顺序追加 6 个 token（[L59-L66](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_tokens.py#L59-L66) 定义顺序，注释解释：s002 词表有 74 行空余，追加这 6 个不需要扩 embedding）；已存在的 token 保留原 ID。
2. `require_id` 逐个解析必需 token，缺了或 ID 非法就抛 `ValueError`（[L118-L124](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_tokens.py#L118-L124)）。注意 `<|im_end|>` **不在追加清单里**——docstring（[L106-L109](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_tokens.py#L106-L109)）说明改聊天模板是独立的模型格式决策，它必须由分词器自带。
3. 唯一性校验：7 个 ID 两两不同，否则抛错（[L144-L145](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_tokens.py#L144-L145)）。
4. `model_vocab_size` 校验用**最大 token ID** 而不是词表大小（[L146-L150](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_tokens.py#L146-L150)）：稀疏词表里若混进一个超界 ID，按大小检查会漏判，按最大 ID 检查能拦住。官方测试 [molmo2_tokens_test.py:56-L70](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/vision/molmo2_tokens_test.py#L56-L70) 专门验证了这一点。

**`build_image_token_ids`**（[molmo2_tokens.py:154-L196](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_tokens.py#L154-L196)）：低分辨率段**不放** `<im_col>` 分隔符（docstring 注明与 `Molmo2Processor.get_image_tokens` 对齐）；高分辨率段每行 `w` 个 `<im_patch>` 后跟 1 个 `<im_col>`。`token_ids` 参数（#934 新增）允许传入自定义 ID 集；`low_res_col_tokens=True` 复刻旧 `pixmo_cap_eval` 布局（低分辨率段也带 `<im_col>`）。

**数据管线的消费端**：[alignment.py:226-L244](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/alignment.py#L226-L244) 的 `build_tokenizer()` 加载 HF 分词器后调 `prepare_molmo2_tokenizer(tokenizer, model_vocab_size=self.model_vocab_size)`，再把返回的 `token_ids` 灌进每个数据源配置（`build_sources`，[L267-L282](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/alignment.py#L267-L282)）。#936 给这一步加了分词精度开关 `tokenizer_json_split`（默认 True，[alignment.py:198-L208](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/alignment.py#L198-L208)）：True 经 `load_tokenizer_losslessly` 按 `tokenizer.json` 精确加载（文本混合数据用的正是这套分词），False 走 `_legacy_auto_tokenizer` 复现旧 `AutoTokenizer`/GPT-2 regex 的分词——两套词表与 ID 相同但切分不同，仅用于续训旧 run；评测则按 checkpoint 里保存的值（`saved_tokenizer_json_split`，[L168-L176](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/alignment.py#L168-L176)）决定。加载后还会校验 `eos_token_id`/`pad_token_id` 与配置一致（[L238-L240](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/alignment.py#L238-L240)）。完整叙事见 u10-l10。`document_layout.py` 的消息布局函数签名里也带 `token_ids`（[document_layout.py:71](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/data/multimodal/document_layout.py#L71)）。

#### 4.5.4 代码实践

**实践目标**：生成一个真实图像段的 token 序列，验证「token 数 = 池化特征数」契约。

1. **操作步骤**（示例代码）：

   ```python
   from olmo_core.nn.vision.molmo2_tokens import (
       DEFAULT_MOLMO2_TOKEN_IDS, build_image_token_ids,
   )

   # image_grid = [14, 14, 14, 14]：正方形 378×378 图的两个池化网格
   toks = build_image_token_ids(14, 14, 14, 14, token_ids=DEFAULT_MOLMO2_TOKEN_IDS)
   n_patch = sum(t == DEFAULT_MOLMO2_TOKEN_IDS.im_patch_id for t in toks)
   print("序列长度:", len(toks), "其中 <im_patch>:", n_patch)
   ```

2. **需要观察的现象**：序列长度 = 1 + 196 + 2 + 14×(14+1) + 1 = 410；`<im_patch>` 计数 392 = 196（低分辨率）+ 196（高分辨率）。
3. **预期结果**：`n_patch == 392`，与模块二推导的 `pooling_idx` 组数（392）一致——这就是 `MultimodalLM.forward` 里数量校验能通过的原因。**待本地验证**。
4. **测试验证**：跑 `pytest -v src/test/nn/vision/molmo2_tokens_test.py`，重点看 `test_build_image_tokens_honors_custom_ids`（[L82-L94](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/vision/molmo2_tokens_test.py#L82-L94)）与 `test_prepare_molmo2_tokenizer_uses_padded_s002_rows`（[L33-L46](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/vision/molmo2_tokens_test.py#L33-L46)）。

#### 4.5.5 小练习与答案

1. **问**：官方测试断言 `build_image_token_ids(1, 2, 2, 1, token_ids=自定义)` 的结果是 `[14, 12, 12, 11, 10, 12, 13, 12, 13, 11]`，请逐段解释。
   **答**：自定义 ID 集：low_res_start=14、im_end=11、im_start=10、im_patch=12、im_col=13。`resized_h=1, resized_w=2` → 低分辨率段 `[14, 12, 12]`；边界 `[11, 10]`；`h=2, w=1` → 2 行各 `(1 个 im_patch + 1 个 im_col)`：`[12, 13, 12, 13]`；收尾 `[11]`。见 [molmo2_tokens_test.py:92-L94](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/vision/molmo2_tokens_test.py#L92-L94)。
2. **问**：`prepare_molmo2_tokenizer` 在哪三种情况下抛 `ValueError`？
   **答**：(a) 必需 token 缺失或解析出负 ID（`require_id`，[L118-L124](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_tokens.py#L118-L124)）；(b) 7 个 ID 不唯一（[L144-L145](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_tokens.py#L144-L145)）；(c) 适配后最大 token ID ≥ `model_vocab_size`，即需要扩 embedding 才能装下（[L146-L150](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_tokens.py#L146-L150)）。
3. **问**：低分辨率段与高分辨率段的 token 结构差在哪里？
   **答**：低分辨率段是纯 `<im_patch>` 平铺、**没有** `<im_col>` 分隔符；高分辨率段每行末尾跟一个 `<im_col>`（[L166-L171](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/vision/molmo2_tokens.py#L166-L171) docstring 的结构图）。`low_res_col_tokens=True` 可复刻带 `<im_col>` 的旧布局。

## 5. 综合实践

**实践目标**：把五个模块串成一条链——用随机图像跑通「预处理 → ViT → 连接器」的视觉侧前向，记录每个阶段的形状；再对比 0.6B 与 1.7B 两个尺寸工厂。全程 CPU 可跑。

1. **操作步骤**（示例代码，约 60 行，可存为 `trace_vision_forward.py`）：

   ```python
   """示例代码：跟踪 Molmo2 视觉侧前向的形状变化链（CPU 可跑）。"""
   import numpy as np
   import torch
   from olmo_core.nn.vision import MultimodalLMConfig, preprocess_image_molmo2
   from olmo_core.nn.vision.molmo2_tokens import (
       DEFAULT_MOLMO2_TOKEN_IDS, build_image_token_ids,
   )

   torch.manual_seed(1234)
   cfg = MultimodalLMConfig.molmo2_0_6B()

   # ---- 尺寸工厂对比 ----
   for name in ("molmo2_0_6B", "molmo2_1_7B"):
       c = getattr(MultimodalLMConfig, name)()
       print(f"{name}: lm.d_model={c.lm.d_model} lm.n_layers={c.lm.n_layers} "
             f"conn.mlp={c.connector.mlp_hidden_size} vision={c.vision.image_num_layers}")

   # ---- 第 1 步：图像 → patch 张量 + 池化索引 ----
   from PIL import Image
   pil = Image.fromarray((np.random.rand(378, 378, 3) * 255).astype("uint8"))
   images, pooling_idx, image_grid = preprocess_image_molmo2(
       pil, torch.float32, torch.device("cpu")
   )
   print("images:", tuple(images.shape))            # 预期 (1, 2, 729, 588)
   print("pooling_idx:", tuple(pooling_idx.shape))  # 预期 (1, 392, 4)
   print("image_grid:", image_grid)                 # 预期 [14 14 14 14]

   # ---- 第 2 步：ViT 前向（Molmo2 塔：SigLIP2-SO400M 截断到 25 层） ----
   vit = cfg.vision.build(init_device="cpu")
   B, T, P, D = images.shape
   hidden = vit(images.reshape(B * T, P, D))
   print("hidden:", len(hidden), tuple(hidden[0].shape))   # 预期 25 个 (2, 729, 1152)

   # ---- 第 3 步：vit_layers 选取 + 拼接（模仿 _vit_forward_features） ----
   sel = [hidden[i] for i in cfg.vit_layers]        # vit_layers = (24, 18)
   feats = torch.cat(sel, dim=-1)                     # (2, 729, 2304)
   feats = feats[:, getattr(vit, "num_prefix_tokens", 0):]   # SigLIP 无前缀
   feats = feats.reshape(B, T * feats.shape[1], -1)  # (1, 1458, 2304)
   print("features:", tuple(feats.shape))

   # ---- 第 4 步：连接器池化 + 投影 ----
   connector = cfg.connector.build(init_device="cpu")
   pooled = connector(feats, pooling_idx)
   print("pooled:", tuple(pooled.shape))            # 预期 (1, 392, 1024) ← 0.6B 的 d_model

   # ---- 第 5 步：核对 token 契约 ----
   toks = build_image_token_ids(*[int(v) for v in image_grid],
                                token_ids=DEFAULT_MOLMO2_TOKEN_IDS)
   n_patch = sum(t == DEFAULT_MOLMO2_TOKEN_IDS.im_patch_id for t in toks)
   assert n_patch == pooled.shape[1], f"{n_patch} != {pooled.shape[1]}"
   print(f"契约成立：序列中 <im_patch> 共 {n_patch} 个 == 池化特征 {pooled.shape[1]} 个")
   ```

   无 Pillow 时可跳过第 1 步，手工构造等价张量：`images = torch.randn(1, 2, 729, 588)`，`pooling_idx` 用两个 27×27 网格的 2×2 分组拼接（后一组索引整体 +729）、`image_grid = np.array([14, 14, 14, 14])`。

2. **需要观察的现象**：形状逐级变化 `(1, 2, 729, 588) → 25×(2, 729, 1152) → (1, 1458, 2304) → (1, 392, 1024)`；断言通过。
3. **预期结果**（由源码推导，**待本地验证**）：

   | 阶段 | 张量 | 形状 |
   | --- | --- | --- |
   | 预处理输出 | `images` | `(1, 2, 729, 588)` |
   | | `pooling_idx` | `(1, 392, 4)` |
   | ViT hidden（每层） | `hidden[i]` | `(2, 729, 1152)`，共 25 层 |
   | 双层拼接 | `feats` | `(1, 1458, 2304)` |
   | 连接器输出 | `pooled` | `(1, 392, 1024)` |
   | token 序列 | `build_image_token_ids` | 410 个 token，其中 392 个 `<im_patch>` |

4. **进阶（document mode，#936）**：跑 `pytest -v src/test/nn/vision/multimodal_document_mode_test.py -k "document_lengths or document_mode_sends or sibling_branch"`（CPU 可跑），对照 4.4.2 第 2 步确认：KDA 循环 LM 下掩码与位置全部让位于 `doc_lens`、sibling 分支被拒。深入 KDA 如何消费这些文档边界，读 u11-l1。
5. **进阶（换骨架）**：把 `cfg = ...molmo2_0_6B()` 换成 `molmo2_1_7B()` 重跑，只有最后一列从 1024 变成 2048——视觉栈与池化流程完全不动，这就是「视觉栈共享、只换 LM」工厂设计的直观体验。
6. **内存提示**：25 层视觉塔 fp32 约 1.5 GB。跑不动时可临时 `dataclasses.replace(cfg.vision, image_num_layers=4)` 并同步把 `cfg.vit_layers` 换成 `(3, 2)`（保持 2 层拼接），形状规律不变——这是练习技巧，不是 Molmo2 真实配置。

## 6. 本讲小结

- **一个实现三族视觉塔**：`VisionTransformer` 用 `use_cls_token`/`patch_embedding_bias`/`use_pre_ln` 三个 Config 字段覆盖 CLIP/SigLIP/SigLIP2；输入是预 patch 化的 `(B, 729, 588)`，输出是**每层**的 hidden states（Molmo2 取 `(24, 18)` 两层拼接）。
- **预处理器定布局**：`preprocess_image_molmo2` 产出「全局低分辨率 crop + 带重叠边距的高分辨率 crops」的 patch 张量与取货单 `pooled_patches_idx`（`-1` = 重叠带/补齐槽位），`image_grid` 以池化 token 为单位。
- **连接器只做池化与投影**：gather → 组均值当 query 的注意力池化 → SwiGLU 投影到 LM 宽度；`n_pooled` 完全由数据决定，Molmo2 各尺寸遵循「connector MLP 宽 = LM FFN 宽」。
- **拼接而非替换**：`MultimodalLM` 在 LM 外查 embedding（SplitVocab 要拼 base+extra 两块），把图像特征 `+=` 到 `<im_patch>` 位置；数量不符直接报错；`or_mask` 让图像 token 双向互看、文本保持因果。
- **document mode（#936）**：LM 用 KDA 等循环混合器时不发任何掩码与位置，`example_ids` 经 `document_lengths_from_example_ids` 变成文档边界，sibling-branch 打包因需要掩码而在入口被拒；图像 token 此时与文本一样因果。
- **`build()` 分发两条训练路径（#936）**：`lm` 为普通 `TransformerConfig` 得到 `MultimodalLM`；为 `OLMoDDPModelConfig` 得到 `MultimodalOLMoDDPModel`——对齐训练入口，把视觉塔与连接器一起包进 LM 的 multi-group DDP（内部详见 u11-l1）。
- **尺寸工厂换骨架不换视觉**：#934 新增 `molmo2_0_6B()`（1024/28 层/3072）与 `molmo2_1_7B()`（2048/28 层/6144），无发布权重、仅供从基础 Qwen3 权重训练；视觉栈（SigLIP2-SO400M 截 25 层 + vit_layers (24,18)）全尺寸共享。
- **token 契约是模型与数据的唯一接口**：`Molmo2TokenIds`（可序列化 ID 集）与 `prepare_molmo2_tokenizer`（追加 6 个图像 token、按最大 ID 校验不扩词表）加上 `build_image_token_ids`（低分辨率无 `<im_col>`、高分辨率逐行分隔），数据管线按源选布局、模型按 ID 拼特征，两头的对账凭据就是 `image_grid`。

## 7. 下一步学习建议

- **u11-l1（MultimodalOLMoDDPModel 与多模态训练模块）**：本讲只打开了 #936 的模型入口——下一讲深入 `MultimodalOLMoDDPModel` 的对齐目标（加权 CE/z-loss）、损失分组归一化（joint 阶段 0.35/0.65）、冻结参数入 checkpoint，以及 document mode 的完整机制（KDA 如何消费 `doc_lens`、数据侧如何保证一例一文档）。
- **u10-l4（多模态数据管线）**：本讲的 `Molmo2TokenIds`/`build_image_token_ids` 在数据侧如何被 `message_sequence`/`sequence_builder` 消费、document 与 qwen3 两种消息布局如何按源选择、`truncate_example` 如何保护图像结构 token——这是本讲契约的自然延伸。
- **u10-l10（Molmo2 训练配方）**：看 `Molmo2-Stage1.py` 的 `--model_size=0.6b|1.7b` 如何用本讲的尺寸工厂从基础 Qwen3 权重起步，以及 `tokenizer_json_split` 如何保证分词与文本预训练数据一致。
- **源码延伸阅读**：`molmo2_loader.py`（HF 权重 ↔ 本地配置的映射，理解 `n_blocks=25` 截断加载的实际调用）；`embedding.py` 的 `SplitVocabEmbedding`（`extra_weight` 的拼接细节）；`attention/backend.py` 的 `FlexAttentionBackend`（`or/and` 掩码的 fused 路径）；`attention/kda.py`（`KimiDeltaAttention`——document mode 服务的那位「没有掩码的混合器」）。
- **动手方向**：给综合实践脚本接上第 6 步——手工把 `pooled` 拼进一个随机初始化的小 LM 的 embedding 序列（模仿 `MultimodalLM.forward` 第 7 步的 flat 索引写法），跑一次含图像 token 的文本前向，观察 `or_mask` 下图像位置的注意力模式（`torch` 后端 CPU 可跑）；再用 `example_ids` 构造一个双例子打包 batch，对照 document mode 测试验证 `doc_lens` 的推导。
