---
title: Il teorema di Mercer
source: content/N7-functional-analysis/10-compact-spectral-theorem/06-cst-mercer.md
source_hash: "350c240a"
translator: agent
reviewed_by: ""
---

Per $K$ la serie @eq:cst-kernel-expansion diventa
$$ \min(x, y) - x y = \sum_{n=1}^{\infty} \frac{2 \sin(n \pi x) \sin(n \pi y)}{n^2 \pi^2} . $$
Sulla diagonale $y = x$ il primo membro è $x (1 - x)$, con integrale $\frac16$, e il secondo membro ha integrale $\sum_n 1/(n^2 \pi^2)$. Se i due membri coincidessero sulla diagonale, avresti $\sum_n 1/n^2 = \pi^2/6$. Ma l'@eq:cst-kernel-expansion vale in $L^2([0, 1]^2)$, e la diagonale ha misura $0$. La @fig:cst-mercer mostra che lì le somme parziali tendono davvero a $x (1 - x)$, e il teorema di Mercer lo dimostra.

::: figure fig:cst-mercer {fig=n7-cst-mercer width=0.6}
Le somme parziali $\sum_{n \le N} 2 \sin^2(n \pi x)/(n^2 \pi^2)$ su $[0, 1]$ per $N = 1, 2, 4, 8$ (linee sottili), sotto la funzione $x (1 - x)$ (linea spessa). Ogni termine aggiunto è $\ge 0$, quindi le somme parziali crescono con $N$. Per $N = 8$ la distanza è circa $0.016$.
:::

## Nuclei positivi

In questa sezione $[a, b]$ è un intervallo compatto e un nucleo è una funzione continua su $[a, b]^2$.

::: definition def:cst-positive-kernel (Nucleo di Mercer)
Una funzione continua $k$ su $[a, b]^2$ è un **nucleo di Mercer** se $k(y, x) = \overline{k(x, y)}$ per ogni $x, y$, e se per ogni scelta di punti $x_1, \dots, x_m \in [a, b]$ e numeri $c_1, \dots, c_m \in \mathbb{K}$
$$ \sum_{i, j = 1}^{m} \overline{c_i} \, k(x_i, x_j) \, c_j \ge 0 . $$
:::

::: lean def:cst-positive-kernel
:::

Quindi ogni matrice $(k(x_i, x_j))$ è semidefinita positiva, e $k(x, x) \ge 0$. Per il @thm:cst-hilbert-schmidt-kernel su $[a, b]$, $T_k$ è compatto, e la simmetria di $k$ lo rende autoaggiunto.

La condizione rende $T_k$ positivo. Per $f$ continua, $\langle f, T_k f \rangle$ è il limite delle somme di Riemann $h^2 \sum_{i, j} \overline{f(x_i)} k(x_i, x_j) f(x_j) \ge 0$ sui punti medi $x_i$ di $m$ pezzi di lunghezza $h$. Le funzioni continue sono dense in $L^2[a, b]$, quindi $\langle f, T_k f \rangle \ge 0$ per ogni $f$. L'@exr:cst-mercer-positive dimostra il viceversa.

Le autofunzioni sono continue. Per $f \in L^2[a, b]$, la disuguaglianza di Cauchy-Schwarz dà $|T_k f(x) - T_k f(x')| \le \sup_y |k(x, y) - k(x', y)| \, \sqrt{b - a} \, \lVert f \rVert$, quindi $e_n = T_k e_n / \mu_n$ ha un rappresentante continuo, e useremo sempre questo.

