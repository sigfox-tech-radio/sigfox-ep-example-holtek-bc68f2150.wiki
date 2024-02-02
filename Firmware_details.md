# 3.1. Architecture

In order to be reader-friendly, the firmware architecture is divided into three software layer :
 * __Application__  is the application layer.
 * __Middleware__ (often called _third-party_) contains a git submodule ot the [sigfox-ep-library](https://github.com/sigfox-tech-radio/sigfox-ep-lib) and manufacturer APIs specific to the bc68f2150 (these manufacturer API make the link between Soc peripherial an sigfox library).
 * __Driver__ contain some drivers which requires more logic than just configuring registers.

<p align="center">
<a href="https://app.diagrams.net/?lightbox=1#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fwiki%2Fsigfox-tech-radio%2Fsigfox-ep-example-holtek-bc68f2150%2Fimages%2Fholtek_bc68f2150_firmware_architecture.drawio.png"><img src="images/holtek_bc68f2150_firmware_architecture.drawio.png" width="600"/>
</p>

To reduce the memory footprint and stack's depth some SoC registers can be configured directly in all layers.

## 3.1.1. Files organisation

This firmware architecture is found in file organisation. Just some other specific files are necessary to open and configure IDE. 

As the sigfox-ep-library is a git submodule, source file of the library are not present in this repository. To add it initialise and update the submodule (see https://git-scm.com/book/en/v2/Git-Tools-Submodules) or copy paste [sigfox-ep-lib](https://github.com/sigfox-tech-radio/sigfox-ep-lib) repository in __sigfox-ep-lib__ folder. 

```
.                                # Root directory
├── middleware                   # Middleware
│   ├── sigfox                   # Sigfox middleware subdirectory
│   │    ├── sigfox-ep-lib       # EP_LIB submodule
│   │    │    └── ...
│   │    ├── manuf               # EP_LIB manufacturer API specific to this SoC
│   │    │    └── mcu_api.c
│   │    │    └── rf_api.c
│   │    │    └── mcu_rf_api_rodata.c
│   │    │    └── mcu_rf_api_rodata.h
│   │    │    └── TI_aes_128_encr_only.c
│   │    │    └── TI_aes_128_encr_only.h
├── driver                       # Drivers
│   │    ├── src                 # Driver header subdirectory
│   │    │    └── iap.h
│   │    ├── src                 # Driver source subdirectory
│   │    │    └── iap.c
├── output                       # Output generation folder, containing all generated files by IDE
│   ├── *.OBJ
│   ├── *.ASM
│   ├── *.LST
│   └── *...
├── main.c                       # Application source file
├── lcd.opt                      # Project option file
├── lcd.pjt                      # Project file
├── lcd.pjtx                     # Project file
└── README.md
```

## 3.1.2. Peripherals

> [!NOTE] 
> In the actual firmware example, the Sleep mode has not been implemented and remains to be done  by the partner if needeed. (to reach µA consumption in Idle)

> [!IMPORTANT]  
>Holtek recommend to use the LVD (Low voltage detector) enabled during the frame transmission, particularly when using some Coincells or frugal batteries, to be able to detect a big dropout and to be capable to alert thru a message when the battery can reach minimum VDD voltage.

# 3.2. IDE 

The IDE used for this project is [HT-IDE300](https://www.holtek.com/page/ice) . This IDE provided by Holtek includes all tools necessary for binary generating (Compiler, Linker, code editor, etc.). The user guide and programming guide is available in 'Help' menu of IDE. To Flash and debug it is necessary to use the (e-link)[https://www.holtek.com/page/detail/ice/e-link] probe tools provided by Holtek.

> [!NOTE] 
> Theses tools (IDE and Probe) can be installed on Ubuntu under [wine](https://www.winehq.org/) but somtimes the Probe may not be detected. A workaround can be apply to solve this issue. This workaround consist of change e-link hidraw permission and to add **"Enable SDL"=dword:00000000** **"DisableInput"=dword:00000001** keys in the wine system register (.wine/system.reg file).
> 
>Rules:<br>
>KERNEL=="hidraw*", MODE="666", TAG+="uaccess"<br>KERNEL=="hiddev*", MODE="666", TAG+="uaccess"<br>
>
>**.wine/system.reg** patch file in **System\\CurrentControlSet\\Services\\winebus** block:<br>
>"DisableInput"=dword:00000001<br>"Enable SDL"=dword:00000000

## 3.2.1. Open Project

## 3.2.2. flags configuration

## 3.2.3. Program and debug device