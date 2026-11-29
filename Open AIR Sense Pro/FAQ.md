# Open AIR Sense Pro: Frequently Asked Questions

Can't find your answer here? Also check the [troubleshooting section of the Programming Guide](../Programming_Guide.md#troubleshooting) for Wi-Fi, flashing and Home Assistant problems.

---

### What does the Sense Pro measure?
Depending on the version you choose:
- **Humidity, temperature, CO2, VOC and NOx** (Sensirion sensor module)
- **Particulate matter** PM1.0, PM2.5, PM4 and PM10 (optional Sensirion **SPS30**)

### Do I need the SPS30 particle sensor?
The SPS30 measures **fine dust** (particulate matter), for example from cooking, candles, a wood stove or outdoor air pollution. Without the SPS30 you still get humidity, temperature, CO2, VOC and NOx.

The SPS30 is worth it when:
- you or someone in your home has **allergies or asthma**
- you have a **gas or wood stove**, or often burn **candles**
- you want to monitor your **kitchen**: cooking releases a lot of fine dust
- you live **near a busy road** and want to know how that affects the air inside
- you use a **3D printer**, which releases fine particles into the air

### What do the CO2, VOC and NOx values mean?
**CO2** (in ppm) shows how well a room is ventilated. Outdoor air is about 420 ppm.

| CO2 | Meaning |
|:----|:--------|
| 400 – 1000 ppm | 🟢 Good |
| 1000 – 1600 ppm | 🟡 Ventilate more |
| Above 1600 ppm | 🔴 Poor, ventilate now |

These bands are the ones Sensirion uses in its SCD4x CO2 reference design. Sensirion also points to studies showing that sleep quality already gets worse between 750 and 1000 ppm in a bedroom.

**VOC index** (1 – 500) works like your nose: it compares the air **now** with the average of the **last 24 hours**.

| VOC index | Meaning |
|:----------|:--------|
| **100** | Normal: the average of the last 24 hours |
| Above 100 | More VOCs than usual, e.g. from cooking, cleaning, breathing, paint |
| Below 100 | Fewer VOCs than usual, e.g. fresh air from an open window |

Sensirion gives **150** as an example threshold to switch on an air purifier.

**NOx index** (1 – 500) measures oxidizing gases, such as those from a gas stove.

| NOx index | Meaning |
|:----------|:--------|
| **1** | Normal: (nearly) no NOx present, which is the case most of the time |
| Above 1 | More NOx than usual, e.g. from cooking on a gas stove |

Sensirion gives **20** as an example threshold to switch on an air purifier.

Because the VOC and NOx index learn from the last 24 hours, the values are most meaningful after the sensor has been running for **at least a day**. The VOC and NOx index are relative values, not concentrations: they tell you whether the air is better or worse than usual.

Sources: Sensirion, [What is Sensirion's VOC Index?](https://www.sudo.is/docs/esphome/components/sgp4x/Info_Note_VOC_Index.pdf), [What is Sensirion's NOx Index?](https://www.sudo.is/docs/esphome/components/sgp4x/Info_Note_NOx_Index.pdf), [SCD4x CO2 Gadget User Guide](https://sensirion.com/media/documents/033FD1CE/617BD95D/Sensirion_CO2_Sensors_SCD4x_CO2_Gadget_User_Guide_1.pdf) and [Improving Indoor Air Quality](https://sensirion.com/media/media/file/20966D8A/691DC17F/IAQ_Brochure.pdf).

### Where should I place it?
- **Away from windows and doors**: fresh air coming in gives values that don't represent the room.
- **Out of direct sunlight and away from heat sources** such as radiators: heat makes the temperature and humidity readings wrong.
- **Not right next to people**: your breath raises the CO2 value close to the sensor.

### Wi-Fi or Ethernet?
The Sense Pro has both **Wi-Fi** and **wired Ethernet**. Ethernet gives the most stable connection. When ordering a pre-programmed Sense Pro you choose Wi-Fi or Ethernet.

Yes, you can switch later: flash the other firmware (Wi-Fi or Ethernet). See the [Programming Guide](../Programming_Guide.md).

### How is it powered?
Via **USB-C** (5 V). A standard USB-C charger of **5 V / 1 A** is enough, also with the SPS30.

### Which display can I connect?
The Sense Pro has a 16-pin FFC display connector, but **no display is officially supported yet**.

### What can I connect to the Qwiic port?
Any **Qwiic / STEMMA QT** (I2C, 3.3 V) sensor or module that ESPHome supports, for example an extra temperature or light sensor.

### Where can I find the firmware?
The ESPHome configuration will be published in the [Software](Software) folder. A pre-programmed Sense Pro works out of the box: add it to Home Assistant via the ESPHome integration.
