---
title: Soluzioni
source: content/S15-polynomials-and-quadratic-equations/12-line-meets-parabola/solutions.md
source_hash: "bbbced75"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:sys-substitution
1. $x^2 - 2x = x + 4$ dà $x^2 - 3x - 4 = 0$, quindi $x = 4$ oppure $x = -1$. Poi $y = x + 4$ dà le soluzioni $(4, 8)$ e $(-1, 3)$. Verifica: $16 - 8 = 8$ e $1 + 2 = 3$.
2. $y = 3 - x$ dà $x^2 + (3 - x)^2 = 29$, cioè $x^2 - 3x - 10 = 0$. Quindi $x = 5$ oppure $x = -2$, e le soluzioni sono $(5, -2)$ e $(-2, 5)$.
3. $y = 2x + 1$ dà $x(2x + 1) = 3$, cioè $2x^2 + x - 3 = 0$. Quindi $x = 1$ oppure $x = -\frac32$, e le soluzioni sono $(1, 3)$ e $\left(-\frac32, -2\right)$.
4. Lo studente ha calcolato $y$ usando la circonferenza. Con $y = x + 1$, la radice 3 dà solo $(3, 4)$ e la radice $-4$ dà solo $(-4, -3)$. Le coppie $(3, -4)$ e $(-4, 3)$ non stanno sulla retta.
:::

::: answer chk:sys-how-many
1. (a) $x^2 - 4x + 4 = 0$, $D = 0$: un punto, $(2, 2)$. (b) $x^2 - 5x + 6 = 0$, $D = 1 > 0$: due punti, $(2, 2)$ e $(3, 4)$. (c) $x^2 - 2x + 2 = 0$, $D = -4 < 0$: nessun punto.
2. $x^2 - 6x + 11 - n = 0$ ha $D' = 9 - 11 + n = n - 2$. Quindi ci sono due punti quando $n > 2$.
3. $x^2 + 2x + 1 = (x + 1)^2 = 0$ ha la radice doppia $-1$. Il punto comune è $(-1, 2)$.
4. No. L'equazione risolvente è di secondo grado e ha al massimo due radici (@prop:zp-at-most-two).
:::

::: answer chk:sys-tangent
1. Qui $t = -2$, quindi la tangente è $y = -4x - 4$.
2. $x^2 - 4x + 3 = 0$ ha $D = 4 > 0$: la retta $y = 4x - 3$ interseca la parabola in due punti, quindi non è una tangente. $x^2 - 4x + 4 = (x - 2)^2$: la retta $y = 4x - 4$ è la tangente nel punto $(2, 4)$.
3. $f(1) = 1$ e la pendenza è $2 \cdot 2 \cdot 1 - 1 = 3$. La tangente è $y = 1 + 3(x - 1) = 3x - 2$.
4. $-8 = 2t - t^2$ dà $t^2 - 2t - 8 = 0$, quindi $t = 4$ oppure $t = -2$. Le tangenti sono $y = 8x - 16$ e $y = -4x - 4$.
:::

::: answer chk:sys-symmetric
1. (a) e (c) sono simmetriche. (b) non lo è, perché $x - y$ diventa $y - x$.
2. $16 - 2P = 10$ dà $P = 3$, e $t^2 - 4t + 3 = 0$ dà 1 e 3. Le soluzioni sono $(1, 3)$ e $(3, 1)$.
3. $x^2 y + x y^2 = PS = 3P = 6$, quindi $P = 2$. Poi $t^2 - 3t + 2 = 0$ dà 1 e 2. Le soluzioni sono $(1, 2)$ e $(2, 1)$.
4. $9 - 2P = 5$ dà $P = 2$. I punti comuni sono $(1, 2)$ e $(2, 1)$.
:::

::: answer chk:sys-two-parabolas
1. $x^2 - 3 = 2x^2 - 7$ dà $x^2 = 4$. I punti comuni sono $(2, 1)$ e $(-2, 1)$.
2. $x^2 + 4x = x^2 + 2x + 6$ dà $2x = 6$, quindi $x = 3$. Il punto comune è $(3, 21)$.
3. $x^2 + 1 = x^2 - 1$ dà $1 = -1$, che è falso per ogni $x$.
4. $x^2 = -x^2 + n$ dà $2x^2 = n$. Ci sono due punti comuni esattamente quando $n > 0$.
:::

## Esercizi

