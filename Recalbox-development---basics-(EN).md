# Introduction
You want to contribute to Recalbox ?

Find here the basis to know to understand how to compile sources, how sources are organized, how to send your patches.
Recalbox is based on a tool made to build linux distribution from scratch : Buildroot.

There are about 300 projects composing Recalbox : Linux, Retroarch, Kodi, openssl, nano, nodejs, lirc, ffmpeg, and the list continues.
The Recalbox project is mainly a way to describe how to download, configure and compile each of these programs (most of the job is done by the Buildroot project), and to add an overlay around that to tell what to start at the boot, etc.

# Recalbox main projects base
## EmulationStation (es)
EmulationStation is the main Recalbox user interface. It displays all available games available on your Recalbox, allows to configure your Recalbox.

## Retroarch and other Emulators
When you start a game in Recalbox, it starts an emulator. For example, Retroarch for the Super Nintendo. There are some other emulators for systems not supported by Retroarch or with less performances : Mupen64 (Nintendo64), Reicast (Dreamcast), Moonlight (streaming games from a pc)...

## Configgen
Configgen is a tool made for the Recalbox distribution. When you have a gamepad that is not supported by the Recalbox, you configure it one time in EmulationStation. When you start a game, configgen does the work to configure the configuration file of the emulator according to your pad. Configgen does more, but it's the main visible part.
When you start a game from es, es calls configgen that calls the emulator.

## Kodi
Kodi is a media center.

# Get and compile sources
## Requirements
To work on the Recalbox project, you need a linux box, generally, Ubuntu is used.

## Get sources and compile
At the time of this writting, the Recalbox current development version is 4.1. Use git branch to list branches to work on the most recent branch.

The lines above compile for the rpi2, but you can change it and get the list of available configs in configs/recalbox-*

```
sudo apt-get install build-essential git libncurses5-dev qt5-default qttools5-dev-tools mercurial libdbus-glib-1-dev texinfo zip default-jre imagemagick
git clone https://github.com/recalbox/recalbox-buildroot.git
cd recalbox-buildroot
git checkout origin/rb-4.1.X
make recalbox-rpi2_defconfig
make # takes between 3 and 5 hours
```

## Install your sources on an sd card
The result in an image in output/images/recalbox.img that you can copy using :
```
sudo dd if=output/images/recalbox/recalbox.img of=/dev/mmcblk0 bs=40M
```
If you build for rpi, you can build the sd card manually : start gparted, remove all partitions, and create 2 partitions : 1st partition is FAT32, 60M ; 2nd partition is ext4, 1.2G ; let the rest of the sd card empty.
Then, untar output/images/recalbox/boot.tar.xz on the 1st partition and output/images/recalbox/root.tar.xz on the 2nd one.

## Recalbox partitions
Recalbox uses 3 partitions.
* The first one is fat32 and is used for the boot, read only.
* The second is ext4 and is used for the system, read only.
* The third partition is created automatically on first Recalbox boot. It is ext4 and is used for user data.

# Source organisation

## configs 

## packages

## output/build

## output/target

