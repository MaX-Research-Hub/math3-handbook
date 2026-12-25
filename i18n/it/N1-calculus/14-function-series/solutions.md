---
title: Soluzioni
source: content/N1-calculus/14-function-series/solutions.md
source_hash: "4746297e"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:fs-pointwise
1. Per $x = 0$ ogni $f_n(0) = 0$. Per $x > 0$, $f_n(x) = 1 - \dfrac{1}{1 + nx}$ e $1/(1 + nx) \le 1/(nx) \to 0$, quindi $f_n(x) \to 1$. Il limite è 0 in 0 e 1 per $x > 0$. Non è continuo in 0.
2. Per $x = 0$ il limite è 1. Per $x \ne 0$, $0 < 1/(1 + nx^2) < 1/(nx^2) \to 0$, quindi il limite è 0.
3. Prendi le tende della @fig:fs-moving-bump con altezza $2n^2$: $f_n$ è la tenda su $[0, 1/n]$ con il vertice $2n^2$ in $1/(2n)$, e $f_n = 0$ su $[1/n, 1]$. Allora $f_n(0) = 0$, e per $x > 0$ si ha $f_n(x) = 0$ appena $1/n \le x$. L'area del triangolo è $\tfrac12 \cdot \tfrac1n \cdot 2n^2 = n$.
:::

::: answer chk:fs-uniform
1. Per $x \in [0, 1]$, $x - x^2 = \tfrac14 - (x - \tfrac12)^2 \in [0, \tfrac14]$, e il valore $\tfrac14$ è raggiunto in $x = \tfrac12$. Quindi $\lVert x - x^2 \rVert_{[0, 1]} = \tfrac14$.
2. Sì. Per $x \ge 0$, $0 \le \dfrac{x}{1 + nx} \le \dfrac{x}{nx} = \dfrac1n$ quando $x > 0$, e il valore è 0 in $x = 0$. Quindi $\lVert f_n \rVert_{[0, \infty)} \le 1/n \to 0$.
3. Su $\mathbb{R}$, no: $f_n(n) = 1$, quindi $\lVert f_n \rVert_{\mathbb{R}} \ge 1$ per ogni $n$. Su $[-5, 5]$, sì: $\lVert f_n \rVert_{[-5, 5]} = 5/n \to 0$.
:::

::: answer chk:fs-continuity
1. No. Le funzioni sono continue su $[0, 1]$, quindi un limite uniforme è continuo per il @thm:uniform-limit-continuous, e la funzione a gradino non è continua in $\tfrac12$.
2. No. Il limite puntuale è 0 su $[0, 1)$ e $\tfrac12$ in 1. Non è continuo in 1, quindi per il @cor:fs-jump-not-uniform la convergenza non è uniforme.
3. Le funzioni $x/n$ e il limite 0 sono continue su $[0, 1]$, e $x/(n+1) \le x/n$ per $x \ge 0$, quindi la successione decresce in ogni punto. La @prop:fs-dini dà la convergenza uniforme. Direttamente, $\lVert f_n \rVert_{[0, 1]} = 1/n$, raggiunto in $x = 1$.
:::

::: answer chk:fs-integrals-derivatives
1. Per $x \in [0, \tfrac12]$,
$$ 0 \le x - \frac{x}{1 + x^n} = \frac{x^{n+1}}{1 + x^n} \le x^{n+1} \le 2^{-n-1} , $$
quindi la convergenza è uniforme. Per il @thm:uniform-limit-integral gli integrali tendono a $\int_0^{1/2} x\,dx = \tfrac18$.
2. Sì, $\lVert x^n/n \rVert_{[0, 1]} = 1/n \to 0$. Le derivate sono $f_n'(x) = x^{n-1}$. Tendono a 0 su $[0, 1)$ e a 1 in $x = 1$, quindi il limite non è continuo e la convergenza di $f_n'$ non è uniforme (@cor:fs-jump-not-uniform).
3. Lo usiamo per definire $f(c)$, il valore iniziale di $f(x) = f(c) + \int_c^x g$. Senza di esso le derivate non danno alcun controllo sull'altezza. Le costanti $f_n = n$ hanno $f_n' = 0$, che tende a 0 uniformemente, ma $(f_n)$ non ha limite in nessun punto.
:::

