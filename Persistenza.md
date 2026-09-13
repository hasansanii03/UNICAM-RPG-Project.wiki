# Persistenza

`GameSaveData` contiene versione del formato, ondate, pozioni residue, turno,
stato della partita, eroe e nemico. `CharacterSaveData` conserva HP,
statistiche, tipo di azione e probabilita critica quando presente.

Il flusso e':

1. `GameController.saveGame()` delega al `GameRepository`.
2. `JsonGameRepository` mappa `GameSession` nei DTO e usa Gson per produrre JSON.
3. `GameController.loadGame()` ricostruisce la sessione.
4. `GameSession.restore()` ricrea la battaglia corrente senza generare un nemico
   casuale aggiuntivo.

Il file predefinito e' `~/.unicam-rpg/savegame.json` e non e' versionato in Git.
File assente, JSON malformato, incompleto o incoerente producono errori gestiti.
