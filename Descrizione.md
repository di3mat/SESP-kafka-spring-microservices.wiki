# SESP - h2 - kafka - spring - microservizi

### Descrizione

Un Sistema Esterno (**SE**) delega ad un Sistema Gestione Pratiche (**SP**) la creazione e il successivo ciclo di vita di una **Pratica**. 

I due sistemi sono microservizi Spring e comunicano tra loro tramite richieste HTTP e code Kafka.

Il servizio SP possiede un database In-Memory H2 per persistere i dati relativi alle Pratiche e ai loro stati.


