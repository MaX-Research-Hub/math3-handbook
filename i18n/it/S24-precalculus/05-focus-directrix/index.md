---
title: "Fuoco e direttrice: perché un'antenna parabolica concentra i raggi in un solo punto"
source: content/S24-precalculus/05-focus-directrix/index.md
source_hash: "c01a6c81"
translator: agent
reviewed_by: ""
---

Un'antenna parabolica sul tetto è larga 60 centimetri e il suo fondo si trova 9 centimetri sotto il bordo. Il segnale del satellite arriva come un fascio di raggi paralleli e l'antenna deve inviare tutti questi raggi a un piccolo ricevitore sostenuto da un braccio. Dove va messo il ricevitore? L'antenna deve avere per forza una forma particolare perché tutto funzioni? E perché torce, telescopi e fari delle automobili usano la stessa forma?

La @fig:fdx-opening mostra la risposta in una sezione trasversale. L'antenna è una parabola e ogni raggio che entra parallelo all'asse viene riflesso verso uno stesso punto $F$, il fuoco. Per l'antenna qui sopra, $F$ dista 25 centimetri dal fondo, ben oltre il bordo. Questo capitolo trova il punto $F$ dall'equazione, dimostra che ogni raggio ci arriva e poi assegna un fuoco e una direttrice anche all'ellisse e all'iperbole.

::: figure fig:fdx-opening {fig=s24-fdx-opening width=0.75}
La sezione trasversale di un'antenna parabolica. I raggi che arrivano dall'alto, paralleli all'asse (tratteggiati), si riflettono sull'antenna e passano tutti per un solo punto $F$, il fuoco.
:::

::: note {for=teachers}
La @sec:fdx-parabola definisce la parabola mediante un fuoco e una retta, la direttrice, e dimostra che la curva è $x^2 = 4fy$, la parabola di S15 e del Capitolo 4. La @sec:fdx-reflection dimostra che la tangente in un punto $P$ è l'asse del segmento che unisce $F$ alla proiezione di $P$ sulla direttrice, e ne deduce la proprietà di riflessione dell'antenna. La stessa idea, con una riflessione, dà la proprietà di riflessione dell'ellisse. La @sec:fdx-eccentricity sostituisce «distanze uguali» con «distanze in un rapporto fisso $e$» e dimostra che le curve sono ellissi per $e < 1$, parabole per $e = 1$ e iperboli per $e > 1$. La @sec:fdx-ellipse-hyperbola determina le direttrici $x = \pm\frac{a}{e}$ delle ellissi e delle iperboli del Capitolo 4, e la @sec:fdx-orbits applica tutto questo a pianeti, comete, gallerie dei sussurri e telescopi. Ci sono tre errori tipici. Gli studenti misurano la distanza dalla direttrice lungo una retta obliqua invece che perpendicolarmente. Confondono la distanza focale $f = \frac{1}{4a}$ di $y = ax^2$ con $a$ stesso. E collocano le direttrici di un'ellisse in $\pm ae$, cioè nei fuochi, invece che in $\pm\frac{a}{e}$.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. determinare il fuoco e la direttrice di una parabola dalla sua equazione, e l'equazione da un fuoco e una direttrice;
2. dimostrare che la tangente a una parabola forma angoli uguali con l'asse e con la retta per il fuoco, e usare questo fatto per progettare un'antenna;
3. spiegare perché un suono emesso da un fuoco di una stanza ellittica raggiunge l'altro fuoco;
4. definire una conica mediante un fuoco, una direttrice e un'eccentricità $e$, e stabilire in base a $e$ se si tratta di un'ellisse, una parabola o un'iperbole;
5. determinare l'eccentricità e le direttrici di $\frac{x^2}{a^2} \pm \frac{y^2}{b^2} = 1$, e calcolare i punti più vicino e più lontano di un'orbita.

## Che cosa ti serve

Da S12 ti servono la [[distance-formula|formula della distanza]], l'[[perpendicular-bisector|asse di un segmento]] e la [[reflection-in-a-line|riflessione rispetto a una retta]]. Da S7 ti serve il [[isosceles-triangle|triangolo isoscele]], e da S16 ti servono il [[foot-of-perpendicular|piede della perpendicolare]] condotta da un punto a una retta e il cammino più breve che rimbalza su una retta, l'@exr:iso-heron-reflection. Da S15 ti servono la [[parabola|parabola]] in [[vertex-form|forma canonica]] e la [[tangent-to-parabola|tangente a una parabola]]. Dal Capitolo 4, la @sec:conic-sections, ti servono l'[[ellipse|ellisse]] e l'[[hyperbola|iperbole]] con i loro [[focus-of-conic|fuochi]], le formule del @thm:con-ellipse-equation e del @thm:con-hyperbola-equation, e il fuoco di $y^2 = 4fx$ dell'@ex:con-parabola-family.
