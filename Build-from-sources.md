## Table of Contents
- [OS X](https://github.com/daid/EmptyEpsilon/wiki/Build-from-sources#os-x)
- [Linux - Debian 8/Raspbian](https://github.com/daid/EmptyEpsilon/wiki/Build-from-sources#linux-debian-8raspbian)
- [Linux - Fedora 23+](https://github.com/daid/EmptyEpsilon/wiki/Build-from-sources#linux-fedora-23)
- [Windows](https://github.com/daid/EmptyEpsilon/wiki/Build-from-sources#windows) (todo)
- [Android](https://github.com/daid/EmptyEpsilon/wiki/Build-from-sources#android) (todo)

### OS X

Install the [Homebrew](http://brew.sh/) package manager to get couple of dependencies before you compiling EmptyEpsilon.

Install `cmake` and SFML to compile your code and the `smfl` dependency that EmptyEpsilon needs. If you don't have `git`, you can also install it via `brew`.

```
brew install cmake sfml
```

Create a new directory named `emptyepsilon` where the game sources will be fetched and download SeriousProton (game engine) and EmptyEpsilon (the actual game).

```
mkdir -p emptyepsilon && cd emptyepsilon

git clone git@github.com:daid/SeriousProton.git
git clone git@github.com:daid/EmptyEpsilon.git
```

Go to the `EmptyEpsilon` directory and compile the game.

```
cd EmptyEpsilon

cmake CMakeLists.txt -DSERIOUS_PROTON_DIR=../SeriousProton/
make && make install
```

To open the game in debug mode from a terminal, run:

```
EmptyEpsilon.app/Contents/MacOS/EmptyEpsilon
```

### Linux (Debian 8/Raspbian)

Debian required packages for compiling:

```
sudo apt-get install git build-essential libx11-dev cmake libxrandr-dev mesa-common-dev libglu1-mesa-dev libudev-dev libglew-dev libjpeg-dev libfreetype6-dev libopenal-dev libsndfile1-dev libxcb1-dev libxcb-image0-dev
```

As SFML is outdated on Debian 8 and Raspbian, it is recommended to [build SFML from source](http://www.sfml-dev.org/tutorials/2.3/compile-with-cmake.php). Note that SFML has [additional dependencies](http://www.sfml-dev.org/tutorials/2.3/compile-with-cmake.php#installing-dependencies) that might need to be installed first.

```
wget http://www.sfml-dev.org/files/SFML-2.3.2-sources.zip
unzip SFML-2.3.2-sources.zip
cd SFML-2.3.2
cmake .
make
sudo make install
sudo ldconfig
```

Build and install the game from source:

```
mkdir -p emptyepsilon && cd emptyepsilon

git clone git@github.com:daid/SeriousProton.git
git clone git@github.com:daid/EmptyEpsilon.git

cd EmptyEpsilon

mkdir -p _build
cd _build
cmake .. -DSERIOUS_PROTON_DIR=$PWD/../../SeriousProton/
make
sudo make install
```

**NOTE:**  The build process for Ubuntu 16.04 (Xenial) is similar to Debian's, except that Ubuntu 16.04 ships SFML 2.3.2 in the base repos as the `libsfml-dev` package, so you don't need to build it separately.

**NOTE:**  As of 5/8/2016, while the software builds on Raspbian and runs (provided the experimental OpenGL extension is enabled), it reliably crashes after a few seconds of gameplay, at least as a server on Pi 2.

### Linux (Fedora 23+)

A compatible version of SFML is available in the main Fedora repositories. Pulling in the SFML-devel and GLU-devel packages seems to bring in the necessary dependencies:

```
dnf install SFML-devel mesa-libGLU-devel
```

Otherwise, proceeding as above will work. It might also help to set additional variables to ensure compatibility with the official downloads:

```
mkdir -p emptyepsilon && cd emptyepsilon

git clone git@github.com:daid/SeriousProton.git
git clone git@github.com:daid/EmptyEpsilon.git

cd EmptyEpsilon

mkdir -p _build
cd _build
cmake .. -DSERIOUS_PROTON_DIR=$PWD/../../SeriousProton/ -DCPACK_PACKAGE_VERSION="2016.05.07" -DCPACK_PACKAGE_VERISON_MAJOR=2016 -DCPACK_PACKAGE_VERSION_MINOR=05 -DCPACK_PACKAGE_VERSION_PATCH=07
make
sudo make install
```

(If setting these variables doesn't set the package version, see [issue #221](https://github.com/daid/EmptyEpsilon/issues/221#issuecomment-217778798).)

### Windows

TODO

### Android

**Copied from the [Android build Readme.md](https://github.com/daid/EmptyEpsilon/blob/master/android/Readme.md). Might need updating.**

Building the Android version is a bit of a hassle right now.

First, you need the following:

-   Android NDK
-   Android SDK
-   SFML-2.3.1 sources
-   EmptyEpsilon sources
-   SeriousProton sources

Next, [patch SFML-2.3.1 it to prevent a crash bug](http://en.sfml-dev.org/forums/index.php?topic=18581.0).

Finally, build SFML for Android by following [its tutorial](https://github.com/SFML/SFML/wiki/Tutorial:-Building-SFML-for-Android).

For reference, I've used Linux and installed the Android NDK and SDK in `$HOME/android`.

I've then built SFML-2.3.1 with the following commands:

```
export PATH=$PATH:$HOME/android/android-sdk-linux/tools:$HOME/android/android-sdk-linux/platform-tools:$HOME/android/android-ndk-r10e
export ANDROID_NDK=$HOME/android/android-ndk-r10e
mkdir build_armeabi-v7a
cd build_armeabi-v7a
cmake -DANDROID_ABI=armeabi-v7a -DCMAKE_TOOLCHAIN_FILE=../cmake/toolchains/android.toolchain.cmake ..
make -j 3
make install
```

You might need to adjust the NDK paths according to its current version.

To test this, I highly recommend building the SFML Android example first:

```
cd SFML-2.3.1/examples/android
android update project --name Example --target "android-16" --path .
ndk-build
ant debug
```

Install the resulting `bin/Example-debug.apk` to your device to test it. (Uninstall it afterward, as it tends to drain your battery.)

Finally, build EmptyEpsilon:

```
cd EmptyEpsilon/android
android update project --name EmptyEpsilon --target "android-16" --path .
ndk-build
and debug
```