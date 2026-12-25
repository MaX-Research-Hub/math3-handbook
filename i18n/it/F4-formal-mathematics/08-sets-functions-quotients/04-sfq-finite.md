---
title: Insiemi finiti
source: content/F4-formal-mathematics/08-sets-functions-quotients/04-sfq-finite.md
source_hash: "24379827"
translator: agent
reviewed_by: ""
---

Un termine di `Set α` è un predicato, e Lean non può contare gli elementi di un predicato. Per contare e sommare, Mathlib usa una seconda nozione di insieme: un insieme finito dato dai suoi elementi. Questa sezione presenta quella nozione, la classe dei tipi finiti e il principio dei cassetti del @cor:card-pigeonhole.

## Finset

::: definition def:sfq-finset (Finset) {lean="none: the structure Finset of Mathlib, printed below"}
Per un tipo `α`, un **finset** `s : Finset α` è un multinsieme di elementi di `α` senza elementi ripetuti. Un multinsieme è una lista a meno dell'ordine dei suoi elementi.
:::

```lean
#print Finset
#print Multiset
```

```text
structure Finset.{u_3} (α : Type u_3) : Type u_3
number of parameters: 1
fields:
  Finset.val : Multiset α
  Finset.nodup : self.val.Nodup
constructor:
  Finset.mk.{u_3} {α : Type u_3} (val : Multiset α) (nodup : val.Nodup) : Finset α
def Multiset.{u} : Type u → Type u :=
fun α => Quotient (List.isSetoid α)
```

Quindi un finset è costruito in due passi. Una lista come `[3, 1, 4]` ha un ordine. Il tipo `Multiset α` è un quoziente delle liste: due liste danno lo stesso multinsieme quando una è una permutazione dell'altra. La Sezione 8.6 spiega i quozienti. Poi un finset è un multinsieme con una dimostrazione che non ha ripetizioni. La @fig:sfq-finset mostra i due passi.

::: figure fig:sfq-finset {fig=f4-sfq-finset width=1.0}
Dalle liste a un finset. Le liste `[3, 1, 4]`, `[1, 4, 3]` e `[4, 3, 1]` sono permutazioni l'una dell'altra, quindi danno un multinsieme e un finset `{3, 1, 4}`. La lista `[3, 1, 3]` ripete un elemento e non dà un finset. In basso: una somma sul finset è un accumulo (*fold*) lungo una qualsiasi delle liste, e tutti gli ordini danno 8.
:::

Un finset è un dato, quindi Lean calcola con esso:

```lean
#eval ({1, 2, 2, 3} : Finset ℕ)
#eval ({1, 2, 2, 3} : Finset ℕ).card
#eval Finset.range 5
#eval ∑ i ∈ Finset.range 5, i
#eval (Finset.range 10).filter (fun n => n % 3 = 0)
```

```text
{1, 2, 3}
3
{0, 1, 2, 3, 4}
10
{0, 3, 6, 9}
```

La notazione `{1, 2, 2, 3}` inserisce gli elementi uno alla volta, e il secondo `2` non cambia nulla. `Finset.range n` contiene `0`, ..., `n - 1`. La somma `∑ i ∈ s, f i` è un accumulo di `+` lungo gli elementi, e il risultato non dipende dall'ordine poiché `+` è associativa e commutativa. L'uguaglianza tra finset è decidibile quando l'uguaglianza in `α` lo è:

```lean
example : ({1, 2, 3} : Finset ℕ) = {3, 2, 1} := by decide
example : (2 : ℕ) ∈ ({1, 2, 3} : Finset ℕ) := by decide
```

## Somme per induzione

Il lemma `Finset.sum_range_succ` separa l'ultimo termine di una somma su `range (n + 1)`. Con esso, l'induzione dimostra formule per le somme, come in F1, Capitolo 7. Ecco la somma di $0 + 1 + \dots + n$ in una forma senza divisione:

```lean
open Finset in
theorem F4.gauss (n : ℕ) : 2 * ∑ i ∈ range (n + 1), i = n * (n + 1) := by
  induction n with
  | zero => simp
  | succ n ih =>
    rw [sum_range_succ, mul_add, ih]
    ring
```

