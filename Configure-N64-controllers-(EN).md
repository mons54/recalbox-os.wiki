Mupen64plus is not auto-configured by recalbox as the other emulators. So you need to do it manually.  
 
_For information : Your **Hotkey** button will be automatically assigned to the emulator exit function._

To configure your controler, you'll need information about it.
Go in [[root acces|Root-access-on-terminal-(EN)]], and use the [[jstest command|Test-your-joystick-with-jstest-(EN)]] :

`jstest /dev/input/js0`

In my case, I get : 

```
Joystick (Broadcom Bluetooth Wireless  Joystick                        ) has 6 axes (X, Y, Z, Rz, Hat0X, Hat0Y)
and 12 buttons (Trigger, ThumbBtn, ThumbBtn2, TopBtn, TopBtn2, PinkieBtn, BaseBtn, BaseBtn2, BaseBtn3, BaseBtn4, BaseBtn5, BaseBtn6).
```

Once the controller's name and each button identified, you need to edit this file `/usr/share/mupen64plus/InputAutoCfg.ini`

Use this command :

`nano  /usr/share/mupen64plus/InputAutoCfg.ini`

Now, to the end of the file, add the configuration's informations, like this :

```
[Broadcom Bluetooth Wireless  Joystick                        ]
plugged = True
plugin = 2
mouse = False
AnalogDeadzone = 4096,4096
AnalogPeak = 32768,32768
DPad R = hat(0 Right)
DPad L = hat(0 Left)
DPad D = hat(0 Down)
DPad U = hat(0 Up)
Start = button(9)
Z Trig = button(7)
B Button = button(2)
A Button = button(1)
C Button R = axis(3+)
C Button L = axis(3-)
C Button D = axis(2+)
C Button U = axis(2-)
R Trig = button(5)
L Trig = button(4)
Mempak switch = button(6)
Rumblepak switch = 
X Axis = axis(0-,0+)
Y Axis = axis(1-,1+)
```

Once your configuration ok, do `Ctrl+x` to exit nano, accept to overwrite the file with `y` and press `Enter` to exit.   
You can now start a N64 game, and test your configuration.
