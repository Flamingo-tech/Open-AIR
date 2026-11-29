 # Easy installation Manual For Open AIR Mini in Duco Systems

 **Special thanks to D.Smith for helping and inspiring me for writing this :)!**

 This guide assumes you've chosen the **pre-programmed** option when you've bought the Open AIR Mini. This guide will guide you through the installation/Home Assistant process.

 ## Introduction

The Open Air Mini is an innovative electronic circuit intended to replace the existing circuitry in your ventilation box. It is a product of an open-source endeavor aimed at giving you the power to control your preferred mechanical ventilation unit through your home automation system.

Typically, ventilation boxes, like those from DUCO or ORCON, can have their circuit boards upgraded with the Open Air Mini. This modification enables you to control your ventilation using a home automation system or even through a web browser.

The typical use case is to implement demand-driven ventilation. This system measures air quality factors such as CO2 and moisture. Based on these measurements, it adjusts the ventilation in your home. Consequently, it promotes energy efficiency by pausing the ventilation system's motor when not needed, and preventing the unnecessary expulsion of warm air from your home.

The Open Air Mini not only contributes to energy-saving but also provides freedom from vendor lock-in. It operates independently of cloud services and ensures your statistics remain private. It's a perfect blend of convenience, efficiency, and privacy.

**Important Notice**
Please be aware that this project operates independently and does not have support or affiliation with Duco, Orcon, or any other vendor. Moreover, there is no technical assistance available from these companies. If you choose to modify your ventilation box using the Open Air Mini, it is a decision made solely at your discretion and assumed risk. Remember, undertaking modifications implies accepting full responsibility for any potential consequences.


 ## Installation in a Ducobox Silent

 The installation process is done in 7 easy steps!

 1. Locating Your DucoBox Silent
 2. Remove Power
 3. Remove Original Hardware
 4. Insert Open AIR Mini
 5. Connect your Open AIR Mini
 6. Powering up Your Open AIR Mini
 7. Adding the Open AIR Mini to Home Assistant

# 1 Locating Your DucoBox Silent

The location of your ventilation box can vary within your home. We encourage you to locate it. As a homeowner, this task should be straightforward and can be quite an enlightening step in familiarizing yourself further with your home's infrastructure. ;)
Please remove the white cover. You will be greeted with:
<p align="center">
  <img src="Pictures/1.jpg"/>
</p>


# 2 Remove Power

It is critical to disconnect your Ducobox Silent before proceeding. This step is extremely important. **Neglecting to do so could result in severe injury or even death. Make sure to cut off all power supply.**

Ensure, then doubly ensure, that you've disconnected the correct plug. It's better to check multiple times than risk an accident.

If you're unsure about any aspect of these steps or find them confusing, don't hesitate to seek help. You might ask someone who's more familiar with the process, or consider hiring a professional. Safety should always be your top priority.
<p align="center">
  <img src="Pictures/2.jpg"/>
</p>


Proceed to detach the cables from the original Ducobox hardware:
Press on the orange tabs (highlighted in red in the image provided) and gently pull the wires out from their respective connectors.
<p align="center">
  <img src="Pictures/3.jpg"/>
</p>

When done it should look like this:
<p align="center">
  <img src="Pictures/4.jpg"/>
</p>

# 3. Remove Original Hardware

Please use a screwdriver to carefully remove the four screws indicated in red in the image provided.
<p align="center">
  <img src="Pictures/5.jpg"/>
</p>


Be sure to safely store the original circuit board after removal. If you ever decide to sell or rent your house in the future, you'll have the option to reinstall the original Duco hardware. Its availability will provide flexibility for future circumstances.

# 4. Insert Open AIR Mini

For the installation of the Open AIR Mini, position it as follows:
<p align="center">
  <img src="Pictures/20240302_122919.jpg"/>
</p>

Proceed to secure the Open AIR Mini by reinstalling the screws into the locations indicated in red:
<p align="center">
  <img src="Pictures/7.jpg"/>
