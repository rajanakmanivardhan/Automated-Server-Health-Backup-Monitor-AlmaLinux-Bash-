# Automated Server Health & Backup Monitor (AlmaLinux + Bash)

A lightweight, automated Bash monitoring and backup tool built for **AlmaLinux / RHEL / CentOS**. It collects system health metrics (CPU, memory, root disk usage), verifies critical `systemd` service states, creates dated compressed backups of `/etc`, enforces a 7-day backup retention policy, and writes timestamped log reports on a daily `cron` schedule.

Built as a hands-on Linux system administration portfolio project for Junior Linux Admin and L1 Support interviews.

## AI Assistance & Attribution

I used AI assistance to help write the Bash script, troubleshoot setup issues, and clarify `cron` syntax. All commands and outputs were tested and verified directly on my AlmaLinux VM.

## Features

* **System Health Checks:** Logs active CPU percentage (`top` + `awk`), memory utilization (`free -m`), and root filesystem (`/`) disk capacity (`df -h /`).
* **Service Monitoring:** Verifies whether critical services (`sshd`, `crond`, or web servers like `nginx`/`httpd`) are active via `systemctl is-active --quiet`.
* **Automated Backups:** Compresses `/etc` (or a custom web directory) into a dated `.tar.gz` archive.
* **Retention Cleanup:** Automatically deletes backup archives older than 7 days using `find ... -mtime +7 -delete`.
* **Timestamped Logging:** Appends structured run summaries to `/var/log/server_monitor/health_report.log`.
* **Unattended Scheduling:** Runs automatically via `crond`.

## Prerequisites

* AlmaLinux (or any RHEL-based Linux distribution)
* Root or `sudo` privileges
* Packages: `cronie`, `tar`, `procps-ng`

```bash
sudo dnf install -y cronie tar procps-ng
sudo systemctl enable --now crond
```

## Project Structure

```text
/usr/local/bin/health_backup_monitor.sh      # Main monitoring & backup script
/var/log/server_monitor/health_report.log    # Timestamped health report log
/var/backups/server_monitor/                 # Dated .tar.gz backup archives
```

## Installation & Setup

### 1. Create the Script

Write `health_backup_monitor.sh` to `/usr/local/bin/` using a heredoc (works even on minimal installs without `nano`):

```bash
sudo tee /usr/local/bin/health_backup_monitor.sh >/dev/null <<'EOF'
#!/usr/bin/env bash
set -uo pipefail

BACKUP_SOURCE="/etc"
BACKUP_DIR="/var/backups/server_monitor"
LOG_DIR="/var/log/server_monitor"
LOG_FILE="${LOG_DIR}/health_report.log"
RETENTION_DAYS=7
SERVICES=("sshd" "crond") # Add "nginx" or "httpd" if installed
TIMESTAMP=$(date +"%Y-%m-%d %H:%M:%S")
DATE_STAMP=$(date +"%Y-%m-%d_%H-%M-%S")
BACKUP_FILE="${BACKUP_DIR}/etc_backup_${DATE_STAMP}.tar.gz"

mkdir -p "$BACKUP_DIR" "$LOG_DIR"

log() {
    echo "[$TIMESTAMP] $1" >> "$LOG_FILE"
}

log "=========================================="
log "Starting Server Health & Backup Check"
log "Host: $(hostname) | Kernel: $(uname -r)"

# 1. CPU Usage
CPU_IDLE=$(top -bn1 | grep "Cpu(s)" | awk '{print $8}' | cut -d',' -f1)
CPU_USAGE=$(awk "BEGIN {printf \"%.1f\", 100 - $CPU_IDLE}")
log "CPU Usage: ${CPU_USAGE}%"

# 2. Memory Usage
MEM_INFO=$(free -m | awk '/Mem:/ {printf "%s/%s MB (%.1f%%)", $3, $2, $3*100/$2}')
log "Memory Usage: ${MEM_INFO}"

# 3. Disk Usage (Root partition)
DISK_INFO=$(df -h / | awk 'NR==2 {print $3 "/" $2 " (" $5 " used)"}')
log "Disk Usage (/): ${DISK_INFO}"

# 4. Service Status Checks
for svc in "${SERVICES[@]}"; do
    if systemctl is-active --quiet "$svc"; then
        log "Service Status [$svc]: RUNNING"
    else
        log "Service Status [$svc]: STOPPED / FAILED (Action Required!)"
    fi
done

# 5. Create Compressed Backup (.tar.gz)
if tar -czf "$BACKUP_FILE" "$BACKUP_SOURCE" 2>/dev/null; then
    BACKUP_SIZE=$(du -sh "$BACKUP_FILE" | awk '{print $1}')
    log "Backup SUCCESS: ${BACKUP_FILE} (${BACKUP_SIZE})"
else
    log "Backup FAILED: Could not archive ${BACKUP_SOURCE}"
fi

# 6. Delete Backups Older Than 7 Days
DELETED_COUNT=$(find "$BACKUP_DIR" -type f -name "*.tar.gz" -mtime +$RETENTION_DAYS -print -delete | wc -l)
log "Cleanup: Removed ${DELETED_COUNT} backup(s) older than ${RETENTION_DAYS} days"

log "Health & Backup Check Completed"
log "=========================================="
echo "" >> "$LOG_FILE"
EOF
```

### 2. Set Secure Permissions

Restrict access so only `root` can read, modify, or execute the script:

```bash
sudo chmod 700 /usr/local/bin/health_backup_monitor.sh
```

### 3. Run a Manual Test

```bash
sudo /usr/local/bin/health_backup_monitor.sh
sudo cat /var/log/server_monitor/health_report.log
sudo ls -lh /var/backups/server_monitor/
```

## Scheduling with Cron

Open root's crontab editor:

```bash
sudo crontab -e
```

Add the following entry to run the monitor **daily at 2:00 AM**:

```cron
0 2 * * * /usr/local/bin/health_backup_monitor.sh
```

*Save and exit:*

* **`vi` / `vim`:** Press `Esc`, type `:wq`, press `Enter`.
* **`nano`:** Press `Ctrl + O`, `Enter`, then `Ctrl + X`.

Verify the scheduled job:

```bash
sudo crontab -l
```

## Verification & Troubleshooting

| What to Check | Command |
| :--- | :--- |
| Latest health report | `sudo tail -n 30 /var/log/server_monitor/health_report.log` |
| Created backup archives | `sudo ls -lh /var/backups/server_monitor/` |
| Active cron entries | `sudo crontab -l` |
| Cron execution logs | `sudo journalctl -u crond --since today` |

## Key Linux Concepts Demonstrated

* **Strict Bash Error Handling:** `set -uo pipefail` catches unset variables and broken pipelines early.
* **Silent Service Probing:** `systemctl is-active --quiet` returns exit code `0` for running services without noisy output.
* **Automated Retention:** `find ... -mtime +7 -print -delete` removes archives strictly older than 7 days.
* **Cron Best Practices:** Uses full paths inside crontab entries to account for cron's minimal `PATH`.
* **Least Privilege:** Script permissions set to `700` since it archives `/etc`.

## Future Improvements

* Add a `logrotate` configuration in `/etc/logrotate.d/server_monitor` to rotate and compress `health_report.log`.
* Add threshold warnings (e.g., alert when CPU, memory, or disk usage exceeds 80%).
* Send email or webhook notifications when a monitored service is stopped or a backup fails.

## License

This project is open source and available under the [MIT License](LICENSE).
