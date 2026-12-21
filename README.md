# Teaky

Hardware design files for Teaky, a car data logger with integrated GPS, SD card
storage, and Wi-Fi/Bluetooth.

## Background

Teaky is a data logger for a vehicle, designed primarily for EVs. It has a GNSS
receiver that can be used for correlating issues with location or velocity, and
an accelerometer + gyroscope that can tell you if there's an issue with
vibration or high g-forces. An SD slot allows for recording logs, and the MCU
contains Wifi and Bluetooth support.

## Low power mode

The board has support for low power mode. The GNSS module and SD card are each
on their own switchable power rail. To reduce power you can switch one or both
rails off.

For the SD card, make sure you've written data before powering it off. SD
cards can take time to finish flushing their data.

For the GNSS device, ephemera will be lost unless you hook up a battery. The
board is designed to accept a PC-style CMOS battery with leads. As the pinout
of CMOS battery leads does not appear to be standardized, the board has been
designed so either battery polarity will work.

## Repository layout

- `hardware/Teaky.kicad_sym` — Teaky-specific KiCad symbol library
- `hardware/Teaky.pretty/` — Teaky footprints and 3D models
- `hardware/v5/` — KiCad V5 schematic, PCB, and production files

See `hardware/v5/README.md` for project-case notes.

## License

The original Teaky hardware design files are licensed under the
**Creative Commons Attribution-ShareAlike 4.0 International License
(CC BY-SA 4.0)**.

- Full legal text: `LICENSE`
- Third-party attribution and asset notices: `NOTICE`

When redistributing or adapting these files, give appropriate credit to the
Teaky project / osdyne, link to the license, and indicate changes. Adapted
material must be shared under the same license. Third-party assets remain
subject to their respective terms as described in `NOTICE`.
