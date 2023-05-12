# Flash image into SD Card

## Create SD Card partition manually (Optional)
> This section is optional. Skip to "Load pre-build disk image into SD Card" section to populate the SD Card using tools.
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
| /dev/sd*3 | 16384 | 221184 | 204801 | 100M | EFI System |

Format SD Card to GPT format
```
> sudo parted /dev/sd* mklabel gpt
```
> /dev/sd* – Replace “*” with the actual character of your sd card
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
> 16384
> 221184
> t
> 3
> 1
```
Write the partition format to SD Card
```
> w
```
Verify partitions
```
> sudo fdisk -l
```
Result:

![image](https://github.com/starfive-tech/edk2/assets/132041056/4c077cd1-10e7-4e6b-ab9d-cb0cfa5fc697)

## Load pre-build disk image into SD Card
> Skip this section if created the SD Card partition manually.
1. Download balenaEtcher [here](https://www.balena.io/etcher)
2. Download sdcard.img from release page [here](https://github.com/starfive-tech/edk2/releases)
3. Using balenaEtcher 

![image](https://github.com/starfive-tech/edk2/assets/132041056/760cc49c-9430-4ccc-90fc-e9788c5b930f)


## Download images into each SD Card partition
1. Locate your SD Card
```
> sudo fdisk -l
```
![image](https://user-images.githubusercontent.com/132041056/235085117-1b638d40-31e0-474c-ab29-bd0ad1dbe208.png)

> Take note that your SD Card path might be different than /dev/sdb shown in example above.

2. Execute the following command:
```
> sudo dd if=u-boot-spl.bin.normal.out of=/dev/sd*1 bs=4096 oflag=direct
> sudo dd if=JH7110.fd of=/dev/sd*2 bs=4096 oflag=direct
> sudo dd if=linux.iso of=/dev/sd*3 bs=4096 oflag=direct
```
> Latest image files can build from quick start guide [here](https://github.com/starfive-tech/edk2/wiki/Quick-Start-Guide) or download from release page [here](https://github.com/starfive-tech/edk2/releases)

> Replace "*" with the character of your SD Card path