# MiSTer MediaCenter (MMC)

[English](README.md) · **Italiano** · [Português (Brasil)](README_PT.md)

<p align="center"><img src="docs/mmc.png" alt="MiSTer Media Center: DVD, MP3, DivX, Video CD, Super Video CD, CD Audio, H.264 1080p, Jellyfin" width="720"></p>

MiSTer MediaCenter trasforma la MiSTer FPGA (DE10-Nano) in un lettore per DVD, Video CD, Super Video CD, file video, musica e un server Jellyfin. È pensato per i video a definizione standard sui **televisori CRT a 15 kHz** (576i/480i, come da un vero lettore DVD) e sui televisori LCD in HDMI, entrambi insieme.

> Il codice e la documentazione sono stati scritti con l'aiuto di Claude, l'intelligenza artificiale di Anthropic, e provati su MiSTer vere.

## Perché questo fork

Questo è un fork di [bonna79/MiSTer_MediaCenter](https://github.com/bonna79/MiSTer_MediaCenter) 4.6.3. MMC nasce dal progetto originale; questo fork aggiunge:

- **CRT in S-Video e composito.** Un secondo core del menu, `menu_mediacenter_yc.rbf`, manda l'immagine a 15 kHz in Y/C (S-Video) o composito invece che in SCART RGB. Nell'FPGA non c'è posto per l'acceleratore H.264, il codificatore Y/C e l'uscita VGA dello scaler insieme, quindi questo core toglie l'uscita dello scaler dai pin analogici, che MMC non usa. Il Main sceglie il core da solo da `vga_mode` in `MiSTer.ini`: `svideo` o `cvbs` carica il core Y/C, qualsiasi altro valore quello RGB. Provato su un CRT.
- **Prima l'inglese, più il portoghese brasiliano.** Menu, script e audio/sottotitoli dei DVD sono in inglese in partenza. Italiano, spagnolo, francese, tedesco, giapponese, cinese semplificato e ora portoghese brasiliano si scelgono nelle Impostazioni.
- **Nuovi comandi.** Lettere dei tasti mostrate come su un controller Switch o Xbox; A e Start mettono in play e in pausa; B nasconde i comandi sullo schermo prima di chiedere di uscire; ZL/ZR passano al file precedente o successivo; il video successivo della cartella parte da solo; uscire da MMC chiede conferma. Vedi [Comandi](#comandi).
- **Main sempre aggiornato** al [Main ufficiale del MiSTer](https://github.com/MiSTer-devel/Main_MiSTer). MMC prende il posto del menu del MiSTer, quindi deve seguire le correzioni e gli aggiornamenti dei core del Main ufficiale. Ultimo allineamento: 6 dicembre 2026 (release 20261203 più le correzioni successive).
- **Aggiornamenti da questo fork.** `Update_Mister_Media_Center.sh` scarica le release di questo fork. Finché il fork non pubblica la sua prima release, lo script si ferma con "GitHub non risponde" e non cambia niente.

La storia dettagliata delle versioni originali (dalla 1.0 alla 4.6.3, con i risultati delle prove) è nel [progetto originale](https://github.com/bonna79/MiSTer_MediaCenter).

## Cosa legge

| Disco o file | Come parte | Funzioni |
| --- | --- | --- |
| DVD-Video, anche originali protetti | Da solo quando si inserisce il disco | Menu, capitoli, tracce audio, sottotitoli, avanti/indietro veloce |
| Video CD 1.0–2.0, Super Video CD | Da solo quando si inserisce il disco | Menu PBC, capitoli, tracce audio |
| DVD dati con DivX, MP4, MP3… | Si apre da solo l'elenco dei file | Come i file |
| Video DivX, Xvid, MP4, MKV, MPEG, VOB | Dall'elenco delle sorgenti (SD, USB, rete) | Tracce audio, sottotitoli di testo, capitoli, avanti/indietro veloce |
| `.iso` di DVD e cartelle `VIDEO_TS`, `.bin`/`.cue` di Super Video CD | Dall'elenco delle sorgenti | Come il disco, con i menu |
| MP3, Ogg, Opus, FLAC, WAV, AAC; MOD, XM, S3M, IT e altri moduli tracker | Dall'elenco delle sorgenti | Schermata audio con equalizzatore; una cartella suona come un album |
| CD audio e immagini audio `.bin`/`.cue` | Da soli (salvo diversa scelta con `AUDIOCD=`) | Brani senza pause, nomi da CD-Text |
| Film, serie e musica da [Jellyfin](#jellyfin) | Elenco delle sorgenti → Jellyfin | File originale quando possibile, riprende da dove eri |
| Giochi PSX, Saturn, Mega CD, PC Engine CD… | Da soli, con i `_Physical Disc Cores` | Se ne occupa il Main [Physical Disc](#giochi-mister-physical-disc) |

I CD-R con DivX o MP3 non partono da soli: si aprono dall'elenco delle sorgenti → **Disco nel lettore**.

**Risoluzioni consigliate.** DVD, Video CD e DivX (fino a 720x576) vanno perfetti. H.264 a 8 bit fino a 1280x720 è fluido, e H.264 progressivo a 8 bit da 1024x400 fino a 2048x1088 (720p, 810p, 1080p, film come 1728x720) è fluido grazie all'acceleratore H.264 nell'FPGA. Gli altri video HD, H.264 a 10 bit (Hi10p) e HEVC si sentono bene ma perdono molte immagini: l'ARM non ha un decodificatore video hardware. Convertili a risoluzione DVD o in H.264 a 8 bit (per esempio con HandBrake). Su un CRT, comunque, l'alta definizione non porta niente.

## Installazione

### 1. Copia i file

Scarica `MiSTer_MediaCenter.zip` da [Releases](../../releases) ed estrailo nella cartella principale della SD (`/media/fat`): le sue cartelle corrispondono già a quelle della SD. Aggiorna sempre tutti i file insieme, poi riavvia la MiSTer.

| File | Sulla SD | Cos'è |
| --- | --- | --- |
| `MiSTer_MediaCenter` | `/media/fat/` | Il Main usato nel menu del MiSTer: riconosce i dischi, apre il lettore, avvia i core dei giochi |
| `mediacenter` | `/media/fat/linux/` | Il lettore |
| `menu_mediacenter.rbf` | `/media/fat/linux/` | Core del menu per SCART RGB: uscita a 15 kHz, conversione dei colori, acceleratore H.264 |
| `menu_mediacenter_yc.rbf` | `/media/fat/linux/` | Core del menu per S-Video/composito (usato con `vga_mode=svideo` o `cvbs`) |
| `Mister_Media_Center.sh` | `/media/fat/Scripts/` | Apre MMC da **Scripts** |
| `Update_Mister_Media_Center.sh` | `/media/fat/Scripts/` | Installa o aggiorna MMC da GitHub |
| `Mister_Media_Center.mgl` | `/media/fat/_Utility/` | Apre MMC dall'elenco dei core (cartella **Utility**) |
| `libdvdcss.so.2` | `/media/fat/dvdcss/` | Legge i DVD protetti ([libdvdcss di VideoLAN](https://www.videolan.org/developers/libdvdcss.html)). In alcuni paesi aggirare la protezione è vietato: controlla le leggi del tuo. Senza, si leggono solo i DVD non protetti |
| `MMC_MiSTer_ini.txt` | `/media/fat/` | Le righe da copiare in `MiSTer.ini` (non è un `MiSTer.ini`) |

Il Main ufficiale (`/media/fat/MiSTer`) non viene toccato: gli altri core continuano a usarlo.

**Con lo script di aggiornamento.** `Update_Mister_Media_Center.sh` installa tutto su una MiSTer senza MMC, oppure sostituisce solo i file cambiati. Si lancia da **Scripts**: controlla il file scaricato (dimensione, sha256 di GitHub, test dello zip), tiene i file sostituiti in `/media/fat/linux/mmc_backup`, chiede di riavviare se cambiano il Main o un core, e non tocca mai `MiSTer.ini` né `mediacenter.ini`. Se qualcosa va storto si ferma prima di cambiare qualsiasi cosa; il suo registro è `/tmp/Update_Mister_Media_Center.log`. Per avere lo script la prima volta, copialo in `/media/fat/Scripts` oppure via ssh:

```
cd /media/fat/Scripts && curl -sSfL --cacert /etc/ssl/certs/cacert.pem -O https://raw.githubusercontent.com/lucasborin9/MiSTer_MediaCenter/main/Scripts/Update_Mister_Media_Center.sh
```

Le versioni di sviluppo sono nella pagina [Actions](../../actions): **Build MiSTer MediaCenter** dà `MiSTer_MediaCenter` e `mediacenter_arm`; i core del menu vengono da **Build MediaCenter menu core** (RGB) e **Menu core, Y/C (S-Video) revision** (Y/C).

### 2. Modifica `/media/fat/MiSTer.ini`

```ini
[MiSTer]
vga_scaler=0          ; la VGA porta il segnale a 15 kHz del core, non quello dello scaler
forced_scandoubler=0  ; il CRT riceve i 15 kHz
composite_sync=1      ; solo con i cavi SCART
video_mode=0          ; risoluzione HDMI, per esempio 0 = 1280x720
; CRT in S-Video o composito (core Y/C):
;vga_mode=svideo      ; oppure cvbs
;ntsc_mode=0          ; 0 NTSC, 1 PAL-60, 2 PAL-M

[menu]
main=MiSTer_MediaCenter
PHYSICAL_DISC_BOOT=1  ; facoltativo: all'accensione avvia il disco già nel lettore

[A0CD-*]
main=MiSTer_Physical-CD
```

> ⚠️ `main=MiSTer_MediaCenter` va **solo** in `[menu]`, mai in `[MiSTer]`. Ogni sezione vuole una sola riga `main=`.

> ⚠️ Non mettere `vga_scaler=1`, `video_mode`, `direct_video` o altre opzioni dello scaler in `[menu]`: varrebbero proprio dove gira MMC. **Con `direct_video=1`** (convertitori HDMI→VGA, scaler esterni come RetroTINK) MMC non può usare la sua uscita CRT: sulla VGA arriva l'immagine dello scaler e Regola CRT non ha effetto. Per un CRT a 15 kHz sull'uscita analogica DB-15 lascia `direct_video=0`.

Righe facoltative in `[menu]`:

| Impostazione | Effetto |
| --- | --- |
| `DVD=MEDIACENTER`, `HYBRID` o `FPGA` | Chi apre i DVD-Video (in partenza MMC; il core [MiSTer_DVD](https://github.com/owenb321/MiSTer_DVD) se MMC non è installato) |
| `AUDIOCD=MEDIACENTER`, `PSX`, `A0CD-Saturn`, `A0CD-MegaCD`, `MISTERHIFI`… | Chi suona i CD audio (in partenza MMC). `A0CD-MegaCD` mostra il karaoke CD+G |
| `PHYSICAL_DISC_MGL=0` | Spegne il riconoscimento automatico dei dischi |

Riavvia la MiSTer dopo le modifiche.

### 3. Impostazioni del lettore (facoltative)

Le impostazioni più usate sono nella pagina **Impostazioni** dell'elenco delle sorgenti, che scrive da sola `/media/fat/linux/mediacenter.ini`: lingua del menu, lingua di audio e sottotitoli, ritardo audio, interlacciato, layout del controller e il collegamento a Regola CRT. Puoi anche modificare il file a mano, una riga `CHIAVE=valore` ciascuna; solo le righe che ti servono.

| Impostazione | Effetto |
| --- | --- |
| `MC_LANG=it` | Lingua del menu. Senza: inglese. `it`, `es`, `fr`, `de`, `ja`, `zh`, `pt` |
| `MC_AUDIO_LANG=it`, `MC_SUB_LANG=it` | Lingua preferita di audio e sottotitoli per DVD e file (`it`, `en`, `fr`, `de`, `es`, `ja`, `pt`; `MC_SUB_LANG=off` spegne i sottotitoli) |
| `MC_PAD_LAYOUT=xbox` | Lettere dei tasti sullo schermo come su un controller Xbox (A/B e X/Y scambiate); i tasti restano al loro posto e con la loro funzione. Senza: lettere Switch |
| `MC_AV_OFFSET=0.05` | Sposta il suono più tardi (positivo) o prima (negativo), in secondi |
| `MC_FIELDS=1` | Il video interlacciato arriva al CRT a semiquadri interi, come da un lettore DVD (lo scaler HDMI li fonde). **Consigliato con un CRT** |
| `MC_CRT_HSIZE`, `_HPOS`, `_VSIZE`, `_VPOS`, `_MODE`, `_FILTER`, `_ASPECT`, `_PANSCAN` | Scritti da [Regola CRT](#regola-crt) |
| `MC_JELLYFIN=http://192.168.0.10:8096` | Indirizzo del server Jellyfin, se non lo trova da solo; `MC_JELLYFIN=0` nasconde Jellyfin |
| `MC_JELLYFIN_USER`, `MC_JELLYFIN_PASS` | Accesso a Jellyfin con utente e password invece di Quick Connect |
| `MC_SPLASH=0` | Niente immagine di MMC all'avvio |
| `MC_MENU_HD=1` | Elenchi a 1280x720 invece che disegnati per il CRT |
| `MC_AUDIO_W=720`, `MC_AUDIO_SIMPLE=1` | Schermata audio a tutta larghezza, oppure quella semplice di prima |
| `MC_NOACC=1`, `MC_NOYUV=1`, `MC_NOZC=1` | Spengono l'acceleratore H.264, la conversione dei colori nell'FPGA, o la copia nell'FPGA delle immagini 1080p |
| `MC_NOBOOTWAIT=1`, `MC_NOPRIO=1`, `MC_NOPAUSE=1` | Subito dopo l'accensione parte senza aspettare la fine dell'avvio della MiSTer; il video non ha la precedenza; MiSTer Remote non va in pausa durante il video |
| `MC_VCD_OLD=1` | Video CD con il lettore vecchio |
| `MC_DIAG=0` | Niente righe di diagnosi nel registro |

## Comandi

Si usa il controller con la mappatura del menu del MiSTer, che chiama i tasti per posizione come su un controller Switch: A a destra, B in basso, X in alto, Y a sinistra. I tasti funzionano sempre per posizione: quello a destra conferma, quello in basso torna indietro, quello in alto esce. **Layout controller** cambia solo le lettere mostrate sullo schermo: con **Xbox**, lo stesso tasto a destra appare come B, quello in basso come A, quello in alto come Y e quello a sinistra come X. La tabella usa le lettere Switch. La tastiera e il telecomando della TV (HDMI-CEC) non cambiano.

| Tasto | Negli elenchi | Durante la riproduzione |
| --- | --- | --- |
| A | Apre | Play / pausa |
| Start | | Play / pausa |
| B | Indietro | Comandi sullo schermo: li nasconde; altrimenti chiede se tornare all'elenco (A conferma) |
| X | Esce da MMC (A conferma) | Torna all'elenco (A conferma) |
| Y | | Sottotitoli successivi; nei DVD e Video CD: menu del disco |
| Select | | Riquadro con Formato, Ritardo audio e Interlacciato; con la musica: salvaschermo |
| ◄ ► | Pagina | Capitolo; senza capitoli salta di 60 s; musica: brano |
| ▲ | Su | Traccia audio successiva (o stereo/sinistro/destro) |
| ▼ | Giù | Sottotitoli successivi (spenti, poi ciascuno) |
| L / R | | Indietro / avanti veloce |
| L2 / R2 (ZL / ZR) | | File precedente / successivo della cartella o dell'elenco di Jellyfin |

- **Riproduzione continua:** quando un video finisce parte il video successivo della cartella, fino all'ultimo; le cartelle di musica suonano come album. Jellyfin fa lo stesso con gli episodi di un elenco, tranne in Continua a guardare.
- **ZL/ZR** sono letti direttamente dal controller (Switch, 8BitDo e PlayStation), perché la mappatura del menu del MiSTer non ha L2/R2. I grilletti analogici dei controller Xbox non sono letti.
- **Menu dei DVD:** la croce sceglie il pulsante, A o Start conferma, Y o B tornano al film. **Menu dei Video CD:** ▲▼ scelgono, A avvia, Start apre la voce predefinita; B torna al primo menu.
- **Riquadro Formato (Select):** ▲▼ scelgono la riga, ◄► la cambiano. *Formato*: Auto, 4:3, 16:9, Cinema 1,85:1, Anamorfico 2,35:1, Pieno, Pan & scan. *Ritardo audio*: a passi di 10 ms; il film va in pausa mentre lo cambi, A lo applica e lo salva. *Interlacciato*: Sì/No. Le scelte restano salvate.
- **Sottotitoli:** quelli dei DVD, le tracce di testo negli MKV (SRT, ASS, WebVTT) e negli MP4, e i file `.srt`, `.ass`, `.ssa`, `.vtt` accanto al video (`film.srt`, `film.it.srt`). I sottotitoli a immagini nei file (PGS, VobSub) non sono gestiti.
- **Schermata audio:** onde, tempo ed equalizzatore a 6 bande con volume; Y apre l'equalizzatore (salvato in `/media/fat/linux/mediacenter_eq.cfg`), Select accende il salvaschermo.

## Uscita video e CRT

- **HDMI:** lo scaler dell'FPGA ingrandisce il video a `video_mode`, con la forma giusta e le bande nere.
- **CRT a 15 kHz (VGA/SCART, oppure S-Video/composito con il core Y/C):** il core del menu genera da solo il segnale del CRT, a 13,5 MHz e 720 pixel per riga come un lettore DVD. I DVD PAL e i video a 25/50 fps escono a 576i, i DVD NTSC e i video a 23,976/29,97/59,94 fps a 480i, e gli elenchi a 480i (576i con `menu_pal=1`). L'immagine non si strappa mai e i film 16:9 hanno le bande nere.

### Regola CRT

Elenco delle sorgenti → **Regola CRT (dimensioni e posizione)** adatta l'immagine al tuo CRT senza aprire il televisore. Compare un'immagine di prova con un bordo rosso; regola finché il bordo tocca i lati dello schermo. Vale solo per l'uscita a 15 kHz; la sincronia non cambia mai, quindi il CRT non perde l'aggancio.

| Voce | Valori |
| --- | --- |
| Larghezza, Pos. orizzontale, Altezza, Pos. verticale | ◄► un passo, L/R quattro passi |
| Modo 15 kHz | **Auto** (dal disco o dalla velocità del video), oppure fisso 576i, 288p, 480i, 240p |
| Filtro tremolio | **Auto** (acceso per gli elenchi interlacciati, spento per il video), Spento, Acceso |
| Formato | Auto, Pieno, 4:3, 16:9, Anamorfico 2,35:1, Cinema 1,85:1 (anche in HDMI) |
| Pan & scan | Solo CRT: riempie l'altezza, taglia i lati |

A salva, B esce senza salvare, Y azzera. **Misurata** mostra il modo che esce davvero dal core (anche in `/tmp/mediacenter.log`). Regola CRT viene da [MiSTer CRT Adjust](https://github.com/rmonic79/MiSTer-CRT-Adjust) di Umberto Parisi (rmonic79).

## Jellyfin

MMC si collega a un server [Jellyfin](https://jellyfin.org) ufficiale della rete di casa (per esempio sul Mac o sul PC con i tuoi film e la tua musica): elenco delle sorgenti → **Jellyfin**.

- **Server:** lo trova da solo sulla rete, oppure imposta `MC_JELLYFIN=` in `mediacenter.ini`. Per installarlo segui la [documentazione di Jellyfin](https://jellyfin.org/docs/general/installation/).
- **Primo accesso:** MMC mostra un codice di 6 cifre: in Jellyfin apri **Profilo → Quick Connect** e scrivilo (Quick Connect si accende in **Dashboard → Generale**). Oppure usa `MC_JELLYFIN_USER`/`MC_JELLYFIN_PASS`. La chiave resta in `/media/fat/linux/mediacenter_jellyfin.cfg`: cancellala per scollegare la MiSTer.
- **Cosa arriva:** il file originale quando MMC lo legge (H.264 fino a 1080p a 8 bit, MPEG-2, DivX, VC-1; AC3, DTS, AAC, MP3, FLAC…), con l'acceleratore dell'FPGA come per i file locali. HEVC, AV1, VP9, 10 bit, 4K e TrueHD li converte il server in H.264: 1080p a 8 Mbit/s fino a 25 fps, altrimenti 720p a 6 Mbit/s (al massimo 30 fps). La conversione richiede un computer abbastanza potente.
- **Continua a guardare:** MMC e Jellyfin condividono il punto in cui ti sei fermato.

## Giochi: MiSTer Physical Disc

I dischi dei giochi li legge il Main [MiSTer Physical Disc](https://github.com/Anime0t4ku/Main_MiSTer_Physical_Disc) di Anime0t4ku (`MiSTer_Physical-CD`, da scaricare dal suo progetto in `/media/fat/`). MMC riconosce il disco nel menu e avvia il core giusto dei `_Physical Disc Cores`; la riga `[A0CD-*]` di `MiSTer.ini` passa quel core al Main Physical Disc (subcanale Q, LibCrypt della PSX, CD+G del Mega CD, immagini CHD). La MiSTer passa da un Main all'altro da sola.

- Senza la sezione `[A0CD-*]` i giochi partono ma il disco non viene letto. Se il Main Physical Disc ha un altro nome, usa quel nome. Le sue opzioni (come `MEGACD_SUBCODE_LOG`) vanno in `[A0CD-*]`.
- Se inserisci un DVD durante un gioco, torna al menu: MMC lo riconosce lì.
- **Se dopo un gioco il CRT mostra "If you see this, then you need to modify MiSTer.ini",** il menu è ancora gestito dal Main Physical Disc con il core del menu normale. Lancia **Mister_Media_Center** da Scripts: riavvia il Main di MMC ("Riavvio il Main di MiSTer MediaCenter"). Poi lancialo ancora una volta e il lettore si apre normalmente.
- Copiare i giochi in CHD e riscriverli su CD-R lo fa il programma separato [MiSTer-Disc-Tools](https://github.com/bonna79/MiSTer-Disc-Tools).

## Come funziona

L'ARM (Cortex-A9 doppio, Linux) legge e decodifica; l'FPGA mostra.

- **Il Main** è il Main ufficiale del MiSTer più il riconoscimento dei dischi, i comandi `fb_cmd3` che il lettore usa per il suo frame buffer e il CRT, la misura dell'uscita a 15 kHz, e la scelta del core del menu di MMC (RGB o Y/C) ogni volta che si carica il menu.
- **Il lettore** legge i DVD (libdvdnav, libdvdcss), i Video CD e i file, decodifica con FFmpeg su entrambi i core dell'ARM, segue l'orologio dell'audio, disegna sottotitoli e comandi, e scrive ogni immagine in YUV in un frame buffer condiviso con l'FPGA.
- **Il core del menu** è il core del menu del MiSTer più la conversione YUV→RGB, l'uscita a 15 kHz `mc_out` con Regola CRT, e l'acceleratore H.264: per l'H.264 progressivo a 8 bit da 1024x400 a 2048x1088 l'FPGA legge il CABAC e ricostruisce le immagini, così l'ARM manda solo i dati compressi. L'FPGA è pieno al 94%. Dettagli: [scheda tecnica dell'acceleratore](docs/SCHEDA_TECNICA_ACCELERATORE_IT.md) ([English](docs/TECHNICAL_SHEET_ACCELERATOR_EN.md)).

## Segnalare un problema

Apri una [Issue](../../issues) con: cosa hai fatto (disco o file, titolo, PAL/NTSC); foto o un video dello schermo; i file `/tmp/mediacenter.log`, `/tmp/mediacenter_main.log` e `/tmp/mediacenter_crt`, copiati prima di spegnere (`/tmp` si svuota a ogni riavvio); l'uscita video usata e le righe di `MiSTer.ini` che hai cambiato.

## Per gli sviluppatori

**Compilazione.** `.github/workflows/build.yml` compila il Main e il lettore a ogni push (ARM GCC 10.2); un commit con `[release]` o un tag `v*` pubblica lo zip, con la versione presa da `VERSION`. `fpga.yml` compila il core del menu RGB (`fpga/menu`, Quartus 17.0.2); il core Y/C è la revisione `menu_yc` (`quartus_sh --flow compile menu -c menu_yc`), e `fpga_yc.yml` la compila con 16 seed del fitter per trovarne uno che rispetti i tempi. In locale `make` compila il Main; il lettore vuole FFmpeg 6.1.2, libdvdread 6.1.3, libdvdnav 6.1.1 e libxmp 4.6.3 compilati statici per ARM:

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

**Tenere aggiornato il Main.** Il repository condivide la storia con [Main_MiSTer](https://github.com/MiSTer-devel/Main_MiSTer): aggiungilo come remote, fai `git fetch` e unisci il suo `master`. Le modifiche proprie di MMC sono soprattutto in `user_io.cpp` (scelta del core del menu), `fpga_io.cpp` (deviazione sul core del menu), `input.cpp`, `video.cpp` e `support/physical_disc/`.

**Prove.** `mediacenter --bench <file>` (o `/dev/sr0`) misura la velocità di decodifica sul primo minuto: sopra il 100% del tempo reale si vede fluido. `MC_TEST=...` gira senza schermo né controller (tasti simulati, immagini salvate in `/tmp/mc_<secondi>.ppm`). Altri interruttori di prova: `MC_ARMSCALE`, `MC_NOVSYNC`, `MC_SLOWDRAW`, `MC_DEBUG` (registro della navigazione DVD), `MC_FULLQUALITY`, e per l'acceleratore `MC_ACC_RING=so`, `MC_NODEBLOCK`, `MC_NOCABAC`, `MC_NOCOREOSD`, `MC_ACC_COPY`.

## Ringraziamenti

- **bonna79**, che ha creato [MiSTer MediaCenter](https://github.com/bonna79/MiSTer_MediaCenter). Il lettore, le modifiche al Main, l'uscita a 15 kHz e l'acceleratore H.264 sono opera di bonna79; questo fork si limita a costruirci sopra. Grazie!
- **rgm**, che ha provato il progetto originale su hardware vero.
- **Umberto Parisi** (rmonic79) de [I Beceri Videoludici](https://youtube.com/@rmonic79_ibecerivideoludici), il cui [MiSTer CRT Adjust](https://github.com/rmonic79/MiSTer-CRT-Adjust) ha reso possibile Regola CRT.
- **Max Riptide** per le prove e i suggerimenti, **mad4gith** per le idee, **FDA** per il supporto tecnico sui tempi del core FPGA.

## Origine e licenza

MiSTer MediaCenter deriva da [Main_MiSTer](https://github.com/MiSTer-devel/Main_MiSTer), dal core del menu del MiSTer e dal supporto Physical Disc di Anime0t4ku. Usa FFmpeg, libdvdread, libdvdnav e libxmp; i caratteri giapponesi e cinesi vengono da Noto Sans CJK (SIL Open Font License 1.1). Licenza: GPL-3.0, come i progetti da cui deriva: vedi [LICENSE](LICENSE) e [NOTICE](NOTICE).
