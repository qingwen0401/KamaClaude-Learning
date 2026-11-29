
## 0. 先建立整体认识

S3 的核心升级可以概括为：

1.  **Agent 能围绕复杂目标建立任务清单**：通过
    `task_create`、`task_update`、`task_list`、`task_get`
    四个工具，把大目标拆成可追踪的小任务。
2.  **Agent 能根据执行反馈继续决策**：任务工具和普通工具一样进入 ReAct
    循环，模型看到工具结果后再次决定下一步。
3.  **执行过程可以被前端观察**：TUI 订阅 daemon
    推送的事件，实时展示模型输出、工具调用、执行结果和 Run 状态。
4.  **运行时有了系统级 Trace**：不只记录 Agent 事件，还能追踪 IPC
    命令/响应、事件总线事件、LLM 请求/响应。

最重要的理解：

-   **自主规划由 LLM 驱动**，不是一个独立的 Python Planner
    类在本地计算计划。
-   **TaskManager 管任务状态**，不是一个自动调度器；它不会自行执行任务。
-   **Trace 是系统级时间线**，`events.jsonl` 是单次 Run的事件日志，两者不能混为一谈。

### 0.1 S3 总体架构

``` text
用户目标
  │
  ├── kama run --goal "..."
  │       │
  │       └── SocketClient
  │
  └── kama-tui
          │
          └── SocketClient（主要负责订阅和展示事件）
                  │
                  ▼
        TCP loopback / NDJSON / JSON-RPC 2.0
                  │
                  ▼
              CoreApp
                  │
          ┌───────┴────────┐
          │                │
       EventBus        TraceWriter
          │                ▲
          │                │
          ▼                │
       AgentRunner         │
          │                │
          ├── ExecutionContext
          ├── TaskManager
          ├── ToolRegistry
          ├── EventWriter ───────> runs/<run_id>/events.jsonl
          │
          ▼
        AgentLoop
          │
          ├── LLMProvider / TracingProvider
          │          │
          │          └── Anthropic API
          │
          └── invoke_tool()
                     │
                     ├── read_file
                     ├── write_file
                     ├── list_dir
                     ├── bash
                     ├── task_create
                     ├── task_update
                     ├── task_list
                     └── task_get
```

这里有三条容易混淆的链路：

  ------------------------------------------------------------------------------------------------
  链路                    主要职责                                 主要产物
  ----------------------- ---------------------------------------- -------------------------------
  Agent 执行链            模型思考、调用工具、接收结果、继续执行   最终回答、工具结果

  Event 事件链            将运行过程发布给订阅者                   `events.jsonl`、TUI 实时事件

  Trace 追踪链            记录 IPC、EventBus、LLM 三层数据流       `~/.kama/traces/daemon.jsonl`
  ------------------------------------------------------------------------------------------------

------------------------------------------------------------------------

## 1. S1、S2、S3 到底分别解决什么问题？

建议把三个阶段看成逐层演进，而不是三个互不相关的功能包。


### 1.1 对照 S2 源码看 S3 的增量

在 `stage/s2` 中：

-   `AgentRunner` 主要注册 `ReadFileTool`。
-   `CoreApp` 通过 `_current_run_task` 限制同一时间只能有一个 Run。
-   已经有 `EventBus`、`EventWriter`、IPC 事件广播和事件历史回放。
-   但还没有 S3 的任务工具组和三层 Trace 记录。

在 `stage/s3` 中：

-   `AgentRunner._build_registry()` 注册了文件、Shell 和任务工具。
-   `CoreApp` 使用 `_running_runs: set[asyncio.Task]` 跟踪运行中的任务。
-   增加 `TraceWriter`、`TracingProvider` 和 `TraceRecord`。
-   `SocketServer`、`IpcEventBroadcaster` 和 `CoreApp` 都接入 Trace。
-   `kama trace` 可以过滤和查看系统追踪记录。

所以，**S2 主要是把执行过程外化，S3 则在此基础上增加 Agent
的任务规划能力和系统可观测性。**

------------------------------------------------------------------------

# 第一部分：S3 Agent 自主规划

## 2. 什么叫 Agent 的自主规划？

先区分两个概念：

### 2.1 普通 Tool Use

用户说：

> 帮我读取项目中的 README.md。

模型判断需要读取文件，于是调用：

``` text
read_file(path="README.md")
```

工具返回文件内容，模型组织答案。

这是一种单步或少步的工具使用。

### 2.2 自主规划

用户说：

> 帮我分析这个项目的结构，找出核心模块，补充 README，并运行测试。

这不是一个单独工具能完成的事情。

Agent 需要自己判断：

1.  先了解项目目录结构。
2.  读取项目配置和关键代码。
3.  梳理模块之间的关系。
4.  修改 README。
5.  运行测试。
6.  根据测试结果修复问题。
7.  检查任务是否全部完成。
8.  向用户汇报结果。

这中间可能发生多轮模型调用、多次工具调用，以及根据工具结果调整原计划。

S3 通过任务工具，让 Agent 可以把这个过程显式记录下来。

## 3. 一个非常重要的源码结论：没有独立 Planner

阅读 S3 时，可能会下意识寻找：

``` python
class Planner:
    ...
```

或者：

``` python
async def plan(goal):
    ...
```

但这不是 S3 的实现方式。

S3 的规划机制实际上是：

``` text
用户目标
   ↓
AgentLoop 调用 LLM
   ↓
LLM 根据任务目标和可用工具，决定下一步
   ↓
如果目标复杂，调用 task_create 创建任务
   ↓
调用 task_list / task_get 查看任务状态
   ↓
调用 task_update 更新任务进度
   ↓
调用 read_file / bash / write_file 等执行实际工作
   ↓
工具结果返回给 LLM
   ↓
LLM 根据新信息继续决策
   ↓
直到模型返回 end_turn
```

因此：

-   **LLM 是规划决策者。**
-   **TaskManager 是任务状态存储与管理者。**
-   **AgentLoop 是反复调用模型、执行工具的控制循环。**
-   **ToolRegistry 是工具目录。**
-   **invoke_tool 是统一的工具执行入口。**

不要把这五个角色混为一谈。

## 4. 任务系统的数据模型

先看：

-   `src/kama_claude/core/task/model.py`
-   `src/kama_claude/core/task/manager.py`

### 4.1 Task 数据结构

``` python
TaskStatus = Literal["pending", "in_progress", "completed"]

@dataclass
class Task:
    id: int
    subject: str
    description: str
    status: TaskStatus
    blocked_by: list[int]
    created_at: str
    updated_at: str
```

字段含义：

  字段            含义
  --------------- ----------------------
  `id`            任务 ID
  `subject`       任务标题
  `description`   任务具体说明
  `status`        当前状态
  `blocked_by`    当前任务依赖哪些任务
  `created_at`    创建时间
  `updated_at`    最近更新时间

状态只有三种：

``` text
pending       尚未开始
in_progress   正在执行
completed     已经完成
```

