---
title: Soluzioni
source: content/S17-functions-and-graphs/12-sign-charts/solutions.md
source_hash: "d4731dac"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:sgn-chart
1. I fattori $(-2)^3 = -8$, $-4$ e $-7$ sono negativi, e 5 è positivo. Tre fattori negativi danno un numero negativo.
2. Gli zeri sono $-3$, 2 e 5, tutti distinti, con la costante 1. Da destra a sinistra i segni sono $+$, $-$, $+$, $-$. Quindi l'insieme delle soluzioni di $(x + 3)(x - 2)(x - 5) < 0$ è $(-\infty, -3) \cup (2, 5)$.
3. Si ha $x(5 - x) = -x(x - 5)$, quindi la disequazione è $x(x - 5) \le 0$. Per la @prop:dom-two-factors l'insieme delle soluzioni è $[0, 5]$.
:::

::: answer chk:sgn-polynomial
1. $x^3 - 4x = x(x - 2)(x + 2)$, con gli zeri $-2$, 0 e 2. I segni da destra a sinistra sono $+$, $-$, $+$, $-$. L'insieme delle soluzioni è $(-\infty, -2] \cup [0, 2]$.
2. Le radici sono $-1$ con esponente 3, 2 con esponente 2 e 5 con esponente 1. Su $(5, \infty)$ il segno è $+$. Cambia in 5, quindi è $-$ su $(2, 5)$. Non cambia in 2, quindi è $-$ su $(-1, 2)$. Cambia in $-1$, quindi è $+$ su $(-\infty, -1)$. L'insieme delle soluzioni è $(-\infty, -1) \cup (5, \infty)$.
3. Il fattore $x^2 + 2x + 5$ ha discriminante $4 - 20 = -16 < 0$ e coefficiente direttore 1. Per la @prop:sgn-no-root la disequazione ha le stesse soluzioni di $x - 3 \ge 0$. L'insieme delle soluzioni è $[3, \infty)$.
:::

::: answer chk:sgn-rational
1. Gli zeri sono $-2$ e 4. Il quoziente è negativo su $(-2, 4)$ e vale 0 in 4, e $-2$ non appartiene al dominio. L'insieme delle soluzioni è $(-2, 4]$.
2. Il dominio è $x \ne 0$. Si ottiene $\frac{1}{x} - 1 = \frac{1 - x}{x} < 0$, cioè $\frac{x - 1}{x} > 0$. L'insieme delle soluzioni è $(-\infty, 0) \cup (1, \infty)$.
3. Il dominio è $x \ne 3$. Si ottiene $\frac{x + 1}{x - 3} - 2 = \frac{x + 1 - 2x + 6}{x - 3} = \frac{7 - x}{x - 3} \ge 0$, cioè $\frac{x - 7}{x - 3} \le 0$. L'insieme delle soluzioni è $(3, 7]$.
:::

::: answer chk:sgn-abs-roots
1. Entrambi i membri non sono negativi, quindi eleviamo al quadrato: $x^2 - 4x + 4 \le x^2 + 8x + 16$, cioè $-12 \le 12x$. L'insieme delle soluzioni è $[-1, \infty)$.
2. Caso $x \ge -1$: $x + 1 > 2x$ dà $x < 1$, quindi $-1 \le x < 1$. Caso $x < -1$: $-x - 1 > 2x$ dà $x < -\frac{1}{3}$, quindi tutti gli $x < -1$. L'insieme delle soluzioni è $(-\infty, 1)$.
3. Per la prima parte della @prop:sgn-sqrt servono $2x + 3 \ge 0$, $x > 0$ e $2x + 3 < x^2$. L'ultima condizione è $(x - 3)(x + 1) > 0$, quindi $x < -1$ oppure $x > 3$. Mettendo tutto insieme l'insieme delle soluzioni è $(3, \infty)$.
:::

::: answer chk:sgn-uses
1. Serve $x^2 - 5x + 4 = (x - 1)(x - 4) \ge 0$. Il dominio naturale è $(-\infty, 1] \cup [4, \infty)$.
2. Risolviamo $x^2 - x - 2 = (x - 2)(x + 1) > 0$. La parabola sta sopra la retta su $(-\infty, -1) \cup (2, \infty)$.
3. Il lato lungo il muro è $30 - 2x$ metri, quindi $0 < x < 15$. Serve $x(30 - 2x) \ge 100$, cioè $x^2 - 15x + 50 \le 0$, ossia $(x - 5)(x - 10) \le 0$. Quindi $x$ va da 5 m a 10 m.
:::

