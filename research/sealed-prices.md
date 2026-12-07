# Research: Market Value for sealed Editions (Boxes)

Question (issue #17): where can SLD Vault get the current and historical **Market Value** of a **Box**, meaning one unopened **Edition** such as "Bitterblossom Dreams – Non-Foil Edition"? The answer has to be free, automatable from a daily GitHub Actions job, and licensed for a free, non-commercial personal app. Scryfall has no sealed prices.

Researched 2026-12-07. Builds on [`research/prices.md`](https://github.com/jirissman/sld-vault/blob/research/prices/research/prices.md) (Card prices) and [`research/catalog.md`](https://github.com/jirissman/sld-vault/blob/research/catalog/research/catalog.md) (Edition catalog).

**How this was checked.** `tcgcsv.com`, `mtgjson.com` and `api.scryfall.com` don't resolve from this research sandbox. Everything below comes from three places:

- **Primary sources I read directly:** the upstream MTGJSON sealed-product YAML in [`mtgjson/mtg-sealed-content`](https://github.com/mtgjson/mtg-sealed-content) [1] and MTGJSON's own source code and docs on GitHub [3][4][5].
- **TCGCSV data, second-hand:** a public third-party repo [7] that commits dated pulls of TCGCSV's TCGplayer data for Secret Lair. These are TCGCSV responses saved by someone else. I joined them against our Edition IDs, but I didn't fetch them from TCGCSV myself.
- **TCGCSV FAQ and terms:** taken from the earlier price research [2], which read them directly on 2026-12-06.

The first real price-sync run should re-check the coverage numbers against TCGCSV itself (see [Open questions](#open-questions)).

## TL;DR

- **Use TCGCSV, which mirrors TCGplayer prices.** The same feed the Card research picked for TCGplayer history also lists the sealed Secret Lair products. They sit in TCGplayer group **2576 "Secret Lair Drop Series"**, the same group as SLD singles. Each Edition is its own TCGplayer product with `subTypeName: "Normal"` and the usual `marketPrice`/`lowPrice`/`midPrice`/`highPrice`/`directLowPrice` fields [2][7].
- **Join on MTGJSON's TCGplayer product ID; there's no name matching.** Every one of the **264** `secret_lair` Editions released 2019–2022 has a unique `identifiers.tcgplayerProductId` in MTGJSON's sealed data. So do all **3** Ultimate Edition Boxes. That gives 267/267 IDs, with no duplicates [1].
- **Current coverage is about 97%.** In the TCGCSV snapshot of 2026-12-07 [7], **258 of 264** Editions have a price row and **257** have a `marketPrice`. Over 2026-10-03 to 2026-12-07, **262/264** showed up at least once. One Edition never appears, "Full Sleeves: The Tattoo Pack", and "April Fools" has no price row in that window.
- **History from 2024-02-08 is good.** A monthly backfill from the TCGCSV daily archive [7] has a `marketPrice` in **Feb 2024 for 243/264** Editions, and some history for 262/264, with a median of 33 monthly points. Daily resolution is available from the same archive [2]. There's no free bulk sealed history before 2024-02-08.
- **MTGJSON price files don't help here.** `AllPrices` and `AllPricesToday` cover only cards and tokens. MTGJSON maps TCGplayer IDs to UUIDs only from the card and token frames, so sealed products get no prices [3][4].
- **Gaps:**
  - **Ultimate Editions:** TCGplayer lists them in a *different* group, **2632 "Secret Lair Series"**, and we couldn't confirm whether they have price rows (see [below](#ultimate-editions)).
  - **Superdrop bundles:** these are a Purchase concept, not a Box, and are usually priceless. Only 4 of 46 had a `marketPrice` on 2026-07-22.
  - A few 2022 Editions, mostly Astrology Lands, often lack a `marketPrice`, though they still have a `lowPrice`.
- **Licensing:** this is the same position as Card prices. TCGCSV says "permission is implicit" [2], and the underlying data is TCGplayer's. MTGJSON IDs are MIT [6]. That's fine for a free personal app, but don't republish raw price dumps in the public repo.

## Join path: Edition → TCGplayer product

MTGJSON's `sealedProduct[]` entries in `SLD.json`/`SLU.json` come from the hand-curated YAML in `mtgjson/mtg-sealed-content` (`data/products/SLD.yaml`, `SLU.yaml`, MIT) [1]. They carry an `identifiers` object, documented on the Sealed Product model since v5.2.0 [5].

Measured on `mtg-sealed-content@main` on 2026-12-07:

| Product set (MTGJSON subtype, release 2019–2022) | Products | With `tcgplayerProductId` | Unique IDs |
| --- | ---: | ---: | ---: |
| `secret_lair` Editions (SLD) | 264 (7 from 2019, 24 from 2020, 58 from 2021, 175 from 2022) | **264** | 264 |
| Ultimate Edition Boxes (SLU): UE1, UE2 Black, UE2 Grey | 3 | **3** | 3 |
| `secret_lair_bundle` (Superdrop/bundle products) | 48 (+24 with no `release_date`) | 48 | 48 |

Other IDs are present too: `cardKingdomId` on 252/264 Editions, `csiId` on 255, `mcmId` (Cardmarket) on 158.

Product names don't match between the two sources. MTGJSON has "Secret Lair Drop A Box of Rocks Foil", while TCGplayer has "Secret Lair Drop: Secretversary Superdrop - A Box of Rocks - Traditional Foil Edition" [7]. **Always join on `tcgplayerProductId`.** Each foil and non-foil Edition is its own TCGplayer product. Finish is part of the product identity, not a `subTypeName`, and every sealed price row seen was `Normal` [7].

The Ultimate Edition IDs are `210718` (UE1 Box), `230386` (UE2 Box Black) and `230482` (UE2 Box Grey) [1]. The UE2 Black and Grey boxes are separate TCGplayer products, so the catalog has to model UE2 as **two Editions** if a Box of each colour can be held.

## Current Market Value (TCGCSV)

Endpoint: `https://tcgcsv.com/tcgplayer/1/2576/prices`, refreshed daily at about 20:00 UTC [2]. Each row has `productId`, `subTypeName`, `marketPrice`, `lowPrice`, `midPrice`, `highPrice` and `directLowPrice` [2][7]. One request covers every Edition, singles included. On 2026-07-22 it returned 4,966 rows [7].

Coverage of the 264 Editions in the 2026-12-07 snapshot [7]:

| Measure | Editions |
| --- | ---: |
| Has a price row | 258 |
| `marketPrice` set | 257 |
| `lowPrice` set | 258 |
| Seen at least once, 2026-10-03 to 2026-12-07 (11 weekly snapshots) | 262 |
| Never seen in that window | 2: "Full Sleeves: The Tattoo Pack" (`214907`) and "April Fools" (`223086`) |

On 2026-11-30 four Editions had rows that were gone by 2026-12-07: Astrology Lands Sagittarius, Scorpio Foil and Virgo, and Special Guest Junji Ito Japanese. **TCGCSV drops a product's price row when TCGplayer has no current price data**, so the daily job must treat a missing row as "no new price" and keep the last known value with its date. It must not treat a missing row as zero.

`marketPrice` is null for low-volume products even when there are listings. On 2026-07-22, 13 Editions from 2022 had no `marketPrice`. Most were Astrology Lands, plus "The Meaning of Life (Maybe)". All but one had a `lowPrice` [7]. The Card research picked `marketPrice` to match Scryfall [2]. For Boxes, a reasonable rule is to use `marketPrice`, fall back to `lowPrice`, and record which field was used.

## Historical Market Value (TCGCSV archive)

TCGCSV publishes one daily archive covering all TCGplayer groups, `https://tcgcsv.com/archive/tcgplayer/prices-YYYY-MM-DD.ppmd.7z`, starting **2024-02-08**. Nothing exists before that date [2]. The files are about 2 MB each [2], so a one-off backfill of about 1,030 days comes to roughly 2 GB downloaded. We'd keep only group 2576 (and 2632) rows for our 267 IDs.

A third-party monthly backfill from this archive [7] shows what we'd get for 2019–2022 Editions:

- **243/264** have a `marketPrice` in **Feb 2024**, the first archive month.
- **262/264** have at least one historical point. The 19 that start later begin between 2024-05 and 2026-10.
- The median is **33 monthly points** (Feb 2024 to Oct 2026). Daily resolution is available by taking every archive day instead of one per month.

**Before 2024-02-08:** TCGCSV and MTGJSON have no free bulk sealed history (MTGJSON keeps only 90 days, and only for cards) [2][3]. As with Cards, sealed prices for older Purchase dates have to be entered by hand as an **Estimated Cost Basis** input. Don't scrape MTGStocks or MTGGoldfish [2].

## MTGJSON price files: cards only

- MTGJSON's price builder joins provider prices to MTGJSON UUIDs through ID maps (`tcg_to_uuid`, `tcg_etched_to_uuid`, …) [3].
- `_build_id_mappings` builds those maps from the **card and token parquet frames only**. The call site concatenates `cards_dir` and `tokens_dir` [4].
- Sealed product UUIDs never enter `tcg_to_uuid`, so TCGplayer prices for sealed products are fetched and then dropped. The price lists only have `normal`/`foil`/`etched` finish buckets, which are card concepts [3][8].
- **Result:** `AllPrices`/`AllPricesToday` can't value a Box. MTGJSON is still the source of the *join key*, `sealedProduct[].identifiers.tcgplayerProductId`, but not of prices.
- Separately, MTGJSON's Card Kingdom client pulls `https://api.cardkingdom.com/api/sealed_pricelist` [9]. That is CK's own retail and buylist price, not a market price. Its terms weren't reviewed, and it isn't needed.

## Gaps

### Ultimate Editions

- All three UE Boxes are TCGplayer products in group **2632 "Secret Lair Series"**, not in group 2576 [7].
- The only third-party price pull we found didn't fetch group 2632's prices, so it says nothing about whether UE Boxes have `marketPrice` rows [7]. The UE Boxes show up only as products.
- **Unverified.** The daily job should fetch `https://tcgcsv.com/tcgplayer/1/2632/prices` as well. If UE rows are missing or thin, which is plausible for a few hundred-dollar boxes with low volume, fall back to a manual Market Value entry.

### Superdrop bundles

- Bundles are a **Purchase** concept in the glossary, not a Box. A bought bundle gets split into one Box per Edition. They still have TCGplayer IDs (48/48 for 2019–2022, 46 present in group 2576).
- Bundles are rarely priced: on 2026-07-22 only 4 of 46 had a `marketPrice`, though 161 of 254 bundle and kit rows had a `lowPrice` [7].
- **Don't use bundle prices for Market Value.** If anything, they could help split a bundle Purchase into Cost Basis per Edition, and even then only as a weak signal.

### Editions with no or intermittent prices

- `214907` "Full Sleeves: The Tattoo Pack" (2020) had no TCGCSV row at all from 2026-07 to 2026-12. `223086` "April Fools" (2022) is listed as a product but had no price rows from 2026-10 to 2026-12 [7].
- Five Culture Shocks Editions, two Full Text Lands Editions, two Showcase Strixhaven Editions, "OUR SHOW IS ON FRIDAY" and "Li'l Giri … Roadshow Edition Foil" were missing from a July 2026 product classification, but they do have price rows [7].
- A few 2022 Astrology Lands and Junji Ito Editions come and go week to week.
- For any of these, keep the last known price with its date, and allow a manual override.

## Licensing and terms

| Source | Use for | Terms |
| --- | --- | --- |
| `mtgjson/mtg-sealed-content` / MTGJSON `SLD.json`, `SLU.json` | Edition ↔ `tcgplayerProductId` join | MIT [6] |
| TCGCSV (current + archive) | Market Value, history from 2024-02-08 | "Permission is implicit", no attribution required [2]. The data comes from TCGplayer, whose own API is closed to new developers [2], and TCGplayer's rights in the data still apply |
| Card Kingdom sealed pricelist | Optional cross-check only | Not reviewed |

This is the same position as Card prices: fine for a free, non-paywalled personal app. Keep raw price dumps out of the public repo, and commit only code and derived values for owned Boxes [2].

## Recommended approach

1. **Catalog:** store `tcgplayer_product_id` on each Edition from MTGJSON `sealedProduct[].identifiers.tcgplayerProductId`. That covers 264 Drop Editions (2019–2022) and 3 UE Boxes. Model UE2 Black and UE2 Grey as separate Editions.
2. **Daily job:** this is the same job as Card prices. Fetch TCGCSV `prices` for groups **2576** and **2632**. For each Edition ID, upsert `(edition, date, market_price, low_price, source='tcgcsv')`. If no row comes back, write nothing.
3. **Market Value of a Box:** use the latest `market_price`, falling back to `low_price`, and show the price date. A manual override covers Editions TCGplayer doesn't price.
4. **One-off backfill:** read TCGCSV daily archives from 2024-02-08 to today, filtered to the 267 IDs. This can run alongside the Card backfill from the same archive files.
5. **Before 2024-02:** enter prices by hand as Estimated Cost Basis inputs, the same as for Cards.

## Open questions

- Does TCGCSV group 2632 carry price rows for the three Ultimate Edition Boxes? Check `https://tcgcsv.com/tcgplayer/1/2632/prices` on first run.
- Should Market Value fall back to `lowPrice` (a listing) when `marketPrice` (recent sales) is null, or should it show "no market price"? This is a domain decision that may need a glossary note.
- Re-check the coverage numbers here against a first-hand TCGCSV fetch. They are second-hand [7] because TCGCSV was unreachable from the research sandbox.

## Sources

1. `mtgjson/mtg-sealed-content`, `data/products/SLD.yaml` and `SLU.yaml` (MIT), read 2026-12-07 — https://github.com/mtgjson/mtg-sealed-content/tree/main/data/products
2. SLD Vault, `research/prices.md` (TCGCSV endpoints, fields, refresh time, archive from 2024-02-08, "permission is implicit", TCGplayer API closed, MTGJSON 90-day window, terms for storing), citing https://tcgcsv.com/ and https://tcgcsv.com/faq — https://github.com/jirissman/sld-vault/blob/research/prices/research/prices.md
3. MTGJSON, `docs/prices.md` and `mtgjson5/build/prices/price_builder.py` (ID→UUID maps, 90-day window) — https://github.com/mtgjson/mtgjson/blob/master/docs/prices.md , https://github.com/mtgjson/mtgjson/blob/master/mtgjson5/build/prices/price_builder.py
4. MTGJSON, `mtgjson5/pipeline/stages/output.py`, `_build_id_mappings`, built from the cards and tokens frames — https://github.com/mtgjson/mtgjson/blob/master/mtgjson5/pipeline/stages/output.py
5. MTGJSON docs, Sealed Product data model (`identifiers`, `uuid`) — https://github.com/mtgjson/mtgjson-website/blob/main/docs/data-models/sealed-product/index.md (published at https://mtgjson.com/data-models/sealed-product/)
6. MTGJSON License (MIT) — https://mtgjson.com/license/ ; https://github.com/mtgjson/mtgjson-website/blob/main/LICENSE.md
7. `dlockar1mtg/mtg-investment-terminal` (third party; commits TCGCSV pulls), files under `data/staging/phase_10/secret_lair_reconstruction/` (2026-07-22: TCGCSV product universe for groups 2576/2632, current prices, fetch log) and `data/history/tcgcsv_weekly/` (weekly prices 2026-10-03 to 2026-12-07; monthly history from the TCGCSV archive) — https://github.com/dlockar1mtg/mtg-investment-terminal/tree/main/data/history/tcgcsv_weekly
8. MTGJSON docs, Price Formats / Price List — https://mtgjson.com/data-models/price/price-formats/ , https://mtgjson.com/data-models/price/price-list/
9. MTGJSON, `mtgjson5/providers/cardkingdom/client.py` (`CK_SEALED` endpoint) — https://github.com/mtgjson/mtgjson/blob/master/mtgjson5/providers/cardkingdom/client.py
