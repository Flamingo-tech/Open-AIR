# Open AIR Valve: Frequently Asked Questions

Can't find your answer here? Also check the [troubleshooting section of the Programming Guide](../Programming_Guide.md#troubleshooting) for Wi-Fi, flashing and Home Assistant problems.

**Contents**
- [Before you buy](#before-you-buy)
- [Using the valve](#using-the-valve)
- [Problems](#problems)
- [Versions & upgrades](#versions--upgrades)
- [Building it yourself](#building-it-yourself)

---

## Before you buy

### Which ventilation boxes does the Open AIR Valve fit?
The Open AIR Valve is installed **inside** a DucoBox Silent (Standard, Perilex, Connect) or DucoBox Focus.

Want to install a valve **in an air duct** instead? Then you need the [External Open AIR Valve Pro](../Open%20AIR%20Valve%20Pro).

### Can I use it together with my original Duco valves or Duco board?
**Original Duco valves are not supported.** The Open AIR Valves are controlled from Home Assistant.

The valves **also work with the original Duco board**: they are controlled separately from Home Assistant. But we **don't recommend this setup**. The original board doesn't know what the valves are doing, so matching the airflow to the valve positions is very difficult. With an [Open AIR Mini](../Open%20AIR%20Mini) both are controlled from Home Assistant and work together.

### How many valves can I use, and which power supply do I need?
You need **one** [Open AIR Valve Power Supply](https://flamingo-shop.nl/products/open-air-valve-power-supply) per system:
- **1–4 valves:** the most common choice
- **1–8 valves:** for bigger systems with more than 4 valves

> **TODO (Flamingo):** Maximum cable length between power supply and valves?

### What do I do with the openings that don't get a valve?
Put a [foam insert](https://flamingo-shop.nl/products/foam-inserts) in every opening without a valve. This also makes your DucoBox Silent quieter. See [Open AIR Foam](../Open%20AIR%20Foam).

### Can I add a sensor?
Yes, every valve can have **one** sensor module, for example to measure the humidity or CO2 of that room. See [Open AIR Sensors](../Open%20AIR%20Sensors).

---

## Using the valve

### Can I control every room separately?
Yes. Every valve shows up in Home Assistant as its own valve, which you can set anywhere between 0 % (closed) and 100 % (open). Give every valve its own name when you program it, see the [Programming Guide](../Programming_Guide.md#fill-in-your-secrets).

### Why does the valve move when it starts up?
On every start the valve **homes**: it closes until the hall sensor detects the closed position, and uses that as its zero point. Then it goes back to the last position you set. This keeps the position accurate.

### What happens when my Wi-Fi or Home Assistant goes down?
After about **1 minute** without a connection to Home Assistant, the valve **opens fully** (Disconnected Mode), so your ventilation keeps working. When the connection comes back, the valve returns to the position you set in Home Assistant.

This works from firmware **V1.2.1**. In older firmware Disconnected Mode was not active. Update your valve with the [Programming Guide](../Programming_Guide.md#updating-over-wi-fi-ota).

---

## Problems

### The valve is in the wrong position
Restart the valve so it homes again (press RESET or restart it from Home Assistant). If the problem stays, check:
- **Hall sensor version (V1.4 and newer):** the `inverted:` setting of the homing switch in your YAML file must be `true`. For the older Omron switch it must be `false`. See [Hall Sensor Homing](Software/README.md#hall-sensor-homing).
- The magnet is pressed fully into the valve disk (see the [assembly guide](Hardware/Open_AIR_Valve_Assembly_Guide_V1.0.md)).

### The valve doesn't move at all
Check the LEDs: **SENSE, SENSE 2, ESP32 and MOTOR** must be on. If the **MOTOR** LED is off, the valve gets no 12 V: check the power supply and its cable. See [Troubleshooting: check the LEDs](../Programming_Guide.md#step-1-check-the-leds-on-your-device).

> **TODO (Flamingo):** Other common problems you see in support?

---

## Versions & upgrades

### Which version do I have?
| Version | How to recognise it | Homing |
|:--------|:--------------------|:-------|
| V1.0 | **Two-pin connector** at the bottom of the motor, next to the version number on the PCB | Omron mechanical switch |
| V2.0 and newer (PCB V1.4+) | Hall sensor PCB | Hall sensor (contactless) |
| V3.1 (current) | Housing split into two halves, smaller sensor housing | Hall sensor |

See [What's new in V3.1](Hardware/Open%20AIR%20Valve%203D%20prints/README.md).

### Can I upgrade my old valve?
- **From V2.x to V3.1:** buy the [3D printed parts](https://flamingo-shop.nl/products/open-air-valve-3d-printed-parts). You can do the upgrade yourself, or let the Flamingo Shop do it for you.
- **From V1.0 (Omron switch):** you also need a new main PCB, magnet and hall sensor PCB. Contact us for an offer: flamingo-tech@protonmail.com.

---

## Building it yourself

### What do I need to build a valve myself?
- The [Open AIR Valve DIY Kit](https://flamingo-shop.nl/products/open-air-valve-copy) (all hardware) or your own parts from the [B.O.M](Hardware/Open%20AIR%20Valve%20Assy%20B.O.M_B.pdf)
- The 3D printed parts: [print them yourself](https://www.printables.com/model/1507170-open-air-valve-3x) or [buy them](https://flamingo-shop.nl/products/open-air-valve-3d-printed-parts)
- A **1.5 mm** and **2.5 mm** Allen key and scissors
- The [assembly guide](Hardware/Open_AIR_Valve_Assembly_Guide_V1.0.md)

⚠ Use **hand tools only**: the bolts screw directly into the plastic and an electric screwdriver strips the threads.

### Which print settings should I use?
The parts are designed for **5 % infill**. The official parts are printed in **recycled PETG**.

> **TODO (Flamingo):** Layer height, number of walls, supports, nozzle size, and can PLA be used?

### What warranty do I get?
**3 years** on all Open AIR products, except sensors. The warranty on a sensor module depends on where it is used: using it in a **smoking environment voids the warranty**, because smoke breaks the sensors. See the [Sensors FAQ](../Open%20AIR%20Sensors/FAQ.md#what-warranty-do-i-get-on-the-sensors).
