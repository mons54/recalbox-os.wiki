As of version 4.0.0, the Recalbox is not secure against attacks in its default configuration.
As a general rule:
* Do not connect your Recalbox directly to the Internet
* Do not store any sensitive data on your Recalbox
* Make backups
* Turn off your Recalbox between sessions

# Root password

The Recalbox comes with a default root password. Up to version 4.0.0 it is possible to change the root password by doing the following, from a command prompt:
* Remount the / partition in read-write mode

    mount -o remount,rw /

* Change the root password

    passwd

Please note that you will have to redo this operation after an update, as updating the Recalbox overwrites files and reset the root password to its default value.
Version 4.1 and above should get rid of the default password.

# Network services

The Recalbox enables several services by default. While convenient, these are easy entry points for attackers. It is a good practice to disable any service you are not using by editing the 'Network' section of recalbox.conf

## Wifi

If you don't need any network connection or if you use a network cable, turn wifi off:

    wifi.enabled=0

Please note that Recalbox stores your wifi password in clear text in the field wifi.key, so make sure to clear this field when turning wifi off.
Version 4.1 shall not store the wifi password in clear text anymore.

## Samba

Samba is useful for file transfer from another computer. If you don't use this service, turn it off by using:

    system.samba.enabled=0

Version 4.1 should support password-protected Samba shares.

## Virtual Gamepads

Virtual gamepads enables you to use your phone or tablet as a gamepad. If you don't use these, turn off the service by typing:

    system.virtual-gamepads.enabled=0



These steps should make your box (and by consequence all devices connected to the same network) a little bit more secure.
