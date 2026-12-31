---
title: Esercizi
source: content/G12-lie-groups/08-maximal-tori/exercises.md
source_hash: "97ecfdd7"
translator: agent
reviewed_by: ""
---

::: exercise exr:mtor-so4 {level=1}
Da un toro massimale $T$ di $SO(4)$ e, per ogni elemento del suo gruppo di Weyl, una matrice in $N(T)$.
:::

::: exercise exr:mtor-seven-cycle {level=1}
Una matrice di permutazione di $\mathbb{R}^7$ sposta le coordinate in un unico ciclo di lunghezza $7$. Trova i suoi angoli.
:::

::: exercise exr:mtor-diag-i {level=1}
Dimostra che $A = \operatorname{diag}(i, -i)$ e $A^{-1}$ sono coniugati in $SU(2)$ e trova $g$ tale che $gAg^{-1} = A^{-1}$.
:::

::: exercise exr:mtor-product-rank {level=1}
Trova il rango di $U(3) \times Sp(2) \times SO(7)$ e l'ordine del suo gruppo di Weyl.
:::

::: exercise exr:mtor-independent {level=2}
Sia $t = \exp(2\pi i\sum_j x_jH_j)$ come nel @thm:mtor-kronecker, con $1, x_1, \dots, x_r$ linearmente indipendenti su $\mathbb{Q}$. Dimostra che $\frac1N\sum_{n=1}^N f(t^n) \to \int_T f$ per ogni funzione continua $f$ su $T$. Parti da $f = e^\lambda$. Concludi di nuovo che $t$ è un generatore topologico.
:::

::: exercise exr:mtor-powers {level=2}
Sia $G$ un gruppo di Lie compatto e connesso e sia $k \ge 1$. Dimostra che ogni $x \in G$ è della forma $y^k$ per qualche $y \in G$. Dimostra che $\operatorname{diag}(-2, -\frac12)$ non ha radice quadrata in $SL(2, \mathbb{R})$.
:::

::: exercise exr:mtor-abelian-so3 {level=2}
Trova tutti i sottogruppi abeliani massimali di $SO(3)$. Non devono essere connessi.
:::

::: exercise exr:mtor-weyl-even {level=2}
Incorpora $SO(2n)$ in $SO(2n + 1)$ come il gruppo che fissa l'ultimo vettore della base. Trova il gruppo di Weyl di $SO(2n)$ a partire da quello di $SO(2n + 1)$, senza usare le radici.
:::

::: exercise exr:mtor-trivial-weyl {level=2}
Sia $G$ un gruppo di Lie compatto con un toro massimale $T$ tale che $N(T) = T$. Non supponi che $G$ sia connesso. Dimostra che $G = T$.
:::

::: exercise exr:mtor-fixed-points {level=2}
Il gruppo $T$ agisce su $G/T$ con $s \cdot gT = sgT$. Dimostra che i punti fissi sono le classi laterali $nT$ con $n \in N(T)$. Quali sono essi per $SU(2)/T = S^2$?
:::

::: exercise exr:mtor-order-two {level=2}
Trova le classi di coniugio degli elementi di ordine $2$ in $SU(4)$ e in $SO(5)$.
:::

::: exercise exr:mtor-full-rank {level=2}
Sia $H$ un sottogruppo chiuso e connesso di un gruppo di Lie compatto e connesso $G$, e supponi che $H$ e $G$ abbiano lo stesso rango. Dimostra che $Z(G) \subseteq H$. Dai un esempio di rango minore in cui questo non vale.
:::

::: exercise exr:mtor-hunt {level=3}
Siano $\mathfrak{t}$ e $\mathfrak{t}'$ sottoalgebre abeliane massimali dell'algebra di Lie di un gruppo di Lie compatto $G$.

1. Dimostra che esiste un $H_0 \in \mathfrak{t}$ che commuta solo con gli elementi di $\mathfrak{t}$.
2. Sia $X \in \mathfrak{g}$ e sia $X'$ un punto dell'orbita $\operatorname{Ad}(G)X$ più vicino a $H_0$. Dimostra che $X' \in \mathfrak{t}$.
3. Concludi che $\operatorname{Ad}(g)\mathfrak{t}' = \mathfrak{t}$ per qualche $g \in G$. Questa è una seconda dimostrazione della parte 2 del @thm:mtor-conjugacy.
:::

::: exercise exr:mtor-generator-fixed {level=3}
Sia $G$ compatto e connesso e sia $f_x(gT) = xgT$ per $x \in G$.

1. Dimostra che un generatore topologico $t$ di $T$ ha esattamente $|W|$ punti fissi su $G/T$ e che $1 - df_t$ è invertibile con determinante positivo in ognuno di essi.
2. Quanti punti fissi ha $f_x$ per un $x$ regolare e per un $x$ singolare?
:::

::: exercise exr:mtor-commutator {level=4 source=goto1949}
Sia $G$ un gruppo di Lie compatto e connesso con centro finito. Sia $w = s_{\alpha_1} \cdots s_{\alpha_\ell}$ il prodotto delle riflessioni di una base. Dimostra che $w$ non fissa alcun vettore di $i\mathfrak{t}$ tranne $0$. Concludi che ogni elemento di $G$ è un commutatore $aba^{-1}b^{-1}$.
:::

::: exercise exr:mtor-maximal-rank {level=4 source=boreldesiebenthal1949}
Trova, a meno di coniugio, i sottogruppi chiusi e connessi dello stesso rango di $G$ per $G = SU(n)$ e per $G = Sp(2)$.
:::

::: exercise exr:mtor-random-angles {level=2 compute=true}
Calcola gli angoli $\pi \ge \theta_1 \ge \theta_2 \ge 0$ di $10{,}000$ elementi casuali di $SO(5)$ e rappresentali come punti del triangolo $T/W$. Presso quali lati si trovano pochi punti? Spiega ciò usando la @prop:mtor-singular-codimension.
:::

::: exercise exr:mtor-lean {level=2 lean=true}
Sia $P$ un sottogruppo di Sylow abeliano di un gruppo finito $G$ e siano $s, t \in P$ coniugati in $G$. Dimostra che $t = nsn^{-1}$ con un $n$ che normalizza $P$. Confronta con la @prop:mtor-conjugate-in-t. Dimostra il risultato in Lean.

```lean
import Mathlib.GroupTheory.Transfer

example {G : Type*} [Group G] [Finite G] {p : ℕ} [Fact p.Prime] (P : Sylow p G)
    (hP : ∀ a ∈ P, ∀ b ∈ P, a * b = b * a) (s t g : G) (hs : s ∈ P) (ht : t ∈ P)
    (h : t = g * s * g⁻¹) :
    ∃ n ∈ Subgroup.normalizer (P : Set G), t = n * s * n⁻¹ := by
  sorry
```
:::

::: lean exr:mtor-lean
:::
