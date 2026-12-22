## Accessi e permessi

**[Release 0.3.0](https://github.com/Teo230/civix/releases/tag/0.3.0)** · [Windows x64](https://github.com/Teo230/civix/releases/download/0.3.0/Civix-win-x64.zip) · [Docker Compose](https://github.com/Teo230/civix/releases/download/0.3.0/compose.yaml) · [Sorgenti](https://github.com/Teo230/civix/releases/download/0.3.0/civix-source.zip)

Con la 0.3.0 l’amministratore può invitare volontari già censiti, assegnare più ruoli e revocare un accesso conservando la scheda. I volontari possono aprire il profilo dalla barra in alto e consultare i recapiti autorizzati nella Rubrica.

## Da dove iniziare

| Obiettivo | Dove andare |
| --- | --- |
| Installare Civix su un database vuoto | [Installazione e primo avvio](https://github.com/Teo230/civix/wiki/21-Architettura-e-installazione). Scegli il wizard o la configurazione tramite variabili d’ambiente. |
| Creare un accesso o recuperare una password | [Volontari e accessi](https://github.com/Teo230/civix/wiki/02-Utenti-e-autorizzazioni). Consegna il codice monouso in privato. |
| Decidere chi può vedere, modificare o esportare i recapiti | [Ruoli e permessi](https://github.com/Teo230/civix/wiki/02-Utenti-e-autorizzazioni#ruoli). Controlla separatamente le tre operazioni. |
| Collegare un’identità esterna | [Autenticazione e OpenID Connect](https://github.com/Teo230/civix/wiki/18-Sicurezza-e-privacy#openid-connect). Verifica l’identificativo presso il provider. |
| Cambiare nome visualizzato e scaricare i propri dati | [Il mio profilo](https://github.com/Teo230/civix/wiki/20-Interfaccia-e-accessibilita), nella barra in alto. |

## Aggiornare dalla 0.2.0

1. Ferma il servizio e conserva una copia coerente di database, allegati, configurazione e chiavi Data Protection. L’[archivio JSON](https://github.com/Teo230/civix/wiki/19-Backup-e-aggiornamenti) copre solo la configurazione associativa.
2. **Docker Compose** — mantieni lo stesso progetto, i volumi e la password del database. Imposta `CIVIX_VERSION=0.3.0` nel file `.env` esistente. Dalla cartella dell’installazione esegui `docker compose pull web` e `docker compose up -d`. **Windows** — segui la [procedura di aggiornamento del servizio](https://github.com/Teo230/civix/blob/0.3.0/windows/README.md#aggiornamento-e-rimozione).
3. All’avvio Civix applica le migrazioni e conserva account, password e assegnazioni. Accedi di nuovo con le credenziali precedenti e controlla **Diagnostica**. I cookie della 0.2.0 non consentono di proseguire la sessione.
4. Apri **Ruoli e permessi**. I ruoli facoltativi migrati partono senza accesso ai recapiti. L’amministratore gestisce i recapiti dell’associazione. L’esportazione dei volontari è inizialmente disabilitata anche per lui.

## Verifiche e limiti

Il [workflow della release](https://github.com/Teo230/civix/actions/runs/51167144264) ha superato i 22 test .NET, incluse migrazione e revoca su PostgreSQL 17, le prove Docker su Linux AMD64 e ARM64 e l’installazione e il riavvio del servizio Windows x64. Il pacchetto pubblicato corrisponde a quello verificato sul runner.

I test OpenID Connect usano un provider simulato. Prima di abilitare un provider esterno nella tua installazione, verifica con dati fittizi che solo l’identità collegata possa accedere. Gli ambiti sono stati provati sulla rubrica. L’anagrafica completa e il registro presenze sono previsti rispettivamente nella 0.4.0 e nella 0.7.0.

[Prove per requisito](https://github.com/Teo230/civix/blob/0.3.0/docs/release-notes/0.3.0.md#verifica-dei-criteri-della-milestone) · [Milestone 0.3.0](https://github.com/Teo230/civix/milestone/2) · [Versione precedente](https://github.com/Teo230/civix/wiki/Civix-0.2.0) · [Indice](https://github.com/Teo230/civix/wiki)
