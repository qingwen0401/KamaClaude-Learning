# 上下文治理（Context Engineering）

摘要前对tool result的纯截断：
![[Pasted image 20261129155334.png]]
可添加：message条数只保留前三条和最近的47条、tool_result连续读10个文件，前七个大结果都可落盘删掉
## 1. S6 到底解决什么问题？

S4 让 Agent 拥有跨 Run 的对话历史，S5 让 Agent 能安全调用工具，但只要不断把历史和工具返回值交给 LLM，输入就会越来越长。S6 的目标是：在有限的模型上下文窗口内，尽可能保留对任务有价值的信息，同时控制输入规模并让占用率可观测。



### 1.1 先理解三个不同的上限

- **Context window**：模型一次请求可容纳的上下文规模，实际预算需要考虑输入及输出空间。
- **max_tokens**：本次 LLM 响应允许生成的最大 token 数；它不是模型上下文窗口大小。
- **max_steps**：一次 Agent Run 最多执行多少轮；它不是 token 限制。

假设每轮请求比上一轮多携带 2,000 tokens，经过 10 轮，单次请求新增历史可达到约 20,000 tokens。历史如果反复随请求发送，总输入量还会累计增长。Prompt caching 可以减少重复计算或费用，但不等于历史不占上下文窗口。

### 1.2 四个核心机制

| 机制                    | 解决的问题         | 是否需要额外 LLM 请求  | 信息损失               |
| --------------------- | ------------- | -------------- | ------------------ |
| context_pct           | 不知道窗口用了多少     | 否，复用 API usage | 无                  |
| truncate_tool_results | 旧工具输出过长       | 否              | 截掉长输出的尾部           |
| 自动 compact            | 当前 Run 历史过长   | 是              | 用摘要替代旧消息           |
| 手动 `/compact`         | 跨 Run 的历史越来越长 | 是              | 用摘要重写 thread，旧文件备份 |

**注意：S6 的自动压缩在实际应用配置中默认关闭。** 不要把 `AgentLoop` 构造函数的默认 0.80 误认为 daemon 默认启用 80% 自动压缩。

## 2. 源码地图：按调用关系读，而不是按目录顺序读

以下路径相对于 `src/kama_claude/`。这是关键阅读清单，不是完整 diff。

| 文件                          | S6 阅读重点                           |
| --------------------------- | --------------------------------- |
| `core/compact/budget.py`    | 新的历史工具输出截断逻辑                      |
| `core/compact/compactor.py` | 摘要生成、消息替换、摘要文件、事件                 |
| `core/llm/types.py`         | `UsageStats.context_pct`          |
| `core/llm/provider.py`      | 水位计算、流式重试、输出上限变化                  |
| `core/loop.py`              | 自动触发条件、不完整 tool call 的处理          |
| `core/runner.py`            | 注入 Compactor、配置，理解持久化边界           |
| `core/session/store.py`     | 历史读取截断、`write_compacted()`        |
| `core/session/manager.py`   | `compact()`、会话锁、持久化               |
| `core/config.py`            | `CompactionConfig`、环境变量           |
| `core/bus/commands.py`      | `SessionCompactCommand/Result`    |
| `core/bus/events.py`        | `ContextCompactedEvent`、usage 新字段 |
| `core/app.py`               | provider 注入、RPC 注册与 handler       |
| `tui/app.py`                | `/compact` 输入处理、水位条、压缩提示          |
| `core/tools/invocation.py`  | 回看 S5 工具安全边界（非 S6 主体）             |
| `core/context.py`           | 回看 S4 消息组织、system prompt（非 S6 主体） |

### 2.1 总体架构

```mermaid
flowchart TD
    UI[CLI / TUI] -->|session.send_message| Core[CoreApp / SocketServer]
    UI -->|session.compact| Core
    Core --> SM[SessionManager]
    SM --> Store[SessionStore / thread.jsonl]
    SM --> Runner[AgentRunner]
    Store -->|读历史时截断旧工具结果| Runner
    Runner --> Ctx[ExecutionContext]
    Runner --> Loop[AgentLoop]
    Loop --> P[LLMProvider]
    P -->|UsageStats.context_pct| Loop
    Loop --> I[invoke_tool]
    I --> Perm[PermissionManager]
    I --> Reg[ToolRegistry / TaskManager]
    I -->|tool_result| Ctx
    Loop -->|自动 compact| Comp[Compactor]
    SM -->|手动 compact_messages| Comp
    Comp --> P
    Comp -->|替换当前 messages| Ctx
    SM -->|手动压缩写回| Store
    P --> Bus[EventBus]
    I --> Bus
    Comp -->|自动压缩事件| Bus
    Bus -->|IPC event push| UI
    Bus --> Events[events.jsonl / trace]
```

图中最关键的两个方向：**数据流** 是 messages、tool_result、summary；**控制与观测流** 是 RPC、usage、权限事件、压缩事件。两者不要混淆。

