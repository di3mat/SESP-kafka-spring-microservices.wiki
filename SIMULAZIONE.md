## SE (Servizio Esterno)

### API

Il Servizio Esterno si compone di un progetto Spring Boot che espone 4 API all'utente:

* POST /se/v1/pratica/new** : crea Pratica. Il body contiene le seguenti informazioni
> * name - obbligatorio
> * surname - obbligatorio
> * dateOfBirth - obbligatorio
> * taxCode - obbligatorio
> * file - obbligatorio

* POST /se/v1/pratica/update** : aggiorna Pratica. Il body contiene le seguenti informazioni
> * idPratica - obbligatorio
> * name - facoltativo
> * surname - facoltativo
> * dateOfBirth - facoltativo
> * taxCode - facoltativo
> * file - facoltativo

* GET /se/v1/pratica/** : mostra Pratica. Il body contiene le seguenti informazioni
> * idPratica - obbligatorio

* GET /se/v1/pratica/file/** : documento Pratica. Il body contiene le seguenti informazioni
> * idPratica - obbligatorio

## SP (Sistema Gestione Pratiche)

Il Servizio Esterno si compone di un progetto Spring Boot che espone 1 API all'utente:

* POST /se/v1/pratica/new** : crea Pratica. Il body contiene:
> * id - obbligatorio
> * accepted - booleano obbligatorio per il passaggio allo stato finale
