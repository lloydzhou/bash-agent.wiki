# 最小 Agent Loop

最小可用的 Agent loop 只有四步：

1. 接收用户输入
2. 写入 conversation 状态
3. 用累计 messages 调用模型
4. 流式输出 assistant 响应

在 bash-agent 里，这个核心逐步扩展成 `agent_loop`，但基本形状没有变。

## 最小形态

```bash
store_conv_add_user "$user_input"
messages="$(store_conv_get_messages)"
llm_call "$messages"
```

真实 loop 还会加入 retry、tool call、compact、stats、display event 和 stop handling。它们都是围绕同一个中心扩展：一个用户 turn 变成一次请求，响应要么是最终文本，要么是需要执行工具。

## CLI 到 Runtime

命令行入口只负责配置和输入来源选择，不拥有 agent 行为。

```bash
main() {
    parse_args "$@"
    util_find_awk_dir
    validate_config
    store_session_init
    util_load_tool_defs
    if [[ "$INTERACTIVE" == true ]]; then
        interactive_mode
    elif [[ -n "$USER_INPUT" || ! -t 0 ]]; then
        local input="$USER_INPUT"
        [[ -z "$input" ]] && input=$(cat)
        ( exec 5> "$INPUT_FIFO"; util_write_msg "USER_INPUT" "0" "$input" >&5 ) &
        agent_main_loop
    else
        INTERACTIVE=true
        interactive_mode
    fi
}
```

`--print` 会被解析成 `stream-json`：

```bash
--print) OUTPUT_FORMAT="stream-json"; shift ;;
```

这样运行时只有一条主路径。交互输入、命令行 prompt、stdin 输入和 `--print` 都通过同一个 message queue 和 agent loop 进入系统。

## 为什么先持久化用户输入

用户消息在模型调用之前写入：

```bash
store_conv_add_user() {
    local content; content=$(util_json_escape "$1")
    printf '{"role":"user","content":"%s"}\n' "$content" >> "$CONV_FILE"
}
```

这样 conversation 文件就是 session 的持久状态。即使后面的模型调用失败，用户 turn 仍然保留，session 可以从同一状态继续。

## Loop 的边界

Loop 的边界不是终端提示符，而是语义上的一轮：

```text
user input -> model request -> optional tools -> assistant result
```

交互模式、`--print`、sub-agent 结果注入都会驱动同一个 loop。输入来源不同，行为边界仍然一致。

## 下一章

[流式 Transport](ZH-Course-02-流式-Transport) 解释模型响应如何被流式读取并统一成内部事件。
