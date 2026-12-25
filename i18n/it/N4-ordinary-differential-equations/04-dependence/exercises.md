---
title: Esercizi
source: content/N4-ordinary-differential-equations/04-dependence/exercises.md
source_hash: "5e46b41c"
translator: agent
reviewed_by: ""
---

::: exercise exr:dep-gronwall-2u {level=1}
Sia $u$ continua su $[0, 1]$ con $u(t) \le 1 + \int_0^t 2u(s) \, ds$. Dimostra che $u(t) \le e^{2t}$. Trova una funzione per cui vale l'uguaglianza e una funzione $u \ge 0$ che soddisfa l'ipotesi con $u(1) = 0$.
:::

::: exercise exr:dep-variational-square {level=1}
Scrivi l'equazione variazionale di $x' = x^2$ lungo la soluzione con $x(0) = \xi$, risolvela e confronta il risultato con la derivata di $\varphi_t(\xi) = \xi/(1 - t\xi)$ rispetto a $\xi$.
:::

::: exercise exr:dep-divergence {level=1}
Calcola la divergenza di ciascun campo e stabilisci se il suo flusso conserva l'area.

1. $x' = y$, $y' = -x^3$.
2. $x' = x - xy$, $y' = -y + xy$.
3. $x' = -x + y^2$, $y' = -2y$.
:::

::: exercise exr:dep-linear-lambda {level=2}
Considera $x' = -x$, $y' = \lambda y$ con $(x, y)(0) = (\xi, \eta)$. Trova la soluzione, la sua derivata rispetto a $(\xi, \eta)$ e la sua derivata rispetto a $\lambda$. Verifica che la derivata rispetto a $\lambda$ risolve l'@eq:dep-parameter-variational.
:::

::: exercise exr:dep-initial-time {level=2}
Sia $\mathbf{f}$ di classe $C^1$ e sia $\mathbf{x}(t; t_0, \boldsymbol{\xi})$ la soluzione con $\mathbf{x}(t_0) = \boldsymbol{\xi}$. Dimostra che $\partial \mathbf{x} / \partial t_0 = -X(t)\, \mathbf{f}(t_0, \boldsymbol{\xi})$, dove $X$ risolve l'equazione variazionale con $X(t_0) = I$. Verifica la formula per $x' = tx$.
:::

::: exercise exr:dep-volume-rate {level=2}
Sia $\mathbf{f}$ di classe $C^1$ su $W$ e sia $D$ come nella @prop:dep-volume. Dimostra che $\frac{d}{dt} \operatorname{vol} \varphi_t(D) = \int_{\varphi_t(D)} \operatorname{div} \mathbf{f}$.
:::

::: exercise exr:dep-rk4-lipschitz {level=2}
Supponiamo che $\mathbf{f}$ soddisfi una condizione di Lipschitz in $\mathbf{y}$ con costante $L$. Dimostra che la funzione incremento del metodo di Runge-Kutta classico ne soddisfa una con costante $\Lambda = L\big(1 + \tfrac12 hL + \tfrac16 h^2L^2 + \tfrac1{24} h^3L^3\big)$.
:::

::: exercise exr:dep-euler-local {level=2}
Per il metodo di Eulero su $y' = y$, $y(0) = 1$, trova l'errore locale $\tau(t, h)$ esattamente. Dimostra che l'errore globale in $t = 1$ con $h = 1/N$ è $e - (1 + h)^{1/h}$ e che è approssimativamente $\tfrac12 e h$ per $h$ piccolo. Confronta con il @thm:dep-global-error.
:::

::: exercise exr:dep-heun-global {level=2}
Per il metodo di Heun su $y' = -y$, $y(0) = 1$, su $[0, 1]$: trova $\boldsymbol{\Phi}$ e $\Lambda$, dimostra che l'errore locale è al massimo $\tfrac16 h^3$ e determina la maggiorazione del @thm:dep-global-error per $h = 0.1$. Calcola l'errore effettivo in $t = 1$ per $h = 0.1$.
:::

::: exercise exr:dep-damped {level=2}
Per $x'' + cx' + kx = 0$, scritto come sistema in $(x, x')$, trova $\det D\varphi_t$. Un disco di stati iniziali di area $1$ viene trasportato dal flusso con $c = 0.5$. Qual è la sua area in $t = 4$? La risposta dipende da $k$?
:::

