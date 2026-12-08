# Bito-TATE-Arcade

An EmulationStation theme for **Batocera**, made for arcade cabinets with a **vertical (portrait / TATE) screen**.

Scope, on purpose:

- **Portrait screens only.** It is not designed for landscape screens and will look wrong on them.
- **Arcade systems only.** It is for vertical arcade games (Pac-Man, Galaga, Donkey Kong, Dig Dug, Frogger, Qix…).
- **Desktop-size screens only.** No handheld or small-screen layouts.
- **Batocera first.** RetroBat, KNULLI and REG-Linux use Batocera's EmulationStation, so it may work there too (untested).

Screen: 16:9 monitor turned to portrait, for example 1080 x 1920. Other screen shapes are not supported yet.

> Work in progress. See the status notes below.

## Installation

Copy (or `git clone`) this folder into `/userdata/themes/` so you get `/userdata/themes/Bito-TATE-Arcade/theme.xml`.
Then choose it under **UI Settings → Theme Set**.

Your screen must already be rotated to portrait in Batocera (for example `display.rotate=1` or `display.rotate=3`
in `batocera.conf`, depending on which way your monitor is turned).

## Game list

Every game list uses one layout: a screenshot or gameplay video inside the CRT window, with the game list below it.
The theme sets `defaultView="detailed"` and defines no other game list views, so Batocera always uses this layout,
whatever **Gamelist View Style** is set to.

Video and screenshot are fitted inside the CRT window with their aspect ratio kept, so nothing is cut off. Spare room
stays black. To fill the whole window instead (stretched, with the bezel hiding the edges), replace `<maxSize>` with `<size>`
in the `md_video` block of `theme.xml`, and enlarge the box. (The video element shows both the screenshot and the video.)

Games without a screenshot show a **NO SIGNAL** screen (`art/nosignal.png`) in the CRT window. If the game has a
video, it replaces the NO SIGNAL screen after the delay, the same way it replaces a screenshot.

The artwork has no place for the game logo (marquee) or the description, so they are not shown.

## System screen

The system screen uses the same cabinet frame. The CRT window shows the selected system's full name (for example
FINAL BURN NEO) and its game count. The systems are listed in the lower panel, styled like the game list.
No logo images are used: everything is text in the Bitcount font. Requires Batocera 39 or later.

Most cabinets only have one or two systems (for example FBNeo plus Favorites), so this screen is kept simple.

The frame stays still while you move through the list, as long as **UI Settings → List Transition** is on **Auto**
(the default). On **Slide**, Batocera slides the whole frame each time the selection changes.

## Tuning

The `<variables>` block at the top of `theme.xml`:

| Variable | What it does |
|---|---|
| `videoDelay` | Seconds the screenshot is shown before the gameplay video starts |
| `listFontSize` | Game list font size |
| `listLineSpacing` | Row height = tallest glyph x this value |
| `systemNameFontSize` | Size of the system name in the CRT window on the system screen |
| `colText`, `colGold`, `colSelectedText`, `colDark` | Colours |

Batocera sizes fonts from the **shorter** screen side (1080 on a 1080 x 1920 screen): pixels = `fontSize` x 1080.

## Files

| File | Purpose |
|---|---|
| `art/overlay.png` | Full-screen frame, 1080 x 1920. The CRT window (x155–927, y276–1161) is transparent, so the screenshot/video shows through it. |
| `art/selector.png` | 800 x 64 highlight bar with arrow. The text area is transparent. |
| `art/bg.png` | Plain background behind everything |
| `art/nosignal.png` | 715 x 819 "NO SIGNAL" screen shown in the CRT window when a game has no screenshot |
| `fonts/Bitcount-Regular.ttf` | Static copy of Google Fonts "Bitcount" Regular, SIL Open Font License (see `fonts/OFL-Bitcount.txt`) |

## Status

- [x] Game list: one consistent layout for every arcade system
- [x] NO SIGNAL screen for games without a screenshot
- [x] System screen in the same frame, text only
- [x] Theme licence

First release supports 16:9 portrait screens only (1080 x 1920 and other 9:16 resolutions).

## Licence

The theme (`theme.xml` and everything in `art/`) is licensed under
[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/): you may share and adapt it with credit,
not for commercial use, and adaptations must use the same licence. See `LICENSE`.

The Bitcount font is not covered by that licence: it is under the SIL Open Font License 1.1 (`fonts/OFL-Bitcount.txt`).
