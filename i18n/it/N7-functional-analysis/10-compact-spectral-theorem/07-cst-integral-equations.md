---
title: Equazioni integrali e legge di Weyl
source: content/N7-functional-analysis/10-compact-spectral-theorem/07-cst-integral-equations.md
source_hash: "d1f61e34"
translator: agent
reviewed_by: ""
---

Il Capitolo 9 ha risolto $f - \lambda T f = g$ per $T$ compatto con l'alternativa di Fredholm, senza una formula per $f$. Per $T$ autoaggiunto le autofunzioni danno la formula.

## Il teorema di Hilbert-Schmidt

::: theorem thm:cst-hilbert-schmidt-solution (Il teorema di Hilbert-Schmidt) {lean="none: Mathlib has no integral operators with a kernel on L2 and no uniform expansion of their values in eigenfunctions"}
Sia $k$ continua su $[a, b]^2$ con $k(y, x) = \overline{k(x, y)}$, sia $T = T_k$ su $L^2[a, b]$ e siano $\mu_n$ ed $e_n$ come nel @thm:cst-spectral, con $e_n$ continue.

1. Per ogni $f \in L^2[a, b]$ la serie $T f = \sum_n \mu_n \langle e_n, f \rangle e_n$ converge assolutamente e uniformemente su $[a, b]$.
2. Sia $\lambda \in \mathbb{C}$ con $\lambda \mu_n \ne 1$ per ogni $n$. Allora per ogni $g \in L^2[a, b]$ l'equazione $f - \lambda T f = g$ ha una e una sola soluzione,
$$ f = g + \lambda \sum_n \frac{\mu_n}{1 - \lambda \mu_n} \, \langle e_n, g \rangle \, e_n . $$ {#eq:cst-solution}
3. Se $\lambda \mu_n = 1$ per qualche $n$, allora l'equazione ha soluzione esattamente quando $\langle e_n, g \rangle = 0$ per ogni $n$ di questo tipo. In questo caso le soluzioni sono date dall'@eq:cst-solution, con i termini di questi $n$ sostituiti da multipli arbitrari di $e_n$.
:::

::: proof
Per la parte 1 sia $M = \max |k|$, fissa $x$ e poni $k_x(y) = \overline{k(x, y)}$. Allora $\langle e_n, k_x \rangle = \overline{T e_n(x)} = \mu_n \overline{e_n(x)}$, e la disuguaglianza di Bessel dà $\sum_n \mu_n^2 |e_n(x)|^2 \le \lVert k_x \rVert^2 \le M^2 (b - a)$. Per la disuguaglianza di Cauchy-Schwarz,
$$ \sum_{n > N} |\mu_n \langle e_n, f \rangle e_n(x)| \le M \sqrt{b - a} \, \Big( \sum_{n > N} |\langle e_n, f \rangle|^2 \Big)^{1/2} , $$
che tende a $0$ uniformemente in $x$. Il limite uniforme è continuo e coincide con $T f$ in $L^2$ per l'@eq:cst-expansion. Sono tutti e due continui, quindi coincidono in ogni punto.

Per le parti 2 e 3, scrivi $g = \sum_n \langle e_n, g \rangle e_n + g_0$ con $g_0 \in \ker T$, per la parte 3 del @thm:cst-spectral, e allo stesso modo per $f$. Poiché $T e_n = \mu_n e_n$ e $T f_0 = 0$, l'equazione $f - \lambda T f = g$ vale esattamente quando $f_0 = g_0$ e
$$ (1 - \lambda \mu_n) \langle e_n, f \rangle = \langle e_n, g \rangle \quad \text{per ogni } n . $$
Se nessun fattore $1 - \lambda \mu_n$ è $0$, questo determina ogni $\langle e_n, f \rangle$. I numeri $1/(1 - \lambda \mu_n)$ tendono a $1$, quindi sono limitati, e la serie per $f$ converge. Allora $1/(1 - \lambda \mu_n) = 1 + \lambda \mu_n / (1 - \lambda \mu_n)$ dà l'@eq:cst-solution. Se $1 - \lambda \mu_n = 0$, l'equazione relativa a questo $n$ richiede $\langle e_n, g \rangle = 0$ e lascia libero $\langle e_n, f \rangle$.
:::

Questo è il **teorema di Hilbert-Schmidt**. È l'alternativa di Fredholm del Capitolo 9 (@thm:fred-alternative) scritta con gli autovalori. Se $1/\lambda$ è un autovalore, allora $g$ deve essere ortogonale al suo autospazio, come nella @prop:fred-solvability. Per la parte 1, $f - g = \lambda T f$ è continua.

Per $K$ e $g(x) = x$ la soluzione ha una forma chiusa. Se $f - \lambda K f = x$, allora $f = x + \lambda K f$ è continua, quindi $-f'' = \lambda f$ con $f(0) = 0$ e $f(1) = 1$. Dunque $f = \sin(\sqrt\lambda \, x)/\sin\sqrt\lambda$ quando $\sin\sqrt\lambda \ne 0$. D'altra parte, $\langle e_n, x \rangle = \sqrt2 (-1)^{n+1}/(n \pi)$, e l'@eq:cst-solution dà
$$ \frac{\sin(\sqrt\lambda \, x)}{\sin\sqrt\lambda} = x + \sum_{n=1}^{\infty} \frac{2 \lambda (-1)^{n+1} \sin(n \pi x)}{n \pi (n^2 \pi^2 - \lambda)} . $$
Per $\lambda = n^2 \pi^2$ il coefficiente $\langle e_n, x \rangle$ non è $0$, quindi non c'è soluzione, e infatti qui $\sin\sqrt\lambda = 0$.

## La legge di Weyl per la corda

Sia $N(t)$ il numero dei $\lambda \le t$ per cui $-u'' = \lambda u$, $u(0) = u(1) = 0$ ha una soluzione $u \ne 0$. Per la @prop:cst-string, $N(t)$ è il numero degli autovalori $\mu_n$ di $K$ con $\mu_n \ge 1/t$.

::: proposition prop:cst-weyl-string (Legge di Weyl per la corda)
Per $t \ge 0$, $N(t) = \lfloor \sqrt{t} / \pi \rfloor$. In particolare $N(t) / \sqrt{t} \to 1/\pi$ per $t \to \infty$.
:::

::: proof
Gli autovalori sono $n^2 \pi^2$ per $n \ge 1$, e $n^2 \pi^2 \le t$ esattamente quando $n \le \sqrt{t}/\pi$. Allora $\sqrt t/\pi - 1 < N(t) \le \sqrt t/\pi$.
:::

::: lean prop:cst-weyl-string
:::

La @fig:cst-weyl mostra la funzione di conteggio come una scala sotto la retta $\sqrt t/\pi$.

::: figure fig:cst-weyl {fig=n7-cst-weyl width=0.6}
La funzione di conteggio $N(t)$ degli autovalori della corda per $0 \le t \le 400$ (scala), con un gradino a ogni $n^2 \pi^2$, e la curva $\sqrt{t}/\pi$ (tratteggiata). La scala resta sempre meno di $1$ sotto la curva.
:::

Weyl dimostrò la stessa legge per una membrana. Sia $\Omega$ un dominio limitato del piano con area $|\Omega|$ e sia $N(t)$ il numero di autovalori $\lambda \le t$ di $-\Delta u = \lambda u$ con $u = 0$ sul bordo. Allora
$$ N(t) \sim \frac{|\Omega|}{4 \pi} \, t \quad \text{per } t \to \infty . $$ {#eq:cst-weyl}
Enunciamo la legge senza dimostrazione [@weyl1912]. Weyl confrontò $\Omega$ con unioni di piccoli quadrati, usando il principio min-max, e l'@exr:cst-weyl-square verifica la legge su un quadrato.

::: check chk:cst-integral-equations
1. Per quali $\lambda$ l'equazione $f - \lambda K f = \sin(2 \pi x)$ ha soluzione? Trovala.
2. Trova $N(100)$ per la corda.
3. Nell'@eq:cst-solution, che cosa succede alla soluzione al crescere di $\lambda$ verso $\pi^2$, per $g(x) = x$?
:::
