# Changelog

Tutte le modifiche rilevanti a questo progetto sono documentate in questo file.
Il formato è ispirato a [Keep a Changelog](https://keepachangelog.com/),
il versioning a [SemVer](https://semver.org/lang/it/).

## [1.3.0] - 2026-07-27

### Corretto
- **Bug 'non parte' su Windows**: le finestre di attivazione e wizard ora appaiono
  correttamente (rimosso `transient()` su root nascosta, forzata visibilità con
  `deiconify()`/`lift()`/`focus_force()`).
- **Auto-update robusto**: sostituzione dell'EXE via batch replace-and-restart
  invece di `os.rename()`/`shutil.copy2()` sull'exe in esecuzione (causava
  "file in uso" su Windows).
- **URL update corretto**: `main.py` ora usa `GITHUB_USER/GITHUB_REPO` da
  `elite_config` (puntava a `beach-balancer` invece di `elite-beach-balancer-dist`).

### Modificato
- **Cartella dati unificata**: `bootstrap.py` e `main.py` ora usano
  `appinfo.APP_DIR_NAME` ("Beach Balancer Pro") invece di hardcodare
  "Beach Balancer". DB, config, licenza, libs tutti nella stessa cartella.
- **Nome prodotto unificato**: `elite_config.PRODUCT_NAME = "Beach Balancer Pro"`
  (coerente con `appinfo.APP_NAME`). Titoli UI e messaggi usano la costante.
- **version.txt tracciato**: rimosso da `.gitignore`, ora fonte di verità
  per `APP_VERSION` (1.3.0).
- **Dependency check**: `fitz` (PyMuPDF) spostato da richiesti a opzionali
  (coerente con `bootstrap.COMPONENTI_BASE`).
- **Export JSON**: `'versione': APP_VERSION` invece di `'1.0'` hardcoded.
- **generate_keys.py**: rileva automaticamente cartella `-dist` per scrivere
  `licenses.json`; supporta `--dist`.

## [1.1.0] - 2026-07-21

### Aggiunto
- 4 nuovi temi grafici: Mediterraneo (sabbia/blu), Azzurro Spiaggia, Bianco Elegante, Serra/Verde.
- Selettore tema a tendina (6 temi) nell'header e nella sidebar, sostituisce il vecchio toggle Scuro/Chiaro.
- `version.txt` nel pacchetto distribuito per aggiornamenti.

### Modificato
- Refactor `_toggle_tema()` per accettare nome tema arbitrario.
- `_riverbera()` aggiorna anche il modulo `utils`.
- Impostazioni → scheda Temi: radiobutton per tutti e 6 i temi.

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
- Build PyInstaller onefile per app e updater.
- `licenza.py` con API `activate_key()` / `get_status()`.
- `generate_keys.py` per la generazione delle 100 chiavi con metadati.