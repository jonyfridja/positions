# Self-hosting on a Raspberry Pi (CI/CD + optional Cloudflare Tunnel)

This guide takes the app from "in a public GitHub repo" to "running on a Raspberry Pi 5 in
your house, auto-deployed on every `git push`." It works in two phases:

1. **Now (no domain):** the app runs on the Pi, reachable on your LAN at `http://<pi-ip>:3000/positions`.
2. **Later (with a domain):** a single, shared Cloudflare Tunnel + Traefik reverse proxy (owned by
   the separate `proxy` repo, not this one) publish it at `https://your-domain/positions` — no
   port forwarding, no public IP, works behind CGNAT.

All secrets — database URL, password, auth secret, and (later) the domain and tunnel token — live
in **GitHub Actions secrets**, never in this public repo. A **self-hosted runner on the Pi** does
the deploys. It complements [deployment.md](deployment.md) (the Compose stack / Docker stages).

> **Production has no bundled database.** Locally, `docker-compose.override.yml` spins up a
> disposable `postgres:16-alpine` container automatically. That file is dev-only; the Pi deploy
> instead runs `docker compose -f docker-compose.yml -f docker-compose.prod.yml ...`. The prod
> overlay joins `app`/`migrate` to an **external Docker network named `shared-db-net`** — expected
> to already exist on the Pi, with your production Postgres container attached to it (e.g. its own
> separate Compose stack, or one started with `docker network create shared-db-net` +
> `docker run --network shared-db-net ...`). `DATABASE_URL` then addresses that Postgres container
> by its name on `shared-db-net` (e.g. `postgresql://user:pass@postgres:5432/dbname?schema=public`
> if that stack's service/container is named `postgres`). See Part 2.

## How the deploy works

```
 git push main ─► GitHub ─► (self-hosted runner ON the Pi polls outbound)
                              │
                              ├─ injects secrets from GitHub Actions secrets
                              └─ docker compose -f docker-compose.yml -f docker-compose.prod.yml \
                                   up -d --build   (rebuild + restart, joins shared-db-net)
```

The runner polls GitHub from inside your network, so **no inbound ports** are ever opened.
`.github/workflows/deploy.yml` passes the secrets as environment variables to `docker compose`;
nothing sensitive is written to disk, and GitHub masks the values in logs. The workflow pins
`-f docker-compose.yml -f docker-compose.prod.yml` so the local-dev override file (bundled
Postgres) never applies here, `app`/`migrate` join `shared-db-net`, and the whole thing fails fast
if `DATABASE_URL` isn't set or `shared-db-net` doesn't exist yet.

> ⚠️ **Public repo + self-hosted runner.** The workflow triggers **only** on push to `main`
> (which only you can do) and manual dispatch — never on `pull_request` — so a stranger's fork
> PR can't execute code on your Pi or read your secrets. As belt-and-suspenders, set
> **repo → Settings → Actions → General → Fork pull request workflows → "Require approval for
> all external contributors."** Don't add `pull_request` triggers to this workflow.

## Architecture notes (already handled in code)

- **ARM64 just works.** `node:22-slim` (and, for local dev, `postgres:16-alpine`) are multi-arch;
  Prisma's `binaryTargets = ["native"]` means building *on the Pi* yields the correct ARM query
  engine, regardless of what's on the other end of `DATABASE_URL`.
- **Server Action origin check.** Behind a tunnel the public host differs from the internal host
  (`app:3000`); Next.js 15 would reject every Server Action POST unless the public origin is
  whitelisted. `next.config.ts` reads `ALLOWED_ORIGINS`, which is **baked in at build time** and
  passed as a Docker build arg (`docker-compose.yml`) from the `ALLOWED_ORIGINS` secret. Empty
  until you have a domain; localhost/LAN access doesn't need it.
- **Routing is Traefik-label-driven.** `app` joins the external `edge` network and carries Traefik
  Docker labels (`docker-compose.prod.yml`) so the shared Traefik instance (owned by the `proxy`
  repo) discovers and routes it — deliberately with **no StripPrefix middleware**, since
  `next.config.ts`'s `basePath: "/positions"` already makes the app prefix-aware. See
  [Reverse proxy: the shared proxy repo](#reverse-proxy-the-shared-proxy-repo).
- **`shared-db-net` is external and must pre-exist.** `docker-compose.prod.yml` declares it
  `external: true` — Compose refuses to start if it's missing, it never creates it for you. Set
  it up once (Part 1) and attach your production Postgres container to it.

---

## Part 1 — Prepare the Pi

1. **64-bit Raspberry Pi OS** (Lite is enough). Verify: `uname -m` → `aarch64`.
2. **Docker + Compose, set to start on boot:**
   ```bash
   curl -fsSL https://get.docker.com | sh
   sudo usermod -aG docker "$USER"     # log out/in so docker works without sudo
   sudo systemctl enable docker        # autostart on boot → survives power cuts
   docker compose version
   ```
3. **Create the shared database network and run production Postgres on it:**
   ```bash
   docker network create shared-db-net
   docker run -d --name postgres --restart unless-stopped \
     --network shared-db-net \
     -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD='<a strong password>' \
     -e POSTGRES_DB=position_tracker \
     -v pg_data:/var/lib/postgresql/data \
     postgres:16-alpine
   ```
   Use whatever container name you like — it's what `DATABASE_URL` will reference as the
   hostname (`postgres` in the example above). If you already run Postgres elsewhere on the Pi
   (its own Compose stack, etc.), just attach *that* container to `shared-db-net` instead:
   `docker network connect shared-db-net <existing-postgres-container>`.

> Pi 5 (4–8 GB) builds Next.js comfortably. If a build is ever OOM-killed, add swap:
> `sudo dphys-swapfile swapoff && sudo sed -i 's/^CONF_SWAPSIZE=.*/CONF_SWAPSIZE=2048/' /etc/dphys-swapfile && sudo dphys-swapfile setup && sudo dphys-swapfile swapon`.

## Part 2 — Set the GitHub Actions secrets

From your laptop (or anywhere with `gh`), in the repo:

```bash
gh secret set DATABASE_URL --body "postgresql://postgres:<password>@postgres:5432/position_tracker?schema=public"
gh secret set APP_PASSWORD --body "<a strong password>"
gh secret set AUTH_SECRET  --body "$(openssl rand -hex 32)"
# ALLOWED_ORIGINS and TUNNEL_TOKEN are added later, in Part 5 (domain phase).
```

The hostname in `DATABASE_URL` must be the **container/service name of your production Postgres
on `shared-db-net`** (from Part 1's setup) — not `localhost`, not an IP. Compose resolves it via
that shared network. The deploy workflow has no fallback and will fail before starting anything
if this secret is missing, and it will fail at `docker compose ... up` if `shared-db-net` itself
doesn't exist yet.

Or via the web UI: **repo → Settings → Secrets and variables → Actions → New repository secret.**
These are write-only — GitHub never shows them again, and they're injected only during a
workflow run on your runner.

## Part 3 — Install the self-hosted runner on the Pi

1. **repo → Settings → Actions → Runners → New self-hosted runner → Linux / ARM64.** Follow the
   shown download + `./config.sh --url ... --token ...` steps **on the Pi**. Accept the default
   labels (they include `self-hosted`, `linux`, `ARM64` — which the workflow targets).
2. **Install it as a service** so it runs headless and survives reboots:
   ```bash
   cd ~/actions-runner
   sudo ./svc.sh install
   sudo ./svc.sh start
   ```

The runner now polls GitHub. No Docker or repo clone needed by hand — the workflow checks the
code out into the runner's workspace and builds there.

## Part 4 — First deploy (LAN, no domain yet)

Trigger a deploy. Either push any commit to `main`, or run it manually:

```bash
gh workflow run deploy.yml      # or: push to main
gh run watch                    # follow the run
```

The runner builds the ARM images, runs `migrate` (schema sync), and starts `app`. Because no
`TUNNEL_TOKEN` secret is set yet, it deploys **LAN-only**. Find the Pi's IP (`hostname -I`) and
open from any device on your network:

```
http://<pi-ip>:3000
```

You should hit the login page and sign in with `APP_PASSWORD`. Server Actions work fine here:
direct access means the request Origin matches the host, so no `ALLOWED_ORIGINS` is needed.

---

## Reverse proxy: the shared proxy repo

Public HTTPS access on the Pi runs through **one** shared Cloudflare Tunnel and **one** shared
Traefik instance, both owned by a separate, dedicated infra repo — `proxy`
(`/Users/jonyfridja/personal/code/proxy` locally) — not this repo. Every app on the Pi (this one
included) onboards to that single proxy instead of running its own tunnel: join the external
`edge` Docker network and add Traefik Docker labels to the web-facing service. Traefik discovers
backends purely from those labels, so onboarding never requires editing the `proxy` repo itself.

This app's concrete wiring (`docker-compose.prod.yml`):

- Network: `edge` (external, created once by `proxy`'s own setup — `docker network create edge`)
- Router: `positions`, rule `PathPrefix(\`/positions\`)`
- Entrypoint: `web`
- Backend port: `3000`
- **No StripPrefix middleware** — `next.config.ts`'s `basePath: "/positions"` means the app
  expects and re-adds this prefix itself; stripping it at the proxy would break routing.

See the `proxy` repo's own README for the full onboarding contract and Traefik/tunnel setup — it's
the source of truth for anything beyond this app's own labels.

---

## Part 5 — Add a domain later

Once the `proxy` repo's Traefik + Cloudflare Tunnel are set up on the Pi (see the section above),
pointing this app at a real domain needs no per-app tunnel or hostname configuration — Traefik
routes to it automatically via the labels already in `docker-compose.prod.yml`.

1. **Confirm `edge` exists** on the Pi (`docker network inspect edge`) and that `proxy`'s Traefik
   container is attached to it.
2. **Set `ALLOWED_ORIGINS`** to the shared hostname (unchanged requirement — Next.js still needs
   to know the public origin for Server Actions):
   ```bash
   gh secret set ALLOWED_ORIGINS --body "your-domain"
   ```
3. **Redeploy:** `gh workflow run deploy.yml`. Traefik picks up the already-labeled `app`
   container automatically — no Traefik restart needed.

Open `https://your-domain/positions` from anywhere.

---

## Operations

- **Deploy:** just `git push` to `main` (or `gh workflow run deploy.yml`).
- **Logs:** `docker compose logs -f app`.
- **Restart:** `docker compose restart app`.
- **Reboots / power cuts:** Docker autostarts (Part 1) and restarts the containers with their
  baked-in env, so the app comes back on its own. This repo doesn't manage any tunnel — that's the
  `proxy` repo's concern.
- **Back up the database:** production has no bundled `db` container or volume in this compose
  project — back up whatever Postgres container you attached to `shared-db-net` directly, e.g.
  `docker exec postgres pg_dump -U postgres position_tracker > backup-$(date +%F).sql`.
- **Run a manual deploy by hand** (outside CI): you must provide the env vars yourself, e.g.
  `DATABASE_URL=... APP_PASSWORD=... AUTH_SECRET=... docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --build`,
  since no `.env` is kept on disk.

## Troubleshooting

| Symptom | Likely cause / fix |
| --- | --- |
| Workflow stuck "Queued" | The self-hosted runner isn't online. `sudo ./svc.sh status` on the Pi. |
| Deploy fails immediately with "DATABASE_URL secret is not set" | `gh secret set DATABASE_URL --body "<connection string>"` — production has no bundled database. |
| Deploy fails with "network shared-db-net declared as external, but could not be found" | Create it once: `docker network create shared-db-net`, then attach your Postgres container to it (Part 1) and redeploy. |
| `app`/`migrate` can't reach the database (`ECONNREFUSED` / DNS lookup failure for the `DATABASE_URL` host) | The hostname in `DATABASE_URL` must be the Postgres container's name **and** it must actually be attached to `shared-db-net` (`docker network inspect shared-db-net`). |
| Login or any save fails with *"x-forwarded-host … does not match origin"* | `ALLOWED_ORIGINS` secret missing/wrong. Set it to your public host and **redeploy** (it's baked in at build, so a rebuild is required). |
| Public URL shows Cloudflare 1033 / "tunnel not found" | Tunnel or Traefik issue — check the `proxy` repo, not this one. |
| Loads on the LAN but not publicly | Check the `proxy` repo's Traefik/tunnel setup, not this one. |
| 404 on every route in production only (works locally) | Confirm `app` is attached to `edge` with the Traefik labels in `docker-compose.prod.yml`, and that `edge` exists (`docker network inspect edge`). |
| Build killed / out of memory | Add swap (see Part 1 note). |
| Login loops back | `AUTH_SECRET` changed between deploys (invalidates cookies) — just log in again. |
