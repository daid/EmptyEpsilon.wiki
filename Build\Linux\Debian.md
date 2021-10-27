⚠️ Before october 2021, the project relied on SFML: Check [the previous instructions](https://github.com/daid/EmptyEpsilon/wiki/Build%5CLinux%5CDebian/f8caf2ec64f3fc0e1635418f21a17c8da279f97b) if you're building for an older version.

Be sure to check [[Build]] for generic instructions.

Debian/Ubuntu/Raspbian required packages for compiling:

```
sudo apt-get install git build-essential cmake ninja-build zip unzip libsdl2-dev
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