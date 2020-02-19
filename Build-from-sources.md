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

> NOTE: In macOS/OS X 10.14 (Mojave) and earlier, Windows binaries also perform well on macOS as both clients and server, including station transparency effects, when run with [Wine 4+](https://www.winehq.org/) (`brew cask install wine-stable` if Homebrew is installed). 

> As of macOS 10.15 (Catalina), 32-bit applications are no longer supported. As of Feb. 2020, `wine` does not run on Catalina and `wine64` will not run EmptyEpsilon.

Make sure you have xcode installed

```
xcode-select --install
```

Install the [Homebrew](http://brew.sh/) package manager to install some dependencies before compiling EmptyEpsilon.

Install `cmake` to compile your code and the `sfml` dependency that EmptyEpsilon needs. You can also install `git` via `brew` if necessary.

```
brew install cmake sfml
```

Create a new directory named `emptyepsilon` where the game sources will be fetched, and download SeriousProton (game engine) and EmptyEpsilon (the actual game).

```
mkdir -p emptyepsilon && cd emptyepsilon

git clone git@github.com:daid/SeriousProton.git
git clone git@github.com:daid/EmptyEpsilon.git
```

> **NOTE:** To get the source anonymously (if you don't have a GitHub account), use these two commands instead:
> 
> ```
> git clone https://github.com/daid/SeriousProton.git
> git clone https://github.com/daid/EmptyEpsilon.git
> ```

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

Note that at this point, the compiled app will need the Homebrew `sfml` package installed locally in order to run.

#### Bundling dependencies (optional)

To avoid needing to install `sfml` via Homebrew, you can bundle the required dependencies using [`dylibbundler`](https://github.com/auriamg/macdylibbundler), which copies the libraries and also updates the EmptyEpsilon executable within the bundle.

You'll need to build `dylibbundler` from source to get the `--search-path` feature, which is not yet in a released version. If you've followed the steps to build EmptyEpsilon, you already have everything you need to build `dylibbundler`.

```
git clone https://github.com/auriamg/macdylibbundler.git
cd macdylibbundler
make
make install
```

Once `dylibbundler` is built and installed, go to the EmptyEpsilon source directory containing your newly built `EmptyEpsilon.app` bundle and run:

```
dylibbundler \
  --overwrite-dir \
  --bundle-deps \
  --search-path "/usr/local/lib" \
  --fix-file "EmptyEpsilon.app/Contents/MacOS/EmptyEpsilon" \
  --dest-dir "EmptyEpsilon.app/Contents/libs"
```

This will output many warnings that you should be able to disregard. The changes this makes to `EmptyEpsilon.app` will increase the bundle's size slightly but should allow you to run the app bundle on Macs that do not have SFML manually installed.

#### Packaging into a DMG disk image (optional)

To gather and compress the `EmptyEpsilon.app` bundle and other files (such as `script_reference.html`), you can build a disk image (DMG) file.

Copy `EmptyEpsilon.app` and any other files you want on the image into a staging directory. For example, from the directory where you built EmptyEpsilon, you can run:

```
mkdir _staging
cp -r EmptyEpsilon.app script_reference.html _staging
```

Then use `hdiutil` to create a temporary image using that directory as the source:

```
hdiutil \
  create "/tmp/tmp.dmg" \
  -ov \
  -volname "EmptyEpsilon" \
  -fs HFS+ \
  -srcfolder "_staging"
```

Finally, convert the image to a read-only distributible image:

```
hdiutil \
  convert "/tmp/tmp.dmg" \
  -format UDZO \
  -o "EmptyEpsilon.dmg"
```

### Linux (Debian/Ubuntu/Raspbian)

_[Older instructions](https://github.com/daid/EmptyEpsilon/wiki/Build-from-sources/6685fbb7367d5b29482233c20555dafda0452b09)_

Debian/Ubuntu/Raspbian required packages for compiling:

```
sudo apt-get install git build-essential libx11-dev cmake \
  make libxrandr-dev mesa-common-dev libglu1-mesa-dev \
  libudev-dev libglew-dev libjpeg-dev libfreetype6-dev \
  libopenal-dev libsndfile1-dev libxcb1-dev \
  libxcb-image0-dev cmake gcc g++ zip unzip
```

^ Some of these are redundant

#### Debian/Ubuntu/Raspbian targets

Also install this package:

```
sudo apt-get install libsfml-dev
```

Note that different versions of Ubuntu have different versions of SFML. For example, Ubuntu 18.04 Bionic has SFML 2.4.2 in its repositories, while 19.10 Eoan has SFML 2.5.1.

Make a directory to work from, then within it run:

```
git clone https://github.com/daid/EmptyEpsilon.git
git clone https://github.com/daid/SeriousProton.git
cd EmptyEpsilon
mkdir -p _build
cd _build
cmake .. -DSERIOUS_PROTON_DIR=$PWD/../../SeriousProton/
make
sudo make install
```

To build a `.deb` package, also run `cpack`. Optionally use the `-R` flag to specify a package version:

```
cpack -G DEB -R 2020.02.18
```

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

Building for Android depends on the cmake toolchain file in `cmake/android.toolchain`, and having `cmake` and OpenJDK 8 JRE and JDK packages for your OS installed.

This toolchain file does a few things next to being just a toolchain file:

-   Downloads and installs the android SDK + NDK with all required tools. This requires accepting a license.
-   Downloads and compiles SFML with requirements and installs those in the NDK folder.
-   Builds an APK from the compiled sources.

Because of this, building EE for Android should be as easy as running from the repo root:

```
mkdir _build_android
cd _build_android
cmake .. -DCMAKE_TOOLCHAIN_FILE=../cmake/android.toolchain -DSERIOUS_PROTON_DIR=../../SeriousProton
make -j 5
```

#### Troubleshooting

If you encounter a `CMAKE_MAKE_PROGRAM is not set` error, make sure you've installed `make`. If you've installed it, ensure it's in your `$PATH`/`%PATH%`; if it is and it still fails, add `-DCMAKE_MAKE_PROGRAM=$(which make)` to manually specify its location.

If you encounter a `jarsigner error: java.lang.RuntimeException: keystore load: ... (No such file or directory)` error, you need to create a keystore. The Android build script uses:

```
keytool -genkey -alias ${ANDROID_SIGN_KEY_NAME} -keyalg RSA -keysize 2048 -validity 10000
```

where the default `ANDROID_SIGN_KEY_NAME` is `"Android"` and the default password is `password`, and the command generates the keystore file at `~/.keystore`.

If you have a keystore but get a `keystore load: Invalid keystore format` error, ensure that the keystore conforms to the above command's flags and is at the specified location. See `cmake/android.toolchain` for details.

Note that this only works on Linux. Building for Android from Windows is not supported at the moment.