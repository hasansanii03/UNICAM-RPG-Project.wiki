# Test, build e Git

## Build e test

`./gradlew build` compila ed esegue tutti i test JUnit 5. Il repository include
Gradle Wrapper e un workflow GitHub Actions ("Compilazione") che esegue la build
su Linux a ogni push e pull request.

## Cosa coprono i test

| Classe di test | Cosa verifica |
| --- | --- |
| `AbstractCharacterTest` | validazione, danno e cura, ruolo di eroe e nemico, ripristino HP, osservatori |
| `CombatActionTest` | attacco base e critico |
| `BattleTest` | azioni (anche una nuova definita nel test), azioni non disponibili, fine dello scontro, pozioni |
| `GameSessionTest` | ondate, vittoria, sconfitta, ripristino, pozioni tra ondate, notifiche |
| `GameControllerTest` | casi d'uso senza interfaccia e notifiche agli osservatori |
| `EnemyFactoryTest` | scelta dal catalogo e scalatura dei nemici |
| `HeroCatalogTest` | classi di eroe, ordinamento con stream, `equals`/`hashCode` |
| `JsonGameRepositoryTest` | salvataggio e ripristino, file assente, JSON malformato o incoerente |
| `CombatActionAdapterTest` | tipo scritto nel JSON, tipi sconosciuti, nuovo tipo con un solo codec |
| `BattleLogFormatterTest` | testi del registro |

I test usano `assertAll` e `assertThrows` dove il caso lo richiede.

## Uso di Git

- Il miglioramento e' sul branch `improvement/oop-solid-refactoring`, creato da `main`.
- Commit piccoli e atomici, con prefisso `chore:`, `refactor:`, `feat:`, `test:` o
  `docs:`, uno per passo logico.
- Il codice e i test che devono compilare insieme stanno nello stesso commit.
- I file locali (`.vscode/`, appunti, specifica, PDF) non sono versionati.
- Le modifiche arrivano su `main` con pull request e merge commit, per mantenere la
  storia dei commit.

## Storia dei passi del miglioramento

1. pulizia dei commenti di sviluppo e dei duplicati;
2. gerarchia `AbstractCharacter` con `Hero` ed `Enemy`;
3. `PlayerAction` come interfaccia con tre implementazioni;
4. catalogo dei nemici al posto dello `switch`;
5. persistenza con adapter Gson e codec;
6. GUI con FXML, MVC e Observer;
7. pozioni con fonte unica, rimozione di `Weapon`, catalogo delle classi di eroe.
