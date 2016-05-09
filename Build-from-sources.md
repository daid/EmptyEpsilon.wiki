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

**NOTE:**  The build process for Ubuntu 16.04 is similar to the Debian one, except that Ubuntu 16.04 (xenial) ships SFML 2.3.2 in the base repos, so you don't need to build that separately.

**NOTE:**  As of 5/8/2016, while the software builds on Raspbian and runs (provided the experimental OpenGL extension is enabled), it reliably crashes after a few seconds of gameplay, at least as a server on Pi 2.

### Linux (Fedora 23+)

A compatible version of SFML is available in the main Fedora repositories. Pulling in the SFML-devel and GLU-devel packages seems to bring in the necessary dependencies:

```
dnf install SFML-devel mesa-libGLU-devel
```

Otherwise, proceeding as above will work. Additionally, it may be helpful to set some additional variables to ensure compatibility with the official downloads:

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

### Windows

TODO

### Android

TODO