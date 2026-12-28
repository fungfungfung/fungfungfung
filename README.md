# F Labs — Developer, AI-Agent, EU Compliance & Quant Tools

> Open-source CLIs, GitHub Actions, a **free 11-tool read-only Remote MCP server**, **5 pay-per-event Apify Store Actors**, and **37 zero-upload browser tools**.

---

## Plug In Our Free 11-Tool Remote MCP Server

No API key required (rate-limited free tier: 30 tool calls/hr/IP, strictly read-only):

```bash
claude mcp add --transport http flabs https://eu-compliance-suite-api-w9d7.vercel.app/mcp
```

- **Config Generator (Cursor / Claude Desktop / VS Code / Windsurf):** https://eu-compliance-suite-api-w9d7.vercel.app/mcp-config
- **MCP Metadata (`server.json` v1.3.0):** https://eu-compliance-suite-api-w9d7.vercel.app/server.json
- **Tools:** `audit_website_full_report`, `generate_llms_txt`, `audit_backtest_realism`, `audit_eu_ai_act`, `audit_eu_greenwashing`, `audit_eu_compliance_full`, `audit_jsonld_schema`, `audit_robots_sitemap`, `audit_security_headers`, `audit_openapi_spec`, `audit_wcag_a11y`

---

## 5 Public Apify Store Actors (`$5/mo` Free Apify Credit)

| Actor | Pricing | What It Does |
| --- | --- | --- |
| [EU AI Act Article 50 Auditor](https://apify.com/deft_pumice/eu-ai-act-article50-auditor) | `$0.02/URL` | Chatbot disclosures, C2PA, Privacy Policy Fallacy |
| [EU EmpCo Anti-Greenwashing Auditor](https://apify.com/deft_pumice/eu-empco-greenwashing-auditor) | `$0.02/URL` | Directive 2024/825 blacklisted eco & offset claims |
| [Polymarket Edge & Friction Scanner](https://apify.com/deft_pumice/polymarket-edge-friction-scanner) | `$0.01/market` | CRR-50 Binomial & barrier friction stress-tester |
| [AI Search & `/llms.txt` Auditor](https://apify.com/deft_pumice/ai-search-llms-auditor) | `$0.01/site` | GEO/AEO, AI bots `robots.txt`, JSON-LD, MCP discovery |
| [MCP Server Security Auditor](https://apify.com/deft_pumice/mcp-server-security-auditor) | `$0.01/endpoint` | Read-only security, prompt-injection & token-bloat scan |

---

## Open-Source GitHub Actions, CLIs & Extensions (MIT)

- **CI/CD Actions:** [flabs-ai-search-audit-action](https://github.com/fungfungfung/flabs-ai-search-audit-action) · [flabs-backtest-audit-action](https://github.com/fungfungfung/flabs-backtest-audit-action) · [flabs-mcp-security-action](https://github.com/fungfungfung/flabs-mcp-security-action) · [flabs-eu-compliance-action](https://github.com/fungfungfung/flabs-eu-compliance-action)
- **Offline CLIs:** [flabs-site-audit](https://github.com/fungfungfung/flabs-site-audit) · [flabs-backtest-audit](https://github.com/fungfungfung/flabs-backtest-audit) · [flabs-prompt-shield](https://github.com/fungfungfung/flabs-prompt-shield)
- **AI Dev Kits:** [flabs-remote-mcp-starter](https://github.com/fungfungfung/flabs-remote-mcp-starter) · [flabs-cursor-claude-rules](https://github.com/fungfungfung/flabs-cursor-claude-rules) · [flabs-ai-chat-to-obsidian](https://github.com/fungfungfung/flabs-ai-chat-to-obsidian)

---

## Featured Free Browser Tools (With 1-Click PNG Scorecards)

- **AI Backtest BS Detector:** https://eu-compliance-suite-api-w9d7.vercel.app/backtest-audit
- **EU AI Act & EmpCo Checker:** https://eu-compliance-suite-api-w9d7.vercel.app/eu-ai-act-checker
- **5-in-1 Website Audit Report:** https://eu-compliance-suite-api-w9d7.vercel.app/site-audit
- **LLM API Cost Comparator:** https://eu-compliance-suite-api-w9d7.vercel.app/ai-pricing
- **PromptShield PII & Secret Redactor:** https://eu-compliance-suite-api-w9d7.vercel.app/prompt-shield
- **AI Crawler `robots.txt` Generator:** https://eu-compliance-suite-api-w9d7.vercel.app/robots-gen
- **Whole-Share Position Sizer & ATR Calculator:** https://eu-compliance-suite-api-w9d7.vercel.app/position-size
- **Koneko Focus Cat Pomodoro (Notion / OBS):** https://eu-compliance-suite-api-w9d7.vercel.app/cat-pomodoro
- **Koneko 2027 Paw Habit Tracker (Notion):** https://eu-compliance-suite-api-w9d7.vercel.app/cat-habit
- **All 37 Tools Hub:** https://eu-compliance-suite-api-w9d7.vercel.app/

## Pro Indie Toolkits

- **Koneko Cursor — 4 Cozy Picture-Book Cats for Chrome & Edge ($5):** https://nelsonite756.gumroad.com/l/mgpoxm

- **F Labs Quant Kit ($19):** https://nelsonite756.gumroad.com/l/ckhuakb (WithdrawSim Pro + 2 Zero-Repaint Pine v6 Indicators)
- **Itch.io 13-in-1 Pixel RPG & Godot 4 Winter Sale ($6.90, Save 87%):** https://itch.io/s/240668/f-labs-2d3d-gamedev-sprite-tileset-power-bundle
