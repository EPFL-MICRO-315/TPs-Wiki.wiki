# ⚠ WARNING ⚠
>***This page was for 2023 TPs.***

>***The new tools for 2024 are still in development then thank you to wait until this page will be updated and this warning removed!***
___

# 👉 Step 1
- download the .zip of the setup program [here](https://github.com/EPFL-MICRO-315/Create_VSCode_e-puck2/archive/refs/tags/RefTag.zip)
- extract the .zip (right click - extract)
- launch **As Administrator** the install script **Create_VSCode_e-puck2-RefTag/windows.bat**. The simplest way is to do a \<Right-click\> on this batch in the Windows Explorer then **Run as administrator**
<p float="left">
    <img src="pictures/windows/launch_as_admin.PNG" alt="drawing" width="300"/>
</p>
<p float="left">
    <img src="pictures/windows/UAC.PNG" alt="drawing" width="200"/>
</p>

Enter **Yes** in order to accept to launch this batch in Administrator.

- 💡 this window pop-up because the install script is not signed, however there are no risk so you can click on `More info`
- then `run anyway`
<p float="left">
    <img src="pictures/windows/click_more_info.PNG" alt="drawing" width="200"/>
</p>

<p float="left">
    <img src="pictures/windows/run_anyway.PNG" alt="drawing" width="200"/>
</p>

# 👉 Step 2
- type *`y`* and **`enter`** to proceed the installation of IDE VSCode_EPuck2
- type *`y`* and **`enter`** to install git and its tools git-credential-manager
- 💡 it's highly recommended to type *`y`* if you are not sure whether or not Git Credential Manager is installed
- click on **`Yes`** to authorize the Git installer to proceed
- inside the git installer, click on **`next`** (many times) in order to use default choices and at the end click on **`finish`**. Make sure that Git Credential Manager is selected
<p float="left">
    <img src="pictures/windows/git_prompt.PNG" alt="drawing" width="640"/>
    <img src="pictures/windows/gcm.PNG" alt="drawing" width="360"/>
</p>

# 👉 Step 3
- the IDE is by default installed under `C:/Users/`***UserName***`/AppData/Roaming`, it is however possible type another path if needed
<p float="left">
    <img src="pictures/windows/install_path.PNG" alt="drawing" width="600"/>
</p>

- if the install script encounters no errors, the output should look something the pictures below
<p>
    <img src="pictures/windows/install1.PNG" alt="drawing" width="500"/>
</p>
<p>
    <img src="pictures/windows/install2.PNG" alt="drawing" width="700"/>
</p>
<p>
    <img src="pictures/windows/install3.PNG" alt="drawing" width="700"/>
</p>

# 👉 Step 4
- by default, the workplace folder is located at `C:/Users/`***UserName***`/Documents/Workplace_EPuck2`, it is however possible type another path if needed
- type *`y`* and **`enter`** to have shortcuts on the desktop and start menu
- if the install script encounters no errors, the output should look something the pictures below
<p float="left">
    <img src="pictures/windows/install4.PNG" alt="drawing" width="700"/>
</p>

Congratulations ! The IDE VSCode EPuck2 has been successfully installed 🥇

# ⚠ First launch of the IDE
When you first launch the IDE VSCode EPuck2, the windows firewall will alert you about some functionalities that has been blocked
- click on **`cancel`**
<p float="left">
    <img src="pictures/windows/first_start.PNG" alt="drawing" width="700"/>
</p>

Change the default shell of the terminal to `Git Bash` by performing as follows:
- Open the command palette with `Ctrl + Shift + P` (`Cmd + Shift + P` on MacOS);
- Execute the `Terminal: Select Default Profile` command;
- Select `Git Bash`.

# ⚠ DFU-Util - Adapt the Driver
Will be introduced in detail later then you can skip this section for the moment
- In the case you have to program the main processor using the DFU mode, you might need to install a driver for the STM32 BOOTLOADER
- You can see whether or not a driver is installed for the STM32 BOOTLOADER by opening the device manager and searching for **STM32 BOOTLOADER**
- ⚠ the epuck2 must be connected and booted in the main processor DFU mode
<p float="left">
    <img src="pictures/windows/driver_issue.PNG" alt="drawing" width="700"/>
</p>

- Go to your **InstallPath**/EPuck2Tools/Utils
- Run zadig-2.3.exe
- Chek that **`STM32 BOOTLOADER`** is selected
- Select libusbK
- click on **`Install Driver`**
<p float="left">
    <img src="pictures/windows/zadig.PNG" alt="drawing" width="700"/>
</p>


# 💡 Further readings
- [IDE - Tools](IDE-%F0%9F%9B%A0-Tools)

# ⚠⚠⚠⚠ QUICK FIX for missing Library ⚠⚠⚠⚠
1. Ensure you have Git Bash as default profile for terminal, as explained in [first launch of the IDE](#⚠-first-launch-of-the-ide);
2. Delete the **Lib** folder under the **Workplace** folder;
3. Delete the broken link **e-puck2_main-processor** inside the `TPs` folder;
4. Open a **Git Bash** command line in the **Workplace** (the folder that contained the Lib folder before Lib was deleted);
5. Execute the command: `git clone --recurse-submodules https://github.com/EPFL-MICRO-315/Lib_VSCode_e-puck2.git Lib`;
6. Execute the task in VSCode **Link library epuck2 main processor to workspace**.
