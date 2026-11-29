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
The valve is available for **125 mm, 160 mm and 180 mm** ducts.

> **TODO (Flamingo):** Measure the inside or outside diameter of the duct? Does it fit flexible ducts, rigid ducts, or both?

### Does it work with any brand of ventilation unit?
Yes. The valve sits in the duct and doesn't connect to the ventilation unit, so the brand doesn't matter.

> **TODO (Flamingo):** Can it be used in supply ducts (WTW / heat recovery) as well as extract ducts?

### How do I power it, and how far can it be from the power supply?
The valve has its own power supply with a separate [PSU housing](Hardware/Open%20AIR%20Valve%20Pro%203D%20prints).

> **TODO (Flamingo):** Which power supply, how many valves per power supply, and the maximum cable length?

### Can I combine it with regular Open AIR Valves?
> **TODO (Flamingo):** Can both types be used in the same system / on the same power supply?

### What happens when my Wi-Fi or Home Assistant goes down?
After about **1 minute** without a connection to Home Assistant, the valve **opens fully** (Disconnected Mode), so your ventilation keeps working. When the connection comes back, the valve returns to the position you set in Home Assistant.

### Why does the valve move when it starts up?
On every start the valve makes a small visible move and then **homes**: it closes until it reaches the closed switch, and uses that as its zero point. Then it goes back to the last position you set. If the closed switch isn't reached within 15 seconds, **Homing Failed** turns on in Home Assistant and the valve stops moving, so it never uses a wrong zero point.

### What is the "maintenance re-home"?
Stepper motors can lose a few steps over time. The valve therefore homes itself automatically every **24 hours** (adjustable from 1 to 168 hours with *Maintenance Period Hours*) and then returns to its position. You can turn it off with the **Maintenance Re-home Enabled** switch in Home Assistant.

### "Homing Failed" is on. What now?
The valve didn't reach the closed switch within 15 seconds. Check that nothing blocks the valve disk, then press the **Re-home** button in Home Assistant.

> **TODO (Flamingo):** Other things to check (switch cable, motor cable)?

### Which firmware do I need?
- No sensor: `Open_AIR_Valve_PRO_WiFi_1.yaml`
- With the SCD4x + SGP4x sensor: `Open_AIR_Valve_PRO_WiFi_SCD4X_SGP4X_1.yaml`

See the [Valve Pro README](README.md#firmware) and the [Programming Guide](../Programming_Guide.md).
