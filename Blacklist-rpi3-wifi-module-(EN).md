Disabled interger wifi on raspberry PI 3

How ?

Connect in ssh via putty ou winscp

Mount partition : 
`mount -o remount,rw /`

Edit this file : 

`nano /etc/modprobe.d/blacklist.conf`

Add this line : 
`
blacklist brcmfmac
`
save with ctrl+x + Y then reboot

Plug your wifi dongle , try again.