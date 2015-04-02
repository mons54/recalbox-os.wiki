Na partição SHARE do recalbox tem um diretório chamado system e nesse diretório contém um arquivo chamado  recalbox.conf

A localização exata do arquivo fica em /recalbox/share/system/recalbox.conf

Esse arquivo permite que voce modifique algumas opções que não estão disponíveis no EmulationStation.

O que pode ser modificado :

Ocultar Kodi no EmulationStation
Executar Kodi ao iniciar o sistema
Evitar que o botão X inicie o Kodi
Ativar driver para joysticks plugados na GPIO (mk_arcade, marqs DB9 e gamecon)
Ajustar o nome da rede wifi e a senha
Ajustar a saída de áudio
Ajustar o idioma (sobrescrevendo a configuração do EmulationStation)
Ajustar o layout do teclado
Ajustar a zona de tempo
Ativar o xboxdrv substituindo o driver do kernel
Desativar a checagem de atualizações
Modificar a resolução de tela dos jogos

Apenas remova o ; na opção que voce deseja ativa, e modificar o valor correspondente ao que voce deseja.

Abaixo encontra-se o arquivo padrão:

# ATENÇÃO - ESSAS VARIÁVEIS SOBRESCREVERÃO AS CONFIGURAÇÕES DO EMULATIONSTATION. 

# Variável de sistema
# Voce pdoe configurar seu recalbox a partir daqui
# Para ajustar uma variável remova o primeiro ; da linha correspondente

# ------------ A - Kodi ----------- #
## 1 = Ativar e 0 = Desativar
## Mostrar ou esconder o Kodi no EmolationStation
;enable_kodi=1 
## Executar o Kodi ao iniciar o sistema
;kodi_at_start=0
## Ajustar  o bitão x como atalho (Ativo por padrão)
;kodi_by_xbutton=1



# ------------ B - Wifi ------------ #
## Ajuste diretamente o nome da sua rede wifi e senha
;wifi_ssid=Nome
;wifi_key=Senha



# ------------ C - Audio ------------ #
## Ajuste a saída de som
## Selecione entre auto, hdmi, jack
;audio_output=jack



# ------------ D - Controles de XBOX ------------ #
## 1 = Ativar e 0 = Desativar
## Controles de XBox jã são suportados, mas o xboxdrv pode resolver alguns problemas de incompatibilidade
## Desative isso se voce quiser utilizar controles de PS3
;enable_xbox_drv=0
## Ajuste a quantidade de controles que utilizarão xboxdrv
;xboxdrv_nb_controls=2



# ------------ E - Controles GPIO ------------ #
## Se um dos controles estiver ajustado com o valor 1, ajuste os outros para 0

## Controles GPIO
## Ativar controles GPIO (mk_arcard_joystick_rpi)
;enable_mk_gpio=0
## Argumento do mk_gpio (map=1 para apenas um controle no GPIO)
;mk_gpio_args=map=1,2

## Controles DB9
## Ativar drivres db9
;enable_db9=0
## Argumentos db9
;db9_args=map=1

## Controles gamecon
## Ativas controles gamecon, 
;enable_gamecon=0
## Argumentos gamecon
;gamecon_args=map=1



# ------------ F - Idioma e teclado ------------ #
## Ajuste o idioma do sistema : fr_FR, en_US, en_GB, de_DE, pt_BR, es_ES
;language=en_US
## Ajuste o layout do teclado : fr, en, de, us, es
;kb_layout=us
## Ajuste sua zona de tempo
## Selecione sua zona de tempo a partir de : ls /usr/share/zoneinfo/
;time_zone=Europe/Paris



# ------------ G - ATUALIZAÇÕES ------------ #
## Checagem automática de atualizações ao iniciar sistema
;enable_updates_check=1



# ------------ H - RESOLUÇÃO DE TELA DOS JOGOS ------------ #
## Ajuste a resolução de tela dos jogos na emulação
## Seleciona sua resolução com o comando: tvservice -m CEA
## mode 5: 1920x1080 @ 60Hz 16:9, clock:74MHz interlaced 
## mode 4: 1280x720 @ 60Hz 16:9, clock:74MHz progressive
;game_hdmi_mode=5



# ------------ I - ESCOLHA DE EMULADORES ----------- #
## Se dois emuladores estão disponíveis para uma plataforma voce pode escolher qual será o emulador utilizado
## SNES : utilize pocketsnes (recomendado para RPi1), catsfc ou snes9x
;snes_emulator=pocketsnes