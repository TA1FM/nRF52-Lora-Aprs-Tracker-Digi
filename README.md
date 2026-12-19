# TA1FM nrf52 Lora Aprs Tracker, Digipeater, Aprs Mesajlaşma, WX istasyon, Telemetri - Hepsi Bir Arada 
## 🧪 Güncel BETA: v1.3.2 BETA5.3 — 19 Aralık 2026

| Dosya | Kullanım |
|---|---|
| [TA1FM_nrf52_Tracker_v1.3.2_BETA5.3.ino.uf2](./TA1FM_nrf52_Tracker_v1.3.2_BETA5.3.ino.uf2) | USB UF2 bootloader |
| [TA1FM_nrf52_Tracker_v1.3.2_BETA5.3.ino.zip](./TA1FM_nrf52_Tracker_v1.3.2_BETA5.3.ino.zip) | Nordic BLE DFU paketi |
| [TA1FM_nrf52_Tracker_v1.3.2_BETA5.3.ino.hex](./TA1FM_nrf52_Tracker_v1.3.2_BETA5.3.ino.hex) | Intel HEX — uyumlu programlayıcı ile |

**BETA5.3 yenilikleri:**
- BME280 / BMP280 otomatik sensör algılama (I2C 0x76 / 0x77). BMP280 ile sıcaklık ve basınç; BME280 ile ayrıca nem. Sensör yoksa pil telemetrisi korunur.
- Park sembolünde APRS overlay desteği: örneğin `confirm parksymbol P>`.
- BETA5.1 RF hata kurtarma sistemi ve `radio?` teşhis komutu korunur.
- Sensör durumunu `b` ile sorgulayın; sensör tipi değiştiğinde telemetri kanal tanımlarını `telem defs` ile yeniden gönderin.
- Bu bir test sürümüdür; v1.3.1 kararlı sürüm korunmaktadır. ZIP dosyasını UF2 sürücüsüne kopyalamayın. BETA5.3 için [güncel USB/BLE panelini](https://ta1fm.github.io/TA1FM-nrf52-Aprs-Tracker-Configurator/) kullanın. Panel doğrulama testleri başarılıdır; fiziksel cihaz testi ayrıca yapılmalıdır.

## Güncel kararlı sürüm v1.3.1 - 28.11.2026

** [ v1.3.1 SON sürümünü indir](https://github.com/TA1FM/nRF52-Lora-Aprs-Tracker-Digi/releases/tag/v1.3.1)**
**[Güncel Birleşik Kontrol Panelini Aç (BETA5.3 uyumlu)](https://ta1fm.github.io/TA1FM-nrf52-Aprs-Tracker-Configurator/)**


## 🚀 Önceki versiyonlardaki özelliklere ilave edilen Başlıca Özellikler
## Oled Ekran ve  Lora Chip Seçimi Desteği!
- **Oled Ekran desteği:** SH1106 ve SSD1306 Oled ekranları açılışta otomatik tanıma sürücü seçme ve kaydetme.
- **LoRa Chip desteği:** SX1262 ve SX1268 açılışta otomatik tanıma  sürücü seçme ve kaydetme.


## 📡 Önceki kararlı sürüm: v1.3.0 STABLE — 24 Kasım 2026

**[📦 v1.3.0 STABLE sürümünü indir](https://github.com/TA1FM/nRF52-Lora-Aprs-Tracker-Digi/releases/tag/v1.3.0)** · [Sürüm notları](./RELEASE_NOTES_V1_3_0_STABLE.md)

**Firmware dosyaları GitHub Releases → Assets bölümünde:**  `TA1FM_nrf52_Tracker_v1.3.0_STABLE.ino.uf2`, `TA1FM_nrf52_Tracker_v1.3.0_STABLE.ino.zip` (BLE DFU paketi). **ZIP dosyasını UF2 sürücüsüne kopyalamayın.**

### 🌐 Güncel uyumlu USB / BLE kontrol paneli

**[TA1FM v1.3.0 birleşik kontrol panelini aç](https://ta1fm.github.io/TA1FM-nrf52-Aprs-Tracker-Configurator/BETA/TA1FM_Tracker_Control_Panel_v1.3.0_BETA2.html)**

Panelin dosya adında **BETA2** bulunması, panelin geliştirme revizyonunu ifade eder; **v1.3.0 STABLE firmware ile uyumludur**. Firmware için ayrıca yeni bir panel sürümü zorunlu değildir.

## 🇹🇷 Özellikler / Features

- **TRACKER:** GPS/GNSS, SMART/FIXED beacon, hareket ve park sembolleri (OLED hızlı seçim: **Car / Motorcycle / Walker**), APRS Comment ve ayrı Status paketi.
- **Sabit DIGI:** WIDE1/WIDE2 yol tekrarları, sabit konum beacon'ı; **internet iGate değildir**.
- **Mesajlaşma:** USB/BLE APRS mesajları, ACK ve sınırlı tekrar, son **3 gelen mesaj RAM'de** (yeniden başlatmada silinir); OLED'de en çok **6 kalıcı hazır mesaj**.
- **Bildirim:** Cihaza adresli yeni mesajda isteğe bağlı aktif buzzer ve **15/30/60 saniye** OLED uyandırma.
- **Telemetri:** `telem on` ile Base91 pil voltajı; sağlıklı BME280 varsa sıcaklık/nem/basınç da eklenir. **Sensör yoksa pil telemetrisi devam eder, sahte hava verisi gönderilmez.** `telem defs` sensör durumuna uygun APRS tanımlarını gönderir.
- **OLED:** SH1106/SSD1306; **SYSTEM STATUS** ve fiziksel OLED menüsünden çift onaylı **DFU MODE**.
- **Donanım ve ayarlar:** nRF52840 MiniMesh pin düzeni, SX1262/SX1268 seçimi, 433.775 MHz LoRa APRS; Direct Flash A/B kalıcı ayarlar.
- **Güncelleme:** Uyumlu bootloader ile USB UF2 veya Android Nordic BLE DFU ZIP. Web paneli DFU modunu başlatır; **ZIP'i web tarayıcısından aktarmak yerine Nordic DFU uygulamasını kullanın**.

### 🇹🇷 Türkçe belgeler

[Kurulum](./KURULUM_TR.md) · [Kullanım](./KULLANIM_TR.md) · [Seri komutlar](./SERI_KONSOL_KOMUT_REHBERI_TR.md) · [Pinler](./PIN_BAGLANTILARI_TR.md) · [v1.3.0 sürüm notları](./RELEASE_NOTES_V1_3_0_STABLE.md)

### 🇬🇧 English documentation

[Installation](./INSTALL_EN.md) · [User guide](./USER_GUIDE_EN.md) · [Serial commands](./SERIAL_CONSOLE_COMMAND_GUIDE_EN.md)

**Hardware warning:** This is not a universal nRF52840 firmware. Verify PCB variant, SPI/GPIO mapping, RF switch, TCXO, bootloader/SoftDevice and antenna before installation. Use an authorized amateur callsign and comply with local RF regulations. APRS ACK confirms device receipt, not human reading.

## 📁 Önceki sürümler / Archive

Eski v1.2.0 STABLE ve v0.9.x dosyaları/rehberleri arşiv olarak korunmaktadır. **Kararlı firmware için v1.3.1 Release dosyalarını kullanın; BETA5.3 test dosyaları yukarıdadır.** GitHub tarafından sunulan kaynak arşivi ile BLE DFU ZIP aynı şey değildir.

## 🛠️ TA1FM nRF52 LoRa APRS Tracker & Digi — PCB V1.0

Kendi cihazını yapmak isteyen amatör telsizciler için 70 × 45 mm, iki katmanlı PCB tasarımı yayınlanmıştır. nRF52840 Pro Micro SuperMini, Ra-01S LoRa, NEO-6M GPS, BME280 ve ön/arka OLED montaj seçenekleri için hazırlanmıştır.

A two-layer PCB design for amateur radio builders, with Gerber fabrication files, schematic, BOM and assembly notes in Turkish and English.

<p align="center"><img src="Hardware/PCB_V1.0/pcb1.png" width="350" alt="PCB layout 1"> <img src="Hardware/PCB_V1.0/pcb2.png" width="350" alt="PCB layout 2"></p>

<p align="center"><img src="Hardware/PCB_V1.0/pcb_3d_1.png" width="350" alt="PCB 3D view 1"><img src="Hardware/PCB_V1.0/pcb_3d_2.png" width="350" alt="PCB 3D view 2"></p>

**[📁 PCB V1.0 — Donanım dosyaları / Hardware files](./Hardware/PCB_V1.0/)**

[Gerber ZIP](./Hardware/PCB_V1.0/Gerber_TA1FM_nRF52_Tracker_V1.0.zip) · [Devre şeması / Schematic](./Hardware/PCB_V1.0/SCH_Schematic1_2026-12-14.pdf) · [BOM CSV](./Hardware/PCB_V1.0/TA1FM_nRF52_Tracker_BOM_V1.0.csv) · [BOM Excel](./Hardware/PCB_V1.0/TA1FM_nRF52_Tracker_BOM_V1.0%20%281%29.xlsx)

> **Deneysel donanım / Experimental hardware:** DRC: 0 hata / errors. Bu PCB sürümü henüz fiziksel olarak üretilip test edilmemiştir. / This PCB revision has not yet been physically fabricated or tested. 3D views are illustrative.

## 📸 Fotoğraflar / Photos

### Tamamlanmış Minimesh Tracker / Finished tracker

<p align="center"><img src="images/minimesh2.jpg" width="320" alt="TA1FM LoRa APRS Tracker"></p>

### Hardware / Donanım

| MicroMesh kartı | Minimesh İç Görünüm|
|:---:|:---:|
| <img src="images/deeplabstudio_micromesh_kart.jpg" width="340"> | <img src="images/minimesh1.jpg" width="340"> |

<p align="center"><img src="images/micromesh1.jpg" width="350" alt="MiniMesh Tracker"><img src="images/micromesh2.jpg" width="350" alt="MiniMesh inside"></p>

### Pro Micro DIY wiring / Bağlantı şeması

[![TA1FM nRF52 Tracker wiring diagram](images/TA1FM%20nRF52%20Tracker%20Ba%C4%9Flant%C4%B1%20%C5%9Eemas%C4%B1.png)](images/TA1FM%20nRF52%20Tracker%20Ba%C4%9Flant%C4%B1%20%C5%9Eemas%C4%B1.png)
### Battery Voltage Measurement

| Parameter | Value |
|---|---|
| ADC Pin | `P0.31` |
| GPIO Definition | `VBAT_PIN = 31` |
| ADC Resolution | 12-bit (0–4095) |
| ADC Measurement Voltage | 3.0 V |
| Voltage Divider Factor | 1.73 |

**Voltaj bölücü Direnç **

| Üst Resistor (R1) | Alt Resistor (R2) | Bölücü Katsayısı |
|---:|---:|---:|
| 73 kΩ | 100 kΩ | 1.73 |
| 36.5 kΩ | 50 kΩ | 1.73 |
| 24 kΩ | 33 kΩ | 1.73 |

**Not:** Direnç değerleri, 1,73'lük bir bölme faktörü için hesaplanan örnek kombinasyonlardır. 

Bu kendin yap şeması yalnızca referans amaçlıdır; gerçek PCB revizyonunu, RF anahtarını, TCXO'yu, güç tasarımını ve GPIO'yu doğrulayın. Faketec PCB V3 , V4, V5 ile uyumludur


**73 de TA1FM 📡**

