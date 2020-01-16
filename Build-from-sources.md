## Table of Contents

-   [A Note About Version Numbers](#a-note-about-version-numbers)
-   [OS X](#os-x)
-   [Linux - Debian 9/Raspbian](#linux-debian-9raspbian)
-   [Linux - Fedora 23+](#linux-fedora-23)
-   [Linux - OpenSuSE 42.2](#linux-opensuse-422)
-   [Windows (using CMake)](#windows-using-cmake) (todo)
-   Windows (using vscode over CMake) - [See This gist](https://gist.github.com/amir-arad/169993b47e97034277e0e5dfe18b1397)
-   [Android](#android) (todo)

### A Note About Version Numbers

In order to communicate with each other, the server and all clients need to share the same version number.

If you are intending to play with machines using the official builds, for example, you will want to ensure you override the version numbering in the build scripts, as by default the current **compile** date (not the tag/release/etc.) is used to generate the version number.

It is easy enough, regardless of which platform/OS you are using, to add some defines to the end of the CMake command in the build process and override the version number which will be generated.

For example, to create builds which share the same version with the May 6th 2017 official builds, add the following defines to the end of the relevant CMake line (after a space):

```
-DCPACK_PACKAGE_VERSION_MAJOR=2017 -DCPACK_PACKAGE_VERSION_MINOR=05 -DCPACK_PACKAGE_VERSION_PATCH=06
```

Those who wish to explore other options for setting the version number should see [issue #221](https://github.com/daid/EmptyEpsilon/issues/221#issuecomment-217778798) for further discussion.

### OS X

> NOTE: Windows binaries also perform well on macOS as both clients and server, including station transparency effects, when run with [Wine 4+](https://www.winehq.org/) (`brew cask install wine-stable` if Homebrew is installed). Followup: in macOS 10.15, Catalina, 32bit application support was scrapped. Wine may or may not handle EE under Catalina

Make sure you have xcode installed
```
    xcode-select --install
```
Install the [Homebrew](http://brew.sh/) package manager to install some dependencies before compiling EmptyEpsilon.

Install `cmake` and SFML to compile your code and the `smfl` dependency that EmptyEpsilon needs. If you don't have `git`, you can also install it via `brew`.

    brew install cmake sfml

Create a new directory named `emptyepsilon` where the game sources will be fetched, and download SeriousProton (game engine) and EmptyEpsilon (the actual game).

```
mkdir -p emptyepsilon && cd emptyepsilon

git clone git@github.com:daid/SeriousProton.git
git clone git@github.com:daid/EmptyEpsilon.git
```

_Note:_ to get the source anonymously (if you don't have a github account), use these two instructions instead:
```
git clone https://github.com/daid/SeriousProton.git
git clone https://github.com/daid/EmptyEpsilon.git
```

Go to the `EmptyEpsilon` directory and compile the game.

```
cd EmptyEpsilon

cmake CMakeLists.txt -DSERIOUS_PROTON_DIR=../SeriousProton/
make && make install
```

To open the game in debug mode from a terminal, run:

    EmptyEpsilon.app/Contents/MacOS/EmptyEpsilon

Note that the compiled app will need Homebrew `cmake` and `sfml` packages installed locally in order to run.

### Linux (Debian 9/Raspbian)

Debian required packages for compiling:

```
sudo apt-get install git build-essential libx11-dev cmake \
  libxrandr-dev mesa-common-dev libglu1-mesa-dev \
  libudev-dev libglew-dev libjpeg-dev libfreetype6-dev \
  libopenal-dev libsndfile1-dev libxcb1-dev \
  libxcb-image0-dev cmake gcc g++
```

Install libsfml-dev < 2.3.2

```
sudo apt-get install libsfml-dev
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

_Note:_ to change the version number to the one of a particular release version (2018.11.16 for example), use this cmake instead:
```
cmake .. -DSERIOUS_PROTON_DIR=$PWD/../../SeriousProton/ -DCPACK_PACKAGE_VERSION_MAJOR=2018 -DCPACK_PACKAGE_VERSION_MINOR=11 -DCPACK_PACKAGE_VERSION_PATCH=16
```

SFML is outdated on Debian 8 (Jessie) it is recommended to [build SFML from source](http://www.sfml-dev.org/tutorials/2.3/compile-with-cmake.php). Note that SFML has [additional dependencies](http://www.sfml-dev.org/tutorials/2.3/compile-with-cmake.php#installing-dependencies) that might need to be installed first.

```
wget http://www.sfml-dev.org/files/SFML-2.3.2-sources.zip
unzip SFML-2.3.2-sources.zip
cd SFML-2.3.2
cmake .
make
sudo make install
sudo ldconfig
```

**NOTE:** The build process for Ubuntu 16.04 (Xenial) and 18.04 (Bionic) is similar to Debian's, except that Ubuntu ships in the base repos as the `libsfml-dev` package (SFML 2.3.2 in 16.04, SFML 2.4.2 in 18.04), so you don't need to build it separately.

To build a Windows target, also install `mingw-w64`, download or build SFML libraries for Windows, build DrMingW (for debug builds), and provide relevant paths as parameters to `cmake` (such as `-DCMAKE_TOOLCHAIN_FILE="$PWD/../cmake/mingw
.toolchain"` and `-DSFML_ROOT="$PWD/../../SFML-2.4.2/win32"`).

**NOTE:**  As of 5/8/2016, while the software builds on Raspbian and runs (provided the experimental OpenGL extension is enabled), it reliably crashes after a few seconds of gameplay, at least as a server on Pi 2.

#### Windows Subsystem for Linux on Windows 10, using Ubuntu

You can follow the same process to build EmptyEpsilon using the Ubuntu Windows Store app. Installing the Windows Subsystem for Linux requires additional setup, which depends on your Windows version. For details, see the [MSDN docs](https://msdn.microsoft.com/en-us/commandline/wsl/install-win10).

Linux targets build but won't run in WSL, even as a headless server. Windows targets build and run as expected.

### Linux (Fedora 23+)

A compatible version of SFML is available in the main Fedora repositories. Pulling in the SFML-devel and GLU-devel packages seems to bring in the necessary dependencies:

```
dnf install SFML-devel mesa-libGLU-devel
```

Otherwise, proceeding as above will work. It might also help to set additional variables (See "A Note About Version Numbers")

```
mkdir -p emptyepsilon && cd emptyepsilon

git clone git@github.com:daid/SeriousProton.git
git clone git@github.com:daid/EmptyEpsilon.git

cd EmptyEpsilon

mkdir -p _build
cd _build
cmake .. -DSERIOUS_PROTON_DIR=$PWD/../../SeriousProton/ -DCPACK_PACKAGE_VERSION="2016.05.07" -DCPACK_PACKAGE_VERSION_MAJOR=2016 -DCPACK_PACKAGE_VERSION_MINOR=05 -DCPACK_PACKAGE_VERSION_PATCH=07
make
sudo make install
```

(If setting these variables doesn't set the package version, see [issue #221](https://github.com/daid/EmptyEpsilon/issues/221#issuecomment-217778798).)

### Linux (opensuse 42.2)

The following builds a server on opensuse which the client version 2017-05-06 can connect to.

```
sudo zypper install git cmake make gcc gcc-g++ sfml2-devel

cd ~/wherever
git clone https://github.com/daid/EmptyEpsilon.git
git clone https://github.com/daid/SeriousProton.git

cd EmptyEpsilon
mkdir builddir
cd builddir

cmake .. -DSERIOUS_PROTON_DIR=$PWD/../../SeriousProton/ -DCPACK_PACKAGE_VERSION="2017.05.06" -DCPACK_PACKAGE_VERSION_MAJOR=2017 -DCPACK_PACKAGE_VERSION_MINOR=05 -DCPACK_PACKAGE_VERSION_PATCH=06
make

sudo make install

```

### Windows (using CMake)

INCOMPLETE

1.  Install CMake.
    
    CMake can be downloaded from https://cmake.org/download/ .  Empty Epsilon has been developed assuming 32 bit compiling so use the 32 bit CMake.  During installation the installer will ask if you want to add CMake to your path, doing so will make compiling easier to do later.

2.  Clone repositories.

    1.  Create a folder to hold EmptyEpsilon's code and components.

        For example, I'll put everything in a folder named `EE`.

    2.  Clone <https://github.com/daid/EmptyEpsilon> and <https://github.com/daid/SeriousProton> into subfolders of `EE`.

...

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