# BLV Cube Klipper Configuration

This repository contains the Klipper configuration for a custom BLV mgn Cube CoreXY 3D printer with a Bondtech INDX Smart Head and four tools.

**Current state: 2026-12-25, after the INDX conversion (Unreleased).** The last release before it is v1.2.0, with the Cartographer probe and a single hotend.

## Documentation

- **[CHANGELOG.md](CHANGELOG.md)** - Detailed changelog, including the INDX conversion
- **[RELEASES.md](RELEASES.md)** - Release notes up to v1.2.0 (before INDX)
- **[CLAUDE.md](CLAUDE.md)** - AI assistant integration guide

## Hardware Overview

- **Kinematics**: CoreXY, 310 x 310 mm bed
- **Host**: Raspberry Pi with mainline Klipper v0.14.0, Moonraker and Fluidd
- **Control Boards**: 3 microcontrollers
  - Main MCU (`mcu`): Arduino Mega 2560 - X/Y motion, bed heater and thermistor, LEDs
  - Z board (`zboard`): Arduino Mega 2560 - Z motion
  - INDX Smart Head (`indxmcu`): extruder, induction heater, load cell, accelerometer, part cooling
- **Toolhead**: Bondtech INDX with tools T0-T3, docks at the front of the printer
- **Stepper Drivers**: TMC2130 (X/Y with sensorless homing, Z), TMC2240 (extruder)
- **Z-Axis**: Two independent Z motors with automatic tilt adjustment
- **Z Probe**: Load cell in the INDX head, the nozzle itself touches the bed
- **Accelerometer**: LIS2DW in the INDX head

## Features

- Automatic tool changes between T0 and T3
- Sensorless homing on X and Y (Y homes to the back, away from the docks)
- Automatic Z-tilt adjustment
- Adaptive 5x5 bed mesh before every print, with bicubic interpolation
- Nozzle light that shows the printer state
- Skew correction profile "Califlower"
- Single-object cancel (`EXCLUDE_OBJECT`)
- Status output to the BLV NeoPixel controller and an LCD through Moonraker

The offsets of T1 to T3 are measured against T0. Pressure advance (0.06) was measured with PETG only.

## Configuration Files

Everything in `config/` belongs in `~/printer_data/config/` on the printer.

