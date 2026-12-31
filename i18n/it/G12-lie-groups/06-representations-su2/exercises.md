---
title: Esercizi
source: content/G12-lie-groups/06-representations-su2/exercises.md
source_hash: "99aab3e5"
translator: agent
reviewed_by: ""
---

::: exercise exr:sutw-small-products {level=1}
Scomponi $V_2 \otimes V_2$ e $V_1 \otimes V_1 \otimes V_1$ in rappresentazioni irriducibili. Verifica le dimensioni.
:::

::: exercise exr:sutw-character-value {level=1}
Calcola il carattere di $V_3$ in $d(t)$ per $t = \pi/4$, a partire dall'@eq:sutw-character e dai pesi.
:::

::: exercise exr:sutw-descend {level=1}
Quali $V_m$ danno una rappresentazione di $SO(3)$? E $V_1 \otimes V_1$ e $V_1 \otimes V_2$?
:::

::: exercise exr:sutw-trace {level=1}
Scrivi $\begin{pmatrix} 2 & 1 & 0 \\ 1 & 0 & 3 \\ 0 & 3 & 4 \end{pmatrix}$ come multiplo di $I$ più una matrice di traccia $0$. In quali $\mathcal{H}_l$ stanno le forme quadratiche delle due parti?
:::

::: exercise exr:sutw-squares {level=2}
Mostra con le applicazioni $T_r$ che $\operatorname{Sym}^2 V_m = V_{2m} \oplus V_{2m-4} \oplus \cdots$ e $\Lambda^2 V_m = V_{2m-2} \oplus V_{2m-6} \oplus \cdots$.
:::

::: exercise exr:sutw-cubic {level=2}
Scomponi $x^2y$ e $xyz$ come nell'@ex:sutw-cubic. Trova una base di $\mathcal{H}_3$ di polinomi reali tale che ogni rotazione di $90^\circ$ attorno a un asse coordinate le permuti a meno di segni.
:::

::: exercise exr:sutw-elastic-law {level=2}
Scomponi i $21$ coefficienti della legge elastica dell'@ex:sutw-elastic. Trova due forme quadratiche indipendenti sulle matrici simmetriche che tutte le rotazioni lasciano invarianti.
:::

::: exercise exr:sutw-y-turn {level=2}
Trova la matrice $D^2(r(\beta))$ dalla rotazione delle funzioni $x$, $y$, $z$ e dall'@eq:sutw-linear-functions.
:::

::: exercise exr:sutw-casimir-polynomials {level=2}
Dimostra direttamente $Cp = -l(l + 1)p$ per $p \in \mathcal{H}_l$: esprima $\sum_k Y_k^2$ agendo sui polinomi in termini di $|v|^2$, $L$ e $\mathcal{E} = x\frac{\partial}{\partial x} + y\frac{\partial}{\partial y} + z\frac{\partial}{\partial z}$.
:::

::: exercise exr:sutw-u2 {level=2}
Trova tutte le rappresentazioni irriducibili di $U(2)$ di dimensione finita.
:::

::: exercise exr:sutw-catalan {level=2}
Mostra che $\int_{SU(2)} \chi_1^{2n} \, dg = \frac{1}{n+1}\binom{2n}{n}$, un numero di Catalan. Cosa conta questo numero in $V_1^{\otimes 2n}$? Qual è la media di $(2\cos t)^{2n}$ per $t$ uniforme?
:::

::: exercise exr:sutw-so4 {level=3}
1. Mostra che $SU(2) \times SU(2)$ agisce irriducibilmente su $V_m \otimes V_n$ con $(g, h)(v \otimes w) = gv \otimes hw$, e che queste sono tutte le sue rappresentazioni irriducibili di dimensione finita.
2. Quali di esse sono rappresentazioni di $SO(4)$ (per il @thm:lcor-low-rank)? Quale è $\mathbb{C}^4$?
3. Mostra che $\Lambda^2\,\mathbb{C}^4$ è somma di due rappresentazioni irriducibili di dimensione $3$.
:::

::: exercise exr:sutw-curvature {level=3}
Un tensore di curvatura su $\mathbb{R}^3$ è una forma $R(x, y, z, w)$, lineare in ogni vettore, con $R(y, x, z, w) = -R(x, y, z, w)$, $R(z, w, x, y) = R(x, y, z, w)$ e $R(x, y, z, w) + R(y, z, x, w) + R(z, x, y, w) = 0$. Mostra che queste forme costituiscono uno spazio di dimensione $6$, che si scompone come $1 + 5$ sotto $SO(3)$.
:::

::: exercise exr:sutw-triple {level=3}
Per quali $a, b, c$ lo spazio $V_a \otimes V_b \otimes V_c$ ha un vettore invariante $v \ne 0$? Mostra che è unico a meno di un fattore e scrivilo come polinomio in $z, w, u \in \mathbb{C}^2$.
:::

::: exercise exr:sutw-hermite {level=4 source=hermite1854}
Mostra che $\operatorname{Sym}^n V_m \cong \operatorname{Sym}^m V_n$. Questa è la legge di reciprocità di Hermite.
:::

::: exercise exr:sutw-coefficients {level=4 source=racah1942}
Sia $M = a + b - 2r$ e $k = j + r - i$. Mostra che il coefficiente di $p_i \otimes p_k$ nel vettore $q_j$ dell'@alg:sutw-cg-coefficient è
$$ \frac{\sqrt{(M-j)!\,j!\,(a-i)!\,i!\,(b-k)!\,k!}}{M!\,\nu} \sum_s (-1)^s \binom rs \binom{a-r}{i-s} \binom{b-r}{j-i+s} , \qquad \nu^2 = \frac{(r!)^2(a-r)!\,(b-r)!}{M!}\binom{a+b-r+1}{r} . $$
Suggerimento: trova un'applicazione $G$-equivariante $V_M \to V_a \otimes V_b$ che mandi $\ell(z)^M$ in $(z_1w_2 - z_2w_1)^r\,\ell(z)^{a-r}\ell(w)^{b-r}$ per ogni forma lineare $\ell$.
:::

::: exercise exr:sutw-forms-table {level=2 compute=true}
Scrivi un programma che trovi le parti irriducibili delle forme di grado $d$ su $\mathbb{R}^3$ contando i pesi. Eseguiilo per $d = 1, \dots, 10$ e confronta con il @thm:sutw-harmonics.
:::

::: exercise exr:sutw-lean {level=1 lean=true}
Per $\sin t \ne 0$ i valori dei caratteri soddisfano $\chi_1\chi_m = \chi_{m+1} + \chi_{m-1}$. Dimostra questa identità tra seni in Lean. Per $m = 0$ l'ultimo termine è $0$.

```lean
import Mathlib.Analysis.SpecialFunctions.Trigonometric.Basic

open Real

example (m : ℕ) (t : ℝ) (ht : sin t ≠ 0) :
    sin (2 * t) / sin t * (sin ((m + 1) * t) / sin t) =
      sin ((m + 2) * t) / sin t + sin (m * t) / sin t := by
  sorry
```
:::

::: lean exr:sutw-lean
:::