## Esercizi

::: solution exr:sgn-product-sign
(a) Tre fattori sono negativi, quindi il numero è negativo. (b) La potenza $(-1.5)^4$ è positiva, e $-2$ e $-7$ sono negativi. Due fattori negativi danno un numero positivo. (c) I fattori sono $-2$, $-5$ e $-3$. Tre fattori negativi danno un numero negativo.
:::

::: solution exr:sgn-chart-basic
(a) Gli zeri sono $-4$ e 1. L'insieme delle soluzioni è $(-\infty, -4) \cup (1, \infty)$.

(b) Gli zeri sono $-3$, 0 e 2, e i segni da destra a sinistra sono $+$, $-$, $+$, $-$. L'insieme delle soluzioni è $(-\infty, -3] \cup [0, 2]$.

(c) $(2 - x)(x + 5) = -(x - 2)(x + 5)$, quindi la disequazione è $(x - 2)(x + 5) \le 0$. L'insieme delle soluzioni è $[-5, 2]$.
:::

::: solution exr:sgn-poly-factored
(a) $(x + 2)^2 > 0$ per $x \ne -2$, quindi serve $x - 1 > 0$. L'insieme delle soluzioni è $(1, \infty)$. Il numero $-2$ non è soluzione, poiché lì il valore è 0.

(b) Per $x \ne 3$ serve $x + 1 \le 0$, e in $x = 3$ il valore è 0. L'insieme delle soluzioni è $(-\infty, -1] \cup \{3\}$.

(c) La radice 0 ha esponente 2 e la radice 4 ha esponente 3. Il segno è $+$ su $(4, \infty)$, $-$ su $(0, 4)$ e $-$ su $(-\infty, 0)$. L'insieme delle soluzioni è $\{0\} \cup [4, \infty)$.
:::

::: solution exr:sgn-quotient-basic
(a) Gli zeri sono $-1$ e 3, e il quoziente è negativo tra i due. L'insieme delle soluzioni è $(-1, 3)$.

(b) Gli zeri sono $-\frac{1}{2}$ e 2. Il quoziente è positivo su $\left(-\infty, -\frac{1}{2}\right)$ e su $(2, \infty)$, e vale 0 in $-\frac{1}{2}$. L'insieme delle soluzioni è $\left(-\infty, -\frac{1}{2}\right] \cup (2, \infty)$.
:::

::: solution exr:sgn-abs-basic
(a) $-5 < x - 3 < 5$, quindi $-2 < x < 8$. L'insieme delle soluzioni è $(-2, 8)$.

(b) $2x + 1 \le -3$ oppure $2x + 1 \ge 3$, quindi $x \le -2$ oppure $x \ge 1$. L'insieme delle soluzioni è $(-\infty, -2] \cup [1, \infty)$.
:::

::: solution exr:sgn-domain-basic
(a) $x^2 - 9 = (x - 3)(x + 3) \ge 0$. Il dominio naturale è $(-\infty, -3] \cup [3, \infty)$.

(b) Serve $x - x^2 > 0$, cioè $x(1 - x) > 0$, ossia $x(x - 1) < 0$. Il dominio naturale è $(0, 1)$.
:::

::: solution exr:sgn-poly-cubic
(a) Il valore in 1 è 0, e $x^3 - 7x + 6 = (x - 1)(x^2 + x - 6) = (x - 1)(x - 2)(x + 3)$. I segni da destra a sinistra sono $+$, $-$, $+$, $-$. L'insieme delle soluzioni è $(-\infty, -3) \cup (1, 2)$.

(b) Per il Capitolo 9, $2x^3 + 3x^2 - 8x + 3 = (x + 3)(2x - 1)(x - 1)$, con gli zeri $-3$, $\frac{1}{2}$ e 1 e coefficiente direttore 2. L'insieme delle soluzioni è $\left[-3, \frac{1}{2}\right] \cup [1, \infty)$.
:::

::: solution exr:sgn-poly-quartic
$x^4 - 5x^2 + 4 = (x^2 - 1)(x^2 - 4) = (x + 2)(x + 1)(x - 1)(x - 2)$. I segni da destra a sinistra sono $+$, $-$, $+$, $-$, $+$. L'insieme delle soluzioni è $[-2, -1] \cup [1, 2]$.
:::

