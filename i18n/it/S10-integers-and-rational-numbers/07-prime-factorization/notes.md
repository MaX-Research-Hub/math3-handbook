---
title: Note
source: content/S10-integers-and-rational-numbers/07-prime-factorization/notes.md
source_hash: "bfc94696"
translator: agent
reviewed_by: ""
---

## Storia

Gli *Elementi* di Euclide, scritti in greco circa 2300 anni fa, contengono gran parte di questo capitolo. Il Libro VII, Proposizione 30, dice che se un numero primo divide il prodotto di due numeri, allora divide uno di essi [@joyce1996d]. Questa è la @prop:prm-euclid. Il Libro IX, Proposizione 20, dice che i numeri primi sono sempre più di quanti se ne possano elencare [@joyce1996b]. In altre parole, l'elenco dei numeri primi non finisce mai. L'@exr:prm-endless ti chiede di seguire il ragionamento di Euclide.

Euclide non enuncia il @thm:prm-fundamental nella forma di questo capitolo. Hardy e Wright [@hardy2008] ne danno una dimostrazione a partire dalla @prop:prm-euclid, come nella @sec:only-one-way.

::: note {for=history}
Lo sapevi? Ogni numero primo più grande di 3 viene subito prima o subito dopo un multiplo di 6. Per esempio, $5 = 6 - 1$, $7 = 6 + 1$, $23 = 24 - 1$ e $97 = 96 + 1$. Il motivo è che ogni altro numero è un multiplo di 2 o di 3. Ma non tutti i numeri di questa forma sono primi: $25 = 24 + 1$.
:::

## Dove porta questo capitolo

Il Capitolo 8 usa le scomposizioni in fattori primi per trovare il massimo comune divisore e il minimo comune multiplo di due numeri. Il Capitolo 9 le usa per ridurre le frazioni ai minimi termini. Il Capitolo 10 spiega le potenze, come $2^3$, che compaiono nelle scomposizioni. In S15 la stessa idea, cioè scomporre in fattori che non si possono scomporre ancora, si usa per espressioni come $x^2 - 9 = (x - 3) \times (x + 3)$. La dimostrazione completa della @prop:prm-euclid, con l'algoritmo di Euclide del Capitolo 8, arriva in F1. I codici che proteggono i dati su internet usano il fatto che è facile moltiplicare due grandi numeri primi, ma difficile ritrovarli dal prodotto.

## Altri libri

Rusczyk e i suoi coautori [@rusczyk2011] propongono un lungo capitolo di problemi sui numeri primi, le scomposizioni e i divisori. Kodaira [@kodaira1992] tratta il crivello e gli alberi dei fattori per studenti. Stillwell [@stillwell2010] racconta la storia dei numeri primi e del teorema. Il libro di Hardy e Wright [@hardy2008] è il classico sulla teoria dei numeri, per chi vorrà approfondire. Van de Walle e altri [@vandewalle2019] discutono come insegnare i numeri primi e i fattori con rettangoli e schieramenti.
