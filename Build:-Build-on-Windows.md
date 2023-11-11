> :warning: **The information on this page is outdated and is provided merely for historical interest** :warning:

***

## Download prerequisites

- [Git](http://git-scm.com/download/win)
- [Visual Studio Community 2019](https://www.visualstudio.com) (be sure to select C++ during installation)
- [Qt5](https://www.qt.io/download-qt-installer)

## Clone the git repo

```
git clone ssh://git@dev.swift-project.org/source/pilotclient.git
git submodule update --init
```

<note important>As a developer you would normally wish to clone the latest
``main`` branch</note>

## Compile

<note tip>It might be a good idea to exclude the build directory from your virus scanner, as otherwise new executable will not work properly</note>

### With Qt Creator

Actually you should be able to directly open the cloned repo as project in QtC. Setup your Qt kit and then it should compile.

* After that you should be able to start your *swift* applications. Maybe you have to start QtC after the very first compilation to see that context menu.

<img src="https://github.com/swift-project/pilotclient/assets/1716810/d54d3714-c959-49f2-bb5a-de5aac5a9385" width=50% />

* If you change the branch or you pull a new swift version consider running ``qmake`` from the QtC again, sometimes new files are not recognized otherwise.

### With qmake and Visual C++ IDE


```
call "C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\VC\Auxiliary\Build\vcvarsall.bat" x86
qmake -tp vc -Wlogic -spec win32-msvc -r C:\path\to\swift\swift.pro
```


### With qmake and MinGW


```
qmake -Wlogic -spec win32-g++ -r C:\path\to\swift\swift.pro
mingw32-make
```

### With Clang

See [here](./Build:-Build-with-clang-on-Windows).
