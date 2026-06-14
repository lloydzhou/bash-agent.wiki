# 流式传输

Transport 层负责发送 provider 请求，并把流式响应转换成统一的内部消息流。

```bash
llm_call() {
    local messages="$1" max_tokens="${2:-$MAX_TOKENS}" use_thinking="${3:-$THINKING}" body system_prompt
    system_prompt=$(agent_build_prompt)
    # 字段顺序按字母序排列（对齐 Go/Rust 的 map 序列化）
    body="{\"max_tokens\":${max_tokens},\"messages\":${messages},\"model\":\"${MODEL}\""
    body+=",\"stream\":true"
    [[ -n "$system_prompt" ]] && body+=",\"system\":\"$(util_json_escape "$system_prompt")\""
    [[ -n "$TOOL_DEF_JSON" ]] && body+=",\"tools\":${TOOL_DEF_JSON}"
    body+="}"
    printf '%s' "$body" | util_body_convert | llm_stream_curl | sse_convert | sse_parse
}
```

关键设计是这条管线：

```text
Claude-shaped request
  -> provider body conversion
  -> HTTP stream
  -> provider SSE conversion
  -> internal SSE parser
  -> RESP-like runtime messages
```

## Provider 兼容边界

上层运行时使用 Claude 风格的内部语义：

- `system`
- `messages`
- `tools`
- `tool_use`
- `tool_result`

OpenAI Chat 兼容逻辑只放在 transport 边界：发送前把内部请求转成 OpenAI Chat body；接收时把 OpenAI delta 转回统一事件流。

这样 `agent_loop`、tool dispatch、display、store 都不需要理解 provider 细节。

Provider switch 在 loop 启动前配置：

```bash
case "$PROVIDER" in
    claude)
        util_body_convert() { cat; }
        sse_convert()  { cat; }
        ;;
    openai)
        util_body_convert() { util_awk_run -f "$AWK_DIR/json.awk" -f "$AWK_DIR/transport_openai_body.awk"; }
        sse_convert()  { util_awk_run -f "$AWK_DIR/json.awk" -f "$AWK_DIR/transport_openai_sse.awk"; }
        ;;
esac
```

转换之后，所有 provider 都进入同一个 parser：

```bash
sse_parse() {
    util_awk_run -v verbose="${VERBOSE:-false}" \
        -f "$AWK_DIR/json.awk" \
        -f "$AWK_DIR/protocol.awk" \
        -f "$AWK_DIR/todo_protocol.awk" \
        -f "$AWK_DIR/claude_sse.awk"
}
```

这让 OpenAI compatibility 成为边界问题，而不是 agent loop 问题。

## 为什么要 streaming

模型可能输出：

- text
- thinking
- usage
- tool call start
- tool input deltas
- stop reason
- error

运行时不应该等完整 JSON 响应结束才显示内容。text 和 thinking 可以立即展示；tool call 则需要累计到完整后再执行。

## AWK 作为 Parser 和 Compute Layer

Bash 运行时把较重的解析和计算放在 AWK 中：

- HTTP stream framing
- JSON extraction
- Claude/OpenAI SSE normalization
- tool protocol parsing
- event replay
- stats update
- compact DP decision
- terminal title formatting

这样 shell function 主要负责 orchestration，结构化文本处理交给 AWK。

## 下一章

[消息协议与展示](ZH-Course-03-消息协议与-Display) 解释内部消息如何渲染，而不把 transport 逻辑和终端输出混在一起。
