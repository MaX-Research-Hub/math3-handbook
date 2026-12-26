---
title: Esercizi
source: content/N7-functional-analysis/12-schwartz-distributions/exercises.md
source_hash: "ae157096"
translator: agent
reviewed_by: ""
---

::: exercise exr:lcvx-seminorm-examples {level=1}
Quali di queste funzioni sono seminorme su $C^1[0, 1]$? Quali seminorme sono norme?

1. $|f(0)| + |f'(0)|$.
2. $\sup |f'|$.
3. $|f(0)|^2$.
4. $\big| \int_0^1 f(x) \, dx \big|$.
:::

::: exercise exr:lcvx-jump {level=1}
Siano $a_1 < \dots < a_k$, con $a_0 = -\infty$ e $a_{k+1} = \infty$. Sia $g$ una funzione su $\mathbb{R}$ la cui restrizione a ogni intervallo aperto $(a_i, a_{i+1})$ si prolunga a una funzione di classe $C^1$ sulla sua chiusura (una semiretta chiusa per il primo e per l'ultimo intervallo). Sia $\{ g' \}$ la derivata punto per punto, definita per $x \ne a_i$. Dimostra che
$$ g' = \{ g' \} + \sum_{i = 1}^k \big( g(a_i +) - g(a_i -) \big) \, \delta_{a_i} . $$
Calcola la derivata di $g(x) = (x + 1) \, \mathbf{1}_{[0, 1]}(x)$.
:::

::: exercise exr:lcvx-max {level=1}
Calcola la derivata prima, seconda e terza di $\max(x, 0)$ su $\mathbb{R}$ come distribuzioni.
:::

::: exercise exr:lcvx-delta-support {level=1}
1. Trova i supporti di $\delta_a$, di $\delta'$ e di $H$.
2. Dimostra che $x \delta' = - \delta$. Quindi una funzione liscia $a$ che si annulla sul supporto di $u$ non dà per forza $a u = 0$.
:::

::: exercise exr:lcvx-pv-derivative {level=2}
Dimostra che per ogni funzione test $\varphi$ su $\mathbb{R}$,
$$ \Big\langle \Big( \operatorname{pv} \frac1x \Big)' , \varphi \Big\rangle = - \lim_{\varepsilon \to 0} \Big( \int_{|x| \ge \varepsilon} \frac{\varphi(x)}{x^2} \, dx - \frac{2 \varphi(0)}{\varepsilon} \Big) = - \int_0^\infty \frac{\varphi(x) + \varphi(-x) - 2 \varphi(0)}{x^2} \, dx . $$
:::

::: exercise exr:lcvx-x-pv {level=2}
Dimostra che $x \operatorname{pv} \frac1x = 1$. Dimostra che $u = \operatorname{pv} \frac1x + c \, \delta$ è un'altra soluzione di $x u = 1$, per ogni costante $c$.
:::

::: exercise exr:lcvx-delta-prime-order {level=2}
Dimostra che $\delta'$ ha ordine esattamente $1$.
:::

::: exercise exr:lcvx-approx-identity {level=2}
1. Sia $g \in L^1(\mathbb{R})$ con $\int g = 1$, e sia $g_\varepsilon(x) = g(x/\varepsilon)/\varepsilon$. Dimostra che $g_\varepsilon \to \delta$ per $\varepsilon \to 0$. Deduci il limite delle gaussiane della @fig:lcvx-delta.
2. Dimostra che $n^2 \big( \mathbf{1}_{[-1/n, 0]} - \mathbf{1}_{[0, 1/n]} \big) \to \delta'$.
:::

::: exercise exr:lcvx-smooth-no-norm {level=2}
Dimostra che nessuna norma su $C^\infty[0, 1]$ induce la topologia delle norme $q_k$ della Sezione 12.1.
:::

::: exercise exr:lcvx-constant {level=2}
Sia $u \in \mathcal{D}'(\mathbb{R})$ con $u' = 0$. Dimostra che $u$ è una funzione costante. Suggerimento: fissa una funzione test $\theta$ con $\int \theta = 1$, e dimostra che una funzione test con integrale $0$ è la derivata di una funzione test.
:::

