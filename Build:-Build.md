:warning: Building swift is currently not possible. We are working on a solution :warning: 

swift uses CMake as a buildfile generator and can be built on Windows, macOS and Linux.

The following pages provide instructions on setting up a swift development environment.
Of course, you can also use your preferred setup if it works with CMake projects.

- [Set up development environment with Visual Studio](./Build:-Build-with-Visual-Studio) (Windows)
- [Set up development environment with Qt Creator](./Build:-Build-with-Qt-Creator) (Windows, macOS, Linux)
- [Set up development environment with CLion](./Build:-Build-with-CLion) (Windows, macOS, Linux)

## Configuring the build process

The build process can be configured with CMake options.
These can be used, for example, to disable the building of sample applications or a specific simulator plugin.
For a list of all options, see the top-level [``CMakeLists.txt``](https://github.com/swift-project/pilotclient/blob/main/CMakeLists.txt).

These options can be changed by passing them to the CMake process at configuration time, like

```bash
cmake .. -DSWIFT_BUILD_XPLANE_PLUGIN=OFF
```

if invoking CMake from the terminal or through options in your IDE.

## Copy xswiftbus to X-Plane plugin folder

* Build the CMake ``install`` target.
This installs (copies) all built swift files into the ``CMAKE_INSTALL_PREFIX`` directory.
This path is set to some system default path by default.
You can change this path by passing it as an option to CMake or by setting this option in your IDE.
* Copy the ``CMAKE_INSTALL_PREFIX/xswiftbus`` folder to your X-Plane plugin directory.

![xswiftbusbuild2](https://github.com/swift-project/pilotclient/assets/1716810/47861c58-2036-4c5d-bd2e-76c62cbf110d)

Content of the xswiftbus folder
