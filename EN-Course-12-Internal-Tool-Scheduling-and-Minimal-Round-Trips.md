# Internal Tool Scheduling and Minimal Round Trips

[中文版](ZH-Course-12-内部工具调度与最少交互轮次)

The previous chapters explain tool dispatch, permissions, planning, and runtime boundaries. This chapter focuses on how the model schedules its next batch of tool calls within those boundaries: **preserve correctness and safety first, then eliminate unnecessary model–tool round trips.**

> This chapter presents scheduling principles and evaluation methods, not a new API or an inventory of runtime capabilities. Multi-call handling, concurrency, and result collection have not been verified across all four implementations—Bash, C, Go, and Rust. The batches in the examples are conditional, logical arrangements; they do not imply that the project already implements a DAG scheduler or parallel executor. Section 4 includes a verified, Bash-specific implementation note.

## Learning Outcomes

- distinguish tool call count, model–tool interaction rounds, and actual concurrency
- use a dependency DAG to identify ready calls whose arguments are known and whose shared-state access does not conflict
- make short-term scheduling decisions within the current model reasoning, without a separate planning-model call
- evaluate improvements using correctness, safety, round trips, latency, and cost together

## 1. What to Optimize—and What Not to Optimize

In this chapter, one model–tool interaction round means: the model issues a batch of tool requests, the tools execute and return results, and the model uses those results to make its next decision. The final summary response is not a tool interaction round. When counting total model requests, however, include the final response, retries, and every other actual request.

The goal is neither to minimize tool calls at any cost nor to squeeze every call into a single round. Priorities should be:

1. Meet the user's goal and respect permissions and required confirmations.
2. Keep arguments, dependency ordering, state consistency, and result verification correct.
3. Within those constraints, reduce unnecessary interaction rounds.
4. Then weigh total latency, model tokens, rate limits, and execution resources.

An external write that requires confirmation must not bypass it to save a round. A modification that depends on reading existing content must not be constructed by guessing that content. One fewer round at the cost of one more incorrect write is not an improvement.

## 2. Treat Required Calls as a Dependency DAG

Represent each necessary tool call as a node. Add an edge `A -> B` if B needs A's result, or if A must finish first to make shared-state access safe. A dependency graph without cycles is a DAG (directed acyclic graph). If a cycle appears, break the work into different steps or clarify the goal rather than forcing the calls into a batch.

Dependencies go beyond “one output becomes another input”:

| Dependency type | Example | Scheduling requirement |
| --- | --- | --- |
| Data dependency | Search for paths, then read matching files | Wait for search results; do not guess paths |
| Argument dependency | Create a resource, then update it using the returned ID | Wait for the real ID; do not issue placeholder calls |
| State dependency | Read existing content, edit it, then read to verify | Follow the order of observed versions |
| Safety dependency | Confirm a deployment target, then deploy | Wait for the required confirmation |
| Conflict ordering | Two modifications to the same file or database record | Serialize them, or use a verified isolation mechanism |

A candidate call can enter the current **ready batch** only when all of the following are true:

- Every prerequisite has completed, and its result has been checked and is usable; “returned” does not mean “succeeded.”
- All arguments are fully determined by user input, verified context, or returned tool results.
- The call is genuinely necessary for the current task, not something that “might be useful, so let's run it.”
- Authorization, scope, and any required confirmations are satisfied.
- There are no read/write, write/write, or other shared-state conflicts with calls in the same batch.
- The current tool protocol, runtime limits, and result capacity allow the batch to be submitted this way.

“Known arguments” does not mean “independent calls.” Two calls may write to the same output directory, share transaction or session state, or read a resource that the other is modifying. Read-only calls are often easier to batch, but shared cursors, remote side effects, rate limits, and snapshot requirements still need to be checked.

## 3. Schedule Within the Current Reasoning, Without Extra Planning Calls

Short-term tool scheduling is part of the current model decision: identify necessary operations, determine dependencies, select a ready batch, and issue the tool requests directly. **Do not add a separate “plan-only” LLM request, invoke a planning sub-agent, or call an extra plan tool merely to decide the ordering of these calls.**

The following is a conceptual process, not a plan document the model must output or an implemented scheduling API:

```text
Identify required calls and dependencies from the user goal and known results
Select calls with satisfied prerequisites and known arguments
Exclude calls with unmet permissions, conflicts, or capacity violations
Submit a feasible ready batch using the verified protocol
Check every result, error, and actual state
Update dependencies and submit only newly ready calls
Summarize after completing the necessary verification
```

There is no need to guess the entire future call graph in advance. Search results, failures, and user confirmations can change later steps; update the local dependencies whenever the necessary results arrive. An error result must not automatically unlock downstream calls. Before retrying, also check whether the operation is idempotent and whether it has already produced partial side effects.

This internal scheduling does not replace the [Plan and Todo Workflow](EN-Course-09-Plan-and-Todo-Workflow). Formal plans requested by the user, system-required todos, approvals, and plan mode still apply; they serve separate purposes. Do not start an extra planning lifecycle solely to reduce tool round trips, and do not use “no extra planning calls” as a reason to skip existing safety constraints.

