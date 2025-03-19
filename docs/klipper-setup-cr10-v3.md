# Complete Guide: Installing and Setting Up Klipper on Raspberry Pi for Creality CR-10 (V3 Board)

## 1. Install Raspberry Pi OS

1. Download Raspberry Pi Imager: https://www.raspberrypi.com/software/
2. Insert microSD card into your PC.
3. Open Raspberry Pi Imager, select:
- OS: Raspberry Pi OS Lite (64-bit)
- Storage: Your microSD card.
4. Click "Edit settings" (gear icon) and:
- Enable SSH.
- Set username/password (admin recommended).
- Set Wi-Fi SSID & password.
- Set locale (time zone, keyboard, language).
5. Click "Write" and wait for the process to finish.

**Boot Raspberry Pi and Connect via SSH**
1. Insert the microSD card into the Raspberry Pi and power it on.
2. Connect via SSH:
```bash
ssh admin@raspberrypi.local
```
3. Update system:
```bash
sudo apt update && sudo apt upgrade -y
sudo reboot
```

## 2. Install Klipper (Using KIAUH)

**Install Required Packages**
```bash
sudo apt install git python3-pip -y
```

**Clone and Run KIAUH**
```bash
cd ~
git clone https://github.com/th33xitus/kiauh.git
cd kiauh
./kiauh.sh
```

**Install Klipper, Moonraker, Mainsail**
1. Select option **1 (Install)**.
2. Install:
- **Klipper**
- **Moonraker**
- **Mainsail**
3. Exit KIAUH.

## 3. Compile Klipper Firmware for Creality CR-10 (V3 Board)

**Identify MCU Serial Port**
```bash
ls /dev/serial/by-id/*
```
Example output:
```
/dev/serial/by-id/usb-FTDI_FT232R_USB_UART_AO000WZD-if00-port0
```

**Compile Klipper Firmware**
```bash
cd ~/klipper
make menuconfig
```
- **Micro-controller:** `Atmega AVR`
- **Processor:** `Atmega2560`
- **Bootloader:** `Arduino`
- **Communication Interface:** `Serial (USB)`

Save and exit (`Q` > `Y`).

**Build firmware**
```bash
make
```

## 4. Flash Klipper Firmware to Printer

**Flash using AVRDUDE**
```bash
make flash FLASH_DEVICE=/dev/serial/by-id/usb-FTDI_FT232R_USB_UART_AO000WZD-if00-port0
```
*(Replace with actual serial path found earlier).*

## 5. Configure Klipper for Creality CR-10

**Copy Config File**
```bash
cp ~/klipper/config/printer-creality-cr10-v3.cfg ~/printer.cfg
nano ~/printer.cfg
```

**Edit the file:**
```ini
[mcu]
serial: /dev/serial/by-id/usb-FTDI_FT232R_USB_UART_AO000WZD-if00-port0
restart_method: arduino
```

**Restart Klipper & Test Printer**
```bash
FIRMWARE_RESTART
```
Test movement:
```bash
G28  # Home all axes
G1 X150 Y150 Z10 F3000  # Move to center
```

## 6. Configure Cura for Klipper

**Printer Settings:**
- X: 300mm, Y: 300mm, Z: 400mm
- Heated Bed: Enabled
- G-code Flavor: **Marlin**

**Start G-code:**
```gcode
G28 ; Home all axes
G1 Z15.0 F6000 ; Move platform down 15mm
G92 E0 ; Reset extruder position
```

**End G-code:**
```gcode
G1 X0 Y0 Z10 F3000
M104 S0
M140 S0
```

## 7. Additional Settings

**Motor Off G-code**
```gcode
M84 ; Disable all steppers
```

**Enable Pressure Advance & Input Shaping in Mainsail**
```bash
SET_PRESSURE_ADVANCE ADVANCE=0.04
SET_INPUT_SHAPING SHAPER=ei_freq FREQ=40
```

**Adding 3D Touch (BLTouch Alternative)**
Add to `printer.cfg`:
```ini
[bltouch]
sensor_pin: ^PD2
control_pin: PB5
x_offset: -27
y_offset: -2
z_offset: 2
```
