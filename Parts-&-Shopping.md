# 🛒 Parts & Shopping

Complete parts list for the initial garage-bench setup. Ordered May 3, 2026 — arriving May 8.

-----

## The Full Cart — $476.12

### ESP32 Weather Station Core

|Item                                          |Link                                          |Cost|
|----------------------------------------------|----------------------------------------------|----|
|ELEGOO ESP32 DevKit V1 (3-pack, USB-C)        |[Amazon](https://www.amazon.com/dp/B0D8T53CQ5)|~$20|
|ATNSINC BME280 Temp/Humidity/Pressure (2-pack)|[Amazon](https://www.amazon.com/dp/B0CC8LC548)|~$13|
|DIYables SSD1306 OLED 0.96” 128x64 (2-pack)   |[Amazon](https://www.amazon.com/dp/B0D91MYBR3)|~$8 |
|ELEGOO 120pc Jumper Wire Kit (M-M, M-F, F-F)  |[Amazon](https://www.amazon.com/dp/B01EV70C78)|~$7 |
|ELEGOO Electronics Fun Kit + 830pt Breadboard |[Amazon](https://www.amazon.com/dp/B09YRJQRFF)|~$14|
|Anker USB-C to USB-C Cable (2-pack, 6ft)      |[Amazon](https://www.amazon.com/dp/B09KFG5NTS)|~$12|

### Hobbyist Kit

|Item                                                     |Link                                          |Cost|
|---------------------------------------------------------|----------------------------------------------|----|
|ELEGOO UNO R3 Most Complete Starter Kit (200+ components)|[Amazon](https://www.amazon.com/dp/B08J3V5WPX)|~$48|
|KAIWEETS TRMS 6000 Multimeter (auto-ranging)             |[Amazon](https://www.amazon.com/dp/B07SHLS639)|~$32|
|Pinecil V2 Smart Soldering Iron (USB-C)                  |[Amazon](https://www.amazon.com/dp/B096X6SB6H)|~$40|
|MAIYUM 63-37 Rosin Core Solder Wire (0.8mm 50g)          |[Amazon](https://www.amazon.com/dp/B075WB2VQH)|~$9 |
|Kaisi S-130 Silicone Soldering Mat (13.8x9.8”)           |[Amazon](https://www.amazon.com/dp/B07DGRDTQQ)|~$8 |

### Raspberry Pi

|Item                                                                            |Link                                          |Cost |
|--------------------------------------------------------------------------------|----------------------------------------------|-----|
|CanaKit Raspberry Pi 5 Starter PRO — 4GB RAM, 128GB                             |[Amazon](https://www.amazon.com/dp/B0CK2FCG1K)|~$210|
|Freenove Ultimate Starter Kit for Raspberry Pi (962-page tutorial, 128 projects)|[Amazon](https://www.amazon.com/dp/B06W54L7B5)|~$50 |

-----

## Total: ~$476

-----

## What Each Thing Is For

**ESP32** — the brain of the weather station. WiFi built in, reads the BME280 sensor, drives the OLED display, posts data to OpenWeatherMap and eventually to the Pi.

**BME280** — one tiny chip gives temperature, humidity, and barometric pressure. The real sensor doing the real work.

**SSD1306 OLED** — tiny 0.96” display showing live readings. Both sensors connect via I2C — just 4 wires shared between them.

**Jumper wires + breadboard** — no soldering needed for the first build. Everything plugs in.

**ELEGOO UNO R3 kit** — 200+ components, 33 projects, covers Arduino fundamentals. Different platform from the ESP32 — UNO for learning circuits, ESP32 for WiFi projects.

**KAIWEETS multimeter** — essential debugging tool. When something doesn’t work, this tells you why.

**Pinecil V2** — best beginner soldering iron available. USB-C powered, heats in 6 seconds. Once you’re comfortable breadboarding, this makes things permanent.

**Raspberry Pi 5** — full Linux computer. Receives data from the ESP32, runs dashboards, Python scripts, Home Assistant. The hub for everything.

**Freenove Pi kit** — 962-page tutorial, 128 Pi-specific projects. Different from the Arduino kit — covers Python, GPIO, cameras, motors on the Pi.

-----

## Still Needed (Post-Hawaii)

- [ ] OpenWeatherMap API key — [openweathermap.org](https://openweathermap.org) (free, takes 10 min to activate)
- [ ] Arduino IDE installed on main machine — [arduino.cc](https://www.arduino.cc/en/software)
- [ ] ESP32 board support added to Arduino IDE
- [ ] Desoldering pump or wick — for PowerBook/NES chip extraction if needed (~$8)

-----

## Future Parts Wishlist

- UV index sensor (VEML6075) — ~$5
- Rain gauge kit — ~$15
- Anemometer (wind speed) — ~$15
- PRAM battery replacements for PowerBook 140/160
- NES 72-pin cartridge connector replacement — ~$10
- SCSI-to-SD adapter for PowerBook hard drive replacement

-----

*Last updated: May 3, 2026*