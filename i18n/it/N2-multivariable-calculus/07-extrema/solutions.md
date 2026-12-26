---
title: Soluzioni
source: content/N2-multivariable-calculus/07-extrema/solutions.md
source_hash: "8d002ee8"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ext-critical
1. $\nabla f = (2x + y, \ x + 2y - 3)$. La prima equazione dà $y = -2x$ e la seconda diventa $x - 4x - 3 = 0$. Quindi $x = -1$ e $y = 2$, e $f(-1, 2) = 1 - 2 + 4 - 6 = -3$.
2. La funzione è differenziabile sull'insieme aperto $\mathbb{R}^2$ e il suo gradiente $(2, -1)$ non è mai nullo. Per il @thm:fermat-rn non ha alcun estremo locale.
:::

::: answer chk:ext-quadratic
1. $D = 10 - 9 = 1 > 0$ e $a = 2 > 0$: definita positiva.
2. $D = 4 - 4 = 0$: semidefinita positiva e non definita. La forma è $h^2 + 4hk + 4k^2 = (h + 2k)^2$, che vale 0 in $(2, -1)$.
3. $D = -1 < 0$: indefinita. La forma è $2hk$, che vale $2$ in $(1, 1)$ e $-2$ in $(1, -1)$.
:::

::: answer chk:ext-second-test
1. La matrice hessiana è $\begin{bmatrix} 2 & 4 \\ 4 & 2 \end{bmatrix}$, con $D = 4 - 16 = -12 < 0$. L'origine è un punto di sella.
2. $\nabla f = (4x^3, 2y)$ è nulla nell'origine, e $H_f(\mathbf{0}) = \operatorname{diag}(0, 2)$, quindi $D = 0$. Il criterio non dà informazioni, ma $f \ge 0 = f(\mathbf{0})$, con uguaglianza solo nell'origine. Dunque $f$ ha lì un minimo stretto.
:::

::: answer chk:ext-saddle
1. Il gradiente $(4x^3, -4y^3)$ è nullo nell'origine. Sull'asse $x$ si ha $f = x^4 > 0$ per $x \ne 0$, e sull'asse $y$ si ha $f = -y^4 < 0$ per $y \ne 0$. Quindi ogni intorno dell'origine contiene valori maggiori e minori di $f(\mathbf{0}) = 0$.
2. Il gradiente $(3x^2, 2y)$ è nullo nell'origine. Sull'asse $x$ si ha $f = x^3$, che assume entrambi i segni vicino a 0. Quindi l'origine è un punto di sella. La matrice hessiana in quel punto è $\operatorname{diag}(0, 2)$, poiché $f_{xx} = 6x$, $f_{xy} = 0$ e $f_{yy} = 2$.
:::

::: answer chk:ext-compact
1. Il gradiente $(1, 1)$ non è mai nullo, quindi entrambi gli estremi stanno sulla circonferenza. Lì $f = \cos\theta + \sin\theta = \sqrt2 \sin(\theta + \pi/4)$. Il valore massimo è $\sqrt2$, in $(1/\sqrt2, 1/\sqrt2)$, e il valore minimo è $-\sqrt2$, in $(-1/\sqrt2, -1/\sqrt2)$.
2. No: $f(0, y) = -y^2$ tende a $-\infty$. Sì per il secondo: $x^2 + y^2 - 10x = \lVert (x, y) - (5, 0) \rVert^2 - 25$, e $\lVert (x, y) - (5, 0) \rVert \ge \lVert (x, y) \rVert - 5$, che tende a $\infty$.
:::

::: answer chk:ext-least-squares
$E'(c) = 2\sum_{i=1}^{m} (c - y_i)$ è zero per $c = \bar y = (y_1 + \dots + y_m)/m$, e $E'' = 2m > 0$. Quindi la media $\bar y$ rende $E$ minimo. Qui $A$ è la matrice $m \times 1$ di tutti uni e $\mathbf{b} = (y_1, \dots, y_m)$. L'equazione normale $A^{\mathsf T}A c = A^{\mathsf T}\mathbf{b}$ diventa $mc = y_1 + \dots + y_m$.
:::

::: answer chk:ext-convex
1. La matrice hessiana $\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ è costante e definita positiva, quindi $f$ è strettamente convessa per la @prop:ext-convex-hessian. Per il @thm:convex-critical-global, $(-1, 2)$ è il punto di minimo globale, e l'unico. Il valore minimo è $-3$.
2. Qui $A = \operatorname{diag}(1, 4)$, quindi $\lambda_{\max} = 4$, e il metodo converge da ogni punto iniziale esattamente per $0 < t < \tfrac12$.
:::

