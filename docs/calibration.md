# Calibrating the temperature offset

The ESP32 warms its surroundings, so an SHT31 near it reads too high. The firmware has a **two-step offset** that protects against accidental changes:

1. Put a reliable thermometer right next to the sensor compartment and wait at least **30 minutes** (no direct sun, door closed).
2. Note the difference: `offset = thermometer − value shown by "Temperature"` added to the **currently active** offset (see `Offset Active`).
3. Set `Offset New` to that value (it does not change anything yet).
4. Press `Apply Offset`. The value is stored and survives reboots.
5. Check again after a few hours and in a different season.

Everything that depends on the temperature uses the corrected value: relative humidity, dew point spread, frost risk, daily min / max, mold risk.

## Notes

- The offset is constant. Self-heating depends on the weather and on the ESP32 load, so the residual error is not zero.
- A **large offset (more than ~4 °C)** usually means the sensor sits too close to the ESP32 or in a closed case. Improve the mounting first.
- If humidity stays at 100 % after a large offset, the offset is probably too big: the air cannot be colder than its dew point.
- The sensor heater is intentionally off (`heater_enabled: false`). Do not turn it on permanently, it adds several degrees.
