---
title: Filtri e club in Lean
source: content/F3-set-theory/09-filters-clubs/08-club-lean.md
source_hash: "100f8346"
translator: agent
reviewed_by: ""
---

In Mathlib ci sono filtri, ultrafiltri, club e insiemi stazionari, e c'è la dimostrazione del lemma di Fodor. Le sue definizioni differiscono dalle nostre in due modi che è bene conoscere. Questa sezione riporta gli enunciati del capitolo in Mathlib. Tutti i listati sono stati verificati con Lean 4 e Mathlib.

## Filtri

Un termine `F : Filter α` è una famiglia di sottoinsiemi del tipo `α` che contiene `Set.univ` ed è chiusa per sovrainsiemi e intersezioni. Mathlib non richiede che `∅ ∉ F`. La famiglia di tutti gli insiemi è un filtro, l'elemento minimo `⊥` dell'ordine sui filtri. La classe `F.NeBot` afferma che `F ≠ ⊥`, che è la proprietà 2 della @def:club-filter. L'ordine è quello inverso del nostro: `F ≤ G` significa che ogni elemento di `G` è un elemento di `F`, quindi un filtro più piccolo ha più elementi.

```lean
example (S : Set ℕ) : S ∈ Filter.principal S := Filter.mem_principal_self S

example (A : Set ℕ) : A ∈ (Filter.cofinite : Filter ℕ) ↔ Aᶜ.Finite :=
  Filter.mem_cofinite

example (F : Filter ℕ) (A B : Set ℕ) (hA : A ∈ F) (hB : B ∈ F) : A ∩ B ∈ F :=
  Filter.inter_mem hA hB

example (F : Filter ℕ) (A B : Set ℕ) (hA : A ∈ F) (h : A ⊆ B) : B ∈ F :=
  Filter.mem_of_superset hA h
```

`Filter.principal S` è il filtro principale $\langle S \rangle$ della @def:club-principal, e il primo esempio afferma che contiene $S$. `Filter.cofinite` è il filtro di Fréchet della @def:club-frechet, e `Aᶜ` è il complementare di `A`. Gli ultimi due esempi sono le proprietà 4 e 3 della @def:club-filter.

## Ultrafiltri

```lean
example (U : Ultrafilter ℕ) (A : Set ℕ) : A ∈ U ∨ Aᶜ ∈ U :=
  Ultrafilter.mem_or_compl_mem U A

example (U : Ultrafilter (Fin 5)) : ∃ a, U = pure a :=
  Ultrafilter.eq_pure_of_finite U

example (F : Filter ℕ) [F.NeBot] : ∃ U : Ultrafilter ℕ, ↑U ≤ F :=
  Ultrafilter.exists_le F

example (F : Filter ℕ) [F.NeBot] : ↑(Ultrafilter.of F) ≤ F :=
  Ultrafilter.of_le F

example (A : Set ℕ) (h : A.Finite) : A ∉ Filter.hyperfilter ℕ :=
  Filter.notMem_hyperfilter_of_finite h
```

Un `Ultrafilter α` è un filtro con `NeBot` che è minimo nell'ordine di Mathlib, quindi massimo nel nostro. Il primo esempio è la @def:club-ultrafilter. Il secondo è la @prop:club-finite-principal sull'insieme `Fin 5` di cinque punti: `pure a` è l'ultrafiltro principale in `a`. Il terzo è il @thm:club-ultrafilter-exists. Poiché l'ordine è invertito, `↑U ≤ F` afferma che `U` contiene ogni elemento di `F`. `Ultrafilter.of F` indica un ultrafiltro di questo tipo, scelto con `Classical.choice`. `Filter.hyperfilter ℕ` è `Ultrafilter.of` del filtro cofinito: un ultrafiltro non principale su `ℕ`, che non contiene alcun insieme finito.

## Club e insiemi stazionari

Mathlib enuncia le proprietà dei club per un tipo ordinato linearmente `α` in cui ogni insieme non vuoto ha un elemento minimo, la classe `WellFoundedLT α`. Il nostro $\kappa$ è il tipo degli ordinali minori di $\kappa$. `IsClub s` richiede che `s` sia cofinale, cioè non limitato, e chiuso: ogni sottoinsieme diretto di `s` con estremo superiore in `α` ha quell'estremo superiore in `s`. L'ipotesi `Order.cof α ≠ ℵ₀` sostituisce $\operatorname{cf} \kappa > \omega$. `IsStationary s` afferma che `s` interseca ogni club.

```lean
example {α : Type} [LinearOrder α] [WellFoundedLT α] (s t : Set α)
    (h : Order.cof α ≠ Cardinal.aleph0) (hs : IsClub s) (ht : IsClub t) :
    IsClub (s ∩ t) :=
  IsClub.inter h hs ht

example {α : Type} [LinearOrder α] [WellFoundedLT α] (f : α → α)
    (hf : Order.IsNormal f) : IsClub (Set.range f) :=
  hf.isClub_range

example {α : Type} [LinearOrder α] [WellFoundedLT α] (f : α → α)
    (h : Order.cof α ≠ Cardinal.aleph0) (hf : Order.IsNormal f) :
    IsClub (Function.fixedPoints f) :=
  Order.IsNormal.isClub_fixedPoints h hf

example {α : Type} [LinearOrder α] [WellFoundedLT α] [Nonempty α] (s : Set α)
    (h : Order.cof α ≠ Cardinal.aleph0) (hs : IsClub s) : IsStationary s :=
  hs.isStationary h
```

Il primo esempio è il caso di due club del @thm:club-club-filter. Mathlib ha anche `IsClub.sInter` per meno di `Order.cof α` club. Il secondo e il terzo sono la @prop:club-fixed-points: `Order.IsNormal f` afferma che `f` è normale, e `Function.fixedPoints f` è l'insieme dei suoi punti fissi. L'ultimo esempio afferma che ogni club è stazionario.

## Lemma di Fodor

```lean
example {α : Type} [LinearOrder α] [WellFoundedLT α] [IsRegularCardinalOrder α]
    (s : Set α) (f : α → α) (hcof : Order.cof α ≠ Cardinal.aleph0)
    (hs : IsStationary s) (hf : ∀ x ∈ s, f x < x) :
    ∃ a, IsStationary (s ∩ f ⁻¹' {a}) :=
  exists_isStationary_preimage_singleton hcof hs hf
```

Questo è il @thm:club-fodor. La classe `IsRegularCardinalOrder α` afferma che il tipo d'ordine di `α` è un cardinale regolare, e `hcof` che non è $\aleph_0$. L'ipotesi `hf` afferma che `f` è regressiva su `s`, e `s ∩ f ⁻¹' {a}` è l'insieme dei punti di `s` che `f` manda in `a`. Mathlib richiede che `f x < x` per ogni `x ∈ s`. Allora `s` non può contenere il punto minimo di `α`, quindi la nostra condizione $\alpha > 0$ non è necessaria. Non conosciamo in Mathlib un enunciato del @thm:club-ulam.
