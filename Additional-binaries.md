# Additional binaries
The binaries listed here are for special purpose users, and regular users do not need them.

## WelsonJS native components
* WelsonJS.Toolkit: [#1 (ics.catswords.net)](https://ics.catswords.net/welsonjs_toolkit.cab), [#2 (www.nuget.org)](https://www.nuget.org/packages/WelsonJS.Toolkit)
* WelsonJS.Launcher: [#1 (ics.catswords.net)](https://ics.catswords.net/welsonjs_launcher_latest.zip)
* All native components (including the Service): [#1 (ics.catswords.net)](https://ics.catswords.net/artifacts.zip), [#2 (ci.appveyor.com)](https://ci.appveyor.com/project/gnh1201/welsonjs/history)
* Setup (Installer) file: [#1 (ics.catswords.net)](https://ics.catswords.net/welsonjs_setup_latest.exe)

## Compression
* [PeaZip](https://peazip.github.io/)
* [7-Zip](https://www.7-zip.org/)
* LZ77 (aka. MsCompress)
* [WinRAR](https://prf.hn/click/camref:1011l44AEy/creativeref:1100l46768) (Non-free)
* [WinZIP](https://prf.hn/click/camref:1101lqkQn/creativeref:1101l49892) (Non-free)

## GTK
* [GTK+ for Windows Runtime Environment Installer](https://github.com/tschoonj/GTK-for-Windows-Runtime-Environment-Installer) [2.24.33-2021-01-30]
* [jopbrown/gtk-server](https://github.com/jopbrown/gtk-server) [gtk-server-2.4.5-gtk-2.24.32-win64]

## libffi
* [libffi for Windows](https://github.com/winlibs/libffi)

## Embeddable Python
* Python Windows embeddable package [3.10.2] 
    * Preconfigured `Embedded Python` for WelsonJS [zip](https://ics.catswords.net/welsonjs-preconfigured-python-3.10.2-embed.zip) [7z](https://ics.catswords.net/welsonjs-preconfigured-python-3.10.2-embed.7z)
    * [64-bit](https://www.python.org/downloads/release/python-3102/)
    * [32-bit](https://www.python.org/downloads/release/python-3102/)
* Python Modules (32bit or 64bit)
    * [Beautiful Soup](https://www.crummy.com/software/BeautifulSoup/bs4/doc/) [4.9.0] 
    * [python-nmap](https://bitbucket.org/xael/python-nmap) [0.7.1]
    * [pywin32](https://github.com/mhammond/pywin32) [Build 303]
    * [gRPC](https://github.com/grpc/grpc) [Release v1.57.0]

## Network tools
* [CURL for Windows](https://curl.se/windows/) [7.81.0]
* [basil00/Divert](https://github.com/basil00/Divert) [2.2.0]
* [vi/websocat](https://github.com/vi/websocat) [v1.9.0]
* [DDoSolitary/shadowsocks-libev-win](https://github.com/DDoSolitary/shadowsocks-libev-win) [Build 2022-01-18] [zip](https://ics.catswords.net/shadowsocks-libev-win-build-20220118.zip) [7z](https://ics.catswords.net/shadowsocks-libev-win-build-20220118.7z)
* [NMAP for Windows](https://nmap.org/download.html) [7.92]
* [THC Hydra for Windows](https://github.com/vanhauser-thc/thc-hydra) [v9.1]

## SDK (Software Development Kit)
* [Android SDK Platform Tools](https://developer.android.com/studio/releases/platform-tools) [r33.0.0]

## Runtimes
* [ChakraCore (x64/x86/ARM)](https://github.com/chakra-core/ChakraCore) [v1.11.24]
* [bytecodealliance/wasm-micro-runtime](https://github.com/bytecodealliance/wasm-micro-runtime) [44d75ce]

## Virtualization
* [OVFTool](https://developer.broadcom.com/tools/open-virtualization-format-ovf-tool/latest) - Open Virtualization Format (OVF) Tool for Broadcom/VMware virtualization infrastructures

## Native Build environments
* [WinLibs standalone build of GCC and MinGW-w64 for Windows](https://winlibs.com/)
* [The Go Programming Language](https://go.dev/)
* Example of the build script (Windows Batch):
    ```bat
    @echo off

    REM set required build-tools
    set PATH=%WINDIR%\System32
    REM set PATH=%PATH%;%CD%\packages\go1.14.6.windows-amd64\go\bin
    set PATH=%PATH%;%CD%\packages\git-2.28.0-64-bit\bin
    set PATH=%PATH%;%CD%\packages\winlibs-x86_64-posix-seh-gcc-10.2.0-llvm-10.0.0-mingw-w64-7.0.0-r2\mingw64\bin
    set GOPATH=%CD%\packages\build\go

    REM check a PATH variable
    echo %PATH%

    REM check a GOPATH variable
    REM echo %GOPATH%

    REM set destination folder
    set BINPATH=%CD%\bin
    rmdir %BINPATH% /s /q
    mkdir %BINPATH%

    REM INSERT YOUR CODE

    echo done
    ```
