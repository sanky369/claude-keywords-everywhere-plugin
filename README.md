# Keywords Everywhere Research (Claude Code plugin)

A Claude Code plugin for programmatic, **credit-aware** keyword research using the
[Keywords Everywhere](https://keywordseverywhere.com/) REST API.

It is built for business-building workflows, not just raw SEO lookup:

- find growing niche and startup-idea opportunities
- validate whether an idea has real, monetizable demand
- research product positioning angles (ICP, wedge, against-whom)
- map buyer-intent / commercial-intent keywords
- build SEO and content clusters (pillar + supporting topics)
- find competitor / alternative switching demand
- inspect search volume, CPC, advertiser competition, and trend

It ships a stdio MCP server, an opinionated `keyword-research` skill, slash commands
for each workflow, and a `keyword-researcher` sub-agent for delegated runs.

> This is a Claude Code port of the original
> [codex-keywords-everywhere-plugin](https://github.com/sanky369/codex-keywords-everywhere-plugin).
> The MCP server and the skill are carried over unchanged; the manifest, MCP config,
> slash commands, and sub-agent are Claude Code-native.

## Components

### MCP tools (`keywords-everywhere-research` server — 16 tools)

**Read-only — free, no `allowLiveApi`:**

| Tool | Purpose |
|---|---|
| `ke_get_credit_balance` | Remaining account credits |
| `ke_get_countries` | Supported country codes (validate the `country` param) |
| `ke_get_currencies` | Supported currency codes (validate the `currency` param) |

**Credit-consuming — require `allowLiveApi: true`:**

| Tool | Purpose | Credit cost (per the server) |
|---|---|---|
| `ke_get_keyword_metrics` | Volume/CPC/competition/trend for ≤100 known keywords | ~1 credit per keyword |
| `ke_get_related_keywords` | Related keyword ideas (strings; `enrich:true` adds metrics) | `num × 2` (+`num` if enrich) |
| `ke_get_pasf_keywords` | "People Also Search For" ideas (strings; `enrich:true` adds metrics) | `num × 2` (+`num` if enrich) |
| `ke_get_domain_keywords` | Keywords a competitor **domain** ranks for (+ traffic, SERP position) | `num × 2` |
| `ke_get_url_keywords` | Keywords a specific **URL/page** ranks for | `num × 2` |
| `ke_get_domain_traffic` | Traffic + ranking-keyword counts for ≤100 domains | 2 per domain |
| `ke_get_url_traffic` | Traffic + ranking-keyword counts for ≤100 URLs | 2 per URL |
| `ke_get_domain_backlinks` | Top backlinks (anchor + source) for a domain | 1 per backlink |
| `ke_get_page_backlinks` | Top backlinks (anchor + source) for a page | 1 per backlink |
| `ke_discover_niche_opportunities` | Seeds → scored, clustered niche angles | `seeds × ideasPerSeed × 4` + up to `maxKeywords` |
| `ke_positioning_research` | Product/audience/competitors → scored intent angles | ≈ 1 credit per generated keyword |
| `ke_build_content_clusters` | Seeds → grouped content/SEO clusters | `seeds × ideasPerSeed × 4` + up to `maxKeywords` |
| `ke_analyze_competitor` | Competitor-**domain teardown**: intent, traffic, content gaps | `num × 2` (+ up to 100 if `enrich:true`) |

Credit-consuming tools require **`allowLiveApi: true`**, so Claude does not accidentally
spend API credits during planning or dry runs.

**How metrics get attached:** related/PASF return keyword *ideas* as plain strings, and
the domain/URL keyword endpoints add traffic + SERP position — none return
volume/CPC/competition. The composite tools (`discover_niche`, `content_clusters`) run a
two-step pipeline automatically: expand seeds → dedupe → price the ideas via
`get_keyword_data` (capped by `maxKeywords`) → score and cluster. That second step is why
their cost includes `+ maxKeywords`.

**Plan note:** every endpoint except keyword metrics and the free read-only tools requires
a **Gold or Platinum** Keywords Everywhere plan. `ke_positioning_research` and
`ke_get_keyword_metrics` use only `get_keyword_data` and work on any paid plan; a `402`
from the others means the plan or credits are insufficient.

### Slash commands

- `/ke-niche` — find growing niche / startup-idea opportunities from seeds
- `/ke-validate` — validate whether an idea has real, monetizable demand
- `/ke-positioning` — research product positioning angles
- `/ke-clusters` — build SEO / content clusters (pillar + supporting topics)
- `/ke-buyer-intent` — surface the money queries (buyer-intent keywords)
- `/ke-competitors` — competitor-domain teardown (`ke_analyze_competitor` + domain/URL keywords, traffic, backlinks) and the switching demand to win
- `/ke-credits` — check remaining account credits (free)

When invoked from another context they are namespaced as
`/keywords-everywhere-research:ke-niche`, etc.

### Sub-agent

- `keyword-researcher` — a credit-disciplined research agent for delegated runs that
  returns the full structured output contract.

### Skill

- `keyword-research` — the opinionated workflow + mental model the commands and agent
  build on (how to read volume/CPC/competition/trend, the intent→funnel map, credit
  guardrails, seven named workflows, and the output contract).

## Requirements

- **Node.js 18+** (the server uses the built-in global `fetch`; no dependencies).
- A **Keywords Everywhere API key** with credits. Same key as the
  [Keywords Everywhere browser extension](https://keywordseverywhere.com/).

## Setup

Export your API key before starting Claude Code (see [`docs/SETUP.md`](docs/SETUP.md)):

```bash
export KEYWORDS_EVERYWHERE_API_KEY="your-keywords-everywhere-api-key"
```

The plugin's MCP config passes this through to the server via `${CLAUDE_PLUGIN_ROOT}/mcp/server.mjs`.

## Install locally (via the bundled marketplace)

This repo includes a `.claude-plugin/marketplace.json`, so you can install it as a
local marketplace. From inside Claude Code:

```text
/plugin marketplace add /Users/sanketdongre/Documents/Cowork/keywords-everywhere-research
/plugin install keywords-everywhere-research@sanket-plugins
```

Then restart Claude Code (or run `/reload-plugins`) so the MCP server is registered,
and verify with `/mcp` that the `keywords-everywhere-research` server is connected.

For a one-off dev run without installing, you can also launch:

```bash
claude --plugin-dir /Users/sanketdongre/Documents/Cowork/keywords-everywhere-research
```

## Install in Claude Cowork (desktop app)

Once this repo is on GitHub, add it as a personal plugin marketplace in the desktop app:

1. Open the **Cowork** tab → **Customize** (left sidebar).
2. Under **Personal plugins**, click the **"+"** → **Add marketplace**.
3. Point it at this repository: `sanky369/claude-keywords-everywhere-plugin`
   (or the full URL `https://github.com/sanky369/claude-keywords-everywhere-plugin`).
4. Install **keywords-everywhere-research** from the marketplace.

The MCP server still needs `KEYWORDS_EVERYWHERE_API_KEY` in the environment Cowork was
launched from (see [`docs/SETUP.md`](docs/SETUP.md)).

## Example prompts

```text
Use /ke-niche on "AI bookkeeping for small businesses, automated invoice reconciliation".
```

```text
/ke-positioning automated insurance appeal tool for US patients vs competitorA, competitorB
```

```text
/ke-clusters developer tool that turns product screenshots into UI specs
```

```text
/ke-competitors notion.so — tear down their ranking keywords, buyer-intent terms, and content gaps
```

## Smoke-test the MCP server

```bash
printf '%s\n%s\n' \
  '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25"}}' \
  '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}' \
  | node mcp/server.mjs
```

You should see `serverInfo` for "Keywords Everywhere Research" and a `tools/list`
result containing all seven `ke_*` tools.

## Credit notes (per Keywords Everywhere documentation)

- **Get Keyword Data**: 1 credit per keyword result (accepts up to 100 keywords/request).
- **Related Keywords** / **People Also Search For**: 2 credits per keyword result.
- **Domain Keywords** / **URL Keywords**: 2 credits per keyword result.
- **Domain Traffic** / **URL Traffic**: 2 credits per domain / URL.
- **Domain Backlinks** / **Page Backlinks**: 1 credit per backlink.
- `account/credits`, `countries`, `currencies`: free.
- Composite tools that expand seeds (`discover_niche`, `content_clusters`) also pay
  ~1 credit per priced idea in the second pricing step (capped by `maxKeywords`).

All credit-consuming endpoints **except** keyword metrics require a **Gold or Platinum**
plan. The plugin starts small by default and uses explicit `allowLiveApi` gates for any
call that spends credits — and the requests are sent as `application/x-www-form-urlencoded`
with `kw[]` / `domains[]` / `urls[]` bracket-array notation, as the API requires.

### Honesty notes

- **Competition** is Google Ads **advertiser** competition (0–1) — a commercial signal,
  **not** organic SEO difficulty. Never present it as ranking difficulty.
- **`opportunityScore`** and **`growthSignal`** are heuristics computed by this plugin
  (from volume, CPC, competition, and trend), **not** Keywords Everywhere API fields.
  Treat them as prioritization aids only.

## License

MIT — see [`LICENSE`](LICENSE).
