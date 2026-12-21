## Cosa cambia nella 0.2.0

**Versione in sviluppo** sul branch [`codex/0.2.0`](https://github.com/Teo230/civix/tree/codex/0.2.0). Questa guida descrive la [revisione 673b8f3](https://github.com/Teo230/civix/commit/673b8f380a625055441fcede06b4f505594e59c701b881ce7f4e4a67b4320ecb). La 0.2.0 non è ancora tra le [release pubblicate](https://github.com/Teo230/civix/releases).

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

- **Dalla demo 0.1.x** — usa il Compose della nuova versione e prepara il file `.env` come indicato nella [guida Docker](https://github.com/Teo230/civix/blob/673b8f380a625055441fcede06b4f505594e59c701b881ce7f4e4a67b4320ecb/README.md#installazione-su-linux-amd64-e-arm64). La demo 0.1.x non aveva dati associativi da migrare.
- **Da una build intermedia della 0.2.0** — usa la stringa completa `ConnectionStrings:Civix`. Il servizio genera il codice del wizard. Le precedenti sezioni `Database` e `Setup` e le opzioni `Civix:SecureCookies` e `Civix:SourceUrl` non servono più. Un database già configurato conserva il suo amministratore. Prima di aggiornare salva database, allegati, configurazione e chiavi.

### Per chi sviluppa

La [solution](https://github.com/Teo230/civix/blob/673b8f380a625055441fcede06b4f505594e59c701b881ce7f4e4a67b4320ecb/Civix.slnx) separa dominio, casi d’uso, infrastruttura, migrazioni PostgreSQL, host Blazor e componenti Razor. I [controlli automatici sulla revisione documentata](https://github.com/Teo230/civix/actions/runs/50880073387) hanno superato le prove .NET, la verifica di formattazione, gli scenari Docker sulle due architetture e l’installazione del servizio Windows.

La [strategia di rilascio](https://github.com/Teo230/civix/wiki/22-Strategia-di-rilascio) distingue queste funzioni dagli sviluppi previsti, tra cui inviti ai volontari, permessi granulari, anagrafica e backup completo.

---

[Indice](https://github.com/Teo230/civix/wiki) · [Installazione e debug](https://github.com/Teo230/civix/wiki/21-Architettura-e-installazione) · [Release](https://github.com/Teo230/civix/releases)
