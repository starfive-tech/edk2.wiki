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
3. Download U-Boot SPL, Linux, and SD Card images from [here](https://github.com/starfive-tech/edk2/releases).
> Refer [here](https://github.com/starfive-tech/edk2/wiki/How-to-create-Linux.iso) documentation for detail instruction to generate linux.iso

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
> git checkout REL_VF2_APR2023
> git submodule update --init
> cd ..
```
3. Checkout Starfive VisionFive2 EDK2-Platform tag
```
> cd edk2-platforms
> git checkout REL_VF2_APR2023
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
Perform the following to flash U-Boot SPL, UEFI and Linux image into SD Card:
1. Locate your SD Card
```
> sudo fdisk -l
```

![image](https://user-images.githubusercontent.com/132041056/235085117-1b638d40-31e0-474c-ab29-bd0ad1dbe208.png)

> Take note that your SD Card path might be different than /dev/sdb shown in example above.
2. Format SD Card into the following format:

| Device | Start | End | Sectors | Size | Type |
| ------ | ----- | --- | ------- | ---- | ---- |
| /dev/sd*1 | 4096 | 8191 | 4096 | 2M | HiFive BBL |
| /dev/sd*2 | 8192 | 16383 | 8192 | 4M | HiFive FBBL |
| /dev/sd*3 | 614400 | 221184 | 204800 | 100M | EFI System |

Format SD Card to GPT format
Create partition 1 as “HiFive BBL” type
```
> sudo fdisk /dev/sd*
> n
> 1
> 4096
> 8191
> t
> 108
```
Create partition 2 as “HiFive FSBL” type
```
> n
> 2
> 8192
> 16383
> t
> 2
> 107
```
Create partition 3 as “EFI System” type
```
> n
> 3
> 614400
> 221184
> t
> 3
> 1
```
Write the partition format to SD Card
```
> w
```
3. Download images into each SD Card partition
```
> sudo dd if=u-boot-spl.bin.normal.out of=/dev/sd*1 bs=4096 oflag=direct
> sudo dd if=JH7110.fd of=/dev/sd*2 bs=4096 oflag=direct
> sudo dd if=linux.iso of=/dev/sd*3 bs=4096 oflag=direct
```
> u-boot-spl.bin.normal.out - Can get from “1. Prerequisite” section

> JH7110.fd – Can get from “3. Building EDK2 and EDK2-Platform code” section

> Linux.iso - Can get from “1. Prerequisite” section

> Replace "*" with the character of your SD Card path

## 5. Flash image into eMMC (optional)
Setup TFTP server:

1. Download TFTP tool with this [link](https://tftpd64.software.informer.com/)
2. Identify the server ethernet IP address in the TFTP64 tool.

![image](https://user-images.githubusercontent.com/132041056/235088767-52807613-8469-45b6-b9ae-e56a594f451f.png)

3. Browse the images files folder using TFTP64 tool:
* Click the “Browse” icon in the tool.
* Search for the folder containing all the images.
* Click “Show Dir” to view all the files in the selected folder.
* Make sure all the files are present as shown in Figure below:

![image](https://user-images.githubusercontent.com/132041056/235088987-2f14ef14-4826-4795-ae6b-b42e66f9328f.png)

Perform the following to flash UEFI, U-Boot SPL and Linux image into eMMC:
1. Set board to boot from “Flash” 
Note: Make sure Flash have working U-Boot if not, refer to [here](https://doc-en.rvspace.org/VisionFive2/SDK_Quick_Start_Guide/VisionFive2_SDK_QSG/recovering_bootloader%20-%20vf2.html).
2. Connect the board ethernet to the same router as the server.
3. Setup environment:
```
> setenv serverip 192.168.0.100
> setenv ipaddr 192.168.0.101
> setenv gatewayip 192.168.0.1
```
4. Flash sdcard.img file into eMMC.
```
> tftpboot 0x90000000 192.168.0.100:sdcard.img
> mmc write 0x90000000 0x0 0x190029
```
5. Replace partition 1-2
```
> tftpboot 0x90000000 192.168.0.100:u-boot-spl.bin.normal.out
> mmc write 0x90000000 0x1000 0x1000
> tftpboot 0x90000000 192.168.0.100:JH7110.fd
> mmc write 0x90000000 0x2000 0x2000
```
> u-boot-spl.bin.normal.out - Can get from “1. Prerequisite” section

> JH7110.fd – Can get from “3. Building EDK2 and EDK2-Platform code” section

## 6. Connect FTDI to Starfive VisionFive2 board
Connect the jumper wire between the USB-to-Serial converter and the Debug pins of VisionFive 2 40-pin GPIO header. The following figure is an example:

![image](https://user-images.githubusercontent.com/132041056/235090044-87c3e54a-e63b-4b9f-9067-e409abd09112.png)

## 7. Start TeraTerm
1. Download Tera Term with this [link](https://osdn.net/projects/ttssh2/releases/)
2. Setup Tera Term:

![image](https://user-images.githubusercontent.com/132041056/235090180-3b7c87fd-f0c3-4d61-bea5-feda65a7c585.png)

![image](https://user-images.githubusercontent.com/132041056/235090195-b295813d-17de-4c29-900e-456c3f83b2a7.png)

## 8. Boot UEFI Shell in Starfive VisionFive2 board
1. Set board to boot from “SD Card” or "eMMC" if mounted


![image](https://user-images.githubusercontent.com/132041056/236396430-1cf57777-7033-4117-85cf-c16e4471aaef.png)
> Note: If boot from eMMC, hold the reset button more than 3 second to reset the board.

2. Power up the board
3. List all and read mapped partitions in SD Card and eMMC (if mounted)
```
> map -r
> FS0:
> ls
```
Result:

![image](https://user-images.githubusercontent.com/132041056/235090723-fa113113-65b9-4a4d-b391-89be3ae2b60f.png)

## 9. Booting Linux in Starfive VisionFive2 board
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

