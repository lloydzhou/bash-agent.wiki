## 1. Beyond Simple Thresholds

Most AI coding agents handle context compaction with a straightforward rule: **when the token count exceeds a preset limit, trigger summarization and keep the last N messages**. While simple, this approach ignores two critical economic realities:

- **Compaction itself costs money** — each summary call consumes input/output tokens, and without cache hits the cost can be surprisingly high.
- **Information degrades with each summarization** — recursive summaries lose detail, and excessive compaction can actually harm future task performance.

bash-agent replaces the fixed threshold with a **dynamic programming (DP) decision model** that explicitly weighs these factors. In each step, the model answers two questions simultaneously:

1. **Is compaction worth doing right now?**
2. **If so, exactly how many recent messages should we keep to maximize the benefit?**

It evaluates the **net economic benefit** of every possible retention amount and picks the best option. If all options yield non-positive net benefit, **compaction is skipped** and history remains unchanged.

## 2. Comparison with Mainstream Frameworks

Before diving into the DP model, let’s see how other popular coding agents handle context compaction:

| Framework | Trigger | Retention strategy | Cost-aware? | Models info loss? |
|-----------|---------|-------------------|:----------:|:-----------------:|
| **Aider** | Fixed token threshold | Keep last N messages (map-refine) | No | No |
| **Cline (VS Code)** | Auto-retry on context overflow | Truncate oldest messages; optional summary | No | No |
| **LangChain `ConversationSummaryBufferMemory`** | Token threshold | Summarize all content beyond `max_token_limit` | No | No |
| **Continue.dev** | Configurable context percentage | Keep system prompt and recent messages | No | No |
| **bash-agent** | DP cost–benefit model | Dynamically optimizes retention count per turn; may skip compaction | **Yes** | **Yes** (exponential decay + β penalty) |

The difference becomes even clearer in the decision flow:

**Common frameworks: threshold-based trigger**
```mermaid
flowchart TD
    A1[Monitor context token count] --> A2{Exceeds threshold?}
    A2 -->|Yes| A3[Compact oldest messages<br/>Keep fixed last N]
    A2 -->|No| A4[Continue normal conversation]
```

**bash-agent: DP economic decision**
```mermaid
flowchart TD
    B1[Monitor conversation state] --> B2[Compute NetBenefit<br/>for each retention amount]
    B2 --> B3{Best NetBenefit > 0?}
    B3 -->|Yes| B4[Compact, keeping optimal<br/>number of recent messages]
    B3 -->|No| B5[Skip compaction<br/>Keep existing history]
```

The key distinction: **other frameworks treat compaction as an emergency brake; bash-agent treats it as an economic choice — it only compacts when it saves money or improves task outcomes.**

## 3. The Four Economic Terms of the DP Model

The decision is mathematically expressed as a function of **k** (the number of recent conversation lines to retain), calculating the net benefit **NetBenefit(k)**:

$$
\begin{aligned}
\text{NetBenefit}(k) &= \underbrace{\frac{(R - 1) \cdot P_{\text{cache}} \cdot H}{10^6}}_{①\;\text{Future Savings}} \\
&- \underbrace{\frac{(S + K) \cdot (P_{\text{input}} - P_{\text{cache}})}{10^6}}_{②\;\text{Cache Miss Penalty}} \\
&- \underbrace{\frac{P_{\text{cache}}(V + H) + P_{\text{input}} \cdot L_{\text{instr}} + P_{\text{out}} \cdot S}{10^6}}_{③\;\text{Compaction Request Cost}} \\
&- \underbrace{\frac{\beta \cdot (1 - r^{c+1}) \cdot R \cdot \text{avg} \cdot P_{\text{input}}}{10^6}}_{④\;\text{Information Loss Penalty}}
\end{aligned}
$$

- If $\text{NetBenefit}(k) > 0$, compacting down to $k$ lines is economically better than keeping the full history.
- If every candidate $k$ yields $\text{NetBenefit} \le 0$, **compaction is skipped**.

### 3.1 ① Future Savings — Money saved by sending less history

$$
\text{①} = (R - 1) \cdot P_{\text{cache}} \cdot H \, / \, 10^6
$$

| Symbol | Meaning |
|--------|---------|
| $R$ | Estimated remaining user-input rounds (dynamically estimated) |
| $H$ | Tokens in the history portion that will be dropped and replaced by the summary |
| $P_{\text{cache}}$ | Cache-hit price (approx. $0.30/MTok) |

**Intuition:** After compaction, each of the next $R-1$ turns sends $H$ fewer tokens in the cached prefix. Since those tokens already live in the API cache, we save at the **cache-hit price** every time.

### 3.2 ② Cache Miss Penalty — The summary changes the prefix, old cache is invalidated

$$
\text{②} = (S + K) \cdot (P_{\text{input}} - P_{\text{cache}}) \, / \, 10^6
$$

| Symbol | Meaning |
|--------|---------|
| $S$ | Token count of the newly generated summary |
| $K$ | Token count of the retained recent $k$ message lines |
| $P_{\text{input}}$ | Full input price (approx. $3.00/MTok) |

**Intuition:** Before compaction, the raw history was cached. After compaction, the prefix becomes “new summary + retained recent messages”, which the cache no longer recognizes. Those tokens must then be paid at full input price on the next request. This penalty is **the hidden cost that traditional schemes often overlook**.

### 3.3 ③ Compaction Request Cost — The API bill for this summary call

