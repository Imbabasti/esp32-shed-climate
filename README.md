🇩🇪 [Deutsche Version](README.de.md)

# ESP32 + SHT31: Bluetooth Proxy for Diesel Heaters with Bluetooth + Shed Temperature & Humidity Sensor

> **Many diesel heaters (e.g. VEVOR) only have Bluetooth. This ESP32 puts them on your WiFi / Home Assistant** – and measures shed temperature and humidity on the side.

[ESPHome](https://esphome.io) firmware for an ESP32 that sits in a shed, workshop or garage and does two jobs:

1. **Bluetooth proxy** – connects a Chinese diesel air heater (the "VEVOR / Hcalory / Afterburner-style" ones that are controlled with a Bluetooth app) to [Home Assistant](https://www.home-assistant.io) over a distance where the Home Assistant server itself has no Bluetooth reception.
2. **Climate station** – measures temperature and humidity with an SHT31 and turns the raw values into things that matter in a shed: dew point, condensation and mold risk, frost warning, daily min / max.

It was built for a shed with a weak WiFi signal (-75 to -80 dBm) and is tuned for that: sparse passive Bluetooth scanning, reduced CPU clock, filtered updates.

> **Safety first.** This project only *reads* and *displays*. It deliberately contains **no automation that starts a diesel heater**. Do not build one unless you fully understand the risks (fire, carbon monoxide, unattended operation). Use at your own risk, see [LICENSE](LICENSE).

## Features

- SHT31 temperature and humidity (I2C)
- **Dew point, absolute humidity, dew point spread** and a plain-language **Mold Risk** rating
- **Two-step temperature offset** (`Offset New` + `Apply Offset`) to compensate the self-heating of the ESP32, with the corrected **humidity recalculated** from the dew point so it stays physically consistent
- **Frost Risk** binary sensor with hysteresis, **daily min / max**
- **Sensor heater pulse**: the SHT31's built-in heater is kept *off* (permanent heating falsifies readings) and is only pulsed for 30 s when humidity is above 95 %, at most once per hour; readings are ignored during and 5 minutes after the pulse
- **Bluetooth proxy** (ESPHome `bluetooth_proxy`) plus an RSSI sensor for the heater
- **Status LED** with blink codes: fast blink = no WiFi, double blink every 3 s = Home Assistant / heater unreachable
- Diagnostics: WiFi signal, uptime, chip temperature, free heap, reset reason
- Change-based publishing (temperature ≥ 0.2 °C, humidity ≥ 1 %, at least every 15 min) to keep WiFi traffic low

## Hardware

| Part | Notes |
|---|---|
| ESP32 dev board (classic ESP32, e.g. ESP32-DevKitC / HW-394) | Needs Bluetooth; ESP32-S3 / C3 work too with other pin numbers |
| SHT31 breakout (GY-SHT31-D) | I2C address `0x44` (ADDR to GND) |
| Optional: LED + resistor | Onboard LED on GPIO2 is used by default |
| A heater with a Bluetooth controller | Supported by a Home Assistant integration (see below) |

Wiring: see [docs/wiring.md](docs/wiring.md).

## Quick start

1. Install ESPHome (Home Assistant add-on or `pip install esphome`).
2. Copy `esp32-shed-climate.yaml` and `secrets.example.yaml` into your ESPHome config folder, rename the latter to `secrets.yaml` and fill it in. Create an API key with `openssl rand -base64 32`.
3. Edit the `substitutions:` block at the top of the YAML:
   - `heater_mac` – Bluetooth MAC of your heater
   - `heater_entity` – an entity of the heater in Home Assistant (used for the "heater unreachable" LED code)
   - pins, SHT31 address and thresholds if needed
4. Flash the first time over USB, afterwards over the air.
5. In Home Assistant, add the ESPHome device. Then add your heater integration, for example the [Diesel Heater integration](https://github.com/Spettacolo83/homeassistant-diesel-heater) (formerly "Vevor Heater", installed via the Marketplace (formerly HACS) as a custom repository); it will use the proxy automatically.
6. Mount the sensor **away from the ESP32** (see below) and calibrate the offset ([docs/calibration.md](docs/calibration.md)).

## Heater integration

The Bluetooth proxy is generic. For the heater itself you need a Home Assistant integration that speaks the heater's protocol and supports ESPHome Bluetooth proxies. Install the one that matches your heater and point `heater_entity` to one of its entities. The author uses a VEVOR-style diesel heater ("ABBA / HeaterCC" protocol) with the [homeassistant-diesel-heater](https://github.com/Spettacolo83/homeassistant-diesel-heater) integration (Marketplace, formerly HACS), which supports Vevor, HeaterCC, Sunster and similar heaters and works through ESPHome Bluetooth proxies like this one. Not affiliated with it.

## Entities

| Entity | Description |
|---|---|
| Temperature | Corrected temperature (raw + offset) |
| Humidity | Corrected relative humidity |
| Dew Point / Absolute Humidity | Calculated from raw values |
| Dew Point Spread | Temperature minus dew point |
| Mold Risk | `Optimal`, `Elevated humidity`, `Critical (condensation / mold risk)` |
| Condensation Risk | ON when spread is below 2 °C |
| Frost Risk | ON below 2 °C, OFF above 3 °C |
| Temperature Daily Min / Max | Since midnight, include the offset |
| Offset New / Apply Offset / Offset Active | Two-step offset |
| Sensor Heater Pulse Active | ON while the sensor heater pulse and cool-down run |
| Heater Bluetooth Signal | RSSI of the heater (only while it advertises) |
| Status LED Mode | Automatic, test modes, always on, off |
| WiFi Signal, Uptime, Chip Temperature, Free Heap, Reset Reason, IP Address, WiFi SSID, ESPHome Version, Status, Restart | Diagnostics |

## How it works

- **Self-heating.** The SHT31 sits close to a warm ESP32 and reads too high. The firmware subtracts a calibrated offset. The *dew point* and *absolute humidity* are computed from the **uncorrected** pair (temperature and humidity measured at the same, slightly warmer spot), so the water content stays right. The *relative humidity* is then recalculated for the **corrected** air temperature (Magnus formula). Humidity is capped at 100 %.
- **Why the sensor heater is off.** Heating the SHT31 permanently raises the temperature by several degrees and lowers the humidity. It is only pulsed to drive off condensation on the sensor, and readings are blocked meanwhile.
- **Why passive scanning.** A continuously scanning ESP32 gets noticeably warmer and does not improve proxy quality much. 30 ms every 320 ms is enough for heaters that repeat their advertisements.

## Tips

- Mount the sensor **below and away** from the ESP32 (heat rises), ideally on a short cable outside the case.
- Compare against a real thermometer in the shed for at least half an hour before setting the offset, and re-check in a different season. A large offset is a hint that the sensor is mounted badly.
- With weak WiFi keep `power_save_mode: none`; with a good signal `light` produces less heat.

## Troubleshooting

| Problem | Hint |
|---|---|
| Temperature far too high | Offset not set yet / sensor too close to the ESP32 / SHT31 heater on |
| Humidity stuck at 100 % | Offset too large (air cannot be colder than the dew point), or really foggy |
| LED double blink | Home Assistant or heater entity unavailable |
| OTA upload slow / fails | Weak WiFi; retry, or flash via USB |

## Contributing

Issues and pull requests are welcome, especially support for other heater protocols and boards. Please do not add automations that switch the heater on without supervision.

## License

[MIT](LICENSE)
🇩🇪 [Deutsche Version](README.de.md)

# ESP32 + SHT31: Bluetooth Proxy for Diesel Heaters with Bluetooth + Shed Temperature & Humidity Sensor

> **Many diesel heaters (e.g. VEVOR) only have Bluetooth. This ESP32 puts them on your WiFi / Home Assistant** – and measures shed temperature and humidity on the side.

[ESPHome](https://esphome.io) firmware for an ESP32 that sits in a shed, workshop or garage and does two jobs:

1. **Bluetooth proxy** – connects a Chinese diesel air heater (the "VEVOR / Hcalory / Afterburner-style" ones that are controlled with a Bluetooth app) to [Home Assistant](https://www.home-assistant.io) over a distance where the Home Assistant server itself has no Bluetooth reception.
2. **Climate station** – measures temperature and humidity with an SHT31 and turns the raw values into things that matter in a shed: dew point, condensation and mold risk, frost warning, daily min / max.

It was built for a shed with a weak WiFi signal (-75 to -80 dBm) and is tuned for that: sparse passive Bluetooth scanning, reduced CPU clock, filtered updates.

> **Safety first.** This project only *reads* and *displays*. It deliberately contains **no automation that starts a diesel heater**. Do not build one unless you fully understand the risks (fire, carbon monoxide, unattended operation). Use at your own risk, see [LICENSE](LICENSE).

## Features

- SHT31 temperature and humidity (I2C)
- **Dew point, absolute humidity, dew point spread** and a plain-language **Mold Risk** rating
- **Two-step temperature offset** (`Offset New` + `Apply Offset`) to compensate the self-heating of the ESP32, with the corrected **humidity recalculated** from the dew point so it stays physically consistent
- **Frost Risk** binary sensor with hysteresis, **daily min / max**
- **Sensor heater pulse**: the SHT31's built-in heater is kept *off* (permanent heating falsifies readings) and is only pulsed for 30 s when humidity is above 95 %, at most once per hour; readings are ignored during and 5 minutes after the pulse
- **Bluetooth proxy** (ESPHome `bluetooth_proxy`) plus an RSSI sensor for the heater
- **Status LED** with blink codes: fast blink = no WiFi, double blink every 3 s = Home Assistant / heater unreachable
- Diagnostics: WiFi signal, uptime, chip temperature, free heap, reset reason
- Change-based publishing (temperature ≥ 0.2 °C, humidity ≥ 1 %, at least every 15 min) to keep WiFi traffic low

## Hardware

| Part | Notes |
|---|---|
| ESP32 dev board (classic ESP32, e.g. ESP32-DevKitC / HW-394) | Needs Bluetooth; ESP32-S3 / C3 work too with other pin numbers |
| SHT31 breakout (GY-SHT31-D) | I2C address `0x44` (ADDR to GND) |
| Optional: LED + resistor | Onboard LED on GPIO2 is used by default |
| A heater with a Bluetooth controller | Supported by a Home Assistant integration (see below) |

Wiring: see [docs/wiring.md](docs/wiring.md).

## Quick start

1. Install ESPHome (Home Assistant add-on or `pip install esphome`).
2. Copy `esp32-shed-climate.yaml` and `secrets.example.yaml` into your ESPHome config folder, rename the latter to `secrets.yaml` and fill it in. Create an API key with `openssl rand -base64 32`.
3. Edit the `substitutions:` block at the top of the YAML:
   - `heater_mac` – Bluetooth MAC of your heater
   - `heater_entity` – an entity of the heater in Home Assistant (used for the "heater unreachable" LED code)
   - pins, SHT31 address and thresholds if needed
4. Flash the first time over USB, afterwards over the air.
5. In Home Assistant, add the ESPHome device. Then add your heater integration, for example the [Diesel Heater integration](https://github.com/Spettacolo83/homeassistant-diesel-heater) (formerly "Vevor Heater", installed via HACS as a custom repository); it will use the proxy automatically.
6. Mount the sensor **away from the ESP32** (see below) and calibrate the offset ([docs/calibration.md](docs/calibration.md)).

## Heater integration

The Bluetooth proxy is generic. For the heater itself you need a Home Assistant integration that speaks the heater's protocol and supports ESPHome Bluetooth proxies. Install the one that matches your heater and point `heater_entity` to one of its entities. The author uses a VEVOR-style diesel heater ("ABBA / HeaterCC" protocol) with the [homeassistant-diesel-heater](https://github.com/Spettacolo83/homeassistant-diesel-heater) integration (HACS), which supports Vevor, HeaterCC, Sunster and similar heaters and works through ESPHome Bluetooth proxies like this one. Not affiliated with it.

## Entities

| Entity | Description |
|---|---|
| Temperature | Corrected temperature (raw + offset) |
| Humidity | Corrected relative humidity |
| Dew Point / Absolute Humidity | Calculated from raw values |
| Dew Point Spread | Temperature minus dew point |
| Mold Risk | `Optimal`, `Elevated humidity`, `Critical (condensation / mold risk)` |
| Condensation Risk | ON when spread is below 2 °C |
| Frost Risk | ON below 2 °C, OFF above 3 °C |
| Temperature Daily Min / Max | Since midnight, include the offset |
| Offset New / Apply Offset / Offset Active | Two-step offset |
| Sensor Heater Pulse Active | ON while the sensor heater pulse and cool-down run |
| Heater Bluetooth Signal | RSSI of the heater (only while it advertises) |
| Status LED Mode | Automatic, test modes, always on, off |
| WiFi Signal, Uptime, Chip Temperature, Free Heap, Reset Reason, IP Address, WiFi SSID, ESPHome Version, Status, Restart | Diagnostics |

## How it works

- **Self-heating.** The SHT31 sits close to a warm ESP32 and reads too high. The firmware subtracts a calibrated offset. The *dew point* and *absolute humidity* are computed from the **uncorrected** pair (temperature and humidity measured at the same, slightly warmer spot), so the water content stays right. The *relative humidity* is then recalculated for the **corrected** air temperature (Magnus formula). Humidity is capped at 100 %.
- **Why the sensor heater is off.** Heating the SHT31 permanently raises the temperature by several degrees and lowers the humidity. It is only pulsed to drive off condensation on the sensor, and readings are blocked meanwhile.
- **Why passive scanning.** A continuously scanning ESP32 gets noticeably warmer and does not improve proxy quality much. 30 ms every 320 ms is enough for heaters that repeat their advertisements.

## Tips

- Mount the sensor **below and away** from the ESP32 (heat rises), ideally on a short cable outside the case.
- Compare against a real thermometer in the shed for at least half an hour before setting the offset, and re-check in a different season. A large offset is a hint that the sensor is mounted badly.
- With weak WiFi keep `power_save_mode: none`; with a good signal `light` produces less heat.

## Troubleshooting

| Problem | Hint |
|---|---|
| Temperature far too high | Offset not set yet / sensor too close to the ESP32 / SHT31 heater on |
| Humidity stuck at 100 % | Offset too large (air cannot be colder than the dew point), or really foggy |
| LED double blink | Home Assistant or heater entity unavailable |
| OTA upload slow / fails | Weak WiFi; retry, or flash via USB |

## Contributing

Issues and pull requests are welcome, especially support for other heater protocols and boards. Please do not add automations that switch the heater on without supervision.

## License

[MIT](LICENSE)
