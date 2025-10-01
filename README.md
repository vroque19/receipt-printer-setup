# How to setup POS80 Printer on Raspberry Pi 

## Overview
This gives a brief Overview of how to configure a Raspberry Pi 4+ to communicate with the <u>NetumScan POS80 printer </u>*specifically* (not tested on other printers). The drivers from the NETUM website are shipped to run on Windows x86, *not* Linux Ubuntu, so we have to do some work to fix that. With a lot of debugging, we were finally able to find a workaround for this :) Following the steps below should allow you to get a basic setup for you to do what you wish with a Raspberry Pi and a POS receipt Printer.

# Prerequisites for this setup
- raspberry pi using tailscale
- wsl
- unrar
# Steps to get RPi ready to make a printer device
1. Download the NETUM POS80 drivers on RPi [here](https://www.netum.net/pages/software-drivers)
`wget https://www.cnfujun.com/en/init.php/index/down?id=33`
- The package should be named **'down?id=33'**. We want to unzip this package, so we need to call `unrar x 'down?id=33'`
2. `cd '80MM Thermal Printer Driver & Tools'/'Printer Driver/Linux Driver'/linux64bit/` to find the installer
3. `sudo chmod +x install* && ./install80` to change permissions and run the installer
4. `-L 8000:localhost:631` on **WSL** to port forward the POS GUI running on the Raspberry Pi to system machine
5. We need a filter and ppd file, so `git clone https://github.com/klirichek/zj-58.git`
6. `cd zj-58/ && sudo apt install build-essential cmake libcups2-dev libcupsimage2-dev`
7. `cd install && cmake -DCMAKE_BUILD_TYPE=Debug`
8. `cmake --build .` should output a *rastertozj*
9. `sudo cp rastertozj /usr/lib/cups/filter/rastertozj` to replace NETUM's x86 filter
10. `sudo cp ppd/pos80.ppd /usr/share/cups/model/POS80.ppd`
AND WE SHOULD BE GOOD TO MAKE A PRINTER finally


## Printer Commands
To create a printer we need to set it's .pdd and ipp, as well as allow it to accept incoming jobs with `sudo lpadmin -p my-pos -E -P /usr/share/cups/model/zjiang/POS80.ppd -v usb://STMicroelectronics/POS80%20Printer%20USB%20%20%20%20%20%20%20?serial=Printer`

- it is a good idea to verify your printer through the forwarded port with the POS GUI.