## Esercizi

::: solution exr:ext-critical-practice
1. L'unico punto critico è $(-1, 2)$, per il @chk:ext-critical. La matrice hessiana $\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ ha $D = 3 > 0$ e $f_{xx} = 2 > 0$: un minimo locale stretto, di valore $-3$.
2. $\nabla f = (3x^2 - 3y, \ 3y^2 - 3x)$. Quindi $y = x^2$, e poi $x = y^2 = x^4$, da cui $x = 0$ oppure $x = 1$. I punti critici sono $(0, 0)$ e $(1, 1)$. La matrice hessiana è $\begin{bmatrix} 6x & -3 \\ -3 & 6y \end{bmatrix}$. In $(0, 0)$, $D = -9 < 0$: un punto di sella. In $(1, 1)$, $D = 36 - 9 = 27 > 0$ e $f_{xx} = 6 > 0$: un minimo locale stretto, di valore $1 + 1 - 3 = -1$.
3. $\nabla f = (3x^2 - 12, \ 2y + 4)$, che è nullo in $(2, -2)$ e $(-2, -2)$. La matrice hessiana è $\operatorname{diag}(6x, 2)$. In $(2, -2)$, $D = 24 > 0$ e $f_{xx} = 12 > 0$: un minimo locale stretto, di valore $8 - 24 + 4 - 8 = -20$. In $(-2, -2)$, $D = -24 < 0$: un punto di sella, di valore 12.
:::

::: solution exr:ext-definiteness-practice
1. $D = 6 - 1 = 5 > 0$ e $a = 3 > 0$: definita positiva.
2. $D = 5 - 4 = 1 > 0$ e $a = -1 < 0$: definita negativa.
3. $D = 4 - 9 = -5 < 0$: indefinita.
4. I minori principali sono $2$, $4 - 1 = 3$ e $2(4 - 1) - 1(2 - 1) + 1(1 - 2) = 4$, tutti positivi: definita positiva. Infatti la matrice è $I + J$, dove $J$ ha tutti gli elementi uguali a 1, e i suoi autovalori sono $4, 1, 1$.
:::

::: solution exr:ext-compact-practice
1. Il gradiente $(2x - 2, 2y)$ è nullo in $(1, 0)$, che è interno al disco, dove $f = -1$. Sulla circonferenza $x = 2\cos\theta$, $y = 2\sin\theta$ si ottiene $f = 4 - 4\cos\theta$, che varia da 0 in $(2, 0)$ a 8 in $(-2, 0)$. Quindi il minimo è $-1$ in $(1, 0)$ e il massimo è 8 in $(-2, 0)$.
2. Il gradiente $(1, 2)$ non è mai nullo. Sulla circonferenza, $f = (1, 2) \cdot (x, y) \le \sqrt5$ per la disuguaglianza di Cauchy-Schwarz, con uguaglianza in $(1, 2)/\sqrt5$. Allo stesso modo $f \ge -\sqrt5$, con uguaglianza in $-(1, 2)/\sqrt5$. Questi sono il massimo e il minimo.
:::

::: solution exr:ext-convex-practice
1. La matrice hessiana $\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ è definita positiva: strettamente convessa.
2. La matrice hessiana $e^{x + y} \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$ è semidefinita positiva: convessa. Non è strettamente convessa, poiché è costante su ogni retta $x + y = s$.
3. Non convessa: sull'asse $y$ vale $-y^2$, che non è convessa.
4. Convessa, per la disuguaglianza triangolare, come nella @sec:ext-convex. Non è strettamente convessa: sulla semiretta dei punti $(s, 0)$ con $s \ge 0$ vale $s$, quindi la corda da $(0, 0)$ a $(2, 0)$ incontra il grafico in $(1, 0)$. Non è differenziabile nell'origine, quindi il criterio con la matrice hessiana lì non si applica.
:::

