# PPSSPP Emulator Guide for G80CA

## Emulator Details

| Emulator | [PPSSPP](https://github.com/hrydgard/ppsspp) |
|----------|---------------------------------------------|
| Version  | 1.19.2                                      |
| Backend  | Simple DirectMedia Layer                    |
| ROMs Folder | psp                                       |
| Linux Path | /roms/psp                                  |

---

## Controls

![PSP Configuration](https://github.com/user-attachments/assets/7af58845-107f-4e6f-8010-4d87d1a3ad76)

### Game Controls Mapping

This section maps the original PSP controls to the G80CA device buttons and inputs for in-game use.

| PSP Control                                                                 | G80CA Control                                                                 |
|-----------------------------------------------------------------------------|-------------------------------------------------------------------------------|
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/psp/psp_button_circle.png" alt="PSP Circle" height="50"><br>Circle Button | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_a.png" alt="Button A" height="50"><br>A Button (Right) |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/psp/psp_button_square.png" alt="PSP Square" height="50"><br>Square Button | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_b.png" alt="Button B" height="50"><br>B Button (Bottom) |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/psp/psp_button_triangle.png" alt="PSP Triangle" height="50"><br>Triangle Button | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_x.png" alt="Button X" height="50"><br>X Button (Top)    |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/psp/psp_button_cross.png" alt="PSP Cross" height="50"><br>Cross Button   | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_y.png" alt="Button Y" height="50"><br>Y Button (Left)  |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/psp/psp_button_left_shoulder.png" alt="PSP L Trigger" height="50"><br>L Trigger   | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_l1.png" alt="Button L1" height="50"><br>L1 Button      |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/psp/psp_button_right_shoulder.png" alt="PSP R Trigger" height="50"><br>R Trigger   | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_r1.png" alt="Button R1" height="50"><br>R1 Button      |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/psp/psp_dpad_up.png" alt="PSP D-Pad Up" height="50"><br>D-Pad Up | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_up.png" alt="D-Pad Up" height="50"><br>D-Pad Up         |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/psp/psp_dpad_down.png" alt="PSP D-Pad Down" height="50"><br>D-Pad Down | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_down.png" alt="D-Pad Down" height="50"><br>D-Pad Down     |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/psp/psp_dpad_left.png" alt="PSP D-Pad Left" height="50"><br>D-Pad Left | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_left.png" alt="D-Pad Left" height="50"><br>D-Pad Left     |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/psp/psp_dpad_right.png" alt="PSP D-Pad Right" height="50"><br>D-Pad Right | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_right.png" alt="D-Pad Right" height="50"><br>D-Pad Right   |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/psp/psp_button_select.png" alt="PSP Select" height="50"><br>Select Button | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_select.png" alt="Button Select" height="50"><br>Select Button |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/psp/psp_button_start.png" alt="PSP Start" height="50"><br>Start Button   | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_start.png" alt="Button Start" height="50"><br>Start Button |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/psp/psp_thumb_left.png" alt="PSP Analog Up" height="50"><br>Analog Nub (Up) | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/thumb_left.png" alt="Left Analog" height="50"><br>Left Analog (Up) |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/psp/psp_thumb_left.png" alt="PSP Analog Down" height="50"><br>Analog Nub (Down) | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/thumb_left.png" alt="Left Analog" height="50"><br>Left Analog (Down) |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/psp/psp_thumb_left.png" alt="PSP Analog Left" height="50"><br>Analog Nub (Left) | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/thumb_left.png" alt="Left Analog" height="50"><br>Left Analog (Left) |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/psp/psp_thumb_left.png" alt="PSP Analog Right" height="50"><br>Analog Nub (Right) | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/thumb_left.png" alt="Left Analog" height="50"><br>Left Analog (Right) |

### Emulator Hotkeys

These combinations allow quick access to emulator features like saving/loading states and fast-forwarding.

#### Default controls - R36S style (with function button mapped to emulator's menu)

| Action          | Key/Combination                                                                 |
|-----------------|---------------------------------------------------------------------------------|
| PPSSPP Menu     | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_F1.png" alt="Function" height="50">        |
| Quit PSP        | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_select.png" alt="Button Select" height="50"> + <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_start.png" alt="Start" height="50"> |
| Reset PSP       | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_select.png" alt="Button Select" height="50"> + <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_r2.png" alt="R2" height="50"> |
| Save State      | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_select.png" alt="Button Select" height="50"> + <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_b.png" alt="B" height="50"> (Bottom) |
| Load State      | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_select.png" alt="Button Select" height="50"> + <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_a.png" alt="A" height="50"> (Right) |
| Prev State      | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_select.png" alt="Button Select" height="50"> + <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_y.png" alt="Y" height="50"> (Left) |
| Next State      | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_select.png" alt="Button Select" height="50"> + <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_x.png" alt="X" height="50"> (Top) |
| Fast Forward    | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_select.png" alt="Button Select" height="50"> + <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_right.png" alt="D-Pad Right" height="50"> |
| Rewind          | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_select.png" alt="Button Select" height="50"> + <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_left.png" alt="D-Pad Left" height="50"> |

#### No Function - configuration for devices with no function button

| Action          | Key/Combination                                                                 |
|-----------------|---------------------------------------------------------------------------------|
| PPSSPP Menu     | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_select.png" alt="Button Select" height="50"> + <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_x.png" alt="X" height="50"> |
| Quit PSP        | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_select.png" alt="Button Select" height="50"> + <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_start.png" alt="Start" height="50"> |
| Reset Core      | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_select.png" alt="Select" height="50"> + <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_y.png" alt="Y" height="50"> |
| Save State      | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_select.png" alt="Button Select" height="50"> + <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_b.png" alt="B" height="50"> (Bottom) |
| Load State      | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_select.png" alt="Button Select" height="50"> + <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_a.png" alt="A" height="50"> (Right) |
| Prev State      | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_select.png" alt="Button Select" height="50"> + <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_l2.png" alt="L2" height="50"> |
| Next State      | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_select.png" alt="Button Select" height="50"> + <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_r2.png" alt="R2" height="50"> |
| Fast Forward    | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_select.png" alt="Button Select" height="50"> + <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_right.png" alt="D-Pad Right" height="50"> |
| Rewind          | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_select.png" alt="Button Select" height="50"> + <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_left.png" alt="D-Pad Left" height="50"> |

### PPSSPP Menu Navigation

Use these controls to navigate the PPSSPP in-emulator menu.

| PSP Action      | G80CA Control                                                                 |
|-----------------|-------------------------------------------------------------------------------|
| Select          | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_a.png" alt="Button A" height="50"> (Right) |
| Back            | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_b.png" alt="Button B" height="50"> (Bottom) |
| Menu Up         | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_up.png" alt="D-Pad Up" height="50">         |
| Menu Down       | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_down.png" alt="D-Pad Down" height="50">     |
| Menu Left       | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_left.png" alt="D-Pad Left" height="50">     |
| Menu Right      | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_right.png" alt="D-Pad Right" height="50">   |

---

## Files and Configuration

### Key Directories and Setup

The `ppsspp.ini` and `ppsspp.ini.sdl` files are automatically installed in `/roms/psp/ppsspp/PSP/SYSTEM` on first launch of the PSP emulator. Make sure you delete any existing `ppsspp.ini`, `ppsspp.ini.sdl` and `controls.ini` files from other firmwares.

When launching PPSSPP from EmulationStation via `/usr/local/bin/ppsspp.sh`, the script handles configuration switching:
- It copies `/roms/psp/ppsspp/PSP/SYSTEM/ppsspp.ini.sdl` to `/roms/psp/ppsspp/PSP/SYSTEM/ppsspp.ini` (for compatibility with the GO version).
- On exit, it restores the original by copying back from `ppsspp.ini` to `ppsspp.ini.sdl`.

### Configuration Files

For detailed views of the configuration files (e.g., `controls.ini`, `ppsspp.ini.sdl`), check the GitHub repository:

- [controls.ini](https://github.com/southoz/dArkOS-G80CA-RE/blob/main/files/ROOTFS/ppsspp/backupforromsfolder/ppsspp/PSP/SYSTEM/controls.ini)
- [ppsspp.ini.sdl](https://github.com/southoz/dArkOS-G80CA-RE/blob/main/files/ROOTFS/ppsspp/backupforromsfolder/ppsspp/PSP/SYSTEM/ppsspp.ini.sdl)

**Tips for Customisation:** These files can be edited to tweak settings like graphics or controls. Always back up originals before changes to avoid issues. If problems arise, restore from backups in `/opt/ppsspp/backupofroms`.