# Using the O.MG Cable 
To use the O.MG Cable: 
1. Flash with the latest stable firmware
1. Connect to the Web UI
1. Once in the Web UI, look at the Help menu for details on payload syntax. Also, see the example payloads (under the Load menu) for more ideas.
1. Read the Troubleshooting & Support section if you run into issues. 

# To flash the O.MG Cable 
1. Plug in the programmer to computer
2. Plug in the cable to programmer
3. Run one of the flashers and follow the menu to build a new firmware with your chosen wifi settings
- - **flash_[linux/OSX/win64.exe]** - These are premade binaries for convenience. Some systems have issues running these and will need to use the python based flasher instead.
- - - for linux & osx, make sure you set the file as executable. ex: `chmod +x flash_osx` before you run it.
- - **flash.py** - This is the "official" flashing utility. Run: `python3 ./flash.py` or `sudo python3 ./flash.py`
- - **flash_alternative.py** - same as flash.py but does not auto-install python packages for you
4. Pay attention to the dialog, you might have to install a [driver](https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers) for the programmer!
6. When flashing has finished, unplug the cable from the programmer and plug the cable directly into a USB port.
7. Wait a bit for all of the services to start up (usually 60 seconds is plenty, depending on your network config). Waiting is most important directly after flashing the cable. Things move faster after that. 

# Connect to the O.MG Cable Web UI
- **If in Station mode**, the O.MG Cable connects as a client and will be available via http://whatever-IP-your-network-assigns-the-cable or http://OMG_LASTSIXOFMACID.local. (ex: http://OMG_D1361A.local) The exact functionalities will be limited by your network config. But, surely you know how to find a new device that just joined your own network... right?! :)
- **If in Access Point mode**, you can connect to the SSID you specified and the cable will be accessible via http://192.168.4.1 
- **TIPS**: The cable goes radio silent during payload execution. The Web UI will automatically reestablish connection for you, but **it is up to you to make sure your network configuration does the same**. For field use, this likely isn't an issue. However, if you are doing rapid development & testing of payloads and your cable is set in AP mode, you will want to make sure your device is setup to automatically reconnect to the AP. However, rapid development & testing will work much more smoothly if the cable is configured in Station mode (as a client on an existing network). Most phones can be configured as a wifi hotspot, which is a convenient way to run the cable in Station mode. **Field use bonus: Station mode does not broadcast an SSID from the cable.**

# Troubleshooting & Support 
### Basic Flasher Troubleshooting 
- If you have issues with any of the flashers, make sure you are running a current OS and have followed any of the dialog presented by the flasher. 
- The flasher script requires that you have python 3.7 or higher & with the pyserial module installed. To install pyserial use `python3 -m pip install pyserial`
- There are os specific compiled binary flashers for OS X/Linux/Windows. Again, these are for convenience and may not work on your exact OS environment. The python flasher has wider support for different operating systems. 
- If the programmer is not detected, you may need to install the drivers for CP210X USB bridge: https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers
### Advanced Flasher Troubleshooting 
- Inside the scripts folder is an esptool.py file. You can run this file directly to do some important debugging: 
- - Example on linux: `./esptool.py -b 115200 --port /dev/tty.USB0 chip_id`
- - - If you get a traceback containing a `could not open port` error, then the programmer is not seen. Is the programmer plugged in? Is the programmer being detected by your OS? (you may need to install the driver). Is /dev/tty.USB0 the correct device being assigned to the programmer? (change the port definition in your esptool.py command and run it again)
- - - If you see `Connecting........_____....._____....._____` then it means that your programmer is successfully setup and there is a problem with communications between the programmer and the cable. Unplug the programmer and plug it back in. The O.MG Cable needs to be reset after each flash routine. If you are still having issues, join the support channel!
- - - If you see some text that shows you the MAC address of the cable: congrats, everything is working! If you still have issues with flash.py, its probably just your python environment causing issues. Make sure you have 3.7 or higher. Most python issue can be solved by putting the error into google. 
### Support
- If you have read all of the above and require support, please join the community slack channel [here](https://join.slack.com/t/o-mg/shared_invite/enQtODkzMTM5NzE1ODE0LTY1ZTNhOWRjNGFlNWQ1MmIxYzhhOTUzMzE2ODQwMGNhMDEzMjJjNzQ0MDYyZTQ5YTE5YzM3YTE2NjQ0NGViOWQ).