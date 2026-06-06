# 10. Known Issues and Lessons Learned

## Pi hostname did not change persistently

The intended hostname was `photoframe-pi`, but the Pi remained `photoframe`. The project proceeded using `photoframe`.

Impact: none, because the system uses Tailscale IPs for critical mounts.

## Raspberry Pi Connect depends on network connectivity

Raspberry Pi Connect cannot help if the Pi cannot connect to Wi-Fi. For remote deployment, preconfigure destination Wi-Fi and a phone hotspot fallback.

## Windows SMB credential cache can cause failures

Windows may keep stale SMB sessions even after credentials are changed.

Fix:

```powershell
net use
net use * /delete
```

Also remove stale credentials from Windows Credential Manager.

## Separate VPN can interfere with Tailscale

Mullvad VPN blocked Tailscale SMB access from the Windows laptop. Turning off Mullvad restored SMB connectivity.

Symptom:

```text
ping 100.83.250.28 -> General failure
Test-NetConnection 100.83.250.28 -Port 445 -> TcpTestSucceeded: False
```

Possible fixes:

- Disable Mullvad when managing the photoframe.
- Configure Mullvad split tunneling.
- Use Tailscale Mullvad exit nodes instead of the standalone Mullvad app.

## `photoframe-sync.service` and `photoframe-ingest.service` show inactive after success

This is normal. They are `Type=oneshot` services.

Healthy state example:

```text
Active: inactive (dead)
code=exited, status=0/SUCCESS
```

The timer is what should remain active.

## Framebuffer retains the last image

Killing `fbi` does not clear the display. The last image remains on screen.

Clear it:

```bash
sudo dd if=/dev/zero of=/dev/fb0 bs=768K count=1
```

A `No space left on device` message is acceptable because `/dev/fb0` is fixed-size.

## Early slideshow script spawned many `fbi` processes

The first slideshow script used `timeout` around `fbi`. On this system, it rapidly spawned many `fbi` processes before stabilizing.

Fix: the final script kills old `fbi`, starts one new background `fbi`, sleeps for the interval, and repeats.

## LAN SSH to Samba VM is blocked after hardening

After UFW hardening, SSH to the LAN IP fails by design. Use Tailscale:

```bash
ssh <username>@<tailscale-ip>
```

## Pi may connect through LAN if hostname resolves locally

The Pi originally mounted `//photoframe-samba/rpi-photos-managed`, which resolved to a LAN address. The mount was changed to use the Samba VM Tailscale IP directly:

```text
//100.83.250.28/rpi-photos-managed
```

This guarantees Tailscale transport.

## Win32 Disk Imager verification failed

Win32 Disk Imager created a full image, but Verify Only failed repeatedly at the same sector. The image was validated by flashing it to a spare card and booting the Pi successfully.

Result: the image is considered restore-tested, not Win32-verified.

## iPhone hotspot behavior

The Pi successfully connected to the iPhone hotspot. One observed issue was that connection did not succeed while the iPhone was actively playing a YouTube video, but succeeded after closing YouTube. This may be related to iPhone hotspot discovery, cellular load, or foreground activity. It was not treated as a Pi issue because the hotspot passed validation afterward.

