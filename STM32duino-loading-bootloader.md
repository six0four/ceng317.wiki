# Loading the STM32duino bootloader    
It is possible that your board came with the bootloader installed. If so, go to [STM32duino using bootloader](https://github.com/six0four/ceng317/wiki/STM32duino-using-bootloader). Otherwise, follow the below steps to load it.

# Goal
In most cases, you will be looking to load [generic_boot20_pc13.bin](https://github.com/rogerclarkmelbourne/STM32duino-bootloader/blob/master/binaries/generic_boot20_pc13.bin) on to your board such that afterwards you can use it with just a micro USB cable. Take the opportunity to download it right now.

# Methods
There are a few methods to use a serial debugging connection to upload it, for now (as long as you find the license agreements, etc. acceptable) we will focus on using the STLink/[Upload utility](https://www.st.com/content/st_com/en/products/development-tools/software-development-tools/stm32-software-development-tools/stm32-programmers/stsw-link004.html)/[STLink Driver](https://www.st.com/content/st_com/en/products/development-tools/software-development-tools/stm32-software-development-tools/stm32-utilities/stsw-link009.html). Just note that as per [this post](https://www.onetransistor.eu/2017/11/stm32-bluepill-arduino-ide.html) that although if you prefer to use the micro USB port to upload software to board installing the bootloader is the way to go but it is not as reliable as using, say, a programmer.

# Download and install the STM32 ST-LINK Utility
Download the [STM32 ST-LINK Utility](https://www.st.com/content/st_com/en/products/development-tools/software-development-tools/stm32-software-development-tools/stm32-programmers/stsw-link004.html) you will need to create an st.com account. Run/install STM32 ST-LINK Utility v4.2.0 setup.exe
[[img/DeviceDriverInstallationWizard.png|alt=DialogBox]]
[[img/WindowsSecurity.png|alt=DialogBox]]
[[img/DeviceDriverInstallationReady.png|alt=DialogBox]]
# Run the STM32 ST-LINK Utility
Select File -> Open   
[[img/STM-LINKOpenfile.png|alt=DialogBox]]
Open generic_boot20_pc13.bin   
[[img/STM-LINKOpened.png|alt=DialogBox]]
Connect the ST LINK V2 or similar to the board (note that the pinouts on clones are not all the same).
![The blue pill and associated clones](https://raw.githubusercontent.com/six0four/ceng317/master/images/stm32f103c8t6.jpg)
Plug the ST LINK V2 or similar into the computer and select Target -> Program & Verify
[[img/STM-LINKProgram.png|alt=DialogBox]]
Select Start:
[[img/STM-LINKStart.png|alt=DialogBox]]
[[img/STM-LINKChecksum.png|alt=DialogBox]]
Click on disconnect:
[[img/STM-LINKDisconnect.png|alt=DialogBox]]
Eject the USB device.
[[img/STM-LINKEject.png|alt=DialogBox]]
Disconnect the ST LINK V2 or similar from the computer.
Continue at [STM32duino using bootloader](https://github.com/six0four/ceng317/wiki/STM32duino-using-bootloader).