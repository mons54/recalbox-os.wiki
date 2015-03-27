You can automatically install recalboxOS on your raspberryPi without having to use an usb keyboard.

Follow these steps:

1. Delete the folder in `os̀  that does not correspond to your RPi. If you are on RPi1 remove `recalboxOS-rpi2`, if you are on RPi2 remove `recalboxOS-rpi` 

2. Edit the `recovery.cmdline` file and append `silentinstall` to the arguments list : 
``

When you now boot your Pi using an SD card containing the modified version of recalbox that you just created, it will automatically install recalboxOS boot into it after the installation has finished.