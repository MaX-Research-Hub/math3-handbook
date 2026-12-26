---
title: Esercizi
source: content/N3-real-analysis/12-bounded-variation/exercises.md
source_hash: "01ae463d"
translator: agent
reviewed_by: ""
---

::: exercise exr:bv-variations {level=1}
Trova la variazione totale di ciascuna funzione.

1. $f(x) = \sin x + \cos x$ su $[0, 2\pi]$.
2. La parte frazionaria $f(x) = x - \lfloor x \rfloor$ su $[0, 3]$.
3. La funzione segno su $[-1, 1]$, con valore $0$ in $0$.
4. La funzione indicatrice dei razionali su $[0, 1]$.
5. La funzione su $[0, 1]$ con $f(1/n) = 1/n^2$ per $n = 1, 2, 3, \dots$ e $f(x) = 0$ in tutti gli altri punti.
:::

::: exercise exr:bv-rs-examples {level=1}
Calcola ciascun integrale con la @prop:bv-step-integrator, la @prop:bv-smooth-integrator e la linearità nell'integratore.

1. $\int_0^2 x^2 \, d(x^3)$.
2. $\int_0^3 x \, d(\lfloor x \rfloor + x)$.
3. $\int_{-1}^{1} e^x \, d|x|$.
4. $\int_0^2 x^2 \, d(x - \lfloor x \rfloor)$.
:::

::: exercise exr:bv-jumps-example {level=1}
1. Sia $f(x) = x$ su $[0, 1)$, $f(1) = 2$ e $f(x) = x + 2$ su $(1, 2]$. Trova i salti di $f$, la sua funzione dei salti $J$ e la parte continua $f - J$.
2. Sia $r_1, r_2, r_3, \dots$ un elenco dei razionali in $(0, 1]$, e sia $f(x) = \sum_{k \colon r_k \le x} 2^{-k}$ su $[0, 1]$. Dimostra che $f$ è crescente, che $f$ salta di $2^{-k}$ in $r_k$ e che $f$ è continua in ogni punto irrazionale. Trova $f - J$.
:::

::: exercise exr:bv-algebra {level=1}
Siano $f, g \in BV[a, b]$.

1. Dimostra che $V_a^b(f g) \le \lVert f \rVert_\infty V_a^b(g) + \lVert g \rVert_\infty V_a^b(f)$, quindi $f g \in BV[a, b]$.
2. Sia $|g(x)| \ge m > 0$ per ogni $x$. Dimostra che $V_a^b(1/g) \le V_a^b(g)/m^2$.
3. Dimostra che $\max(f, g) \in BV[a, b]$. Suggerimento: $\max(f, g) = \frac12 (f + g + |f - g|)$.
4. Dimostra che la funzione $x \sin(1/x)$ dell'@ex:bv-xsin è limite uniforme di funzioni in $BV[0, 1]$. Quindi $BV[0, 1]$ non è chiuso in $C[0, 1]$.
:::

::: exercise exr:bv-lipschitz-composition {level=2}
1. Sia $f \in BV[a, b]$ e sia $\varphi$ lipschitziana con costante $L$ su un intervallo che contiene i valori di $f$. Dimostra che $V_a^b(\varphi \circ f) \le L \, V_a^b(f)$. Deduci che $|f|$ e $f^2$ hanno variazione limitata.
2. Sia $f(x) = x^2 \sin(1/x^2)$ per $x \ne 0$ e $f(0) = 0$. Dimostra che $f$ è derivabile in ogni punto di $[0, 1]$, ma che $f \notin BV[0, 1]$.
3. Sia $g(x) = x^2 \sin^2(1/x)$ per $x \ne 0$ e $g(0) = 0$, e sia $h(y) = \sqrt{y}$. Dimostra che $g$ e $h$ hanno variazione limitata su $[0, 1]$, ma $h \circ g$ no.
:::

