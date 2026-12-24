---
title: Soluzioni
source: content/S17-functions-and-graphs/03-symmetry/solutions.md
source_hash: "7fdfae83"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:eo-even
1. $3x^2 - 5$ è pari. $x^2 - x$ non lo è: $f(1) = 0$ e $f(-1) = 2$. $\frac{2}{x^4 + 1}$ è pari. $\sqrt x$ non lo è, perché il suo dominio $[0, \infty)$ non è simmetrico. $\sqrt{9 - x^2}$ ha il dominio simmetrico $[-3, 3]$ ed è pari.
2. $f(-4) = f(4) = -7$ e $f(1) = f(-1) = 2$.
3. $(-3, 5)$ e $(2, 0)$.
4. Su $\mathbb{R}$, sì: $f(-x) = 6 = f(x)$. Su $[0, 1]$, no: il dominio non è simmetrico.
:::

::: answer chk:eo-odd
1. $5x^3 - x$ è dispari. $x^3 + x^2$ non è né pari né dispari: $f(1) = 2$ e $f(-1) = 0$. $\frac{x}{x^2 - 4}$ è dispari sul dominio simmetrico $x \ne \pm2$. $x^3 - 2$ non è dispari, perché $f(0) = -2 \ne 0$. $\frac1x$ è dispari.
2. $f(-3) = -4$. Se 0 appartiene al dominio, per la @prop:eo-odd-zero si ha $f(0) = 0$.
3. $(2, -5)$.
4. $f(-x) = (-x)|-x| = -x|x| = -f(x)$, quindi $f$ è dispari.
:::

::: answer chk:eo-algebra
1. $x^7 - 3x$ è dispari e $x^4 + x^2 - 1$ è pari (@prop:eo-polynomial). $x^5 + 1$ non è né pari né dispari: $f(0) = 1$, e $f(1) = 2 \ne f(-1) = 0$. $\frac{x^2}{x^4 + 1}$ è pari diviso pari, quindi pari. $\frac{x^3}{x^2 - 1}$ è dispari diviso pari, quindi dispari, sul dominio $x \ne \pm1$.
2. $f^2$ è dispari per dispari, quindi pari. $g^2$ è pari, e $f g^2$ è dispari per pari, quindi dispari.
3. Tutti gli esponenti sono pari, quindi la funzione è pari per la @prop:eo-polynomial, e il suo grafico è simmetrico rispetto all'asse $y$ per il @thm:eo-even-graph.
4. $f(-x) = -x^3 + ax^2 - x$ e $-f(x) = -x^3 - ax^2 - x$. Sono uguali per ogni $x$ esattamente quando $2ax^2 = 0$ per ogni $x$. Con $x = 1$ si ottiene $a = 0$, e $a = 0$ funziona. Quindi $a = 0$.
:::

::: answer chk:eo-split
1. $E(x) = 2x^4 - 3$ e $O(x) = -x^3 + 5x$.
2. $(x - 2)^2 = x^2 - 4x + 4$, quindi $E(x) = x^2 + 4$ e $O(x) = -4x$.
3. $E(3) = \frac{10 + 4}{2} = 7$, $O(3) = \frac{10 - 4}{2} = 3$, $E(-3) = E(3) = 7$ e $O(-3) = -O(3) = -3$.
4. $O(x) = \frac12\left(\frac{1}{x + 2} - \frac{1}{2 - x}\right) = \frac12 \cdot \frac{(2 - x) - (x + 2)}{4 - x^2} = \frac{-x}{4 - x^2}$.
:::

::: answer chk:eo-centres
1. $f(t - 3) = (t - 3)^2 + 6(t - 3) + 2 = t^2 - 7$, che è pari. Per il @thm:eo-line con $m = -3$, il grafico è simmetrico rispetto a $x = -3$.
2. Qui $p = 3$, quindi $m = -1$ e $f(-1) = -1 + 3 = 2$. Il centro è $(-1, 2)$.
3. Con $m = 1$ e $t = 4$: $f(-3) = f(5) = 7$.
4. $f(1 - t) + f(1 + t) = 4$. Con $t = 3$: $f(-2) + f(4) = 4$, quindi $f(-2) = 4$. Con $t = 0$: $2f(1) = 4$, quindi $f(1) = 2$.
:::

## Esercizi

::: solution exr:eo-classify
(a) Pari: tutti gli esponenti sono pari. (b) Dispari: tutti gli esponenti sono dispari. (c) Né pari né dispari: $f(1) = 2$ e $f(-1) = 0$, quindi $f(-1) \ne f(1)$ e $f(-1) \ne -f(1)$. (d) Pari. (e) Dispari, sul dominio $x \ne 0$. (f) Né pari né dispari: $f(0) = 1 \ne 0$, quindi non è dispari, e $f(1) = 2 \ne f(-1) = 0$, quindi non è pari.
:::

