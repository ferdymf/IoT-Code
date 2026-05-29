<div align="center">

# 🌦️ IoT Weather Station
### Smart Weather Monitor — ESP8266 + OLED

[![Platform](https://img.shields.io/badge/Platform-ESP8266-blue?style=flat-square&logo=espressif&logoColor=white)](https://www.espressif.com/)
[![Arduino](https://img.shields.io/badge/IDE-Arduino-00979D?style=flat-square&logo=arduino&logoColor=white)](https://www.arduino.cc/)
[![LittleFS](https://img.shields.io/badge/Storage-LittleFS-orange?style=flat-square)](https://arduino-esp8266.readthedocs.io/en/latest/filesystem.html)
[![Status](https://img.shields.io/badge/Status-Stable-brightgreen?style=flat-square)](https://github.com/)
[![License](https://img.shields.io/badge/License-Open%20Source-green?style=flat-square)](LICENSE)

Stasiun cuaca pintar berbasis ESP8266 yang menampilkan data cuaca real-time,
suhu, dan waktu akurat pada layar OLED — dengan konfigurasi berbasis web yang modern dan aman.

</div>

---

## ✨ Fitur Unggulan

| Fitur | Deskripsi |
|-------|-----------|
| 🔒 **Secure by Default** | Nol *hardcode* kredensial — SSID, Password, dan API Key dikonfigurasi lewat portal web, bukan di dalam kode |
| 🎨 **Dark Mode Web UI** | Portal konfigurasi (`192.168.4.1`) berdesain *Dark Matte*, responsif, dan nyaman diakses via HP |
| 💾 **Data Persistence** | Pengaturan disimpan permanen di **LittleFS** — tidak hilang saat alat dimatikan |
| 🖥️ **OLED Dashboard** | Menampilkan nama kota, hari, jam digital (NTP), suhu, kelembaban, angin, tekanan udara, indikator sinyal WiFi, dan ikon cuaca grafis |
| 🔄 **Auto-Recovery** | Otomatis kembali ke mode Access Point (AP) jika koneksi WiFi terputus atau konfigurasi salah |

---

## 🛠️ Kebutuhan Hardware

| Komponen | Spesifikasi |
|----------|-------------|
| **Microcontroller** | NodeMCU v3 / Wemos D1 Mini (ESP8266) |
| **Display** | OLED SSD1306 0.96 inch (128×64 px) |
| **Kabel** | 4x Kabel Jumper Female-to-Female |

### 🔌 Wiring Diagram (I2C)

| Pin OLED | NodeMCU (ESP8266) | Fungsi |
|----------|-------------------|--------|
| **VCC** | 3.3V (3V3) | Power Supply |
| **GND** | GND | Ground |
| **SCL** | D1 (GPIO 5) | Clock Line |
| **SDA** | D2 (GPIO 4) | Data Line |

> 💡 **Catatan:** Factory Reset menggunakan tombol **FLASH** bawaan board (GPIO 0) — tidak perlu tombol tambahan.

---

## 📥 Instalasi Software

Pastikan **Arduino IDE** sudah terinstall, lalu install library berikut via *Library Manager*:

| Library | Sumber |
|---------|--------|
| `ESP8266WiFi` & `ESP8266HTTPClient` | Bawaan ESP8266 Board |
| `Adafruit GFX Library` | Library Manager |
| `Adafruit SSD1306` | Library Manager |
| `ArduinoJson` | Library Manager (gunakan **v6.x**) |
| `WiFiManager` | Library Manager (by tzapu) |
| `LittleFS` | Board setting: *Flash Size: 4MB (FS:2MB)* |

---

## 🚀 Cara Penggunaan (First Run)

Karena tidak ada kredensial yang di-*hardcode*, ikuti langkah berikut saat pertama kali menyalakan alat:

**1. Nyalakan Alat**
Layar OLED menampilkan `BOOTING` → `SETUP MODE`

**2. Sambungkan ke WiFi AP**
Cari dan sambungkan ke WiFi bernama **`Weather_AP`** dari HP/Laptop (tanpa password)

**3. Buka Portal Konfigurasi**
Buka browser → akses **`192.168.4.1`**
Tampilan Web UI Dark Mode akan muncul

**4. Isi Konfigurasi**
- Pilih SSID WiFi rumah & masukkan password
- **City** — nama kota, contoh: `Surabaya` atau `Jakarta`
- **API Key** — dari [OpenWeatherMap](https://openweathermap.org/) (gratis)

**5. Simpan**
Klik **Save** → alat restart otomatis → data cuaca tampil di OLED ✅

---

## ⚠️ Factory Reset

Gunakan fitur ini jika ingin mengganti WiFi atau memperbaiki kesalahan konfigurasi:

```
1. Tahan tombol FLASH (dekat port USB di NodeMCU) saat alat menyala

2. Layar menampilkan → "SYSTEM ALERT: HOLD TO RESET"

3. Terus tahan 3–5 detik hingga loading bar "SYSTEM RESET" muncul

4. Alat menghapus konfigurasi dan restart ke Mode AP
```

---

## 📂 Struktur Folder

```
IoT-Code/
├── WeatherStation/
│   ├── WeatherStation.ino      # Source code utama
│   └── data/                   # File LittleFS (config.json, dsb)
└── README.md                   # Dokumentasi ini
```

---

## 🔗 Referensi

- [OpenWeatherMap API](https://openweathermap.org/api) — Sumber data cuaca (gratis hingga 1.000 req/hari)
- [WiFiManager by tzapu](https://github.com/tzapu/WiFiManager) — Library portal konfigurasi WiFi
- [Adafruit SSD1306](https://github.com/adafruit/Adafruit_SSD1306) — Driver layar OLED

---

<div align="center">

Menemukan bug atau punya saran? Buat [issue](../../issues) atau [pull request](../../pulls)!

⭐ Jika bermanfaat, beri bintang di GitHub!

</div>
