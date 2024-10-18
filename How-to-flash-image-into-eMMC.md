# Flash image into eMMC

## Setup TFTP server:

1. Download TFTP tool with this [link](https://tftpd64.software.informer.com/)
2. Identify the server ethernet IP address in the TFTP64 tool.

![image](https://user-images.githubusercontent.com/132041056/235088767-52807613-8469-45b6-b9ae-e56a594f451f.png)

3. Browse the images files folder using TFTP64 tool:
* Click the “Browse” icon in the tool.
* Search for the folder containing all the images.
* Click “Show Dir” to view all the files in the selected folder.
* Make sure all the files are present as shown in Figure below:

![image](https://user-images.githubusercontent.com/132041056/235088987-2f14ef14-4826-4795-ae6b-b42e66f9328f.png)

## Perform the following to flash images into eMMC:
1. Set VisionFive2 board to boot from “Flash” 

![image](https://github.com/starfive-tech/edk2/assets/132041056/30d06f07-d1a5-497a-afbb-33d832e2cc50)

> Note: Make sure Flash has a working U-Boot if not, refer to [here](https://doc-en.rvspace.org/VisionFive2/SDK_Quick_Start_Guide/VisionFive2_SDK_QSG/recovering_bootloader%20-%20vf2.html).
2. Connect the board ethernet to the same router as the server.
3. Setup environment:
```
> setenv serverip 192.168.0.100
> setenv ipaddr 192.168.0.101
> setenv gatewayip 192.168.0.1
```
> Replace the above ip according to your environment
4. Flash sdcard.img file into eMMC.
```
> tftpboot 0x90000000 192.168.0.100:sdcard.img
> mmc write 0x90000000 0x0 0x190029
```
> Image files can download from release page [here](https://github.com/starfive-tech/edk2/releases)
5. Replace partition 1-2 (if required to update SPL or EDK2 image)
```
> tftpboot 0x90000000 192.168.0.100:u-boot-spl.bin.normal.out
> mmc write 0x90000000 0x1000 0x1000
> tftpboot 0x90000000 192.168.0.100:JH7110.fd
> mmc write 0x90000000 0x2000 0x2000
```
> Image files can build from quick start guide [here](https://github.com/starfive-tech/edk2/wiki/Quick-Start-Guide) or download from release page [here](https://github.com/starfive-tech/edk2/releases)