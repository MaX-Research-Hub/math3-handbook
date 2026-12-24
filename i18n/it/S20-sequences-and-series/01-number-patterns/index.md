---
title: "Regolarità nei numeri e le loro regole"
source: content/S20-sequences-and-series/01-number-patterns/index.md
source_hash: "2a3841b6"
translator: agent
reviewed_by: ""
---

Le tessere quadrate formano le figure della @fig:npt-opening. La figura 1 è una sola tessera. Ogni nuova figura aggiunge un anello di tessere attorno alla figura precedente. Le prime quattro figure usano 1, 5, 13 e 25 tessere. Quante tessere usa la figura 100?

::: figure fig:npt-opening {fig=s20-npt-opening width=0.9}
Uno schema di tessere. Ogni figura è la figura precedente con un nuovo anello di tessere più scure attorno. Le figure usano 1, 5, 13 e 25 tessere.
:::

Una regola che dà il numero di tessere a partire dal numero della figura è più veloce. I numeri aumentano di 4, poi di 8, poi di 12. Gli incrementi crescono, quindi la regola non è «aggiungi lo stesso numero ogni volta». Non è nemmeno «moltiplica per lo stesso numero», perché $\frac51 = 5$ ma $\frac{13}{5} = 2.6$. In questo capitolo impariamo a trovare regole di questo tipo e a verificarle. Impariamo anche un avvertimento: pochi numeri non bastano mai a dimostrare una regola. Nella @sec:npt-differences il numero di tessere della figura 100 si ottiene in poche righe.

::: note {for=teachers}
La @sec:npt-lists definisce una successione e i suoi termini, e tratta una successione come una funzione sui numeri interi $1, 2, 3, \dots$. La @sec:npt-formulas usa una formula per l'$n$-esimo termine: calcola i termini, stabilisce se un numero è un termine e rappresenta una successione come punti. La @sec:npt-differences dimostra che differenze costanti danno una formula di primo grado e che seconde differenze costanti danno una formula di secondo grado. La @sec:npt-many-rules dimostra che i primi termini di una successione non fissano il termine successivo, usando come esempio principale le regioni di un cerchio. La @sec:npt-behaviour definisce successioni crescenti e decrescenti e le verifica con le differenze e con i rapporti. Il capitolo non definisce il limite di una successione. Il Capitolo 10 dà un significato alla somma di infiniti termini, e N1, *Analisi*, definisce i limiti.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. scrivere i termini di una successione a partire da una formula, da una regola di passo o da uno schema, e usare la notazione $a_n$;
2. stabilire se un dato numero è un termine di una successione;
3. calcolare la successione delle differenze e le seconde differenze, e ricavarne una formula di primo grado o quadratica;
4. spiegare con un esempio perché i primi termini di una successione non fissano i termini successivi;
5. dimostrare che una successione è crescente o decrescente.

## Che cosa ti serve

Da S8, Capitoli 1-3, ti servono le regole di passo, gli schemi che crescono e la regola generale di uno schema. Da S17, Capitolo 1, ti servono le funzioni e la notazione $f(n)$ (@def:dom-function). Da S17, Capitolo 8, ti serve il polinomio interpolante (@thm:rft-interpolation). Da S15, Capitoli 6 e 8, ti serve risolvere equazioni di secondo grado (@thm:zp-zero-product, @thm:qf-formula).
