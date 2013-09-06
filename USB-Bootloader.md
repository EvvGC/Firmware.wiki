**Caution! This page is under construction!**

To have your board fully USB functional, a few steps must be completed. The initial steps (to be done **ONCE** only) are:
* Flashing the board with USB Bootloader
* Installing bootloader drivers
* Installing virtual com port drivers

After that you will be able to flash firmware with a simple single command.


## Installing USB Bootloader
Download this BIN file (LINK to be provided!) and flash it to your evvgc board via UART1. Do not connect IMU nor USB yet.
**DO NOT CONNECT LIPO**, or you will damage your board!

Once you flash the bootloader and restart your board, the main led should blink at a constant rate (about 10 times per second). If it doesn't it means your board isn't properly flashed.

## Bootloader drivers
The easiest method for Windows users is:
* Go to http://zadig.akeo.ie/ and download Zadig
* Run it
* Make sure your evvgc board is powered off and everything is unplugged, then plug in USB cable and connect it to your PC
* **For evvgc 1.2 board only** - connect external 3.3v power supply so the board can power up
* Under Zadig, you should see a new device listed. Make sure it is selected and click on "Install driver" button. This should install the WinUSB driver from Zadig.
* After installation is complete close Zadig, unplug your board from USB, unplug external 3.3v power (1.2 board only)
* Plug USB cable again (and external 3.3v power for v1.2 boards)
* Make sure Windows Device Manager detected the device properly - it should be listed under "Universal Serial Bus Devices" with the device name "Maple 003". If it's not, repeat the procedure.

## Virtual Com Port (VCP) Drivers
With your controller not connected to your PC, Go to http://www.st.com/web/en/catalog/tools/FM147/CL1794/SC961/SS1533/PF257938?s_searchtype=keyword, download and install the driver

## Firmware building and flashing
While being at setup/ project directory, issue the following command:

`flashDFUSe.bat STM32Gimbal.USB.bin`

where STM32Gimbal.USB.bin is the firmware file name, built via eclipse or downloaded

