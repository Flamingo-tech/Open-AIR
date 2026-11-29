# Open AIR

Open AIR is an open-source solution for home ventilation and management through Home Assistant integration. The objective of this project is to develop a versatile ecosystem of Home Assistant-compatible devices that can be easily installed in a wide variety of off-the-shelf ventilation systems, allowing seamless integration into your smart home setup.

The OpenAIR ecosystem is designed to offer the following capabilities:

* Humidity measurement within air ducts
* CO2 level detection in air ducts
* Temperature monitoring inside air ducts
* Wi-Fi connectivity by default, wired Ethernet available on selected products (Open AIR Mini Reno, Open AIR Sense Pro)
* Full compatibility and control with Home Assistant out of the box
* Adherence to open-source principles

The long-term vision for this project is to create a fully open-source ventilation system that can be 3D printed, preferably using recycled plastics as the primary material.

# 🛒 Open AIR Products

All design files in this repository are open source, so you are free to build everything yourself. If you would rather buy ready-made (and optionally pre-programmed) hardware, we advise you to buy it at the official **[Flamingo Shop](https://flamingo-shop.nl/collections/open-air)**. Every purchase directly supports the further development of Open AIR!

| Product | What is it? | Documentation | Buy |
|:--------|:------------|:--------------|:----|
| **Open AIR Mini – Ducobox Silent** | Home Assistant controller for the DucoBox Silent & Focus | [Open AIR Mini](Open%20AIR%20Mini) | [Shop](https://flamingo-shop.nl/products/open-air-mini-ducobox-silent-variant) |
| **Open AIR Mini – Ducobox Reno** | Home Assistant controller for the DucoBox Reno | [Open AIR Mini](Open%20AIR%20Mini) | [Shop](https://flamingo-shop.nl/products/open-air-mini-ducobox-reno-variant) |
| **Open AIR Mini – Orcon MVS-15xx** | Home Assistant controller for the Orcon MVS-15xx | [Open AIR Mini](Open%20AIR%20Mini) | [Shop](https://flamingo-shop.nl/products/open-air-mini-orcon-mvs-15xx-variant) |
| **Open AIR Valve** | Motorised valve for the DucoBox Silent, control airflow per room | [Open AIR Valve](Open%20AIR%20Valve) | [Shop](https://flamingo-shop.nl/products/open-air-valve) |
| **Open AIR Valve DIY Kit** | All hardware to build your own valve (bring your own 3D prints) | [Assembly Guide](Open%20AIR%20Valve/Hardware/Open_AIR_Valve_Assembly_Guide_V1.0.md) | [Shop](https://flamingo-shop.nl/products/open-air-valve-copy) |
| **Open AIR Valve 3D Printed Parts** | Recycled PETG parts (V3.1), also to upgrade older valves | [3D prints](Open%20AIR%20Valve/Hardware/Open%20AIR%20Valve%203D%20prints) | [Shop](https://flamingo-shop.nl/products/open-air-valve-3d-printed-parts) |
| **Open AIR Valve Power Supply** | One power supply per system, for 1–4 or 1–8 valves | [Open AIR Valve](Open%20AIR%20Valve) | [Shop](https://flamingo-shop.nl/products/open-air-valve-power-supply) |
| **External Open AIR Valve Pro** | In-duct valve for 125 / 160 / 180 mm air ducts | [Open AIR Valve Pro](Open%20AIR%20Valve%20Pro) | [Shop](https://flamingo-shop.nl/products/external-open-air-valve) |
| **Open AIR Sensor** | Add-on sensor (RH, °C, CO2, NOx, VOC) for the Mini and Valve | [Open AIR Sensors](Open%20AIR%20Sensors) | [Shop](https://flamingo-shop.nl/products/open-air-sensor) |
| **Open AIR Humidity Sensor** | Backwards-compatible replacement for Duco sensor 0000-4218 | [Open AIR Sensors](Open%20AIR%20Sensors) | [Shop](https://flamingo-shop.nl/products/open-air-humidity-sensor-0000-4218-replacement) |
| **Open AIR Sense Pro** | Stand-alone air quality monitor (RH, °C, CO2, NOx, VOC, optional SPS30 particles) | [Open AIR Sense Pro](Open%20AIR%20Sense%20Pro) | [Shop](https://flamingo-shop.nl/products/fc-cv) |
| **Open AIR Sense Pro DIY Kit** | Build-it-yourself version of the Sense Pro | [Open AIR Sense Pro](Open%20AIR%20Sense%20Pro) | [Shop](https://flamingo-shop.nl/products/open-air-sense-pro-diy-kit) |
| **Foam Inserts** | Recycled foam inserts that make your DucoBox Silent even quieter | [Open AIR Foam](Open%20AIR%20Foam) | [Shop](https://flamingo-shop.nl/products/foam-inserts) |

👉 **[View all Open AIR products in the Flamingo Shop](https://flamingo-shop.nl/collections/open-air)**

# ❓ Help & FAQ

* **[Programming Guide](Programming_Guide.md):** flashing firmware on Windows, macOS and Linux, plus troubleshooting
* **FAQ per product:** [Open AIR Mini](Open%20AIR%20Mini/FAQ.md) · [Open AIR Valve](Open%20AIR%20Valve/FAQ.md) · [External Open AIR Valve Pro](Open%20AIR%20Valve%20Pro/FAQ.md) · [Open AIR Sensors](Open%20AIR%20Sensors/FAQ.md) · [Open AIR Sense Pro](Open%20AIR%20Sense%20Pro/FAQ.md)
* **Installation manuals:** [Open AIR Mini in a DucoBox](Open%20AIR%20Mini/Installation%20Manual_DucoBox_Silent_Focus_Connect.md) · [Open AIR Mini in an Orcon MVS-15xx](Open%20AIR%20Mini/Installation%20Manual_Orcon_MVS-15xx.md) · [Open AIR Valve assembly guide](Open%20AIR%20Valve/Hardware/Open_AIR_Valve_Assembly_Guide_V1.0.md)

#### Open AIR Mini:
<p align="center">
  <img src="Open%20AIR%20Mini/Hardware/Open%20AIR%20Mini%20V1.5/Open_AIR_Mini_V1.5_IMG.png"/>
</p>

The Open AIR Mini is a versatile, open-source ventilation controller designed to be compatible with a range of popular ventilation units, including but not limited to:

* DucoBox Silent Standard
* DucoBox Silent Perilex
* DucoBox Silent Connect
* DucoBox Reno (Perilex and non-Perilex, separate Reno version of the Mini)
* DucoBox Focus (⚠ Note: Original Duco Valves are not supported! ⚠)
* Orcon MVS-15xx
    
Example integration in HA:
<p align="center">
  <img src="Open%20AIR%20Mini/Pictures/Open_AIR_Mini_HA_Integration.jpg"/>
</p>

For more information about the Open AIR Mini see: [Open AIR Mini](Open%20AIR%20Mini) 

#### Open AIR Valve:
<p align="center">
  <img src="Open%20AIR%20Valve/Hardware/Pictures/Installed_Valves_Example.png"/>
</p>

The Open AIR Valve is an open-source valve designed to work with several Duco ventilation boxes, including the DucoBox Silent Standard, DucoBox Silent Perilex, DucoBox Silent Connect, and DucoBox Focus (Note: Original Duco Valves are not supported). It can be fully controlled from Home Assistant, allowing you to set any value between 0-100% open or closed. Additionally, the valve can be connected to one sensor. 

Example integration in HA:
<p align="center">
  <img src="Open%20AIR%20Valve/Hardware/Pictures/Open_AIR_Valve_HA_Example.png"/>
</p>


Want to install a valve directly in an air duct instead of inside the ventilation box? Then check out the **External Open AIR Valve Pro**: an in-duct version of the valve for 125 mm, 160 mm and 180 mm air ducts, which can be installed between any ventilation unit and the air duct. More information can be found in [Open AIR Valve Pro](Open%20AIR%20Valve%20Pro) and it is available in the [Flamingo Shop](https://flamingo-shop.nl/products/external-open-air-valve).

For more information about the Open AIR Valve see: [Open AIR Valve](Open%20AIR%20Valve) 

#### Open AIR Sensors

Open AIR Sensors connect to the Open AIR Mini or the Open AIR Valve and measure the air in your ducts, so your ventilation can react to it automatically. The Open AIR Sensor is available with different combinations of humidity, temperature, CO2, VOC and NOx. There is also a fully backwards-compatible replacement for the original Duco humidity sensor (0000-4218).

For more information about the sensors see: [Open AIR Sensors](Open%20AIR%20Sensors)

#### Open AIR Sense Pro
<p align="center">
  <img src="Open%20AIR%20Sense%20Pro/Pictures/Open_AIR_Sense_Pro_V1.3_IMG.png"/>
</p>

The Open AIR Sense Pro is a stand-alone, open-source air quality monitor with Wi-Fi and wired Ethernet. It measures humidity, temperature, CO2, VOC and NOx, and optionally particulate matter (SPS30), and works with Home Assistant out of the box.

For more information about the Open AIR Sense Pro see: [Open AIR Sense Pro](Open%20AIR%20Sense%20Pro)

# Progress:


|   Part:                     |Done: |Version:    |Duco Part Number:|Backwards compatible:|Active:|Store Link:|
|:----------------------------|:-----|:-----------|:----------------|:--------------------|:------|:----------|
|Open AIR Mini                |✔️    |V1.5        | -               |✔️                     |✔️    |[Shop](https://flamingo-shop.nl/collections/open-air)
|Moisture Sensor              |✔️    |V2.0.0      | 0000-4218       | ✔️                    |✔️    |[Shop](https://flamingo-shop.nl/products/open-air-humidity-sensor-0000-4218-replacement)
|CO2 Sensor                   |✔️    |V2.1.0      | 0000-4216       | ✔️                    |❌    |Not sold
|Sense Board (RH,Co2,VOC, NOx)|✔️    |V1.0.0      | -               | ❌                    |✔️    |[Shop](https://flamingo-shop.nl/products/open-air-sensor)
|Open AIR Mini Reno           |✔️    |V1.1        | -               |✔️                     |✔️    |[Shop](https://flamingo-shop.nl/products/open-air-mini-ducobox-reno-variant)
|Open AIR Sense Pro           |✔️    |V1.3        | -               | ❌                    |✔️    |[Shop](https://flamingo-shop.nl/products/fc-cv)
|Programmer                   |✔️    |V1.1.0      | -               | ✔️                    |✔️    |
|Open AIR Valve               |✔️    |V1.4        |-                |❌                     |✔️    |[Shop](https://flamingo-shop.nl/products/open-air-valve)
|External Open AIR Valve Pro  |✔️    |V1.0        |-                |❌                     |✔️    |[Shop](https://flamingo-shop.nl/products/external-open-air-valve)


# Backwards Compatibility

If there is a checkmark in the 'Backwards Compatible' column of the table above, it indicates that you can use the specified device in conjunction with the original Duco Silent ventilation box. For example, you can replace the original Duco moisture/humidity sensor with one of our offerings.

# License

Open AIR is open source:

* Unless stated otherwise, everything in this repository (hardware design files and software) is licensed under the [GNU General Public License v3.0](LICENSE).
* The Open AIR Valve firmware in [Open AIR Valve/Software](Open%20AIR%20Valve/Software) is licensed under the [GNU Affero General Public License v3.0](Open%20AIR%20Valve/Software/LICENSE).

# Special thanks:
[@thomasvnl](https://github.com/thomasvnl) For writing the Valve firmware and valuable feedback.\
[@Septillion](https://github.com/septillion-git) Thanks for providing valuable feedback.\
[@KristofRobberechts ](https://github.com/KristofRobberechts) For providing a beautiful valve design!\
[@slurpgeit](https://github.com/Slurpgeit) Helping write new firmware for the SHT-21 sensor + button software for the Open AIR Mini.

D.Smith For the first version of the installation manual
