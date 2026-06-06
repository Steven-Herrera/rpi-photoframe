# 03. Samba Server VM

## Purpose

The Samba VM is the central photo intake and processing server.

It provides three SMB shares:

| Share | Path | Purpose | Access |
|---|---|---|---|
| `rpi-photos` | `/srv/rpi-photos/incoming` | Windows upload inbox | `proxmox-node-a` read/write |
| `rpi-photos-managed` | `/srv/rpi-photos/managed` | Processed images for Pi | `photoframe-pi` read-only |
| `rpi-photos-admin` | `/srv/rpi-photos/managed` | Admin deletion of processed images | `primary-laptop` read/write |

## Required packages

Install on the Ubuntu Server VM:

```bash
sudo apt update
sudo apt install -y samba imagemagick inotify-tools rsync acl file ufw
```

On this system, ImageMagick exposes the command as `convert`, not `magick`.

Confirm:

```bash
which convert
convert -version
```

## Users and group

Create a shared group:

```bash
sudo groupadd photoframe
```

Create the Windows Samba user:

```bash
sudo useradd -M -s /usr/sbin/nologin -G photoframe primary-laptop
sudo smbpasswd -a primary-laptop
sudo smbpasswd -e primary-laptop
```

Create the Pi Samba user:

```bash
sudo useradd -M -s /usr/sbin/nologin -G photoframe photoframe-pi
sudo smbpasswd -a photoframe-pi
sudo smbpasswd -e photoframe-pi
```

Do not commit Samba passwords to Git.

## Directory layout

```bash
sudo mkdir -p /srv/rpi-photos/incoming
sudo mkdir -p /srv/rpi-photos/managed
sudo mkdir -p /srv/rpi-photos/rejected
sudo chown -R root:photoframe /srv/rpi-photos
sudo chmod -R 2775 /srv/rpi-photos
```

Expected ownership:

```text
root photoframe
```

## Samba configuration

The production Samba config is stored in:

```text
samba-vm/etc/samba/smb.conf
```

Install it to:

```text
/etc/samba/smb.conf
```

Validate:

```bash
testparm
```

Restart:

```bash
sudo systemctl restart smbd
sudo systemctl status smbd --no-pager
```

## Image ingestion script

The ingestion script is stored in:

```text
samba-vm/usr/local/bin/photoframe-ingest
```

Install it to:

```text
/usr/local/bin/photoframe-ingest
```

Make executable:

```bash
sudo chmod +x /usr/local/bin/photoframe-ingest
```

Manual run:

```bash
sudo /usr/local/bin/photoframe-ingest
```

The script:

1. Scans `/srv/rpi-photos/incoming`.
2. Ignores hidden files.
3. Ignores common temporary upload files.
4. Accepts common image MIME types.
5. Moves unsupported files to `/srv/rpi-photos/rejected`.
6. Converts accepted images to exact 800x480 JPEG.
7. Writes timestamp-prefixed files to `/srv/rpi-photos/managed`.
8. Deletes the original upload after successful processing.

## Ingestion timer

Install:

```text
samba-vm/etc/systemd/system/photoframe-ingest.service
samba-vm/etc/systemd/system/photoframe-ingest.timer
```

Enable:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now photoframe-ingest.timer
```

Check:

```bash
systemctl status photoframe-ingest.timer --no-pager
systemctl status photoframe-ingest.service --no-pager
```

`photoframe-ingest.service` is a oneshot service. It is normal for it to show `inactive (dead)` after a successful run.

## Firewall

UFW is configured to permit SMB and SSH only on the Tailscale interface.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow in on tailscale0 to any port 445 proto tcp
sudo ufw allow in on tailscale0 to any port 22 proto tcp
sudo ufw enable
sudo ufw status verbose
```

Expected:

```text
445/tcp on tailscale0 ALLOW IN
22/tcp on tailscale0  ALLOW IN
```

After this, SSH to the LAN IP may fail by design. Use the Tailscale IP.

## Verification

Check Samba encryption:

```bash
sudo smbstatus
```

Expected clients:

```text
photoframe-pi from 100.x.x.x with AES-128-GCM
primary-laptop from 100.x.x.x with AES-128-GCM
```

