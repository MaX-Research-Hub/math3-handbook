---
title: I quantificatori in Lean
source: content/F1-proofs/02-quantifiers/06-quantifiers-in-lean.md
source_hash: "5a6e390a"
translator: agent
reviewed_by: ""
---

Nella @sec:lean una dimostrazione di $p \wedge q$ era una coppia, e una dimostrazione di $p \Rightarrow q$ era una macchina che trasforma una dimostrazione di $p$ in una dimostrazione di $q$. I quantificatori seguono la stessa idea. Una dimostrazione di «per ogni» è una macchina che prende un oggetto e restituisce una dimostrazione su di esso. Una dimostrazione di «esiste» è una coppia formata da un testimone e una dimostrazione sul testimone. Questa sezione mostra entrambi in poche righe di Lean. Come sempre, le righe servono per la lettura. Puoi digitarle nell'editor web per vedere Lean accettarle.

## «Per ogni» è una funzione

In Lean, $\forall n \in \mathbb{N}, \; P(n)$ si scrive `∀ n : ℕ, P n`. Lean scrive `P n` con uno spazio al posto di $P(n)$, e i due punti dicono dove abita la lettera. Digiti `∀` come `\forall` e `ℕ` come `\N`. Ecco un enunciato con la sua dimostrazione:

```lean
example : ∀ n : ℕ, n + 0 = n := fun n => rfl
```

La dimostrazione `fun n => rfl` è una funzione. Dato un numero naturale `n`, restituisce `rfl`, una dimostrazione di `n + 0 = n` per calcolo. Questa è la dimostrazione della @sec:for-all-there-exists per un enunciato con «per ogni»: prendi un `n` arbitrario e dimostra l'affermazione per esso. In Lean l'oggetto arbitrario è l'ingresso della funzione. La @fig:quant-lean-forall disegna una dimostrazione `h` di `∀ n, P n` come una macchina che invia ogni numero a una dimostrazione.

::: figure fig:quant-lean-forall {fig=f1-lean-forall width=0.75}
Una dimostrazione `h` di $\forall n, \; P\,n$ è una funzione: invia ogni numero naturale $n$ a una dimostrazione di $P\,n$. Una dimostrazione di $\exists n, \; n \cdot n = 49$ è una coppia formata da un testimone, 7, e una dimostrazione che il testimone funziona.
:::

Per usare una dimostrazione di «per ogni», applicala a un oggetto, come applichi una funzione a un numero. Se `h` dimostra `∀ n : ℕ, 0 < n + 1`, allora `h 5` dimostra `0 < 5 + 1`:

```lean
example (h : ∀ n : ℕ, 0 < n + 1) : 0 < 5 + 1 := h 5
```

## «Esiste» è una coppia

Una dimostrazione di `∃ n : ℕ, P n` è una coppia tra parentesi angolari: prima il testimone, poi una dimostrazione che il testimone ha la proprietà.

```lean
example : ∃ n : ℕ, n * n = 49 := ⟨7, rfl⟩
```

Il testimone è 7, e `rfl` dimostra `7 * 7 = 49` per calcolo. Per usare una dimostrazione `h` di «esiste», smonta la coppia. La riga `let ⟨n, hn⟩ := h` dà un nome `n` al testimone e un nome `hn` alla sua dimostrazione. Non sai nulla su `n` se non ciò che dice `hn`. Ecco la @prop:exists-forall-implies-forall-exists in Lean, per un predicato `P` di due lettere su due domini qualsiasi `α` e `β`:

```lean
theorem exists_forall_imp {α β : Type} (P : α → β → Prop)
    (h : ∃ y, ∀ x, P x y) : ∀ x, ∃ y, P x y :=
  let ⟨y, hy⟩ := h
  fun x => ⟨y, hy x⟩
```

Leggila come la dimostrazione a parole. Da `h` otteniamo il testimone `y` e una dimostrazione `hy` di `∀ x, P x y`. Ora dobbiamo dimostrare `∀ x, ∃ y, P x y`, quindi diamo una funzione di `x`. Per ogni `x` restituisce la coppia del testimone `y` e della dimostrazione `hy x` di `P x y`. Il testimone `y` è lo stesso per ogni `x`. È la carta maestra della pagina iniziale.

Il gioco dell'@ex:quant-game-integers è anch'esso una riga breve. La regola del Sostenitore, rispondere $-x$, è la funzione nella dimostrazione, e `by ring` controlla l'identità algebrica $x + (-x) = 0$:

```lean
example : ∀ x : ℤ, ∃ y : ℤ, x + y = 0 := fun x => ⟨-x, by ring⟩
```

## La negazione e `push Not`

Mathlib ha la regola di scambio della @sec:negating-quantifiers con i nomi `not_forall` e `not_exists`:

```lean
example (P : ℕ → Prop) : (¬ ∀ n, P n) ↔ ∃ n, ¬ P n := not_forall

example (P : ℕ → Prop) : (¬ ∃ n, P n) ↔ ∀ n, ¬ P n := not_exists
```

Per enunciati più lunghi, Mathlib ha una tattica, `push Not`, che spinge ogni `¬` il più possibile verso l'interno, applicando la regola di scambio a ogni quantificatore. Nelle versioni più vecchie di Mathlib questa tattica si chiama `push_neg`. Una tattica è un comando che modifica l'obiettivo, cioè l'enunciato che resta da dimostrare. La parola `by` avvia un elenco di tattiche. Ecco una dimostrazione che non tutti i numeri naturali sono minori di 5:

```lean
example : ¬ ∀ n : ℕ, n < 5 := by
  push Not
  exact ⟨5, le_refl 5⟩
```

Dopo `push Not` l'obiettivo è `∃ n, 5 ≤ n`. La riga `exact` dà la coppia: il testimone 5 e la dimostrazione `le_refl 5` di `5 ≤ 5`. Allo stesso modo, il secondo gioco dell'@ex:quant-game-integers diventa una dimostrazione che nessun intero $y$ soddisfa $x + y = 0$ per ogni $x$:

```lean
example : ¬ ∃ y : ℤ, ∀ x : ℤ, x + y = 0 := by
  push Not
  intro y
  exact ⟨1 - y, by omega⟩
```

Dopo `push Not` l'obiettivo è `∀ y, ∃ x, x + y ≠ 0`. La tattica `intro y` prende un `y` arbitrario. Poi `exact` dà la risposta dello Scettico $x = 1 - y$, e `omega`, una tattica per l'aritmetica lineare sugli interi, controlla $(1 - y) + y \ne 0$. Il Capitolo 3 dice di più sulle tattiche.

## Esiste esattamente uno

Lean scrive $\exists! \, x$ come `∃! x`. Una dimostrazione è un testimone, una dimostrazione che funziona, e una funzione che, per ogni altra soluzione, dà una dimostrazione che è uguale al testimone:

```lean
example : ∃! x : ℕ, x + 2 = 5 := ⟨3, rfl, fun y hy => by omega⟩
```

Le tre parti corrispondono alla @def:unique-existence: il testimone 3, la dimostrazione `rfl` di `3 + 2 = 5`, e per ogni `y` con `hy : y + 2 = 5`, una dimostrazione di `y = 3` tramite `omega`.

::: check chk:quant-lean
1. Scrivi con i simboli di questo libro l'enunciato `∀ x : ℤ, ∃ y : ℤ, y > x`. È vero?
2. Qual è il testimone in `⟨4, rfl⟩ : ∃ n : ℕ, n + n = 8`?
3. Dopo `push Not`, qual è l'obiettivo di `¬ ∃ n : ℕ, ∀ m : ℕ, m ≤ n`?
:::
