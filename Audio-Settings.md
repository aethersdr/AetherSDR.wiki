# Audio Settings

Audio settings live on the **Audio** page of Radio Setup (**Settings → Radio Setup… → RECEIVE & TRANSMIT → Audio**; on macOS **AetherSDR → Preferences…**). See [[Radio Setup]].

## Radio Audio Outputs

These control the physical audio outputs on the radio itself, for speakers or headphones plugged into the radio.

| Output | Control | Command |
|--------|---------|---------|
| **Line Out** | Gain slider (0–100) + Mute | `mixer lineout gain N` / `mixer lineout mute 0\|1` |
| **Headphone** | Gain slider (0–100) + Mute | `mixer headphone gain N` / `mixer headphone mute 0\|1` |
| **Front Speaker** | Mute only (models with a built-in speaker, the "M" models) | `mixer front_speaker mute 0\|1` |

On radios without one of these outputs, the matching controls are dimmed with the reason in the tooltip.

## Audio Compression (SmartLink)

Over SmartLink the radio's audio can be Opus-compressed to save bandwidth.

| Setting | LAN | SmartLink (WAN) |
|---------|-----|-----------------|
| **Uncompressed** (default) | Uncompressed | Uncompressed |
| **Auto** | Uncompressed | Opus |
| **Opus** | Opus | Opus |

- Opus must be chosen explicitly; the default is Uncompressed.
- The setting affects both receive audio and PC-microphone transmit audio.
- On a LAN connection the radio may ignore an Opus request and send uncompressed audio anyway.
- See [[Low Bandwidth Connections]] for when to use it.

## Smooth packet loss

**Smooth packet loss (conceal dropped audio packets)** is **on by default**. When a UDP audio packet from the radio is lost, AetherSDR fades the gap to silence (uncompressed audio) or uses Opus's own concealment (Opus audio) instead of splicing the next packet straight in. This removes the high-pitched click you otherwise hear on lossy Wi-Fi, VPN or SmartLink links. Concealment covers up to about 80 ms; a longer gap drops to clean silence.

## Prevent system sleep

**Prevent system sleep while connected** (off by default) stops the computer idling into sleep while a radio is connected, so long sessions keep their network and audio streams alive.

## PC Audio Devices

### Input and Output

Choose the computer's microphone (**Input**) and speaker (**Output**) devices. The selection is saved and restored at startup, and you can switch devices while connected.

AetherSDR handles sample-rate conversion itself. The microphone is captured at whatever rate the device offers, processed at 48 kHz, and converted once to the radio's transport rate. The PC microphone is used for transmit when the radio's mic source is **PC** (see [Mic Source Selection](#mic-source-selection)).

### When a device is plugged in or removed

When the operating system adds or removes an audio device, an **Audio Device Detected** dialog offers to switch PC audio to the new device or keep the current one, with a **Don't ask me again** option. It does not appear while your selected device is still available. Turn it on or off with **Prompt on Audio Device Changes** (on by default).

### Audio Boost

**Audio Boost** (Enabled / Disabled, off by default) applies a fixed software gain boost to PC speaker audio, for setups where AGC-controlled audio is quieter than you would like.

### Audio Buffer

**Audio Buffer** sets how much received audio AetherSDR holds before playing it. The default is **100 ms**, adjustable from 50 to 1000 ms. Increase it if audio stutters over a VPN or SmartLink link with a lot of jitter; lower values reduce latency on a clean LAN. The **Audio Health** page in **Tools → Network Diagnostics…** shows the buffer level live — see [[Runtime Monitor]].

## Recording

The **Recording** group controls QSO recording from the record and play buttons on the VFO flag and in AetherRX/AetherTX.

| Setting | Meaning |
|---------|---------|
| **Record Mode** | **Client Side** (default) records on this computer; **Radio Side** uses the radio's own recorder |
| **Save to** | Folder for client-side recordings |
| **Auto-record on TX** | Start recording automatically when you transmit |
| **Idle timeout** | Stop recording after this many seconds of inactivity (10–3600 s, default 120 s) |

- Client-side recordings include the CW you send, so a QSO that switches between voice and CW stays in one file.
- Each recording is a 24 kHz or 48 kHz WAV, depending on the source, and never overwrites an existing file.
- Client-side recording needs PC Audio. With PC Audio off, AetherSDR refuses with "PC Audio Required for Client-Side Recording" rather than writing an empty file.
- On radios without a radio-side recorder, **Radio Side** is dimmed with the reason, and the record buttons record on this computer instead.

## Mic Source Selection

On a FlexRadio the microphone source is chosen in the P/CW applet:

| Source | Description |
|--------|-------------|
| **MIC** | Front-panel microphone jack |
| **BAL** | Rear balanced input |
| **LINE** | Rear line input |
| **ACC** | Accessory connector |
| **PC** | The computer microphone selected above, streamed to the radio |

AetherTX (the client-side transmit processing chain) works only on audio from the computer, so it needs **PC** selected. If another source is selected, the Aetherial Audio applet says so and shows how to fix it — see [[Aetherial Audio]].

## Volume and mute

- **AF slider** (VFO flag or RX applet) — the slice's audio level, 0–100.
- **Mute button** — single-click mutes or unmutes this slice; double-click mutes or unmutes all of your slices. **Radio Setup → Appearance & Behavior → Single-click delay** sets how long AetherSDR waits to tell a single click from a double click (0 makes single clicks instant and turns off the double-click action).
- Slice mute belongs to the radio, so it is not restored by AetherSDR on reconnect.
- **Title-bar speaker icon and master slider** always show the path you are actually hearing: with **PC Audio** on they show and control the computer's mute and level; with PC Audio off they show the radio's Line Out mute and level, including changes made by another Multi-Flex client.
- The title-bar headphone controls follow the radio's headphone output, and are dimmed on radios that have none.

## See also

- [[DAX Virtual Audio]] — audio to and from digital-mode programs
- [[Aetherial Audio]] — AetherRX and AetherTX processing chains
- [[Troubleshooting]] — no audio, empty device lists
