# Installazione su PS Vita

## Il VPK non è qui: perché
Il VPK contiene il programma di Spyro tradotto, cioè codice del gioco di proprietà di altri, e shader che ne derivano. Questo repository è
pubblico, quindi non si può allegare. Si crea dalla **propria copia** del gioco (parte 2), una volta sola. Chi ha già il proprio VPK
fa solo le parti 1, 3 e 4.

> **L'immagine `.iso` o `.xiso` da sola non basta.** Il gioco sulla Vita non sa leggerla: prima si estraggono i file sul computer
> (parte 1), poi si copiano quelli (parte 3). L'immagine non va copiata sulla Vita.

## Che cosa serve
- Una PS Vita o PS TV con HENkaku/Ensō e [VitaShell](https://github.com/TheOfficialFloW/VitaShell).
- L'opzione **Abilita homebrew non sicuri** attiva (Impostazioni → Impostazioni di HENkaku).
- `libshacccg.suprx` in `ur0:data/`: si ottiene dalla propria console con [ShaRKBR33D](https://github.com/Rinnegatamante/ShaRKBR33D).
- La propria copia Xbox del gioco, edizione **europea** (VU-052), come immagine `.xiso` o `.iso`. L'edizione USA non è supportata dal VPK.
- Facoltativo: CapUnlocker. Se c'è, il gioco usa anche il quarto core.
- Per estrarre i file dall'immagine: un computer Windows, macOS o Linux con [Python 3](https://www.python.org/downloads/).
- Solo per creare il VPK: Linux (anche WSL) con Git, Python 3, rsync, CMake, Ninja, clang, il modulo Python `capstone` e [VitaSDK](https://vitasdk.org).

## 1. Estrarre i file dall'immagine (sul computer)
1. Scaricare questo repository (**Code → Download ZIP**) ed estrarre lo ZIP.
2. Mettere la propria immagine nella cartella del repository, quella che contiene `INSTALLAZIONE.md`.
3. Aprire un terminale in quella cartella e lanciare il comando, con il nome della propria immagine al posto di `gioco.xiso`. Vale allo
   stesso modo per `.iso` e `.xiso`:

```bash
python3 -I spyro/estrai_xbe.py gioco.xiso --tutto
```

Su Windows, se `python3` non viene trovato:

```bash
py -I spyro/estrai_xbe.py gioco.xiso --tutto
```

Se il nome contiene spazi va tra virgolette: `"Spyro A Hero's Tail.iso"`.

Alla fine deve comparire `Edizione: Europa (con italiano)`. I file estratti sono in `game/spyro/`; l'immagine non viene modificata.

## 2. Creare il VPK (sul computer, Linux o WSL)
Chi ha già il proprio VPK salta questa parte. I comandi si lanciano dalla cartella del repository, uno alla volta, dopo la parte 1.
`$VITASDK` deve indicare la cartella di VitaSDK.

Scaricare gli strumenti e tradurre il programma:

```bash
spyro/fetch.sh && spyro/translate.sh
```

Compilare:

```bash
spyro/vita/setup.sh && spyro/vita/build.sh
```

Il risultato è `work/spyro/vita/build/spyroaht.vpk`. È per uso personale: non va ridistribuito.

## 3. Copiare i file estratti sulla Vita
Collegare la Vita con VitaShell (SELECT, via USB o FTP) e copiare il **contenuto** di `game/spyro/` in `ux0:data/spyroaht/`. Se quella
cartella non c'è, crearla. Non vanno copiate la cartella `spyro` stessa né l'immagine. Deve risultare così:

```
ux0:data/spyroaht/
├── default.xbe
└── Spyro/
    └── Binary/
        └── _bin_xb/
            └── BuildData/
                ├── Filelist.bin
                ├── Filelist.cfi
                ├── Filelist.000
                ├── Filelist.001
                └── ... tutti gli altri Filelist.*
```

I nomi e le cartelle devono restare questi. Sono necessari **tutti** i `Filelist.*` del disco: se ne manca uno, alcuni livelli o lingue si fermano.
I filmati `.xmv` non servono, vengono saltati.

## 4. Installare il VPK
1. Copiare `spyroaht.vpk` in una cartella qualunque di `ux0:`.
2. In VitaShell selezionarlo, premere ✕ e confermare, anche all'avviso sui permessi estesi.
3. Avviare **Spyro: A Hero's Tail** dalla schermata principale.

**Aggiornare**: installare il nuovo VPK sopra il vecchio. I salvataggi sono in `ux0:data/spyroaht/` e restano: non cancellare quella cartella.

## Impostazioni facoltative
Nel file di testo `ux0:data/spyroaht/env.txt`, una per riga. Senza file vanno bene i valori predefiniti.

| Riga | Effetto |
| --- | --- |
| `RECOMP_WIDESCREEN=0` | 4:3 al centro invece di 16:9 |
| `SPYRO_LANG=6` | impone la lingua: 1 inglese, 3 tedesco, 4 francese, 5 spagnolo, 6 italiano, 9 olandese. Senza, segue la console |
| `SPYRO_BUTTONS=xbox` | tasti Xbox nei messaggi |
| `SPYRO_TEXT=xbox` | "Xbox" nelle frasi sui salvataggi |
| `SPYRO_TURN=xbox` | rotazione di Spyro come nell'originale (con il giro di 360 gradi) |
| `SPYRO_TIME=xbox` | velocità del gioco calcolata come nell'originale (rallenta se i fotogrammi al secondo variano) |
| `RECOMP_GPU_RDYN=0` | sempre 960 colonne. Senza, nelle zone pesanti la larghezza scende fino a 643 |
| `FIFS_MSAA=0` | senza antialiasing: bordi più seghettati, forse più veloce |
| `DAH2_PROF_SECS=20` | scrive nel registro dove va il tempo, ogni 20 secondi. Solo per le prove |

## Se qualcosa non va
| Problema | Che cosa controllare |
| --- | --- |
| VitaShell non installa il VPK | "Abilita homebrew non sicuri" attivo; spazio libero; VPK copiato per intero |
| Il gioco si chiude o resta nero all'avvio | `libshacccg.suprx` in `ur0:data/`; `default.xbe` direttamente in `ux0:data/spyroaht/`, edizione europea |
| Sulla Vita c'è solo la `.iso` o la `.xiso` | non funziona: estrarre i file (parte 1) e copiare quelli (parte 3) |
| L'estrazione dice `non è un'immagine di un disco Xbox` | il file è compresso (`.zip`, `.7z`: aprirlo prima), rovinato o di un'altra console |
| L'estrazione dice `Edizione: sconosciuta` | il disco non è tra quelli riconosciuti, o `default.xbe` è stato modificato |
| Si ferma dopo i titoli o entrando in un livello | manca un `Filelist.*` o la copia è incompleta: confrontare le dimensioni con quelle sul computer |
| Piccole pause o oggetti che compaiono in ritardo | shader nuovi, compilati la prima volta che servono; poi restano in memoria. Se il VPK è creato senza una raccolta di shader sono di più |
| Rallentamenti | normali nelle zone più ricche, vedi lo stato nel [README](README.md) |

Per segnalare un problema servono: che cosa è successo, in quale livello, e `ux0:data/spyroaht/boot.log` (il registro dell'ultimo avvio, da
copiare prima di riaprire il gioco). Non allegare mai file del gioco.

### Meno pause per gli shader
Gli shader già compilati si trovano in `ux0:data/shader_cache/SPYA00001`. Copiando quella cartella sul computer in `work/spyro/vita/shaders/`
prima di `spyro/vita/build.sh`, finiscono nel VPK. Derivano dal gioco: solo per sé.
