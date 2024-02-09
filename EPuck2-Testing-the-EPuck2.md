`⚠ wiki page used in TP Intro`

# Introduction

You will find in this section the necessary to be able to test your robot and the work environment.

Here are the various points concerning this subject:
1. [Test Environment](#test-environment)
2. [Demo program with ST Library](#demo-program-1)
3. [Demo program with e-puck2_main-processor Library](#demo-program-2) communicating with `EPuckMonitor` application on the computer
4. [DFU programming of F407](#dfu-programming-of-f407)

# Test Environment
Use the test environment in order to test your robot and the Library properly without being dependent or impacted by your code. The reference softwares and the tasks to perform these tests are in the `Lib` folder.

- run `VSCode_EPuck2` application
- open the folder `Lib`located in `Workplace_EPuck2`
>👉 Reminder: The Library folder MUST be named `Lib`

<p align="left">
  <img src="pictures/testing-epuck2/1.PNG" width="800"/>
  <img src="pictures/testing-epuck2/2.PNG" width="800"/>
</p>

At that point, you should make sure that the serial port for debugging is correctly set in the `.vscode/settings.json`. Follow the instructions of the page [Identify the ports](EPuck2-Communicating-with-the-EPuck2#identify-the-ports).

# Demo program 1
This program allows to test the `ST libary`

- in the group `Project ST` run the task `Make`
  <p align="left">
    <img src="pictures/testing-epuck2/3.PNG" width="800"/>
  </p>

- go in the **Run and Debug** tab
- select `BMP ST launch to main` in the launch configuration choice box
  <p align="left">
    <img src="pictures/testing-epuck2/4.PNG" width="800"/>
  </p>

- launch the selected configuration by pressing `Start Debugging` (the green ▷) OR press `F5`  
- run the program by pressing `Continue` (the blue `|▶`) OR press `F5`
- 4 Red LEDs on the EPuck2 robot should now be blinking

# Demo program 2
This program allows to test the `e-puck2_main-processor` library
- in the group `Project e-puck2_main-processor` run the task `Make`
  <p align="left">
    <img src="pictures/testing-epuck2/5.PNG" width="800"/>
  </p>

- go in the `Run and Debug` tab
- select `BMP e-puck2_main-processor launch to main` in the launch configuration choice box
  <p align="left">
    <img src="pictures/testing-epuck2/6.PNG" width="800"/>
  </p>

- make sure the EPuck's selector position is on `8` before to run the program
  <p align="center">
    <img src="pictures/testing-epuck2/Epuck2-Selector.jpg" width="200"/>
  </p>

- launch the selected configuration by pressing `Start Debugging` (the green ▷) OR press `F5`  
- run the program by pressing `Continue` (the blue `|▶`) OR press `F5`
- go back to `Explorer` tab and run the task `Run EPuckMonitor` from the group `User`
- connect to the right COM port corresponding to **`STM32F407`**
    - for more info, check this page [identify the ports](EPuck2-Communicating-with-the-EPuck2#identify-the-ports)
  <p align="left">
    <img src="pictures/testing-epuck2/9.PNG" width="800"/>
    <img src="pictures/testing-epuck2/8.PNG" width="800"/>
  </p>
- Now you are ready to test all the hardware features of your EPuck2 robot and the `e-puck2_main-processor` library too

# DFU programming of F407
The STM32F407 microcontroller (Later called F407) can be programmed through the programmer as is done in the 2 previous demonstrations; this is normally also the case during all TPs.

However, there are situations where this is not possible and the only alternative is to go through what is called DFU mode or [Device Firmware Upgrade (consult Wikipedia)](https://en.wikipedia.org/wiki/USB#Device_Firmware_Upgrade_mechanism).

This can sometimes happen when the last programmed code is running hazy and the programmer can no longer properly control the F407. In this case the following message is displayed in the DEBUG CONSOLE output:
  <p align="left">
    <img src="pictures/testing-epuck2/AttachingToRemoteTargetFailed.png" width="800"/>
  </p>

and there is an error dialog `Failed to launchGDB: Attaching to Remote target failed`.

If this problem persists after having:
- disconnected robot USB cable
- turns off the robot
- reconnected the USB
- retry to program

then you must:
- robot USB connected with the computer
- turn off the robot
- Press and hold the F407 Bootloader button
- turn on the robot
- you can now release the F407 Bootloader button
- check that there is well a new device named `STM32 Bootloader`
>👉 Reminder: Under Windows this device can need to have his driver adapted. Consult [DFU-util - Adapt the Driver under Windows](Installing-the-IDE-%E2%9D%96-Windows#-dfu-util---adapt-the-driver)

- run the task `DFU EPuck-2-Main_Processor` in the group `User`
  <p align="left">
    <img src="pictures/testing-epuck2/DFU-SuccessfullyDone.png" width="800"/>
  </p>

- verify that the firmware has been successfully downloaded
- power off the robot in order to go out the DFU mode

Now you will be able to reprogram your robot and continue to work.