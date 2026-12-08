# Prompt Rescue: Runs and Findings

TechSupport Corp's single-prompt ticket processor (priority P1-P4, entity extraction, response draft, JSON) on Claude Haiku (`claude-haiku-4-5`, fixed by the exercise). Notebook: `Prompt_Rescue_solo.ipynb`.

**Result:** the final prompt (v2, single call) scores **5/6 (83%) on the held-out test set**, the only number measured on cases never seen while iterating. For comparison with the notebook's benchmarks, one run on all 21 cases gives 20/21 (95%), against ~4/21 for the broken prompt and 16-19/21 for a "strong chain solution".

## Method: train / dev / test split

The harness scores all 21 cases at once; iterating on them would fit the prompt to those 21 tickets. The cases were split once, stratified by category, seed 42 (only IDs and categories were read to do it):

| Split | Cases | Use | Visibility |
|---|---|---|---|
| train | 1, 3, 5, 6, 7, 9, 15, 16, 18 | diagnose and iterate | full per-case details |
| dev | 2, 10, 12, 13, 17, 21 | choose between variants | score only |
| test | 4, 8, 11, 14, 19, 20 | one final run | once |

The 5 failing examples shown in the notebook (1, 5, 6, 7, 9) are all in train. A notebook cell adds `run_eval_suite` (train by default, or dev), `compare_prompts` (dev), `run_final_test` (test, once) and `run_full_benchmark` (21 cases, only after the test). Known gaps: no multi-issue case in dev or test, no feature-request-category case in train.

## Every run, in order

| # | Run | Result |
|---|---|---|
| 1 | Structured output smoke test (Haiku, invented ticket) | Works; 4.8 s; invented a product name ('Export feature') because the field was a required string |
| 2 | Baseline on train | **1/9**. 6 cases with invented or reworded entities, 3 wrong priorities, 1 output split into a `tickets` array |
| 3 | v1 on train | 8/9 (case 7, vague: P2 instead of P3) |
| 4 | Baseline vs v1 on dev, 3 runs each | Baseline 2, 2, 2 (33%); v1 4, 3, 4 (61%) |
| 5 | v1 on train, 3 runs | 27/27: train saturated, no signal left |
| 6 | v1 on 12 synthetic tickets (invented, my labels), 3 runs | 27/36 (75%). Failures: broken JSON structure, a Spanish entity translated to English, P2/P3 ambiguity, empty ticket as P4 |
| 7 | v2 on train / synthetic / dev, 3 runs each | 27/27 / 35/36 / 4, 4, 4 (67%) |
| 8 | Ablations on dev, 3 runs each | v2 + structured output: 4, 5, 5 (78%), ~3.5 s per ticket. v2 as a 2-step chain: 5, 3, 5 (72%), ~6.0 s per ticket |
| 9 | **v2 on test (once)** | **5/6 (83%)**. Case 11 failed on the judge |
| 10 | v2 on all 21 (once, benchmark only) | 20/21 (95%). Case 21 failed on priority (P2 instead of P3) |
| 11 | Post-hoc checks (prompt frozen) | Case 11's response re-judged 6 times: 6 FAIL. Case 7: 5/5 P3. Case 21: P3 in 2 of 5 runs |

## Root causes and fixes (v2)

| Root cause in the original prompt | Fix in v2 |
|---|---|
| Three tasks at once, no order: the response and urgent tone leak into the classification | Ordered steps (analyze, classify, extract, respond) and an `analysis` field written first |
| Priority defined by user count only, tone not addressed | Rules on business impact; tone explicitly ignored; P4 = new behavior even if called a "bug"; P2 vs P3 decided by scale of impact; empty ticket = P3 |
| "Always include all JSON fields" pushes the model to fill fields | Copy values verbatim, never translate, `null` when absent |
| Format given as one line with empty values | JSON only, single object, fixed key order, no double quotes inside strings |
| No response rules | Address every issue, match the priority, never promise to fix a feature request, ask for details when vague, no invented commitments |

Two invented examples (not taken from the eval cases) illustrate a fake "critical bug" (P4) and a vague ticket (P3).

## What we draw from it

1. **The broken prompt failed mostly on entities, not priority.** 6 of 9 train failures were invented or reworded values; the harness only accepts text copied from the ticket.
2. **Train overstated progress.** v1 reached 97% on train but 61% on dev: the split caught it.
3. **Synthetic tickets help, but carry the author's bias.** v2 fixed every synthetic failure (75% to 97%) while dev barely moved (61% to 67%): the prompt partly fit my own test set.
4. **Haiku does not reliably follow format instructions.** Outputs kept markdown code fences despite "no code fences", and the JSON structure broke on a simple ticket. Structured output was the best dev variant (78%).
5. **The 2-step chain is not worth it here.** No clear gain on dev and ~6 s per ticket, over the 5-second budget.
6. **Both residual failures come from tone and context pressure**, the original root cause in a subtler form:
   - Case 11 (SSO request, threatening customer): priority correctly P4, but the response called it a "high-priority feature enhancement". The judge consistently rejects this contradiction (6/6).
   - Case 21 (report builder): a workaround exists ("we can retry"), but unconfirmed hearsay ("might be affecting other departments") pushes Haiku to P2 in 3 of 5 runs.

## Recommendations

- **Use structured output in production** (schema with P1-P4 enum and nullable entities): it removes JSON failures by construction. It needs a code change, not a prompt change.
- **Next prompt fixes (not applied, to keep the test result honest):** never describe urgency in the response in a way that contradicts the priority; unconfirmed scope does not count; a workaround caps the priority at P3. Validate them on a fresh held-out set.
- **Grow the eval set.** 21 cases is too small: one case moves dev or test by 17 points. Add labelled real tickets, especially multi-issue and feature requests.
- **Measure latency per ticket in production conditions.** Single calls averaged ~3.5 s but peaked near 6 s.

## Caveats

- One test run on 6 cases: the true rate is uncertain (the same test cases scored 6/6 in the 21-case run).
- Dev was used for 5 configurations, so it is no longer fully neutral.
- The synthetic tickets' priorities are my reading of the rules, not TechSupport Corp's.
- The judge is Haiku; it was consistent on the case checked, but not audited further.
- Each run used a separate process, so the "test once" lock was carried over manually for the 21-case run.
- Latencies were measured with two evaluations running in parallel.