::: solution exr:ext-descent-practice
1. $\nabla f = (2x, 6y)$. Il primo passo dà $(1 - 0.2, \ 1 - 0.6) = (0.8, 0.4)$ e il secondo dà $(0.8 \cdot 0.8, \ 0.4 \cdot 0.4) = (0.64, 0.16)$.
2. Le coordinate vengono moltiplicate per $1 - 2t$ e $1 - 6t$. Entrambi i fattori stanno in $(-1, 1)$ esattamente quando $0 < t < \tfrac13$.
3. Qui $f = \tfrac12 \mathbf{x}^{\mathsf T} A \mathbf{x}$ con $A = \operatorname{diag}(2, 6)$. Il passo ottimale è $t = 2/(2 + 6) = \tfrac14$ e il fattore è $(6 - 2)/(6 + 2) = \tfrac12$.
:::

::: solution exr:ext-triangle
*Interno.* $f_x = y(4 - 2x - y)$ e $f_y = x(4 - x - 2y)$. All'interno di $T$ si ha $x, y > 0$, quindi i punti critici soddisfano $2x + y = 4$ e $x + 2y = 4$. Si ottiene $x = y = \tfrac43$, con $f = \tfrac{16}{9} \cdot \tfrac43 = \tfrac{64}{27}$.

*Bordo.* Sui lati $x = 0$ e $y = 0$, $f = 0$. Sul lato $x + y = 6$, $f = xy(-2) = -2x(6 - x)$ per $0 \le x \le 6$. Questa vale 0 agli estremi ed è minima in $x = 3$, con valore $-18$.

*Confronto.* I valori sono $\tfrac{64}{27}$, $0$ e $-18$. Quindi il massimo è $\tfrac{64}{27}$, in $(\tfrac43, \tfrac43)$, e il minimo è $-18$, in $(3, 3)$.
:::

::: solution exr:ext-two-by-two-from-general
1. Gli autovalori sono le radici di $\det(H - \lambda I) = (a - \lambda)(c - \lambda) - b^2 = \lambda^2 - (a + c)\lambda + (ac - b^2)$. Quindi il loro prodotto è $ac - b^2$ e la loro somma è $a + c$. Sono reali per il teorema spettrale (@thm:spectral-real).
2. Se $D > 0$, allora $ac > b^2 \ge 0$, quindi $a$ e $c$ non sono nulli e hanno lo stesso segno. Allora $\lambda_1 \lambda_2 = D > 0$, quindi gli autovalori hanno lo stesso segno, e la loro somma $a + c$ ha il segno di $a$. Quindi entrambi gli autovalori hanno il segno di $a$.
3. Se $D > 0$ e $a > 0$, entrambi gli autovalori sono positivi, quindi $H$ è definita positiva, e il @thm:second-derivative-test-rn dà un minimo locale stretto. Se $D > 0$ e $a < 0$, entrambi sono negativi, e si ottiene un massimo locale stretto. Se $D < 0$, allora $\lambda_1 \lambda_2 < 0$, quindi gli autovalori hanno segni opposti, $H$ è indefinita e non c'è estremo.
:::

::: solution exr:ext-degenerate
1. $\nabla f = (2xy^2, 2x^2y)$ e $H_f(\mathbf{0}) = 0$. Poiché $x^2y^2 \ge 0 = f(\mathbf{0})$, l'origine è un minimo locale. Non è stretto, dato che $f = 0$ su entrambi gli assi.
2. $\nabla f = (4x^3 - 8x, 4y^3)$ e $H_f(\mathbf{0}) = \operatorname{diag}(-8, 0)$. Sull'asse $x$ si ha $f = x^2(x^2 - 4) < 0$ per $0 < |x| < 2$, mentre sull'asse $y$ si ha $f = y^4 > 0$ per $y \ne 0$. Un punto di sella.
3. $H_f(\mathbf{0}) = \begin{bmatrix} 2 & 2 \\ 2 & 2 \end{bmatrix}$. La funzione è $\ge 0$ ed è nulla solo quando $y = 0$ e $x + y = 0$, cioè nell'origine. Un minimo locale stretto.
4. $\nabla f = (3x^2, 3y^2)$ e $H_f(\mathbf{0}) = 0$. Sull'asse $x$ si ha $f = x^3$, che assume entrambi i segni. Un punto di sella.
:::

