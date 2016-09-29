# Configure your 5" HDMI TFT screen

You can found this screen at  : http://www.banggood.com/5-Inch-800-x-480-HDMI-TFT-LCD-Touch-Screen-For-Raspberry-PI-2-Model-B-B-A-B-p-1023438.html

It is the equivalent of the Adafruit device : https://learn.adafruit.com/adafruit-5-800x480-tft-hdmi-monitor-touchscreen-backpack/overview

You can make it work on Recalbox by configuring the /boot/config.txt file 

Remember, the TFP401 driver does not have a video scaler! If you don't feed it exactly 800×480 pixels the image will not stretch/shrink to fit! So we need to configure the resolution in the config.txt

Now you should use a SSH connection to your Raspberry Pi to make/check the following steps (see https://github.com/recalbox/recalbox-os/wiki/Root-access-on-terminal-%28EN%29).

Turn the filesystem in ReadWrite mode to be able to make the modifications :
```
mount -o remount, rw /boot
mount -o remount, rw /
```
Edit the /boot/config.txt file with nano or vim and add :

```
# uncomment if hdmi display is not detected and composite is being output
hdmi_force_hotplug=1
 
# uncomment to force a specific HDMI mode (here we are forcing 800x480!)
hdmi_group=2
hdmi_mode=1
hdmi_mode=87
hdmi_cvt=800 480 60 6 0 0 0
 
max_usb_current=1

```
The line `max_usb_current=1` allows you to power supply the screen without an external power supply. Be sure that the main power supply is powerful enough for all your devices