::: solution exr:eo-values
$f(-2) = 5$, $f(3) = -1$, $g(-2) = -5$, $g(3) = 1$ e $g(0) = 0$.
:::

::: solution exr:eo-complete
Pari: i vertici per $x \le 0$ sono $(0, 0)$, $(-1, 2)$ e $(-3, -1)$. Dispari: sono $(0, 0)$, $(-1, -2)$ e $(-3, 1)$.
:::

::: solution exr:eo-sets
(a) Simmetrico. (b) No: contiene 2 ma non $-2$. (c) No: contiene $-1$ ma non 1. (d) Simmetrico. (e) Simmetrico.
:::

::: solution exr:eo-points
(a) $(-1, 4)$, $(3, 2)$ e $(-5, -1)$. (b) $(-1, -4)$, $(3, -2)$ e $(-5, 1)$.
:::

::: solution exr:eo-pair
$f(1) = 1 - 1 - 1 + 2 = 1$ e $f(-1) = -1 - 1 + 1 + 2 = 1$. Ma $f(2) = 4$ e $f(-2) = -8 - 4 + 2 + 2 = -8$. Quindi $f$ non è pari.
:::

::: solution exr:eo-fractions
(a) Il dominio $x \ne \pm3$ è simmetrico, e $\frac{-x}{(-x)^2 - 9} = -\frac{x}{x^2 - 9}$. Dispari.

(b) Il dominio è $\mathbb{R}$, e compaiono solo potenze pari. Pari.

(c) Il dominio è formato da tutti gli $x \ne -1$. Contiene 1 ma non $-1$, quindi non è simmetrico. Né pari né dispari.

(d) Il dominio è $\mathbb{R}$. $\frac{-x^3 + x}{x^2 + 4} = -\frac{x^3 - x}{x^2 + 4}$. Dispari.
:::

::: solution exr:eo-roots
(a) Entrambe richiedono $4 - x^2 \ge 0$, cioè $-2 \le x \le 2$. Il dominio $[-2, 2]$ è simmetrico.

(b) $f(-x) = \sqrt{4 - (-x)^2} = \sqrt{4 - x^2} = f(x)$, e $g(-x) = -x\sqrt{4 - x^2} = -g(x)$.

(c) Un punto $(x, y)$ del grafico di $f$ soddisfa $y \ge 0$ e $y^2 = 4 - x^2$, quindi $x^2 + y^2 = 4$. La sua distanza dall'origine è 2. Il grafico è la semicirconferenza superiore con centro $(0, 0)$ e raggio 2. È simmetrico rispetto all'asse $y$, come afferma il @thm:eo-even-graph.
:::

::: solution exr:eo-split-ex
(a) $E(x) = x^4 - 5$ e $O(x) = -3x^3 + 2x$.

(b) $(x + 3)^2 = x^2 + 6x + 9$, quindi $E(x) = x^2 + 9$ e $O(x) = 6x$.

(c) $E(x) = \frac12\left(\frac{1}{3 + x} + \frac{1}{3 - x}\right) = \frac{3}{9 - x^2}$ e $O(x) = \frac12\left(\frac{1}{3 + x} - \frac{1}{3 - x}\right) = \frac{-x}{9 - x^2}$.

(d) $f(-x) = \frac{-x}{-x - 1} = \frac{x}{x + 1}$. Quindi $E(x) = \frac12 \cdot \frac{x(x + 1) + x(x - 1)}{x^2 - 1} = \frac{x^2}{x^2 - 1}$ e $O(x) = \frac12 \cdot \frac{x(x + 1) - x(x - 1)}{x^2 - 1} = \frac{x}{x^2 - 1}$. Verifica: $\frac{x^2 + x}{x^2 - 1} = \frac{x(x + 1)}{(x - 1)(x + 1)} = \frac{x}{x - 1}$.
:::

::: solution exr:eo-axis-find
(a) $f(t + 5) = t^2 - 22$ è pari, quindi la retta è $x = 5$.

(b) $f(t - 2) = 2(t - 2)^2 + 8(t - 2) - 1 = 2t^2 - 9$ è pari, quindi la retta è $x = -2$.

(c) Le radici sono 1 e 7, con punto medio 4. $f(t + 4) = (t + 3)(t - 3) = t^2 - 9$ è pari, quindi la retta è $x = 4$.

(d) $x^4 - 8x^3 + 24x^2 - 32x + 20 = (x - 2)^4 + 4$. Quindi $f(t + 2) = t^4 + 4$ è pari, e la retta è $x = 2$.
:::

::: solution exr:eo-centre-find
(a) $p = -3$, quindi $m = 1$ e $f(1) = 0$. Il centro è $(1, 0)$.

(b) $p = 6$, quindi $m = -2$ e $f(-2) = -8 + 24 - 18 = -2$. Il centro è $(-2, -2)$.

