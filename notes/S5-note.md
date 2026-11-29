

在 KamaClaude S5 中，我遇到的一个典型异步死锁问题是 Textual 消息泵的阻塞。

虽然 Python 的 await 不会阻塞整个 asyncio 事件循环，但 Textual 的单个消息泵是顺序处理消息的，必须等待当前 handler 返回才能继续处理下一条消息。

原来的 TUI 在用户提交消息的 handler 中直接 await 整个 Agent Run。加入人工审批后，Agent 需要等待用户的审批 Future，而用户的审批消息又需要由当前被占用的 App 消息泵处理，于是形成循环等待。

解决方案是使用 Textual 的 run_worker，将长时间运行的 Agent RPC 放到独立异步任务中，让 UI 消息泵能够继续处理键盘、焦点和审批事件。

同时，服务端也从串行处理 RPC 改为使用 asyncio.create_task 并发处理请求，避免 session.send_message 阻塞后续的 permission.respond。

最终实现了 Agent 执行流程与用户控制流程的分离

---

## 1. 从 S1 到 S5：系统如何逐步长出来

### 1.1 每个阶段在解决什么问题

| 阶段 | 工程问题 | 形成的能力 | 对 S5 的意义 |
|---|---|---|---|
| S0 | 客户端怎么访问核心进程？ | daemon、TCP、NDJSON、JSON-RPC、类型化协议 | 权限响应可以作为一种新的 RPC 命令 |
| S1 | Agent 如何真正执行目标？ | LLM → tool use → tool result → LLM 循环，事件记录 | 工具安全必须插在调用与执行之间 |
| S2 | 如何在前端看到核心的运行过程？ | Runner 进入 daemon，IPC 订阅事件 | 审批请求能够主动推给客户端 |
| S3（含 Trace 专题） | 如何规划多步任务、展示并排查过程？ | task 工具、TUI、跨层 trace | 用户能看到待审批工具及执行结果 |
| S4 | 如何让下一轮理解上一轮？ | Session、thread、notes、每轮独立 run | 权限可以按 session 记忆，工具结果可进入下一轮历史 |
| S5 | 如何避免模型直接产生不受控制的副作用？ | 参数模型、策略评估、审批、缓存、持久化、重试及并发 RPC | 从可执行 Agent 走向可控制的 Agent |

**核心区别：LLM 负责提出行动，Agent runtime 负责决定行动能否真正执行。** 模型输出不是可信指令。即使模型发出了结构正确的 tool use，也必须经过本地程序的安全检查。

### 1.2 S4 → S5 的源码级对照

| 对比点     | S4                             | S5                                      |
| ------- | ------------------------------ | --------------------------------------- |
| 工具参数    | `input_schema.required` 检查缺少字段 | `params_model.model_validate()` 校验字段及约束 |
| 工具执行    | 找到工具、检查必填项后直接调用                | 校验后进入 `PermissionManager`，允许后才执行        |
| 工具超时    | 已有 `wait_for`，默认 120 秒         | 保留执行超时，额外增加独立的审批超时                      |
| 错误处理    | 已返回 `ToolResult` 并发布失败事件       | 新增限流、权限拒绝分类，失败事件记录尝试次数                  |
| 自动重试    | 无统一重试循环                        | runtime_error / rate_limited 可重试两次      |
| RPC 服务端 | 同连接逐条 `await _handle_line`     | 每条请求独立 `create_task`，支持审批回调并发进入         |
| 权限状态    | 无此统一审批机制                       | pending Future、session 缓存、持久化 always 策略 |

注意：不要把 S4 已经拥有的工具超时、错误反馈和基本参数检查说成 S5 首次实现的能力。S5 是强化现有工具调度边界。

## 2. S5 全局架构和源码导航

### 2.1 进程与模块关系

```mermaid
flowchart TD
    U[用户] --> UI[CLI / Textual TUI]
    UI <-->|TCP + NDJSON + JSON-RPC| S[SocketServer]
    S --> A[CoreApp handlers]
    A --> SM[SessionManager]
    SM --> R[AgentRunner]
    SM <--> ST[SessionStore]
    R --> C[ExecutionContext]
    R --> L[AgentLoop]
    L <-->|messages / LlmResponse| P[LLMProvider]
    L --> I[invoke_tool]
    I --> TR[ToolRegistry]
    I --> V[Pydantic params_model]
    I --> PM[PermissionManager]
    PM <--> PF[policy.toml]
    PM -->|许可| T[BaseTool.invoke]
    I -->|ToolResult| L
    L --> C
    A -->|permission.respond| PM
    L --> B[EventBus]
    P --> B
    I --> B
    B --> BC[IpcEventBroadcaster]
    BC --> UI
    B --> EW[EventWriter]
    B --> TW[TraceWriter]
```


```text
用户 → TUI/CLI → SocketServer → CoreApp → SessionManager
     → AgentRunner → AgentLoop → LLMProvider
                        ↓          ↑
                   invoke_tool     │ tool_result 反馈到 messages
                        ↓          │
              registry → 校验 → 权限 → 工具执行 → ToolResult
                                 ↑
                  permission.respond / Future 恢复

事件从运行模块进入 EventBus，随后分发给 TUI、文件、trace。
```

### 2.2 建议建立的源码地图

以下路径相对于 `src/kama_claude/`，只列本笔记重点阅读的模块，不是完整文件树。

| 文件/目录 | 核心职责 | 阅读优先级 |
|---|---|---|
| `core/app.py` | daemon 组装、RPC 路由、共享权限管理器 | 高 |
| `core/runner.py` | 每轮运行依赖、工具注册、历史与事件文件 | 高 |
| `core/loop.py` | 多步模型调用与工具反馈 | 最高 |
| `core/context.py` | messages、step、status、notes | 高 |
| `core/tools/invocation.py` | 安全管道、超时、重试、错误事件 | 最高 |
| `core/permissions/manager.py` | 权限策略、审批 Future、缓存 | 最高 |
| `core/permissions/policy.py` | 默认规则、静态策略、参数摘要 | 最高 |
| `core/permissions/storage.py` | always 决策文件读写 | 高 |
| `core/tools/base.py` / `registry.py` | 工具接口、工具描述注册与检索 | 高 |
| `core/tools/builtin/` | 文件、shell、task、note 工具 | 高 |
| `core/bus/commands.py` / `events.py` | IPC 命令和运行事件类型 | 高 |
| `core/transport/socket_server.py` | 连接、JSON-RPC 处理、并发调度 | 最高 |
| `core/transport/socket_client.py` | 请求 ID、pending Future、事件分发 | 高 |
| `core/transport/ipc_broadcaster.py` | topic/scope 过滤与推送 | 高 |
| `tui/app.py` | 输入、事件渲染、权限选择、worker | 最高 |
| `core/session/manager.py` / `store.py` | 会话状态、消息历史、持久化 | 高 |
| `core/task/manager.py` | run 内任务列表及依赖 | 中 |
| `core/llm/provider.py` | Anthropic 流式调用和工具块解析 | 高 |
| `core/events/bus.py` / `writer.py` | 发布订阅与 JSONL 写入 | 高 |
| `core/config.py` | 默认配置及覆盖机制 | 中 |