::: exercise exr:bv-jordan-examples {level=2}
Trova la funzione variazione $v$ e le funzioni $p$ e $n$ dell'@eq:bv-jordan per ciascuna funzione.

1. $f(x) = |x|$ su $[-1, 1]$.
2. $f(x) = x^3 - 3x$ su $[-2, 2]$.
3. La funzione su $[-1, 1]$ con $f(0) = 1$ e $f(x) = 0$ per $x \ne 0$. Sono continue $p$ e $n$?
:::

::: exercise exr:bv-power-sine {level=2}
Sia $a > 0$ e sia $f_a(x) = x^a \sin(1/x)$ per $0 < x \le 1$ e $f_a(0) = 0$.

1. Dimostra che $f_a \notin BV[0, 1]$ per $a \le 1$.
2. Dimostra che $V_0^1(f_a) \le 2 + 1/(a - 1)$ per $a > 1$. Suggerimento: stima $\int_\varepsilon^1 |f_a'| \, dx$.
3. Dimostra che $f_a$ non è lipschitziana su $[0, 1]$ per $1 < a < 2$. Quindi la classe $BV$ è più ampia della classe delle funzioni lipschitziane anche tra le funzioni derivabili su $(0, 1]$.
:::

::: exercise exr:bv-floor-integral {level=2}
Sia $n \ge 1$ un intero.

1. Dimostra che $\int_0^n x \, d\lfloor x \rfloor = n (n + 1)/2$.
2. Usa l'@eq:bv-parts per dedurre $\int_0^n \lfloor x \rfloor \, dx = n (n - 1)/2$ e verifica direttamente.
3. Calcola $\int_0^n x^2 \, d\lfloor x \rfloor$ in due modi, una volta con la @prop:bv-step-integrator e una volta con l'@eq:bv-parts, e deduci $\sum_{k = 1}^{n} k^2 = n (n + 1)(2n + 1)/6$.
:::

::: exercise exr:bv-cantor-integrals {level=2}
Sia $c$ la funzione di Cantor e sia $m_k = \int_0^1 x^k \, dc$.

1. Dimostra che $m_1 = \frac12$, usando l'@eq:bv-parts e la simmetria $c(1 - x) = 1 - c(x)$ del @chk:bv-jumps.
2. Dimostra che $c(x/3) = c(x)/2$ e $c(\frac23 + \frac{x}{3}) = \frac12 + \frac12 c(x)$ per $x \in [0, 1]$.
3. Dividi $[0, 1]$ in terzi e usa la @prop:bv-change-variables per dimostrare che $m_2 = \frac{1}{18} m_2 + \frac{1}{18} (4 + 4 m_1 + m_2)$. Deduci $m_2 = \frac38$.
:::

::: exercise exr:bv-compute {level=2 compute=true}
Usa il programma `stieltjes` dell'@alg:bv-rs-sum, oppure scrivine uno tuo.

1. Per la funzione di distribuzione $F$ dell'@ex:bv-mixed-distribution su $[-1, 2]$, calcola le somme per $\int x \, dF$ con $n = 300, 3000, 30000$ pezzi uguali e i punti scelti $t_i = x_{i-1} + \theta (x_i - x_{i-1})$ per $\theta = 0, \frac12, 1$. Dimostra che l'errore è $(\theta - \frac34) h$ con $h = 3/n$.
2. Calcola la funzione di Cantor dalle sue cifre (punto 3 della @prop:bv-cantor-function) e calcola le somme per $m_1$ e $m_2$ dell'@exr:bv-cantor-integrals con $n = 3^4, 3^6, 3^8$ pezzi uguali. Quali punti scelti danno $m_1$ esattamente?
3. Calcola $H_N - \ln N - \gamma$ per $N = 10, 100, 1000$, con $\gamma = 0.5772156649$, e confrontalo con la stima $1/N$ dell'@ex:bv-harmonic.
:::

