## Accesso e dati nella 0.3.0

Completa il [primo avvio](https://github.com/Teo230/civix/wiki/02-Utenti-e-autorizzazioni) in locale. Evita di condividere il registro di audit o schermate della console di sviluppo. Tieni privati il codice del wizard e i codici di attivazione. Usa HTTPS per gli accessi in rete. Civix usa il servizio di hashing di ASP.NET Core Identity per le password e conserva solo l’impronta dei codici di attivazione.

L’accesso amministrativo protegge la diagnostica, l’esportazione della configurazione e il ripristino. I cookie di autenticazione e antifalsificazione seguono lo schema della richiesta. Su HTTPS ricevono il flag `Secure`.

## Permessi ed esportazioni

Apri **Ruoli e permessi**. Per ciascuna operazione vale l’ambito più ampio tra i ruoli assegnati. La modifica può estendersi al massimo quanto la lettura. I telefoni altrui sono parzialmente oscurati per chi ha la sola lettura. I telefoni e il segreto del provider sono cifrati con Data Protection. Proteggi le chiavi e mantienile disponibili durante gli aggiornamenti. Nome, squadra ed email restano in chiaro nel database.

Il pulsante **Il mio profilo** in alto apre le informazioni personali. Il nome visualizzato sulla barra è indipendente dalla scheda del volontario. Lascia il campo vuoto per tornare alla dicitura iniziale. La modifica del telefono segue i permessi della rubrica. **Scarica i miei dati** usa l’identità della sessione.

In **Rubrica**, **Esporta volontari** richiede il permesso distinto di esportazione e almeno un campo selezionato. Scegli i campi e premi **Esporta JSON**. Il file JSON contiene i valori completi per le sole schede comprese nell’ambito di lettura dei ruoli con esportazione attiva. Ad esempio, con un ruolo che esporta i soli dati personali e un secondo che legge la squadra, il file contiene solo la propria scheda. Assegna questo permesso solo a chi può ricevere i dati senza oscuramento.

## OpenID Connect

Usa un’origine HTTPS. Registra un client web sul provider con flusso authorization code e PKCE e URL di ritorno `https://<host>/signin-oidc`. Configura issuer HTTPS esatto, ID client e segreto in **Autenticazione**. In **Volontari e accessi**, verifica l’identificativo stabile `sub` presso il provider prima di collegarlo alla scheda. L’account deve aver completato l’attivazione locale. Civix usa la coppia issuer e subject e mantiene i ruoli locali. Se il provider cambia durante l’accesso, ripeti l’operazione con la configurazione corrente. Disabilitare il provider interrompe i nuovi accessi federati. Per revocare anche le sessioni di un account disattivalo.

Per collaudare un provider esterno, prova un’identità collegata e una estranea su un’installazione di prova. Solo la prima deve ottenere una sessione. I [test della 0.3.0](https://github.com/Teo230/civix/wiki/Civix-0.3.0#verifiche-e-limiti) usano un provider simulato.

## Obiettivi per le versioni successive

La 2FA resta da valutare. La disattivazione di un account conserva la scheda del volontario. Le procedure di cancellazione e anonimizzazione descritte sotto sono pianificate.

### Tracciare le operazioni e le informative

Registrare creazioni, modifiche, eliminazioni, operazioni amministrative, consultazioni riservate ed esportazioni. Accesso ai registri riservato agli amministratori, conservazione configurabile. Evitare segreti nei log. Versionare informative, decorrenze e prese visione.

### Gestire cancellazione e anonimizzazione

Eliminare definitivamente solo in assenza di dipendenze. Per richieste via email l’amministratore verifica, valuta i vincoli di conservazione, esamina l’anteprima, approva e registra l’esito. Considerare allegati, note, documenti, registri e ripristini. Conservare solo lo storico compatibile con l’esito della valutazione. Verificare anche la possibilità di identificazione indiretta.

---

[Indice](https://github.com/Teo230/civix/wiki) · [17. Dashboard e report](https://github.com/Teo230/civix/wiki/17-Dashboard-e-report) · [19. Backup e aggiornamenti](https://github.com/Teo230/civix/wiki/19-Backup-e-aggiornamenti)
