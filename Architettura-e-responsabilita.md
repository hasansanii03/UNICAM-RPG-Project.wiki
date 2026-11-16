# Architettura e responsabilita

Il progetto segue il modello **MVC**. Il model non dipende da JavaFX; Gson e'
usato solo nel package di persistenza.

```mermaid
flowchart LR
    subgraph View
        FXML[game.fxml]
        GVC[GameViewController]
        BLF[BattleLogFormatter]
    end
    subgraph Controller
        GC[GameController]
    end
    subgraph Model
        GS[GameSession]
        B[Battle]
        CH[Character, CombatAction, PlayerAction]
        EP[EnemyProvider]
    end
    subgraph Persistenza
        GR[GameRepository]
        JR[JsonGameRepository]
    end
    FXML --- GVC
    GVC --> GC
    GVC --> BLF
    GC --> GS
    GS --> B
    B --> CH
    GS --> EP
    GC --> GR
    JR -.implementa.-> GR
    GS -. notifica Observer .-> GC
    GC -. notifica Observer .-> GVC
```

## Responsabilita dei livelli

- **View** (`view`, `game.fxml`): `game.fxml` descrive il layout. `GameViewController`
  inoltra i comandi del giocatore a `GameController` e si ridisegna quando riceve
  `update()`. `BattleLogFormatter` trasforma gli esiti del model in testo e non usa JavaFX.
- **Controller** (`GameController`): API usata da qualsiasi interfaccia (nuova
  partita, azione, prossima ondata, salva, carica) e inoltro delle notifiche.
- **Model** (`model.*`): regole del gioco. `GameSession` possiede lo stato globale
  (ondata, stato, scontro corrente); `Battle` risolve un turno.
- **Persistenza** (`model.persistence`): traduce la sessione in JSON e viceversa.
- **Composition root** (`MainGUI`): sceglie le implementazioni concrete (catalogo
  nemici, repository JSON, catalogo eroi) e le consegna alla vista. Non contiene widget.

## Observer: come la vista resta aggiornata

`GameSession` avvisa i suoi osservatori dopo ogni turno e ogni nuova ondata.
`GameController` si registra sulla sessione e inoltra gli avvisi, e li invia anche
quando la sessione viene sostituita (nuova partita, caricamento). La vista si
registra una sola volta sul controller, quindi non deve sapere quale sessione e'
attiva.

## Un turno di gioco

```mermaid
sequenceDiagram
    actor G as Giocatore
    participant V as GameViewController
    participant C as GameController
    participant S as GameSession
    participant B as Battle
    participant A as PlayerAction
    G->>V: clic su un'azione
    V->>C: submitAction(azione)
    C->>S: executePlayerAction(azione)
    S->>B: executeTurn(azione)
    B->>A: isAvailable(battle), execute(battle)
    A-->>B: ActionOutcome
    B->>B: il nemico risponde (CombatAction)
    B-->>S: TurnResult
    S-->>V: update() (Observer)
    V->>V: BattleLogFormatter scrive il registro
```

`Battle` non sa quali azioni esistano: chiama solo i metodi di `PlayerAction`.

## Gerarchia dei personaggi

```mermaid
classDiagram
    class Character {
        <<interface>>
        getName() getHp() getMaxHp()
        getAttackPower() getDefense()
        takeDamage(int) heal(int)
        getCombatAction()
    }
    class AbstractCharacter {
        <<abstract>>
        getRole()* CharacterRole
    }
    class Hero
    class Enemy
    class CharacterDecorator
    class GuardedCharacter
    Character <|.. AbstractCharacter
    AbstractCharacter <|-- Hero
    AbstractCharacter <|-- Enemy
    Character <|.. CharacterDecorator
    CharacterDecorator <|-- GuardedCharacter
    CharacterDecorator o-- Character
```