### 2.3 三组 ID 不要混淆

| ID | 作用域 | 用途 |
|---|---|---|
| session_id | 多轮会话 | thread、notes、session 权限缓存 |
| run_id | 一次用户目标/运行 | 事件文件、任务目录、运行状态 |
| tool_use_id | 单次模型工具调用 | tool use/result 配对、人工审批 Future、工具卡片 |
| JSON-RPC id | 一次 IPC 请求 | 匹配请求与响应，与 tool_use_id 不同 |

一个 session 可有多个 run；一个 run 有多个 step；一个 step 是一次 LLM 往返，可能包含多个 tool call。工具内部重试不会增加 AgentLoop 的 step 计数。

## 3. 从启动到一轮任务完成

### 3.1 CoreApp：依赖注入的起点

`pyproject.toml` 声明 `kama-core → core.app:run`，入口通过 `asyncio.run()` 启动 `CoreApp.run()`。

启动过程按职责拆开：加载配置、建立日志和可选 trace，创建 daemon 级 `PermissionManager`（策略文件 `~/.kama/policy.toml`），将 IPC broadcaster 接入 EventBus；创建 `SessionStore` / `SessionManager`，为 runner 工厂注入同一个总线、trace、权限管理器；注册 RPC handler，启动 TCP 监听并等待退出信号。

**为什么权限管理器放在 daemon 级？** 如果每个 run 都创建独立 manager，就很难让正在等待审批的工具与随后进入的 RPC 共用同一份 pending 状态，也无法自然复用会话授权缓存。

RPC 路由表（按用途整理）：

| RPC method             | 处理逻辑                                  |
| ---------------------- | ------------------------------------- |
| `core.ping`            | 连通性验证                                 |
| `agent.run`            | 建立 one_shot session，后台创建任务，立即回 run_id |
| `event.subscribe`      | 订阅事件，可先回放指定 run                       |
| `session.create`       | 建立 chat 或 one_shot session            |
| `session.send_message` | 等待这次 session run 完成后返回 run_id         |
| `session.get_history`  | 读取会话历史                                |
| `session.close`        | 关闭会话                                  |
| `permission.respond`   | 将用户选择交给 PermissionManager，完成对应 Future |

这里的后台任务是 daemon 内的 asyncio task，不是新建一个操作系统线程或进程。

### 3.2 SessionManager：多轮状态

TUI 建立 socket 后先启动客户端读循环，订阅 `session.*`、`run.*`、`step.*`、`tool.*`、`permission.*` 等事件，再创建 chat session。发送输入时，TUI 用 worker 等待 RPC，不占住界面消息处理。

`SessionManager.send_message()` 检查该 session 的 `asyncio.Lock`。已经忙碌就返回 `SESSION_BUSY`，已关闭就返回 `SESSION_CLOSED`；否则写入用户消息、登记 run_id、创建 runner 并执行。chat run 结束进入 `waiting_for_input`；one_shot run 结束自动关闭。

锁保护的是同一个 session 的运行顺序，不是工具审批锁，也不是全局锁。不同 session 不必互相等待。

### 3.3 AgentRunner：每轮组装

`run_and_capture()` 从 store 取历史和 notes，建立运行目录与 TaskManager；创建 `ExecutionContext`；打开 `events.jsonl` 并发布 run 开始事件。随后注册工具，构造 provider（可选 TracingProvider 包装），将 PermissionManager 和 session_id 传给 AgentLoop。循环结束后发布 run 结束事件，把新增 messages 写回 thread。

这里 `prefill_len` 的作用是记住本轮开始时已经持久化的消息条数；写回只取 `context.messages[prefill_len:]`，避免反复追加整个历史。

内置工具在 `AgentRunner._build_registry()` 注册：文件读写、目录列表、bash、task create/update/list/get；有完整 session/store/run_id 时才加入 note_save。task 工具共享本轮 TaskManager。

### 3.4 AgentLoop：最重要的循环

教学伪代码（压缩并重命名了局部变量）：

```python
while not ctx.is_done():
    ctx.step += 1
    await emit_step_start()
    response = await provider.chat(ctx.messages, registry.tool_schemas(), ...)
    ctx.add_assistant_message(to_content_blocks(response))
    if response.stop_reason == "tool_use":
        for call in response.tool_calls:
            result = await invoke_tool(registry, call, bus, ctx.run_id,
                                       permission_manager=pm, session_id=sid)
            ctx.add_tool_result(call.id, result.content, result.is_error)
    if response.stop_reason == "end_turn":
        ctx.result = response.text or ""
        ctx.mark_success()
    elif ctx.step >= ctx.max_steps:
        ctx.mark_failed("exceeded_max_steps")
    await emit_step_finish()
```

代码实际还处理 LLM 异常和取消。默认 max_steps 为 20；同一步同时达到上限并收到 `end_turn`，成功结束优先。模型 API 出错终止该 run，而普通工具错误进入消息历史，让模型有机会调整方案。多工具调用在这里逐个 await，并不是并行工具执行。

`ExecutionContext.add_tool_result()` 使用 Anthropic 风格：结果作为 user 角色的 tool_result block，同一步多个结果聚合为一个 user 消息；通过 ID 和 assistant 的 tool_use 对应。

## 4. S5 核心：工具执行管道

### 4.1 invoke_tool 为什么是最佳切入点

如果每种工具自行决定是否审批，会出现重复代码、行为不一致甚至漏检。统一入口负责横切关注点，具体工具只负责领域逻辑：读文件、写文件、执行 shell 等。

