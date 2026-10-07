# StreamDeck

AetherSDR drives the **Elgato Stream Deck+** directly over USB — no Elgato software and no plugin. Its eight LCD keys show their assigned action, and its four dials tune, adjust RIT/XIT, volume, power and more. Other Stream Deck models are not driven natively; use them through the control-surface software of your choice talking to the [[TCI Server]] or the [[Automation Bridge and MCP]].

> The Elgato Stream Deck and StreamController plugins that used to ship with AetherSDR have been removed (#5600). If you used them, set up a Stream Deck+ natively (below), or point your Stream Deck software at TCI or the automation bridge.

## Stream Deck+ (native)

Native Stream Deck+ support needs a build with HID support (hidapi).

1. Open **Radio Setup → Serial & Controllers**.
2. In **USB Control Surfaces**, tick **Enable HID encoders / StreamDeck+ (RC-28, PowerMate, ShuttleXpress, …)**.
3. **macOS:** allow AetherSDR under **System Settings → Privacy & Security → Input Monitoring** when asked.
4. **Linux:** install the udev rule from the source tree so your user can open the device:
   ```bash
   sudo cp packaging/linux/60-hid-encoders.rules /etc/udev/rules.d/
   sudo udevadm control --reload-rules && sudo udevadm trigger
   ```
   Then unplug and replug the Stream Deck+.

### LCD keys

**StreamDeck+ LCD Button Actions** assigns an action to each of the 8 keys (**Key 1–8**). The key's image updates on the device to show its action.

Available actions: None, Toggle TX (MOX), Toggle Tune, Toggle RIT on/off, Toggle XIT on/off, Clear RIT offset, Clear XIT offset, Step Size Up, Step Size Down, Toggle Mute, Toggle Slice Lock, Toggle APF, Cycle AGC Mode, Toggle Band Zoom, Toggle Segment Zoom, Next Slice, Previous Slice, Volume Up (+5), Volume Down (−5), Toggle Split, Monitor TX Frequency.

All keys start as **None**.

### Dials

**HID Encoder / StreamDeck+ Encoders** sets what each dial does when turned:

| Dial | Default |
|------|---------|
| Encoder 1 | Tune Slice |
| Encoder 2 | RIT (Receive Incremental Tuning) |
| Encoder 3 | XIT (Transmit Incremental Tuning) |
| Encoder 4 | Master Volume |

Other choices: Slice Audio Volume, Headphone Volume, AGC Threshold, APF Level, CW Speed, RF Power, None.

**StreamDeck+ Encoder Push Actions** sets what pressing each dial does:

| Dial | Default |
|------|---------|
| Encoder 1 push | Cycle Tuning Step |
| Encoder 2 push | Toggle RIT on/off |
| Encoder 3 push | Toggle XIT on/off |
| Encoder 4 push | None |

Other choices: Toggle TX (MOX), Toggle Mute, Lock Slice.

### Touch strip

The touch strip above the dials shows each dial's turn and push labels, with ON/OFF state for dials assigned to RIT or XIT.

## Other Stream Deck models

Other Stream Deck models (MK.2, XL, Mini, Pedal and so on) can still control AetherSDR, through software you choose — AetherSDR provides the protocol, not the button layer:

- **[[TCI Server]]** — the network protocol many radio-control plugins already speak.
- **[[Automation Bridge and MCP]]** — a local socket with verbs for reading state and operating controls.

## Troubleshooting

- **The Stream Deck+ does nothing.** Check that **Enable HID encoders / StreamDeck+** is ticked. If the checkbox is missing, this build has no HID support.
- **Linux: the device is not found.** Install the udev rule (above) and replug.
- **macOS: no response.** Allow Input Monitoring for AetherSDR.
- Turn on the **Ext Devices** log category (see [[Support and Logging]]) to see HID connection events.

## See also

- [[USB Control Surfaces]] — RC-28, PowerMate, Contour Shuttle and serial keying
- [[Ulanzi Dial]]
- [[MIDI Controller Mapping]]
