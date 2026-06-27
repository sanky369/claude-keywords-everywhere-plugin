---
description: Build SEO / content clusters (pillar + supporting topics) mapped to the funnel from seed topics.
argument-hint: "[seed topic(s), comma-separated]"
---

Use the **keyword-research** skill to run **Workflow 4 — Build content/SEO clusters**.

Seeds: $ARGUMENTS

Steps:
1. If no seeds were given, ask for 4–8 seeds around the topic.
2. Plan first and **state the credit estimate**. `ke_build_content_clusters` runs a two-step pipeline (expand seeds via related+PASF, then price the deduped ideas via `get_keyword_data`), so the cost is `seeds × ideasPerSeed × 4` to expand **+ up to `maxKeywords`** to price (start with `ideasPerSeed` ~12, `maxKeywords` ~100). Lower `maxKeywords` to cap the pricing step.
3. **Credit gate:** `ke_build_content_clusters` only spends credits with `allowLiveApi: true`. Don't set it unless I clearly asked to run live. Check `ke_get_credit_balance` first for any run estimated >100 credits. It needs a **Gold or Platinum** plan (related/PASF expansion); a `402` means the plan/credits are insufficient — surface it rather than retrying.
4. Shape each cluster as **pillar page + cluster posts**, mapping posts to the funnel: `education` → TOFU/MOFU awareness; `commercial` → BOFU comparison/decision pages. Lead with the highest-volume head term as the pillar.
5. Deliver clusters with the pillar topic, 5–10 supporting article angles, target intent per piece, and the 1–2 BOFU pieces that should carry the conversion. Report `credits_consumed` for live runs.

Remember: `growthSignal`/`opportunityScore` are plugin heuristics; validate with SERP/AI-overview review before committing the calendar.
