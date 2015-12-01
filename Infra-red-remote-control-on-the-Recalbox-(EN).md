The Recalbox can be controlled by almost any infra red remote control.

This feature is for the Kodi media center.

The cost is about 2€ and it is quite simple to do.

**Warning**: in case you updated the Recalbox from a version below beta 17, some files will be missing in the configuration. See "Advanced Configuration" paragraph to get them.

# I - Requirements
## A - IR receiver
To make all this work, you need mainly one thing, an IR receiver : a 38KHz TSOP4838 module (it works with some other modules).
You can find it in any electronic shop for about 1€ or on internet on amazon, ebay, ...

For example, i got mine here :
- http://www.amazon.fr/s/field-keywords=38KHz+TSOP4838
- http://www.amazon.com/s/field-keywords=38KHz+TSOP4838

![](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/ir/tsop.jpg)

## B - Jumpers female/female
To plug easyly your IR receiver, you need 3 jumpers. You can get them at the same place you get your IR receiver for some cents.

![](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/ir/jumpers.jpg)

## C - Schema
To plug the IR and the jumpers, use the following schema :

![](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/ir/schema.png)

At the end, it looks like this :

![](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/ir/montage.jpg)

## D - Remote control
Almost any remote control is supported, as soon it uses standards.

Personnaly, i've tested with success all the remotes of the house :
- the remote of the Philips hifi.
- the remote of the Samsung video recorder.
- an universal remote control.
- the remote of the Apple computer.

![](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/ir/remotes.jpg)

# II - Configuration
## A - config.txt
Open the file config.txt at the top of your sdcard (or /boot/config.txt from ssh)

Edit the following line and remove the #

 #dtoverlay=lirc-rpi

To get

 dtoverlay=lirc-rpi

![](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/ir/config.png)

Reboot the system.

`reboot`

## B - Remote configuration
### 1. IR events check
Check that the hardware is working.
Connect to the Recalbox via ssh or directly on the terminal (see [[Root access on terminal|Root-access-on-terminal-(EN)]])
and run the following commands :
`lsmod`

You must find 1 line starting by lirc_rpi.

![](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/ir/lsmod.png)

Then, run the following command :
`mode2 -d /dev/lirc0 -r -m`

Each time you press a key on any remote control in the direction of the Recalbox, it will display numbers.
Press Ctrl+c to quit.

![](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/ir/mode2.png)

### 2. Record your remote

![](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/ir/irrecord1.png)

![](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/ir/irrecord2.png)

![](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/ir/irrecord3.png)

![](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/ir/irrecord4.png)

![](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/ir/irrecord5.png)


### 3. Check custom remote event
### 4. Configuration file

# III - Advanced configuration
## A - Get configuration when upgrading from Recalbox < 3.3.0 beta17
The Recalbox includes some configuration files to make it easier to configure the remote.
However, so that you can change them as you want, the upgrade process doesn't update some directories, mainly the .kodi directory. So, if you upgraded from a previous version of Recalbox, you've to connect to the Recalbox using ssh and type the following commands :

`mkdir -p /root/.kodi/userdata/keymaps`

`cd /root/.kodi/userdata`

`wget http://xxx/Lircmap.xml`

`cd keymaps`

`wget http://xxx/remote.xml`

## B - lircd.conf
## C - Lircmap.xml
## D - remote.xml