## 4. Batch Submission Is Not Concurrent Execution

Keep three distinct layers in mind:

| Layer | Meaning | What it does not establish |
| --- | --- | --- |
| Model emits a batch of calls | One model response contains multiple tool requests | The tools necessarily execute at the same time |
| Runtime processes a batch | It accepts multiple requests and returns their individual results according to the protocol | Calls within the batch necessarily run in parallel |
| Actual concurrent execution | Execution intervals of multiple calls overlap | Model request count or total cost necessarily decreases |

Even if a runtime executes tools sequentially within a batch, it may still reduce model–tool round trips if it can accept the full batch and collect results without further model intervention. But tool execution time does not automatically change from the sum of individual durations to their maximum.

Conversely, background processes or sub-agents may increase execution concurrency while adding startup, collection, and summarization overhead. “Used concurrency” is not the same as “used the fewest rounds.”

> **Verified Bash implementation boundary:** In `src/agent.sh`, `agent_loop_stream` executes ordinary `TOOL_CALL` events inline and sequentially, accumulating all their tool responses before the next `llm_call`. Multiple calls in one model response therefore do not imply parallel execution of ordinary tools. Supported background Bash execution and SubAgent concurrency are separate mechanisms. This finding is specific to Bash; it does not establish equivalent behavior in the C, Go, or Rust ports.

Before applying these examples to a runtime, verify at least:

- whether provider responses and adapters preserve multiple tool calls and their IDs
- whether the agent loop receives the complete batch, and whether dispatch is sequential or parallel
- whether results are individually paired and persisted, and how errors, timeouts, and partial failures are represented
- batch-size limits, concurrency limits, permission checks, and cancellation behavior
- whether the different runtimes remain consistent at these boundaries

Do not invent undocumented or unverified tool interfaces such as `parallel` or `batch`. If the current protocol accepts only one tool call per round, respect that limit and account for it in the evaluation. Do not bypass it with unsafe shell concatenation or hidden side effects.

## 5. Examples: Ten Independent Interactions and Dependency Layers

### Example A: Ten Independent Reads

Assume the user has already supplied ten exact file paths, access is authorized, the contents do not depend on one another, no concurrent operation is writing to these files, and the combined results fit within the context budget. All arguments for the ten read calls are known from the start.

| Arrangement | Tool calls | Ideal tool interaction rounds | Explanation |
| --- | --- | --- | --- |
| After each read, wait for the model to choose the next file | 10 | 10 | Adds waits where there is no data dependency |
| Submit all ten ready reads together | 10 | 1 | Requires the protocol and runtime to support full-batch processing |
| Allow at most four reads per batch | 10 | 3 | Batches contain 4, 4, and 2 calls |

This reduces interaction rounds, not the number of reads. If file paths must first be discovered through search, that search becomes a prerequisite layer. If results are too long, narrow the read ranges or split the batch; do not lose evidence through truncation just to claim “one round.”

### Example B: The Same Ten Calls, with Real Dependencies

Assume five search calls, `S1…S5`, each locate one category of material. Each search has exactly one relevant match to read, giving corresponding read calls `R1…R5`.

```text
Layer 1: S1    S2    S3    S4    S5
          |     |     |     |     |
Layer 2: R1    R2    R3    R4    R5
```

The five searches can form the first ready batch. Only after checking their results can the model construct the five read calls from the actual returned paths and form the second batch. Ideally, this is **ten calls in two interaction rounds**, not ten rounds—and not one. If a search fails, returns no results, or finds multiple candidates, that branch must stop or add the necessary selection steps. The assumptions of the example must not be treated as guaranteed.

For a fully known DAG, under ideal conditions with no capacity limits, every layer eligible for batching, and no newly discovered dependencies, the number of nodes in the longest dependency chain gives a lower bound on tool interaction rounds. Submitting one layer at a time achieves that bound. In real systems, approvals, rate limits, truncated results, retries, and dynamic discovery may add rounds; none of these is a reason to ignore dependencies.

## 6. Evaluation: Validate Quality Before Comparing Rounds

Compare “one call at a time” and “ready batch” strategies using the same task set, model configuration, tool environment, and success criteria. Record differences for cold caches, warm caches, and tasks involving errors. Report at least the following metrics rather than showcasing only the best-looking individual timing:

| Metric | Question to answer |
| --- | --- |
| Task success rate and result correctness | Was the task actually completed? Is necessary verification still outstanding? |
| Safety violations, conflicts, and incorrect side effects | Were confirmations bypassed, permissions exceeded, or writes raced? |
| Tool interaction rounds and total model requests | Were round trips reduced? Was an extra planning-model call quietly added? |
| Total tool calls, invalid calls, and retries | Were extra speculative calls used to obtain a lower round count? |
| End-to-end latency and model/tool time | Did the improvement come from fewer round trips or actual execution concurrency? |
| Input/output tokens, cache hits, and cost | Did larger batches increase context cost or truncation risk? |
| Batch size and actual concurrency | How many calls were submitted, and how many actually executed simultaneously? |
| Failure recovery cost | After partial failure, were only necessary and safe steps retried? |