```mermaid
flowchart TD
    A[LLM tool call] --> B[发布 tool.call_started]
    B --> C{注册表找到工具?}
    C -- 否 --> F[失败事件 + 错误 ToolResult]
    C -- 是 --> D{参数模型校验通过?}
    D -- 否 --> F
    D -- 是 --> E{权限检查允许?}
    E -- 否或超时 --> F
    E -- 是或未注入 manager --> G[wait_for tool.invoke]
    G --> H{结果成功?}
    H -- 是 --> J[tool.call_finished + ToolResult]
    H -- 否 --> K{可重试且未耗尽次数?}
    K -- 是 --> M[失败事件 + backoff]
    M --> G
    K -- 否 --> F
    J --> L[AgentLoop 回填 tool_result]
    F --> L
```

源码 `invocation.py` 的阅读分段：约 L24–27 是超时与重试常量；L33–55 是 `_fail()`；L67–94 是开始事件、查表和参数校验；L95–131 是权限检查与审批事件；L132–189 是执行尝试与退避（GitHub 显示行号可能相差 1）。

值得牢记的顺序：**先查工具，再校验，再审批，最后执行**。无效参数不应打扰用户审批，更不能造成文件或 shell 副作用。

`tool.call_started` 表示调度流程开始，不等于 `tool.invoke()` 已实际运行。这正是用户可能看到工具卡片但仍需要授权的原因。

### 4.2 三类对象分工

- `ToolCallBlock`：模型想执行的动作，包含 id、name、input。
- `BaseTool`：本地实现的契约，包括名称、描述、JSON Schema、可选参数模型、异步 invoke。
- `ToolResult`：执行结果，包括内容、是否错误、错误类型。

`ToolRegistry` 是名称→工具对象的字典，`tool_schemas()` 将名称、描述和 schema 发给 LLM。注册表解决“工具发现/分发”，并不负责审批。S5 的真正安全管道在 `invoke_tool()`，不是 registry 本身。

## 5. Pydantic 参数校验

### 5.1 为什么有两份 schema？

| 层次 | 内容 | 使用者 |
|---|---|---|
| `input_schema` | JSON Schema 工具参数说明 | LLM API / 模型 |
| `params_model` | Pydantic BaseModel 子类 | Python runtime |

模型看见 schema 并不保证输出有效。S4 只检查 required 字段是否存在，无法全面覆盖字段类型、范围等；S5 支持服务端参数模型验证。以 BashParams 为例，command 必须是字符串，timeout 默认为 60 秒，范围 1–120。

下面是教学用的同类模型，不是仓库代码复制：

```python
from pydantic import BaseModel, ConfigDict, Field

class DemoShellParams(BaseModel):
    model_config = ConfigDict(extra="ignore")
    command: str
    timeout: int = Field(default=60, ge=1, le=120)

p = DemoShellParams.model_validate({"command": "echo hello"})
assert p.timeout == 60
```

| 输入 | 预期 |
|---|---|
| `{"command":"echo hello"}` | 通过，默认 timeout=60 |
| `{"timeout":10}` | 缺少 command，失败 |
| `{"command":"echo hello","timeout":0}` | 超范围，失败 |
| `{"command":"echo hello","timeout":"10"}` | 默认非 strict 时可被转换为整数 |
| `{"command":"echo hello","extra":true}` | extra=ignore 的模型忽略未知字段 |

### 5.2 S5 的实际校验细节

`BaseTool.params_model` 是 `ClassVar[type[BaseModel] | None]`，子类提供各自模型。调用入口捕获 `ValidationError` 后归类 schema_error；如果工具没有声明 params_model，这段校验会被跳过，S4 的 required 检查也没有作为回退保留。

注意 `invoke_tool()` 只验证原始 input，没有把验证得到的对象传下去，而是再次使用原始字典进行权限判断和 invoke。已阅读的 BashTool、ReadFileTool、WriteFileTool 会在自身 invoke 中再次 model_validate，取得默认值和类型转换后的数据。

这是“双重校验”与“规范化数据没有贯穿全链路”的区别。更严密的设计可统一用验证后的数据供策略和执行层使用，并控制 Pydantic 的 strict/extra 配置；这属于改进建议。

## 6. PermissionManager 六层权限策略

### 6.1 先看默认值

`policy.py` 的 `PermissionDecision` 是 `StrEnum`：ALLOW、DENY、ASK。`ToolPolicy` 用 dataclass 保存 default、allow_patterns、deny_patterns；列表由 default_factory 创建，避免实例间共享可变默认值。

| 工具名 | 默认策略 |
|---|---|
| `bash` | ASK |
| `write_file` | ASK |
| `read_file` | ALLOW |
| `list_dir` | ALLOW |
| `note_save` | ALLOW |
| 未登记在默认策略表里的工具（包括 task_*） | ASK |

这里的 allow/deny pattern 是 bash 专用正则机制。默认规则表中这些列表为空，不能误以为系统已内置完整危险命令黑名单或安全命令白名单。

### 6.2 四层静态评估 vs 六层实际运行评估

`policy.evaluate()` 不等待用户、不查缓存，执行 deny_patterns → outside-cwd 启发式 → allow_patterns → default 的静态评估（未知工具 ASK）。`PermissionManager.evaluate()` 是该静态函数的包装。

实际执行路径调用的是 `PermissionManager.check_and_wait()`，优先级如下，从上到下第一次命中即决定：

| 优先级 | 规则 | 结果与解释 |
|---|---|---|
| 1 | bash deny_patterns | auto_deny；缓存不可覆盖 |
| 2 | bash outside-cwd 启发式 | 强制 ASK；跳过全部缓存和后续放行规则 |
| 3 | session always | `(session_id, tool_name)` 对应 allow/deny |
| 4 | persistent always | tool_name 对应 allow/deny |
| 5 | bash allow_patterns | auto_allow |
| 6 | 工具 default | ALLOW/DENY 自动决定；ASK 或无策略进入审批 |

outside-cwd 检测使用正则识别绝对路径、home 缩写、父路径、HOME/PWD 变量、显式 cd 等文本特征。它的语义是**遇到可疑路径操作重新询问**，不是解析 shell 或真正限制文件系统访问。

例如：普通 `echo hello` 在全新配置下会询问；只允许本次不影响下次；Always allow 后通常自动放行普通 bash；命中强制 ASK 的命令仍需审批。自定义 deny_pattern 命中时在最前面拒绝。

### 6.3 四个用户选择的真实语义

