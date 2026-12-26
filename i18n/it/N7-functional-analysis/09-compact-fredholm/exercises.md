---
title: Esercizi
source: content/N7-functional-analysis/09-compact-fredholm/exercises.md
source_hash: "3ff8eaa7"
translator: agent
reviewed_by: ""
---

::: exercise exr:fred-degenerate-rank {level=1}
Siano $a_1, \dots, a_m, b_1, \dots, b_m$ continue su $[0, 1]$ e sia $T$ l'operatore integrale su $L^2[0, 1]$ con nucleo $\sum_{i=1}^m a_i(x) b_i(y)$.

1. Dimostra che l'immagine di $T$ è contenuta nello spazio generato da $a_1, \dots, a_m$, con uguaglianza se $b_1, \dots, b_m$ sono linearmente indipendenti.
2. Trova il rango dell'operatore integrale con nucleo $(x + y)^2$.
3. Dimostra che l'immagine di $K$ ha dimensione infinita.
:::

::: exercise exr:fred-diagonal {level=1}
Sia $d = (d_n)$ una successione limitata e sia $T_d x = (d_1 x_1, d_2 x_2, \ldots)$ su $\ell^p$ con $1 \le p < \infty$, oppure su $c_0$. Dimostra che $T_d$ è compatto esattamente quando $d_n \to 0$.
:::

::: exercise exr:fred-distance-compact {level=1}
1. Dimostra che $\lVert S - T \rVert \ge 1$ per ogni $T \in B(\ell^2)$ compatto. Usa la @prop:fred-weak-to-norm.
2. Sia $u_n = \sqrt{n} \, \mathbf{1}_{[1 - 1/n, 1]}$ in $L^2[0, 1]$. Dimostra che $u_n \rightharpoonup 0$ e che $\lVert M u_n \rVert \to 1$. Deduci che $\lVert M - T \rVert \ge 1$ per ogni operatore compatto $T$ su $L^2[0, 1]$.
:::

::: exercise exr:fred-sum-kernel {level=2}
Prendi scalari reali e sia $T$ l'operatore integrale su $C[0, 1]$ con nucleo $x + y$.

1. Risolvi $f - \lambda T f = 1$. Per quali $\lambda$ non esiste soluzione o ce n'è più di una?
2. Sia $\lambda_0 = 4 \sqrt3 - 6$. Trova il nucleo di $I - \lambda_0 T$. Per quali $a, b \in \mathbb{R}$ l'equazione $f - \lambda_0 T f = a + b x$ ha soluzione?
:::

::: exercise exr:fred-shift-powers {level=2}
Su $\ell^2$:

1. Dimostra che $\operatorname{ind} S^k = -k$ e $\operatorname{ind} (S^*)^k = k$.
2. Dimostra che $S^j (S^*)^k$ è un operatore di Fredholm per $j, k \ge 0$ e trova il suo indice. Trova il suo nucleo quando $j = k$.
3. Dimostra che $S^k + T$ non è invertibile per $k \ge 1$ e per ogni operatore compatto $T$.
:::

::: exercise exr:fred-ideal-hilbert {level=2}
Sia $H$ uno spazio di Hilbert, con l'aggiunto $T^*$ della @def:sptr-hilbert-adjoint.

1. Dimostra che $T \in B(H)$ è compatto esattamente quando $T^* T$ è compatto. Usa $\lVert T x \rVert^2 = \langle x, T^* T x \rangle$.
2. Sia $\mathcal{J} \ne \{0\}$ un ideale bilatero di $B(\ell^2)$. Dimostra che $\mathcal{J}$ contiene ogni operatore $x \mapsto \langle u, x \rangle v$ e quindi ogni operatore di rango finito.
3. Deduci che ogni ideale bilatero chiuso $\mathcal{J} \ne \{0\}$ di $B(\ell^2)$ contiene tutti gli operatori compatti.
:::

::: exercise exr:fred-rank-two-spectrum {level=2}
Prendi scalari complessi. Sia $T$ l'operatore integrale su $L^2[0, 1]$ con nucleo $\sum_{i=1}^m a_i(x) b_i(y)$, con $a_i, b_i$ continue e $a_1, \dots, a_m$ linearmente indipendenti. Sia $B_{ij} = \int_0^1 b_i a_j$, come nella Sezione 9.1.

