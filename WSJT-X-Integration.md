# WSJT-X Integration

WSJT-X (and JTDX, JS8Call and similar programs) needs two things from AetherSDR: **rig control** (frequency, mode, PTT) and **audio**. There are two ways to provide them:

| Route | Rig control | Audio | Platforms |
|---|---|---|---|
| **TCI** (simplest) | [[TCI Server]] | Same TCI connection | Linux, macOS, Windows |
| **CAT + DAX** | [[CAT Control]] (Hamlib NET rigctl) | [[DAX Virtual Audio]] devices | Linux and macOS (FlexRadio) |

On Windows AetherSDR does not ship a DAX audio driver, so use TCI there (or FlexRadio's own SmartSDR DAX).

## Option 1: TCI

1. In AetherSDR, enable the TCI server: **Settings → Autostart TCI with AetherSDR**, or the **Enabled** button in the **TCI** applet. The default port is **50001**.
2. In WSJT-X, open **File → Settings → Radio**:
   - **Rig:** `Expert Electronics (TCI)` (needs a WSJT-X build with TCI support, such as WSJT-X Improved or WSJT-X 3.x)
   - **Network Server:** `localhost:50001`
   - **PTT Method:** `CAT`
3. Click **Test CAT**; it turns green.

Audio flows over the TCI connection, so no sound-card devices need setting up. PC Audio does not have to be on in AetherSDR for WSJT-X to receive audio. WSJT-X's **Pwr** slider acts as a digital attenuator on the transmitted audio.

Several WSJT-X instances can share one TCI server. Each one keys the slice it asked for, and a refused PTT is reported back so WSJT-X shows "TCI failed to set ptt" instead of keying the wrong slice. See [[TCI Server]].

## Option 2: CAT and DAX (Linux and macOS)

### 1. AetherSDR

1. Put the slice in **DIGU** mode.
2. Give the slice a DAX channel: VFO widget → **DAX** tab → channel **1**.
3. Turn on **DAX**: the **Enabled** button in the **DAX** applet, or **Settings → Autostart DAX with AetherSDR**.
4. Turn on **CAT**: pop out the **CAT** applet, enable a **Rigctld** port (port **4532** on a fresh install) and switch the master **Enabled** on, or use **Settings → Autostart CAT with AetherSDR**.

### 2. WSJT-X audio

**File → Settings → Audio**:

- **Soundcard Input:** **AetherSDR DAX 1**
- **Soundcard Output:** **AetherSDR TX**

### 3. WSJT-X radio

**File → Settings → Radio**:

- **Rig:** `Hamlib NET rigctl`
- **Network Server:** `127.0.0.1:4532`
- **PTT Method:** `CAT`

Click **Test CAT**; it turns green.

### 4. Verify

- FT8 signals appear in the WSJT-X waterfall, and the **DAX 1** meter in the DAX applet moves.
- Click **Tune** in WSJT-X: the radio keys and the TX applet shows power.

## Several instances at once

Run one WSJT-X (or JTDX, JS8Call, fldigi …) per slice. Give each its own CAT port with a different **VFO A** slice, and its own DAX channel. For example:

| Program | CAT port | VFO A | Audio input |
|---|---|---|---|
| WSJT-X #1 | 4532 | A | AetherSDR DAX 1 |
| WSJT-X #2 | 4533 | B | AetherSDR DAX 2 |

Split is reported per CAT client, so every instance can use **Split Operation: Fake It**. Band changes from WSJT-X move the panadapter when the new frequency is off-screen or on another band; a tune within the visible span moves only the slice.

## Decode spotting

AetherSDR can listen to WSJT-X's UDP decode messages and put the stations it decodes on the panadapter. Each spot lands on the band of the WSJT-X instance that reported it. See the WSJT-X tab on the [[SpotHub]] page for filters (CQ, CQ POTA, Calling Me) and colours.

## Troubleshooting

- **Nothing decodes:** check the slice is in DIGU, has a DAX channel, and that WSJT-X's input is that DAX device (not your microphone). With TCI, check WSJT-X is connected to the right port.
- **Test CAT takes a while:** normal. WSJT-X runs a test sequence on first connect.
- **PTT does nothing:** the PTT method must be `CAT`. Make sure the intended slice holds TX (red TX badge).
- **Frequency does not follow:** the port in WSJT-X must match an enabled CAT port, and the master CAT switch must be on.
- **"Error in Sound Input":** DAX was switched off. Turn it back on and restart WSJT-X.
- **TX audio does not reach the radio:** WSJT-X output must be **AetherSDR TX**, and the TX slice must be in DIGU.

See also: [[CAT Control]], [[DAX Virtual Audio]], [[TCI Server]], [[SpotHub]], [[PSK Reporter Map]].
