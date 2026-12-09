# MiSTer MediaCenter (MMC)

[English](README.md) · [Italiano](README_IT.md) · **Português (Brasil)**

<p align="center"><img src="docs/mmc.png" alt="MiSTer Media Center Ver. 4.6.3 H264 Jellyfin Client 1080p: DVD, MP3, DivX, Video CD, Super Video CD, CD Audio" width="720"></p>

> Este projeto foi desenvolvido com a ajuda de inteligência artificial: o código e a documentação foram escritos com o Claude, a IA da Anthropic, e testados por rgm em um MiSTer de verdade.

## O que é

O MiSTer MediaCenter (MMC) transforma o MiSTer FPGA (DE10-Nano) em um reprodutor de mídia para discos e arquivos de vídeo e de áudio. Um único programa, com os mesmos comandos, reproduz DVD-Video, Video CD, Super Video CD, vídeos DivX/Xvid/MP4 e música.

Ele foi feito para formatos em **definição padrão**, na resolução de um DVD ou menor, e para dois tipos de tela:

- **TVs LCD**, pela conexão HDMI, na resolução da TV;
- **sobretudo TVs de tubo (CRT)**, pela saída analógica VGA a **15 kHz**: o vídeo chega ao CRT como o seu sinal original, 576i para DVDs PAL e 480i para os NTSC, sem conversão, e a imagem é ajustada à TV com o Ajuste CRT.

As duas saídas funcionam ao mesmo tempo: o mesmo vídeo vai para a TV LCD pelo HDMI e para o CRT pela VGA.

O processador ARM do MiSTer lê e decodifica os discos e os arquivos. O FPGA cuida da saída de vídeo: redimensiona a imagem para o HDMI e gera o sinal de 15 kHz para o CRT.

Ele lê do drive óptico USB, do cartão SD, de pendrives USB e de pastas compartilhadas na rede.

O pacote é formado por estas partes:

| Arquivo | Onde fica no cartão SD | O que faz |
| --- | --- | --- |
| `MiSTer_MediaCenter` | `/media/fat/` | O Main, o programa principal do MiSTer, usado no menu. Quando você insere um disco ele o reconhece: discos de vídeo e DVDs de dados abrem com o reprodutor, jogos iniciam com o core certo |
| `mediacenter` | `/media/fat/linux/` | O reprodutor propriamente dito, que roda no ARM |
| `Mister_Media_Center.sh` | `/media/fat/Scripts/` | O script que aparece em **Scripts**: abre o reprodutor para escolher arquivos do SD, USB, rede ou Jellyfin (até a 4.0 se chamava `mediacenter.sh`) |
| `Update_Mister_Media_Center.sh` | `/media/fat/Scripts/` | O script que instala ou atualiza o MMC baixando a versão mais recente do GitHub (no zip a partir da 4.6.1) |
| `menu_mediacenter.rbf` | `/media/fat/linux/` | O core do menu do MMC: o menu normal do MiSTer mais a conversão de cores, a saída de 15 kHz para o CRT e, a partir da 3.0, o acelerador H.264 para 1080p |
| `libdvdcss.so.2` | `/media/fat/dvdcss/` | A biblioteca para ler DVDs protegidos |
| `Mister_Media_Center.mgl` | `/media/fat/_Utility/` | A entrada **Mister_Media_Center** na pasta Utility da lista de cores: abre o MMC pelo menu do MiSTer (a partir da 4.6.3) |
| `MMC_MiSTer_ini.txt` | `/media/fat/` | As linhas para copiar no `MiSTer.ini` (não é um `MiSTer.ini`: copie só as linhas) |

O antigo `vcd_player` das primeiras versões não é mais necessário: o reprodutor de Video CD está dentro do `mediacenter`.

Os textos do reprodutor na tela ficam em inglês, a menos que você escolha outro idioma do menu: italiano, espanhol, francês, alemão, japonês, chinês simplificado ou português do Brasil.

## Sobre este fork

