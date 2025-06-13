## How to install pwnagotchi from source
- *This guide will focus on*:
	- *non raspberry pi devices (but you can still use it for raspberry)*
	- *external wifi adapters (internal wifi adapter may work, if monitor mode is supported)*
	- *no display*
	- *considering this will be installed on sdcard only used for pwnagotchi*
- *Written on 13th of June, 2025, stuff might change later on*
- *Made by @RealDexxo*
	- I took some important steps from r/FikolmijReturns
## Device used in this setup
- SBC: OrangePi 3B
- Wifi adapter: Comfast wu785ac (mt7612u chipset)
	- To check if your wifi chip supports monitor mode, run:
	-  `sudo iw list | grep -A 10 'Supported interface modes'`
	- You should see `* monitor` in supported interface modes
- OS: Debian 12
### Step 1: Install dependencies
- Update your system
	- `sudo apt update && sudo apt upgrade -y`
- **If using comfast adapter, or any other dual state adapter**
	-  `sudo apt install usb-modeswitch`
	- After this either reboot, or run
	- `sudo usb_modeswitch -K -W -v 0e8d -p 2870`
		- Where `-v XXXX` and `-p XXXX` is value from `lsusb` command (for example: ID XXXX:XXXX Mediatek)
- **If you're using mediatek**
	- `sudo apt install firmware-mediatek`
	- After this, replug your adapter
- Install these dependencies:
	- `sudo apt install -y git python3-pip python3-smbus libusb-1.0-0-dev build-essential dkms tcpdump unzip lsof python3-pil fonts-dejavu-core libnetfilter-queue-dev aircrack-ng python3-prctl`
- **If your repository offers libpcap version 1.10.x, don't install that! Use older libpcap 1.9, or 1.11 if your distribution offers it.**
	- `wget http://old.kali.org/kali/pool/main/libp/libpcap/libpcap0.8_1.9.1-4_arm64.deb
	- `sudo dpkg -i libpcap0.8_1.9.1-4_arm64.deb`
- Install go
	- `wget https://go.dev/dl/go1.20.2.linux-arm64.tar.gz`
	- `sudo tar -C /usr/local -xzf go1.20.2.linux-arm64.tar.gz`
	- `export PATH=$PATH:/usr/local/go/bin/`
	- `source .bashrc`
- Install bettercap
	- `wget https://github.com/bettercap/bettercap/archive/refs/tags/v2.32.0.zip`
	- `unzip v2.32.0.zip`
	- `cd better*`
	- `make build`
	 - `sudo mv bettercap /usr/bin/`
 - Install pwngrid
	- `wget "https://github.com/evilsocket/pwngrid/releases/download/v1.10.3/pwngrid_linux_aarch64_v1.10.3.zip"`
	 - `unzip pwngrid_linux_aarch64_v1.10.3.zip`
	 - `sudo mv pwngrid /usr/bin/`
### Step 2: Base setup
- Set hostname to pwnagotchi
	- `sudo nano /etc/hostname`
		- Replace existing hostname with pwnagotchi
- Figure out your interface names
	- `ip a` - Find your preferred adapter, for example wlan0 or wlxXXXXX
	- `sudo airmon-ng start wlx40a5ef2f05b7` - Where wlx40a5ef2f05b7 is YOUR interface name
	- Do `ip a` again and look for any device ending with `mon`
	- `sudo airmon-ng stop wlan1mon` - where wlan1mon is your `mon` device
	- From now on, `wlxXXXX` will be normal interface and `wlan1mon` will be mon interface
- Install caplets and webui for bettercap
	- `sudo bettercap -eval "caplets.update; ui.update; quit" || exit`
- Modify http caplet
```bash
sudo sed -i 's/set api.rest.username user/set api.rest.username pwnagotchi/' /usr/local/share/bettercap/caplets/http-ui.cap
sudo sed -i 's/set api.rest.password pass/set api.rest.password pwnagotchi/' /usr/local/share/bettercap/caplets/http-ui.cap
```

```bash
sudo bash -c 'cat > /etc/systemd/system/bettercap.service' << EOF
[Unit]
Description=bettercap api.rest service.
Documentation=https://bettercap.org
Wants=network.target
#After=pwngrid.service

[Service]
Type=simple
PermissionsStartOnly=true
ExecStart=/usr/bin/bettercap-launcher
Restart=always
RestartSec=30

[Install]
WantedBy=multi-user.target
EOF
```
- Generate pwngrid keys
	- `sudo pwngrid -generate -keys /etc/pwnagotchi`
- Setup pwngrid service
```bash
if ! $PWN_GRID
then
    sudo systemctl stop pwngrid-peer.service
    sudo systemctl disable pwngrid-peer.service
    ## disable dependency in bettercap service launch script
    sudo bash -c "sed -i 's/^After=pwngrid.service/#After=pwngrid.service/g' /etc/systemd/system/bettercap.service"
else
    sudo systemctl enable pwngrid-peer.service
fi
```
- Add monstart and monstop files
``` bash
sudo bash -c 'cat > /usr/bin/monstart' << EOF
#!/bin/bash
source /usr/bin/pwnlib
start_monitor_interface
EOF
```

``` bash
sudo bash -c 'cat > /usr/bin/monstop' << EOF
#!/bin/bash
source /usr/bin/pwnlib
stop_monitor_interface
EOF
```
- Setup pwnlib
	- `sudo wget https://raw.githubusercontent.com/evilsocket/pwnagotchi/refs/heads/master/builder/data/usr/bin/pwnlib -O /usr/bin/pwnlib`
	- Edit the file with `sudo nano /usr/bin/pwnlib` and replace this:
``` bash
# starts mon0
start_monitor_interface() {
  iw phy "$(iw phy | head -1 | cut -d" " -f2)" interface add mon0 type monitor && ifconfig mon0 up
}

# stops mon0
stop_monitor_interface() {
  ifconfig mon0 down && iw dev mon0 del
}
```
- With this (where interface names are the ones you found earlier):
```bash
start_monitor_interface() {
  airmon-ng start wlx40a5ef2f05b7
}

stop_monitor_interface() {
  airmon-ng stop wlan1mon
}
```

### Step 3. Installing pwnagotchi
- Install pwnagotchi
	- `git clone https://github.com/jayofelony/pwnagotchi`
	- `cd pwnagotchi`
	- `sudo pip install . --break-system-packages`
- Add pwnagotchi launcher
``` bash
sudo bash -c 'cat > /usr/bin/pwnagotchi-launcher' << EOF
#!/usr/bin/env bash
source /usr/bin/pwnlib

# we need to decrypt something
if is_crypted_mode; then
  while ! is_decrypted; do
    echo "Waiting for decryption..."
    sleep 1
  done
fi

# blink 10 times to signal ready state
blink_led 10 &

if is_auto_mode; then
  /usr/local/bin/pwnagotchi
else
  /usr/local/bin/pwnagotchi --manual
fi
EOF
```
- Add pwnagotchi service
``` bash
sudo bash -c 'cat > /etc/systemd/system/pwnagotchi.service' << EOF
[Unit]
Description=pwnagotchi Deep Reinforcement Learning instrumenting bettercap for WiFI pwning.
Documentation=https://pwnagotchi.ai
Wants=network.target
After=pwngrid-peer.service

[Service]
Type=simple
WorkingDirectory=/tmp
PermissionsStartOnly=true
ExecStart=/usr/bin/pwnagotchi-launcher
Restart=always
RestartSec=30
TasksMax=infinity
LimitNPROC=infinity
StandardOutput=null
StandardError=null

[Install]
WantedBy=multi-user.target
EOF
```
- Make a config
	- `sudo cp /usr/local/lib/python3.11/dist-packages/pwnagotchi/defaults.toml /etc/pwnagotchi/config.toml`
	- Edit the config using `sudo nano /etc/pwnagotchi/config.toml` and replace wlan0mon in `iface = "wlan0mon"` with your mon interface
- **If you have a non broadcom driver, for example mediatek/realtek, you need to disable fix_services plugin, otherwise your system will crash and reboot when pwnagotchi starts**
	- `sudo pwnagotchi plugins disable fix_services`
### Step 4. Post install fixes
- Create bettercap services
	-  Replace wlan1mon with your mon interface
```bash
sudo bash -c 'cat > /usr/bin/bettercap-launcher' << EOF
#!/usr/bin/env bash
/usr/bin/monstart
if [[ \$(ifconfig | grep usb0 | grep RUNNING) ]] || [[ \$(cat /sys/class/net/eth0/carrier) ]]; then
  # if override file exists, go into auto mode
  if [ -f /root/.pwnagotchi-auto ]; then
    /usr/bin/bettercap -no-colors -caplet pwnagotchi-auto -iface wlan1mon
  else
    /usr/bin/bettercap -no-colors -caplet pwnagotchi-manual -iface wlan1mon
  fi
else
  /usr/bin/bettercap -no-colors -caplet pwnagotchi-auto -iface wlan1mon
fi
EOF
```

```bash
sudo chmod u+x /usr/bin/bettercap-launcher
```
- Create pwngrid service
	- Replace wlan1mon with your mon interface
```bash
sudo bash -c 'cat > /etc/systemd/system/pwngrid-peer.service' << EOF
[Unit]
Description=pwngrid peer service.
Documentation=https://pwnagotchi.ai
Wants=network.target

[Service]
Type=simple
PermissionsStartOnly=true
ExecStart=/usr/bin/pwngrid -keys /etc/pwnagotchi -address 127.0.0.1:8666 -client-token /root/.api-enrollment.json -wait -log /var/log/pwngrid-peer.log -iface wlan1mon
Restart=always
RestartSec=30

[Install]
WantedBy=multi-user.target
EOF
```
- Fix file permissions
``` bash
sudo chmod 755 /usr/bin/bettercap
sudo chown root:root /usr/bin/bettercap
sudo chmod 755 /usr/bin/bettercap-launcher
sudo chmod 755 /usr/bin/pwngrid
sudo chown root:root /usr/bin/pwngrid
sudo chmod 755 /usr/local/bin/pwnagotchi
sudo chown root:root /usr/local/bin/pwnagotchi
sudo chmod 711 /usr/bin/pwnagotchi-launcher
sudo chmod +x /usr/bin/monstart
sudo chmod +x /usr/bin/monstop
sudo chmod +x /usr/bin/pwnlib
sudo chmod +x /etc/systemd/system/pwnagotchi.service
sudo chmod +x /etc/systemd/system/pwngrid-peer.service
```
### Step 5. Bring pwnagotchi to life!
- `sudo systemctl enable --now bettercap pwngrid-peer pwnagotchi`
- Some tips:
	- If using external wifi adapter, use your built in wifi adapter as hidden hotspot, so you can connect to it and view the stats
	- Don't forget to whitelist it in pwnagotchi