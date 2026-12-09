<p align="center"><img src="https://raw.githubusercontent.com/lucasborin9/MiSTer_MediaCenter/main/docs/mmc.png" alt="MiSTer Media Center" width="720"></p>

> Developed with the help of AI (Anthropic's Claude).

**MiSTer MediaCenter 4.6.4** is the first release of this fork of [MiSTer MediaCenter](https://github.com/bonna79/MiSTer_MediaCenter) 4.6.3 by **bonna79**, who created the player, the 15 kHz output and the H.264 accelerator. It plays DVD-Video, Video CD, Super Video CD, DivX/Xvid/MP4/MKV video and music from disc, SD, USB, network and Jellyfin, on HDMI and on 15 kHz CRTs.

**What's new in this fork:**

- **S-Video and composite CRTs.** A second menu core, `menu_mediacenter_yc.rbf`, sends the 15 kHz picture as Y/C or composite. The Main picks it by itself when `MiSTer.ini` has `vga_mode=svideo` or `vga_mode=cvbs`; any other value loads the RGB core as before.
- **English first, plus Brazilian Portuguese.** Menus, scripts and DVD audio/subtitles default to English. Italian, Spanish, French, German, Japanese, Simplified Chinese and Brazilian Portuguese are a choice in Settings.
- **New controls.** A and Start play and pause; B hides the on-screen controls, then asks before going back; X exits; Y changes subtitles (disc menu on DVDs); ZL/ZR jump to the previous or next file; the next video in a folder starts by itself; leaving MMC asks for confirmation. Settings → Controller layout shows the button letters of a Switch (default) or an Xbox pad; the buttons themselves never move.
- **Main updated** to the official MiSTer Main of 6 December 2026 (release 20261203 plus later fixes).
- **Updates from this fork.** `Update_Mister_Media_Center.sh` now downloads this fork's releases.

**Installing:** extract `MiSTer_MediaCenter.zip` to the root of the SD card (`/media/fat`), or run `Update_Mister_Media_Center.sh` from Scripts. **Restart the MiSTer afterwards**, because the Main and the cores change.

| File | On the SD card |
| --- | --- |
| `MiSTer_MediaCenter` | `/media/fat/` |
| `mediacenter`, `menu_mediacenter.rbf`, `menu_mediacenter_yc.rbf` | `/media/fat/linux/` |
| `Mister_Media_Center.sh`, `Update_Mister_Media_Center.sh` | `/media/fat/Scripts/` |
| `Mister_Media_Center.mgl` | `/media/fat/_Utility/` |
| `libdvdcss.so.2` | `/media/fat/dvdcss/` |
| `MMC_MiSTer_ini.txt` | `/media/fat/` (lines to copy into `MiSTer.ini`) |

For an S-Video or composite CRT, add to `[MiSTer]` in `MiSTer.ini`:

```ini
vga_mode=svideo      ; or cvbs
ntsc_mode=0          ; 0 NTSC, 1 PAL-60, 2 PAL-M
```

The RGB core is byte for byte the one of 4.6.3. The startup picture still reads "Ver. 4.6.3".

Tested on a real MiSTer with a CRT over S-Video: the Y/C core, the new controls and the exit question.

Full setup, settings and controls: [README](https://github.com/lucasborin9/MiSTer_MediaCenter#readme).