注意：这里没有 `blocked` 状态。是否被阻塞，通过 `blocked_by` 列表表达。

例如：

``` json
{
  "id": 3,
  "subject": "编写测试",
  "description": "为核心模块补充单元测试",
  "status": "pending",
  "blocked_by": [1, 2],
  "created_at": "2026-01-01T10:00:00+00:00",
  "updated_at": "2026-01-01T10:00:00+00:00"
}
```

它表达的意思是：任务 3 需要等任务 1 和任务 2 完成。

### 4.2 TaskManager：任务状态的真正管理者

核心文件：

`src/kama_claude/core/task/manager.py`

它负责把任务保存到文件，而不是只保存在 Python 内存中。

S3 中任务文件位于：

``` text
runs/
  <run_id>/
    events.jsonl
    .tasks/
      task_1.json
      task_2.json
      task_3.json
```

也就是说，任务数据属于一次 Run，而不是一个跨 Run 的全局任务列表。

TaskManager 初始化时：

``` python
self._dir = tasks_dir
self._dir.mkdir(parents=True, exist_ok=True)
self._next_id = self._max_id() + 1
```

它会：

1.  确保任务目录存在。
2.  扫描已有的 `task_*.json` 文件。
3.  找出最大任务 ID。
4.  下一个任务 ID 从最大值加一开始。

这意味着重新创建 TaskManager 时，能够根据已有 JSON 文件恢复任务 ID的递增序列。

### 4.3 TaskManager 的核心方法

**（1）create：创建任务**

``` python
create(
    subject,
    description="",
    blocked_by=None
)
```

主要逻辑：

1.  检查 `blocked_by` 中的任务是否存在。
2.  生成新任务 ID。
3.  默认状态为 `pending`。
4.  记录创建和更新时间。
5.  写入 `task_<id>.json`。
6.  返回 Task 对象。

**（2）get：读取任务**

``` python
get(task_id)
```

读取对应 JSON 文件并反序列化为 Task。

不存在时抛出 `ValueError`。

**（3）update：更新任务**

``` python
update(
    task_id,
    status=None,
    add_blocked_by=None,
    remove_blocked_by=None
)
```

支持：

-   更新状态。
-   添加依赖。
-   删除依赖。

其中有一个非常重要的逻辑：

``` python
if status == "completed":
    self._clear_dependency(task_id)
```

完成任务后，会遍历其他任务文件，将当前任务 ID 从其他任务的 `blocked_by`
中删除。

例如：

``` text
任务 1：读取项目结构
任务 2：分析核心代码，blocked_by=[1]
任务 3：补充文档，blocked_by=[1, 2]
```

任务 1 完成后：

``` text
任务 1：completed
任务 2：pending，blocked_by=[]
任务 3：pending，blocked_by=[2]
```

任务 2 完成后：

``` text
任务 3：pending，blocked_by=[]
```

这是一个非常简化的依赖关系维护机制。

**（4）list_all：列出所有任务**

读取目录中的 JSON 文件，并按任务 ID 升序排列。

**（5）format_list：生成任务清单**

状态会被转换成容易阅读的标记：

``` text
[ ] #1: 读取项目结构
[>] #2: 分析核心代码
[x] #3: 整理项目文档
```

其中：

-   `[ ]`：pending
-   `[>]`：in_progress
-   `[x]`：completed

这个字符串会返回给模型，帮助模型判断下一步应该做什么。

## 5. 四个任务工具：模型如何操作任务系统？

源码位置：

``` text
src/kama_claude/core/tools/builtin/
  task_create.py
  task_update.py
  task_list.py
  task_get.py
```

这四个工具本质上是 TaskManager 的 LLM Tool 封装。

### 5.1 task_create

作用：创建一个任务。

工具参数：

``` json
{
  "subject": "分析项目结构",
  "description": "读取目录并梳理模块职责",
  "blocked_by": []
}
```

关键代码：

``` python
task = self._manager.create(
    subject,
    description,
    blocked_by
)
```

注意工具并不直接执行分析工作，只是创建任务记录。

### 5.2 task_update

作用：更新任务状态和依赖关系。

例如：

``` json
{
  "task_id": 1,
  "status": "in_progress"
}
```

任务完成时：

``` json
{
  "task_id": 1,
  "status": "completed"
}
```

完成操作会触发 TaskManager 的依赖清理逻辑。

### 5.3 task_list

作用：获取任务清单。

不需要额外参数：

``` json
{}
```

返回类似：

``` text
[ ] #1: 分析项目结构
[>] #2: 阅读核心代码
[ ] #3: 编写文档 (blocked by: [2])
```

模型可以据此决定接下来做哪个任务。

### 5.4 task_get

作用：根据 ID 获取任务完整信息。

例如：

``` json
{
  "task_id": 2
}
```

它与 `task_list` 的区别：

-   `task_list`：看整体任务进度。
-   `task_get`：查看某个任务的详细描述、状态和依赖。

### 5.5 四个工具之间的关系

``` text
                  TaskManager
                 /     |     \
                /      |      \
        task_create task_update task_list
                              \
                               task_get
```

它们共享同一个 TaskManager 实例。

在 `AgentRunner._build_registry()` 中创建：

``` python
task_manager = TaskManager(run_path / ".tasks")
```

然后将它注入四个工具。

这是很重要的依赖注入设计：

**四个工具操作的是同一份任务状态，而不是每个工具各自维护一套任务数据。**

## 6. 自主规划是怎样进入 AgentLoop 的？

这是 S3 最值得认真阅读的部分。

文件：

`src/kama_claude/core/loop.py`

### 6.1 ToolRegistry 如何告诉模型有哪些工具？

`AgentRunner._build_registry()` 注册工具。

S3 中主要包括：

  工具            职责
  --------------- -----------------
  `read_file`     读取文件
  `write_file`    写入文件
  `list_dir`      查看目录
  `bash`          执行 Shell 命令
  `task_create`   创建任务
  `task_update`   更新任务
  `task_list`     查看任务清单
  `task_get`      查看任务详情

ToolRegistry 提供：

``` python
tool_schemas()
```

它会将每个工具的：

-   name
-   description
-   input_schema

转换成模型可以理解的工具定义。

例如：

``` json
{
  "name": "task_create",
  "description": "Create a new task to track a unit of work...",
  "input_schema": {
    "type": "object",
    "properties": {
      "subject": {"type": "string"},
      "description": {"type": "string"},
      "blocked_by": {
        "type": "array",
        "items": {"type": "integer"}
      }
    },
    "required": ["subject"]
  }
}
```

### 6.2 AgentLoop 将工具定义传给模型

核心代码：

``` python
response = await self._provider.chat(
    messages=context.messages,
    tool_schemas=self._registry.tool_schemas(),
    bus=self._bus,
    run_id=context.run_id,
    step=context.step,
)
```

这里有两个重要输入：

-   `messages`：当前对话历史，包含用户目标、模型响应和工具结果。
-   `tool_schemas`：当前 Agent 可以使用的工具列表。

