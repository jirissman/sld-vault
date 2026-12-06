# Free-tier hosting and single-owner auth

Research ticket: [#4](https://github.com/jirissman/sld-vault/issues/4). Sources are the official pricing, limits and docs pages listed below, read on **2026-12-06**. Free tiers change often, so check them again before you commit to one.

**Workload:** single user. A Python API, a TypeScript frontend, one database and a daily price-refresh job. Public read-only views plus owner-only views. Budget $0–5/month. It's a portfolio piece, so a hiring manager's first visit should not hit a long cold start.

## TL;DR

- **Recommended (A, $0):** host the frontend and the FastAPI app on Vercel Hobby, use Neon Free Postgres, and run the daily job from GitHub Actions `schedule` (Vercel cron as a backup). For login, use GitHub OAuth in the API and allow only the owner's numeric GitHub user ID. Nothing here sleeps for long: Vercel functions are serverless and Neon resumes in a few hundred ms.
- **Alternative (B, ~$0 with a card on file):** run the API as a suspendable or always-on container on the Fly.io Free plan ($5/month usage), serve the frontend from Cloudflare Pages, keep the DB on Neon Free, and use a Fly scheduled Machine or GitHub Actions for the job. Auth is the same as A.
- **Avoid for this project:** Render Free. Its web service sleeps after 15 min and takes about 1 min to wake, and its free Postgres is deleted after 30 days. Railway Free has no custom domains or cron. The free Supabase DB pauses after 1 week of inactivity.

## API hosting (Python)

| Host | Free allowance | Sleep / cold start | Notes |
|---|---|---|---|
| **Vercel Hobby (Python functions)** | 1M invocations, 4 active-CPU hours and 360 GB-hrs of memory per month; functions run up to 300 s [V2] | Serverless. It scales per request, so there is no "spun down" page | Runs FastAPI/Flask (ASGI/WSGI) as-is. Python 3.12–3.14, 500 MB bundle limit [V3]. Can sit in the same project and domain as the frontend [V3]. 100 deployments/day [V1]. Going over a limit can pause the Hobby team for ~30 days [V2][V4]. |
| **Fly.io Free plan** | $5 of usage/month once a card is added. Without a card it's $1 once, valid for 7 days. Max 3 Machines [F1] | Optional auto-stop. A cold start takes ~2 s+, resuming from `suspend` takes a few hundred ms [F3] | Smallest always-on Machine costs $2.19/month (256 MB) [F2]. **Going over $5 moves the org to Pay As You Go and bills the whole month** [F1]. |
| **Google Cloud Run** | Request-based billing: 180k vCPU-s, 360k GiB-s and 2M requests free per month [G1] | Scales to zero, so the first request after idle is a cold start | Needs a billing account. The free tier is applied as a discount [G1]. |
| **Koyeb Free Instance** | 1 instance with 0.1 vCPU and 512 MB, Frankfurt or Washington only [K1] | Scales to zero after 1 h without traffic [K1] | Very little CPU. No volumes or workers [K1]. |
| **Railway Free** | $5 of usage/month, no card. 1 project, services up to 0.5 GB RAM [R1] | Sleeps after 5–10 min without outbound traffic [R1] | No custom domains or cron on Free. Hobby costs $5/month [R1][R2]. |
| **Render Free** | 750 instance-hours/month [RE1] | Spins down after 15 min, ~1 min to spin up [RE1] | Ephemeral filesystem. Free web services can't run one-off jobs [RE1]. |

## Frontend hosting (static TypeScript build)

| Host | Free allowance | Notes |
|---|---|---|
| **Cloudflare Pages** | Static asset requests are free and unlimited. 500 builds/month [C1][C2] | Functions count against the Workers free quota of 100k requests/day [C2]. |
| **Vercel Hobby** | 100 GB fast data transfer and 1M CDN requests/month [V2] | Same project as the Python API, so one domain and simple cookies [V3]. |
| **Netlify Free** | 300 credits/month. A production deploy costs 15 credits, bandwidth 20 credits/GB [N1] | Frequent deploys use up the credits quickly. |

## Managed database

| DB | Free allowance | Sleep / expiry | Notes |
|---|---|---|---|
| **Neon Free (Postgres)** | 1 GB/project, 100 CU-hours/project, 5 GB transfer [NE1] | Scales to zero after 5 min and resumes in a few hundred ms. You can't turn this off on Free [NE2] | No expiry. 6 h restore window [NE1]. |
| **Supabase Free (Postgres)** | 500 MB DB, 5 GB egress, 2 active projects [S1] | **Paused after 1 week of inactivity**, restored manually [S1][S2] | No downloadable backups on Free [S2]. Includes Auth. |
| **Turso Free (libSQL/SQLite)** | 5 GB, 100 DBs, 500M rows read and 10M rows written per month [T1] | Idle DBs only cost storage [T1] | The pricing page says Turso is joining Supabase [T1], so the product's future may change. |
| **Fly Managed Postgres (Developer)** | $4/month, up to 5 GB [F2] | Pauses after 15 min with no client connections [F2] | Takes $4 of Fly's $5 allowance [F1]. |
| **Render Free Postgres** | 1 GB [RE1] | **Expires after 30 days, deleted 14 days later** [RE1] | Not viable. |

## Daily scheduled job

| Option | Cost | Caveats |
|---|---|---|
| **GitHub Actions `schedule`** | Free on standard runners for public repos [GH2] | Runs can be delayed, or dropped under load, especially at the top of the hour. **In public repos, scheduled workflows are auto-disabled after 60 days without repo activity.** Minimum interval is 5 min [GH1]. |
| **Vercel cron (Hobby)** | Included. Billed as a normal function call [V5] | Once a day at most, with ±59 min precision. Being replaced by "Schedules" [V5]. Function time limit is 300 s [V2]. |
| **Fly scheduled Machine** (`fly machine run --schedule daily`) | Billed only while it runs [F2][F4] | The daily timing is fuzzy. Can fail if the host lacks capacity [F4]. |
| **Render cron job** | At least $1/month per cron service [RE2] | Paid only. |
| **Railway cron** | Needs Hobby, $5/month [R1] | Not on Free. |

Recommendation: run the job from GitHub Actions at an off-peak minute such as `17 6 * * *`. Make the job idempotent, so that if the Vercel daily cron is added as a backup and both fire, the second run does nothing. That protects against the 60-day auto-disable when the repo is quiet.

## Single-owner auth

| Approach | Cost | Effort | Fit |
|---|---|---|---|
| **GitHub OAuth app + allowlist** | Free | Low. Redirect, code exchange, `GET /user`, then check the numeric `id` against one configured value and set a signed HttpOnly session cookie [GH3] | **Best fit.** No user database, no sign-up flow, and it suits a developer showcase. Allow by numeric `id`, not login, because usernames can change. From 2027-01-05, new OAuth apps get only expiring tokens [GH3]. That doesn't matter here, because the token is used once to read the ID and then discarded. |
| **Passkeys (WebAuthn)** | Free | Medium–high. You build registration and assertion yourself (for example with `py_webauthn`) and need a recovery path [W1] | Phishing-resistant and impressive, but you have to bootstrap registration so that only the owner can enrol. A good later upgrade. |
| **Cloudflare Access (Zero Trust)** | Free for under 50 users [C3] | Low code: an edge policy on `/admin/*`, and the API verifies the Access JWT | Gating happens outside the app. Needs the domain on Cloudflare, and it shows less of your own work. |
| **Supabase Auth** | Free, 50k MAU [S1] | Low. Turn off "Allow new users to sign up" so only existing users can sign in [S3] | Only worth it if the DB is already Supabase. The free project pauses after 7 days idle [S1]. |
| **Clerk Hobby** | Free, 50k MRU per app [CL1] | Low (hosted UI) | Fixed 7-day session lifetime on Hobby [CL1]. Adds a vendor just to serve one user. |
| **Auth0 Free** | Free, 25k MAU [A1] | Low–medium | Overkill for one user. |

For every option, protect the owner-only API routes on the server side. Hiding them in the frontend is not enough. Public read-only endpoints stay unauthenticated.

## Recommended combinations

**A — "all-serverless, $0" (preferred)**
- Vercel Hobby project with the TS frontend and the FastAPI app via Services/Python runtime, on one domain [V3]
- Neon Free Postgres [NE1]
- GitHub Actions daily job, with the Vercel daily cron as an idempotent backup [GH1][V5]
- GitHub OAuth with a numeric-ID allowlist and a signed session cookie [GH3]
- Risks: Hobby team pause if limits are exceeded, and Hobby is for personal, non-commercial use, which fits a portfolio [V2][V4]. Use a serverless-friendly DB connection, either Neon's pooled connection string or short-lived connections.

**B — "always-on container, ~$0–5"**
- Fly.io Free plan with one 256 MB Machine (`--ha=false`), auto-stop set to `suspend` or always-on at $2.19/month [F1][F2][F3]
- Cloudflare Pages for the frontend [C1]
- Neon Free Postgres. Avoid Fly MPG: at $4 + $2.19 it goes over $5, and the whole month is then billed [F1][F2]
- Fly scheduled Machine or GitHub Actions for the job
- Same GitHub OAuth allowlist
- Risks: needs a card. Going over $5 moves the org to Pay As You Go for the whole month.

## Sources

- [V1] Vercel — Limits: https://vercel.com/docs/limits
- [V2] Vercel — Hobby plan: https://vercel.com/docs/plans/hobby
- [V3] Vercel — Using the Python Runtime: https://vercel.com/docs/functions/runtimes/python
- [V4] Vercel — Fair use guidelines: https://vercel.com/docs/limits/fair-use-guidelines
- [V5] Vercel — Cron jobs usage & pricing: https://vercel.com/docs/schedules/cron-jobs/usage-and-pricing
- [F1] Fly.io — Free plan: https://docs.fly.io/about/free-plan
- [F2] Fly.io — Resource pricing: https://docs.fly.io/about/pricing
- [F3] Fly.io — Autostop/autostart: https://docs.fly.io/launch/autostop-autostart
- [F4] Fly.io — `fly machine run` (schedule): https://docs.fly.io/machines/flyctl/fly-machine-run
- [G1] Google Cloud Run pricing: https://cloud.google.com/run/pricing
- [K1] Koyeb — Instances (Free Instance): https://www.koyeb.com/docs/reference/instances
- [R1] Railway — Free plan: https://docs.railway.com/pricing/free-plan
- [R2] Railway — Plans: https://docs.railway.com/pricing/plans
- [RE1] Render — Deploy for free: https://render.com/docs/free
- [RE2] Render — Cron jobs: https://render.com/docs/cronjobs
- [C1] Cloudflare Pages — Limits: https://developers.cloudflare.com/pages/platform/limits/
- [C2] Cloudflare Pages — Functions pricing: https://developers.cloudflare.com/pages/functions/pricing/
- [C3] Cloudflare — SASE/Zero Trust plans: https://www.cloudflare.com/plans/sase-zero-trust.md
- [N1] Netlify pricing: https://www.netlify.com/pricing/
- [NE1] Neon — Plans: https://neon.com/docs/introduction/plans
- [NE2] Neon — Scale to zero: https://neon.com/docs/introduction/scale-to-zero
- [S1] Supabase pricing: https://supabase.com/pricing
- [S2] Supabase — Production checklist: https://supabase.com/docs/guides/deployment/going-into-prod
- [S3] Supabase — Auth general configuration: https://supabase.com/docs/guides/auth/general-configuration
- [T1] Turso pricing: https://turso.tech/pricing
- [GH1] GitHub — Events that trigger workflows (`schedule`): https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule
- [GH2] GitHub — Actions billing: https://docs.github.com/en/billing/concepts/product-billing/github-actions
- [GH3] GitHub — Authorizing OAuth apps: https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/authorizing-oauth-apps
- [W1] W3C — Web Authentication Level 3: https://www.w3.org/TR/webauthn-3/
- [CL1] Clerk pricing: https://clerk.com/pricing
- [A1] Auth0 pricing: https://auth0.com/pricing
