## Accesso e audit nella 0.2.0

La [demo online è riservata agli invitati tramite Cloudflare](https://github.com/Teo230/civix/wiki#accesso-alla-demo). Per la propria installazione completa il [primo avvio](https://github.com/Teo230/civix/wiki/21-Architettura-e-installazione#primo-avvio) in locale prima di esporre il servizio. Il codice compare in `audit/setup.log` nella cartella degli allegati e, durante lo sviluppo, anche nella console Debug. Evita di condividere il codice, schermate della console o copie del registro.

L’accesso amministrativo protegge la diagnostica, l’esportazione e il ripristino. I cookie di autenticazione e antifalsificazione seguono lo schema della richiesta. Su HTTPS ricevono automaticamente il flag `Secure`.

## Obiettivi per le versioni successive

### Proteggere accessi, dati ed esportazioni

Configurare criteri di accesso entro limiti sicuri e recupero amministrativo da comando locale sul server. Proteggere le password con hashing dedicato e cifrare segreti dei connettori e dati riservati individuati. Applicare permessi mirati e oscuramento parziale. Le esportazioni amministrative richiedono un permesso distinto e la selezione dei campi.

### Tracciare le operazioni e le informative

Registrare creazioni, modifiche, eliminazioni, operazioni amministrative, consultazioni riservate ed esportazioni. Accesso ai registri riservato agli amministratori, conservazione configurabile. Evitare segreti nei log. Versionare informative, decorrenze e prese visione. Consentire il download dei propri dati dall’area personale.

### Gestire cancellazione e anonimizzazione

Eliminare definitivamente solo in assenza di dipendenze. Per richieste via email l’amministratore verifica, valuta i vincoli di conservazione, esamina l’anteprima, approva e registra l’esito. Considerare allegati, note, documenti, registri e ripristini. Conservare solo lo storico compatibile con l’esito della valutazione. Verificare anche la possibilità di identificazione indiretta.

---

[Indice](https://github.com/Teo230/civix/wiki) · [17. Dashboard e report](https://github.com/Teo230/civix/wiki/17-Dashboard-e-report) · [19. Backup e aggiornamenti](https://github.com/Teo230/civix/wiki/19-Backup-e-aggiornamenti)
