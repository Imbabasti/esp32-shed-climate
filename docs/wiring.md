# Wiring

![Wiring diagram: ESP32 to SHT31](wiring.svg)

Default pins (change them in the `substitutions:` block):

| SHT31 breakout | ESP32 |
|---|---|
| VIN / VCC | 3V3 |
| GND | GND |
| SDA | GPIO21 |
| SCL | GPIO22 |
| ADDR | GND (address `0x44`) or 3V3 (address `0x45`, then set `sht_address: "0x45"`) |

Status LED: the onboard blue LED of many dev boards is on **GPIO2**. Otherwise connect an LED with a series resistor (about 330 Ω) between `led_pin` and GND.

```
ESP32            SHT31
3V3  ----------- VIN
GND  ----------- GND
GPIO21 --------- SDA
GPIO22 --------- SCL
```

## Mounting

- Keep the sensor a few centimetres **away from the ESP32** and, if possible, **below** it. Warm air rises.
- Keep the cable short (I2C), a few tens of centimetres are fine.
- Protect the sensor from direct sun and splash water, but let air flow around it (vent slots).
