# Funzionalita

## Ciclo di gioco

Una nuova partita crea Arthur, tre ondate e due pozioni. Ogni ondata genera un
nemico casuale con statistiche dipendenti dalla difficolta. La partita termina
con `VICTORY` dopo l'ultima ondata o con `DEFEAT` alla sconfitta dell'eroe.

## Azioni

- **Attacca:** l'eroe usa la propria `CombatAction`; il nemico risponde se vivo.
- **Difenditi:** l'eroe infligge un contrattacco pari al 50% dell'attacco base e
  dimezza il danno grezzo in arrivo.
- **Usa pozione:** recupera fino a 20 HP e consuma una pozione; non e' possibile
  usare una pozione a HP pieni o senza disponibilita.

`MainGUI` mostra HP di eroe e nemico, ondata, stato, pozioni e registro dello
scontro. I pulsanti vengono disabilitati quando l'azione non e' valida.
