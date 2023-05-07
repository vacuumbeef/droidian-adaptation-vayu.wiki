# Installation guide
It is expected that you already [unlocked bootloader](https://forum.xda-developers.com/t/guide-unlock-root-how-to-unlock-bootloader-flash-arrowos-v11-0-rom-and-root-xiaomi-poco-x3-pro.4267623/) and installed [TWRP](https://dl.twrp.me/vayu/) or maybe any other recovery capable of flashing zips.

## Preparations
1. Download Lineage and adaptation from the latest [release](https://github.com/vacuumbeef/droidian-adaptation-vayu/releases).
2. Download Droidian from [here](https://github.com/droidian-images/droidian/releases) (droidian-OFFICIAL-phosh-phone-rootfs-api30-arm64)
3. Place everything on your SD card, or just in some directory if you want to adb sideload.

**Do not use usb 3.0 ports for sideloading, it can lead to problems**

## Installation
1. Reboot into TWRP
2. Factory reset, format data
3. Flash (or sideload) Lineage
4. Flash (or sideload) Droidian
5. Flash (or sideload) adaptation
6. Reboot
7. While booting do not press anything. After POCO logo, the Droidian logo will appear very shortly and disappear after a second or two, wait and do not press anything. The password is 1234.

## After install
1. Go to Software -> Updates, refresh, download and install updates.
2. Go to terminal
3. Enable batman service - `sudo systemctl enable batman` (again, the password is 1234)
4. Install ssh - `sudo apt install ssh`
5. To change default password - `sudo passwd droidian'
5. Reboot

Post-installation fixes and hacks