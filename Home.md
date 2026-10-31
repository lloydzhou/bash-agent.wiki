# bash-agent Wiki

bash-agent is a terminal agent runtime built from a small Bash reference implementation and kept aligned across Bash, C, Go, and Rust. The wiki is organized as a course first, with deeper design notes kept as reference material.

## Course

- [English Course](EN-Course-00-Overview)  
  Build an agent step by step, starting from a minimal Bash loop and ending with tools, sessions, sub-agents, compaction, and runtime parity.
  Extension chapter: [Internal Tool Scheduling and Minimal Round Trips](EN-Course-12-Internal-Tool-Scheduling-and-Minimal-Round-Trips), reducing model–tool round trips while preserving correctness and safety.

- [中文课程](ZH-Course-00-概览)  
  从一个最小 Bash Agent 循环开始，逐步加入流式响应、工具调用、会话存储、子 Agent、动态压缩和多运行时同构。
  延伸章节：[内部工具调度与最少交互轮次](ZH-Course-12-内部工具调度与最少交互轮次)，在正确性与安全性约束下减少模型—工具往返。

## Design Notes

These pages keep the stable design details behind specific subsystems. Existing URLs are preserved.

- [Cache-Aligned Summarization](Cache%E2%80%90Aligned-Summarization)
- [Dynamic Compaction Decision: When to Compact and How Much to Keep](Dynamic-Compaction-Decision:-When-to-Compact-and-How-Much-to-Keep)
- [Bash Tool Permission Mode](Bash-Tool-Permission-Mode)

## 中文设计笔记

- [缓存对齐摘要](%E7%BC%93%E5%AD%98%E5%AF%B9%E9%BD%90%E6%91%98%E8%A6%81%EF%BC%88Cache%E2%80%90Aligned-Summarization%EF%BC%89)
- [动态压缩决策：何时压缩？保留多少？](%E5%8A%A8%E6%80%81%E5%8E%8B%E7%BC%A9%E5%86%B3%E7%AD%96%EF%BC%9A%E4%BD%95%E6%97%B6%E5%8E%8B%E7%BC%A9%EF%BC%9F%E4%BF%9D%E7%95%99%E5%A4%9A%E5%B0%91%EF%BC%9F)
- [Bash 工具权限模式（BASH_AGENT_BASH_MODE）](Bash-Tool-Permission-Mode%EF%BC%88BASH-AGENT-BASH-MODE%EF%BC%89)

## Project Links

- [Repository](https://github.com/lloydzhou/bash-agent)
- [Website](https://lloydzhou.github.io/bash-agent/)
- [Releases](https://github.com/lloydzhou/bash-agent/releases)
