---
title: Note
source: content/G6-riemann-surfaces/07-abel-jacobi/notes.md
source_hash: "93676a59"
translator: agent
reviewed_by: ""
---

## Storia

Abel presentò il suo grande articolo sulle somme di integrali di funzioni algebriche all'Accademia di Parigi nell'ottobre 1826. I relatori non presentarono il loro giudizio finché Abel era in vita, e fu pubblicato nel 1841 [@abel1841]. Tratta somme di integrali di una funzione algebrica, presi nei punti in cui una curva incontra una seconda curva variabile. La @prop:ajac-trace è il caso dei differenziali olomorfi e delle curve $f = t$. Abel aveva anche trovato i due periodi dell'inversa di un integrale ellittico [@abel1827b], e Jacobi estese queste funzioni in serie theta [@jacobi1829].

Nel 1832 Jacobi si chiese come invertire gli integrali iperellittici e diede loro il nome di Abel [@jacobi1832]. Nel 1835 dimostrò che una funzione di una variabile non può avere tre periodi indipendenti, e che si devono invertire due integrali insieme e ottenere funzioni di due variabili con quattro periodi [@jacobi1835]. L'@exr:ajac-jacobi segue questa strada. Göpel e Rosenhain risolsero il caso di genere $2$, e Weierstrass il caso iperellittico poco dopo. Riemann trattò tutte le funzioni algebriche nel 1857 [@riemann1857]. Aprì la superficie, trovò le relazioni bilineari e costruì la funzione theta di $g$ variabili a partire dai periodi.

## Dove porta

Il Capitolo 8 mostra che ogni superficie di Riemann compatta è una curva algebrica. Il Capitolo 9 dimostra il teorema di uniformizzazione, che dà una seconda dimostrazione del fatto che una superficie di genere $1$ è un toro.

In Mathlib [@mathlib2026] abbiamo trovato il reticolo dei due periodi come `PeriodPair.lattice`, la funzione `PeriodPair.weierstrassP` e la sua equazione differenziale. Non abbiamo trovato la matrice dei periodi di una superficie, la jacobiana, il teorema di Abel né il teorema di inversione.

## Altri libri

Forster [@forster1981] dimostra il teorema di Abel con le soluzioni deboli del @lem:ajac-weak-solution e ricava il teorema di inversione come facciamo noi. Farkas e Kra [@farkaskra1992] aprono la superficie e usano differenziali del terzo tipo, e trattano in dettaglio il teorema di Riemann sugli zeri della theta. Miranda [@miranda1995] dà le dimostrazioni per le curve algebriche, e McKean e Moll [@mckeanmoll1997] si fermano al genere $1$. Le lezioni di Mumford [@mumford1983] partono dalle funzioni theta.
