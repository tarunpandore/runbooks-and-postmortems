# Post-Mortem 003: Single-Service Render Worker Gap & Silent TLS Expiry Risk

- **Date / Duration:** 2026-12-06 · ~15m investigation & fix (`uptime-sentinel`)
- **Severity:** Sev 2 (degraded background monitoring on live demo)
- **Impact:** Newly added monitor URLs on `uptime-sentinel-elhn.onrender.com` remained in `PENDING` state with no TLS expiry days populated because no background prober worker was running on the single-container free tier.

## Timeline (IST)

- `17:50` — Observed that adding a URL on `https://uptime-sentinel-elhn.onrender.com/` persisted the monitor in PostgreSQL, but status stayed `PENDING`.
- `17:51` — Root cause identified: `render.yaml` separated `uptime-sentinel-worker` onto a paid `starter` plan, leaving only the web service running on Render Free.
- `17:52` — Refactored `startWorker()` in `src/worker.ts` to run in-process when `RENDER=true` (or `ENABLE_IN_PROCESS_WORKER=true`), forwarding check events directly to `/ws` when Redis is disabled.
- `17:53` — Verified `13/13` tests passing and pushed commit `8d88c2d` to `main`.

## Root Cause

Architectural assumption that a separate background worker process would always be provisioned alongside the web API did not hold on a single-service free deployment target.

## What Went Well

- Decoupled `startWorker()` design allowed safe in-process reuse without duplicating probing or alerting logic.
- Automated `node --test` suite caught zero regressions before push.

## What Went Wrong

- Live deployment verification initially checked `/health` and `/ready` (which only checked HTTP + DB), without confirming that `checks` rows were actively advancing from `PENDING`.

## Action Items

- [x] Enabled automatic in-process worker fallback when `RENDER=true` (`8d88c2d`).
- [x] Documented TLS `< 21` days triage and Certbot renewal steps in [tls-cert-expiry.md](../runbooks/tls-cert-expiry.md).
- [ ] Add an end-to-end smoke check verifying `last_checked_at` transitions from `NULL` within 10s of monitor creation.
