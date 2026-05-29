# Course Overview

This course explains bash-agent by rebuilding its architecture from a small Bash agent loop. The goal is not to teach every line of `agent.sh` at once. Each chapter adds one runtime capability and connects it back to the implementation.

## Reading Path

1. [Minimal Agent Loop](EN-Course-01-Minimal-Agent-Loop)  
   Accept user input, build a request, call the model, and print assistant text.

2. [Streaming Transport](EN-Course-02-Streaming-Transport)  
   Read provider SSE streams and normalize text, thinking, usage, tool calls, and stop reasons.

3. [Message Protocol and Display](EN-Course-03-Message-Protocol-and-Display)  
   Separate internal events from human rendering and `stream-json` output.

4. [Session Store](EN-Course-04-Session-Store)  
   Persist conversation, events, stats, plans, and summaries as durable session state.

5. [System Prompt Builder](EN-Course-05-System-Prompt-Builder)  
   Compose instructions, skills, plans, summaries, environment metadata, and tool guidance.

6. [Compaction and Long Sessions](EN-Course-06-Compaction-and-Long-Sessions)  
   Keep long sessions usable with cache-aligned summarization and dynamic compaction decisions.

7. [Tool Calling](EN-Course-07-Tool-Calling)  
   Convert model tool requests into dispatcher calls and persist tool results.

8. [Bash Tool Permission Mode](EN-Course-08-Bash-Tool-Permission-Mode)  
   Classify shell commands with `system/external/network/workspace` scopes and `read/write/execute` bits.

9. [Plan and Todo Workflow](EN-Course-09-Plan-and-Todo-Workflow)  
   Separate draft plans, locked plans, and progress tracking so planning does not constantly invalidate the prompt cache.

10. [Sub-Agent Runtime](EN-Course-10-Sub-Agent-Runtime)  
    Treat sub-agents as restricted child runtime instances that run the same agent loop and report results asynchronously.

11. [Runtime Parity](EN-Course-11-Runtime-Parity)  
    Keep Bash, C, Go, and Rust implementations aligned at the behavioral boundary.

## Reference Implementation Map

The Bash runtime is the reference implementation. Its major sections map directly to the course:

| `agent.sh` Section | Course Area |
| --- | --- |
| `util_*` | message framing, escaping, prompt sections |
| `store_*` | sessions, events, stats, plans, summaries |
| `llm_*` | transport and provider calls |
| `tool_*` | tool schema, dispatch, result formatting |
| `display_*` | human display and stream events |
| `agent_*` | prompt building, loop control, compaction, sub-agents |
| `cli` | configuration and interactive mode |

## Existing Design Notes

The course introduces concepts in order. The design notes keep deeper explanations for specific subsystems:

- [Cache-Aligned Summarization](Cache%E2%80%90Aligned-Summarization)
- [Dynamic Compaction Decision](Dynamic-Compaction-Decision:-When-to-Compact-and-How-Much-to-Keep)
- [Bash Tool Permission Mode](Bash-Tool-Permission-Mode)
