## Table of Contents

-   [A Note About Version Numbers](#a-note-about-version-numbers)
-   [macOS/OS X](#os-x)
-   [Linux - Debian/Ubuntu/Raspbian](#linux-debianubunturaspbian)
-   [Linux - Fedora 23+](#linux-fedora-23)
-   [Linux - OpenSuSE 42.2](#linux-opensuse-422)
-   [Windows (using CMake)](#windows-using-cmake) (todo)
-   Windows (using vscode over CMake) - [See This gist](https://gist.github.com/amir-arad/169993b47e97034277e0e5dfe18b1397)
-   [Android](#android)

### A Note About Version Numbers

In order to communicate with each other, the server and all clients need to share the same version number. Servers and clients whose version numbers are `0` bypass this check but might not function properly with each other if built from different codebases.

If you intend to play using the official builds, for example, ensure that you override the version numbering in the build scripts, as by default the current **compile** date (not the tag/release/etc.) is used to generate the version number.

It is easy enough, regardless of which platform/OS you are using, to add some defines to the end of the CMake command in the build process and override the version number which will be generated.

For example, to create builds which share the same version with the May 6th 2017 official builds, add the following defines to the end of the relevant CMake line (after a space):

```
-DCPACK_PACKAGE_VERSION_MAJOR=2017 -DCPACK_PACKAGE_VERSION_MINOR=05 -DCPACK_PACKAGE_VERSION_PATCH=06
```

Those who wish to explore other options for setting the version number should see [issue #221](https://github.com/daid/EmptyEpsilon/issues/221#issuecomment-217778798) for further discussion.

### OS X

[OS X instructions](https://github.com/daid/EmptyEpsilon/wiki/Build-from-sources-OS-X)

### Linux (Debian/Ubuntu/Raspbian)

For any debian based distribution: [Build form sources Debian Linux](https://github.com/daid/EmptyEpsilon/wiki/Build-from-sources-Debian-Linux)
(This includes Debian, Ubuntu, and Rasbian for the Raspberry PI)

### Linux (Fedora 23+)

[Fedora Linux Instructions](https://github.com/daid/EmptyEpsilon/wiki/Build-from-sources-Fedora-Linux)

### Linux (opensuse 42.2)

[OpenSuSE Linux Instructions](https://github.com/daid/EmptyEpsilon/wiki/Build-from-sources-OpenSuSE-Linux)

### Windows

[Windows Instructions](https://github.com/daid/EmptyEpsilon/wiki/Build-from-sources-Windows)

### Android

[Android build Instruction](https://github.com/daid/EmptyEpsilon/wiki/Build-from-sources-Android)