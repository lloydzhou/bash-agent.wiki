# 子 Agent 运行时

SubAgent 不只是一个产生普通输出的 tool。它会启动一个受限的 child agent runtime，并复用和父 Agent 相同的主要层级：

```text
child session
  -> agent loop
  -> prompt builder
  -> transport
  -> tools
  -> store/events/stats
```

“受限”是刻意设计的：child runtime 会限制嵌套委派能力，避免递归 fan-out 失控。

Tool 会启动一个子 agent session：

```bash
tool_sub_agent() {
    local prompt="$1" description="$2" fork="${3:-false}" sub_session_id child_dir parent_dir
    sub_session_id="sub_$(util_new_session_id)"
    parent_dir="$(dirname "$CONV_FILE")"
    child_dir="$(dirname "$parent_dir")/$sub_session_id"
    # child loop 在后台运行，并通过 input FIFO 回传结果
}
```

## Isolation 与 Fork Mode

有两种模式：

- 默认：新的独立 child session
- fork：运行前复制父 session 的部分上下文

当子任务需要父会话上下文时使用 fork。独立调查类任务更适合默认模式。

## 结果注入

Child 不作为普通同步 tool result 返回。它会向父 input queue 发送结构化结果：

```text
AGENT_RESULT <session_id> <status> <text> <in> <out> <cache_read> <cache_creation> <requests>
```

父 Agent 记录 `sub_agent_result` 事件，并启动下一轮模型调用，让 assistant 解释和处理 child result。

这也是 SubAgent 被放在课程后半部分的原因：它把 session store、prompt construction、transport、tools、display events 和 stats 组合成第二个 runtime instance。

## 下一章

[多运行时同构](ZH-Course-11-多运行时同构) 会在课程最后说明 Bash、C、Go、Rust 如何保持同一行为边界。
