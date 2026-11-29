# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.1]

### Fixed

* Disconnected Mode now actually works. `disconnected-mode.yaml` was not loaded by the main YAML file, so the valve never opened when the connection was lost.
* Firmware did not compile on ESPHome 2025.x: `VALVE_OPERATION_OPEN` / `VALVE_OPERATION_CLOSED` do not exist. Open and close now report *opening* / *closing* while moving and *idle* when done.

### Changed

* Disconnected Mode starts after Home Assistant has been unreachable for ~1 minute (2 checks, 30 s apart), so short Wi-Fi hiccups don't trigger it.
* Disconnected Mode is skipped while homing is in progress or when homing has failed.
* Disconnected Mode no longer overwrites the position set in Home Assistant. When the connection comes back, the valve returns to that position.
* After a maintenance re-home during Disconnected Mode, the valve opens fully again.
* Moved `Open_AIR_Valve_1_DIS_V1.2.0.yaml` to the OLD YAML folder.

## [1.2.0]

### Changed

* After a homing action, valve will move back to the previous position
* Minor mistake in naming of sensors "a space" was missing
* Moved old config in OLD YAML folder

### Added

* Added maintenance homing option. Valve will Re-home in a set interval go back to its previous position
* Added maintenance homing time to HA. Can be set between 1h and 168h
* Added Homing timeout, if homing takes longer than 15s Homing Failed will be set. Motor will be powered down.
* Added option to disable the maintenance homing. Can be toggled from HA.
* Added more diagnostics: "Last Maintenance Re-home" "Maintenance Status" "Maintenance Re-home Due In" "Maintenance Period Effective"


## [1.1.0]

### Changed

* Changed to Valve component instead of blinds <-- Will break automations!!
* Moved old config in OLD YAML folder

### Added

* Added support for ESPHOME Version: 2025.9.1
* Added ESP-IDF instead of Arduino framework
* Added Version to Diagnostic tab in HA
* Added MCU Temperature in diagnostic tab in HA
* Added Uptime to diagnostic tab in HA
* Added WiFi IP in diagnostic tab in HA
* Added Re-home button, no need to reboot the whole controller
* Added Encryption support for API connection. KEY IS IN SECRETS.YAML Reprogram with your own generated key for proper security.
* Added substitutions for naming conventions for easier naming!


## [1.0.3]

* Added support for Hall Sensor Homing mechanism.

## [1.0.2]

### Added

* Added offline support. This will automatically open your Open AIR Valve when the connection to Home Assistant or your WI-FI network is lost

## [1.0.1]

### Changed

* Misnomer in the firmware for the fallback configuration hotspot that was using the old name instead of Open Air

## [1.0.0]

### Added

* Functionality to open and close the valve
* Look-up table to open/close valve based on effective amount of air flow instead of angle
* Boot valve position calibration using micro switch
