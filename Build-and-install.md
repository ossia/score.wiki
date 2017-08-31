# Build

This page describes how to build i-score on various operating systems.

## Dependencies
To build, you will need the following dependencies : 
 * [Qt 5](http://www.qt.io/) (>= 5.8)
 * [CMake](https://cmake.org/) (>= 3.5)
 * [Boost](http://www.boost.org/) (>= 1.62)
 * (optional) FFMPEG (http://www.ffmpeg.org) (>= 3.3)
 * A **recursive** clone of the i-score repository : `git clone --recursive https://github.com/OSSIA/i-score`. 

**Important:** do not use the source releases produced by GitHub : 
they do not have the submodules and compiling with them won't work.

Your compiler need to be **C++14** compliant (gcc >= 6.1 or clang >= 3.5 should work).

MSVC as of Visual Studio 2015 Update 3 is (mostly) able to build i-score, 
even if it means restricting a bit `constexpr`and deduced-arguments in lambda-functions. 
It is now the standard way to build i-score on Windows.

What does **not** work : 
- GCC < 6.
- MSVC < 2015 Update 3. 

## Debian-like systems

### Ubuntu 14.04 

#### Dependencies 

    sudo apt update
    sudo apt -y install software-properties-common git wget ninja-build libportmidi0 libasound-dev mesa-common-dev libavahi-compat-libdnssd-dev
    sudo add-apt-repository ppa:ubuntu-toolchain-r/test -y 
    sudo add-apt-repository ppa:beineri/opt-qt58-trusty -y
    sudo apt update
    sudo apt -y install g++-6 qt-latest

    wget https://cmake.org/files/v3.8/cmake-3.8.1-Linux-x86_64.tar.gz
    tar xaf cmake-3.8.1-Linux-x86_64.tar.gz
    wget http://downloads.sourceforge.net/project/boost/boost/1.64.0/boost_1_64_0.tar.bz2
    tar xaf boost_1_64_0.tar.bz2

#### Build 

    mkdir -p build_folder
    cd build_folder
    ../cmake-3.781-Linux-x86_64/bin/cmake -GNinja -DBOOST_ROOT=$(pwd)/../boost_1_64_0/ -DCMAKE_C_COMPILER=/usr/bin/gcc-6 -DCMAKE_CXX_COMPILER=/usr/bin/g++-6 -DCMAKE_PREFIX_PATH=/opt/qt58/lib/cmake/Qt5 ../i-score
    ninja

### Ubuntu 16.04

#### Dependencies 

    sudo apt update
    sudo apt -y install software-properties-common git wget ninja-build libportmidi0 libasound-dev mesa-common-dev bzip2 libavahi-compat-libdnssd-dev
    sudo add-apt-repository ppa:ubuntu-toolchain-r/test -y 
    sudo add-apt-repository ppa:beineri/opt-qt58-xenial -y
    sudo apt update
    sudo apt -y install g++-6 qt-latest

    wget https://cmake.org/files/v3.8/cmake-3.8.1-Linux-x86_64.tar.gz
    tar xaf cmake-3.8.1-Linux-x86_64.tar.gz
    wget http://downloads.sourceforge.net/project/boost/boost/1.64.0/boost_1_64_0.tar.bz2
    tar xaf boost_1_64_0.tar.bz2

#### Build 

    mkdir -p build_folder
    cd build_folder
    ../cmake-3.8.1-Linux-x86_64/bin/cmake -GNinja -DBOOST_ROOT=$(pwd)/../boost_1_64_0/ -DCMAKE_C_COMPILER=/usr/bin/gcc-6 -DCMAKE_CXX_COMPILER=/usr/bin/g++-6 -DCMAKE_PREFIX_PATH=/opt/qt58/lib/cmake/Qt5 ../i-score
    ninja

### Ubuntu 16.10

#### Dependencies 

    sudo apt -y install git cmake wget ninja-build libqt5websockets5-dev qtbase5-dev qtdeclarative5-dev qt5-default qtbase5-dev-tools qttools5-dev libqt5svg5-dev build-essential g++ libportmidi0 libasound-dev mesa-common-dev libavahi-compat-libdnssd-dev

    wget http://downloads.sourceforge.net/project/boost/boost/1.64.0/boost_1_64_0.tar.bz2
    tar xaf boost_1_64_0.tar.bz2

#### Build 

    mkdir -p build_folder
    cd build_folder
    cmake -GNinja -DBOOST_ROOT=$(pwd)/../boost_1_64_0/ path/to/i-score
    ninja

### Run :
 
    $ ./i-score

NOTE : if you have installed Qt with Qt installer instead of your distro package manager, then you may need to specify where Cmake should look for Qt with, for example :

    cmake -GNinja -DBOOST_ROOT=$(pwd)/../boost_1_64_0/  -DCMAKE_PREFIX_PATH=~/Qt/5.8/gcc_64/lib/cmake  ../i-score/

You need to point to the `cmake` directory under the right Qt version.

### Raspberry Pi

#### Dependencies 

First edit `/etc/apt/sources.list`.

Replace : 

    deb http://archive.raspbian.org/raspbian jessie main

By : 

    deb http://archive.raspbian.org/raspbian stretch main

Then : 

    sudo apt -y install git cmake wget ninja-build libqt5websockets5-dev qtbase5-dev qtdeclarative5-dev qt5-default qtbase5-dev-tools qttools5-dev libqt5svg5-dev g++-6 libportmidi0 libasound-dev mesa-common-dev libboost-dev libavahi-compat-libdnssd-dev

#### Build 

    mkdir -p build_folder
    cd build_folder
    cmake -GNinja -DCMAKE_C_COMPILER=/usr/bin/gcc-6 -DCMAKE_CXX_COMPILER=/usr/bin/g++-6 path/to/i-score
    ninja

### Run :
 
    $ ./i-score

## macOS :

There is a build.sh script at the root of the repo. 
So either : 

    ./build.sh 
    build/i-score

Or

    ./build.sh release
    open build/i-score.app

For more complex build options, it is advised to use [Homebrew](http://brew.sh/):

1. Install XCode from the App Store
2. Install Homebrew (or if it is already installed, do `brew update && brew upgrade`
3. Install required packages : `brew install boost cmake qt5`. This may take a while (ten to fifteen minutes).
4. Run the same steps than Step 2 for Ubuntu.

## Build on Windows with MSVC

This requires at least Visual Studio 2015 Update 3, freely available from Microsoft's website.

First, install the dependencies with the mechanism of your choice.

Then, on a command shell, run : 
```
mkdir i-score-build
cd i-score-build
cmake -T host=x64 -A x64 ../i-score -DISCORE_CONFIGURATION=static -DBOOST_ROOT=path/to/boost -DCMAKE_PREFIX_PATH=path/to/Qt5Config.cmake 
cmake --build . --target package
``` 

The relevant folders are : 
* For boost : the path to the folder contained in the archive downloaded, for instance c:\Libraries\boost_1_63_0 ; it should contain `boost`, `libs`, `doc` subfolders. e.g. `-DBOOST_ROOT=c:/Libraries/boost_1_63_0`.
* For Qt : the path to the `Qt5Config.cmake`, e.g. `-DCMAKE_PREFIX_PATH=c:/Libraries/Qt/5.7/msvc2015/lib/cmake/Qt5`.

This creates an installable package, install it and run i-score from your desktop. Else you have to copy the Qt DLLs and plug-ins to the folder where `i-score.exe` was built.

## Build on Windows with MinGW (deprecated)

Download and extract : https://www.dropbox.com/s/4hc09x926sa6w2k/iscore-windows-sdk.7z
in c:\projects ; download and extract Boost 1.61 in c:\Libraries 

A batch script (inspired from what Appveyor does) could then look like this, for MinGW : 
(Please use MinGW at least v 5.3, v4.9 would silently miscompile i-score. MSVC2015 also works from Update 3.).

```
set QTDIR=c:\projects\i-score\iscore-windows-sdk\qt-5.7
set MINGW=c:\projects\i-score\iscore-windows-sdk\mingw32
set BOOST_ROOT=c:\Libraries\boost_1_63_0
set CMAKE_PATH=c:\projects\i-score\iscore-windows-sdk\cmake

mkdir build
cd build
set PATH=%CMAKE_PATH%\bin;%QTDIR%\bin;%MINGW%\bin;
cmake -G"MinGW Makefiles" -DCMAKE_TOOLCHAIN_FILE=CMake/Configurations/travis/appveyor-mingw-static-release.toolchain -DISCORE_CONFIGURATION=appveyor-mingw-static-release -DISCORE_SDK_PATH=c:/projects/i-score/iscore-windows-sdk ../i-score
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
    cmake ~/i-score -DCMAKE_TOOLCHAIN_FILE=~/i-score/API/CMake/android_toolchain.cmake -DCMAKE_PREFIX_PATH=/opt/qt-android/lib/cmake/Qt5  -DISCORE_CONFIGURATION=android-debug -DISCORE_PLAYER=1 -Wno-dev -DOSSIA_PROTOCOL_MIDI=0

Put the library in the correct folder : 

    mkdir -p /opt/qt-android/qml/Ossia/
    ln -s ~/i-score/API/OSSIA/ossia-qml/Ossia/*.qml  /opt/qt-android/qml/Ossia/
    cp ~/i-score/API/OSSIA/ossia-qml/Ossia/qmldir  /opt/qt-android/qml/Ossia/
    ln -s ~/build/libiscore_player_plugin.so /opt/qt-android/qml/Ossia/

Change the name of the library in the qmldir (iscore_player_plugin instead of ossia) 

To run with QtCreator, add the following library in the android build : 

    /opt/android-ndk-r14b/sources/cxx-stl/llvm-libc++/libs/armeabi-v7a/libc++_shared.so

(adapt the architecture, paths, etc... for your phone / tablet)

## Sanitization 

    clang-tidy -p ~/iscore-tidy/compile_commands.json  base/**/*.cpp --header-filter=base/ 

## Building FFmpeg on macOS: 

    ./configure  --cc=clang --arch=x86_64 --cpu=x86_64 --extra-cflags="-arch x86_64" --extra-ldflags="-arch x86_64" --disable-doc --disable-ffmpeg --disable-ffplay --disable-ffserver --disable-debug --prefix=/opt/ffmpeg --extra-cflags="-mmacosx-version-min=10.9" --pkg-config-flags="--static"  --enable-nonfree --enable-gpl --enable-version3 --disable-x86asm