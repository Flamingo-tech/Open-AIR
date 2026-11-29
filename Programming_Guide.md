# Programming Guide for Open AIR Devices

This guide explains how to put (new) firmware on your Open AIR device. It works on **Windows, macOS and Linux**.

> 💡 **Bought a pre-programmed device?** Then you don't need this guide to get started: just follow the installation manual of your product. Come back here when you want to change or update the firmware.

**Contents**

1. [Before you start](#1-before-you-start)
2. [Get the YAML files](#2-get-the-yaml-files)
3. [Choose how you want to program](#3-choose-how-you-want-to-program)
4. [Method A: ESPHome in Home Assistant (easiest)](#method-a-esphome-in-home-assistant-easiest)
5. [Method B: Browser flashing (no installation needed)](#method-b-browser-flashing-no-installation-needed)
6. [Method C: Command line (Windows, macOS, Linux)](#method-c-command-line-windows-macos-linux)
7. [Connecting the programmer & entering programming mode](#connecting-the-programmer--entering-programming-mode)
8. [Updating over Wi-Fi (OTA)](#updating-over-wi-fi-ota)
9. [Troubleshooting](#troubleshooting)

---

## 1. Before you start

What you need:

* Your Open AIR device
* An [Open AIR Programmer](Open%20AIR%20Programmer) (or any **3.3 V** USB-UART adapter) and a USB-C cable that supports **data**. Some cheap cables can only charge!
* A computer with **Google Chrome or Microsoft Edge** (needed for flashing from the browser)
* The YAML configuration file(s) of your device (see step 2)

> ⚠ **Only the first programming needs a cable.** After that, your device can be updated over Wi-Fi (OTA), see [Updating over Wi-Fi](#updating-over-wi-fi-ota).

> ⚠ **The device must be powered while programming.** The Open AIR Mini is powered from **230 V** and has mains voltage on the board. **Never touch the board while it is connected to the mains.** If you are not comfortable with this, choose the pre-programmed option in the shop and use OTA updates afterwards.

### Install the USB driver (Open AIR Programmer)

The Open AIR Programmer uses a CP2102 USB chip.

| System | What to do |
|:-------|:-----------|
| **Windows** | Install the driver: [CP210x Windows driver](Open%20AIR%20Programmer/Software/CP210x_Universal_Windows_Driver.zip) (unzip, right-click `silabser.inf` → *Install*), or download it from [Silicon Labs](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers). |
| **macOS** | Usually works out of the box. If no port shows up, install the [macOS driver](Open%20AIR%20Programmer/Software/Mac_OSX_VCP_Driver.zip). |
| **Linux** | The driver is built into Linux. You only need permission to use the port: run `sudo usermod -a -G dialout $USER`, then log out and back in. (On Arch-based systems the group is called `uucp`.) |

Your programmer shows up as:

* Windows: `COM3`, `COM4`, … (check *Device Manager → Ports (COM & LPT)*)
* macOS: `/dev/cu.usbserial-XXXX` or `/dev/cu.SLAB_USBtoUART`
* Linux: `/dev/ttyUSB0`

---

## 2. Get the YAML files

The firmware of every Open AIR device is an [ESPHome](https://esphome.io/) configuration (a `.yaml` file). You can find them in the `Software` folder of each product:

| Device | Files you need | Folder |
|:-------|:---------------|:-------|
| **Open AIR Mini** | `open-air-mini.yaml`, `disconnected-mode-without-humidity.yaml`, `disconnected-mode-with-humidity.yaml`, `example.secrets.yaml` | [Open AIR Mini/Software](Open%20AIR%20Mini/Software) |
| **Open AIR Valve** | `Open_AIR_Valve_1_DIS_V1.2.1.yaml`, `disconnected-mode.yaml`, `secrets.yaml` | [Open AIR Valve/Software](Open%20AIR%20Valve/Software) |
| **External Open AIR Valve Pro** | `Open_AIR_Valve_PRO_WiFi_1.yaml` **or** `Open_AIR_Valve_PRO_WiFi_SCD4X_SGP4X_1.yaml` (with sensor), `disconnected-mode.yaml`, `secrets.yaml` | [Open AIR Valve Pro/Software](Open%20AIR%20Valve%20Pro/Software) |

**How to download them:**

* **One file:** click the file on GitHub, then click the **download icon** ("Download raw file") at the top right of the file.
* **Everything at once (easiest):** on the [main page of this repository](https://github.com/Flamingo-tech/Open_Air) click the green **`<> Code`** button → **Download ZIP**, and unzip it.
* **With git:** `git clone https://github.com/Flamingo-tech/Open_Air.git`

> ⚠ Keep all files of one device **in the same folder**. The main YAML file loads the other files (like `disconnected-mode.yaml`) from that folder.

### Fill in your secrets

The `secrets.yaml` file contains your personal settings. For the Mini: rename `example.secrets.yaml` to `secrets.yaml` first. Then open it with a text editor and fill in:

| Setting | What to fill in |
|:--------|:----------------|
| `wifi_ssid` | The name of your Wi-Fi network |
| `wifi_password` | Your Wi-Fi password |
| `wifi_ap_password` | Password of the fallback hotspot the device creates when it can't reach your Wi-Fi |
| `ota_password` | A password that protects Wi-Fi updates. Choose your own |
| `api_encryption_key` | Encryption key for Home Assistant. Make your own with `esphome keygen`, or copy a fresh one from [esphome.io/components/api](https://esphome.io/components/api) |

Not every device uses every setting. Leave the ones your file doesn't use.

> 💡 **Using more than one valve?** Change `devicename` and `upper_devicename` at the top of the YAML file (e.g. `open-air-valve-2` / `Open AIR Valve 2`) for every valve, so each one has a unique name.

---

## 3. Choose how you want to program

| Method | Best for | Installation needed |
|:-------|:---------|:--------------------|
| **A. ESPHome in Home Assistant** | Most users: you already have Home Assistant | ESPHome add-on (a few clicks) |
| **B. Browser flashing** | Flashing a ready-made firmware file (`.bin`) | Nothing, just Chrome or Edge |
| **C. Command line** | Advanced users, or if you don't use Home Assistant | Python + ESPHome |

---

## Method A: ESPHome in Home Assistant (easiest)

1. In Home Assistant go to **Settings → Add-ons → Add-on store**, search for **ESPHome Device Builder**, install it and click **Start**. Turn on **Show in sidebar**.
2. Copy your YAML files (from step 2) to the `esphome` folder in your Home Assistant configuration folder (`/config/esphome/`). The easiest way is the **File editor** or **Samba share** add-on.
3. Open **ESPHome Builder** in the sidebar. Click **SECRETS** (top right) and add your settings from step 2 there.
4. Your device now shows up as a card. Click **⋮ → Install**.
5. **First time (with cable):** connect the programmer to the computer you are using to open Home Assistant, choose **Plug into this computer** and follow the steps. When asked to select a port, first put the device in [programming mode](#connecting-the-programmer--entering-programming-mode).
   - Is *Plug into this computer* not available (Home Assistant not opened via `https`)? Then choose **Manual download → Factory format** and flash that file with [Method B](#method-b-browser-flashing-no-installation-needed).
6. **Later updates:** choose **Wirelessly**. No cable needed.

---

## Method B: Browser flashing (no installation needed)

You can flash a firmware file (`.bin`) directly from your browser. This works on Windows, macOS and Linux, but **only in Google Chrome or Microsoft Edge**.

1. Get a firmware file:
   - From the ESPHome add-on: **⋮ → Install → Manual download → Factory format**, or
   - From the command line: `esphome compile YOUR_FILE.yaml`. The location of the `.bin` file is shown at the end.
2. Connect the programmer to your device and your computer ([see below](#connecting-the-programmer--entering-programming-mode)).
3. Go to **[web.esphome.io](https://web.esphome.io/)** and click **Connect**.
4. Put the device in **programming mode** (hold PROG, press and release RESET once, release PROG).
5. Select the port of your programmer (e.g. *CP2102 USB to UART Bridge Controller*) and click **Connect**.
6. Click **Install**, choose your `.bin` file and click **Install** again.
7. When it's done, press **RESET** once to start the new firmware.

---

## Method C: Command line (Windows, macOS, Linux)

### Install ESPHome

ESPHome needs **Python 3.11 or newer**.

<details>
<summary><b>Windows</b></summary>

1. Download Python from [python.org/downloads](https://www.python.org/downloads/) and run the installer.
2. ⚠ Tick **"Add python.exe to PATH"** at the bottom of the first screen!
3. Open **Command Prompt** (search for `cmd` in the start menu) and type:
   ```
   pip install esphome
   ```
4. Check that it works: `esphome version`
</details>

<details>
<summary><b>macOS</b></summary>

With [Homebrew](https://brew.sh/):
```
brew install esphome
```
Or install Python from [python.org/downloads](https://www.python.org/downloads/) and run `pip3 install esphome` in the **Terminal**.

Check that it works: `esphome version`
</details>

<details>
<summary><b>Linux</b></summary>

The cleanest way is with `pipx`:
```
sudo apt install pipx        # Debian / Ubuntu / Raspberry Pi OS
pipx ensurepath
pipx install esphome
```
Close and reopen the terminal, then check that it works: `esphome version`

Don't forget the `dialout` group from [Before you start](#install-the-usb-driver-open-air-programmer).
</details>

### Flash your device

1. Open Command Prompt / Terminal **in the folder with your YAML files** (`cd path/to/folder`).
2. Connect the programmer ([see below](#connecting-the-programmer--entering-programming-mode)).
3. Run:
   ```
   esphome run YOUR_FILE.yaml
   ```
   The first time, compiling can take **5–15 minutes**. That's normal.
4. When ESPHome asks how to upload, choose the number of your USB port (e.g. `COM3`, `/dev/ttyUSB0` or `/dev/cu.usbserial-XXXX`):

   ![Upload Option](https://www.flamingo-tech.nl/wp-content/uploads/2021/11/image-23.png)

5. When you see **`Connecting...`**, put the device in **programming mode** (hold PROG, press and release RESET once, release PROG).
6. Wait until you see `Successfully uploaded program`. The device restarts and you see its logs. Press `Ctrl + C` to stop watching the logs.

You can also select the port directly: `esphome run YOUR_FILE.yaml --device /dev/ttyUSB0`

---

## Connecting the programmer & entering programming mode

### Connect

* **Open AIR Programmer:** plug the programmer into the program connector of your device and connect it to your computer with a USB-C data cable. All Open AIR devices use the same program connector.
* **Other USB-UART adapter (3.3 V only!):** connect adapter **TX → RX** of the device, adapter **RX → TX** of the device, and **GND → GND**. See the pinout in the [Open AIR Valve PCB Overview](Open%20AIR%20Valve/Hardware/Open%20AIR%20Valve%20PCB%20Overview_A.pdf) or the schematic of your device.

Make sure the device itself is **powered** (see the warning in [Before you start](#1-before-you-start)).

### Programming mode (PROG + RESET)

The ESP32 only accepts new firmware when it is started in programming mode. Do this **in exactly this order**:

1. **Press and hold** the **PROG** button.
2. While holding PROG, **press RESET once** and release it.
3. **Release PROG.**

The device is now waiting for new firmware. Do this right before you click *Connect* in the browser, or when the command line shows `Connecting...`.

After uploading, press **RESET** once (without PROG) to start the new firmware.

---

## Updating over Wi-Fi (OTA)

Once your device is running ESPHome and connected to your Wi-Fi, you never need the cable again:

* **ESPHome add-on:** **⋮ → Install → Wirelessly**
* **Command line:** `esphome run YOUR_FILE.yaml --device IP_OF_YOUR_DEVICE`
* **Browser:** open `http://IP_OF_YOUR_DEVICE` and use the **OTA Update** button at the bottom of the page to upload a `.bin` file (choose **Manual download → OTA format** in the ESPHome add-on).

The IP address of your device can be found in Home Assistant (*Settings → Devices & services → ESPHome*) or in your router.

> ⚠ **Be careful with your own changes:** a wrong configuration (for example a wrong Wi-Fi password, or removing the `ota:` or `wifi:` section) can make Wi-Fi updates impossible. Then you need the cable again.

---

## Troubleshooting

### Step 1: Check the LEDs on your device

Before anything else, check that the device is powered correctly. **All power LEDs must be on.**

| Device | LEDs that must be on |
|:-------|:---------------------|
| **Open AIR Mini** | All five: **AC/DC** (230 V → DC), **SENSE** (5 V sensor), **SENSE 2** (3.3 V sensor), **ESP32** (3.3 V for the ESP32), **MOTOR** (10 V from the motor) |
| **Open AIR Valve** | **SENSE**, **SENSE 2**, **ESP32** and **MOTOR** (12 V). The **HOME** LED is only on when the valve is closed. |

* **ESP32 LED is off** → the ESP32 has no power and **cannot be programmed**. Check the power supply and its cable first.
* **AC/DC LED is off (Mini)** → the board gets no 230 V. Check the power plug of your ventilation box.
* **MOTOR LED is off (Mini)** → check the motor cables (WHITE, YELLOW, BLUE, RED).
* **One of the LEDs stays off while the power supply is fine** → contact us at flamingo-tech@protonmail.com.

The small **status LED under the ESP32** tells you what the firmware is doing:

| Status LED | Meaning |
|:-----------|:--------|
| Off | Everything OK |
| Slow blinking (about once per second) | Warning, e.g. no connection to Wi-Fi or Home Assistant (yet) |
| Fast blinking (several times per second) | Error, e.g. a part of the firmware failed to start, like a sensor that isn't detected |

### Problems while flashing

| Problem | Solution |
|:--------|:---------|
| **No port shows up** (COM / ttyUSB / cu.usbserial) | Install the USB driver ([see above](#install-the-usb-driver-open-air-programmer)). Try another USB-C cable: many cables can only charge. Try another USB port. |
| **Browser shows no "Connect" button or no ports** | Use Google Chrome or Microsoft Edge. Firefox and Safari don't support flashing over USB. |
| `Permission denied: '/dev/ttyUSB0'` (Linux) | Add yourself to the `dialout` group and log out/in ([see above](#install-the-usb-driver-open-air-programmer)). |
| `Failed to connect to ESP32: Timed out waiting for packet header` or `Wrong boot mode detected` | The device is not in programming mode. Repeat **hold PROG → press RESET once → release PROG** right when `Connecting...` appears. Using another adapter? Check that TX and RX are crossed (TX→RX, RX→TX). |
| `Secret 'xxx' not defined` | Your `secrets.yaml` is missing this setting, or it's not in the same folder as your YAML file. |
| `Could not find file 'disconnected-mode.yaml'` | Put all files of the device in the same folder ([step 2](#2-get-the-yaml-files)). |
| `'python' is not recognized` / `'esphome' is not recognized` (Windows) | Python is not on your PATH. Reinstall Python and tick **"Add python.exe to PATH"**. |
| Upload finishes but the device doesn't start | Press **RESET** once (without PROG). |

### Problems after flashing

| Problem | Solution |
|:--------|:---------|
| **A Wi-Fi network like "… Fallback" or "… Config AP" appears** | The device can't connect to your Wi-Fi. Connect to that network with your phone (password: your `wifi_ap_password`) and choose your Wi-Fi at `http://192.168.4.1`. Check the Wi-Fi name and password in `secrets.yaml`. |
| **Hidden Wi-Fi network** | Add `fast_connect: true` under `wifi:` in your YAML file. |
| **2.4 GHz vs 5 GHz** | The ESP32 only supports **2.4 GHz** Wi-Fi. Make sure your router has a 2.4 GHz network. |
| **Home Assistant doesn't find the device** | Go to *Settings → Devices & services → Add integration → ESPHome* and fill in the **IP address of your Open AIR device**. Home Assistant and the device must be on the same network. |
| **Home Assistant asks for an encryption key** | Fill in the `api_encryption_key` from your `secrets.yaml`. |
| **OTA update fails with `Error auth result`** | The `ota_password` in your `secrets.yaml` is different from the one on the device. Use the old password, or flash once with the cable. |
| **Two devices keep replacing each other in Home Assistant** | They have the same name. Give every device its own `devicename` ([step 2](#fill-in-your-secrets)). |

Still stuck? Open an [issue on GitHub](https://github.com/Flamingo-tech/Open_Air/issues) or send an email to flamingo-tech@protonmail.com. Please mention your device, its version and what you see (a photo of the LEDs and the error message helps a lot!).
