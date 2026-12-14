
# CASTLE Arcade Buttons Controller - Fixed

Updated Teensy controller firmware for the CASTLE Arcade at Alfred University.

This version fixes the original blocking button handling, allowing joystick movement and action buttons to work simultaneously.

## Requirements

- Teensy 2.0
- USB cable
- Visual Studio Code
- PlatformIO IDE extension
- Git

## Clone the Repository

```bash
git clone https://github.com/AUCSLAB/Arcade-Buttons-Controller-Fixed.git
cd Arcade-Buttons-Controller-Fixed
```

Open the cloned folder in Visual Studio Code.

## Build the Firmware

Install the PlatformIO IDE extension in VS Code.

Open the PlatformIO terminal and run:

```bash
pio run -e teensy2
```

## Upload the Firmware

Connect the Teensy controller to the computer using USB.

Run:

```bash
pio run -e teensy2 -t upload
```

If prompted, press the physical programming button on the Teensy.

Once uploaded, the controller should function as a USB keyboard without requiring additional software for normal operation.

## Firmware Backups

The `firmware/` directory contains:

- `original.hex` - Original controller firmware.
- `fixed.hex` - Corrected controller firmware.
- `simultaneous-inputs.patch` - Changes made to the original source code.

## Documentation

- [Pinout and Wiring](PINOUT.md)
- [Development Guide](DEVELOPMENT.md)

## Original Project

https://github.com/AUCSLAB/Arcade-Buttons-Controller

Developed for the CASTLE Computer Science Lab at Alfred University.
