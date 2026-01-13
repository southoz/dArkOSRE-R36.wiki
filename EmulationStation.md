# Basics of ArkOS EmulationStation FCAMOD

**EmulationStation-FCAMOD** is a customized fork of the open-source EmulationStation frontend, specifically optimized for ArkOS (a Linux-based operating system for retro handheld devices like the G80CA). This mod enhances performance with faster loading times for large game libraries, broader theme support (including tools like ThemeMaster for downloading themes), and advanced features such as per-system or per-game emulator core overrides. It's the primary interface you'll interact with in ArkOS, allowing you to browse game systems, launch titles, manage settings, and customize your experience.

ArkOS uses EmulationStation-FCAMOD to organize your ROMs into systems (e.g., NES, PlayStation, Arcade), scrape metadata (artwork, descriptions), and provide a clean, controller-friendly UI. On the G80CA (an RK3326-based handheld similar to the R36S or RG351MP), controls are mapped to match typical retro handheld layouts, with the Function (FN) button serving as a global hotkey modifier for system-wide shortcuts.

## Getting Started
1. **Boot into EmulationStation**: After installing ArkOS and powering on your G80CA, you'll automatically enter EmulationStation. If it's your first boot, it may prompt you to configure your controller (follow on-screen instructions to map buttons).
2. **Browsing Systems and Games**: Systems appear as a carousel or list (depending on your theme). Use the D-Pad or left analog stick to navigate. Highlight a system and press the confirm button to enter its game list.
3. **Launching a Game**: Highlight a game and press the confirm button to start it in the appropriate emulator (e.g., RetroArch for most systems).
4. **Accessing Menus**: Press **Start** to open the main EmulationStation menu for options like UI settings, scraping games, or quitting. For ArkOS-specific settings (e.g., Wi-Fi, Bluetooth, file manager), navigate to the **Options** section in the interface.
5. **Exiting Games**: While in a game, use the hotkey combo (typically **FN + Start** twice) to return to EmulationStation. This varies slightly by emulator—see emulator-specific hotkeys below.
6. **Customization**:
   - **Themes**: Go to Start > UI Settings > Theme Set to change themes. Use ThemeMaster (accessible via Options > Advanced) to download more.
   - **Scraping**: Start > Scraper to fetch game artwork and info from online databases.
   - **Favorites**: Highlight a game and press **Y** to add/remove from Favorites (appears as a system in the list).
   - **Game Options**: Highlight a game and press **Select** to edit metadata, delete, or generate files (e.g., .m3u for multi-disc PS1 games).

## Key Features of FCAMOD
- **Core Overrides**: Right-click a system or game (or use game options) to switch emulator cores (e.g., from libretro to standalone for better performance).
- **Performance Tweaks**: Handles thousands of games without lag, ideal for large SD card collections.
- **Integration with ArkOS**: Seamless access to tools like PortMaster (for installing ports/games) and file management.

## Navigation and Control Table
The table below lists the G80CA buttons relevant to navigating and controlling EmulationStation-FCAMOD. Mappings are based on the device's Nintendo-style layout (A on right, B on bottom, X on top, Y on left). The Function (FN) button is used as a modifier for system shortcuts, but basic navigation uses standard buttons. Images are referenced from the dArkOS-G80CA-RE wiki for visual reference.

