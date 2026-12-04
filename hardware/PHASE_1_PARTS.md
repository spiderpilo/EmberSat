# EmberSat — Phase 1 Parts List

## Objective

Build a ground-based flight computer with sensor telemetry, power monitoring and USB serial communication to an Ubuntu ground station.

## Bill of materials

| Component | Quantity | Estimated unit price | Subtotal | Purpose |
|---|---:|---:|---:|---|
| Adafruit ESP32-S3 Feather (5323) | 1 | $17.50 | $17.50 | Flight computer |
| BME280 breakout | 1 | $19.95 | $19.95 | Temperature, humidity and pressure |
| INA219 breakout | 1 | $7.95 | $7.95 | Voltage and current monitoring |
| LSM6DS3 breakout | 1 | $6.91 | $6.91 | Accelerometer and gyroscope |
| 830-point breadboard | 1 | $6.00 | $6.00 | Prototyping |
| Jumper wire assortment | 1 | $5.00 | $5.00 | Wiring |
| USB-C data cable | 1 | $5.00 | $5.00 | Power and serial communication |
| STEMMA QT cables | 2 | $2.00 | $4.00 | Compatible I2C breakout connections |
| LED assortment | 1 | $2.00 | $2.00 | Status indicators |
| 220-ohm resistor assortment | 1 | $2.00 | $2.00 | LED current limiting |
| Push buttons | 2 | $0.50 | $1.00 | Manual inputs |
| Male header pins | 1 | $2.00 | $2.00 | Breadboard connections |
| **Total** | | | **$79.31** | |

Prices are preliminary estimates from the Phase 1 plan, not verified current quotes. Taxes and shipping are excluded.

## Procurement checklist

- [ ] ESP32-S3 Feather — https://www.adafruit.com/product/5323
- [ ] BME280 breakout
- [ ] INA219 breakout
- [ ] LSM6DS3 breakout
- [ ] Breadboard
- [ ] Jumper wires
- [ ] USB-C data cable
- [ ] Two STEMMA QT cables (if compatible with selected breakouts)
- [ ] LEDs
- [ ] 220-ohm resistors
- [ ] Two push buttons
- [ ] Male header pins (if not supplied)

## Compatibility and assembly notes

- Select breakouts compatible with 3.3 V I2C logic and verify their pinouts, addresses and pull-ups before connecting them.
- STEMMA QT cables are optional if using jumper wires; verify connector compatibility before ordering.
- Use a common ground. The INA219 must be wired in series with the monitored supply rail, not simply connected across it.
- Use USB power initially; no battery or solar charging hardware is required.
- Check whether the development board and breakouts include soldered headers.
- Reuse existing prototyping supplies where possible.

## Existing equipment and free software

Ubuntu computer, ESP-IDF, C/C++, FreeRTOS, Python, PySerial, SQLite, Git and Unity embedded test framework.

## Deferred purchases

AI payload computer, camera, thermal sensor, solar panels, battery, radio transceivers, reaction wheels, custom PCBs and spacecraft enclosure.

## Status

Planning only. Component compatibility and physical integration have not yet been validated.
