# Estendibilita e principi SOLID

## Come estendere

Ogni estensione aggiunge codice, senza modificare quello che c'e' gia'.

### Un nuovo nemico

Registrare un `EnemyTemplate` in `EnemyCatalog` (nome, HP e attacco di base,
crescita per livello, difesa, attacco di combattimento):

```java
catalog.register(new EnemyTemplate("Drago", 120, 15, 12, 3, 8, BasicAttack::new));
```

`EnemyFactory` lo include da solo nella scelta casuale.

### Una nuova classe di eroe

```java
heroCatalog.register(new HeroClass("Mago", 60, 22, 1, BasicAttack::new));
```

Compare nel menu della GUI senza altre modifiche.

### Una nuova azione del giocatore

Scrivere una classe che implementa `PlayerAction` (`getName`, `isAvailable`,
`execute`, ed eventualmente `protect`) e passarla a `GameController`:

```java
new GameController(enemyProvider, 3, 2, repository,
        List.of(new AttackAction(), new DefendAction(), new UsePotionAction(), new MiaAzione()));
```

`Battle` e la GUI non cambiano: i pulsanti sono creati dall'elenco delle azioni.

### Un nuovo tipo di attacco (e il suo salvataggio)

1. Implementare `CombatAction`.
2. Implementare `CombatActionCodec` (`getType`, `supports`, `encode`, `decode`).
3. Passare il codec al costruttore `JsonGameRepository(path, codecs)`.

`CombatActionAdapter` e `JsonGameRepository` non cambiano; il test
`newActionTypeNeedsOnlyANewCodec` lo dimostra.

### Un'altra interfaccia (web, mobile, console)

Usare `GameController` e registrarsi come `Observer`. Per i testi si puo' riusare
`BattleLogFormatter`, che non dipende da JavaFX.

### Un altro formato di salvataggio

Implementare `GameRepository` (`save`, `load`).

## Principi SOLID nel codice

- **SRP:** `GameSession` (stato della partita), `Battle` (un turno), `GameController`
  (casi d'uso), `GameViewController` (widget), `BattleLogFormatter` (testi),
  `JsonGameRepository` (file) hanno un solo motivo per cambiare. `MainGUI` sceglie
  solo le implementazioni.
- **OCP:** nuove azioni, attacchi, nemici, classi e formati si aggiungono senza
  modificare `Battle`, `GameSession` o `JsonGameRepository`. Le catene di `if`,
  `switch` e `instanceof` che li selezionavano sono state eliminate.
- **LSP:** `Hero`, `Enemy` e i decorator rispettano il contratto di `Character`;
  `GuardedCharacter` cambia solo il danno subito. Il decorator `Weapon`, che
  alterava `getName()` ed era inutilizzato, e' stato rimosso.
- **ISP:** interfacce piccole e mirate: `EnemyProvider` (un metodo), `GameRepository`
  (due), `Observer` (uno), `CombatActionCodec` (quattro, tutte necessarie).
- **DIP:** `GameSession` dipende da `EnemyProvider`, `GameController` da
  `GameRepository` e dall'elenco di `PlayerAction`, non dalle classi concrete.

## Pattern usati e perche'

- **Strategy** (`CombatAction`, `PlayerAction`): il comportamento si sceglie per oggetto,
  non con `if`.
- **Decorator** (`CharacterDecorator`, `GuardedCharacter`): cambia un solo comportamento
  per un turno senza toccare `Hero`.
- **Observer** (`Observer`): il model avvisa la vista senza dipenderne.
- **Factory** (`EnemyFactory` con `EnemyCatalog`): la creazione dei nemici e' separata
  dalla sessione.
- **Adapter** (`CombatActionAdapter`): collega Gson alle azioni di combattimento.
