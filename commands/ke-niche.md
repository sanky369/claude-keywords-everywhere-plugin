---
description: Find growing, under-served niche / startup-idea opportunities from seed topics using Keywords Everywhere data.
argument-hint: "[seed topic(s), comma-separated]"
---

Use the **keyword-research** skill to run **Workflow 1 — Find growing niche ideas**.

Seeds: $ARGUMENTS

Steps:
1. If no seeds were given, ask for 2–4 specific seeds in the buyer's language (e.g. "invoice software for plumbers", not "vertical SaaS billing").
2. Plan first: pick the seeds, set `ideasPerSeed` ~12–15, `minVolume` ~100, `maxCompetition` ~0.75, `maxKeywords` ~100, and **state the credit estimate out loud**. `ke_discover_niche_opportunities` runs a two-step pipeline (expand seeds via related+PASF, then price the deduped ideas via `get_keyword_data`), so the cost is `seeds × ideasPerSeed × 4` to expand **+ up to `maxKeywords`** to price. Lower `maxKeywords` to cap the second step.
3. **Credit gate:** do NOT spend credits unless I clearly asked to run live research. `ke_discover_niche_opportunities` only spends credits when called with `allowLiveApi: true`. If I asked to run it, call `ke_get_credit_balance` first when the estimate is >100 credits, then run. This tool (related/PASF expansion) needs a **Gold or Platinum** Keywords Everywhere plan — if the account lacks it the call returns a clear `402`; surface that rather than retrying.
4. Read for clusters with rising `growthSignal` + meaningful volume + non-saturated competition. Don't dump a table.
5. Deliver the structured output contract: top opportunities, keyword evidence (volume · CPC · competition), interpretation, intent, business angle, and next validation steps. For live runs, report `credits_consumed` and remaining balance.

Remember: competition is Google Ads advertiser competition (a commercial signal), NOT SEO difficulty. `opportunityScore`/`growthSignal` are plugin heuristics, not API fields.
