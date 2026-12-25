---
title: La cofinalità in Lean
source: content/F3-set-theory/08-cofinality-konig/07-cof-lean.md
source_hash: "5968a6d5"
translator: agent
reviewed_by: ""
---

Mathlib definisce la cofinalità di un ordinale, i cardinali regolari e i cardinali limite forti, e dimostra il teorema di König e i suoi corollari. Questa sezione mostra i risultati del capitolo in Mathlib e finisce con una dimostrazione del @cor:cof-continuum-not-aleph-omega in cinque righe. Tutti i listati sono stati verificati con Lean 4 e Mathlib.

## Cofinalità di un ordinale

```lean
open Cardinal Ordinal

example : Ordinal.cof 0 = 0 := cof_zero
example (α : Ordinal) : (α + 1).cof = 1 := cof_add_one α
example : Ordinal.cof ω = ℵ₀ := cof_omega0
example (α : Ordinal) : α.cof ≤ α.card := cof_le_card α

theorem cof_aleph_omega : (ℵ_ ω).ord.cof = ℵ₀ := by
  rw [ord_aleph, cof_omega isSuccLimit_omega0, cof_omega0]
```

In Mathlib, `Ordinal.cof α` è un cardinale, non un ordinale: è la minima cardinalità di un sottoinsieme cofinale di `α`. Questo coincide con la @def:cof-cofinality, per la @prop:cof-cof-cof. I quattro esempi danno la cofinalità di $0$, di un successore e di $\omega$, e la stima $\operatorname{cf} \alpha \le |\alpha|$. Nel teorema, `ord_aleph` trasforma `(ℵ_ ω).ord` nell'ordinale iniziale $\omega_\omega$, e `cof_omega` afferma che $\operatorname{cf} \omega_\alpha = \operatorname{cf} \alpha$ per un $\alpha$ limite. Questa è la @prop:cof-aleph-omega.

## Cardinali regolari

```lean
open Cardinal

example : Cardinal.IsRegular ℵ₀ := isRegular_aleph0
example : (ℵ_ 1).IsRegular := isRegular_aleph_one
example (κ : Cardinal) (h : ℵ₀ ≤ κ) : (Order.succ κ).IsRegular :=
  isRegular_succ h
```

`Cardinal.IsRegular κ` afferma che $\kappa$ è infinito e $\kappa \le \operatorname{cf} \kappa$, come nella @def:cof-regular. Il terzo esempio è il @thm:cof-successor-regular: `Order.succ κ` è il cardinale minimo maggiore di $\kappa$, il cardinale successore $\kappa^+$.

## Teorema di König

```lean
open Cardinal

example {ι : Type} (κ μ : ι → Cardinal) (h : ∀ i, κ i < μ i) :
    Cardinal.sum κ < Cardinal.prod μ :=
  sum_lt_prod κ μ h

example (κ : Cardinal) : κ < 2 ^ κ := cantor κ
```

Il primo esempio è il @thm:cof-konig, con `Cardinal.sum` e `Cardinal.prod` la somma e il prodotto di una famiglia di cardinali (@def:crd-family-sum). Il secondo è il teorema di Cantor, che la @prop:cof-cantor-special deduce dal teorema di König.

## I corollari

```lean
open Cardinal

example (κ : Cardinal) (h : ℵ₀ ≤ κ) : κ < κ ^ κ.ord.cof :=
  lt_power_cof_ord h

example (κ : Cardinal) (h : ℵ₀ ≤ κ) : κ < ((2 : Cardinal) ^ κ).ord.cof :=
  lt_cof_ord_power h one_lt_two
```

Il primo esempio è il @thm:cof-power-cof. Mathlib prende la cofinalità dell'ordinale iniziale `κ.ord`, poiché `cof` è definito sugli ordinali. Il secondo è il @cor:cof-cof-power per $2^\kappa$: la cofinalità di $2^\kappa$ è maggiore di $\kappa$.

## Il continuo non è aleph omega

```lean
open Cardinal

theorem continuum_ne_aleph_omega : (2 : Cardinal) ^ ℵ₀ ≠ ℵ_ ω := by
  intro h
  have key := lt_cof_ord_power (a := ℵ₀) (b := 2) le_rfl one_lt_two
  rw [h, cof_aleph_omega] at key
  exact lt_irrefl _ key
```

Questo è il @cor:cof-continuum-not-aleph-omega, e la dimostrazione è quella della Sezione 8.4. Supponi $2^{\aleph_0} = \aleph_\omega$. Il corollario del teorema di König dà $\aleph_0 < \operatorname{cf} 2^{\aleph_0}$. La riscrittura trasforma il membro di destra in $\operatorname{cf} \aleph_\omega$ e poi in $\aleph_0$, per il teorema `cof_aleph_omega` del primo listato. Quindi $\aleph_0 < \aleph_0$, il che è falso.
