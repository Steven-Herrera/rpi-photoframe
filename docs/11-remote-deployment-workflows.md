# Remote Deployment Workflows for the Photoframe Raspberry Pi

This document describes a safe, repeatable workflow for deploying remote updates to the Raspberry Pi photoframe client after it has been moved off-site.

The goal is to make remote changes without breaking the photoframe software, losing remote access, or requiring physical access to the device.

This document is sanitized for public documentation. It does not include passwords, private account identifiers, Tailscale auth keys, Wi-Fi passwords, or private host credentials.

---

## 1. Scope

This document applies to the Raspberry Pi client named `photoframe`.

The Pi is responsible for:

- Mounting the processed Samba share from `photoframe-samba`.
- Syncing processed images into a local cache.
- Running the framebuffer slideshow.
- Maintaining remote access through Tailscale and Raspberry Pi Connect.

This document does not cover Proxmox VM backups, Samba server backups, or physical microSD imaging. Those are documented separately.

---

## 2. Design Principles

Remote updates should follow these rules:

1. Do not edit production files directly.
2. Keep the Git repository as the source of truth.
3. Back up the currently working production files before replacing them.
4. Install new files atomically.
5. Restart only the service that needs to change.
6. Run a health check after deployment.
7. Preserve logs locally and optionally upload them to `photoframe-samba`.
8. Keep rollback simple and fast.
9. Avoid risky system changes remotely unless a physical recovery plan exists.

---

## 3. Persistent Deployment Configuration

Do not rely on temporary shell variables such as `RELEASE_ID` or `BACKUP_DIR` being available after reboot. Those variables exist only for the shell session in which they are created.

Instead, create a persistent deployment configuration file:

```bash
sudo mkdir -p /etc/photoframe
sudo nano /etc/photoframe/deploy.conf
```

Recommended contents:

```bash
# Photoframe deployment configuration

PHOTOFRAME_BACKUP_ROOT="/opt/photoframe/backups"
PHOTOFRAME_LOG_ROOT="/var/log/photoframe"
PHOTOFRAME_REMOTE_LOG_DIR="/mnt/rpi-photos-managed/health-reports"
PHOTOFRAME_LOCAL_PHOTO_DIR="/var/lib/photoframe/photos"
PHOTOFRAME_REMOTE_MOUNT="/mnt/rpi-photos-managed"
PHOTOFRAME_MIN_PHOTO_COUNT="1"
PHOTOFRAME_SAMBA_SERVER_TAILSCALE_IP="100.83.250.28"
PHOTOFRAME_DEPLOY_KEEP_LAST="10"
```

Secure the file:

```bash
sudo chmod 0644 /etc/photoframe/deploy.conf
```

This file should not contain secrets.

Do not store `/etc/photoframe/smb-credentials` in a public Git repository.

---

## 4. Local Backup Directory Model

The Pi should keep deployment backups in one clear location:

```text
/opt/photoframe/backups/
```

Each deployment creates one timestamped backup directory:

```text
/opt/photoframe/backups/YYYYMMDD-HHMMSS/
```

Example:

```text
/opt/photoframe/backups/20260510-213000/
```

This avoids unnecessary duplicate backup locations.

The backup directory should contain only the production files that are about to be replaced, for example:

```text
/opt/photoframe/backups/20260510-213000/
├── photoframe-slideshow
├── photoframe-sync
├── photoframe-slideshow.service
├── photoframe-sync.service
├── photoframe-sync.timer
└── slideshow.conf
```

Create the backup root once:

```bash
sudo mkdir -p /opt/photoframe/backups
sudo chown -R root:root /opt/photoframe
sudo chmod -R 0755 /opt/photoframe
```

---

## 5. Files Managed by Remote Deployment

The deployment workflow may update these files:

```text
/usr/local/bin/photoframe-sync
/usr/local/bin/photoframe-slideshow
/usr/local/bin/photoframe-healthcheck
/usr/local/bin/photoframe-upload-health-report
/etc/photoframe/slideshow.conf
/etc/photoframe/deploy.conf
/etc/systemd/system/photoframe-sync.service
/etc/systemd/system/photoframe-sync.timer
/etc/systemd/system/photoframe-slideshow.service
/etc/systemd/system/mnt-rpi\x2dphotos\x2dmanaged.mount
```

The deployment workflow must not overwrite this file automatically:

```text
/etc/photoframe/smb-credentials
```

That file contains a password and must be recreated from a password manager if needed.

---

## 6. Improved Health Check Script

The health check should validate more than whether services are active.

It should verify:

