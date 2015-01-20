# retrobox 2.8.0
## Manual v1

![](http://blog.retrobox.fr/wp-content/uploads/2015/01/retrobox-etiquette-250px.png)

http://www.retrobox.fr

- I - Primeira utilização
- II - Controles
 - A - Introdução
 - B - Carga de bateria
 - C - Associação
 - D - Adicionando um controle USB
 - E - Mapeando botões
 - F - Mapeando teclado
- III - EmulationStation
- IV - Durante o jogo
 - A - Saves
 - B - Comandos especiais
- V - Atualizações
- VI - Características de rede
 - A - Adicionando seus jogos
 - B - Screenshots
 - C - Salvando seus saves
- VII - Solução de problemas
 - A - Controles
 - B - Outros
 - C - Hard reset



### Introdução
O retrobox é um sistema que permitirá que voce jogos retro facilmente.

Ele é executado num mini computador chamado RaspberryPi, e utiliza um grupo de emuladores otimizados.

### I - Primeira utilização
O pacote retrobox contém:
- Um retrobox
- Cabo HDMI
- Cabo micro USB
- Duas portas USB
- Conversor USB -> mini USB com duas portas USB
- Dois controles sem fio
- E um adaptador MicroSD -> SD

A primeira coisa que voce deve fazer é conectar o retrobox na televisão com o cabo HDMI. 

Para ligar o retrobox, conecte o cabo de força micro USB nele. 

Para desligar o sistema : aperte o botão Menu e escolha a opção “SAIR” e “DESLIGAR O SISTEMA”.  
Voce pode então desconectar o cabo de força da placa.

### II - Controles
O retrobox vem com dois controles sem fio. Controle USB e controles de Playsation 3 são compatíveis.

#### A - Introdução
Os controles do Retrobox são similares ao controle de Playstation 3, 10 botões.  
Voce deve carregá-los diretamente num cabo de força USB. Conecte o controle no retrobox apenas para associar seu controle com seu retrobox.

#### B - Carga
Os controles carregam diretamente no cabo de força USB. Conecte um cabo usb num adaptador usb e o miniUSB no controle. Quando os quatro leds piscarem, o controle estará carregando.  
O controle estará carregado quando os leds estiverem apagados.

#### C - Associação
Como forma de associar um controle ao retrobox, conecte o controle no retrobox e espere 10 segundos. Voce pode desconectar o controle e apertar o botão Home.


#### D - Adicionando um controle usb
Voce pode adicionar controles usb no retrobox.

A maioria dos modelos são compatíveis.

Depois de plugar seu controle usb, aperte o START com o controle retrobox (ou ENTER no teclado) e selecione a opção “Configuração de controles”.

Então siga as instruções.

Os nomes dos botões são baseados no controle de Super Nintendo :
![](https://github.com/digitalLumberjack/retrobox-os/blob/master/wiki/images/snes-controller.jpg)

 
Volte para a tela de configuração, atribua o controle para um jogador. Seu controle agora está configurado !



#### E - Mapeando botões

Para controles de 6 botões (snes, psx, arcade etc) os botões são mapeados para corresponder ao controle original.   
Para controles de 2 botões (nes, pcengine, gameboy etc) os botões utilizáveis são B e A.

#### F - Mapeando teclado
Se voce falhou totalmente na configuração dos controles, voce pode conectar um teclado usb no retrobox.  
Enter é START, Barra de espaço é SELECT, Q é VOLTAR, S é OK

### III - EmulationStation

Quando voce iniciar o sistema retrobox, a interface gráfica emulationstation aparecerá.  
Voce pode selecionar seus sistemas e carregar os jogos a partir dela.

A primeira tela é a tela de sistema : 

![](https://github.com/digitalLumberjack/retrobox-os/blob/master/wiki/images/emulationstation.jpg)


Ela mostrará todos os sistemas disponíveis.

Quando voce selecionar um sistema com o A, a tela mudará e mostrará todos os jogos disponíveis do sistema escolhido.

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
Os emuladores de PSX, nes, mastersystem, megadrive, supernes, gameboy, atari2600, msx e pcengine permitem o uso de save state. Um save state é um salvamento rápido de um jogo e permite que voce recarregue o jogo daquele exato ponto.

Com save states, voce nunca mais precisará procurar por savepoints novamente !

Voce pode salvar mais de um save state por jogo se voce mudar o slot de salvamento.


#### B - Comandos especiais
Quando voce está num jogo, os comandos especiais disponíveis são : 
A - SNES - MEGADRIVE - NES - MASTERSYSTEM - PSX - ATARI2600 - MSX - PCENGINE - GAMEBOY  

Aperte o hotkey mais um dos botões listados abaixo para executar os seguintes comandos: 

Y -> Salva um save state
X -> Carrega um save state  
Select -> Sair do jogo
Start -> Menu do RetroArch
Up -> Decresce um slot de salvamento
Down -> Incremente um slot de salvamento
L1 -> Screenshot  
Right -> Acelera o jogo


No FBA e Mame, apertar o Select adiciona crédito no jogo.

### V - Atualizações
A atualização do retrobox pode ser feita no menu da interface gráfica. Conecte um cabo de rede no retrobox, aperte o Start e então selecione 'Atualizar sistema' com o botão A.

Depois da atualização, o sistema será reiniciado.


### VI - Características de rede
Se voce conectar um cabo de rede no retrobox, ele compartilhará arquivos com sua rede local. No seu computador, entre em Redes no Windows Explorer e selecione o retrobox :

![](https://github.com/digitalLumberjack/retrobox-os/blob/master/wiki/images/partagereseau-retrobox.jpg)



Voce pode acessar todas as pastas compartilhadas do retrobox : 

![](https://github.com/digitalLumberjack/retrobox-os/blob/master/wiki/images/partagereseau.jpg)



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

Não hesite em compartilhar seus jogos favoritos no fórum do retrobox !
http://blog.retrobox.fr/forums/ 

#### B - Screenshots
Aperte Hotkey + L1 nos emuladores para tirar uma screenshot. O arquivo de extensão png é salvo na pasta “screenshots”, voce pode acessá-la através da rede.  
Compartilhe seus melhores screenshots conosco em http://blog.retrobox.fr/forums/ 

#### C - Salvando seus saves
A pasta “sauvegardes” compartilhada com o retrobox contém todos os saves e save states. Voce pode copiá-los se voce quer guardá-los em algum local seguro.


### VII - Solução de problemas

### A - Controles :

- O controle está piscando mas não está associado
Conecte o controle no retrobox e espere 10 segundos. Voce pode agora desconectar o controle e apertar o botão Home.

- O controle parece morto
Voce deve reiniciar o controle perssionando um pequeno botão atrás do controle num pequeno buraco com um clips de papel.

### B - Outros

- Bordas pretas e imagem grande demais
Tente ativar o Overscan no menu do retrobox na opção "System Settings".  
Utilize o controle remoto de sua televisão para procurar o menu de imagem, e ajuste o tamanho da tela para “1:1 pixel” ou “Completa”. Se não funcionar, voce deve ativar o overscan no arquivo config.txt do sistema.

### C - Hard reset
- Se voce quiser reiniciar o sistema, conecte um teclado usb e aperte a tecla Shift no processo de boot da placa. Voce pode reinstalar o retroboxOS a partir desse processo. Todos os seus dados serão excluídos.