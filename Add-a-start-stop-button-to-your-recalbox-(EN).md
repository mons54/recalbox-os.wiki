You can now add a start/stop button on your recalbox.
The button can either be a push button, aka momentary switch or a ON/OFF button.
IMAGE

To wire the button to the Raspberry Pi GPIO, just connect on pin to the GPIO3 (the fifth gpio from top left), and an other to the ground on its right (the sixth gpio)
IMAGE

Last but not least, you can activate the support of your button in recalbox.conf, by adding one of the lines :  
- `system.power.switch=PIN56ONOFF` for a ON/OFF button
- `system.power.switch=PIN56PUSH` for a push button
