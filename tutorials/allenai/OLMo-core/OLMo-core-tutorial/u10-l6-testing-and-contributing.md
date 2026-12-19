# u10-l6 测试体系与贡献流程

## 1. 本讲目标

学完本讲，你应该能够：

1. 说出 `src/test` 的三条组织约定（目录镜像、文件命名 `*_test.py`、函数命名 `test_*`）与一条写作原则（CPU 优先、快速、确定性）。
2. 用 `pytest.mark.parametrize` 写出覆盖多配置的测试，理解参数 `id` 与参数级 `marks` 的配合——让同一个测试在纯 CPU 机器上照常运行、在多 GPU 机器上自动加练 NCCL。
3. 读懂 `olmo_core.testing` 包：能力探测标志（`has_cuda`、`has_fla`……）、`requires_*` 装饰器族、`BACKENDS` 双后端参数表，以及 `run_distributed_test()` 如何在 pytest 内部拉起真实的多进程分布式环境。
4. 掌握 OLMo-core 测试的两大方法论：**共享 helper 模块**（`src/test/nn/ddp/helpers.py`）与**单进程参照对拍**（用已知正确的单机实现验证分布式实现）。
5. 精读四个最新回归测试，分别对应 #957（全局 token 数损失归一化）、#967（KDA 衰减参数 FP32 保留）、#973（梯度钩子弱引用）、#936（多模态损失分组加权归一化）。
6. 独立走完一次贡献：Sphinx 风格 docstring、`CHANGELOG` 更新、`make style-check / lint-check / type-check` 三连检，直到提交 PR。

## 2. 前置知识

本讲默认你已具备以下基础（不熟悉的术语先在这里补齐）：

- **pytest 基础**：用例收集、`@pytest.mark.parametrize`（参数化）、`pytest.raises`（断言异常）、`caplog`（捕获日志）、fixture 与 `conftest.py`（共享夹具文件）。fixture 是 pytest 的「测试前置条件」机制：在测试运行前准备资源、运行后清理。
- **u1-l2 已建立的环境认知**：可选依赖按 extras 拆分；GPU 测试无 GPU 时自动跳过。本讲会展开其实现机制。
- **u6-l3 的回调系统**：`Callback` 基类与 `post_step()` 等钩子。本讲综合实践要给你在 u6-l3 写的自定义回调补测试。
- **u6-l2 / u7-l1 的分布式认知**：DDP/FSDP 的「梯度平均」契约、损失按全局 token 数归一化的动机。有了它们你才能理解本讲的测试**到底在验证什么**。
- **u7-l3 的分布式工具**：`init_distributed()`、`reduce_distributed_failure_flag()`（失败标记同步）——本讲的测试会直接复用这些原语。

新术语：

- **对拍 / 参照法（parity test）**：写一个「已知正确但只能单机/很慢」的参照实现，断言被测的分布式实现与参照逐位（或容差内）一致。这是本讲反复出现的方法。
- **回归测试（regression test）**：为某个具体 bug 编写的测试，它的存在保证该 bug 永不复发；测试名或注释通常会指向修复它的 PR。
- **弱引用（weakref）**：不增加对象引用计数的引用。若对象的普通引用全部消失，弱引用会自动变成 `None`——`distributed_test.py` 用它检测「梯度钩子是否偷偷把 DDP wrapper 拽在内存里不放」。

## 3. 本讲源码地图

| 文件 | 角色 |
| --- | --- |
| [CONTRIBUTING.md](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/CONTRIBUTING.md) | 贡献指南：环境、测试约定、检查命令、PR 流程 |
| [AGENTS.md](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/AGENTS.md) | 代码风格与 Sphinx docstring 规范（含玩具示例） |
| [Makefile](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/Makefile) | `make style / style-check / lint-check / type-check / checks` 的定义处 |
| [pyproject.toml](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/pyproject.toml) | black/isort/ruff/mypy/pytest 的全部工具配置 |
| [src/olmo_core/testing/utils.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/testing/utils.py) | 能力探测标志 + `requires_*` 标记工厂 + `BACKENDS`/`DEVICES` 参数表 |
| [src/olmo_core/testing/distributed.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/testing/distributed.py) | `run_distributed_test()`：在 pytest 里拉起多进程分布式环境 |
| [src/olmo_core/testing/\_\_init\_\_.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/testing/__init__.py) | 测试工具的门面：统一再导出（u1-l3 讲过的「门面模式」） |
| [src/test/conftest.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/conftest.py) | 全局 fixture：S3/GCS 临时目录（自带清理）、TinyModel |
| [src/test/nn/ddp/helpers.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/ddp/helpers.py) | 共享测试 helper：OLMoDDP block 的构建、确定性路由替换 |
| [src/test/nn/ddp/model_test.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/ddp/model_test.py) | OLMoDDPModel 回归：KDA 衰减参数 FP32 保留（#967） |
| [src/test/nn/parallel/distributed_test.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/parallel/distributed_test.py) | MultiGroupDDP 对拍套件：梯度一致性 + wrapper 弱引用释放回归（#973） |
| [src/test/train/train_module/transformer/train_module_test.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/train/train_module/transformer/train_module_test.py) | 全局 token 数损失归一化对拍（#957） |
| [src/test/train/train_module/transformer/group_loss_test.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/train/train_module/transformer/group_loss_test.py) | 多模态分组损失加权归一化的 CPU 证明（#936，u11-l1 的测试依据） |
| [src/test/train/callbacks/speed_monitor_test.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/train/callbacks/speed_monitor_test.py) | 回调测试范例：parametrize + `SimpleNamespace` 桩 + `caplog` |
| [src/test/train/callbacks/callback_order_test.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/train/callbacks/callback_order_test.py) | 回调顺序契约测试：priority 断言 + mock |

## 4. 核心概念与源码讲解

### 4.1 pytest 约定：src/test 的组织方式

#### 4.1.1 概念说明

OLMo-core 的测试组织只有三条约定加一条原则，全部写在 CONTRIBUTING.md 的 Test conventions 小节：

1. **目录镜像**：测试放在 `src/test` 下，路径与被测代码一一镜像——`src/olmo_core/nn/rope.py` 的测试住在 `src/test/nn/rope_test.py`。找某功能的测试时不需要搜索，直接按源码路径「翻译」即可。
2. **文件命名 `*_test.py`**：pytest 靠文件名模式发现测试模块，项目统一用后缀式命名。
3. **函数命名 `test_*`，parametrize 优先**：多条用例共享同一份测试体，用参数化展开而不是复制粘贴。
4. **原则**：**优先写能在纯 CPU 环境跑的、快速且确定性的测试**（CONTRIBUTING 原文："Favor fast, deterministic tests that can run on CPU-only environments whenever possible"）。GPU 用例是锦上添花，CPU 用例才是底盘。

为什么强调 CPU 优先？因为训练库的开发迭代高频发生在无 GPU 的笔记本/CI 容器上；一个只有 8 卡机器才能跑的测试，对绝大多数贡献者等于不存在。

#### 4.1.2 核心流程