模型根据目标和上下文决定是否调用工具，以及调用哪个工具、参数是什么。

因此，**任务规划不是在 TaskManager
中完成的，而是在模型每一轮推理时完成的。**

### 6.3 ReAct：Plan → Act → Observe

S3 沿用 S1/S2 的 AgentLoop 主体。

``` text
while not context.is_done():

    1. Plan
       调用 LLM

    2. Observe
       把模型响应写入 ExecutionContext

    3. Act
       如果模型要求调用工具，就执行工具

    4. Observe
       把工具结果放回 messages

    5. 下一轮
       再次调用 LLM
```

具体代码可以分成三段理解。

**第一段：Plan**

``` python
response = await self._provider.chat(...)
```

模型根据用户目标和历史信息决定下一步。

**第二段：Observe 模型响应**

``` python
blocks = []

if response.text:
    blocks.append({
        "type": "text",
        "text": response.text
    })

for tc in response.tool_calls:
    blocks.append({
        "type": "tool_use",
        "id": tc.id,
        "name": tc.name,
        "input": tc.input
    })

context.add_assistant_message(blocks)
```

把模型的文字和工具调用信息加入对话历史。

**第三段：Act 执行工具**

``` python
if response.stop_reason == "tool_use":
    for tc in response.tool_calls:
        result = await invoke_tool(
            self._registry,
            tc,
            self._bus,
            context.run_id
        )

        context.add_tool_result(
            tc.id,
            result.content,
            is_error=result.is_error
        )
```

模型如果请求调用 `task_create`，就会执行任务创建工具；如果请求
`bash`，就执行 Shell 工具。

执行完成后，工具结果被加入上下文。

下一轮模型就能看到刚刚发生了什么。

### 6.4 为什么模型能持续推进任务？

假设模型创建了三个任务：

``` text
#1 分析项目结构
#2 阅读核心模块
#3 编写项目文档
```

第一轮：

``` text
LLM → task_create(#1)
LLM → task_create(#2, blocked_by=[1])
LLM → task_create(#3, blocked_by=[2])
```

下一轮：

``` text
LLM → task_list()
```

模型看到任务清单后，决定先执行任务 1。

接下来：

``` text
LLM → task_update(#1, in_progress)
LLM → list_dir(".")
LLM → read_file("pyproject.toml")
LLM → task_update(#1, completed)
```

任务 1 完成，TaskManager 自动清理任务 2 的依赖。

下一轮：

``` text
LLM → task_list()
LLM → task_update(#2, in_progress)
...
```

注意，这只是说明可能的工具调用序列，不是代码里写死的固定流程。

**真正决定调用顺序的是 LLM。**

TaskManager 负责把状态记录下来，并把执行结果反馈给模型。

### 6.5 ExecutionContext 在整个过程中做什么？

文件：

`src/kama_claude/core/context.py`

它保存一次 Run 的执行上下文：

  字段          作用
  ------------- ----------------------------
  `run_id`      本次运行的唯一标识
  `goal`        用户目标
  `max_steps`   最大循环步数
  `messages`    对话历史
  `step`        当前执行步数
  `status`      running / success / failed
  `reason`      失败原因
  `result`      最终文本结果

尤其需要理解：

``` python
context.add_assistant_message(blocks)
context.add_tool_result(...)
```

模型输出和工具输出都会被保留在 messages 中。

工具结果以 `tool_result` block 形式写入 user
消息，下一轮模型请求时就会带上这些结果。

因此 Agent
不是每次都重新从头思考，而是基于持续累积的上下文做下一步决策。

### 6.6 AgentLoop 如何结束？

S3 的主要终止条件：

``` python
if response.stop_reason == "end_turn":
    context.result = response.text or ""
    context.mark_success()

elif context.step >= context.max_steps:
    context.mark_failed("exceeded_max_steps")
```

此外，LLM 调用异常会标记为 `llm_error`，取消任务会标记为 `cancelled`。

理解这几个概念：

-   `tool_use`：模型要求执行工具，循环继续。
-   `end_turn`：模型认为任务已经完成。
-   `max_steps`：防止模型无限循环的上限。
-   `status`：表示 Run 是否成功或失败。

------------------------------------------------------------------------

## 7. S3 中新增的普通工具

除了任务工具，S3 还增加了让 Agent 真正能够操作项目的工具。

### 7.1 read_file

文件：

`tools/builtin/read_file.py`

主要能力：

-   读取相对路径的文件。
-   文件大小超过 512 KB 时截断。
-   拒绝包含 `..` 路径段的路径。

### 7.2 write_file

文件：

`tools/builtin/write_file.py`

主要能力：

-   创建文件。
-   覆盖已有文件。
-   自动创建父目录。
-   文件内容最大 1 MB。
-   拒绝包含 `..` 路径段的路径。

### 7.3 list_dir

文件：

`tools/builtin/list_dir.py`

主要能力：

-   以树形结构列出目录。
-   默认深度 2，最大深度 4。
-   最大条目数 200。
-   包含隐藏文件和隐藏目录。

### 7.4 bash

文件：

`tools/builtin/bash.py`

主要能力：

-   创建子进程执行 Shell 命令。
-   合并 stdout 和 stderr。
-   默认超时 60 秒，最大 120 秒。
-   输出最大 64 KB，超过则截断。
-   非零退出码作为工具错误返回。

### 7.5 工具的统一执行入口：invoke_tool

文件：

`src/kama_claude/core/tools/invocation.py`

不要让 AgentLoop 直接执行每个工具的 `invoke()`。

所有模型发起的工具调用统一经过：

``` python
invoke_tool(
    registry,
    tool_call,
    bus,
    run_id
)
```

主要步骤：

1.  发布 `ToolCallStartedEvent`。
2.  根据工具名称从 ToolRegistry 查找工具。
3.  检查必要参数是否存在。
4.  使用 `asyncio.wait_for()` 限制执行时间。
5.  执行工具。
6.  成功则发布 `ToolCallFinishedEvent`。
7.  失败则发布 `ToolCallFailedEvent`。
8.  返回 ToolResult 给 AgentLoop。

这使得不同工具拥有统一的执行入口和事件表现形式。

注意：S3
已经有基础的参数检查、超时和错误分类，但还没有后续阶段完整的权限审批机制。不要把
S5 的权限系统提前算进 S3。

------------------------------------------------------------------------

# 第二部分：TUI 与事件流

## 8. TUI 在 S3 中扮演什么角色？

核心文件：

`src/kama_claude/tui/app.py`

TUI 的职责是连接 Core daemon，订阅事件并把事件渲染成终端界面。

它不是 AgentLoop，也不负责规划任务。

在当前 S3 源码中，提交任务的 CLI 入口是：

``` bash
uv run kama run --goal "..."
```

TUI 则通过：

``` bash
uv run kama-tui
```

连接 daemon 并观察运行事件。

### 8.1 TUI 如何订阅事件？

TUI 启动后：

``` python
await client.connect()
```

