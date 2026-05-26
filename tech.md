# 1 目标与背景

## 1.1 业务需求

为 OI Platform 引入自建 Online Judge 判题服务，支持 ACM 标准比对、SPJ 特判、Interactive 交互式三种判题模式，替代当前依赖 VJudge 的外部 AC 检测方案，实现用户在平台内直接提交代码并获取评测结果。

## 1.2 核心价值

### 1.2.1 技术目标

1. 新建独立微服务 `judge-service`（FastAPI + Isolate 沙箱），对外暴露 `POST /tasks` 和 `GET /tasks/{id}` 两个核心接口
2. 支持 `acm`（标准输出比对）、`spj`（自定义 checker）、`interactive`（选手程序与 grader 双向通信）三种判题模式
3. 支持 C/C++、Python、Java 四种语言（V1 先支持 C++ 和 Python）
4. 单次判题（10 个 test case）延迟 < 5s（P95），并发处理能力 ≥ 10 QPS
5. 支持 Webhook 回调 + 轮询两种结果获取方式
6. oi_platform 后端通过 Subtask 分组提交实现部分分评分，Judge Service 不感知 Subtask 逻辑

### 1.2.2 预期收益

用户无需跳转外部 OJ 平台即可完成代码提交和评测，提升学习体验闭环；平台可自主管理题目和测试数据，不再依赖 VJudge 服务可用性；为后续 AI 辅助调试、代码查重等高级功能奠定基础。

## 1.3 相关背景

当前系统 coding task 完全依赖 VJudge：用户前往外部 OJ（Luogu/Codeforces/AtCoder）提交代码，平台通过 VJudge API 检测 AC 记录。这种方式存在以下问题：用户跳出平台体验割裂；VJudge API 无 SLA 保证；无法支持自定义题目和测试数据；无法获取详细的 test case 级别评测结果。

开源 OJ 沙箱方案调研：

| 方案 | 沙箱方式 | 语言支持 | 协议 | 适用场景 |
|---|---|---|---|---|
| Judge0 | Isolate in Docker | 60+ | GPL-3.0 | 通用代码执行 |
| Piston | Isolate in Docker | 70+ | MIT | 通用代码执行 |
| DMOJ | 自建沙箱 | 10+ | AGPL-3.0 | 竞赛平台 |
| DOMjudge | Isolate | 10+ | BSD | ICPC 竞赛 |

Judge0 和 Piston 均为代码执行引擎（非完整判题系统），只负责运行代码并返回 stdout/stderr，判题逻辑（输出比对、SPJ、交互式）需在上层实现。由于 GPL-3.0 协议限制，参考 Piston（MIT）和 Judge0 的设计思路自建 Judge Service。

# 2 方案设计

## 2.1 方案摘要

自建独立微服务 `judge-service`，基于 FastAPI + Isolate 沙箱，支持 ACM/SPJ/Interactive 三种判题模式。服务暴露简洁的 HTTP API：提交判题任务（源码 + 测试数据 + 判题配置）→ 异步执行 → 通过轮询或 Webhook 返回结果。oi_platform 后端作为调用方，负责 Subtask 分组提交和总分计算。Judge Service 单独部署为 Docker 容器（privileged 模式，运行 Isolate），通过 HTTP 与主后端通信。

## 2.2 Baseline 方案对比

| 维度 | Baseline（VJudge AC 检测） | Judge Service 方案 |
|---|---|---|
| 判题方式 | 检测外部 OJ 的 AC 记录 | 本地沙箱执行 + 判题 |
| 支持题目 | 仅 VJudge 已收录的题目 | 自定义题目 + 测试数据 |
| 评测结果 | AC / 未 AC（二值） | AC/WA/TLE/MLE/RE/PE + 逐 test case 详情 |
| 特判支持 | 不支持 | 支持 SPJ checker |
| 交互式支持 | 不支持 | 支持 Interactive grader |
| 部分分 | 不支持 | 通过 Subtask 分组提交实现 |
| 用户体验 | 需跳转外部平台 | 平台内闭环 |
| 外部依赖 | VJudge API 可用性 | 无外部依赖 |

## 2.3 总体架构

```mermaid
graph TB
    subgraph oi_platform["oi_platform (现有)"]
        FE["前端 React<br/>Monaco Editor + 提交UI"]
        BE["后端 FastAPI :8000"]
        DB["MySQL"]
    end

    subgraph judge_svc["Judge Service (新增微服务)"]
        API["API Layer<br/>POST /tasks<br/>GET /tasks/:id"]
        WP["Worker Pool<br/>asyncio.Queue"]
        JE["Judge Engine<br/>ACM / SPJ / Interactive"]
        ISO["Isolate 沙箱<br/>Linux namespace + cgroup"]
        RS["Result Store<br/>Redis"]
    end

    FE -->|"提交代码 + 轮询结果"| BE
    BE -->|"1. POST /tasks<br/>2. GET /tasks/:id<br/>3. Webhook callback"| API
    BE --> DB
    API --> WP
    WP --> JE
    JE --> ISO
    JE --> RS
    API --> RS

    BE -.->|"Webhook callback<br/>(可选)"| BE
```

### 2.3.1 架构原则

- **职责单一**：Judge Service 只负责「接收任务 → 沙箱执行 → 返回结果」，不涉及用户管理、题目管理、评分逻辑
- **无状态**：Judge Service 不持久化业务数据，结果通过 Redis 存储（TTL 自动过期），重启不丢失运行中的任务（重新执行）
- **Subtask 外置**：Subtask 分组在 oi_platform 后端实现，Judge Service 每次只处理一组 test case，简化服务复杂度
- **安全隔离**：所有用户代码在 Isolate 沙箱内执行，禁止网络、限制进程数/文件数/内存/CPU 时间

### 2.3.2 架构决策记录

| 决策 | 选择 | 理由 |
|---|---|---|
| 沙箱方案 | Isolate（直接调用） | 性能最优（1-5ms 启动开销），IOI 官方方案，精确的 CPU time 控制 |
| 部署方式 | Docker privileged 容器 | 开发/生产统一镜像，容器内安装 Isolate，macOS 开发也能用 |
| 服务框架 | FastAPI | 与主后端技术栈一致，asyncio 原生支持 |
| 结果存储 | Redis（TTL 1h） | 判题结果为临时数据，不需要持久化；Redis 原生支持 TTL |
| Subtask 位置 | oi_platform 后端 | Judge Service 保持无状态，Subtask 逻辑与业务强耦合 |
| 协议 | MIT | 所有代码和依赖均为 MIT/BSD 协议，无 GPL 风险 |
| Worker 并发模型 | asyncio.Queue + 多 Worker | 简单够用，不需要 Celery/消息队列 |
| 交互式实现 | 同一容器内 named pipe + 双进程 | 避免 WebSocket 中继的复杂度，直接 pipe 通信更可靠 |
| 语言镜像 | 单镜像多语言（Ubuntu + gcc/python/java） | 减少镜像管理复杂度，牺牲少量镜像体积 |
| SPJ checker 协议 | testlib.h 兼容 | OI 社区标准，参考 DMOJ/Judge0 的 checker 接口设计 |

### 2.3.3 架构演进路线

