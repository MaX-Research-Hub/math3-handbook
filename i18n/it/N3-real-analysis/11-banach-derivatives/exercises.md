---
title: Esercizi
source: content/N3-real-analysis/11-banach-derivatives/exercises.md
source_hash: "6f3bd033"
translator: agent
reviewed_by: ""
---

::: exercise exr:bder-linear-bilinear-maps {level=1}
Trova la derivata di ciascuna applicazione su $C[0, 1]$ con la norma del sup, e stima il resto.

1. $L(f) = \int_0^1 x f(x) \, dx$.
2. $Q(f) = f(0) f(1)$.
3. $P(f, g) = \int_0^1 f g \, dx$ su $C[0, 1] \times C[0, 1]$.
:::

::: exercise exr:bder-cube-integral {level=1}
Sia $F(f) = \int_0^1 f(x)^3 \, dx$ su $C[0, 1]$.

1. Dimostra che $DF(f) h = 3 \int_0^1 f^2 h \, dx$, con un resto di norma al più $(3 \lVert f \rVert_\infty + \lVert h \rVert_\infty) \lVert h \rVert_\infty^2$.
2. Dimostra che $\lVert DF(f) - DF(g) \rVert \le 3 (\lVert f \rVert_\infty + \lVert g \rVert_\infty) \lVert f - g \rVert_\infty$, quindi $F$ è di classe $C^1$.
3. Trova le funzioni $f$ tali che $DF(f) = 0$.
:::

::: exercise exr:bder-gateaux-examples {level=1}
1. Sia $f(x, y) = x^2 y / (x^4 + y^2)$ per $(x, y) \ne 0$ e sia $f(0) = 0$. Dimostra che $\partial_v f(0) = u^2 / w$ per $v = (u, w)$ con $w \ne 0$, e che $\partial_v f(0) = 0$ per $w = 0$. L'applicazione $v \mapsto \partial_v f(0)$ è lineare? La funzione $f$ è continua in $0$?
2. Sia $f(x) = \lVert x \rVert_\infty = \max(|x_1|, |x_2|)$ su $\mathbb{R}^2$. Dimostra che $f$ ha derivata di Gâteaux $h \mapsto h_1$ in $(1, 0)$. In $(1, 1)$, mostra che il rapporto $(f(a + t v) - f(a))/t$ tende a $\max(v_1, v_2)$ per $t \to 0^+$ e a $\min(v_1, v_2)$ per $t \to 0^-$. In quali direzioni esiste $\partial_v f(1, 1)$?
:::

::: exercise exr:bder-chain-examples {level=1}
Usa la regola della catena e l'@ex:bder-square-integral per derivare queste applicazioni su $C[0, 1]$.

1. $f \mapsto \sin \big( \int_0^1 f^2 \big)$.
2. $f \mapsto \big( \int_0^1 f \big)^2$.
3. $f \mapsto \int_0^1 e^{f(x)} \, dx$. Usa la @prop:bder-superposition.
:::

::: exercise exr:bder-square-inverse {level=2}
Sia $X$ uno spazio di Banach, e scrivi $L(X)$ per $L(X, X)$.

1. Dimostra che $f(A) = A^2$ su $L(X)$ ha $Df(A) H = AH + HA$. Quando è $2AH$?
2. Dimostra che $A \mapsto A^n$ ha derivata $H \mapsto \sum_{k = 0}^{n - 1} A^k H A^{n - 1 - k}$.
3. Deriva l'identità $A \, A^{-1} = I$ con la regola del prodotto, e ritrova l'@eq:bder-inverse-derivative. Perché questo non dimostra che $A \mapsto A^{-1}$ è differenziabile?
:::

::: exercise exr:bder-gateaux-discontinuous {level=2}
Sia $f(x, y) = 1$ quando $y = x^2$ e $x \ne 0$, e $f(x, y) = 0$ altrimenti.

