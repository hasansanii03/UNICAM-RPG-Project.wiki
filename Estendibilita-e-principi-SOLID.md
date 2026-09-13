# Estendibilita e principi SOLID

## Estensioni

- Una nuova azione implementa `CombatAction`.
- Un nuovo catalogo o algoritmo di generazione implementa `EnemyProvider`.
- Un database o servizio remoto implementa `GameRepository`.
- Un client web, mobile o CLI puo' usare `GameController` senza dipendere da
  JavaFX.

## Principi

- **SRP:** GUI, controller, sessione, battaglia e persistenza hanno ruoli
  distinti.
- **OCP:** nuove strategie e nuovi provider non modificano `GameSession`.
- **DIP:** la sessione dipende da `EnemyProvider`; il controller dipende da
  `GameRepository`, non dal JSON concreto.
- **ISP:** `EnemyProvider` e `GameRepository` espongono contratti piccoli.