| 阶段 | 架构变更 |
|---|---|
| V1（本次） | Judge Service 基础功能：ACM + SPJ + Interactive，C++ + Python |
| V2 | Java 支持；Worker 水平扩展（多实例 + Redis 任务分发）；代码查重 |
| V3 | AI 辅助调试（自动分析 WA/TLE 原因）；性能优化（预编译缓存） |

## 2.4 业务流程

### 2.4.1 ACM 标准比对流程

```mermaid
sequenceDiagram
    participant U as 用户
    participant FE as 前端
    participant BE as oi_platform
    participant JS as Judge Service
    participant ISO as Isolate

    U->>FE: 提交代码
    FE->>BE: POST /coding/{task_id}/submit
    BE->>BE: 解析 judge_config，构造 JudgeTaskRequest
    BE->>JS: POST /tasks { source_code, language, judge_type: "acm", test_cases }
    JS-->>BE: { task_id: "abc123" }
    BE-->>FE: { submission_id, judge_task_id }

    loop 每个 test_case
        JS->>ISO: 编译 source_code
        ISO-->>JS: compile success/fail
        JS->>ISO: 运行 binary (stdin=test_input)
        ISO-->>JS: stdout, time_ms, memory_kb, exit_code
        JS->>JS: 比对 stdout vs expected_output
    end

    JS->>JS: 汇总结果，写入 Redis
    JS->>BE: POST {callback_url} (Webhook)
    BE->>BE: 更新 oj_submissions 表

    FE->>BE: GET /coding/{task_id}/result (轮询)
    BE-->>FE: { verdict, score, details }
    FE-->>U: 展示评测结果
```

### 2.4.2 SPJ 特判流程

```mermaid
sequenceDiagram
    participant JS as Judge Service
    participant ISO as Isolate

    loop 每个 test_case
        JS->>ISO: 编译 user_code
        JS->>ISO: 运行 user binary (stdin=test_input)
        ISO-->>JS: user_stdout
        JS->>ISO: 运行 checker (args: input, expected, user_output)
        Note over ISO: checker 使用 testlib.h 风格接口<br/>exit 0=AC, 1=WA, 2=PE, 7=点分
        ISO-->>JS: checker exit_code, message
        JS->>JS: 根据 checker 结果判定 verdict
    end
```

### 2.4.3 Interactive 交互式流程

```mermaid
sequenceDiagram
    participant JS as Judge Service
    participant ISO as Isolate Container
    participant GRADER as Grader 进程
    participant USER as 用户进程

    JS->>ISO: 创建容器，准备 named pipes
    Note over ISO: /tmp/g2u (grader→user)<br/>/tmp/u2g (user→grader)

    par 并行启动
        JS->>ISO: 启动 grader (stdin=g2u_pipe, stdout=u2g_pipe)
        JS->>ISO: 启动 user binary (stdin=u2g_pipe, stdout=g2u_pipe)
    end

    loop 双向通信
        GRADER->>USER: 题目交互数据 (via pipe)
        USER->>GRADER: 用户回答 (via pipe)
    end

    GRADER-->>ISO: exit (0=AC, 1=WA)
    USER-->>ISO: exit / TLE / RE
    ISO-->>JS: 结果汇总
```

### 2.4.4 Subtask 分组提交流程（oi_platform 层）

```mermaid
flowchart TD
    A["用户提交代码"] --> B["oi_platform 解析 judge_config"]
    B --> C{"有 subtasks 配置?"}
    C -->|否| D["提交 1 个 JudgeTask<br/>(全部 test_cases)"]
    C -->|是| E["按 subtask 分组"]
    E --> F1["POST /tasks<br/>subtask_0: cases[0..3]"]
    E --> F2["POST /tasks<br/>subtask_1: cases[4..7]"]
    E --> F3["POST /tasks<br/>subtask_2: cases[8..9]"]
    F1 --> G["汇总所有 subtask 结果"]
    F2 --> G
    F3 --> G
    G --> H{"计算总分"}
    D --> I["score = 100 if all AC else 0"]
    H --> J["subtask 全部 AC → 得该 subtask 满分<br/>否则 → 0 分"]
    I --> K["返回结果给前端"]
    J --> K
```

## 2.5 关键技术选型

| 选型 | 选择 | 理由 |
|---|---|---|
| 沙箱引擎 | Isolate | IOI 官方方案，Linux namespace + cgroup + chroot，精确的 CPU time 控制，1-5ms 启动开销 |
| API 框架 | FastAPI | 与 oi_platform 技术栈一致，asyncio 原生支持，自动 OpenAPI 文档 |
| 结果存储 | Redis | 临时数据 TTL 自动过期，读写性能高，支持 pub/sub（未来实时推送） |
| 容器化 | Docker (privileged) | 开发/生产统一环境，macOS 兼容，容器内运行 Isolate |
| 进程管理 | asyncio.subprocess | 直接调用 Isolate CLI，无需额外进程管理器 |
| SPJ 接口 | testlib.h 兼容 | OI 社区标准，大量现有 checker 可直接复用 |
| 语言运行时 | Ubuntu 24.04 + gcc/g++ + python3 | 基础镜像，按需安装编译器和解释器 |

## 2.6 模块拆解

| 模块 | 描述 | 涉及文件 |
|---|---|---|
| M1: 项目初始化 | pyproject.toml, Dockerfile, docker-compose.yml, 项目结构 | 根目录 |
| M2: Isolate 沙箱封装 | Isolate CLI 封装：编译、执行、资源限制、meta 解析 | `sandbox/isolate.py` |
| M3: 语言配置 | 语言编译/运行命令、镜像配置 | `sandbox/languages.py` |
| M4: 数据模型 | JudgeTaskRequest, JudgeResult, TestCaseResult | `models/request.py`, `models/response.py` |
| M5: ACM 判题引擎 | stdout 比对：精确比对 + PE 检测（忽略行末空格/末尾空行） | `judge/acm.py` |
| M6: SPJ 判题引擎 | checker 编译 + 执行 + 结果解析 | `judge/spj.py` |
| M7: Interactive 判题引擎 | 双进程 named pipe 通信 + grader 结果判定 | `judge/interactive.py` |
| M8: 主编排引擎 | 编译 → 逐 test case 判题 → 汇总结果 | `judge/engine.py` |
| M9: Worker Pool | asyncio.Queue 任务队列 + 多 Worker 并发 | `worker/pool.py` |
| M10: Result Store | Redis 结果存储 + TTL + 轮询查询 | `store/result_store.py` |
| M11: API 路由 | POST /tasks, GET /tasks/{id}, GET /languages, Webhook | `api/routes.py` |
| M12: oi_platform 集成 - 后端 | judge_client, oj_submissions 表, 新 API 端点 | oi_platform `backend/app/` |
| M13: oi_platform 集成 - 前端 | Monaco Editor, 提交/结果 UI | oi_platform `frontend/src/` |

# 3 方案细节

## 3.1 依赖梳理

### 3.1.1 依赖组件梳理

| 依赖 | 用途 | 是否需要修改 |
|---|---|---|
| Isolate | 沙箱执行引擎 | 否（系统级安装） |
| Docker | 容器化部署 | 否 |
| Redis | 结果存储 | 否 |
| FastAPI | API 框架 | 否 |
| Python 3.10+ | 运行时 | 否 |
| oi_platform MySQL | oj_submissions 表 | 是（新增表） |
| oi_platform 后端 | judge_client + 新端点 | 是（新增模块） |
| oi_platform 前端 | 代码编辑器 + 结果展示 | 是（新增组件） |

