# VM 500 Notes

## VM identity

| Field | Value |
|---|---|
| VM ID | 500 |
| VM name | photoframe-samba |
| OS | Ubuntu Server |
| Disk | 32 GB |
| CPU | 2 vCPU |
| RAM | 4096 MiB |
| Storage | local-zfs |
| Network | vmbr0 |
| HA state | started |

## Proxmox cluster

| Name | Role |
|---|---|
| teteoh | Datacenter |
| proxmox-node-a | Initial VM host and current host after final test |
| proxmox-node-b | Replication target / migration target |
| proxmox-node-c | Replication target |

## Storage

`local-zfs` is backed by `rpool/data`.

## Replication

Schedule:

```text
*/5
```

## HA resource

```text
vm:500
        state started
```

## Installer ISO note

The Ubuntu installer ISO must be detached from the VM CD/DVD device before Proxmox migration. Otherwise Proxmox reports:

```text
Cannot migrate VM with local CD/DVD
```