La riscrittura trasforma l'obiettivo in `n * (n + 1) + 2 * (n + 1) = (n + 1) * (n + 1 + 1)`, e `ring` lo dimostra. Il fattore 2 mantiene l'enunciato in `ℕ` senza divisione, dove `/` arrotonda per difetto.

## Tipi finiti e insiemi finiti

Un tipo con un numero finito di termini è un'istanza della classe `Fintype`. L'istanza contiene un finset `Finset.univ` di tutti i termini, con una dimostrazione che ogni termine vi appartiene. Allora `Fintype.card α` è la cardinalità di quel finset:

```lean
#eval (Finset.univ : Finset Bool)
example : Fintype.card Bool = 2 := rfl
example (n : ℕ) : Fintype.card (Fin n) = n := Fintype.card_fin n
```

```text
{true, false}
```

Per un termine `s : Set α`, l'enunciato `s.Finite` dice che `s` ha un numero finito di elementi, senza una lista di essi. Una dimostrazione di `s.Finite` dà un finset tramite `Set.Finite.toFinset`, e poi la cardinalità:

```lean
example : (Set.finite_lt_nat 10).toFinset = Finset.range 10 := by
  ext
  simp
example : (Set.finite_lt_nat 10).toFinset.card = 10 := by simp
example : (Set.univ : Set ℕ).Infinite := Set.infinite_univ
```

Quindi Mathlib ha tre nozioni che F1 chiama insieme finito: un finset, che è un dato; un tipo finito, che è una classe con dati; e un insieme con una dimostrazione di `Set.Finite`. Usa un finset per calcolare e sommare, e usa `Set.Finite` per un enunciato su un insieme che è già un predicato. La @def:finite-set dice che un insieme è finito quando è in biiezione con $\{1, \dots, n\}$; in Mathlib lo stesso fatto per un tipo è un `Equiv` con `Fin n`.

## Il principio dei cassetti

::: proposition prop:sfq-pigeonhole (Principio dei cassetti per i finset)
Siano `s : Finset α` e `t : Finset β` con `t.card < s.card`, e sia `f : α → β` che manda ogni elemento di `s` in `t`. Allora esistono `x ≠ y` in `s` con `f x = f y`.
:::

::: proof
Se `f` fosse iniettiva su `s`, allora l'immagine di `s` avrebbe `s.card` elementi, tutti in `t`, quindi `s.card ≤ t.card`. Questo è il @cor:card-pigeonhole. In Mathlib l'enunciato è `Finset.exists_ne_map_eq_of_card_lt_of_maps_to`. ∎
:::

Ecco un uso per i resti. Tra cinque numeri naturali, due hanno lo stesso resto modulo 4, poiché ci sono quattro resti:

```lean
open Finset in
example (s : Finset ℕ) (hs : s.card = 5) :
    ∃ x ∈ s, ∃ y ∈ s, x ≠ y ∧ x % 4 = y % 4 := by
  have hc : (range 4).card < s.card := by simp [hs]
  have hmap : ∀ a ∈ s, a % 4 ∈ range 4 := by
    intro a _
    exact mem_range.2 (Nat.mod_lt a (by norm_num))
  exact exists_ne_map_eq_of_card_lt_of_maps_to hc hmap
```

La dimostrazione dà i due fatti di cui il lemma ha bisogno: il finset dei cassetti, `range 4`, è più piccolo di `s`, e ogni elemento di `s` va in un cassetto. Per i tipi finiti esiste la forma `Fintype.exists_ne_map_eq_of_card_lt`. Non richiede un finset, poiché i cassetti e gli oggetti sono i tipi interi:

```lean
example (f : Fin 5 → Fin 4) : ∃ x y, x ≠ y ∧ f x = f y :=
  Fintype.exists_ne_map_eq_of_card_lt f (by simp)
```

::: check chk:sfq-finite
1. Che cosa stampa `#eval ({3, 1, 3} : Finset ℕ).card`, e perché?
2. Perché la somma su un finset è ben definita, anche se il finset non ha un ordine?
3. Quale tra `Finset ℕ`, `Fintype ℕ` e `Set.Finite s` è un dato, e quale è una proposizione?
:::