### 3.1.2 依赖容灾

- **Judge Service 不可用**：降级为现有 VJudge AC 检测模式（保留兼容），前端提示"自建评测暂不可用，请使用外部 OJ 提交"
- **Redis 不可用**：Judge Service 降级为仅同步模式（`?wait=true`），不缓存结果；轮询接口返回 503
- **Isolate 异常**：Worker 捕获异常，标记任务为 `error` 状态，返回内部错误信息

## 3.2 核心技术细节

### 3.2.1 项目结构

```
judge-service/
├── docker-compose.yml
├── Dockerfile
├── pyproject.toml
├── app/
│   ├── __init__.py
│   ├── main.py                     # FastAPI app, lifespan, Worker Pool 启动
│   ├── config.py                   # Settings (from env)
│   ├── api/
│   │   ├── __init__.py
│   │   └── routes.py               # POST /tasks, GET /tasks/{id}, GET /languages
│   ├── models/
│   │   ├── __init__.py
│   │   ├── request.py              # JudgeTaskRequest, TestCase, CheckerConfig, GraderConfig
│   │   └── response.py             # JudgeResult, TestCaseResult, JudgeStatus
│   ├── sandbox/
│   │   ├── __init__.py
│   │   ├── isolate.py              # Isolate CLI 封装
│   │   └── languages.py            # 语言配置
│   ├── judge/
│   │   ├── __init__.py
│   │   ├── engine.py               # 主编排
│   │   ├── acm.py                  # ACM 比对
│   │   ├── spj.py                  # SPJ checker
│   │   └── interactive.py          # Interactive
│   ├── worker/
│   │   ├── __init__.py
│   │   └── pool.py                 # asyncio Worker Pool
│   └── store/
│       ├── __init__.py
│       └── result_store.py         # Redis 结果存储
├── checker/
│   └── testlib.h                   # testlib.h 头文件（SPJ checker 使用）
├── scripts/
│   └── install_isolate.sh          # Isolate 安装脚本
└── tests/
    ├── conftest.py
    ├── test_acm.py
    ├── test_spj.py
    ├── test_interactive.py
    ├── test_api.py
    └── fixtures/
        ├── hello.cpp
        ├── hello.py
        ├── wa_solution.cpp
        ├── checker.cpp
        ├── grader.cpp
        └── interactive_solution.cpp
```

### 3.2.2 Isolate 沙箱封装 (`sandbox/isolate.py`)

```python
from dataclasses import dataclass

@dataclass
class IsolateMeta:
    time: float          # CPU 时间 (秒)
    time_wall: float     # Wall 时间 (秒)
    max_rss: int         # 内存峰值 (KB)
    exit_code: int       # 退出码
    status: str          # OK / TO / SG / RE

@dataclass
class CompileResult:
    success: bool
    stdout: str
    stderr: str
    time_ms: int
    memory_kb: int
    meta: IsolateMeta | None

@dataclass
class ExecResult:
    exit_code: int
    stdout: str
    stderr: str
    time_ms: int
    memory_kb: int
    signal: str | None   # SIGKILL, SIGSEGV, etc.
    status: str          # OK / TO / SG / RE / OL / EL
    meta: IsolateMeta | None


class IsolateSandbox:
    BOX_ID_RANGE = range(0, 32)  # Isolate 默认支持 0-31 共 32 个 box

    def __init__(self, redis: Redis):
        self._redis = redis
        self._box_semaphore = asyncio.Semaphore(len(self.BOX_ID_RANGE))

    async def _acquire_box(self) -> int:
        """获取空闲 box ID（Redis SET 分布式分配）"""
        ...

    async def _release_box(self, box_id: int) -> None:
        """释放 box ID"""
        ...

    async def compile(
        self,
        source_code: str,
        language: str,
        time_limit_ms: int = 10000,
        memory_limit_kb: int = 524288,
    ) -> CompileResult:
        """
        1. acquire_box()
        2. isolate --init --box_id=N
        3. 写入 source_code 到 /box/solution.{ext}
        4. isolate --run --box_id=N --meta=/tmp/meta_N.txt
             --time=X --mem=Y --processes=64 --dir=/workspace
             -- compile_cmd
        5. 解析 meta 文件
        6. isolate --cleanup --box_id=N
        7. release_box()
        """

    async def execute(
        self,
        executable: str,
        stdin_data: str,
        time_limit_ms: int = 3000,
        memory_limit_kb: int = 262144,
        args: list[str] | None = None,
        extra_files: dict[str, str] | None = None,
    ) -> ExecResult:
        """
        1. acquire_box()
        2. isolate --init --box_id=N
        3. 写入 executable + extra_files 到 /box/
        4. 写入 stdin_data 到 /box/stdin.txt
        5. isolate --run --box_id=N --meta=/tmp/meta_N.txt
             --time=X --mem=Y --processes=64
             --stdin=/box/stdin.txt --stdout=/box/stdout.txt --stderr=/box/stderr.txt
             -- ./executable {args}
        6. 读取 stdout.txt, stderr.txt, meta_N.txt
        7. isolate --cleanup --box_id=N
        8. release_box()
        """

    async def execute_interactive(
        self,
        user_executable: str,
        grader_executable: str,
        test_input: str,
        user_time_limit_ms: int = 3000,
        user_memory_limit_kb: int = 262144,
        grader_time_limit_ms: int = 10000,
        grader_memory_limit_kb: int = 524288,
    ) -> tuple[ExecResult, ExecResult]:
        """
        1. acquire_box()
        2. isolate --init --box_id=N
        3. 创建 named pipes: /box/g2u, /box/u2g
        4. 写入 test_input 到 /box/input.txt
        5. 启动 grader 进程:
             stdin=/box/g2u, stdout=/box/u2g
             读取 /box/input.txt 作为题目数据
        6. 启动 user 进程:
             stdin=/box/u2g, stdout=/box/g2u
        7. 等待两进程完成（任意一个退出或超时）
        8. 解析 meta 文件
        9. cleanup + release_box()
        10. 返回 (user_result, grader_result)
        """

    def _parse_meta(self, meta_path: str) -> IsolateMeta:
        """
        解析 Isolate meta 文件:
        time:0.123
        time-wall:0.145
        max-rss:45632
        exitcode:0
        status:OK
        """

    async def _run_isolate(self, box_id: int, args: list[str],
                           stdin_data: bytes | None = None) -> tuple[int, bytes, bytes]:
        """底层 subprocess 调用 isolate CLI"""
        cmd = ["isolate", f"--box_id={box_id}"] + args
        proc = await asyncio.create_subprocess_exec(
            *cmd,
            stdin=asyncio.subprocess.PIPE,
            stdout=asyncio.subprocess.PIPE,
            stderr=asyncio.subprocess.PIPE,
        )
        stdout, stderr = await proc.communicate(input=stdin_data)
        return proc.returncode, stdout, stderr
```

**Isolate 资源限制配置**：

```python
ISOLATE_DEFAULTS = {
    "processes": 64,           # 最大进程数（防 fork bomb）
    "dir": "/workspace:rw",    # 工作目录
    "fsize": 1048576,          # 最大文件大小 1MB（防磁盘攻击）
    "no_cleanup": False,       # 每次清理临时文件
}
# 网络隔离：Isolate 默认禁止网络（不创建 network namespace）
# stdout/stderr 大小限制：通过 Isolate 的 --output-size 和 --stderr-size 限制（默认 1MB）
```

