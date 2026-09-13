# Architettura e responsabilita

Il progetto separa presentazione, coordinamento applicativo, dominio e
infrastruttura. Il dominio non dipende da JavaFX o Gson.

```text
MainGUI -> GameController -> GameSession -> Battle
                              |              |
                              |              +-> Character / CombatAction
                              +-> EnemyProvider

GameController -> GameRepository -> JsonGameRepository
```

- **Presentazione:** `MainGUI` invia comandi al controller e visualizza lo stato.
- **Applicazione:** `GameController` espone nuova partita, azione, prossima
  ondata, salvataggio e caricamento.
- **Dominio:** `GameSession` possiede lo stato globale; `Battle` possiede un
  singolo scontro e risolve un round.
- **Infrastruttura:** `JsonGameRepository` traduce la sessione in DTO JSON.