pytest 从命令行到执行用例的收集链路（结合本仓库配置）：

1. 读取 [pyproject.toml:L206-L222](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/pyproject.toml#L206-L222) 的 `[tool.pytest.ini_options]`：`testpaths = "src/test/"` 决定默认搜索根；`markers = ["gpu"]` 注册 `gpu` 标记（未注册的 mark 会产生警告）；`filterwarnings` 压掉 huggingface_hub、torchao、torch DCP 等第三方库的已知噪音警告，保持输出干净。
2. 递归发现匹配命名模式的测试文件（本仓库约定 `*_test.py`）。
3. 在每个文件里收集 `test_*` 函数，以及匹配 `python_classes = ["Test*", "*Test"]`（[pyproject.toml:L208](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/pyproject.toml#L208)）的测试类。
4. 对每个 `@pytest.mark.parametrize` 装饰的函数，把参数集合做笛卡尔积展开成独立用例，每个用例获得一个 `id`（默认由参数值生成；可用 `pytest.param(..., id=...)` 定制，见下方源码）。
5. 执行时套用每个用例携带的 marks：`skipif` 决定跳不跳、`pytest.mark.gpu` 决定 `-m gpu` 能不能筛中它。

#### 4.1.3 源码精读

**约定原文**。[CONTRIBUTING.md:L57-L66](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/CONTRIBUTING.md#L57-L66) 写明：新测试模块放 `src/test`、命名 `*_test.py`、镜像包结构（原文示例恰好就是 `rope.py` → `rope_test.py`）；函数命名 `test_*` 且优先 parametrize；GPU 场景用 `gpu` marker 配 `@requires_gpu` 等 helper，`pytest -m gpu` 显式聚焦、`pytest -m "not gpu"` 在纯 CPU 机器上排除。

**parametrize 的标准姿势**——[src/test/train/callbacks/speed_monitor_test.py:L12-L23](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/train/callbacks/speed_monitor_test.py#L12-L23)：

```python
@pytest.mark.parametrize(
    ("device_name", "expected"),
    [
        ("NVIDIA B200", int(4.5e15 * 0.5)),
        ("NVIDIA B300", int(4.5e15 * 0.5)),
        ...
    ],
)
def test_gpu_peak_flops_uses_dense_bf16_spec(device_name: str, expected: int):
    assert get_device_peak_flops_per_second(device_name, using_half_precision=True) == expected
```

这段代码把「同一断言 × 5 种设备名」压缩成一个测试函数，每个参数组合成为一个独立用例、独立报告通过/失败。

**参数级 marks：精细控制哪个参数在什么硬件上跑**——[src/test/nn/parallel/distributed_test.py:L806-L832](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/parallel/distributed_test.py#L806-L832)：

```python
# This test uses world_size=4, so the NCCL backend needs four GPUs (one per rank); the CPU/gloo
# backend runs the four ranks as plain processes. Gate only the NCCL param so gloo still runs.
@pytest.mark.parametrize(
    "backend",
    [
        pytest.param("gloo", id="backend=GLOO"),
        pytest.param(
            "cuda:nccl,cpu:gloo",
            id="backend=NCCL",
            marks=(pytest.mark.gpu, pytest.mark.skipif(
                torch.cuda.device_count() < 4,
                reason="parameter-process-group routing over 4 ranks requires four GPUs")),
        ),
    ],
)
def test_reduce_scatter_uses_parameter_process_group(backend): ...
```

注意这里的设计取舍：**不给整个测试函数打 gpu 标记，而是只给 NCCL 这个参数打**。gloo 参数无任何 marks——纯 CPU 机器上 4 个 rank 照样以普通进程跑起来；NCCL 参数才被 `gpu` 标记与 `skipif(<4 GPU)` 双重门控。这正是不变式「CPU 机器不能变瞎」的落地。

**conftest.py 夹具**：[src/test/conftest.py:L27-L50](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/conftest.py#L27-L50) 定义了 `s3_checkpoint_dir` / `gcs_checkpoint_dir` 两个夹具：生成带 UUID 的临时远端目录，测试结束后无论成败都在 teardown 里 `clear_directory(force=True)` 清理（凭据缺失时静默放过）。这是「测试不留下垃圾」的通用写法——yield 前是准备、yield 后是清理。

#### 4.1.4 代码实践

**实践目标**：亲眼看见 parametrize 如何展开成带 id 的用例，以及 marks 如何在无 GPU 机器上把 NCCL 用例变为 skip。

**操作步骤**：

1. `pytest --collect-only -q src/test/nn/parallel/distributed_test.py` —— 只收集不执行，观察 `test_grad_parity[backend=GLOO]` 与 `test_grad_parity[backend=NCCL]` 这类成对出现的用例 id（id 来自 `pytest.param(..., id="backend=...")`）。
2. `pytest -v src/test/train/callbacks/speed_monitor_test.py` —— 观察 5 个设备参数各自生成一个用例。
3. `pytest -m "not gpu" -v src/test/nn/parallel/distributed_test.py` —— 在 CPU 机器上跑，观察 NCCL 参数的用例被 skip、GLOO 用例正常执行。
4. `pytest -v -k "GLOO and grad_parity" src/test/nn/parallel/distributed_test.py` —— 用关键词表达式只跑其中一个用例。

**需要观察的现象**：第 1 步列出的是用例「名单」；第 3 步里被 marks 门控的用例显示为 skipped（`s`），且 skip 原因就是 `skipif` 里的 `reason` 字符串。

**预期结果**：GLOO 用例全部可收集、可执行；NCCL 用例可收集，但在无多 GPU 环境下跳过。具体终端输出格式各版本 pytest 略有差异，**待本地验证**。

#### 4.1.5 小练习与答案

**练习 1**：你给 `src/olmo_core/nn/rope.py` 新增了一个缩放模式，测试文件应放在哪里、叫什么名字？

**答案**：`src/test/nn/rope_test.py`。目录按源码路径镜像，文件名遵守 `*_test.py` 后缀约定——这恰好是 [CONTRIBUTING.md:L59](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/CONTRIBUTING.md#L59) 原文举的例子。

**练习 2**：`pytest -m "not gpu"` 是什么意思？项目在什么场合用它？

**答案**：只运行**没有** `gpu` 标记的用例。CI 的集成测试就用它兜底（`.github/workflows/main.yml` 中对 `src/integration_tests/` 的调用带 `-m "not gpu"`），CONTRIBUTING 也建议纯 CPU 机器这样排除 GPU 用例。

**练习 3**：如果把 `test_reduce_scatter_uses_parameter_process_group` 上的参数化改成整个函数打 `@pytest.mark.gpu`，会损失什么？

**答案**：损失 gloo 参数在 CPU 机器上的覆盖。gloo 用 4 个普通进程就能跑通 4-rank 的进程组路由逻辑，函数级标记会把它一并挡在 CPU 环境之外；参数级 marks 才能做到「NCCL 门控、gloo 放行」。

### 4.2 olmo_core.testing：能力探测与分布式测试工具箱

#### 4.2.1 概念说明

`olmo_core.testing` 包解决的问题是：**同一套测试，要同时在三种环境里有意义**——纯 CPU 开发机（跑不了任何 GPU 用例）、单 GPU 工作站、多 GPU 集群；而且其中不少用例还依赖 flash-attn、grouped_gemm、flash-linear-attention 等可选扩展。它分两层提供答案：

- [testing/utils.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/testing/utils.py)：**导入时做一次能力探测**，把「有没有 CUDA / 有没有某可选库」记成布尔标志；再用这些标志生产 `requires_*` 装饰器和 `BACKENDS`、`DEVICES` 等参数表。
- [testing/distributed.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/testing/distributed.py)：`run_distributed_test()` 在 pytest 进程内**拉起真实的多进程分布式环境**（默认 CPU + gloo，双 rank），让分布式正确性测试不用等 GPU 集群。

两个文件经 [testing/\_\_init\_\_.py:L1-L37](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/testing/__init__.py#L1-L37) 统一再导出，测试代码只写 `from olmo_core.testing import ...`。

#### 4.2.2 核心流程

`run_distributed_test(func, ...)` 的执行时序（[testing/distributed.py:L111-L147](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/testing/distributed.py#L111-L147)）：

```text
run_distributed_test(func, world_size=2, backend="gloo", ...)
 ├─ start_method = "fork" if backend == "gloo" else "spawn"   # L125-L126
 ├─ primary_port = _find_open_port()                          # 从 29500–30000 的洗牌队列取空闲端口
 └─ mp.start_processes(_init_process, nprocs=world_size)      # 拉起 world_size 个子进程
       每个子进程（L60-L108）：
       ├─ setdefault OLMO_NUM_NODES=1 / OLMO_LOCAL_WORLD_SIZE / OLMO_LOCAL_RANK
       ├─ init_distributed(backend, tcp://127.0.0.1:<port>, rank, timeout=120s)
       ├─ 给日志记录注入 "[rank N]" 前缀（默认仅 rank 0 输出 DEBUG）
       ├─ func(*args, **kwargs)          ← 你要验证的逻辑，跑在每个 rank 里
       └─ finally: dist.destroy_process_group()   # 无论成败都拆进程组
```

配套细节：

- **端口管理**（[distributed.py:L23-L57](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/testing/distributed.py#L23-L57)）：把 29500–30000 洗牌进一个队列轮转取用，取到后探测是否被占用，最多尝试 10 次。并行跑多个分布式测试时不会互相抢端口。
- **能力探测**（[utils.py:L18-L36](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/testing/utils.py#L18-L36)）：`has_cuda`、`has_multiple_gpus`、`has_flash_attn_2`、`has_torch_grouped_mm` 等标志在模块导入时一次性求值；可选库用 try/except 探测，例如 [utils.py:L47-L53](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/testing/utils.py#L47-L53) 对 `grouped_gemm` 的导入尝试。
- **标记工厂**（[utils.py:L106-L124](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/testing/utils.py#L106-L124)）：`GPU_MARKS = (pytest.mark.gpu, pytest.mark.skipif(not has_cuda, reason=...))`——注意 **gpu 标记本身不产生跳过**，它只是给 CI 的 `-m gpu` 筛选用的标签；真正让纯 CPU 机器跳过的是配套的 `skipif`。`requires_gpu` / `requires_multi_gpu` 等装饰器只是把这些 marks 逐个套到函数上，避免每处手写。
- **BACKENDS 参数表**（[utils.py:L350-L357](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/testing/utils.py#L350-L357)）：`[pytest.param("gloo", id="backend=GLOO"), pytest.param("cuda:nccl,cpu:gloo", id="backend=NCCL", marks=MULTI_GPU_MARKS)]`。`"cuda:nccl,cpu:gloo"` 是 PyTorch `init_process_group` 支持的「设备:后端」复合字符串——表达「有 CUDA 用 NCCL、否则 gloo」；NCCL 条目带 `MULTI_GPU_MARKS`，无多 GPU 时自动跳过。

#### 4.2.3 源码精读

**run_distributed_test 主体**——[src/olmo_core/testing/distributed.py:L111-L147](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/testing/distributed.py#L111-L147)：

```python
def run_distributed_test(func, world_size=2, log_from_all_ranks=False,
                         backend="gloo", start_method=None, ...):
    """This runs the `func` in a simulated distributed environment."""
    if start_method is None:
        start_method = "fork" if backend == "gloo" else "spawn"
    ...
    mp.start_processes(_init_process, args=(...func, func_args, func_kwargs...),
                       nprocs=world_size, start_method=start_method)
```

函数体极薄：选进程启动方式、找端口、把 `func` 连同参数交给 `mp.start_processes`。所有脏活在 `_init_process` 里。

**每个 rank 的初始化**——[src/olmo_core/testing/distributed.py:L71-L83](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/testing/distributed.py#L71-L83)：

```python
assert world_size > 1
os.environ.setdefault(OLMO_NUM_NODES_ENV_VAR, "1")
os.environ.setdefault(OLMO_LOCAL_WORLD_SIZE_ENV_VAR, str(world_size))
os.environ.setdefault(OLMO_LOCAL_RANK_ENV_VAR, str(process_rank))
init_distributed(backend=backend, timeout=datetime.timedelta(seconds=120),
                 init_method=f"tcp://{primary_addr}:{primary_port}",
                 world_size=world_size, rank=process_rank)
```

子进程用 `setdefault` 补齐 u7-l3 讲过的三个 OLMO 环境变量（不覆盖外层已有值），再用 `tcp://` init_method 与 120 秒超时调用项目自己的 `init_distributed()`——所以测试环境与真实训练环境走的是**同一条初始化代码路径**。

**rank 感知日志**——[distributed.py:L85-L101](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/testing/distributed.py#L85-L101)：替换 `logging.LogRecord` 工厂给每条日志注入 `local_rank` 字段，格式化为 `[rank N] 时间:模块:行号:级别: 消息`；默认只有 rank 0 输出 DEBUG 日志，`log_from_all_ranks=True` 可全员开闸。分布式测试卡死时，这个前缀就是定位「哪个 rank 没到齐」的第一线索。

**兜底清理**——[distributed.py:L105-L108](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/testing/distributed.py#L105-L108)：

```python
try:
    func(*(func_args or []), **(func_kwargs or {}))
finally:
    dist.destroy_process_group()
```

`func` 抛断言失败也没关系——进程组照常销毁，失败信息由 pytest 汇总报告。

**一段值得模仿的测试注释**——[src/test/nn/parallel/distributed_test.py:L53-L60](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/parallel/distributed_test.py#L53-L60)：

```python
def _device_for_backend() -> torch.device:
    # BACKENDS passes the multi-backend string "cuda:nccl,cpu:gloo" for the NCCL case, so an
    # equality check against "nccl" would fall through to CPU; use the substring-aware helper.
    if backend_supports_cuda():
        device = torch.device(f"cuda:{dist.get_rank()}")
```

好的测试代码会替未来的自己解释「为什么这么写」：这里记录了复合后端字符串带来的判断陷阱（`== "nccl"` 会误判），必须用 `backend_supports_cuda()`。写测试时留下这类注释，是 OLMo-core 的实际风格。

#### 4.2.4 代码实践

**实践目标**：写出你的第一个 `run_distributed_test` 双 rank 测试，并验证它在纯 CPU 上通过。

**操作步骤**：

1. 在任意可被 pytest 发现的位置新建测试文件（例如本地练习可放在临时目录，直接以文件路径调用 pytest；若真正贡献进仓库，则按 4.1 的镜像约定放）。以下为**示例代码**（仿照 [group_loss_test.py:L149-L155](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/train/train_module/transformer/group_loss_test.py#L149-L155) 的调用形态）：

```python
import torch
import torch.distributed as dist

from olmo_core.testing.distributed import run_distributed_test


def _run_all_gather_parity():
    rank = dist.get_rank()
    world_size = dist.get_world_size()
    local = torch.tensor([float(rank + 1)])          # 每个 rank 持有一半“数据”的极简版
    gathered = [torch.zeros_like(local) for _ in range(world_size)]
    dist.all_gather(gathered, local)
    merged = torch.cat(gathered)
    expected = torch.arange(1, world_size + 1, dtype=local.dtype)
    torch.testing.assert_close(merged, expected)


def test_all_gather_parity():
    run_distributed_test(_run_all_gather_parity, world_size=2, backend="gloo")
```

2. 运行 `pytest -v <你的测试文件路径>`。
3. 把 `world_size=2` 改成 `world_size=4`，再跑一次。
4. 若你在 u7-l3 已经写过 all-gather 测试，直接复用它即可。

**需要观察的现象**：pytest 输出中出现 `Running distributed test on port XXXXX...` 日志；终端短暂出现两个（后四个）子进程并发执行；日志行带 `[rank N]` 前缀。

**预期结果**：`world_size=2` 与 `4` 均通过——gloo 在 CPU 上以普通进程模拟多 rank。具体端口与日志格式**待本地验证**。

#### 4.2.5 小练习与答案

**练习 1**：为什么 `run_distributed_test` 的默认 `start_method` 依据 backend 选择（gloo→fork、其余→spawn）？

**答案**：gloo 是纯 CPU 后端，fork 启动子进程开销小；NCCL/CUDA 后端下 fork 会复制 CUDA 上下文、易出悬挂与崩溃，必须用 spawn 重新解释执行。见 [distributed.py:L125-L126](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/testing/distributed.py#L125-L126)。注意多数套件即使 gloo 也显式传 `start_method="spawn"`（如 [train_module_test.py:L138-L143](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/train/train_module/transformer/train_module_test.py#L138-L143)），取更稳的隔离性。

**练习 2**：`pytest.mark.gpu` 标记和 `skipif` 各自的作用是什么？为什么 `GPU_MARKS` 要两个一起用？

**答案**：`gpu` 标记只是筛选标签，供 CI 用 `-m gpu` 专门跑 GPU 用例、或 `-m "not gpu"` 排除；真正让无 GPU 机器跳过用例的是 `pytest.mark.skipif(not has_cuda, ...)`。只有标记没有 skipif 时，CPU 机器会把 GPU 用例跑挂而不是跳过——这正是 u1-l2 讲过的「标记与跳过分离」机制，实现见 [utils.py:L106-L112](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/testing/utils.py#L106-L112)。

**练习 3**：`BACKENDS` 的 NCCL 条目为什么写字符串 `"cuda:nccl,cpu:gloo"` 而不是 `"nccl"`？

**答案**：这是 PyTorch `init_process_group` 的「设备:后端」复合形式，语义是 CUDA 设备走 NCCL、CPU 设备走 gloo；它最终流入 `init_distributed()`。同时它提醒测试作者：判断当前用例是否在 CUDA 上要用 `backend_supports_cuda()` 这类子串感知的 helper，不能 `== "nccl"`（见 4.2.3 的注释引用）。

### 4.3 最新测试范例精读：共享 helper、参照法与回归测试

#### 4.3.1 概念说明

这一节把本仓库最有代表性的测试方法论拆开给你看，它们也是你给 OLMo-core（或任何分布式训练库）写测试时的模板：

1. **共享 helper 模块**：分布式测试的搭建代码（建 mesh、建 block、造确定性路由）又长又重复，抽到一个**不以 `*_test.py` 命名**的普通模块里（pytest 不会收集它），让多个测试文件共享同一套脚手架。范例是 [src/test/nn/ddp/helpers.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/ddp/helpers.py)，被 `block_no_ep_test.py`、`block_no_ep_parity_test.py`、`block_no_sync_test.py` 三个套件引用。
2. **单进程参照对拍**：分布式实现的正确性很难直接推理，就写一个单进程、朴素、显然正确的参照（例如「手动 all-reduce 平均各参数梯度」），断言分布式实现与参照一致。参照必须简单到「错了也不可能是参照的错」。
3. **回归测试**：每个重要 bug 修复都留下一个测试，测试注释直接指向修复 PR（如 #957/#967/#973/#936）。本节精读的四个文件全部是这类「活文档」。

#### 4.3.2 核心流程

**参照法的通用流程**（以 [train_module_test.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/train/train_module/transformer/train_module_test.py) 为例）：

```text
① 每个 rank 构建被测组件（真实 dp_config：fsdp/ddp/hsdp）
② 单进程参照模型吃下完整 global batch → 参照 loss 与逐参数梯度
③ 每个 rank 只取自己那片数据 → module.train_batch(local_batch)
④ 断言 A：分布式梯度 == 参照梯度（逐参数）
⑤ 断言 B：跨 rank 平均后的记录 CE loss == 参照 CE loss
```

**group_loss 测试背后的数学**（对应 u11-l1 的分组损失，也是 [multimodal_train_module.py:L124-L131](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L124-L131) docstring 的白话展开）：

设样本行 \(i\) 属于组 \(g(i)\)（如 text/vision），token 权重为 \(w_i\)，标签为 \(y_i\)，忽略索引 \(-100\)。组 \(g\) 的**监督质量**：

\[ M_g = \sum_{i:\, g(i)=g} w_i \cdot \mathbb{1}[y_i \ne -100] \]

分组加权目标（测试里 `_reference` 函数手写的「正确答案」）：

\[ L = \sum_{g} \alpha_g \cdot \frac{\sum_{i:\,g(i)=g} w_i \cdot \mathrm{CE}_i}{M_g} \]

`_normalize_loss_groups` 的实现手法是把权重改写为 \( w'_i = w_i \cdot \alpha_{g(i)} \cdot M / M_{g(i)} \)，其中 \( M = \max\big(\sum_g M_g,\ W\big) \)（\(W\) 为 DP world size）。由于权重和 \( \sum_g \alpha_g = 1 \)（由 [`_validate_loss_group_weights`](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L101-L113) 强制），归一化后 \( \sum_i w'_i = M\)。于是「加权 CE 总和 ÷ 全局除数 \(M\)（DP 组 all-reduce 后再除以 \(W\)）+ 梯度跨 rank 平均」恰好还原 \(L\)——这与 u7-l1 论证的「除以 DP world size + 梯度平均 = 全局均值」完全同构，只是多了一层组内归一化。

#### 4.3.3 源码精读

**(a) 共享 helper：src/test/nn/ddp/helpers.py**

[helpers.py:L1](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/ddp/helpers.py#L1) 的模块 docstring 一句话说明用途："Shared setup for DDP block execution and expert-parallel parity tests."。三个关键函数：

- [helpers.py:L30-L123](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/ddp/helpers.py#L30-L123) `_build_block`：一个带约 20 个关键字旋钮的工厂，从 `ExpertParallelPath`（sync_1d / no_sync_1d / rowwise_nvshmem）到专家数、top-k、共享专家、rowwise FP8 全部可配——所有调用方共享同一个「真实但极小」的 OLMoDDPTransformerBlock。
- [helpers.py:L126-L131](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/ddp/helpers.py#L126-L131) `_init_block_params`：`torch.manual_seed(1234)` 后把全部浮点参数置为 `normal_(0, 0.02)`——固定种子保证**所有 rank 初始化一致**，这是对拍的前提（否则还得先做参数同步）。
- [helpers.py:L183-L227](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/ddp/helpers.py#L183-L227) `_install_deterministic_topk_router`：直接替换 `router.forward` 为一个确定性函数——专家索引由 `(token_id + offset + rank * 3) % num_experts` 算出，既有跨 rank 差异又零随机性。**把随机性从对拍中驱逐**，是分布式测试的常规手段（另有 [L134-L180](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/ddp/helpers.py#L134-L180) 的 `_install_forced_router` 强制全部 token 走 0 号专家）。

消费方示例：[src/test/nn/ddp/block_no_ep_parity_test.py:L9-L14](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/ddp/block_no_ep_parity_test.py#L9-L14) `from .helpers import _build_block, _build_ep_mesh, ...`——「EP 分片块 vs 无 EP 块」的整套对拍直接站在 helper 之上。

**(b) train_module_test.py：#957 的回归（全局 token 均值）**

- [train_module_test.py:L26-L37](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/train/train_module/transformer/train_module_test.py#L26-L37) `_StubTrainer`：一个**最小假 trainer**——`record_metric` 是空操作，`record_ce_loss` 把值存进列表。它演示了「测训练模块不必拉起整个 Trainer」：train_batch 只需要 trainer 的记账接口，桩掉即可观察它记录了什么。
- [train_module_test.py:L51-L64](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/train/train_module/transformer/train_module_test.py#L51-L64) `_global_batch`：刻意制造**极不均衡**的 loss token 分布——4 个实例分别有 7、6、1、2 个有效 token（注释写明 "as with SFT label masking"）。旧的「各 rank 均值的平均」目标在这种分布下与全局均值相去甚远，正是 #957 修的行为。
- [train_module_test.py:L96-L116](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/train/train_module/transformer/train_module_test.py#L96-L116)：参照侧用单进程模型吃**完整** global batch，`F.cross_entropy(..., ignore_index=-100)` 求全局 token 均值并反传；被测侧每个 rank 取连续切片（`v[rank * n : (rank + 1) * n]`）。
- [train_module_test.py:L120-L128](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/train/train_module/transformer/train_module_test.py#L120-L128)：两道断言——逐参数梯度对拍（DTensor 需 `full_tensor()` 还原全局视图，见 [L67-L73](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/train/train_module/transformer/train_module_test.py#L67-L73)）；记录的 CE loss 经 `dist.all_reduce` 后除以 DP world size 等于参照 loss。
- [train_module_test.py:L131-L167](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/train/train_module/transformer/train_module_test.py#L131-L167)：参数化矩阵。双 rank 版：`dp_type × {fsdp, ddp}` 乘 `instances_per_microbatch × {1(梯度累积), 2(无累积)}`，`run_distributed_test(..., backend="gloo", start_method="spawn")`（默认 `world_size=2`）；四 rank 版再乘 `shard_degree`（覆盖 hsdp 2×2）与 `zero_loss_tokens_on_last_instance`——**最后一个 rank 可以一个 loss token 都没有**，这是归一化除数最危险的边界。

**(c) group_loss_test.py：#936 的回归（分组损失加权归一化，u11-l1 的测试依据）**

文件 docstring（[group_loss_test.py:L1](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/train/train_module/transformer/group_loss_test.py#L1)）定位清晰："CPU proofs of group objectives under weighted labels, accumulation, and DP."——全文件不依赖 GPU。

- [group_loss_test.py:L18-L59](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/train/train_module/transformer/group_loss_test.py#L18-L59)：固定系数 `_COEFFICIENTS = {"text": 0.3, "vision": 0.7}`（测试用任意合法系数即可；生产 joint 阶段的默认值另见 u11-l4）；`_batch()` 造 4 行 × 3 token 的小批，行 0-1 属 text、行 2-3 属 vision；`_reference` 按 4.3.2 的公式手写正确答案。
- [group_loss_test.py:L62-L86](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/train/train_module/transformer/group_loss_test.py#L62-L86) 单进程证明：`mass_scale=0.01` 把全部权重缩到百分之一——**目标必须对权重整体缩放不变**（分支权重可以是 \(1/\sqrt{n}\) 这种小数，见 u10-l4）；断言 `_normalize` 后各组质量恰为 `[1.85, 3.75] * scale`、原始 batch 未被就地改动、被忽略标签处权重清零；再把批切成 microbatch 逐个反传累积，断言累积后的总 loss 与梯度和参照逐位一致——**梯度与 microbatch 划分无关**。
- [group_loss_test.py:L108-L155](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/train/train_module/transformer/group_loss_test.py#L108-L155) 双 rank 证明与**失败协同**：每个 rank 只拿到一半行——于是 text 组可能只存在于 rank 0、vision 组只在 rank 1（注释："A group may be absent on an individual rank; the global update must cover it"），但归一化质量经 all-reduce 后仍是全局值 `[1.85, 3.75]`；梯度 all-reduce 后除以 world size，与「吃下完整原始批」的参照一致。失败路径同样被测：rank 0 故意删掉 `loss_group_names` 时**两个 rank 都要抛 `OLMoConfigurationError` 而不是挂死**（这正是 u7-l3 的 `reduce_distributed_failure_flag` 在起作用）；某组全局监督质量为零（`loss_masks[:2] = 0`）时按 "positive finite supervised mass" 报错。测试还遍历两种除数 clamp 放置（先 clamp 再除 W、先除 W 再 clamp，[L121-L124](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/train/train_module/transformer/group_loss_test.py#L121-L124) 注释指明分别对应两个被继承的 train module），保证任意一种实现都保真。
- [group_loss_test.py:L158-L172](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/train/train_module/transformer/group_loss_test.py#L158-L172)：配置往返测试——`loss_group_weights` 字段经 `as_config_dict()` / `from_dict()` 往返后配置相等（u2-l1 的 Config 往返模式落到测试里）。

**(d) model_test.py：#967 的回归（KDA 衰减参数保持 FP32）**

- [model_test.py:L63-L68](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/ddp/model_test.py#L63-L68) `test_moe_v2_model_builds`：一个最普通的单进程 CPU 测试——build、块数、参数量、FLOPs 记账，无分布式、无 GPU 标记。这是「CPU 优先」原则的标准形态。
- [model_test.py:L71-L96](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/ddp/model_test.py#L71-L96) KDA 回归：把 block 的 sequence mixer 换成 `KimiDeltaAttentionConfig`，在 meta 设备构建、CPU 初始化权重后断言 `A_log`/`dt_bias` 是 FP32 而其余权重（`w_q.weight`、`q_conv1d.weight`）已被 cast 到 BF16；随后给两个衰减参数填入标志性数值（1.234567 / 0.1234567），在 2-rank CPU mesh 上 `model.apply_dp(...)`，再断言数值**逐位不变**（`rtol=0, atol=0`）——`apply_dp` 绝不能把 FP32 衰减参数重新 cast 掉。门控用 `@requires_fla`：KDA 依赖可选库 flash-linear-attention，其 `FLA_MARKS` 见 [utils.py:L173-L182](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/testing/utils.py#L173-L182)。
- [model_test.py:L99-L105](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/ddp/model_test.py#L99-L105)：**负向配置测试**——非法组合（DeepEP + 分块重算）必须在 `config.build()` 时被 `pytest.raises(OLMoConfigurationError)` 拒绝。配置校验也是测试对象。

**(e) distributed_test.py：#973 的回归（梯度钩子弱引用释放 wrapper）**

- [distributed_test.py:L261-L278](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/parallel/distributed_test.py#L261-L278) `_run_wrapper_lifetime`：完整走一遍「wrap → 前向反向 → `finalize_grad_reduce()`」之后，`wrapper = ref(ddp); del ddp; assert wrapper() is None, "parameter hooks kept the DDP wrapper alive"`——参数上注册的梯度钩子若持有 wrapper 的**强引用**，`del ddp` 后 wrapper 仍活、弱引用不为 None，断言即失败。这正是 #973 修的问题：钩子持强引用导致 `destroy_process_group` 无法在解释器退出前完成，CPU Gloo 后端在关闭时 abort。释放之后还要**再跑一次 backward**（[L276-L278](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/parallel/distributed_test.py#L276-L278)）：确认参数仍存活、钩子被安全触发——「释放」与「释放后可用」是两个独立的断言。
- [distributed_test.py:L281-L288](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/parallel/distributed_test.py#L281-L288)：入口参数化 `accumulate_grads_in_fp32 × {False, True}` 两种梯度缓冲模式都过一遍弱引用检查。
- 作为对照组，[L63-L72](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/parallel/distributed_test.py#L63-L72) `_reference_grads` 是全文件的对拍基石：手动 `dist.all_reduce` 各参数梯度再除以 world size——**DDP 契约**（同步后梯度 = 各 rank 平均）的最朴素写法；[L291-L298](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/nn/parallel/distributed_test.py#L291-L298) 起的所有 `test_grad_parity` 都在回答「MultiGroupDDP 是否履约」。

#### 4.3.4 代码实践

**实践目标**：在纯 CPU 机器上运行两个 #936/#957 回归测试，并沿断言链复述它们各自证明了什么。

**操作步骤**：

1. `pytest -v src/test/train/train_module/transformer/group_loss_test.py` —— 5 个用例（含一个内部拉起 2-rank gloo 的分布式用例、一个双配置往返用例）。
2. `pytest -v src/test/train/train_module/transformer/train_module_test.py` —— 2-rank 套件（4 个参数组合）+ 4-rank 套件（6 个参数组合），全部 CPU gloo。
3. 任选一个用例，用 `pytest --collect-only -q` 先看它的参数化 id，再对照 4.3.3 的源码走一遍断言链。

**需要观察的现象**：分布式用例执行时输出 `Running distributed test on port XXXXX...`；用例 id 呈现参数矩阵（如 `fsdp` × `grad-accum`）；`requires_fla` 门控的 model_test 用例（若 fla 未安装）显示 skip 而非 error。

**预期结果**：两个文件的全部收集到的用例在 CPU-only 环境通过（KDA 相关用例取决于 fla 是否安装，会以 skip 呈现）。若你有 GPU 机器，`pytest -m gpu` 可观察 NCCL 路径被加练。具体耗时与输出**待本地验证**。

#### 4.3.5 小练习与答案

**练习 1**：`group_loss_test.py` 为什么要在 `mass_scale=0.01` 下把所有用例重跑一遍？

**答案**：监督权重不是天然和为 1 的概率——u10-l4 的分支装配会产生 \(1/\sqrt{n}\) 之类的小数权重，整体缩到 1% 后归一化目标必须**分毫不差地不变**。测试同时断言归一化质量恰为 `[1.85, 3.75] * scale`，并依赖 `reference_mass = global_mass.sum().clamp_min(world_size)` 保证每 rank 除数不小于 1（见 [multimodal_train_module.py:L172-L175](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L172-L175) 注释），所以两种 clamp 放置都保真。

**练习 2**：`train_module_test.py` 的 `zero_loss_tokens_on_last_instance` 参数防的是什么 bug？

**答案**：4-rank 下最后一个 rank 的实例可以**一个 loss token 都没有**（SFT 标签全被 mask）。此时该 rank 的本地 token 计数为 0，若归一化或除数处理不当（除零、或该 rank 的 0 贡献被错误放大），全局梯度均值就会偏。参数化把它变成一个被固定覆盖的边界用例。

**练习 3**：`_run_wrapper_lifetime` 在断言 wrapper 已释放后，为什么还要对模型再跑一次 `zero_grad()` 和 backward？

**答案**：弱引用断言只证明「wrapper 对象死了」，不证明「钩子在 wrapper 死后仍能安全触发」。第二次 backward 恰好执行在「参数仍存活、wrapper 已消失」的状态下——若钩子捕获的是 wrapper 的强引用，要么前一个断言已经失败，要么这次触发就会踩到悬垂对象。两个断言合起来才是完整的 #973 回归。

### 4.4 贡献流程：docstring 规范与 make 三连检

#### 4.4.1 概念说明

给 OLMo-core 提交一次改动，仓库对你有四类要求（全部出自 CONTRIBUTING.md 与 AGENTS.md）：

1. **docstring**：所有公共类/方法/函数都要有 docstring，且是 reStructuredText 的 Sphinx 超集——它们不只是注释，会**自动变成线上 API 文档**（readthedocs）。
2. **测试**：在 `src/test` 按约定补测试，CPU 优先。
3. **CHANGELOG**：在 `CHANGELOG.md` 里给自己的改动加一行。
4. **检查**：`make checks` 一键跑完格式（isort + black）、lint（ruff）、类型（mypy）三项检查。

三连检的分工：**isort/black 只管「长什么样」**（import 顺序、换行风格，行宽 100）；**ruff 管「像不像好代码」**（未用变量、可疑写法等 lint 规则）；**mypy 管「类型对不对」**（静态类型检查）。三者互不重叠，机器能查的绝不劳烦 reviewer。

#### 4.4.2 核心流程

一次标准贡献的完整链路（[CONTRIBUTING.md:L38-L45](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/CONTRIBUTING.md#L38-L45) 与 [L75-L82](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/CONTRIBUTING.md#L75-L82)）：

```text
开/找 issue → 从 main 切特性分支
   → 改代码（同步补 docstring + src/test 测试 + CHANGELOG）
   → pytest -v src/test                     # 全量测试
   → make style                             # isort + black 自动格式化
   → make checks                            # style-check + lint-check + type-check
   → push 到 fork → 向 allenai/Olmo-core:main 提 PR
   → 确认 CI 全绿 → 响应 review
```

#### 4.4.3 源码精读

**docstring 规范**——[AGENTS.md:L41-L68](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/AGENTS.md#L41-L68)：文档由 docstring 自动生成，语法是 reST 超集，支持三类角色：交叉链接（`:class:`foo.Foo``、`:mod:`foo``、`:func:`foo.bar``）、参数（`:param ...:`）、返回与异常（`:returns:`、`:raises ...:`）。仓库自带的玩具示例：

```python
def read_file(path: str) -> str:
    """
    Read a file from disk.

    :param path: The path to the file.

    :returns: The contents of the file.

    :raises FileNotFoundError: If the file doesn't exist.
    """
```

真实范本可看 [src/olmo_core/nn/functional/cross_entropy_loss.py:L66-L91](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/nn/functional/cross_entropy_loss.py#L66-L91) 的 `weighted_cross_entropy_loss`：一句话职责、一段行为说明（含 `.. code-block::`）、`:param:` 逐项、`:returns:` 收尾——照这个密度写就合格。

**Makefile 四个目标**——[Makefile:L1-L26](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/Makefile#L1-L26)：

```makefile
checks : style-check lint-check type-check      # 三连检的入口
style-check :
	@isort --check .    # 只检查 import 排序
	@black --check .    # 只检查格式
lint-check :
	@ruff check .       # lint
type-check :
	@mypy src/          # 类型检查——注意范围是整个 src/，测试代码也在内
style:
	@isort .            # 自动改
	@black .            # 自动改
```

注意两个易错点：`type-check` 对**整个 `src/` 目录**做 mypy——`src/test` 也在检查范围里，所以测试代码的类型注解同样要过检；`style` 与 `style-check` 的区别是「自动修复」与「只报告」。

**工具参数的唯一事实来源**——pyproject.toml：black 行宽 100（[L126-L128](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/pyproject.toml#L126-L128)）；isort 用 black profile（[L143-L145](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/pyproject.toml#L143-L145)）；ruff 忽略 `F403/F405/E501`、`__init__.py` 里豁免 `F401`（[L147-L179](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/pyproject.toml#L147-L179)——`F401` 是「导入了没用的名字」，门面文件靠它实现 u1-l3 讲过的再导出）；mypy 配置 `ignore_missing_imports = true`、`check_untyped_defs = true`（[L195-L204](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/pyproject.toml#L195-L204)）。AGENTS.md 的 [Code Style 小节](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/AGENTS.md#L34-L39) 是这些数字的速查表。

#### 4.4.4 代码实践

**实践目标**：体验「写完 → 自动格式化 → 三连检全绿」的完整闭环。

**操作步骤**：

1. 挑一段你写过的无 docstring 函数（比如 u6-l3 综合实践里的辅助函数），按 4.4.3 的玩具示例补一个 Sphinx 风格 docstring（一句话职责 + `:param:` + `:returns:`）。
2. 故意把两行 import 顺序打乱、再加一个未使用的变量，然后运行 `make style`——观察 isort/black 自动把文件改回规范形态。
3. 依次运行 `make style-check`、`make lint-check`、`make type-check`（或直接 `make checks`）。
4. 若第 3 步报错：ruff 的简单问题可用 `ruff check --fix .` 自动修复（CONTRIBUTING L71）；mypy 报错需按提示补类型注解后重跑。

**需要观察的现象**：第 2 步 `make style` 会实际改写文件（终端列出被格式化的文件）；第 3 步成功时 isort/black 无输出或提示文件无需改动、ruff 报告全部通过、mypy 报告无问题。

**预期结果**：三项检查全部通过。若你改的是 `src/` 内的文件，mypy 也会检查到它。各工具成功输出的确切文案随版本变化，**待本地验证**。

#### 4.4.5 小练习与答案

**练习 1**：`:param:` 和 `:raises:` 分别用于什么？给 `Callback.trainer` 属性（[src/olmo_core/train/callbacks/callback.py:L34-L41](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/callbacks/callback.py#L34-L41)）配 docstring 该用哪个？

**答案**：`:param ...:` 描述参数、`:raises ...:` 描述可能抛出的异常。`trainer` 是属性不是函数，没有参数，也没有自己抛出的异常（`assert` 失败算 `AssertionError`，通常不写进 docstring）——属性用一句 `:returns:` 或直接一句话描述即可。`:raises:` 的真实用例可看 [src/olmo_core/train/train_module/transformer/multimodal_train_module.py:L101-L113](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/train_module/transformer/multimodal_train_module.py#L101-L113) 的 `_validate_loss_group_weights`：docstring 声明配置不合法时抛 `OLMoConfigurationError`，函数体在 L112 处兑现它。

**练习 2**：`make type-check` 会检查你新写的测试文件吗？

**答案**：会。Makefile 里 `type-check` 执行的是 `mypy src/`（[Makefile:L16-L19](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/Makefile#L16-L19)），`src/test` 位于 `src/` 之下。测试里的类型注解（如 4.3 里 `Optional[int]` 的返回值）同样要过检。

**练习 3**：为什么 `__init__.py` 里要豁免 ruff 的 F401 规则？

**答案**：门面模块的职责就是**再导出**——import 一堆名字只为暴露给外部，自身「不使用」，按 F401（未使用导入）必报错。豁免让 `from .x import y` 形式的门面（如 [testing/\_\_init\_\_.py](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/testing/__init__.py#L1-L37)）合法，同时普通模块的无效导入仍被查处（配置见 [pyproject.toml:L178-L179](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/pyproject.toml#L178-L179)）。

## 5. 综合实践

把你在 **u6-l3** 写的自定义回调（每步结束时打印 step/loss/吞吐的那个），升级为一份**可以提交给 OLMo-core 的合规贡献**：带 Sphinx docstring 的实现 + 参数化测试 + 三连检全绿。本次综合实践串起本讲全部三个模块。

### 第 1 步：给回调实现补齐 docstring

以一个最简版 `StepLoggerCallback` 为例（**示例代码**；把它替换成你自己的实现——重点是 docstring 的骨架）：

```python
from dataclasses import dataclass
from typing import ClassVar

import logging

from olmo_core.train.callbacks import Callback

log = logging.getLogger(__name__)


@dataclass
class StepLoggerCallback(Callback):
    """
    在每个训练 step 结束后输出一行进度日志。

    :param log_every: 每隔多少个 step 输出一次；1 表示每步输出。
    """

    log_every: int = 1
    priority: ClassVar[int] = 0  # 基类默认值，显式写出便于读者理解顺序规则

    def post_step(self):
        """
        在一个完整 step（可能包含评测与 checkpoint 保存）结束后被调用，
        以 INFO 级别输出当前全局步数。

        :returns: 无返回值。
        """
        if self.step % self.log_every == 0:
            log.info("step %d done", self.step)
```

依据：`Callback` 是 dataclass 基类、`post_step()` 钩子无参数、`self.step` 属性转发 `trainer.global_step`（[src/olmo_core/train/callbacks/callback.py:L43-L45](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/callbacks/callback.py#L43-L45)）；`post_step` 的触发时机定义在 [callback.py:L121-L125](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/olmo_core/train/callbacks/callback.py#L121-L125)。

### 第 2 步：写参数化测试

仿照本讲见过的两个真实手法：用 `SimpleNamespace` 桩掉 trainer（[speed_monitor_test.py:L30-L41](https://github.com/allenai/OLMo-core/blob/adeccd3654097d6b8541f65fce5de53b68551c95/src/test/train/callbacks/speed_monitor_test.py#L30-L41) 只桩代码路径真正读取的字段），用 `caplog` 断言日志内容。**示例代码**如下，若真要入库则放到 `src/test/train/callbacks/step_logger_test.py`（目录镜像 + `*_test.py` 命名）：

```python
import logging
from types import SimpleNamespace

import pytest

# from ... import StepLoggerCallback   # 按你的模块路径导入


@pytest.mark.parametrize(
    ("global_step", "log_every"),
    [
        pytest.param(1, 1, id="every-step"),
        pytest.param(10, 5, id="on-interval"),
        pytest.param(7, 5, id="off-interval"),
    ],
)
def test_step_logger_only_logs_on_interval(global_step, log_every, caplog):
    callback = StepLoggerCallback(log_every=log_every)
    # 只桩 post_step 路径读取的字段（仿 speed_monitor_test.py 的做法）。
    callback._trainer = SimpleNamespace(global_step=global_step)
    with caplog.at_level(logging.INFO):
        callback.post_step()

    should_log = global_step % log_every == 0
    logged = [r.getMessage() for r in caplog.records]
    if should_log:
        assert any(f"step {global_step}" in msg for msg in logged)
    else:
        assert not any("step" in msg for msg in logged)
```

注意三个细节：参数化同时覆盖「该打」与「不该打」两种期望（对拍思维的最小版）；用 `pytest.param(..., id=...)` 让失败报告一眼可读（4.1.3 的手法）；不构造真正的 `Trainer`——测回调就只测回调。

### 第 3 步：走完检查闭环

1. `make style` —— 自动格式化你的两个文件。
2. `make checks` —— 三连检（注意 mypy 覆盖 `src/` 全树，测试文件也在内）。
3. `pytest -v src/test/train/callbacks/step_logger_test.py` —— 只跑新测试。
4. （真实贡献时）在 `CHANGELOG.md` 顶部为自己的改动加一行描述，再跑一遍全量 `pytest -v src/test`。

**预期结果**：3 个参数化用例全部通过（`every-step` 与 `on-interval` 产生日志、`off-interval` 不产生）；`make checks` 三项全绿。若 black/ruff 报出格式问题，`make style` 与 `ruff check --fix .` 可自动解决大部分。具体输出文案**待本地验证**。

### 第 4 步（可选进阶）：把测试升级为双 rank

参考 4.2.4 的模板，写一个 `run_distributed_test` 用例：两个 rank 各自 `post_step()`，验证日志/计数的记录**每个 rank 独立正确**且不互相干扰。这一步会让你亲手复用 `olmo_core.testing` 的分布式工具箱。

## 6. 本讲小结

- **三条约定一条原则**：`src/test` 镜像源码路径、文件名 `*_test.py`、函数名 `test_*`；parametrize 优先于复制粘贴；一切以「CPU 可跑、快速、确定性」为底盘，GPU 用例通过参数级 marks 锦上添花。
- **`olmo_core.testing` 两层结构**：`utils.py` 在导入时探测 CUDA/可选库能力，产出 `requires_*` 装饰器与 `BACKENDS`/`DEVICES` 参数表；`gpu` 标记只是 CI 筛选标签，真正的自动跳过来自配套的 `skipif`。
- **`run_distributed_test`** 在 pytest 内拉起真实多进程：默认 CPU gloo 双 rank，自管端口（29500–30000 洗牌队列）、rank 前缀日志、`finally destroy_process_group` 兜底清理；gloo 默认 fork、NCCL 必须 spawn。
- **两大测试方法论**：共享 helper 模块（`helpers.py` 把建块/确定性路由抽成非测试模块）；单进程参照对拍（朴素单机实现 = 已知正确答案，分布式实现逐位对齐它）。
- **四个回归测试各锁一个修复**：`train_module_test.py` 锁 #957 全局 token 均值（7/6/1/2 不均衡分布 + 零 token rank 边界）、`model_test.py` 锁 #967 KDA 衰减参数 FP32 逐位保留、`distributed_test.py` 锁 #973 梯度钩子弱引用释放、`group_loss_test.py` 锁 #936 分组损失加权归一化（含跨 rank 失败协同——`reduce_distributed_failure_flag` 让单 rank 报错全员抛错而不是挂死）。
- **贡献闭环**：issue → 分支 → 代码 + Sphinx docstring（`:param:`/`:returns:`/`:raises:`，会自动变成线上文档）+ 测试 + CHANGELOG → `pytest` → `make style` → `make checks`（isort/black 格式、ruff lint、mypy 类型——mypy 检查整个 `src/` 含测试）→ PR → CI 全绿。

## 7. 下一步学习建议

- **本讲三个回归测试的「正主」在后面两讲**：`u10-l9`（OLMoDDP 融合路径）拆解 `model_test.py`/`distributed_test.py` 背后的精度策略、混合精度同步与钩子生命周期；`u11-l1`（多模态训练模块）展开 `group_loss_test.py` 验证的损失分组机制与 document mode。学完它们再回头看这些测试，每行断言都会指向明确的实现位置。
- **继续精读测试目录**：`src/test/nn/parallel/distributed_test.py` 里还有 reduce-scatter 对拍、EP 两组优化器对拍等成体系的用例；`src/test/train/callbacks/` 下每个回调都有对应测试，是「如何测训练循环外挂」的活教材。挑一个你熟悉的模块，把它的测试从收集到断言完整走一遍。
- **实战胜于阅读**：在 GitHub 上挑一个力所能及的 issue（文档、小型 bug、缺少的测试覆盖都可以），按本讲的贡献流程提一个真实 PR——被 review 一次的收获超过读十篇讲义。提交前记得 `pytest -v src/test` 与 `make checks` 双保险。
