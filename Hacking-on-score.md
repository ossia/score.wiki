This page presents how to start developing things on ossia score.

We recommend heavily to use QtCreator as IDE to do so, or at least an IDE with native support for CMake.

# 0. System dependencies

Ensure that you have the latest version of Qt, boost, and your C++ compiler installed.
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

    brew install cmake ninja boost qt ffmpeg 

Will do the right thing