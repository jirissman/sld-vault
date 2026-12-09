# The Showcase exposes owned flags and finishes, nothing else

The collection is public so it can be shown off, but the public **Showcase** only exposes, for each **Card**, whether it is owned and in which finishes, plus progress derived from that (per-**Drop** owned/total, **Complete**, **Bonus Pool** % owned). Everything else sits behind the owner's login: **Single** counts, **Market Value**, **Cost to Complete**, **Purchases**, **Cost Basis**, historical value, and every edit. Counts and prices are hidden even though per-Card prices are public, because counts multiplied by prices give away what the collection is worth. Once something has been public it can't be taken back, so the boundary starts narrow.

## Considered Options

- **Public ownership, with only money totals hidden.** Dropped: anyone could rebuild the totals from public ownership plus public prices.
- **Fully private app, plus a public sandbox on sample data (edits in session storage only).** Dropped: the owner wants to show off the real collection, and a second app mode costs too much for v1.

## Consequences

- Routes are default-deny. Public responses use dedicated models holding only Card identity, the owned flag and finishes, and a schema test guards them.
- Real data lives only in the hosted database. The repo, CI, previews and screenshots of private views use synthetic **Singles** and **Purchases**. Previews never run on Neon branches of production, including through the Neon–Vercel integration, because branches copy real data.
- Backups are encrypted dumps kept in a private repo, never plaintext artifacts in this public one.
