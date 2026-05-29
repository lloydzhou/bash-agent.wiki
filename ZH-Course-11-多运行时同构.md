# 多运行时同构

bash-agent 有四个运行时：

- Bash
- C
- Go
- Rust

Bash 运行时是参考实现。其他运行时不需要逐行复制实现细节，但必须在行为边界上保持一致。

## 必须对齐的内容

运行时一致性包括：

- system prompt bytes
- request body semantics
- OpenAI compatibility conversion
- event names and payloads
- `events.jsonl` ordering
- display semantics
- tool schema and tool result shape
- Bash permission classification
- compaction decisions
- stats fields
- interruption and error semantics

## 可以不同的地方

不同语言可以使用不同内部结构：

- C 使用显式 queue 和 struct
- Go 使用 channel 和 goroutine
- Rust 使用 enum 和 typed state
- Bash 使用 pipe、AWK 和 JSONL 文件

但层级仍然对应：

```text
CLI -> agent loop -> transport -> event parser -> display/store -> tools
```

Provider-specific 逻辑留在 transport 边界。Display-specific 逻辑留在 display 层。Tool execution 留在 dispatch 后面。

## 逻辑消息边界

Bash 使用 RESP-like 字节流，是因为层级之间通过 pipe 通信。C、Go、Rust 内部可以传 typed struct，但仍然保留同样的逻辑消息边界：

```text
text / thinking / tool call / tool result / usage / stop / error
```

这个边界让 replay、`stream-json`、display queue 和 tool execution 在不同运行时中保持一致，即使内部实现语言不同。

## 失败与中断语义

运行时一致性也包括失败形态：

- Ctrl+C 转成 `STOP interrupted`
- HTTP failure 发出 `ERROR` 并结束当前 turn
- 被截断的响应转成明确的 max-token error
- tool timeout 作为 tool result 返回 timeout 文本和非零状态
- provider stream 差异必须在进入 agent loop 前完成 normalize

## 课程总结

运行时从一个小 loop 开始，一层一层加入能力：

```text
input -> prompt -> transport -> events -> display/store -> tools -> loop
```

项目的主要约束，是让这些层足够清晰，使四个实现可以长期保持一致。
