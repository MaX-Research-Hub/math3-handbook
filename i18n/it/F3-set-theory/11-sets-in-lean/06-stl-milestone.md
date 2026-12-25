---
title: Il traguardo in Lean
source: content/F3-set-theory/11-sets-in-lean/06-stl-milestone.md
source_hash: "232cb559"
translator: agent
reviewed_by: ""
---

Il traguardo di questo volume è il teorema che $2^{\aleph_0} \ne \aleph_\omega$ (@cor:cof-continuum-not-aleph-omega). Si basa su due risultati dei capitoli precedenti: $\kappa \cdot \kappa = \kappa$ per $\kappa$ infinito (@thm:crd-hessenberg) e il teorema di König (@thm:cof-konig). Mathlib dimostra tutti e tre.

::: theorem thm:stl-milestone (Il traguardo in Mathlib)
Mathlib dimostra i tre teoremi seguenti.

1. Per ogni cardinale infinito $\kappa$, $\kappa \cdot \kappa = \kappa$.
2. Se $\kappa_i < \mu_i$ per ogni $i \in I$, allora $\sum_{i \in I} \kappa_i < \prod_{i \in I} \mu_i$.
3. $2^{\aleph_0} \ne \aleph_\omega$.
:::

::: proof
I listati di questa sezione danno le dimostrazioni: le prime due sono i teoremi di Mathlib `Cardinal.mul_eq_self` e `Cardinal.sum_lt_prod`, e la terza è il teorema `continuum_ne_aleph_omega` qui sotto.
:::

::: lean thm:stl-milestone
:::

## Il prodotto di un cardinale con sé stesso

```lean
open Cardinal Ordinal

example (κ : Cardinal) (h : ℵ₀ ≤ κ) : κ * κ = κ := mul_eq_self h
example (a b : Cardinal) (ha : ℵ₀ ≤ a) (hb : ℵ₀ ≤ b) : a * b = max a b := mul_eq_max ha hb
example (a b : Cardinal) (ha : ℵ₀ ≤ a) : a + b = max a b := add_eq_max ha
```

Il primo esempio è il punto 1 del @thm:stl-milestone. Mathlib lo dimostra come nel Capitolo 6, con un buon ordinamento sulle coppie, e gli altri due esempi sono il corollario di quel capitolo (@prop:crd-max).

## Il teorema di König

```lean
example {ι : Type} (κ μ : ι → Cardinal) (h : ∀ i, κ i < μ i) :
    Cardinal.sum κ < Cardinal.prod μ := sum_lt_prod κ μ h
example (κ : Cardinal) (h : ℵ₀ ≤ κ) : κ < ((2 : Cardinal) ^ κ).ord.cof :=
  lt_cof_ord_power h one_lt_two
```

Il primo esempio è il punto 2 del @thm:stl-milestone. Il secondo è il suo corollario per le potenze di due (@cor:cof-cof-power): la cofinalità di $2^\kappa$ è maggiore di $\kappa$. Mathlib prende la cofinalità dell'ordinale iniziale `(2 ^ κ).ord`, poiché `cof` è definito sugli ordinali.

## La cofinalità di aleph omega

```lean
theorem cof_aleph_omega : (ℵ_ ω).ord.cof = ℵ₀ := by
  rw [ord_aleph, cof_omega isSuccLimit_omega0, cof_omega0]
```

Questa è la @prop:cof-aleph-omega. La dimostrazione riscrive tre volte. Prima, `ord_aleph` trasforma l'ordinale iniziale di $\aleph_\omega$ in $\omega_\omega$. Poi, `cof_omega` dice che $\operatorname{cf} \omega_\alpha = \operatorname{cf} \alpha$ per un $\alpha$ limite, e `isSuccLimit_omega0` dice che $\omega$ è un limite. Infine, `cof_omega0` dice che $\operatorname{cf} \omega = \aleph_0$.

## Il continuo non è aleph omega

```lean
theorem continuum_ne_aleph_omega : (2 : Cardinal) ^ ℵ₀ ≠ ℵ_ ω := by
  intro h
  have key := lt_cof_ord_power (a := ℵ₀) (b := 2) le_rfl one_lt_two
  rw [h, cof_aleph_omega] at key
  exact lt_irrefl _ key

#print axioms continuum_ne_aleph_omega
```

Questo è il punto 3 del @thm:stl-milestone, e la @fig:stl-milestone-proof mostra i suoi passi. La dimostrazione è quella del Capitolo 8, riga per riga.

::: figure fig:stl-milestone-proof {fig=f3-stl-milestone-proof width=0.75}
La catena di lemmi di Mathlib che dimostra $2^{\aleph_0} \ne \aleph_\omega$. Ogni freccia è un passo della dimostrazione, etichettato con il lemma o l'ipotesi che lo giustifica. L'ultimo passo raggiunge una contraddizione.
:::

1. `intro h` suppone $2^{\aleph_0} = \aleph_\omega$, sotto il nome `h`, e lascia come obiettivo `False`.
2. La riga `have key` applica il corollario del teorema di König con $\kappa = \aleph_0$. Dà $\aleph_0 < \operatorname{cf}(2^{\aleph_0})$. L'argomento `le_rfl` dimostra $\aleph_0 \le \aleph_0$, e `one_lt_two` dimostra $1 < 2$.
3. La riscrittura con `h` trasforma $2^{\aleph_0}$ in $\aleph_\omega$, e la riscrittura con `cof_aleph_omega` trasforma $\operatorname{cf}(\aleph_\omega)$ in $\aleph_0$. Ora `key` dice $\aleph_0 < \aleph_0$.
4. `lt_irrefl` dice che nessun cardinale è minore di sé stesso, il che chiude l'obiettivo.

L'ultima riga chiede quali assiomi usa la dimostrazione. Lean elenca `propext`, `Classical.choice` e `Quot.sound`. La dimostrazione usa la scelta, come la dimostrazione del Capitolo 8 attraverso il teorema di König.

::: check chk:stl-milestone
1. Qual è l'obiettivo dopo `intro h` in `continuum_ne_aleph_omega`?
2. Quale lemma della dimostrazione cambierebbe se sostituissi $\aleph_\omega$ con $\aleph_{\omega_1}$, e di che cosa la dimostrazione avrebbe bisogno invece?
3. Perché la dimostrazione di `cof_aleph_omega` ha bisogno del fatto che $\omega$ è un limite?
:::
