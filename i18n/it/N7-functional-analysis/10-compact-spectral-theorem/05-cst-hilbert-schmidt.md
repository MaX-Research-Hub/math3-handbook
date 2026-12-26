---
title: Operatori di Hilbert-Schmidt
source: content/N7-functional-analysis/10-compact-spectral-theorem/05-cst-hilbert-schmidt.md
source_hash: "4f375cf9"
translator: agent
reviewed_by: ""
---

Il Capitolo 3 ha maggiorato la norma di un operatore integrale con la norma del suo nucleo: $\lVert T_k \rVert \le \lVert k \rVert_{L^2}$ (@prop:bop-kernel-bound). Per $K$ la norma del nucleo è data da
$$ \lVert k \rVert_{L^2}^2 = \int_0^1 \!\! \int_0^1 \big( \min(x, y) - x y \big)^2 \, dy \, dx = 2 \int_0^1 \frac{x^3}{3} (1 - x)^2 \, dx = \frac{1}{90} , $$
poiché il nucleo è $y (1 - x)$ per $y \le x$. Quindi $\lVert K \rVert \le 1/\sqrt{90} = 0.10541$, mentre $\lVert K \rVert = 1/\pi^2 = 0.10132$. Questa sezione mostra che la norma del nucleo misura l'intera successione degli autovalori.

## La norma di Hilbert-Schmidt

In questa sezione $H_1$ e $H_2$ sono spazi di Hilbert separabili, quindi hanno sistemi ortonormali completi numerabili (@thm:hilb-separable).

::: definition def:cst-hilbert-schmidt (Operatore di Hilbert-Schmidt)
Sia $T \in B(H_1, H_2)$ e sia $(u_n)$ un sistema ortonormale completo numerabile di $H_1$. Allora $T$ è un **operatore di Hilbert-Schmidt** se
$$ \lVert T \rVert_{\mathrm{HS}}^2 = \sum_n \lVert T u_n \rVert^2 < \infty . $$
Il numero $\lVert T \rVert_{\mathrm{HS}} \ge 0$ è la norma di Hilbert-Schmidt di $T$.
:::

::: lean def:cst-hilbert-schmidt
:::

La somma non dipende dal sistema $(u_n)$. Sia $(v_m)$ un sistema ortonormale completo numerabile di $H_2$. Per il @thm:hilb-parseval, applicato due volte, e poiché una serie doppia a termini $\ge 0$ si può sommare in qualunque ordine,
$$ \sum_n \lVert T u_n \rVert^2 = \sum_n \sum_m |\langle v_m, T u_n \rangle|^2 = \sum_m \sum_n |\langle T^* v_m, u_n \rangle|^2 = \sum_m \lVert T^* v_m \rVert^2 . $$
Il secondo membro non dipende da $(u_n)$, e $\lVert T^* \rVert_{\mathrm{HS}} = \lVert T \rVert_{\mathrm{HS}}$.

::: proposition prop:cst-hs-compact (Gli operatori di Hilbert-Schmidt sono compatti)
Sia $T \in B(H_1, H_2)$ un operatore di Hilbert-Schmidt. Allora:

1. $\lVert T \rVert \le \lVert T \rVert_{\mathrm{HS}}$;
2. $T$ è compatto;
3. $\lVert T \rVert_{\mathrm{HS}}^2 = \sum_n s_n(T)^2$, e se $H_1 = H_2$ e $T$ è autoaggiunto, allora $\lVert T \rVert_{\mathrm{HS}}^2 = \sum_n \mu_n^2$.
:::

::: proof
Per la parte 1, sia $x = \sum_n c_n u_n$ con $c_n = \langle u_n, x \rangle$. Per continuità, $T x = \sum_n c_n T u_n$, e per la disuguaglianza di Cauchy-Schwarz per le somme, $\lVert T x \rVert \le \sum_n |c_n| \lVert T u_n \rVert \le \lVert x \rVert \, \lVert T \rVert_{\mathrm{HS}}$.

Per la parte 2, sia $P_N$ la proiezione ortogonale sullo spazio generato da $u_1, \dots, u_N$. Allora $T P_N$ ha rango finito. L'operatore $T - T P_N$ manda $u_n$ in $0$ per $n \le N$ e in $T u_n$ per $n > N$. Per la parte 1, $\lVert T - T P_N \rVert^2 \le \sum_{n > N} \lVert T u_n \rVert^2 \to 0$. Quindi $T$ è compatto per la @prop:fred-ideal.

Per la parte 3, $T$ è compatto, quindi prendi gli autovettori $e_n$ di $T^* T$ dal @thm:cst-schmidt, insieme a un sistema ortonormale completo numerabile di $\ker T$. È un sistema ortonormale completo di $H_1$. Allora $\lVert T e_n \rVert^2 = s_n^2$, e $T$ è $0$ su $\ker T$. Se $T$ è autoaggiunto, allora $s_n(T) = |\mu_n|$.
:::

::: lean prop:cst-hs-compact
:::

Viceversa, un operatore compatto $T$ con $\sum_n s_n^2 < \infty$ è un operatore di Hilbert-Schmidt, per lo stesso sistema.

