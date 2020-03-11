Debian/Ubuntu/Raspbian required packages for compiling:

```
sudo apt-get install git build-essential cmake make cmake zip unzip libsfml-dev
```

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

To build a `.deb` package, also run `make package`:

```
make package
```