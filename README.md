# Klipper Multi-Printer Setup

I moved a group of FDM printers (including a Creality CR-10 with the V3 board) from stock Marlin firmware to Klipper, driven from one Raspberry Pi. Klipper does the motion planning on the Pi and the printer boards only step the motors, which gave faster, smoother prints and one web dashboard for all the machines. I also wrote setup and safety guides so others could repeat it.

Done in March 2025.

The source code and project documents are not public because this work was done for someone else. This repo only shows what the project does, my part in it and some images.

## What I did
- Installed Raspberry Pi OS Lite and set up SSH access
- Installed Klipper, Moonraker and Mainsail with KIAUH, with separate Klipper and Moonraker instances for each printer
- Compiled and flashed Klipper firmware for each board (`make menuconfig`, SD card for STM32 boards, avrdude for AVR boards)
- Found each printer's serial port under `/dev/serial/by-id` and wrote its `printer.cfg`
- Wrote a setup guide and a safety checklist for running several printers on one Pi

## Stack
Raspberry Pi, Klipper, Moonraker, Mainsail (Fluidd optional), KIAUH, Creality CR-10 V3.
