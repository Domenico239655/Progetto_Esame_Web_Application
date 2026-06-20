# Progetto Esame Web Application 

**Componenti del gruppo:**

* Domenico Scibilia - 239655
* Matteo Calandruccio - 240614
* Domenico Vecchio - 240414
---

GameHub Arena è una piattaforma web che unisce la gestione di librerie di videogiochi personali all'organizzazione di tornei e-sports competitivi, sviluppata con un'architettura basata su Spring Boot per il backend e Angular per il frontend e strutturata attorno a un sistema di controllo basato sui ruoli.
La piattaforma offre una chat globale e una chat di sistema, in cui si può mandare un messaggio ad un singolo Player e leggere i propri messaggi, un sistema di recensioni e classifiche. Ogni Giocatore avrà la possibilità di diventare un Organizzatore e avrà a disposizione un sistema completo di creazione, iscrizione e gestione delle competizioni.

## 1. Prerequisiti
Per eseguire questo progetto è necessario avere installato:
* Node.js 
* Angular CLI (versione 21)
* PostgreSQL
* Intellij 
* Spring Boot 3.x
* Java 17

---

## 2. Ripristino del Database
Nel repository è incluso il file `database_dump.backup` (formato custom) contenente la struttura e i dati di test.
Per ripristinarlo in locale:
1. Creare un nuovo database vuoto su pgAdmin chiamato `GameHubArena` (o qualsiasi altro nome si voglia dare, ma è consigliato questo per rimanere coerenti).
2. Eseguire il restore del file tramite pgAdmin oppure da terminale con il comando:
   `pg_restore -U [tuo_utente_postgres] -d [nome_database] database_dump.backup`

---

## 3. Avvio del Frontend (GamehubFrontend)
1. Aprire un nuovo terminale e navigare nella cartella del frontend: `cd GamehubFrontend`
2. Installare le dipendenze: 
   `npm install`
3. Avviare il server di sviluppo: 
   `ng serve --open`


---

## 4 Credenziali di Test
Per testare l'applicativo, potete utilizzare i seguenti account pre-registrati:

* **Admin -> Username : ADMIN ; password: adm123

* **Organizzatore -> Username: Organizer; password: org789

* **Giocatore -> Username: PLAYER1; password: plr340

* **Giocatore -> Username: PLAYER2; password: plr666

* **Giocatore -> Username: PLAYER3; password: plr123

## 5. Note sul funzionamento:

* Per i giochi -> ORGANIZER e PLAYER non hanno la possibilità di includere giochi 	nell'arena tramite l'api RAWG, solo un profilo ADMIN può cercare nel catalogo di RAWG e includere i giochi nell'arena.
I giochi visti in “Catalogo” di PLAYER e ORGANIZER sono presi dalla libreria dell’ADMIN che sarà quindi colui che gestirà i giochi presenti nell’arena

* Per i tornei -> solo ORGANIZER può organizzare i tornei, ADMIN e PLAYER non possono organizzare tornei

* Quando verrà fatta la registrazione, l'utente verrà registrato solo ed esclusivamente come player, potra avere una promozione dall'ADMIN, tramite l'admin-pannel che si trova cliccando l'username dell’utente in alto a destra, accedendo ci sarà un pulsante "Promuovi a Organizer"

* Funzione ban -> L'Admin ha la possibilità di bannare altri utenti, tramite il pulsante "Ban", l'utente bannato non avrà la possibilità di entrare nell'applicazione fin quando l'admin non deciderà di togliere il ban dal profilo tramite l'opzione "Rimuovi Ban"

## 6. BUG:
*  Dopo aver finito le chiamate API di RAWG purtroppo abbiamo riscontrato che il testo nelle descrizioni dei Giochi è in Inlgese, mentre prima era in Italiano, e purtroppo non siamo riusciti a risolvere questa cosa
 