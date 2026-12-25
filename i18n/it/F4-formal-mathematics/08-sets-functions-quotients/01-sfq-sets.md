---
title: Gli insiemi come predicati
source: content/F4-formal-mathematics/08-sets-functions-quotients/01-sfq-sets.md
source_hash: "f20072aa"
translator: agent
reviewed_by: ""
---

Il Capitolo 4 di F1 ha trattato un insieme come una raccolta di oggetti, con la relazione di appartenenza come nozione fondamentale. Lean non ha una nozione separata di insieme. Un insieme di numeri naturali è una proprietà dei numeri naturali: vale per gli elementi e non vale per gli altri. Questa sezione mostra come Mathlib costruisce gli insiemi su questa idea, e come le identità di F1 diventano dimostrazioni brevi.

## Un insieme è un predicato su un tipo

Al pin di questo libro, Mathlib definisce `Set` come una struttura con un solo campo:

```lean
#print Set
```

```text
structure Set.{u} (α : Type u) : Type u
number of parameters: 1
fields:
  Set.Mem : α → Prop
constructor:
  Set.ofPred.{u} {α : Type u} (Mem : α → Prop) : Set α
```

::: definition def:sfq-set-as-predicate (Un insieme come predicato) {lean="none: the structure Set of Mathlib, printed above"}
Per un tipo `α`, un **insieme come predicato** su `α` è un termine `s : Set α`. Esso contiene un predicato `s.Mem : α → Prop`, e `x ∈ s` significa `s.Mem x`. La scrittura per proprietà caratteristica `{x | p x}` è `Set.ofPred p`.
:::

Ogni insieme vive in un tipo. L'insieme dei numeri pari è un termine di `Set ℕ`, e tutti i suoi elementi sono numeri naturali. Non esiste un insieme che contenga sia il numero 1 sia l'insieme $\{1\}$, come in F1, poiché `1 : ℕ` e `{1} : Set ℕ` hanno tipi diversi. F3 costruisce la matematica sugli insiemi nel modo opposto, con la relazione di appartenenza come unica nozione fondamentale.

La @fig:sfq-opening all'inizio di questo capitolo disegna un insieme in tre modi: come regione del tipo, come predicato e come tipo a sé stante (Sezione 8.5).

Le versioni più vecchie di Mathlib, e molti testi su Lean, definiscono `Set α` come il tipo funzione `α → Prop` stesso. Allora un insieme può essere applicato a un elemento, e `s x` è lo stesso di `x ∈ s`. Al pin, `s x` è un errore:

```text
error: Function expected at
  s
but this term has type
  Set α

Note: Expected a function because this term is being applied to the argument
  x
```

Scrivi `x ∈ s` al posto di `s x`. L'idea è la stessa in entrambe le versioni: un insieme è un predicato, e dare un insieme è dare la proprietà dei suoi elementi.

## Appartenenza e proprietà caratteristica

L'appartenenza a `{x | p x}` è `p x` per definizione, quindi una dimostrazione di `p x` è una dimostrazione di appartenenza:

```lean
example : (4 : ℕ) ∈ {x : ℕ | Even x} := ⟨2, rfl⟩
example : (4 : ℕ) ∈ {x : ℕ | Even x} := by decide
example (p : ℕ → Prop) (x : ℕ) : (x ∈ {y | p y}) = p x := rfl
```

La prima dimostrazione usa la definizione di `Even 4` come `∃ r, 4 = r + r`. Il lemma che trasforma l'appartenenza a un insieme dato da una proprietà nella proprietà stessa è `Set.mem_ofPred_eq`. Il suo vecchio nome `Set.mem_setOf_eq` funziona ancora al pin, con un avviso che dice che è deprecato:

```text
warning: `Set.mem_setOf_eq` has been deprecated: Use `Set.mem_ofPred_eq` instead
```

Questa è la situazione della Sezione 6.6: uno strumento o un libro che usa un'altra versione di Mathlib può dare un nome diverso da quello del pin. Qui l'avviso indica il nuovo lemma.

## Inclusione, unione, intersezione

Le operazioni di F1 sono definite dalla logica dei loro elementi. Ogni riga qui sotto è dimostrata con `Iff.rfl`, quindi ognuna vale per definizione:

