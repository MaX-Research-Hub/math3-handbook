---
title: "Parabole: il grafico di $y = ax^2 + bx + c$"
source: content/S15-polynomials-and-quadratic-equations/09-parabolas/index.md
source_hash: "3f47d6ff"
translator: agent
reviewed_by: ""
---

Una fontana spara un getto d'acqua verso l'alto da un ugello posto 0.5 m sopra la vasca. Una telecamera misura l'altezza di una goccia ogni 0.1 s:

| tempo $t$ (s) | 0 | 0.1 | 0.2 | 0.3 | 0.4 | 0.5 | 0.6 | 0.7 | 0.8 |
|---|---|---|---|---|---|---|---|---|---|
| altezza $h$ (m) | 0.5 | 0.85 | 1.1 | 1.25 | 1.3 | 1.25 | 1.1 | 0.85 | 0.5 |

Le altezze crescono, si fermano a 1.3 m e poi ricominciano a diminuire con gli stessi incrementi (@fig:par-opening). La tabella è simmetrica rispetto a $t = 0.4$. Quando la goccia raggiunge la vasca, cioè l'altezza 0? La tabella si ferma troppo presto per saperlo.

::: figure fig:par-opening {fig=s15-par-opening width=0.8}
Le altezze della goccia d'acqua negli istanti $0, 0.1, \dots, 0.8$ s e la curva $h = 0.5 + 4t - 5t^2$ che le unisce. Il punto più alto è $(0.4, 1.3)$. La curva prosegue oltre l'ultimo punto e raggiunge l'altezza 0 per $t = 0.91$ s circa.
:::

I punti stanno sulla curva $h = 0.5 + 4t - 5t^2$. Una curva di questo tipo è una parabola, il grafico di un polinomio di secondo grado. In questo capitolo impariamo a leggere una parabola dalla sua equazione: se si apre verso l'alto o verso il basso, dov'è il suo punto più alto o più basso e dove interseca gli assi. Alla fine troviamo l'equazione della fontana a partire da tre suoi punti e rispondiamo alla domanda.

::: note {for=teachers}
La Sezione 1 disegna $y = x^2$ a partire da una tabella, dimostra la sua simmetria e la sua crescita e introduce la parabola, il suo vertice e il suo asse. La Sezione 2 trasla il grafico di $y = ax^2$ di $h$ verso destra e di $k$ verso l'alto, con una dimostrazione che segue ogni passaggio. La Sezione 3 collega tutto al quadrato completo del Capitolo 7: ogni grafico $y = ax^2 + bx + c$ è una copia traslata di $y = ax^2$, con vertice $\left(-\frac{b}{2a}, -\frac{D}{4a}\right)$. La Sezione 4 dà un metodo per tracciare un grafico e la Sezione 5 trova una parabola per tre punti. Fai disegnare agli studenti $y = x^2$ a mano su carta quadrettata una volta, con molti punti vicino al vertice. Gli errori tipici sono un vertice in $\frac{b}{2a}$ invece che in $-\frac{b}{2a}$, una traslazione a sinistra per $(x - 3)^2$ e una V appuntita invece di un vertice arrotondato.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. tracciare il grafico di $y = ax^2$ e dire come $a$ lo modifica;
2. leggere il vertice, l'asse di simmetria e la direzione dalla forma del vertice $y = a(x - h)^2 + k$;
3. trovare il vertice e le intersezioni con gli assi di $y = ax^2 + bx + c$ e riconoscere da $a$ e $D$ quale dei sei disegni è;
4. tracciare una parabola da pochi punti calcolati e dalla sua simmetria;
5. trovare l'equazione di una parabola dal vertice e da un punto, oppure da tre punti.

## Che cosa ti serve

Ti servono i grafici delle rette e i punti nel piano cartesiano degli anni precedenti. Dal Capitolo 7 ti serve la forma del quadrato completo $a(x - h)^2 + k$ (@prop:cs-general-form). Dal Capitolo 8 ti servono il discriminante $D = b^2 - 4ac$ e il numero di radici (@thm:qf-discriminant).
