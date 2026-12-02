# Docker 部署：镜像构建与容器化批处理

## 1. 本讲目标

学完本讲，你应该能够：

1. 说出官方 Docker 镜像解决了手工安装的哪些痛点，以及基础镜像为什么选择 `vllm/vllm-openai` 作为底座。
2. 逐行读懂 [Dockerfile](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/Dockerfile#L1-L59) 与 [Dockerfile.with-model](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/Dockerfile.with-model#L1-L30) 这两个构建脚本，包括最费解的「Python alternative 切换」和「微软字体 EULA 预置」两段。
3. 理解「带模型镜像」的取舍：多付出约 16GB 镜像体积，换取运行时零下载，其原理是 `HF_HOME` 缓存命中。
4. 独立写出一条完整的 `docker run` 命令（含 `--gpus` 与卷挂载），把自己机器上的 PDF 转成 Markdown，并能解释命令里那个容易漏写的 `-c` 是干什么的。

## 2. 前置知识

### 2.1 Docker 的核心概念（30 秒版）

- **镜像（image）**：一个只读的「安装包快照」，由多个**层（layer）**叠加而成。Dockerfile 里每条 `RUN` 指令通常产生一层，层可以被缓存和复用。
- **容器（container）**：镜像的一次运行实例。容器内的文件系统改动写在临时的可写层上，**容器删除后这层就没了**——这一点后面解释输出目录为什么必须挂载卷时非常关键。
- **`ENTRYPOINT`**：镜像的「固定入口命令」。`docker run` 时写在镜像名后面的所有参数，都会追加到这个入口命令后面。
- **卷挂载（`-v 宿主机路径:容器内路径`）**：把宿主机的一个目录「接」进容器，两边看到的是同一份文件，容器删了也还在。

### 2.2 承接前面的讲义

- **u1-l2 环境搭建**告诉我们：手工安装 olmOCR 要跨两层——系统层（`apt` 装 poppler 和字体）和 Python 层（`pip install olmocr[gpu]` 拖下 2GB+ 的 PyTorch/vLLM），而且 README 明确建议用干净的 conda 环境，说明这套依赖非常容易和已有环境打架。Docker 的价值就是**把这两层连同 GPU 推理栈一次性打包**。
- **u2-l3 PDF 渲染**告诉我们：模型看到的不是 PDF 本身，而是 `pdftoppm` 渲染出来的 PNG 图片。如果容器里没有装字体，渲染时缺字的 PDF 会用替代字形，输出质量直接受损——所以 Dockerfile 里那一大段「装字体」的代码并不是可有可无的装饰。
- **u3-l3 vLLM 服务器管理**告诉我们：默认模式下 olmOCR 会把 vLLM 当作子进程拉起来。基础镜像 `vllm/vllm-openai` 自带整套 vLLM 运行环境，正好为这一步供弹药。

### 2.3 两个环境变量和一个库

- **`HF_HOME`**：HuggingFace 官方库（`huggingface_hub`、`transformers`）寻找本地缓存的根目录，模型快照默认落在 `$(HF_HOME)/hub` 下。
- **`snapshot_download`**：`huggingface_hub` 提供的函数，把一个模型仓库的全部文件下载到本地缓存；如果缓存里已经有了，就直接返回本地路径而不联网。
- **`ARG` 与 `ENV`**：Dockerfile 中 `ARG` 是构建期变量（只在 `docker build` 时生效），`ENV` 会烙进镜像、在容器运行时也存在。区分这两者，是理解 with-model 镜像的关键。

## 3. 本讲源码地图

| 文件 | 行数 | 作用 |
| --- | --- | --- |
| [Dockerfile](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/Dockerfile#L1-L59) | 59 | 基础镜像：GPU 推理栈 + 系统字体 + olmocr Python 包，不含模型权重 |
| [Dockerfile.with-model](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/Dockerfile.with-model#L1-L30) | 30 | 在基础镜像之上预下载约 16GB 模型权重，构成「开箱即用」镜像 |
| [README.md](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/README.md#L388-L426) 的 Using Docker 一节 | — | 官方 `docker pull` / `docker run` 用法示例，是本讲实践的参照 |
| [olmocr/pipeline.py](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L956-L980) | — | `download_model()`：运行时模型下载/缓存命中逻辑，解释 with-model 镜像为何能免下载 |
| [pyproject.toml](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/pyproject.toml#L53-L57) | — | `gpu` extra（钉死 `vllm==0.11.2`）与 `bench` extra 的清单，用于理解镜像里装了什么 |

两个 Dockerfile 是**串联**关系：`Dockerfile.with-model` 的第一行 `FROM alleninstituteforai/olmocr:latest` 直接以基础镜像产物为底座，再叠加一个模型层。

## 4. 核心概念与源码讲解

### 4.1 Dockerfile 基础镜像：GPU 栈 + 字体 + olmocr 包的三明治

#### 4.1.1 概念说明

手工装一套「能本地跑推理」的 olmOCR 环境，需要：NVIDIA 驱动 + CUDA 运行时 + PyTorch + vLLM + poppler + 一堆字体 + 干净的 conda 环境。其中 GPU 推理栈是最难装、最容易踩版本坑的部分——vLLM 对 torch、CUDA、transformers 的版本要求近乎苛刻。

olmOCR 的解法很聪明：**不再自己装 vLLM，而是直接继承 vLLM 官方镜像**。`vllm/vllm-openai` 是 vLLM 项目发布的「OpenAI 兼容服务器」镜像，自带经过官方验证的完整 CUDA/PyTorch/vLLM 栈。基础镜像只需要在这个栈之上补齐三样 olmOCR 特有的东西：

1. **系统字体与 poppler**（渲染 PDF 依赖）；
2. **olmocr 这个 Python 包本身**（及其依赖）;
3. **一个让容器可交互的入口**（`/bin/bash`）。

注意版本呼应：镜像继承的 `vllm/vllm-openai:v0.11.2`，恰好等于 `gpu` extra 中钉死的版本——

[pyproject.toml:L53-L57](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/pyproject.toml#L53-L57)：`gpu` extra 只包含 `torch>=2.7.0`、`transformers==4.57.3`、`vllm==0.11.2` 三件套，与基础镜像自带的栈一一对应。也就是说，**在镜像里不需要再装 `.[gpu]`**——最难装的部分已经被基础镜像解决了。

#### 4.1.2 核心流程

从零构建基础镜像的流程，按 Dockerfile 指令顺序：

```text
继承 vllm/vllm-openai:v0.11.2          # GPU 推理栈就位（CUDA + PyTorch + vLLM）
        │
        ▼
记录镜像内自定义 Python 的路径            # /usr/bin/python3.12，记为 CUSTOM_PY
        │
        ▼
把 python3 命令临时切到发行版 Python        # 为 apt 让路（详见 4.1.3）
        │
        ▼
预填微软字体 EULA → apt 安装字体与 poppler   # 非交互式安装，构建不卡死
        │
        ▼
把 python3 切回自定义 Python，重装 pip      # 恢复推理栈的 Python
        │
        ▼
COPY 仓库 → uv 安装 olmocr[bench]         # 把 olmocr 装进系统 Python
        │
        ▼
playwright 安装 chromium                 # 给 olmOCR-Bench 的公式渲染备好无头浏览器
        │
        ▼
python3 -m olmocr.pipeline --help        # 冒烟测试：装坏了构建直接失败
        │
        ▼
ENTRYPOINT /bin/bash                     # 容器默认进入 bash，而非启动 vLLM 服务器
```

#### 4.1.3 源码精读

**① 底座与 Python 版本标记**

[Dockerfile:L1-L4](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/Dockerfile#L1-L4)：第 1 行继承 vLLM 官方镜像 `v0.11.2`；第 3-4 行定义 `PYTHON_VERSION=3.12` 与 `CUSTOM_PY=/usr/bin/python3.12`，把镜像内「非发行版构建的 Python」路径记下来，后面恢复环境时要用。

```dockerfile
FROM vllm/vllm-openai:v0.11.2
ENV PYTHON_VERSION=3.12
ENV CUSTOM_PY="/usr/bin/python${PYTHON_VERSION}"
```

**② 最费解的一段：为 apt 临时切换 Python**

[Dockerfile:L7-L21](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/Dockerfile#L7-L21)：这段长的「舞蹈」只有一个目的——**让 apt 能在 vLLM 官方镜像里正常安装字体包**。

```dockerfile
RUN DIST_PY=$(ls /usr/bin/python3.[0-9]* | sort -V | head -n1) && \
    if update-alternatives --query python3 >/dev/null 2>&1; then \
        ORIGINAL_PY=$(update-alternatives --query python3 | awk -F": " '/Value:/ {print $2}'); \
    else \
        ORIGINAL_PY=$CUSTOM_PY; \
    fi && \
    update-alternatives --install /usr/bin/python3 python3 ${DIST_PY} 1 && \
    update-alternatives --set python3 ${DIST_PY} && \
    ...
```

背景知识：Debian/Ubuntu 的 `update-alternatives` 是「一个命令名对应多个版本时的切换器」。`vllm/vllm-openai` 镜像里的 `python3` 指向自带的自定义构建 Python（`CUSTOM_PY`），而 apt 仓库里的包（如 `python3-apt`）是针对**发行版构建的 Python** 编译的，包的安装脚本在非发行版解释器下会直接报错。所以构建脚本先用 `ls /usr/bin/python3.[0-9]* | sort -V | head -n1` 找到发行版 Python，把 `python3` 和 `python` 两个命令都临时切换过去，给 apt 铺路；同时用 `update-alternatives --query` 提前记下原值（若已有 alternative 配置），一会儿装完还要原样恢复。

**③ 字体清单与 EULA 预置**

[Dockerfile:L22-L35](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/Dockerfile#L22-L35)：真正安装系统依赖的一层。

```dockerfile
    apt-get remove -y python3-blinker || true && \
    echo "ttf-mscorefonts-installer msttcorefonts/accepted-mscorefonts-eula select true" | debconf-set-selections && \
    DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
        python3-apt \
        update-notifier-common \
        poppler-utils \
        fonts-crosextra-caladea \
        fonts-crosextra-carlito \
        gsfonts \
        lcdf-typetools \
        ttf-mscorefonts-installer \
        git git-lfs curl wget unzip && \
```

三个要点：

- **字体清单与 README 完全一致**：这份 `poppler-utils + fonts-crosextra-caladea + fonts-crosextra-carlito + gsfonts + lcdf-typetools + ttf-mscorefonts-installer` 清单，就是 [README.md:L190-L196](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/README.md#L190-L196) 中给手工安装者提供的系统依赖清单的镜像化版本——README 让你 `sudo apt-get install` 的东西，镜像替你装好了。其中 `ttf-mscorefonts-installer` 提供微软核心字体（Arial、Times New Roman 等），`gsfonts` 是 Ghostscript 字体，Caladea/Carlito 则是 Word 常见字体的度量兼容替代品；PDF 里嵌着这些字体的文档，渲染成 PNG 时才能字形不失真。
- **`debconf-set-selections` 预填 EULA**：微软核心字体安装时会弹出「是否接受许可协议」的交互式确认。Docker 构建没有终端可交互，卡在这一步构建就会失败。这行命令把「接受 EULA」这个答案提前写进 debconf 数据库，使安装静默通过——这是在 Docker 里装 `msttcorefonts` 的标准技巧。
- **`--no-install-recommends`**：不装 apt 的「推荐包」，控制镜像体积。`python3-apt` 与 `update-notifier-common` 属于让 apt 子系统在这种精简容器里顺畅运转的辅助包（此为合理推断，仓库未写注释）。

**④ 恢复 Python 并重装 pip**

[Dockerfile:L36-L43](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/Dockerfile#L36-L43)：字体装完后，把 `python3`/`python` 切回此前记下的 `ORIGINAL_PY`（即推理栈要用的自定义 Python），最后用官方 `get-pip.py` 脚本确保这个 Python 有可用的 pip。第 6 行的注释点明了整段的目的：`# Workaround for installing fonts, which are needed for good rendering of documents`。

**⑤ 拷入仓库并用 uv 安装 olmocr**

[Dockerfile:L46-L51](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/Dockerfile#L46-L51)：

```dockerfile
WORKDIR /build
COPY . /build
ENV UV_INDEX_STRATEGY="unsafe-best-match"
RUN uv pip install --system --no-cache ".[bench]"
```

把整个仓库拷到容器的 `/build`，然后安装本包。注意三个细节：

- 用的是 **uv**（比 pip 快得多的安装器，vLLM 官方镜像自带），`--system` 表示装进系统 Python 而非虚拟环境，`--no-cache` 避免缓存层膨胀。
- `UV_INDEX_STRATEGY="unsafe-best-match"` 是 uv 的索引策略，注释写明是为了解决 setuptools 的依赖解析。
- 安装的是 **`.[bench]`** 而不是 `.[gpu]`——原因如 4.1.1 所述：GPU 三件套基础镜像已有，重复安装毫无必要。而 [pyproject.toml:L92-L106](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/pyproject.toml#L92-L106) 的 `bench` extra 包含 `playwright`、`anthropic`、`flask` 等 14 个包，让镜像同时具备跑 olmOCR-Bench 评测的能力。

**⑥ playwright 与无头浏览器**

[Dockerfile:L53-L54](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/Dockerfile#L53-L54)：`playwright install-deps` 装浏览器运行所需的系统库，`playwright install chromium` 下载 Chromium 本体。这一对命令服务的是评测体系中最硬核的一环——[olmocr/bench/katex/render.py:L28-L29](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/bench/katex/render.py#L28-L29) 中用 playwright 无头浏览器把 LaTeX 公式渲染成图像再做像素级相似度比较（详见 u5-l3）。推理流水线本身（pipeline.py）并不引用 playwright。

**⑦ 冒烟测试与入口**

[Dockerfile:L56-L59](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/Dockerfile#L56-L59)：

```dockerfile
RUN python3 -m olmocr.pipeline --help
ENTRYPOINT ["/bin/bash"]
```

- 第 56 行在**构建期**跑一次 `--help`：如果 olmocr 安装失败或依赖缺失，`docker build` 直接失败，把问题暴露在最便宜的时刻（README 第 294 行也说明 `python -m olmocr.pipeline` 是 `olmocr` 命令的等价形式）。
- 第 59 行覆盖了 `vllm/vllm-openai` 镜像默认的入口（那个入口是直接启动 vLLM 服务器），换成 `bash`——让容器变成一台「预装好一切的 Linux 工作机」。这行是理解 4.3 节 `docker run` 命令形态的钥匙。

#### 4.1.4 代码实践

**实践目标**：亲手构建基础镜像，验证「字体 + poppler + olmocr」三样东西都真的在镜像里。

**操作步骤**：

```bash
# 1. 在仓库根目录构建基础镜像（需要能联网拉取 vllm/vllm-openai 底座，约数 GB，耗时较长，待本地验证）
docker build -t olmocr-base-local -f Dockerfile .

# 2. 启动容器做三连检查：poppler、字体、olmocr CLI
docker run --rm olmocr-base-local \
  -c "pdftoppm -v && ls /usr/share/fonts && python3 -m olmocr.pipeline --help | head -20"
```

注意第 2 步**没有 `--gpus`**：我们只是检查渲染工具和 CLI 能否启动，`--help` 不会触碰 GPU（参考 u2-l1：`main()` 里 GPU 检查发生在填完队列之后）。

**需要观察的现象**：

- `pdftoppm -v` 打印 poppler 版本号（如 `pdftoppm version 24.x`）；
- `ls /usr/share/fonts` 列出 `truetype`、`type1` 等目录，其中能找到微软核心字体；
- `--help` 打印出完整的参数列表。

**预期结果**：三个命令都不报错，说明镜像把「系统层 + Python 层」都封装好了。本环境无 Docker 与网络拉取条件，以上均为「待本地验证」。

#### 4.1.5 小练习与答案

**练习 1**：为什么 Dockerfile 安装 `.[bench]` 而不是 `.[gpu]`？装 `.[gpu]` 会有什么后果？

**参考答案**：基础镜像 `vllm/vllm-openai:v0.11.2` 已自带 `vllm==0.11.2` + PyTorch + CUDA（与 gpu extra 的钉死版本精确一致），再装 `.[gpu]` 只会重复下载安装约 2GB+ 的东西，徒增镜像体积甚至引入版本冲突；`bench` extra 则补齐了评测所需的 playwright、anthropic 等包，使镜像「推理 + 评测」双能力齐备。

**练习 2**：把 `echo "ttf-mscorefonts-installer ..." | debconf-set-selections` 这行删掉再构建，预计会发生什么？

**参考答案**：构建会卡在 `ttf-mscorefonts-installer` 的许可协议交互确认上（或因非交互环境无法确认而失败），因为 Docker 构建没有 TTY 可供应答。该行的作用是把「接受 EULA」预先写入 debconf 数据库实现静默安装。

**练习 3**：如果注释掉 `ENTRYPOINT ["/bin/bash"]` 这行，`docker run` 的行为会有什么不同？

**参考答案**：容器会回落到 `vllm/vllm-openai` 镜像自带的入口（启动一个 vLLM OpenAI 服务器），README 里「`镜像名 -c "olmocr ..."`」这种命令形态就不成立了——`-c` 会被当作 vLLM 服务器脚本的参数而不是传给 bash。这正是本镜像选择 `bash` 入口的原因：让镜像表现得像一台登录即可用的 Linux 机器。

### 4.2 Dockerfile.with-model：把 16GB 模型权重烧进镜像

#### 4.2.1 概念说明

基础镜像跑起来后的第一个动作是**下载模型**（见 u2-l1 流程图）。这里有个 Docker 的天然痛点：**容器文件系统是易失的**——用 `latest` 镜像第一次运行时，约 16GB 的模型权重下载到容器的可写层；容器一删，权重随之蒸发，下次运行又要重新下载 16GB。

`Dockerfile.with-model` 的解法简单直接：**构建时就把模型下好，烙进镜像层**。构建脚本注释写明代价与收益——

[Dockerfile.with-model:L13-L14](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/Dockerfile.with-model#L13-L14)：`# This adds ~16GB to the image size but eliminates runtime downloads`（给镜像增加约 16GB，换取运行时零下载）。README 对外宣传的「~30GB 镜像」= vLLM 底座层 + 字体与包层 + 这 16GB 模型层。

由此形成两种镜像的定位分工：

| | `latest`（基础镜像） | `latest-with-model`（带模型镜像） |
| --- | --- | --- |
| 体积 | 小（不含模型） | 约 30GB |
| 首次运行 | 需联网下载 16GB 模型 | 直接可用 |
| 模型管理 | 灵活：`--model` 传什么下什么 | 固定：镜像里烧的是哪个就是哪个 |
| 适用场景 | 熟悉 Docker/HF 的用户、要换模型做实验、配合外部 `--server` | 开箱即用、批量生产、无外网或弱外网的 GPU 机器 |

#### 4.2.2 核心流程

with-model 的机制分**构建期**与**运行期**两段，缺一不可：

```text
构建期（docker build 时执行一次）：
  ARG MODEL_NAME=allenai/olmOCR-2-7B-1025-FP8     # 构建者可用 --build-arg 换模型
        │
        ▼
  ENV HF_HOME=/opt/models                        # 把 HF 缓存根钉在 /opt/models
  ENV OLMOCR_MODEL=${MODEL_NAME}                 # 记录模型名供后续 RUN 读取
        │
        ▼
  snapshot_download(model, cache_dir='/opt/models/hub')   # 权重下进镜像层
        │
        ▼
  验证 /opt/models/hub/models--allenai--olmOCR-2-7B-1025-FP8 存在并打印体积

运行期（每次 docker run）：
  olmocr 启动 → main() 调 download_model(--model)
        │  （--model 默认值 = allenai/olmOCR-2-7B-1025-FP8，恰好等于镜像里预装的模型）
        ▼
  snapshot_download(repo_id=...) 在 HF_HOME=/opt/models 下查缓存
        │
        ▼
  命中 → 直接返回本地路径，全程不联网
```

#### 4.2.3 源码精读

**① 一行 `FROM` 完成镜像串联**

[Dockerfile.with-model:L2](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/Dockerfile.with-model#L2)：`FROM alleninstituteforai/olmocr:latest`——直接以 4.1 节构建出的官方基础镜像为底座，全部字体与 Python 包零重复安装。

**② 构建期变量与三个环境变量**

[Dockerfile.with-model:L6-L11](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/Dockerfile.with-model#L6-L11)：

```dockerfile
ARG MODEL_NAME=allenai/olmOCR-2-7B-1025-FP8
ENV HF_HOME=/opt/models
ENV TRANSFORMERS_CACHE=/opt/models
ENV OLMOCR_MODEL=${MODEL_NAME}
```

- `ARG MODEL_NAME` 是**构建期**变量：默认烧录最新模型 `olmOCR-2-7B-1025-FP8`，想换模型只需 `docker build --build-arg MODEL_NAME=...`，一个 Dockerfile 可以产出任意模型的镜像。
- `HF_HOME` 决定 `huggingface_hub` 全家（包括 pipeline.py 里的 `snapshot_download`）的缓存根目录；`TRANSFORMERS_CACHE` 是 `transformers` 库的缓存变量，同样指到 `/opt/models`，让两个库的视角一致。
- 一个容易误解的点：`OLMOCR_MODEL` **只在构建期被下面两个 `RUN` 读取，pipeline.py 运行时并不读它**（可在仓库全局搜索验证：该变量仅出现在这个 Dockerfile 里）。真正让运行时「免下载」生效的是 `HF_HOME` + 缓存命中。

**③ 构建期预下载**

[Dockerfile.with-model:L15-L20](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/Dockerfile.with-model#L15-L20)：在构建期用一行 Python 调 `huggingface_hub.snapshot_download`，把模型下载到 `cache_dir='/opt/models/hub'`——这正是 `HF_HOME=/opt/models` 下 `snapshot_download` 的默认缓存位置（`$(HF_HOME)/hub`），构建期与运行期因此指向同一份缓存。

```dockerfile
RUN python -c "from huggingface_hub import snapshot_download; \
    import os; \
    model = os.environ.get('OLMOCR_MODEL'); \
    print(f'Downloading model: {model}'); \
    snapshot_download(model, cache_dir='/opt/models/hub'); \
    print(f'Model {model} successfully downloaded and cached in image')"
```

**④ 构建期自检：HuggingFace 缓存的命名规则**

[Dockerfile.with-model:L23-L28](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/Dockerfile.with-model#L23-L28)：

```dockerfile
RUN python -c "import os; \
    model = os.environ.get('OLMOCR_MODEL').replace('/', '--'); \
    model_path = f'/opt/models/hub/models--{model}'; \
    assert os.path.exists(model_path), f'Model not found at {model_path}'; \
    size = sum(os.path.getsize(os.path.join(dp, f)) for dp, dn, fn in os.walk(model_path) for f in fn) / (1024**3); \
    print(f'Model size: {size:.2f} GB')"
```

这段验证逻辑顺带展示了一条 HuggingFace 缓存的命名约定：仓库 `allenai/olmOCR-2-7B-1025-FP8` 的 `/` 替换成 `--` 后，缓存目录就是 `models--allenai--olmOCR-2-7B-1025-FP8`。如果下载没成功，`assert` 让 `docker build` 立刻失败——又一个「问题暴露在构建期」的设计。最后用 `os.walk` 遍历统计并打印模型体积（GB）。

**⑤ 运行期为什么会命中缓存：pipeline 侧的对接代码**

三个源码点串成闭环：

- [olmocr/pipeline.py:L1211-L1215](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L1211-L1215)：`--model` 的默认值是 `allenai/olmOCR-2-7B-1025-FP8`——**与镜像里预烧的模型一字不差**。所以 `docker run ... -c "olmocr /output ..."` 不写 `--model`，拿到的默认值恰好命中镜像内缓存。
- [olmocr/pipeline.py:L956-L980](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L956-L980)：`download_model()` 按模型路径形态分三支——`s3://`/`gs://`/`weka://` 开头则下载模型目录到本地缓存；本地绝对路径且是目录则直接用；否则视为 HuggingFace 仓库名走 `snapshot_download(repo_id=...)`（第 972 行），带最多 5 次的指数退避重试。
- [olmocr/pipeline.py:L1430-L1437](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L1430-L1437)：`main()` 中仅在使用**内部服务器**（未传 `--server`）时调用 `download_model(args.model)`。`snapshot_download` 在 `HF_HOME=/opt/models` 的容器里查缓存：已存在 → 秒回，不做任何网络下载。这就是 with-model 镜像「免运行时下载」的全部秘密。

#### 4.2.4 代码实践

**实践目标**：利用 `ARG MODEL_NAME` 的可定制性构建一个「烧录指定模型」的镜像，并验证运行时缓存命中。

**操作步骤**：

```bash
# 1. 用 --build-arg 指定要烧进镜像的模型（可换成任何 HF 上的 Qwen2.5-VL 系微调模型，下载耗时取决于网络，待本地验证）
docker build -t olmocr-with-model-custom -f Dockerfile.with-model \
  --build-arg MODEL_NAME=allenai/olmOCR-2-7B-1025-FP8 .

# 2. 启动官方带模型镜像，进容器验证缓存命中（无需 GPU）
docker run -it alleninstituteforai/olmocr:latest-with-model
```

进入容器后执行：

```bash
python -c "from huggingface_hub import snapshot_download; \
print(snapshot_download('allenai/olmOCR-2-7B-1025-FP8'))"
```

**需要观察的现象**：命令几乎立即返回（无下载进度条），打印出的路径形如 `/opt/models/hub/models--allenai--olmOCR-2-7B-1025-FP8/snapshots/<提交哈希>`。

**预期结果**：路径前缀是 `/opt/models/hub/`，证明 `HF_HOME=/opt/models` 生效且缓存命中；这也解释了为什么 olmocr 流水线启动时模型一步就绪。若打印出的路径在 `/root/.cache` 下且伴随长时间下载，说明缓存没有命中（例如传了与镜像内预装模型不同的 `--model`）。构建与运行两步均涉及大体积下载，本环境无法执行，全部「待本地验证」。

**一个注意点**：官方发布镜像按此 Dockerfile 的 `ARG` 默认值构建，理应烧录的是 `olmOCR-2-7B-1025-FP8`；但镜像发布方理论上可以在构建时覆盖该参数，所以严谨的做法是以 `docker run` 后查看 `/opt/models/hub/` 下实际的 `models--*` 目录名为准（`ls /opt/models/hub/` 一看便知）。

#### 4.2.5 小练习与答案

**练习 1**：`OLMOCR_MODEL` 这个环境变量在容器运行时被 pipeline.py 读取吗？它存在的意义是什么？

**参考答案**：不读取。在仓库源码中搜索 `OLMOCR_MODEL` 只在 Dockerfile.with-model 里出现，用途是构建期两个 `RUN` 指令读取它来下载和验证模型。运行时免下载真正依赖的是 `HF_HOME=/opt/models` + `--model` 默认值与预装模型一致带来的缓存命中。它的意义是把 `ARG MODEL_NAME` 的值「传递」给同一镜像构建过程中的后续 `RUN` 步骤。

**练习 2**：在 with-model 容器里运行 `olmocr /output --markdown --pdfs /input/x.pdf --model allenai/olmOCR-7B-0725-FP8`（注意传了一个镜像里没有的旧模型），会发生什么？

**参考答案**：`download_model` 里的 `snapshot_download` 在 `/opt/models/hub` 找不到 `models--allenai--olmOCR-7B-0725-FP8`，缓存不命中，于是开始联网下载约十几 GB 的旧模型权重到**容器的可写层**。下载完成后本次运行可用，但容器删除后即丢失；这提醒我们 with-model 镜像的价值依赖于「运行的模型 = 镜像预装的模型」。

**练习 3**：`latest` 基础镜像 + 外部 `--server` 的组合，还需要下载模型吗？

**参考答案**：不需要。[olmocr/pipeline.py:L1430-L1437](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L1430-L1437) 中，`download_model` 只在 `use_internal_server`（未传 `--server`）时被调用；外部服务器分支 `model_name_or_path = None`，模型加载发生在远端服务器上。这个组合下 with-model 镜像的 16GB 完全是浪费，`latest` 才是正确选择。

### 4.3 docker run 用法：从 ENTRYPOINT 读懂命令形态

#### 4.3.1 概念说明

README 的 Docker 命令示例里有一个让初学者困惑的细节：镜像名后面跟着一个孤零零的 `-c "olmocr ..."`。答案藏在 [Dockerfile:L59](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/Dockerfile#L59) 的 `ENTRYPOINT ["/bin/bash"]` 里：

> docker run 写在镜像名之后的参数，全部是**传给 bash 的参数**。`-c "olmocr ..."` 的意思是「bash，请把引号里这条命令当作 shell 命令执行」。

漏写 `-c` 会怎样？bash 会把 `"olmocr ..."` 当作一个**脚本文件名**去尝试打开执行，直接报 `No such file or directory`。这是使用官方镜像时最常见的翻车点。

另外两个前置认知：

- **`--gpus all`** 要求宿主机已装 NVIDIA 驱动与 NVIDIA Container Toolkit（`nvidia-container-toolkit`）。GPU 驱动在宿主机、CUDA 库在镜像内，由 toolkit 在运行时把驱动接进容器——镜像本身不含驱动。
- **输出必须落到挂载卷**。容器可写层随容器删除而消失，所以 olmocr 的 workspace（结果 JSONL、markdown 输出）必须写在 `-v` 挂载进来的路径下，否则跑完一删容器，成果全没了。

#### 4.3.2 核心流程

把 README 的示例命令逐段拆开：

```bash
docker run --gpus all \
  -v $(pwd):/workspace \
  alleninstituteforai/olmocr:latest-with-model \
  -c "olmocr /workspace/output --markdown --pdfs /workspace/sample.pdf"
```

| 片段 | 归属 | 作用 |
| --- | --- | --- |
| `--gpus all` | docker 参数 | 把宿主机全部 GPU 暴露给容器（需 NVIDIA Container Toolkit） |
| `-v $(pwd):/workspace` | docker 参数 | 把宿主机当前目录挂载为容器内 `/workspace`；宿主机的 `sample.pdf` 因此出现在容器内 |
| `alleninstituteforai/olmocr:latest-with-model` | 镜像名 | ENTRYPOINT 是 bash |
| `-c "..."` | **bash 的参数** | bash 执行引号内的命令 |
| `/workspace/output` | olmocr 的 workspace 位置参数 | 容器内路径；对应宿主机 `./output` |
| `--pdfs /workspace/sample.pdf` | olmocr 参数 | 输入 PDF，容器内路径 |

#### 4.3.3 源码精读

**① 拉取镜像：两种选择**

[README.md:L388-L398](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/README.md#L388-L398)：README 明确标注带模型镜像「large, includes the model, ~30GB」，同时为「想自己管理模型下载的高级用户」提供不含模型的基础镜像。这个 ~30GB 与 Dockerfile.with-model 注释里的 ~16GB 并不矛盾：16GB 是**模型层**增量，30GB 是整个镜像（vLLM 底座 + 字体与包 + 模型）的总量。

**② 单文件 Quick Start 与多文件批处理**

[README.md:L400-L417](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/README.md#L400-L417) 给出两个模板：

```bash
# 单 PDF：当前目录整体挂载为 /workspace，输出落在宿主机 ./output/
docker run --gpus all \
  -v $(pwd):/workspace \
  alleninstituteforai/olmocr:latest-with-model \
  -c "olmocr /workspace/output --markdown --pdfs /workspace/sample.pdf"

# 多 PDF：输入输出分开挂载，olmocr 的 workspace 直接是 /output
docker run --gpus all \
  -v /path/to/pdfs:/input \
  -v /path/to/output:/output \
  alleninstituteforai/olmocr:latest-with-model \
  -c "olmocr /output --markdown --pdfs /input/*.pdf"
```

第二个模板里 `--pdfs /input/*.pdf` 的通配符是由**容器内的 bash** 展开的（因为它写在传给 `bash -c` 的字符串里），列出的是挂载进来的 `/input` 下所有 PDF。而 olmocr 的 workspace 参数写的是容器内路径 `/output`，因此 u1-l3 学过的五大产物（队列索引、done 标记、worker 锁、results JSONL、markdown 输出）全部落在宿主机的 `/path/to/output` 里。

**③ 交互模式**

[README.md:L419-L423](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/README.md#L419-L423)：`docker run -it --gpus all ...` 不带任何命令，`-i`（交互）+ `-t`（分配终端）让 bash 直接进入交互 shell——这正是 ENTRYPOINT 选择 bash 换来的便利，非常适合探索镜像内部（比如 4.2.4 实践里查模型缓存）与调试。

#### 4.3.4 代码实践

**实践目标**：不依赖 README 原样照抄，而是理解每个参数后，写出针对「自己机器上某个 PDF」的完整命令。

**操作步骤**（设你的 PDF 在 `~/docs/report.pdf`）：

```bash
# 0. 前置：宿主机装好 NVIDIA 驱动和 nvidia-container-toolkit（一次性工作，略）

# 1. 拉镜像（约 30GB，耐心等待）
docker pull alleninstituteforai/olmocr:latest-with-model

# 2. 准备输入输出目录
mkdir -p ~/olmocr-docker/input ~/olmocr-docker/output
cp ~/docs/report.pdf ~/olmocr-docker/input/

# 3. 完整运行命令
docker run --gpus all \
  -v ~/olmocr-docker/input:/input \
  -v ~/olmocr-docker/output:/output \
  alleninstituteforai/olmocr:latest-with-model \
  -c "olmocr /output --markdown --pdfs /input/report.pdf"
```

**需要观察的现象**：

1. 容器启动后先输出「Starting pipeline」类日志，然后是 vLLM 服务器启动日志（uvicorn 端口监听就绪）——因为默认模式是内部 vLLM 子进程（u3-l3）；
2. 模型加载很快完成（因为权重已在镜像内，无下载日志）；
3. 逐页转换日志滚动，最后打印总结。

**预期结果**：宿主机的 `~/olmocr-docker/output/` 下出现 `results/`（Dolma JSONL）与 `markdown/`（Markdown 输出）等 workspace 产物，`markdown/` 里的 `.md` 文件即转换结果。对照 u2-l8：若某页重试耗尽会走 pdftotext fallback 并在 JSONL 中带上 `is_fallback` 标记。本环境无 GPU 与 Docker，以上流程「待本地验证」。

**无 GPU 机器的替代路径**：基于 [olmocr/pipeline.py:L1424-L1437](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/pipeline.py#L1424-L1437)，传了 `--server` 时不做 GPU 检查、不下载模型、不启动本地 vLLM，因此理论上 `docker run`（去掉 `--gpus`，镜像用轻量的 `latest`）加 `-c "olmocr /output --server https://<某vLLM服务>/v1 --model allenai/olmOCR-2-7B-1025-FP8 --markdown --pdfs /input/report.pdf"` 也能跑通——这是从源码推得的用法（README 未给此组合的示例），「待本地验证」。

#### 4.3.5 小练习与答案

**练习 1**：把命令写成 `docker run --gpus all -v $(pwd):/workspace 镜像名 "olmocr /workspace/output --pdfs ..."`（漏了 `-c`）会发生什么？

**参考答案**：`ENTRYPOINT` 是 `/bin/bash`，镜像名后的参数整体是 bash 的 argv。没有 `-c` 时，bash 把 `"olmocr /workspace/output ..."` 整个字符串当作**要执行的脚本文件名**去打开，因文件不存在而报错退出。`-c` 是告诉 bash「把后面这串当作命令来执行」。

**练习 2**：多 PDF 示例里，`/output` 下的结果为什么在你宿主机的 `/path/to/output` 里能看到？

**参考答案**：`-v /path/to/output:/output` 是 bind mount——容器内 `/output` 与宿主机 `/path/to/output` 是同一份文件的两种路径视角，写入双向可见。这也绕过了容器可写层易失的问题：即使删除容器，workspace 产物仍在宿主机。

**练习 3**：`docker run -it --gpus all alleninstituteforai/olmocr:latest-with-model` 进入容器后，用什么命令快速确认「这个镜像里烧的是哪个模型」？

**参考答案**：`ls /opt/models/hub/` 查看 `models--<org>--<name>` 目录（如 `models--allenai--olmOCR-2-7B-1025-FP8`）；也可 `echo $HF_HOME` 确认缓存根、`echo $OLMOCR_MODEL` 看构建期记录的模型名（注意后者只是构建标记，运行时以缓存目录为准）。

## 5. 综合实践

**任务**：写一份《olmOCR Docker 部署决策说明》，包含三部分产出。

**第一部分：镜像选型说明（书面）**

对比 [Dockerfile](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/Dockerfile#L1-L59) 与 [Dockerfile.with-model](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/Dockerfile.with-model#L1-L30)，用 150 字以内说明 `latest` 与 `latest-with-model` 各适合什么场景。参考要点（先自己写，再对照）：

- `latest`：约数 GB，自己控制模型（配合 `--model`、外部 `--server`、或挂载缓存卷复用下载）；适合频繁换模型做实验、或已有 HF 缓存/远端服务的用户；缺点是每次新容器首次运行都要等 16GB 下载。
- `latest-with-model`：约 30GB，零运行时下载、断外网也能跑、批量生产节点即拉即用；缺点是体积大、模型固定（除非用 `--build-arg` 自己重建）、镜像升级要重新构建模型层。
- 决策关键：**模型是否已知且固定** + **是否介意每次运行的下载等待**。

**第二部分：完整命令（动手）**

为「自己机器上任意一个 PDF」写出完整的转换命令，要求：

1. 不抄 README 原文（至少把挂载路径换成自己的目录）；
2. 输出目录与输入目录分开挂载；
3. 在心里（或注释里）逐段解释 `--gpus all`、两个 `-v`、镜像名、`-c`、workspace 参数的作用；
4. 运行后检查宿主机输出目录中是否出现 `results/` 与 `markdown/`。

模板骨架（路径请自行替换）：

```bash
docker run --gpus all \
  -v <你的PDF目录>:/input \
  -v <你的输出目录>:/output \
  alleninstituteforai/olmocr:latest-with-model \
  -c "olmocr /output --markdown --pdfs /input/<你的文件>.pdf"
```

**第三部分：扩展实验（选做）**

用 `--build-arg MODEL_NAME` 从本仓库构建一个烧录指定模型的镜像，并对比它与你第一部分选型结论的一致性。若本机资源不足，说明计划并标注「待本地验证」即可。

## 6. 本讲小结

- 官方 Docker 方案的本质是**依赖继承**：基础镜像直接 `FROM vllm/vllm-openai:v0.11.2`（与 gpu extra 钉死的 vLLM 版本精确一致），GPU 栈零重复安装，olmOCR 只需补字体层和 Python 包层。
- Dockerfile 里最难读的一段（`update-alternatives` 切换 Python）只是为了**在非标准 Python 的镜像里让 apt 能装字体**；`debconf-set-selections` 预填微软字体 EULA 是让构建非交互化的关键一行。字体清单与 README 的手工安装清单完全一致。
- 构建期装的是 `.[bench]` 而非 `.[gpu]`，并附带 playwright + chromium，使镜像同时具备推理与 olmOCR-Bench 评测能力；`python3 -m olmocr.pipeline --help` 冒烟测试把安装问题暴露在构建期。
- with-model 镜像用约 16GB 体积换取运行时零下载，机制是**构建期 `snapshot_download(cache_dir='/opt/models/hub')` + 运行期 `HF_HOME=/opt/models` 缓存命中 + `--model` 默认值与预装模型一致**三者的精确配合；`OLMOCR_MODEL` 只是构建期标记，pipeline 运行时不读它。
- `ENTRYPOINT ["/bin/bash"]` 决定了 docker run 的命令形态：镜像名后的参数是给 bash 的，`-c` 千万不能漏；输出必须写进挂载卷，否则随容器删除而丢失。
- 容器只是「打包好的单机环境」：docker run 的一次运行仍走 u2-l1 的完整流水线（内部 vLLM 子进程 + workers），多机扩展依旧靠 u3-l1 的 WorkQueue，与 Docker 无关但可以无缝组合。

## 7. 下一步学习建议

本讲是单元 3（工作队列与可扩展部署）的最后一篇。建议：

1. **下一讲进入单元 4**，从 [u4-l1 anchor 文本提取](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/olmocr/prompts/anchor.py) 开始——它在当前流水线中的新角色是 pdftotext fallback 的来源（u2-l6 的兜底路径），也与本讲镜像中预装的 poppler 工具直接相关。
2. **回顾串联**：把本讲与 u3-l4 Beaker 对照阅读会发现，Beaker 任务规格里的镜像（u3-l4「镜像版本与安装版本绑定」）正是本讲的 Docker 产物——容器化既是单机易用性方案，也是集群分发的载体。
3. **动手延伸**：若你有兴趣改造镜像（例如加入自定义字体支持其他语言文档），先精读 [Dockerfile:L22-L35](https://github.com/allenai/olmocr/blob/f7cfe4c22098b154c76b6ec950d1c0a464eecf8d/Dockerfile#L22-L35) 的字体清单，思考字体缺失会如何影响 u2-l3 讲过的页面渲染质量，再设计自己的构建实验。
