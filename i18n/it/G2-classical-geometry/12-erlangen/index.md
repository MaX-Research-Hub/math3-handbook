---
title: Il programma di Erlangen di Klein e il teorema delle tre riflessioni
source: content/G2-classical-geometry/12-erlangen/index.md
source_hash: "818e1692"
translator: agent
reviewed_by: ""
---

In questo volume abbiamo studiato il piano euclideo (Capitolo 2), il piano affine (Capitolo 5), il piano proiettivo (Capitoli 8 e 9), la sfera (Capitolo 7) e il piano iperbolico (Capitolo 10). Ognuno aveva il suo gruppo di moti. La @fig:erl-opening mostra un triangolo mosso da tre di questi gruppi. Il gruppo euclideo conserva i lati, il gruppo affine conserva solo i rapporti su ogni lato e il gruppo proiettivo conserva solo le rette.

::: figure fig:erl-opening {fig=g2-erl-opening width=0.9}
Un triangolo $T$ e le sue immagini con tre gruppi. A sinistra: i moti euclidei conservano le lunghezze e gli angoli. Al centro: le trasformazioni affini conservano le rette parallele e i punti medi dei lati. A destra: le trasformazioni proiettive conservano le rette, ma un punto medio può spostarsi dal centro.
:::

Nel 1872 Felix Klein propose di definire una geometria attraverso il suo gruppo. Una proprietà è geometrica quando il gruppo la conserva, e due geometrie si confrontano confrontando i loro gruppi. Questo capitolo rende precisa questa idea e la usa in tre modi. Primo, un teorema dimostrato per un gruppo più grande vale per ciascun gruppo più piccolo, e una dimostrazione può portare una figura in una posizione semplice prima di cominciare. Secondo, il piano iperbolico e il piano ellittico vivono entrambi nel piano proiettivo: ciascuno è la geometria delle trasformazioni proiettive che conservano una conica, e la distanza viene da un birapporto. Terzo, una sola dimostrazione del teorema delle tre riflessioni funziona sulla sfera, nel piano iperbolico e, attraverso la carta affine, nel piano euclideo.

## Obiettivi

Dopo questo capitolo saprai:

- descrivere una geometria come un insieme con un gruppo e trovare gli invarianti di un gruppo;
- collocare i gruppi euclideo, di similitudini, affine e proiettivo in una sola catena e trasportare una dimostrazione lungo la catena;
- identificare uno spazio omogeneo $X$ con $G / G_x$, per $\mathrm{E}^2$, $S^2$ e $\mathbf{H}^2$;
- calcolare le distanze nel modello di Klein come metà del logaritmo di un birapporto e spiegare come il piano ellittico e il piano euclideo si inseriscono nello stesso schema;
- dimostrare che ogni elemento di $\mathrm{O}(B)$, per una forma $B$ di segnatura $(3, 0)$ o $(2, 1)$, è un prodotto di al massimo tre riflessioni di $B$, e dimostrare il teorema di Cartan e Dieudonné;
- scrivere un solo programma che scompone un'isometria di $\mathrm{E}^2$, $S^2$ o $\mathbf{H}^2$ in riflessioni.

## Prerequisiti

Da A3 servono le azioni di gruppo, le orbite e gli stabilizzatori (@def:act-action, @def:act-stabilizer, @thm:act-orbit-stabilizer). Da A2 servono le forme bilineari simmetriche e la legge d'inerzia di Sylvester (@def:form-bilinear, @def:form-nondegenerate, @thm:form-sylvester). Questo capitolo usa gran parte del volume: le isometrie del piano dal Capitolo 2 (@thm:ipl-three-reflections), il gruppo affine dal Capitolo 5 (@def:afg-affine-group) e la sfera dal Capitolo 7 (@thm:sph-three-reflections). Usa inoltre le trasformazioni proiettive e il birapporto dal Capitolo 9 (@def:pmap-cross-ratio) e il modello dell'iperboloide dal Capitolo 10 (@thm:hyb-three-reflections). Il Capitolo 11 è usato solo in alcune osservazioni.
