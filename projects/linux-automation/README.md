# Linux Automation Scripts

Bash scripts for everyday server operations, checked with ShellCheck and tested in CI on every push.

| Script | What it does |
|---|---|
| `scripts/server-health.sh` | CPU, memory and disk usage plus top processes. Exits 1 when a threshold is crossed, so it works in cron or monitoring. `-j` prints JSON. |
| `scripts/log-archive.sh` | Compresses `.log` files older than N days into a dated tarball and deletes archives past the retention period. |
| `scripts/backup.sh` | Timestamped `tar.gz` backup with a SHA-256 checksum, keeping only the newest N backups. |
| `scripts/user-audit.sh` | Security audit: login shells, UID 0 accounts, sudo members, empty passwords, recent logins. |
| `scripts/service-watchdog.sh` | Restarts a systemd service that is down and posts an alert to a Slack or Teams webhook. |

## Usage

```bash
./scripts/server-health.sh -c 80 -m 85 -d 90
./scripts/log-archive.sh /var/log/myapp /backup/logs 7 30
./scripts/backup.sh /etc /backup 5
sudo ./scripts/user-audit.sh
sudo ./scripts/service-watchdog.sh nginx https://hooks.slack.com/services/XXX
```

## Schedule with cron

```cron
*/5 * * * * /opt/scripts/server-health.sh -j >> /var/log/health.jsonl
0 2 * * *   /opt/scripts/backup.sh /etc /backup 7
0 3 * * 0   /opt/scripts/log-archive.sh /var/log/myapp /backup/logs 7 30
```

## Tests

```bash
./tests/run-tests.sh
```

Skills shown: Bash scripting with `set -euo pipefail`, `/proc` parsing, `find`/`tar`/`awk`, retention policies, exit codes for monitoring, cron, ShellCheck and CI.
