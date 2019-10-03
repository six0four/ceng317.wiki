# Getting Started with STM32F103C8T6 and ST LINK V2 
based on [https://github.com/stm32duino/wiki/wiki/Getting-Started](https://github.com/stm32duino/wiki/wiki/Getting-Started)   
If you have the two items pictured below and are working on a lab computer, proceed with the 3 steps of:
1. [Adding STM32 board support to the Arduino.cc IDE](#adding-stm32-board-support-to-the-arduino.cc-ide),    
2. [Installing STM32 and STM32duino drivers](#installing-stm32-and-stm32duino-drivers); and,   
3. [Uploading the blink code](#uploading-the-blink-code).
![The blue pill and associated clones](https://raw.githubusercontent.com/six0four/ceng317/master/images/stm32f103c8t6.jpg)

# Adding STM32 board support to Arduino the Arduino.cc IDE

1. Version 1.6.9 of [Arduino software (IDE)](https://www.arduino.cc/en/Main/Software) is already downloaded and installed in the lab.
([Windows](https://www.arduino.cc/en/Guide/Windows), [Linux](https://www.arduino.cc/en/Guide/linux) or [Mac](https://www.arduino.cc/en/Guide/MacOSX) instructions)

2. Launch Arduino.cc IDE. If the Windows Security Alert dialog pops up, you may cancel it.

[[img/WindowsSecurityAlert.png|alt=Preferences]]

3. Click on "**File**" menu and then "**Preferences**".

4. The "**Preferences**" dialog will open, then add the following link to the "*Additional Boards Managers URLs*" field:

[http://dan.drown.org/stm32duino/package_STM32duino_index.json](http://dan.drown.org/stm32duino/package_STM32duino_index.json)

[[img/BoardDanjson.png|alt=Preferences]]

([alternate preferences approach - VERSION 1.5.0](https://github.com/stm32duino/BoardManagerFiles/raw/master/STM32/package_stm_index.json))

5. Click "**Ok**"

6. Click on "**Tools**" menu and then "**Boards > Boards Manager**"

[[img/menu_bm.png|alt="BoardsManager Menu"]]

7. The board manager will open and you will see a list of installed and available boards. 

8. Select "**Contributed**" type.

9. Scroll down and select the "**STM32F1xx**" and click on install (takes some time, use this time to [install the STM32 and STM32duino drivers](#installing-stm32-and-stm32duino-drivers) and then return to continue here).

[[img/ContributedSTM32F1xx.png|alt="BoardsManager dialog"]]

10. After installation is complete an "*INSTALLED*" tag appears next to the core name. 

11. You can close the Board Manager.

12. Now you can find the STM32 boards package in the "**Board**" menu. Select the desired boards series:

[[img/BoardsSTM32F1xx.png|alt="Boards list"]]

13. Select Tools -> Upload methods -> STLink
Depending of the board, several upload methods could be proposed, thanks the "**Tools > Upload Method**" menu.

[[/img/UploadMethod.png|alt="Upload Method"]]

# Installing STM32 and STM32duino drivers

1. For the [STLink Utility](https://www.st.com/content/st_com/en/products/development-tools/software-development-tools/stm32-software-development-tools/stm32-programmers/stsw-link004.html) and the [STLink Driver](https://www.st.com/content/st_com/en/products/development-tools/software-development-tools/stm32-software-development-tools/stm32-utilities/stsw-link009.html) you will need to create a free account to download and install them. Do so as long as you find the license agreements, etc. acceptable.
[[img/CreateAccount.png|alt="Drivers Dialog"]]
2. Install the STM32 ST-LINK Utility via STM32 ST-LINK Utility v4.2.0 setup.exe and click on Next >   
[[img/WelcomeWizard.png|alt="Drivers Dialog"]]
3. Select Yes as long as you find the license agreements, etc. acceptable.
[[img/LicenseWizard.png|alt="Drivers Dialog"]]
4. Confirm the Destination Location Next >
[[img/LocationWizard.png|alt="Drivers Dialog"]]
5. Click on Finish:   
[[img/InstallShieldComplete.png|alt="Drivers Dialog"]]
6. Proceed with the device driver installation Next >   
[[img/DeviceDriverWelcome.png|alt="Drivers Dialog"]]
7. Confirm that you would like to install the device software:   
[[img/WindowsSecuritySTM.png|alt="Drivers Dialog"]]
8. Click on Finish:   
[[img/DeviceDriverComplete.png|alt="Drivers Dialog"]]
9. For the driver notice that the readme.txt says "To install the driver, run stlink_winusb_install.bat in administrator mode, before connecting any ST-Link to the PC." So run the stlink_winusb_install batch file:   
[[img/InstallSTlink.png|alt="Drivers Dialog"]]
10. Proceed with the device driver installation Next >   
[[img/DeviceDriverWelcome.png|alt="Drivers Dialog"]]
11. Confirm that you would like to install the device software:   
[[img/WindowsSecurityUSB.png|alt="Drivers Dialog"]]
12. Click on Finish:   
[[img/DeviceDriverComplete.png|alt="Drivers Dialog"]]
13. Download the [STM32duino drivers](https://github.com/rogerclarkmelbourne/Arduino_STM32/):   
[[img/DriversDownload.png|alt="Drivers Dialog"]]
14. Extract the download:   
[[img/ExtractDownload.png|alt="Drivers Dialog"]]
15. Keep the download:   
[[img/KeepDownload.png|alt="Drivers Dialog"]]
16. Install the drivers:   
[[img/InstallDrivers.png|alt="Drivers Dialog"]]
17. Press any key to continue . . .    
[[img/DFUdriver.png|alt="Drivers Dialog"]]
18. Install the COM driver:   
[[img/InstallCOMDrivers.png|alt="Drivers Dialog"]]
19. Press any key to continue . . .    
[[img/STMdriver.png|alt="Drivers Dialog"]]

# Uploading the blink code 
1. Connect the ST LINK V2 or similar to the board (note that the pinouts on clones are not all the same). Then plug the ST LINK V2 or similar into the computer. 
![The blue pill and associated clones](https://raw.githubusercontent.com/six0four/ceng317/master/images/stm32f103c8t6.jpg)
2. Select the blink example:   
[[img/SelectBlinkExample.png|alt="Blink int led=PC13"]]   
3. It will likely appear with code to blink pin 13:
[[img/13noPC.png|alt="Blink int led=PC13"]]   
4. We need to specify that it is on Port C by adding PC in front of the 13:
[[img/AddPCto13.png|alt="Blink int led=PC13"]]    
5. Click on upload:   
[[img/Upload.png|alt="Blink int led=PC13"]]   
6. If sucessfully uploaded the application should start and the green LED should blink at the rate controlled by the code.   
[[img/blinkpc13uploaded.png|alt="Blink int led=PC13"]]  

# Future work:
Both BOOT jumpers are on the 0 side (versus 1).   
[On very rare occasions uploading fails. In this situation I have to move BOOT0 jumper to 1 and upload the sketch. Binaries do not run when BOOT0 is set to 1 therefore I move it back. There are also very rare occasions when blue pill does not reset after upload. I have to push the reset button.](https://www.onetransistor.eu/2017/11/stm32-bluepill-arduino-ide.html)    
[Oscilloscope](img/PWM_Freq.png)   
[Firmata](img/SelectSpecificExample.png)   
To upload through SWD (STLink), Serial or DFU, [STM32CubeProgrammer](https://www.st.com/en/development-tools/stm32cubeprog.html), ST-LINK Utility, or alternate and command line interface need to be installed. See [Upload methods](https://github.com/stm32duino/wiki/wiki/Upload-methods#stm32cubeprogrammer).

