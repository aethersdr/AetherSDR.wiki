# Installation

AetherSDR ships native builds for Linux, macOS and Windows. Every platform is built, tested in CI and released together, from the same source.

## Pre-built Binaries (Recommended)

Download the latest release from [GitHub Releases](https://github.com/aethersdr/AetherSDR/releases/latest).

| Platform | File | Notes |
|----------|------|-------|
| **Linux x86_64** | `AetherSDR-*-x86_64.AppImage` | Single file, no install. `chmod +x` and run. |
| **Linux ARM** | `AetherSDR-*-aarch64.AppImage` | Raspberry Pi and ARM laptops. `chmod +x` and run. |
| **macOS Apple Silicon** | `AetherSDR-*-macOS-apple-silicon.dmg` | M1 and later, macOS 14.4 or newer. Signed and notarized. |
| **macOS Intel** | `AetherSDR-*-macOS-intel.dmg` | Intel Macs, macOS 14.4 (Sonoma) or newer. Signed and notarized. |
| **Windows Installer** | `AetherSDR-*-Windows-x64-setup.exe` | Setup wizard with Start Menu shortcut and uninstaller. |
| **Windows Portable** | `AetherSDR-*-Windows-x64-portable.zip` | No install. Extract and run `AetherSDR.exe`. |

All release binaries are built with Qt 6.12.

## Linux

```bash
chmod +x AetherSDR-*-x86_64.AppImage
./AetherSDR-*-x86_64.AppImage
```

The AppImage bundles Qt and AetherSDR's other libraries; nothing else needs installing.

- **x86_64:** the AppImage is built on an Ubuntu 22.04 base, so it runs on that release and on newer distributions.
- **aarch64 (Raspberry Pi):** requires **glibc 2.38 or newer**. **Raspberry Pi OS Trixie** is the supported Pi baseline. Raspberry Pi OS **Bookworm** (glibc 2.36) cannot run it. The ARM build has GPU spectrum rendering like the other platforms.
- **Ubuntu 26.04:** if AetherSDR refuses to start with a missing `libOpenGL.so.0`, run `sudo apt install libopengl0` — see [[Troubleshooting]].

### Wayland and XWayland

The AppImage runs **natively on Wayland**, which renders sharply under fractional scaling and avoids an XWayland crash some compositors produce when opening dialogs. If native Wayland is not available it falls back to XWayland automatically. On a headless Wayland session with no monitor attached (for example a Raspberry Pi reached over VNC), AetherSDR starts on XWayland (xcb) automatically, because native Wayland cannot render the panadapter there.

To override the choice, set `QT_QPA_PLATFORM` yourself — your setting always wins:

```bash
QT_QPA_PLATFORM=xcb ./AetherSDR-*.AppImage            # force XWayland
QT_QPA_PLATFORM='wayland;xcb' ./AetherSDR-*.AppImage  # force native Wayland
```

### Software rendering

If the panadapter draws incorrectly on your GPU or driver (worth trying first on a Raspberry Pi whose Mesa driver is newer than its hardware), force software OpenGL without rebuilding:

```bash
AETHER_NO_GPU=1 ./AetherSDR-*.AppImage
```

See [[GPU Rendering]] for details.

### Audio on PipeWire systems

On a Linux system that has the PipeWire library installed but no PipeWire client configuration, AetherSDR keeps Qt's audio backend off PipeWire at startup instead of crashing. If PC audio misbehaves on such a system, install your distribution's PipeWire package (`pipewire` on Arch, `pipewire-bin` on Debian/Ubuntu) so the client configuration is present.

### Desktop integration (source builds)

The AppImage is self-contained. If you built from source and want an application-menu entry and icon, `sudo cmake --install build` installs the binary, `.desktop` file and icon — see [[Building from Source]].

## macOS

Open the DMG for your Mac and drag AetherSDR to **Applications**. Both DMGs are signed and notarized by Apple, so Gatekeeper verifies them with no extra steps.

- **Apple Silicon** and **Intel** have separate DMGs. Both need **macOS 14.4 (Sonoma) or newer**; Intel Macs that cannot run Sonoma cannot run current releases.
- The **Intel DMG has no Copy Assist** (speech-to-text), and it draws the panadapter with the CPU renderer rather than the GPU. The Apple Silicon DMG has both. See [[Copy Assist]] and [[GPU Rendering]].

## Windows

Choose either:

- **Installer** (`…-setup.exe`) — adds a Start Menu shortcut and an uninstaller.
- **Portable** (`…-portable.zip`) — extract anywhere and run `AetherSDR.exe`.

Both carry the Microsoft Visual C++ runtime with the application. **No Visual C++ Redistributable install is needed**, and repairing or removing the system redistributable does not affect AetherSDR.

The Windows builds are GPG-signed but not Authenticode-signed, so Windows SmartScreen may warn the first time you run them. Verifying the signature (below) confirms the download is genuine.

Your settings live in `%LOCALAPPDATA%\AetherSDR\` whichever package you use — see [[Settings and Backups]].

## Verifying downloads

Linux and Windows downloads are GPG-signed, and each release includes `.asc` signatures and a signed `SHA256SUMS.txt`. macOS DMGs are Apple-notarized.

```bash
curl -sSL https://raw.githubusercontent.com/aethersdr/AetherSDR/main/docs/RELEASE-SIGNING-KEY.pub.asc | gpg --import
gpg --verify AetherSDR-vX.Y.Z-x86_64.AppImage.asc AetherSDR-vX.Y.Z-x86_64.AppImage
```

The expected result is **"Good signature from AetherSDR Release Signing"**. Full instructions, including the key fingerprint and Windows steps, are in [docs/VERIFYING-RELEASES.md](https://github.com/aethersdr/AetherSDR/blob/main/docs/VERIFYING-RELEASES.md).

Each release also carries per-platform debug-symbol archives (`…-symbols.tar.xz`). You do not need them to run AetherSDR; they let developers read crash reports — see [[Support and Logging]].

## After installing

- [[First Connection]] — connect to your radio
- [[Demo Mode]] — try AetherSDR with no radio
- [[Settings and Backups]] — where your settings are kept

## Building from source

See [[Building from Source]].
