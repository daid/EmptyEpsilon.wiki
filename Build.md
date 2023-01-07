## Table of Contents

-   [A Note About Version Numbers](#a-note-about-version-numbers)
-   [Windows](#windows)
-   [Linux](#linux)
-   [Android](#android)
-   [macOS/OS X](#macosos-x)

### A Note About Version Numbers

In order to communicate with each other, the server and all clients need to share the same version number. Servers and clients whose version numbers are `0` bypass this check. In any case, they might not function properly with each other if built from different codebases.

If you intend to play using the official builds, for example, ensure that you're on the same codebase by checking out the release tag. You can see these tags [here](https://github.com/daid/EmptyEpsilon/tags) or by typing `git tag --sort -v:refname`. You also should override the version numbering in the build scripts, as by default the current **compile** date (not the tag/release/etc.) is used to generate the version number.

For example, to create builds which share the same codebase with the February 18th 2020 official builds, check out the corresponding release tag, being in the SeriousProton and EmptyEpsilon directory:
```
cd SeriousProton
git checkout EE-2020.02.18
cd ../EmptyEpsilon
git checkout EE-2020.02.18
```

It is easy enough, regardless of which platform/OS you are using, to add some defines to the end of the CMake command in the build process and override the version number which will be generated.

Following the example above, add the following defines to the end of the relevant CMake line (after a space):

```
-DCPACK_PACKAGE_VERSION_MAJOR=2020 -DCPACK_PACKAGE_VERSION_MINOR=02 -DCPACK_PACKAGE_VERSION_PATCH=18
```

Those who wish to explore other options for setting the version number should see [issue #221](https://github.com/daid/EmptyEpsilon/issues/221#issuecomment-217778798) for further discussion.

### Debug builds

To enable debug features in a build, add a build type define to the relevant CMake line:

```
-DCMAKE_BUILD_TYPE="Debug"
```

For details, see [[the Debug build page|Build\Debug]].
An alternative to debug that could help find problems, but won't abruptly stop the server on certain conditions:
```
-DCMAKE_BUILD_TYPE=RelWithDebInfo
```
"Release with debug info" creates a release but has enough stack trace information that if an error occurs, it is a bit easier to track down. It's not quite as rigorous as plain Debug.

### Windows

Build from source for a Windows target:

- [[Windows|Build\Windows]]
- [[Windows using MSVC|Build\Windows-with-MSVC]]
- [[Windows Subsystem for Linux|Build\Windows-on-WSL]]
- [[Debian Linux|Build\Windows-on-Linux]]

If builds fail with "Fatal error: Windows.h: No such file or directory", see [discord/gamesdk-and-dispatch issue #100](https://github.com/discord/gamesdk-and-dispatch/issues/100) for workarounds.

### Linux

Build from source for a Linux target:

- [[Debian Linux|Build\Linux\Debian]] for any Debian-based distribution, including Debian, Ubuntu, and Raspbian for the Raspberry Pi
- [[Alpine Linux for Raspberry Pi|Build\RPi\Alpine]]
- [[Alpine Linux (general)|Build\Alpine]]
- [[Fedora Linux|Build\Linux\Fedora]]
- [[OpenSuSE Linux|Build\Linux\OpenSuSE]]
- [[Nix/NixOS|Build\Linux\Nix]] for systems with [[Nix|https://nixos.org/nix]] (package manager) installed or for NixOS

### Android

[[Android build instructions|Build\Android]]

### macOS/OS X

[[macOS/OS X instructions|Build\macOS]]