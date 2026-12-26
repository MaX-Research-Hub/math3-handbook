---
title: Esercizi
source: content/N6-measure/12-riesz-representation/exercises.md
source_hash: "a0cd85d2"
translator: agent
reviewed_by: ""
---

::: exercise exr:rmk-which-radon {level=1}
Quali di queste misure di Borel su $\mathbb{R}$ sono misure di Radon? (a) $\delta_0 + m$. (b) $\mu(E)$ è il numero di interi in $E$. (c) $\mu(E) = \int_{E \setminus \{0\}} x^{-2} \, dx$.
:::

::: exercise exr:rmk-urysohn-explicit {level=1}
Sia $K = [0, 1]$ e $V = (-\frac12, 2)$. Calcola $f(x) = d(x, \mathbb{R} \setminus V)/(d(x, \mathbb{R} \setminus V) + d(x, K))$ su ogni tratto di $\mathbb{R}$, e verifica che $K \prec f \prec (-1, 3)$.
:::

::: exercise exr:rmk-not-positive {level=1}
Quali di questi funzionali lineari su $C_c(\mathbb{R})$ sono positivi? (a) $f(0) + f(1)$. (b) $\int_{-1}^{1} x f(x) \, dx$. (c) $\int_{\mathbb{R}} f \, dx - f(0)$.
:::

::: exercise exr:rmk-sum-measure {level=2}
Siano $\Lambda_1$ e $\Lambda_2$ funzionali positivi su $C_c(X)$ con misure di Radon $\mu_1$ e $\mu_2$, e sia $c \ge 0$. Dimostra che la misura di Radon di $\Lambda_1 + c \Lambda_2$ è $\mu_1 + c \mu_2$.
:::

::: exercise exr:rmk-compact-space {level=2}
Sia $X$ uno spazio di Hausdorff compatto e $\Lambda$ un funzionale positivo su $C_c(X)$. Dimostra che $\lVert \Lambda \rVert = \Lambda 1$ rispetto alla norma uniforme, e che la sua misura soddisfa $\mu(X) = \Lambda 1$.
:::

::: exercise exr:rmk-haar-positive-reals {level=2}
Sia $f \in C_c((0, \infty))$ e $c > 0$. Dimostra che $\int_0^\infty f(cx) \, dx/x = \int_0^\infty f(x) \, dx/x$ con la sostituzione $x = e^t$. Dimostra che la misura di Lebesgue su $(0, \infty)$ non è una misura di Haar del gruppo $(0, \infty)$ con la moltiplicazione.
:::

::: exercise exr:rmk-weak-riemann {level=2}
Siano $\nu_n = \frac1n \sum_{k=0}^{n-1} \delta_{k/n}$ e $\rho_n = \frac1n \sum_{k=1}^{n} \delta_{(k - 1/2)/n}$ su $[0, 1]$. Dimostra che entrambe le successioni convergono debolmente alla misura di Lebesgue su $[0, 1]$. Calcola gli errori $|\int f \, d\nu_n - \frac13|$ e $|\int f \, d\rho_n - \frac13|$ per $f(x) = x^2$.
:::

::: exercise exr:rmk-dirac-limit {level=2}
Dimostra che $\delta_{1/n}$ converge debolmente a $\delta_0$ su $\mathbb{R}$, benché $\delta_{1/n}((0, \infty)) = 1$ per ogni $n$. Dimostra che $\int f \, d\delta_n \to 0$ per ogni $f \in C_c(\mathbb{R})$, ma che $\delta_n$ non converge debolmente a nessuna misura di Radon finita.
:::

::: exercise exr:rmk-cc-dense-l1 {level=2}
Sia $\mu = \delta_0 + m$ su $\mathbb{R}$ e $f = \mathbf{1}_{\mathbb{Q} \cap [0, 1]}$. Per $\varepsilon > 0$, trova una $g \in C_c(\mathbb{R})$ tale che $\int |f - g| \, d\mu < \varepsilon$.
:::

