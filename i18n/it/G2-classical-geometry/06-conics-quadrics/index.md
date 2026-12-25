---
title: Coniche e quadriche con le forme quadratiche
source: content/G2-classical-geometry/06-conics-quadrics/index.md
source_hash: "cbf5a52c"
translator: agent
reviewed_by: ""
---

Tieni una torcia contro un muro. La luce riempie un cono e il muro taglia il cono secondo una curva. Se punti la torcia dritta verso il muro, la curva è una circonferenza. Se la inclini, la circonferenza diventa un'ellisse. Se la inclini ancora, l'ellisse si apre in una parabola, e poi in un ramo di iperbole. La @fig:cnq-opening mostra le quattro sezioni.

::: figure fig:cnq-opening {fig=g2-cnq-opening width=0.95}
Un cono doppio tagliato da quattro piani. (a) Un piano perpendicolare all'asse dà una circonferenza. (b) Un piano inclinato dà un'ellisse. (c) Un piano parallelo a una generatrice del cono dà una parabola. (d) Un piano ripido taglia entrambe le falde del cono e dà i due rami di un'iperbole.
:::

In coordinate, ciascuna di queste curve è l'insieme dei punti in cui un polinomio di grado $2$ in $x$ e $y$ si annulla. Un polinomio di questo tipo è una forma quadratica in $(x, y, 1)$ e quindi ha una matrice simmetrica $3 \times 3$. L'algebra lineare di A1 e A2 fa il lavoro: il teorema spettrale trova gli assi e la segnatura dà il tipo. Nello spazio lo stesso metodo dà diciassette tipi di quadrica.

## Obiettivi

Dopo questo capitolo saprai:

- trovare il fuoco, la direttrice e l'eccentricità di una conica, e dimostrare con le sfere di Dandelin che un piano taglia un cono secondo una conica;
- scrivere la matrice di una conica e decidere dal suo determinante se la conica è una coppia di rette;
- portare una conica in forma normale con un'isometria e trovare i suoi assi dagli invarianti;
- classificare coniche e quadriche a meno di trasformazioni affini con le segnature di due matrici;
- trovare le due schiere di rette su un iperboloide a una falda e su una sella;
- trovare la conica per cinque punti e il fascio di coniche per quattro punti.

## Prerequisiti

Da A1 ti servono le forme quadratiche, il teorema spettrale e gli assi principali della @sec:principal-axes (@def:quadratic-form, @thm:spectral-real, @cor:principal-axes). Da A2 ti servono le matrici congruenti, la [[signature|segnatura]] e il teorema di inerzia di Sylvester (@def:form-congruent, @def:form-signature, @thm:form-sylvester). Dal Capitolo 5 ti servono le trasformazioni affini (@def:afg-affine-map). Da S24 conosci l'[[ellipse|ellisse]], l'[[hyperbola|iperbole]] e la [[parabola|parabola]] con un [[focus-of-conic|fuoco]] e una [[directrix|direttrice]].
