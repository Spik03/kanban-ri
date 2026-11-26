# 📋 Distributed Kanban — Architettura Ibrida Client-Server / P2P in C

Implementazione in linguaggio **C (POSIX Sockets)** di una lavagna **Kanban distribuita**, basata su un'architettura ibrida **Client-Server e Peer-to-Peer (P2P)** con gestione degli eventi single-thread tramite **I/O Multiplexing**.

Sviluppato per il corso di **Reti Informatiche** presso l'**Università di Pisa** (Corso di Laurea Triennale in Ingegneria Informatica, A.A. 2025/2026 — specifica *matricola pari*).

---

## 📌 Panoramica

Il sistema coordina una **Lavagna centrale** (Server in ascolto sulla porta TCP `5678`) e molteplici **Utenti** (Client con un numero di porta a partire dalla `5679`) che collaborano sia tramite comunicazione centrale sia negoziando direttamente tra pari:

* **Architettura Ibrida Client-Server & P2P:**
  * **Client ↔ Server (TCP):** Registrazione (`HELLO`), disconnessione (`QUIT`), creazione nuove card (`CREATE_CARD`), monitoraggio attivo (`PING_USER` / `PONG_LAVAGNA`) e aggiornamento stato (`ACK_CARD`, `CARD_DONE`, `MOVE_CARD`, `SHOW_LAVAGNA`).
  * **Client ↔ Client (P2P Temporaneo):** Quando almeno due utenti sono connessi, la lavagna invia in broadcast la prima card in `To Do` (`AVAILABLE_CARD`) insieme alla lista dei peer attivi; ogni client apre temporaneamente un socket server P2P, genera un costo casuale (`seed` inizializzato all'invio di `HELLO`) e scambia messaggi `CHOOSE_USER` su canali TCP per convergere in modo deterministico sull'assegnazione (costo minore, o porta minore a parità di costo).
* **Single-Thread Event-Driven (I/O Multiplexing):** Sia il server che i client gestiscono simultaneamente standard input, socket di ascolto e connessioni attive senza multi-threading, evitando race condition e garantendo consistenza sulle strutture dati.
* **Fault Tolerance & Sicurezza:**
  * **Anti-Spoofing:** Verifica lato server della corrispondenza tra `socket_fd` e porta dichiarata nel pacchetto.
  * **Ripristino Automatico:** Rilevamento di disconnessioni improvvise, timeout su `PING_USER` (30s) e mancata ricezione di `ACK_CARD` post-asta, con rimessa automatica della card in `To Do`.

---

## 🗂️ Struttura della Repository

```text
distributed-kanban-c/
├── codice/                                     # Sorgenti C e build system
│   ├── data/
│   │   └── initial_cards.txt                   # Dataset iniziale delle card nella colonna "To Do"
│   ├── include/                                # Header (.h): card, colonna, lavagna, packet, parametri, user, utility
│   ├── modules/                                # Moduli C (.c) con implementazione strutture dati e protocollo
│   ├── client.c                                # Sorgente nodo Utente (compilato in ./utente)
│   ├── server.c                                # Sorgente nodo Lavagna (compilato in ./lavagna)
│   └── Makefile                                # Compilazione con GCC e flag -Wall
├── docs/
│   ├── Documentazione.pdf                      # Relazione tecnica, protocollo e analisi critica
│   └── progetto-reti-informatiche-25_26.pdf    # Specifiche ufficiali del progetto
├── .gitignore
└── README.md
```

---

## 🚀 Compilazione ed Esecuzione (Linux / Ubuntu 24)

1. **Compilazione:** Posizionati nella cartella `codice/` e compila il progetto tramite `make` (compila `server.c` e `client.c` con flag `-Wall` senza warning generando gli eseguibili `lavagna` e `utente`):
   ```bash
   cd codice
   make
   ```
2. **Avvio della Lavagna (Server):** Avvia il nodo centrale in ascolto su `127.0.0.1:5678`:
   ```bash
   ./lavagna
   ```
3. **Avvio degli Utenti (Client):** Apri almeno due terminali separati e avvia i client assegnando porte incrementali a partire da `5679` (al secondo client connesso partirà automaticamente la prima asta P2P):
   ```bash
   ./utente 5679
   ```
   ```bash
   ./utente 5680
   ```
4. **Pulizia dei file compilati:** Per rimuovere i file oggetto (*.o) e gli eseguibili generati:
   ```bash
   make clean
   ```

---

## 📄 Documentazione

La relazione progettuale è disponibile in:

* 📘 **[Relazione Tecnica & Analisi Critica (PDF)](docs/Documentazione.pdf)**
* 📋 **[Specifiche del Progetto (PDF)](docs/progetto-reti-informatiche-25_26.pdf)**