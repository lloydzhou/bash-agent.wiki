# 计划与待办工作流

bash-agent 将长期计划和短期进度追踪分开。

这里有三个概念：

| 概念 | 文件 / 工具 | 作用 |
| --- | --- | --- |
| draft plan | `PLAN_DRAFT_FILE` | 可反复编辑、但不进入 prompt 的计划草稿 |
| locked plan | `PLAN_FILE` | 已确认并进入 system prompt 的计划 |
| todo checklist | `TodoWrite` | 当前执行进度 |

## 为什么需要草稿计划

写入 `PLAN_FILE` 会改变 system prompt。如果每一次规划修改都写入 `PLAN_FILE`，每次修改都会让 prompt cache 失效。

所以规划阶段先使用 `PLAN_DRAFT_FILE`。只有明确确认后，草稿才会移动到 `PLAN_FILE`：

```bash
store_plan_confirm() {
    [[ -n "$PLAN_DRAFT_FILE" && -s "$PLAN_DRAFT_FILE" ]] && {
        mv "$PLAN_DRAFT_FILE" "$PLAN_FILE"
        : > "$PLAN_DRAFT_FILE"
        return 0
    }
    return 1
}
```

## PlanConfirm

`PlanConfirm` 是一个明确的缓存边界。Bash 工具实现会先压缩上下文，再移动草稿：

```bash
tool_plan_confirm() {
    if store_plan_draft_has; then
        agent_compact_context plan_confirm
        store_plan_confirm
        printf 'Plan confirmed and locked in.'
    else
        printf 'Error: no plan draft found to confirm.'
    fi
}
```

顺序很重要：

```text
draft edits -> confirm -> compact -> locked plan -> execute
```

## 生命周期状态

可以用一个简化状态机理解：

```text
idle -> drafting -> revised -> confirmed -> executing -> cleared
```

关键转移：

- `REVISE`：持续编辑 `PLAN_DRAFT_FILE`
- `CONFIRM`：通过 `PlanConfirm` 把草稿锁定到 `PLAN_FILE`
- `CANCEL`：清空草稿并回到 idle
- `PlanClear`：执行完成后清除已锁定计划

## 常见失败模式

错误顺序（容易协议漂移）：

```text
edit draft -> start execution directly -> later confirm
```

正确顺序：

```text
edit draft -> confirm -> execute with todo tracking -> clear
```

保持这个顺序，可避免草稿内容与运行时有效计划分叉。

## TodoWrite

`TodoWrite` 负责追踪当前任务进度。它不是持久化计划。系统提示词中的指导要求模型在复杂多步骤任务中使用它，保持一个活动项，并在完成后及时更新。

这个拆分让 planning、execution tracking 和 prompt cache 行为保持分离。

## 下一章

[子代理运行时](ZH-Course-10-子Agent运行时) 解释子代理如何复用同一套运行时层级，并异步回传结果。
