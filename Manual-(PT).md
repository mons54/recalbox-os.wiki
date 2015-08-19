# recalbox 3.2.0
## Manual v1

![](http://blog.recalbox.com/wp-content/uploads/2015/01/retrobox-etiquette.png)

http://www.recalbox.fr

- I - Primeira utilização
- II - Controles
 - A - Introdução
 - B - Carga de bateria
 - C - Associação
 - D - Adicionando um controle USB
 - E - Mapeando botões
 - F - Mapeando teclado
 - G - Controles GPIO
- III - EmulationStation
- IV - Durante o jogo
 - A - Saves
 - B - Comandos especiais
- V - Atualizações
- VI - Características de rede
 - A - Adicionando seus jogos
 - B - Jogos do Scummvm
 - C - Screenshots
 - D - Salvando seus saves
- VII - Solução de problemas
 - A - Controles
 - B - Outros
 - C - Hard reset



### Introdução
O recalbox é um sistema que permitirá que você jogue jogos retro facilmente.

Ele é executado em um mini computador chamado RaspberryPi, e utiliza um grupo de emuladores otimizados.

### I - Primeira utilização
O pacote recalbox contém:
- Um recalbox
- Cabo HDMI
- Cabo micro USB
- Duas portas USB
- Conversor USB -> mini USB com duas portas USB
- Dois controles sem fio
- E um adaptador MicroSD -> SD

A primeira coisa que você deve fazer é conectar o recalbox em uma televisão com o cabo HDMI.

Para ligar o recalbox, conecte o cabo de força micro USB nele.

Para desligar o sistema: aperte o botão Menu e escolha a opção “SAIR” e “DESLIGAR O SISTEMA”.  
Você pode então desconectar o cabo de força da placa.

### II - Controles
O recalbox vem com dois controles sem fio. Controle USB e controles de Playsation 3 são compatíveis.

#### A - Introdução
Os controles do Recalbox são similares ao controle de Playstation 3, 10 botões.
Você deve carregá-los diretamente em um cabo de força USB. Conecte o controle no recalbox apenas para associar seu controle com seu recalbox.

#### B - Carga
Os controles carregam diretamente no cabo de força USB. Conecte um cabo usb em um adaptador usb e o miniUSB no controle. Quando os quatro leds piscarem, o controle estará carregando.  
O controle estará carregado quando os leds estiverem apagados.

#### C - Associação
Como forma de associar um controle ao recalbox, conecte o controle no recalbox e espere 10 segundos. Você pode desconectar o controle e apertar o botão Home.


#### D - Adicionando um controle usb
Você pode adicionar controles USB no recalbox.

A maioria dos modelos são compatíveis.

Depois de plugar seu controle usb, aperte o START com o controle recalbox (ou ENTER no teclado) e selecione a opção “Configuração de controles”.

Então siga as instruções.

Os nomes dos botões são baseados no controle de Super Nintendo:
![](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/snes-controller.jpg)

 
Volte para a tela de configuração, atribua o controle para um jogador. Seu controle agora está configurado !



#### E - Mapeando botões

Para controles de 6 botões (snes, psx, arcade etc) os botões são mapeados para corresponder ao controle original.   
Para controles de 2 botões (nes, pcengine, gameboy etc) os botões utilizáveis são B e A.

#### F - Mapeando teclado
Se você falhou totalmente na configuração dos controles, você pode conectar um teclado usb no recalbox.
Enter é START, Barra de espaço é SELECT, Q é VOLTAR, S é OK.

#### G - Controles GPIO
Você pode conectar seus controles e botões diretamente na GPIO do Raspberry Pi. Ative os controles GPIO na seção "Opções de controles" e conecte seus controles seguindo o esquema abaixo.

![](https://github.com/DigitalLumberjack/mk_arcade_joystick_rpi/raw/master/wiki/images/mk_joystick_arcade_GPIOsb+.png)

Mais informações em https://github.com/DigitalLumberjack/mk_arcade_joystick_rpi

### III - EmulationStation

Quando você iniciar o sistema recalbox, a interface gráfica emulationstation aparecerá.
Você pode selecionar seus sistemas e carregar os jogos a partir dela.

A primeira tela é a tela de sistema : 

![](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/emulationstation.jpg)


Ela mostrará todos os sistemas disponíveis.

Quando você selecionar um sistema com o A, a tela mudará e mostrará todos os jogos disponíveis do sistema escolhido.

Quando o jogo está sendo executado, vá para a seção 'Durante o jogo' para ver como voltar para a interface gráfica.


**Comandos da interface gráfica :**

A -> Select  
B -> Voltar  
Start -> Menu  
Select -> Opções  
R -> Página seguinte
L -> Página anterior  


### IV - Durante o jogos

#### A - Saves 
Os emuladores de PSX, nes, mastersystem, megadrive, supernes, gameboy, atari2600, msx e pcengine permitem o uso de save state. Um save state é um salvamento rápido de um jogo e permite que você recarregue o jogo daquele exato ponto.

Com save states, você nunca mais precisará procurar por savepoints novamente !

É possível salvar mais de um save state por jogo se você mudar o slot de salvamento.


#### B - Comandos especiais
Quando você está em um jogo, os comandos especiais disponíveis são : 
A - SNES - MEGADRIVE - NES - MASTERSYSTEM - PSX - ATARI2600 - MSX - PCENGINE - GAMEBOY  

Aperte o hotkey mais um dos botões listados abaixo para executar os seguintes comandos: 

Y -> Salva um save state
X -> Carrega um save state  
Start -> Sair do jogo
B -> Menu do RetroArch
Up -> Decresce um slot de salvamento
Down -> Incremente um slot de salvamento
L1 -> Screenshot  
Right -> Acelera o jogo


No FBA e Mame, apertar o Select adiciona crédito no jogo.

### V - Atualizações
A atualização do recalbox pode ser feita no menu da interface gráfica. Conecte um cabo de rede no recalbox, aperte o Start e então selecione 'Atualizar sistema' com o botão A.

Depois da atualização, o sistema será reiniciado.


### VI - Características de rede
Se você conectar um cabo de rede no recalbox, ele compartilhará arquivos com sua rede local. No seu computador, entre em Redes no Windows Explorer e selecione o recalbox :

![](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/partagereseau-recalbox.jpg)



Você pode acessar todas as pastas compartilhadas do recalbox :

![](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/partagereseau.jpg)



#### A - Adicionando seus jogos
Copie os arquivos para a pasta correspondente.  
Voce deve extrair seus arquivos baixados antes de copiá-los.

Lista de extensões suportadas por sistema :

Nes : `.nes`  
MasterSystem : `.sms`  
Super Nes : `.smc` `.sfc`  
Megadrive : `.md` 
Playstation : `.img` `.iso` `.bin`  
Game Boy Advance : `.gba`  
Mame : `.zip`  
Atari 2600 : `.a26` `.bin`  
MSX : `.mx1` `.mx2` `.rom`  
PcEngine : `.pce` `.iso`  
GameBoy : `.gb` `.gbc`  

Não hesite em compartilhar seus jogos favoritos no fórum do recalbox !
http://blog.recalbox.fr/forums/

B - Jogos de Scummvm

Quando voce adicionar um jogo de Scummvm, é necessário descompactar os arquivos para uma pasta. Nessa pasta voce deverá incluir um arquivo com o nome [gameshortname].scummvm

Voce poderá encontrar os shortnames para todos os jogos suportados no site http://scummvm.org/compatibility/

Por exemplo, se voce copiar a pasta "Broken Sword 1" dentro da pasta scummvm, será necessário criar um arquivo, dentro dessa pasta, chamado sword1.scummvm

Seu jogo aparecerá na interface gráfica e voce poderá modificar seus metadados caso queira mostrar o nome completo do jogo.

#### C - Screenshots
Aperte Hotkey + L1 nos emuladores para tirar uma screenshot. O arquivo de extensão png é salvo na pasta “screenshots”, voce pode acessá-la através da rede.  
Compartilhe seus melhores screenshots conosco em http://blog.recalbox.fr/forums/

#### D - Salvando seus saves
A pasta “sauvegardes” compartilhada com o recalbox contém todos os saves e save states. Voce pode copiá-los se voce quer guardá-los em algum local seguro.


### VII - Solução de problemas

### A - Controles :

- O controle está piscando mas não está associado
Conecte o controle no recalbox e espere 10 segundos. Voce pode agora desconectar o controle e apertar o botão Home.

- O controle parece morto
Voce deve reiniciar o controle perssionando um pequeno botão atrás do controle em um pequeno buraco com um clips de papel.

### B - Outros

- Bordas pretas e imagem grande demais
Tente ativar o Overscan no menu do recalbox na opção "System Settings".
Utilize o controle remoto de sua televisão para procurar o menu de imagem, e ajuste o tamanho da tela para “1:1 pixel” ou “Completa”. Se não funcionar, voce deve ativar o overscan no arquivo config.txt do sistema.

### C - Hard reset
- Se voce quiser reiniciar o sistema, conecte um teclado usb e aperte a tecla Shift no processo de boot da placa. Voce pode reinstalar o recalboxOS a partir desse processo. Todos os seus dados serão excluídos.