1. Dimostra che $z \ne 0$ è un autovalore di $T$ esattamente quando è un autovalore della matrice $B$, con la stessa dimensione degli autospazi.
2. La parte 1 vale su $[0, 2\pi]$, con gli integrali su $[0, 2\pi]$. Trova lo spettro dell'operatore integrale con nucleo $\cos(x - y)$ su $L^2[0, 2\pi]$ e gli autospazi.
:::

::: exercise exr:fred-power-compact {level=3}
Sia $X$ uno spazio di Banach complesso e sia $T \in B(X)$ con $T^m$ compatto per qualche $m \ge 1$. Sia $z \ne 0$.

1. Trova un operatore $Q$, polinomio in $T$, tale che $z^m - T^m = (z - T) Q = Q (z - T)$.
2. Dimostra che $z - T$ è un operatore di Fredholm di indice $0$. Usa la @prop:fred-open lungo il cammino $z - t T$, $0 \le t \le 1$.
3. Deduci che $z - T$ è iniettivo esattamente quando è suriettivo, e che $\sigma(T)$ è numerabile con $0$ come unico possibile punto di accumulazione.
4. Su $\ell^2 \times \ell^2$ sia $T(x, y) = (y, 0)$. Dimostra che $T$ non è compatto, $T^2 = 0$ e $\sigma(T) = \{0\}$.
:::

::: exercise exr:fred-alternative-index {level=3}
Questo esercizio dimostra il @thm:fred-alternative con l'indice. Sia $T \in B(X)$ compatto.

1. Dimostra che l'immagine di $I - T$ ha codimensione finita. Usa soltanto il @thm:fred-schauder, il @thm:fred-riesz e la prima metà della dimostrazione della parte 2 della @prop:fred-solvability.
2. Deduci dalla @prop:fred-open, applicata lungo il cammino $I - t T$, che $\operatorname{ind} (I - T) = 0$.
3. Deduci la parte 1 del @thm:fred-alternative.
4. Dimostra che la codimensione dell'immagine di $I - T$ è $\dim \ker(I - T')$ e deduci la parte 2 del @thm:fred-alternative. Verifica che nessun passaggio usa il teorema.
:::

::: exercise exr:fred-schauder-weak-star {level=3}
Questo esercizio dimostra il @thm:fred-schauder con la topologia debole\*. Sia $T \in B(X, Y)$ compatto e sia $(g_n)$ una successione limitata in $Y^*$.

