# Starfive VisionFive2 SBC Quick Start Guide

## 1. Prerequisite
Before compiling EDK2 and EDK2-Platform code ensure you perform the following steps:
1. Create a project folder name “vf2_uefi”
```
> mkdir vf2_uefi
```
2. Setup environment
```
export GCC5_RISCV64_PREFIX=<RISCV_tool_chain>
export PACKAGES_PATH=<project_path>/vf2_uefi/edk2:<project_path>/vf2_uefi/edk2-platforms
export EDK_TOOLS_PATH=<project_path>/vf2_uefi/edk2/BaseTools
export WORKSPACE=<project_path>/vf2_uefi
```
> _<RISCV_tool_chain> - version 10.0.2_
3. Download U-Boot SPL, Linux, and SD Card images from [here](https://github.com/starfive-tech/edk2/releases).
> Refer [here](https://github.com/starfive-tech/edk2/wiki/How-to-create-Linux.iso) documentation for detail instruction to generate linux.iso

> Refer [here](https://github.com/starfive-tech/edk2/wiki/How-to-create-u-boot-spl.bin.normal.out) documentation for detail instruction to generate u-boot-spl.bin.normal.out
## 2. Clone Starfive VisionFive2 EDK2 and EDK2-Platform code
Perform the following steps to download the codes:
1. Git clones the code
```
> cd <project_path>/vf2_uefi
> git clone https://github.com/starfive-tech/edk2
> git clone https://github.com/starfive-tech/edk2-platforms
```
2. Checkout Starfive VisionFive2 EDK2 tag
```
> cd edk2
> git submodule update --init
> cd ..
```
3. Checkout Starfive VisionFive2 EDK2-Platform tag
```
> cd edk2-platforms
> git submodule update --init
> cd ..
```

## 3. Building EDK2 and EDK2-Platform code
Perform the following the clean-up and build the code:
1. Setup and clean the project
```
> cd edk2
> source ./edksetup.sh
> make -C ./BaseTools clean
> make -C ./BaseTools
> make -C ./BaseTools/Source/C
> source ./edksetup.sh BaseTools
> cd ..
```
2. Build UEFI image
```
> build -a RISCV64 -t GCC5 -p <project_path>/vf2_uefi/edk2-platforms/Platform/StarFive/JH7110SeriesPkg/JH7110Board/JH7110.dsc
```
> Build image is located in ../Build/JH7110/DEBUG_GCC5/FV/JH7110.fd

## 4. Flash image into SD Card
Please refer to the guide [here](https://github.com/starfive-tech/edk2/wiki/How-to-flash-image-into-SD-Card)

## 5. Flash image into eMMC (optional)
Please refer to the guide [here](https://github.com/starfive-tech/edk2/wiki/How-to-flash-image-into-eMMC)

## 6. Flash image into QSPI flash (optional)
Please refer to the guide [here](https://github.com/starfive-tech/edk2/wiki/How-to-flash-image-into-QSPI-Flash)

## 7. Connect FTDI to Starfive VisionFive2 board
Connect the jumper wire between the USB-to-Serial converter and the Debug pins of VisionFive 2 40-pin GPIO header. The following figure is an example:

![image](https://user-images.githubusercontent.com/132041056/235090044-87c3e54a-e63b-4b9f-9067-e409abd09112.png)

## 8. Start TeraTerm
1. Download Tera Term with this [link](https://osdn.net/projects/ttssh2/releases/)
2. Setup Tera Term:

![image](https://user-images.githubusercontent.com/132041056/235090180-3b7c87fd-f0c3-4d61-bea5-feda65a7c585.png)

![image](https://user-images.githubusercontent.com/132041056/235090195-b295813d-17de-4c29-900e-456c3f83b2a7.png)

## 9. Booting into UEFI Shell in Starfive VisionFive2 board
1. Set board to boot from SD Card or eMMC or QSPI Flash

![image](https://github.com/starfive-tech/edk2/assets/132041056/c1b99fc9-38a9-4273-aabf-af438aabb2f9)

> Note: If booting from eMMC, hold the reset button for more than 3 seconds to reset the board.

2. Power up the board
3. List all and read mapped partitions in SD Card, eMMC and QSPI Flash
```
> map -r
> FS0:
> ls
```
Result:

![image](https://user-images.githubusercontent.com/132041056/235090723-fa113113-65b9-4a4d-b391-89be3ae2b60f.png)

## 10. Booting into Linux in Starfive VisionFive2 board manually
> Linux auto-boot can be enabled by creating a startup.nsh file based on the guide [here](https://github.com/starfive-tech/edk2/wiki/How-to-create-Linux.iso)
1. Select a device that contains the Linux EFI image in UEFI Shell:
```
> FS1:
> ls
```
> Note: FS1 is just an example. You may select other devices FS* that contains the image as well.

Result:

![image](https://user-images.githubusercontent.com/132041056/236391620-78e1b2a6-80c5-458e-9c65-dab9c5bcf620.png)

2. Load initramfs
```
> initrd initramfs.cpio
```

3. Load and run the Linux EFI image
```
> linux-riscv64.efi  console=tty1 console=ttyS0,115200 debug rootwait earlycon=sbi
```

4. Verify that Linux is booting from UEFI
```
> root
> ls -l /sys/firmware/efi
```

Result:

![image](https://user-images.githubusercontent.com/132041056/236394663-b2ace573-555f-4ea8-8787-6b90b99bd3b8.png)

