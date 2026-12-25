---
title: Note
source: content/S10-integers-and-rational-numbers/08-gcd-lcm/notes.md
source_hash: "10125130"
translator: agent
reviewed_by: ""
---

## Storia

L'algoritmo di Euclide si trova nel Libro VII degli *Elementi*. La Proposizione 1 lo usa per decidere se due numeri sono «primi tra loro», proprio come li chiamiamo noi. La Proposizione 2 lo usa per trovare la massima misura comune di due numeri, il nostro massimo comune divisore [@joyce1996d]. Euclide sottrae più volte il numero più piccolo dal più grande, come nella prima parte della @sec:euclids-method.

::: note {for=history}
Lo sapevi? L'algoritmo di Euclide richiede molti passi con due numeri vicini nell'elenco 1, 1, 2, 3, 5, 8, 13, 21, ... Ogni numero di questo elenco è la somma dei due precedenti. Prova $\gcd(21, 13)$: ogni quoziente tranne l'ultimo è 1, e l'algoritmo richiede 6 divisioni. I quadrati della @fig:gcl-squares per un rettangolo di 13 per 8 hanno i lati 8, 5, 3, 2, 1 e 1.
:::

## Dove porta questo capitolo

Il Capitolo 9 usa il massimo comune divisore per ridurre ai minimi termini le frazioni negative, e il minimo comune multiplo per sommarle. In S15 le stesse idee si applicano alle espressioni: il massimo comune divisore di $6x^2$ e $9x$ è $3x$. In F1, l'algoritmo di Euclide eseguito al contrario scrive $\gcd(a, b)$ come $a \times x + b \times y$ con numeri interi $x$ e $y$. Questo porta alla dimostrazione del fatto sui numeri primi del Capitolo 7 e all'aritmetica dei resti.

## Altri libri

Rusczyk e i suoi coautori [@rusczyk2011] propongono molti problemi sul massimo comune divisore e sul minimo comune multiplo, con autobus, ingranaggi e piastrelle. Kodaira [@kodaira1992] usa le scomposizioni in fattori primi per trovare entrambi. Hardy e Wright [@hardy2008] presentano l'algoritmo di Euclide e la sua teoria per chi vorrà approfondire. Stillwell [@stillwell2010] colloca l'algoritmo di Euclide nella storia della teoria dei numeri. Van de Walle e altri [@vandewalle2019] discutono come insegnare i divisori comuni e i multipli comuni con le figure.
