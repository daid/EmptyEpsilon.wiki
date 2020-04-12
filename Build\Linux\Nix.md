Be sure to check [[Build]] for generic instructions.

These instructions are for Linux NixOS or other Linux Distributions with Nix installed, they should theoretically also work for MacOS with Nix installed but have not been tested.

Nix has EmptyEpsilon in NixPkgs as `empty-epsilon` so it can be installed simply with `nix-env -i empty-epsilon` or the like.  But if it is out of date or you want to build a development version follow the instructions below.

### Navigate to where you want EmptyEpsilon:
```
cd ~/wherever
mkdir -p emptyepsilon
cd emptyepsilon
```

### Create a `shell.nix` file with the following content:
```nix
with import <nixpkgs> {};

runCommand "dummy" { 
    nativeBuildInputs = [ cmake ];
    buildInputs = [ sfml xorg.libX11 glew gcc git ]; 
    # `git` can be remove if you already have it on your system
    # and you run the git commands before you enter a pure shell.
} ""
```

### Enter a Nix Shell:
```
nix-shell --pure
```
The `--pure` is optional.

### Clone the the git sources:
```
git clone git@github.com:daid/SeriousProton.git
git clone git@github.com:daid/EmptyEpsilon.git
```

### Navigate to a build directory and `make`:
```
cd EmptyEpsilon
mkdir -p _build
cd _build
cmake .. -DSERIOUS_PROTON_DIR=$PWD/../../SeriousProton/ -DCPACK_PACKAGE_VERSION="2016.05.07" -DCPACK_PACKAGE_VERSION_MAJOR=2016 -DCPACK_PACKAGE_VERSION_MINOR=05 -DCPACK_PACKAGE_VERSION_PATCH=07
make
sudo make install
```
Be sure you change the version flags to the correct version.
Or remove them (`cmake ..`) if you are only developing and any other build you need to connect with was build the same day.