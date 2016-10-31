#Build
## Dependencies
To build, you will need the following dependencies : 
 * [Qt 5](http://www.qt.io/) (>= 5.6)
 * [CMake](https://cmake.org/) (>= 3.5)
 * [Boost](http://www.boost.org/) (>= 1.62)
 * A **recursive** clone of the i-score repository : `git clone --recursive https://github.com/OSSIA/i-score`

Your compiler need to be C++14 compliant (gcc >= 5.1 or clang >= 3.5 should work).

MSVC as of Visual Studio 2015 Update 3 is (mostly) able to build i-score, even if it means restricting a bit `constexpr`and deduced-arguments in lambda-functions. It is now the standard way to build i-score on Windows.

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

1. First install the dependencies: 
    ```
    sudo apt install g++ libxml2-dev ninja libboost-dev qt5-default qtbase5-dev-tools qtdeclarative5-dev libqt5svg5-dev libqt5websockets5-dev git cmake libportmidi0 libasound2
    ```

2. Then build: 
    ```
    mkdir i-score-build
    cd i-score-build
    cmake ../i-score
    cmake --build . -- -j8
    ```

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
cmake ../i-score -DISCORE_CONFIGURATION=static -DBOOST_ROOT=path/to/boost -DCMAKE_PREFIX_PATH=path/to/Qt5Config.cmake 
cmake --build . --target package
``` 

The relevant folders are : 
* For boost : the path to the folder contained in the archive downloaded, for instance c:\Libraries\boost_1_62_0 ; it should contain `boost`, `libs`, `doc` subfolders. e.g. `-DBOOST_ROOT=c:/Libraries/boost_1_62_0`.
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
set BOOST_ROOT=c:\Libraries\boost_1_61_0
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