::: solution exr:ext-descent-quadratic
1. Poiché $A\mathbf{x}^* = \mathbf{b}$, si ha $\nabla f(\mathbf{x}) = A\mathbf{x} - \mathbf{b} = A(\mathbf{x} - \mathbf{x}^*)$. Quindi $\mathbf{x}_{k+1} - \mathbf{x}^* = \mathbf{x}_k - \mathbf{x}^* - tA(\mathbf{x}_k - \mathbf{x}^*) = (I - tA)(\mathbf{x}_k - \mathbf{x}^*)$.
2. Scriviamo $\mathbf{x}_k - \mathbf{x}^*$ in una base ortonormale di autovettori di $A$. A ogni passo la coordinata lungo un autovettore con autovalore $\lambda$ viene moltiplicata per $1 - t\lambda$. Tutte le coordinate tendono a 0 da qualsiasi punto di partenza esattamente quando $|1 - t\lambda| < 1$ per ogni autovalore. Poiché $\lambda > 0$ e $t > 0$, si ha sempre $1 - t\lambda < 1$, e $1 - t\lambda > -1$ significa $t < 2/\lambda$. La condizione più vincolante è $t < 2/\lambda_{\max}$. Se $t \ge 2/\lambda_{\max}$, un punto di partenza $\mathbf{x}^* + \mathbf{q}$, con $\mathbf{q}$ autovettore relativo a $\lambda_{\max}$, ha il fattore $1 - t\lambda_{\max} \le -1$ a ogni passo, e l'errore non tende a 0.
3. Gli autovalori sono 2 e 8, quindi il metodo converge per $0 < t < \tfrac14$. Il passo ottimale è $t = 2/10 = \tfrac15$, e il fattore è $(8 - 2)/(8 + 2) = \tfrac35$. L'errore viene diviso per $10^{6}$ quando $(3/5)^k \le 10^{-6}$, cioè $k \ge 6\ln 10 / \ln(5/3) \approx 27.05$, quindi servono 28 passi.
:::

::: solution exr:ext-hessian-necessary
1. Per il @thm:fermat-rn, $\nabla f(\mathbf{a}) = \mathbf{0}$. Sia $\mathbf{h} \in \mathbb{R}^n$ e poniamo $\varphi(t) = f(\mathbf{a} + t\mathbf{h})$ per $|t|$ piccolo. Allora $\varphi$ ha un minimo locale in 0, con $\varphi'(0) = 0$ e $\varphi''(0) = \mathbf{h}^{\mathsf T} H_f(\mathbf{a}) \mathbf{h}$ per l'@eq:hder-second-along-segment. Se $\varphi''(0) < 0$, il criterio di N1 (@thm:second-derivative-test) dà un massimo locale stretto in 0, quindi $\varphi(t) < \varphi(0)$ per $t \ne 0$ piccolo. Ciò contraddice il minimo. Dunque $\mathbf{h}^{\mathsf T} H_f(\mathbf{a}) \mathbf{h} \ge 0$ per ogni $\mathbf{h}$.
2. Per $x^2 + y^3$, $\nabla f = (2x, 3y^2)$ si annulla nell'origine e $H_f(\mathbf{0}) = \operatorname{diag}(2, 0)$ è semidefinita positiva. Ma $f(0, y) = y^3 < 0$ per $y < 0$, quindi l'origine non è un minimo locale.
:::

::: solution exr:ext-distance-lines
1. Il quadrato della distanza tra $t(1, 1, 0)$ e $(1, s, s)$ è
$$ g(s, t) = (t - 1)^2 + (t - s)^2 + s^2 . $$
Allora $g_t = 2(t - 1) + 2(t - s)$ e $g_s = -2(t - s) + 2s$. Ponendole uguali a zero si ottiene $2t - s = 1$ e $t = 2s$, quindi $s = \tfrac13$ e $t = \tfrac23$. Il minimo del quadrato della distanza è $g = \tfrac19 + \tfrac19 + \tfrac19 = \tfrac13$ e la distanza minima è $1/\sqrt3$.
2. I punti più vicini sono $P = (\tfrac23, \tfrac23, 0)$ e $Q = (1, \tfrac13, \tfrac13)$, e $Q - P = (\tfrac13, -\tfrac13, \tfrac13)$. I suoi prodotti scalari con $(1, 1, 0)$ e $(0, 1, 1)$ sono entrambi uguali a 0. Questo non è un caso: $g_t = -2(Q - P) \cdot (1, 1, 0)$ e $g_s = 2(Q - P) \cdot (0, 1, 1)$, quindi le equazioni del punto critico dicono esattamente che $Q - P$ è ortogonale a entrambe le rette.
3. La funzione $g$ è un polinomio di grado due con matrice hessiana costante $\begin{bmatrix} 4 & -2 \\ -2 & 4 \end{bmatrix}$ nelle variabili $(s, t)$. Essa è definita positiva, quindi $g$ è strettamente convessa per la @prop:ext-convex-hessian, e il suo punto critico è il minimo globale per il @thm:convex-critical-global.
:::

