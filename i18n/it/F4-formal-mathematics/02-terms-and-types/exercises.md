---
title: Esercizi
source: content/F4-formal-mathematics/02-terms-and-types/exercises.md
source_hash: "3b7180e4"
translator: agent
reviewed_by: ""
---

::: exercise exr:typ-check-ten {level=1 lean=true}
Scrivi il tipo di ogni termine. Poi verifica le tue risposte con `#check`.

```lean
#check 7
#check (7 : ℤ) - 10
#check (1, (2 : ℝ))
#check [true, false]
#check fun (n : ℕ) => n = 0
#check ∃ n : ℕ, n > 3
#check @Nat.succ
#check (Nat.succ, Nat.pred)
#check ℕ × Bool
#check Fin
```
:::

::: exercise exr:typ-five-funs {level=1 lean=true}
Scrivi ogni funzione con `fun` e verificala con `#eval` su due valori. (a) La funzione $x \mapsto 3x + 1$ su `ℤ`. (b) La funzione che scambia le due componenti di una coppia in `ℕ × Bool`. (c) La funzione che prende `f : ℕ → ℕ` e restituisce `f 0 + f 1`. (d) La composizione $g \circ f$ per `f g : ℕ → ℕ`, come funzione di `f` e `g`. (e) La funzione che manda `n` nella lista `[n, n, n]`.
:::

::: exercise exr:typ-tautologies {level=1 lean=true}
Dimostra ogni enunciato con un termine, senza tattiche.

```lean
example (p q : Prop) : p → q → p := sorry
example (p q : Prop) : p ∧ q → p ∨ q := sorry
example (p q r : Prop) : (p → q → r) → (p → q) → p → r := sorry
example (p : Prop) : ¬(p ∧ ¬p) := sorry
example (p q : Prop) : (p ∨ q) ∧ ¬p → q := sorry
```
:::

::: exercise exr:typ-universe-of {level=1 lean=true}
Indica il tipo di ogni termine: `Bool`, `Bool → Prop`, `Prop → Bool`, `Type → Type`, `∀ n : ℕ, n = n`, `List Prop`, `List Type`. Per quali di essi il tipo è `Prop`, e perché?
:::

::: exercise exr:typ-curry {level=2 lean=true}
Dimostra con un termine che `(p ∧ q → r) ↔ (p → q → r)`. Poi spiega che legame c'è tra questa equivalenza e la forma a frecce di una funzione di due argomenti nella @sec:typ-functions.
:::

::: exercise exr:typ-de-morgan {level=2 lean=true}
Dimostra come termini le tre leggi di de Morgan qui sotto. La terza richiede il terzo escluso: parti da `(Classical.em p).elim`.

```lean
example (p q : Prop) : ¬(p ∨ q) ↔ ¬p ∧ ¬q := sorry
example (p q : Prop) : ¬p ∨ ¬q → ¬(p ∧ q) := sorry
example (p q : Prop) : ¬(p ∧ q) → ¬p ∨ ¬q := sorry
```
:::

::: exercise exr:typ-exists {level=2 lean=true}
Dimostra con termini. Poi spiega perché il viceversa del primo enunciato è falso, con un esempio di `P` e `Q`.

```lean
example (P Q : ℕ → Prop) : (∃ x, P x ∧ Q x) → (∃ x, P x) ∧ (∃ x, Q x) := sorry
example (P : ℕ → Prop) : (¬∃ x, P x) ↔ ∀ x, ¬P x := sorry
```
:::

::: exercise exr:typ-compose {level=2 lean=true}
Definisci `compose {α β γ : Type} (g : β → γ) (f : α → β) : α → γ`. Trova il tipo di `@compose` e indica quali argomenti sono impliciti e perché Lean riesce a trovarli.
:::

::: exercise exr:typ-tree-size {level=2 lean=true}
Per il tipo `BTree` della @sec:typ-inductive, definisci `BTree.size`, il numero di nodi `node`. Dimostra che `t.mirror.size = t.size` per ogni albero `t`, per induzione su `t`.
:::

::: exercise exr:typ-append {level=2 lean=true}
Per il tipo `MyList` della @sec:typ-inductive, definisci `append : MyList α → MyList α → MyList α` per ricorsione sulla prima lista. Dimostra che `append nil l = l` e che `append l nil = l`. Quale delle due dimostrazioni è `rfl`, e perché?
:::

