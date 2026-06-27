---
description: Tear down a competitor — the keywords/traffic a domain ranks for, its buyer-intent terms, content gaps, and the switching demand to win.
argument-hint: "[competitor domain or product] [vs competitor2, ...]"
---

Use the **keyword-research** skill to run **Workflow 6 — Compare competitor / alternative positioning**.

Input: $ARGUMENTS

Pick the right tool(s) for what I gave you:

1. **If I named a competitor domain** (e.g. `competitor.com`): lead with **`ke_analyze_competitor`** (a domain teardown) — it pulls the keywords the domain ranks for with estimated traffic + SERP position, classifies intent, and clusters them to expose buyer-intent terms and content gaps. Pass `enrich: true` only when I want volume/CPC/competition added (extra ~1 credit per keyword, up to 100). Deepen with:
   - `ke_get_url_keywords` — what a specific high-value page (e.g. their `/pricing`) ranks for.
   - `ke_get_domain_traffic` — traffic + total ranking-keyword counts to size them up (or compare several domains at once).
   - `ke_get_domain_backlinks` / `ke_get_page_backlinks` — top backlinks (anchor + source) to read their authority and link strategy.
2. **If I only named a product + competitor names** (no domain): use **`ke_positioning_research`** with those `competitors` — it generates `product vs competitor`, `competitor alternative`, and `competitor pricing` terms and prices them.

Steps:
1. **State the credit estimate** for whatever tools you'll use: `ke_analyze_competitor` ≈ `num × 2` (+ up to 100 if `enrich:true`); domain/URL keywords `num × 2`; traffic `2 per domain/URL`; backlinks `1 per backlink`; `ke_positioning_research` ≈ 1 credit per generated keyword.
2. **Credit gate + plan:** every one of these spends credits only with `allowLiveApi: true`, and all of them (except `ke_positioning_research`, which uses only `get_keyword_data`) require a **Gold or Platinum** plan — a `402` means insufficient plan/credits, so surface it, don't retry. Check `ke_get_credit_balance` first for any run >100 credits.
3. Read for volume/traffic on `[competitor] alternative` and `[competitor] pricing` and the competitor's high-traffic commercial terms — high-intent switchers actively shopping, and gaps you can take.
4. Deliver the strongest competitor-conquesting angles, the comparison/pricing pages worth building, the content gaps to fill, and the differentiation hook the search language implies. Report `credits_consumed` for live runs.

Remember: `estimated_monthly_traffic`/`serp_position` are directional; competition is Google Ads advertiser competition, not SEO difficulty; don't invent competitor numbers without a live run.