| File | Purpose |
|---|---|
| `printer.cfg` | Main file: boards, axes, heaters, probe, print macros, saved calibration values |
| `indx/indx.cfg` | INDX settings: number of tools, dock positions, probe point, seat check |
| `indx/indx-tc-macros.cfg` | Tool change macros from Bondtech |
| `indx/indx-cal.cfg` | Calibration and filament macros from Bondtech |
| `indx/homing.cfg` | Homing macros from Bondtech |
| `indx/blv-homing.cfg` | Sensorless homing for this printer, replaces parts of `homing.cfg` |
| `indx/blv-wechsel.cfg` | Tool change for the slicer: heat, purge and wipe at the silicone pad |
| `indx/blv-filament.cfg` | Unload and load filament by hand |
| `indx/blv-vorschubmotor.cfg` | Switches the extruder motor off after a short idle time |
| `indx/blv-led.cfg` | Nozzle light |
| `indx_vars.cfg` | Saved variables, written by Klipper (active tool, tool change count, filament) |
| `moonraker.conf` | Moonraker and update manager |
| `blv-neopixel.conf` | [blv-neopixel-moonraker](https://github.com/iChalix/blv-neopixel-moonraker) |
| `moonraker-lcd.conf`, `moonraker-lcd-netz.conf` | [moonraker-lcd-status](https://github.com/iChalix/moonraker-lcd-status), over Bluetooth and over the network |

The order of the `[include indx/...]` lines in `printer.cfg` matters: `blv-homing.cfg` has to come after `homing.cfg`, then `blv-wechsel.cfg`, then `blv-filament.cfg`.

## Restoring the Configuration

1. Install Klipper, Moonraker and Fluidd.
2. Install the INDX module for Klipper. The INDX head also needs the matching firmware, see [BondtechAB/indx_klipper](https://github.com/BondtechAB/indx_klipper):
   ```bash
   git clone https://github.com/BondtechAB/indx_klipper.git ~/indx_klipper
   ~/indx_klipper/install.sh
   ```
3. Clone this repository and copy the configuration. **This overwrites the existing files:**
   ```bash
   git clone https://github.com/iChalix/blvcube-klipper.git ~/blvcube-klipper
   cp -r ~/blvcube-klipper/config/. ~/printer_data/config/
   ```
4. Compare the MCU serial paths in `printer.cfg` with the connected boards:
   ```bash
   ls /dev/serial/by-id/
   ```
5. Replace the placeholder `XX:XX:XX:XX:XX:XX` in `blv-neopixel.conf` and `moonraker-lcd.conf` with the Bluetooth address of the display.
6. Check `active_tool` in `indx_vars.cfg` **before the first move**. It must match the tool on the head (`0` to `3`, or `-1` for an empty head).
7. Restart Klipper:
   ```bash
   sudo systemctl restart klipper
   ```

## Usage

### Slicer

Start G-code, with the temperatures and the first tool filled in by the slicer:

```
START BED_TEMP=80 EXTRUDER_TEMP=240 TOOL=0
```

`START` heats the bed, wipes the nozzle and homes, levels the bed, measures the mesh with a cold nozzle, picks up the tool, heats it and draws a prime line. End G-code: `STOP`.

Tool changes in a multi-tool print use one line per change:

```
WECHSEL TOOL=2 TEMP=215 RUECKZUG=0.8
```

`RUECKZUG` is the slicer's own tool change retraction (1.6 mm for PETG, 0.8 mm for PLA). The macro retracts another 8 mm by itself. Afterwards the filament is still retracted by `RUECKZUG`, so the slicer has to know that (`e_retracted` in PrusaSlicer). Turn off the slicer's automatic temperature commands.

### Useful Commands

- `T0` ... `T3` or `CHANGE_TOOL TOOL=1 TEMP=240` - Change the tool
- `PARK_TOOL` - Put the current tool back into its dock
- `TOOL_STATUS` - Show the tool state
- `FILAMENT_ENTLADEN TOOL=0` - Heat the tool and park it hot, then pull the filament out by hand
- `FILAMENT_LADEN TOOL=0 TYPE=PETG` - Pick up the tool, load filament, then switch the heater off
- `LOAD_FILAMENT TOOL=0 TYPE=PETG` - Pick up the tool, heat it and load filament
- `UNLOAD_FILAMENT TEMP=240` - Unload filament from the current tool
- `PAUSE` / `RESUME` / `CANCEL_PRINT` - Print control, `PAUSE_TPU` pauses without retraction
- `DUESENLICHT_AN` / `DUESENLICHT_AUS` / `DUESENLICHT_AUTO` - Nozzle light on, off, automatic
- `LEDS_AN` / `LEDS_AUS` - Printer LEDs on, off

## Calibration

The header of `config/indx/indx-cal.cfg` describes the INDX workflows in detail.

1. **Load cell** (before the first Z homing): `CALIBRATE_LOAD_CELL`, then `CALIBRATE_LOAD_CELL_APPLY GRAMS=1600`
2. **Dock positions**: `CALIBRATE_DOCK_X TOOL=0` and `CAL_SET_DOCK_Y`, then enter the values in `indx/indx.cfg`
3. **XY tool offsets**: `CAL_ONE_SET_CAMERA_REF`, `CAL_TWO_PREP_TOOL_CAL TOOL=1`, `CAL_THREE_SAVE_XY_OFFSET`
4. **Z tool offsets**: `CAL_Z`
5. **Nozzle heater and part cooling fan**: `INDX_CALIBRATE` and `INDX_FAN_CALIBRATE`
6. **Bed PID**: `PID_CALIBRATE HEATER=heater_bed TARGET=60`
7. **Z offset**: `z_offset` in `[load_cell_probe]`, fine-tuned with test prints

## Troubleshooting

### Sensorless Homing Issues
- Homing uses a reduced motor current, see `variable_home_current` in `indx/blv-homing.cfg`
- Adjust `driver_SGT` in the TMC2130 sections (-64 to 63, lower = more sensitive)
- Check motor wiring and belt tension

### Tool Changes
- Run `TOOL_STATUS` and compare the result with the tool that is really on the head
- Check the dock positions in `indx/indx.cfg`

### Z-Tilt Problems
- Check that both Z motors are connected to the Z board
- Check that the nozzle is clean, because it probes the bed. T0 is wiped at 180 °C before Z homing if it was used since the last wipe; without a wiper behind dock 1, set `variable_runden: 0` in `[gcode_macro _DUESE_WISCHEN]`

### Temperature Fluctuations
- Bed: run the PID calibration again and check the thermistor
- Nozzle: run `INDX_CALIBRATE` again. Leave `control: watermark` in `[extruder]` unchanged

## License

This configuration is provided as-is for the BLV Cube community. The INDX macros `indx.cfg`, `indx-tc-macros.cfg`, `indx-cal.cfg` and `homing.cfg` are based on Bondtech's INDX configuration.
