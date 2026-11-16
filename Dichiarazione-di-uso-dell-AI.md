# Dichiarazione di uso dell'AI

Nel progetto sono stati usati strumenti di AI generativa. Per la fase di
miglioramento successiva alla valutazione del docente e' stato usato
**Claude Code** (Anthropic), un assistente da riga di comando che legge ed
modifica i file del progetto.

## Prima versione e prima revisione

Strumenti di AI generativa sono stati usati come supporto tecnico e didattico per
analizzare il feedback, rivedere l'architettura, proporre refactoring per
combattimento e persistenza, stendere test, diagnosticare Gradle e JavaFX e
scrivere documentazione.

## Fase di miglioramento (Claude Code)

| Fase | Uso di Claude Code |
| --- | --- |
| Analisi | Lettura del codice e del messaggio del docente per elencare i problemi (violazioni di OCP, nemici come `BaseHero`, Observer non usato, logica nella GUI, commit concentrati) e proporre un piano a passi. |
| Preparazione del repo | Proposta di `.gitignore` e dei comandi Git. |
| Pulizia | Rimozione dei commenti di sviluppo e dei duplicati; `GuardedCharacter` come decorator. |
| Gerarchia dei personaggi | `AbstractCharacter`, `Hero`, `Enemy`, `CharacterRole`; adattamento dei test. |
| Azioni del giocatore | `PlayerAction` come interfaccia con `AttackAction`, `DefendAction`, `UsePotionAction`. |
| Cataloghi | `EnemyTemplate`, `EnemyCatalog`, `HeroClass`, `HeroCatalog`. |
| Persistenza | `CombatActionAdapter` e i codec, versione 2 del formato. |
| GUI | FXML, `GameViewController`, `BattleLogFormatter`, Observer. |
| Pulizia finale | Pozioni con fonte unica, rimozione di `Weapon`. |
| Test | Scrittura dei test dei passi sopra. |
| Documentazione | Bozze di README e di queste pagine. |

## Come e' stato usato

- L'autore ha deciso quali passi eseguire e in che ordine, e ha approvato il piano
  prima di ogni modifica.
- Claude Code ha scritto e modificato i file; l'autore ha letto le modifiche, ha
  eseguito `./gradlew build` e `./gradlew run`, e ha provato l'applicazione.
- Tutti i commit, le push e le pull request sono stati fatti dall'autore, con messaggi
  proposti da Claude Code e riletti.
- Il materiale del corso (slide e specifica) non e' stato pubblicato nel repository.

## Responsabilita

L'autore rimane responsabile delle scelte progettuali, del codice e della
consegna. L'uso dell'AI non sostituisce la comprensione delle componenti e dei
flussi descritti in questa Wiki.