::: answer chk:fs-m-test
1. Per ogni $x \in \mathbb{R}$, $0 < \dfrac{1}{k^2 + x^2} \le \dfrac{1}{k^2}$, e $\sum 1/k^2$ converge per la @prop:p-series. Il criterio M dà la convergenza uniforme su $\mathbb{R}$. Ciascun termine è continuo, quindi la somma è continua su ogni $[a, b]$ per il @cor:fs-termwise, e quindi su $\mathbb{R}$.
2. Con $M_k = 1/k^2$, l'@eq:fs-m-tail dà la stima $\sum_{k > 10} 1/k^2$. Poiché $\dfrac{1}{k^2} < \dfrac{1}{k - 1} - \dfrac1k$, la somma telescopica risulta minore di $\tfrac{1}{10}$. Quindi $|f(x) - s_{10}(x)| < 0.1$ per ogni $x \in [-1, 1]$.
3. Su $[-\tfrac12, \tfrac12]$, sì: $|x^k/k| \le 2^{-k} = M_k$, e $\sum 2^{-k}$ converge. Su $[-1, 1]$, no: il più piccolo $M_k$ possibile è $\sup_{[-1, 1]} |x^k/k| = 1/k$, e $\sum 1/k$ diverge. La serie diverge perfino in $x = 1$.
:::

::: answer chk:fs-nowhere-differentiable
1. $T(\tfrac18) = s(\tfrac18) + \tfrac12 s(\tfrac14) + \tfrac14 s(\tfrac12) = \tfrac18 + \tfrac18 + \tfrac18 = \tfrac38$; gli altri termini sono 0, poiché $2^k/8$ è un intero per $k \ge 3$. Inoltre $T(\tfrac34) = s(\tfrac34) + \tfrac12 s(\tfrac32) = \tfrac14 + \tfrac14 = \tfrac12$.
2. Per $x = 0$ si ottiene $u_n = 0$ e $v_n = 2^{-n}$. Per $k < n$, $s$ ha pendenza $+1$ su $[0, 2^{k-n}]$, quindi ogni segno è $+1$, e $D_1 = 1$, $D_2 = 2$, $D_3 = 3$. Direttamente: $T(\tfrac12) = \tfrac12$, $T(\tfrac14) = \tfrac12$ e $T(\tfrac18) = \tfrac38$ danno $D_1 = \tfrac12 / \tfrac12 = 1$, $D_2 = \tfrac12 / \tfrac14 = 2$ e $D_3 = \tfrac38 / \tfrac18 = 3$.
3. Ciascun termine $2^{-k}\cos(3^k \pi x)$ è continuo, e $|2^{-k}\cos(3^k \pi x)| \le 2^{-k} = M_k$ con $\sum M_k = 2$. Per il @cor:fs-termwise la somma è continua su ogni $[a, b]$, quindi su $\mathbb{R}$.
:::

::: answer chk:fs-approximation
1. Per $n = 2$ i valori $f(0), f(\tfrac12), f(1)$ sono $\tfrac12, 0, \tfrac12$, e i pesi in $x = \tfrac12$ sono $\tfrac14, \tfrac12, \tfrac14$. Quindi $B_2 f(\tfrac12) = \tfrac18 + 0 + \tfrac18 = \tfrac14$. Per $n = 3$ i valori sono $\tfrac12, \tfrac16, \tfrac16, \tfrac12$, e i pesi sono $\tfrac18, \tfrac38, \tfrac38, \tfrac18$. Quindi $B_3 f(\tfrac12) = \tfrac{1}{16} + \tfrac{1}{16} + \tfrac{1}{16} + \tfrac{1}{16} = \tfrac14$.
2. Il primo giro dà $c = (\tfrac12 \cdot \tfrac12 + \tfrac12 \cdot 0, \tfrac12 \cdot 0 + \tfrac12 \cdot \tfrac12) = (\tfrac14, \tfrac14)$. Il secondo giro dà $\tfrac12 \cdot \tfrac14 + \tfrac12 \cdot \tfrac14 = \tfrac14$. Questo è coerente col punto 1.
3. $B_n f = 3 B_n 1 - 2 B_n x = 3 - 2x$, per le prime due somme dell'@eq:fs-moments. I polinomi di Bernstein riproducono le funzioni lineari.
:::

