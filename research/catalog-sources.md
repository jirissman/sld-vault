# Research: Catalog sources for long-term upkeep

Question ([#21](https://github.com/jirissman/sld-vault/issues/21)): which source, or mix of sources, should catalog ingest rely on, given that hand corrections are fine for 2019–2022 but **post-2022 data must keep working with no ongoing hand maintenance**? For post-2022 Drops the app only needs Card identity, Editions with a TCGplayer id, and Card → Drop grouping so that Singles and Boxes can attach.

This builds on [`research/catalog.md`](https://github.com/jirissman/sld-vault/blob/research/catalog/research/catalog.md) (MTGJSON + Scryfall + MTG Wiki) and [`research/sealed-prices.md`](https://github.com/jirissman/sld-vault/blob/research/sealed-prices/research/sealed-prices.md) (TCGCSV for Boxes).

**How this was checked (2026-12-08).** Every number below comes from live data fetched that day:

- MTGJSON `SLD.json` `5.3.0+20261208` [1]
- Scryfall `e:sld` / `e:slu` search with extras, variations and all languages (3,007 SLD printings), plus the HTML of `scryfall.com/sets/sld` [2]
- TCGCSV groups 2576 and 2632, last updated 2026-12-08T20:09Z [3]
- the full git history of [`mtgjson/mtg-sealed-content`](https://github.com/mtgjson/mtg-sealed-content) at `58697a98` (411 commits touching the SLD YAML since 2024-06) [4] and of [`taw/magic-preconstructed-decks`](https://github.com/taw/magic-preconstructed-decks) at `fa3182b` [5]
- the Card Kingdom and Mana Pool price files, Cardmarket's public product catalog, and the MTG Wiki drop list (revision 668273)

The counts will drift as the sources update. No prices are reproduced here.

## TL;DR

| Concern | Primary source | Backup / cross-check | Hand upkeep after 2022 |
|---|---|---|---|
| **Card identity** | Scryfall bulk data (`id`, set, collector number, `lang`, finishes) | MTGJSON `identifiers.scryfallId` | None |
| **Editions (sealed)** | MTGJSON `sealedProduct` (`secret_lair`, plus `deck`/`commander`), keyed on `identifiers.tcgplayerProductId` | TCGCSV group 2576/2632 sealed products, to flag Editions TCGplayer lists before MTGJSON does | None |
| **Card → Drop grouping** | MTGJSON product → `contents.deck` → deck card UUIDs → `scryfallId`. Group Editions by deck name with the finish suffix stripped | Scryfall set-page headings (HTML, one request a day) | None routine. See [what still breaks](#what-still-needs-hand-upkeep-after-2022) |
| **Bonus / chase** | MTGJSON `contents.card` / `contents.pack` → `booster` (2019–2022 only) | MTG Wiki | Not needed post-2022 |
| **Prices** | Scryfall (Cards, TCGplayer market) + TCGCSV (Boxes) | Mana Pool sealed export (keyed by TCGplayer id) | None |

The key numbers:

- **Card linkage:** of **1,192** English Scryfall SLD printings released 2025–2026, **1,152** (97%) reach a MTGJSON sealed product, and every one of those products has a `tcgplayerProductId`. Of the 40 that don't: 19 are the announced-but-unsold Monster Hunter Superdrop, 14 are bonus cards, and 7 are display cards, tokens or promos.
- **Edition ids:** all **351** 2025–2026 `secret_lair` Editions have a `tcgplayerProductId`. For 2023–2024 it is 215 of 216.
- **Freshness:** MTGJSON's lag from a Drop's Scryfall release to "Edition has TCGplayer id + card list" is a **median of 23 days** (p90 54 days, n = 339). Only 15% are ready within a week. The decklists themselves land within a median of 2 days. The slow step is a person mapping marketplace ids.
- **Grouping:** stripping finish suffixes from deck names turns 552 post-2022 Editions into **279** Drops. **266** of them match a Scryfall set-page heading exactly. The other 13 are modelling choices, not errors. **One** grouping is clearly wrong: Deadpool's "Pool Party" Edition comes out as its own Drop.
- **Upstream risk:** humans added **334 of 351** (95%) of the 2025–2026 TCGplayer ids in mtg-sealed-content, **270** of them by one volunteer. The bot added 17. Post-2022 data needs no hand upkeep *from us*, but it does depend on that volunteer effort continuing.

## Source by source

Each source below is judged on the issue's criteria: terms and reliability, physical-product modelling, Drop grouping, Bonus Cards, and freshness.

### MTGJSON (with `mtg-sealed-content` and `magic-preconstructed-decks`)

- **Terms:** MIT, free static files rebuilt daily (meta `5.3.0+20261208`) [1]. No auth and no rate limit beyond normal politeness.
- **How the SLD data is maintained.** This is a three-stage pipeline:
  1. **Decklists.** [`mtgban/sldownloader`](https://github.com/mtgban/sldownloader) runs daily in GitHub Actions. It reads the Wizards Secret Lair store catalog, matches each product to its heading on `scryfall.com/sets/sld` to number the cards, and opens a PR to `taw/magic-preconstructed-decks` (MIT) [6]. For example, PR #418 is "Secret Lair Drop: new decks as of 2026-12-03", co-authored by `sld-auto-bot` [5]. Maintainers merge it. In that repo's SLD folder, 87 commits are by Vittorio Giovara and 43 by Tomasz Wegrzanowski [5].
  2. **Products.** mtg-sealed-content's twice-daily workflow does three things [4]:
     - imports new decks and creates a `SECRET_LAIR` product for each one (`import_new_decks.py`)
     - pulls new sealed products from the TCGplayer API (MTGJSON holds a key), Card Kingdom, Cardmarket, CardTrader and others into `data/review.yaml` (`load_new_products.py`)
     - auto-assigns an id to an existing product only on a fuzzy-name match (score ≥ 96, margin ≥ 3) whose finish word agrees (`check_product_fuzzy.py --auto`)

     Anything else waits in `review.yaml` for a human, and so does matching a Foil Edition's deck to a product (`sld_auto.py` is interactive) [4].
  3. **Bonus cards.** These are researched by hand and recorded in audit notes. There are now ledgers through 2025–2026 (`data/notes/sld-bonus-2025-2026.md`) [4].
- **Who does the work:** 345 commits touched the SLD YAML since 2025-01-01. 248 are by Vittorio Giovara, 45 by ZeldaZach, and 12 by the bot [4]. For the 351 Editions released 2025–2026, the commit that first added each `tcgplayerProductId` was by Vittorio Giovara 270 times, Sam Zimmerman 37, Yonk 23, the bot 17, and others 4 [4]. Churn shows too. The YAML layout changed on 2026-10-03 (contents folded into products, PR #782), and a 2026-11-27 commit is titled "Restore what two more merged PRs lost from main" [4].
- **Physical products:**
  - One `sealedProduct` per Edition. 2025–2026 has 351 `secret_lair` products: plain, Foil, Rainbow, Raised, Galaxy, Confetti and Halo foil, and Japanese.
  - 148 `secret_lair_bundle` products (143 with a TCGplayer id, 24 with no `releaseDate`) and 9 Secret Lair Commander decks (`category: deck`) [1].
  - **Japanese Editions** are modelled as `contents.copy` of the English product, so their deck lists the *English* card UUIDs. MTGJSON has no separate card rows for 55 of the 61 non-English Scryfall SLD printings from 2025–2026 [1][2]. Japanese Singles have to be attached by `(set, collector_number, lang)` against Scryfall.
  - Ultimate Editions are in `SLU.json` (see the earlier research).
- **Ids:** every 2025–2026 Edition has `tcgplayerProductId`. Coverage of the other ids is thinner: `cardKingdomId` 266, `mcmId` 179, `cardtraderId` 140 [1].
  - Sealed UUIDs are `uuid5(productName)`. A pin file keeps them stable when a product is renamed [7]. The product names do change ("Start set products with the set's published name", 2026-11-07) [4].
  - **Key Editions on `tcgplayerProductId`, not on name or UUID.**
- **Drop grouping:** there is no Drop entity. Cards reach Editions through `contents.deck`, and the deck names follow the Wizards store titles ("vroooOOOMMMMMM!", "… Foil Edition", "… Raised Foil Edition"). That is why suffix stripping works well (see [Grouping quality](#grouping-quality)).
  - The card-level `subsets` field is **scraped from the MTG Wiki drop table** and joined on the numeric collector number [8]. It is consistent but incomplete:
    - 0 conflicting groups
    - only 831 of 952 non-bonus English 2025–2026 cards have it
    - no ★ printings, tokens or bonus cards have it
    - the newest Drops (e.g. Dune) are missing

    It also carries the wiki's CC BY-NC-SA licence, not MIT.
- **Bonus cards:**
  - `contents.card` holds Predetermined bonuses and `contents.pack` → `booster` holds Bonus Pools.
  - 36 of the 351 2025–2026 Editions still say "Bonus card unknown".
  - This doesn't matter post-2022.
- **Release dates:** `releaseDate` is not consistently the sale date. For example, the Corn Maze drops went on sale 2026-10-12 (Scryfall) but MTGJSON has 2026-12-14 [1][2]. Use Scryfall `released_at` for the Drop date.

### Scryfall

- **Terms:** the free API and bulk data must not be paywalled and must "create additional value". Don't "simply repackage, republish, or proxy". `/cards/search` is limited to 2 requests/s [9]. The Terms of Service mention scraping only to bar it "for the purposes of recruitment, head-hunting, or job boards" [10].
- **Card identity:** this is the best source. It has one id per printing with `finishes`, `lang` printings (ja and es SLD cards exist as their own objects), `released_at`, `tcgplayer_id` (1,163 of 1,192 English 2025–2026 cards) and prices [2].
- **Physical products:** none. Scryfall has no sealed products.
- **Drop grouping, API:** none.
  - The card object has no drop field. A 2026-11-30 Dune card has only `promo_types: ["sldbonus","universesbeyond"]` [2].
  - The new Tags API covers only art (`illustration`) and `oracle` tags from Tagger, keyed by `illustration_id`/`oracle_id`, not by printing. So it can't express drop membership [11].
  - There is no search keyword for drops [12].
- **Drop grouping, website:** `scryfall.com/sets/sld` is one 3.9 MB page with **448 headings** (`h2.card-grid-header`). They cover **all 2,883 English SLD printings exactly once**. Each heading links to a collector-number range search, e.g. "Dune: Bonus Cards" → `e:sld cn≥7210 cn≤7213` [2].
  - The headings are maintained by Scryfall and were current on the day: Dune, released 2026-11-30, was already there.
  - Granularity differs from the glossary. Some headings hold only bonus cards ("Dune: Bonus Cards", "Handsome Humans"). Some Editions printed as distinct cards get their own heading ("Furby: The OddBodies (Confetti Foil)"). Some are catch-alls ("Promos / Special", "Other Cards").
  - MTGJSON's own decklist bot already reads these headings [6].
  - **Can we use it?** Nothing in the published terms forbids reading the page, and one request a day is negligible. But it is undocumented HTML with no stability promise. Use it as a fallback and a cross-check, not as the primary key.
- **Freshness:** cards appear at or before the sale date. Scryfall even lists the **Monster Hunter** cards, 19 cards dated 2025-12-01. The MTG Wiki lists that Superdrop under "Expected lairs" as "reworked" and not yet released [13]. MTGJSON has no product for it and TCGplayer has no sealed listing [1][3]. Treat Scryfall cards with no Edition as "unassigned", not as errors.

### TCGplayer API (official)

- **Closed:** "We are no longer granting new API access at this time" [14]. MTGJSON uses its existing key to discover new products [4].

### TCGCSV (TCGplayer catalog mirror)

- **Terms:** "Permission is implicit". No attribution is required, and it is a one-person hobby site [15]. It is refreshed daily (2026-12-08T20:09Z on the day of checking) [3].
- **Catalog, group 2576:** 4,609 products [3].
  - **3,484 cards** carry `extendedData` of `Number`, `Rarity`, `SubType`, `OracleText`, sometimes `FlavorText`/`P`/`T`.
  - **1,125 sealed** products carry only `OracleText`, with an occasional `UPC`.
  - **Nothing names the Drop on a card, and nothing links a sealed product to its cards.** Card names carry a collector number or finish suffix, e.g. "Thespian's Stage (1607) (Rainbow Foil)", never the drop.
- **Sealed names:** these are one product per Edition, but the naming isn't consistent:
  - "Secret Lair Drop: X - Non-Foil Edition"
  - "Secret Lair Superdrop: X - …"
  - "Secret Lair x FINAL FANTASY: X - JP Rainbow Foil Edition"
  - "… Hatsune Miku: X EN - Non-Foil Edition"
  - "Summer Superdrop 2025 - Artist Series: X (Rainbow Foil Edition)"
  - "Chaos Vault Drop: X (Galaxy Foil)"

  After tuning a parser through six patterns, grouping by TCGplayer name still split 7 Drops (EN/JP) and merged 1 pair against MTGJSON's grouping. Name parsing is not maintenance-free.
- **Ultimate Editions** are in group 2632 "Secret Lair Series": 19 products, including the 3 UE boxes. **All three now have price rows**, and UE2 Grey has only `lowPrice`. This answers the open question in the sealed-price research [3].
- **Coverage for Boxes:**
  - 2025–2026 Editions: 339 of 351 have a price row and 335 have `marketPrice`.
  - 2023–2024: 214 of 216.
- **Role:** the sealed and card price feed, and a "new Edition" detector. A sealed product in 2576 that no MTGJSON product references is an Edition MTGJSON hasn't caught up with yet.

### Card Kingdom

- **Access:** two undocumented public JSON files [16]. I found no published API terms for them. A third-party price API's write-up confirms the file is open: "download Card Kingdom's own price-list file … without a key" [17].
  - `api.cardkingdom.com/api/v2/pricelist` covers singles: 155k rows, 69 MB, with `scryfall_id`, `variation` such as "2554 - Foil", and `edition: "Secret Lair"`.
  - `/api/sealed_pricelist` covers sealed: 2,367 rows, 719 of them Secret Lair.
- **Products:** one sealed row per Edition, joinable through MTGJSON `cardKingdomId` (266 of 351 for 2025–2026). mtg-sealed-content drops CK's "(Non-English …)" products when importing [4].
- **Drop grouping:** none. Singles carry only the collector number and finish, and nothing links sealed products to cards.
- **Prices:** CK's own retail and buylist prices, not market prices.

### Cardmarket

- **API:** "API applications and access are restricted to professional sellers and subject to a manual approval process". Dedicated apps must not "constantly only request the public Marketplace resources … on consecutive days" [18]. The old documentation host returns HTTP 410.
- **Public files:** a daily product catalog and price guide on S3 (`downloads.s3.cardmarket.com/productCatalog/…`), which MTGJSON also reads [4].
  - The non-singles catalog has 1,023 "Secret Lair" products, e.g. "Secret Lair Drop Series: Bitterblossom Dreams" as `MtG Set`, each with `dateAdded`.
  - The 179 2025–2026 Editions that carry an `mcmId` were added a **median of 6 days before** MTGJSON's `releaseDate`.
  - There is no Drop grouping for cards. Cardmarket prices are in EUR. Its terms for the S3 files weren't reviewed.

### Mana Pool

- **API:** public, unauthenticated price exports (`/api/v1/prices/singles`, `/prices/sealed`, `/prices/variants`). The OpenAPI spec says "The v1 API is in active development. It can change without notice" and "Requests may be rate limited" [19].
- **Sealed:** the export lists **only in-stock** products [19], keyed by `tcgplayer_product_id`. 332 of 351 2025–2026 Editions are present, 243 of them with `price_market`.
  - Its SLD product names are MTGJSON's names verbatim (e.g. "Secret Lair Bundle Avatar The Last Airbender Superdrop Avatar State Foil") [1][20].
  - So it is **downstream of MTGJSON**, not an independent catalog.
- **Drop grouping:** none.
- **Role:** a sealed price cross-check only.

### CardTrader

- **API:** REST v2. Any account can create a Bearer token in its profile settings, and the limit is 200 requests per 10 s [21]. The public website sits behind a Cloudflare challenge.
- **Products:** sealed SLD "blueprints" exist. mtg-sealed-content imports them and skips "Booster", "Set" and "Serialized" variants [4]. Only 140 of 351 2025–2026 Editions carry a `cardtraderId`.
- **Not verified:** whether blueprints group cards by Drop. That needs a token, which wasn't used here.

### Moxfield / Archidekt

- **Moxfield:** no public API, and the Terms forbid automated access without approval (see [`research/moxfield.md`](https://github.com/jirissman/sld-vault/blob/research/moxfield/research/moxfield.md)).
- **Archidekt:** I found no documented public API or data terms.
- **Neither one models sealed Editions or Drops.** Their card data is per printing, the same as Scryfall's. Not a catalog source.

### MTG Wiki

- **Access:** MediaWiki API (`api.php?action=parse&page=Secret_Lair/Drop_Series&prop=wikitext`). Content is **CC BY-NC-SA** [10].
- **Drop list:** about 400 rows with SLD number ranges and dates, kept up by a few editors (mostly Hunter and AppleSaws in the last 10 revisions) [13].
  - **Freshness:** on 2026-12-08 the newest row is Star Trek (2026-11-09). Rise of the Polygons (2026-11-13) and Dune (2026-11-30) are missing [13].
  - The wiki numbers the per-land-type Oddlands/Strange Sands products as five drops each (rows 411–415 and 265–269) but lists each as one row.
- **Role:** the 2019–2022 Superdrop mapping and human cross-checks (as before). Not a post-2022 dependency.

### Wizards Secret Lair store

- **Access:** sldownloader reads an undocumented Scalefast JSON catalog (`storesearch.eu.scalefast.com/StoreSearch?userID=10751401…`). It carries `FOIL`/`NON_FOIL`/`BUNDLE` flags and `release_date` [6].
- **Reachability:** a plain request from here got `{"message":"Forbidden"}`.
- **Terms:** none published for reuse.
- **Role:** this is the true origin of post-2022 decklists, but not something to depend on directly.

## Freshness of MTGJSON (2025–2026)

**Method.** For every `secret_lair` product with a 2025–2026 `releaseDate` (351), I replayed the SLD YAML history in mtg-sealed-content (commit dates on `main`). I took the first commit in which the product with that `tcgplayerProductId` also had a `deck` (or a `copy` of one), and compared it with the earliest Scryfall `released_at` of its deck cards. MTGJSON rebuilds daily, so add up to about a day [1]. The decklist lag was taken from when each deck file was first added in taw's repo (256 of the decks matched by file name).

| Measure (days after Scryfall release) | n | min | p25 | median | p75 | p90 | max |
|---|---:|---:|---:|---:|---:|---:|---:|
| Decklist added to taw (sldownloader) | 256 | −13 | 1 | **2** | 11 | 18 | 278 |
| Edition has TCGplayer id + card list in mtg-sealed-content | 339 | 1 | 17 | **23** | 34 | 54 | 505 |
| …of which, time after the decklist landed | | | | 16 | 29 | 43 | |

- 52 of 339 Editions (15%) were ready within 7 days, 235 (69%) within 30 days, 28 took over 60 days, and 13 over 90 days.
- By half-year of release, median / p90:

  | Half-year | Median (days) | p90 (days) |
  |---|---:|---:|
  | H1 2025 | 25 | 71 |
  | H2 2025 | 18 | 31 |
  | H1 2026 | 17 | 44 |
  | H2 2026 | 22 | 38 (max 52) |

- **Slowest:**
  - the six Japanese FINAL FANTASY Editions: 505 days, added 2026-10-27
  - "The Eyes Have It": 300 days
  - the Japanese Hatsune Miku Winter Diva Editions: 172 days
- **Recent examples:**
  - the Star Trek drops (on sale 2026-11-09) were ready in 1–8 days
  - Dune (2026-11-30) in 3 days
  - the Corn Maze drops (2026-10-12) in 24 days
- **Where the time goes:** the decklist is automated, so it usually lands within days. The bottleneck is the human step that links marketplace ids and foil Editions.

**Snapshot gaps (2026-12-08):**

- **2025–2026 Editions:** 0 of 351 lack a TCGplayer id. 12 have no deck, and all 12 are single-card "Secret Lair Promo" products that use `contents.card`.
- **2023–2024 Editions:** 1 of 216 lacks a TCGplayer id ("Secret Lair x Nerf LMTD Lightning Lair", 2023-09-22).
- **English Scryfall SLD printings, 2025–2026:** 1,192 in total, 1,152 linked to a product. The 40 unlinked:

  | Unlinked printings | Count |
  |---|---:|
  | Monster Hunter (not yet on sale) | 19 |
  | `sldbonus` | 14 |
  | thick/poster display cards (Goblin Storm) | 2 |
  | token | 1 |
  | "Promos / Special" or "Other Cards" headings | 4 |

- **2023–2024:** 849 printings, 837 linked, of which 836 link to a product with a TCGplayer id.

## Grouping quality

**Method.** Take the 567 `secret_lair` products released from 2023 on, of which 552 have a deck.

1. Strip the finish suffix from each deck name with `\s+(?:(Rainbow|Raised|Galaxy|Confetti|Halo|Etched|…)\s+)*Foil(\s+Etched)?\s+Edition$`.
2. Group the products by the result.
3. Compare each group's cards with the Scryfall set-page heading of each card.

Result: **279 Drops**. 242 have 2 Editions, 25 have 1, 5 have 3, and 7 have 4 (the 4-Edition ones are EN/JP × foil/non-foil). **266** groups map 1:1 to a Scryfall heading.

| Case | Groups | Verdict |
|---|---:|---|
| Furby ×3: the Confetti Foil Edition has its own printings and its own Scryfall heading. Stripping merges it into the Drop | 3 | Matches the glossary (one Drop, several Editions). Scryfall is the one that differs |
| The Oddlands and The Strange Sands: one product per land type × finish, one Scryfall heading each, numbered as 5 drops each on the wiki | 10 | A policy choice: five Drops or one. Decide once |
| "Marvel's Deadpool: I Fixed It (You're Welcome)": the Pool Party Dazzle Foil Edition's deck is named "… Pool Party Foil Edition", so it becomes its own group. Scryfall also gives it its own heading | 1 | **Wrong** under the glossary. It needs a one-row override or has to be accepted |
| Products with no deck: 14 single-card "Secret Lair Promo" products, plus Nerf LMTD | 15 | Fall back to "one product = one Drop" |
| Editions in one group whose cards differ (★ foil numbers, Raised/Confetti printings) | 27 | Expected. Editions can have their own printings |

No group mixed cards from two different Scryfall drop headings, apart from the 3 Furby cases above. Grouping by MTGJSON `subsets` never conflicts with this grouping, but `subsets` is missing in 62 of the 279 groups.

## What still needs hand upkeep after 2022

- **Nothing routine,** provided the app accepts that a new Drop can take about 3 weeks (p90 about 8 weeks) to get its Editions and grouping. Until then, Singles still attach to Scryfall Cards, which show as *unassigned*.
- **One-off decisions,** not ongoing work:
  - whether the Oddlands and Strange Sands are 5 Drops or 1
  - whether to merge the Deadpool Pool Party Edition (one override row)
  - roughly one more naming outlier like Deadpool can be expected every couple of years
- **Rules, not upkeep:**
  - Japanese Editions take their English source's grouping. Their Singles attach to Scryfall printings with the same `(set, collector_number)` and `lang = "ja"`.
  - Single-card promo products become their own Drop.
- **Dependency risk:** post-2022 linking is effectively one MTGJSON volunteer's ongoing work. Add a health check that warns when a non-bonus Scryfall SLD card more than 60 days past `released_at` still has no MTGJSON Edition. If that fires widely, fall back to Scryfall set-page headings for grouping. Those headings agree with the MTGJSON grouping on 266 of 279 Drops.

## Recommended ingest (post-2022 path)

1. **Nightly downloads:** Scryfall bulk data (or the `e:sld`/`e:slu` search with `include_multilingual`), MTGJSON `SLD.json` + `SLU.json`, and the TCGCSV 2576/2632 `products` + `prices`.
2. **Card:** the Scryfall printing.
3. **Edition:** the MTGJSON `sealedProduct` (`secret_lair`, `deck`), keyed on `tcgplayerProductId`, with Scryfall `released_at` as its date.
4. **Drop:** the stripped deck name, or the product name when there is no deck. Cards come from deck UUIDs → `scryfallId`, plus `contents.card`, plus `copy` targets.
5. **Pending Editions:** a TCGCSV 2576 sealed product that no MTGJSON product references. List it under its TCGplayer name so a Box can be recorded early. It links up by itself once MTGJSON adds the id.
6. **Unassigned Cards:** Scryfall SLD printings with no Edition. Optionally propose a Drop from the Scryfall set-page heading.
7. **Do not depend on:** the TCGplayer API (closed), Cardmarket's API (pro sellers only), Mana Pool or Card Kingdom (no grouping, prices only), Moxfield or Archidekt.

## Sources

1. MTGJSON `SLD.json` v`5.3.0+20261208`, https://mtgjson.com/api/v5/SLD.json.gz ; data models https://mtgjson.com/data-models/sealed-product/ , https://mtgjson.com/data-models/card/card-set/ ; licence MIT https://mtgjson.com/license/
2. Scryfall API `cards/search?q=e:sld&unique=prints&include_extras=true&include_variations=true&include_multilingual=true` and `https://api.scryfall.com/cards/sld/7210`, plus https://scryfall.com/sets/sld (HTML headings), fetched 2026-12-08.
3. TCGCSV `https://tcgcsv.com/tcgplayer/1/groups`, `/1/2576/products`, `/1/2576/prices`, `/1/2632/products`, `/1/2632/prices`, `https://tcgcsv.com/last-updated.txt`, fetched 2026-12-08.
4. `mtgjson/mtg-sealed-content` (MIT) at `58697a98`: [README](https://github.com/mtgjson/mtg-sealed-content/blob/main/README.md), [`.github/workflows/daily_rebuild_outputs.yml`](https://github.com/mtgjson/mtg-sealed-content/blob/main/.github/workflows/daily_rebuild_outputs.yml), [`scripts/publish_generated_content.py`](https://github.com/mtgjson/mtg-sealed-content/blob/main/scripts/publish_generated_content.py), [`scripts/load_new_products.py`](https://github.com/mtgjson/mtg-sealed-content/blob/main/scripts/load_new_products.py), [`scripts/import_new_decks.py`](https://github.com/mtgjson/mtg-sealed-content/blob/main/scripts/import_new_decks.py), [`scripts/check_product_fuzzy.py`](https://github.com/mtgjson/mtg-sealed-content/blob/main/scripts/check_product_fuzzy.py), [`scripts/sld_auto.py`](https://github.com/mtgjson/mtg-sealed-content/blob/main/scripts/sld_auto.py), [`data/notes/`](https://github.com/mtgjson/mtg-sealed-content/tree/main/data/notes), and the git history of `data/products/SLD.yaml` / `data/contents/SLD.yaml` (commits `d7d5aff6` #782, `a6b72f0d`).
5. `taw/magic-preconstructed-decks` at `fa3182b`: `data/sld/sld/` history and [PR #418](https://github.com/taw/magic-preconstructed-decks/pull/418).
6. `mtgban/sldownloader` (MIT): [README](https://github.com/mtgban/sldownloader/blob/main/README.md), [`scryfall.go`](https://github.com/mtgban/sldownloader/blob/main/scryfall.go) (reads `.card-grid-header-content` on `scryfall.com/sets/sld`), [`crawl.go`](https://github.com/mtgban/sldownloader/blob/main/crawl.go) (Scalefast store catalog).
7. MTGJSON, [`mtgjson5/pipeline/stages/sealed_uuids.py`](https://github.com/mtgjson/mtgjson/blob/master/mtgjson5/pipeline/stages/sealed_uuids.py) (sealed UUID = uuid5 of name, pinned across renames).
8. MTGJSON, [`mtgjson5/providers/mtgwiki.py`](https://github.com/mtgjson/mtgjson/blob/master/mtgjson5/providers/mtgwiki.py) and [`mtgjson5/pipeline/stages/derived.py`](https://github.com/mtgjson/mtgjson/blob/master/mtgjson5/pipeline/stages/derived.py) (`add_secret_lair_subsets`, joined on `number`); [`docs/global-cache.md`](https://github.com/mtgjson/mtgjson/blob/master/docs/global-cache.md) (`sld_subsets_lf` source: MtgWiki).
9. Scryfall API overview and guidelines, https://scryfall.com/docs/api ; rate limits https://scryfall.com/docs/api/rate-limits
10. Scryfall Terms of Service (covers scryfall.com, the API, mtg.wiki and Tagger; wiki content CC BY-NC-SA), https://scryfall.com/docs/terms
11. Scryfall Tags API, https://scryfall.com/docs/api/tags
12. Scryfall search syntax, https://scryfall.com/docs/syntax
13. MTG Wiki, [Secret Lair/Drop Series](https://mtg.wiki/page/Secret_Lair/Drop_Series) (wikitext via `api.php?action=parse`, revision 668273; revision history via `action=query&prop=revisions`).
14. TCGplayer API, Getting Started, https://docs.tcgplayer.com/docs/getting-started
15. TCGCSV FAQ, https://tcgcsv.com/faq
16. Card Kingdom price files, https://api.cardkingdom.com/api/v2/pricelist and https://api.cardkingdom.com/api/sealed_pricelist (meta `created_at` 2026-12-08 19:11).
17. ReefAPI, "Card Kingdom API" write-up (third party, for the observation that CK has no documented API but serves its price file without a key), https://reefapi.com/cardkingdom-api
18. Cardmarket API 2.0, Auth Overview, https://apiv2.cardmarket.com/ws/documentation/API:Auth_Overview ; public catalog https://downloads.s3.cardmarket.com/productCatalog/productList/products_nonsingles_1.json (createdAt 2026-12-08).
19. Mana Pool Public API v0.74.0 OpenAPI spec, https://manapool.com/api/docs/v1/openapi.json (docs at https://docs.manapool.com/).
20. Mana Pool sealed export, https://manapool.com/api/v1/prices/sealed (`meta.as_of` 2026-12-09T03:04Z).
21. CardTrader API reference, https://www.cardtrader.com/docs/api/full/reference
