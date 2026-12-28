# Spyro: A Hero's Tail su PS Vita

Port non ufficiale della versione Xbox (Europa) per ricompilazione statica: il programma del gioco viene tradotto in C sul tuo computer,
a partire dalla tua copia, e compilato per la PS Vita.

**In questo repository non ci sono il gioco, i suoi dati, il codice tradotto, gli shader o un VPK pronto.** Serve la propria copia Xbox.

## Stato (2026-12-28)
- Il primo VPK si gioca su una Vita vera, con fotogrammi "abbastanza buoni" secondo il proprietario. Difetti segnalati: fermi di oltre
  5 secondi a ogni effetto nuovo, colori sbagliati, superfici che vibrano.
- Le correzioni di colori e vibrazioni, il 16:9 e i tasti PS Vita sono verificati su Linux, **non ancora sulla console**.
- Shader già compilati nel VPK, contro i fermi: in Vita3K nessuno da compilare fino alla partita; da provare sulla console.
- La lingua segue quella della console: provato solo l'italiano.
- Mancano i filmati. Provato solo l'inizio del gioco.

## Come si usa
Dettagli, verifiche e limiti: [`spyro/README.md`](spyro/README.md). In breve, su Linux con VitaSDK in `$VITASDK`:

```bash
python3 -I spyro/estrai_xbe.py gioco.xiso --tutto
```

```bash
spyro/fetch.sh && spyro/translate.sh
```

```bash
spyro/vita/setup.sh && spyro/vita/build.sh
```

Il VPK è `work/spyro/vita/build/spyroaht.vpk`; i file del gioco vanno in `ux0:data/spyroaht/`. Sulla console serve `libshacccg.suprx`.

## Licenza e crediti
GPL-3.0 ([`LICENSE`](LICENSE)); componenti di altri in [`NOTICE.md`](NOTICE.md). Progetto amatoriale, senza legami con i titolari dei
diritti di Spyro.
