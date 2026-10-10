# Docker Deployment Validation on macair-server (2026-10-10)

> **Point-in-time validation record.** This page documents a one-off deployment
> test executed on 2026-10-10 against commit `f141d02` (origin/main, PR #218
> merge). It is evidence, not a deployment guide — for the production
> deployment procedure see [Deployment](https://github.com/zuohaisu/wecom-archive/wiki/Deployment)
> and `docs/DEPLOYMENT.md`.

## Purpose and Scope

Answer one question: **can the Compose self-host stack be built and brought up
successfully, end to end, from the repository's own deployment materials on a
clean Linux host?** Validation boundaries:

- In scope: image build, `docker compose up`, Alembic migration to head,
  health endpoints, admin entry pages, worker scheduler, teardown.
- Out of scope: real WeCom archive sync (requires a test org's credentials),
  TLS / reverse proxy (stack intentionally binds `127.0.0.1:8035` only),
  host-reboot persistence.

## Environment

| Item | Value (observed) |
|---|---|
| Host | macair-server — MacBookAir5,2 running Ubuntu Server 24.04.5 LTS, x86_64, kernel 6.8 |
| Resources | 4 vCPU / 7.7 GiB RAM / 199 GiB free disk; load ~0 before test |
| Docker | Engine 29.1.3, Compose v2.40.3; daemon pre-configured with HTTP(S) proxy |
| Network | Direct egress unstable (timeouts to github.com, pypi, Docker Hub); stable egress via local mihomo proxy on `127.0.0.1:7890` |
| Code | `origin/main` at `f141d02`, shallow clone |
| Config | Synthetic `.env` generated on-host (hex DB password + two Fernet keys), `chmod 600`; values never displayed or reused from any other environment |
| SDK | Tencent `sdk_x86_v3_20250205.tgz`, sha256-verified after transfer, `.so` copied to `backend/vendor/wecom_sdk/` root (compose mounts the dir at `/opt/wecom-sdk`) |

## Results — PASS

| # | Check | Evidence | Verdict |
|---|---|---|---|
| 1 | Image build | `wecom-archive:local` produced (manifest `sha256:61bba8f8…`) | PASS |
| 2 | DB migration | Alembic `0001 → 0076` (head) clean run; 78 tables created | PASS |
| 3 | Container orchestration | db (`postgres:16`) healthy · web healthy · worker running; `RestartCount=0` | PASS |
| 4 | Health endpoints | `/health/live` 200 · `/health/ready` 200 (DB-touching) | PASS |
| 5 | Admin entry | `/admin/login` 200 · `/admin/settings/init` 200 | PASS |
| 6 | Worker scheduler | archive-sync / ai-kb-reindex / external-contact jobs complete; unconfigured-tenant jobs skip correctly | PASS |
| 7 | Teardown | `docker compose down -v --remove-orphans` + image rmi; containers/volumes/network/image verified gone | PASS |

## Build Recipe on a Proxy-Constrained Host

The host's flaky direct egress forced a specific sequencing. Reusable recipe
(no repository files modified):

1. **Pull the base image with `docker pull` first.** The daemon's own proxy
   config applies to pulls, but **BuildKit's metadata resolution for
   `FROM` images does not honor proxy build-args** — a cold build can die at
   step #2 fetching `auth.docker.io`. Pulling `python:3.11-slim-bookworm`
   up front removes that failure mode entirely.
2. **Split the build in two rounds.** Round 1 without proxy args lets the
   `apt-get` layer run direct (`deb.debian.org` is reachable; pushing its
   ~125 MB through the proxy hit `502 Bad Gateway` from the proxy upstream)
   and caches the layer. Round 2 adds `HTTP_PROXY`/`HTTPS_PROXY`
   build-args — predefined proxy build-args are excluded from the layer
   cache key, so apt hits cache and only `pip install` actually transits the
   proxy (pypi direct never works from this host).
3. **Git operations use one-shot config, never global:** `git -c http.proxy=http://127.0.0.1:7890 clone …`.

## Issues Encountered

- **Proxy 502 on bulk apt transfer** — solved by the two-round build above.
- **One transient SSH loss mid-test**: host Wi-Fi (brcmsmac) degraded and
  Tailscale fell back to a DERP relay; session recovered on its own. Lid/
  headless stability of this host is a separate workstream, not part of this
  validation.
- **Repository rename trap**: cloning via the pre-rename URL
  (`wecom-archive-365`) still succeeds because GitHub keeps a permanent
  redirect, but `origin` and local dir then carry the stale name. Fixed by
  `git remote set-url` + rename; any clone should use
  `https://github.com/zuohaisu/wecom-archive.git`.

## Not Verified (Honest Limitations)

- Real archive sync against a WeCom test tenant (external prerequisite).
- TLS/HTTPS exposure — by design out of scope for the Compose path.
- Reboot persistence of the stack (`restart: unless-stopped` assumed).
- The proxy dependency cuts both ways: if the local proxy is down, image
  pulls and pip installs fail — already-built images and running containers
  are unaffected.

## Cleanup

Test stack removed same day (`down -v`, volumes deleted, project image
removed; verified empty). Host restored to pre-test state. Local skill notes
for this host live outside this wiki.
