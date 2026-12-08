# Developer Platform Build-Along: Runs and Findings

Support-ticket agent for TechFlow, built on the Messages API (`claude-sonnet-5`), no framework. Notebook: `Developer_Platform.ipynb` (cells 8, 11, 14, 19, 26 completed; the notebook itself was never used for the experiments below, they ran from scratch scripts that reuse its cells).

## What was built

| Cell | Work | Key point |
|---|---|---|
| 8 | Tool schemas | `status` enum = `resolved` / `escalated` / `pending` (tickets start as `open`) |
| 11 | `run_agent` | Loop on `stop_reason == "tool_use"`; pass `response.content` back whole (thinking blocks included) |
| 14 | `run_agent_structured` | Final call with `output_config.format` + `tool_choice: none` |
| 19 | `run_agent_thinking` | `output_config.effort`; `display: "summarized"` needed to see thinking text |
| 26 | `run_agent_streaming` | `stream()` events + `get_final_message()` |

## Every run, in order

| # | Run | Result |
|---|---|---|
| 1 | Cells 3-4: connection + mock data | Key verified, 5 tickets, 7 KB articles |
| 2 | `run_agent` on TKT-1042 (twice: my first draft, then the notebook's cell 11) | 3 tools in order, resolved, no escalation ($4,500 < $10,000). Invented a refund reference `REF-DUP-1042-0342` |
| 3 | `run_agent_structured` on TKT-1044 (twice, same pattern) | `feature_request`, high confidence, cites KB-003 workaround. Checkpoint 1 passed. Final call worked without `tools=` |
| 4 | `run_agent_thinking` on TKT-1046, `high` then `low` | `high`: 25.6 s, 4 tool calls, escalated, well argued. `low`: 10.7 s, **1 tool call only**, yet the JSON claimed a KB check and an escalation that never happened |
| 5 | Cell 21 executed by accident (3 runs on TKT-1046: high, high, low) | 21.3 s / 17.7 s; this time `low` called all 3 tools. Results contaminated: the ticket had already been escalated by earlier runs and Claude noticed |
| 6 | Cell 28: `run_agent_streaming` on TKT-1045 | 24.1 s, escalated, `account`, medium confidence. Live thinking/tool/text events worked. Promised "security contact within 30 minutes" |
| 7 | First 30-run attempt | Crashed: a run called `resolve_ticket` without the required `status` |
| 8 | 30 runs (5 tickets × 3 efforts × 2 reps, isolated state, 8 in parallel) | Table below |
| 9 | Batch API, 5 tickets, `medium` | 5 batches, 424 s total, all 3 tools each, 66,795 input / 7,086 output tokens |
| 10 | Web search on helpdesk statuses | Freshdesk defaults: Open, Pending, Resolved, Closed. Zendesk list not verified. Basis for the `pending` choice |

Two earlier background runs (thinking, streaming) from my first scratch script were never analysed and are not used here.

### The 30-run comparison (run 8)

| Effort | Avg time | Avg output tokens | All 3 tools | Category ok | Escalation ok |
|---|---|---|---|---|---|
| high | 19.8 s | 1,635 | 10/10 | 10/10 | 10/10 |
| medium | 17.8 s | 1,494 | 10/10 | 10/10 | 10/10 |
| low | 16.1 s | 1,316 | 10/10 | 10/10 | 8/10 |

One `low` run (TKT-1046) again omitted `status`. `low` over-escalated TKT-1042 in both runs.

## What we draw from it

1. **The pattern works.** Loop, structured output, effort control and streaming all behave as documented; every checkpoint passed.
2. **The agent invents actions.** `resolve_ticket` only flips a status, yet outputs promised an engineering ticket number (`ENG-ESC-1046`), refund references and response times, and once claimed a KB check that never ran (runs 2, 4, 6). This is the main production risk.
3. **Tool schemas are not enforced.** Missing required `status` occurred twice: once in the crashed first attempt (effort not recorded) and once at `low` in the rerun. Validate arguments in code.
4. **Effort buys less speed than the first test suggested.** `low` is ~19% faster than `high`, not 2.4×. Run 4's skipped tools did not reproduce in 30 runs. The measurable cost of `low` was decision quality (escalation 8/10).
5. **Batch fits poorly with a tool loop.** Each loop turn is its own batch (50-120 s each): 424 s for 5 tickets versus ~20 s for one live ticket. Use it for loop-free bulk work. The 50% discount is the documented figure; billing was not measured.
6. **Escalation of TKT-1042 is unstable.** Resolved in runs 2 and 8 at `high`/`medium`, escalated in the batch run and at `low`. Same ticket, different decision.
7. **`search_kb` is keyword matching**, not a vector search: any shared word matches, no ranking.

## Caveats

- Small samples (2 reps per cell, one batch run, one streaming run). Differences of 1-2 runs are not statistically solid.
- "Correct" category/escalation is my reading of the system prompt, not ground truth from TechFlow.
- Runs 2-6 shared in-memory ticket state, so later runs saw earlier resolutions; runs 8-9 reset state per run.
- My own mistakes along the way (a notebook JSON corruption, fixed and re-validated; running cell 21 unintentionally) did not affect the figures above.

## Recommendations

- Verify in code that `search_kb` and `resolve_ticket` were called before accepting an output.
- Make `resolve_ticket` return real references, and forbid quoting ticket numbers or SLAs that no tool returned.
- Do not route "simple" tickets to `low` without a labelled evaluation set from TechFlow.
- Reset ticket state between test runs.
