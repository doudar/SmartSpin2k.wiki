<img src="https://raw.githubusercontent.com/doudar/SmartSpin2k/develop/Pictures/ss2k_wiki_banner.png" alt="ss2k banner">

# How do I load the software on the ESP32?

This guide will walk you through how to flash your SmartSpin2K and how to apply firmware updates manually.  The flashing instructions will help you get started for a new build, or in case you're troubleshooting something and want to completely reset your device.  Manual updates can be applied using your browser - this is used for flashing test builds that have not been released through the Over The Air update service.

Instructions for compiling through your [IDE are below](#if-you-are-a-developer)

# Flashing as a User
We have tried to make these instructions accessible and approachable for most levels of technical comfort

## You will need:
* ~1mm diameter poker (a needle or safety pin works great)
* Micro USB cable
* Drivers for flashing the microcontroller.  Instructions to verify if you need drivers and links to install the latest are provided by [Espressif](https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers).  You will most likely need the CP210X driver in the link provided.
* [SmartSpin2K Flasher](https://github.com/SmartSpin2K/SmartSpin2kFlasher/releases/)
* [The latest SmartSpin2K firmware](https://github.com/doudar/SmartSpin2k/releases/tag/1.12.30) - you need firmware.bin

## Enter flashing mode
* Connect a Micro USB cable to your computer - do not plug it into the SmartSpin2K yet
* There's a pair of holes next to the arm and USB port.  You'll want to access the one on the left of the when you're looking at the back of the device as pictured below.  Stick it in, make sure you can press the button (you'll feel the click).  Leave this in place for the next step.  If you don't have a small enough tool, you will need to disassemble your SmartSpin2K to gain access to the PCB - instructions This is outside the scope of this article.

<img src="https://raw.githubusercontent.com/doudar/SmartSpin2k/wiki-updates/Pictures/ss2k-boot-button.jpg" width=25% height=25% />

* While pressing the button described above, insert the USB cable into the SmartSpin2K.  You can release the button after a second or two.

## Flashing the SmartSpin2K firmware
* Start SmartSpin2KFlasher.exe

![](https://raw.githubusercontent.com/doudar/SmartSpin2k/wiki-updates/Pictures/flasher.png)

* Click the serial port  dropdown and select your SmartSpin2K - it will appear as COM# (the number may vary)

![](https://raw.githubusercontent.com/doudar/SmartSpin2k/wiki-updates/Pictures/flasher-serial.png)

* Click Browse and find your firmware.bin file from above
* Click Flash ESP
* The ESP32 Microcontroller will be flashed with the firmware and the logger will immediately start showing data if flashing was successful:

![](https://raw.githubusercontent.com/doudar/SmartSpin2k/wiki-updates/Pictures/flasher_success.png)

* You can now continue to [configure your SmartSpin2K](https://github.com/doudar/SmartSpin2k/wiki/Initial-Set-Up)

# If you are a developer: 
1. Install Microsoft Visual Code. https://code.visualstudio.com/
2. Install PlatformIO into Visual Code. https://platformio.org/platformio-ide
3. Open this project in PlatformIO.  
4. Compile the project and upload to an ESP32