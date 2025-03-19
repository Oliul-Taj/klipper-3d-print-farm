# Klipper Multi-Printer Setup

I moved a group of FDM printers (a Creality CR-10 with the V3 board and an Anycubic Chiron) from stock Marlin firmware to Klipper, driven from one Raspberry Pi. Klipper does the motion planning on the Pi and the printer boards only step the motors, which gave faster, smoother prints and one Mainsail web dashboard for all the machines. I wrote the setup guides, prepared the printer configs and set up remote access through the router.

Done in March 2025.

## Contents
| Path | What it is |
|---|---|
| [docs/klipper-setup-cr10-v3.md](docs/klipper-setup-cr10-v3.md) | Step-by-step guide: Raspberry Pi OS, KIAUH, building and flashing Klipper for the CR-10 V3 board, `printer.cfg`, Cura settings |
| [docs/klipper-multi-printer-setup.md](docs/klipper-multi-printer-setup.md) | Running several printers from one Pi: separate services, Mainsail multi-printer config, network access, safety and limits |
| [config/printer.cfg](config/printer.cfg) | Klipper config used for the CR-10 V3 (ATmega2560 board) |
| [config/moonraker.conf](config/moonraker.conf) | Moonraker API config |
| [config/mainsail.cfg](config/mainsail.cfg) | Mainsail macros included from `printer.cfg` |
| [docs/disk-flash.txt](docs/disk-flash.txt) | Windows `diskpart` steps to wipe and format an SD card as FAT32 before flashing a board from it |

## Setup for one printer (CR-10 V3)
1. Flash Raspberry Pi OS Lite (64-bit) with Raspberry Pi Imager, enabling SSH and Wi-Fi in the settings, then connect over SSH.
2. Install Klipper, Moonraker and Mainsail with KIAUH.
3. Find the board's serial port with `ls /dev/serial/by-id/*`.
4. Build the firmware with `make menuconfig`: Atmega AVR, ATmega2560, Arduino bootloader, Serial (USB).
5. Flash it over USB with `make flash FLASH_DEVICE=<serial path>` (avrdude).
6. Copy `printer-creality-cr10-v3.cfg` to `~/printer.cfg`, set the `[mcu]` serial path, and restart Klipper.
7. In Cura use a 300 x 300 x 400 mm build volume, heated bed on, Marlin G-code flavour, with the start and end G-code from the guide.
8. Optionally tune pressure advance and input shaping, and add a 3D Touch probe.

## Multiple printers on one Pi
- Each printer gets its own data folder (`~/printer_cr10_data`, `~/printer_chiron_data`) with its own config.
- Each printer runs its own Klipper service (`klipper-cr10`, `klipper-chiron`) and its own Moonraker service on a separate port (7125, 7126).
- Mainsail lists all printers in `/home/admin/mainsail/config.json`, so they are switched from one dashboard.
- The Pi gets a static IP, and the router forwards ports 80 and 7125-7126 so the dashboard can be reached from outside. `ufw` opens only those ports.
- Limits from the guide: a Raspberry Pi 3B+ handles 2-3 printers, a Pi 4 about 4-5. `printer.cfg` must not contain a `[server]` section, and `mainsail.cfg` should only add `[virtual_sdcard]`.

## Stack
Raspberry Pi, Klipper, Moonraker, Mainsail (Fluidd optional), KIAUH, systemd, Creality CR-10 V3 (ATmega2560), Anycubic Chiron.
