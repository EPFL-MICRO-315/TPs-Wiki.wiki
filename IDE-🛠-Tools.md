# Main tools
- Visual Studio Code,
- Visual Studio Code's extensions:
    - C/C++ from Microsoft
    - Cortex-Debug from marus25
    - Task Runner
- Git
- Git credential manager
- ARM Toolchain
- Make

# Install folder's structure
```
Installation folder
 │
 ├── ...
 ├── EPuck2Tools
 │   ├── Utils
 │   │   ├── STM32F407.svd	        : Fichier required by gdb debugger in order to
 │   │   │                                interact with STM32F406's peripheral registers
 │   │   ├── dfu-util.exe		: Programmer in DFU mode
 │   │   ├── e-puck2_main-processor.bin	: Binary of EPuck2 demo program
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

# Working folder Workplace_EPuck2
The folder **Workplace_EPuck2** is meaned to store every librairies used during the labs.
However the C librairy is stored under *InstallPath/gcc-arm-none-eabi-7-2017-q4-major*.
Labs files and the mini-project will also be stored under **Workplace_EPuck2**.
The **Workplace_EPuck2** folder's structure is the following:
```
Workplace_EPuck2
 │
 ├── Lib
 │   ├── e-puck2_main-processor         : Reference code for testing purpose and used as library too for TPs based on ChibiOS RTOS
 │   └── ST                             : Library for first basic TPs (without RTOS)
 ├── TP1
 ├── TP2
 └── ...
 ```