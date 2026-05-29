# 动态压缩与长会话

长会话需要压缩，但过早压缩会浪费 token，也可能破坏缓存复用。bash-agent 将压缩视为经济决策，而不是简单阈值判断。

```bash
agent_compact_context() {
    local trigger=${1:-auto} total_lines keep_lines drop tmp_dropped dropped_messages summary_response
    keep_lines=$(store_conv_dp_decision \
        "$(store_stats_get current_turn_count)" "$(store_stats_get agent_request_count)" \
        "$(store_stats_get compact_request_count)" "$(store_stats_get total_input_tokens)") || true
    [[ -n "$keep_lines" ]] || keep_lines=0
    total_lines=$(store_conv_line_count)
    # drop old lines, summarize them, keep recent turns
}
```

## 缓存对齐摘要

Summary request 复用正常 system prompt 和 tools prefix 形态。这样旧 conversation 被压缩后，provider KV cache 仍然更容易命中。

摘要结果写入 `summary.txt`，之后作为稳定上下文进入 system prompt。

## 动态决策

DP 模型同时权衡：

- 未来 cache savings
- cache miss cost
- summary generation cost
- information loss
- long-context quality penalty

完整公式见：

- [缓存对齐摘要](%E7%BC%93%E5%AD%98%E5%AF%B9%E9%BD%90%E6%91%98%E8%A6%81%EF%BC%88Cache%E2%80%90Aligned-Summarization%EF%BC%89)
- [动态压缩决策](%E5%8A%A8%E6%80%81%E5%8E%8B%E7%BC%A9%E5%86%B3%E7%AD%96%EF%BC%9A%E4%BD%95%E6%97%B6%E5%8E%8B%E7%BC%A9%EF%BC%9F%E4%BF%9D%E7%95%99%E5%A4%9A%E5%B0%91%EF%BC%9F)

## 下一章

[Tool Calling](ZH-Course-07-Tool-Calling) 解释在 session 和 prompt 层具备后，模型请求如何变成 runtime action。
