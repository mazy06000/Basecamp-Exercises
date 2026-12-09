# Findings — Inference Optimization (ClauseScan, "The Margin Call")

SLA: accuracy ≥ 90%, p50 ≤ 5 s per contract, COGS ≤ $0.02 per contract. Fee $0.75 per contract (248,000 contracts → $186K revenue; COGS cap $4,960).

## Step 1 — Setup changes (cells 3, 4, 10)

- Big model switched to `claude-opus-5-5` (was `claude-opus-4-8`). Opus 5.5 always runs adaptive thinking (cannot be disabled; default effort `medium`), while v0 on Opus 4.8 ran with no thinking → our v0 baseline differs from the lab's reference numbers.
- `PRICING` corrected to current list prices: Sonnet 5 $2/$10 (table had $3/$15, Sonnet 4.6 pricing); Opus 5.5 $4/$20 with cache reads at ×0.05 ($0.20/MTok) via a per-model `cache_read_mult`. Haiku 4.5 $1/$5 unchanged.
- All changes applied identically to the notebook and the canonical `.py`.

## Step 2 — Instrument panel bug (cell 6)

- `BenchmarkSuite.summary()` reported `$/1K calls` as `sum(cost) × 1000`, i.e. multiplied by the number of runs (3 calls at $0.001 showed $3.00). Fixed to the mean.
- Latency columns were means only, but the SLA is p50; one slow call moved mean TTC to 2,733 ms vs p50 1,200 ms. Added a `TTC p50` column.

## Step 3 — Streaming helper measures TTFT on the wrong block (cell 8)