### 3.2.3 语言配置 (`sandbox/languages.py`)

```python
from dataclasses import dataclass

@dataclass
class LanguageConfig:
    id: str                      # "cpp", "c", "python", "java"
    name: str                    # "C++17", "C11", "Python 3.12", "Java 17"
    extension: str               # "cpp", "c", "py", "java"
    compile_cmd: str | None      # 编译命令模板，None 表示解释型语言
    run_cmd: str                 # 运行命令模板
    compile_time_limit_ms: int   # 编译时限
    compile_memory_limit_kb: int # 编译内存限制

LANGUAGES: dict[str, LanguageConfig] = {
    "cpp": LanguageConfig(
        id="cpp",
        name="C++17",
        extension="cpp",
        compile_cmd="g++ -O2 -std=c++17 -o solution solution.cpp",
        run_cmd="./solution",
        compile_time_limit_ms=10000,
        compile_memory_limit_kb=524288,
    ),
    "c": LanguageConfig(
        id="c",
        name="C11",
        extension="c",
        compile_cmd="gcc -O2 -std=c11 -o solution solution.c",
        run_cmd="./solution",
        compile_time_limit_ms=10000,
        compile_memory_limit_kb=524288,
    ),
    "python": LanguageConfig(
        id="python",
        name="Python 3.12",
        extension="py",
        compile_cmd=None,
        run_cmd="python3 solution.py",
        compile_time_limit_ms=0,
        compile_memory_limit_kb=0,
    ),
    "java": LanguageConfig(
        id="java",
        name="Java 17",
        extension="java",
        compile_cmd="javac -encoding UTF8 Main.java",
        run_cmd="java -Xmx{memory}m Main",
        compile_time_limit_ms=15000,
        compile_memory_limit_kb=524288,
    ),
}
```

### 3.2.4 数据模型

#### Request (`models/request.py`)

```python
class TestCase(BaseModel):
    input: str                              # 测试输入
    expected_output: str                    # 期望输出（SPJ/Interactive 模式可为空字符串）

class CheckerConfig(BaseModel):
    source_code: str                        # Checker 源码
    language: str = "cpp"                   # Checker 语言（通常 C++，使用 testlib.h）

class GraderConfig(BaseModel):
    source_code: str                        # Grader 源码
    language: str = "cpp"                   # Grader 语言
    test_input_template: str = ""           # Grader 如何读取题目数据（文件路径模板）

class JudgeTaskRequest(BaseModel):
    source_code: str                        # 用户源码
    language: str                           # "cpp" | "c" | "python" | "java"
    judge_type: Literal["acm", "spj", "interactive"]
    time_limit_ms: int = Field(default=3000, ge=100, le=30000)
    memory_limit_kb: int = Field(default=262144, ge=1024, le=1048576)  # 1MB ~ 1GB
    test_cases: list[TestCase] = Field(..., min_length=1, max_length=100)
    checker: CheckerConfig | None = None    # SPJ 必填
    grader: GraderConfig | None = None      # Interactive 必填
    callback_url: str | None = None         # Webhook 回调地址
```

#### Response (`models/response.py`)

```python
class TestCaseResult(BaseModel):
    index: int                              # test case 索引
    verdict: Literal["AC", "WA", "PE", "TLE", "MLE", "RE", "SG", "IGN"]
    time_ms: int
    memory_kb: int
    message: str | None = None              # WA 时的 diff hint / RE 时的错误信息

class JudgeResult(BaseModel):
    task_id: str
    status: Literal["pending", "compiling", "running", "done", "error"]
    verdict: str | None = None              # 整体: AC / WA / CE / ...
    total_time_ms: int = 0
    peak_memory_kb: int = 0
    details: list[TestCaseResult] | None = None
    compile_error: str | None = None
    created_at: datetime
    finished_at: datetime | None = None

class JudgeTaskResponse(BaseModel):
    task_id: str                            # 提交后立即返回

class LanguageInfo(BaseModel):
    id: str
    name: str
```

### 3.2.5 ACM 判题引擎 (`judge/acm.py`)

```python
class ACMJudge:
    def __init__(self, sandbox: IsolateSandbox):
        self._sandbox = sandbox

    async def judge(
        self,
        exec_result: ExecResult,
        expected_output: str,
    ) -> tuple[str, str | None]:
        """
        返回 (verdict, message)

        判定优先级: RE > TLE > MLE > WA > PE > AC

        比对逻辑:
        1. 先检查 exec_result.status:
           - TO → TLE
           - SG → RE (signal)
           - RE → RE (non-zero exit)
        2. 比对 stdout vs expected_output:
           a. 精确比对（逐字符）→ AC
           b. 忽略行末空格 + 末尾空行后比对 → PE
           c. 以上都不匹配 → WA（附带 diff hint: 第 N 行不同）
        """

    def _normalize(self, text: str) -> str:
        """移除每行末尾空格 + 末尾空行"""
        lines = text.rstrip().split("\n")
        return "\n".join(line.rstrip() for line in lines)

    def _diff_hint(self, expected: str, actual: str) -> str:
        """生成简洁的 diff 提示（前 5 处差异）"""
        ...
```

### 3.2.6 SPJ 判题引擎 (`judge/spj.py`)

```python
class SPJJudge:
    def __init__(self, sandbox: IsolateSandbox):
        self._sandbox = sandbox

    async def judge(
        self,
        user_exec_result: ExecResult,
        checker_source: str,
        checker_language: str,
        test_input: str,
        expected_output: str,
    ) -> tuple[str, str | None]:
        """
        1. 先检查 user_exec_result: TLE/MLE/RE 直接返回
        2. 编译 checker（缓存已编译的 checker）
        3. 准备 checker 的三个文件: input.txt, expected.txt, user_output.txt
        4. 运行 checker:
           checker input.txt expected.txt user_output.txt
        5. 根据 checker exit code:
           - 0 → AC
           - 1 → WA (stdout 中包含 reason)
           - 2 → PE
           - 7 → 部分分（stdout 中包含分数，oi_platform 层使用）
           - 其他 → Internal Error
        """

    async def _compile_checker(self, source: str, language: str) -> str:
        """编译 checker，返回可执行文件路径（LRU 缓存，key=hash(source)）"""
        ...
```

**Checker 协议（testlib.h 兼容）**：

```cpp
// checker.cpp 示例（testlib.h 风格）
#include "testlib.h"
int main(int argc, char* argv[]) {
    registerTestlibCmd(argc, argv);
    // argv[1] = input, argv[2] = expected output, argv[3] = user output
    // 使用 ouf (user output stream) 和 ans (answer stream) 读取

    long long user_ans = ouf.readLong();
    long long expected_ans = ans.readLong();

    if (user_ans != expected_ans) {
        quitf(_wa, "Expected %lld, got %lld", expected_ans, user_ans);
    }
    quitf(_ok, "Correct answer: %lld", user_ans);
}
```

**Checker exit code 映射**：

| testlib 宏 | Exit Code | 含义 |
|---|---|---|
| `_ok` | 0 | AC |
| `_wa` | 1 | WA |
| `_pe` | 2 | PE |
| `_pc(score)` | 7 | 部分分（stdout 输出分数） |
| `_fail` | -1 | Internal Error |