| Button | Image | Action in EmulationStation | Description/Notes |
|--------|-------|----------------------------|-------------------|
| D-Pad Up | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_up.png" alt="D-Pad Up" style="max-height:50px;"> | Navigate Up | Move up in game lists, menus, or system carousels. |
| D-Pad Down | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_down.png" alt="D-Pad Down" style="max-height:50px;"> | Navigate Down | Move down in lists or menus. |
| D-Pad Left | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_left.png" alt="D-Pad Left" style="max-height:50px;"> | Navigate Left / Previous System | Move left in carousels or jump to previous system/letter. |
| D-Pad Right | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_right.png" alt="D-Pad Right" style="max-height:50px;"> | Navigate Right / Next System | Move right in carousels or jump to next system/letter. |
| A (Right) | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_a.png" alt="Button A" style="max-height:50px;"> | Confirm / Select | Launch a game, enter a menu, or confirm actions (e.g., in settings). |
| B (Bottom) | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_b.png" alt="Button B" style="max-height:50px;"> | Back / Cancel | Exit a menu, go back to previous screen, or cancel operations. |
| X (Top) | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_x.png" alt="Button X" style="max-height:50px;"> | Pick Random Game | Selects and highlights a random game in the current list. |
| Y (Left) | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_y.png" alt="Button Y" style="max-height:50px;"> | Toggle Favorite | Add/remove the highlighted game to/from Favorites. |
| Start | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_start.png" alt="Button Start" style="max-height:50px;"> | Open Main Menu | Access EmulationStation menu for UI settings, scraper, quit, etc. |
| Select | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_select.png" alt="Button Select" style="max-height:50px;"> | Game Options | Open context menu for the highlighted game (edit metadata, delete, etc.). |
| L1 | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_l1.png" alt="Button L1" style="max-height:50px;"> | Page Up / Jump Previous | Scroll up a page in lists or jump to previous alphabet letter in game lists. |
| R1 | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_r1.png" alt="Button R1" style="max-height:50px;"> | Page Down / Jump Next | Scroll down a page or jump to next letter. |
| L2 | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_l2.png" alt="Button L2" style="max-height:50px;"> | (Emulator-Specific) | Not used in ES interface; often for emulator menus (e.g., screen swap in Drastic). |
| R2 | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_r2.png" alt="Button R2" style="max-height:50px;"> | (Emulator-Specific) | Not used in ES; used in emulators (e.g., fast forward toggle). |
| L3 (Left Thumb Press) | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/thumb_left.png" alt="Thumb Left" style="max-height:50px;"> | (Emulator-Specific) | Not standard in ES; may open menus in some emulators. |
| R3 (Right Thumb Press) | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/thumb_right.png" alt="Thumb Right" style="max-height:50px;"> | (System Shortcut Modifier) | Hold + D-Pad/Power for brightness or shutdown (ArkOS-wide, not ES-specific). |
| Function (FN) | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_F1.png" alt="Button F1" style="max-height:50px;"> | Hotkey Modifier | Hold for system shortcuts (e.g., FN + D-Pad Up/Down for brightness; FN + Start x2 to exit games). Not directly used in ES navigation. |
| Left Analog | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/thumb_left.png" alt="Thumb Left" style="max-height:50px;"> | Alternate Navigation | Analog movement for scrolling lists (smoother than D-Pad for large collections). |
| Right Analog | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/thumb_right.png" alt="Thumb Right" style="max-height:50px;"> | (Emulator-Specific) | Not used in ES; often for mouse/stylus in emulators. |

**Notes on Table**:
- Controls are based on standard EmulationStation mappings adapted for the G80CA's layout and ArkOS defaults. If you've remapped inputs (via Start > Input Device Settings), actions may differ.
- In file manager (Options > File Manager): L1/R1 for page up/down, X/Y for actions like copy/delete.
- For kid/kiosk mode: Use Konami code (Up, Up, Down, Down, Left, Right, Left, Right, B, A on left analog) to exit.

## Common Hotkeys (ArkOS-Wide, Including During Games)
These use the **Function (FN)** button as the modifier on G80CA/R36S devices:
- **FN + D-Pad Up/Down**: Adjust screen brightness.
- **FN + Power**: Access settings menu or safe shutdown (hold for shutdown).
- **FN + Select (hold)**: Turn screen off (press any button to wake).
- **FN + Start (twice)**: Exit game back to EmulationStation.
- **FN + R1**: Quick save state.
- **FN + L1**: Quick load state.
- **FN + A**: Pause/resume game.
- **FN + B**: Restart game or access RetroArch menu.
- **FN + Left Stick Press**: Toggle fast forward.

Emulator-specific examples:
- **Drastic (DS)**: R2 to swap screens, L2 for single/dual view, Right Stick for stylus.
- **PPSSPP (PSP)**: Right Stick Press for menu.
- **RetroArch**: FN for fast forward hold.

## Tips and Troubleshooting
- **Controller Config**: If buttons feel off, go to Start > Input Device Settings to remap.
- **Hotkey Change**: If you prefer Select over FN as the hotkey, access RetroArch settings (FN + X) and change the menu button.
- **Large Libraries**: Enable "Parse Gamelists Only" (Start > Advanced) for faster loading.
- **Resources**: Check the [ArkOS Wiki](https://github.com/christianhaitian/arkos/wiki) for more, or community forums like r/R36S on Reddit.
- **Updates**: Use Options > Update ArkOS for the latest features.

Happy gaming! If issues arise, report them on the dArkOS-G80CA-RE GitHub. 🎮