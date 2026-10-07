# Callsign Lookup

AetherSDR can look up a station's name, location, grid square, licence class and photo on [QRZ.com](https://www.qrz.com/). Lookups appear in two places: the **Callsign Lookup** window, and a contact card that pops up in the CW decoder when it copies a station signing `DE <call>`.

Without a QRZ.com account, lookups still work at country level, using the prefix data AetherSDR ships for DXCC spot colouring.

## Setting up your QRZ.com account

Open **Radio Setup → QRZ & Callsigns** (in the **ONLINE & APPEARANCE** group).

**QRZ.com Account**

- **Enable QRZ callsign lookups**
- **Username (callsign):** and **Password:**
- **Test Login** checks the credentials and reports "Login OK" or why it failed.

An XML Logbook Data subscription on QRZ.com returns full details; a free account returns limited fields. The password is stored in your operating system's keychain, never in the settings file. On a build without keychain support it is kept for the current session only.

**Lookup Cache**

Looked-up callsigns are cached for **7 days**, together with station photos, so a busy net doesn't ask QRZ twice for the same station. The group shows how many entries are cached, and **Clear Cache** empties it.

## The Callsign Lookup window

Open it from **Tools → Callsign Lookup…** or press **Ctrl+Shift+L**.

Type a callsign and press **Lookup**. The card shows the callsign, licence class, name, location, grid, county, QSL methods (LoTW, eQSL, QSL) and the distance and bearing from your station, plus the station photo. Click the callsign to open its QRZ.com page.

The status line says where the answer came from: "Fetched from QRZ.com", or "From cache — fetched *n* day(s) ago". **Refresh** fetches fresh data from QRZ.com even if the callsign is cached.

If QRZ.com is not configured or doesn't answer, the card shows **prefix** data instead (country, continent and CQ zone) and says so.

## Contact card in the CW decoder

When the [[CW Decoder]] copies `DE <call>`, a compact contact card for that station appears beside the decoded text. It shows the name, location, grid and distance; click the callsign to open its QRZ.com page, and **✕** hides the card.

## Distance and bearing

Distance and bearing are measured from your own position: the radio's GPS fix when it has one, otherwise a grid square (the radio's, or the one on your own QRZ.com record). See [[AetherClock and GPS]].

## From a spot

Right-click any spot on the panadapter and choose **Lookup on QRZ** to open that station's qrz.com page in your browser. See [[SpotHub]].

See also: [[CW Decoder]], [[SpotHub]], [[Radio Setup]].
