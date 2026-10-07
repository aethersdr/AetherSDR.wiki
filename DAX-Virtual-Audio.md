# DAX Virtual Audio

DAX (Digital Audio eXchange) creates virtual audio devices on your computer that digital-mode programs (WSJT-X, fldigi, JS8Call, VARA and others) use as their sound card. Receive audio flows from a slice to the program, and the program's transmit audio flows back to the radio, all through AetherSDR with no cables.

DAX is a **FlexRadio** feature. On other radio families the DAX applet, menu entry and overlay button are hidden; use the [[TCI Server]] for audio there.

## Devices

AetherSDR offers **up to eight RX channels plus one TX channel**. The number of RX channels follows the connected radio's slice capacity (for example 8 on a FLEX-6700, 4 on a FLEX-6600 or 8600, 2 on a FLEX-6300 or 6400). Rows and devices above that number are not shown.

| Device | Direction | Purpose |
|---|---|---|
| **AetherSDR DAX 1** … **DAX 8** | Capture (input) | Receive audio from whichever slice is assigned that DAX channel |
| **AetherSDR TX** | Playback (output) | Transmit audio to the radio |

## Platform support

| Platform | DAX |
|---|---|
| **Linux** | Built in. Needs PipeWire. Receive channels are native PipeWire streams; they also show up through PipeWire's PulseAudio and JACK layers. |
| **macOS** | Built in, through the **DAX Virtual Audio Driver** that ships in the AetherSDR DMG; install it from there. If it is missing, enabling DAX shows "DAX Audio Driver Missing". |
| **Windows** | No built-in DAX driver. The DAX applet says "No built-in DAX driver on Windows. Use TCI, or SmartSDR DAX." Use the [[TCI Server]] (audio and CAT over one connection), or FlexRadio's own SmartSDR DAX. |

On Linux, check the devices with:

```bash
pactl list sources short | grep aethersdr   # DAX 1..N capture devices
pactl list sinks short   | grep aethersdr   # TX device
```

Stale devices left by a crash are cleaned up the next time DAX starts.

## Turning DAX on

- The **DAX Audio** applet (applet-tray button **DAX**) has a **DAX: Enabled / Disabled** button at the bottom.
- **Settings → Autostart DAX with AetherSDR** is the same setting: while it is on, DAX starts every time you connect. This menu entry is not shown on Windows.

## The DAX Audio applet

Each RX row shows **DAX n:**, the slice currently assigned to that channel (or "—"), and a combined **level meter and gain slider**. The **TX:** row shows which slice holds transmit and the gain applied to audio coming from your program. Gains are saved per channel.

## Assigning a slice to a DAX channel

The radio sends a slice's audio to the DAX channel set on that slice. Choose it on the slice's **VFO widget → DAX tab** (**DAX Ch**). The channel list follows the radio's capacity, and a slice on a channel the radio cannot back shows **Off**.

The panadapter overlay's **DAX** flyout is for IQ instead: it holds **IQ Ch** and the **WFM** button (see [[DAX IQ Streaming]]).

## Transmit audio

When a digital program transmits in a digital mode (DIGU, DIGL), its audio from **AetherSDR TX** goes to the radio. Voice modes use your microphone. You don't switch anything by hand.

## Wiring WSJT-X (Linux and macOS)

1. Put the slice in **DIGU** and set its DAX channel to **1**.
2. Turn DAX on, and turn on a **Rigctld** CAT port (see [[CAT Control]]).
3. In WSJT-X, **File → Settings → Audio**: Input **AetherSDR DAX 1**, Output **AetherSDR TX**.
4. **Settings → Radio**: Rig `Hamlib NET rigctl`, Network Server `127.0.0.1:4532`, PTT Method `CAT`.

Full walk-through: [[WSJT-X Integration]].

## Other programs

| Program | Modes | Audio in | Audio out | Rig control |
|---|---|---|---|---|
| **WSJT-X / JTDX** | FT8, FT4, JT65, Q65, WSPR | AetherSDR DAX n | AetherSDR TX | Rigctld CAT port, or TCI |
| **fldigi** | PSK, RTTY, MFSK, CW, … | AetherSDR DAX n | AetherSDR TX | Rigctld CAT port |
| **JS8Call** | JS8 | AetherSDR DAX n | AetherSDR TX | Rigctld CAT port |
| **VARA HF/FM** | VARA | AetherSDR DAX n | AetherSDR TX | Rigctld CAT port |
| **Dire Wolf** | APRS, packet | AetherSDR DAX n | AetherSDR TX | — |

For packet and APRS you may not need an external modem at all: see [[AetherModem Packet Radio]].

For two programs on two slices, give each its own DAX channel and its own CAT port (with a different **VFO A** slice).

## Troubleshooting

- **No audio in the program:** the slice needs a DAX channel and the program must read that channel's device. On Linux, `pactl list source-outputs` shows what each program is reading.
- **TX audio does not reach the radio:** the program's output must be **AetherSDR TX**, and the TX slice must be in a digital mode.
- **A DAX row is missing:** the connected radio has fewer slices than that channel number.
- **"Error in Sound Input" in WSJT-X:** DAX was switched off. Turn it back on and restart the program.
- **Windows:** use the [[TCI Server]] instead.

See also: [[DAX IQ Streaming]], [[CAT Control]], [[TCI Server]], [[WSJT-X Integration]].
