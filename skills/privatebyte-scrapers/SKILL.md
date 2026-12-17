---
name: privatebyte-scrapers
description: Run structured public Data APIs across 56 platforms / 195 live endpoints (Web Reader Pro, ATS Jobs, Google Maps Enriched Leads, Google Play, Company Enrichment, Domain Intel, GLEIF LEI, USASpending, Yahoo Finance, CoinGecko, Polymarket, Kalshi, SEC EDGAR, DexScreener, DefiLlama, GitHub, Hugging Face, arXiv, ClinicalTrials.gov, Substack, Podcasts, TikTok, YouTube, Instagram, Amazon, Shopify, LinkedIn Jobs) and manage PrivateByte VPS, Proxies, and Gateways via MCP.
---

# PrivateByte Data API & Infrastructure Skill

Use the `privatebyte` MCP server (`https://mcp.privatebyte.com/mcp`) to extract structured real-time web data or manage PrivateByte infrastructure.

## Discovering & Running Data APIs
1. Call `list_data_apis` first (works **without an API key**) to inspect available platforms, actions, pricing, and required input fields.
2. Call `list_products` / `get_product` (also **keyless**) to check PrivateByte VPS, Gateway, and Proxy plans, pricing, and live stock.
3. Call `run_data_api` with `platform`, `action`, and `input` to fetch live JSON records (accepts OAuth 2.1 or Bearer API key), or `unlock_url` when a JS-rendered page needs browser rendering.

## Supported Verticals (56 Platforms / 195 Live Endpoints)
- **Lead Gen, B2B & Hiring:** `google_maps` (`leads`, `search`, `autocomplete`), `ats_jobs` (`greenhouse`, `lever`, `ashby`, `remoteok`, `remotive`), `company_enrich` (`domain`), `domain_intel` (`lookup`), `gleif` (`search`), `usaspending` (`awards`), `yc` (`companies`), `linkedin_jobs` (`search`, `job`), `bbb` (`search`), `uk_companies_house` (`search`), `linktree`
- **Web & Content:** `web_reader` (`markdown`, `map`, `crawl`, `contacts`), `web_serp` (`search`, `google_suggest`, `youtube_suggest`), `google` (`search`, `ad-company`, `ad`, `advertiser-search`), `google_news` (`search`, `top`), `substack` (`posts`), `podcasts` (`search`, `episodes`)
- **Finance, Quant & Crypto:** `yahoo_finance` (`quote`, `search`, `trending`), `coingecko` (`trending`, `markets`, `search`), `sec_edgar` (`company`, `filings`, `insider_trades`, `search`), `polymarket` (`events`, `markets`, `market`), `kalshi` (`events`, `markets`, `market`), `dexscreener` (`search`, `token`, `trending`), `defillama` (`chains`, `protocols`, `tvl`)
- **AI, Dev & Research:** `github` (`search_repos`, `repo`, `releases`), `huggingface` (`models`, `datasets`, `spaces`), `arxiv` (`search`), `clinicaltrials` (`search`, `study`), `open_fda` (`drugs`, `recalls`), `hackernews` (`front_page`, `search`), `npm` (`search`, `package`), `pypi` (`package`), `crates_io` (`search`, `crate`), `producthunt` (`feed`)
- **E-Commerce & Apps:** `amazon` (`search`, `product`, `bestsellers`, `shop`), `shopify` (`products`, `collections`), `google_play` (`search`, `app`, `reviews`), `app_store` (`search`, `app`, `reviews`), `chrome_web_store` (`search`), `wordpress_plugins` (`search`, `plugin`), `steam` (`search`, `app`, `reviews`)
- **Social & Creator:** `tiktok`, `youtube`, `instagram`, `twitter`, `reddit`, `threads`, `facebook`, `linkedin`, `bluesky`, `twitch`, `kick`, `spotify`, `soundcloud`, `snapchat`, `truth-social`

## Authentication & Billing
- Discovery tools (`list_data_apis`, `list_products`, `get_product`, `find_operation`), built-in `prompts`, and `resources` work **keyless**.
- Connect via **1-click OAuth 2.1** or a Data API key (`pbs_...`) from [my.privatebyte.com/data](https://my.privatebyte.com/data).
- New verified accounts automatically receive **$0.10 in free starter credit** (capped daily to prevent abuse). Pay-as-you-go top-ups start at `$5`, with Growth and Scale plans available; failed calls cost `$0`.
