# Deploying WealthLens (free tiers)

| Piece | Service | Config in repo |
|---|---|---|
| Database | **Neon** Postgres (free, no expiry) — Supabase also works | none; paste the connection string into Render |
| Backend | **Render** free web service (Docker, Singapore) | [`render.yaml`](../render.yaml), [`Dockerfile`](../Dockerfile) |
| Frontend | **Vercel** (Next.js) | root directory `frontend`, env `NEXT_PUBLIC_API_URL` |
| Keep-warm | GitHub Actions ping every 10 min | [`.github/workflows/keepalive.yml`](../.github/workflows/keepalive.yml) |
| Optional | Upstash Redis (`REDIS_URL`), Sentry (`SENTRY_DSN`), `ANTHROPIC_API_KEY` | add under Render → Environment |

All three accounts can be created with **Sign in with GitHub**.

## First-time setup

### 1. Database (Neon)
1. https://neon.tech → **Sign up** → *Continue with GitHub*.
2. Create project: name `wealthlens`, Postgres 17, region **AWS Asia Pacific (Singapore)** → **Create**.
3. On the dashboard click **Connect**, keep *Connection pooling* on, and **copy** the string
   (`postgresql://…neon.tech/neondb?sslmode=require…`). You paste it in step 2; don't commit it anywhere.

You do not need to seed it: on first start the API sees an empty database and loads 20 years of
history itself (2–4 minutes). If Yahoo blocks the host, affected assets get labelled sample data.

### 2. Backend (Render)
1. https://dashboard.render.com → *GitHub* sign-in → allow access to the `wealthlens` repo.
2. **New** → **Blueprint** → pick `Aliakhan786/wealthlens` → Render reads `render.yaml`.
3. It asks for `DATABASE_URL`: paste the Neon string → **Deploy Blueprint**.
4. Wait for *Live*, then open `https://wealthlens-api.onrender.com/health` (Render shows the exact URL
   at the top of the service). `"db": true` means it is connected; `data_age_minutes` appears once the
   first load finishes.

### 3. Frontend (Vercel)
1. https://vercel.com/new → *Continue with GitHub* → **Import** `wealthlens`.
2. **Root Directory** → *Edit* → `frontend`. Framework preset: Next.js (auto).
3. **Environment Variables**: `NEXT_PUBLIC_API_URL` = the Render URL from step 2 (no trailing slash).
4. **Deploy**. Keep the project name `wealthlens` so the URL matches the API's CORS rule
   (`wealthlens*.vercel.app`). If you use a custom domain, add it to `CORS_ORIGINS` on Render.

## Redeploying
- **Normal case:** `git push` to `main`. Render rebuilds the API and Vercel rebuilds the site automatically.
- **Changed `NEXT_PUBLIC_API_URL`:** it is baked in at build time, so Vercel → project → *Deployments* →
  ⋯ on the latest → **Redeploy**.
- **Changed a Render env var:** Render redeploys on save; otherwise *Manual Deploy* → *Deploy latest commit*.
- **Reload all data from scratch:** connect to Neon (SQL Editor) and run `TRUNCATE prices_daily;`, then
  *Manual Deploy* on Render. The empty table triggers the full load again.

## Free-tier behaviour
- Render free services sleep after 15 min idle; the first request then takes ~1 min. The keep-warm
  workflow pings `/health` every 10 min (750 free instance-hours/month covers one service running 24/7).
  GitHub pauses scheduled workflows after 60 days without commits: re-enable it under *Actions*.
- Because the service may sleep through the 18:30 / 23:30 IST jobs, the API runs a catch-up refresh on
  start-up whenever the data is more than 20 hours old.
- Neon free suspends compute when idle and wakes on the next query (a second or two).

## Load testing the deployed API
```bash
python -m tests.load.bench --host https://wealthlens-api.onrender.com --users 200 --seconds 60
```
Temporarily set `RATE_LIMIT=100000/minute` on Render for the test and remove it afterwards. Free
instances are 0.1 CPU, so report the numbers with that context.

## CI/CD
`.github/workflows/ci.yml` runs on every push: ruff → pytest → offline AI eval → eslint, tsc, next build → Docker builds.
