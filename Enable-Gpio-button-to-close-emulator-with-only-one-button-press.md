 This python script for raspeberry pi enables a button to close the emulator by pressing a single Gpio button.
 It is compatible with any other function or script previously assigned to the buttons.
 The button selected by default is player one start, it can be changed (soon method and explanation) for any other as it does not delete any previous function.
 The emulator closes after holding down the button for at least 0.5 sec.
 The activation delay of the button can also be modified.
 
 **Necessary:**
 - A recalbox machine in raspeberry pi that uses Gpio controls (it is not necessary free button)
 - The raspeberry pi must have [Internet access](https://github.com/recalbox/recalbox-os/wiki/Manual-%28EN%29#user-content-6---network-settings) 
 - A computer from which to be able to make an [Root SSH session](https://github.com/recalbox/recalbox-os/wiki/Root-access-on-terminal-%28EN%29) with raspberry (on windows or mac you may need a program like putty)

**Installation:**
- Open an ssh session from your computer to the raspberry.
- Once connected copy and paste this command in the ssh session.
 
`wget -q -O /recalbox/share/system/exit-emu-1b-installer
https://gist.githubusercontent.com/Phantiss/3e0cab70f7084431e1c389d633e53662/raw/9aae97a6ee3338e377a1ec87742ead3eaa4fec8f/exit-emu-1b-installer && chmod 755 /recalbox/share/system/exit-emu-1b-installer && /recalbox/share/system/exit-emu-1b-installer`

After a few seconds if the result is an on-screen message sayin **Starting button**

Everything has gone correctly and we already have the button script installed and working.


**Installed Files:**

- [/recalbox/scripts/rpi-exit-emu-1b.py](https://gist.github.com/Phantiss/b9248718a208e293d332feed0a9cbc27)
- [/etc/init.d/S98exit-emu-1b](https://gist.github.com/Phantiss/813037bfd7c9d22a3cd2887714463eda)
  
**Warning**  
In default configuration of Retroarch the script closes the emulators by brute force using a command killall which depending on the core in use, could cause loss of some configuration change of the emulator made during the game. For example it happens with Mame2003.
To avoid this I have implemented the closing of the emulator via network command for retroarch, in order for this change to work, you must modify a parameter of Retroarch configuration.

* Open an [SSH](https://github.com/recalbox/recalbox-os/wiki/Root-access-on-terminal-%28EN%29) session
* Edit the file `nano /recalbox/share/system/configs/retroarch/retroarchcustom.cfg`
* Modify the parameter `network_cmd_enable = "false"`
* Leaving it in true `network_cmd_enable = "true"`
* Save changes `Crtl + x` then `y`  
  
Now retroarch will close correctly and you will not miss the configuration changes in the emus.

**Note:**  
This change only affects Retroarch, although this is covered most emulators of the system, emulators like Fb2x, scummvm or mupen64plus are still closed by brute force, as soon as I figure out another way I will implement it.

**Cheats:**  
If for any reason the script stops working and the button loses its function of closing the emulator you can recover its operation by means of the command:
`/etc/init.d/S98exit-emu-1b restart`   
you should type in an [SSH](https://github.com/recalbox/recalbox-os/wiki/Root-access-on-terminal-%28EN%29) session
