---
title: Rivestimenti ramificati e la formula di Riemann-Hurwitz
source: content/G6-riemann-surfaces/02-branched-coverings/index.md
source_hash: "acc5df62"
translator: agent
reviewed_by: ""
---

Vicino a ogni punto, un'applicazione olomorfa non costante tra superfici di Riemann ha la forma $z \mapsto z^k$ per un $k \ge 1$, per la forma normale locale @thm:rsurf-local-normal-form. Dove $k = 1$ l'applicazione è un omeomorfismo locale. Dove $k \ge 2$, i $k$ fogli sopra un piccolo disco privato di un punto si uniscono in un punto (@fig:brc-opening). Su una superficie compatta i punti con $k \ge 2$ sono in numero finito, quindi l'applicazione è un rivestimento ovunque tranne che in un numero finito di punti. In questo capitolo applichiamo i rivestimenti di G5 a queste applicazioni. Il risultato principale, la formula di Riemann-Hurwitz, calcola il genere di una superficie a partire da un'applicazione verso una superficie più semplice.

::: figure fig:brc-opening {fig=g6-brc-opening width=0.62}
L'applicazione $z \mapsto z^3$ vicino a $0$. A sinistra, il disco $|z| < 1$ è diviso in tre settori di angolo $2 \pi / 3$; a destra, ogni settore viene mandato su tutto il disco $|w| < 1$ privato di un raggio. Un punto $w \ne 0$ ha tre controimmagini, una in ogni settore, che si incontrano in $0$ quando $w = 0$. Un piccolo laccio attorno a $w = 0$ si solleva in archi che portano ogni controimmagine alla successiva.
:::

Le Sezioni da 2.1 a 2.3 definiscono il grado e la monodromia di un'applicazione. La Sezione 2.4 dimostra la formula e la applica alle superfici iperellittiche. La Sezione 2.5 costruisce la superficie di una funzione algebrica e determina il genere di una curva piana liscia, e la Sezione 2.6 costruisce una superficie a partire da una monodromia assegnata. La Sezione 2.7 divide una superficie per un gruppo finito, e la Sezione 2.8 collega il capitolo a F6.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare le molteplicità e il grado di un'applicazione olomorfa;
- descrivere un rivestimento ramificato con le permutazioni di monodromia attorno ai punti di diramazione, a mano e con il pacchetto Go `monodromy`;
- dimostrare la formula di Riemann-Hurwitz e usarla per calcolare il genere di $y^2 = h(x)$, delle curve di Fermat e di ogni curva piana liscia;
- costruire la superficie di Riemann compatta di una funzione algebrica, e un rivestimento ramificato di $\mathbb{P}^1$ con monodromia assegnata;
- dividere una superficie per un gruppo finito di automorfismi, e dimostrare che una superficie di genere $g \ge 2$ ha al più $84(g - 1)$ automorfismi.

## Prerequisiti

Dal Capitolo 1 ti servono le superfici di Riemann (@def:rsurf-riemann-surface), le applicazioni olomorfe (@def:rsurf-holomorphic-map, @thm:rsurf-local-normal-form), le superfici proiettive (@thm:rsurf-projective-curve) e il genere (@def:rsurf-genus). Da G5 ti servono i rivestimenti: sollevamento (@thm:covr-homotopy-lifting, @cor:covr-path-lifting, @cor:covr-simply-connected-lift), l'azione su una fibra e le permutazioni dei fogli (@lem:covr-sheets-constant, @cor:covr-permutations), e la classificazione (@thm:covr-classification). Da G5 ti serve anche la caratteristica di Eulero di un complesso CW e di un rivestimento (@thm:cell-euler-invariance, @prop:cell-covering-euler), e da G4 la triangolazione di una superficie liscia (@thm:pou-triangulation). Da N5 ti servono la forma locale di una funzione olomorfa (@thm:argp-local-form), la funzione $\wp$ (@def:ell-wp, @prop:ell-distinct-roots) e il prolungamento analitico (@def:gz-continuation-path, @thm:gz-monodromy). Da G1 ti serve lo spazio delle orbite (@def:spq-orbit-space).
