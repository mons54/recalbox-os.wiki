#**1 - Intro**
This tutoriel allows you to configure Moonlight on the recalbox

You Need :    

- A Controller
- The file Moonligth.sh.hide
- Steam Account
- A Nvidia supported Graphique Card

#**2 - Moonlight Configuration**
**_1-/ If you have a New Install:_**

Go to //recalbox/roms/moonlight or by ssh in /recalbox/share/roms/moonlight in this folder you have :    
- Moonlight.sh.hide
- Moonlight.conf    

**_2-/ if yous start with an older Beta ( Under Beta7 ):_**

Get the Moonlight.sh.hide here =>

rename **Moonlight.sh.hide** on **Moonlight.sh** open with notepad ++ or other the Moonlight.sh and replace by this [Moonlight.sh.hide_v2](https://github.com/steak3/recalbox-buildroot/blob/unified/board/recalbox/share/roms/moonlight/Moonlight.sh.hide_v2)

replace to **moonlight_ip=YOUR_IP_HERE** by **moonlight_ip=192.168.x.x** <== it's your PC IP adress

Save and Exit

remove **Moonlight.conf** possible problem here

in SSH on /recalbox/share/roms/moonlight launch command :

- ./Moonlight.sh pair    
if this command sucessfull you have this message :

   **Too many options: No such file or directory    
   Can't open configuration file: hosts/192.168.x.x.conf     
   Generating certificate...done    
   Please enter the following PIN on the target PC: 9958    
   Succesfully paired**      

on your PC you have a Nvidia popup for enter your Pin

Now controller Configuration, launch this command:

- ./Moonlight.sh map
and follow screen information.

reboot your recalbox and play with moonlight.

#**3 - ANNEXE**
you can modify the display configuration on Moonlight

720p in 30fps
1080p in 30fps

720p in 60fps
1080p in 60fps

you must change the Ligne 23 in Moonlight.sh :

cmd="moonlight stream -remote **-1080 -60fps** -keydir ${moonlight_keydir} -mapping ${moonlight_mapping} ${moonlight_ip}" ;;
replace **Bold** parameters according to your need