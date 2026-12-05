# LD4 – Link ECU Dash 4"

A 4" amber-on-black CAN bus gauge for Link ECUs (Generic Dash stream): RPM, AFR, boost, temperatures, anti-lag / fuel / boost table status and toggle buttons. 480 × 320 touch screen, powered from 12 V, connected to the car's CAN bus.

This repository holds the **documentation and firmware downloads** for the gauge. The gauge itself checks this repository when you tap **CHECK FOR UPDATE**.

## Pages

Tap anywhere on the screen to change page.

| | |
|---|---|
| ![Boot screen](images/splash.svg) **Boot screen** – name, firmware version and the unit's serial number. | ![Settings](images/settings_page5.svg) **Page 5 – settings** – firmware version, serial number and the update button. |

Pages 1 to 4 show RPM, AFR, boost, coolant, intake air, throttle, the anti-lag / fuel / boost status, the toggle buttons and the small numbers. A bar across the top shows **ECU OK**, **FAULT CODES** or **NO ECU DATA**.

## Updating the gauge

No cable, no computer and no file to download. You need the Wi-Fi of your phone (hotspot) or your home Wi-Fi.

1. **Stop the engine.** The update refuses to start while the engine is running.
2. Go to page 5 (**SETTINGS**) and tap **CHECK FOR UPDATE**.
3. **First time only:** the gauge shows its own Wi-Fi name and password.
   Join it on your phone, open `192.168.4.1`, choose your home Wi-Fi or phone hotspot and type its password. The gauge remembers it.
4. The gauge contacts this repository.
   - **UP TO DATE** – nothing to do.
   - **UPDATE AVAILABLE** – shows the new version and what changed. Tap **PROCEED** to install or **CANCEL**.
5. Do not switch off while the progress bar runs. The gauge restarts by itself with the new version.

| | | |
|---|---|---|
| ![Wi-Fi setup](images/wifi_setup.svg) First time: Wi-Fi setup | ![Checking](images/checking.svg) Checking | ![Update available](images/update_available.svg) Update found |
| ![Updating](images/updating.svg) Installing | ![Up to date](images/up_to_date.svg) Already the latest | |

### Safety

- Every firmware file is **signed**. The gauge checks the signature before installing and refuses anything that is not from the maker.
- The new firmware is written to a second slot. If the download breaks, the power fails or the check fails, the gauge keeps running the old version.

## For the maker: publishing a release

1. Build in Arduino IDE and use **Sketch → Export Compiled Binary**. The file to use is `HBM_4in_Link.ino.bin` (not the `merged` or `bootloader` file).
2. `python tools/publish_release.py <path to that .bin> 1.1 "One line of notes"` – copies the file to `firmware/`, signs it and rewrites `version.json`.
3. `git add -A`, `git commit`, `git push`. Every gauge sees the new version the next time its owner taps **CHECK FOR UPDATE**.

The private signing key is **never** kept in this repository.

### Custom build for one client (maker)

A unit can have its own firmware, for a feature made for one client:

1. In `fw_version.h` set `FW_VER_PATCH` to 1 (or higher) and `FW_VERSION` to e.g. `"V1.1.1"`, add the feature, build and export.
2. Run `release.bat` and enter the client's serial number (the 12 characters on page 5 of their gauge).
3. This writes `devices/<serial>.json` and `firmware/LD4_V1.1.1_<serial>.bin`. `version.json` is not touched.

The gauge looks for `devices/<its serial>.json` first, and only uses `version.json` when that file does not exist. A unit with its own file therefore does **not** see public releases: after every public release, build the custom version again on top of it and publish it for that serial. To send the unit back to the public releases, delete its file from `devices/` and push.
Everything in this repository is public, including the serial numbers that have a custom file.

## Files

- `version.json` – what the gauge checks: latest version, file, size, SHA-256, signature, one-line notes.
- `firmware/` – one `.bin` per release (custom builds carry the serial number in the name).
- `devices/` – optional `<serial>.json` for units that get their own firmware.
- `images/` – screen mockups used in this page.
- `tools/publish_release.py` – release helper.
