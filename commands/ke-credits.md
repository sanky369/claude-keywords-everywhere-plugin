---
description: Check the remaining Keywords Everywhere account credit balance (free — consumes no credits).
---

Call the **`ke_get_credit_balance`** tool from the keywords-everywhere-research MCP server and report the remaining account credits.

Notes:
- This is a read-only call: it does **not** consume credits and does **not** require `allowLiveApi`.
- If it errors about a missing key, tell me to export `KEYWORDS_EVERYWHERE_API_KEY` before starting Claude Code (same key as the Keywords Everywhere browser extension).
- Use this before any large research run (>100 estimated credits) so we can size the run against the balance.
