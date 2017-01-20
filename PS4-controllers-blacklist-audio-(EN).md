Connect in ssh via putty   
Mount partition :
```
mount -o remount,rw /   
```
Edit this file: 
```
nano /etc/modprobe.d/blacklist.conf   
```
Add this line:   
```
blacklist snd-usb-audio  
```
Save & reboot   
  