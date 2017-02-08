This python script for raspeberry pi enables a button to close the emulator by pressing a single Gpio button. It is compatible with any other function or script previously assigned to the buttons. The button selected by default is player one start, it can be changed during install for any other as it does not delete any previous function. The emulator closes after holding down the button for at least 0.5 sec. The activation delay of the button can also be modified.

### [](#necessary)Necessary:

*   A recalbox machine in raspeberry pi that uses Gpio controls (it is not necessary free button)
*   The raspeberry pi must have [Internet access](https://github.com/recalbox/recalbox-os/wiki/Manual-%28EN%29#user-content-6---network-settings)
*   A computer from which to be able to make an [Root SSH session](https://github.com/recalbox/recalbox-os/wiki/Root-access-on-terminal-%28EN%29) with raspberry (on windows or mac you may need a program like putty)

### [](#install)Install:

*   Open an ssh session from your computer to the raspberry.
*   Once connected copy and paste this command in the ssh session.

`wget --quiet --show-progress -O /recalbox/share/system/exit-emu-1b https://gist.githubusercontent.com/DjLeChuck/446cd415575f03c927627e378979027d/raw/7a06d2420a5185b25e23909b9d113cc9949363a9/exit-emu-1b-installer && chmod 755 /recalbox/share/system/exit-emu-1b && /recalbox/share/system/exit-emu-1b install`

The Installer will display a list of possible Gpio port mappings corresponding to the Gpio mapping for recalbox matching the following image:

![Gpio ports map](https://camo.githubusercontent.com/11bb2710fe442ef81c35af5f6579dd0036e74bc4/68747470733a2f2f7777772e64726f70626f782e636f6d2f732f6378786c386667686b6537786f346a2f6d6b5f6a6f79737469636b5f6172636164655f4750494f73622532422d686b2d56322e6a70673f7261773d31)

After selecting the port of the button to which you want the script to be assigned, the installer will ask for the delay time to exit the emulator, you must type the desired time in seconds.  
**(It is important to answer both questions or the installer will fail)**  
After a few seconds if the result is an on-screen message sayin **Starting button**

Everything has gone correctly and we already have the button script installed and working.

### [](#installed-files)Installed Files:

*   [/recalbox/scripts/rpi-exit-emu-1b.py](https://gist.github.com/DjLeChuck/445ce3d37f41f12d5bf8cb9482db4027)
*   [/etc/init.d/S98exit-emu-1b](https://gist.github.com/DjLeChuck/5f798b0d4af4071a92111bf61703aeb1)
*   [/recalbox/share/system/exit-emu-1b](https://gist.github.com/DjLeChuck/446cd415575f03c927627e378979027d)  

### [](#uninstall)Uninstall:

*   Open [ssh sesion](https://github.com/recalbox/recalbox-os/wiki/Root-access-on-terminal-(EN))
*   type `/recalbox/share/system/exit-emu-1b uninstall`  

### [](#warning)Warning

In default configuration of Retroarch the script closes the emulators by brute force using a command killall which depending on the core in use, could cause loss of some configuration change of the emulator made during the game. For example it happens with Mame2003. To avoid this I have implemented the closing of the emulator via network command for retroarch.

Now retroarch will close correctly and you will not miss the configuration changes in the emus.

### [](#note)Note:

This change only affects Retroarch, although this is covered most emulators of the system, emulators like Fb2x, scummvm or mupen64plus are still closed by brute force, as soon as I figure out another way I will implement it.

### [](#tipstricks)Tips&Tricks:

*   If at any time you need to assign the emulator close function to another button, you just have to re-run the installer by command `/recalbox/share/system/exit-emu-1b install` and in the installation put the new port number you want.  

*   If you modify the configuration of your emulator and leaving with the button assigned in the installation these are lost, make sure that in the file: `/recalbox/share/system/configs/retroarch/retroarchcustom.cfg`  
    Or in the custom retroarch configuration file that you use the parameter: `Network_cmd_enable` has value`= "true"`.  

*   If for any reason the script stops working and the button loses its function of closing the emulator you can recover its operation by means of the command:  
    `/etc/init.d/S98exit-emu-1b restart`  
    you should type in an [SSH](https://github.com/recalbox/recalbox-os/wiki/Root-access-on-terminal-%28EN%29) session.