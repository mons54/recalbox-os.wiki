###What Unibios does:  
* Change region (Europe/USA/Japan) and Mode: (AES/MVS)  
* Access the soft dip to change game Difficulty/Life/Time etc  
* In-game Cheat database  
* Jukebox music player… and a lot more!  
  
###How to install it on PiFBA:  
1. Get it here (version 3.1): http://unibios.free.fr/download.html  
2. Extract the downloaded file, rename uni-bios.rom to asia-s3.rom.  
3. Open your own neogeo.zip, there should be a asia-s3.rom file inside, back it up if needed.  
4. Put the new renamed asia-s3.rom into neogeo.zip, replace it with the old one.  
5. Now upload the new neogeo.zip back to the Recalbox share folders, on both \bios and \finalburnalpha  

###How to install it on Fba_libretro : 
  
Launch a game and enter in the retroarch menu ( **Hotkey + B** )  

Go to  
> Quick Menu > Core Options  
 
and set :  
> Diagnostics > enabled  
> Neo geo Unibios > enabled 
  
###Usage:  

For Pifba
* Start up any neogeo game, you will see the new UNIVERSE BIOS v3.1 splash screen.  
* During this startup screen, press and hold BXY for region/mode setup, or hold ABX for dip switch menu.  
* To access the in-game menu, press and hold BXY+START at the same time.  

For fba libretro
* Start up any neogeo game, you will see the new UNIVERSE BIOS splash screen.  
* During this startup screen, press and hold CBA for region/mode setup - Press C to exit 
* To access the in-game menu, press and hold CBA+START at the same time.  