::: exercise exr:bv-lean {level=2 lean=true}
In Mathlib la variazione di `f` su un insieme `s` è `eVariationOn f s`, con valori in $[0, \infty]$, e `BoundedVariationOn f s` significa `eVariationOn f s ≠ ∞`. Enuncia e dimostra in Lean:

1. una funzione che è monotona su $[a, b]$ ha variazione limitata su $[a, b]$;
2. la sua variazione è `ENNReal.ofReal (f b - f a)`;
3. una funzione che è lipschitziana su $[a, b]$ ha variazione limitata su $[a, b]$.

Usa `MonotoneOn.locallyBoundedVariationOn`, `MonotoneOn.eVariationOn_eq` e `LipschitzOnWith.locallyBoundedVariationOn`, e la definizione di `LocallyBoundedVariationOn`.
:::

::: lean exr:bv-lean
:::

::: exercise exr:bv-jordan-minimal {level=3}
Sia $f \in BV[a, b]$ con le funzioni $p$ e $n$ del @thm:bv-jordan. Sia $f = g - h$ con $g$ e $h$ crescenti.

1. Dimostra che $g - p$ e $h - n$ sono crescenti. Suggerimento: per $x < y$, confronta $V_x^y(f)$ con $(g(y) - g(x)) + (h(y) - h(x))$.
2. Deduci che $V_a^b(f)$ è il minimo valore di $\big( g(b) - g(a) \big) + \big( h(b) - h(a) \big)$ su tutte queste coppie.
:::

::: exercise exr:bv-common-discontinuity {level=3}
Su $[0, 2]$ sia $f = 0$ su $[0, 1]$ e $f = 1$ su $(1, 2]$, e sia $\alpha = 0$ su $[0, 1)$ e $\alpha = 1$ su $[1, 2]$.

1. Dimostra che $\int_0^2 f \, d\alpha$ non esiste nel senso della @def:bv-rs-integral.
2. Dimostra che $S(f, \alpha, P, t) = 0$ per ogni partizione $P$ che contiene il punto $1$ e per ogni scelta dei punti $t_i$. Quindi l'integrale esiste e vale $0$ se il limite è definito con i raffinamenti.
3. Dimostra che se l'integrale esiste nel senso della @def:bv-rs-integral, allora esiste, con lo stesso valore, anche nel senso dei raffinamenti.
:::

::: exercise exr:bv-cantor-holder {level=3}
Sia $c$ la funzione di Cantor e sia $s = \ln 2 / \ln 3$.

1. Dimostra che $c$ cresce di $2^{-n}$ su ciascuno dei $2^n$ intervalli di $C_n$, e che $c$ varia al più di $2 \cdot 2^{-n}$ su ogni intervallo di lunghezza $3^{-n}$.
2. Deduci che $|c(x) - c(y)| \le 4 |x - y|^s$ per ogni $x, y \in [0, 1]$.
3. Dimostra che nessuna stima $|c(x) - c(y)| \le K |x - y|^r$ con $r > s$ vale per ogni $x, y$. Suggerimento: $c(3^{-n})$.
:::

::: exercise exr:bv-helly-convergence {level=3}
Siano $\alpha_n, \alpha \colon [a, b] \to \mathbb{R}$ con $V_a^b(\alpha_n) \le M$ per ogni $n$, e sia $\alpha_n(x) \to \alpha(x)$ per ogni $x$.

1. Dimostra che $V_a^b(\alpha) \le M$.
2. Sia $f$ continua e sia $P$ una partizione di maglia $\delta$ con punti scelti $t$. Dimostra che $\big| \int_a^b f \, d\beta - S(f, \beta, P, t) \big| \le \omega(\delta) V_a^b(\beta)$ per ogni $\beta \in BV[a, b]$, dove $\omega$ è il modulo di continuità di $f$.
3. Deduci che $\int_a^b f \, d\alpha_n \to \int_a^b f \, d\alpha$ per ogni $f \in C[a, b]$.
4. Dimostra che l'ipotesi sulle variazioni è necessaria: trova $\alpha_n \to 0$ puntualmente su $[0, 1]$ e una funzione continua $f$ con $\int_0^1 f \, d\alpha_n = 1$ per ogni $n$.
:::

