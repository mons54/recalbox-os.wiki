There are several version of the PS3 _sixaxis_ and _dualshock3_ available.

The recalbox support the official controllers by default. But if you have a GASIA on a Shanwan clone, you must change the driver in [[recalbox.conf|recalbox.conf-(EN)]] by modifying the line : 
`controllers.ps3.driver=official`

| Model  | Driver  |
| :------------ | :------------------- | 
| Sixaxis       | `official`           |
| Dualshock3    | `official`           |
| US Sixaxis    | `shanwan` :question: |
| Shanwan       | `shanwan`            |
| Gasia         | `gasia`              |
