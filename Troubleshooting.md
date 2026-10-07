# Troubleshooting

Start with the built-in tools: **Help → Support & Diagnostics…** for logs (see [[Support and Logging]]), **Tools → Network Diagnostics…** for link problems and **Tools → Runtime Monitor…** for performance (see [[Runtime Monitor]]). **Help → Slice Troubleshooting…** walks through common slice problems.

## Radio Not Discovered

**Symptoms:** no radio appears under **On This Network** in the connect panel.

**Causes:**
- The radio is on a different subnet (discovery broadcasts do not cross routers or most VPNs).
- A firewall is blocking UDP port 4992.
- The radio enforces private-IP connections and you are on a different network.

**Fixes:**
- Check the radio is reachable: `ping <radio-ip>`.
- Allow discovery through the firewall, for example `sudo ufw allow 4992/udp`.
- Use **Connect by IP**: choose the **Radio type**, enter the radio's address and click **Connect by IP** — see [[Manual Connection]].

## The radio refuses the connection

If the radio rejects AetherSDR's GUI-client registration (for example with error `F3000001`), AetherSDR stops, closes the connection, does not retry on its own, and returns to the connect panel showing the radio's error and what to do about it. Follow that message — typically another client must disconnect first, or the radio needs a restart.

When multiFLEX is off and other clients are already connected, a **Connected Stations** dialog appears at connect listing them, so you can disconnect one. See [[Multi-Flex]].

## No Audio Output

**Symptoms:** the panadapter and waterfall run but nothing comes out of the speakers.

