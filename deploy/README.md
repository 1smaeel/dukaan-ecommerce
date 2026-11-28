# Deploying Dukaan

| Part | Host | Source |
| --- | --- | --- |
| Backend (Spree API, Postgres, background jobs) | Render | `render.yaml` + `deploy/render/Dockerfile` — built from this repository's `spree/` gems |
| Admin dashboard | Vercel | `packages/dashboard-starter`, configured by `deploy/vercel/dashboard.json` |
| Storefront | Vercel | `storefront/` (clone of `spree/storefront`, branch `6-0-dev`) |

Vercel cannot run the backend: it needs a long-running Rails server, a Postgres database and background jobs.

## 1. Backend on Render

1. In Render, choose **New → Blueprint** and connect this GitHub repository (pick the branch that contains `render.yaml`).
2. Render creates the `dukaan-backend` web service and the `dukaan-db` database. The first deploy builds the image, creates the database, loads the schema and seeds a default store.
3. Check `https://dukaan-backend-fmkn.onrender.com/up` answers. If Render gave the service a different address, update the two rewrite destinations in `deploy/vercel/dashboard.json`.
4. Create the first admin account with the one-time link printed by `bin/rails spree:setup:token` (Render **Shell** tab), opened on the deployed dashboard.

Both the web service and the database use Render's free plans. The free web service sleeps after 15 minutes without traffic (the next visitor waits about a minute), and the free database expires after 30 days unless upgraded. To fit the 512 MB memory limit, the Render image leaves out add-ons this deployment does not use (the backend-hosted dashboard, EasyPost, Meilisearch, OpenTelemetry, extra translations, Sentry), and background jobs run inside the web process. Bulk imports or heavy image processing may still need a paid plan.

## 2. Admin dashboard on Vercel

Vercel forwards `/api` and `/rails` to the backend, so the dashboard and the API share one address. No allowed-origin or cookie configuration is needed.

```bash
npx vercel deploy --prod --local-config deploy/vercel/dashboard.json
```

Run it from the repository root. Set `ENABLE_EXPERIMENTAL_COREPACK=1` in the Vercel project so the build uses the pnpm version pinned in `package.json`.

## 3. Storefront on Vercel

Deploy the backend first: the storefront build reads store data from the API, so it fails while the backend is unreachable.

```bash
cd storefront
npx vercel deploy --prod --local-config ../deploy/vercel/storefront.json
```

Environment variables in the Vercel project:

- `SPREE_API_URL` — the backend address, e.g. `https://dukaan-backend-fmkn.onrender.com`
- `SPREE_PUBLISHABLE_KEY` — the store's publishable key (`pk_…`), shown in the dashboard under **Settings → API keys**
- `NEXT_PUBLIC_SITE_URL` — the storefront's own Vercel address

See the [storefront deployment guide](../docs/developer/storefront/nextjs/deployment.mdx) for optional variables (payments, emails, analytics).

## Running locally on Windows

The worktree workflow in `CLAUDE.md` assumes macOS and Homebrew. On Windows, run the backend in Docker instead:

```bash
cd server
docker compose -f docker-compose.dev.yml -f ../scripts/docker-compose.windows.yml up -d web
```

`scripts/docker-compose.windows.yml` mounts this repository at `/spree` so the backend loads the local gems. Clone `server/` with `git -c core.autocrlf=false clone …`, otherwise its scripts get Windows line endings and fail inside the container.
