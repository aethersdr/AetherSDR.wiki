# CW Decoder

AetherSDR includes a built-in CW (Morse code) decoder powered by [ggmorse](https://github.com/ggerganov/ggmorse) (MIT license). It automatically detects the CW tone pitch and keying speed, and displays decoded text in real time below the waterfall.

## How It Works

The decoder processes the received audio on a separate thread. It downsamples from 24kHz to 4kHz internally, detects the dominant tone frequency using a Short-Time FFT, then uses a Goertzel filter and timing analysis to decode Morse characters.

- **Auto pitch detection**: Scans 200-1200 Hz for the strongest tone
- **Auto speed detection**: Tries 5-55 WPM and picks the best fit
- **Cost function**: Measures how well the detected on/off timing matches ideal Morse ratios

## CW Decode Panel

When the mode is set to **CW** or **CWL**, a decode panel appears below the waterfall:

- **Stats bar**: Shows detected pitch (Hz) and speed (WPM)
- **Decoded text**: Scrolling text area with word wrap
- **CLR button**: Clears the decoded text

The panel auto-shows when entering CW mode and auto-hides when switching to other modes.

## Confidence Coloring

Decoded characters are color-coded by decode confidence (based on ggmorse's internal cost function):

| Color | Confidence | Cost Range | Meaning |
|-------|-----------|------------|---------|
| Green | High | < 0.15 | Clean, well-timed CW |
| Yellow | Medium | 0.15 - 0.35 | Slightly imperfect timing |
| Orange | Questionable | 0.35 - 0.60 | May be incorrect |
| Red | Low | 0.60 - 1.00 | Likely noise or bad decode |

Green text can be trusted. Yellow is usually correct. Orange and red should be read skeptically — they often appear during QSB, QRM, or with operators who have irregular spacing.

## Tips for Best Results

- **Tune accurately**: Center the CW signal in your filter passband. The decoder auto-detects the pitch, but a clean signal helps.
- **Use narrow filters**: CW filter widths of 200-500 Hz reduce noise and competing signals that confuse the decoder.
- **APF helps**: The Audio Peaking Filter (APF) narrows the audio around the CW pitch, giving the decoder a cleaner signal.
- **Strong signals decode best**: Weak signals near the noise floor produce mostly red/orange text. The decoder works best when the signal is clearly audible.
- **Speed range**: The decoder handles 5-55 WPM. Very fast CW (>40 WPM) or machine-generated CW with perfect timing decodes well. Hand-keyed CW with irregular spacing may produce more yellow/orange.

## Technical Details

- Library: [ggmorse](https://github.com/ggerganov/ggmorse) v0.1.0 by Georgi Gerganov (MIT license)
- Bundled directly — no external dependency
- Internal sample rate: 4kHz (decimated from 24kHz)
- Analysis window: 3 seconds
- Frame size: 128 samples at 4kHz (32ms per frame)
- CPU usage: negligible
- Runs on a dedicated worker thread — does not block audio playback