Este é um fork de [bonna79/MiSTer_MediaCenter](https://github.com/bonna79/MiSTer_MediaCenter), baseado na versão 4.6.3. Ele muda:

- **O inglês é o idioma principal.** Sem uma linha `MC_LANG` no `mediacenter.ini` os menus ficam em inglês, e os DVDs começam com áudio, menus e legendas em inglês quando o disco os tem. Antes, o padrão era o italiano.
  - **Para o menu em português:** escolha **Português** na página **Settings** (Configurações), linha **Menu language** (Idioma do menu), ou escreva `MC_LANG=pt` no `mediacenter.ini`. A bandeira do Brasil aparece ao lado do nome.
  - O português também está entre os idiomas de áudio e de legendas (`MC_AUDIO_LANG=pt`, `MC_SUB_LANG=pt`).
  - Os scripts (`Mister_Media_Center.sh`, `Update_Mister_Media_Center.sh`) seguem a mesma escolha: inglês, italiano com `MC_LANG=it`, português com `MC_LANG=pt`. As mensagens dos scripts não usam acentos, como as em italiano, por causa do console do menu Scripts.
  - O italiano continua totalmente suportado (`MC_LANG=it`).
- **Variante Y/C (S-Video / composto) do core do menu** (testada em um CRT): um segundo core do menu, `menu_mediacenter_yc.rbf`, para CRTs ligados por S-Video ou vídeo composto em vez de SCART RGB. O FPGA não tem espaço para o acelerador H.264 e o codificador Y/C junto com a saída VGA do scaler, então este core tira a imagem do scaler dos pinos analógicos (que o MMC não usa com `vga_scaler=0`). Com `vga_mode=svideo` ou `vga_mode=cvbs` no `MiSTer.ini` o Main o carrega sozinho, se ele estiver em `/media/fat/linux/`; senão, carrega o core RGB.
- **Novos controles** (veja [Controles](#controles)): layout Xbox ou Switch nas Configurações (A/B e X/Y trocam de lugar); A e Start reproduzem e pausam; B primeiro esconde os controles, depois pergunta antes de voltar para a lista; Y ou ▼ trocam as legendas, Select abre a caixa Formato; L2/R2 (ZL/ZR) vão para o arquivo anterior ou seguinte; o vídeo seguinte da pasta começa sozinho; sair do MMC pede confirmação.
- **Script de atualização:** o `Update_Mister_Media_Center.sh` baixa as versões deste fork, não as do projeto original. Até este fork publicar a primeira versão, o script para com "O GitHub nao responde" e não muda nada.

## Novidades da versão 4.6.3

A versão 4.6.3 adiciona o **menu em japonês e chinês simplificado**, a **bandeira do idioma** na página Configurações, uma entrada para **abrir o MMC pela lista de cores do MiSTer** e uma **nova imagem**. Mudam o Main `MiSTer_MediaCenter` e o reprodutor `mediacenter`; o core do menu `menu_mediacenter.rbf` é o mesmo da 4.6.2.

- **Menu em japonês e chinês simplificado:** além de italiano, inglês, espanhol, francês e alemão. Escolha na página **Configurações**, linha **Idioma do menu** (日本語, 简体中文), ou com uma linha no `mediacenter.ini`: `MC_LANG=ja` ou `MC_LANG=zh`. Vale para as listas, os comandos durante o vídeo de DVD, Video CD, Super Video CD, DivX/Xvid, MKV e MP4, o Jellyfin, o Ajuste CRT e as Configurações.
  - Os caracteres vêm da fonte livre Noto Sans CJK, desenhados antecipadamente para cada tamanho usado pelos menus, para que fiquem legíveis tanto no CRT de 15 kHz quanto na TV LCD pelo HDMI.
  - Nos menus em japonês e chinês as linhas são um pouco mais altas, para caber os caracteres.
  - A tela de áudio continua em inglês, e os nomes dos arquivos ficam como estão escritos no disco.
- **Bandeira do idioma:** na página Configurações, a bandeira do idioma do menu fica ao lado do nome (Itália, Reino Unido, Espanha, França, Alemanha, Japão, China), desenhada em pixel art com cores sólidas e uma moldura clara, fácil de ver também no CRT.
- **MMC pela lista de cores:** o arquivo `Mister_Media_Center.mgl` vai em `/media/fat/_Utility`. No menu do MiSTer ele aparece na pasta **Utility** da lista de cores: escolhê-lo abre o MMC como o script em Scripts, com a sua imagem e a lista de arquivos.
  - É o Main do MMC que o abre, então funciona a partir do menu do MiSTer (com `main=MiSTer_MediaCenter` na seção `[menu]`).
  - Se você o escolher enquanto um core roda com outro Main (o oficial ou o do Physical Disc), o MiSTer mostra "No rbf found!": volte antes ao menu.
  - Se um disco ou o próprio MMC já estiver rodando, ele não abre um segundo.
- **Nova imagem** com os dizeres Ver. 4.6.3 H264 Jellyfin Client 1080 P. Ela aparece só quando você abre o MMC pelo script ou pelo arquivo MGL. Quando o MMC inicia sozinho por um DVD, um Video CD, um CD ou DVD de dados ou outro disco, a imagem não aparece: o vídeo ou a lista de arquivos abre na hora.

**Atualizando a partir da 4.6.2:** inicie **Update_Mister_Media_Center** pelo menu Scripts, ou extraia o zip da 4.6.3 por cima dos arquivos antigos. O Main muda, então em seguida **reinicie o MiSTer**. O `MiSTer.ini` e o `mediacenter.ini` ficam como estão.

Testado em um MiSTer de verdade de 23 a 24 de novembro de 2026, em um CRT Sony Trinitron (SCART RGB) e HDMI juntos:

| Teste | Resultado |
| --- | --- |
| Menus em japonês e chinês, também pela página Configurações | Ótima leitura no CRT e na TV LCD |
| Bandeira ao lado de Idioma do menu | Funciona |
| MMC pelo arquivo MGL no menu do MiSTer | Abre como pelo script |
| MGL escolhido dentro de um core normal e de um core A0CD (outro Main) | "No rbf found!", como esperado |
| Disco ao ligar: DVD de vídeo, DVD de dados com DivX, XviD e MKV | Iniciam sozinhos como antes |
| One Piece 1080p com saltos | Acelerador sempre ligado, 0 quadros perdidos pelo FPGA |

## Novidades da versão 4.6.2

A versão 4.6.2 corrige dois problemas: **o acelerador de 1080p desligava depois de alguns saltos** no vídeo e **arquivos maiores que 2 GB não apareciam nas listas**. Mudam o core do menu `menu_mediacenter.rbf` e o reprodutor `mediacenter`. O Main é compilado a partir das mesmas fontes da 4.6.1.

- **O acelerador continua ligado depois dos saltos:** com PgDn/PgUp (avançar e voltar rápido) e com esquerda/direita, depois de alguns saltos o FPGA ainda podia receber comandos da posição anterior. Ele respondia "comando inesperado" e o reprodutor desligava o acelerador até o fim do arquivo, e o 1080p ficava travando. O problema também existia na 4.6.1.
  - Agora, depois de cada salto, o core esvazia toda a fila de comandos antigos antes de recomeçar (o mc_acc segura o motor por 1024 ciclos em vez de 32).
  - O novo core usa a **seed 16** do fitter, a única que cumpre todos os tempos a 100 °C e -40 °C, nos modelos lento e rápido do chip, tanto para setup quanto para hold (menor margem +0,094 ns). A verificação das seeds agora olha todos esses casos, não só um.
- **Arquivos de mais de 2 GB nas listas:** filmes MKV ou MP4 maiores que 2 GB não apareciam, nem mesmo em uma pasta comum. Agora aparecem na lista e abrem como os outros, também acima de 4 GB. A mesma correção vale para imagens `.iso` de DVD.
- **Nova imagem** com os dizeres Ver. 4.6.2 H264 Jellyfin Client 1080 P, mostrada só quando o script é aberto pelo menu Scripts.

**Atualizando a partir da 4.6.1:** inicie **Update_Mister_Media_Center** pelo menu Scripts, ou extraia o zip da 4.6.2 por cima dos arquivos antigos. O core do menu muda, então em seguida **reinicie o MiSTer**. O `MiSTer.ini` e o `mediacenter.ini` ficam como estão.

Testado em um MiSTer de verdade em 21 e 22 de novembro de 2026, em duas rodadas (a segunda depois de desligar o MiSTer completamente), em um CRT Sony Trinitron (SCART RGB) e HDMI ao mesmo tempo:

| Teste | Resultado |
| --- | --- |
| One Piece 1080p, 567 s com cerca de 38 saltos | Acelerador sempre ligado, 0 quadros perdidos pelo FPGA, 1,8% não exibidos (todos perto dos saltos) |
| One Piece 720p depois de desligar, cerca de 24 saltos | Acelerador sempre ligado, 0 perdidos, 2,7% não exibidos (perto dos saltos) |
| HTC (cenas pesadas) sem saltos | 0% não exibidos, 300 de 300 quadros a cada 10 segundos |
| Arquivo único de mais de 4 GB (5 h 34 min), mais de uma hora com saltos até 5 h 23 min | Na lista; acelerador sempre ligado, 116.241 quadros, 0 perdidos, 0,4% não exibidos |
| DVD original (menus, capítulos, saltos, troca de áudio) | Funciona como antes |

## Novidades da versão 4.6.1

A versão 4.6.1 adiciona **menus em espanhol, francês e alemão**, deixa os textos da **tela de áudio** mais fáceis de ler em um CRT e coloca no zip o **script que instala ou atualiza o MMC**. Só mudam o reprodutor `mediacenter` e os scripts: o Main e o core do menu são compilados a partir das mesmas fontes da 4.6.

- **Menus em espanhol, francês e alemão:** além de italiano e inglês. Escolha na página **Configurações**, linha **Idioma do menu** (Italiano, English, Español, Français, Deutsch), ou com uma linha no `mediacenter.ini`: `MC_LANG=es`, `MC_LANG=fr` ou `MC_LANG=de`. Cobrem tudo o que o inglês cobre: listas, comandos durante a reprodução de DVD, Video CD, Super Video CD, DivX/Xvid, MKV e MP4, tela de áudio, Jellyfin, Ajuste CRT e Configurações.
  - A fonte pequena do menu agora tem **letras acentuadas** (à, é, ñ, ç, ü, ß…), então as palavras aparecem completas também em um CRT.
  - Os nomes dos arquivos ficam como estão escritos no disco.
  - Chinês e japonês viriam depois: precisam de milhares de caracteres e de uma fonte maior.
- **Tela de áudio mais fácil de ler em um CRT:** a linha de teclas embaixo (Start Play, Select Pause, B Stop…) e as legendas sob os botões (◄ L Select B R ►) agora são **amarelas** (FFFF00) em vez de cinza escuro. Os rótulos do equalizador continuam como antes.
- **Script de instalação ou atualização no zip:** o `Update_Mister_Media_Center.sh` vai em `/media/fat/Scripts` ao lado do `Mister_Media_Center.sh`. Pelo menu **Scripts** ele baixa a versão mais recente do GitHub: em um MiSTer sem MMC instala tudo; se o MMC já estiver lá, troca só os arquivos que mudaram. Como usá-lo está explicado em [Instalar ou atualizar com o script](#instalar-ou-atualizar-com-o-script).

**Atualizando a partir da 4.6:** inicie **Update_Mister_Media_Center** pelo menu Scripts (se ainda não o tiver, veja [Instalar ou atualizar com o script](#instalar-ou-atualizar-com-o-script)), ou extraia o zip da 4.6.1 por cima dos arquivos antigos. Depois reinicie o MiSTer. O `MiSTer.ini` e o `mediacenter.ini` ficam como estão.

Testado em um MiSTer de verdade em 14 e 15 de novembro de 2026, em um CRT Sony Trinitron (SCART RGB) e HDMI ao mesmo tempo:

| Teste | Resultado |
| --- | --- |
| Menus em espanhol, francês e alemão, também pela página Configurações | Funciona |
| Letras acentuadas nos menus | Funciona |
| Tela de áudio com a linha de teclas e as legendas dos botões em amarelo | Funciona |
| Atualização com o script: Main em uso e reprodutor substituídos, segunda execução "You already have version v4.6" | Funciona |
| Lembrete do script quando o `MiSTer.ini` ainda não inicia o Main do MMC | Funciona |

## Novidades da versão 4.6

A versão 4.6 adiciona um **menu em inglês**, a página **Configurações**, um **atraso de áudio ajustável durante o filme** e **legendas de texto** para arquivos. Só muda o reprodutor `mediacenter`: o Main e o core do menu são os mesmos da 4.5.

- **Menu em inglês:** com `MC_LANG=en` no `mediacenter.ini`, ou pela página Configurações, os textos do MMC ficam em inglês: listas, comandos durante o vídeo, tela de áudio, Jellyfin e Ajuste CRT. Sem essa linha tudo continuava em italiano, como antes (neste fork o padrão é o inglês: veja [Sobre este fork](#sobre-este-fork)).
- **Página Configurações:** a entrada **Configurações** na lista de origens, antes do Ajuste CRT, permite escolher sem editar o arquivo à mão:
  - **Idioma do menu:** italiano ou inglês (a partir da 4.6.1 também espanhol, francês e alemão). Vale assim que você salva.
  - **Idioma do áudio** e **Legendas:** o idioma preferido para DVDs e arquivos (italiano, inglês, francês, alemão, espanhol, japonês). As legendas também podem ser desligadas.
  - **Atraso do áudio:** de -1000 a +1000 ms, em passos de 10 ms. Um valor positivo atrasa o som.
  - **Entrelaçado:** Sim (ideal para CRT) ou Não. É a configuração `MC_FIELDS`.
  - Um atalho para o **Ajuste CRT**, para tamanho e posição.
  - **A** salva, **B** cancela. Só as linhas alteradas são escritas no `mediacenter.ini`; as outras ficam como estão. Idioma do áudio, legendas, atraso e entrelaçado valem a partir do próximo vídeo.
- **Caixa do Start durante o filme:** **Start** abre uma caixa com três linhas. **▲▼** escolhem a linha e **◄►** mudam o valor.
  - **Formato:** como antes (Auto, 4:3, 16:9, Cinema 1,85:1, Anamórfico 2,35:1, Completo, Pan & scan).
  - **Atraso do áudio:** em passos de 10 ms. Enquanto você o altera o filme pausa, para o som não pular. **A** (Aplicar) confirma, realinha o som e salva no `mediacenter.ini`. Se você fechar sem A, o atraso fica como estava.
  - **Entrelaçado:** Sim ou Não, na hora. Isto também é salvo.
- **Legendas de texto para arquivos:**
  - **Arquivos externos** `.srt`, `.ass`, `.ssa` e `.vtt` ao lado do vídeo, com o mesmo nome: `filme.srt`, ou com o idioma no nome, como `filme.por.srt` ou `filme.en.srt`. Arquivos `.srt` salvos no Windows com letras acentuadas são lidos corretamente.
  - **Faixas dentro dos arquivos:** SRT, ASS/SSA e WebVTT em **MKV**, legendas de texto (mov_text) em **MP4**.
  - O botão **A** passa de desligado para a faixa 1, a faixa 2 e assim por diante. A barra de comandos mostra a faixa, por exemplo "Leg. 1/2 por" (com o menu em inglês: "Subs 1/2 por").
  - Se você não escolheu um idioma nas Configurações, um arquivo externo liga sozinho. Com um idioma escolhido, começa a faixa nesse idioma.
  - As legendas são desenhadas sobre o vídeo, então funcionam também com o acelerador de 1080p e no CRT. Elas se escondem enquanto os comandos estão na tela.
  - Legendas em imagem (Blu-ray PGS, VobSub, DVB) nos arquivos ainda não são suportadas. As legendas de DVD funcionam como antes.
- **Nova imagem** com os dizeres Ver. 4.6 H264 Jellyfin Client 1080 P, mostrada só quando o script é aberto pelo menu Scripts.

**Atualizando a partir da 4.5:** extraia o zip da 4.6 por cima dos arquivos antigos. Bastaria trocar o `/media/fat/linux/mediacenter`, porque o Main e o core são os mesmos da 4.5. O `MiSTer.ini` e o `mediacenter.ini` ficam como estão.

Testado em um MiSTer de verdade em 14 de novembro de 2026, em um CRT Sony Trinitron (SCART RGB) e HDMI juntos:

| Teste | Resultado |
| --- | --- |
| Menu em inglês com `MC_LANG=en` | Funciona |
| Página Configurações | Funciona |
| Caixa do Start com formato, atraso do áudio e entrelaçado | Funciona |
| Legendas externas `.srt` | Funciona |
| Legendas dentro de MKV (SRT, ASS) e MP4 | Funciona |
| Atraso do áudio pela caixa do Start durante um DVD | Funciona |
| Imagem da 4.6 ao abrir o script, Build 225 | Funciona |

## Novidades da versão 4.5

A versão 4.5 adiciona a conexão com o **Jellyfin**, uma nova tela de áudio, CDs de áudio dentro do MMC e mais formatos de áudio, e atualiza o Main com o Main oficial do MiSTer. O core do menu é o mesmo da 4.0.

- **Cliente Jellyfin:** o MMC se conecta a um servidor [Jellyfin](https://jellyfin.org) na sua rede de casa, por exemplo em um Mac ou PC, e mostra filmes, séries e música, com **Continuar assistindo**. O código foi escrito para o MMC a partir da API pública do Jellyfin.
  - O MMC encontra o servidor na rede sozinho, ou você escreve o endereço dele no `mediacenter.ini` (`MC_JELLYFIN=`). O primeiro acesso usa um código **Quick Connect** ou usuário e senha.
  - Os arquivos que o MMC sabe ler chegam como estão: um arquivo H.264 1080p usa o acelerador do FPGA exatamente como um arquivo no cartão SD.
  - Os outros (HEVC, AV1, VP9, 10 bits, 4K…) são convertidos para H.264 pelo servidor. Para vídeos a 24/25 quadros por segundo o MMC pede **1080p a 8 Mbit/s**, para vídeos mais rápidos **720p a 6 Mbit/s**, e vídeos acima de 30 fps são reduzidos a 30 pelo servidor. São valores que o acelerador aguenta com folga.
  - O MMC retoma de onde você parou, mesmo que você tenha parado no Jellyfin do computador. A retomada começa do quadro-chave anterior, sem travadas.
  - A música toca na tela de áudio, com os nomes do álbum e das faixas.
  - Para instalar e configurar o servidor, siga a [documentação oficial do Jellyfin](https://jellyfin.org/docs/general/installation/) e a página do [Quick Connect](https://jellyfin.org/docs/general/server/quick-connect/). Os detalhes do MMC estão na seção [Jellyfin](#jellyfin).
- **Nova tela de áudio:** ondas estéreo (azul o canal esquerdo, vermelho o direito), o tempo, os comandos e um **equalizador de 6 bandas** (60, 170, 470, 1,3k, 3,6k e 10k Hz) com **volume** de 0 a -5 dB.
  - **Y** abre o equalizador, e as configurações são salvas em `/media/fat/linux/mediacenter_eq.cfg`.
  - **A** liga o protetor de tela e **B** para o som na hora.
  - A tela tem 640 pontos de largura para caber dentro do CRT. `MC_AUDIO_W=720` no `mediacenter.ini` volta para a largura total, `MC_AUDIO_SIMPLE=1` para a tela antiga.
- **CDs de áudio dentro do MMC:** o CD no drive e imagens de áudio `.bin`/`.cue` tocam na tela de áudio, com nomes do **CD-Text** e faixas uma depois da outra sem intervalos. Quando não há `AUDIOCD=` no `MiSTer.ini`, o Main abre os CDs de áudio com o MMC.
- **Mais formatos de áudio:** arquivos **Opus** e módulos tracker (**MOD, XM, S3M, IT**, MED, MTM, 669, OKT, STM…) pela [libxmp](https://github.com/libxmp/libxmp) 4.6.3 (licença MIT).
- **Main atualizado com o Main oficial de 11 de novembro de 2026** ([Main_MiSTer](https://github.com/MiSTer-devel/Main_MiSTer)): traz o novo mapeamento de controles (**joymap v4**), o force feedback pedido pelos cores e as atualizações de Minimig/CD32, Atari ST, Apple IIgs e outros cores lançadas depois de 16 de outubro. As partes do MMC (detecção de discos, conversão de cores, CRT) continuam como antes.
- **O script agora se chama `Mister_Media_Center.sh`** (antes: `mediacenter.sh`): faz as mesmas coisas, só muda o nome. O nome não tem espaços porque o Main do MiSTer não inicia scripts com espaços no nome.
- **Nova imagem** com os dizeres Ver. 4.5 H264 Jellyfin Client 1080 P, mostrada por 3 segundos só quando o script é aberto pelo menu Scripts. Quando um DVD, um Video CD ou um CD de áudio começa, vai direto para o disco, como nas versões anteriores.

**Atualizando a partir da 4.0:** extraia o zip da 4.5 por cima dos arquivos antigos e apague o script antigo `/media/fat/Scripts/mediacenter.sh`, senão o menu Scripts mostra duas entradas. Depois reinicie o MiSTer. O `MiSTer.ini` e o `mediacenter.ini` ficam como estão.

Testado em um MiSTer de verdade em 11 e 12 de novembro de 2026, em um CRT Sony Trinitron (SCART RGB) e HDMI juntos, com o servidor oficial do Jellyfin em um Mac mini M2 Pro:

| Teste | Resultado |
| --- | --- |
| Controles com o novo mapeamento (joymap v4), no menu e no MMC | Funciona |
| DVD original, CD de áudio, DVD de dados, CRT de 15 kHz | Funciona como na 4.0 |
| CD de áudio, arquivos Opus, módulos tracker, tela de áudio com equalizador e volume | Funciona |
| Jellyfin: Inuyasha H.264 1440x810 MKV, arquivo original com o acelerador | 1410 s, 0,0% de quadros não exibidos, nenhum perdido pelo FPGA |
| Jellyfin: Tears of Steel H.264 1728x720, arquivo original | 734 s com 0,0% de quadros não exibidos |
| Jellyfin: vídeo HEVC a 30 fps convertido pelo servidor para 720p | 0,8% de quadros não exibidos |
| Jellyfin: vídeo HEVC a 59,94 fps convertido para 720p a 30 fps | 0,3% de quadros não exibidos |
| Jellyfin: retomar de onde parou | 48 quadros prontos em 0,24 s, nenhum pulado, som limpo |
| Jellyfin: música FLAC e MP3 | Arquivos originais na tela de áudio, sem problemas |

## Novidades da versão 4.0

A 4.0 leva também a leitura do **CABAC**, a parte mais pesada da decodificação H.264, para o FPGA: até a 3.6 o ARM fazia isso e depois mandava ao core cerca de 1 MB de comandos para cada quadro. Agora o ARM manda ao core só os bytes comprimidos do vídeo e quase não tem mais nada a fazer.

- **O leitor de CABAC no FPGA:** um novo bloco do core (`acc_parse`, com o decodificador aritmético `cab_dec`) lê as fatias CABAC bit a bit, calcula os tipos de macrobloco, os vetores de movimento, as predições intra e os coeficientes, e entrega ao motor os mesmos comandos que o ARM escrevia. O ARM gasta 0,3-0,4 ms por quadro em vez de 1,7-26,7 ms, e escreve na memória 10-20 KB por quadro em vez de 0,5-1,3 MB.
- **Três relógios separados:** o motor roda a 100 MHz, o leitor de CABAC a 85,7 MHz e o resto do core a 108 MHz, com filas entre as zonas. Assim cada parte cumpre os tempos mesmo com o chip 94% ocupado.
- **Mais folga nas cenas pesadas:** HTC.mp4 (1080p a 30 fps), o arquivo mais perto do limite com a 3.6, passa de 6 quadros atrasados para 1 e o ARM de 26,7 para 0,4 ms por quadro. A espera de memória do FPGA cai em todos os arquivos testados.
- **Os mesmos quadros da 3.6:** os quadros feitos com o CABAC no FPGA foram comparados em simulação com os da 3.6 em 11 vídeos de teste: idênticos byte a byte.
- **Sempre há um caminho de volta:** vídeos H.264 CAVLC usam o acelerador como na 3.6. Se o leitor de CABAC encontra uma fatia danificada, o CABAC volta para o ARM até o próximo quadro IDR. `MC_NOCABAC=1` no `mediacenter.ini` faz o ARM ler o CABAC como na 3.6 (só para comparações).
- **Nova imagem** com Ver. 4.0 H264 1080P e o número do build, mostrada por 3 segundos quando o script mediacenter é iniciado pelo menu Scripts.

O core do menu da 4.0 usa 94% da lógica do FPGA (39.305 ALMs), 43% dos blocos de memória interna e 74% dos multiplicadores. Ele cumpre todos os tempos a 100 °C e -40 °C, nos modelos lento e rápido do chip (seed 12 do fitter, menor margem +0,014 ns na saída HDMI). O reprodutor e o core precisam ser atualizados juntos: com um core mais antigo o reprodutor deixa o CABAC para o ARM.

Testado em um MiSTer de verdade em 9 de novembro de 2026, em um CRT Sony Trinitron (SCART RGB, 480i) e HDMI juntos. Todos os testes pelo menu, com o som sempre limpo e nenhum quadro perdido pelo FPGA:

| Teste | 3.6 | 4.0 |
| --- | --- | --- |
| One Piece Episódio 940, H.264 1920x1080 | 0,0%, ARM 12,3 ms por quadro | **0,1%**, nenhum atrasado, ARM **0,3 ms** |
| HTC.mp4, H.264 1920x1080 a 29,97 fps, arquivo inteiro | 0,2%, 6 atrasados, ARM 26,7 ms (no limite) | **0,1%**, 1 atrasado, ARM **0,4 ms** |
| Tears of Steel, H.264 1728x720 2,40:1 | 0,0%, ARM 3,8 ms | **0,1%**, 3 atrasados nos primeiros segundos, ARM **0,3 ms** |
| One Piece Episódio 938, H.264 1280x720 | 0,1%, ARM 1,7 ms | **0,1%**, nenhum atrasado, ARM **0,3 ms** |
| Inuyasha, H.264 1440x810, MKV de DVD-R | 0,0%, ARM 5,6 ms | **0,0%**, nenhum atrasado, ARM **0,4 ms** |
| Introdução da Sega, H.264 sem perdas (feito pelo ARM) | logo visível | logo visível, nenhum atrasado |
| DivX 576x432, DVD original com menus, faixas de áudio e legendas, Video CD | funcionam | funcionam como antes |

## Novidades da versão 3.6

A 3.6 leva o acelerador H.264 do FPGA para vídeos **720p** e **810p** e para filmes em formato de cinema como **Tears of Steel (1728x720)**, e o deixa mais rápido no 1080p.

- **Acelerador também para 720p, 810p e outras larguras:** até a 3.5 o FPGA só reconstruía vídeos de 1920 pixels de largura. Agora ele aceita todo vídeo H.264 de 8 bits, 4:2:0, progressivo, de 1024x400 a 2048x1088. O core do menu então copia o quadro para o frame buffer no tamanho da tela, pegando os mesmos pixels e linhas que o ARM pegava. Tears of Steel passa de 29,6% de quadros não exibidos para 0,0%, e o ARM de cerca de 41 ms para 3,8 ms por quadro. Com um core do menu mais antigo o reprodutor desliga o acelerador sozinho para esses tamanhos.
- **Vídeos 1440x810 com o acelerador:** por exemplo os MKVs de Inuyasha. O core estreita a imagem para 960x405 com o mesmo estreitamento 3:2 do 1080p; o ARM gasta cerca de 6 ms por quadro em vez de 17.
- **FPGA mais rápido no 1080p:** o motor lê as janelas de referência do próximo macrobloco enquanto calcula o atual, lê pequenos blocos vizinhos com o mesmo vetor por uma única janela, e o filtro de deblocking escreve duas palavras por vez na memória. HTC.mp4 passa de 23,5 para 20,3 ms de trabalho do FPGA por quadro (-14%): mais folga para as cenas pesadas.
- **Início mais seguro:** com o acelerador o reprodutor prepara 48 quadros antes de começar (antes, 24) e sempre deixa 10 lugares do FPGA livres; HTC.mp4 não tem mais quadros atrasados no início (antes, 6). Sem o acelerador ele prepara 24 (antes, 12) e os espera também depois de um salto: um 720p com dois saltos passa de 5 quadros atrasados para nenhum.
- **Filmes mais largos que 16:9 também sem o acelerador:** quando o ARM decodifica o vídeo, um filme 2,40:1 estreitado para a sua janela fica em YUV (o FPGA converte as cores) e o estreitamento usa as instruções NEON do processador: desenhar um quadro passa de 14,3 para 7,8 ms.
- **Nova imagem** com Ver. 3.6, mostrada por 3 segundos só quando o script mediacenter é iniciado pelo menu Scripts (não quando começa um DVD, um Video CD ou um Super Video CD).

O core do menu da 3.6 usa 78% da lógica do FPGA, 37% dos blocos de memória interna e 85% dos multiplicadores, e cumpre os tempos a 108 MHz a 100 °C e -40 °C (seed 9 do fitter, margem +0,066 ns). O reprodutor e o core precisam ser atualizados juntos.

Testado em um MiSTer de verdade de 29 a 31 de outubro de 2026, em um CRT Sony Trinitron (SCART RGB, 480i) e HDMI juntos. Todos os testes pelo menu, com o som sempre limpo:

| Teste | Antes | 3.6 |
| --- | --- | --- |
| Tears of Steel, H.264 1728x720 2,40:1, os primeiros 241 s, com as cenas mais pesadas, pelo USB | 29,6% de quadros não exibidos, ARM cerca de 41 ms por quadro (no limite) | **0,0%**, nenhum atrasado, nenhum perdido pelo FPGA, ARM 3,8 ms |
| One Piece Episódio 938, H.264 1280x720, 156 s | 0,3% (3.5, sem acelerador) | **0,1%** (nos primeiros segundos), nenhum atrasado, nenhum perdido pelo FPGA, ARM 1,7 ms |
| Inuyasha, H.264 1440x810, 627 s, do DVD | 0,2%, 10 atrasados, ARM 16,9 ms (3.5) | **0,0%**, 2 atrasados (duas pausas de leitura do disco), nenhum perdido pelo FPGA, ARM 5,6 ms |
| One Piece Episódio 940, H.264 1920x1080, 788 s | 0,3% (3.5) | **0,0%**, nenhum atrasado, nenhum perdido pelo FPGA |
| HTC.mp4, 1080p 29,97: trabalho do FPGA por quadro | 23,5 ms (3.5) | **20,3 ms** (-14%), 0,1% de quadros não exibidos |
| HTC.mp4, início | 6 quadros atrasados nos primeiros segundos | **nenhum** |
| Vídeo 720p decodificado pelo ARM (VisionQuest, antes do acelerador de 720p) com dois saltos | 0,5%, 5 atrasados | **0,2%**, nenhum atrasado |

Os quadros que o core desenha com o acelerador foram antes comparados em simulação com os do FFmpeg e do reprodutor: idênticos pixel a pixel (16 casos de redimensionamento; Tears of Steel: 210 quadros no modelo e 6 no motor em Verilog).

## Novidades da versão 3.5

A 3.5 completa o acelerador da 3.0: a imagem em 1080p fica mais limpa, vídeos 1080p a 30 quadros por segundo rodam sem travar e o menu sobre o vídeo não o deixa mais lento.

- **Filtro de deblocking no FPGA:** o core do menu agora também aplica o filtro que o H.264 usa para esconder as bordas dos blocos, e calcula sozinho quanto filtrar cada borda: não custa nada ao ARM. Os pontos roxos, verdes e amarelos vistos em cenas rápidas com neve sumiram. `MC_NODEBLOCK=1` no `mediacenter.ini` o desliga (só para comparações).
- **1080p fluido a 30 quadros por segundo:** HTC.mp4 (1080p 29,97, 4,5 Mbit/s) passa de 12,4% de quadros não exibidos na 3.0 para 0,1%. O reprodutor reutiliza as páginas da tela mais cedo, escreve os comandos direto na memória que o FPGA lê e mantém 24 quadros decodificados adiantados; no início e depois de um salto ele espera até que estejam prontos (no máximo um segundo).
- **Menu sobre o 1080p sem travar:** a barra, o menu e os textos do reprodutor sobre um vídeo acelerado são misturados pelo core do menu enquanto ele copia o quadro. Antes o ARM fazia isso, cerca de 5 ms por quadro, e a 30 quadros por segundo com o menu aberto alguns quadros eram descartados. Agora o ARM gasta 0,3 ms.
- **Logo depois de ligar, o vídeo espera o fim da inicialização:** nos primeiros 30–40 segundos o MiSTer ainda está rodando os seus scripts de inicialização, e um 1080p iniciado nesse momento travava. Agora o reprodutor mostra "La MiSTer sta finendo l'avvio" (neste fork, no menu em português: "O MiSTer está terminando de iniciar") com os segundos passados e inicia o vídeo sozinho quando a inicialização termina (no máximo 60 segundos); B volta. Se o MiSTer já está ligado há mais tempo, o vídeo começa na hora. `MC_NOBOOTWAIT=1` tira a espera.
- **O vídeo vem antes dos outros programas** enquanto toca; no fim tudo volta ao que era. `MC_NOPRIO=1` desliga isso.
- **MiSTer Remote pausado durante o vídeo:** nos primeiros minutos depois de ligar ele cataloga os jogos e ocupava 20–30% da CPU. O reprodutor o pausa enquanto um vídeo toca e o reinicia no fim. `MC_NOPAUSE=1` o deixa em paz.
- **Diagnóstico no log:** a taxa de bits do vídeo, os picos do decodificador, o tempo para desenhar cada quadro, os outros programas usando a CPU e os comandos misturados pelo core.
- **Nova imagem** com Ver. 3.5, com o número do build embaixo.

**Até onde vai o 1080p.** Com o acelerador o ARM ainda precisa analisar o fluxo H.264, e esse trabalho cresce com a taxa de bits do vídeo. Pelos testes, os limites para um vídeo fluido são cerca de **6 Mbit/s a 30 quadros por segundo**, **8,5–9 Mbit/s a 25** e **9–9,5 Mbit/s a 24**: estimativas tiradas das medições, não testadas uma a uma. Acima disso o vídeo toca, mas com muitos quadros não exibidos (um 1080p a 30 quadros por segundo e 11 Mbit/s perde cerca de dois em cada três; o som continua limpo). Ir além do ARM exigiria analisar o fluxo no FPGA: um objetivo para a versão 4.0.

Testado em um MiSTer de verdade de 25 a 28 de outubro de 2026, em um CRT Sony Trinitron (SCART RGB, 480i) e HDMI juntos:

| Teste | Resultado |
| --- | --- |
| HTC.mp4, 1080p 29,97, 4,5 Mbit/s, 147 s, com o menu aberto várias vezes | 0,1% de quadros não exibidos (3.0: 12,4%), nenhum quadro perdido pelo FPGA; menu limpo no HDMI e no CRT |
| HTC.mp4 logo depois de ligar | 18 s esperando o fim da inicialização, depois 0,3% de quadros não exibidos (sem a espera: 6,8%) |
| One Piece Episódio 940, 1080p 23,976 | 0,3% de quadros não exibidos, ARM 7,9 ms por quadro em média |
| Cenas de neve do HTC.mp4 | Os pontos coloridos vistos sem o filtro de deblocking sumiram |
| 1080p 29,97 a 6 Mbit/s | 0,3–1,4% de quadros não exibidos dependendo da execução: o limite a 30 quadros por segundo |
| 1080p 29,97 a 11 Mbit/s | 64,7% de quadros não exibidos, som limpo: além do limite |
| H.264 720p, One Piece Episódio 938, 166 s | 0,3% de quadros não exibidos, como na 3.0 (sem acelerador) |
| DVD PAL, Star Wars Episódio III | 576i 50 Hz no CRT, menu e filme como na 3.0 |

Os detalhes técnicos estão na [ficha técnica do acelerador](docs/TECHNICAL_SHEET_ACCELERATOR_EN.md) (em inglês).

## Novidades da versão 3.0

A 3.0 reproduz vídeos **H.264 1080p** sem travar, no HDMI e no CRT: o FPGA do MiSTer ajuda o ARM a decodificá-los.

- **Acelerador H.264 no FPGA:** o core do menu contém um motor que reconstrói os quadros dos vídeos H.264. O ARM lê o arquivo e analisa o vídeo (a parte que só um processador faz bem), depois manda ao FPGA os comandos de cada quadro; o FPGA reconstrói o quadro na sua própria memória e o copia sozinho para o frame buffer. Antes o ARM precisava de cerca de 44 ms por quadro, mais do que o tempo disponível (41,7 ms a 24 quadros por segundo); agora bastam 5–15 ms em média.
- **1080p fluido:** One Piece 1920x1080 a 23,976 quadros por segundo, em trechos sem saltos, mostra 240 de 240 quadros a cada 10 segundos, contra cerca de 14% de quadros não exibidos na 2.8. Panorâmicas horizontais e verticais ficam suaves no HDMI e no CRT.
- **Também no formato 4:3 escolhido com Start:** o FPGA estreita a imagem para 1280 pixels (Auto e os outros formatos) ou para 960 (4:3), e mudar o formato durante o filme não desliga o acelerador.
- **Quando é usado:** só para vídeos H.264 de 8 bits, 4:2:0, progressivos e com 1920 pixels de largura. Todo o resto (DVD, Video CD, DivX, 720p, H.264 entrelaçado ou de 10 bits, HEVC) toca como na 2.8, com o decodificador do ARM. Se o acelerador encontra um problema, volta sozinho para o decodificador normal no mesmo ponto do filme, e avisa no log. `MC_NOACC=1` no `mediacenter.ini` o desliga.
- **Diagnóstico no log:** a cada 10 segundos uma linha `diag acceleratore` mostra os quadros enviados e desenhados, os tempos do ARM e do FPGA, a espera de memória e os quadros atrasados ou perdidos.
- **Pendrive listado uma vez só:** se o sistema monta o mesmo pendrive em duas pastas (`/media/usb0` e `/media/usb1`), a lista de origens o mostra uma vez só.
- **Video CD certo no CRT:** os Video CDs do drive agora são tocados pelo mesmo reprodutor dos Super Video CDs (FFmpeg). No CRT a imagem 4:3 preenche a tela, sem as faixas pretas nos lados que apareciam antes, os discos PAL rodam a 576i 50 Hz e Start abre a caixa de formato. Os menus do disco e os capítulos funcionam como antes. `MC_VCD_OLD=1` no `mediacenter.ini` traz de volta o reprodutor antigo.
- **Nova imagem** com Ver. 3.0 1080 P, mostrada por 3 segundos só quando o script mediacenter é iniciado à mão (não quando um DVD, um Super Video CD ou um Video CD o inicia).

O motor ainda não tinha o filtro de deblocking do H.264: como já na 2.8 para o 1080p, a imagem é a do modo leve. O filtro é o próximo passo.

Testado em um MiSTer de verdade em 24 de outubro de 2026, em um CRT Sony Trinitron (SCART RGB, 480i 59,94 Hz) e HDMI juntos, com One Piece Episódio 940 1080p H.264:

| Teste | Resultado |
| --- | --- |
| Reprodução contínua, 238 s | 5724 quadros desenhados pelo FPGA, nenhum perdido ou atrasado; ARM 5–13 ms por quadro em média |
| Teste longo com saltos para frente e para trás, 449 s | 10365 quadros exibidos; nos trechos sem saltos 240 de 240 a cada 10 segundos; os poucos não exibidos são todos logo depois dos saltos |
| Troca de formato com Start (Auto, 16:9, 4:3 e de volta) | Fluido em todos os formatos, o acelerador continua ligado; em 265 s com saltos e trocas, 2,6% de quadros não exibidos (perto dos saltos) |
| Cenas pesadas (panorâmicas, explosões) | FPGA trabalhando cerca de 30 ms por quadro de 41,7, nenhum quadro atrasado |
| DVD e DivX depois da atualização | Como na 2.8 (o acelerador não entra) |
| Pendrive montado duas vezes | Listado uma vez |
| Video CD PAL do drive no CRT | Imagem 4:3 em tela cheia sem faixas nos lados, caixa de formato com Start funcionando |

Na primeira reprodução depois de ligar, os primeiros segundos podem travar um pouco (o arquivo é lido do cartão SD pela primeira vez); a partir da segunda vez, não.

## Novidades da versão 2.8

A 2.8 dá a cada filme o seu formato certo no CRT e permite trocá-lo enquanto você assiste.

- **O formato certo para cada filme no CRT:** o core do menu coloca as faixas pretas na proporção real da imagem (4:3, 16:9, 1,85:1, 2,35:1 e outras), não mais só em 16:9. Imagens mais estreitas que 4:3 ganham faixas nos lados.
- **Formato e Pan & scan no Ajuste CRT:** duas novas entradas. **Formato:** Auto (o que o disco ou o arquivo declara), Pieno (esticado, sem faixas), 4:3, 16:9, Anamorfico 2.35:1, Cinema 1.85:1; vale também para o HDMI. **Pan & scan** (só CRT): a imagem preenche a altura e os lados são cortados. Os dois são salvos no `mediacenter.ini` (`MC_CRT_ASPECT`, `MC_CRT_PANSCAN`). (Os nomes estão como eram no menu em italiano da época.)
- **Caixa de formato durante o filme:** aperte **Start** enquanto o filme toca e aparece a caixa Formato. ◄ ► (ou ▲ ▼) mudam o formato e a imagem muda na hora, no CRT e no HDMI; **A**, **Start** ou **B** a fecham, e ela fecha sozinha depois de 6 segundos. A escolha fica salva. As entradas são Auto, 4:3, 16:9, Cinema 1.85:1, Anamorfico 2.35:1, Pieno e Pan & scan.
- **Listas com 720 pixels de largura:** as listas e o Ajuste CRT agora usam uma imagem de 720x576 (PAL) ou 720x480 (NTSC), a resolução certa para o CRT. O texto continua centralizado, nos mesmos 640 pixels de antes, então os ajustes do CRT não mudam.
- **Corrigido: faixa colorida no topo do CRT.** Quando o Main respondia tarde, por exemplo logo depois de uma troca de modo de 15 kHz, o reprodutor passava para o seu desenho de reserva pela sessão inteira e uma faixa ciano ou amarela podia ficar acima do filme. Agora ele tenta de novo no próximo vídeo, espera mais depois de uma troca de modo e sempre pinta de preto fora do filme.
- **1080p:** enquanto o reprodutor toca, o Main descansa e deixa os dois núcleos do ARM para o decodificador; para vídeos 1920x1080 o core do menu copia o quadro para o frame buffer sozinho (zero-copy, `MC_NOZC=1` o desliga). Na 2.8 o 1080p ainda não era recomendado (cerca de 14% dos quadros não exibidos): a 3.0 o deixa fluido com o acelerador H.264 no FPGA.

Testado em um MiSTer de verdade em 23 e 24 de outubro de 2026, em um CRT Sony Trinitron (SCART RGB) e HDMI juntos: DVD de teste de geometria com círculos redondos em 4:3 e 16:9; faixas pretas corretas mesmo depois de trocas de modo de 15 kHz; caixa de formato durante o filme e listas a 720x480; One Piece 1080p com cerca de 14% dos quadros não exibidos.

## Novidades da versão 2.7

A 2.7 leva a saída para CRT ao padrão de um aparelho de DVD de verdade.

- **Saída para CRT com 720 pixels, como um aparelho de DVD:** a saída de 15 kHz agora roda a 13,5 MHz com 720 pixels por linha, o padrão do DVD (ITU-R BT.601). Um DVD chega ao CRT pixel a pixel, sem ser estreitado; outras larguras são ajustadas com um filtro horizontal que mistura os pixels vizinhos. As listas continuam com 640 pixels de largura, centralizadas, com o texto inteiro.
- **Comandos do reprodutor dentro da borda vermelha:** a linha de comandos, a barra de estado e as perguntas na tela ficam dentro da área marcada pela borda vermelha do Ajuste CRT; se a linha de comandos não cabe, ela vai para duas linhas. O vídeo continua com 720 pixels inteiros.
- **Modo de 15 kHz automático pela taxa de quadros do vídeo:** em Auto o reprodutor escolhe o padrão pela velocidade do vídeo: 25 ou 50 quadros por segundo saem a 576i 50 Hz (PAL), 23,976, 29,97 ou 59,94 a 480i 60 Hz (NTSC). Os vídeos sempre saem entrelaçados, com todas as suas linhas. Os modos fixos escolhidos no Ajuste CRT funcionam como antes.
- **DVDs em YUV:** o FPGA agora converte as cores dos DVDs também, como para os arquivos. As legendas e os botões dos menus são desenhados direto em YUV. O ARM trabalha menos: cerca de 4–6 ms por quadro. `MC_NOYUV=1` volta para o desenho em RGB.
- **Vídeos 720p em resolução total:** vídeos H.264 1280x720 agora usam todas as 720 linhas (antes, 360 ampliadas pelo scaler). O texto fica mais nítido no HDMI e no CRT, e o vídeo continua fluido. Só vídeos acima de 720 linhas (1080p) ainda usam metade das linhas.
- **DVD depois de um vídeo 720p:** um DVD tocado depois de um vídeo 720p, sem reiniciar o script, começava com metade da resolução (720x288). Agora começa sempre a 720x576 (PAL) ou 720x480 (NTSC).
- **Imagem do MMC no início:** quando você abre o script **mediacenter**, a imagem do MMC aparece por 3 segundos (uma tecla a pula; `MC_SPLASH=0` no `mediacenter.ini` a desliga). Com um disco inserido o reprodutor começa direto.
- **`MC_FIELDS=1` recomendado com um CRT:** veja [Configurações do reprodutor](#4-configurações-do-reprodutor-opcional).

Testado em um MiSTer de verdade em 19 e 20 de outubro de 2026, em um CRT Sony Trinitron (SCART RGB) e HDMI juntos: Star Wars Episódio III e Shrek 2 PAL com menus e comandos dentro da borda vermelha; Star Wars em YUV com 4454 quadros e nenhum descartado; MP4 H.264 720p a 23,976 fps em 1280x720 inteiros, 9528 quadros e só um não exibido (0,1%), com texto perfeito no CRT a 480i; um DVD depois do 720p de volta a 720x576.

## Novidades da versão 2.6

- **Vídeos mais largos que a tela muito mais fluidos:** um MKV H.264 1440x810 perdia 63,8% dos quadros, agora 1,4%. O reprodutor estreita a imagem enquanto a copia, sem converter as cores: o FPGA faz a conversão, como para os vídeos 720p.
- **Volta de um jogo de PSX (ou outro console) com o Main Physical Disc:** se o menu ficou com o Main Physical Disc, o script **mediacenter** percebe e coloca o Main do MMC de volta no lugar. Como funciona em [Depois de um jogo com o Main Physical Disc](#depois-de-um-jogo-com-o-main-physical-disc).
- **Propagandas e trailers de DVD sem imagem:** em alguns DVDs (por exemplo Shrek 2), depois de escolher o idioma você ouvia o som dos trailers e via as suas legendas, mas a imagem ficava no menu. Depois de uma parte do disco só com som, o reprodutor descartava cada quadro como "adiantado demais". Agora ele os mostra no tempo do som. A mesma correção faz as animações dos menus recomeçarem direito a partir da segunda volta.
- **Diagnóstico da imagem:** por 30 segundos depois de cada salto ou troca de parte do disco, o log escreve a cada segundo quantos quadros chegam, quantos são exibidos e quantos são descartados, e por quê.
- O pacote também traz o `MMC_MiSTer_ini.txt`, com as linhas para copiar no `MiSTer.ini`.

Testado em um MiSTer de verdade em 18 de outubro de 2026: MKV 1440x810 fluido (3763 quadros, 44 não exibidos); Shrek 2 PAL em um CRT com as propagandas visíveis (1775 quadros, 2 descartados); Star Wars Episódio III com menus, capítulos e trocas de áudio como na 2.5; um jogo de PSX e depois o script mediacenter com o core do MMC de volta no CRT.

## Novidades da versão 2.5

A versão 2.5 é sobretudo sobre TVs CRT e DVDs.

- **Ajuste CRT:** uma nova tela, a última entrada do script **mediacenter**, ajusta a imagem ao seu CRT sem abrir a TV. Ela define **Largura**, **Posição horizontal**, **Altura**, **Posição vertical**, **Modo 15 kHz** e **Filtro de cintilação**, e mostra a resolução **medida** na saída. Detalhes em [Ajuste CRT](#ajuste-crt-geometria). Este recurso foi possível graças ao trabalho de Umberto Parisi, do [Beceri Videoludici](https://youtube.com/@rmonic79_ibecerivideoludici) (veja [Agradecimentos](#agradecimentos)).
- **DVDs realmente entrelaçados no CRT:** o core do menu troca de quadro só no início de um campo. DVDs PAL a 576i 50 Hz e NTSC a 480i 60 Hz tocam de forma fluida, sem linhas pulando e sem imagens rasgadas.
- **Listas desenhadas para o CRT:** a lista de arquivos e o Ajuste CRT são desenhados com 640 pixels de largura e com as linhas do modo do CRT, com títulos e entradas em negrito. O texto fica inteiro e legível também a 15 kHz.
- **Filtro de cintilação** no core do FPGA: textos brancos finos não piscam mais na saída entrelaçada.
- **Comandos e legendas legíveis no CRT:** caracteres maiores, comandos em duas linhas com uma linha para áudio e legendas, e as legendas sobem acima dos comandos enquanto estes estão na tela.
- **Linhas de diagnóstico no log** (`mediacenter: diag ...`): para cada travada dizem quantos quadros foram descartados e por quê (leitura do disco, decodificação, desenho, som). Ajudam a entender os problemas a partir dos seus testes. `MC_DIAG=0` no `mediacenter.ini` as desliga.

Correções:

- **CRT depois de um jogo:** de volta ao menu depois de um core, o MiSTer carregava o menu padrão e o CRT mostrava só chuvisco ou o aviso "modify MiSTer.ini" até desligar. O Main do MMC agora sempre recarrega o seu próprio core do menu.
- **DVDs no CRT com linhas pulando e imagens rasgadas** a cada 10-15 segundos: corrigido no core, que só pega o novo endereço da página quando ele está estável, e no reprodutor.
- **Troca de faixa de áudio** do 5.1 para o comentário em 2 canais: a imagem parava por cerca de 5 segundos. Agora o vídeo nunca espera e o novo som começa na posição do filme.
- **DVD iniciado pelo script mediacenter** mais lento (18% de quadros descartados): o reprodutor agora usa os dois núcleos do ARM, seja qual for o jeito como é iniciado.
- **Pequenas travadas durante o filme** (100-200 ms): o reprodutor pedia o estado do DVD à libdvdnav enquanto ela lia o disco, e precisava esperar. Agora o estado é copiado pelo leitor do disco.
- **Menus de DVD:** a seleção de capítulos não trava mais, porque os botões destacados são preparados uma vez em vez de a cada quadro. O texto dos menus aparece na hora e completo, em vez de na segunda volta da música: o reprodutor empurra para fora do decodificador o último quadro do menu assim que o disco sinaliza o fim da sequência de vídeo, como os aparelhos de mesa.
- **Teclas do joypad escritas sobre o menu do DVD:** o console do Linux agora fica escondido enquanto o reprodutor está aberto.
- **Disco recomeçando sozinho** depois de parar e sair: o Main ignora o disco no drive até ele ser retirado.

Testado em um MiSTer de verdade em 17 e 18 de outubro de 2026, em CRTs Sony Trinitron por SCART RGB (também em um segundo CRT): DVD PAL protegido com menus, seleção de capítulos e três faixas de áudio com o comentário; 3709 quadros do filme com só 3 descartados; DivX e MP4.

## Novidades da versão 2.1

- **Saída de 15 kHz funcionando para CRTs:** o vídeo do reprodutor agora chega à TV CRT pela saída analógica VGA (testado com um cabo SCART RGB em uma Trinitron). Com a 2.0 o CRT só mostrava o fundo do menu, porque o Main nunca avisava o core do menu que havia uma imagem para mostrar.
- **Main atualizado** com o Main oficial do MiSTer de 16 de outubro de 2026: correções de HDMI (detecção da TV, `vsync_adjust=2`) e todas as novidades para os outros cores.
- Com `vga_scaler=0` o aviso "If you see this, then you need to modify MiSTer.ini" não aparece mais sobre o reprodutor.

Correções:

- **CRT sem imagem:** com a 2.0, na saída VGA sem o scaler você só via o chuvisco do menu. O Main escrevia ao contrário o bit que diz ao core "há uma imagem do Linux para mostrar" (um bug do Main oficial, corrigido em 1º de outubro de 2026). Agora o core o recebe e leva o vídeo ao CRT.
- **DivX cortado à direita no HDMI:** um vídeo 576x432 era dobrado para 1152 pixels, mas em uma TV 720p a janela 4:3 tem 960 pixels de largura e o scaler, nesse modo, não consegue reduzir: só os primeiros 960 pixels apareciam. Agora o reprodutor prepara a imagem já no tamanho da janela.
- **Aviso sobre o reprodutor:** o Main oficial mostra um aviso na VGA quando o frame buffer do Linux está ligado e o scaler está desligado, porque o menu padrão não consegue mostrá-lo. O core do MMC o mostra, então com o MMC o aviso não aparece mais.

Testado em um MiSTer de verdade (16 de outubro de 2026): DVD e DivX no HDMI a 720p e em um CRT a 15 kHz entrelaçado, tanto com o Main oficial anterior quanto com o Main oficial mais recente instalado como `/media/fat/MiSTer`, o usado pelos outros cores.

## Como funciona (parte técnica)

O MiSTer tem duas metades: um processador **ARM** Cortex-A9 de dois núcleos a 800 MHz rodando Linux, e um **FPGA** que gera as saídas de vídeo. O MMC divide o trabalho assim: o ARM lê e decodifica, o FPGA mostra. Só para vídeos H.264 1080p, a partir da 3.0, o FPGA também faz a parte mais pesada da decodificação.

### Lado ARM

**O Main (`MiSTer_MediaCenter`)** é o Main do MiSTer com a detecção de discos adicionada:

- quando você insere um disco ele o examina uma vez: DVD-Video, Video CD, Super Video CD e DVDs de dados com arquivos de vídeo abrem com o reprodutor, jogos iniciam com o core do console;
- recebe os comandos `fb_cmd3` do reprodutor (formato e tamanho do frame buffer, página a mostrar, Ajuste CRT, modo de 15 kHz) e os passa ao FPGA;
- mede o sinal que realmente sai do core e o escreve em `/tmp/mediacenter_crt`;
- se encontra o menu padrão carregado, por exemplo ao voltar de um jogo, recarrega o core do MMC.

**O reprodutor (`mediacenter`)** é um único programa para discos e arquivos, usando os dois núcleos do ARM:

- uma thread lê o disco: DVDs pela libdvdnav e libdvdcss (menus, botões, capítulos, imagens paradas), Video CDs e Super Video CDs direto dos setores;
- o FFmpeg decodifica o vídeo (MPEG-1, MPEG-2, MPEG-4, H.264…) em uma thread própria, e o som (AC3, DTS, MPEG, AAC…);
- o som vai para a saída de áudio do MiSTer, e o vídeo segue o relógio do áudio para ficar sincronizado;
- com DVDs entrelaçados o reprodutor mistura os dois campos de cada quadro (`MC_FIELDS=1` os mantém separados: o CRT os recebe inteiros e no HDMI o scaler do Main os mistura);
- legendas, botões dos menus de DVD e comandos na tela são desenhados sobre a imagem;
- cada quadro é copiado para o frame buffer, uma área da memória DDR compartilhada com o FPGA, no formato YUV 4:2:2, sem converter as cores.

O frame buffer tem três páginas: o ARM escreve o próximo quadro em uma página enquanto o FPGA mostra outra, depois diz ao Main qual mostrar (`fb_cmd3 page`). Com um vídeo H.264 720p o ARM leva cerca de 30 ms para decodificar um quadro e 5,5 ms para copiá-lo, dos 41,7 ms disponíveis a 24 quadros por segundo.

### Lado FPGA (core `menu_mediacenter.rbf`)

É o core do menu do MiSTer com dois acréscimos, que leem o mesmo frame buffer da memória DDR:

- **HDMI:** o scaler do MiSTer leva a imagem em YUV até a saída, a converte para RGB no fim e a amplia para a resolução da TV (`video_mode`) com o formato certo. Converter as cores no FPGA poupa ao ARM cerca de 16 ms por quadro.
- **CRT de 15 kHz (módulo `mc_out`):** gera sozinho o sinal do CRT, independente do HDMI, a 13,5 MHz com 720 pixels por linha como um aparelho de DVD: 576i ou 480i para vídeo, seguindo um DVD PAL ou NTSC ou a taxa de quadros do arquivo, ou 288p ou 240p quando forçado no Ajuste CRT. Converte as cores, leva a imagem para 720 pixels (DVDs pixel a pixel, outras larguras com um filtro que mistura os pixels vizinhos), coloca faixas pretas em filmes 16:9 e aplica o Ajuste CRT redesenhando a imagem no novo retângulo sem mexer no sincronismo, então o CRT nunca perde a sincronia. Troca de página só no início de um campo e só quando o endereço está estável, então a imagem nunca rasga. O filtro de cintilação faz a média de cada linha com a de baixo.

As duas saídas funcionam juntas: a mesma imagem vai para o HDMI e para a VGA ao mesmo tempo. Há um único fluxo de som, que chega ao HDMI, à saída analógica e à saída óptica juntos.

- **Acelerador H.264 (módulos `mc_acc`, `acc_engine`, `mc_zc`, a partir da 3.0):** para vídeos H.264 de alta definição (a partir da 3.6, de 1024x400 a 2048x1088: 720p, 810p, 1080p) o FFmpeg no ARM lê o vídeo (CABAC, vetores de movimento, coeficientes) mas não reconstrói os quadros: para cada quadro escreve os comandos do motor (cerca de 1 MB) em um anel na memória. O motor no FPGA, a 108 MHz, os lê da memória DDR e reconstrói os quadros (transformada inversa, predição intra, compensação de movimento com os pesos dos quadros B) em 64 espaços de 4 MB; depois o bloco zero-copy leva o quadro ao tamanho da tela (estreita o 1080p para 1280 ou 960 pixels e reamostra os outros tamanhos) e o escreve no frame buffer em YUV. O ARM não toca mais nos pixels. Com o core da 3.0 o core do menu usa 55% da lógica do FPGA, 17% da sua memória interna e 85% dos seus multiplicadores. Como tudo funciona, para quem quiser mudar ou melhorar, está na [ficha técnica do acelerador](docs/TECHNICAL_SHEET_ACCELERATOR_EN.md) (em inglês; [em italiano](docs/SCHEDA_TECNICA_ACCELERATORE_IT.md)).
- **Leitor de CABAC no FPGA (módulos `acc_parse`, `cab_dec`, a partir da 4.0):** para vídeos CABAC o ARM não lê mais o vídeo: escreve no anel só os bytes comprimidos de cada fatia (comando A6, 10-20 KB por quadro). O `acc_parse` os lê a 85,7 MHz e produz os mesmos comandos que o ARM escrevia; o motor agora roda a 100 MHz, o resto do core a 108 MHz. O reprodutor usa o leitor de CABAC do FPGA só quando o core o declara (bit 22 da palavra 20); vídeos CAVLC, uma fatia danificada (até o próximo IDR) ou `MC_NOCABAC=1` devolvem o trabalho ao ARM como na 3.6. O core da 4.0 usa 94% da lógica, 43% da memória interna e 74% dos multiplicadores.

O FPGA não tem espaço para um decodificador H.264 completo: por isso ele divide o trabalho com o ARM, que lê o vídeo, e só para H.264 progressivo de 8 bits de 1024x400 a 2048x1088 (720p, 810p, 1080p). Todos os outros vídeos são decodificados pelo ARM.

## Novidades da versão 2.0

- **Cores convertidas pelo FPGA:** o core do menu converte as cores de YUV para RGB, trabalho que o ARM fazia. Vídeos MP4 H.264 720p agora tocam de forma fluida: os quadros não exibidos caem de 10% para cerca de 2%.
- **Áudio e vídeo sincronizados:** a imagem espera o som quando precisa, desacelerando um pouco em vez de travar. Trocar de faixa de áudio durante um filme (por exemplo do 5.1 para um comentário estéreo) não causa cortes.
- **Super Video CD:** discos com menus PBC, e agora também imagens `.bin` + `.cue` copiadas para o cartão SD.
- **Saída VGA de 15 kHz para CRTs** a partir do core do menu, junto com o HDMI.
- **Convivência com o Main Physical Disc:** os discos de jogos agora são tratados pelo Main Physical Disc dentro dos cores dos consoles; o MMC cuida dos discos de vídeo e dos arquivos.
- **Arquivo de configurações** `/media/fat/linux/mediacenter.ini` para ajustar o reprodutor sem editar scripts.
- Vídeos mais largos que a tela (por exemplo 1440x810) agora aparecem inteiros, estreitados para a largura da tela.

## Convivência com o MiSTer Physical Disc

O MMC funciona junto com o Main [MiSTer Physical Disc](https://github.com/Anime0t4ku/Main_MiSTer_Physical_Disc) do Anime0t4ku (`MiSTer_Physical-CD`), instalado à parte. Cada um faz a sua parte:

| Quem | Onde trabalha | O que faz |
| --- | --- | --- |
| **MiSTer MediaCenter** | No menu do MiSTer | Reconhece o disco inserido. DVD-Video, Video CDs, Super Video CDs e DVDs de dados abrem com o reprodutor; os jogos iniciam com o core dos `_Physical Disc Cores` |
| **MiSTer Physical Disc** | Dentro dos cores dos consoles | Lê o disco do jogo: subcanal Q, proteção LibCrypt do PSX, karaokê CD+G no Mega CD, imagens CHD |

O MiSTer troca sozinho entre os dois Mains, seguindo as linhas `main=` do `MiSTer.ini`.

### Configuração para usar os dois juntos

Os dois Mains ficam na raiz do cartão SD:

| Arquivo | De onde vem |
| --- | --- |
| `/media/fat/MiSTer_MediaCenter` | Este projeto ([Releases](../../releases)) |
| `/media/fat/MiSTer_Physical-CD` | [MiSTer Physical Disc](https://github.com/Anime0t4ku/Main_MiSTer_Physical_Disc/releases) |

Depois acrescente estas linhas ao `/media/fat/MiSTer.ini` (se as seções já existem, corrija só a linha `main=`):

```ini
; Menu do MiSTer: o MiSTer MediaCenter reconhece os discos
; e abre DVDs, Video CDs, Super Video CDs e arquivos de vídeo
[menu]
main=MiSTer_MediaCenter
PHYSICAL_DISC_BOOT=1

; Cores de jogos em disco (_Physical Disc Cores): o Main
; Physical Disc lê o disco (PSX, Saturn, Mega CD...)
[A0CD-*]
main=MiSTer_Physical-CD
```

Reinicie o MiSTer. A partir daí:

1. o MiSTer MediaCenter roda no menu: insira um DVD ou um Video CD e o reprodutor começa; insira um jogo e o MMC inicia o core certo;
2. assim que o core do jogo inicia, o MiSTer passa sozinho para o Main Physical Disc, que lê o disco;
3. quando você sai do jogo e volta ao menu, o MiSTer volta sozinho para o MiSTer MediaCenter (se às vezes isso não acontecer, veja [Depois de um jogo com o Main Physical Disc](#depois-de-um-jogo-com-o-main-physical-disc)).

Observações:

- cada seção aceita **uma única** linha `main=`: se houver duas só a última vale, então não coloque os dois Mains na mesma seção;
- se o arquivo do Main Physical Disc no seu cartão SD tem outro nome, escreva esse nome depois de `main=`;
- sem a seção `[A0CD-*]` os jogos iniciam, mas o disco não é lido;
- `PHYSICAL_DISC_BOOT=1` é opcional: inicia o disco que já está no drive ao ligar;
- as opções do Main Physical Disc (por exemplo `MEGACD_SUBCODE_LOG`) vão na seção `[A0CD-*]`.

As outras configurações estão explicadas em [Instalação](#3-editar-mediafatmisterini).

Se você inserir um DVD enquanto um jogo está rodando, volte ao menu do MiSTer: o MMC o reconhece lá e o inicia.

### Depois de um jogo com o Main Physical Disc

Às vezes, quando você sai de um jogo (por exemplo um jogo de PSX com OSD → **Reset/Exit**), o menu fica com o Main Physical Disc em vez de voltar ao MiSTer MediaCenter. O Main Physical Disc carrega o menu normal do MiSTer, sem a parte de CRT do MMC. Dá para perceber porque a TV HDMI mostra o menu, enquanto o CRT mostra o aviso "If you see this, then you need to modify MiSTer.ini".

Desde a versão 2.6 o script **mediacenter** percebe isso sozinho:

1. inicie **Mister_Media_Center** pelo menu **Scripts**, como sempre;
2. se outro Main estiver controlando o menu, o script mostra por alguns segundos "Reiniciando o Main do MiSTer MediaCenter" (com o menu em português; em inglês "Restarting the MiSTer MediaCenter Main"), fecha esse Main e inicia o `MiSTer_MediaCenter`;
3. o Main do MMC recarrega o seu core do menu e o CRT volta ao normal;
4. **inicie Mister_Media_Center pelo menu Scripts de novo**: desta segunda vez o reprodutor começa normalmente, tanto no HDMI quanto no CRT.

Só é preciso esse segundo início: sem reiniciar o MiSTer e sem mudar o `MiSTer.ini`. O script só faz isso quando a seção `[menu]` do `MiSTer.ini` tem `main=MiSTer_MediaCenter`. O arquivo `/tmp/mediacenter_main.log` guarda a linha `script: menu run by ...` com o Main que ele encontrou.

## O que ele reproduz

| Disco ou arquivo | Como começa | Recursos |
| --- | --- | --- |
| DVD-Video, incluindo originais protegidos (CSS) | Começa sozinho quando você insere o disco | Menus do disco, capítulos, faixas de áudio, legendas, avançar e voltar rápido |
| Video CD 1.0, 1.1 e 2.0 | Começa sozinho quando você insere o disco | Menus PBC, capítulos, canal de áudio |
| Super Video CD | Começa sozinho quando você insere o disco | Menus PBC, capítulos, faixas de áudio, avançar e voltar rápido |
| Imagens de Super Video CD `.bin` + `.cue` | Por **Scripts → Mister_Media_Center**, abrindo o arquivo `.cue` | Como o disco, com os seus menus |
| DVDs de dados (DVD-R ou DVD+R) com DivX, MP4, MP3… | A lista de arquivos abre sozinha quando você insere o disco | Como para os arquivos |
| Vídeos DivX, Xvid, MP4, MKV, MPEG e VOB | Por **Scripts → Mister_Media_Center**, escolhendo SD, USB ou rede | Faixas de áudio, legendas de texto (arquivos externos `.srt`, `.ass`, `.vtt` e faixas dentro de MKV e MP4), capítulos (ou saltos de 60 segundos), avançar e voltar rápido |
| Imagens `.iso` de DVD e pastas `VIDEO_TS` | Por **Scripts → Mister_Media_Center** | Como um DVD |
| Música MP1, MP2, MP3, Ogg, Opus, FLAC, WAV e AAC; módulos tracker MOD, XM, S3M, IT (e MED, MTM, 669, OKT, STM...) | Por **Scripts → Mister_Media_Center** | As faixas de uma pasta tocam uma depois da outra, como um álbum |
| CDs de áudio (também CD Extra) e imagens de áudio `.bin`/`.cue` | Começam sozinhos na tela de áudio do `mediacenter` (ou com o core definido em `AUDIOCD=` ou com o [MiSTer Hi-Fi](https://github.com/Anime0t4ku/MiSTer_Hi-Fi)) | As faixas tocam sem intervalos, nomes do CD-Text, ◄► faixa, L/R rápido |
| Filmes, séries e música de um servidor [Jellyfin](https://jellyfin.org) (por exemplo em um Mac ou PC) | Por **Scripts → Mister_Media_Center → Jellyfin** | O arquivo original chega como está: acelerador do FPGA, CRT, tela de áudio, legendas e faixas de áudio como para um arquivo no cartão SD; retoma de onde você parou |
| Jogos de PSX, Saturn, Mega CD, PC Engine CD… | Começam sozinhos, com os `_Physical Disc Cores` | Tratados pelo Main Physical Disc |

CD-Rs com arquivos DivX ou MP3 não começam sozinhos: abra-os por **Scripts → Mister_Media_Center → Disco no leitor**.

### Jellyfin

O MMC se conecta a um servidor [Jellyfin](https://jellyfin.org) na rede de casa (o oficial), instalado por exemplo no Mac ou PC que guarda os seus filmes e a sua música. A entrada **Jellyfin** está na lista de origens.

- **O servidor:** o MMC o encontra na rede sozinho. Se não encontrar, escreva o endereço dele no `mediacenter.ini`, por exemplo `MC_JELLYFIN=http://192.168.0.10:8096`.
- **Entrar, na primeira vez:** o MMC mostra um código de 6 dígitos. No Jellyfin do computador abra **Perfil → Quick Connect** e digite o código. O Quick Connect é ligado em **Painel de controle → Geral**. Ou escreva usuário e senha no `mediacenter.ini` (`MC_JELLYFIN_USER`, `MC_JELLYFIN_PASS`). A chave que o Jellyfin dá ao MMC fica em `/media/fat/linux/mediacenter_jellyfin.cfg`: apague-a para desconectar o MiSTer.
- **O que é enviado:** o arquivo original, quando o MMC o lê (H.264 até 1920x1080 de 8 bits, MPEG-2, DivX/Xvid, VC-1, com áudio AC3, DTS, AAC, MP3, FLAC…). Só os formatos que o MMC não lê (HEVC/H.265, AV1, VP9, H.264 de 10 bits, 4K, áudio TrueHD) são convertidos pelo servidor para H.264 com áudio AC3: 1080p a 8 Mbit/s para vídeos até 25 quadros por segundo, 720p a 6 Mbit/s para vídeos mais rápidos (acima de 30 fps reduzidos a 30). Converter exige um computador razoavelmente potente.
- **O servidor:** para instalá-lo e configurá-lo, siga a [documentação oficial do Jellyfin](https://jellyfin.org/docs/general/installation/), com a página do [Mac](https://jellyfin.org/docs/general/installation/macos). Para a conversão com a placa de vídeo do computador veja [Hardware Acceleration](https://jellyfin.org/docs/general/post-install/transcoding/hardware-acceleration/).
- **Continuar assistindo:** o MMC diz ao Jellyfin onde você parou. Abrir o título de novo pergunta se quer retomar dali, e o Jellyfin no computador mostra a mesma posição.

## Formatos e resoluções recomendadas

O MMC foi feito para vídeos em definição padrão. Estas são as resoluções máximas recomendadas:

| Formato | Resolução máxima recomendada | Resultado |
| --- | --- | --- |
| DVD-Video (MPEG-2) | 720x576 (PAL), 720x480 (NTSC) | Perfeito |
| Video CD (MPEG-1) | 352x288 (PAL), 352x240 (NTSC) | Perfeito |
| Super Video CD (MPEG-2) | 480x576 (PAL), 480x480 (NTSC) | Perfeito |
| DivX, Xvid (MPEG-4) | 720x576 | Fluido |
| MP4, MKV em H.264 de 8 bits | 1280x720 | Fluido |
| MP4, MKV em H.264 progressivo de 8 bits | 1920x1080 (até 2048x1088), com o acelerador no FPGA: a partir da 3.6 também 720p, 810p e filmes como 1728x720 | Fluido |
| Música | Qualquer | Perfeito |

**Vídeos acima de 720p que não sejam H.264 progressivo de 8 bits (até 2048x1088), H.264 de 10 bits (Hi10p) e HEVC/H.265 não são recomendados.** Eles tocam, com o áudio fluido, mas o MiSTer não consegue mostrar todos os quadros e a imagem trava. Medido em um MiSTer de verdade:

| Vídeo | Quadros não exibidos |
| --- | --- |
| DVD (MPEG-2 720x576) | menos de 1% |
| H.264 8 bits 1280x720 | 0,1% com o acelerador da 3.6 (One Piece Episódio 938); sem ele, 0,1% em resolução total na 2.7 (1,4–2,5% em versões anteriores, 10% antes de o FPGA converter as cores) |
| H.264 8 bits 1728x720 (2,40:1) | 0,0% com o acelerador da 3.6 (Tears of Steel; 29,6% antes) |
| H.264 8 bits 1440x810 | 0,0% com o acelerador da 3.6 (cerca de 1,4% sem ele, era cerca de 65% até a 2.5) |
| H.264 8 bits 1920x1080 | 0% em trechos sem saltos com o acelerador da 3.0 (cerca de 14% na 2.8, One Piece) |
| H.264 10 bits (Hi10p) 1280x720 | cerca de 78% (medido com a versão 1.0) |

Com um vídeo H.264 720p o ARM precisa de cerca de 30 ms para decodificar um quadro, dos 41,7 ms disponíveis a 24 quadros por segundo. Por isso a conversão de cores, que levava outros 16 ms, passou para o FPGA: o ARM agora copia o quadro em 5,5 ms.

O limite está no hardware, dos dois lados:

- **ARM:** toda a decodificação roda no ARM Cortex-A9 de 800 MHz do DE10-Nano, que não tem decodificador de vídeo em hardware. É suficiente para DVDs e DivX, não para H.264 de alta definição.
- **FPGA:** não há espaço para um decodificador H.264 completo, e não existe um livre adequado ao MiSTer. A partir da 3.0 ele reconstrói os quadros dos vídeos H.264 1080p enquanto o ARM lê o vídeo; fora isso cuida da saída de vídeo (conversão de cores, redimensionamento para o HDMI e o sinal de 15 kHz).

Em um CRT, a alta definição não traz nada de qualquer forma: a imagem volta para 480 ou 576 linhas.

Para ver um vídeo em HD, converta-o para a resolução de DVD, por exemplo com o HandBrake: codificador H.264, perfil High, 8 bits, ou Xvid. Evite H.264 de 10 bits (Hi10p) e HEVC/H.265.

## Saída de vídeo: HDMI e CRT de 15 kHz

- **HDMI (TV LCD):** o scaler do FPGA amplia o vídeo para a resolução definida com `video_mode` no `MiSTer.ini`, com o formato certo (4:3, 16:9, 2,35:1 com faixas pretas).
- **VGA de 15 kHz (TV CRT):** o core `menu_mediacenter.rbf` manda o vídeo ao CRT como o seu sinal original. As listas do reprodutor saem a 480i (576i com `menu_pal=1` no `MiSTer.ini`); um DVD sai entrelaçado a 576i (PAL) ou 480i (NTSC), como de um aparelho de DVD, e no modo Auto o CRT muda de frequência sozinho; um filme 16:9 aparece com faixas pretas em cima e embaixo (letterbox).

O MMC não precisa forçar nada: HDMI e CRT funcionam com as configurações normais do MiSTer. A parte geral `[MiSTer]` do `MiSTer.ini` só precisa que o scaler não seja mandado para a VGA:

```ini
[MiSTer]
vga_scaler=0          ; a VGA leva o sinal do core, não o do scaler
forced_scandoubler=0  ; o CRT recebe 15 kHz
composite_sync=1      ; só com cabo SCART (sincronismo composto)
video_mode=0          ; resolução do HDMI, por exemplo 1280x720
```

Para um CRT ligado por **S-Video** ou **vídeo composto** (com o core Y/C deste fork, veja [Sobre este fork](#sobre-este-fork)), acrescente também `vga_mode=svideo` (ou `vga_mode=cvbs`) e `ntsc_mode=0` (0 NTSC, 1 PAL-60, 2 PAL-M).

**Não** coloque `vga_scaler=1`, `video_mode`, `direct_video` ou outras alterações do scaler na seção `[menu]`: elas valem só para o menu, onde o MMC roda, e substituem as configurações gerais. Com `vga_scaler=1` e um `video_mode` de 240 linhas, por exemplo, o CRT recebe a imagem do scaler, estreita e cortada nos lados.

> ⚠️ **Com `direct_video=1` o MMC não usa a sua própria saída para CRT.** O `direct_video=1` é para conversores HDMI→VGA e scalers externos (por exemplo o RetroTINK). Com ele, enquanto o MMC roda, o MiSTer manda para a VGA a imagem do seu scaler: o Ajuste CRT não tem efeito e a lista pode parecer ampliada ou cortada. Para usar o MMC em um CRT de 15 kHz ligado à saída analógica DB-15, mantenha `direct_video=0`. Se você precisa de `direct_video=1`, ajuste a imagem pelos controles da TV e deixe o Ajuste CRT em 0 e o modo de 15 kHz em Auto.

Testado por rgm em uma TV Sony Trinitron com cabo SCART RGB: DVD e DivX centralizados e inteiros, entrelaçados a 576i; ao mesmo tempo o HDMI a 720p correto.

### Ajuste CRT (geometria)

Se a geometria do CRT estiver errada, a imagem pode ser estreitada, alargada e movida sem mexer nos trimpots da TV. Abra o script **Mister_Media_Center** e escolha a última entrada, **Ajuste CRT (tamanho e posição)**. Aparece uma imagem de teste com uma borda vermelha: ajuste **Largura**, **Pos. horizontal**, **Altura** e **Pos. vertical** até a borda tocar os lados da tela.

| Botão | O que faz |
| --- | --- |
| ▲ ▼ | Escolhe a entrada |
| ◄ ► | Muda o valor em um passo (L / R em quatro passos) |
| A | Salva no `mediacenter.ini` e sai |
| B | Sai sem salvar |
| Y | Zera tudo |

Os ajustes valem para o vídeo do reprodutor na saída de 15 kHz; o HDMI não muda. O core do menu redesenha a imagem no novo retângulo sem mudar o sincronismo, então o CRT nunca perde a sincronia e as cores continuam as originais. Este recurso foi possível graças ao trabalho de Umberto Parisi (rmonic79), do Beceri Videoludici: ele vem do seu [MiSTer CRT Adjust](https://github.com/rmonic79/MiSTer-CRT-Adjust), adaptado ao jeito como o MMC desenha a imagem. Siga o canal deles no YouTube, [I Beceri Videoludici](https://youtube.com/@rmonic79_ibecerivideoludici).

A mesma tela tem quatro entradas tratadas pelo core do FPGA do menu:

| Entrada | Valores |
| --- | --- |
| **Modo 15 kHz** | **Auto** (576i para DVDs PAL e vídeos a 25/50 fps, 480i para DVDs NTSC e vídeos a 23,976/29,97/59,94 fps; listas em 480i ou 576i conforme o `menu_pal`), ou fixos **576i PAL**, **288p PAL**, **480i NTSC**, **240p NTSC** |
| **Filtro de cintilação** | **Auto** (ligado para listas entrelaçadas, desligado para vídeo e a 288p/240p), **Desligado**, **Ligado** |
| **Formato** | **Auto** (o que o disco ou o arquivo declara), **Completo** (esticado, sem faixas), **4:3**, **16:9**, **Anamórfico 2,35:1**, **Cinema 1,85:1**; vale também para o HDMI. Também pode ser mudado durante o filme com **Start** |
| **Pan & scan** | Só CRT: a imagem preenche a altura e os lados são cortados |

O filtro mistura cada linha com a de baixo: textos brancos finos não piscam mais na saída entrelaçada. Em Auto ele fica desligado para vídeo porque o reprodutor já suaviza os comandos e as legendas, e o filme continua nítido.

Abaixo das entradas, **Medida** mostra o modo que o Main realmente mede na saída do core (por exemplo `720x576i 15.63 kHz 50.0 Hz`). A mesma linha, com o modo esperado, também vai para `/tmp/mediacenter.log`.

As listas e a tela do Ajuste CRT usam uma imagem de 720 pixels de largura com as linhas do modo escolhido: 480 em Auto (576 com `menu_pal=1`), ou 576, 288, 480 ou 240, com o texto nos 640 pixels do meio. O CRT a mostra pixel a pixel e o texto fica inteiro; o HDMI a amplia. Com `MC_MENU_HD=1` no `mediacenter.ini` as listas voltam a 1280x720 como na versão 2.1.

## Testado em um MiSTer de verdade

Testes feitos por rgm em um MiSTer DE10-Nano com um drive USB Pioneer BDR-TD05, saída HDMI a 1280x720, até 20 de outubro de 2026; CRT Sony Trinitron por SCART RGB.

| Teste | Resultado |
| --- | --- |
| DVD PAL original protegido (Star Wars Episódio III) | Fluido. Menus, capítulos, faixas de áudio, legendas, avançar e voltar rápido funcionam |
| DVD com três faixas de áudio (inglês 5.1, italiano, comentário estéreo) | 4289 quadros, 2 pulados. Som sincronizado com os lábios; troca de faixa durante o filme sem travar |
| Video CDs | Perfeitos, começam sozinhos quando o disco é inserido |
| Super Video CD (imagem `.bin` + `.cue` do cartão SD) | O menu e as três entradas de teste funcionam |
| DVD-R de dados com arquivos DivX e MKV | A lista de arquivos abre sozinha, vídeo em tela cheia |
| MP4 H.264 720p (anime, 23,976 quadros por segundo) | Fluido, 1,4–2,5% de quadros não exibidos, som sincronizado, cores corretas com a conversão no FPGA |
| MKV H.264 1440x810, versão 2.6 | Inteiro e fluido, som e imagem perfeitos: 3763 quadros, 44 não exibidos (1,4%; 63,8% com a 2.5) |
| DVD em um CRT (VGA de 15 kHz, SCART RGB), versão 2.1 | Imagem centralizada e inteira, 576i; menu do DVD e filme corretos |
| DivX 576x432 no HDMI 720p e em um CRT, versão 2.1 | Inteiro nas duas saídas (antes da 2.1 ficava cortado à direita no HDMI) |
| Main oficial mais recente (16 de outubro de 2026) como `/media/fat/MiSTer`, versão 2.1 | Tudo funciona, sem problemas |
| DVD PAL protegido no CRT a 576i 50 Hz, versão 2.5 | Fluido: 3709 quadros, 3 descartados; saltos de capítulo sem problemas |
| Menus de DVD no CRT, versão 2.5 | Menus e seleção de capítulos fluidos, texto completo na hora |
| Troca de faixa de áudio no CRT, versão 2.5 | Do 5.1 para o comentário em 2 canais e de volta sem travar |
| DVD iniciado pelo script mediacenter, versão 2.5 | Tão fluido quanto com o disco inserido |
| Volta ao menu depois de um jogo, no CRT, versão 2.5 | O CRT mostra o menu do MMC na hora |
| Ajuste CRT, versão 2.5 | Largura, posições, altura, modo e filtro funcionam; mede 480i 60 Hz nas listas e 576i 50 Hz com DVDs PAL |
| DVD PAL protegido com propagandas depois da escolha do idioma (Shrek 2), versão 2.6 | Propagandas com imagem, som e legendas; depois menu e filme. 1775 quadros, 2 descartados |
| Comandos do reprodutor em um CRT com o Ajuste CRT, versão 2.7 | Star Wars e Shrek 2: menus e comandos dentro da borda vermelha, vídeo com 720 pixels inteiros |
| DVD PAL em YUV no CRT e no HDMI, versão 2.7 | Star Wars Episódio III: 4454 quadros, nenhum descartado; menus, legendas e cores corretos |
| MP4 H.264 720p em resolução total, versão 2.7 | 1280x720 no HDMI, 480i no CRT em Auto: 9528 quadros, só um não exibido (0,1%); texto perfeito no CRT |
| DVD depois de um vídeo 720p, versão 2.7 | De volta a 720x576: 4752 quadros, um descartado |
| Jogo de PSX com o Main Physical Disc, depois o script mediacenter, versão 2.6 | O script coloca o Main do MMC de volta; no segundo início o CRT mostra o reprodutor |
| Convivência com o Main Physical Disc | DVDs e Video CDs com o MMC; um jogo de PSX PAL com LibCrypt (The Legend of Dragoon) começa sozinho e funciona com o Main Physical Disc |

Os testes da 3.0 (1080p com o acelerador) estão em [Novidades da versão 3.0](#novidades-da-versão-30).

Ainda falta testar: Super Video CD lido de um disco gravado.

## Instalação

### 1. Baixar os arquivos

Na página [Releases](../../releases) baixe o `MiSTer_MediaCenter.zip` e extraia-o na raiz do cartão SD (`/media/fat`). As pastas do zip já correspondem à organização do cartão SD. O zip traz tudo o que o MMC precisa: o Main, o reprodutor, o script, o arquivo MGL para a lista de cores, o core do menu, a biblioteca para DVDs protegidos e o `MMC_MiSTer_ini.txt` com as linhas para o `MiSTer.ini`. O Main Physical Disc, para os jogos, é baixado do seu próprio projeto. Atualize sempre tudo junto, porque a conversão de cores no FPGA precisa do Main e do core da mesma versão. Reinicie o MiSTer depois de copiar o Main ou o core.

#### Instalar ou atualizar com o script

O `Update_Mister_Media_Center.sh` baixa a versão mais recente do GitHub. Em um MiSTer sem MMC ele instala tudo; se o MMC já estiver lá, troca só os arquivos que mudaram. Coloque-o em `/media/fat/Scripts` e inicie-o pelo menu Scripts; ele não precisa que você aperte nenhum botão. Ele verifica o download (tamanho, o sha256 informado pelo GitHub e um teste do zip) e guarda os arquivos antigos em `/media/fat/linux/mmc_backup`. Se o Main ou o core mudaram, ele pede para reiniciar. Ele nunca altera o `MiSTer.ini` nem o `mediacenter.ini`; se o `MiSTer.ini` não tem `main=MiSTer_MediaCenter` na seção `[menu]`, ele lembra você de copiar as linhas do `MMC_MiSTer_ini.txt`. Ele usa o `curl`, o `unzip` e os certificados https que já estão no Linux do MiSTer, nunca conexões inseguras. A partir da 4.6.1 o script está no zip, na pasta `Scripts`: se você extraiu o zip da 4.6.1 ou de uma versão posterior, ele está no menu Scripts. Se ainda não o tiver, baixe-o uma vez por ssh, ou copie-o do seu computador para a pasta `Scripts` do cartão SD:

```
cd /media/fat/Scripts && curl -sSfL --cacert /etc/ssl/certs/cacert.pem -O https://raw.githubusercontent.com/lucasborin9/MiSTer_MediaCenter/main/Scripts/Update_Mister_Media_Center.sh
```

Observação: este comando e o script baixam este fork, não o projeto original (veja [Sobre este fork](#sobre-este-fork)).

**Primeira instalação com o script**, em um MiSTer sem MMC:

1. Coloque o script em `/media/fat/Scripts`, com o comando acima ou copiando-o do seu computador.
2. Inicie **Update_Mister_Media_Center** pelo menu **Scripts**. O script baixa o zip, verifica-o e copia cada arquivo para o seu lugar; no fim mostra o que fez.
3. Copie as linhas de `/media/fat/MMC_MiSTer_ini.txt` para `/media/fat/MiSTer.ini` (veja o passo 3). O script lembra você enquanto a seção `[menu]` não tiver `main=MiSTer_MediaCenter`.
4. Reinicie o MiSTer.

**Atualizar com o script:** inicie **Update_Mister_Media_Center** pelo menu Scripts quando sair uma nova versão. Se você já tem a mais recente, o script avisa e não muda nada. Se ele troca o Main ou o core do menu, no fim pede para reiniciar o MiSTer. Se algo der errado (sem rede, arquivo baixado incorreto, cartão SD cheio) ele para antes de mudar qualquer arquivo e avisa na tela. O log do que ele fez fica em `/tmp/Update_Mister_Media_Center.log`, e os arquivos trocados ficam em `/media/fat/linux/mmc_backup` até a próxima atualização.

#### Atualizar extraindo o zip

**Atualizar da 4.6.2 para a 4.6.3:** com o script, ou extraia o zip da 4.6.3 por cima dos arquivos antigos. O Main muda: depois reinicie o MiSTer.

**Atualizar da 4.6.1 para a 4.6.2:** com o script, ou extraia o zip da 4.6.2 por cima dos arquivos antigos. O core do menu muda: depois reinicie o MiSTer.

**Atualizar da 4.6 para a 4.6.1:** com o script, ou extraia o zip da 4.6.1 por cima dos arquivos antigos. Depois reinicie o MiSTer.

**Atualizar da 4.5 para a 4.6:** extraia o zip da 4.6 por cima dos arquivos antigos. O Main e o core são os mesmos da 4.5. Depois reinicie o MiSTer.

**Atualizar da 4.0 para a 4.5:** extraia o zip da 4.5 por cima dos arquivos antigos, apague o script antigo `/media/fat/Scripts/mediacenter.sh` (agora se chama `Mister_Media_Center.sh`) e reinicie o MiSTer.

**Atualizar da 2.8 para a 3.0:** extraia o zip da 3.0 por cima dos arquivos antigos e reinicie o MiSTer. O reprodutor `mediacenter` e o core `menu_mediacenter.rbf` da 3.0 precisam ir juntos: o acelerador de 1080p está no core, e com um core antigo o reprodutor usa o decodificador normal como na 2.8. O `MiSTer.ini` e o `mediacenter.ini` ficam como estão.

A versão mais recente está na página [Actions](../../actions). Abra a execução mais recente que deu certo (marca verde) de **Build MiSTer MediaCenter** e baixe `MiSTer_MediaCenter` e `mediacenter_arm`. O core do menu está na execução **Build MediaCenter menu core**, arquivo `mediacenter_rbf`.

Instale também, à parte, o Main [MiSTer Physical Disc](https://github.com/Anime0t4ku/Main_MiSTer_Physical_Disc/releases) se quiser jogar com discos de jogos originais.

### 2. Conferir onde estão os arquivos

| Arquivo | Local no cartão SD |
| --- | --- |
| `MiSTer_MediaCenter` | `/media/fat/MiSTer_MediaCenter` |
| `mediacenter` | `/media/fat/linux/mediacenter` |
| `Mister_Media_Center.sh` | `/media/fat/Scripts/Mister_Media_Center.sh` |
| `Update_Mister_Media_Center.sh` | `/media/fat/Scripts/Update_Mister_Media_Center.sh` |
| `Mister_Media_Center.mgl` | `/media/fat/_Utility/Mister_Media_Center.mgl` |
| `menu_mediacenter.rbf` | `/media/fat/linux/menu_mediacenter.rbf` |
| `menu_mediacenter_yc.rbf` (opcional, CRTs em S-Video/composto: veja [Sobre este fork](#sobre-este-fork)) | `/media/fat/linux/menu_mediacenter_yc.rbf` |
| `MiSTer_Physical-CD` (Main Physical Disc) | `/media/fat/MiSTer_Physical-CD` |

O Main original (`/media/fat/MiSTer`) não é alterado.

DVDs protegidos precisam da biblioteca `libdvdcss.so.2` em `/media/fat/dvdcss/`. O zip já a inclui: é a [libdvdcss do VideoLAN](https://www.videolan.org/developers/libdvdcss.html) (licença GPL) para ARM, a mesma testada no MiSTer com DVDs protegidos. É o mesmo local usado pelo [MiSTer_DVD](https://github.com/owenb321/MiSTer_DVD) e pelo seu script `install_dvdcss`. Em alguns países a lei proíbe contornar a proteção contra cópia dos DVDs: verifique as regras onde você mora. Sem esse arquivo só tocam os DVDs não protegidos.

### 3. Editar `/media/fat/MiSTer.ini`

Acrescente estas linhas, ou corrija-as se já estiverem lá:

```ini
[menu]
main=MiSTer_MediaCenter
PHYSICAL_DISC_BOOT=1

[A0CD-*]
main=MiSTer_Physical-CD
```

> ⚠️ **Não coloque `main=MiSTer_MediaCenter` na seção `[MiSTer]` no começo do arquivo: ele vai só em `[menu]`.**

- **`[menu]`** usa o MiSTer MediaCenter no menu do MiSTer, que é onde os discos são reconhecidos.
- **`[A0CD-*]`** usa o Main Physical Disc dentro dos `_Physical Disc Cores` (PSX, Saturn, Mega CD…). Sem esta linha os jogos iniciam mas o disco não é lido, e aparece um aviso na tela. Se o arquivo do Main Physical Disc no seu cartão SD tem outro nome, use esse nome.
- **Cada seção aceita uma única linha `main=`:** se houver duas, só a última vale. Não coloque os dois Mains na mesma seção.
- **`PHYSICAL_DISC_BOOT=1`** é opcional: ao ligar, inicia o disco que já está no drive, como um console ligado com um disco dentro.
- As opções do Main Physical Disc, como `MEGACD_SUBCODE_LOG` e `MEGACD_CDDA_PACED`, vão na seção `[A0CD-*]`.
- HDMI e CRT não precisam de linhas em `[menu]`: veja [Saída de vídeo](#saída-de-vídeo-hdmi-e-crt-de-15-khz) para as configurações gerais.

Outras configurações opcionais, na seção `[menu]`:

| Configuração | Valores | Efeito |
| --- | --- | --- |
| `DVD=` | `MEDIACENTER`, `HYBRID`, `FPGA` | Escolhe o que abre os DVD-Video. Quando falta, usa o `mediacenter`; se o `mediacenter` não está instalado, abre o core [MiSTer_DVD](https://github.com/owenb321/MiSTer_DVD) |
| `AUDIOCD=` | `MEDIACENTER`, `PSX`, `A0CD-Saturn`, `A0CD-MegaCD`, `MISTERHIFI`, … | Escolhe o programa ou core para os CDs de áudio. Quando falta, usa o `mediacenter`; se o `mediacenter` não está instalado, o core do PSX. Com `A0CD-MegaCD`, os discos de karaokê CD+G aparecem no Mega CD |
| `PHYSICAL_DISC_MGL=` | `0`, `1` | `0` desliga a detecção automática de discos |

Reinicie o MiSTer depois das mudanças.

### 4. Configurações do reprodutor (opcional)

O reprodutor lê as suas configurações do arquivo de texto `/media/fat/linux/mediacenter.ini`, uma por linha. O arquivo não é obrigatório: crie-o só se quiser mudar alguma coisa. As configurações mais comuns (idioma, atraso do áudio, entrelaçado) também podem ser escolhidas na página **Configurações** da lista de origens, que escreve o arquivo sozinha.

```ini
# menu em português do Brasil
MC_LANG=pt
# atrasar o som em 50 milissegundos
MC_AV_OFFSET=0.05
```

Com um CRT ligado recomendamos esta configuração: `MC_FIELDS=1` deixa os DVDs entrelaçados como são, e a tela do Ajuste CRT escreve as linhas `MC_CRT_` sozinha (estes são os valores do rgm, cada um terá os seus).

```ini
# DVDs entrelaçados: campos inteiros no CRT, misturados pelo scaler no HDMI
MC_FIELDS=1
# escritas pelo Ajuste CRT (sem linha MC_CRT_MODE = modo Auto)
MC_CRT_HSIZE=-3
MC_CRT_HPOS=-1
MC_CRT_VSIZE=-8
MC_CRT_VPOS=2
```

| Configuração | Efeito |
| --- | --- |
| `MC_AV_OFFSET=0.05` | Atrasa o som (valor positivo) ou o adianta (negativo), em segundos. Útil com TVs que atrasam a imagem |
| `MC_CRT_HSIZE`, `MC_CRT_HPOS`, `MC_CRT_VSIZE`, `MC_CRT_VPOS`, `MC_CRT_MODE`, `MC_CRT_FILTER`, `MC_CRT_ASPECT`, `MC_CRT_PANSCAN` | As configurações do [Ajuste CRT](#ajuste-crt-geometria), escritas pela sua tela |
| `MC_FIELDS=1` | DVDs e vídeos entrelaçados: o reprodutor não mistura os dois campos. O CRT os recebe inteiros, como de um aparelho de DVD de verdade (mais nítido e mais fluido em movimento); no HDMI o scaler do Main os mistura, sem efeito pente. Recomendado com um CRT. Sem esta linha o reprodutor mistura as linhas para as duas saídas |
| `MC_NOYUV=1` | Faz o ARM converter as cores em vez do FPGA |
| `MC_NOACC=1` | Desliga o acelerador H.264: vídeos 720p, 810p e 1080p são decodificados pelo ARM (1080p como na 2.8) |
| `MC_NOBOOTWAIT=1` | Logo depois de ligar, o vídeo começa sem esperar o fim da inicialização do MiSTer |
| `MC_NOPRIO=1` | O vídeo não vem antes dos outros programas |
| `MC_NOPAUSE=1` | O MiSTer Remote não é pausado durante o vídeo |
| `MC_VCD_OLD=1` | Video CDs do drive com o reprodutor de Video CD antigo, como na 2.8 (faixas nos lados no CRT) |
| `MC_NOZC=1` | Vídeos 1080p sem o acelerador: o ARM copia o quadro em vez do core do menu (zero-copy desligado) |
| `MC_MENU_HD=1` | Listas a 1280x720 como na versão 2.1, em vez de desenhadas para o CRT |
| `MC_DIAG=0` | Desliga as linhas de diagnóstico `mediacenter: diag` no log |
| `MC_SPLASH=0` | Desliga a imagem do MMC quando o MMC começa pelo script ou pelo arquivo MGL |
| `MC_LANG=pt` | Idioma dos textos do MMC. Sem esta linha: inglês. `pt` português do Brasil, `it` italiano, `es` espanhol, `fr` francês, `de` alemão, `ja` japonês, `zh` chinês simplificado |
| `MC_AUDIO_LANG=pt` | Idioma de áudio preferido para DVDs e arquivos: `it`, `en`, `fr`, `de`, `es`, `ja`, `pt`. Sem esta linha os DVDs usam o inglês, quando o disco o tem |
| `MC_SUB_LANG=pt` | Idioma de legendas preferido para DVDs e arquivos (os mesmos códigos), `off` para desligá-las |
| `MC_PAD_LAYOUT=switch` | Layout do controle: A e B, X e Y trocam de lugar (Switch, 8BitDo). Sem esta linha: layout Xbox. Também escolhido nas Configurações, e lido pelo Main |
| `MC_JELLYFIN=http://192.168.0.10:8096` | Endereço do servidor Jellyfin, quando o MMC não o encontra sozinho. `MC_JELLYFIN=0` tira a entrada Jellyfin |
| `MC_JELLYFIN_USER=nome`, `MC_JELLYFIN_PASS=senha` | Entrar no Jellyfin com usuário e senha em vez do código Quick Connect |

As mesmas configurações também podem ser passadas como variáveis de ambiente, como as variáveis de teste abaixo.

## Controles

Use o controle, com os botões do menu do MiSTer. Os nomes são os de um controle Xbox. Com **Layout do controle: Switch** nas Configurações (`MC_PAD_LAYOUT=switch`), A e B trocam de lugar, e X e Y também: o botão marcado A de um controle Switch ou 8BitDo confirma. O teclado e o controle remoto da TV (HDMI-CEC) não mudam.

| Botão | Na lista de arquivos | Durante a reprodução |
| --- | --- | --- |
| A | Abre | Reproduz / pausa |
| Start | | Reproduz / pausa |
| B | Volta | Controles na tela: esconde-os; senão pergunta se volta para a lista (A confirma). Em um menu de DVD, volta ao filme. Nos Video CDs, volta ao primeiro menu |
| X | Sai do MMC (confirme com A) | Volta para a lista (confirme com A) |
| Y | | Próxima legenda; em DVDs, Video CDs e Super Video CDs: menu do disco |
| Select | | Caixa com Formato, Atraso do áudio e Entrelaçado; com música, o protetor de tela |
| ◄ ► | Página anterior/seguinte | Capítulo anterior/seguinte; sem capítulos salta 60 segundos; na música troca de faixa |
| ▲ | Para cima | Próxima faixa de áudio, ou o canal (estéreo, esquerdo, direito) |
| ▼ | Para baixo | Próxima legenda (desligada, depois cada uma); sem legendas, o canal |
| L / R | | Voltar / avançar rápido |
| L2 / R2 (ZL / ZR) | | Arquivo anterior / seguinte da pasta (ou da lista do Jellyfin) |

Quando um vídeo termina, começa o vídeo seguinte da mesma pasta (como a música já fazia), até o último; depois a lista volta. O Jellyfin faz o mesmo com os episódios de uma lista, exceto em Continuar assistindo. Sair do MMC (X nas listas, B na lista de fontes) pede confirmação.

L2 / R2 são lidos direto do controle (controles Switch, 8BitDo e PlayStation os informam como botões), porque o mapeamento do menu do MiSTer não tem L2 / R2. Os gatilhos analógicos dos controles Xbox não são lidos.

Em um menu de DVD o direcional escolhe o botão, **A** ou **Start** o confirma e **Y** ou **B** voltam ao filme. Em um menu de Video CD ou Super Video CD ▲▼ escolhem a entrada, **A** a inicia e **Start** abre a padrão.

## Copiar discos para CD-R

Copiar jogos para arquivos CHD e gravá-los de volta em CD-R, mantendo o subcanal Q e a proteção LibCrypt do PSX, não é tarefa do MMC. O [MiSTer-Disc-Tools](https://github.com/bonna79/MiSTer-Disc-Tools) faz isso: é um programa separado, instalado à parte. As imagens CHD com subcanal são jogadas com o Main Physical Disc.

## Relatar um problema

O seu retorno é muito valioso: experimente o MMC com os seus discos e TVs e escreva, mesmo quando tudo funciona. Se houver problemas, mande os logs.

Abra um relato na página [Issues](../../issues) e anexe:

1. o que você fez e o que aconteceu: disco ou arquivo, título, região (PAL ou NTSC);
2. **fotos ou um vídeo da tela**, que ajudam muito;
3. os arquivos `/tmp/mediacenter.log`, `/tmp/mediacenter_main.log` e `/tmp/mediacenter_crt`, copiados antes de desligar o MiSTer, porque o `/tmp` é apagado a cada reinício;
4. a saída de vídeo (HDMI ou VGA de 15 kHz) e as linhas do `MiSTer.ini` que você mudou.

## Para desenvolvedores

### Variáveis de teste

| Variável | Efeito |
| --- | --- |
| `MC_ARMSCALE=1` | Redimensiona a imagem no ARM em vez do scaler do FPGA |
| `MC_NOVSYNC=1` | Desenha sem esperar o sincronismo vertical |
| `MC_SLOWDRAW=1` | Desenha os quadros do jeito antigo, linha por linha |
| `MC_DEBUG=1` | Registra os eventos de navegação do DVD |
| `MC_FULLQUALITY=1` | Desliga o modo leve para vídeos H.264/HEVC de alta definição (sem deblocking, acima de 720 linhas metade das linhas ampliadas pelo scaler do FPGA e, acima de 30 fps, só os quadros de referência) |
| `MC_ACC_RING=so` | Acelerador: o anel de comandos em uma área de memória fixa em vez das páginas do reprodutor (para comparar tempos) |
| `MC_NODEBLOCK=1` | Acelerador: o FPGA não aplica o filtro de deblocking, como na 3.0 (para comparações) |
| `MC_NOCABAC=1` | Acelerador: o ARM lê o CABAC como na 3.6, em vez do FPGA (para comparações) |
| `MC_NOCOREOSD=1` | Acelerador: o ARM mistura os comandos do reprodutor sobre a imagem em vez do core (para comparações) |
| `MC_ACC_COPY=1` | Acelerador: cada quadro é copiado para o anel de comandos, como antes, em vez de ser escrito direto nele (para comparar tempos) |
| `MC_TEST=...` | Roda sem tela nem controle: teclas simuladas, quadros salvos em `/tmp/mc_<segundos>.ppm`. Com um arquivo `.cue` toca uma imagem de Super Video CD como se estivesse no drive |

Para medir a velocidade de decodificação use `/media/fat/linux/mediacenter --bench <arquivo>` ou `--bench /dev/sr0`. Ele analisa no máximo o primeiro minuto do arquivo (Ctrl+C para antes). Se o resultado passa de 100% do tempo real, o arquivo pode ser reproduzido.

Durante a reprodução o `mediacenter` ajusta o framebuffer do Linux ao tamanho da imagem com o comando `fb_cmd3`, que só existe neste Main. O scaler então a amplia para a tela com o formato certo. Imagens mais largas que a tela são estreitadas no ARM, porque o scaler só consegue ampliar. Com outro Main a imagem é redimensionada no ARM.

### Compilação

O workflow `.github/workflows/build.yml` compila o Main e o reprodutor a cada push com o GCC ARM 10.2 (`arm-none-linux-gnueabihf`). Um commit com `[release]` na mensagem, ou uma tag `v*`, publica uma release com o zip; o número da versão está no arquivo `VERSION`. O workflow `.github/workflows/fpga.yml` compila o core do menu (`fpga/menu`) com o Quartus 17.0. A variante Y/C é a revisão `menu_yc` do mesmo projeto (`fpga/menu/menu_yc.qsf`, `quartus_sh --flow compile menu -c menu_yc`); o `.github/workflows/fpga_yc.yml` a compila com 16 seeds do fitter para escolher uma que cumpra os tempos.

Localmente, `make` compila o Main. O `mediacenter` precisa do FFmpeg 6.1.2, libdvdread 6.1.3, libdvdnav 6.1.1 e libxmp 4.6.3, compilados estaticamente para o ARM:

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

## Agradecimentos

- **Umberto Parisi** (rmonic79), do **Beceri Videoludici**: o Ajuste CRT foi possível graças ao seu trabalho no [MiSTer CRT Adjust](https://github.com/rmonic79/MiSTer-CRT-Adjust). Obrigado a ele, e recomendo seguir o canal deles no YouTube: [I Beceri Videoludici](https://youtube.com/@rmonic79_ibecerivideoludici).
- **Max Riptide**, pelos muitos testes e sugestões.
- **mad4gith**, pelas ideias sugeridas para melhorar o MMC.
- **FDA**, pelo suporte técnico e pela ajuda para fechar os tempos na seed 12 do core do FPGA.

## Origem e licença

O MiSTer MediaCenter deriva do [Main_MiSTer](https://github.com/MiSTer-devel/Main_MiSTer), do core do menu do MiSTer e do suporte a discos físicos Physical Disc do Anime0t4ku. Ele usa FFmpeg, libdvdread, libdvdnav e libxmp. Os caracteres japoneses e chineses dos menus são desenhados a partir da fonte Noto Sans CJK (SIL Open Font License 1.1). É distribuído sob a licença GPL-3.0, como os projetos dos quais deriva: veja [LICENSE](LICENSE) e [NOTICE](NOTICE).
