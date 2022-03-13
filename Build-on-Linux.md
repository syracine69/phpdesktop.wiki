This page provides step by step instructions on how to build PHP Desktop Chrome for Linux from sources.

**Table of Contents**

* [Requirements](#requirements)
* [Download PHP Desktop sources](#download-php-desktop-sources)
* [Download CEF sources / prebuilt binaries](#download-cef-sources--prebuilt-binaries)
* [Add GTK+ 3 Development dependency](#add-gtk-3-development-dependency)
* Build cefclient and copy CEF files to phpdesktop
* Build PHP from sources
* Build phpdesktop-linux project

### Requirements

These instructions are for building the "linux99" branch (Chrome v99, CEF branch 4844).

Tested on Ubuntu 20.04 64-bit. Should work with newer versions as well.

Requirements:
* Ubuntu 18.04
* CMake 3.23.0
* G++ 7.5.0
* Ninja 1.10.2

Newer versions of tools should work, but if there are issues try downgrading.

### Download PHP Desktop sources

Clone git repository and checkout the "linux99" branch.

### Download CEF sources / prebuilt binaries

If you would like to use CEF prebuilt binaries then go to [Spotify Automated CEF Builds](https://cef-builds.spotifycdn.com/index.html). You have to download CEF for the same branch and revision that phpdesktop uses, see the `CEF.Readme.txt` file that includes version details. On Spotify page choose "Standard Distribution" binaries.

If you would like to build CEF from sources then see [CEF Branches and building](https://bitbucket.org/chromiumembedded/cef/wiki/BranchesAndBuilding) (external) wiki page.

### Add GTK+ 3 Development dependency

For Ubuntu, type `sudo apt-get install libgtk-3-dev` to install GTK+ 3 development package.

