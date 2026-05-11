# 09. Backup and Restore

## Purpose

This project uses a three-layer backup strategy.

| Backup | Purpose |
|---|---|
| Option A: Full microSD image | Complete disaster recovery |
| Option B: Config tarball | Small auditable backup of custom Pi configuration |
| Option C: Restore kit | Reproducible rebuild procedure |

## Backup Option A: Full restore-tested microSD image

### What it is

A complete raw image of the Raspberry Pi microSD card.

### Protects against

- Total microSD card failure.
- Broken OS state.
- Failed package upgrades.
- Accidental destructive system changes.
- Need to restore the Pi exactly as it existed at backup time.

### Does not protect against

- Secret exposure if stored insecurely.
- The need for physical access to replace or reflash the card.
- Future configuration changes made after the image was created.

### Creation method used

1. Shut down the Pi cleanly.
2. Remove the microSD card.
3. Use Win32 Disk Imager on Windows to read the card into an image file.
4. Store the image on an external SSD.
5. Flash the image to a spare microSD card using Raspberry Pi Imager.
6. Boot the Pi from the spare card.
7. Validate all services.

### Important validation detail

Win32 Disk Imager verification failed repeatedly at the same sector. The image was not trusted based on Win32 Disk Imager verification. It was instead validated by a restore test:

- The image was flashed to a spare same-model microSD card.
- The Pi booted successfully from the spare card.
- Wi-Fi worked.
- Tailscale worked.
- Raspberry Pi Connect worked.
- SMB mount worked.
- Sync worked.
- Slideshow worked.
- Upload and deletion tests worked.
- Reboot worked.
- iPhone hotspot fallback worked.

Because the image was restored and the restored card passed operational testing, the image was labeled restore-tested.

### Recommended image filename

```text
rpi-backup-2026-05-10-restore-tested.img
```

### Security warning

The image contains secrets:

- Wi-Fi credentials.
- Tailscale identity.
- Raspberry Pi Connect state.
- SMB read-only credential.
- SSH host keys.
- Local shell history may exist.

Store it securely.

Do not commit full images to Git.

## Backup Option B: Configuration tarball

### What it is

A small file-level backup of custom Pi configuration, scripts, and service units.

### Protects against

- Accidental deletion of custom scripts.
- Broken systemd service files.
- Broken slideshow configuration.
- Need to inspect or remotely repair the Pi.

### Does not protect against

- Total SD card failure by itself.
- Missing secrets unless stored separately.
- A completely unbootable Pi.

### Files included

```text
/etc/photoframe/slideshow.conf
/etc/systemd/system/mnt-rpi\x2dphotos\x2dmanaged.mount
/etc/systemd/system/photoframe-sync.service
/etc/systemd/system/photoframe-sync.timer
/etc/systemd/system/photoframe-slideshow.service
/usr/local/bin/photoframe-sync
/usr/local/bin/photoframe-slideshow
```

Additional inventory files:

```text
package-selections.txt
photoframe-systemd-units.txt
rpi-related-systemd-units.txt
networkmanager-connections-summary.txt
tailscale-status.txt
rpi-connect-status.txt
README-restore.txt
```

### Not included

```text
/etc/photoframe/smb-credentials
```

The SMB credential is stored separately in a password manager.

### Command used

```bash
cd ~/photoframe-backup
tar -czf photoframe-pi-config-2026-05-10.tar.gz pi-config
```

## Backup Option C: Restore kit

### What it is

A reproducible restore bundle containing the config backup plus a restore script.

### Protects against

- Forgetting manual steps.
- Needing to recreate the Pi client from a fresh OS.
- Configuration drift.
- Needing a documented remote repair workflow.

### Does not protect against

- A Pi that cannot boot.
- Network loss.
- Missing secrets.

### Contents

```text
pi-config/
restore-scripts/restore-photoframe-pi.sh
```

### Command used

```bash
cd ~/photoframe-backup
tar -czf photoframe-pi-restore-kit-2026-05-10.tar.gz pi-config restore-scripts
```

### Restore overview

1. Install Raspberry Pi OS Lite.
2. Connect the Pi to Wi-Fi.
3. Install Tailscale.
4. Join Tailscale with `tag:photoframe-client`.
5. Install/sign into Raspberry Pi Connect if desired.
6. Copy the restore kit to the Pi.
7. Extract the restore kit.
8. Run `restore-scripts/restore-photoframe-pi.sh`.
9. Recreate `/etc/photoframe/smb-credentials` from the password manager.
10. Start and verify services.

## Backup storage layout

Recommended external SSD layout:

