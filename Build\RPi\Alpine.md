> ℹ️ Consider this a pre-release guide.

# Setting up the host.
Get yourself an [Alpine](https://alpinelinux.org/downloads/) install (hard disk, VM, docker... up to you!).

This is for your **host** system - do not get the RPi version (...yet).

## Cross-compiler sysroot

> ℹ️ The guide assumes an RPi2 Model B setup (armv7). Replace with aarch64 for a more recent model.

Create a sysroot that will contain all the arm packages:
```sh
# Run as root.
mkdir /sysroot
# Init the sysroot
apk --root /sysroot --initdb --arch armv7 add
# Copy repositories
cp /etc/apk/repositories /sysroot/etc/apk/
# Get trust keys (so we don't have to 'allow untrusted' each time)
apk --root /sysroot --allow-untrusted add alpine-keys
# Get development packages
apk --root /sysroot add build-base sfml-dev mesa-dev
```

## Host compiler
On the host, we are going to use Clang and llvm.
First off download the necessary packages

```sh
# Run as root
apk add clang lld git cmake ninja llvm
```

## CMake toolchain
Now we need a CMake toolchain for our cross-compiler.
Create a file `rpi2b.cmake` with the following contents:
```cmake
set(CMAKE_SYSROOT /sysroot)
set(CMAKE_SYSTEM_NAME Linux)
set(CMAKE_SYSTEM_PROCESSOR armv7)
set(CMAKE_CROSSCOMPILING ON)
set(triple armv7-alpine-linux-musleabihf)

# https://en.wikipedia.org/wiki/Raspberry_Pi#Specifications
# Pi 2B: Cortex-a7
# Pi 2B 1.2: Cortex-a53
# Pi 3B(+): cortex-a53
set(arch_flags "-mcpu=cortex-a7 -mfpu=neon-vfpv4 -mfloat-abi=hard")

set(CMAKE_C_COMPILER clang)
set(CMAKE_C_COMPILER_TARGET ${triple})
set(CMAKE_CXX_COMPILER clang++)
set(CMAKE_CXX_COMPILER_TARGET ${triple})

set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} ${arch_flags}")
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} ${arch_flags}")

set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} -fuse-ld=lld")
set(CMAKE_SHARED_LINKER_FLAGS "${CMAKE_SHARED_LINKER_FLAGS} -fuse-ld=lld")
```

# Building

With the host setup, we can build!
Refer to the [Build] guide for up-to-date information but it should look like this:

```sh
git clone https://github.com/daid/EmptyEpsilon
git clone https://github.com/daid/SeriousProton
mkdir build_pi
cd build_pi
cmake -G Ninja -DCMAKE_TOOLCHAIN_FILE=path/to/rpib.cmake -DSERIOUS_PROTON_DIR=../SeriousProton -DCMAKE_BUILD_TYPE=Release ../EmptyEpsilon
ninja EmptyEpsilon
```

## Current build caveats (2021-02-10)
As of this writing there are a couple minor tweaks to be able to build with this setup:
  * in `EmptyEpsilon/src/hardware/serialDriver.cpp`, remove the `__THROW` on the functions somewhere around the top (it's a gcc extension)
  * in `src/glObjects.h` add `#include <cstddef>` somewhere at the top of the file

# Setting up the Pi

> ⚠️ Follow closely! We are going to do a sys install to reclaim RAM.


You will need an SD card of at least 512MB (1GB if you want a remote debugger).
Format your SD card with two partitions:
  * a 128MB bootable FAT.
  * The rest as ext4 (or leave as free space)

Download [Alpine's Raspberry Pi](https://alpinelinux.org/downloads/).
Extract the tarball on the bootable FAT.
At the root of the SD FAT partition, create a `usercfg.txt` with the following contents:
```
# Enable audio
dtparam=audio=on

# 3D hardware acceleration
dtoverlay=vc4-fkms-v3d
gpu_mem=128

# If you need this, ymmv:
#disable_overscan=1
```

Eject from your host computer and boot up the Pi with it.

## Initial setup
Run the initial setup through `setup-alpine`.
I recommend using busybox for ntp and dropbear for ssh.

** ⚠️  Say `none` to the _last two_ questions (store config and apk cache) ⚠️ **

## Sys install (persistence)
Alpine on the Pi is a ram-based OS. We are going to make it persistent.

Mount your second partition:
```sh
mount /dev/mmcblk0p2 /mnt
export FORCE_BOOTFS=1
setup-disk -m sys /mnt
```

This should fill up the partition with your system.
edit the `fstab` **on the *future* partition**: `/mnt/etc/fstab`:

```
/dev/mmcblk0p1 /media/mmcblk0p1 vfat defaults 0 0
/media/mmcblk0p1 /boot none defaults,bind 0 0
```
We are going to need to make changes to the current boot partition.

```sh
mount -o remount,rw /media/mmcblk0p1
cp -r /mnt/boot/* /media/mmcblk0p1/boot/

rm -rf /mnt/boot
```

Edit `/media/mmcblk0p1/cmdline.txt` add `root=/dev/mmcblk0p2` to the arguments.

Now `reboot`, and you should be on a system taking very little ram running from the SD card.

## Setting up the system.
Install the necessary packages to run the game:

```sh
# The following to run the game
setup-xorg-base
apk add mesa-dri-vc4 mesa-egl sfml alsa-utils alsaconf alsa-lib

# This to copy the build over SSH
apk add dropbear-scp
```

Setup a user for your screen (unless you enjoy running stuff as root):
```sh
adduser eescreen
addgroup eescreen audio
```

## Updating from SSH
Remember the cross-compiler host?
From it, you can scp the necessary files:
```sh
# Assuming you're in the `build_pi` folder.
scp -r EmptyEpsilon ../EmptyEpsilon/packs ../EmptyEpsilon/resources ../EmptyEpsilon/scripts eescreen@<pi_address>:
```

## Running the game
Create a `~/.xinitrc`:
```sh
#!/bin/sh
cd $HOME
exec ./EmptyEpsilon
```

Now call `startx` and voila!

## Auto start
If you want to auto start, edit `/etc/inittab`:
```
tty1::respawn:/bin/login -f eescreen
```

Add a `~eescreen/.profile`:
```sh
#!/bin/sh
exec startx
```

The pi will log right into the game on boot.

# References
* [CMake Toolchains doc](https://cmake.org/cmake/help/latest/manual/cmake-toolchains.7.html#cross-compiling-for-linux)
* [Alpine Raspberry Pi](https://wiki.alpinelinux.org/wiki/Raspberry_Pi) for the initial setup.
* [LLVM Cross-Compiling guide](https://llvm.org/docs/HowToCrossCompileLLVM.html)
* [Cross-Compiling C++ with CMake](https://mologie.github.io/blog/programming/2017/12/25/cross-compiling-cpp-with-cmake-llvm.html)
* [Tutorial: 64-bit Alpine Linux Desktop on the Raspberry Pi 4](https://www.maxocull.com/2019/12/25/Alpine-Desktop-on-the-Raspberry-Pi-4/)
* [Alpine Linux Kiosk](https://dev.to/nesterow/setup-minimal-kiosk-environment-with-alpine-linux-27b)