# How to create u-boot-spl.bin.normal.out from scratch

## Create "linux_riscv64.efi"
1. Setup environment
```
export ARCH=riscv 
export CROSS_COMPILE= <RISCV_tool_chain>
```
> <RISCV_tool_chain> - version 10.0.2
2. Git clone VisionFive2 U-Boot repository
```
> git clone https://github.com/starfive-tech/u-boot.git
> cd u-boot
> git checkout VF2_v2.11.5
```
3. Apply patch to U-Boot
> Download patch（uboot_spl_patch.zip）from [here](https://github.com/starfive-tech/edk2/releases)
```
> cd u-boot
> git apply < 0001_u-boot_spl_edk2.patch
```
3. Compile U-Boot code
> Please refer to this [link](https://doc-en.rvspace.org/VisionFive2/SWTRM/VisionFive2_SW_TRM/compiling_the_u-boot%20-%20vf2.html)
4. Create U-Boot SPL
> Please refer to this [link](https://doc-en.rvspace.org/VisionFive2/SWTRM/VisionFive2_SW_TRM/create_spl.html)
