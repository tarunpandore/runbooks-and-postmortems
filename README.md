# Runbooks and Post-Mortems

Operational runbooks and blameless incident post-mortems written from real troubleshooting and failure-injection drills across Ubuntu Linux (`systemd`, Nginx, PostgreSQL), Docker, and cloud deployments.

---

## Runbooks (On-Call Triage Guides)

| Runbook | Alert / Symptom | Key Diagnostic Commands |
| :--- | :--- | :--- |
| [Full Disk](runbooks/full-disk.md) | Disk > 90% or "No space left on device" | `df -h`, `df -i`, `du -sh`, `lsof +L1` |
| [Service Down / HTTP 502](runbooks/service-down-502.md) | Nginx `502 Bad Gateway` / Blackbox probe down | `curl -isk`, `/var/log/nginx/error.log`, `journalctl -u`, `ss -tulpn` |
| [TLS Certificate Expiring](runbooks/tls-cert-expiry.md) | `sentinel_tls_cert_expiry_days <= 21` | `openssl s_client`, `openssl x509 -dates`, `certbot renew --dry-run` |

---

## Blameless Post-Mortems

| Incident | Summary | Root Cause |
| :--- | :--- | :--- |
| [001 — Nginx 502 Upstream Down](postmortems/001-nginx-502-upstream-down.md) | Deliberate `systemctl stop` on `uptime-sentinel-api` behind Nginx TLS | Upstream stopped listening on `127.0.0.1:3000` (`111: Connection refused`) |
| [002 — Disk Full Temp Bloat](postmortems/002-disk-full-var-tmp-bloat.md) | Simulated disk exhaustion in `/tmp` on Ubuntu | Unbounded temp payload without retention cleanup or disk threshold alert |
| [003 — Render Worker Pending Gap](postmortems/003-tls-cert-expiry-alert.md) | Live monitors stuck in `PENDING` on single-service Render Free deploy | Worker process omitted on free tier; fixed with `RENDER=true` in-process fallback |

---

## Structure & Standards

- **Runbooks** follow a 4-stage on-call structure: *Triage & Diagnosis → Safe Mitigation → Verify Recovery → Escalation*.
- **Post-Mortems** are strictly **blameless**: they focus on system gaps, timestamps, exact log evidence, and concrete action items rather than individual blame.
- GitHub Actions CI validates all Markdown structure and internal relative links on every push.