::: solution exr:sgn-no-root-factor
(a) $x^3 - 8 = (x - 2)(x^2 + 2x + 4)$, e $x^2 + 2x + 4$ ha discriminante $4 - 16 < 0$. Per la @prop:sgn-no-root serve $x - 2 > 0$. L'insieme delle soluzioni è $(2, \infty)$.

(b) $x^4 + x^2 - 2 = (x^2 + 2)(x^2 - 1)$, e $x^2 + 2 > 0$. Serve $(x - 1)(x + 1) \le 0$. L'insieme delle soluzioni è $[-1, 1]$.
:::

::: solution exr:sgn-rational-move
(a) Il dominio è $x \ne 2$. Si ottiene $\frac{x + 1}{x - 2} - 3 = \frac{7 - 2x}{x - 2} \le 0$, cioè $\frac{2x - 7}{x - 2} \ge 0$. L'insieme delle soluzioni è $(-\infty, 2) \cup \left[\frac{7}{2}, \infty\right)$.

(b) Il dominio è $x \ne 1$ e $x \ne -2$. Si ottiene
$$ \frac{1}{x - 1} - \frac{2}{x + 2} = \frac{x + 2 - 2(x - 1)}{(x - 1)(x + 2)} = \frac{4 - x}{(x - 1)(x + 2)} < 0, $$
cioè $\frac{x - 4}{(x - 1)(x + 2)} > 0$. Gli zeri $-2$, 1 e 4 sono distinti, e i segni da destra a sinistra sono $+$, $-$, $+$, $-$. L'insieme delle soluzioni è $(-2, 1) \cup (4, \infty)$.
:::

::: solution exr:sgn-rational-repeated
Il dominio è $x \ne 0$ e $x \ne 3$. Per $x \ne 1$ il numeratore è positivo, quindi il quoziente ha il segno di $x(x - 3)$. Questo è positivo su $(-\infty, 0)$ e su $(3, \infty)$. In $x = 1$ il valore è 0, quindi anche 1 è soluzione. L'insieme delle soluzioni è $(-\infty, 0) \cup \{1\} \cup (3, \infty)$. La soluzione $x = 1$ è facile da perdere.
:::

::: solution exr:sgn-abs-two
Per $x \ge 1$ la somma è $2x + 1$, e $2x + 1 < 5$ dà $x < 2$. Per $-2 \le x < 1$ la somma è $(1 - x) + (x + 2) = 3 < 5$, quindi tutti questi $x$ sono soluzioni. Per $x < -2$ la somma è $-2x - 1$, e $-2x - 1 < 5$ dà $x > -3$. L'insieme delle soluzioni è $(-3, 2)$.
:::

::: solution exr:sgn-sqrt-ineq
(a) Servono $x + 3 \ge 0$, $x - 3 > 0$ e $x + 3 < (x - 3)^2$. L'ultima condizione è $x^2 - 7x + 6 > 0$, cioè $(x - 1)(x - 6) > 0$. Con $x > 3$ questo dà $x > 6$. L'insieme delle soluzioni è $(6, \infty)$.

(b) Caso $x < 2$: serve $4 - x \ge 0$, il che è vero. Caso $x \ge 2$: serve $4 - x > (x - 2)^2$, cioè $x^2 - 3x < 0$, quindi $0 < x < 3$. Questo caso dà $2 \le x < 3$. L'insieme delle soluzioni è $(-\infty, 3)$.
:::

::: solution exr:sgn-graphs-above
Risolviamo $x^3 - x^2 - 2x = x(x - 2)(x + 1) > 0$. I segni da destra a sinistra sono $+$, $-$, $+$, $-$. La cubica sta sopra su $(-1, 0) \cup (2, \infty)$, e i grafici si incontrano in $x = -1$, 0 e 2.
:::

::: solution exr:sgn-box-design
(a) La base è $24 - 2x$ per $9 - 2x$ e l'altezza è $x$. I lati devono essere positivi, quindi $0 < x < 4.5$.

(b) $V(x) = 4x^3 - 66x^2 + 216x$, e $2(x - 2)^2(2x - 25) = 2(2x^3 - 33x^2 + 108x - 100) = 4x^3 - 66x^2 + 216x - 200$.