::: solution exr:ext-second-test-full
1. Per la disuguaglianza di Cauchy-Schwarz e la @prop:operator-norm-bound, $|\mathbf{h}^{\mathsf T} B \mathbf{h}| = |\mathbf{h} \cdot B\mathbf{h}| \le \lVert \mathbf{h} \rVert \, \lVert B\mathbf{h} \rVert \le \lVert B \rVert_F \lVert \mathbf{h} \rVert^2$.
2. Le derivate parziali seconde di $f$ sono continue in $\mathbf{a}$, quindi ogni elemento di $H_f(\mathbf{c}) - H$ tende a 0 quando $\mathbf{c} \to \mathbf{a}$, e lo stesso vale per $\lVert H_f(\mathbf{c}) - H \rVert_F$. Scegliamo $\delta > 0$ tale che $B(\mathbf{a}, \delta) \subseteq U$ e $\lVert H_f(\mathbf{c}) - H \rVert_F \le \tfrac{m}{2}$ per $\mathbf{c} \in B(\mathbf{a}, \delta)$. Per il punto 1,
$$ \mathbf{h}^{\mathsf T} H_f(\mathbf{c}) \mathbf{h} = \mathbf{h}^{\mathsf T} H \mathbf{h} + \mathbf{h}^{\mathsf T} \big(H_f(\mathbf{c}) - H\big) \mathbf{h} \ge m \lVert \mathbf{h} \rVert^2 - \tfrac{m}{2} \lVert \mathbf{h} \rVert^2 = \tfrac{m}{2} \lVert \mathbf{h} \rVert^2 . $$
3. Sia $\lVert \mathbf{h} \rVert < \delta$. La palla è convessa, quindi il segmento $[\mathbf{a}, \mathbf{a} + \mathbf{h}]$ vi appartiene. Per l'@eq:hder-taylor-lagrange e $\nabla f(\mathbf{a}) = \mathbf{0}$, si ha $f(\mathbf{a} + \mathbf{h}) - f(\mathbf{a}) = \tfrac12 \mathbf{h}^{\mathsf T} H_f(\mathbf{c}) \mathbf{h}$ per un punto $\mathbf{c}$ del segmento, e il punto 2 dà almeno $\tfrac{m}{4} \lVert \mathbf{h} \rVert^2$.
4. Possiamo assumere $\lVert \mathbf{u} \rVert = 1$. Poniamo $q = \mathbf{u}^{\mathsf T} H \mathbf{u} > 0$ e scegliamo $\delta$ tale che $\lVert H_f(\mathbf{c}) - H \rVert_F \le q/2$ su $B(\mathbf{a}, \delta)$. Per $0 < |t| < \delta$, la forma di Lagrange fornisce un punto $\mathbf{c}$ tra $\mathbf{a}$ e $\mathbf{a} + t\mathbf{u}$ con
$$ f(\mathbf{a} + t\mathbf{u}) - f(\mathbf{a}) = \tfrac12 t^2 \, \mathbf{u}^{\mathsf T} H_f(\mathbf{c}) \mathbf{u} \ge \tfrac12 t^2 \big(q - \tfrac{q}{2}\big) = \tfrac14 q t^2 > 0 . $$
5. Il punto 2 afferma che $H_f(\mathbf{c})$ è definita positiva in ogni punto $\mathbf{c}$ della palla $B(\mathbf{a}, \delta)$. La palla è aperta e convessa, quindi $f$ è strettamente convessa su di essa per la @prop:ext-convex-hessian. Allora il @thm:convex-critical-global mostra di nuovo che $\mathbf{a}$ è l'unico punto di minimo di $f$ sulla palla.
:::

