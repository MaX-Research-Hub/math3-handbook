---
title: Tipi di funzione dipendenti
source: content/F4-formal-mathematics/02-terms-and-types/03-typ-dependent.md
source_hash: "a8b60497"
translator: agent
reviewed_by: ""
---

In un tipo funzione $\alpha \to \beta$, ogni valore ha lo stesso tipo $\beta$. Alcune funzioni non hanno questa forma. La funzione che manda $n$ nel vettore nullo di $\mathbb{R}^n$ ha un valore in uno spazio diverso per ogni $n$. La funzione che manda $n$ in una dimostrazione di $n + 0 = n$ ha come valore una dimostrazione di un enunciato diverso per ogni $n$. Lean ha un unico costruttore di tipi per entrambi.

## Il tipo del risultato dipende dall'argomento

Per ogni numero naturale `n`, Lean ha il tipo `Fin n`, i cui termini sono i numeri naturali minori di `n`, ciascuno con una dimostrazione che è minore di `n`. Quindi `Fin 3` ha i tre termini `0`, `1` e `2`, e `Fin 0` non ne ha nessuno. Un vettore di lunghezza `n` in Mathlib è una funzione `Fin n → ℝ`, che assegna un numero reale a ogni indice.

```lean
#check Fin 3
#check (2 : Fin 3)
#check fun (n : ℕ) => (0 : Fin (n + 1))
#check fun (n : ℕ) => fun (_ : Fin n) => (0 : ℝ)
```

```text
Fin 3 : Type
2 : Fin 3
fun n => 0 : (n : ℕ) → Fin (n + 1)
fun n x => 0 : (n : ℕ) → Fin n → ℝ
```

La terza riga è una funzione il cui valore in `n` ha tipo `Fin (n + 1)`. Il suo tipo, `(n : ℕ) → Fin (n + 1)`, dà un nome all'argomento `n`, così che il tipo del risultato possa usarlo. La quarta riga è il vettore nullo di ogni lunghezza: in `n` dà un termine di `Fin n → ℝ`.

::: definition def:typ-dependent-function-type (Tipo di funzione dipendente) {lean="none: the dependent arrow is a primitive of the type theory"}
Sia $\alpha$ un tipo e sia $\beta\,x$ un tipo per ogni $x : \alpha$. Il **tipo di funzione dipendente** $(x : \alpha) \to \beta\,x$ è il tipo delle funzioni $f$ che mandano ogni $x : \alpha$ in un termine $f\,x : \beta\,x$. Quando $\beta\,x$ non dipende da $x$, si riduce al tipo funzione $\alpha \to \beta$.
:::

Una teoria dei tipi in cui i tipi possono dipendere da termini, come `Fin n` dipende da `n`, è una **teoria dei tipi dipendenti**. La logica di Lean lo è, così come lo era la logica di Automath. In teoria degli insiemi gli stessi oggetti sono una famiglia di insiemi $(B_x)_{x \in A}$ e un elemento del prodotto $\prod_{x \in A} B_x$; molti testi scrivono il tipo di funzione dipendente come $\prod_{x : \alpha} \beta\,x$ proprio per questo motivo. La @fig:typ-dependent la disegna come una famiglia di tipi su $\alpha$, con un valore in ciascuno.

::: figure fig:typ-dependent {fig=f4-typ-dependent width=1.0}
Una funzione dipendente su `ℕ`. Sopra ogni `n` sta il tipo `Fin (n + 1)`, disegnato come una colonna dei suoi `n + 1` termini. La funzione `fun n => (n : Fin (n + 1))` sceglie un termine in ogni colonna, quello in cima. Una funzione semplice `ℕ → β` avrebbe la stessa colonna sopra ogni `n`.
:::

## «Per tutti» è una funzione dipendente

La @sec:quantifiers-in-lean ha mostrato che una dimostrazione di `∀ n : ℕ, P n` è una funzione: prende `n` e restituisce una dimostrazione di `P n`. Il tipo di quella dimostrazione è `P n`, e dipende da `n`. Quindi l'enunciato `∀ n : ℕ, P n` è il tipo di funzione dipendente `(n : ℕ) → P n`. Lean usa un'unica regola per entrambi: `∀` è il modo di scrivere un tipo di funzione dipendente i cui valori sono dimostrazioni.

```lean
#check ∀ n : ℕ, n + 0 = n
#check (n : ℕ) → n + 0 = n
theorem F4.add_zero_fun : ∀ n : ℕ, n + 0 = n := fun _ => rfl
#check @F4.add_zero_fun
```

```text
∀ (n : ℕ), n + 0 = n : Prop
∀ (n : ℕ), n + 0 = n : Prop
F4.add_zero_fun : ∀ (n : ℕ), n + 0 = n
```

Le prime due righe mostrano che la forma con la freccia e la forma con `∀` sono lo stesso termine: Lean stampa entrambe con `∀`. Lean stampa un tipo di funzione dipendente con `∀` quando i suoi valori sono dimostrazioni, e con la freccia negli altri casi. La dimostrazione `fun _ => rfl` è una funzione che prende un numero `n` e dà una dimostrazione di `n + 0 = n`. Il segno `_` sta per una variabile che il corpo della funzione non usa. Per usare una dimostrazione `h : ∀ n, P n`, applicala: `h 5 : P 5`.

## Argomenti impliciti

Una funzione può prendere un argomento che gli altri argomenti determinano già. La funzione `List.length` funziona per liste di qualsiasi tipo `α`, quindi prende `α` come argomento. Ma la lista stessa mostra cos'è `α`. Un argomento così si scrive tra graffe `{α : Type}` ed è *implicito*: Lean lo determina per unificazione, a partire dai tipi degli altri argomenti.

```lean
def twice {α : Type} (f : α → α) (a : α) : α := f (f a)
#check twice
#check @twice
#eval twice (fun n => n + 3) 10
#eval @twice ℕ (fun n => n + 3) 10
#check @List.length
```

```text
twice {α : Type} (f : α → α) (a : α) : α
@twice : {α : Type} → (α → α) → α → α
16
16
@List.length : {α : Type u_1} → List α → ℕ
```

Il segno `@` disattiva gli argomenti impliciti, così che tu li dia a mano. Il tipo di `@twice` è un tipo di funzione dipendente: il suo primo argomento è un tipo, e i tipi degli altri argomenti dipendono da esso.

Mathlib usa gli argomenti impliciti ovunque. Il lemma `add_comm` vale in ogni struttura additiva commutativa, e tu non nomini mai la struttura: scrivi `add_comm a b`, e Lean ricava il tipo da `a`. Un terzo genere di argomento, tra parentesi quadre come `[Add α]`, non è determinato né da te né dall'unificazione, ma da una ricerca di un'*istanza*. Il Capitolo 4 lo spiega.

::: check chk:typ-dependent
1. Il termine `Fin.last n` è il termine massimo di `Fin (n + 1)`. Qual è il tipo di `fun (n : ℕ) => Fin.last n`? È un tipo di funzione dipendente?
2. Scrivi `∀ x : ℝ, 0 ≤ x ^ 2` come tipo di funzione dipendente con una freccia.
3. In `@twice ℕ (fun n => n + 3) 10`, qual è il primo argomento, e perché `twice (fun n => n + 3) 10` non ne ha bisogno?
:::
