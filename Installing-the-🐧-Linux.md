# Information
- the currently only supported Linux distribution is Ubuntu
- ⚠ if you wish to install VSCode EPuck2 on another distribution than Ubuntu, you might need to change some portions of the install script:
    - In case your distro uses another package manager (ex: pacman)
        - make sure to change the `apt-get install` to `pacman -S`
        - check for package availability
    - if the command `useradd $USER dialout` is not available, search for equivalence
        - ex (Archlinux): `sudo usermod -aG uucp $USER`
# 👉 Step 1
- download the .zip of the setup program: https://github.com/epfl-mobots/Create_VSCode_e-puck2/archive/refs/heads/main.zip
- extract the .zip
- launch a terminal under Create_VSCode_e-puck2-main/Linux
- type `chmod 700 install.sh` to make the script runnable
- launch the install script with `./install.sh`
<p float="left">
    <img src="https://github.com/EPFL-MICRO-315/TPs-Student/wiki/pictures/linux/1.png" alt="drawing" width="750"/>
</p>

# 👉 Step 2
- type *`y`* and **`enter`** to proceed the installation of IDE VSCode_EPuck2
- it's not necessary to re-install the utility softwares, however if you encounter some issue with them, type *`y`* and **`enter`** during the next installation
- type *`y`* and **`enter`** git-credential-manager
- 💡 it's highly recommended to type *`y`* if you are not sure whether or not Git Credential Manager is installed
<p float="left">
    <img src="https://github.com/EPFL-MICRO-315/TPs-Student/wiki/pictures/linux/2.png" alt="drawing" width="750"/>
</p>

# 👉 Step 3
- the IDE is by default installed under `/Users/NomUtilisateur/Applications/`, it is however possible type another path if needed
- if the install script encounters no errors, the output should look something the pictures below
<p float="left">
    <img src="https://github.com/EPFL-MICRO-315/TPs-Student/wiki/pictures/linux/3.png" alt="drawing" width="750"/>
    <img src="https://github.com/EPFL-MICRO-315/TPs-Student/wiki/pictures/linux/4.png" alt="drawing" width="750"/>
</p>

# 👉 Step 4
- by default, the workplace folder is located at `/Users/NomUtilisateur/Documents/Workplace_EPuck2`, it is however possible type another path if needed
- if the install script encounters no errors, the output should look something the pictures below
<p float="left">
    <img src="https://github.com/EPFL-MICRO-315/TPs-Student/wiki/pictures/linux/5.png" alt="drawing" width="750"/>
</p>

Congratulations ! The IDE VSCode EPuck2 has been successfully installed 🥇

# ⚠ Info
- The install.sh script has been tested on Ubuntu 22.04.01
- it should however work without issue on other Linux's distribution

# 💡 Further readings
- [IDE - Tools](https://github.com/EPFL-MICRO-315/TPs-Student/wiki/IDE-%F0%9F%9B%A0-Tools)