::: exercise exr:bv-helly {level=3}
Dimostra il teorema di selezione di Helly: se $|f_n(a)| \le M$ e $V_a^b(f_n) \le M$ per ogni $n$, allora una sottosuccessione di $(f_n)$ converge in ogni punto di $[a, b]$ a una funzione $f$ con $V_a^b(f) \le M$.

1. Sia $g_n$ crescente con $0 \le g_n \le M$. Usa la @prop:asc-diagonal per trovare una sottosuccessione che converge in ogni punto di $D = (\mathbb{Q} \cap [a, b]) \cup \{a, b\}$, a una funzione crescente $\varphi$ su $D$.
2. Sia $G(x) = \sup \{ \varphi(d) : d \in D, d \le x \}$. Dimostra che la sottosuccessione converge a $G(x)$ in ogni punto $x$ dove $G$ è continua.
3. Usa la @prop:monotone-discontinuities-countable e di nuovo il ragionamento diagonale per ottenere la convergenza in ogni punto.
4. Dimostra il teorema con il @thm:bv-jordan.
:::

::: exercise exr:bv-riesz {level=4 source=riesz1909}
Questo esercizio rende unico l'integratore del @thm:bv-riesz. Diciamo che $\alpha \in BV[a, b]$ è normalizzata se $\alpha(a) = 0$ e $\alpha$ è continua a destra in ogni punto di $(a, b)$.

1. Sia $\gamma \in BV[a, b]$ con $\int_a^b f \, d\gamma = 0$ per ogni $f \in C[a, b]$. Dimostra che $\gamma(b) = \gamma(a)$ e che $\gamma(t^+) = \gamma(a)$ per ogni $t \in [a, b)$. Suggerimento: applica l'@eq:bv-parts alle funzioni $h_{t, n}$ dell'@eq:bv-riesz-ramp e dimostra che $\int_a^b \gamma \, dh_{t, n} = -n \int_t^{t + 1/n} \gamma \, dx$.
2. Deduci che due integratori normalizzati che danno lo stesso funzionale sono uguali.
3. Dimostra che la funzione $\alpha$ della @prop:bv-riesz-positive è normalizzata.
4. Deduci che ogni funzionale lineare limitato $\Lambda$ su $C[a, b]$ ha un solo integratore normalizzato $\alpha$, e che $V_a^b(\alpha) = \lVert \Lambda \rVert$.
:::

::: exercise exr:bv-young {level=4 source=young1936}
L. C. Young estese l'integrale ad alcuni integratori che non hanno variazione limitata. Siano $f, g \colon [0, 1] \to \mathbb{R}$ tali che $|f(x) - f(y)| \le K |x - y|^\beta$ e $|g(x) - g(y)| \le K |x - y|^\eta$ con $\beta + \eta > 1$. Sia $x_i = i 2^{-n}$ e sia $S_n = \sum_{i = 1}^{2^n} f(x_{i-1}) \big( g(x_i) - g(x_{i-1}) \big)$.

1. Dimostra che $S_{n+1} - S_n = \sum_{i} \big( f(u_i) - f(x_{i-1}) \big) \big( g(x_i) - g(u_i) \big)$, dove $u_i$ è il punto medio di $[x_{i-1}, x_i]$.
2. Deduci che $|S_{n+1} - S_n| \le K^2 2^{-n(\beta + \eta - 1)}$ e che $S_n$ converge.
3. Sia $f = g$ e $\beta > \frac12$. Dimostra che $S_n \to \frac12 \big( f(1)^2 - f(0)^2 \big)$.
4. Sia $T$ la funzione di Takagi (@def:fs-takagi). Usa l'@exr:fs-takagi-modulus per dimostrare che le somme $S_n$ per $f = g = T$ convergono a $0$.
:::