| 选项 | 决策字符串 | 本次 | 后续 |
|---|---|---|---|
| Allow once（y / 1） | `allow_once` | 允许 | 不新增缓存 |
| Always allow（a / 2） | `always_allow` | 允许 | 更新 session 缓存和全局持久化缓存 |
| Deny（n / 3） | `deny_once` | 拒绝 | 不新增缓存 |
| Always deny（d / 4） | `always_deny` | 拒绝 | 更新 session 缓存和全局持久化缓存 |

特别注意：该版本的 Always **不是仅本 session 生效**。它会同时更新两个字典，并在存在 policy_file 时保存到磁盘；重启后可继续生效。已存在的 session 缓存优先于后来变更的持久化值；强制规则仍有更高优先级。

### 6.4 持久化如何工作

`storage.py` 读取和保存 `[always]` 小节，形如（仅示意，推荐学习时优先单次许可）：

```toml
[always]
write_file = "deny"
```

文件路径为 `~/.kama/policy.toml`。manager 初始化加载文件；always 决策更新后覆盖写入。保存失败仅记录日志，内存中的更新不会因此自动回滚。当前实现是简单逐行解析，不是通用 TOML 解析器，也未实现热加载。

`param_preview()` 根据工具选择 command/path/content 等字段做 60 字符摘要。审批事件还带原始 params；摘要截断不等于脱敏或参数截断，阅读审批前需要知道完整操作内容。

## 7. Future 与人工审批：跨进程异步闭环

### 7.1 asyncio 基础知识

| 概念 | 本项目用法 |
|---|---|
| Coroutine | async def 返回的可等待执行单元 |
| Task | 让协程被事件循环调度执行，如 RPC handler、daemon one_shot run |
| Future | 尚未确定的结果占位符，用于审批、RPC 响应匹配 |
| await | 挂起当前协程，让事件循环调度其他工作 |
| wait_for | 为可等待对象设置超时；超时会触发取消 |
| Lock | 对同一 session 的 run 顺序进行互斥保护 |

不要把 Future 当成一个线程。Future 的结果可以由另一个协程在稍后设置，本身不会执行工具。

### 7.2 PermissionManager.check_and_wait() 分解

进入 ASK 分支后，核心过程为：创建 Future → 将其按 tool_use_id 存入 `_pending` → 发布 permission.requested → 等待 Future（默认 60 秒）→ 根据决策更新缓存并返回 `(allowed, decision)`。超时清除 pending 并拒绝。配置 0 表示不设置审批超时。

`respond()` 按工具 ID 弹出 pending 记录，如果 Future 尚未完成就 `set_result(decision)`；迟到或重复响应找不到记录，只写 warning。先登记 Future 再发事件，可以防止快速用户响应找不到等待者。

教学用的最小可运行模型：

```python
import asyncio

async def main():
    pending = {}
    async def ask(key):
        future = asyncio.get_running_loop().create_future()
        pending[key] = future
        try:
            return await asyncio.wait_for(future, timeout=2)
        finally:
            pending.pop(key, None)
    async def respond(key):
        await asyncio.sleep(0.1)
        f = pending.get(key)
        if f is not None and not f.done():
            f.set_result("allow_once")
    result, _ = await asyncio.gather(ask("tool-1"), respond("tool-1"))
    print(result)

asyncio.run(main())
```

这个例子展示同一事件循环中两个协程的协作，项目则把 respond 的触发源换成 TUI 经 IPC 发来的用户决策。

### 7.3 完整审批时序图（重点）

```mermaid
sequenceDiagram
    participant U as 用户
    participant T as TUI / SocketClient
    participant S as SocketServer / CoreApp
    participant L as SessionManager / AgentLoop
    participant P as PermissionManager
    participant B as EventBus / Broadcaster
    participant X as BaseTool
    U->>T: 提交目标
    T->>S: session.send_message (RPC id A)
    S->>L: handler Task A
    L->>P: check_and_wait(tool_use_id)
    P->>P: 创建并登记 Future
    P->>B: permission.requested
    B-->>T: 事件推送
    Note over L,P: Task A 挂起；事件循环继续运行
    T-->>U: 展示审批选择
    U->>T: Allow once
    T->>S: permission.respond (RPC id B)
    S->>P: handler Task B / respond
    P->>P: Future.set_result
    S-->>T: RPC id B 响应
    P-->>L: allowed=True
    L->>B: permission.granted
    L->>X: 执行工具
    X-->>L: ToolResult
    L->>B: tool.call_finished
    Note over L: tool_result → LLM → 后续步骤
    L-->>S: run 完成
    S-->>T: RPC id A 响应
```

图中 RPC B 的响应与 Task A 恢复的实际先后可能交错；用请求 ID 匹配，不靠响应到达顺序。

### 7.4 为什么服务端必须从串行变并发？

S4 的 socket 读循环逐条等待 handler 完成；S5 改为每行创建独立任务。用伪代码对照：

```python
# S4 的语义：读取下一条之前等待当前 handler
while line := await reader.readline():
    await handle(line, writer)

# S5 的语义：投递 handler 后继续读取同连接
while line := await reader.readline():
    asyncio.create_task(handle(line, writer))
```

假设不改：A=session.send_message 等工具审批，B=permission.respond 在同一个 TCP 连接后面排队，但读循环必须等 A 完成才能读取 B。A 又必须等 B，形成逻辑上的循环等待，直到审批超时等外部条件打破它。

因此 S5 不只是新增权限类，而是改变了传输层的调度语义。`SocketClient` 本来就用 RPC id → Future 匹配响应，能够处理不同请求的返回顺序；`_writer_var` ContextVar 让 handler 获取当前连接的 writer。

### 7.5 TUI 怎么保持可交互

`KamaTuiApp._socket_loop()` 启动 socket 读任务；订阅事件并创建 chat session。`on_chat_text_area_submitted()` 用 `run_worker(..., exclusive=False)` 启动 `_do_send_message()`，而不是在 UI 消息处理函数中直接等整个 run。

接到 permission.requested 后，`_handle_event()` 建立 PermissionBlock、挂载 PermissionSelect、禁用普通输入；`PermissionSelect.Decided` 传递 tool_use_id 和 decision；`on_permission_select_decided()` 调用 RPC 并恢复输入状态。非主动拒绝（例如 timeout）由 permission.denied 分支清理审批控件。

