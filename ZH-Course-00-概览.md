# 课程概览

这套课程用“从零构建一个 Bash Agent”的方式解释 bash-agent。目标不是一次性讲完 `agent.sh` 的每一行，而是每一章只加入一个运行时能力，并把这个能力映射回真实实现。

## 阅读路径

1. [最小 Agent Loop](ZH-Course-01-最小-Agent-Loop)  
   接收用户输入，构造请求，调用模型，并输出 assistant 文本。

2. [流式 Transport](ZH-Course-02-流式-Transport)  
   读取 provider SSE stream，并统一 text、thinking、usage、tool call 和 stop reason。

3. [消息协议与 Display](ZH-Course-03-消息协议与-Display)  
   将内部事件、人类可读显示和 `stream-json` 输出分开。

4. [Session Store](ZH-Course-04-Session-Store)  
   将 conversation、events、stats、plan 和 summary 持久化为 session 状态。

5. [System Prompt Builder](ZH-Course-05-System-Prompt-Builder)  
   组合 instruction、skill、plan、summary、环境信息和工具说明。

6. [动态压缩与长会话](ZH-Course-06-动态压缩与长会话)  
   通过缓存对齐摘要和动态压缩决策支撑长 session。

7. [Tool Calling](ZH-Course-07-Tool-Calling)  
   将模型发出的 tool request 转成 dispatcher 调用，并持久化 tool result。

8. [Bash 工具权限模式](ZH-Course-08-Bash工具权限模式)  
   用 `system/external/network/workspace` 作用域和 `read/write/execute` 权限位分类 shell 命令。

9. [Plan 与 Todo 工作流](ZH-Course-09-Plan与Todo工作流)  
   将 plan draft、locked plan 和进度追踪分开，避免规划过程反复破坏 prompt cache。

10. [子 Agent 运行时](ZH-Course-10-子Agent运行时)  
    将 SubAgent 视为受限的 child runtime：运行同一套 agent loop，并异步回传结果。

11. [多运行时同构](ZH-Course-11-多运行时同构)  
    让 Bash、C、Go、Rust 在行为边界上保持一致。

## 参考实现地图

Bash 运行时是参考实现。它的主要代码段和课程章节对应关系如下：

| `agent.sh` 代码段 | 对应课程 |
| --- | --- |
| `util_*` | 消息帧、转义、prompt section |
| `store_*` | session、events、stats、plan、summary |
| `llm_*` | transport 与 provider 调用 |
| `tool_*` | tool schema、dispatch、result formatting |
| `display_*` | human display 与 stream events |
| `agent_*` | prompt 构造、循环控制、压缩、sub-agent |
| `cli` | 配置和交互模式 |

## 已有设计笔记

课程按顺序引入概念。设计笔记保留更深入的子系统说明：

- [缓存对齐摘要](%E7%BC%93%E5%AD%98%E5%AF%B9%E9%BD%90%E6%91%98%E8%A6%81%EF%BC%88Cache%E2%80%90Aligned-Summarization%EF%BC%89)
- [动态压缩决策](%E5%8A%A8%E6%80%81%E5%8E%8B%E7%BC%A9%E5%86%B3%E7%AD%96%EF%BC%9A%E4%BD%95%E6%97%B6%E5%8E%8B%E7%BC%A9%EF%BC%9F%E4%BF%9D%E7%95%99%E5%A4%9A%E5%B0%91%EF%BC%9F)
- [Bash 工具权限模式](Bash-Tool-Permission-Mode%EF%BC%88BASH-AGENT-BASH-MODE%EF%BC%89)
