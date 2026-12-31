---
title: Esercizi
source: content/G12-lie-groups/01-lie-groups-and-algebras/exercises.md
source_hash: "fccb7ab1"
translator: agent
reviewed_by: ""
---

::: exercise exr:gliea-dims {level=1}
Trova le dimensioni di $U(2)$, $SU(4)$, $Sp(3)$ e $SO(7)$. Due di esse coincidono. I due gruppi possono essere isomorfi?
:::

::: exercise exr:gliea-plane-motions {level=1}
Dimostra che il gruppo $E(2)$ di tutte le isometrie del piano ha due componenti, e descrivile tutte e due.
:::

::: exercise exr:gliea-affine {level=1}
Nel gruppo delle applicazioni $x \mapsto ax + b$ con $a > 0$ calcola $\exp(xv_1 + yv_2)$. Poi verifica $\operatorname{Ad}(\exp X) = e^{\operatorname{ad} X}$ nella base $v_1, v_2$.
:::

::: exercise exr:gliea-centers {level=1}
Trova i centri di $U(n)$ e $SO(4)$. Per $SU(n)$ vedi l'@ex:gliea-center-sun.
:::

::: exercise exr:gliea-gl-components {level=2}
1. Dimostra che $GL(n, \mathbb{C})$ è connesso. Suggerimento: per $A \in GL(n, \mathbb{C})$, quanti zeri ha $z \mapsto \det(I + z(A - I))$?
2. Dimostra che $GL(n, \mathbb{R})$ ha due componenti.
:::

::: exercise exr:gliea-un-quotient {level=2}
Sia $F \colon SU(n) \times U(1) \to U(n)$, $F(A, z) = zA$.

1. Dimostra che $F$ è un omomorfismo suriettivo il cui nucleo è ciclico di ordine $n$.
2. Dimostra che le varietà $SU(n) \times U(1)$ e $U(n)$ sono diffeomorfe.
3. Dimostra che i gruppi non sono isomorfi per $n \ge 2$.
:::

::: exercise exr:gliea-o2-normal {level=2}
Trova infiniti sottogruppi normali discreti di $O(2)$ che non stanno nel centro.
:::

::: exercise exr:gliea-sp-intersection {level=2}
Considera $M(n, \mathbb{H})$ come sottoinsieme di $M(2n, \mathbb{C})$, come nella @prop:gliea-quaternionic. Dimostra che $Sp(n) = U(2n) \cap Sp(2n, \mathbb{C})$.
:::

::: exercise exr:gliea-heisenberg {level=2}
Calcola il centro e la rappresentazione addiunta di $\mathrm{Heis}$ dall'@eq:gliea-heisenberg. Verifica l'@eq:gliea-ad, e verifica che $\ker \operatorname{Ad}$ è il centro.
:::

::: exercise exr:gliea-ker-ad {level=2}
Dimostra che $\ker \operatorname{Ad} = SO(2)$ per $G = O(2)$, e che il centro è $\{I, -I\}$. Quale passo della dimostrazione del @cor:gliea-center non funziona?
:::

::: exercise exr:gliea-dim-two {level=2}
Per la @prop:lalg-dim-two esistono due algebre di Lie reali di dimensione 2 a meno di isomorfismo. Trova un gruppo di Lie connesso per ognuna. Per una di esse trova due che non sono isomorfi.
:::

::: exercise exr:gliea-aut-heisenberg {level=3}
Siano $x, y, z$ la base dell'algebra di Lie $\mathfrak{n}_3$ di $\mathrm{Heis}$ con $[x, y] = z$. Trova tutti i suoi automorfismi, come matrici. Dimostra che formano un gruppo di Lie di dimensione 6 con due componenti.
:::

::: exercise exr:gliea-momentum {level=3}
Sia $G = \mathbb{R}^{1,3} \rtimes O(1, 3)$ con algebra di Lie $\mathfrak{g}$, e sia $\ell$ una funzione lineare su $\mathfrak{g}$. Il gruppo agisce con $g \cdot \ell = \ell \circ \operatorname{Ad}(g^{-1})$. Poni $p_i = \ell(P_i)$. Dimostra che $p_0^2 - p_1^2 - p_2^2 - p_3^2$ è lo stesso per $\ell$ e per $g \cdot \ell$.
:::

::: exercise exr:gliea-sl2-real-forms {level=3}
Sia $\mathfrak{g}$ una forma reale di $\mathfrak{sl}(2, \mathbb{C})$. Dimostra che $\mathfrak{g}$ è isomorfa a $\mathfrak{sl}(2, \mathbb{R})$ oppure a $\mathfrak{su}(2)$. Suggerimento: se $\kappa(X, X) > 0$ per qualche $X \in \mathfrak{g}$, trova gli autovalori di $\operatorname{ad} X$.
:::

::: exercise exr:gliea-schur-commuting {level=4 source=schur1905b}
Sia $\mathcal{A}$ uno spazio di matrici complesse $n \times n$ che commutano tra loro. Dimostra che $\dim \mathcal{A} \le \lfloor n^2/4 \rfloor + 1$, e trova un'algebra con questa dimensione. Suggerimento: prendi tutte le matrici triangolari superiori. Poi usa l'induzione con il blocco senza la prima riga e colonna, e con il blocco senza l'ultima riga e colonna.
:::

::: exercise exr:gliea-bianchi {level=4 source=bianchi1898}
Sia $\mathfrak{g}$ un'algebra di Lie reale di dimensione 3, con algebra derivata $\mathfrak{g}' = [\mathfrak{g}, \mathfrak{g}]$. Classifica $\mathfrak{g}$ a meno di isomorfismo secondo la dimensione di $\mathfrak{g}'$. Dimostra che per dimensione 2 l'algebra è data da una matrice reale invertibile $2 \times 2$, a meno di coniugio e di un fattore $c \ne 0$. Dimostra che per dimensione 3 ci sono due algebre.
:::

::: exercise exr:gliea-cubic {level=2 compute=true}
Una forma cubica $f$ su $\mathbb{R}^3$ ha il gruppo $\{ A \in GL(3, \mathbb{R}) : f(Av) = f(v) \text{ for all } v \}$. Scrivi un programma che trovi la dimensione della sua algebra di Lie con uno spazio nullo. Prova con $xyz$, $x^3 + y^3 + z^3$ e forme a coefficienti interi casuali.
:::

::: exercise exr:gliea-lean {level=2 lean=true}
Dimostra in Lean che la coniugio per una matrice invertibile rispetta il commutatore di matrici.

```lean
import Mathlib.LinearAlgebra.Matrix.NonsingularInverse
import Mathlib.Algebra.Lie.OfAssociative
import Mathlib.Basic.Real.Basic

example {n : Type*} [Fintype n] [DecidableEq n] (g : (Matrix n n ℝ)ˣ)
    (X Y : Matrix n n ℝ) :
    (g : Matrix n n ℝ) * ⁅X, Y⁆ * (↑g⁻¹ : Matrix n n ℝ) =
      ⁅(g : Matrix n n ℝ) * X * (↑g⁻¹ : Matrix n n ℝ),
        (g : Matrix n n ℝ) * Y * (↑g⁻¹ : Matrix n n ℝ)⁆ := by
  sorry
```
:::

::: lean exr:gliea-lean
:::
