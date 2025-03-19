# Klipper Setup for Multiple Printers: Guideline and Safety

## 1. Installing KIAUH

```bash
# Update and install dependencies
sudo apt update && sudo apt upgrade -y
sudo apt install python3-pip -y
sudo apt install git -y

# Clone and start KIAUH
cd ~
git clone https://github.com/th33xitus/kiauh.git
cd kiauh
./kiauh.sh
```

## 2. Installing Klipper, Moonraker, and Mainsail via KIAUH

Run `./kiauh.sh` and select:

- (1) Install Klipper
- (2) Install Moonraker
- (3) Install Mainsail
- (4) Install Fluidd (Optional)

## 3. Flashing Klipper Firmware

**For STM32, SKR, or LPC-based boards (via SD card)**

```bash
cd ~/klipper
make menuconfig  # Select the correct MCU
make
cp out/klipper.bin /path/to/sdcard
```

- Insert SD card into the printer and reboot.

**For AVR-based boards (via AVRDude)**

```bash
cd ~/klipper
make menuconfig  # Select the correct MCU
make
sudo service klipper stop
avrdude -p <mcu> -c <programmer> -U flash:w:out/klipper.hex:i
sudo service klipper start
```

## 4. Configuring Multiple Printers

```bash
# Create separate configuration directories
mkdir -p ~/printer_cr10_data/config    # Only if not defined during installation
mkdir -p ~/printer_chiron_data/config  # Only if not defined during installation

# Copy default printer.cfg and modify accordingly
cp ~/klipper/config/printer.cfg ~/printer_cr10_data/config/printer_cr10.cfg
cp ~/klipper/config/printer.cfg ~/printer_chiron_data/config/printer_chiron.cfg
```

- Modify the `[mcu]` section with the correct serial port from `ls /dev/serial/by-id/`.

## 5. Creating Separate Systemd Services

```bash
# Create and edit systemd service files
sudo nano /etc/systemd/system/klipper-cr10.service
sudo nano /etc/systemd/system/klipper-chiron.service
```

Example for `klipper-cr10.service`:

```ini
[Unit]
Description=Klipper Firmware - CR10
After=network.target

[Service]
User=admin
ExecStart=/home/admin/klippy-env/bin/python /home/admin/klipper/klippy/klippy.py /home/admin/printer_cr10_data/config/printer_cr10.cfg
Restart=always

[Install]
WantedBy=multi-user.target
```

Enable services:

```bash
sudo systemctl enable klipper-cr10 klipper-chiron
sudo systemctl start klipper-cr10 klipper-chiron
```

## 6. Configuring Moonraker for Multiple Printers

```bash
sudo nano /etc/systemd/system/moonraker-cr10.service
sudo nano /etc/systemd/system/moonraker-chiron.service
```

Example for `moonraker-cr10.service`:

```ini
[Unit]
Description=Moonraker API for CR10
After=network.target klipper-cr10.service

[Service]
User=admin
ExecStart=/usr/bin/python /home/admin/moonraker/moonraker.py --printer /home/admin/printer_cr10_data/config/printer_cr10.cfg
Restart=always

[Install]
WantedBy=multi-user.target
```

Enable and start Moonraker services:

```bash
sudo systemctl enable moonraker-cr10 moonraker-chiron
sudo systemctl start moonraker-cr10 moonraker-chiron
```

## 7. Configuring Mainsail for Multi-Printer Support

```bash
sudo nano /home/admin/mainsail/config.json
```

Add each printer under the `printers` section:

```json
{
  "printers": {
    "CR10": {
      "moonraker_uri": "ws://localhost:7125"
    },
    "Chiron": {
      "moonraker_uri": "ws://localhost:7126"
    }
  }
}
```

Restart Mainsail:

```bash
sudo systemctl restart mainsail
```

## 8. Setting Static IP and Port Forwarding for Global Access

```bash
# Set Static IP (Example for eth0, modify accordingly for wlan0)
sudo nano /etc/dhcpcd.conf
```

Add the following lines at the end:

```
interface eth0
static ip_address=192.168.1.100/24
static routers=192.168.1.1
static domain_name_servers=8.8.8.8 8.8.4.4
```

```bash
# Restart network service
sudo systemctl restart networking
```

**Port Forwarding (Router Configuration Needed)**

- Forward TCP ports 7125-7126 and 80 to your Raspberry Pi's static IP.
- Enable firewall security:

```bash
sudo ufw allow 7125/tcp
sudo ufw allow 7126/tcp
sudo ufw allow 80/tcp
sudo ufw enable
```

## 9. Checking and Troubleshooting

```bash
# Check service status
sudo systemctl status klipper-cr10 klipper-chiron
sudo systemctl status moonraker-cr10 moonraker-chiron
sudo systemctl status mainsail

# Restart all services
sudo systemctl restart klipper-cr10 klipper-chiron
sudo systemctl restart moonraker-cr10 moonraker-chiron
sudo systemctl restart mainsail

# View logs
journalctl -u klipper-cr10 -f
journalctl -u moonraker-cr10 -f
```

## Safety Guidelines and Limitations

**Installation**

- Ensure correct menuconfig settings before flashing.
- Use `ls /dev/serial/by-id/` to verify MCU connection.
- If multiple printers were selected during installation, no need to create config directories manually.

**Maximum Printer Count**

- Raspberry Pi 3B+: 2-3 printers
- Raspberry Pi 4: 4-5 printers (practical limit)

**Important Config Restrictions**

- `printer.cfg`: Do NOT include `[server]` section.
- `mainsail.cfg`: Only `[virtual_sdcard]` allowed.

Firstly set up your environment of your Raspberry Pi or any other PC which is to be used for increasing processing speed of 3D printers connected to it, then follow the steps to install Klipper, Moonraker, and Mainsail using KIAUH. Recommending to visit all the folders and files to know the directory and avoid running sudo or sudo nano commands unknowingly after installation before any new further edit.

This document ensures a step-by-step process for setting up multiple printers with Klipper, covering installation, configuration, network security, and troubleshooting.
