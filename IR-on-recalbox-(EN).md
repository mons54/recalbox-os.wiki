The Recalbox can be controlled by any remote control.

It works only in the media center Kodi.

The cost is about 2€ and it is quite simple to do.

# I - Requirements
## A - IR receiver
To make all this work, you need mainly one thing, an IR receiver : a 38KHz TSOP4838 module (it works with some other modules).
You can find it in any electronic shop for about 1€ or on internet on amazon, ebay, ...

For example, i got mine here :
- http://www.amazon.fr/s/field-keywords=38KHz+TSOP4838
- http://www.amazon.com/s/field-keywords=38KHz+TSOP4838

[Image to put here]

## B - Jumpers female/female
To plug easyly your IR receiver, you need 3 jumpers. You can get them at the same place you get your IR receiver for some cents.

[Image to put here]

## C - Schema
To plug the IR and the jumpers, use the following schema :

[Image to put here]

At the end, it looks like this :

[Image to put here]

## D - Remote control
Almost any remote control is supported, as soon it uses standards.

Personnaly, i've tested with success all the remotes of the house :
- the remote of the Philips hifi.
- the remote of the Samsung video recorder.
- an universal remote control.
- the remote of the Apple computer.

[Image to put here]

# II - Configuration
## A - config.txt
Open the file config.txt at the top of your sdcard (or /boot/config.txt)

Edit the following line and remove the #

 #dtoverlay=lirc-rpi

To get

 dtoverlay=lirc-rpi

[Image to put here]

## B - Remote configuration
### 1. IR events check
Check that the hardware is working.
Connect to the Recalbox via ssh (using ssh or putty)
and run the following commands :
`lsmod`

You must find 1 line starting by lirc_rpi.

[Image to put here]

Then, run the following command :
`mode2 -d /dev/lirc0 -r -m`

Each time you press a key on any remote control in the direction of the Recalbox, it will display numbers.

[Image to put here]

### 2. Record your remote
### 3. Check custom remote event
### 4. Configuration file

# III - Advanced configuration
## A - lircd.conf
## B - Lircmap.xml
## C - remote.xml
