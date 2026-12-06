# Research: Sourcing the Secret Lair catalog

Question ([#2](https://github.com/jirissman/sld-vault/issues/2)): where can SLD Vault get an accurate, machine-readable Secret Lair catalog for **Collection Scope**, and how complete is it?

Investigated 2026-12-06 against live data: Scryfall API, MTGJSON v5 (`5.3.0+20261206`), the `mtgjson/mtg-sealed-content` repo, MTG Wiki, and Wizards' Fan Content Policy. Counts below come from those snapshots and will drift as the sources update.

## TL;DR

- **Use MTGJSON `SLD.json` + `SLU.json` as the catalog backbone.** It is the only machine-readable source that has the Card list *and* Drop membership *and* Bonus Cards (fixed and random pools) *and* bundle/Superdrop products. It is MIT-licensed.
- **Use Scryfall for card identity, images, finishes and prices.** Join on `identifiers.scryfallId`. Scryfall has no Drop grouping in its API.
- **Use the MTG Wiki for Drop→Superdrop mapping and for checking things by hand.** MTGJSON bundles only partly cover Superdrops. The wiki's drop list is parseable wikitext, but it is CC BY-NC-SA 4.0, so cite it and don't relicense it.
- **No source exposes the printed copyright year.** Use the per-card `released_at` (Scryfall) / `originalReleaseDate` (MTGJSON) year as a proxy. Hand-check the Nov 2022–Mar 2023 boundary and keep a small override table.
- **Ultimate Editions:** both are set code `SLU`. UE1 is SLU 1–5 (fetchlands). UE2 is SLU 11–20 (Pathways) plus foil Blast Zone SLU 504 as its bonus.

## In-scope size (snapshot)

| Slice | Count | Source |
|---|---|---|
| SLD printings, `released_at` < 2023-01-01 (English, `unique=prints`, extras included) | **863** | Scryfall search `e:sld` |
| …of which tokens | 17 | Scryfall `layout: token` |
| …of which tagged `promo_types: sldbonus` | 196 | Scryfall |
| …non-English SLD printings in that window (ja, ph) | 29 | Scryfall `include_multilingual=true` |
| SLU (both Ultimate Editions) | 16 | Scryfall `e:slu` |
| Drop editions (`subtype: secret_lair`) released 2019–2022 | 264 (154 non-foil-named + foil editions) | MTGJSON `sealedProduct` |
| Drops 2019–2022 on the MTG Wiki drop list | 139, under 38 Superdrop/standalone pages | MTG Wiki |

Finish split for the 863: nonfoil+foil 458, foil-only 292, nonfoil-only 58, nonfoil+etched 41, etched-only 8, all three 6 (Scryfall `finishes`).

## Source by source

### Scryfall API (card identity, finishes, dates, images, prices)

- SLD is one set, `sld` (`set_type: box`, 2,913 cards as of this snapshot), with child sets `slu`, `slx`, `slc`, `slp`, `pssc` (`parent_set_code: sld`). Source: `GET https://api.scryfall.com/sets`.
- Per-card fields that matter: `collector_number`, `finishes` (`nonfoil`/`foil`/`etched`, documented as "computer-readable flags that indicate if this card can come in foil, nonfoil, or etched finishes"), `released_at` ("The date this card was first released"), `promo_types`, `lang`, `image_uris`, `prices`. Source: [Card objects](https://scryfall.com/docs/api/cards).
- Each SLD card has its own `released_at` (92 distinct dates before 2023), so it tracks Drop dates closely. It is the best date proxy available.
- `promo_types` contains `sldbonus` on Bonus Cards (196 in scope). It does **not** say which Drop a bonus belongs to, or whether it was Predetermined or Random.
- **No Drop grouping in the API.** The scryfall.com set page *does* group cards under ~448 Drop headings (for example `#bitterblossom-dreams`, `#step-and-compleat-bonus-cards`), but that is website HTML, not an API field.
- **No copyright field.** The card object has no printed copyright line or year.
- **Collector numbers aren't a date proxy.** Scryfall later back-filled low numbers: SLD 168–172 are dated 2026, sticker sheets 335–338 are 2025, and 2022 cards run up to 9995–9999.
- **Known date error:** SLU 504 Blast Zone is dated 2020-06-12 (UE1) and SLU 11–20 are dated 2021-03-05. But UE2 actually shipped 2021-05-07 with Blast Zone as its bonus (see Ultimate Editions below).
- **Access rules:** you must send `User-Agent` and `Accept` headers. `/cards/search` is limited to 2 req/s (other endpoints 10/s). Cache data for at least 24 h, and use [bulk data](https://scryfall.com/docs/api/bulk-data) ("Default Cards", ~78 MB) for bulk lookups. Sources: [API overview](https://scryfall.com/docs/api), [Rate limits](https://scryfall.com/docs/api/rate-limits).

### MTGJSON (Drop membership, bonus cards, bundles), recommended backbone

Downloads: `https://mtgjson.com/api/v5/SLD.json(.gz)` and `SLU.json`.

- **Card-level Drop link:** `cards[].subsets` holds "the names of the subset printings a card is in. Used primarily on 'Secret Lair Drop' cards" (v5.2.1). For example, SLD 1 → `["Eldraine Wonderland"]`. 138 distinct subset names appear among in-scope cards. 218 in-scope cards have no `subsets`. They are mostly Bonus Cards (the stained-glass planeswalkers 501–536, Jumpstart-style lands, ★ variants), and those are linked through products instead. Also: `sourceProducts` links each card to sealed-product UUIDs (v5.2.2), and `originalReleaseDate` is the "original release date … for a promotional card printed outside of a cycle window, such as Secret Lair Drop promotions" (v5.1.0). Source: [Card (Set) model](https://mtgjson.com/data-models/card/card-set/).
- **Drop products:** `sealedProduct[]` with `subtype: "secret_lair"` is one entry per Drop *edition*, so foil and non-foil are separate products, e.g. "Secret Lair Drop Bitterblossom Dreams" with `releaseDate`. `contents.deck` names a list in `decks[]` (card UUIDs + counts). `contents.card` is a **fixed bonus** (→ **Predetermined Bonus Card**). `contents.pack.code` (e.g. `bonus-bitterblossom-dreams`) points to `booster[code].sheets.*.cards`, a weighted map of card UUIDs (→ **Bonus Pool**). `contents.variable` covers other variable contents. Source: [Sealed Product](https://mtgjson.com/data-models/sealed-product/), [Sealed Product Contents](https://mtgjson.com/data-models/sealed-product/sealed-product-contents/).
- **Bonus coverage, 2019–2022 Drop editions (264):** 175 have a random bonus booster, 86 have a fixed bonus card, 1 (Secret Lair x MSCHF) uses `variable`, and 2 are Valentine's Day 2021 replacement Heliod packs. That is 106 distinct bonus boosters, with pool sizes from 2 to 47 cards. In 18 of them one card has ≥85% weight: a "regular" bonus with rare chase replacements such as Blueprint cards 603–607 or foil Persistent Petitioners 597.
- **Linkage coverage:** all 863 in-scope Scryfall SLD printings exist in MTGJSON (tokens are under `tokens[]`). 857 of them are reachable from a Drop deck, fixed bonus, or bonus booster. The 6 unlinked are 379★, 380★, 609, 700, 721 and 900, which are likely promos/specials ([MTG Wiki: Promos and prizes](https://mtg.wiki/page/Secret_Lair/Promos_and_prizes)).
- **Superdrops:** `subtype: "secret_lair_bundle"` products reference child Drop products via `contents.sealed`, and many names carry the Superdrop name (e.g. "Secret Lair Bundle All Natural Totally Refreshing Superdrop All 4 U"). This is **bundle** data (a Purchase concept), not a Superdrop catalog. It doesn't cover every Superdrop or standalone Drop, and 26 products have no `releaseDate`.
- **Where the sealed data comes from:** the sealed contents are hand-curated in [`mtgjson/mtg-sealed-content`](https://github.com/mtgjson/mtg-sealed-content) (MIT), and the bonus booster YAMLs are in [`taw/magic-search-engine`](https://github.com/taw/magic-search-engine) (MIT). Each bonus decision has a written audit ledger with citations: [2019–2020](https://github.com/mtgjson/mtg-sealed-content/blob/main/data/notes/sld-bonus-2019-2020.md), [2021–2022](https://github.com/mtgjson/mtg-sealed-content/blob/main/data/notes/sld-bonus-2021-2022.md), [bundle mappings](https://github.com/mtgjson/mtg-sealed-content/blob/main/data/notes/secret-lair-bundle-mappings.md). The ledgers say plainly that **pool weights are estimates, not official rates**. Pool *membership* comes from opening reports (Reddit, YouTube), the [Magic Librarities checklist](https://www.magiclibrarities.net/1299-rarities-secret-lair-drop-series-promos-english-cards-index.html) and the MTG Wiki. Foil and non-foil editions share pools by stated modeling assumption, and "observed lists are not a guarantee against future discoveries."
- **Licence:** MIT ([mtgjson.com/license](https://mtgjson.com/license/)). It does not override Wizards' IP terms or the Fan Content Policy for card text and images.

### MTG Wiki (Drop→Superdrop mapping, human cross-check)

- [Secret Lair/Drop Series](https://mtg.wiki/page/Secret_Lair/Drop_Series) has a drop list table with drop name, **SLD# range**, release date, non-foil/foil price, and a link to the Superdrop page, e.g. `[[Secret Lair Drop Series: Summer Superdrop|Mountain, Go]]`. You can get the wikitext via `https://mtg.wiki/api.php?action=parse&page=Secret_Lair/Drop_Series&prop=wikitext&format=json`. Each Superdrop page (e.g. [All-Natural, Totally Refreshing Superdrop](https://mtg.wiki/page/Secret_Lair_Drop_Series:_All-Natural,_Totally_Refreshing_Superdrop)) has per-drop card tables including bonus cards.
- [Secret Lair/Bonus cards](https://mtg.wiki/page/Secret_Lair/Bonus_cards) lists bonus cards by SLD# with type, variant and "exclusive to". Bonus families by era: stained-glass planeswalkers (2020–21), Jumpstart lands and Blueprint cards (2021), mirrored cards (2021, extremely rare), extended-art Slivers (2022–23).
- Caveats: SLD# ranges are given as "012 - 016" strings, so you have to parse them. Grouping comes from link targets. Standalone drops link to their own page.
- **Licence:** MTG Wiki is now operated by Scryfall, LLC, and its content is "released according to the [Creative Commons BY-NC-SA license](https://creativecommons.org/licenses/by-nc-sa/4.0/)" ([Scryfall Terms](https://scryfall.com/docs/terms)). A derived Drop→Superdrop table needs attribution and must stay non-commercial and share-alike.

### Official Wizards sources

- [secretlair.wizards.com](https://secretlair.wizards.com/us) only shows current products. It has no historical catalog and no API.
- Announcement articles on magic.wizards.com are authoritative for Superdrop membership and dates, but they are prose. Examples: [2019 recap](https://magic.wizards.com/en/news/announcements/secret-lair-recap-2019-11-25), [Secretversary 2020](https://magic.wizards.com/en/news/announcements/announcing-secret-lairs-secretversary-superdrop-2020-11-25), [Smitten 2021](https://magic.wizards.com/en/news/announcements/announcing-secret-lairs-smitten-superdrop-2021-02-10), [Out of Time 2021](https://magic.wizards.com/en/news/announcements/good-times-secret-lairs-out-time-superdrop-2021-08-24). Treat them as citations for resolving disputes, not as a data feed.

### Other community trackers

- [Lair Tracker](https://www.lairtracker.com/) has per-drop pages with Scryfall image links, but the site is "© … All Rights Reserved" and has no public API. Use it only as a manual reference.

## Answers to the ticket's sub-questions

### Card lists per Drop, collector numbers, finishes

Fully available. Use Scryfall `collector_number` + `finishes` per printing, and MTGJSON `subsets` / sealed `decks` for Drop membership. MTGJSON `finishes` matches Scryfall for all in-scope cards (0 mismatches).

### Printed copyright year (2019–2022)

Not available from any source.

- **Proxy:** the year of Scryfall `released_at`, which is identical to the year of MTGJSON `originalReleaseDate` for every SLD card checked (0 mismatches).
- **Risk window:** Drops sold in late 2022 and shipped in early 2023 (Scryfall dates 2022-11-28 → 2023-02-21). Print-on-demand (2019–2023) also means later print runs exist.
- **Recommendation:** filter on `released_at < 2023-01-01`, then hand-verify the boundary Drops against the copyright line on Scryfall's `large`/`png` images. Keep a small `copyright_year_override` table. Collector-number ranges must not be used as the proxy.

### Grouping Cards → Drops → Superdrops

- **Cards → Drops:** MTGJSON is solid. 857 of 863 in-scope cards are linked, and the 6 unlinked look like promos.
- **Drops → Superdrops:** no single machine source.
  - Primary: the MTG Wiki drop-list link targets (139 drops → 38 groups for 2019–2022). Cross-check with MTGJSON bundle products and official announcements.
  - Expect name normalisation between sources. Examples: MTGJSON "Secret Lair Drop Happy Yargle Day" vs wiki "Happy Yargle Day!", and "Mountain Go" vs "Mountain, Go".
  - Match on SLD collector-number ranges rather than names.

### Bonus Cards: Predetermined vs Bonus Pool

Available in MTGJSON:

- A `contents.card` entry is **Predetermined**.
- A `contents.pack` → `booster` sheet entry is a **Bonus Pool**. Pool membership is community-sourced and audited, and weights are estimates.

Gaps and modeling questions for SLD Vault:

1. **"Regular bonus + chase replacement" pools** (18 boosters with one ≥85% card, e.g. Thomas Baxa: Spellskite ~91% / Blueprints 7% / Petitioners 2%). Under the glossary these are *Random*, but collectors may expect the regular card to count toward **Complete**. This needs a domain decision.
2. Pools are modeled as shared between foil and non-foil editions of a Drop. That is a stated assumption, not verified collation.
3. Pools can change as new openings are reported, so re-sync periodically and diff.
4. The Viscera Seer serialized chase (`VS`) and similar one-offs are modeled only where they were attributed.

### Ultimate Edition contents and set codes

Both are in set code **`SLU`** (Scryfall and MTGJSON; [MTG Wiki UE1](https://mtg.wiki/page/Secret_Lair:_Ultimate_Edition), [UE2](https://mtg.wiki/page/Secret_Lair:_Ultimate_Edition_2)).

- **UE1** (released 2020-06-12, delayed from 2020-05-29; [announcement](https://magic.wizards.com/en/articles/archive/news/making-fetch-happen-secret-lair-ultimate-edition-2020-03-13)): SLU 1–5, the five enemy fetchlands, non-foil. MTGJSON product "Secret Lair: Ultimate Edition Box", deck "Making Fetch Happen".
- **UE2** (released 2021-05-07, delayed from 2021-03-05; [announcement](https://magic.wizards.com/en/articles/archive/news/announcing-secret-lair-ultimate-edition-2-2021-01-14)): SLU 11–20, the ten Pathways, foil-only, plus a foil **Blast Zone SLU 504** bonus. MTGJSON products "…Ultimate Edition 2 Box Black" and "…Box Grey", deck "Hidden Pathways", with `contents.card` Blast Zone.
- Scryfall dates these cards 2020-06-12 / 2021-03-05. Don't apply the copyright-year filter to SLU, because the glossary already puts all Ultimate Editions in scope.
- MTGJSON lists each Pathway twice because it splits double-faced cards into one entry per face (same number). Dedupe on `identifiers.scryfallId` or number.

### Adjacent sets that are out of scope by set code

These carry their own set codes, not SLD, so they fall outside Collection Scope as currently defined:

- `slx` Universes Within, 2022, 30 cards
- `slc` Secret Lair 30th Anniversary Countdown Kit, 2022, 145 cards
- `slp` Secret Lair Promo, 2023+

This is worth confirming with the collector.

## Licensing and redisplay (public app)

| Source | Terms | Implication |
|---|---|---|
| Scryfall data and images | Provided under the [Wizards Fan Content Policy](https://company.wizards.com/en/legal/fancontentpolicy). No paywalling, no implied Scryfall endorsement, no plain repackaging/proxying; must "create additional value". Images must not be cropped, distorted or watermarked, and must keep the artist/copyright line. Do not hammer the API; cache ≥24 h ([API docs](https://scryfall.com/docs/api)). | A free tracker is fine. Hot-link or cache images unmodified. |
| MTGJSON + mtg-sealed-content + magic-search-engine | MIT ([license](https://mtgjson.com/license/)) | Free to use and redistribute derived catalog data. Keep the copyright notice. |
| MTG Wiki | CC BY-NC-SA 4.0 ([Scryfall Terms](https://scryfall.com/docs/terms)) | Any committed Drop→Superdrop table derived from it needs attribution, must be non-commercial, and is share-alike. |
| Wizards IP (card names, text, art) | [Fan Content Policy](https://company.wizards.com/en/legal/fancontentpolicy): must be free, show the "unofficial Fan Content…" notice, use no Wizards logos, and leave legal notices intact. Third-party crossover IP (e.g. The Walking Dead, Godzilla) is called out under "Don't hurt others". | Add the FCP disclaimer to the app footer. Keep the app free. |
| Lair Tracker | All rights reserved | Do not ingest. Use only as a manual reference. |

## Recommended pipeline (for the build ticket)

1. Nightly, download MTGJSON `SLD.json.gz` + `SLU.json.gz` and Scryfall `default_cards` bulk data (or `e:sld`/`e:slu` search, paced at 2 req/s).
2. Card table: Scryfall printing (id, set, collector_number, finishes, released_at, image, prices), joined to MTGJSON by `identifiers.scryfallId`.
3. Scope filter: `set = 'sld' AND released_at < '2023-01-01'`, plus `set = 'slu'`, plus manual overrides.
4. Drops: MTGJSON `secret_lair` products, collapsed across foil/non-foil editions into one **Drop**. Members come from the deck plus `contents.card` (Predetermined). The Bonus Pool comes from the `contents.pack` → `booster` sheet.
5. Superdrops: a curated table keyed by Drop, seeded from MTG Wiki link targets and cross-checked with MTGJSON bundles. Credit the wiki as CC BY-NC-SA.
6. Re-diff bonus pools on each sync, and surface new members as "pool changed".
