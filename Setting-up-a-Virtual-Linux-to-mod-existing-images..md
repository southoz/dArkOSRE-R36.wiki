# Setting Up Xubuntu 24.04 LTS Virtual Machine in VirtualBox (with USB SD Card Reader + dArkOS/ArkOS .img Mounting)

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

## Step 1–5: VM Creation, Settings, Installation, Guest Additions

(Follow previous guide sections: Create VM, enable USB 3.0 (xHCI), EFI, 4–8 GB RAM, install Xubuntu, add Guest Additions.)

**Key USB setting reminder**:
- VM Settings → USB → Enable USB Controller → USB 3.0 (xHCI)
- Plug reader + SD card into host → unmount from host if needed → VM menu: Devices → USB → select your card reader (e.g. "Generic USB Mass Storage")

In guest → card appears as `/dev/sdX` (check with `lsblk`), auto-mounts under `/media/$USER/` if formatted (FAT/exFAT/ext4).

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

### Method 1: Simple (Recommended) — Using `kpartx` (auto-detects partitions)

1. Install tools:
   ```bash
   sudo apt update
   sudo apt install kpartx exfat-fuse exfatprogs
   ```

2. Mount the image:
   ```bash
   sudo losetup -f --show ArkOS.img    # -P creates partition devices; outputs e.g. /dev/loop0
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