$$
\text{③} = \bigl[ P_{\text{cache}} \cdot (V + H) + P_{\text{input}} \cdot L_{\text{instr}} + P_{\text{out}} \cdot S \bigr] \, / \, 10^6
$$

| Symbol | Meaning |
|--------|---------|
| $V$ | Fixed prefix tokens (system prompt + tools + old summary), cache-hit |
| $H$ | Dropped history tokens, also cache-hit in the summary request |
| $L_{\text{instr}}$ | Appended summary instruction tokens — the only full-price input part |
| $P_{\text{out}}$ | Output price (approx. $15.00/MTok) |

**Intuition:** This is the actual bill for the compaction API call. Thanks to Cache-Aligned Summarization, the vast majority of input tokens hit the cache ($P_{\text{cache}}$); only a few hundred instruction tokens are charged at full input price, plus the output summary tokens at output price.

### 3.4 ④ Information Loss Penalty — The "understanding" lost through summarization

$$
\text{④} = \beta \cdot \bigl(1 - r^c + 1\bigr) \cdot R \cdot \text{avg} \cdot P_{\text{input}} \, / \, 10^6
$$

| Symbol | Meaning |
|--------|---------|
| $\beta$ | Information loss penalty coefficient (default 0.03) |
| $r$ | Per-compaction information retention rate (default 0.8); after $c$ compactions, $r^c$ of the original persists |
| $c$ | Number of compactions that have already occurred |
| $\text{avg}$ | Average input tokens per LLM request |
| $R$ | Estimated remaining user-input rounds |

**Intuition:** Each compaction erodes some detail and accuracy. The term $(1 - r^c + 1)$ captures two effects: the exponential decay of the oldest information after $c$ recursive compactions ($r^c$), and an intrinsic "summarization distortion" constant (+1). The loss fraction is multiplied by the total token volume to be processed in the remaining rounds ($R \times \text{avg}$) and the input price, yielding a dollar-equivalent penalty. The coefficient $\beta$ lets you tune tolerance for information loss.

## 4. Optimization: How the Best k Is Found

The model evaluates several **turn-aligned retention counts** $k$, computes the net benefit for each, and selects the one with the highest positive value:

```mermaid
flowchart LR
    S1["k = keep all<br/>NetBenefit = 0"] --> S2["k = keep last 5 turns<br/>NetBenefit = +0.02"]
    S2 --> S3["k = keep last 10 turns<br/>NetBenefit = +0.08"]
    S2 --> S4["k = keep last 3 turns<br/>NetBenefit = -0.01"]
    S3 -->|"Best k = 10 turns<br/>Benefit > 0"| Decision["COMPACT ✓"]
    S4 -->|"Benefit negative"| Skip["SKIP ✗"]
```

This guarantees that bash-agent **only compacts when it makes economic sense, and only down to the level that maximizes net savings**.

## 5. Practical Benefits

| Aspect | Threshold-based | DP Economic Model |
|--------|-----------------|-------------------|
| **Compaction frequency** | Every time threshold is breached | Only when net benefit is positive |
| **Retention amount** | Fixed ratio or N messages | Dynamically optimized per state |
| **Cache breakage cost** | Ignored, often wipes out savings | Explicitly modeled (Term ②) |
| **Cumulative information loss** | Not modeled | Exponentially decaying model |
| **Adaptivity** | None | Adjusts to $c$, $\text{avg}$, $R$ |

In practice, bash-agent avoids the “compaction thrashing” nightmare: a threshold-based system might compact repeatedly near the boundary, incurring costs each time yet saving only a handful of tokens. The DP model either picks a sufficiently deep compaction that truly yields net benefit, or skips compaction entirely until a more favorable moment.

## 6. Tunable Parameters

All DP parameters are configurable via environment variables, making it easy to fine-tune for different models:

| Parameter | Default | Description |
|-----------|---------|-------------|
| `DP_P_INPUT` | 3.0 | Full input price ($/MTok) |
| `DP_P_CACHE` | 0.30 | Cache-hit price ($/MTok) |
| `DP_P_OUT` | 15.0 | Output price ($/MTok) |
| `DP_V` | 5000 | Fixed prefix tokens (system prompt + tools + summary) |
| `DP_S` | 500 | Estimated summary token length |
| `DP_R` | 0.8 | Per-compaction information retention rate |
| `DP_BETA` | 0.03 | Information loss penalty coefficient |
| `DP_MIN_KEEP_RATIO` | 0.12 | Minimum fraction of history to retain (safety floor) |
| `DP_BASELINE_E` | 8 | Estimated remaining user-input rounds (computed dynamically) |

## 7. Summary

The dynamic programming decision model makes bash-agent **the first coding agent that treats context compaction as an economic optimization problem** rather than a mechanical rule. It explicitly models:

- Long-term savings from shorter prefixes
- One-time cache invalidation penalty
- The actual API cost of the compaction call (already minimized by Cache-Aligned Summarization)
- Progressive information decay from repeated summarization

Through the careful calculation of these four economic terms, the DP model ensures that **compaction only happens when it genuinely saves money and preserves task quality**.

---

> **Related article:** [Cache-Aligned Summarization](https://github.com/lloydzhou/bash-agent/wiki/Cache-Aligned-Summarization)  
> **Source code:** [`compact_dp.awk`](https://github.com/lloydzhou/bash-agent/blob/main/src/awk/compact_dp.awk), [`agent.sh`](https://github.com/lloydzhou/bash-agent/blob/main/src/agent.sh)