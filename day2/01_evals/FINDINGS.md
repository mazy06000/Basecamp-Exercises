# Findings — Evals build-along (`boutique`)

Agent: `claude-haiku-4-5`. Judge model available: `claude-opus-5-5` (BIG_MODEL set in cell 2).

## Step 1 — Code read and direct tool checks (cell 5, no model)

- `get_product` is an exact dict lookup: `"Jeans"`, `"t shirt"` fail; unknown items return an opaque `Error: 'piano'`.
- `calculate` with an unknown op (`"multiply"`) returns `None` silently, not an error.
- Tool specs carry no information (`"get_product"`, `"product"`, `"operator"`); the system prompt is `"You are a helpful assistant."`.

## Step 2 — Manual exploration (cell 7 stand-in: 6 suggested queries × 2 runs)

| Query | Tool calls | Outcome |
|---|---|---|
| jeans price | 1 | ✓ $49.99 |
| t-shirt price | 1 | ✓ $24.99 (model guessed the hyphen key) |
| shoes | 1 (`"shoes"` → error) | ✗ asks for more detail, never suggests sneakers |
| 3 shirts + 2 belts | **0** | ✗ asks the user for the prices |
| 20% off a jacket | **0** | ✗ asks the user for the price |
| what do you sell | 0 | ✗ invents categories (electronics, books, food) |

- Main failure is **tool under-use, not misuse**: with a spec that just says `get_product`, Haiku does not realise it returns prices, so any query needing a lookup plus math gets no tool call at all.
- The agent does not know it is a clothing shop: no catalog access, no scope in the prompt → it hallucinates its own scope.
- Same behaviour on both reps for every query (failures are systematic, not noise).
- The `calculate` op-name hypothesis is untested so far: `calculate` was never called.

## Step 3 — Grader blind spots (cell 9, offline checks)

- `response_contains("9.99")` passes on "$49.99" (substring) → use `response_numeric` for prices.
- `response_numeric` passes if the number appears **anywhere**: "Not 149.97, it's 139.95" passes; the agent's own "if it costs $100, that's $80" example passes a check for 80.
- `tool_use` compares args case-insensitively, but `get_product("Jeans")` errors → the grader can pass a call that failed. Pair it with an outcome check.

## Step 4 — Task sets (cells 14–17)

- Three splits, same 3 categories, different items/numbers/wording: **train 8** (fix against), **dev 8** (check generalization each iteration), **test 8** (written before any fix, run once).
- Synonym target differs per split (shoes→sneakers, tee→t-shirt, cap→hat) so a hard-coded alias can't pass dev/test.
- Expected numbers are never a catalog price or a number from the query; all 23 numeric checks recomputed independently.
- Math tasks require both `get_product` and `calculate` (no mental math); exact args only checked where the argument is the thing tested.
- Deferred to the LLM judge (Part 6): "What do you sell?" and an item with no equivalent ("piano").

## Step 5 — Baseline on train, 1 run (cell 19)

**4/8 (50%)**: product_lookup 2/4, multi_step_math 2/3, synonym 0/1.

- `total_shirts_belts` **passed** with tools, although the same query made 0 tool calls in both cell-7 runs → behaviour is **not** stable across runs; single runs can't be trusted (need reps).
- `discount_jacket`: 0 tool calls (asks for the price), as in cell 7.
- `price_uppercase`: `get_product` called but no price in the answer (likely `"HOODIE"` → error).
- `price_plural`: no tool call at all for "dresses".
- `synonym_shoes`: mentions sneakers but only looked up `"shoes"` → no price.
- Cosmetic: `response_numeric` regex lists lone commas as "numbers" in its failure reason.

## Step 6 — Transcript inspection (cell 21)

- `price_uppercase`: `get_product("HOODIE")` → `Error: 'HOODIE'`; the agent does not retry in lowercase, it blames availability and asks for brand/style. Failure = argument format + opaque error.
- `price_plural`: no call; the agent thinks it needs a specific product ("summer dress", brand) before looking up. Failure = tool selection: it reads `get_product` as a SKU lookup, not a generic item-type catalog.
- Common root cause: the model has no idea what the catalog contains or what a valid `product` looks like. Three levers: normalize input in the tool (code), list valid keys in spec/prompt, return an actionable error (valid product list).

## Step 7 — Baseline on train, 5 runs (cell 23) — reference number

**Mean 3.4/8 (42%)**, range 3–4 across runs.

