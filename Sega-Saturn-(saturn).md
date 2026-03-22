# Yabasanshiro Emulator Guide for G80CA

## Emulator Details

| Emulator| yabasanshiro |
|-------------|------------------------------|
| Version | 1.9.0 |
| ArkOS Details | [Christians GitHub](https://github.com/christianhaitian/arkos/wiki/ArkOS-Emulators-and-Ports-information#sega-saturn) |
| ROMS Folder | saturn |
| Linux Path | /roms/saturn|
| BIOS File | /bios/saturn_bios.bin |

* You really have to be honest about the RK3326's ability to emulate Saturn: 2D games run fine, but 3D games are hit-or-miss. I found that using bin/cue images over chd yielded about 5% performance increase and was able to complete an arcade mode run on Sega Rally.
* The emulator creates a binary on your SD Card for the current game, which can take about 10 seconds during boot.
* I have added to the `/usr/local/bin/saturn.sh` start the script to create a per-game config from default.config to set the emulation to full screen.

***
## Controls

<p align="center">
<img width="605" height="352" alt="image" src="https://github.com/user-attachments/assets/b7f9c261-9818-4f06-8505-a63c3395fea9" />
</p>

### Emulator Game Controls

| Saturn | G80CA-MB |
|-----------|------------------------------|
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/saturn/saturn_button_a.png" alt="Saturn A Button" height="50"><br>A Button | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_y.png" alt="G80CA Y Button" height="50"><br>Y Button (Left) |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/saturn/saturn_button_b.png" alt="Saturn B Button" height="50"><br>B Button | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_b.png" alt="G80CA B Button" height="50"><br>B Button (Bottom) |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/saturn/saturn_button_c.png" alt="Saturn C Button" height="50"><br>C Button | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_a.png" alt="G80CA A Button" height="50"><br>A Button (Right) |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/saturn/saturn_button_x.png" alt="Saturn X Button" height="50"><br>X Button | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_l1.png" alt="G80CA L1 Button" height="50"><br>L1 Button |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/saturn/saturn_button_y.png" alt="Saturn Y Button" height="50"><br>Y Button | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_x.png" alt="G80CA X Button" height="50"><br>X Button (Top) |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/saturn/saturn_button_z.png" alt="Saturn Z Button" height="50"><br>Z Button | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_r1.png" alt="G80CA R1 Button" height="50"><br>R1 Button |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/saturn/saturn_button_left.png" alt="Saturn Left Shoulder" height="50"><br>Left Shoulder | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_l2.png" alt="G80CA L2 Button" height="50"><br>L2 Button |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/saturn/saturn_button_right.png" alt="Saturn Right Shoulder" height="50"><br>Right Shoulder | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_r2.png" alt="G80CA R2 Button" height="50"><br>R2 Button |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/saturn/saturn_dpad_up.png" alt="Saturn D-Pad Up" height="50"><br>D-Pad Up | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_up.png" alt="G80CA D-Pad Up" height="50"><br>D-Pad Up |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/saturn/saturn_dpad_down.png" alt="Saturn D-Pad Down" height="50"><br>D-Pad Down | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_down.png" alt="G80CA D-Pad Down" height="50"><br>D-Pad Down |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/saturn/saturn_dpad_left.png" alt="Saturn D-Pad Left" height="50"><br>D-Pad Left | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_left.png" alt="G80CA D-Pad Left" height="50"><br>D-Pad Left |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/saturn/saturn_dpad_right.png" alt="Saturn D-Pad Right" height="50"><br>D-Pad Right | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/dpad_right.png" alt="G80CA D-Pad Right" height="50"><br>D-Pad Right |
| <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/saturn/saturn_button_start.png" alt="Saturn Start Button" height="50"><br>Start | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_start.png" alt="G80CA Start Button" height="50"><br>Start Button |


### Emulator Menu Controls

#### Default controls - R36S style (with function button mapped to emulator's menu)

| Action | Key/Combination |
|--------------|------------------------------|
| Menu | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_F1.png" alt="Function Button" height="50"><br>Function | 
| Select | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_a.png" alt="A Button" height="50"><br>A Button | 
| Back | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_b.png" alt="B Button" height="50"><br>B Button | 
| Exit | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_b.png" alt="B Button" height="50"><br>B Button | 

#### No Function - configuration for devices with no function button

| Action | Key/Combination |
|--------------|------------------------------|
| Menu | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_select.png" alt="Select Button" height="50"><br>Select Button | 
| Select | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_a.png" alt="A Button" height="50"><br>A Button | 
| Back | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_b.png" alt="B Button" height="50"><br>B Button | 
| Exit | <img src="https://raw.githubusercontent.com/southoz/dArkOS-G80CA-RE/main/resources/wiki/button_b.png" alt="B Button" height="50"><br>B Button |

*** 

## Files and configuration

### Start Script

/usr/local/bin/saturn.sh  
[View on GitHub](https://github.com/southoz/dArkOS-G80CA-RE/blob/main/files/ROOTFS/usr/local/bin/saturn.sh)

### Default Configuration

/opt/yabasanshiro/default.config  
[View on GitHub](https://github.com/southoz/dArkOS-G80CA-RE/blob/main/files/ROOTFS/opt/yabasanshiro/default.config)

### Joystick Configuration

/opt/yabasanshiro/input.config  
[View on GitHub](https://github.com/southoz/dArkOS-G80CA-RE/blob/main/files/ROOTFS/opt/yabasanshiro/input.config)

/opt/yabasanshiro/keymapv2.json  
[View on GitHub](https://github.com/southoz/dArkOS-G80CA-RE/blob/main/files/ROOTFS/opt/yabasanshiro/keymapv2.json)