然后发送：

``` python
await client.send_command(
    "event.subscribe",
    {
        "topics": [
            "run.*",
            "step.*",
            "tool.*",
            "llm.token",
            "llm.usage",
            "log.*"
        ],
        "scope": "global"
    }
)
```

这里：

-   `topics`：订阅哪些事件类型。
-   `scope`：订阅哪些 Run 的事件。
-   `global`：接收所有 Run 的事件。

`fnmatch` 支持通配符，例如 `tool.*`。

### 8.2 TUI 如何渲染模型输出？

`LLMStreamBlock`：

``` python
class LLMStreamBlock(Static):
    def append_token(self, token):
        self._text += token
        self.update(self._text)
```

模型输出是流式 token。

TUI 收到 `llm.token` 后：

1.  如果当前还没有 LLM 输出块，就创建一个。
2.  把 token 追加到文本中。
3.  刷新界面。

因此，用户不必等模型生成完整回答才看到内容。

### 8.3 TUI 如何展示工具调用？

`ToolCallBlock` 是一个可折叠组件。

工具开始时：

``` text
tool.call_started
```

TUI 创建一个 ToolCallBlock，并根据 `tool_use_id` 存入：

``` python
self._pending_tool_blocks[tool_use_id] = tc_block
```

工具完成时：

``` text
tool.call_finished
```

TUI 根据同一个 `tool_use_id` 找到对应组件，更新：

-   工具输出。
-   执行耗时。
-   成功或失败状态。

点击工具块，可以展开完整的 params 和 output。

这是一种典型的异步 UI 关联设计：

**使用工具调用 ID，将开始事件和结束事件对应起来。**

### 8.4 TUI 能否回放历史执行？

可以。

入口：

``` bash
uv run kama-tui --replay <RUN_ID>
```

`__main__.py` 将 `RUN_ID` 传给 `KamaTuiApp`。

订阅时把：

``` json
{
  "replay_from_run": "<RUN_ID>"
}
```

发送给 Core。

CoreApp 会从对应的 `events.jsonl` 中读取历史事件，筛选匹配 topic
的事件，推送给客户端，然后建立实时订阅。

这里有一个非常重要的区别：

-   TUI 的 `--replay` 回放的是 Run 的 `events.jsonl`。
-   `kama trace` 查看的是系统级 Trace 文件。
-   S3 没有把 Trace 文件和 Event 文件合并成一个文件。

------------------------------------------------------------------------

# 第三部分：Trace 系统

## 9. 为什么 S3 需要 Trace？

先想一个问题：

如果 Agent 最后执行失败，只看最终回答能知道什么？

可能只知道：

``` text
Agent 执行失败。
```

但实际原因可能是：

-   CLI 发出的命令参数不正确。
-   Core 没有正确处理请求。
-   事件没有推送到客户端。
-   模型收到了不完整的上下文。
-   模型调用了错误的工具。
-   LLM API 响应异常。
-   某个工具执行超时。

仅靠最终结果，很难判断问题发生在哪一层。

因此，S3 引入系统级 Trace。

Trace 要回答的是：

> 一次 Agent Run 从客户端发起，到 Core
> 处理、事件传播、模型调用，再返回结果，整个系统中发生了什么？

## 10. TraceRecord：统一追踪记录的数据结构

文件：

`src/kama_claude/core/trace/record.py`

``` python
class TraceRecord(BaseModel):
    ts: str

    direction: Literal[
        "CLIENT→CORE",
        "CORE→CLIENT",
        "CORE",
        "CORE→LLM",
        "LLM→CORE",
    ]

    layer: Literal["ipc", "event", "llm"]

    kind: str

    run_id: str | None = None
    step: int | None = None
    client_id: str | None = None

    data: dict[str, Any]
```

字段含义：

  字段          含义
  ------------- ----------------
  `ts`          记录时间
  `direction`   数据流方向
  `layer`       所属系统层
  `kind`        记录类型
  `run_id`      关联的 Run
  `step`        Agent 执行步数
  `client_id`   客户端标识
  `data`        具体记录内容

这里最关键的是：

``` text
layer = ipc / event / llm
```

S3 将系统追踪划分为三层。

## 11. Trace 第一层：IPC

核心文件：

-   `core/transport/socket_server.py`
-   `core/transport/ipc_broadcaster.py`

这一层关注：

**客户端和 Core daemon 之间究竟发送了什么、返回了什么、推送了什么？**

### 11.1 CLIENT → CORE：客户端请求

在 `SocketServer._handle_line()` 中：

1.  读取 NDJSON 消息。
2.  解析 JSON。
3.  使用 `JsonRpcRequest` 校验。
4.  将请求写入 Trace。

记录内容类似：

``` json
{
  "direction": "CLIENT→CORE",
  "layer": "ipc",
  "kind": "command",
  "run_id": null,
  "client_id": "127.0.0.1:50001",
  "data": {
    "method": "agent.run",
    "id": "request-id",
    "params": {
      "goal": "分析项目结构"
    }
  }
}
```

这里记录的是客户端发出的命令。

### 11.2 CORE → CLIENT：命令响应

`SocketServer._send()` 负责发送 JSON-RPC 响应。

发送成功后，会记录：

-   正常响应：`kind=response`
-   错误响应：`kind=error`

方向都是：

``` text
CORE→CLIENT
```

### 11.3 CORE → CLIENT：事件推送

事件广播由：

`IpcEventBroadcaster`

负责。

它根据：

-   topic 是否匹配。
-   scope 是否匹配。

决定是否把事件推送给客户端。

成功推送后，Trace 会记录：

``` json
{
  "direction": "CORE→CLIENT",
  "layer": "ipc",
  "kind": "push",
  "run_id": "20260101-100000-abcdef",
  "client_id": "127.0.0.1:50001",
  "data": {
    "sub_id": "sub-12345678",
    "event_type": "tool.call_started"
  }
}
```

这样就可以知道某个事件是否真正被推送到订阅客户端。

------------------------------------------------------------------------

## 12. Trace 第二层：EventBus

核心文件：

-   `core/events/bus.py`
-   `core/app.py`

EventBus 是 Agent 内部的事件分发中心。

它通过：

``` python
subscribe(handler)
```

注册订阅者。

通过：

``` python
publish(event)
```

发布事件。

S3 在 CoreApp 中注册了：

``` python
self._bus.subscribe(self._trace_event_handler)
```

当 EventBus 收到事件时，Trace Handler 会：

1.  调用 `event.model_dump()`。
2.  获取事件中的 `run_id`。
3.  创建 TraceRecord。
4.  将完整事件内容放入 `data`。
5.  交给 TraceWriter。

示例：

``` json
{
  "direction": "CORE",
  "layer": "event",
  "kind": "event",
  "run_id": "20260101-100000-abcdef",
  "data": {
    "type": "tool.call_started",
    "run_id": "20260101-100000-abcdef",
    "tool_name": "task_create",
    "tool_use_id": "toolu_123"
  }
}
```