Un nucleo della forma $k(x, y) = \int_0^1 \overline{g_x(t)} g_y(t) \, dt$, dove $x \mapsto g_x$ è continua da $[a, b]$ in $L^2[0, 1]$, è un nucleo di Mercer, poiché la somma nella definizione è $\lVert \sum_j c_j g_{x_j} \rVert^2$. I due nuclei di questa sezione hanno questa forma:
$$ \min(x, y) = \int_0^1 \mathbb{1}_{[0, x]} \mathbb{1}_{[0, y]} \, dt , \qquad \min(x, y) - x y = \int_0^1 \big( \mathbb{1}_{[0, x]} - x \big) \big( \mathbb{1}_{[0, y]} - y \big) \, dt . $$ {#eq:cst-gram-kernels}

## Il teorema di Mercer

::: theorem thm:cst-mercer (Teorema di Mercer) {lean="none: Mathlib has no theorem of Mercer and no expansion of a continuous kernel in eigenfunctions"}
Sia $k$ un nucleo di Mercer su $[a, b]^2$, e siano $\mu_n$ ed $e_n$ gli autovalori e le autofunzioni continue di $T_k$, come nel @thm:cst-spectral. Allora
$$ k(x, y) = \sum_n \mu_n \, e_n(x) \, \overline{e_n(y)} , $$ {#eq:cst-mercer}
e la serie converge assolutamente e uniformemente su $[a, b]^2$. In particolare,
$$ \sum_n \mu_n = \int_a^b k(x, x) \, dx . $$ {#eq:cst-trace}
:::

Questo è il **teorema di Mercer**, e l'@exr:cst-mercer-proof dà la dimostrazione con il teorema di Dini (@prop:nsp-dini).

Per una matrice, la somma degli autovalori e la somma degli elementi diagonali sono tutte e due la [[trace|traccia]].

::: proposition prop:cst-basel (La somma di $1/n^2$)
$$ \sum_{n=1}^{\infty} \frac{1}{n^2} = \frac{\pi^2}{6} . $$
:::

::: proof
Il nucleo $\min(x, y) - x y$ di $K$ è un nucleo di Mercer per l'@eq:cst-gram-kernels. I suoi autovalori sono $1/(n^2 \pi^2)$, e $k(x, x) = x (1 - x)$. Per l'@eq:cst-trace, $\sum_n 1/(n^2 \pi^2) = \int_0^1 x (1 - x) \, dx = \frac16$.
:::

::: lean prop:cst-basel
:::

## Il nucleo $\min(x, y)$

Il nucleo $\min(x, y)$ è la covarianza del moto browniano. La @fig:cst-min-kernel lo mostra come funzione di $x$, insieme alle prime autofunzioni.

::: figure fig:cst-min-kernel {fig=n7-cst-min-kernel width=0.95}
A sinistra: il nucleo $\min(x, y)$ come funzione di $x \in [0, 1]$ per $y = 0.25, 0.5, 0.75, 1$. A destra: le autofunzioni $\sqrt2 \sin((n - \frac12) \pi x)$ per $n = 1, 2, 3$.
:::

::: proposition prop:cst-min-kernel (Il nucleo $\min(x, y)$) {lean="none: Mathlib does not have the complete system of sines with half-integer frequencies on an interval"}
L'operatore integrale su $L^2[0, 1]$ con nucleo $\min(x, y)$ è $V V^*$. I suoi autovalori sono $1/((n - \frac12)^2 \pi^2)$, $n \ge 1$, con le autofunzioni $\sqrt2 \sin((n - \frac12) \pi x)$, e
$$ \min(x, y) = \sum_{n=1}^{\infty} \frac{2 \sin((n - \frac12) \pi x) \sin((n - \frac12) \pi y)}{(n - \frac12)^2 \pi^2} $$
uniformemente su $[0, 1]^2$. La sua traccia è $\frac12$.
:::

::: proof
Per il teorema di Fubini, $V V^* f(x) = \int_0^x \int_t^1 f(y) \, dy \, dt = \int_0^1 \min(x, y) f(y) \, dy$, poiché per $y$ fissato la variabile $t$ varia su $[0, \min(x, y)]$. Applica il @thm:cst-schmidt a $V$, con le autofunzioni $e_n = \sqrt2 \cos((n - \frac12) \pi x)$ di $V^* V$ e $s_n = 1/((n - \frac12) \pi)$ della @prop:cst-volterra-norm. Allora $\tilde e_n = V e_n / s_n = \sqrt2 \sin((n - \frac12) \pi x)$. Passando agli aggiunti nell'@eq:cst-schmidt ottieni $V^* y = \sum_n s_n \langle \tilde e_n, y \rangle e_n$, quindi
$$ V V^* y = \sum_n s_n^2 \, \langle \tilde e_n, y \rangle \, \tilde e_n . $$
Questo è lo sviluppo @eq:cst-expansion di $V V^*$, e le $\tilde e_n$ ne sono le autofunzioni con autovalori $s_n^2$. Il nucleo $\min(x, y)$ è un nucleo di Mercer per l'@eq:cst-gram-kernels, quindi il @thm:cst-mercer dà lo sviluppo uniforme, e l'@eq:cst-trace dà la traccia $\int_0^1 x \, dx = \frac12$.
:::

Gli autovalori di $V^* V$ e $V V^*$ coincidono, ma le loro autofunzioni sono diverse: coseni per $V^* V$, seni per $V V^*$.

## Operatori di classe traccia

::: definition def:cst-trace-class (Operatore di classe traccia)
Un operatore compatto $T \colon H_1 \to H_2$ tra spazi di Hilbert è un **operatore di classe traccia** se $\sum_n s_n(T) < \infty$. Se $T \in B(H)$ è positivo e di classe traccia, la sua traccia è $\operatorname{tr} T = \sum_n \mu_n$.
:::

::: lean def:cst-trace-class
:::

Tra spazi separabili, un operatore di classe traccia è un operatore di Hilbert-Schmidt, poiché $\sum_n s_n^2 \le s_1 \sum_n s_n$. Per il @thm:cst-mercer ogni nucleo di Mercer determina un operatore di classe traccia, la cui traccia è l'integrale della diagonale, come per esempio $\operatorname{tr} K = \frac16$.

::: check chk:cst-mercer
1. Il nucleo $k(x, y) = x - y$ è un nucleo di Mercer su $[0, 1]^2$? E $k(x, y) = x y$?
2. Usa l'@eq:cst-trace per trovare la traccia dell'operatore integrale con nucleo $e^{x + y}$ su $[0, 1]^2$, e trova il suo unico autovalore non nullo.
3. $V$ è un operatore di classe traccia?
:::
