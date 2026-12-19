# 从原始文本到训练数据：prepare_memmap_dataset 与数据配方

## 1. 本讲目标

上一讲（u2-l2）我们知道了 `MemMapDataset` 如何把「装满 token id 的裸二进制文件」切成训练实例，但当时那些 `.npy` 文件是天上掉下来的。本讲补上前半段：

1. 掌握从 `json.gz` 原始文本到 `.npy` token 数组的完整数据准备流程（`scripts/prepare_memmap_dataset.py`）。
2. 理解多进程 tokenize 的组织方式：每个 worker 独立处理一个输入文件、独立重建 tokenizer、把 token 流写入预分配的 memmap 并在写满时滚动新文件。
3. 了解官方数据配方（data mix）的定义与引用方式：`olmo/data/named_data_mixes.py` 里的 `DATA_PATHS` 常量、`scripts/ladder.py` 的消费方式，以及 OLMo-2 时代配方在配置文件中的新形态。

学完本讲，你就能回答这个问题：「我想用自己的一批文本语料训练 OLMo，第一步该做什么、产物长什么样、官方是怎么管理几 TB 语料的？」

## 2. 前置知识

- **JSON Lines + gzip**：预训练语料（如 C4）常以 `*.json.gz` 分发——gzip 压缩的文本文件，每行是一个独立 JSON 对象。本仓库的约定是：每行一个对象，其中 `text` 字段是一篇完整文档的字符串。
- **msgspec**：一个高性能序列化库。用它定义一个只含 `text` 字段的结构体来解码 JSON 行，比内置 `json` 模块更快（脚本注释自述约 5 倍），且自动忽略行里多余字段。
- **多进程与 pickle**：`concurrent.futures.ProcessPoolExecutor` 把提交的任务函数与参数序列化（pickle）后发给子进程。凡是不能 pickle 的对象（比如封装了 Rust 分词器的 `Tokenizer`）都不能直接当参数传，只能让子进程自己重建。
- **裸数组 memmap**：承接 u2-l2 的关键结论——`MemMapDataset` 读的 `.npy` 文件**没有 numpy `.npy` 格式头**，就是一段连续的二进制数值数组，必须用 `np.memmap` 裸读，不能用 `np.save`/`np.load` 的带头格式去理解。
- **EOS 即文档边界**：token 数组里没有任何格式信息，一篇文档在哪里结束只能靠 EOS token 标记。预 tokenize 时每篇文档末尾追加的 EOS，是后续所有「按文档」统计与 `doc_lens` 重建的依据。
- **数据配方（data mix / recipe）**：预训练语料不是单一来源，而是多个数据源（网页、书籍、代码、论文……）按一定比例混合。「配方」记录了用哪些源、各重复多少次（上采样），以及用哪个词表做了预 tokenize。

## 3. 本讲源码地图

| 文件 | 作用 |
| --- | --- |
| [scripts/prepare_memmap_dataset.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py) | 数据准备脚本：把 `json.gz` 文档流多进程 tokenize 成 memmap 数组（本讲主角） |
| [olmo/data/named_data_mixes.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/named_data_mixes.py) | 官方数据混合定义：一个大字典 `DATA_PATHS`，列出每个 mix 的全部 `.npy` 路径 |
| [olmo/tokenizer.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/tokenizer.py) | Tokenizer 封装（u2-l1 已详解），本讲只引用 `encode` / `add_special_tokens` 的行为 |
| [scripts/ladder.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/ladder.py) | `DATA_PATHS` 的消费方：把 mix 名字翻译成 `DataConfig.paths` |
| [configs/official-0425/OLMo2-1B-stage1.yaml](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml) | OLMo-2 官方配置：新一代配方直接把 `.npy` 的 URL 内联进 `data.paths` |
| [test_fixtures/c4-sample.01.json.gz](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/test_fixtures/c4-sample.01.json.gz) 等 3 个 | C4 小样本，本讲实践的原材料 |

## 4. 核心概念与源码讲解

### 4.1 数据准备脚本：输入格式与 CLI 总览

#### 4.1.1 概念说明

预训练的第一条工程铁律：**不要在训练时现场 tokenize**。训练的 dataloader 需要高速随机访问任意位置（shuffle 之后按 chunk 取样），如果每个样本都要从原始文本现算 token，IO 和 CPU 都会成为瓶颈。所以社区通行做法是「一次预 tokenize、落盘、复用」——`scripts/prepare_memmap_dataset.py` 就是 OLMo 仓库里承担这一步的工具。

它的输入约定写在模块文档字符串里：每个输入文件是 gzipped JSON lines，每行的 JSON 对象有一个 `text` 字符串字段代表一篇文档；输出是 memmap 数组文件。文档字符串还给出了官方自测命令：

```bash
python scripts/prepare_memmap_dataset.py test_fixtures/*.json.gz -o /tmp/out.npy
```

