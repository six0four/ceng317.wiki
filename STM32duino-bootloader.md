# Getting Started with STM32duino bootloader    
It is possible that your board came with the bootloader installed (or that you have used the STLink/[Upload utility](https://www.st.com/content/st_com/en/products/development-tools/software-development-tools/stm32-software-development-tools/stm32-programmers/stsw-link004.html)/[STLink Driver](https://www.st.com/content/st_com/en/products/development-tools/software-development-tools/stm32-software-development-tools/stm32-utilities/stsw-link009.html)  or a serial debugging connection to upload it). In this case you may be able to just use a micro USB cable. [If you don't want to use the programmer all the time and prefer to use the micro USB port to upload software to board, install the bootloader. I found this method not quite reliable](https://www.onetransistor.eu/2017/11/stm32-bluepill-arduino-ide.html)
# Install Arduino.cc IDE
Download and install [Arduino software (IDE)](https://www.arduino.cc/en/Main/Software) for the required OS.
Version 1.6.9 is already installed in the lab.
([Windows](https://www.arduino.cc/en/Guide/Windows), [Linux](https://www.arduino.cc/en/Guide/linux) or [Mac](https://www.arduino.cc/en/Guide/MacOSX) instructions)

# Add STM32 boards support to Arduino
This is the needed step to get STM32 targets added to Arduino.
So carefully follow the following steps.

## Installing STM32 Cores

1- Launch Arduino.cc IDE. Click on "**File**" menu and then "**Preferences**".

[[img/preferences.png|alt=Preferences]]

The "**Preferences**" dialog will open, then add the following link to the "*Additional Boards Managers URLs*" field:

https://github.com/stm32duino/BoardManagerFiles/raw/master/STM32/package_stm_index.json

[alternate](http://dan.drown.org/stm32duino/package_STM32duino_index.json)

Click "**Ok**"

2- Click on "**Tools**" menu and then "**Boards > Boards Manager**"

[[img/menu_bm.png|alt="BoardsManager Menu"]]

The board manager will open and you will see a list of installed and available boards. 

Select "**Contributed**" type.

[[img/boardsmanager.png|alt="BoardsManager dialog"]]

Select the "**STM32 Cores**" and click on install VERSION 1.5.0 (takes some time).

[[img/boardsmanager2.png|alt="BoardsManager dialog"]]

After installation is complete an "*INSTALLED*" tag appears next to the core name. 

You can close the Board Manager.

Now you can find the STM32 boards package in the "**Board**" menu.

[[img/boardslist.png|alt="Boards list"]]

Select the desired boards series: Blue pill

[[img/boardslist2.png|alt="Boards list2"]]

Then you can find the Nucleo-64 boards available in a sub-menu of the "Tools" menu.

## Extra step

To upload through SWD (STLink), Serial or DFU, [STM32CubeProgrammer](https://www.st.com/en/development-tools/stm32cubeprog.html) needs to be installed. See [Upload methods](https://github.com/stm32duino/wiki/wiki/Upload-methods#stm32cubeprogrammer).

## Troubleshooting

If you have any issue to download/use a package, you could [file an issue on Github](https://github.com/stm32duino/BoardManagerFiles/issues/new).

### Proxy
If you have any issue to download a package, ensure to not be behind a proxy.

Else configure the proxy in the Arduino.cc IDE (open the "**Preferences**" dialog and select "**Network**" tab).

# Configuring IDE 
1. Connect a board to the computer USB port. For this example: [Nucleo L476RG](http://www.st.com/en/evaluation-tools/nucleo-l476rg.html)

2. Launch the Arduino software

    [[/img/arduino.png|alt="Arduino icon"]]

3. Select the [Nucleo L476RG](http://www.st.com/en/evaluation-tools/nucleo-l476rg.html) board in two steps:

a. From the "**Tools > Board**" menu, select the STM32 board series: _Nucleo-64_

  [[/img/SelectBoard.png|alt="Board selection"]]

b. Then from the "**Tools > Nucleo 64 boards**" menu, select the [Nucleo L476RG](http://www.st.com/en/evaluation-tools/nucleo-l476rg.html)

  [[/img/SelectBoard2.png|alt="Board selection2"]]

3. Select the serial port from the "**Tools > Port**" menu

    * On Windows, it's often the highest-numbered COM port. In this example, it's _COM5_
    * On Linux, it's something like _/dev/ttyACM0_.
    * On Mac, it's something like _/dev/tty.usbmodem-1511_.

    (Or unplug the board, check the menu, and then plug the board and check what new port appears)

  [[/img/SelectPort.png|alt="Port selection"]]

## Upload methods
Depending of the board, several upload methods could be proposed, thanks the "**Tools > Upload Method**" menu.

See [Upload methods](https://github.com/stm32duino/wiki/wiki/Upload-methods) for more details.

[[/img/UploadMethod.png|alt="Upload Method"]]

# Examples
Need to run
https://github.com/rogerclarkmelbourne/Arduino_STM32/blob/master/drivers/win/install_STM_COM_drivers.bat
Both BOOT jumpers are on the 0 side (versus 1)
[On very rare occasions uploading fails. In this situation I have to move BOOT0 jumper to 1 and upload the sketch. Binaries do not run when BOOT0 is set to 1 therefore I move it back. There are also very rare occasions when blue pill does not reset after upload. I have to push the reset button.](https://www.onetransistor.eu/2017/11/stm32-bluepill-arduino-ide.html)
[Blink int led=PC13](img/SelectBlinkExample.png)   
[Upload](img/Upload.png)   

# Future work:
  