两个并发点缺一不可：服务端 read loop 能处理回复，客户端 UI 消息泵能接受用户选择。只修一层仍可能无法审批。

## 8. 失败分类、超时和指数退避

### 8.1 错误不是一回事

| 分类 | 典型触发 | 自动重试 |
|---|---|---|
| schema_error | Pydantic 校验失败 | 否 |
| permission_denied | 自动拒绝、人工拒绝或审批超时 | 否 |
| timeout | 执行 wait_for 超时，或工具返回 timeout | 否 |
| rate_limited | RateLimitedError 或同类 ToolResult | 是 |
| runtime_error | 工具异常、非零退出码等 | 执行阶段可重试 |

未知工具在查表阶段直接返回 runtime_error，不会进入重试循环。审批超时是 decision=timeout，但最后的工具错误分类仍为 permission_denied。不要混淆两类 timeout。

### 8.2 重试次数和等待时间

`_MAX_RETRIES=2` 表示第一次尝试之外最多再执行两次，总共 3 次。基数 2 秒，等待 `2 * 2**(attempt - 1)`。

| attempt | 若发生可重试错误 | 后续 |
|---|---|---|
| 1 | 发布失败事件 | 等 2 秒，再执行 |
| 2 | 发布失败事件 | 等 4 秒，再执行 |
| 3 | 发布最终失败事件 | 返回错误给模型 |

若中途成功，马上返回。只有最终结果回填到 LLM；中间失败事件主要用于可观测性。审批、参数检查都在重试循环外，所以一次许可可以涵盖该次工具调用的内部重试。这里没有 jitter，也没有按工具幂等性划分重试策略。

### 8.3 超时分层

- 权限等待默认 60s（PermissionConfig.timeout_s）；0 表示无审批时限。
- `invoke_tool()` 执行超时默认 120s，每次执行独立计算，不是整个 run 的总预算；审批与退避在其外部。
- BashTool 自己还有 command timeout（默认 60s，可配置 1–120），内部超时时尝试 kill 子进程并回收输出；输出限制约 64KB。
- AgentLoop 默认最多 20 step，限制的是模型循环次数，不是 wall-clock 时间或总工具执行次数。

`elapsed_ms` 从工具开始调度起计算，可能包含审批、退避和前次尝试，不一定代表单次工具本体耗时。

### 8.4 错误传播的三层边界

1. 工具内部失败：工具返回错误 ToolResult 或抛出异常，invocation 层分类。
2. 调度层失败：发布 tool.call_failed，生成错误 ToolResult；AgentLoop 把它作为观察结果交给模型。
3. LLM 或运行级失败：循环标记 llm_error、cancelled、exceeded_max_steps 等，run 结束。

`ToolResult.error_type` 用在本地分类；事件用 `error_class` 及 `attempt`。上下文回填传的是 content、is_error，而不是结构化 error_type 字段。模型因此主要通过错误文本理解失败原因。

## 9. S5 如何继承 S1–S4

### 9.1 S1：LLM Provider、Tool Use 与 ReAct

`AnthropicProvider.chat()` 发布模型选择事件，构造 system、messages、tools，使用 Anthropic SDK 流式输出文本，每段发布 llm.token。流结束后读取 usage、tool_use blocks、stop_reason，生成 LlmResponse。system 和最后一个工具 schema 带临时 prompt caching 标记。当前代码固定模型路由，max_tokens=4096；不要把配置注释中的未来路由当成已经实现。

ToolRegistry 给模型提供可用动作列表，LLM 决定动作名称和参数；本地 AgentLoop 调度并回填结果。这是 plan/act/observe 的工程实现，不需要保存模型私有思维过程。

### 9.2 S2：EventBus 与 IPC

EventBus 是进程内的发布订阅机制，当前 `publish()` 按注册顺序 await 各 subscriber，不是独立的消息队列或线程池。IPC broadcaster 把事件转换为 `EventPushEnvelope`，按照 topic 通配符和 scope（global 或指定 run）筛选后经 socket 发送。EventWriter 将模型化事件序列化为一行 JSON 并 flush。

JSON-RPC 提供 method、params、id、result/error；NDJSON 用换行符解决 TCP 字节流消息边界问题。TCP loopback 默认 127.0.0.1:7437。RPC 响应是某个请求的结果，push event 是 daemon 主动发送的运行事实，两者共用连接但语义不同。

### 9.3 S3：任务规划、TUI 和 Trace

TaskManager 以 run 目录下的 `.tasks/task_*.json` 存储任务，含 subject、description、status 和 blocked_by。create 验证初始依赖存在，update 可改变状态；completed 会从其他任务的依赖列表中移除该任务 ID。

任务工具是给模型使用的显式规划记录，不是强制执行 DAG 的调度器，不能保证任务完成才结束 run。任务状态由模型调用工具修改；S5 默认策略表没有 task_*，因此实际走未知策略 ASK。

TUI 的 LLMStreamBlock 累积文本，结束后渲染 Markdown；ToolCallBlock 按 tool_use_id 更新，支持展开查看参数与输出。S5 增加审批相关 UI。Trace 同时覆盖 IPC、EventBus 和模型调用，作用是调试跨层问题，不是会话记忆。

### 9.4 S4：session / thread / notes / context

```text
~/.kama/
├── config.toml                 # 配置（可选）
├── policy.toml                 # S5 always 决策（写入后出现）
├── logs/core.log
├── traces/daemon.jsonl          # 默认 trace 路径，可配置
└── sessions/sess-.../
    ├── meta.json               # session 元数据与 run_ids
    ├── thread.jsonl            # user/assistant/tool_result 交互历史
    ├── notes.md                # note_save 主动保存的长期事实（可选）
    └── runs/<run_id>/
        ├── events.jsonl        # 运行事件
        └── .tasks/task_*.json   # 任务工具产生的文件（可选）
```

| 层 | 存什么 | 生命周期 |
|---|---|---|
| session | 会话模式、状态、run_ids | 多个 run |
| thread | 模型消息历史（含工具结果） | session |
| notes | 主动记录的持久信息 | session |
| context | 本轮 messages、step、终止状态、notes 快照 | run |
| task | 规划状态 | run |
| policy | 权限决策 | daemon / 跨 session 持久化 |

`SessionStore.read_messages()` 重建 API 消息，并裁掉尾部未配对的 tool_use，避免下次调用时出现协议不完整。`ExecutionContext.system_prompt()` 在 notes 非空时拼入 system prompt；notes 是本轮启动时读取的快照，不会因本轮刚写 note 自动刷新。

