
# HowTo Build with Debian 10 (Buster) and Ubuntu 20.04

Debian 10 and Ubuntu >= 18.04 contain all necessary libraries in the standard repository.
Building the garlic player becomes now relatively easy.

## Prepare to install and clone the GitHub repository

Get sure that you have an updated operating system

`sudo apt update && sudo apt upgrade`

Install all necessary dependencies.

`sudo apt install libqtav-dev git qt5-default qtwebengine5-dev g++ make`

`git clone https://github.com/sagiadinos/garlic-player`

We need to enter the directory and create a shadow-build dir so that we do not pollute the source code directory with configuration files

`cd garlic-player`

`mkdir build`

`cd build`

## Start the build process

`qmake ../src/complete.pro`

`make -j20`

The parameter -j tells make to execute many recipes simultaneously. Adjust as you like.

The compile/build process will take some time depending on your machine.
After the process successfully finishes you will find the binary in the bin-directory.
You can call it with `bin/garlic-player`.

If you do not want to use an X-Server (e.g. on embedded devices) you can run garlic-player with:

`bin/garlic-player -platform eglfs`

## Limitations (Update)
This HowTo will not work with 32Bit Raspberry Pi OS. Unfortunately the 32 Bit Raspbian delivers no qtwebengine5 for compatibility reasons. So you had to build Qt first. It works excellent with 64Bit Raspberry Pi OS Beta from July 2020.

It is generally a good idea to compile qtwebenegine manually, cause most binary distributions Qt have deactivated the hardware acceleration for webengine videos. But hardware accelerated video is especially for Digital Signage on IoT devices essentially.

![Image garlic player howto](https://garlic-player.com/images/howto.jpg)
