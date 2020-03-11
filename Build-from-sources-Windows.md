Building EmptyEpsilon for windows can be done in 3 major different ways:
1. Directly on windows with CMake (Not advisable, difficult to setup)
2. [On a linux machine, by cross compiling to windows](https://github.com/daid/EmptyEpsilon/wiki/Build-from-sources-Windows-on-Linux) (Most reliable, how official releases are build)
3. [On windows by using the "Linux Subsystem for Windows"](https://github.com/daid/EmptyEpsilon/wiki/Build-from-sources-Windows-on-WSL)




***
**Old instruction, need some cleanup**



#### Windows targets

Also install these packages:

```
sudo apt-get install mingw-w64 python3-minimal p7zip-full
```

Windows builds download and build SFML from source and do not require `libsfml-dev`.

Make a directory to work from, then within it run:

```
git clone https://github.com/daid/EmptyEpsilon.git
git clone https://github.com/daid/SeriousProton.git
cd EmptyEpsilon
mkdir -p _build_win32
cd _build_win32
cmake .. -DCMAKE_TOOLCHAIN_FILE=../cmake/mingw.toolchain -DSERIOUS_PROTON_DIR=../../SeriousProton
make -j 8 package
```

See also https://github.com/gwaland/EmptyEpsilon-build-scripts for build scripts that target Windows builds on Ubuntu 16.04, 18.04, and Debian 10.

> NOTE: As of 5/8/2016, while the software builds on Raspbian and runs (provided the experimental OpenGL extension is enabled), it reliably crashes after a few seconds of gameplay, at least as a server on Pi 2.

#### Windows Subsystem for Linux on Windows 10, using Ubuntu

You can follow the same process to build EmptyEpsilon using the Ubuntu Windows Store app. Installing the Windows Subsystem for Linux requires additional setup, which depends on your Windows version. For details, see the [MSDN docs](https://msdn.microsoft.com/en-us/commandline/wsl/install-win10).

Linux targets build but won't run in WSL, even as a headless server. Windows targets build and run as expected.

***
**Old instruction, need some cleanup**


### Windows (using CMake)

INCOMPLETE

1.  Install CMake.
    
    CMake can be downloaded from https://cmake.org/download/ .  Empty Epsilon has been developed assuming 32 bit compiling so use the 32 bit CMake.  During installation the installer will ask if you want to add CMake to your path, doing so will make compiling easier to do later.

2.  Clone repositories.

    1.  Create a folder to hold EmptyEpsilon's code and components.

        For example, I'll put everything in a folder named `EE`.

    2.  Clone <https://github.com/daid/EmptyEpsilon> and <https://github.com/daid/SeriousProton> into subfolders of `EE`.

...

https://gist.github.com/amir-arad/169993b47e97034277e0e5dfe18b1397