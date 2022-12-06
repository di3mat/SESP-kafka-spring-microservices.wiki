## Avviare il progetto

Il progetto si compone di un MonoRepository GIT. Una volta scaricato il progetto e avviato i servizi è necessario avere un server Kafka in esecuzione, esposto sulla porta 9092 in locale.

### Postman

Se si utilizza Postman per l'invio di richieste, all'interno del progetto è presente una collection "SESP.postman_collection.json" importabile in postman, con all'interno le richieste già configurate con utente/password e dati richiesti per ogni API.

### H2

Il servizio SP contiene al suo interno un database In-Memory H2. E' quindi presente un endpoint che punta all'interfaccia grafica di H2:

[http://localhost:8082/sp/h2-console/](http://localhost:8082/sp/h2-console/)

Le credenziali di accesso sono:
* username: spuser
* password: sppsw

## SE

### Autenticazione e Autorizzazione

Sono presenti due tipi di utente all'interno configurati nome/password:

* nome: USER password: USER
* nome: ADMIN password: ADMIN

I diritti di scrittura sono solo per l'utente ADMIN.

### API

Il Servizio Esterno espone 4 API all'utente:

* POST /se/v1/pratica/new** : crea Pratica. Il body contiene le seguenti informazioni
> * name - text-  obbligatorio
> * surname - text- obbligatorio
> * dateOfBirth - text- obbligatorio
> * taxCode - text - obbligatorio
> * file - file PDF - obbligatorio

Response: id pratica

***

* POST /se/v1/pratica/update** : aggiorna Pratica. Il body contiene le seguenti informazioni
> * idPratica - obbligatorio
> * name -text- facoltativo
> * surname - text-  facoltativo
> * dateOfBirth - text - facoltativo
> * taxCode - text - facoltativo
> * file - file PDF - facoltativo

Response: id pratica

***

* GET /se/v1/pratica/** : mostra Pratica. Il body contiene le seguenti informazioni
> * idPratica - obbligatorio

Response: JSON contenente le informazioni della Pratica richiesta (se trovata)

***


* GET /se/v1/pratica/file/** : documento Pratica. Il body contiene le seguenti informazioni
> * idPratica - obbligatorio

Response: file PDF della pratica richiesta (se trovata)

***


## SP

### API

Il Servizio Gestione Pratiche espone 1 API all'utente:

* POST /se/v1/pratica/new** : promuovi Pratica allo stato successivo. Il body contiene:
> * id - obbligatorio
> * accepted - booleano obbligatorio per il passaggio allo stato finale
