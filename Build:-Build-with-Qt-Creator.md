## Download prerequisites

- [Git](http://git-scm.com/download/win)
- [Qt5](https://www.qt.io/download-qt-installer) (be sure to select "Qt Creator" in the component selection of the installer)
- C/C++ compiler:
    - Windows: Microsoft Visual C++ compiler (included with [Visual Studio Community](https://visualstudio.microsoft.com/); be sure to select C++ during installation)
    - macOS: Clang
    - Linux: GCC or Clang

## Clone the git repo

```sh
git clone https://github.com/swift-project/pilotclient.git
git submodule update --init
```

## Build
Open the ``CMakeLists.txt`` file located in the just cloned ``pilotclient`` folder with Qt Creator to load the project.
Next, press ``Configure Project``.
This triggers CMake and creates all build files according to your toolchain.

That's it! You now have a working Qt Creator environment to build and execute the project.

Different launch targets can be selected here:

<img src="https://github.com/swift-project/pilotclient/assets/1716810/d54d3714-c959-49f2-bb5a-de5aac5a9385" width=50% />

For more information on Qt Creator itself, see the [Qt Creator Manual](https://doc.qt.io/qtcreator/).
