Be sure to check [[Build]] for generic instructions.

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
To update language files run:
```
sudo ninja update_locale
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