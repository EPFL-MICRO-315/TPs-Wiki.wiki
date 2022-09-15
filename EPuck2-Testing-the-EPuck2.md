# Open the Lib folder
<p align="left">
  <img src="https://github.com/epfl-mobots/MICRO-315-TPs-Student/wiki/pictures/testing-epuck2/1.PNG" width="800"/>
  <img src="https://github.com/epfl-mobots/MICRO-315-TPs-Student/wiki/pictures/testing-epuck2/2.PNG" width="800"/>
</p>

# Demo program 1
- open in VSCode EPuck2 the folder under Workplace_EPuck2/Lib
- run the task `Make ST`
  <p align="left">
    <img src="https://github.com/epfl-mobots/MICRO-315-TPs-Student/wiki/pictures/testing-epuck2/3.PNG" width="800"/>
  </p>

- go in the **Run and Debug**
- select `BMP ST launch to main`
  <p align="left">
    <img src="https://github.com/epfl-mobots/MICRO-315-TPs-Student/wiki/pictures/testing-epuck2/4.PNG" width="800"/>
  </p>

- click on `Start Debugging` OR press `F5`
- Press on the right blue arrow continue `|▶` or press `F5` to run the program
- 4 Red LEDs should now be blinking

# Demo program 2
- run the task `Make e-puck2_main-processor`
  <p align="left">
    <img src="https://github.com/epfl-mobots/MICRO-315-TPs-Student/wiki/pictures/testing-epuck2/5.PNG" width="800"/>
  </p>

- go in the **Run and Debug**
- select `BMP e-puck2_main-processor launch to main`
  <p align="left">
    <img src="https://github.com/epfl-mobots/MICRO-315-TPs-Student/wiki/pictures/testing-epuck2/6.PNG" width="800"/>
  </p>

- click on `Start Debugging` OR press `F5`
- Press on the right blue arrow continue `|▶` or press `F5` to run the program

- Make sure the EPuck's selector position is on `8`
- go back to explorer tab and run the task `Run EPuckMonitor`
- connect to corresponding com port of the serial
  - On MacOS, open a terminal and type `ls /dev/ttyASM*` or `/dev/cu.usbmodemEPUC` and test each com port on epuck monitor until the connection is successful
  - On Windows, launch the `device manager` and search for USB Serial Devices, test each COM port on epuck monitor until the connection is successful
  <p align="left">
    <img src="https://github.com/epfl-mobots/MICRO-315-TPs-Student/wiki/pictures/testing-epuck2/9.PNG" width="800"/>
    <img src="https://github.com/epfl-mobots/MICRO-315-TPs-Student/wiki/pictures/testing-epuck2/8.PNG" width="800"/>
  </p>

# Clean libairies
- Once you are done with testing the EPuck2, you must clean the build files
- Run the tasks `Clean e-puck2_main-processor` and `clean ST`
  <p align="left">
    <img src="https://github.com/epfl-mobots/MICRO-315-TPs-Student/wiki/pictures/testing-epuck2/7.PNG" width="800"/>
  </p>