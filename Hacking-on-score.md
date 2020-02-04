This page presents how to start developing things on ossia score.

We recommend heavily to use QtCreator as IDE to do so, or at least an IDE with native support for CMake.

# 0. System dependencies

Ensure that you have the latest version of Qt, boost, and your C++ compiler installed.

*Note* : to ensure a very fast build time, it is recommended to use clang as compiler and ninja for building, on every platform.
Additionally, on Linux and Windows `lld` can be used as a linker. It is quite faster than `GNU ld` and `gold`.

At the time of this writing, this means for the minimal dependencies :  

| Software | Version                       |
|----------|-------------------------------|
| Compiler | clang 9 or gcc 9 or msvc 2019 |
| Qt       | 5.14                          |
| Boost    | 1.72                          |
| CMake    | 3.16                          |

However, to get a complete build with support for more features, more is needed : 

| Software    | Version |
|-------------|---------|
| FFMPEG      | 4.x     | # Required for sound playback
| LLVM        | 9.x     | # Required for Faust support
| OpenSSL     | 1.1.x   | # Required to connect to wss / https
| Faust       | Latest  | # Required to load Faust plug-ins
| suil, lilv  | Latest  | # Required to load LV2 plug-ins
| PortAudio   | Latest  | # Required to playback sound using Coreaudio, ASIO, ALSA, Pulseaudio...
| JACK2       | Latest  | # Required to playback sound using JACK
| SDL2        | Latest  | # Required to have gamepad support

They can be downloaded either from here for a pre-built set of packages : https://github.com/OSSIA/sdk/releases

Or you can install,them for your package manager. For instance : 

* macOS
  * brew install cmake ninja boost qt ffmpeg portaudio                                                                                                                                                             

* ArchLinux
  * pacman -S boost qt5-base qt5-imageformats qt5-svg qt5-websockets qt5-quickcontrols2 qt5-serialport qt5-declarative qt5-tools ffmpeg portaudio jack clang lld faust lilv suil sdl2 ninja                              |
*Ubuntu 19.10
  * apt install qtbase5-dev qtdeclarative5-dev libqt5serialport5-dev libqt5websockets5-dev clang lld build-essentials libavdevice-dev libavformat-dev libswresample-dev cmake ninja-build portaudio19-dev llvm-dev |
* Windows (MSVC)
  * Thoughts and prayers                                                                                                                                                                                           * Windows (MSYS)
  * like ArchLinux but with mingw-w64-x86-64 prefixed everywhere                                                                                                                                                   

Will do the right thing.

# 1. Building on the command line

Pass the following options to CMake to ensure maximal build speed : 

    -GNinja 
    -DSCORE_CONFIGURATION=debug 
    -DCMAKE_C_COMPILER=/path/to/clang 
    -DCMAKE_CXX_COMPILER=/path/to/clang++ 
    -DOSSIA_USE_FAST_LINKER=1

If you are using PortAudio from your package manager, also add `-DPORTAUDIO_ONLY_DYNAMIC=1` as linking with the static portaudio library can cause issues especially if JACK is installed too.

For instance, for generating the build files on Ubuntu, that gives : 

    cmake /path/to/score                    \
      -GNinja                               \
      -DSCORE_CONFIGURATION=debug           \
      -DCMAKE_C_COMPILER=/usr/bin/clang     \
      -DCMAKE_CXX_COMPILER=/usr/bin/clang++ \ 
      -DOSSIA_USE_FAST_LINKER=1      

*Note : * Run that in a separate build folder, especially not in the source directory of score ! 

Once CMake has ran successfully, do : 

    cmake --build .

To be safe, you should have at least 10 gigabytes free on your hard drive before starting a build.