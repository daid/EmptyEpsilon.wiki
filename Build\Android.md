
**Copied from the [Android build Readme.md](https://github.com/daid/EmptyEpsilon/blob/master/android/Readme.md). Might need updating.**

**Building for Android is a slow and frustrating process. Be prepared to pull hairs our of your head when attempting this.**

Be sure to check [[Build]] for generic instructions.

Building for Android depends on the cmake toolchain file in `cmake/android.toolchain`, and having `cmake` and Oracle JDK 8 JRE and JDK packages for your OS installed. (OpenJDK does NOT work for building!)

This toolchain file does a few things next to being just a toolchain file:

-   Downloads and installs the android SDK + NDK with all required tools. This requires accepting a license.
-   Downloads and compiles SFML with requirements and installs those in the NDK folder.
-   Builds an APK from the compiled sources.

Because of this, building EE for Android should be as easy as running from the repo root:

```
mkdir _build_android
cd _build_android
cmake .. -DCMAKE_TOOLCHAIN_FILE=../cmake/android.toolchain -DSERIOUS_PROTON_DIR=../../SeriousProton
make -j 5
```

#### Troubleshooting

If you encounter a `CMAKE_MAKE_PROGRAM is not set` error, make sure you've installed `make`. If you've installed it, ensure it's in your `$PATH`/`%PATH%`; if it is and it still fails, add `-DCMAKE_MAKE_PROGRAM=$(which make)` to manually specify its location.

If you encounter a `jarsigner error: java.lang.RuntimeException: keystore load: ... (No such file or directory)` error, you need to create a keystore. The Android build script uses:

```
keytool -genkey -alias ${ANDROID_SIGN_KEY_NAME} -keyalg RSA -keysize 2048 -validity 10000
```

where the default `ANDROID_SIGN_KEY_NAME` is `"Android"` and the default password is `password`, and the command generates the keystore file at `~/.keystore`.

If you have a keystore but get a `keystore load: Invalid keystore format` error, ensure that the keystore conforms to the above command's flags and is at the specified location. See `cmake/android.toolchain` for details.

Note that this only works on Linux. Building for Android from Windows is not supported at the moment.