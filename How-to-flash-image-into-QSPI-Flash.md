# Flash image into QSPI flash

## Start TeraTerm
1. Download Tera Term with this [link](https://osdn.net/projects/ttssh2/releases/)
2. Setup Tera Term:

![image](https://user-images.githubusercontent.com/132041056/235090180-3b7c87fd-f0c3-4d61-bea5-feda65a7c585.png)

![image](https://user-images.githubusercontent.com/132041056/235090195-b295813d-17de-4c29-900e-456c3f83b2a7.png)

## Prepare board for flashing
1. Download the latest recovery image from [here](https://github.com/starfive-tech/Tools/tree/master/recovery)
1. Set VisionFive2 board to recovery mode

![image](https://github.com/starfive-tech/edk2/assets/132041056/0069d1ad-3368-4a07-8fd2-3c178d9305c3)

2. Power up the board
3. Load recovery image

![image](https://github.com/starfive-tech/edk2/assets/132041056/88a06be7-dd33-43b7-97ff-debf26c88812)

4. Greet with recovery menu as shown below

![image](https://github.com/starfive-tech/edk2/assets/132041056/fc4d553c-a236-42d8-8957-9a4acbcbecb1)

5. Select option "0" to flash U-Boot SPL image into flash
6. Send "u-boot-spl.bin.normal.out" using the similar step as "Step 3" above
7. Select option "2" to flash UEFI image into flash
8. Send "JH7110.fd" using the similar step as "Step 3" above
> Image files can build from quick start guide [here](https://github.com/starfive-tech/edk2/wiki/Quick-Start-Guide) or download from release page [here](https://github.com/starfive-tech/edk2/releases)
