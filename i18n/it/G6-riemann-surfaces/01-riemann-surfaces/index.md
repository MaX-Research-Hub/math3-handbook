---
title: Superfici di Riemann e applicazioni olomorfe
source: content/G6-riemann-surfaces/01-riemann-surfaces/index.md
source_hash: "d2df13bb"
translator: agent
reviewed_by: ""
---

La funzione $\sqrt{z}$ ha due valori in ogni punto $z \neq 0$, e $\log z$ ne ha infiniti. La risposta di Riemann fu di distendere la funzione su una superficie situata sopra il piano, con un punto per ogni valore. Su quella superficie la funzione ha un solo valore in ogni punto. La @fig:rsurf-opening mostra la superficie di $\sqrt{z}$: due copie del piano, tagliate lungo l'asse reale positivo e incollate a croce. In questo capitolo queste superfici diventano spazi a sé stanti, le superfici di Riemann, e studiamo le applicazioni olomorfe fra esse.

::: figure fig:rsurf-opening {fig=g6-rsurf-opening width=0.7}
La superficie di $\sqrt{z}$ sopra il disco $|z| < 1$. Due fogli sono tagliati lungo il segmento $[0, 1)$. Il bordo superiore del taglio su ogni foglio è incollato al bordo inferiore sull'altro foglio, così un laccio attorno a $0$ passa da un foglio all'altro. L'altezza di un punto è $\operatorname{Im} \sqrt{z}$, che ha segno opposto sui due fogli. È $0$ sopra il taglio, dove il disegno nello spazio deve far attraversare i fogli.
:::

La Sezione 1.1 costruisce le superfici di $\sqrt{z}$ e $\log z$ a partire dal prolungamento analitico di N5. La Sezione 1.2 definisce una superficie di Riemann mediante carte con applicazioni di transizione olomorfe, e la Sezione 1.3 dà i primi esempi: gli insiemi aperti di $\mathbb{C}$, la sfera di Riemann $\mathbb{P}^1$ e i tori $\mathbb{C}/\Lambda$. Le Sezioni 1.4 e 1.5 estendono al contesto delle superfici di Riemann la teoria delle funzioni e delle applicazioni olomorfe di N5, dal teorema d'identità alla forma locale $z \mapsto z^k$. Le Sezioni 1.6 e 1.7 costruiscono superfici di Riemann a partire da curve piane, affini e proiettive. La Sezione 1.8 definisce il genere di una superficie di Riemann compatta, e la Sezione 1.9 incontra le superfici di G3.

## Obiettivi

Dopo questo capitolo potrai:

- costruire una superficie di Riemann a partire da un atlante di carte complesse, e verificare che un dato spazio con carte lo sia;
- dimostrare che una superficie di Riemann è una superficie liscia orientabile, e che una funzione olomorfa su una superficie di Riemann compatta è costante;
- calcolare l'ordine di una funzione meromorfa in ogni punto di $\mathbb{P}^1$, incluso $\infty$, e usare la forma locale $z \mapsto z^k$ di un'applicazione olomorfa;
- determinare gli automorfismi di $\mathbb{C}$ e di $\mathbb{P}^1$;
- dimostrare che una curva piana è liscia, scrivere le sue carte, e seguire i valori di $y$ lungo un cammino nel piano delle $x$, a mano e con il pacchetto Go `continuation`;
- determinare il genere di $\mathbb{P}^1$ e di un toro dalla classificazione delle superfici.

## Prerequisiti

Da N5 servono la sfera di Riemann (@def:hol-riemann-sphere), il teorema d'identità e il principio del massimo modulo (@thm:cif-identity, @thm:cif-maximum-modulus). Servono i poli, i loro ordini e il punto all'infinito (@def:laur-order, @def:laur-meromorphic, @def:laur-infinity, @thm:laur-rational). Servono anche la forma locale di una funzione olomorfa (@thm:argp-local-form, @thm:argp-open-mapping) e le applicazioni di Möbius (@thm:conf-mobius-group). Vengono poi il prolungamento analitico (@def:gz-function-element, @thm:gz-monodromy) e i tori $\mathbb{C}/\Lambda$ (@def:ell-torus). Da G4 servono gli atlanti e gli atlanti massimali (@def:smf-atlas, @thm:smf-maximal-atlas), le orientazioni (@def:stk-orientation) e il teorema di triangolazione (@thm:pou-triangulation). Da G5 servono le applicazioni di rivestimento (@def:covr-covering), la classificazione delle superfici (@thm:cw-classification) e l'omologia di massimo grado di una varietà chiusa (@thm:pdual-top-homology). Da N2 serve il teorema delle funzioni implicite (@thm:implicit-function).