::: exercise exr:lcvx-smooth-complete {level=3}
Dimostra che $C^\infty[0, 1]$ con le norme $q_k$ è completo, quindi è uno spazio di Fréchet.
:::

::: exercise exr:lcvx-density-c1 {level=3}
Sia $C^1_0(\mathbb{R})$ lo spazio delle funzioni $g$ di classe $C^1$ tali che $g(x) \to 0$ e $g'(x) \to 0$ per $|x| \to \infty$, con la norma $\sup |g| + \sup |g'|$. Dimostra che $C_c^\infty(\mathbb{R})$ è denso in $C^1_0(\mathbb{R})$.
:::

::: exercise exr:lcvx-heat {level=3}
Su $\mathbb{R}^2$ con punti $(t, x)$, sia $E(t, x) = H(t) \, (4 \pi t)^{-1/2} e^{-x^2/(4 t)}$. Dimostra che $E$ è localmente integrabile e che $(\partial_t - \partial_x^2) E = \delta$.
:::

::: exercise exr:lcvx-x-power {level=3}
Sia $k \ge 1$. Dimostra che $u \in \mathcal{D}'(\mathbb{R})$ soddisfa $x^k u = 0$ esattamente quando $u = \sum_{j < k} c_j \, \delta^{(j)}$ per alcune costanti $c_j$.
:::

::: exercise exr:lcvx-schwartz1950 {level=4 source=schwartz1950}
Sia $u \in \mathcal{D}'(\mathbb{R})$, e sia $I$ un intervallo aperto limitato. Dimostra che esistono una funzione continua $G$ su $\mathbb{R}$ e un intero $N$ tali che $u = G^{(N)}$ su $I$, cioè $\langle u, \varphi \rangle = (-1)^N \int G \varphi^{(N)} \, dx$ per ogni $\varphi$ con supporto in $I$. Suggerimento: maggiora $p_m(\varphi)$ con $\int |\varphi^{(m+1)}|$, e usa il teorema di Hahn-Banach e il duale di $L^1$.
:::

::: exercise exr:lcvx-malgrange1956 {level=4 source=malgrange1956}
Sia $P(z) = z^k + a_{k-1} z^{k-1} + \dots + a_0$ con $a_j$ complessi, e sia $D = d/dx$.

1. Per $\lambda \in \mathbb{C}$, dimostra che $(D - \lambda)(H e^{\lambda x}) = \delta$.
2. Sia $y$ soluzione di $P(D) y = 0$ con $y(0) = \dots = y^{(k-2)}(0) = 0$ e $y^{(k-1)}(0) = 1$. Dimostra che $P(D)(H y) = \delta$.
3. Se $P$ ha radici distinte $\lambda_1, \dots, \lambda_k$, dimostra che $y = \sum_j e^{\lambda_j x} / P'(\lambda_j)$.
4. Trova una soluzione fondamentale di $D^2 + 1$.
:::

::: exercise exr:lcvx-rates {level=2 compute=true}
Sia $\psi$ la funzione a campana su $\mathbb{R}$, $a_n = n \int_0^{1/n} \psi(x) \, dx$, e $b_n = \int x \psi(x) \sin(n x) \, dx$.

1. Calcola $a_n - 1/e$ per $n = 10$, $100$ e $1000$. Dimostra che $n^2 (a_n - 1/e)$ è vicino a una costante, trova la costante dalla formula di Taylor, e trova la pendenza di $\log |a_n - 1/e|$ rispetto a $\log n$.
2. Perché si usa $x \psi(x)$ in $b_n$ e non $\psi$? Calcola $b_n$ per $n = 20, 40, \dots, 640$, e i numeri $k_n = \log_2 |b_n / b_{2n}|$. Spiega perché i $k_n$ per $n = 20 \cdot 2^i$, $i \ge 0$, non sono limitati.
:::

::: exercise exr:lcvx-lean {level=1 lean=true}
In Lean con Mathlib, sia `p : Seminorm ℝ E` su uno spazio vettoriale reale `E`. Dimostra `p (x + y) ≤ p x + p y` con `map_add_le_add p x y`, e dimostra `p 0 = 0`.
:::
