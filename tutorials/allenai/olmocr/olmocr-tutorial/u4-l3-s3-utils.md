# S3 工具函数：路径、glob 与 zstd 索引

> 代码版本：`f7cfe4c` ｜ 关键文件：`olmocr/s3_utils.py`（409 行）、`olmocr/work_queue.py`（473 行）

## 1. 本讲目标

学完本讲，你应该能够：

1. 说出 `parse_s3_path` 如何把 `s3://bucket/key` 拆成 `(bucket, key)`，以及为什么它同时接受 `gs://` 和 `weka://`——"S3"在这里是一种协议而不只是一家服务。
2. 画出 `expand_s3_glob` 的两段式结构（S3 端前缀列举 + Python 客户端 `fnmatch` 匹配），并解释"对象存储没有真正的文件夹"对 glob 实现的约束。
3. 描述 `get_s3_bytes` 的三类分支（本地回退 / Range 分段 / 整体读取），并推导 `get_s3_bytes_with_backoff` 的指数退避曲线：默认 8 次尝试、累计睡眠仅约 255 秒。
4. 手工写出 `work_index_list.csv.zstd` 的字节格式（UTF-8 CSV 文本层 + zstd 压缩层），解释 `download_zstd_csv` / `upload_zstd_csv` 的对称读写，以及"首次运行时索引不存在"如何被优雅处理。
5. 说明 `download_directory` 如何在 Weka / GCS / S3 三种存储之间做多源容错与 MD5/ETag 增量同步，把 30GB 级模型权重拉到本地。

## 2. 前置知识

### 2.1 对象存储：一张没有文件夹的键值表

S3（Simple Storage Service）把世界简化成一张巨大的键值表：

- **bucket（桶）**：顶层容器，名字全局唯一，相当于"数据库"。
- **key（键）**：桶内对象的唯一标识，是一个**任意字符串**，例如 `pdfs/2024/paper.pdf`。
- **object（对象）**：key 所指代的字节流，附带元数据（大小、最后修改时间、ETag 等）。

关键直觉：**S3 没有"文件夹"**。`pdfs/2024/paper.pdf` 里的 `/` 只是 key 字符串中的一个普通字符。所谓"目录"，是人类对 key 前缀的想象。这个事实直接决定了本讲 glob 实现的方式（见 4.1）。

**ETag**：对象的版本指纹。普通上传时它就是内容 MD5 的十六进制（外面包一对引号）；分段上传（multipart）时形如 `"md5-19"`，不再是纯 MD5。本讲会在 4.5 的增量下载中再次用到它。

另一个关键直觉：**S3 也是一种协议**。Weka（AI2 内部的高性能文件系统）、MinIO 等都实现了 S3 兼容 API——只要换个 `endpoint_url`，用同一套 boto3 客户端就能访问。olmOCR 用一个 `weka://` 前缀指代这类"说 S3 方言"的存储。

### 2.2 boto3 与 botocore

`boto3` 是 AWS 的官方 Python SDK。本讲只涉及它的资源客户端 `boto3.client("s3")` 的四个动词：

| 方法 | 作用 | 对象不存在时的错误码 |
|---|---|---|
| `head_object` | 只取元数据（不下载内容） | `"404"` |
| `get_object` | 取元数据 + 字节流 | `"NoSuchKey"` |
| `put_object` | 写一个对象 | — |
| `list_objects_v2` | 按前缀分页列举 key | 返回空页 |

注意 head 与 get 的**错误码字符串不同**，olmOCR 源码里两处都对应得清清楚楚。

### 2.3 urlparse：把 URI 拆成零件

Python 标准库 `urllib.parse.urlparse` 把 `scheme://netloc/path?query#fragment` 拆成结构化字段。对 `s3://mybucket/prefix/file.pdf` 来说：`netloc = "mybucket"`（网络位置→桶名），`path = "/prefix/file.pdf"`（路径→key，需要去掉开头的 `/`）。

### 2.4 glob 与 fnmatch：两种"通配符"

- **shell 的 glob**（你在终端敲的 `ls pdfs/*.pdf`）：`*` 不跨越 `/`。
- **Python 的 `glob.fnmatch.fnmatch`**（olmocr 用的正是它）：`*` 翻译成正则 `.*`，**会跨越 `/`**。

这个差异是 4.1 节的一个彩蛋，也是使用 `expand_s3_glob` 时最容易踩的认知坑。

### 2.5 HTTP Range 请求

HTTP 协议允许客户端在 `Range` 头里声明"我只要字节流的某一段"：

- `Range: bytes=0-499`：第 0～499 字节（共 500 字节）。
- `Range: bytes=100-`：从第 100 字节到结尾。
- `Range: bytes=-100`：最后 100 字节。

S3 的 `get_object` 原生支持 Range。对超大文件（比如只读 PDF 头 8 个字节验证 `%PDF-` 魔数）非常有用，能省下整文件下载。

### 2.6 zstd 压缩

