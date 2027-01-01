# Plan: deploying TripTale with Cloudflare (free tier)

Status: plan only. Nothing has been created in the Cloudflare account yet.
Facts below were checked against Cloudflare's docs on 2027-01-01.

## 1. Which repo to deploy from

**Use your fork, `sanjaysargam/TripTale`.**

- The code is the same. The fork's `master` and the original's `master` point at the same commit (9fda424, the merge of PR #5).
- Cloudflare's Git integration needs admin rights on the repo so it can install its GitHub app. You have admin on the fork, not on the original.
- You can keep building on `claude/*` branches and merge into the fork's `master`. Each push to `master` deploys, and each other branch gets a preview URL.
- Keep the fork in sync with the original (GitHub's "Sync fork" button). Deploy from the original only if its owner connects it to their own Cloudflare account.

## 2. Is it possible on the free tier?

**Only in part.** The frontend can be fully on Cloudflare for free. The backend cannot run on Cloudflare's free plan.

| TripTale part | What it needs | Cloudflare free tier | Verdict |
|---|---|---|---|
| React client (`client/dist`) | Static hosting with SPA routing | Workers static assets or Pages: static requests are free and unlimited. Limits: 20,000 files and 25 MiB per file. Pages also allows 500 builds a month. | Fits |
| Express API | Node server, multer disk uploads, sharp | Workers Free: 10 ms CPU per request, 128 MB memory, 100,000 requests a day, no native binaries, no local disk | Does not fit |
| Media processing | ffmpeg and ffprobe run as processes, video transcoding | Workers can't start processes. Cloudflare Containers could, but Containers are **Workers Paid only** ($5/month). | Does not fit |
| BullMQ workers and crons | Long-running Redis consumers | Queues are free (10,000 operations a day, 24 h retention). Cron Triggers are free (5 per account). Each run still gets only 10 ms of CPU. | Would need a rewrite, and still too little CPU |
| Postgres with pgvector | SQL plus vector search | Cloudflare doesn't host Postgres. Hyperdrive, which connects Workers to an outside Postgres, is free for 100,000 queries a day. D1 is SQLite and has no pgvector. | Needs an outside database |
| Media storage | S3-compatible object store | R2 free: 10 GB-month, 1M writes and 10M reads a month, **free egress**. The app's existing `STORAGE_DRIVER=s3` works with R2. | Fits, but see the note below |

**Note on R2:** you have to *activate* R2 before you can create a bucket. That needs a billing profile with a payment method on file, even if you stay inside the free 10 GB. Your account currently refuses R2 calls (403), so R2 isn't activated yet. If you don't want to add a card, skip R2 and keep media on the backend's disk (`STORAGE_DRIVER=local`).

**What Cloudflare has no free way to run:** the API, ffmpeg and sharp processing, and the BullMQ workers. Moving everything onto Cloudflare would need either:
- the $5/month Workers Paid plan with Containers, or
- a large rewrite: Vectorize instead of pgvector, Queues instead of BullMQ, and no server-side video processing.

## 3. Recommended design: a hybrid

```
Browser ──► Cloudflare Worker  (free)
            ├─ /*      → client/dist from static assets (free, unlimited)
            └─ /api/*  → proxies to the backend   (counts toward 100k requests/day)
                              │
                              ▼
            Backend host (outside Cloudflare, one small VM or container)
            ├─ TripTale API + inline workers (WORKER_MODE=inline), with ffmpeg and sharp
            ├─ Postgres 17 + pgvector
            └─ Redis 7
                              │
                              ▼
            Media: R2 (STORAGE_DRIVER=s3) or the VM's disk (STORAGE_DRIVER=local)
```

Why a proxy Worker and not just Pages calling the API directly:
- The client calls relative `/api/...` URLs.
- The session cookie is `SameSite=Lax`, so the browser won't send it to a backend on a different site.
- Serving the client and `/api` from one origin keeps cookies and OAuth working without any code changes.
- The proxy only waits on the network, so it stays well inside the 10 ms CPU limit. Only `/api/*` runs the Worker (`run_worker_first: ["/api/*"]`), so page loads and assets stay free.

**Upload limit:** on the free plan, a Worker accepts request bodies of at most 100 MB. The app's default `MAX_UPLOAD_FILE_MB=500` is bigger than that. Either:
- set `MAX_UPLOAD_FILE_MB=95`, or
- give the backend its own hostname, for example `api.yourdomain.com` through a Cloudflare Tunnel, and upload straight to it. This needs your own domain.

### Backend host options (outside Cloudflare; check each one's current free limits before signing up)

1. **Recommended: one always-free VM**, for example Oracle Cloud Always Free ARM.
   - Run the repo's `docker-compose.yml` services plus the API on it.
   - Expose it with a free Cloudflare Tunnel, so you don't open any ports.
   - Everything the app needs (ffmpeg, pgvector, Redis, local disk) works as it does in development.
   - Oracle also asks for a card to verify your identity.
2. **Managed free services:** Render or Koyeb free for the API, Neon or Supabase free for Postgres with pgvector, and Upstash free for Redis.
   - No card needed on most of them.
   - But free web services sleep when idle and have about 512 MB of RAM, which is tight for ffmpeg and sharp.
   - Their disks are wiped on restart, so R2 becomes a must.
   - BullMQ polls Redis constantly and can use up Upstash's free command quota.
   - Fine for a demo, fragile for real use.

## 4. Steps (after you approve)

**Phase A: prepare the repo** (on a `claude/*` branch, no Cloudflare changes)
1. Add a `wrangler.jsonc`:
   - `assets.directory = ./client/dist`
   - `not_found_handling = "single-page-application"`
   - `run_worker_first = ["/api/*"]`
   - a small `worker.ts` that forwards `/api/*` to the `BACKEND_ORIGIN` environment variable
2. Add security headers in the Worker (CSP, HSTS, frame-ancestors), since the API sets only `nosniff` and Referrer-Policy.
3. Add a `Dockerfile` for the server and a `docker-compose.prod.yml`: api, postgres with pgvector, redis, and optionally cloudflared.
4. Document the production environment variables (section 5).

**Phase B: backend host** (done by you: sign-ups need your identity)
1. Create the VM or the managed services.
2. Deploy with `docker compose -f docker-compose.prod.yml up -d` and run the database migrations.
3. Set up the Cloudflare Tunnel, or a public hostname, for the backend.

**Phase C: Cloudflare** (I can do this through the plugin once you say go)
1. Claim the free `*.workers.dev` subdomain. The account doesn't have one yet.
2. Connect the fork via Workers Builds:
   - Build command: `npm ci && npm run build -w client`, or run it in `client/`.
   - Deploy command: `npx wrangler deploy`
   - Production branch: `master`
3. Set `BACKEND_ORIGIN` as a Worker variable.
4. Optional: activate R2 (needs a payment method), create a bucket and an S3 API token, and set `STORAGE_DRIVER=s3` on the backend.
5. Optional: add a custom domain, which gives cleaner URLs and lets uploads skip the 100 MB limit.

**Phase D: go live**
1. In Google Cloud Console, add the new URL as an authorized redirect URI and JavaScript origin.
2. Run a smoke test: sign in, import, processing, strategist, ideas and the admin pages.

## 5. Production environment variables (backend)

- **Required:**
  - `NODE_ENV=production`
  - `DEV_AUTH=false`
  - `SESSION_SECRET`
  - `TOKEN_ENCRYPTION_KEY` (the server won't start without these)
  - `DATABASE_URL`
  - `REDIS_URL`
  - `PUBLIC_API_URL` and `CLIENT_URL`, both set to the public Worker URL
  - `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET`
  - `GEMINI_API_KEY`
  - `ADMIN_EMAILS`
- **Limits:**
  - `AI_DAILY_TOKEN_BUDGET` (keep it low at first)
  - `MAX_UPLOAD_FILE_MB=95` if uploads go through the Worker
  - `PROCESS_CONCURRENCY=1` on a small VM
- **Storage with R2:**
  - `STORAGE_DRIVER=s3`
  - `S3_BUCKET`
  - `S3_REGION=auto`
  - `S3_ENDPOINT=https://<account-id>.r2.cloudflarestorage.com`
  - the S3 access key and secret
- **Scout:** keep `SCOUT_ENABLED=false` until an Apify token is deliberately added.

Secrets live only on the backend host and in Worker secrets, never in the repo.

## 6. Cost and free-limit summary

| Item | Cost |
|---|---|
| Cloudflare Worker and static assets | $0. Only API calls count toward 100,000 requests a day. |
| R2 | $0 up to 10 GB, but activating it needs a card on file |
| Cloudflare Tunnel | $0 |
| Backend VM or managed free tiers | $0, subject to that provider's limits |
| Gemini API | Pay per use or the free quota, controlled by `AI_DAILY_TOKEN_BUDGET` |
| Optional domain | About $10 a year |
| Cloudflare-only option (Containers) | At least $5 a month for Workers Paid |
