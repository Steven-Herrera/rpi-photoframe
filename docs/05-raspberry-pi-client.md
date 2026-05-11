# 05. Raspberry Pi Client

## Purpose

The Raspberry Pi is the display appliance. It:

1. Connects to Wi-Fi.
2. Joins Tailscale.
3. Mounts the processed Samba share read-only.
4. Syncs processed images into a local cache.
5. Displays the local images on an HDMI LCD.

## Hardware

- Raspberry Pi Zero 2 W.
- 7-inch 800x480 HDMI LCD.
- 16 GB microSD.

## OS

- Raspberry Pi OS Lite 32-bit.
- Raspbian GNU/Linux 13 Trixie in the validated system.

## Packages

```bash
sudo apt update
sudo apt install -y cifs-utils rsync fbi
```

## Directories

```bash
sudo mkdir -p /mnt/rpi-photos-managed
sudo mkdir -p /var/lib/photoframe/photos
sudo mkdir -p /etc/photoframe
```

## SMB credentials

Create:

```text
/etc/photoframe/smb-credentials
```

Contents:

```text
username=photoframe-pi
password=<SAMBA_PASSWORD_FOR_PHOTOFRAME_PI>
```

Secure:

```bash
sudo chmod 600 /etc/photoframe/smb-credentials
```

Do not commit this file to Git.

## Persistent SMB mount

The systemd mount unit is stored in:

```text
pi/etc/systemd/system/mnt-rpi\x2dphotos\x2dmanaged.mount
```

It mounts:

```text
//100.83.250.28/rpi-photos-managed
```

to:

```text
/mnt/rpi-photos-managed
```

The mount uses:

```text
vers=3.1.1
seal
ro
```

`seal` enables SMB encryption on the client side.

Enable:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now mnt-rpi\x2dphotos\x2dmanaged.mount
```

Check:

```bash
systemctl status mnt-rpi\x2dphotos\x2dmanaged.mount --no-pager
mount | grep rpi-photos
```

Expected mount contains:

```text
addr=100.83.250.28
seal
ro
```

## Sync script

Script path:

```text
/usr/local/bin/photoframe-sync
```

Repository copy:

```text
pi/usr/local/bin/photoframe-sync
```

The script synchronizes from:

```text
/mnt/rpi-photos-managed/
```

to:

```text
/var/lib/photoframe/photos/
```

It uses `rsync --delete`, so removed server photos disappear from the Pi cache.

Manual run:

```bash
sudo /usr/local/bin/photoframe-sync
```

## Sync service and timer

Install:

```text
pi/etc/systemd/system/photoframe-sync.service
pi/etc/systemd/system/photoframe-sync.timer
```

Enable:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now photoframe-sync.timer
```

Check:

```bash
systemctl status photoframe-sync.timer --no-pager
systemctl status photoframe-sync.service --no-pager
```

`photoframe-sync.service` is a oneshot service. It is normal for it to show `inactive (dead)` after a successful sync.

## Slideshow configuration

Config file:

```text
/etc/photoframe/slideshow.conf
```

Example:

```bash
PHOTO_DIR="/var/lib/photoframe/photos"
INTERVAL_SECONDS=30
FRAMEBUFFER="/dev/fb0"
```

## Slideshow script

Script path:

```text
/usr/local/bin/photoframe-slideshow
```

Repository copy:

```text
pi/usr/local/bin/photoframe-slideshow
```

The script:

1. Reads images from `/var/lib/photoframe/photos`.
2. Sorts them by filename.
3. Displays one image at a time using `fbi`.
4. Sleeps for `INTERVAL_SECONDS`.
5. Kills old `fbi` processes before showing the next image.
6. Loops forever.

## Slideshow service

Install:

```text
pi/etc/systemd/system/photoframe-slideshow.service
```

Enable:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now photoframe-slideshow.service
```

Check:

```bash
systemctl status photoframe-slideshow.service --no-pager
pgrep -a fbi
pgrep -af photoframe-slideshow
```

Expected:

```text
One bash slideshow process.
One fbi process.
One sleep process.
```

## Wi-Fi profiles

The validated Pi has multiple Wi-Fi profiles:

- Current local Wi-Fi.
- Destination Wi-Fi.
- iPhone hotspot fallback.

Create an offline Wi-Fi profile:

```bash
sudo nmcli connection add type wifi ifname wlan0 con-name "texas-apt-wifi" ssid "<TEXAS_WIFI_SSID>"
sudo nmcli connection modify "texas-apt-wifi" wifi-sec.key-mgmt wpa-psk
sudo nmcli connection modify "texas-apt-wifi" wifi-sec.psk "<TEXAS_WIFI_PASSWORD>"
sudo nmcli connection modify "texas-apt-wifi" connection.autoconnect yes
```

Create a hotspot fallback:

```bash
sudo nmcli connection add type wifi ifname wlan0 con-name "iphone-hotspot" ssid "<PHONE_HOTSPOT_SSID>"
sudo nmcli connection modify "iphone-hotspot" wifi-sec.key-mgmt wpa-psk
sudo nmcli connection modify "iphone-hotspot" wifi-sec.psk "<PHONE_HOTSPOT_PASSWORD>"
sudo nmcli connection modify "iphone-hotspot" connection.autoconnect yes
```

Set priorities:

```bash
sudo nmcli connection modify "texas-apt-wifi" connection.autoconnect-priority 20
sudo nmcli connection modify "iphone-hotspot" connection.autoconnect-priority 10
```

Test hotspot:

```bash
sudo nmcli connection up "iphone-hotspot"
nmcli connection show --active
ip addr show wlan0
ping -c 4 1.1.1.1
tailscale status
rpi-connect status
```

Return to normal Wi-Fi:

```bash
sudo nmcli connection up "<CURRENT_WIFI_CONNECTION_NAME>"
```

