# Introduction
You want to contribute to Recalbox ?

Find here the basis to know to understand how to compile sources, how sources are organized, how to send your patches.
Recalbox is based on a tool made to build linux distribution from scratch : Buildroot.

There are about 300 projects composing Recalbox : Linux, Retroarch, Kodi, openssl, nano, nodejs, lirc, ffmpeg, and the list continues.
The Recalbox project is mainly a way to describe how to download, configure and compile each of these program (most of the job is done by the Buildroot project), and to add an overlay around that to tell what to start at the boot, etc.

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

# Source organisation
## configs 
## packages
## output/build
## output/target

