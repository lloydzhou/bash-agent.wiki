# bash-agent Wiki

bash-agent is a multi-runtime AI coding agent runtime with aligned Bash, C, Go, and Rust implementations. This wiki collects the design notes behind its cache-aware context management and long-session behavior.

## Start Here

- [Cache-Aligned Summarization](Cache%E2%80%90Aligned-Summarization)  
  How summary requests preserve the normal prompt prefix so most compacted history is billed at cache-hit price.
- [Dynamic Compaction Decision: When to Compact and How Much to Keep](Dynamic-Compaction-Decision:-When-to-Compact-and-How-Much-to-Keep)  
  The DP economics model that decides whether to compact and how many recent conversation lines to retain.
- [Bash Tool Permission Mode](Bash-Tool-Permission-Mode)  
  How `BASH_AGENT_BASH_MODE` classifies Bash commands into system/external/network/workspace read-write-execute permissions.

## Core Ideas

- **Stable prompt prefix** keeps provider KV cache reuse high across long sessions.
- **Event-first architecture** writes `events.jsonl` as the source of truth, with display as a consumer.
- **Runtime parity** keeps Bash, C, Go, and Rust aligned on session, tool, compact, and display semantics.
- **Dynamic compaction** balances cache savings, cache miss cost, summary cost, information loss, and long-context quality.

## 中文文档

- [缓存对齐摘要](%E7%BC%93%E5%AD%98%E5%AF%B9%E9%BD%90%E6%91%98%E8%A6%81%EF%BC%88Cache%E2%80%90Aligned-Summarization%EF%BC%89)
- [动态压缩决策：何时压缩？保留多少？](%E5%8A%A8%E6%80%81%E5%8E%8B%E7%BC%A9%E5%86%B3%E7%AD%96%EF%BC%9A%E4%BD%95%E6%97%B6%E5%8E%8B%E7%BC%A9%EF%BC%9F%E4%BF%9D%E7%95%99%E5%A4%9A%E5%B0%91%EF%BC%9F)
- [Bash 工具权限模式（BASH_AGENT_BASH_MODE）](Bash-Tool-Permission-Mode%EF%BC%88BASH-AGENT-BASH-MODE%EF%BC%89)

## Project Links

- [Repository](https://github.com/lloydzhou/bash-agent)
- [Website](https://lloydzhou.github.io/bash-agent/)
- [Releases](https://github.com/lloydzhou/bash-agent/releases)
