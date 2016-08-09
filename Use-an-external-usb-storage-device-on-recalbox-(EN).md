You can easily use an external USB storage device to stock your roms, user data etc...

* First you must use a storage device (usb key, HDD with its own external power supply etc...) using one of these file system : **FAT32** , EXT4 or NTFS (the transfer rates may be low on NTS). 
Be sure to use a file system compatible with your PC's OS.
_**The system won't format your device, only create new files on it.**_

* Plug your USB device to your recalbox, then power on your recalbox. Once on the recalbox's frontend, press the **start button** to open the options menu, go to **system settings** and **storage device list**. Now, select your USB device in this list. The system will now reboot after the choice done.
During this reboot, recalboxOS will create on your USB device, a new folder called `recalbox` which will contain the `/share` partition of your recalbox.

* So to add your roms files, user data (save games, scrapes data, bios files etc...), you have to poweroff your recalbox. Then unplug your USB device from it, and plug it on your PC.
Now you have just to copy/paste all your file directly from your from computer to your USB device without using your local network to transfer files.
Once done, replug your USB device to your recalbox, power it on, and play.

With this method, system (on SD card) and share (on USB device) partitions are separated.
So if you have to reinstall your system, you'll keep your user data. You'll have just to select your USB device in the recalbox, and your recalbox will be ready to play.
