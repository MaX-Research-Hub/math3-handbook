---
title: Esercizi
source: content/N6-measure/11-change-of-variables-rn/exercises.md
source_hash: "b3296b61"
translator: agent
reviewed_by: ""
---

::: exercise exr:cvar-three-matrices {level=1}
Trova l'area dell'immagine di $[0, 1]^2$ tramite le matrici $\begin{pmatrix} 3 & 1 \\ 1 & 2 \end{pmatrix}$, $\begin{pmatrix} 1 & 2 \\ 2 & 4 \end{pmatrix}$ e $\begin{pmatrix} 0 & 2 \\ -3 & 0 \end{pmatrix}$.
:::

::: exercise exr:cvar-image-ball {level=1}
Sia $T : \mathbb{R}^3 \to \mathbb{R}^3$ lineare con $\det T = -2$. Trova $m(T(B(0, 1)))$ e $m(T^{-1}(B(0, 1)))$.
:::

::: exercise exr:cvar-ellipsoid {level=2}
Trova il volume dell'ellissoide $\{ x^2 / a^2 + y^2 / b^2 + z^2 / c^2 \le 1 \}$ con $a, b, c > 0$.
:::

::: exercise exr:cvar-power-ball3 {level=2}
Per quali valori di $a$ la funzione $|x|^{-a}$ è integrabile sulla palla unitaria di $\mathbb{R}^3$? Trova l'integrale.
:::

::: exercise exr:cvar-normal-ratio {level=2}
Siano $X$ e $Y$ indipendenti e normali standard. Trova la densità di $X / Y$.
:::

::: exercise exr:cvar-cantor-image {level=2}
Sia $c$ la funzione di Cantor e $K$ l'insieme di Cantor (@prop:ldiff-cantor). Dimostra che $c(K) = [0, 1]$. Perché questo non contraddice il @thm:cvar-lipschitz-null?
:::

::: exercise exr:cvar-gaussian-moments {level=2}
Sia $k \in \mathbb{R}$. Dimostra che $\int_{\mathbb{R}^n} |x|^k e^{-|x|^2} \, dm(x) = \pi^{n/2} \, \Gamma(\frac{n + k}{2}) / \Gamma(\frac n2)$ quando $k > -n$, e che l'integrale è infinito quando $k \le -n$. Calcolalo per $n = 3$ e $k = -1$.
:::

::: exercise exr:cvar-lower-dimension {level=2}
Sia $k < n$ e sia $\psi : \mathbb{R}^k \to \mathbb{R}^n$ di classe $C^1$. Dimostra che $m(\psi(\mathbb{R}^k)) = 0$.
:::

::: exercise exr:cvar-compute {level=2 compute=true}
Con il pacchetto Go `jacobian`, che implementa l'@alg:cvar-image-area, calcola `ImageArea(k)` e `Quadrature(k)` per $k = 10$, $100$ e $1000$, e confrontali con $\frac{17}{3}$.
:::

::: exercise exr:cvar-lean {level=2 lean=true}
In Lean con Mathlib, dimostra che $\int f(2x) \, dx = \frac12 \int f(x) \, dx$ per $f : \mathbb{R} \to \mathbb{R}$. Poi trova l'enunciato del @thm:cvar-change-of-variables.
:::

::: exercise exr:cvar-fold {level=3}
Sia $\varphi(x, y) = (x, y^2)$ la piega dell'@ex:cvar-fold, e sia $E = [0, 1] \times [-1, 1]$. Confronta $m(\varphi(E))$ con $\int_E |\det D\varphi| \, dm$. Poi dimostra che $\int_E |\det D\varphi| \, dm = \int_{\mathbb{R}^2} N \, dm$, dove $N(u, v)$ è il numero di punti di $E$ che $\varphi$ manda in $(u, v)$.
:::

::: exercise exr:cvar-injective {level=3}
Sia $\varphi : U \to \mathbb{R}^n$ di classe $C^1$ e iniettiva su un insieme aperto $U$. Dimostra che l'@eq:cvar-cov vale per ogni $f \ge 0$ misurabile su $\varphi(U)$, anche se $\det D\varphi$ ha degli zeri.
:::

::: exercise exr:cvar-sphere-uniform {level=3}
Sia $X$ di densità $(2\pi)^{-n/2} e^{-|x|^2/2}$ su $\mathbb{R}^n$. Dimostra che $\mathbb{P}(X / |X| \in A) = \sigma(A) / \sigma(S^{n-1})$ per ogni insieme di Borel $A \subseteq S^{n-1}$, e che $|X|$ e $X / |X|$ sono indipendenti.
:::

::: exercise exr:cvar-sphere-moments {level=3}
Usa l'invarianza di $\sigma$ per rotazioni (@thm:cvar-polar) per dimostrare che $\int_{S^{n-1}} \xi_i \xi_j \, d\sigma(\xi)$ vale $0$ per $i \ne j$ e $\omega_n$ per $i = j$. Poi dimostra che $\int_{B(0, 1)} x_1^2 \, dm(x) = \frac{\omega_n}{n + 2}$, e verifica il risultato per $n = 1$ e $n = 2$.
:::

::: exercise exr:cvar-jacobi1841 {level=4 source=jacobi1841}
Jacobi studiò il determinante delle derivate parziali di $n$ funzioni di $n$ variabili. Dimostra la sua regola del prodotto $\det D(\varphi \circ \psi)(x) = \det D\varphi(\psi(x)) \det D\psi(x)$. Poi supponi nota l'@eq:cvar-cov per $n = 1$, e dimostrala con il teorema di Tonelli per un diffeomorfismo che cambia una coordinata, $\varphi(x) = (x_1, \dots, x_{n-1}, h(x))$.
:::

::: exercise exr:cvar-lax1999 {level=4 source=lax1999}
Lax dimostrò la formula per applicazioni che coincidono con l'identità fuori da un insieme limitato, con $\det$ al posto di $|\det|$. Sia $\varphi : \mathbb{R} \to \mathbb{R}$ di classe $C^1$ con $\varphi(x) = x$ per $|x| \ge R$. Dimostra che $\int f(\varphi(x)) \varphi'(x) \, dx = \int f(y) \, dy$ per ogni $f$ continua nulla fuori da un insieme limitato. Per $\varphi(x) = x - 3x(1 - x^2)^2$ su $[-1, 1]$ e $\varphi(x) = x$ altrove, trova i punti in cui $\varphi(x) = 0$ e i segni di $\varphi'$ in questi punti.
:::
