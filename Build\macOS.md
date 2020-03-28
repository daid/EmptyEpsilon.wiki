> NOTE: In macOS/OS X 10.14 (Mojave) and earlier, Windows binaries also perform well on macOS as both clients and server, including station transparency effects, when run with [Wine 4+](https://www.winehq.org/) (`brew cask install wine-stable` if Homebrew is installed). 

> As of macOS 10.15 (Catalina), 32-bit applications are no longer supported. As of Feb. 2020, `wine` does not run on Catalina and `wine64` will not run EmptyEpsilon.

Be sure to check [[Build]] for generic instructions.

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
mkdir _build
cd _build
cmake .. -DSERIOUS_PROTON_DIR=../../SeriousProton/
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
