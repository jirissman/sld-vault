# Moxfield deck integration options

Research for [#18](https://github.com/jirissman/sld-vault/issues/18) (child of the wayfinder map #1), written 2026-12-07.

**Question:** after v1, where the owner pastes a Moxfield deck URL onto a **Single** by hand, what are the options for linking Singles to the owner's Moxfield decks automatically?

**Short answer:** Moxfield has no public API, and its Terms of Service forbid automated access without Moxfield's approval. The undocumented `api2.moxfield.com` deck endpoint returns everything needed for matching (Scryfall id, set, collector number and finish per entry), and it serves public and unlisted decks without auth. The one legitimate way to use it is to **email support@moxfield.com, get written approval and an approved User-Agent, and only then add a low-frequency scheduled re-sync of decks that are already linked**. Private decks can't be read unattended. Until approval arrives, the robust, ToS-safe option is **user-driven import**: the owner pastes Moxfield's own text export (or uploads the CSV), and the Vault matches lines on set + collector number + finish.

## Source note

`moxfield.com` and `api2.moxfield.com` were not reachable from the environment this was written in (DNS blocked), so nothing below was observed live by us. Each claim cites the closest primary source that could be reached: Moxfield's own GitHub issue tracker, plus community codebases that document live requests and first-hand readings of the ToS, each with its date. Before anything is built, the owner should re-read the ToS at <https://moxfield.com/help/terms> in a browser.

## 1. Terms of Service and stated policy

- **ToS (effective 9 July 2026, at `moxfield.com/help/terms`)**: access is licensed "for your non-commercial personal use", and you may not "use any robot, spider or other automatic device, process or means to access the Site for any purpose, including monitoring or copying any information or material on the Site, except as expressly approved by Moxfield". Contact: support@moxfield.com. The terms do not mention an API. These are verbatim quotes from a first-hand reading on 2026-10-07 in [colombod-personal/the-vault `docs/compliance.md`](https://github.com/colombod-personal/the-vault/blob/main/docs/compliance.md#moxfield).
- **Stated API policy**: none is published. A community note quotes Moxfield's FAQ as saying "our API is not public", and says Moxfield will help personal, non-commercial projects through support@moxfield.com ([nSimonFR/nic-os `moxfield-sync.nix`](https://github.com/nSimonFR/nic-os/blob/main/hosts/rpi5/life/moxfield-sync.nix)). The best-known community parser has the same notice: "Moxfield.com prohibits scraping their website … For authorized access, please contact support@moxfield.com to request a custom User-Agent" ([lheyberger/mtg-parser README](https://github.com/lheyberger/mtg-parser#readme)).
- **Approved User-Agents exist.** In Moxfield's own public issue tracker, a developer reports a User-Agent that "support confirmed is whitelisted" ([moxfield/moxfield-public#143](https://github.com/moxfield/moxfield-public/issues/143), opened 2025-11-23, still open). Several projects ship a `MOXFIELD_USER_AGENT` secret for this ([PNRxA/tcglense](https://github.com/PNRxA/tcglense/blob/main/api/src/collection_import/moxfield.rs), [RafaelAugustScherer/commander-playtester `deck-proxy/README.md`](https://github.com/RafaelAugustScherer/commander-playtester/blob/main/deck-proxy/README.md)).

**Implication for SLD Vault:** a scheduled GitHub Actions job hitting `api2.moxfield.com` is an "automatic device" in the ToS's terms. It needs Moxfield's express approval first. SLD Vault is a single-owner, non-commercial tool reading only its owner's decks, so it is the kind of project support says it helps, but that is the owner's request to make.

## 2. What's reachable

All of this is undocumented and reverse-engineered by the community.

| Deck visibility | Endpoint | Auth | Notes |
|---|---|---|---|
| Public | `GET https://api2.moxfield.com/v3/decks/all/{publicId}` | none | One JSON object with every board, no pagination. `publicId` is the 22-character id in the deck URL, case-sensitive. A legacy `v2` shape also exists. |
| Unlisted | same | none | Works when the `publicId` is known (verified `visibility: "unlisted"` → 200). |
| Private | same | owner's session (`Authorization: Bearer <jwt>`) | Anonymous requests fail (401/403/404). |
| Owner's deck list | `GET /v2/decks/search-sfw?authorUserNames={user}&…` (add `showIllegal=true` so decks still being built show up) | none for public decks | Finds new decks without pasting URLs. |
| Collection / binders | `GET /v1/collections/search/{collectionPublicId}`, `/v1/trade-binders/...` | none if the collection is public, otherwise bearer | Not deck membership, so not needed for this question. |

Sources: [A66adon/FineMarket `research/moxfield/README.md`](https://github.com/A66adon/FineMarket/blob/main/research/moxfield/README.md) (live captures, 2026-11-02), [andrewgari/commander-lab `docs/moxfield-api.md`](https://github.com/andrewgari/commander-lab/blob/main/docs/moxfield-api.md) (reverse-engineered from build `moxfield-web-20260930.4`), [KaelSensei/MagicAIBuilder `docs/product/import-moxfield.md`](https://github.com/KaelSensei/MagicAIBuilder/blob/main/docs/product/import-moxfield.md), [nSimonFR/nic-os](https://github.com/nSimonFR/nic-os/blob/main/hosts/rpi5/life/moxfield-sync.nix).

**Private decks and the bearer token.** The token comes from `POST /v2/account/token`, which requires a Cloudflare Turnstile token in the body, so it can't be produced server-side. The JWT expires after hours, and refreshing it needs the session cookie ([andrewgari/commander-lab §3](https://github.com/andrewgari/commander-lab/blob/main/docs/moxfield-api.md)). Even a developer with a whitelisted User-Agent can't authenticate: the v2 token endpoint answers `"The Token field is required."` ([moxfield/moxfield-public#143](https://github.com/moxfield/moxfield-public/issues/143)). Pasting the owner's bearer token into a GitHub secret would therefore (a) break within hours, (b) put a full-account credential on the server, and (c) still be automated access. **Don't do it.** Unlisted decks cover the same need without auth.

**`x-moxfield-version` header.** The web app sends it on every request. The value comes from the build id, for example `moxfield-web-20260930.4` → `260930004`; older captures show `2024.08.18.1`. It was not required for reads ([andrewgari/commander-lab §1](https://github.com/andrewgari/commander-lab/blob/main/docs/moxfield-api.md), [thomasfeduk/Moxfield_Backup `dto_refs/collection/Request.txt`](https://github.com/thomasfeduk/Moxfield_Backup/blob/master/dto_refs/collection/Request.txt)). Mirroring it to look like the web app is impersonation, so leave it out.

## 3. Cloudflare, rate limits and stability

- **Cloudflare sits in front and behaves inconsistently.** A blocked request gets HTTP 403 with an HTML "Attention Required!" page. Reports from different projects disagree:
  - Browser User-Agent → 200, while `curl`, an empty UA or Python's default UA → 403 ([FineMarket](https://github.com/A66adon/FineMarket/blob/main/research/moxfield/README.md), 2026-11-02).
  - A custom UA `decksync/1.0` → 200 ([commander-lab](https://github.com/andrewgari/commander-lab/blob/main/docs/moxfield-api.md), 2026-10-01).
  - An honest, identifying UA → 403 ([sallaumen/deckex `lib/deckex/moxfield.ex`](https://github.com/sallaumen/deckex/blob/main/lib/deckex/moxfield.ex), 2026-08-13; [MagicAIBuilder](https://github.com/KaelSensei/MagicAIBuilder/blob/main/docs/product/import-moxfield.md), 2026-11-09).
  - Browser and curl UAs → 403, while a plain `User-Agent: PodPal` → 200 ([nathant8883/mtg_leaderboard deck-links design](https://github.com/nathant8883/mtg_leaderboard/blob/main/docs/plans/2026-12-05-deck-links-design.md), 2026-12-05).
  - A different project fetched through its own proxy because "Moxfield's Cloudflare policy rejected direct command-line access" ([codwats/prism](https://github.com/codwats/prism/blob/main/docs/research/multi-commander-import-signals.md)).

  The blocking depends on IP, UA and timing, and it changes. Datacenter IPs such as GitHub Actions runners or Vercel functions are the likeliest to be challenged. Spoofing browser headers to get past it is a ToS problem as well as a reliability one.
- **Rate limits:** none are published. Expect 429 under bursts. The community practice is serial requests, a delay of a few seconds, backoff, no retry on 403 or 429, and caching on deck `version` or `lastUpdatedAtUtc` ([nic-os](https://github.com/nSimonFR/nic-os/blob/main/hosts/rpi5/life/moxfield-sync.nix), [MagicAIBuilder](https://github.com/KaelSensei/MagicAIBuilder/blob/main/docs/product/import-moxfield.md)). Responses are `cache-control: no-store` ([FineMarket §3.3](https://github.com/A66adon/FineMarket/blob/main/research/moxfield/README.md)).
- **Stability:** there is no versioned schema. `v2` and `v3` coexist with different shapes, and the auth endpoints have changed (`api.moxfield.com/v1` → `api2.../v2` with Turnstile). Expect breakage without notice.

## 4. Matching deck entries to SLD Singles

Each `v3` entry lives at `boards.<board>.cards.<uniqueCardId>` and carries ([commander-lab §2.1](https://github.com/andrewgari/commander-lab/blob/main/docs/moxfield-api.md), [FineMarket](https://github.com/A66adon/FineMarket/blob/main/research/moxfield/README.md)):

- `quantity`, `boardType`
- `finish`: `"nonFoil" | "foil" | "etched"`. This is the authoritative field; `isFoil` is a legacy mirror.
- `card.scryfall_id`, `card.set` (for example `sld`), `card.cn` (collector number), `card.name`, `card.lang`
- `isProxy`, `isAlter`

**Yes, a deck can be matched exactly.** Scryfall uses one id per printing and lists its finishes as options, which is how the glossary defines **Card**. So the join key is `(scryfall_id, finish)`, with `(set, collector number, finish)` as a fallback that works for text exports too. Edge cases:

- SLD foil-only printings get their own collector numbers with a `★` suffix ([Boffo90/cardwright `docs/decisions.md`](https://github.com/Boffo90/cardwright/blob/main/docs/decisions.md)), so they have their own Scryfall id.
- Skip `isProxy` entries. Proxies are not Singles.
- Quantity greater than 1 means the deck uses several Singles of the same Card and finish.
- **Ultimate Edition** cards don't carry the SLD set code, so match them on Scryfall id, not on set.

Moxfield deck entries say which printing and finish a deck uses, not which physical copy. If the owner has two foil copies of the same Card, linking stays ambiguous: the sync can tell how many such Singles are in the deck, but not which ones.

## 5. User-facing export options (no automation, no ToS issue)

- **Deck text export** (Moxfield's Export → copy for Moxfield): one line per entry, `<qty> <Name> (<SET>) <CN>`, followed by `*F*` for foil, `*E*` for etched, `*A*` for alter, plus `#tags`. There are no section headers ([andrewgari/commander-lab `docs/EXPORT_FORMAT_SYNTAX.md`](https://github.com/andrewgari/commander-lab/blob/main/docs/EXPORT_FORMAT_SYNTAX.md), [dan-blanchard/mtg-skills `export_deck.py`](https://github.com/dan-blanchard/mtg-skills/blob/main/mtg-utils/src/mtg_utils/export_deck.py)). It carries set + CN + finish but no Scryfall id, which is enough to match SLD Singles.
- **Collection CSV export/import**: columns `Count, Tradelist Count, Name, Edition, Condition, Language, Foil, Tags, Last Modified, Collector Number, Alter, Proxy, Purchase Price`. `Foil` is blank, `foil` or `etched`. There is no Scryfall id and **no deck membership** ([hasanaburayyan/mox-to-square `mtgsync/moxfield.py`](https://github.com/hasanaburayyan/mox-to-square/blob/main/mtgsync/moxfield.py), checked against a real export in Oct 2026; [Leyline-Coding/scryme](https://github.com/Leyline-Coding/scryme/blob/main/backend/src/importers/moxfield.py)). This could feed a Binder-vs-collection reconciliation, but it does not link Singles to decks.
- **No bulk deck export.** Decks are exported one at a time. "Export all decks at once" is an open feature request from 2023 ([moxfield/moxfield-public#54](https://github.com/moxfield/moxfield-public/issues/54)).

## 6. Community libraries

| Library | Language | What it does | Notes |
|---|---|---|---|
| [lheyberger/mtg-parser](https://github.com/lheyberger/mtg-parser) | Python (`pip install mtg-parser`) | Parses deck URLs from Moxfield and other sites, plus MTGO/MTGA text | Maintained (pushed 2026-11). Takes a custom `httpx` client so an approved UA can be passed in. States the ToS caveat itself. |
| [thomasfeduk/Moxfield_Backup](https://github.com/thomasfeduk/Moxfield_Backup) | Python | Backs up decks, collection and binders with a bearer token | Bearer-token approach, which is ruled out above. |
| [natefinch/moxtags](https://github.com/natefinch/moxtags) | Browser extension | Reads deck JSON in the user's own logged-in tab, private decks included, without capturing tokens | Shows the only clean private-deck path: run in the owner's browser. Too heavy for v2. |

Any of these is a thin wrapper over the same unofficial endpoint. Writing our own ~50-line client (fetch `v3` → map to `(scryfall_id, finish, quantity)`) is simpler than taking a dependency.

## 7. Options compared

| # | Option | Automatic? | ToS | Private decks | Robustness | Cost |
|---|---|---|---|---|---|---|
| A | **v1 as is**: paste deck URL per Single, cache name | no | ✅ | ✅ (URL only) | ✅ | $0 |
| B | **Paste deck export text** on a deck link, then auto-match lines to Singles on set + CN + finish | semi (one paste per deck) | ✅ user-driven | ✅ owner can export any deck | ✅ stable, documented-by-use format | $0 |
| C | **Approved-UA scheduled sync**: GitHub Actions job re-fetches `v3/decks/all/{publicId}` for already-linked decks, diffs on `version` | yes | ✅ **only after written approval** | ❌ make the decks unlisted instead | ⚠️ undocumented API, Cloudflare | $0 |
| D | Same as C without approval, or with browser-spoofed headers | yes | ❌ breaches §"robot … except as expressly approved" | ❌ | ❌ blocked unpredictably | $0 |
| E | Owner's bearer token as a secret | yes | ❌ | ✅ until it expires (hours) | ❌ Turnstile login, can't refresh | $0 |
| F | Browser extension or bookmarklet reading the owner's open deck tab | on demand | ⚠️ grey (a manual action in the owner's own session) | ✅ | ⚠️ breaks on SPA changes | $0 + extension work |

## Recommendation

1. **Next step after v1: option B.** Add "paste Moxfield export" to a deck link. Parse `qty Name (SET) CN [*F*|*E*]` and link that many matching Singles to the deck, flagging lines the Vault can't resolve: no owned Single, ambiguous duplicates, or out of scope. Moxfield stays the source of truth, the owner re-pastes when a deck changes, and nothing automated touches Moxfield.
2. **In parallel, the owner (not the agent) emails support@moxfield.com** to ask for written approval and an approved User-Agent for a single-owner, non-commercial tool that reads only the owner's own public or unlisted decks a few times a day.
3. **If approved: option C.** Use a scheduled GitHub Actions job, serial requests a few seconds apart, the approved UA as a repo secret, and no `x-moxfield-version` or browser headers. Re-fetch only decks that are already linked, skip a deck when its `version` is unchanged, and stop on any 403/429/HTML response without retrying. Matching uses `(scryfall_id, finish)`, falling back to set + CN. Keep the decks the owner wants synced **unlisted** rather than private. Option B's parser stays as the fallback when the sync is refused.
4. **Never** options D or E: no spoofed headers, no owner bearer token, no credential handling.

## Risks

- **ToS:** automated access without written approval breaches the terms. Approval may never come (another project's request had no answer after weeks: [the-vault compliance.md](https://github.com/colombod-personal/the-vault/blob/main/docs/compliance.md)).
- **Cloudflare:** even an approved client is stopped at the login endpoint ([#143](https://github.com/moxfield/moxfield-public/issues/143)), and GitHub Actions or Vercel datacenter IPs may be blocked regardless of UA.
- **Schema drift:** the endpoint and shape are undocumented (`v2` → `v3`). A contract test on a saved fixture should fail loudly when the shape changes.
- **Ambiguity:** deck entries name a printing and finish, not a physical copy. With duplicate Singles, the sync can only claim N of them, so the data model needs a rule for which ones.
- **Private decks:** unreachable unattended. The owner must accept unlisted visibility for synced decks, or keep using B for private ones.
- **Text-export quirks:** the set code is uppercase in exports and lowercase in the API. `★` collector numbers, double-faced names (`A // B`) and the `*A*`/`#tag` suffixes need tolerant parsing.
