# SLD Vault

A personal tracker for a Magic: The Gathering Secret Lair collection: what is owned, what is missing, what it cost, and what it is worth.

## Catalog

**Drop**:
A named Secret Lair release with a fixed set of **Cards**, e.g. "Bitterblossom Dreams", regardless of which **Editions** it was sold in. A **Drop** is what can be **Complete**.
_Avoid_: Set, product, release

**Edition**:
One product a **Drop** was sold as, usually a foil and a non-foil edition, e.g. "Bitterblossom Dreams – Foil Edition". An **Edition**'s contents are **Cards** in specific finishes, and these can mix: a foil **Edition** may ship a non-foil **Bonus Card**. Sealed product and **Purchases** refer to **Editions**, never to **Drops**.
_Avoid_: Version, variant, SKU

**Superdrop**:
A group of **Drops** released together under one sales event. A **Drop** belongs to at most one **Superdrop**, whatever **Editions** it was sold in.
_Avoid_: Bundle (that is a **Purchase** concept)

**Card**:
A specific printing that belongs to a **Drop**'s contents, identified independently of who owns it. Its finishes (non-foil, foil, etched) are options of the same **Card**, not separate **Cards**.
_Avoid_: Item, printing

**Foil Treatment**:
The look of a **Card**'s foil finish, e.g. traditional, rainbow, galaxy or confetti foil. It is fixed by the **Card** and finish, never chosen per **Single**, and it doesn't affect whether a **Drop** is **Complete**.
_Avoid_: Foil type, finish (a finish is only non-foil, foil or etched)

**Ultimate Edition**:
A boxed Secret Lair product with its own contents, included in **Collection Scope** even though its cards don't carry the SLD set code. Each is treated as a **Drop** sold in a single **Edition**.
_Avoid_: UE box

**Bonus Card**:
A **Card** shipped with an **Edition** in addition to its listed contents. Either **Predetermined** (always the same card, and part of the **Drop**) or **Random** (drawn from a **Bonus Pool**).
_Avoid_: Promo, extra

**Bonus Pool**:
The documented set of **Random Bonus Cards** from which a **Drop**'s **Editions** always ship exactly one, each card with its own odds. Owning the whole pool is a goal separate from the **Drop** being **Complete**. A **Card** can sit in more than one **Drop**'s pool.
_Avoid_: Bonus set

**Chase Card**:
A **Card** that rarely replaces a **Drop**'s usual **Bonus Card**, e.g. the Blueprint cards. Any **Drop** may have **Chase Cards**, and they never count toward it being **Complete**. Owning them is a goal separate from both **Complete** and the **Bonus Pool**.
_Avoid_: Rare bonus, replacement

## Collection

**Single**:
One physical, opened card the collector owns: a **Card** in one finish. Always the collector's own card, never a store listing, and never a card still inside sealed product.
_Avoid_: Copy, item, holding

**Box**:
One unopened **Edition** the collector holds. Its contents are not owned: they don't count toward **Complete** or the **Showcase**, and they stay in **Cost to Complete**. A **Box** has its own **Cost Basis** and **Market Value**. Opening it turns it into **Singles**.
_Avoid_: Sealed, sealed product, pack

**Collection Scope**:
The **Cards** the collector aims to own in the binder: every **Card** of a **Drop** first released in 2019–2022, plus the **Ultimate Editions**, plus SLD tokens and promos from those years that belong to no **Drop**. Scope is decided per **Drop**, so a **Drop**'s **Cards** are in or out together, and a **Card** is in if any of its **Drops** is. It limits only what can be **Complete**, the **Showcase**, and **Cost to Complete**. **Singles** and **Boxes** of any Secret Lair **Drop**, of any year, are still tracked for **Market Value** and **Cost Basis**.
_Avoid_: Wishlist, targets

**Complete**:
A **Drop** is complete when the collector owns a **Single** of every one of its **Cards**, including its **Predetermined Bonus Card**, in any finish. Cards inside a **Box** don't count.
_Avoid_: Finished, full set

**Cost to Complete**:
The market price of the missing **Cards** in a scope, priced in non-foil wherever the **Card** comes in non-foil, otherwise in its cheapest finish. For the collection, every **Card** missing from **Collection Scope**, **Random Bonus Cards** and **Chase Cards** included. For a **Drop**, only the missing **Cards** that stop it being **Complete**, so **Random Bonus Cards** and **Chase Cards** are left out.
_Avoid_: Remaining cost

**Showcase**:
The public, read-only view of the collection: which **Cards** are owned and in which finishes, and how close each **Drop** is to **Complete**. It never shows how many **Singles** are owned, or any money.
_Avoid_: Public profile, demo

## Money

**Purchase**:
One acquisition event (an order, a cash buy, or a trade) that produced one or more **Singles** or **Boxes**.
_Avoid_: Order, transaction

**Cost Basis**:
The portion of a **Purchase**'s price attributed to one **Single** or **Box**.
_Avoid_: Price paid, cost

**Estimated Cost Basis**:
A **Cost Basis** taken from the collector's estimate, or from **Market Value** at acquisition, because the true price is unknown (cash buys, trades).
_Avoid_: Guess, unknown cost

**Market Value**:
The most recently observed market price of a **Single** (its **Card** in that finish, never another finish) or a **Box** (its **Edition**), from a public price source, with the date it was observed. It is based on recent sales where one exists, otherwise on current listings, and is labelled as a listing price when it is. It stays valid when the source goes quiet, but is stale once more than 30 days old. A **Card** or **Edition** that has never been priced has no **Market Value**.
_Avoid_: Value, worth, price
