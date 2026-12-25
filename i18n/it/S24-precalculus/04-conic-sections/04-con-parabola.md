---
title: "La parabola tra le coniche"
source: content/S24-precalculus/04-conic-sections/04-con-parabola.md
source_hash: "b9374d73"
translator: agent
reviewed_by: ""
---

In S15 abbiamo incontrato la parabola come grafico di $y = ax^2$ e delle sue traslazioni. Nell'@ex:con-three-cuts abbiamo trovato di nuovo una parabola, come intersezione di un cono con un piano parallelo a una generatrice. Questa sezione verifica che le due parabole sono la stessa curva, dimostra che tutte le parabole hanno una sola forma e trova la parabola come limite di una famiglia di ellissi.

## L'intersezione parallela a una generatrice

::: proposition prop:con-parabola-cut (L'intersezione parallela è una parabola)
Se l'inclinazione del piano è $\theta = 90^\circ - \alpha$, l'intersezione è la parabola
$$ u = p\,v^2 - \frac{d}{2\sin\theta}, \qquad p = \frac{1}{2k^2 d \sin\theta}, $$
nelle coordinate $(u, v)$ del piano. Il suo vertice è il punto $u = -\frac{d}{2\sin\theta}$, $v = 0$, e il suo asse di simmetria è l'asse $u$.
:::

::: proof
Per la @prop:con-cut, $A = 0$, quindi l'intersezione è $v^2 = Bu + C$ con $B = 2k^2 d\sin\theta > 0$ e $C = k^2d^2$. Ricaviamo $u$: $u = \frac{v^2 - C}{B} = \frac{v^2}{B} - \frac{C}{B}$, e $\frac{C}{B} = \frac{d}{2\sin\theta}$.
:::

Quindi la sezione è una parabola nel senso di S15, con i ruoli dei due assi invertiti: $u$ è una funzione di secondo grado di $v$. Si apre lungo la pendenza del piano, allontanandosi dal vertice del cono. Il suo [[axis-of-symmetry|asse di simmetria]] è la retta di massima pendenza per $D$, l'asse $u$.

## Tutte le parabole hanno una sola forma

Due circonferenze hanno sempre la stessa forma: una è un ingrandimento dell'altra. Per le ellissi non è così. L'ellisse $\frac{x^2}{4} + y^2 = 1$ è lunga il doppio della sua larghezza, e $\frac{x^2}{100} + y^2 = 1$ è lunga dieci volte la sua larghezza, e nessun ingrandimento cambia questo rapporto. Le parabole si comportano come le circonferenze.

::: proposition prop:con-parabolas-similar (Tutte le parabole sono simili)
Per ogni $a > 0$, l'ingrandimento $(x, y) \mapsto (ax, ay)$ rispetto all'origine, con fattore di scala $a$, trasforma la parabola $y = ax^2$ nella parabola $y = x^2$. Quindi due parabole qualsiasi sono figure simili.
:::

::: proof
Sia $(x, y)$ un punto su $y = ax^2$, e siano $X = ax$ e $Y = ay$. Allora $Y = a \cdot ax^2 = (ax)^2 = X^2$, quindi $(X, Y)$ sta su $Y = X^2$. Viceversa, un punto $(X, Y)$ con $Y = X^2$ proviene da $\left(\frac{X}{a}, \frac{Y}{a}\right)$, che soddisfa $\frac{Y}{a} = a\left(\frac{X}{a}\right)^2$. Per $a < 0$, rifletti prima rispetto all'asse $x$. Ogni altra parabola è una traslazione o una rotazione di qualche $y = ax^2$, e questo non cambia la forma.
:::

La @fig:con-parabolas-similar mostra l'ingrandimento con fattore 2, da $y = x^2$ a $y = \frac{x^2}{2}$. La parabola più larga è quella più stretta vista con una lente d'ingrandimento. Una parabola che sembra piatta su un grafico è solo una parabola vista da molto vicino: allontana lo sguardo e si stringe. È per questo che un'antenna parabolica e un faro d'automobile, che nascono da parabole di dimensioni diverse, possono avere la stessa forma.

::: figure fig:con-parabolas-similar {fig=s24-con-parabolas-similar width=0.75}
Le parabole $y = x^2$ e $y = \frac{x^2}{2}$. L'ingrandimento con centro $(0, 0)$ e fattore di scala 2 porta ogni punto della prima in un punto della seconda, lungo le semirette tratteggiate.
:::

::: pitfall pit:con-parabola-not-hyperbola (Un ramo non è una parabola)
Un ramo di iperbole assomiglia molto a una parabola vicino al vertice, ma non lo è. Lontano dall'origine, il ramo segue i suoi asintoti, che sono rette, mentre una parabola non ha asintoti: la sua pendenza continua a crescere. Per $y = x^2$ la pendenza della corda da $(n, n^2)$ a $(n + 1, (n + 1)^2)$ è $2n + 1$, e cresce senza limite.
:::

## La parabola come limite delle ellissi

Fissa il vertice $(0, 0)$ e il fuoco $(1, 0)$, e disegna ellissi sempre più lunghe con questo estremo. Un'ellisse con semiasse maggiore $a$ e vertice sinistro nell'origine ha centro $(a, 0)$. Il suo fuoco sinistro è in $(a - c, 0)$, quindi $a - c = 1$ e $c = a - 1$. Allora $b^2 = a^2 - (a - 1)^2 = 2a - 1$, e l'ellisse è
$$ \frac{(x - a)^2}{a^2} + \frac{y^2}{2a - 1} = 1. $$

::: proposition prop:con-ellipse-limit (Una parabola come limite di ellissi)
L'ellisse con vertice $(0, 0)$, fuoco $(1, 0)$ e semiasse maggiore $a$ è la curva
$$ y^2 = \left(2 - \frac{1}{a}\right)\left(2x - \frac{x^2}{a}\right). $$
Per ogni $x$ fissato, il secondo membro tende a $4x$ quando $a$ cresce senza limite.
:::

::: proof
Sviluppa $(x - a)^2 = x^2 - 2ax + a^2$ e dividi per $a^2$: la prima frazione è $\frac{x^2}{a^2} - \frac{2x}{a} + 1$. Il termine 1 si cancella con il secondo membro, e
$$ \frac{y^2}{2a - 1} = \frac{2x}{a} - \frac{x^2}{a^2} = \frac{1}{a}\left(2x - \frac{x^2}{a}\right). $$
Moltiplichiamo per $2a - 1$, e usiamo $\frac{2a - 1}{a} = 2 - \frac{1}{a}$. Per un $x$ fissato, al crescere di $a$, $\frac{1}{a}$ e $\frac{x^2}{a}$ tendono a 0, quindi il prodotto tende a $2 \cdot 2x = 4x$.
:::

La @fig:con-family mostra la famiglia. La tabella dà $y^2$ in $x = 1$, cioè nel punto sopra il fuoco.

| $a$ | 1.5 | 3 | 6 | 100 | parabola |
|---|---|---|---|---|---|
| $y^2$ in $x = 1$ | 1.78 | 2.78 | 3.36 | 3.96 | 4 |

::: figure fig:con-family {fig=s24-con-family width=0.45}
Ellissi con vertice $(0, 0)$ e fuoco $F = (1, 0)$, per $a = 1.5$, 3 e 6, e la parabola $y^2 = 4x$ (spessa). Più l'ellisse è lunga, più si avvicina alla parabola vicino all'origine.
:::

La parabola $y^2 = 4x$ è l'ellisse con vertice $(0, 0)$ e fuoco $(1, 0)$ il cui altro estremo è andato all'infinito. Il secondo fuoco se n'è andato insieme. In questo senso il punto $(1, 0)$ è un fuoco della parabola $y^2 = 4x$, e il Capitolo 5 mostra che questo fuoco ha un significato proprio, insieme a una retta chiamata direttrice.

::: example ex:con-parabola-family (Ingrandire la famiglia)
Metti il fuoco in $(f, 0)$, con $f > 0$, invece che in $(1, 0)$. Ogni lunghezza viene moltiplicata per $f$, e il limite è la parabola $\frac{y^2}{f^2} = 4\frac{x}{f}$, cioè $y^2 = 4fx$. Per esempio, $y^2 = 12x$ ha fuoco $(3, 0)$, e $x^2 = 4fy$ è la stessa parabola ruotata in modo da aprirsi verso l'alto: $y = \frac{x^2}{4f}$. Quindi $y = x^2$ ha fuoco $\left(0, \frac{1}{4}\right)$.
:::

::: check chk:con-parabola
1. Con quale ingrandimento $y = 3x^2$ diventa $y = x^2$? Verifica con il punto $(1, 3)$.
2. L'ellisse $\frac{x^2}{9} + \frac{y^2}{4} = 1$ è simile a $\frac{x^2}{36} + \frac{y^2}{16} = 1$? È simile a $\frac{x^2}{4} + \frac{y^2}{1} = 1$?
3. Trova l'ellisse con vertice $(0, 0)$, fuoco $(1, 0)$ e $a = 5$, e il valore di $y^2$ in $x = 1$.
4. Trova il fuoco di $y^2 = 8x$ e di $y = \frac{x^2}{8}$.
:::
