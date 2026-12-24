---
title: La parabola generale
source: content/S15-polynomials-and-quadratic-equations/09-parabolas/03-par-general.md
source_hash: "1c6c871c"
translator: agent
reviewed_by: ""
---

Il grafico di $y = x^2 - 4x + 3$ è una parabola, ma dov'è il suo vertice? L'equazione non è in forma del vertice. Il Capitolo 7 ci ha insegnato a portarla in questa forma: si completa il quadrato. Poi la Sezione 2 completa il lavoro.

## Il vertice di $y = ax^2 + bx + c$

Completa il quadrato: $x^2 - 4x + 3 = (x - 2)^2 - 4 + 3 = (x - 2)^2 - 1$. Quindi il grafico di $y = x^2 - 4x + 3$ è il grafico di $y = x^2$ traslato di 2 a destra e di 1 in basso. Il suo vertice è $(2, -1)$ e il suo asse è $x = 2$. Gli stessi passaggi valgono per ogni funzione quadratica.

::: theorem thm:par-vertex (La parabola generale)
Sia $a \ne 0$ e sia $D = b^2 - 4ac$. Il grafico di $y = ax^2 + bx + c$ è il grafico di $y = ax^2$ traslato. È una parabola con

1. vertice $\left(-\frac{b}{2a}, -\frac{D}{4a}\right)$ e asse di simmetria $x = -\frac{b}{2a}$;
2. concavità rivolta verso l'alto se $a > 0$ e verso il basso se $a < 0$;
3. intersezione con l'asse $y$ nel punto $(0, c)$;
4. due intersezioni con l'asse $x$ se $D > 0$, una se $D = 0$, nessuna se $D < 0$. Le intersezioni con l'asse $x$ sono i punti $(r, 0)$ dove $r$ è una radice di $ax^2 + bx + c = 0$.
:::

::: proof
Per la @prop:cs-general-form,
$$ ax^2 + bx + c = a(x - h)^2 + k \quad\text{con}\quad h = -\frac{b}{2a}, \quad k = c - \frac{b^2}{4a} = \frac{4ac - b^2}{4a} = -\frac{D}{4a}. $$
Quindi i punti 1 e 2 seguono dalla @prop:par-vertex-form.

3. Ponendo $x = 0$ si ottiene il valore $a \cdot 0 + b \cdot 0 + c = c$.

4. Un punto $(r, 0)$ appartiene al grafico esattamente quando $ar^2 + br + c = 0$, cioè quando $r$ è una radice. Per il @thm:qf-discriminant l'equazione ha due radici se $D > 0$, una se $D = 0$ e nessuna se $D < 0$.
:::

Quindi ogni funzione quadratica ha come grafico una parabola, e tutte queste parabole sono copie dei grafici $y = ax^2$. Due parabole con lo stesso $a$ sono congruenti: una è l'altra traslata.

::: example ex:par-vertex
Trova il vertice, l'asse e le intersezioni di $y = -2x^2 + 4x + 6$.

Qui $a = -2$, $b = 4$, $c = 6$. L'ascissa del vertice è $x = -\frac{4}{2 \cdot (-2)} = 1$. L'ordinata è il valore in $x = 1$: $-2 + 4 + 6 = 8$. Quindi il vertice è $(1, 8)$, l'asse è $x = 1$ e la parabola ha la concavità rivolta verso il basso. L'intersezione con l'asse $y$ è $(0, 6)$. L'equazione $-2x^2 + 4x + 6 = 0$ diventa $x^2 - 2x - 3 = 0$, cioè $(x - 3)(x + 1) = 0$. Quindi le intersezioni con l'asse $x$ sono $(-1, 0)$ e $(3, 0)$.
:::

Nell'esempio abbiamo trovato l'ordinata del vertice come valore $f(1)$, non con $-\frac{D}{4a}$. Entrambi danno lo stesso numero: $D = 16 + 48 = 64$ e $-\frac{64}{-8} = 8$. Calcolare il valore in $x = -\frac{b}{2a}$ è spesso il modo più semplice.

