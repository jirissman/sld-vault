# Store one Market Value per day, not raw price fields

The daily price refresh stores at most one USD number per **Card** + finish and per **Edition**, plus a flag saying whether it came from sales or from listings. The number is the first non-null value in a fixed fallback chain:

- **Card** + finish: Scryfall market → TCGCSV `marketPrice` → TCGCSV `directLowPrice` → TCGCSV `midPrice`
- **Edition** (**Box**): TCGCSV `marketPrice` → `directLowPrice` → `midPrice`

The two market prices are sales-based; `directLowPrice` and `midPrice` are listing-based. When nothing is found, no row is written (never null, never zero), and the latest row stays the current **Market Value**. Everything else the sources offer (low, high, the other source's value) is discarded at ingest. The database is Neon Free (~0.5 GB), and the owner would rather keep a longer history of one number than a shorter history of many, so the fallback choice is made once, at ingest, and can't be re-made later from stored data.

## Considered Options

- **Store every field from both sources.** Roughly 10k rows a day, which would fill the free database in about a year and leaves no room for the TCGCSV backfill from 2024-02-08.
- **TCGCSV first, Scryfall as a safety net.** That gives one consistent series across backfill and daily refreshes. Scryfall was kept first because it maps straight onto **Card** + finish and is the more robust service. Both report TCGplayer's market price, so the two series should agree.
- **Fall back to `lowPrice`.** It is the cheapest listing in any condition, too noisy for a Near Mint collection.
- **Manual Market Value overrides.** Not in v1.

## Consequences

- Backfilled history (from TCGCSV) uses the same chain without the Scryfall step.
- Market Value as of a past date is the latest row on or before it, else the earliest row stored. **Cost Basis** allocation for Purchases made before 2024 relies on that.
