# Configure your small TFT screen on DPI

## DPI (PARALLEL DISPLAY INTERFACE)
source  https://www.raspberrypi.org/documentation/hardware/raspberrypi/dpi/README.md

An up-to-24-bit parallel RGB interface is available on all Raspberry Pi boards with the 40 way header (A+, B+, Pi2, Pi3, Zero) and Compute Module. This interface allows parallel RGB displays to be attached to the Raspberry Pi GPIO either in RGB24 (8 bits for red, green and blue) or RGB666 (6 bits per colour) or RGB565 (5 bits red, 6 green, and 5 blue).

This interface is controlled by the GPU firmware and can be programmed by a user via special config.txt parameters and by enabling the correct Linux Device Tree overlay.

By sending the data via this parallel interface, with have no problem with Bus badwidth and display speed (FPS). But It uses almost all the GPIO pins.

This mode is very useful, you can tune very finely your display parameters : timings, resolutions etc.

This mode comes with new overlays, which allow you to produce a RGB signal thanks to the VGA666 (Gert Passive VGA adapter 666 for Raspberry-Pi B+ https://github.com/fenlogic/vga666) (http://www.banggood.com/VGA-666-Adapter-Board-For-Raspberry-Pi-3-Model-B-2B-B-A-p-1071309.html). 

```
dtoverlay=vga666
```

You will be able to use the 5" http://www.adafruit.com/products/1596, 7" http://www.adafruit.com/products/2354 Adafruit TFT screen thanks to the  Adafruit DPI TFT Kippah for Raspberry Pi with Touch Support https://www.adafruit.com/products/2453

```
dtoverlay=dpi24
```

## Geekwrom HD 3.5 Inch TFT Display Shield 800x480 For Raspberry Pi 3B 2B

This screen has a small size, and provides a 800x480 resolution. Its specifications arte quite good : 

![hd-tftScreen.png](http://images.morere.eu/hd-tftScreen.png)

I found this amazing screen on a chinise site : http://www.banggood.com/Geekwrom-HD-3_5-Inch-TFT-Display-Shield-800x480-For-Raspberry-Pi-3B-2B-With-2-Keys-And-Remote-IR-p-1069730.html for a price lower than 40€. 

This one 