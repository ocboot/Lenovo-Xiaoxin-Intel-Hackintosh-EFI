# Lenovo Xiaoxin Intel — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-12-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Lenovo Xiaoxin Intel** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Lenovo Xiaoxin 310-14ISK** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Xiaoxin-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Xiaoxin-310-14ISK-EFI.7z) · [Details](https://ocboot.com/lenovo-310-14isk-efi/) |
| **Lenovo Xiaoxin 700-15ISK** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Xiaoxin-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Xiaoxin-700-15ISK-EFI.7z) · [Details](https://ocboot.com/lenovo-700-15isk-efi/) |
| **Lenovo Xiaoxin Air 12** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Xiaoxin-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Xiaoxin-Air-12-EFI.7z) · [Details](https://ocboot.com/lenovo-air-12-efi/) |
| **Lenovo Xiaoxin Air 14IIL 2020** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Xiaoxin-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Xiaoxin-Air-14IIL-2020-EFI.7z) · [Details](https://ocboot.com/lenovo-air-14iil-2020-efi/) |
| **Lenovo Xiaoxin Air 14IWL 2019** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Xiaoxin-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Xiaoxin-Air-14IWL-2019-EFI.7z) · [Details](https://ocboot.com/lenovo-air-14iwl-2019-efi/) |
| **Lenovo Xiaoxin Air 15 2019** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Xiaoxin-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Xiaoxin-Air-15-2019-EFI.7z) · [Details](https://ocboot.com/lenovo-air-15-2019-efi/) |
| **Lenovo Xiaoxin Air 15IIL 2020** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Xiaoxin-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Xiaoxin-Air-15IIL-2020-EFI.7z) · [Details](https://ocboot.com/lenovo-air-15iil-2020-efi/) |
| **Lenovo Xiaoxin Air 15IKBR 2018** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Xiaoxin-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Xiaoxin-Air-15IKBR-2018-EFI.7z) · [Details](https://ocboot.com/lenovo-air-15ikbr-2018-efi/) |
| **Lenovo Xiaoxin Chao 7000-13 14 15** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Xiaoxin-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Xiaoxin-Chao-7000-13-14-15-EFI.7z) · [Details](https://ocboot.com/lenovo-7000-13-14-15-efi/) |
| **Lenovo Xiaoxin Pro 13IML 2019 2020** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Xiaoxin-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Xiaoxin-Pro-13IML-2019-2020-EFI.7z) · [Details](https://ocboot.com/lenovo-pro-13iml-2019-2020-efi/) |
| **Lenovo Xiaoxin RUI7000** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Xiaoxin-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Xiaoxin-RUI7000-EFI.7z) · [Details](https://ocboot.com/lenovo-rui7000-efi/) |
| **Lenovo Xiaoxin V1000 V2000** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Xiaoxin-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Xiaoxin-V1000-V2000-EFI.7z) · [Details](https://ocboot.com/lenovo-v1000-v2000-efi/) |

## Model Notes & BIOS Settings

### Lenovo Xiaoxin 310-14ISK

Compatible with: IdeaPad 310-14ISK.

### Lenovo Xiaoxin 700-15ISK

iGPU, audio, Ethernet, Wi-Fi, Bluetooth, trackpad, battery, HiDPI, external display (plug in after booting), webcam, and all three USB ports work.

This EFI also supports macOS Monterey.

Compatible with: IdeaPad 700-15ISK.

### Lenovo Xiaoxin Air 12

12-inch laptop with a 6th Gen CPU—similar to the Xiaomi Air 12 with essentially identical hardware. Can run Monterey 12, though an older version like Big Sur 11 is still recommended.

Also, the built-in SSD is too small; upgrading to 256GB or larger is recommended.

### Lenovo Xiaoxin Air 14IIL 2020

Among the final 10th Gen laptops supported by Hackintosh, the Xiaoxin Air 14 is relatively polished with a sharp, bright display. Although the i5-1035G1 isn't very powerful, it runs Sonoma very smoothly.

Tested on Xiaoxin Air 14 2020 Ice Lake (IckLake) models with i5-1035G1 / i7-1065G7 and 1080P display; other screen resolutions may not be supported.

Audio and trackpad work properly; microphone does not work.

External display is untested.

### Lenovo Xiaoxin Air 14IWL 2019

Xiaoxin Air 14 2019.

Compatible with: IdeaPad S540_S340-14IWL.

### Lenovo Xiaoxin Air 15 2019

Requires `Insyde_Advanced_Settings_Tools` to modify DVMT and disable CFG Lock.

Possibly compatible with: IdeaPad S540-13IML.

### Lenovo Xiaoxin Air 15IIL 2020

1080P display—this EFI will NOT work on the 4K display variant! Trackpad and Bluetooth work; Intel Wi-Fi card.

Trackpad works.

If using an Intel Optane SSD, use `config-Optane.plist` (rename it to `config.plist`).

Compatible with: IdeaPad 5-15IIL05.

### Lenovo Xiaoxin Air 15IKBR 2018

Compatible with: IdeaPad 530S-15IKB / Yangtian S530-15IKB.

### Lenovo Xiaoxin Chao 7000-13 14 15

If the unit only has the stock 4GB RAM, Ventura 13.6 will feel tight; upgrading to 8GB or 16GB is recommended for a better experience.

Universal EFI for Lenovo Xiaoxin Chao 7000 Pro-13 (7th Gen / 8th Gen i7-8550U platform). Supports Big Sur 11 through Sonoma 14; Ventura 13 is recommended for the best balance of smoothness and stability.

### Lenovo Xiaoxin Pro 13IML 2019 2020

Must change DVMT to 64MB using `Insyde_Advanced_Settings_Tools` first, otherwise it will fail to boot.

First update the BIOS to the latest version downloaded from Lenovo's official website.

You must use `Insyde_Advanced_Settings_Tools` to set DVMT to 64MB: run the execution `.bat` script inside `Insyde_Advanced_Settings_Tools` and select the option to set DVMT to 64MB.

Compatible with: IdeaPad 5-14IIL05.

### Lenovo Xiaoxin RUI7000

Compatible with: Legion E520-15IKB & Legion Y520-15IKBA.

### Lenovo Xiaoxin V1000 V2000

Possibly compatible with: IdeaPad Z40-70.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Lenovo-Xiaoxin-Intel-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
