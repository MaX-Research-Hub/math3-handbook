---
title: Esercizi
source: content/G8-riemannian-geometry/04-curvature/exercises.md
source_hash: "56aa4353"
translator: agent
reviewed_by: ""
---

::: exercise exr:rcur-sphere-line {level=1}
Trova la curvatura sezionale del piano con versore normale $\nu$ in $S^2 \times \mathbb{R}$. Quali valori assume?
:::

::: exercise exr:rcur-sphere-ricci {level=1}
Calcola $\operatorname{Ric}$ e $\operatorname{scal}$ di $S^n(r)$. Per quali valori di $r$ si ha $\operatorname{Ric} = g$?
:::

::: exercise exr:rcur-r-fourth {level=1}
Calcola $K$ di $dr^2 + r^4 d\theta^2$ per $r > 0$. Questa metrica si estende in modo liscio a $r = 0$?
:::

::: exercise exr:rcur-ball-scal {level=1}
Sviluppa il rapporto tra volumi $\frac{3}{2} r^{-3} (r - \sin r \cos r)$ dell'@ex:rcur-balls fino all'ordine $r^4$ e ricava da ciò la curvatura scalare di $S^3$.
:::

::: exercise exr:rcur-pair-symmetry {level=2}
Sia $R$ una forma $4$-lineare che soddisfa le proprietà 1 e 2 della @prop:rcur-symmetries. Dimostra la proprietà 3 per via algebrica. (Scrivi la proprietà 2 nelle quattro disposizioni cicliche di $X, Y, Z, W$ e somma.)
:::

::: exercise exr:rcur-einstein-three {level=2}
Dimostra che una metrica di Einstein in dimensione $3$ ha curvatura costante.
:::

::: exercise exr:rcur-product {level=2}
Sia $M = M_1 \times M_2$ con la metrica prodotto.

1. Esprimi $R$, $\operatorname{Ric}$ e $\operatorname{scal}$ di $M$ in termini di quelli dei fattori.
2. Quando $M$ è di Einstein?
3. Un prodotto di due varietà di dimensione positiva può avere $K > 0$?
:::

::: exercise exr:rcur-torus-four {level=2}
Il toro $x(s, t) = (\cos s, \sin s, \cos t, \sin t)$ è contenuto in $\mathbb{R}^4$. Calcola $\mathrm{II}$ e $\vec{H}$ e trova $K$ dall'@eq:rcur-gauss-sectional.
:::

::: exercise exr:rcur-so-three {level=2}
1. Dimostra che ogni metrica biinvariante su $SU(2)$ ha curvatura costante.
2. Calcola $K$ per la metrica $\frac{1}{2} \operatorname{tr}(A^{\mathsf{T}} B)$ su $SO(3)$. Qual è il suo volume?
:::

::: exercise exr:rcur-zero-weyl {level=3}
Sia $n \ge 4$. Dimostra che $W = 0$ per $S^n$, $\mathbb{H}^n$ e $S^1 \times S^{n-1}$, e anche per $S^2 \times \mathbb{H}^2$. Dimostra che $W \ne 0$ per $S^2 \times S^2$.
:::

::: exercise exr:rcur-motions {level=3}
I moti $w \mapsto e^{i\varphi} w + z$ di $\mathbb{C}$ formano un gruppo con coordinate $(x + iy, \varphi) = (z, \varphi)$.

1. Dimostra che $E_1 = \cos\varphi \, \partial_x + \sin\varphi \, \partial_y$, $E_2 = -\sin\varphi \, \partial_x + \cos\varphi \, \partial_y$ e $E_3 = \partial_\varphi$ sono invarianti a sinistra, e che la metrica per cui risultano ortonormali è piatta.
2. Per $c > 0$ siano $E_1, \frac{1}{c} E_2, E_3$ ortonormali. Calcola $\operatorname{Ric}$. Per quali valori di $c$ la metrica è piatta?
:::

::: exercise exr:rcur-heisenberg {level=3}
Su $\mathbb{R}^3$ prendi il prodotto $(x, y, z)(x', y', z') = (x + x', y + y', z + z' + \frac{1}{2}(xy' - yx'))$ e la metrica dell'@ex:rcur-heisenberg-discs.

1. Dimostra che la metrica è invariante a sinistra e trova un riferimento ortonormale con $[E_1, E_2] = E_3$ e tutte le altre parentesi nulle.
2. Calcola le curvature sezionali dei piani di questo riferimento e $\operatorname{Ric}$. Quali segni compaiono?
3. Dimostra che le rette $t \mapsto (at, bt, 0)$ sono geodetiche.
:::

