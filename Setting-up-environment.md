## GCC

```
svn checkout svn://gcc.gnu.org/svn/gcc/trunk $GCC
cd $GCC
svn ls -v ^/tags | grep gcc_6_2_0_release
svn up -r 239652
mkdir build
mkdir install
cd build/
sudo apt-get install flex bison libc6-dev libc6-dev-i386 linux-libc-dev linux-libc-dev:i386 libgmp3-dev libmpfr-dev libmpc-dev
../configure --enable-languages=c,c++ --disable-bootstrap --enable-checking=no --with-gnu-as --with-gnu-ld --with-ld=/usr/bin/ld.bfd --disable-multilib --prefix=$GCC/install/
make -j64
make install
```

## Kernel

```
git clone https://github.com/torvalds/linux.git $KERNEL
cd $KERNEL
make defconfig
make kvmconfig
# Edit .config to set CONFIG_KASAN=y
# Edit .config to set CONFIG_DEBUG_INFO=y
make oldconfig
# Select KASAN_INLINE when prompted, leave other options default
make CC='$GCC/install/bin/gcc' -j64
```

You might also want to enable some other kernel configs as described [here](https://github.com/google/syzkaller/wiki/Kernel-configs).

## Image

Install debootstrap:
```
sudo apt-get install debootstrap
```

Use [this script](https://github.com/google/syzkaller/blob/master/tools/create-image.sh) to create a minimal Debian-wheezy Linux image.
If you need additional packages or tools modify the script according to your needs.

To install Trinity:
```
sudo chroot wheezy /bin/bash -c "apt-get update; apt-get -y install curl tar gcc make sysbench time"
sudo chroot wheezy /bin/bash -c "mkdir -p ~; cd ~/; wget https://github.com/kernelslacker/trinity/archive/v1.5.tar.gz -O trinity-1.5.tar.gz; tar -xf trinity-1.5.tar.gz"
sudo chroot wheezy /bin/bash -c "cd ~/trinity-1.5 ; ./configure.sh ; make -j16 ; make install"
```

To install perf:
```
cp -r $KERNEL wheezy/tmp/
sudo chroot wheezy /bin/bash -c "apt-get install -y flex bison python-dev libelf-dev libunwind7-dev libaudit-dev libslang2-dev libperl-dev binutils-dev liblzma-dev libnuma-dev"
sudo chroot wheezy /bin/bash -c "cd /tmp/ktsan/tools/perf/; make"
sudo chroot wheezy /bin/bash -c "cp /tmp/ktsan/tools/perf/perf /usr/bin/"
rm -r wheezy/tmp/ktsan
```

To install other packages:
```
sudo chroot wheezy /bin/bash -c "apt-get install -y git vim screen usbutils"
```

## QEMU

```
sudo apt-get install kvm qemu-kvm
```

TODO: test QEMU

## Go

TODO

## Syzkaller

TODO