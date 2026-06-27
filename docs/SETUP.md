# Setup — Keywords Everywhere Research (Claude Code plugin)

This Claude Code plugin wraps the Keywords Everywhere REST API for keyword-led
business, product, marketing, niche, and positioning research.

## 1. Prerequisites

- **Node.js 18+** on your PATH (`node --version`). The MCP server uses the built-in
  global `fetch` and has **no dependencies** — nothing to `npm install`.
- A **Keywords Everywhere API key** with available credits. This is the same key used
  by the Keywords Everywhere browser extension. Get/manage it from your Keywords
  Everywhere account.

## 2. Provide the API key

The plugin's MCP server reads `KEYWORDS_EVERYWHERE_API_KEY` from the environment. The
plugin manifest forwards it to the server:

```json
"env": { "KEYWORDS_EVERYWHERE_API_KEY": "${KEYWORDS_EVERYWHERE_API_KEY}" }
```

Export it in the shell **before** starting Claude Code so the value is in the
environment Claude Code launches the MCP server from:

```bash
export KEYWORDS_EVERYWHERE_API_KEY="your-keywords-everywhere-api-key"
```

To make it persistent, add that line to your shell profile (`~/.zshrc`, `~/.bashrc`,
etc.). If a tool call errors that the key is missing, the variable was not exported in
the environment Claude Code was started from — export it and restart Claude Code.

## 3. Install the plugin

From inside Claude Code, add this directory as a local marketplace and install:

```text
/plugin marketplace add /Users/sanketdongre/Documents/Cowork/keywords-everywhere-research
/plugin install keywords-everywhere-research@sanket-plugins
```

Restart Claude Code (or run `/reload-plugins`) so the bundled MCP server is registered.
Verify it connected with `/mcp` — you should see the `keywords-everywhere-research`
server and its seven `ke_*` tools.

## 4. Tools (16)

**Free, read-only (no `allowLiveApi`):**

- `ke_get_credit_balance` — remaining credits
- `ke_get_countries` / `ke_get_currencies` — supported country/currency codes

**Credit-consuming (require `allowLiveApi: true`):**

- `ke_get_keyword_metrics` — volume/CPC/competition/trend for ≤100 known keywords
- `ke_get_related_keywords` / `ke_get_pasf_keywords` — keyword ideas for a seed (strings; `enrich:true` adds metrics)
- `ke_get_domain_keywords` / `ke_get_url_keywords` — keywords a domain / URL ranks for (+ traffic, SERP position)
- `ke_get_domain_traffic` / `ke_get_url_traffic` — traffic + ranking-keyword counts
- `ke_get_domain_backlinks` / `ke_get_page_backlinks` — top backlinks (anchor + source)
- `ke_discover_niche_opportunities` — seeds → scored, clustered niche angles (two-step expand + price)
- `ke_positioning_research` — product/audience/competitors → scored intent angles
- `ke_build_content_clusters` — seeds → grouped content/SEO clusters (two-step expand + price)
- `ke_analyze_competitor` — competitor-domain teardown (intent, traffic, content gaps)

Credit-consuming tools require `allowLiveApi: true` so accidental calls do not burn
credits.

## 5. Credit notes

According to Keywords Everywhere documentation:

- **Get Keyword Data**: 1 credit per keyword result (up to 100 keywords per request).
- **Related Keywords** / **People Also Search For**: 2 credits per keyword result.
- **Domain Keywords** / **URL Keywords**: 2 credits per keyword result.
- **Domain Traffic** / **URL Traffic**: 2 credits per domain / URL.
- **Domain Backlinks** / **Page Backlinks**: 1 credit per backlink.
- `account/credits`, `countries`, `currencies`: free.

**Plan requirement:** the related/PASF, domain/URL keyword, traffic, and backlink
endpoints require a **Gold or Platinum** plan. `ke_get_keyword_metrics` and
`ke_positioning_research` (which use only `get_keyword_data`) work on any paid plan. If a
call returns `402`, the plan or remaining credits are insufficient — the tool surfaces a
clear message rather than retrying.

Start small (2–4 seeds, `ideasPerSeed` 10–15, `maxKeywords` ~100), read the results, then
expand only the winning directions. The composite tools also spend ~1 credit per priced
idea in their second (`get_keyword_data`) step — lower `maxKeywords` to cap it.

## 6. Honesty notes

- **Competition** = Google Ads **advertiser** competition (0–1), a commercial signal —
  **not** organic SEO ranking difficulty.
- **`opportunityScore`** / **`growthSignal`** are plugin-computed heuristics, not
  Keywords Everywhere API fields. Use them to prioritize, not as authoritative metrics.
- Without `allowLiveApi: true` there are no live numbers — the tools plan and estimate
  cost rather than invent data.
