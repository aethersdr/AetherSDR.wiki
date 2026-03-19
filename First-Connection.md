# First Connection

## Prerequisites

- A FlexRadio transceiver (FLEX-6000, 8000, or Aurora series) powered on
- Your computer on the same network as the radio
- AetherSDR installed ([[Installation]])

## Connecting

1. **Launch AetherSDR** — the connection panel on the left shows discovered radios
2. Your radio should appear as `FLEX-xxxx (serial) @ IP` within a few seconds
3. Click the radio in the list, then click **Connect**
4. The FFT spectrum and waterfall should appear within 1-2 seconds
5. Audio will start playing through your default output device

## What to Expect

After connecting, you'll see:
- **FFT spectrum** (top) showing the RF environment
- **Waterfall** (bottom) scrolling in real-time
- **VFO widget** with frequency, S-meter, and controls
- **Left sidebar** with Band, ANT, DSP, Display, and DAX sub-menus
- **Right panel** with RX, TX, TUNE, PHONE, P/CW, EQ, and DIGI applets

## Auto-Connect

AetherSDR remembers the last connected radio. On subsequent launches, it auto-connects if the radio is on the network. To disable auto-connect, click **Disconnect** before closing the app.

## Manual Connection (Routed Networks)

If your radio is on a different subnet (not reachable via UDP broadcast):

1. Scroll to the **Manual Connection** section at the bottom of the connection panel
2. Enter the radio's IP address
3. Click **Go** — AetherSDR probes the radio on TCP 4992
4. If found, the radio appears in the list as "Available (routed)"
5. Click **Connect**

## SmartLink (Remote Operation)

See [[SmartLink Setup]] for connecting to your radio over the internet.

## Troubleshooting

- **Radio not appearing?** — Ensure both devices are on the same subnet. Check firewall settings for UDP port 4992.
- **No audio?** — Check Settings → Radio Setup → Audio tab. See [[Troubleshooting]].
- **FFT but no waterfall?** — Wait a few seconds. The waterfall needs native tiles from the radio to begin rendering.
- **Connected but blank screen?** — Check the log file at `~/.config/AetherSDR/AetherSDR/aethersdr.log` for errors.
