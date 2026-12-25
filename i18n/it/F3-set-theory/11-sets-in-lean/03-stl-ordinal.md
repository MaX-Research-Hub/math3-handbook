---
title: Gli ordinali come quoziente dei buoni ordinamenti
source: content/F3-set-theory/11-sets-in-lean/03-stl-ordinal.md
source_hash: "ceaa9ffd"
translator: agent
reviewed_by: ""
---

Mathlib costruisce gli ordinali nello stesso modo in cui costruisce i cardinali, e nello stesso modo in cui il Capitolo 3 ha definito i tipi d'ordine (@def:wo-order-type). Un ordinale è ciò che hanno in comune i buoni ordinamenti isomorfi.

## Il tipo di un buon ordinamento

Un buon ordinamento su un tipo `α` è una relazione `r` con un'istanza `IsWellOrder α r`. Il suo ordinale è `Ordinal.type r`.

::: proposition prop:stl-ordinal-quotient (Gli ordinali come quoziente)
Due buoni ordinamenti `r` su `α` e `s` su `β`, con `α` e `β` in `Type u`, hanno lo stesso ordinale se e solo se esiste un isomorfismo d'ordine `r ≃r s`. Il tipo `Ordinal.{u}` è il quoziente dei buoni ordinamenti in `Type u` per isomorfismo d'ordine, e vive in `Type (u + 1)`.
:::

::: proof
L'isomorfismo tra buoni ordinamenti è riflessivo, simmetrico e transitivo, come l'equivalenza tra tipi. Mathlib definisce `Ordinal.{u}` come il quoziente rispetto a questa relazione, e `type r` come la classe di `r`. Due classi sono uguali esattamente quando i loro buoni ordinamenti sono isomorfi. Il quoziente è costruito a partire da tutti i tipi di `Type u`, quindi vive in `Type (u + 1)`.
:::

::: lean prop:stl-ordinal-quotient
:::

```lean
open Ordinal

example {α : Type} (r : α → α → Prop) [IsWellOrder α r] : Ordinal.{0} := type r
example {α β : Type} (r : α → α → Prop) (s : β → β → Prop)
    [IsWellOrder α r] [IsWellOrder β s] :
    type r = type s ↔ Nonempty (r ≃r s) := type_eq
example : type ((· < ·) : ℕ → ℕ → Prop) = ω := type_nat_lt
```

Il secondo esempio è la @prop:stl-ordinal-quotient. Il terzo afferma che l'ordine usuale su $\mathbb{N}$ ha tipo $\omega$.

## Segmenti iniziali

Nel Capitolo 3, ogni ordinale è l'insieme degli ordinali minori, e un elemento $a$ di un buon ordinamento determina il tipo d'ordine del segmento sotto $a$. Mathlib chiama questo ordinale `typein r a`. L'applicazione `enum r` va nella direzione opposta: prende un ordinale minore di `type r` e restituisce l'elemento che occupa quella posizione.

```lean
example {α : Type} (r : α → α → Prop) [IsWellOrder α r] (a : α) :
    typein r a < type r := typein_lt_type r a
example {α : Type} (r : α → α → Prop) [IsWellOrder α r] (a b : α) :
    typein r a < typein r b ↔ r a b := typein_lt_typein r
example {α : Type} (r : α → α → Prop) [IsWellOrder α r] (o : Ordinal) (h : o < type r) :
    typein r (enum r ⟨o, h⟩) = o := typein_enum r h
```

Il primo esempio afferma che un segmento iniziale proprio ha tipo minore, come nella @prop:wo-no-segment-iso. Il secondo afferma che `typein r` è un'immersione dell'ordine `r` negli ordinali, e il terzo che `enum r` è la sua inversa.

## Il paradosso di Burali-Forti

In ZFC, gli ordinali non formano un insieme (@thm:wo-burali-forti). In Lean, gli ordinali di `Type 0` formano un tipo, `Ordinal.{0}`, ma questo vive in `Type 1`. Il paradosso diventa un enunciato sugli universi. Un tipo è `Small.{u}` quando è equivalente a un qualche tipo in `Type u`.

::: proposition prop:stl-not-small (Burali-Forti in Lean)
Il tipo `Ordinal.{u}` non è equivalente a nessun tipo in `Type u`.
:::

::: proof
Supponiamo che `e : Ordinal.{u} ≃ α`, con `α` in `Type u`. Trasportiamo l'ordine degli ordinali su `α` lungo `e`. Si ottiene un buon ordinamento su `α`, e quindi un ordinale $o$ in `Ordinal.{u}`, il tipo di tutti gli ordinali di `Ordinal.{u}`. Gli ordinali minori di $o$ formano un segmento iniziale proprio di questo ordine, e il suo tipo è $o$ stesso, come nella dimostrazione del @thm:wo-burali-forti. Quindi l'ordine è isomorfo a un suo segmento iniziale proprio, il che è impossibile per la @prop:wo-no-segment-iso.
:::

::: lean prop:stl-not-small
:::

```lean
example : Type 1 := Ordinal.{0}
example : ¬ Small.{0} Ordinal.{0} := not_small_ordinal
example : Ordinal.univ.{0, 1} = type ((· < ·) : Ordinal.{0} → Ordinal.{0} → Prop) :=
  type_lt_ordinal.symm
example (c : Cardinal.{0}) : Cardinal.lift.{1} c < Cardinal.univ.{0, 1} := Cardinal.lift_lt_univ c
```

Il secondo esempio è la @prop:stl-not-small per $u = 0$. Gli ultimi due esempi guardano da `Type 1` l'ordine di tutto `Ordinal.{0}`. Il suo tipo è un ordinale di `Ordinal.{1}`, chiamato `Ordinal.univ.{0, 1}`. Allo stesso modo, il cardinale `Cardinal.univ.{0, 1}` di `Cardinal.{1}` è il cardinale di `Cardinal.{0}`, e ogni cardinale di `Cardinal.{0}`, sollevato in `Cardinal.{1}`, è minore di esso. La dimostrazione del Capitolo 3 trova una contraddizione; Lean trova invece un universo più grande.

::: check chk:stl-ordinal
1. Quanto vale `type ((· < ·) : Fin 5 → Fin 5 → Prop)`?
2. Che cosa afferma `Small.{0} α` per un tipo `α`?
3. In quale universo vive `Ordinal.univ.{0, 1}`, e in quale `Ordinal.{0}`?
:::
