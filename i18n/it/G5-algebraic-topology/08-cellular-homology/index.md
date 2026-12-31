---
title: Omologia cellulare e caratteristica di Eulero
source: content/G5-algebraic-topology/08-cellular-homology/index.md
source_hash: "1b41c988"
translator: agent
reviewed_by: ""
---

L'icosaedro ha $12$ vertici, $30$ spigoli e $20$ triangoli, e $12 - 30 + 20 = 2$. La sfera si può costruire anche con un punto e un disco con tutto il bordo incollato al punto, e $1 - 0 + 1 = 2$ (@fig:cell-opening). I due conteggi coincidono e questo capitolo spiega perché. Ogni cella di un complesso CW dà un generatore di un complesso di catene. L'omologia di questo piccolo complesso è l'omologia singolare dello spazio, quindi il conteggio alternato delle celle dipende solo dallo spazio.

::: figure fig:cell-opening {fig=g5-cell-opening width=0.8}
Due strutture cellulari sulla sfera. (a) L'icosaedro, con $12$ vertici, $30$ spigoli e $20$ triangoli; la sua proiezione radiale sulla sfera è un complesso CW. (b) Una $0$-cella $v$ e una $2$-cella, un disco con tutto il bordo che va in $v$. Tutte e due danno il conteggio alternato $2$, la somma alternata $1 - 0 + 1$ dei numeri di Betti di $S^2$.
:::

L'omologia singolare è definita per ogni spazio, ma i suoi gruppi di catene sono liberi su tutte le applicazioni $\Delta^n \to X$, troppe per fare calcoli. L'omologia simpliciale è finita, ma una triangolazione di $\mathbb{R}P^3$ o di una superficie di genere $2$ richiede molti simplessi. L'omologia cellulare mantiene la finitezza ed elimina i simplessi. Lo spazio proiettivo $\mathbb{R}P^n$ ha una cella in ogni dimensione, e per la sua omologia bastano $n$ interi, uguali a $0$ o a $2$.

Il bordo di una cella è un'applicazione di una sfera, e gli interi nel bordo cellulare sono gradi di applicazioni $S^{k-1} \to S^{k-1}$. La Sezione 8.1 confronta le due strutture cellulari della sfera. La Sezione 8.2 definisce il grado con il generatore di $H_n(S^n)$ del Capitolo 7, e dimostra che la sfera $S^n$ ammette un campo tangente senza zeri solo per $n$ dispari. La Sezione 8.3 costruisce il complesso di catene cellulare, dimostra che la sua omologia è l'omologia singolare, e calcola il bordo con i gradi. La Sezione 8.4 calcola l'omologia degli spazi proiettivi, degli spazi lenticolari, delle superfici date dalle parole del Capitolo 3 e dei prodotti di sfere. La Sezione 8.5 dimostra che la caratteristica di Eulero di un complesso CW finito è la somma alternata dei suoi numeri di Betti. La Sezione 8.6 enuncia il teorema di approssimazione cellulare, e la Sezione 8.7 collega il capitolo con il teorema di Gauss-Bonnet e l'indice dei campi vettoriali di G3.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare il grado di un'applicazione $S^n \to S^n$ a partire dai gradi locali, e usarlo per riflessioni, l'applicazione antipodale e applicazioni senza punti fissi;
- determinare per quali $n$ la sfera $S^n$ ammette un campo tangente senza zeri;
- costruire il complesso di catene cellulare di un complesso CW e calcolare il bordo a partire dai gradi delle applicazioni di attaccamento;
- calcolare l'omologia di $\mathbb{R}P^n$, $\mathbb{C}P^n$, degli spazi lenticolari, delle superfici $M_g$ e $N_h$, di $S^n \times S^m$ e del toro $T^n$, a mano e con il pacchetto Go `cellular`;
- dimostrare che la caratteristica di Eulero di un complesso CW finito dipende solo dal suo tipo omotopico, e usarla per poliedri e rivestimenti;
- enunciare il teorema di approssimazione cellulare e usarlo per dimostrare che le applicazioni $S^k \to S^n$ con $k < n$ sono nullomotope.

## Prerequisiti

Dal Capitolo 7 servono la successione esatta lunga di una coppia e di una terna (@thm:exc-long-exact, @prop:exc-pair-sequence), l'escissione e le coppie buone (@thm:exc-excision, @prop:exc-good-pair-quotient), l'omologia delle sfere (@thm:exc-spheres) e la sospensione (@prop:exc-suspension). Dal Capitolo 6 servono la forma normale di Smith di una matrice di bordo (@thm:shom-snf-homology), l'invarianza per omotopia (@thm:shom-homotopy-invariance), i numeri di Betti (@def:shom-betti) e il teorema di Hurewicz (@thm:shom-hurewicz). Dal Capitolo 5 servono i complessi CW e le loro applicazioni caratteristiche (@def:cw-complex, @def:cw-characteristic-map), le celle degli spazi proiettivi e degli spazi lenticolari (@prop:cw-projective, @prop:cw-lens). Servono inoltre la superficie di una parola (@prop:cw-word-surface) e gli insiemi compatti in un complesso (@thm:cw-compact-finite). Dai Capitoli 2 e 4 servono il grado di un laccio nella circonferenza (@def:fgrp-loop-degree) e il criterio di sollevamento (@thm:covr-lifting-criterion). Da A2 servono rango e nullità nelle successioni esatte (@cor:quo-alternating-sum), e da A3 la formula dell'indice di Schreier (@prop:pres-schreier-index).
