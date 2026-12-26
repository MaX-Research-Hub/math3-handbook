---
title: Esercizi
source: content/N7-functional-analysis/07-weak-topologies/exercises.md
source_hash: "0695bc7c"
translator: agent
reviewed_by: ""
---

::: exercise exr:wtop-unit-vectors {level=1}
Sia $e_n$ il vettore unitario. La @prop:wtop-orthonormal dimostra che $e_n \rightharpoonup 0$ in $\ell^2$.

1. Sia $1 < p < \infty$. Dimostra che $e_n \rightharpoonup 0$ in $\ell^p$, con il @thm:bop-dual-ellp.
2. Dimostra che $e_n \rightharpoonup 0$ in $c_0$, con $c_0^* = \ell^1$ (@sec:bop-dual).
3. Dimostra che $(e_n)$ non converge debolmente in $\ell^1$. Usa il funzionale di $\ell^\infty = (\ell^1)^*$ (@thm:bop-dual-ell1) dato da $b = (1, -1, 1, -1, \ldots)$.
:::

::: exercise exr:wtop-operators {level=1}
Siano $X$ e $Y$ spazi normati e sia $T \in B(X, Y)$.

1. Dimostra che $T$ è continuo da $X$ con la topologia debole a $Y$ con la topologia debole. Trova la controimmagine di un insieme di base $U(T x_0; g_1, \dots, g_n; \varepsilon)$ di $Y$.
2. Deduci che $x_n \rightharpoonup x$ implica $T x_n \rightharpoonup T x$.
3. Sia $T x = (x_2, x_3, \ldots)$ su $\ell^2$. Trova il limite debole di $T^n x$ per $x \in \ell^2$, e di $T^n e_{n+1}$.
:::

::: exercise exr:wtop-dirac-sequence {level=1}
Lavora in $C[0, 1]^*$, lo spazio delle misure di Radon con segno su $[0, 1]$ (@thm:rmk-dual).

1. Sia $u$ tale che $|u(x) - u(y)| \le L |x - y|$. Dimostra che $|\delta_{1/n}(u) - \delta_0(u)| \le L/n$. Per $u(x) = \sqrt{x}$, trova $\delta_{1/n}(u) - \delta_0(u)$. Quindi $\delta_{1/n} \to \delta_0$ debolmente\* senza una velocità comune.
2. Sia $\eta_n = n (\delta_{1/n} - \delta_0)$. Dimostra che $\eta_n(u) \to u'(0)$ per ogni $u \in C^1[0, 1]$, e che $(\eta_n)$ non converge debolmente\* in $C[0, 1]^*$.
3. Sia $\mu_n = \frac1n \sum_{j=1}^n \delta_{j/n}$ e sia $\lambda$ la misura di Lebesgue su $[0, 1]$. Dimostra che $\lVert \mu_n - \lambda \rVert = 2$, benché $\mu_n \to \lambda$ debolmente\*.
:::

::: exercise exr:wtop-plane-balls {level=1}
Disegna le palle unitarie chiuse di $\mathbb{R}^2$ per le norme $\lVert \cdot \rVert_1$, $\lVert \cdot \rVert_2$ e $\lVert \cdot \rVert_\infty$, e trova i loro punti estremi. In ogni caso verifica che la palla è l'inviluppo convesso dei suoi punti estremi.
:::

::: exercise exr:wtop-norms {level=2}
1. Sia $H$ uno spazio di Hilbert e siano $x_n \rightharpoonup x$ e $\lVert x_n \rVert \to \lVert x \rVert$ in $H$. Dimostra che $\lVert x_n - x \rVert \to 0$. Espandi $\lVert x_n - x \rVert^2$ con il prodotto scalare.
2. In $\ell^2$, sia $x_n = e_1 + t_n e_n$ con numeri reali $t_n$. Trova le condizioni su $(t_n)$ per cui $x_n \rightharpoonup e_1$, per cui $\lVert x_n \rVert \to 1$ e per cui $\lVert x_n - e_1 \rVert \to 0$. Confronta con la parte 1.
3. In $c_0$, dimostra che $x_n = e_1 + e_n$ tende debolmente a $e_1$, che $\lVert x_n \rVert = \lVert e_1 \rVert = 1$ per $n \ge 2$, e che $x_n$ non tende a $e_1$ in norma.
:::

::: exercise exr:wtop-ball-c {level=2}
Sia $c$ lo spazio delle successioni reali convergenti con la norma del sup.

