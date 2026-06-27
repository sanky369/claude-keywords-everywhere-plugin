---
description: Surface the money queries — buyer-intent keywords for ads, landing pages, and sales pages — ranked by willingness to pay.
argument-hint: "[product / topic] [for audience] [vs competitors]"
---

Use the **keyword-research** skill to run **Workflow 5 — Identify buyer-intent keywords**.

Input: $ARGUMENTS

Steps:
1. Restate the goal: the high-intent "money" queries worth targeting.
2. Plan first and **state the credit estimate**. Source the data with `ke_discover_niche_opportunities` (seeds; two-step `seeds × ideasPerSeed × 4` to expand + up to `maxKeywords` to price) or `ke_positioning_research` (product/audience/competitors; ~1 credit per generated keyword), then filter to `intent: commercial`.
3. **Credit gate:** these composites only spend credits with `allowLiveApi: true`. Don't set it unless I clearly asked to run live; check `ke_get_credit_balance` first for any run >100 credits. Note: `ke_discover_niche_opportunities` needs a **Gold or Platinum** plan (related/PASF); `ke_positioning_research` does not (it uses only `get_keyword_data`). A `402` means insufficient plan/credits — surface it, don't retry.
4. Prioritize buyer signals: `pricing`, `cost`, `best`, `top`, `vs`, `alternative`, `review`, `software/tool/platform`, `buy/hire/book/demo/trial`. Rank by **CPC** (proven willingness to pay) and `opportunityScore`.
5. Deliver a ranked buyer-intent shortlist with volume · CPC · competition and where each belongs (paid search vs. comparison page vs. pricing page). Report `credits_consumed` for live runs.

Remember: high CPC = advertisers already paying for that click (a real money signal); competition here is advertiser competition, not SEO difficulty.
