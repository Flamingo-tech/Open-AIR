# Open AIR Sensors: Frequently Asked Questions

Can't find your answer here? Also check the [troubleshooting section of the Programming Guide](../Programming_Guide.md#troubleshooting).

---

### Which sensor should I buy?
| You want to… | Choose |
|:-------------|:-------|
| Ventilate harder after a shower (bathroom) | **Open AIR Sensor, RH + °C** |
| Ventilate based on how many people are in a room (bedroom, living room) | **Open AIR Sensor, RH + °C + CO2** |
| Also detect cooking smells, cleaning products and gas stove emissions | **Open AIR Sensor, RH + °C + CO2 + NOx + VOC** |
| Replace a broken original Duco humidity sensor (0000-4218) | **Open AIR Humidity Sensor** |
| A stand-alone air quality monitor in a room | **[Open AIR Sense Pro](../Open%20AIR%20Sense%20Pro)** |

### Does the humidity sensor work with my original DucoBox, without an Open AIR Mini?
Yes. The [Open AIR Humidity Sensor](https://flamingo-shop.nl/products/open-air-humidity-sensor-0000-4218-replacement) is a **drop-in replacement** for the original Duco sensor **0000-4218** and works with all DucoBox Silent models (and other DucoBoxes that support this sensor). Unlike the original, it has a protective conformal coating.

It also works with the **[Open AIR Mini](../Open%20AIR%20Mini)**. See [sensor support](../Open%20AIR%20Mini/Software/README.md#sensors) for the firmware configuration.

### Does the Open AIR Sensor work with my original DucoBox?
No. The Open AIR Sensor is made for the **[Open AIR Mini](../Open%20AIR%20Mini)** and the **[Open AIR Valve](../Open%20AIR%20Valve)**.

### Where do I connect the sensor?
- **Open AIR Mini:** connector **SENSOR 1** or **SENSOR 2** (DucoBox), only 1 sensor on Orcon. ⚠ From Mini V1.4.0 the sensor pins are swapped. Use the example from the [Mini software README](../Open%20AIR%20Mini/Software/README.md).
- **Open AIR Valve:** one sensor per valve, see step 11 of the [assembly guide](../Open%20AIR%20Valve/Hardware/Open_AIR_Valve_Assembly_Guide_V1.0.md).

### Can I use two sensors?
On the Open AIR Mini (DucoBox) you can connect **two** sensors. Give every sensor its own `i2c_id` (`i2c_sensor_1` / `i2c_sensor_2`) and unique names in your YAML file. See [sensor support](../Open%20AIR%20Mini/Software/README.md#different-communication-busses).

### Can I remove the white membrane from the CO2 sensor?
**No!** The white membrane on the SCD40 (the silver part with the white top) is needed for correct measurements. Also don't press on it.

### Where can I find the sensor housings?
3D files for DucoBox and Orcon housings: [Open AIR Sensor Housing](Open%20AIR%20Sensor%20Housing).

### What warranty do I get on the sensors?
All Open AIR products have **3 years** of warranty, **except sensors**: their lifetime depends on where they are used. Using a sensor in a **smoking environment voids the warranty**, because smoke breaks the sensors.
