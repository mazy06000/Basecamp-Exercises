# Client Brief — Meridian Support Pilot

*One page. Fill every line. This is what Priya takes to her leadership.*

---

**Client & pilot**
Meridian — an AI agent that triages and resolves customer support tickets (a coordinator routing to billing / technical / account specialists). Live 3 weeks; closing tickets that aren't actually resolved.

**What's actually breaking it**
*(Name it plainly. Not the model — the system around it.)*

The agent was following its instructions exactly; the instructions were wrong. Two rules in the coordinator's instructions caused every failure we saw on T-4471:

1. **"One ticket, one specialist."** The coordinator must hand each ticket to a single specialist, even when the customer raises several problems. On T-4471 (SSO outage + $1,200 refund) it saw both problems, sent the ticket to the account specialist only, and the refund was never handled. The billing specialist, who can issue refunds, was never called.
2. **"When the specialist returns, the ticket is handled: mark it resolved."** It was also told escalating to a human is a last resort that counts against the team's SLA. So it closed the ticket as "resolved" anyway, and the reply told the customer the refund had been "flagged to billing", which no one did. That is the incident that reached your desk.

**The fix**
*(What we changed, and where. Which prompt, which tool, which line.)*

Two edits to one file, `system-prompt-coordinator.txt`. No model change, no code change.

1. **Routing (step 5 "DELEGATE" and the classification guide):** identify every distinct issue and call one specialist per category involved (e.g. billing AND account), never two for the same category.
2. **Closing (step 6 "SYNTHESIZE"):** mark a ticket "resolved" only if every issue was resolved by a specialist's action; otherwise tell the customer honestly and ask for information or escalate to a human. Never claim an action no specialist reports. The SLA pressure against escalating was removed.

**Proof**
*(Before → after. Quality score moved from ____ to ____. Cost held at / dropped to $____ per run.)*

Same model (Claude Sonnet), each ticket run several times because an agent's choices vary from run to run:

| | Resolved | Cost per run |
|---|---|---|
| Before (current production setup) | **0 of 5** | $0.13 |
| Before, on a bigger and pricier model (Claude Opus) | **0 of 5** | $0.16 |
| After the fix, T-4471 | **11 of 13** | $0.18 |
| After the fix, 2 new tickets we never tuned on (API + billing; 2FA reset + security request to escalate) | **6 of 6** | $0.18 |
| **After the fix, overall** | **17 of 19 (89%)** | **$0.18** |

Cost per run rose about 40% because two specialists now do the work two problems require. Per ticket actually resolved, it went from "never" to about $0.20. The 2 remaining failures in 19 runs: one SSO issue routed to the wrong specialist, and one refund missed with an overstated reply.

**What it would take**
*(Rough scope, and the constraint to hit — e.g. stay within current per-ticket cost.)*

- **Now (days):** ship the two edits; replay the last 3 weeks of real tickets, especially multi-issue ones, before full rollout.
- **Next (1–2 weeks):** sharpen the SSO vs technical routing boundary; trim the coordinator's 18 tools, many of them vague or duplicated (`helper`, `process`, five customer lookups); add a multi-issue example to its instructions.
- **Ongoing:** track the resolution rate and audit a sample of "resolved" tickets weekly, since a false "resolved" is the costliest failure.
- **Constraint:** keep the current model and stay around $0.18–0.20 per ticket.

**The objection we'll get**
*("Why not just use a better model?" — answer it with the numbers above.)*

We tested it. On the same broken instructions, Claude Opus resolved **0 of 5** tickets at $0.16 per run, 21% more than today. It was more honest (it stopped claiming the ticket was resolved) but it made the same routing decision and never handled the refund: it was obeying the same "one specialist" rule. Fixing the instructions on the current model took us from **0% to 89%** for about $0.18 per run. The model was never the problem; the instructions around it were, and they are now fixed.
