# GPU-Accelerated Rendering

AetherSDR v0.8.0 introduces GPU-accelerated spectrum and waterfall rendering via Qt6's QRhi abstraction layer. This reduces main thread CPU usage from ~97% to ~28% — a 71% reduction.

## How It Works

The rendering pipeline uses three GPU draw passes per frame:

| Pass | What | Data Size |
|------|------|-----------|
| **Waterfall** | RGBA8 texture with ring buffer UV offset | ~6 KB/frame (1 row) |
| **FFT Spectrum** | Vertex buffer with per-vertex colors | ~48 KB/frame |
| **Overlay** | QPainter → cached texture (grid, scales, markers) | ~8 MB on state change only |

### Waterfall

The waterfall is a GPU texture. Each new row from the radio uploads ~6 KB (one scanline) to the texture at the ring buffer write position. The fragment shader applies `fract(uv.y + rowOffset)` to scroll the ring buffer — zero CPU memory copies.

### FFT Spectrum

The smoothed FFT bins are converted to vertex positions on CPU and uploaded as a dynamic vertex buffer. Two draw calls render the fill (TriangleStrip) and line (LineStrip). Colors are baked into vertex data — no uniform updates between draws.

### Overlay

All overlays (grid lines, dBm scale, frequency scale, band plan, filter passbands, slice markers, TNF markers, spots, time scale) are painted by QPainter into a cached QImage. This image is only repainted when the display state changes (retune, zoom, resize, mode switch). On steady-state frames, the cached texture is reused without any QPainter work.

## Heat Map Mode

The FFT spectrum supports two color modes, toggled in the Display overlay panel:

### Heat Map (default)

Signal intensity mapped to a 5-stop gradient:
- **Blue** — noise floor / weak signals
- **Cyan** — moderate signals
- **Green** — medium signals
- **Yellow** — strong signals
- **Red** — very strong signals

The fill gradient fades from full opacity at the bottom to transparent at the spectrum line, making strong signals visually prominent.

### Solid Color

Uses the color picker color with the fill slider controlling opacity. This matches the classic AetherSDR look from pre-GPU versions.

## Platform Backends

QRhi automatically selects the correct GPU backend:

| Platform | Backend | Notes |
|----------|---------|-------|
| Linux x86_64 | OpenGL | Mesa drivers |
| Linux ARM (Pi 4/5) | OpenGL ES | V3D GPU |
| macOS | Metal | Apple Silicon + Intel |
| Windows | Direct3D 11 | Works in VMs via WARP |

No configuration needed — the backend is selected automatically at startup.

## Requirements

GPU rendering requires **Qt 6.7 or later** (for QRhiWidget). On older Qt versions (e.g. Ubuntu 24.04's Qt 6.4), the build automatically falls back to the CPU-based QPainter renderer.

### Build Dependencies

GPU rendering adds two build dependencies:

| Package | Arch | Ubuntu | Purpose |
|---------|------|--------|---------|
| qt6-shadertools | `qt6-shadertools` | `qt6-shadertools-dev qt6-shader-baker` | Shader cross-compilation |
| Qt6 private headers | (included in qt6-base) | `qt6-base-private-dev` | QRhi API access |

These are included in the standard dependency install commands in the [README](https://github.com/ten9876/AetherSDR#dependencies).

## Display Controls

The Display overlay panel (click "Display" in the left panel) provides these controls:

| Control | Effect |
|---------|--------|
| **Fill** slider | Controls FFT fill opacity (0–100%) |
| **Fill** color button | Choose solid fill color (when heat map is off) |
| **Heat Map** toggle | Switch between heat map and solid color mode |
| **Gain** slider | Waterfall color gain |
| **Black** level / Auto | Waterfall black level threshold |

## Performance

Measured on a desktop Linux system with an AMD GPU:

| Rendering Mode | CPU Usage |
|---------------|-----------|
| QPainter (pre-0.8.0) | ~97% |
| GPU waterfall + QPainter overlay | ~35% |
| GPU waterfall + GPU FFT + cached overlay | **~28%** |

The remaining ~28% is primarily the overlay texture upload (~8 MB/frame) and Qt event processing. Future optimizations may further reduce this by splitting the overlay into smaller upload regions.

## Troubleshooting

**Blank spectrum on macOS:** Fixed in v0.8.0. The `resizeEvent` must chain to `QRhiWidget::resizeEvent` for the Metal backend to sync the offscreen texture size.

**Blank spectrum on any platform:** Run with `QT_LOGGING_RULES="qt.rhi.*=true"` to see QRhi backend initialization messages. Look for "QRhi initialized, backend:" in the output.

**Falls back to QPainter:** If Qt < 6.7, GPU rendering auto-disables. Check the CMake output for "GPU spectrum rendering disabled (requires Qt 6.7+)".

**Shader compilation errors:** Shaders are compiled at build time by `qt_add_shaders()`. If the build fails with shader errors, ensure `qt6-shader-baker` (Ubuntu) or `qt6-shadertools` (Arch) is installed.
