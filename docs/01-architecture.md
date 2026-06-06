# 01. Architecture

## High-level architecture

```text
+-------------------------+
| Windows laptop          |
|                         |
|                         |
| Uploads photos via SMB  |
+-----------+-------------+
            |
            | Tailscale + SMB encryption
            v
+-----------+-------------+
| Samba VM                 |
| photoframe-samba         |
| Ubuntu Server            |
| Proxmox HA VM 500        |
|                          |
| /srv/rpi-photos/incoming |
| /srv/rpi-photos/managed  |
| /srv/rpi-photos/rejected |
+-----------+-------------+
            |
            | Tailscale + SMB encryption
            v
+-----------+-------------+
| Raspberry Pi             |
| photoframe               |
| Raspberry Pi OS Lite     |
|                          |
| /mnt/rpi-photos-managed  |
| /var/lib/photoframe/photos
| /dev/fb0 LCD slideshow   |
+-------------------------+
```

## Why the Pi uses a local cache

The Pi does not display directly from the remote Samba share. Instead, it mounts the processed share read-only and periodically synchronizes images into a local cache.

Benefits:

1. The slideshow keeps running if the network drops.
2. The slideshow keeps running if the Samba VM reboots or migrates.
3. The Pi reads from local storage while displaying images.
4. Server deletions can be propagated with `rsync --delete`.

The local cache directory is:

```text
/var/lib/photoframe/photos
```

## Image processing model

Original uploads are not retained. The Samba VM stores only processed display-size JPEG files.

Incoming upload path:

```text
/srv/rpi-photos/incoming
```

Processed image path:

```text
/srv/rpi-photos/managed
```

Rejected file path:

```text
/srv/rpi-photos/rejected
```

The ingestion script converts accepted image files into exact 800x480 JPEGs using ImageMagick.

## Upload order

The project uses ingestion-time ordering. Each processed file receives a timestamp prefix:

```text
YYYYMMDD-HHMMSS_original_name.jpg
```

The Pi slideshow sorts filenames lexicographically, so timestamp prefixes produce ingestion order.

## Security architecture

The security model has several layers.

### Tailscale layer

Tailscale restricts private network reachability. The Samba VM and Raspberry Pi are tagged devices.

### Samba layer

Samba requires:

```text
server min protocol = SMB3
smb encrypt = required
server signing = mandatory
```

### Linux firewall layer

The Samba VM uses UFW and allows incoming SSH and SMB only on `tailscale0`.

```text
445/tcp on tailscale0
22/tcp on tailscale0
```

### Account layer

| Account | Use | Permission |
|---|---|---|
| `primary-laptop` | Windows upload/admin | Read/write |
| `photoframe-pi` | Raspberry Pi sync | Read-only |

## HA architecture

The Samba VM runs as Proxmox VM `500`.

- Initial host: `proxmox-node-a`.
- HA resource: `vm:500`.
- Storage: local ZFS storage `local-zfs` backed by `rpool/data`.
- Replication interval: every 5 minutes.
- Replication targets: the other two Proxmox nodes.

Expected recovery-point objective: up to approximately 5 minutes of data loss during a node failure, because ZFS replication is periodic rather than synchronous.

