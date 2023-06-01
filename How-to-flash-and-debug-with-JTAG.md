
## Start TeraTerm
1. Download Tera Term with this [link](https://osdn.net/projects/ttssh2/releases/)
2. Setup Tera Term:

![image](https://user-images.githubusercontent.com/132041056/235090180-3b7c87fd-f0c3-4d61-bea5-feda65a7c585.png)

![image](https://user-images.githubusercontent.com/132041056/235090195-b295813d-17de-4c29-900e-456c3f83b2a7.png)

## Connect JTAG According to Table 1 Below
Table 1: JTAG Pin Connection 
| JTAG Pins | 40-Pin Number | VisionFive2 (JH7110) |
|-----------|---------------|----------------------|
| JTAG TDO  | 40 | GPIO44 |
| JTAG TCK  | 37 | GPIO60 |
| JTAG TDI  | 38 | GPIO61 |
| JTAG TMS  | 35 | GPIO63 |
| JTAG TRSTN| 36 | GPIO36 |
> Debugger used "Olimex Tiny-H"

## Create U-Boot SPL for debugging
1. Download and unzip "debug_tools.zip" from [here](https://github.com/starfive-tech/edk2/releases)
2. Apply "0001-U-Boot_SPL_debug.patch" patch into U-Boot project
```
cd <uboot project folder>
git apply < 0001-U-Boot_SPL_debug.patch
```
3. Recompile U-Boot SPL (can refer [here](https://github.com/starfive-tech/edk2/wiki/How-to-create-u-boot-spl.bin.normal.out))
4. Flash U-Boot SPL into the boot device of your choice ([SD Card](https://github.com/starfive-tech/edk2/wiki/How-to-flash-image-into-SD-Card), [QSPI Flash](https://github.com/starfive-tech/edk2/wiki/How-to-flash-image-into-QSPI-Flash), or [eMMC](https://github.com/starfive-tech/edk2/wiki/How-to-flash-image-into-eMMC))
5. Select the boot device (refer to [here](https://github.com/starfive-tech/edk2/wiki/How-to-flash-image-into-eMMC))
6. Power up the board and TeraTerm will display the following message:

![image](https://github.com/starfive-tech/edk2/assets/132041056/31d42c65-4c89-4c96-bfa5-5841d706ba16)

## Connect to VisionFive 2
1. Download and unzip "debug_tools.zip" from [here](https://github.com/starfive-tech/edk2/releases)
2. Copy JH7110.fd to the same folder as debug_tools
> Refer here [download](https://github.com/starfive-tech/edk2/releases) or [build](https://github.com/starfive-tech/edk2/wiki/Quick-Start-Guide) JH7110.fd
2. Launch the terminal and run OpenOCD
```
./openocd.exe -f VisionFive2_JTAG.cfg
```
> if you meet error(s) when running the above command. Please check if "ftdi serial" is set correctly

![image](https://github.com/starfive-tech/edk2/assets/132041056/5c192411-f0c3-42e8-b5a0-a3456a56dc3b)

3. Run "riscv64-unknown-elf-gdb.exe"
```
target remote: 3333
set $pc=0x40000000
c
```
> Refer [here](https://www.tutorialspoint.com/gnu_debugger/gdb_commands.htm) for GDB basic commands