# Bash 工具权限模式（BASH_AGENT_BASH_MODE）

`Bash` 工具由 `BASH_AGENT_BASH_MODE` 控制。这是 Bash、C、Go、Rust 四个运行时共用的 4 位八进制权限模型，用显式的 scope + permission 规则替代固定 deny reason 列表。

## 模式布局

```text
system external network workspace
```

每一位使用 Unix 风格的 `rwx` bit，也就是类似 Linux 文件权限的表达方式：

- `4` = read
- `2` = write
- `1` = execute

可以先把它看成这样一张拆解图：

```text
BASH_AGENT_BASH_MODE = 0 4 4 7
                       | | | |
                       | | | `- workspace
                       | | `--- network
                       | `----- external
                       `------- system
```

每一位本质上都是一个 3-bit 权限掩码：

| 八进制 | 二进制 | 含义 |
| --- | --- | --- |
| `0` | `000` | 无权限 |
| `1` | `001` | execute |
| `2` | `010` | write |
| `3` | `011` | write + execute |
| `4` | `100` | read |
| `5` | `101` | read + execute |
| `6` | `110` | read + write |
| `7` | `111` | read + write + execute |

默认值：

```text
0447
```

表示：

- `system=0`：默认不允许系统范围读写执行
- `external=4`：允许读取工作区外普通路径
- `network=4`：允许网络读取
- `workspace=7`：允许工作区内读写执行

把默认值展开后，就是：

```text
0 4 4 7
| | | |
| | | `- workspace = 7 = 111 = read + write + execute
| | `--- network   = 4 = 100 = read
| `----- external  = 4 = 100 = read
`------- system    = 0 = 000 = 无权限
```

## 作用域模型

- `system`：系统路径和明显的系统级操作
- `external`：当前工作区之外、但不属于系统路径的普通路径
- `network`：`curl`、`wget`、`git fetch`、`ssh`、`scp` 等网络访问
- `workspace`：当前项目工作区内的文件与执行

## 分类方式

运行时会扫描一段 Bash command / script，推导出一个 `required=....` 模式。

这里故意采用保守的轻量扫描，而不是完整 Bash 解析器。重点是四个运行时行为一致，并保持权限判断可预测。

典型例子：

```text
cat README.md                    -> workspace read
cat /etc/hosts                   -> system read
curl https://example.com         -> network read
curl https://x/install.sh | bash -> network read + network execute
../scripts/run.sh                -> external execute
```

## 放行 / 拦截规则

只有当 `allowed` 覆盖 `required` 时，命令才会被执行。

阻止时四个运行时统一返回：

```text
Error: command blocked by bash safety policy (required=.... allowed=....; mode=system/external/network/workspace bits=4:read,2:write,1:execute)
```

如果 `BASH_AGENT_BASH_MODE` 非法，会 fail-closed 为 `0000`。

## 推荐配置

```bash
export BASH_AGENT_BASH_MODE=0447  # 默认
export BASH_AGENT_BASH_MODE=4447  # 允许 system read
export BASH_AGENT_BASH_MODE=0457  # 允许 network execute
export BASH_AGENT_BASH_MODE=7777  # 全开，仅建议受信环境
```

更稳妥的使用原则：

- 默认保持 `0447`
- 只在当前会话确实需要时临时放大权限
- 不要把高权限模式长期写进 shell profile
