---
name: privatebyte-scrapers
description: Scrape structured public data across 156 live endpoints (Google Maps, Company Enrichment, Domain Intel, Web Reader Markdown, GLEIF LEI, USASpending, Yahoo Finance, CoinGecko, Polymarket, Kalshi, SEC EDGAR, DexScreener, DefiLlama, GitHub, Hugging Face, arXiv, ClinicalTrials, Substack, Podcasts, TikTok, YouTube, Instagram, Amazon, Shopify, LinkedIn Jobs) and manage PrivateByte VPS, Proxies, and Gateways via MCP.
---

# PrivateByte Scrapers & Infrastructure Skill

Use the `privatebyte` MCP server (`https://mcp.privatebyte.com/mcp`) to extract structured real-time web data or manage PrivateByte infrastructure.

## Discovering & Running Scrapers
1. Call `list_scrapers` first (works **without an API key**) to inspect available platforms, actions, pricing, and required input fields.
2. Call `list_products` / `get_product` (also **keyless**) to check PrivateByte VPS, Gateway, and Proxy plans, pricing, and live stock.
3. Call `run_scraper` with `platform`, `action`, and `input` to fetch live JSON records (accepts OAuth 2.0 or Bearer API key).

## Supported Verticals (156 Live MCP Endpoints)
- **Lead Gen, B2B & Enrichment:** `google_maps` (`search`, `autocomplete`), `company_enrich` (`domain`), `domain_intel` (`lookup`), `gleif` (`search`), `usaspending` (`awards`), `yc` (`companies`), `linkedin_jobs` (`search`, `job`), `linktree`
- **Web & Content:** `web_reader` (`markdown`), `web_serp` (`search`, `google_suggest`, `youtube_suggest`), `google_news` (`search`, `top`), `substack` (`posts`), `podcasts` (`search`, `episodes`)
- **Finance, Quant & Crypto:** `yahoo_finance` (`quote`, `search`, `trending`), `coingecko` (`trending`, `markets`, `search`), `sec_edgar` (`company`, `filings`, `insider_trades`, `search`), `polymarket` (`events`, `markets`, `market`), `kalshi` (`events`, `markets`, `market`), `dexscreener` (`search`, `token`, `trending`), `defillama` (`chains`, `protocols`, `tvl`)
- **AI, Dev & Research:** `github` (`search_repos`, `repo`, `releases`), `huggingface` (`models`, `datasets`, `spaces`), `arxiv` (`search`), `clinicaltrials` (`search`, `study`), `hackernews` (`front_page`, `search`), `npm` (`search`, `package`), `pypi` (`package`)
- **E-Commerce & Apps:** `amazon` (`search`, `product`, `bestsellers`), `shopify` (`products`, `collections`), `app_store` (`search`, `app`, `reviews`), `steam` (`search`, `app`, `reviews`)
- **Social & Creator:** `tiktok`, `youtube`, `instagram`, `twitter`, `reddit`, `threads`, `facebook`, `bluesky`, `twitch`, `kick`, `spotify`, `soundcloud`, `truth_social`

## Authentication & Billing
- Discovery tools (`list_scrapers`, `list_products`, `get_product`, `find_operation`), built-in `prompts`, and `resources` work **keyless**.
- Connect via **1-click OAuth** or an API key from [my.privatebyte.com/scrapers](https://my.privatebyte.com/scrapers).
- New verified accounts automatically receive **$0.50 in free starter scraper credit** (~1,400 scrapes). Pay-as-you-go starts at `$5` credit (`$0.35 / 1k` direct), with Growth (`$299/mo`, 1.2M results) and Scale (`$799/mo`, 4M results) plans; failed or empty calls cost `$0`.
