### ¿Qué necesitamos? 

* Ordenador Windows
* [PSX2PSP v1.4.2](https://mega.co.nz/#!3RBCHKrT!aZ479mxBXzqvcp6TdRjz1-OKAzfCflmWjBd0PYh1bSg)
* Juego en formato ISO


Lo primero que tenemos que hacer es descargar el PSX2PSP versión 1.4.2 desde el enlace que os he indicado arriba. Una vez lo hemos abierto con el ejecutable veréis que la primera opción arriba a la izquierda es elegir una iso y si pulsáis en el desplegable, podéis seleccionar hasta 5 isos distintas. En el número uno escogéis el CD 1 (por ejemplo MGS) y en el número dos escogéis el CD 2. En Output PBP Folder seleccionáis donde queréis que realice el eboot (yo lo hago siempre en el escritorio, así lo tengo a mano). Los demás espacios los dejáis en blanco puesto que el Game Title, Game ID y todo lo relacionado con ello debería de haceroslo automático si tenéis una buena iso. Si no es tan fácil como buscar en internet el Game ID correspondiente y ya está. 
Una vez tenéis todo en orden le dais a convert... y LISTO.

Para que vaya bien, debéis de crear la carpeta Metal Gear Solid (o según cual sea tu juego) en ROMS->PSX de vuestra microSD (partición Share). En esa misma carpeta metéis el archivo eboot.pbp y no cambiáis el nombre. Así os quedará todo ordenado y no habrá conflictos si ponéis más de un eboot, ya que cada uno irá en su carpeta correspondiente. 

Ahora viene la parte más importante:

* Al entrar al juego apretáis el botón Hotkey + B, os desplazáis hasta Settings y ahí dentro activáis Configuration Save on Exit. Ojo al hacer esto que cualquier cambio que hagáis a partir de ahora dentro de esos menús quedará guardado para siempre. 
* El segundo paso es ir a Settings-Input Settings y bajar el cursor hasta las opciones disk eject toggle,  disk next y disk previous. Debéis de bindear cada una de estas opciones a un botón del pad y no es necesario pulsar la tecla hotkey para ello, pues el sistema ya la adjudica por predefinido. Es decir, si mapeais arriba en la cruceta para cambiar al disco siguiente, en el juego debéis de pulsar Hotkey+arriba.
* Cuando el juego os pida cambiar de CD, debéis de pulsar el atajo de Disk Eject Toogle (sacar CD) y después Disk Next (disco siguiente) o Disk Previous (disco anterior) si hiciera falta. 


Con esto hemos conseguido poder jugar a los juegos multidisco en Recalbox y ahorrar un CONSIDERABLE espacio en nuestra Micro SD realizando el eboot de todos los discos, pues estos se comprimen en nueve niveles diferentes de compresión.

NdA: Yo he utilizado la versión PSX2PSP 1.4.2 por que es la única que me permitía crear eboot multidiscos sin mucho jaleo. En teoría hay otra más avanzada pero ni instalando framework ni nada he podido :/