## Operatori integrali a nucleo quadraticamente integrabile

::: theorem thm:cst-hilbert-schmidt-kernel (Operatori di Hilbert-Schmidt e nuclei) {lean="none: Mathlib has no integral operators with a kernel in L2 and no complete system of products in L2 of the square"}
1. Sia $k \in L^2([0, 1]^2)$. Allora l'operatore integrale $T_k$ su $L^2[0, 1]$ è un operatore di Hilbert-Schmidt, e $\lVert T_k \rVert_{\mathrm{HS}} = \lVert k \rVert_{L^2}$.
2. Ogni operatore di Hilbert-Schmidt $T$ su $L^2[0, 1]$ è $T_k$ per un unico $k \in L^2([0, 1]^2)$.
:::

::: proof
Sia $(u_n)$ una successione ortonormale completa di $L^2[0, 1]$, per esempio $\sqrt2 \sin(n \pi x)$. Sia $w_{mn}(x, y) = u_m(x) \overline{u_n(y)}$. Per il teorema di Fubini (@thm:fub-fubini), $\langle w_{mn}, w_{m'n'} \rangle = \langle u_m, u_{m'} \rangle \overline{\langle u_n, u_{n'} \rangle}$, quindi le $w_{mn}$ sono ortonormali in $L^2([0, 1]^2)$.

Sono complete. Per $f, g \in L^2[0, 1]$ il prodotto $f(x) \overline{g(y)}$ ha norma $\lVert f \rVert \lVert g \rVert$, quindi sviluppando $f$ e $g$ secondo le $u_n$ si vede che appartiene alla chiusura dello spazio generato dalle $w_{mn}$. Dunque questa chiusura contiene le indicatrici dei rettangoli e quindi le funzioni a gradini, che sono dense in $L^2([0, 1]^2)$, come nell'@ex:fred-l2-kernels.

Per la parte 1, il teorema di Fubini dà
$$ \langle u_m, T_k u_n \rangle = \int_0^1 \!\! \int_0^1 \overline{u_m(x)} \, k(x, y) \, u_n(y) \, dy \, dx = \langle w_{mn}, k \rangle . $$
Quindi per il @thm:hilb-parseval in $L^2[0, 1]$ e poi in $L^2([0, 1]^2)$,
$$ \sum_n \lVert T_k u_n \rVert^2 = \sum_n \sum_m |\langle u_m, T_k u_n \rangle|^2 = \sum_{m, n} |\langle w_{mn}, k \rangle|^2 = \lVert k \rVert_{L^2}^2 . $$

Per la parte 2, sia $c_{mn} = \langle u_m, T u_n \rangle$. Allora $\sum_{m, n} |c_{mn}|^2 = \lVert T \rVert_{\mathrm{HS}}^2 < \infty$, quindi $k = \sum_{m, n} c_{mn} w_{mn}$ converge in $L^2([0, 1]^2)$ (@lem:hilb-series). Per l'identità qui sopra, $\langle u_m, T_k u_n \rangle = c_{mn} = \langle u_m, T u_n \rangle$ per ogni $m$ e $n$. Dunque $T_k u_n = T u_n$ per ogni $n$, e $T_k = T$ per continuità. Se inoltre $T = T_{k'}$, allora $\lVert k - k' \rVert_{L^2} = \lVert T_{k - k'} \rVert_{\mathrm{HS}} = 0$.
:::

Quindi i coefficienti di $k$ nella base $w_{mn}$ sono gli elementi della matrice di $T_k$ nella base $u_n$. Se $T_k$ è autoaggiunto, allora nella base $e_n$ dei suoi autovettori, completata con $\ker T_k$, la matrice è diagonale, e
$$ k(x, y) = \sum_n \mu_n \, e_n(x) \, \overline{e_n(y)} \quad \text{in } L^2([0, 1]^2) . $$ {#eq:cst-kernel-expansion}
La Sezione 10.6 mostra quando questa serie converge uniformemente.

## La somma di $1/n^4$

Per $K$, la @prop:cst-hs-compact e il @thm:cst-hilbert-schmidt-kernel danno
$$ \sum_{n=1}^{\infty} \frac{1}{n^4 \pi^4} = \lVert K \rVert_{\mathrm{HS}}^2 = \frac{1}{90} , \qquad \text{quindi} \qquad \sum_{n=1}^{\infty} \frac{1}{n^4} = \frac{\pi^4}{90} . $$

::: check chk:cst-hilbert-schmidt
1. L'identità su $\ell^2$ è un operatore di Hilbert-Schmidt? È compatto?
2. Calcola $\lVert T \rVert_{\mathrm{HS}}$ per l'operatore integrale su $L^2[0, 1]$ con nucleo $x y$, e confrontalo con $\lVert T \rVert$.
3. Sia $T$ un operatore di Hilbert-Schmidt su $H_1$ e sia $S \in B(H_1)$. Dimostra che $S T$ è un operatore di Hilbert-Schmidt con $\lVert S T \rVert_{\mathrm{HS}} \le \lVert S \rVert \, \lVert T \rVert_{\mathrm{HS}}$.
:::