这里 S5 仍按完整历史构造 messages，没有 S6 的上下文水位、compact、治理机制；工具输出自身的大小限制不等于上下文压缩。文件持久化也不等于 daemon 重启后自动恢复旧 session：已读的 SessionManager `_get_session()` 仅查内存索引，TUI 重连会新建 chat session。

## 10. 完整案例推演

### 案例 A：只读 README

假设输入“请读取 README.md 并概括项目”。新 session，无 always 决策，模型选择 read_file：

1. TUI 发送 session.send_message；SessionManager 将用户消息写入 thread。
2. Runner 创建 run、context、registry；发布 run.started。
3. Loop 第 1 step 调 LLM，收到 tool_use(read_file)。
4. invocation 发布 tool.call_started；参数有效，read_file 默认 ALLOW，不弹审批，也不额外发布 permission.granted(auto_allow)。
5. ReadFileTool 读文件，返回 ToolResult；发布 tool.call_finished；context 追加对应 tool_result。
6. Loop 第 2 step 将此前所有消息交回 LLM；假设返回 end_turn，run 成功结束。
7. 保存新增 assistant/tool_result/assistant 消息，session 转为 waiting_for_input。

真实模型可能选择不同工具或更多步骤，以上是教学假设。

### 案例 B：写入学习测试文件

假设模型选择 `write_file`，参数为 `{"path":"s5_demo.txt","content":"hello"}`。

| 分支 | 执行与反馈 |
|---|---|
| Allow once | 当前写入允许；ToolResult 告知写入字节数，下一次仍可能询问 |
| Always allow | 当前允许并更新两层缓存，普通后续同名工具可自动放行 |
| Deny once | 文件不会因这次调用而写入；错误反馈让模型选择其他方案 |
| Always deny | 当前拒绝，后续常规同名工具也拒绝 |
| 不操作直到超时 | 清除 pending，拒绝事件 decision=timeout，tool error=permission_denied |
| content 缺失 | schema_error，无权限弹窗，也不会执行 |

假设用户选择 Allow once，简化的事件顺序（省略 token、usage、session 等事件）：

```text
run.started
step.started
  tool.call_started
  permission.requested
  permission.granted
  tool.call_finished
step.finished
step.started
  [LLM final text]
step.finished
run.finished
```

### 案例 C：模型调用无效工具或工具失败

未注册工具：不执行、不审批，直接 runtime_error。参数不合法：schema_error，模型可以下一步修复参数。已授权的工具若执行阶段持续返回 runtime_error，会经历 3 次尝试和 2/4 秒等待，再把最终错误交给模型。即使某次 tool call 失败，run 也可能随后成功，因为模型可以找到替代办法并返回 end_turn；反过来，run.success 并不独立证明用户目标在外部世界中真正完成。

## 11. 实现边界与改进思考

以下是针对已读 S5 源码的静态评估，不是项目测试结果，也不意味着应该绕过授权。

| 观察 | 意义 / 改进方向 |
|---|---|
| bash 默认 ASK，但正则黑白名单初始为空 | 默认规则不是完整命令安全库，启发式只能辅助风险判断 |
| read_file/write_file 检查路径组件 `..`，没有完整的 resolve 工作区边界校验 | 需增加规范化路径、绝对路径及符号链接约束；运行于隔离工作目录 |
| bash 通过 shell 子进程执行 | 应用层审批不是 OS 沙箱，生产需进程隔离、最小权限、网络/文件系统限制 |
| always 按 tool_name 粗粒度授权 | 更适合按工具、路径范围、参数和 session 组合授权；提供显式撤销 |
| 参数模型可选、extra 常被忽略 | 新工具应该明确声明模型，考虑 strict 模式和规范化后的参数一致性 |
| 所有执行阶段 runtime_error 可重试 | 非幂等写入/有副作用命令重复执行可能产生风险，应区分可重试错误和幂等策略 |
| Bash 内部 timeout 与外层 timeout 不同 | 需验证外层取消时进程及其子进程是否可靠回收 |
| manager 有 cancel_session()，但已读 server 断连流程只见 unsubscribe/close，CoreApp 的 session.close handler 也未调用该函数 | 不能仅凭注释断言断连即拒绝；默认超时兜底，0 超时可能留下等待。建议显式接线并在 finally 清理 pending |
| permission.respond 的 decision 字段是 str，respond 只凭 tool_use_id 查 pending，未知 ID 仅 warning | 建议用 Literal/Enum、会话或连接身份绑定和明确的失败响应；不要将默认 ok 当作已成功授权 |
| TUI 失败事件处理会 pop 工具卡片，但每次重试失败也发布同类事件 | 可能出现首次失败后，重试成功未更新旧卡片；需要 attempt-aware UI 状态，建议编写测试确认 |
| EventWriter 接入共享 EventBus，退出时关闭文件但 bus 未见 unsubscribe / writer 未筛 run_id | 并发 session 时需验证事件串写，以及关闭 writer 订阅积累的问题；可按 run 过滤并解除订阅 |
| 事件和 trace 可能存完整 params/输出/LLM payload | 可能含敏感文件、命令或对话内容，需脱敏、最小记录及保留期限 |
| 默认 global 事件订阅和本地 TCP 信任边界 | 多客户端环境应明确认证、会话隔离与授权责任，不建议暴露监听端口到公网 |

S5 实现的是应用层权限门控和可恢复执行，而不是完整的零信任、安全沙箱、事务回滚或工具执行形式化证明。学习时应把它视作工程基础设施的起点。

## 12. 动手实验与调试

### 12.1 准备独立学习环境

在你本机执行（建议使用临时测试工作区，不要用重要文件做写入试验）。

```bash
git clone https://github.com/youngyangyang04/KamaClaude.git
cd KamaClaude
git switch stage/s5
uv sync
cp .env.example .env
# 按 .env.example 配置模型与 API key；不要提交 .env
uv run kama-core
```

另开终端，在对应项目目录：

```bash
uv run kama ping
uv run kama-tui
```

如果已经克隆项目，先 `git status` 确认未提交修改，再切换分支。审批测试前确认是否存在历史 `~/.kama/policy.toml`；不要随意覆盖现有配置。建议使用独立测试账户或临时 HOME，并确认 daemon 与客户端共享同一测试环境。

