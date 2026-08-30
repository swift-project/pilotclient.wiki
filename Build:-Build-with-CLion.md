## Download prerequisites

- [Git](http://git-scm.com/download/win)
- [Qt](https://www.qt.io/download-qt-installer)
    - Ideally install the exact Qt version currently used for swift, e.g. via the Qt Online Installer or ``aqtinstall``. See the README for the currently used version.
- [CLion](https://www.jetbrains.com/clion/)
- Python
- Windows: A C++ compiler like the Microsoft Visual C++ compiler (included with [Visual Studio Community](https://visualstudio.microsoft.com/); be sure to select C++ during installation)
- CMake >= 3.26

## Clone the git repo

```sh
git clone https://github.com/swift-project/pilotclient.git
git submodule update --init
```

## Install required third-party dependencies

```bash
python3 -m venv .venv
source .venv/bin/activate # on Linux und macOS
.venv\Scripts\activate.bat # on Windows 
pip install conan
conan install . --output-folder=build_conan --build=missing --deployer=full_deploy
```

## Build
Open the ``pilotclient`` folder in CLion to load the project.
That's it! You now have a working CLion environment to build and execute the project.

swift uses [CMake presets](https://cmake.org/cmake/help/latest/manual/cmake-presets.7.html) to configure CMake.
By default, the ``dev-debug`` profile will be loaded.
While this profile contains the required config for most of swift's components, some features, like the X-Plane and Microsoft simulator plugins are disabled.
For more information on how to extend the default profile to enable more features, see [this page](./Build:-Configure).


Different launch targets can be selected here:

![clion_target_selection](https://github.com/swift-project/pilotclient/assets/1716810/5596544c-fa3a-418f-adeb-5a06cb32e581)

For more information on CLion itself, see the [CLion manual](https://www.jetbrains.com/clion/learn/).