```lean
example (α : Type) (s t : Set α) (x : α) : x ∈ s ∪ t ↔ x ∈ s ∨ x ∈ t := Iff.rfl
example (α : Type) (s t : Set α) (x : α) : x ∈ s ∩ t ↔ x ∈ s ∧ x ∈ t := Iff.rfl
example (α : Type) (s : Set α) (x : α) : x ∈ sᶜ ↔ x ∉ s := Iff.rfl
example (α : Type) (s t : Set α) : s ⊆ t ↔ ∀ x, x ∈ s → x ∈ t := Iff.rfl
```

Il complementare `sᶜ` è preso nel tipo `α`. In F1 un complementare richiede un insieme universo; qui il tipo è l'universo. L'intero tipo è `Set.univ : Set α`, e l'insieme vuoto è `∅`.

Per dimostrare `s ⊆ t`, prendi un elemento e una dimostrazione che appartiene a `s`:

```lean
example (α : Type) (s t : Set α) : s ∩ t ⊆ s ∪ t := by
  intro x hx
  exact Or.inl hx.1
```

La dimostrazione `hx : x ∈ s ∩ t` è una dimostrazione di una congiunzione, quindi `hx.1 : x ∈ s`. Poi `Or.inl` dà la parte sinistra della disgiunzione `x ∈ s ∨ x ∈ t`.

## Estensionalità e le identità di F1

Due insiemi sono uguali quando hanno gli stessi elementi. In Lean questo è il lemma `Set.ext`:

```lean
#check @Set.ext
```

```text
@Set.ext : ∀ {α : Type u_1} {a b : Set α}, (∀ (x : α), x ∈ a ↔ x ∈ b) → a = b
```

La tattica `ext x` lo applica e introduce `x`. Allora l'obiettivo è un'equivalenza su un elemento, e la logica del Capitolo 3 la dimostra. Ecco la legge distributiva, la @prop:distributive-sets, dimostrata prima a mano:

```lean
example (α : Type) (s t u : Set α) : s ∩ (t ∪ u) = (s ∩ t) ∪ (s ∩ u) := by
  ext x
  constructor
  · rintro ⟨hs, ht | hu⟩
    · exact Or.inl ⟨hs, ht⟩
    · exact Or.inr ⟨hs, hu⟩
  · rintro (⟨hs, ht⟩ | ⟨hs, hu⟩)
    · exact ⟨hs, Or.inl ht⟩
    · exact ⟨hs, Or.inr hu⟩
```

I pattern di `rintro` scompongono le dimostrazioni: `⟨hs, ht | hu⟩` divide una congiunzione e poi una disgiunzione in due casi. La dimostrazione segue quella di F1 riga per riga. Quando la logica è di routine, le tattiche del Capitolo 7 la fanno:

```lean
example (α : Type) (s t u : Set α) : s ∩ (t ∪ u) = (s ∩ t) ∪ (s ∩ u) := by
  ext x
  simp only [Set.mem_inter_iff, Set.mem_union]
  tauto

example (α : Type) (s t : Set α) : (s ∪ t)ᶜ = sᶜ ∩ tᶜ := by
  ext x
  simp
```

Il primo `simp only` trasforma le appartenenze in `∧` e `∨`, e `tauto` dimostra l'enunciato di logica proposizionale che resta. La legge di De Morgan richiede solo `simp`. Mathlib ha ciascuna di queste leggi come lemma, per esempio `Set.inter_union_distrib_left` e `Set.compl_union`, e il Capitolo 6 mostra come trovarle.

Perché `Set.ext` vale? Un insieme è una struttura con un solo campo, quindi due insiemi sono uguali quando i loro predicati sono uguali. Due predicati sono uguali quando sono uguali in ogni `x`, e due enunciati in `x` sono uguali quando sono equivalenti. Questi due passi sono l'estensionalità delle funzioni e delle proposizioni, l'argomento della Sezione 8.7. Lean dice che `Set.ext` usa due assiomi:

```lean
#print axioms Set.ext
```

```text
'Set.ext' depends on axioms: [propext, Quot.sound]
```

::: check chk:sfq-sets
1. Qual è il tipo di `{x : ℕ | x < 5}`, e qual è l'enunciato `3 ∈ {x : ℕ | x < 5}` per definizione?
2. Perché in Lean non esiste un insieme che contenga sia `1` sia `{1}`?
3. Dopo `ext x` su un obiettivo `s = t` con `s t : Set α`, qual è il nuovo obiettivo?
:::
