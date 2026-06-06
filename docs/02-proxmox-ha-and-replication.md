# 02. Proxmox HA and ZFS Replication

## Purpose

This document describes the Proxmox HA setup for the Samba VM.

The goal is for the Samba VM to run on one Proxmox node and be restartable on another node if the current host fails.

## Proxmox cluster

Datacenter name:

```text
<datacenter-name>
```

Nodes:

```text
proxmox-node-a
proxmox-node-b
proxmox-node-c
```

## VM

| Field | Value |
|---|---|
| VM ID | `500` |
| Name | `photoframe-samba` |
| OS | Ubuntu Server |
| Disk | 32 GB |
| CPU | 2 vCPU |
| RAM | 4096 MiB |
| Network bridge | `vmbr0` |
| Storage | `local-zfs` |
| HA resource | `vm:500` |

## Storage

Each node uses ZFS-backed Proxmox storage.

Representative storage configuration:

```text
zfspool: local-zfs
        pool rpool/data
        sparse
        content images,rootdir
```

The Proxmox storage ID `local-zfs` is used for VM disks.

## Important implementation note

HA with local ZFS replication does not create a brand-new Samba server on failure. It restarts the same VM on another node using the latest replicated ZFS snapshot.

This means:

```text
Correct model:
Same VM, replicated disk, restarted elsewhere.

Incorrect model:
A new independent Samba VM is generated during failure.
```

## Replication interval

Replication schedule:

```text
*/5
```

This means replication runs every 5 minutes.

Expected worst-case data loss during abrupt node failure:

```text
Up to approximately 5 minutes of changes.
```

## Replication status command

Run on the current source node:

```bash
pvesr status
```

Expected healthy output pattern:

```text
JobID  Enabled  Target              LastSync              NextSync              FailCount  State
500-0  Yes      local/<node-a>       <timestamp>           <timestamp>           0          OK
500-1  Yes      local/<node-b>       <timestamp>           <timestamp>           0          OK
```

## HA status command

Run on any Proxmox node:

```bash
ha-manager status
```

Expected pattern:

```text
quorum OK
service vm:500 (<current-node>, started)
```

HA config:

```bash
ha-manager config
```

Expected pattern:

```text
vm:500
        state started
```

## Controlled migration test

A controlled migration was tested through the Proxmox GUI.

GUI path:

```text
Node hosting VM 500
-> VM 500 photoframe-samba
-> More
-> Migrate
-> Target node
```

The migration was tested between `proxmox-node-a` and `proxmox-node-b`.

Expected behavior:

1. The VM moves to the target node.
2. The Tailscale IP remains stable.
3. The Pi slideshow continues from the local cache.
4. ZFS replication direction reverses automatically.
5. `pvesr status` shows replication jobs from the new source node.

## Verified migration result

After migration back to `proxmox-node-a`, representative healthy output was:

```text
service vm:500 (proxmox-node-a, started)
500-0 -> local/proxmox-node-b OK
500-1 -> local/proxmox-node-c OK
FailCount 0
```

## Warnings

Do not perform destructive failure testing until:

```text
ha-manager status shows quorum OK
pvesr status shows State OK
FailCount is 0
```

Do not intentionally power off a Proxmox node as a first HA test. Use controlled migration first.

