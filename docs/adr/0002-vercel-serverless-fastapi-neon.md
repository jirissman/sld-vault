# One Vercel project runs the SPA and a serverless FastAPI on Neon Postgres

v1 runs at `vault.josephrissman.com` as a single Vercel Hobby project using Vercel Services. `web/` is a Vite + React SPA, and `api/` is a FastAPI app that serves `/api/*` as Python functions. The database is Neon Free Postgres. This keeps hosting at $0 with no sleeping server for a hiring manager to wait on. One origin also means the owner's session cookie stays a plain same-site cookie. The API is Python because this is a Python learning project, and FastAPI's OpenAPI schema is the contract: the frontend client is generated from it with orval, and the privacy schema test walks it. The owner logs in with GitHub OAuth (Authlib), and the server admits only the owner's numeric GitHub id, so no credentials are ever stored here.

## Considered Options

- **Fly.io container + Cloudflare Pages.** More deployment to learn, but it needs a card, bills the whole month once usage passes $5, and splits the frontend and API across two origins.
- **Netlify, where josephrissman.com already lives.** It has no Python runtime: Functions are TS/JS/Go and Netlify Server is Node-only. Saving one DNS record isn't worth splitting origins.
- **Next.js.** Adds a second server runtime competing with the Python API for the role of backend.
- **Async SQLAlchemy + asyncpg.** Buys nothing at single-user load and has prepared-statement pitfalls behind Neon's PgBouncer pooler.
- **openapi-typescript + openapi-fetch.** The maintainer put it in maintenance mode in September 2026, with no further updates.
- **Cloudflare Access, Clerk, or a static owner secret for login.** None is lighter than OAuth here. The API would still verify a token, because the `*.vercel.app` URL bypasses Cloudflare, or the owner would have to guard a secret with no 2FA.

## Consequences

- Vercel Services is in Beta. If it misbehaves, fall back to the legacy `/api` Python-functions directory in the same project.
- Every request may hit a fresh function instance. Use Neon's pooled connection string with sync SQLAlchemy + psycopg 3, `NullPool`, and prepared statements off.
- Scheduled work runs from GitHub Actions, not a server process. Add an idempotent Vercel cron as a backup, because GitHub disables schedules in public repos after 60 quiet days.
- The OAuth callback is fixed to the production domain, so previews log in through an owner bypass instead. It applies only when `VERCEL_ENV=preview`, a Preview-scoped `PREVIEW_OWNER_BYPASS=1` is set, and the database carries the `synthetic` marker row. The API refuses to start with the flag set in production.