### 3.2.7 Interactive 判题引擎 (`judge/interactive.py`)

```python
class InteractiveJudge:
    def __init__(self, sandbox: IsolateSandbox):
        self._sandbox = sandbox

    async def judge(
        self,
        user_executable: str,
        grader_source: str,
        grader_language: str,
        test_input: str,
        user_time_limit_ms: int,
        user_memory_limit_kb: int,
    ) -> tuple[str, str | None]:
        """
        1. 编译 grader（缓存已编译的 grader）
        2. 调用 sandbox.execute_interactive()
        3. 判定逻辑:
           a. grader exit_code=0 → AC
           b. grader exit_code=1 → WA (grader stdout 中包含原因)
           c. grader TLE → 可能是 user 没响应导致 grader 等待 → 检查 user status → TLE/WA
           d. user TLE → TLE
           e. user RE → RE
           f. user MLE → MLE
           g. 两者都超时 → 以 user 的结果为准
        """

    async def _compile_grader(self, source: str, language: str) -> str:
        """编译 grader，返回可执行文件路径（LRU 缓存）"""
        ...
```

**Grader 协议**：

```cpp
// grader.cpp 示例（交互式猜数游戏）
#include <cstdio>
#include <cstdlib>
#include <cstring>

int main(int argc, char* argv[]) {
    // argv[1] = input file (题目数据)
    FILE* fin = fopen(argv[1], "r");
    int answer;
    fscanf(fin, "%d", &answer);
    fclose(fin);

    // 通过 stdin/stdout 与 user 交互
    int q;
    scanf("%d", &q);  // user 发问次数
    printf("%d\n", q > 20 ? 1 : 0);  // 回答
    fflush(stdout);

    int guess;
    scanf("%d", &guess);  // user 最终答案
    if (guess == answer) {
        exit(0);  // AC
    } else {
        fprintf(stderr, "Expected %d, got %d", answer, guess);
        exit(1);  // WA
    }
}
```

**Named Pipe 通信机制**：

```
┌─────────────────────┐         ┌─────────────────────┐
│     User Process    │         │   Grader Process    │
│                     │         │                     │
│  stdin ◀── u2g ────┤─────────┤──▶ stdout           │
│  stdout ──▶ u2g ───┤─────────┤◀── stdin            │
│                     │  pipe   │                     │
└─────────────────────┘         └─────────────────────┘

Isolate box 内:
  /tmp/g2u  (grader stdout → user stdin)
  /tmp/u2g  (user stdout → grader stdin)
  /tmp/input.txt  (测试数据，grader 读取)

实现:
  mkfifo /tmp/g2u /tmp/u2g
  grader < /tmp/g2u > /tmp/u2g &
  user   < /tmp/u2g > /tmp/g2u &
  wait
```

### 3.2.8 主编排引擎 (`judge/engine.py`)

```python
class JudgeEngine:
    def __init__(self, sandbox: IsolateSandbox):
        self._sandbox = sandbox
        self._acm = ACMJudge(sandbox)
        self._spj = SPJJudge(sandbox)
        self._interactive = InteractiveJudge(sandbox)

    async def judge(self, task: JudgeTaskRequest) -> JudgeResult:
        task_id = uuid4().hex
        result = JudgeResult(task_id=task_id, status="compiling", created_at=utcnow())

        # 1. 编译（编译型语言）
        if lang_config.compile_cmd:
            compile_result = await self._sandbox.compile(
                task.source_code, task.language,
                time_limit_ms=lang_config.compile_time_limit_ms,
                memory_limit_kb=lang_config.compile_memory_limit_kb,
            )
            if not compile_result.success:
                result.status = "done"
                result.verdict = "CE"
                result.compile_error = compile_result.stderr[:4096]
                result.finished_at = utcnow()
                return result

        # 2. Interactive 模式：grader 也需要编译
        if task.judge_type == "interactive":
            grader_executable = await self._interactive._compile_grader(...)
            ...

        # 3. 逐 test case 判题
        result.status = "running"
        details: list[TestCaseResult] = []

        for i, tc in enumerate(task.test_cases):
            match task.judge_type:
                case "acm":
                    case_result = await self._judge_acm(i, tc, ...)
                case "spj":
                    case_result = await self._judge_spj(i, tc, ...)
                case "interactive":
                    case_result = await self._judge_interactive(i, tc, ...)

            details.append(case_result)

            # ACM 模式优化：遇到第一个非 AC 即可停止（可选，通过参数控制）
            if task.judge_type == "acm" and case_result.verdict != "AC":
                # 填充剩余为 IGN (ignored)
                for j in range(i + 1, len(task.test_cases)):
                    details.append(TestCaseResult(index=j, verdict="IGN", time_ms=0, memory_kb=0))
                break

        # 4. 汇总
        result.status = "done"
        result.details = details
        result.verdict = self._aggregate_verdict(details)
        result.total_time_ms = sum(d.time_ms for d in details if d.verdict != "IGN")
        result.peak_memory_kb = max((d.memory_kb for d in details if d.verdict != "IGN"), default=0)
        result.finished_at = utcnow()
        return result

    def _aggregate_verdict(self, details: list[TestCaseResult]) -> str:
        """汇总整体 verdict:
        - 全部 AC → AC
        - 存在 CE → CE (不应该到这里)
        - 存在 RE → RE
        - 存在 TLE → TLE
        - 存在 MLE → MLE
        - 存在 WA → WA
        - 存在 PE → PE
        - 优先级: RE > TLE > MLE > WA > PE > AC
        """
        if all(d.verdict == "AC" for d in details if d.verdict != "IGN"):
            return "AC"
        priority = ["RE", "TLE", "MLE", "WA", "PE"]
        for v in priority:
            if any(d.verdict == v for d in details):
                return v
        return "WA"
```

### 3.2.9 Worker Pool (`worker/pool.py`)

```python
class JudgeWorkerPool:
    def __init__(self, engine: JudgeEngine, store: ResultStore,
                 max_workers: int = 4):
        self._queue: asyncio.Queue[str] = asyncio.Queue()
        self._engine = engine
        self._store = store
        self._max_workers = max_workers
        self._workers: list[asyncio.Task] = []

    async def start(self) -> None:
        for i in range(self._max_workers):
            w = asyncio.create_task(self._worker(i), name=f"judge-worker-{i}")
            self._workers.append(w)

    async def submit(self, task: JudgeTaskRequest) -> str:
        task_id = uuid4().hex
        await self._store.save(task_id, JudgeResult(
            task_id=task_id, status="pending", created_at=utcnow(),
        ))
        await self._queue.put((task_id, task))
        return task_id

    async def _worker(self, worker_id: int) -> None:
        while True:
            task_id, task = await self._queue.get()
            try:
                result = await self._engine.judge(task)
                await self._store.save(task_id, result)
                if task.callback_url:
                    await self._notify_webhook(task.callback_url, result)
            except Exception as e:
                logger.error("[Worker%d] Judge task %s failed: %s", worker_id, task_id, e)
                await self._store.save(task_id, JudgeResult(
                    task_id=task_id, status="error",
                    verdict="SE",  # System Error
                    details=[], compile_error=str(e)[:2048],
                    created_at=utcnow(), finished_at=utcnow(),
                ))

    async def _notify_webhook(self, url: str, result: JudgeResult) -> None:
        """POST 回调到 oi_platform"""
        try:
            async with httpx.AsyncClient(timeout=10) as client:
                await client.post(url, json=result.model_dump(mode="json"))
        except Exception as e:
            logger.error("[Webhook] Failed to notify %s: %s", url, e)
```

