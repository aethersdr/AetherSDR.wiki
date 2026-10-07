# First Connection

This page walks through connecting to a FlexRadio for the first time. AetherSDR also connects to other radio families, and has a demo mode that needs no radio at all; see [[Supported Radios]] and [[Demo Mode]].

## Prerequisites

- A FlexRadio transceiver (FLEX-6000, FLEX-8000 or Aurora series) powered on
- Your computer on the same network as the radio
- AetherSDR installed ([[Installation]])

## Connecting

1. **Launch AetherSDR.** The **Connect to Radio** window opens. You can reopen it at any time with **File → Connect to Radio...**, or from the **+** button beside the title bar's radio tabs.
2. Choose **On This Network** ("Recommended for new users when the radio and computer are on the same LAN").
3. Your radio appears under **Available radios** within a few seconds.
4. Select it and click **Connect Selected Radio**.
5. The spectrum and waterfall appear, and audio starts playing through your default output device.

If no radio appears, the window shows "No local radios found yet" with **Retry Discovery**, **Remote with SmartLink**, **Connect by IP** and **Open Network Diagnostics** buttons. Guest Wi-Fi isolation, VPN software or firewall rules can block discovery.

The list can also include:
- **Hermes-Lite 2** and **ANAN-G2** radios on the same LAN, and RTL-SDR dongles plugged into this computer (on builds with the RTL-SDR backend).
- **AetherSDR Demo**, labelled "Simulator (not on the air)". It always sorts below real radios. Untick **Show the AetherSDR demo simulator** to hide it.

## What to Expect

After connecting, you'll see:
- **Spectrum** (top) showing the RF environment
- **Waterfall** (bottom) scrolling in real time
- **VFO widget** with frequency, S-meter and controls
- **Title bar** with a tab for the radio; its dot pulses with each heartbeat and turns red with "link lost" if the connection drops
- **Applet panel** (right) with the RX, TX, P/CW and other applets

Controls that the connected radio cannot use are hidden or dimmed with a reason.

## Auto-Connect

With **Connect to last radio on start up** checked (the default), AetherSDR reconnects to the last radio on the next launch if it is reachable. Untick it in the Connect to Radio window to choose a radio yourself each time. If startup auto-connect gives up, the Connect to Radio window opens again.

## Connect by IP (Routed Networks)

If your radio is on a different subnet or behind a VPN, discovery cannot see it. Choose the **Connect by IP** card, set **Radio type:**, enter **Radio IP:** and click **Connect by IP**. See [[Manual Connection]].

## SmartLink (Remote Operation)

Choose **Remote with SmartLink** to reach a FlexRadio over the internet. See [[SmartLink Setup]].

## Troubleshooting

- **Radio not appearing?** Make sure both devices are on the same subnet, and check firewall settings for UDP port 4992. **Open Network Diagnostics** helps narrow it down.
- **No audio?** Check **Settings → Radio Setup... → Audio**. See [[Audio Settings]] and [[Troubleshooting]].
- **Spectrum but no waterfall?** Wait a few seconds; the waterfall needs data from the radio before it starts drawing.
- **Connected but blank screen?** Open **Help → Support & Diagnostics...** to read the log. See [[Support and Logging]].
