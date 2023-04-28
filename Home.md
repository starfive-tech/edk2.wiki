# Starfive VisionFive2 SBC Quick Start Guide

## 1. Prerequisite
Before compiling EDK2 and EDK2-Platform code ensure you perform the following steps:
1. Create a project folder name “vf2_uefi”
```
> mkdir vf2_uefi
```
2. Setup environment
```
export GCC5_RISCV64_PREFIX= <RISCV_tool_chain>
export PACKAGES_PATH=<project_path>/vf2_uefi/edk2:<project_path>/vf2_uefi/edk2-platforms
export EDK_TOOLS_PATH=<project_path>/vf2_uefi/riscv-edk2/BaseTools
```
> _<RISCV_tool_chain> - version 10.0.2_
3. Download U-Boot SPL, Linux, and SD Card images from [here](https://github.com/starfive-tech/edk2/releases/tag/REL_VF2_APR2023).

## 2. Clone Starfive VisionFive2 EDK2 and EDK2-Platform code
Perform the following steps to download the codes:
1. Git clones the code
```
> cd <project_path>/vf2_uefi
> git clone https://github.com/starfive-tech/edk2
> git clone https://github.com/starfive-tech/edk2-platforms
```
## 3. Building EDK2 and EDK2-Platform code

## 4. Flash image into SD Card

## 5. Flash image into eMMC (optional)

## 6. Connect FTDI to Starfive VisionFive2 board

## 7. Start TeraTerm

## 8. Boot UEFI Shell in Starfive VisionFive2 board

## 9. Booting Linux in Starfive VisionFive2 board
Work in progress...