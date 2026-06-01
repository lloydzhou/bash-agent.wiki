# 课程概览

这套课程用“从零构建一个 Bash Agent”的方式解释 bash-agent。目标不是一次性讲完 `agent.sh` 的每一行，而是每一章只加入一个运行时能力，并把这个能力映射回真实实现。

## 阅读路径

1. [最小代理循环](ZH-Course-01-最小-Agent-Loop)
   接收用户输入，构造请求，调用模型，并输出助手文本。

2. [流式传输](ZH-Course-02-流式-Transport)
   读取提供方的流式响应，并统一文本、思考、使用量、工具调用和停止原因。

3. [消息协议与展示](ZH-Course-03-消息协议与-Display)
   将内部事件与人类渲染、`stream-json` 输出分开。

4. [会话存储](ZH-Course-04-Session-Store)
   将 conversation、events、stats、plan 和 summary 持久化为会话状态。

5. [系统提示词构建器](ZH-Course-05-System-Prompt-Builder)
   组合 instructions、skills、plans、summaries、环境元数据和工具说明。

6. [动态压缩与长会话](ZH-Course-06-动态压缩与长会话)
   通过缓存对齐摘要和动态压缩决策支撑长会话。

7. [工具调用](ZH-Course-07-Tool-Calling)
   将模型发出的工具请求转成分发调用，并持久化工具结果。

8. [Bash 工具权限模式](ZH-Course-08-Bash工具权限模式)
   用 `system/external/network/workspace` 作用域和 `read/write/execute` 权限位分类 shell 命令。

9. [计划与待办工作流](ZH-Course-09-Plan与Todo工作流)
   将草稿计划、锁定计划和进度追踪分开，避免规划过程不断让提示词缓存失效。

10. [子代理运行时](ZH-Course-10-子Agent运行时)
    将 SubAgent 视为受限的子运行时：运行同一套 agent loop，并异步报告结果。

11. [运行时一致性](ZH-Course-11-多运行时同构)
    让 Bash、C、Go、Rust 在行为边界上保持一致。

## 参考实现映射

Bash 运行时是参考实现。它的主要代码段和课程章节对应关系如下：

| `agent.sh` 部分 | 课程范围 |
| --- | --- |
| `util_*` | 消息分帧、转义、提示词片段 |
| `store_*` | 会话、事件、统计、计划、摘要 |
| `llm_*` | 传输层和提供方调用 |
| `tool_*` | 工具协议、分发、结果格式化 |
| `display_*` | 人类展示和流式事件 |
| `agent_*` | 提示词构建、循环控制、压缩、子代理 |
| `cli` | 配置和交互模式 |

## 现有设计笔记

课程按顺序引入概念。设计笔记保留更深入的子系统说明：

- [缓存对齐摘要](%E7%BC%93%E5%AD%98%E5%AF%B9%E9%BD%90%E6%91%98%E8%A6%81%EF%BC%88Cache%E2%80%90Aligned-Summarization%EF%BC%89)
- [动态压缩决策](%E5%8A%A8%E6%80%81%E5%8E%8B%E7%BC%A9%E5%86%B3%E7%AD%96%EF%BC%9A%E4%BD%95%E6%97%B6%E5%8E%8B%E7%BC%A9%EF%BC%9F%E4%BF%9D%E7%95%99%E5%A4%9A%E5%B0%91%EF%BC%9F)
- [Bash 工具权限模式](Bash-Tool-Permission-Mode%EF%BC%88BASH-AGENT-BASH-MODE%EF%BC%89)