</p>


# 5. Connect your Open AIR Mini

To provide power to your Open Air Mini, you'll need to connect the power cable to the bottom connector, which is colored green. **This is a crucial step: Press the orange tab and insert the cable simultaneously to ensure a solid connection.**

This process involves pushing the cable in as far as it will go. Once the cable is fully inserted, release the orange tab. Finally, give the cable a gentle pull to confirm it's securely connected. It's essential that the connection is firm to ensure proper operation.

<p align="center">
  <img src="Pictures/8.jpg"/>
</p>


Please pay close attention to the sequence in which the cables need to be connected!

After this connect the motor power:

<p align="center">
  <img src="Pictures/10.jpg"/>
</p>


Please pay close attention to the sequence in which the cables need to be connected!

Now connect the motor data cable:

<p align="center">
  <img src="Pictures/11.jpg"/>
</p>


Please pay close attention to the sequence in which the cables need to be connected!

Once all the cables are connected, make it a point to give each of them a gentle pull. This is to doubly ensure that they are firmly and correctly connected, providing a secure foundation for optimal operation.

# 6. Powering up Your Open AIR Mini

Reconnect the power plug to your Ducobox. You should now see a multitude of green LEDs light up.
Ensure that all five LEDs at the top of the circuit board are illuminated. If any of them are not on, please reach out to me at flamingo-tech@protonmail.com for assistance.
If you have the **pre-programmed option**, the ESPHome LED (marked by the lower green LED) should be blinking.
<p align="center">
  <img src="Pictures/12.jpg"/>
</p>


Now you can finally close the ventilation box.

# 7. Adding the Open AIR Mini to Home Assistant

Adding the Open AIR Mini to Home Assistant is done in two steps: first you connect the Open AIR Mini to **your Wi-Fi network**, then you add it to **Home Assistant**.

> ⚠ The Open AIR Mini only works with **2.4 GHz** Wi-Fi. Using a **hidden** Wi-Fi network (hidden SSID)? Then you can't use the pre-programmed firmware, see the [Programming Guide](../Programming_Guide.md#troubleshooting).

## 7.1 Connect the Open AIR Mini to your Wi-Fi

1. Take your mobile phone or laptop and connect to the Wi-Fi network **"Open-AIR-Mini Fallback"**.
   Password: **`ChangeMe@123!`**
2. A page should open automatically. If it doesn't, open your browser and go to **http://192.168.4.1**
3. You will see a screen like this:
<p align="center">
  <img src="Pictures/13.png"/>
</p>

4. Select **your own Wi-Fi network**, fill in your Wi-Fi password and click **Save**.
5. The Open AIR Mini now restarts and connects to your Wi-Fi. This can take **4–5 minutes**. The "Open-AIR-Mini Fallback" network disappears when it's connected.

Does the "Open-AIR-Mini Fallback" network come back? Then the Open AIR Mini could not connect to your Wi-Fi. Check your Wi-Fi password and try again. You can also restart the Open AIR Mini with the **RESET** button.

## 7.2 Add the Open AIR Mini to Home Assistant

1. Open Home Assistant. Within a few minutes you should get a **"New devices discovered"** notification.
2. Click **Check it out**, then click **Configure** on the Open AIR Mini, and click **Submit** in the pop-up.
   - No notification? Go to **Settings → Devices & services**. The Open AIR Mini is often shown there under **Discovered**. Click **Configure**.
   - Still not there? Click **+ Add integration**, search for **ESPHome**, and fill in the **IP address of the Open AIR Mini** (you can find it in your router). Leave the port at `6053`.
3. If Home Assistant asks for an encryption key, use: `YCZELYrS1Di6tDmWNDSFRVaXJEYG9RxAldRHNPXXt3o=`

Congratulations, you're all set! You can now begin creating custom automations for your device. Enjoy exploring the possibilities this brings to your home environment.

**After adding the Open AIR Mini to a dashboard long press the fan logo and then you can change the RPM**

Have fun :)
