# Recalbox 4.1
PS4 pads are supported in bluetooth and USB. If you're having trouble with audio when plugged on USB, follow the next chapter.

# Recalbox 4.0.X
The PS4 controllers have an integrated audio module that prevents the broadcast of sound on your tv, or speaker.  
You need to blacklist audio module.   
    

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
  