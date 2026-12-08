# Bito-TATE-Arcade

An EmulationStation theme for **Batocera**, made for arcade cabinets with a **vertical (portrait / TATE) screen**.

Scope, on purpose:

- **Portrait screens only.** It is not designed for landscape screens and will look wrong on them.
- **Arcade systems only.** It is for vertical arcade games (Pac-Man, Galaga, Donkey Kong, Dig Dug, Frogger, Qix…).
- **Desktop-size screens only.** No handheld or small-screen layouts.
- **Batocera first.** RetroBat, KNULLI and REG-Linux use Batocera's EmulationStation, so it may work there too (untested).

Reference layout: 1080 x 1920 (9:16).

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
in the `md_image` and `md_video` blocks of `theme.xml`, and enlarge the box.

The artwork has no place for the game logo (marquee) or the description, so they are not shown.

## Tuning

The `<variables>` block at the top of `theme.xml`:

| Variable | What it does |
|---|---|
| `videoDelay` | Seconds the screenshot is shown before the gameplay video starts |
| `listFontSize` | Game list font size |
| `listLineSpacing` | Row height = tallest glyph x this value |
| `colText`, `colGold`, `colSelectedText`, `colDark` | Colours |

Batocera sizes fonts from the **shorter** screen side (1080 on a 1080 x 1920 screen): pixels = `fontSize` x 1080.

## Files

| File | Purpose |
|---|---|
| `art/overlay.png` | Full-screen frame, 1080 x 1920. The CRT window (x155–927, y276–1161) is transparent, so the screenshot/video shows through it. |
| `art/selector.png` | 800 x 64 highlight bar with arrow. The text area is transparent. |
| `art/bg.png` | Plain background behind everything |
| `fonts/Bitcount-Regular.ttf` | Static copy of Google Fonts "Bitcount" Regular, SIL Open Font License (see `fonts/OFL-Bitcount.txt`) |

## Status

- [x] Game list: one consistent layout for every arcade system
- [ ] System selection screen (currently a placeholder)
- [ ] Layouts for other portrait screen shapes (10:16, 3:4)
- [ ] Theme licence

## Licence

The font is licensed under the SIL Open Font License 1.1 (`fonts/OFL-Bitcount.txt`).
The licence for the rest of the theme is still to be decided.
