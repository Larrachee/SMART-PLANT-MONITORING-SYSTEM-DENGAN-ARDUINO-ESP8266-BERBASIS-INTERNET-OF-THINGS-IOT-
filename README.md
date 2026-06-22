# Smart Plant Monitoring System IoT 🌿

Sistem pemantauan tanaman berbasis IoT (Internet of Things) menggunakan **ESP8266 (NodeMCU)** yang dirancang untuk mengukur suhu udara, kelembapan udara, kelembapan tanah, serta mendeteksi pergerakan di sekitar area tanaman secara *real-time*. Data dari sensor dikirimkan ke *dashboard* **Blynk** dan ditampilkan secara lokal melalui layar **LCD I2C**.

---

## Features ✨

* **Real-time Monitoring**: Memantau suhu ($T$) dan kelembapan udara ($H$) via sensor DHT11.
* **Soil Moisture Tracking**: Memantau tingkat kelembapan tanah ($S$) dalam bentuk persentase ($0\% - 100\%$).
* **Motion Security**: Fitur deteksi gerakan di sekitar tanaman menggunakan sensor PIR yang dapat diaktifkan/dimatikan secara *remote* lewat aplikasi Blynk.
* **Blynk IoT Integration**: Kirim data sensor dan terima notifikasi (*log event*) langsung di *smartphone* Anda.
* **Local LCD Display**: Menampilkan metrik utama langsung di lokasi alat tanpa perlu membuka aplikasi.

---

## Hardware Requirements 🛠️

| Komponen | Deskripsi | Pin ESP8266 |
| :--- | :--- | :--- |
| **NodeMCU ESP8266** | Main Microcontroller / Wi-Fi Module | — |
| **Sensor DHT11** | Sensor Suhu dan Kelembapan Udara | `D4` |
| **Sensor Soil Moisture** | Sensor Kelembapan Tanah (Analog) | `A0` |
| **Sensor PIR** | Sensor Pendeteksi Gerakan | `D5` |
| **LCD 16x2 dengan I2C** | Display Lokal ($0x27$ atau $0x3F$) | `SDA (D2)`, `SCL (D1)` |

---

## Software & Library Requirements 💻

Proyek ini ditulis dengan bahasa **C++** pada **Arduino IDE**. Pastikan Anda telah menginstal *library* berikut melalui *Library Manager*:

* `LiquidCrystal_I2C` by Frank de Brabander
* `ESP8266WiFi` (Bawaan board ESP8266)
* `Blynk` by Volodymyr Shymanskyy
* `DHT sensor library` by Adafruit

---

## Blynk Virtual Pins Mapping 🗺️

Berikut adalah konfigurasi *Virtual Pins* yang digunakan untuk menghubungkan *hardware* ke *widget* di Aplikasi Blynk:

| Virtual Pin | Tipe Data | Fungsi |
| :--- | :--- | :--- |
| **V0** | Float | Mengirim data Suhu ($^{\circ}\text{C}$) |
| **V1** | Float | Mengirim data Kelembapan Udara ($\%$) |
| **V3** | Integer | Mengirim data Kelembapan Tanah ($\%$) |
| **V5** | Integer | Indikator LED Pergerakan (0 = OFF, 255 = ON) |
| **V6** | Integer | Switch/Tombol Aktivasi Sensor PIR (0 = OFF, 1 = ON) |

> ⚠️ **Catatan Notifikasi:** Pastikan Anda telah membuat **Event** bernama `pirmotion` di dashboard Blynk agar fitur notifikasi bahaya (*Warning! Motion Detected!*) dapat memicu *push notification* ke HP.

---

## Installation & Setup 🚀

1. **Kloning Repositori Ini**:
```bash
   git clone [https://github.com/username/smart-plant-io.git](https://github.com/username/smart-plant-io.git)
