# HP EliteBook 8460p – OpenCore EFI (Hackintosh)

Pre-built OpenCore EFI for the **HP EliteBook 8460p**  
Tested and working up to **macOS Sequoia (15.x)**  
macOS Tahoe (16) might work with OpenCore Legacy Patcher (OCLP) – untested, but Intel HD 3000 should still be supported via OCLP post-install patches.

![](https://img.shields.io/badge/macOS-Sequoia-brightgreen) ![](https://img.shields.io/badge/Status-Working-blue) ![](https://img.shields.io/badge/OCLP-Required-orange)

## What's Working ✅
- CPU (i5/i7 Sandy Bridge)
- Intel HD Graphics 3000 (requires OCLP root patches after install)
- Trackpad + Keyboard
- Audio (AppleALC)
- Ethernet
- WiFi (via itlwm.kext + HeliPort app)
- Bluetooth (if your card has it)
- Sleep/Wake
- Battery status
- USB ports

> **Note**: You **must** run OpenCore Legacy Patcher after installation to patch the graphics drivers (HD 3000 is no longer natively supported in Ventura+).

## WiFi Setup
This EFI uses **itlwm.kext** (best compatibility for Intel cards on this era).

- To add your WiFi credentials manually:  
  Edit → `EFI/OC/Kexts/itlwm.kext/Contents/Info.plist`  
  Look for the `<key>SSID</key>` and `<key>Password</key>` fields.

- Easier method (recommended):  
  After macOS is installed, download and use **HeliPort** (GUI for itlwm) – it handles everything.

## Installation Guide

### 1. Prepare the USB
1. Use **Rufus** (Windows) or `dd`/Etcher (Mac/Linux)
2. Format: **GPT** partition scheme, **FAT32**, non-bootable
3. Copy the entire **EFI** folder from this repo to the root of the USB
4. Copy your macOS Recovery image (`BaseSystem.dmg` or `Install macOS Sequoia.app` → `Contents/SharedSupport/BaseSystem.dmg`) to the root

### 2. BIOS Settings (Critical!)
Boot the laptop → spam **F10** to enter BIOS:
- Disable all boot devices **except USB** (disable HDD, CD/DVD, Network, etc.)
- This forces the F9 boot menu to show "EFI Boot File" option
- Set USB as first boot device if possible
- Disable Secure Boot (it’s already off by default)
- Disable Fast Boot

### 3. Boot the USB
1. Insert USB → power on → spam **F9** for Boot Menu
2. Choose **EFI USB Device** → **EFI Boot File**
3. Navigate to `EFI/BOOT/BOOTx64.efi`
4. OpenCore picker appears → select your recovery image (`Install macOS Sequoia` or similar)
5. Wait... (black screen + silence is normal for ~30-60 sec)
6. You should eventually see verbose text → you're in the installer!

### 4. Install macOS
1. Open **Disk Utility**
2. Erase internal drive as **APFS** or **Mac OS Extended (Journaled)** with **GUID Partition Map**
3. Quit Disk Utility → install macOS normally

### 5. Post-Install Steps
1. Copy the EFI folder from USB to your internal drive's EFI partition
2. Download and run **OpenCore Legacy Patcher** → Apply root patches (especially graphics)
3. Install **HeliPort** for easy WiFi management
4. Enjoy your 2011 laptop running macOS in 2025! 

## Credits & Thanks
- Acidanthera (OpenCore, kexts)
- OpenCore Legacy Patcher team
- Dortania Guide (the bible)

Made with ❤️ by a fellow 8460p enjoyer  
*Steve Jobs would be proud*

---

Feel free to star ⭐ this repo if it helped you!
