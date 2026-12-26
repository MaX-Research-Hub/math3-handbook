---
title: Esercizi
source: content/N7-functional-analysis/03-bounded-operators/exercises.md
source_hash: "9f8e118d"
translator: agent
reviewed_by: ""
---

::: exercise exr:bop-mult-square {level=1}
Sia $g(x) = x^2$. Trova $\lVert M_g \rVert$ su $L^2[0, 1]$ e dimostra che nessuna $f \ne 0$ la raggiunge. Trova $\lVert M_g f \rVert / \lVert f \rVert$ per $f = 1$ e per $f = \sqrt{n} \, \mathbb{1}_{[1 - 1/n, 1]}$.
:::

::: exercise exr:bop-volterra-small {level=1}
Calcola $V^2 1$, $V^3 1$ e $V^2 x$. Trova $\lVert V^3 1 \rVert$ in $L^2[0, 1]$ e confrontalo con la stima $\lVert V^3 \rVert \le 1/3!$ della @prop:bop-volterra-powers.
:::

::: exercise exr:bop-functional-norm {level=1}
Trova la misura e la norma del funzionale $u \mapsto u(0) + u(1) - 2 \int_0^1 u(x) \, dx$ su $C[0, 1]$. La norma è raggiunta? Trova una $u$ con $\lVert u \rVert_\infty = 1$ che dà un valore superiore a $3.9$.
:::

::: exercise exr:bop-matrix-norm {level=1}
Sia $A$ la matrice con righe $(1, 2)$ e $(0, 1)$. Trova $\lVert A \rVert$ su $\mathbb{R}^2$ con la norma euclidea. Poi trova la norma di $A$ con la norma del massimo e con la norma $\lVert \cdot \rVert_1$ su $\mathbb{R}^2$, con le somme sulle righe e le somme sulle colonne.
:::

::: exercise exr:bop-dual-c {level=2}
Sia $c$ lo spazio delle successioni convergenti con la norma del sup, e sia $\lim x$ il limite di $x \in c$.

1. Per $a = (a_0, a_1, a_2, \ldots) \in \ell^1$ sia $f_a(x) = a_0 \lim x + \sum_{k \ge 1} a_k x_k$. Dimostra che $\lVert f_a \rVert = \sum_{k \ge 0} |a_k|$.
2. Dimostra che ogni $f \in c^*$ è del tipo $f_a$ per un unico $a$. Scrivi $x = (\lim x) \mathbf{1} + y$ con $y \in c_0$, dove $\mathbf{1} = (1, 1, \ldots)$.
3. Dunque $c^* \cong \ell^1 \cong c_0^*$, mentre $c$ e $c_0$ non sono isometrici (@prop:bsp-c-c0). Che cosa ci dice questo sulla possibilità di ricostruire uno spazio dal suo duale?
:::

::: exercise exr:bop-resolvent-lambda {level=2}
Dimostra per induzione che $\sum_{n = 1}^N \lambda^n V^n$ ha nucleo $\sum_{n = 1}^N \lambda^n (x - y)^{n-1}/(n - 1)!$ per $y < x$. Poi risolvi $f - 2 V f = x$ con il @thm:bop-volterra-inverse e verifica la risposta tramite l'equazione differenziale per $F = V f$.
:::

::: exercise exr:bop-schur-hilbert-kernel {level=2}
Su $L^2(0, \infty)$ sia $(T f)(x) = \int_0^\infty f(y)/(x + y) \, dy$. Usa il criterio di Schur con $p(x) = q(x) = x^{-1/2}$ per dimostrare che $\lVert T \rVert \le \pi$. Usa l'integrale $\int_0^\infty y^{-1/2}/(y + c) \, dy = \pi/\sqrt{c}$ dalla dimostrazione del @thm:bop-hilbert-inequality.
:::

::: exercise exr:bop-mult-range {level=2}
Sia $g \in L^\infty[0, 1]$.

