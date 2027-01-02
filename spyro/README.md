# Spyro: A Hero's Tail (Xbox) su PS Vita: port in corso

Stato: **il gioco parte e si gioca su una Vita vera** (tre prove del proprietario, 2026-12-28). Nella terza: 30-40 fotogrammi al
secondo, 23 nella zona più lenta, e Spyro che a volte gira su se stesso prima di andare avanti. Con il quarto VPK il giro è sparito (confermato sulla
console); la velocità delle altre modifiche è da misurare.

## Perché questo gioco
- Esiste già un port PC per ricompilazione statica della versione Xbox:
  [spyro-aht-pc](https://github.com/Starkka15/spyro-aht-pc) (GPL-3.0), con il suo runtime
  [xboxrecomp](https://github.com/Starkka15/xboxrecomp) (MIT, parti LGPL). Usa la stessa famiglia di traduttore di PMW2.
  L'autore dichiara di aver giocato l'apertura e Dragon Village: il resto del gioco è da verificare anche su PC.
- L'alternativa, *Stuart Little 3: Big Photo Adventure*, è uscita solo per PS2: servirebbe un traduttore MIPS e un
  runtime per Emotion Engine, VU e GS, che qui non esistono.

## Che cosa serve dal proprietario
La **propria copia** Xbox del gioco (codice VU-052). Un'immagine `.xiso` o `.iso`, ridotta o completa, va bene.

| Edizione | SHA-1 di `default.xbe` | Lingue |
| --- | --- | --- |
| Europa | `6497fe791466e1f3ec144f48ff2d026c2ce552df` | italiano, inglese, francese, tedesco, spagnolo, olandese |
| USA | `4f1658aac4a644b7b3db3abf31663f38882e9520` | inglese |

```bash
python3 -I spyro/estrai_xbe.py gioco.xiso
```

Scrive `game/spyro/default.xbe` (ignorato da git) e dice quale edizione è. Con `--tutto` estrae anche i dati.
Per la traduzione basta `default.xbe`; per avviare il gioco servono tutti i file.
**Non caricare l'immagine né `default.xbe` in questo repository o in una sua release: è pubblico.**

## Contenuto
- `fetch.sh`: scarica i due progetti in `work/spyro/`, a commit fissati, e applica `patches/`.
- `save_patch.sh`: riscrive `patches/` dopo una modifica in `work/spyro/`.
- `patches/xboxrecomp.patch`: finestra di memoria compatta (`XBOX_COMPACT_WINDOW`), sotto.
- `translate.sh`: da `default.xbe` al C, in `work/spyro/gen` (codice del gioco: mai nel repository).
- `build_linux.sh`, `host/`: programma di prova Linux. `mmio_calls.py`: registri dei dispositivi.
- `letture.py`: quali file del gioco ha letto l'ultima prova.
- `ritaglio.py`: script Windows che ritaglia dagli archivi solo menu e primo livello, e ricostruzione qui.
- `estrai_xbe.py`: estrazione dal disco. Prova: `python3 -I tests/spyro/test_estrai_xbe.py`.
- `../tests/xbox/`: un piccolo programma Xbox nostro (`make_xbe.sh`), per collaudare la catena senza dati di nessuno.

## La memoria su una macchina a 32 bit
Il runtime originale occupa 4 GB di indirizzi: RAM, 28 copie della RAM, una seconda zona da 64 MB per la memoria
contigua, i registri. Sulla Vita non ci sta. La patch elimina i quattro bit alti di ogni indirizzo (`XBOX_FOLD`):

| Indirizzo Xbox | Posizione nella finestra da 256 MB |
| --- | --- |
| `0x00000000`, `0x80000000`, `0xF0000000` | gli stessi 64 MB di RAM, come sulla console |
| `0xFD000000` (GPU) | `0x0D000000` |
| `0xFE800000` (audio, USB) | `0x0E800000` |

Heap e memoria contigua si dividono la stessa RAM (`RECOMP_HEAP_MB`, predefinito 20: da regolare sul gioco).
I registri con un modello dietro (audio, USB) si raggiungono con `xbox_MmioRead`/`xbox_MmioWrite`, invece
che intercettando errori di pagina.

## Verificato e non verificato (2026-12-28)
- `default.xbe` europeo: tradotte 14.023 funzioni su 14.023, 1,5 milioni di righe di C (circa 15 minuti). Compila su Linux a 32 bit.
- **Spyro si avvia su Linux** con la finestra di memoria compatta: crea i salvataggi, inizializza USB, Direct3D e DirectSound,
  pulisce lo schermo, avvia il secondo thread ed entra nel ciclo principale. Titolo, menu, nuova partita, salvataggio e
  filmato iniziale di Realm 1A funzionano, in italiano (`RECOMP_LANGUAGE=6`). I filmati `.xmv` assenti vengono saltati.
- Il filmato finisce e si arriva alla partita (terzo invio dei dati, `ritaglia_spyro3.ps1`, già unito).
- Ogni `.edb` ha una seconda parte dopo la misura dichiarata dall'indice, fino al file seguente (`ritaglia_spyro2.ps1`).
- **Memoria**: se la mappa delle ombre (2 MB, 1024×1024) non trova posto, il gioco spegne il test di profondità e il cielo
  copre i personaggi. Per questo nella finestra compatta la zona del runtime sta subito sopra l'immagine
  (`XBOX_REGION_MIN`) e non a 7 MB. Al titolo: 52,6 MB contigui usati.
- **CPU** (`SPYRO_PROF=1000`, filmato iniziale, Xeon 2,3 GHz, `-O1` a 32 bit): 1,1-2,4 ms per fotogramma di codice del gioco,
  oltre alle attese (ciclo del fotogramma, e `sub_00284260` che aspetta la GPU). Il disegno non è compreso. Sulla Vita: non misurato.
- `RECOMP_PAD_SCRIPT` con `RECOMP_PAD_FRAMES=1` conta in fotogrammi: START a 700, poi A ogni 100 da 800, avvia una partita nuova.
  I salvataggi restano tra una prova e l'altra: per ripartire da zero, `XDG_DATA_HOME=<cartella vuota>`.
- Il disegnatore software fa ~1,5 fotogrammi al secondo: `RECOMP_DRAW_EVERY=30` ne disegna uno ogni 30 (`RECOMP_DRAW_RUN=3`: tre di fila) e fa correre il resto
  (senza disegno il titolo va a ~29 e il ciclo principale aspetta il tempo). `RECOMP_FB_DUMP=<prefisso>` scrive le immagini.
- `tests/xbox/run.sh` (circa 10 secondi): il nostro programma Xbox gira a 64 e 32 bit con i risultati attesi.

Comandi: `spyro/fetch.sh`, `spyro/translate.sh`, `spyro/build_spyro_linux.sh`, `spyro/run_linux.sh 30`;
`spyro/where_linux.sh` dice dove è fermo il gioco.

## Registri dei dispositivi
`mmio_calls.py` riscrive gli accessi ai registri audio e USB nel C tradotto. Trova da solo le funzioni che ne nominano
l'indirizzo. Una funzione che riceve solo il puntatore va elencata in `MMIO_FUNCTIONS`: la build Linux si ferma con
`[FAULT]` e la sua `sub_XXXXXXXX`.

## Riferimento per la Vita: FIFA Street 2
[fifa-street-2-xbox-vita](https://github.com/vitarchy/fifa-street-2-xbox-vita) (GPL-3.0, commit `6ca08de`; il suo runtime deriva da
[DestroyAllHumans2-Vita](https://github.com/arielxflores/DestroyAllHumans2-Vita), MIT) è un altro gioco Xbox tradotto con
xboxrecomp che gira su Vita. L'autore dichiara 57,7-60 FPS, a **500 MHz** con CapUnlocker. È la base per la parte Vita:
- `vita/ext`: kernel, memoria, thread per Vita. Usa la nostra stessa maschera `& 0x0FFFFFFF`.
- `pc/gpu`: comandi NV2A, vertex program e combiner verso vitaGL, con shader salvati.
- `vita/tools/postgen.py`, registri in `r9`, clang con LTO e profilo: ciò che rende veloce il codice tradotto.
- Da rifare per Spyro: indirizzi, funzioni riscritte a mano (`native.c`, `logic.c`, `d3d.c`), suono, profilo, memoria.
- Il suo VPK contiene il codice tradotto del gioco: qui non si pubblica, si consegna solo al proprietario.

**Grafica: vitaGL con il renderer di quel port**, già provato su Vita. VitaGXM (1.5.1, pochi giorni di vita, solo letto) era la
prima scelta quando il renderer andava scritto da zero; resta l'alternativa se vitaGL risultasse il limite misurato.

## La parte Vita (`spyro/vita/`)
È il runtime di FIFA Street 2 con i file di Spyro sopra. `work/spyro/vita/tree` si ricostruisce sempre da qui.

| Comando | Che cosa fa |
| --- | --- |
| `spyro/vita/setup.sh` | prepara `work/spyro/vita/tree` (scarica il runtime e vitaGL, applica `vita.patch`, copia `src/` e `art/`) |
| `spyro/vita/build.sh` | produce `work/spyro/vita/build/spyroaht.vpk` |
| `spyro/vita/save_patch.sh` | riscrive `vita.patch` dopo una modifica in `tree`. Da lanciare **prima** di `setup.sh` |
| `spyro/vita/pc/build.sh`, `run.sh <secondi> [tasti]` | la stessa parte (controller e suono compresi) su Linux, con OpenGL |
| `spyro/vita/vita3k.sh <secondi> [tasti]` | il VPK vero in Vita3K, con le foto dello schermo. Vuole il proprio `libshacccg.suprx` |

- `X87_CHECK=1 spyro/vita/pc/build.sh` non basta per cercare errori del convertitore: serve anche `cmake -DCHECK=ON` (`pc/check.c`). Con
  tutti e due il gioco segnala da solo registri e pila x87 sbagliati (`[CALL]`, `[STALE]`, `[X87]`, valori `BADxxxxx`).
- `mmio_undo.py` riporta il C tradotto alla forma che `postgen.py` si aspetta (annulla `mmio_calls.py`).
- `src/input.c` e `src/sound.c` sostituiscono le funzioni XPP e DirectSound del gioco (indirizzi della versione europea). Il gioco
  mescola da solo in cinque buffer da 8 KB. I filmati `.xmv` sono nascosti e quindi saltati.
- Sulla console: file del disco in `ux0:data/spyroaht/`, registro in `boot.log`, impostazioni in `env.txt` (`NOME=valore`).
- Prove senza mani: `SPYRO_PAD=900:S,1000:A:4:100:74,8500:u:60` (lettura del pad:tasti[:durata[:ogni:volte]]; `S` START, `u d l r`
  levetta). Questa sequenza arriva da sola al gioco vero e proprio, in circa tre minuti.
- **Vita3K dice se funziona, non quanto va veloce**: non rispetta i tempi della console.
- **Il VPK contiene il codice tradotto del gioco: solo per il proprietario, mai nel repository o in una release.**

Correzioni trovate con queste prove, tutte in `vita.patch`: mappa delle ombre presa per lo schermo; tabella delle partizioni assente
(il gioco tornava alla dashboard); 60 Hz non dichiarati (nessuna modalità video per la versione europea); 8 GB liberi letti come
zero a 32 bit (niente salvataggi); percorso di `Filelist.bin` nel controllo iniziale; `pow` e `asin`/`acos` della libreria C, che il
convertitore x87 non conosceva. In `mmio_undo.py`: i commenti dentro le condizioni nascondevano il salto all'ottimizzatore, e
**Spyro attraversava il terreno**. Dopo la correzione cammina nel villaggio di Realm 1A senza segnalazioni della build di controllo.

Da sapere: circa 400-700 disegni per fotogramma nelle scene di gioco. In Vita3K la schermata dei diritti iniziale resta nera, su Linux si vede.

## Dopo la prima prova sulla console
- **Profondità.** Il gioco chiede alla Xbox un *W buffer* (`SET_CONTROL0`, bit 16): profondità uguale alla distanza, da 1 mm a 1000 m. Il
  runtime scriveva z/w: a 50 metri due superfici a meno di circa 15 cm non si distinguevano. Erba, bordi e luci (disegnate una seconda volta
  sopra le superfici) comparivano e sparivano a pezzi, e il cielo copriva parti del fondo. Lo stesso difetto si vedeva su Linux. Ora la
  profondità è 1 − n/w con n = 10 cm: stesso ordine, cento volte più fine. Quello che è più vicino di 10 cm finisce tutto a profondità 0.
  `RECOMP_GPU_WBUF=0` torna a prima. Inoltre le luci sommate hanno un piccolo scostamento verso chi guarda (`RECOMP_GPU_DECAL_BIAS=0,0` lo toglie).
- **Colori.** Il gioco riempie la mappa delle ombre (R5G6B5) con `0000FFFF`, bianco nel formato della superficie. Letto come ARGB era azzurro,
  e tutto il mondo, che viene moltiplicato per la mappa, perdeva il rosso: rocce verdi, un albero blu, ombre arancioni. Ora il valore si legge nel
  formato della superficie (`clear_argb`).
- **Bordo**: le viewport del gioco cominciano a 0,53125 pixel, che l'NV2A tratta come 0,5 (sedicesimi di pixel). Senza lo stesso
  arrotondamento restavano una riga e una colonna colorate ai bordi (0.03125 nei vertex shader).
- **Mappa delle ombre**: resta 1024x1024. Le scorciatoie di FIFA la prendevano per lo schermo e la portavano a 960x1161.
- **Compilazione degli shader**: ogni programma costa 0,3-1,6 secondi sulla console. `src/shaders.c` porta nella memoria di vitaGL quelli
  già compilati, contenuti nel VPK (`shader_pack.py`, da copie di `ux0:data/shader_cache/SPYA00001` in `work/spyro/vita/shaders`). Gli
  altri si compilano su qualunque core libero mentre si gioca e l'oggetto compare quando sono pronti; il gioco aspetta solo se ne mancano
  almeno 8 insieme o se uno tarda più di 8 secondi. Dopo una modifica al testo
  degli shader la raccolta va rifatta. `SPYRO_SHADERS=0` non la usa. Gli shader derivano dal gioco: mai nel repository.
- **Quattro core**: con CapUnlocker i thread di aiuto usano il quarto (`[CPU]` in `boot.log`).
- **16:9** del gioco (più campo ai lati, non immagine allargata). `RECOMP_WIDESCREEN=0`: 4:3 al centro. Il costo sulla console non è misurato.
- **Lingua** della console: italiano, inglese, francese, tedesco, spagnolo, olandese; inglese per le altre. `SPYRO_LANG=6` la impone. Provata solo in italiano: nei
  dati ridotti di prova mancano i testi delle altre lingue, che si fermano dopo i titoli. Sul disco completo ci sono tutte.
- **Tasti** della Vita nei messaggi (`src/buttons.c`, disegni nostri): ✕ ○ □ △ e SELECT. `SPYRO_BUTTONS=xbox`: quelli del gioco.
- **LiveArea** da SteamGridDB, scaricata durante la build e mai nel repository; autori in `livearea.py`.

**VPK del 2026-12-28 (secondo, 6.443.088 byte, SHA-256 `123c3852...`)**: 66 shader pronti. In Vita3K, da memoria vuota e fino alla partita, nessuno
da compilare. Sulla console: 37 shader aggiunti dal pacchetto, 29 c'erano già, nessuna compilazione nel registro della prova.

## Dopo la seconda prova sulla console
- **Zone lente.** Il registro distingue due casi. A circa 30 fotogrammi il limite è la grafica. Sotto i 28 il chip aspetta: il limite è il
  thread che legge i comandi grafici (occupato al 100%, circa 50 ms per fotogramma). Una parte del tempo cresce con i vertici riletti per sapere
  se il test alfa serve (fino a 95.000 per fotogramma): la tabella che li ricorda aveva 4096 posti per circa 3500 valori vivi, che si
  cacciavano a vicenda. Ora ha 16384 posti e controlla meno campioni dei valori stabili. Su Linux, nella stessa zona della partita iniziale,
  circa 1.100 vertici per fotogramma; in Vita3K con il VPK precedente erano 27.000. In Vita3K la quota di tempo di quel controllo
  scende dal 3-5% a circa il 2% (scene simili, non identiche). Quanto si guadagni sulla console **non è misurato**.
- **Pezzi corrotti dietro Spyro.** La profondità a W tagliava quasi subito i triangoli con un vertice dietro la telecamera. Ora il taglio
  avviene a 10 cm da chi guarda (`max(w - n, -w)` nei vertex shader).
- **Tasto 3D sopra i personaggi**: `panel.edb` contiene già il triangolo PlayStation accanto alla Y; `spyro_file_read` (`src/buttons.c`)
  cambia il numero del modello nello script mentre il file viene letto. I file del gioco non vengono modificati.

Confronto su Linux: con la formula precedente gli oggetti vicini alla telecamera avevano tagli netti e buchi; con la nuova, in
un'altra corsa, un albero altrettanto vicino resta intero. I due percorsi non coincidono, quindi non è lo stesso fotogramma.

**VPK del 2026-12-28 (terzo, 6.446.183 byte, SHA-256 `eb2ca66e...`)**: 71 shader pronti, rifatti perché il testo dei vertex shader è cambiato. In
Vita3K, da memoria vuota fino a Riccone e oltre: nessuno da compilare, triangolo 3D presente. Sulla console: vedi
"Dopo la terza prova".

I filmati `.xmv` (3 loghi e 4 video extra) restano saltati: deciso il 2026-12-28.

**Aperto**: in una corsa automatica in Vita3K (6-9 fotogrammi al secondo) Spyro è uscito dalla mappa vicino a una cornice di roccia ed è caduto
senza fine. Non mancavano file. La stessa sequenza su Linux, a velocità normale, è andata bene e il proprietario non l'ha mai visto sulla
console. Rallentando Linux a circa 9 fotogrammi al secondo
la caduta si ripete: dipende quasi certamente dai passi di tempo troppo lunghi, non dalla parte Vita. Una corsa per velocità:
non è una statistica. Una seconda corsa in Vita3K, con il VPK inviato, è rimasta nella mappa.

## Dopo la terza prova sulla console
Il registro della terza prova (con `DAH2_PROF_SECS=20`): 30-40 fotogrammi al secondo, 23 nella zona più lenta (854 disegni, circa 43 ms per
fotogramma). Lì il thread che legge i comandi grafici lavora sempre e il chip non lo fa aspettare: il limite è quel thread. Voci principali:
analisi del test alfa circa 27%, lettura dei comandi 14%, ricerca delle texture 9%, dei vertici 8%, dei vertex program 8%.

- **Zone lente.** Un disegno per cui non si può togliere il test alfa viene ricordato per 30-61 fotogrammi, senza rifare l'analisi. Le texture
  a 128 byte di distanza non cadono più nello stesso posto della tabella. È spenta una ricerca che serviva solo ai giocatori di FIFA.
- **Giro di 360 gradi.** `sub_000C2BC0` gira Spyro per la via più breve, ma se crede che la levetta venga ruotata in tondo lo obbliga a
  continuare dalla stessa parte. Le basta che nell'ultimo fotogramma Spyro abbia girato più di 3,6 gradi e che la levetta ora sia dall'altro
  lato. La soglia non tiene conto della durata del fotogramma. Ora la via lunga richiede che la levetta abbia davvero ruotato di
  almeno 90 gradi nello stesso verso e che la via breve superi i 90 gradi. `SPYRO_TURN=xbox`: come il gioco.
- **"Xbox" nei testi.** Quattro frasi per lingua (salvataggi) in `text.edb`: `text_read` (`src/buttons.c`) scrive "PlayStation Vita" in
  memoria mentre il file viene letto. La frase nuova è più lunga: va in uno spazio suo. `SPYRO_TEXT=xbox`: come il gioco.
- **Shader.** Aggiunti quelli raccolti dal proprietario sulla console: 110 invece di 71.

Verifiche su Linux, nella stessa partita:
- Giro: stessa sequenza di levetta, 8 giri completi con la logica del gioco e 1 con la correzione, quello in cui la levetta ruotava davvero.
  Era a circa 60 fotogrammi al secondo. A 30 o meno il gioco usa già solo la via breve, e infatti lì nessuna delle due versioni ha giri.
- Test alfa, a circa 410 disegni: gli intervalli di vertici ricontrollati passano da 1.000-1.400 a 14 per fotogramma, con gli stessi disegni
  semplificati (65-66 dimostrati). Prima (720.896 disegni) nessuna differenza rispetto all'analisi completa.
- Testi: sostituiti in tutte e sei le lingue (4 frasi, 3 in tedesco), guardati a schermo in italiano.

## Dopo la quarta prova sulla console
Registro della quarta prova: 28-29 fotogrammi al secondo nella zona pesante (circa 500-620 disegni). Il limite ora è il **chip grafico**: 300
fotogrammi su 300 in ritardo con il chip ancora sul fotogramma prima, e il thread dei comandi fermo 23-24 ms ad aspettarlo. Il proprietario
segnala che a volte il gioco va "al rallentatore" con fotogrammi al secondo non bassi.

- **Rallentatore.** `sub_001B92A0` calcola il passo di tempo da una media dei fotogrammi *al secondo* (un decimo della differenza ogni
  fotogramma). Se i fotogrammi durano a turno 1 e 2 refresh la media dice 45, ma sono 40: il gioco va più piano dell'orologio. Ora si fa la
  media del *tempo*, e quello rimasto indietro si recupera poco alla volta (`step_from` in `src/native.c`). Un fotogramma di oltre 0,1 s (un
  caricamento) non si recupera; sotto i 12 al secondo il gioco rallenta. `SPYRO_TIME=xbox`: come il gioco. Il registro lo misura: `[TIME]`.
- **Due viaggi a vuoto del chip.** Il gioco pulisce lo schermo, disegna la mappa delle ombre e poi la scena: il chip salvava e ricaricava
  colore e profondità di uno schermo vuoto. La pulizia ora aspetta la scena, insieme al riquadro che azzera la trasparenza (`gpu_clear_fold`).
  Dopo il bagliore non si ricarica più la profondità: seguono solo gli indicatori, tutti sul piano più vicino (99.000 disegni guardati). Sono
  due ottimizzazioni del porting di FIFA Street 2, spente qui dal limite di 1280 pixel. Là il primo viaggio costava circa 7 ms, misurati sulla
  console. `FIFS_LAZYCLEAR=0`, `FIFS_GLOWDS=0`: come prima.
- **Risoluzione dinamica.** Solo in larghezza, da 960 fino a 643 colonne, quando i fotogrammi sono in ritardo per colpa del chip.
  C'era già, spenta. La larghezza cambia solo a una pulizia completa dello schermo (`rs_latch`): prima nei caricamenti restava una copia
  spostata del logo. `RECOMP_GPU_RDYN=0`: sempre 960; `RECOMP_GPU_RDYN_MIN=0.8`: il minimo.
- `FIFS_MSAA=0` spegne l'antialiasing 2x. Sulla console, in Spyro, il guadagno non è misurato.

Verifiche:
- Tempo, su Linux, stessa partita: il gioco faceva il 93-94% dell'orologio, ora il 100% (un tratto con caricamenti 104%, perché la misura
  esclude i fotogrammi lunghi).
- Vita3K, stessa scena (circa 660 disegni): da 8,5-9,6 a 10,7-11,6 fotogrammi al secondo; scene del chip da 11-12, di cui 3 con profondità
  ricaricata, a 10-11 e nessuna. È un disegnatore software: **non dice quanto si guadagna sulla console**.
- Immagini guardate: titolo, menu, caricamenti e primo filmato in Vita3K; anche su Linux, con la larghezza che cambia ogni secondo.
- Nella zona con il gioco al 97% del suo core (circa 300 disegni, 35 al secondo) il chip non è il solo limite: lì il guadagno sarà minore.

**Quanto guadagni la console non è ancora misurato.**

**VPK del 2026-12-28 (quarto, 6.457.089 byte, SHA-256 `87d40321...`)**: 110 shader pronti. In Vita3K, con la memoria degli shader vuota, fino a Riccone e al primo livello giocabile:
nessuno da compilare. Sulla console:
il proprietario conferma che il giro di 360 gradi è sparito; velocità non ancora misurata.

## Funzioni native e ottimizzazione
Come per PMW2: si misura dove va il tempo, si riscrivono a mano in C e NEON le funzioni che pesano, si verifica che diano gli stessi bit.
Sono 19 (più la correzione della rotazione), in `vita/src/native.c`: matrici, animazioni, collisioni, visibilità, ordinamento, invio dei disegni. `sub_001B92A0`, il ciclo che
aspetta il fotogramma, ora dorme invece di girare a vuoto. Le funzioni grandi che impostano lo stato grafico (`0022EBB0`, `00233CE0`,
`002338A0`) restano tradotte. Il VPK si compila con LTO, `-O3` e il profilo di una partita (`vita/pgo/`: solo nomi `sub_` e conteggi).

Istruzioni ARM per chiamata, contate con `qemu` (`vita/pc/arm/cost.sh`) su dati casuali. È un conteggio, non un tempo sulla console:

| Funzione | Che cosa fa | Prima | Ora |
| --- | --- | ---: | ---: |
| `sub_00274F08` | da decimale a intero | 514 | 38 |
| `sub_0023F110` | scatola attraverso una matrice | 618 | 54 |
| `sub_001EC5C0` | scatola sullo schermo | 1993 | 321 |
| `sub_0029741D` | matrice per matrice | 1538 | 335 |
| `sub_001D1DE0` | tronco visivo | 1920 | 467 |
| `sub_001BB110` | ordinamento (da bolle a inserimento) | 14387 | 3908 |
| `sub_00286680` | costanti del vertex shader | 419 | 156 |
| `sub_0028D1C0` | matrice per matrice (SSE) | 109 | 62 |
| `sub_001EC780` | albero BSP | 213 | 146 |
| `sub_00286630` | una costante del vertex shader | 48 | 33 |
| `sub_00297170` | trasposta | 58 | 40 |
| `sub_002970D7` | vettore per matrice | 148 | 116 |

`00239790` (animazioni), `00201520`, `002313D0`, `001D9280`, `00286CF0` e `002884F0` hanno bisogno del resto del gioco: istruzioni non confrontate.

Con le chiamate contate in una partita di 11.400 fotogrammi, il risparmio vale in media circa 700.000 istruzioni ARM a fotogramma. Su Linux
(x86, `-O1`, senza NEON, LTO e profilo) il codice del gioco prende l'11% di campioni in meno nella stessa finestra di 50 secondi, soprattutto
filmato, e i caricamenti durano uguale. Quanto renda LTO con il profilo, e quanti fotogrammi si guadagnino sulla console, **non è misurato**.

| Comando | Che cosa verifica |
| --- | --- |
| `vita/pc/check_native.sh <secondi> [tasti]` | nel gioco vero, originale e nativa sugli stessi dati, e confronto dei byte che lasciano. `NATIVE_SAME=1`: originale due volte, per controllo |
| `vita/pc/arm/test.sh [casi]` | il codice NEON contro quello normale, da ARM (`gcc-arm-linux-gnueabihf`, `qemu-user-static`) |
| `vita/pc/arm/cost.sh <build Vita senza native>` | la tabella qui sopra |

Esito del 2026-12-28: 18 funzioni, tra 8.000 e 65.000 confronti ciascuna, dal titolo al livello giocato, **nessuna differenza**. `sub_001B92A0` è
esclusa: chiama l'originale. Il profilo si rifà con `cmake -DTRAIN=ON` (`vita/pc`), una partita, e `llvm-profdata merge --sparse`.
`vita/pc/floats.py` sceglie, dal registro di una build `-DCENSUS=ON`, le funzioni pesanti con i decimali sempre allineati a 4 byte.

## Prossimi passi
1. Quarta prova sulla console: zone lente (con `DAH2_PROF_SECS=20` in `env.txt` il registro dice in quali fasi va il tempo), pezzi corrotti.
2. Raccogliere gli shader degli altri livelli dalla console.

## Licenze
In questo repository non c'è codice di spyro-aht-pc: viene scaricato in `work/`. Ciò che ne deriverà (renderer, avvio)
resterà GPL-3.0 con i crediti. La patch modifica xboxrecomp e ne segue la licenza. Nessun codice o dato del gioco.
