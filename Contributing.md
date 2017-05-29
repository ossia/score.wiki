# Dev environment

* It is recommended to use a package manager, for instance homebrew on macOS, to install dependencies.
* i-score uses Qt, Boost's header-only libraries, and CMake. To install the environment on macOS, run : 

    brew update
    brew install qt5 boost cmake

The recommended IDE is QtCreator but thanks to CMake any IDE can be used. 
For instance, to use Xcode:  

    cmake ~/i-score -GXcode [...]

Or Visual Studio : 

    cmake ~/i-score -G"Visual Studio 15 2017" [...]

Where `[...]` are the various CMake options to pass : 

 * The path to Boost (for instance `-DBOOST_ROOT=/Users/theUser/boost_1_64_0` or `-DBOOST_ROOT=c:/boost_1_64_0`)
 * The path to Qt (for instance `-DCMAKE_PREFIX_PATH=/usr/local/Cellar/qt5/5.8.1/lib/cmake/Qt5` or `-DCMAKE_PREFIX_PATH=c:/Qt/5.8/msvc2017/lib/cmake/2015`)
 * Other options
 
### Build configuration

i-score supports multiple build configurations, located in the folder [CMake/Configurations](https://github.com/OSSIA/i-score/tree/master/CMake/Configurations/travis) and its subfolders.

The default configuration is `developer` which builds everything in debug mode.
Other configurations are available, e.g. to make releases, to build for specific compilers / platforms, to use or not static plug-ins, to add additional warnings / analysis passes, etc. 

The build configuration can be set as a CMake option: `-DISCORE_CONFIGURATION=static-release` for instance.

# Useful information

* This wiki
* libossia documentation : http://ossia.github.com/libossia/html
* libossia wiki : https://github.com/OSSIA/libossia/wiki
* i-score documentation : https://github.com/OSSIA/i-score/tree/master/Documentation/Doxygen
* i-score UML models : https://github.com/OSSIA/i-score/tree/master/Documentation/Models
* Addon tutorial : https://github.com/OSSIA/iscore-addon-tutorial
* Addon tutorial documentation : https://github.com/OSSIA/iscore-addon-tutorial/tree/master/ReadMe
* i-score user tutorials : http://i-score.org/category/tutorials/