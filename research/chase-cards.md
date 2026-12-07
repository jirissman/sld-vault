# Research: Did Bonus Pool Drops have Chase Cards?

Question ([#16](https://github.com/jirissman/sld-vault/issues/16)): did any 2019–2022 Secret Lair **Drop** whose usual bonus is a **Bonus Pool** (not one **Predetermined** card) also have **Chase Cards**? Which Drops and which Cards? How well does the seeding rule from [#10](https://github.com/jirissman/sld-vault/issues/10), "a pool card whose sibling has ≥85% weight is a Chase Card", find them?

Investigated 2026-12-07. Sources and snapshots:

- [`mtgjson/mtg-sealed-content`](https://github.com/mtgjson/mtg-sealed-content/tree/2da66ea49f7680f908342463adf8f796155b28e5) @ `2da66ea`: `data/products/SLD.yaml` (which product uses which bonus booster, and release dates) and the bonus audit ledgers in `data/notes/`.
- [`taw/magic-search-engine`](https://github.com/taw/magic-search-engine/tree/f3fd47f79378276fe500868fe880f1a6e8c0af7b) @ `f3fd47f`: the bonus booster YAMLs in `data/boosters/sld/` and the evidence ledgers in `data/boosters/notes/`. MTGJSON's `SLD.json` `booster` sheets are generated from these YAMLs.
- Card names for collector numbers: XMage's [`SecretLairDrop.java`](https://github.com/magefree/mage/blob/master/Mage.Sets/src/mage/sets/SecretLairDrop.java).

`mtgjson.com`, `api.scryfall.com`, `scryfall.com` and `mtg.wiki` could not be reached from the research environment, so the MTGJSON numbers come from the upstream YAMLs it is built from. As a cross-check, those YAMLs give exactly the **18 boosters with one card ≥85%** that [`research/catalog.md`](https://github.com/jirissman/sld-vault/blob/research/catalog/research/catalog.md) counted in MTGJSON `5.3.0+20261206`. MTG Wiki and opening reports are cited as the ledgers quote them.

Scope: every `subtype: SECRET_LAIR` product in `SLD.yaml` with a `release_date` in 2019–2022 that uses a bonus booster (`contents.pack`). Foil, non-foil and etched editions are collapsed into one Drop. That gives 101 Drops, counting Tokyo Lands etched separately because of its product name.

## TL;DR

- **Yes, and it is common.** **52 Drops** with a Bonus Pool (two or more regular outcomes) also have Chase Cards in the working model. All are from **August 2021 onward**. No 2019–2020 Drop and no early-2021 Drop (through Black is Magic, May 2021) has a modeled chase.
- The chase families are **Blueprint MK1** (SLD 603–607), **Blueprint MK2** (691–695), foil **Persistent Petitioners** (593–601), **Shadowborn Apostle** (680–688), **Sliver Hive** (668) and the serialized **Viscera Seer** (`VS`, Praetors only, which is not a pool Drop).
- **The ≥85% rule is precise but misses most Chase Cards.** It flags **18 boosters = 13 Drops** (not 18 Drops: the Signets, Voss, Baxa and D&D have per-edition boosters). All 13 are true positives and there are no false positives. But it **misses all 52 Bonus Pool Drops with chases**, because in a pool no single card reaches 85%.
- **Better seeding rule:** a Card in a known chase family (the list above) is a Chase Card. Every booster in scope fits it exactly: the regular branch never contains a family card, and every other branch contains only family cards. A per-card weight threshold would also separate them today (regular ≥2.275%, chase ≤2%), but the margin is thin and the weights are estimates.
- **Caveat:** the ledgers say pool membership comes from opening reports and checklists, **weights are estimates**, and "observed lists are not a guarantee against future discoveries". Blueprint eligibility for some Drops is an audit assumption, applied to all editions of a Drop.

## How chases are modeled upstream

Each bonus booster is "the complete one-card bonus slot, including rare replacements" ([2021–2022 ledger](https://github.com/mtgjson/mtg-sealed-content/blob/2da66ea49f7680f908342463adf8f796155b28e5/data/notes/sld-bonus-2021-2022.md)). The YAML splits the slot into weighted branches. For example, Culture Shocks: Naya:

```yaml
any:
- rawquery: e:{set} number:520,521,530,533,535   # regular walkers
  chance: 93
- rawquery: e:{set} number:603,604,605,606,607   # Blueprint MK1
  chance: 7
```

([`bonus-culture-shocks-naya.yaml`](https://github.com/taw/magic-search-engine/blob/f3fd47f79378276fe500868fe880f1a6e8c0af7b/data/boosters/sld/bonus-culture-shocks-naya.yaml))

The rates the ledger uses:

- Blueprints are a 7% category, split equally across the five cards (1.4% each). "Blueprint probability is 7% total, 1.4% per card, rather than 7% each." The 2022 rate is described as "the user-provided 7% collation rate".
- A Petitioner, Apostle or Hive branch is "an estimated 2% chase branch". Regular outcomes get 91% when that branch exists and 93% without it.
- "A confirmed member establishes the full corresponding pool": one Blueprint pull makes the Drop eligible for all five cards of that Blueprint family.

MTGJSON flattens these branches into a single weighted sheet, so **the branch structure (regular vs chase) is lost in `SLD.json`**. That is why #10 needed a heuristic.

## Bonus Pool Drops with Chase Cards (52)

"Regular" is the number of cards in the regular branch. Release dates are from `SLD.yaml`. Each row's booster YAML is `data/boosters/sld/bonus-<slug>.yaml`, and its evidence is in the [search-engine 2021–2022 ledger](https://github.com/taw/magic-search-engine/blob/f3fd47f79378276fe500868fe880f1a6e8c0af7b/data/boosters/notes/sld-bonus-2021-2022.md) (master table "Booster code | Regular | Blueprint | Special"). Astrology evidence is in the [Astrology ledger](https://github.com/taw/magic-search-engine/blob/f3fd47f79378276fe500868fe880f1a6e8c0af7b/data/boosters/notes/sld-astrology.md).

| Release | Drop | Regular | Chase Cards (SLD #) | Key evidence |
|---|---|---|---|---|
| 2021-08-25 | Culture Shocks: Bant | 6 walkers | Blueprint MK1 603–607 | [402-box report](https://www.reddit.com/r/mtgfinance/comments/phhgcr/secret_lair_secretorium_superdrop_bonus_card/); Bant MK1 is checklist-supported ([thread](https://www.reddit.com/r/magicTCG/comments/pkk3xj/which_secret_lairs_get_what_bonus_cards/)) |
| 2021-08-25 | Culture Shocks: Esper | 5 walkers | MK1 603–607 | 402-box report "including Blueprint replacements" |
| 2021-08-25 | Culture Shocks: Grixis | 5 walkers | MK1 603–607 | same |
| 2021-08-25 | Culture Shocks: Jund | 4 walkers | MK1 603–607 | same; Jund-specific Monument report in the thread above |
| 2021-08-25 | Culture Shocks: Naya | 5 walkers | MK1 603–607 | same (11 Nahiri in 56 Naya boxes, plus Blueprints) |
| 2021-08-25 | Showcase: Strixhaven | 6 lands | MK1 603–607 | [StarthreadX per-box report](https://www.reddit.com/r/mtgfinance/comments/pdknlu/comment/hazqrkw/) |
| 2021-10-29 | Special Guest: Jen Bartel | 3 lands | MK1 603–607 | Magic Librarities checklist; serialized Seer **excluded** (no attributable pull) |
| 2022-01-28 | Monster Movie Marathon | 20 lands | MK1 603–607 | [Oct. Superdrop compilation](https://www.reddit.com/r/magicTCG/comments/swenls/) |
| 2022-01-28 | Showcase: Midnight Hunt | 23 lands | MK1 603–607; Petitioners 596 | same |
| 2022-01-28 | Showcase: Monster Anatomy 101 | 19 lands | MK1 603–607; Petitioners 596 | same |
| 2022-01-28 | Showcase: Thrilling Tales of the Undead | 25 lands | MK1 603–607; Petitioners 596 | same |
| 2022-04-29 | Astrology Lands: Capricorn | 40 lands | MK1 603–607; Petitioners 593; Sliver Hive 668 | Astrology ledger |
| 2022-05-06 | Far Out, Man | 22 lands | MK1 603–607; Petitioners 595, 598 | [Secretversary 2021 compilation](https://www.reddit.com/r/magicTCG/comments/uq66k3/secret_lair_secretversary_2021_bonus_card/) |
| 2022-05-06 | PixelSnowLands.jpg | 31 lands | MK1 603–607; Petitioners 598 | same; [Booster Cracker 1:31](https://www.youtube.com/watch?v=vjebl9Ue4BU&t=91s) shows Blueprint Ornithopter |
| 2022-05-06 | The Dracula Lands | 22 lands | MK1 603–607; Petitioners 598 | [14-box opening](https://www.youtube.com/watch?v=hsSumFU6zQM), Swiftfoot Boots 606 at 23:55 |
| 2022-05-06 | Welcome to Castle Dracula | 3 lands | MK1 603–607; Petitioners 598 | [Castle thread](https://www.reddit.com/r/magicTCG/comments/umw7xb/welcome_to_castle_dracula_bonus_card/): Boots 606 from a non-foil box |
| 2022-05-15 | Astrology Lands: Aquarius | 40 lands | MK1 603–607 | Astrology ledger (Petitioners 593 checklist-only, excluded) |
| 2022-07-22 | Introducing Kaito Shizuki | 6 Slivers | MK1 603–607; Petitioners 599 | [Feb. 2022 compilation](https://www.reddit.com/r/magicTCG/comments/wakjvt/secret_lair_february_2022_bonus_card_compilation/) |
| 2022-07-22 | Kamigawa: the Manga, the Cards | 6 Slivers | MK1 603–607 | same; [Ornithopter report](https://www.reddit.com/r/magicTCG/comments/wn4l06/comment/ik554jl/) |
| 2022-07-22 | Li'l Walkers | 6 Slivers | MK1 603–607; Petitioners 599 | Feb. 2022 compilation |
| 2022-07-22 | Pictures of the Floating World | 6 Slivers | MK1 603–607 | same |
| 2022-07-22 | Shades Not Included | 4 Slivers | MK1 603–607; Petitioners 599 | same |
| 2022-07-22 | Showcase: Neon Dynasty (Neon Ink) | 6 Slivers | MK1 603–607 | same |
| 2022-07-22 | Special Guest: Yuko Shimizu | 5 Slivers | MK1 603–607; Petitioners 599 | same |
| 2022-07-29 | Astrology Lands: Aries | 40 lands | MK1 603–607 | Astrology ledger (MK1 here is the shared-pool inference) |
| 2022-07-29 | Astrology Lands: Pisces | 40 lands | MK1 603–607; Sliver Hive 668 | Astrology ledger |
| 2022-08-05 | Just Some Totally Normal Guys | 5 Slivers | Blueprint MK2 691–695 | [Apr. 2022 compilation](https://www.reddit.com/r/magicTCG/comments/wn4l06/secret_lair_april_2022_bonus_card_compilation/) |
| 2022-08-05 | Pride Across the Multiverse | 2 walkers | MK1 603–607 | [June 2022 compilation](https://www.reddit.com/r/magicTCG/comments/xo66wh/june_2022_superdrop_secret_lair_bonus_card/): Rogue's Passage replacing a walker |
| 2022-08-05 | Showcase: Streets of New Capenna (Gilded) | 7 Slivers | MK2 691–695; Apostle 684 | Apr. 2022 compilation |
| 2022-08-05 | Special Guest: Matt Jukes | 6 Slivers | MK2 691–695 | same; Apostle 684 **excluded** as checklist-only |
| 2022-09-02 | Astrology Lands: Taurus | 40 lands | MK1 603–607 | Astrology ledger (inference) |
| 2022-09-13 | Rule the Room | 5 Slivers | MK2 691–695 | [Blueprint Sorcerous Spyglass from the foil edition](https://www.reddit.com/r/magicTCG/comments/xo66wh/comment/ircgofk/) |
| 2022-09-13 | Special Guest: Kelogsloops | 5 Slivers | MK2 691–695; Apostle 683 | [Blueprint Reliquary Tower 695](https://www.reddit.com/r/magicTCG/comments/xo66wh/comment/ir4i5xr/) |
| 2022-09-23 | Astrology Lands: Gemini | 40 lands | MK1 603–607 | Astrology ledger (Blueprint observed) |
| 2022-10-04 | Astrology Lands: Leo | 40 lands | MK1 603–607 | Astrology ledger (inference) |
| 2022-10-21 | Astrology Lands: Cancer | 40 lands | MK1 603–607 | Astrology ledger (Blueprint observed) |
| 2022-10-25 | Astrology Lands: Libra | 40 lands | MK1 603–607; Petitioners 593; Sliver Hive 668 | Astrology ledger |
| 2022-10-25 | Astrology Lands: Virgo | 40 lands | MK1 603–607 | Astrology ledger (Blueprint observed) |
| 2022-10-25 | Imaginary Friends | 5 Slivers | MK2 691–695 | [Reliquary Tower report](https://www.reddit.com/r/magicTCG/comments/ylktj8/comment/iybxf9n/) |
| 2022-10-25 | In Memoriam: Jaya Ballard | 5 Slivers | MK2 691–695 | [Aug. 2022 compilation](https://www.reddit.com/r/magicTCG/comments/ylktj8/august_2022_superdrop_secret_lair_bonus_card/) |
| 2022-10-25 | Showcase: Dominaria United (Textured) | 4 Slivers | MK2 691–695 | [Tangle Wire report](https://www.reddit.com/r/magicTCG/comments/ylktj8/comment/ivv0r8s/) |
| 2022-11-14 | Li'l'er Walkers | 2 Slivers | Apostle 687 | [Opening MTG 1:24](https://www.youtube.com/watch?v=5w5GSoW-44w&t=84s) (Roman Klonek Apostle) |
| 2022-11-17 | Look at the Kitties | 3 Slivers | Apostle 685 | [MTG Wiki](https://mtg.wiki/page/Secret_Lair_Drop_Series:_Look_at_the_Kitties) lists the MEYOCO Apostle; estimated 98%/2% |
| 2022-12-05 | If Looks Could Kill | 8 Slivers | MK2 691–695; Apostle 682 | [Booster Cracker 2:37](https://www.youtube.com/watch?v=FPdKiesb5is&t=157s): Blueprint Pilgrim's Eye 692 |
| 2022-12-05 | Special Guest: Junji Ito | 7 Slivers | MK2 691–695; Apostle 682 | [Oct. 2022 compilation](https://www.reddit.com/r/magicTCG/comments/zt4llb/october_2022_superdrop_secret_lair_bonus_card/) |
| 2022-12-05 | Special Guest: Yoji Shinkawa | 7 Slivers | MK2 691–695; Apostle 682 | same |
| 2022-12-05 | The Space Beyond the Stars | 7 Slivers | MK2 691–695 | same; [Pilgrim's Eye report](https://www.reddit.com/r/magicTCG/comments/zt4llb/comment/j43dcu0/) |
| 2022-12-05 | The Weirdest Pets in the Multiverse | 8 Slivers | MK2 691–695 | [Awesome Possum 2:24](https://www.youtube.com/watch?v=Y-lPU3kUfYo&t=144s): Blueprint Reliquary Tower 695 |
| 2022-12-05 | Totally Spaced Out (Galaxy) | 8 Slivers | MK2 691–695; Apostle 684 | Oct. 2022 compilation |
| 2022-12-19 | Just Add Milk | 4 Slivers | Apostle 687 (Blueprints **excluded**) | [Apostle thread](https://www.reddit.com/r/magicTCG/comments/zum83z/); Librarities attributes 687 |
| 2022-12-27 | Astrology Lands: Sagittarius | 40 lands | MK1 603–607 | Astrology ledger (inference) |
| 2022-12-27 | Astrology Lands: Scorpio | 40 lands | MK1 603–607 | Astrology ledger (Blueprint observed) |

Card names: 593–601 Persistent Petitioners, 603 Eldrazi Monument, 604 Ornithopter, 605 Panharmonicon, 606 Swiftfoot Boots, 607 Rogue's Passage, 668 Sliver Hive, 680–688 Shadowborn Apostle, 691 Hedron Archive, 692 Pilgrim's Eye, 693 Sorcerous Spyglass, 694 Tangle Wire, 695 Reliquary Tower ([XMage SLD set list](https://github.com/magefree/mage/blob/master/Mage.Sets/src/mage/sets/SecretLairDrop.java)). All are foil.

**How strong is the evidence?** It varies. The Culture Shocks, Strixhaven, Dracula, PixelSnowLands, Rule the Room, Kelogsloops, If Looks Could Kill, Weirdest Pets and the Apostle Drops have Drop-specific pulls. For other Drops the chase rests on a superdrop-wide compilation or a checklist, and the ledger keeps it on that basis. For five Astrology signs (Aries, Taurus, Leo, Aquarius, Sagittarius) Blueprint eligibility is an explicit modeling inference: "First-family Blueprints are supported in seven signs (Gemini, Cancer, Virgo, Libra, Scorpio, Capricorn and Pisces)… Blueprint eligibility for the other five signs [is an] explicit modeling assumption" ([Astrology ledger](https://github.com/taw/magic-search-engine/blob/f3fd47f79378276fe500868fe880f1a6e8c0af7b/data/boosters/notes/sld-astrology.md)).

**Scope boundary.** The December 2022 Drops (2022-12-05 to 2022-12-27) fall inside the Nov 2022–Feb 2023 window that #10 hand-checks for copyright year. Whether they are in Collection Scope is decided by the override list, not by this research.

## Bonus Pool Drops without Chase Cards (36)

All 18 Drops from 2019–2020, plus Secretversary 2020 (A Box of Rocks, We Hope You Like Squirrels), Kaldheim Parts 1 and 2, Faerie Faerie Faerie Rad, Unfathomable Crushing Brutality, Black is Magic, Mother's Day 2021, Fiona Staples, Li'l Giri Saves the Day, The Tokyo Lands, and the six December 2022 Drops (Kozyndan ×2, Meaning of Life, Time Trouble Two, Welcome to the Fungal, Wizards of the Street).

Some of these are deliberate exclusions, not proof that no chase exists:

- **2019–2020**: the pools use "equal weights… documented estimates". No chase is modeled, and no unresolved membership conflict was found ([2019–2020 ledger](https://github.com/mtgjson/mtg-sealed-content/blob/2da66ea49f7680f908342463adf8f796155b28e5/data/notes/sld-bonus-2019-2020.md)).
- **Early-2021 pools**: "No Blueprint or other chase is added" ([2021–2022 ledger](https://github.com/mtgjson/mtg-sealed-content/blob/2da66ea49f7680f908342463adf8f796155b28e5/data/notes/sld-bonus-2021-2022.md)). This fits the first modeled Blueprint being Saturday Morning D&D (June 2021), a single-card Drop.
- **Li'l Giri**: "Blueprint and Apostle branches are removed."
- **The Tokyo Lands**: the inherited MK2 branch was removed "after repeated source checks found no attributable pull… Reopen Blueprint eligibility if a product-specific report appears."
- **December 2022 six**: "Blueprint/Apostle candidates… excluded. Collective wiki descriptions and Lair Tracker catalogs lack attributable pulls."
- **Mother's Day 2021**: a Blueprint attribution was "ambiguous; do not add a Mother's Day Blueprint or serialized Seer branch."

Treat these as **candidates the override file may flip later** if new opening evidence appears.

## Evaluating the ≥85% seeding rule

In MTGJSON's flattened sheet, the rule marks as Chase every card in a booster where some other card has ≥85% weight.

### What it flags: 18 boosters → 13 Drops (all regular-bonus-is-one-card)

| Drop | Booster(s) | Regular card (weight) | Chase Cards |
|---|---|---|---|
| Saturday Morning D&D | `…-dandd`, `…-dandd-foil-drop` | Crash Through 591 (93%) | MK1 603–607 |
| OUR SHOW IS ON FRIDAY | `bonus-our-show-is-on-friday-can-you-make-it` | Arlinn 516 (93%) | MK1 |
| The Full-Text Lands | `bonus-the-full-text-lands` | Terramorphic Expanse 585 (93%) | MK1 |
| Purrfection | `bonus-purrfection` | Forest 576 (91%) | MK1; Petitioners 598 |
| Artist Series: Mark Poole | `bonus-artist-series-mark-poole` | Brainstorm 582 (93%) | MK1 |
| Dan Frazier: Allied Signets | non-foil + etched boosters | Arcane Signet 589 (93%) | MK1 |
| Dan Frazier: Enemy Signets | non-foil + etched boosters | Arcane Signet 589 (93%) | MK1 |
| Phyrexian Praetors | `bonus-phyrexian-praetors-compleat-edition` | Swamp 560 (92.8%) | MK1; Viscera Seer VS (0.2%) |
| Artist Series: Johannes Voss | non-foil + foil boosters | Sphere of Safety 588 (91%) | MK1; Petitioners 597 |
| Artist Series: Thomas Baxa | non-foil + foil boosters | Spellskite 587 (91%) | MK1; Petitioners 597 |
| Kamigawa Ink | `bonus-kamigawa-ink` | Island 553 (93%) | MK1 |
| Math Is For Blockers | `bonus-math-is-for-blockers` | Wrexial 584 (93%) | MK1 |
| Teferi's Time Trouble | `bonus-teferis-time-trouble` | Island 551 (91%) | MK1; Petitioners 597 |

**False positives: none.** In every flagged booster, the ≥85% card is the regular bonus and all its siblings are chase-family cards. Two edge cases to watch:

- In the Signets and Saturday Morning D&D, the regular card's **finish differs by Edition** (non-foil vs etched Arcane Signet; non-foil vs foil Crash Through), and the Blueprints are always traditional foil ([2021–2022 ledger](https://github.com/mtgjson/mtg-sealed-content/blob/2da66ea49f7680f908342463adf8f796155b28e5/data/notes/sld-bonus-2021-2022.md), "Edition policy"). The rule is right about the Card, but ingest must record the bonus finish per Edition.
- The Full-Text Lands had one anomalous **Teferi 526** pull. It is excluded from the model and "close[d]… by audit decision". If it is ever added as a 2% branch, the rule would label it Chase, which may be wrong (a packing error is not a chase).

The ticket's "18 Drops" are really **18 boosters**. Several Drops use a separate booster per Edition.

### What it misses: all 52 Bonus Pool Drops with chases

Every Drop in the 52-row table above is a **false negative**. In a pool, the 91–93% regular share is split across 2–40 cards, so the biggest single card is at most 46.5% (Pride Across the Multiverse, 2 walkers). That never reaches 85%. The rule also cannot fire for the Apostle-only Drops (Li'l'er Walkers, Look at the Kitties, Just Add Milk), where the regular share is 98%.

Recall: 13 of 65 Drops with chases (20%). Precision: 13 of 13.

### Recommended seeding rule

**Chase Card = a Card in a known chase family**, maintained as a short list in the override file:

| Family | SLD # | Era (in scope) |
|---|---|---|
| Blueprint MK1 | 603–607 | Jun 2021 – Dec 2022 |
| Blueprint MK2 | 691–695 | Aug – Dec 2022 |
| Persistent Petitioners (foil bonus variants) | 593–601 | Oct 2021 – Oct 2022 (600–601 are 2023+) |
| Shadowborn Apostle | 680–688 | Aug – Dec 2022 (several outside scope) |
| Sliver Hive | 668 | 2022 Astrology |
| Viscera Seer, serialized | `VS` | Praetors (Oct 2021) |

Checked against all 101 in-scope boosters: no family card is ever a regular outcome, and every non-regular branch contains only family cards. **0 false positives and 0 false negatives** against the upstream branch structure.

Alternatives considered:

- **Per-card weight threshold.** The highest chase card is 2.0% (single Petitioner/Apostle) and the lowest regular card is 2.275% (Astrology's 40-land pool). A cutoff such as "≤2%" separates them today, but the margin is 0.275 points, the weights are "estimates, not measured or official rates", and a larger future pool would break it.
- **Read the branches directly** from the magic-search-engine YAMLs (non-first `any:` branch = chase). This is exact, but it adds a second ingest source just for this flag. The family list gives the same answer with no new dependency.

Keep the override file able to **add** chase flags for Drops whose bonus is a Predetermined card (`contents.card`). MTGJSON cannot express a chase there. None was found in the ledgers for 2019–2022, but the ledgers turned several old fixed bonuses (Signets, D&D, Voss) into boosters only after chase reports appeared.

## Open questions surfaced

1. **Product-name normalisation.** The Tokyo Lands etched edition and Junji Ito / Yoji Shinkawa ("English") have product names that don't collapse to the Drop name by stripping "Foil"/"Etched". Edition → Drop grouping needs the subset name or a mapping, not string munging.
2. **Pool vs chase overlap with the Bonus Pool % metric.** Should Bonus Pool % owned count only regular outcomes (recommended, since Chase Cards have their own figure)? The ingest must split MTGJSON's flattened sheet using the family list before computing it.
3. **Re-sync drift.** Upstream ledgers keep adding and removing members (e.g. Tokyo MK2 removed, Dracula +11 lands). The "pool changed" diff from `research/catalog.md` should cover chase flags too.
