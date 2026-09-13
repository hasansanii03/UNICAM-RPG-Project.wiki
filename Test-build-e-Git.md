# Test, build e Git

I test JUnit coprono validazione dei combattenti, attacco base e critico,
attacco/difesa/pozione, vittoria e sconfitta, transizioni tra ondate, controller
e persistenza JSON con file assente o dati non validi.

`./gradlew build` compila ed esegue i test. Il repository include Gradle Wrapper
completo e un workflow GitHub Actions che verifica wrapper, build e test su Linux
a ogni push e pull request.

La revisione della release e' stata sviluppata sul branch
`improvement/turn-based-release`, con commit distinti per build, combattimento,
sessione, GUI, persistenza, test, CI, bugfix e documentazione.