1. Dimostra che i punti estremi di $\overline{B}_c$ sono le successioni $x$ con $x_k \in \{ -1, 1 \}$ per ogni $k$ che sono costanti da un certo indice in poi. Deduci che $c$ non è isomorfo isometricamente a $c_0$, benché i due spazi siano isomorfi (@prop:bsp-c-c0).
2. Trova i punti estremi di $\overline{B}_{\ell^\infty}$.
3. Dimostra che i punti estremi di $\overline{B}_{\ell^1}$ sono i vettori $\pm e_n$. Dimostra che $\overline{B}_{\ell^1}$ è la chiusura in norma del loro inviluppo convesso, e confronta con il @thm:wtop-krein-milman per $\ell^1 = c_0^*$.
:::

::: exercise exr:wtop-not-norm {level=2}
Sia $\nu_n$ la misura su $[0, 1]$ con densità $\sin(2 \pi n x)$, quindi $\nu_n(u) = \int_0^1 u(x) \sin(2 \pi n x) \, dx$ per $u \in C[0, 1]$.

1. Dimostra che $\nu_n(u) \to 0$ per ogni $u \in C^1[0, 1]$. Integra per parti.
2. Dimostra che $\lVert \nu_n \rVert = \int_0^1 |\sin(2 \pi n x)| \, dx = \frac{2}{\pi}$, con la @prop:radn-density-parts.
3. Deduci che $\nu_n \to 0$ debolmente\* in $C[0, 1]^*$, e che $(\nu_n)$ non converge in norma.
:::

::: exercise exr:wtop-sphere-l2 {level=2}
Sia $S$ la sfera unitaria dello spazio.

1. Dimostra la @prop:wtop-sphere-dense. Prima mostra che $\overline{B}_X$ è debolmente chiusa, con il @thm:hahn-norming. Per $\lVert x_0 \rVert < 1$ e un insieme di base $U = U(x_0; f_1, \dots, f_n; \varepsilon)$, prendi $y \ne 0$ con $f_i(y) = 0$ per ogni $i$, e considera $\lVert x_0 + t y \rVert$ per $t > 0$.
2. In $\ell^2$, sia $\lVert x \rVert < 1$. Trova $t_n > 0$ con $\lVert x + t_n e_n \rVert = 1$, e dimostra che $x + t_n e_n \rightharpoonup x$. Quindi ogni punto della palla è un limite debole di una successione in $S$.
3. In $\ell^1$, sia $x_n \in S$ e $x_n \rightharpoonup x$. Dimostra che $\lVert x \rVert = 1$, con il teorema di Schur della Sezione 7.2. Confronta con la parte 1. Che cosa dice questo sulle successioni e la chiusura debole?
:::

::: exercise exr:wtop-direct-nearest {level=2}
1. Su $\mathbb{R}^2$ con $\lVert \cdot \rVert_\infty$, trova tutti i punti della retta $x_1 = 1$ che sono più vicini a $0$. Quindi il punto più vicino può non essere unico.
2. In $L^1[0, 1]$, sia $A = \{ f : \int_0^1 t f(t) \, dt = 1 \}$. Dimostra che $A$ è chiusa e convessa, che la distanza da $0$ ad $A$ è $1$, e che nessun punto di $A$ ha norma $1$.
3. In $\ell^1$, sia $A = \{ x : \sum_k (1 - 2^{-k}) x_k = 1 \}$. Dimostra di nuovo che la distanza da $0$ ad $A$ è $1$ e non è raggiunta. Confronta le parti 2 e 3 con la @prop:wtop-direct-method e la @prop:refl-no-nearest.
:::

::: exercise exr:wtop-mazur {level=3}
1. Deduci la parte 2 del @thm:wtop-mazur dalla parte 1. Prima mostra che $\overline{\operatorname{conv}} \{ x_n, x_{n+1}, \ldots \}$ è debolmente chiusa e contiene $x_m$ per $m \ge n$.
2. Sia $u_n \in C[0, 1]$ limitate da una stessa costante, e sia $u_n(t) \to 0$ per ogni $t$. Dimostra che $u_n \rightharpoonup 0$, con il @thm:rmk-dual e il teorema della convergenza dominata per $|\nu|$.
3. Sia $u_n$ la funzione a tenda di altezza $1$ su $[\frac{1}{n+1}, \frac1n]$, e $0$ altrove. Trova combinazioni convesse delle $u_n$ che tendono a $0$ in norma, come promette la parte 2 del @thm:wtop-mazur.
4. Sia $\varphi \colon X \to (-\infty, \infty]$ convessa, e sia ogni insieme $\{ \varphi \le c \}$ con $c \in \mathbb{R}$ chiuso in norma. Dimostra che $x_n \rightharpoonup x$ implica $\varphi(x) \le \liminf_n \varphi(x_n)$. Applica questo a $\varphi(x) = \sum_k k x_k^2$ su $\ell^2$: dimostra che $\varphi$ è l'estremo superiore delle sue somme parziali, e quindi ogni insieme $\{ \varphi \le c \}$ è chiuso, e che $\varphi$ non è continua in $0$, con $x_n = e_n / \sqrt{n}$. Deduci che $x_n \rightharpoonup x$ e $\varphi(x_n) \le C$ implicano $\varphi(x) \le C$.
:::

