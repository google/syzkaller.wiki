TODO

## Hardware setup

http://odroid.com/dokuwiki/doku.php?id=en:usb_uart_kit

TODO: network

## Cross compiler

TODO: gcc version

http://preshing.com/20141119/how-to-build-a-gcc-cross-compiler/

## Kernel

http://forum.odroid.com/viewtopic.php?p=162045#p162045

TODO: mkimage

```
# $PREFIX is the path used while building and installing cross compiler
export PATH="$PREFIX/bin:$PATH"
export ARCH=arm64
export CROSS_COMPILE=aarch64-linux-
```

# TODO: config

```
make -j24 dtbs Image modules LOCALVERSION=-xc2
```

```
#!/bin/bash

set -eux

ls $MOUNT_PATH/boot
ls $MOUNT_PATH/rootfs

source ../environment

mkimage -A arm64 -O linux -T kernel -C none -a 0x1080000 -e 0x1080000 -n linux-next -d arch/arm64/boot/Image ../uImage

make modules_install LOCALVERSION=-xc2 INSTALL_MOD_PATH=$MOUNT_PATH/rootfs/

cp .config $MOUNT_PATH/boot/config-4.9.0-rc6-xc2-00056-g08372dd
cp ../uImage $MOUNT_PATH/boot/uImage-4.9.0-rc6-xc2-00056-g08372dd
cp ./arch/arm64/boot/dts/amlogic/meson-gxbb-odroidc2.dtb $MOUNT_PATH/boot/meson-gxbb-odroidc2-4.9.0-rc6-xc2-00056-g08372dd.dtb

sync
umount $MOUNT_PATH/boot
umount $MOUNT_PATH/rootfs
```

```
ODROIDC2-UBOOT-CONFIG

# Update the kernel version to boot to next kernel
setenv version 4.9.0-rc6-xc2-00056-g08372dd
setenv uImage uImage-${version}
setenv fdtbin meson-gxbb-odroidc2-${version}.dtb

setenv initrd_high   0xffffffff
setenv fdt_high      0xffffffff
setenv uimage_addr_r 0x01080000
setenv fdtbin_addr_r 0x01000000

# update below root=/dev/mmcblk0p2 for microsd card
# update below root=/dev/mmcblk1p2 for eMMMC card
# TODO
setenv bootargs "console=ttyAML0,115200 root=/dev/mmcblk1p2 rootwait ro fsck.fix=yes net.ifnames=0 oops=panic panic_on_warn=1"

fatload mmc 0:1 ${fdtbin_addr_r} ${fdtbin}
fatload mmc 0:1 ${uimage_addr_r} ${uImage}
bootm ${uimage_addr_r} - ${fdtbin_addr_r}
```

