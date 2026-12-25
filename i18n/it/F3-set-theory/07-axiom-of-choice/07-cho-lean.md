---
title: La scelta in Lean
source: content/F3-set-theory/07-axiom-of-choice/07-cho-lean.md
source_hash: "cab4e448"
translator: agent
reviewed_by: ""
---

Lean è un fondamento diverso da ZF, e la scelta vi entra in modo diverso. La logica di Lean ha l'assioma `Classical.choice`, che prende una dimostrazione del fatto che un tipo è non vuoto e ne restituisce un elemento. Mathlib lo usa liberamente. Quindi in Mathlib ogni enunciato del @thm:cho-equivalence è un teorema, e l'equivalenza non ha un contenuto da enunciare: Mathlib non la dimostra in una teoria senza scelta. Questa sezione mostra come Mathlib enuncia i fatti di questo capitolo. Tutti i listati sono stati verificati con Lean 4 e Mathlib.

## Funzioni di scelta e inverse destre

```lean
example (ι α : Type) (A : ι → Set α) (h : ∀ i, (A i).Nonempty) :
    ∃ f : ι → α, ∀ i, f i ∈ A i :=
  ⟨fun i => (h i).some, fun i => (h i).some_mem⟩

example (α β : Type) (f : α → β) (hf : Function.Surjective f) :
    ∃ g : β → α, ∀ b, f (g b) = b :=
  ⟨Function.surjInv hf, Function.rightInverse_surjInv hf⟩
```

Il primo esempio è il punto 1 della @prop:cho-forms per una famiglia indicizzata da `ι`. Il termine `(h i).some` è un elemento di `A i`, scelto con `Classical.choice`, e `(h i).some_mem` dice che appartiene ad `A i`. Il secondo è il punto 3: `Function.surjInv` è un'inversa destra di una funzione suriettiva, costruito con lo stesso assioma.

## Lemma di Zorn

```lean
example (α : Type) [PartialOrder α]
    (h : ∀ c : Set α, IsChain (· ≤ ·) c → BddAbove c) :
    ∃ m : α, IsMax m :=
  zorn_le h

example (α : Type) (S : Set (Set α))
    (h : ∀ c ⊆ S, IsChain (· ⊆ ·) c → ∃ ub ∈ S, ∀ s ∈ c, s ⊆ ub) :
    ∃ m, Maximal (· ∈ S) m :=
  zorn_subset S h
```

Il primo esempio è il @thm:cho-zorn. `IsChain (· ≤ ·) c` dice che $c$ è una catena, `BddAbove c` che ha un maggiorante, e `IsMax m` che $m$ è massimale. Il secondo è la forma per famiglie di insiemi che le Sezioni 7.4 e 7.5 usano. Se ogni catena di elementi di $S$ ha un maggiorante in $S$, allora $S$ ha un elemento massimale.

## Buoni ordinamenti e confrontabilità

```lean
example (α : Type) : IsWellOrder α WellOrderingRel := inferInstance

example (α β : Type) : Nonempty (α ↪ β) ∨ Nonempty (β ↪ α) :=
  Function.Embedding.total α β
```

`WellOrderingRel` è un buon ordinamento su ogni tipo, quindi il primo esempio è il @thm:cho-well-ordering. Il secondo esempio è il punto 4 del @thm:cho-equivalence: `α ↪ β` è il tipo delle iniezioni da `α` a `β`.

## Estensioni lineari e unioni numerabili

```lean
example (α : Type) (r : α → α → Prop) [IsPartialOrder α r] :
    ∃ s : α → α → Prop, IsLinearOrder α s ∧ r ≤ s :=
  extend_partialOrder r

example (α : Type) (A : ℕ → Set α) (h : ∀ n, (A n).Countable) :
    (⋃ n, A n).Countable :=
  Set.countable_iUnion h
```

Il primo esempio è il @thm:cho-szpilrajn: `extend_partialOrder` dà un ordine totale `s` che contiene `r`, dove `r ≤ s` dice che ogni coppia di `r` è una coppia di `s`. Il secondo è la @prop:cho-countable-union. Mathlib lo dimostra con la scelta piena, quindi non mostra l'assioma più debole di cui la dimostrazione avrebbe bisogno.
