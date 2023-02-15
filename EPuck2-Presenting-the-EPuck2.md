<p align="center">
    <img src="pictures/e-puck2.png" width="500"/>
</p>

# 💠 EPuck2's components
- Below is a picture that summarizes the main components of the robot:
<p align="left">
    <img src="pictures/presenting-epuck2/overview.png" width="800"/>
</p>

# 🖧 Communication related components
- Below is the same picture but the component related to communication are highlighted.
- The other picture summarizes connection and protocol connecting the communication related components:
<p align="left">
    <img src="pictures/presenting-epuck2/overview_communication.jpg" width="500"/>
    <img src="pictures/presenting-epuck2/detail_communication.png" width="500"/>
</p>

- Among those components, 4 are particuliary important:
  - STM32F407: main mcu
  - STM32F413: mcu used as a programmer
  - ESP32: mcu with bluetooth and wifi capabilities
  - USB hub: connect the USB ports of microcontrollers F407 and F413 (each 1) to the USB connector
- In the context of this course, the code you will produce will be intended to run on the main mcu: the STM32F407
- What is connected to the USB Hub (say a computer) will see at most 3 different communication ports:

## Port Communication 1 - GDB Server
- Through this port, it is possible to program/debug the main mcu STM32F407 using the **SWD** (Serial Wire Debug) protocol
- The programmer's MCU STM32F413 runs among others the GDB server (the program used to program/debug)
- It is this GDB server that manage the **SWD** protocol
- The EPuck2's embedded programmer/debugger is actually derived from the Black Magic Probe, a debugging hardware platform that can be used over a variety of MCU

## Port Communication 2 - Serial Monitor
- Through this port, it is possible to communicate via **UART** with either:
    - the **main MCU STM32F407**: the target used in the context of this course via its SD3 port
    - the **ESP32**
    - the **CAN bus**
- By default, the serial is linked to the **main MCU STM32F407**. A special gdb command is required to choose another target
- 💡 More precisely, the **UART** is tunneled into the USB, the **programmer's MCU STM32F413** then de-encapsulates the packets and sends them to one of the three targets
- `tunnel protocol`: a tunnel protocol is a communication protocol making use of encapsulation. Put in other words, a tunnel puts the data inside packets and, once arrived at the end of the tunnel, the original message is de-encapsulated from the packets.

### STM32F407 UART communication - Serial Monitor
- Looking at the electrical documentation of the e-puck2 shows that the **UART3** is connected to the programmer
- In order to see what the e-puck2 is writing to the serial port, you need to connect a terminal to the good USB com port of the programmer (there are only two: **GDB server** and **Serial Monitor**)
- You can then use **Hterm**, **RealTerm** or any capable software to read the data from the e-puck2
- You must specify
    - com port
    - enable the DTR signal (otherwise you won't be receiving anything)
    - other parameters such as the baudrate, parity, ... are not relevant

## Port Communication 3 - STM32F407 [Optional]  
- Through this port, it is possible to communicate directly with the **main MCU STM32F407** using the **USB** protocol via its SDU1 port
- ⚠ This port will not show up if the STM32F407 is not programmed to do so. That requires the use of a software driver on the microcontroller for the USB port, hence being optional

## Identify the ports
### ❖ Windows
- Open the *Device Manager* (`Windows` + `X`, then select `Devices Manager` (or `M` key) (Pour Windows en français `Gestionnaire des périphériques` ou touche `G`))
- Go in the Ports section
- Identify the USB Serial Devices related to the e-puck2
    - 💡 unplug then plug again the USB cable to find by discriminating the serial ports of the e-puck2
- Identify the ID of the port attributed to the e-puck2 devices: **GDB Server**, **Serial Monitor** or **e-puck2 STM32F407**
    - 💡 open the properties and look for the property **Bus reported device description** under **Details**
<p align="left">
    <img src="pictures/presenting-epuck2/DeviceManager.png" width="800"/>
</p>

### 🍎 MacOS
- Open a terminal window and enter the following command: `ls /dev/cu.usbmodem*`
- Look for **cu.usbmodemEPUCKX**, where **X** is the number attributed by your computer
- You should find two names, with a numbering near to each other, which are respectively e-puck2 GDB Server (lower number) and e-puck2 Serial Monitor (higher number)
- 💡 A third device cu.usbmodemXXXX may be also available, that is related to **e-puck2 STM32F407 port**

### 🐧 Linux
- Run the task `List Epuck2 ports`

### Select the port
- In *VSCode EPuck2*, open the file **.vscode/setting.jon**
- Modify the **com_port** settings accordingly
    - Windows: `"com_port": "\\\\.\\COMx",`
    - Linux: `"com_port": "/dev/ttyACMx",`
    - MacOS: `"com_port": "/dev/cu.usbmodemEPUCKx",`

# 💡 Further readings
- In the courtesy of [GCTronic](https://www.gctronic.com/doc/index.php/e-puck2)