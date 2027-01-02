# Spyro: A Hero's Tail su PS Vita

Port non ufficiale della versione Xbox (Europa) per ricompilazione statica: il programma del gioco viene tradotto in C sul tuo computer,
a partire dalla tua copia, e compilato per la PS Vita.

**In questo repository non ci sono il gioco, i suoi dati, il codice tradotto, gli shader o un VPK pronto.** Serve la propria copia Xbox.

**➜ [Guida all'installazione](INSTALLAZIONE.md)**: requisiti, file del gioco, VPK, impostazioni, problemi comuni.

## Stato (2027-01-02)
- Si gioca su una Vita vera (tre prove del proprietario). Nella terza: 30-40 fotogrammi al secondo, 23 nella zona più lenta.
- Quarto VPK: il giro di 360 gradi prima di andare avanti è **sparito, confermato sulla console**. Contiene anche meno lavoro nelle zone
  lente (guadagno non ancora misurato sulla console), "PlayStation Vita" al posto di "Xbox" nei testi e 110 shader pronti.
- Quinto VPK, **non ancora provato sulla console**: il gioco non va più al rallentatore quando i fotogrammi al secondo variano (su Linux dal
  93-94% al 100% della velocità giusta), meno lavoro per il chip grafico, risoluzione dinamica in larghezza.
- Shader già compilati nel VPK, contro i fermi a ogni effetto nuovo.
- La lingua segue quella della console: giocato solo in italiano.
- I filmati `.xmv` (loghi e video extra) vengono saltati. Provato solo l'inizio del gioco.

## Come si usa
Passo per passo: [`INSTALLAZIONE.md`](INSTALLAZIONE.md). Dettagli tecnici, verifiche e limiti: [`spyro/README.md`](spyro/README.md). In breve, su Linux con VitaSDK in `$VITASDK`:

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
