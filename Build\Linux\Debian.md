Debian/Ubuntu/Raspbian required packages for compiling:

```
sudo apt-get install git build-essential cmake ninja-build zip unzip libsfml-dev
```

Make a directory to work from, then within it run:

```
git clone https://github.com/daid/EmptyEpsilon.git
git clone https://github.com/daid/SeriousProton.git
cd EmptyEpsilon
mkdir -p _build
cd _build
cmake .. -G Ninja -DSERIOUS_PROTON_DIR=$PWD/../../SeriousProton/
ninja
```
After the 'git clone' consider 'git checkout' and the latest release branch for both EmptyEpsilon and SeriousProton to ensure a stable application (for playing purposes). 

To install globally run:
```
sudo ninja install
```

To run without installing (good for development)
```
cd ../
./_build/EmptyEpsilon
```

To build a `.deb` package:

```
ninja package
```