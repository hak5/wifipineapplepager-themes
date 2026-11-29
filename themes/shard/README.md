# Shard

| | |
|---|---|
| **Theme name** | Shard (`shard`) |
| **Author** | RootJunky |
| **Version** | 1.0.0 |
| **Firmware** | Hak5 WiFi Pineapple Pager firmware **2.1.0** · theme framework 0.9 · built from the stock Wargames theme v2.0.0 |

## Description / inspiration
A loud, colourful, sharp-edged redesign of the whole Pager. It doesn't reskin the stock
layout: Shard moves things around. Everything is made of slanted tiles, cut-corner
panels and glass "shards" in seven colours (cyan, pink, lime, orange, violet, sun
yellow and coral red) on a deep indigo base. Each part of the Pager has its own colour,
and that colour follows you from the home tile into its screens:

| Section | Colour |
|---|---|
| Pager Portal | violet |
| Alerts | orange |
| Payloads | pink |
| Recon | cyan |
| PineAP | lime |
| Settings | yellow |

## What changed vs. stock
- **Home**: a 3x2 grid of big slanted tiles, one colour per function, numbered 01-06.
  The selected tile fills with its colour and gets a drop shard and a white flash corner.
- **Settings / PineAP menus (20 screens)**: the panes are **swapped**. The item list
  is now on the left. The categories are a colour-coded rail on the right, and each row
  has its own colour chip. The active category is shown as a solid tab in that colour.
  The **d-pad is mirrored to match**: press **LEFT** to open a category (and LEFT again
  on an item for its help screen); press **RIGHT** (or B) to go back to the rail.
- **List screens** (Payloads, Alerts, Recon payloads, all Pager Portal screens):
  the list moved to the left edge and the artwork panel moved to the right.
- **Selection**: every selectable row gets a slanted highlight bar (a coloured blade on
  the left, an indigo body, a baseline and a sharp cut end). The selected text is sun
  yellow. The old pointer arrows are gone.
- **Switches**: new slanted switches. ON is a solid lime track with a dark knob on the
  right. OFF is a dark outlined track with a pink knob on the left. The greyed preview
  switches use dim indigo. **Radios** are diamonds and **checkboxes** are square with a
  lime check.
- **Header**: an angled title with a coloured underline, plus a slanted status strip
  behind the status icons. The help hint (`?>`) moved next to the title.
- **Dialogs**: cut-corner panels in their kind's colour (info = cyan, warning = orange,
  error = red, confirm = violet), sharp buttons and a shard spinner.
- **Keyboards**: all 6 layouts redrawn with cut-corner keys, each row in its own colour.
  The key geometry is identical to stock.
- **System**: SHARD boot animation, lock screens, battery, too-hot and dimming warnings,
  update screens and QR screens (the QR codes are kept pixel-exact).

## Palette (theme.json)
- `blue` (normal text) = near white
- `yellow` (selected) = sun yellow
- `gray` = lavender grey
- `green` = lime, `magenta` = pink, `cyan` = cyan, `orange` = orange, `purple` = violet,
  `red` = coral red
- `black` = deep indigo ink. It's used for the dark text on bright rail tabs and on the
  lock screen card.

## How it was made
All artwork is original and drawn with code (Python/Pillow scripts), including the
angular SHARD lettering and every icon. Keyboard key positions are taken from the stock
Wargames layouts, so every key stays on the firmware's hit box.

## Known limitations
- Tested on a WiFi Pineapple Pager running firmware 2.1.0. Hak5 does not guarantee
  theme compatibility across firmware versions.
- The new layouts move many menu items. Long values that the firmware fills in at run
  time, such as very long SSIDs or payload names, may run under the category rail or
  the art panel on the right.
- Up/down on the home grid steps through the tiles in order (01 → 06), as on stock.
  The firmware has no row-to-row navigation.
- Screen text (menu items, values) is drawn by the firmware in its own font. Only the
  artwork uses the angular Shard lettering.
- Unofficial fan theme. It contains no third-party logos or artwork; everything is drawn
  with code.

## Install
Copy the folder (or unzip the package) to `/root/themes/shard/` on the Pager and select
it under Settings → Display → Theme.