## Esercizi

::: solution exr:fs-decide
1. Il limite è 0 e $\lVert x^2/n \rVert_{[0, 2]} = 4/n \to 0$, quindi la convergenza è uniforme.
2. Su $[0, 1]$ il limite è 1 in $x = 0$ e 0 per $x > 0$, poiché $1/(1 + nx) \le 1/(nx)$. Il limite non è continuo, quindi la convergenza non è uniforme (@cor:fs-jump-not-uniform); per esempio $f_n(1/n) = \tfrac12$. Su $[1, 2]$ il limite è 0 e $0 < f_n(x) \le 1/(1 + n)$, quindi la convergenza è uniforme.
3. $f_n(x) = x^n(1 - x)$. In $x = 1$ vale 0, e per $0 \le x < 1$ tende a 0 per la @prop:geometric-sequence-limit. La derivata $f_n'(x) = x^{n-1}\big(n - (n+1)x\big)$ è positiva prima di $x = n/(n+1)$ e negativa dopo, quindi
$$ \lVert f_n \rVert_{[0, 1]} = f_n\Big(\frac{n}{n+1}\Big) = \Big(\frac{n}{n+1}\Big)^n \frac{1}{n+1} \le \frac{1}{n+1} , $$
e la convergenza è uniforme.
4. Il limite è 0 in ogni punto, ma $f_n(n) = 1$, quindi $\lVert f_n \rVert_{\mathbb{R}} \ge 1$ e la convergenza non è uniforme.
:::

::: solution exr:fs-norms
1. Sia $g(x) = x - x^3$. Allora $g'(x) = 1 - 3x^2$, che è positivo su $[0, 1/\sqrt3)$ e negativo su $(1/\sqrt3, 1]$, e $g \ge 0$ su $[0, 1]$. Quindi il massimo è $g(1/\sqrt 3) = \dfrac{1}{\sqrt3} - \dfrac{1}{3\sqrt3} = \dfrac{2}{3\sqrt3} = \dfrac{2\sqrt3}{9} \approx 0.385$.
2. $0 < 1/(1 + x^2) \le 1$, con valore 1 in $x = 0$. La norma è 1.
3. Per $x \in [-1, 1]$, $|x^2 - x| \le x^2 + |x| \le 2$, e il valore in $x = -1$ è 2. La norma è 2.
:::

::: solution exr:fs-two-limits
1. Per $m$ fisso, $m/(m + n) \to 0$ per $n \to \infty$, quindi il primo limite iterato è 0. Per $n$ fisso, $m/(m + n) = 1/(1 + n/m) \to 1$ per $m \to \infty$, quindi il secondo è 1.
2. Ciascuna $f_n$ è continua in 0 con $f_n(0) = 0$, quindi $\lim_{x \to 0^+} f_n(x) = 0$, e il primo limite iterato è 0. Per $x > 0$ il limite in $n$ è 1 (@chk:fs-pointwise), quindi il secondo limite iterato è 1. La convergenza su $(0, 1]$ non è uniforme. Se $\lVert f_n - 1 \rVert_{(0, 1]} < \tfrac12$ per un certo $n$, allora $f_n(x) > \tfrac12$ per ogni $x \in (0, 1]$, e quindi $\lim_{x \to 0^+} f_n(x) \ge \tfrac12$, il che è falso. Direttamente, $f_n(1/n) = \tfrac12$.
:::

::: solution exr:fs-tent-heights
1. $G_n(0) = 0$. Per $x > 0$, $G_n(x) = 0$ appena $1/n \le x$. Quindi $G_n \to 0$ in ogni punto. L'area del triangolo è $\int_0^1 G_n = \tfrac12 \cdot \tfrac1n \cdot c_n = \dfrac{c_n}{2n}$, e $\lVert G_n \rVert_{[0, 1]} = c_n$.
2. Gli integrali tendono a 0 esattamente quando $c_n/n \to 0$. La convergenza è uniforme esattamente quando $c_n \to 0$. Per $c_n = \sqrt n$ gli integrali valgono $1/(2\sqrt n) \to 0$, mentre $\lVert G_n \rVert = \sqrt n \to \infty$. Quindi l'integrale del limite può essere il limite degli integrali senza convergenza uniforme: il @thm:uniform-limit-integral dà una condizione sufficiente, non necessaria.
:::

