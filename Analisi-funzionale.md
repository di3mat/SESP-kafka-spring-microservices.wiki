## Panoramica generale
Il progetto è un CRUD fatto sull'entità **Pratica** dove le richieste di operazioni avvengono in parallelo includendo diversi servizi esterni per il completamento.

La struttura funzionale è quindi suddivisa in due moduli: un servizio che espone delle API all'utente e un altro servizio che raccoglie e reindirizza le richieste mantenendo la persistenza dei dati.

## Pratica

L'oggetto Pratica si compone dei seguenti campi:
* Codice univoco pratica (idPratica)
* Nome
* Cognome
* Data di nascita
* Codice Fiscale
* File in formato PDF

La pratica ha un ciclo di vita che attraversa 3 stati (in ordine):
1. Creata
2. In lavorazione
3. Completata (Approvata /Rifiutata)

L'utente può aggiornare i dati relativi alla pratica solo quando essa si trova in stato "Creata".
L'aggiornamento dello stato della pratica avviene tramite servizi esterni e non è aggiornabile dall'utente. Resta comunque un informazione nota che può essere visionata.

## Operazioni 

Le operazioni che l'utente può svolgere sulle pratiche sono:

* **Creazione di una nuova Pratica**: I campi sono tutti obbligatori. L'utente riceverà un messaggio con la lista dei campi mancanti nel caso la richiesta sia incompleta (quindi rifiutata). Nel caso l'operazione sia andata a buon fine, l'utente riceverà il codice univoco generato così da rendere la pratica rintracciabile.

* **Aggiornamento di una Pratica**: Nel caso di aggiornamento, l'unico dato obbligatorio è il codice univoco della Pratica. Se non specificato, la richiesta viene rifiutata e notificata all'utente.

* **Richiesta informazioni Pratica** : oltre ai campi sopra citati, si aggiungono: il nome dell'utente che ha richiesto la creazione della pratica e lo stato corrente della pratica.

* **Download file associato alla pratica** : per questa operazione è richiesto l'invio del codice univoco. Se non è specificato, la richiesta viene rifiutata e notificato all'utente.

## NOTIFICHE
Il sistema ha una procedura di notifica che avvisa gli utenti ogni qual volta una pratica progredisce nel ciclo di vita.