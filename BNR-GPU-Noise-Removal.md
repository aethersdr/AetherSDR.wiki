# BNR GPU Noise Removal

BNR is AetherSDR's NVIDIA-powered receive noise remover. It runs the NVIDIA Maxine **Audio Effects (AFX)** denoiser **inside AetherSDR, on your local NVIDIA GPU** — no Docker, no container, no NGC account and no network service. It is one of the seven client-side noise-reduction methods described in [[DSP Noise Mitigation]].

> **Upgrading from an older version:** earlier releases ran BNR in a Docker/NIM container reached over gRPC. That backend has been removed. You can stop and delete any old Maxine BNR container; it is no longer used.

## Requirements

| Requirement | Detail |
|---|---|
| **GPU** | NVIDIA RTX / GeForce, **Turing or newer** — RTX 20, 30, 40 and 50 series |
| **Operating system** | **Linux or Windows.** BNR is not available on macOS. |
| **Download** | A one-time download of about 1 GB (the NVIDIA runtime and the denoiser model for your GPU) |

The Linux and Windows release builds include BNR. On a Mac, or a PC without a supported NVIDIA GPU, use **DFNR** instead — it runs on any CPU.

If no runtime pack has been published for your GPU's architecture, BNR disables itself and says so ("No BNR pack for your GPU … — use DFNR") instead of showing an error.

## First-time setup

1. Open **Settings → AetherRX...** (or click the **AetherRX** button on the VFO flag's DSP tab) and go to the **AetherNR** tab.
2. Select **BNR** in the method row. The BNR page shows the **NVIDIA AFX** panel.
3. Click **Download (~1 GB)**. AetherSDR detects your GPU's architecture and fetches the matching pack, verifying every file by SHA-256. The **Installed components** list shows progress, then the installed versions.
4. The first time you turn BNR on, a one-time **NVIDIA Software License** dialog appears. Click **Accept** to use BNR; **Decline** leaves BNR off.

The download is cached, so later launches start straight away:

- **Linux:** `~/.local/share/AetherSDR/nvidia-afx/current/`
- **Windows:** `%LOCALAPPDATA%\AetherSDR\nvidia-afx\current\`

On Linux the CUDA libraries come straight from NVIDIA's own PyPI distribution; the rest of the pack is a small AetherSDR release asset. On Windows the pack is a single self-contained zip.

When a newer pack is available the button reads **Update**; otherwise it offers **Re-download**.

## Controls

| Control | Range | What it does |
|---|---|---|
| **Status** | — | Whether the runtime is installed, downloading, failed, or not available in this build |
| **Intensity** | 0–100 | Denoising strength. 0 passes audio through untouched; 100 is maximum. Remembered across restarts. |
| **Download / Update / Re-download** | — | Fetches or refreshes the runtime pack |

## Behaviour

- **One client NR method at a time.** Turning BNR on turns off NR2, RN2, NR4, NNR, DFNR or MNR, and vice versa. BNR can be stacked with any radio-side filter (NR, NB, ANF and so on).
- **Voice only.** BNR switches itself off in CW, CWL, RTTY and DIGU/DIGL, where it would suppress CW tones or corrupt data.
- **Stereo.** BNR denoises the left and right channels independently, so pans and diversity reception keep each antenna in its own ear.
- The **AetherRX** launcher on the VFO flag lights up while BNR (or any client NR method) is running.
- Like every client-side method, BNR only affects audio played through your computer. It does not affect the radio's own headphone or speaker outputs.

## Licensing

BNR uses NVIDIA software and an NVIDIA denoiser model, governed by the NVIDIA Software License Agreement, the Product-Specific Terms for NVIDIA AI Products and the NVIDIA Community Model License. They are licensed for use on NVIDIA RTX / GeForce RTX GPUs on a single-user PC or workstation. The full license texts are included in the downloaded pack (`licenses/`).

## Troubleshooting

| Symptom | What to do |
|---|---|
| No BNR option, or "Not available in this build" | You are on macOS, or using a build compiled without BNR (`-DENABLE_NVIDIA_AFX=OFF`). Use DFNR. |
| "No pack for this GPU" | Your GPU's architecture has no published pack yet. Use DFNR. |
| Download failed | Check your internet connection and free disk space (about 1 GB), then click the button again. |
| BNR turns off when I change mode | Expected in CW, RTTY and digital modes. Switch back to a voice mode. |
| Audio sounds hollow or robotic | Lower **Intensity**, or lighten any radio-side NR stacked with it. |

## See also

- [[DSP Noise Mitigation]] — all noise-reduction methods compared
- Developer reference: [docs/nvidia-bnr.md](https://github.com/aethersdr/AetherSDR/blob/main/docs/nvidia-bnr.md)