(c) Con $m = -1$ e $c = 2$, la funzione $g(t) = \frac5t$ è dispari. Il centro è $(-1, 2)$.

(d) $2x - 1 = 2(x - 3) + 5$, quindi $y = 2 + \frac{5}{x - 3}$. Il centro è $(3, 2)$.
:::

::: solution exr:eo-signs
(a) dispari (b) dispari (c) pari (d) pari (e) dispari, perché $f^3 = f^2 \cdot f$ è pari per dispari (f) pari (g) dispari
:::

::: solution exr:eo-extremes
(a) Per $x$ in $[-5, 0]$, $f(x) = f(-x)$ con $-x$ in $[0, 5]$. Quindi $f$ assume su $[-5, 5]$ gli stessi valori che assume su $[0, 5]$. Il valore massimo è 8, in $x = 3$ e $x = -3$. Il valore minimo è 1, solo in $x = 0$.

(b) Su $[0, 5]$ i valori appartengono a $[-2, 6]$. Per $x$ in $[-5, 0]$, $g(x) = -g(-x)$, quindi i valori lì appartengono a $[-6, 2]$. Il valore massimo su $[-5, 5]$ è 6, in $x = 4$. Il valore minimo è $-6$, in $x = -4$.
:::

::: solution exr:eo-of-square
(a) Il dominio $\mathbb{R}$ è simmetrico, e $f(-x) = h\big((-x)^2\big) = h(x^2) = f(x)$.

(b) Usa $h(u) = \sqrt{u + 1}$ e $h(u) = (u - 3)^3$.

(c) Poni $f(x) = x^2(x + 2)^2$. Allora $f(t - 1) = (t - 1)^2(t + 1)^2 = (t^2 - 1)^2$, che è pari. Per il @thm:eo-line con $m = -1$, il grafico è simmetrico rispetto a $x = -1$.
:::

::: hint exr:eo-compose
(a) $f\big(g(-x)\big) = f\big(g(x)\big)$. (b) $f\big(g(-x)\big) = f\big(-g(x)\big) = -f\big(g(x)\big)$. (c) Pari: $f\big(g(-x)\big) = f\big(-g(x)\big) = f\big(g(x)\big)$.
:::

::: hint exr:eo-two-symmetries
(a) La simmetria rispetto a $x = 1$ dà $f(1 + s) = f(1 - s)$. Quindi $f(x + 2) = f\big(1 + (x + 1)\big) = f\big(1 - (x + 1)\big) = f(-x) = f(x)$. (b) Ora $f(1 + s) = -f(1 - s)$, e $f$ è dispari. Quindi $f(x + 2) = -f(-x) = f(x)$.
:::

::: hint exr:eo-general-cubic
Sia $F(x) = x^3 + \frac ba x^2 + \frac ca x + \frac da$, così che la funzione sia $aF$. Per la @prop:eo-cubic-centre, $F(m - t) + F(m + t) = 2F(m)$ con $m = -\frac{b}{3a}$. Moltiplica per $a$ e usa il @thm:eo-centre.
:::

::: hint exr:eo-parabola-no-centre
Supponi che $(m, k)$ sia un centro. Allora $g(t) = f(t + m) - k = at^2 + (2am + b)t + \big(f(m) - k\big)$ è dispari, quindi $g(t) + g(-t) = 2at^2 + 2\big(f(m) - k\big) = 0$ per ogni $t$. Il caso $t = 0$ dà $f(m) = k$. Allora $t = 1$ dà $2a = 0$, che è falso.
:::

::: hint exr:eo-poly-converse
Sia $p$ pari. La sua parte dispari $\frac{p(x) - p(-x)}{2}$ è 0 per ogni $x$. Calcolala: è il polinomio formato dai termini di $p$ con esponenti dispari. Per il fatto citato, tutti i loro coefficienti sono 0.
:::

::: hint exr:eo-euler
(a) $f(x) + 2f(-x) = (E + O) + 2(E - O) = 3E - O$. La parte pari di $x^2 + x$ è $x^2$ e la parte dispari è $x$. Per l'unicità nel @thm:eo-split, $3E = x^2$ e $-O = x$. Quindi $f(x) = \frac{x^2}{3} - x$. Verifica: $\frac{x^2}{3} - x + 2\left(\frac{x^2}{3} + x\right) = x^2 + x$. (b) L'equazione diventa $(1 + a)E + (1 - a)O = h_E + h_O$, dove $h_E$ e $h_O$ sono le parti di $h$. Quindi $E = \frac{h_E}{1 + a}$ e $O = \frac{h_O}{1 - a}$, e questa coppia funziona. (c) Il membro di sinistra $2E$ è pari. Se $h$ è pari, allora $f = \frac h2 + O$ è una soluzione per ogni $O$ dispari, come $x$, $x^3$ o $5x$.
:::