这一层回答：

> Agent 内部究竟产生了什么事件？

例如：

-   run.started
-   step.started
-   step.finished
-   tool.call_started
-   tool.call_finished
-   tool.call_failed
-   llm.token
-   llm.usage
-   run.finished

EventBus 是系统内部的事件源；IPC Broadcaster 和 EventWriter
都可以订阅它。

------------------------------------------------------------------------

## 13. Trace 第三层：LLM

核心文件：

`src/kama_claude/core/trace/provider.py`

这里使用了一个非常经典的设计模式：

**装饰器式包装 / Wrapper（也可以理解为对 Provider 的代理封装）。**

### 13.1 为什么需要 TracingProvider？

原本 AgentRunner 使用：

``` python
provider = AnthropicProvider(model)
```

S3 增加：

``` python
provider = TracingProvider(
    provider,
    self._trace,
    include_payload=config.trace.include_llm_payload
)
```

然后把包装后的 provider 交给 AgentLoop。

AgentLoop 不需要知道 Trace 的存在。

它仍然只需要调用：

``` python
await provider.chat(...)
```

但实际执行时，TracingProvider 会在内部完成追踪。

这就是面向接口编程的价值：

-   AgentLoop 依赖 `LLMProvider` 接口。
-   AnthropicProvider 负责真实 API 调用。
-   TracingProvider 在不改变 AgentLoop 的前提下增加记录能力。

### 13.2 CORE → LLM：请求记录

在调用真实 Provider 之前：

``` python
self._trace.emit(
    TraceRecord(
        direction="CORE→LLM",
        layer="llm",
        kind="api_call",
        run_id=run_id,
        step=step,
        data=call_data
    )
)
```

记录内容包括：

-   messages
-   tool_schemas

当 `include_payload=True` 时，记录完整请求内容。

当 `include_payload=False` 时，只保留：

``` json
{
  "message_count": 5,
  "tool_count": 8
}
```

### 13.3 调用真实模型

``` python
t0 = time.monotonic()

result = await self._inner.chat(
    messages,
    tool_schemas,
    bus,
    run_id,
    step=step
)

latency_ms = int(
    (time.monotonic() - t0) * 1000
)
```

这里使用 `time.monotonic()` 计算耗时。

它适合测量时间间隔，不受系统时间调整影响。

### 13.4 LLM → CORE：响应记录

调用完成后记录：

-   stop_reason
-   text
-   tool_calls
-   usage
-   latency_ms

当关闭 payload 记录时，只保留响应摘要：

``` json
{
  "stop_reason": "tool_use",
  "usage": {
    "input_tokens": 100,
    "output_tokens": 50
  },
  "latency_ms": 1200
}
```

这使开发者能够分析：

-   每一步调用了几次模型。
-   每次模型调用耗时多少。
-   模型输入输出 token 数。
-   模型是准备调用工具，还是准备结束当前 Run。

注意：如果真实 Provider 抛出异常，当前 `TracingProvider.chat()`
会留下请求记录，但不会生成正常的 `api_response`
记录。排查失败时要考虑这个情况。

------------------------------------------------------------------------

## 14. TraceWriter：如何把 Trace 持久化？

文件：

`src/kama_claude/core/trace/writer.py`

核心设计是：

**内存队列 + 后台异步任务 + JSONL 追加写入。**

### 14.1 初始化

``` python
self._queue = asyncio.Queue()
self._task = None
```

### 14.2 启动

``` python
async def start(self):
    self._path.parent.mkdir(parents=True, exist_ok=True)
    self._task = asyncio.create_task(self._drain())
```

创建目录，并启动后台写入任务。

### 14.3 emit

``` python
def emit(self, record):
    self._queue.put_nowait(record)
```

调用方不需要 `await`，只需要把记录放进队列。

### 14.4 后台 drain

``` python
async def _drain(self):
    with open(self._path, "a") as f:
        while True:
            record = await self._queue.get()

            try:
                f.write(record.model_dump_json() + "\n")
                f.flush()
            finally:
                self._queue.task_done()
```

后台任务不断取出记录，序列化为 JSON，并追加到文件。

为什么使用队列？

如果每次调用 LLM、发布事件、处理 IPC
时都直接同步写文件，就会让业务逻辑和文件 IO 耦合。

使用队列后，业务代码只负责提交记录，后台任务负责落盘。

### 14.5 关闭

``` python
async def stop(self):
    await self._queue.join()
    self._task.cancel()
```

先等待队列中已经提交的记录写完，再关闭后台任务。

这保证正常关闭时不会因为直接取消后台任务而丢掉已经入队的记录。

------------------------------------------------------------------------

## 15. Trace 配置

配置文件：

`src/kama_claude/core/config.py`

S3 的默认值：

``` python
@dataclass
class TraceConfig:
    enabled: bool = True
    file: str = "~/.kama/traces/daemon.jsonl"
    include_llm_payload: bool = True
```

三个核心配置：

  配置                          含义
  ----------------------------- ---------------------------------
  `trace.enabled`               是否开启 Trace
  `trace.file`                  Trace 文件路径
  `trace.include_llm_payload`   是否记录完整 LLM 请求和响应内容

对应环境变量：

``` bash
KAMA_TRACE_ENABLED=true
KAMA_TRACE_FILE=~/.kama/traces/daemon.jsonl
KAMA_TRACE_INCLUDE_LLM_PAYLOAD=false
```

也可以放入 `~/.kama/config.toml`：

``` toml
[trace]
enabled = true
file = "~/.kama/traces/daemon.jsonl"
include_llm_payload = false
```

配置优先级以 S3 的 `get_config()` 实现为准：内建默认值 → TOML → `.env` →
系统环境变量。

**安全提醒：** 默认 `include_llm_payload=True`。完整 Trace
可能包含用户目标、对话内容、工具参数和模型输出。并且，关闭该配置只会缩减
LLM 层的 payload；IPC 命令、EventBus
事件等其他层仍可能记录敏感内容。因此，不能把它理解成全局脱敏开关。

------------------------------------------------------------------------

## 16. 如何查看 Trace？

CLI 入口：

`src/kama_claude/cli/commands/trace.py`

基本命令：

``` bash
uv run kama trace
```

只查看某次 Run：

``` bash
uv run kama trace <RUN_ID>
```

只查看 IPC：

``` bash
uv run kama trace --layer ipc
```

只查看 EventBus：

``` bash
uv run kama trace --layer event
```

只查看 LLM：

``` bash
uv run kama trace --layer llm
```

只看某个方向：

``` bash
uv run kama trace --direction "CORE→LLM"
```

输出原始 NDJSON：

``` bash
uv run kama trace --raw
```

持续追踪新增记录：

``` bash
uv run kama trace --follow
```

组合过滤：

``` bash
uv run kama trace <RUN_ID> --layer llm --raw
```

