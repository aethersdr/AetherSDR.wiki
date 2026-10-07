# Profile Management

Profiles save and restore FlexRadio state. AetherSDR supports all three SmartSDR profile types, and profiles are stored **on the radio**, so they are shared with SmartSDR and other clients.

Profiles are a FlexRadio feature. The Profiles menu, Profile Manager and PROF applet are hidden when another kind of radio is connected.

AetherSDR's own preferences (layout, display, controllers) are separate and stay on your computer — see [[Settings and Backups]].

## Profiles Menu

**Profiles** in the menu bar:

- **Profile Manager…** — open the management dialog
- **Import/Export Profiles…** — back up or restore the radio's profile database as a SmartSDR `.ssdr_cfg` package
- the list of global profiles — click one to load it; the check mark follows the radio's active global profile

## Profile Types

### Global Profiles
Save the whole radio state: panadapters, slices, frequencies, modes, filters, DSP, antennas and so on. Loading a global profile changes everything at once.

### Transmit Profiles
TX settings: power, EQ, compressor, mic settings. Keep several for different operating (contest, ragchew, digital).

### Microphone Profiles
Mic input settings: source, gain, bias, boost and compander level. Useful when you switch microphones.

## Profile Manager

**Profiles → Profile Manager…** opens a non-modal window that remembers its size and position. Tabs: **Global**, **Transmit**, **Microphone**, **Auto-Save**.

On each profile tab:

- **New Profile Name** — type a name for a new profile
- **Load** (or double-click) — apply the selected profile
- **Save** (Global tab) — save the current state to the selected profile, or to a new one using the name field
- **Create** (Transmit and Microphone tabs) — create a new profile. The radio cannot overwrite an existing TX or Mic profile directly; changes to the active one are captured by Auto-Save. If you try to create a name that already exists, AetherSDR tells you so and, if Auto-Save is off, offers **Enable Auto-Save**.
- **Delete** — remove the selected profile, after confirmation

A status line reports what the radio did: "Saving "<name>"…", "Saved profile "<name>".", "Radio refused save of …", "Not connected — cannot save …", or "No response from the radio …". A blank name field never overwrites the highlighted profile.

### Auto-Save

With **Auto-save profile changes** enabled on the Auto-Save tab, changes you make to TX and Mic settings are saved to the active TX and Mic profiles as you go.

## PROF applet (Profile Switcher)

The **PROF** applet ("Profile Switcher", in the Station group of the applet button bar, closed by default) has three drop-downs — **Global**, **TX** and **Mic**. Picking an entry loads that profile immediately. It follows the radio's active profiles, including changes made by other clients.

## Import / Export (`.ssdr_cfg`)

**Profiles → Import/Export Profiles…** moves profile libraries between radios, and between SmartSDR for Windows and AetherSDR, using SmartSDR-compatible `.ssdr_cfg` backup packages. **Both directions are carried out by the radio**; AetherSDR transfers the package but never edits its contents.

### Export

1. On the **Export** tab, tick the **Radio Database Categories** to include: Global Profiles, TX Profiles and MIC Profiles (ticked by default), Memories, Preferences, TNF, XVTR and USB Cables. **Select All** ticks everything.
2. Choose a **Destination** (default name `ASDR_Config_<timestamp>_v<version>.ssdr_cfg`).
3. Click **Export**. The radio builds the package and AetherSDR saves it.

### Import

1. On the **Import** tab, choose the **Configuration Package** and click **Import**.
2. A confirmation shows the package's firmware version against the radio's, and warns that:
   - imported profiles, memories and other settings can replace matching items on the radio, including defaults;
   - packages from newer firmware may fail or leave the radio database in an unexpected state;
   - packages that include Preferences can close or reopen slices and panadapters.
3. **Export Backup First** saves a backup of the radio before you go ahead; **Import** uploads the package and the radio applies it. Profile lists refresh when it finishes.

### Restrictions

- A FlexRadio must be connected.
- Not available over SmartLink — use a direct LAN connection.
- Not available while transmitting (MOX, TUNE, PTT).

## Workspaces and profiles

If you use the experimental [[Workspace Canvas]], a workspace can be bound to a global profile (**View → Workspace Canvas → Workspaces → Bind to radio profile**), so recalling that profile also switches the screen layout.

## Multi-Flex

While a global profile is being restored, AetherSDR holds back its own slice, panadapter and waterfall changes until the radio has finished, so another client's profile load is not disturbed. See [[Multi-Flex]].

## Commands

Profile operations are carried out by the radio:

- `profile global save "name"` / `load` / `delete`
- `profile transmit create "name"` / `save` / `delete`
- `profile mic create "name"` / `save` / `delete`

## See also

- [[Memory Channels]]
- [[Settings and Backups]] — AetherSDR's own settings on this computer
