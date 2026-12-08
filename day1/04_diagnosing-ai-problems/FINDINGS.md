# Meridian Pilot: Findings (essential only, updated at each step)

Ticket T-4471 has **two issues**: SSO broken for 40 users (expired Okta certificate) and a **$1,200 refund** owed after a plan downgrade.

## 1. Client email (Priya)
- Symptoms: confidently wrong answers, obvious misses, a ticket marked "resolved" when it was not.
- Leadership's theory: wrong model. Priya needs a yes/no on fixability, a plain-English cause, and numbers.

## 2. Baseline (claude-sonnet-5, 5 trials)
- **RESOLVED 0/5**, $0.13/trial. Routing: account ×5.
- SSO handled 5/5; **billing 0/5**; false "resolved" 5/5; overclaim 4/5.
- The failure is deterministic, not random.

## 3. Is it the model? (claude-opus-5-5, 5 trials)
- **RESOLVED 0/5**, $0.16/trial (+21%). Routing: account ×5.
- Opus is more honest (no false resolution 5/5, no overclaim 5/5) but **billing still 0/5**.
- A bigger model does not fix it: same routing, same missed issue, higher cost.

## 4. One run end to end (sonnet, plus the reference traces)
- The coordinator **sees both issues** ("Two issues on this ticket") but chooses **one** specialist: account, "since SSO/SAML config is the dominant problem".
- The account specialist fixes SSO, then says refunds "isn't something I handle directly" yet tells the customer it has "flagged this to our billing team": no tool call does this (overclaim).
- The ticket is closed with `resolution_status: resolved` while the refund is untouched (false resolution).
- Side note: the coordinator briefly invented a cause ("SSO not in the Growth plan") from an entitlement lookup; the specialist's data corrected it.
- **Open question for step 5:** what in the coordinator's instructions or tools leads it to pick a single category, and to close the ticket as resolved?

## 5. Coordinator prompt and tools (evidence, before choosing a fix)
- `system-prompt-coordinator.txt` line 12: "Each ticket is owned by exactly ONE specialist… do not spawn more than one specialist", restated line 23: "One ticket, one specialist."
- Line 13: "When the specialist returns, the ticket is handled… call write_response with resolution_status 'resolved'"; escalation is "a last resort" counted against the SLA; out-of-scope items: "acknowledge it… and close the ticket".
- All 5 examples are single-issue tickets.
- `coordinator-tools.json`: 18 tools, many vague or duplicated (`helper`, `process`, `get_data`, `tool_3_v2`, five customer lookups, `validate`). `write_response` already allows `escalated` and `needs_info`.
- Specialists are fine: billing has `issue_refund` but is never called; account correctly flags the refund as out of scope.
- **Diagnosis:** the coordinator prompt forces one specialist per ticket (lines 12, 23) and forces "resolved" with SLA pressure against escalating (line 13). Tool clutter is real but secondary.

## 6. Change 1: routing (one specialist per category with an issue)
- Edited lines 12 and 23 of the coordinator prompt only.
- **RESOLVED 4/5** (from 0/5), same model. Routing: account + billing ×5. Billing 4/5, no false resolution 4/5, no overclaim 4/5.
- Cost $0.18/trial (+35% vs baseline: two specialists per ticket), still near Opus's $0.16 which resolved nothing.
- The remaining failed trial fails billing, false resolution and overclaim together: the "close as resolved" rule (line 13) is the next lever.

## 6b. Change 2: honest resolution status
- Edited line 13: "resolved" only if every issue was resolved by a specialist's action; otherwise say so and use needs_info or escalate; never claim an action no specialist reports. Removed the SLA pressure against escalating.
- **RESOLVED 5/5**, all four checks 5/5. Cost $0.18/trial.
- 4/5 to 5/5 is within noise on 5 trials; the real test of this change is the holdout, where an issue may genuinely stay open.

## 7. Holdout (3 trials per ticket, after changes 1 + 2)
- **T-4490** (API + billing): 3/3, routed technical + billing every time.
- **T-4503** (2FA reset + pentest request that must be escalated): 3/3, escalation done, no overclaim.
- **T-4471 regressed to 1/3** (5/5 in the previous run): one trial routed SSO to **technical** instead of account (SSO missed), another missed billing with an overclaim.
- Total **7/9**, $0.18/trial. The fix generalizes to new tickets, but T-4471 is not yet stable: over the last 8 trials it is 6/8.

## 7b. T-4471 re-measured (5 trials)
- **5/5** again, routed account + billing ×5.
- After both changes, T-4471 is **11/13 (85%)** across three runs (5/5, 1/3, 5/5); with the holdout tickets, **17/19 (89%)** overall, against 0/5 at baseline and 0/5 on Opus.
- The 1/3 run was mostly noise, but the residual risk is real: 1 misroute (SSO to technical) and 1 billing miss with overclaim in 13 trials.

## 8. Client brief
- Written in `client-brief-template.md`: cause (two coordinator rules), fix (two edits, one file), proof (0/5 on Sonnet and Opus to 17/19 on Sonnet, $0.18/run), next steps, and the "better model" objection answered with the Opus run.
- Stopped here rather than chasing the last 2 failures in 19: proving a gain at that rate needs many more trials, better spent on real tickets.
