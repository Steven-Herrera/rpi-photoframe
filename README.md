# Photoframe Infrastructure

This repository documents and reproduces a remotely managed Raspberry Pi digital photoframe system.

The system allows photos to be uploaded from a Windows laptop to a Samba server VM running inside a Proxmox HA cluster. The Samba VM downscales uploaded images to 800x480 JPEG files. A Raspberry Pi Zero 2 W connects over Tailscale, mounts the processed Samba share with SMB encryption, syncs the processed images into a local cache, and displays them endlessly on an 800x480 HDMI LCD.

This repository is designed to be safe for a public GitHub repository. It intentionally excludes secrets, passwords, Tailscale auth keys, Raspberry Pi Connect tokens, Wi-Fi passwords, private SSH keys, and full disk images.

## Repository layout

```text
photoframe-infra/
├── README.md
├── docs/
│   ├── 00-overview.md
│   ├── 01-architecture.md
│   ├── 02-proxmox-ha-and-replication.md
│   ├── 03-samba-server.md
│   ├── 04-tailscale-access-control.md
│   ├── 05-raspberry-pi-client.md
│   ├── 06-windows-client.md
│   ├── 07-test-plan-and-results.md
│   ├── 08-operations-runbook.md
│   ├── 09-backup-and-restore.md
│   └── 10-known-issues.md
├── pi/
│   ├── etc/
│   │   ├── photoframe/
│   │   │   └── slideshow.conf.example
│   │   └── systemd/system/
│   │       ├── mnt-rpi\x2dphotos\x2dmanaged.mount
│   │       ├── photoframe-sync.service
│   │       ├── photoframe-sync.timer
│   │       └── photoframe-slideshow.service
│   └── usr/local/bin/
│       ├── photoframe-sync
│       └── photoframe-slideshow
├── samba-vm/
│   ├── etc/samba/smb.conf
│   ├── etc/systemd/system/
│   │   ├── photoframe-ingest.service
│   │   └── photoframe-ingest.timer
│   └── usr/local/bin/
│       └── photoframe-ingest
├── tailscale/
│   └── policy.hujson
├── proxmox/
│   ├── vm-500-notes.md
│   ├── ha-status-example.txt
│   └── replication-status-example.txt
├── backups/
│   └── backup-index.md
└── secrets/
    └── README.md
```

## Start here

Read the documents in order:

1. [`docs/00-overview.md`](docs/00-overview.md)
2. [`docs/01-architecture.md`](docs/01-architecture.md)
3. [`docs/02-proxmox-ha-and-replication.md`](docs/02-proxmox-ha-and-replication.md)
4. [`docs/03-samba-server.md`](docs/03-samba-server.md)
5. [`docs/04-tailscale-access-control.md`](docs/04-tailscale-access-control.md)
6. [`docs/05-raspberry-pi-client.md`](docs/05-raspberry-pi-client.md)
7. [`docs/06-windows-client.md`](docs/06-windows-client.md)
8. [`docs/07-test-plan-and-results.md`](docs/07-test-plan-and-results.md)
9. [`docs/08-operations-runbook.md`](docs/08-operations-runbook.md)
10. [`docs/09-backup-and-restore.md`](docs/09-backup-and-restore.md)
11. [`docs/10-known-issues.md`](docs/10-known-issues.md)

## Sanitization policy

This repository intentionally uses placeholders for sensitive values:

```text
<TAILSCALE_TAILNET>
<TAILSCALE_USER_OR_ADMIN>
<SAMBA_PASSWORD_FOR_TZILACATZIN>
<SAMBA_PASSWORD_FOR_PHOTOFRAME_PI>
<TEXAS_WIFI_SSID>
<TEXAS_WIFI_PASSWORD>
<PHONE_HOTSPOT_SSID>
<PHONE_HOTSPOT_PASSWORD>
```

Do not commit real secrets.

