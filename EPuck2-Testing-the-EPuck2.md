# Open the Lib folder
<p align="left">
  <img src="https://github.com/EPFL-MICRO-315/TPs-Student/wiki/pictures/testing-epuck2/1.PNG" width="800"/>
  <img src="https://github.com/EPFL-MICRO-315/TPs-Student/wiki/pictures/testing-epuck2/2.PNG" width="800"/>
</p>

# Demo program 1
- open in VSCode EPuck2 the folder under Workplace_EPuck2/Lib
- run the task `Make ST`
  <p align="left">
    <img src="https://github.com/EPFL-MICRO-315/TPs-Student/wiki/pictures/testing-epuck2/3.PNG" width="800"/>
  </p>

- go in the **Run and Debug**
- select `BMP ST launch to main`
  <p align="left">
    <img src="https://github.com/EPFL-MICRO-315/TPs-Student/wiki/pictures/testing-epuck2/4.PNG" width="800"/>
  </p>

- click on `Start Debugging` OR press `F5`
- Press on the right blue arrow continue `|▶` or press `F5` to run the program
- 4 Red LEDs on the EPuck2 robot should now be blinking

# Demo program 2
- run the task `Make e-puck2_main-processor`
  <p align="left">
    <img src="https://github.com/EPFL-MICRO-315/TPs-Student/wiki/pictures/testing-epuck2/5.PNG" width="800"/>
  </p>

- go in the **Run and Debug**
- select `BMP e-puck2_main-processor launch to main`
  <p align="left">
    <img src="https://github.com/EPFL-MICRO-315/TPs-Student/wiki/pictures/testing-epuck2/6.PNG" width="800"/>
  </p>

- make sure the EPuck's selector position is on `8` before to run the program
- then click on `Start Debugging` OR press `F5`
- and press on the right blue arrow continue `|▶` or press `F5` to run the program

- go back to explorer tab and run the task `Run EPuckMonitor`
- connect to the com port corresponding to **`STM32F407`**. Check [here](https://github.com/EPFL-MICRO-315/TPs-Student/wiki/EPuck2-Presenting-the-EPuck2#identify-the-ports)
  
  <p align="left">
    <img src="https://github.com/EPFL-MICRO-315/TPs-Student/wiki/pictures/testing-epuck2/9.PNG" width="800"/>
    <img src="https://github.com/EPFL-MICRO-315/TPs-Student/wiki/pictures/testing-epuck2/8.PNG" width="800"/>
  </p>
- Now you are ready to test all the features of your EPuck2 robot

# Clean libairies
- Once you are done with testing the EPuck2, you must clean the build files
- Run the tasks `Clean e-puck2_main-processor` and `clean ST`
  <p align="left">
    <img src="https://github.com/EPFL-MICRO-315/TPs-Student/wiki/pictures/testing-epuck2/7.PNG" width="800"/>
  </p>