---
title: Esercizi
source: content/G12-lie-groups/04-lie-correspondence/exercises.md
source_hash: "e2264ce0"
translator: agent
reviewed_by: ""
---

::: exercise exr:lcor-so3-groups {level=1}
Trova tutti i gruppi di Lie connessi con algebra di Lie isomorfa a $\mathfrak{so}(3)$, a meno di isomorfismo.
:::

::: exercise exr:lcor-spin4-kernel {level=1}
Nella parte 2 del @thm:lcor-low-rank trova tutte le coppie $(p, q)$ che danno l'applicazione $x \mapsto -x$, e tutte le coppie che danno $x \mapsto \bar pxp$ per un $p$ fissato. Quali coppie fissano il quaternione $1$?
:::

::: exercise exr:lcor-abelian-groups {level=1}
Trova il gruppo di Lie semplicemente connesso con algebra $\mathbb{R}^n$. Poi trova tutti i gruppi di Lie abeliani connessi di dimensione $n$ a meno di isomorfismo, usando il @cor:lcor-equivalence e il @lem:gexp-discrete.
:::

::: exercise exr:lcor-not-product {level=1}
Trova un sottogruppo di Lie chiuso connesso $K$ di $SU(2) \times SU(2)$ che non sia $H_1 \times H_2$ per sottogruppi $H_1, H_2$ di $SU(2)$. Trova la sua algebra di Lie.
:::

::: exercise exr:lcor-so3-su2 {level=2}
Dimostra che ogni omomorfismo di gruppi di Lie $SO(3) \to SU(2)$ è banale.
:::

::: exercise exr:lcor-heisenberg-groups {level=2}
Trova tutti i gruppi di Lie connessi con l'algebra di Lie del gruppo di Heisenberg, a meno di isomorfismo.
:::

::: exercise exr:lcor-derivation {level=2}
Siano $x, y, z$ la base dell'algebra $\mathfrak{n}_3$ di $\mathrm{Heis}$ con $[x, y] = z$, e sia $D$ la derivazione con $Dx = x$, $Dy = -y$, $Dz = 0$. Trova gli automorfismi $\alpha_t$ di $\mathrm{Heis}$ con $d(\alpha_t)_e = e^{tD}$ nelle coordinate dell'@eq:gliea-heisenberg. Poi trova il centro di $\mathrm{Heis} \rtimes \mathbb{R}$.
:::

::: exercise exr:lcor-light-cone {level=2}
$SL(2, \mathbb{C})$ agisce sulle matrici dell'@eq:lcor-hermitian.

1. Dimostra che le matrici con $\det X = 0$ e $\operatorname{tr} X > 0$ sono le matrici $vv^*$ con $v \in \mathbb{C}^2$, $v \ne 0$. Quando si ha $vv^* = ww^*$?
2. Descrivi l'azione di $A$ sulle rette isotrope $\mathbb{R}X$ con $\det X = 0$, $X \ne 0$, con il numero $\zeta = v_1/v_2 \in \mathbb{C} \cup \{\infty\}$.
3. Dimostra di nuovo che il nucleo di $SL(2, \mathbb{C}) \to SO(1, 3)_0$ è $\{I, -I\}$.
:::

::: exercise exr:lcor-wedge {level=2}
Su $\Lambda^2\mathbb{C}^4$ sia $\omega \wedge \eta = B(\omega, \eta) \, e_1 \wedge e_2 \wedge e_3 \wedge e_4$.

1. Dimostra che $B$ è simmetrica e non degenere, e che $SL(4, \mathbb{C})$ la conserva.
2. Dimostra che $SL(4, \mathbb{R})$ ha un omomorfismo con nucleo $\{I, -I\}$ su $SO(3, 3)_0$.
:::

::: exercise exr:lcor-un-characters {level=2}
Sia $n \ge 1$. Trova tutti gli omomorfismi di algebre di Lie $\mathfrak{u}(n) \to \mathfrak{u}(1) = i\mathbb{R}$. Dimostra per questi, senza usare il gruppo di rivestimento universale, che un'applicazione di questo tipo si integra in $U(n) \to U(1)$ esattamente quando si integra sul laccio $t \mapsto \operatorname{diag}(e^{2\pi it}, 1, \dots, 1)$. Quali omomorfismi ottieni?
:::

::: exercise exr:lcor-su2-gl2r {level=2}
Dimostra che ogni omomorfismo continuo $SU(2) \to GL(2, \mathbb{R})$ è banale.
:::

::: exercise exr:lcor-center-sl2 {level=3}
Sia $p \colon \widetilde G \to SL(2, \mathbb{R})$ il rivestimento universale. Dimostra che il centro di $\widetilde G$ è ciclico infinito e che contiene $\ker p$ con indice $2$.
:::

::: exercise exr:lcor-automorphisms {level=3}
Sia $G$ un gruppo di Lie semplicemente connesso. Dimostra che $\operatorname{Aut}(G)$ ha struttura di gruppo di Lie con algebra di Lie $\operatorname{Der}(\mathfrak{g})$ per cui $(f, g) \mapsto f(g)$ è liscia.
:::

::: exercise exr:lcor-ideal-closed {level=3}
Sia $G$ un gruppo di Lie semplicemente connesso e $\mathfrak{n}$ un ideale di $\mathfrak{g}$. Dimostra che il sottogruppo di Lie connesso con algebra $\mathfrak{n}$ è chiuso e normale. Dimostra con un esempio che può essere falso se $G$ è solo connesso.
:::

::: exercise exr:lcor-heisenberg-not-matrix {level=4 source=birkhoff1936}
Sia $\Gamma$ un sottogruppo discreto non banale del centro di $\mathrm{Heis}$. Dimostra che $\mathrm{Heis}/\Gamma$ non è isomorfo a un sottogruppo di $GL(n, \mathbb{C})$ per nessun $n$, benché $\mathrm{Heis}$ sia un gruppo di matrici.
:::

::: exercise exr:lcor-solvable-subgroups {level=4 source=witte2001}
Sia $G$ un gruppo di Lie semplicemente connesso la cui algebra è risolubile. Dimostra che ogni sottogruppo di Lie connesso di $G$ è chiuso e semplicemente connesso.
:::

::: exercise exr:lcor-ten-paths {level=2 compute=true}
Sia $D = \operatorname{diag}(3, \frac13)$ e $\gamma_j(t) = R(2\pi jt) \, D R(-2\pi j^2t)D^{-1}$ per $0 \le t \le 1$. Calcola i numeri di avvolgimento di $\gamma_1, \dots, \gamma_{10}$ con l'@alg:lcor-winding. Spiega il risultato. Che cosa dà l'algoritmo per $\gamma_{10}$ con $100$ passi uguali, e perché?
:::

::: exercise exr:lcor-lean-kernel {level=2 lean=true}
Dimostra in Lean: un quaternione unitario $q$ con $qx\bar q = x$ per tutti i quaternioni $x$ è $1$ oppure $-1$.

```lean
import Mathlib.Algebra.Quaternion
import Mathlib.Basic.Real.Basic

open Quaternion

theorem kernel_conj (q : ℍ[ℝ]) (hq : normSq q = 1)
    (h : ∀ x : ℍ[ℝ], q * x * star q = x) : q = 1 ∨ q = -1 := by
  sorry
```
:::

::: lean exr:lcor-lean-kernel
:::
