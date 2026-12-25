---
title: Quantificatori in Lean
source: content/F2-logic/06-first-order-deduction/08-fnd-lean.md
source_hash: "f4a4f40b"
translator: agent
reviewed_by: ""
---

## Le regole dei quantificatori come tattiche {#sec:fnd-lean-link link=F4}

Questa sezione collega il capitolo a F4 e il resto del libro non dipende da essa. In Lean un enunciato $\forall x \, P(x)$ su un tipo `α` è il [[dependent-function-type|tipo di funzione dipendente]] `∀ x : α, P x` (@def:typ-dependent-function-type): una dimostrazione è una funzione che prende un elemento `x` e restituisce una dimostrazione di `P x`. Una dimostrazione di `∃ x, P x` è una coppia di un elemento e di una dimostrazione per esso. Le regole di questo capitolo diventano modi per costruire questi termini, come quelle del Capitolo 3 nella sua sezione su Lean. La tabella dà il termine (@def:tac-term-proof) e la tattica (@def:tac-tactic-proof) per ogni regola.

| Regola | Termine Lean | Tattica Lean |
| --- | --- | --- |
| ${\forall}\mathrm{I}$ | `fun x => ...` | `intro x` |
| ${\forall}\mathrm{E}$ | `h t` per `h : ∀ x, P x` | `exact h t`, `specialize h t` |
| ${\exists}\mathrm{I}$ | `⟨t, hp⟩` per `hp : P t` | `exact ⟨t, hp⟩`, `use t` (Mathlib) |
| ${\exists}\mathrm{E}$ | `Exists.elim h fun x hx => ...` | `obtain ⟨x, hx⟩ := h` |
| ${=}\mathrm{I}$ | `rfl` | `rfl` |
| ${=}\mathrm{E}$ | `h ▸ hp` per `h : t = u` | `rw [h]` |

Ecco la derivazione della @fig:fnd-opening e la derivazione della @prop:fnd-exchange, la prima come termine e la seconda come dimostrazione con tattiche:

```lean
theorem forall_and_left' (α : Type) (P Q : α → Prop) : (∀ x, P x ∧ Q x) → ∀ x, P x :=
  fun h1 x => (h1 x).left

theorem exchange (α : Type) (R : α → α → Prop) : (∃ x, ∀ y, R x y) → ∀ y, ∃ x, R x y := by
  intro h y
  obtain ⟨x, hx⟩ := h
  exact ⟨x, hx y⟩
```

Nel primo termine, `fun h1` è ${\to}\mathrm{I}$ con etichetta 1, `fun x` è ${\forall}\mathrm{I}$, `h1 x` è ${\forall}\mathrm{E}$ con il termine $x$, e `.left` è ${\wedge}\mathrm{E}$. Nella seconda dimostrazione, `intro h y` dà ${\to}\mathrm{I}$ e ${\forall}\mathrm{I}$, `obtain` è ${\exists}\mathrm{E}$, `hx y` è ${\forall}\mathrm{E}$, e la coppia è ${\exists}\mathrm{I}$. Il comando `#print axioms` riporta che nessuna delle due dimostrazioni dipende da un assioma.

## Perché Lean non ha un test sulla variabile propria

Lean controlla queste dimostrazioni senza un test separato della condizione sulla variabile propria, perché la condizione vale per il modo in cui i termini sono costruiti. Ogni termine è formato in un contesto, una lista delle variabili e delle ipotesi visibili in quel punto. Il termine `fun x => b` aggiunge una nuova variabile `x` al contesto di `b`. Le ipotesi che erano nel contesto prima sono state formate prima che `x` esistesse, quindi non possono menzionarlo: un'ipotesi aperta non può avere $x$ libera. Se il contesto ha già una variabile di nome `x`, la nuova è una variabile diversa con lo stesso nome, e Lean mostra la vecchia come `x✝`.

Per ${\exists}\mathrm{E}$, il tipo di `Exists.elim` è `(∃ x, p x) → (∀ a, p a → b) → b`. L'obiettivo `b` è fissato prima che il testimone `a` esista, quindi `b` non può menzionarlo, il che è la condizione che $x$ non sia libera in $\psi$. Una dimostrazione con tattiche che cerca di far uscire il testimone non vale, perché `obtain` introduce il testimone solo per il resto dell'obiettivo corrente.

## Il bevitore in Lean

La formula del bevitore della @prop:fnd-drinker ha bisogno di due cose che nel calcolo sono implicite. Un tipo Lean può essere vuoto, e per il tipo vuoto la formula è falsa, quindi l'enunciato assume `[Nonempty α]`. La dimostrazione è classica, e `Classical.not_forall` è il punto 1 della @prop:fnd-quantifier-negation per la logica di Lean:

```lean
theorem drinker (α : Type) [Nonempty α] (D : α → Prop) : ∃ x, D x → ∀ y, D y := by
  by_cases h : ∀ y, D y
  · obtain ⟨a⟩ := ‹Nonempty α›
    exact ⟨a, fun _ => h⟩
  · obtain ⟨y, hy⟩ := Classical.not_forall.mp h
    exact ⟨y, fun hd => absurd hd hy⟩
```

I due casi di `by_cases` sono i due alberi della @fig:fnd-drinker, e `#print axioms drinker` elenca `Classical.choice`. Questi sono teoremi sulle proposizioni di Lean, non sulle formule di questo capitolo, come nella sezione su Lean del Capitolo 3. Una dimostrazione in Lean che una formula è derivabile nel nostro calcolo richiede il calcolo come definizione induttiva sulle formule, cosa che F4 non fornisce.
