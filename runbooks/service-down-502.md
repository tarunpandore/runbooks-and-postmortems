# Runbook: HTTP 502 Bad Gateway / Service Down

- **Alert source:** Prometheus Blackbox Exporter probe failure / Nginx `502` rate alert
- **Severity:** Sev 1 (customer-facing outage)
- **Impact:** Users receive `502 Bad Gateway` from Nginx or ALB; `/health` and `/ws` connections fail.
- **Last tested:** 2026-12-06 (WSL2 Ubuntu 24.04 + `uptime-sentinel-api`)

## 1. Triage & Diagnosis

1. Confirm the external symptom:
   ```bash
   curl -isk https://127.0.0.1/health | head -n 10
   ```
2. Inspect Nginx error logs to verify whether the upstream refused the connection or timed out:
   ```bash
   sudo tail -n 20 /var/log/nginx/error.log
   ```
   - `connect() failed (111: Connection refused)` → upstream app process is down or bound to the wrong port.
   - `upstream timed out (110: Connection timed out)` → upstream is hung/overloaded (usually `504`).
3. Check the `systemd` unit and recent logs:
   ```bash
   sudo systemctl status uptime-sentinel-api --no-pager
   sudo journalctl -u uptime-sentinel-api -n 40 --no-pager
   ```
4. Confirm listening sockets:
   ```bash
   sudo ss -tulpn | grep -E ':80|:443|:3000'
   ```

## 2. Mitigation

1. **If the service is stopped or crashed:**
   ```bash
   sudo systemctl start uptime-sentinel-api
   ```
2. **If a recent deploy broke startup (e.g., bad `.env`, missing `dist/` build, syntax error):**
   - Check `journalctl -u uptime-sentinel-api -n 50` for the exact exception.
   - Roll back to the previous release artifact / Docker image tag and restart the service.
3. **If Nginx config was edited recently:**
   ```bash
   sudo nginx -t && sudo systemctl reload nginx
   ```

## 3. Verify Recovery

```bash
curl -sk https://127.0.0.1/health
curl -sk https://127.0.0.1/ready
sudo systemctl is-active uptime-sentinel-api nginx
```
Confirm `/health` returns `200 OK`, `/ready` shows dependencies `up`, and error rate returns to `0`.

## 4. Escalation

Escalate to **Backend / Platform On-Call** if `uptime-sentinel-api` crash-loops (`Restart=on-failure`) after restart or `/ready` stays `503` (Postgres/Redis unreachable).
