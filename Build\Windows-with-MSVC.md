⚠️ This guide assume some knowledge of Visual Studio and Git under windows.

# Prerequisites
* [Visual Studio](https://visualstudio.microsoft.com/) - The [Community Edition](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&rel=16) is free.
* [CMake](https://cmake.org/download/)
* [SFML](https://sfml-dev.org/) msvc binaries: Either the [32bit](https://www.sfml-dev.org/files/SFML-2.5.1-windows-vc15-32-bit.zip) or [64bit](https://www.sfml-dev.org/files/SFML-2.5.1-windows-vc15-64-bit.zip) variant (choose appropriately)
  > Despite SFML's warning, the VS 2017 package works fine with VS 2019. You do *not* need to build from source.
* A flavor of git tool.

# Configuring (once)
## Setup.
Clone both `daid/EmptyEpsilon` and `daid/SeriousProton`.
Extract the SFML archive somewhere.

1. Run the CMake GUI (`cmake-gui`)
2. Click `Browse source...` and browse to your cloned `daid/EmptyEpsilon`
3. click `Browse build...` and select an appropriate location.
4. Click `Add Entry...`:
    * Name: `SERIOUS_PROTON_DIR`
    * Type: `PATH`
    * Value: Browse to your cloned `daid/SeriousProton`
5. Click `Add Entry...` (again):
    * Name: `SFML_ROOT`
    * Type: `PATH`
    * Value: Browse to where you extracted the SFML zip.
6. Click `Configure`
    * Select your appropriate project versions and compiler arch. The defaults are a good choice.
7. Click `Generate`
8. Click `Open Project` or browse to the build directory you chose and open the sln from there.

# Building
As simple as building the project under Visual Studio, using build solution or right clicking the project.

Updates should get auto-picked up!