---
title: Esercizi
source: content/G12-lie-groups/10-compact-classification/exercises.md
source_hash: "c1d735fd"
translator: agent
reviewed_by: ""
---

::: exercise exr:ccls-su6 {level=1}
Elenca i gruppi di Lie connessi con algebra di Lie $\mathfrak{su}(6)$, con i loro centri e gruppi fondamentali.
:::

::: exercise exr:ccls-so3-u1 {level=1}
Disegna $X_*(T)$ e le coradici di $SO(3) \times U(1)$, e trova $\pi_1$.
:::

::: exercise exr:ccls-spin-centers {level=1}
Trova i centri di $\mathrm{Spin}(5)$, $\mathrm{Spin}(6)$ e $\mathrm{Spin}(7)$.
:::

::: exercise exr:ccls-octonion-product {level=1}
Calcola $(1 + e_1)(e_2 + e_4)$ con la @fig:ccls-fano, e verifica la norma.
:::

::: exercise exr:ccls-u3-dual {level=2}
Scrivi il dato radicale di $U(3)$, e dimostra che è isomorfo al suo duale. Verifica la @prop:ccls-dual-invariants per questo gruppo.
:::

::: exercise exr:ccls-psu3-dual {level=2}
Dimostra che i dati radicali di $SU(3)$ e $PSU(3) = SU(3)/Z(SU(3))$ sono duali tra loro.
:::

::: exercise exr:ccls-small {level=2}
Trova tutti i gruppi di Lie compatti connessi di dimensione al più $6$, e tutti quelli semplici di dimensione al più $8$.
:::

::: exercise exr:ccls-su2-cubed {level=2}
Trova, a meno di isomorfismo, i quozienti di $SU(2)^3$ per un sottogruppo generato da un elemento centrale.
:::

::: exercise exr:ccls-outer-sun {level=2}
Sia $n \ge 3$. Dimostra che $\operatorname{Aut}(SU(n))/\operatorname{Inn}(SU(n))$ ha ordine $2$, e che la coniugazione complessa non è interna. Che cosa cambia per $n = 2$?
:::

::: exercise exr:ccls-not-a-group {level=2}
Dimostra che gli ottonioni unitari sono chiusi rispetto al prodotto e hanno inversi, ma non formano un gruppo. Dimostra che nessun gruppo di Lie è omeomorfo a $S^7$.
:::

::: exercise exr:ccls-spin7-s7 {level=2}
Per $u \in S^6$ sia $L_u$ l'applicazione $x \mapsto ux$ su $\mathbb{O}$. Sia $H$ il gruppo generato dai prodotti $L_uL_v$. Dimostra:

1. $L_uL_wL_u^{-1} = -L_{r_uw}$, dove $r_u$ è la riflessione di $\mathbb{R}^7$ con $r_uu = -u$. Un'applicazione in $O(8)$ che commuta con tutti i $L_w$ è $\pm1$.
2. $H \cong \mathrm{Spin}(7)$, e il sottogruppo di $H$ che fissa $1$ è $G_2$. Quindi $\mathrm{Spin}(7)/G_2$ è diffeomorfo a $S^7$.
:::

::: exercise exr:ccls-trivial-center {level=2}
Dimostra che un gruppo di Lie compatto connesso con centro $\{e\}$ è un prodotto di gruppi di Lie compatti semplici.
:::

::: exercise exr:ccls-weights {level=3}
Sia $G$ compatto, connesso e semisemplice. Dimostra che $G$ è semplicemente connesso esattamente quando ogni peso dominante in $P$ è il peso massimo di una rappresentazione irriducibile di $G$.
:::

::: exercise exr:ccls-aut-group {level=3}
Sia $G$ compatto, connesso e semisemplice. Dimostra che $\operatorname{Aut}(G)$ è un gruppo di Lie compatto con un numero finito di componenti, e che la sua componente dell'identità è $G/Z(G)$. È vero per un toro?
:::

::: exercise exr:ccls-commuting {level=4 source=borel1961}
Sia $G$ compatto semplicemente connesso, e siano $x, y \in G$ che commutano. Dimostra che $Z_G(x)$ è connesso, e che un toro massimale contiene $x$ e $y$. È vero in $SO(3)$?
:::

::: exercise exr:ccls-triality {level=4 source=baez2002}
Dimostra che $\mathrm{Spin}(8)$ ha un automorfismo di ordine $3$ i cui punti fissi formano un gruppo isomorfo a $G_2$.
:::

::: exercise exr:ccls-lattices {level=2 compute=true}
Calcola $\pi_1$ e il centro per ogni reticolo tra $\mathbb{Z}\Phi$ e $P$ per i tipi $A_5$, $D_4$ e $D_5$.
:::

::: exercise exr:ccls-lean {level=2 lean=true}
Dimostra che la norma dei quaternioni è moltiplicativa. Concludi che un prodotto di due somme di quattro quadrati di interi è ancora una somma di questo tipo. Dimostra la prima parte in Lean.

```lean
import Mathlib.Algebra.Quaternion
import Mathlib.Basic.Real.Basic

open Quaternion

example (a b : ℍ[ℝ]) : normSq (a * b) = normSq a * normSq b := by
  sorry
```
:::

::: lean exr:ccls-lean
:::
