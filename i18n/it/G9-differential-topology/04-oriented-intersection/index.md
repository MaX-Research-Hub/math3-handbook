---
title: Teoria orientata dell'intersezione e teorema di Poincaré-Hopf
source: content/G9-differential-topology/04-oriented-intersection/index.md
source_hash: "5a2ffc3b"
translator: agent
reviewed_by: ""
---

Prendi una sfera, e da qualche parte i capelli si rizzano. Disegna frecce su un toro, e un simile punto non serve. Prendi due anelli di filo chiuso, e una formula con due integrali ti dice quante volte una gira attorno all'altra. Le risposte sono i numeri interi $2$, $0$ e, per esempio, $-3$. Ognuna nasce da intersezioni che portano un segno, come nella @fig:oint-opening. Quali varietà ammettono un campo di frecce senza uno zero, e perché il numero degli zeri, contati con i segni, dipende solo dalla forma?

::: figure fig:oint-opening {fig=g9-oint-opening width=0.9}
Ogni intersezione della curva orientata $X$ con la retta orientata $Z$ ha segno $+1$ se $X$ passa da sinistra a destra, e $-1$ altrimenti. (a) Nel piano la somma è $0$. (b) Sul toro, disegnato come un quadrato con i lati incollati, la curva spezzata ha somma $1 - 1 + 1 = 1$.
:::

In questo capitolo si conta con i segni. Il conteggio del Capitolo 3 era una parità, e con le orientazioni diventa un intero. Quell'intero classifica le applicazioni verso una sfera, calcola la caratteristica di Eulero dagli zeri di un campo e misura quanto due curve sono legate.

## Obiettivi

Dopo questo capitolo potrai:

- orientare la controimmagine di una sottovarietà, e calcolare il segno che apporta un bordo;
- calcolare un numero di intersezione, un grado e un'autointersezione a partire da una situazione trasversale;
- decidere se due applicazioni verso una sfera sono omotope, e se un'applicazione si prolunga da un bordo;
- trovare l'indice di uno zero di un campo vettoriale, e usare la somma degli indici per calcolare $\chi(M)$ o per dimostrare che uno zero esiste;
- trasformare un numero di intersezione in un integrale di un prodotto di forme;
- contare con i segni i punti fissi di un'applicazione, dalla sua azione sulla coomologia;
- calcolare un numero di allacciamento in tre modi: come grado, da una superficie che le limita e da un diagramma.

## Prerequisiti

Dal Capitolo 2 ti servono le controimmagini con bordo (@thm:trnv-preimage-boundary), i teoremi di trasversalità (@thm:trnv-homotopy, @cor:trnv-fixed-boundary, @thm:trnv-parametric), l'approssimazione liscia (@thm:trnv-whitney-approximation) e il tubo di una sottovarietà compatta (@lem:trnv-compact-tube). Dal Capitolo 3 ti serve l'idea del conteggio modulo $2$ (@def:mint-intersection-number, @thm:mint-homotopy). Da G4 ti servono le [[orientation-of-manifold|orientazioni]] con l'[[boundary-orientation|orientazione del bordo]] (@def:stk-boundary-orientation), il teorema di Stokes (@thm:stk-stokes), la [[de-rham-cohomology|coomologia di de Rham]] con la [[poincare-duality|dualità di Poincaré]] (@prop:drc-poincare-duality) e il [[degree-of-smooth-map|grado]] (@def:drc-degree). Da G5 ti servono la [[fundamental-class|classe fondamentale]] (@thm:pdual-fundamental-class) e il numero di [[lefschetz-number|Lefschetz]] (@def:lef-number).