## 3. 知识点一：Context 水位如何计算和显示？

### 3.1 Provider 是水位数据的源头

文件：[`core/llm/provider.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s6/src/kama_claude/core/llm/provider.py)、[`core/llm/types.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s6/src/kama_claude/core/llm/types.py)。

S5 已经从最终 API 响应读取 input、output、cache read、cache creation tokens 并发布 usage 事件。S6 在此基础上增加 `context_pct`：

```text
API final_message.usage
    → provider 计算 context_pct
    → UsageStats.context_pct → AgentLoop（决定是否压缩）
    → LlmUsageEvent.context_pct → EventBus → TUI（展示）
```

S6 源码采用的公式为：

```python
# 教学表达：与分支实现的计算含义一致
context_pct = input_tokens / context_window
```

源码内的 `_MODEL_CONTEXT_WINDOWS` 将列出的 Sonnet、Haiku、Opus 型号均设置为 200,000，未知型号也回退到 200,000。这是项目的静态估计值，不是对所有模型实际规格的承诺。

例如在该估算窗口下，input_tokens 为 150,000 时，显示 75%。`context_pct` 存储小数而非 0–100 的整数。`UsageStats` 以默认 0.0 保持旧的构造方式兼容，`LlmResponse.usage` 仍允许为 None，便于 mock provider 和旧调用方使用。

### 3.2 为什么要同时放进 Response 和 Event？

`AgentLoop` 需要拿到本轮结果才能做控制决策；TUI 则通过事件订阅了解状态，不需要也不应该访问 daemon 内存中的 `ExecutionContext`。这是 S2 事件驱动架构的直接复用。

`LlmUsageEvent` 仍然是 `llm.usage`，只增加字段。`ContextCompactedEvent` 是另一个新事件，包含 session_id、run_id、原始估算 token、摘要 token、时间戳。

TUI 的 `_render_ctx_bar()` 使用 20 格字符条，70% 起黄色，85% 起红色。显示阈值与自动压缩阈值是不同概念。压缩成功后 TUI 将 `_last_context_pct` 重置为 0，下一次实际 usage 才重新测量，因而 0 并非精确的新上下文用量。

### 3.3 源码局限：缓存 token 没有计入水位

Anthropic 的缓存用量需要与未缓存输入一起考虑。这个版本虽然读取了 cache read/create，却只用 `input_tokens` 做分子，因此可能显著低估窗口占用。

例如：未缓存输入 20,000、缓存读取 140,000、缓存创建 0。当前实现显示 10%，而更完整的输入估算为 80%。这会影响 TUI 和自动压缩。

