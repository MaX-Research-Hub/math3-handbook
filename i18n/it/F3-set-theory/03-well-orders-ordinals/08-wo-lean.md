---
title: Buoni ordinamenti e ordinali in Lean
source: content/F3-set-theory/03-well-orders-ordinals/08-wo-lean.md
source_hash: "314193ec"
translator: agent
reviewed_by: ""
---

Questa sezione mostra come Lean e Mathlib enunciano i risultati principali di questo capitolo. Come in F1, puoi leggerla senza eseguire Lean, e il testo spiega ogni riga. Tutti i listati sono stati verificati con Lean 4 e Mathlib.

Mathlib lavora con tipi dove questo capitolo lavora con insiemi, e con una relazione `r : α → α → Prop` su un tipo `α` dove abbiamo scritto $<$ su $W$. Gli ordinali di Mathlib non sono gli insiemi di von Neumann: sono i buoni ordinamenti a meno di isomorfismo, come nella @sec:wo-order-types. Gli ordinali di von Neumann compaiono comunque, dentro il modello di ZFC di Mathlib, alla fine della sezione.

## Buoni ordinamenti

La classe `IsWellOrder α r` afferma che `r` è un ordine lineare stretto su `α` ed è ben fondata. Una relazione è ben fondata quando ogni insieme non vuoto ha un elemento sotto cui non c'è nulla. Per un ordine lineare questo corrisponde a un elemento minimo, quindi la classe dice ciò che afferma la @def:wo-well-order.

```lean
example : IsWellOrder ℕ (· < ·) := inferInstance

example : ¬ WellFounded ((· < ·) : ℤ → ℤ → Prop) := by
  intro h
  obtain ⟨m, -, hm⟩ := h.has_min Set.univ ⟨0, trivial⟩
  exact hm (m - 1) trivial (by omega)
```

La prima riga chiede a Lean di trovare la dimostrazione che `<` ordina bene $\mathbb{N}$, e `inferInstance` la trova nella libreria. Questo è il principio di buon ordinamento di F1. Il secondo esempio è il punto 1 dell'@ex:wo-not-well, in una forma senza sottoinsieme: l'intero insieme $\mathbb{Z}$ non ha elemento minimo. Supponiamo che `h` dica che `<` è ben fondata su `ℤ`. Il lemma `h.has_min` applicato all'insieme di tutti gli interi, che è non vuoto perché contiene 0, dà un intero `m` e una dimostrazione `hm` del fatto che nessun elemento dell'insieme è minore di `m`. Ma `m - 1` sta nell'insieme ed è minore di `m`, e la tattica `omega` dimostra `m - 1 < m`. Quindi `hm` dà una contraddizione.

## Confronto tra buoni ordinamenti

Mathlib scrive un'immersione come segmento iniziale come `InitialSeg r s`, oppure `r ≼i s`. È un'iniezione crescente di `α` in `β` la cui immagine è un segmento iniziale di `β`, che può essere tutto `β`. Quindi `Nonempty (InitialSeg r s)` è la relazione $A \preceq B$ della @sec:wo-comparison. Mathlib dimostra il @thm:wo-comparison attraverso l'ordine sugli ordinali, e il listato seguente ricava il teorema da esso.

```lean
open Ordinal in
example {α β : Type} (r : α → α → Prop) (s : β → β → Prop)
    [IsWellOrder α r] [IsWellOrder β s] :
    Nonempty (InitialSeg r s) ∨ Nonempty (InitialSeg s r) := by
  rcases le_total (type r) (type s) with h | h
  · exact Or.inl (type_le_iff.mp h)
  · exact Or.inr (type_le_iff.mp h)

example {α β : Type} (r : α → α → Prop) (s : β → β → Prop)
    [IsWellOrder α r] [IsWellOrder β s] (f g : InitialSeg r s) : f = g :=
  Subsingleton.elim f g
```

Qui `type r` è l'ordinale del buon ordinamento `r`, il suo tipo d'ordine nel senso della @def:wo-order-type. Gli ordinali sono linearmente ordinati in Mathlib, e `le_total` dà $\operatorname{type}(r) \le \operatorname{type}(s)$ o il viceversa. Il lemma `type_le_iff` afferma che $\operatorname{type}(r) \le \operatorname{type}(s)$ vale esattamente quando esiste un'immersione come segmento iniziale di `r` in `s`. Il comando `rcases` suddivide i due casi, e `Or.inl` e `Or.inr` scelgono il lato.

