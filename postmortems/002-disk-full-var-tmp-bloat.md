# Post-Mortem 002: Disk Space Exhaustion from Unrotated Temp Artifacts

- **Date / Duration:** Simulated fault drill (`linux-server-admin-lab`) · ~3m detection to cleanup
- **Severity:** Sev 2 (simulated)
- **Impact:** Writes to `/tmp` failed once free space dropped to 0%, threatening service logs and temporary file operations.

## Timeline

- `T+00s` — Deliberate fault injected by writing a `20 MB` test payload into `/tmp` on an Ubuntu container/VM.
- `T+45s` — Disk usage threshold breached; triage started with `df -h` and `df -i`.
- `T+90s` — `du -sh /var/* /tmp/* | sort -h` isolated the oversized artifact in `/tmp`.
- `T+150s` — Deleted the stale payload and verified `df -h` returned to normal capacity.

## Root Cause

Unbounded temporary files accumulated without an automated retention/cleanup job or `logrotate` policy.

## What Went Well

- Checking both `df -h` (blocks) and `df -i` (inodes) immediately ruled out inode exhaustion.
- `du -sh ... | sort -h` pinpointed the exact directory within one command.

## What Went Wrong

- No automated alert fired before disk saturation; detection relied on manual check.

## Action Items

- [x] Documented block, inode, and `lsof +L1` open-deleted-file checks in [full-disk.md](../runbooks/full-disk.md).
- [x] Added `--dry-run` log/temp cleanup script and `logrotate` configuration in `bash-automation-toolkit` and `linux-server-admin-lab`.
- [ ] Enable Prometheus `node_exporter` filesystem alert at 80% usage.
