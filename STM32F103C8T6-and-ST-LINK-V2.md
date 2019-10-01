# Getting Started with STM32F103C8T6 and ST LINK V2 
based on [https://github.com/stm32duino/wiki/wiki/Getting-Started](https://github.com/stm32duino/wiki/wiki/Getting-Started)
![The blue pill and associated clones](https://raw.githubusercontent.com/six0four/ceng317/master/images/stm32f103c8t6.jpg)

# Install Arduino.cc IDE
Download and install [Arduino software (IDE)](https://www.arduino.cc/en/Main/Software) for the required OS.
Version 1.6.9 is already installed in the lab.
([Windows](https://www.arduino.cc/en/Guide/Windows), [Linux](https://www.arduino.cc/en/Guide/linux) or [Mac](https://www.arduino.cc/en/Guide/MacOSX) instructions)

# Add STM32 boards support to Arduino
This is the needed step to get STM32 targets added to Arduino.
So carefully follow the following steps.

## Installing STM32 Cores

1- Launch Arduino.cc IDE. If the Windows Security Alert dialog pops up, you may cancel it.

[[img/WindowsSecurityAlert.png|alt=Preferences]]

Click on "**File**" menu and then "**Preferences**".
The "**Preferences**" dialog will open, then add the following link to the "*Additional Boards Managers URLs*" field:

[http://dan.drown.org/stm32duino/package_STM32duino_index.json](http://dan.drown.org/stm32duino/package_STM32duino_index.json)


[[img/BoardDanjson.png|alt=Preferences]]

([alternate preferences approach - VERSION 1.5.0](https://github.com/stm32duino/BoardManagerFiles/raw/master/STM32/package_stm_index.json))


Click "**Ok**"

2- Click on "**Tools**" menu and then "**Boards > Boards Manager**"

[[img/menu_bm.png|alt="BoardsManager Menu"]]

The board manager will open and you will see a list of installed and available boards. 

Select "**Contributed**" type.

Scroll down and select the "**STM32F1xx**" and click on install (takes some time).

[[img/ContributedSTM32F1xx.png|alt="BoardsManager dialog"]]

After installation is complete an "*INSTALLED*" tag appears next to the core name. 

You can close the Board Manager.

Now you can find the STM32 boards package in the "**Board**" menu. Select the desired boards series:

[[img/BoardsSTM32F1xx.png|alt="Boards list"]]

## Driver and utility
For the [STLink Utility](https://www.st.com/content/st_com/en/products/development-tools/software-development-tools/stm32-software-development-tools/stm32-programmers/stsw-link004.html) and the [STLink Driver](https://www.st.com/content/st_com/en/products/development-tools/software-development-tools/stm32-software-development-tools/stm32-utilities/stsw-link009.html) you will need to create a free account to download and install them. Do so as long as you find the license agreements, etc. acceptable. For the driver notice that the readme.txt says "To install the driver, run stlink_winusb_install.bat in administrator mode, before connecting any ST-Link to the PC."

# Configuring IDE 
Connect the ST LINK V2 or similar to the board (note that the pinouts on clones are not all the same).
![The blue pill and associated clones](https://raw.githubusercontent.com/six0four/ceng317/master/images/stm32f103c8t6.jpg)
Plug the ST LINK V2 or similar into the computer and select Tools -> Upload methods
Depending of the board, several upload methods could be proposed, thanks the "**Tools > Upload Method**" menu.

[[/img/UploadMethod.png|alt="Upload Method"]]

# Examples
Select the blink example   
[[img/SelectBlinkExample.png|alt="Blink int led=PC13"]]   
[[img/blinkbuiltin.png|alt="Blink int led=PC13"]]   
Add int led=PC13; and change LED_BUILTIN to led:   
[[img/blinkpc13.png|alt="Blink int led=PC13"]]    
Upload   
[[img/Upload.png|alt="Blink int led=PC13"]]   
[[img/blinkpc13uploaded.png|alt="Blink int led=PC13"]]  

# Future work:
Need to run
https://github.com/rogerclarkmelbourne/Arduino_STM32/blob/master/drivers/win/install_STM_COM_drivers.bat
Both BOOT jumpers are on the 0 side (versus 1)
[On very rare occasions uploading fails. In this situation I have to move BOOT0 jumper to 1 and upload the sketch. Binaries do not run when BOOT0 is set to 1 therefore I move it back. There are also very rare occasions when blue pill does not reset after upload. I have to push the reset button.](https://www.onetransistor.eu/2017/11/stm32-bluepill-arduino-ide.html)    
[Oscilloscope](img/PWM_Freq.png)   
[Firmata](img/SelectSpecificExample.png)   
To upload through SWD (STLink), Serial or DFU, [STM32CubeProgrammer](https://www.st.com/en/development-tools/stm32cubeprog.html), ST-LINK Utility, or alternate and command line interface need to be installed. See [Upload methods](https://github.com/stm32duino/wiki/wiki/Upload-methods#stm32cubeprogrammer).

