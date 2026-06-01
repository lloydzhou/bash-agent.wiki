# Bash 工具权限模式

`Bash` 是权限最大的工具，所以执行前需要分类。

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
| | | `- workspace = 读 + 写 + 执行
| | `--- network   = 读
| `----- external  = 读
`------- system    = 无权限
```

## Scanner 形态

scanner 会把命令转换成 `required=....`：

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

然后 `tool_bash_mode_allows` 判断允许掩码是否覆盖所需掩码。

## 分类示例

在默认模式（`0447`）下，常见命令大致如下：

| 命令 | 所需作用域/权限（简化） | 默认决策 |
| --- | --- | --- |
| `cat README.md` | workspace 读 | 允许 |
| `echo hi > out.txt` | workspace 写 | 允许 |
| `chmod +x script.sh` | workspace 执行/写 | 允许 |
| `curl https://example.com` | network 读 | 允许 |
| `git status` | workspace 读 | 允许 |
| `ssh host` | network 执行模式 | 拒绝 |
| `rm -rf /tmp/x` | workspace 写 | 允许 |
| `rm -rf /etc/hosts` | system 写 | 拒绝 |
| `sudo apt install ...` | system 写/执行 | 拒绝 |
| `launchctl unload ...` | system 控制 | 拒绝 |

实际分类器是保守实现且受规则细节影响；此表用于建立心智模型与评审。

## 设计边界

这不是完整的 Bash parser，而是保守的轻量 scanner。它识别常见路径、重定向、网络命令、执行模式和危险系统操作。

关键不在于静态分析覆盖 Bash 语法全集，而在于四个运行时对同一命令给出相同分类，并返回相同的 block message。

更深入细节见 [Bash 工具权限模式](Bash-Tool-Permission-Mode)。

## 下一章

[计划与待办工作流](ZH-Course-09-Plan与Todo工作流) 解释在引入子代理运行时前，规划和进度追踪如何建模。
