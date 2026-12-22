## Cosa cambia nella 0.2.0

**[Release 0.2.0](https://github.com/Teo230/civix/releases/tag/0.2.0)** · [Windows x64](https://github.com/Teo230/civix/releases/download/0.2.0/Civix-win-x64.zip) · [Docker Compose](https://github.com/Teo230/civix/releases/download/0.2.0/compose.yaml) · [Commit a97ecbd](https://github.com/Teo230/civix/commit/a97ecbd6f61c08708998286e0d7af5ecbb56f6773030ef176332f5c0fc1d2590)

La 0.2.0 introduce un’installazione persistente con PostgreSQL, un primo account amministrativo e una schermata per gestire l’associazione. Puoi provarla su una macchina di sviluppo. Per visitare la demo ospitata serve invece un [invito Cloudflare](https://github.com/Teo230/civix/wiki#accesso-alla-demo).

### Percorso di prova

| Passaggio | Cosa verificare |
| --- | --- |
| [1. Installazione](https://github.com/Teo230/civix/wiki/21-Architettura-e-installazione) | Avvia Civix con Docker Compose su Linux AMD64 o ARM64, come servizio Windows x64 oppure da Visual Studio con .NET 10. |
| [2. Primo avvio](https://github.com/Teo230/civix/wiki/02-Utenti-e-autorizzazioni) | Leggi il codice monouso, crea l’amministratore e indica denominazione e ruoli. Solo l’amministratore può accedere in questa versione. |
| [3. Associazione](https://github.com/Teo230/civix/wiki/03-Struttura-associativa) | Modifica intestazione, colore, logo e favicon. Verifica che i dati rimangano dopo un riavvio. |
| [4. Diagnostica](https://github.com/Teo230/civix/wiki/21-Architettura-e-installazione#diagnostica) | Controlla la connessione PostgreSQL, la scrittura degli allegati, l’ultima verifica di integrità e la prossima esecuzione. |
| [5. Esportazione e ripristino](https://github.com/Teo230/civix/wiki/19-Backup-e-aggiornamenti) | Esporta il JSON, modifica un dato di prova e ripristina l’archivio dalla schermata amministrativa. L’account resta invariato. |
| [6. Uso mobile](https://github.com/Teo230/civix/wiki/20-Interfaccia-e-accessibilita) | Prova i temi chiaro, scuro e automatico, la navigazione mobile e la PWA. L’app richiede una connessione. |

### Aggiornare una prova precedente

- **Dalla demo 0.1.x** — usa il Compose della nuova versione e prepara il file `.env` come indicato nella [guida Docker](https://github.com/Teo230/civix/blob/0.2.0/README.md#installazione-su-linux-amd64-e-arm64). La demo 0.1.x non aveva dati associativi da migrare.
- **Da una build intermedia della 0.2.0** — usa la stringa completa `ConnectionStrings:Civix`. Il servizio genera il codice del wizard. Le precedenti sezioni `Database` e `Setup` e le opzioni `Civix:SecureCookies` e `Civix:SourceUrl` non servono più. Un database già configurato conserva il suo amministratore. Prima di aggiornare salva database, allegati, configurazione e chiavi.

### Per chi sviluppa

La [solution](https://github.com/Teo230/civix/blob/0.2.0/Civix.slnx) separa dominio, casi d’uso, infrastruttura, migrazioni PostgreSQL, host Blazor e componenti Razor. I [controlli automatici della release](https://github.com/Teo230/civix/actions/runs/50883297743) hanno superato le prove .NET, la verifica di formattazione, gli scenari Docker sulle due architetture e l’installazione del servizio Windows.

La [0.3.0](https://github.com/Teo230/civix/wiki/Civix-0.3.0) aggiunge inviti ai volontari e permessi sui recapiti. Consulta la [procedura di aggiornamento](https://github.com/Teo230/civix/wiki/Civix-0.3.0#aggiornare-dalla-020) per mantenere account, password e ruoli.

---

[Indice](https://github.com/Teo230/civix/wiki) · [Installazione e debug](https://github.com/Teo230/civix/wiki/21-Architettura-e-installazione) · [Release](https://github.com/Teo230/civix/releases)