::: solution exr:ext-least-squares-line
1. $\partial E/\partial c = 2\sum (c + dt_i - y_i)$ e $\partial E/\partial d = 2\sum t_i (c + dt_i - y_i)$. Ponendole uguali a zero si ottiene
$$ 4c + 6d = 9, \qquad 6c + 14d = 18 , $$
poiché $\sum t_i = 6$, $\sum t_i^2 = 14$, $\sum y_i = 9$ e $\sum t_i y_i = 0 + 2 + 4 + 12 = 18$. Per la matrice $A$ con righe $(1, t_i)$, $A^{\mathsf T}A = \begin{bmatrix} 4 & 6 \\ 6 & 14 \end{bmatrix}$ e $A^{\mathsf T}\mathbf{y} = (9, 18)$. Queste sono le stesse equazioni.
2. Dalla prima equazione $c = (9 - 6d)/4$. La seconda diventa $13.5 - 9d + 14d = 18$, quindi $d = 0.9$ e $c = 0.9$. La retta è $y = 0.9 + 0.9t$. Gli errori $y_i - (0.9 + 0.9t_i)$ sono $0.1$, $0.2$, $-0.7$ e $0.4$, e il valore minimo è $E = 0.01 + 0.04 + 0.49 + 0.16 = 0.7$.
3. La matrice hessiana di $E$ è $2A^{\mathsf T}A = \begin{bmatrix} 8 & 12 \\ 12 & 28 \end{bmatrix}$, con $D = 224 - 144 = 80 > 0$ ed $E_{cc} = 8 > 0$. Quindi il punto è un minimo locale stretto. È il minimo globale per la @prop:least-squares-minimum, oppure perché $E$ è convessa (@thm:convex-critical-global).
4. Qui $\bar t = 1.5$ e $\bar y = 2.25$. Allora $\sum (t_i - \bar t)(y_i - \bar y) = \sum t_i y_i - 4\bar t \bar y = 18 - 13.5 = 4.5$ e $\sum (t_i - \bar t)^2 = 14 - 9 = 5$. Le formule della @prop:regression-line danno $\hat d = 4.5/5 = 0.9$ e $\hat c = 2.25 - 0.9 \cdot 1.5 = 0.9$, come prima.
:::

::: solution exr:ext-one-critical-point
1. $f_x = 2x + 3y^2(1 + x)^2$ e $f_y = 2y(1 + x)^3$. La seconda è nulla quando $y = 0$ oppure $x = -1$. Se $y = 0$, allora $f_x = 2x = 0$ dà l'origine. Se $x = -1$, allora $f_x = -2 \ne 0$. Quindi l'origine è l'unico punto critico. Lì $f_{xx} = 2 + 6y^2(1 + x) = 2$, $f_{xy} = 6y(1 + x)^2 = 0$ e $f_{yy} = 2(1 + x)^3 = 2$. Quindi $D = 4 > 0$ e $f_{xx} > 0$: un minimo locale stretto, di valore 0.
2. $f(-2, 3) = 4 + 9 \cdot (-1) = -5 < 0 = f(0, 0)$.
3. Supponiamo che $g(b) \le g(c)$ per qualche $b > c$. Poiché $c$ è un minimo locale stretto, esiste un $s \in (c, b)$ con $g(s) > g(c)$. Su $[c, b]$, $g$ raggiunge un valore massimo (@thm:extreme-value), che è almeno $g(s)$. Quindi è maggiore di $g(c)$ e di $g(b)$, ed è raggiunto in un punto di $(c, b)$. Lì $g$ ha un massimo locale, quindi $g' = 0$ per il @thm:fermat-extremum. Questo è un secondo punto critico, una contraddizione. Il caso $b < c$ è analogo. Nel piano il ragionamento non funziona, perché un punto con valore minore può essere raggiunto lungo un cammino che aggira la collina, e nessun singolo intervallo deve attraversarla. Qui $f(-1, y) = 1$ per ogni $y$, quindi $f$ non è coerciva e l'@exr:ext-mountain-pass non si applica.
:::