zstd（Zstandard）是 Facebook 开源的压缩算法，压缩比接近 gzip，但压缩/解压速度高一个数量级，特别适合"偶尔写一次、反复整体读"的文件。Python 绑定为 `zstandard` 包——它是 `pip install olmocr` 的**核心依赖**（[pyproject.toml:37](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/pyproject.toml#L37)），轻量安装就有。

一个有用的细节：`zstandard` 的 `ZstdCompressor().compress()` 默认把原始内容大小写进 zstd **帧头**，因此对端可以用 `ZstdDecompressor().decompress()` 一次性全量还原。若你拿到的帧头缺少内容大小（某些流式/命令行压缩的产物），一次性 `decompress()` 会失败，需要改用流式读取（`stream_reader`）。本讲实践全部使用库内 `compress()`，不会遇到该问题。

### 2.7 指数退避：复习与推广

在 u2-l6 与 u2-l7 中你已经见过 olmOCR 流水线的指数退避：失败后不立刻重试，而是等待一个**随失败次数指数增长**的时间。通用形式为

\[ w_k = b^k \quad (k = 0, 1, 2, \dots) \]

其中 \( b \) 是基数（base），\( k \) 是已失败次数。总等待时长是等比数列求和：

\[ T = \sum_{k=0}^{n-1} b^k = \frac{b^n - 1}{b - 1} \]

本讲会精确计算两条不同的退避曲线，并解释为什么同一份代码里会同时存在"温和退避"和"激进退避"。

### 2.8 与前面讲义的衔接

- **u3-l1**：WorkQueue 的生命周期（populate / initialize / get_work / mark_done）与"整文件覆盖写"的幂等语义。
- **u3-l2**：LocalBackend（本地文件）与 S3Backend（对象存储）如何用同一套八个原语实现锁与 done flag。
- **本讲往下钻一层**：后端之下，字节究竟以什么格式存、路径怎么解析、下载失败了怎么退避。你可以把本讲理解为 u3 的"地基检验"。
- **u2-l1** 的 `asyncio.to_thread` 知识也会用到：阻塞的 boto3 调用如何安全进入事件循环。

## 3. 本讲源码地图

本讲的主角是 [olmocr/s3_utils.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py)——整个仓库里所有"和云存储打交道"的底层函数都住在这里，消费者是 pipeline 与 work_queue。

| 函数 | 位置 | 职责 | 主要调用方 |
|---|---|---|---|
| `parse_s3_path` | [s3_utils.py:26-33](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L26-L33) | 把 `s3://bucket/key` 拆成 `(bucket, key)` | 全仓库最广：pipeline、work_queue、filter、viewer、train |
| `expand_s3_glob` | [s3_utils.py:36-84](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L36-L84) | 展开 S3 通配符路径 | pipeline 输入收集与 stats、work_queue 的 done flags |
| `get_s3_bytes` | [s3_utils.py:87-122](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L87-L122) | 读一个路径的字节（本地回退 + Range 分段） | `download_zstd_csv`、pipeline stats、viewer |
| `get_s3_bytes_with_backoff` | [s3_utils.py:125-148](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L125-L148) | 带指数退避的下载 | pipeline 的 worker 热路径 |
| `put_s3_bytes` | [s3_utils.py:151-154](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L151-L154) | 写一个对象 | `upload_zstd_csv` |
| `download_zstd_csv` / `upload_zstd_csv` | [s3_utils.py:163-184](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L163-L184) | zstd CSV 索引读写 | work_queue 的 S3Backend、pipeline 的 --stats |
| `download_directory`（及 `download_dir_from_storage`） | [s3_utils.py:199-354](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L199-L354) | 跨 Weka/GCS/S3 的模型目录下载 | pipeline 模型准备、训练脚本 |
| `parse_custom_id` | [s3_utils.py:157-160](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L157-L160) | 拆解 `路径-页码` 形式的自定义 ID | 仓库内当前无调用方（休眠工具） |
| `is_running_on_gcp` | [s3_utils.py:187-196](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L187-L196) | 探测 GCP 元数据服务器 | 仓库内当前无调用方（休眠工具） |

> **踩坑提示**：`s3_utils.py` 顶层导入了 `google.cloud.storage` 与 `tqdm`（[s3_utils.py:19-20](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L19-L20)），但 [pyproject.toml:22-40](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/pyproject.toml#L22-L40) 的核心依赖表并未显式列出这两个包。如果你在极简环境里 `from olmocr.s3_utils import ...` 报 `ModuleNotFoundError`，先 `pip install google-cloud-storage tqdm` 再继续（它们通常已被其他包间接带上，但别赌运气）。

消费端是 [olmocr/work_queue.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/work_queue.py)——u3-l2 讲过的两种 Backend 在这里落地为对 s3_utils 的调用；pipeline.py 则在输入收集（`--pdfs`）、worker 下载 PDF、模型准备、`--stats` 统计四处消费它。

## 4. 核心概念与源码讲解

### 4.1 统一的路径语言：parse_s3_path 与 expand_s3_glob

#### 4.1.1 概念说明

olmOCR 的所有配置（workspace、PDF 输入、模型路径）都是**字符串**。一个字符串既可能是本地路径 `./local.pdf`，也可能是云上资源 `s3://bucket/pdfs/a.pdf`。要让同一套代码同时处理两者，就必须先回答："这个字符串指到哪里去？"

`parse_s3_path` 是全仓库唯一的"翻译关"：把云路径 URI 拆成 boto3 需要的 `(bucket, key)` 二元组。它接受三种前缀——`s3://`、`gs://`（Google Cloud Storage）、`weka://`（AI2 的 S3 兼容文件系统）——因为"bucket + key"的心智模型对三者通用（u3-l2 讲过，S3Backend 与 pipeline 都靠前缀字符串分流本地/云）。

`expand_s3_glob` 解决另一个问题：`--pdfs s3://bucket/pdfs/*.pdf` 里的 `*.pdf` 怎么展开成具体对象列表？由于 S3 是扁平键值表、**没有真正的文件夹**，服务端不可能"递归列目录"，只能按前缀列举。于是函数只能采用两段式：

1. **服务端**：取模式中第一个通配符之前的固定部分作为前缀，`list_objects_v2` 分页列举该前缀下的所有 key。
2. **客户端**：用 Python 的 `glob.fnmatch.fnmatch` 逐个检查每个 key 是否匹配完整模式。

三个容易忽略的事实：

- **`expand_s3_glob` 只支持 `s3://`**（[s3_utils.py:43-44](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L43-L44) 要求 `scheme.startswith("s3")`）。GCS 与 Weka 的"列举"走的是别的路径（见 4.5）。路径语言层面三 scheme 统一，枚举层面只有真 S3。
- **`?` 不被支持**，源码注释写明原因：`?` 与 URL 查询参数冲突（会被 `urlparse` 当成 query 切走）。
- **fnmatch 的 `*` 会跨越 `/`**（2.4 节）：模式 `pdfs/*.pdf` 也会命中 `pdfs/2024/x.pdf` 这样的深层 key。这与 shell 直觉相反，实践中往往反而是"意外的福利"。

#### 4.1.2 核心流程

```text
expand_s3_glob(s3_client, s3_glob)
│
├─ scheme 不是 s3:// → ValueError
│
├─ 模式含 * / [ / ] ？ ──────────────【通配符分支】
│   ├─ first_wildcard = 三个通配符中最早出现的位置
│   ├─ prefix = 模式中通配符之前的固定部分
│   ├─ list_objects_v2 按 prefix 分页列举所有 key
│   └─ 对每个 key 做 fnmatch(key, 完整模式)
│       命中 → matched[f"s3://{bucket}/{key}"] = ETag（去掉引号）
│   └─ 返回 {完整路径: etag} 字典（可为空）
│
└─ 不含通配符 ──────────────────────【单文件分支】
    ├─ head_object 探测
    │   ├─ 成功且 ContentType == "application/x-directory"
    │   │     → ValueError：这是一个文件夹，请改用通配符
    │   └─ 成功（普通文件）→ 返回 {路径: etag}
    └─ ClientError 404 →
        ├─ 用 "路径/" 作为前缀再列举一次
        │   有对象 → ValueError：这是文件夹，请改用通配符
        │   没对象 → ValueError：路径不存在，检查拼写或加通配符
```

#### 4.1.3 源码精读

**翻译关**。`parse_s3_path` 先做前缀白名单校验，再用 `urlparse` 拆零件：`netloc` 就是 bucket，`path` 去掉开头的 `/` 就是 key——[olmocr/s3_utils.py:26-33](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L26-L33)：

```python
def parse_s3_path(s3_path: str) -> tuple[str, str]:
    if not (s3_path.startswith("s3://") or s3_path.startswith("gs://") or s3_path.startswith("weka://")):
        raise ValueError("s3_path must start with s3://, gs://, or weka://")
    parsed = urlparse(s3_path)
    bucket = parsed.netloc
    key = parsed.path.lstrip("/")
    return bucket, key
```

十行不到的纯字符串手术，不碰网络、不验真伪。`s3://bucket`（无 key）会返回 `("bucket", "")`——是否合法由调用方语境决定。

**通配符分支**：[olmocr/s3_utils.py:51-63](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L51-L63) 先定位第一个通配符，取其前的固定前缀，`paginator` 分页列举（一页最多 1000 个 key，必须分页），再在客户端做 `fnmatch` 过滤：

```python
first_wildcard = min((raw_path.index(wc) for wc in ["*", "[", "]"] if wc in raw_path))
prefix = raw_path[:first_wildcard]

paginator = s3_client.get_paginator("list_objects_v2")
matched = {}
for page in paginator.paginate(Bucket=bucket, Prefix=prefix):
    for obj in page.get("Contents", []):
        key = obj["Key"]
        if glob.fnmatch.fnmatch(key, raw_path):
            matched[f"s3://{bucket}/{key}"] = obj["ETag"].strip('"')
```

注意返回值是**路径 → ETag** 的字典。olmOCR 的现有调用方（pipeline 输入收集、work_queue 的 done flag 扫描）几乎都只取键集合（`set(expand_s3_glob(...))`），ETag 属于"顺手带回"的校验材料。

**单文件分支**：[olmocr/s3_utils.py:65-84](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L65-L84) 用 `head_object` 探测。两种"它不是文件"的情况都被翻译成**带修复建议的报错**——提示用户把 `s3://bucket/pdfs/` 改写成 `s3://bucket/pdfs/*.pdf`：

```python
resp = s3_client.head_object(Bucket=bucket, Key=raw_path)
if resp["ContentType"] == "application/x-directory":
    raise ValueError(f"'{s3_glob}' appears to be a folder. ...")
```

对象不存在时（`head_object` 的错误码字符串是 `"404"`，不是 `"NoSuchKey"`），还会用"路径 + /"作为前缀再列举一次，区分"你给的是个文件夹"与"你给的根本不存在"。

**真实调用链**（三处，覆盖三个不同消费场景）：

1. **输入收集**：`--pdfs s3://...` 逐个展开成具体 PDF/tarball 集合——[olmocr/pipeline.py:1339-1345](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L1339-L1345)（u2-l2 讲过这条链）。
2. **done flags 扫描**：S3Backend 用 `workspace/done_flags/*.flag` 枚举已完成的工作项——[olmocr/work_queue.py:407-416](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/work_queue.py#L407-L416)（u3-l2 讲过 done flag，本讲补充了它"怎么被枚举出来"）。
3. **产出统计**：`--stats` 短路分支用 `workspace/results/*.jsonl` 数完成量——[olmocr/pipeline.py:1105-1113](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L1105-L1113)。

#### 4.1.4 代码实践

**实践目标**：不用任何云凭证，验证 `parse_s3_path` 的拆分规则，并用"假桶"复现 `expand_s3_glob` 的两段式匹配（重点观察 `*` 跨 `/` 的现象）。

**操作步骤**（示例代码，可直接保存为 `practice_parse.py` 运行）：

```python
# practice_parse.py
from olmocr.s3_utils import parse_s3_path
import glob as globmod

# ── 第 1 步：parse_s3_path 拆分验证 ─────────────────────────────
cases = [
    "s3://bucket/prefix/file.pdf",   # 本讲规格中的标准用例
    "s3://bucket/prefix/deep/nested/file.pdf",
    "s3://bucket",                   # 只有桶，没有 key
    "gs://allenai-olmocr/model",     # GCS
    "weka://olmocr/model-dir",       # Weka（S3 兼容）
    "/local/path/file.pdf",          # 非法 scheme
]
for c in cases:
    try:
        print(f"{c!r:40} -> {parse_s3_path(c)}")
    except ValueError as e:
        print(f"{c!r:40} -> ValueError: {e}")

# ── 第 2 步：手工复现 expand_s3_glob 的"前缀列举 + 客户端匹配" ──
# 用一个列表模拟桶里已有的全部 key（真实代码中由 list_objects_v2 分页返回）
fake_keys = ["pdfs/a.pdf", "pdfs/b.pdf", "pdfs/c.txt", "pdfs/sub/d.pdf", "imgs/x.png"]
pattern = "pdfs/*.pdf"

prefix = pattern[: pattern.index("*")]            # 第一个通配符之前的固定前缀
matched = sorted(
    k for k in fake_keys
    if k.startswith(prefix) and globmod.fnmatch.fnmatch(k, pattern)
)
print("模式:", pattern, "前缀:", prefix)
print("命中:", matched)
```

**需要观察的现象**：

- 第 1 步打印的每个二元组：`s3://bucket/prefix/file.pdf` 应拆成 `('bucket', 'prefix/file.pdf')`；`s3://bucket` 拆成 `('bucket', '')`；本地路径触发 `ValueError: s3_path must start with s3://, gs://, or weka://`。
- 第 2 步的命中列表里，`pdfs/sub/d.pdf` **竟然也在内**——尽管 shell 直觉里 `*` 不该跨过 `/`。

**预期结果**：

```text
's3://bucket/prefix/file.pdf'          -> ('bucket', 'prefix/file.pdf')
's3://bucket/prefix/deep/nested/file.pdf' -> ('bucket', 'prefix/deep/nested/file.pdf')
's3://bucket'                          -> ('bucket', '')
'gs://allenai-olmocr/model'            -> ('allenai-olmocr', 'model')
'weka://olmocr/model-dir'              -> ('olmocr', 'model-dir')
'/local/path/file.pdf'                 -> ValueError: s3_path must start with s3://, gs://, or weka://
模式: pdfs/*.pdf 前缀: pdfs/
命中: ['pdfs/a.pdf', 'pdfs/b.pdf', 'pdfs/sub/d.pdf']
```

若你的环境 `import olmocr.s3_utils` 报 `ModuleNotFoundError`，参见第 3 节的踩坑提示补装依赖。若个别输出与预期不符，欢迎按实际输出修正结论（该实验不依赖网络，结果确定性高，待本地验证）。

#### 4.1.5 小练习与答案

**练习 1**：为什么 `expand_s3_glob` 不支持 `?` 通配符？请从 `parse_s3_path` 使用的 `urlparse` 角度解释。

**参考答案**：`?` 在 URL 语法中是查询串的分隔符。`urlparse("s3://b/a?x.pdf")` 会把 `a` 当路径、`x.pdf` 当 query，key 就被切坏了。源码注释（[s3_utils.py:50](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L50)）明确写着 `?` 与 URL 查询参数冲突，因此模式字符集只支持 `*`、`[`、`]`。

**练习 2**：`head_object` 探测不存在的对象时，错误码是 `"404"`；而 `get_object` 是 `"NoSuchKey"`。请找出本仓库两处体现这个差异的代码。

**参考答案**：`expand_s3_glob` 对 `head_object` 的 404 判断在 [olmocr/s3_utils.py:75](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L75)（`e.response["Error"]["Code"] == "404"`）；work_queue 的 `_get_object_mtime` 同样判断 `"404"`，见 [olmocr/work_queue.py:434-437](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/work_queue.py#L434-L437)。而 `get_object` 的 `NoSuchKey` 出现在 pipeline 的下载兜底 [olmocr/pipeline.py:582-585](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L582-L585) 与 4.3 节的退避函数 [olmocr/s3_utils.py:133](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L133)。原因：head 请求没有响应体，服务端只能用状态行报 404；get 请求带完整错误 XML，给出语义化的 `NoSuchKey`。

**练习 3**：`expand_s3_glob` 的返回值包含 ETag，但 pipeline.py:1343 处 `set(expand_s3_glob(...))` 只取了键。这算设计浪费吗？

**参考答案**：不算——dict 的键恰好是完整 s3 路径，`set()` 一步完成"去重的路径集合"这一主要诉求；ETag 是列举时免费获得的元数据，顺手放进返回值供潜在调用方做完整性校验（4.5 的增量下载就会用 ETag 比对远端与本地）。接口提供"更丰富的信息"与调用方"只取所需"并不矛盾。

### 4.2 字节读写的统一入口：get_s3_bytes 与 put_s3_bytes

#### 4.2.1 概念说明

有了统一的路径语言，下一步是统一的**字节动词**。`get_s3_bytes(s3_client, path)` 的合同是："给我一个路径（云上或本地），我把它的全部字节还给你。" 它解决了三个问题：

1. **云地同构**：pipeline 的 worker 拿到的 `work_paths` 可能混合本地路径与 S3 路径（u2-l2 讲过输入归并），下载逻辑必须两者都能读。`get_s3_bytes` 用前缀探测做本地回退——非 `s3://`、`gs://`、`weka://` 开头就当本地文件读。
2. **Range 分段**：第三个、第四个参数 `start_index` / `end_index` 支持只取字节流的一段，映射到 2.5 节的三种 HTTP Range 形态。
3. **写侧对称**：`put_s3_bytes` 把字节写到云路径——注意它**没有**本地回退分支，只服务云。

诚实的边界说明：Range 参数在当前仓库内**没有任何调用方使用**（全库检索 `start_index`/`end_index`，除 s3_utils 自身与两个无关模块外无匹配）——它是为"只读文件一小段"预留的能力（例如只读 PDF 头部验证魔数），本地回退分支还用 `assert` 明确声明不支持分段。

#### 4.2.2 核心流程

```text
get_s3_bytes(s3_client, path, start_index?, end_index?)
│
├─ path 不以三种云前缀开头 ──【本地回退】
│   ├─ 传了 start/end → assert 失败："Range query not supported yet"
│   ├─ 文件存在 → open().read() 全量读
│   └─ 文件不存在 → logger.error + raise Exception
│
└─ 云路径 ──【对象存储】
    ├─ parse_s3_path 拆 (bucket, key)
    ├─ 拼 Range 头（三种形态）：
    │   ├─ start 与 end 都给 → "bytes={start}-{end}"
    │   ├─ 只给 start        → "bytes={start}-"
    │   └─ 只给 end          → "bytes=-{end}"（最后 end 个字节）
    └─ get_object(..., Range=...) → obj["Body"].read()
```

#### 4.2.3 源码精读

**本地回退分支**：[olmocr/s3_utils.py:87-98](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L87-L98)。先用前缀判断是不是云路径，不是就走本地文件读取；分段读取在此分支被 `assert` 拦下：

```python
is_cloud_path = s3_path.startswith("s3://") or s3_path.startswith("gs://") or s3_path.startswith("weka://")
if not is_cloud_path:
    if os.path.exists(s3_path):
        assert start_index is None and end_index is None, "Range query not supported yet"
        with open(s3_path, "rb") as f:
            return f.read()
```

**Range 头构造与读取**：[olmocr/s3_utils.py:100-122](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L100-L122)。三种参数组合精确对应 2.5 节的三种 Range 语法，最终 `get_object` 的 `Range` 关键字参数透传给 S3，`obj["Body"].read()` 把流读成 bytes：

```python
if start_index is not None and end_index is not None:
    range_header = {"Range": f"bytes={start_index}-{end_index}"}
elif start_index is not None and end_index is None:
    range_header = {"Range": f"bytes={start_index}-"}
elif start_index is None and end_index is not None:
    range_header = {"Range": f"bytes=-{end_index}"}
```

**写侧**：[olmocr/s3_utils.py:151-154](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L151-L154) 复用 `parse_s3_path`，一次 `put_object` 落盘，`ContentType` 固定为 `text/plain; charset=utf-8`——这暴露了它的设计意图：主要写给纯文本产物（zstd 索引、JSONL 清单），二进制大对象另有专门的分块下载通道（4.5）。

**消费方**：`--stats` 分支逐个读取 `results/*.jsonl` 统计长上下文页占比——[olmocr/pipeline.py:1129](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L1129)；Dolma 查看器读原始 PDF 与 tarball——[olmocr/viewer/dolmaviewer.py:32](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/viewer/dolmaviewer.py#L32)（u7-l3 会精读）。

#### 4.2.4 代码实践

**实践目标**：在完全离线的环境里验证 `get_s3_bytes` 的本地回退与 Range 断言两个行为。

**操作步骤**（示例代码）：

```python
# practice_get_bytes.py
from olmocr.s3_utils import get_s3_bytes

with open("./hello.txt", "wb") as f:
    f.write(b"hello s3_utils")

# 1) 本地回退：第一个参数是 s3_client，本地分支用不到它，传 None 即可
data = get_s3_bytes(None, "./hello.txt")
print("本地读取:", data)

# 2) Range 分段在本地分支被 assert 拦截
try:
    get_s3_bytes(None, "./hello.txt", start_index=0, end_index=2)
except AssertionError as e:
    print("Range 断言触发:", e)

# 3) 本地文件不存在 → 抛普通 Exception（不是 ClientError）
try:
    get_s3_bytes(None, "./no_such_file.bin")
except Exception as e:
    print("不存在文件:", type(e).__name__, e)
```

**需要观察的现象**：三个分支各自的返回/异常类型——注意第 3 步抛的是普通 `Exception` 而非 `ClientError`，这一点直接决定 4.3 节退避函数对它的处理方式。

**预期结果**：

```text
本地读取: b'hello s3_utils'
Range 断言触发: Range query not supported yet
不存在文件: Exception Could not find local file ./no_such_file.bin
```

（日志里还会出现一行 `logger.error`，因为模块顶层 `logging.basicConfig(level=logging.INFO)` 打开了 INFO 级别输出。）待本地验证。

#### 4.2.5 小练习与答案

**练习 1**：不运行代码，手推 `get_s3_bytes(client, "s3://b/k", start_index=100)` 与 `get_s3_bytes(client, "s3://b/k", end_index=100)` 分别发出什么 Range 头？各自语义是什么？

**参考答案**：前者发出 `Range: bytes=100-`，表示"从第 100 字节读到文件结尾"（跳过前 100 字节）；后者发出 `Range: bytes=-100`，表示"只要最后 100 字节"。

**练习 2**：为什么本地回退分支对 Range 用 `assert` 而不是默默忽略？

**参考答案**：`assert` 让"你以为在读一段、实际读了全文"这种静默错误在开发期立刻暴露——分段读取对调用方有明确语义承诺，假装支持比直接报错危险得多。错误消息 `Range query not supported yet` 也表明这是已知的能力缺口，而非设计上拒绝。

**练习 3**：`put_s3_bytes` 把 ContentType 固定为 `text/plain; charset=utf-8`。用 `expand_s3_glob` 的单文件分支直接读这样一个对象时，会不会被误判为文件夹？

**参考答案**：不会。文件夹探测针对的是 `application/x-directory`（[s3_utils.py:70-71](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L70-L71)），`text/plain` 不命中。但这个固定值也提醒我们：如果有人用 `put_s3_bytes` 上传真正的二进制（如图片），ContentType 元数据就是错的——虽然 olmOCR 的用法下不影响读取（读侧从不看 ContentType）。

### 4.3 带退避的下载：get_s3_bytes_with_backoff

#### 4.3.1 概念说明

worker 拿到一个 PDF 后第一件事就是把它下载下来（u2-l2：图片还要先经 `is_png`/`is_jpeg` 二次探测）。下载发生在**百万级文档**的规模下，S3 偶发抖动（限流、超时、瞬时 5xx）是常态而不是异常，所以热路径上包一层指数退避：`get_s3_bytes_with_backoff`。

两个调用点都在 worker 的处理函数里，且都经 `asyncio.to_thread` 包装（阻塞的 boto3 调用交给线程池，不卡事件循环，u2-l1 的知识）：

- tarball 整包下载：[olmocr/pipeline.py:489](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L489)
- 单 PDF 下载：[olmocr/pipeline.py:579](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L579)

它对错误做了**确定性分流**：

- `AccessDenied`（没权限）、`NoSuchKey`（对象不存在）——**立即抛出**。这类错误重试一万次也不会成功，快速失败让上层尽快跳过。
- 其他一切错误（限流、超时、网络抖动，甚至 4.2 实践中"本地文件不存在"的普通 `Exception`）——**退避后重试**。

#### 4.3.2 核心流程

```text
get_s3_bytes_with_backoff(client, path, max_retries=8, backoff_factor=2)
│
├─ 循环 attempt = 0..max_retries-1：
│   ├─ 尝试 get_s3_bytes(client, path) → 成功即返回
│   ├─ ClientError 且错误码 ∈ {AccessDenied, NoSuchKey} → 立即 raise
│   ├─ 其他 ClientError → sleep(backoff_factor ** attempt) 后重试
│   └─ 任何其他 Exception → 同样退避重试
│
└─ 重试耗尽 → raise Exception("Failed to get_s3_bytes after retries")
```

**退避曲线的数学**。默认参数下等待序列为

\[ w_k = 2^k, \quad k = 0, 1, \dots, 7 \]

即 1, 2, 4, 8, 16, 32, 64, 128 秒，共 8 次真实尝试，累计睡眠

\[ T = \sum_{k=0}^{7} 2^k = 2^8 - 1 = 255 \text{ 秒} \approx 4.25 \text{ 分钟} \]

对比流水线推理侧的 `try_single_page_with_backoff`（u2-l7）：基数与次数都大得多——

| | 下载退避（本讲） | 推理连接退避（u2-l7） |
|---|---|---|
| 函数 | `get_s3_bytes_with_backoff` | `try_single_page_with_backoff` |
| 等待公式 | \( 2^k \) | \( 10 \cdot 2^k \) |
| 尝试次数 | 8 | 10 |
| 累计睡眠 | \( 2^8-1 = 255 \) 秒 ≈ 4.25 分钟 | \( 10 \times (2^{10}-1) = 10230 \) 秒 ≈ 2.84 小时 |
| 耗尽后的命运 | 该文档被跳过，worker 继续 | `sys.exit(1)` 终止整个作业 |

这个反差是有意设计：**下载失败是局部损失**——最坏丢一篇文档，别的文档照跑；**推理服务失联是全局事件**——所有页都依赖它（且 u3-l3 讲过 vLLM 看护会自动重启服务器），值得花两三个小时死等。

#### 4.3.3 源码精读

完整的退避循环在 [olmocr/s3_utils.py:125-148](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L125-L148)：

```python
def get_s3_bytes_with_backoff(s3_client, pdf_s3_path, max_retries: int = 8, backoff_factor: int = 2):
    attempt = 0
    while attempt < max_retries:
        try:
            return get_s3_bytes(s3_client, pdf_s3_path)
        except ClientError as e:
            if e.response["Error"]["Code"] in ("AccessDenied", "NoSuchKey"):
                logger.error(...)
                raise                        # 确定性失败：立刻放弃
            else:
                wait_time = backoff_factor**attempt
                logger.warning(...)
                time.sleep(wait_time)
                attempt += 1
        except Exception as e:              # 一切其他异常也退避重试
            wait_time = backoff_factor**attempt
            time.sleep(wait_time)
            attempt += 1
    raise Exception("Failed to get_s3_bytes after retries")
```

注意 `wait_time = backoff_factor ** attempt`——底数是 `backoff_factor`，指数是已失败次数。attempt 从 0 起步，所以**第一次失败只等 1 秒**，之后翻倍。

**耗尽后的失败传播路径**（三级接力，最终是"跳过"而非"崩溃"）：

1. 退避函数抛出普通 `Exception`——[olmocr/s3_utils.py:147-148](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L147-L148)。
2. `process_pdf` 只捕获 `ClientError`，普通 `Exception` 穿过它继续上抛——[olmocr/pipeline.py:582-587](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L582-L587)。对比：若是 `NoSuchKey` 的 `ClientError`，这里直接 `return None` 优雅跳过（日志会写 `S3 File Not found, skipping it completely`）。
3. worker 收集任务结果时用裸 `except` 吞掉一切异常、置 `result = None`——[olmocr/pipeline.py:724-732](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L724-L732)。于是这一篇文档从产出里消失，worker 拿下一个工作项继续。

与之对照，推理侧退避耗尽走的是 [olmocr/pipeline.py:277-278](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L277-L278) 的 `sys.exit(1)`——整条流水线停机。

#### 4.3.4 代码实践

**实践目标**：不连任何云服务，实测退避函数的"尝试次数 × 等待时长"行为——诀窍是把参数调小、让它对"本地不存在的文件"退避（4.2 已证明这会抛普通 `Exception`，走重试分支）。

**操作步骤**（示例代码）：

```python
# practice_backoff.py
import time
from olmocr.s3_utils import get_s3_bytes_with_backoff

start = time.time()
try:
    # max_retries=4, backoff_factor=1 → 每次失败后只睡 1^k = 1 秒
    get_s3_bytes_with_backoff(None, "./no_such_file.pdf",
                              max_retries=4, backoff_factor=1)
except Exception as e:
    print("最终异常:", e)
print(f"总耗时约 {time.time() - start:.1f} 秒")
```

**需要观察的现象**：控制台按时间顺序打出 4 条 `Attempt N failed ... Retrying in 1 seconds...` 警告日志，最后一条是 `Failed to get_s3_bytes ... after 4 retries` 的错误日志与最终异常。

**预期结果**：4 次尝试、4 次各睡 1 秒，总耗时约 4 秒，抛出 `Exception: Failed to get_s3_bytes after retries`。把它与你手推的默认参数曲线（255 秒）对照，确认"尝试次数与累计睡眠随参数变化"的公式。待本地验证。

**延伸（选做）**：把 `backoff_factor` 改回 2、`max_retries` 保持 4，重跑一遍，总耗时应变成 \( 2^0+2^1+2^2+2^3 = 15 \) 秒左右——亲眼看到指数增长。

#### 4.3.5 小练习与答案

**练习 1**：保持 `backoff_factor=2`，把 `max_retries` 从 8 提到 10，累计睡眠增加多少秒？

**参考答案**：增加第 8、9 次失败的等待 \( 2^8 + 2^9 = 256 + 512 = 768 \) 秒，总睡眠从 255 秒涨到 1023 秒（约 17 分钟）。指数增长的尾部代价极高——这就是默认值选 8 而不是更大的原因之一。

**练习 2**：`AccessDenied` 为什么不重试？如果重试会发生什么？

**参考答案**：AccessDenied 是**凭证/权限问题**，结果具有确定性——同样的请求重发一万次还是被拒。重试只会白白占用 worker 4 分多钟并刷屏日志。快速失败让上层尽早把这一篇标记跳过（或暴露凭证配置问题）。

**练习 3**：下载退避耗尽抛出的是普通 `Exception`，而 `process_pdf` 只捕获 `ClientError`。这个"不匹配"是有意的吗？追踪它的传播终点。

**参考答案**：是有意的三级接力：普通 `Exception` 穿过 `process_pdf`（[olmocr/pipeline.py:582-587](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L582-L587) 只处理可预期的 `NoSuchKey`），沿 TaskGroup 上抛，最终在 worker 汇总结果处被裸 `except` 吞掉（[olmocr/pipeline.py:724-732](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L724-L732)），效果等于"这篇文档产出为空"。设计取向与 u3-l2 一致：单文档失败是局部事件，绝不阻塞流水线。

### 4.4 zstd CSV 索引：work_index_list.csv.zstd 的字节格式

#### 4.4.1 概念说明

u3-l1 讲过 WorkQueue 的账本 `work_index_list.csv.zstd`：每行一个工作组（组哈希 + 组内路径），populate 时读全量、合并、覆盖写。本讲回答最后两个问题：**这个文件里的字节长什么样？为什么选 zstd？**

它是一个**双层格式**：

```text
┌─────────────────────────── 字节层（zstd 单帧压缩）───────────────────────────┐
│  ZstdCompressor().compress( 文本层的 UTF-8 字节 )                            │
├─────────────────────────── 文本层（UTF-8 CSV）────────────────────────────────┤
│  行1: 组哈希1,路径1,路径2,...                                                  │
│  行2: 组哈希2,路径3,...                                                        │
│  （行间以 \n 连接；含逗号/引号的路径按 csv.QUOTE_MINIMAL 规则转义）              │
└──────────────────────────────────────────────────────────────────────────────┘
```

**为什么压缩**：每次 `populate_queue` 都是"下载全量 → 合并 → 覆盖上传全量"（幂等合并，u3-l1），百万级 PDF 的索引可能有几十万行、几十 MB。裸 CSV 每次都要全量传输，zstd 把它压到原样的几分之一，且解压速度极高——读写都发生在批处理的启动阶段，压缩开销可以忽略。

**首次运行的空账本问题**：第一次 populate 时 S3 上根本没有这个文件。`download_zstd_csv` 捕获 `NoSuchKey` 返回空列表，WorkQueue 就当作"队列从零开始"。注意两个后端判定"索引不存在"的方式不同但语义一致：S3 版靠异常（[s3_utils.py:173-175](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L173-L175)），本地版靠 `os.path.exists`（[work_queue.py:270-271](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/work_queue.py#L270-L271)）。

#### 4.4.2 核心流程

读写两侧严格对称，且与 u3-l1 的"整文件覆盖"配合形成幂等：

```text
写侧（populate_queue → save_index_lines）：
  组字典 {hash: [paths]}
    → 每组编码一行 CSV（_encode_csv_row，QUOTE_MINIMAL，行尾 strip）
    → "\n".join(lines).encode("utf-8")
    → ZstdCompressor().compress(...)
    → put_s3_bytes（S3）/ open("wb").write（本地）
       ——整文件覆盖：要么全是新账本，要么保持旧账本，无中间态

读侧（initialize_queue → load_index_lines）：
  get_s3_bytes（S3）/ open("rb").read（本地）
    → ZstdDecompressor().decompress(...)
    → 解码 UTF-8 → 按行切分 → List[str]
    → _decode_csv_row 逐行还原字段 → {hash: [paths]}
```

行内容的精确语法：`组哈希,路径1,路径2,...`。首列是 u3-l1 讲过的组哈希（组内路径**排序后**逐个喂给 sha1），其余列是组内路径。路径本身可能含逗号（例如 S3 key 里就有逗号），所以必须用真正的 CSV 转义而不是 `split(",")`。

#### 4.4.3 源码精读

**S3 版读写对**。[olmocr/s3_utils.py:163-175](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L163-L175) 读：拿字节 → 一次性解压 → 包成文本流按行读出，索引不存在则给空列表：

```python
def download_zstd_csv(s3_client, s3_path):
    try:
        compressed_data = get_s3_bytes(s3_client, s3_path)
        dctx = zstd.ZstdDecompressor()
        decompressed = dctx.decompress(compressed_data)
        text_stream = TextIOWrapper(BytesIO(decompressed), encoding="utf-8")
        lines = text_stream.readlines()
        return lines
    except s3_client.exceptions.NoSuchKey:
        return []
```

[olmocr/s3_utils.py:178-184](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L178-L184) 写：拼文本 → 压缩 → 经 `put_s3_bytes` 上传：

```python
def upload_zstd_csv(s3_client, s3_path, lines):
    joined_text = "\n".join(lines)
    compressor = zstd.ZstdCompressor()
    compressed = compressor.compress(joined_text.encode("utf-8"))
    put_s3_bytes(s3_client, s3_path, compressed)
```

**消费端 1：行的编码与解码**。[olmocr/work_queue.py:92-103](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/work_queue.py#L92-L103) 用标准库 `csv` 做 QUOTE_MINIMAL 转义；解码则把单行字符串喂给 `csv.reader`：

```python
@staticmethod
def _encode_csv_row(row: List[str]) -> str:
    output = io.StringIO()
    writer = csv.writer(output, quoting=csv.QUOTE_MINIMAL)
    writer.writerow(row)
    return output.getvalue().strip()      # writerow 会补行尾 \n，这里 strip 掉

@staticmethod
def _decode_csv_row(line: str) -> List[str]:
    return next(csv.reader([line]))
```

[olmocr/work_queue.py:113-125](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/work_queue.py#L113-L125) 把行集合与"哈希 → 路径列表"字典互转——首列即组哈希，其余列即路径：

```python
def _parse_index_lines(self, lines):
    result = {}
    for line in lines:
        if line.strip():
            parts = self._decode_csv_row(line)
            if parts:
                result[parts[0]] = parts[1:]
    return result
```

**消费端 2：两种后端各自落地**。本地版直接文件读写——[olmocr/work_queue.py:265-289](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/work_queue.py#L265-L289)：

```python
def _download_zstd_csv_local(self, local_path):
    if not os.path.exists(local_path):
        return []                                  # 与 S3 版的 NoSuchKey→[] 语义对齐
    with open(local_path, "rb") as f:
        dctx = zstandard.ZstdDecompressor()
        data = dctx.decompress(f.read())
    lines = data.decode("utf-8").splitlines()
    return lines

def _upload_zstd_csv_local(self, local_path, lines):
    data = "\n".join(lines).encode("utf-8")
    cctx = zstandard.ZstdCompressor()
    compressed_data = cctx.compress(data)
    with open(local_path, "wb") as f:
        f.write(compressed_data)
```

S3 版则把同样的语义委托给 s3_utils 的两个函数，并用 `asyncio.to_thread` 把阻塞 IO 挪出事件循环——[olmocr/work_queue.py:401-405](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/work_queue.py#L401-L405)：

```python
async def load_index_lines(self) -> List[str]:
    return await asyncio.to_thread(download_zstd_csv, self.s3_client, self._index_path)

async def save_index_lines(self, lines: List[str]) -> None:
    await asyncio.to_thread(upload_zstd_csv, self.s3_client, self._index_path, lines)
```

**细节放大镜：两处无害的不对称**。

1. S3 版读用 `TextIOWrapper.readlines()`（行尾**保留** `\n`），本地版读用 `splitlines()`（行尾**不带** `\n`）。为什么不炸？因为解码用 `csv.reader`，它把行尾换行符当作记录结束符而非字段内容；且写侧永远从解析后的组字典**全量重编码**（[work_queue.py:148-151](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/work_queue.py#L148-L151)），脏行尾不会回流进文件；`--stats` 的消费点还显式 `line.strip()`（[olmocr/pipeline.py:1111](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L1111)）。
2. 一次性 `decompress()` 依赖帧头记录了原始大小——写侧 `ZstdCompressor().compress()` 默认写入（2.6 节），所以读写两端是自洽的；只有把**外部工具**压出来的 zstd 帧塞给 `download_zstd_csv` 才可能踩坑。

**消费端 3：`--stats`** 把账本读回来数进度——[olmocr/pipeline.py:1109-1113](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L1109-L1113)：`expand_s3_glob` 数已完成的 `results/*.jsonl`，`download_zstd_csv` 读全量账本，两者相除即整体进度。

#### 4.4.4 代码实践

**实践目标**：先"手工"复刻索引的字节格式（zstandard 库压缩一个 CSV），再做一次**反向验证**——亲手写出符合格式的 `work_index_list.csv.zstd`，让真正的 WorkQueue 读回去。这能证明你对格式的理解与代码完全一致（u3-l1 的实践是"让代码写、我们读"，本讲反过来）。

**操作步骤**（示例代码，全部离线可跑）：

```python
# practice_zstd_index.py
import asyncio, csv, hashlib, io, os
import zstandard as zstd
from olmocr.work_queue import WorkQueue, LocalBackend

# ── 第 1 步：手工复刻格式 ────────────────────────────────────────
paths = ["s3://b/paper,final.pdf", "s3://b/paper2.pdf"]   # 故意放一个含逗号的路径

def encode_row(row):                                       # 复刻 _encode_csv_row
    buf = io.StringIO()
    csv.writer(buf, quoting=csv.QUOTE_MINIMAL).writerow(row)
    return buf.getvalue().strip()

h = hashlib.sha1()                                         # 复刻 _compute_workgroup_hash
for p in sorted(paths):
    h.update(p.encode("utf-8"))
line = encode_row([h.hexdigest()] + paths)
print("编码后的行:", line)                                  # 观察逗号路径被如何转义

blob = zstd.ZstdCompressor().compress(line.encode("utf-8"))
roundtrip = zstd.ZstdDecompressor().decompress(blob)
print("压缩往返一致:", roundtrip.decode("utf-8") == line)
print(f"原始 {len(line)} 字节 → 压缩后 {len(blob)} 字节")

# ── 第 2 步：反向验证——手写账本，让真正的 WorkQueue 读 ──────────
ws = "./handmade_workspace"
os.makedirs(ws, exist_ok=True)
with open(os.path.join(ws, "work_index_list.csv.zstd"), "wb") as f:
    f.write(blob)                                          # 我们亲手写的账本

async def main():
    backend = LocalBackend(ws)                             # 构造时自动补建子目录
    queue = WorkQueue(backend)
    n = await queue.initialize_queue()                     # 不调 populate，只读我们写的账本
    item = await queue.get_work()
    print("队列大小:", n)
    print("读回的哈希:", item.hash)
    print("读回的路径:", item.work_paths)
    print("哈希核对:", item.hash == h.hexdigest())
    print("逗号路径完好:", item.work_paths == paths)

asyncio.run(main())

# ── 第 3 步：阅读核对 ──────────────────────────────────────────
# 对照 s3_utils.py:163-184 的 download_zstd_csv / upload_zstd_csv，
# 回答：它们与本脚本的 compress/decompress 步骤有哪些一一对应？
# 差异点：S3 版读用 readlines()（保留行尾 \n），本地版用 splitlines()——
# 想一想为什么这不会造成 bug（提示见 4.4.3 的细节放大镜）。
```

**需要观察的现象**：

- 第 1 步打印的行里，含逗号的路径被双引号包裹（`"s3://b/paper,final.pdf"`），而普通路径没有引号——这正是 QUOTE_MINIMAL 的含义：只在必要处加引号。
- 压缩往返后字节完全一致；压缩后体积可能反而比原文大（内容太短时 zstd 帧头占开销），对几十万行的真实账本则显著变小。
- 第 2 步 WorkQueue 把你手写的账本读回了一个工作项，路径列表与哈希都和你的计算一致。

**预期结果**：`队列大小: 1`；`读回的哈希` 等于你算的 sha1 十六进制；`逗号路径完好: True`。若任一布尔为 False，说明你对格式的理解与代码有出入——回头对照 4.4.3 逐行排查。（运行依赖 `olmocr` 包可导入，参见第 3 节踩坑提示；待本地验证。）

#### 4.4.5 小练习与答案

**练习 1**：如果去掉 CSV 转义、直接用 `",".join(paths)` 拼行，会发生什么？构造一个具体故障。

**参考答案**：路径 `s3://b/paper,final.pdf` 里的逗号会被当成字段分隔符，解码后这一行变成三个字段：`组哈希`、`s3://b/paper`、`final.pdf`——一个文档被劈成两个不存在的路径，渲染/下载阶段都会失败。更糟的是组哈希仍是按原路径算的，done flag 与结果的文件名全部对不上。这就是 `_encode_csv_row`/`_decode_csv_row` 存在的意义。

**练习 2**：`download_zstd_csv` 捕获的是 `s3_client.exceptions.NoSuchKey`，而不是 4.3 节里的 `"NoSuchKey"` 字符串比较。两种写法等价吗？

**参考答案**：等价且前者更稳。`s3_client.exceptions.NoSuchKey` 是 boto3 在客户端上生成的**异常类**，`except` 按类型匹配它；4.3 节拿到的是已抛出的 `ClientError` 实例、只能再读它的 `e.response["Error"]["Code"]` 字符串。两种是同一错误的两种访问方式。

**练习 3**：账本文件叫 `.csv.zstd` 而不是 `.csv.gz`。结合写入模式（每次全量覆盖）说明 zstd 在这里的优势。

**参考答案**：这个文件的访问模式是"启动时读一次、populate 时偶尔全量覆盖一次"。zstd 解压速度远高于 gzip（启动等待更短），压缩比相当；同时它是整帧一次性压缩/解压（`compress()`/`decompress()`），与"整文件覆盖"的写法天然匹配，不需要像 gzip 那样管理流式上下文。对几十 MB 的 CSV，zstd 的收益恰好落在痛点上。

### 4.5 跨 S3/GCS/WEKA 的模型目录下载：download_directory

#### 4.5.1 概念说明

最后一个模块回到一个朴素的问题：`--model` 给了 `s3://bucket/olmocr-model` 时，30GB 级的模型权重怎么进到本地？Hugging Face 的 `snapshot_download` 只认 HF 仓库，云上目录需要自己搬——这就是 `download_directory` 的职责，调用点在模型准备函数（[olmocr/pipeline.py:958-966](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L958-L966)：三种云前缀命中则先清空本地缓存目录再下载；本地目录直接用；否则走 HF）。

它体现两条工程原则：

1. **多源容错**：`model_choices` 是一个列表，按序逐个尝试，第一个成功即返回，全失败才报错。Weka（局域网、极快）被排到最前面；Beaker 的 `pluto`/`augusta` 节点例外——源码注释直言"so hacky"，这两类节点上强制跳过 Weka。
2. **增量同步**：反复运行的作业不该每次都拉 30GB。下载前比对远端指纹与本地文件：一样就跳过。比对的依据按存储与对象形态分三种（见下）。

#### 4.5.2 核心流程

```text
download_directory(model_choices, local_dir)
│
├─ 排序：weka:// 优先（pluto/augusta 节点除外），其余保持原序
├─ 逐个尝试：
│   ├─ weka:// → download_dir_from_storage(type="weka")
│   ├─ gs://   → download_dir_from_storage(type="gcs")
│   ├─ s3://   → download_dir_from_storage(type="s3")
│   └─ 其他前缀 → 警告并跳过
│   └─ 成功即 return；失败记日志、试下一个
└─ 全部失败 → ValueError

download_dir_from_storage(path, local_dir, type)
│
├─ parse_s3_path 拆 (bucket, prefix)          ← 三种存储共用同一翻译关！
├─ 枚举远端文件清单
│   ├─ gcs：google.cloud.storage 的 list_blobs
│   └─ s3/weka：boto3 paginator（weka 需 env 凭证 + 专用 endpoint）
├─ 对每个文件：should_download = 远端指纹 vs 本地文件
│   ├─ 本地不存在 → 下载
│   ├─ weka 对象 → 一律重下（不信任其指纹）
│   ├─ ETag 含 "-"（分段上传）→ 比文件大小
│   └─ 普通对象 → ETag 即 MD5，与本地 MD5 比对
└─ ThreadPoolExecutor 并发下载（8MB 分块、并发 10），tqdm 显示进度
```

#### 4.5.3 源码精读

**多源排序与容错**：[olmocr/s3_utils.py:217-224](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L217-L224) 把 `weka://` 开头的选项提到最前（并在 `pluto`/`augusta` Beaker 节点上清空这份优先列表），[olmocr/s3_utils.py:226-244](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L226-L244) 逐个尝试、成功即返回：

```python
weka_choices = [path for path in model_choices if path.startswith("weka://")]
if os.environ.get("BEAKER_NODE_HOSTNAME", "").lower().startswith("pluto") or ...:
    weka_choices = []                       # "This is so hacky, but..."
other_choices = [path for path in model_choices if not path.startswith("weka://")]
prioritized_choices = weka_choices + other_choices
```

**Weka 客户端**：因为 Weka 说 S3 方言，同一个 `parse_s3_path` + boto3 就能通吃，只需换 endpoint 与凭证——[olmocr/s3_utils.py:287-298](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L287-L298)：

```python
weka_access_key = os.getenv("WEKA_ACCESS_KEY_ID")
weka_secret_key = os.getenv("WEKA_SECRET_ACCESS_KEY")
if not weka_access_key or not weka_secret_key:
    raise ValueError("WEKA_ACCESS_KEY_ID and WEKA_SECRET_ACCESS_KEY must be set ...")
endpoint_url = "https://weka-aus.beaker.org:9000"
s3_client = boto3.client("s3", endpoint_url=endpoint_url, ..., config=boto3_config)
```

**分块并发下载**：[olmocr/s3_utils.py:310-312](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L310-L312) 用 8MB 分块、10 路并发的 `TransferConfig`（注释说明是"WekaFS 兼容性"而下调参数）；[olmocr/s3_utils.py:331-352](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L331-L352) 用 `ThreadPoolExecutor` + `as_completed` 驱动进度条，单个文件失败只记日志不中断整体。

**增量比对的三个分支**：[olmocr/s3_utils.py:378-409](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L378-L409)——Weka 一律重下（源码未解释原因，行为如此）；分段上传的对象（ETag 形如 `md5-N`）退化为比大小；普通对象做真正的 MD5 比对：

```python
etag = obj["ETag"].strip('"')
if "-" in etag:
    # Multipart upload, compare sizes
    ...比 obj["Size"] 与本地文件大小...
else:
    # 普通对象：ETag 即内容 MD5 的十六进制
    ...本地算 md5.hexdigest() 与 etag 比较...
```

GCS 版（[olmocr/s3_utils.py:357-375](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L357-L375)）同理，只是 `blob.md5_hash` 是 base64 编码，要先 `b64decode` 再与本地 MD5 的原始摘要比。

#### 4.5.4 代码实践（源码阅读型）

本模块的对象是 30GB 权重与内网存储，不适合动手下载，实践改为**三问追踪**（无 GPU、无云也能完成）：

**实践目标**：验证你真的读懂了 `download_directory` 的分支结构。

**操作步骤**：

1. 打开 [olmocr/pipeline.py:958-966](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L958-L966)，回答：`--model` 传一个本地绝对路径时会发生什么？三种云前缀都不命中、又不是本地目录时呢？
2. 打开 [olmocr/s3_utils.py:199-247](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L199-L247)，找出"第二个来源失败后会怎样"——是抛异常、还是继续试第三个？
3. 把 4.5.2 的流程图与 [olmocr/s3_utils.py:331-352](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L331-L352) 逐行核对：`total_files` 在跳过一个已最新文件后会怎么变？进度条总数为什么可能小于远端文件数？

**预期结果**（参考答案）：

1. 本地绝对路径且是目录 → 直接原样使用（不下载）；否则走 HF `snapshot_download`（模型名当 repo id）。
2. 记一条 `logger.error` 后 `continue` 试下一个来源，全部失败才 `raise ValueError`——多源容错的意义就在于此。
3. `total_files -= 1`（[olmocr/s3_utils.py:343](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/s3_utils.py#L343)），被跳过的文件不进 future 列表，进度条总数只统计真正要下载的文件，避免进度条永远走不满的误导。

#### 4.5.5 小练习与答案

**练习 1**：为什么 `compare_hashes_s3` 对 Weka 对象直接 `return True`（一律重下），而 S3 对象做 MD5 比对？

**参考答案**：源码只给出了行为、没有注释解释原因。合理的解读是：WekaFS 经由 S3 兼容层暴露的 ETag 未必遵循"普通上传 ETag = 内容 MD5"的 S3 语义（该语义是 AWS 的实现约定而非协议要求），拿它做 MD5 比对可能误判"已最新"从而跳过本该更新的文件。宁可持续下载（Weka 是局域网、代价低）也不冒数据陈旧的风险——与整个 work_queue "宁可重复计算、不可状态错误"的取向（u3-l1）一脉相承。

**练习 2**：`download_dir_from_storage` 一开头就调用 `parse_s3_path(storage_path, ...)` 拆 GCS 路径。一个 `gs://` 路径为什么能被"S3 路径解析器"拆开？

**参考答案**：`parse_s3_path` 做的是纯字符串手术（2.3 节）：校验前缀 → `urlparse` → `netloc` 当 bucket、`path` 当 key。`gs://bucket/prefix` 结构完全相同，拆出 `(bucket, prefix)` 后各存储分支再用自己的客户端消费。这正是"S3 是一种协议、bucket/key 是通用心智模型"的落点，也是 4.1 里 `parse_s3_path` 接受三种 scheme 的原因。

## 5. 综合实践

**任务：搭一个"离线 S3 模拟器"，把本讲四个模块串成一条链。**

背景：你想在不花一分钱云存储的情况下，完整复现 `--pdfs s3://fake-bucket/pdfs/*.pdf` 到"入队账本"的全过程。动手前先把 [olmocr/pipeline.py:1339-1345](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L1339-L1345) 的真实调用链读一遍，你的模拟器要覆盖它的每一步。

**要求与步骤**：

1. **模拟桶**：用一个 `dict` 当扁平键值表（key → bytes），填入至少 6 个假对象，包括 `pdfs/` 前缀下的若干 PDF、一个 `.txt`、一个深层路径 `pdfs/2024/deep.pdf`，以及别的"目录"下的对象。
2. **mini 版 expand_s3_glob**：复刻 4.1 的两段式（固定前缀 + `fnmatch`），对你的模拟桶展开 `s3://fake-bucket/pdfs/*.pdf`；断言深层路径 `pdfs/2024/deep.pdf` 也在命中列表里（`*` 跨 `/`）。
3. **入队**：把命中的路径交给 `WorkQueue(LocalBackend(...)).populate_queue(paths, items_per_group=2)`——注意这次**不手写账本**，而是让代码自己写；然后用 4.4 学到的方法（`zstandard` 直接解压 `work_index_list.csv.zstd`）打开账本，核对每行的组哈希与 `_compute_workgroup_hash` 的结果一致、路径转义正确。
4. **下载退避**：给模拟桶加一个"易碎"键——前 2 次读取抛 `Exception`、之后返回字节；调用 `get_s3_bytes_with_backoff`（`max_retries=4, backoff_factor=1`）读它，记录它实际被读了 3 次才成功，并用 4.3 的公式核算总等待时长。
5. **写一份 300 字的实验报告**：至少回答——`parse_s3_path` 在哪些环节被反复调用？账本格式为什么要"CSV 文本层 + zstd 字节层"两层？你的模拟器里哪一步与真实 S3 语义差距最大？

**预期结果**：全流程无网络、无凭证即可运行；账本内容可被人眼直接核对（解压后就是 CSV）；退避实验的总耗时与你按公式手算的值一致。这个模拟器还能在后续讲义里复用——比如 u4-l4 讲 metrics 时，可以拿它造可控的"完成速率"。

## 6. 本讲小结

- **`parse_s3_path` 是全仓库唯一的路径翻译关**：`s3://`、`gs://`、`weka://` 三种前缀统一拆成 `(bucket, key)`——因为"S3"是一种协议而不只是一家服务，Weka/GCS 共享 bucket/key 心智模型。
- **`expand_s3_glob` 是两段式结构**：S3 端只做固定前缀的分页列举（对象存储没有文件夹），通配符匹配交给客户端 `fnmatch`——因此 `*` 会跨 `/`，且 `?` 因与 URL query 冲突被明确排除。
- **`get_s3_bytes` 是云地同构的读字节入口**：本地回退 + 三种 HTTP Range 形态（后者已实现但仓库内暂无调用方）；`get_s3_bytes_with_backoff` 以 \( 2^k \) 的温和曲线退避 8 次、累计仅约 255 秒，且把 AccessDenied/NoSuchKey 这类确定性失败直接上抛。
- **两套退避曲线的分工**：下载失败（局部损失）快速放弃、该文档被 worker 跳过；推理连接失败（全局事件）以 \( 10 \cdot 2^k \) 死等近 3 小时、耗尽则终止整个作业——同一个代码库里"该快死的快死、该硬扛的硬扛"。
- **`work_index_list.csv.zstd` 是双层格式**：UTF-8 CSV 文本层（QUOTE_MINIMAL 转义、含逗号路径、组哈希打头）+ zstd 单帧压缩字节层；读写严格对称、整文件覆盖保证幂等；首次运行靠"NoSuchKey → 空列表"优雅起步。
- **`download_directory` 展示了多源容错与增量同步**：weka 优先、逐源尝试、MD5/ETag/大小三级比对跳过已最新文件，配合 8MB 分块并发把 30GB 权重搬进 `~/.cache/olmocr/model`。

## 7. 下一步学习建议

- **顺着调用链往下走**：下一讲 **u4-l4（运行时指标与监控：MetricsKeeper 与 WorkerTracker）** 讲的是 pipeline 启动之后如何观察吞吐——本讲的 `--stats` 消费点（pipeline.py:1109-1113）正是它的入口之一，可以把本讲的综合实践模拟器带过去当数据源。
- **回看两处经典复用**：[olmocr/filter/filter.py:122-131](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/filter/filter.py#L122-L131) 在 PDF 过滤器里用 `parse_s3_path` 拆 S3 输入（u4-l2 已讲过滤器语义，这里可以体会底座复用）；[olmocr/viewer/dolmaviewer.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/viewer/dolmaviewer.py) 全靠 `get_s3_bytes` 拉取远端 PDF 与 tarball。
- **为第 5 单元做储备**：进入专家层后，`train/` 里的 `prepare_checkpoint`、`compress_checkpoint` 大量复用 `parse_s3_path` 做模型上传下载；先在本讲把"路径语言"吃透，届时读训练管线会轻松很多。
- **动手方向**：把综合实践的模拟器扩展成支持"假 S3Backend"的版本（实现 4.5 的 `should_download` 增量逻辑），你就同时复习了 u3-l2 的 Backend 抽象与本讲的全部工具函数。
