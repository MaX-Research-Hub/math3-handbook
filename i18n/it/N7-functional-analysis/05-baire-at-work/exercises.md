---
title: Esercizi
source: content/N7-functional-analysis/05-baire-at-work/exercises.md
source_hash: "87e986d6"
translator: agent
reviewed_by: ""
---

::: exercise exr:omap-difference-norm {level=1}
Sia $T_k p = k \big( p(1/k) - p(0) \big)$ come nella @prop:omap-polynomials. Dimostra che $\lVert T_k \rVert = 2k$ su $C[0, 1]$, con una funzione lineare a tratti $g$ tale che $g(0) = -1$ e $g = 1$ su $[1/k, 1]$. Poi mostra che $\lVert T_k \rVert = 2k$ anche sui polinomi, con il @thm:sw-weierstrass.
:::

::: exercise exr:omap-projection-norms {level=1}
Sia $P$ la proiezione di $\mathbb{R}^2$ sul primo asse lungo la retta $y = x$. Trova una formula per $P(x, y)$ e mostra che $\lVert P \rVert = \sqrt2$ per la norma euclidea. Poi trova $\lVert P \rVert$ per le norme $\lVert \cdot \rVert_\infty$ e $\lVert \cdot \rVert_1$. Confronta con l'@exr:hahn-projection-norm, dove si trova una proiezione di norma $1$ su ogni retta.
:::

::: exercise exr:omap-c1-norms {level=1}
Su $C^1[0, 1]$ poni $\lVert f \rVert_a = \lVert f \rVert_\infty + \lVert f' \rVert_\infty$ e $\lVert f \rVert_b = |f(0)| + \lVert f' \rVert_\infty$. Dimostra che $\lVert f \rVert_b \le \lVert f \rVert_a \le 2 \lVert f \rVert_b$. Entrambe le norme sono complete. Quale risultato della Sezione 5.4 dà l'equivalenza usando solo la prima disuguaglianza?
:::

::: exercise exr:omap-trapezoid {level=2}
1. La formula dei trapezi composta con $n$ intervalli ha nodi $j/n$ e pesi $\frac{1}{2n}, \frac{1}{n}, \dots, \frac{1}{n}, \frac{1}{2n}$. Mostra con la @prop:omap-quadrature che converge per ogni $f \in C[0, 1]$.
2. Dividi $[0, 1]$ in $n$ intervalli uguali e applica la formula chiusa di Newton-Cotes con $9$ nodi su ciascuno. Dimostra che queste formule composte convergono per ogni $f \in C[0, 1]$, benché alcuni pesi siano negativi.
:::

::: exercise exr:omap-derivative-closed {level=2}
Dimostra la parte 1 della @prop:omap-derivative-closed. Siano $f_n \in C^1[0, 1]$, $f_n \to f$ e $f_n' \to g$ uniformemente. Dimostra che $f \in C^1[0, 1]$ e $f' = g$, usando la formula $f_n(x) = f_n(0) + \int_0^x f_n'$.
:::

::: exercise exr:omap-weakly-bounded {level=2}
Dimostra la @prop:omap-weakly-bounded. Sia $J \colon X \to X^{**}$ l'immersione canonica (@def:hahn-bidual) e applica il @thm:baire-uniform-boundedness ai funzionali $J x$ con $x \in A$. Quale spazio nella dimostrazione deve essere completo? Dimostra che $X$ può non essere completo.
:::

::: exercise exr:omap-inverse-closed {level=2}
1. Sia $T \in B(X, Y)$ iniettiva. Dimostra che $T^{-1}$, con dominio l'immagine di $T$, è un operatore chiuso da $Y$ a $X$.
2. Deduci che $D F = F'$, con dominio $R$ della @prop:bop-volterra-range, è un operatore chiuso su $L^2[0, 1]$ e che non è limitato.
:::

