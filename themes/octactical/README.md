# Octactical

- **Theme Name:** Octactical
- **Author:** J. Hayward ([@jrhayward93](https://github.com/jrhayward93))
- **Version:** 1.0.0
- **Theme Framework Version:** 0.9 (tested on current WiFi Pineapple Pager firmware)
- **Base Theme Credit:** Built on top of the official Hak5 `wargames` v2.0.0 theme layout and component structure.

## Description & Inspiration
**Octactical** is a minimalist tactical dark theme built around a deep obsidian (`#0B0E14`), luminous neon purple (`#7C4DFF` / `#B28CFF`), and electric cyan (`#00E5FF`) palette — featuring a cheeky Cyber-Octopus mascot juggling a mini cyberdeck, dual-antenna Wi-Fi RF unit, glowing pineapple, and a tactical Rubber Ducky in shades.

*Creator's Note: This is my first Pager theme build and community submission — I'm a hardware enthusiast learning as I go, built with AI-assisted artwork and scripting, and tested directly on my own WiFi Pineapple Pager. Feedback and suggestions are always welcome!*

Designed for high contrast and clean readability across **every** screen on the WiFi Pineapple Pager:
- Custom Main Dashboard with obsidian tactical grid, corner brackets, neon purple idle diamonds, and electric cyan selection halos
- 4-frame animated tactical boot sequence with segmented progress bar
- Custom Lock Screen, Buttons Locked screen, and 4-frame animated loading spinner
- Full OS restyle across **PineAP**, **Settings**, **Alerts** (purple/cyan tactical radar sweep), **Payloads**, **Pager Portal**, **Recon**, **Payload Log**, **Power Radar**, **Dialogs**, **Toggles**, and all **6 On-Screen Keyboards**

## Previews

| Main Dashboard | Boot Sequence |
| :---: | :---: |
| ![Dashboard](screenshots/dashboard.png) | ![Boot](screenshots/boot.png) |

| PineAP | Settings |
| :---: | :---: |
| ![PineAP](screenshots/pineap.png) | ![Settings](screenshots/settings.png) |

| Alerts Radar | Payloads |
| :---: | :---: |
| ![Alerts](screenshots/alerts.png) | ![Payloads](screenshots/payloads.png) |

| Pager Portal | On-Screen Keyboard |
| :---: | :---: |
| ![Portal](screenshots/portal.png) | ![Keyboard](screenshots/keyboard.png) |

| Lock Screen | |
| :---: | :---: |
| ![Lock Screen](screenshots/lock.png) | |

## Installation
Copy the `octactical` folder to `/mmc/root/themes/` (or `/root/themes/`) on your WiFi Pineapple Pager, then select **octactical** under **Settings -> General -> Theme**.

## Known Limitations
- Built for **Theme Framework Version 0.9**. Earlier firmware versions missing Pager Portal or Bluetooth Recon menus may ignore newer menu keys safely.
- When replacing an already-active copy of the theme, reboot or toggle themes once so cached UI canvases refresh.