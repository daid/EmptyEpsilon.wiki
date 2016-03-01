# Build from sources

#### Mac

```
brew install cmake sfml

mkdir -p emptyepsilon && cd emptyepsilon

git clone git@github.com:daid/SeriousProton.git
git clone git@github.com:daid/EmptyEpsilon.git

cd EmptyEpsilon

cmake CMakeLists.txt -DSERIOUS_PROTON_DIR=../SeriousProton/
make && make install

open ./EmptyEpsilon.app
```

#### Linux
Debian required packages for compiling
```
sudo apt-get install git build-essential libx11-dev cmake libxrandr-dev mesa-common-dev libglu1-mesa-dev libudev-dev libglew-dev libjpeg-dev libfreetype6-dev libopenal-dev libsndfile1-dev libxcb1-dev libxcb-image0-dev
```

As SFML is outdated on most package repositories, it is recommended to build SFML from source:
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
make install
```

#### Windows
TODO

#### Android
TODO
