# Actions deploys production; Vercel builds previews on a synthetic database, with an owner bypass

Production and previews ship differently. Vercel's Git auto-deploy is off for `main`. Instead, a GitHub Actions workflow does everything in a fixed order: it re-runs CI, snapshots Neon and rehearses any pending migrations on a throwaway branch, runs `alembic upgrade head` on production, deploys with `vercel deploy --prod`, smoke-tests the live domain, and rolls back automatically if that fails. Every other branch is built by Vercel's Git integration. Previews run against a separate Neon project holding only synthetic data, which each preview build drops and reseeds. Previews can log in through an owner bypass, because most of the UI sits behind login and previews were otherwise only useful for the Showcase. This keeps the production-capable `VERCEL_TOKEN` and migration credentials out of any workflow a PR branch can trigger. It also guarantees migrations land before the code that needs them.

## Considered Options

- **Vercel's Git integration for production too, with migrations in the build command.** Holding the release until CI passes would rely on Deployment Checks, which aren't confirmed on Hobby, and the migration would run inside Vercel's build.
- **Git integration deploys while a separate Actions job migrates.** The two race each other.
- **A new Neon branch per deploy (blue/green database).** Neon can't delete a branch that has children, so production would become an ever-growing chain that hits Free's 10-branch cap. Every consumer would also need to look up the current host. A rollback would quietly discard writes made since the switch.
- **Previews on Neon branches of production, or the Neon–Vercel integration.** Branches are copy-on-write clones of production, so previews would hold real data (ADR 0001).
- **Previews that can't log in** (ADR 0002's original consequence). Dropped: previews could only show the Showcase.

## Consequences

- Migrations are expand/contract and forward-only. Every migration must keep working with the code already in production, because a migration can't be undone by rolling back a Vercel deployment, and the automatic rollback relies on this.
- After a rollback, Vercel pauses production aliasing. `/api/health` reports the deployed commit SHA, so the deploy job can see the domain still serving an older SHA and run `vercel promote`.
- The preview owner bypass needs three things at once: `VERCEL_ENV=preview`, a Preview-scoped `PREVIEW_OWNER_BYPASS=1`, and the `synthetic` marker row in the database. The API refuses to start if the flag is set in production, and a test covers that. Vercel Authentication keeps preview URLs private to the owner's Vercel account.
- The preview database is shared, so the latest preview build wins and earlier previews may break.
