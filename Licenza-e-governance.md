## Licenza del software

Il codice originale di Civix è distribuito secondo la **GNU Affero General Public License, esclusivamente versione 3** (`AGPL-3.0-only`). La scelta vale per il codice pubblicato con questa licenza a partire dal [commit di adozione](https://github.com/Teo230/civix/commit/00507a1bc2fc4cc2a33140a29e1c78bd18752e0fc19b715bad4997ee0d5ecf6e). Nel testo GNU, l’appendice finale illustra un esempio di applicazione della licenza. La dichiarazione applicabile a Civix è quella nel [README](https://github.com/Teo230/civix/blob/main/README.md#licenza-e-comunità).

- [Testo integrale della GNU AGPLv3](https://github.com/Teo230/civix/blob/main/LICENSE)
- [Licenze e attribuzioni di terzi](https://github.com/Teo230/civix/blob/main/THIRD-PARTY-NOTICES.md)

## Per chi usa Civix

La distribuzione ufficiale è gratuita. Un’associazione può installare Civix autonomamente oppure affidarsi a un fornitore che offre hosting o assistenza a pagamento. Nel piè di pagina usa **Codice sorgente** per ottenere il codice della build ufficiale in esecuzione. Il download contiene il software, non l’anagrafica o i dati dell’associazione.

## Per chi modifica o distribuisce Civix

Se offri una versione modificata tramite rete, mantieni un accesso evidente e gratuito ai sorgenti corrispondenti per tutti gli utenti remoti. La sezione 13 non richiede una pull request verso Civix. Se distribuisci copie, conserva gli avvisi, indica le modifiche e le relative date, includi la licenza e rispetta le sezioni 4–6. Non imporre restrizioni ulteriori all’esercizio dei diritti concessi.

### Verifica della distribuzione Docker

1. Ricavare la revisione dall’etichetta OCI `org.opencontainers.image.revision`. Verificare anche `org.opencontainers.image.source`, `org.opencontainers.image.version` e `org.opencontainers.image.licenses`. Per le immagini automatiche il campo versione identifica la build tramite il tag SHA anche quando la stessa immagine viene associata a una versione numerica.
2. Generare l’archivio dalla revisione compilata, inclusi gli script necessari. Escludere segreti e dati operativi. Per installazioni derivate seguire le [istruzioni di build](https://github.com/Teo230/civix/blob/main/README.md#distribuzione-docker).
3. Verificare da una sessione ordinaria che `/sorgenti` fornisca il codice corretto. Controllare anche `/licenza` e `/attribuzioni`. Dalla [0.2.0](https://github.com/Teo230/civix/wiki/Civix-0.2.0) le build distribuite includono l’archivio della revisione compilata. Per i fork seguire le [istruzioni per una build derivata](https://github.com/Teo230/civix/blob/0.3.0/README.md#pubblicare-una-build-derivata).
4. Mettere i sorgenti a disposizione insieme ai binari. Le nuove [release ufficiali](https://github.com/Teo230/civix/releases) allegano lo ZIP, i testi di licenza e attribuzione e il file Compose. Dalla 0.2.0 è disponibile anche [Civix-win-x64.zip](https://github.com/Teo230/civix/releases/download/0.3.0/Civix-win-x64.zip) con runtime, script di installazione, guida e sorgenti. Il Compose predefinito segue `latest`. Per riprodurre una release impostare `CIVIX_VERSION` sul tag scelto.
5. Conservare termini e avvisi delle dipendenze e della base runtime. La verifica automatica dei file non sostituisce la revisione delle nuove dipendenze.

## Partecipazione e indipendenza

Il [manifesto](https://github.com/Teo230/civix/blob/main/MANIFESTO.md) spiega gli obiettivi del progetto. La [governance](https://github.com/Teo230/civix/blob/main/GOVERNANCE.md) descrive come vengono prese le decisioni. Offrire finanziamenti o servizi non attribuisce potere decisionale. Per distinguere installazioni indipendenti e distribuzione ufficiale consulta la [politica su nome e logo](https://github.com/Teo230/civix/blob/main/TRADEMARK.md).

- [Contribuire](https://github.com/Teo230/civix/blob/main/CONTRIBUTING.md) e [codice di condotta](https://github.com/Teo230/civix/blob/main/CODE_OF_CONDUCT.md)
- [Politica di sicurezza](https://github.com/Teo230/civix/blob/main/SECURITY.md) e [segnalazione privata](https://github.com/Teo230/civix/security/advisories/new)

[Indice della Wiki](https://github.com/Teo230/civix/wiki)