::: solution exr:ext-strongly-convex
1. Poniamo $\mathbf{h} = \mathbf{y} - \mathbf{x}$. Per l'@eq:hder-taylor-lagrange esiste un punto $\mathbf{c}$ del segmento tale che $f(\mathbf{y}) = f(\mathbf{x}) + \nabla f(\mathbf{x}) \cdot \mathbf{h} + \tfrac12 \mathbf{h}^{\mathsf T} H_f(\mathbf{c}) \mathbf{h}$, e l'ultimo termine è almeno $\tfrac{m}{2} \lVert \mathbf{h} \rVert^2$.
2. Il punto 1 con $\mathbf{x} = \mathbf{0}$ e la disuguaglianza di Cauchy-Schwarz danno $f(\mathbf{y}) \ge f(\mathbf{0}) - \lVert \nabla f(\mathbf{0}) \rVert \, \lVert \mathbf{y} \rVert + \tfrac{m}{2} \lVert \mathbf{y} \rVert^2$, che tende a $\infty$. Quindi $f$ è coerciva e ammette un punto di minimo per la @prop:ext-coercive-min. La matrice hessiana è definita positiva ovunque, quindi $f$ è strettamente convessa (@prop:ext-convex-hessian), e il punto di minimo è unico per il @thm:convex-critical-global.
3. Poniamo $d = \lVert \mathbf{x} - \mathbf{x}^* \rVert$. Il punto 1 in $\mathbf{x}^*$, dove $\nabla f = \mathbf{0}$, dà $f(\mathbf{x}) \ge f(\mathbf{x}^*) + \tfrac{m}{2} d^2$. Il punto 1 in $\mathbf{x}$ dà $f(\mathbf{x}^*) \ge f(\mathbf{x}) + \nabla f(\mathbf{x}) \cdot (\mathbf{x}^* - \mathbf{x}) + \tfrac{m}{2} d^2$. Sommiamo le due disuguaglianze: $0 \ge \nabla f(\mathbf{x}) \cdot (\mathbf{x}^* - \mathbf{x}) + m d^2 \ge -\lVert \nabla f(\mathbf{x}) \rVert d + m d^2$. Per $d > 0$, dividiamo per $d$.
4. Nell'origine la matrice hessiana $\operatorname{diag}(12x^2, 12y^2)$ è nulla, quindi $\mathbf{h}^{\mathsf T} H_f(\mathbf{0}) \mathbf{h} = 0 < m\lVert \mathbf{h} \rVert^2$ per ogni $m > 0$ e $\mathbf{h} \ne \mathbf{0}$. In $\mathbf{x} = (s, 0)$ si ha $\nabla f = (4s^3, 0)$ e $\mathbf{x}^* = \mathbf{0}$. La disuguaglianza $|s| \le 4|s|^3/m$ non vale per $0 < |s| < \sqrt{m}/2$. Quindi vicino all'origine il gradiente è molto più piccolo della distanza dal punto di minimo.
:::

::: solution exr:ext-mountain-pass
1. Un minimo locale stretto fornisce un $r_0 > 0$ con $f(\mathbf{x}) > f(\mathbf{p})$ per $0 < \lVert \mathbf{x} - \mathbf{p} \rVert \le r_0$; prendiamo $r < \min(r_0, \lVert \mathbf{q} - \mathbf{p} \rVert)$. Per $\boldsymbol{\gamma} \in \Gamma$, la funzione continua $s \mapsto \lVert \boldsymbol{\gamma}(s) - \mathbf{p} \rVert$ vale 0 in $s = 0$ ed è maggiore di $r$ in $s = 1$. Per il teorema dei valori intermedi essa vale $r$ in qualche punto. La sfera $S_r$ di raggio $r$ centrata in $\mathbf{p}$ è compatta, quindi $f$ ammette un valore minimo $\mu$ su di essa, e $\mu > f(\mathbf{p})$. Dunque $\max f \circ \boldsymbol{\gamma} \ge \mu$ per ogni cammino, e $c \ge \mu > f(\mathbf{p})$. Lo stesso ragionamento attorno a $\mathbf{q}$ dà $c > f(\mathbf{q})$. Il segmento da $\mathbf{p}$ a $\mathbf{q}$ è un cammino, quindi $c$ è finito.
2. L'insieme $K$ è chiuso, come controimmagine di $(-\infty, c + 1]$ mediante una funzione continua (@prop:top-preimages). Poiché $f$ è coerciva, esiste un $R$ tale che $f > c + 1$ fuori da $B(\mathbf{0}, R)$, quindi $K$ è limitato. Per il @thm:heine-borel esso è compatto. Un cammino con $\max f \circ \boldsymbol{\gamma} \le c + 1$ ha tutti i suoi punti in $K$, per la definizione di $K$.
3. Se non fosse così, esisterebbero punti $\mathbf{x}_k$ con $|f(\mathbf{x}_k) - c| \le 1/k$ e $\lVert \nabla f(\mathbf{x}_k) \rVert < 1/k$. Essi stanno in $K$, quindi per il @thm:bolzano-weierstrass-rn una successione estratta tende a un punto $\bar{\mathbf{x}}$. Per continuità, $f(\bar{\mathbf{x}}) = c$ e $\nabla f(\bar{\mathbf{x}}) = \mathbf{0}$, contro l'ipotesi. Possiamo inoltre prendere $\varepsilon \le 1$ e $c - \varepsilon > \max\big(f(\mathbf{p}), f(\mathbf{q})\big)$.
4. Sia $G$ una limitazione superiore di $\lVert \nabla f \rVert$ su $K$, e sia $K'$ l'insieme dei punti a distanza al più 1 da $K$. Esso è compatto, quindi $\nabla f$ è uniformemente continua su di esso. Scegliamo $\tau > 0$ con $\tau G \le 1$ e con $\lVert \nabla f(\mathbf{z}) - \nabla f(\mathbf{x}) \rVert \le \alpha/2$ ogni volta che $\mathbf{x} \in K$, $\mathbf{z} \in K'$ e $\lVert \mathbf{z} - \mathbf{x} \rVert \le \tau G$. Prendiamo inoltre $\tau \alpha^2 / 16 < \varepsilon/2$. Poi poniamo $\eta = \min(\varepsilon, \tau\alpha^2/2)$ e prendiamo un cammino $\boldsymbol{\gamma}$ con $\max f \circ \boldsymbol{\gamma} < c + \eta$. Esso sta in $K$.

