# Audio and Screen Controls in dArkOSRE R36

The **ogage** process in dArkOS handles audio and screen adjustments on the R36S, Clones, Soysauce and variant handheld devices. These controls are accessed by holding the **Hotkey (R3)** button (right thumbstick press) as a modifier, then pressing the corresponding secondary buttons for volume, mute, or brightness changes. This system-wide hotkey setup allows quick adjustments without exiting games or menus in EmulationStation-FCAMOD.

Note: These mappings are based on dArkOS defaults for the G80CA on the dArkOSRE firmware. These controls are hard-coded in the ogage binary file and can not be modified. The ogage process runs in the background to manage hardware-level changes efficiently. For emulator-specific audio settings, refer to RetroArch or the standalone emulator's config.

<p align="center">
<img width="306" height="480" alt="image" src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/Front.png" />  <img width="306" height="480" alt="image" src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/rear.png" />
</p>


## Key Hotkey: R3 (Modifier)
Hold **R3** (right thumbstick press) while pressing the secondary buttons listed below to activate the controls.

| Button/Combination | Image | Action | Description/Notes |
|--------------------|-------|--------|-------------------|
| R3 (Hotkey Modifier) | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_r3.png" alt="Thumb Right" height="50"> | Hold to Enable Controls | Press and hold this to modify audio and screen settings with secondary buttons. Release after adjustment. Used system-wide, including during gameplay. Will shut down the system when used in combination with the power button. |

## Audio Controls
These adjust volume levels or toggle mute while holding the Hotkey (R3).

| Button/Combination | Image | Action | Description/Notes |
|--------------------|-------|--------|-------------------|
| Hotkey + R1 (Volume Up) | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_r1.png" alt="Button R1" height="50"> | Increase Volume | Hold for incremental changes. Affects all audio output (games, menus, system sounds). |
| Hotkey + L1 (Volume Down) | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_l1.png" alt="Button L1" height="50"> | Decrease Volume | Hold for incremental changes. |
| Hotkey + L3 (Mute) | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_l3.png" alt="Thumb Left" height="50"> | Toggle Mute | Silences all audio output. Press again (with Hotkey) to unmute. Useful for quick silence without adjusting volume sliders. |

## Screen Controls
These adjust screen brightness or gamma while holding the Hotkey (R3).

| Button/Combination | Image | Action | Description/Notes |
|--------------------|-------|--------|-------------------|
| Hotkey + D-Pad Up or R2 (Brightness Up) | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_up.png" alt="D-Pad Up" height="50"> <br> or <br> <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_r2.png" alt="Button R2" height="50"> | Increase Brightness | Hold for incremental changes. Brightens the screen for better visibility in bright environments. |
| Hotkey + D-Pad Down or L2 (Brightness Down) | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_down.png" alt="D-Pad Down" height="50"> <br> or <br> <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_l2.png" alt="Button L2" height="50"> | Decrease Brightness | Hold for incremental changes. Dims the screen to save battery or reduce eye strain in low-light conditions. |
| Hotkey + D-Pad Right (Gamma Up) | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_right.png" alt="D-Pad Right" height="50"> | Increase Gamma | Tap for incremental changes. Adjusts screen gamma (range: 0.4 to 1.8). Adjustments are not permanent and reset to 1.0 on reboot. |
| Hotkey + D-Pad Left (Gamma Down) | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_left.png" alt="D-Pad Left" height="50"> | Decrease Gamma | Tap for incremental changes. Adjusts screen gamma (range: 0.4 to 1.8). Adjustments are not permanent and reset to 1.0 on reboot. |

## Tips and Troubleshooting
- **Holding Duration**: Hold R3 firmly while pressing the secondary button to avoid misinputs. Adjustments apply immediately.
- **Battery Impact**: Frequent brightness changes can affect battery life—use conservatively.
- **Conflicts with Emulators**: Is minimised through the use of R3 as the hotkey and avoids EmulationStation hotkey of L3
- **Related Hotkeys**: For other system shortcuts, see the [Basics of EmulationStation FCAMOD](https://github.com/southoz/dArkOS-G80CA-RE/wiki/EmulationStation) page.
- **Resources**: Visit the [ArkOS Wiki](https://github.com/christianhaitian/arkos/wiki) for ogage source details or r/R36S on Reddit for community tips.