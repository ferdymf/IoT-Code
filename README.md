<div align="center">

# 🌦️ IoT Weather Station

**ESP8266 smart weather monitor with SSD1306 OLED dashboard and dark-mode web setup portal.**

[![Platform: ESP8266](https://img.shields.io/badge/Platform-ESP8266-blue.svg)](https://www.espressif.com/)
[![Framework: Arduino](https://img.shields.io/badge/IDE-Arduino-00979D.svg)](https://www.arduino.cc/)
[![Storage: LittleFS](https://img.shields.io/badge/Storage-LittleFS-orange.svg)](https://arduino-esp8266.readthedocs.io/en/latest/filesystem.html)
[![API: OpenWeatherMap](https://img.shields.io/badge/API-OpenWeatherMap-EA6E4B.svg)](https://openweathermap.org/api)

*Real-time weather, NTP clock, WiFi signal meter, and custom vector weather icons on a 128×64 OLED display — with zero hardcoded credentials.*

</div>

---

## Features

- **Zero Hardcoded Credentials**: WiFi SSID, password, target city, and OpenWeatherMap API key are configured cleanly through a captive web portal instead of editing source code.
- **Dark-Matte Captive Web UI**: Responsive mobile-friendly setup page hosted at `192.168.4.1` via `WiFiManager` AP (`Weather_AP`).
- **Persistent LittleFS Storage**: Saves city and API key to `/config.json` on LittleFS so configuration survives power cycles.
- **Rich 128×64 OLED Dashboard**:
  - Header alternating between **City Name** and **Day of Week** every 3 seconds
  - Live **NTP Digital Clock** (`pool.ntp.org` / `time.nist.gov`, default `GMT+7 / WIB`)
  - 4-bar **WiFi RSSI Signal Indicator**
  - Custom vector **Weather Icons** (Clear, Thunderstorm, Rain, Fog/Haze, Cloudy)
  - Large temperature readout (`°C`), **Humidity** (`H %`), **Wind Speed** (`W m/s`), **Pressure** (`P hPa`), and uppercase weather description footer
- **Automatic Refresh & Recovery**: Polls OpenWeatherMap over HTTPS every **10 minutes** and automatically re-enters AP setup mode if WiFi fails to connect.
- **Built-in Factory Reset**: Hold the onboard `FLASH` button (`GPIO 0`) to wipe WiFi & LittleFS settings and reboot into setup mode.

---

## Hardware Requirements

| Component | Specification |
|---|---|
| **Microcontroller** | NodeMCU v3 / Wemos D1 Mini (ESP8266) |
| **Display** | 0.96" OLED SSD1306 (`128×64`, I2C address `0x3C`) |
| **Wiring** | 4× Female-to-Female jumper wires |

### I2C Wiring Diagram

| OLED Pin | NodeMCU (ESP8266) | Function |
|---|---|---|
| `VCC` | `3V3` (3.3V) | Power |
| `GND` | `GND` | Ground |
| `SCL` | `D1` (GPIO 5) | I2C Clock |
| `SDA` | `D2` (GPIO 4) | I2C Data |

> Factory reset uses the board's built-in **FLASH** button (`GPIO 0`) — no external push button required.

---

## Software Setup (Arduino IDE)

1. Install the **ESP8266 Board Package** via Arduino Boards Manager.
2. Install the required libraries from **Library Manager**:
   - `Adafruit GFX Library`
   - `Adafruit SSD1306`
   - `ArduinoJson` (**v6.x**)
   - `WiFiManager` (by `tzapu`)
   - *(Built-in with ESP8266 core: `ESP8266WiFi`, `ESP8266HTTPClient`, `WiFiClientSecure`, `Wire`, `LittleFS`)*
3. In **Tools**, set **Flash Size** to include LittleFS (e.g. `4MB (FS:2MB OTA:~1019KB)`).
4. *(Optional)* Adjust timezone offset in [`WeatherStation.ino`](WeatherStation.ino) (`gmtOffset_sec = 7 * 3600` defaults to `UTC+7`).
5. Clone and upload [`WeatherStation.ino`](WeatherStation.ino):
   ```bash
   git clone https://github.com/ferdymf/IoT-Code.git
   ```

---

## First-Run Configuration

1. Power on the ESP8266 — the OLED displays `BOOTING` → `SETUP MODE` (`Weather_AP`).
2. Connect your phone or laptop to the **`Weather_AP`** WiFi network (open, no password).
3. Open **`http://192.168.4.1`** in a browser (usually opens automatically as a captive portal).
4. Enter:
   - Your WiFi **SSID** and **Password**
   - **City Name** (e.g. `Surabaya`, `Jakarta`, `London`)
   - **OpenWeatherMap API Key** (free tier at [openweathermap.org](https://openweathermap.org/api))
5. Click **Save** — the device saves `/config.json` to LittleFS, connects to WiFi, syncs NTP time, and displays live weather.

---

## Factory Reset

To change WiFi networks or reset saved settings:

1. Press and hold the onboard **FLASH** button (`GPIO 0`) while the device is running.
2. Wait ~2 seconds as the screen displays `SYSTEM ALERT — HOLD TO RESET`.
3. Continue holding until `SYSTEM RESET` finishes clearing `/config.json` and WiFi credentials, then the board reboots into `Weather_AP` setup mode.

---

## Repository Structure

```text
IoT-Code/
├── WeatherStation.ino   # Complete ESP8266 firmware (OLED UI, WiFiManager, LittleFS, OpenWeatherMap)
└── README.md            # Documentation
```
