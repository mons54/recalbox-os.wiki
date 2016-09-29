This integration method is temporary and for Recalbox 4.0. With the next release 4.1, most of the manipulations will be superfluous due to the fbcp program integration.

# Configure your Adafruit 2,8" capacitive/resistive TFT screen

This screen can be found at https://www.adafruit.com/product/1601. As the overlays already exists for this screen in the directory /boot/overlays, it will be supported with a simple configuration. 

```
pitft28-capacitive.dtbo
pitft28-resistive.dtbo
```
Check if you have the capacitive or resistive version of the screen and adjust the dt-overlay line in config.txt.

This screen uses the SPI bus to be driven. It's low resolution allows us to get a good frame rate in emulation display. Not really 60fps, but more than the minimum of 30 fps thanks to the fcbp modified program (see https://github.com/recalbox/recalbox-os/wiki/Utility---Use-of-fbcp-for-small-TFT-screen-%28EN%29). 

To get the support of this screen, you need to had these lines in the config.txt file :
```
#overclocking extreme
arm_freq=1100
core_freq=550
sdram_freq=600
over_voltage=8
over_voltage_sdram=6
force_turbo=1
 
dtparam=spi=on
dtparam=i2c1=on
dtparam=i2c_arm=on
#forcing HDMI output at TFT screen resolution to be able to make the FB copy
#resolution configuration
hdmi_force_hotplug=1
hdmi_cvt=320 240 60 1 0 0 0
hdmi_group=2
hdmi_mode=87
# working config for speed
# 900 Mhz -> 48000000
# 1Ghz -> 35000000
#modification of the speed   
dtoverlay=pitft28-resistive,rotate=90,speed=22000000,fps=60
```

The speed bus has to be adjusted if you overclock your raspberry Pi to get a good image. These settings have been tested on a Raspberry P1 at 1.1Ghz. 

For a start you can try : 

```
dtoverlay=pitft28-resistive,rotate=90,speed=32000000,fps=20
```

In the case of a capacitive screen, just replace by 

```
dtoverlay=pitft28-capacitive,rotate=90,speed=32000000,fps=20
```

When rebooting, the screen should start with a white screen and after a few second, it sshould turn black. It's the sign that the screen is now supported. But you'll get no images until you are not running fbcp which copy the image from the HDMI output on the SPI bus for your TFT screen. We need to run the fbcp program. 

