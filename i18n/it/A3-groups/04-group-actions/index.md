---
title: Azioni di gruppi, orbite ed equazione delle classi
source: content/A3-groups/04-group-actions/index.md
source_hash: "e9e3911f"
translator: agent
reviewed_by: ""
---

Prendi un cubo in mano e conta le sue rotazioni. Scegli la faccia superiore. Una rotazione può portarla su una qualsiasi delle sei facce, e, una volta fissata la sua posizione, restano le quattro rotazioni attorno all'asse che la attraversa. Quindi il cubo ha $6 \cdot 4 = 24$ rotazioni (@fig:act-opening). Il conteggio non usa un elenco di rotazioni: usa il modo in cui il gruppo muove le facce.

::: figure fig:act-opening {fig=a3-act-opening width=0.95}
A sinistra: le quattro rotazioni attorno all'asse verticale fissano la faccia superiore. A destra: le rotazioni portano la faccia superiore su ciascuna delle sei facce. I due numeri si moltiplicano per dare l'ordine del gruppo, $6 \cdot 4 = 24$.
:::

Un gruppo che muove i punti di un insieme si dice che agisce su di esso. Le facce di un cubo, i vertici di un quadrato, i vettori di $\mathbb{R}^n$, le colorazioni di una collana e il gruppo stesso rispetto al coniugio sono tutti insiemi su cui un gruppo agisce. Ogni azione spezza l'insieme in orbite, e il teorema orbita-stabilizzatore dice che la cardinalità di un'orbita moltiplicata per la cardinalità di uno stabilizzatore dà l'ordine del gruppo.

Il capitolo definisce azioni, orbite e stabilizzatori e dimostra il teorema orbita-stabilizzatore. Dimostra il teorema di Cayley, secondo cui ogni gruppo è un gruppo di permutazioni, e un criterio per i sottogruppi normali tramite l'indice. L'azione di un gruppo su sé stesso per coniugio dà l'equazione delle classi, e da essa il centro di un $p$-gruppo. Il lemma di Burnside conta le orbite, come le collane di F1, e il teorema di Cauchy fornisce elementi di ordine primo. Due brevi programmi trovano le orbite e le contano.

## Obiettivi

Dopo questo capitolo saprai:

- riconoscere un'azione e scriverla come omomorfismo in un gruppo simmetrico;
- trovare orbite, stabilizzatori e punti fissi, a mano e con un programma;
- contare gli elementi di un gruppo di simmetrie tramite il teorema orbita-stabilizzatore;
- trovare le classi di coniugio, i centralizzatori e i normalizzatori di gruppi piccoli, e scrivere le loro equazioni delle classi;
- dimostrare che un $p$-gruppo ha un centro non banale e che un gruppo di ordine $p^2$ è abeliano;
- contare colorazioni e collane a meno di simmetria con il lemma di Burnside;
- dimostrare il teorema di Cauchy e usarlo per trovare elementi di ordine primo.

## Prerequisiti

Da F1 servono le [[equivalence-relation|relazioni di equivalenza]] e le [[partition|partizioni]] (Capitolo 6), i [[binomial-coefficient|coefficienti binomiali]] (Capitolo 7) e il [[fermat-little-theorem|piccolo teorema di Fermat]] con la sua dimostrazione tramite collane (Capitolo 9). Da A1 servono le matrici che agiscono su vettori. Dai Capitoli 1-3 servono i [[symmetric-group|gruppi simmetrici]], i [[dihedral-group|gruppi diedrali]], i [[subgroup|sottogruppi]], le [[subgroup-coset|classi laterali]] e l'[[group-index|indice]], il teorema di Lagrange, gli [[group-homomorphism|omomorfismi]] con i loro [[group-kernel|nuclei]], i [[normal-subgroup|sottogruppi normali]], il [[conjugate-element|coniugio]] e il [[center-of-group|centro]].
