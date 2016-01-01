Kodi is integrated in recalbox.

You can either start it by pressing the **X** button, or pressing START + Selecting the first entry of the menu.

The [[recalbox.conf|recalbox.conf-(EN)]] contains some Kodi options. You can enable or disable kodi, enable the X button shortcut or auto start kodi on boot.  

Controllers are supported in Kodi. You can use **HDMI CEC** feature of your TV, to control Kodi from your tv remote, or **Yatse**, a Kodi remote for smartphone.

# Miscellaneous : 
## Power management with **HDMI CEC**
If you try to exit or to shutdown Kodi, your Raspberry will always send a shutdown HDMI order to your A/V amplifier + television. In consequence all your "peripherals" will be shut down.

To avoid this behaviour you have to disable "Shutdown peripheral on exit" parameter by going into:
> System -> Settings -> System -> Input Devices -> Peripherals -> CEC adapter

CEC Adapter, will in some cases allow control of your KODI via your regular TV remote if they all support CEC. _(Sends remote commands VIA HDMI cable to your PI. [Kodi CEC Wiki](http://kodi.wiki/view/CEC)) _

## Yatse configuration:
Yatse and some other APP's are remote controls for KODI. These apps often offer more control and more intuitive control of KODI. It's not required but if you find you like KODI, you will probably enjoy the experience with the APP remote better.
 
**First you'll have to start kodi on your recalbox.**

After the installation of the Yatse application, Yatse will search on your network for available Kodis.  

[![](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/yatse/configure_yatse_for_kodi_recalbox_1-300px.png)](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/yatse/configure_yatse_for_kodi_recalbox_1.png)

You can skip this step and go to the manual configuration.  
Just set the recalbox IP on your network (displayed in the _Network Option_ menu of recalbox) and the port to **8081**  

[![](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/yatse/configure_yatse_for_kodi_recalbox_2-300px.png)](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/yatse/configure_yatse_for_kodi_recalbox_2.png)

Now your Yatse controller is connected :  
 
[![](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/yatse/configure_yatse_for_kodi_recalbox_3-300px.png)](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/yatse/configure_yatse_for_kodi_recalbox_3.png)

If you like Yatse, please buy the unlocker for awesome new features. 

## Joystick configuration :
The configuration mapping between joystick and action in Kodi can be changed in the file /recalbox/configs/kodi/input.xml using actions and functions listed here http://kodi.wiki/view/Keymap#Commands

The current default mapping is :
- a: Select
- b: Back
- x: Stop
- y: Menu
- start: Pause
- select: ContextMenu
- pageup: nothing
- pagedown: nothing
- l2: nothing
- r2: nothing
- up: Up
- down: Down
- right: Right
- left: Left
- joystick1up: VolumeUp
- joystick1down: VolumeDown
- joystick1left: VolumeDown
- joystick1right: VolumeUp
- joystick2up: Up
- joystick2down: Down
- joystick2left: Left
- joystick2right: Right
- hotkey: nothing