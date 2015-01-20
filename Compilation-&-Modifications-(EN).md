So here we are. You want to compile the retroboxOS. Maybe you even want to add you own components to the OS.
Be sure you understand the different projects composing the retroboxOS : [[retroboxOS detailled|retroboxOS-detailled-(EN)]]

The following will show you how to compile the projects, and create the retroboxOS sd card manually. If you just want to play, jump to [[Installation|Installation-(EN)]].

Don't forget that the `createRetroboxOS.sh` script, available in each [release](https://github.com/digitalLumberjack/retrobox-os/releases) of retroboxOS, can do the work for you too :)

## I - Compilation process
The first thing to do is to compile retrobox-buildroot project.  
Then you will have a choice :  
- compile the retrobox-rescue system and use it to install retrobox-os.
- manually create partitions on your sd card and install retroboxOS directly (not covered in this tutorial)

## II - retrobox-buildroot
### A - Compilation
To compile retrobox buildroot, install following dependencies : 
```
sudo apt-get install build-essential git libncurses5-dev qt5-default qttools5-dev-tools 
```
Then clone the repository and select the retrobox branch
```
git clone https://github.com/digitalLumberjack/retrobox-buildroot.git
cd retrobox-buildroot
git checkout retrobox
```

And launch make to compile the system 
```
make
```

At the en of the compilation, you will have 3 things to remind :  
- the file output/images/rootfs.tar.xs is your root filesystem.
- the files output/images/rpi-firmware and output/images/zImage (the kernel) are your retrobox boot partition.
- the files in output/target/retrobox/share will be your share partition
See below.

### B - Modification
There are two important directories in the retrobox-buildroot sources : 
- `board/retrobox/fsoverlay/` is the directory containing files that will replace or be added to the root partition. For example `board/retrobox/fsoverlay/etc/fstab` overwrites the original buildroot fstab to mount retrobox partitions on custom mountpoints. So if you have configuration files, assets etc, you will have to add them here.
- `package` is the directory containing all packages descriptor. Many software are already available, but if you want to add your own, it's here.

#### 1 - Configuration
You can configure the system with 
```
make menuconfig
```
This menu show system configuration, and package selection. 

#### 2 - Adding a package
If you want to add a package, you can base yourself on an existing package. Let's take `retrobox-emulationstation` as a study case :
``` 
$ ls package/retrobox-emulationstation/
Config.in  retrobox-emulationstation2-000-cmakelist.patch  retrobox-emulationstation2.mk
```

The Config.in will be used by buildroot to get information on the package, dependencies, messages etc...

All .patch files will be executed before compilation.

The mk file contains the commands to configure, build, and install the software.

Be sure to double check your variables name in files. For the restThe buildroot documentation is very clear : http://buildroot.uclibc.org/downloads/manual/manual.html

## II - retrobox-rescue
### A - Compilation
If you installed retrobox-buildroot dependencies, just clone and compile the retrobox-rescue project : 
```
git clone https://github.com/digitallumberjack/retrobox-rescue
cd retrobox-rescue
git checkout retrobox
lupdate -no-obsolete recovery/recovery.pro
./BUILDME.sh
```

At the end of the compilation, the retrobox-rescue system files that will be copied to the SD card are in `output/` directory.

## III - Creating the SD card
Now we have both retrobox-buildroot and retrobox-rescue systems compiled we will have to create the SD card.
Let's create a directory that will fake the sdcard root. You will just have to copy all files in this directory to a FAT 32 formatted SD card. Go back on the working directory and create this folder :
```
cd ..
mkdir SDCONTENT
```

Now we can copy the retrobox-rescue system : 
```
cp -r retrobox-rescue/output/* SDCONTENT
```

Retrobox rescue need 3 archives to install the retroboxOS 3 partitions: 
- the boot.tar.xz will be extracted to the first partition, type FAT32, named BOOT, mounted on /boot on the system
- the root.tar.xz will be extracted to the 2nd partition, type EXT4, named root, mounted on / on the system
- the share.tar.xz will be extracted to the 3rd partition, type FAT32, named SHARE, mounted on /retrobox/share on the system

Let's copy the root first : 
```
cp "retrobox-buildroot/output/images/rootfs.tar.xz" "SDCONTENT/os/retroboxOS/root.tar.xz"
```

Let's create and copy the boot : 

```
tar -cvf "SDCONTENT/os/retroboxOS/boot.tar" -C "retrobox-buildroot/output/images/rpi-firmware/" "../zImage" `ls retrobox-buildroot/output/images/rpi-firmware/`
xz "SDCONTENT/os/retroboxOS/boot.tar"
```

And finally let's create the share : 
```
tar -cvf "SDCONTENT/os/retroboxOS/share.tar" -C "retrobox-buildroot/output/target/retrobox/share/" `ls retrobox-buildroot/output/target/retrobox/share/`
xz "SDCONTENT/os/retroboxOS/share.tar"
```

Ok now you can copy all files in SDCONTENT to your SD card !

Boot on the RPi, and it's now a retrobox !