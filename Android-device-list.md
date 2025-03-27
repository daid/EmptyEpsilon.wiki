Report any behaviors on Android devices here, including the Android version if possible.

You can also [search for Android-related issues](https://github.com/daid/EmptyEpsilon/issues?q=is%3Aissue+android+).

## Known working devices

_As of the 2024.08.09 release_

- Google Pixel 6a (Android 13)
- Google Pixel 3a (Android 12)
- Nokia 7.1 (Android 10)
- OnePlus 6 (Android 10)
- Amazon Fire HD 8 (2018; Android 9)
- Nokia 6.1 (Android 9)
- Google Nexus 4 (Android 8/Nitrogen OS ROM)
- Samsung Galaxy S6 (Android 7)
- Cubot x30 (Android 10)
- Teclast P80x (Android 9)
- Elephone U (Android 7)
- Elephone U Pro (Android 10/Pixel Experience Rom)
- Samsung Galaxy Fold 4 (Android 14)
- Samsung SM-M315F (Android 12)
- Samsung A10e (Android 11) (release 2024.12.08)

## Not known to work
-   Anything with less than OpenGL ES 2.0
-   Galaxy Tab (1) 10.1 reported in #234


## Deprecated content

Older versions of EmptyEpsilon that used SFML instead of SDL2 required workarounds to render radars correctly. These sections refer to those workarounds, which should no longer be necessary.

### Patch to disable radar blending

Affected by [issue #758](https://github.com/daid/EmptyEpsilon/issues/758), but building with the [android-blend-workaround branch of oznogon/EmptyEpsilon](https://github.com/oznogon/EmptyEpsilon/tree/android-blend-workaround) worked.

-   Nokia 7.1 (Android 10)
-   Nokia 6.1 (Android 9)
-   Nexus 4 (Android 8/Nitrogen OS ROM)
-   OnePlus 6 (Android 10)

Affected by #758, plus random missing font glyphs on the blend workaround branch:

-   Samsung Galaxy Note 10.1 Wi-Fi (SM-P600, 2014, Android 5.1.1)

### Starts, but some stations are glitchy

Affected by #758 plus glitching on the blend workaround branch:

-   Amazon Fire HD 10 (2015) reported in #758
-   Amazon Fire 7 (2015)
-   Samsung Galaxy Tab 2 (7" wifi-only) reported in #758

Untested with the blend workaround:

-   Huawei P10 (2017) reported in #499
-   Nexus 5 (Android 6.0.1) reported in #393

