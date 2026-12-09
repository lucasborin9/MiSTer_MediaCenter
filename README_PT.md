# MiSTer MediaCenter (MMC)

[English](README.md) · [Italiano](README_IT.md) · **Português (Brasil)**

<p align="center"><img src="docs/mmc.png" alt="MiSTer Media Center: DVD, MP3, DivX, Video CD, Super Video CD, CD Audio, H.264 1080p, Jellyfin" width="720"></p>

O MiSTer MediaCenter transforma o MiSTer FPGA (DE10-Nano) em um reprodutor de DVDs, Video CDs, Super Video CDs, arquivos de vídeo, música e de um servidor Jellyfin. Ele foi feito para vídeo em definição padrão em **TVs CRT a 15 kHz** (576i/480i, como um DVD player de verdade) e em TVs LCD por HDMI, as duas ao mesmo tempo.

> O código e a documentação foram escritos com a ajuda do Claude, a IA da Anthropic, e testados em MiSTers reais.

## Por que este fork

Este é um fork do [bonna79/MiSTer_MediaCenter](https://github.com/bonna79/MiSTer_MediaCenter) 4.6.3. O MMC vem do projeto original; este fork acrescenta:

- **CRTs em S-Video e composto.** Um segundo core do menu, `menu_mediacenter_yc.rbf`, envia a imagem de 15 kHz em Y/C (S-Video) ou composto em vez de SCART RGB. O FPGA não tem espaço para o acelerador H.264, o codificador Y/C e a saída VGA do scaler juntos, então este core tira dos pinos analógicos a saída do scaler, que o MMC não usa. O Main escolhe o core sozinho pelo `vga_mode` do `MiSTer.ini`: `svideo` ou `cvbs` carrega o core Y/C, qualquer outro valor o RGB. Testado em um CRT.
- **Inglês primeiro, mais português do Brasil.** Menus, scripts e áudio/legendas dos DVDs vêm em inglês por padrão. Italiano, espanhol, francês, alemão, japonês, chinês simplificado e agora português do Brasil se escolhem nas Configurações.
- **Novos controles.** Letras dos botões mostradas como em um controle Switch ou Xbox; A e Start tocam e pausam; B esconde os controles na tela antes de perguntar se quer sair; ZL/ZR pulam para o arquivo anterior ou seguinte; o próximo vídeo da pasta começa sozinho; sair do MMC pede confirmação. Veja [Controles](#controles).
- **Main sempre atualizado** com o [Main oficial do MiSTer](https://github.com/MiSTer-devel/Main_MiSTer). O MMC substitui o menu do MiSTer, então precisa acompanhar as correções e as atualizações de cores do Main oficial. Última sincronização: 6 de dezembro de 2026 (release 20261203 mais as correções seguintes).
- **Atualizações deste fork.** O `Update_Mister_Media_Center.sh` baixa as releases deste fork. Até o fork publicar a primeira release, o script para com "O GitHub nao responde" e não muda nada.

O histórico detalhado das versões originais (da 1.0 à 4.6.3, com os resultados dos testes) está no [projeto original](https://github.com/bonna79/MiSTer_MediaCenter).

## O que ele reproduz

| Disco ou arquivo | Como começa | Recursos |
| --- | --- | --- |
| DVD-Video, inclusive originais protegidos | Sozinho ao inserir o disco | Menus, capítulos, faixas de áudio, legendas, avanço/retrocesso rápido |
| Video CD 1.0–2.0, Super Video CD | Sozinho ao inserir o disco | Menus PBC, capítulos, faixas de áudio |
| DVDs de dados com DivX, MP4, MP3… | A lista de arquivos abre sozinha | Como os arquivos |
| Vídeo DivX, Xvid, MP4, MKV, MPEG, VOB | Pela lista de fontes (SD, USB, rede) | Faixas de áudio, legendas de texto, capítulos, avanço/retrocesso rápido |
| `.iso` de DVD e pastas `VIDEO_TS`, `.bin`/`.cue` de Super Video CD | Pela lista de fontes | Como o disco, com menus |
| MP3, Ogg, Opus, FLAC, WAV, AAC; MOD, XM, S3M, IT e outros módulos tracker | Pela lista de fontes | Tela de áudio com equalizador; uma pasta toca como álbum |
| CDs de áudio e imagens de áudio `.bin`/`.cue` | Sozinhos (a menos que `AUDIOCD=` diga outra coisa) | Faixas sem pausas, nomes do CD-Text |
| Filmes, séries e música do [Jellyfin](#jellyfin) | Lista de fontes → Jellyfin | Arquivo original quando possível, continua de onde você parou |
| Jogos de PSX, Saturn, Mega CD, PC Engine CD… | Sozinhos, com os `_Physical Disc Cores` | Cuidados pelo Main [Physical Disc](#jogos-mister-physical-disc) |

CD-Rs com DivX ou MP3 não começam sozinhos: abra pela lista de fontes → **Disco no leitor**.

**Resoluções recomendadas.** DVD, Video CD e DivX (até 720x576) tocam perfeitamente. H.264 de 8 bits até 1280x720 é fluido, e H.264 progressivo de 8 bits de 1024x400 até 2048x1088 (720p, 810p, 1080p, filmes como 1728x720) é fluido graças ao acelerador H.264 no FPGA. Outros vídeos HD, H.264 de 10 bits (Hi10p) e HEVC têm som limpo mas perdem muitos quadros: o ARM não tem decodificador de vídeo por hardware. Converta-os para resolução de DVD ou H.264 de 8 bits (por exemplo com o HandBrake). Em um CRT, alta definição não acrescenta nada mesmo.

## Instalação

### 1. Copie os arquivos

Baixe o `MiSTer_MediaCenter.zip` em [Releases](../../releases) e extraia na raiz do cartão SD (`/media/fat`): as pastas dele já correspondem às do cartão. Atualize sempre todos os arquivos juntos e depois reinicie o MiSTer.

| Arquivo | No cartão SD | O que é |
| --- | --- | --- |
| `MiSTer_MediaCenter` | `/media/fat/` | O Main usado no menu do MiSTer: reconhece os discos, abre o reprodutor, inicia os cores de jogos |
| `mediacenter` | `/media/fat/linux/` | O reprodutor |
| `menu_mediacenter.rbf` | `/media/fat/linux/` | Core do menu para SCART RGB: saída de 15 kHz, conversão de cores, acelerador H.264 |
| `menu_mediacenter_yc.rbf` | `/media/fat/linux/` | Core do menu para S-Video/composto (usado com `vga_mode=svideo` ou `cvbs`) |
| `Mister_Media_Center.sh` | `/media/fat/Scripts/` | Abre o MMC por **Scripts** |
| `Update_Mister_Media_Center.sh` | `/media/fat/Scripts/` | Instala ou atualiza o MMC pelo GitHub |
| `Mister_Media_Center.mgl` | `/media/fat/_Utility/` | Abre o MMC pela lista de cores (pasta **Utility**) |
| `libdvdcss.so.2` | `/media/fat/dvdcss/` | Lê DVDs protegidos ([libdvdcss da VideoLAN](https://www.videolan.org/developers/libdvdcss.html)). Alguns países proíbem contornar a proteção contra cópia: confira a lei do seu. Sem ela só tocam DVDs não protegidos |
| `MMC_MiSTer_ini.txt` | `/media/fat/` | As linhas para copiar no `MiSTer.ini` (não é um `MiSTer.ini`) |

O Main oficial (`/media/fat/MiSTer`) não é alterado: os outros cores continuam usando ele.

**Com o script de atualização.** O `Update_Mister_Media_Center.sh` instala tudo em um MiSTer sem MMC, ou troca só os arquivos que mudaram. Rode-o por **Scripts**: ele confere o download (tamanho, sha256 do GitHub, teste do zip), guarda os arquivos substituídos em `/media/fat/linux/mmc_backup`, pede para reiniciar quando o Main ou um core mudou, e nunca mexe no `MiSTer.ini` nem no `mediacenter.ini`. Se algo der errado, ele para antes de mudar qualquer coisa; o log dele é `/tmp/Update_Mister_Media_Center.log`. Para ter o script da primeira vez, copie-o para `/media/fat/Scripts` ou rode por ssh:

```
cd /media/fat/Scripts && curl -sSfL --cacert /etc/ssl/certs/cacert.pem -O https://raw.githubusercontent.com/lucasborin9/MiSTer_MediaCenter/main/Scripts/Update_Mister_Media_Center.sh
```

As versões de desenvolvimento ficam na página [Actions](../../actions): **Build MiSTer MediaCenter** gera `MiSTer_MediaCenter` e `mediacenter_arm`; os cores do menu vêm de **Build MediaCenter menu core** (RGB) e **Menu core, Y/C (S-Video) revision** (Y/C).

### 2. Edite o `/media/fat/MiSTer.ini`

```ini
[MiSTer]
vga_scaler=0          ; a VGA leva o sinal de 15 kHz do core, não o do scaler
forced_scandoubler=0  ; o CRT recebe 15 kHz
composite_sync=1      ; só com cabos SCART
video_mode=0          ; resolução HDMI, por exemplo 0 = 1280x720
; CRT em S-Video ou composto (core Y/C):
;vga_mode=svideo      ; ou cvbs
;ntsc_mode=0          ; 0 NTSC, 1 PAL-60, 2 PAL-M

[menu]
main=MiSTer_MediaCenter
PHYSICAL_DISC_BOOT=1  ; opcional: ao ligar, inicia o disco que já está no leitor

[A0CD-*]
main=MiSTer_Physical-CD
```

> ⚠️ `main=MiSTer_MediaCenter` vai **só** em `[menu]`, nunca em `[MiSTer]`. Cada seção aceita uma única linha `main=`.

> ⚠️ Não coloque `vga_scaler=1`, `video_mode`, `direct_video` ou outras opções do scaler em `[menu]`: elas valeriam justamente onde o MMC roda. **Com `direct_video=1`** (conversores HDMI→VGA, scalers externos como o RetroTINK) o MMC não consegue usar a própria saída CRT: a VGA recebe a imagem do scaler e o Ajuste CRT não tem efeito. Para um CRT de 15 kHz na saída analógica DB-15, deixe `direct_video=0`.

Linhas opcionais em `[menu]`:

| Configuração | Efeito |
| --- | --- |
| `DVD=MEDIACENTER`, `HYBRID` ou `FPGA` | O que abre os DVD-Video (padrão MMC; o core [MiSTer_DVD](https://github.com/owenb321/MiSTer_DVD) se o MMC não estiver instalado) |
| `AUDIOCD=MEDIACENTER`, `PSX`, `A0CD-Saturn`, `A0CD-MegaCD`, `MISTERHIFI`… | O que toca CDs de áudio (padrão MMC). `A0CD-MegaCD` mostra o karaokê CD+G |
| `PHYSICAL_DISC_MGL=0` | Desliga o reconhecimento automático de discos |

Reinicie o MiSTer depois das mudanças.

### 3. Configurações do reprodutor (opcionais)

As configurações mais usadas ficam na página **Configurações** da lista de fontes, que grava sozinha o `/media/fat/linux/mediacenter.ini`: idioma do menu, idioma de áudio e legendas, atraso do áudio, entrelaçado, layout do controle e o atalho para o Ajuste CRT. Você também pode editar o arquivo à mão, uma linha `CHAVE=valor` cada; só as linhas de que precisar.

| Configuração | Efeito |
| --- | --- |
| `MC_LANG=pt` | Idioma do menu. Sem ela: inglês. `it`, `es`, `fr`, `de`, `ja`, `zh`, `pt` |
| `MC_AUDIO_LANG=pt`, `MC_SUB_LANG=pt` | Idioma preferido de áudio e legendas para DVDs e arquivos (`it`, `en`, `fr`, `de`, `es`, `ja`, `pt`; `MC_SUB_LANG=off` desliga as legendas) |
| `MC_PAD_LAYOUT=xbox` | Letras dos botões na tela como em um controle Xbox (A/B e X/Y trocadas); os botões ficam no mesmo lugar e com a mesma função. Sem ela: letras do Switch |
| `MC_AV_OFFSET=0.05` | Atrasa o som (positivo) ou adianta (negativo), em segundos |
| `MC_FIELDS=1` | O vídeo entrelaçado chega ao CRT em campos inteiros, como de um DVD player (o scaler HDMI mistura os campos). **Recomendado com CRT** |
| `MC_CRT_HSIZE`, `_HPOS`, `_VSIZE`, `_VPOS`, `_MODE`, `_FILTER`, `_ASPECT`, `_PANSCAN` | Gravadas pelo [Ajuste CRT](#ajuste-crt) |
| `MC_JELLYFIN=http://192.168.0.10:8096` | Endereço do servidor Jellyfin, se não for encontrado sozinho; `MC_JELLYFIN=0` esconde o Jellyfin |
| `MC_JELLYFIN_USER`, `MC_JELLYFIN_PASS` | Entrar no Jellyfin com usuário e senha em vez do Quick Connect |
| `MC_SPLASH=0` | Sem a imagem do MMC na abertura |
| `MC_MENU_HD=1` | Listas em 1280x720 em vez de desenhadas para o CRT |
| `MC_AUDIO_W=720`, `MC_AUDIO_SIMPLE=1` | Tela de áudio na largura toda, ou a tela simples antiga |
| `MC_NOACC=1`, `MC_NOYUV=1`, `MC_NOZC=1` | Desligam o acelerador H.264, a conversão de cores no FPGA, ou a cópia no FPGA das imagens 1080p |
| `MC_NOBOOTWAIT=1`, `MC_NOPRIO=1`, `MC_NOPAUSE=1` | Logo depois de ligar, começa sem esperar o fim da inicialização do MiSTer; o vídeo não tem prioridade; o MiSTer Remote não pausa durante o vídeo |
| `MC_VCD_OLD=1` | Video CDs com o reprodutor antigo |
| `MC_DIAG=0` | Sem linhas de diagnóstico no log |

## Controles

Use o controle com o mapeamento do menu do MiSTer, que nomeia os botões pela posição como em um controle Switch: A à direita, B embaixo, X em cima, Y à esquerda. Os botões funcionam sempre pela posição: o da direita confirma, o de baixo volta, o de cima sai. **Layout do controle** muda só as letras mostradas na tela: com **Xbox**, o mesmo botão da direita aparece como B, o de baixo como A, o de cima como Y e o da esquerda como X. A tabela usa as letras do Switch. O teclado e o controle remoto da TV (HDMI-CEC) não mudam.

| Botão | Nas listas | Durante a reprodução |
| --- | --- | --- |
| A | Abre | Tocar / pausar |
| Start | | Tocar / pausar |
| B | Voltar | Controles na tela: esconde; senão pergunta se volta para a lista (A confirma) |
| X | Sai do MMC (A confirma) | Volta para a lista (A confirma) |
| Y | | Próxima legenda; em DVDs e Video CDs: menu do disco |
| Select | | Quadro com Formato, Atraso do áudio e Entrelaçado; com música: protetor de tela |
| ◄ ► | Página | Capítulo; sem capítulos pula 60 s; música: faixa |
| ▲ | Sobe | Próxima faixa de áudio (ou estéreo/esquerdo/direito) |
| ▼ | Desce | Próxima legenda (desligada, depois cada uma) |
| L / R | | Retrocesso / avanço rápido |
| L2 / R2 (ZL / ZR) | | Arquivo anterior / seguinte da pasta ou da lista do Jellyfin |

- **Reprodução contínua:** quando um vídeo termina, começa o próximo vídeo da pasta, até o último; pastas de música tocam como álbuns. O Jellyfin faz o mesmo com os episódios de uma lista, exceto em Continuar assistindo.
- **ZL/ZR** são lidos direto do controle (Switch, 8BitDo e PlayStation), porque o mapeamento do menu do MiSTer não tem L2/R2. Os gatilhos analógicos dos controles Xbox não são lidos.
- **Menus de DVD:** o direcional escolhe o botão, A ou Start confirma, Y ou B voltam ao filme. **Menus de Video CD:** ▲▼ escolhem, A inicia, Start abre a entrada padrão; B volta ao primeiro menu.
- **Quadro Formato (Select):** ▲▼ escolhem a linha, ◄► mudam. *Formato*: Auto, 4:3, 16:9, Cinema 1,85:1, Anamórfico 2,35:1, Completo, Pan & scan. *Atraso do áudio*: em passos de 10 ms; o filme pausa enquanto você muda, A aplica e salva. *Entrelaçado*: Sim/Não. As escolhas ficam salvas.
- **Legendas:** as dos DVDs, as faixas de texto em MKV (SRT, ASS, WebVTT) e MP4, e os arquivos `.srt`, `.ass`, `.ssa`, `.vtt` ao lado do vídeo (`filme.srt`, `filme.pt.srt`). Legendas em imagem dentro dos arquivos (PGS, VobSub) não são suportadas.
- **Tela de áudio:** ondas, tempo e equalizador de 6 bandas com volume; Y abre o equalizador (salvo em `/media/fat/linux/mediacenter_eq.cfg`), Select liga o protetor de tela.

## Saída de vídeo e CRT

- **HDMI:** o scaler do FPGA amplia o vídeo para o `video_mode`, com a proporção certa e barras pretas.
- **CRT de 15 kHz (VGA/SCART, ou S-Video/composto com o core Y/C):** o core do menu gera sozinho o sinal do CRT, a 13,5 MHz e 720 pixels por linha como um DVD player. DVDs PAL e vídeos a 25/50 fps saem em 576i, DVDs NTSC e vídeos a 23,976/29,97/59,94 fps em 480i, e as listas em 480i (576i com `menu_pal=1`). A imagem nunca rasga, e filmes 16:9 ganham barras pretas.

### Ajuste CRT

Lista de fontes → **Ajuste CRT (tamanho e posição)** encaixa a imagem no seu CRT sem abrir a TV. Aparece uma imagem de teste com borda vermelha; ajuste até a borda encostar nas laterais da tela. Só afeta a saída de 15 kHz; o sincronismo nunca muda, então o CRT não perde a imagem.

| Item | Valores |
| --- | --- |
| Largura, Pos. horizontal, Altura, Pos. vertical | ◄► um passo, L/R quatro passos |
| Modo 15 kHz | **Auto** (pelo disco ou pela taxa de quadros), ou fixo 576i, 288p, 480i, 240p |
| Filtro de cintilação | **Auto** (ligado nas listas entrelaçadas, desligado no vídeo), Desligado, Ligado |
| Formato | Auto, Completo, 4:3, 16:9, Anamórfico 2,35:1, Cinema 1,85:1 (também no HDMI) |
| Pan & scan | Só CRT: preenche a altura, corta as laterais |

A salva, B sai sem salvar, Y zera. **Medida** mostra o modo que realmente sai do core (também em `/tmp/mediacenter.log`). O Ajuste CRT vem do [MiSTer CRT Adjust](https://github.com/rmonic79/MiSTer-CRT-Adjust) de Umberto Parisi (rmonic79).

## Jellyfin

O MMC se conecta a um servidor [Jellyfin](https://jellyfin.org) oficial na sua rede de casa (por exemplo no Mac ou PC com seus filmes e músicas): lista de fontes → **Jellyfin**.

- **Servidor:** encontrado sozinho na rede, ou defina `MC_JELLYFIN=` no `mediacenter.ini`. Para instalar, veja a [documentação do Jellyfin](https://jellyfin.org/docs/general/installation/).
- **Primeiro acesso:** o MMC mostra um código de 6 dígitos: no Jellyfin abra **Perfil → Quick Connect** e digite o código (o Quick Connect se ativa em **Painel → Geral**). Ou use `MC_JELLYFIN_USER`/`MC_JELLYFIN_PASS`. A chave fica em `/media/fat/linux/mediacenter_jellyfin.cfg`: apague-a para desconectar o MiSTer.
- **O que chega:** o arquivo original quando o MMC consegue tocá-lo (H.264 até 1080p 8 bits, MPEG-2, DivX, VC-1; AC3, DTS, AAC, MP3, FLAC…), com o acelerador do FPGA como nos arquivos locais. HEVC, AV1, VP9, 10 bits, 4K e TrueHD são convertidos pelo servidor para H.264: 1080p a 8 Mbit/s até 25 fps, senão 720p a 6 Mbit/s (no máximo 30 fps). A conversão exige um computador razoavelmente potente.
- **Continuar assistindo:** o MMC e o Jellyfin compartilham o ponto onde você parou.

## Jogos: MiSTer Physical Disc

Os discos de jogos são lidos pelo Main [MiSTer Physical Disc](https://github.com/Anime0t4ku/Main_MiSTer_Physical_Disc) de Anime0t4ku (`MiSTer_Physical-CD`, baixado do projeto de Anime0t4ku para `/media/fat/`). O MMC reconhece o disco no menu e inicia o core certo dos `_Physical Disc Cores`; a linha `[A0CD-*]` do `MiSTer.ini` entrega esse core ao Main Physical Disc (subcanal Q, LibCrypt do PSX, CD+G do Mega CD, imagens CHD). O MiSTer alterna entre os dois Mains sozinho.

- Sem a seção `[A0CD-*]` os jogos iniciam mas o disco não é lido. Se o Main Physical Disc tiver outro nome de arquivo, use esse nome. As opções desse Main (como `MEGACD_SUBCODE_LOG`) vão em `[A0CD-*]`.
- Se você inserir um DVD durante um jogo, volte ao menu: o MMC reconhece o disco lá.
- **Se depois de um jogo o CRT mostrar "If you see this, then you need to modify MiSTer.ini",** o menu ainda está com o Main Physical Disc e o core de menu padrão. Rode **Mister_Media_Center** por Scripts: ele reinicia o Main do MMC ("Reiniciando o Main do MiSTer MediaCenter"). Depois rode mais uma vez e o reprodutor abre normalmente.
- Copiar jogos para CHD e gravar de volta em CD-R é feito pelo programa separado [MiSTer-Disc-Tools](https://github.com/bonna79/MiSTer-Disc-Tools).

## Como funciona

O ARM (Cortex-A9 duplo, Linux) lê e decodifica; o FPGA mostra.

- **O Main** é o Main oficial do MiSTer mais o reconhecimento de discos, os comandos `fb_cmd3` que o reprodutor usa para o seu frame buffer e o CRT, a medição da saída de 15 kHz, e a escolha do core do menu do MMC (RGB ou Y/C) toda vez que o menu é carregado.
- **O reprodutor** lê DVDs (libdvdnav, libdvdcss), Video CDs e arquivos, decodifica com FFmpeg nos dois núcleos do ARM, segue o relógio do áudio, desenha legendas e controles, e grava cada imagem em YUV em um frame buffer compartilhado com o FPGA.
- **O core do menu** é o core do menu do MiSTer mais a conversão YUV→RGB, a saída de 15 kHz `mc_out` com o Ajuste CRT, e o acelerador H.264: para H.264 progressivo de 8 bits de 1024x400 a 2048x1088 o FPGA lê o CABAC e reconstrói as imagens, então o ARM só envia dados comprimidos. O FPGA está 94% cheio. Detalhes: [ficha técnica do acelerador](docs/TECHNICAL_SHEET_ACCELERATOR_EN.md) (em inglês; [italiano](docs/SCHEDA_TECNICA_ACCELERATORE_IT.md)).

## Relatar um problema

Abra uma [Issue](../../issues) com: o que você fez (disco ou arquivo, título, PAL/NTSC); fotos ou um vídeo da tela; os arquivos `/tmp/mediacenter.log`, `/tmp/mediacenter_main.log` e `/tmp/mediacenter_crt`, copiados antes de desligar (`/tmp` é apagado a cada reinício); a saída de vídeo usada e as linhas do `MiSTer.ini` que você mudou.

## Para desenvolvedores

**Compilação.** O `.github/workflows/build.yml` compila o Main e o reprodutor a cada push (ARM GCC 10.2); um commit com `[release]` ou uma tag `v*` publica o zip, com a versão tirada de `VERSION`. O `fpga.yml` compila o core do menu RGB (`fpga/menu`, Quartus 17.0.2); o core Y/C é a revisão `menu_yc` (`quartus_sh --flow compile menu -c menu_yc`), e o `fpga_yc.yml` a compila com 16 seeds do fitter para achar uma que cumpra o timing. Localmente, `make` compila o Main; o reprodutor precisa de FFmpeg 6.1.2, libdvdread 6.1.3, libdvdnav 6.1.1 e libxmp 4.6.3 compilados estáticos para ARM:

```sh
git clone --depth 1 -b n6.1.2 https://github.com/FFmpeg/FFmpeg.git ffmpeg-src
tools/mediacenter/build_ffmpeg.sh ffmpeg-src ffmpeg-arm
curl -fsSL https://download.videolan.org/pub/videolan/libdvdread/6.1.3/libdvdread-6.1.3.tar.bz2 | tar -xj
curl -fsSL https://download.videolan.org/pub/videolan/libdvdnav/6.1.1/libdvdnav-6.1.1.tar.bz2 | tar -xj
tools/mediacenter/build_dvdnav.sh libdvdread-6.1.3 libdvdnav-6.1.1 dvdnav-arm
curl -fsSLO http://archive.ubuntu.com/ubuntu/pool/universe/libx/libxmp/libxmp_4.6.3.orig.tar.gz && tar -xzf libxmp_4.6.3.orig.tar.gz
tools/mediacenter/build_libxmp.sh libxmp-4.6.3 xmp-arm
make mediacenter FFMPEG=$PWD/ffmpeg-arm DVDNAV=$PWD/dvdnav-arm XMP=$PWD/xmp-arm
```

**Manter o Main atualizado.** O repositório compartilha o histórico com o [Main_MiSTer](https://github.com/MiSTer-devel/Main_MiSTer): adicione-o como remote, faça `git fetch` e faça merge do `master` dele. As mudanças próprias do MMC estão principalmente em `user_io.cpp` (escolha do core do menu), `fpga_io.cpp` (desvio para o core do menu), `input.cpp`, `video.cpp` e `support/physical_disc/`.

**Testes.** `mediacenter --bench <arquivo>` (ou `/dev/sr0`) mede a velocidade de decodificação no primeiro minuto: acima de 100% do tempo real toca fluido. `MC_TEST=...` roda sem tela nem controle (teclas simuladas, imagens salvas em `/tmp/mc_<segundos>.ppm`). Outras chaves de teste: `MC_ARMSCALE`, `MC_NOVSYNC`, `MC_SLOWDRAW`, `MC_DEBUG` (log da navegação de DVD), `MC_FULLQUALITY`, e para o acelerador `MC_ACC_RING=so`, `MC_NODEBLOCK`, `MC_NOCABAC`, `MC_NOCOREOSD`, `MC_ACC_COPY`.

## Agradecimentos

- **bonna79**, que criou o [MiSTer MediaCenter](https://github.com/bonna79/MiSTer_MediaCenter). O reprodutor, as mudanças no Main, a saída de 15 kHz e o acelerador H.264 são obra de bonna79; este fork só constrói em cima disso. Obrigado!
- **rgm**, que testou o projeto original em hardware real.
- **Umberto Parisi** (rmonic79) do [I Beceri Videoludici](https://youtube.com/@rmonic79_ibecerivideoludici), cujo [MiSTer CRT Adjust](https://github.com/rmonic79/MiSTer-CRT-Adjust) tornou possível o Ajuste CRT.
- **Max Riptide** pelos testes e sugestões, **mad4gith** pelas ideias, **FDA** pelo suporte técnico com o timing do core FPGA.

## Origem e licença

O MiSTer MediaCenter deriva do [Main_MiSTer](https://github.com/MiSTer-devel/Main_MiSTer), do core do menu do MiSTer e do suporte Physical Disc de Anime0t4ku. Usa FFmpeg, libdvdread, libdvdnav e libxmp; os caracteres japoneses e chineses vêm do Noto Sans CJK (SIL Open Font License 1.1). Licença: GPL-3.0, como os projetos de que deriva: veja [LICENSE](LICENSE) e [NOTICE](NOTICE).