::: exercise exr:typ-option {level=2 lean=true}
Definisci `head? : List α → Option α`, che restituisce il primo termine di una lista, oppure `none` per la lista vuota. Poi dimostra che `head? (a :: l) = some a`, e che `head? l = none` esattamente quando `l = []`.
:::

::: exercise exr:typ-rfl-or-not {level=2 lean=true}
Per ogni equazione con `n : ℕ`, stabilisci se `rfl` la dimostra, e verifica con Lean: (a) `n + 1 = Nat.succ n`; (b) `1 + n = Nat.succ n`; (c) `n * 0 = 0`; (d) `0 * n = 0`; (e) `n * 1 = n`; (f) `2 * 3 = 6`; (g) `[1, 2] ++ [3] = [1, 2, 3]`. Per ciascuna che non è `rfl`, trova il lemma di Mathlib che la dimostra.
:::

::: exercise exr:typ-add-left {level=3 lean=true source=buzzard2023}
Ecco il tipo `MyNat` di F1, nella @sec:numbers-in-lean, con la sua addizione definita per ricorsione sul secondo argomento, e una seconda addizione `add'` definita per ricorsione sul primo argomento.

```lean
inductive MyNat where
  | zero : MyNat
  | succ (n : MyNat) : MyNat

namespace MyNat

def add : MyNat → MyNat → MyNat
  | m, zero => m
  | m, succ n => succ (add m n)

def add' : MyNat → MyNat → MyNat
  | zero, n => n
  | succ m, n => succ (add' m n)

theorem add'_eq_add (m n : MyNat) : add' m n = add m n := sorry

end MyNat
```

Dimostra `add'_eq_add`. Prima trova quali equazioni di ciascuna funzione valgono per `rfl`.
:::

::: exercise exr:typ-even {level=3 lean=true}
Definisci i numeri pari come famiglia induttiva:

```lean
inductive Ev : ℕ → Prop where
  | zero : Ev 0
  | step (n : ℕ) : Ev n → Ev (n + 2)

theorem ev_iff (n : ℕ) : Ev n ↔ n % 2 = 0 := sorry
```

Dimostra `ev_iff`. Per la direzione da sinistra a destra, usa l'induzione sulla dimostrazione di `Ev n`. Per l'altra direzione, usa un'induzione forte su `n`, oppure prima dimostra `Ev (2 * k)` per ogni `k`.
:::

::: exercise exr:typ-btree-rec {level=3 lean=true}
Scrivi la funzione `BTree.sum` della @sec:typ-inductive usando il ricursore `BTree.rec` al posto dei casi, e dimostra che le due definizioni coincidono su ogni albero. Usa `#check @F4.BTree.rec` per vedere gli argomenti del ricursore.
:::

::: exercise exr:typ-ackermann {level=4 lean=true source=avigad2024tpil}
La funzione di Ackermann è definita da $A(0, n) = n + 1$, $A(m + 1, 0) = A(m, 1)$ e $A(m + 1, n + 1) = A(m, A(m + 1, n))$. Definiscila in Lean. L'ultima chiamata non è su un secondo argomento più piccolo, quindi Lean ha bisogno di una misura: usa `termination_by` con la coppia dei due argomenti, ordinata prima dal primo e poi dal secondo. Spiega perché questo ordine sulle coppie non ha catene infinite che decrescono a ogni passo, e verifica che ciascuna delle tre chiamate ricorsive decresce in esso.
:::

::: exercise exr:typ-girard {level=4 source=hurkens1995}
Spiega a parole i passi del paradosso di Girard in una teoria dei tipi con `U : U`, dopo Hurkens. Che cosa fa la parte della collezione di tutti gli ordini ben fondati, e dove entra `U : U`? Confronta con il paradosso di Burali-Forti nella teoria degli insiemi.
:::

::: exercise exr:typ-go-checker {level=2 compute=true}
Esegui il verificatore di tipi `examples/F4/stlc` su dieci termini: cinque che dimostrano tautologie a tua scelta, e cinque che falliscono. Per ogni fallimento, prevedi il messaggio prima di eseguire il programma. Poi aggiungi il termine per `(p → q) → (p × r) → (q × r)` ai test.
:::
