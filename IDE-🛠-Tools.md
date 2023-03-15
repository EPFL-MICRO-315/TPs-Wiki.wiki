# 🛠 Main tools
| Tool | Usage |
|---|---|
| `Visual Studio Code` | Editing software |
| `C/C++ from Microsoft` | VSCode extension adding support for C/C++ |
| `Cortex-Debug from marus25` | VSCode extension adding support for cortex based MCUs |
| `Task Runner` | VSCode extension adding launch task's buttons |
| `Git Graph from mhutchie` | VSCode extension adding graph view and control on Git repositories |
| `VSCode-PDF from tomoki1207` | VSCode extension adding an integrated reader of pdf files |
| `Git` | Version control system |
| `Git credential manager` | Store your git password and email |
| `ARM Toolchain` | Compile and debug for ARM based MCUs |
| `Make` | Execute makefile |

# 🌲 Installation folder's structure 
- IDE's tools are installed in the following structure (`it is a little bit different for Linux and even more for MacOS`)
```
Installation folder
 │
 ├── ...
 ├── EPuck2Tools
 │   ├── Utils
 │   │   ├── STM32F407.svd	        : File required by gdb debugger in order to
 │   │   │                                interact with STM32F406's peripheral registers
 │   │   ├── e-puck2_main-processor.bin	: Binary of EPuck2 demo program
 │   │   ├── dfu-util.exe		: Programmer in DFU mode
 │   │   └── zadig-2.3.exe              : Tool installing usb drivers
 │   └── gcc-arm-none-eabi-7-2017-q4-major
 │       ├── ...
 │       ├── bin
 │       │   │
 │       │   ├── ...
 │       │   ├── arm-none-eabi-gcc.exe	: Compiler
 │       │   ├── ...
 │       │   ├── arm-none-eabi-gdb.exe	: Debugger
 │       │   └── ...
 │       └── ...
 ├── VSCode_EPuck2
 │   ├── ...
 │   ├── data
 │   │   ├── extensions			: Contains VSCode's extensions
 │   │   └── user-data                  : Contains settings
 │   └── ...
 └── ...
```

# 👷 Working folder Workplace_EPuck2
## 📚 Libraries
- The folder **Workplace_EPuck2/Lib** is meant to store every library used during the labs.
- However the port of GNU GCC, binutil and newlib C library for the ARM processor are stored under **InstallPath/EPuck2Tools/gcc-arm-none-eabi-7-2017-q4-major**.
- The build system is a simple Makefile
## 🥼 Labs
- Labs files and the mini-project will be stored under **Workplace_EPuck2/TPs**.
- One must checkout branches to switch between TP1_Exercise, TP1_Solution, ...
  - e.g:
    ```bash
    # Switch to the tp1's solution
    git checkout TP1_Solution
    ``` 
- The **Workplace_EPuck2** folder's structure is the following:
```
Workplace_EPuck2
 │
 ├── Lib
 │   ├── e-puck2_main-processor         : Library used for TPs based on ChibiOS RTOS
 │   └── ST                             : Library used for first basic TPs (without RTOS)
 ├── TPs
 │   ├── git branch TP1_Exercise        
 │   ├── git branch TP1_Solution
 │   ├── git branch TP2_Exercise
 │   ├── git branch TP2_Solution
 │   └── ...
 └── ...
 ```

Consult the [armclang Reference Guide](datasheets/armclang_reference_guide_100067_0608_00_en.pdf) for details about the ARM Toolchain
