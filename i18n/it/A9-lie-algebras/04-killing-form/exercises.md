---
title: Esercizi
source: content/A9-lie-algebras/04-killing-form/exercises.md
source_hash: "1cfa4586"
translator: agent
reviewed_by: ""
---

::: exercise exr:kill-b2 {level=1}
Scrivi le matrici di $\operatorname{ad} E_{11}$, $\operatorname{ad} E_{22}$ e $\operatorname{ad} E_{12}$ su $\mathfrak{b}_2$ nella base $E_{11}$, $E_{22}$, $E_{12}$. Calcola $\kappa$ da queste e confronta con l'@ex:kill-b2. Vale $\operatorname{rad} \kappa = \operatorname{Rad} \mathfrak{b}_2$?
:::

::: exercise exr:kill-heisenberg {level=1}
1. Dimostra che $\kappa = 0$ su ogni algebra di Lie nilpotente, come $\mathfrak{n}_3$.
2. Sia $L$ l'algebra su $\mathbb{C}$ con base $t, u, v$ e $[t, u] = u$, $[t, v] = iv$ e $[u, v] = 0$. Dimostra che $\kappa = 0$, ma che $L$ non è nilpotente.
:::

::: exercise exr:kill-so3 {level=1}
Sia $L = k^3$ con il prodotto vettoriale come parentesi di Lie. Questa è $\mathfrak{so}_3$ quando la caratteristica di $k$ non è $2$. Usa $u \times (v \times w) = v(u \cdot w) - w(u \cdot v)$ per dimostrare che $\kappa(u, v) = -2\, u \cdot v$. Trova il determinante nella base $e_1, e_2, e_3$.
:::

::: exercise exr:kill-invariant {level=2}
Supponi che $k$ abbia caratteristica $0$ e sia $(\ ,\ )$ una qualsiasi forma bilineare invariante su $\mathfrak{sl}_2$. Dimostra che essa è $c\kappa$ con $c = \tfrac14(e, f)$. Dunque è simmetrica. Trova $c$ per la forma di traccia di $k^2$.
:::

::: exercise exr:kill-perp {level=2}
Sia $(\ ,\ )$ una forma bilineare simmetrica e non degenere su $L$.

1. Dimostra che $[L, L]^{\perp} = Z(L)$. Verifica questo per $\operatorname{tr}(xy)$ su $\mathfrak{gl}_n$ in caratteristica $0$.
2. Sia $U$ il sottospazio generato da $h$ ed $e$ in $\mathfrak{sl}_2$ su $\mathbb{C}$. Trova $U^{\perp}$ rispetto a $\kappa$. È un ideale?
:::

::: exercise exr:kill-sl-n {level=2}
Questa è una seconda dimostrazione del punto 2 della @prop:kill-sl-n, su $\mathbb{C}$.

1. Per un elemento diagonale $x \in \mathfrak{sl}_n$, trova gli autovalori di $\operatorname{ad} x$ e dimostra che $\kappa(x, x) = 2n\operatorname{tr}(x^2)$.
2. Dimostra questa uguaglianza per ogni $x \in \mathfrak{sl}_n$ con $n$ autovalori distinti, e poi per ogni $x$. Deduci la proposizione.
:::

::: exercise exr:kill-gl-n {level=2}
Trova il radicale di $\kappa$ su $\mathfrak{gl}_n$ su un campo di caratteristica $0$, di caratteristica dispari $p$ e di caratteristica $2$. Quando si ha $\mathfrak{gl}_n = \mathfrak{sl}_n \oplus kI$?
:::

::: exercise exr:kill-real-forms {level=2}
1. Dimostra che $\kappa$ su $\mathfrak{sl}_n(\mathbb{R})$, con $n \ge 2$, ha segnatura $(\tfrac12n(n + 1) - 1, \tfrac12n(n - 1))$.
2. Dai una seconda dimostrazione che $\mathfrak{sl}_2(\mathbb{R}) \not\cong \mathfrak{so}_3$: solo una di queste ha una sottoalgebra di dimensione $2$.
:::

::: exercise exr:kill-affine {level=2}
Sia $k \subseteq \mathbb{C}$. Sia $L$ l'algebra delle matrici $3 \times 3$ con un blocco $a \in \mathfrak{sl}_2$ in alto a sinistra, una colonna $v \in k^2$ nelle posizioni $(1, 3)$ e $(2, 3)$, e zeri altrove. Dimostra che $\kappa(x, y) = 5\operatorname{tr}(ab)$ quando $x$ e $y$ hanno i blocchi $a$ e $b$. Dimostra che $\operatorname{rad} \kappa = \operatorname{Rad} L$ ha dimensione $2$, e che $[L, L] = L$.
:::

::: exercise exr:kill-compute-sl3 {level=2 compute=true}
Usa le funzioni Go `StructureConstants` e `Gram` per trovare la matrice di $\kappa$ su $\mathfrak{sl}_3$ nella base dell'@ex:kill-sl3. Verifica che è $6\operatorname{tr}(xy)$, con determinante $-5038848$. Qual è il suo rango modulo $2$, $3$ e $5$?
:::