::: exercise exr:wtop-polar-compact {level=3}
1. Sia $X$ uno spazio normato e sia $U$ un intorno di $0$ in norma, con $\{ \lVert x \rVert < r \} \subseteq U$. Dimostra che $U^\circ \subseteq \frac1r \overline{B}_{X^*}$, e che $U^\circ$ è debolmente\* chiuso. Deduci che è debolmente\* compatto.
2. Sia $X$ uno spazio di Banach e sia $C \subseteq X^*$ debolmente\* compatto. Dimostra che $C$ è limitato. Applica il @thm:baire-uniform-boundedness ai funzionali $f \in C$, e usa che $f \mapsto f(x)$ è continuo su $C$ per ogni $x$.
3. Sia $X$ di dimensione infinita e siano $x_1, \dots, x_n \in X$. Dimostra che il polare di $\{ x_1, \dots, x_n \}$ contiene un sottospazio diverso da $\{ 0 \}$, e quindi non è debolmente\* compatto.
4. Sia $X$ uno spazio di Banach. Dimostra che $\overline{B}_{X^*}$ è debolmente compatta esattamente quando $X$ è riflessivo, con il @thm:wtop-reflexive-ball e il @thm:refl-dual-reflexive.
:::

::: exercise exr:wtop-sequential {level=3}
Dimostra la @prop:wtop-sequential.

1. Dimostra che $d$ è una metrica su $\overline{B}_{X^*}$. Per $d(f, g) = 0 \Rightarrow f = g$, usa che gli $x_k$ sono densi in $\overline{B}_X$.
2. Dimostra che l'applicazione identità da $\overline{B}_{X^*}$ con la topologia debole\* a $\overline{B}_{X^*}$ con la metrica $d$ è continua. Deduci la parte 1 con il @thm:tcpt-homeomorphism.
3. Deduci la parte 2 con il @thm:cpt-sequential-equivalence.
:::

::: exercise exr:wtop-minkowski {level=3}
1. Sia $A$ un sottoinsieme convesso compatto di $\mathbb{R}^n$. Dimostra che $A$ è l'inviluppo convesso di $\operatorname{ext} A$, senza chiusura, per induzione su $n$. Per un punto di bordo $p$ di $A$, prendi punti $q_j \notin A$ con $q_j \to p$, e separa ogni $q_j$ da $A$ con un funzionale di norma $1$ (@thm:hahn-separation-strict). Prendi un limite $\psi$ di una sottosuccessione di questi funzionali. Allora $\psi(p) = \max_A \psi$, e $A_\psi = \{ a \in A : \psi(a) = \psi(p) \}$ sta su un iperpiano. Per un punto interno, usa una retta passante per esso.
2. In $\mathbb{R}^3$, sia $A$ l'inviluppo convesso della circonferenza $(x - 1)^2 + y^2 = 1$, $z = 0$ e del segmento da $(0, 0, -1)$ a $(0, 0, 1)$. Dimostra che $\operatorname{ext} A$ non è chiuso.
3. Sia $A$ un insieme compatto convesso in $X$ con la topologia debole, o in $X^*$ con la topologia debole\*. Sia $F \subseteq A$ chiuso e sia $A$ la chiusura di $\operatorname{conv} F$. Dimostra il viceversa di Milman: $\operatorname{ext} A \subseteq F$. Per $u \in \operatorname{ext} A \setminus F$, prendi un intorno convesso chiuso $V$ di $0$ con $u \notin F + V$, e copri $F$ con un numero finito di insiemi $x_i + V$ con $x_i \in F$. Dimostra che $A$ è l'inviluppo convesso degli insiemi convessi compatti $A_i$, le chiusure di $\operatorname{conv}(F \cap (x_i + V))$.
:::

