# Classi e interfacce

Per ogni tipo: responsabilita e, dove utile, il principio collegato.

## Personaggi (`model.characters`)

| Tipo | Responsabilita |
| --- | --- |
| `Character` | Contratto di un combattente: statistiche, danno, cura, vita e azione di combattimento. |
| `AbstractCharacter` | Classe astratta con la parte comune: nome, HP, statistiche, validazione e osservatori. Dichiara il metodo astratto `getRole()`. I costruttori sono `protected`. |
| `Hero`, `Enemy` | Sottoclassi concrete: si distinguono per il `CharacterRole`. Separano eroi e nemici, che prima erano la stessa classe. |
| `CharacterRole` | Enum dei ruoli (eroe, nemico). |
| `CharacterDecorator` | Decorator astratto: avvolge un `Character` e delega tutto. Le sottoclassi cambiano un solo comportamento. |

## Combattimento (`model.combat`)

| Tipo | Responsabilita |
| --- | --- |
| `CombatAction` | Strategia di attacco di un personaggio. `BasicAttack` e `CriticalAttack` sono le implementazioni (**OCP**: un nuovo attacco non modifica i personaggi). |
| `PlayerAction` | Interfaccia di un'azione del giocatore: `getName`, `isAvailable`, `execute`, `protect`. Implementazioni: `AttackAction`, `DefendAction`, `UsePotionAction`. `Battle` non contiene piu' una catena di `if` (**OCP**). |
| `ActionOutcome` | Record: effetto di un'azione del giocatore (danno e/o cura). |
| `ActionResult` | Record: esito di un attacco (danno grezzo, danno inflitto, critico). |
| `TurnResult` | Record: esito di un turno intero. |
| `Battle`, `BattleState` | Un singolo scontro: ordine del turno, pozioni residue, stato (in corso, eroe vince, eroe perde). |
| `GuardedCharacter` | Decorator interno al package usato da `DefendAction`: dimezza il danno ricevuto in quel turno. |

## Gioco e controller

| Tipo | Responsabilita |
| --- | --- |
| `GameSession`, `GameState` | Stato globale: ondata corrente, transizioni valide (nuova ondata, vittoria, sconfitta), notifica degli osservatori. `restore()` ricrea una sessione salvata. |
| `GameController` | API per qualsiasi interfaccia. Riceve l'elenco di `PlayerAction` dall'esterno, quindi aggiungerne una non richiede modifiche. |
| `Observer` | Interfaccia con un solo metodo `update()`, implementata dalla vista. |

## Creazione di nemici ed eroi (`model.factories`)

| Tipo | Responsabilita |
| --- | --- |
| `EnemyProvider`, `EnemyFactory` | Contratto e implementazione per creare il nemico di un'ondata: sceglie un tipo a caso dal catalogo (**DIP**: `GameSession` dipende solo dal contratto). |
| `EnemyTemplate` | Record con statistiche di partenza, crescita per livello e strategia di attacco di un tipo di nemico. |
| `EnemyCatalog` | `Map` dei tipi di nemico per nome. `standard()` ha Goblin, Orco e Golem di Pietra. |
| `HeroClass` | Classe selezionabile dal giocatore. `equals`/`hashCode` sul nome. |
| `HeroCatalog` | `Map` delle classi per nome; `getClassesByToughness()` le ordina con uno stream. |

## Persistenza (`model.persistence`)

| Tipo | Responsabilita |
| --- | --- |
| `GameRepository`, `JsonGameRepository` | Contratto e implementazione JSON. |
| `GameSaveData`, `CharacterSaveData` | DTO serializzabili senza logica di dominio. |
| `CombatActionAdapter` | Adapter Gson (`JsonSerializer` e `JsonDeserializer`) per `CombatAction`: sceglie il codec e scrive/legge il campo `type`. |
| `CombatActionCodec` | Interfaccia: sa tradurre un tipo di azione in JSON e viceversa. `BasicAttackCodec` e `CriticalAttackCodec`. |
| `PersistenceException` | Errore esplicito di lettura o scrittura. |

## Vista (`view`)

| Tipo | Responsabilita |
| --- | --- |
| `game.fxml` | Layout dell'interfaccia. |
| `GameViewController` | Controller FXML: inoltra i comandi, e' un `Observer` e aggiorna i widget. |
| `BattleLogFormatter` | Testi del registro e delle etichette, riusabile da altre interfacce e testabile senza GUI. |

## Scelte consapevoli

- `AbstractCharacter` e' una classe astratta perche' eroi e nemici condividono dati e
  validazione, ma hanno un ruolo diverso.
- I decorator servono dove un comportamento cambia solo per un turno (la difesa), senza
  toccare `Hero`.
- I cataloghi sono dati (`Map`), non `switch`: aggiungere un tipo significa descriverlo.