- Required services are active.
- Required timers are active.
- Required directories exist.
- Required scripts are executable.
- Local photo cache exists and contains at least one image.
- Samba mount is active.
- Tailscale is running.
- The Samba VM is reachable over Tailscale.
- The framebuffer exists.
- The slideshow process exists.
- Recent logs are captured for troubleshooting.

Create the script:

```bash
sudo nano /usr/local/bin/photoframe-healthcheck
```

Recommended script:

```bash
#!/usr/bin/env bash
set -euo pipefail

CONFIG_FILE="/etc/photoframe/deploy.conf"

if [ -f "$CONFIG_FILE" ]; then
    # shellcheck source=/dev/null
    source "$CONFIG_FILE"
fi

PHOTOFRAME_LOG_ROOT="${PHOTOFRAME_LOG_ROOT:-/var/log/photoframe}"
PHOTOFRAME_LOCAL_PHOTO_DIR="${PHOTOFRAME_LOCAL_PHOTO_DIR:-/var/lib/photoframe/photos}"
PHOTOFRAME_REMOTE_MOUNT="${PHOTOFRAME_REMOTE_MOUNT:-/mnt/rpi-photos-managed}"
PHOTOFRAME_MIN_PHOTO_COUNT="${PHOTOFRAME_MIN_PHOTO_COUNT:-1}"
PHOTOFRAME_SAMBA_SERVER_TAILSCALE_IP="${PHOTOFRAME_SAMBA_SERVER_TAILSCALE_IP:-100.83.250.28}"

TIMESTAMP="$(date +%Y%m%d-%H%M%S)"
REPORT_DIR="$PHOTOFRAME_LOG_ROOT/healthcheck-$TIMESTAMP"
REPORT_FILE="$REPORT_DIR/healthcheck.log"

sudo mkdir -p "$REPORT_DIR"
sudo chown "$(id -u):$(id -g)" "$REPORT_DIR"

log() {
    printf '[%s] %s\n' "$(date --iso-8601=seconds)" "$*" | tee -a "$REPORT_FILE"
}

fail() {
    log "ERROR: $*"
    exit 1
}

log "Starting photoframe health check."

log "Checking required systemd units."
systemctl is-active --quiet "mnt-rpi\\x2dphotos\\x2dmanaged.mount" || fail "SMB mount unit is not active."
systemctl is-active --quiet photoframe-sync.timer || fail "photoframe-sync.timer is not active."
systemctl is-active --quiet photoframe-slideshow.service || fail "photoframe-slideshow.service is not active."

log "Checking required directories."
test -d "$PHOTOFRAME_REMOTE_MOUNT" || fail "Remote mount directory is missing: $PHOTOFRAME_REMOTE_MOUNT"
test -d "$PHOTOFRAME_LOCAL_PHOTO_DIR" || fail "Local photo directory is missing: $PHOTOFRAME_LOCAL_PHOTO_DIR"
test -d /etc/photoframe || fail "/etc/photoframe is missing."

log "Checking required files and executables."
test -x /usr/local/bin/photoframe-sync || fail "photoframe-sync is missing or not executable."
test -x /usr/local/bin/photoframe-slideshow || fail "photoframe-slideshow is missing or not executable."
test -f /etc/photoframe/slideshow.conf || fail "slideshow.conf is missing."
test -f /etc/photoframe/smb-credentials || fail "smb-credentials is missing."

log "Checking framebuffer."
test -e /dev/fb0 || fail "/dev/fb0 does not exist."

log "Checking local photo cache."
photo_count="$(find "$PHOTOFRAME_LOCAL_PHOTO_DIR" -maxdepth 1 -type f -name '*.jpg' | wc -l)"
log "Local JPG count: $photo_count"

if [ "$photo_count" -lt "$PHOTOFRAME_MIN_PHOTO_COUNT" ]; then
    fail "Local photo count is below threshold: $photo_count < $PHOTOFRAME_MIN_PHOTO_COUNT"
fi

log "Checking Tailscale status."
if ! command -v tailscale >/dev/null 2>&1; then
    fail "tailscale command is missing."
fi

tailscale status > "$REPORT_DIR/tailscale-status.txt" 2>&1 || fail "tailscale status failed."

log "Checking reachability to Samba VM over Tailscale."
ping -c 2 -W 3 "$PHOTOFRAME_SAMBA_SERVER_TAILSCALE_IP" > "$REPORT_DIR/ping-samba.txt" 2>&1 || fail "Cannot ping Samba VM over Tailscale."

log "Checking slideshow process."
pgrep -af photoframe-slideshow > "$REPORT_DIR/photoframe-slideshow-process.txt" || fail "photoframe-slideshow process not found."
pgrep -a fbi > "$REPORT_DIR/fbi-process.txt" || log "WARNING: fbi process not found at this instant."

log "Collecting systemd status and recent logs."
systemctl status "mnt-rpi\\x2dphotos\\x2dmanaged.mount" --no-pager > "$REPORT_DIR/mount-status.txt" 2>&1 || true
systemctl status photoframe-sync.timer --no-pager > "$REPORT_DIR/sync-timer-status.txt" 2>&1 || true
systemctl status photoframe-sync.service --no-pager > "$REPORT_DIR/sync-service-status.txt" 2>&1 || true
systemctl status photoframe-slideshow.service --no-pager > "$REPORT_DIR/slideshow-status.txt" 2>&1 || true
journalctl -u photoframe-slideshow.service -n 100 --no-pager > "$REPORT_DIR/slideshow-journal.txt" 2>&1 || true
journalctl -u photoframe-sync.service -n 100 --no-pager > "$REPORT_DIR/sync-journal.txt" 2>&1 || true

log "Photoframe health check passed."
log "Report directory: $REPORT_DIR"
```

