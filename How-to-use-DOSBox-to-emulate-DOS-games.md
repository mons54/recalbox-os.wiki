# Basic rundown

The basic way is pretty simple, here's an example with the game Alley Cat :
- Start by creating a folder for your game named `AlleyCat.pc`. The first part of the game before the '.' must have equal or less than 8 characters and avoid special characters.
- Inside this folder create a dosbox.bat file and edit its content to call the executable of the game (Be aware that for big games it's better to install them on your computer before beeing copied to Recalbox). Here for Alley Cat that gives us :
```
c: 
CAT.EXE
```
- The C: harddrive is positioned by DOSBOX to your game folder (so here C: is equal to the inside of `/recalbox/share/roms/dos/AlleyCat.pc`). So is '.'
- And that's it for the basic way, juste reboot or refresh your gamelist to play
- To exit the emulator, enter ctrl+F9 with your keyboard

# Advanced rundown

You can add a custom `dosbox.cfg` in your game folder alongside `dosbox.bat`, this will allow you to fine tweaks DOSBOX launch configuration to have a better experience with some games.

You can either copy the `dosbox.conf` file from `\recalbox\share\system\configs\dosbox\dosbox.conf` (be aware that the extension in the game folder must be cfg not conf) or use the following one : https://pastebin.com/13xrJdkw

Inside you can see the line `mapperfile=mapper.map`, this allow you to use a `mapper.map` file to map any control to your joystick, including mouse !
This file can be created from inside your game by pressing ctrl+F1 at any time and will then be saved inside your gamefolder alongside your two `dosbox.cfg` and `dosbox.bat` files.

Some parameters from `dosbox.cfg` can also be put instead  at the beginning of your `dosbox.bat` if you don't want to use the `dosbox.cfg` file but be aware that some of them won't work, everything graphics seems to work, but the mapperfile parameter doesn't work for instance.

# Converting a game to be used on Recalbox

Let's start from a game already using DOSBox, like when bought on GOG or games from the excellent ExoDOS collection. The first step is to copy the content of the game folder.

We just have to convert the content of the dosbox.cfg and the bat file used to launch the game.
Let's take an example with WackyWheels

Do not directly copy the `dosbox.cfg` (or .conf) file from the original folder as this can lead to crashing bugs not easily debugged, copy the standard one linked above and then if you encounter any trouble, juste see if the original `dosbox.cfg` had any special configuration and try to apply it to your `dosbox.cfg`

First copy the content of the `[autoexec]` part from the `doxbox.cfg` part to the beginning of your `dosbox.bat` and convert paths. Here we have :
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
- the imagmount path is simplified but we have to convert the longer-than-8-chars name of the iso to a standard DOS name (that is eight characters with the last two changed to ~1, ~2 and ~3 etc. if you have several long filenames starting alike)
- @ww is changed to WW.EXE (just the executable file of the game)
- pause command allow you to pause the screen and easily debug DOS instructions, you can remove it after everything works fine

And that's it !
For some games there maybe a bat file launcher wich you can convert too, put its instruction after those of `dosbox.cfg`'s `[autoexec]` if the original games uses both files.


# Troubleshooting

**Image isn't in the right ratio :** for older games, you may have to adjust the `aspect=false` parameter to `aspect=true` to get the correct 4/3 ratio. Be aware that on newer games this may lead to performance problems

**Joystick is moving by itself :** try modifying `timed=false` to `timed=true`

**d-pad is not usable on xbox60 controller through the mapper :** yeah, it is usable in the mapper, but it doesn't seem to work in-game
