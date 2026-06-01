# 子代理运行时

SubAgent 不只是一个输出型工具。它会启动一个受限的子运行时，并复用父 Agent 的主要层级：

```text
child session
  -> agent loop
  -> prompt builder
  -> transport
  -> tools
  -> store/events/stats
```

限制是刻意设计的：子运行时会限制嵌套委派能力，避免递归 fan-out 失控。

该工具会启动一个子代理会话：

```bash
tool_sub_agent() {
    local prompt="$1" description="$2" fork="${3:-false}" sub_session_id child_dir parent_dir
    sub_session_id="sub_$(util_new_session_id)"
    parent_dir="$(dirname "$CONV_FILE")"
    child_dir="$(dirname "$parent_dir")/$sub_session_id"
    # child loop 在后台运行，并通过 input FIFO 回传结果
}
```

## 隔离与 Fork 模式

有两种模式：

- 默认：一个新的独立 child session
- fork：在运行前把父上下文复制到 child session

当子任务需要父会话上下文时使用 fork。独立调查类任务更适合默认模式。

## 结果注入

Child 不作为普通同步 tool result 返回。它会向父 input queue 发送结构化结果：

```text
AGENT_RESULT <session_id> <status> <text> <in> <out> <cache_read> <cache_creation> <requests>
```

父 Agent 记录 `sub_agent_result` 事件，并启动下一轮模型调用，让 assistant 解释和处理 child result。

这也是为什么 SubAgent 放在课程后段：它把 session store、prompt 构建、transport、tools、display events 和 stats 组合成了第二个运行时实例。

## 异步时序（最小版）

```text
parent tool call
  -> child launched (background)
  -> parent continues
  -> child finishes and emits AGENT_RESULT
  -> parent appends sub_agent_result event
  -> parent triggers next model turn
```

这解释了为什么结果会延迟到达，以及为什么模型必须按 `session_id` 匹配消息。

## 失败处理

常见状态包括 success 与 failed。失败时：

- result text 可能为空或不完整
- token 计数仍可能存在
- 父侧不能假设已自动重试

处理原则：把 child 输出视为外部异步信号，再决定继续、重试，或改用更细粒度任务拆分。

## 下一章

[运行时一致性](ZH-Course-11-多运行时同构) 说明 Bash、C、Go、Rust 如何保持同一行为边界。
