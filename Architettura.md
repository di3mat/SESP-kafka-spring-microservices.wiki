
Un Sistema Esterno (**SE**) delega ad un Sistema Gestione Pratiche (**SP**) la creazione e il successivo ciclo di vita di una **Pratica**. 

I due sistemi sono microservizi Spring e comunicano tra loro tramite richieste HTTP e code Kafka.

Il servizio SP possiede un database In-Memory H2 per persistere i dati relativi alle Pratiche e ai loro stati.

Il servizio SE contiene il layer di autenticazione/autorizzazione utenti.

Entrambi i servizi possiedono producer e consumer per la comunicazione tramite Kafka.

![architettura](https://user-images.githubusercontent.com/81413703/205707729-571f5abd-d999-4bf1-99d1-da5c0718aa18.png)

## Contenuto GIT Repository

* SE: Microservizio Spring Boot
* SP: Microservizio Spring Boot
* SESPlib: libreria contenente le configurazioni comuni di SE e SP.
* SESP.postman_collection.json: collection per importare su Postman tutto il necessario per la simulazione in locale