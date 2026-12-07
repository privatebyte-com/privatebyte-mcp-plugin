# PrivateByte Plugin (Open Plugins Standard)

Official [Open Plugins (Agent Plugins 1.0.0)](https://agent-plugins.org) bundle for **PrivateByte** — connecting coding agents (Grok Build, Cursor, Codex, Claude) to PrivateByte's **remote MCP server** (`https://mcp.privatebyte.com/mcp`, `v1.1.0`): **46 titled tools**, **5 starter prompts**, **2 live resources**, and **156 live scraping & enrichment endpoints**.

## What's Included
- **`mcp.json`** — Remote Streamable HTTP MCP connector (`https://mcp.privatebyte.com/mcp`) with RFC 9728 OAuth 2.0 discovery & keyless catalog tools (`list_scrapers`, `list_products`, `get_product`, `find_operation`)
- **`skills/privatebyte-scrapers/SKILL.md`** — Agent skill for `list_scrapers` & `run_scraper` across Google Maps, Company Enrichment, Domain Intel, Web-to-Markdown Reader, GLEIF LEI, USASpending, Yahoo Finance, CoinGecko, Polymarket, Kalshi, SEC EDGAR, DexScreener, DefiLlama, GitHub, Hugging Face, arXiv, ClinicalTrials.gov, Substack, Podcasts, TikTok, YouTube, Instagram, Amazon, Shopify, LinkedIn Jobs, and more

## Quick Start
1. Install this plugin from the **Grok Build Directory** (or any Open Plugins / MCP client).
2. Browse available scrapers (`list_scrapers`) and VPS/proxy plans (`list_products`) **keyless — no API key required**.
3. Connect via **1-click OAuth** or create an API key at [my.privatebyte.com/scrapers](https://my.privatebyte.com/scrapers) — new verified accounts include **$0.50 in free starter scraper credit** (~1,400 scrapes, `$0` charged on failed or empty calls).
4. Ask your agent to run any scraper (e.g., *"Use PrivateByte to pull 25 coffee shops in Austin TX from Google Maps"* or *"Run a quant brief on NVDA with live quote, SEC filings, and Form 4 insider trades"*).

## Links
- Web Scraping APIs & Pricing: [privatebyte.com/scrapers](https://privatebyte.com/scrapers)
- Machine-Readable Rate Card: [scrape.privatebyte.com/v1/pricing](https://scrape.privatebyte.com/v1/pricing)
- Client Portal & API Keys: [my.privatebyte.com/scrapers](https://my.privatebyte.com/scrapers)
- Remote MCP Endpoint: `https://mcp.privatebyte.com/mcp`
- MCP Server Card: `https://mcp.privatebyte.com/.well-known/mcp/server-card.json`
