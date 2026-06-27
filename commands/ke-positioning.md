---
description: Research product positioning angles — ICP, wedge, and against-whom — backed by intent-scored keyword evidence.
argument-hint: "[product] [for audience] [vs competitors]"
---

Use the **keyword-research** skill to run **Workflow 3 — Research product positioning**.

Input: $ARGUMENTS

Steps:
1. Parse the product, the `audience`, and any named `competitors` from the input (ask if the product is missing).
2. Plan first and **state the credit estimate**: `ke_positioning_research` generates ≈ 10 + 3×competitors keywords at ~1 credit each.
3. **Credit gate:** call `ke_positioning_research` with `allowLiveApi: true` only when I've clearly asked to run it live. Otherwise lay out the plan and stop.
4. Read `best_angles` and clusters: `commercial` angles → headline / landing-page claims; `audience/service` angles → which vertical/ICP to lead with; competitor `vs`/`alternative` terms → the switching story.
5. Deliver **2–3 positioning hypotheses** (each: who it's for, the wedge, against whom) tied to specific keyword evidence (volume · CPC · competition), plus next validation steps. Report `credits_consumed` for live runs.

Remember: competition = Google Ads advertiser competition, not SEO difficulty; `opportunityScore` is a plugin heuristic for sorting, not truth.
