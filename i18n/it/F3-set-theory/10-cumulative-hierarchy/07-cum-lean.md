---
title: La gerarchia in Lean
source: content/F3-set-theory/10-cumulative-hierarchy/07-cum-lean.md
source_hash: "5355c322"
translator: agent
reviewed_by: ""
---

Mathlib costruisce la gerarchia cumulativa dentro il suo modello `ZFSet` di ZFC, descritto nel Capitolo 11. Lo stadio $V_\alpha$ è `ZFSet.vonNeumann α`, con la notazione `V_ α`, e il rango di un insieme è `ZFSet.rank`. Tutti i listati sono stati verificati con Lean 4 e Mathlib.

## Stadi

```lean
example : V_ 0 = ∅ := ZFSet.vonNeumann_zero

example (o : Ordinal) : V_ (o + 1) = ZFSet.powerset (V_ o) := ZFSet.vonNeumann_add_one o

example (o : Ordinal) (h : IsSuccPrelimit o) : V_ o = ⋃ a : Set.Iio o, V_ a.1 :=
  ZFSet.vonNeumann_of_isSuccPrelimit h

example (o : Ordinal) : (V_ o).IsTransitive := ZFSet.isTransitive_vonNeumann o

example (a b : Ordinal) (h : a ≤ b) : V_ a ⊆ V_ b := ZFSet.vonNeumann_subset_of_le h
```

I primi tre esempi corrispondono ai tre casi dell'@eq:cum-stages. Mathlib enuncia il caso limite per ogni `o` con `IsSuccPrelimit o`, che include $0$. Gli ultimi due sono i punti 1 e 2 della @prop:cum-stage-transitive.

## Rango

```lean
example (x : ZFSet) (o : Ordinal) : x ⊆ V_ o ↔ ZFSet.rank x ≤ o := ZFSet.subset_vonNeumann

example (x : ZFSet) (o : Ordinal) : x ∈ V_ o ↔ ZFSet.rank x < o := ZFSet.mem_vonNeumann

example (x : ZFSet) : ∃ o, x ∈ V_ o := ZFSet.exists_mem_vonNeumann x

example (x : ZFSet) : ZFSet.rank (ZFSet.powerset x) = succ (ZFSet.rank x) := ZFSet.rank_powerset x

example (x y : ZFSet) (h : y ∈ x) : ZFSet.rank y < ZFSet.rank x := ZFSet.rank_lt_of_mem h
```

Mathlib definisce `ZFSet.rank` per ricorsione su $\in$, come nel punto 3 della @prop:cum-rank-properties. Il primo esempio dice allora che la nostra @def:cum-rank dà lo stesso rango. Il secondo è il punto 1 della @prop:cum-rank-properties, e il terzo è il @thm:cum-foundation-hierarchy. Il quarto esempio è l'@exr:cum-rank-powerset.

## Fondazione e induzione per ∈

```lean
example (x : ZFSet) (h : x ≠ ∅) : ∃ y ∈ x, x ∩ y = ∅ := ZFSet.regularity x h

example (p : ZFSet → Prop) (h : ∀ x, (∀ y ∈ x, p y) → p x) (x : ZFSet) : p x :=
  ZFSet.inductionOn x h

example (x : ZFSet) : x ∉ x := fun h => lt_irrefl _ (ZFSet.rank_lt_of_mem h)
```

`ZFSet.regularity` è l'assioma di fondazione, un teorema sul modello `ZFSet`. `ZFSet.inductionOn` è il @thm:cum-epsilon-induction per un predicato `p`. L'ultimo esempio è l'@ex:cum-no-cycles, dimostrato con il rango in una sola riga.

## Cardinali inaccessibili

```lean
example (κ : Cardinal) : κ.IsInaccessible ↔ ℵ₀ < κ ∧ κ.IsRegular ∧ κ.IsStrongLimit :=
  Cardinal.isInaccessible_def

example (κ : Cardinal) (h : κ.IsInaccessible) (μ : Cardinal) (hμ : μ < κ) : 2 ^ μ < κ :=
  h.isStrongLimit.isStrongPrelimit hμ

example (κ : Cardinal.{0}) (h : κ.IsInaccessible) : ZFSet.card (V_ κ.ord) = κ := by
  rw [ZFSet.card_vonNeumann, h.preBeth_ord]

example : Cardinal.IsInaccessible Cardinal.univ.{0, 1} := Cardinal.IsInaccessible.univ
```

Il primo esempio è la @def:cum-inaccessible. Il terzo calcola $|V_\kappa| = \kappa$, come nella Sezione 10.5; `κ.ord` è l'ordinale iniziale di $\kappa$. L'ultimo esempio mostra una caratteristica di Lean. Il cardinale `Cardinal.univ.{0, 1}` è la grandezza del tipo di tutti i cardinali dell'universo `Type 0`. Vive nell'universo successivo, dove è inaccessibile. Quindi gli universi di Lean hanno il ruolo dei cardinali inaccessibili della Sezione 10.5. Il Capitolo 11 torna su questo punto.

Il principio di riflessione è uno schema di teoremi, uno per ogni formula, e Mathlib non lo enuncia. Un enunciato richiederebbe un tipo di formule e una definizione di verità in `V_ o`, come F2 dà per la logica del primo ordine.
