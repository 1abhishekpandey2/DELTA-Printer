# DELTA Printer Firmware

This repository contains the Repetier firmware and the verified configuration
for this custom delta printer.

All firmware and printer-specific documentation live in the
[`repetier/`](repetier/) folder.

Start with [repetier/PRINTER_SETUP.md](repetier/PRINTER_SETUP.md). It records
the firmware configuration, endstop wiring and X-endstop remap, nozzle probe,
bed mesh procedure, EEPROM notes, and complete Repetier-Host USB setup.

## Key current settings

- Delta printer, RAMPS 1.3/1.4 board profile (`MOTHERBOARD 33`)
- USB serial speed: 115200 baud
- Printable radius: 100 mm (`DELTA_MAX_RADIUS`)
- Configured Z height: 217.5 mm (`Z_MAX_LENGTH`)
- X home switch is intentionally connected to the physical `X_MIN` header;
  firmware maps it as logical `X_MAX`.
- Nozzle-contact probe is connected to physical `Z_MIN` and reported as
  `z_probe`.
- Bed distortion compensation uses a 7 x 7 mesh over a 70 mm radius. The
  latest firmware settings use 15 mm/s XY probe travel and 0.5 mm/s downward
  probing speed.
- EEPROM support is enabled. After a successful `G33`, wait for
  `Z correction enabled` before printing; a print start sequence can run
  `G28` followed by `G33`.

Always test switches with `M119` before homing after firmware or wiring work.
