# Getting Started with STM32duino bootloader    
It is possible that your board came with the bootloader installed (or that you completed [loading the bootloader](https://github.com/six0four/ceng317/wiki/STM32duino-loading-bootloader))

  or a serial debugging connection to upload it). In this case you may be able to just use a micro USB cable. Just note that as per [this post](https://www.onetransistor.eu/2017/11/stm32-bluepill-arduino-ide.html) that although if you prefer to use the micro USB port to upload software to board installing the bootloader is the way to go but it is not as reliable as using, say, a programmer.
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

1. Connect the board to the computer USB port via a micro USB cable. (Be sure not to connect the programmer at the same time to a power source.)

2. Select the serial port from the "**Tools > Port**" menu

    * On Windows, it's often the highest-numbered COM port. In this example, it's _COM3_
    * On Linux, it's something like _/dev/ttyACM0_.
    * On Mac, it's something like _/dev/tty.usbmodem-1511_.

    (Or unplug the board, check the menu, and then plug the board and check what new port appears)

  [[/img/COM3STM32F1xx.png|alt="Port selection"]]

## Upload methods
Depending of the board, several upload methods could be proposed, thanks the "**Tools > Upload Method**" menu.

In this set of instructions we are using the STMduino bootloader.

# Examples
Select the blink example   
[[img/SelectBlinkExample.png|alt="Blink int led=PC13"]]   
[[img/blinkbuiltin.png|alt="Blink int led=PC13"]]   

**Add int led=PC13; and change LED_BUILTIN to led in 3 places:**  
 
[[img/blinkpc13.png|alt="Blink int led=PC13"]]    
Upload   
[[img/Upload.png|alt="Blink int led=PC13"]]   
[[img/blinkpc13uploaded.png|alt="Blink int led=PC13"]]   

# Future work:
Need to download 3 files and then run the second 2 files:
1. https://github.com/rogerclarkmelbourne/Arduino_STM32/blob/master/drivers/win/wdi-simple.exe
2. https://github.com/rogerclarkmelbourne/Arduino_STM32/blob/master/drivers/win/install_drivers.bat
3. https://github.com/rogerclarkmelbourne/Arduino_STM32/blob/master/drivers/win/install_STM_COM_drivers.bat



Both BOOT jumpers are on the 0 side (versus 1)
[On very rare occasions uploading fails. In this situation I have to move BOOT0 jumper to 1 and upload the sketch. Binaries do not run when BOOT0 is set to 1 therefore I move it back. There are also very rare occasions when blue pill does not reset after upload. I have to push the reset button.](https://www.onetransistor.eu/2017/11/stm32-bluepill-arduino-ide.html)
