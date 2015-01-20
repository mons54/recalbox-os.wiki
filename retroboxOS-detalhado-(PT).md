**retroboxOS** é um sistema operacional de código fonte aberto. Ele é uma distribuição baseada no linux, otimizada para processadores de arquitetura ARM do  RaspberryPI. 

## Buildroot
**retroboxOS** é compilado com buildroot.

Buildroot é uma ferramenta simples, eficiente e fácil de usar para criar sistemas Linux incorpodado através de cross-compilation. Ele compila todo sistema retroboxOS e softwares do código fonte, e cria os arquivos que serão copiados para seu cartão SD na instalação.

Ele cria um sistema incorporado Linux mínimo, correspondendo exatamento ao que voce quer que seu sistema tenha.
É por isso que o retroboxOS não possui gerenciador de pacotes, compiladores, cabeçalhos, etc...

## Projects
**retroboxOS** é o principal projeto, que agrega 3 sub-projetos compondo o sistema :

- **retrobox-buildroot** : 
https://github.com/digitalLumberjack/retrobox-buildroot (braço do retrobox)  
O projeto retrobox-buildroot é um sistema buildroot. Ele cria todo sistema linux que será executado no retrobox.
Voce pode compilar esse projeto, então copiar os arquivos de saída para um cartão SD formatado manualmente para rodar o sistema no raspberryPi. Porém existe um caminho melhor chamado retrobox-rescue.

- **retrobox-rescue** : 
https://github.com/digitalLumberjack/retrobox-rescue (braço do retrobox)  
Baseado no incrível NOOBS da equipe do rpi, o retrobox rescue permite voce instalar facilmente o  retroboxOS e ter a partição de recuperação no seu cartão SD. É um outro sistema operacional mínimo que fará o download do retroboxOS, formatar seu cartão SD e instalar o sistema para voce.  
Ele checará se uma nova versão está disponível a partir da internet antes de instalar a versão do cartão SD. 

- **retrobox-emulationstation** : 
https://github.com/digitalLumberjack/retrobox-emulationstation/tree/retrobox-buildroot  
Baseado no incrível emulationstation 2 desenvolvido por Aloshi, a interface gráfica sofreu pequenas modificações para ter suporte a músicas de fundo para cada sistema, seleção de idioma e configuração de controles.

Se voce quiser se aprofundar e aprender como compilar e modificar o retroboxOS, vá em [[Compilação & Modificações|Compilação-&-Modificações-(PT)]]

## Partitions
The retroboxOS is set up to run on 3 partitions : 
- The first partition of type FAT32, named BOOT, mounted on /boot on the system, contains all boot files
- The second partition of type EXT4, named root, mounted on / on the system, contains all the system
- The third partition of type FAT32, named SHARE, mounted on /retrobox/share on the system, contains all roms, bios, saves and screenshots.

