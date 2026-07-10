# CineWeb - Sito Web Cinema Parrocchiale Dro

Questo repository contiene il codice sorgente del sito web per il Cinema Parrocchiale di Dro. 
Il sito permette agli utenti di visualizzare la programmazione attuale dei film in sala, le locandine, gli orari delle proiezioni e i prezzi dei biglietti.

## Struttura dei Branch (Git)

Il progetto è strutturato su 4 branch (ramificazioni) principali per gestire separatamente gli aggiornamenti in fase di test e la versione definitiva online.

Il progetto si interfaccia con due repository remoti:
- **`origine-ufficiale`**: Il repository ufficiale del cinema su Github (`CinemaParocchialeDro/CineWeb`).
- **`origine`**: Il repository/fork personale su Github (`LucaBoni28/cinema-dro`).

Ecco la configurazione e lo scopo di ogni branch:

### Repository Ufficiale (Cinema Parrocchiale)
Questi branch sono collegati al repository remoto `origine-ufficiale`.
- **`main`**: È il branch principale e di **produzione**. Contiene la versione del sito stabile, funzionante e attualmente online per il pubblico. Le modifiche testate e approvate vanno unite a questo branch.
- **`aggiornamenti`**: È il branch di sviluppo ufficiale. Viene utilizzato come "cantiere" per testare e implementare gli aggiornamenti strutturali del sito prima di pubblicarli online sul `main`.

### Repository Personale (LucaBoni28)
Questi branch sono collegati al repository remoto personale `origine`.
- **`main-luca`**: È il branch principale legato al profilo Github personale, funge da specchio o copia di backup personale.
- **`aggiorna-luca`**: È il branch di sviluppo personale, comodo per fare prove, esperimenti o bozze senza intaccare la repo ufficiale del cinema in alcun modo.

---
*Ricorda di verificare sempre su quale branch ti trovi (usando il comando `git branch`) prima di iniziare a scrivere nuovo codice o ad aggiornare i contenuti del sito!*