::: pitfall pit:par-vertex-sign
L'ascissa del vertice è $x = -\frac{b}{2a}$, con il segno meno. Per $y = x^2 + 6x + 5$ il vertice sta in $x = -3$, non in $x = 3$. Verifica con il quadrato completo: $(x + 3)^2 - 4$.
:::

## Sei figure

Il segno di $a$ determina la concavità e il segno di $D$ determina il numero di intersezioni con l'asse $x$. Insieme danno sei figure (@fig:par-cases-up e @fig:par-cases-down).

::: figure fig:par-cases-up {fig=s15-par-cases-up width=1}
I tre casi con $a > 0$: (a) $D > 0$, due intersezioni con l'asse $x$; (b) $D = 0$, il vertice sull'asse $x$; (c) $D < 0$, l'intera parabola sopra l'asse $x$.
:::

::: figure fig:par-cases-down {fig=s15-par-cases-down width=1}
I tre casi con $a < 0$: (a) $D > 0$, due intersezioni con l'asse $x$; (b) $D = 0$, il vertice sull'asse $x$; (c) $D < 0$, l'intera parabola sotto l'asse $x$.
:::

I casi (c) ci dicono qualcosa sui valori del polinomio. Se $a > 0$ e $D < 0$, il grafico sta sopra l'asse $x$, quindi tutti i valori sono positivi. Dimostriamolo.

::: proposition prop:par-sign (Un polinomio senza radici)
Sia $a \ne 0$ e $D = b^2 - 4ac < 0$. Allora per ogni $x$ il numero $ax^2 + bx + c$ ha lo stesso segno di $a$.
:::

::: proof
Scrivi $ax^2 + bx + c = a(x - h)^2 + k$ con $k = -\frac{D}{4a}$, come nella dimostrazione del @thm:par-vertex. Allora
$$ \frac{ax^2 + bx + c}{a} = (x - h)^2 + \frac{k}{a} = (x - h)^2 - \frac{D}{4a^2}. $$
Qui $(x - h)^2 \ge 0$ e $-\frac{D}{4a^2} > 0$, perché $D < 0$ e $4a^2 > 0$. Quindi il quoziente è positivo e $ax^2 + bx + c$ ha lo stesso segno di $a$.
:::

Per esempio, $x^2 - x + 1 > 0$ per ogni $x$, perché $a = 1 > 0$ e $D = 1 - 4 = -3 < 0$. Inoltre $-2x^2 + 3x - 5 < 0$ per ogni $x$, perché $a < 0$ e $D = 9 - 40 < 0$.

::: example ex:par-which-picture
A quale figura corrisponde ciascun grafico? Non disegnare.

(a) $y = 3x^2 - x - 2$: $a > 0$, $D = 1 + 24 = 25 > 0$. Concavità verso l'alto, due intersezioni con l'asse $x$.

(b) $y = -x^2 + 6x - 9$: $a < 0$, $D = 36 - 36 = 0$. Concavità verso il basso, il vertice sull'asse $x$, in $(3, 0)$.

(c) $y = -x^2 + 2x - 5$: $a < 0$, $D = 4 - 20 < 0$. Concavità verso il basso, sotto l'asse $x$.
:::

::: pitfall pit:par-c-not-vertex
Il numero $c$ è l'ordinata del punto in cui la parabola incontra l'asse $y$, non l'ordinata del vertice. I due valori coincidono solo quando $b = 0$. Per $y = x^2 - 4x + 3$ l'intersezione con l'asse $y$ è 3, ma l'ordinata del vertice è $-1$.
:::

::: check chk:par-general
1. Trova il vertice e l'asse: (a) $y = x^2 + 8x + 10$ (b) $y = -x^2 + 2x + 3$ (c) $y = 2x^2 - 6x$.
2. Trova tutte le intersezioni di $y = x^2 - 2x - 8$.
3. Quale delle sei figure è il grafico di $y = 2x^2 + 4x + 5$? Che cosa puoi dire sui suoi valori?
4. Il vertice di $y = x^2 + bx + 7$ ha ascissa $x = 3$. Trova $b$ e l'ordinata del vertice.
:::
