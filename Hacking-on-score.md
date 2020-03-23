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
| CMake    | 3.17                          |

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
  * `brew install cmake ninja boost qt ffmpeg portaudio`
* ArchLinux
  * `pacman -S boost qt5-base qt5-imageformats qt5-svg qt5-websockets qt5-quickcontrols2 qt5-serialport qt5-declarative qt5-tools ffmpeg portaudio jack clang lld faust lilv suil sdl2 ninja`
* Ubuntu 19.10
  * `apt install qtbase5-dev qtdeclarative5-dev libqt5serialport5-dev libqt5websockets5-dev clang lld build-essential libavdevice-dev libavformat-dev libswresample-dev liblilv-dev libsuil-dev cmake ninja-build portaudio19-dev llvm-dev`
* Windows (MSVC)
  * `Thoughts and prayers`
* Windows (MSYS)
  * `Like ArchLinux but with mingw-w64-x86_64 prefixed everywhere`

Will do the right thing.

# 0.1 Useful documentation

- (Using) CMake : https://cliutils.gitlab.io/modern-cmake/chapters/intro/running.html
- (Writing) CMake : https://cmake.org/cmake/help/latest/manual/cmake-buildsystem.7.html
- Qt : https://doc.qt.io/qt-5/gettingstarted.html
- Qt Creator : https://doc.qt.io/qtcreator/index.html 

# 1.a Building on the command line

First get a recursive clone of the repository : 

    $ git clone --recursive -j16 https://github.com/OSSIA/score

Pass the following options to `cmake` to ensure maximal build speed : 

    -GNinja 
    -DSCORE_CONFIGURATION=debug 
    -DCMAKE_C_COMPILER=/path/to/clang 
    -DCMAKE_CXX_COMPILER=/path/to/clang++ 
    -DOSSIA_USE_FAST_LINKER=1

If you are using PortAudio from your package manager, also add `-DPORTAUDIO_ONLY_DYNAMIC=1` as linking with the static portaudio library can cause issues especially if JACK is installed too.

For instance, for generating the build files on Ubuntu, Debian or Linux Mint, that gives : 

    cmake /path/to/score                    \
      -GNinja                               \
      -DSCORE_CONFIGURATION=debug           \
      -DCMAKE_C_COMPILER=/usr/bin/clang     \
      -DCMAKE_CXX_COMPILER=/usr/bin/clang++ \
      -DOSSIA_USE_FAST_LINKER=1      

*Note : * Run the cmake command in a separate build folder, especially not in the source directory of score ! 

If you are not using your distribution's Qt version because it's too old, pass the path to a recent version with, for instance,  

    -DCMAKE_PREFIX_PATH=/home/yourname/Qt/5.14.1/gcc_64

The path must contain a `lib` folder in which CMake is going to look for Qt.

Once CMake has ran successfully, do : 

    cmake --build .

To be safe, you should have at least 15 gigabytes free on your hard drive before starting a build.

# 1.b Building with Qt Creator

# 2. Quick scripts to get started

## Arch Linux
```
pacman -S git cmake ninja clang lld boost qt5-base qt5-imageformats qt5-websockets qt5-quickcontrols2 qt5-serialport qt5-declarative ffmpeg portaudio jack qt5-tools suil lilv sdl2

# Clone the code
git clone --recursive -j16 https://github.com/OSSIA/score
cd score

# Build
mkdir build
cd build
CC=clang CXX=clang++ cmake .. -DSCORE_CONFIGURATION=debug -GNinja
ninja

# Run
./ossia-score
```
## Ubuntu 18.04, 18.10, 19.04, 19.10

```
# Install dependencies
apt update
apt -y install clang lld build-essential libavdevice-dev libavformat-dev libswresample-dev cmake ninja-build portaudio19-dev llvm-dev liblilv-dev libsuil-dev git mesa-common-dev
apt -y install python3-pip python3.8 p7zip-full
python3.8 -m pip install aqtinstall
python3.8 -m aqt install --outputdir ~/Qt 5.14.1 linux desktop

# Clone the code
git clone --recursive -j16 https://github.com/OSSIA/score
cd score

# Build
mkdir build
cd build
CC=clang CXX=clang++ cmake .. -DCMAKE_PREFIX_PATH=~/Qt/5.14.1/gcc_64 -DSCORE_CONFIGURATION=debug -GNinja
ninja 

# Run
./run.sh
```

## Debian stable

```
# Install dependencies
apt update
apt -y install clang lld build-essential libavdevice-dev libavformat-dev libswresample-dev cmake ninja-build portaudio19-dev llvm-dev liblilv-dev libsuil-dev git mesa-common-dev
apt -y install python3-pip python3 p7zip-full
python3 -m pip install aqtinstall
python3 -m aqt install --outputdir ~/Qt 5.14.1 linux desktop

# Clone the code
git clone --recursive -j16 https://github.com/OSSIA/score
cd score

# Build
mkdir build
cd build
CC=clang CXX=clang++ cmake .. -DCMAKE_PREFIX_PATH=~/Qt/5.14.1/gcc_64 -DSCORE_CONFIGURATION=debug -GNinja
ninja 

# Run
./run.sh
```

## Fedora
```
# Install dependencies
# RPMFusion repos are required
dnf install https://download1.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm
dnf install https://download1.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm

dnf install cmake clang lld ffmpeg-devel llvm-devel portaudio-devel lilv-devel suil-devel ninja-build git qt5-qtbase-devel qt5-qtsvg-devel qt5-qttools-devel qt5-qtserialport-devel qt5-qtwebsockets-devel qt5-qtdeclarative-devel qt5-qtquickcontrols2-devel

# Clone the code
git clone --recursive -j16 https://github.com/OSSIA/score
cd score

# Build
mkdir build
cd build
CC=clang CXX=clang++ cmake .. -DCMAKE_PREFIX_PATH=~/Qt/5.14.1/gcc_64 -DSCORE_CONFIGURATION=debug -GNinja
ninja 


# Run
./run.sh
```

## macOS

First install XCode and [Homebrew](https://brew.sh).
Then : 
```
# Install dependencies
brew install git qt5 ninja cmake ffmpeg portaudio boost

# Clone the code
git clone --recursive -j16 https://github.com/OSSIA/score
cd score

# Build
mkdir build
cd build
cmake ~/score -DCMAKE_PREFIX_PATH=/usr/local/Cellar/qt -DSCORE_CONFIGURATION=debug -GNinja
ninja

# Run
./score
```