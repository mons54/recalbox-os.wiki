Es gibt verschiedene Versionen von den PlayStation 3 Controllern _sixaxis_ und _dualshock3_.  
  
Die offiziellen Controller werden von ***recalbox*** standardmässig unterstützt. Benutzt du jedoch einen **Gasia** oder **Shanwan** Klon-Controller, musst du die folgende Zeile in der [[recalbox.conf|recalbox.conf-(DE)]] ändern und den entsprechenen Wert aus der Tabelle unten entnehmen:  
  
`controllers.ps3.driver=official`  
  
| Model  | Treiber  |
| :------------ | :------------------- | 
| Sixaxis       | `official`           |
| Dualshock3    | `official`           |
| US Sixaxis    | `shanwan` :question: |
| Shanwan       | `shanwan`            |
| Gasia         | `gasia`              |
  
  
Wenn du nicht weisst, was für einen Klon-Controller du besitzt (Gasia oder Shanwan), kannst du bei eingestecktem Controller (USB) den [dmesg Befehl]( https://github.com/recalbox/recalbox-os/wiki/Probleml%C3%B6sung%3A-dmesg-Ausgang-%28DE%29) ausführen. Danach solltest du den Namen deines Controllers angezeigt bekommen.