1. Dimostra che ogni retta per l'origine interseca la parabola $y = x^2$ al più in un punto diverso dall'origine.
2. Deduci che $\partial_v f(0) = 0$ per ogni $v$, quindi $f$ ha derivata di Gâteaux $0$ nell'origine.
3. Dimostra che $f$ non è continua nell'origine.
:::

::: exercise exr:bder-mean-value-bound {level=2}
1. Sia $f(x, y) = \big( \tfrac12 \sin(x + y), \tfrac12 \cos(x - y) \big)$ su $\mathbb{R}^2$ con la norma euclidea. Dimostra che $\lVert Df(x, y) \rVert \le 1/\sqrt2$, e deduci che $f$ è una contrazione di $\mathbb{R}^2$.
2. Sia $f(t) = (t^2, t^3)$. Dimostra che non esiste $\xi \in (0, 1)$ tale che $f(1) - f(0) = f'(\xi)$, e verifica il @thm:bder-mean-value su $[0, 1]$.
3. Sia $f \colon U \to Y$ differenziabile su un aperto convesso $U$ con $\lVert Df(x) - I \rVert \le \frac12$, dove $Y = X$. Dimostra che $\frac12 \lVert x - x' \rVert \le \lVert f(x) - f(x') \rVert \le \frac32 \lVert x - x' \rVert$.
:::

::: exercise exr:bder-superposition-l1 {level=2}
Considera $C[0, 1]$ con la norma $\lVert h \rVert_1 = \int_0^1 |h|$, e sia $N(f) = \sin \circ f$.

1. Dimostra che se $N$ è differenziabile in $0$, allora $DN(0) h = h$. Usa le derivate direzionali.
2. Sia $h_n$ la funzione a tenda con $h_n(\tfrac12) = \pi$, lineare su $[\tfrac12 - \tfrac1n, \tfrac12]$ e su $[\tfrac12, \tfrac12 + \tfrac1n]$ e nulla altrove. Dimostra che $\lVert h_n \rVert_1 = \pi/n$ e $\lVert \sin \circ h_n - h_n \rVert_1 = (\pi^2 - 4)/(n \pi)$.
3. Deduci che $N$ non è differenziabile in $0$ per questa norma.
:::

::: exercise exr:bder-strict-needed {level=2}
Sia $f(x) = x + 2 x^2 \sin(1/x)$ per $x \ne 0$, e $f(0) = 0$.

1. Dimostra che $f'(0) = 1$.
2. Dimostra che $f'(x) < 0$ in $x = 1/(2\pi n)$ per $n$ abbastanza grande, e deduci che $f$ non è iniettiva su alcun intorno di $0$.
3. Dimostra che $f$ non è strettamente differenziabile in $0$. Quale ipotesi del @thm:bder-inverse-function non vale?
:::

::: exercise exr:bder-newton-compute {level=2 compute=true}
Usa il programma `newtonbvp` della @sec:bder-newton, oppure scrivine uno tuo.

1. Per $\lambda = 1$ e $n = 99$, esegui il metodo di Newton partendo da $u = 0$. Stampa le norme del massimo dei passi e i rapporti $\lVert s_{k+1} \rVert / \lVert s_k \rVert^2$.
2. Ripeti per $n = 49$ e $n = 199$ e confronta $u(\tfrac12)$ con il valore esatto $0.140539$. Come varia l'errore con $h$?
3. Trova la soluzione superiore per $\lambda = 1, 2, 3$ partendo da $c x(1 - x)$ e registra $u(\tfrac12)$. Quali valori di $c$ portano a quella soluzione?
4. Dimostra che il metodo non converge per $\lambda = 4$ e individua il valore di $\lambda$ vicino a $3.51$ in cui le due soluzioni si incontrano.
:::

::: exercise exr:bder-lean {level=2 lean=true}
In Mathlib un'applicazione bilineare limitata è `IsBoundedBilinearMap 𝕜 b` per un'applicazione `b : E × F → G`, e la sua derivata in `p` è `h.deriv p`. Enuncia e dimostra in Lean che un'applicazione bilineare limitata ha in ogni punto la derivata dell'@eq:bder-bilinear, e applica l'enunciato al prodotto di numeri reali. Usa `IsBoundedBilinearMap.hasFDerivAt` e `isBoundedBilinearMap_mul`.
:::

