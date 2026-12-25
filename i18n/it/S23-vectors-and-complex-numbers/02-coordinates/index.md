---
title: Vettori in coordinate
source: content/S23-vectors-and-complex-numbers/02-coordinates/index.md
source_hash: "d1cb3d2a"
translator: agent
reviewed_by: ""
---

Un robot sposta scatole sul pavimento di un magazzino. Il pavimento ha una griglia di linee distanti un metro e il robot riceve gli ordini come due numeri. L'ordine «4, 3» significa: percorri 4 m lungo le righe e 3 m lungo le colonne. La @fig:coord-opening mostra due ordini di questo tipo. Il robot esegue il primo ordine dalla sua base $P$ e il secondo ordine dal punto in cui si è fermato.

::: figure fig:coord-opening {fig=s23-coord-opening width=0.7}
Il robot esegue l'ordine $(4, 3)$ e poi l'ordine $(2, -2)$. Si ferma in $R$. Il solo ordine $(6, 1)$ lo porta direttamente da $P$ a $R$.
:::

I due ordini sono vettori e il robot li somma. Non disegna un parallelogramma. Somma i primi numeri, $4 + 2 = 6$, e i secondi numeri, $3 + (-2) = 1$. Nel Capitolo 1 abbiamo sommato frecce con i disegni. In questo capitolo ogni vettore diventa una coppia di numeri e i disegni diventano calcoli che una calcolatrice o un robot possono eseguire.

L'idea è antica. René Cartesio e Pierre de Fermat indicarono i punti del piano con coppie di numeri negli anni Trenta del Seicento. Qui facciamo lo stesso per gli spostamenti del piano.

## Obiettivi

Dopo questo capitolo saprai:

1. scrivere un vettore con le sue componenti, e in componenti sommare vettori e moltiplicarli per numeri;
2. trovare il vettore da un punto a un altro a partire dalle coordinate dei due punti;
3. calcolare il modulo di un vettore e la distanza tra due punti;
4. trovare il punto che divide un segmento in un dato rapporto, e il baricentro di un triangolo;
5. distinguere un punto da un vettore quando entrambi sono scritti come coppia di numeri.

## Che cosa ti serve

Serve il Capitolo 1: somme e multipli di vettori, e il @thm:two-directions. Dai volumi precedenti servono le coordinate dei punti nel piano, il teorema di Pitagora e il seno e il coseno di un angolo in un triangolo rettangolo.

::: note {for=teachers}
Il capitolo trasforma la geometria del Capitolo 1 in calcolo. Ogni regola sulle componenti è dimostrata a partire da una regola del Capitolo 1, così chi legge vede perché il calcolo è corretto. La difficoltà abituale è che la coppia $(3, 4)$ può indicare sia un punto sia un vettore. Il @pit:coord-point-or-vector e l'@exr:coord-point-or-vector lavorano su questo aspetto, e il vettore posizione rende il legame esatto. Una seconda difficoltà è l'ordine dei pesi nella formula del punto di divisione (@pit:coord-ratio-order). Le Sezioni 1 e 2 occupano ciascuna una lezione. La Sezione 4 può occuparne due se la classe svolge gli esercizi sulle mediane e sul parallelogramma.
:::
