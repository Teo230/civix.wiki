## Primo amministratore nella 0.2.0

Su un database vuoto Civix genera un codice monouso. Chi installa il servizio lo recupera dal [registro di audit locale](https://github.com/Teo230/civix/wiki/21-Architettura-e-installazione#primo-avvio). Il codice protegge la creazione del primo account e resta valido se il servizio viene riavviato prima della fine del wizard.

1. Apri Civix in locale e inserisci il codice.
2. Scegli email e password del primo amministratore (12–128 caratteri).
3. Inserisci il nome dell’associazione e gli eventuali ruoli aggiuntivi, separati da virgole. Il ruolo **Amministratore** è sempre presente.
4. Personalizza l’identità visiva oppure completala dopo l’accesso. Alla conferma il codice viene invalidato e oscurato nel registro.

Su un database configurato usa le credenziali dell’amministratore. Nella 0.2.0 i ruoli aggiuntivi vengono salvati, ma l’accesso dei volontari è previsto per una versione successiva. Per l’istanza dimostrativa segui la procedura di [accesso su invito Cloudflare](https://github.com/Teo230/civix/wiki#accesso-alla-demo).

## Sviluppi previsti

### Invitare i volontari e gestire le credenziali

Anagrafica e account sono distinti. L’amministratore invita una persona censita e gestisce i reset senza obbligo di SMTP. Sono previsti accesso locale e OpenID Connect. La disattivazione revoca l’accesso e conserva lo storico. Il capitolo 18 disciplina le richieste di cancellazione.

### Comporre ruoli e ambiti di accesso

I ruoli predefiniti sono modificabili ed estendibili. Più ruoli cumulano i permessi per operazione e ambito, per esempio dati propri, della squadra o dell’associazione. Verificare anche sul server che chi può leggere le proprie presenze non possa cambiare quelle altrui.

Le integrazioni si configureranno dal pannello amministrativo. La 2FA resta da valutare.

---

[Indice](https://github.com/Teo230/civix/wiki) · [1. Visione del prodotto](https://github.com/Teo230/civix/wiki/01-Visione-del-prodotto) · [3. Struttura associativa](https://github.com/Teo230/civix/wiki/03-Struttura-associativa)
