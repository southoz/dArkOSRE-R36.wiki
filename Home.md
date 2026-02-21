# 🕹️ dArkOS-G80CA-RE Wiki

<p align="center">
<img width="408" height="640" alt="image" src="https://github.com/user-attachments/assets/d0334598-9296-466f-8e6e-4ca2e15daf70" />
</p>

**Customized dArkOS Operating System for G80C and G80CA-MB R36S clones**
**Bringing the bests dArkOS experience to your G80CA.** Perfect for retro emulation on G80CA hardware with tweaks for seamless performance, controls, and battery management.

## 🚀 Quick Overview
- **Base**: Modified dArkOS RG351MP Operating System with dArkOS hardware layer compatibility.
- **Target**: G80C-MB V.1, G80CA-MB V1.2 and G80CA-MB V1.3 clones (R36S-style devices with Panel 8 or 9 screens).
- **Key Enhancements**:
  - Function button integration.
  - Support for Hotkey Volume, Brightness and Gamma controls.
  - Native joystick mapping (RG351MP layout).
  - Full Wi-Fi support (rtl8192cu, rtl8821cu, rtl8812au, mt7601u).
  - Audio (speakers + headphones).
  - Optimised battery charging (800mAh) and shutdown voltages.

## 🔋 Clone LED Behaviour
The device's LED is fully managed by dArkOS Battery LED services.

| Color     | Status                  |
|-----------|-------------------------|
| **Blue**  | Normal operation (battery ≥20%) |
| **Violet** & **Red** (blinking) | Low battery warning (<20%, or critically low voltage) |
| **Pink** & **Blue** (blinking) | Charging (plugged in) |


## 📥 Installation & Updates
- **Fresh Install**: [Operating System Installation Guide](https://github.com/southoz/dArkOS-G80CA-RE/wiki/Firmware-Installation)
  - Supports **Panel 8** (standard DTB) & **Panel 9** (DTB swap required).
- **Upgrade (Preserve ROMs)**: [Operating System Upgrade Guide](https://github.com/southoz/dArkOS-G80CA-RE/wiki/Firmware-Upgrade-Guide)
  - Dual-SD setup recommended (OS on right slot, ROMs on left EASYROMS).

## ⚠️ Known Limitations & Issues
- USB Tethering

## 🛠️ Troubleshooting
Common fixes at your fingertips:

| Issue                          | Solution |
|--------------------------------|----------|
| **Black Screen** | Hold power button 10s, release, press 2s to reboot. |
| **Fuzzy lines / Wrong display** | Power off, remove battery 10min, reflash with correct DTB (Panel 8/9). |
| **Grey overlays/shaders** | WIP guide coming—disable via config edits (inspired by upstream dArkOS). |
| **Stuck on logo** | Verify image hash, reflash, try new SD card (SanDisk/Kingston recommended). |

## 🌐 Resources
- [Repository](https://github.com/southoz/dArkOS-G80CA-RE) – Source, files, & updates.
- [Upstream dArkOS](https://github.com/christianhaitian/dArkOS)
- Communities: r/R36S, r/SBCGaming, Retro Handhelds Discord.

**Credits**: Built on aArkOS & dArkOS – huge thanks to christianhaitian & the community!

---

*Last updated: Jan 8, 2026. Questions? Open an issue or ping @southoz.* ✨