::: exercise exr:omap-c0-multipliers {level=2}
1. Sia $a$ una successione reale tale che $\sum_n a_n x_n$ converga per ogni $x \in c_0$. Dimostra che $a \in \ell^1$. Usa i funzionali $f_N(x) = \sum_{n \le N} a_n x_n$ e il @thm:omap-banach-steinhaus.
2. Sia $\sum_n a_n x_n$ convergente per ogni $x \in \ell^1$. Dimostra che $a \in \ell^\infty$.
:::

::: exercise exr:omap-hamel-graph {level=2}
Sia $X$ uno spazio di Banach di dimensione infinita e sia $f$ il funzionale non limitato dell'@exr:bop-unbounded-functional. Dimostra che il grafico di $f$ non è chiuso in $X \times \mathbb{R}$. Dimostra che è denso, guardandolo come nucleo di un funzionale lineare su $X \times \mathbb{R}$.
:::

::: exercise exr:omap-bilinear-c00 {level=2}
Su $c_{00}$ con la norma del sup, poni $b(x, y) = \sum_k k x_k y_k$. Dimostra che $b$ è limitato in ogni variabile e che non è continuo in $(0, 0)$. Quale ipotesi della @prop:omap-bilinear non è soddisfatta?
:::

::: exercise exr:omap-partial-sums {level=2}
Sia $E_n x = (x_1, \dots, x_n, 0, 0, \ldots)$.

1. Dimostra che $E_n \to I$ fortemente su $\ell^2$ e che $\lVert E_n - I \rVert = 1$ per ogni $n$.
2. Vale $E_n x \to x$ per ogni $x$ in $c_0$? In $\ell^\infty$?
:::

::: exercise exr:omap-l1-incomplete {level=2}
Mostra con la @prop:omap-equivalent-norms che $C[0, 1]$ con la norma $\lVert f \rVert_1 = \int_0^1 |f|$ non è completo. Poi trova una successione di Cauchy esplicita rispetto a $\lVert \cdot \rVert_1$ che non ha limite in $C[0, 1]$.
:::

::: exercise exr:omap-lebesgue-compute {level=2 compute=true}
Usa l'@alg:omap-lebesgue.

1. Verifica che $L_1 = \frac13 + \frac{2 \sqrt3}{\pi}$, prima a mano e poi con il programma.
2. Calcola $L_n$ per $n = 10, 100, 1000$ e le differenze $L_n - \frac{4}{\pi^2} \log n$. Stima il loro limite.
3. Quanti passi $m$ servono su ogni pezzo per sei cifre esatte di $L_{1000}$?
:::

::: exercise exr:omap-lean {level=2 lean=true}
In Lean con Mathlib, siano `E` e `F` spazi di Banach reali e sia `T : E →L[ℝ] F` suriettiva. Dimostra `IsOpenMap T`, come nel @thm:omap-open-mapping. Poi sia `T` anche iniettiva e costruisci `S : F →L[ℝ] E` con `T (S y) = y` per ogni `y`, come nel @thm:omap-bounded-inverse.
:::

::: exercise exr:omap-open-from-inverse {level=3}
Supponi la parte 1 del @thm:omap-bounded-inverse e deduci il @thm:omap-open-mapping. Sia $T \in B(X, Y)$ suriettiva e sia $M$ il suo nucleo.

1. Dimostra che $\tilde T [x] = T x$ è una biiezione limitata di $X/M$ su $Y$ e che $X/M$ è uno spazio di Banach (@thm:bsp-quotient-banach).
2. Dimostra che la proiezione quoziente $\pi$ manda la palla unitaria aperta di $X$ sulla palla unitaria aperta di $X/M$. Deduci che $\pi$ è un'applicazione aperta.
3. Dimostra che $T = \tilde T \pi$ è un'applicazione aperta.
:::