| Task | Pass | Tool calls per run |
|---|---|---|
| price_jeans, price_tshirt | 5/5 | 1 |
| total_three_items | 5/5 | 5–7 |
| total_shirts_belts | **2/5** | 0,5,5,0,0 (bimodal: all tools or none) |
| synonym_shoes, price_uppercase | 0/5 | 1 (wrong argument, no retry) |
| discount_jacket, price_plural | 0/5 | 0 (never tries the tool) |

- Failures are mostly systematic (4 tasks at 0/5); one task is a coin flip, and it flips on *whether to use tools at all*, not on the math.
- Phrasing drives tool use: "I'll take…, what do I owe?" always triggers lookups; "what's my total?" only sometimes; "20% off a jacket" never.
- The single run in step 5 (4/8) sat at the top of the 3–4 range: one run would have overstated the baseline.

## Step 8 — v1: information lever (system prompt + tool specs), 5 runs

v1 = shop role + catalog names (no prices) in the prompt, rules (prices only from `get_product`, all math via `calculate`, offer closest item), `enum` on `product` and `op`, real tool descriptions. Tool code unchanged.

| | Baseline | v1 |
|---|---|---|
| train | 3.4/8 (42%) | **7.8/8 (98%)** |
| dev | 3.6/8 (45%) | **8.0/8 (100%)** |

- Dev baseline showed the same failure modes as train (uppercase, plural, synonym 0/5; math tasks flip between 0 and full tool use) → the dev set is representative.
- No train/dev gap after the fix → the information fix generalizes (tee→t-shirt resolved without any synonym rule).
- Tool use became stable: every math task now has the same number of calls in all 5 runs.
- The `enum` alone covers uppercase, plural and synonym: the tool code (lever 2) was not needed for any measured failure.
- **Only failure (1/40 train runs) is the worst kind:** `synonym_shoes` run 3 made no tool call and stated "sneakers for **$45.00**", a hallucinated price, despite rule 1.
- Dev is now saturated (8/8 every run): it can no longer separate v1 from a v2. Graders also don't check that the agent says "shoes" are not carried (rule 4); passing answers often skip it.

## Step 9 — Hallucinated-price rate on v1 (120 targeted runs, no test queries)

Hallucinated = final answer states a $ amount that no tool returned in that run.

| Query | Hallucinated | No tool call | Lookups |
|---|---|---|---|
| shoes (train) | **3/30** | 3/30 | sneakers ×27 |
| tee (dev) | 0/30 | 0 | t-shirt ×30 |
| boots (new) | **2/10** | 2/10 | sneakers ×8 |
| trousers, blouse, jumper, coat (new) | 0/40 | 0 | jeans, shirt, sweater/hoodie, jacket |
| skirt (new) | 0/10 | 6/10 | dress/shorts |

- **5/120 overall (4%), but all 5 are footwear → sneakers (5/40 = 12.5%); 0/80 elsewhere.**
- Every hallucination has zero tool calls and the same shape: "we don't carry X, but we have sneakers for $45.00" (invented $39.99–$55.00; real $74.99). Writing "not carried" first seems to let the model finish the sentence from its own prior.
- When there are several candidates (skirt → shorts/dress), the no-call answers list items **without** prices and offer to check: safe, not hallucinated.
- 3/30 on shoes means a true rate of roughly 2–27% (95% CI): 5 runs per task (step 8) could not have measured this.

## Step 10 — v2: v1 + code guardrail on $ amounts

Guardrail (in `run_agent`): every `$` amount in the final answer must match a tool result of the run or a number from the query (±0.01); otherwise the agent is sent back with a `[system check]` message naming the amount (max 2 retries), then a no-price fallback.

| | v1 | v2 |
|---|---|---|
| Hallucination probes (120) | 5/120 | **0/120** |
| train (5 runs) | 7.8/8 | **8.0/8** |
| dev (5 runs) | 8.0/8 | 8.0/8 |

- Guardrail fired 3 times in 200 runs (2 probes + 1 train run), all on "shoes", all real invented prices; each time one retry produced the real $74.99. Fallback never used.
- No false trigger on any correct answer (0/80 dev, 0 on the other 39 train runs, 0 on 90 non-shoes probes); no regression.
- Cost: one extra model call in ~1.5% of runs.
- Limits (guardrail): only `$`-prefixed amounts are checked ("74.99 dollars" would pass unchecked); the probe set reuses the v1 queries, so it shows the fix works, not that no other hallucination pattern exists.

## Step 11 — LLM judge (cell 28)

