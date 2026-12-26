---
title: Insiemi iperbolici e ferro di cavallo di Smale
source: content/N10-dynamical-systems/09-horseshoe/index.md
source_hash: "b2590498"
translator: agent
reviewed_by: ""
---

Prendi un quadrato, allungalo di tre volte la larghezza, comprimilo a un terzo dell'altezza, piega la striscia lunga a ferro di cavallo e riappoggiala sul quadrato. La @fig:hors-opening mostra il risultato. I due rami del ferro di cavallo incontrano il quadrato in due strisce orizzontali, e vengono da due strisce verticali. Un punto che resta nel quadrato per un passo in avanti e un passo indietro sta in una delle quattro caselle dove una striscia verticale incontra una orizzontale. Assegna a ogni casella due simboli: la striscia in cui sta il punto adesso e la striscia da cui viene. Ripeti la costruzione per più passi, e i punti che restano per sempre formano un insieme di Cantor, e il nome di ogni punto è una successione di simboli infinita nelle due direzioni.

::: figure fig:hors-opening {fig=n10-hors-opening panels=2 width=1.0}
Il ferro di cavallo di Smale della @def:hors-horseshoe. (a) Il quadrato unitario $S$ con le strisce verticali $V_0$ e $V_1$ e la striscia centrale tra loro. (b) L'immagine $f(S)$: le strisce orizzontali $H_0 = f(V_0)$ e $H_1 = f(V_1)$ sono contenute in $S$, e la piega, l'immagine della striscia centrale, è all'esterno. Le quattro caselle $V_i \cap H_j$ contengono i punti che restano in $S$ per un passo in avanti e un passo indietro. L'etichetta di una casella è $s_{-1} s_0$, con $s_{-1} = j$ e $s_0 = i$.
:::

Smale introdusse questa applicazione e dimostrò che è un altro volto dello shift a due lati del Capitolo 8 [@smale1965]. L'applicazione è invertibile e descritta da un semplice disegno. Eppure ha orbite periodiche di ogni periodo, un'orbita densa e orbite che si separano per quanto siano vicine all'inizio. Tutto questo resiste a piccole variazioni dell'applicazione, perché dilata in una direzione e contrae in un'altra in ogni punto dell'insieme di Cantor. Un insieme di questo tipo si chiama iperbolico, una nozione che estende i punti fissi iperbolici dei Capitoli 2 e 3 a insiemi con dinamica complicata. Lo stesso ferro di cavallo compare nell'applicazione di Hénon per valori grandi del parametro, vicino a ogni punto omoclinico trasversale del Capitolo 3, e nei flussi in tre dimensioni.

## Obiettivi

Dopo questo capitolo potrai:

- costruire il ferro di cavallo di Smale su un quadrato e descrivere il suo insieme invariante come prodotto di due insiemi di Cantor;
- codificare i punti dell'insieme invariante con successioni a due lati e dimostrare che la codifica è una coniugazione con lo shift a due lati;
- definire gli insiemi iperbolici, dimostrare che un insieme è iperbolico con coni invarianti e riconoscere l'applicazione del gatto come un diffeomorfismo di Anosov;
- descrivere le varietà stabili e instabili locali di un insieme iperbolico, la sua struttura prodotto locale e la sua espansività;
- dimostrare che l'applicazione di Hénon ha un ferro di cavallo per $a$ grande, con una contrazione sulle successioni, e che il ferro di cavallo resiste a piccole perturbazioni;
- calcolare le orbite periodiche del ferro di cavallo di Hénon a partire dai loro codici, e i rettangoli che coprono il suo insieme invariante, con l'aritmetica degli intervalli;
- spiegare perché un punto omoclinico trasversale produce un ferro di cavallo, e dove i ferri di cavallo compaiono nei flussi.

## Prerequisiti

Dal Capitolo 2 ti servono i punti fissi iperbolici e le applicazioni lineari (@def:hgr-hyperbolic-fixed-point, @def:hgr-hyperbolic-linear), la norma adattata (@thm:hgr-adapted-norm) e l'applicazione di Hénon (@ex:hgr-henon). Dal Capitolo 3 ti servono i coni (@def:stm-cone), il teorema della varietà instabile (@thm:stm-unstable-manifold), i punti omoclinici e la trasversalità (@def:stm-homoclinic-point, @def:stm-transverse, @prop:stm-homoclinic-accumulates) e il teorema di Melnikov (@thm:stm-melnikov). Dal Capitolo 4 ti servono l'applicazione del gatto e le applicazioni espansive (@def:sst-cat-map, @def:sst-expansive, @prop:sst-expansive). Dal Capitolo 8 ti servono lo shift e lo shift a due lati (@thm:symb-shift, @prop:symb-two-sided). Da N3 ti servono l'insieme di Cantor (@def:cpt-cantor-set, @thm:cpt-cantor-set) e il principio delle contrazioni (@thm:cmap-banach).