::: solution exr:fs-m-test-apply
1. $|x^k/k^3| \le 1/k^3 = M_k$ su $[-1, 1]$, e $\sum 1/k^3$ converge (@prop:p-series). Per $k \ge 2$,
$$ \frac12 \left( \frac{1}{(k-1)k} - \frac{1}{k(k+1)} \right) = \frac12 \cdot \frac{(k + 1) - (k - 1)}{(k-1)k(k+1)} = \frac{1}{k(k^2 - 1)} > \frac{1}{k^3} . $$
La somma su $k > n$ è telescopica, quindi $\sum_{k > n} 1/k^3 < \dfrac{1}{2n(n+1)} < \dfrac{1}{2n^2}$, e l'@eq:fs-m-tail dà $|f(x) - s_n(x)| < 1/(2n^2)$ su $[-1, 1]$.
2. $|(x/2)^k| \le 2^{-k} = M_k$, e $\sum_{k > n} 2^{-k} = 2^{-n}$. L'errore è al massimo $2^{-n}$.
3. $\left| \dfrac{x^k}{k\,3^k} \right| \le \dfrac{2^k}{k\,3^k} \le \left(\tfrac23\right)^k = M_k$ su $[-2, 2]$, e $\sum_{k > n} (\tfrac23)^k = 2 (\tfrac23)^n$ per la @prop:ser-geometric. L'errore è al massimo $2(\tfrac23)^n$.
:::

::: solution exr:fs-sum-product
1. Per $x \in D$, $|(f_n + g_n)(x) - (f + g)(x)| \le |f_n(x) - f(x)| + |g_n(x) - g(x)|$, quindi la @prop:fs-norm-rules dà $\lVert (f_n + g_n) - (f + g) \rVert_D \le \lVert f_n - f \rVert_D + \lVert g_n - g \rVert_D \to 0$.
2. $f_n \to x$ uniformemente, poiché $\lVert f_n - x \rVert_{\mathbb{R}} = 1/n$. Ma $f_n(x)g_n(x) - x^2 = 2x/n + 1/n^2$, che vale $2 + 1/n^2$ in $x = n$. Quindi $\lVert f_n g_n - x^2 \rVert_{\mathbb{R}} \ge 2$ per ogni $n$.
3. Scrivi $f_n g_n - fg = f_n(g_n - g) + (f_n - f) g$. Esiste un $N$ tale che $\lVert f_n - f \rVert_D \le 1$ per $n \ge N$, e allora $|f_n(x)| \le \lVert f \rVert_D + 1$. Quindi per $n \ge N$,
$$ \lVert f_n g_n - fg \rVert_D \le (\lVert f \rVert_D + 1)\,\lVert g_n - g \rVert_D + \lVert g \rVert_D\,\lVert f_n - f \rVert_D \to 0 . $$
:::

::: solution exr:fs-dini-apply
1. $f_n(x) = 1 - \dfrac{1}{1 + nx}$, e per $x \ge 0$, $1 + nx \le 1 + (n+1)x$ dà $f_n(x) \le f_{n+1}(x)$. Su $[1, 2]$ le funzioni $f_n$ e il limite 1 sono continue, l'intervallo è chiuso e limitato, e la successione cresce, quindi la @prop:fs-dini dà la convergenza uniforme.
2. $|f_n(x) - 1| = \dfrac{1}{1 + nx}$ è massimo in $x = 1$, quindi $\lVert f_n - 1 \rVert_{[1, 2]} = \dfrac{1}{1 + n}$.
3. Il limite su $[0, 1]$ è 0 in $x = 0$ e 1 per $x > 0$. Non è continuo, quindi l'ipotesi «$f$ continua» non è soddisfatta. La convergenza su $[0, 1]$ non è uniforme.
:::

