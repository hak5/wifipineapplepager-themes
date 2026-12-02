# Neon Biker Theme

An 80s synthwave and retrowave theme for the WiFi Pineapple Pager. Neon colour,
grid landscapes, palm trees and a cyberpunk aesthetic.

![Dashboard Preview](assets/dashboard/neon_biker_bg.png)

## ⚠️ Work in progress

**This is still the first theme I've made**, so things may not function right.
I'm learning as I go. Feedback and suggestions are welcome, and if you hit
something broken please open an issue.

I started by studying the original **wargames** theme to understand how Pager
themes work, then rebuilt it with my own synthwave look. Thanks to Hak5 for
making the theme system open enough to learn from.

## Compatibility

| | |
|---|---|
| **Firmware** | WiFi Pineapple Pager 2.1.0 |
| **Theme framework** | 0.9 |
| **Theme version** | 2.0.0 |

Still on 1.x firmware? Use a commit from before the 0.9 migration.

## Features

- Hot pink and cyan neon palette
- Synthwave grid backdrop on every screen
- Staggered dashboard icons with the section name alongside
- Seamless looping boot animation
- Spinning wheel on the payload launch dialog
- Solid dark panels behind dialogs and menus, so text stays readable over the
  grid art instead of fighting it

## Colour palette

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

Full palette is in `theme.json`.

## Installation

1. Copy the `neon-biker` folder to `/root/themes/` on your Pager
2. Go to **Settings → Display → Theme**
3. Select **neon-biker**

Or over SSH:

```bash
scp -r neon-biker root@172.16.52.1:/root/themes/
```

Themes in `/root/` survive a firmware upgrade.

## Known issues

- The splash screen before the theme loads cannot be changed. The firmware
  loads its own from a read-only partition, so the stock animation shows for
  about a second on every boot.
- Some of the newer 2.1.0 submenus are not reachable yet, including Bluetooth
  Settings, GPS Advanced Settings, WiGLE Mode and Live Channel View.
- The buttons-locked screen is still hard to read.

## Roadmap

- [ ] Pick up the remaining 2.1.0 submenus
- [ ] Rework the buttons-locked screen
- [ ] Custom menu icons with neon glow
- [ ] More backdrop variations per screen group

## Credits

- **Author:** [ZeroDayTrail](https://github.com/ZeroDayTrail)
- **Based on:** the original wargames theme by Hak5, studied to learn how Pager
  themes are put together
- **Inspiration:** synthwave and outrun, 80s neon

## License

MIT License. Use it and change it.
