---
title: I cardinali come quoziente dei tipi
source: content/F3-set-theory/11-sets-in-lean/02-stl-cardinal.md
source_hash: "2f6f2ecb"
translator: agent
reviewed_by: ""
---

Nel Capitolo 6 il cardinale di un insieme è un ordinale iniziale (@def:crd-cardinal). Mathlib segue un'altra strada, vicina all'idea originale di Cantor: un cardinale è ciò che i tipi equinumerosi hanno in comune. La libreria raggruppa i tipi in classi, e la classe di un tipo è il suo cardinale. La @fig:stl-cardinal-quotient mostra tre di queste classi.

::: figure fig:stl-cardinal-quotient {fig=f3-stl-cardinal-quotient width=0.9}
Tipi raggruppati in classi di equivalenza. I tipi in un ovale sono equivalenti tra loro, come indicano le linee tratteggiate, e quindi hanno lo stesso cardinale. Gli ovali qui sono le classi di $2$, $\aleph_0$ e $2^{\aleph_0}$.
:::

## Universi

I tipi stessi sono termini, quindi anche loro hanno un tipo. Per questo Lean ha una successione di universi.

::: definition def:stl-universe-level (Livello di universo)
Lean ha un universo `Type u` per ogni **livello di universo** `u`, dove i livelli sono $0, 1, 2, \dots$ e le variabili che li rappresentano. Ogni universo è un tipo nell'universo successivo: `Type u : Type (u + 1)`. Un tipo che quantifica su tutti i tipi di `Type u` vive in `Type (u + 1)`.
:::

L'universo `Type 0`, scritto anche `Type`, contiene i tipi della matematica quotidiana, come `ℕ`, `ℝ` e `Set ℕ`. La regola secondo cui `Type u` non è un elemento di sé stesso ha il ruolo della regola di ZFC secondo cui la classe di tutti gli insiemi non è un insieme. La @fig:stl-universes mostra i primi tre universi.

::: figure fig:stl-universes {fig=f3-stl-universes width=0.85}
Gli universi `Type 0`, `Type 1` e `Type 2`. I tipi colorati, `Ordinal.{0}`, `Cardinal.{0}` e `ZFSet.{0}`, sono costruiti a partire da tutti i tipi di `Type 0`, quindi vivono in `Type 1`.
:::

```lean
universe u v
open Cardinal

example : Type (u + 1) := Type u
example : Type (u + 1) := Cardinal.{u}
example (α : Type u) : Cardinal.{u} := #α
```

## Il cardinale di un tipo

Il cardinale di un tipo `α` è `Cardinal.mk α`, scritto `#α`.

::: proposition prop:stl-cardinal-quotient (I cardinali come quoziente)
Per tipi `α` e `β` in `Type u`, la relazione «esiste un'equivalenza `α ≃ β`» è una relazione di equivalenza, e `Cardinal.{u}` è il quoziente di `Type u` rispetto a questa relazione. Quindi $\#\alpha = \#\beta$ se e solo se esiste una biiezione da `α` a `β`. Il tipo `Cardinal.{u}` vive in `Type (u + 1)`.
:::

::: proof
Un'equivalenza `α ≃ β` è una biiezione insieme alla sua inversa. L'identità è un'equivalenza, l'inversa di un'equivalenza è un'equivalenza e due equivalenze si compongono. Quindi la relazione è riflessiva, simmetrica e transitiva. Mathlib definisce `Cardinal.{u}` come il quoziente di `Type u` rispetto a questa relazione, e `#α` come la classe di `α`. Due classi sono uguali esattamente quando i loro tipi sono in relazione, e questo è l'enunciato. Il quoziente è costruito a partire da tutti i tipi di `Type u`, quindi vive in `Type (u + 1)`.
:::

::: lean prop:stl-cardinal-quotient
:::

```lean
example (α β : Type) (e : α ≃ β) : #α = #β := mk_congr e
example (α β : Type) : #α = #β ↔ Nonempty (α ≃ β) := Cardinal.eq
example (n : ℕ) : #(Fin n) = n := mk_fin n
example : #ℕ = ℵ₀ := mk_nat
```

Il secondo esempio è la @prop:stl-cardinal-quotient. L'enunciato `Nonempty (α ≃ β)` afferma che esiste un'equivalenza, senza nominarne una. Il tipo `Fin n` ha gli $n$ elementi $0, \dots, n - 1$, quindi il suo cardinale è il numero naturale $n$, visto come cardinale.

## Sollevamento

Un cardinale di `Cardinal.{0}` e un cardinale di `Cardinal.{1}` hanno tipi diversi, quindi Lean non può confrontarli direttamente. L'applicazione `Cardinal.lift` solleva un cardinale in un universo superiore. Manda `#α` nel cardinale di `ULift α`, una copia di `α` nell'universo superiore.

```lean
example (α : Type u) : Cardinal.lift.{v} #α = #(ULift.{v} α) := (mk_uLift α).symm
example (α : Type u) (β : Type v) :
    Cardinal.lift.{v} #α = Cardinal.lift.{u} #β ↔ Nonempty (α ≃ β) := lift_mk_eq'
example : Cardinal.lift.{1} ℵ₀ = ℵ₀ := lift_aleph0
```

Il secondo esempio confronta tipi in due universi: solleva entrambi i cardinali in un universo comune. Il terzo afferma che $\aleph_0$ è lo stesso in ogni universo.

## Confronto tra cardinali

```lean
example (α β : Type) (f : α → β) (g : β → α)
    (hf : Function.Injective f) (hg : Function.Injective g) :
    ∃ h : α → β, Function.Bijective h :=
  Function.Embedding.schroeder_bernstein hf hg
example (α β : Type) : Nonempty (α ↪ β) ∨ Nonempty (β ↪ α) := Function.Embedding.total α β
example (a b : Cardinal) : a ≤ b ∨ b ≤ a := le_total a b
```

Mathlib ordina i cardinali ponendo $\#\alpha \le \#\beta$ quando esiste un'iniezione da `α` a `β`. Il primo esempio è il teorema di Schröder-Bernstein, quindi questo ordine è antisimmetrico. Il secondo è la confrontabilità degli insiemi, che richiede l'assioma della scelta (@thm:cho-equivalence). Con esso, l'ordine sui cardinali è totale, come afferma il terzo esempio.

::: check chk:stl-cardinal
1. In quale universo vive `Cardinal.{2}`?
2. Perché Lean non può affermare `#ℕ = #(ULift.{1} ℕ)` con i due membri così come sono?
3. Quale teorema di questa sezione usa l'assioma della scelta?
:::
