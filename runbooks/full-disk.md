# Runbook: Disk Usage Above 90%

- **Alert source:** CloudWatch alarm `disk-high` / Prometheus `node_filesystem_avail_bytes` < 10%
- **Severity:** Sev 2 (escalate to Sev 1 if database WAL/data disk hits 100%)
- **Impact:** Application writes, container image pulls, and database transactions may fail or crash when free space or inodes hit 0%.
- **Last tested:** 2026-12-08

## 1. Triage & Diagnosis

1. Connect to the affected host via SSH or AWS SSM Session Manager.
2. Check both block usage and inode exhaustion:
   ```bash
   df -h
   df -i
   ```
3. Identify the largest directories and files:
   ```bash
   sudo du -sh /var/* /tmp/* 2>/dev/null | sort -h
   sudo find /var/log /tmp -type f -size +50M -exec ls -lh {} +
   ```
4. If `df -h` reports 100% used but no large file appears, check for deleted files still held open by a running process:
   ```bash
   sudo lsof +L1 | grep deleted
   ```

## 2. Safe Mitigation

- **If `/tmp` or old logs are full:**
  1. Compress or remove rotated logs older than 7 days:
     ```bash
     sudo find /var/log -name "*.log.*" -mtime +7 -delete
     sudo journalctl --vacuum-time=7d
     ```
  2. Remove stale temp artifacts in `/tmp` only after verifying no active job owns them.
- **If a deleted file is held open by a process (`lsof +L1`):**
  - Gracefully reload or restart that specific service (`sudo systemctl reload <svc>` or `restart`) so the file descriptor closes and blocks are freed.
- **If growth is legitimate data (not logs/temp):**
  - Extend the EBS volume in AWS, then grow the partition and filesystem online (`growpart`, `resize2fs` or `xfs_growfs`).

## 3. Verify Recovery

```bash
df -h && df -i
```
Confirm disk usage is below **75%** and the monitoring alert returns to `OK`.

## 4. Escalation

Escalate to **Platform On-Call** if disk usage grows >5% within 1 hour after cleanup or if the root filesystem is read-only.