### 3.2.10 Result Store (`store/result_store.py`)

```python
class ResultStore:
    KEY_PREFIX = "judge:result:"
    TTL = 3600  # 1 hour

    def __init__(self, redis: Redis):
        self._redis = redis

    async def save(self, task_id: str, result: JudgeResult) -> None:
        key = f"{self.KEY_PREFIX}{task_id}"
        await self._redis.setex(key, self.TTL, result.model_dump_json())

    async def get(self, task_id: str) -> JudgeResult | None:
        key = f"{self.KEY_PREFIX}{task_id}"
        data = await self._redis.get(key)
        if data is None:
            return None
        return JudgeResult.model_validate_json(data)
```

### 3.2.11 API 路由 (`api/routes.py`)

```python
router = APIRouter()

@router.post("/tasks", response_model=JudgeTaskResponse, status_code=202)
async def create_task(request: JudgeTaskRequest):
    """提交判题任务"""
    # 校验: SPJ 必须有 checker, Interactive 必须有 grader
    if request.judge_type == "spj" and not request.checker:
        raise HTTPException(400, "checker is required for SPJ")
    if request.judge_type == "interactive" and not request.grader:
        raise HTTPException(400, "grader is required for interactive")

    task_id = await worker_pool.submit(request)
    return JudgeTaskResponse(task_id=task_id)

@router.get("/tasks/{task_id}", response_model=JudgeResult)
async def get_task_result(task_id: str):
    """查询判题结果"""
    result = await result_store.get(task_id)
    if result is None:
        raise HTTPException(404, "Task not found")
    return result

@router.get("/languages", response_model=list[LanguageInfo])
async def list_languages():
    """列出支持的语言"""
    return [LanguageInfo(id=lang.id, name=lang.name) for lang in LANGUAGES.values()]

@router.get("/health")
async def health_check():
    """健康检查"""
    return {"status": "ok", "isolate": await _check_isolate()}
```

### 3.2.12 Docker 部署

**Dockerfile**:

```dockerfile
FROM ubuntu:24.04

RUN apt-get update && apt-get install -y --no-install-recommends \
    python3.12 python3.12-venv python3-pip \
    g++ gcc \
    default-jdk \
    redis-tools \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/*

# 安装 Isolate
COPY scripts/install_isolate.sh /tmp/
RUN bash /tmp/install_isolate.sh && rm /tmp/install_isolate.sh

# 安装 Python 依赖
COPY pyproject.toml /app/
WORKDIR /app
RUN pip3 install --no-cache-dir .

COPY app/ /app/app/
COPY checker/ /app/checker/

EXPOSE 3000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "3000"]
```

**docker-compose.yml**:

```yaml
services:
  judge-service:
    build: .
    ports:
      - "3000:3000"
    privileged: true            # Isolate 需要 cgroup/namespace 权限
    environment:
      - MAX_WORKERS=4
      - REDIS_URL=redis://redis:6379
      - BOX_COUNT=32
    depends_on:
      - redis

  redis:
    image: redis:7-alpine
    volumes:
      - redis_data:/data

volumes:
  redis_data:
```

**install_isolate.sh**:

```bash
#!/bin/bash
set -e
cd /tmp
git clone https://github.com/ioi/isolate.git
cd isolate
make -j$(nproc) && make install
isolate --version
```

### 3.2.13 oi_platform 后端集成

#### 新增配置 (`backend/app/core/config.py`)

```python
JUDGE_SERVICE_URL: str = "http://judge-service:3000"
JUDGE_SERVICE_TIMEOUT: float = 10.0
JUDGE_SERVICE_API_KEY: str = ""
JUDGE_WEBHOOK_BASE_URL: str = ""  # 回调地址前缀
```

#### 新增 DB 模型

```python
class OjSubmissionORM(Base):
    __tablename__ = "oj_submissions"

    id: Mapped[str] = mapped_column(String(128), primary_key=True)
    task_id: Mapped[str] = mapped_column(String(128))          # oi_platform task_id
    user_id: Mapped[str] = mapped_column(String(50))           # username
    judge_task_ids: Mapped[str] = mapped_column(Text)          # JSON: ["judge_task_id_1", ...]
    source_code: Mapped[str] = mapped_column(Text)
    language: Mapped[str] = mapped_column(String(20))
    status: Mapped[str] = mapped_column(String(20), default="pending")
    verdict: Mapped[str | None] = mapped_column(String(20), nullable=True)
    score: Mapped[int] = mapped_column(default=0)
    max_score: Mapped[int] = mapped_column(default=100)
    details_json: Mapped[str | None] = mapped_column(Text, nullable=True)
    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now())
    finished_at: Mapped[datetime | None] = mapped_column(DateTime(timezone=True), nullable=True)
```

#### 新增 Judge Client (`backend/app/services/judge_client.py`)

```python
class JudgeClient:
    def __init__(self, base_url: str, timeout: float = 10.0):
        self._client = httpx.AsyncClient(base_url=base_url, timeout=timeout)

    async def submit(self, request: JudgeTaskRequest) -> str:
        resp = await self._client.post("/tasks", json=request.model_dump())
        resp.raise_for_status()
        return resp.json()["task_id"]

    async def get_result(self, task_id: str) -> JudgeResult | None:
        resp = await self._client.get(f"/tasks/{task_id}")
        if resp.status_code == 404:
            return None
        resp.raise_for_status()
        return JudgeResult(**resp.json())

    async def list_languages(self) -> list[LanguageInfo]:
        resp = await self._client.get("/languages")
        resp.raise_for_status()
        return [LanguageInfo(**l) for l in resp.json()]
```

#### Subtask 分组提交逻辑

