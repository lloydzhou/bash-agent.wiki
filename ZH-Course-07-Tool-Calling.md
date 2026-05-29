# Tool Calling

Tool calling 分三步：

1. 解析模型发出的 tool request
2. dispatch 到运行时实现
3. 将 tool result 写回 conversation

Dispatch table 保持直接：

```bash
tool_dispatch() {
    local name="$1"; shift
    case "$name" in
        Read)      tool_read "$@" ;;
        Write)     tool_write "$1" "$2" ;;
        Edit)      tool_edit "$@" ;;
        Bash)      tool_bash "$1" "$2" ;;
        Glob)      tool_glob "$1" "$2" ;;
        Grep)      tool_grep "$1" "$2" "$3" "$4" ;;
        TodoWrite) printf '%s' "$1" ;;
        PlanConfirm) tool_plan_confirm ;;
        PlanClear) tool_plan_clear ;;
        Skill)     tool_skill "$1" ;;
        WebSearch) tool_web_search "$1" ;;
        WebFetch)  tool_web_fetch "$1" ;;
        SubAgent)  tool_sub_agent "$1" "$2" "$3" ;;
    esac
}
```

## 参数提取

模型发送 JSON。运行时用 tool-specific parameter list 把每个已知 tool 转成位置参数：

```bash
tool_param_keys() {
    case "$1" in
        Read) printf 'path offset limit' ;;
        Write) printf 'path content' ;;
        Edit) printf 'path old_string new_string' ;;
        Bash) printf 'command timeout' ;;
        Glob) printf 'pattern path' ;;
        Grep) printf 'pattern path glob context' ;;
    esac
}
```

这样每个 tool 实现可以保持很小，不需要在内部重复理解 schema。

## Tool Schema 作为协议面

`tools.json` 不只是文档，它是所有运行时共享的 provider-facing 协议面。

```bash
util_load_tool_defs() {
    local tools_file script_dir
    script_dir="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
    tools_file="$script_dir/tools.json"
    [[ -f "$tools_file" ]] || util_die "Cannot find tools.json: $tools_file"
    TOOL_DEF_JSON=$(<"$tools_file")
}
```

Claude 请求可以直接发送这份 schema。OpenAI 请求会在 transport 边界把同一份 tool definitions 转成 `type=function` tools。

Agent loop 不应该知道底层 provider 使用了哪种格式。它只接收统一后的 `TOOL_CALL` message，并按 tool name dispatch。

## 结果格式化

Tool output 可能很长。运行时在返回模型前会截断长结果：

```bash
tool_format_result() {
    local output="$1" size marker marker_len tail_lines=5 tail_text tail_len head_len
    if (( ${#output} <= TOOL_RESULT_MAX_BYTES )); then
        printf '%s' "$output"
        return 0
    fi
    # 保留开头、截断标记和末尾若干行
}
```

关键规则是：assistant 的 `tool_use` 和后续 user 的 `tool_result` 必须在 conversation 里保持配对。

## 下一章

[Bash 工具权限模式](ZH-Course-08-Bash工具权限模式) 解释 shell tool 为什么需要单独的 policy 层。