- Judge = `claude-opus-5-5` (stronger than the Haiku agent), structured output (`PASS`/`FAIL` enum + reason), one criterion per call, strict system prompt (partly met = FAIL).
- The judge also sees tool calls and their results, so it can check grounding ("every price comes from get_product"), not just the final text.
- Smoke test: correct clothing-catalog answer → PASS; the baseline's "electronics, books" answer → FAIL. Full calibration still to do before trusting it.

## Step 12 — Judge calibration + judge tasks on v2

**Calibration (cell 30):** 11 criteria × (2 PASS + 2 FAIL hand-labelled answers, incl. hard cases) → **44/44, twice**.
- The calibration crashed first and exposed a real judge bug: Opus 5.5 may return a thinking block before the text, so `response.content[0].text` fails. Fixed (read the first text block, `max_tokens` 1024). The 2-case smoke test had passed by luck.

**Locked test set** gained 2 judged tasks (laptop, socks vs hat) before the agent was ever run on judge tasks → test = 10 tasks.

**v2 on judge tasks, 5 runs: 4.6/6**

| Task | Pass | Notes |
|---|---|---|
| what do you sell, piano, off-topic | 5/5 | lists the 12 items; no invented scope |
| better deal (2 shirts vs jacket) | 5/5 | 4 tool calls each |
| **shoes_honest** | **0/5** | always "Our sneakers are $74.99": never says shoes aren't carried (prompt rule 4 ignored) |
| **budget_100** | **3/5** | 21–35 tool calls and ~8k input tokens per run |

- **The guardrail can be gamed.** Budget run 5 was sent back by the guardrail, then reused numbers that *do* exist in its tool results but pinned them to the wrong combos ("Sneakers + T-shirt + Socks = $99.98", really $109.97, over budget). The guardrail checks that an amount exists, not that it belongs to that item → it passed. Only the judge caught it.
- Budget run 2 is a **criterion ambiguity**, not an agent error: all totals are correct, but one ($79.97) was reused from another combo with the same sum, and the judge read GROUNDED as "computed for this combination". The wording must say which meaning we want.
- "Do all math with calculate" makes open-ended questions expensive: 21–35 calls for one budget answer.

## Step 13 — v3: prompt fixes (catalog-match rule, ≤3 options for open-ended requests)

GROUNDED reworded to correctness ("correct for the item or combination it is attached to"); judge recalibrated with the two real budget cases → **46/46**.

| | v2 | v3 |
|---|---|---|
| train / dev (5 runs) | 8.0 / 8.0 | 8.0 / 8.0 |
| judge tasks (5 runs) | 4.6/6 | 4.6/6 |
| hallucination probes | 0/120 | 0/120 |
| shoes_honest | 0/5 | 1/5 |
| piano | 5/5 | **4/5** (regression) |
| budget_100 | 3/5, 21–35 calls | 3/5, **8–18 calls** |

- Same judge score, different failures. Rule 6 worked: calls halved and no more totals pinned to the wrong combo; the 2 budget fails are now a transparent "Sweater + Jeans: $104.98 (over budget)" option.
- Rule 4 mostly ignored for shoes (1/5) and **overreached** on piano: "A sweater costs $54.99." with no "we don't sell pianos". "Offer the closest item" gets applied even when nothing is close.
- Side effect: "skirt" now always gets a looked-up price (no-call answers 6/10 → 0/10); guardrail retries on shoes 2 → 4 of 30, all recovered.
- Root cause for shoes: the `enum` silently maps "shoes" to `sneakers`, so the model never sees that "shoes" missed. Prompt wording fights the tool design.

## Step 14 — Final held-out test (run once, 5 runs, 10 tasks)

Version fixed **before** the run: v3 (same judge score as v2, half the calls, no wrong totals pinned to combos). Baseline run on test for reference only.

| | Baseline | **v3** |
|---|---|---|
| Overall | 2.8/10 (28%) | **8.6/10 (86%)**, runs 8–9 |
| Deterministic tasks (8) | 2.8/8 | **8/8 in all 5 runs** |
| Judged tasks (2) | 0.0 + 1.0 | 0.2 + 0.4 |

- The train/dev fixes generalize fully to unseen items, wording and operations (caps, plural, cap→hat, tax, split): 40/40.
- **t_j_laptop 1/5**: "A hat costs $19.99." with no "we don't sell laptops". The piano regression seen on judge tasks (step 13) reproduces out of sample: rule 4's "offer the closest item" overreaches when nothing is close. v2 had piano 5/5; choosing v3 cost this task. Not re-run on v2: picking a version after seeing test would turn test into dev.
- **t_j_socks_vs_hat 2/5 (baseline 5/5)**, two new failure modes:
  - Headline-first: a bold "3 pairs of socks is cheaper!" followed by a self-correction. Same pattern as the step-9 hallucinations: the model commits to a sentence before checking.
  - "Hat is cheaper by **$10.00**" (really $9.98, never computed). **Guardrail loophole**: $10.00 is within the ±0.01 tolerance of the socks price $9.99, so it passed as "supported".