::: solution exr:fs-sqrt-bound
1. Da $p_2(x) = x - x^2/8$ si ottiene $p_2(x)^2 = x^2 - x^3/4 + x^4/64$, e
$$ p_3(x) = p_2(x) + \tfrac12\big(x - p_2(x)^2\big) = \tfrac32 x - \tfrac58 x^2 + \tfrac18 x^3 - \tfrac{1}{128} x^4 . $$
Quindi $p_3(1) = \tfrac{192 - 80 + 16 - 1}{128} = \tfrac{127}{128}$.
2. Per la @sec:fs-continuity, $0 \le p_n(x) \le \sqrt x$ e $\sqrt x - p_{n+1}(x) = (\sqrt x - p_n(x))\big(1 - \tfrac12(\sqrt x + p_n(x))\big)$. Poiché $p_n(x) \ge 0$, il secondo fattore è al massimo $1 - \tfrac{\sqrt x}{2}$ ed è almeno $1 - \sqrt x \ge 0$. Quindi $\sqrt x - p_{n+1}(x) \le (\sqrt x - p_n(x))(1 - \tfrac{\sqrt x}2)$ e l'induzione partendo da $\sqrt x - p_0(x) = \sqrt x$ dà la stima.
3. Sia $g(y) = y(1 - y/2)^n$. Allora $g'(y) = (1 - y/2)^{n-1}\big(1 - \tfrac{(n+1)y}{2}\big)$, che è positivo per $0 \le y < 2/(n+1)$ e negativo per $2/(n+1) < y \le 1$. Quindi $g(y) \le g\big(2/(n+1)\big) = \dfrac{2}{n+1}\Big(\dfrac{n}{n+1}\Big)^n \le \dfrac{2}{n+1}$ su $[0, 1]$. Con $y = \sqrt x$, il punto 2 dà $0 \le \sqrt x - p_n(x) \le 2/(n+1)$.
4. Per $t \in [-1, 1]$ poni $x = t^2 \in [0, 1]$. Allora $\sqrt x = |t|$, quindi $\big| |t| - p_n(t^2) \big| = \sqrt x - p_n(x) \le 2/(n+1)$.
:::

::: solution exr:fs-integral-limit
1. $f_n(0) = f_n(1) = 0$. Per $0 < x < 1$ poni $r = 1 - x^2 \in (0, 1)$. Allora $f_n(x) = x \cdot n r^n \to 0$ per la @prop:seq-power-over-exp.
2. La derivata di $F(x) = -\dfrac{n(1 - x^2)^{n+1}}{2(n+1)}$ è $-\dfrac{n(n+1)(1 - x^2)^n(-2x)}{2(n+1)} = nx(1 - x^2)^n$. Quindi $\int_0^1 f_n = F(1) - F(0) = \dfrac{n}{2(n+1)} \to \dfrac12$, mentre l'integrale del limite è 0.
3. Il teorema richiede la convergenza uniforme, che qui non vale: se valesse, gli integrali tenderebbero a 0. La disuguaglianza di Bernoulli con $h = -1/n^2$ dà $(1 - 1/n^2)^n \ge 1 - 1/n$, quindi $f_n(1/n) = (1 - 1/n^2)^n \ge 1 - 1/n \ge \tfrac12$ per $n \ge 2$, e $\lVert f_n \rVert_{[0, 1]} \ge \tfrac12$.
:::

::: solution exr:fs-termwise
1. Moltiplica per $x$: $\sum_{k \ge 1} k x^k = x/(1 - x)^2$ per $|x| < 1$. Fissa $r < 1$ e lavora su $[-r, r]$. Poni $u_k(x) = k x^k$, cosicché $u_k'(x) = k^2 x^{k-1}$, con $|u_k| \le k r^k$ e $|u_k'| \le k^2 r^{k-1}$. Sia $\sum k r^k$ sia $\sum k^2 r^{k-1}$ convergono per il @thm:ratio-test, poiché i rapporti tendono a $r < 1$. Per il @cor:fs-termwise,
$$ \sum_{k \ge 1} k^2 x^{k-1} = \left( \frac{x}{(1 - x)^2} \right)' = \frac{(1 - x)^2 + 2x(1 - x)}{(1 - x)^4} = \frac{1 + x}{(1 - x)^3} $$
per $|x| \le r$. Ogni $x$ con $|x| < 1$ appartiene a un tale intervallo.
2. In $x = \tfrac12$: $\sum k/2^k = \tfrac12 \sum k (\tfrac12)^{k-1} = \tfrac12 \cdot 4 = 2$, e $\sum k^2/2^k = \tfrac12 \cdot \dfrac{3/2}{1/8} = \tfrac12 \cdot 12 = 6$.
:::

