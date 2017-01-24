This document will detail the steps involved in setting up a Syzkaller instance fuzzing any ARM64 linux kernel of your choice.


# Create a disk image
We will use buildroot to create the disk image. You can obtain buildroot from here. Extract the tarball and perform a “make menuconfig” inside it. Choose the following options.

    Target options
	    Target Architecture - Aarch64 (little endian)
    Toolchain type
	    External toolchain - Linaro AArch64
    System Configuration
    [*] Enable root login with password
            ( ) Root password ⇐= set your password using this option
    [*] Run a getty (login prompt) after boot  --->
	    TTY port - ttyAMA0
    Target packages
	    [*]   Show packages that are also provided by busybox
	    Networking applications
	    [*] dhcpcd
	    [*] openssh
    Filesystem images
	    [*] ext2/3/4 root filesystem
	        ext2/3/4 variant - ext3
	        exact size in blocks - 6000000
	    [*] tar the root filesystem