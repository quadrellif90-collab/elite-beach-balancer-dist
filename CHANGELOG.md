# Changelog

Tutte le modifiche rilevanti a questo progetto sono documentate in questo file.
Il formato è ispirato a [Keep a Changelog](https://keepachangelog.com/),
il versioning a [SemVer](https://semver.org/lang/it/).

## [1.0.0] - 2026-07-20

### Aggiunto
- Allocatore di ombrelloni/lettini con oltre 26 strategie di bilanciamento
  (per fila, vicinanza al mare, rotazione, priorità cliente).
- Gestione spiagge e settori multipli con capienza e tariffe proprie.
- Prenotazioni e arrivi con import da CSV e da documento (OCR).
- Esportazione in Excel (`.xlsx`), PDF, JSON e XML.
- Wizard di prima configurazione (spiagge, cartella dati, motore OCR).
- Temi chiaro (Spiaggia) e scuro (Notte), persistiti.
- Sistema di licenza online (verifica da `licenses.json` pubblico) con
  metadati cliente/tipo/scadenza e cache offline (`license.key`).
- Aggiornamenti automatici da GitHub tramite updater esterno
  (`EliteBeachBalancerUpdater.exe`) senza token.

### Qualità
- Build PyInstaller onefile per app e updater (`BeachBalancer.spec`,
  `EliteBeachBalancerUpdater.spec`).
- `models/license.py` con API `activate_key()` / `get_status()`.
- `generate_keys.py` per la generazione delle 100 chiavi con metadati.
