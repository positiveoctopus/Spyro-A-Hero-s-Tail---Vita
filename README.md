# Spyro: A Hero's Tail su PS Vita

Port non ufficiale della versione Xbox (Europa) per ricompilazione statica: il programma del gioco viene tradotto in C sul tuo computer,
a partire dalla tua copia, e compilato per la PS Vita.

**In questo repository non ci sono il gioco, i suoi dati, il codice tradotto, gli shader o un VPK pronto.** Serve la propria copia Xbox.

## Stato (2026-12-28)
- Si gioca su una Vita vera (due prove del proprietario). Nella seconda: rallentamenti in alcune zone e, in 16:9, pezzi dietro Spyro
  corrotti per un attimo.
- Le correzioni per questi due difetti e il tasto PlayStation 3D sopra i personaggi sono verificati su Linux e in
  Vita3K (terzo VPK), **non ancora sulla console**.
- Shader già compilati nel VPK, contro i fermi a ogni effetto nuovo.
- La lingua segue quella della console: provato solo l'italiano.
- I filmati `.xmv` (loghi e video extra) vengono saltati. Provato solo l'inizio del gioco.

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
