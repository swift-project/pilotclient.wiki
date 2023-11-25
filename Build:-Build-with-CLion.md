## Download prerequisites

- [Git](http://git-scm.com/download/win)
- [Qt5](https://www.qt.io/download-qt-installer)
- [CLion](https://www.jetbrains.com/clion/)
- Windows: A C++ compiler like the Microsoft Visual C++ compiler (included with [Visual Studio Community](https://www.visualstudio.com); be sure to select C++ during installation)

## Clone the git repo

```sh
git clone https://github.com/swift-project/pilotclient.git
git submodule update --init
```

## Build
Open the ``pilotclient`` folder in CLion to load the project.
This automatically triggers CMake and creates all build files according to your toolchain.

That's it! You now have a working CLion environment to build and execute the project.

Different launch targets can be selected here:

For more information on CLion itself, see the [CLion manual](https://www.jetbrains.com/clion/learn/).