::: exercise exr:dep-second-variation {level=2}
Sia $f$ di classe $C^2$ su $\mathbb{R}$, sia $x(t; \xi)$ la soluzione di $x' = f(x)$, $x(0) = \xi$, e sia $X = \partial x/\partial \xi$. Dimostra che $Y = \partial^2 x/\partial \xi^2$ risolve $Y' = f'(x) Y + f''(x) X^2$ con $Y(0) = 0$. Verifica il risultato per $f(x) = x^2$ con l'@exr:dep-variational-square.
:::

::: exercise exr:dep-order-compute {level=2 compute=true}
Usa l'@alg:dep-order (la funzione `Order`) per misurare l'ordine del metodo di Runge-Kutta classico per il pendolo su $[0, 10]$ partendo da $(1, 0)$, con $n = 50, 100, 200, 400$. Poi misura l'ordine per $y' = \sqrt{t}$, $y(0) = 0$ su $[0, 1]$ e spiega il risultato.
:::

::: exercise exr:dep-lean {level=2 lean=true}
In Lean con Mathlib, dimostra che una funzione $f$ su $[0, b]$ con $\lVert f(0) \rVert \le 1$ e $\lVert f'(x) \rVert \le 2 \lVert f(x) \rVert$ soddisfa $\lVert f(x) \rVert \le e^{2x}$, a partire da `norm_le_gronwallBound_of_norm_deriv_right_le`. Poi dimostra a partire da `discrete_gronwall` che $u_{n+1} \le (1 + h) u_n + C$ con $u_0 = 0$ implica $u_n \le nCe^{nh}$.
:::

::: lean exr:dep-lean
:::

::: exercise exr:dep-gronwall-zero {level=3}
Sia $u \ge 0$ continua su $[a, b]$ con $u(t) \le \int_a^t \beta(s) u(s) \, ds$, dove $\beta \ge 0$ è continua. Dimostra che $u = 0$. Usa questo risultato per dare una dimostrazione dell'unicità delle soluzioni di $\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$ per una $\mathbf{f}$ localmente lipschitziana che non usi il principio di contrazione.
:::

::: exercise exr:dep-abel {level=3}
Siano $y_1$ e $y_2$ soluzioni di $y'' + p(t) y' + q(t) y = 0$ con $p$ e $q$ continue. Dimostra con il @lem:dep-det che il wronskiano $w = y_1 y_2' - y_1' y_2$ soddisfa $w(t) = w(t_0) \exp\big(-\int_{t_0}^t p\big)$. Deduci che $w$ non è mai $0$ oppure è sempre $0$.
:::

::: exercise exr:dep-variable-steps {level=3}
Sia dato un metodo di ordine $p$ con le costanti $C$ e $\Lambda$ del @thm:dep-global-error, usato con passi variabili $h_k = t_{k+1} - t_k \le h$ e con avvio esatto. Dimostra che $\lVert \mathbf{y}_k - \mathbf{x}(t_k) \rVert \le (C h^p / \Lambda)\big(e^{\Lambda(t_k - t_0)} - 1\big)$.
:::

::: exercise exr:dep-gronwall-paper {level=4 source=gronwall1919}
La nota di Grönwall [@gronwall1919] usa il seguente lemma. Se $z$ è continua su $[x_0, x_0 + h]$ e $0 \le z(x) \le \int_{x_0}^x \big( M z(s) + A \big) \, ds$ con costanti $M, A \ge 0$, allora $0 \le z(x) \le A h e^{Mh}$. Deduci il lemma dal @cor:dep-gronwall-affine e mostra che il corollario fornisce una stima migliore. Poi spiega come un lemma di questo tipo limita il rapporto incrementale $\big(\mathbf{x}(t; \mu + \Delta\mu) - \mathbf{x}(t; \mu)\big)/\Delta\mu$ che la nota studia.
:::

::: exercise exr:dep-order-three {level=4 source=hairer1993}
Un metodo con tre pendenze ha $c = (0, \tfrac13, \tfrac23)$, $a_{21} = \tfrac13$, $a_{31} = 0$, $a_{32} = \tfrac23$ e $b = (\tfrac14, 0, \tfrac34)$. Usando le condizioni della @prop:dep-rk4-order e [@hairer1993, Sezione II.2], dimostra che ha ordine $3$ e non ordine $4$. Poi applicalo a $y' = \lambda y$ e confronta $R(z)$ con il polinomio di Taylor di $e^z$.
:::
