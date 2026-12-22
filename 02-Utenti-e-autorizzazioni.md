## Primo amministratore nella 0.3.0

Su un database vuoto configura l’associazione in locale prima di esporre il servizio. Per il wizard recupera il codice dal [registro di audit locale](https://github.com/Teo230/civix/wiki/21-Architettura-e-installazione#primo-avvio), inserisci email, password da 12 a 128 caratteri e denominazione. Se riavvii Civix prima della conferma, il codice resta valido. **Completa configurazione** lo invalida e lo oscura nel registro.

In alternativa, imposta insieme `CIVIX_ADMIN_EMAIL`, `CIVIX_ADMIN_PASSWORD` e `CIVIX_ASSOCIATION_NAME` nel processo web. A configurazione completata rimuovi le tre variabili. Civix crea il primo amministratore e i sei ruoli iniziali una sola volta. Cambiare queste variabili al riavvio non modifica l’account.

## Inviti, revoca e credenziali

- In **Volontari e accessi** crea la scheda prima di generare l’invito. I nomi delle squadre devono coincidere esattamente dopo la rimozione degli spazi esterni. Con la squadra vuota il permesso di squadra copre solo la propria scheda.
- Apri la scheda, inserisci l’email, seleziona almeno un ruolo e scegli **Genera invito**. Consegna il codice monouso tramite un canale privato. Non serve SMTP. Entro 30 minuti il destinatario apre **Imposta password con un codice**, sceglie la password e accede con la propria email.
- **Nuovo codice password** sostituisce il codice precedente e revoca le sessioni. La vecchia password smette subito di funzionare. Anche l’accesso federato è sospeso finché il titolare imposta una nuova password. Se il codice scade, generane un altro. **Disattiva** blocca gli accessi e invalida anche i codici pendenti. La scheda e le assegnazioni restano disponibili. Dopo la riattivazione genera un nuovo codice se necessario.
- In **Autenticazione → Criteri di accesso** imposta la lunghezza minima delle nuove password tra 12 e 64 caratteri. Il massimo è 128. Le sessioni durano da 15 a 240 minuti senza rinnovo automatico.
- Per recuperare l’accesso di un amministratore attivo esegui `dotnet Civix.Web.dll --recover-admin email@example.org` nella directory pubblicata con la connessione dell’installazione. Su Windows esegui `.\Civix.Web.exe --recover-admin email@example.org` dalla cartella dell’app con accesso a `service.json`. Anche questo recupero sospende l’accesso fino alla scelta della nuova password. Con Docker Compose usa `docker compose exec -T web dotnet Civix.Web.dll --recover-admin email@example.org`. Sostituisci l’indirizzo di esempio con quello dell’amministratore. Il comando termina dopo aver emesso un codice da usare in **Imposta password con un codice**. Non avvia il server e non crea account.

## Ruoli

Il ruolo **Amministratore** è permanente. Coordinatore, Consigliere, Contabile, Caposquadra e Volontario possono essere rinominati. In **Ruoli e permessi** puoi aggiungere ruoli fino a un totale di 24. Per eliminare un ruolo rimuovi prima tutte le sue assegnazioni, comprese quelle secondarie.

Per **Lettura** e **Modifica** scegli fra **Nessuno**, **Personale**, **Squadra** e **Associazione**. La modifica può coprire al massimo l’ambito di lettura. **Esportazione** abilita l’esportazione nell’ambito di lettura di quel ruolo.

### Esempio con due ruoli assegnati alla stessa persona

| Ruolo | Lettura | Modifica | Esportazione |
| --- | --- | --- | --- |
| Volontario | Personale | Personale | Sì |
| Caposquadra | Squadra | Nessuno | No |

Con questi permessi la persona vede i recapiti della squadra, può cambiare il proprio telefono e può esportare solo la propria scheda. Consulta [Sicurezza e privacy](https://github.com/Teo230/civix/wiki/18-Sicurezza-e-privacy).

---

[Indice](https://github.com/Teo230/civix/wiki) · [1. Visione del prodotto](https://github.com/Teo230/civix/wiki/01-Visione-del-prodotto) · [3. Struttura associativa](https://github.com/Teo230/civix/wiki/03-Struttura-associativa)