Il secondo esempio è la parte di unicità del teorema, che contiene la @prop:wo-iso-unique. Mathlib dimostra che il tipo delle immersioni come segmento iniziale di `r` in `s` ha al più un elemento. Il nome per un tale tipo è `Subsingleton`, e `Subsingleton.elim` afferma che due suoi elementi qualsiasi sono uguali.

## Tipi d'ordine, segmenti e limiti

```lean
open Ordinal in
example : type ((· < ·) : ℕ → ℕ → Prop) = ω := type_nat_lt

open Ordinal in
example {α : Type} (r : α → α → Prop) [IsWellOrder α r] (a : α) :
    typein r a < type r :=
  typein_lt_type r a

open Ordinal in
example (o : Ordinal) : o = 0 ∨ o ∈ Set.range Order.succ ∨ Order.IsSuccLimit o :=
  zero_or_succ_or_isSuccLimit o

open Ordinal in
example : Order.IsSuccLimit ω := isSuccLimit_omega0
```

La prima riga afferma che il tipo di $\mathbb{N}$ è $\omega$, come nell'@ex:wo-order-types. La funzione `typein r a` è il tipo d'ordine del segmento sotto `a`, l'ordinale $\operatorname{type}(W_a)$ dell'@eq:wo-typein, e il secondo esempio afferma che è minore del tipo dell'ordine intero. La sua inversa è `Ordinal.enum r`, che prende un ordinale minore di `type r` e lo manda all'elemento di `α` in quella posizione.

Il terzo esempio è la @prop:wo-three-kinds. Un ordinale è `0`, oppure appartiene all'immagine della funzione successore `Order.succ`, oppure è un limite. Il nome di Mathlib per un limite è `Order.IsSuccLimit`, definito per qualsiasi ordine: un elemento che non è minimo e non ha un elemento immediatamente sotto. Il quarto esempio afferma che $\omega$ è un limite, il punto 1 dell'@ex:wo-limits.

## Ordinali di von Neumann e Burali-Forti

Mathlib ha un modello di ZFC dentro Lean, il tipo `ZFSet`, e in esso `ZFSet.IsOrdinal x` afferma che `x` è un ordinale di von Neumann come nella @def:wo-ordinal. L'applicazione `Ordinal.toZFSet` manda ogni ordinale di Mathlib nel suo insieme di von Neumann.

```lean
example (x y : ZFSet) (hx : x.IsOrdinal) (hy : y ∈ x) : y.IsOrdinal :=
  hx.mem hy

example (x : ZFSet) (hx : x.IsOrdinal) : x.IsTransitive :=
  hx.isTransitive

example (a b : Ordinal) : a.toZFSet ∈ b.toZFSet ↔ a < b :=
  Ordinal.toZFSet_mem_toZFSet_iff

example : ¬ Small.{0} Ordinal.{0} := not_small_ordinal
```

Il primo esempio è il punto 1 della @prop:wo-ordinal-elements: un elemento di un ordinale è un ordinale. Il secondo afferma che un ordinale è un insieme transitivo. Il terzo afferma che l'ordine sugli ordinali di Mathlib è l'appartenenza tra i loro insiemi di von Neumann, l'enunciato $\alpha < \beta \iff \alpha \in \beta$ della @prop:wo-ordinal-trichotomy.

L'ultima riga è il paradosso di Burali-Forti, il @thm:wo-burali-forti. Lean non ha classi proprie. Ha invece una gerarchia di universi: i tipi dell'universo 0 hanno il ruolo degli insiemi, e `Ordinal.{0}`, gli ordinali dei buoni ordinamenti su tali tipi, è un tipo dell'universo 1. `Small.{0} Ordinal.{0}` direbbe che questi ordinali sono in biiezione con qualche tipo dell'universo 0. Il lemma `not_small_ordinal` afferma che non lo sono: gli ordinali degli insiemi non formano un insieme.
