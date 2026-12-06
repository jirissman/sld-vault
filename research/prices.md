# Research: current and historical price data for SLD Cards

Question (issue #3): which sources can supply **Market Value** in USD for SLD **Cards**, per printing and finish, both now and historically (ideally back to 2019)? On what terms can the data be stored?

Researched 2026-12-06. Terms and limits change, so re-check the cited pages before you rely on them.

## TL;DR

- **Current prices:** use **Scryfall bulk data**. It is free and has no rate limit on the bulk files. It gives a daily TCGplayer **market price** for each printing, split by finish (`usd`, `usd_foil`, `usd_etched`). **MTGJSON** `AllPricesToday` works as a cross-check and adds Card Kingdom and Mana Pool prices. It is MIT-licensed.
- **TCGplayer's own API is closed to new developers**, so you can't get direct access.
- **Bulk per-printing history only goes back to 2024-02-08**, through the TCGCSV daily archive of TCGplayer prices. MTGJSON keeps only 90 days. JustTCG starts in March 2025 and returns at most 180 days per call.
- **2019 to early 2024 per-printing history exists only at MTGStocks and MTGGoldfish.** Their terms forbid scraping. MTGGoldfish allows personal, non-commercial copying, and MTGStocks requires prior written consent for automated collection. In practice, look up those years by hand for each Purchase date and treat the result as an **Estimated Cost Basis**.
- **MTGStocks has no public API.** The only official API is "Exclusive API Access" in the LGS store tier, about $999.99/year, and its data must be purged when the subscription ends. Its internal `api.mtgstocks.com` is undocumented and blocked to scripts. Third-party scrapers break its terms. See [MTGStocks in detail](#mtgstocks-in-detail).
- **Start our own daily snapshot now.** From today on, history is free to build and fully under our control.

## Current prices (Market Value)

| Source | What you get per printing/finish | Freshness | Limits / cost | Terms on storing |
| --- | --- | --- | --- | --- |
| **Scryfall** (API + bulk) | `prices.usd`, `usd_foil`, `usd_etched` (plus EUR and tix) as strings, null when there is no price [1]. USD comes from TCGplayer **market price**, not low, mid or high [2]. Also gives `tcgplayer_id` and `tcgplayer_etched_id` for joining to TCGplayer-keyed data [1]. | Prices update once a day; "dangerously stale after 24 hours" [3][4] | Free. API limit is 10 req/s (2 req/s for search and collection); `*.scryfall.io` bulk files have no rate limit; you must use bulk for large price lookups [4] | Free use under the WotC Fan Content Policy. Don't paywall the data, and don't "simply repackage, republish, or proxy" it; caching is encouraged [5][4] |
| **MTGJSON** `AllPricesToday` | `paper.{tcgplayer,cardkingdom,cardmarket,manapool,…}.{retail,buylist}.{normal,foil,etched}` keyed by date, per MTGJSON `uuid` [6][7][8] | Daily build. On 2026-12-06 the file was 5.7 MB gzipped and held TCGplayer prices for 103,689 printings (checked) | Free download | MIT license [9] |
| **JustTCG** | Prices per condition and printing (Normal/Foil), lookup by `tcgplayerId`, `mtgjsonId` or `scryfallId` [10] | Market-driven, from online marketplace sales plus partner stores [11] | Free tier: 1,000 req/mo, 100/day, 20 cards/request, personal and non-commercial only. Paid from $19/mo [12] | Paid plans allow storing with no retention limit, but you can't republish bulk exports [11] |
| **TCGplayer API** | The authoritative source | n/a | **"We are no longer granting new API access at this time."** [13] | n/a |
| **TCGCSV** | Daily mirror of TCGplayer group prices: `lowPrice`, `midPrice`, `highPrice`, `marketPrice`, `directLowPrice`, with `subTypeName` Normal or Foil, keyed by `productId` [14] (SLD is group 2576, 5,604 price rows, checked) | Daily, around 20:00 UTC [14] | Free | "Permission is implicit"; no attribution required [15]. The data comes from TCGplayer, so TCGplayer's own rights still apply |

**Finish handling:** Scryfall separates nonfoil, foil and etched prices, and gives etched cards their own TCGplayer product ID when TCGplayer lists them separately [1]. For example, SLD #1 has `finishes: ["foil"]` and only `usd_foil` set (checked). Cost to Complete prices the non-foil printing where one exists, so it can read `usd` and fall back to `usd_foil` or `usd_etched`.

## Historical prices

| Source | Per-printing history depth | Granularity | Access | Terms |
| --- | --- | --- | --- | --- |
| Scryfall | None. Only current prices; old bulk files are not kept [3] | n/a | n/a | n/a |
| MTGJSON `AllPrices` | **90 days back** [6] | Daily | Free 151 MB gzip | MIT [9] |
| JustTCG | Tracking began **March 2025**. `priceHistory` returns at most `180d` per call [16]; all-time min/max stats since March 2025 [10] | Price points `{p,t}` | API (see quotas above) | Paid plans allow keeping it while subscribed, and after cancelling you can't use the archive to run a service for others [11] |
| **TCGCSV archive** | **From 2024-02-08 onward**; "Anything before 2024-02-08 doesn't exist" [15] | One daily 7z file covering all TCGplayer groups (about 2 MB each, checked) | `https://tcgcsv.com/archive/tcgplayer/prices-YYYY-MM-DD.ppmd.7z` [15] | Permission implicit [15] |
| **MTGStocks** | Daily, per print, per store. TCGplayer USD goes back to 2012 for old cards, so SLD prints should go back to their TCGplayer listing (around Dec 2019 onward) | Daily | Website for free; the official API is paid only, in the LGS tier (see [MTGStocks](#mtgstocks-in-detail)) | Scraping is forbidden without written consent; API data must be purged when the subscription ends [18] |
| **MTGGoldfish** | Per-printing price charts on card pages | Daily charts | Website only | Content is "intended solely for personal, non-commercial use. You may download or copy the contents… for your personal use only", with no reproduction or distribution [19] |
| Internet Archive | Wayback Machine has only two captures of MTGJSON `AllPrices.json.zip` (2022-01-06 and 2023-05-30), so two separate 90-day windows [20]. It has one capture of the old Scryfall default-cards file (2019-06-09), from before SLD [20] | Sparse | Free | Same terms as the original source |

### MTGStocks in detail

- **Public API: no.** MTGStocks publishes no public or free developer API and no API documentation. Its terms say it *"may provide access to certain data through an application programming interface"*, and tie retention to *"your subscription to the required tier"* [18].
- **Official API: paid only.** The only API on offer is **"Exclusive API Access"**, listed only in the **LGS ("For game stores") Premium tier** [21], priced at about $999.99/year [21]. The personal tiers (Uncommon and Mythic) include no API. Mythic does include "Collection value history with purchase prices and imports" inside MTGStocks itself [21].
- **Unofficial API: yes, undocumented and blocked.** The MTGStocks website loads its data from `api.mtgstocks.com`, which is undocumented. Requests from scripts get `403` from CloudFront (checked 2026-12-06).
- **Third-party scrapers exist.** Examples are ReefAPI's "MTGStocks API scraper", which rotates "fresh exits" [17], and older GitHub scrapers such as `jmizzoni/mtg-price-fetcher` [22]. Using them breaks MTGStocks' terms, which forbid "automated systems, bots, scrapers, crawlers…" and "circumventing any access controls" [18].
- **Price history per printing.** ReefAPI describes what MTGStocks exposes, but ReefAPI is a secondary source, and we could not check the first-party API because it is blocked [17]. The data is daily, per print, per store:
  - **TCGplayer USD:** low, average, market, foil and market-foil, back to **2012** (e.g., Black Lotus Unlimited has 5,234 daily points from 2012-06-22)
  - **Cardmarket EUR:** from 2017
  - **Card Kingdom:** from 2022
  - **Star City Games:** from 2025
  - Each print also carries Scryfall IDs, so it can be mapped to our Cards.

  For SLD prints, the history should therefore start when each print was listed on TCGplayer, which covers the full 2019–2022 window. That makes MTGStocks the most complete per-printing source for 2019–2024.
- **Terms for programmatic use** (MTGStocks B.V., Terms of Use, last updated 2026-08-31 [18]):
  - The site is licensed for "personal, non-commercial purposes".
  - Automated access, extraction or collection needs "prior written consent from MTGStocks B.V.".
  - Systematic downloading, caching or storing for redistribution or commercial use is forbidden.
  - API users may use the data for personal, non-commercial use or inside their own app, must not resell or redistribute it, and **must attribute MTGStocks**.
  - Retained API data must be **purged within 30 days** after the subscription or access ends.
- **For us:** MTGStocks is good for **manual, personal** lookups of pre-2024 prices. Automated use needs either written consent or the LGS-tier API. Either way, the stored history depends on staying subscribed, so it cannot become a permanent archive.

### What this means for 2019–2024

- No source lets you download per-printing SLD price history from 2019 to early 2024 in bulk and on permissive terms.
- **Purchase-time Cost Basis allocation:** if Purchases from before Feb 2024 need market-value weights to split an order across Copies, look up each Card's price near the Purchase date by hand on MTGGoldfish or MTGStocks. That fits "personal use" at MTGGoldfish [19]. Record the result as an **Estimated Cost Basis** input; don't build an automated feed from it. Alternatively, ask MTGStocks for written consent [18].
- For Purchases from 2024-02-08 onward, join our Cards to the TCGCSV daily archive using Scryfall's `tcgplayer_id` / `tcgplayer_etched_id` [1][15]. Use `marketPrice` with `subTypeName` Normal or Foil, which matches Scryfall's choice of market price [2].
- **Historical value view:** it can start at 2024-02-08 (TCGCSV backfill) and continue with our own daily snapshot. A 2019 start is only realistic for a few hand-entered points.

## Recommended approach

1. **Daily job:** download the Scryfall `default_cards` bulk file (no rate limit [4]), filter it to Collection Scope, and store `(scryfall_id, date, usd, usd_foil, usd_etched)`. This is the Market Value source and builds our own history from now on.
2. **One-off backfill:** pull TCGCSV daily archives for 2024-02-08 to today, keep only SLD and Ultimate Edition products, and map `productId` to Card through Scryfall's TCGplayer IDs.
3. **Pre-2024:** enter prices for specific Purchase dates by hand; don't scrape.
4. **Optional:** use MTGJSON for a Card Kingdom or Mana Pool cross-check, and JustTCG for prices by condition (paid tier if the app goes beyond personal use).

**Terms constraints for this repo:** this is a personal, non-paywalled tool that adds value on top of the data, so it is compatible with Scryfall's terms [5]. Don't commit or publish raw bulk price dumps to the public repo, because that would count as "repackage/republish" [5] and JustTCG forbids bulk exports [11]. Keep stored prices out of git, or limit them to derived values for owned Copies.

## Sources

1. Scryfall, Card Objects: `prices`, `tcgplayer_id`, `tcgplayer_etched_id` — https://scryfall.com/docs/api/cards
2. Scryfall FAQ, "Where do Scryfall prices come from?" — https://scryfall.com/docs/faqs/where-do-scryfall-prices-come-from-7
3. Scryfall, Bulk Data Files — https://scryfall.com/docs/api/bulk-data
4. Scryfall, Rate Limits — https://scryfall.com/docs/api/rate-limits
5. Scryfall, API Overview & Rules ("Use of Scryfall Data and Images") — https://scryfall.com/docs/api
6. MTGJSON, All Files (`AllPrices` = past 90 days; `AllPricesToday`) — https://mtgjson.com/downloads/all-files/
7. MTGJSON, Price Formats / Price List — https://mtgjson.com/data-models/price/price-formats/ , https://mtgjson.com/data-models/price/price-list/
8. MTGJSON, Price Points (`normal`/`foil`/`etched` keyed by ISO date) — https://mtgjson.com/data-models/price/price-points/
9. MTGJSON License (MIT) — https://mtgjson.com/license/
10. JustTCG docs (cards endpoint, variant schema, `minPriceAllTime` "since tracking began (March 2025)") — https://justtcg.com/docs/api/cards , https://justtcg.com/llms-full.txt
11. JustTCG, Commercial use guidelines — https://justtcg.com/docs/commercial-use
12. JustTCG, Pricing — https://justtcg.com/pricing
13. TCGplayer API, Getting Started — https://docs.tcgplayer.com/docs/getting-started
14. TCGCSV home — https://tcgcsv.com/
15. TCGCSV FAQ (archive from 2024-02-08; permission implicit) — https://tcgcsv.com/faq
16. JustTCG blog, "Unlocking 180-Day Price History" (2025-12-31) — https://justtcg.com/blog/unlocking-180-day-price-history-deeper-data-cleaner-payloads
17. ReefAPI MTGStocks docs (third-party; cited only for the reported history depth) — https://reefapi.com/docs/mtgstocks
18. MTGStocks, Terms of Use — https://www.mtgstocks.com/docs/terms-of-use
19. MTGGoldfish, Terms of Use — https://www.mtggoldfish.com/policies/terms-of-use
20. Internet Archive CDX queries for `mtgjson.com/api/v5/AllPrices.json.zip` and `archive.scryfall.com/json/scryfall-default-cards.json` — https://web.archive.org/cdx/search/cdx?url=mtgjson.com/api/v5/AllPrices.json.zip
21. MTGStocks Premium (tiers; "Exclusive API Access" in LGS tier) — https://www.mtgstocks.com/go-premium
22. `jmizzoni/mtg-price-fetcher` (community scraper of MTGStocks) — https://github.com/jmizzoni/mtg-price-fetcher
