## ⚠️ Important Installation Warnings

Before flashing — **very important** to avoid bricking or failed installs:

- Use a good quality SD Card, see this [Reddit Post](https://www.reddit.com/r/R36S/comments/1r5zvqm/why_a_good_quality_sd_card_is_important/) as to why.
- **Do NOT** have the charger plugged in during the first-boot process
- **Remove the Second SD Card** if installed and wait until the installation is complete before re-inserting.
- The ArkOS Wiki recommends **avoiding Balena Etcher** for this device (many users report failures)
- If you use the **Second SD Card**, follow the instructions [here](https://github.com/southoz/dArkOSRE-R36/wiki/Firmware-Installation#adding-roms-on-second-sd-card-optional).

## Step-by-Step Installation

### Step 1: Download the latest image from:  
   → Goto the [Releases page](https://github.com/southoz/dArkOS-G80CA-RE/releases) and download the latest release.

* **Do not extract/unzip the file yet, or use WinRAR**; move onto step two

<p align="center">
<img width="641" height="392" alt="image" src="https://github.com/user-attachments/assets/aff0ba7d-bad0-4fbf-be25-ee53a4d3b58e" />
</p>

### Step 2:  Extract the `.img` file using **7-Zip**, [download](https://www.7-zip.org/) here.

***a.*** Select the file, hold the `Shift` key and Right Click

<p align="center">
<img width="328" height="507" alt="image" src="https://github.com/user-attachments/assets/7c2de192-f7bd-4245-b7ac-253e7001a1c7" />
</p>

***b.*** Select "Extract to"

<p align="center">
<img width="460" height="296" alt="image" src="https://github.com/user-attachments/assets/d47d3936-b063-40c7-8319-e7fb80bbc370" />
</p>

***c.*** Image will now extract into the new folder.

<p align="center">
<img width="566" height="364" alt="image" src="https://github.com/user-attachments/assets/04e04631-6e37-4ca5-8278-11807cd7bd55" />
</p>

***d.*** Navigate into the new folder to view the image

<p align="center">
<img width="641" height="392"alt="image" src="https://github.com/user-attachments/assets/c2e6b762-7629-4953-82ab-a16bb1b02ec4" />
</p>

### Step 3:  Check the hash (Optional but ***Highly recommended***).

***a.*** Ensuring the image is not selected, hold the `Shift` key right-click into the folder and select "Open in Terminal" 

***b.*** Run the command ` Get-FileHash -Algorithm SHA1 -Path .\dArkOS_G80CA-RE_trixie_02062026.img` and check the generated hash against the release page.

<p align="center">
<img width="730" height="320" alt="image" src="https://github.com/user-attachments/assets/6a14c654-70a8-46db-affd-1ad9ece29486" />
</p>


### Step 4:  Flash the image to a good-quality microSD card using one of these tools (all confirmed working):
   - [USB Image Tool](https://www.alexpage.de/usb-image-tool/download/) (My preference for working with images)
   - Raspberry Pi Imager
   - Rufus (Windows)
   - **Avoid** Balena Etcher if possible

***a.*** Select the SD-Card Reader with the SD-Card, Click "Restore", select the image and click "Ok"

<p align="center">
<img width="420 height="350" alt="image" src="https://github.com/user-attachments/assets/e73c9863-8fbc-4d3b-b9ae-55e73597090b" />
</p>

### Step 5:  **Update the dtb files** (files are being rebuilt for the R36S Control service).

#### Windows
1. Double-click on "SELECT MODEL" in the boot partition.

<p align="center">
<img width="400" height="425" alt="image" src="https://github.com/user-attachments/assets/a3dea2a1-5569-4ba9-b34d-32d233a57f4f" />
</p>

2. Enter the number that matches your device and press Enter.

<p align="center">
<img width="1042" height="683" alt="image" src="https://github.com/user-attachments/assets/57b1af7b-1eda-49e1-9e7a-a92e07890411" />
</p>

3. Press Y to confirm.

<p align="center">
<img width="637" height="373" alt="image" src="https://github.com/user-attachments/assets/9cb51490-bed8-4fb8-928f-bdab96cca127" />
</p>

4. Press any key to exit.

<p align="center">
<img width="626" height="433" alt="image" src="https://github.com/user-attachments/assets/4d082100-5e81-4f76-8c88-86b4d8d846fb" />
</p>

#### MAC and Linux
1. Delete all the files from the root that have a .dtb extension.

2. Copy the files from the path below to the root of the BOOT partition.


| Motherboard ID (Variant/Panel)              | Type     | Path in BOOT partition                             |
|---------------------------------------------|----------|----------------------------------------------------|
| HL-R36H-V20 2024-05-18                      | r36s     | dtb/r36s/HL-R36H-V20 2024-05-18                    |
| R36S-V12 2023-08-18 Panel 0                 | r36s     | dtb/r36s/R36S-V12 2023-08-18 Panel 0               |
| R36S-V12 2023-08-18 Panel 4                 | r36s     | dtb/r36s/R36S-V12 2023-08-18 Panel 4               |
| R36S-V21 2024-12-18                         | r36s     | dtb/r36s/R36S-V21 2024-12-18                       |
| R36S-V22 2024-12-18                         | r36s     | dtb/r36s/R36S-V22 2024-12-18                       |
| R36S-Y02 2024-12-18                         | r36s     | dtb/r36s/R36S-Y02 2024-12-18                       |
| G80C-MB V1.1-20250319 Panel 8               | clone    | dtb/clone/G80C-MB V1.1-20250319 Panel 8            |
| G80C-MB V1.1-20250319 Panel 9               | clone    | dtb/clone/G80C-MB V1.1-20250319 Panel 9            |
| G80CA-MB V1.2-20250422 Panel 8              | clone    | dtb/clone/G80CA-MB V1.2-20250422 Panel 8           |
| G80CA-MB V1.2-20250422 Panel 9              | clone    | dtb/clone/G80CA-MB V1.2-20250422 Panel 9           |
| G80CA-MB V1.2-20250423 Panel 8              | clone    | dtb/clone/G80CA-MB V1.2-20250423 Panel 8           |
| G80CA-MB V1.2-20250423 Panel 9              | clone    | dtb/clone/G80CA-MB V1.2-20250423 Panel 9           |
| G80CA-MB V1.3-20251212 Panel 8              | clone    | dtb/clone/G80CA-MB V1.3-20251212 Panel 8           |
| R36S-V12 2023-08-18 Variant 1 Panel 3 A     | clone    | dtb/clone/R36S-V12 2023-08-18 Variant 1 Panel 3 A  |
| R36S-V12 2023-08-18 Variant 1 Panel 8 A     | clone    | dtb/clone/R36S-V12 2023-08-18 Variant 1 Panel 8 A  |
| R36S-V12 2023-08-18 Variant 2 Panel 1       | clone    | dtb/clone/R36S-V12 2023-08-18 Variant 2 Panel 1    | 
| R36S-V12 2023-08-18 Variant 2 Panel 1 A     | clone    | dtb/clone/R36S-V12 2023-08-18 Variant 2 Panel 1 A  | 
| R36S-V12 2023-08-18 Variant 3 Panel A       | clone    | dtb/clone/R36S-V12 2023-08-18 Variant 3 Panel A    |
| R36S-V12 2023-08-18 Variant 3 Panel 3       | clone    | dtb/clone/R36S-V12 2023-08-18 Variant 3 Panel 3    |
| Y3506_V03_20241104                          | soysauce | dtb/soysauce/Y3506_V03_20241104                    |
| Y3506_V03_20241210                          | soysauce | dtb/soysauce/Y3506_V03_20241210                    |
| Y3506_V03_20250317                          | soysauce | dtb/soysauce/Y3506_V03_20250317                    |
| Y3506_V04_20250529 2533                     | soysauce | dtb/soysauce/Y3506_V04_20250529 2533               |
| Y3506_V04_20250529 2537                     | soysauce | dtb/soysauce/Y3506_V04_20250529 2537               |
| Y3506_V04_20250529 2548                     | soysauce | dtb/soysauce/Y3506_V04_20250529 2548               |
| Y3506_V05_20251215 2551                     | soysauce | dtb/soysauce/Y3506_V05_20251215 2551               |
| Y3506_V05_20251215 2601                     | soysauce | dtb/soysauce/Y3506_V05_20251215 2601               |

### Step 6:  Insert the card (no second ROM card yet) → power on

<p align="center">
<a href="https://www.youtube.com/watch?v=_CW7PDN13vg">
<img width="320" height="180" alt="image" src="https://github.com/user-attachments/assets/ba76b632-69e7-461a-8303-e75f11239da0" />
</a><br>
This video shows the entire first boot process, which takes around 2 to 3 minutes.
</p>

If the screen is blank, then it is likely you have a Panel 9 device. Wait until the install is completed, or reflash the card and follow the Step 5 instructions

### Step 7:  Final boot → you should land in EmulationStation 
<p align="center">
<img width="640" height="480" alt="image" src="https://github.com/user-attachments/assets/2feab4c6-ad2c-4075-bfc2-09796d9d1195" />
</p>

## Adding ROMs on Second SD Card (Optional)

You can use a second SD card (SD2) to store your games (ROMs), BIOS files, and extra data. This keeps your main OS card (with themes and settings) uncluttered. On R36S device, there can sometimes be boot issues like missing themes if the cards aren't set up right. To avoid this, give your second SD card a unique name (label) like "ROMS2" – don't use "EASYROMS" like the main card.

#### Step 1: Prepare Your Second SD Card on Your Computer

- **Get a Good SD Card**: Use a high-quality one (e.g., SanDisk or Samsung, 64GB+). Insert it into your computer.
- **Remove all existing partitions if you have used the card before**
  - **Windows**: see [this](https://github.com/southoz/dArkOS-G80CA-RE/wiki/Show-Hidden-Partitions-in-Windows) page on how to load Disk Manager. 
     - **Do not delete your Windows hard drive.**
- **Format It** (This erases everything on the card – back up first!):
  - **Windows**: 
    - Open File Explorer, right-click the SD card drive → Format.
    - File system: exFAT.
    - Allocation unit: Default.
    - Volume label: Type "ROMS".
    - Quick format: Checked.
    - Click Start.
  - **Mac**:
    - Open Disk Utility (search in Spotlight).
    - Select your SD card on the left (be careful – pick the right one!).
    - Click Erase.
    - Name: "ROMS" (or unique name).
    - Format: exFAT.
    - Scheme: Master Boot Record.
    - Click Erase.
- **Copy the Original Folder Structure**:
  - Option 1: From the original card
    - Insert the Firmware SD Card
    - Select all the Files in the EASYROMS Partition and copy them to an empty folder.
    - Insert the ROMS card
    - Copy all the folders from the empty folder to the ROMS Card
  - Option 2: Download the ROMS folder template.
    - Download the ROMS template ZIP from [here](https://mega.nz/file/Mj4TgYZY#J1T14t0z0eYc17WjveZGMNIEbZ4F6a3YI2nAgV-YpWc)
    - Extract the contents of the ZIP file to the ROMS SD Card.

#### Step 2: Switch to the Second SD Card on Your Device

- Power off your device completely.
- Insert the prepared second SD card.
- Power on.
- In EmulationStation (the main menu), 
  - press **START** → **Options**  
    <p align="center"><img width="640" height="480" alt="image" src="https://github.com/user-attachments/assets/f1be21b3-fe78-4919-b11c-58d8ee445ab6" /></p>
  - press **Advanced**  
    <p align="center"><img width="640" height="480" alt="image" src="https://github.com/user-attachments/assets/d92b1205-8933-4264-b137-50e3ba77b966" /></p>
  - press **Switch to SD2 for Roms**. 
    <p align="center"><img width="640" height="480" alt="image" src="https://github.com/user-attachments/assets/dba9a0f0-e4cc-4eba-a1cb-41ccb7b232f2" /></p>
  - This sets up the card for games.  
- Shutdown and eject the card.
- **Add Your Games**: Copy your ROMs, BIOS, etc., to folders on the card.
- Eject the card safely and remove it.
- After starting, your games should show up. Themes (from the main card) should still work.

#### Tools Folder

The Script has been updated to keep the Tools mounted on the Firmware SD Card. Tools unlike ROMS are devices specific and enhance the operating systems.

If you want to move the Tools mount to the second card:
- Edit fstab  
```
sudo nano /etc/fstab
```
- Update the tools entry  
```
/roms2/tools /opt/system/Tools none nofail,x-systemd.device-timeout=7,bind
```
- Reboot

**Tips**: 
- Use the same format (exFAT) for easy file copying from your computer.
- If you mess up, run **Switch to Main SD for Roms** to go back.
- For more help, check the dArkOS wiki or community forums (links below).