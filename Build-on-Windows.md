This page provides step by step instructions on how to build PHP Desktop Chrome from sources.

**Table of Contents**
* [Requirements](#requirements)
* [Download PHP Desktop sources](#download-php-desktop-sources)
* [Download CEF sources / prebuilt binaries](#download-cef-sources--prebuilt-binaries)
* [Build cefclient and copy CEF files to phpdesktop](#build-cefclient-and-copy-cef-files-to-phpdesktop)

### Requirements
These instructions are for building "chrome99" branch.

Requirements:
* Visual Studio 2022 Community Edition
* [Windows SDK 10.0.19041.685](https://developer.microsoft.com/en-us/windows/downloads/windows-sdk/)

### Download PHP Desktop sources
Clone git repository

### Download CEF sources / prebuilt binaries
If you would like to use CEF prebuilt binaries then go to [Spotify Automated CEF Builds](https://cef-builds.spotifycdn.com/index.html). You have to download CEF for the same branch and revision that phpdesktop uses, see "cef/README.txt". Look for CEF version in that file. Choose "Standard Distribution" binaries.

If you would like to build CEF from sources then see [CEF Branches and building](https://bitbucket.org/chromiumembedded/cef/wiki/BranchesAndBuilding) (external) wiki page.

### Build cefclient and copy CEF files to phpdesktop
The CEF binaries downloaded from Spotify after extracting have the "cef_binary_99.2.9+gf426765+chromium-99.0.4844.51_windows32" directory. From now on we will refer to this directory as "cef_binary/" directory.

1. Install CMake 3.19.8 or newer from [http://www.cmake.org/](http://www.cmake.org/) . During installation choose an option to add cmake to user's PATH.
2. Download Ninja from [https://github.com/ninja-build/ninja/releases](https://github.com/ninja-build/ninja/releases) . Put ninja.exe in your PATH or copy it to the build/ directory you will be creating in next step.
3. In "cef_binary/" create a "build" directory and enter it
4. Execute `"C:\Program Files\Microsoft Visual Studio\2022\Community\Msbuild\Auxiliary\Build\vcvarsall.bat" x86 store 10.0.19041.685` (with quotes) - this sets environment variables for VS2022 for current session - all further commands need to be executed in current command window
5. Execute `cmake -G "Ninja" -DCMAKE_BUILD_TYPE=Release -DUSE_SANDBOX=OFF -DCMAKE_SYSTEM_NAME=WindowsStore -DCMAKE_SYSTEM_VERSION=10 ..`
6. Execute `ninja cefclient`

