# 08. Operations Runbook

## Purpose

This runbook contains routine operational commands and recovery procedures.

## Raspberry Pi operations

### Check status

```bash
systemctl status mnt-rpi\x2dphotos\x2dmanaged.mount --no-pager
systemctl status photoframe-sync.timer --no-pager
systemctl status photoframe-sync.service --no-pager
systemctl status photoframe-slideshow.service --no-pager
tailscale status
rpi-connect status
```

### Restart SMB mount and sync

```bash
sudo systemctl restart mnt-rpi\x2dphotos\x2dmanaged.mount
sudo systemctl start photoframe-sync.service
```

### Restart slideshow

```bash
sudo systemctl restart photoframe-slideshow.service
```

### Stop slideshow and clear screen

```bash
sudo systemctl stop photoframe-slideshow.service
sudo pkill -9 fbi
sudo dd if=/dev/zero of=/dev/fb0 bs=768K count=1
```

The `dd` command may report `No space left on device`. That is expected because `/dev/fb0` is a fixed-size framebuffer device.

### View local photos

```bash
ls -lh /var/lib/photoframe/photos
```

### Force photo sync

```bash
sudo systemctl start photoframe-sync.service
```

### Test hotspot fallback

```bash
sudo nmcli connection up "iphone-hotspot"
nmcli connection show --active
ping -c 4 1.1.1.1
tailscale status
```

Return to normal Wi-Fi:

```bash
sudo nmcli connection up "<CURRENT_WIFI_CONNECTION_NAME>"
```

## Samba VM operations

### Check status

```bash
systemctl status smbd --no-pager
systemctl status photoframe-ingest.timer --no-pager
systemctl status photoframe-ingest.service --no-pager
tailscale ip -4
sudo smbstatus
sudo ufw status verbose
```

### Restart Samba

```bash
sudo systemctl restart smbd
```

### Manually process uploads

```bash
sudo /usr/local/bin/photoframe-ingest
```

### Check photo directories

```bash
ls -lh /srv/rpi-photos/incoming
ls -lh /srv/rpi-photos/managed
ls -lh /srv/rpi-photos/rejected
```

### Check Samba config

```bash
testparm
```

### Expected Samba VM Tailscale IP

```text
100.83.250.28
```

## Windows operations

### Upload photos

```text
\\photoframe-samba\rpi-photos
```

or:

```text
\\100.83.250.28\rpi-photos
```

### Delete processed photos

```text
\\photoframe-samba\rpi-photos-admin
```

or:

```text
\\100.83.250.28\rpi-photos-admin
```

### Clear stale SMB sessions

```powershell
net use
net use * /delete
```

### Test SMB reachability

```powershell
tailscale status
Test-NetConnection 100.83.250.28 -Port 445
```

If a separate VPN is active and this fails, disable the VPN or configure split tunneling.

## Proxmox operations

### Check HA and replication

```bash
ha-manager status
ha-manager config
pvesr status
```

Healthy expectations:

```text
quorum OK
service vm:500 (<node>, started)
FailCount 0
State OK
```

### Controlled migration

Use Proxmox GUI:

```text
Node hosting VM 500
-> VM 500 photoframe-samba
-> More
-> Migrate
-> Target node
```

After migration:

```bash
ha-manager status
pvesr status
```

## Common problem: SSH to Samba VM LAN IP fails

This is expected after UFW hardening. Use the Tailscale IP:

```bash
ssh <username>@<tailscale-ip>
```

LAN SSH is blocked by UFW because SSH is allowed only on `tailscale0`.