Make it executable:

```bash
sudo chmod +x /usr/local/bin/photoframe-healthcheck
```

Run it:

```bash
sudo /usr/local/bin/photoframe-healthcheck
```

---

## 7. Phone-Home Health Report Uploads

The Pi can upload health reports back to the Samba server.

Important design constraint: the Pi mounts `rpi-photos-managed` read-only. That is intentional and should not be changed.

For health reports, create a separate write-only or read-write Samba share (/etc/samba/smb.conf) on `photoframe-samba`, for example:

```text
rpi-health-reports
```

Recommended server-side path:

```text
/srv/rpi-photos/health-reports
```

Recommended Samba share:

```ini
[rpi-health-reports]
   path = /srv/rpi-photos/health-reports
   browseable = no
   read only = no
   valid users = photoframe-pi
   force group = photoframe
   create mask = 0660
   directory mask = 2770
```

Create the server directory on `photoframe-samba`:

```bash
sudo mkdir -p /srv/rpi-photos/health-reports
sudo chown root:photoframe /srv/rpi-photos/health-reports
sudo chmod 2770 /srv/rpi-photos/health-reports
sudo systemctl restart smbd
```

On the Pi, create a mount point:

```bash
sudo mkdir -p /mnt/rpi-health-reports
```

Create a systemd mount unit:

```bash
sudo nano '/etc/systemd/system/mnt-rpi\x2dhealth\x2dreports.mount'
```

Recommended unit:

```ini
[Unit]
Description=Mount photoframe health report Samba share
After=network-online.target tailscaled.service
Wants=network-online.target tailscaled.service

[Mount]
What=//100.83.250.28/rpi-health-reports
Where=/mnt/rpi-health-reports
Type=cifs
Options=credentials=/etc/photoframe/smb-credentials,vers=3.1.1,seal,rw,noserverino,iocharset=utf8

[Install]
WantedBy=multi-user.target
```

Enable the mount:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now mnt-rpi\x2dhealth\x2dreports.mount
```

Create the report upload script:

```bash
sudo nano /usr/local/bin/photoframe-upload-health-report
```

Recommended script:

```bash
#!/usr/bin/env bash
set -euo pipefail

CONFIG_FILE="/etc/photoframe/deploy.conf"

if [ -f "$CONFIG_FILE" ]; then
    # shellcheck source=/dev/null
    source "$CONFIG_FILE"
fi

PHOTOFRAME_LOG_ROOT="${PHOTOFRAME_LOG_ROOT:-/var/log/photoframe}"
REMOTE_REPORT_MOUNT="/mnt/rpi-health-reports"
HOSTNAME_VALUE="$(hostname)"
TIMESTAMP="$(date +%Y%m%d-%H%M%S)"
ARCHIVE="/tmp/${HOSTNAME_VALUE}-health-report-${TIMESTAMP}.tar.gz"

latest_report="$(find "$PHOTOFRAME_LOG_ROOT" -maxdepth 1 -type d -name 'healthcheck-*' | sort | tail -n 1)"

if [ -z "$latest_report" ]; then
    echo "No healthcheck report directory found."
    exit 1
fi

if ! mountpoint -q "$REMOTE_REPORT_MOUNT"; then
    echo "Health report mount is not active: $REMOTE_REPORT_MOUNT"
    exit 1
fi

