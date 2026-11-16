# Persistenza

La partita attiva si salva in `~/.unicam-rpg/savegame.json` (non e' versionato in Git).

## Esempio di file (formato versione 2)

```json
{
  "formatVersion": 2,
  "totalWaves": 3,
  "currentWave": 1,
  "remainingPotions": 2,
  "turnNumber": 2,
  "gameState": "IN_PROGRESS",
  "hero": {
    "name": "Cavaliere",
    "hp": 90,
    "maxHp": 100,
    "attack": 18,
    "defense": 5,
    "combatAction": { "type": "BASIC" }
  },
  "enemy": {
    "name": "Orco Liv. 1",
    "hp": 47,
    "maxHp": 60,
    "attack": 12,
    "defense": 5,
    "combatAction": { "criticalChance": 0.2, "type": "CRITICAL" }
  }
}
```

## Flusso

1. `GameController.saveGame()` delega al `GameRepository`.
2. `JsonGameRepository` copia la `GameSession` nei DTO (`GameSaveData`, `CharacterSaveData`)
   e usa Gson per scriverli.
3. `GameController.loadGame()` legge il file e ricostruisce eroe e nemico.
4. `GameSession.restore()` ricrea lo scontro corrente senza generare un nemico casuale.

## Come si salvano le azioni di combattimento

Prima una catena di `instanceof` sceglieva cosa scrivere: ogni nuovo attacco obbligava
a modificare `JsonGameRepository`. Ora:

- `CombatActionAdapter` e' registrato con `GsonBuilder.registerTypeHierarchyAdapter`
  per `CombatAction` e implementa `JsonSerializer` e `JsonDeserializer`.
- In scrittura sceglie il `CombatActionCodec` che `supports()` l'azione, fa
  `encode()` e aggiunge il campo `type`.
- In lettura legge `type`, sceglie il codec con quel nome e fa `decode()`.
- Un tipo sconosciuto o mancante provoca una `JsonParseException`, che diventa una
  `PersistenceException` gestita.

Per aggiungere un attacco salvabile basta un nuovo codec (vedi
[Estendibilita e principi SOLID](Estendibilita-e-principi-SOLID)).

## Errori e versione del formato

`formatVersion` identifica il formato: un file con versione diversa e' rifiutato con
il messaggio "formato di salvataggio non supportato" (e il gioco continua). Lo stesso
vale per file assente, JSON malformato, dati incompleti o incoerenti (per esempio
uno stato di vittoria con il nemico vivo): `GameSession.restore()` valida la coerenza.

## Estendere la persistenza

`GameRepository` ha solo `save` e `load`. Un altro formato (XML, database) e' una nuova
implementazione, senza modificare controller e model.
