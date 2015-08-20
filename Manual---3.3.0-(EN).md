# recalbox 3.3.X
## Manual v1.0

![](http://blog.recalbox.com/wp-content/uploads/2015/01/retrobox-etiquette.png)

http://www.recalbox.fr

- I - [First use](#first-use)
- II - Configuration
 - A - Controllers
   - 1 - PS3 controllers
    - 2 - XBox 360 controllers
    - 3 - Add an bluetooth controller
    - 4 - Configure a controller
    - 5 - Buttons mapping
    - 6 - Keyboard mapping
    - 7 - GPIO controllers
    - 8 - Virtual Gamepads
 - B - System settings
- III - EmulationStation
 - A - Presentation
 - B - Settings
   - 1 - System settings 
    - 2 - Game settings
    - 3 - Controller settings
    - 4 - UI settings
    - 5 - Sound settings
    - 6 - Network settings
 - C - Controls
 - D - Favorites
 - E - Scraper
- IV - During the game
 - A - Saves
 - B - Special commands
- V - Updates
- VI - Network features
 - A - Add your games
 - B - Scummvm Games
 - C - Screenshots
 - D - Save your saves
- VII - Kodi Media Center
- VIII - Troubleshooting
 - A - Controllers
 - B - Other
 - C - Hard reset
 - D - Root Access
- IX - recalbox.conf


## Introduction
The recalbox is a system that will allow you to play retro games easily.

It runs on a mini computer called the RaspberryPi, and uses a batch of optimized emulators.

## <a name='first-use'></a>I - First use
The necessary package :
- A raspberry PI 1 or 2
- 8GB or more SD/microSD card
- HDMI cable
- a micro USB power cable **> 1.5AMP**
- an USB or a Bluetooth controller

After the [[Installation|Installation-(EN)]], the first thing you have to do is to connect the recalbox to the TV with the HDMI cable.

To power on the recalbox, just plug the micro USB power cable in.

Many controllers work out of the box, but if you want to configure directly an USB controller, plug in a USB keyboard and see [Add an usb controller](#d---add-an-usb-controller)

To shut down the system : push on the start button and choose “QUIT” and “SHUTDOWN SYSTEM”.  
You can then unplug the power cable.

## II - Configuration

### A - Controllers
_PS3 Dualshock_ and _Xbox 360_ controllers are supported wireless. Many **USB** and **Bluetooth** controllers are supported too. For more information see the [peripheral compatibility list](https://github.com/digitalLumberjack/recalbox-os/wiki/Compatibility-%28EN%29)

#### 1 - PS3 controllers
You must have a bluetooth dongle to use a PS3 wireless controller.
You cannot charge the sisaxis on the RPi, you must charge controllers directly on the usb power.  
Plug the controller on the recalbox **only** to associate your controller with your recalbox.  
In order to associate a _PS3 controller_, plug the controller on the recalbox and **wait 10 seconds**. You can now unplug the controller and press the Home button.


#### 2 - XBox 360 controllers
XBox 360 Wireless controllers need a specific wireless receiver.  
If you have a XBox 360 wired or wireless, activate the [xboxdrv in recalbox.conf](https://github.com/digitalLumberjack/recalbox-os/wiki/recalbox.conf-%28EN%29) to have the best support possible.

Then reboot with your controller or wireless receiver plugged.

#### 3 - Add an bluetooth controller
To add a bluetooth controller, set your controller in pairing mode. For 8bitdo, see [[8bitdo on recalbox|8bitdo-on-recalbox-(EN)]]. 
The go to the menu with start button or a keyboard and select **Controller Settings**. 

Select then **Pair a bluetooth Controller** 
![](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/bluetooth-pair.jpg)

A list of detected controllers appears, just select yours and now the controller is paired ! Now you can configure it if it's not already a supported controller !


#### 4 - Configure a controller
You can add USB controllers on the recalbox.

Most of models are compatible, see the [compatibility list](https://github.com/digitalLumberjack/recalbox-os/wiki/Compatibility-%28EN%29)


After you plug your usb controller or paired your bluetooth controller, press START with an already configured controller (or ENTER on the keyboard) and select "Configure Inputs".

Then follow instructions. 

The last button, the **HOTKEY** is a button that will activate buttons combination (see [Special commands]()). It is recommended to use **L3** (the joystick click on dualshock) or _**SELECT**_  

Buttons names are based on the Super Nintendo controller :  
![](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/snes-controller.jpg)

The L and R buttons are based on Playstation controllers.


Pass any buttons you don't have by pressing a button for 2 seconds.


Back on the configuration screen, you can assign the controller to a player. Your controller is now configured !


#### 5 - Buttons mapping

For 6 buttons controllers (snes, psx, arcade etc) the buttons are mapped to corresponding buttons on the original controller.   
For 2 buttons controllers (nes, pcengine, gameboy etc) the mapped buttons are B and A.

#### 6 - Keyboard mapping
If you totally failed at the controller configuration, you can wire an usb keyboard to the recalbox.
Enter is **START**, Space is **SELECT**, Q is **BACK**, S is **OK**

#### 7 - GPIO controllers
You can connect your arcade joysticks and buttons directly on raspberry GPIOs. See [[GPIO controllers|GPIO-controllers - (EN)]]

You can connect original controllers from PSOne, Nes, Snes, Megradrive and other. See [[DB9 and Gamecon controllers|DB9-and-Gamecon-controllers-(EN)]]


#### 8 - Virtual Gamepads
With Miroof's [Virtual Gamepads](https://github.com/miroof/node-virtual-gamepads) you can add up to 4 controllers with your phones ! 
Just start your Internet Navigator on your phone, and type the recalbox IP you can get in the setting menu


### B - System Settings
You have two way of configuring your recalbox. The frontend Emulationstation offers many configurations features. See [[ANCHOR ES SEETINGS]]

But if you want to fine tuning emulators one by one, you should have a look at [[recalbox.conf|recalbox.conf-(EN)]]


## III - EmulationStation

### A - Presentation

When you start the recalbox system, the frontend emulationstation shows up.  
You can select your systems, launch your games, or acces configuration menu from here.

The first screen is the system screen : 

[![](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/emulationstation-350px.jpg)](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/emulationstation.jpg)

It shows all available systems.


### B - Settings

By pressing start, you will be able to change some system settings. 
![](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/settings.jpg)

#### 1 - SYSTEM SETTINGS
You will access **system information**, **language selection**, **overclock settings**, **updates settings** and **kodi settings**.  
You can change the overclock of your RPi1. The overclock speed order is *NONE* < *HIGH* < *TURBO* < *EXTREM*.  Extrem may void your warranty but is **the only one** that will give you really good performance on all emulators.  

#### 2 - GAME SETTINGS
You can set game options : **video ratio** (16/9, 4/3), **image smooth** and **rewind**

#### 3 - CONTROLLER SETTINGS
You can configure your controllers.

#### 4 - UI SETTINGS
You will have access to the frontend setting. You can set the overscan here if you have black border or a cropped image. See [[Overscan settings|Overscan-settings-(EN)]] for more informations.

#### 5 - SOUND SETTINGS
You can enable or disable **background sounds** in emulationstation, set **system volume** and choose **output device** (*auto*, *jack* or *hdmi*)  
Select jack to force analog output.  

#### 6 - NETWORK SETTINGS
You can enable and configure the **wifi** and the **hostname**, get the recalbox **IP**
Type the SSID of your network and the network key with a keyboard.  
Once you validate, the wifi is activated.  
A known bug is you cannot enter all the character you need for the SSID or the Key. 
You can configure directly your wifi from [[recalbox.conf|recalbox.conf-(EN)]]


### C - Controls

**Frontend commands :**

A → Select  
B → Back  
Y → Switch Favorite  
X → Launch Kodi  
Start → Menu  
Select → Options  
R → Next Page   
L → Previous Page  

When you select a system with A, the screen change and show all available games.

When the game is running, go to the section *During the game* to see how you can go back to the frontend.


### D - Favorites

You can set a game as favorite with pressing Y button. The game will be on top of the game list with a ☆ before its name. Toggle the favorite with Y.


### E - Scraper
For each game, you can get the cover and many information that will be displayed while browsing games in emulationstation. Press **START** and go to **SCRAPPER**. Then follow instructions. 



## IV - During the game

### A - Saves 
Emulators breing a very useful feature : save state. A saved state is a quick save of the game, and allows you to reload the game at this point.

With save states, you will never have to seek for a savepoint again !

You can save more than one state per game if you change the save slot.

You can save a state with **Hotkey** + **Y**


### B - Special commands
When you are in game, special commands are available.  

Press **Hotkey** on the controller and one of the following: 

Y → Save State  
X → Load State  
Start → Quit  
B → Menu  
Up → Save Slot -1  
Down → Save Slot +1  
L1 → Screenshot  
Right → Speedup game  


In FBA and Mame, press Select to add a credit.
In Mame, if you Hotkey is Select, you will have to quit with R1 + Start (in order to have select as coin)


You can access retroarch configuration menu with *Hotkey* + *B*
If you want to configure retroarch and save the config, you can select the "Save Settings on Exit" in the retroarch menu. After that, all configuration you make in rgui will be saved.

### V - Updates
The recalbox update can be done in the frontend menu. Configure the wifi or plug an ethernet cable on the recalbox, press Start and select "UPDATE" with A.

After the update, the system will reboot.


## VI - Network features
If you configured the wifi or plugged an Ethernet cable on the recalbox, it shares files on your local network. On your computer, got to Network on Windows explorer, and select the recalbox :

![](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/partagereseau-recalbox.jpg)



You can access all recalbox shared folders :

![](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/partagereseau.jpg)



### A - Add your games
Just copy the files in the corresponding folder. You can use either *.zip* files or uncompressed roms.

Don’t hesitate to share your favorite games in the recalbox forum !
http://blog.recalbox.fr/forums/

### B - Scummvm games
When you add a Scummvm game, it must be an uncompressed folder. In this folder, you will have to add a single file, named [gameshortname].scummvm

You can find shortnames for all supported games at http://scummvm.org/compatibility/

For example, if you copied the folder "Broken Sword 1" in the scummvm directory. In this folder create a file nammed sword1.scummvm

Your game will appear in the frontend, and you will be able to change it's metadata if you want to display a good name. 

### C - Screenshots
Press Hotkey + L1 in emulators to take a screenshot. The png file is saved in the "screenshots" directory, you can access on the network.  
Share your best screenshots with us on http://blog.recalbox.com/forums/

### D - Save your saves
The *sauvegardes* folder share contains all saves and saved states. You can copy all the files if you want to secure them.

## VII - Kodi Media Center
By pressing X button on your controller, you can launch Kodi Media Center, aka XBMC. You can also access Kodi by pressing start and launching it from the menu.

To quit Kodi, select "QUIT" in the program, and you will come back to recalboxOS.

## VIII - Troubleshooting

### A - Controllers :

- The PS3 controller is blinking but does not associate   
Plug a controller on the recalbox and wait 10 seconds. You can now unplug the controller and press the Home button.

- The PS3 controller seems dead  
You must reset the controller by pressing a little button behind the controller in a little hole, with a paperclip.

### B - Other

- Black border, image too big  
Use your tv remote to find the image menu, and set the image size to *1:1 pixel* or *full*.  
If it doesn't work, try to activate the overscan in the recalbox menu **System Settings**.

- Black screen on PC monitor
If you have a black screen on PC monitor (hdmi or dvi) edit the config.txt file (MAJ at start) and remove the line hdmi_drive=2


### C - Hard reset
- If you want to reset the system, plug an usb keyboard and press Shift at startup. You can reinstall recalboxOS from here. All your data will be erased.

### D - Root Access
- Use the username `root` and the password `recalboxroot` 
- You can connect through ssh to the recalbox. 
- You can access a terminal by quitting emulationstation with F4 and then press ALT+F2.  

## IX - recalbox.conf
The file `recalbox.conf` shared in the samba `system` directory is used to modify other settings that will not appear in the frontend.
See [[recalbox.conf|recalbox.conf-(EN)]]