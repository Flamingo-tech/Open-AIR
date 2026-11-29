# Open AIR Mini: Frequently Asked Questions

Can't find your answer here? Also check the [troubleshooting section of the Programming Guide](../Programming_Guide.md#troubleshooting) for Wi-Fi, flashing and Home Assistant problems.

**Contents**
- [Compatibility](#compatibility)
- [Original parts](#original-parts)
- [Using the Open AIR Mini](#using-the-open-air-mini)
- [Safety & warranty](#safety--warranty)

---

## Compatibility

### Will the Open AIR Mini work with my ventilation box?
The Open AIR Mini works with:
- DucoBox Silent Standard, Perilex and Connect
- DucoBox Focus (original Duco valves are **not** supported)
- DucoBox Reno, Perilex and non-Perilex (with the **Reno version** of the Mini)
- Orcon MVS-15xx

It also works with **other ventilation boxes**, as long as the motor has the right connections. See the next question.

### How do I check if my motor is compatible?
Your motor needs these connections (most EBM-Papst motors have them):

| Pin | Function | EBM-Papst wire colour |
|:----|:---------|:----------------------|
| 1 | Protective earth | |
| 2 | 230 VAC 50–60 Hz | |
| 3 | Neutral | |
| 4 | GND | Blue |
| 5 | Tach output | White |
| 6 | 10 V output | Red |
| 7 | 0–10 V / PWM input | Yellow |

See the [Open AIR Mini README](README.md#supported-ventilation-boxes) for the wiring diagram.

> **TODO (Flamingo):** Add a list of other boxes that users have confirmed to work.

### Which version do I need: Silent, Reno or Orcon?
| Your ventilation box | Version |
|:---------------------|:--------|
| DucoBox Silent / Focus | [Open AIR Mini – Ducobox Silent](https://flamingo-shop.nl/products/open-air-mini-ducobox-silent-variant) |
| DucoBox Reno | [Open AIR Mini – Ducobox Reno](https://flamingo-shop.nl/products/open-air-mini-ducobox-reno-variant) |
| Orcon MVS-15xx | [Open AIR Mini – Orcon MVS-15xx](https://flamingo-shop.nl/products/open-air-mini-orcon-mvs-15xx-variant) |

### Does the Open AIR Mini support Ethernet?
Only the **Reno version** has wired Ethernet (next to Wi-Fi). The Silent and Orcon versions use Wi-Fi.

---

## Original parts

### Do my original Duco / Orcon sensors, switches and remote controls keep working?
- **RF (wireless) devices are not supported**, neither from Duco nor from Orcon.
- **Original Duco valves are not supported.** Use the [Open AIR Valve](../Open%20AIR%20Valve) instead.
- **Original Orcon sensors are not supported.**
- Some **older Duco sensors** can be used with the right firmware configuration: the Senseair S8 CO2 sensor (original Duco CO2 sensor) and the SHT-31 / SHT-20 humidity sensors. See [sensor support](Software/README.md#sensors).

> **TODO (Flamingo):** Do wired Duco/Perilex switches still work? Which original Duco sensors exactly (part numbers)?

### Can I go back to the original board?
> **TODO (Flamingo):** Can users simply reinstall the original board? Should they keep it?

---

## Using the Open AIR Mini

### How many sensors can I connect?
- **DucoBox:** 2 sensors (SENSOR 1 and SENSOR 2 connectors)
- **Orcon:** 1 sensor

Which sensors are supported, and how to configure them: [sensor support](Software/README.md#sensors). Buy a sensor: [Open AIR Sensor](https://flamingo-shop.nl/products/open-air-sensor).

### How do I change the fan speed?
Add the Open AIR Mini to a Home Assistant dashboard, **long-press the fan icon** and set the speed. You can also use the fan in Home Assistant automations, for example to ventilate harder when the humidity rises.

> **TODO (Flamingo):** Is there a minimum speed below which the motor stops? Can users set one?

### What happens when my Wi-Fi or Home Assistant goes down?
The Open AIR Mini switches to **Disconnected Mode** and keeps ventilating on its own:

| | Fan speed |
|:--|:--|
| Without humidity sensor | 25 % |
| With humidity sensor, humidity below 55 % | 25 % |
| With humidity sensor, humidity 55–75 % | 60 % |
| With humidity sensor, humidity above 75 % | 100 % |

When the connection comes back, Home Assistant takes over again. All values can be changed in the YAML file, see [Disconnected Mode](Software/README.md#disconnected-mode).

### Does it need the cloud or an internet connection?
No. The Open AIR Mini runs on ESPHome and talks directly to Home Assistant in your own network. Your data stays at home.

### What do the LEDs mean?
All five power LEDs (AC/DC, SENSE, SENSE 2, ESP32, MOTOR) must be on. See [Troubleshooting: check the LEDs](../Programming_Guide.md#step-1-check-the-leds-on-your-device).

### Pre-programmed or program it myself?
**Pre-programmed** is the easiest: install it, connect it to your Wi-Fi and add it to Home Assistant ([installation manual](Installation%20Manual_DucoBox_Silent_Focus_Connect.md)). Program it yourself if you want to change the firmware: see the [Programming Guide](../Programming_Guide.md). Note: with a **hidden Wi-Fi network** you can't use the pre-programmed firmware.

---

## Safety & warranty

### Is it safe to install it myself?
The Open AIR Mini is connected to **230 V**. **Always remove the power plug** of your ventilation box before you open it, and check this twice. Not sure? Ask someone with experience or hire a professional. Follow the [installation manual](Installation%20Manual_DucoBox_Silent_Focus_Connect.md) step by step.

### What about the warranty of my ventilation box?
This project is not supported by or affiliated with Duco or Orcon. Modifying your ventilation box is at your own risk.

> **TODO (Flamingo):** Add info on the warranty of the Open AIR Mini itself.
