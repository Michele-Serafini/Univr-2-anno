# Sintesi Teoria e Architettura dei Sistemi di Basi di Dati

Questa sintesi è ottimizzata per l'esame teorico (test a crocette). Include i concetti fondamentali tratti dai capitoli principali, con un'attenzione particolare alle definizioni e alle proprietà logiche.

---

## 1. Architettura dei DBMS e Basi di Dati
*   **DBMS (Database Management System):** Software per la gestione di grandi quantità di dati, persistenti e condivisi, garantendo sicurezza e integrità.
*   **Modello a 3 Livelli (ANSI/SPARC):**
    *   **Livello Fisico:** Strutture di memorizzazione (file, indici, blocchi).
    *   **Livello Logico:** Schema globale del DB (tabelle, tipi di dati, vincoli).
    *   **Livello Esterno (Viste):** Porzioni di DB visibili a specifici utenti o applicazioni.
*   **Indipendenza dei Dati:**
    *   **Fisica:** Modifiche alle strutture fisiche (es. cambio indice) non influenzano lo schema logico.
    *   **Logica:** Modifiche allo schema logico (es. aggiunta colonna) non influenzano le applicazioni (viste esterne).

## 2. Il Linguaggio SQL (Teoria)
*   **DDL (Data Definition Language):** CREATE, ALTER, DROP. Definisce la struttura.
*   **DML (Data Manipulation Language):** SELECT, INSERT, UPDATE, DELETE. Gestisce i dati.
*   **DCL (Data Control Language):** GRANT, REVOKE. Gestisce i permessi.
*   **Vincoli di Integrità:**
    *   **Primary Key:** Unicità + No NULL.
    *   **Unique:** Unicità (permette NULL).
    *   **Foreign Key (Integrità Referenziale):** Garantisce che un valore riferito esista nella tabella d'origine. Azioni: CASCADE, SET NULL, RESTRICT.
*   **NULL:** Indica valore mancante o sconosciuto. Richiede logica a 3 valori (TRUE, FALSE, UNKNOWN).

## 3. Le Transazioni (Proprietà ACID)
Una transazione è un'unità atomica di lavoro.
*   **Atomicità:** La transazione viene eseguita totalmente o per nulla (Rollback in caso di errore).
*   **Consistenza:** La transazione trasforma il DB da uno stato coerente a un altro (rispetta i vincoli).
*   **Isolamento:** Le transazioni in esecuzione non interferiscono tra loro.
*   **Durabilità:** Una volta completata (COMMIT), i cambiamenti sono permanenti, anche in caso di guasti.

## 4. Gestore della Concorrenza
Gestisce l'esecuzione parallela per massimizzare le prestazioni.
*   **Anomalie (Senza controllo):**
    *   **Aggiornamento Perduto (Lost Update):** Una modifica viene sovrascritta.
    *   **Lettura Sporca (Dirty Read):** Lettura di dati scritti da transazioni non ancora confermate.
    *   **Lettura Non Ripetibile:** Due letture dello stesso dato danno risultati diversi.
    *   **Fantasma (Phantom Read):** Nuove righe appaiono tra due letture.
*   **Protocollo 2PL (Two-Phase Locking):**
    *   **Fase 1 (Crescita):** Si acquisiscono i lock, non se ne rilasciano.
    *   **Fase 2 (Rilascio):** Si rilasciano i lock, non se ne acquisiscono altri.
    *   **Strict 2PL:** I lock esclusivi (scrittura) si tengono fino al COMMIT per evitare rollback a cascata.
*   **Lock S (Shared):** Per leggere (condiviso).
*   **Lock X (Exclusive):** Per scrivere (esclusivo).

## 5. Gestore dell'Affidabilità e Ripresa (Recovery)
*   **Guasti:** Di sistema (crash RAM), di memoria secondaria (disco).
*   **File di Log (Journal):** Registra tutte le operazioni (Old value, New value).
*   **Write-Ahead Logging (WAL):** Regola d'oro: scrivere il log su disco *prima* di modificare i dati nel DB.
*   **Undo:** Annulla transazioni attive al momento del crash (usa Old Value).
*   **Redo:** Riapplica transazioni confermate ma non ancora scritte su disco (usa New Value).
*   **Checkpoint:** Operazione periodica che forza la scrittura dei dati sporchi su disco per velocizzare il recovery.

## 6. Gestore del Buffer e Strutture di Accesso
*   **Buffer Manager:** Gestisce le pagine di memoria in RAM.
*   **Politiche di rimpiazzo:** LRU (Least Recently Used) è la più comune.
*   **Indici:** Strutture ausiliarie per velocizzare le query.
*   **B+ Tree:**
    *   Struttura bilanciata (stesso tempo di accesso per tutte le foglie).
    *   Dati solo nelle foglie.
    *   Ottimo per ricerche per intervalli (range scan) perché le foglie sono collegate.
*   **Hash Index:** Veloce per ricerche puntuali (uguaglianza), inutile per intervalli.

## 7. Ottimizzatore delle Interrogazioni
*   Il DBMS traduce SQL in Algebra Relazionale.
*   **Ottimizzazione Basata sul Costo (CBO):** Sceglie il piano con minor costo stimato (n. accessi al disco).
*   **Regole di trasformazione:**
    *   Spostare le Selezioni ($\sigma$) prima dei Join (riduce le righe subito).
    *   Spostare le Proiezioni ($\pi$) il più possibile in basso (riduce la dimensione delle righe).

## 8. Database e Programmazione (Focus Python)
Se presente una domanda su Python, probabilmente riguarda l'uso di librerie come `psycopg2` o `mysql-connector`.
*   **Connessione:** Oggetto che gestisce il canale verso il DB.
*   **Cursore (Cursor):** Oggetto che permette di inviare comandi SQL e scorrere i risultati.
*   **Workflow tipico:**
    1.  `connect(...)`
    2.  `cursor = conn.cursor()`
    3.  `cursor.execute("SELECT ...")`
    4.  `rows = cursor.fetchall()` (legge tutti i risultati) o `fetchone()` (legge una riga).
    5.  `conn.commit()` (fondamentale per confermare INSERT/UPDATE/DELETE).
    6.  `close()` (chiudere sempre cursore e connessione).
*   **Parametri:** Mai usare string f-strings per i dati (pericolo SQL Injection), usare sempre i placeholder (es. `%s` o `?`).
