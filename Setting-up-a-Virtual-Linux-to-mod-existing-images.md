# Setting Up Xubuntu 24.04 LTS Virtual Machine in VirtualBox

This guide sets up **Xubuntu 24.04 LTS** in VirtualBox, emphasizing **USB passthrough** for an **SD card reader** (to access microSD cards flashed with dArkOS / ArkOS) and mounting raw `.img` files from those distros.

**dArkOS** and **ArkOS** are retro-gaming OS images with full-disk `.img` files with partitions:
- Boot partition (FAT32, ~100–200 MB) 
- Root filesystem (ext4)
- Large exFAT partition (EasyROMs for games)

Xubuntu 24.04 mounts removable USB devices (including SD cards via reader) under **/media/$USER/** automatically.

## Prerequisites

- VirtualBox 7.1+ + Extension Pack installed
- Xubuntu 24.04 ISO
- USB SD card reader + microSD card (with dArkOS/ArkOS flashed or blank)
- Downloaded dArkOS/ArkOS `.img.xz` → extract to `.img` (use `unxz` or 7-Zip on host first)
- ~8–16 GB free space in VM for mounting large images

## Step 1: VirtualBox + Extension Pack Setup

1. Install/update **VirtualBox** (7.1.x recommended) from https://www.virtualbox.org/
2. Download the **Extension Pack** (.vbox-extpack) from the same page — exact version match required.
3. Install it: VirtualBox → **File** → **Tools** → **Extension Pack Manager** → **Install** → select file → accept license.
   - This enables USB 3.0 (xHCI), better stability, and advanced features.

**Tip**: Restart VirtualBox after installing the pack.

## Step 2: Create the Xubuntu 24.04 VM

1. VirtualBox → **New**
2. Name: e.g. `Xubuntu 24.04`
   - ISO: select your Xubuntu-24.04-desktop-amd64.iso
   - Type: Linux / Version: Ubuntu (64-bit)
3. RAM: 4096–8192 MB (4–8 GB)
   - CPUs: 2–4
4. Hard disk: Create virtual hard disk now → VDI → Dynamically allocated → 40–80 GB
5. Finish — VM created.

## Step 3: Important VM Settings (USB Focus)

Right-click VM → **Settings**

- **System** → Motherboard: Enable **EFI** (recommended for 24.04)
- **Display** → Screen: Video Memory 128 MB, Enable **3D Acceleration**
- **Storage**: Confirm ISO attached to optical drive
- **USB** (critical!):
  - Enable **USB Controller**
  - Choose **USB 3.0 (xHCI) Controller** (requires Extension Pack)
  - (Optional) Click USB + icon → add filters for frequent devices (auto-attach on plug-in)
- **Shared Folders** (optional): Add for easy host↔guest file copy

OK to save.

## Step 4: Install Xubuntu 24.04

1. Start VM → boot to live session → **Install Xubuntu**
2. Follow installer: language, keyboard, normal install, erase disk (virtual disk only), set username/password.
3. Reboot — eject ISO if prompted (or Settings → Storage → remove it).

You now have a clean Xubuntu 24.04 desktop.

## Step 5: Install VirtualBox Guest Additions

Guest Additions improve resolution, mouse integration, clipboard, shared folders — strongly recommended.

In the running VM:

1. VirtualBox menu: **Devices** → **Insert Guest Additions CD image**
2. Open terminal (`Ctrl+Alt+T`):

   ```bash
   sudo apt update
   sudo apt install build-essential dkms linux-headers-$(uname -r)

## Step 6: Accessing SD Cards via USB Card Reader

Goal: Pass physical microSD (with ArkOS/dArkOS) into guest for direct access/editing.

1. Insert microSD into USB reader → plug into **host**.
2. Host: Safely unmount/eject the card (important on Linux/macOS hosts).
3. In VM (running): **Devices** → **USB** → select the reader/device.
4. In Xubuntu guest:
   - Opens in Thunar automatically (sidebar under Devices).
   - Mount point: `/media/$USER/ARKOS` or `/media/$USER/EASYROMS` or label/UUID-based (e.g. `/media/southoz/BOOT`, `/media/southoz/EASYROMS`).
   - Use `lsblk -f` to confirm:
     ```
     NAME   FSTYPE   LABEL      MOUNTPOINT
     sdb
     ├─sdb1 vfat     BOOT       /media/southoz/BOOT
     ├─sdb2 ext4     rootfs     /media/southoz/rootfs  (or not auto-mounted)
     └─sdb3 exfat    EASYROMS   /media/southoz/EASYROMS
     ```

**If not auto-mounted** (e.g. ext4 root):
```bash
sudo mkdir /mnt/arkos-root
sudo mount /dev/sdb2 /mnt/arkos-root   # adjust sdb2 → your root partition
```

**Unmount safely**:
- Right-click in Thunar → Eject/Unmount
- Or: `udisksctl unmount -b /dev/sdb1`


## Step 7: Mounting dArkOS / ArkOS .img Files Directly (No Physical SD Needed)

If you have the `.img` file on host → share folder to guest (or copy via USB), or download in guest.

These are **raw disk images** (not single partitions), so use **loop devices** + **offset** or **kpartx** to access partitions.

These images can be mounted as read only in Thundar by right clicking on the file and selecting **Mount Image**

### Method 1: Simple (Recommended) — Using `kpartx` (auto-detects partitions)

1. Install tools:
   ```bash
   sudo apt update
   sudo apt install kpartx exfat-fuse exfatprogs
   ```

2. Mount the image:
   ```bash
   sudo losetup -f --show ArkOS.img    #outputs e.g. /dev/loop0
   # Example output: /dev/loop0
   sudo kpartx -av /dev/loop0              # creates /dev/mapper/loop0p1, loop0p2, etc.
   lsblk                                   # see partitions
   ```
4. Browse in Thunar or terminal (`cd /mnt/easyroms` → add ROMs, edit configs).

5. Clean up when done:
   ```bash
   sudo umount /mnt/easyroms /mnt/arkos-root /mnt/arkos-boot
   sudo kpartx -d /dev/loop0
   sudo losetup -d /dev/loop0
   ```

This setup lets you edit ROMs/configs in ArkOS/dArkOS images safely in the VM, or work directly on physical cards via USB reader.