```text
D:\Backups\photoframe\
├── pi-full-images\
│   └── rpi-backup-2026-05-10-restore-tested.img
├── pi-config\
│   └── photoframe-pi-config-2026-05-10.tar.gz
└── pi-restore-kit\
    ├── photoframe-pi-restore-kit-2026-05-10.tar.gz
    └── README-restore-photoframe-pi.txt
```

## Important warning about cloned cards

Do not run the original card and cloned card at the same time. They contain the same Tailscale identity and Raspberry Pi Connect state.

## photoframe-samba VM Backup and Restore Guide

This document explains how the `photoframe-samba` virtual machine is backed up and how to restore it from a Proxmox backup archive.

This guide is sanitized for public documentation. It does not include private IP addresses, passwords, Tailscale auth keys, or personal account identifiers.

---

## 1. Purpose

The `photoframe-samba` VM hosts the Samba file shares used by the Raspberry Pi photoframe project.

It is responsible for:

- Accepting photo uploads from the Windows client.
- Downscaling uploaded images to `800x480`.
- Serving processed images to the Raspberry Pi over encrypted SMB.
- Running Tailscale for private network access.
- Participating in Proxmox HA with ZFS replication.

Because this VM is central to the photo delivery pipeline, it should be backed up regularly.

---

## 2. Backup Strategy

This project uses three VM protection layers:

| Layer | Mechanism | Purpose |
|---|---|---|
| 1 | Proxmox snapshot | Short-term rollback before risky changes |
| 2 | Scheduled Proxmox backup | Routine VM recovery point |
| 3 | Offline copied backup archive | Disaster recovery outside the Proxmox cluster |

---

## 3. Snapshot Versus Backup

### Snapshot

A snapshot is useful before making changes such as:

- Editing Samba configuration.
- Editing firewall rules.
- Editing image ingestion scripts.
- Installing or upgrading packages.

Snapshots are fast and convenient, but they are not a substitute for backups.

Snapshots do **not** protect well against:

- Proxmox node disk failure.
- ZFS pool loss.
- Accidental deletion of the VM and snapshots.
- Loss of the Proxmox cluster.

### Proxmox Backup

A Proxmox backup creates a restorable VM archive, usually with a filename similar to:

```text
vzdump-qemu-<VMID>-YYYY_MM_DD-HH_MM_SS.vma.zst
```
This is the preferred backup format for Proxmox VMs.

It includes the VM disk data and VM metadata in a format Proxmox can restore.

## 4. Current Backup Policy

The photoframe-samba VM is backed up using Proxmox local backup storage.

Example policy:
    VM: photoframe-samba
    VM ID: 500
    Backup mode: snapshot
    Compression: zstd
    Schedule: Sundays at 01:00
    Retention: keep last 2
    Storage: local
    Notification: not configured
    Notes template: {{cluster}} - {{node}} - {{guestname}} ({{vmid}})

## 5. Manual Backup Command

To create a manual backup from a Proxmox node, run:
```bash
vzdump 500 \
  --mode snapshot \
  --compress zstd \
  --storage local \
  --notes-template 'photoframe-samba manual offline backup'
```

A successful backup should end with output similar to:
```bash
INFO: Finished Backup of VM 500
INFO: Backup job finished successfully
```

## 6. Locate Backup Files

Backups stored on Proxmox local storage are commonly found under:

```bash
/var/lib/vz/dump
```
List backup files for VM 500:
```bash
ls -lh /var/lib/vz/dump | grep 500
```
A backup usually produces three files:
```bash
vzdump-qemu-500-YYYY_MM_DD-HH_MM_SS.log
vzdump-qemu-500-YYYY_MM_DD-HH_MM_SS.vma.zst
vzdump-qemu-500-YYYY_MM_DD-HH_MM_SS.vma.zst.notes
```
The important restore file is:
```bash
vzdump-qemu-500-YYYY_MM_DD-HH_MM_SS.vma.zst
```
The .log and .notes files should also be preserved for documentation and audit purposes.

## 7. Copy Backup to Offline Storage

The backup archive should be copied to external storage, such as an external SSD.

Example destination on a Windows backup drive:

```text
D:\Backups\photoframe\samba-vm\
```
From Windows PowerShell:
```powershell
scp root@<PROXMOX_NODE_IP>:/var/lib/vz/dump/vzdump-qemu-500-YYYY_MM_DD-HH_MM_SS.vma.zst D:\Backups\photoframe\samba-vm\
scp root@<PROXMOX_NODE_IP>:/var/lib/vz/dump/vzdump-qemu-500-YYYY_MM_DD-HH_MM_SS.log D:\Backups\photoframe\samba-vm\
scp root@<PROXMOX_NODE_IP>:/var/lib/vz/dump/vzdump-qemu-500-YYYY_MM_DD-HH_MM_SS.vma.zst.notes D:\Backups\photoframe\samba-vm\
```
## 9. Restore Overview