### 12.2 六组最值得做的实验

| 实验 | 操作 | 观察重点 |
|---|---|---|
| 只读路径 | 让 Agent 总结 README | read_file 默认放行，事件和工具结果的顺序 |
| 人工放行 | 让 Agent 在测试目录写一个新文件，选 Allow once | permission.requested → granted → finished |
| 人工拒绝 | 对同样的写入选 Deny | 无此调用的写入副作用，模型收到 is_error |
| 审批超时 | 在独立测试配置下缩短 timeout_s，不响应 | permission.denied decision=timeout、pending 清理 |
| 持久化 | 在隔离环境对测试工具选择 Always deny | policy.toml 内容、不同 session 的自动拒绝 |
| 参数与重试 | 用 fake provider/工具注入非法参数、可控失败 | 验证调用次数、事件类型、退避行为，而非依赖 LLM 随机输出 |

审批超时可以在测试用 `config.toml` 中设置（保留原配置其他节）：

```toml
[permission]
timeout_s = 5.0
```

真实模型可能不选你预期的工具。若需要可重复验证权限优先级，优先写单元测试直接调用 manager 或 invocation。

### 12.3 推荐的测试矩阵

这些是建议补写/核对的用例，不是声明仓库现有测试的名称或通过状态。

| 测试对象 | 输入场景 | 断言 |
|---|---|---|
| PermissionManager | 默认 ASK，异步 respond allow_once | Future 解除等待，allowed=True，无新增 always |
| PermissionManager | 审批超时 | 返回 (False, timeout)，pending 被移除 |
| PermissionManager | 已保存 always 与新 manager | 持久化值被加载 |
| PermissionManager | 自定义 deny_patterns 与 always allow 冲突 | 优先 deny |
| PermissionManager | outside-cwd 特征与缓存冲突 | 仍发布审批请求 |
| invoke_tool | 非法 Pydantic 参数 | schema_error，工具调用次数 0，无审批 |
| invoke_tool | 权限拒绝 | permission_denied，调用次数 0 |
| invoke_tool | 前两次 runtime_error、第三次成功 | 3 次调用；两次失败事件、一次成功事件 |
| invoke_tool | 执行超时 | timeout，无重试 |
| SocketServer / TUI | 长请求等待审批时同连接发审批响应 | 不发生循环等待；两条 RPC 按 id 返回 |
| SessionManager | 同一 session 并发两条消息 | 第二条返回 busy，历史不乱序 |
| EventWriter | 两个 session 并发 | 检查每个 run 的文件是否只含其应有事件 |

开发工具命令：

```bash
uv run pytest tests/unit -v
uv run pytest tests/integration -v
uv run pytest tests/ -v
uv run ruff check src tests scripts
uv run mypy src
```

部分集成测试可能需要真实模型凭据；先读测试代码及 marker，再决定运行范围。

### 12.4 调试断点怎么打

建议用 IDE 断点跟踪一轮 Allow once：

| 顺序 | 断点 | 要看的变量 |
|---|---|---|
| 1 | `CoreApp._session_send_handler` | cmd.session_id、content |
| 2 | `SessionManager.send_message` | lock、run_id、session.status |
| 3 | `AgentRunner.run_and_capture` | history、prefill_len、registry |
| 4 | `AgentLoop.run` | context.step、response.stop_reason、tool_calls |
| 5 | `invoke_tool` 参数检查处 | tool_call.input、params_model |
| 6 | `PermissionManager.check_and_wait` | policy、outside_cwd、两个 cache、pending |
| 7 | TUI `on_permission_select_decided` | tool_use_id、decision |
| 8 | `CoreApp._permission_respond_handler` / `PermissionManager.respond` | 同一个 tool_use_id、future.done() |
| 9 | `invoke_tool` 的执行循环 | attempt、result、elapsed |
| 10 | `ExecutionContext.add_tool_result` | messages 的 user/assistant/tool_result 结构 |
| 11 | Runner 写回历史处 | messages[prefill_len:] |

调试两个进程时建议分别附加 debugger；在 daemon 打断点可能暂停整个事件循环，注意不要把断点造成的等待误认为正常审批超时。

日志排查顺序：先按 run_id 搜 `events.jsonl`，再按 tool_use_id 找权限事件和工具结果，最后看 trace 中的 IPC command/response 与模型记录；会话上下文问题查 thread.jsonl、notes.md，而不是仅看终端展示。

## 13. 复习与面试问题

### 13.1 用自己的话回答

**Q1：为什么不能只在 system prompt 里要求模型先询问用户？**

因为模型不构成可靠授权边界。权限必须由掌握工具执行权的 runtime 做强制校验，否则模型输出可能直接产生副作用。

**Q2：为什么 schema 校验在审批之前？**

让无效参数尽早失败，避免无意义的人工打扰，并保证只有结构有效的请求进入策略与执行阶段。

**Q3：PermissionManager 的六层优先级是什么？**

硬拒绝 → 越界启发式强制 ASK → session cache → persistent cache → allow pattern → default。前两层不受缓存放行覆盖。

**Q4：为什么 S5 同时修改 SocketServer 和 TUI？**

人工审批需要在原 run 未完成时处理第二条 RPC。如果服务端逐条等待或者 TUI 的消息泵等待整个 run，用户的审批回复就无法及时处理。S5 通过独立 handler task 和 UI worker 解耦。

**Q5：Future 与 Lock 有什么区别？**

Future 等待审批结果，Lock 保护同一 session 不同时处理多个 run。前者是结果同步，后者是互斥。

**Q6：为什么 permission_denied 不直接终止整个 Agent？**

拒绝的是具体动作，不一定是用户目标。Agent 可以依据错误信息尝试非副作用的替代方案，或向用户说明受限；不能把拒绝当作需要绕过的障碍。

**Q7：为什么自动重试不是越多越好？**

临时错误可能恢复，但永久错误浪费时间；有副作用的工具重复执行可能造成重复写入。真实系统应按错误的可恢复性、幂等性与总时间预算决定重试。

**Q8：S5 能否保证 bash 永远不访问工作区之外？**

不能。启发式规则只是文本检测并触发审批，不是内核隔离；真正限制需要 OS 权限、沙箱与路径解析等机制。

**Q9：S4 的 thread、notes 和 S5 的 policy 有什么区别？**

thread 保存交互历史，notes 保存主动记忆，policy 保存授权规则。不能把模型记忆当授权，也不能把授权规则混进模型上下文后交给模型自行决定。

