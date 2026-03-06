## ⚠️ Important Installation Warnings

Before flashing — **very important** to avoid bricking or failed installs:

- Use a good quality SD Card, see this [Reddit Post](https://www.reddit.com/r/R36S/comments/1r5zvqm/why_a_good_quality_sd_card_is_important/) as to why.
- **Do NOT** have the charger plugged in during the first-boot process
- **Remove the Second SD Card** if installed and wait until the installation is complete before re-inserting.
- The ArkOS Wiki recommends **avoiding Balena Etcher** for this device (many users report failures)
- If you use the **Second SD Card**, follow the instructions below.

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

<p align="center">
<img width="743" height="130" alt="image" src="https://github.com/user-attachments/assets/ef64eb8a-299e-4407-80ad-7fb4da11d7ce" />
</p>

***Important: if the link below takes you to the R36S Control page, you need to follow the instructions and download the zip file with your dtb.***

#### R36S Clones

***a.*** Download the rg351v-uboot and rk3326-g80ca-linux.dtb files from the git links below (Click on the file and press the down arrow)  
***b.*** Copy the downloaded files to the BOOT partition on the SD Card

- [G80C-MB V1.1-20250319 Panel 8](https://github.com/southoz/dArkOS-G80CA-RE/tree/main/files/DTB/G80C-MB%20V1.1-20250319/Panel8)
- [G80C-MB V1.1-20250319 Panel 9](https://github.com/southoz/dArkOS-G80CA-RE/tree/main/files/DTB/G80C-MB%20V1.1-20250319/Panel9)
- [G80CA-MB V1.2-20250422 Panel 8](https://github.com/southoz/dArkOS-G80CA-RE/wiki/R36S-Control-Centre)
- [G80CA-MB V1.2-20250422 Panel 9](https://github.com/southoz/dArkOS-G80CA-RE/tree/main/files/DTB/G80CA-MB%20V1.2-20250422/Panel9)
- [G80CA-MB V1.2-20250423 Panel 8](https://github.com/southoz/dArkOS-G80CA-RE/wiki/R36S-Control-Centre)
- [G80CA-MB V1.2-20250423 Panel 9](https://github.com/southoz/dArkOS-G80CA-RE/tree/main/files/DTB/G80CA-MB%20V1.2-20250423/Panel9)
- [G80CA-MB V1.3-20251212 Panel 8](https://github.com/southoz/dArkOS-G80CA-RE/wiki/R36S-Control-Centre)
- [R36S-V12 2023-08-18 Variant 1](https://github.com/southoz/dArkOS-G80CA-RE/tree/main/files/DTB/R36S-V12%202023-08-18/Variant%201) 
- [R36S-V12 2023-08-18 Variant 2](https://github.com/southoz/dArkOS-G80CA-RE/tree/main/files/DTB/R36S-V12%202023-08-18/Variant%202)
- [R36S-V12 2023-08-18 Variant 3](https://github.com/southoz/dArkOS-G80CA-RE/wiki/R36S-Control-Centre)

*Note some R36-V12 devices do not initialise audio, press the power button twice.

#### Genuine R36S

***a.*** Download the rg351mp-uboot and rk3326-g80ca-linux.dtb files from the git links below (Click on the file and press the down arrow)  
***b.*** Copy the downloaded files to the BOOT partition on the SD Card  
***c.*** Delete the rg351v-uboot file from the BOOT partition  

- [R36S Plus-V20 2025-03-18](https://github.com/southoz/dArkOS-G80CA-RE/tree/main/files/DTB/R36S%20Plus-V20%202025-03-18)
- [R36S-V12 2023-08-18](https://github.com/southoz/dArkOS-G80CA-RE/wiki/R36S-Control-Centre)
- [R36S-V21 2024-12-18](https://github.com/southoz/dArkOS-G80CA-RE/wiki/R36S-Control-Centre)
- [R36S-V22 2024-12-18](https://github.com/southoz/dArkOS-G80CA-RE/wiki/R36S-Control-Centre)
- [R36Sxx-V21 2024-12-18](https://github.com/southoz/dArkOS-G80CA-RE/tree/main/files/DTB/R36xx-V21%202024-12-18)

#### Soy Sauce R36S

***a.*** Download the rg351v-uboot, rg351p-uboot and rk3326-g80ca-linux.dtb files from the git links below (Click on the file and press the down arrow)  
***b.*** Copy the downloaded files to the BOOT partition on the SD Card  

- [Y3506_V03_20241104](https://github.com/southoz/dArkOS-G80CA-RE/wiki/R36S-Control-Centre)
- [Y3506_V03_20250317](https://github.com/southoz/dArkOS-G80CA-RE/wiki/R36S-Control-Centre)
- [Y3506_V04_20250529](https://github.com/southoz/dArkOS-G80CA-RE/wiki/R36S-Control-Centre)
- [Y3506_V05_20251215 2551](https://github.com/southoz/dArkOS-G80CA-RE/wiki/R36S-Control-Centre)
- [Y3506_V05_20251215 2601](https://github.com/southoz/dArkOS-G80CA-RE/wiki/R36S-Control-Centre)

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
    - Volume label: Type "EASYROMS".
    - Quick format: Checked.
    - Click Start.
  - **Mac**:
    - Open Disk Utility (search in Spotlight).
    - Select your SD card on the left (be careful – pick the right one!).
    - Click Erase.
    - Name: "EASYROMS" (or unique name).
    - Format: exFAT.
    - Scheme: Master Boot Record.
    - Click Erase.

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

**Tips**: 
- Use the same format (exFAT) for easy file copying from your computer.
- If you mess up, run **Switch to Main SD for Roms** to go back.
- For more help, check the dArkOS wiki or community forums (links below).