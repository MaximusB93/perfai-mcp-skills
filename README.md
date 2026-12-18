# PerfAI MCP Rules, Skills & Client Guides


[![MaximusB93/perfai-mcp-skills MCP server](https://glama.ai/mcp/servers/MaximusB93/perfai-mcp-skills/badges/score.svg)](https://glama.ai/mcp/servers/MaximusB93/perfai-mcp-skills)

Official rules, skills, and setup guides for **[PerfAI MCP](https://perfai.ru/)** — a managed Streamable HTTP MCP server (`https://mcp.perfai.ru/mcp`) for **Yandex Direct**, **Yandex Metrica**, **Yandex Webmaster**, and **Yandex Wordstat**.

## Why PerfAI

- **Zero provider token leaks:** Connect Yandex services once via OAuth in PerfAI; provider tokens stay encrypted on servers in Russia and are never sent into LLM prompts.
- **Granular access control:** Issue separate MCP keys for ChatGPT, Claude, Cursor, Codex, VS Code, and Antigravity with per-account, per-counter, per-site, and per-tool restrictions.
- **Draft-first ad edits:** Yandex Direct write tools default to creating a draft for owner confirmation; Metrica, Webmaster, and Wordstat tools are strictly read-only.
- **Built-in Wordstat quota:** Monthly Wordstat unit windows included in Start / Pro / Business plans (no separate Yandex Cloud API key required), plus batch collection in the web cabinet with Excel (`.xlsx`) and Google Sheets export.

## Quick Connect (`https://mcp.perfai.ru/mcp`)

- **ChatGPT (OAuth 2.1):** https://perfai.ru/guides/chatgpt
- **Claude Web / Desktop / Code (OAuth `perfai-claude` or Bearer):** https://perfai.ru/guides/claude
- **Cursor (`mcp.json` + `.mdc` rules):** https://perfai.ru/guides/cursor
- **Codex Desktop & CLI (`~/.codex/config.toml`):** https://perfai.ru/guides/codex
- **All clients & VS Code / Antigravity:** https://perfai.ru/guides

## Included AI Skills & Rules

Copy the rule file into your workspace so the AI checks VAT handling, does not mix incompatible Metrica goals, and respects the Yandex Webmaster ~4-day query lag:

| Client | File in this repo | Target path |
| --- | --- | --- |
| Cursor | `skills/perfai-cursor-rules.mdc` | `.cursor/rules/perfai.mdc` |
| Claude Code / Antigravity | `skills/perfai-claude-code-skill.md` | `.claude/skills/perfai/SKILL.md` |
| ChatGPT Project / Custom GPT | `skills/perfai-chatgpt-instructions.md` | Project system instructions |

Official live download links: https://perfai.ru/guides/skills

## Built-in Server MCP Prompts (`prompts/list` / `prompts/get`)

PerfAI exposes 8 ready-to-run prompts filtered to your MCP key's permissions:

1. `perfai_daily_check` — daily Yandex Direct health, budget anomalies & moderation check
2. `perfai_campaign_audit` — find budget waste across campaigns, networks, devices, and goals
3. `perfai_search_terms_cleanup` — analyze search queries and prepare a safe negative-keyword draft
4. `perfai_rsya_placements_audit` — audit YAN (RSYA) placements and mobile apps
5. `perfai_direct_to_seo_bridge` — compare paid converting queries with organic Webmaster demand
6. `perfai_seo_site_audit` — SQI (ИКС), diagnostics, indexing samples, sitemaps & organic entry points
7. `perfai_weekly_client_report` — equal-period "before / after" summary for clients
8. `perfai_mediaplan_forecast` — Wordstat frequency, seasonality, and regional demand forecast

## Documentation & Pricing

- Website: https://perfai.ru/
- Pricing (3-day Business trial + 1,000 Wordstat units free, +2 days with newsletter; 1/3/6/12-month plans from 472 RUB/mo on annual billing or 590 RUB / 30 days, no auto-renewals): https://perfai.ru/pricing
- Comparison guide (Manual CSV vs GitHub MCP vs PerfAI): https://perfai.ru/articles/direct-mcp-comparison
- Security & permissions: https://perfai.ru/access
- Machine-readable overview: https://perfai.ru/llms.txt
- Support: https://t.me/perfai_help