::: exercise exr:kill-lean {level=2 lean=true}
In Mathlib, `killingForm K L` è $\kappa$, e `LieAlgebra.derivedSeries K L 1` è $[L, L]$. Dimostra il @cor:kill-solvable-killing con `LieAlgebra.isSolvable_of_killingForm_apply_lie_eq_zero`.

```lean
import Mathlib

example (K L : Type*) [Field K] [CharZero K] [LieRing L] [LieAlgebra K L]
    [FiniteDimensional K L]
    (h : ∀ x : L, ∀ y ∈ LieAlgebra.derivedSeries K L 1, killingForm K L x y = 0) :
    LieAlgebra.IsSolvable L := by
  sorry
```
:::

::: exercise exr:kill-char-two {level=3}
Sia $K$ un campo di caratteristica $2$. Allora $\kappa = 0$ su $\mathfrak{sl}_3$. Dimostra che $\mathfrak{sl}_3$ è semisemplice. Suggerimento: sia $x \neq 0$ contenuto in un ideale abeliano. Dimostra che $[x^2, y] = 0$ per ogni $y$, poi che $x^2 = 0$, e porta $x$ in $E_{12}$ con un coniugio.
:::

::: exercise exr:kill-trace-lemma {level=3}
1. Dimostra il @lem:kill-trace-lemma con $y = \operatorname{diag}(\overline{a_1}, \dots, \overline{a_m})$ al posto di $\operatorname{diag}(f(a_1), \dots, f(a_m))$.
2. Dimostra che il lemma vale anche per uno spazio vettoriale $V$ su un sottocampo $k$ di $\mathbb{C}$.
:::

::: exercise exr:kill-simple-ideals {level=3}
Sia $L$ semisemplice su $k \subseteq \mathbb{C}$ e sia $S$ la somma di tutti gli ideali semplici di $L$. Dai una seconda dimostrazione del @thm:kill-simple-ideals: dimostra che $S^{\perp} = 0$ e che la somma degli ideali semplici è diretta.
:::

::: exercise exr:kill-classical {level=3}
Questa è una seconda via per le costanti della @prop:kill-classical, su $\mathbb{C}$.

1. In $\mathfrak{so}_n$, con $n \ge 3$, sia $M_{ab} = E_{ba} - E_{ab}$. Dimostra che $\kappa(M_{12}, M_{12}) = -2(n - 2)$. Dimostra che $\kappa(M_{ab}, M_{cd}) = 0$ per $\{a, b\} \neq \{c, d\}$, per coniugio con una matrice diagonale di segni. Deduci il punto 1.
2. In $\mathfrak{sp}_{2n}$ sia $x = \operatorname{diag}(t_1, \dots, t_n, -t_1, \dots, -t_n)$. Trova $\kappa(x, x)$ dagli autovalori di $\operatorname{ad} x$.
:::

::: exercise exr:kill-derivations-inner {level=3}
Sia $L$ semisemplice su $k \subseteq \mathbb{C}$.

1. Sia $D \in \operatorname{Der} L$. Dimostra che esiste un $d \in L$ tale che $\kappa(d, x) = \operatorname{tr}(D \operatorname{ad} x)$ per ogni $x$. Poni $E = D - \operatorname{ad} d$ e dimostra che $\kappa(Ex, y) = 0$ per ogni $x$ e $y$. Quindi $D = \operatorname{ad} d$.
2. Sia $L$ un ideale di un'algebra di Lie $M$ e sia $C$ l'insieme degli $m \in M$ con $[m, L] = 0$. Dimostra che $M = L \oplus C$.
:::

::: exercise exr:kill-char-poly {level=4 source=killing1888}
Supponi che $L$ abbia dimensione $d$ su $\mathbb{C}$ e poni $\det(T - \operatorname{ad} x) = \sum_i c_i(x)T^{d - i}$. Un polinomio $P$ su $L$ è invariante quando $\frac{d}{ds}P(x + s[y, x])$ vale $0$ per $s = 0$ per ogni $x, y \in L$.

1. Dimostra che ogni $c_i$ è invariante, e che $c_2(x) = -\tfrac12\kappa(x, x)$ quando $L = [L, L]$.
2. Su $\mathfrak{sl}_3$ sia $\det(T - x) = T^3 + pT - q$. Dimostra che $c_2 = 6p$, $c_4 = 9p^2$ e $c_6 = 4p^3 + 27q^2$. Dimostra che $c_2$ e $c_6$ sono algebricamente indipendenti.
:::

::: exercise exr:kill-cartan-thesis {level=4 source=cartan1894}
Sia $L \neq 0$ un'algebra di Lie su un campo qualsiasi, con $\kappa$ non degenere.

1. Dimostra che $I \cap I^{\perp}$ è un ideale abeliano per ogni ideale $I$ di $L$, e che quindi è $0$.
2. Dimostra il teorema di Cartan secondo cui $L$ è somma diretta di ideali semplici.
3. Confronta con la Sezione 4.6. Quale passaggio richiede caratteristica $0$?
:::
