# TA1FM nRF52 LoRa APRS Tracker — V1.3.2 STABLE

**25 Aralık 2026 · Kararlı sürüm**

V1.3.2 BETA6 saha testlerinin başarılı olması üzerine kararlı olarak yayımlanmıştır. Firmware'de işlevsel kod değişikliği yapılmamış, sürüm kimliği STABLE olarak güncellenmiştir.

## İndir

| Dosya | Kullanım |
|---|---|
| [TA1FM_nrf52_Tracker_v1.3.2_STABLE.uf2](./TA1FM_nrf52_Tracker_v1.3.2_STABLE.uf2?raw=true) | USB üzerinden uyumlu UF2 bootloader ile güncelleme |
| [TA1FM_nrf52_Tracker_v1.3.2_STABLE.zip](./TA1FM_nrf52_Tracker_v1.3.2_STABLE.zip?raw=true) | Nordic BLE DFU uygulamasıyla güncelleme |

**[V1.3.2 STABLE USB / BLE ayar panelini aç](https://ta1fm.github.io/TA1FM-nrf52-Aprs-Tracker-Configurator/)** · [SHA256 doğrulama](./SHA256SUMS.txt)

## Yenilikler (v1.3.1'e göre)

- SX1262/SX1268 ve SH1106/SSD1306 otomatik algılama.
- BME280/BMP280 otomatik sensör algılama; sensör yoksa pil telemetrisi devam eder.
- Bluetooth eşleştirme güvenliği: sabit, rastgele veya kapalı PIN; varsayılan 123456.
- Eşleştirme PIN'i OLED ve yerel USB seri konsolunda görüntülenir. Eşleşme kayıtlıysa yeniden istenmez.
- FRAME1 sıra numarası ve CRC16 denetimi ile BLE veri bütünlüğü. Tekrarlanan bildirimler ayıklanır, eksik/bozuk veri halinde bağlantı durdurulur.
- Otomatik LoRa TX hata kurtarma; `radio?` teşhis komutu.
- APRS park sembolü overlay desteği (ör. `P>`).
- USB/BLE ayar okuma, kalıcı kaydetme, JSON yedekleme ve geri yükleme; USB komutlarında kalıcı işlem onayı.
- Tracker/DIGI, SmartBeaconing, APRS mesajları, telemetri ve DFU desteği korunur.

## Kurulum

1. Önce mevcut ayarlarınızı yedekleyin. Uygun nRF52840 MiniMesh / Pro Micro DIY kart varyantı, LoRa çipi, pin düzeni, bootloader ve SoftDevice uyumluluğunu doğrulayın.
2. USB UF2 veya Nordic BLE DFU paketinden birini kullanın. ZIP'i UF2 sürücüsüne kopyalamayın; GitHub'ın otomatik oluşturduğu kaynak arşivi de DFU paketi değildir. Hazır firmware yüklerken core patch veya Arduino derlemesi gerekmez.
3. Yeni kontrol panelini açın; gerekirse Ctrl+F5 ile yenileyin. Android Chrome veya Windows Chrome/Edge kullanın. PIN'i işletim sisteminin eşleştirme penceresine girin; ayar paneli PIN istemez.
4. Güvenlik için varsayılan PIN'i değiştirin veya rastgele PIN seçin. PIN değişikliği eşleşmeleri siler; Windows'ta eski Bluetooth eşleşmesini kaldırıp yeniden bağlanmak gerekebilir.
5. PIN unutulursa USB seri konsolunda örneğin `confirm ble security fixed 123456` ile yeniden ayarlanabilir.
6. BETA6/STABLE yeni eşleştirme kayıt düzenini kullanır. Eski firmware'e dönüşten önce yedek alın; eski sürümle kayıt kaybı riski vardır. Bluetooth güvenlik ayarları ve eşleşme anahtarları JSON yedeğine dahil edilmez.

**Donanım notu:** Bu firmware standart SX1262/SX1268 modüllü uyumlu kartlar içindir. E22-400M30S 1 W kart profili farklıdır ve bu sürüme dahil değildir.

**73 de TA1FM 📡**
