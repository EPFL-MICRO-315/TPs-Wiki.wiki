# 🔨 Compilation
- Before trying to debug, the code must be compiled into a file executable by the STM32: a file with the extension **.elf**
- To compile, you can either:
  - type `Ctrl` + `Shift` + `P`, then type `run task`, and finally select the `Make` task
  - click on the `Make`task in the **Task Runner** tab under the **Explorer**
    <p float="left">
      <img src="https://github.com/epfl-mobots/MICRO-315-TPs-Student/wiki/pictures/interface_vscode_epuck2/1.PNG" alt="drawing" width="800"/>
    </p>
  - ⚠ There are 2 make and clean tasks on the picture because the opened folder (**Workplace_EPuck2/Lib**) has tasks for testing the **e-puck2_main-processor** and **ST** librairies

# 🚀 Launch debugging
- First make sure to be in the `Run and Debug` tab (`1`)
- Select a launch configuration at `2` among
  - `BMP launch to main`, launch and stop the program at the start of the main function
  - `BMP launch to reset`, launch and stop the program at the very beginning of the program (where the PC=0)
  - `BMP attach`, connect (attach) to an epuck2 already running the program
    <p float="left">
      <img src="https://github.com/epfl-mobots/MICRO-315-TPs-Student/wiki/pictures/interface_vscode_epuck2/2.PNG" alt="drawing" width="800"/>
    </p>
  - ⚠ There are 6 launch configurations on the picture because the opened folder (**Workplace_EPuck2/Lib**) has configurations for testing the **e-puck2_main-processor** and **ST** librairies

# Usage of the debugger
- It is possible to debug in many different ways once the debugger is connected to the EPuck2
  - Breakpoint: to stop the program once the PC reaches a specific line, click on the left of the line, manage all breakpoints in 
  - Reset the EPuck2: Has the same effect as if the reset button is pressed ??
  - Continue: un-freeze the execution of the program
  - Stop: disconnect the debugger from the EPuck2, the EPuck2 will continue to run the program on its own
    <p float="left">
      <img src="https://github.com/epfl-mobots/MICRO-315-TPs-Student/wiki/pictures/interface_vscode_epuck2/3.PNG" alt="drawing" width="800"/>
    </p>
- There are many ways to monitor information using the debugger
  1. Variables: display registers and local, global and static variables
  2. Watch: display variable content, support C syntax (**&i** display the address of the **i** variable, **i/1000** display the value i / 1000)
  3. Call stack: keeps track of the currently active sub-routines
  4. Breakpoints:
  5. Cortex Peripherals: display the cortex peripherals registers' values
  6. Cortex registers:
    <p float="left">
      <img src="https://github.com/epfl-mobots/MICRO-315-TPs-Student/wiki/pictures/interface_vscode_epuck2/4.PNG" alt="drawing" width="900"/>
    </p>