::: solution exr:sys-solve
(a) $x^2 - 2x - 3 = 0$: $(3, 9)$ e $(-1, 1)$. (b) $x^2 - 2x - 3 = 0$: $(3, 6)$ e $(-1, -2)$. (c) $y = x - 2$ e $x^2 - 2x - 8 = 0$: $(4, 2)$ e $(-2, -4)$. (d) $y = x - 5$ e $2x^2 - 10x + 12 = 0$: $(2, -3)$ e $(3, -2)$.
:::

::: solution exr:sys-how-many
(a) $x^2 + 2x + 1 = 0$: un punto, $(-1, 2)$. (b) $x^2 + 2x + 2 = 0$ ha $D = -4$: nessun punto. (c) $x^2 + x - 2 = 0$: due punti, $(1, 6)$ e $(-2, 3)$. (d) Una retta verticale: un punto, $(7, 66)$.
:::

::: solution exr:sys-tangent-check
(a) $x^2 - 4x + 4 = (x - 2)^2$: una tangente nel punto $(2, 4)$. (b) $x^2 + 6x + 9 = (x + 3)^2$: una tangente nel punto $(-3, 9)$. (c) $x^2 - 2x + 2 = 0$ ha $D = -4$: nessun punto comune, quindi non è una tangente. (d) Un punto comune, $(1, 1)$, ma la retta è verticale, quindi non è una tangente.
:::

::: solution exr:sys-tangent-at
(a) $y = 6x - 9$ (b) $y = -x - \frac14$ (c) $y = 0$.
:::

::: solution exr:sys-symmetric-basic
(a) $t^2 - 9t + 20 = 0$: $(4, 5)$ e $(5, 4)$. (b) $t^2 - t - 6 = 0$: $(3, -2)$ e $(-2, 3)$. (c) $S^2 = 4 < 20 = 4P$: nessuna soluzione.
:::

::: solution exr:sys-two-parabolas
(a) $2x^2 = 8$: $(2, 3)$ e $(-2, 3)$. (b) $3x = 6$: un punto, $(2, 6)$.
:::

::: solution exr:sys-n
L'equazione risolvente è $x^2 - 2x - n = 0$, con $D' = 1 + n$. Ci sono due punti quando $n > -1$, un punto quando $n = -1$ e nessun punto quando $n < -1$. Per $n = -1$ l'equazione è $(x - 1)^2 = 0$ e il punto è $(1, 1)$.
:::

::: solution exr:sys-k-origin
L'equazione risolvente è $x^2 - (1 + k)x + 4 = 0$, con $D = (1 + k)^2 - 16$. Quindi $D = 0$ quando $1 + k = 4$ oppure $1 + k = -4$, cioè $k = 3$ oppure $k = -5$. Per $k = 3$: $(x - 2)^2 = 0$ e il punto di contatto è $(2, 6)$. Per $k = -5$: $(x + 2)^2 = 0$ e il punto di contatto è $(-2, 10)$.
:::

::: solution exr:sys-tangent-general
(a) $f(2) = 0$ e la pendenza è $2 \cdot 2 - 2 = 2$: $y = 2x - 4$. Verifica: $x^2 - 2x - (2x - 4) = (x - 2)^2$. (b) $f(3) = 0$ e la pendenza è $-2 \cdot 3 + 2 = -4$: $y = -4x + 12$. Verifica: $-x^2 + 2x + 3 - (-4x + 12) = -(x - 3)^2$.
:::

::: solution exr:sys-tangent-point
La tangente $y = 2tx - t^2$ passa per $(1, -3)$ quando $-3 = 2t - t^2$, cioè $t^2 - 2t - 3 = 0$. Quindi $t = 3$ oppure $t = -1$. Le tangenti sono $y = 6x - 9$, con punto di contatto $(3, 9)$, e $y = -2x - 1$, con punto di contatto $(-1, 1)$.
:::

::: solution exr:sys-rectangle
(a) $x + y = 7$ e $x^2 + y^2 = 25$. Quindi $49 - 2P = 25$, $P = 12$, e i lati sono 3 cm e 4 cm. (b) $xy = 12$ e $x^2 + y^2 = 25$. Quindi $S^2 = 25 + 24 = 49$ e $S = 7$, poiché i lati sono positivi. Anche qui i lati sono 3 cm e 4 cm. (c) $x + y = 7$ e $x^2 + y^2 = 16$ danno $P = \frac{33}{2}$. Ma $S^2 - 4P = 49 - 66 < 0$, quindi non esiste un rettangolo con queste proprietà.
:::

::: solution exr:sys-circle-line
$x^2 + (2x - 5)^2 = 10$ dà $5x^2 - 20x + 15 = 0$, cioè $x^2 - 4x + 3 = 0$. Quindi $x = 1$ oppure $x = 3$, e i punti sono $(1, -3)$ e $(3, 1)$. Verifica: $1 + 9 = 10$ e $9 + 1 = 10$.
:::

