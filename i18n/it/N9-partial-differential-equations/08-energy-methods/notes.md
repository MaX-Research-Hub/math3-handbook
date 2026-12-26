---
title: Note
source: content/N9-partial-differential-equations/08-energy-methods/notes.md
source_hash: "181548b1"
translator: agent
reviewed_by: ""
---

## Storia

L'articolo di Hilbert cita Gauss (1839), Thomson (1847) e Dirichlet (1856) come matematici che dedussero dall'esistenza del valore minimo di un integrale l'esistenza di una funzione che assume questo valore. George Green aveva dedotto l'esistenza della sua funzione dalla fisica nel suo saggio del 1828 [@green1828]. Bernhard Riemann fece di questa deduzione il fondamento della sua dissertazione sulle funzioni di una variabile complessa [@riemann1851]. Karl Weierstrass lesse la sua obiezione all'Accademia di Berlino nel 1870 [@weierstrass1870]. Jacques Hadamard mostrò in quattro pagine che l'integrale stesso può essere infinito per valori al bordo continui [@hadamard1906b].

David Hilbert riparò il principio all'inizio del secolo. Il suo articolo, stampato per la prima volta nel 1901 in un Festschrift della società di Göttingen, tratta le superfici di Riemann e costruisce il limite di una successione minimizzante [@hilbert1904b]. Nel @thm:pne-weak l'ordine è invertito: prima uno spazio completo, poi le proprietà della soluzione. Il libro [@courant1950] è dedicato al principio e alle sue applicazioni.

Kurt Friedrichs e Hans Lewy dimostrarono nel 1928 che l'energia dà l'unicità e il dominio di dipendenza, per valori iniziali su una curva [@friedrichslewy1928]. In una nota a piè di pagina dicono che A. Rubinowicz aveva usato la stessa idea per le equazioni di Maxwell. Il loro articolo con Richard Courant sulle equazioni alle differenze è dello stesso anno [@courant1928]. John Crank e Phyllis Nicolson pubblicarono il loro schema nel 1947, per equazioni del tipo della conduzione del calore [@cranknicolson1947].

## Dove porta

Il Capitolo 9 lascia le equazioni lineari, e lì la differenza di due soluzioni non risolve nessuna equazione semplice. Il Capitolo 10 trova un sostituto dell'energia, la condizione di entropia. Il Capitolo 11 torna alle equazioni lineari con la trasformata di Fourier. N11 costruisce la teoria degli spazi alla base del @thm:pne-weak. In C15 il cono del @thm:pne-cone limita la regione da cui un segnale può essere ricevuto.

## Altri libri

[@evans2010, Sezioni 2.2.5, 2.3.4 e 2.4.3] contiene le dimostrazioni basate sull'energia per le tre equazioni, l'unicità all'indietro e il cono. [@john1982, Capitolo 5] tratta le equazioni iperboliche in dimensioni superiori. [@strauss2008, Sezioni 2.2 e 7.1] contiene l'energia di una corda e il principio di Dirichlet, con molti esercizi.

Mathlib contiene il teorema di Riesz-Fréchet come `InnerProductSpace.toDual` e il teorema di Lax e Milgram come `IsCoercive.continuousLinearEquivOfBilin` [@mathlib2026]. Il metodo dell'energia per l'equazione del calore e l'equazione delle onde non è in Mathlib.