1. Dimostra che $M_g$ è invertibile esattamente quando esiste $c > 0$ tale che $|g| \ge c$ quasi ovunque, e che in tal caso $M_g^{-1} = M_{1/g}$.
2. Dimostra che $M_g$ è iniettivo esattamente quando $g \ne 0$ quasi ovunque, e che in tal caso la sua immagine è denso.
3. Per $g(x) = x - \frac12$, descrivi l'immagine di $M_g$ e dimostra che non è chiusa.
:::

::: exercise exr:bop-weighted-shift {level=2}
Sia $w = (w_1, w_2, \ldots)$ una successione limitata e sia $T x = (0, w_1 x_1, w_2 x_2, \ldots)$ su $\ell^2$.

1. Dimostra che $\lVert T \rVert = \sup_k |w_k|$ e che $\lVert T^n \rVert = \sup_k |w_k w_{k+1} \cdots w_{k+n-1}|$.
2. Per $w_k = 1/k$, dimostra che $\lVert T^n \rVert = 1/n!$ e che $I - \lambda T$ è invertibile per ogni $\lambda$ reale.
3. Trova $(I - \lambda T)^{-1} e_1$ per $w_k = 1/k$.
:::

::: exercise exr:bop-unbounded-functional {level=2}
Sia $X$ uno spazio normato di dimensione infinita.

1. Scegli vettori linearmente indipendenti $x_1, x_2, \ldots$ con $\lVert x_n \rVert = 1$. Estendili a una base di Hamel di $X$ (@thm:fld-basis-exists). Definisci un funzionale lineare $f$ con $f(x_n) = n$ e $f = 0$ sugli altri vettori della base. Dimostra che $f$ non è limitato.
2. Dimostra che il nucleo di $f$ non è chiuso. Dimostra che è denso in $X$.
:::

::: exercise exr:bop-k-norm {level=2}
Dimostra che $K \sin(\pi x) = \sin(\pi x)/\pi^2$. Usa il criterio di Schur con $p = q = \sin(\pi x)$ per dimostrare che $\lVert K \rVert = 1/\pi^2$. Confronta con la stima $1/\sqrt{90}$ della @prop:bop-kernel-bound.
:::

::: exercise exr:bop-hardy {level=3}
Su $L^2(0, \infty)$ sia $(P f)(x) = \frac1x \int_0^x f(y) \, dy$, la media di $f$ su $[0, x]$.

1. Usa il criterio di Schur con $p(x) = q(x) = x^{-1/2}$ per dimostrare che $\lVert P \rVert \le 2$.
2. Per $0 < \varepsilon < \frac12$ sia $f_\varepsilon(x) = x^{-1/2 - \varepsilon}$ per $x \ge 1$ e $f_\varepsilon(x) = 0$ per $x < 1$. Trova $\lVert f_\varepsilon \rVert$ e una minorazione di $\lVert P f_\varepsilon \rVert$, e dimostra che $\lVert P \rVert = 2$.
:::

::: exercise exr:bop-bounded-below-open {level=3}
Siano $X$ e $Y$ spazi di Banach.

1. Sia $T \in B(X, Y)$ tale che $\lVert T x \rVert \ge c \lVert x \rVert$ e sia $\lVert A - T \rVert < c$. Dimostra che $A$ è limitato inferiormente. Dunque gli operatori limitati inferiormente formano un insieme aperto in $B(X, Y)$.
2. Su $\ell^2$, sia $|\lambda| < 1$. Dimostra che $S - \lambda I$ è limitato inferiormente e che la sua immagine è ortogonale a $v = (1, \overline{\lambda}, \overline{\lambda}^2, \ldots)$. Dunque $S - \lambda I$ ha immagine chiusa e non è suriettivo.
3. Dimostra che $S - \lambda I$ è invertibile per $|\lambda| > 1$.
:::

