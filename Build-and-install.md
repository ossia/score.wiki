#Build
## Dependencies
To build, you will need the following dependencies : 
 * [qt5](http://www.qt.io/) (>= 5.6)
 * [cmake](https://cmake.org/) (>= 3.5)
 * [boost](http://www.boost.org/) (>= 1.61)
 * [jamoma core](https://github.com/jamoma/JamomaCore) (_project compile without, but it's required by the API used for execution ..._)

Your compiler need to be C++14 compliant (gcc >= 5.1 or clang >= 3.5 should work).
What does **not** work : 
- GCC 4.9 may build but produces buggy binaries.
- MSVC (as of Visual Studio 2015 Update 2) does not work.

## Debian-like systems

    $ sudo apt-get install cmake qtbase5-dev qtdeclarative5-dev qttools5-dev libqt5svg5-dev libboost-dev build-essentials g++
    $ mkdir -p build_folder
    $ cd build_folder
    $ cmake path/to/i-score/repo
    $ make -j4
_see below for CMake options_

### Ubuntu 16.04
Here is a complete procedure to build i-score on a fresh installed Ubuntu 16.04 :

    sudo apt install g++ libxml2-dev ninja libboost-dev qt5-default qtbase5-dev-tools qtdeclarative5-dev libqt5svg5-dev libqt5websockets5-dev git cmake libportmidi0 libasound2
    git clone https://github.com/Jamoma/JamomaCore --depth=1

    mkdir jamoma-build
    cd jamoma-build
    cmake ../JamomaCore
    cmake --build . --target package -- -j8
    sudo dpkg -i JamomaCore-0.6-dev-Linux.deb 
    cd ..

    git clone https://github.com/OSSIA/i-score
    cd i-score
    git submodule update --init --recursive
    cd ..
    mkdir i-score-build
    cd i-score-build
    cmake ../i-score -DISCORE_CONFIGURATION=static-release -DCMAKE_PREFIX_PATH=/usr/local/jamoma/share/cmake/Jamoma
    cmake --build . -- -j8

### run :
 
    $ ./i-score

## OSX :

There is a build.sh script at the root of the repo. 
So either : 

    ./build.sh 
    build/i-score

Or

    ./build.sh release
    open build/i-score.app

## Build on windows 

Download and extract : https://www.dropbox.com/s/4hc09x926sa6w2k/iscore-windows-sdk.7z
in c:\projects ; download and extract Boost 1.61 in c:\Libraries 

A batch script (inspired from what Appveyor does) could then look like this : 

```
set QTDIR=c:\projects\i-score\iscore-windows-sdk\qt-5.6
set MINGW=c:\projects\i-score\iscore-windows-sdk\mingw32
set BOOST_ROOT=c:\Libraries\boost_1_61_0
set JAMOMA_ROOT=c:\projects\i-score\iscore-windows-sdk\jamoma
set CMAKE_PATH=c:\projects\i-score\iscore-windows-sdk\cmake

mkdir build
cd build
set PATH=%CMAKE_PATH%\bin;%QTDIR%\bin;%MINGW%\bin;
cmake -G"MinGW Makefiles" -DCMAKE_TOOLCHAIN_FILE=CMake/Configurations/travis/appveyor-mingw-static-release.toolchain -DISCORE_CONFIGURATION=appveyor-mingw-static-release -DISCORE_SDK_PATH=c:/projects/i-score/iscore-windows-sdk ../i-score
cmake --build . --target all_unity -- -j8
cpack
```

## Sanitization 

    clang-tidy -p ~/iscore-tidy/compile_commands.json  base/**/*.cpp --header-filter=base/ 