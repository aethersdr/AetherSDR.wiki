# Wiki Style Guide

How AetherSDR documentation pages are laid out and written. Every page follows the same skeleton, so readers know where to look, and contributors (human or AI) know what to write. The approach borrows from the [ArchWiki style guide](https://wiki.archlinux.org/title/Help:Style), the [Home Assistant documentation templates](https://developers.home-assistant.io/docs/documenting/create-page) and the [Diátaxis](https://diataxis.fr/) framework.

## Page Types

Each page is mainly one of four kinds. Don't mix them on one page; link instead.

| Type | Answers | Examples |
|------|---------|----------|
| **Tutorial** | "Teach me" — a guided first experience with a guaranteed result | [[Your First Session]], [[Before You Transmit]] |
| **How-to / feature guide** | "Help me do X" — setup and use of one feature | [[CAT Control]], [[Split Operation]], [[Hermes-Lite 2]] |
| **Reference** | "Look it up" — complete, dry, accurate tables | [[Menu Reference]], [[Keyboard Shortcuts]] |
| **Explanation** | "Help me understand" — background and trade-offs | [[DSP Noise Mitigation]], [[GPU Rendering]] |

**Landing pages** (for example [[FlexRadio]], [[Linux]], [[macOS]], [[Windows]], [[Supported Radios]]) are a second way in: they are organized by the reader's situation and link across all four types.

## Page Skeleton

Sections appear in this order. Omit a section that has nothing in it; never leave an empty heading.

```markdown
# Page Title

> **Status:** Experimental · **Applies to:** Hermes-Lite 2 · **Platforms:** Linux, macOS, Windows

One or two untitled introductory paragraphs: what this is and why you'd use it.

## Requirements
## Setup
## Using <the feature>        (one or more task-oriented sections)
## Reference                   (tables of controls, settings, ranges, defaults)
## Known issues
## Troubleshooting
## See also
```

### Status banner

The banner is a single blockquote line directly under the title. Include it when support differs by radio or platform, or when the feature is not fully supported. Leave it out of pages that apply everywhere.

- **Status** is one of: **Supported** · **Early** · **Experimental** · **Experimental, receive-only** · **Off by default**. These match the README's hardware tiers.
- **Mixed support:** when a page covers families at different tiers, **Status** gives the tier of the best-supported family (usually FlexRadio), and **Applies to** marks every other family with its own tier in brackets, for example `FlexRadio, Hermes-Lite 2 (experimental), Networked Icom (early; IC-7300MK2 supported)`.
- **Applies to** names the radio families the page covers: FlexRadio, Hermes-Lite 2, Networked Icom, ANAN-G2, RTL-SDR, KiwiSDR/Web-888, Demo. Use "All radios" when it has no limits.
- **Platforms** is included only when something is platform-limited. For example, MNR is macOS only, and BNR is Linux and Windows.

### Known issues vs Troubleshooting

These are separate sections and must not be merged.

- **Known issues** lists unsolved problems and current limitations. **Every entry links its open GitHub issue** in this form: `Short description of the symptom ([#1234](https://github.com/aethersdr/AetherSDR/issues/1234)).` When the issue closes, the entry is deleted. Don't write dates or version numbers into an entry; the linked issue carries that history.
- **Troubleshooting** covers problems that have a fix. Write each one as a `###` heading naming the **symptom** as the user experiences it, followed by the likely cause and numbered steps to fix it:

```markdown
### No audio from the speaker

The PC Audio path is off, or the wrong output device is selected.

1. Check the title-bar speaker icon: ...
2. Open **Settings → Radio Setup... → Audio** and ...
```

### See also

`See also` comes last. It holds wiki links first, then external links. Never call it "External links" or "More resources".

## Writing Rules

- **Describe current behaviour.** No "previously", no "as of v26.x", no history. A one-time behaviour change that existing users will notice goes in a callout that starts `> **Upgrading from an older version:**`.
- **Use exact UI names in bold**, with menu paths written as **Tools → PSK Reporter...** and settings as **Settings → Radio Setup... → Peripherals**. Check them against `src/gui/MainWindow_Menus.cpp`.
- **Wiki links** use the page title: `[[Page Title]]`. Link source docs with full GitHub URLs, such as `https://github.com/aethersdr/AetherSDR/blob/main/docs/HERMES.md`.
- **Spelling and voice:** British spelling (colour, behaviour), second person, short sentences.
- **Never invent a fact.** If you can't verify it against the source, leave it out.
- **Settings** live in `AetherSDR.db`. See [[Settings and Backups]].

## See also

- [[Contributing Guide]]
- [[AI-Assisted Development]]
- [Diátaxis](https://diataxis.fr/)
- [ArchWiki: Help:Style](https://wiki.archlinux.org/title/Help:Style)
