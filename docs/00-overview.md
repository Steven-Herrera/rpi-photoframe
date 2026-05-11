# 00. Project Overview

## Purpose

This project creates a remotely managed digital photoframe using:

- A Raspberry Pi Zero 2 W.
- A 7-inch 800x480 HDMI LCD screen.
- Raspberry Pi OS Lite 32-bit.
- A Proxmox HA cluster.
- A Samba server VM.
- Tailscale for private connectivity.
- SMB encryption for file-transfer encryption at the Samba layer.
- A Windows laptop for photo upload and management.

The system allows a user to upload images from a Windows laptop into a Samba share. The Samba VM converts the uploaded images into 800x480 JPEG files. The Raspberry Pi synchronizes the processed images into a local directory and displays them as an endless slideshow.

## Core design goals

1. Photos are uploaded from a Windows laptop.
2. Photos are stored and processed on a Samba VM.
3. The Samba VM runs in a Proxmox HA cluster.
4. The Raspberry Pi syncs photos locally instead of displaying directly from the network share.
5. The slideshow survives temporary network or Samba outages.
6. Network transport uses Tailscale.
7. SMB sessions require Samba encryption.
8. The Raspberry Pi account is read-only against the processed photo share.
9. The Windows account can upload and administratively delete processed images.
10. The setup is documented and reproducible.

## Hardware inventory

| Role | Device |
|---|---|
| Digital frame client | Raspberry Pi Zero 2 W |
| Display | 7-inch HDMI IPS LCD, 800x480 |
| Pi storage | 16 GB microSD card |
| Management laptop | Windows 11 Home laptop |
| Proxmox node | `xochiquetzal` |
| Proxmox node | `quetzalcoatl` |
| Proxmox node | `pikachu` |
| External backup storage | 2 TB external SSD |

## Software inventory

| Component | Software |
|---|---|
| Raspberry Pi OS | Raspberry Pi OS Lite 32-bit / Raspbian GNU/Linux 13 Trixie |
| Pi remote access | Raspberry Pi Connect remote shell |
| Private network | Tailscale |
| File sharing | Samba |
| SMB client on Pi | CIFS utilities |
| Photo display | `fbi` framebuffer image viewer |
| Photo synchronization | `rsync` |
| VM OS | Ubuntu Server |
| VM image processing | ImageMagick `convert` |
| HA host | Proxmox VE cluster |
| VM storage | ZFS-backed Proxmox storage with replication |

## Important hostnames and names

The following names are used throughout the documentation. Replace them if reproducing in a different environment.

| Name | Meaning |
|---|---|
| `photoframe` | Raspberry Pi hostname |
| `photoframe-samba` | Samba VM hostname |
| `tzilacatzin` | Windows management laptop |
| `teteoh` | Proxmox datacenter name |
| `xochiquetzal` | Proxmox node |
| `quetzalcoatl` | Proxmox node and initial VM host |
| `pikachu` | Proxmox node |
| `rpi-photos` | Windows upload share |
| `rpi-photos-managed` | Pi read-only processed-image share |
| `rpi-photos-admin` | Windows admin share for deleting processed images |

## Data flow

```text
Windows laptop
  -> \\photoframe-samba\rpi-photos
  -> /srv/rpi-photos/incoming on Samba VM
  -> photoframe-ingest service/timer
  -> /srv/rpi-photos/managed on Samba VM
  -> //100.83.250.28/rpi-photos-managed mounted on Pi
  -> /mnt/rpi-photos-managed on Pi
  -> photoframe-sync service/timer
  -> /var/lib/photoframe/photos on Pi
  -> photoframe-slideshow service
  -> /dev/fb0
  -> 800x480 HDMI LCD
```

## Final verified behavior

The implementation was validated end to end:

- Windows uploads worked.
- Samba authentication worked.
- Samba encryption was active.
- Tailscale transport was used.
- The Samba VM downscaled images to 800x480.
- The Pi mounted the processed share read-only.
- The Pi synced images locally.
- Deleted server images disappeared from the Pi.
- The slideshow continued through VM migration and reboot tests.
- Proxmox HA and ZFS replication were tested.
- A restore-tested full microSD backup was created.
- A configuration backup and restore kit were created.

