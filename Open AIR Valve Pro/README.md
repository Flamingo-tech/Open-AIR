# External Open AIR Valve Pro

❓ **Questions?** See the [FAQ](FAQ.md) and the [Programming Guide](../Programming_Guide.md).

The External Open AIR Valve Pro is an open-source, Home Assistant compatible valve that is installed **directly in an air duct**, between your ventilation unit and the duct. It lets you control the airflow to specific rooms, for example to boost extraction in the bathroom while showering, which helps to optimise energy use and improve comfort in your home.

Unlike the regular [Open AIR Valve](../Open%20AIR%20Valve), which is installed inside a DucoBox Silent, the Valve Pro does not depend on a specific ventilation box and works with any system that uses round air ducts.

* Available for **125 mm, 160 mm and 180 mm** air ducts
* Fully controllable from Home Assistant: any position between 0 and 100 % open
* Automatic homing on boot and a scheduled maintenance re-home
* Optional on-board air quality sensor (CO2, temperature, humidity, VOC & NOx)
* Runs on ESPHome, so you are free to change the firmware

🛒 Buy it ready-made (and optionally pre-programmed) in the [Flamingo Shop](https://flamingo-shop.nl/products/external-open-air-valve).

## Folder contents

| Folder | Contents |
|:-------|:---------|
| [Hardware/Open AIR Valve Pro 3D prints](Hardware/Open%20AIR%20Valve%20Pro%203D%20prints) | STEP files of the external valve housing and the PSU housing |
| [Software](Software) | ESPHome configuration files |

## Firmware

Two ESPHome configurations are available. Pick the one that matches your valve:

| File | Use it when |
|:-----|:------------|
| [`Open_AIR_Valve_PRO_WiFi_1.yaml`](Software/Open_AIR_Valve_PRO_WiFi_1.yaml) | Your valve has **no** sensor |
| [`Open_AIR_Valve_PRO_WiFi_SCD4X_SGP4X_1.yaml`](Software/Open_AIR_Valve_PRO_WiFi_SCD4X_SGP4X_1.yaml) | Your valve has the **SCD4x (CO2, °C, RH) + SGP4x (VOC, NOx)** sensor |

The configurations are written for **ESPHome 2025.9.1**.

### Flashing

1. Install [ESPHome](https://esphome.io/) (for example as a Home Assistant add-on).
2. Copy the YAML file of your choice and `secrets.yaml` to your ESPHome configuration folder.
3. Fill in `secrets.yaml` with your own Wi-Fi credentials. Generate your own API encryption key with `esphome keygen` (or via the ESPHome dashboard) and choose your own OTA and fallback-AP passwords.
4. Using more than one valve? Change `devicename` and `upper_devicename` at the top of the YAML file (e.g. `open-air-valve-pro-2` / `Open AIR Valve Pro 2`) so you can tell your valves apart.
5. Connect the valve with the [Open AIR Programmer](../Open%20AIR%20Programmer) and flash it. See the [Programming Guide](../Programming_Guide.md) for help. After the first flash, updates can be done over the air (OTA).

If the valve cannot connect to your Wi-Fi it starts a fallback hotspot called **"Open AIR Valve Pro 1 Config AP"**, where you can enter your Wi-Fi details.

## Home Assistant

After adding the valve via the ESPHome integration you get the following entities:

| Entity | Description |
|:-------|:------------|
| Valve | Set the valve position between 0 % (closed) and 100 % (fully open) |
| Closed Switch | On when the valve is in the closed (home) position |
| Re-home | Button to manually re-home the valve |
| Homing In Progress / Homing Failed | Status of the homing procedure |
| Maintenance Re-home Enabled | Turn the scheduled maintenance re-home on or off |
| Maintenance Period Hours | How often the maintenance re-home runs (1 – 168 h, default 24 h) |
| Maintenance Status / Last Maintenance Re-home / Re-home Due In | Information about the maintenance re-home |
| CO2, Temperature, Humidity, VOC Index, NOx Index | Only with the SCD4x + SGP4x configuration |
| WiFi RSSI, WiFi Signal Percent, WiFi IP, Uptime, MCU Temperature, Firmware Version | Diagnostics |

### Homing

On every boot the valve makes a small visible move, then closes until it reaches the closed switch and uses that as its zero position. After homing it returns to the last position you set. If the switch is not reached within 15 seconds, homing is aborted, **Homing Failed** turns on and the valve does not move any further, so it never ends up with a wrong zero position.

### Maintenance re-home

Stepper motors can lose a few steps over time. To keep the position accurate, the valve automatically re-homes itself every *Maintenance Period Hours* (24 h by default) and then returns to its last position. You can turn this off with the **Maintenance Re-home Enabled** switch.

## Hardware pinout

| Function | GPIO |
|:---------|:-----|
| Stepper motor (ULN2003) | GPIO32, GPIO33, GPIO14, GPIO12 |
| Closed / homing switch | GPIO13 (inverted) |
| Status LED | GPIO16 |
| Sensor I2C (SDA / SCL) | GPIO5 / GPIO4 |

# ⚠ Important

Please note that this project is not supported by Duco and Orcon, and there is no affiliation or technical support from these companies. Modifying your ventilation system is done at your own risk.
