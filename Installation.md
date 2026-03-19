# Installation

## Pre-built Binaries (Recommended)

Download the latest release from [GitHub Releases](https://github.com/ten9876/AetherSDR/releases/latest).

| Platform | File | Notes |
|----------|------|-------|
| **Linux x86_64** | `AetherSDR-*-x86_64.AppImage` | Single file, no install. `chmod +x` and run. |
| **Linux ARM** | `AetherSDR-*-aarch64.AppImage` | Raspberry Pi, ARM laptops. |
| **macOS** | `AetherSDR-*-macOS-universal.dmg` | Intel + Apple Silicon. Drag to Applications. |
| **Windows** | `AetherSDR-*-Windows-x64.zip` | Extract and run `AetherSDR.exe`. |

### Linux AppImage

```bash
chmod +x AetherSDR-*-x86_64.AppImage
./AetherSDR-*-x86_64.AppImage
```

The AppImage bundles Qt6, GStreamer audio plugins, and all dependencies. No installation required.

### System Install (optional)

For desktop integration (application menu icon, file associations):

```bash
sudo cmake --install build
```

This installs the binary, `.desktop` file, and icon to the system.

### Arch Linux (AUR)

```bash
yay -S aethersdr-git
```

## Platform Notes

**Linux** is the primary development platform and receives the most testing. The AppImage is built with Qt 6.7 on an Ubuntu 22.04 base for maximum compatibility.

**macOS** builds are universal (Intel + Apple Silicon). You may need to right-click → Open the first time due to Gatekeeper.

**Windows** requires the Visual C++ Redistributable. If you see a missing DLL error, install it from: https://aka.ms/vs/17/release/vc_redist.x64.exe

## Dependencies (Building from Source)

See [[Building from Source]] for full build instructions.
