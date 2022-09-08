# Principaux outils
- Visual Studio Code, ses extensions:
    - C/C++ de Microsoft
    - Cortex-Debug de marus25
    - Task Runner
- Git
- Git credential manager
- ARM Toolchain
- CortexDebug
- Make

# Structure du dossier d'installation
```
Installation folder
 │
 ├── ...
 ├── EPuck2Tools
 │   ├── Utils
 │   │   ├── STM32F407.svd	        : Fichier indispensable au Debogueur pour lire les registres
 │   │   │                                 des périphériques du STM32F406
 │   │   ├── dfu-util.exe		: Programmeur en mode DFU
 │   │   ├── e-puck2_main-processor.bin	: Programme démo de l'EPuck2
 │   │   └── zadig-2.3.exe
 │   └── gcc-arm-none-eabi-7-2017-q4-major
 │       ├── ...
 │       ├── bin
 │       │   │
 │       │   ├── ...
 │       │   ├── arm-none-eabi-gcc.exe	: Compilateur
 │       │   ├── ...
 │       │   ├── arm-none-eabi-gdb.exe	: Debogueur
 │       │   └── ...
 │       └── ...
 ├── VSCode_EPuck2
 │   ├── ...
 │   ├── data
 │   │   ├── extensions			: Contiens les extensions
 │   │   └── user-data                  : Fichiers de configurations
 │   └── ...
 └── ...
```

# Espace de travail Workplace_EPuck2
Le dossier **Workplace_EPuck2** est supposé contenir toutes les librairies utilisées pour les TPs.
La librairie standard C est cependant contenue dans *InstallPath/gcc-arm-none-eabi-7-2017-q4-major*.
C'est aussi dans **Workplace_EPuck2** que seront stockés les TPs et le mini-projet.
Le dossier de travail **Workplace_EPuck2** est structuré de la manière suivante:
```
Workplace_EPuck2
 │
 ├── Lib
 │   ├── e-puck2_main-processor
 │   ├── example project
 │   └── ST
 ├── TP1
 ├── TP2
 └── ...
 ```