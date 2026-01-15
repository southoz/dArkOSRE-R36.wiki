# Basics of dArkOS EmulationStation FCAMOD

**EmulationStation-FCAMOD** is a customised fork of the open-source EmulationStation frontend, specifically optimised for ArkOS (a Linux-based operating system for retro handheld devices like the G80CA). This mod enhances performance with faster loading times for large game libraries, broader theme support (including tools like ThemeMaster for downloading themes), and advanced features such as per-system or per-game emulator core overrides. It's the primary interface you'll interact with in ArkOS, allowing you to browse game systems, launch titles, manage settings, and customise your experience.

ArkOS uses EmulationStation-FCAMOD to organise your ROMs into systems (e.g., NES, PlayStation, Arcade), scrape metadata (artwork, descriptions), and provide a clean, controller-friendly UI. On the G80CA (an RK3326-based handheld similar to the R36S or RG351MP), controls are mapped to match typical retro handheld layouts, with the Function (FN) button serving as a global hotkey modifier for system-wide shortcuts.

## Getting Started
1. **Boot into EmulationStation**: After installing dArkOS and powering on your G80CA, you'll automatically enter EmulationStation. If it's your first boot, it may prompt you to configure your controller (follow on-screen instructions to map buttons).
2. **Browsing Systems and Games**: Systems appear as a carousel or list (depending on your theme). Use the D-Pad or left analogue stick to navigate. Highlight a system and press the confirm button to enter its game list.
3. **Launching a Game**: Highlight a game and press the confirm button to start it in the appropriate emulator (e.g., RetroArch for most systems).
4. **Accessing Menus**: Press **Start** to open the main EmulationStation menu for options like UI settings, scraping games, or quitting. For dArkOS-specific settings (e.g., Wi-Fi, Bluetooth, file manager), navigate to the **Options** section in the interface.
5. **Exiting Games**: While in a game, use the hotkey combo (typically **Start + Select**) to return to EmulationStation. This varies slightly by emulator—see emulator-specific hotkeys on the respective Wiki page.
6. **Customization**:
   - **Themes**: Go to Start > UI Settings > Theme Set to change themes. Use ThemeMaster (accessible via Options > Advanced) to download more.
   - **Scraping**: Start > Scraper to fetch game artwork and info from online databases.
   - **Favorites**: Highlight a game and press **Y** to add/remove from Favorites (appears as a system in the list).
   - **Game Options**: Highlight a game and press **Select** to edit metadata, delete, or generate files (e.g., .m3u for multi-disc PS1 games).

## Key Features of FCAMOD
- **Core Overrides**: Right-click a system or game (or use game options) to switch emulator cores (e.g., from libretro to standalone for better performance).
- **Performance Tweaks**: Handles thousands of games without lag, ideal for large SD card collections.
- **Integration with dArkOS**: Seamless access to tools like PortMaster (for installing ports/games) and file management.

## Navigation and Control Table

<p align="center">
<img width="204" height="320" alt="image" src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/Front.png" />  <img width="204" height="320" alt="image" src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/rear.png" />
</p>

The table below lists the G80CA buttons relevant to navigating and controlling EmulationStation-FCAMOD. Mappings are based on the device's Nintendo-style layout (A on right, B on bottom, X on top, Y on left). The Function (R3) button is used as a modifier for system shortcuts, but basic navigation uses standard buttons. Images are referenced from the dArkOS-G80CA-RE wiki for visual reference.

| Button    | Action in EmulationStation | Description/Notes |
|-----------|----------------------------|-------------------|
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_up.png" alt="D-Pad Up" height="50"> | Navigate Up | Move up in game lists, menus, or system carousels. |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_down.png" alt="D-Pad Down" height="50"> | Navigate Down | Move down in lists or menus. |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_left.png" alt="D-Pad Left" height="50"> | Navigate Left / Previous System | Move left in carousels or jump to previous system/letter. |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_right.png" alt="D-Pad Right" height="50"> | Navigate Right / Next System | Move right in carousels or jump to next system/letter. |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_a.png" alt="Button A" height="50"> | Confirm / Select | Launch a game, enter a menu, or confirm actions (e.g., in settings). |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_b.png" alt="Button B" height="50"> | Back / Cancel | Exit a menu, go back to previous screen, or cancel operations. |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_x.png" alt="Button X" height="50"> | Pick Random Game | Selects and highlights a random game in the current list. |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_y.png" alt="Button Y" height="50"> | Toggle Favorite | Add/remove the highlighted game to/from Favorites. |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_start.png" alt="Button Start" height="50"> | Open Main Menu | Access EmulationStation menu for UI settings, scraper, quit, etc. |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_select.png" alt="Button Select" height="50"> | Game Options/Screensaver | Open context menu for the highlighted game (edit metadata, delete, etc.). |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_l1.png" alt="Button L1" height="50"> | Page Up / Jump Previous | Scroll up a page in lists or jump to the previous alphabet letter in game lists. |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_r1.png" alt="Button R1" height="50"> | Page Down / Jump Next | Scroll down a page or jump to next letter. |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_r3.png" alt="Thumb Right" height="50"> | (System Shortcut Modifier) | dArkOS-wide hotkey for Brightness, Gamma and Volume Controls. See [Wiki](https://github.com/southoz/dArkOS-G80CA-RE/wiki/Audio-and-Screen-Control) for details |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/thumb_left.png" alt="Thumb Left" height="50"> | Alternate Navigation | Analogue movement for scrolling lists (smoother than D-Pad for large collections). |

**Notes on Table**:
- Controls are based on standard EmulationStation mappings adapted for the G80CA's layout and dArkOS defaults. If you've remapped inputs (via Start > Input Device Settings), actions may differ.
- In file manager (Options > File Manager): L1/R1 for page up/down, X/Y for actions like copy/delete.
- For kid/kiosk mode: Use Konami code (Up, Up, Down, Down, Left, Right, Left, Right, B, A on left analogue) to exit.

## Common Hotkeys (dArkOS-Wide, Including During Games)
These use the **Right Analogue Stick - R3** button as the modifier on G80CA/R36S devices:
- **R3 + R1**: Increase volume. Hold for incremental changes. Affects all audio output (games, menus, system sounds).
- **R3 + L1**: Decrease volume. Hold for incremental changes.
- **R3 + L3**: Toggle mute. Silences all audio output. Press again (with R3) to unmute.
- **R3 + D-Pad Up or R2**: Increase brightness. Hold for incremental changes. Brightens the screen for better visibility in bright environments.
- **R3 + D-Pad Down or L2**: Decrease brightness. Hold for incremental changes. Dims the screen to save battery or reduce eye strain in low-light conditions.
- **R3 + D-Pad Right**: Increase gamma. Tap for incremental changes. Adjusts screen gamma (range: 0.4 to 1.8). Adjustments are not permanent and reset to 1.0 on reboot.
- **R3 + D-Pad Left**: Decrease gamma. Tap for incremental changes. Adjusts screen gamma (range: 0.4 to 1.8). Adjustments are not permanent and reset to 1.0 on reboot.

## Tips and Troubleshooting
- **Controller Config**: If buttons feel off, go to Start > Input Device Settings to remap.
- **Hotkey Change**: If you prefer Select over FN as the hotkey, access RetroArch settings (FN + X) and change the menu button.
- **Large Libraries**: Enable "Parse Gamelists Only" (Start > Advanced) for faster loading.
- **Resources**: Check the [ArkOS Wiki](https://github.com/christianhaitian/arkos/wiki) for more, or community forums like r/R36S on Reddit.
- **Updates**: Use Options > Update ArkOS for the latest features.