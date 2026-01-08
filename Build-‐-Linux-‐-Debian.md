**Current as of 2026-01-08 on Debian 13 Trixie.** Also tested and confirmed on Debian 12 Bookworm.

Debian is the official build system for EmptyEpsilon releases and a recommended operating system for building EmptyEpsilon from source. These steps might also work on Debian derivatives, such as Ubuntu and Raspberry Pi OS.

For generic build instructions and additional options, see [[Build]].

## Prerequisites

Install the required packages for compiling EmptyEpsilon from source:

```
sudo apt install git build-essential cmake ninja-build zip unzip libsdl2-dev libfreetype6-dev
```

Create a working directory, then from within it run:

```
git clone https://github.com/daid/EmptyEpsilon.git
git clone https://github.com/daid/SeriousProton.git
cmake -S EmptyEpsilon -B EmptyEpsilon/_build -G Ninja
cmake --build EmptyEpsilon/_build
```

See [[Build]] for additional CMake options, such as for building releases with debugging symbols or specifying a version number.

To launch the build without installing, run:

```
(cd EmptyEpsilon && _build/EmptyEpsilon)
```

To install this build globally on your local system, run:

```
sudo cmake --build EmptyEpsilon/_build --target install
```

To build a distributable `.deb` package, run:

```
cmake --build EmptyEpsilon/_build --target package
```
sudo apt install git build-essential cmake ninja-build zip unzip libsdl2-dev libfreetype6-dev
The `package` target builds a Debian package by default. To manually specify this, add the `-DCPACK_GENERATOR=DEB` flag to the build environment step:

```
cmake -S EmptyEpsilon -B EmptyEpsilon/_build -G Ninja -DCPACK_GENERATOR=DEB
```

These steps to build a Debian package from scratch on a newly installed Debian system, as a single script:

```shell
sudo apt install git build-essential cmake ninja-build zip unzip libsdl2-dev libfreetype6-dev &&
mkdir -p emptyepsilon-compile &&
cd emptyepsilon-compile &&
git clone https://github.com/daid/EmptyEpsilon.git &&
git clone https://github.com/daid/SeriousProton.git &&
cmake -S EmptyEpsilon -B EmptyEpsilon/_build -G Ninja &&
cmake --build EmptyEpsilon/_build --target package
```

## On older distributions

⚠️ These instructions are not comprehensively tested, rely on out-of-support versions of Ubuntu, and should be used at your own risk.

If you're running on an older operating system such as Ubuntu 18, you may need to upgrade your compiler:

```
sudo apt-get install gcc-8
sudo apt-get install g++-8
```

When you run `cmake`, use prefixes to direct CMake to the updated compiler:

```
CC=gcc-8 CXX=g++-8 cmake .. -G Ninja -DSERIOUS_PROTON_DIR=$PWD/../../SeriousProton/
```

You might also need to update CMake to version 3.11. To check its version, run:

```
cmake --version
```

To update CMake, remove the previous version:

```
sudo apt remove --purge cmake
```

Next, compile and install CMake 3.11 or later from source. These instructions are for 3.20.2; the version can be replaced with 3.11.0 if newer versions won't build.

```
sudo apt install build-essential libssl-dev
wget https://github.com/Kitware/CMake/releases/download/v3.20.2/cmake-3.20.2.tar.gz
tar -zxvf cmake-3.20.2.tar.gz
cd cmake-3.20.2
./bootstrap
make 
sudo make install 
```

Next, make a soft link to the new `cmake` binary:

```
cd /usr/bin
sudo ln -s /usr/local/bin/cmake cmake
```

## Old versions of EmptyEpsilon

⚠️ Before October 2021, EmptyEpsilon and SeriousProton relied on SFML. Check [the previous instructions](https://github.com/daid/EmptyEpsilon/wiki/Build%5CLinux%5CFedora/9bf9d25da630157e5369de20bf96a52d30fea250) if you're building for an older version.
