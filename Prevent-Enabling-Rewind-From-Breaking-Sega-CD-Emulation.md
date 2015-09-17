When you enable game rewind functionality in the Emulation Station GUI Menu it turns it on for all systems by default. Thru my experience this breaks your ability to play Sega CD/Mega CD games. You can leave rewind on globally and turn it off just for the Sega CD by editing the recalbox configuration file from your PC.

Navigate to `\\recalbox\system` from your PC and open the file `recalbox.conf`

Add this line to the end of the file and save the changes:

`segacd.rewind=0` 

That's it!