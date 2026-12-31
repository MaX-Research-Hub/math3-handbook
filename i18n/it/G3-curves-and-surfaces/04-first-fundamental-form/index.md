---
title: "La prima forma fondamentale: lunghezze, angoli e area"
source: content/G3-curves-and-surfaces/04-first-fundamental-form/index.md
source_hash: "667a4d2b"
translator: agent
reviewed_by: ""
---

Una formica su una superficie può misurare le lunghezze delle curve, gli angoli con cui le curve si incontrano e le aree delle regioni, senza lasciare la superficie. Tutte queste misure vengono da un unico oggetto, il prodotto scalare di $\mathbb{R}^3$ ristretto a ogni piano tangente. In una carta è una matrice simmetrica $2 \times 2$ di funzioni, con elementi $E$, $F$, $G$, la prima forma fondamentale. La @fig:ffm-opening mostra la griglia di meridiani e paralleli sulla sfera e la sua immagine sulla carta di Mercatore, che conserva tutti gli angoli ma non le lunghezze.

::: figure fig:ffm-opening {fig=g3-ffm-opening width=1.0}
A sinistra: meridiani e paralleli ogni $15^\circ$ sulla sfera, e una lossodromia, un cammino di rotta costante. A destra: le loro immagini sulla carta di Mercatore, dove la lossodromia è una retta e le celle della griglia crescono verso i poli.
:::

Il capitolo calcola la prima forma fondamentale del piano, del cilindro, della sfera, delle superfici di rotazione, del catenoide e dell'elicoide. Con la prima forma fondamentale misuriamo lunghezze e angoli, seguiamo le lossodromie dei navigatori e calcoliamo aree che non dipendono dalla carta. Le applicazioni che conservano la prima forma fondamentale sono isometrie. Il piano si avvolge sul cilindro, e il catenoide si piega nell'elicoide attraverso una famiglia di superfici con la stessa forma. Le applicazioni che conservano gli angoli sono conformi, e le applicazioni che conservano le aree sono equiareali. La proiezione stereografica e la carta di Mercatore sono conformi, e la proiezione di Archimede su un cilindro conserva l'area. Un'applicazione con tutte e due le proprietà conserva le lunghezze, quindi ogni carta della Terra rinuncia a qualcosa. I valori singolari del differenziale, rappresentati dalle ellissi di Tissot, misurano quanto si perde.

## Obiettivi

Dopo questo capitolo saprai:

- calcolare i coefficienti $E$, $F$, $G$ della prima forma fondamentale in una carta, e usarli per trovare lunghezze di curve, angoli tra curve e aree di regioni;
- dimostrare che l'area di una regione non dipende dalla carta;
- enunciare e usare il criterio per le isometrie locali in carte, e dimostrare che il piano e il cilindro, e il catenoide e l'elicoide, sono localmente isometrici;
- dimostrare che la proiezione stereografica e la proiezione di Mercatore sono conformi e che la proiezione di Archimede conserva l'area, e dimostrare che un'applicazione con tutte e due le proprietà è un'isometria locale;
- trovare i valori singolari del differenziale di un'applicazione in carte, e capire se l'applicazione conserva angoli, aree o lunghezze;
- calcolare coefficienti, lunghezze e aree al computer, e confrontare la regola del punto medio con una maglia.

## Che cosa ti serve

Ti servono le superfici regolari del Capitolo 3, con le carte, il piano tangente (@def:rsf-tangent-plane), il differenziale e il teorema della funzione inversa sulle superfici (@thm:rsf-inverse-function). Da N2 ti servono la [[arc-length|lunghezza d'arco]] di una curva, la [[jacobian-matrix|matrice jacobiana]], il teorema del cambio di variabili (@thm:change-of-variables) e l'[[surface-area|area di una superficie]] di una parametrizzazione (@def:surface-area). Da A1 ti servono il [[inner-product|prodotto scalare]], le [[orthogonal-matrix|matrici ortogonali]], le matrici [[positive-definite|definite positive]] e i [[singular-value|valori singolari]] di una matrice con l'immagine della circonferenza unitaria (@prop:ellipse).
