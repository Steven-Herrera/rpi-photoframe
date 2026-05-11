# 04. Tailscale Access Control

## Purpose

Tailscale provides the private network between:

- Windows laptop.
- Samba VM.
- Raspberry Pi.

Samba encryption is still required, but Tailscale ensures the Samba port is reachable only inside the private tailnet.

## Tailscale identities

| Device | Role | Tag or identity |
|---|---|---|
| Raspberry Pi | Photo frame client | `tag:photoframe-client` |
| Samba VM | SMB server | `tag:photoframe-server` |
| Windows laptop | Human admin device | normal user-owned device |

Do not tag the Windows end-user laptop unless intentionally making it a non-user service device. Tags are appropriate for servers and appliances.

## Tags

The tags used are:

```text
tag:photoframe-server
tag:photoframe-client
```

The policy file is stored in:

```text
tailscale/policy.hujson
```

## Policy behavior

The policy grants:

1. Admins and the Pi client may access SMB on the Samba server.
2. Admins may SSH to the Samba server and Pi.
3. Other traffic is not broadly permitted.

## Samba VM Tailscale setup

On `photoframe-samba`:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up --advertise-tags=tag:photoframe-server
```

## Pi Tailscale setup

On `photoframe`:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up --advertise-tags=tag:photoframe-client
```

## Expected Tailscale IPs in the validated system

| Device | Tailscale IP |
|---|---|
| Samba VM | `100.83.250.28` |
| Pi | `100.98.159.83` |

If reproducing this project, these IPs will differ.

## Verification commands

On any Tailscale device:

```bash
tailscale status
```

On the Samba VM:

```bash
tailscale ip -4
```

On the Pi:

```bash
tailscale ip -4
```

## Important note about VPN conflicts

A separate VPN client, such as Mullvad, can interfere with Tailscale routing on Windows. If SMB or SSH to Tailscale IPs fails while the separate VPN is enabled, disable that VPN or configure split tunneling.

Observed symptom on Windows:

```text
ping 100.83.250.28 -> General failure
Test-NetConnection 100.83.250.28 -Port 445 -> TcpTestSucceeded: False
```

Turning off the separate VPN restored SMB access.

