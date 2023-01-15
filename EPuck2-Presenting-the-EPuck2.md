<p align="center">
    <img src="https://github.com/EPFL-MICRO-315/TPs-Student/wiki/pictures/e-puck2.png" width="500"/>
</p>

# 💠 EPuck2's components
- Below is a picture that summarizes the main components of the robot:
<p align="left">
    <img src="https://github.com/EPFL-MICRO-315/TPs-Student/wiki/pictures/presenting-epuck2/overview.png" width="800"/>
</p>

# 🖧 Communication related components
- Below is the same picture but the component related to communication are highlighted.
- The other picture summarizes connection and protocol connecting the communication related components:
<p align="left">
    <img src="https://github.com/EPFL-MICRO-315/TPs-Student/wiki/pictures/presenting-epuck2/overview_communication.jpg" width="500"/>
    <img src="https://github.com/EPFL-MICRO-315/TPs-Student/wiki/pictures/presenting-epuck2/detail_communication.png" width="500"/>
</p>

- Among those components, 4 are particuliary important:
  - STM32F407: main mcu
  - STM32F413: mcu used as a programmer
  - ESP32: mcu with bluetooth and wifi capabilities
  - USB hub
- In the context of this course, the code you will produce will be intended to run on the main mcu: the STM32F407
- What is connected to the USB Hub (say a computer) will see at most 3 different communication ports:

## Port Communication 1
- Through this port, it is possible to program / debug the the main mcu STM32F407 using the **SWD** protocol
- The programmer's MCU STM32F413 runs among others the GDB server (the program used to program/debug)
- It is this GDB server that manage the **SWD** protocol
- The EPuck2's embedded programmer/debugger is actually derived from the Black Magic Probe, a debugging hardware platform that can be used over a variety of MCU

## Port Communication 2
- Through this port, it is possible to communicate via **UART** with either:
    - the **main MCU STM32F407**: the target used in the context of this course
    - the **ESP32**
    - the **CAN bus**
- By default, the serial is linked to the **main MCU STM32F407**, a gdb command is required to choose another target
- 💡 More precisely, the **UART** is tunneled into the USB, the **programmer's MCU STM32F413** then de-encapsulates the packets and sends them to one of the three targets
- `tunnel protocol`: a tunnel protocol is a communication protocol making use of encapsulation. Put in other words, a tunnel puts the data inside packets and, once arrived at the end of the tunnel, the original message is de-encapsulated from the packets.

## Port Communication 3 [Optional]
- Through this port, it is possible to communicate directly with the **main MCU STM32F407** using the **USB** protocol
- ⚠ this port will not show up if the STM32F407 is not programmed to do so

## Identify the ports
### ❖ Windows
- Open the *Device Manager* (`Windows` + `X`, then `M`)
- Go in the Ports section
- Identify the USB Serial Device related to the e-puck2
    - 💡 unplug then plug again the USB cable to find by discriminatin the serial ports of the e-puck2
- Identify the ID of the port attributed to the device e-puck2 GDB Server
    - 💡 open the properties and look for the property *Bus reported device description* under *Details*
<p align="left">
    <img src="https://github.com/EPFL-MICRO-315/TPs-Student/wiki/pictures/presenting-epuck2/DeviceManager.png" width="800"/>
</p>

### 🍎 MacOS
- Open a terminal window and enter the following command: `ls /dev/cu.usbmodem*`
- Look for **cu.usbmodemEPUCKX**, where **X** is the number attributed by your computer
- You should find two names, with a numbering near to each other, which are respectively e-puck2 GDB Server (lower number) and e-puck2 Serial Monitor (higher number)
- 💡 A third device cu.usbmodemXXXX may be also available, that is related to **e-puck2 STM32F407 port**

### 🐧 Linux
- Open a terminal window and enter the following command: `ls /dev/ttyACM*`
- Look for **ttyACMX** and **ttyACMX**, where **X** is the number attributed by your computer
- You should find two names, with a numbering near to each other, which are respectively e-puck2 GDB Server and e-puck2 Serial Monitor

### Select the port
- In *VSCode EPuck2*, open the file **.vscode/setting.jon**
- Modify the **com_port** settings accordingly
    - Windows: `"com_port": "\\\\.\\COM14",`
    - Linux: `"com_port": "/dev/ttyACMx",`
    - MacOS: `"com_port": "/dev/cu.usbmodemEPUCKx",`

# 💡 Further readings
- In the courtesy of [GCTronic](https://www.gctronic.com/doc/index.php/e-puck2)