::: solution exr:fs-takagi-values
1. $s(-y) = s(y)$ e $s(y + m) = s(y)$ per ogni intero $m$. Quindi $s(2^k(1 - x)) = s(2^k - 2^k x) = s(-2^k x) = s(2^k x)$, termine a termine.
2. $T(x/2) = s(x/2) + \sum_{k \ge 1} \dfrac{s(2^{k-1}x)}{2^k} = s(x/2) + \dfrac12 \sum_{j \ge 0} \dfrac{s(2^j x)}{2^j} = s(x/2) + \tfrac12 T(x)$, e $s(x/2) = x/2$ per $x/2 \in [0, \tfrac12]$.
3. $T(\tfrac16) = \tfrac16 + \tfrac12 T(\tfrac13) = \tfrac16 + \tfrac13 = \tfrac12$. $T(\tfrac38) = \tfrac38 + \tfrac12 T(\tfrac34) = \tfrac38 + \tfrac14 = \tfrac58$. $T(\tfrac23) = T(\tfrac13) = \tfrac23$ per il punto 1.
:::

::: solution exr:fs-one-sided-chords
1. $\left| \dfrac{f(h) - f(0)}{h} \right| = |h \sin(1/h)| \le |h| \to 0$, quindi $f'(0) = 0$.
2. $\sin(1/u_n) = \sin(2\pi n + \pi/2) = 1$ e $\sin(1/v_n) = \sin(2\pi n - \pi/2) = -1$.
3. Poniamo $a = 2\pi n$. Allora $v_n - u_n = \dfrac{\pi}{a^2 - \pi^2/4}$ e $u_n^2 + v_n^2 = \dfrac{(a - \pi/2)^2 + (a + \pi/2)^2}{(a^2 - \pi^2/4)^2} = \dfrac{2a^2 + \pi^2/2}{(a^2 - \pi^2/4)^2}$. Quindi
$$ \frac{f(v_n) - f(u_n)}{v_n - u_n} = -\frac{u_n^2 + v_n^2}{v_n - u_n} = -\frac{2a^2 + \pi^2/2}{\pi(a^2 - \pi^2/4)} \to -\frac{2}{\pi} . $$
Non c'è contraddizione: $0 < u_n < v_n$, quindi le corde non sono a cavallo di 0 e il @lem:fs-straddle non si applica.
:::

::: solution exr:fs-bernstein-errors
1. Su una griglia di 1001 punti gli errori massimi si hanno in $x = \tfrac12$:

| $n$ | errore | $1/\sqrt{2\pi n}$ |
|---:|---:|---:|
| 10 | 0.1230469 | 0.1261566 |
| 40 | 0.0626853 | 0.0630783 |
| 160 | 0.0314899 | 0.0315392 |
| 640 | 0.0157634 | 0.0157696 |

I rapporti tra errori consecutivi sono 1.963, 1.991 e 1.998, quindi quadruplicando il grado l'errore si dimezza.
2. Gli errori sono $x(1 - x)/n$, con valore massimo $1/(4n)$ in $x = \tfrac12$: $0.025$, $0.00625$, $0.0015625$ e $0.000390625$. Qui quadruplicando il grado l'errore si divide per 4.
3. Con $\delta = 0.005$ si ha $|f(x) - f(y)| \le |x - y| < 0.005 = \varepsilon/2$ ogni volta che $|x - y| < \delta$. La stima richiede $n > M/(\varepsilon\delta^2) = 0.5/(0.01 \cdot 0.000025) = 2\,000\,000$. Il calcolo mostra che $n \ge 1592$ è sufficiente: l'errore in $\tfrac12$ è $0.0100033$ per $n = 1590$ e $0.0099970$ per $n = 1592$. La stima è valida per ogni $f$ continua, quindi in questo caso è molto lontana dalla migliore possibile.
:::