Sia $\mathbf{x}$ un punto del cammino, $\mathbf{g} = \nabla f(\mathbf{x})$ e $\mathbf{y} = \mathbf{x} - \tau\rho(\mathbf{x})\mathbf{g}$. Per la @prop:chain-mvt-scalar esiste un punto $\mathbf{z}$ del segmento $[\mathbf{x}, \mathbf{y}]$ tale che $f(\mathbf{y}) - f(\mathbf{x}) = -\tau\rho(\mathbf{x}) \nabla f(\mathbf{z}) \cdot \mathbf{g}$. Qui $\nabla f(\mathbf{z}) \cdot \mathbf{g} \ge \lVert \mathbf{g} \rVert^2 - \tfrac{\alpha}{2} \lVert \mathbf{g} \rVert \ge -\alpha^2/16$, quindi in tutti i casi $f(\mathbf{y}) \le f(\mathbf{x}) + \tau\alpha^2/16$. Se $f(\mathbf{x}) \le c - \varepsilon/2$, ciò dà $f(\mathbf{y}) < c$. Se $f(\mathbf{x}) > c - \varepsilon/2$, allora $\rho(\mathbf{x}) = 1$ e $\lVert \mathbf{g} \rVert \ge \alpha$ per il punto 3, quindi $\nabla f(\mathbf{z}) \cdot \mathbf{g} \ge \lVert \mathbf{g} \rVert (\lVert \mathbf{g} \rVert - \alpha/2) \ge \alpha^2/2$. Allora $f(\mathbf{y}) \le f(\mathbf{x}) - \tau\alpha^2/2 < c + \eta - \tau\alpha^2/2 \le c$.

Gli estremi $\mathbf{p}$ e $\mathbf{q}$ hanno $f < c - \varepsilon$, quindi lì $\rho = 0$ e restano fissi. Il nuovo cammino è continuo, quindi appartiene a $\Gamma$, e il suo massimo è minore di $c$. Ciò contraddice la definizione di $c$. Dunque qualche punto critico ha valore $c$ e, poiché $c > f(\mathbf{p}), f(\mathbf{q})$, non è né $\mathbf{p}$ né $\mathbf{q}$.
5. $\nabla f = (4x(x^2 - 1), 2y)$ è nullo in $(-1, 0)$, $(0, 0)$ e $(1, 0)$. La funzione è $\ge 0$ e vale 0 in $(\pm 1, 0)$, i due minimi. È coerciva, poiché $f \ge y^2$ e $f \ge (x^2 - 1)^2$. Ogni cammino da $(-1, 0)$ a $(1, 0)$ attraversa l'asse $y$ in qualche punto $(0, y)$, dove $f = 1 + y^2 \ge 1$, e il cammino lungo l'asse $x$ ha massimo $f(0, 0) = 1$. Dunque $c = 1$, il valore nell'origine. Lì $H_f = \operatorname{diag}(-4, 2)$ è indefinita, quindi il terzo punto critico è un punto di sella: il valico di montagna.
:::