### 16.1 Trace 与 events.jsonl 的区别

  ---------------------------------------------------------------------------------------------------------------
  对比                    `events.jsonl`                 Trace 文件
  ----------------------- ------------------------------ --------------------------------------------------------
  作用范围                一次 Run                       整个 Core daemon

  内容                    Agent 运行事件                 IPC、EventBus、LLM 三层记录

  文件位置                `runs/<run_id>/events.jsonl`   默认 `~/.kama/traces/daemon.jsonl`

  主要消费者              TUI 历史回放、事件分析         `kama trace`

  能回答的问题            Agent                          请求从哪来、经过哪些层、模型调用了什么、事件是否推送？
                          执行过程中发生了哪些事件？     
  ---------------------------------------------------------------------------------------------------------------

记住：

**Trace 不是 events.jsonl 的另一个名字，也不是 TUI 历史回放文件。**

------------------------------------------------------------------------

# 第四部分：从用户输入到任务结束的完整调用链

## 17. 一次 S3 Agent Run 的完整流程

下面按真实代码的调用顺序串起来。

### 第一步：启动 Core daemon

入口：

``` bash
uv run kama-core
```

代码：

`core/app.py`

CoreApp 启动时：

1.  读取配置。
2.  初始化日志。
3.  如果开启 Trace，则创建并启动 TraceWriter。
4.  将 `_trace_event_handler` 注册到 EventBus。
5.  创建 IpcEventBroadcaster，并订阅 EventBus。
6.  创建 SocketServer。
7.  注册 `core.ping`、`agent.run`、`event.subscribe`。
8.  开始监听 TCP 端口。

### 第二步：客户端连接 Core

CLI 或 TUI 创建 SocketClient：

``` python
client = SocketClient(host, port)
await client.connect()
```

底层使用 asyncio TCP Stream。

通信协议是：

``` text
JSON-RPC 2.0 + NDJSON
```

每条消息以换行符结尾。

### 第三步：订阅事件

CLI 和 TUI 先发送：

``` text
event.subscribe
```

CoreApp 收到订阅请求后：

1.  读取当前客户端连接的 writer。
2.  可选回放历史事件。
3.  将客户端注册到 IpcEventBroadcaster。
4.  返回 subscription_id。

### 第四步：CLI 发起 Agent Run

CLI：

``` bash
uv run kama run --goal "分析项目并编写文档"
```

`cli/commands/run.py` 会：

1.  连接 Core。
2.  注册事件回调。
3.  启动 SocketClient 的事件循环。
4.  订阅 `run.*`、`step.*`、`tool.*`、`llm.token`、`llm.usage`。
5.  发送 `agent.run` 命令。
6.  等待 `run.finished`。

### 第五步：CoreApp 创建 AgentRunner

`CoreApp._agent_run_handler()`：

``` python
run_id = new_run_id()

runner = AgentRunner(
    self._config,
    bus=self._bus,
    trace=self._trace
)

run_task = asyncio.create_task(
    runner.run(cmd.goal, run_id=run_id)
)
```

Core 将 Run 放到后台异步执行，并立即返回 `run_id`。

### 第六步：AgentRunner 组装运行环境

`AgentRunner.run_and_capture()` 主要做这些事：

``` text
创建 run 目录
    ↓
创建 TaskManager
    ↓
获取 EventBus
    ↓
创建 ExecutionContext
    ↓
打开 EventWriter
    ↓
发布 RunStartedEvent
    ↓
创建 LLM Provider
    ↓
可选包装 TracingProvider
    ↓
构建 ToolRegistry
    ↓
创建 AgentLoop
    ↓
执行 loop.run(context)
```

其中：

-   TaskManager 保存任务状态。
-   ExecutionContext 保存模型对话历史和 Run 状态。
-   ToolRegistry 管理可用工具。
-   EventWriter 将事件写入本次 Run 的 events.jsonl。
-   TracingProvider 为模型请求和响应增加 Trace。

### 第七步：AgentLoop 调用模型

AgentLoop 每轮执行：

``` text
step.started
    ↓
provider.chat(messages, tool_schemas)
    ↓
模型生成 token
    ↓
发布 llm.token
    ↓
获取最终模型响应
    ↓
解析 text / tool_use
```

模型如果决定创建任务，就返回 `task_create` 工具调用。

如果决定读取文件，就返回 `read_file` 工具调用。

### 第八步：invoke_tool 执行工具

AgentLoop 将工具调用交给：

``` python
invoke_tool(...)
```

执行过程：

``` text
tool.call_started
    ↓
查找工具
    ↓
检查必需参数
    ↓
执行工具
    ↓
tool.call_finished / tool.call_failed
    ↓
返回 ToolResult
```

如果调用的是 `task_create`，最终会写入 `.tasks/task_n.json`。

如果调用的是 `bash`，则会启动 Shell 子进程。

### 第九步：工具结果回填

AgentLoop 调用：

``` python
context.add_tool_result(...)
```

把工具执行结果追加到 messages。

然后再次调用 LLM。

模型看到工具结果后，可以：

-   更新任务状态。
-   创建新的任务。
-   修改原有任务。
-   执行下一项工作。
-   判断任务已经完成。

### 第十步：结束 Run

当模型返回：

``` text
stop_reason = end_turn
```

AgentLoop 将状态设为 success。

Runner 发布：

``` text
run.finished
```

随后：

-   EventWriter 写入本次 Run 的事件文件。
-   TraceWriter 继续记录系统级追踪。
-   EventBus 将事件广播给订阅者。
-   CLI/TUI 收到最终状态。
-   CLI 退出，TUI 展示完成或失败。

------------------------------------------------------------------------

# 第五部分：源码文件地图

## 18. S3 核心文件及其职责

建议按照下面的模块关系阅读。

  -----------------------------------------------------------------------------------------------------------
  文件                             主要职责                阅读重点
  -------------------------------- ----------------------- --------------------------------------------------
  `core/app.py`                    Core daemon             Trace 初始化、Run 启动、事件订阅
                                   入口和命令处理          

  `core/runner.py`                 组装一次 Agent Run      TaskManager、ToolRegistry、Provider、EventWriter

  `core/loop.py`                   Agent 主循环            Plan、Act、Observe

  `core/context.py`                Run 上下文              messages、step、status、result

  `core/task/model.py`             Task 数据模型           Task 字段和状态

  `core/task/manager.py`           任务状态管理            JSON 持久化、依赖清理

  `tools/registry.py`              工具注册中心            工具 schema

  `tools/invocation.py`            工具统一执行入口        参数检查、超时、事件发布

  `tools/builtin/task_create.py`   创建任务工具            TaskManager 注入

  `tools/builtin/task_update.py`   更新任务工具            状态更新和依赖修改

  `tools/builtin/task_list.py`     任务列表工具            任务状态摘要

  `tools/builtin/task_get.py`      任务详情工具            单个任务查询

  `llm/provider.py`                Anthropic 模型适配      Tool Schema、流式 token、响应解析

  `events/bus.py`                  内部事件分发            subscribe / publish

  `events/writer.py`               Run 事件落盘            events.jsonl

  `transport/socket_server.py`     IPC 服务端              JSON-RPC 处理、请求和响应 Trace

  `transport/ipc_broadcaster.py`   事件广播                topic、scope、push Trace

  `trace/record.py`                Trace 数据结构          layer、direction、data

  `trace/writer.py`                Trace 落盘              asyncio.Queue、后台 drain

  `trace/provider.py`              LLM 包装器              API 请求、响应和耗时

  `cli/commands/run.py`            CLI 提交任务            订阅、发送 agent.run、等待结束

  `cli/commands/trace.py`          Trace 查看工具          过滤、摘要、raw、follow

  `tui/app.py`                     TUI 事件渲染            token 流、工具块、Run 状态
  -----------------------------------------------------------------------------------------------------------