建议改进（不是 S6 已有代码）：把三类输入 token 加起来，再除以正确的模型窗口，并为输出预留空间。仓库 [PR #18](https://github.com/youngyangyang04/KamaClaude/pull/18) 也指出了这一问题；该 PR 针对 main，不能直接视作已合入 S6 的修复。

## 4. 知识点二：工具结果截断（Tool Result Truncation）

文件：[`core/compact/budget.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s6/src/kama_claude/core/compact/budget.py)、[`core/session/store.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s6/src/kama_claude/core/session/store.py)。

### 4.1 为什么优先处理 tool_result？

工具可能返回整份源码、日志、命令输出。相比用户目标或模型决策，长工具输出往往只在局部有价值。保留全部历史的边际收益低，但会反复占据后续请求空间。

`truncate_tool_results()` 不使用 LLM，而是遍历 API 消息结构：

```python
# 教学伪代码
for message in messages:
    if message.role != 'user' or content_is_not_list(message):
        preserve(message)
        continue
    for block in message.content:
        if is_string_tool_result(block) and length(block.content) > limit:
            keep_prefix_and_add_omission_notice(block)
        else:
            preserve(block)
```

源码默认：超过 8,000 字符才截断，保留前 4,000 字符，并附省略提示。注意是 **字符**，不是 token，也不是 UTF-8 字节。恰好 8,000 字符不会截断；12,000 字符的结果会省去 8,000 字符正文，再增加提示文本。

### 4.2 必须保持 Anthropic 工具调用配对

```json
[
  {"role": "assistant", "content": [{"type": "tool_use", "id": "t1", "name": "read_file", "input": {"path": "demo.txt"}}]},
  {"role": "user", "content": [{"type": "tool_result", "tool_use_id": "t1", "content": "保留的前缀……"}]}
]
```

截断的是 result 的字符串内容，不是整个消息；`tool_use_id` 和 `is_error` 等元数据应保留。函数对改动的 block 和 user message 使用浅复制，避免直接改写输入结构；未改动的部分仍可能共享引用，因此它不是深拷贝 API。

### 4.3 截断实际发生在哪里？（重点）

在 S6 分支，明确的调用入口是 `SessionStore.read_messages()`：先读取 thread 并清理尾部孤立 tool_use，再对历史工具结果调用 `truncate_tool_results()`。因此主要发生在 **下一次 Run 加载历史时**，手动 compact 读取历史时也会经过它。

而当前 Run 的 `AgentLoop` 仍将 `invoke_tool()` 的 `result.content` 直接传给 `ExecutionContext.add_tool_result()`。它并未在每次工具执行后调用 budget 函数。

所以，不要误以为所有新工具结果进入下一轮 LLM 前已经被限制为 4,000 字符。当前 Run 若读出巨大文件，仍可能立即遇到窗口溢出。

```text
S5 安全执行工具
  ├─ ToolCallFinishedEvent.output → events.jsonl（工具返回的原始内容）
  └─ result.content → 当前 Run messages → thread.jsonl
                                         ↓ 下一次读取
                            truncate_tool_results()
                                         ↓
                                LLM 的历史消息视图
```

读取截断本身不覆写 thread 文件；但手动压缩会重写 thread，旧版另存备份。事件中的完整输出指工具实际返回的 content，不保证底层工具没有更早的长度限制。

### 4.4 配置接线的一个缺口

`CompactionConfig` 声明了 `tool_result_limit`、`tool_result_keep`，也提供环境变量解析。但已读取的 `SessionStore.read_messages()` 调用没有传入这两个配置值，而是使用 budget 模块默认参数。仅修改这两个环境变量，不应假定已能改变该路径的实际截断长度。可以在本地用 `git grep` 检查全部引用。

扩展思路：Runner 创建 context 前显式传入 budget；同时在新工具结果进入 messages 时应用同一预算策略。对于错误堆栈，考虑 head+tail 策略，而不是永远只保留头部。

## 5. 知识点三：Compactor 的摘要机制

文件：[`core/compact/compactor.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s6/src/kama_claude/core/compact/compactor.py)。

截断只减少单个工具结果长度，无法处理数百条正常长度的历史消息。因此需要语义压缩：把历史交给 LLM，生成能够接续任务的交接摘要。

### 5.1 两层接口的职责

| 接口 | 作用 | 是否修改上下文 |
| --- | --- | --- |
| `compact_messages(messages, provider, focus)` | 将历史转成文本并请求 LLM 生成摘要，返回 `CompactionResult` | 不修改传入列表 |
| `compact(context, provider, focus)` | 复用上面的摘要生成逻辑，替换当前 Run 的消息、写摘要文件、发布事件 | 是 |

虽然源码注释称 `compact_messages` 为纯函数式压缩，它仍然有外部 LLM 请求、日志等副作用；更准确的理解是“不修改原消息列表的计算接口”，而非数学意义上的纯函数。

### 5.2 `compact_messages()` 内部流水线

1. 将历史 content 的字符串长度求和再除以 4，得到粗略 token 估计。
2. `_messages_to_text()` 将角色、普通文字、tool_use 名称及参数、tool_result 内容转成单段可读文本。
3. 将历史和压缩提示组成新的 user 消息；如果 focus 非空，增加重点保留要求。
4. 使用已有 `LLMProvider.chat()` 执行独立摘要请求，不提供工具 schema；使用新的临时 EventBus，避免摘要生成的 token 混入正常聊天事件流。
5. LLM 调用异常或返回空摘要时返回 None；成功则形成 `CompactionResult`，记录摘要和两个 token 指标。

它复用 S1 的 Provider 抽象，不必重新实现一套 Anthropic API 访问代码。自动模式的 provider 可能仍有 TracingProvider 包装，因此 silent bus 并不意味着所有 trace 都消失。

### 5.3 摘要 Prompt 为什么不是简单的“总结对话”？

项目要求摘要表达六类接续信息：原目标、已完成工作、重要约束和发现、文件当前状态、剩余工作、关键精确数据。对于编程 Agent，忘掉一个文件路径、用户要求或尚未修复的错误就可能导致重复执行或破坏文件。

示例（自拟，不是源码 prompt）：

```markdown
## 目标
修复项目的 JSON 配置解析。
## 已完成
定位 config.py 中的校验函数；已添加错误输入测试。
## 约束
保持已有 CLI 参数兼容；用户尚未批准部署。
## 文件状态
config.py 未修改；tests/test_config.py 增加了失败用例。
## 剩余任务
修复校验逻辑，运行测试，向用户报告。
## 关键数据
失败场景：空字符串；异常类型：ValueError。
```

### 5.4 `compact()` 如何替换工作记忆？

成功后将 `context.messages` 整体替换成两条普通文本消息：user 角色承载摘要，assistant 角色承载简短的继续任务确认。然后尝试写入 `summary_<时间>.md`，再发布 `context.compacted`。

```text
压缩前：user goal → assistant tool_use → user tool_result → ...
压缩后：user(summary) → assistant(ack)
```

不再保留原来的结构化 tool 调用块，也不保留一段最近 N 轮的原文。这是有损的整段摘要，不是向量检索或无损压缩。`context.goal`、step、status、system prompt 的各层记忆并不会因为替换 messages 而自动被清除。工具执行的文件改动和 TaskManager 的外部任务状态也不会被回滚。

摘要文件写入失败会记录日志；内存压缩已经发生，不能认为写盘失败会自动恢复原消息。

### 5.5 token 数的含义与风险

`original_token_estimate` 采用字符数/4 的估算；`summary_tokens` 优先用摘要调用的 output_tokens，否则仍用字符数/4。两者不一定同一精度，不能据此精确计算金额。实现没有验证六段摘要结构是否齐全，也没有检查摘要是否真的比原历史更短；只要非空且调用未失败便可返回成功。过长历史还可能让摘要请求本身超出模型窗口。

另一个安全问题是：工具输出是数据，可能含有伪造的标签或提示。序列化后的文本进入摘要 LLM，仍需要防范 prompt injection、约束丢失、敏感值写入摘要等问题。工具权限管理不能替代这些防护。

## 6. 知识点四：自动 Compact 如何接入 S1 AgentLoop 和 S5？

对照 [`S5 loop.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s5/src/kama_claude/core/loop.py) 与 [`S6 loop.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s6/src/kama_claude/core/loop.py)。

### 6.1 新增依赖，但循环骨架没变

S5 的 loop 需要 provider、registry、bus、permission_manager、session_id。S6 增加可选 compactor 和 compact_threshold，Runner 负责创建和注入。这样 Loop 不负责决定文件保存目录，也不用直接初始化 LLM SDK。

一轮执行的顺序（简化）：

```mermaid
flowchart TD
    A[StepStartedEvent] --> B[provider.chat]
    B --> C[追加 assistant 内容和 tool_use]
    C --> D{stop_reason}
    D -->|tool_use| E[invoke_tool: S5 安全链路]
    E --> F[追加所有 tool_result]
    D -->|max_tokens 且有工具调用| G[补齐合成错误结果]
    D -->|end_turn 或其他| H[终止条件判断]
    F --> H
    G --> H
    H --> I{仍在运行且满足压缩条件?}
    I -->|是| J[Compactor.compact]
    I -->|否| K[StepFinishedEvent]
    J --> K
    K --> L{context.is_done?}
    L -->|否| A
    L -->|是| M[RunFinished]
```

### 6.2 自动触发的五个必要条件

在工具结果追加完、终止状态判断之后，源码要求同时满足：

- Run 尚未结束；
- 本轮 stop_reason 为 `tool_use`；
- compactor 已被注入；
- 阈值为正数，usage 存在；
- usage.context_pct 达到或超过阈值。

可以把它理解为“只有继续执行下一轮时，才有必要压缩已经闭合的工具调用历史”。如果本轮 `end_turn` 或超过 max_steps，就没有必要为当前 Run 再做一次额外摘要请求。

为什么不能在 tool_use 与 tool_result 中间压缩？因为模型消息协议要求结果和调用对应。如果切断其中一半，后续请求可能不合法。同时摘要也看不到工具实际执行结果。

**水位是上一笔 LLM 请求返回的 usage**；新加入的 assistant 内容和工具结果还没有进入那次统计。因此它不是当前 messages 精确的实时 token 计数。突发的大工具输出可能在阈值检测前就造成下一次请求超限。

自动 compaction 不另加 context.step；它属于该步中的辅助 LLM 调用，而不是另一次完整的 Agent 决策。摘要失败返回 None 时，原历史继续使用。

### 6.3 S5 安全工具链是如何保留的？

参照 [`core/tools/invocation.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s6/src/kama_claude/core/tools/invocation.py)：

```text
LLM 生成 tool_call
    → ToolRegistry 查找工具
    → Pydantic 参数验证
    → PermissionManager.check_and_wait
    → 允许才执行 tool.invoke（带 timeout）
    → 失败分类、可重试错误退避
    → ToolResult
    → ExecutionContext.add_tool_result
    → S6 自动压缩检查
```

S6 在工具执行链路之后处理结果的表示，不重新决定工具是否允许执行。即使摘要里写着某条命令曾获准，未来新调用仍然走 PermissionManager。已有持久化策略、权限规则、任务状态不应依赖 LLM 摘要来恢复。

## 7. 知识点五：`/compact` 手动压缩如何与 S4、S2、S3 对接？

这是 S6 最适合完整跟踪的端到端功能。从 TUI 输入一条指令，经过 IPC 到 daemon，再经过会话层、LLM、文件存储，最后回到界面。

### 7.1 完整调用链

```mermaid
sequenceDiagram
    actor U as 用户
    participant T as TUI
    participant C as CoreApp / SocketServer
    participant S as SessionManager
    participant F as SessionStore
    participant P as Compactor
    participant L as LLMProvider
    U->>T: /compact
    T->>C: session.compact(session_id, focus)
    C->>S: compact(sid, focus)
    S->>S: 检查会话锁与 provider
    S->>F: read_messages(sid)
    F-->>S: 清理并截断后的历史
    S->>P: compact_messages(history, provider, focus)
    P->>L: 摘要请求，无工具
    L-->>P: summary + usage
    P-->>S: CompactionResult
    S->>F: write_compacted(sid, summary + ack)
    F->>F: 备份旧 thread、写新 thread
    S-->>C: SessionCompactResult
    C-->>T: JSON-RPC result
    T-->>U: 压缩结果提示
```

### 7.2 TUI：为什么 `/compact` 不发给 Agent？

文件：[`tui/app.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s6/src/kama_claude/tui/app.py)，搜索 `on_chat_text_area_submitted` 与 `_do_compact`。

提交输入后先判断是否恰好等于 `/compact`，若是则清空输入，在连接存在、session 存在、Agent 不忙时启动异步 worker。普通文字才发 `session.send_message`。这样压缩是运行时管理命令，不需要模型识别用户意图、选择工具或执行权限审批。

`_do_compact()` 直接通过 SocketClient 发送 `session.compact`，收到结果后读取摘要 token、估计节省 token，并显示提示。RPC 支持 focus 字段，但这个版本 TUI 只识别精确的 `/compact`，并固定传入空 focus；不要假设 `/compact 保留某某内容` 已经可用。

### 7.3 IPC 与 CoreApp：复用 S0/S2 的协议

[`core/bus/commands.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s6/src/kama_claude/core/bus/commands.py) 中新增命令类型与结果模型。JSON-RPC 请求示例（教学构造）：

```json
{"jsonrpc":"2.0","id":"compact-1","method":"session.compact","params":{"session_id":"sess-demo","focus":"preserve file paths"}}
```

响应 result 包含 `summary_tokens` 和 `saved_tokens`。后者是原估算减去摘要 token 后取不小于零的值，不代表账单节省。

[`core/app.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s6/src/kama_claude/core/app.py) 在启动时创建 `compact_provider`，注入 SessionManager，并注册 `session.compact` 到 `_session_compact_handler`。handler 通过 Pydantic 解析参数，然后委托会话管理器，不承担摘要业务。

这是依赖注入与分层设计：TUI 不直接碰 LLM，SocketServer 不负责压缩算法，SessionManager 不负责界面。手动 provider 在 daemon 启动时创建，故 API key 的检查可能在启动阶段发生。

### 7.4 SessionManager：会话锁的重要性

[`core/session/manager.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s6/src/kama_claude/core/session/manager.py) 中，`send_message()` 和 `compact()` 都使用同一个 session 对应的 `asyncio.Lock`。若 Run 正在执行，则压缩会被拒绝，避免两个操作同时读写 thread。

手动 compact 先定位会话，再检查 busy 与 provider。持锁期间读取历史、请求摘要并重写 thread。错误分支包含 session busy、provider 不可用（-32020）、压缩失败（-32021）。不同 session 有独立锁，不等于整个 daemon 只能运行一个会话。

注意：TUI 的 `_busy` 是前端状态检查，后端 lock 才是关键的并发保护。TUI worker 不等于 Agent Run，手动压缩不会创建普通 run 或让模型执行任务工具。

### 7.5 SessionStore：如何真的减少下一次 Run 的历史？

`write_compacted()` 将原 `thread.jsonl` 改名为 `thread_<UTC时间>.jsonl.bak`，再写入由摘要和确认消息组成的新 thread。下次 `send_message()` 先追加新的用户消息；Runner 读取新 thread 时只会得到压缩后的历史和新输入。

例如：原来 24 条消息，手动 compact 后 2 条；下一轮用户提问后为 3 条初始消息（暂不计新产生的 assistant/tool 内容）。notes、runs 下的 events 等文件不在这个覆盖操作范围内。

## 8. 自动与手动 compact：一定要分清两条路径

| 对比项  | 自动                                              | 手动                                |
| ---- | ----------------------------------------------- | --------------------------------- |
| 触发时机 | 正在运行的 Agent Loop 的工具步骤末尾                        | 用户输入 `/compact`，会话空闲              |
| 调用入口 | `AgentLoop.run()`                               | `SessionManager.compact()`        |
| 摘要接口 | `Compactor.compact()`，内部调用 `compact_messages()` | 直接 `compact_messages()`           |
| 消息来源 | 当前 Run 的 `context.messages`                     | 从 thread 读取的历史                    |
| 内存修改 | 替换当前 context.messages                           | 无正在运行的 context 要修改                |
| 持久化  | 写独立 `summary_*.md`；现有 Runner 回写逻辑有缺口            | `write_compacted()` 重写 thread 并备份 |
| 前端提示 | `context.compacted` 事件                          | RPC 返回结果后直接展示                     |
| 默认状态 | daemon 配置关闭                                     | TUI 支持手动触发                        |

已取得的手动实现不调用 `Compactor.compact()`，所以不会走其 `_write_summary()` 和 `ContextCompactedEvent` 发布分支。这也解释了为什么手动压缩成功时 TUI 可以显示结果，却不能据此断言存在一个对应的独立 summary 文件或压缩事件。

### 8.1 一个非常值得学习的真实 bug：自动压缩与增量持久化

文件：[`core/runner.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s6/src/kama_claude/core/runner.py)。

S4/S5 原有设计：Runner 读取历史，记录 `prefill_len`，Run 结束后只把 `context.messages[prefill_len:]` 追加到 thread，以免重复写入历史。

这个逻辑隐含了一个不变式：本轮消息列表始终保留原历史作为前缀，只做 append。S6 自动 compact 将 messages 整体替换，破坏了这个不变式。

举例：原来历史长度为 10；压缩后变成摘要+确认两条；后来新增 final assistant 消息，总共 3 条。仍按旧索引从第 10 条切片，结果是空列表。于是新摘要和本轮最终回答都没有正确追加回 thread。摘要文件虽存在，但下一轮读取 thread 并不会自动加载该文件。

仓库 [PR #13](https://github.com/youngyangyang04/KamaClaude/pull/13) 针对 stage/s6 提出了修复。思路是记录 context 是否发生过成功压缩：如果未压缩，继续增量追加；若压缩过，则完整持久化重构后的历史。

```python
# 教学版修复方向（不是所读 S6 现有代码）
if context.compacted:
    store.write_compacted(session.id, context.messages)
else:
    store.append_messages(session.id, context.messages[prefill_len:], run_id)
```

`compacted` 需要在成功替换 messages 时才设置；失败压缩不能错误触发覆盖。更成熟的实现还要考虑原始记录、run_id 元数据、原子文件替换与崩溃恢复。不能只改切片为从零开始追加，否则旧历史会重复堆积。

这体现了工程中的一个重要原则：新增一个会修改共享状态的模块时，必须重新检查所有依赖旧状态形态的调用方。

## 9. S6 额外新增：流式可靠性与消息协议修复

这些不是上下文压缩本身，但对照 S5/S6 源码可见确实发生了变化。

### 9.1 `AnthropicProvider.chat()` 流式网络重试

对照 [`S5 provider.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s5/src/kama_claude/core/llm/provider.py) 与 S6 provider。

| 项目 | S5 | S6 |
| --- | --- | --- |
| max_tokens | 4096 | 8192 |
| 流式请求 | 一次 | 针对特定 httpx 网络异常最多 3 次尝试 |
| 退避 | 无显式 stream retry | 等待 1 秒、2 秒后重试；第三次失败抛出 |
| 事件 | 每个 token 推送 | 仅首次尝试推送 token 事件，避免重复显示 |
| context_pct | 无 | 新增 |

S6 处理的网络异常类型是 `RemoteProtocolError`、`ReadError`、`ConnectError`。这是额外的 provider 层重试，不代表所有 API 错误均可重试，也不应与 SDK 自带重试次数混为一谈。源码中 backoff 元组虽有第三项 4 秒，但最后一次失败直接抛出，因此实际显式等待只用前两项。

S5 重试的是 tool.invoke：重试可能涉及外部副作用；S6 重试的是模型生成请求：它不是重新执行工具。模型请求成功后，Loop 才依据最终 tool_calls 执行工具。

一个权衡：首次尝试中途断流时，界面可能只收到部分 token；重试的最终文本仍会被收集并返回给 Loop，但后续尝试不再推送 token，故 TUI 显示可能不完整。可通过重置流式块并重放成功结果改进。

### 9.2 `stop_reason == max_tokens` 为什么要补 synthetic tool_result？

S6 的 Loop 对已经解析到 tool_calls、但输出因 max_tokens 截断的情况，不直接执行可能不完整的调用，而是按对应 ID 补入合成错误结果，提示模型拆小任务后重试。这避免产生未配对的 tool_use，也避免把不完整参数直接执行。

这与 S4 的 `_trim_orphan_tool_use()` 是互补的：前者在当前 Run 尽量保持消息配对；后者在读取持久化历史时修复尾部不完整的调用序列。二者不等于对全部历史进行了完整协议验证。

此外，S6 在 Loop/Runner 增加异常日志，便于分析失败原因。日志本身不改变 Agent 的规划逻辑。

## 10. 配置与可观察性：如何亲手验证

### 10.1 配置

[`core/config.py`](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s6/src/kama_claude/core/config.py) 中的默认值：

```toml
[compaction]
auto_threshold = 0.0
tool_result_limit = 8000
tool_result_keep = 4000
```

| 环境变量 | 含义 |
| --- | --- |
| `KAMA_COMPACT_THRESHOLD` | 自动压缩阈值，0–1；0 禁用 |
| `KAMA_COMPACT_TOOL_LIMIT` | 解析为工具结果截断阈值 |
| `KAMA_COMPACT_TOOL_KEEP` | 解析为保留前缀长度 |

后两项存在前述接线缺口。`AgentLoop.__init__` 的默认 threshold 为 0.80，但 `AgentRunner` 显式传 config 中的 0.0，故默认不会自动压缩。

### 10.2 本地启动实验：先手动后自动

建议用独立测试会话，不要用你重要的工作会话测试自动压缩缺陷，也不要将真实密钥放入会话、工具输出或分享的日志中。

```bash
# 项目根目录，先保证现有改动已提交或另存
git switch stage/s6
uv sync
# 如尚无 .env，复制 .env.example 并配置 ANTHROPIC_API_KEY
# 终端 A
uv run kama-core
# 终端 B
uv run kama ping
uv run kama-tui
```

实验 A：TUI 输入几轮消息，包含明确约束、读取文件请求和剩余任务；等当前 Run 完成后单独输入 `/compact`。对比 thread 旧备份与新文件，继续询问约束和任务状态，观察是否继承。

实验 B：结束旧 daemon，用低阈值启动测试 daemon：

```bash
KAMA_COMPACT_THRESHOLD=0.001 uv run kama-core
```

0.001 是便于观察的人工测试值，并非生产推荐配置；如果 API 用量仍不足或没有 tool_use，可能不触发。发起一个需要工具执行、且需要至少下一轮 LLM 的任务；查看水位、`context.compacted` 以及摘要文件。再发下一轮请求检查 thread 是否正确保存，重点观察第 8 节缺陷。

### 10.3 磁盘数据与事件

典型会话目录（有些文件仅在相应功能触发时生成）：

```text
~/.kama/sessions/<session_id>/
    meta.json
    thread.jsonl
    thread_<timestamp>.jsonl.bak  # 手动压缩备份
    notes.md
    summary_<timestamp>.md       # 自动压缩尝试写入
    runs/<run_id>/
        events.jsonl
        .tasks/                  # 任务管理使用
```

```bash
find ~/.kama/sessions -type f \( -name 'thread*.jsonl*' -o -name 'summary_*.md' -o -name 'events.jsonl' \)
# 需要 jq；将 <session_id>、<run_id> 替换为实际 ID
jq -c 'select(.type == "llm.usage" or .type == "context.compacted")' \
  ~/.kama/sessions/<session_id>/runs/<run_id>/events.jsonl
```

Trace 可帮助定位 IPC 命令、事件与模型请求，默认文件配置为 `~/.kama/traces/daemon.jsonl`。日志可能保存敏感内容；仅在可信环境查看，分享前脱敏。

## 11. 自己复现的单元测试与源码 diff

### 11.1 本地确定真正的新增文件与修改文件

```bash
git fetch origin
git rev-parse stage/s6
git diff --name-status origin/stage/s5 origin/stage/s6
git diff --stat origin/stage/s5 origin/stage/s6
git diff origin/stage/s5 origin/stage/s6 -- src/kama_claude/core/loop.py
git diff origin/stage/s4 origin/stage/s6 -- src/kama_claude/core
# 精确定位新增能力接线
git grep -n -E 'truncate_tool_results|tool_result_limit|compact_threshold|context_pct|write_compacted|session.compact' origin/stage/s6 -- src tests
```

如本地已有 stage/s5、stage/s6 引用，可用本地名代替 origin/...。如果仓库有同名分支与 tag，使用 `refs/remotes/origin/stage/s6` 明确指定。

### 11.2 建议测试用例（学习任务，不声称是仓库已存在的测试名）

| 用例 | 应关注的行为 |
| --- | --- |
| tool_result 长度 8000 | 不截断 |
| tool_result 长度 8001 | 保留 4000 字符及省略说明 |
| 普通 user 文本很长 | budget 不截断普通文字 |
| tool_result 带 is_error | 截断仍保留 ID 与错误标志 |
| compact LLM 抛异常或返回空 | 原 context.messages 保留 |
| usage=None 或 threshold=0 | 不触发自动压缩 |
| context_pct 恰好等于 threshold 且 tool_use | 在 Run 继续时触发 |
| end_turn 或 max_steps | 不做自动压缩 |
| manual compact 成功 | thread 变两条、旧文件备份 |
| manual compact 时 session busy | 拒绝重写，避免竞态 |
| 自动 compact 后 Run 结束 | 检查摘要和新消息是否正确持久化（预期可复现缺陷） |
| cache tokens 很大 | 检查真实输入占用与当前水位差异 |

优先 mock `LLMProvider` 返回可控 `LlmResponse`，用临时路径验证 SessionStore，不必每次真实调用模型。

下面是可单独尝试的简单测试（自拟，未在仓库执行）：

```python
from kama_claude.core.compact.budget import truncate_tool_results


def test_budget_preserves_tool_result_metadata():
    original = [{"role": "user", "content": [{
        "type": "tool_result", "tool_use_id": "t1",
        "content": "x" * 9000, "is_error": True,
    }]}]
    shortened = truncate_tool_results(original)
    block = shortened[0]["content"][0]
    assert block["tool_use_id"] == "t1"
    assert block["is_error"] is True
    assert len(block["content"]) < 9000
    assert len(original[0]["content"][0]["content"]) == 9000
```

```bash
# 先搜索仓库中实际测试文件，再选择执行
find tests -type f | grep -E 'compact|budget|loop|provider|session|tui'
uv run pytest tests/unit -v
uv run pytest tests/unit -k 'compact or budget' -v
```

## 12. 推荐阅读顺序与面试复盘

第一遍（机制）：先读 budget.py → compactor.py，搞清楚截断与摘要是两件事。第二遍（自动链路）：provider.py → types.py → loop.py → runner.py，追踪使用率如何成为压缩条件。第三遍（手动链路）：tui/app.py → core/app.py → session/manager.py → session/store.py，理解压缩如何真正影响下次 Run。第四遍（工程审查）：读两个 PR、复现持久化与缓存占用问题，并尝试补测试。

### 自测问答

**Q1：S4 已有 notes，为什么 S6 还需要 compact？**  
notes 是主动保存的持久事实；compact 是把正在增长的对话历史转成更短的工作记忆。notes 本身不会移除历史中的 tool_result。

**Q2：为什么不直接把 messages 列表裁成最后十条？**  
可能丢掉目标、约束与工具调用配对。摘要保留任务状态，仍需注意有损性。

**Q3：为什么将压缩器设计成独立模块？**  
同一摘要生成逻辑服务当前 Run 和会话历史，复用 provider，方便测试；调用者决定状态和持久化副作用。

**Q4：为什么自动和手动压缩的持久化不一样？**  
自动在内存 Run 状态上执行，手动操作的是磁盘 thread；原版 Runner 的增量写入假设在自动重构后失效。

**Q5：为什么不用 PermissionManager 控制 compact？**  
它是内部上下文管理逻辑，不是模型请求执行的外部工具。后续真实工具调用仍必须通过 S5 的权限链。摘要数据的授权与隐私保护是另一条安全边界。

**Q6：如何改造成更健壮的 Context Engineering？**  
先修正 token 计算和自动持久化；再在每次新工具结果写入前执行预算限制，增加 preflight token 计数、保留最近完整工具调用轮次、摘要效果验证及原子写入。根据日志验证改进，而不是仅调低压缩阈值。

## 13. 最后记住这张关系图

```text
S1：让 Agent 会行动
S2：让 Agent 行动可观察
S3：让 Agent 会组织任务
S4：让 Agent 能跨轮记住历史
S5：让 Agent 在安全边界内执行工具
S6：让 Agent 在有限窗口中管理历史、继续行动

S6 不推倒 S1-S5：
    Provider 增加测量与重试
    Loop 增加安全时点的压缩检查
    Store 增加历史裁剪与重写
    Runner / CoreApp 负责依赖注入
    TUI / EventBus / IPC 负责触发与反馈
```

## 附录：源码索引与核验边界

- [项目阶段总览（README）](https://github.com/youngyangyang04/KamaClaude)
- [S5 loop](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s5/src/kama_claude/core/loop.py)、[S5 provider](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s5/src/kama_claude/core/llm/provider.py)、[S5 store](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s5/src/kama_claude/core/session/store.py)
- [S6 budget](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s6/src/kama_claude/core/compact/budget.py)、[compactor](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s6/src/kama_claude/core/compact/compactor.py)、[context](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s6/src/kama_claude/core/context.py)
- [S6 loop](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s6/src/kama_claude/core/loop.py)、[runner](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s6/src/kama_claude/core/runner.py)、[provider](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s6/src/kama_claude/core/llm/provider.py)
- [S6 session manager](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s6/src/kama_claude/core/session/manager.py)、[store](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s6/src/kama_claude/core/session/store.py)、[config](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s6/src/kama_claude/core/config.py)
- [S6 commands](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s6/src/kama_claude/core/bus/commands.py)、[events](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s6/src/kama_claude/core/bus/events.py)、[CoreApp](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s6/src/kama_claude/core/app.py)、[TUI](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s6/src/kama_claude/tui/app.py)
- [PR #13：自动压缩持久化与 Rich markup 转义](https://github.com/youngyangyang04/KamaClaude/pull/13)、[PR #18：cache tokens 水位计算](https://github.com/youngyangyang04/KamaClaude/pull/18)
- [S6 RUNBOOK](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s6/RUNBOOK.md)、[pyproject.toml](https://raw.githubusercontent.com/youngyangyang04/KamaClaude/stage/s6/pyproject.toml)

说明：PR 是额外核验和改进参考，不代表已合入学习分支。实际分支可能更新，应以本地 commit 和 diff 为最终依据。本文没有对整个 S1–S4 分支逐文件核验，而是按项目官方阶段说明与 S5/S6 实际核心文件对照确定学习边界。
