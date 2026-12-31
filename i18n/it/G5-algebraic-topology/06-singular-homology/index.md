---
title: Omologia simpliciale e singolare
source: content/G5-algebraic-topology/06-singular-homology/index.md
source_hash: "db82158e"
translator: agent
reviewed_by: ""
---

Disegna una piccola circonferenza su un toro. Taglia via un disco, quindi è il bordo di un pezzo della superficie. Ora disegna la circonferenza che avvolge una volta il tubo (@fig:shom-opening). Non taglia via niente: il toro resta connesso quando lo tagliamo lungo questa curva. L'omologia trasforma questa differenza in algebra. Una curva chiusa è un ciclo, il bordo di un pezzo di superficie è un bordo, e il gruppo di omologia è il gruppo dei cicli modulo i bordi.

::: figure fig:shom-opening {fig=g5-shom-opening width=0.8}
Due curve chiuse sul toro. La curva $z_1$ è il bordo del disco ombreggiato, quindi è un bordo. La curva $z_2$ avvolge una volta il tubo. Non è il bordo di nessun pezzo della superficie e determina una classe di ordine infinito in $H_1(T^2) \cong \mathbb{Z}^2$.
:::

Il gruppo fondamentale del Capitolo 2 misura i lacci a meno di deformazioni e i suoi gruppi spesso non sono abeliani e sono difficili da calcolare. L'omologia aggiunge catene invece di comporre lacci. I suoi gruppi sono abeliani, esistono in ogni dimensione e per un complesso finito si ottengono da matrici a coefficienti interi con la forma normale di Smith. Il prezzo è che l'omologia vede meno: la Sezione 6.6 mostra che $H_1$ è l'abelianizzazione di $\pi_1$.

La Sezione 6.1 conta vertici, lati e facce e si chiede quali curve chiuse siano bordi. La Sezione 6.2 definisce complessi di catene, applicazioni di catene e omotopie di catene, e calcola l'omologia da matrici. La Sezione 6.3 suddivide gli spazi in simplessi e calcola l'omologia del toro, di $\mathbb{R}P^2$ e della bottiglia di Klein. La Sezione 6.4 definisce l'omologia singolare per ogni spazio. La Sezione 6.5 dimostra che applicazioni omotope inducono la stessa applicazione in omologia. La Sezione 6.6 confronta $H_1$ con $\pi_1$. La Sezione 6.7 confronta l'omologia simpliciale e quella singolare e definisce i numeri di Betti.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare l'omologia di un complesso di catene di gruppi abeliani liberi di tipo finito a partire dalle forme normali di Smith delle sue matrici di bordo, a mano e con il pacchetto Go `homology`;
- dimostrare che le applicazioni di catene inducono applicazioni in omologia e che applicazioni di catene omotope inducono la stessa applicazione;
- scrivere un complesso Delta per il toro, $\mathbb{R}P^2$, la bottiglia di Klein e altri spazi ottenuti incollando simplessi, e calcolare la sua omologia simpliciale;
- esporre la definizione di omologia singolare e calcolare $H_0$ e l'omologia di un punto;
- usare l'invarianza per omotopia per calcolare l'omologia di spazi contraibili e di spazi omotopicamente equivalenti a questi;
- trovare $H_1$ di uno spazio connesso per archi a partire dal suo gruppo fondamentale con il teorema di Hurewicz;
- leggere i numeri di Betti e la torsione di uno spazio e metterli in relazione con la caratteristica di Eulero.

## Prerequisiti

Dal Capitolo 5 servono i complessi CW (@def:cw-complex), la presentazione del gruppo di un complesso CW (@prop:cw-presentation), la bottiglia di Klein come $\mathbb{R}P^2 \# \mathbb{R}P^2$ (@prop:cw-klein-rp2) e il toro triangolato della @fig:cw-triangulation. Dal Capitolo 4 servono i gruppi degli spazi proiettivi e degli spazi lenticolari (@cor:covr-rpn, @prop:covr-lens). Dal Capitolo 3 servono i gruppi delle superfici e le loro abelianizzazioni (@prop:svk-surfaces, @cor:svk-abelianization-distinguishes). Dal Capitolo 2 servono cammini, omotopia di cammini e le leggi per i cammini (@def:fgrp-path-homotopy, @prop:fgrp-path-laws), e il gruppo della circonferenza (@thm:fgrp-circle). Dal Capitolo 1 servono le equivalenze omotopiche e gli spazi contraibili (@def:htpy-equivalence, @def:htpy-contractible) e le applicazioni in insiemi convessi (@prop:htpy-convex). Da A3 servono i gruppi abeliani liberi e i loro sottogruppi (@def:fab-rank, @thm:fab-subgroup-free), la forma di Smith di una matrice a coefficienti interi (@thm:fab-smith) e l'abelianizzazione (@prop:hom-abelianization). A4 dà la forma normale di Smith su ogni dominio a ideali principali (@thm:snf-smith), e A2 dà le successioni esatte (@def:quo-exact-sequence).