## 19. 推荐源码阅读顺序

不要从 `CoreApp` 开始就试图理解所有代码。建议按下面顺序阅读：

### 第一轮：先理解 Agent 的最小闭环

1.  `core/context.py`
2.  `core/llm/types.py`
3.  `core/llm/base.py`
4.  `core/tools/base.py`
5.  `core/tools/registry.py`
6.  `core/tools/invocation.py`
7.  `core/loop.py`

目标：理解模型如何产生工具调用、工具结果如何回填、Agent 如何继续下一轮。

### 第二轮：理解 S3 的任务规划

1.  `core/task/model.py`
2.  `core/task/manager.py`
3.  `tools/builtin/task_create.py`
4.  `tools/builtin/task_update.py`
5.  `tools/builtin/task_list.py`
6.  `tools/builtin/task_get.py`
7.  `core/runner.py`

目标：理解 Task 数据从创建、持久化、更新，到模型再次读取的完整路径。

### 第三轮：理解系统事件和 TUI

1.  `core/events/bus.py`
2.  `core/events/writer.py`
3.  `core/bus/events.py`
4.  `core/transport/ipc_broadcaster.py`
5.  `core/transport/socket_client.py`
6.  `cli/commands/run.py`
7.  `tui/app.py`

目标：理解 Agent 内部事件如何到达客户端，客户端又如何渲染。

### 第四轮：理解 Trace

1.  `core/trace/record.py`
2.  `core/trace/writer.py`
3.  `core/trace/provider.py`
4.  `core/transport/socket_server.py`
5.  `core/app.py`
6.  `cli/commands/trace.py`

目标：理解 Trace 如何横跨 IPC、EventBus、LLM 三层。

------------------------------------------------------------------------

# 第六部分：运行与调试

## 20. 本地运行

仓库要求 Python 3.12.x 和 uv。

``` bash
uv sync
cp .env.example .env
```

配置模型 API Key：

``` bash
ANTHROPIC_API_KEY=你的_API_KEY
```

启动 Core：

``` bash
uv run kama-core
```

另开终端检查：

``` bash
uv run kama ping
```

打开 TUI：

``` bash
uv run kama-tui
```

提交一个任务：

``` bash
uv run kama run --goal "分析当前项目目录结构，找出核心模块，并总结项目架构"
```

## 21. 建议用来观察自主规划的测试任务

``` bash
uv run kama run --goal "分析当前项目，先查看目录结构，再阅读 pyproject.toml 和核心模块，最后生成一份 architecture.md，总结项目架构"
```

观察重点：

1.  模型是否先调用 `list_dir`。
2.  是否创建多个任务。
3.  是否使用 `task_update` 标记进度。
4.  是否调用 `read_file` 读取代码。
5.  是否调用 `write_file` 生成文档。
6.  是否根据工具结果继续调整计划。
7.  最终是否返回 `end_turn`。

不要只看最终输出，要结合：

``` text
runs/<RUN_ID>/.tasks/
runs/<RUN_ID>/events.jsonl
~/.kama/traces/daemon.jsonl
```

三个位置一起观察。

## 22. Trace 调试命令

``` bash
# 查看全部 Trace
uv run kama trace

# 只看 LLM 调用
uv run kama trace --layer llm

# 只看 IPC
uv run kama trace --layer ipc

# 只看 EventBus
uv run kama trace --layer event

# 查看某次 Run
uv run kama trace <RUN_ID>

# 查看原始 JSON
uv run kama trace <RUN_ID> --raw

# 实时追踪
uv run kama trace --follow
```

------------------------------------------------------------------------

# 第七部分：源码阅读时需要注意的边界和潜在问题

下面这些不是 S3 的核心功能介绍，而是阅读代码后应该进一步验证的设计边界。

## 23. 自主规划不等于自动任务调度

TaskManager 只负责：

-   创建任务。
-   保存任务。
-   查询任务。
-   更新状态。
-   维护简单依赖关系。

它不会：

-   自动寻找所有可执行任务。
-   自动启动任务。
-   自动决定任务执行顺序。
-   自动判断任务是否真正完成。

模型负责根据 `task_list` 的结果做决策。

因此，如果模型没有调用
`task_update`，任务状态就可能和真实执行状态不一致。

## 24. blocked_by 是依赖元数据，不是强制执行锁

S3 中：

-   `create()` 会检查依赖 ID 是否存在。
-   `update(status="completed")` 会清理其他任务对当前任务的依赖。
-   `update(add_blocked_by=...)` 本身没有完整的依赖图校验。
-   没有检测依赖环的逻辑。
-   将任务更新为 `in_progress` 时，也没有强制检查它是否仍然被阻塞。

所以不要认为 TaskManager 已经实现了完整的 DAG Scheduler。

它更接近一个提供给 LLM 使用的轻量任务状态存储。

## 25. S3 的并发运行值得重点验证

`CoreApp` 在 S3 中允许同时跟踪多个 Run：

``` python
self._running_runs: set[asyncio.Task[None]]
```

但 Runner 使用共享 EventBus，并且每次运行都会创建一个
EventWriter，订阅到这个 EventBus。

当前 EventWriter 的 `handle()` 没有根据 `run_id` 过滤事件。

因此，当两个 Run 重叠执行时，值得测试：

-   一个 Run 的事件是否也被写入另一个 Run 的 `events.jsonl`。
-   多个 Run 的 TUI 展示是否符合预期。
-   CLI 是否会因为收到另一个 Run 的 `run.finished` 而提前结束。

尤其是 `cli/commands/run.py` 当前使用 `scope="global"`，并且回调中看到
`run.finished` 就设置完成事件，没有进一步按自己发起的 `run_id` 过滤。

这些是从当前代码结构推导出的并发边界问题，建议通过双客户端、双 Run
的集成测试验证，而不是仅凭单次运行判断。

## 26. Trace 的 payload 隐私

默认：

``` python
include_llm_payload = True
```

这可能导致：

-   用户目标进入 Trace。
-   对话历史进入 Trace。
-   模型工具参数进入 Trace。
-   模型响应文本进入 Trace。
-   工具事件的参数和输出进入 Event 层 Trace。

设置：

``` bash
KAMA_TRACE_INCLUDE_LLM_PAYLOAD=false
```

