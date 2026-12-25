---
title: "Le coniche: circonferenze, ellissi, parabole e iperboli"
source: content/S24-precalculus/04-conic-sections/index.md
source_hash: "da71c511"
translator: agent
reviewed_by: ""
---

Punta una torcia dritta contro un muro: la macchia di luce è un disco. Inclina un po' la torcia e il disco si allunga in un ovale. Inclinala ancora e l'ovale si apre: un'estremità scivola lungo il muro e non torna più. Il fascio della torcia è un cono di luce, e il muro è un piano piatto che lo taglia. Quante curve diverse può ritagliare un piano da un cono, e quali sono le loro equazioni?

::: figure fig:con-opening {fig=s24-con-opening width=0.95}
Un cono a due falde visto di lato, tagliato da un piano visto di taglio (la linea spessa). (a) Un piano perpendicolare all'asse taglia una circonferenza. (b) Un piano meno inclinato delle generatrici taglia una curva chiusa ovale, un'ellisse. (c) Un piano parallelo a una generatrice taglia una parabola. (d) Un piano più ripido taglia entrambe le falde del cono, nei due rami di un'iperbole.
:::

La @fig:con-opening mostra la risposta che i Greci trovarono più di duemila anni fa. A parte qualche sezione passante per il vertice del cono, esistono esattamente quattro tipi di curva: la circonferenza, l'ellisse, la parabola e l'iperbole. Questo capitolo lo dimostra, dà a ogni curva una definizione con distanze nel piano e ne trova l'equazione. Alla fine ogni equazione di secondo grado in $x$ e $y$ senza termine $xy$ risulta una di queste curve, oppure un loro caso degenere.

::: note {for=teachers}
La @sec:con-slices taglia un cono con un piano e trova l'equazione della sezione nelle coordinate del piano, con un segno che decide il tipo di curva. La @sec:con-ellipse definisce l'ellisse con la somma delle distanze da due fuochi, ne trova l'equazione e dimostra con le sfere di Dandelin che le sezioni della @sec:con-slices sono ellissi in questo senso. La @sec:con-hyperbola fa lo stesso con la differenza delle distanze e trova gli asintoti. La @sec:con-parabola mostra che tutte le parabole hanno la stessa forma e che la parabola è il limite delle ellissi con un'estremità fissa. La @sec:con-general classifica le equazioni $Ax^2 + Cy^2 + Dx + Ey + F = 0$ completando i quadrati. Gli errori tipici sono i segni: gli studenti scrivono $c^2 = a^2 + b^2$ per un'ellisse e $c^2 = a^2 - b^2$ per un'iperbole. Inoltre, quando il denominatore più grande è sotto $y^2$, prendono lo stesso l'asse maggiore lungo $x$, e dimenticano che un quadrato completo cambia la costante. Fuoco e direttrice di ogni curva arrivano nel Capitolo 5.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. dire che curva taglia un piano su un cono in base alla sua inclinazione, e quali sono le sezioni per il vertice;
2. definire l'ellisse e l'iperbole con le distanze da due fuochi, e ricavarne le equazioni $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$ e $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$;
3. trovare vertici, fuochi, assi e asintoti da un'equazione, e disegnare la curva;
4. spiegare perché tutte le parabole hanno la stessa forma, e come una parabola sia il limite delle ellissi;
5. completare i quadrati in $Ax^2 + Cy^2 + Dx + Ey + F = 0$, decidere che curva è, e trovare il centro o il vertice.

## Che cosa ti serve

Da S1 ti servono il [[cone|cono]] e la [[sphere|sfera]]. Da S12 ti servono la [[distance-formula|formula della distanza]], l'[[equation-of-circle|equazione della circonferenza]], il [[pythagorean-theorem|teorema di Pitagora]] e le [[similar-figures|figure simili]]. Da S15 ti servono [[completing-the-square|il completamento del quadrato]], la [[parabola|parabola]] $y = ax^2$ con il suo [[axis-of-symmetry|asse di simmetria]], e la [[vertex-form|forma canonica]]. Da S16 ti servono le [[tangent-to-circle|tangenti a una circonferenza]] e il @thm:cir-equal-tangents, e da S17 gli [[slant-asymptote|asintoti obliqui]] di un grafico. Dalla @sec:new-from-old ti servono traslazioni e dilatazioni di un grafico (@sec:nfo-transformations).