1. Dimostra che la chiusura $Y_0$ di $T(X)$ è separabile.
2. Dimostra che una sottosuccessione $(g_{n_k})$ converge in ogni punto di $Y_0$. Usa la @prop:wtop-sequential.
3. Dimostra che $(g_{n_k})$ converge uniformemente sulla chiusura compatta di $T(\overline{B}_X)$ e deduci che $(T' g_{n_k})$ converge in $X^*$.
4. Sia $S \in B(X, Y)$ con $S'$ compatto. Applica le parti da 1 a 3 a $S'$ e deduci che $S$ è compatto.
:::

::: exercise exr:fred-coordinate-projections {level=3}
Sia $X$ uguale a $\ell^p$ con $1 \le p < \infty$, oppure $c_0$, e sia $P_n x = (x_1, \dots, x_n, 0, \ldots)$.

1. Dimostra che $P_n y \to y$ uniformemente per $y$ in ogni insieme compatto $L \subseteq X$.
2. Deduci che ogni operatore compatto $T \in B(Z, X)$, con $Z$ uno spazio di Banach, è il limite in norma degli operatori di rango finito $P_n T$.
3. Su $\ell^1$ sia $T x = (\sum_k x_k) e_1$. Dimostra che $\lVert T - T P_n \rVert = 1$ per ogni $n$.
:::

::: exercise exr:fred-fredholm1903 {level=4 source=fredholm1903}
Fredholm costruì la sua teoria su un determinante. Sia $k$ continua su $[0, 1]^2$, a valori complessi, e poni
$$ c_n = \int_0^1 \!\! \cdots \! \int_0^1 \det \big( k(x_i, x_j) \big)_{i, j \le n} \, dx_1 \cdots dx_n , \qquad d(\lambda) = \sum_{n \ge 0} \frac{(-\lambda)^n}{n!} \, c_n , $$
con $c_0 = 1$.

1. Per il nucleo $\sum_{i=1}^m a_i(x) b_i(y)$ e la matrice $B$ della Sezione 9.1, dimostra che $c_n$ è $n!$ volte la somma dei minori principali di ordine $n$ di $B$. Deduci che $d(\lambda) = \det(I - \lambda B)$.
2. Calcola $d$ per il nucleo $1 + x y$ in due modi.
3. Sia $|k| \le \beta$. Dimostra con la disuguaglianza di Hadamard, $|\det(v_1, \dots, v_n)| \le \prod_i |v_i|$, che $|c_n| \le n^{n/2} \beta^n$. Deduci che $d$ è una funzione intera di $\lambda$ per ogni nucleo continuo.
:::

::: exercise exr:fred-riesz1918 {level=4 source=riesz1918}
Sia $X$ uno spazio di Banach e $T \in B(X)$ compatto, con le catene $N_k$ e $R_k$ della Sezione 9.4. Siano $p$ e $q$ i più piccoli interi della @prop:fred-chains.

1. Dimostra che $p = q$.
2. Dimostra che $X = N_p \oplus R_p$ e che $T$ manda $N_p$ e $R_p$ in sé.
3. Dimostra che $I - T$ manda $R_p$ su se stesso con inverso limitato, e che $(I - T)^p = 0$ su $N_p$.
4. Trova $p$, $N_p$ e $R_p$ nell'@ex:fred-chains-example.
:::

::: exercise exr:fred-nystrom-compute {level=2 compute=true}
Usa l'@alg:fred-nystrom con la formula dei trapezi per $f - \lambda A f = 1$, con $\lambda = 1$, $2$ e $2.9$ e $n = 10$, $100$ e $1000$ nodi.

1. Fai una tabella dell'errore in $x = 1$. Dimostra che si comporta come $C h^2$ e trova $C$ come funzione di $\lambda$.
2. Spiega perché l'errore per $\lambda = 2.9$ è molto maggiore di quello per $\lambda = 1$.
:::

::: exercise exr:fred-lean {level=2 lean=true}
In Lean con Mathlib, sia `X` uno spazio di Banach complesso, sia `T : X →L[ℂ] X` compatto e sia `c ≠ 0`. Dimostra che `c` è un autovalore di `T` oppure appartiene all'insieme risolvente, come nel @thm:fred-spectrum. Usa `hT.hasEigenvalue_or_mem_resolventSet hc`.
:::

::: exercise exr:fred-completely-continuous {level=3}
Un operatore $T \in B(X, Y)$ è completamente continuo se $x_n \rightharpoonup x$ implica $T x_n \to T x$ in norma.

1. Sia $X$ riflessivo. Dimostra che ogni operatore completamente continuo $T$ è compatto. Usa il @thm:wtop-reflexive-ball.
2. Dimostra che l'identità di $\ell^1$ è completamente continua e non compatta. Usa il teorema di Schur della Sezione 7.2.
:::

::: exercise exr:fred-diagonal-fredholm {level=2}
1. Con la notazione dell'@exr:fred-diagonal su $\ell^2$, dimostra che $T_d$ è un operatore di Fredholm esattamente quando solo un numero finito dei $d_n$ è $0$ e $\liminf |d_n| > 0$. Trova l'indice.
2. Dimostra che $M$ su $L^2[0, 1]$ non è un operatore di Fredholm.
:::

::: exercise exr:fred-bifurcation {level=2}
Prendi scalari reali e $\lambda \in \mathbb{R}$. Considera $u(x) = \lambda x \int_0^1 y \sin u(y) \, dy$ per $u \in C[0, 1]$.

1. Dimostra che ogni soluzione è della forma $u = a x$ con $a = \lambda \varphi(a)$, dove $\varphi(a) = \int_0^1 y \sin(a y) \, dy$.
2. Dimostra che $u = 0$ è l'unica soluzione per $|\lambda| \le 3$.
3. Dimostra che esiste una soluzione $u \ne 0$ per ogni $\lambda > 3$.
:::
