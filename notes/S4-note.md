

## 目录

- [1. S0–S4 的演进](#1-s0s4-的演进)
- [2. S4 的总体架构](#2-s4-的总体架构)
- [3. Session、Run、Step、Task](#3-sessionrunsteptask)
- [4. S4 新增知识点与源码](#4-s4-新增知识点与源码)
- [5. 从启动到一轮执行：完整调用链](#5-从启动到一轮执行完整调用链)
- [6. 前三阶段机制如何继续工作](#6-前三阶段机制如何继续工作)
- [7. 两轮对话手工推演](#7-两轮对话手工推演)
- [8. 本地验证与 Debug](#8-本地验证与-debug)
- [9. 边界、潜在问题与改进](#9-边界潜在问题与改进)
- [10. 自测与面试复盘](#10-自测与面试复盘)
- [11. 源码阅读索引](#11-源码阅读索引)

---

## 1. S0–S4 的演进

理解整个项目的最佳方法不是从第一个 Python 文件顺序读到最后一个，而是每个阶段只问一个问题：原来的运行模式缺少什么？新模块解决了什么？原有内核是否需要重写？

| 阶段 | 要解决的问题 | 核心机制 | 结果 |
|---|---|---|---|
| S0 | 客户端怎样联系常驻 Core？ | TCP、NDJSON、JSON-RPC、类型化协议 | CLI 能 ping daemon |
| S1 | LLM 怎样从回答变成执行任务？ | AgentRunner、AgentLoop、工具注册、消息回填 | 单次任务可在 CLI 进程内执行 |
| S2 | 怎样让不同客户端看到同一执行过程？ | Runner 迁移到 daemon、EventBus、IPC 推送 | CLI 不再直接运行 Agent |
| S3（含 Trace） | 怎样规划复杂任务、显示过程、定位故障？ | TaskManager、任务工具、TUI、三层 Trace | 任务拆解、可观测执行 |
| S4 | 下一轮怎样接着上一轮继续？ | SessionManager、SessionStore、Thread、Notes、chat | 一个会话容纳多次 Run |

S1 到 S2 的迁移可直接比较 [S1 CLI run](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/refs/heads/stage/s1/src/kama_claude/cli/commands/run.py) 和 [S2 CLI run](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/refs/heads/stage/s2/src/kama_claude/cli/commands/run.py)：前者直接构造 Runner，后者构造 SocketClient。

S4 最重要的转变：**把原有的单次执行引擎包装在一个生命周期更长的会话容器里。** 不是替换 ReAct，不是训练模型，也不是让模型进程长期驻留来记忆，而是由应用程序保存并重建下一次模型调用的输入。

### 1.1 两个不同层次的循环

```text
S1–S3：
    goal → [LLM → 工具 → 结果 → LLM ...] → 结束

S4：
    Session 创建
      第 1 轮用户消息 → Run 1 [LLM / 工具循环] → 等待输入
      第 2 轮用户消息 → Run 2 [LLM / 工具循环] → 等待输入
      第 3 轮用户消息 → Run 3 [LLM / 工具循环] → 等待输入
    Session 关闭
```

内层循环是 `AgentLoop.run()`，其基本单位是 Step；外层循环由 CLI/TUI 的交互和 SessionManager 协作完成。SessionManager 本身不是一个永远运行的 AgentLoop，它在每次收到新消息时启动一个新的 Runner。

### 1.2 S3 与 S4 的已核实差异

| 关注点 | S3 | S4 |
|---|---|---|
| CLI `run` | 向 daemon 发起 `agent.run` | 接口保留，但 daemon 内部创建 one_shot session |
| 多轮输入 | Run 是独立执行单位 | `kama chat` 与 TUI 通过 Session 连续交互 |
| Runner 输入 | goal、run_id | 增加可选 session、store |
| ExecutionContext | 从 goal 起步 | 支持 prefill_messages 与 session_notes |
| 模型 system 参数 | 原有基础指令 | 可以注入会话 notes |
| 工具 | 基础工具 + 任务工具 | 会话模式额外注册 note_save |
| 持久化 | `runs/<run_id>/...` | 会话下组织 runs、thread、notes、meta |
| IPC | core.ping、agent.run、event.subscribe | 追加四个 session 命令与五类生命周期事件 |
| 事件回放 | 从旧 runs 目录查找 | 还可以查找 session 下的 run 日志 |

直接对照：[S3 Runner](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/refs/heads/stage/s3/src/kama_claude/core/runner.py)、[S4 Runner](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/refs/heads/stage/s4/src/kama_claude/core/runner.py)、[S3 Context](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/refs/heads/stage/s3/src/kama_claude/core/context.py)、[S4 Context](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/refs/heads/stage/s4/src/kama_claude/core/context.py)。S5 的权限系统、S6 的压缩、S7 的扩展能力不要提前算作 S4 的功能。

## 2. S4 的总体架构

```mermaid
flowchart TD
    U[用户] --> C[CLI / TUI]
    C -->|JSON-RPC over TCP NDJSON| S[SocketServer]
    S --> A[CoreApp]
    A --> M[SessionManager]
    M <--> SS[SessionStore]
    SS <--> F[(meta / thread / notes)]
    M --> R[AgentRunner]
    R --> X[ExecutionContext]
    R --> L[AgentLoop]
    X <--> L
    L <--> P[LLMProvider]
    P <--> API[Anthropic API]
    L --> I[invoke_tool]
    I --> T[ToolRegistry / 工具]
    T --> TM[TaskManager]
    T -->|note_save| SS
    R --> B[EventBus]
    L --> B
    P --> B
    I --> B
    M --> B
    B --> E[EventWriter]
    E --> EF[(events.jsonl)]
    B --> IPC[IpcEventBroadcaster]
    IPC -->|事件推送| C
    B --> TR[TraceWriter]
    S --> TR
    P -. TracingProvider 装饰 .-> TR
```

图中的连线是职责和数据依赖示意，不等同于 Python 逐行调用顺序。特别是 Trace 的 LLM 记录由包裹 Provider 的 `TracingProvider` 产生；SocketServer 与 EventBus 负责其他层的记录。

可以把系统看成五层：

| 层 | 文件或目录（相对 `src/kama_claude/`） | 负责什么 |
|---|---|---|
| 表现层 | `cli/`, `tui/` | 收集用户输入，显示事件 |
| 通信层 | `core/transport/`, `core/bus/` | 消息封装、请求路由、事件推送 |
| 会话层 | `core/session/` | 生命周期、并发控制、存储 |
| 执行层 | `core/runner.py`, `core/context.py`, `core/loop.py` | 依赖组装、单轮状态、模型工具循环 |
| 能力与观测层 | `core/llm/`, `core/tools/`, `core/task/`, `core/events/`, `core/trace/` | 模型适配、工具执行、任务记录、日志与追踪 |

记忆数据从 SessionStore 进入 ExecutionContext，再进入模型 API；展示数据则走 EventBus 和 IPC。这是两条并行但不同的数据流。

## 3. Session、Run、Step、Task

| 概念          | 含义                   | 生命周期 / 标识                   |
| ----------- | -------------------- | --------------------------- |
| Session     | 一个逻辑会话               | 可包含多次 Run；`sess-...`        |
| Run         | 处理一条用户输入的一次 Agent 执行 | 每轮新 `run_id`，有独立状态和 step 计数 |
| Step        | AgentLoop 的一次模型决策周期  | 每个 Run 从 1 递增；可能执行多个工具      |
| Tool call   | 模型提出的一次工具请求          | `tool_use_id` 对应工具结果        |
| Task        | 模型通过任务工具创建的计划事项      | 当前 Run 的 `.tasks/` 下的整数 ID  |
| RPC request | 客户端向服务端发送的请求         | JSON-RPC `id`，与 run_id 不同   |

举例：用户在一场聊天里先要求写一个函数，再要求补测试。会话 ID 不变，Run ID 变化；两次 Run 可以分别有多个 Step，每个 Step 又可能有多个 Tool call。Task 是模型主动维护的待办，不等于 Step，也不是 Python 的 `asyncio.Task`。

一个重要的跨轮边界：任务工具用的是 Run 私有目录。第 2 轮能通过 Thread 知道第 1 轮曾经创建任务 1，但第 2 轮的 `task_get(1)` 不会因此自动读取第 1 轮的任务文件。业务上的长期计划和执行器内部任务状态是不同问题。

## 4. S4 新增知识点与源码

### 4.1 Session 数据模型：生命周期独立于 Run

阅读 [`core/session/model.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/refs/heads/stage/s4/src/kama_claude/core/session/model.py)。

`Session` 是 dataclass，包含 `id`、`mode`、`status`、`title`、`created_at`、`updated_at`、`run_ids`。`to_dict/from_dict` 负责与 JSON 元数据之间的转换。`field(default_factory=list)` 避免多个 Session 共用一个默认列表。

```mermaid
stateDiagram-v2
    [*] --> active: create
    active --> waiting_for_input: chat run 返回
    waiting_for_input --> waiting_for_input: 后续 chat run 返回
    active --> closed: one_shot run 返回 / close
    waiting_for_input --> closed: close
    closed --> [*]
```

注意：这张图刻意不画 `waiting_for_input → active` 的赋值，因为当前 `send_message()` 只发布 `SessionResumedEvent`，没有把 status 改回 active。Run 是否正在运行还要参考每个 session 的锁。Session status 与 Run status 是两套状态：前者表示会话生命周期，后者表示一次执行成功、失败还是运行中。

### 4.2 SessionStore：文件型会话存储

阅读 [`core/session/store.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/refs/heads/stage/s4/src/kama_claude/core/session/store.py)。这层只关心数据格式和 I/O，不决定什么时候开启下一轮。

典型目录（按源码推导，文件按需生成）：

```text
~/.kama/
├── sessions/
│   └── sess-xxxxxxxxxxxx/
│       ├── meta.json
│       ├── thread.jsonl
│       ├── notes.md                 # 有 note_save 后才会出现
│       └── runs/
│           ├── <run_id_1>/
│           │   ├── events.jsonl
│           │   └── .tasks/
│           │       └── task_1.json  # 有任务时才会出现
│           └── <run_id_2>/
│               ├── events.jsonl
│               └── .tasks/
├── logs/core.log
└── traces/daemon.jsonl
```

| 文件 | 给谁使用 | 用途 |
|---|---|---|
| meta.json | SessionManager/开发者 | 身份、模式、状态、时间及关联 Run |
| thread.jsonl | Runner/LLM | 重放对话和工具交互 |
| notes.md | Runner/LLM | 用于后续轮次的简明事实、决定、偏好 |
| events.jsonl | 客户端/调试者 | 按事件回看一次执行 |
| daemon.jsonl | 调试者 | 关联 IPC、事件、模型 API 三层 |
| task_*.json | TaskManager/模型 | 当前轮的结构化工作计划 |

`thread.jsonl` 是追加式记录，每行是一个 JSON 对象，不是一个大 JSON 数组。记录中有时间、role、content，部分还有 run_id。`read_messages()` 读取时构造 LLM 所需的 `{role, content}`，剔除时间和 run_id 等存储字段。遇到坏 JSON 行或未知 role 会跳过并记录警告。

为什么不直接用 events.jsonl 充当聊天历史？事件是给观察者的，包含 token 增量、耗时、状态和工具展示信息；模型需要按 API 语义组织的完整消息块。两者的正确性要求不同。

### 4.3 Anthropic 消息协议与未配对工具调用的修复

Thread 不只是用户与助手的可见文本。假设模型请求读取文件，完整的消息结构类似下面这个教学示例：

```json
[
  {"role":"user","content":"读取 README 并总结"},
  {"role":"assistant","content":[
    {"type":"tool_use","id":"toolu_demo","name":"read_file","input":{"path":"README.md"}}
  ]},
  {"role":"user","content":[
    {"type":"tool_result","tool_use_id":"toolu_demo","content":"文件内容……"}
  ]},
  {"role":"assistant","content":[{"type":"text","text":"总结……"}]}
]
```

关键点：

- Anthropic 的工具结果是 `role=user` 内的 `tool_result` block，并不意味着是真人发送了一条聊天消息。
- `tool_use_id` 把请求和结果关联起来；多个工具结果可以在同一 user 消息内组织。
- 下一轮重放时不能随便丢弃 tool_use 或 tool_result 的一半，否则可能破坏 API 消息约束。

`_trim_orphan_tool_use()` 的思想相当于维护一个未完成的括号集合。用 `pending` 记下尚无结果的工具 ID，每当全部匹配完，就更新安全截断点 `last_balanced`。如果遍历到尾部仍有 pending，则返回最后一个安全前缀。

```text
索引   message                      pending    安全前缀长度
1      user: 问题                   {}         1
2      assistant: tool_use A        {A}        1
3      user: tool_result A          {}         3
4      assistant: tool_use B        {B}        3
5      user: 下一条问题             {B}        3

结尾仍有 B 未匹配 → 返回前 3 条。
```

这是 S4 引入的**持久化消息协议修复**，不是上下文压缩。它不会因 token 数过多删除旧消息，也不会修改磁盘文件；它只返回一个裁剪后的消息列表。进一步的边界见第 9 节。

### 4.4 SessionManager：会话的编排层

阅读 [`core/session/manager.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/refs/heads/stage/s4/src/kama_claude/core/session/manager.py)。重点看 `create()`、`send_message()`、`close()`、`get_history()`。

构造函数接收 Store、Runner 工厂、Bus，体现依赖注入。管理器不需要自行了解 LLM SDK 或每个工具的构造细节，测试时也可以传入替身 Runner。

`create()` 创建 ID、Session 实例、对应的 asyncio.Lock，并写入元数据；`send_message()` 才真正触发推理。`one_shot` 模式一轮后自动关闭，`chat` 模式一轮后等待输入。

理解 `send_message()` 可以抓住三个阶段：

1. **进入临界区**：取得会话，检查 busy/closed。以 session 为粒度加锁，禁止同一个 session 并发处理两轮。
2. **本轮执行**：用户消息先落盘，然后登记 run_id、写 meta，调用新 Runner。这个顺序使当前用户消息和之前的消息都能被 Runner 读取。
3. **退出临界区**：正常返回后根据 mode 更新状态，发送会话事件，再保存 meta，返回 run_id。

错误码：`-32010` 会话不存在，`-32011` 会话已关闭，`-32012` 会话忙。`close()` 同样拒绝在 session 忙时执行；它不会删除已写文件，也不是 cancel run 命令。

这里的 `asyncio.Lock` 不是线程锁，也不是一个跨进程数据库事务。它解决的是 daemon 内多个协程对同一个会话的并发访问问题；不同 session 使用不同锁，因此可以并发执行。

### 4.5 AgentRunner：在单轮引擎入口注入历史

阅读 [`core/runner.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/refs/heads/stage/s4/src/kama_claude/core/runner.py)。重点看 `run_and_capture()` 和 `_build_registry()`。

S3 的 Runner 不依赖 Session。S4 保留这一兼容路径，同时让 SessionManager 把 session 和 store 一起传入。新的 Runner 仍然只负责单轮执行，而非整个聊天生命周期。

下面是教学伪代码（非原文件复制）：

```python
async def execute_turn(session, store, goal, rid):
    old_messages = store.read_messages(session.id)
    old_count = len(old_messages)
    ctx = make_context(history=old_messages,
                       notes=store.read_notes(session.id), goal=goal)
    # 组装本轮工具、模型 provider、事件订阅等
    await run_agent_loop(ctx)
    # 仅追加这次 Loop 产生的后缀
    store.append_messages(session.id, ctx.messages[old_count:], run_id=rid)
```

为什么必须记住 `prefill_len`？假设第 2 轮开始时已有 7 条消息，本轮产生 4 条；如果把全部 11 条重新写入，就会让原有 7 条重复。通过切片仅追加新后缀，保持 Thread 正常增长。第 2 轮用户消息已经由 Manager 追加，不需要 Runner 再写一遍。

真实 Runner 还负责 run 目录、TaskManager、EventWriter、Trace 装饰器、异常收尾与 RunOutcome。正常完成会先发布 `run.finished`，随后保存消息增量，最后返回给 Manager；所以收到 `run.finished` 不代表下一轮历史一定已经完整落盘。

没有 session/store 的直接调用仍使用 `runs/` 和当前 goal，不会启用 note_save。这也是单轮运行内核可以独立测试的原因。

### 4.6 ExecutionContext：单次执行的工作状态

阅读 [`core/context.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/refs/heads/stage/s4/src/kama_claude/core/context.py)。

两个 S4 新字段：`prefill_messages`（重放得到的历史）和 `session_notes`（读取的笔记文本）。初始化优先使用预填充列表，否则按原方式以当前 goal 创建 user 消息。这里每条消息 dict 仅做浅拷贝，并非任意嵌套对象的深拷贝。

模型请求可以抽象为：

```text
LLM request = {
    system: 基础 Agent 指令 + 非空 Session Notes,
    messages: 历史 + 本轮 user + 本轮已产生的工具交互,
    tools: 本轮工具 schema,
    model: 配置选中的模型
}
```

`system_prompt(base)` 只有 notes 非空白时才把 notes 和提醒保存长期事实的语句加到 base 后面。不是每次都添加 notes 区块；第一次空 notes 的时候，模型可通过工具描述知道 note_save 的用途。

`add_assistant_message()` 与 `add_tool_result()` 维持模型协议的消息结构。注意 `result` 只保留 Run 最后文本结果，`messages` 才是完整交互状态。

### 4.7 NoteSaveTool：主动记忆而非自动总结

阅读 [`core/tools/builtin/note_save.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/refs/heads/stage/s4/src/kama_claude/core/tools/builtin/note_save.py)。

它和 read_file 一样是普通模型工具，接受 content 字段。Runner 注册工具时绑定当前 SessionStore、session_id 和 run_id。因此模型无需知道实际目录位置，就能把事实写入正确的会话。

建议记住这条时间线：

```text
第 N 轮开始：读取 notes.md → 放入 context.session_notes
第 N 轮中间：LLM 决定调用 note_save → 追加写磁盘 → 返回 saved
第 N+1 轮开始：重新读取 notes.md → system prompt 包含新笔记
```

同一轮内 `note_save` 不会重新加载 `context.session_notes`，所以后续 Step 的 notes system 区域仍是本轮开始时的快照；模型仍可从本轮工具请求和结果中知道自己刚保存了什么。

| 对比   | Thread     | Notes           |
| ---- | ---------- | --------------- |
| 产生方式 | 应用程序记录消息   | 模型主动调用工具        |
| 内容   | 过程型、完整上下文  | 精简的事实和决定（取决于模型） |
| 输入位置 | messages   | system prompt   |
| 范围   | 当前 session | 当前 session      |
| 局限   | 随轮次增长      | 无自动去重、合并、淘汰     |

S4 没有向量数据库、嵌入检索、RAG 或跨 session 的用户画像；也没有强制每轮总结。Notes 是显式的文本记忆，不等同于模型参数更新。全局/项目 context 文件、自动 compact 等后续机制不要混入本阶段。

### 4.8 四个 session RPC 命令与五类事件

源码：[`commands.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/refs/heads/stage/s4/src/kama_claude/core/bus/commands.py)、[`events.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/refs/heads/stage/s4/src/kama_claude/core/bus/events.py)、[WIRE_PROTOCOL.md](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/refs/heads/stage/s4/WIRE_PROTOCOL.md)。

| RPC method | 输入 params | 返回 result |
|---|---|---|
| session.create | mode（默认 chat）、title（可空） | session_id、status |
| session.send_message | session_id、content | run_id |
| session.get_history | session_id | messages |
| session.close | session_id | status |

| Event type | 语义 |
|---|---|
| session.created | 会话已经创建 |
| session.message_received | 用户消息已接收并保存 |
| session.resumed | 从等待输入进入下一轮交互（事件语义） |
| session.waiting_for_input | chat 的 Runner 已返回，可继续输入；带 last_run_id |
| session.closed | 关闭逻辑会话 |

事件是 daemon 主动告知客户端的事实，命令则是客户端请求 daemon 执行动作。事件没有等待某个 RPC ID 的要求。

最容易忽略：`agent.run` 的 handler 创建后台任务并较早返回 run_id；`session.send_message` 的 handler 会 await 本轮 Runner 执行完毕再返回 run_id。两条路径的等待语义不同，不能一概理解为 fire-and-forget。

## 5. 从启动到一轮执行：完整调用链

### 5.1 启动阶段：谁创建谁？

从 `pyproject.toml` 的 scripts 找入口：

| 命令 | Python 入口 |
|---|---|
| `kama` | `kama_claude.cli.main:main` |
| `kama-core` | `kama_claude.core.app:run` |
| `kama-tui` | `kama_claude.tui.__main__:main` |

`kama-core` → `asyncio.run(CoreApp().run())`。CoreApp 是 composition root（依赖装配入口），读取配置，启动 trace，创建 IPC broadcaster 并订阅总线，创建 SessionStore 和 SessionManager，提供 Runner 工厂，向 SocketServer 注册 RPC handlers，然后开始监听并等待关闭信号。

默认配置：`127.0.0.1:7437`、`max_steps=20`、trace 启用、默认模型 `claude-sonnet-4-6`。配置优先级是内建默认值 < TOML < `.env` < 进程环境变量。`llm.router` 的注释虽然预留其他策略，但实际 S4 Runner 使用配置的固定模型，Provider 发布 static 模型选择事件，不能据此认定动态路由已经实现。

入口源码：[pyproject](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/refs/heads/stage/s4/pyproject.toml)、[config](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/refs/heads/stage/s4/src/kama_claude/core/config.py)、[CoreApp](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/refs/heads/stage/s4/src/kama_claude/core/app.py)。

### 5.2 一次 chat 调用的时序图

```mermaid
sequenceDiagram
    participant C as CLI/TUI
    participant A as CoreApp
    participant M as SessionManager
    participant S as SessionStore
    participant R as AgentRunner
    participant L as AgentLoop / LLM
    participant B as EventBus / IPC
    C->>A: event.subscribe
    C->>A: session.create
    A->>M: create(chat)
    M->>S: write_meta
    M-->>B: session.created
    A-->>C: session_id
    C->>A: session.send_message(sid, content)
    A->>M: send_message
    Note over M: 检查并获取 session lock
    M->>S: append user / write_meta
    M->>R: run_and_capture
    R->>S: read_messages / read_notes
    R-->>B: run.started
    loop 直到 end_turn 或失败
        R->>L: 执行 Step
        L-->>B: step / token / tool / usage events
        B-->>C: 实时推送
        Note over L: 工具结果回填 messages
    end
    R-->>B: run.finished
    R->>S: append 新消息
    R-->>M: RunOutcome
    M-->>B: session.waiting_for_input
    B-->>C: 可以继续输入
    M->>S: write_meta
    A-->>C: run_id
    Note over C,M: 下一轮继续使用同一个 session_id
```

图中 Step 循环实际由 `AgentLoop.run()` 内部控制，不是 Runner 逐 Step 驱动。第二轮相较第一轮多了历史预填充，可能增加 notes，并在接收用户消息前发布 resumed 事件。

### 5.3 CLI 的两种使用方式

[`cli/main.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/refs/heads/stage/s4/src/kama_claude/cli/main.py) 通过 argparse 分发命令。

- `kama run --goal ...`：订阅执行事件，发送 `agent.run`，等待 `run.finished`。服务端为它创建 one_shot session，完成后关闭，兼容 S2/S3 客户端。
- `kama chat`：[`cli/commands/chat.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/refs/heads/stage/s4/src/kama_claude/cli/commands/chat.py) 创建一个 chat session，循环读取输入，对每条非空输入发送 session.send_message。结束交互时发送 close。使用线程池读取 stdin，避免同步 `input()` 阻塞 socket 事件循环。

### 5.4 TUI 的会话化改造

阅读 [`tui/app.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/refs/heads/stage/s4/src/kama_claude/tui/app.py)，抓住 `_socket_loop`、`on_chat_text_area_submitted`、`_handle_event`。

TUI 连接后订阅事件并创建 chat session；保存 `_session_id`；提交消息时设置 `_busy`、禁用输入框、发送 RPC；收到 `session.waiting_for_input` 时恢复输入。`run.finished` 用于展示本轮成功或失败，并不是控制下一轮输入的主要信号。`session.closed` 则禁用输入。

显示层把 token 连续追加到 LLMStreamBlock，结束时转 Markdown；工具调用以 tool_use_id 关联开始和结束事件，折叠显示参数及输出，成功的 note_save 有 remembered 摘要。TUI 不直接执行工具，也不需要读取 Thread 来获得实时 token。

断线重连时，代码重新执行 session.create，因此不能把 UI 的断线重连等同于历史会话恢复。可选 run 回放同样不是恢复 chat session。

## 6. 前三阶段机制如何继续工作

### 6.1 IPC：一次请求如何与许多事件共用 TCP 连接？

阅读 [`socket_client.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/refs/heads/stage/s4/src/kama_claude/core/transport/socket_client.py)、[`socket_server.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/refs/heads/stage/s4/src/kama_claude/core/transport/socket_server.py)。

TCP 是字节流，不天然具有应用消息边界；NDJSON 用换行划分消息。JSON-RPC 则定义 method、params、id、result/error 的应用协议。两者分别解决 framing 和 RPC 语义的问题。

下面是简化的线上消息示例（每条独占一行）：

```json
{"jsonrpc":"2.0","id":"req-demo","method":"session.send_message","params":{"session_id":"sess-demo","content":"继续"}}
{"kind":"event","event":{"type":"llm.token","run_id":"run-demo","token":"好的","ts":"2026-01-01T00:00:00Z"}}
{"jsonrpc":"2.0","id":"req-demo","result":{"run_id":"run-demo"}}
```

SocketClient 为每次请求生成 ID、创建 Future 并放入 `_pending`；独立 reader 循环将 RPC 响应交还给相应 Future，将 event 交给事件 handler。这种解耦允许 send_message 尚未返回时仍展示流式 token。

SocketServer 在每条连接上逐行接收和处理请求，按 method 调度。每条连接的 handler 是依次 await 的；不同连接可由不同协程处理。`ContextVar` 用来让 handler 获得当前连接的 writer，避免把订阅写到了另一客户端。

### 6.2 AgentLoop：ReAct 是如何落地的？

阅读 [`core/loop.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/refs/heads/stage/s4/src/kama_claude/core/loop.py)。这是前几阶段不变的核心思想：模型根据当前上下文产生文本或工具请求，应用程序执行请求并将观察结果返回，然后再让模型决定下一步。

```mermaid
flowchart TD
    A[开始 Step] --> B[调用 LLM]
    B -->|API 异常| F[失败 llm_error]
    B --> C[记录 assistant 消息]
    C --> D{stop_reason}
    D -->|end_turn| E[保存最终文本并标记成功]
    D -->|tool_use| T[依次执行工具并回填结果]
    T --> H{达到 max_steps?}
    D -->|其他| H
    H -->|是| J[失败 exceeded_max_steps]
    H -->|否| A
```

这一循环中：

- 模型提出工具调用的名称及参数，不直接在本地执行 Python 或 Shell。
- 工具执行后返回的失败结果也成为观察，下一 Step 可以尝试修复，不必立刻终止整个 Run。
- `end_turn` 优先于步数上限判断；即使在最后一个 Step 得到最终回答也可以标记 success。
- `max_steps` 约束本轮模型决策次数，不是整个 session 的总轮数限制。其他 stop_reason 不一定终止，可能继续至步数上限。
- Run 的 success 表示模型按该协议结束，不等同于外部世界的任务正确性已经被验证。例如模型可能声称测试通过，但你仍应检查测试结果。

### 6.3 LLMProvider：模型适配与流式输出

阅读 [`core/llm/provider.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/refs/heads/stage/s4/src/kama_claude/core/llm/provider.py)。Runner 支持注入 provider，生产默认用 AnthropicProvider；Provider 把内部请求适配成 Anthropic SDK 请求，将流式文本转换成 token 事件，把最终响应转换成应用自己的 LlmResponse。

API 请求中 `system` 与 `messages` 分离，工具通过 schema 描述，输出上限 max_tokens 为 4096；不是整个输入上下文窗口的上限。Provider 在 system block 和最后一个工具 schema 上设置 ephemeral cache_control，并记录输入、输出、缓存读和创建 token 量。缓存是 API 侧复用机制，不等于 Thread 或 Notes 记忆。

模型响应的 stop_reason、工具列表、文本是 AgentLoop 的输入。模型的自然语言思考/解释不需要由应用程序自行解析成 Shell 命令；真正执行依据的是结构化 tool_use。

### 6.4 ToolRegistry 与 invoke_tool：能力边界

阅读 [`registry.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/refs/heads/stage/s4/src/kama_claude/core/tools/registry.py)、[`invocation.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/refs/heads/stage/s4/src/kama_claude/core/tools/invocation.py)。Registry 保存工具名到实例的映射，并导出模型可见的描述和 schema。调用层处理查找、必填字段检查、超时及错误事件。

| 工具 | 用途 |
|---|---|
| read_file / list_dir | 读取文件、了解目录 |
| write_file / bash | 写文件、运行命令 |
| task_create / task_get / task_list / task_update | 组织、查看、更新待办 |
| note_save | 写入当前 Session 的主动笔记 |

`invoke_tool` 的基本步骤是发布 started、查找工具、检查 required、使用 asyncio.wait_for 调用（默认 120 秒）、发布 finished/failed，并返回 ToolResult。这里仅检查 schema 必填字段等基本要求，不能当作完整 JSON Schema 校验，也未接入 S5 交互式权限审批。注意不要在有真实敏感文件或生产环境的目录中随意实验 bash、write_file。

### 6.5 S3 TaskManager：自主规划不是固定工作流

阅读 [`core/task/manager.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/refs/heads/stage/s4/src/kama_claude/core/task/manager.py)。TaskManager 持有任务目录，分配整数 ID；task create 时检查所引用的依赖文件是否存在；update 可以变更状态和 blocked_by，完成任务后会从其他任务的依赖列表里删除该 ID。

示例：

```text
Task 1 阅读项目           pending
Task 2 实现函数           pending, blocked_by=[1]
Task 3 编写测试           pending, blocked_by=[2]
Task 1 → completed 后：Task 2 的 blocked_by 解除
```

任务工具共享同一个 TaskManager 实例，这正是依赖注入的另一个例子。Agent 自己决定何时创建或更新任务；当前实现不是独立的 DAG 调度器，没有强制根据 blocked_by 自动选择并执行下一项，也不应把状态字段误认为所有依赖约束都已被强制执行。

### 6.6 EventBus 与 Trace：观测路径不等于记忆路径

阅读 [`events/bus.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/refs/heads/stage/s4/src/kama_claude/core/events/bus.py)、[`events/writer.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/refs/heads/stage/s4/src/kama_claude/core/events/writer.py)、[`ipc_broadcaster.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/refs/heads/stage/s4/src/kama_claude/core/transport/ipc_broadcaster.py)、[`trace/provider.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/refs/heads/stage/s4/src/kama_claude/core/trace/provider.py)。

```text
AgentRunner / AgentLoop / Provider / 工具 / SessionManager
                         │ publish
                         ▼
                      EventBus
              ┌──────────┼───────────┐
         EventWriter   Broadcaster  Trace handler
              ↓          ↓            ↓
         events.jsonl   CLI/TUI     daemon.jsonl
```

当前 EventBus 按注册顺序逐个 await handler，并非独立消息队列，也不保证慢订阅者不影响 Agent。Broadcaster 根据 topics glob 和 scope 过滤；scope 支持 global 或 run:<run_id>。Trace 则从多个位置记录：IPC 请求/响应/推送、Core 事件、LLM 调用/返回。TracingProvider 是装饰器模式，包裹真实 provider，对 Loop 保持兼容接口。

S4 回放旧 `runs/<id>/events.jsonl` 未找到时还会到 `~/.kama/sessions/*/runs/<id>/events.jsonl` 查找。回放是重放已经发生的事件，不是重跑工具或重新请求模型。

**排查问题时选择正确的文件**：看下一轮模型知道了什么，查 thread 与 LLM api_call 的 payload；看工具执行或 token 时间线，查 events；查请求从客户端到 Core 再到模型的全过程，查 trace。

## 7. 两轮对话手工推演

下面是一组教学用假设输入和消息序列，不是实测记录。假设模型遵循用户要求调用 note_save。

### 第 1 轮：建立记忆

用户输入：`本会话的项目语言是 Python 3.12，测试使用 pytest。请调用 note_save 保存这项约定。`

Manager 创建或使用会话 `sess-demo`，先把 user 消息写入 Thread。Runner 读取时 `prefill_len=1`，notes 为空。模型第一次请求可产生如下 tool_use，然后收到工具结果，下一 Step 返回确认文本。

```jsonl
{"role":"user","content":"项目语言是 Python 3.12，测试使用 pytest，请保存"}
{"role":"assistant","content":[{"type":"tool_use","id":"tu_1","name":"note_save","input":{"content":"项目约定：Python 3.12，pytest"}}]}
{"role":"user","content":[{"type":"tool_result","tool_use_id":"tu_1","content":"saved"}]}
{"role":"assistant","content":[{"type":"text","text":"已记录项目约定。"}]}
```

为便于阅读，上面的 thread 示例省略 ts/run_id 字段。实际存储由 SessionStore 添加时间，Runner 追加的后 3 条有 run_id；Manager 先写的用户文本没有 run_id。此轮 notes.md 出现一条带时间和 run_id 的标题及约定内容。

```text
prefill_len = 1
messages 长度 = 4
追加范围 = messages[1:]，即 3 条
session.status = waiting_for_input
```

### 第 2 轮：使用记忆

用户输入：`按照刚才约定，应该用什么命令运行测试？`

Manager 仍使用 sess-demo，登记第二个 Run，追加当前 user 消息。新 Runner 读到 5 条历史（含新的问题），也读到 notes。模型 system 中出现 Session Notes，messages 中保留上轮工具交互与当前问题。

```text
第 2 轮首次 LLM 请求：
  system   = 基础指令 + 上轮保存的项目约定
  messages = 第 1 轮四条 + 第 2 轮用户输入
  tools    = 本轮重新构建的 9 个工具 schema
```

假设模型直接回答 `pytest` 或在本项目中建议 `uv run pytest`，不调用工具，则只增加一条 assistant 消息。本轮 `prefill_len=5`，新增后缀长度 1，最终 Thread 有 6 条。Session ID 相同，run_ids 有两个元素，两个 runs 子目录分别保存事件。

### 为什么这就是多轮记忆？

即使两个 Runner 与两个 Provider 都是新实例，第 2 轮仍然能接住第 1 轮，因为它重建了同一个逻辑会话的模型输入。模型并不需要记得上一条 HTTP 请求。这个例子中 Thread 与 Notes 都含同一事实，所以单凭模型答对不能证明 Notes 生效；要检查第二轮 system payload，或者在独立的单元测试中分别验证两种注入路径。

## 8. 本地验证与 Debug

### 8.1 环境与启动

依据 [S4 README](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/refs/heads/stage/s4/README.md) 与 [RUNBOOK](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/refs/heads/stage/s4/RUNBOOK.md)。如果已有仓库且有未提交修改，先妥善保存修改或使用独立 worktree。以下命令适用于 macOS/Linux 或相应的 Linux 环境。

```bash
# 新克隆一份；已有仓库可跳过 clone
 git clone -b stage/s4 https://github.com/youngyangyang04/KamaClaude.git
cd KamaClaude
uv sync
cp -n .env.example .env
# 编辑 .env：设置 ANTHROPIC_API_KEY 和可用模型等
# 不要提交密钥；使用独立的实验目录和低权限账户更安全
uv run kama-core
```

另开终端进入项目目录：

```bash
uv run kama ping
uv run kama --help
uv run kama run --goal '仅用文字回答：2 加 2 等于多少？'
uv run kama chat
# 或退出 CLI 后启动 TUI
uv run kama-tui
```

单次调用也消耗模型 API 额度；没有有效 API Key 时先跑不依赖模型的单测。建议实验期间仅运行一个客户端，避免当前 global 事件订阅导致不同 run 的事件混杂。

### 8.2 验证 S4 的四种实验

| 实验 | 操作 | 预期观察（非实测） |
|---|---|---|
| A. 跨轮记忆 | chat 中先提供项目代号，再问刚才的代号 | 同一 session，多个 run；thread 新增消息 |
| B. 主动记忆 | 明确让模型调用 note_save，再继续追问 | notes.md 写入；后一轮 system 包含笔记 |
| C. 会话隔离 | 关闭 chat 后另开 chat，问旧代号 | 新 session_id，不自动加载旧 Thread/Notes |
| D. 单轮兼容 | 执行 kama run，再查 meta.json | one_shot session 正常结束后 closed |

模型可能不遵循工具调用请求，因此实验 B 应先确认 note_save 事件、notes 文件和第二轮请求，不要只凭回答推断成功。

```bash
ls -lt ~/.kama/sessions
# 用刚才 CLI 显示的 session ID 替换此变量
SID='sess-替换为真实ID'
S="$HOME/.kama/sessions/$SID"
cat "$S/meta.json"
cat "$S/thread.jsonl"
[ ! -f "$S/notes.md" ] || cat "$S/notes.md"
ls -la "$S/runs"
# 替换实际 run_id
RID='替换为真实run_id'
cat "$S/runs/$RID/events.jsonl"
uv run kama trace "$RID" --layer llm --raw
uv run kama trace "$RID" --layer event
uv run kama trace --follow
```

这些文件可能记录模型完整输入、工具参数及输出，不应直接发布到公开仓库。

### 8.3 在本地拿到完整分支 diff（非常推荐）

```bash
git fetch origin
# 确认本地可见的阶段引用
git branch -a | grep stage/
git rev-parse HEAD
git diff --stat origin/stage/s3 origin/stage/s4
git diff --name-status origin/stage/s3 origin/stage/s4
git diff origin/stage/s3 origin/stage/s4 -- src/kama_claude/core/runner.py
git diff origin/stage/s3 origin/stage/s4 -- src/kama_claude/core/context.py
git diff origin/stage/s3 origin/stage/s4 -- src/kama_claude/core/session
git diff origin/stage/s3 origin/stage/s4 -- src/kama_claude/core/bus src/kama_claude/tui src/kama_claude/cli
```

若 clone 使用了单分支 refspec，没有 origin/stage/s3，则执行：

```bash
git fetch origin refs/heads/stage/s3:refs/remotes/origin/stage/s3
git fetch origin refs/heads/stage/s4:refs/remotes/origin/stage/s4
```

用 `git diff A B` 比较两阶段最终内容，而不是只看提交列表。这些命令能补足本文无法枚举所有文件变更的限制。

### 8.4 断点顺序与观察变量

推荐 VS Code 或 PyCharm 调试 daemon，而不是只调 CLI。CLI 只负责发送请求；真正的记忆读取、模型调用和工具执行都在另一个进程里。以 `kama_claude.core.app` 的 `run()` 为函数入口，或在 IDE 中使用以下小型启动脚本（放在项目根目录，不需要提交）：

```python
from kama_claude.core.app import run

if __name__ == '__main__':
    run()
```

选择 `uv sync` 创建的 Python 3.12 虚拟环境，工作目录设为仓库根目录，然后在下列函数下断点：

| 顺序 | 函数 | 观察变量 |
|---|---|---|
| 1 | CoreApp._session_create_handler | params, session.id |
| 2 | CoreApp._session_send_handler | cmd.session_id, cmd.content |
| 3 | SessionManager.send_message | lock, session.status, session.run_ids |
| 4 | SessionStore.append_message/read_messages | role, content, messages, pending |
| 5 | AgentRunner.run_and_capture | run_path, history, notes, prefill_len |
| 6 | ExecutionContext.__post_init__/system_prompt | messages, session_notes |
| 7 | AgentLoop.run | step, stop_reason, tool_calls, status |
| 8 | invoke_tool / NoteSaveTool.invoke | tool name, id, params, ToolResult |
| 9 | Runner 消息增量写入 | context.messages[prefill_len:] |
| 10 | Manager 末尾状态更新 | session.status, run_id |

第 2 次输入时，最关键的观察点是 5 和 6：你能直接看到历史进入新 Runner，而不是只相信 UI 上看起来像连续聊天。

### 8.5 单元测试思路（建议补写）

```bash
uv run pytest --collect-only -q
uv run pytest tests/unit/ -v
uv run pytest tests/ -m 'not integration' -v
uv run ruff check src tests scripts
uv run mypy src
```

未获取完整测试目录，所以这里不编造项目已有的测试函数名。建议用 pytest 的 tmp_path 隔离 SessionStore，用假的 LLMProvider 返回预设 LlmResponse，不连接真实 API。覆盖以下断言：

| 用例 | 核心断言 |
|---|---|
| 两轮 chat | 第二轮 provider 收到首轮 user/assistant 和本轮 user；run_id 不同 |
| 增量追加 | 第 2 轮后历史无重复 |
| note_save | 文件出现对应 content；下轮 system 包含它 |
| one_shot | 完成后状态 closed，继续发送错误码 -32011 |
| 同 session 并发 | 用 Event 让第一轮挂起，第二次发送得到 -32012 |
| orphan tool_use | 历史尾部工具调用未配对时返回平衡前缀 |
| 坏行 | 非 JSON 行跳过，正常消息仍能读取 |
| 最大步数 | 永远返回 tool_use 的替身触发 exceeded_max_steps |
| 工具失败 | tool_result 带 is_error，模型仍可继续判断 |

## 9. 边界、潜在问题与改进

下列项目是基于当前源码的静态分析，不表示作者已经确认的 bug，也不是 S4 实测结论。

| 观察                                        | 影响                                                           | 可考虑的改进                                       |
| ----------------------------------------- | ------------------------------------------------------------ | -------------------------------------------- |
| Manager 只在 `_sessions` 内存 dict 查找 ID      | daemon 重启后，磁盘上的旧 session 无法通过现有 RPC 自动恢复                     | 启动加载 meta，或提供 session.resume/list，定义恢复状态     |
| resumed 只发事件，不重新赋值 active                 | meta status 可能不能准确表示后续轮是否执行中                                 | 统一状态机，明确 running 与 waiting 语义                |
| Thread 修复只裁剪读出的尾部                         | 未配对 tool_use 后追加的新 user 也可能被裁掉，旧坏尾仍在磁盘                       | 在追加新输入前修复/隔离坏尾，并验证工具配对顺序                     |
| chat/TUI 使用 global 订阅，未做充分 session/run 过滤 | 多客户端可能看到其他 run 的事件，甚至错误解锁输入；单轮 CLI 也可能被其他 run.finished 唤醒    | 增加 session scope，携带 session_id 或严格 run_id 过滤 |
| EventWriter 订阅共享总线，无 run_id 过滤；退出仅关文件     | 不同 session 同时执行时日志可能混入别的 run 事件，已关闭 writer 的 handler 仍留在订阅列表 | 增加 unsubscribe 和事件过滤，明确订阅生命周期                |
| 读取完整 Thread 和 Notes                       | token、成本、延迟随轮次增长；可能触及模型上下文上限                                 | S6 的上下文预算、压缩与裁剪                              |
| note_save 直接追加，system 注入笔记                | 重复/过期/不可靠笔记或 prompt injection 风险                             | 结构化记忆、来源标注、更新删除、可信边界                         |
| 文件写入不是跨文件事务；无完整恢复协议                       | 崩溃可能留下 meta/thread/events 不一致或部分行                            | 原子写、事务型存储、恢复日志                               |
| close 在忙时拒绝，cancel 并非普通 session RPC       | 无独立会话取消和统一异常恢复流程                                             | 定义 run.cancel 与 finally 收尾                   |
| 工具权限尚未完成                                  | bash/write_file 能实际影响本地工作目录                                  | S5 权限、隔离、校验与审计                               |

尤其注意 orphan 裁剪的一个推演：若磁盘最后是未完成的工具调用 A，Manager 随后追加新的 user 问题，再由 Runner 读取，裁剪可能把新问题一起去掉。因为 Runner 优先使用非空 prefill，并不会强制将 goal 追加一次，所以可能失去当前目标。这是很适合作为回归测试的边界案例。

另一个适合深入研究的点：`session.send_message` 等待整轮，但 `agent.run` 使用显式后台任务集合。对关闭 daemon、连接断开、取消传播等情况，不能假定两条路径具有完全相同的生命周期管理。

## 10. 自测与面试复盘

| 问题 | 应能独立解释的答案 |
|---|---|
| S4 相对 S3 最大的架构变化？ | 在单轮执行引擎之外建立会话编排和持久化上下文，而非重写 AgentLoop。 |
| 多轮记忆存在哪？ | Thread 保存模型消息，Notes 保存模型主动提取的会话事实，两者在新 Run 中重新注入。 |
| 为什么 SessionManager 和 AgentRunner 分开？ | 前者管跨轮生命周期及锁，后者管一次执行的依赖和收尾，职责不同。 |
| 为什么先保存用户输入再运行？ | Runner 直接读会话完整消息，新输入必须已存在；同时可以保留接收记录。 |
| prefill_len 的作用？ | 只保存本轮生成的后缀，避免重新追加已有历史。 |
| 为什么工具结果 role 是 user？ | Anthropic 的结构化工具交互协议要求如此，tool_use_id 关联相应请求。 |
| note_save 和普通工具有什么不同？ | 执行机制相同，但注入会话依赖并写持久记忆；下轮才重新读取到 system。 |
| run.finished 和 session.waiting_for_input 的区别？ | 前者结束一次执行，后者是 chat 生命周期事件，表示可继续；中间还有消息持久化。 |
| 如何保证同一会话不会并发写乱？ | 每个 session 独立 asyncio.Lock，busy 直接报错；不是跨进程事务。 |
| 为什么事件不直接当模型历史？ | 事件是观测格式，模型历史要求合法角色和完整工具消息配对。 |
| 能恢复 daemon 重启前的 chat 吗？ | 当前没有加载旧会话索引/恢复 RPC，磁盘记录存在不代表支持恢复。 |
| S4 做了上下文压缩吗？ | 没有；孤立工具调用裁剪是协议修复，不是 token 预算治理。 |

### 一分钟复述整个项目（学习参考）

KamaClaude 把 Agent 核心和交互客户端拆开，由 daemon 统一提供 JSON-RPC 接口。单次任务由 Runner 组装模型、工具、执行上下文、任务管理器和事件记录器，AgentLoop 循环调用模型，按工具请求执行并把结果写回消息历史。EventBus 将运行过程同时传给磁盘记录器、IPC 客户端和 Trace 层。S3 让模型能够维护结构化待办，TUI 展示执行过程；S4 增加 SessionManager 和 SessionStore，将多个独立 Run 关联到一个会话，用 Thread 重建完整模型上下文，并把 note_save 保存的事实注入 system prompt。每个会话用独立异步锁控制同一时间的执行。后续阶段再完善权限、上下文治理和外部能力扩展。

真正掌握的标准：合上笔记，从用户第二次输入开始，写出直到模型请求、工具执行、历史增量保存和 TUI 恢复输入的调用链，并能解释每个 ID、状态、文件分别属于哪一层。

## 11. 源码阅读索引

以下链接固定在 `stage/s4` 分支名而非 main；行号会随分支更新而变化。建议按此顺序阅读，而不是按目录字母顺序。

| 顺序 | 源码链接 | 首要问题 |
|---|---|---|
| 1 | [pyproject.toml](https://github.com/youngyangyang04/KamaClaude/blob/stage/s4/pyproject.toml) | 命令入口在哪里？ |
| 2 | [core/app.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s4/src/kama_claude/core/app.py) | daemon 装配哪些对象、注册哪些命令？ |
| 3 | [session/model.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s4/src/kama_claude/core/session/model.py) | 会话是什么？ |
| 4 | [session/manager.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s4/src/kama_claude/core/session/manager.py) | 如何触发新 Run？ |
| 5 | [session/store.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s4/src/kama_claude/core/session/store.py) | 如何存、读、修复历史？ |
| 6 | [core/runner.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s4/src/kama_claude/core/runner.py) | 本轮如何装配、写回？ |
| 7 | [core/context.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s4/src/kama_claude/core/context.py) | 模型的上下文如何形成？ |
| 8 | [core/loop.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s4/src/kama_claude/core/loop.py) | 如何循环与退出？ |
| 9 | [llm/provider.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s4/src/kama_claude/core/llm/provider.py) | 如何转换真实模型 API？ |
| 10 | [tools/registry.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s4/src/kama_claude/core/tools/registry.py) / [invocation.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s4/src/kama_claude/core/tools/invocation.py) | 工具如何注册并执行？ |
| 11 | [tools/builtin/note_save.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s4/src/kama_claude/core/tools/builtin/note_save.py) | 主动记忆如何实现？ |
| 12 | [task/manager.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s4/src/kama_claude/core/task/manager.py) | 计划状态和依赖如何管理？ |
| 13 | [bus/commands.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s4/src/kama_claude/core/bus/commands.py) / [events.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s4/src/kama_claude/core/bus/events.py) | 有哪些 RPC、事件？ |
| 14 | [transport/socket_client.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s4/src/kama_claude/core/transport/socket_client.py) / [socket_server.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s4/src/kama_claude/core/transport/socket_server.py) | 如何收发、分发？ |
| 15 | [events/bus.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s4/src/kama_claude/core/events/bus.py) / [transport/ipc_broadcaster.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s4/src/kama_claude/core/transport/ipc_broadcaster.py) / [events/writer.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s4/src/kama_claude/core/events/writer.py) | 如何同时展示与落盘？ |
| 16 | [trace/provider.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s4/src/kama_claude/core/trace/provider.py) | 如何记录模型 I/O？ |
| 17 | [cli/commands/chat.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s4/src/kama_claude/cli/commands/chat.py) / [cli/commands/run.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s4/src/kama_claude/cli/commands/run.py) | 两种交互语义有何不同？ |
| 18 | [tui/app.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s4/src/kama_claude/tui/app.py) | UI 怎样实现多轮、如何订阅事件？ |

---

**最终记忆口诀：Session 管多轮，Runner 管单轮，Loop 管多步，Context 管模型输入，Store 管落盘，Tool 管行动，Bus 管过程，IPC 管通信，Trace 管追踪。**
