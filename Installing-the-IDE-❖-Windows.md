# 👉 Step 1
- download the .zip of the setup program: https://github.com/epfl-mobots/Create_VSCode_e-puck2/archive/refs/heads/main.zip
- extract the .zip (right click - extract)
- launch the install script **Create_VSCode_e-puck2-main/Windows/install.bat**
- 💡 this window pop-up because the install script is not signed, however there are no risk so you can click on `run anyway`
<p float="left">
    <img src="https://github.com/epfl-mobots/MICRO-315-TPs-Student/wiki/pictures/windows/click_more_info.PNG" alt="drawing" width="500"/>
    <img src="https://github.com/epfl-mobots/MICRO-315-TPs-Student/wiki/pictures/windows/run_anyway.PNG" alt="drawing" width="500"/>
</p>

# 👉 Step 2
- type *`y`* and **`enter`** to proceed the installation of IDE VSCode_EPuck2
- type *`y`* and **`enter`** to install git and its tools git-credential-manager
- 💡 it's highly recommended to type *`y`* if you are not sure whether or not Git Credential Manager is installed
- click on **`Yes`** to authorize the Git installer to proceed
- inside the git installer, click on **`next`** and then **`finish`**, make sure that Git Credential Manager is selected
<p float="left">
    <img src="https://github.com/epfl-mobots/MICRO-315-TPs-Student/wiki/pictures/windows/git_prompt.PNG" alt="drawing" width="640"/>
    <img src="https://github.com/epfl-mobots/MICRO-315-TPs-Student/wiki/pictures/windows/gcm.PNG" alt="drawing" width="360"/>
</p>

# 👉 Step 3
- the IDE is by default installed under `C:/Users/NomUtilisateur/AppData/Roaming`, it is however possible type another path if needed
<p float="left">
    <img src="https://github.com/epfl-mobots/MICRO-315-TPs-Student/wiki/pictures/windows/install_path.PNG" alt="drawing" width="600"/>
</p>

- if the install script encounters no errors, the output should look something the pictures below
<p>
    <img src="https://github.com/epfl-mobots/MICRO-315-TPs-Student/wiki/pictures/windows/install1.PNG" alt="drawing" width="500"/>
</p>
<p>
    <img src="https://github.com/epfl-mobots/MICRO-315-TPs-Student/wiki/pictures/windows/install2.PNG" alt="drawing" width="700"/>
</p>

# 👉 Step 4
- by default, the workplace folder is located at `C:/Users/NomUtilisateur/Documents/Workplace_EPuck2`, it is however possible type another path if needed
- type *`y`* and **`enter`** to have shortcuts on the desktop and start menu
- if the install script encounters no errors, the output should look something the pictures below
<p float="left">
    <img src="https://github.com/epfl-mobots/MICRO-315-TPs-Student/wiki/pictures/windows/install3.PNG" alt="drawing" width="900"/>
</p>

Congratulations ! The IDE VSCode EPuck2 has been successfully installed 🥇

# ⚠ first launch of the IDE
When you first launch the IDE VSCode EPuck2, the windows firewall will alert you about some functionalities that has been blocked
- click on **`cancel`**
<p float="left">
    <img src="https://github.com/epfl-mobots/MICRO-315-TPs-Student/wiki/pictures/windows/first_start.PNG" alt="drawing" width="700"/>
</p>

# ⚠ DFU-Util
- In the case you have to program the main processor using the DFU mode, you might need to install a driver for the STM32 BOOTLOADER
- You can see whether or not a driver is installed for the STM32 BOOTLOADER by opening the device manager and searching for **STM32 BOOTLOADER**
- ⚠ the epuck2 must be connected and booted in the main processor DFU mode
<p float="left">
    <img src="https://github.com/epfl-mobots/MICRO-315-TPs-Student/wiki/pictures/windows/driver_issue.PNG" alt="drawing" width="700"/>
</p>

- Go to your **InstallPath**/EPuck2Tools/Utils
- Run zadig-2.3.exe
- Select libusbK
- click on **`Install WCID Driver`**
<p float="left">
    <img src="https://github.com/epfl-mobots/MICRO-315-TPs-Student/wiki/pictures/windows/zadig.PNG" alt="drawing" width="700"/>
</p>


# 💡 Further readings
- [Structure de l'IDE - Les Outils](#structure-des-outils-de-lide)
