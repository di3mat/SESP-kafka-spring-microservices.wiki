## Avviare il progetto

Il progetto si compone di un MonoRepository GIT. Una volta scaricato il progetto e avviato i servizi è necessario avere un server Kafka in esecuzione, esposto sulla porta 9092 in locale.

### Postman

Se si utilizza Postman per l'invio di richieste, all'interno del progetto è presente una collection "postman-api" importabile in postman, con all'interno le richieste già configurate con utente/password e dati richiesti per ogni API.

## API 

### SE

Il Servizio Esterno si compone di un progetto Spring Boot che espone 4 API all'utente:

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


### SP

Il Servizio Esterno si compone di un progetto Spring Boot che espone 1 API all'utente:

* POST /se/v1/pratica/new** : crea Pratica. Il body contiene:
> * id - obbligatorio
> * accepted - booleano obbligatorio per il passaggio allo stato finale