```python
async def submit_with_subtasks(
    judge_client: JudgeClient,
    source_code: str,
    language: str,
    judge_config: dict,
) -> str:
    """提交代码，自动按 subtask 分组。返回本地 submission_id"""

    test_cases = judge_config["test_cases"]
    subtasks = judge_config.get("subtasks")
    judge_type = judge_config["judge_type"]

    if not subtasks:
        # 无 subtask：一次提交全部 test case
        judge_task_id = await judge_client.submit(JudgeTaskRequest(
            source_code=source_code,
            language=language,
            judge_type=judge_type,
            test_cases=[TestCase(**tc) for tc in test_cases],
            time_limit_ms=judge_config.get("time_limit_ms", 3000),
            memory_limit_kb=judge_config.get("memory_limit_kb", 262144),
            ...
        ))
        judge_task_ids = [judge_task_id]
        max_score = 100
    else:
        # 按 subtask 分组提交
        judge_task_ids = []
        max_score = sum(s["score"] for s in subtasks)
        for subtask in subtasks:
            cases = [TestCase(**test_cases[i]) for i in subtask["indices"]]
            judge_task_id = await judge_client.submit(JudgeTaskRequest(
                source_code=source_code,
                language=language,
                judge_type=judge_type,
                test_cases=cases,
                time_limit_ms=judge_config.get("time_limit_ms", 3000),
                memory_limit_kb=judge_config.get("memory_limit_kb", 262144),
                ...
            ))
            judge_task_ids.append(judge_task_id)

    # 创建本地 submission 记录
    submission_id = uuid4().hex
    await submission_db.create(
        id=submission_id,
        task_id=judge_config["task_id"],
        user_id=judge_config["username"],
        judge_task_ids=json.dumps(judge_task_ids),
        source_code=source_code,
        language=language,
        max_score=max_score,
    )
    return submission_id


async def poll_submission_result(
    judge_client: JudgeClient,
    submission: OjSubmissionORM,
    subtasks: list[dict] | None,
) -> tuple[str, int]:
    """轮询所有 judge_task，汇总 verdict 和 score"""
    judge_task_ids = json.loads(submission.judge_task_ids)
    all_ac = True
    total_score = 0

    for i, jtid in enumerate(judge_task_ids):
        result = await judge_client.get_result(jtid)
        if result is None or result.status != "done":
            return "pending", 0

        subtask_ac = all(d.verdict == "AC" for d in (result.details or []))

        if subtasks:
            if subtask_ac:
                total_score += subtasks[i]["score"]
        else:
            if not subtask_ac:
                all_ac = False

    if subtasks:
        verdict = "AC" if total_score == sum(s["score"] for s in subtasks) else "WA"
    else:
        verdict = "AC" if all_ac else "WA"

    return verdict, total_score
```

#### 新增 API 端点 (`backend/app/api/endpoints/coding.py` 扩展)

```
POST /coding/{task_id}/submit       提交代码到 Judge Service
GET  /coding/{task_id}/submissions  获取提交历史
GET  /coding/{task_id}/result       获取最新提交的判题结果
POST /webhooks/judge                接收 Judge Service Webhook 回调
```

#### CodingTaskExtra 扩展 (`backend/app/schemas/content.py`)

```python
class JudgeConfigSchema(BaseModel):
    judge_type: Literal["acm", "spj", "interactive"] = "acm"
    time_limit_ms: int = 3000
    memory_limit_kb: int = 262144
    test_cases: list[dict]                          # [{"input": "...", "expected_output": "..."}]
    subtasks: list[dict] | None = None              # [{"name": "...", "score": 30, "indices": [0,1,2,3]}]
    checker: dict | None = None                     # {"source_code": "...", "language": "cpp"}
    grader: dict | None = None                      # {"source_code": "...", "language": "cpp"}

class CodingTaskExtra(BaseModel):
    oj_link: str = ""                               # 保留兼容 VJudge 模式
    language: str = "cpp"
    description: str | None = None
    tutorial: str | None = None
    judge_config: JudgeConfigSchema | None = None   # 新增：自建判题配置
```

当 `judge_config` 存在时走自建判题，否则走原有 VJudge AC 检测（向后兼容）。

#### Webhook 端点

```python
@router.post("/webhooks/judge")
async def judge_webhook(request: Request):
    """Judge Service 完成判题后回调"""
    result = JudgeResult(**(await request.json()))
    # 查找对应的 oj_submission
    # 更新 status, verdict, score, details_json, finished_at
    # 如果 verdict=AC 且是最后一次提交，更新 user_task 状态
```

### 3.2.14 oi_platform 前端集成

#### 代码编辑器

```typescript
// 使用 Monaco Editor（@monaco-editor/react）
// 支持语法高亮、代码补全、语言切换
// 提交按钮 → POST /coding/{task_id}/submit
// 轮询结果 → GET /coding/{task_id}/result (每 1s 轮询，直到 status=done)
```

#### 结果展示

```typescript
// 展示格式:
// ┌─────────────────────────────────────────────┐
// │ Verdict: AC ✅          Score: 100 / 100    │
// ├──────┬──────────┬─────────┬────────┬───────┤
// │  #   │ Verdict  │  Time   │ Memory │ Hint  │
// ├──────┼──────────┼─────────┼────────┼───────┤
// │  1   │   AC ✅  │  12 ms  │ 1.2 MB │       │
// │  2   │   AC ✅  │   8 ms  │ 1.1 MB │       │
// │  ... │  ...     │  ...    │  ...   │       │
// │ 10   │   AC ✅  │  45 ms  │ 2.3 MB │       │
// └──────┴──────────┴─────────┴────────┴───────┘

// Subtask 模式:
// ┌─────────────────────────────────────────────┐
// │ Subtask 1 (30分): AC ✅  |  Subtask 2 (40分): WA ❌  |  Subtask 3 (30分): AC ✅  │
// │ Score: 60 / 100                             │
// └─────────────────────────────────────────────┘
```

# 4 监控与报警

## 4.1 核心指标

| 指标 | 目标 |
|---|---|
| 单次判题延迟（10 test case） | P95 < 5s |
| API 响应延迟 | P99 < 200ms |
| Worker 利用率 | < 80% |
| Isolate box 利用率 | < 80% |
| 判题成功率 | > 99% |
| Webhook 回调成功率 | > 99.9%（含重试） |

## 4.2 日志与埋点

```python
# Judge Service 日志
logger.info("[Judge] task_id=%s judge_type=%s language=%s verdict=%s time=%dms", ...)
logger.error("[Judge] task_id=%s error: %s", ..., exc_info=True)
logger.warning("[Worker] box_id=%d acquire timeout, waiting...")
logger.info("[Webhook] callback url=%s status=%d", url, resp.status_code)

# oi_platform 后端日志
logger.info("[JudgeClient] submit task_id=%s judge_task_ids=%s", ...)
logger.info("[JudgeClient] poll result task_id=%s verdict=%s score=%d", ...)
```

## 4.3 报警

- Judge Service 5xx 错误率 > 1% 触发报警
- Worker Pool 队列积压 > 50 触发报警
- Isolate box 耗尽（acquire 超时）触发报警
- Webhook 回调连续失败 > 3 次触发报警
- Redis 连接异常触发报警

# 5 项目管理

## 5.1 工作量拆解

| 任务 | 预估工期 | 依赖 |
|---|---|---|
| M1: 项目初始化（pyproject.toml, Dockerfile, docker-compose, Isolate 安装验证） | 1 天 | - |
| M2: Isolate 沙箱封装（compile, execute, meta 解析, box 分配） | 2 天 | M1 |
| M3: 语言配置 + Dockerfile 语言镜像 | 0.5 天 | M1 |
| M4: 数据模型（Request/Response） | 0.5 天 | - |
| M5: ACM 判题引擎（输出比对 + PE 检测 + diff hint） | 1 天 | M2 |
| M6: API 路由 + Worker Pool + Result Store | 1.5 天 | M4, M5 |
| M7: SPJ 判题引擎（checker 编译/执行/缓存 + testlib 协议） | 2 天 | M2, M6 |
| M8: Interactive 判题引擎（named pipe + 双进程 + 超时处理） | 3 天 | M2, M6 |
| M9: 主编排引擎（编译 → 判题 → 汇总） | 1 天 | M5, M7, M8 |
| M10: Webhook 回调 | 0.5 天 | M6 |
| M11: 单元测试 + 集成测试 | 2 天 | M9 |
| M12: oi_platform 后端集成（judge_client, oj_submissions, 新端点, Subtask 逻辑） | 2 天 | M9 |
| M13: oi_platform 前端集成（Monaco Editor, 提交/结果 UI） | 2 天 | M12 |
| 联调 + E2E 测试 | 2 天 | 全部 |

