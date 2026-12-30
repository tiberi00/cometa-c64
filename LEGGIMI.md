# Cometa per il Commodore 64

Una scheda di espansione per il Commodore 64 **vero**, con un suo sistema operativo a finestre.
**Sito: [cometaboards.eu](https://cometaboards.eu)**, con altre foto, un video e l'SDK per i giochi. [English](README.md)

![La scheda in un C64](photos/1_board_in_c64.jpg)

> **Stato: beta.** La scheda e Cometa funzionano sul C64 PAL dell'autore. Vanno ancora provate su altre macchine, e l'NTSC non è provato.

## La scheda

Si inserisce nella porta di espansione e usa un modulo FPGA Sipeed Tang Primer 20K. I programmi girano sempre sul 6510 del C64, e l'uscita video normale continua a funzionare. La scheda aggiunge:

- video e audio HDMI con un solo cavo, senza modifiche dentro il C64
- una REU da 16 MB (i programmi avviati da Cometa ne vedono 8, il resto lo usa il sistema)
- una microSD da cui i programmi si caricano come device 8
- un coprocessore RISC-V a 32 bit programmabile in C
- un canale in più per suoni campionati sull'HDMI

## Cometa, il sistema operativo

![Il desktop di Cometa](https://cometaboards.eu/img/desktop.jpg)

- desktop 640x480 con lo schermo del C64 in una finestra o a schermo intero
- fino a quattro programmi aperti, ognuno nella sua finestra. Ne gira uno alla volta: RESTORE lo congela, e un clic sul tasto nel titolo di un'altra finestra riprende quello
- Nuovo BASIC apre un altro BASIC pulito in una finestra sua
- scanline a scelta a schermo intero
- elenco dei file, lettore SID, visualizzatore di immagini ed esadecimale
- strumenti per scrivere un .D64 su un floppy vero e per salvare un floppy in .D64
- editor C e compilatore cc65, tutti e due sulla scheda
- mouse o joystick, in inglese e in italiano

## Scaricare

**[Cometa 0.19 beta](download/Cometa-0.19-beta.zip)**: estrai lo ZIP e copia il contenuto della cartella nella radice di una microSD FAT32. Sul C64 scrivi `LOAD"COMETA",8` e `RUN`. I passi sono in `LEGGIMI.TXT`.

Funziona solo con la scheda Cometa. GEOS e i giochi commerciali non sono inclusi.

## Manuali (in inglese)

| | |
|---|---|
| [Manuale utente](manuals/UM-01_User_Manual.pdf) | installare e usare Cometa |
| [Guida alla programmazione in C](manuals/CG-01_C_Programming_Guide.pdf) | programmi C per il C64 e per il RISC-V |
| [Riferimento tecnico](manuals/TR-01_Technical_Reference.pdf) | come funzionano dentro la scheda e Cometa |
| [Guida per chi scrive giochi](manuals/SG-01-Game-Developer-Guide.pdf) | scrivere giochi con l'SDK |

## Limiti

- Non emula il 1541. Dalla microSD partono i `.PRG` che usano il LOAD normale. I giochi con un turbo proprio vogliono un drive vero.
- Vuole un'alimentazione propria a 5 V via USB-C.
- Non c'è il tasto del freezer, quindi i giochi che disattivano RESTORE non si possono congelare.

Le altre immagini sono nella cartella [photos](photos). I file con `simulator` nel nome vengono dal simulatore, gli altri sono foto di un C64 vero.

## Problemi e domande

Apri una issue e indica la revisione della scheda del tuo C64, PAL o NTSC, e che cos'altro è collegato.

## Diritti

© 2026 l'autore di Cometa. I file si possono scaricare e usare con la scheda. Chiedi prima di ridistribuirli. cc65 e LLVM compiler-rt, inclusi nello ZIP, mantengono le loro licenze (cartella `DOCS`). Commodore 64 e GEOS sono marchi dei rispettivi proprietari. Questo progetto non è affiliato a loro né approvato da loro.
