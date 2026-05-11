# 07. Test Plan and Results

## Purpose

This document describes the tests used to validate the photoframe system.

## Test 1: Windows upload to Samba

### Steps

1. Open File Explorer on Windows.
2. Browse to:

```text
\\photoframe-samba\rpi-photos
```
or
```text
\\<tailscale-ip>\rpi-photos
```

3. Upload a JPEG image.
4. On `photoframe-samba`, check:

```bash
ls -lh /srv/rpi-photos/incoming
```

### Expected result

The uploaded file appears in `/srv/rpi-photos/incoming` and is owned by the Samba upload user and group `photoframe`.

### Result

Passed.

## Test 2: VM image ingestion and downscaling

### Steps

Run manually or wait for timer:

```bash
sudo /usr/local/bin/photoframe-ingest
```

Check:

```bash
ls -lh /srv/rpi-photos/incoming
ls -lh /srv/rpi-photos/managed
file /srv/rpi-photos/managed/*.jpg
```

### Expected result

- Incoming folder becomes empty.
- Managed folder contains timestamp-prefixed JPEG.
- JPEG is exactly 800x480.

### Result

Passed.

## Test 3: Pi mount and sync

### Steps

On the Pi:

```bash
ls -lh /mnt/rpi-photos-managed
sudo systemctl start photoframe-sync.service
ls -lh /var/lib/photoframe/photos
```

### Expected result

Processed images appear in both the mounted folder and local cache.

### Result

Passed.

## Test 4: Manual slideshow

### Steps

On the Pi:

```bash
sudo /usr/local/bin/photoframe-slideshow
```

### Expected result

Images appear on the LCD.

### Result

Passed.

## Test 5: Slideshow systemd service

### Steps

```bash
sudo systemctl enable --now photoframe-slideshow.service
systemctl status photoframe-slideshow.service --no-pager
pgrep -a fbi
```

### Expected result

- Slideshow service is active.
- One `fbi` process runs.
- Images cycle at configured interval.

### Result

Passed after improving the slideshow script to avoid rapidly spawning multiple `fbi` processes.

## Test 6: Deletion propagation

### Steps

1. Delete a processed image from:

```text
\\photoframe-samba\rpi-photos-admin
```

2. On the Pi:

```bash
sudo systemctl start photoframe-sync.service
ls -lh /var/lib/photoframe/photos
```

### Expected result

The deleted image disappears from the Pi cache and slideshow.

### Result

Passed.

## Test 7: Controlled Samba VM reboot

### Steps

On `photoframe-samba`:

```bash
sudo reboot
```

After reboot:

```bash
tailscale ip -4
systemctl status smbd --no-pager
systemctl status photoframe-ingest.timer --no-pager
sudo smbstatus
```

On the Pi:

```bash
systemctl status mnt-rpi\x2dphotos\x2dmanaged.mount --no-pager
systemctl status photoframe-sync.timer --no-pager
systemctl status photoframe-slideshow.service --no-pager
ls -lh /var/lib/photoframe/photos
```

### Expected result

The VM returns, services restart, SMB reconnects over Tailscale, and slideshow continues from local cache.

### Result

Passed.

## Test 8: Controlled Proxmox HA migration

### Steps

1. Confirm replication:

```bash
pvesr status
ha-manager status
```

2. Use Proxmox GUI to migrate VM 500 to another node.
3. Check:

```bash
ha-manager status
pvesr status
```

4. Check Pi:

```bash
ls -lh /mnt/rpi-photos-managed
ls -lh /var/lib/photoframe/photos
systemctl status photoframe-slideshow.service --no-pager
```

### Expected result

VM moves to target node, replication reverses, Pi slideshow continues.

### Result

Passed.

## Test 9: Post-migration upload

### Steps

Upload a new photo after VM migration.

### Expected result

Photo is processed, synced, and displayed.

### Result

Passed.

## Test 10: iPhone hotspot fallback

### Steps

On Pi:

```bash
sudo nmcli connection up "iphone-hotspot"
nmcli connection show --active
ip addr show wlan0
ping -c 4 1.1.1.1
tailscale status
rpi-connect status
```

### Expected result

Pi connects to hotspot, receives IP address, has internet, and remains reachable through Tailscale and Raspberry Pi Connect.

### Result

Passed.

## Test 11: Restore-tested full microSD backup

### Steps

1. Create image with Win32 Disk Imager.
2. Flash image to spare microSD using Raspberry Pi Imager.
3. Boot Pi from spare card.
4. Validate Wi-Fi, Tailscale, Raspberry Pi Connect, SMB mount, sync, slideshow, deletion propagation, reboot, and hotspot fallback.

### Expected result

Spare card behaves like the original.

### Result

Passed, even though Win32 Disk Imager verification failed repeatedly. The image was validated by restore-and-boot testing.