::: exercise exr:bop-dual-c0-attain {level=3}
1. Per $a \in \ell^1$, dimostra che $\varphi_a$ raggiunge la sua norma sulla palla unitaria di $c_0$ esattamente quando solo un numero finito di $a_k$ è diverso da $0$.
2. Per $b \in \ell^\infty$, dimostra che $\varphi_b$ raggiunge la sua norma sulla palla unitaria di $\ell^1$ esattamente quando $|b_k| = \lVert b \rVert_\infty$ per qualche $k$.
3. Dimostra che ogni $\varphi_b$ con $b \in \ell^q$ raggiunge la sua norma sulla palla unitaria di $\ell^p$ per $1 < p < \infty$.
:::

::: exercise exr:bop-riesz-1909 {level=4 source=riesz1909}
Nella nota del 1909 [@riesz1909], Riesz scrive ogni funzionale lineare limitato su $C[a, b]$ come un integrale di Stieltjes $\int_a^b u \, d\alpha$ con $\alpha$ a variazione limitata. Questo esercizio studia in che misura $\alpha$ è determinata.

1. Sia $\alpha(\frac12) = 1$ e $\alpha(x) = 0$ per $x \ne \frac12$ su $[0, 1]$. Dimostra che $\int_0^1 u \, d\alpha = 0$ per ogni $u \in C[0, 1]$, ma $V_0^1(\alpha) = 2$.
2. Sia $w$ continua su $[0, 1]$ e sia $\alpha(x) = \int_0^x w$. Dimostra che $\int_0^1 u \, d\alpha = \int_0^1 u w$ e che la norma di questo funzionale è $V_0^1(\alpha) = \int_0^1 |w|$.
3. Dimostra che un funzionale limitato $\Lambda$ su $C[0, 1]$ è determinato dai suoi momenti $\Lambda(x^k)$, $k \ge 0$. Trova i momenti del funzionale dell'@ex:bop-variation.
:::

::: exercise exr:bop-schur-1911 {level=4 source=schur1911}
Schur dimostrò nel 1911 che la costante $\pi$ nella disuguaglianza di Hilbert è quella migliore [@schur1911]. Sia $\frac12 < s < 1$, sia $\varepsilon = 2s - 1$ e sia $a_k = k^{-s}$.

1. Dimostra che $\lVert a \rVert_2^2 \le 1 + 1/\varepsilon$.
2. Dimostra che $\langle H a, a \rangle \ge \int_1^\infty \! \int_1^\infty x^{-s} y^{-s} (x + y)^{-1} \, dy \, dx$. Confronta ogni termine con un integrale su un quadrato unitario.
3. Poni $y = x t$ e dimostra che l'integrale doppio è almeno $I(s)/\varepsilon - 1/(s (1 - s))$, con $I(s) = \int_0^\infty t^{-s}/(1 + t) \, dt$.
4. Usa $I(\frac12) = \pi$ e la continuità di $I$ per dimostrare che $\lVert H \rVert = \pi$.
:::

::: exercise exr:bop-compute {level=2 compute=true}
Con il pacchetto dell'@alg:bop-power, calcola la norma della matrice di Hilbert $n \times n$, $H_n$, per $n = 10, 100, 1000$ e $2000$. Confronta con $\pi$ e stima quanto rapidamente decresce lo scarto $\pi - \lVert H_n \rVert$. Poi calcola le norme delle matrici di $V$ e di $K$ dall'@alg:bop-discretize per $n = 10, 100, 1000$ e confrontale con $2/\pi$ e $1/\pi^2$.
:::

::: exercise exr:bop-lean {level=2 lean=true}
In Lean con Mathlib, siano `E` e `F` spazi normati reali e `T : E →L[ℝ] F`. Dimostra `‖T x‖ ≤ ‖T‖ * ‖x‖`, la disuguaglianza che definisce la norma operatore. Poi dimostra la stessa disuguaglianza `‖f x‖ ≤ ‖f‖ * ‖x‖` per un funzionale `f : StrongDual ℝ E` della @def:bop-dual.
:::