::: solution exr:sys-word
Siano $x$ m e $y$ m i lati. Allora $xy = 60$ e $x^2 + y^2 = 169$. Quindi $S^2 = 169 + 120 = 289$ e $S = 17$. I lati sono le radici di $t^2 - 17t + 60 = 0$: il giardino è lungo 12 m e largo 5 m.
:::

::: solution exr:sys-ball
(a) $2 + x - 0.1x^2 = 0.5x + 1$ dà $x^2 - 5x - 10 = 0$, quindi $x = \frac{5 \pm \sqrt{65}}{2}$. Solo la radice positiva è sulla rampa: $x = \frac{5 + \sqrt{65}}{2} \approx 6.53$. L'altezza è $0.5x + 1 = \frac{9 + \sqrt{65}}{4} \approx 4.27$ m. (b) L'altezza sopra la rampa è $1 + 0.5x - 0.1x^2 = -0.1(x - 2.5)^2 + 1.625$. L'altezza massima è 1.625 m, in $x = 2.5$.
:::

::: hint exr:sys-symmetric-hard
Con $S$ e $P$ il sistema è $S + P = 11$, $SP = 30$. Quindi $S$ e $P$ sono 5 e 6, in un ordine o nell'altro. Per $S = 5$, $P = 6$ si ottengono 2 e 3. Per $S = 6$, $P = 5$ si ottengono 1 e 5. Le soluzioni sono $(2, 3)$, $(3, 2)$, $(1, 5)$ e $(5, 1)$.
:::

::: hint exr:sys-circle-tangent
Qui $P = \frac{S^2 - 25}{2}$. C'è un punto comune quando $S^2 = 4P$, cioè $S^2 = 2S^2 - 50$, ossia $S^2 = 50$. Quindi $S = 5\sqrt2$ oppure $S = -5\sqrt2$. La radice doppia è $\frac{S}{2}$, quindi il punto è $\left(\frac{S}{2}, \frac{S}{2}\right)$. Il raggio verso questo punto ha pendenza 1, e la retta ha pendenza $-1$. Il prodotto è $-1$.
:::

::: hint exr:sys-tangent-perpendicular
(a) Risolvi $2tx - t^2 = 2ux - u^2$: l'equazione è $2(t - u)x = (t - u)(t + u)$. Dividi per $t - u \ne 0$. Allora $y = 2t \cdot \frac{t + u}{2} - t^2 = tu$. (b) Le pendenze sono $2t$ e $2u$. Sono perpendicolari quando $4tu = -1$, cioè $tu = -\frac14$. Per il punto (a), questa è l'ordinata del punto d'incontro.
:::

::: hint exr:sys-two-points-line
I numeri $r$ e $s$ sono radici di $x^2 = mx + n$, cioè di $x^2 - mx - n = 0$. Questa equazione ha al massimo due radici, quindi le sue radici sono esattamente $r$ e $s$. Le formule di Viète danno $r + s = m$ e $rs = -n$. Per $r = -1$ e $s = 2$: $m = 1$ e $n = 2$, la retta $y = x + 2$.
:::

::: hint exr:sys-parabola-through
Il punto $(2, 4)$ sta sulla parabola: $4a + 2b = 4$. La tangente in $x = 2$ ha pendenza $4a + b$ per la @prop:sys-tangent-general, e la retta $y = 4$ ha pendenza 0. Quindi $b = -4a$ e $4a - 8a = 4$. Si ottiene $a = -1$ e $b = 4$. Verifica: $-x^2 + 4x - 4 = -(x - 2)^2$.
:::

::: hint exr:sys-archimedes
(a) Le tangenti sono $y = 2rx - r^2$ e $y = 2sx - s^2$. Risolvi come nell'@exr:sys-tangent-perpendicular. (b) La corda ha pendenza $\frac{s^2 - r^2}{s - r} = r + s$, e la tangente in $M$ ha pendenza $2 \cdot \frac{r + s}{2} = r + s$. (c) La tangente in $x = r$ è $y = (2ar + b)x + c - ar^2$. La corda ha pendenza $\frac{f(s) - f(r)}{s - r} = a(r + s) + b$. (d) $R = (-1, 1)$, $M = (0, 0)$ e $Q = (1, 1)$. Il triangolo ha base 2 e altezza 1, quindi la sua area è 1. L'area tra la corda e la parabola è $\frac43$.
:::
