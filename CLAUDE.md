# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Klipper configuration for a custom BLV mgn Cube (CoreXY, 310 x 310 mm bed) with a Bondtech INDX Smart Head and four tools. Mainline Klipper v0.14.0 with Bondtech's `indx_klipper` module.

Microcontrollers:
- `mcu`: Arduino Mega 2560 - X/Y motion, bed heater and thermistor, LEDs
- `zboard`: Arduino Mega 2560 - Z motion
- `indxmcu`: INDX Smart Head - extruder, induction heater, load cell, accelerometer, part cooling

There is no aux board and no Cartographer probe any more. Both were removed in December 2026.

## Files

`config/` mirrors `~/printer_data/config/` on the printer. See the table in [README.md](README.md).

- `config/printer.cfg`: main file. The `SAVE_CONFIG` block at the end is written by Klipper, do not edit it by hand.
- `config/indx/indx.cfg`: INDX settings (tool count, dock positions, probe point)
- `config/indx/indx-tc-macros.cfg`, `indx-cal.cfg`, `homing.cfg`: from Bondtech. Keep them unchanged so they can be updated.
- `config/indx/blv-*.cfg`: changes for this printer. Put new overrides here.
- `config/indx_vars.cfg`: runtime state written by Klipper

## Things to Know

- **Include order**: Klipper uses the last value for duplicate sections. `blv-homing.cfg` must come after `homing.cfg`, because it replaces `[homing_override]` and `_INDX_HOME_Z_PROBE` (wipes a used T0 nozzle before Z homing). `blv-wechsel.cfg` and `blv-filament.cfg` follow after it, in this order.
- **Docks at the front**: The tool docks are at negative Y. Outside the tool change macros, keep moves behind `clearance_y` (set in `indx.cfg`). Y homes to the back.
- **Nozzle is the probe**: The load cell probes the bed with the nozzle. Probe with a cold nozzle.
- **Active tool**: `active_tool` in `indx_vars.cfg` must match the tool on the head. A wrong value can cause a collision at the docks.
- **Do not change**: `rotation_distance` and `control: watermark` in `[extruder]`, `rref` in `[tmc2240 extruder]`, and the PID values in `[indx]`.
- **Sensorless homing**: `driver_SGT` in the TMC2130 sections, and the homing current in `blv-homing.cfg`.
- **Z-tilt**: two independent Z motors.
- **Retracted filament**: `t<n>_zurueck` in `indx_vars.cfg` stores how far a parked tool's filament is retracted. Do not wipe over a pad after the 8 mm park retraction.
- **Pressure advance** (0.06) was measured with PETG only.

## Important G-code Macros

- `START BED_TEMP= EXTRUDER_TEMP= TOOL=`: print start
- `STOP`: print end
- `T0` ... `T3`, `CHANGE_TOOL`, `PARK_TOOL`, `TOOL_STATUS`: tool handling
- `WECHSEL TOOL= TEMP= RUECKZUG=`: tool change with purge and wipe, called by the slicer
- `FILAMENT_ENTLADEN TOOL=` / `FILAMENT_LADEN TOOL= TYPE=`: filament change by hand, `TEMP=` optional
- `LOAD_FILAMENT TOOL= TYPE=` / `UNLOAD_FILAMENT`: filament change from Bondtech
- `PAUSE` / `RESUME` / `CANCEL_PRINT`: print control for Fluidd

## Applying Changes

There are no build, test or lint commands. Klipper checks the configuration when it starts:

```bash
sudo systemctl restart klipper  # Apply configuration changes, never during a print
sudo systemctl status klipper   # Check if Klipper is running
```

Errors show up in Fluidd and in `~/printer_data/logs/klippy.log`.

## Public Repository

This repository is public. Do not commit passwords, tokens or API keys. Keep the Bluetooth address in `blv-neopixel.conf` and `moonraker-lcd.conf` as the placeholder `XX:XX:XX:XX:XX:XX`.