A Proxmox VM backup can be restored with:

```bash
qmrestore <backup-file> <target-vmid> --storage <target-storage>
```

Example:
```bash
qmrestore /var/lib/vz/dump/vzdump-qemu-500-YYYY_MM_DD-HH_MM_SS.vma.zst 500 --storage local-zfs
```
Be careful: restoring to an existing VM ID can overwrite or conflict with an existing VM.

For safer testing, restore to a temporary VM ID first.

Example:

```bash
qmrestore /var/lib/vz/dump/vzdump-qemu-500-YYYY_MM_DD-HH_MM_SS.vma.zst 950 --storage local-zfs
```

## 10. Recommended Restore Procedure
Option A: Restore to a temporary VM ID for testing

This is the safest restore test.

Copy the backup archive to a Proxmox node:

```bash
/var/lib/vz/dump/
```
Restore to a temporary VM ID:
```bash
qmrestore /var/lib/vz/dump/vzdump-qemu-500-YYYY_MM_DD-HH_MM_SS.vma.zst 950 --storage local-zfs
```
Inspect the restored VM configuration:
```
qm config 950
```
Do not start the restored VM while the production photoframe-samba VM is running unless you understand the consequences.

The restored VM contains the same Tailscale identity, hostname, Samba configuration, and IP-related configuration as the production VM. Running both at the same time can cause identity conflicts.

After testing, remove the temporary VM if it is no longer needed:

```bash
qm destroy 950
```
Option B: Restore production VM ID after failure

Use this if VM 500 is lost or intentionally removed.

Confirm VM 500 does not exist:
```bash
qm status 500
```
If it exists, stop it before proceeding:
```bash
qm stop 500
```

If the VM is corrupted and must be replaced, remove it only after confirming you have a valid backup:
```bash
qm destroy 500
```
Restore the backup:
```bash
qmrestore /var/lib/vz/dump/vzdump-qemu-500-YYYY_MM_DD-HH_MM_SS.vma.zst 500 --storage local-zfs
```
Start the VM:
```bash
qm start 500
```

Verify VM health:
```bash
qm status 500
```

## 11. Post-Restore Validation

After restoring and starting the VM, verify the following inside photoframe-samba:
```bash
tailscale ip -4
systemctl status smbd --no-pager
systemctl status photoframe-ingest.timer --no-pager
sudo smbstatus
sudo ufw status verbose
```

Expected:
```bash
Tailscale IP is present.
Samba is active.
photoframe-ingest.timer is active.
UFW allows SSH and SMB only on tailscale0.
SMB sessions use encryption when clients reconnect.
```
Verify Samba directories:
```bash
ls -lh /srv/rpi-photos/incoming
ls -lh /srv/rpi-photos/managed
ls -lh /srv/rpi-photos/rejected
```
Verify the Raspberry Pi client:
```bash
systemctl status mnt-rpi\\x2dphotos\\x2dmanaged.mount --no-pager
systemctl status photoframe-sync.timer --no-pager
systemctl status photoframe-slideshow.service --no-pager
ls -lh /var/lib/photoframe/photos
```

## 12. Proxmox HA and Replication After Restore

After restoring VM 500, confirm HA configuration:
```bash
ha-manager status
ha-manager config
```
Confirm replication:
```bash
pvesr status
```
If the VM was restored as a new VM ID, HA and replication may need to be recreated for that new ID.

If restoring back to VM ID 500, verify:

```bash
service vm:500 (..., started)
replication jobs show State OK
FailCount is 0
```

## 13. Offline Backup Inventory

For each offline VM backup, keep these files together:
```bash
vzdump-qemu-500-YYYY_MM_DD-HH_MM_SS.vma.zst
vzdump-qemu-500-YYYY_MM_DD-HH_MM_SS.log
vzdump-qemu-500-YYYY_MM_DD-HH_MM_SS.vma.zst.notes
vzdump-qemu-500-YYYY_MM_DD-HH_MM_SS.vma.zst.sha256.txt
```

Suggested storage path: D:\Backups\photoframe\samba-vm\

## 14. Important Security Notes

The VM backup may contain sensitive information, including:

```text
Tailscale machine identity
Samba users and password database
Samba configuration
UFW firewall configuration
Photo files
Shell history
System logs
```
Treat the backup archive as sensitive.

Do not upload it to a public repository.

Do not share it publicly.

If storing in cloud storage, encrypt it first.

## 15. Summary

Use snapshots before risky changes.

Use scheduled Proxmox backups for routine recovery.

Copy occasional Proxmox backup archives to offline storage for disaster recovery.

Use qmrestore to restore the VM from .vma.zst archives.

Never run two restored copies of photoframe-samba simultaneously without changing their Tailscale identity and hostname.