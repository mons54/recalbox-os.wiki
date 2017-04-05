## General:

#### What are high resolution textures?

High resolution (hi-res) textures are packages, which were created by fans in a better quality.

Rice, developer of the Rice Video Plugin, was the first who made it possible to get textures out of the game, modify them and reinsert them at a higher resolution. Now it was possible to replace the blurry texture in the game with a high definition version of it or with something completely different. Excited about the possibilities many graphic artist started to develop texture replacement packs of their beloved games.

## Important:

When you download an hi-res texture pack (google is your friend), look inside the readme file, the description, the forum post or whatever. Lots of these packs only works with an special rom file. For example the (U) rom works, the (E) rom not. Before you start you must to know that.

## Configuration:

#### Enable hi-resolution texture file loading in _recalbox_:

First we edit the _mupen64plus.cfg_ file to be able to load hi-res textures.   
Path to the folder is
`recalbox/share/system/configs/mupen64/`

Open the _mupen64plus.cfg_ file with an editor and change the following line:

from
```
# Enable hi-resolution texture file loading
LoadHiResTextures = False
```
 
to
```
# Enable hi-resolution texture file loading
LoadHiResTextures = True
```

#### Copy your hi-res textures to _recalbox_:

Location is
`recalbox/share/system/.local/share/mupen64plus/hires_texture/GAMENAME/`

When the hires_texture folder doesn’t exist, create one.

#### Enable Mupen64Plus emulator with RICE core:

You have copied the hi-res texture pack and the right rom (the rom in your n64 rom folder)?   
Ok, then reboot the system.   
- After the reboot go in ES to your rom and press _select_.   
- Now go to _edit metadata_   
- Change Emulator from _DEFAULT to MUPEN64PLUS_   
- Change Core from _DEFAULT to RICE_.   
- _Save_   

When the hi-res texture pack and the rom are good ones, the game started in hi-res.



## Troubleshooting:

#### You have completely followed the instructions above, but it still not work?

Maybe it is a naming convention problem.   
Most of the hi-res texture packs comes with the right folder name. But not all!   
The folder name must be exactly named how the internal game name of your rom.   

##### Attention:
The internal game name ist not the filename. 

##### An example:
The filename is `Mario Kart 64 (USA).v64`
but the internal rom name is `MARIOKART64`

#### How to check the internal rom name?

On Windows you can use for example Tool64 (google is also here your friend).

- Start Tool64
- File -> Open
- Select your rom folder

![](https://cloud.githubusercontent.com/assets/21189571/24706593/8056e6e8-1a10-11e7-8a42-7d87dda4f62f.png)

- Right click on the rom and select _Rom Properties…_

![](https://cloud.githubusercontent.com/assets/21189571/24706599/854a721e-1a10-11e7-84c8-2a2ccaffe667.png)


Look under Rom Info -> Rom Name: 