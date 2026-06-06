# 06. Windows Client

## Purpose

The Windows laptop is used to upload and manage photos.

## Required software

- Tailscale for Windows.
- File Explorer.
- Optional: Windows Terminal or PowerShell.

## Shares

Upload photos:

```text
\\photoframe-samba\rpi-photos
```

or directly by Tailscale IP:

```text
\\100.83.250.28\rpi-photos
```

Delete processed photos:

```text
\\photoframe-samba\rpi-photos-admin
```

or:

```text
\\100.83.250.28\rpi-photos-admin
```

The Pi read-only share is:

```text
\\photoframe-samba\rpi-photos-managed
```

Do not use the read-only share for deletion.

## Credentials

Use the Samba username:

```text
primary-laptop
```

Do not use the Ubuntu VM login username unless that user was explicitly created as a Samba user and authorized in `smb.conf`.

## Windows Credential Manager

Store a Windows credential for:

```text
photoframe-samba
```

or:

```text
100.83.250.28
```

Username:

```text
primary-laptop
```

Password:

```text
<SAMBA_PASSWORD_FOR_primary-laptop>
```

## Stale SMB session recovery

Windows may cache an SMB session. This can cause failed logins or unexpected connection behavior.

Open PowerShell and run:

```powershell
net use
```

Delete stale sessions:

```powershell
net use \\photoframe-samba\rpi-photos /delete
net use \\photoframe-samba\rpi-photos-admin /delete
net use \\100.83.250.28\rpi-photos /delete
net use \\100.83.250.28\rpi-photos-admin /delete
```

Or clear all SMB sessions:

```powershell
net use * /delete
```

Then reconnect.

## Tailscale reachability test

```powershell
tailscale status
ping 100.83.250.28
Test-NetConnection 100.83.250.28 -Port 445
```

Expected:

```text
TcpTestSucceeded: True
```

If it fails while a separate VPN is enabled, disable that VPN or configure split tunneling.

## VPN warning

A separate VPN client, such as Mullvad, can block Tailscale or SMB traffic. During validation, SMB access from Windows failed while Mullvad was enabled and worked after Mullvad was disabled.