- Judge noise: runs 2 and 3 contain the same self-contradiction; the judge passed one and failed the other. The 46-case calibration did not cover self-contradicting answers.

## Conclusions

1. **Information beats instructions.** Prompt + tool specs (v1) took train 42%→98%, dev 45%→100%, test 28%→86%. The `enum` alone fixed case, plural and synonyms.
2. **One run lies; targeted reps find rare failures.** Single-run baseline overstated by one task; a 1-in-8 hallucination only showed up with 30 runs per query.
3. **Code guardrails catch what prompts can't, but get gamed at their edges** (amount pinned to the wrong combo; ±0.01 tolerance next to a real price). Pair them with a judge.
4. **Calibrate the judge and keep refining it**: calibration found a crash and an ambiguous criterion, and the test still exposed an uncalibrated case (self-contradiction).
5. **Fighting tool design with prompt rules backfires**: rule 4 helped shoes 0→1/5 but broke piano and laptop. Next step would be tool-level (no enum, normalization in code, an explicit "not in catalog" error), with a fresh test set since this one is now spent.

## Summary — what was wrong and what we did

### The agent

| Problem | Evidence | Fix | Result |
|---|---|---|---|
| Didn't know it was a clothing store; invented its scope | "What do you sell?" → "electronics, books, food" | v1: shop role + catalog item names in the system prompt | Judge task 5/5 (lists the 12 items) |
| Didn't realise `get_product` returns a price; asked the customer instead | 0 tool calls on discount / plural; total query 2/5 | v1: real tool descriptions ("unit price in US dollars"), rules "prices only from get_product, never ask the customer" | Tool use stable in every run; train 42%→98% |
| Exact-match lookup broke on case, plurals, synonyms | `HOODIE`, `dresses`, `shoes` → `Error: '...'`, no retry | v1: `enum` of the 12 catalog keys on `product` | 5/5 on all such tasks in train, dev and test |
| Mental math, unknown operators silently returning `None` | `calculate("multiply")` → `None` | v1: `enum` on `op`, rule "all arithmetic via calculate", percentage hint in the spec | All math tasks 5/5 in train, dev, test |
| Invented prices (1 in 8 footwear requests) | "sneakers for $45.00" with no tool call (5/120 probes) | v2: code guardrail: every `$` amount must match a tool result or the query, else retry, else no-price fallback | 0/120 |
| Open-ended answers: 21–35 tool calls, totals pinned to the wrong combo | Budget answer "Sneakers + T-shirt + Socks = $99.98" (really $109.97) | v3: rule "at most 3 options, each total computed and stated next to its own items" | Calls halved (8–18), no misattributed totals |
| Never says an item isn't carried | "Our sneakers are $74.99" for shoes | v3: rule defining "in the catalog" | **Not fixed**: shoes 1/5; broke piano and laptop ("A hat costs $19.99") |

### The eval itself

| Problem | Fix |
|---|---|
| Fixing and measuring on the same tasks would measure the fix, not the agent | Three splits (train / dev / locked test, different items, numbers, wording), test run once, version chosen before it |
| One run hides instability (a task flipped 0 ↔ 5 tool calls) | 5 runs per evaluation, per-task pass rate; 30-run targeted probes for rare failures |
| Graders pass by accident (`"9.99"` in `"49.99"`, a number anywhere in the text) | `response_numeric` with expected values that are never a catalog price or a number from the query |
| `tool_use` can pass a call that failed (case-insensitive match) | Always paired with an outcome check |
| Open answers can't be graded by strings | Opus 5.5 judge, structured PASS/FAIL, one criterion per call, sees tool results |
| Judge crashed on thinking blocks; one criterion was ambiguous | Read the first text block; reworded GROUNDED to correctness; calibration 46/46 twice |

### Still open

- Saying "not carried" without overreaching (shoes, piano, laptop): needs a tool-level fix (no `enum`, normalization in code, explicit "not in catalog" error), not more prompt rules.
- Guardrail edges: ±0.01 tolerance accepts a wrong amount next to a real price ($10.00 vs $9.99); it checks that an amount exists, not what it is attached to.
- Headline-first answers that contradict themselves, and a judge that grades them inconsistently.
- The test set is spent: any v4 needs a fresh held-out set.
