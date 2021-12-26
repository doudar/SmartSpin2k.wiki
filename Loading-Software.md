<img src="https://raw.githubusercontent.com/doudar/SmartSpin2k/develop/Pictures/ss2k_wiki_banner.png" alt="ss2k banner">

#### How do I load the software on the ESP32?

#### If you aren't a software developer:
1. Download https://github.com/doudar/SmartSpin2k/releases/download/0.1.1.11/firmware.bin
2. Download the SmartSpin2K flash tool https://github.com/SmartSpin2K/SmartSpin2kFlasher/releases/
3. Plug in your ESP32, open the SmartSpin2K flash tool and flash the firmware.bin.
4. Connect to the new wireless network SmartSpin2K (password is password) and enter your home network information, then the ESP32 will finish the installation automatically. 

#### If you are a developer: 
1. Install Microsoft Visual Code. https://code.visualstudio.com/
2. Install PlatformIO into Visual Code. https://platformio.org/platformio-ide
3. Open this project in PlatformIO.  
4. Compile the project and upload to an ESP32