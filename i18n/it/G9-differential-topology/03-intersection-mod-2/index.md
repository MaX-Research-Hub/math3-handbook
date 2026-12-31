---
title: Grado e numeri di intersezione modulo 2
source: content/G9-differential-topology/03-intersection-mod-2/index.md
source_hash: "d01c22d7"
translator: agent
reviewed_by: ""
---

Disegna due curve chiuse su un foglio di carta. Se non si toccano mai senza incrociarsi, il numero di incroci è pari. Disegnale su un toro, e può esserci un solo incrocio, come mostra la @fig:mint-opening. Puoi deformare tutte e due le curve sul toro come vuoi, e un incrocio resta sempre. Che cosa ci dice questa parità sulla superficie, e che cosa ne resta in dimensioni dove nessuno può disegnare?

::: figure fig:mint-opening {fig=g9-mint-opening width=1.0}
(a) Due curve chiuse nel piano con sei incroci. (b) Un meridiano e un parallelo di un toro, con un solo incrocio. (c) Lo stesso toro come quadrato con i lati opposti incollati. Il parallelo, qui piegato, attraversa il meridiano tre volte.
:::

In questo capitolo contiamo i punti di un'intersezione trasversale modulo 2. Il conteggio non cambia quando le applicazioni si deformano, quindi può dimostrare che qualcosa non si può deformare, riempire o separare. Non richiede orientazione e funziona anche sul nastro di Möbius e nel piano proiettivo.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare il numero di intersezione modulo 2 di un'applicazione con una sottovarietà, a partire da qualsiasi disegno trasversale;
- dimostrare che un'applicazione non si prolunga, o che uno spazio non è contraibile, usando un numero dispari;
- decidere da un solo numero se una curva su una superficie è a un lato, e contare gli zeri comuni di polinomi modulo 2;
- dimostrare che un'ipersuperficie divide una varietà semplicemente connessa in esattamente due parti;
- dimostrare il teorema di Borsuk e Ulam con un conteggio, e dividere a metà $n$ insiemi in $\mathbb{R}^n$ con un iperpiano;
- scrivere un programma esatto che decide se un punto sta in una maglia di triangoli.

## Prerequisiti

Dal Capitolo 2 servono le controimmagini del @thm:trnv-preimage-boundary, il teorema di approssimazione con il suo corollario sulle omotopie lisce (@thm:trnv-whitney-approximation, @cor:trnv-smooth-homotopy), i teoremi di trasversalità (@thm:trnv-homotopy, @cor:trnv-fixed-boundary) e il tubo di una sottovarietà compatta (@lem:trnv-compact-tube). Da G4 servono le varietà compatte di dimensione 1 (@prop:pou-one-manifolds), il [[mod-2-degree|grado modulo 2]] (@def:pou-mod2-degree) e i [[vector-bundle|fibrati vettoriali]] (@def:vbd-vector-bundle). Da G5 servono gli [[simply-connected-space|spazi semplicemente connessi]] e i [[covering-space|spazi di rivestimento]] (@def:covr-covering).
