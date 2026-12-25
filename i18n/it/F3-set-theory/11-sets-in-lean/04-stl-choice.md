---
title: La scelta in Lean
source: content/F3-set-theory/11-sets-in-lean/04-stl-choice.md
source_hash: "9672b7dd"
translator: agent
reviewed_by: ""
---

In ZFC, la scelta è un assioma tra gli altri (@def:zfc-choice). In Lean è uno dei tre assiomi che Mathlib aggiunge alla teoria dei tipi, e gran parte di Mathlib la usa.

## L'assioma

L'assioma `Classical.choice` prende una dimostrazione del fatto che un tipo non è vuoto e restituisce un elemento del tipo.

```lean
noncomputable example (α : Sort _) (h : Nonempty α) : α := Classical.choice h
example (p : Prop) : p ∨ ¬ p := Classical.em p

noncomputable def pick (s : Set ℕ) (h : s.Nonempty) : ℕ := h.some
example (s : Set ℕ) (h : s.Nonempty) : pick s h ∈ s := h.some_mem
```

Una dimostrazione di `Nonempty α` dice che `α` ha un elemento, ma non dice quale. L'assioma ne indica comunque uno, ed è questo il contenuto della scelta. Il secondo esempio è il principio del terzo escluso. La libreria base di Lean lo dimostra dalla scelta, con il ragionamento di Diaconescu, quindi la logica classica in Lean segue dalla scelta.

Una definizione che usa la scelta non è calcolabile, e Lean ti chiede di scrivere `noncomputable`, come per il primo esempio e per `pick`. La funzione `pick` restituisce un elemento qualsiasi di un insieme non vuoto di naturali, e l'ultimo esempio dice che il valore appartiene all'insieme. Lean non può valutare `pick`, ma può dimostrare fatti su di essa.

## I tre assiomi

Il comando `#print axioms` elenca gli assiomi di cui un teorema dipende, attraverso tutti i lemmi che la sua dimostrazione utilizza.

```lean
theorem two_ne_three : (2 : ℕ) ≠ 3 := by decide
#print axioms two_ne_three

theorem em_example (p : Prop) : p ∨ ¬ p := Classical.em p
#print axioms em_example
```

Per `two_ne_three`, Lean risponde che il teorema non dipende da alcun assioma: `decide` calcola la risposta. Per `em_example`, elenca `propext`, `Classical.choice` e `Quot.sound`. Questi sono i tre assiomi di Mathlib. Il primo dice che enunciati equivalenti sono uguali. Il terzo dice che elementi in relazione hanno la stessa classe in un quoziente, e da esso Lean dimostra che funzioni con valori uguali sono uguali. I quozienti delle Sezioni 11.2, 11.3 e 11.5 si basano su di esso.

## Lemma di Zorn

```lean
example {α : Type} (S : Set (Set α))
    (h : ∀ c ⊆ S, IsChain (· ⊆ ·) c → ∃ ub ∈ S, ∀ s ∈ c, s ⊆ ub) :
    ∃ m, Maximal (· ∈ S) m :=
  zorn_subset S h
#print axioms Function.Embedding.total
```

Il primo esempio è il lemma di Zorn per famiglie di insiemi (@thm:cho-zorn). Il Capitolo 7 ha dimostrato che la scelta, il lemma di Zorn e il teorema del buon ordinamento sono equivalenti in ZF (@thm:cho-equivalence). Mathlib assume la scelta, quindi dimostra gli altri due risultati e non enuncia l'equivalenza. L'ultima riga mostra che la confrontabilità dei tipi, dalla Sezione 11.2, usa tutti e tre gli assiomi.

::: check chk:stl-choice
1. Perché la definizione di `pick` deve essere segnata `noncomputable`?
2. Indica i tre assiomi che `#print axioms` mostra per la maggior parte dei teoremi di Mathlib.
3. Una dimostrazione con `decide` di un enunciato sui numeri naturali usa la scelta?
:::
