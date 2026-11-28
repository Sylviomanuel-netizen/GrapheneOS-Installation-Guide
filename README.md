![BLACKARCH OPS | GrapheneOS-Installation-Guide](file_000000005d0c81fbbec6fb971f8543a0.png)

# BLACKARCH OPS | GrapheneOS Installation Guide

![GrapheneOS](https://img.shields.io/badge/GrapheneOS-Security-black?style=for-the-badge)
![Android](https://img.shields.io/badge/Android-Pixel-darkred?style=for-the-badge&logo=android)
![Linux](https://img.shields.io/badge/Linux-Supported-black?style=for-the-badge&logo=linux)
![WebUSB](https://img.shields.io/badge/WebUSB-Installation-darkred?style=for-the-badge)

**RESEARCH & INVESTIGATION | MOBILE SECURITY**

[Español](README.es.md) · [Official installer](https://grapheneos.org/install/web) · [Requirements](docs/requirements.md) · [Verification](docs/verification.md)

An independent educational guide for installing GrapheneOS on supported Google Pixel devices through the official browser-based installer. Pixel 9 is our reference model; this documentation revision has not been independently flash-tested.

> **DATA LOSS WARNING:** unlocking, flashing and relocking erase user data. Make and verify a backup before beginning.

## Installation workflow

| Stage | Action |
|---|---|
| 01 | Check device eligibility and OEM unlock availability. |
| 02 | Prepare an updated supported browser, host and direct USB data cable. |
| 03 | Enable developer options and OEM unlocking in Android settings. |
| 04 | Boot into Fastboot Mode by holding volume down during startup. |
| 05 | Connect the device and open the official installer. |
| 06 | Unlock the bootloader and confirm on the device. |
| 07 | Download the release and flash it using the official interface. |
| 08 | After successful flashing, relock the bootloader and confirm. |
| 09 | Start GrapheneOS, disable OEM unlocking and verify installation. |

Always follow the live [official instructions](https://grapheneos.org/install/web) for the detailed sequence and device-specific requirements. If flashing fails, stop and seek official guidance before relocking. No rooting or Magisk is required.

## Browser compatibility

Check the official compatibility list. Supported options include Chrome, Edge, Chromium where supported, Vanadium on GrapheneOS, and Brave with Shields disabled for the installer. Avoid private browsing and unsupported sandboxed browser packages.

## Further reading

- [Requirements and troubleshooting](docs/requirements.md)
- [Post-installation verification](docs/verification.md)
- [Security policy](SECURITY.md)
- [Official usage guide](https://grapheneos.org/usage)
- [Official FAQ](https://grapheneos.org/faq)

## Independence

BLACKARCH OPS is an independent educational project, not affiliated with or endorsed by GrapheneOS or Google. All upstream credit belongs to the respective developers. This repository distributes documentation only, not firmware or modified installers.