::: exercise exr:omap-hellinger-ubp {level=3}
Dimostra il @thm:omap-hellinger-toeplitz usando il @thm:baire-uniform-boundedness al posto del teorema del grafico chiuso. Per $\lVert x \rVert \le 1$, poni $f_x(y) = \langle T x, y \rangle$. Dimostra che $|f_x(y)| \le \lVert T y \rVert$ e trova $\lVert f_x \rVert$.
:::

::: exercise exr:omap-fourier-injective {level=3}
Supponi che $f \in L^1[-\pi, \pi]$ abbia tutti i coefficienti di Fourier uguali a $0$, e sia $G(x) = \int_{-\pi}^x f$.

1. Dimostra che $G$ è assolutamente continua con $G(-\pi) = G(\pi) = 0$. Integra per parti per mostrare che i coefficienti $a_k$ e $b_k$ di $G$ sono nulli per $k \ge 1$.
2. Poni $c = a_0 / 2$ dove $a_0$ è il coefficiente di $G$. Dimostra che $G - c$ è ortogonale a ogni $e^{i n x}$ e deduci dal @thm:hilb-trig-complete che $G = c$. Dimostra che $c = 0$.
3. Deduci che $f = 0$ quasi ovunque.
:::

::: exercise exr:omap-quotient-isometric {level=3}
Nella dimostrazione della @prop:omap-quotient-ell1, mostra che $\lVert \tilde T [a] \rVert = \lVert [a] \rVert$ per ogni $a \in \ell^1$.

1. Dimostra che la chiusura di $T(t B_{\ell^1})$ contiene $t B_X$ per ogni $t > 0$.
2. Sia $\lVert y \rVert < 1$ e $\eta > 0$. Segui il passo 2 della dimostrazione del @thm:omap-open-mapping con i raggi $1, \eta, \eta/2, \ldots$ per trovare $b$ con $T b = y$ e $\lVert b \rVert_1 < 1 + 2 \eta$.
3. Deduci $\lVert [a] \rVert \le \lVert T a \rVert$ e completa la dimostrazione.
:::

::: exercise exr:omap-condensation-1927 {level=4 source=banachsteinhaus1927}
Banach e Steinhaus chiamarono questo risultato condensazione delle singolarità.

1. Sia $X$ uno spazio di Banach. Per ogni $m \ge 1$ sia $Y_m$ uno spazio normato e siano $T_{m, n} \in B(X, Y_m)$ con $\sup_n \lVert T_{m, n} \rVert = \infty$. Dimostra che gli $x$ per cui $\sup_n \lVert T_{m, n} x \rVert = \infty$ per ogni $m$ formano un insieme residuale di $X$.
2. Dimostra che esiste $f \in C_{2\pi}$ la cui serie di Fourier ha somme parziali non limitate in ogni multiplo razionale di $\pi$ in $[-\pi, \pi]$.
:::

::: exercise exr:omap-polya-1933 {level=4 source=polya1933}
Pólya dimostrò la @prop:omap-quadrature nel 1933, insieme a questi due fatti.

1. I nodi della formula di Gauss con $n$ nodi su $[0, 1]$ sono gli zeri $x_1, \dots, x_n$ di un polinomio di grado $n$ ortogonale a tutti i polinomi di grado inferiore. I suoi pesi sono $w_j = \int_0^1 \ell_j$ con i polinomi di Lagrange $\ell_j$. È esatta per i polinomi di grado minore di $2n$. Dimostra che $w_j = \int_0^1 \ell_j^2 > 0$ e deduci che le formule di Gauss convergono per ogni $f \in C[0, 1]$.
2. Le formule $Q_n$ abbiano pesi positivi e convergano per ogni $f \in C[0, 1]$. Dimostra che $Q_n f \to \int_0^1 f$ per ogni $f$ integrabile secondo Riemann. Per $\varepsilon > 0$, trova funzioni continue $g \le f \le h$ con $\int_0^1 (h - g) < \varepsilon$.
:::
