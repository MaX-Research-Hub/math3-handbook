---
title: Esercizi
source: content/F3-set-theory/11-sets-in-lean/exercises.md
source_hash: "6caedf8c"
translator: agent
reviewed_by: ""
---

Ogni esercizio è un frammento di Lean con `sorry` nei punti da completare. Le soluzioni compilano con Lean 4 e Mathlib, con `open Cardinal Ordinal` all'inizio.

::: exercise exr:stl-read {level=1 lean=true compute=true}
Esprimi a parole ogni enunciato di Lean e indica il teorema di questo volume che gli corrisponde.

```lean
example (α : Type) (A B : Set α) : A ∩ B ⊆ A := Set.inter_subset_left
example : #(Set ℕ) = 2 ^ ℵ₀ := by rw [mk_set, mk_nat]
example : ∀ c : Cardinal, c < 2 ^ c := cantor
```
:::

::: lean exr:stl-read
:::

::: exercise exr:stl-names {level=1 lean=true compute=true}
Trova il nome in Mathlib di ciascun risultato e sostituisci ogni `sorry` con esso. Usa le sezioni di Lean dei Capitoli 3, 6 e 8, oppure una ricerca in Mathlib come nel Capitolo 12 di F1.

```lean
example (c : Cardinal) : c < 2 ^ c := sorry
example (α β : Type) (f : α → β) (g : β → α)
    (hf : Function.Injective f) (hg : Function.Injective g) :
    ∃ h : α → β, Function.Bijective h := sorry
example (κ : Cardinal) (h : ℵ₀ ≤ κ) : κ * κ = κ := sorry
example : ¬ Small.{0} Ordinal.{0} := sorry
```
:::

::: lean exr:stl-names
:::

::: exercise exr:stl-set-ops {level=1 lean=true compute=true}
Definisci l'insieme `threes` dei multipli di $3$ in $\mathbb{N}$, con la notazione di comprensione. Poi dimostra i tre enunciati, dove `evens'` è l'insieme dei numeri pari.

```lean
def threes : Set ℕ := sorry
def evens' : Set ℕ := {n | n % 2 = 0}
example : 6 ∈ evens' ∩ threes := sorry
example : 4 ∉ evens' ∩ threes := sorry
example : 3 ∈ evens' ∪ threes := sorry
```
:::

::: lean exr:stl-set-ops
:::

::: exercise exr:stl-card-bool {level=1 lean=true compute=true}
Dimostra che `Bool` ha cardinale $2$, e che `Fin 2` e `Bool` hanno lo stesso cardinale. Per il secondo, trova un'equivalenza in Mathlib.

```lean
example : #Bool = 2 := sorry
example : #(Fin 2) = #Bool := sorry
```
:::

::: lean exr:stl-card-bool
:::

::: exercise exr:stl-set-ext {level=2 lean=true compute=true}
Dimostra la legge distributiva e una delle leggi di De Morgan con `ext` e `simp`. Se `simp` lascia un obiettivo in logica pura, `tauto` lo chiude.

```lean
example {α : Type} (A B C : Set α) : A ∩ (B ∪ C) = (A ∩ B) ∪ (A ∩ C) := by
  sorry
example {α : Type} (A B : Set α) : (A ∪ B)ᶜ = Aᶜ ∩ Bᶜ := by
  sorry
```
:::

::: lean exr:stl-set-ext
:::

::: exercise exr:stl-set-diff {level=2 lean=true compute=true}
Dimostra due fatti sulla differenza tra insiemi: il primo con un termine, il secondo con `ext`.

```lean
example {α : Type} (A B : Set α) : A \ B ⊆ A := sorry
example {α : Type} (A B : Set α) : (A \ B) ∩ B = ∅ := by
  sorry