**总预估：21 天（约 4 周）**

### 建议迭代顺序

| 迭代 | 内容 | 交付物 |
|---|---|---|
| Sprint 1（1.5 周） | M1-M6 | Judge Service 可用：ACM 判题 + API + Docker 部署 |
| Sprint 2（1 周） | M7-M10 | SPJ + Interactive + Webhook |
| Sprint 3（0.5 周） | M11 | 完整测试覆盖 |
| Sprint 4（1 周） | M12-M13 + 联调 | oi_platform 全链路集成 |

## 5.2 风险预估

| 风险 | 概率 | 影响 | 应对 |
|---|---|---|---|
| Isolate 在 Docker privileged 模式下的兼容性问题 | 中 | 高 | 提前在 M1 验证 Isolate + Docker privileged，确认 cgroup v2 可用 |
| Interactive 双进程 pipe 通信死锁 | 中 | 高 | 设置 grader 和 user 的 wall-time 上限；超时强制 SIGKILL 两进程 |
| Isolate box 并发竞争 | 低 | 中 | Redis SET 分配 box ID，SizedSemaphore 控制并发数 |
| 大量并发导致 Docker 主机资源耗尽 | 低 | 高 | 限制 Worker 数 + box 数；监控 CPU/内存；设置队列上限 |
| oi_platform 现有 coding task 兼容性 | 低 | 中 | judge_config 为 None 时走原有 VJudge 逻辑，零影响 |
| Judge0/Piston 的 GPL 代码误入 | 低 | 高 | 不复制任何 Judge0/Piston 源码，仅参考架构设计思路 |

## 5.3 技术债务

| 债务 | 影响 | 消解计划 |
|---|---|---|
| V1 仅支持 C++ 和 Python，不支持 Java | Java 用户需使用 VJudge | V2 添加 Java 支持 |
| Checker/Grader 编译结果无持久化缓存 | 重启后首次 SPJ/Interactive 编译较慢 | V2 添加文件系统缓存（hash → executable） |
| Worker Pool 为单进程 asyncio | 无法利用多核 | V2 多 Worker 进程 + Redis 任务分发 |
| Webhook 无重试机制 | 偶发回调失败 | V2 添加重试队列（最多 3 次，指数退避） |
| 结果仅存 Redis（TTL 1h） | 历史结果丢失 | oi_platform 侧持久化到 MySQL（oj_submissions 表） |

# 6 单元测试

## 6.1 测试策略

- Judge Service 核心模块优先覆盖：ACM 比对、SPJ checker、Interactive 通信、Isolate 封装
- 覆盖率目标：新增代码 ≥ 90%
- oi_platform 集成层：judge_client、Subtask 分组逻辑、Webhook 处理

## 6.2 测试用例设计

### ACM 判题

| 用例 | 类型 | 预期 |
|---|---|---|
| 输出完全匹配 | 正常 | AC |
| 输出有多余行末空格 | 正常 | PE |
| 输出有多余末尾空行 | 正常 | PE |
| 输出内容错误 | 正常 | WA + diff hint |
| 运行超时 | 正常 | TLE |
| 内存超限 | 正常 | MLE |
| 运行时崩溃 (SIGSEGV) | 正常 | RE |
| 编译错误 | 正常 | CE + 错误信息 |
| 空输入空输出 | 边界 | AC |
| 超大输入 (1MB) | 边界 | 正常评测 |
| 循环 fork bomb | 安全 | RE (processes limit) |

### SPJ 判题

| 用例 | 类型 | 预期 |
|---|---|---|
| checker 返回 exit 0 | 正常 | AC |
| checker 返回 exit 1 | 正常 | WA + reason |
| checker 返回 exit 2 | 正常 | PE |
| checker 返回 exit 7 | 正常 | 部分分 |
| checker 编译失败 | 异常 | SE (System Error) |
| checker 自身超时 | 异常 | SE |
| checker 访问文件系统 | 安全 | 被沙箱拦截 |

### Interactive 判题

| 用例 | 类型 | 预期 |
|---|---|---|
| 正常交互完成 | 正常 | AC |
| 用户程序超时不响应 | 正常 | TLE |
| grader 判定 WA | 正常 | WA |
| 用户程序崩溃 | 正常 | RE |
| 用户程序输出过多导致 pipe 堵塞 | 边界 | TLE/RE |
| grader 崩溃 | 异常 | SE |

### Isolate 沙箱

| 用例 | 类型 | 预期 |
|---|---|---|
| 正常编译和执行 | 正常 | 返回 stdout |
| 网络访问被禁止 | 安全 | 连接失败 |
| 文件系统写入被限制 | 安全 | 写入失败 |
| 进程数超限 | 安全 | fork 失败 |
| 内存超限 | 安全 | OOM / SIGKILL |
| CPU 时间超限 | 安全 | SIGKILL |

### Subtask 分组（oi_platform 侧）

| 用例 | 类型 | 预期 |
|---|---|---|
| 全部 subtask AC | 正常 | 总分 = 满分 |
| 部分 subtask AC | 正常 | 总分 = AC subtask 分数之和 |
| 无 subtask 配置 | 正常 | 全 AC → 100 分，否则 0 分 |
| subtask 部分提交失败 | 异常 | 忽略失败 subtask，汇总成功的部分 |

## 6.3 测试工具与框架

- Judge Service: pytest + pytest-asyncio（与 oi_platform 后端一致）
- oi_platform 后端: pytest + pytest-asyncio（沿用现有配置）
- oi_platform 前端: vitest（沿用现有配置）

## 6.4 CI 集成

- Judge Service: `ruff check . && ruff format --check . && mypy . && pytest tests/ -v --cov=app --cov-report=xml`
- oi_platform 后端: `bash backend/ci.sh`（lint → mypy → pytest → diff-cover ≥ 90%）
- oi_platform 前端: `bash frontend/ci.sh`（lint → typecheck → vitest → diff-cover ≥ 90%）

# 7 技术评审 Checklist

- [ ] Isolate 在 Docker privileged + cgroup v2 下正常工作（M1 验证）
- [ ] 所有用户代码在 Isolate 沙箱内执行，禁止网络、限制进程数/文件数/内存/CPU 时间
- [ ] Judge Service 无 GPL 依赖，所有代码和依赖均为 MIT/BSD 协议
- [ ] SPJ checker 使用 testlib.h 兼容协议，与 OI 社区标准一致
- [ ] Interactive 使用 named pipe 双进程通信，无死锁风险（wall-time 兜底）
- [ ] Isolate box 通过 Redis SET 分配，防止并发竞争
- [ ] Judge Service 无状态，结果仅存 Redis（TTL 1h），重启后重新执行
- [ ] Subtask 在 oi_platform 层处理，Judge Service 不感知
- [ ] judge_config 为 None 时走原有 VJudge 逻辑，向后兼容
- [ ] Worker Pool 队列有上限，防止资源耗尽
- [ ] Webhook 回调失败不影响判题结果存储（轮询兜底）
- [ ] oi_platform 侧 oj_submissions 表持久化评测历史
- [ ] 编译错误信息截断至 4KB，防止恶意代码产生超大错误输出
- [ ] stdout/stderr 通过 Isolate 的 --output-size / --stderr-size 限制（默认 1MB）
