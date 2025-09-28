# TWRP Device Tree for OnePlus 13 (dodge)  

This repository contains the TWRP device tree for the OnePlus 13 (Codename: `dodge`) with Snapdragon 8 Gen 3 (SM8750), intended for Android 15.

---

## 📱 Device Information  

- **Device Codename:** `dodge`  
- **Model Number:** CPH2653 (EU Variant)  
- **SoC:** Qualcomm SM8750 (Snapdragon 8 Gen 3 / "sun")  
- **Android Version:** 15  
- **A/B Partitions:** Yes  
- **Recovery Partitions:** `recovery_a`, `recovery_b`  
- **init_boot.img:** Present  
- **AVB 2.1:** Enforced

---

## ⚙️ Features  

- MTP support  
- USB-OTG mounting (planned)  
- Dynamic partition support  
- Fastboot-bootable recovery image  
- Encryption support (in progress)  
- Touchscreen driver: `synaptics_tcm_spi` (testing phase)

---

## 🛠️ Build Instructions  

```bash
# Initialize TWRP build environment
repo init -u https://github.com/minimal-manifest-twrp/platform_manifest_twrp_aosp.git -b twrp-12.1
repo sync

# Clone this device tree into the correct path
git clone https://github.com/SanHelios1981/android_device_oneplus_dodge_twrp.git device/oneplus/dodge

# Start build
. build/envsetup.sh
lunch twrp_dodge-eng
make recoveryimage -j$(nproc)
```

## 📦 Output  
The built image will be located at:  
```
out/target/product/dodge/recovery.img
```

## 💬 Notes
!!! This tree is WIP and experimental!!!
Do **not** disable AVB unless explicitly testing.  
Use `fastboot boot recovery.img` instead of flashing during early testing.  
Avoid `fastboot flash` unless fully verified.

## 🧾 License

This device tree is published under the MIT License, unless otherwise noted in specific files.

---

# TWRP-Gerätetreiber für das OnePlus 13 (dodge)

Dieses Repository enthält den TWRP-Gerätetreiber für das OnePlus 13 (Codename: `dodge`) mit Snapdragon 8 Gen 3 (SM8750), optimiert für Android 15.

## 📱 Geräteinformationen

- **Geräte-Codename:** `dodge`  
- **Modellnummer:** CPH2653 (EU-Variante)  
- **SoC:** Qualcomm SM8750 (Snapdragon 8 Gen 3 / „sun“)  
- **Android-Version:** 15  
- **A/B-Partitionierung:** Ja  
- **Recovery-Partitionen:** `recovery_a`, `recovery_b`  
- **init_boot.img:** Vorhanden  
- **AVB 2.1:** Erzwingt Integritätsprüfung

## ⚙️ Funktionen

- MTP-Unterstützung  
- USB-OTG-Mounting (geplant)  
- Unterstützung für dynamische Partitionen  
- Recovery kann über Fastboot gebootet werden  
- Unterstützung für Verschlüsselung (in Arbeit)  
- Touch-Treiber: `synaptics_tcm_spi` (Testphase)

## 🛠️ Bauanleitung

```bash
# TWRP-Build-Umgebung initialisieren
repo init -u https://github.com/minimal-manifest-twrp/platform_manifest_twrp_aosp.git -b twrp-12.1
repo sync

# Diesen Gerätetreiber in den richtigen Pfad klonen
git clone https://github.com/SanHelios1981/android_device_oneplus_dodge_twrp.git device/oneplus/dodge

# Build starten
. build/envsetup.sh
lunch twrp_dodge-eng
make recoveryimage -j$(nproc)
```

## 📦 Ausgabe  
Das erstellte Recovery-Image befindet sich unter:
```
out/target/product/dodge/recovery.img
```

## 💬 Hinweise
!!! Dieses Tree ist noch in Entwicklung und experimentell!!!
AVB (Android Verified Boot) bitte **nicht deaktivieren**, außer zu Testzwecken.  
Für erste Tests empfiehlt sich:
```
fastboot boot recovery.img
```
Flashen via `fastboot flash` nur nach erfolgreicher Prüfung durchführen.

## 🧾 Lizenz
Dieses Projekt steht unter der MIT-Lizenz, sofern in einzelnen Dateien nichts anderes angegeben ist.

---

Built by SanHelios1981 · Mentored by GPT-4 (OnePlus Dev Project)
