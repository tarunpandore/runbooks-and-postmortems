# Runbook: TLS Certificate Expiring (< 21 Days)

- **Alert source:** `uptime-sentinel` `sentinel_tls_cert_expiry_days <= 21` / Certbot renewal check
- **Severity:** Sev 2 (> 7 days left) / Sev 1 (< 3 days left or already expired)
- **Impact:** Browsers, mobile apps, and API clients reject HTTPS connections with `CERT_HAS_EXPIRED`, causing a full outage.
- **Last tested:** 2026-12-08

## 1. Triage & Diagnosis

1. Inspect the live served certificate, issuer, and expiry date:
   ```bash
   echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null \
     | openssl x509 -noout -subject -issuer -dates
   ```
2. Check Certbot renewal timers and dry-run status:
   ```bash
   sudo systemctl list-timers | grep certbot
   sudo certbot certificates
   sudo certbot renew --dry-run
   ```
3. Common root causes of failed silent renewals:
   - Port `80` blocked in AWS Security Group / `ufw` (breaks HTTP-01 challenge).
   - DNS `A` record changed or points to a different host.
   - Nginx was not reloaded after certificate renewal.

## 2. Mitigation

1. Ensure port `80/tcp` is open for ACME HTTP-01 validation (or verify DNS-01 credentials).
2. Force renewal and reload Nginx:
   ```bash
   sudo certbot renew --force-renewal
   sudo nginx -t && sudo systemctl reload nginx
   ```

## 3. Verify Recovery

```bash
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null \
  | openssl x509 -noout -dates
```
Confirm `notAfter` is ~90 days in the future and `uptime-sentinel` reports `tlsExpiryDays > 21`.

## 4. Escalation

Escalate to **Infrastructure / DNS Owner** if Let's Encrypt rate limits are hit or DNS ownership records fail validation.
