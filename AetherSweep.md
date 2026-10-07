# AetherSweep

AetherSweep is AetherSDR's in-panadapter SWR sweep. It steps a 1 W tune
carrier across the current TX band, reads SWR at each step, and draws the
curve directly on the panadapter, with the resonance point and the usable
bandwidth marked.

## Quick start

1. Make the slice on the band you want to sweep the **TX slice**, with its
   panadapter visible.
2. Open the panadapter overlay's **ANT** panel.
3. Optionally tick **Limit range** and set **From** / **To** (see below).
4. Click **Start Sweep**. The panadapter widens to show the whole band and the
   curve is drawn as the sweep runs. Press **Esc** to stop early.
5. When it finishes, the slice frequency, tune power and panadapter range are
   put back as they were.
6. **Save CSV** exports the result; **Clear Sweep** removes the overlay.

The sweep can also be started from `Tools → Start SWR Scan…`, which sweeps the
whole band on the TX slice.

### Licence confirmation

Before a sweep transmits, a modal "Antenna SWR Sweep — License Confirmation"
explains that it sends a 1 W tune carrier at several frequencies across the
band, and that you are responsible for checking the band is clear and for
complying with your licence. Tick **Remember my answer** to skip it next time
from the ANT panel. `Tools → Start SWR Scan…` always shows it.

## What gets swept

- The current band, narrowed to the active regional band plan, minus a 5 kHz
  guard at each edge.
- Fixed **20 kHz** steps, up to 260 points.
- **Limit range** (off by default) confines the sweep to **From** / **To**.
  The fields start at the band edges, and the range can only narrow the sweep,
  never extend it past the band plan.

## Reading the overlay

| Visual | Meaning |
|---|---|
| Background shading | Green for SWR 1.0–1.5, amber for 1.5–2.0, red above 2.0, with grid lines at 1.5, 2, 3, 5 and 10 |
| Amber curve and dots | Measured SWR at each step |
| Notches at each end | Sweep start and end |
| Dashed vertical line | The frequency being measured right now |
| Green caret and circle | Resonance — the lowest SWR measured |
| Bracket spans along the bottom | Bandwidth where SWR ≤ 1.5 (green) and ≤ 2.0 (amber), drawn once the sweep is complete |

The corner readout shows:

- `SWR 1.23:1` — the best SWR (with `RUN` while sweeping)
- `Res 14.185 MHz` — the resonant frequency, followed by the meter source
  (`TGXL BYPASS` or `RADIO`) when a TGXL is present
- `BW 1.5 180 kHz  2.0 320 kHz` — the bandwidth at SWR ≤ 1.5 and ≤ 2.0, after
  the sweep completes

## Save CSV

**Save CSV** in the ANT panel exports the most recent completed sweep with
the header `Frequency (Hz),SWR`. The suggested file is
`swr_sweep_<band>_<YYYYMMDD>_<HHMMSS>.csv` in your Documents folder. It is
refused while a sweep is running, and when there is no sweep to save.

## When a sweep refuses to start

A message explains the reason. AetherSweep will not start when:

- No radio is connected, or split is active.
- The slice is not the TX slice, the TX slice is locked, or it has no visible
  panadapter.
- The radio is already transmitting or tuning.
- A **Power Genius XL** is in OPERATE. Put it in STANDBY first.
- The frequency is outside a supported amateur band, or on **60 m**, which is
  channelized.
- The band is wider than the radio can show in one panadapter, needs more
  than 260 points, or the limited range is too narrow to measure.

> **Other amplifiers are not checked.** AetherSweep only knows about the
> PGXL. If you have an ACOM, SPE, VK3AMP, KPA1500 or any other amplifier in
> line, put it in standby or bypass yourself before sweeping. See
> [[Amplifiers]].

## TGXL bypass

If a 4O3A Tuner Genius XL is present and in OPERATE, AetherSweep puts it into
**BYPASS** automatically before applying RF, waits for the relays to settle,
and reads SWR from the radio — so you measure the antenna and feedline, not
the tuner's match. The tuner is returned to its previous state after the
sweep. If the tuner does not confirm bypass, the sweep stops before
transmitting.

## Settings

| Key | Description |
|---|---|
| `SwrSweepLicenseConfirmed` | Set when you accept the licence confirmation with **Remember my answer** |

## Limitations

- The sweep power is fixed at 1 W.
- Resolution is the 20 kHz step. Use **Limit range** to concentrate on part
  of the band.
- One slice at a time: the sweep runs on the TX slice.

See also: [[Panadapter Controls]] for the overlay panels;
[[TGXL Tuner Control]] for the tuner.
