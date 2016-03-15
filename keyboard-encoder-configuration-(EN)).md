# Introduction
This tutorial is for Recalbox 4.0.0 Beta 2 or later

Xarcade2jstick has been patched to support keyboard encoders. You may have to reconfigure a few keys of your encoder as, sadly, x-gaming Xarcade devices didn't mapped as usual mame controllers

# Adding your own keyboard encoder
As for now, only the 1st generation of IPAC has been included. If you have a different keyboard encoder, follow these steps :
* login to your recalbox locally or through SSH
* find your encoder's device name with `ls /dev/input/by-id`. Usually, there is a trailing kbd in the event name
* Now remount / as read-write `mount -o remount,rw /`
* Create an empty file that has the same name of your keyboard device found 2 steps above `touch /recalbox/share_init/system/configs/xarcade2jstick/_devicename_`
* Edit recalbox.conf and set `controllers.xarcade.enabled=1`
* Reboot by typing `reboot`

Recalbox is already configured for the devices

# Key mapping

Key | Player 1 | Player 2
----|----------|---------
Up | KEY_UP or KP_8 | KEY_R
Down | KEY_DOWN or KP_2 | KEY_F
Left | KEY_LEFT or KP_4 | KEY_D
Right | KEY_RIGHT or KP_6 | KEY_G
B | LEFT_SHIFT | KEY_W
A | KEY_Z | KEY_E
Y | LEFT_CTRL | KEY_A
X | LEFT_ALT | KEY_S
START | KEY_1 | KEY_2
SELECT | KEY_3 | KEY_4
L1 | KEY_SPACE | KEY_Q
R1 | KEY_X | [
HOTKEY | KEY_C | ]