(c) Per $0 < x < 4.5$ il fattore $2x - 25$ è negativo e $(x - 2)^2 \ge 0$. Quindi $V(x) \le 200$, con uguaglianza solo per $x = 2$. Il volume massimo è 200 cm³, per $x = 2$ cm.
:::

::: solution exr:sgn-parameter
(a) Se $k^2 - 16 < 0$, per la @prop:par-sign il valore è positivo per ogni $x$. Se $k^2 - 16 \ge 0$, il polinomio ha una radice, in cui vale 0. Quindi la risposta è $-4 < k < 4$.

(b) Per $k = 0$ il valore in $x = 1$ è $4 > 0$. Per $k > 0$ il valore in $x = 0$ è $k > 0$. Per $k < 0$ non deve esserci alcuna radice, cioè $16 - 4k^2 < 0$, ossia $k^2 > 4$. Allora per la @prop:par-sign il valore ha il segno di $k$, che è negativo. Se $-2 \le k < 0$ c'è una radice, con valore 0. Quindi la risposta è $k < -2$.
:::

::: solution exr:sgn-means-apply
(a) Poniamo $x = \frac{a}{b} > 0$. Allora $\frac{a}{b} + \frac{b}{a} = x + \frac{1}{x} \ge 2$ per la @prop:sgn-reciprocal, con uguaglianza solo per $x = 1$, cioè $a = b$.

(b) $(x - 2)^2(x + 4) = (x^2 - 4x + 4)(x + 4) = x^3 - 12x + 16$. Per $x > 0$,
$$ x^2 + \frac{16}{x} - 12 = \frac{x^3 - 12x + 16}{x} = \frac{(x - 2)^2(x + 4)}{x} \ge 0, $$
poiché nessuno dei fattori $(x - 2)^2$ e $x + 4$ è negativo, e $x > 0$. L'uguaglianza vale solo per $x = 2$.
:::

::: solution exr:sgn-abs-quadratic
Suggerimento. Se $x \le 0$, allora $3x \le 0 \le \lvert x^2 - 4 \rvert$, quindi non c'è soluzione. Per $x > 0$, la @prop:abs-basic dà $-3x < x^2 - 4 < 3x$. La disuguaglianza di destra è $(x - 4)(x + 1) < 0$, e quella sinistra è $(x + 4)(x - 1) > 0$. Con $x > 0$ l'insieme delle soluzioni è $(1, 4)$.
:::

::: solution exr:sgn-sum-fractions
Suggerimento. Con denominatore comune $x(x - 1)(x - 2)$, la somma è
$$ \frac{(x - 1)(x - 2) + x(x - 2) + x(x - 1)}{x(x - 1)(x - 2)} = \frac{3x^2 - 6x + 2}{x(x - 1)(x - 2)}. $$
Il numeratore ha radici $1 \pm \frac{\sqrt{3}}{3}$, circa 0.42 e 1.58. I cinque zeri $0 < 1 - \frac{\sqrt{3}}{3} < 1 < 1 + \frac{\sqrt{3}}{3} < 2$ sono distinti, e la costante è 3. Per la @prop:sgn-rational e il @cor:sgn-alternate, l'insieme delle soluzioni è
$$ \left(0, 1 - \tfrac{\sqrt{3}}{3}\right) \cup \left(1, 1 + \tfrac{\sqrt{3}}{3}\right) \cup (2, \infty). $$
:::

::: solution exr:sgn-three-means
Suggerimento. (a) Sviluppa entrambi i membri; ciascuno è uguale a $a^3 + b^3 + c^3 - 3abc$.

(b) Per $a, b, c \ge 0$ entrambi i fattori del membro di destra in (a) non sono negativi. Ponendo $a^3 = u$, $b^3 = v$ e $c^3 = w$ si ottiene $u + v + w \ge 3\sqrt[3]{uvw}$. L'uguaglianza vale solo quando $u = v = w$.

(c) Per $0 < x < 6$ i tre numeri $4x$, $12 - 2x$ e $12 - 2x$ sono positivi con somma 24. Per la (b) il loro prodotto è al massimo $8^3 = 512$. Quindi $x(12 - 2x)^2 \le \frac{512}{4} = 128$. L'uguaglianza vale quando $4x = 12 - 2x$, cioè $x = 2$.
:::
