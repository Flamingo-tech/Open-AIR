# External Open AIR Valve Pro: Frequently Asked Questions

Can't find your answer here? Also check the [troubleshooting section of the Programming Guide](../Programming_Guide.md#troubleshooting) for Wi-Fi, flashing and Home Assistant problems.

---

### What is the difference with the regular Open AIR Valve?
| | Open AIR Valve | External Open AIR Valve Pro |
|:--|:--|:--|
| Installed | **Inside** a DucoBox Silent / Focus | **In the air duct** |
| Works with | DucoBox Silent / Focus | Any ventilation unit with round ducts |
| Duct sizes | n.a. | 125, 160 and 180 mm |

### Which duct size do I need, and how do I measure it?
The valve is available for **125 mm, 160 mm and 180 mm** ducts. Measure the **inside diameter** of your duct. The valve fits both **rigid** and **flexible** ducts.

### Does it work with any brand of ventilation unit?
Yes. The valve sits in the duct and doesn't connect to the ventilation unit, so the brand doesn't matter. You can use it in both **supply** and **extract** ducts, so also in a heat recovery (WTW) system.

### How do I power it, and how far can it be from the power supply?
The valve has its own power supply with a separate [PSU housing](Hardware/Open%20AIR%20Valve%20Pro%203D%20prints). It runs on **12 V**, connected in one of two ways:
- a **12 V USB-C adapter**. Make sure it supplies 12 V: a standard 5 V USB charger is not enough.
- a **+/− connection** on the terminal block

You **bring your own power supply**. Count on about **12 V / 300 mA (4 W) per valve**. So how many valves you can connect to one power supply depends on how much power it delivers. For example, a 12 V / 1.5 A power supply is enough for 4 valves, with some margin.

> **TODO (Flamingo):** Maximum cable length between the power supply and the valve?

### Can I combine it with regular Open AIR Valves?
No. These are separate products. The regular Open AIR Valves are always installed **inside** a ventilation box and use their own [Open AIR Valve Power Supply](https://flamingo-shop.nl/products/open-air-valve-power-supply). The Valve Pro sits in the duct and has its own 12 V power supply.

### What happens when my Wi-Fi or Home Assistant goes down?
After about **1 minute** without a connection to Home Assistant, the valve **opens fully** (Disconnected Mode), so your ventilation keeps working. When the connection comes back, the valve returns to the position you set in Home Assistant.

### Why does the valve move when it starts up?
On every start the valve makes a small visible move and then **homes**: it closes until it reaches the closed switch, and uses that as its zero point. Then it goes back to the last position you set. If the closed switch isn't reached within 15 seconds, **Homing Failed** turns on in Home Assistant and the valve stops moving, so it never uses a wrong zero point.

### What is the "maintenance re-home"?
Stepper motors can lose a few steps over time. The valve therefore homes itself automatically every **24 hours** (adjustable from 1 to 168 hours with *Maintenance Period Hours*) and then returns to its position. You can turn it off with the **Maintenance Re-home Enabled** switch in Home Assistant.

### "Homing Failed" is on. What now?
The valve didn't reach the closed switch within 15 seconds:
1. Press the **Re-home** button in Home Assistant to home the valve again.
2. Still failing? Remove the valve from its housing and check that no **cables or dirt** are stuck in the valve opening and that nothing blocks the valve disk. Then re-home again.

### Which firmware do I need?
- No sensor: `Open_AIR_Valve_PRO_WiFi_1.yaml`
- With the SCD4x + SGP4x sensor: `Open_AIR_Valve_PRO_WiFi_SCD4X_SGP4X_1.yaml`

See the [Valve Pro README](README.md#firmware) and the [Programming Guide](../Programming_Guide.md).

### What warranty do I get?
**3 years** on all Open AIR products, except sensors. The warranty on a sensor module depends on where it is used: using it in a **smoking environment voids the warranty**, because smoke breaks the sensors. See the [Sensors FAQ](../Open%20AIR%20Sensors/FAQ.md#what-warranty-do-i-get-on-the-sensors).
