<div align="center">

![macOS Sonoma](https://img.shields.io/badge/macOS-Sonoma_14.8.2-000000?style=for-the-badge&logo=apple&logoColor=white)
![OpenCore](https://img.shields.io/badge/OpenCore-1.0.7-blue?style=for-the-badge&logo=opentable&logoColor=white)
![Model](https://img.shields.io/badge/Dell-Latitude_7400-0076D6?style=for-the-badge&logo=dell&logoColor=white)

<br />

<img src="https://cdn.jim-nielsen.com/macos/512/macos-sonoma-2023-09-26.png?rf=1024" width="140" alt="macOS Sonoma Logo"/>

# Dell Latitude 7400 Hackintosh

OpenCore EFI configuration for **Dell Latitude 7400** running **macOS Sonoma (14.8.2)**.

</div>

---

## 📊 Benchmark Scores

| Test Benchmark | Score / Result | Configuration |
| :--- | :--- | :--- |
| **Geekbench 5** | [View Score Result](https://browser.geekbench.com/v5/cpu/23905147) | Single Channel RAM |
| **Geekbench 5** | *Coming soon when RAM prices return to normal :b* | Dual Channel RAM |

---

## 💻 Hardware Specifications

| Component | Details / Specifications |
| :--- | :--- |
| **CPU** | [Intel® Core™ i5-8365U](https://www.intel.com/content/www/us/en/products/sku/193555/intel-core-i58365u-processor-6m-cache-up-to-4-10-ghz/specifications.html) (Whiskey Lake) |
| **iGPU** | Intel® UHD Graphics 620 |
| **RAM** | 8GB DDR4 2400MHz |
| **Audio** | [Realtek® ALC295](https://github.com/acidanthera/applealc/wiki/supported-codecs) (Layout-ID configured) |
| **Storage** | TOSHIBA KXG60ZNV256G NVMe |
| **Wi-Fi & Bluetooth** | Intel® Wireless-AC 9560 |
| **Trackpad** | I2C HID Touchpad |
| **Keyboard** | PS2 Keyboard |

---

## ⚙️ BIOS Settings

Make sure your BIOS is updated and configured properly before booting installer:

| Setting | Value / State |
| :--- | :--- |
| **BIOS Mode** | UEFI |
| **Secure Boot** | Disabled |
| **FastBoot** | Minimal |
| **SATA Mode** | AHCI |
| **Intel SGX** | Software Controlled |

---

## 🪪 SMBIOS Information

* **Supported SMBIOS**: `MacBookPro15,2` (Quad-Core 15W)

### 📌 Generating your own SMBIOS
> **Important:** Do NOT use the Serial Numbers from this repository directly. Generate your own values before logging into iCloud.

- [Dortania Platform Info Guide](https://dortania.github.io/OpenCore-Install-Guide/config.plist/haswell.html#platforminfo)
- [GenSMBIOS Tool](https://github.com/corpnewt/GenSMBIOS)

---

## 🚦 System Status & Compatibility

### ✅ Functional
* **Graphics**: Full QE/CI Hardware Acceleration (Intel UHD 620)
* **Power Management**: CPU Power Management optimized (VoltageShift undervolt CPU offset & cache `-100mV`, PL1: 20W, PL2: 25W)
* **Power Features**: Restart, Sleep, Shutdown, and Hibernate (`hibernatemode 3`, default `pmset`, auto-hibernate on battery < 50%)
* **Display Output**: HDMI Port
* **USB Ports**: All ports mapped (2x USB 3.0, 2x USB 2.0, Type-C running USB 2.0 & 3.0)
* **Wireless**: Wi-Fi & Bluetooth (Intel AC 9560)
* **Input Devices**: Touchpad with Gestures, Touchscreen, Keyboard
* **Audio**: Internal Speakers, Microphone, & 3.5mm Combo Jack (fixed via `ALCPlugFix`)
* **Camera**: Built-in Web Camera

### ❌ Non-Functional
* DRM content in Safari (Apple limitation on iGPU-only setups)
* Find My Device

### ⚠️ Untested
* AirDrop (Intel AC 9560 limits)
* Thunderbolt Features
* Screen Mirroring / AirPlay Receiver
* iMessage & FaceTime (Requires valid generated SMBIOS)

---

## 🔗 Resources & Credits

* [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg)
* [Hackintool](https://github.com/headkaze/Hackintool)
* [OpenCore Configurator](https://mackie100projects.altervista.org/opencore-configurator/)
* [ProperTree](https://github.com/corpnewt/ProperTree)
* [About-This-Hack](https://github.com/0xCUB3/About-This-Hack)

---

## 🙏 Special Thanks

* **God**
* [Apple](https://www.apple.com) for macOS
* [Acidanthera Team](https://github.com/acidanthera) for OpenCore ecosystem & Kexts
* [Dortania Team](https://github.com/orgs/dortania/people) for the OpenCore Install Guide

---

## 📬 Contact & Support

* **Telegram**: [@naufaliosk](https://t.me/naufaliosk)
* **Support Me**: [Saweria / Buy me a coffee](https://saweria.co/Naufaal)

---

## 🖼️ Screenshots

<div align="center">

<img src="https://raw.githubusercontent.com/naufalriansyah/Sonoma-Dell-7400/main/Resource/Screenshot%202025-11-18%20at%2014.10.16.png" width="48%" /> <img src="https://raw.githubusercontent.com/naufalriansyah/Sonoma-Dell-7400/main/Resource/Screenshot%202025-11-18%20at%2014.17.57.png" width="48%" />

<br/><br/>

<img src="https://raw.githubusercontent.com/naufalriansyah/Sonoma-Dell-7400/main/Resource/Screenshot%202025-11-18%20at%2022.31.47.png" width="98%" />

<br/><br/>

<img src="https://raw.githubusercontent.com/naufalriansyah/Sonoma-Dell-7400/main/Resource/Screenshot%202025-11-18%20at%2022.31.53.png" width="98%" />

<br/><br/>

<img src="https://raw.githubusercontent.com/naufalriansyah/Sonoma-Dell-7400/main/Resource/Screenshot%202025-11-18%20at%2022.32.58.png" width="98%" />

<br/><br/>

<img src="https://raw.githubusercontent.com/naufalriansyah/Sonoma-Dell-7400/main/Resource/Screenshot%202025-11-18%20at%2022.33.19.png" width="98%" />

</div>
