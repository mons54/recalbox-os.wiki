You can now add a start/stop button on your **recalbox**.
The button can either be a push button, aka momentary switch or a ON/OFF button.  
![](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/switch/switch-battle.jpg)

To wire the button to the Raspberry Pi GPIO, just connect one pin to the GPIO3 (the fifth gpio from top left), and an other to the ground on its right (the sixth gpio):  
![](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/switch/button-wire.png)


Last but not least, you must activate the support of your button in recalbox.conf, by adding one of the lines :  
- `system.power.switch=PIN56ONOFF` for a ON/OFF button
- `system.power.switch=PIN56PUSH` for a push button

And you have a recalbox that can be turned on/off with a simple button !