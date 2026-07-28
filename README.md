# 🏖️ Beach Balancer Pro

**Il bilanciatore di ombrelloni e lettini per stabilimenti balneari.**

Beach Balancer Pro è un'applicazione desktop (Windows) pensata per assegnare
e bilanciare automaticamente ombrelloni e lettini sulla spiaggia in base a
criteri configurabili (vicinanza al mare, file, disponibilità, clienti). Tutto
in un'unica interfaccia semplice e veloce.

> 🔒 **Prodotto a pagamento.** L'applicazione si avvia **solo con una chiave di
> licenza valida**. Le chiavi sono emesse dal produttore e verificate online
> (con cache offline dopo la prima attivazione).

---

## ✨ Funzionalità principali

- **Allocatore intelligente** con oltre 26 strategie di bilanciamento
  (per fila, vicinanza al mare, rotazione, priorità cliente, ecc.).
- **Gestione spiagge e settori** multipli con capienza e tariffe proprie.
- **Prenotazioni e arrivi** con import CSV e da documento (**OCR**).
- **Esportazione** in Excel (`.xlsx`), PDF, JSON e XML.
- **Wizard di prima configurazione** (spiagge, cartelle, motore OCR).
- **6 temi grafici**: Scuro, Chiaro, Mediterraneo, Azzurro Spiaggia, Bianco Elegante, Serra/Verde.
- **Aggiornamenti automatici** direttamente da GitHub (nessun download manuale).

---

## 🚀 Installazione

1. Scarica `BeachBalancer.exe` dall'ultima [Release](../../releases).
2. Avvia il file. Al primo avvio ti verrà chiesta la **chiave di licenza**.
3. Inserisci la chiave ricevuta all'acquisto e premi **Attiva**.
4. Completa il **wizard di configurazione iniziale** (spiagge, cartella dati, OCR).
5. Fatto! I tuoi dati vengono salvati in `%LOCALAPPDATA%\Beach Balancer Pro\`.

> Non serve installazione: è un singolo file eseguibile. Per la portabilità,
> crea una cartella `data` accanto all'exe e i dati verranno salvati lì.

### Aggiornamenti

Dalla barra laterale premi **🔄 Aggiorna**: l'app scarica l'ultima versione
da GitHub e la sostituisce automaticamente (batch replace-and-restart su Windows,
nessun errore "file in uso"). Nessun download manuale.

---

## 🔑 Licenza

Beach Balancer Pro è un **prodotto commerciale con licenza proprietaria**.
Vedi il file [`LICENSE`](LICENSE) per i termini completi.

- Ogni licenza è valida per **un singolo computer / installazione**.
- La chiave viene verificata online all'avvio (e in cache per funzionare offline).
- È vietata la copia, la redistribuzione o il reverse engineering del software.

---

## 💶 Prezzi

| Piano | Prezzo | Dettagli |
|-------|--------|----------|
| **Licenza Standard** | € 149,00 (una tantum) | 1 postazione, aggiornamenti 12 mesi |
| **Licenza + Aggiornamenti vita** | € 249,00 (una tantum) | 1 postazione, aggiornamenti a vita |
| **Multi-postazione (5 PC)** | € 499,00 (una tantum) | 5 postazioni, aggiornamenti a vita |
| **Abbonamento Annuale** | € 79,00 / anno | 1 postazione, sempre aggiornata |

*IVA esclusa. Per licenze volume o rivenditori, contatta il produttore.*

---

## 🛠️ Per gli sviluppatori

Il progetto è scritto in Python (Tkinter) con database SQLite. I sorgenti sono
nel repo privato: `quadrellif90-collab/elite-beach-balancer-gest`.

```bash
pip install -r requirements.txt
python main.py            # avvio in modalità sorgente
python generate_keys.py   # (solo vendor) genera le chiavi di licenza
```

Build dell'eseguibile (CLI PyInstaller, senza .spec):
```bat
python -m PyInstaller --onefile --windowed --name BeachBalancer ^
    --add-data "version.txt;." --add-data "licenses.json;." ^
    --add-data "README_ELITE.md;." ^
    --collect-all numpy --collect-all pandas --collect-all openpyxl ^
    --collect-all fpdf2 --collect-all PIL ^
    --hidden-import tkinter ... main.py
```

---

## 📝 Changelog

### v1.3.0 (2026-07-27)
- **Corretto bug 'non parte'**: finestre di attivazione e wizard ora visibili su Windows.
- **Auto-update robusto**: usa script batch replace-and-restart (niente 'file in uso').
- **URL repo allineato**: update punta a elite-beach-balancer-dist.
- **Cartella dati unificata**: DB, config, licenza, libs tutti in 'Beach Balancer Pro'.
- **Nome prodotto unificato**: Beach Balancer Pro in tutti i moduli.
- **version.txt tracciato**: fonte di verità per APP_VERSION (1.3.0).
- **Dependency check**: fitz (PyMuPDF) allineato tra opzionali.
- **Export JSON**: usa APP_VERSION invece di '1.0' hardcoded.

### v1.1.0 (2026-07-21)
- 4 nuovi temi grafici: Mediterraneo, Azzurro Spiaggia, Bianco Elegante, Serra/Verde.
- Selettore tema a tendina nell'header e nella sidebar.
- version.txt nel pacchetto distribuito.

### v1.0.0 (2026-07-20)
- Rilascio iniziale pubblico.
- Allocatore con oltre 26 strategie di bilanciamento.
- Gestione spiagge/settori, prenotazioni e arrivi.
- Import CSV / OCR, export xlsx / pdf / json / xml.
- Wizard di prima configurazione e temi chiaro/scuro.
- Sistema di licenza e aggiornamenti automatici da GitHub.

---

© 2026 Beach Balancer Pro - Tutti i diritti riservati.