tar -czf "$ARCHIVE" -C "$(dirname "$latest_report")" "$(basename "$latest_report")"
cp "$ARCHIVE" "$REMOTE_REPORT_MOUNT/"
rm -f "$ARCHIVE"

echo "Uploaded health report to $REMOTE_REPORT_MOUNT"
```

Make it executable:

```bash
sudo chmod +x /usr/local/bin/photoframe-upload-health-report
```

Test:

```bash
sudo /usr/local/bin/photoframe-healthcheck
sudo /usr/local/bin/photoframe-upload-health-report
```

On `photoframe-samba`, verify:

```bash
ls -lh /srv/rpi-photos/health-reports
```

---

## 8. Local Deployment Workflow

Use this when a new file has already been copied to `/tmp` on the Pi.

Example target file:

```text
/tmp/photoframe-slideshow.new
```

Deployment procedure:

```bash
sudo /usr/local/bin/photoframe-healthcheck

source /etc/photoframe/deploy.conf
RELEASE_ID="$(date +%Y%m%d-%H%M%S)"
BACKUP_DIR="$PHOTOFRAME_BACKUP_ROOT/$RELEASE_ID"

sudo mkdir -p "$BACKUP_DIR"

sudo cp -a /usr/local/bin/photoframe-slideshow "$BACKUP_DIR/"
sudo install -m 0755 /tmp/photoframe-slideshow.new /usr/local/bin/photoframe-slideshow
sudo systemctl restart photoframe-slideshow.service
sleep 5
sudo /usr/local/bin/photoframe-healthcheck
```

If the health check passes, the deployment is complete.

If the health check fails, roll back immediately.

---

## 9. Rollback Workflow

List available backups:

```bash
ls -lh /opt/photoframe/backups
```

Select the backup directory to restore, then run:

```bash
BACKUP_DIR="/opt/photoframe/backups/<release-id>"

sudo cp -a "$BACKUP_DIR/photoframe-slideshow" /usr/local/bin/photoframe-slideshow
sudo chmod +x /usr/local/bin/photoframe-slideshow
sudo systemctl restart photoframe-slideshow.service
sleep 5
sudo /usr/local/bin/photoframe-healthcheck
```

If other files were changed, restore those files from the same backup directory as needed.

---

## 10. Windows-to-Pi Deployment Example

From Windows PowerShell on `tzilacatzin`, copy a new slideshow script to the Pi:

```powershell
scp .\pi\usr\local\bin\photoframe-slideshow <username>@<tailscale-ip>:/tmp/photoframe-slideshow.new
```

Then SSH into the Pi:

```powershell
ssh <username>@<tailscale-ip>
```

Run the local deployment workflow from the previous section.

---

## 11. Safe Change Categories

### Safe for remote deployment

These changes are low risk when using backups, health checks, and rollback:

- Updating `photoframe-slideshow`.
- Updating `photoframe-sync`.
- Adding logging.
- Adding dry-run or check modes.
- Changing non-secret slideshow configuration.
- Adding simple fade-to-black behavior.

### Higher risk for remote deployment

These changes should be tested locally first if possible:

- Replacing `fbi` with another display engine.
- Adding video playback.
- Adding animated GIF playback.
- Changing the systemd mount behavior.
- Changing Tailscale state.
- Changing Wi-Fi profiles.
- Changing `/etc/photoframe/smb-credentials`.

### Avoid remotely unless a recovery plan exists

These changes can break remote access or the boot process:

- OS release upgrades.
- Kernel or bootloader changes.
- Filesystem resizing.
- Major package removals.
- Firewall changes affecting Tailscale or SSH.
- NetworkManager changes on the active connection.

---

## 12. Recommended Release Checklist

Before deployment:

```bash
sudo /usr/local/bin/photoframe-healthcheck
```

Deploy new file to `/tmp`.

Create backup under:

```text
/opt/photoframe/backups/YYYYMMDD-HHMMSS/
```

Install new file.

Restart affected service.

Run:

```bash
sudo /usr/local/bin/photoframe-healthcheck
```

If health check passes, optionally upload a health report:

```bash
sudo /usr/local/bin/photoframe-upload-health-report
```

If health check fails, roll back from the latest backup directory.

---

## 13. Summary

The safest remote deployment model for this project is:

```text
Git source of truth
→ copy candidate file to /tmp
→ run health check
→ back up current production file under /opt/photoframe/backups
→ install new file atomically
→ restart affected service
→ run health check again
→ upload health report to photoframe-samba
→ roll back if needed
```

This approach avoids direct production edits, keeps rollback simple, and gives the remote Pi a way to report diagnostic information back to the Samba server.
