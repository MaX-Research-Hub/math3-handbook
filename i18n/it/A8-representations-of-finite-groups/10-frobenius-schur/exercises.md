---
title: Esercizi
source: content/A8-representations-of-finite-groups/10-frobenius-schur/exercises.md
source_hash: "afd56f87"
translator: agent
reviewed_by: ""
---

::: exercise exr:fsi-cyclic-three {level=1}
Calcola $\nu(\chi)$ per i tre caratteri di $C_3$ dalla @def:fsi-indicator e determina il tipo di ciascuno.
:::

::: exercise exr:fsi-s4-involutions {level=1}
Dimostra che $S_4$ ha $10$ elementi $\sigma$ con $\sigma^2 = 1$ e confronta con $\sum_\lambda f^\lambda$ e con i gradi di $S_4$.
:::

::: exercise exr:fsi-s3-plane {level=1}
Determina il tipo del carattere di grado $2$ di $S_3$ con $\nu$ e con le simmetrie di un triangolo.
:::

::: exercise exr:fsi-a4-three {level=1}
Dimostra che il carattere $\psi$ di grado $3$ di $A_4$ ha tipo reale, con $\nu(\psi)$ e con le rotazioni di un tetraedro regolare.
:::

::: exercise exr:fsi-self-dual-matrices {level=2}
Sia $\rho$ una rappresentazione matriciale con duale $\rho^*(g) = \rho(g^{-1})^{\mathsf T}$. Dimostra che $M$ è la matrice di una forma invariante esattamente quando $M\rho(g) = \rho^*(g)M$ per ogni $g$. Deduci che i punti 2 e 3 della @prop:fsi-self-dual sono equivalenti.
:::

::: exercise exr:fsi-form-matrices {level=2}
Sia $M$ la matrice invertibile di una forma invariante di una rappresentazione matriciale irriducibile $\rho$. Dimostra che $M^{-1}M^{\mathsf T}$ commuta con ogni $\rho(g)$ e deduci $M^{\mathsf T} = \pm M$ (@prop:fsi-form-type).
:::

::: exercise exr:fsi-odd-squares {level=2}
Sia $|G|$ dispari. Dimostra che $x \mapsto x^2$ è una biiezione di $G$, cosicché $\nu(\chi) = \langle \chi, 1 \rangle$, e deduci di nuovo il @cor:fsi-odd-order.
:::

::: exercise exr:fsi-q8-alternating {level=2}
Per $\psi$ di $Q_8$, calcola $\nu(\psi) = -1$ elemento per elemento. Poi risolvi $\sigma(g)^{\mathsf T} M \sigma(g) = M$ per $g = i, j$ e dimostra che ogni forma invariante è un multiplo di $\delta$.
:::

::: exercise exr:fsi-a5 {level=2}
Dimostra con il @thm:ctab-a5 che tutti e cinque i caratteri di $A_5$ hanno $\nu = 1$. Deduci il numero di elementi di ordine $2$ in $A_5$ e verificalo con i tipi di ciclo.
:::

::: exercise exr:fsi-young-real {level=2}
Dimostra senza il Capitolo 9 che ogni $\chi^\lambda$ ha tipo reale. Usa lo spazio reale $W$ generato dai tabloidi di forma $\lambda$, la @prop:symr-triangular e il @cor:symr-rational.
:::

::: exercise exr:fsi-every-table {level=2 compute=true}
Calcola $\nu$ per ogni riga della tabella di ciascun gruppo del libro e verifica il @thm:fsi-square-roots in ogni classe. Quali gruppi hanno una riga di tipo quaternionico? Spiega quella di $\mathrm{SL}_2(\mathbb{F}_3)$ con $r(1)$.
:::

::: exercise exr:fsi-lean-quaternion {level=2 lean=true}
In Mathlib, `QuaternionGroup 2` è $Q_8$, con gli elementi `a i` e `xa i` per `i : ZMod 4`. Qui `a 2` è $-1$ e gli `xa i` sono $\pm j$, $\pm k$. Dimostra che ogni `xa i` ha ordine $4$ e quadrato $-1$.

```lean
import Mathlib.GroupTheory.SpecificGroups.Quaternion

open QuaternionGroup

example (i : ZMod (2 * 2)) :
    orderOf (xa (n := 2) i) = 4 ∧ xa (n := 2) i ^ 2 = a 2 := by
  sorry
```
:::

::: lean exr:fsi-lean-quaternion
:::

::: exercise exr:fsi-indicator-trace {level=3}
Dimostra che $T \mapsto A^{\mathsf T} T A$ ha traccia $\operatorname{tr}(A)^2$ su tutte le matrici $n \times n$ e $\frac{1}{2}(\operatorname{tr}(A)^2 + \operatorname{tr}(A^2))$ su quelle simmetriche. Fai la media su $A = \rho(g)$ per dimostrare di nuovo il @thm:fsi-indicator.
:::

::: exercise exr:fsi-roots-center {level=3}
Dimostra che $z = \sum_{x \in G} x^2$ è centrale in $\mathbb{C}[G]$ e agisce su una rappresentazione irriducibile con carattere $\chi$ come $|G|\nu(\chi)/\chi(1)$. Scrivi $z$ con gli $e_\chi$ per dimostrare di nuovo il @thm:fsi-square-roots.
:::

::: exercise exr:fsi-real-count-trace {level=3}
Dimostra la @prop:fsi-real-count con la traccia di $Tf(g) = f(g^{-1})$ sulle funzioni di classe, in due basi.
:::

::: exercise exr:fsi-quaternionic-even {level=3}
Sia $V$ irriducibile di tipo quaternionico e di grado $n$.

1. Dimostra che $n$ è pari, prima con $\mathbb{H}$ e poi con il @thm:form-symplectic-basis.
2. Sia $V_{\mathbb{R}}$ lo spazio $V$ visto come rappresentazione reale. Dimostra che $\operatorname{End}_{\mathbb{R}G}(V_{\mathbb{R}}) \cong \mathbb{H}$ e che $V_{\mathbb{R}}$ è semplice.
:::

::: exercise exr:fsi-frobenius-schur1906 {level=4 source=frobeniusschur1906}
Frobenius e Schur dimostrarono che un gruppo finito di matrici che lascia invariante una forma simmetrica non degenere è equivalente a un gruppo di matrici reali. Sia $G$ un gruppo finito di matrici unitarie con $g^{\mathsf T}Sg = S$, dove $S$ è simmetrica e invertibile.

1. Dimostra che $H = \overline{S}S$ è hermitiana e definita positiva, che commuta con $G$ e che $S H = \overline{H} S$.
2. Dimostra che $S_1 = SH^{-1/2}$ è simmetrica, è lasciata invariante da $G$ e soddisfa $\overline{S_1}S_1 = I$.
3. Dimostra che una matrice unitaria simmetrica è della forma $W^{\mathsf T}W$ per una certa $W$ unitaria.
4. Con $S_1 = W^{\mathsf T}W$, dimostra che le matrici $WgW^{-1}$ sono reali.
:::

::: exercise exr:fsi-schur-index-q8 {level=4 source=isaacs1976}
Sia $\psi$ il carattere di grado $2$ di $Q_8$ e sia $F \subseteq \mathbb{C}$ un campo.

1. Se $a^2 + b^2 = -1$ in $F$, trova matrici su $F$ per $i$ e $j$ che danno $\psi$.
2. Deduci $m_F(\psi) = 1$ per $F = \mathbb{Q}(i)$ e $F = \mathbb{Q}(\sqrt{-2})$.
3. Dimostra che $m_F(\psi) = 2$ per $F \subseteq \mathbb{R}$.
:::
