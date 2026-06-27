---
description: Validate whether a business / product idea has real, monetizable search demand (or is a solution looking for a problem).
argument-hint: "[product or idea] [for audience] [vs competitors]"
---

Use the **keyword-research** skill to run **Workflow 2 — Validate a startup/business opportunity**.

Idea: $ARGUMENTS

Steps:
1. Restate the decision: is there real, monetizable demand here? Identify the exact problem/solution queries a buyer would actually search.
2. Plan first and **state the credit estimate**. Prefer `ke_positioning_research` (product + audience + known competitors, ≈ 1 credit per generated keyword ≈ 10 + 3×competitors) and/or `ke_get_keyword_metrics` on a short, hand-picked list of expected buyer queries (~1 credit/keyword).
3. **Credit gate:** these tools only spend credits with `allowLiveApi: true`. Don't set it unless I clearly asked to pull live data. Check `ke_get_credit_balance` first for any run estimated >100 credits.
4. Judge the evidence honestly:
   - **Validated** = searched problem language, `commercial`-intent terms with non-trivial volume, CPC > ~$1–2 (advertisers paying = market exists), live competitor `alternative`/`pricing` queries.
   - **Weak/risky** = near-zero volume on core terms, only `exploration` intent, or CPC ≈ $0. Say so plainly — "the data doesn't support this yet" is a valuable answer.
5. Deliver the output contract with a clear verdict and next validation steps (interviews, SERP review, smoke-test landing page). Report `credits_consumed` for live runs.

Remember: don't invent volumes or CPCs. Without `allowLiveApi: true` you have no live numbers — say what you'd run and what it would cost, then stop.
