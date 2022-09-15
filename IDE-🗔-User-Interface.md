# ⏚ **Prerequisites**
- Install the IDE :
  - [❖  Windows](https://github.com/epfl-mobots/MICRO-315-TPs-Student/wiki/Installing-the-IDE-%E2%9D%96-Windows)
  - [🍎 MacOS](https://github.com/epfl-mobots/MICRO-315-TPs-Student/wiki/Installing-the-IDE-%F0%9F%8D%8E-MacOS)
  - [🐧 Linux](https://github.com/epfl-mobots/MICRO-315-TPs-Student/wiki/Installing-the-%F0%9F%90%A7-Linux)

# 🔰 **First start**
- On the first start, VSCode EPuck2 should something likes this:
<p float="left">
    <img src="https://github.com/epfl-mobots/MICRO-315-TPs-Student/wiki/pictures/interface_vscode_epuck2/first_start.PNG" alt="drawing" width="900"/>
</p>

- On the left is a bar containing 5 tabs :
  1. File explorer tab
  2. Search tab
  3. Source control tab
  4. Run and debug tab
  5. Extensions tab
  6. Information bar
  7. Editing area
- Let's now do a quick tour of the IDE

## **1. 📁 File explorer**
- The content of the Lib folder can be divided in 3 parts:
  1. .vscode/ : stores all the workspace's specific settings used by VSCode EPuck2
      - c_cpp_properties.json : set include path and definition required by Intellisense
      - launch.json : properties for debug
      - settings.json : the only settings you should modify, used to set the COM port of the EPuck2
      - tasks.json : properties to launch compilation
  2. e-puck2_main-processor/ : stores ChibiOS library, click 👉 [here: ChibiOS Presentation](https://github.com/epfl-mobots/MICRO-315-TPs-Student/wiki/ChibiOS-presentation) for more info about ChibiOS
  3. ST/ : stores the ST HAL library, click 👉 [here: Presenting the STM32](https://github.com/epfl-mobots/MICRO-315-TPs-Student/wiki/STM32-Presenting-the-STM32) for more info about STM32

## **2. 🔍 A Search and replace**
- Just a classical search and replace but with workspace global capabilities
- For a file wide search and replace functionality, type `Ctrl`+ `F` in an opened file

## **3. 🐈 Source control**
- This tab is a graphical frontend to git
- For more information on git, click 👉 [here: Git Presentation](https://github.com/epfl-mobots/MICRO-315-TPs-Student/wiki/Git-presentation) 

## **4. 🐛 Run and Debug**
- This tab is a graphical frontend to GDB ([GNU Debugger](https://www.sourceware.org/gdb/))
- 💡 Click 👉 [here: Debugging](https://github.com/epfl-mobots/MICRO-315-TPs-Student/wiki/IDE-%F0%9F%90%9B-Debugging) for more info about debugging the EPuck2 using the IDE


## **5. 🔌 Extensions**
- This tab, as the name suggests is the place where you can manage extensions. In this case, there should be 3 extensions already installed.
<p float="left">
    <img src="https://github.com/epfl-mobots/MICRO-315-TPs-Student/wiki/pictures/interface_vscode_epuck2/extensions.PNG" alt="drawing" width="600"/>
</p>

### ⚠ Warning
- The **Cortex-Debug** extension should **NOT** be updated to a version more recent than the 1.4.4.
- In the case the extension version is not 1.4.4, you must change it by selecting the right one:
<p float="left">
    <img src="https://github.com/epfl-mobots/MICRO-315-TPs-Student/wiki/pictures/interface_vscode_epuck2/extension_version.PNG" alt="drawing" width="900"/>
</p>
