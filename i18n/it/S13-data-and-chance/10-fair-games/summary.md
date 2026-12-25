---
title: Riepilogo
source: content/S13-data-and-chance/10-fair-games/summary.md
source_hash: "0394874b"
translator: agent
reviewed_by: ""
---

- All'inizio del capitolo, Mai pensava che il gioco dei prodotti fosse equo perché i prodotti sono pari o dispari. Ma 27 delle 36 coppie di due dadi danno un prodotto pari, quindi Mai vince con probabilità $\tfrac{3}{4}$.
- Un gioco equo è un gioco in cui ogni giocatore ha la stessa probabilità di vincere. Con due giocatori e nessun pareggio, questo significa che ogni giocatore vince con probabilità $\tfrac{1}{2}$ (@prop:fair-half).
- Per decidere se un gioco è equo, elenca gli esiti equiprobabili in una tabella o in un diagramma ad albero. I tipi di risultato non sono sempre equiprobabili.
- Il valore atteso della vincita è $E = p_1 \times w_1 + \ldots + p_k \times w_k$: ogni vincita è moltiplicata per la sua probabilità, e i prodotti si sommano.
- La vincita media per partita su $n$ partite è la stessa somma con le frequenze relative $\tfrac{f_i}{n}$ al posto delle probabilità (@prop:fair-mean). Con molte partite questo valore si stabilizza vicino a $E$.
- Il valore atteso non è la vincita di una singola partita. Il gioco del dado ha $E = 3.5$, ma nessuna partita paga 3.5.
- Il prezzo equo di un gioco è il suo valore atteso. Al prezzo equo, i guadagni e le perdite attesi del giocatore si bilanciano (@prop:fair-balance).
- Un gioco non equo tra due giocatori diventa equo assegnando punti nel rapporto $q : p$ (@prop:fair-points).
- Una moneta non ha memoria: dopo qualsiasi sequenza di risultati, il lancio successivo dà testa con probabilità $\tfrac{1}{2}$ (@prop:fair-memory).
- Una serie è un blocco di risultati uguali. Nei lanci veri c'è circa un cambiamento ogni due coppie di risultati vicini, e le serie lunghe sono frequenti.

## Simboli

- $E$: il valore atteso della vincita di un gioco.
- $w_1, \ldots, w_k$ e $p_1, \ldots, p_k$: le vincite possibili di un gioco e le loro probabilità.
- $f_i$: il numero di partite, su $n$, con vincita $w_i$.
- $c$: il prezzo di un gioco.
- $G$ e $L$: il guadagno atteso e la perdita attesa del giocatore al prezzo $c$.