::: exercise exr:wtop-not-metrizable {level=3}
Sia $X$ uno spazio normato di dimensione infinita. Dimostra che la topologia debole di $X$ non è metrizzabile.

1. Siano $f, f_1, \dots, f_n \in X^*$ e sia $f = 0$ sull'intersezione dei nuclei degli $f_i$. Dimostra che $f$ è una combinazione lineare degli $f_i$.
2. Supponi che una metrica dia la topologia debole. Ogni palla intorno a $0$ di raggio $\frac1m$ contiene un insieme di base $U(0; f_{m, 1}, \dots, f_{m, k_m}; \varepsilon_m)$. Dimostra che ogni $f \in X^*$ è una combinazione lineare degli $f_{m, i}$.
3. Quindi $X^*$ è un'unione numerabile di sottospazi di dimensione finita. Dimostra che questo è falso, con la @prop:bop-dual-complete e il @thm:baire-category.
:::

::: exercise exr:wtop-alaoglu-1940 {level=4 source=alaoglu1940}
Alaoglu dimostrò il @thm:wtop-alaoglu nel 1940. Dimostralo di nuovo con gli ultrafiltri, senza il teorema di Tychonoff.

1. Sia $\mathcal{U}$ un ultrafiltro su $\overline{B}_{X^*}$ e sia $x \in X$. Dimostra che l'immagine di $\mathcal{U}$ tramite $h \mapsto h(x)$ converge a uno e un solo punto di $[-\lVert x \rVert, \lVert x \rVert]$, con la @prop:fil-image-ultrafilter e il @thm:fil-compact-ultrafilters. Chiama questo punto $f(x)$.
2. Dimostra che $f$ è lineare con $\lVert f \rVert \le 1$. Per $\varepsilon > 0$, trova un $g \in \overline{B}_{X^*}$ con $|g(z) - f(z)| < \varepsilon$ per $z = x$, $y$ e $x + y$.
3. Dimostra che $\mathcal{U}$ converge a $f$ nella topologia debole\*, e deduci il @thm:wtop-alaoglu.
:::

::: exercise exr:wtop-de-branges-1959 {level=4 source=debranges1959}
Il metodo di De Branges trova la chiusura di un'algebra che non separa i punti. Sia $K$ uno spazio compatto di Hausdorff, sia $\mathcal{A}$ una sottoalgebra di $C(K)$ che contiene le costanti, e sia $u \in C(K)$ tale che $u(s) = u(t)$ per ogni $s, t$ con $h(s) = h(t)$ per ogni $h \in \mathcal{A}$.

1. Sia $W$ l'insieme della dimostrazione del @thm:wtop-de-branges, e sia $\mu$ un punto estremo di $W$ diverso da $0$. Dimostra che $|\mu|$ è concentrata su un insieme $P$ su cui ogni $h \in \mathcal{A}$ è costante, e deduci che $\int u \, d\mu = 0$.
2. Dimostra che $\int u \, d\nu = 0$ per ogni $\nu \in W$, con il @thm:wtop-krein-milman.
3. Deduci che $u$ appartiene alla chiusura di $\mathcal{A}$, e descrivi la chiusura di $\mathcal{A}$. Dimostra che questo dà di nuovo il @thm:wtop-de-branges.
:::

::: exercise exr:wtop-empirical-compute {level=2 compute=true}
Usa l'@alg:wtop-empirical con $x_0 = 0$.

1. Per $\theta = \sqrt2$, calcola $c_1, \dots, c_5$ per $n = 10^2$, $10^3$ e $10^4$, e confrontali con la stima dell'@eq:wtop-geometric.
2. La stessa stima vale per le somme con $\sin(2 \pi k x)$. Deduci che ogni limite debole\* delle misure empiriche è la misura di Lebesgue, con il @thm:sw-stone-weierstrass per i polinomi trigonometrici sulla circonferenza.
3. Calcola $c_1, \dots, c_5$ per $\theta = \frac25$ e $n = 10^3$. Trova il limite debole\* delle misure empiriche in questo caso.
:::

::: exercise exr:wtop-lean {level=2 lean=true}
In Lean con Mathlib, sia `E` uno spazio normato reale. Dimostra che la palla unitaria chiusa del duale è compatta nella topologia debole\*, come nel @thm:wtop-alaoglu. Usa `WeakDual.isCompact_closedBall (𝕜 := ℝ) 0 1`.
:::