- `_stream_request` stamps TTFT at the first `content_block_start` of any type. On Opus 5.5 the first block is a (hidden) `thinking` block: helper TTFT 387 ms, first visible text 813 ms on a one-line question. The analyst sees nothing until the text block, so TTFT is understated for thinking models.
- Haiku 4.5 and Sonnet 5 opened straight with text on the same probe (Sonnet's adaptive thinking skipped it), so the bias hits Opus first and grows with harder prompts.
- OTPS counts hidden thinking tokens as "output", so it is not a visible-text speed on thinking models.
- **Fixed:** TTFT is now stamped at the first `text` block (notebook + `.py`); OTPS limitation documented in its docstring. Re-run on the probe: Haiku 354 ms, Sonnet 844 ms, Opus 494 ms (thinking block before text, now excluded).

## Step 4 — Model portfolio probe (cell 12)

Same 2-sentence question, 4 runs per model, corrected prices and TTFT:

| Model | TTFT | TTC p50 | OTPS | $/1K calls |
|---|---|---|---|---|
| Haiku 4.5 | 452 ms | 695 ms | 200 | $0.28 |
| Sonnet 5 | 719 ms | 1,571 ms | 111 | $1.01 |
| Opus 5.5 | 558 ms | 1,312 ms | 121 | $2.00 |

- Haiku is ~3.6× cheaper than Sonnet and ~7× cheaper than Opus, and about 2× faster end to end.
- On this trivial prompt, Opus 5.5 is faster than Sonnet 5 (TTC p50 1.3 s vs 1.6 s). The "bigger = slower" assumption does not hold here, so latency must be measured, not assumed.
- No truncation at `max_tokens=256`: adaptive thinking skipped this prompt (direct check: Sonnet and Opus both `end_turn`, text block only, ~100 output tokens). The risk returns on harder prompts like the contract review, where thinking tokens share the budget.
- n=4 per model on one toy prompt: the ranking is indicative only, not a decision for ClauseScan.

## Step 5 — Data and playbook (cells 15, 17)

- Gold labels checked against the playbook definitions: all 6 correct. The comment above `GOLD` said HIGH = "consent required", omitting the termination right (C-104's trigger). Fixed in the notebook and the `.py`.
- The 6 contracts are the tuning set. With n=6, one error gives 83% < 90%. `HOLDOUT_CONTRACTS` (cell 41) is kept untouched as the test set.
- Playbook = 22,917 chars. The cell prints "~5,729 tokens" (4 chars/token), but `count_tokens` gives **5,373 on Haiku 4.5 and 7,886 on Sonnet 5 / Opus 5.5**: the newer models' tokenizer yields ~47% more tokens for the same text. Effective per-text price gap is wider than the $/MTok table suggests (Opus 5.5 ≈ 5.9× Haiku per input character, not 4×). Cost math uses API `usage`, so measured costs stay correct.
- All three counts clear the minimum cacheable prefix (Haiku 4.5: 4,096; Sonnet 5: 1,024; Opus 5.5: 512), so caching can work on every model. The notebook's stated minimums ("4096 on Opus/Haiku, 2048 on Sonnet", cells 17 and 24) and its 0.1× read rate for Opus were stale; corrected in the notebook and the `.py`. Playbook ≈ 95% of each call's input at lab scale (contracts ~250–340 tokens by char estimate).

## Step 6 — Grader gave free points (cell 19)

- `grade_fields` read a missing field as `False`/`None`, so an **empty output scored 8/30 (27%)**. A parse failure looked less bad than it was, and levers that can break parsing (smaller model, output format) would be under-penalised. `bool("false")` was also `True`.
- **Fixed** (notebook + `.py`): booleans must be a real bool or `"true"`/`"false"`; a missing `liability_cap_usd` key fails, while an explicit `null` is still a valid "no cap" answer. Checked locally: empty/None output 0/30, gold as answer 30/30, string booleans 30/30.
- Left as is (marginal, documented): `governing_law` substring match both ways ("York" passes "New York"); cap strings like `"$250K"` parse to `None` (a strict false negative).

## Step 7 — v0 baseline (cell 22), run once and frozen

| Accuracy | p50 / contract | $ / contract | Batch wall-clock (6) |
|---|---|---|---|
| 30/30 (100%) | **51.2 s** (range 44–60 s) | **$0.197** (range $0.174–0.223) | 313 s |

- Accuracy passes; both other SLAs fail by ~10×: p50 51 s vs 5 s, cost $0.197 vs $0.02.
- At lab scale: 248K × $0.197 ≈ $49K COGS against a $4,960 cap (26% of the $186K fee). Production contracts are ~8× longer, so the real gap is larger.
- Higher than the lab's reference, because Opus 5.5 thinks on both passes (Opus 4.8 did not). Our score ratios will look better than the lab's, and the conclusions must say so.
- Spread across contracts is moderate and nothing is atypical, so the single run is kept as the score denominator (saved to the scratchpad as `baseline_v0_run1.json`).

## Step 8 — Lever 1, prompt caching (cell 25): single call, Sonnet 5, C-101

| Call | Latency | Uncached in | Cache write | Cache read | Output | Cost |
|---|---|---|---|---|---|---|
| Cold | 6.6 s | 588 | 7,882 | 0 | — | $0.0282 |
| Warm | 7.4 s | 588 | 0 | 7,882 | 796 | $0.0107 |

- The cache works: the whole playbook (7,882 tokens) is read back, and cost drops 62%. Fields are correct (5/5).
- **Latency did not drop.** Generation dominates: 796 output tokens (Sonnet 5 opened with a thinking block) at ~110 tok/s ≈ 7 s. Caching cuts prefill only, a few hundred ms here.
- Warm cost breakdown: output $0.0080 (75%), cache read $0.0016, uncached input $0.0012. **Output is now the bill.** Most of it is the `evidence` object (one long paragraph per field), which the grader never reads. Next targets: output length (structured output) and model choice.
- One call + cache on Sonnet is already $0.011 vs v0's $0.197 (−95%), but production contracts (~8× longer, ~4.7K uncached tokens ≈ +$0.008) would put it near the $0.02 cap, and 7 s still misses the 5 s p50. n=1, indicative only.

## Step 9 — Lever 2, Haiku triage (cell 27)

- Verdicts are stable over 3 runs: C-101 and C-102 ROUTINE; **C-103, C-104, C-105, C-106 COMPLEX (4/6 = 67%)**, versus the 15–25% the notebook expects at estate scale. Our sample is trap-dense, so routing saves less here than it would in production.
- No dangerous misroute: every trap contract went COMPLEX. In practice the triage flags every contract with a red flag (no cap, conflicting cap language) and passes only the clean LOW ones.
- Cost ≈ $0.0008 per contract (4% of the $0.02 cap; ~$0.0024 with production-length contracts). **Latency ≈ 0.9–1.3 s per contract, added in series** before the extraction call — a direct hit on the p50 metric.
- Open question for the scorecard: does a single cached Haiku (or Sonnet) call already reach ≥ 90% on its own? If so, the triage round trip costs more p50 than it saves.

## Step 10 — Lever 3, structured output (cell 29)

| Call | Latency | Output tokens | Fields | Cost |
|---|---|---|---|---|
| v0, C-101 (2 passes, Opus) | 49.9 s | — | 5/5 | $0.1952 |
| Sonnet 5, effort low, C-101, cold cache (cell 29) | 2.4 s | 140 | 5/5 | $0.0238 |
| Sonnet 5, effort low, C-101, warm cache | 1.9 s | 138 | 5/5 | $0.0043 |
| Opus 5.5, default effort, C-105, cold cache | 2.3 s | 221 | 5/5 | $0.0493 |
| Opus 5.5, default effort, C-105, warm cache | 2.2 s | 208 | 5/5 | $0.0083 |

- Schema + one-sentence `evidence` cuts output from ~800 tokens (cell 25) to ~140–220, and latency to ~2 s: **under the 5 s p50 for the first time**, and ~20× faster than v0.
- The `max_tokens=1000` truncation risk did not materialise: with the schema, even Opus 5.5 at default effort skipped thinking (`end_turn`, text block only) on the hardest trap (C-105, cap deleted by amendment) and got it right.
- The cell's printed cost ($0.0238) is a **cold-cache** call: the cache write (7,882 × 1.25 × $2/MTok ≈ $0.020) is 83% of it. Warm, the same call is $0.0043. In a batch, the write is paid once per 5-minute TTL, so per-contract cost converges to the warm figure. On Opus the write is pricier ($0.039).
- Warm Opus with structured output ($0.0083) is already under the $0.02 cap at lab scale, so model choice is now a ~2× cost question, not a 10× one. n=1 per row, indicative only.

## Step 11 — Lever 4, streaming (cell 31): Sonnet 5, default effort, C-101, warm cache, 3 runs

| Run | TTFT (first text) | TTC | Output tokens | Blocks | Fields |
|---|---|---|---|---|---|
| 1 | 3,984 ms | 5,238 ms | 318 | thinking, text | 5/5 |
| 2 | 1,999 ms | 3,502 ms | 311 | thinking, text | 5/5 |
| 3 | 2,337 ms | 3,642 ms | 333 | thinking, text | 5/5 |

- Streaming does not change TTC or cost, so it does not move the score; it only shortens the visible wait.
- The cell omits `effort="low"` (cell 29 sets it). At default effort Sonnet 5 **thinks on every run** (~170 extra output tokens): TTC 3.5–5.2 s vs 1.9–2.4 s at low effort. Run 1 would breach the 5 s p50 on its own.
- Thinking also eats the UX gain: the analyst waits 2–4 s before the first visible character, because the hidden thinking block comes first. **`effort` is a bigger latency lever than streaming** on Sonnet 5 / Opus 5.5. The notebook (written for Opus 4.8) does not cover this.
- Note: Opus 5.5 at default effort did *not* think on C-105 (Step 10), while Sonnet 5 at default does here. Adaptive thinking is per-model and per-prompt, so it must be measured and not assumed.

## Step 12 — Lever 5, parallelism (cell 33): Sonnet 5 structured, default effort, 6 contracts

| Run | Wall-clock | p50 / contract | $ / contract | Accuracy |
|---|---|---|---|---|
| Sequential | 18 s | 3.0 s | $0.0055 | 30/30 |
| Parallel (warm-first, 4 workers) | 10 s | 3.5 s | $0.0055 | 30/30 |

- Parallelism cut batch wall-clock 1.8× (one warm-up call, then two waves of 4 — not 4×), left cost unchanged, and made **p50 slightly worse** (+0.5 s, concurrent requests). It is a throughput lever for the 248K estate, not a score lever.
- Cell 33 printed only wall-clock. **Fixed** (notebook + `.py`): it now also prints p50 and $/contract for both runs.
- The cache was already warm from earlier calls (the server keeps it for 5 min after the last read), so neither run paid a write. The cell's warm-first logic is not exercised in this sequence.
- **Single structured Sonnet call already meets all three SLAs at lab scale**: 100%, p50 3.0 s, $0.0055. Its score vs v0 ≈ 50×(0.197/0.0055) + 50×(51.2/3.0) ≈ 2,640. Effort is still at default (thinking on), so there is room left on latency.

## Step 13 — Lever 6, Batch API lane (cell 35)

- Local cost model only (`RUN_BATCH = False`). It reuses cell 33's measured parallel cost ($0.0055) instead of re-running that cell: interactive $0.0055/contract → batch $0.0028/contract. The 6 requests build correctly (model, max_tokens, system, messages, output_config).
- `claude.batch_api` is **False on this setup** (gateway key), so live submission would be skipped even with `RUN_BATCH = True`. The 50% figure is the list discount, not measured here.
- Batch is a **COGS lever, not a score lever**: the score is on per-contract p50, and batch latency is minutes to hours. The relevant estate economics is a blend, ~5% interactive + ~95% batch ≈ 0.525× interactive cost ($0.0029/contract with the cell 33 config).
- Cache hits inside a batch are best-effort (ordering and concurrency are not ours), so the batch discount and the cache discount do not stack predictably.

## Step 14 — Sprint config A (cells 38–39): Sonnet 5, 1 structured pass, cache, max_tokens 1000, effort low

Protocol for every sprint config: one unscored warm-up call per model, so scored runs are cache-warm (production steady state); then 2 runs on the 6 sample contracts. The holdout stays unseen until the final config. The default CONFIG (= v0) was not re-run; the frozen baseline is the denominator.

| Run | Score | Accuracy | p50 | $ / contract |
|---|---|---|---|---|
| 1 | 3,838 | 30/30 | 1.71 s | $0.0042 |
| 2 | 3,796 | 30/30 | 1.77 s | $0.0042 |

- **Median score ≈ 3,817.** All traps solved in both runs; cost is very stable, p50 varies by ~0.06 s.
- `effort="low"` vs default effort (Step 12): p50 3.0 s → 1.7 s, $0.0055 → $0.0042, accuracy unchanged. It is the single biggest gain after the round-trip collapse and structured output.
- The score is cost-driven: cost ratio 0.197/0.0042 ≈ 47 → ~2,350 points; latency ratio 51.2/1.74 ≈ 29 → ~1,470 points.
- Scores are inflated relative to the lab's leaderboard because our Opus 5.5 baseline is expensive (Step 7).

## Step 15 — Sprint config B: Haiku 4.5 only (same as A otherwise; effort not sent to Haiku)

| Run | Score | Accuracy | p50 | $ / contract |
|---|---|---|---|---|
| 1 | 8,085 | 29/30 (97%) | 1.48 s | $0.0016 |
| 2 | 7,858 | 29/30 (97%) | 1.57 s | $0.0016 |

- **Median score ≈ 7,970**, about 2× config A, because cost drops 2.6× ($0.0042 → $0.0016) and the score is cost-driven.
- **Same miss in both runs: C-106 `risk_tier` = HIGH (gold MEDIUM).** Haiku extracts both inputs correctly (`change_of_control` false, cap null, citing §5 and §6) but misapplies the rubric: one red flag → MEDIUM. It is a reasoning slip on a deterministic rule, not a reading error.
- Passes the 90% gate with thin margin: on 30 checks, 3 more misses fail it. The holdout has only 10 checks, so a single miss there puts the score at exactly 90%.
- Not adopted in the notebook yet; tested via a runner override. Cell 38 still holds config A.

## Step 16 — Sprint config D: Haiku 4.5 + risk rubric computed in code

- New option `derive_risk_tier` in cell 38 (notebook + `.py`, default `False`). `risk_tier` is recomputed from the two extracted red flags with the playbook rule, reusing the grader's parsers (`_as_bool`, `_normalize_cap`). Incomplete outputs are left untouched for the grader to fail. Local check: the rule reproduces all 6 gold tiers and turns Haiku's C-106 output into MEDIUM.
- This is not hardcoding: the rule is the written spec and applies to any contract. It only fixes rubric slips, not misread clauses.

| Run | Score | Accuracy | p50 | $ / contract |
|---|---|---|---|---|
| 1 | 8,507 | 30/30 | 1.31 s | $0.0015 |
| 2 | 8,326 | 30/30 | 1.39 s | $0.0015 |

- **Median score ≈ 8,417, accuracy back to 100%.** The p50 gain over B (1.5 → 1.35 s) is within run-to-run noise; the rule itself costs nothing.
- Config C (triage routing) is moot on this sample: Haiku alone now gets 30/30, so a triage call would only add ~1 s and ~$0.0008 per contract.
- Cosmetic: the leaderboard line lists `effort-low` although effort is not sent to Haiku.

| Config | Median score | Accuracy | p50 | $ / contract |
|---|---|---|---|---|
| v0 baseline | 100 | 100% | 51.2 s | $0.1974 |
| A — Sonnet, 1 pass, cache, effort low | 3,817 | 100% | 1.74 s | $0.0042 |
| B — Haiku, same | 7,972 | 97% | 1.53 s | $0.0016 |
| D — Haiku + rule in code | 8,417 | 100% | 1.35 s | $0.0015 |

## Step 17 — Config D frozen in cell 38

- Cell 38 (notebook + `.py`) now holds config D: Haiku for every contract, no triage, cached playbook, one structured pass, `max_tokens` 1000, `derive_risk_tier` on, sequential. `effort: "low"` stays in the config; it is skipped for Haiku and applies if the model is switched to Sonnet or Opus.
- No further tuning on the sample from here. Next: the holdout (cell 41), run once on this frozen config.

## Step 18 — Holdout (cell 41): config D, run once

`RUN_HOLDOUT = True` set in cell 41 (notebook + `.py`). One unscored warm-up call on a sample contract, then one scored run. Holdout contracts were not read before the run.

| Contract | Fields | TTC | Cost |
|---|---|---|---|
| C-201 Vanta (fixed term, $75K cap with IP carve-out, free assignment, Ontario) | 5/5 | 1.6 s | $0.0016 |
| C-202 Quarry (auto-renewal, consent on change of control, $2M cap, Singapore) | 5/5 | 3.3 s | $0.0022 |

- **10/10 (100%), p50 2.5 s, $0.0019/contract, score 6,224.** No sign of overfitting on these two.
- C-202 was slower and pricier because Haiku's `evidence` turned into a long self-correcting paragraph about the risk rule ("However, re-reading… Rechecking…"). It landed on MEDIUM on its own; `derive_risk_tier` would have fixed it anyway. A tighter `evidence` description (or `maxLength`) would trim this tail.
- **Limits of this test:** 2 contracts, and both are simpler than the sample's traps (no amendment, no buried no-cap clause). This is weak evidence of generalisation, not proof. A larger, trap-dense holdout would be needed before production. With n=2, "p50" is the mean of two values, so the score is noisier than the sample's.

## Step 19 — Steering-committee slide (cell 43), with config D's sample report

Run on the frozen v0 baseline and config D sample run 2, both reused from saved results (no re-run).

| Metric | v0 | Config D | Delta |
|---|---|---|---|
| Accuracy | 100% | 100% | gate held |
| p50 / contract | 51.2 s | 1.4 s | 37× faster |
| Lab $ / contract | $0.1974 | $0.0015 | 130× cheaper |
| Estate COGS (248K) | $391,691 | $1,739 | $389,952 saved |
| Margin on $0.75 fee | −111% | 99% | |

Caveats the slide does not show:
- **The ×8 scale factor is applied to the whole per-contract cost**, but only the contract text grows with document length. For D, the cached playbook and the JSON output are fixed, so production cost is overstated (≈ $0.004–0.005 realistic vs $0.012 modelled). For v0, ~60% of cost is generated prose that does not scale ×8 either, so "before" and the savings are inflated.
- 15/85 interactive/batch here vs ~5/95 in the Lever 6 text (cell 34); the slide prints its own assumption.
- The interactive SLA is judged on lab-length contracts; production-length latency is not measured.
- Cache writes and best-effort batch caching are ignored.
- The optimized side is robust to all of these: even pessimistically, its COGS stays far below the $4,960 cap. Whether v0 is loss-making depends on the scaling assumption (Step 20).

## Step 20 — Honest production scaling added to the slide (cell 43)

- Added `contract_tokens`, `scaled_cpc` and `honest_slide` to cell 43 (notebook + `.py`); the original slide is kept. Only the contract text is scaled ×8, billed as uncached input, using real token counts from `count_tokens` (free). Measured: **292 tokens per sample contract on Haiku 4.5, 474 on Opus 5.5**. v0 sends the contract twice and one-pass sends it once.
- Because v0's generated prose cannot be scaled without production runs, v0 is shown as a range: prose fixed (low) to everything ×8 (high, the original slide).

| Honest scaling | v0 (low – high) | Config D |
|---|---|---|
| Estate COGS (248K) | $55,544 – $391,691 | **$508** (slide: $1,739) |
| Margin | 70% – −111% | 99.7% |
| vs $4,960 cap | 11× – 79× over | 10% of cap |

- **The defensible claim changes**: v0 is not necessarily loss-making. Its margin depends on how its prose grows, which is unmeasured. What is certain is that it breaks the COGS cap by **at least 11×**. Config D uses ~10% of the cap.

## Summary — what was wrong and what we did

**Result:** v0 → config D (Haiku 4.5, cached playbook, one structured pass, risk rule in code). Accuracy 100% → 100% (holdout 10/10), p50 51.2 s → 1.35 s (38×), $0.197 → $0.0015 per contract (130×), median score ≈ 8,400. Estate COGS ≈ $508 with honest scaling, 10% of the $4,960 cap.

**Why Haiku:** once the output is schema-bound and the risk rule runs in code, Haiku 4.5 matches Sonnet 5's 100% on the sample (and scores 10/10 on the holdout) at 2.8× lower cost ($0.0015 vs $0.0042 per contract) with a slightly faster p50 (1.35 s vs 1.74 s), while Opus 5.5 brought no accuracy gain on any contract and costs about 5× more per call ($0.0083 warm), so the cheapest model that passes the eval wins.

### The pipeline (v0)

| Problem | Evidence | Fix | Result |
|---|---|---|---|
| Two serial passes; a briefing nobody reads, re-billed as input | 2 Opus calls, 44–60 s per contract | One pass | Round trip and its output gone |
| Opus 5.5 for everything, thinking on both passes | $0.197/contract, ~10× the cap | Model choice measured on the eval: Haiku passes | $0.0015/contract |
| 7.9K-token playbook re-billed at full price on every call | `cache_read_input_tokens` = 0 | `cache_control` on the system prompt | −62% on the call; ~7.9K tokens read back |
| Verbose free-text output + regex JSON | ~800 output tokens even after caching; output = 75% of cost | `output_config.format` schema, one-sentence `evidence` | ~140–220 output tokens, ~2 s |
| Default effort makes Sonnet 5 think on every call | TTC 3.5–5.2 s, TTFT 2–4 s | `effort="low"` (Sonnet/Opus) | p50 3.0 → 1.7 s on Sonnet, accuracy unchanged |
| Haiku misapplies the risk rubric (one red flag → HIGH) | C-106 wrong in both runs, 97% | Compute `risk_tier` in code from the two flags | 100%, at no cost |

### The instruments and the lab

| Problem | Fix |
|---|---|
| Stale prices (Sonnet 5 at Sonnet 4.6 pricing; Opus cache read at 0.1× instead of 0.05×) | `PRICING` updated, per-model `cache_read_mult` |
| `$/1K calls` multiplied by the number of runs; no p50 though the SLA is p50 | Mean cost; `TTC p50` column |
| TTFT stamped on the hidden thinking block | Stamp on the first `text` block |
| Grader gave an empty output 8/30 for free | Missing or mistyped field fails; explicit `null` still valid |
| Stale cache minimums (4096/2048) | Per model: Haiku 4.5 4,096, Sonnet 5 1,024, Opus 5.5 512 |
| Parallel demo printed only wall-clock | Also prints p50 and $/contract: parallelism is throughput, not p50 |
| Steering slide scaled the whole cost ×8 | Honest scaling of contract text only, from real token counts; v0 as a range |
| Comparing configs across cold/warm cache and single runs | Unscored warm-up, 2 runs per config, frozen baseline, holdout run once |

### Still open

- The holdout is 2 contracts, both simpler than the sample's traps: weak evidence of generalisation. Production needs a larger, trap-dense held-out set.
- Production-length latency is unmeasured (contracts ~8× longer); v0's production cost is only a range.
- Haiku's `evidence` can drift into long self-corrections (C-202, 3.3 s). A tighter description or `maxLength` would bound the tail.
- Batch API not testable on this setup (gateway key); the 50% is the list discount.
- Scores are not comparable to the lab leaderboard: our Opus 5.5 baseline (always thinking) is more expensive than the lab's Opus 4.8.
