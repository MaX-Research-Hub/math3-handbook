---
title: Relazioni, funzioni e i numeri naturali dentro ZFC
source: content/F3-set-theory/02-relations-naturals/index.md
source_hash: "20255677"
translator: agent
reviewed_by: ""
---

Il Capitolo 1 ha dato gli assiomi di ZFC, e ogni oggetto della teoria è un insieme. Ma F1 usava più di semplici insiemi. Usava coppie ordinate, funzioni, relazioni e numeri naturali, e prendeva ciascuno di essi come una nuova specie di oggetto con le proprie regole. Questo capitolo trasforma ciascuno di essi in un insieme. Una coppia diventa l'insieme $\{\{a\}, \{a, b\}\}$, una funzione diventa un insieme di coppie, e i numeri naturali diventano gli insiemi della @fig:zrel-opening: $0 = \emptyset$, e ogni numero è l'insieme dei numeri che lo precedono.

::: figure fig:zrel-opening {fig=f3-zrel-opening width=0.85}
Il numero naturale 4 come insieme. Ogni casella è un insieme, e le caselle al suo interno sono i suoi elementi. La casella 4 contiene le caselle 0, 1, 2 e 3, la casella 3 contiene 0, 1 e 2, e così via fino alla casella 0, che è vuota. Quindi $4 = \{0, 1, 2, 3\}$, e ogni numero naturale è l'insieme dei numeri naturali che lo precedono.
:::

Perché fare tutto questo lavoro? Ci sono due motivi. Primo, mostra che gli assiomi sono sufficienti: ogni oggetto di F1 esiste in ZFC, quindi ogni teorema di F1 è un teorema di ZFC. Secondo, le costruzioni di questo capitolo sono il modello per il resto del libro. I numeri naturali della Sezione 2.4 sono i primi ordinali del Capitolo 3, e il teorema di ricorsione della Sezione 2.5 diventa la ricorsione transfinita del Capitolo 4.

Il capitolo procede dalle coppie alle relazioni e alle funzioni, poi ai numeri naturali con induzione, ricorsione e aritmetica. Si conclude con gli interi, i razionali e i reali, ciascuno costruito come insieme, e con gli stessi oggetti in Lean.

## Obiettivi

Dopo questo capitolo saprai:

- definire la coppia ordinata come insieme e dimostrarne la proprietà principale;
- costruire prodotti, relazioni, funzioni e l'insieme $B^A$ di tutte le funzioni da $A$ a $B$ con gli assiomi di ZFC;
- distinguere gli insiemi transitivi dagli insiemi che non lo sono;
- definire $\omega$ e i numeri naturali di von Neumann, e dimostrarne proprietà per induzione;
- dimostrare il teorema di ricorsione in ZF, e definire addizione e moltiplicazione per ricorsione;
- dimostrare che l'ordine dei numeri naturali è la relazione $\in$;
- descrivere come $\mathbb{Z}$, $\mathbb{Q}$ e $\mathbb{R}$ sono costruiti come insiemi;
- leggere coppie, prodotti, funzioni e numeri naturali in Mathlib.

## Prerequisiti

Hai bisogno del Capitolo 1, in particolare degli assiomi delle Sezioni da 1.3 a 1.6. Da F1 ti servono le coppie ordinate e i prodotti (@def:sets-ordered-pair, @def:cartesian-product), le funzioni e le relazioni (F1, Capitoli 5 e 6), e l'induzione (F1, Capitolo 7). Ti servono anche i sistemi di Peano e il teorema di ricorsione di F1, Capitolo 11 (@def:peano-system, @thm:recursion-theorem). La Sezione 2.8 usa il Lean della Sezione 1.8.
