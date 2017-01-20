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
https://gist.github.com/Phantiss/3e0cab70f7084431e1c389d633e53662/raw/9b2138c196d7e6732eb9657c34029c51dd3b75db/exit-emu-1b-installer && chmod 755 /recalbox/share/system/exit-emu-1b-installer && /recalbox/share/system/exit-emu-1b-installer`

After a few seconds if the result is an on-screen message sayin **Starting button**

Everything has gone correctly and we already have the button script installed and working.


**Installed Files:**

- [/recalbox/scripts/rpi-exit-emu-1b.py](https://gist.github.com/Phantiss/b9248718a208e293d332feed0a9cbc27)
- [/etc/init.d/S98exit-emu-1b](https://gist.github.com/Phantiss/813037bfd7c9d22a3cd2887714463eda)