- Check that **PC Audio** is on in the title bar and that the right **Output** device is selected under **Radio Setup → Audio** — see [[Audio Settings]].
- Check the slice is not muted, and that the title-bar speaker and master slider are not muted or at zero.
- Turn on the **Audio** log category in **Help → Support & Diagnostics…** and look for device-open errors.
- **Linux with PipeWire:** if the PipeWire library is installed but PipeWire's client configuration is not, AetherSDR keeps Qt's audio off PipeWire at startup rather than crashing. Install your distribution's `pipewire` (Arch) or `pipewire-bin` (Debian/Ubuntu) package.
- **Source builds on Ubuntu / Linux Mint:** if the device lists show only "Dummy Output", see the distro notes in [docs/BUILDING.md](https://github.com/aethersdr/AetherSDR/blob/main/docs/BUILDING.md#distro-notes). The AppImage does not need this.

## Audio stutters or clicks on a remote link

- Raise **Radio Setup → Audio → Audio Buffer** (default 100 ms) a little at a time.
- Leave **Smooth packet loss** on.
- Use Opus compression and low bandwidth mode — see [[Low Bandwidth Connections]].
- **Tools → Network Diagnostics…** shows latency, jitter, packet loss and the audio buffer over time.

## Space bar or arrow keys do nothing

Operating keyboard shortcuts (Space for PTT, arrows to tune, and so on) are **off by default**. Turn them on with **Settings → Keyboard Shortcuts**. While they are off, the first key press that nothing accepts shows "Keyboard shortcuts are off" in the status bar. See [[Keyboard Shortcuts]].

## Application Fails to Start or Crashes on Launch

| Symptom | Fix |
|---------|-----|
| `error while loading shared libraries: libOpenGL.so.0` (Ubuntu 26.04) | `sudo apt install libopengl0` — see below |
| AppImage does not run on Raspberry Pi OS Bookworm | The ARM AppImage needs glibc 2.38+; use Raspberry Pi OS Trixie — see [[Installation]] |
| Crash opening a dialog under XWayland (GLX `BadAccess`) | Run natively on Wayland: `QT_QPA_PLATFORM='wayland;xcb'` |
| Crashed while popping out a panadapter | AetherSDR saves a floating panadapter only after the pop-out succeeds, so it no longer crashes again on every launch. If a stale floating layout is still a problem, **View → Workspace Canvas → Workspaces → Import pop-outs onto canvas** recovers it — see [[Workspace Canvas]]. |
| A stored setting stops AetherSDR from starting | Use `AetherSDR --config` to inspect or remove the value — see [[Settings and Backups]] |
| `MangoHud` crash on exit | Not an AetherSDR bug — disable MangoHud: `MANGOHUD=0 ./AetherSDR` |

If AetherSDR crashes, report it with the crash report your operating system kept — see [Reporting a crash](#reporting-a-crash).

### Ubuntu 26.04 — missing libOpenGL.so.0

Ubuntu 26.04 no longer installs `libopengl0` by default on the desktop image. AetherSDR's GPU spectrum and waterfall link against `libOpenGL.so.0`, so it refuses to start without it.

```bash
sudo apt install libopengl0
```

This is the modern GLVND desktop OpenGL runtime, not the legacy `libgl1`; both can be installed side by side.

## Panadapter is black, blank or drawn wrongly

- **Headless Linux (VNC, no monitor):** AetherSDR detects a Wayland session with no connected display and starts on XWayland automatically. If you have set `QT_QPA_PLATFORM` yourself, your setting wins — remove it or set `QT_QPA_PLATFORM=xcb`.
- **Driver problems:** force software OpenGL with `AETHER_NO_GPU=1` (no rebuild needed). This is worth trying first on a Raspberry Pi.
- **Help → About AetherSDR** shows which renderer is in use. See [[GPU Rendering]].

## SmartLink: Radio Not Listed

**Symptoms:** signed in to SmartLink but no radio appears.

**Causes:**
- The radio is not registered with SmartLink.
- Port forwarding is not set up (TCP 4994, UDP 4993).
- See [[SmartLink Setup]].

If AetherSDR stops a SmartLink connection with a **certificate mismatch** warning, read the SmartLink page's [certificate pinning](SmartLink-Setup#certificate-pinning) section before accepting.

## Resetting settings

Use **Settings → Reset Settings…**. It writes a backup first, removes AetherSDR's local settings, then quits. Settings stored on the radio are not affected.

Deleting `AetherSDR.db` by hand is **not** a reset: the next launch re-imports the frozen settings snapshot from your upgrade. See [[Settings and Backups]].

## Reporting a crash

Every release has matching debug-symbol archives, so a crash report from your computer is enough for developers to find the cause. When you file the issue (**Help → File an Issue…**), say which download you ran (AppImage, DMG, Windows installer or portable) and attach:

- **Linux:** run `coredumpctl list AetherSDR`, then `coredumpctl info <PID> > aethersdr-crash.txt` and attach the text file. Do **not** attach the core file itself — it is a copy of the program's memory and can contain passwords and tokens.
- **macOS:** the newest `AetherSDR-*.ips` from **Console → Crash Reports** or `~/Library/Logs/DiagnosticReports/`. It names your user folder in file paths; edit that out if you prefer.
- **Windows:** Windows keeps a crash dump only if local dumps are switched on. In an administrator PowerShell:
  ```powershell
  $k = 'HKLM:\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps\AetherSDR.exe'
  New-Item -Force $k | Out-Null
  New-ItemProperty -Force $k -Name DumpType -PropertyType DWord -Value 1 | Out-Null
  ```
  After the next crash, attach the dump from `%LOCALAPPDATA%\CrashDumps\` (`AetherSDR.exe.<pid>.dmp`).

The full guide is [docs/debugging-crashes.md](https://github.com/aethersdr/AetherSDR/blob/main/docs/debugging-crashes.md).

## File locations

| | Linux | macOS | Windows |
|---|---|---|---|
| **Settings** (`AetherSDR.db`) | `~/.config/AetherSDR/` | `~/Library/Preferences/AetherSDR/` | `%LOCALAPPDATA%\AetherSDR\` |
| **Logs** | `~/.config/AetherSDR/logs/` | `~/Library/Preferences/AetherSDR/logs/` | `%LOCALAPPDATA%\AetherSDR\logs\` |

Each launch writes a new timestamped log; `aethersdr.log` points to the newest. See [[Support and Logging]] and [[Settings and Backups]].
