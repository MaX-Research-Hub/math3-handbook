---
title: Note
source: content/S13-data-and-chance/09-trees-tables/notes.md
source_hash: "f73dee6e"
translator: agent
reviewed_by: ""
---

## Storia

All'inizio del Seicento, Galileo Galilei scrisse un breve testo su un problema posto da giocatori che usavano tre dadi [@galilei1898]. La somma 9 si può scrivere come somma di tre numeri da 1 a 6 in sei modi, come $1 + 2 + 6$ e $3 + 3 + 3$, e lo stesso vale per la somma 10. Eppure i giocatori avevano notato che 10 esce un po' più spesso di 9. Galileo contò i lanci possibili di tre dadi, distinguendo i dadi tra loro, e trovò «6 volte 36, cioè 216» lanci [@galilei1898]. Di questi, 27 danno la somma 10 e solo 25 danno la somma 9. I sei modi non sono equiprobabili: $3 + 3 + 3$ si ottiene con un solo lancio, mentre $1 + 2 + 6$ si ottiene con sei.

Pochi decenni dopo, nel 1654, Pascal e Fermat discutevano di quanti lanci di due dadi servono perché convenga puntare su un doppio sei [@oconnor1996p]. Un lancio di due dadi ha 36 esiti, e un doppio sei è uno di essi, quindi la regola del prodotto è già al centro del problema.

::: note {for=history}
Lo sapevi? Il testo di Galileo non fu stampato in vita sua. La traduzione che citiamo proviene dall'edizione delle opere riunite che apparve a Firenze nel 1898 [@galilei1898].
:::

## Dove porta questo capitolo

Il Capitolo 10 usa tabelle e diagrammi ad albero per stabilire se un gioco è equo. Nell'@ex:tre-no-multiply abbiamo moltiplicato $\tfrac{2}{3}$ per $\tfrac{1}{2}$, la probabilità di un secondo gettone rosso una volta estratto il primo. Un volume successivo la chiama probabilità condizionata e mostra che le probabilità lungo un qualsiasi percorso di un albero si moltiplicano, anche quando le fasi dipendono l'una dall'altra. Un volume successivo sul conteggio usa la regola del prodotto per contare disposizioni, codici e scelte di vario tipo.

## Altri libri

Grinstead e Snell [@grinstead1997] disegnano diagrammi ad albero per le fasi e discutono dei dadi di Galileo. Rusczyk, Patrick e Boppana [@rusczyk2011] presentano molti problemi di conteggio con la regola del prodotto. Kodaira [@kodaira1992c] usa tabelle di due dadi e diagrammi ad albero per le monete in classe.
