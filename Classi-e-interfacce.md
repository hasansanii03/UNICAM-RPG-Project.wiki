# Classi e interfacce

| Tipo | Responsabilita |
| --- | --- |
| `Character` | Contratto di un combattente: statistiche, danno, cura, vita e azione. |
| `BaseHero` | Implementazione mutabile dei punti vita e delle statistiche base. |
| `CharacterDecorator` e `Weapon` | Decorator per aggiungere equipaggiamenti senza modificare il personaggio decorato. |
| `CombatAction` | Strategia di combattimento; `BasicAttack` e `CriticalAttack` sono implementazioni concrete. |
| `ActionResult` e `TurnResult` | Record immutabili con esito di azione e round. |
| `Battle` e `BattleState` | Gestione del round e stato dello scontro. |
| `PlayerAction` | Attacco, difesa e pozione selezionabili dal giocatore. |
| `GameSession` e `GameState` | Stato globale, ondate, transizioni valide, vittoria e sconfitta. |
| `GameController` | API usata dalle interfacce per controllare una partita. |
| `EnemyProvider` e `EnemyFactory` | Contratto e implementazione per creare nemici. |
| `GameRepository` e `JsonGameRepository` | Contratto e implementazione JSON della persistenza. |
| `GameSaveData` e `CharacterSaveData` | DTO serializzabili privi di logica di dominio. |
| `PersistenceException` | Errore esplicito di lettura o scrittura persistente. |
