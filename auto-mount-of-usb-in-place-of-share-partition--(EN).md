Needs :

a USB KEY formated in FAT32

a Keyboard

Plug your USB Key on Recalbox.

Press **F4**, and **ALT+F2**. 

You can connect with SSH too.

login as **root**, password is **recalboxroot**

Type **mount**

`rootfs on / type rootfs (rw)`

`/dev/root on / type ext4 (rw,relatime,data=ordered)`

`devtmpfs on /dev type devtmpfs (rw,relatime,size=242096k,nr_inodes=60524,mode=75 5)`

`proc on /proc type proc (rw,relatime)`

`devpts on /dev/pts type devpts (rw,relatime,gid=5,mode=620,ptmxmode=000)`

`tmpfs on /dev/shm type tmpfs (rw,relatime,mode=777)`

`tmpfs on /tmp type tmpfs (rw,relatime)`

`sysfs on /sys type sysfs (rw,relatime)`

`/dev/mmcblk0p7 on /recalbox/share type vfat (rw,relatime,fmask=0022,dmask=0022,c odepage=437,iocharset=ascii,shortname=mixed,errors=remount-ro)`

`/dev/mmcblk0p5 on /boot type vfat (rw,relatime,fmask=0022,dmask=0022,codepage=43 7,iocharset=ascii,shortname=mixed,errors=remount-ro)`

`/dev/sda1 on /media/usb0 type vfat (rw,sync,nodev,noexec,noatime,nodiratime,fmas k=0022,dmask=0022,codepage=437,iocharset=ascii,shortname=mixed,errors=remount-ro _`

Search where is the key is mounted

/dev/sda1 on /media/usb0 type vfat **<-----**

Copy data from SD card to USB Key

cp -rv /recalbox/share/* /media/usb0/

Can be long why a lot of roms.

Now we edit the mount point

**vi /etc/fstab**

Push key **i** for edit

Add # on line `/dev/mmcblk0p7 on /recalbox/share type vfat (rw,relatime,fmask=0022,dmask=0022,c odepage=437,iocharset=ascii,shortname=mixed,errors=remount-ro)`

Like This

`#/dev/mmcblk0p7 on /recalbox/share type vfat (rw,relatime,fmask=0022,dmask=0022,c odepage=437,iocharset=ascii,shortname=mixed,errors=remount-ro)`


Add a that line at the end 

`/dev/sda1 /recalbox/share vfat defaults,rw 0 0`

Press **Escape** press key **:** press key **wq** press **Entrer**

**reboot**