::: exercise exr:rmk-cc-not-dense-linf {level=2}
Dimostra che $\lVert \mathbf{1}_{[0, \infty)} - g \rVert_\infty \ge \frac12$ in $L^\infty(m)$ per ogni $g : \mathbb{R} \to \mathbb{R}$ continua. Quindi $C_c(\mathbb{R})$ non è denso in $L^\infty(m)$.
:::

::: exercise exr:rmk-dual-signed {level=2}
Sia $\Lambda f = f(0) - f(1)$ su $C_0(\mathbb{R})$. Trova la misura con segno $\nu$ del @thm:rmk-dual, la sua variazione totale $|\nu|$, e $\lVert \Lambda \rVert$.
:::

::: exercise exr:rmk-support {level=3}
Sia $\mu$ una misura di Radon su $X$, e sia $S$ l'insieme dei punti $x$ tali che ogni insieme aperto che contiene $x$ ha misura positiva. Dimostra che $S$ è chiuso e che $\mu(X \setminus S) = 0$. Trova $S$ per $m$, $\delta_x$ e le misure $\mu_n$ della @prop:rmk-riemann-sums.
:::

::: exercise exr:rmk-lusin {level=3}
Dimostra la @prop:rmk-lusin. Comincia con $0 \le f < 1$ a supporto compatto, e scrivi $f = \sum_{k \ge 1} 2^{-k} \mathbf{1}_{T_k}$ con insiemi di Borel $T_k$.
:::

::: exercise exr:rmk-weak-cdf {level=3}
Siano $\mu_n$ e $\mu$ misure di probabilità di Borel su $\mathbb{R}$ con $F_n(x) = \mu_n((-\infty, x])$ e $F(x) = \mu((-\infty, x])$. Dimostra che se $\mu_n$ converge debolmente a $\mu$, allora $F_n(x) \to F(x)$ in ogni punto $x$ dove $F$ è continua.
:::

::: exercise exr:rmk-riesz1909 {level=4 source=riesz1909}
Riesz scrisse i funzionali su $C[a, b]$ come integrali di Stieltjes. Sia $\Lambda$ un funzionale positivo su $C[a, b]$, sia $\alpha$ la sua funzione crescente della @prop:bv-riesz-positive, e sia $\mu$ la sua misura di Radon del @thm:rmk-riesz. Dimostra che $\alpha(t) = \mu([a, t])$ per $a < t < b$ e $\alpha(b) = \mu([a, b])$. Come si vede in $\alpha$ una massa puntuale in $a$?
:::

::: exercise exr:rmk-haar1933 {level=4 source=haar1933}
Haar contò le traslazioni. Per un compatto $K \subseteq \mathbb{R}$ e $V_N = (0, 1/N)$, sia $(K : V_N)$ il minor numero di traslazioni $x + V_N$ che ricoprono $K$. Dimostra che $([0, a] : V_N) = \lfloor aN \rfloor + 1$ per $a > 0$. Dimostra che $(K : V_N)/([0, 1] : V_N) \to m(K)$ quando $K$ è unione di un numero finito di intervalli chiusi disgiunti.
:::

::: exercise exr:rmk-compute {level=2 compute=true}
Esegui l'@alg:rmk-measure per $\Lambda f = \int_0^3 x f(x) \, dx + f(1)$ su $[a, b] = [1, 2]$ con $h = 2^{-k}$, $k = 2, \dots, 12$. Trova i limiti delle stime e spiegali. Che cosa dà l'algoritmo per $\Lambda f = f(1)$?
:::

::: exercise exr:rmk-lean {level=2 lean=true}
In Mathlib, `RealRMK.rieszMeasure` è la misura del @thm:rmk-riesz. Verifica con Lean che una misura di Dirac è finita sugli insiemi compatti, la prima condizione della @def:rmk-radon.
:::
