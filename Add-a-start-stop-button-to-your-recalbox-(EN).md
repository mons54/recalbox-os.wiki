You can now add a start/stop button on your **recalbox**.  
The button can either be a push button, aka _momentary switch_ or a _ON/OFF button_.  
![](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/switch/switch-battle.jpg)

To wire the button to the Raspberry Pi GPIO, just connect one pin to the **GPIO3** (the **fifth** gpio from top left), and an other to the ground on its right (the **sixth** gpio):  
![](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/switch/button-wire.png)


Last but not least, you must activate the support of your button in [recalbox.conf](https://github.com/recalbox/recalbox-os/wiki/recalbox.conf-%28EN%29), by adding one of the lines :  
- `system.power.switch=PIN56ONOFF` for a ON/OFF button
- `system.power.switch=PIN56PUSH` for a push button

And you have a recalbox that can be turned on/off with a simple button !

-----------------------------------

Since Recalbox 4.0 beta 4, there is another option where you can put additionaly a reset button and a LED.

In recalbox.conf, add/uncomment the following line:

- `system.power.switch=PIN356ONOFFRESET`

To wire the reset button to the Raspberry Pi GPIO, just connect one pin to the **GPIO2** (the **third** gpio from top left), and an other to the same ground as on/off button (the **sixth** gpio).
The LED is connected to **GPIO14** (the **eighth* gpio) and also to the ground.

To sum up:
- Power+ on **GPIO 3** (**PIN 5**)
- Reset+ on **GPIO 2** (**PIN 3**)
- LED+ on **GPIO 14** (**PIN 8**)
- Power-; Reset- and Led- on **Ground** (**PIN 6**)

Note that it only works with a momentary switch for reset and on/off switch for power.