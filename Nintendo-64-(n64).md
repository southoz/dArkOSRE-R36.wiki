# Mupen64Plus Emulator Guide for G80CA

## Emulator Details

| Emulator| [mupen64plus](https://github.com/mupen64plus) |
|-------------|------------------------------|
| Version | 2.0 |
| Plugin | Rice |
| ArkOS Details | [Christians GitHub](https://github.com/christianhaitian/arkos/wiki/ArkOS-Emulators-and-Ports-information#nintendo-64) |
| EASYROMS Folder | n64 |
| Linux Path | /roms/n64 |


The Rice video plugin, while fast, does not support on-screen display of mupen64plus messages, including save state, load state, and increment state.

***
## Ergonomics

When using a real N64 joystick, there are two modes: Analogue and Z Trigger or D-Pad and Left Trigger. For this reason, Z Trigger is mapped to L1 and Left Trigger is mapped to L2. This mapping makes the G80CA-MB more ergonomic.

<p align="center">
<img width="925" height="238" alt="image" src="https://github.com/user-attachments/assets/147b6bdd-cc83-49d3-aab6-0df96f06c2c6" />
<p>

***
## Controls

<p align="center">
<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/85e703f7-f69a-488d-8d4c-66825913562c" />
</p>

### EmulationStation Controls

| Button | Image | Action in EmulationStation | Description/Notes |
|--------|-------|----------------------------|-------------------|
| D-Pad Up | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_up.png" alt="D-Pad Up" height="50"> | Navigate Up | Move up in game lists, menus, or system carousels. |
| D-Pad Down | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_down.png" alt="D-Pad Down" height="50"> | Navigate Down | Move down in lists or menus. |
| D-Pad Left | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_left.png" alt="D-Pad Left" height="50"> | Navigate Left / Previous System | Move left in carousels or jump to previous system/letter. |
| D-Pad Right | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_right.png" alt="D-Pad Right" height="50"> | Navigate Right / Next System | Move right in carousels or jump to next system/letter. |
| A (Right) | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_a.png" alt="Button A" height="50"> | Confirm / Select | Launch a game, enter a menu, or confirm actions (e.g., in settings). |
| B (Bottom) | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_b.png" alt="Button B" height="50"> | Back / Cancel | Exit a menu, go back to previous screen, or cancel operations. |
| X (Top) | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_x.png" alt="Button X" height="50"> | Pick Random Game | Selects and highlights a random game in the current list. |
| Y (Left) | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_y.png" alt="Button Y" height="50"> | Toggle Favorite | Add/remove the highlighted game to/from Favorites. |
| Start | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_start.png" alt="Button Start" height="50"> | Open Main Menu | Access EmulationStation menu for UI settings, scraper, quit, etc. |
| Select | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_select.png" alt="Button Select" height="50"> | Game Options | Open context menu for the highlighted game (edit metadata, delete, etc.). |
| L1 | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_l1.png" alt="Button L1" height="50"> | Page Up / Jump Previous | Scroll up a page in lists or jump to the previous alphabet letter in game lists. |
| R1 | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_r1.png" alt="Button R1" height="50"> | Page Down / Jump Next | Scroll down a page or jump to next letter. |
| L2 | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_l2.png" alt="Button L2" height="50"> | (Emulator-Specific) | Not used in ES interface; often for emulator menus (e.g., screen swap in Drastic). |
| R2 | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_r2.png" alt="Button R2" height="50"> | (Emulator-Specific) | Not used in ES; used in emulators (e.g., fast forward toggle). |
| L3 (Left Thumb Press) | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_l3.png" alt="Thumb Left" height="50"> | (Emulator-Specific) | Not standard in ES; may open menus in some emulators. |
| R3 (Right Thumb Press) | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_r3.png" alt="Thumb Right" height="50"> | (System Shortcut Modifier) | Hold + D-Pad/Power for brightness or shutdown (ArkOS-wide, not ES-specific). |
| Function (FN) | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_F1.png" alt="Button F1" height="50"> | Hotkey Modifier | Hold for system shortcuts (e.g., FN + D-Pad Up/Down for brightness; FN + Start x2 to exit games). Not directly used in ES navigation. |
| Left Analog | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/thumb_left.png" alt="Thumb Left" height="50"> | Alternate Navigation | Analog movement for scrolling lists (smoother than D-Pad for large collections). |
| Right Analog | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/thumb_right.png" alt="Thumb Right" height="50"> | (Emulator-Specific) | Not used in ES; often for mouse/stylus in emulators. |

### Emulator Game Controls

| N64 | N64 Image | G80CA-MB | G80CA Image |
|-----------|-----------|------------------------------|-------------|
| A Button | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/n64/n64_button_a.png" alt="N64 A Button" height="50"> | B Button (Bottom) | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_b.png" alt="G80CA B Button" height="50"> |
| B Button | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/n64/n64_button_b.png" alt="N64 B Button" height="50"> | Y Button (Left) | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_y.png" alt="G80CA Y Button" height="50"> |
| Left Shoulder | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/n64/n64_left_trigger.png" alt="N64 Left Shoulder" height="50"> | L2 Button | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_l2.png" alt="G80CA L2 Button" height="50"> |
| Left Trigger | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/n64/n64_z_trigger.png" alt="N64 Z Trigger" height="50"> | L1 Button | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_l1.png" alt="G80CA L1 Button" height="50"> |
| Right Shoulder | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/n64/n64_right_trigger.png" alt="N64 Right Shoulder" height="50"> | R1 Button | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_r1.png" alt="G80CA R1 Button" height="50"> |
| D-Pad Up |  | D-Pad Up | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_up.png" alt="G80CA D-Pad Up" height="50"> |
| D-Pad Down |  | D-Pad Down | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_down.png" alt="G80CA D-Pad Down" height="50"> |
| D-Pad Left |  | D-Pad Left | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_left.png" alt="G80CA D-Pad Left" height="50"> |
| D-Pad Right |  | D-Pad Right | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_right.png" alt="G80CA D-Pad Right" height="50"> |
| Start | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/n64/n64_button_start.png" alt="N64 Start Button" height="50"> | Start Button | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_start.png" alt="G80CA Start Button" height="50"> |
| Analogue Up | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/n64/n64_analog_stick.png" alt="N64 Analog Stick" height="50"> | Left Analogue Up | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/thumb_left.png" alt="G80CA Left Analog" height="50"> |
| Analogue Down | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/n64/n64_analog_stick.png" alt="N64 Analog Stick" height="50"> | Left Analogue Down | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/thumb_left.png" alt="G80CA Left Analog" height="50"> |
| Analogue Left | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/n64/n64_analog_stick.png" alt="N64 Analog Stick" height="50"> | Left Analogue Left | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/thumb_left.png" alt="G80CA Left Analog" height="50"> |
| Analogue Right | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/n64/n64_analog_stick.png" alt="N64 Analog Stick" height="50"> | Left Analogue Right | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/thumb_left.png" alt="G80CA Left Analog" height="50"> |
| C Button Up | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/n64/n64_button_c_up.png" alt="N64 C Up Button" height="50"> | Right Analogue Up | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/thumb_right.png" alt="G80CA Right Analog" height="50"> |
| C Button Down | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/n64/n64_button_c_down.png" alt="N64 C Down Button" height="50"> | Right Analogue Down | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/thumb_right.png" alt="G80CA Right Analog" height="50"> |
| C Button Left | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/n64/n64_button_c_left.png" alt="N64 C Left Button" height="50"> | Right Analogue Left | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/thumb_right.png" alt="G80CA Right Analog" height="50"> |
| C Button Right | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/n64/n64_button_c_right.png" alt="N64 C Right Button" height="50"> | Right Analogue Right | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/thumb_right.png" alt="G80CA Right Analog" height="50"> |

### Emulator Controls
| Action | Key/Combination | Images |
|--------------|------------------------------|--------|
| Pause  | Function | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_F1.png" alt="G80CA Function Button" height="50"> | 
| Quit | Start + Select | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_start.png" alt="G80CA Start Button" height="50"> + <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_select.png" alt="G80CA Select Button" height="50"> | 
| Save State | Select + B Button | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_select.png" alt="G80CA Select Button" height="50"> + <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_b.png" alt="G80CA B Button" height="50"> | 
| Load State | Select + A Button | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_select.png" alt="G80CA Select Button" height="50"> + <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_a.png" alt="G80CA A Button" height="50"> |
| Next State | Select + Y Button | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_select.png" alt="G80CA Select Button" height="50"> + <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_y.png" alt="G80CA Y Button" height="50"> |
| Gameshark | Select + X Button | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_select.png" alt="G80CA Select Button" height="50"> + <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_x.png" alt="G80CA X Button" height="50"> |

*** 

## Files and configuration
### Directories

To support per-game configurations on first boot, the play_joystick entry is extracted from/opt/mupen64plus/InputAutoCfg.ini and copied to /roms/n64/control/Sample.ini. The file /opt/mupen64plus/InputAutoCfg.ini is copied to a separate file, deleted, and a symbolic link is created from /roms/n64/control/Sample.ini to /opt/mupen64plus/InputAutoCfg.ini