**Q10：一个工具重试三次等于 AgentLoop 跑三轮吗？**

不是。工具重试发生在一个 `invoke_tool` 内，AgentLoop 只有在下一次 LLM 调用才进入下一 step。

### 13.2 简历/项目讲解的组织方式

在实际理解并验证代码后，可以按“问题 → 设计 → 实现 → 权衡”讲：

> 在基于 daemon 和事件流的本地 Agent 中，我学习并实现了统一工具调用管道，通过 Pydantic 校验、分层权限策略和异步人工审批控制工具副作用；利用 Future 与 JSON-RPC 请求并发调度完成 TUI 到 Core 的审批闭环；对工具错误分类并使用有限指数退避处理可恢复故障，同时将最终工具结果回填 AgentLoop，让模型能够调整下一步行动。

如果只是阅读现成项目，不要对面试官声称所有代码由自己原创实现；可以讲清你的阅读、复现、补测和实际修改。

### 13.3 自测清单

- [ ] 不看笔记能画出 daemon / TUI / AgentLoop / EventBus 的关系。
- [ ] 能从一次用户输入定位到 `invoke_tool()`。
- [ ] 能区分 `input_schema`、`params_model`、策略、实际执行的四个层次。
- [ ] 能写出六层权限策略及四种审批结果。
- [ ] 能解释 S4 串行 RPC 为什么会阻塞 S5 的审批回复。
- [ ] 能解释审批超时、工具超时、最大 step 的不同。
- [ ] 能在 thread 中找到一次 tool_use 和对应的 tool_result。
- [ ] 能设计至少三种安全边界测试，不依赖真实 LLM 的随机输出。
- [ ] 能解释 S5 的应用层权限和真正 OS 沙箱之间的区别。

## 14. 源码索引与本地核验

以下链接固定到对应阶段分支，而非 main，便于打开后对照阅读。重点文件建议按 invocation → manager → policy → socket_server → TUI → loop → runner → session 顺序读。

### 14.1 S5 主链路
- [`core/app.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s5/src/kama_claude/core/app.py)
- [`core/runner.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s5/src/kama_claude/core/runner.py)
- [`core/loop.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s5/src/kama_claude/core/loop.py)
- [`core/context.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s5/src/kama_claude/core/context.py)
- [`core/config.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s5/src/kama_claude/core/config.py)
- [`core/llm/provider.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s5/src/kama_claude/core/llm/provider.py)
- [`core/tools/base.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s5/src/kama_claude/core/tools/base.py)
- [`core/tools/registry.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s5/src/kama_claude/core/tools/registry.py)
- [`core/tools/invocation.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s5/src/kama_claude/core/tools/invocation.py)
- [`core/permissions/manager.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s5/src/kama_claude/core/permissions/manager.py)
- [`core/permissions/policy.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s5/src/kama_claude/core/permissions/policy.py)
- [`core/permissions/storage.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s5/src/kama_claude/core/permissions/storage.py)
- [`core/tools/builtin/bash.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s5/src/kama_claude/core/tools/builtin/bash.py)
- [`core/tools/builtin/read_file.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s5/src/kama_claude/core/tools/builtin/read_file.py)
- [`core/tools/builtin/write_file.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s5/src/kama_claude/core/tools/builtin/write_file.py)
- [`core/bus/commands.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s5/src/kama_claude/core/bus/commands.py)
- [`core/transport/socket_server.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s5/src/kama_claude/core/transport/socket_server.py)
- [`core/transport/socket_client.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s5/src/kama_claude/core/transport/socket_client.py)
- [`core/transport/ipc_broadcaster.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s5/src/kama_claude/core/transport/ipc_broadcaster.py)
- [`core/events/bus.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s5/src/kama_claude/core/events/bus.py)
- [`core/events/writer.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s5/src/kama_claude/core/events/writer.py)
- [`core/session/manager.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s5/src/kama_claude/core/session/manager.py)
- [`core/session/store.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s5/src/kama_claude/core/session/store.py)
- [`core/task/manager.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s5/src/kama_claude/core/task/manager.py)
- [`tui/app.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s5/src/kama_claude/tui/app.py)
- [`README.md`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s5/README.md)
- [`pyproject.toml`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s5/pyproject.toml)
- [`RUNBOOK.md`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s5/RUNBOOK.md)
- [`WIRE_PROTOCOL.md`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s5/WIRE_PROTOCOL.md)

### 14.2 S4 直接对照与阶段介绍

- [S4 invocation.py](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s4/src/kama_claude/core/tools/invocation.py)
- [S4 socket_server.py](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s4/src/kama_claude/core/transport/socket_server.py)
- [项目公开阶段介绍](https://github.com/youngyangyang04/KamaClaude)

### 14.3 在本地验证全部文件差异

```bash
# 不需要切换分支即可比较两个 Git 引用（确保本地已有这些引用）
git diff --stat stage/s4 stage/s5
git diff --name-status stage/s4 stage/s5
git diff stage/s4 stage/s5 -- src/kama_claude/core/tools/invocation.py
git diff stage/s4 stage/s5 -- src/kama_claude/core/transport/socket_server.py
git log --oneline stage/s4..stage/s5
# 固定当前学习版本，记录提交哈希
git rev-parse stage/s5
# 查看测试列表
git ls-tree -r --name-only stage/s5 tests
# 搜索权限相关实现及测试
git grep -n 'PermissionManager\|permission.respond\|cancel_session' stage/s5 -- src tests
```

若本地只有远端跟踪分支，可把上述 `stage/s4` / `stage/s5` 改为 `origin/stage/s4` / `origin/stage/s5`。建议优先核验新增测试与本文列出的潜在问题。仓库文档可能滞后于代码，例如 AGENT.md 的部分架构说明仍停留在早期阶段；以该分支实现和测试为准。

---

## 最后一张脑图：掌握 S5 的五句话

```text
LLM 提出动作，但没有直接执行权。
AgentLoop 负责循环，invoke_tool 负责统一执行门控。
PermissionManager 决策，Future 将人类审批接入异步运行时。
EventBus 和 IPC 让前端看见过程，并把用户决策传回 Core。
工具结果回填 messages，session 保存历史，于是 Agent 可以继续完成目标。
```

这就是 S5 的主线：在原有 Agent 闭环中建立一个可校验、可审批、可观测、有限重试的工具执行边界。
