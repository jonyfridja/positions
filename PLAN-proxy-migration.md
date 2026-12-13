# Plan: wire `positions` into the shared `proxy` (Traefik) stack

## Context

This app is deployed on a home Raspberry Pi behind a shared entry point (currently hand-edited
nginx living in another app's repo, being replaced by a new dedicated repo, `proxy`, running
Traefik with Docker-label-based auto-discovery — see the companion plan at
`/Users/jonyfridja/personal/code/proxy/PLAN.md`). This doc covers only the changes needed inside
`positions` to participate correctly once `proxy` exists.

**Already done this session, independent of this plan:** `next.config.ts` now sets
`basePath: "/positions"` — this was the fix for the original bug (the app 404ing on every route
under `/positions/`, because it had no path-prefix awareness). That fix is required regardless of
which proxy fronts the app and should not be reverted or altered by this plan.

Onboarding contract this plan follows (from the `proxy` repo's README): join the external `edge`
Docker network, add Traefik labels to the web-facing service, and — because this app is prefix-
aware via `basePath` — carry **no StripPrefix middleware** on its router.

## Design

### 1. `docker-compose.prod.yml` — replace the current draft

The file currently has a leftover edit from an earlier, abandoned plain-nginx approach — a
`shared-web-net` network joined by `app` with no labels. Replace it outright with the following
(the `shared-db-net` block is already correct and unrelated — keep it as-is):

```yaml
# Production-only network + routing wiring.
#
# "shared-db-net": the production Postgres runs in its own container/stack on
# the Pi (pi-postgres), reachable via an external Docker network of this name
# (must already exist on the host — this compose file doesn't create it).
# Attaching migrate/app to it lets DATABASE_URL address the db by its
# container/service name.
#
# "edge": the shared Traefik reverse-proxy network, owned by the `proxy` repo
# (a separate, dedicated infra repo — /Users/jonyfridja/personal/code/proxy
# locally). Traefik discovers HTTP backends purely from Docker labels via its
# Docker provider, so onboarding this (or any future) app requires zero edits
# to that repo or any other app's repo: just join `edge` and add the right
# labels here. Must pre-exist on the host (created once by the `proxy` repo's
# own setup: `docker network create edge`). Only `app` joins it, not
# `migrate`, which never serves HTTP.
#
# Only the Pi deploy workflow merges this in (`-f docker-compose.yml
# -f docker-compose.prod.yml`). Local dev never does — it uses
# docker-compose.override.yml and a bundled db on the default network
# instead, with no reverse proxy in front of it at all.
networks:
  shared-db-net:
    external: true
  edge:
    external: true

services:
  migrate:
    networks:
      - default
      - shared-db-net

  app:
    networks:
      - default
      - shared-db-net
      - edge
    labels:
      # Enable + configure Traefik Docker-provider discovery. Router/service
      # names ("positions") must stay unique across the whole Pi — every app
      # picks its own, per the `proxy` repo's onboarding contract.
      - "traefik.enable=true"
      # `app` sits on 3 networks; without this Traefik can't tell which one
      # to dial and silently fails to route.
      - "traefik.docker.network=edge"
      # Full path forwarded through unmodified — deliberately NO StripPrefix
      # middleware. next.config.ts's basePath: "/positions" means the app's
      # own router expects to see this prefix on every request and re-adds
      # it itself when generating links/redirects. Stripping it here would
      # break routing and double the prefix on self-generated URLs. Keep
      # this rule and next.config.ts's basePath in sync by hand — there's no
      # shared source of truth between Next's build-time config and this
      # runtime label.
      - "traefik.http.routers.positions.rule=PathPrefix(`/positions`)"
      - "traefik.http.routers.positions.entrypoints=web"
      - "traefik.http.services.positions.loadbalancer.server.port=3000"
```

No changes needed to `docker-compose.yml` or `docker-compose.override.yml` — neither is
proxy-aware and neither needs to be; local dev keeps working exactly as before, unchanged.

### 2. Fix pre-existing doc drift in the same change

The `tunnel` Compose service (`profiles: [tunnel]`, `TUNNEL_TOKEN`) was already removed from
`docker-compose.yml` in a prior commit (`ae8b078`), but `docs/deployment.md` and
`docs/deploy-raspberry-pi.md` still describe it, and `docs/deployment.md` already links to an
anchor that doesn't exist (`#reverse-proxy--shared-web-net`). Since this change touches exactly
this part of the architecture, correct it now rather than leaving a second round of drift.

**`docs/deployment.md`:**
- "Three compose files" section: rewrite the `docker-compose.prod.yml` bullet to describe `edge` +
  Traefik labels instead of `shared-web-net`/nginx, linking to the new section in
  `deploy-raspberry-pi.md` (anchor below).
- Compose services table: delete the `tunnel` row (service no longer exists). Update `app`'s row
  to say it joins `shared-db-net` and `edge` (with Traefik labels), and is mounted at
  `basePath: "/positions"`.
- Remove the paragraph noting `tunnel` only starts with `--profile tunnel`.
- Deploy checklist item 4: replace the `shared-web-net` step with confirming the external `edge`
  network exists (created once, by the `proxy` repo's own setup) — this app's own wiring needs no
  further action beyond its Traefik labels already being in `docker-compose.prod.yml`.

**`docs/deploy-raspberry-pi.md`:**
- Intro phase-2 description: replace the per-app tunnel framing with "a single, shared Cloudflare
  Tunnel + Traefik reverse proxy (owned by the separate `proxy` repo, not this one) publish it at
  `https://your-domain/positions`".
- "Architecture notes": remove the stale "Tunnel is opt-in" bullet; add one stating routing is
  Traefik-label-driven via `edge` (labels live in `docker-compose.prod.yml`), with no StripPrefix
  middleware (per the `basePath` reasoning above).
- New section `## Reverse proxy: the shared proxy repo`
  (anchor `#reverse-proxy-the-shared-proxy-repo` — what `docs/deployment.md`'s link should point
  to): explain the one-tunnel/one-Traefik model, point to the `proxy` repo for the full onboarding
  contract and setup, and summarize this app's own concrete wiring (network `edge`, router
  `positions`, entrypoint `web`, port `3000`). Keep this section short — `proxy`'s own README is
  the source of truth for the general contract; this section just says "here's how *this app*
  satisfies it."
- Rewrite **Part 5** ("Add a domain later") to drop the per-app tunnel-creation steps (tunnel
  token, public hostname → `app:3000` directly) — replace with: confirm `edge` exists, set
  `ALLOWED_ORIGINS` to the shared hostname (unchanged requirement), redeploy; Traefik picks up the
  already-labeled container automatically, no Traefik restart needed.
- **Operations section**: fix `docker compose logs -f app (or tunnel)` (drop "or tunnel" — no such
  service here) and the "tunnel reconnects automatically" line (this repo doesn't manage any
  tunnel; reword or drop).
- **Troubleshooting table**: drop/replace the two `tunnel`-service-specific rows (Cloudflare 1033,
  "loads on LAN but not publicly") with equivalents pointing at the `proxy` repo instead; add a new
  row for "404 on every route in production only (works locally)" → check `app` is attached to
  `edge` with the right labels, and that `edge` exists.

**`.env.example`:** remove the stale `TUNNEL_TOKEN` placeholder block (2 lines + comment) — under
the `proxy`-owned model, this app never holds a tunnel token; that lives solely with `proxy` (and
even there, `proxy` itself doesn't manage the tunnel).

**No changes needed:** `docker-compose.yml`, `docker-compose.override.yml`, `next.config.ts`
(already done), `Dockerfile`, `.github/workflows/deploy.yml` — none of them are proxy-aware and
none need to be.

## Verification

- **Local, now:** `pnpm build` succeeds; `pnpm docker:up` still serves the app at
  `http://localhost:3000/positions` exactly as before (prod overlay isn't merged locally, so `edge`
  and the labels never apply there — confirms no local regression).
- **Post-deploy, once `proxy` exists on the Pi and the tunnel is repointed** (depends on the
  companion `proxy` repo plan being executed first):
  1. `docker network inspect edge` on the Pi shows both the `traefik` container (from `proxy`) and
     this app's `app` container attached.
  2. Traefik's dashboard shows a router `positions@docker`, rule `PathPrefix(\`/positions\`)`,
     entrypoint `web`, healthy backend.
  3. `curl -I https://<domain>/positions` redirects to `/positions/login` (not bare `/login`) —
     confirms the prefix survives the whole chain.
  4. `/positions/_next/static/...` returns 200 after login — canary for accidental prefix
     stripping.
  5. Bare `/positions` (no trailing slash) resolves to the root page directly — do **not**
     reintroduce the old nginx-style redirect; that was an nginx quirk, not something Next's
     `basePath` needs.
  6. Login (a Server Action POST) succeeds through the public URL — confirms `ALLOWED_ORIGINS`
     still checks out through the extra Traefik hop.
  7. Direct LAN access (`http://<pi-ip>:3000/positions`) still works unchanged.

## Critical files

- `docker-compose.prod.yml` — network + Traefik labels
- `docs/deploy-raspberry-pi.md` — new "Reverse proxy" section, rewritten Part 5, fixed Architecture
  notes/Operations/Troubleshooting
- `docs/deployment.md` — three-compose-files bullet, services table, deploy checklist
- `.env.example` — drop stale `TUNNEL_TOKEN`
- `next.config.ts` — already done (basePath), referenced for context only
