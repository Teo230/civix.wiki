## Esportare e ripristinare la configurazione nella 0.3.0

Il ripristino è disponibile **dopo il primo accesso**, nella pagina **Archivio configurazione** riservata all’amministratore. Su una nuova istanza completa prima il [primo avvio](https://github.com/Teo230/civix/wiki/02-Utenti-e-autorizzazioni).

1. Sull’istanza di origine scegli **Archivio configurazione → Esporta configurazione**. Conserva il file JSON in un luogo protetto.
2. Sull’istanza di destinazione esporta anche la configurazione attuale, così puoi recuperarla se necessario.
3. Nella sezione **Ripristina**, seleziona il JSON Civix (massimo 3 MiB), conferma la sostituzione e scegli **Ripristina configurazione**.
4. Verifica **Identità visiva**, **Ruoli e permessi** e la pianificazione in **Diagnostica**. Accedi con le stesse credenziali dell’istanza di destinazione.

| Il ripristino sostituisce | Restano invariati sulla destinazione |
| --- | --- |
| Denominazione, intestazione, colore, logo e favicon | Schede, account, password, criteri di accesso e provider |
| Nomi dei ruoli e pianificazione dei controlli | Permessi dei ruoli mantenuti, connessione al database, configurazione del server e chiavi |

Civix rifiuta gli archivi incompatibili e le modifiche che eliminerebbero un ruolo assegnato. Il JSON copre la configurazione associativa. Per il recupero completo conserva copie coerenti di database, allegati, configurazione e chiavi a servizi fermi.

Per installare la 0.3.0 su una precedente installazione segui la [procedura di aggiornamento dalla 0.2.0](https://github.com/Teo230/civix/wiki/Civix-0.3.0#aggiornare-dalla-020).

## Obiettivi per il backup completo

### Pianificare e verificare backup completi

Includere database, allegati, configurazioni e personalizzazioni con gestione protetta dei segreti necessari al recupero. Supportare avvio manuale, pianificazione e conservazione configurabili, directory locali e cartelle di rete montate. Verificare integrità e componenti. Registrare data, dimensione, durata, destinazione ed esito. Avvisare per errori o esecuzioni mancate.

### Ripristinare e migrare in manutenzione

Prevedere il ripristino completo in manutenzione. Prima della conferma controllare compatibilità e contenuto. Segnalare le nuove versioni stabili e lasciare l’aggiornamento Docker Compose all’amministratore. Prevedere manutenzione manuale o automatica, backup prima delle migrazioni automatiche e interruzione diagnostica su errore. Rimandare cloud e recupero selettivo.

---

[Indice](https://github.com/Teo230/civix/wiki) · [18. Sicurezza e privacy](https://github.com/Teo230/civix/wiki/18-Sicurezza-e-privacy) · [20. Interfaccia e accessibilità](https://github.com/Teo230/civix/wiki/20-Interfaccia-e-accessibilita)
