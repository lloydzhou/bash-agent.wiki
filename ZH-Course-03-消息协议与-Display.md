# 消息协议与 Display

bash-agent 将模型事件和终端渲染分开。内部消息使用一个很小的 RESP-like frame，这样任意文本、JSON、多行 tool output 都可以安全地通过 pipe 传递。

```bash
util_write_msg() {
    local nfields=$# field byte_len _out="" _seg=""
    printf -v _out '*%s\r\n' "$nfields"
    for field in "$@"; do
        byte_len=$(LC_ALL=C printf '%s' "$field" | wc -c)
        byte_len=${byte_len//[[:space:]]/}
        printf -v _seg '$%s\r\n%s\r\n' "$byte_len" "$field"
        _out+="$_seg"
    done
    printf '%s' "$_out"
}
```

Display 侧读取同样的 frame：

```bash
display_stream() {
    while util_read_msg; do
        display_message
    done
}
```

## 为什么需要内部协议

Bash 运行时有清晰的层级，但 Bash 不能在层级之间传 typed struct。可移植的边界只有字节流：pipe、文件、stdout、stderr。

所以参考实现会在层级之间使用一个内部 RESP-like 协议：

```text
transport / parser / tools / agent loop
  -> RESP-like messages
  -> display / event handling
```

这个协议承载结构化消息：

```text
TEXT
THINKING
TOOL_CALL
TOOL_RESULT
USAGE
SUB_AGENT_RESULT
STOP
CONTEXT_UPDATE
ERROR
RETRY
```

RESP-like framing 是 length-prefixed。这个特性很重要，因为字段里可能包含：

- 多行 tool output
- JSON tool input
- 带换行的 text
- 任意 UTF-8 内容
- 空字段

这让 Bash 在只使用字节流的前提下，仍然拥有一个可靠的类 struct 边界。

## 为什么不直接 printf

如果每个子系统都直接 `printf`，很容易出现顺序问题：

- streaming text 和 tool output 交错
- sub-agent 结果覆盖提示符
- `stream-json` 仍然需要拿到事件行
- replay 应该复用 live execution 的 display 规则

消息协议给运行时提供了一个统一 display 边界。

## Human 输出和 Stream JSON

人类可读输出由 `display_message` 处理。机器可读输出在 event 层生成。

```bash
store_event_append() {
    [[ -n "${SESSION_EVENT_FILE:-}" ]] || return 0
    if util_is_stream_json; then
        printf '%s\n' "$1" | tee -a "$SESSION_EVENT_FILE"
    else
        printf '%s\n' "$1" >> "$SESSION_EVENT_FILE"
    fi
}
```

这意味着 `events.jsonl` 总是写入，`stream-json` 只是同一事件流的另一个输出目标。

## 下一章

[Session Store](ZH-Course-04-Session-Store) 解释持久化 session 状态如何组织。
