---
title: Il principio dei cassetti
source: content/D1-discrete-mathematics/04-pigeonhole/index.md
source_hash: "b6883bce"
translator: agent
reviewed_by: ""
---

Metti cinque lettere in quattro cassette postali. Comunque tu faccia, qualche cassetta riceve due lettere. Questo è il principio dei cassetti, incontrato in F1, Capitolo 10, come il fatto che nessuna funzione da un insieme finito più grande a uno più piccolo è iniettiva. L'enunciato è semplice, ma le sue applicazioni non lo sono. Il principio dimostra che un oggetto esiste senza dirci dove si trova, e la parte difficile di ogni dimostrazione è scegliere le scatole.

::: figure fig:pigeons {fig=d1-pigeons width=0.65}
Cinque oggetti messi in quattro scatole. Qualunque siano le frecce, qualche scatola riceve almeno due oggetti; qui è la scatola $C$, che riceve gli oggetti 3 e 4.
:::

La @fig:pigeons mostra il caso interessante più piccolo. La Sezione 1 riformula il principio e lo dimostra dalla regola della somma. La Sezione 2 dà la forma generale: quando $m$ oggetti vanno in $n$ scatole, qualche scatola riceve almeno $m/n$ di essi, con arrotondamento per eccesso. La Sezione 3 raccoglie applicazioni classiche, dalle somme di interi ai punti in un quadrato. La Sezione 4 dimostra il teorema di approssimazione di Dirichlet, che stabilisce quanto bene le frazioni con denominatori piccoli possono approssimare un numero reale. La Sezione 5 dimostra il teorema di Erdős-Szekeres: una lunga successione di numeri distinti ha una lunga sottosuccessione crescente o una lunga sottosuccessione decrescente. Un gioco di carte chiamato ordinamento a pile trova la sottosuccessione crescente più lunga. La Sezione 6 passa agli insiemi infiniti, dove il principio diventa un primo passo della teoria di Ramsey, argomento del Capitolo 14.

## Obiettivi

Dopo questo capitolo potrai:

- dimostrare il principio dei cassetti e la sua forma generale con l'arrotondamento per eccesso $\lceil m/n \rceil$, e mostrare che la stima è la migliore possibile;
- scegliere le scatole per un problema: resti, parti dispari, quadrati piccoli, intervalli;
- dimostrare il teorema di approssimazione di Dirichlet e trovare buone frazioni per un dato numero reale;
- dimostrare il teorema di Erdős-Szekeres con le coppie di etichette e con l'ordinamento a pile, e dare gli esempi che mostrano che non si può migliorare;
- trovare una sottosuccessione crescente di lunghezza massima in tempo $O(N \log N)$ con l'ordinamento a pile;
- usare il principio dei cassetti infinito per trovare sottosuccessioni monotone infinite.

## Prerequisiti

Hai bisogno del [[pigeonhole-principle|principio dei cassetti]] di F1, Capitolo 10, e della [[sum-rule|regola della somma]] del Capitolo 1. Da F1 servono le funzioni [[injective|iniettive]], gli insiemi [[finite-set|finiti]] e [[infinite-set|infiniti]], e i resti della divisione di F1, Capitolo 8. La Sezione 4 usa la parte intera $\lfloor x \rfloor$, il più grande intero minore o uguale a $x$, come in F1, Capitolo 5, e i numeri [[irrational-number|irrazionali]]. La Sezione 5 usa le [[sequence|successioni]] e le loro sottosuccessioni, definite sul momento.
