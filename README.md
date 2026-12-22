# Klipper Multi-Printer Setup

![Firmware](https://img.shields.io/badge/Firmware-Klipper-E7352C)
![Host](https://img.shields.io/badge/Host-Raspberry%20Pi-A22846?logo=raspberrypi&logoColor=white)
![UI](https://img.shields.io/badge/UI-Mainsail%20%2B%20Moonraker-0a66c2)

Setup guides and working configuration files for running Klipper firmware on a Raspberry Pi to control multiple 3D printers (Creality CR-10 V3 and Anycubic Chiron) from a single Mainsail web dashboard.

## Contents
| File | Description |
|---|---|
| [docs/klipper-setup-cr10-v3.md](docs/klipper-setup-cr10-v3.md) | Step-by-step guide: Raspberry Pi OS, KIAUH, building and flashing Klipper for the CR-10 V3 board, `printer.cfg`, Cura settings |
| [docs/klipper-multi-printer-setup.md](docs/klipper-multi-printer-setup.md) | Running several printers from one Pi: separate services, Mainsail multi-printer config, network access, safety and limits |
| [config/printer.cfg](config/printer.cfg) | Klipper config used for the CR-10 V3 (ATmega2560 board) |
| [config/moonraker.conf](config/moonraker.conf) | Moonraker API config |
| [config/mainsail.cfg](config/mainsail.cfg) | Mainsail macros included from `printer.cfg` |
| [docs/disk-flash.txt](docs/disk-flash.txt) | Windows `diskpart` steps to wipe and format an SD card as FAT32 before flashing a board |

## Setup for one printer (CR-10 V3)
1. Flash Raspberry Pi OS Lite (64-bit) with Raspberry Pi Imager, enabling SSH and Wi-Fi, then connect over SSH.
2. Install Klipper, Moonraker, and Mainsail with KIAUH.
3. Find the board's serial port with `ls /dev/serial/by-id/*`.
4. Build the firmware with `make menuconfig`: Atmega AVR, ATmega2560, Arduino bootloader, Serial (USB).
5. Flash over USB with `make flash FLASH_DEVICE=<serial path>` (`avrdude`).
6. Copy `printer-creality-cr10-v3.cfg` to `~/printer.cfg`, set the `[mcu]` serial path, and restart Klipper.
7. In Cura configure a 300 x 300 x 400 mm build volume, heated bed on, Marlin G-code flavour, and the start/end G-code from the guide.
8. Optionally tune pressure advance and input shaping, and add a 3D Touch probe.

## Multiple printers on one Pi
- Each printer gets its own data folder (`~/printer_cr10_data`, `~/printer_chiron_data`) and configuration.
- Each printer runs its own Klipper service (`klipper-cr10`, `klipper-chiron`) and Moonraker service on a separate port (7125, 7126).
- Mainsail lists all printers in `/home/admin/mainsail/config.json` so they can be switched from one dashboard.
- The Pi uses a static IP with router port forwarding for ports 80 and 7125–7126 and `ufw` restricting access to those ports.
- Limits from the guide: a Raspberry Pi 3B+ handles 2–3 printers, a Pi 4 handles roughly 4–5. `printer.cfg` must not contain a `[server]` section, and `mainsail.cfg` should only add `[virtual_sdcard]`.

## Tech stack
Raspberry Pi, Klipper, Moonraker, Mainsail (Fluidd optional), KIAUH, systemd, Creality CR-10 V3 (ATmega2560), Anycubic Chiron.

## Repository structure
```text
├── config/
│   ├── mainsail.cfg
│   ├── moonraker.conf
│   └── printer.cfg
├── docs/
│   ├── disk-flash.txt
│   ├── klipper-multi-printer-setup.md
│   └── klipper-setup-cr10-v3.md
└── README.md
```
