# PrivateByte Plugin (Open Plugins Standard)

Official [Open Plugins (Agent Plugins 1.0.0)](https://agent-plugins.org) bundle for **PrivateByte** — connecting coding agents (Grok Build, Cursor, Codex, Claude) to PrivateByte's **remote MCP server** (`https://mcp.privatebyte.com/mcp`, `v1.3.0`): **49 titled tools**, **5 starter prompts**, **2 live resources**, and **195 live Data API endpoints across 56 platforms**.

## What's Included
- **`mcp.json`** — Remote Streamable HTTP MCP connector (`https://mcp.privatebyte.com/mcp`) with RFC 9728 OAuth 2.1 discovery & keyless catalog tools (`list_data_apis`, `list_products`, `get_product`, `find_operation`)
- **`skills/privatebyte-scrapers/SKILL.md`** — Agent skill for `list_data_apis`, `run_data_api`, and `unlock_url` across Web Reader Pro (`markdown`, `map`, `crawl`, `contacts`), ATS Jobs (`greenhouse`, `lever`, `ashby`, `remoteok`, `remotive`), Google Maps Enriched Leads (`leads`, `search`, `autocomplete`), Google Play Store, Company Enrichment, Domain Intel, GLEIF LEI, USASpending, Yahoo Finance, CoinGecko, Polymarket, Kalshi, SEC EDGAR, DexScreener, DefiLlama, GitHub, Hugging Face, arXiv, ClinicalTrials.gov, Substack, Podcasts, TikTok, YouTube, Instagram, Amazon, Shopify, LinkedIn Jobs, and more

## Quick Start
1. Install this plugin from your Open Plugins / MCP directory or connect `https://mcp.privatebyte.com/mcp`.
2. Browse available Data APIs (`list_data_apis`) and VPS/proxy plans (`list_products`) **keyless — no API key required**.
3. Connect via **1-click OAuth 2.1** or create a Data API key (`pbs_...`) at [my.privatebyte.com/data](https://my.privatebyte.com/data) — new verified accounts include **$0.10 in free starter credit** (`$0` charged on failed or empty calls).
4. Ask your agent to call `run_data_api` (e.g., *"Use PrivateByte to pull 10 dental clinics in Austin TX with emails via `google_maps/leads`"* or *"Fetch open engineering roles at Stripe via `ats_jobs/greenhouse`"*).

## Links
- Data APIs & Pricing: [privatebyte.com/data](https://privatebyte.com/data)
- Machine-Readable Catalog: [my.privatebyte.com/api/v1/data](https://my.privatebyte.com/api/v1/data)
- Client Portal & API Keys: [my.privatebyte.com/data](https://my.privatebyte.com/data)
- Remote MCP Endpoint: `https://mcp.privatebyte.com/mcp`
- MCP Server Card: `https://mcp.privatebyte.com/.well-known/mcp/server-card.json`