```
:::

::: lean exr:stl-set-diff
:::

::: exercise exr:stl-card-fin {level=2 lean=true compute=true}
Dimostra che `Fin n` ha $n$ elementi come cardinale, e calcola il cardinale di `Fin 3 × Fin 4`.

```lean
example (n : ℕ) : #(Fin n) = n := sorry
example : #(Fin 3 × Fin 4) = 12 := sorry
```
:::

::: lean exr:stl-card-fin
:::

::: exercise exr:stl-aleph0 {level=2 lean=true compute=true}
Dimostra che $\aleph_0 + \aleph_0 = \aleph_0$ e $\aleph_0 \cdot \aleph_0 = \aleph_0$ con Mathlib. Dai due dimostrazioni della seconda: una con un lemma su $\aleph_0$, e una con il punto 1 del @thm:stl-milestone.

```lean
example : ℵ₀ + ℵ₀ = ℵ₀ := sorry
example : ℵ₀ * ℵ₀ = ℵ₀ := sorry
example : ℵ₀ * ℵ₀ = ℵ₀ := sorry
```
:::

::: lean exr:stl-aleph0
:::

::: exercise exr:stl-card-set-nat {level=2 lean=true compute=true}
Dimostra che $\#\mathcal{P}(\mathbb{N}) = 2^{\aleph_0}$, e che $\mathbb{N}$ è minore del proprio insieme delle parti.

```lean
example : #(Set ℕ) = 2 ^ ℵ₀ := sorry
example : #ℕ < #(Set ℕ) := sorry
```
:::

::: lean exr:stl-card-set-nat
:::

::: exercise exr:stl-continuum-omega-omega {level=3 lean=true compute=true}
Dimostra che $2^{\aleph_0} \ne \aleph_{\omega + \omega}$. Prima calcola la cofinalità di $\aleph_{\omega + \omega}$, poi segui la dimostrazione di `continuum_ne_aleph_omega`. Il lemma `Ordinal.cof_add` può essere utile.

```lean
theorem cof_aleph_omega_add : (ℵ_ (ω + ω)).ord.cof = ℵ₀ := by
  sorry
example : (2 : Cardinal) ^ ℵ₀ ≠ ℵ_ (ω + ω) := by
  sorry
```
:::

::: lean exr:stl-continuum-omega-omega
:::

::: exercise exr:stl-omega-transitive {level=3 lean=true compute=true}
Dimostra che `ZFSet.omega` è transitivo. Mathlib lo definisce come la classe del pre-insieme `PSet.omega`, il cui elemento all'indice `n` è `PSet.ofNat n`, con `PSet.ofNat (n + 1) = insert (PSet.ofNat n) (PSet.ofNat n)`. Prima dimostra il lemma per induzione su `n`.

```lean
theorem mem_ofNat_mem_omega (n : ℕ) (z : ZFSet) (hz : z ∈ ZFSet.mk (PSet.ofNat n)) :
    z ∈ ZFSet.omega := by
  sorry
example : ZFSet.omega.IsTransitive := by
  sorry
```
:::

::: lean exr:stl-omega-transitive
:::

::: exercise exr:stl-not-small {level=3 lean=true compute=true}
Dimostra che `Ordinal.{0}` non è piccolo, e poi che nessun tipo di `Type 0` gli è equivalente. Spiega perché il secondo enunciato è il paradosso di Burali-Forti del Capitolo 3.

```lean
example : ¬ Small.{0} Ordinal.{0} := sorry
example : ¬ ∃ α : Type, Nonempty (Ordinal.{0} ≃ α) := by
  sorry
```
:::

::: lean exr:stl-not-small
:::

::: exercise exr:stl-pset-equal {level=3 lean=true compute=true}
Il pre-insieme `PSet.mk Bool (fun _ => ∅)` ha due figli. Dimostra che dà il `ZFSet` $\{\emptyset\}$, per estensionalità.

```lean
example : ZFSet.mk (PSet.mk Bool (fun _ => ∅)) = {∅} := by
  sorry
```
:::

::: lean exr:stl-pset-equal
:::

::: exercise exr:stl-axioms {level=4 source=mathlib2020 lean=true compute=true}
Leggi l'esposizione di Lean e della sua logica nell'articolo su Mathlib. Poi esegui `#print axioms` sul teorema qui sotto, e su due teoremi a tua scelta delle sezioni su Lean di questo volume. Quali di essi usano `Classical.choice`? Per uno che lo usa, trova il punto della dimostrazione in cui compare.

```lean
theorem pow_example : (2 : Cardinal) ^ ℵ₀ ≠ ℵ₀ := (cantor ℵ₀).ne'
#print axioms pow_example
```
:::

::: lean exr:stl-axioms
:::

::: exercise exr:stl-ch-formal {level=4 source=han2020 lean=true compute=true}
L'ipotesi del continuo per `Cardinal.{0}` è un enunciato di Lean. Scrivilo come definizione, e controlla la seconda riga. Poi leggi l'articolo di Han e van Doorn sulla loro dimostrazione formale dell'indipendenza dell'ipotesi del continuo. Spiega perché quel risultato riguarda ZFC come teoria in logica del primo ordine, e non l'enunciato `CH` qui sotto.

```lean
def CH : Prop := (2 : Cardinal.{0}) ^ ℵ₀ = ℵ_ 1
example : CH ↔ (2 : Cardinal.{0}) ^ ℵ₀ = ℵ_ 1 := Iff.rfl
```
:::

::: lean exr:stl-ch-formal
:::
