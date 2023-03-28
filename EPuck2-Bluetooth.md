`⚠ wiki page used in TP4`

# Introduction
This wiki page explains how to use the Bluetooth of the e-puck2

# Pairing with the e-puck2
- The e-puck2 is not visible on the Bluetooth by default
- To put it into discoverable mode, you need to hold the **User** button (next to the **Reset** button) while turning ON the robot
- Then you need to go on the **Devices** pane of the **Settings** of Windows, select **Bluetooth \& other devices** on the left and choose to add **Bluetooth or other device** ([figure 1](#figure-1) is what you should see if on Windows 10)
- ⚠ Make sure the Bluetooth is turned on, otherwise you will get an error

>### Figure 1
>Window to add a Bluetooth device on Windows 10
    <p float="left">
    <img src="pictures/epuck2-bluetooth/BluetoothOtherDevices.PNG" alt="drawing" width="700"/>
    </p>

- The e-puck2 will appear with this kind of name : **e-puck2\_xxxxx**, **xxxxx** being the number you can find on the e-puck2
- During the pairing process, it is possible that the computer asks if the code shown is correct ([figure 2](#figure-2))
- As the e-puck2 doesn't have any screen, you simply need to click **Connect** and the pairing will be complete
- You will maybe have to wait several seconds in order to let Windows configure the new peripheral

>### Figure 2
>Final step to add the e-puck2 on Windows 10. Example with the e-puck2 4111
    <p float="left">
    <img src="pictures/epuck2-bluetooth/AddDevice.PNG" alt="drawing" width="700"/>
    </p>

# Finding the Bluetooth COM port
- After the pairing process, you can connect to the e-puck2 by Bluetooth with a terminal program for example, like in the TP3
- The way you can connect to the Bluetooth is exactly the same as to connect to the USB of the e-puck2
- ⚠ You just need to find the correct com port to use
- You will have the choice between 3 com ports (possibly 6 for Windows 10)
- To know which com port is the UART one, you need to do the following steps : 

## On Windows 10
- )n the **Bluetooth \& other devices** window, click on **More Bluetooth options** ([figure 3](#figure-3))
- Then go on the **COM ports** tab ([figure 4](#figure-4))
- It will give you a list of Bluetooth com ports
- You will find easily which one is the UART one

>### Figure 3
>More Bluetooth options link on Windows 10
    <p float="left">
    <img src="pictures/epuck2-bluetooth/MoreOptions.PNG" alt="drawing" width="700"/>
    </p>

>### Figure 4
>More Bluetooth options window on Windows 10. Shows a list of the Bluetooth com ports
    <p float="left">
    <img src="pictures/epuck2-bluetooth/BluetoothSettingsList.PNG" alt="drawing" width="700"/>
    </p>

## On Mac
- Open a terminal window and type the command **ls /dev/cu.*** 
- It will simply list you all the com ports you have and you will find the one you're searching ([command 1](#command-1))
>### Command 1
>```bash
>$ ls /dev/cu.*
>>/dev/cu.Bluetooth-Incoming-Port  /dev/cu.e-puck2_03958-SPI
>>/dev/cu.e-puck2_00002-GDB        /dev/cu.e-puck2_03958-UART
>>/dev/cu.e-puck2_00002-SPI        /dev/cu.e-puck2_04111-GDB
>>/dev/cu.e-puck2_00002-UART       /dev/cu.e-puck2_04111-SPI
>>/dev/cu.e-puck2_03958-GDB        /dev/cu.e-puck2_04111-UART
>```

## On Linux
- The serial port need to be manually configured in order for it to be accessible
- Prerequist: the package containing rfcomm command must be installed if not already:
    - Ubuntu / Debian : `bluez`
    - Fedora : `bluez-deprecated`
- Steps to follow:
    1. Pair the EPuck2 via bluetooth 
    2. Get the EPuck2 MAC address: ```hcitool scan```
    3. Bind the MAC address to a non existing rfcomm file: ```sudo rfcomm bind /dev/rfcomm1 10:00:E8:52:BF:32``` (⚠ replace 10:00:E8:52:BF:32 with your epuck2's MAC address)
    4. (optional) you might need to grant read rights: ```sudo chmod 666 /dev/rfcomm1```

# 💡 Blue led indicator
- The blue led located near the USB connector has a special role
- It is ON if the bluetooth is connected
- It is OFF when no data is sent or received
- It blinks when **UART3** is communicating
- Thus once connected to the bluetooth of the e-puck2, the blue led should turn ON, indicating a bluetooth connection is active

# 🛠 Troubleshooting with the Bluetooth
- On windows, it is possible that the terminal program gives you an error when trying to connect to the Bluetooth com port. Most of the time, this is resolved by turning off and on the Bluetooth on windows
- Connecting to Bluetooth need more time than connecting to USB. Thus after a press on connect in the terminal program, wait about 5 seconds before clicking again thinking it does nothing
- 💡 Remember: the Bluetooth and the USB are connected to the UART port of the microcontroller. So if the Bluetooth reception is bad, or if it is too slow, or anything else that prevents you to use the Bluetooth, don't hesitate to switch to the Serial Monitor port via USB. You will receive exactly the same things, but with a cable
- 💡 Also note that the Bluetooth has a smaller transmission speed than USB. So if you transmit too many data too quickly, it is possible to loose data