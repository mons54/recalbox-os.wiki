Lá vamos nós. Se voce quer compilar o retroboxOS. Talvez queira acrescentar seus próprios componentes para o sistema operacional.
Tenha certeza que voce entender os diferentes projetos que compõe o retroboxOS : [[retroboxOS detalhado|retroboxOS-detalhado-(PT)]]

O que será mostrado a seguir é como voce pode compilas os projetos e criar o retroboxOS no cartão SD manualmente. Se voce deseja apenas jogar, vá para [[Instalação|Instalação-(PT)]].

Não esqueça que o script `createRetroboxOS.sh`, disponível em cada versão [release](https://github.com/digitalLumberjack/retrobox-os/releases) do retroboxOS, pode fazer o trabalho por voce também :)

## I - Processo de compilação
A primeira coisa a ser feita é compilar o projeto retrobox-buildroot.  
Então voce terá que escolher :  
- Compilar o sistema retrobox-rescue e utilizá-lo para instalar o retrobox-os.
- Criar as partições manualmente no seu cartão SD e instalar o retroboxOS diretamente (não explicado nesse tutorial)

## II - retrobox-buildroot
### A - Compilação
Para compilar o retrobox buildroot, instale as seguintes dependências : 
```
sudo apt-get install build-essential git libncurses5-dev
```
Então clone o repositório e selecione o braço do retrobox
```
git clone https://github.com/digitalLumberjack/retrobox-buildroot.git
cd retrobox-buildroot
git checkout retrobox
```

E execute o make para compilar o sistema
```
make
```

No fim da compilação voce terá que lembrar de 3 coisas :  
- O arquivo output/images/rootfs.tar.xs é seu arquivo de sistema root.
- Os arquivos nas pastas output/images/rpi-firmware e output/images/zImage (o kernel) são a partição boot do retrobox.
- Os arquivos na pasta output/target/retrobox/share serão sua partição share
Veja abaixo.

### B - Modificações
Há dois importantes diretórios na fonte do retrobox-buildroot : 
- `board/retrobox/fsoverlay/` é o diretório que contém os arquivos que serão substituídos os adicionados na partição root. Por exemplo `board/retrobox/fsoverlay/etc/fstab` substitui o arquivo fstab do buildroot original para montar as partições do retrobox nos pontos de montagem customizados. Então se voce tem arquivos de configuração, assets, etc, voce terá que adicioná-los aqui.
- `package` é o diretório que contém todos os descritores de pacotes. Muitos software estão disponíveis mas se voce quiser adicionar seu próprio software, deverá ser feito aqui.

#### 1 - Configuração
Voce pode configurar o sistema com
```
make menuconfig
```
Esse menu mostrará a configuração do sistema e a seleção de pacotes

#### 2 - Adicionando pacotes
Se voce quiser adicionar um pacote, voce pode se basear num pacote existente. Vamos usar o pacote `retrobox-emulationstation` como estudo de caso :
``` 
$ ls package/retrobox-emulationstation/
Config.in  retrobox-emulationstation2-000-cmakelist.patch  retrobox-emulationstation2.mk
```

O arquivo Config.in será utilizado pelo buildroot para pegar as informações no pacote, dependências, mensagens, etc,...

Todo arquivo .patch será executado antes da compilação.

O arquivo mk contém os comandos para configuração, construção e instalação do software.

Tenha certeza de checar duplamente os nomes das variáveis nos arquivos. Para o restante, a documentação do buildroot é muito clara : http://buildroot.uclibc.org/downloads/manual/manual.html

## II - retrobox-rescue
### A - Compilação
Se voce instalou as dependencias do retrobox-buildroot, clone e compile o projeto retrobox-rescue: 
```
git clone https://github.com/digitallumberjack/retrobox-rescue
cd retrobox-rescue
git checkout retrobox
./BUILDME.sh
```

No fim da compilação, os arquivos de sistema do retrobox-rescue serão copiados para o cartão SD na pasta `output/`.

## III - Criando o cartão SD
Agora temos os sistemas retrobox-buildroot e retrobox-rescue systems compilados, teremos que criar o cartão SD.
Camos criar o diretório que fingirá ser o root do cartão SD. Será necessário copiar todos os arquivos nessa pasta para um cartão SD formatado em FAT 32. Volte para o diretório de trabalho e crie essa pasta :
```
cd ..
mkdir SDCONTENT
```

Agora copie o sistema retrobox-rescue : 
```
cp -r retrobox-rescue/output/* SDCONTENT
```

Retrobox rescue precisa de 3 arquivos para instalar as 3 partições do retroboxOS : 
- O arquivo boot.tar.xz será extraído para a primeira partição, tipo FAT32, chamada BOOT, montada em  /boot no sistema
- O arquivo root.tar.xz será extraído para a segunda partição, tipo EXT4, chamada root, montada em / no sistema
- O arquivo share.tar.xz será extraído na terceira partição, tipo FAT32, chamada SHARE, montada em /retrobox/share no sistema

Vamos copiar o root primeiro : 
```
cp "retrobox-buildroot/output/images/rootfs.tar.xz" "SDCONTENT/os/retroboxOS/root.tar.xz"
```

Vamos criar e copiar o boot : 

```
tar -cvf "SDCONTENT/os/retroboxOS/boot.tar" -C "retrobox-buildroot/output/images/rpi-firmware/" "../zImage" `ls retrobox-buildroot/output/images/rpi-firmware/`
xz "SDCONTENT/os/retroboxOS/boot.tar"
```

E finalmente vamos criar o share : 
```
tar -cvf "SDCONTENT/os/retroboxOS/share.tar" -C "retrobox-buildroot/output/target/retrobox/share/" `ls retrobox-buildroot/output/target/retrobox/share/`
xz "SDCONTENT/os/retroboxOS/share.tar"
```

Ok! Agora voce pode copiar todos os arquivo na pasta SDCONTENT para o seu cartão SD !

Boot seu RPi e agora é um retrobox !