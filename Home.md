# Documentazione Progetto: UNICAM RPG Auto-Battler

**Autore:** Ahmed Muhammad Hasan  
**Corso:** Informatica per la Comunicazione Digitale, Università di Camerino (UNICAM)  
**Matricola:** 125944  

---

## 1. Descrizione del Progetto e Funzionalità
Il progetto consiste in un videogioco gestionale di tipo "Auto-Battler" a turni. L'utente gestisce un eroe che affronta ondate di nemici con difficoltà crescente. L'applicazione è dotata di un'interfaccia grafica (GUI) implementata tramite **JavaFX** e supporta il salvataggio e il caricamento dello stato della partita.

**Funzionalità principali:**
* Creazione ed equipaggiamento dinamico dell'eroe.
* Sistema di combattimento a turni contro nemici generati proceduralmente.
* Interfaccia grafica responsiva con aggiornamento in tempo reale dei punti vita (HP).
* Persistenza dei dati per salvare e caricare la partita su file JSON.

---

## 2. Architettura e Responsabilità (MVC)
Il progetto è stato rigorosamente strutturato seguendo il pattern architetturale **Model-View-Controller (MVC)**, garantendo un basso accoppiamento e un'alta coesione.

* **Model (`model`):** Contiene l'intera logica di business, le regole del gioco e lo stato dei personaggi. Il Model è completamente agnostico rispetto all'interfaccia grafica; non contiene alcuna importazione a librerie JavaFX.
* **View (`MainGUI`):** Gestisce unicamente la presentazione visiva dei dati e l'interazione con l'utente. Intercetta gli eventi (click sui bottoni) e delega l'esecuzione delle logiche al Model.
* **Controller:** Nel contesto attuale, il ruolo di controller è svolto dai gestori di eventi (Event Handlers) integrati all'interno della classe `MainGUI`, i quali istruiscono il Model in base agli input dell'utente.

---

## 3. Design Pattern Utilizzati
Per garantire flessibilità e manutenibilità del codice, sono stati implementati i seguenti Design Pattern della *Gang of Four (GoF)*:

### 3.1. Observer Pattern
* **Scopo:** Permettere alla GUI di aggiornarsi automaticamente al variare degli HP dell'eroe, mantenendo la separazione MVC.
* **Implementazione:** L'interfaccia `Observer` e il *Subject* (`BaseHero`). Quando `BaseHero` subisce danni tramite `takeDamage()`, invoca `notifyObservers()`. La `MainGUI` implementa `Observer` e aggiorna le `ProgressBar` e le `Label` di conseguenza.

### 3.2. Decorator Pattern
* **Scopo:** Aggiungere statistiche (es. potenza d'attacco) ed equipaggiamenti ai personaggi in modo dinamico a runtime, rispettando l'*Open/Closed Principle*.
* **Implementazione:** Classe astratta `CharacterDecorator` che implementa l'interfaccia `Character` e "avvolge" un oggetto `Character`. La classe concreta `Weapon` estende il decoratore sovrascrivendo `getAttackPower()`.

### 3.3. Strategy Pattern
* **Scopo:** Estrarre la logica di combattimento fuori dalle classi dei personaggi, permettendo di scambiare il tipo di attacco senza modificare il chiamante.
* **Implementazione:** Interfaccia `CombatAction` (con il metodo `execute()`). Implementazioni concrete come `BasicAttack` e `CriticalAttack` incapsulano algoritmi di danno differenti.

### 3.4. Factory Pattern
* **Scopo:** Centralizzare e incapsulare la logica di creazione dei nemici, nascondendo la complessità di istanziazione al client.
* **Implementazione:** La classe `EnemyFactory` espone il metodo `createRandomEnemy(int difficultyLevel)`, che bilancia le statistiche e seleziona le *CombatAction* in base al livello dell'ondata.

### 3.5. DAO Pattern (Data Access Object)
* **Scopo:** Astrarre il meccanismo di persistenza dei dati. La logica di gioco non deve sapere se i dati vengono salvati su File, JSON o Database.
* **Implementazione:** Interfaccia `HeroDAO` e classe concreta `JsonHeroDAO`. Separa la logica di business dall'accesso ai dati.

---

## 4. Classi e Interfacce Principali
* `Character` (Interfaccia): Contratto base per tutte le entità del gioco (eroi, nemici, decoratori). Espone i metodi getter e le azioni primarie (`takeDamage`, `isAlive`).
* `BaseHero` (Classe): Rappresenta l'entità base. Funge da *Subject* per l'Observer Pattern.
* `BattleEngine` (Classe): Direttore delle meccaniche a turni. Gestisce il flusso del combattimento valutando la sopravvivenza delle entità.
* `HeroSaveData` (DTO): *Data Transfer Object* utilizzato esclusivamente come contenitore di dati grezzi (struttura dati) da serializzare/deserializzare, evitando di serializzare la logica complessa.

---

## 5. Gestione della Persistenza
Il salvataggio dello stato del giocatore è implementato su file **JSON** utilizzando la libreria esterna **Google Gson**. 
Il sistema si appoggia al pattern DAO per invertire la dipendenza. Quando l'utente preme "Salva", il `JsonHeroDAO` mappa lo stato attuale di `Character` in un DTO (`HeroSaveData`) e lo serializza in un file `savegame.json`. Al caricamento, il DAO legge il file JSON, ricostruisce il DTO e restituisce una nuova istanza di `Character` ripristinando il corretto livello di Punti Vita tramite un metodo dedicato (`setHpForLoading`) per non innescare erroneamente gli Observer.

---

## 6. Dichiarazione di Uso di Strumenti AI
In conformità alle direttive del corso, si dichiara l'utilizzo di strumenti di Intelligenza Artificiale Generativa (LLM) durante lo sviluppo di questo progetto.

**Modalità di utilizzo:**
* **Supporto architetturale:** Consultazione per l'impostazione ottimale dei Design Pattern (in particolare per il disaccoppiamento tra Observer e JavaFX).
* **Risoluzione problemi tecnici:** Assistenza nel debugging di errori di compilazione legati allo strumento di build *Gradle* (es. incompatibilità della Configuration Cache con il plugin JavaFX) e nella correzione di errori di sintassi.
* **Documentazione:** Supporto nella formattazione Markdown e nella stesura strutturata di questa documentazione Wiki.

Il design architetturale complessivo, la logica di business, le decisioni sui pattern applicati e l'integrazione del codice rimangono opera originale dell'autore, che ha compreso, testato e validato ogni componente prima dell'inserimento nel repository.