Now you should use a SSH connection to your Raspberry Pi to make/check the following steps (see https://github.com/recalbox/recalbox-os/wiki/Root-access-on-terminal-%28EN%29).

Get or compile the right binary from https://github.com/ian57/rpi-fbcp according to your Pi version. Copy it in the /usr/bin directory. You'll need to get write access on the system for that :

```
mount -o remount, rw /boot
mount -o remount, rw /
```

We can test the screen display by launching the program fbcp from the ssh connection by running :

```
fbcp
```

just type CTRL-C to stop the display. If it works we can go further and run fcbp at recalbox start.

Create a new file name S11fbcp in /etc/init.d/ :

```
#!/bin/sh
 
case "$1" in
        start)
                printf "Starting fbcp ... "
                start-stop-daemon -S -q -m -b -p /var/run/fbcp.pid --exec /usr/bin/fbcp -- -n
                echo "done."
                ;;
        stop)
                printf "Stopping fbcp ..."
                start-stop-daemon -K -q -p /var/run/fbcp.pid
                echo "done."
                ;;
        restart)
                $0 stop
                sleep 1
                $0 start
                ;;
        *)
                echo "usage: $0 {start|stop|restart}"
                ;;
esac
```
Make it runnable :

```
chmod 755 S11fbcp
```
This script will be launch at recalbox startup, and will run the fbcp program

Modifiy the recalbox.conf file like :

```
#global.videomode=DMT 87 HDMI
global.videomode=default

#global.ratio=auto
global.ratio=4/3
```

Save the file, and reboot. The screen should now work perfectly. If you encounter some problems, first check that the fbcp program is running with : 

```
ps aux | grep fbcp
```

This 2,8" screen works well but can be too small and too expensive (35€) regarding the chinise clones  (12€). Let's configure a Waveshare 3,2" TFT screen found on Banggood for a price lower than 15€

# Configure your Waveshare 3,2" resistif TFT screen

The screen is the following http://www.banggood.com/3_2-Inch-TFT-LCD-Display-Module-Touch-Screen-For-Raspberry-Pi-B-B-A-p-1011516.html. A 3.2 Inch TFT LCD Display Module Touch Screen For Raspberry Pi B+ B A+. It's resolution is the same as the 2,8" : 320x240. It is actually a waveshare screen http://www.waveshare.com/3.2inch-rpi-lcd-b.htm. 

This screen is not supported by default by the kernel overlays. We'll need to add the specific overlays for this type of screen to make it work. 

These files can be found at the following address : https://github.com/swkim01/waveshare-dtoverlays

Get the files waveshare35a-overlay.dtb and waveshare32b-overlay.dtb respectively for the WaveShare 3,2" 320x240 screen and the WaveShare 3,5" 320x480 screen. For the new 4.4 kernels, we have to rename the dtb files in dtbo files to match the new naming of the overlay tree. Rename waveshare35a-overlay.dtb to waveshare35a.dtbo and waveshare32b-overlay.dtb to waveshare32b.dtbo and copy them in the /boot/overlays directory

Now we modify the /boot/config.txt file to support the new screen :

```
#tft screen
 
#Waveshare 3.2 TFT Screen
#same resolution for hdmi and tft
hdmi_force_hotplug=1
hdmi_cvt=320 240 60 1 0 0 0
hdmi_group=2                
hdmi_mode=1                 
hdmi_mode=87                
 
dtparam=spi=on              
dtoverlay=waveshare32b:rotate=270,speed=82000000
```

We can test the screen display by launching the program fbcp from the ssh connection by running :

```
fbcp
```

just type CTRL-C to stop the display. If it works we can go further and run fcbp at recalbox start.

Create a new file name S11fbcp in /etc/init.d/ :

```
#!/bin/sh
 
case "$1" in
        start)
                printf "Starting fbcp ... "
                start-stop-daemon -S -q -m -b -p /var/run/fbcp.pid --exec /usr/bin/fbcp -- -n
                echo "done."
                ;;
        stop)
                printf "Stopping fbcp ..."
                start-stop-daemon -K -q -p /var/run/fbcp.pid
                echo "done."
                ;;
        restart)
                $0 stop
                sleep 1
                $0 start
                ;;
        *)
                echo "usage: $0 {start|stop|restart}"
                ;;
esac
```
Make it runnable :

```
chmod 755 S11fbcp
```
This script will be launch at recalbox startup, and will run the fbcp program

Modifiy the recalbox.conf file like :

```
#global.videomode=DMT 87 HDMI
global.videomode=default

#global.ratio=auto
global.ratio=4/3
```

Save the file, and reboot. The screen should now work perfectly. If you encounter some problems, first check that the fbcp program is running with : 

```
ps aux | grep fbcp
```

A video of a working screen

[![Waveshare 3,2" resistif TFT](http://img.youtube.com/vi/hcFk_vjQLVo/0.jpg)](http://www.youtube.com/watch?v=hcFk_vjQLVo)

https://youtu.be/hcFk_vjQLVo


# Why is the  Waveshare 3,5" resistif TFT screen is not usable with Recalbox

This screen cannot be used for arcade with recalbox. The SPI bus does not have sufficient bandwidth to deal with this resolution 480x320. If you increas the bus speed the display becomes unstable in colors. During my tests I only be able to get 20-25 FPS. This screen is usable with an X server but not in the arcade mode. 

As described in this page https://learn.adafruit.com/running-opengl-based-games-and-emulators-on-adafruit-pitft-displays/3-dot-5-pitft, it is not recommended to use this screen for gaming. "With twice as many pixels to push to the screen, the 3.5" PiTFT is noticably slower than its more compact brethren and we strongly recommend against it for gaming." Now you konw!

A video of a working 3,5 screen, but with FPS issues.

[![Waveshare 3,5" resistif TFT](http://img.youtube.com/vi/HJXQAEaVhKE/0.jpg)](http://www.youtube.com/watch?v=HJXQAEaVhKE)


https://youtu.be/HJXQAEaVhKE