::: lean exr:bder-lean
:::

::: exercise exr:bder-global-inverse {level=3}
Siano $X$ e $Y$ spazi di Banach, sia $A \in L(X, Y)$ invertibile con $\beta = \lVert A^{-1} \rVert$, e sia $f \colon X \to Y$ di classe $C^1$ con $\lVert Df(x) - A \rVert \le 1/(2\beta)$ per ogni $x \in X$.

1. Dimostra che $\varphi_y(x) = x + A^{-1}(y - f(x))$ è una contrazione di $X$ per ogni $y \in Y$.
2. Deduci che $f$ è una biiezione da $X$ su $Y$, e che la sua inversa $g$ è lipschitziana con costante $2\beta$.
3. Dimostra che $g$ è di classe $C^1$.
4. Applica il risultato a $f(x) = 2x + \sin x$ su $\mathbb{R}$, e a $u \mapsto u' + \frac14 \sin u$ da $\{ u \in C^1[0, 1] : u(0) = 0 \}$ a $C[0, 1]$.
:::

::: exercise exr:bder-inverse-from-implicit {level=3}
Deduci la prima parte del @thm:bder-inverse-function dal @thm:bder-implicit-function. Applica il teorema delle funzioni implicite a $F(y, x) = f(x) - y$ vicino a $(f(a), a)$, e mostra che l'applicazione $g$ che ne risulta è un'inversa locale di $f$. Poi trova $Dg$ dall'@eq:bder-implicit-derivative.
:::

::: exercise exr:bder-newton-schulz {level=3}
Sia $X$ uno spazio di Banach, e sia $A \in L(X)$ invertibile.

1. Dimostra che il metodo di Newton per $f(B) = B^{-1} - A$ sugli operatori invertibili ha passo $N(B) = 2B - BAB$.
2. Sia $B_{k+1} = 2B_k - B_k A B_k$. Dimostra che $I - A B_{k+1} = (I - A B_k)^2$.
3. Deduci che $B_k \to A^{-1}$ quando $\lVert I - A B_0 \rVert < 1$, e stima $\lVert I - A B_k \rVert$. Perché questo metodo non usa alcuna inversa?
:::

::: exercise exr:bder-bratu-contraction {level=3}
Sia $K$ l'operatore dell'@ex:bder-integral-equation, con $\lVert K \rVert = 1/8$, e sia $T(u) = K(e^u)$ su $C[0, 1]$.

1. Mostra che una funzione $u$ con $u = T(u)$ è di classe $C^2$ e risolve $-u'' = e^u$ con $u(0) = u(1) = 0$.
2. Sia $E = \{ u : \lVert u \rVert_\infty \le 0.15 \}$. Mostra che $T$ manda $E$ in $E$ ed è una contrazione di $E$ con costante $e^{0.15}/8 < 0.15$.
3. Deduci che il problema ha esattamente una soluzione in $E$ e confronta con il valore $u(\tfrac12) = 0.1405$ della @sec:bder-newton.
4. Mostra che una soluzione $u$ con $u \ge 0$ e $\lVert u \rVert_\infty \le 0.15$ soddisfa anche $u \ge x(1 - x)/2$.
:::

::: exercise exr:bder-operator-exp {level=3}
Sia $X$ uno spazio di Banach, e sia $\exp(A) = \sum_{k \ge 0} A^k / k!$ su $L(X)$. Sia $P_k(A) H = \sum_{j = 0}^{k - 1} A^j H A^{k - 1 - j}$, la derivata di $A \mapsto A^k$ dall'@exr:bder-square-inverse.

