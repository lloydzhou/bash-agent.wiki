# Bash 工具权限模式

`Bash` 是权限最大的 tool，所以执行前需要分类。

策略使用四个作用域：

```text
system external network workspace
```

每一位使用 `rwx` 权限位：

```text
4 = read
2 = write
1 = execute
```

默认值：

```text
0 4 4 7
| | | |
| | | `- workspace = read + write + execute
| | `--- network   = read
| `----- external  = read
`------- system    = 无权限
```

## Scanner 形态

Scanner 会把命令转换成 `required=....`：

```bash
tool_classify_bash_required_mode() {
    local cmd="$1" lowered
    TOOL_BASH_REQUIRED_MASK=0
    lowered=$(printf '%s' "$cmd" | tr '[:upper:]' '[:lower:]')
    tool_bash_scan_script "$lowered"
    (( TOOL_BASH_REQUIRED_MASK == 0 )) && tool_bash_add_mode 1 4
    printf -v TOOL_BASH_REQUIRED_MODE '%04o' "$TOOL_BASH_REQUIRED_MASK"
}
```

之后 `tool_bash_mode_allows` 判断 allowed mask 是否覆盖 required mask。

## 设计边界

这不是完整 Bash parser，而是保守的轻量 scanner。它识别常见路径、重定向、网络命令、执行模式和危险系统操作。

关键不在于静态分析覆盖 Bash 语法全集，而在于四个运行时对同一命令给出相同分类，并返回相同的 block message。

更深入的说明见 [Bash 工具权限模式](Bash-Tool-Permission-Mode%EF%BC%88BASH-AGENT-BASH-MODE%EF%BC%89)。

## 下一章

[Plan 与 Todo 工作流](ZH-Course-09-Plan与Todo工作流) 解释在引入 child agent runtime 前，规划和进度追踪如何建模。
