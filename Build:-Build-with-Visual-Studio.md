## Download prerequisites

- [Git](http://git-scm.com/download/win)
- [Visual Studio Community 2019 or 2022](https://visualstudio.microsoft.com/) (be sure to select C++ and CMake during installation)
- [Qt5](https://www.qt.io/download-qt-installer)

## Clone the git repo

```sh
git clone https://github.com/swift-project/pilotclient.git
git submodule update --init
```

## Build

<note tip>It might be a good idea to exclude the build directory from your virus scanner, as otherwise new executable will not work properly.</note>

Open the ``pilotclient`` folder in Visual Studio as described [here](https://learn.microsoft.com/en-us/cpp/build/cmake-projects-in-visual-studio?view=msvc-170#ide-integration) to load the project.
This automatically triggers CMake and creates all build files according to your toolchain.

That's it! You now have a working Visual Studio environment to build and execute the project.

For more information about the Visual Studio CMake integration and how to launch and debug targets, see [this page](https://learn.microsoft.com/en-us/cpp/build/cmake-projects-in-visual-studio?view=msvc-170).
