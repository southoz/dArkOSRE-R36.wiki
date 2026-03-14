# Customising R36S or Clone Devices on dArkOS

You hate my theme, well, great news, it's only the wrapping on the box, and once you open the box, you can throw the wrapping and the box away! I will, however, send my rageing pack of dropbears to chase you down!

This theme is adapted from the Original RetroOZ theme used back in the day, so if you want to see a bit of history, check this [video](https://www.youtube.com/watch?v=7u0gES0Ao3A&t=21s&pp=ygUHcmV0cm9veg%3D%3D)

This guide focuses on customising your R36S or similar clone devices running dArkOS, a custom OS based on ArkOS for retro handhelds. The instructions cover replacing the boot logo, changing EmulationStation themes, and updating loading images. Note that dArkOS shares many similarities with ArkOS, so these steps are adapted accordingly. Always consider a backup before making changes.

## 1. Customising the Boot Logo (logo.bmp) on the BOOT Partition

The boot logo is the initial image displayed when powering on your device. It must be a 24-bit BMP file with a resolution of 640x480 pixels to ensure compatibility and proper display. Using GIMP (a free image editor available at gimp.org) is recommended for editing.

### Steps to Create and Replace the Logo:
1. **Prepare Your Image**:
   - Open your desired image in GIMP (File > Open).
   - If the image isn't in a 4:3 aspect ratio, crop it accordingly (Image > Canvas Size or use the Crop Tool).
   - Resize the image to exactly 640x480 pixels (Image > Scale Image). Maintain the aspect ratio by locking the chain icon, and use "Cubic" interpolation for best quality.

2. **Edit as Needed**:
   - Make any adjustments, such as adding text or effects. Ensure the final image looks good at 640x480 resolution.

3. **Save as 24-bit BMP**:
   - Go to File > Export As.
   - Name the file "logo.bmp" and select BMP format.
   - In the export options, choose "24 bits (RGB)" under Compatibility Options. Do not use RLE compression, as it may cause issues.
   - Export the file.

4. **Install on the Device**:
   - Insert your SD card into your computer.
   - Locate the BOOT partition (it should appear as a small FAT32 drive).
   - Replace the existing `logo.bmp` file with your new one.
   - For multiple logos (random selection on boot): Create a folder named `BMPs` (or `bmp` in some variants) in the BOOT partition and place multiple 640x480, 24-bit BMP files inside. Note: In dArkOS, placing a single `logo.bmp` in a `bmp` folder may result in a black screen; test directly in the root of BOOT.

5. **Test**:
   - Safely eject the SD card, insert it back into your device, and power on. The new logo should appear.

**Important Notes**:
- Maintain the 640x480 resolution to avoid distortion or boot issues.
- If the logo doesn't display correctly, ensure it's saved as a 24-bit BMP without alpha channels or compression.

## 2. Changing the Theme in EmulationStation

EmulationStation (ES) is the frontend for launching games, and themes customise its look, including menus, backgrounds, and layouts.

### Steps to Change the Theme:
1. **Access UI Settings**:
   - Boot into dArkOS and launch EmulationStation.
   - Press the Start button to open the main menu.
     <p align="center"><img width="320" height="240" alt="image" src="https://github.com/user-attachments/assets/6e8c5ddb-4260-40c8-b482-e3e0281fbd78" />
</p>
   - Navigate to "UI Settings" > "Theme Set."

2. **Select a Pre-Installed Theme**:
   - Choose from the available themes in the list (e.g., default or others like Carbon or Minimal).
   - The change applies immediately.

3. **Installing New Themes**:
   - **Manual Installation**:
     - Download themes from repositories like the EmulationStation-OGA-Theme-Gallery on GitHub.
     - Extract the ZIP file to get the theme folder.
     - Insert the SD card into your computer and navigate to the EASYROMS partition.
     - Copy the theme folder to `EASYROMS/themes`.
   - **Using THEMEMASTER (Recommended, Requires WiFi)**:
     - Connect your device to WiFi via the network settings.
     - In the main menu, go to "Options" or "Advanced" and launch THEMEMASTER.
     - Browse and install themes directly from the tool.
   - After installation, restart EmulationStation and select the new theme in UI Settings.

**Compatibility Notes**:
- dArkOS uses an older version of EmulationStation, so some themes may have issues like cut-off UI elements, grid view crashes, or navigation problems. Test themes like ArkOS-Carbon or Minimal for best results.

## 3. Updating the Loading Images (JPG, GIF, and ASCII Art)

Loading images appear during system boot or game launches. They can be static (JPG), animated (GIF or MP4), or text-based (ASCII art). Files are located on the EASYROMS partition in `easyroms/launchimages`.

### Steps to Update:
1. **Prepare Files**:
   - **JPG (Static)**: Use a 640x480 image. Convert from BMP if needed using GIMP (File > Export As > JPG).
   - **GIF (Animated)**: Create or download a GIF (e.g., via ezgif.com). Ensure it's optimized for size.
   - **ASCII Art**: Create a text file with ASCII characters representing an image. Use online generators like text-image.com.
   - MP4 is also supported for video loading screens, but focus on JPG/GIF/ASCII, as you really don't want to slow down the loading screen.

2. **Replace Files**:
   - Insert the SD card into your computer.
   - Navigate to EASYROMS > easyroms > launchimages.
   - Replace or add:
     - `loading.jpg` for static JPG.
     - `loading.gif` for animated GIF.
     - `loading.ascii` for ASCII art.
   - For GIFs/MP4s that won't generate properly, ensure the file is correctly formatted and renamed.

3. **Test**:
   - Eject the SD card, boot the device, and launch a game to see the new loading screen.

### Subsection: Controlling Loading Images in EmulationStation

In EmulationStation, loading images are controlled via UI settings and tie into the same `launchimages` folder.

1. **Enable/Disable**:
   - In ES main menu: UI Settings > "Game Loading Image Mode".
     <p align="center"><img width="320" height="240" alt="image" src="https://github.com/user-attachments/assets/8c9e4431-9943-4cf3-944a-88e73aa50242" />
</p>  
   - Choose to enable animated loading screens (for GIF/MP4) or disable entirely.

2. **Select Type**:
   - Options include: Normal picture (JPG/GIF), ASCII art, or disable.
   - If multiple formats exist (e.g., both JPG and GIF), the system prioritizes animated ones if enabled.
   - For ASCII: Ensure `loading.ascii` is present, then select "ASCII" in settings.

3. **Advanced Control**:
   - Use Plymouth Theme tools (e.g., Plymouth Theme Creator script) for custom animations from GIFs, with speed adjustments.
   - Restart ES after changes for them to take effect.

## 4. Updating the Background Music
1. The background music is located in the `bgmusic` folder on the ROMS card.

2. Either delete or replace the included file.