# Settings and Backups

AetherSDR keeps its own client-side settings — window layout, applet choices, display preferences, spot sources, controller mappings and so on — in a single SQLite database on your computer. Settings that belong to the radio (profiles, memories, TX settings, antenna choices on a FlexRadio) stay on the radio and are not touched by anything on this page.

This page covers where the database lives, how it is protected, how to inspect or repair it, and how to reset it properly.

## Where settings live

The settings store is a file called `AetherSDR.db` in AetherSDR's configuration folder:

| Platform | Configuration folder |
|----------|----------------------|
| **Linux** | `~/.config/AetherSDR/` |
| **macOS** | `~/Library/Preferences/AetherSDR/` |
| **Windows** | `%LOCALAPPDATA%\AetherSDR\` |

The same folder also holds:

| Item | What it is |
|------|------------|
| `AetherSDR.db` (plus `-wal` / `-shm` while running) | The settings database |
| `AetherSDR.settings` | The old XML settings file, kept as a frozen snapshot after the upgrade (see below) |
| `settings-backups/` | Verified automatic backups of the database |
| `settings-quarantine/` | Where a damaged database is moved if one is ever found |
| `logs/` | Application logs and support bundles — see [[Support and Logging]] |

To print the exact database path on your machine, run `AetherSDR --config path` (see [Command-line access](#command-line-access-aethersdr---config)).

MIDI controller mappings are still kept in their own `midi.settings` file in the same folder.

## Passwords and tokens are kept in the OS keychain

Credentials are **never** written to the settings database. AetherSDR stores them in the operating system's credential store (Keychain on macOS, Credential Manager on Windows, the desktop keyring on Linux):

- SmartLink sign-in (refresh token)
- MQTT broker password
- Agent automation (MCP) access token
- Copy Assist remote-server API key
- KiwiSDR / Web-888 receiver passwords
- Networked Icom user password
- QRZ.com password
- Access codes for 4O3A peripherals (TGXL, PGXL, Antenna Genius)

The Linux AppImage and the Windows builds include keychain support. On a build without it, these credentials are kept for the current session only and must be re-entered after each restart; nothing falls back to plain text.

## How the store protects itself

- **Saves are transactional.** Only the settings you changed are written, in one transaction. A crash mid-save cannot leave a half-written file.
- **Integrity check at startup.** The database is checked every time AetherSDR starts.
- **Verified automatic backups** go into `settings-backups/`. Each backup is checked before it counts:
  - one right after the upgrade from the old XML file (`*-postmigration.db`);
  - at most one a week (`*-auto.db`, the last 5 kept);
  - one immediately before **Reset Settings** removes anything (`*-prereset.db`, the last 3 kept).
- **Automatic recovery.** If the database is ever found to be genuinely corrupt, it is moved to `settings-quarantine/` with a timestamp, the newest verified backup is restored, and AetherSDR shows a notice naming the backup and how old it is. If no usable backup exists, the frozen XML snapshot is imported instead.
- **Permission and lock problems are not treated as corruption.** If the file cannot be opened because of permissions, a lock held by another process, read-only storage or a disk error, AetherSDR leaves the file exactly as it is, reports the problem and refuses to save for that session. A later launch can then retry without anything having been rolled back.
- **Newer stores open read-only.** If you run an older AetherSDR against a database written by a newer version, the older version can read it but will not save to it.

Bookmarks and band-stack entries are saved the moment you make them, so a crash cannot lose them.

Radio-specific state for radios that do not remember it themselves (for example the [[Hermes-Lite 2]]'s per-band drive and gain, nicknames and band stacks) is stored as one document per radio and feature inside the same database.

> **Upgrading from an older version**
>
> Releases before the SQLite store kept settings in an XML file, `AetherSDR.settings`. On the first launch of a newer version:
>
> - The XML file is imported automatically and verified key by key, then **left in place, untouched**, as a frozen snapshot of your settings on upgrade day.
> - The MQTT password, the automation-bridge token and the Copy Assist remote API key are moved out of the settings and into the OS keychain.
> - If you roll back to an older release, it finds your settings as they were on upgrade day. Changes made in the newer version stay with the newer version.
> - If an older release then writes to the XML file, the next launch of the newer version shows a one-time notice that those changes were not carried forward. Settings are never merged in either direction.

## Settings Browser

**Settings → Settings Browser…** lets you look through and edit the whole store from inside the app.

- The left tree lists the scopes: **App Settings**, the **Station** section, and under **Radios** each radio's stored feature documents.
- **Filter keys and values…** narrows the table as you type (case-insensitive).
- **Add Key…**, **Delete**, **Refresh** and **Export Sanitized…** sit below the table.
- Values stored as `True`/`False` get a True/False picker instead of free text. Feature documents open in a viewer; **Edit Raw JSON…** validates the JSON before saving.
- Credential-shaped values are masked and read-only.
- **Export Sanitized…** writes a secret-redacted dump for diagnosis. It is not a restorable backup.

> Edits in the Settings Browser apply immediately and bypass each feature's own validation. Prefer the feature's normal controls when one exists.

## Command-line access (`AetherSDR --config`)

`AetherSDR --config <command>` reads or changes the settings store without starting the GUI. It is the escape hatch when a bad stored value (for example a window placed off-screen) stops AetherSDR from starting normally.

| Command | What it does |
|---------|--------------|
| `list [prefix]` | Print every setting as `key<TAB>value`, optionally only keys starting with `prefix` |
| `get <key>` | Print one value (exit code 2 if the key does not exist) |
| `set <key> <value>` | Create or change a setting |
| `unset <key>` | Delete a setting |
| `export` | Sanitized dump of the whole store, secrets redacted (diagnostic output, not a backup) |
| `features [family]` | List radio-scoped feature documents (sanitized) |
| `path` | Print the database path |

Notes:

- Run it from a terminal, using the same program you normally launch, for example `./AetherSDR-*.AppImage --config path` on Linux or `/Applications/AetherSDR.app/Contents/MacOS/AetherSDR --config path` on macOS.
- `set` and `unset` confirm the change by reading it back from the file, and report an error if it did not stick (for example when the store is read-only).
- Credentials cannot be created with `set`. Enter them in the app, which stores them in the keychain.
- An AetherSDR that is already running keeps its own copy of the settings in memory and will not see command-line changes until it is restarted. Quit AetherSDR before editing.
- Advanced: the `AETHER_SETTINGS_DIR` environment variable points AetherSDR (and `--config`) at a different configuration folder.

## Resetting settings

Use **Settings → Reset Settings…** to return AetherSDR to a first-run state.

1. A confirmation lists exactly which files will be removed and where the backup will be written.
2. A verified `*-prereset.db` backup is written to `settings-backups/`.
3. AetherSDR removes the settings database, the frozen XML snapshot and its leftovers, the NR2 FFTW wisdom cache, the rolling automatic backups and anything in quarantine. The pre-reset backups are kept.
4. AetherSDR then quits, so nothing is written back. Start it again to begin fresh.

Settings stored on the radio are not affected.

### Deleting `AetherSDR.db` is not a reset

If you delete `AetherSDR.db` by hand, the next launch finds the frozen `AetherSDR.settings` snapshot and imports it again, restoring your settings as they were on upgrade day. Use **Reset Settings…** for a real factory reset, or `AetherSDR --config unset <key>` to remove a single troublesome value.

### Restoring a backup

The files in `settings-backups/` are complete SQLite databases. To go back to one by hand, quit AetherSDR, keep a copy of the current `AetherSDR.db` somewhere safe, then copy the backup you want over `AetherSDR.db` (and delete any `AetherSDR.db-wal` / `AetherSDR.db-shm` files beside it).

## Client settings vs radio profiles

The settings store holds **this computer's** preferences. FlexRadio global, TX and microphone profiles, memories and other radio-side configuration are stored on the radio. To back those up or move them between SmartSDR and AetherSDR, use **Profiles → Import/Export Profiles…** — see [[Profile Management]].

## See also

- [[Support and Logging]] — logs, the support bundle (which includes a sanitized copy of your settings) and File an Issue
- [[Troubleshooting]]
- [[Profile Management]]
