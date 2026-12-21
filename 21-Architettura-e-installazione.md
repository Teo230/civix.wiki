## Provare Civix 0.2.0

La [0.2.0](https://github.com/Teo230/civix/wiki/Civix-0.2.0) è in sviluppo. Per vedere la demo ospitata segui le [istruzioni di accesso su invito Cloudflare](https://github.com/Teo230/civix/wiki#accesso-alla-demo). Per un’installazione propria scegli una delle modalità seguenti. Usa dati fittizi e completa il primo avvio in locale.

### Docker Compose su Linux AMD64 o ARM64

Servono Docker Engine, Docker Compose v2 e OpenSSL. Parti da un checkout del [branch di sviluppo](https://github.com/Teo230/civix/tree/codex/0.2.0). Dalla radice del progetto, su una nuova installazione, esegui

```bash
umask 077
test ! -e .env && printf 'CIVIX_DB_PASSWORD=%s\n' "$(openssl rand -hex 32)" > .env
docker compose up -d --build
docker compose ps
```

Conserva `.env` fuori da Git. Se esiste già, verifica la configurazione prima di avviare i container. Compose crea i servizi web e PostgreSQL con volumi persistenti per database, allegati e chiavi. Per i dettagli consulta la [guida Docker](https://github.com/Teo230/civix/blob/673b8f380a625055441fcede06b4f505594e59c701b881ce7f4e4a67b4320ecb/README.md#installazione-su-linux-amd64-e-arm64).

### Servizio Windows x64

1. Prepara PostgreSQL e PowerShell 7.3 o successivo. Prima della release puoi generare il pacchetto da un checkout pulito del branch con .NET 10 SDK e `.\windows\Publish-Windows.ps1`. Trovi `Civix-win-x64.zip` in `artifacts`. Il [workflow](https://github.com/Teo230/civix/blob/673b8f380a625055441fcede06b4f505594e59c701b881ce7f4e4a67b4320ecb/.github/workflows/demo.yml) prevede di allegare lo stesso formato di pacchetto alle release dalla 0.2.0.
2. Estrai lo ZIP. Dalla cartella estratta esegui `.\Install-Civix.ps1` in PowerShell come amministratore. Il pacchetto include il runtime .NET.
3. Per una nuova installazione locale inserisci la password di `postgres` alla richiesta. Lo script crea il database e il ruolo dedicato `civix` e configura il servizio ad avvio automatico. Se il ruolo o il database esiste già, segui la [procedura per un database esistente](https://github.com/Teo230/civix/blob/673b8f380a625055441fcede06b4f505594e59c701b881ce7f4e4a67b4320ecb/windows/README.md#database-esistente-o-remoto).

La configurazione del servizio si trova in `%ProgramData%\Civix\service.json`. Contiene la stringa di connessione. Proteggi il file e le sue copie.

### Debug con Visual Studio o .NET CLI

Usa .NET 10 e un database di sviluppo dedicato. L’esempio usa `civix_debug` sulla porta PostgreSQL esistente `5432`. Configura la stringa Npgsql completa in **Gestisci segreti utente** per `Civix.Web` con la chiave `ConnectionStrings:Civix`. La [guida allo sviluppo](https://github.com/Teo230/civix/blob/673b8f380a625055441fcede06b4f505594e59c701b881ce7f4e4a67b4320ecb/README.md#sviluppo-locale) descrive anche la preparazione del database.

Apri `Civix.slnx`, scegli **Civix.Web**, configurazione **Debug** e profilo **http** o **https**, quindi premi **F5**. Da terminale usa

```sh
dotnet run --project src/Civix.Web -c Debug
```

## Primo avvio

Civix applica le migrazioni all’avvio. Se l’associazione è già configurata accedi con l’account esistente. Su un database vuoto recupera il valore dopo `token=` dal registro di audit locale.

| Modalità | Indirizzo locale predefinito | Dove leggere il codice |
| --- | --- | --- |
| Docker Compose | `http://127.0.0.1:8080` | `docker compose exec -T web cat /data/files/audit/setup.log` |
| Servizio Windows | `http://127.0.0.1:8080` | PowerShell amministrativa con `Get-Content "$env:ProgramData\Civix\files\audit\setup.log"` |
| Debug in ambiente Development | `http://localhost:5194` oppure `https://localhost:7131` | Console di avvio. Su Windows anche `%LOCALAPPDATA%\Civix\Debug\files\audit\setup.log` |

Segui il [wizard per il primo amministratore](https://github.com/Teo230/civix/wiki/02-Utenti-e-autorizzazioni). Il codice viene oscurato alla conclusione. Per trasferire una configurazione esistente, accedi poi come amministratore e apri [Associazione](https://github.com/Teo230/civix/wiki/19-Backup-e-aggiornamenti).

## Diagnostica

Apri **Diagnostica** per verificare PostgreSQL, scrittura degli allegati e controllo periodico di integrità. Il pannello riporta gli ultimi 50 eventi operativi dell’istanza web. Per approfondire usa `docker compose logs web db` oppure il registro **Applicazione** del Visualizzatore eventi di Windows, origine **Civix**.

Per l’accesso da altri dispositivi consulta le indicazioni su [HTTPS, LAN, proxy, tunnel e VPN](https://github.com/Teo230/civix/blob/673b8f380a625055441fcede06b4f505594e59c701b881ce7f4e4a67b4320ecb/README.md#rete-e-pwa). La PWA richiede una connessione.

## Struttura della solution

Civix usa .NET 10, Blazor Interactive Server, EF Core e PostgreSQL. `Civix.Domain` contiene le entità e le regole, `Civix.Application` i casi d’uso e i contratti. `Civix.Infrastructure` gestisce persistenza, autenticazione, audit e processi in background. Lo storico EF risiede in `Civix.Migrators.PostgreSQL`. L’host `Civix.Web` usa i componenti condivisi di `Civix.UI`.

Consulta le [convenzioni del repository](https://github.com/Teo230/civix/blob/673b8f380a625055441fcede06b4f505594e59c701b881ce7f4e4a67b4320ecb/AGENTS.md), la [guida ai flussi di sviluppo](https://github.com/Teo230/civix/blob/673b8f380a625055441fcede06b4f505594e59c701b881ce7f4e4a67b4320ecb/.agents/skills/civix-development/SKILL.md) e le [verifiche automatiche](https://github.com/Teo230/civix/actions/runs/50880073387). Dalla radice esegui `dotnet test Civix.slnx` e `dotnet format whitespace Civix.slnx --no-restore --verify-no-changes`.

## Requisiti di distribuzione

Per ogni immagine ufficiale verificare la disponibilità dei sorgenti corrispondenti, la licenza AGPL-3.0-only, gli avvisi dei componenti di terzi e i metadati OCI. La procedura è descritta in [Licenza, governance e distribuzione Docker](https://github.com/Teo230/civix/wiki/Licenza-e-governance).

---

[Indice](https://github.com/Teo230/civix/wiki) · [20. Interfaccia e accessibilità](https://github.com/Teo230/civix/wiki/20-Interfaccia-e-accessibilita) · [22. Strategia di rilascio](https://github.com/Teo230/civix/wiki/22-Strategia-di-rilascio)
