## Download prerequisites

- [Git](http://git-scm.com/download/win)
- [Visual Studio Community 2019 or 2022](https://visualstudio.microsoft.com/) (be sure to select C++ and CMake during installation)
- [Qt 6](https://www.qt.io/download-qt-installer)
    - Ideally install the exact Qt version currently used for swift, e.g. via the Qt Online Installer or ``aqtinstall``. See the README for the currently used version.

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
conan profile detect
conan profile path default
```
The last command displays the path to the conan profile file.
Append the following lines to this file:

```
[conf]
tools.cmake.cmaketoolchain:generator=Ninja
```

Depending on whether you want to build swift in Debug, RelWithDebInfo or Release mode, also adapt the ``build_type`` within the profile!

Then install the dependencies:

```
conan install . --output-folder=build_conan --build=missing --deployer=full_deploy
```

## Build

> [!TIP]
> It might be a good idea to exclude the build directory from your virus scanner, as otherwise new executable will not work properly.

Open the ``pilotclient`` folder in Visual Studio as described [here](https://learn.microsoft.com/en-us/cpp/build/cmake-projects-in-visual-studio?view=msvc-170#ide-integration) to load the project.
Select the corresponding CMake Preset (default is ``Development Debug``:

<img width="535" height="35" alt="Screenshot 2025-08-24 111510" src="https://github.com/user-attachments/assets/f72df7f7-89b5-44e8-9ce1-1aa4d2e60329" />


That's it! You now have a working Visual Studio environment to build and execute the project.

swift uses [CMake presets](https://cmake.org/cmake/help/latest/manual/cmake-presets.7.html) to configure CMake.
By default, the ``dev-debug`` (display name: Development Debug) profile will be loaded.
While this profile contains the required config for most of swift's components, some features, like the X-Plane and Microsoft simulator plugins are disabled.
For more information on how to extend the default profile to enable more features, see [this page](./Build:-Configure).

For more information about the Visual Studio CMake integration and how to launch and debug targets, see [this page](https://learn.microsoft.com/en-us/cpp/build/cmake-projects-in-visual-studio?view=msvc-170).
