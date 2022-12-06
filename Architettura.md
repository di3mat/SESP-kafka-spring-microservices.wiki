## Panoramica generale

Un Sistema Esterno (**SE**) delega ad un Sistema Gestione Pratiche (**SP**) la creazione e il successivo ciclo di vita di una **Pratica**. 

I due sistemi sono microservizi Spring e comunicano tra loro tramite richieste HTTP e code Kafka.

Il servizio SP possiede un database In-Memory H2 per persistere i dati relativi alle Pratiche e ai loro stati.

Il servizio SE contiene il layer di autenticazione/autorizzazione utenti.

Entrambi i servizi possiedono producer e consumer per la comunicazione tramite Kafka.

![architettura](https://user-images.githubusercontent.com/81413703/205707729-571f5abd-d999-4bf1-99d1-da5c0718aa18.png)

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

### Security

Il sistema esterno è coperto da autenticazione con password criptata tramite BCryptEncoder. Contiene un InMemoryUserDetailsManager con all'interno due utenti: ADMIN e USER. Soltanto l'utente ADMIN è abilitato ad accedere alle API HTTP:POST.