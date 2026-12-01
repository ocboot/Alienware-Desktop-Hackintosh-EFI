# Alienware Desktop — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-3-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Alienware Desktop** (Desktop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Alienware Alpha R2 ASM201** | - | - | macOS | [Download 7z](https://github.com/ocboot/Alienware-Desktop-Hackintosh-EFI/releases/download/latest/Alienware-Alpha-R2-ASM201-EFI.7z) · [Details](https://ocboot.com/alienware-alpha-r2-asm201-efi/) |
| **Alienware Aurora R3** | - | - | macOS | [Download 7z](https://github.com/ocboot/Alienware-Desktop-Hackintosh-EFI/releases/download/latest/Alienware-Aurora-R3-EFI.7z) · [Details](https://ocboot.com/alienware-aurora-r3-e3-1240-efi/) |
| **Alienware Aurora R7** | - | - | macOS | [Download 7z](https://github.com/ocboot/Alienware-Desktop-Hackintosh-EFI/releases/download/latest/Alienware-Aurora-R7-EFI.7z) · [Details](https://ocboot.com/alienware-aurora-r7-efi/) |

## Model Notes & BIOS Settings

### Alienware Alpha R2 ASM201

dGPU: GTX960, only supports installing macOS 10.13.6.

### Alienware Aurora R3

Alienware Aurora R3 (E3-1240, P67 chipset). Notes: XFX RX 580 is not supported; you can flash a Sapphire or ASUS RX 570 VBIOS.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Alienware-Desktop-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
