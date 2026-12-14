# TA1FM nRF52 LoRa APRS Tracker & Digi — PCB V1.0

[Türkçe](#türkçe) | [English](#english)

<p align="center"><img src="pcb1.png" width="350" alt="PCB layout 1"> <img src="pcb2.png" width="350" alt="PCB layout 2"></p>

![PCB 3D view 1](pcb_3d_1.png)
![PCB 3D view 2](pcb_3d_2.png)

## Türkçe

TA1FM nRF52 LoRa APRS Tracker & Digi projesi için hazırlanmış iki katmanlı PCB tasarımıdır. Kart, amatör telsizcilerin kendi cihazlarını monte edebilmeleri için Gerber üretim dosyaları, devre şeması ve malzeme listesi ile paylaşılmaktadır.

### Teknik özellikler

- PCB: V1.0 (kart üzerindeki işaret: V1), 70 × 45 mm, 2 katman.
- nRF52840 Pro Micro SuperMini geliştirme kartı.
- Ai-Thinker Ra-01S LoRa modülü, 433 MHz bandı; hedef APRS frekansı 433,775 MHz.
- GY-NEO6MV2 (NEO-6M) GPS kartı, BME280 sensör bağlantısı ve ön/arka OLED montaj seçenekleri.
- Batarya girişi, harici 5 V girişi, yandan sürgülü ON/OFF anahtarı, USER ve RESET butonları, aktif buzzer ve SMA anten konnektörü.
- Dört adet Ø2,7 mm M2.5 montaj deliği. LoRa modülü SMD; ana taşıyıcı kartın diğer temel parçaları delikli montaja (THT) uygun tasarlanmıştır.

### Dosyalar

| Dosya | Açıklama |
|---|---|
| [Gerber ZIP](Gerber_TA1FM_nRF52_Tracker_V1.0.zip) | PCB üretim dosyaları ve delik dosyaları |
| [BOM — CSV](TA1FM_nRF52_Tracker_BOM_V1.0.csv) | Malzeme listesi |
| [BOM — Excel](TA1FM_nRF52_Tracker_BOM_V1.0%20%281%29.xlsx) | Malzeme listesi ve teknik notlar |
| [Devre şeması — PDF](SCH_Schematic1_2026-12-14.pdf) | Elektriksel bağlantılar |

### Montaj ve ilk çalıştırma

1. Gerber ZIP dosyasını PCB üreticisine yükleyin; siparişten önce katmanları, delikleri, kart sınırını ve üretilebilirlik (DFM) kontrolünü inceleyin.
2. Malzemeleri BOM'a göre temin edin. Modül revizyonlarını, pin sıralamalarını, footprint ölçülerini ve besleme polaritelerini gerçek parçalarla karşılaştırın.
3. R1 (B+ ile ADC arasında) 1 MΩ, R2 (ADC ile GND arasında) 1,5 MΩ, tercihen %1 toleranslıdır. C1 10 µF, C2 100 nF'dir. Batarya bölücüsünün teorik katsayısı 1,6667'dir. Ayarlanabilir batarya katsayısını destekleyen firmware'de başlangıç olarak `battery factor 1.6667` kullanılabilir; multimetreyle kalibre edin.
4. OLED1 ve OLED2 alternatif montaj konumlarıdır; tek ekran kullanın. GPS kartını yalıtkan desteklerle monte edin ve lehim uçlarının kısa devre yapmasını önleyin.
5. Enerji vermeden önce kısa devre, polarite ve bağlantı kontrollerini yapın. nRF52840 kartının regülatör akım kapasitesini, buzzer GPIO yükünü ve RF modülünün uyumluluğunu doğrulayın. USB, harici 5 V ve batarya beslemelerini birlikte kullanmadan önce ilgili kartın güç devresini kontrol edin. RF hattının empedansı ve anten boşlukları üretim ve montaj öncesinde ayrıca doğrulanmalıdır.

> **Deneysel donanım:** Bu PCB EasyEDA DRC kontrolünden sıfır hata ile geçmiştir; ancak bu PCB sürümü henüz fiziksel olarak üretilip test edilmemiştir. DRC sonucu elektriksel çalışma veya RF performansı garantisi değildir. 3D görüntüler temsilidir. EasyEDA düzenlenebilir kaynak proje dosyası bu pakete dahil değildir.

## English

A two-layer PCB design for the TA1FM nRF52 LoRa APRS Tracker & Digi project, shared with Gerber fabrication files, schematic and bill of materials for amateur radio builders.

### Specifications

- PCB V1.0 (marked V1), 70 × 45 mm, two layers.
- nRF52840 Pro Micro SuperMini development board.
- Ai-Thinker Ra-01S LoRa module, 433 MHz band; intended APRS frequency: 433.775 MHz.
- GY-NEO6MV2 (NEO-6M) GPS board, BME280 sensor connector, and front/rear OLED mounting options.
- Battery input, external 5 V input, side-actuated ON/OFF switch, USER and RESET buttons, active buzzer and SMA antenna connector.
- Four Ø2.7 mm M2.5 mounting holes. The LoRa module is SMD; the other main carrier-board parts are designed for through-hole mounting.

### Downloads

| File | Description |
|---|---|
| [Gerber ZIP](Gerber_TA1FM_nRF52_Tracker_V1.0.zip) | PCB fabrication and drill files |
| [BOM — CSV](TA1FM_nRF52_Tracker_BOM_V1.0.csv) | Bill of materials |
| [BOM — Excel](TA1FM_nRF52_Tracker_BOM_V1.0%20%281%29.xlsx) | Bill of materials and technical notes |
| [Schematic — PDF](SCH_Schematic1_2026-12-14.pdf) | Electrical connections |

### Assembly and first power-up

1. Upload the Gerber ZIP to a PCB manufacturer. Review layers, holes, outline and DFM results before ordering.
2. Obtain components using the BOM. Verify actual module revisions, pinouts, footprint dimensions and supply polarity.
3. R1 (B+ to ADC) is 1 MΩ and R2 (ADC to GND) is 1.5 MΩ, preferably 1% tolerance. C1 is 10 µF and C2 is 100 nF. The nominal battery-divider multiplier is 1.6667. On firmware supporting adjustable battery calibration, start with `battery factor 1.6667` and calibrate against a multimeter.
4. OLED1 and OLED2 are alternative mounting positions; use one display. Use insulating supports for the GPS board and prevent shorts from exposed solder joints.
5. Check for shorts, incorrect polarity and wiring before power-up. Verify the nRF52840 board's regulator current capability, buzzer GPIO loading and RF module compatibility. Check the board's power circuit before combining USB, external 5 V and battery supplies. Verify RF trace impedance and antenna clearances before fabrication and assembly.

> **Experimental hardware:** This PCB passed EasyEDA DRC with zero errors, but this PCB revision has not yet been physically fabricated or tested. Passing DRC does not guarantee electrical operation or RF performance. The 3D views are illustrative. The editable EasyEDA source project is not included.

---

**Serhat — TA1FM** | [ta1fm.com.tr](https://ta1fm.com.tr) | 73!
