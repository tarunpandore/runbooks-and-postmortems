# Post-Mortem 001: Nginx 502 Bad Gateway on Uptime Sentinel Upstream Outage

- **Date / Duration:** 2026-12-06 · ~1m (simulated outage & recovery drill on WSL2 Ubuntu 24.04)
- **Severity:** Sev 1 (simulated)
- **Impact:** 100% of HTTPS requests to `/health`, `/ready`, and `/ws` returned `HTTP/1.1 502 Bad Gateway` while Nginx remained up.

## Timeline (UTC)

- `12:51:40` — `uptime-sentinel-api` (`systemd` PID `342`) healthy on `127.0.0.1:3000`; WebSocket handshake through Nginx `/ws` succeeded.
- `12:51:42` — Deliberate fault injected via `systemctl stop uptime-sentinel-api`; process received `SIGTERM` and drained cleanly.
- `12:51:43` — `curl -isk https://127.0.0.1/health` returned `HTTP/1.1 502 Bad Gateway` (`nginx/1.24.0`).
- `12:51:43` — Diagnosis confirmed in `/var/log/nginx/error.log` and `journalctl -u uptime-sentinel-api`.
- `12:51:45` — Mitigation applied (`systemctl start uptime-sentinel-api`); `/health` returned `{"status":"ok","uptimeSec":2}`.

## Evidence

**`/var/log/nginx/error.log`:**
```text
2026/12/06 12:51:43 [error] 217#217: *8 connect() failed (111: Connection refused) while connecting to upstream, client: 127.0.0.1, server: sentinel.example.com, request: "GET /health HTTP/1.1", upstream: "http://127.0.0.1:3000/health", host: "127.0.0.1"
```

**`journalctl -u uptime-sentinel-api`:**
```text
Dec 06 12:51:42 TarunPC systemd[1]: Stopping uptime-sentinel-api.service - Uptime Sentinel API & WebSocket Server...
Dec 06 12:51:42 TarunPC node[342]: {"ts":"2026-12-06T12:51:42.446Z","level":"info","msg":"shutting down API server","signal":"SIGTERM"}
Dec 06 12:51:42 TarunPC systemd[1]: Stopped uptime-sentinel-api.service - Uptime Sentinel API & WebSocket Server.
```

## Root Cause

The upstream Node.js service (`uptime-sentinel-api`) stopped listening on `127.0.0.1:3000`, causing Nginx's `proxy_pass` connection attempt to fail with `ECONNREFUSED` (`111: Connection refused`) and return `502 Bad Gateway`.

## What Went Well

- Graceful `SIGTERM` handler closed connections cleanly without corrupting PostgreSQL state.
- Separating Nginx TLS termination from the app process made upstream failure immediately obvious in `error.log`.

## What Went Wrong

- Single-instance upstream has zero redundancy during planned stops or crashes.

## Action Items

- [x] Documented triage and recovery steps in [service-down-502.md](../runbooks/service-down-502.md).
- [x] Configured `Restart=on-failure` and `RestartSec=3` in `uptime-sentinel-api.service` for automatic crash recovery.
- [ ] Run at least two upstream replicas behind Nginx/ALB with `/ready` health checks in future multi-AZ lab.
