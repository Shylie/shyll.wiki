# About
Shyll (pronounced shell) is a stack-based post-fix notation language written in C++.

# Setup
## Requirements
* Windows OS. This application is currently Windows-only.
* Download from [here](https://github.com/Shylie/shyll/releases). Might not have the latest features.
## Requirements (to build it yourself)
* Windows OS. This application is currently Windows-only.
* Visual Studio 2019 with [desktop development with C++](https://docs.microsoft.com/en-us/cpp/build/vscpp-step-0-installation?view=vs-2019) support installed (for compiling the application).
* CMake installed and on PATH (for compiling [raylib](https://github.com/raysan5/raylib). Used as the graphics library for shyll).
* Git (for installing [raylib](https://github.com/raysan5/raylib) as a submodule).

## Building it yourself
1. Clone or download.
2. Compile solution file shyll.sln; It might error on the first compilation due to CMake [trying to make a symbolic link](https://github.com/raysan5/raylib/blob/master/cmake/CheckFileSystemSymlinkSupport.cmake) without permission. If this happens, just compile again.