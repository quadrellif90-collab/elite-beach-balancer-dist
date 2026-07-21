# 🏖️ Elite Beach Balancer

**Il bilanciatore di ombrelloni e lettini per stabilimenti balneari.**

Elite Beach Balancer è un'applicazione desktop (Windows) pensata per assegnare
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
- **Tema chiaro (Spiaggia)** e **scuro (Notte)**, persistito.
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

Dalla barra laterale premi **🔄 Aggiorna**: l'updater esterno
(`EliteBeachBalancerUpdater.exe`) scarica l'ultima versione da GitHub e
sostituisce l'app automaticamente. Nessun download manuale.

---

## 🔑 Licenza

Elite Beach Balancer è un **prodotto commerciale con licenza proprietaria**.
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

Il progetto è scritto in Python (Tkinter) con database SQLite.

```bash
pip install -r requirements.txt
python main.py            # avvio in modalità sorgente
python generate_keys.py   # (solo vendor) genera le chiavi di licenza
```

Build dell'eseguibile:

```bat
pyinstaller BeachBalancer.spec --noconfirm            # app
pyinstaller EliteBeachBalancerUpdater.spec --noconfirm  # updater
```

---

## 📝 Changelog

### v1.0.0
- Rilascio iniziale pubblico.
- Allocatore con oltre 26 strategie di bilanciamento.
- Gestione spiagge/settori, prenotazioni e arrivi.
- Import CSV / OCR, export xlsx / pdf / json / xml.
- Wizard di prima configurazione e temi chiaro/scuro.
- Sistema di licenza e aggiornamenti automatici da GitHub.

---

© 2026 Elite Beach Balancer - Tutti i diritti riservati.
