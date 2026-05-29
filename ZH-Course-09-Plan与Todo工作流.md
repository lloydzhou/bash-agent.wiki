# Plan 与 Todo 工作流

bash-agent 将长期 plan 和短期进度追踪分开。

这里有三个概念：

| 概念 | 文件 / Tool | 作用 |
| --- | --- | --- |
| draft plan | `PLAN_DRAFT_FILE` | 可反复编辑、但不进入 prompt 的规划草稿 |
| locked plan | `PLAN_FILE` | 已确认并进入 system prompt 的计划 |
| todo checklist | `TodoWrite` | 当前执行进度 |

## 为什么需要 Draft Plan

写入 `PLAN_FILE` 会改变 system prompt。如果每一次规划修改都写入 `PLAN_FILE`，每次修改都会让 prompt cache 失效。

所以规划阶段先使用 `PLAN_DRAFT_FILE`。只有用户明确确认后，草稿才会移动到 `PLAN_FILE`：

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

`PlanConfirm` 是一个明确的 cache boundary。Bash tool 实现会先 compact，再移动 draft：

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

## TodoWrite

`TodoWrite` 负责追踪当前任务进度。它不是 durable plan。System prompt guidance 要求模型在复杂多步骤任务中使用它，保持一个 active item，并在完成后及时更新。

这个拆分让 planning、execution tracking 和 prompt cache 行为保持分离。

## 下一章

[子 Agent 运行时](ZH-Course-10-子Agent运行时) 解释 child agent 如何复用同一套 runtime 层级，并异步回传结果。
