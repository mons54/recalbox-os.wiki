# retrobox 2.8.0
## Manual v1

![](http://blog.retrobox.fr/wp-content/uploads/2015/01/retrobox-etiquette-250px.png)

http://www.retrobox.fr

- 1 - First use
- 2 - Controllers
 - I - Introduction
 - II - Charge
 - III - Association
 - IV - Add an usb controller
 - V - Buttons mapping
 - VI - Keyboard mapping
- 3 - EmulationStation
- 4 - During the game
 - I - Saves
 -II - Special commands
  -A - SNES - MEGADRIVE - NES - MASTERSYSTEM - PSX - ATARI2600 - MSX - PCENGINE - GAMEBOY
  -B - Gameboy Advance
  -C - FBA
- 5 - Updates
- 6 - Network features
 - I - Add your games
 - II - Screenshots
 - III - Save your saves
- 8 - Troubleshooting
 - I - Controllers
 - II - Other
 - III - Hard reset



Introduction
The retrobox is a system that will allow you to play retro games easily.

It runs on a mini computer called RaspberryPi, and use a batch of optimized emulators.

1 - First use
The retrobox package contains:
A retrobox
HDMI cable
micro USB cable
USB 2 ports power
USB -> mini USB with two usb ports
Two wireless controllers
MicroSD->SD adaptator

The first thing you have to do is to connect the retrobox to the TV with the HDMI cable. 

To power on the retrobox, just plug the micro USB power cable in. 

To shut down the system : push on the  button and choose “QUIT” and “SHUTDOWN SYSTEM” 

You can now unplug the alimentation cable.
2 - Controllers
The retrobox comes with two wireless controllers

I - Introduction
Retrobox controllers are DualShock3 controller types, 10 buttons.
You must charge controllers directly on the usb power. Plug the controller on the retrobox only to associate your controller with your retrobox.

II - Charge
Controllers charge directly on the usb power. Plug an usb cable into the usb adaptator and the miniUSB into the controller. When the 4 led blink, the controller is charging.
The controller is fully charged when the led are still.

III - Association
In order to associate a controller to the retrobox, plug a controller on the retrobox and wait 10 seconds. You can now unplug the controller and press the  button.


IV - Add an usb controller
You can add usb controllers on the retrobox.

Most of models are compatible.

After you plug your usb controller, press with a retrobox controller (or enter on the keyboard) and select “Configure Inputs”

Then follow intructions.

Buttons names are based on the Snes controller :


 

Back on the configuration screen, assign the controller to a player. Your controller is now configured !



V - Buttons mapping

For 6 buttons controllers (snes psx arcade etc) the buttons are mapped to corresponding buttons on the original controller. For 2 buttons controllers (nes, pcengine, gameboy etc) the usable buttons are   and 

VI - Keyboard mapping
If you totally failed at the controller configuration, you can wire an usb keyboard to the retrobox.
Enter is START, Space is SELECT, Q is BACK, S is OK


3 - EmulationStation

When you start the retrobox system, the frontend emulationstation shows up.
You can select your systems and launch your games from here.

The first screen is the system screen : 



It shows all systems available.


Each system display a list of games when you select one with :



When the game is running, go to the section Pendant le jeu to see how you can go back to the frontend.






Frontend commands :

Select

Back

Menu

Options

Next Page 

Previous Page



                                





4 - During the game

I - Saves 
PSX, nes, mastersystem, megadrive, supernes, gameboy, atari2600, msx et pcengine emulators allow save state. A saved state is a quick save of the game, and allows you to reload the game at this point.

With save states, you will never have to seek for a savepoint again !

You can save more than one state per game if you change the save slot.


II - Special commands
When you are in game, special commands are available : 
A - SNES - MEGADRIVE - NES - MASTERSYSTEM - PSX - ATARI2600 - MSX - PCENGINE - GAMEBOY
Push  or “P3” button (hotkey) on the controller and one of the following: 

Save State
+
Load State
+
Quit
+
Menu
+
Save Slot -1
+
Save Slot +1
+
Screenshot
+
Speedup game
+

B - Gameboy Advance
Press  +  to access menu. 
Then select “Quit Gpsp” and push  
C - FBA
In FBA, press  to add a credit and quit with  :
 + 


5 - Updates
The retrobox update can be done in the frontend menu. Plug an ethernet cable on the retrobox, press  and select “UPDATE” with  .

After the update, the system will reboot.


6 - Network features
If you plug an ethernet cable on the retrobox, it shares files on your local network. On your computer, got to Network on Windows explorer, and select the retrobox :



You can acces all retrobox shared folders : 



I - Add your games
Just copy the files in the corresponding folder.
You must unzip your downloaded files before copying it.








Here is the list of supported files :

Nes : .nes
MasterSystem : .sms
Super Nes : .smc .sfc
Megadrive : .md
Playstation : .img .iso .bin
Game Boy Advance : .gba
Mame : .zip
Atari 2600 : .a26
MSX : .mx1 .mx2
PcEngine : .pce
GameBoy : .gb .gbc

Don’t hesitate to share your favorite games in the retrobox forum !
http://blog.retrobox.fr/forums/ 
II - Screenshots
Press +  in mame, psx, nes, mastersystem, megadrive, supernes, gameboy, atari2600, msx and pcengine emulators to take a screenshot. The png file is saved in the “screenshots” directory, you can access on the network.
Share your best screenshots with us on http://blog.retrobox.fr/forums/ 

III - Save your saves
The “sauvegardes” folder share by te retrobox contains all saves and saved states. You can copy all the files if you want to secure them.


8 - Troubleshooting

I - Controllers :

The controller is blinking but does not associate 
Plug a controller on the retrobox and wait 10 seconds. You can now unplug the controller and press the  button.

The controller seems dead
You must reset the controller by pressing a little button behind the controller in a little hole, with a paperclip.

II - Other

Black border, image too big
Use your tv remote to find the image menu, and set the image size to “1:1 pixel” or “full”. If it doesn’t work, you must activate overscan in the config.txt of the system. The configuration in the frontend is coming soon)

III - Hard reset
If you want to reset the system, plug an usb keyboard and press Shift at startup. You can reinstall retroboxOS from here. All your data will be erased.

















