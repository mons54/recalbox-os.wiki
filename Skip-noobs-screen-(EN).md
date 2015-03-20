You can win few seconds of boot time by forcing noob to boot on the `boot` partition directly.

Put your sd card in your personal computer. Open the `RECOVERY` partition and create a file named `autoboot.txt` 

Edit the file and add the following line : 
```
boot_partition=5
```

That will avoid the noobs screen and boot directly on recalboxOS.
If you want to reenable the noobs screen, just delete the `autoboot.txt` 