Record call IDs, dependencies, batches, start/end times, and result status. Use this evidence to distinguish “fewer model rounds” from “faster tool execution.” Report median and P95 latency alongside sample size, success rate, and cost. Any round-trip improvement must preserve correctness and safety.

## 7. Field Data: Measured Parallelism from Historical Sessions

The evaluation method above can be put into practice with offline event logs. The following statistics cover six historical sessions (18MB–55MB, anonymized as Sessions A–F): using `stop` events as round boundaries, each model response's contained tool requests were counted. This measures the "model emits a batch of calls" layer only; it is **not** proof of concurrent runtime execution.

| Session | Tool interaction rounds | Total tool requests | Single-request rounds | Multi-request rounds |
| --- | --- | --- | --- | --- |
| A | 3,964 | 4,169 | 96.6% | 3.4% |
| B | 6,644 | 7,839 | 92.6% | 7.4% |
| C | 4,080 | 5,678 | 84.1% | 15.9% |
| D | 827 | 1,080 | 88.1% | 11.9% |
| E | 1,074 | 1,252 | 87.2% | 12.8% |
| F | 963 | 1,114 | 89.6% | 10.4% |
| **Total** | **17,552** | **21,132** | **90.8%** | **9.2%** |

Key observations:

- Before the guidance change, about **90.8%** of model–tool interaction rounds contained only one tool request; among multi-request rounds, 58% contained 2 requests, 26% contained 3, and ≥4 was rare. The existing 9.2% multi-request rounds show that the model is capable of issuing multiple requests in a single response—the gap comes from guidance, not capability.
- Among serial adjacent patterns (tool-type transitions between consecutive single-request rounds), `Grep→Read` and `Read→Edit` are genuine data/state dependencies (matching the table in Section 2) and should remain layered; `Read→Grep`, same-tool streaks with different targets or patterns, and read-only command chains (e.g., `git status→git diff→git log`) mostly carry no real dependency—these are habitual serializations that a ready batch could merge.

Under the strict criterion "arguments determinable in advance, no shared-state conflicts," three estimates of mergeable rounds emerge:

| Criterion | Savings in rounds | Share | Notes |
| --- | --- | --- | --- |
| Verifiable lower bound | 3,379 | 19.3% | Consecutive read-only tool chains with distinct targets (1,702 rounds) plus read-only Bash command chains (1,677 rounds), individually checked |
| Middle estimate | ~6,100 | ~35% | Lower bound plus cross-task conflict-free chains; not automatically verifiable from logs, includes subjective judgment |
| Theoretical DAG upper bound | ~13,700 | 78% | **Not credible—ceiling only**: argument-string provenance cannot detect logical dependencies (e.g., `make test` after `make build`: no argument overlap, yet strictly serial) |

Latency and token conversion (measured: generation speed ≈35 tok/s, ≈420 output tokens per round, ≈13–15 s saved per eliminated round including TTFT and transfer). Baseline from these six sessions combined: ≈73 hours of model waiting time (LLM portion only, excluding tool execution) and ≈6.6M output tokens:

- Verifiable lower bound: ≈3,379 fewer model requests ≈ 12–14 hours of waiting (≈16%–19%), ≈0.99M output tokens (≈15%)
- Middle estimate: ≈6,100 fewer model requests ≈ 22–25 hours of waiting (≈30%–35%), ≈1.8M output tokens (≈27%)
- **What is not saved**: cache reads stay essentially flat (merging exists precisely to keep the prefix hitting cache); cache-miss input is not saved (merged tool results still enter the context); total tool execution time is not saved (see the runtime boundary in Section 4—batching reduces model–tool round trips, not tool execution time)

The limitations of this statistics echo the cautions of Section 6: offline logs cannot reconstruct real execution timelines, and "fewer rounds" does not mean proportionally lower end-to-end latency; dependency detection is heuristic. Data and script details: [measurement issue](https://github.com/lloydzhou/bash-agent/issues/100); the scheduling-guidance change: [PR #99](https://github.com/lloydzhou/bash-agent/pull/99).

## Chapter Completion Criteria

- explain why ten independent calls can be batched, while five search-then-read pairs require at least two layers
- give a counterexample in which arguments are known but shared-state access conflicts
- distinguish submitting multiple calls in one round from actual concurrent tool execution
- explain why short-term scheduling needs no separate planning LLM call and cannot replace required approvals
- verify capabilities using real protocols and execution records rather than treating scheduling advice as an implementation promise

## Related Chapters

- [Tool Calling](EN-Course-07-Tool-Calling): dispatch, arguments, and result pairing
- [Bash Tool Permission Mode](EN-Course-08-Bash-Tool-Permission-Mode): safety boundaries before execution
- [Plan and Todo Workflow](EN-Course-09-Plan-and-Todo-Workflow): formal planning and progress tracking
- [Runtime Parity](EN-Course-11-Runtime-Parity): cross-runtime protocols and error semantics
- [Back to Course Overview](EN-Course-00-Overview)