1. Dimostra che la serie converge assolutamente, con $\lVert \exp(A) \rVert \le e^{\lVert A \rVert}$.
2. Sia $a = \lVert A \rVert$ e $t = \lVert H \rVert$. Sviluppa $(A + H)^k$ e mostra che $\lVert (A + H)^k - A^k - P_k(A) H \rVert \le (a + t)^k - a^k - k a^{k - 1} t$. Deduci che $\exp$ è differenziabile, con $D\exp(A) = \sum_{k \ge 1} P_k(A)/k!$ e un resto di norma al più $e^{a + t} - e^a - t e^a$.
3. Dimostra che $\lVert P_k(A) - P_k(B) \rVert \le k (k - 1) R^{k - 2} \lVert A - B \rVert$ per $\lVert A \rVert, \lVert B \rVert \le R$. Deduci che $\exp$ è di classe $C^1$.
4. Deduci che esistono aperti $U_0 \ni 0$ e $V_0 \ni I$ tali che ogni $B \in V_0$ è $\exp(A)$ per un unico $A \in U_0$.
5. Dimostra che $D\exp(A) H = \exp(A) H$ quando $AH = HA$. Trova matrici $2 \times 2$ con $D\exp(A) H \ne \exp(A) H$.
:::

::: exercise exr:bder-lyusternik-graves {level=4 source=graves1950}
Siano $X$ e $Y$ spazi di Banach, sia $f \colon U \to Y$ di classe $C^1$ vicino ad $a$, e supponi che $Df(a)$ abbia un'inversa destra limitata $R \in L(Y, X)$, con $Df(a) R = I$. Dimostra che l'immagine di ogni palla intorno ad $a$ contiene una palla intorno a $f(a)$, come segue.

1. Scegli $r$ tale che $\lVert Df(x) - Df(a) \rVert \le 1/(2 \lVert R \rVert)$ su $\bar B(a, r)$. Per $y$ vicino a $f(a)$ poni $x_0 = a$ e $x_{k+1} = x_k + R(y - f(x_k))$.
2. Dimostra che $y - f(x_{k+1}) = -\big( f(x_{k+1}) - f(x_k) - Df(a)(x_{k+1} - x_k) \big)$ e deduci che $\lVert y - f(x_{k+1}) \rVert \le \frac12 \lVert y - f(x_k) \rVert$.
3. Dimostra che $(x_k)$ è una successione di Cauchy in $\bar B(a, r)$ quando $\lVert y - f(a) \rVert < r / (2 \lVert R \rVert)$, e che il suo limite $x$ soddisfa $f(x) = y$.
4. Dimostra che $f(x) = x_1^2 + x_2^2 - x_3$ su $\mathbb{R}^3$ manda ogni palla intorno a $0$ su un insieme che contiene un intervallo intorno a $0$, benché $f$ non sia iniettiva vicino a $0$.
:::

::: exercise exr:bder-kantorovich {level=4 source=ortega2000}
Dimostra il @thm:bder-kantorovich. Sia $\gamma = \beta L$, $q(t) = \frac12 \gamma t^2 - t + \eta$ e $t_0 = 0$, $t_{k+1} = t_k - q(t_k)/q'(t_k)$.

1. Mostra che $t_k$ cresce fino alla radice minore $t^*$ di $q$.
2. Mostra per induzione che $\lVert Df(x_k)^{-1} \rVert \le \beta / (1 - \gamma t_k) = -\beta / q'(t_k)$ e che $\lVert x_{k+1} - x_k \rVert \le t_{k+1} - t_k$. Usa la @prop:bder-inverse-operators e la stima $\lVert f(x_{k+1}) \rVert \le \frac12 L \lVert x_{k+1} - x_k \rVert^2$. Per questa stima, dimostra prima una forma del @lem:bder-mean-value-curve con $\lVert \varphi'(t) \rVert \le \psi'(t)$ per una funzione reale $\psi$ di classe $C^1$, con la conclusione $\lVert \varphi(1) - \varphi(0) \rVert \le \psi(1) - \psi(0)$.
3. Deduci che $(x_k)$ converge a uno zero di $f$ in $\bar B(x_0, t^*)$.
4. Per $h = \frac12$ mostra che la convergenza di $t_k$ è solo lineare, con $t^* - t_k = 2^{-k} t^*$.
:::
