# Neon Biker Theme

An 80s synthwave and retrowave theme for the WiFi Pineapple Pager: neon colour,
grid landscapes, and a cyberpunk aesthetic, built to stay readable on a 61 mm
480x222 panel in daylight.

![Dashboard Preview](assets/dashboard/neon_biker_bg.png)

## Compatibility

| | |
|---|---|
| **Firmware** | WiFi Pineapple Pager 2.1.0 |
| **Theme framework** | 0.9 |
| **Theme version** | 2.0.0 |

Versions 1.x of this theme targeted framework 0.5 and firmware 1.x. If you are
still on 1.x firmware, use a commit from before the 0.9 migration.

## Features

- Hot pink and cyan neon palette, 30 named colours
- Synthwave grid plate behind every list and dashboard screen
- Staggered dashboard icons with the section name set flush left
- 12-frame boot animation built as a seamless loop
- Spinning five-spoke wheel on the payload launch dialog
- Custom battery indicator and status bars, 6 variants including Bluetooth recon
- 151 components and 187 assets, covering 56 generic menus

## Readability

The original art leans on half-transparent scanline panels, which look right on
a flat background and fall apart over a detailed one: the screen behind a dialog
shows through the gaps and you end up reading two menus at once. Every panel in
this theme is composited onto the palette black with a faint scanline, so the
CRT texture survives but nothing bleeds through.

Text was measured rather than eyeballed. Current worst case anywhere in the
theme is 5.5:1, the red X on a Cancel button, which clears WCAG AA for large
text. Most body text runs between 9:1 and 18:1.

## Colour palette

The full palette is 30 colours in `theme.json`. The ones that carry the look:

| Colour | RGB | Hex | Usage |
|-------|-----|-----|-------|
| Cyan | 0, 255, 255 | `#00FFFF` | Primary accent |
| Magenta | 255, 20, 147 | `#FF1493` | Highlights |
| Purple | 148, 0, 211 | `#9400D3` | Tertiary accent |
| Blue | 0, 200, 255 | `#00C8FF` | Secondary accent, body text |
| Green | 0, 255, 150 | `#00FF96` | Success states |
| Red | 255, 50, 100 | `#FF3264` | Alerts, danger |
| Yellow | 255, 255, 100 | `#FFFF64` | Warnings, selected rows |
| Orange | 214, 133, 39 | `#D68527` | Selected dashboard icons |
| Soft white | 230, 230, 220 | `#E6E6DC` | List row labels |
| Black | 10, 10, 20 | `#0A0A14` | Panel and dialog base |

Assets are recoloured by the firmware on luminance, not per channel, so a cyan
source asset and a white one both recolour cleanly. Keep source art bright and
monochrome if you intend to recolour it.

## Installation

1. Copy the `neon-biker` folder to `/root/themes/` on your Pager
2. Go to **Settings → Display → Theme**
3. Select **neon-biker**

Or over SSH:

```bash
scp -r neon-biker root@172.16.52.1:/root/themes/
```

To replace an existing copy without leaving stale assets behind:

```bash
scp -r neon-biker root@172.16.52.1:/root/themes/neon-biker.new \
  && ssh root@172.16.52.1 "rm -rf /root/themes/neon-biker \
     && mv /root/themes/neon-biker.new /root/themes/neon-biker \
     && service pineapplepager restart"
```

Themes in `/root/` survive a firmware upgrade.

## Known issues

- **The pre-theme boot splash cannot be themed.** The firmware loads its own
  splash from `/rom/lib/pager/themes/wargames` before any theme is read. That
  path is a read-only squashfs layer, so the stock animation shows for about a
  second on every boot no matter what a theme does.
- **51 shared components from 2.1.0 have not been adopted yet.** Some newer
  submenu items are therefore unreachable, including Bluetooth Settings, GPS
  Advanced Settings, Re-auth Client, WiGLE Mode, Censor Mode and Live Channel
  View. Adopting them wholesale would overwrite customised components, so this
  is a deliberate hold rather than an oversight.
- **`buttons_locked.png` and `lock_screen.png` are still dim veils.** That is
  intentional for a lock screen, but the red text on the pale padlock reads
  poorly and is due a pass.

## Roadmap

- [ ] Targeted adoption of the 2.1.0 submenu components
- [ ] Rework the buttons-locked screen for contrast
- [ ] Custom menu icons with neon glow
- [ ] More plate variations per screen group

## Credits

- **Author:** [ZeroDayTrail](https://github.com/ZeroDayTrail)
- **Based on:** the original wargames theme by Hak5, studied to learn how Pager
  themes are put together
- **Inspiration:** synthwave and outrun, 80s neon

## License

MIT License. Use it and change it.
