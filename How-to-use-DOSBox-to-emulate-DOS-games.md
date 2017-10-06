# Basic rundown

The basic way is pretty simple, here's an example with the game Alley Cat :
- Start by creating a folder for your game named AlleyCat.pc. The first part of the game before the '.' must have equal or less than 8 characters and avoid special characters.
- Inside this folder create a dosbox.bat file and edit its content to call the executable of the game (Be aware that for big games it's better to install them on your computer before beeing copied to Recalbox). Here for Alley Cat that gives us :
```
c: 
CAT.EXE
```
- The C: harddrive is positioned by DOSBOX to your game folder (so here C: is equal to the inside of /recalbox/share/roms/dos/AlleyCat.pc). So is '.'
- And that's it for the basic way, juste reboot or refresh your gamelist to play
- To exit the emulator, enter ctrl+F9 with your keyboard

# Advanced rundown

It is possible to add a custom dosbox.cfg in your game folder alongside the dosbox.bat file you already created, this will allow you to fine tweaks DOSBOX launch configuration to have a better experience with some games.
You can either copy a dosbox.conf file from \recalbox\share\system\configs\dosbox\dosbox.conf (be aware that the extension in the game folder must be cfg not conf) or use the following one : https://pastebin.com/13xrJdkw

Inside you can see the line mapperfile=mapper.map, this allow you on start to use a mapper.map file to map any control to your joystick, including mouse ! 
Even better this file can be created from inside your game by pressing ctrl+F1 at any time and your configuration with then be saved inside your gamefolder alongside your two dosbox.cfg and dosbox.bat files.

Some parameters from dosbox.cfg can also simply be put at the beginning of your dosbox.bat if you don't want to use the dosbox.cfg file but be aware that some of them won't work, everything graphics seems to work, but the mapperfile parameters doesn't work for instance.

# Converting a game to be used on Recalbox

Let's start from a game already converted for DOSBox use, like when bought on GOG or games from the excellent ExoDOS collection. The first step is to copy the content of the game folder.

The aim is mostly to convert the content of the dosbox.cfg and the bat file used to launch the game.
Let's take an example with WackyWheels

I'd advise against directly copying the dosbox.cfg (or .conf) file from the original folder as this can lead to emulator crashing bugs not easily debugged, copy the standard one linked above and then if you encounter any trouble, juste see if the original dosbox.cfg had any special configuration and try to apply it to your dosbox.cfg

First we will copy the content of the [autoexec] part from the doxbox.cfg part to the beginning of your dosbox.bat and convert paths. Here we have :
```
[autoexec] 
cd .. 
cd .. 
mount c .\games\WackyWhe  
imgmount d .\games\WackyWhe\cd\wackywheels.iso -t cdrom 
c: 
cd wacky
cls 
@ww
exit 
```
and that will give us in our dosbox.bat :
```
imgmount d .\cd\wackyw~1.iso -t cdrom
c: 
cd WACKY
WW.EXE
pause
```

## Explanations :
- As we saw, C: is already mounted by Recalbox DOSBox, so no need for that
- Paths are converted knowing that '.' is also set by Recalbox DOSBox to the game folder so this simplify configuration a lot and your game won't be linked to a folder (you can put in a subfolder)
- exit is removed because Recalbox DOSBox takes care of that too
- the imagmount path is simplified but we have to convert the longer-than-8-chars name of the iso to a standard DOS name (that is eight characters with the last two changed to ~1)
- @ww is changed to WW.EXE (just the executable file of the game)
- I put pause in there because it will allow you to pause the screen and easily debug DOS instructions, you can remove it after everything works fine

And that's it !
For some games there maybe a bat file launcher wich you can convert too, put its instruction after those of dosbox.cfg [autoexec] if the original games uses both files.