<img src="https://raw.githubusercontent.com/doudar/SmartSpin2k/develop/Pictures/ss2k_wiki_banner.png" alt="ss2k banner">

#### How to build the SS2K

 -For Building Rev 3 (the newest) check out [BUILDING REV3.](https://github.com/doudar/SmartSpin2k/blob/develop/SS2kR3BuildingInstructions.pdf)

-The videos in this Wiki are for the version 1.0. But there's good news! Version 2.0 isn't much different (to build). For the 2.0 build changes, follow all of the wiring, PCB and shifter builds below and then go to the [version 2.0 changes page](https://github.com/doudar/SmartSpin2k/wiki/Version-2.0-Assembly-Differences:)_
 
Check out the link to obtain a [PCB from PCBWay](https://www.pcbway.com/project/shareproject/SmartSpin2k_PCB.html) and follow the instructions from Anthony in this video.

[![Watch the video](https://github.com/doudar/SmartSpin2k/blob/51db8bf0e75212a260a602b18d2bfabbc0e16146/Pictures/PCB%20Build.png)](https://www.youtube.com/watch?v=0vqzwOFnhxg)

 If you are working on a build without the PCB, check out this video from yours truly with a guide on building without the PCB.

[![Watch the video](https://github.com/doudar/SmartSpin2k/blob/51db8bf0e75212a260a602b18d2bfabbc0e16146/Pictures/NonPCB%20Build%20Guide.png)](https://www.youtube.com/watch?v=-ec2tOkglAM)

The PCB makes the build much simpler, either way you’re going to want a set of DuPont crimpers with a set of connectors, plenty of low voltage wiring, flux, solder, a soldering iron, and all of the 3D printed parts. A hot glue gun is helpful for a few strengthening sections.

Here is a video detailing how to build the wiring harness for the internal shifter cable.

[![Watch the video](https://github.com/doudar/SmartSpin2k/blob/51db8bf0e75212a260a602b18d2bfabbc0e16146/Pictures/Shift_Wiring.png)](https://www.youtube.com/watch?v=SHUj3mIhuro)

Follow along on this video to shorten the internal stepper motor cable, and learn how to build your own DuPont style connectors.

[![Watch the video](https://github.com/doudar/SmartSpin2k/blob/f90c91c68eecc2985b8614f89dc7cba3c4c78e3a/Pictures/StepperCable.png)](https://www.youtube.com/watch?v=d8sOQqbSALY)

In this video you can see the best technique to build up your external shifter buttons.

[![Watch the video](https://github.com/doudar/SmartSpin2k/blob/f90c91c68eecc2985b8614f89dc7cba3c4c78e3a/Pictures/ShifterAssemble.png)](https://www.youtube.com/watch?v=jm69MVKjAxE)

#### Esp32 Connection Diagram
<img src="https://raw.githubusercontent.com/doudar/SmartSpin2k/develop/Pictures/SmartBike2k_Esp32_Connections.png" alt="esp32 connections" style="height: 300px; width: 100"/> 

#### TMC2225 Connection Diagram
<img src="https://raw.githubusercontent.com/doudar/SmartSpin2k/develop/Pictures/SmartSpin2k_TMC_Connections.jpg" alt="esp32 connections" style="height: 200px; width: 100"/> 

Please keep in mind all of the Esp32 pins above are the GPIO reference and not the actual physical pin locations. (look at the silk screen on the devkit).



