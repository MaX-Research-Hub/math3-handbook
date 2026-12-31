---
title: Esercizi
source: content/G12-lie-groups/05-haar-measure/exercises.md
source_hash: "b9e4d542"
translator: agent
reviewed_by: ""
---

::: exercise exr:lhaa-real-complex {level=1}
Trova una misura di Haar dei gruppi moltiplicativi $\mathbb{R} \setminus \{0\}$ e $\mathbb{C} \setminus \{0\}$.
:::

::: exercise exr:lhaa-other-coordinates {level=1}
Scrivi le applicazioni $ax + b$ con $a \ne 0$ nella forma $x \mapsto a(x + s)$. Trova una misura di Haar a sinistra e una a destra nelle coordinate $(a, s)$.
:::

::: exercise exr:lhaa-gl {level=1}
Dimostra per $n = 2$, con le matrici $4 \times 4$ di $x \mapsto gx$ e $x \mapsto xg$, che $|\det x|^{-2} \, dx$ è invariante da tutti e due i lati. Qual è l'esponente per $GL(n, \mathbb{C})$?
:::

::: exercise exr:lhaa-traces {level=1}
Trova le medie di $\operatorname{tr} g$ e $(\operatorname{tr} g)^2$ su $SO(3)$ dalla densità dell'angolo.
:::

::: exercise exr:lhaa-triangular {level=2}
Sia $G$ il gruppo delle matrici $n \times n$ triangolari superiori con diagonale positiva $t_1, \dots, t_n$. Trova $\Delta_G$, e una misura di Haar a sinistra e una a destra.
:::

::: exercise exr:lhaa-small-angle {level=2}
Trova la probabilità che una rotazione casuale abbia un angolo al più $t$. Dimostra che è circa $t^3/(6\pi)$ per $t$ piccolo, e spiega questo numero con l'@eq:lhaa-exp-density. Trova la mediana dell'angolo.
:::

::: exercise exr:lhaa-line-measure {level=2}
Dimostra che ogni misura di Radon invariante sull'insieme delle rette di $\mathbb{R}^2$ è un multiplo di $dp \, d\varphi$. È invariante $|p| \, dp \, d\varphi$?
:::

::: exercise exr:lhaa-perfect {level=2}
Supponi che i commutatori generino il gruppo di Lie $G$. Dimostra che $G$ è unimodulare. Dimostra la stessa cosa per un $G$ connesso con $\mathfrak{g} = [\mathfrak{g}, \mathfrak{g}]$.
:::

::: exercise exr:lhaa-unique-product {level=2}
Sia $\mathfrak{g} \ne 0$ un'algebra di Lie compatta i cui unici ideali sono $0$ e $\mathfrak{g}$. Dimostra che il prodotto scalare invariante è unico a meno di un fattore. Trova il fattore tra $-\kappa(X, Y)$ e $-\operatorname{tr}(XY)$ su $\mathfrak{su}(2)$.
:::

::: exercise exr:lhaa-su2-mass {level=2}
Trova la massa totale $2\pi^2$ di $SU(2)$, nella metrica di $S^3$, dalla @prop:lhaa-exp-density. Come si accorda con il numero $8\pi^2$ dell'@ex:lhaa-so3-exp?
:::

::: exercise exr:lhaa-first-coordinate {level=2}
Sia $u$ un versore casuale in $\mathbb{R}^n$. Trova la densità di $u_1$ per $n = 2, 3, 4$. Per quali di questi valori $u_1$ è uniforme?
:::

::: exercise exr:lhaa-fixed-point {level=3}
Sia $G$ un gruppo di Lie compatto che agisce in modo continuo su un compatto convesso non vuoto $C \subseteq \mathbb{R}^N$, tale che $g(sx + (1 - s)y) = s\,gx + (1 - s)\,gy$ per $0 \le s \le 1$. Dimostra che $G$ ha un punto fisso in $C$. Ricava di nuovo il @thm:lhaa-averaging.
:::

::: exercise exr:lhaa-spheres {level=3}
Dimostra che $S^n$ ha una struttura di gruppo di Lie solo per $n = 0, 1, 3$. Sia $n \ge 2$.

1. Dimostra che $\mathfrak{g} = [\mathfrak{g}, \mathfrak{g}]$. Suggerimento: una $1$-forma invariante a sinistra che è $0$ su tutte le parentesi è chiusa.
2. Dimostra che $\langle [X, Y], Z \rangle$, con un prodotto scalare invariante, dà una $3$-forma $\varphi \ne 0$ invariante da tutti e due i lati.
3. Dimostra che una forma invariante da tutti e due i lati è chiusa. Suggerimento: usa $g \mapsto g^{-1}$.
4. Dimostra che $\varphi$ non è esatta, e concludi.
:::

::: exercise exr:lhaa-finite-quotient {level=3}
Sia $H$ un sottogruppo chiuso unimodulare di $G$, tale che $G/H$ ammetta una misura di Radon invariante $\lambda$ con $0 < \lambda(G/H) < \infty$. Dimostra che $G$ è unimodulare. Che cosa dice questo sui sottogruppi discreti del gruppo delle applicazioni $ax + b$?
:::

::: exercise exr:lhaa-crofton {level=4 source=crofton1868}
Sia $c \colon [0, L] \to \mathbb{R}^2$ una curva di classe $C^1$ con $|c'| = 1$, e sia $n(p, \varphi)$ il numero di $s$ tali che $c(s) \in \ell(p, \varphi)$.

1. Dimostra che $\int_0^\pi\int_{\mathbb{R}} n(p, \varphi) \, dp \, d\varphi = 2L$.
2. Sia $B$ un compatto convesso con punti interni il cui bordo è una curva di questo tipo, chiusa e senza punti doppi. Dimostra che le rette che incontrano $B$ hanno misura $L$.
3. Siano $B_1 \subseteq B_2$ due insiemi così. Dimostra che $L_1 \le L_2$.
:::

::: exercise exr:lhaa-unitary-moments {level=4 source=collinssniady2006}
Sia $u$ casuale in $U(n)$ con legge $\mu_{U(n)}$. Trova le medie di questi prodotti.

1. $u_{ij}$ e $u_{ij}\overline{u_{kl}}$.
2. $|u_{11}|^4$, e $|u_{11}|^2|u_{12}|^2$ per $n \ge 2$. Suggerimento: ruota le prime due colonne di $45^\circ$.
3. $|u_{11}|^2|u_{22}|^2$ e $u_{11}u_{22}\overline{u_{12}u_{21}}$ per $n \ge 2$.
:::

::: exercise exr:lhaa-two-laws {level=2 compute=true}
Prendi 100 000 rotazioni casuali secondo ognuna delle due leggi della Sezione 5.1, e trova l'angolo medio. Poi moltiplica ogni rotazione per la rotazione $h$ di $90^\circ$ attorno all'asse verticale, e trova di nuovo l'angolo medio.
:::

::: exercise exr:lhaa-lean {level=1 lean=true}
Dimostra in Lean che $dx/x$ sui numeri positivi è invariante per la moltiplicazione per $c > 0$.

```lean
import Mathlib.MeasureTheory.Integral.IntegralEqImproper

open MeasureTheory Set

example (f : ℝ → ℝ) {c : ℝ} (hc : 0 < c) :
    ∫ x in Ioi 0, f (c * x) * x⁻¹ = ∫ x in Ioi 0, f x * x⁻¹ := by
  sorry
```
:::

::: lean exr:lhaa-lean
:::
