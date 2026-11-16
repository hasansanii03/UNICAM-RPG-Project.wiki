# Funzionalita

## Ciclo di gioco

1. Il giocatore sceglie la **classe dell'eroe** dal menu e preme "Nuova partita".
2. La partita ha tre ondate e due pozioni. Ogni ondata presenta un nemico scelto a
   caso dal catalogo (Goblin, Orco, Golem di Pietra), con HP e attacco che
   crescono con il numero dell'ondata.
3. A ogni turno il giocatore sceglie un'azione; se il nemico e' ancora vivo,
   risponde con il proprio attacco.
4. Vinto lo scontro, il pulsante "Prossima ondata" fa partire il successivo. Le
   pozioni non usate restano disponibili.
5. La partita termina con `VICTORY` dopo l'ultima ondata o con `DEFEAT` se l'eroe
   muore.

## Classi di eroe

| Classe | HP | Attacco | Difesa | Attacco di combattimento |
| --- | --- | --- | --- | --- |
| Cavaliere | 100 | 18 | 5 | base |
| Ladro | 70 | 16 | 2 | critico (30% di probabilita) |
| Guardiano | 130 | 12 | 8 | base |

## Azioni del giocatore

- **Attacca:** l'eroe usa la propria `CombatAction`.
- **Difenditi:** l'eroe contrattacca con circa la meta' dell'attacco e, in quel
  turno, subisce la meta' del danno in arrivo (arrotondata per eccesso).
- **Usa pozione:** recupera fino a 20 HP e consuma una pozione. Non e'
  disponibile a HP pieni o senza pozioni.

I pulsanti di un'azione non disponibile sono disabilitati.

## Interfaccia

La finestra mostra ondata, pozioni, stato, HP di eroe e nemico con barre, il
registro dello scontro, i pulsanti delle azioni, "Salva partita", "Carica
partita" e "Nuova partita" con la scelta della classe.

## Salvataggio

La partita si salva e si ricarica in JSON (vedi [Persistenza](Persistenza)).
