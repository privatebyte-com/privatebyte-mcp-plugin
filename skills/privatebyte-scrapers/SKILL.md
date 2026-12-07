---
name: privatebyte-scrapers
description: Scrape structured public data across 34 platforms (87 endpoints) — Google Maps, Yahoo Finance, CoinGecko, Polymarket, Kalshi, SEC EDGAR, GitHub, Hugging Face, arXiv, ClinicalTrials, TikTok, YouTube, Instagram, Amazon, Shopify, LinkedIn Jobs — and manage PrivateByte VPS, Proxies, and Domains via the PrivateByte MCP server.
---

# PrivateByte Scrapers & Infrastructure Skill

Use the `privatebyte` MCP server (`https://mcp.privatebyte.com/mcp`) to extract structured real-time web data or manage PrivateByte infrastructure.

## Discovering & Running Scrapers
1. Call `list_scrapers` first to inspect available platforms, actions, and required input fields.
2. Call `run_scraper` with `platform`, `action`, and `input` to fetch live JSON records.

## Supported Verticals (34 Platforms · 87 Endpoints)
- **Lead Gen & Local:** `google_maps` (`search`, `autocomplete`), `yc` (`companies`), `linkedin_jobs`, `linktree`
- **Finance, Quant & Crypto:** `yahoo_finance` (`quote`, `search`, `trending`), `coingecko` (`trending`, `markets`, `search`), `sec_edgar` (`company`, `filings`, `insider_trades`, `search`), `polymarket`, `kalshi`, `dexscreener`, `defillama`
- **AI, Dev & Research:** `github` (`search_repos`, `repo`, `releases`), `huggingface` (`models`, `datasets`, `spaces`), `arxiv` (`search`), `clinicaltrials` (`search`, `study`), `hackernews`, `npm`, `pypi`, `web_serp`, `google_news`
- **E-Commerce & Apps:** `amazon`, `shopify`, `app_store`, `steam`
- **Social & Creator:** `tiktok`, `youtube`, `instagram`, `bluesky`, `twitch`, `kick`, `spotify`, `soundcloud`, `truth_social`

## Authentication & Billing
- Authenticate with your PrivateByte API key from [my.privatebyte.com/scrapers](https://my.privatebyte.com/scrapers).
- Pay-as-you-go starts at `$5` credit (`$0.35 / 1k` results), with Growth (`$299/mo`, 1.2M results) and Scale (`$799/mo`, 4M results) volume plans available at [privatebyte.com/scrapers](https://privatebyte.com/scrapers).