只会减少 LLM 层的完整 payload，并不会自动清除 IPC 和 Event 层中的内容。

生产环境中需要考虑日志脱敏、访问控制和保留周期。

## 27. EventWriter 订阅者生命周期

EventBus 当前提供 `subscribe()`，但没有对应的 `unsubscribe()`。

Runner 每次创建 EventWriter 都会注册一个 handler。Run
结束后文件会关闭，但该 handler 仍可能保留在 EventBus
的订阅列表中；关闭文件后的 handler 会直接返回。

长期运行、反复执行大量 Run
时，值得进一步检查订阅者是否需要生命周期管理。

## 28. Trace 不等于完整的请求重放

S3 的 Trace 主要用于观察和诊断：

-   记录请求。
-   记录响应。
-   记录事件。
-   查看时间线。

TUI 的 `--replay` 使用的是事件日志。

不要将"能够查看
Trace"理解为"可以完全恢复当时的模型状态并重新执行所有动作"。

------------------------------------------------------------------------

# 第八部分：学完 S3 后应该掌握的知识

## 29. 核心概念检查清单

-   [ ] 理解 ReAct 的 Plan → Act → Observe。
-   [ ] 理解模型如何通过 Tool Schema 发现工具。
-   [ ] 理解为什么任务工具也属于普通 Tool。
-   [ ] 理解 TaskManager 与 AgentLoop 的职责边界。
-   [ ] 理解 Task 的 pending、in_progress、completed。
-   [ ] 理解 blocked_by 的依赖维护逻辑。
-   [ ] 理解工具结果如何重新写入 messages。
-   [ ] 理解 EventBus、EventWriter、IpcEventBroadcaster 的关系。
-   [ ] 理解 TUI 如何根据 tool_use_id 关联工具调用开始和结束。
-   [ ] 理解 TraceRecord 的 layer、direction、kind。
-   [ ] 理解 IPC、Event、LLM 三层 Trace。
-   [ ] 理解 TracingProvider 为什么可以不修改 AgentLoop 就增加追踪。
-   [ ] 理解 TraceWriter 的队列和后台写入机制。
-   [ ] 理解 events.jsonl 与 daemon.jsonl 的区别。

## 30. 面试或复盘时可以这样讲 S3

S3 阶段我在已有 ReAct AgentLoop 的基础上增加了自主任务规划能力。

具体来说，我实现了 Task 数据模型和 TaskManager，通过
`task_create`、`task_update`、`task_list`、`task_get` 四个工具向 LLM
暴露任务管理能力。模型可以根据用户目标创建任务、维护任务状态和依赖关系，再结合工具执行结果持续调整下一步动作。

在执行可观测性方面，我引入了系统级 Trace，将追踪划分为 IPC、EventBus 和
LLM 三层。通过 TraceRecord 统一记录数据，通过 TraceWriter 的异步队列完成
JSONL 持久化，并通过 TracingProvider 包装原始 LLM Provider，在不侵入
AgentLoop 的情况下记录模型请求、响应和调用耗时。

同时，TUI 订阅 Core 推送的事件，实时展示模型 token、工具调用、工具结果和
Run 状态。

这使系统从一个能够调用工具的最小
Agent，进一步发展为一个具备任务规划能力、可观察执行过程、可进行系统级诊断的
Agent 运行时。

------------------------------------------------------------------------

## 31. 最后记住这张图

``` text
                 用户目标
                    │
                    ▼
                 AgentLoop
                    │
                    ▼
              LLM 做下一步决策
                    │
             ┌──────┴──────┐
             │             │
          task_*        普通工具
             │             │
             ▼             ▼
         TaskManager    invoke_tool
             │             │
             └──────┬──────┘
                    │
                    ▼
               工具执行结果
                    │
                    ▼
              写回 ExecutionContext
                    │
                    ▼
                再次调用 LLM
                    │
             ┌──────┴──────┐
             │             │
          继续执行       end_turn
             │             │
             ▼             ▼
          下一轮         Run 完成
```

与此同时，整个过程有两套观察机制：

``` text
EventBus
   ├── EventWriter       → events.jsonl
   ├── IpcEventBroadcaster → CLI / TUI
   └── Trace Event Handler → daemon.jsonl

TracingProvider
   └── LLM API Call / Response → daemon.jsonl

SocketServer / IpcEventBroadcaster
   └── IPC Request / Response / Push → daemon.jsonl
```

**一句话总结 S3：**

S3 的重点不是增加了几个任务工具，而是通过 LLM 驱动的任务状态管理，让
Agent 能够围绕复杂目标持续规划和执行；再通过事件流和三层
Trace，让这个执行过程从黑盒变得可观察、可分析、可排查。

------------------------------------------------------------------------

## 32. 源码参考

以下链接均指向 `stage/s3` 分支，避免误读后续 main 分支新增的 S4～S7
能力。

### Agent 主链路

-   [core/runner.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s3/src/kama_claude/core/runner.py)
-   [core/loop.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s3/src/kama_claude/core/loop.py)
-   [core/context.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s3/src/kama_claude/core/context.py)
-   [core/llm/provider.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s3/src/kama_claude/core/llm/provider.py)

### 任务系统

-   [core/task/model.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s3/src/kama_claude/core/task/model.py)
-   [core/task/manager.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s3/src/kama_claude/core/task/manager.py)
-   [task_create.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s3/src/kama_claude/core/tools/builtin/task_create.py)
-   [task_update.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s3/src/kama_claude/core/tools/builtin/task_update.py)
-   [task_list.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s3/src/kama_claude/core/tools/builtin/task_list.py)
-   [task_get.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s3/src/kama_claude/core/tools/builtin/task_get.py)

### Trace 与事件系统

-   [core/trace/record.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s3/src/kama_claude/core/trace/record.py)
-   [core/trace/writer.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s3/src/kama_claude/core/trace/writer.py)
-   [core/trace/provider.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s3/src/kama_claude/core/trace/provider.py)
-   [core/events/bus.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s3/src/kama_claude/core/events/bus.py)
-   [core/events/writer.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s3/src/kama_claude/core/events/writer.py)
-   [core/transport/socket_server.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s3/src/kama_claude/core/transport/socket_server.py)
-   [core/transport/ipc_broadcaster.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s3/src/kama_claude/core/transport/ipc_broadcaster.py)
-   [core/app.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s3/src/kama_claude/core/app.py)

### CLI 与 TUI

-   [cli/commands/run.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s3/src/kama_claude/cli/commands/run.py)
-   [cli/commands/trace.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s3/src/kama_claude/cli/commands/trace.py)
-   [tui/app.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s3/src/kama_claude/tui/app.py)

### S2 对照

-   [stage/s2 的
    runner.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s2/src/kama_claude/core/runner.py)
-   [stage/s2 的
    loop.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s2/src/kama_claude/core/loop.py)
-   [stage/s2 的
    app.py](https://github.com/youngyangyang04/KamaClaude/blob/stage/s2/src/kama_claude/core/app.py)
