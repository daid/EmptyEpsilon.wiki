Be sure to check [[Build]] for generic instructions.

# Requirements

This guide assumes a [Debian](https://www.debian.org/) based linux distribution. (This includes [Ubuntu](https://ubuntu.com/))

Official releases are build on Debian Stretch. And this has been tested on Debian Buster as well. Newer versions are expected to work as well.

# Setup

Execute the following command in a terminal window to install the required tools to build:
```
sudo apt-get update
sudo apt-get install git build-essential cmake python3-minimal mingw-w64 ninja-build p7zip-full zip unzip
```

Next, execute the following to get the required source code from github:
```
git clone https://github.com/daid/EmptyEpsilon.git
git clone https://github.com/daid/SeriousProton.git
```

# Build latest version

Run the following commands to build the latest source code.
```
cd SeriousProton
git checkout master
git pull
cd ../EmptyEpsilon
git checkout master
git pull
mkdir -p _build_win32
cd _build_win32
cmake .. -G Ninja -DCMAKE_MAKE_PROGRAM=ninja -DCMAKE_TOOLCHAIN_FILE=../cmake/mingw.toolchain -DSERIOUS_PROTON_DIR=../../SeriousProton
ninja package
```
In the end, it will build a `EmptyEpsilon.zip` in `EmptyEpsilon/_build_win32` which will contain whole game, including everything required. Just like the releases online.