::: hint exr:fs-integrable-limit
Sia $\varepsilon > 0$ e scegli $n$ tale che $\lVert f_n - f \rVert < \varepsilon/(3(b - a))$. Su ogni pezzo di una partizione $P$ l'estremo superiore e l'estremo inferiore di $f$ differiscono da quelli di $f_n$ al massimo di $\varepsilon/(3(b - a))$, quindi $U(f, P) - L(f, P) \le U(f_n, P) - L(f_n, P) + \tfrac23 \varepsilon$. Scegli $P$ per $f_n$. Il limite degli integrali segue allora come nella dimostrazione del @thm:uniform-limit-integral.
:::

::: hint exr:fs-derivative-mvt
Il @thm:mean-value dà $|(f_n - f_m)(x) - (f_n - f_m)(y)| \le |x - y|\,\lVert f_n' - f_m' \rVert$. Con $y = c$ si vede che $(f_n)$ è di Cauchy uniformemente, quindi si applica la @prop:uniform-cauchy. Per il punto 2, la stessa disuguaglianza mostra che i rapporti incrementali sono di Cauchy uniformemente in $y$. Poi si spezza $\left|\frac{f(y) - f(x)}{y - x} - g(x)\right|$ in tre termini, come nella dimostrazione del @thm:uniform-limit-continuous.
:::

::: hint exr:fs-takagi-modulus
Spezza l'@eq:fs-takagi in $k = m$. Ogni termine con $k < m$ varia al massimo di $|x - y|$, poiché $|s(2^k x) - s(2^k y)| \le 2^k|x - y|$. Ogni termine con $k \ge m$ appartiene a $[0, 2^{-k-1}]$, quindi varia al massimo di $2^{-k-1}$, e tutto insieme fa al massimo $2^{-m}$. Per l'ultima parte usa $T(2^{-n}) = n\,2^{-n}$, il calcolo di $D_n$ in $x = 0$.
:::

::: hint exr:fs-bernstein-lipschitz
Come nella dimostrazione del @thm:weierstrass-approximation, $|f(x) - B_n f(x)| \le K \sum_k |x - k/n|\, b_{n,k}(x)$. Per ogni $h > 0$, $|t| \le \frac12(t^2/h + h)$, poiché $(|t| - h)^2 \ge 0$. Usa la terza somma dell'@eq:fs-moments, $x(1 - x) \le \tfrac14$, e scegli $h = 1/(2\sqrt n)$. Per $|x - \tfrac12|$ la stima è $0.5/\sqrt n$ e gli errori calcolati sono vicini a $0.4/\sqrt n$.
:::

::: hint exr:fs-polynomials-on-r
Per la @prop:uniform-cauchy esiste un $N$ tale che $\lVert p_n - p_N \rVert_{\mathbb{R}} \le 1$ per $n \ge N$. Un polinomio limitato su $\mathbb{R}$ è costante, poiché il suo termine di grado massimo prevale per $|x|$ grande. Quindi $p_n = p_N + c_n$ con costanti $c_n = p_n(0) - p_N(0)$, che convergono. Per $|x|$: un polinomio uguale a $x$ per ogni $x > 0$ è il polinomio $x$.
:::

::: hint exr:fs-weierstrass-nowhere
La continuità segue dal criterio M con $M_k = a^k$. Per la derivata in $x$, fissa $m$, sia $\alpha_m$ l'intero tale che $b^m x - \alpha_m \in [-\tfrac12, \tfrac12)$ e confronta $W$ in $x$ con $W$ in $y_m = (\alpha_m \pm 1)/b^m$. Spezza la somma in $k = m$. I termini con $k < m$ variano al massimo di $\pi a^m b^m/(ab - 1)$ volte $|y_m - x|$, per il @thm:mean-value. Per $k \ge m$, se $b$ è dispari si ha $\cos(b^k \pi y_m) = -(-1)^{\alpha_m}$, quindi tutti questi termini hanno lo stesso segno, e il primo di essi dà da solo almeno $\tfrac23 a^m b^m$ volte $|y_m - x|$. La condizione $ab > 1 + \tfrac{3\pi}{2}$ fa vincere la seconda parte, e le pendenze sui due lati hanno segno opposto e crescono senza limite [@duboisreymond1875].
:::