::: exercise exr:rcur-flat-hypersurface {level=3}
Sia $n \ge 2$. Dimostra che nessuna varietà piatta compatta di dimensione $n$ è sottovarietà di $\mathbb{R}^{n+1}$ con la metrica indotta. (Considera un punto più lontano da $0$.)
:::

::: exercise exr:rcur-warped-einstein {level=3}
Sia $g = dr^2 + f(r)^2 g_N$ di dimensione $n$, con $f'' = -kf$ per una costante $k$.

1. Dimostra che $f'^2 + kf^2$ è costante e che $g$ è di Einstein se $\operatorname{Ric}_N = (n-2)(f'^2 + kf^2) \, g_N$.
2. Trova una metrica di Einstein di dimensione $5$ con $\operatorname{Ric} = 4g$ che non ha curvatura costante.
:::

::: exercise exr:rcur-milnor {level=4 source=milnor1976}
Milnor studiò la curvatura delle metriche invarianti a sinistra [@milnor1976]. Siano $e_1, e_2, e_3$ un riferimento ortonormale invariante a sinistra su un gruppo di dimensione $3$ con $[e_2, e_3] = \lambda_1 e_1$, $[e_3, e_1] = \lambda_2 e_2$, $[e_1, e_2] = \lambda_3 e_3$. Poni $\mu_i = \frac{1}{2}(\lambda_1 + \lambda_2 + \lambda_3) - \lambda_i$.

1. Dimostra che $K(e_1, e_2) = \mu_3(\mu_1 + \mu_2) - \mu_1 \mu_2$ e $\operatorname{Ric}(e_1, e_1) = 2 \mu_2 \mu_3$, insieme alle copie cicliche, e che $\operatorname{Ric}(e_i, e_j) = 0$ per $i \ne j$.
2. Dimostra che i segni dei tre numeri $\operatorname{Ric}(e_i, e_i)$ sono, a meno dell'ordine, $(+, +, +)$, $(+, -, -)$, $(+, 0, 0)$, $(-, 0, 0)$ oppure $(0, 0, 0)$.
3. Quali di questi casi si realizzano per $\lambda_1, \lambda_2, \lambda_3 > 0$, il caso di $SU(2)$?
4. Trova numeri $\lambda_i$ per i due casi rimanenti.
:::

::: exercise exr:rcur-chern {level=4 source=chern1944}
Chern dimostrò il teorema di Gauss-Bonnet in tutte le dimensioni pari con una forma sulla varietà dei versori tangenti [@chern1944]. Fai lo stesso per una superficie compatta orientata $M$. Sia $\pi \colon UM \to M$ il fibrato dei versori tangenti e sia $Je$ il vettore $e$ ruotato di $+90^\circ$.

1. Per una curva $e(t)$ in $UM$ poni $\alpha(e') = \langle D_t e, Je \rangle$. Dimostra che questa è una $1$-forma differenziale liscia su $UM$ con $d\alpha = -\pi^*(K \, dA)$ e che il suo integrale su ogni fibra vale $2\pi$.
2. Sia $X$ un campo unitario liscio su $M$ privata dei punti $p_1, \dots, p_k$. Integra $X^* \alpha$ su piccole circonferenze attorno a $p_j$ e fai tendere il raggio a $0$.
3. Deduci l'@eq:rcur-index-sum per campi lisci.
:::

::: exercise exr:rcur-schwarzschild {level=2 compute=true}
Per $m > 0$ prendi $\frac{dr^2}{1 - 2m/r} + r^2 ds^2$ per $r > 2m$, con $ds^2$ su $S^2$. Il pacchetto contiene questa metrica come `Schwarzschild`.

1. Calcola $\operatorname{Ric}$ e $\operatorname{scal}$ per $m = 1$ in dieci punti e indovina le formule.
2. Dimostale con la @prop:rcur-warped.
:::

::: exercise exr:rcur-lean {level=2 lean=true}
Dimostra l'@exr:rcur-pair-symmetry in Lean, per una funzione di quattro vettori.

```lean
example {V : Type*} (R : V → V → V → V → ℝ)
    (h₁ : ∀ x y z w, R x y z w = -R y x z w) (h₂ : ∀ x y z w, R x y z w = -R x y w z)
    (h₃ : ∀ x y z w, R x y z w + R y z x w + R z x y w = 0) (x y z w : V) :
    R x y z w = R z w x y := by
  sorry
```
:::
