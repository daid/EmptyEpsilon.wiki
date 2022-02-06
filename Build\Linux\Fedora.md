**Current as of 2022-02-06 on Fedora 35**

Be sure to check [[Build]] for generic instructions.


SDL2 (Current version) Builds:
```
dnf install SDL2_gfx-devel SDL2_image-devel SDL2_mixer-devel SDL2_ttf-devel SDL2-devel SDL2_net-devel
```

For Older Versions:  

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
