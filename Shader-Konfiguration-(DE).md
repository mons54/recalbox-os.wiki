### I - Einleitung
Shader sind Filter welche das Bild verändern während des Spiels. Diese werden oft gebraucht um ein «Retro» - Bild zu erhalten, welches einem alten Röhren-Bildschirm (auf welchen wir früher gespielt haben) sehr nahekommt.
Die verschiedenen Dateien in **_recalbox_** sind die folgenden:
- **glsl**: Der Shader selber.
- **glslp**: Die Shader - Voreinstellung. Kann mehrere Shader miteinander kombinieren.
- `/recalbox/share_init/system/configs/shadersets/xxx.cfg`: Die Konfigurations – Dateien für die Shader-Sets.

Die Shader-Set Konfigurations – Datei (**.cfg**) referenziert auf eine Shader – Voreinstellung (**glslp**) für jedes System auf der **_recalbox_**. Jede **glslp** - Datei referenziert auf eine oder mehrere Shader – Dateien (**glsl**).

### II – Shader - Sets
Mit den Shader – Sets können Shaders für alle deine Systeme konfiguriert werden mit einer einzigen Einstellung. Die Sets werden durch die Community erzeugt und werden für jede neue **_recalbox_** – Version optimiert.

Verfügbare Sets: 
- **scanlines**: Scanlines für alle Emulatoren aktivieren.
- **retro**: Wählt den «besten» Shader für jedes System welcher dem originalen Spielerlebnis am naheliegendsten ist. Diese Shader wurden durch die Community ausgewählt.
- **none**: Keine Shader aktiv.

Das **Shader – Set** welches aktiviert werden soll, kann im EmulationStation – Menü unter "**SPIELEINSTELLUNGEN**" oder direkt in [[recalbox.conf|recalbox.conf-(DE)]] mit der `global.shaderset` - Option ausgewählt werden.

### III - Selbstgemachte Shaders
Du kannst die Power der **Shader – Sets** mit einer starken Anpassung der _recalbox.conf_ – Datei kombinieren.

Das Set `global.shaderset` kann als Basis – Shader für jeden Emulator ausgewählt werden. Danach kann die Shader – Voreinstellung von einem System mit der `systemname.shader` - Option individuell verändert werden.
Die Standard Shader – Voreinstellungen sind abgelegt unter `/recalbox/share_init/shaders/`.   

**Beispiel:**
Du willst die besten Shadereinstellungen für alle Emulatoren mit einigen Ausnahmen: Keine Shader für den Gameboy, eine bereits bestehende Shader – Voreinstellung für den MegaDrive und eine selbstgemachte Shader – Voreinstellungen für den SNES:   

```
# Retro – Shader für alle Emulatoren aktivieren. Damit wurde die beste Auswahl getroffen.
global.shaderset=retro
# Der Gameboy jedoch erscheint visuell besser ohne aktivierte Shader
gb.shaders=
# Wir benutzen den bereits existierende **4xbr_retro.glslp** - Shader für den MegaDrive
megadrive.shaders=/recalbox/share_init/shaders/4xbr_retro.glslp
# Und ich will meine eigene (custom) Shader – Voreinstellung für das SNES aktivieren.
snes.shaders=/recalbox/share/shaders/custom/snes.glslp
```   
   
Die Shader können auch während des Spiels über den Controller gewechselt werden. Dazu werden die [Spezialfunktionen] (https://github.com/recalbox/recalbox-os/wiki/Manual-%28DE%29#duringgame-special) **Hotkey + R2** oder **Hotkey + L2** benutzt um den nächsten oder den vorhergehenden Shader zu sehen.

### IV - Screenshots
Keine Shader:  
![](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/shaders/nes-no-filter.png) 

Mit dem Retro Shader - Set:  
![](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/shaders/nes-caligari-115.png)