---
title: Riepilogo
source: content/D11-olympiad-combinatorics/12-games/summary.md
source_hash: "662ce2da"
translator: agent
reviewed_by: ""
---

- In un gioco imparziale finito con vittoria normale uno dei giocatori ha una strategia vincente. Le posizioni P sono quelle da cui vince il giocatore che ha mosso per ultimo. Nessuna mossa porta da una posizione P a una posizione P, e da ogni altra posizione qualche mossa porta a una posizione P (@thm:cgt-zermelo). Un gioco di sottrazione si risolve etichettando i mucchi in ordine, e nel gioco dei mucchi del Putnam 2006 ci sono infinite posizioni P, grazie a una fila di numeri composti (@prop:cgt-prime-heap).
- Una strategia di accoppiamento risponde a ogni mossa con quella accoppiata, e così mantiene una classe di buone posizioni. Vince con le monete sul tavolo rotondo (@prop:cgt-round-table) e con i pioli del Putnam 2020 (@prop:cgt-pegs). Una mossa che crea due minacce insieme vince nel gioco del poliedro del Putnam 2002 (@prop:cgt-polyhedron).
- Il furto della strategia mostra che il secondo giocatore non può avere una strategia vincente quando una mossa in più non nuoce mai. Il primo giocatore vince a Chomp (@thm:cgt-chomp) e a Hex (@prop:cgt-hex-first), e il primo giocatore non perde a tris su qualsiasi scacchiera (@prop:cgt-tic-tac-toe), e tutto questo senza conoscere la strategia.
- Una posizione di Nim è una posizione P esattamente quando la nim-somma dei mucchi è 0, e la mossa vincente riduce un mucchio $a_i$ a $a_i \oplus s$ (@thm:cgt-bouton).
- Il valore di Grundy di una posizione è il mex dei valori delle sue opzioni, ed è 0 esattamente nelle posizioni P (@lem:cgt-grundy-zero). Il valore di una somma di giochi è la nim-somma dei valori delle parti (@thm:cgt-sprague-grundy). Quindi ogni posizione di un gioco imparziale finito si comporta nelle somme come un singolo mucchio di Nim.
- I valori di un gioco di sottrazione sono alla fine periodici (@lem:cgt-subtraction-period). I valori di Kayles hanno periodo 12 da 71 in poi. Le posizioni P del gioco di Wythoff sono le coppie $(\lfloor k \phi \rfloor, \lfloor k \phi^2 \rfloor)$ e le loro immagini speculari (@prop:cgt-wythoff).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $a \oplus b$ | la nim-somma di $a$ e $b$: le loro cifre binarie sommate senza riporto | @sec:cgt-nim |
| $\operatorname{mex} S$ | il più piccolo numero naturale non appartenente all'insieme finito $S$ | @sec:cgt-sprague-grundy |
| $\mathcal{G}(x)$ | il valore di Grundy della posizione $x$ | @sec:cgt-sprague-grundy |
| $\phi$ | il rapporto aureo $(1 + \sqrt{5})/2$ | @sec:cgt-computing |
