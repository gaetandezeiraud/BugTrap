[![Build BugTrap (All Configurations)](https://github.com/gaetandezeiraud/BugTrap/actions/workflows/build.yml/badge.svg)](https://github.com/gaetandezeiraud/BugTrap/actions/workflows/build.yml)

![GitHub License](https://img.shields.io/github/license/Brouilles/BugTrap)

# What changed?
This project is a fork of https://github.com/bchavez/BugTrap. With a different philosophy, **break things**, **remove deprecated stuff** and have a **light version that does the bare minimum** (generate and sending crash report to remote server or in a local folder).

## Changelog:    
* Add support for VS2026 (VS2022 and older are no longer supported)
* Add CMake support (native client)
* Replace .NET Framework with .NET 10 and later (managed client)
* Add support for https server
* Upgrade zlib
* Remove x86 support
* Remove BugTrap Server Application (deprecated)
* Remove MFC support
* Remove German translation
* Remove `WaitDlg` (doesn't seems very revelant to the today hardware standard, just a visual "flash"), `AnimProgressBar` and `ThemeXP`
* Remove "Mail to" feature
* Remove CrashExplorer (supposed to be replaced by a web interface)
* Remove `AboutDlg`

# BugTrap

BugTrap is a tool to catch unhandled exceptions in **unmanaged** code. BugTrap also supports sending crash reports to a remote server for analysis.

The original author, Maksim Pyatkovskiy, has a great [article about BugTrap on CodeProject](http://www.codeproject.com/Articles/14618/Catch-All-Bugs-with-BugTrap) that goes into detail about how BugTrap is used.

The BugTrap source code and binaries in this repository are granted by the original author under the MIT license. In other words, you're free to use BugTrap in commercial and non-commercial applications.

## Download & Install

* `BugTrap[U][D][N].dll` - BugTrap DLL module.
* `BugTrap[U][D][N].lib` - BugTrap library file used by linker.
  * **`[U]`** - Unicode aware version has 'U' letter. ANSI version doesn't have 'U' letter.
  * **`[D]`** - Debug version has 'D' letter. Release version doesn't have 'D' letter.
  * **`[N]`** - managed (.NET 10 and later) version has 'N' letter. Native version doesn't have 'N' letter.
* `Ijwhost.dll` - Microsoft loader for C++/CLI DLLs, required by the managed version only. Windows does not include it: ship it next to `BugTrap[D]N.dll`, otherwise .NET cannot load the DLL.
* `dbghelp.dll` - DbgHelp library (see ["BugTrap Developer's Guide"](https://raw.githubusercontent.com/Brouilles/BugTrap/master/doc/BugTrap.pdf)                                      for details).
* `BugTrap.h` - Header file with BugTrap API definitions.
* `BTTrace.h` - C++ wrapper of custom logging functions.
* `BTAtlWindow.h` - ATL/WTL exception handlers.

Please see ["BugTrap Developer's Guide"](https://raw.githubusercontent.com/Brouilles/BugTrap/master/doc/BugTrap.pdf) for additional information about file types used by BugTrap for Win32/x64.

## Build the managed client

The managed client targets `net10.0-windows` (x64). The same DLL runs on .NET 10 and later. The build needs Visual Studio 2026 with C++/CLI support and the .NET 10 SDK:

```
msbuild source/BugTrap.vs2026.slnx /p:Configuration=".NET Release" /p:Platform=x64
```

Reference `BugTrapN.dll` from a project that targets `net10.0-windows` or later. See `source/Examples/BugTrapNetTest`.

## Build with CMake

The native client builds with CMake and MSVC (x64).

```
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

Or from another CMake project:

```cmake
add_subdirectory(BugTrap)
target_link_libraries(MyGame PRIVATE BugTrap::BugTrap)
```

* `BUGTRAP_UNICODE` (default `ON`) builds `BugTrapU[D].dll`; `OFF` builds the multi-byte `BugTrap[D].dll`.
* The CRT is static (`/MT`, as in the Visual Studio projects) unless the parent project sets `CMAKE_MSVC_RUNTIME_LIBRARY`.
* Ship `dbghelp.dll` next to the DLL, as with the Visual Studio build.

## Screenshots
![Screenshot](https://raw.githubusercontent.com/Brouilles/BugTrap/master/doc/Screenshot2.png)

