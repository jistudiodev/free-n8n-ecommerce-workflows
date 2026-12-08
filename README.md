# Free n8n E-Commerce, Resale, Social, Travel & Web3 Workflows (12 Templates)

[![JiStudio Free n8n Templates — Apify & RapidAPI](https://api.apify.com/v2/key-value-stores/0J5jsCbmj4kPfyj6H/records/rapid-shopee-hero-v1.png)](https://github.com/jistudiodev/free-n8n-ecommerce-workflows)

**12 ready-to-import n8n workflow JSON templates** for **Vinted**, **Tokopedia**, **Shopee**, **TikTok Shop**, **1688**, **Goofish (闲鱼)**, **Shopify Stores**, **Skyscanner**, **YouTube**, and **Solana/Base X-Intel** — zero browser maintenance, zero cookies required.

> All 12 MIT-licensed templates call JiStudio's zero-proxy [Apify Store](https://apify.com/jistudio) actors (`APIFY_TOKEN`) or RapidAPI gateways (`RAPIDAPI_KEY`).

---

## Included Templates (1-Click Import into n8n)

| # | Workflow JSON | Use Case | Gateway | Env Var |
| :-: | :--- | :--- | :---: | :---: |
| **1** | [`01-shopee-price-and-exact-sold-tracker.json`](./workflows/01-shopee-price-and-exact-sold-tracker.json) | Track live price, stock & **exact unrounded sold counts** across 8 Shopee markets (`VN, ID, TH, PH, MY, SG, TW, BR`) | RapidAPI / Apify | `RAPIDAPI_KEY` |
| **2** | [`02-shopee-live-bag-flash-monitor.json`](./workflows/02-shopee-live-bag-flash-monitor.json) | Daily digest of Shopee Hot Picks & Live flash-sale SKUs | RapidAPI | `RAPIDAPI_KEY` |
| **3** | [`03-tiktok-shop-viral-keywords-alert.json`](./workflows/03-tiktok-shop-viral-keywords-alert.json) | Monitor rising **TikTok Shop** buyer keywords across 22+ regions | RapidAPI / Apify | `RAPIDAPI_KEY` |
| **4** | [`04-tiktok-video-whisper-transcript-rag.json`](./workflows/04-tiktok-video-whisper-transcript-rag.json) | Extract no-watermark HD MP4 URL & Whisper transcript metadata for RAG | RapidAPI | `RAPIDAPI_KEY` |
| **5** | [`05-1688-vs-aliexpress-margin-finder.json`](./workflows/05-1688-vs-aliexpress-margin-finder.json) | Pull **1688 China factory wholesale prices & MOQ** for dropshipping margin analysis | Apify | `APIFY_TOKEN` |
| **6** | [`06-goofish-xianyu-resale-price-watch.json`](./workflows/06-goofish-xianyu-resale-price-watch.json) | Monitor **Goofish (Xianyu / 闲鱼)** secondhand resale comps & arbitrage deals | Apify | `APIFY_TOKEN` |
| **7** | [`07-solana-base-pumpfun-x-intel-radar.json`](./workflows/07-solana-base-pumpfun-x-intel-radar.json) | Hourly **Solana & Base** momentum token radar with liquidity, FDV & X intel | RapidAPI | `RAPIDAPI_KEY` |
| **8** | [`08-skyscanner-flight-fare-drop-alert.json`](./workflows/08-skyscanner-flight-fare-drop-alert.json) | Multi-airline **Skyscanner** live flight fare drop monitor | Apify | `APIFY_TOKEN` |
| **9** | [`09-youtube-transcript-heatmap-rag.json`](./workflows/09-youtube-transcript-heatmap-rag.json) | Extract **YouTube transcripts, `.SRT` captions & Top-5 Most-Replayed Heatmap peaks** | Apify | `APIFY_TOKEN` |
| **10** | [`10-vinted-eu-uk-resale-deal-monitor.json`](./workflows/10-vinted-eu-uk-resale-deal-monitor.json) | Monitor newest **Vinted EU/UK/US** deals with total buyer protection price (`$0` start, zero proxy) | Apify | `APIFY_TOKEN` |
| **11** | [`11-tokopedia-indonesia-price-and-reviews.json`](./workflows/11-tokopedia-indonesia-price-and-reviews.json) | Track **Tokopedia Indonesia Official Store** IDR pricing & parsed `"rb+"` sold velocity | Apify | `APIFY_TOKEN` |
| **12** | [`12-airbnb-and-shopify-competitor-watch.json`](./workflows/12-airbnb-and-shopify-competitor-watch.json) | Monitor **Shopify Store** bestsellers, SKU pricing & installed marketing apps | Apify | `APIFY_TOKEN` |

---

## Companion Open-Source Kits
- [`vinted-scraper-api`](https://github.com/jistudiodev/vinted-scraper-api) · [`tokopedia-scraper-api`](https://github.com/jistudiodev/tokopedia-scraper-api) · [`apify-ecommerce-scrapers`](https://github.com/jistudiodev/apify-ecommerce-scrapers)
- [`shopee-api-sdk`](https://github.com/jistudiodev/shopee-api-sdk) · [`shopee-mcp-server`](https://github.com/jistudiodev/shopee-mcp-server) · [`tiktok-shop-mcp`](https://github.com/jistudiodev/tiktok-shop-mcp)
- **Live Hub**: https://apify.com/jistudio · **Apify Store**: https://apify.com/jistudio
