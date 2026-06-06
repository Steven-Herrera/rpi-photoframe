# Secrets

Do not commit secrets to this repository.

The following values are required to operate or rebuild the system, but they must be stored outside Git in a password manager or encrypted secret store.

## Required secrets

### Samba credentials

Windows upload/admin account:

```text
username: primary-laptop
password: <SAMBA_PASSWORD_FOR_TZILACATZIN>
```

Pi read-only account:

```text
username: photoframe-pi
password: <SAMBA_PASSWORD_FOR_PHOTOFRAME_PI>
```

The Pi credential file is:

```text
/etc/photoframe/smb-credentials
```

Expected content:

```text
username=photoframe-pi
password=<SAMBA_PASSWORD_FOR_PHOTOFRAME_PI>
```

Permissions:

```bash
sudo chmod 600 /etc/photoframe/smb-credentials
```

### Wi-Fi credentials

Store destination Wi-Fi and hotspot credentials in a password manager.

### Tailscale

Do not commit auth keys. Generate new auth keys from the Tailscale admin console when needed.

### Raspberry Pi Connect

Do not commit account tokens or session data.

### Full image backups

Full microSD images contain secrets. Do not upload them to a public GitHub repository.

