# Vercel's build migrates production and reseeds previews, which get an owner bypass

Vercel's Git integration deploys every branch, `main` included. There is no GitHub Actions deploy workflow. A single build script branches on `VERCEL_ENV`. In production it runs `alembic upgrade head` before the new deployment serves traffic. In previews it resets a separate Neon project that holds only synthetic data: drop the schema, migrate, ingest the public catalog, seed. The `ci-ok` ruleset already guarantees that `main` only receives code that passed CI. Postgres runs DDL inside transactions, so a failed migration rolls back and fails the build, leaving the old deployment live. Previews can log in through an owner bypass, because most of the UI sits behind login and previews were otherwise only useful for the Showcase. This is a hobby project, so the simplest workflow wins.

## Considered Options

- **A GitHub Actions deploy pipeline**: re-run CI, take a Neon snapshot, rehearse the migration on a throwaway branch, migrate, `vercel deploy --prod`, smoke test, auto-rollback. It kept the DDL-capable migrator credentials out of the internet-facing runtime. Dropped as too much machinery for one user: the nightly encrypted backup makes even the worst case (a deleted database) recoverable.
- **A new Neon branch per deploy (blue/green database).** Neon can't delete a branch that has children, so production would become an ever-growing chain that hits Free's 10-branch cap. Every consumer would also need to look up the current host. A rollback would quietly discard writes made since the switch.
- **Previews on Neon branches of production, or the Neon–Vercel integration.** Branches are copy-on-write clones of production, so previews would hold real data (ADR 0001).
- **Previews that can't log in** (ADR 0002's original consequence). Dropped: previews could only show the Showcase.

## Consequences

- The migrator connection string lives in Vercel's Production env vars, so the running API can read it too. A compromised dependency could alter or drop tables, not just read or change data. Recovery is Neon's 6-hour restore window or the nightly encrypted backup.
- Rolling back a deployment with Instant Rollback, which is manual and has no auto-rollback, never reverts the database. Migrations are therefore expand/contract and forward-only, so the previous deployment still works with the new schema.
- The preview owner bypass needs three things at once: `VERCEL_ENV=preview`, a Preview-scoped `PREVIEW_OWNER_BYPASS=1`, and the `synthetic` marker row in the database. The API refuses to start if the flag is set in production, and a test covers that. Vercel Authentication keeps preview URLs private to the owner's Vercel account.
- The preview database is shared, so the latest preview build wins and earlier previews may break.
