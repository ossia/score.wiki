# Build

This page describes how to build score on various operating systems.

## Dependencies
To build, you will need the following dependencies : 
 * [Qt 5](http://www.qt.io/) (>= 5.9)
 * [CMake](https://cmake.org/) (>= 3.9)
 * [Boost](http://www.boost.org/) (automatically downloaded)
 * (optional) FFMPEG (http://www.ffmpeg.org) (>= 3.3)
 * A **recursive** clone of the score repository : `git clone --recursive https://github.com/OSSIA/score`. 

**Important:** do not use the source releases produced by GitHub : 
they do not have the submodules and compiling with them won't work.

Your compiler need to be recent; supported compilers are:  
* gcc >= 7.3
* clang >= 6.0
* Xcode >= 9.4
* Visual Studio 2017 15.7.6


What does **not** work : 
- GCC <= 6.
- Older MSVC versions 

## Debian-like systems

### Ubuntu 18.04 and later, Debian testing 

#### Dependencies 

    sudo apt -y install git cmake wget libqt5websockets5-dev qtbase5-dev qtdeclarative5-dev qt5-default qtbase5-dev-tools qttools5-dev libqt5svg5-dev build-essential g++ libportmidi0 libasound-dev mesa-common-dev libavahi-compat-libdnssd-dev liblilv-dev libsuil-dev lilv-utils qtquickcontrols2-5-dev libqt5serialport5-dev libavcodec-dev libavformat-dev libavfilter-dev libavdevice-dev  libqt5serialport5-dev libz-dev portaudio19-dev

#### Build 

    mkdir -p build_folder
    cd build_folder
    cmake path/to/score \
      -DSCORE_CONFIGURATION=static-release \
      -DPORTAUDIO_ONLY_DYNAMIC=1
    make all_unity # you can add -j$(nproc) to make it faster

### Ubuntu (old versions, before 18.04)

In addition of the Ubuntu 18.04 packages, install the following: 

#### Dependencies 

    sudo add-apt-repository ppa:ubuntu-toolchain-r/test -y 
    sudo add-apt-repository ppa:beineri/opt-qt597-trusty -y # <-- replace trusty with your distro
    sudo apt update
    sudo apt -y install g++-8 qt-latest
    wget https://cmake.org/files/v3.13/cmake-3.13.3-Linux-x86_64.tar.gz
    tar xaf cmake-3.13.4-Linux-x86_64.tar.gz

#### Build 

    mkdir -p build_folder
    cd build_folder
    ../cmake-3.13.4-Linux-x86_64/bin/cmake \
      -DCMAKE_C_COMPILER=/usr/bin/gcc-8 \
      -DCMAKE_CXX_COMPILER=/usr/bin/g++-8 \
      -DCMAKE_PREFIX_PATH=/opt/qt59/lib/cmake/Qt5 \
      -DPORTAUDIO_ONLY_DYNAMIC=1 \
      ../score
    make all_unity # you can add -j$(nproc) to make it faster

NOTE : if you have installed Qt with Qt installer instead of your distro package manager, then you may need to specify where CMake should look for Qt with, for example :

    cmake -GNinja -DCMAKE_PREFIX_PATH=~/Qt/5.9.7/gcc_64 ../score/

You need to point to the `cmake` directory under the right Qt version.

### Run

    ./score

### Raspberry Pi

#### Dependencies 

First edit `/etc/apt/sources.list`.

Replace : 

    deb http://archive.raspbian.org/raspbian jessie main

By : 

    deb http://archive.raspbian.org/raspbian stretch main

Then : 

    sudo apt -y install git cmake wget ninja-build libqt5websockets5-dev qtbase5-dev qtdeclarative5-dev qt5-default qtbase5-dev-tools qttools5-dev libqt5svg5-dev g++-7 libportmidi0 libasound-dev mesa-common-dev libboost-dev libavahi-compat-libdnssd-dev

#### Build 

    mkdir -p build_folder
    cd build_folder
    cmake -GNinja -DCMAKE_C_COMPILER=/usr/bin/gcc-7 -DCMAKE_CXX_COMPILER=/usr/bin/g++-7 path/to/score
    ninja

### Run :
 
    $ ./score

## macOS :

There is a build.sh script at the root of the repo, it requires [Homebrew](http://brew.sh/)

So either : 

    ./build.sh 
    open build/score.app

Or

    ./build.sh release
    open build-release/score.app




## Build on Windows with MSVC

This requires at least Visual Studio 2017 15.9.6, freely available from Microsoft's website.

First, install the dependencies with the mechanism of your choice.

Then, on a command shell, run : 
```
mkdir score-build
cd score-build
cmake -T host=x64 -A x64 ../score -DSCORE_CONFIGURATION=static-release -DCMAKE_PREFIX_PATH=path/to/Qt5Config.cmake 
cmake --build . --target package
``` 

The relevant folders are : 
* For boost : the path to the folder contained in the archive downloaded, for instance c:\Libraries\boost_1_63_0 ; it should contain `boost`, `libs`, `doc` subfolders. e.g. `-DBOOST_ROOT=c:/Libraries/boost_1_63_0`.
* For Qt : the path to the `Qt5Config.cmake`, e.g. `-DCMAKE_PREFIX_PATH=c:/Libraries/Qt/5.7/msvc2015/lib/cmake/Qt5`.

This creates an installable package, install it and run score from your desktop. Else you have to copy the Qt DLLs and plug-ins to the folder where `score.exe` was built.

## Build on Windows with MinGW (deprecated)

Download and extract : https://www.dropbox.com/s/4hc09x926sa6w2k/iscore-windows-sdk.7z
in c:\projects ; download and extract Boost 1.61 in c:\Libraries 

A batch script (inspired from what Appveyor does) could then look like this, for MinGW : 
(Please use MinGW at least v 5.3, v4.9 would silently miscompile score. MSVC2015 also works from Update 3.).

```
set QTDIR=c:\projects\score\iscore-windows-sdk\qt-5.7
set MINGW=c:\projects\score\iscore-windows-sdk\mingw32
set BOOST_ROOT=c:\Libraries\boost_1_63_0
set CMAKE_PATH=c:\projects\score\iscore-windows-sdk\cmake

mkdir build
cd build
set PATH=%CMAKE_PATH%\bin;%QTDIR%\bin;%MINGW%\bin;
cmake -G"MinGW Makefiles" -DCMAKE_TOOLCHAIN_FILE=CMake/Configurations/travis/appveyor-mingw-static-release.toolchain -DSCORE_CONFIGURATION=appveyor-mingw-static-release -DISCORE_SDK_PATH=c:/projects/score/iscore-windows-sdk ../score
cmake --build . --target all_unity -- -j8
cpack
```

## Android

Clone qt5 from git : 

    git clone https://github.com/qt/qt5
    cd qt5
    git submodule update --init --recursive 

Apply the following patch : https://bugreports.qt.io/browse/QTBUG-60455
if it has not been merged, in the folder qt5/qtbase : 

    cd qt5/qtbase
    git-apply 0001-Android-....patch    

Also add `#include <QtMath>` in `qtbase/src/plugins/platforms/android/androidjniinput.cpp`.

Configure and build Qt5 : 

    ../qt5/configure -opensource -confirm-license -xplatform 'android-clang-libc++' -nomake tests -nomake examples -android-ndk /opt/android-ndk-r15b -android-sdk /opt/android/sdk -android-arch armeabi-v7a -no-warnings-are-errors -opengl es2 -opengles3 -android-ndk-platform android-22 -prefix /opt/qt-android

    make -j8
    make install

Build the player library : 

    cd ~/build
    cmake ~/score -DCMAKE_TOOLCHAIN_FILE=~/score/API/CMake/android_toolchain.cmake -DCMAKE_PREFIX_PATH=/opt/qt-android/lib/cmake/Qt5  -DISCORE_CONFIGURATION=android-debug -DISCORE_PLAYER=1 -Wno-dev -DOSSIA_PROTOCOL_MIDI=0

Put the library in the correct folder : 

    mkdir -p /opt/qt-android/qml/Ossia/
    ln -s ~/score/API/OSSIA/ossia-qml/Ossia/*.qml  /opt/qt-android/qml/Ossia/
    cp ~/score/API/OSSIA/ossia-qml/Ossia/qmldir  /opt/qt-android/qml/Ossia/
    ln -s ~/build/libiscore_player_plugin.so /opt/qt-android/qml/Ossia/

Change the name of the library in the qmldir (iscore_player_plugin instead of ossia) 

To run with QtCreator, add the following library in the android build : 

    /opt/android-ndk-r14b/sources/cxx-stl/llvm-libc++/libs/armeabi-v7a/libc++_shared.so

(adapt the architecture, paths, etc... for your phone / tablet)

## Sanitization 

    clang-tidy -p ~/iscore-tidy/compile_commands.json  base/**/*.cpp --header-filter=base/ 
