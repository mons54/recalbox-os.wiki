Lá vamos nós. Se voce quer compilar o recalboxOS. Talvez queira acrescentar seus próprios componentes para o sistema operacional.
Tenha certeza que voce entender os diferentes projetos que compõe o recalboxOS : [[recalboxOS detalhado|recalboxOS-detalhado-(PT)]]

O que será mostrado a seguir é como voce pode compilas os projetos e criar o recalboxOS no cartão SD manualmente. Se voce deseja apenas jogar, vá para [[Instalação|Instalação-(PT)]].

Não esqueça que o script `createRecalboxOS.sh`, disponível em cada versão [release](https://github.com/digitalLumberjack/recalbox-os/releases) do recalboxOS, pode fazer o trabalho por voce também :)

## I - Processo de compilação
A primeira coisa a ser feita é compilar o projeto recalbox-buildroot.
Então voce terá que escolher :  
- Compilar o sistema recalbox-rescue e utilizá-lo para instalar o recalbox-os.
- Criar as partições manualmente no seu cartão SD e instalar o recalboxOS diretamente (não explicado nesse tutorial)

## II - recalbox-buildroot
### A - Compilação
Para compilar o recalbox buildroot, instale as seguintes dependências :
```
sudo apt-get install build-essential git libncurses5-dev qt5-default qttools5-dev-tools mercurial libdbus-glib-1-dev
```
Então clone o repositório e selecione o braço do recalbox
```
git clone https://github.com/digitalLumberjack/recalbox-buildroot.git
cd recalbox-buildroot
git checkout recalbox
```

E execute o make para compilar o sistema
```
make
```

No fim da compilação voce terá que lembrar de 3 coisas :  
- O arquivo output/images/rootfs.tar.xs é seu arquivo de sistema root.
- Os arquivos nas pastas output/images/rpi-firmware e output/images/zImage (o kernel) são a partição boot do recalbox.
- Os arquivos na pasta output/target/recalbox/share serão sua partição share
Veja abaixo.

### B - Modificações
Há dois importantes diretórios na fonte do recalbox-buildroot :
- `board/recalbox/fsoverlay/` é o diretório que contém os arquivos que serão substituídos os adicionados na partição root. Por exemplo `board/recalbox/fsoverlay/etc/fstab` substitui o arquivo fstab do buildroot original para montar as partições do recalbox nos pontos de montagem customizados. Então se voce tem arquivos de configuração, assets, etc, voce terá que adicioná-los aqui.
- `package` é o diretório que contém todos os descritores de pacotes. Muitos software estão disponíveis mas se voce quiser adicionar seu próprio software, deverá ser feito aqui.

#### 1 - Configuração
Voce pode configurar o sistema com
```
make menuconfig
```
Esse menu mostrará a configuração do sistema e a seleção de pacotes

#### 2 - Adicionando pacotes
Se voce quiser adicionar um pacote, voce pode se basear num pacote existente. Vamos usar o pacote `recalbox-emulationstation` como estudo de caso :
``` 
$ ls package/recalbox-emulationstation/
Config.in  recalbox-emulationstation2-000-cmakelist.patch  recalbox-emulationstation2.mk
```

O arquivo Config.in será utilizado pelo buildroot para pegar as informações no pacote, dependências, mensagens, etc,...

Todo arquivo .patch será executado antes da compilação.

O arquivo mk contém os comandos para configuração, construção e instalação do software.

Tenha certeza de checar duplamente os nomes das variáveis nos arquivos. Para o restante, a documentação do buildroot é muito clara : http://buildroot.uclibc.org/downloads/manual/manual.html

## II - recalbox-rescue
### A - Compilação
Se voce instalou as dependencias do recalbox-buildroot, clone e compile o projeto recalbox-rescue:
```
git clone https://github.com/digitallumberjack/recalbox-rescue
cd recalbox-rescue
git checkout recalbox
./BUILDME.sh
```

No fim da compilação, os arquivos de sistema do recalbox-rescue serão copiados para o cartão SD na pasta `output/`.

## III - Criando o cartão SD
Agora temos os sistemas recalbox-buildroot e recalbox-rescue systems compilados, teremos que criar o cartão SD.
Camos criar o diretório que fingirá ser o root do cartão SD. Será necessário copiar todos os arquivos nessa pasta para um cartão SD formatado em FAT 32. Volte para o diretório de trabalho e crie essa pasta :
```
cd ..
mkdir SDCONTENT
```

Agora copie o sistema recalbox-rescue :
```
cp -r recalbox-rescue/output/* SDCONTENT
```

Recalbox rescue precisa de 3 arquivos para instalar as 3 partições do recalboxOS :
- O arquivo boot.tar.xz será extraído para a primeira partição, tipo FAT32, chamada BOOT, montada em  /boot no sistema
- O arquivo root.tar.xz será extraído para a segunda partição, tipo EXT4, chamada root, montada em / no sistema
- O arquivo share.tar.xz será extraído na terceira partição, tipo FAT32, chamada SHARE, montada em /recalbox/share no sistema

Vamos copiar o root primeiro : 
```
cp "recalbox-buildroot/output/images/rootfs.tar.xz" "SDCONTENT/os/recalboxOS/root.tar.xz"
```

Vamos criar e copiar o boot : 

```
tar -cvf "SDCONTENT/os/recalboxOS/boot.tar" -C "recalbox-buildroot/output/images/rpi-firmware/" "../zImage" `ls recalbox-buildroot/output/images/rpi-firmware/`
xz "SDCONTENT/os/recalboxOS/boot.tar"
```

E finalmente vamos criar o share : 
```
tar -cvf "SDCONTENT/os/recalboxOS/share.tar" -C "recalbox-buildroot/output/target/recalbox/share/" `ls recalbox-buildroot/output/target/recalbox/share/`
xz "SDCONTENT/os/recalboxOS/share.tar"
```

Ok! Agora voce pode copiar todos os arquivo na pasta SDCONTENT para o seu cartão SD !

Boot seu RPi e agora é um recalbox !