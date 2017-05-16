These are the instructions on how to fuzz the x86_64 kernel in a QEMU with Ubuntu 14.04 on the host machine and Debian Wheezy in the QEMU instances.

## GCC

``` bash
svn checkout svn://gcc.gnu.org/svn/gcc/trunk $GCC
cd $GCC
svn ls -v ^/tags | grep gcc_6_1_0_release
svn up -r 235474
mkdir build
mkdir install
cd build/
sudo apt-get install flex bison libc6-dev libc6-dev-i386 linux-libc-dev linux-libc-dev:i386 libgmp3-dev libmpfr-dev libmpc-dev
../configure --enable-languages=c,c++ --disable-bootstrap --enable-checking=no --with-gnu-as --with-gnu-ld --with-ld=/usr/bin/ld.bfd --disable-multilib --prefix=$GCC/install/
make -j64
make install
```

## Kernel

``` bash
git clone https://github.com/torvalds/linux.git $KERNEL
cd $KERNEL
make defconfig
make kvmconfig
# Edit .config to set CONFIG_KCOV=y
# Edit .config to set CONFIG_DEBUG_INFO=y
# Edit .config to set CONFIG_KASAN=y
make oldconfig
# Select KASAN_INLINE when prompted, leave other options default
make CC='$GCC/install/bin/gcc' -j64
```

You might also want to enable some other kernel configs as described [here](https://github.com/google/syzkaller/wiki/Kernel-configs).

## Image

Install debootstrap:
``` bash
sudo apt-get install debootstrap
```

Use [this script](https://github.com/google/syzkaller/blob/master/tools/create-image.sh) to create a minimal Debian-wheezy Linux image.
If you need additional packages or tools modify the script according to your needs.

To install other packages (not required to run syzkaller):
``` bash
sudo chroot wheezy /bin/bash -c "apt-get install -y curl tar time strace gcc make sysbench git vim screen usbutils"
```

To install Trinity (not required to run syzkaller):
``` bash
sudo chroot wheezy /bin/bash -c "mkdir -p ~; cd ~/; wget https://github.com/kernelslacker/trinity/archive/v1.5.tar.gz -O trinity-1.5.tar.gz; tar -xf trinity-1.5.tar.gz"
sudo chroot wheezy /bin/bash -c "cd ~/trinity-1.5 ; ./configure.sh ; make -j16 ; make install"
```

To install perf (not required to run syzkaller):
``` bash
cp -r $KERNEL wheezy/tmp/
sudo chroot wheezy /bin/bash -c "apt-get install -y flex bison python-dev libelf-dev libunwind7-dev libaudit-dev libslang2-dev libperl-dev binutils-dev liblzma-dev libnuma-dev"
sudo chroot wheezy /bin/bash -c "cd /tmp/linux/tools/perf/; make"
sudo chroot wheezy /bin/bash -c "cp /tmp/linux/tools/perf/perf /usr/bin/"
rm -r wheezy/tmp/linux
```

## QEMU

``` bash
sudo apt-get install kvm qemu-kvm
```

Test QEMU:
``` bash
qemu-system-x86_64 \
  -hda $IMAGE/wheezy.img \
  -m 2G \
  -smp 2 \
  -net user,hostfwd=tcp::10021-:22 -net nic \
  -nographic \
  -kernel $KERNEL/arch/x86/boot/bzImage \
  -append "console=ttyS0 root=/dev/sda debug earlyprintk=serial slub_debug=QUZ"\
  -enable-kvm \
  -pidfile vm.pid \
  2>&1 | tee vm.log
```

To ssh to QEMU instance:
``` bash
ssh -i $IMAGE/ssh/id_rsa -p 10021 -o "StrictHostKeyChecking no" root@localhost
```

To kill QEMU instance:
``` bash
kill $(cat vm.pid)
```

## Go & syzkaller

https://github.com/google/syzkaller#syzkaller