对应 [scripts/prepare_memmap_dataset.py:1-12](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L1-L12)，这段文档同时定义了输入格式契约和最小可运行示例。

需要注意：这个脚本现在**已被标记为弃用**（运行时会建议改用 [Dolma 工具包](https://github.com/allenai/dolma/blob/main/docs/tokenize.md) 的 tokenize 工具），但它仍是仓库内唯一完整演示「原始文本 → OLMo 训练数据」全流程的代码，也是理解 OLMo 数据格式的最好教材，所以本讲照讲不误。

#### 4.1.2 核心流程

`main()` 是一条清晰的装配流水线：

1. **弃用确认**：打印警告；除非加 `--ack-deprecated`，否则交互式询问是否继续（输入 `y` 才往下走）。
2. **打印配置**：把所有参数原样打一遍，方便留档复现。
3. **展开输入→输出映射**：调用 `make_source_and_target`，把每个 `src` 前缀递归展开成具体文件列表、用种子打乱，并生成一一对应的目标路径。
4. **构造 partial**：用 `functools.partial` 把除路径外的所有参数预先绑到 `fill_memmap` 上，避免 debug 模式和并行模式写两份调用出错。
5. **执行**：`--debug` 时单进程顺序跑；否则用 `ProcessPoolExecutor` 并行，每个「输入文件（组）→ 输出前缀」一个任务，并用 `rich` 进度条追踪。
6. **可选校验**：`--validate` 时重新编码全部原始数据，对账 token 总数、文档总数并检查 token id 合法性。

#### 4.1.3 源码精读

CLI 参数由 click 装饰器声明，几个关键默认值：

- [scripts/prepare_memmap_dataset.py:347-353](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L347-L353)——`--tokenizer` 默认为 `allenai/eleuther-ai-gpt-neox-20b-pii-special`（OLMo-1 系的 GPT-NeoX 词表，需要联网从 HF Hub 下载）；
- [scripts/prepare_memmap_dataset.py:354](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L354)——`--dtype` 默认 `uint16`，即每个 token 占 2 字节；
- [scripts/prepare_memmap_dataset.py:366-371](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L366-L371)——`--max-tokens` 默认 512M 个 token（约 1GB 的 uint16 文件），是单个输出文件的滚动阈值；
- [scripts/prepare_memmap_dataset.py:373-377](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L373-L377)——`--safe-mode/--fast-mode`（IO 策略，见 4.2）与 `--ack-deprecated`、`-j/--workers`。

弃用确认逻辑在 [scripts/prepare_memmap_dataset.py:395-405](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L395-L405)：没带 `--ack-deprecated` 就 `input()` 询问，非 `y` 直接返回。**这会影响自动化脚本**——想在管道里无人值守运行，必须加 `--ack-deprecated`。

partial 的构造在 [scripts/prepare_memmap_dataset.py:429-441](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L429-L441)；debug 与并行两条执行分支在 [scripts/prepare_memmap_dataset.py:445-463](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L445-L463)。并行分支里 worker 数取 `min(max_workers or os.cpu_count() or 1, len(exploded_src))`——注意 click 默认值 `1` 是假值，所以不传 `-j` 时实际用 CPU 核数。

`--validate` 的对账逻辑在 [scripts/prepare_memmap_dataset.py:468-491](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L468-L491)，值得读一遍：它重编全部原始数据统计 token/文档数，再逐一减去每个输出 memmap 的长度与 EOS 出现次数，两个差值必须为 0，并断言所有 token id 小于词表大小。这是「预 tokenize 无损」的官方证明方式。

最后，脚本的第三方依赖（click、smashed、msgspec）都声明在 `train` 可选依赖组里，见 [pyproject.toml:43-53](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/pyproject.toml#L43-L53)——所以实践前请确认已 `pip install -e ".[train]"`（或 `.[all]`）。

#### 4.1.4 代码实践

**实践目标**：熟悉 CLI 表面，为下一节的实跑做准备。

1. 在仓库根目录执行：

   ```bash
   python scripts/prepare_memmap_dataset.py --help
   ```

2. 对照 [scripts/prepare_memmap_dataset.py:333-393](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L333-L393) 的装饰器，把 `--help` 输出整理成一张参数表（参数名、默认值、含义）。
3. 思考并列出三个你未来最可能改动的参数（提示：`--tokenizer`、`--dtype`、`--max-tokens`）。

**需要观察的现象**：`--help` 直接打印用法说明并正常退出。

**预期结果**：`--help` 由 click 在进入 `main()` 函数体之前处理，因此不会触发弃用确认、不需要网络（此行为基于 click 的标准机制推断，待本地验证）。

#### 4.1.5 小练习与答案

**练习 1**：脚本为什么被弃用？官方推荐用什么替代？

**答案**：运行时会打印建议——改用 Dolma 工具包的 tokenization 工具（[scripts/prepare_memmap_dataset.py:396-399](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L396-L399) 给出了链接）。OLMo 主仓库的数据工程已迁移到专门的 Dolma 工具链。

**练习 2**：`uint16` 最多能编码多少个不同的 token id？什么情况下必须改用 `uint32`？

**答案**：uint16 无符号 16 位，上限 \(2^{16} = 65536\) 个不同取值。GPT-NeoX 系词表（约 5 万）放得下；Dolma2 词表规模约 20 万、超过上限，所以 OLMo-2 的官方配置用 `memmap_dtype: uint32`（见 [configs/official-0425/OLMo2-1B-stage1.yaml:240](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L240)），对应地预 tokenize 时也应传 `--dtype uint32`。

**练习 3**：`--validate` 做了哪三类检查？

**答案**：① token 总数对账（原始重编总数 − 各输出 memmap 长度之和 = 0）；② 文档总数对账（用 EOS 计数）；③ 合法性断言（每个 token id 都小于 `tokenizer.vocab_size`）。见 [scripts/prepare_memmap_dataset.py:482-489](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L482-L489)。

### 4.2 tokenize 流程：从 JSON 行到 token id 流

#### 4.2.1 概念说明

`tokenize_file` 是流水线的「单机单文件」内核：一个生成器，逐行读入、解码、判空、编码，把每篇文档产出一个 token id 列表。它身上有三个值得咀嚼的设计：

- **只解析需要的字段**：用 msgspec 结构体 `InputDocumentSpec`（只有 `text` 一个字段）解码，行里其他字段（C4 常带 url、timestamp 等）自动忽略——解码路径短，快；
- **文档即单元**：yield 的是「一篇文档的全部 token」，不跨文档累积，这让并行和断点都简单；
- **错误宽容**：某个文件中途解析失败只记 error 日志，不拖垮整个任务（[scripts/prepare_memmap_dataset.py:102-104](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L102-L104)）——处理 TB 级语料时，为个别坏行终止整个 job 不值得。

#### 4.2.2 核心流程

```
tokenize_file(tokenizer, path):
    打开输入流（两种模式二选一）
    for line in 输入流:
        row = msgspec 解码 line → InputDocumentSpec
        text = row.text.strip()
        if text 为空: 跳过          # 空文档不产出 token
        yield tokenizer.encode(text, add_special_tokens=True)   # 末尾补 EOS
```

两种 IO 模式：

- **fast mode（默认）**：`smashed` 库的 `stream_file_for_read` + `decompress_stream` 直接流式读取并解压。因为 smashed 的 `MultiPath` 支持 `s3://`、`gs://`、`http(s)://` 等远端协议，所以**输入可以直接是云端路径**，不必先下载。
- **safe mode**：先用 `cached_path` 把整个文件缓存到本地，再用标准库 `gzip.open` 解压。更保守，适合压缩流可能损坏或下载不完整的场景。

#### 4.2.3 源码精读

- [scripts/prepare_memmap_dataset.py:67-70](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L67-L70)：`InputDocumentSpec` msgspec 结构体，注释自述比内置 json 解码快近 5 倍，且能容忍字段缺失/多余。
- [scripts/prepare_memmap_dataset.py:86-92](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L86-L92)：safe/fast 两种打开方式的分支。
- [scripts/prepare_memmap_dataset.py:96-101](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L96-L101)：行循环。`if text := row.text.strip()` 一行完成「取字段 + 去首尾空白 + 空文档跳过」，然后 `tokenizer.encode(text, add_special_tokens=True)`。
- [scripts/prepare_memmap_dataset.py:106-107](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L106-L107)：safe mode 用完删除本地缓存，避免占满磁盘。

tokenizer 侧的行为（u2-l1 已详解，这里只取与本讲直接相关的两段）：

- [olmo/tokenizer.py:148-154](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/tokenizer.py#L148-L154)：`add_special_tokens`——末尾不是 EOS 就补一个。这就是每篇文档在 token 流里留下的唯一边界标记。
- [olmo/tokenizer.py:175-192](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/tokenizer.py#L175-L192)：`encode_batch`——截断目标会先减去特殊 token 数再截断，最后统一补特殊 token。

还有一个关键参数：`fill_memmap` 里创建 tokenizer 时传了 `truncate_to=None`（[scripts/prepare_memmap_dataset.py:244](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L244)）——**预 tokenize 阶段不做任何截断**，长文档原样保存；截断是训练侧 `MemMapDataset` 按 `chunk_size` 取样时的事（u2-l2）。两个阶段职责分明。

#### 4.2.4 代码实践

**实践目标**：亲眼确认「一行 JSON → 一个 token 序列（末尾带 EOS）」。

1. 写一小段脚本（**示例代码**，非项目原有）：

   ```python
   import sys, gzip, json
   from olmo import Tokenizer

   tok = Tokenizer.from_pretrained("allenai/eleuther-ai-gpt-neox-20b-pii-special", truncate_to=None)
   with gzip.open("test_fixtures/c4-sample.01.json.gz", "rt") as f:
       row = json.loads(f.readline())
   ids = tok.encode(row["text"], add_special_tokens=True)
   print("tokens:", len(ids))
   print("最后一个 id:", ids[-1], "== eos_token_id:", ids[-1] == tok.eos_token_id)
   print("decode 回来前 80 字:", tok.decode(ids)[:80])
   ```

2. 运行它，观察三个打印值。

**需要观察的现象**：末尾 token id 与 `eos_token_id` 相等；decode 出的文本与原始 `text` 开头一致。

**预期结果**：EOS id 应为 50279（该词表的约定 EOS，与 `ModelConfig.eos_token_id` 对齐）。此步需要联网下载 tokenizer，且我未在本环境运行，**待本地验证**。

#### 4.2.5 小练习与答案

**练习 1**：为什么 `fill_memmap` 里每个 worker 都要重新 `Tokenizer.from_pretrained`，而不是在 `main` 里建好传进去？

**答案**：因为 `Tokenizer` 封装了 Rust 实现的 HF `tokenizers.Tokenizer`，**不可 pickle**；`ProcessPoolExecutor.submit` 传参要序列化。代码注释原话是 "we need to make a new tokenizer here because it's not pickleable"（[scripts/prepare_memmap_dataset.py:243-244](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L243-L244)）。

**练习 2**：`add_special_tokens=True` 对下游意味着什么？`--validate` 怎么利用它？

**答案**：每篇文档末尾恰好一个 EOS。`--validate` 用「输出 memmap 中 EOS 的出现次数」当作文档数来对账（[scripts/prepare_memmap_dataset.py:485](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L485)），前提正是每篇文档恰好贡献一个 EOS。

**练习 3**：为什么预 tokenize 时不截断（`truncate_to=None`），而不是直接按模型的 `max_sequence_length` 截好？

**答案**：预 tokenize 的产物是「语料的忠实数字画像」，可能被不同 `chunk_size` 的配置反复使用；若在此截断会永久丢数据。训练时 `MemMapDataset` 自会按 `chunk_size` 重新切分，超长文档那时才被截断。

### 4.3 输出拼接：MemmapFile 与 fill_memmap

#### 4.3.1 概念说明

token 产生之后怎么落盘？朴素做法是边算边 append 到一个列表最后一次性保存——但 TB 级语料撑不起这种内存方案。`MemmapFile` 的做法是**预分配 + 顺序写 + 收尾裁剪**：

1. 进入上下文时，用 `np.memmap(mode="w+")` 按 `max_tokens`（默认 512M）预分配一个大文件——此时文件立刻占满磁盘配额（uint16 下约 1GB），但写入只是原地改字节，内存占用恒定；
2. token 流逐段写入；当前文件写满时，`write()` 把放不下的部分作为 `rest` 交还，调用方滚动开启下一个文件（文件名带递增序号）；
3. 收尾时把预分配文件**裁剪**到实际写入的 token 数——通过「改名成 `.tmp` → 按新长度建 memmap → 整段拷贝 → 删临时文件」实现；
4. 若输出路径是远端（s3/gs/http），先写本地临时文件，close 时再整体上传、删除临时文件。

一个数学关系贯穿始终：文件字节数 = token 数 × 每元素字节数，即

\[ \text{nbytes} = N_{\text{tokens}} \times \text{itemsize} \]

`--validate`、u2-l2 的 `MemMapDataset`、以及你自己做任何对账，用的都是这条等式。

#### 4.3.2 核心流程

`fill_memmap`（一个 worker 的完整工作循环）伪代码：

```
fill_memmap(tokenizer_id, path_or_paths, memmap_path, dtype, ...):
    np.random.seed(random_seed)                       # 保证 sample_rate 抽样可复现
    tokenizer = Tokenizer.from_pretrained(tokenizer_id, truncate_to=None)   # worker 内重建（不可 pickle）
    memmap = None; file_index = 0; total_tokens = 0

    token 流 = chain.from_iterable(                     # 把多文件、多轮重复拍平成一个流
        tokenize_file(path) for _ in range(repeat_sequence) for path in paths)

    for token_ids in token 流:
        if sample_rate < 1.0 and rand() > sample_rate: 跳过   # 按概率保留文档
        total_tokens += len(token_ids)
        rest = memmap.write(token_ids, flush=每1万行)   # 放不下时返回剩余
        if rest 不为空:
            关闭当前文件                                  # 触发裁剪/上传
            开新文件: f"{memmap_path}_{file_index:05d}.npy"
            file_index += 1
            把 rest 写进新文件
    关闭最后一个文件
    return total_tokens
```

`make_source_and_target`（拆任务的规则）：把每个 `src` 前缀递归展开成文件列表 → 去重 → 按种子打乱 → 可选按 `paths_per_worker` 分组 → 生成一一对应的目标前缀 `{output}/{i:0N位}`，其中位数 N 由文件总数决定。

#### 4.3.3 源码精读

- [scripts/prepare_memmap_dataset.py:110-113](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L110-L113)：`MemmapFile` 类与 `DEFAULT_MAX_TOKENS = 512 * 1024 * 1024`（512M token）。
- [scripts/prepare_memmap_dataset.py:141-165](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L141-L165)：`write()`。核心是 [L153-L157](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L153-L157) 的溢出切分——写入会超出 `max_tokens` 时只写满剩余空间，多余部分作为 `rest` 返回给调用方滚动到新文件。
- [scripts/prepare_memmap_dataset.py:167-184](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L167-L184)：`__enter__`。本地路径直接建目录（L175），远端路径先 `NamedTemporaryFile` 建临时文件（L177-L179）；随后 [L181](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L181) 以 `mode="w+"` 预分配 `shape=(max_tokens,)` 的 memmap。
- [scripts/prepare_memmap_dataset.py:190-223](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L190-L223)：`close()`。[L199-L210](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L199-L210) 是裁剪三部曲（rename → 按实际长度新建并拷贝 → 删临时），[L212-L217](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L212-L217) 是远端上传。
- [scripts/prepare_memmap_dataset.py:226-264](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L226-L264)：`fill_memmap` 开头——设随机种子、worker 内重建 tokenizer、`itertools.chain.from_iterable` 把「`repeat_sequence` 轮 × 多个路径」拍平成单一 token 流。
- [scripts/prepare_memmap_dataset.py:265-292](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L265-L292)：主循环——L267-L268 按 `sample_rate` 抽样（`rand() > sample_rate` 即丢弃，故每篇文档保留概率为 `sample_rate`）；L271 每 1 万行 flush 一次提升稳定性；L278-L292 处理 `rest`：关闭旧文件、以 [L285](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L285) 的 `{memmap_path}_{file_index:05d}.npy` 命名滚动新文件。
- [scripts/prepare_memmap_dataset.py:300-330](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L300-L330)：`make_source_and_target`。[L311](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L311) 递归列举并去重，[L315](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L315) 按种子打乱，[L317-L325](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L317-L325) 按 `paths_per_worker` 分组，[L328](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L328) 生成目标前缀——**注意 `output` 在这里被当成目录**：`f'{output.rstrip("/")}/{i:0{digits}d}'`。所以文档字符串示例的 `-o /tmp/out.npy` 实际产出的是 `/tmp/out.npy/0_00000.npy`、`/tmp/out.npy/1_00000.npy`……（3 个输入文件 → 3 个编号目录项）。

#### 4.3.4 代码实践

**实践目标**：用最小代价亲眼看到「文件滚动」和「收尾裁剪」。

1. `scripts/` 不是包，但可以直接加进 `sys.path` 导入脚本里的类。写一小段脚本（**示例代码**，非项目原有；可在仓库根目录运行）：

   ```python
   import sys, os
   sys.path.insert(0, "scripts")
   from prepare_memmap_dataset import MemmapFile
   import numpy as np

   tokens = list(range(10))            # 假装是一篇 10 token 的"文档"
   with MemmapFile("/tmp/mini.npy", np.dtype("uint16"), max_tokens=4) as m1:
       rest = m1.write(tokens)          # 只装得下 4 个
       print("第一文件装下:", len(m1), "剩余:", rest)
   with MemmapFile("/tmp/mini_2.npy", np.dtype("uint16"), max_tokens=4) as m2:
       rest2 = m2.write(rest)
       print("第二文件装下:", len(m2), "剩余:", rest2)

   for p in ("/tmp/mini.npy", "/tmp/mini_2.npy"):
       mm = np.memmap(p, dtype=np.uint16, mode="r")
       print(p, "字节数:", os.path.getsize(p), "token 数:", len(mm), "内容:", list(mm))
   ```

2. 运行并对照输出。

**需要观察的现象**：第一个文件只写入 4 个 token，`rest` 是剩下的 6 个；第二文件写入 6 个；两个文件字节数分别是 8 和 12（token 数 × 2）——预分配的 4×2=8 字节之外的空位已被裁掉。

**预期结果**：`/tmp/mini.npy` 内容为 `[0, 1, 2, 3]`，`/tmp/mini_2.npy` 为 `[4, 5, 6, 7, 8, 9]`。此示例直接调用项目代码、不依赖网络，逻辑上可确定，但我未在本环境运行，**待本地验证**。

#### 4.3.5 小练习与答案

**练习 1**：一篇很长的文档正好跨越文件滚动边界，会发生什么？会破坏语义吗？

**答案**：`write()` 在 [L153-L157](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L153-L157) 把它切成两段，前段进当前文件、`rest` 进新文件。文档被物理劈开，但**全局 token 顺序不变**——训练时 `MemMapDataset` 把多个文件按声明顺序拼成一条连续 token 河来索引，语言建模的流式语义不受影响。

**练习 2**：为什么先预分配 512M 再裁剪，而不是动态增长？

**答案**：memmap 必须在创建时确定 shape；写入前不知道总 token 数，动态增长意味着反复「分配新文件-拷贝-删除」。预分配是 O(1) 开销的顺序写，裁剪只在 close 时发生一次。

**练习 3**：文档字符串示例 `-o /tmp/out.npy` 运行后产物到底在哪里？

**答案**：`make_source_and_target` 把 `output` 当目录拼成 `/tmp/out.npy/0`、`/tmp/out.npy/1`……再由 `fill_memmap` 追加 `_00000.npy`，即产物为 `/tmp/out.npy/0_00000.npy` 等（见 [L328](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L328) 与 [L285](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/prepare_memmap_dataset.py#L285)）。`/tmp/out.npy` 本身会成为一个目录，这是初学者最容易踩的坑。

### 4.4 数据配方：named_data_mixes 与官方数据混合

#### 4.4.1 概念说明

单个人自己准备数据时，一个 `json.gz` 集合就够了；官方训练几 TB 语料时，「用了哪些源、各占多少」本身就是一项要公开的科研成果（OLMo 的卖点之一就是配方全开源）。仓库里用两种形态承载配方：

- **旧形态（OLMo-1 时代）**：[olmo/data/named_data_mixes.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/named_data_mixes.py) 把每个 mix 固化为一个纯 Python 字典 `DATA_PATHS`：mix 名 → `.npy` 路径列表。**配比直接用「路径在列表里出现几次」表达**——出现两次就是 2 倍上采样。
- **新形态（OLMo-2 时代）**：mix（如 OLMo-mix-1124、Dolmino-mix-1124）的数据集卡片发布在 HuggingFace（[README.md:47-49](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/README.md#L47-L49)），而预 tokenize 好的 `.npy` 的 URL 直接内联在官方训练配置的 `data.paths` 里（如 [configs/official-0425/OLMo2-1B-stage1.yaml:246-289](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L246-L289)，指向 `http://olmo-data.org/preprocessed/...`）。

两种形态殊途同归：最终都是一串 `.npy` 路径填进 `DataConfig.paths`，交给 `MemMapDataset`。

#### 4.4.2 核心流程

旧形态的引用链路：

```
scripts/ladder.py (--data <mix 名>)
    → named_data_mixes.DATA_PATHS[args.data]           # 取出相对路径列表
    → f"{read_location}/{path}" 逐条拼前缀             # read_location 是存储根（本地或 S3）
    → DataConfig(paths=[...])                          # 见 ladder.py:297-305
    → Trainer 构建训练 dataloader 时被 MemMapDataset 消费（u1-l3 已见过这一步）
```

路径命名有一条重要规律：`preprocessed/<数据集名>/<分词器名>/part-XX-XXXXX.npy`——**词表名写在路径里**。因为 token id 的语义完全绑定词表，不同词表预 tokenize 的 `.npy` 不能混用；路径自带词表名是最朴素的防呆设计。

#### 4.4.3 源码精读

`DATA_PATHS` 的整体结构（[olmo/data/named_data_mixes.py:1](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/named_data_mixes.py#L1) 起，[L3249](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/named_data_mixes.py#L3249) 止）只有三个 key：

| mix 名 | 起始行 | 用的分词器（写在路径里） |
| --- | --- | --- |
| `dolma17_flan_sep_rulebased` | [L2](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/named_data_mixes.py#L2) | `gpt-neox-olmo-dolma-v1_5` |
| `dolma17` | [L1059](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/named_data_mixes.py#L1059) | `gpt-neox-olmo-dolma-v1_5` |
| `olmoe-mix-0924` | [L2118](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/named_data_mixes.py#L2118) | `dolma2-tokenizer` |

`dolma17` 段内部用注释分四组管理数据源（和第一段 mix 同构）——NON WEB DATA（书籍、论文、Wiki 等，[L1060-L1061](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/named_data_mixes.py#L1060-L1061) 起）、CODE、WEB HIGH QUALITY、WEB REST，每组内再列具体来源与规模注释（如 [L1061-L1064](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/named_data_mixes.py#L1061-L1064) 的 GUTENBERG BOOKS 5.256 GT）。

上采样的表达方式见 [olmo/data/named_data_mixes.py:1092-1096](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/named_data_mixes.py#L1092-L1096)：注释明说 "repeated twice to up-sample"，随后 wiki 的 `part-0`、`part-1` 两个文件**原样重复出现两遍**。配比就是出现次数。

`olmoe-mix-0924` 段（OLMoE 模型的配方）数据源类型一目了然：ProofPile 2 的 Algebraic Stack（[L2119](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/named_data_mixes.py#L2119)）、arXiv（[L2136](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/named_data_mixes.py#L2136)）、Open Web Math（[L2157](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/named_data_mixes.py#L2157)）、Pes2o（[L2171](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/named_data_mixes.py#L2171)）、Starcoder（[L2198](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/named_data_mixes.py#L2198)）、DCLM（[L2299](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/named_data_mixes.py#L2299)）、Wikipedia（[L3245](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/named_data_mixes.py#L3245)）。

消费方是 `scripts/ladder.py`：[L38](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/ladder.py#L38) 导入 `named_data_mixes`，[L304](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/ladder.py#L304) 把 `DATA_PATHS[args.data]` 逐条拼上 `read_location` 前缀构造 `DataConfig.paths`；`--data` 是 `dump`/`train` 子命令的必填参数（[L421](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/scripts/ladder.py#L421)）。

新形态见 [configs/official-0425/OLMo2-1B-stage1.yaml:232-246](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L232-L246)：`data` 段设置 `memmap_dtype: uint32`（Dolma2 大词表）和 `instance_filter`（u2-l2 讲过的重复序列过滤），`paths` 从 [L248](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L248) 起直接内联 `http://olmo-data.org/preprocessed/...` 的 URL——注意其目录结构与 `olmoe-mix-0924` 里的相对路径完全同构（同样的 `preprocessed/proof-pile-2/v0_decontaminated/...`），只是写进了 YAML 而非 Python 常量。

#### 4.4.4 代码实践

**实践目标**：完成本讲规格要求——找出一个数据混合常量并列出其数据源类型。

1. 打开 [olmo/data/named_data_mixes.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/named_data_mixes.py)，跳到 [L2118](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/named_data_mixes.py#L2118) 的 `"olmoe-mix-0924"`。
2. 只看注释行，列出它包含的数据源类型（对照 4.4.3 的行号）。
3. 用一条只读命令统计这个 mix 的文件数与去重后文件数（在仓库根目录执行）：

   ```bash
   python -I -c "from olmo.data.named_data_mixes import DATA_PATHS; \
   m = DATA_PATHS['olmoe-mix-0924']; \
   print('路径条数:', len(m), '去重后:', len(set(m)))"
   ```

4. 对比 [configs/official-0425/OLMo2-1B-stage1.yaml:248](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L248) 的 URL 前缀，验证「YAML 内联路径与 Python 常量路径同构」这一结论。

**需要观察的现象**：步骤 3 打印两个数字；若 mix 里有上采样，两者会不相等（`dolma17` 就不相等，wiki 重复了两遍；`olmoe-mix-0924` 的去重结果待本地验证）。

**预期结果**：`olmoe-mix-0924` 至少包含 6 类数据源：ProofPile 2（数学/代码证明类，含 Algebraic Stack、arXiv、Open Web Math 三个子集）、Pes2o（STEM 论文）、Starcoder（代码）、DCLM（网页）、Wikipedia。

#### 4.4.5 小练习与答案

**练习 1**：在这个体系里，「把 Wikipedia 的权重提高一倍」是怎么实现的？

**答案**：让 wiki 的两个 `.npy` 路径在列表里重复出现两遍——见 [L1092-L1096](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/named_data_mixes.py#L1092-L1096)，注释写明 "repeated twice to up-sample"。同一文件被 `MemMapDataset` 引用两次即可重复读取（多文件按 `offsets` 拼接索引，u2-l2）。

**练习 2**：为什么把词表名写进 `.npy` 的路径里（如 `.../gpt-neox-olmo-dolma-v1_5/part-00-00000.npy`）？

**答案**：token id 与词表一一对应，不同词表预 tokenize 的数组不可比。路径自带词表名，一眼就能防止「A 词表的数组喂给 B 词表的模型」这类事故。模型侧 `vocab_size` 校验（u2-l1 的 `from_train_config` 检查）是第二道防线。

**练习 3**：`olmo-mix-1124` / `dolmino-mix-1124`（OLMo-2 两阶段配方）定义在这个文件的 `DATA_PATHS` 里吗？

**答案**：不在。`DATA_PATHS` 只含 `dolma17_flan_sep_rulebased`、`dolma17`、`olmoe-mix-0924` 三个 key。OLMo-2 的配方以 HuggingFace 数据集卡片形式发布（[README.md:47-49](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/README.md#L47-L49)），对应的预 tokenize URL 直接内联在各官方配置的 `data.paths`（[configs/official-0425/OLMo2-1B-stage1.yaml:246](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/configs/official-0425/OLMo2-1B-stage1.yaml#L246) 起）。顺带说明：本讲大纲中提到的 "dolmino、olmo-mix" 即指这两个 OLMo-2 配方，它们在仓库里的载体是配置文件与 HF 数据集页，而非 `named_data_mixes.py`。

## 5. 综合实践

**任务**：把 `test_fixtures/` 的 3 个 C4 样本走完整条流水线：原始文本 → token 数组 → 训练实例，完成 u2-l2 与本讲的闭环。

**步骤**：

1. **环境**：确认依赖已装齐（click、msgspec、smashed 属于 `train` extras）：

   ```bash
   pip install -e ".[train]"
   ```

2. **预 tokenize**（需要联网下载默认 tokenizer）：

   ```bash
   python scripts/prepare_memmap_dataset.py test_fixtures/*.json.gz -o /tmp/out.npy --ack-deprecated
   ```

   不加 `--ack-deprecated` 时会交互式询问，输入 `y` 亦可。

3. **验证产物**（**示例代码**）：

   ```python
   import os, glob
   import numpy as np

   total_tokens = 0
   for p in sorted(glob.glob("/tmp/out.npy/*_*.npy")):
       mm = np.memmap(p, dtype=np.uint16, mode="r")
       total_tokens += len(mm)
       assert os.path.getsize(p) == len(mm) * 2, f"{p}: 文件大小与 token 数不一致!"
       print(p, "tokens:", len(mm))
   print("合计 token 数:", total_tokens)
   ```

   对照脚本结束时日志打印的 `Total tokens written`，两者应相等——这正是 `--validate` 用同样的等式 \( \text{字节数} = \text{token 数} \times 2 \) 做的对账。

4. **喂给 MemMapDataset**（把流水线接到 u2-l2）：

   ```python
   from olmo.data import MemMapDataset

   ds = MemMapDataset(
       *[f"/tmp/out.npy/{i}_00000.npy" for i in range(3)],
       chunk_size=64,
       memmap_dtype=np.uint16,
   )
   print("训练实例数:", len(ds))
   sample = ds[0]
   print("第一个实例的 input_ids 长度:", len(sample["input_ids"]))
   ```

   `chunk_size=64` 时实例数应约为「总 token 数 // 64」（余数丢弃，u2-l2 的 \(\lfloor N/C \rfloor\) 规则）。

**预期结果**：

- `/tmp/out.npy` 是目录，内含 `0_00000.npy`、`1_00000.npy`、`2_00000.npy` 三个文件（3 个输入文件 → 3 个 worker 任务，每个文件远小于 512M 所以不发生滚动）；
- 每个文件字节数 = token 数 × 2；
- `MemMapDataset` 能正常取样。fixture 样本很小，实际数值**待本地验证**。

**踩坑清单**（来自前文源码分析）：

- `-o` 参数是目录前缀，产物藏在 `/tmp/out.npy/0_00000.npy` 这样的路径里（4.3 练习 3）；
- 弃用确认是交互式的，自动化请加 `--ack-deprecated`（4.1）；
- 默认 tokenizer 从 HF Hub 下载，需要网络（4.2）；
- 读回必须用 `np.memmap` 裸读，不能用 `np.load`（u2-l2 的格式头结论）。

## 6. 本讲小结

- **一次预 tokenize、永久复用**：训练前用 `scripts/prepare_memmap_dataset.py` 把 `json.gz`（每行一个带 `text` 字段的 JSON）变成裸 token 数组；`MemMapDataset` 只认这种数组，这是 u2-l2 与本讲的接口。
- **tokenize 流水线三件套**：`tokenize_file`（msgspec 解码 + 跳过空文档 + `encode(add_special_tokens=True)` 逐文档产 token）、`MemmapFile`（预分配 memmap、溢出滚动、收尾裁剪、远端先落临时文件再上传）、`fill_memmap`（worker 内重建不可 pickle 的 tokenizer、`sample_rate` 抽样、`repeat_sequence` 重复）。
- **EOS 是唯一的文档边界**：预 tokenize 时每篇文档末尾补一个 EOS，`--validate` 靠它对账文档数，`generate_doc_lengths` 靠它重建文档长度。
- **职责分离**：预 tokenize 不截断（`truncate_to=None`），截断是训练侧 `MemMapDataset` 按 `chunk_size` 切分时的事。
- **配方的两种形态**：旧形态是 `named_data_mixes.DATA_PATHS` 里的纯 Python 路径列表（配比 = 路径重复次数），由 `scripts/ladder.py` 拼前缀消费；新形态（OLMo-2）把预 tokenize URL 直接内联进官方配置的 `data.paths`，配方本体发布在 HuggingFace 数据集卡片。
- **路径自带词表名**是防呆设计：token id 绑定词表，混用不同词表的 `.npy` 是事故。

## 7. 下一步学习建议

本讲结束在「`.npy` 文件已就位」。下一讲 **u2-l4（IterableDataset 与分布式数据加载）** 将回答：这些文件如何被确定性打乱、如何按 `rank`/`world_size` 切分给多张卡、训练中断后如何从同一位置续读。建议提前浏览 [olmo/data/iterable_dataset.py](https://github.com/allenai/OLMo/blob/090253dac6688f2532509daa7aa2eb5fae50e956/olmo/data/iterable_dataset.py) 中 `start_index` 与 `work_dir` 相关逻辑。若你想更深入数据生态，可顺带阅读 `scripts/ladder.py` 的 `train` 子命令全貌，以及 HuggingFace 上 `allenai/OLMo-mix-1124` 与 `allenai/Dolmino-mix-1124` 两个数据集卡片，体会「配置文件里的 URL 列表 ↔ 数据集卡片里的配方说明」如何互为印证。
